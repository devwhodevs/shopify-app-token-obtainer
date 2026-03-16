# shopify-app-token-obtainer

Single-file Node.js tool to obtain a Shopify offline access token. Not a production app — run once, grab the token.

## Setup

Requires: Node.js 18+, pnpm, `cloudflared`, `shopify` CLI (logged in).

```bash
pnpm install
cp .env.example .env        # fill in credentials
cp shopify.app.toml.example shopify.app.toml
shopify app config link --client-id <your_client_id>
```

## Environment

All config in `.env` (gitignored):

| Variable | Required | Description |
|----------|----------|-------------|
| `CLIENT_ID` | yes | Shopify app API key |
| `CLIENT_SECRET` | yes | Shopify app API secret |
| `SHOP` | yes | `your-store.myshopify.com` |
| `SCOPES` | no | Comma-separated scopes (default: `read_products`) |
| `PORT` | no | Server port (default: `3000`) |

## Architecture

- `server.js` — everything: HTTP server, OAuth flow, Cloudflare tunnel, Shopify CLI deploy
- No framework, plain `http`/`https` + `dotenv`
- Scopes, shop, credentials all come from `.env`
- `shopify.app.toml` is auto-updated on each run with the tunnel URL
- `shopify.app.toml` is gitignored — ship `.toml.example` instead

## Key decisions

- Cloudflare tunnel (free, no account) over ngrok
- `shopify app deploy --force` auto-pushes redirect URLs so no manual dashboard config needed
- No HMAC validation — local dev tool, not production
- Offline token requested by omitting `grant_options[]` from authorize URL

## Gotchas

- `application_url` in toml must be the tunnel root, NOT `/callback` — Shopify returns "misconfigured" otherwise
- `redirect_urls` in `[auth]` is where `/callback` goes
- `use_legacy_install_flow` should be `false` — managed install flow works fine
- `shopify.app.toml` must exist before `pnpm start` (the deploy step reads it)

## Commands

- `pnpm start` — the only command
