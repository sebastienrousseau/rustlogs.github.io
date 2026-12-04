<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development

The single entry point for working on rustlogs.com: toolchain, the
checks CI runs, the layout and the release model.

## Toolchain

- **ssg**, the latest release, on `PATH`, from its
  [releases](https://github.com/sebastienrousseau/static-site-generator/releases)
  or `cargo install ssg`. CI installs the 0.0.77 release and checks the
  archive against a pinned SHA-256.
- **Python** 3.11 or newer, standard library only, for `scripts/`.
- **Chrome or Chromium**, for the per-page social images and
  `make screenshot`. Set `CHROME` to choose the binary. On macOS with the
  display asleep, full Chrome can hang in headless mode; a
  `chrome-headless-shell` binary does not.

## Make targets

```bash
make build       # build into docs/ and run every check
make serve       # build, then serve docs/ on http://127.0.0.1:8000
make screenshot  # render static/images/screenshot.png from the build
make clean       # remove build output
```

## What `make build` checks

1. `scripts/contrast.py`: every text colour pair at 7:1 (WCAG AAA) and
   every UI pair at 3:1, in the light and both dark blocks.
2. `ssg build`: the content schema in `_posts/content.schema.toml` and
   ssg's quality gate, which must pass 10/10.
3. `scripts/anchor_headings.py`: heading anchors, and every cross-page
   `#fragment` resolves.
4. `scripts/post-build.py`: the sitemap, `dateModified` from git and the
   SRI hash of every local script and stylesheet.
5. `scripts/og_images.py`: one 1200x630 Open Graph image per page.
6. `ssg audit --skip-network`: WCAG, JSON-LD, CSP and SRI, HTML, links,
   metadata, feeds, images and AI discovery files.

Any failure stops the build, so a passing build is a deployable one.

## CI

- `.github/workflows/quality-gate.yml` runs `make build` on every pull
  request into `main`, and a docs-lint job: markdownlint-cli2
  (`.markdownlint-cli2.jsonc`), codespell (`.codespellrc`) and
  `reuse lint`.
- `.github/workflows/scorecard.yml` runs OpenSSF Scorecard weekly and on
  pushes to `main`.
- `.pre-commit-config.yaml` runs the same Markdown and spelling checks,
  plus whitespace, YAML/TOML and gitleaks, locally:
  `pre-commit run --all-files`.
- `.github/workflows/pages.yml` runs it on `main` and deploys `docs/` to
  GitHub Pages.
- `.github/dependabot.yml` keeps the SHA-pinned actions current.

## Layout

| Path | Holds |
| :--- | :--- |
| `_posts/` | One Markdown file per page, with typed front matter |
| `_layouts/` | Templates, styles and scripts, copied from `themes/rustlogs` in ssg-themes.github.io (derived from Prism) |
| `static/` | The logo and the README screenshot |
| `scripts/` | The build checks above |
| `.well-known/` | `security.txt` (RFC 9116) |
| `docs/` | Build output, gitignored |

## Release model

The site is released in lockstep with rlg (see [`AGENTS.md`](AGENTS.md)):
`VERSION` names the rlg version the pages describe, work happens on
`feat/v<next-version>`, `CHANGELOG.md` gets a section per release, and
each release is a signed annotated tag `v<VERSION>`.
