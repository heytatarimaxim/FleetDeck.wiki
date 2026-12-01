# Script Library (`/scripts`)

FleetDeck includes a persistent PowerShell playbook library and multi-PC runner, plus a `Scripts` tab inside the Live Console modal.

## Playbooks & Categories

- **Storage:** Saved in `server/scripts.json` and execution logs in `server/script_runs.json`.
- **Categories:** Playbooks can be tagged with a `category` and filtered in `/scripts` using the category dropdown.
- **Execution:** On Windows endpoints, `agent/agent.py` prepends `$ProgressPreference = 'SilentlyContinue'` (to suppress CLIXML progress noise) and runs the script via `powershell.exe -NoProfile -ExecutionPolicy Bypass -EncodedCommand` (UTF-16LE).

## Targeting Modes

- **Single PC:** Run a playbook on one specific online device.
- **Selected:** Check multiple devices in the target list.
- **Tag:** Target all online devices sharing a FleetDeck tag.
- **All Online:** Dispatch across every currently connected endpoint.

## Live Console `Scripts` Tab

Open any device's Live Console and switch to the `Scripts` tab (`#terminal-scripts-view`) to run saved playbooks directly against that endpoint without leaving the console.
