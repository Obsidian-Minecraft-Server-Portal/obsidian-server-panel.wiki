# Crate: cache

**Package:** `cache`
**Path:** `crates/cache/`
**Dependencies:** `tokio` (sync)

A generic, thread-safe, in-memory TTL (time-to-live) cache for async Rust. Provides `TtlCache<K, V>` -- a hash map where each entry has a configurable expiration time.

## Overview

- Backed by `tokio::sync::RwLock<HashMap>` for concurrent access from async tasks
- Lazy eviction -- expired entries are removed on access, not by a background sweeper
- Per-entry or default TTL configuration
- Used by the [modrinth](Crate-Modrinth) and [curseforge](Crate-Curseforge) crates for API response caching

## API

### `TtlCache::new(default_ttl: Duration) -> Self`

Create a new cache with the given default TTL for all entries.

### `cache.get(&key) -> Option<V>`

Get a cached value. Returns `None` if missing or expired. Expired entries are removed on access.

### `cache.insert(key, value)`

Insert a value with the default TTL.

### `cache.insert_with_ttl(key, value, ttl)`

Insert a value with a custom TTL.

### `cache.invalidate(&key)`

Remove a specific entry.

### `cache.clear()`

Remove all entries.

### `cache.cleanup()`

Remove all expired entries (bulk eviction).

## Usage Example

```rust
use cache::TtlCache;
use std::time::Duration;

let cache: TtlCache<String, Vec<u8>> = TtlCache::new(Duration::from_secs(300));

// Insert with default TTL (5 minutes)
cache.insert("key".into(), vec![1, 2, 3]).await;

// Insert with custom TTL
cache.insert_with_ttl("short".into(), vec![4, 5], Duration::from_secs(30)).await;

// Retrieve
if let Some(data) = cache.get(&"key".into()).await {
    println!("Cache hit: {:?}", data);
}
```

## Type Constraints

`K` must implement `Eq + Hash + Clone + Send + Sync + 'static`
`V` must implement `Clone + Send + Sync + 'static`

## Source

All code is in a single file: `crates/cache/src/lib.rs` (~120 lines + tests).
