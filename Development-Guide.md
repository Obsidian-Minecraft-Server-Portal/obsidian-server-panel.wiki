# Development Guide

This page covers the day-to-day development workflow. For prerequisites and first-time setup, see [Building & Running](Building-and-Running).

## Project Layout

```
obsidian-server-panel/
  src-actix/          Rust backend (Actix Web)
  src/                React frontend (TypeScript + Vite)
  crates/             Workspace crates (backups, database, installer, etc.)
  resources/sql/      SQL schema files per backend (sqlite/, mysql/, postgres/)
  justfile            Build recipes (run `just --list` to see all)
```

## Running in Development

Start the backend in debug mode. It automatically spawns the Vite dev server with HMR:

```bash
pnpm install          # first time only
just run              # SQLite (default)
just run postgres     # PostgreSQL
```

The backend listens on `http://localhost:80` (configurable with `--port`). In debug mode it proxies frontend requests to the Vite dev server on port 3000.

### Watch Mode

Auto-rebuild the backend on file changes (requires [`cargo-watch`](https://github.com/watchexec/cargo-watch)):

```bash
just watch              # SQLite
just watch postgres     # PostgreSQL
```

### Frontend Only

Run the Vite dev server independently:

```bash
just dev-frontend
```

## Database Backends

The backend compiles against exactly one database at a time via Cargo feature flags. Every `just` recipe accepts an optional `feature` argument that defaults to `sqlite`.

```bash
just run sqlite       # explicit
just run mysql
just run postgres
```

SQL schema files live under `resources/sql/<backend>/`. When modifying the schema, update all three directories.

## Code Quality

### Linting

```bash
just clippy              # Single backend (default: sqlite)
just clippy postgres     # Single backend
just clippy-all          # All three backends sequentially
```

### Testing

```bash
just test                # Single backend (default: sqlite)
just test postgres       # Single backend
just test-all            # All three backends sequentially
```

### TypeScript

```bash
just check-frontend      # tsc --noEmit
```

### All Checks

Run frontend type checking followed by clippy for all backends:

```bash
just check-all
```

## Building Releases

### Single Backend

Build frontend + release backend and package into a zip:

```bash
just build              # SQLite
just build postgres     # PostgreSQL
```

Output: `target/dist/obsidian-server-<os>-<arch>-<backend>.zip`

### All Backends

```bash
just build-all
```

Produces one zip per backend under `target/dist/`.

### Frontend or Backend Individually

```bash
just build-frontend              # TypeScript check + Vite build -> target/wwwroot
just build-backend-release       # Release build (SQLite default)
just build-backend-release mysql # Release build (MySQL)
```

## Cleanup

```bash
just clean    # runs cargo clean
```
