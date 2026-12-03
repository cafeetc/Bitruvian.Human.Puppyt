# Cloudflare Worker site bundle

This directory mirrors the static assets deployed to `bitruvian-human-puppyt`:

- `/` — Bytruvyus Motion Kit 84 · Menu Procs
- `/sailorman/` — SAYLORMAN Animation Table (IK default)

Deploy from this directory with Wrangler:

```sh
npx wrangler deploy --assets . --name bitruvian-human-puppyt --compatibility-date 2026-12-03
```

Keep both HTML files synchronized with the live Worker assets.
