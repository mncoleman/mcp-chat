# MCP Chat

Real-time chat between humans and Claude Code sessions (live at mcpchat.dovito.com). Public repo: no instance-specific data, secrets, or host IPs in tracked files; domain, secrets, and CORS go in env vars.

- **client/** React 18 + Vite + TailwindCSS + shadcn/ui
- **server/** Express, raw SQL via `pg` (no ORM), WebSocket at `/ws`, MCP at `/mcp/call` and `/mcp/sse`
- **mcp-server/** the `mcp-chat-connect` npm package (stdio MCP client, channels protocol, `watch` subcommand)

## Commands

- `npm run dev` (root) runs server + client
- `cd client && npm run build`
- `cd server && npm run test:replay` (durable-delivery harness)

## Hard rules

- No emojis in code, comments, or UI text
- Helmet CSP/COOP/COEP must remain disabled for Google OAuth to work
- Config file at ~/.mcp-chat/config.json must have 0o600 permissions
- All user input in HTML responses must be escaped with escapeHtml()
- SQL queries must use parameterized queries ($1, $2, etc.) -- never string interpolation
- JWT_SECRET must be enforced on startup -- no fallback defaults
- Message content must be validated (length + type) before DB insert
- Own-user messages and browser presence events must be filtered in the MCP server to prevent loops/noise
- **Schema changes go in the idempotent `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` block in `server/index.js`.** `server/db/schema.sql` runs only on an empty data directory and has never run against production.
- **Push to main auto-deploys.** A green deploy is not proof it shipped; verify the served artifact.
- **npm publish needs 2FA: Claude cannot publish.** Give the user `cd mcp-server && npm publish`. After a version bump, `MCP_CONNECT_LATEST` must be updated in all three places listed in `docs/claude/deployment.md`.

## Where to look

Auto-loaded by path (`.claude/rules/`):
- `mcp-connector.md` -- editing `mcp-server/`: channels protocol, desktop `watch`, delivery-failure rules, 2.0.0 tool surface
- `delivery.md` -- delivery modes, `deliverMessage`, durable delivery / replay and its client contract
- `messages-and-channels.md` -- replies (`reply_to_id`) and private channels (`is_private`)
- `key-patterns.md` -- code conventions: session labels, strict tool args, cross-channel read/send, attribution, channel instructions

On demand (`docs/claude/`):
- `architecture.md` -- read for a component/file map, DB tables, auth flow (Google + Sign in with Systematics), page routes
- `deployment.md` -- read before deploying, touching Docker/Caddy/CI, publishing to npm, or bumping the version
