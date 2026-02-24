# Crate: obsidian-scheduler

**Package:** `obsidian-scheduler`
**Path:** `crates/scheduler/`
**Dependencies:** `anyhow`, `thiserror`, `tokio` (optional)

A Rust library for scheduling recurring tasks with two timer implementations: callback-based and event-based.

## Overview

The crate provides the `Timer` trait and two concrete implementations:

- **Callback Timers** (`callback-timers` feature) -- Execute a closure on a fixed interval. Used for fire-and-forget recurring tasks.
- **Event Timers** (`event-timers` feature) -- Emit events on a channel at intervals. Used when the consumer needs to react to timer ticks asynchronously.

At least one timer feature must be enabled (compile-time guard).

## Timer Trait

```rust
pub trait Timer {
    async fn start(&self) -> Result<(), SchedulerError>;
    async fn stop(&self) -> Result<(), SchedulerError>;
    async fn reset(&self) -> Result<(), SchedulerError>;
    async fn is_running(&self) -> bool;
}
```

## Feature Flags

| Feature | Default | Description |
|---------|---------|-------------|
| `callback-timers` | Yes | Enable callback-based timers |
| `event-timers` | No | Enable event-based timers (requires `tokio/sync`) |
| `log` | No | Enable logging |
| `serde` | No | Enable serialization for timer configs |

## Macros

The crate exports convenience macros:

- `add_schedule!` -- Register a new callback schedule
- `remove_schedule!` -- Remove a schedule by predicate
- `duration::Duration` -- Duration builder (e.g., `Duration::from_minutes(5)`)

## Panel Usage

The panel uses callback timers for:
- **Java version map refresh** -- Daily timer to update the Minecraft-to-Java version mapping
- **Backup scheduler** -- Periodic check (every 60 seconds) for backup schedules that are due

The [obsidian-upnp](Crate-UPnP) crate also uses scheduler macros for port renewal timers.

## Examples

Five examples are included in `crates/scheduler/examples/`:

```bash
cargo run --example callback_timer -p obsidian-scheduler --features examples
cargo run --example event_timer -p obsidian-scheduler --features examples
```

## Source

- `crates/scheduler/src/callback/` -- Callback timer implementation
- `crates/scheduler/src/event/` -- Event timer implementation
- `crates/scheduler/src/timer_trait.rs` -- `Timer` trait definition
- `crates/scheduler/src/error.rs` -- `SchedulerError` enum
