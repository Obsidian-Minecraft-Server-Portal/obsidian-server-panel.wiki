# Backend Architecture

The backend is a Rust application built with [Actix Web](https://actix.rs/), using async Rust with the Tokio runtime. The entry point is `src-actix/main.rs`, which calls `lib.rs::run()`.

## Startup Sequence

The `run()` function in `src-actix/lib.rs` performs the following initialization steps:

1. **Logger** -- Initializes `pretty_env_logger` with `Debug` level in dev, `Info` in release
2. **CLI Args** -- Parses command line arguments via `clap` (`--port`, `--forward_webpanel`)
3. **Vite Proxy** (debug only) -- Configures and spawns Vite dev server in a separate thread
4. **Serde Hash** -- Configures `serde_hash` for ID obfuscation (with salt in debug, without in release)
5. **Working Directory** (debug only) -- Changes to `./target/dev-env`
6. **Settings** -- Initializes the settings file path
7. **Database Pool** -- Creates the SQLx connection pool via `database::init_pool()`
8. **Schema Init** (spawned task) -- Runs `app_db::initialize_databases()` to create/migrate tables
9. **Server State** (spawned task) -- Loads existing server configurations via `ServerData::initialize_servers()`
10. **Java Version Map** (spawned task) -- Refreshes the Minecraft-to-Java version mapping if expired (>1 day old)
11. **Java Scheduler** -- Starts a daily timer to refresh the Java version map
12. **Backup Scheduler** -- Starts the cron-based backup scheduler (auto-restarts if it stops)
13. **HTTP Server** -- Starts Actix Web with configured endpoints, middleware, and workers
14. **UPnP** (optional) -- If `--forward_webpanel` is set, creates UPnP port mapping
15. **Shutdown** -- On server stop, cleans up UPnP port mappings

## Endpoint Registration

Endpoints are registered in a tree structure in `lib.rs`:

```
App
├── GET /favicon.ico
├── /api
│   ├── host_info::configure        (public)
│   ├── authentication::configure   (public)
│   └── (AuthenticationMiddleware)
│       ├── actions::configure
│       ├── java::configure
│       ├── forge_endpoint::configure
│       ├── server::configure
│       ├── settings::configure
│       ├── updater::configure
│       ├── broadcast::configure
│       └── platforms::configure
└── (static frontend files)
```

The `host_info` and `authentication` endpoints are outside the auth middleware wrapper. All other API endpoints require a valid session token.

## Authentication Middleware

Defined in `src-actix/authentication/auth_middleware.rs`. For every request to protected routes:

1. Checks for a session token in the `TOKEN_KEY` cookie
2. Falls back to the `Authorization` header
3. Validates the token via `UserData::authenticate_with_session_token()`
4. On success, inserts the `UserData` into request extensions (accessible via `req.extensions()`)
5. On failure, returns 401 Unauthorized

Endpoints that need permission checks extract the `UserData` from extensions and check specific `PermissionFlag` bits. See [Permission System](Permission-System).

## Database Layer

### Pool Initialization

The pool is created in `src-actix/database.rs` and stored in a `OnceLock<Pool>` static. The `init_pool()` function:

1. Reads `DATABASE_CONNECTION_STRING` from the environment
2. Opens a backend-specific pool (SQLite: file path, MySQL/PostgreSQL: URI)
3. Stores the pool globally and returns a clone for Actix Web's `Data` system

### Schema Files

SQL schema definitions are in `resources/sql/{sqlite,mysql,postgres}/` with backend-specific syntax. The `app_db::initialize_databases()` function executes these on startup.

### Module Pattern

Each feature module follows a consistent file structure:

| File | Purpose |
|------|---------|
| `mod.rs` | Module declarations and `configure()` function |
| `*_data.rs` | Data types (structs, enums) |
| `*_db.rs` | Database operations (queries, inserts, updates) |
| `*_endpoint.rs` | HTTP handler functions |

Database modules call `database::get_pool()` or accept a pool via Actix Web's `Data<Pool>` extractor. Queries use `database::sql()` for cross-backend placeholder conversion.

## Server Lifecycle

Minecraft servers are managed through `src-actix/server/`:

- **ServerData** -- Static `HashMap` mapping server IDs to running server state
- **Process Management** -- Servers run as child processes via `tokio::process::Command`
- **Console I/O** -- Interactive process management through `tokio_interactive`
- **Resource Monitoring** -- Per-server CPU/RAM tracking via `sysinfo` with periodic polling

Server operations (start, stop, restart, kill) modify the `ServerData` map and manage child processes. Console output is streamed to clients via SSE.

## Real-Time Streams

### Server-Sent Events (SSE)

SSE endpoints return `text/event-stream` responses that push data to connected clients:

| Endpoint | Data |
|----------|------|
| `/api/host/resources` | System CPU, RAM, disk, network stats (periodic) |
| `/api/server/{id}/console` | Server console output lines (as they arrive) |
| `/api/server/{id}/filesystem/compress` | Archive creation progress |
| `/api/server/{id}/filesystem/extract` | Archive extraction progress |
| `/api/java/install/{version}` | Java download/install progress |

### WebSockets

| Endpoint | Purpose |
|----------|---------|
| `/api/broadcast/updates` | Server state change notifications (start/stop/create/delete) |
| `/api/notifications` | Per-user notification delivery |

## Error Handling

- HTTP handlers return `Result<impl Responder, actix_web::Error>`
- JSON parse errors return 400 with `{ "error": "..." }` via the global `JsonConfig` error handler
- Authentication failures return 401 Unauthorized
- Internal errors use `anyhow::Result` converted to 500 via Actix Web's error system
- Logging uses the `log` crate macros (`info!`, `debug!`, `error!`, `warn!`)

## Static File Serving

In release mode, the backend serves the built frontend from `target/wwwroot/` via `AssetsAppConfig`. In debug mode, requests are proxied to the Vite dev server at `localhost:3000`.
