---
title: "Glossary"
description: "Terms used across Shakedown docs and the book."
summary: ""
date: 2026-04-16T12:00:00+00:00
lastmod: 2026-04-16T12:00:00+00:00
draft: false
weight: 30
toc: true
---

| Term | Meaning |
|------|--------|
| **Scenario** | A bounded test run: provision → readiness → seed → run → assert → teardown. |
| **Context** | Scenario-scoped handle (`Context`) for resources and assertions. |
| **Service under test (SUT)** | Your application image and config exercised through real I/O. |
| **Resource** | Infrastructure dependency (e.g. Kafka, Postgres) managed by the harness. |
| **Evidence** | Structured output (verdicts, timelines, reports) you can attach to reviews or incidents. |
| **Progressive confidence** | Adopt deeper realism (clusters, faults, load) in stages without changing the core model. |
