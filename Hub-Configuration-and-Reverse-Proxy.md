# Hub Configuration and Reverse Proxy

## Environment Variables (`server/.env`)

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3030` | HTTP and WebSocket listen port |
| `FLEETDECK_PUBLIC_IP` | Auto-detected | Public host or domain printed in enrollment install snippets |
| `FLEETDECK_ADMIN_USER` | `admin` | Initial admin username created when `server/users.json` does not exist |
| `FLEETDECK_ADMIN_EMAIL` | `admin@localhost` | Initial admin email created on first boot |
| `FLEETDECK_ADMIN_PASS` | Random base64url | Initial admin password; printed to stdout once if omitted |
| `FLEETDECK_DEFAULT_TOKEN` | Random `fldk_live_*` | Initial enrollment token seeded into `server/tokens.json` |
| `FLEETDECK_SESSION_TTL_DAYS` | `30` | Persistent browser session lifetime in days |
| `FLEETDECK_ENABLE_DEMO` | Disabled (`true` enables) | Enables simulated `DEMO-WORKSTATION-01` demo node |

## Runtime JSON Files (Gitignored)

All persistent state lives under `server/` and is ignored by `.gitignore`:
- `server/users.json`: User accounts and PBKDF2 password hashes
- `server/sessions.json`: Persistent browser login sessions
- `server/tokens.json`: Agent enrollment tokens (`fldk_live_*`)
- `server/devices.json`: Known registered endpoints
- `server/device_meta.json`: Device aliases, color tags, and shared technician notes
- `server/tickets.json`: Help Desk ticket records and message threads

## Reverse Proxy (Nginx / Caddy)

When exposing FleetDeck outside a private LAN, terminate TLS in front of port `3030` and pass WebSocket upgrades plus `X-Forwarded-Proto: https` so `/install.ps1` generates `https://` and `wss://` agent commands automatically.

Example Nginx site block:

```nginx
server {
    listen 443 ssl http2;
    server_name hub.example.com;

    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3030;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```
