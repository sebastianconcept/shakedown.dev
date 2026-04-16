---
title: "FAQ"
description: "Short answers to common Shakedown questions."
summary: ""
date: 2026-04-16T12:00:00+00:00
lastmod: 2026-04-16T12:00:00+00:00
draft: false
weight: 20
toc: true
---

## Is Shakedown only for Rust services?

Shakedown orchestrates **containers and infrastructure** from Rust tests. Your service under test can be any image you provide; the test harness is Rust-first.

## Do I need Docker for every test?

No — start with paths that avoid a container runtime (e.g. in-memory SQLite scenarios) and add Docker-backed resources when you need them.

## Can I run scenarios in CI?

Yes — design for CI is a first-class story; see the crate repo for recipes (GitHub Actions, nextest, reports).

## Mock vs real dependencies?

Use **real** infrastructure where you need proof; use **mocks** for external systems you do not own. The guide explains when each earns its keep.
