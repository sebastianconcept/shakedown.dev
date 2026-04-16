---
title: Glossary
draft: true
weight: 30
---

Terms will track the book and crate; definitions here are short placeholders.

| Term | Meaning |
|------|--------|
| **Scenario** | A bounded test run: provision → readiness → seed → run → assert → teardown. |
| **Context** | Scenario-scoped handle (`Context`) for resources and assertions. |
| **Service under test (SUT)** | Your application image and config exercised through real I/O. |
| **Resource** | Infrastructure dependency (e.g. Kafka, Postgres) managed by the harness. |
| **Evidence** | Structured output (verdicts, timelines, reports) you can attach to reviews or incidents. |
| **Progressive confidence** | Adopt deeper realism (clusters, faults, load) in stages without changing the core model. |
