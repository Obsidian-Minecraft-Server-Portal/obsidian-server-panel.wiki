# Host & Monitoring API

This page covers system monitoring, Java runtime management, panel settings, the self-updater, persistent actions, broadcast updates, and notifications.

## Host Info

Under `/api/host/` (public -- no authentication required).

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/host/info` | Get system information snapshot |
| GET | `/api/host/resources` | SSE stream of real-time system resources |

### System Resources (SSE)

**`GET /api/host/resources`**

Server-Sent Events stream that periodically sends system resource data:
- CPU usage (per-core and total)
- RAM usage (used, total, percentage)
- Disk usage (per-volume)
- Network throughput (bytes in/out)
- Per-server resource usage (CPU and RAM for running Minecraft server processes)

Data is collected via the `sysinfo` crate.

---

## Java Management

Under `/api/java/` (requires authentication).

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/java/` | List installed Java runtimes |
| POST | `/api/java/install/{version}` | Install a Java runtime (SSE progress) |
| DELETE | `/api/java/{version}` | Delete an installed Java runtime |
| GET | `/api/java/auto-detect` | Detect system-installed Java runtimes |
| GET | `/api/java/versions` | Get Java-to-Minecraft version mapping |

### Install Java (SSE)

**`POST /api/java/install/{version}`**

Downloads and installs the specified Java version. Returns an SSE stream with download progress events (bytes downloaded, total size, percentage).

The Java version map (which Java version works with which Minecraft version) is refreshed daily via a background scheduler.

### Source Files
- `src-actix/java/java_endpoint.rs`
- `src-actix/java/versions.rs` -- Platform detection, version mapping

---

## Settings

Under `/api/settings/` (requires authentication with `Admin` or `ManageSettings` permission).

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/settings` | Get current panel settings |
| PUT | `/api/settings` | Update panel settings |
| POST | `/api/settings/validate` | Validate settings without saving |

See [Configuration](Configuration) for the settings schema and validation rules.

Changing the Java directory triggers automatic migration of installed runtimes (blocked if servers are running). Settings changes that affect the port are stored but require a restart to take effect.

### Source Files
- `src-actix/settings/settings_endpoint.rs`
- `src-actix/settings/settings_data.rs`

---

## Panel Updater

Under `/api/updater/` (requires authentication).

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/updater/check` | Check for available panel updates |
| GET | `/api/updater/latest` | Get the latest release info |
| POST | `/api/updater/download` | Download the latest update |
| POST | `/api/updater/apply` | Apply a downloaded update |

The updater fetches releases from GitHub and matches platform-specific binaries using OS/architecture detection (supports Windows x64/x86, Linux x64/ARM64, macOS x64/ARM64).

### Source Files
- `src-actix/updater/updater_endpoint.rs`
- `src-actix/updater/updater_data.rs`

---

## Persistent Actions

Under `/api/actions/` (requires authentication).

Actions track long-running operations (uploads, archive creation, extraction) with progress and status.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/actions` | List all actions for the current user |
| GET | `/api/actions/{id}` | Get a specific action |
| GET | `/api/actions/tracker/{tracker_id}` | Get action by tracker ID |
| DELETE | `/api/actions/{id}` | Delete a specific action |
| DELETE | `/api/actions` | Clear all completed/failed actions |
| POST | `/api/actions/{id}/cancel` | Cancel a running action |

### Action Types
- `Upload` -- File upload operations
- `Archive` -- Archive creation
- `Extract` -- Archive extraction

### Action Statuses
- `Pending` -- Not started
- `InProgress` -- Currently running (with progress percentage)
- `Completed` -- Finished successfully
- `Failed` -- Failed with error message
- `Cancelled` -- Cancelled by user

### Source Files
- `src-actix/actions/actions_endpoint.rs`
- `src-actix/actions/actions_data.rs`

---

## Broadcast Updates (WebSocket)

**`WS /api/broadcast/updates`** (requires authentication)

WebSocket connection for real-time server state notifications. Messages are sent when:
- A server is created, updated, or deleted
- A server starts, stops, or crashes

Message format:
```json
{
  "type": "ServerUpdate",
  "server": { ... }
}
```

### Source Files
- `src-actix/broadcast/updates_endpoint.rs`
- `src-actix/broadcast/broadcast_data.rs`

---

## Notifications (WebSocket)

**`WS /api/notifications`** (requires authentication)

WebSocket connection for per-user notifications. Each notification has a type, message, and read/hidden state per user.

### Source Files
- `src-actix/notifications/notification_endpoint.rs`
- `src-actix/notifications/notification_data.rs`
