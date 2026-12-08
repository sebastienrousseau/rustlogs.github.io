---
name: "rlg"
short_name: "rlg"
title: "Contributing to rlg: set-up, checks, commits | rlg"
description: "How to contribute to rlg: the development set-up, the checks every pull request passes, signed commits and how contributions are licensed."
keywords: "contribute to rlg, rlg pull request, rlg contributing guide"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Contributing"
headline: "Contributing to rlg"
lead: "A summary of the project's contributing guide; the guide in the repository is the reference."
brand_name: "rlg"
brand_id: "rlg"
logo_url: "/logo.svg"
product_description: "Near-lock-free structured logging for Rust: a 65,536-slot ring buffer, formatting on a background thread, 14 output formats and native os_log and journald sinks."
product_os: "Linux, macOS, Windows"
product_language: "Rust"
product_version: "0.0.23"
product_license: "[\"https://www.apache.org/licenses/LICENSE-2.0\", \"https://opensource.org/licenses/MIT\"]"
repo_url: "https://github.com/sebastienrousseau/rlg"
package_url: "https://crates.io/crates/rlg"
api_docs_url: "https://docs.rs/rlg"
author_type: "Person"
author_name: "Sebastien Rousseau"
author_url: "https://sebastienrousseau.com/"
author_same_as: "[\"https://github.com/sebastienrousseau\"]"
footer_feature_1_anchor: "logging-off-the-calling-thread"
footer_feature_1_label: "Off-thread logging"
footer_feature_2_anchor: "fourteen-output-formats"
footer_feature_2_label: "Output formats"
footer_feature_3_anchor: "native-sinks"
footer_feature_3_label: "Native sinks"
footer_feature_4_anchor: "redacting-secrets-and-personal-data"
footer_feature_4_label: "Redaction"
footer_feature_5_anchor: "export-to-opentelemetry"
footer_feature_5_label: "OpenTelemetry export"
footer_feature_6_anchor: "logs-for-ai-agents-over-mcp"
footer_feature_6_label: "MCP server"
manual_url: "https://docs.rustlogs.com/manual/index.html"
manual_label: "User manual"
api_docs_label: "API reference on docs.rs"
package_label: "rlg on crates.io"
repo_label: "Source on GitHub"
copyright_year: "2026"
copyright_url: "https://sebastienrousseau.com/"
copyright_holder: "Sebastien Rousseau"
licence_note: "rlg is free software under the Apache License 2.0 or the MIT licence, at your option."
footer_tagline: "Made with ❤️ in London."
nav_feature_1_anchor: "logging-off-the-calling-thread"
nav_feature_1_title: "Off-thread logging"
nav_feature_1_desc: "A ring buffer on the caller, formatting in the background."
nav_feature_2_anchor: "fourteen-output-formats"
nav_feature_2_title: "14 output formats"
nav_feature_2_desc: "JSON, ECS, GELF, OTLP, logfmt and more."
nav_feature_3_anchor: "redacting-secrets-and-personal-data"
nav_feature_3_title: "Redaction"
nav_feature_3_desc: "Cards, tokens and emails scrubbed before they are written."
nav_feature_4_anchor: "logs-for-ai-agents-over-mcp"
nav_feature_4_title: "MCP server"
nav_feature_4_desc: "Log files as tools for AI agents."
nav_start_desc: "Add the crate and write a first record."
nav_guide_desc: "Records, levels, formats and Cargo features."
nav_migration_desc: "From log, slog, tracing or an older rlg."
nav_performance_desc: "What fire() costs on the calling thread."
form_origin: "https://formspree.io"
---
## Setting up

```bash
git clone https://github.com/sebastienrousseau/rlg.git
cd rlg
cargo check --all-features
```

rlg targets Rust 1.89.0 and the 2024 edition. On macOS, run the integration
tests with `RLG_FALLBACK_STDOUT=1` to skip the `os_log` call.

## What every pull request passes

```bash
cargo fmt --check
cargo clippy --all-features --tests --benches -- -D warnings
cargo test --all-features
```

`make verify` runs everything CI runs on a pull request.

- A change in behaviour comes with tests in the same pull request, and a bug
  fix with a test that fails without it. Line coverage stays at 95% or more.
- Changes to the engine also run under Miri and Loom; untrusted-input
  parsers have fuzz targets; a new dependency must pass `cargo vet`.
- Production functions stay within the complexity ceilings: cyclomatic 10,
  cognitive 15, Halstead difficulty 30, 60 lines, and 500 lines per file.

## Signed commits and conventions

Every commit in a pull request must be cryptographically signed; unsigned
commits are rejected. Commit messages follow
[Conventional Commits](https://www.conventionalcommits.org/), with types such
as `feat`, `fix`, `perf`, `docs`, `test` and `ci`. Branch from `main`, for
example `feat/short-name`, keep one concern per commit, and explain why in the
pull request.

Security problems go through the private channel on the
[security page](/security/), never a public issue. The full guide, with the
Miri, Loom, Kani and fuzzing commands, is
[CONTRIBUTING.md](https://github.com/sebastienrousseau/rlg/blob/main/CONTRIBUTING.md).

## Licence of contributions

By contributing you agree that your work is dual-licensed under Apache-2.0 or
MIT, matching the project.

## Improving this website

The source of rustlogs.com is in the
[rustlogs.github.io repository](https://github.com/sebastienrousseau/rustlogs.github.io).
Report a mistake on the site there, or through the [contact page](/contact/).
