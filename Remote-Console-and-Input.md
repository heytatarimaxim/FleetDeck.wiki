# Remote Console and Input

## Video and Bandwidth Scaling

- **Active inspection stream**: `agent/agent.py` streams at up to `60 FPS` (`1920x1080` cap, JPEG quality `65`) or optional WebRTC H.264 when `aiortc` is installed.
- **Fleet grid thumbnails**: Capped to `854x480` at `8 FPS` / JPEG quality `55` on the agent and throttled by the hub (`GRID_THUMBNAIL_INTERVAL_MS = 200`).
- **Stream demand gating (`stream_demand`)**: Agents pause video and WASAPI audio capture when no browser viewer is subscribed.
- **Backpressure control (`server/server.js`)**: Viewer sockets drop frames past `512 KB` buffered (`VIEWER_MAX_BUFFER_BYTES`) and close stalled viewers past `8 MB` (`VIEWER_KILL_BUFFER_BYTES`).

## Keyboard, Mouse, and Touch

- Desktop mouse movement, clicks, wheel scroll, and physical keyboard events forward over WebSocket (`input_mouse`, `input_key`, `input_reset`).
- Built-in OS shortcut buttons inside the console send `Win`, `Win+R`, `Alt+Tab`, `Ctrl+Shift+Esc`, `Win+D`, `Win+E`, `Win+L`, `Ctrl+C`, `Ctrl+V`, and `Ctrl+Alt+Del`.
- Mobile clients support touch gestures and hidden soft-keyboard input (`#mobile-kbd-input`).

## Interactive ConPTY PowerShell

The console side panel includes an interactive `xterm.js` terminal backed by Windows ConPTY (`ConPTY` PTY allocation in `agent/agent.py`) rather than one-shot subprocess commands.

## Clipboard Sync

Both HTTP and HTTPS contexts support manual text sync (`Send to PC` / `Pull from PC`) using native Windows `CF_UNICODETEXT` Win32 clipboard APIs.

## Device Aliases, Tags, Notes, and Support Chat

- **Metadata (`server/device_meta.json`)**: Technicians and admins can edit a device's friendly alias, color tags (`blue`, `emerald`, `amber`, `rose`, `violet`, `indigo`, `slate`), and shared notes from the `/fleet` grid (`PUT /api/devices/:id/meta`). `/fleet` supports searching and filtering by tag.
- **On-Screen Support Chat**: The console `Chat` tab sends live messages that open a topmost Tkinter window on the user's Windows screen (with Win32 `MessageBoxW` fallback) so technicians and end users can message back and forth during a session.
