---
name: "rlg"
short_name: "rlg"
title: "Getting started with rlg: a first record | rlg"
description: "Add rlg to a Rust project, fire a structured record, choose a format and a level, and see where the record goes on macOS, Linux and others."
keywords: "rlg getting started, cargo add rlg, Rust structured logging example, rlg init"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Getting started"
headline: "Your first structured record"
lead: "From an empty Rust project to a JSON record in the system log, in one file."
nav_docs: "true"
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
## What do I need?

Rust 1.89.0 or newer: rlg's declared minimum supported Rust version, which CI
builds every library and binary on. rlg uses the 2024 edition. The native
sinks need macOS or Linux; elsewhere, including Windows, rlg writes to
standard output.

## How do I add it?

```bash
cargo add rlg
```

or in `Cargo.toml`:

```toml
[dependencies]
rlg = "0.0.23"
```

One Cargo feature is on by default: `config`, which loads a `Config` from TOML
files and the environment. The [API guide](/guide/#cargo-features)
lists every feature of every crate.

## How do I write a record?

```rust
use rlg::log::Log;
use rlg::log_format::LogFormat;

fn main() {
    // Keep the guard for the life of the program: dropping it flushes
    // pending records and stops the background thread.
    let _guard = rlg::init().unwrap();

    Log::info("User authenticated")
        .component("auth-service")
        .with("user_id", 42)
        .format(LogFormat::JSON)
        .fire();
}
```

`Log::info` starts a record; `Log::trace`, `debug`, `verbose`, `warn`,
`error`, `fatal` and `critical` start one at another level. `.with` adds an
attribute of any type that serialises to JSON, and `.fire()` hands the record
to the background thread.

## Where does the record go?

To the platform's log. On macOS, read it with `log show --last 1m`; on Linux,
with `journalctl -t <your-binary>`: rlg sends the program name as
`SYSLOG_IDENTIFIER`. To see records on standard output while you work, set
`RLG_FALLBACK_STDOUT=1`:

```bash
RLG_FALLBACK_STDOUT=1 cargo run
```

```json
{"Attributes":{"caller":"src/main.rs:13","user_id":42},"Component":"auth-service","Description":"User authenticated","Format":"JSON","Level":"INFO","SessionID":1,"Timestamp":"2026-10-26T14:48:05.812932000Z"}
```

The `caller` attribute records the file and line that called `fire()`.

## How do I set the level and the default format?

Use the builder instead of `rlg::init()`:

```rust
use rlg::log_format::LogFormat;
use rlg::log_level::LogLevel;

let _guard = rlg::builder()
    .level(LogLevel::WARN)
    .format(LogFormat::Logfmt)
    .init()
    .expect("rlg is already initialised");
```

The builder's format applies to records from the `log` facade; without
one, they are logfmt on a terminal and JSON in a pipe or a file. A record you build yourself keeps the format you give it, and is
written as `MCP` if you give none. `RUST_LOG=debug` sets the level without a
code change.

## Do my log and tracing calls still work?

Yes. `rlg::init()` installs rlg behind the `log` facade and as the `tracing`
subscriber, so existing `log::warn!` and `tracing::info!` calls are written
through rlg too.

## Where next?

- The [API guide](/guide/) for levels, formats, configuration and
  Cargo features.
- The [migration guide](/migration/) if you are coming from `log`, `slog` or
  `tracing`.
- The [user manual](https://docs.rustlogs.com/manual/index.html) and the API reference
  on [docs.rs](https://docs.rs/rlg).
