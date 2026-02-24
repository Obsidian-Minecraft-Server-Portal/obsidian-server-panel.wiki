# Filesystem API

All filesystem endpoints are under `/api/server/{server_id}/fs/` and require authentication. Operations are scoped to the server's directory -- paths are relative to the server root.

## Browse & Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `fs/files?path=...` | List directory contents |
| GET | `fs/search?q=...&filename_only=true` | Recursive file search |

### List Files

**`GET /api/server/{id}/fs/files`**

**Query:** `path` -- Relative path within the server directory (empty = root)

Returns a `FilesystemData` object with an `entries` array containing file/directory metadata (name, path, size, timestamps, type).

### Search

**`GET /api/server/{id}/fs/search`**

**Query parameters:**
- `q` (required) -- Search query string
- `filename_only` (optional, default `false`) -- Search only filenames vs full paths

Returns matching entries recursively from the server root.

## Read & Write

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `fs/contents?filepath=...` | Read file contents as plain text |
| POST | `fs/contents?filepath=...` | Write file contents (request body = content) |

## File Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `fs/new` | Create a new file or directory |
| POST | `fs/rename` | Rename/move a single entry |
| POST | `fs/copy` | Copy entries to a destination |
| POST | `fs/move` | Move entries to a destination |
| DELETE | `fs/` | Delete entries |

### Create Entry

**`POST /api/server/{id}/fs/new`**

```json
{
  "path": "config/newfile.txt",
  "is_directory": false
}
```

### Rename

**`POST /api/server/{id}/fs/rename`**

```json
{
  "source": "old-name.txt",
  "destination": "new-name.txt"
}
```

### Copy / Move

**`POST /api/server/{id}/fs/copy`** or **`POST /api/server/{id}/fs/move`**

```json
{
  "entries": ["file1.txt", "folder1"],
  "path": "destination/directory"
}
```

Copy preserves the original; move deletes the source after copying.

### Delete

**`DELETE /api/server/{id}/fs/`**

```json
{
  "paths": ["file1.txt", "old-folder"]
}
```

Directories are removed recursively. If `server-icon.png` is deleted, a `ServerUpdate` broadcast is sent.

## Upload

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `fs/upload?upload_id=...&path=...` | Upload a file (raw body) |
| GET | `fs/upload/progress/{upload_id}` | SSE stream of upload progress |
| POST | `fs/upload/cancel/{upload_id}` | Cancel an in-progress upload |
| GET | `fs/upload-url?url=...&filepath=...` | Download a file from URL to server (SSE progress) |

### File Upload

**`POST /api/server/{id}/fs/upload`**

**Query parameters:**
- `upload_id` (required) -- Unique ID for tracking progress
- `path` (required) -- Destination path relative to server root

Request body is the raw file data. Progress events are sent via the corresponding SSE endpoint.

**SSE Progress events:**
```json
{ "status": "progress", "bytesUploaded": 1048576 }
{ "status": "complete", "bytesUploaded": 5242880 }
{ "status": "cancelled", "bytesUploaded": 2097152 }
```

### URL Upload

**`GET /api/server/{id}/fs/upload-url`**

Downloads a file from a remote URL to the server. Returns an SSE stream with progress events including download percentage.

## Download

**`GET /api/server/{id}/fs/download`**

**Query parameter:** `items` -- Array of relative paths to download

- Single file: Streams the file directly
- Single directory or multiple items: Creates a ZIP archive on-the-fly and streams it

## Archive & Extract

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `fs/archive` | Create a ZIP archive from entries |
| GET | `fs/archive/status/{tracker_id}` | SSE stream of archive progress |
| POST | `fs/archive/cancel/{tracker_id}` | Cancel an in-progress archive |
| POST | `fs/extract?archive=...&directory=...&tracker=...` | Extract an archive |
| GET | `fs/extract/status/{tracker_id}` | SSE stream of extract progress |
| POST | `fs/extract/cancel/{tracker_id}` | Cancel an in-progress extraction |

### Create Archive

**`POST /api/server/{id}/fs/archive`**

```json
{
  "entries": ["world", "server.properties"],
  "cwd": "/",
  "filename": "backup.zip",
  "tracker_id": "unique-tracker-id"
}
```

Must first connect to the archive status SSE endpoint with the same `tracker_id` to receive progress events.

### Extract Archive

**`POST /api/server/{id}/fs/extract`**

**Query parameters:**
- `archive` -- Path to the archive file
- `directory` -- Output directory
- `tracker` -- Tracker ID for progress SSE

All archive/extract operations support cancellation and create persistent action tracking records.

## Source Files

- `src-actix/server/filesystem/filesystem_endpoint.rs` -- All filesystem endpoints
- `src-actix/server/filesystem/filesystem_data.rs` -- File/directory metadata types
- `src-actix/server/filesystem/archive_wrapper.rs` -- Archive creation logic
- `src-actix/server/filesystem/extract_wrapper.rs` -- Archive extraction logic
- `src-actix/server/filesystem/download_parameters.rs` -- Download query parameters
