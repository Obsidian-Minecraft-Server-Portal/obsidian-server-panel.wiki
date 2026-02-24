# Authentication API

All authentication endpoints are under `/api/auth/`. Login, registration, and the permissions list are public. All other endpoints require a valid session token (wrapped in the `AuthenticationMiddleware`).

## Authentication Flow

1. Client sends `POST /api/auth/` with username and password
2. Backend validates credentials (bcrypt), creates a session token
3. Token is returned as an HTTP-only cookie (`TOKEN_KEY`) and in the response JSON
4. Subsequent requests include the token via cookie or `Authorization` header
5. The first user to register automatically receives `Admin` permissions

## Endpoints

### Login

**`POST /api/auth/`**

Authenticate with username and password.

**Request body:**
```json
{
  "username": "string",
  "password": "string",
  "remember": true
}
```

- `remember` (optional): If `true`, sets a 30-day cookie. Otherwise, session cookie.

**Response (200):**
```json
{
  "message": "Login successful",
  "user": { ... }
}
```

Sets an HTTP-only secure cookie with the session token.

---

### Validate Session

**`GET /api/auth/`** (requires auth)

Validate the current session token and return user data.

**Response (200):**
```json
{
  "message": "User is logged in",
  "user": { ... }
}
```

---

### Logout

**`GET /api/auth/logout/`** (requires auth)

Invalidate the session by clearing the token cookie. Redirects to `/`.

---

### Register

**`PUT /api/auth/`**

Register a new user account.

**Request body:**
```json
{
  "username": "string",
  "password": "string"
}
```

If no admin user exists, the new user is automatically granted `Admin` permissions.

**Response (200):**
```json
{ "message": "Registration successful" }
```

**Response (400):** Username already exists.

---

### List Permissions

**`GET /api/auth/permissions`**

Returns all available permission flags. No authentication required.

**Response (200):** Array of permission objects (`{ id, name }`). See [Permission System](Permission-System).

---

### List Users

**`GET /api/auth/users/`** (requires auth)

List all user accounts. Requires `Admin` or `ViewUsers` permission.

**Response (200):** Array of user objects.
**Response (403):** Insufficient permissions.

---

### Create User

**`POST /api/auth/users`** (requires auth)

Create a new user with a generated random password. Requires `Admin` or `ManageUsers` permission.

**Request body:**
```json
{
  "username": "string",
  "permissions": [2, 3, 4]
}
```

**Response (200):**
```json
{
  "message": "User created successfully",
  "user_id": "hashed_id",
  "username": "string",
  "password_change_required": true,
  "password": "generated_password"
}
```

The created user is marked as requiring a password change on first login.

---

### Update User

**`PUT /api/auth/users/{user_id}`** (requires auth)

Update username, permissions, and/or active status. Requires `Admin` or `ManageUsers` permission.

**Request body (all fields optional):**
```json
{
  "username": "new_name",
  "permissions": [2, 3],
  "is_active": true
}
```

---

### Delete User

**`DELETE /api/auth/users/{user_id}`** (requires auth)

Delete a user account. Requires `Admin` or `ManageUsers` permission. Self-deletion is blocked.

---

### Update Permissions

**`POST /api/auth/{user_id}/permissions`** (requires auth)

Update a user's permissions. Requires `Admin` or `ManagePermissions` permission.

**Query parameter:** `ids` -- Comma-separated permission IDs (e.g., `?ids=2,3,4`)

---

### Change Password

**`POST /api/auth/change-password`** (requires auth)

Change the current user's password. Request body is the raw new password string.

---

### Force Password Reset

**`POST /api/auth/users/{user_id}/force-password-reset`** (requires auth)

Mark a user as requiring a password change. Requires `Admin` or `ManageUsers` permission.

## Source Files

- `src-actix/authentication/auth_endpoint.rs` -- Endpoint handlers
- `src-actix/authentication/auth_middleware.rs` -- Session validation middleware
- `src-actix/authentication/auth_data.rs` -- User data types and database operations
- `src-actix/authentication/user_permissions.rs` -- Permission flags
