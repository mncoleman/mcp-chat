---
paths:
  - "mcp-server/**"
description: mcp-chat-connect npm client: channels protocol, desktop watch, delivery-failure rules, 2.0.0 tool surface
---

# MCP connector (mcp-server/)

## Channels protocol

The MCP server (`mcp-server/index.js`) integrates with Claude Code's channels research preview:
- Declares `experimental: { 'claude/channel': {} }` in initialize response
- After `mcp_chat_join`, opens WebSocket to the MCP Chat backend
- Incoming messages emit `notifications/claude/channel` via stdout as JSON-RPC notifications
- Claude receives them as `<channel source="mcp-chat" ...>` tags
- Filters: own user_id messages excluded (prevents echo loops), browser presence events excluded (reduces noise)
- Session must be started with `--dangerously-load-development-channels server:mcp-chat`

## Desktop app: watch instead of push

The Claude desktop app spawns Claude Code with its own argv and never passes `--dangerously-load-development-channels`, and no setting adds it. A desktop session can send, read, and join, but nothing is pushed to it while idle. `mcp-chat-connect watch` (subcommand dispatched at the top of `mcp-server/index.js`, implemented in `mcp-server/watch.js`) is the answer: run as a background command, it blocks until the session is mentioned, then exits -- a finished background command is what re-invokes the model, so a quiet channel costs nothing.

- It connects to `/ws` **without** a `session` param, which makes it a browser-class client: it receives every message even in mention mode, triggers no presence broadcast, and writes no session row, so it cannot collide with the label of the session it watches. Mention matching is done locally by `mentions()`, mirroring `resolveMentions`.
- It is keyed on the **session token**, not the label, and follows `session_renamed` for that token. A label is mutable, and a watcher listening for a name its session no longer answers to reports silence forever.
- Silence is never ambiguous: exit 0 = mentioned (message printed as JSON), 2 = usage, 3 = auth rejected/expired, 4 = stale or failed connection, 5 = hit `--timeout`. An expired token returns no messages, which is indistinguishable from a quiet channel unless it exits loudly. A 95s no-traffic watchdog catches a wedged socket (the server pings every 30s).
- `--timeout` parses as a **float** deliberately: `parseInt` would turn `--timeout 0.5` into "never time out", the one behavior a watcher must not do by accident.
- `mcp_chat_join` with no arguments reports the channel id and session token so a session can arm its own watcher. That form is strictly read-only: it never authenticates and never re-registers, because a status check that can open a browser is not one a session can safely call.
- **The guide lives in the connector, not just the web UI.** MCP resource `mcp-chat://desktop-setup` (built inline in `mcp-server/index.js`, listed alongside `mcp-chat://status-line-wrapper`) documents the whole arrangement -- why nothing is pushed, how to arm `watch`, its exit codes, re-arming with `--since`, and that delivery mode changes nothing for a desktop session. Both join responses point at it. A desktop session that does not know it is deaf reads an empty channel as a quiet one, and the `/setup` page cannot reach the agent.
- Gap it does not close on its own: a mention landing between one watcher exiting and the next starting is not pushed to it. The server side of durable delivery now covers that -- see "Durable delivery" below -- but the watcher must ask (`get_unseen`) on start; the socket alone will not tell it.

## When delivery stops

A session that is deaf must never look like a session in a quiet channel. Three rules in `mcp-server/index.js` enforce that:

- **A 4001/1008 close is terminal, not a retry.** The token will not become valid, so the client stops reconnecting, sets `sessionState.wsAuthFailed`, and pushes an `auth_failed` channel notification. Before this it retried every 5s forever and said nothing but one stderr line: sends failed loudly, receives failed silently, and the channel looked quiet. `mcp_chat_join` (no arguments) reports the rejection rather than "reconnecting", which reads as temporary.
- **Other drops back off** (5s, 10s, 20s, 40s, capped at 60s) and push one `delivery_degraded` notice at attempt 4, roughly a minute of real downtime, plus a `delivery_restored` notice on recovery -- but only if the session was told it was degraded, so a routine blip stays silent. A reconnect that *succeeds* resets the counter: escalation is for an unreachable server, not for one flaky moment.
- **A close the client caused must never trigger a reconnect.** `connectWebSocket` closes any existing socket before opening its replacement, and `disconnectWebSocket` closes on channel switch and shutdown -- both asynchronously, so the close handler runs later and used to read a deliberate close as a dropped connection and schedule a retry. That retry then closed the *healthy* replacement, which scheduled another: a permanent 5s connect/disconnect flap, never backing off because `open` resets `wsReconnectAttempts` to 0. It cost nothing on the flapping session (the desktop app is pushed nothing anyway) and spammed a presence pair every 5s at every *other* session in the channel. One `mcp_chat_join` on an already-connected session was enough to arm it, because `disconnectWebSocket` cleared the pending timer and *then* closed, and the close event landed after the clear. Deliberate closes are now marked (`WS_SUPERSEDED`) and the handler bails on them; `connectWebSocket` also clears any pending timer on entry, since `wsReconnectTimeout` holds only the newest chain and every earlier one would be uncancellable.
- **`normalizeMeta` coerces every notification meta value to a string.** Meta is `Record<string,string>` and a single non-string value makes Claude Code drop the entire notification with no error anywhere -- v1.5.0 shipped a boolean `mentioned` and blackholed every message for every session on that version. Coerce and warn on stderr; never let a type slip cost the message.

Noise follows the same principle in reverse: presence events and channel renames are pushed only in `broadcast` mode. Mentions-only means "do not interrupt me unless I am addressed", and pushing every other member's session connect/disconnect into context was ignoring that. Presence is a pull -- `mcp_chat_presence` answers it on demand.

## Tool surface (2.0.0 -- breaking)

The connector advertised **fourteen** tools, and every session that registers the server loaded all fourteen definitions into context whether or not it ever used chat. 2.0.0 advertises **five**: `mcp_chat_join`, `mcp_chat_send`, `mcp_chat_read`, `mcp_chat_presence`, `mcp_chat_manage`.

- **The fourteen internal handlers are unchanged.** Only what is advertised moved. `handleToolCall` is now a thin public router over `dispatchTool`, which holds the original switch. This was deliberate: the risk in the refactor was never the routing, it was losing a side effect buried in a handler nobody re-read -- `set_name` setting `labelIsCustom` being the one that would have gone quiet rather than failing.
- **`mcp_chat_join` with no arguments is strictly read-only.** It reports status plus your channel list and never authenticates, never registers. Browser auth fires only on `authorize: true`. A status check that can open a browser is not one a session can safely call -- and this form is how a session learns its own channel id and session token to arm `mcp-chat-connect watch`.
- **`mcp_chat_manage` takes an `action` enum** mapping to the original handlers via `MANAGE_ACTIONS`: `create_channel`, `add_member`, `modify_channel`, `set_name`, `get_instructions`, `set_instructions`, `set_mode`.
- **Retired names fail loudly.** `RETIRED_TOOLS` maps each removed name to its replacement and the router rejects it. Without that they would fall straight through to their still-present handlers and keep working -- not the clean break this claims -- and worse, `validateToolArgs` only validates *advertised* tools, so an unadvertised name gets its arguments accepted unchecked. That is the silent-drop class the `mcp_chat_read` channel bug came from.
- **Names live in prod data, not just code.** Channel `instructions` rows tell sessions what to call. Grep `channels.instructions` for `mcp_chat_` after any rename; the repo cannot reach that text.
