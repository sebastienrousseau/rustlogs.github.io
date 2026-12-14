---
name: "rlg"
short_name: "rlg"
title: "About rlg and its author, Sebastien Rousseau | rlg"
description: "Who builds rlg, and the facts about it: its crates, licence, minimum Rust version, latest release, versioning and security policy."
keywords: "rlg author, sebastien rousseau, RustLogs, rlg licence, rlg versions"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "About"
headline: "About rlg"
lead: "rlg is an open-source project by Sebastien Rousseau, published as RustLogs."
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
## Who builds rlg?

rlg is written and maintained by
[Sebastien Rousseau](https://sebastienrousseau.com/), on
[GitHub](https://github.com/sebastienrousseau) as sebastienrousseau. The
project is also known as RustLogs, the name of this site. Version 0.0.1 was
published on crates.io in February 2023.

## Project facts

| | |
| :--- | :--- |
| **Crates** | `rlg` and ten companion crates, all on crates.io |
| **Language** | Rust, 2024 edition |
| **Minimum Rust version** | 1.89.0 |
| **Licence** | Apache-2.0 or MIT, at your option |
| **Latest release** | [0.0.23](https://crates.io/crates/rlg/0.0.23), 28 November 2026 |
| **Source** | [github.com/sebastienrousseau/rlg](https://github.com/sebastienrousseau/rlg) |
| **User manual** | [docs.rustlogs.com/manual](https://docs.rustlogs.com/manual/index.html) |
| **API reference** | [docs.rs/rlg](https://docs.rs/rlg) |
| **Security policy** | [SECURITY.md](https://github.com/sebastienrousseau/rlg/security/policy) |

## How is it versioned?

rlg follows Semantic Versioning and is at 0.0.x, so under Cargo's rules every
release may be breaking. Breaking changes are marked **Breaking** in the
CHANGELOG, and that includes a change to the bytes a format produces for the
same record. All eleven crates are released together at the same version. A rise
in the minimum Rust version gets its own CHANGELOG entry with the reason.
This website is released in lockstep with the crates: rustlogs.com 0.0.23
describes rlg 0.0.23.
