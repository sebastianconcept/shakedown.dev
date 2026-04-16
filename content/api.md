---
title: API reference
draft: true
---

The **guide** teaches practice and patterns. **[docs.rs/shakedown](https://docs.rs/shakedown)** is the contract — every type, module, and feature flag as released.

Use this page as a **curated entry point**; link into docs.rs for details.

## Essentials (stub)

| Topic | Notes |
|-------|--------|
| Entry macro | `#[shakedown::test]` — scenario driver with resource list (see docs.rs for exact attributes). |
| Context | `Context` — scenario-scoped handle for resources and assertions. |
| Features | Enable Cargo features for Kafka, Postgres, SQLite, services, fault injection, load, etc. (full matrix in crate README). |
| Evidence | Structured verdicts and diagnostics — see rustdoc for types your version exports. |

## Links

- **[docs.rs — shakedown](https://docs.rs/shakedown)** — full API reference (all features in docs.rs metadata).
- **[crates.io](https://crates.io/crates/shakedown)** — published versions.
- **[Source](https://github.com/sebastianconcept/shakedown)** — examples and operator notes in the repo.
