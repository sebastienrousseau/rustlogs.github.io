<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to rustlogs.com are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The site's version follows rlg's, in lockstep, from 0.0.22.

## [0.0.24] - Unreleased

rlg 0.0.24 is not published yet; the pages describe rlg 0.0.23, the
latest release on crates.io.

### Added

- rustlogs.com is served by Cloudflare Workers static assets
  (`wrangler.jsonc`, `.github/workflows/deploy-cloudflare.yml`): a
  wrangler dry run on pull requests, the `rustlogs-preview` Worker on
  workers.dev from `feat/**` pushes, the `rustlogs` Worker on
  `rustlogs.com/*` from `main`. A missing page answers 404 with the
  site's own page, and `worker/notFound.js` makes `/404` answer 404 too.
- `scripts/prune-output.py` drops what the host must not serve: nested
  sitemap and feed copies, the news sitemap, CNAME, ssg's build caches,
  `/logo.svg` and `/404/` (404.html is noindex).
- `mise.toml` pins ssg 0.0.77 for local builds, as CI does.
- `docs/WEBSITE-RUNBOOK.md`: the website standard's runbook, filled in
  for rustlogs.com with the evidence read on 2026-12-08.
- `scripts/check-seo.py` runs in `make build` and fails on the URL
  defects Ahrefs Site Audit reports: internal links to `index.html` or
  `.html`, sitemap entries that are not a page's canonical URL, hreflang
  and `og:url` values that differ from the canonical, and published URLs
  on a development host.
- `make theme-sync`, and a "Layouts match the theme" job in the quality
  gate that fails when `_layouts/` differs from `themes/rustlogs` in
  ssg-themes.github.io at the pinned commit.

### Changed

- The Cloudflare Workers say what they are: `rustlogs` is now `rustlogs-site` and
  `rustlogs-preview` is now `rustlogs-site-preview`. The route and the site are
  unchanged.
- The layouts come from the renamed, brand-free `journal` theme
  (formerly `rustlogs`) in ssg-themes.github.io. The product copy the
  old layouts printed now lives in each page's front matter, so the
  pages render as before.
- The build writes `public/` (was `docs/`), so `docs/` can hold the
  runbook. The logo and favicon come from cloudcdn.pro, and
  `ai-plugin.json` and `mcp.json` are no longer published (they named an
  OpenAPI file, an MCP endpoint and a mailbox the site does not have).
- The privacy and colophon pages say Cloudflare Workers serves the site.
- The layouts now come from the `rustlogs` site theme in
  ssg-themes.github.io. With them the site takes the gallery's 44px
  round mode control, masthead links at least 44px wide (WCAG 2.5.5), a
  Display P3 block for the accent and focus colours, and a code comment
  colour that follows the mode toggle (the generator's drops to about
  2:1 when the toggle disagrees with the system scheme).
- Built with ssg 0.0.77 (was 0.0.69), the latest release, in both
  workflows; README, DEVELOPMENT.md and AGENTS.md name the new pin.
- Every page title is 30 to 60 characters and every description 70 to
  160, the ranges Ahrefs checks; fourteen pages were outside them.
- The colophon, accessibility and terms pages name the site's own theme,
  built on Prism.
- The user manual links (footer, About, Getting started, the API
  guide, README and SUPPORT) point at
  docs.rustlogs.com/manual/index.html, where rlg's docs build now
  publishes it; doc.rustlogs.com and the bare /manual/ both redirect.
- The API guide moves from /documentation/ to /guide/. rustlogs.com
  redirects /documentation to the API reference on docs.rustlogs.com,
  so the page there could not be reached, and the sitemap, the header
  panel, the footer and in-page links all pointed at a redirect. The
  theme pin moves to ssg-themes 4edd477, which carries both changes.

### Removed

- `.github/workflows/pages.yml`: `main` deploys only the `rustlogs`
  Worker. The last Pages deployment serves until rustlogs.com is
  verified on the Worker; the Pages site is then deleted.

### Fixed

- The root `/security.txt` was empty; it is now the same file as
  `/.well-known/security.txt`, whose `Expires` moves inside one year.
- `post-build.py` added `dateModified` again on every run; it now runs
  idempotently.
- Three descriptions (404, accessibility, changelog) were under 110
  characters.
- `SECURITY.md` and the security page sent reporters to "the email
  address in the library's security policy"; reports now go only
  through GitHub's private advisory form.
- `CODE_OF_CONDUCT.md` sends conduct reports through GitHub private
  reporting instead of a personal email address.
- The privacy page said GitHub Pages serves the site; every request
  also passes through Cloudflare, which now appears beside it.

## [0.0.23] - 2026-11-28

In lockstep with rlg 0.0.23.

### Added

- **rlg-core** in every crate list (home page, About, Documentation,
  README): rlg 0.0.23's new `#![no_std]` + `alloc` crate holding
  `LogLevel`, a borrowed `Record` and the 14 formats, which rlg
  re-exports and renders through with no API change. The site now counts eleven crates, and the
  Features and Documentation pages say what moved.
- `.github/workflows/scorecard.yml`: OpenSSF Scorecard
  (`ossf/scorecard-action` v2.6.0), with the same pinned actions as rlg.
- A docs-lint job in the quality gate: markdownlint-cli2 (action
  v25.1.0, `.markdownlint-cli2.jsonc`), codespell 2.4.3 (`.codespellrc`)
  and `reuse lint` 6.3.0.
- `.pre-commit-config.yaml`: rlg's pre-commit-hooks and gitleaks hooks,
  plus codespell and markdownlint-cli2.
- `LICENSES/Apache-2.0.txt` and `LICENSES/MIT.txt` (SPDX texts), so the
  repository is REUSE-compliant; the Prism theme's notice moved from
  `LICENSES/` to `THIRD-PARTY.md`.
- AGENTS.md records the maintainer's approval of each new dependency.

### Fixed

- README: a trailing blank line (markdownlint MD012).

## [0.0.22] - 2026-11-28

The site's first tagged release. The two earlier iterations, 0.0.1 and
0.0.2, were merged but never tagged; their changes are folded in here.

In lockstep with rlg 0.0.22.

### Changed

- **Every page now describes rlg 0.0.22.** Checked against the rlg
  source and CHANGELOG: the MSRV is 1.89.0; install snippets name
  `rlg = "0.0.22"`; the Cargo features table lists every feature of every
  crate with its default (`config` on in rlg, `blocking` on in
  rlg-otlp); span context and span export (0.0.19) and `traceparent`
  adoption (0.0.20) are described, replacing the claim that spans are not
  supported; `set_sink(PlatformSink::from_config(&cfg))` routes File and
  Stdout destinations; the rlg-mcp client config passes `--root`, which
  becomes required from the first release on or after 2027-02-26; `journalctl -t <your-binary>`; five fuzz
  targets; the security page verifies v0.0.22, the signed rlg-mcp image
  and links the threat model; the changelog page covers 0.0.16 to 0.0.22;
  the benchmark figures are dated as 0.0.13's.
- Rebuilt the site with Static Site Generator 0.0.69 and the Prism theme,
  coloured from the rlg logo, replacing the 2024 Shokunin site.
- Rewrote every page from the rlg repository: the site describes the
  ring-buffer engine, its 14 formats, the native sinks and the nine
  companion crates, instead of the 0.0.3 API, and drops text copied from
  a finance project.
- `make build` checks colour contrast (WCAG AAA), requires ssg's quality
  gate at 10/10, verifies every `#fragment` and SRI hash, renders one
  social image per page and runs `ssg audit`; the Pages workflow builds
  and deploys the result instead of uploading committed output.
- Licensed the site's source under Apache-2.0 OR MIT, and deployed GitHub
  Pages with GitHub Actions instead of from a branch.
- The README follows the portfolio template, with the ten rlg crates in
  its ecosystem table and absolute image URLs.

### Added

- CODE_OF_CONDUCT.md, CONTRIBUTING.md, GOVERNANCE.md, SUPPORT.md,
  AGENTS.md and DEVELOPMENT.md; `.editorconfig`; a Dependabot
  configuration for GitHub Actions; pull request and issue templates;
  KEYS.asc, the same signing keys as rlg's; REUSE.toml licensing data.

### Removed

- Google Analytics, reCAPTCHA and the third-party scripts the old pages
  loaded; the site sets no cookies.

[0.0.24]: https://github.com/sebastienrousseau/rustlogs.github.io/compare/v0.0.23...feat/v0.0.24
[0.0.23]: https://github.com/sebastienrousseau/rustlogs.github.io/compare/v0.0.22...v0.0.23
[0.0.22]: https://github.com/sebastienrousseau/rustlogs.github.io/releases/tag/v0.0.22
