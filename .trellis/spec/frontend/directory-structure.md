# Directory Structure

> How frontend code is organized in this project.

---

## Overview

This is a React + TypeScript + Vite single-page application for monitoring node/server status.
The project uses a **flat module structure** under `src/` — no feature folders or deep nesting.

---

## Directory Layout

```
src/
├── api/                    # Backend communication (WebSocket RPC)
│   ├── client.ts           # RpcClient class — WebSocket connection + JSON-RPC 2.0
│   ├── methods.ts          # Typed RPC method wrappers (listAgentUuids, dynamicSummaryMulti, etc.)
│   └── pool.ts             # BackendPool — multi-backend fanout with error aggregation
├── components/             # UI components (business + primitive)
│   ├── ui/                 # shadcn/ui-style primitive components (badge, button, card, dialog, etc.)
│   ├── Background.tsx      # Page background with soft gradient effects
│   ├── Flag.tsx            # Country flag display
│   ├── Footer.tsx          # Page footer
│   ├── Navbar.tsx          # Top navigation bar with search, sort, view toggle
│   ├── NodeCard.tsx        # Node card view component
│   ├── NodeDetail.tsx      # Node detail dialog/modal
│   ├── NodeTable.tsx       # Node table view component
│   ├── RegionFilter.tsx    # Region-based filtering UI
│   ├── Search.tsx          # Search input component
│   ├── SortMenu.tsx        # Sort option selector
│   ├── StatusDot.tsx       # Online/offline status indicator
│   ├── TagFilter.tsx       # Tag-based filtering UI
│   ├── ThemeToggle.tsx     # Dark/light theme switcher
│   ├── ViewToggle.tsx      # Cards/table/map view switcher
│   └── WorldMap.tsx        # Geographic map visualization (react-simple-maps)
├── hooks/                  # Custom React hooks
│   ├── useConfig.ts        # Fetches site config.json
│   ├── useNodeLatency.ts   # Node latency data hook
│   ├── useNodes.ts         # Main data hook — fetches + polls node data via RPC
│   └── useTheme.ts         # Dark/light theme persistence
├── styles/
│   └── global.css          # Tailwind base + CSS variables for light/dark themes
├── utils/                  # Pure utility functions (no React dependencies)
│   ├── cn.ts               # className merge utility (clsx + tailwind-merge)
│   ├── cost.ts             # Cost calculation utilities
│   ├── derive.ts           # Data derivation helpers (deriveUsage, displayName, distroLogo, etc.)
│   ├── format.ts           # Display formatting (bytes, pct, uptime, relativeAge)
│   ├── latency.ts          # Latency calculation utilities
│   └── status.ts           # Online status detection
├── App.tsx                 # Root component — orchestrates layout, filtering, sorting
├── global.d.ts             # Global type declarations (e.g., __APP_VERSION__)
├── main.tsx                # Entry point — renders <App /> into #root
└── types.ts                # All shared TypeScript interfaces and type aliases
```

---

## Module Organization

### `api/` — Backend Communication
- `client.ts`: Low-level WebSocket JSON-RPC client with reconnect logic
- `methods.ts`: Thin wrappers that call `client.call<T>()` with typed results
- `pool.ts`: Manages multiple backend connections, provides `fanout()` for parallel queries

**Pattern**: All API functions are standalone arrow functions that accept `RpcClient` as first arg.
```ts
// src/api/methods.ts
export const listAgentUuids = (c: RpcClient) =>
  c.call<{ uuids?: string[] }>('nodeget-server_list_all_agent_uuid', {}).then(r => r?.uuids || [])
```

### `components/` — UI Components
- **Business components** (`NodeCard.tsx`, `Navbar.tsx`, etc.): Feature-specific UI
- **Primitive components** (`ui/card.tsx`, `ui/badge.tsx`, etc.): Reusable building blocks following shadcn/ui patterns

### `hooks/` — Custom Hooks
- Each hook file exports a single `use*` function
- Hooks encapsulate data fetching, state, and side effects

### `utils/` — Pure Functions
- Stateless helper functions
- No React imports allowed (except `cn.ts` which uses clsx/tailwind-merge)
- Grouped by domain: formatting, derivation, status detection

### `types.ts` — Centralized Type Definitions
- All shared interfaces (`Node`, `SiteConfig`, `DynamicSummary`, etc.)
- All union types (`View`, `Sort`, `LatencyType`)
- Single source of truth for data shapes

---

## Naming Conventions

| Category | Convention | Example |
|----------|-----------|---------|
| Component files | PascalCase `.tsx` | `NodeCard.tsx`, `ThemeToggle.tsx` |
| UI primitives | kebab-case `.tsx` in `ui/` | `ui/badge.tsx`, `ui/card.tsx` |
| Hook files | camelCase `.ts` with `use` prefix | `useNodes.ts`, `useConfig.ts` |
| Utility files | camelCase `.ts` | `format.ts`, `derive.ts`, `cn.ts` |
| API files | camelCase `.ts` | `client.ts`, `methods.ts`, `pool.ts` |
| Type files | camelCase `.ts` | `types.ts`, `global.d.ts` |
| Component exports | Named exports (function declaration) | `export function NodeCard(...)` |
| Hook exports | Named exports (function declaration) | `export function useNodes(...)` |
| Utility exports | Named exports (arrow functions) | `export const bytes = (...)` |

---

## Where to Add New Code

| What you're adding | Where it goes |
|-------------------|---------------|
| New page/view | Add to `App.tsx` view switch logic |
| New business component | `src/components/YourComponent.tsx` |
| New primitive UI component | `src/components/ui/your-component.tsx` |
| New custom hook | `src/hooks/useYourHook.ts` |
| New utility function | `src/utils/your-domain.ts` |
| New API method | Add to `src/api/methods.ts` |
| New type/interface | Add to `src/types.ts` |

---

## Anti-Patterns

- **DO NOT** create feature folders (e.g., `features/nodes/`) — the project uses a flat structure
- **DO NOT** put business logic inside UI primitive components (`ui/` folder)
- **DO NOT** create barrel files (`index.ts`) for re-exports
- **DO NOT** import from `utils/` into `api/` — keep layers separate
- **DO NOT** use default exports — always use named exports
