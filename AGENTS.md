<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# AGENTS.md: rustlogs.com

Rules for anyone, human or agent, changing this repository. The
portfolio-wide standard (`~/Code/AGENTS.md`) applies too; where this file
is more specific, it wins.

## What this repository is

The source of <https://rustlogs.com/>, the website of
[rlg](https://github.com/sebastienrousseau/rlg) (RustLogs), a
near-lock-free structured logging library for Rust. Static Site
Generator (`ssg`) builds `_posts/` with `_layouts/` into `docs/`;
`scripts/` checks the result; GitHub Actions deploys it to GitHub Pages.
Nothing built is committed.

The core value is accuracy: every fact about rlg on the site is true of
the rlg repository at the version the site names. A page that is
prettier but wrong is a regression.

## Rules

1. **Lockstep with rlg.** Since 0.0.22 the site is a member of the rlg
   family and shares its version (`VERSION`). A release of rlg is a
   release of the site: open `feat/v<next-version>` here too, bring the
   pages up to that rlg version, and record it in `CHANGELOG.md`.
2. **Branch.** Work goes on `feat/v<next-version>`, one `0.0.1` above
   `VERSION`, and reaches `main` only through that branch's single
   release pull request.
3. **Facts come from rlg**: its source first, then its CHANGELOG,
   README, `SECURITY.md` and `docs/`. Verify each claim there before
   writing it; never write an illustrative number, flag or sample.
4. **Commits and tags are signed** (`git commit -S -s`), with a
   `<type>: <subject>` Conventional Commits subject and an
   `Assisted-by:` trailer when an agent helped. Release tags are signed
   and annotated `rustlogs.com v<VERSION>`.
5. **No new dependencies** (standards `AGENTS.md` §11). No new GitHub
   Action, tool installed by CI or pre-commit, container image, or npm
   or pip package without the maintainer's explicit approval of that
   named dependency. The build needs only `ssg`, Python 3's standard
   library and Chrome; keep it that way.
6. **Keep the gates.** Do not lower the contrast ratios, the 10/10
   quality gate or any `ssg audit` gate to make a build pass.

## The one command

```bash
make build
```

It checks colour contrast, builds with `ssg` and its quality gate,
verifies every `#fragment` and SRI hash, renders the social images and
runs `ssg audit`: what CI runs on every pull request and before every
deploy. CI pins ssg 0.0.69 by SHA-256.

## Leave alone

- `docs/` is build output and is gitignored; never edit or commit it.
- `LICENSES/` and the Prism theme files in `_layouts/` keep their MIT
  notice; see `LICENSES/README.md`.
- `LICENSE-*`, `KEYS.asc` (a copy of rlg's) and signing configuration
  change only when the task is explicitly about them.
- Published tags and releases are immutable.
