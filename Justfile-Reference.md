# Justfile Reference

The project uses [`just`](https://github.com/casey/just) as its command runner. Run `just --list` in the repository root to see all recipes in your terminal.

All recipes that accept a `feature` argument default to `sqlite`. Pass `mysql` or `postgres` to target a different database backend.

## Frontend

| Recipe | Description |
|--------|-------------|
| `just build-frontend` | TypeScript check + Vite build to `target/wwwroot` |
| `just dev-frontend` | Start Vite dev server with HMR (port 3000) |

## Backend

| Recipe | Description |
|--------|-------------|
| `just build-backend [feature]` | Debug build for a database backend |
| `just build-backend-release [feature]` | Release build for a database backend |
| `just clippy [feature]` | Run clippy for a database backend |
| `just test [feature]` | Run tests for a database backend |

**Examples:**

```bash
just build-backend              # debug, sqlite
just build-backend postgres     # debug, postgres
just build-backend-release mysql  # release, mysql
```

## Full Build + Packaging

| Recipe | Description |
|--------|-------------|
| `just build [feature]` | Build frontend + release backend, package into zip |
| `just build-all` | Build and package for all three backends |

Output goes to `target/dist/obsidian-server-<os>-<arch>-<feature>.zip`.

**Examples:**

```bash
just build              # sqlite zip
just build postgres     # postgres zip
just build-all          # sqlite + mysql + postgres zips
```

## Development

| Recipe | Description |
|--------|-------------|
| `just run [feature]` | Run backend in debug mode |
| `just run-release [feature]` | Run backend in release mode |
| `just watch [feature]` | Watch for changes and rebuild (requires `cargo-watch`) |

## Quality

| Recipe | Description |
|--------|-------------|
| `just clippy-all` | Run clippy for sqlite, mysql, and postgres |
| `just test-all` | Run tests for sqlite, mysql, and postgres |
| `just check-frontend` | TypeScript type check (`tsc --noEmit`) |
| `just check-all` | Frontend types + clippy for all backends |

## Cleanup

| Recipe | Description |
|--------|-------------|
| `just clean` | Remove all build artifacts (`cargo clean`) |
