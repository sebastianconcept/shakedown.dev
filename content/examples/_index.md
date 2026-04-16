---
title: Examples
draft: true
---

The **shakedown-example** repository is the runnable backbone for the book and guide: the book shows **snippets**; the repo holds **full tests** you can run locally and in CI.

## How to use it

- Clone [shakedown-example](https://github.com/sebastianconcept/shakedown-example) (often as a sibling to the `shakedown` crate if you use path dependencies).
- Each chapter maps to test files under `crates/examples/tests/` (see the book outline for paths like `ch02_kafka.rs`).
- Run commands use Cargo features for Kafka, Postgres, services, etc. — see the chapter **Companion** block in the guide for the exact invocation.

## Snippets vs full tests

- **Book / guide:** short, elided snippets focused on one idea.
- **Repo:** imports, feature flags, `#[ignore]` where needed, and full assertions.

If a snippet appears in the book, it should compile and run in the companion repo at the pinned edition.
