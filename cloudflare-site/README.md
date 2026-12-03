# Cloudflare static app bundle

This directory is the Cloudflare Worker asset root. Keep each app on its own route:

- `/` — Bytruvyus Motion Kit 86 · Live Walk & Side Menu (slate and green model palette)
- `/sailorman/` — SAYLORMAN Animation Table
- `/bytruvyus-purple/` — Bytruvyus Purple (the purple skeleton app)

Deploy only this directory as the Worker asset root. Do not deploy the Bitruvian.Human.Puppyt repository root to this Worker; the purple React app is mirrored here under its dedicated route.

Run the deploy command from the repository root. The root `wrangler.jsonc` points Wrangler at this directory, preventing the Vite `dist/` output from replacing the multi-app routes.

```sh
npx wrangler deploy
```
