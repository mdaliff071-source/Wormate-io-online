# WormNova Arena Online

Cloudflare Worker + Durable Object multiplayer worm arena. The project is arranged for direct GitHub repository upload.

## Folder layout

- `worker.js` — WebSocket server and `GameRoom` Durable Object
- `wrangler.jsonc` — Cloudflare Worker, static assets, and Durable Object configuration
- `package.json` — Wrangler dependency and deploy scripts
- `README.md` — setup notes
- `public/` — website files, client code, server endpoint config, CSS, and game assets

## Deploy on Cloudflare

1. Upload the **contents** of this ZIP to the root of your GitHub repository. `worker.js`, `wrangler.jsonc`, and `package.json` must be at the repository root; keep the `public/` folder intact.
2. In Cloudflare Workers, connect the repository and use the included `wrangler.jsonc` configuration. Build command: `npm install`; deploy command: `npx wrangler deploy` (or use the `deploy` script).
3. The Worker name is `worm-online-arcade`. Its Asia endpoint is already set in `public/server-config.js` to `wss://worm-online-arcade.mdaliff071.workers.dev/ws?region=asia`.
4. After deployment, open `/health` on the Worker domain. A JSON response with `ok: true` confirms the Worker HTTP handler is responding; it does not by itself confirm the WebSocket room is working.

## Durable Object migration note

This config declares migration tag `v1` for the SQLite-backed `GameRoom` Durable Object. If Cloudflare has already applied a migration with this tag to this same Worker, do not change/replay migration history casually. Check the Worker's existing Durable Object migration history before deploying a changed configuration.

## Solo play

The server code does not require a second player to join. One player can enter the room and play alone; other players are optional.

## Regions

Only Asia is configured with an endpoint. Other region options remain blank until separate regional deployments are created.
