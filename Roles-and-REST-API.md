# Roles and REST API

## User Roles

- **Technician (`technician`)**: Access to `/fleet`, live console (screen, ConPTY terminal, clipboard, support chat), device alias/tag/note edits, and `/tickets` Help Desk queue & replies.
- **Administrator (`admin`)**: Full technician permissions plus `/admin/team`, `/admin/devices`, `/admin/keys`, `/admin/audit`, user/token management, OTA broadcasts, and device deletion.

## Web UI Routes

Served by Express (`server/public/index.html`) so browser refreshes preserve the active section:
- `/`, `/fleet`: Machine grid, tag filters, live stats
- `/tickets`: Help Desk ticket queue and conversation threads
- `/admin`, `/admin/team`, `/admin/devices`, `/admin/keys`, `/admin/audit`: Admin management panels

## HTTP API Endpoints

### Auth
- `POST /api/auth/login`: Sign in with username/email and password (`Bearer` token returned)
- `GET /api/auth/me`: Return authenticated user object (`authMiddleware`)
- `POST /api/auth/logout`: Revoke active session token

### Fleet & Metadata
- `PUT /api/devices/:id/meta`: Update alias, color tags, and shared technician notes (`authMiddleware`)
- `GET /install.ps1`: Serve dynamically populated Windows installation script (`?token=...`)
- `GET /agent.py`: Serve current `agent/agent.py` source for installs and OTA updates

### Help Desk (`authMiddleware`)
- `GET /api/tickets`: List Help Desk tickets sorted newest first
- `POST /api/tickets`: Create a ticket programmatically (`201`)
- `POST /api/tickets/:id/reply`: Append technician reply and push `ticket_reply` popup to online agent
- `PATCH /api/tickets/:id`: Update status (`open`, `in_progress`, `resolved`) or priority
- `DELETE /api/tickets/:id`: Delete ticket record

### Admin (`authMiddleware` + `adminOnlyMiddleware`)
- `GET /api/admin/users`, `POST /api/admin/users`, `DELETE /api/admin/users/:id`
- `GET /api/admin/tokens`, `POST /api/admin/tokens`, `DELETE /api/admin/tokens/:id`
- `GET /api/admin/devices`, `POST /api/admin/devices/demo`, `DELETE /api/admin/devices/:id`
- `POST /api/admin/ota/broadcast`
- `GET /api/admin/audit`
