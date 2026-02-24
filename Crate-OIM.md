# Crate: oim (Obsidian Installation Manager)

**Package:** `oim`
**Path:** `crates/installer/lib/`
**Dependencies:** `semver`, `serde`, `reqwest`, `tar`, `flate2`, `zip`, `anyhow`, `tokio`, `futures`
**Platform deps (Windows):** `winreg`, `windows-service`, `windows`

A library for managing Obsidian Server Panel installations. Handles downloading releases, installing/uninstalling the panel, and OS service registration.

## Overview

The OIM library provides programmatic control over the panel installation lifecycle:

- **Download** -- Fetch releases from GitHub with progress tracking
- **Install** -- Extract and place binaries in the correct location
- **Uninstall** -- Remove installed files and service registrations
- **Service management** -- Register/unregister as a system service
- **Self-update** -- Replace the running binary with a new version

## Platform Support

The library has extensive platform-specific code:

### Windows
- Registry integration (`winreg`) for install path tracking
- Windows Service management (`windows-service`)
- Win32 APIs for security, file system operations
- 23+ `#[cfg(target_os)]` blocks for Windows-specific behavior

### Linux
- Different installation paths
- systemd service management
- Standard Unix file operations

## Panel Integration

This crate is used by the [obsidian-installer](Crate-Installer) GUI application, not by the server panel itself. It provides the installation logic that the GUI drives.

## Source

- `crates/installer/lib/src/lib.rs` -- Public API
- Platform-specific modules with `#[cfg(target_os)]` guards throughout
