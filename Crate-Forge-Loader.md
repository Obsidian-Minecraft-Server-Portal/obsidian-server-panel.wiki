# Crate: forge-loader

**Package:** `forge-loader`
**Path:** `crates/forge_loader/`
**Dependencies:** `cache`, `reqwest`, `serde`, `serde_json`, `anyhow`, `thiserror`, `tokio`, `tokio-interactive`, `futures`

A Rust client library for the [Minecraft Forge](https://files.minecraftforge.net/) mod loader. Handles version fetching, installer download, server installation, and start script parsing.

## Overview

- Queries the Forge Maven metadata and promotions APIs
- Downloads Forge installer JARs with progress callbacks
- Runs the installer via `tokio_interactive::AsynchronousInteractiveProcess`
- Parses generated `run.bat`/`run.sh` scripts to extract `@libraries/...` java arguments
- Built-in `TtlCache` for version and promotion data
- Recommended/latest version resolution with fallback

## Key Types

| Type | Description |
|------|-------------|
| `ForgeClient` | Main API client with caching, download, and installation |
| `ForgeVersionMap` | `HashMap<String, Vec<String>>` mapping MC versions to Forge versions |
| `ForgePromotions` | Recommended/latest version promotions per MC version |
| `ForgeInstallResult` | Installation result (server_jar, java_args, exit_code) |
| `ForgeInstallOptions` | Configuration for the installation process |
| `ForgeUpdateInfo` | Available update details (includes `is_recommended` flag) |
| `ForgeError` | Error enum covering HTTP, deserialization, API, installer, and parse errors |

## Caching TTLs

| Data | Default TTL |
|------|-------------|
| Version map | 6 hours |
| Promotions (recommended/latest) | 30 minutes |

## API Methods

### Version Queries

```rust
use forge_loader::ForgeClient;

let client = ForgeClient::new();

// Get all versions: {mc_version: [forge_versions]}
let versions = client.get_versions().await?;

// Get Forge versions for a specific MC version
let forge_versions = client.get_versions_for_mc("1.20.1").await?;

// Get promotions (recommended/latest builds)
let promotions = client.get_promotions().await?;

// Get recommended version (falls back to latest)
let recommended = client.get_recommended_version("1.20.1").await?;
```

### Server Installation

Forge installation requires a multi-step process: download the installer JAR, run it with Java, then parse the generated start script.

```rust
use forge_loader::{ForgeClient, ForgeInstallOptions};
use std::path::Path;

let client = ForgeClient::new();

let result = client.install_server(ForgeInstallOptions {
    mc_version: "1.20.1",
    forge_version: "47.3.22",
    install_dir: Path::new("./server"),
    java_executable: "java",
    download_progress: Some(Box::new(|downloaded, total| {
        println!("Progress: {}/{}", downloaded, total);
    })),
}).await?;

println!("Java args: {}", result.java_args);
// Typically: @libraries/net/minecraftforge/forge/1.20.1-47.3.22/win_args.txt
```

The installation steps (also available individually):

1. **`download_installer()`** -- Downloads the installer JAR to the target directory
2. **`run_installer()`** -- Runs `java -jar installer.jar -installServer` via `tokio_interactive`
3. Script parsing extracts the `@libraries/...` argument from the generated `run.bat`/`run.sh`

### Update Checking

```rust
let update = client.check_for_update("1.20.1", "1.20.1-47.3.0").await?;
if let Some(info) = update {
    println!("{} -> {}", info.current_version, info.latest_version);
    println!("Recommended: {}", info.is_recommended);
}
```

### URL Builder

```rust
let url = ForgeClient::installer_url("1.20.1", "47.3.22");
// https://maven.minecraftforge.net/net/minecraftforge/forge/1.20.1-47.3.22/forge-1.20.1-47.3.22-installer.jar
```

## Start Script Parsing

After installation, Forge generates a `run.bat` (Windows) or `run.sh` (Unix) that contains the java launch command. The `script_parser` module extracts the `@libraries/...` argument:

```text
# Example run.bat content:
@echo off
java @libraries/net/minecraftforge/forge/1.20.1-47.3.22/win_args.txt %*
pause
```

The parser finds the `java` line and extracts `@libraries/net/minecraftforge/forge/1.20.1-47.3.22/win_args.txt`.

## Feature Flags

| Feature | Description |
|---------|-------------|
| `logging` | Enable `log` crate integration for request logging |

## Panel Integration

In the panel, the Forge client is used in:
- `src-actix/forge_endpoint.rs` -- Proxies `/api/forge/versions` endpoint
- `src-actix/server/forge_server.rs` -- Server installation workflow
- `src-actix/server/updates/update_checker.rs` -- Checks for Forge updates

## Examples

```bash
# List available versions and promotions
cargo run --example forge_list_versions -p forge-loader

# Check for updates
cargo run --example forge_check_update -p forge-loader
```

## Testing

```bash
cargo test -p forge-loader
```

31 unit tests covering URL generation, model serialization, script parsing (Windows/Unix/edge cases), error types, and client construction.

## Source

- `crates/forge_loader/src/client.rs` -- `ForgeClient` with caching and version queries
- `crates/forge_loader/src/install.rs` -- Download and installation logic
- `crates/forge_loader/src/script_parser.rs` -- Start script parsing
- `crates/forge_loader/src/models.rs` -- Response types
- `crates/forge_loader/src/error.rs` -- `ForgeError` enum
- `crates/forge_loader/src/lib.rs` -- Public re-exports
