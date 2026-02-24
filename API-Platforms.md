# Platform APIs (Modrinth & CurseForge)

Both Modrinth and CurseForge APIs are proxied through the backend. The frontend never contacts these services directly. This provides server-side caching, rate limit management, and keeps API keys (CurseForge) hidden from clients.

```
Frontend  -->  Backend API  -->  Platform Crate  -->  External API
              /api/platform/     (with caching)
```

All platform endpoints require authentication.

---

## Modrinth API

Under `/api/platform/modrinth/`. Proxied to `api.modrinth.com/v2`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `modrinth/search` | Search for projects |
| GET | `modrinth/project/{id}` | Get project details by ID or slug |
| GET | `modrinth/project/{id}/versions` | List all versions of a project |
| GET | `modrinth/version/{id}` | Get a single version |
| GET | `modrinth/projects?ids=[...]` | Batch fetch multiple projects |
| GET | `modrinth/tags/categories` | List all categories |
| GET | `modrinth/tags/game-versions` | List all Minecraft versions |
| GET | `modrinth/tags/loaders` | List all mod loaders |
| POST | `modrinth/cache/clear` | Clear all cached data |

### Search Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Free-text search query |
| `facets` | string | JSON-encoded array of facet groups |
| `index` | string | Sort: `relevance`, `downloads`, `follows`, `newest`, `updated` |
| `offset` | number | Pagination offset |
| `limit` | number | Results per page |

### Facets

Facets filter search results. They are a JSON array of arrays -- inner arrays are ORed, outer arrays are ANDed:

```
facets=[["project_type:mod"],["categories:fabric"],["versions:1.20.1"]]
```

This means: project type is mod AND category is fabric AND version is 1.20.1.

### Caching

| Data | TTL |
|------|-----|
| Tags (categories, game versions, loaders) | 6 hours |
| Search results | 5 minutes |
| Project details | 15 minutes |
| Version lists | 10 minutes |

Cache is in-memory with lazy eviction. Resets on server restart.

### Modrinth Crate

The client logic is in `crates/modrinth/`. See [Crate: modrinth](Crate-Modrinth) for the standalone crate documentation.

### Source Files
- `src-actix/platforms/modrinth/modrinth_endpoint.rs`
- `crates/modrinth/src/` -- Standalone API client

---

## CurseForge API

Under `/api/platform/curseforge/`. Proxied to `api.curseforge.com/v1`.

The CurseForge API requires an API key, which is stored server-side in the backend. The frontend never sees the key.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `curseforge/search` | Search for mods |
| GET | `curseforge/search/modpacks` | Search for modpacks |
| GET | `curseforge/mod/{id}` | Get mod details |
| GET | `curseforge/mod/{id}/files` | List files for a mod |
| GET | `curseforge/mod/{id}/files/{fileId}` | Get a specific file |
| POST | `curseforge/mods` | Batch fetch mods by ID |
| GET | `curseforge/categories` | List all categories |
| POST | `curseforge/cache/clear` | Clear all cached data |

### Search Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query |
| `gameId` | number | Game ID (432 for Minecraft) |
| `classId` | number | Class ID (6 for mods, 4471 for modpacks) |
| `sortField` | number | Sort field |
| `sortOrder` | string | `asc` or `desc` |
| `index` | number | Pagination offset |
| `pageSize` | number | Results per page |
| `gameVersion` | string | Minecraft version filter |
| `modLoaderType` | number | Loader filter |

### Response Envelope

The CurseForge API wraps all responses in `{ "data": ... }`. The backend unwraps this envelope before returning to the frontend, so the frontend receives the inner data directly.

### CurseForge Crate

The client logic is in `crates/curseforge/`. See [Crate: curseforge](Crate-Curseforge) for the standalone crate documentation.

### Source Files
- `src-actix/platforms/curseforge/curseforge_endpoint.rs`
- `crates/curseforge/src/` -- Standalone API client

---

## Frontend Integration

| File | Purpose |
|------|---------|
| `src/ts/modrinth_api.ts` | Modrinth API client class |
| `src/ts/curseforge_api.ts` | CurseForge API client class |
| `src/utils/modpack-api.ts` | Modpack search (both platforms) |
| `src/ts/mod-updates.ts` | Installed mod update checking |
| `src/pages/ContentPage.tsx` | Mod/modpack detail page |
| `src/pages/DiscoverPage.tsx` | Content discovery browser |
