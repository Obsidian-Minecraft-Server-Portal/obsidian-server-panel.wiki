# Crate: obsidian-upnp

**Package:** `obsidian-upnp`
**Path:** `crates/upnp/`
**Version:** 0.2.0
**Edition:** Rust 2024
**Dependencies:** `easy-upnp`, `tokio`, `log`, `obsidian-scheduler`, `anyhow`, `thiserror`

An async-first wrapper for UPnP port forwarding with automatic lease renewal via `obsidian-scheduler`.

## Overview

The crate provides a global `UpnpManager` singleton that manages UPnP port mappings on the local router via the IGD protocol. It wraps the synchronous `easy-upnp` crate with `tokio::task::spawn_blocking` to avoid blocking the async runtime. Port leases are automatically renewed every 5 minutes using a `CallbackTimer` from `obsidian-scheduler`, with a 10-minute lease duration (2x buffer) to prevent expiry if a renewal cycle is delayed.

## Architecture

### Three-Phase Lock Pattern

All mutating operations (`add_port`, `remove_port`) use a three-phase lock pattern to avoid holding the async mutex across blocking network I/O:

1. **Phase 1** -- Acquire lock, validate state, release lock
2. **Phase 2** -- Perform blocking UPnP network call via `spawn_blocking` (no lock held)
3. **Phase 3** -- Re-acquire lock, store result, manage renewal timer

### Singleton Access

The manager uses `std::sync::OnceLock` for a lock-free, lazy-initialized global singleton:

```rust
use obsidian_upnp::UpnpManager;

let manager = UpnpManager::global();
```

## API

### `UpnpManager`

| Method | Description |
|--------|-------------|
| `global() -> &'static UpnpManager` | Get the global singleton instance |
| `add_port(port, description, protocol) -> Result<(), UpnpError>` | Forward a port via UPnP and start renewal if needed |
| `remove_port(port) -> Result<(), UpnpError>` | Remove a port mapping; stops renewal timer if last port |
| `remove_all_ports() -> Result<(), UpnpError>` | Shutdown cleanup -- stops timer and deletes all mappings |
| `get_ports() -> Vec<PortMapping>` | Snapshot of all currently active port mappings |
| `has_port(port) -> bool` | Check whether a specific port is mapped |

### `PortMapping`

```rust
pub struct PortMapping {
    pub port: u16,
    pub description: String,
    pub protocol: PortMappingProtocol,
}
```

### `UpnpError`

```rust
pub enum UpnpError {
    PortNotFound(u16),          // remove_port on unmapped port
    PortAlreadyMapped(u16),     // add_port on already-mapped port
    UpnpOperationFailed(String), // network-level failure
    RenewalError(String),        // renewal timer start/stop failure
}
```

### Re-exports

`PortMappingProtocol` is re-exported from `easy-upnp` so consumers don't need a direct dependency on it.

## Usage Example

```rust
use obsidian_upnp::{UpnpManager, PortMappingProtocol};

// Forward a port
UpnpManager::global()
    .add_port(25565, "Minecraft Server".into(), PortMappingProtocol::TCP)
    .await?;

// Check if a port is mapped
if UpnpManager::global().has_port(25565).await {
    println!("Port 25565 is forwarded");
}

// Remove a single port
UpnpManager::global().remove_port(25565).await?;

// Shutdown: remove all ports at once
UpnpManager::global().remove_all_ports().await?;
```

## Port Renewal

When the first port is added, a `CallbackTimer` is started that renews all active port leases every 5 minutes. The renewal:

- Clones the current port list under a short lock
- Calls `easy_upnp::add_ports` via `spawn_blocking` to re-register all mappings
- Logs individual renewal successes/failures without stopping the timer

When the last port is removed (via `remove_port` or `remove_all_ports`), the timer is automatically stopped.

## Panel Integration

The panel uses UPnP for two purposes:

1. **Web panel forwarding** -- When the `--forward-webpanel` CLI flag is set, the panel's HTTP port is forwarded on startup (`lib.rs`) and removed on shutdown
2. **Game server forwarding** -- When a server has `upnp: true`, its game port is forwarded on start (`server_actions.rs`) and removed on stop/crash

Port cleanup on server stop and crash prevents UPnP port leaks -- ports are always cleaned up regardless of how the server exits.

## Source

- `crates/upnp/src/lib.rs` -- Module declarations and re-exports
- `crates/upnp/src/manager.rs` -- `UpnpManager` singleton, three-phase lock operations, renewal timer
- `crates/upnp/src/error.rs` -- `UpnpError` enum with `thiserror`
