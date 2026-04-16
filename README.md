# shakedown.dev

Public documentation site for **Shakedown**, built with [Thulite](https://thulite.io/) and the [Doks](https://github.com/thuliteio/doks) theme.

## Prerequisites

- **Node.js** — LTS (see [`.nvmrc`](.nvmrc); CI should match with `NODE_VERSION`).
- **Hugo Extended** — same major line as Thulite expects; pin `HUGO_VERSION` in CI (e.g. Cloudflare Pages).

## Local development

```bash
npm install
npm run dev
```

Opens Hugo’s server (see terminal for the URL, usually `http://localhost:1313/`).

## Production build

```bash
npm run build
```

Runs `hugo --minify --gc` and writes to `public/`.

Preview the static output:

```bash
npm run preview
```

## Coming soon mode

In [`config/_default/params.toml`](config/_default/params.toml):

- `coming_soon = true` — minimal homepage messaging; feature blocks that push docs.rs/GitHub are hidden in [`layouts/home.html`](layouts/home.html). Set **`doks.navBarButton = false`** (already off while coming soon).
- When you launch the full experience: set `coming_soon = false` and **`doks.navBarButton = true`** so the primary CTA returns.

## Content layout

- **Docs** live under [`content/docs/`](content/docs/) (`/docs/...` URLs). Guides: [`content/docs/guides/`](content/docs/guides/), reference: [`content/docs/reference/`](content/docs/reference/), help: [`content/docs/help/`](content/docs/help/).
- **Blog** under [`content/blog/`](content/blog/).

Configuration is split under [`config/_default/`](config/_default/) (`hugo.toml`, `params.toml`, `menus/menus.en.toml`, `module.toml`, …).

## Deploy (Cloudflare Pages)

Per [Thulite — Cloudflare Pages](https://docs.thulite.io/guides/deploy/cloudflare/):

| Setting | Value |
|--------|--------|
| Build command | `npm run build` |
| Build output directory | `public` |
| Root directory | `/` (repository root) |

Set **environment variables** so versions match local builds:

| Variable | Purpose |
|----------|---------|
| `NODE_VERSION` | Align with `.nvmrc` (e.g. `22`) |
| `HUGO_VERSION` | Pin Hugo Extended (e.g. `0.154.5`) |

## Related repositories

- **This site:** [github.com/sebastianconcept/shakedown.dev](https://github.com/sebastianconcept/shakedown.dev) — source for shakedown.dev (clone with `git clone git@github.com:sebastianconcept/shakedown.dev.git`).
- **Crate:** [github.com/sebastianconcept/shakedown](https://github.com/sebastianconcept/shakedown) — `homepage` points at https://shakedown.dev
- **Book manuscript:** [github.com/sebastianconcept/shakedown-book](https://github.com/sebastianconcept/shakedown-book)
- **Examples:** [github.com/sebastianconcept/shakedown-example](https://github.com/sebastianconcept/shakedown-example)

## License

See [LICENSE](LICENSE) (MIT from Thulite scaffold; adjust attribution if you fork terms).
