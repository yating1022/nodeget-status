# State Management

> How state is managed in this project.

---

## Overview

This project uses **React's built-in state primitives** (`useState`, `useMemo`, `useEffect`)
for all state management. There is NO external state library (no Redux, Zustand, Jotai, etc.).
Server state is fetched and cached manually via custom hooks with WebSocket RPC.

---

## State Categories

### 1. Server State (Remote Data)
Fetched from backends via WebSocket RPC. Managed in `useNodes` hook.

```tsx
// src/hooks/useNodes.ts
const [agents, setAgents] = useState<Map<string, Agent>>(new Map())      // static node metadata
const [live, setLive] = useState<Map<string, DynamicSummary>>(new Map()) // real-time metrics
const [history, setHistory] = useState<Map<string, HistorySample[]>>(new Map()) // time-series data
const [errors, setErrors] = useState<BackendError[]>([])                 // backend errors
```

**Pattern**: Use `Map<string, T>` keyed by node UUID for O(1) lookups.

### 2. App State (UI State)
Managed in `App.tsx` with `useState`. Shared across components via props.

```tsx
// src/App.tsx
const [view, setView] = useState<View>(initialView)           // cards | table | map
const [sort, setSort] = useState<Sort>(initialSort)           // sort field
const [query, setQuery] = useState('')                         // search text
const [activeTag, setActiveTag] = useState<string | null>(null)        // tag filter
const [activeRegion, setActiveRegion] = useState<string | null>(null)  // region filter
const [selected, setSelected] = useState<string | null>(readHash)      // selected node UUID
```

### 3. Persistent State (localStorage)
User preferences persisted via `localStorage`:

```tsx
const VIEW_KEY = 'nodeget.view'
const SORT_KEY = 'nodeget.sort'

// Read on init
function initialView(): View {
  const v = localStorage.getItem(VIEW_KEY)
  if (v === 'table' || v === 'map') return v
  return 'cards'
}

// Write on change
useEffect(() => {
  localStorage.setItem(VIEW_KEY, view)
}, [view])
```

### 4. URL State (Hash)
Selected node is synced with URL hash for deep linking:

```tsx
// Read from hash
function readHash() {
  return decodeURIComponent(window.location.hash.slice(1)) || null
}

// Write to hash
useEffect(() => {
  if (selected) {
    window.location.hash = encodeURIComponent(selected)
  } else {
    history.replaceState(null, '', window.location.pathname + window.location.search)
  }
}, [selected])

// Listen for hash changes
useEffect(() => {
  const onHash = () => setSelected(readHash())
  window.addEventListener('hashchange', onHash)
  return () => window.removeEventListener('hashchange', onHash)
}, [])
```

---

## State Flow Architecture

```
config.json ──→ useConfig ──→ App.tsx ──→ useNodes(config)
                                              │
                                              ▼
                                    BackendPool (WebSocket)
                                              │
                                    ┌─────────┼─────────┐
                                    ▼         ▼         ▼
                                 agents     live    history
                                    │         │         │
                                    └────┬────┘─────────┘
                                         ▼
                                  useMemo: nodes Map
                                         │
                              ┌──────────┼──────────┐
                              ▼          ▼          ▼
                          NodeCard   NodeTable   WorldMap
```

---

## Derived State with useMemo

All filtered/sorted lists are computed with `useMemo` — never stored in state:

```tsx
// Compute all available tags
const allTags = useMemo(() => {
  const set = new Set<string>()
  for (const n of nodes.values()) {
    if (n.meta?.hidden) continue
    for (const t of n.meta?.tags ?? []) set.add(t)
  }
  return [...set].sort()
}, [nodes])

// Filter and sort the node list
const list = useMemo(() => {
  let arr = [...nodes.values()].filter(n => !n.meta?.hidden)
  if (activeTag) arr = arr.filter(n => n.meta?.tags?.includes(activeTag))
  if (activeRegion) arr = arr.filter(n => n.meta?.region?.trim().toUpperCase() === activeRegion)
  // ... sorting logic
  return arr.sort(...)
}, [nodes, query, activeTag, activeRegion, sort, regions])
```

---

## When to Use Global State

**This project does NOT use global state.** All state lives in the component tree:
- Root-level state in `App.tsx`, passed down as props
- Server state in custom hooks (`useNodes`, `useConfig`)
- No Context API usage

**Rule**: If state is needed by multiple components, lift it to `App.tsx` and pass via props.
Do NOT introduce Redux, Zustand, or Context unless the prop-drilling depth exceeds 4+ levels.

---

## Server State Management

### No External Cache Library
The project manages server state manually instead of using React Query/SWR:

```tsx
// Manual polling with setInterval
const dynTimer = setInterval(tickDynamic, DYN_INTERVAL_MS) // every 2 seconds

// Manual cache update via setState
setLive(prev => {
  const next = new Map(prev)
  for (const row of updates) next.set(row.uuid, row)
  return next
})

// History accumulation with dedup
setHistory(prev => {
  const next = new Map(prev)
  for (const row of updates) {
    const arr = next.get(row.uuid) || []
    const sample = sampleFrom(row)
    const dedup = arr.length && arr[arr.length - 1].t === sample.t ? arr : arr.concat(sample)
    next.set(row.uuid, dedup.slice(-HISTORY_LIMIT)) // keep last 60 samples
  }
  return next
})
```

### Data Freshness
- Static data (metadata, system info): fetched once on mount
- Dynamic data (CPU, memory, disk): polled every 2 seconds
- History: accumulated in memory, max 60 samples per node

---

## Common Mistakes

1. **Storing derived data in state** — use `useMemo` instead:
   ```tsx
   // BAD — unnecessary re-renders, stale data risk
   const [filteredList, setFilteredList] = useState([])
   useEffect(() => {
     setFilteredList(nodes.filter(n => n.online))
   }, [nodes])
   // GOOD
   const filteredList = useMemo(() => nodes.filter(n => n.online), [nodes])
   ```

2. **Introducing external state libraries** — this project intentionally uses only React primitives.
   Do NOT add Redux, Zustand, Jotai, MobX, or similar.

3. **Using Context for passing data** — prefer prop drilling for this small component tree.
   Context adds complexity without benefit at this scale.

4. **Storing server state in global state** — keep server data in hooks, not in a global store.

5. **Mutating Map state directly** — always create a new Map:
   ```tsx
   // BAD
   live.set(uuid, data)
   setLive(live)
   // GOOD
   setLive(prev => {
     const next = new Map(prev)
     next.set(uuid, data)
     return next
   })
   ```
