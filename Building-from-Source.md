# Building from Source (Quick Start)

This is a condensed guide for getting the project built and running from source. For detailed platform-specific instructions, Docker, and cross-compilation, see [Building & Running](Building-and-Running).

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) 1.85+
- [Node.js](https://nodejs.org/) 20+ with [pnpm](https://pnpm.io/) (`npm install -g pnpm`)
- [just](https://github.com/casey/just) command runner

## Build & Run

```bash
git clone https://github.com/Obsidian-Minecraft-Server-Portal/obsidian-server-panel.git
cd obsidian-server-panel
pnpm install

# Development (debug build + Vite HMR)
just run

# Production (release build + packaged zip)
just build
```

## Choosing a Database Backend

Every `just` recipe defaults to `sqlite`. Pass a different backend as an argument:

```bash
just run postgres
just build mysql
just test postgres
```

Available backends: `sqlite`, `mysql`, `postgres`. See [Building & Running -- Database Feature Flag](Building-and-Running#database-feature-flag) for details.

## Common Tasks

| Task | Command |
|------|---------|
| Run dev server | `just run` |
| Watch mode (auto-rebuild) | `just watch` |
| Build release zip | `just build` |
| Build all backends | `just build-all` |
| Run clippy | `just clippy` |
| Run tests | `just test` |
| Run all checks | `just check-all` |
| List all recipes | `just --list` |

See the [Justfile Reference](Justfile-Reference) for the complete list.
