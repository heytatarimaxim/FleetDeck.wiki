# FleetDeck Wiki

FleetDeck is a self-hosted remote desktop and fleet management tool for Windows endpoints, built on a single-file Node.js hub (`server/server.js`), a browser UI (`server/public/index.html`), and a Python Windows agent (`agent/agent.py`). Current release: `v2.10.3`.

## Architecture Overview

| Component | File | Purpose |
|---|---|---|
| Hub & Relay | `server/server.js` | Express HTTP API, static UI host, WebSocket relay (`ws`), JSON state persistence |
| Technician Web UI | `server/public/index.html` | Device grid (`/fleet`), Help Desk (`/tickets`), Admin panel (`/admin/*`), live screen + ConPTY terminal modal |
| Endpoint Agent | `agent/agent.py` | Windows screen/audio capture, native Win32 input & clipboard, ConPTY PowerShell, `Ctrl+H` help request dialog |

Agents open an outbound WebSocket connection to the hub using an enrollment token (`--token`), so endpoints do not need open inbound firewall ports.

## Wiki Pages

- [[Installation and Service Mode]]
- [[Remote Console and Input]]
- [[Help Desk (Ctrl+H)]]
- [[Script Library]]
- [[Duty Roster and Health Alerts]]
- [[Hub Configuration and Reverse Proxy]]
- [[Roles and REST API]]
