<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to rustlogs.com are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The site's version follows rlg's, in lockstep, from 0.0.22.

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

[0.0.22]: https://github.com/sebastienrousseau/rustlogs.github.io/releases/tag/v0.0.22
