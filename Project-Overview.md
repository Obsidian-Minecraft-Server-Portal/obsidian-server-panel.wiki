# Project Overview

## System Architecture

```
┌─────────────────────────────┐
│   React Frontend (Vite)     │
│   TypeScript + HeroUI       │
│   Port 3000 (dev) / static  │
└──────────────┬──────────────┘
               │ HTTP / SSE / WebSocket
               v
┌─────────────────────────────┐
│   Rust Backend (Actix Web)  │
│   REST API + SSE + WS       │
│   Port 80 (default)         │
├──────────┬──────────────────┤
│ Modrinth │  CurseForge      │  <-- External API Proxies
│  Crate   │   Crate          │
└──────────┴─────┬────────────┘
                 │
                 v
┌─────────────────────────────┐
│   Database (SQLx)           │
│   SQLite / MySQL / Postgres │
└─────────────────────────────┘
```

The frontend communicates with the backend over HTTP for REST operations, Server-Sent Events (SSE) for real-time streaming, and WebSockets for notifications. The backend proxies all external API calls (Modrinth, CurseForge) so the frontend never contacts third-party services directly.

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Backend | Rust + Actix Web | Edition 2024, Rust 1.85+ |
| Frontend | React + TypeScript | React 18, TS 5.7 |
| Build (frontend) | Vite | 6.0 |
| UI Library | HeroUI | 2.7 |
| Database | SQLx | 0.8 (SQLite/MySQL/PostgreSQL) |
| Async Runtime | Tokio | 1.x |
| Animations | Framer Motion | 12.19 |
| Code Editor | Monaco Editor | 0.55 |
| Charts | Recharts | 3.7 |
| CSS | Tailwind CSS | 3.4 |

## Workspace Structure

The project is a Cargo workspace with a root binary and 9 internal crates:

```
obsidian-server-panel/
├── src-actix/              # Backend source (Actix Web)
│   ├── main.rs             # Entry point
│   ├── lib.rs              # Server setup, endpoint registration
│   ├── database.rs         # Pool initialization, sql() helper
│   ├── app_db.rs           # Schema initialization
│   ├── authentication/     # Auth endpoints, middleware, permissions
│   ├── server/             # Server CRUD, lifecycle, backups, filesystem
│   ├── host_info/          # System monitoring
│   ├── java/               # Java runtime management
│   ├── platforms/           # Modrinth + CurseForge API proxies
│   ├── settings/           # Panel settings
│   ├── updater/            # Self-update system
│   ├── actions/            # Persistent action tracking
│   ├── broadcast/          # WebSocket update notifications
│   └── notifications/      # User notification system
├── src/                    # Frontend source (React)
│   ├── main.tsx            # Entry, providers, routing
│   ├── pages/              # Page components
│   ├── components/         # UI components
│   ├── providers/          # React Context providers
│   ├── ts/                 # API clients
│   └── utils/              # Utilities
├── crates/                 # Internal crates
│   ├── app_db/             # obsidian_database -- Database wrapper
│   ├── backups/            # obsidian-backups -- Backup system
│   ├── cache/              # cache -- TTL cache
│   ├── curseforge/         # curseforge -- CurseForge API client
│   ├── installer/
│   │   ├── app/            # obsidian-installer -- GUI installer
│   │   └── lib/            # oim -- Installer library
│   ├── modrinth/           # modrinth -- Modrinth API client
│   ├── scheduler/          # obsidian-scheduler -- Timer scheduling
│   └── upnp/              # obsidian-upnp -- UPnP wrapper
└── resources/
    ├── sql/                # Schema files (sqlite/, mysql/, postgres/)
    └── logo/               # Application icons
```

See [Crate Overview](Crate-Overview) for details on each internal crate.

## Backend Modules

| Module | Path | Purpose |
|--------|------|---------|
| `authentication` | `src-actix/authentication/` | User auth, permissions, middleware |
| `server` | `src-actix/server/` | Server CRUD, lifecycle, backups, filesystem, mods |
| `host_info` | `src-actix/host_info/` | CPU/RAM/disk/network monitoring |
| `java` | `src-actix/java/` | Java runtime management, version mapping |
| `platforms` | `src-actix/platforms/` | Modrinth + CurseForge API proxies |
| `settings` | `src-actix/settings/` | Panel configuration |
| `updater` | `src-actix/updater/` | Panel self-update |
| `actions` | `src-actix/actions/` | Persistent action tracking |
| `broadcast` | `src-actix/broadcast/` | WebSocket update notifications |
| `notifications` | `src-actix/notifications/` | User notifications |
| `actix_util` | `src-actix/actix_util/` | HTTP utilities, error handling, static asset serving |

## Server Types

The panel supports 6 Minecraft server types:

| Type | Enum Value | Description |
|------|-----------|-------------|
| Vanilla | 0 | Official Mojang server jar |
| Forge | 1 | Minecraft Forge mod loader |
| Fabric | 2 | Fabric mod loader |
| NeoForge | 3 | NeoForge mod loader (Forge fork) |
| Quilt | 4 | Quilt mod loader |
| Custom | 5 | User-provided server jar |

Each server type has a corresponding version provider on the frontend and installation logic on the backend.

## Database

The panel uses SQLx for database access with compile-time feature gating:

- **SQLite** -- Default for single-node deployments, stores data in `app.db`
- **MySQL** -- For shared/distributed setups
- **PostgreSQL** -- For shared/distributed setups

Exactly one feature must be enabled at compile time. See [Configuration](Configuration) for connection setup.

The database schema consists of 6 tables: `users`, `servers`, `installed_mods`, `java_version_map`, `backup_schedules`, and `notifications`/`user_notifications`. Schema SQL files are in `resources/sql/`.

## Real-Time Communication

| Transport | Endpoints | Purpose |
|-----------|-----------|---------|
| SSE | `/api/host/resources` | System resource monitoring |
| SSE | `/api/server/{id}/console` | Live console output |
| SSE | `/api/server/{id}/filesystem/...` | Archive/extract progress |
| SSE | `/api/java/install/...` | Java download progress |
| WebSocket | `/api/broadcast/updates` | Server state change notifications |
| WebSocket | `/api/notifications` | User notification stream |
