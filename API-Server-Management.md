# Server Management API

All server endpoints are under `/api/server/` and require authentication. Server IDs are hashed strings (via `serde_hash`).

## Server CRUD

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/server` | List all servers for the current user | -- |
| GET | `/api/server/{id}` | Get a single server's details | -- |
| PUT | `/api/server` | Create a new server | `CreateServer` |
| POST | `/api/server/{id}` | Update server configuration | `OperateServer` |
| DELETE | `/api/server/{id}` | Delete a server | -- |

### Create Server

**`PUT /api/server`**

**Request body:**
```json
{
  "name": "My Server",
  "server_type": "fabric",
  "minecraft_version": "1.20.1",
  "loader_version": "0.15.0",
  "java_executable": "/path/to/java"
}
```

`server_type` values: `vanilla`, `forge`, `fabric`, `neoforge`, `quilt`, `custom`

Server creation broadcasts a `ServerUpdate` message via WebSocket.

## Server Lifecycle

All lifecycle endpoints require `OperateServer` permission.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/server/{id}/start` | Start the server process |
| POST | `/api/server/{id}/stop` | Graceful stop (sends `stop` command) |
| POST | `/api/server/{id}/restart` | Stop then start |
| POST | `/api/server/{id}/kill` | Force kill the server process |
| POST | `/api/server/{id}/send-command` | Send a console command |
| GET | `/api/server/{id}/ping` | Ping the Minecraft server |

### Send Command

**`POST /api/server/{id}/send-command`**

Request body is the raw command string (e.g., `say Hello`).

### Console (SSE)

**`GET /api/server/{id}/console`**

Server-Sent Events stream of console output lines. Keeps alive with 5-second intervals. Each event contains one line of console output as a string.

## Server Info

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/server/{id}/icon` | Get server icon (PNG) |
| GET | `/api/server/{id}/logs` | List log files in the `logs/` directory |
| GET | `/api/server/{id}/logs/{filename}` | Get log file contents (supports `.gz` decompression) |

## Mod Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/server/{id}/installed-mods` | List installed mods (add `?include_icon=true` for icons) |
| POST | `/api/server/{id}/download-mod` | Download and install a mod |
| POST | `/api/server/{id}/sync-mods` | Re-scan the mods directory |
| DELETE | `/api/server/{id}/mod/{mod_id}` | Delete an installed mod |
| GET | `/api/server/{id}/mod/{mod_id}/icon` | Get a mod's icon |

### Download Mod

**`POST /api/server/{id}/download-mod`**

**Request body:**
```json
{
  "download_url": "https://...",
  "filename": "mod.jar",
  "version": "1.0.0",
  "modrinth_id": "optional",
  "curseforge_id": "optional",
  "icon": "optional_url_or_base64"
}
```

## Server Updates

Under `/api/server/{id}/updates/`:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/server/{id}/updates/check` | Check for available updates |
| POST | `/api/server/{id}/updates/apply` | Apply an available update |

## Forge Versions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/forge/versions` | List all available Forge versions |

## Source Files

- `src-actix/server/server_endpoint.rs` -- Server CRUD, lifecycle, mods
- `src-actix/server/server_data.rs` -- Server state and process management
- `src-actix/server/updates/update_endpoint.rs` -- Update checking/applying
- `src-actix/forge_endpoint.rs` -- Forge version listing
