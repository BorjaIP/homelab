# Cloudflare security for `borjaip.com`

Status: **reviewed 2026-12-12, nothing changed.** This is what the zone is set to, what
it means, and what is worth changing. Every value below was read from the API with
`cf` (`cf zones settings get <id> --zone borjaip.com`, `cf dns records list`,
`cf dns dnssec get`, `cf email-routing …`), not from memory or from the dashboard.

## What this zone actually is

| Piece | Value today |
|---|---|
| Records | **all DNS-only** (`proxied=False`): apex `A`/`AAAA` → GitHub Pages (`185.199.108-111.153`), `www` → `borjaip.github.io`, `MX` → Cloudflare Email Routing |
| Edge | nothing is proxied, so no Cloudflare proxy, WAF or cache sits in front of any host |
| DNS | DNSSEC **active** (key tag 2371, `ECDSAP256SHA256`, DS `2371 13 2 781a…`) |
| Mail | Email Routing on: `acme@` and `homelab@` forward to the personal address; catch-all rule present but **disabled** (action `drop`) |
| SPF | `v=spf1 include:_spf.mx.cloudflare.net ~all` |
| DKIM | `cf2024-1._domainkey` published (Cloudflare's) |
| DMARC | **none** |

## Findings

### 1. The zone is DNS-only, so the edge settings protect nothing

`security_header` (HSTS) is **disabled**, `min_tls_version` is **1.0**, `ssl` mode is
**full** (not strict), `always_use_https` is **off**, `waf` is **off**. None of that
matters today, because not one record is proxied: Cloudflare never terminates TLS for
`borjaip.com` or `www`. The real security surface of this zone is DNS and mail, not the
edge.

Two honest ways out, and they are a decision rather than a fix:

- **Leave it DNS-only** and treat Cloudflare as a DNS + email provider, deleting the
  expectation that HSTS or a WAF is in play. GitHub Pages already serves HTTPS with
  HSTS of its own, and Traefik serves the LAN names with Let's Encrypt.
- **Proxy the public names** (orange cloud on `borjaip.com`/`www`) and then set, in the
  same change, `ssl` → `full (strict)`, `min_tls_version` → `1.2`, `security_header`
  → enabled `max_age=15552000, include_subdomains=true`, `always_use_https` → on.
  Proxying GitHub Pages works but puts Cloudflare's certificate and its 100-second
  cache between the visitor and GitHub, which is not obviously worth it for a website
  whose only content is a README.

### 2. No DMARC, and SPF soft-fails

Nothing on this domain sends mail — the MX are Email Routing, inbound only — so today
anybody can put `From: acme@borjaip.com` on a message and every receiving server will
accept it on this domain's reputation. That is the one finding with a real, cheap fix:

```
_dmarc.borjaip.com  TXT  "v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s"
```

`p=reject` is safe precisely because the domain sends nothing: no legitimate message
can fail it. If a `rua=` address is wanted for reports, add one; without it the policy
is enforced and silent. Tightening SPF to `-all` in the same move costs nothing (the
`include:_spf.mx.cloudflare.net` is kept; Email Routing forwards do not use this SPF).

```bash
cf dns records create --zone borjaip.com --body '{"type":"TXT","name":"_dmarc.borjaip.com","content":"v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s","ttl":3600}'
```

### 3. DNSSEC is up and validating (a note to correct)

DNSSEC reads `active` and the DS is published at the registry; a validating resolver
answers with the `AD` flag set (checked at `dns.google` and `1.1.1.1`). The private
vault still says «DNSSEC DS is not published at the registry (pending since
2026-11-29)», which was true then and is not now.

### 4. What is already right

- DNSSEC active and validated.
- Email Routing's catch-all **disabled** — the one rule that would otherwise turn the
  domain into a spam funnel towards the personal mailbox.
- `browser_check` on, `security_level` medium, development mode off, zone not paused.
- No wildcard `A`/`CNAME` records that would publish anything unintentionally.

### 5. Optional, low value

- **CAA records**: none. Since Traefik issues through Let's Encrypt and Cloudflare
  issues the edge certificates (were the names proxied), a CAA set would have to name
  `letsencrypt.org` and Cloudflare's CA or it would break renewal. Not worth it here.
- `cf2024-1._domainkey` is Cloudflare's key for Email Routing; leave it.

## What was not done

No setting was changed and no record was created: everything above is a recommendation
that wants a decision (proxy or not) rather than a flip.
