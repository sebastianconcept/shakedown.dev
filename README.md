# Shakedown site

Source for the public site at **https://shakedown.dev** (canonical domain).

## URLs

| Path | Purpose |
|------|---------|
| `/` | Home — positioning and CTAs |
| `/quick-start/` | Fast path (draft until `draft: false`) |
| `/guide/` | Guide shell; mdBook output will replace/augment later |
| `/examples/` | Companion repo narrative |
| `/api/` | Curated API entry + links to docs.rs |
| `/help/` | Help hub |
| `/help/troubleshooting/`, `/help/faq/`, `/help/glossary/` | Stubs |
| `/blog/` | Posts (draft welcome post included) |

## Related repos

- **Crate:** `shakedown` — `Cargo.toml` sets `homepage = "https://shakedown.dev"`; API reference remains on [docs.rs](https://docs.rs/shakedown).
- **Guide content:** `shakedown-book` — built and deployed under this domain (typically `/guide/`).
- **Runnable examples:** `shakedown-example` — linked from the guide; not hosted as the main site.

## Stack

- **Generator:** [Hugo](https://gohugo.io/) (this repo is a Hugo project; `hugo.toml`, `content/`, `layouts/`).
- **Hosting:** [Cloudflare Pages](https://pages.cloudflare.com/) — static deploy of the `public/` build output.

## Local development

```bash
hugo server -D
```

`-D` includes pages with `draft: true` in front matter (most section pages are drafts until copy is approved). Omit `-D` to preview **production-like** output (home only until drafts are cleared).

Open the local URL Hugo prints (usually `http://localhost:1313/`).

**Hugo ≥ 0.146 layouts:** Put `baseof.html`, `home.html`, `list.html`, and `single.html` in **`layouts/` root** — not `layouts/_default/` (that layout is deprecated and can break or behave oddly with the home page). See [New template system](https://gohugo.io/templates/new-templatesystem-overview/). If the home page looks empty, stop the server, run `hugo --gc`, then `hugo server` again so picks up template moves.

**Styling:** `baseof.html` sets explicit `color` / `background` so text stays visible in light and dark mode (some browsers + `color-scheme` alone can yield unreadable contrast).

Production-like build (excludes drafts):

```bash
hugo --gc --minify
```

Preview build **with** all draft pages:

```bash
hugo --gc --minify -D
```

Output is written to `public/` (ignored by git).

## Cloudflare Pages

Configure the project in the Cloudflare dashboard (or `wrangler.toml` if you use Wrangler):

| Setting | Value |
|--------|--------|
| **Build command** | `hugo --gc --minify` (production). For preview branches that should show draft pages, use `hugo --gc --minify -D`. |
| **Build output directory** | `public` |
| **Root directory** | `/` (repository root) |

**Pin the Hugo version** so CI matches your machine. In Pages → Settings → Environment variables, set:

| Variable | Example |
|----------|---------|
| `HUGO_VERSION` | `0.154.5` (use the same minor line as local; see [Hugo on Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/)) |

This project uses standard Hugo templates only (no SCSS pipeline that requires **Hugo Extended**). If you later add SCSS/asset pipelines that need Extended, use a build image or install `hugo-extended` in a custom build command and document it here.

**Custom domain:** In Pages → Custom domains, add `shakedown.dev` (and `www` if you want). DNS for the zone should point at Cloudflare as [documented](https://developers.cloudflare.com/pages/configuration/custom-domains/); Pages will issue TLS.

## Deployment

Connect the Git repository to Cloudflare Pages, target your production branch, and use the table above. *(Fill in branch name and optional preview-branch policy when you create the Pages project.)*
