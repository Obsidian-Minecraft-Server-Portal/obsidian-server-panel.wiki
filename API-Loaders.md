# Loader APIs (Fabric, Forge & NeoForge)

Fabric, Forge, and NeoForge version APIs are proxied through the backend. The frontend never contacts these services directly. This provides server-side caching and a consistent API surface.

```
Frontend  -->  Backend API  -->  Loader Crate  -->  External API
              /api/{loader}/     (with caching)
```

All loader endpoints require authentication.

---

## Fabric API

Under `/api/fabric/`. Proxied to `meta.fabricmc.net/v2`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/fabric/versions` | Get all Fabric versions (loader + installer) |

### Response Format

Returns the raw Fabric Meta API response:

```json
{
  "installer": [
    {"url": "...", "maven": "...", "version": "1.0.1", "stable": true}
  ],
  "loader": [
    {"separator": ".", "build": 16, "maven": "...", "version": "0.16.9", "stable": true}
  ]
}
```

### Caching

| Data | TTL |
|------|-----|
| Full version list | 6 hours |
| Loader versions per MC version | 30 minutes |
| Installer versions | 6 hours |

### Loader Crate

The client logic is in `crates/fabric_loader/`. See [Crate: fabric-loader](Crate-Fabric-Loader) for standalone documentation.

### Source Files
- `src-actix/fabric_endpoint.rs` -- Backend endpoint
- `crates/fabric_loader/src/` -- Standalone API client

---

## Forge API

Under `/api/forge/`. Proxied to `files.minecraftforge.net`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/forge/versions` | Get Forge version map (`{mc_version: [forge_versions]}`) |

### Response Format

Returns a JSON object mapping Minecraft versions to available Forge versions:

```json
{
  "1.20.1": ["47.3.22", "47.3.21", "47.3.20"],
  "1.19.4": ["45.2.0", "45.1.0"]
}
```

### Caching

| Data | TTL |
|------|-----|
| Version map | 6 hours |
| Promotions (recommended/latest) | 30 minutes |

### Loader Crate

The client logic is in `crates/forge_loader/`. See [Crate: forge-loader](Crate-Forge-Loader) for standalone documentation.

### Source Files
- `src-actix/forge_endpoint.rs` -- Backend endpoint
- `crates/forge_loader/src/` -- Standalone API client

---

## NeoForge API

Under `/api/neoforge/`. Proxied to `maven.neoforged.net`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/neoforge/versions` | Get all NeoForge versions from Maven |

### Response Format

Returns the Maven API response:

```json
{
  "isSnapshot": false,
  "versions": ["21.4.108", "21.4.107", "21.4.106", "20.6.120"]
}
```

### Version Mapping

NeoForge versions encode the Minecraft version: MC `1.X.Y` maps to NeoForge versions starting with `X.Y`. For example, MC `1.21.4` maps to NeoForge `21.4.*`. The frontend handles this filtering.

### Caching

| Data | TTL |
|------|-----|
| Version list | 6 hours |

### Loader Crate

The client logic is in `crates/neoforge_loader/`. See [Crate: neoforge-loader](Crate-NeoForge-Loader) for standalone documentation.

### Source Files
- `src-actix/neoforge_endpoint.rs` -- Backend endpoint
- `crates/neoforge_loader/src/` -- Standalone API client

---

## Server Installation

Server installation for each loader is handled internally by the backend when creating or updating a server. The installation is not exposed as an API endpoint -- it's triggered through the [Server Management API](API-Server-Management).

| Loader | Installation Method |
|--------|-------------------|
| Fabric | Downloads a combined server JAR (no installer step) |
| Forge | Downloads installer JAR, runs `java -jar installer.jar -installServer`, parses start script |
| NeoForge | Same as Forge -- downloads installer, runs Java subprocess, parses start script |

## Update Checking

The backend periodically checks for loader updates via the update checker system. Each loader crate provides a `check_for_update()` method that compares the current version against the latest available.

See `src-actix/server/updates/update_checker.rs` for the update checking logic.

---

## Frontend Integration

| File | Purpose |
|------|---------|
| `src/ts/fabric-versions.ts` | Fetches Fabric versions via `/api/fabric/versions` |
| `src/ts/neoforge-versions.ts` | Fetches NeoForge versions via `/api/neoforge/versions` |
| `src/components/server-components/version-selectors/` | Version selector UI components |
