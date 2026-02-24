# Building & Running

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Rust | 1.85+ | Backend compilation (edition 2024) |
| Node.js | 20+ | Frontend build tooling |
| pnpm | 8+ | Frontend package manager |

### Platform-Specific Requirements

**Windows:**
- Visual Studio Build Tools (MSVC toolchain)
- The build links `resources/win32.lib` for Windows resource embedding

**macOS:**
- Xcode Command Line Tools (`xcode-select --install`)

**Linux:**
- `gcc`, `g++`, `pkg-config`
- For ARM64 cross-compilation: `gcc-aarch64-linux-gnu`, `g++-aarch64-linux-gnu`

## Database Feature Flag

The project requires exactly one database backend feature. This is enforced at compile time -- omitting the feature or enabling multiple features produces a compile error.

| Feature | Backend | When to Use |
|---------|---------|-------------|
| `sqlite` | SQLite | Default for local/single-node deployments |
| `mysql` | MySQL | Shared database across multiple panel instances |
| `postgres` | PostgreSQL | Shared database across multiple panel instances |

Pass the feature flag to all `cargo` commands:

```bash
cargo build --features sqlite
cargo run --features sqlite
cargo test --features sqlite
```

## Development Mode

Development mode starts the backend with debug assertions enabled and automatically spawns a Vite dev server for frontend hot-module replacement.

```bash
# Install frontend dependencies (first time only)
pnpm install

# Start the backend in debug mode (spawns Vite dev server automatically)
cargo run --features sqlite
```

In debug mode:
- The working directory is set to `./target/dev-env`
- Vite dev server runs on port 3000 with HMR
- The backend proxies frontend requests to the Vite server
- SQL statements are logged at `Debug` level

The frontend is accessible at `http://localhost:80` (or whatever `--port` is set to). The Vite dev server at `http://localhost:3000` is used internally for HMR -- connect through the backend port.

## Production Build

### Frontend Only

```bash
pnpm run build:frontend
```

This runs TypeScript checking (`tsc`) then Vite build. Output goes to `target/wwwroot/`, which the backend serves as static files in release mode.

### Backend Only

```bash
cargo build --release --features sqlite
```

The release profile is configured for size optimization:
- `opt-level = "z"` (optimize for size)
- `lto = true` (link-time optimization)
- `codegen-units = 1` (single codegen unit)
- `strip = true` (strip debug symbols)
- `panic = "abort"` (no unwinding)

### Full Build

```bash
pnpm run build:frontend && cargo build --release --features sqlite
```

Or using the npm script (which uses the same steps):

```bash
npm run build
```

The compiled binary is at `target/release/obsidian_server_panel` (or `.exe` on Windows).

## Running

```bash
# Default: port 80, SQLite
./obsidian_server_panel

# Custom port
./obsidian_server_panel --port 8080

# With UPnP port forwarding
./obsidian_server_panel --port 8080 --forward_webpanel
```

See [Configuration](Configuration) for all CLI arguments and environment variables.

## Docker

The project includes a Dockerfile for containerized deployment using a two-stage Alpine-based build.

### Build the Image

```bash
docker build -t obsidian-server-panel .
```

### Run

```bash
docker run -d \
  -p 3698:3698 \
  -v obsidian-data:/app \
  --name obsidian \
  obsidian-server-panel
```

The container exposes port `3698` by default (set via `SERVER_PORT` environment variable in the Dockerfile).

### Docker Compose

```yaml
version: "3.8"
services:
  obsidian:
    build: .
    ports:
      - "3698:3698"
    volumes:
      - obsidian-data:/app
    restart: unless-stopped

volumes:
  obsidian-data:
```

### Container Registry

Pre-built images are published to GitHub Container Registry on tag pushes:

```bash
docker pull ghcr.io/obsidian-minecraft-server-portal/server:latest
docker run -d -p 3698:3698 -v obsidian-data:/app ghcr.io/obsidian-minecraft-server-portal/server:latest
```

## Cross-Platform Builds

The CI pipeline builds for 6 targets across 3 operating systems:

| OS | Architecture | Target Triple |
|----|-------------|---------------|
| Windows | x86_64 | `x86_64-pc-windows-msvc` |
| Windows | ARM64 | `aarch64-pc-windows-msvc` |
| Linux | x86_64 | `x86_64-unknown-linux-gnu` |
| Linux | ARM64 | `aarch64-unknown-linux-gnu` |
| macOS | x86_64 (Intel) | `x86_64-apple-darwin` |
| macOS | ARM64 (Apple Silicon) | `aarch64-apple-darwin` |

Cross-compilation linkers are configured in `.cargo/config.toml`.

## Testing

```bash
# Run all Rust tests
cargo test --features sqlite

# Run tests for a specific crate
cargo test -p obsidian_database --features sqlite
cargo test -p modrinth
cargo test -p curseforge
```
