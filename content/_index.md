---
title: Shakedown
---

# Prove behavior against real infrastructure

The familiar pain is **tests pass, production breaks**: integrations, ordering, and real I/O never ran together the way production does. **Shakedown** is a Rust testing library for **progressive confidence** — scenarios against **real** databases and brokers where it matters, fast paths for the first win, and **structured evidence** when something fails so you can separate a real regression from a flaky harness.

## Three modes of confidence

- **Transfer confidence** — Ship and review bold changes with proof your teammates can replay (same checks in CI and locally).
- **Preserve confidence** — After an incident, reproduce the failure, fix it, and add a guard that shows it will not happen again.
- **Trust the result** — When a test goes red, tell harness noise from product bugs (where diagnostics support it).

**[Start with the quick start →](/quick-start/)** · **[Read the guide (draft) →](/guide/)** · **[API reference on docs.rs](https://docs.rs/shakedown)**
