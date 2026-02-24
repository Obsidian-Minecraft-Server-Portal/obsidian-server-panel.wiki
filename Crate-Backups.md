# Crate: obsidian-backups

**Package:** `obsidian-backups`
**Path:** `crates/backups/`
**Dependencies:** `git2`, `chrono`, `ignore`, `anyhow` (+ optional: `sevenz-rust2`, `archflow`, `tokio`, `serde`, `clap`, `log`)

A Git-based backup library for file snapshots, restoration, and export. Originally built for the Obsidian Server Panel but designed as a general-purpose backup solution.

## Overview

Each backup is a git commit in a dedicated repository. This provides:
- **Incremental storage** -- Git's content-addressable storage only stores changed files
- **Full history** -- Every backup is a recoverable snapshot
- **Diffing** -- Compare any two backups to see what changed
- **Ignore patterns** -- `.obakignore` file (gitignore syntax) to exclude files

## Key Types

| Type | Description |
|------|-------------|
| `BackupManager` | Main entry point -- create, list, restore, delete, export backups |
| `data::BackupType` | `Full`, `Incremental`, `WorldOnly` |
| `data::BackupInfo` | Metadata about a backup (commit ID, timestamp, type, description, size) |

## Usage

```rust
use obsidian_backups::BackupManager;

// Create a manager for a directory
let manager = BackupManager::new("./backups", "./my-server")?;

// Create a backup
let commit_id = manager.create_backup(BackupType::Full, Some("Before update"))?;

// List backups
let backups = manager.list_backups()?;

// Restore a backup
manager.restore_backup(&commit_id)?;

// Delete a backup
manager.delete_backup(&commit_id)?;
```

## Backup Types

| Type | Description |
|------|-------------|
| `Full` | Complete snapshot of the entire directory |
| `Incremental` | Only files changed since the last backup |
| `WorldOnly` | Only the Minecraft world directory |

## Feature Flags

| Feature | Dependencies | Description |
|---------|-------------|-------------|
| `cli` | `clap`, `serde_json`, `pretty_env_logger` | Build the `obackup` CLI binary |
| `serde` | `serde` | Enable serialization/deserialization for data types |
| `logging` | `log` | Enable logging support |
| `zip` | `sevenz-rust2` | Export backups as 7z archives |
| `async-stream` | `archflow`, `tokio` | Async streaming ZIP export (used by the panel for download) |

## CLI Binary

The crate includes an optional CLI binary (`obackup`) when built with the `cli` feature:

```bash
cargo run --bin obackup --features "cli,serde,logging,zip"
```

## Panel Integration

The panel creates a `BackupManager` per server with:
- Backup directory: `{backups_directory}/{server_name}/`
- Source directory: Server's game directory
- Schedules stored in the `backup_schedules` database table
- Background scheduler checks every 60 seconds for due backups

See [Backup API](API-Backups) for HTTP endpoints.

## Source

- `crates/backups/src/actions.rs` -- `BackupManager` implementation
- `crates/backups/src/data.rs` -- Types (`BackupType`, `BackupInfo`)
- `crates/backups/src/cli/` -- CLI binary (optional)
