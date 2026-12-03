# Cloudflare static app bundle

This directory mirrors the static assets deployed to `bitruvian-human-puppyt`. Each app stays on its own route:

- `/` — Bytruvyus Motion Kit 84 · Menu Procs
- `/sailorman/` — SAYLORMAN Animation Table
- `/bytruvyus-purple/` — Bytruvyus Purple, the purple skeleton app

Deploy only this directory as the Worker asset root. Do not deploy the Bitruvian.Human.Puppyt repository root to this Worker; the purple React app is mirrored here under its dedicated route.

```sh
npx wrangler deploy --assets . --name bitruvian-human-puppyt --compatibility-date 2026-12-03
```
