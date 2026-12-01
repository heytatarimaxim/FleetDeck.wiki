# Duty Roster & Health Alerts

## Duty Roster (`onDuty`)

- **Sidebar Switch:** Technicians and admins can toggle between **On Duty** and **Leave Duty** from the sidebar (`POST /api/duty`).
- **Admin Control:** Admins can also toggle any member's duty state in `/admin/users` (`PATCH /api/admin/users/:id/duty`).
- **Routing Behavior:** Off-duty users do not receive `/tickets` queue items, ticket WebSocket pushes, health alert toasts, or alert emails.

## Health Alerts (`/admin/alerts`)

- **Thresholds:** Configure Low Disk (`disk` / `diskFreeGb` emitted by `agent/agent.py`), High CPU, and High RAM alert thresholds.
- **Alert History:** Paginated at 6 alerts per page with individual delete support.
- **Custom HTML Templates:** Built-in zero-dependency Node SMTP client (`net` + `tls`) sends styled HTML emails rather than plain text.

## Per-Profile SMTP Configurations

In `/admin/alerts` (`SMTP Configurations`), you can add multiple SMTP profiles and assign one or more **Purposes** per profile:

- **User Onboarding:** Sends login credentials when creating a new user in `/admin/users`.
- **Health Alerts:** Sends CPU/RAM/Disk threshold alerts to currently On-Duty emails.
- **Help Desk Tickets:** Sends ticket notifications.
