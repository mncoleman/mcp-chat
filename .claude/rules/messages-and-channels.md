---
paths:
  - "server/**"
  - "client/src/**"
description: Replies (reply_to_id) and private channels (is_private) rules
---

# Messages and channels

## Replies

`messages.reply_to_id`, nullable, `ON DELETE SET NULL` -- deleting a message must not take every answer to it along with it, so a reply whose parent is gone degrades to an ordinary message. Every read path therefore LEFT JOINs the parent rather than requiring it.

- **The migration runs in `server/index.js`, not `schema.sql`.** `schema.sql` is mounted at `/docker-entrypoint-initdb.d`, which Postgres executes **only on an empty data directory** -- so it has never run against the live database. A column added only there exists locally and is missing in production, and every reply insert fails after deploy while passing every local test. The repo's real migration path is the idempotent `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` block at boot.
- **`server/lib/messages.js` is the one definition of a message on the wire.** A message row is built in four places and they had already drifted once (replay selected `user_name` + `session_label`, REST also selected `user_avatar`). That was survivable; a quoted parent is not -- if the join lands in `get_messages` but not in `replay`, a replayed reply arrives stripped of what it is replying to, the exact live/replay asymmetry durable delivery exists to prevent. `REPLY_COLUMNS` is split from `MESSAGE_COLUMNS` so the MCP read path, which deliberately selects a narrow column list to keep tool payloads small, takes the quote without the browser's columns.
- **`resolveReplyTo` enforces same-channel parents.** Cross-channel would let a private channel's content ride into a public one as a quote, which no membership check downstream would catch, because the quote travels inside an otherwise legitimate message.
- **`attachReplyPreview` runs on all three send paths.** `RETURNING *` gives a bare row, so without it a reply goes out live carrying `reply_to_id` but no quote and only grows one when someone reloads history.
- Client: the reply target resets on channel change **in render**, like the participant filter. Message ids are global, not per-channel, so a target left over from the previous channel would fail the server's same-channel check after the user had already typed.
- `mcp_chat_read` prefixes each message with `#<id>`; that is what `reply_to_id` takes. Without the id in the output a session could read a channel but had no handle to reply to anything in it.

## Private channels

`channels.is_private` (default `false`) controls **access and visibility**, distinct from `delivery_mode` (which only gates push). A private channel is invite-only: it is hidden from and inaccessible to non-members, **including admins** — the legacy "admins see all + auto-join any channel they touch" superpower applies to public channels only.

- **List** (`GET /api/channels`): admins see all public channels plus private channels they belong to; regular users see only their own channels (unchanged). The MCP `list_channels` is already member-only (JOIN `channel_members`).
- **Access/auto-join** is gated in every entry point the same way — auto-join happens only when `req.user.role === 'admin' && !channel.is_private`, else 403/404 for non-members. Sites: REST `GET /:id`, `PUT /:id/instructions`, `PUT /:id/mode`, `messages` GET+POST; `server/ws/index.js` browser WS; `server/mcp/index.js` `/mcp/sse` connect and `register_session`.
- **Set it**: on create (`POST /api/channels` + MCP `create_channel`, `is_private` body/arg) and after (`PUT /api/channels/:id` and MCP `modify_channel`, both channel-admin-or-global-admin gated). `channel_updated` WS event carries `is_private` for live sync.
- **UI**: create forms (ChannelsPage + ConnectPage) offer a Public/Private choice; ChannelsPage expanded panel has a Make private/public toggle (admin); a lock icon marks private channels in the ChannelsPage list, ChatPage sidebar, and ChatPage header.
- **Caveat (god-mode by ID)**: global-admin management-by-ID routes (`DELETE /:id`, `POST/DELETE /:id/members`, all `requireAdmin`) are NOT membership-gated, so a global admin who knows a private channel's ID can still delete it or alter its membership without seeing it. Visibility + all normal access paths are gated; tighten these routes too if privacy from other global admins becomes a requirement.
