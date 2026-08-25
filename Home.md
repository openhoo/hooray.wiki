# Hooray

Hooray is a Rust security-analysis and policy-enforcement platform for projects, CycloneDX and SPDX 2.x SBOMs, archives, OCI layouts, and container image archives. It combines software-composition analysis, focused source and infrastructure checks, deterministic policy decisions, reports, history, an authenticated HTTP API, and persistent monitoring.

## Start here

- [[Installation and CLI|Installation-and-CLI]]
- [[Inputs and Analysis|Inputs-and-Analysis]]
- [[Policy and Exceptions|Policy-and-Exceptions]]
- [[Configuration]]
- [[HTTP API|HTTP-API]]
- [[Reports and Integrations|Reports-and-Integrations]]
- [[History, Baselines, and Monitoring|History-Baselines-and-Monitoring]]
- [[Persistence and Data Model|Persistence-and-Data-Model]]
- [[Security Boundaries and Troubleshooting|Security-Boundaries-and-Troubleshooting]]
- [[Development and Quality|Development-and-Quality]]

## Core guarantees

- Stable identifiers and deterministic ordering for inventories, findings, policies, and reports.
- Strict YAML/TOML configuration and policy parsing; unknown fields fail closed.
- Bounded request, file, archive, scanner, dependency-path, and report processing.
- Sensitive metadata and secret evidence are redacted in reports and API responses.
- SQLite-backed history, normalized findings, baselines, audit records, monitor targets, and alert delivery state.
- Clean enterprise CLI: the removed legacy positional scanner is not supported.

## Important boundaries

Hooray is not a compiler-complete data-flow SAST engine, malware feed, legal opinion, TLS terminator, or container runtime. See [[Security Boundaries and Troubleshooting|Security-Boundaries-and-Troubleshooting]].
