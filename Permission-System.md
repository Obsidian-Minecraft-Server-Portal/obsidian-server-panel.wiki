# Permission System

User permissions are implemented as bitflags using the [`enumflags2`](https://crates.io/crates/enumflags2) crate. Each user has a `permissions` field stored as a `u16` integer in the database, where individual bits represent different capabilities.

Defined in `src-actix/authentication/user_permissions.rs`.

## Permission Flags

| Flag | Bit Value | Description |
|------|-----------|-------------|
| `None` | `0x0001` | No special permissions |
| `Admin` | `0x0002` | Full access to all features (bypasses all checks) |
| `CreateServer` | `0x0004` | Create new Minecraft server instances |
| `OperateServer` | `0x0008` | Start, stop, restart, kill servers |
| `CreateBackup` | `0x0010` | Create server backups |
| `RestoreBackup` | `0x0020` | Restore backups to a server |
| `DeleteBackups` | `0x0040` | Delete existing backups |
| `UploadFiles` | `0x0080` | Upload files to server directories |
| `DeleteFiles` | `0x0100` | Delete files from server directories |
| `CreateFiles` | `0x0200` | Create new files and directories |
| `ModifyFiles` | `0x0400` | Edit existing file contents |
| `ViewUsers` | `0x0800` | View the user list |
| `ManageUsers` | `0x1000` | Create, edit, and delete user accounts |
| `ManagePermissions` | `0x2000` | Change other users' permission flags |
| `ManageSettings` | `0x4000` | Modify panel settings |

## How Permissions Work

### Storage

Permissions are stored as a single `u16` integer in the `users` table. Multiple permissions are combined using bitwise OR:

```
CreateServer | OperateServer | CreateBackup = 0x0004 | 0x0008 | 0x0010 = 0x001C
```

### Authentication Flow

1. User logs in via `POST /api/auth/login` with username/password
2. Backend validates credentials (bcrypt) and creates a session token
3. Token is returned as a cookie (`TOKEN_KEY`) and in the response body
4. Subsequent requests include the token via cookie or `Authorization` header

### Permission Checking

Protected endpoints are wrapped in the `AuthenticationMiddleware` (defined in `auth_middleware.rs`), which:

1. Extracts the session token from the cookie or `Authorization` header
2. Validates the token and loads the `UserData`
3. Inserts `UserData` into request extensions

Individual endpoint handlers then check specific permissions:

```rust
fn some_endpoint(req: HttpRequest) -> Result<impl Responder> {
    let user = req.extensions().get::<UserData>().unwrap();
    if !user.has_permission(PermissionFlag::CreateServer) {
        return Err(ErrorForbidden("Insufficient permissions"));
    }
    // ... handle request
}
```

### Admin Shortcut

Users with the `Admin` flag have unrestricted access. The `Admin` bit bypasses all individual permission checks.

## Serialization

`PermissionFlag` serializes to JSON as an object with `id` (numeric index) and `name` (string) fields:

```json
{
  "id": 2,
  "name": "CreateServer"
}
```

Deserialization accepts any of these formats:
- Integer: `2` (by numeric index)
- String: `"CreateServer"` (case-insensitive)
- Object: `{ "id": 2, "name": "CreateServer" }` (id takes precedence)

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/auth/permissions` | GET | List all available permission flags |
| `/api/auth/user/{id}/permissions` | PUT | Update a user's permission set |

See [Authentication API](API-Authentication) for full endpoint documentation.

## Frontend Integration

The `AuthenticationProvider` (`src/providers/AuthenticationProvider.tsx`) exposes the current user's permissions to all components. Permission checks on the frontend control UI visibility (hiding buttons the user can't use), but the backend enforces permissions authoritatively on every request.
