# Modrinth API Integration

The Obsidian Server Panel integrates with the [Modrinth API v2](https://docs.modrinth.com/api/) to provide mod and modpack discovery, search, and installation directly from the panel.

## Architecture

All Modrinth API interactions are proxied through the backend. The frontend never calls `api.modrinth.com` directly. This architecture provides:

- **Server-side caching** -- Reduces API calls and improves response times
- **Rate limit management** -- The backend handles Modrinth's 300 req/min limit
- **Consistent error handling** -- API errors are normalized through the backend error system
- **Single User-Agent** -- All requests use the panel's User-Agent string

```
Frontend  -->  Backend API  -->  Modrinth Crate  -->  api.modrinth.com
              /api/platform/     (with caching)
              modrinth/...
```

## Backend API Endpoints

All endpoints are available under `/api/platform/modrinth/` and require authentication.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/search` | Search for projects (mods, modpacks) |
| GET | `/project/{id}` | Get full project details by ID or slug |
| GET | `/project/{id}/versions` | List all versions of a project |
| GET | `/version/{id}` | Get a single version's details |
| GET | `/projects?ids=[...]` | Batch fetch multiple projects by ID |
| GET | `/tags/categories` | List all available categories |
| GET | `/tags/game-versions` | List all known Minecraft versions |
| GET | `/tags/loaders` | List all available mod loaders |
| POST | `/cache/clear` | Clear all cached Modrinth data |

### Search Parameters

The `/search` endpoint accepts the following query parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query text |
| `facets` | string | JSON-encoded array of facet groups (see below) |
| `index` | string | Sort order: `relevance`, `downloads`, `follows`, `newest`, `updated` |
| `offset` | number | Pagination offset |
| `limit` | number | Results per page |

### Facets

Facets are used to filter search results. They are passed as a JSON array of arrays. Each inner array is an OR group, and the outer arrays are ANDed together.

Example: Search for Fabric mods compatible with 1.20.1:
```
facets=[["project_type:mod"],["categories:fabric"],["versions:1.20.1"]]
```

## Caching

The backend caches Modrinth API responses with the following TTL values:

| Data Type | TTL | Rationale |
|-----------|-----|-----------|
| Tags (categories, game versions, loaders) | 6 hours | Change very rarely |
| Search results | 5 minutes | Change frequently as new mods are uploaded |
| Project details | 15 minutes | Moderate update frequency |
| Project versions | 10 minutes | Version lists change less often than search |

### Cache Behavior

- Entries are lazily evicted on access (expired entries are removed when read)
- The cache is in-memory and resets when the server restarts
- Use `POST /cache/clear` to manually clear all caches

## Modrinth Crate

The Modrinth API client is implemented as a standalone Rust crate at `crates/modrinth/`. It can be used independently of the web server.

### Key Types

- `ModrinthClient` -- The main API client with caching
- `SearchBuilder` -- Fluent API for constructing search queries with facets
- `SearchResult`, `SearchHit` -- Search response types
- `Project` -- Full project details
- `Version`, `VersionFile` -- Version and file download information
- `Category`, `GameVersion`, `Loader` -- Tag types

### Usage in Backend Code

```rust
use crate::platforms::modrinth;

let client = modrinth::get_client();
let params = modrinth::SearchBuilder::new()
    .query("sodium")
    .project_type("mod")
    .limit(10)
    .build();
let results = client.search(&params).await?;
```

## Frontend Integration

The frontend uses these files to interact with the Modrinth backend:

| File | Purpose |
|------|---------|
| `src/ts/modrinth_api.ts` | Main API client class (search, tags) |
| `src/utils/modpack-api.ts` | Modpack search and details |
| `src/ts/mod-updates.ts` | Installed mod update checking |
| `src/pages/ContentPage.tsx` | Mod/modpack detail pages |

All requests go to `/api/platform/modrinth/...` which is proxied through the backend.
