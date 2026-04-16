---
title: Troubleshooting
draft: true
weight: 10
---

Expand these from the crate’s `docs/` and README as adoption notes solidify.

## Docker / container engine

- Confirm Docker (or your OCI runtime) is running before tests that pull images.
- Check disk and daemon logs if pulls time out.

## Resources will not start

- Verify Cargo **features** match the resources you enabled (Kafka, Postgres, etc.).
- Align versions with the **edition pin** on the [Guide](/guide/) page.

## CI

- See the shakedown repo for `nextest`, JUnit, and JSON output patterns (draft cross-link TBD).

## Flaky tests

- Separate **essential** failures (your code) from **accidental** harness issues using diagnostics and timelines where the library provides them (see rustdoc for your version).
