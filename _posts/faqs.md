---
name: "rlg"
short_name: "rlg"
title: "Frequently asked questions about rlg | rlg"
description: "Answers about rlg: its cost against tracing, keeping log and tracing calls, where records go, spans, Windows, API stability and the licence."
keywords: "rlg faq, rlg vs tracing, rlg windows, rlg spans, rlg crash, rlg licence"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "FAQ"
headline: "Frequently asked questions"
lead: "Short answers first; each links to the page with the detail where there is one."
nav_faqs: "true"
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
## What is rlg?

rlg, the RustLogs project, is a free, open-source structured logging library for Rust. `fire()` pushes a record into a ring buffer and returns; a background thread formats it in one of 14 formats and writes it to os_log on macOS, journald on Linux or standard output. See the [features](/features/).

## Is it faster than tracing?

On the calling thread it costs about the same: 598 ns against 591 ns for one record in a published CI run, and 947 ns against 1,117 ns with three attributes. The difference is that rlg has not formatted the record or written it yet, so your thread never waits on I/O. The [performance page](/benchmarks/) has the full table.

## Can I keep my log and tracing calls?

Yes. `rlg::init()` installs rlg behind the log facade and as the tracing subscriber, so existing `log::info!` and `tracing::info!` calls are written through rlg. See the [migration guide](/migration/).

## Where do my records go?

To os_log on macOS and journald on Linux, and to standard output elsewhere, including Windows, or on Linux when journald is not running. Set `RLG_FALLBACK_STDOUT=1` to send them to standard output. See [native sinks](/features/#native-sinks).

## Can a crash lose records?

Yes. Records wait in memory until the background thread writes them, so records still in the buffer when the process is killed are lost. Dropping the `FlushGuard` returned by `rlg::init()` writes them out.

## Does it work on Windows?

rlg builds on Windows, which CI checks, and writes to standard output there. There is no native Windows Event Log sink. Prebuilt rlg, rlg-report and `rlg-mcp` binaries are published for Windows.

## Does it support spans?

Yes, since 0.0.19, through `tracing`. With the `tracing-layer` feature, `RlgLayer` gives every record the fields of the spans in scope, the span name and path, and a `trace_id` and `span_id`. `RlgLayer::with_span_sink` receives every closed span, and rlg-otlp's `SpanExporter` sends them to an OpenTelemetry Collector's `/v1/traces`. Since 0.0.20, a root span with a W3C `traceparent` field joins that trace. You still create spans with `tracing`. See [span context](/features/#span-context-and-trace-export).

## Can an AI agent read my logs?

Yes, through the `rlg-mcp` server, which gives MCP clients tools to tail, filter and summarise log files, over stdio or HTTP. See [logs for AI agents](/features/#logs-for-ai-agents-over-mcp).

## Is the API stable?

No. rlg is at 0.0.x, so any release may break your build, and it has one maintainer. Breaking changes are marked in the CHANGELOG, and cargo-semver-checks runs on pull requests that change the crates.

## What does it cost, and under which licence?

Nothing. rlg is free software under the Apache License 2.0 or the MIT licence, at your option.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is rlg?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "rlg, the RustLogs project, is a free, open-source structured logging library for Rust. fire() pushes a record into a ring buffer and returns; a background thread formats it in one of 14 formats and writes it to os_log on macOS, journald on Linux or standard output."
      }
    },
    {
      "@type": "Question",
      "name": "Is it faster than tracing?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "On the calling thread it costs about the same: 598 ns against 591 ns for one record in a published CI run, and 947 ns against 1,117 ns with three attributes. The difference is that rlg has not formatted the record or written it yet, so your thread never waits on I/O."
      }
    },
    {
      "@type": "Question",
      "name": "Can I keep my log and tracing calls?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. rlg::init() installs rlg behind the log facade and as the tracing subscriber, so existing log::info! and tracing::info! calls are written through rlg."
      }
    },
    {
      "@type": "Question",
      "name": "Where do my records go?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "To os_log on macOS and journald on Linux, and to standard output elsewhere, including Windows, or on Linux when journald is not running. Set RLG_FALLBACK_STDOUT=1 to send them to standard output."
      }
    },
    {
      "@type": "Question",
      "name": "Can a crash lose records?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Records wait in memory until the background thread writes them, so records still in the buffer when the process is killed are lost. Dropping the FlushGuard returned by rlg::init() writes them out."
      }
    },
    {
      "@type": "Question",
      "name": "Does it work on Windows?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "rlg builds on Windows, which CI checks, and writes to standard output there. There is no native Windows Event Log sink. Prebuilt rlg, rlg-report and rlg-mcp binaries are published for Windows."
      }
    },
    {
      "@type": "Question",
      "name": "Does it support spans?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, since 0.0.19, through tracing. With the tracing-layer feature, RlgLayer gives every record the fields of the spans in scope, the span name and path, and a trace_id and span_id. RlgLayer::with_span_sink receives every closed span, and rlg-otlp's SpanExporter sends them to an OpenTelemetry Collector's /v1/traces. Since 0.0.20, a root span with a W3C traceparent field joins that trace. You still create spans with tracing."
      }
    },
    {
      "@type": "Question",
      "name": "Can an AI agent read my logs?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, through the rlg-mcp server, which gives MCP clients tools to tail, filter and summarise log files, over stdio or HTTP."
      }
    },
    {
      "@type": "Question",
      "name": "Is the API stable?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. rlg is at 0.0.x, so any release may break your build, and it has one maintainer. Breaking changes are marked in the CHANGELOG, and cargo-semver-checks runs on pull requests that change the crates."
      }
    },
    {
      "@type": "Question",
      "name": "What does it cost, and under which licence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nothing. rlg is free software under the Apache License 2.0 or the MIT licence, at your option."
      }
    }
  ]
}
</script>
