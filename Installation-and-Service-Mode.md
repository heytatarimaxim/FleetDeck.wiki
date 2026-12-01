# Installation and Service Mode

## 1. Hub Startup

Run the Express and WebSocket hub on Linux or Windows:

```bash
cd server
npm install
node server.js
```

On first launch:
- An initial admin account is created in `server/users.json` (using `FLEETDECK_ADMIN_USER`, `FLEETDECK_ADMIN_EMAIL`, and `FLEETDECK_ADMIN_PASS` if set, or printing a generated password to stdout).
- An initial enrollment token is written to `server/tokens.json`.
- Persistent browser sessions are stored in `server/sessions.json`.

## 2. Automated Windows Agent Install

1. Open `http://<hub-ip>:3030` and sign in.
2. Open **Admin -> Enrollment Keys** (`/admin/keys`) to view or create a `fldk_live_*` enrollment token.
3. Run the one-liner on the target Windows PC:

```powershell
irm "http://<hub-ip>:3030/install.ps1?token=<enrollment-token>" | iex
```

Running PowerShell as Administrator allows `/install.ps1` to configure the `FleetDeckElevation` Windows service (`LocalSystem`) alongside the agent binary/script setup.

## 3. Manual Agent Launch

To run from Python directly without the installer script:

```powershell
cd agent
pip install -r requirements.txt
python agent.py --hub ws://<hub-ip>:3030 --token <enrollment-token>
```

CLI flags accepted by `agent/agent.py`:
- `--hub`: Hub WebSocket URL (`ws://...` or `wss://...`, defaults to `FLEETDECK_HUB`)
- `--token`: Enrollment token (`fldk_live_...`, defaults to `FLEETDECK_TOKEN`)
- `--service`: Run as the `LocalSystem` Windows Service orchestrator (`FleetDeckElevation`)
- `--elevated`: Worker flag launched in the active console session under `SYSTEM`

Optional packages in `agent/requirements.txt`:
- `soundcard` + `cffi`: WASAPI loopback audio streaming
- `aiortc` + `av`: WebRTC H.264 video pipeline

## 4. Service Mode, UAC, and Lock Screens

When running elevated via `--service`:
- Capture and input workers inspect the active console session via `OpenInputDesktop` and `SetThreadDesktop`, following transitions between `Default` and `Winlogon` desktops (UAC prompts and lock/login screens).
- `Ctrl+Alt+Del` triggers Windows Secure Attention Sequence (`SendSAS`).

## 5. OTA Agent Updates

Admins can push agent updates from **Admin -> Devices** (`/admin/devices`) via `POST /api/admin/ota/broadcast`, distributing the latest `agent.py` served by `/agent.py`.

## Restarting an Offline Agent (Windows)

If a Windows endpoint shows offline in FleetDeck, open **PowerShell as Administrator** on that machine and check the service:

```powershell
Get-Service FleetDeck* | Format-Table Name, Status, StartType
```

Restart the service to reconnect immediately:

```powershell
Restart-Service FleetDeckElevation
```

If the service is not installed or you need to see live stdout/errors, check running Python processes and run `agent.py` in the foreground:

```powershell
Get-CimInstance Win32_Process -Filter "Name like 'python%'" | Select-Object ProcessId, CommandLine
Test-NetConnection <HUB_IP> -Port 3030
```
