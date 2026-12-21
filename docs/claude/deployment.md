# Deployment, hosting, and npm publishing

## Deployment

Docker Compose: app (Node + built client), postgres, nginx (SSL termination + WebSocket upgrade), certbot (Let's Encrypt auto-renewal).

Configure via `.env`:
```
DB_PASSWORD=your_strong_password
JWT_SECRET=your_random_secret_at_least_32_chars
GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
APP_URL=https://your-domain.com
ALLOWED_ORIGINS=https://your-domain.com
```

Run `./deploy.sh` or `docker compose up -d app db`.

The bundled `nginx` and `certbot` services are **vestigial** in the Dovito deployment: TLS is terminated by a separate Caddy, and `docker-compose.override.yml` disables both with `profiles: disabled`. CI brings up only `app` and `db`.

### CI/CD

GitHub Actions workflow at `.github/workflows/deploy.yml`. Secrets: `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` (plus `TS_AUTH_KEY`, which is only needed while the target sits behind Tailscale).

Push to main -> SSH to the deploy host -> `git fetch` + `merge --ff-only` -> assert `HEAD` equals the commit this run is for -> docker build with `VITE_GOOGLE_CLIENT_ID` / `VITE_API_URL` build args -> `docker compose up -d app db` -> prune.

The script runs under `set -euo pipefail` and the FF-only merge and HEAD assertion are load-bearing, not decoration. Without them, the deploy reported success for weeks while rebuilding an old commit: the checkout had diverged from main (the public repo's history was rewritten), `git pull` refused to run, and the script's exit code was the last command's -- a successful `docker image prune`.

### Where it runs

`mcpchat.dovito.com` resolves to **Dovito-Droplet-1**, whose Caddy at `/opt/caddy-proxy/Caddyfile` reverse-proxies to the app. DNS lives at InMotion, not DigitalOcean.

The app and database run on **DovitoMCPServer1** as of 2026-08-11, migrated off the homeserver (which Caddy reached over Tailscale). So the cutover switch is one line in that Caddyfile, not a DNS record. Host IPs, SSH and psql details live in the local memory file `project-mcp-chat-infra.md`, not in this public repo.

Two things about that file: it is bind-mounted as a **single file**, so an edit that replaces the inode (`sed -i`, most editors) leaves the container reading the old content while `caddy reload` reports success. Write in place (`cat new > Caddyfile`). And `flush_interval -1` under the `reverse_proxy` must survive any edit -- it is what keeps `/mcp/sse` unbuffered.

The app binds to its VPC address on port 4000, not `0.0.0.0:4000`, deliberately: Docker's DNAT rules are traversed before ufw's INPUT chain, so a plain `4000:4000` mapping would publish it to the internet regardless of the firewall.

### npm package

Published as `mcp-chat-connect` on npm. To publish updates:
```bash
cd mcp-server && npm version patch && npm publish
```
Clients registered via `npx -y mcp-chat-connect@latest` (the recommended setup) auto-update on the next session. Anyone who did a global install instead updates with: `npm install -g mcp-chat-connect`

### User setup (on their machine)

```bash
# Registering via `npx -y ...@latest` runs the newest published version every session (no global install, no manual updates, no version drift).
claude mcp add -e MCP_CHAT_URL=https://your-domain.com -s user mcp-chat -- npx -y mcp-chat-connect@latest
alias claudechat='claude --dangerously-load-development-channels server:mcp-chat --dangerously-skip-permissions'
```

## npm Publishing

The `mcp-chat-connect` package requires 2FA for npm publish. Claude cannot publish directly. After bumping the version, provide the user with the terminal commands to publish:

```bash
cd mcp-server && npm publish
```

After every version bump, the `MCP_CONNECT_LATEST` value (what `/api/version` returns for the npm client's update notice) must be updated in **all** of these, since they shadow each other in this order (last wins):

1. `server/index.js` -- code default (`process.env.MCP_CONNECT_LATEST || '1.4.0'`); only used if nothing below is set.
2. `docker-compose.yml` -- compose fallback (`${MCP_CONNECT_LATEST:-1.4.0}`); used on the server when the env var is absent. This was the one that previously drifted and reported a stale version.
3. Server `.env` at `/opt/mcp-chat/.env` -- `MCP_CONNECT_LATEST=...`; overrides everything above. Update it and run `docker compose up -d app` to apply.

Keep all three in sync with the published package version. The `.env` value is authoritative in production; the compose default is the safety net if `.env` is ever missing the line.
