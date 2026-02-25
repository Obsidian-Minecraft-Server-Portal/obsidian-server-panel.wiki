# Crate: fabric-loader

**Package:** `fabric-loader`
**Path:** `crates/fabric_loader/`
**Dependencies:** `cache`, `reqwest`, `serde`, `serde_json`, `anyhow`, `thiserror`, `tokio`, `futures`

A Rust client library for the [Fabric Meta API](https://meta.fabricmc.net/) with built-in response caching. Handles version fetching and server JAR installation.

## Overview

- Queries the Fabric Meta API for loader, installer, and intermediary versions
- Downloads combined server JARs (no separate installer step needed)
- Built-in `TtlCache` with configurable TTLs per endpoint type
- Supports custom base URLs for testing
- Update checking for loader versions

## Key Types

| Type | Description |
|------|-------------|
| `FabricClient` | Main API client with caching |
| `FabricVersionList` | Combined list of installer and loader versions |
| `FabricInstallerVersion` | Installer version entry (url, maven, version, stable) |
| `FabricLoaderVersion` | Loader version entry (build, version, stable) |
| `FabricLoaderInfo` | Loader + intermediary info for a specific MC version |
| `FabricIntermediaryVersion` | Intermediary mapping version |
| `FabricInstallResult` | Result of server installation (path to server JAR) |
| `FabricUpdateInfo` | Available update details |
| `FabricError` | Error enum with variants for HTTP, deserialization, API, IO errors |

## Caching TTLs

| Data | Default TTL |
|------|-------------|
| Full version list (loader + installer) | 6 hours |
| Loader versions per MC version | 30 minutes |
| Installer versions | 6 hours |

## API Methods

### Version Queries

```rust
use fabric_loader::FabricClient;

let client = FabricClient::new();

// Get all versions (installers + loaders)
let versions = client.get_versions().await?;

// Get loader versions for a specific MC version
let loaders = client.get_loader_versions("1.21.4").await?;

// Get installer versions
let installers = client.get_installer_versions().await?;

// Get latest stable installer
let stable = client.get_latest_stable_installer().await?;
```

### Server Installation

Fabric uses a combined server JAR that bundles the Minecraft server, loader, and intermediary mappings. No separate installer step is needed.

```rust
use std::path::Path;

let result = client.install_server(
    "1.21.4",
    "0.16.9",
    Path::new("./server"),
    Some(&|downloaded, total| {
        println!("Progress: {}/{}", downloaded, total);
    }),
).await?;

println!("Installed to: {}", result.server_jar.display());
```

### Update Checking

```rust
let update = client.check_for_update("1.21.4", "0.15.0").await?;
if let Some(info) = update {
    println!("New version: {} -> {}", info.current_loader_version, info.latest_loader_version);
    println!("Download: {}", info.download_url);
}
```

### URL Builder

```rust
// Build server JAR URL without downloading
let url = FabricClient::server_jar_url("1.21.4", "0.16.9", "1.0.1");
```

## Feature Flags

| Feature | Description |
|---------|-------------|
| `logging` | Enable `log` crate integration for request logging |

## Panel Integration

In the panel, the Fabric client is used in:
- `src-actix/fabric_endpoint.rs` -- Proxies `/api/fabric/versions` endpoint
- `src-actix/server/updates/update_checker.rs` -- Checks for Fabric loader updates

The frontend calls `/api/fabric/versions` instead of the external Fabric Meta API directly.

## Examples

```bash
# List available versions
cargo run --example fabric_list_versions -p fabric-loader

# Check for updates
cargo run --example fabric_check_update -p fabric-loader
```

## Testing

```bash
cargo test -p fabric-loader
```

20 unit tests covering URL generation, model serialization/deserialization, error types, client construction, and cache operations.

## Source

- `crates/fabric_loader/src/client.rs` -- `FabricClient` with caching and installation
- `crates/fabric_loader/src/models.rs` -- Response types
- `crates/fabric_loader/src/error.rs` -- `FabricError` enum
- `crates/fabric_loader/src/lib.rs` -- Public re-exports
