# Backup API

All backup endpoints are under `/api/server/{server_id}/backups/` and require authentication. Backups use a git-based system powered by the [obsidian-backups](Crate-Backups) crate.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `backups` | List all backups for a server |
| POST | `backups` | Create a new backup |
| DELETE | `backups/{commit_id}` | Delete a specific backup |
| POST | `backups/{commit_id}/restore` | Restore from a backup |
| GET | `backups/{backup_id}/download` | Download a backup as ZIP |
| GET | `backups/settings` | Get backup schedule configuration |
| PUT | `backups/settings` | Create/update a backup schedule |
| DELETE | `backups/schedules/{schedule_id}` | Delete a backup schedule |
| GET | `backups/ignore` | Get the `.obakignore` file |
| PUT | `backups/ignore` | Update the `.obakignore` file |
| GET | `backups/worldedit-status` | Check if WorldEdit is installed |

## Creating Backups

**`POST /api/server/{id}/backups`**

```json
{
  "backup_type": "full",
  "description": "Optional description"
}
```

**Backup types:**
- `full` -- Complete server directory snapshot
- `incremental` -- Only files changed since the last backup
- `world` -- Only the world directory

Returns the git commit ID of the created backup.

## Restoring Backups

**`POST /api/server/{id}/backups/{commit_id}/restore`**

Restores server files to the state captured in the specified backup. The server should be stopped before restoring.

## Downloading Backups

**`GET /api/server/{id}/backups/{backup_id}/download`**

Streams the backup as a ZIP archive. For WorldEdit backups (ending in `.zip`), serves the file directly. For git backups, populates a ZIP archive from the git commit tree and streams it.

## Backup Schedules

### Get Schedules

**`GET /api/server/{id}/backups/settings`**

Returns all configured backup schedules for the server.

### Create Schedule

**`PUT /api/server/{id}/backups/settings`**

```json
{
  "interval_amount": 6,
  "interval_unit": "hours",
  "backup_type": "incremental",
  "enabled": true,
  "retention_days": 30
}
```

The backup scheduler runs as a background task and checks schedules every 60 seconds.

### Delete Schedule

**`DELETE /api/server/{id}/backups/schedules/{schedule_id}`**

## Ignore Patterns

The `.obakignore` file uses `.gitignore` syntax to exclude files from backups.

### Get Ignore List

**`GET /api/server/{id}/backups/ignore`**

Returns parsed entries with patterns and optional comments. Creates a default file if none exists.

```json
{
  "entries": [
    { "pattern": "*.log", "comment": "Skip log files" },
    { "pattern": "cache/", "comment": null }
  ]
}
```

### Update Ignore List

**`PUT /api/server/{id}/backups/ignore`**

Replaces the `.obakignore` file with the provided entries.

## Source Files

- `src-actix/server/backups/backup_endpoint.rs` -- HTTP handlers
- `src-actix/server/backups/backup_service.rs` -- Backup creation, restoration, listing
- `src-actix/server/backups/backup_db.rs` -- Schedule database operations
- `src-actix/server/backups/backup_data.rs` -- Types (BackupSettings, CreateBackupRequest, etc.)
