# Hook Guidelines

> How hooks are used in this project.

---

## Overview

Custom hooks follow the `use*` naming convention and encapsulate data fetching, state management,
and side effects. Each hook file exports a single hook function. The project does NOT use
React Query or SWR — data fetching is handled via custom hooks with WebSocket RPC.

---

## Custom Hook Inventory

| Hook | File | Purpose |
|------|------|---------|
| `useConfig` | `src/hooks/useConfig.ts` | Fetches `config.json` on mount |
| `useNodes` | `src/hooks/useNodes.ts` | Fetches + polls node data via WebSocket RPC |
| `useNodeLatency` | `src/hooks/useNodeLatency.ts` | Node latency data |
| `useTheme` | `src/hooks/useTheme.ts` | Dark/light theme persistence |

---

## Custom Hook Patterns

### Standard Structure

```tsx
// src/hooks/useConfig.ts
import { useEffect, useState } from 'react'
import type { SiteConfig } from '../types'

export function useConfig() {
  const [config, setConfig] = useState<SiteConfig | null>(null)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    let alive = true  // cleanup flag to prevent state updates after unmount
    fetch('config.json', { cache: 'no-cache' })
      .then(r => {
        if (!r.ok) throw new Error(`config.json ${r.status}`)
        return r.json() as Promise<SiteConfig>
      })
      .then(c => alive && setConfig(c))
      .catch(e => alive && setError(e))
    return () => { alive = false }
  }, [])

  return { config, error }
}
```

### Return Shape
Hooks return plain objects (not arrays):
```tsx
return { config, error }           // useConfig
return { nodes, errors, loading, pool }  // useNodes
```

### Cleanup Pattern
Always clean up side effects in the useEffect return function:
```tsx
useEffect(() => {
  // ... setup
  return () => {
    clearInterval(dynTimer)
    clearInterval(clockTimer)
    document.removeEventListener('visibilitychange', onVisible)
    pool.close()
  }
}, [config])
```

---

## Data Fetching

### Pattern: WebSocket RPC with Polling
The primary data fetching pattern uses `BackendPool` for multi-backend RPC:

```tsx
// src/hooks/useNodes.ts — simplified
export function useNodes(config: SiteConfig | null) {
  const [agents, setAgents] = useState<Map<string, Agent>>(new Map())
  const [errors, setErrors] = useState<BackendError[]>([])

  useEffect(() => {
    if (!config?.site_tokens?.length) return

    const pool = new BackendPool(config.site_tokens)

    // 1. Bootstrap: fetch static data once
    const bootstrap = async () => {
      const agentsRes = await pool.fanout(listAgentUuids)
      // ... populate agents
    }

    // 2. Poll: fetch dynamic data on interval
    const tickDynamic = async () => {
      const rows = await dynamicSummaryMulti(entry.client, uuids, DYNAMIC_FIELDS)
      setLive(prev => { /* update map */ })
    }

    bootstrap()
    const dynTimer = setInterval(tickDynamic, DYN_INTERVAL_MS)

    return () => { clearInterval(dynTimer); pool.close() }
  }, [config])
}
```

### Visibility-Aware Fetching
Pause polling when the tab is hidden, resume when visible:
```tsx
const onVisible = () => {
  if (document.visibilityState === 'visible') tickDynamic()
}
document.addEventListener('visibilitychange', onVisible)
```

### Error Handling
Aggregate errors from multiple backends, don't fail on partial errors:
```tsx
const agentsRes = await pool.fanout(listAgentUuids)
setErrors(prev => [...prev, ...agentsRes.errors])
// Continue even if some backends fail
```

---

## Naming Conventions

| Pattern | Convention | Example |
|---------|-----------|---------|
| Hook file | `use*.ts` | `useNodes.ts` |
| Hook function | `use*` | `export function useNodes(...)` |
| State variables | Descriptive noun | `config`, `nodes`, `errors`, `loading` |
| Setter functions | Standard `set*` | `setConfig`, `setNodes`, `setErrors` |
| Boolean state | `is*` or descriptive | `loading`, `searchOpen`, `stuck` |

---

## State in Hooks

### useState for Local State
```tsx
const [config, setConfig] = useState<SiteConfig | null>(null)  // nullable initial
const [view, setView] = useState<View>(initialView)             // lazy initializer
const [query, setQuery] = useState('')                           // empty string default
```

### useMemo for Derived Data
```tsx
const nodes = useMemo(() => {
  const out = new Map<string, Node>()
  for (const [uuid, a] of agents) {
    out.set(uuid, { ...a, dynamic: live.get(uuid) || null, ... })
  }
  return out
}, [agents, live, history, tick])
```

### localStorage Persistence
Persist user preferences with useEffect:
```tsx
useEffect(() => {
  localStorage.setItem(VIEW_KEY, view)
}, [view])
```

---

## Common Mistakes

1. **Missing cleanup** — always return a cleanup function from useEffect when setting timers or event listeners:
   ```tsx
   // BAD — timer leaks on unmount
   useEffect(() => { setInterval(fn, 2000) }, [])
   // GOOD
   useEffect(() => {
     const timer = setInterval(fn, 2000)
     return () => clearInterval(timer)
   }, [])
   ```

2. **Stale closure in interval callback** — use functional setState when the callback doesn't need current state:
   ```tsx
   // BAD — tick captures stale value
   setInterval(() => setTick(tick + 1), 5000)
   // GOOD — functional update
   setInterval(() => setTick(t => t + 1), 5000)
   ```

3. **Not checking `alive` flag** — prevent state updates after unmount in async operations:
   ```tsx
   // BAD
   fetch(...).then(data => setState(data))
   // GOOD
   let alive = true
   fetch(...).then(data => alive && setState(data))
   return () => { alive = false }
   ```

4. **Multiple hooks in one file** — each hook file should export exactly one hook.

5. **Using React Query/SWR** — this project uses custom hooks with direct WebSocket RPC, not external data fetching libraries.
