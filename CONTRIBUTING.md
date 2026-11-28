<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Contributing to rustlogs.com

This repository is the source of <https://rustlogs.com/>, the website
of [rlg](https://github.com/sebastienrousseau/rlg). Changes to the
library itself go to rlg; its
[contributing guide](https://github.com/sebastienrousseau/rlg/blob/main/CONTRIBUTING.md)
is the full reference for the project's policies.

## Facts come from rlg

Every statement about rlg on the site must be true of the rlg
repository at the version the site names: its source first, then its
CHANGELOG, README, `SECURITY.md` and `docs/`. When they disagree, the
source wins. Nothing is illustrative: a number, a flag or a code
sample on the site must be one rlg has.

## Making a change

1. Branch from the active release branch, `feat/v<next-version>`.
2. Edit `_posts/` (content), `_layouts/` (markup and styles) or
   `scripts/` (build checks).
3. Run `make build`. It must pass; see [`DEVELOPMENT.md`](DEVELOPMENT.md)
   for what it checks.
4. Commit with a [Conventional Commits](https://www.conventionalcommits.org/)
   subject (`docs:`, `fix:`, `feat:`, `build:`, `ci:`, `chore:`), one
   concern per commit.

Every commit must be cryptographically signed (SSH or GPG) and carry a
`Signed-off-by:` line (`git commit -S -s`). Unsigned commits are not
merged. The maintainer's keys are in [`KEYS.asc`](KEYS.asc).

No new dependency of any kind (GitHub Action, tool installed by CI,
npm or pip package) is added without the maintainer's explicit
approval; see [`AGENTS.md`](AGENTS.md).

## Reporting a mistake on the site

Open an issue with the page URL and what is wrong, or use the
[contact page](https://rustlogs.com/contact/). Security problems go
through [`SECURITY.md`](SECURITY.md), never a public issue.

## Licence of contributions

By contributing you agree that your work is dual-licensed under
Apache-2.0 or MIT, matching the repository.
