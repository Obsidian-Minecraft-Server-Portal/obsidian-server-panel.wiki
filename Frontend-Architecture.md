# Frontend Architecture

The frontend is a React 18 single-page application built with TypeScript and Vite. It uses HeroUI as its component library with a Minecraft-themed design system.

## Build Tooling

| Tool | Purpose |
|------|---------|
| Vite 6.0 | Dev server (HMR on port 3000) and production bundler |
| TypeScript 5.7 | Type checking (`strict` mode) |
| Tailwind CSS 3.4 | Utility-first CSS framework |
| PostCSS | CSS processing (tailwindcss + autoprefixer) |
| Sass | SCSS stylesheets |

Production build outputs to `target/wwwroot/`, served by the backend as static files.

## Provider Hierarchy

The app uses React Context for all global state management (no Redux, Zustand, or other state libraries). Providers are nested in a specific order in `src/main.tsx`:

```
BrowserRouter
  WindowProvider            -- Window focus/blur state
    ThemeProvider            -- Accessibility theme selection
      MessageProvider        -- Global messaging system
        HostInfoProvider     -- System resources (SSE connection)
          AuthenticationProvider  -- User session management
            NotificationProvider  -- Toast notifications
              PersistentActionProvider  -- Long-running action tracking
                SettingsProvider     -- Panel settings
                  MinecraftVersionsProvider  -- Minecraft version data
                    ServerProvider   -- Server list and state
                      JavaVersionProvider  -- Java runtime data
                        MainContentRenderer
```

`MainContentRenderer` wraps everything in `HeroUIProvider` and `ToastProvider`, then renders the navigation, routes, and footer inside `AnimatePresence` for page transitions.

### Provider Details

| Provider | Source | Data |
|----------|--------|------|
| `WindowProvider` | `src/providers/WindowProvider.tsx` | Window focus/visibility state |
| `ThemeProvider` | `src/providers/ThemeProvider.tsx` | Active theme (dark, deuteranopia, tritanopia, monochrome) |
| `MessageProvider` | `src/providers/MessageProvider.tsx` | Global message/dialog system |
| `HostInfoProvider` | `src/providers/HostInfoProvider.tsx` | SSE connection to `/api/host/resources` |
| `AuthenticationProvider` | `src/providers/AuthenticationProvider.tsx` | Current user, login/logout, permissions |
| `NotificationProvider` | `src/providers/NotificationProvider.tsx` | WebSocket notifications |
| `PersistentActionProvider` | `src/providers/PersistentActionProvider.tsx` | Long-running task tracking |
| `SettingsProvider` | `src/providers/SettingsProvider.tsx` | Panel settings from `/api/settings` |
| `MinecraftVersionsProvider` | `src/providers/LoaderVersionProviders/MinecraftVersionsProvider.tsx` | Minecraft version list |
| `ServerProvider` | `src/providers/ServerProvider.tsx` | Server list and WebSocket state updates |
| `JavaVersionProvider` | `src/providers/JavaVersionProvider.tsx` | Installed Java runtimes |

Additional loader version providers (not in the main hierarchy, used within server pages):
- `FabricVersionsProvider`
- `ForgeVersionsProvider`
- `NeoForgeVersionsProvider`
- `QuiltVersionsProvider`

## Routing

| Path | Component | Description |
|------|-----------|-------------|
| `/` | `Login` | Login page |
| `/app` | `Dashboard` | Home page with server list |
| `/app/servers/:id` | `ServerPage` | Individual server management (console, files, options, backups) |
| `/app/discover/:type` | `DiscoverPage` | Content discovery (mods, modpacks) |
| `/app/discover/:type/:platform` | `DiscoverPage` | Platform-filtered discovery |
| `/app/discover/:type/:platform/:modId` | `ContentPage` | Mod/modpack detail page |
| `*` | `ErrorPage` | 404 fallback |

Page transitions use Framer Motion's `AnimatePresence` with `mode="wait"`.

## Theming

Four themes are defined in `tailwind.config.js` via the HeroUI plugin:

| Theme | Description | Primary Color |
|-------|-------------|---------------|
| `dark` | Default dark theme | Green (`#1bd96a`) |
| `deuteranopia-friendly` | Red-green color blindness | Blue (`#0ea5e9`) |
| `tritanopia-friendly` | Blue-yellow color blindness | Green with cyan secondary |
| `monochrome` | Grayscale only | White/gray |

### Design Conventions

- **No rounded corners** -- All HeroUI components use `radius="none"`
- **Minecraft fonts** -- `font-minecraft-header` (MinecraftHeader) for headings, `font-minecraft-body` (MinecraftBody) for body text
- **Pixel art icons** -- Prefer `pixelarticons:*` and `pixel:*` icon sets
- **Dark mode only** -- All themes are dark variants (via Tailwind `darkMode: "class"`)

## Directory Structure

```
src/
├── main.tsx                    # Entry point, provider tree, routing
├── css/                        # Global styles
├── pages/                      # Page components
│   ├── Login.tsx
│   ├── Dashboard.tsx
│   ├── ServerPage.tsx
│   ├── DiscoverPage.tsx
│   ├── ContentPage.tsx
│   └── ErrorPage.tsx
├── components/
│   ├── extended/               # HeroUI wrappers (enforce sharp corners, fonts)
│   ├── server-components/      # Server-specific UI (console, files, options, backups)
│   ├── authentication/         # User management modals
│   ├── navigation/             # Top navbar
│   └── icons/                  # Custom SVG icons (NeoForge, Quilt)
├── providers/                  # React Context providers
│   └── LoaderVersionProviders/ # Per-loader version data
├── ts/                         # API client classes
│   ├── modrinth_api.ts
│   ├── curseforge_api.ts
│   └── mod-updates.ts
└── utils/                      # Shared utilities
    └── modpack-api.ts
```

## Key Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| HeroUI | 2.7.11 | Component library (buttons, tables, modals, etc.) |
| Framer Motion | 12.19.2 | Page transitions and animations |
| Monaco Editor | 0.55.1 | In-browser code/config file editor |
| Recharts | 3.7.0 | Resource monitoring charts |
| React Markdown | 10.1.0 | Markdown rendering (mod descriptions) |
| React Router | 7.1.3 | Client-side routing |
| jQuery | 3.7.1 | DOM root mounting (`$("#root")`) |
