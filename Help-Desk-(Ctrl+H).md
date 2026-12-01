# Help Desk (Ctrl+H)

Introduced in `v2.8.0`, users on enrolled Windows PCs can open a help request directly from their desktop, and technicians can triage and reply from `/tickets`.

## 1. End-User Submission (`Ctrl+H`)

- `agent/agent.py` runs `start_help_hotkey_listener()` in the active user desktop session, registering global Windows hotkey `Ctrl+H` (`RegisterHotKey` virtual key `0x48`).
- Pressing `Ctrl+H` opens `open_request_help_dialog()` (`FleetDeck Request IT Help`), allowing the employee to enter a subject, priority (`low`, `normal`, `high`, `urgent`), and details.
- On submit (`ticket_submit`), `build_ticket_submit_payload()` attaches:
  - PC hostname and resolved LAN/host IP
  - Operating system string and currently logged-in Windows username
  - Current CPU and RAM utilization
  - Optional desktop snapshot captured at trigger time (`capture_ticket_snapshot_data_url()`)

## 2. Technician Queue (`/tickets`)

Only authenticated `technician` and `admin` users can view `/tickets` or call `/api/tickets*` (unauthenticated requests return `401`).

Inside `/tickets`, technicians can:
- Filter tickets by status (`All Tickets`, `Open Only`, `In Progress`, `Resolved`).
- View device diagnostics chips (`User`, `PC` with alias if set, `IP`, `OS`, `CPU/RAM`) and the attached desktop snapshot.
- Click **Connect Console** to jump straight into the remote screen/terminal modal for that machine.
- Change ticket status (`open`, `in_progress`, `resolved`) or delete a ticket.

Live ticket updates (`ticket_new`, `ticket_update`, `ticket_deleted`) sync to connected technicians over WebSocket and update the sidebar open-ticket counter.

## 3. Two-Way Notification Popups

- Sending a reply from `/tickets` calls `POST /api/tickets/:id/reply`, saves the message to `server/tickets.json`, and emits `ticket_reply` to the target agent if online.
- `agent/agent.py` handles `ticket_reply` inside `show_ticket_reply_notification()`, opening a topmost notification popup displaying the technician's reply alongside an inline input box so the employee can reply back (`ticket_user_reply`) directly into the ticket thread (falling back to Win32 `MessageBoxW` if Tk is unavailable).
