# Crate: curseforge

**Package:** `curseforge`
**Path:** `crates/curseforge/`
**Dependencies:** `cache`, `reqwest`, `serde`, `serde_json`, `anyhow`, `thiserror`, `tokio`, `urlencoding`

A Rust client library for the [CurseForge API v1](https://docs.curseforge.com/) with built-in response caching.

## Overview

- Search, mod details, file listings, and category endpoints
- `SearchBuilder` for fluent query construction
- `DataWrapper<T>` handles CurseForge's `{ "data": ... }` envelope automatically
- Built-in `TtlCache` with configurable TTLs
- API key passed at client construction time

## Key Types

| Type | Description |
|------|-------------|
| `CurseForgeClient` | Main API client (requires API key) |
| `SearchBuilder` | Fluent builder for search queries |
| `Mod` | Mod details (name, summary, downloads, etc.) |
| `File` | A specific file/release of a mod |
| `Category` | CurseForge category |
| `SearchResult` | Paginated search response |

## Usage

```rust
use curseforge::CurseForgeClient;

let client = CurseForgeClient::new("your-api-key");

// Search for mods
let results = client.search()
    .query("jei")
    .game_id(432)  // Minecraft
    .class_id(6)   // Mods
    .game_version("1.20.1")
    .send()
    .await?;

// Get mod details
let mod_data = client.get_mod(238222).await?;

// Get mod files
let files = client.get_mod_files(238222).await?;

// Get categories
let categories = client.get_categories(432).await?;
```

## Feature Flags

| Feature | Description |
|---------|-------------|
| `logging` | Enable `log` crate integration for request logging |

## Panel Integration

In the panel, the CurseForge client is accessed via a `OnceLock<CurseForgeClient>` singleton in `src-actix/platforms/curseforge/mod.rs`. The API key is stored server-side so the frontend never sees it. Requests from the frontend are proxied through `/api/platform/curseforge/`. See [Platform APIs](API-Platforms).

## Response Envelope

CurseForge wraps all API responses in `{ "data": ... }`. The crate uses `DataWrapper<T>` internally to deserialize and unwrap this envelope, so consumers receive the inner data directly.

## Testing

The crate uses `wiremock` for mock-based integration tests with a custom base URL.

```bash
cargo test -p curseforge
```

## Source

- `crates/curseforge/src/client.rs` -- `CurseForgeClient` and `SearchBuilder`
- `crates/curseforge/src/models/` -- Response types
- `crates/curseforge/src/error.rs` -- Error types
