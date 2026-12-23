# fracst-gateway

A Cloudflare Worker that lets people render on your GPU server (on Modal or
fal.ai) with their own fracst keys (`fst_…`), which you can limit and revoke.
Your Modal or fal token stays here, as a secret. It relays the fracst
protocol unchanged.

```
bun install
bunx wrangler login
# in wrangler.jsonc: "UPSTREAM_URL": "wss://<workspace>--fracst.modal.run"
bunx wrangler secret put MODAL_KEY        # a Modal proxy auth token
bunx wrangler secret put MODAL_SECRET
# (or for fal: "FAL_APP": "<your-fal-user>/fracst" and FAL_KEY)
bunx wrangler secret put ADMIN_TOKEN
bunx wrangler deploy

FRACST_GATEWAY=https://fracst-gateway.<sub>.workers.dev FRACST_ADMIN_TOKEN=... \
  bun run keys create alice --minutes 600
```

See [docs/remote.md](../docs/remote.md#sharing-it-the-cloudflare-gateway)
for the whole setup, limits and local testing (`bun run dev`, `bun run smoke`).

- `src/index.ts`: routes, key checks, admin API.
- `src/session.ts`: the per-connection Durable Object that relays to the GPU.
- `src/registry.ts`: the Durable Object with keys, usage and open sessions.
- `scripts/keys.mjs`: key management from the command line.
