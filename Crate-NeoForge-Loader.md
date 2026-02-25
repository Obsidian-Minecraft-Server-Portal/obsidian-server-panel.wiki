# Crate: neoforge-loader

**Package:** `neoforge-loader`
**Path:** `crates/neoforge_loader/`
**Dependencies:** `cache`, `reqwest`, `serde`, `serde_json`, `anyhow`, `thiserror`, `tokio`, `tokio-interactive`, `futures`

A Rust client library for the [NeoForge](https://neoforged.net/) mod loader. Handles version fetching, installer download, server installation, and start script parsing.

## Overview

- Queries the NeoForge Maven API for available versions
- Maps Minecraft versions to NeoForge versions (MC `1.X.Y` → NeoForge `X.Y.*`)
- Downloads NeoForge installer JARs with progress callbacks
- Runs the installer via `tokio_interactive::AsynchronousInteractiveProcess`
- Parses generated `run.bat`/`run.sh` scripts to extract `@libraries/...` java arguments
- Built-in `TtlCache` for version data
- Supports custom base URLs for testing

## Key Types

| Type | Description |
|------|-------------|
| `NeoForgeClient` | Main API client with caching, download, and installation |
| `NeoForgeVersionList` | Maven API response with `is_snapshot` flag and version list |
| `NeoForgeInstallResult` | Installation result (server_jar, java_args, exit_code) |
| `NeoForgeInstallOptions` | Configuration for the installation process |
| `NeoForgeUpdateInfo` | Available update details |
| `NeoForgeError` | Error enum covering HTTP, deserialization, API, installer, and parse errors |

## Version Mapping

NeoForge uses a version scheme that encodes the Minecraft version. MC `1.X.Y` maps to NeoForge versions starting with `X.Y`:

| Minecraft | NeoForge Prefix | Example |
|-----------|----------------|---------|
| 1.21.4 | 21.4 | 21.4.108, 21.4.107, ... |
| 1.20.1 | 20.1 | 20.1.120, 20.1.119, ... |

The `get_versions_for_mc()` method handles this mapping automatically by stripping the `1.` prefix from the MC version.

## Caching TTLs

| Data | Default TTL |
|------|-------------|
| Version list | 6 hours |

## API Methods

### Version Queries

```rust
use neoforge_loader::NeoForgeClient;

let client = NeoForgeClient::new();

// Get all NeoForge versions
let all = client.get_versions().await?;
println!("Total: {}, Snapshot: {}", all.versions.len(), all.is_snapshot);

// Get versions for a specific MC version
let versions = client.get_versions_for_mc("1.21.4").await?;
// Returns versions starting with "21.4"
```

### Server Installation

NeoForge installation follows the same multi-step process as Forge: download installer, run with Java, parse start script.

```rust
use neoforge_loader::{NeoForgeClient, NeoForgeInstallOptions};
use std::path::Path;

let client = NeoForgeClient::new();

let result = client.install_server(NeoForgeInstallOptions {
    neoforge_version: "21.4.108",
    install_dir: Path::new("./server"),
    java_executable: "java",
    download_progress: Some(Box::new(|downloaded, total| {
        println!("Progress: {}/{}", downloaded, total);
    })),
}).await?;

println!("Java args: {}", result.java_args);
// Typically: @libraries/net/neoforged/neoforge/21.4.108/unix_args.txt
```

The installation steps (also available individually):

1. **`download_installer()`** -- Downloads the installer JAR
2. **`run_installer()`** -- Runs `java -jar installer.jar -installServer` via `tokio_interactive`
3. Script parsing extracts the `@libraries/...` argument from `run.bat`/`run.sh`

### Update Checking

```rust
let update = client.check_for_update("1.21.4", "21.4.0").await?;
if let Some(info) = update {
    println!("{} -> {}", info.current_version, info.latest_version);
}
```

### URL Builder

```rust
let url = NeoForgeClient::installer_url("21.4.108");
// https://maven.neoforged.net/releases/net/neoforged/neoforge/21.4.108/neoforge-21.4.108-installer.jar
```

## Feature Flags

| Feature | Description |
|---------|-------------|
| `logging` | Enable `log` crate integration for request logging |

## Panel Integration

In the panel, the NeoForge client is used in:
- `src-actix/neoforge_endpoint.rs` -- Proxies `/api/neoforge/versions` endpoint
- `src-actix/server/forge_server.rs` -- Server installation workflow (shared with Forge)
- `src-actix/server/updates/update_checker.rs` -- Checks for NeoForge updates

The frontend calls `/api/neoforge/versions` instead of the external NeoForge Maven API directly.

## Examples

```bash
# List available versions
cargo run --example neoforge_list_versions -p neoforge-loader

# Check for updates
cargo run --example neoforge_check_update -p neoforge-loader
```

## Testing

```bash
cargo test -p neoforge-loader
```

35 unit tests covering URL generation, MC version prefix stripping, model serialization, script parsing (Windows/Unix/edge cases), error types, and client construction.

## Source

- `crates/neoforge_loader/src/client.rs` -- `NeoForgeClient` with caching and version queries
- `crates/neoforge_loader/src/install.rs` -- Download and installation logic
- `crates/neoforge_loader/src/script_parser.rs` -- Start script parsing
- `crates/neoforge_loader/src/models.rs` -- Response types
- `crates/neoforge_loader/src/error.rs` -- `NeoForgeError` enum
- `crates/neoforge_loader/src/lib.rs` -- Public re-exports
