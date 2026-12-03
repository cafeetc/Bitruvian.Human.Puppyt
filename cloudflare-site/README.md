# Cloudflare Worker site bundle

This folder mirrors the static assets deployed at:

- `/` — Motion Kit 80
- `/sailorman/` — Sailorman animation app

Deploy from this folder with Wrangler:

```sh
npx wrangler deploy --assets . --name bitruvian-human-puppyt --compatibility-date 2026-12-03
```

Keep both `index.html` files synchronized with the deployed Worker assets.
