<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Governance

## Maintainer

rustlogs.com has a single maintainer, Sebastien Rousseau
([@sebastienrousseau](https://github.com/sebastienrousseau)), who also
maintains rlg and decides what is merged and released here.

## How decisions are made

- **Changes** reach `main` only through the one active release branch,
  `feat/v<next-version>`, and its single release pull request. CI
  (`make build`) must be green before a merge.
- **Releases** are in lockstep with rlg: since 0.0.22 the site shares
  rlg's version, and each release is a signed tag. See
  [`AGENTS.md`](AGENTS.md).
- The project's wider governance is
  [rlg's](https://github.com/sebastienrousseau/rlg/blob/main/GOVERNANCE.md).

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
