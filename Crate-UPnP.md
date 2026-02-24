# Crate: obsidian-upnp

**Package:** `obsidian-upnp`
**Path:** `crates/upnp/`
**Dependencies:** `easy-upnp`, `lazy_static`, `log`, `obsidian-scheduler`

A UPnP port mapping wrapper for TCP ports. Uses `easy-upnp` for the actual UPnP IGD protocol and `obsidian-scheduler` for automatic port renewal.

## Overview

The crate manages a global singleton (`UPNP_SINGLETON`) that tracks open port mappings. Each port mapping is automatically renewed every 5 minutes via a scheduled callback timer. Port mappings are created with a 5-minute lease duration to match the renewal interval.

## API

### Macros

```rust
// Open a port
open_port!(8080, "Obsidian Server Panel");

// Close a specific port
close_port!(8080);

// Close all open ports
close_all_ports!();
```

### Struct API

The underlying `OpenPorts` struct provides:

| Method | Description |
|--------|-------------|
| `add_port(port, description)` | Open a TCP port mapping and start renewal |
| `remove_port(port)` | Close a port mapping and stop renewal |
| `clear_ports()` | Close all port mappings |
| `get_ports()` | List currently open ports |

## Port Renewal

When the first port is added, a background renewal thread is spawned that refreshes all port mappings every 5 minutes. Individual ports also have their own scheduler-based renewal via `add_schedule!`. This ensures UPnP leases don't expire while the panel is running.

## Panel Usage

The panel uses UPnP for two purposes:

1. **Web panel forwarding** -- When `--forward_webpanel` CLI flag is set, the panel's HTTP port is forwarded via UPnP
2. **Game server forwarding** -- When `auto_port_forward` is enabled in settings, Minecraft server ports are forwarded

On panel shutdown, `close_all_ports!()` is called to clean up all UPnP mappings.

## Source

- `crates/upnp/src/upnp.rs` -- `OpenPorts` struct, macros, renewal logic
- `crates/upnp/src/lib.rs` -- Module re-export
