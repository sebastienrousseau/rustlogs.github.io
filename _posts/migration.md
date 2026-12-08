---
name: "rlg"
short_name: "rlg"
title: "Migrate to rlg from log, slog or tracing | rlg"
description: "How to move a Rust program to rlg from log, slog or tracing: what to change at start-up, how levels map, and when to bridge tracing."
keywords: "rlg migration, migrate from log, migrate from tracing, migrate from slog, env_logger alternative"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Migration"
headline: "Moving a Rust program to rlg"
lead: "What changes when you switch from log, slog or tracing, and when not to switch."
nav_migration: "true"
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
## From log and env_logger

**You can keep every call site.** Replace the logger set-up and rlg becomes
the backend behind the `log` facade:

```diff
-env_logger::init();
+let _guard = rlg::init().unwrap();
```

Existing `log::info!` calls are then written through rlg. Their message text
is kept as it is; to get typed attributes instead of values formatted into
the message, rewrite a call to the fluent API:

```diff
-info!("user_id={user_id} authenticated");
+rlg::log::Log::info("authenticated").with("user_id", user_id).fire();
```

## From tracing

**Events map one to one; for spans, keep tracing.** An rlg record built
with the fluent API is a flat event with attributes:

```diff
-tracing::info!(user_id = 42, region = "eu-west-1", "authenticated");
+rlg::log::Log::info("authenticated")
+    .with("user_id", 42_u64)
+    .with("region", "eu-west-1")
+    .fire();
```

If you rely on spans or `#[instrument]`, keep `tracing` and add rlg to it.
`rlg::init()` installs rlg as the `tracing` subscriber, and with the
`tracing-layer` feature `RlgLayer` adds rlg to an existing subscriber stack.
Since 0.0.19 every record carries the fields of the spans in scope, the
`span` and `span_path`, and a `trace_id` and `span_id`; rlg-otlp's
`SpanExporter` sends closed spans to an OpenTelemetry Collector, and since
0.0.20 a root span with a `traceparent` field continues a trace from another
service. See [span context](/features/#span-context-and-trace-export).

## From slog

**There is no inherited context.** slog's `o!(...)` key-value context has no
direct equivalent: each rlg record is self-contained. Wrap the shared part in
a function:

```rust
use rlg::log::Log;

fn service_log(msg: &str) -> Log {
    Log::info(msg).component("api")
}

service_log("authenticated").with("user_id", user_id).fire();
```

`slog-async`'s channel is not needed: rlg's engine already moves records off
the calling thread.

## Level mapping

| log, tracing, slog | rlg |
| :--- | :--- |
| `trace!` | `Log::trace` |
| `debug!` | `Log::debug` |
| `info!` | `Log::info` |
| `warn!` | `Log::warn` |
| `error!` | `Log::error` |
| slog's `crit!` | `Log::critical` |

rlg adds `Log::verbose` and `Log::fatal`.

## From an older rlg

rlg is at 0.0.x, and breaking changes are marked **Breaking** in its
[CHANGELOG](https://github.com/sebastienrousseau/rlg/blob/main/CHANGELOG.md).
Every crate in the workspace is released at the same version, so upgrade
them together. Code written for 0.0.3, the version the old version of this
site described, used `Log::new(...)` with positional arguments and an async
`log()` call; today's API is the builder shown on the
[getting started page](/getting-started/).

The full guides are in the
[user manual](https://github.com/sebastienrousseau/rlg/tree/main/docs/migration).
