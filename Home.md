# Obsidian Server Panel

Obsidian Server Panel is a web-based Minecraft server management system. It provides a modern interface for creating, configuring, and monitoring multiple Minecraft servers with support for Vanilla, Fabric, Forge, NeoForge, and Quilt mod loaders.

The application consists of a **Rust backend** (Actix Web) and a **React frontend** (TypeScript + Vite), with real-time console streaming, file management, mod discovery, automated backups, and Java runtime management.

## Quick Links

### Getting Started
- [Building from Source (Quick Start)](Building-from-Source) -- Get up and running fast with `just`
- [Building & Running](Building-and-Running) -- Full build guide for Windows, macOS, Linux, and Docker
- [Development Guide](Development-Guide) -- Day-to-day workflow, watch mode, testing, linting
- [Justfile Reference](Justfile-Reference) -- Complete table of all `just` recipes
- [Configuration](Configuration) -- CLI arguments, environment variables, and settings

### Architecture
- [Project Overview](Project-Overview) -- High-level system design and tech stack
- [Backend Architecture](Backend-Architecture) -- Actix Web server, modules, database, real-time streams
- [Frontend Architecture](Frontend-Architecture) -- React providers, routing, theming
- [Permission System](Permission-System) -- Bitflag-based user permissions

### API Reference
- [Authentication API](API-Authentication) -- Login, registration, user management
- [Server Management API](API-Server-Management) -- Server CRUD, lifecycle, console, updates
- [Filesystem API](API-Filesystem) -- File browsing, editing, upload/download, archive operations
- [Backup API](API-Backups) -- Full/incremental/world-only backups with scheduling
- [Host & Monitoring API](API-Host-Monitoring) -- System resources, Java runtimes, settings, updater, actions, notifications
- [Platform APIs](API-Platforms) -- Modrinth and CurseForge mod discovery (proxied)

### Internal Crates
- [Crate Overview](Crate-Overview) -- All 9 workspace crates with dependency graph
- Individual crate docs: [cache](Crate-Cache) | [modrinth](Crate-Modrinth) | [curseforge](Crate-Curseforge) | [obsidian_database](Crate-Database) | [obsidian-backups](Crate-Backups) | [obsidian-scheduler](Crate-Scheduler) | [obsidian-upnp](Crate-UPnP) | [oim](Crate-OIM) | [obsidian-installer](Crate-Installer)

## Key Features

- **Multi-server management** -- Create and run multiple Minecraft servers simultaneously
- **Mod loader support** -- Vanilla, Fabric, Forge, NeoForge, Quilt with automatic installer integration
- **Real-time console** -- Server-Sent Events for live console output and command input
- **Mod discovery** -- Browse and install mods from Modrinth and CurseForge directly in the panel
- **File manager** -- In-browser file browsing, Monaco editor for config files, archive operations
- **Backup system** -- Full, incremental, and world-only backups with cron scheduling and retention policies
- **Java management** -- Automatic Java runtime detection, download, and version mapping
- **System monitoring** -- Real-time CPU, RAM, disk, and network usage via SSE
- **Multi-database** -- SQLite (default), MySQL, or PostgreSQL via feature flags
- **Accessibility themes** -- Dark mode with deuteranopia, tritanopia, and monochrome variants
- **Cross-platform** -- Windows (x64/ARM64), Linux (x64/ARM64), macOS (Intel/Apple Silicon), Docker
