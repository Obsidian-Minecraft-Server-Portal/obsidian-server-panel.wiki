# Crate: obsidian-installer

**Package:** `obsidian-installer`
**Path:** `crates/installer/app/`
**Dependencies:** `oim` (installer library), Slint (UI toolkit)
**Platform deps (Windows):** `windows` (DWM, Shell, GDI, Threading), `winreg`, `winresource`

A GUI installer application for the Obsidian Server Panel built with the [Slint](https://slint.dev/) UI toolkit.

## Overview

This is the user-facing installer that guides users through installing, updating, or uninstalling the Obsidian Server Panel. It uses the [oim](Crate-OIM) library for the actual installation logic and provides a graphical interface.

## Features

- Graphical installation wizard
- Install path selection
- Service registration options
- Progress tracking during download and installation
- Uninstall functionality

## Platform-Specific Code

### Windows
- **DWM integration** -- Window styling and composition
- **UAC elevation** (`elevation.rs`) -- Request administrator privileges when needed
- **Win32 dialogs** (`dialogs.rs`) -- Native file/folder selection
- **Window management** (`window.rs`) -- Window positioning and styling
- **Startup integration** (`startup.rs`) -- Auto-start configuration
- **Resource embedding** -- Application icon via `winresource` build dependency

### Build Dependencies (Windows)
- `winresource` -- Embeds Windows resources (icon, version info) in the executable

## Slint UI

The installer uses Slint's declarative UI language with the `winit` backend for native window rendering. UI definitions are in `.slint` files alongside the Rust source.

## Source

- `crates/installer/app/src/main.rs` -- Application entry point
- `crates/installer/app/src/dialogs.rs` -- File/folder dialogs
- `crates/installer/app/src/elevation.rs` -- UAC elevation (Windows)
- `crates/installer/app/src/startup.rs` -- Auto-start configuration
- `crates/installer/app/src/window.rs` -- Window management
