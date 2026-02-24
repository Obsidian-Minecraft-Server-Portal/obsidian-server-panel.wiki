# Crate: modrinth

**Package:** `modrinth`
**Path:** `crates/modrinth/`
**Dependencies:** `cache`, `reqwest`, `serde`, `serde_json`, `anyhow`, `thiserror`, `tokio`, `urlencoding`

A Rust client library for the [Modrinth API v2](https://docs.modrinth.com/) with built-in response caching.

## Overview

- Full coverage of search, project, version, and tag endpoints
- `SearchBuilder` for fluent query construction with facets
- Built-in `TtlCache` with configurable TTLs per endpoint type
- Supports custom base URLs for testing (wiremock)

## Key Types

| Type | Description |
|------|-------------|
| `ModrinthClient` | Main API client with caching |
| `SearchBuilder` | Fluent builder for search queries |
| `SearchResult` | Paginated search response |
| `Project` | Project details (mod, modpack, etc.) |
| `Version` | A specific version/release of a project |
| `Category` | Modrinth category (e.g., "adventure", "tech") |
| `GameVersion` | Minecraft version (e.g., "1.20.1") |
| `Loader` | Mod loader (e.g., "fabric", "forge") |

## Caching TTLs

| Data | Default TTL |
|------|-------------|
| Tags (categories, game versions, loaders) | 6 hours |
| Search results | 5 minutes |
| Project details | 15 minutes |
| Version lists | 10 minutes |

## Usage

```rust
use modrinth::ModrinthClient;

let client = ModrinthClient::new();

// Search for mods
let results = client.search()
    .query("fabric api")
    .project_type("mod")
    .loader("fabric")
    .game_version("1.20.1")
    .limit(10)
    .send()
    .await?;

// Get a specific project
let project = client.get_project("fabric-api").await?;

// Get project versions
let versions = client.get_project_versions("fabric-api").await?;
```

## Feature Flags

| Feature | Description |
|---------|-------------|
| `logging` | Enable `log` crate integration for request logging |

## Panel Integration

In the panel, the Modrinth client is accessed via a `OnceLock<ModrinthClient>` singleton in `src-actix/platforms/modrinth/mod.rs`. API requests from the frontend are proxied through the backend endpoints at `/api/platform/modrinth/`. See [Platform APIs](API-Platforms).

## Testing

The crate uses `wiremock` for mock-based integration tests. Tests use a custom base URL pointing to the mock server.

```bash
cargo test -p modrinth
```

## Source

- `crates/modrinth/src/client.rs` -- `ModrinthClient` and `SearchBuilder`
- `crates/modrinth/src/models/` -- Response types
- `crates/modrinth/src/error.rs` -- Error types
- `crates/modrinth/README.md` -- Comprehensive standalone documentation
