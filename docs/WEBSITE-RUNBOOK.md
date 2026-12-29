<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# rustlogs.com Website Runbook

Domain: rustlogs.com · Repository: sebastienrousseau/rustlogs.github.io ·
Worker: rustlogs (preview: rustlogs-preview)
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md`, filled in for rustlogs.com. Output
directory: `public/`. Contact:
`https://github.com/sebastienrousseau/rlg/security/advisories/new`.
Policy: `https://github.com/sebastienrousseau/rlg/security/policy`.
Retired paths: `/documentation` to `https://docs.rustlogs.com/rlg/index.html`.

Evidence below was read on 2026-12-08 over IPv4 (`curl -q -4`). The
preview is `https://rustlogs-preview.team-rousseau-account.workers.dev`,
deployed from `feat/v0.0.24` at `abdc940`. Items that need the
Cloudflare API stay unticked with "Pending: owner zone script"
(`/tmp/rustlogs.github.io/zone-rustlogs.sh`).

## 1. Hosting and deploy

- [x] Workers named by product and type
  (2026-12-29: `rustlogs` is now `rustlogs-site` and `rustlogs-preview` is now
  `rustlogs-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route rustlogs.com/*
  (`wrangler.jsonc`; `wrangler@4.168.0 deploy --dry-run` passes for
  `--env=""` and `--env=production`, 85 files read from `public/`).
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (preview: `/no-such-page` 404, `/404` 404, `/404/` 404, `/about` 307
  to `/about/`, `/about/index.html` 307 to `/about/`).
- [x] Deploy workflow: a wrangler dry run on pull requests, the preview
  on `feat/**` pushes, production from `main`
  (`.github/workflows/deploy-cloudflare.yml`; the push of `abdc940`
  deployed the preview, which serves that build).
- [x] Deploy token created by the owner and stored as a secret
  (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`; the preview deploy
  of `abdc940` authenticated with them; values never read).
- [ ] GitHub Pages kept as fallback until one release has shipped.
  Pending: the release PR stops the Pages workflow; the Pages site is
  deleted only after rustlogs.com is verified on the Worker
  (`/tmp/rustlogs.github.io/finish-release.sh`, step 6).

## 2. Cloudflare zone

- [x] DNSSEC on, DS at registrar, AD returned (`dig DS rustlogs.com`:
  `2371 13 2 4604...`; DoH `cloudflare-dns.com/dns-query` returns
  `"AD":true`; `delv @1.1.1.1`: fully validated).
- [x] Apex and www proxied; verification records DNS-only (apex and www
  resolve to Cloudflare 104.21.32.133 and 172.67.152.55; the Google
  verification records are TXT).
- [x] SPF -all, DMARC reject, null MX, empty DKIM (`v=spf1 -all`;
  `p=reject; sp=reject`; MX `0 .`; `*._domainkey` `v=DKIM1; p=`).
- [x] CAA (letsencrypt.org, pki.goog, ssl.com, comodoca.com,
  digicert.com: the authorities Cloudflare issues through).
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Seen: TLS 1.3 answers 200, `--tls-max 1.1` fails, `http://` answers
  301 to `https://`. Pending: owner zone script (SSL mode and rewrites
  need the API).
- [x] HSTS 12 months, includeSubDomains, preload; preload list submitted
  (`max-age=31536000; includeSubDomains; preload`; hstspreload.org
  status `preloaded`).
- [x] Redirect 1: retired paths (`/documentation`), ordered first
  (`/documentation/` answers 301 to
  `https://docs.rustlogs.com/rlg/index.html`; order confirmed by the
  zone script, which keeps it first).
- [ ] Redirect 2: www to apex, one hop, both schemes. Today
  `https://www.rustlogs.com/about/?q=1` answers 301 to
  `https://rustlogs.com/?q=1` (path lost). Pending: owner zone script.
- [ ] Redirect 3: /index.html to directory. Today
  `/about/index.html` answers 200 (Pages), 307 on the Worker. Pending:
  owner zone script.
- [ ] Redirect 4: trailing slash. `/about` answers 301 on Pages today,
  307 on the Worker. Pending: owner zone script.
- [ ] Security headers rule, CSP covering every third-party host. Seen
  on the apex: `X-Frame-Options: DENY`, `X-Content-Type-Options:
  nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Permissions-Policy`; the CSP comes from ssg's `_headers` on the
  Worker (seen on the preview). Pending: owner zone script.
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending:
  owner zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Seen: no `/cdn-cgi/l/email-protection` in `/contact/`. Pending: owner
  zone script.
- [x] security.txt: Contact, Policy, Expires (`2027-12-01`, under one
  year), Canonical and Preferred-Languages; `/security.txt` is the same
  file (preview: both 200, byte-identical to `.well-known/security.txt`).

## 3. Build

- [x] ssg at the latest release, pinned in mise (`mise.toml`
  `"cargo:ssg" = "0.0.77"`; v0.0.77 is the latest release; CI checks
  SHA-256 `4e2633b0...5452`, equal to the release asset's digest).
- [x] Post-build script idempotent; drops unpublished outputs (a second
  run of `post-build.py` and `prune-output.py` leaves the tree hash
  unchanged; preview `/logo.svg`, `/CNAME`, `/.ssg-plugin-cache.json`,
  `/.well-known/ai-plugin.json` answer 404).
- [x] No development host in the output (`check-seo.py`: 0 problems;
  the home page has no `127.0.0.1` or `localhost`).

## 4. Pages and SEO

- [x] Canonical, og:url, hreflang, sitemap and links use /x/
  (`check-seo.py public https://rustlogs.com`: 0 problems).
- [x] Titles <= 60, descriptions 110 to 160, unique (titles 36 to 58,
  descriptions 122 to 143 characters across the 17 pages).
- [x] One h1 per page (every built HTML page has exactly one `<h1>`).
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (`404.html` carries `noindex, follow`; the sitemap has no 404 entry;
  the site has no thank-you page).
- [x] JSON-LD valid (`ssg audit` JSON-LD gate passes).
- [x] llms.txt (lists the 16 sitemap pages by canonical URL).
- [x] Every external link 200; forms post to real endpoints (39
  external links: 26 answer 200; crates.io answers 404/403 to scripted
  fetches, and its API confirms all 11 rlg crates at 0.0.23; the
  contact form posts to Formspree).
- [x] Image alt, width and height; social cards (`ssg audit` images
  gate passes; one 1200x630 Open Graph image per page). The cards and
  the screenshot are still served from rustlogs.com until cloudcdn.pro
  carries them; the logo and favicon already come from cloudcdn.pro.

## 5. Search consoles

- [ ] Google Search Console verified; sitemap submitted; old ones
  removed. Two `google-site-verification` TXT records exist. Pending:
  owner (console access).
- [ ] Bing Webmaster Tools verified; sitemap submitted. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner.
- [ ] Fixed issues sent for validation after the release. Pending:
  owner.

## 6. Release

- [ ] feat/v0.0.24 pull request (#8), preview checked, merged. Preview
  checked on 2026-12-08 (`/` 200, `/no-such-page` 404, all 16 sitemap
  URLs 200, images from cloudcdn.pro or the site). Pending: merge by
  `/tmp/rustlogs.github.io/finish-release.sh`.

## 7. Verification (live domain, after deploy)

- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending:
  production deploy and the owner zone script.

## Log

- 2026-12-08: moved to Cloudflare Workers static assets on
  `feat/v0.0.24`; preview verified as above; zone read with `dig` and
  `curl`; redirects 2 to 4 prepared in the owner zone script.
