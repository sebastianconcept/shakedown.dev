---
title: "Troubleshooting"
description: "Docker, resources, CI, and flakes — stubs to expand from the crate repo."
summary: ""
date: 2026-04-16T12:00:00+00:00
lastmod: 2026-04-16T12:00:00+00:00
draft: false
weight: 10
toc: true
---

Expand these from the crate’s `docs/` and README as adoption notes solidify.

## Docker / container engine

- Confirm Docker (or your OCI runtime) is running before tests that pull images.
- Check disk and daemon logs if pulls time out.

## Resources will not start

- Verify Cargo **features** match the resources you enabled (Kafka, Postgres, etc.).
- Align versions with the **edition pin** on the [Guide](/docs/guides/guide/) page.

## CI

- See the shakedown repo for `nextest`, JUnit, and JSON output patterns.

## Flaky tests

- Separate **essential** failures (your code) from **accidental** harness issues using diagnostics and timelines where the library provides them (see rustdoc for your version).
