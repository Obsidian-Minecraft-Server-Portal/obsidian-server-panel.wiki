# Crate: obsidian_database

**Package:** `obsidian_database`
**Path:** `crates/app_db/`
**Dependencies:** `sqlx`, `log`, `thiserror`, `anyhow`

A generic database wrapper over [sqlx](https://crates.io/crates/sqlx) providing a unified interface for SQLite, MySQL, and PostgreSQL through feature flags. Intentionally free of application-specific logic -- works in any Rust project.

## Architecture

```
Application Code
    |
    v
obsidian_database       <-- Feature-gated (sqlite / mysql / postgres)
    |
    v
sqlx                    <-- Actual database driver
```

### Module Layout

| Module | Purpose |
|--------|---------|
| `database.rs` | `Database` struct and `DatabaseBuilder` (builder pattern for connection pools) |
| `transaction.rs` | `Transaction` wrapper with `Deref`/`DerefMut` to inner sqlx transaction |
| `schema.rs` | `execute_schema()` and `execute_schemas()` DDL helpers |
| `sql.rs` | `sql()` function for cross-database `?` placeholder conversion |
| `types.rs` | Feature-gated type aliases: `Pool`, `Row`, `QueryResult` |
| `error.rs` | `DatabaseError` enum using `thiserror` |
| `lib.rs` | Compile-time guards, module declarations, re-exports |

## Feature Flags

Exactly one backend feature must be enabled (compile-time enforced):

| Feature | Backend | Connection String |
|---------|---------|-------------------|
| `sqlite` | SQLite | File path (e.g., `"app.db"`) or `":memory:"` |
| `mysql` | MySQL | URI (e.g., `"mysql://user:pass@localhost/db"`) |
| `postgres` | PostgreSQL | URI (e.g., `"postgres://user:pass@localhost/db"`) |

The root `Cargo.toml` forwards features:

```toml
[features]
sqlite = ["sqlx/sqlite", "obsidian_database/sqlite"]
mysql = ["sqlx/mysql", "obsidian_database/mysql"]
postgres = ["sqlx/postgres", "obsidian_database/postgres"]
```

## Cross-Database SQL

The `sql()` function converts `?` placeholders for the active backend:

- **SQLite / MySQL** -- Returns the query unchanged (zero-allocation `Cow::Borrowed`)
- **PostgreSQL** -- Converts `?` to `$1`, `$2`, `$3`, etc.

```rust
use obsidian_database::{sql, query};

query(&*sql("INSERT INTO users (name, email) VALUES (?, ?)"))
    .bind("Alice")
    .bind("alice@example.com")
    .execute(pool)
    .await?;
```

## Transactions

Auto-rollback on drop, double dereference to get executor:

```rust
use obsidian_database::{Transaction, query, sql};

let mut tx = Transaction::begin(pool).await?;

query(&*sql("UPDATE accounts SET balance = balance - ? WHERE id = ?"))
    .bind(200i64)
    .bind(1i64)
    .execute(&mut **tx)
    .await?;

tx.commit().await?;
```

## Schema Management

```rust
use obsidian_database::{execute_schema, execute_schemas};

execute_schemas(pool, &[
    "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT NOT NULL);",
    "CREATE TABLE IF NOT EXISTS posts (id INTEGER PRIMARY KEY, user_id INTEGER REFERENCES users(id));",
]).await?;
```

## Error Handling

| Variant | When |
|---------|------|
| `Sqlx(sqlx::Error)` | Any sqlx operation fails |
| `ConnectionStringRequired` | MySQL/PostgreSQL without connection string |
| `ConnectionStringParse` | Invalid connection string URI |
| `TransactionCommitFailed` | Commit failed |
| `SchemaExecutionFailed` | DDL statement failed |

## Re-exports

`query`, `query_as`, `query_scalar`, `FromRow`, `RowTrait` (sqlx::Row), `Executor`, `SqlxError`

## Panel Integration

The panel initializes the pool in `src-actix/database.rs` using a `OnceLock<Pool>` singleton. Each `*_db.rs` module calls `database::get_pool()`. See [Configuration](Configuration) for connection setup.

## Testing & Examples

```bash
# All tests (31 total: 3 unit + 23 integration + 5 doc-tests)
cargo test -p obsidian_database --features sqlite

# Examples
cargo run --example basic_crud -p obsidian_database --features sqlite
cargo run --example transactions -p obsidian_database --features sqlite
cargo run --example schema_management -p obsidian_database --features sqlite
```

Integration tests use in-memory SQLite with `max_connections(1)` (each pool connection gets a separate in-memory database).

## Source

See the [crate README](https://github.com/drew-chase/obsidian-server-panel/tree/main/crates/app_db) for full API reference and usage examples.
