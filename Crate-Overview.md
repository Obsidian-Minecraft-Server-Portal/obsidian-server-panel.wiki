# Crate Overview

The project is a Cargo workspace with 12 internal crates under `crates/`. Each crate is designed to be modular and reusable outside the panel where possible.

## Crate Summary

| Crate | Package Name | Path | Description |
|-------|-------------|------|-------------|
| [cache](Crate-Cache) | `cache` | `crates/cache/` | Generic thread-safe in-memory TTL cache |
| [modrinth](Crate-Modrinth) | `modrinth` | `crates/modrinth/` | Modrinth API v2 client with caching |
| [curseforge](Crate-Curseforge) | `curseforge` | `crates/curseforge/` | CurseForge API v1 client with caching |
| [fabric-loader](Crate-Fabric-Loader) | `fabric-loader` | `crates/fabric_loader/` | Fabric mod loader version fetching and server installation |
| [forge-loader](Crate-Forge-Loader) | `forge-loader` | `crates/forge_loader/` | Forge mod loader version fetching, installer, and server installation |
| [neoforge-loader](Crate-NeoForge-Loader) | `neoforge-loader` | `crates/neoforge_loader/` | NeoForge mod loader version fetching, installer, and server installation |
| [obsidian_database](Crate-Database) | `obsidian_database` | `crates/app_db/` | Generic SQLx database wrapper |
| [obsidian-backups](Crate-Backups) | `obsidian-backups` | `crates/backups/` | Git-based backup library |
| [obsidian-scheduler](Crate-Scheduler) | `obsidian-scheduler` | `crates/scheduler/` | Callback and event-based timer scheduling |
| [obsidian-upnp](Crate-UPnP) | `obsidian-upnp` | `crates/upnp/` | UPnP port mapping wrapper |
| [oim](Crate-OIM) | `oim` | `crates/installer/lib/` | Obsidian Installation Manager library |
| [obsidian-installer](Crate-Installer) | `obsidian-installer` | `crates/installer/app/` | GUI installer application |

## Dependency Graph

```
obsidian_server_panel (root binary)
├── cache
├── modrinth ──────────── cache
├── curseforge ────────── cache
├── fabric-loader ─────── cache
├── forge-loader ──────── cache
├── neoforge-loader ───── cache
├── obsidian_database
├── obsidian-backups
├── obsidian-scheduler
├── obsidian-upnp ─────── obsidian-scheduler
└── (oim and obsidian-installer are standalone)

oim (installer lib)
└── (no internal crate dependencies)

obsidian-installer (installer app)
└── oim
```

Key relationships:
- `modrinth`, `curseforge`, `fabric-loader`, `forge-loader`, and `neoforge-loader` all depend on `cache` for TTL-based response caching
- `obsidian-upnp` depends on `obsidian-scheduler` for port renewal timers
- `oim` and `obsidian-installer` are standalone -- they don't depend on the main binary or other workspace crates (except oim)

## Feature Flags

Several crates use feature flags for optional functionality:

| Crate | Features | Description |
|-------|----------|-------------|
| `obsidian_database` | `sqlite`, `mysql`, `postgres` | Database backend (exactly one required) |
| `obsidian-backups` | `cli`, `serde`, `logging`, `zip`, `async-stream` | CLI binary, serialization, logging, archive formats |
| `obsidian-scheduler` | `callback-timers`, `event-timers`, `log`, `serde` | Timer types, logging, serialization |
| `modrinth` | `logging` | Enable log crate integration |
| `curseforge` | `logging` | Enable log crate integration |
| `fabric-loader` | `logging` | Enable log crate integration |
| `forge-loader` | `logging` | Enable log crate integration |
| `neoforge-loader` | `logging` | Enable log crate integration |

The root `Cargo.toml` forwards database features to `obsidian_database`:

```toml
[features]
sqlite = ["sqlx/sqlite", "obsidian_database/sqlite"]
mysql = ["sqlx/mysql", "obsidian_database/mysql"]
postgres = ["sqlx/postgres", "obsidian_database/postgres"]
```
