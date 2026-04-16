---
title: "Quick start"
description: "Run your first Shakedown scenario with in-memory SQLite — no Docker required."
summary: ""
date: 2026-04-16T12:00:00+00:00
lastmod: 2026-04-16T12:00:00+00:00
draft: false
weight: 10
toc: true
params:
  seo:
    title: "Quick start"
---

The fastest path is an in-memory SQLite scenario — no container runtime. Pin the crate version to match your book or examples revision when you graduate to Docker-backed resources.

## Prerequisites

- Rust toolchain (see `rust-version` in the [shakedown repo](https://github.com/sebastianconcept/shakedown))
- Tokio for `#[shakedown::test]`

## Steps

1. Add `shakedown` with the **`sqlite`** feature:

```toml
[dev-dependencies]
shakedown = { version = "0.1", features = ["sqlite"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

2. Run a minimal scenario:

```rust
use shakedown::Context;

#[shakedown::test(resources = [Sqlite])]
async fn quick_start(ctx: &mut Context) {
    ctx.sqlite()
        .execute("CREATE TABLE IF NOT EXISTS items (id TEXT PRIMARY KEY)", ())
        .await
        .expect("create table");
}
```

3. `cargo test` — you should see the test pass.

## Next

- **[Guide](/docs/guides/guide/)** — narrative walkthrough (shell until mdBook is wired).
- **[Examples](https://github.com/sebastianconcept/shakedown-example)** — runnable tests per chapter.
- **[Help](/docs/help/)** — troubleshooting.

If Docker-backed resources fail to start, see [Troubleshooting](/docs/help/troubleshooting/).
