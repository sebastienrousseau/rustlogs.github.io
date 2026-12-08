<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# AGENTS.md: rustlogs.com

Rules for anyone, human or agent, changing this repository. The
portfolio-wide standard (`~/Code/AGENTS.md`) applies too; where this file
is more specific, it wins.

## What this repository is

The source of <https://rustlogs.com/>, the website of
[rlg](https://github.com/sebastienrousseau/rlg) (RustLogs), a
near-lock-free structured logging library for Rust. Static Site
Generator (`ssg`) builds `_posts/` with `_layouts/` into `public/`;
`scripts/` checks the result; GitHub Actions deploys it to Cloudflare
Workers static assets (`wrangler.jsonc`).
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
   named dependency, recorded under [Dependencies](#dependencies). The
   build needs only `ssg`, Python 3's standard library and Chrome; keep
   it that way.
6. **Keep the gates.** Do not lower the contrast ratios, the 10/10
   quality gate or any `ssg audit` gate to make a build pass.

## The one command

```bash
make build
```

It checks colour contrast, builds with `ssg` and its quality gate,
verifies every `#fragment` and SRI hash, renders the social images and
runs `ssg audit`: what CI runs on every pull request and before every
deploy. CI pins ssg 0.0.77 by SHA-256.

## Dependencies

Following rlg's `docs/DEPENDENCIES.md` ("Adding one"): nothing lands
without the maintainer's explicit approval of that named dependency,
recorded here in the same change. An approval never covers a second
dependency; updating a pinned version for a fix is expected.

Approved 2026-11-28, for docs lint, supply-chain scoring and local hooks
(none is used by `make build`):

| Dependency | Pinned | Used in | Purpose |
| :--- | :--- | :--- | :--- |
| `reuse` | 6.3.0 (`pipx run`) | `quality-gate.yml` | `reuse lint`: REUSE licensing data |
| `codespell` | 2.4.3 (`pipx run`; hook `v2.4.3`) | `quality-gate.yml`, pre-commit | Spelling |
| `markdownlint-cli2` | action v25.1.0 `3ce8f712` (bundles 0.24.2); hook `v0.24.2` | `quality-gate.yml`, pre-commit | Markdown lint |
| `pre-commit` | hooks pinned by `rev` | `.pre-commit-config.yaml` | Local hooks |
| `pre-commit-hooks` | v5.0.0, as rlg pins it | pre-commit | File hygiene hooks |
| `gitleaks` | v8.24.0, as rlg pins it | pre-commit | Secret scan |
| `ossf/scorecard-action` | v2.6.0 `23f22cd4` | `scorecard.yml` | OpenSSF Scorecard |
| `actions/upload-artifact` | v7.0.2, at rlg's SHA | `scorecard.yml` | Keeps the Scorecard results |
| `github/codeql-action/upload-sarif` | v4.39.5, at rlg's SHA | `scorecard.yml` | Publishes Scorecard results to code scanning |

Required 2026-12-08 by the maintainer's website standard
(`WEBSITE-STANDARD.md` section 1: every site on Cloudflare Workers static
assets, deployed by GitHub Actions with `wrangler` pinned to an exact
version; the same pins as the portfolio's other sites). Deploy only, not
used by `make build`:

| Dependency | Pinned | Used in | Purpose |
| :--- | :--- | :--- | :--- |
| `wrangler` | 4.168.0 (`npx`, action input) | `deploy-cloudflare.yml` | Dry run and deploy of the Workers |
| `cloudflare/wrangler-action` | v4.1.3 `953926a2` | `deploy-cloudflare.yml` | Runs wrangler with the deploy token |

## Leave alone

- `public/` is build output and is gitignored; never edit or commit it.
  `docs/` holds only `WEBSITE-RUNBOOK.md`.
- `LICENSES/` holds only SPDX licence texts (`reuse lint`). The Prism
  theme files in `_layouts/` keep their MIT notice; see `THIRD-PARTY.md`.
- `LICENSE-*`, `KEYS.asc` (a copy of rlg's) and signing configuration
  change only when the task is explicitly about them.
- Published tags and releases are immutable.
