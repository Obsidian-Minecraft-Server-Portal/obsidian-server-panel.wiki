# Configuration

## Command Line Arguments

Defined in `src-actix/command_line_args.rs` using [clap](https://crates.io/crates/clap):

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--port` | `-p` | `80` | Port the HTTP server binds to |
| `--forward_webpanel` | -- | `false` | Enable UPnP port forwarding for the web panel |

```bash
./obsidian_server_panel --port 8080 --forward_webpanel
```

When `--forward_webpanel` is enabled, the panel uses UPnP to create a TCP port mapping on the local router. The mapping is automatically removed on shutdown.

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_CONNECTION_STRING` | MySQL/PostgreSQL only | `""` | Database connection URI |
| `RUST_LOG` | No | `debug` (dev) / `info` (release) | Log level filter |

### Database Connection Strings

The format depends on the database feature:

| Feature | Format | Example |
|---------|--------|---------|
| `sqlite` | File path | `app.db` (default if empty) |
| `mysql` | MySQL URI | `mysql://user:password@localhost/obsidian` |
| `postgres` | PostgreSQL URI | `postgres://user:password@localhost/obsidian` |

The `DATABASE_CONNECTION_STRING` environment variable is pre-set to empty in `.cargo/config.toml`. For SQLite, an empty string defaults to `app.db` in the working directory. For MySQL and PostgreSQL, the variable must be set to a valid URI or the application will fail to start.

## Settings File

The panel stores runtime configuration in `settings.json` in the working directory. This file is managed through the [Settings API](API-Host-Monitoring) and the panel UI.

### Default Settings

```json
{
  "general": {
    "port": 8080,
    "auto_start": false
  },
  "network": {
    "auto_port_forward": false,
    "upnp_enabled": true
  },
  "storage": {
    "servers_directory": "./meta/servers",
    "java_directory": "./meta/java",
    "backups_directory": "./meta/backups",
    "temp_directory": "./meta/temp"
  },
  "java": {
    "default_runtime": null
  }
}
```

### Sections

**General:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `port` | u16 | `8080` | Stored port preference (must be >= 1024) |
| `auto_start` | bool | `false` | Auto-start servers on panel launch |

**Network:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auto_port_forward` | bool | `false` | Automatically forward game server ports via UPnP |
| `upnp_enabled` | bool | `true` | Enable UPnP discovery |

**Storage:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `servers_directory` | path | `./meta/servers` | Where Minecraft server instances are stored |
| `java_directory` | path | `./meta/java` | Where Java runtimes are installed |
| `backups_directory` | path | `./meta/backups` | Where backups are stored |
| `temp_directory` | path | `./meta/temp` | Temporary files (downloads, extraction) |

**Java:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `default_runtime` | string? | `null` | Path to the default Java executable |

### Validation Rules

- `port` must be >= 1024 (privileged ports are restricted)
- All storage paths must be non-empty strings
- Changing `java_directory` triggers automatic migration of installed Java runtimes (blocked if any servers are running)

## Working Directory

The panel's working directory affects where `settings.json`, `app.db`, and `meta/` directories are created:

| Mode | Working Directory |
|------|-------------------|
| Debug (`cargo run`) | `./target/dev-env` (created automatically) |
| Release | Current directory where the binary is launched |
| Docker | `/app` |

## Database Schema

The database contains 6 tables, with schema files at `resources/sql/{sqlite,mysql,postgres}/`:

| Table | Purpose |
|-------|---------|
| `users` | User accounts, passwords (bcrypt), permissions (bitflags) |
| `servers` | Server configuration, Java settings, Minecraft config, backup settings |
| `installed_mods` | Tracked mods per server (auto-detected via filesystem watcher) |
| `java_version_map` | Minecraft version to Java version mapping (refreshed daily) |
| `backup_schedules` | Cron-based backup schedules with retention policies |
| `notifications` + `user_notifications` | Notification data with per-user read/hidden state |

Tables are created automatically on first startup via `app_db::initialize_databases()`.
