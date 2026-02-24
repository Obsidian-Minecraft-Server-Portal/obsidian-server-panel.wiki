# Database Wrapper (`obsidian_database`)

The Obsidian Server Panel uses `obsidian_database` -- a generic database wrapper crate at `crates/app_db/` -- for all database operations. The crate provides a unified interface over [sqlx](https://crates.io/crates/sqlx), supporting SQLite, MySQL, and PostgreSQL through feature flags.

## Architecture

The crate is intentionally free of application-specific logic. It exposes connection management, transactions, schema helpers, and sqlx re-exports so that consumers never need a direct sqlx dependency for basic CRUD.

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

## Configuration in the Panel

The panel initializes the database in `src-actix/app_db.rs` using a `OnceLock<Pool>` singleton:

```rust
use std::sync::OnceLock;
use obsidian_database::{Database, Pool};

static DB_POOL: OnceLock<Pool> = OnceLock::new();

pub async fn initialize_databases() {
    let db = Database::builder()
        .connection_string("app.db")
        .build()
        .await
        .expect("database connection failed");

    DB_POOL.set(db.into_pool()).ok();
}

pub fn pool() -> &'static Pool {
    DB_POOL.get().expect("database not initialized")
}
```

Each `*_db.rs` module (e.g., `server_db.rs`, `notification_db.rs`, `installed_mod_db.rs`) calls `app_db::pool()` to get a reference to the shared pool.

## Feature Flags

Exactly one backend feature must be enabled. The crate enforces this with compile-time `compile_error!` guards.

| Feature | Backend | Connection String |
|---------|---------|-------------------|
| `sqlite` | SQLite | File path (e.g., `"app.db"`) or `":memory:"` |
| `mysql` | MySQL | URI (e.g., `"mysql://user:pass@localhost/db"`) |
| `postgres` | PostgreSQL | URI (e.g., `"postgres://user:pass@localhost/db"`) |

The root `Cargo.toml` forwards features to the crate:

```toml
[features]
sqlite = ["sqlx/sqlite", "obsidian_database/sqlite"]
mysql = ["sqlx/mysql", "obsidian_database/mysql"]
postgres = ["sqlx/postgres", "obsidian_database/postgres"]
```

## Cross-Database SQL

The `sql()` function allows writing queries with `?` placeholders regardless of backend:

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

The `Transaction` struct wraps sqlx's transaction with auto-rollback on drop:

```rust
use obsidian_database::{Transaction, query, sql};

let mut tx = Transaction::begin(pool).await?;

query(&*sql("UPDATE accounts SET balance = balance - ? WHERE id = ?"))
    .bind(200i64)
    .bind(1i64)
    .execute(&mut **tx)
    .await?;

tx.commit().await?;
// If commit() is not called, the transaction rolls back when `tx` is dropped
```

The double dereference (`&mut **tx`) goes through `Transaction -> sqlx::Transaction -> Connection`, which implements `Executor`.

## Schema Management

DDL statements are executed through dedicated helpers rather than `query()`:

```rust
use obsidian_database::{execute_schema, execute_schemas};

// Single table
execute_schema(pool, "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT NOT NULL);")
    .await?;

// Multiple tables in sequence (fails fast on first error)
execute_schemas(pool, &[
    "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT NOT NULL);",
    "CREATE TABLE IF NOT EXISTS posts (id INTEGER PRIMARY KEY, user_id INTEGER REFERENCES users(id));",
]).await?;
```

## Error Handling

All operations return `Result<T, DatabaseError>`. The error enum covers:

| Variant | When it occurs |
|---------|----------------|
| `Sqlx(sqlx::Error)` | Any sqlx operation fails (auto-converted via `#[from]`) |
| `ConnectionStringRequired` | MySQL/PostgreSQL builder used without a connection string |
| `ConnectionStringParse` | Connection string URI could not be parsed |
| `TransactionCommitFailed` | `Transaction::commit()` encountered an error |
| `SchemaExecutionFailed` | `execute_schema()` or `execute_schemas()` failed |

## Re-exported Types

The crate re-exports commonly used sqlx items so consumers don't need sqlx as a direct dependency:

| Re-export | Original |
|-----------|----------|
| `query` | `sqlx::query` |
| `query_as` | `sqlx::query_as` |
| `query_scalar` | `sqlx::query_scalar` |
| `FromRow` | `sqlx::FromRow` |
| `RowTrait` | `sqlx::Row` |
| `Executor` | `sqlx::Executor` |
| `SqlxError` | `sqlx::Error` |

## Testing

The crate has 31 tests across three categories:

```bash
# Run all tests
cargo test -p obsidian_database --features sqlite

# Unit tests only (sql placeholder conversion)
cargo test -p obsidian_database --features sqlite --lib

# Integration tests only
cargo test -p obsidian_database --features sqlite --test integration
```

Integration tests use in-memory SQLite with `max_connections(1)` because each connection in a pool gets its own separate in-memory database.

## Examples

Three runnable examples are in `crates/app_db/examples/`:

```bash
cargo run --example basic_crud -p obsidian_database --features sqlite
cargo run --example transactions -p obsidian_database --features sqlite
cargo run --example schema_management -p obsidian_database --features sqlite
```
