<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to rustlogs.com are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The site's version follows rlg's, in lockstep, from 0.0.22.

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

[0.0.23]: https://github.com/sebastienrousseau/rustlogs.github.io/compare/v0.0.22...HEAD
[0.0.22]: https://github.com/sebastienrousseau/rustlogs.github.io/releases/tag/v0.0.22
