# Type Safety

> Type safety patterns in this project.

---

## Overview

This project uses **TypeScript** with relaxed strictness settings (`strict: false`, `noImplicitAny: false`).
Types are organized in a single centralized file (`src/types.ts`). The project does NOT use
runtime validation libraries (no Zod, Yup, io-ts).

---

## TypeScript Configuration

```json
{
  "compilerOptions": {
    "target": "es2022",
    "strict": false,
    "noImplicitAny": false,
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "jsx": "react-jsx",
    "moduleResolution": "bundler"
  }
}
```

**Note**: Strict mode is OFF. This means implicit `any` is allowed and null checks are not enforced.
Be extra careful with optional properties and null/undefined handling.

---

## Type Organization

### Centralized Types File: `src/types.ts`
All shared interfaces and type aliases live in one file:

```tsx
// src/types.ts
export interface NodeMeta { ... }
export interface StaticSystem { ... }
export interface StaticCpu { ... }
export interface StaticData { ... }
export interface DynamicSummary { ... }
export interface HistorySample { ... }
export interface Node { ... }
export interface SiteConfig { ... }
export interface TaskQueryResult { ... }
export interface TaskQueryCondition { ... }
export type View = 'cards' | 'table' | 'map'
export type Sort = 'default' | 'name' | 'region' | 'cpu' | 'mem' | 'disk' | 'netIn' | 'netOut' | 'uptime'
export type LatencyType = 'ping' | 'tcp_ping'
export interface Usage { ... }
```

### Global Declarations: `src/global.d.ts`
For Vite-injected globals:
```tsx
// src/global.d.ts
declare const __APP_VERSION__: string
```

---

## Common Type Patterns

### Optional Properties with `?`
Most data fields are optional (backend may not return all fields):
```tsx
export interface DynamicSummary {
  uuid: string           // required
  timestamp: number      // required
  cpu_usage?: number     // optional — may not be available
  used_memory?: number
  total_memory?: number
  // ...
}
```

### Union Types for Enums
Use string literal unions instead of TypeScript `enum`:
```tsx
export type View = 'cards' | 'table' | 'map'
export type Sort = 'default' | 'name' | 'region' | 'cpu' | 'mem' | 'disk' | 'netIn' | 'netOut' | 'uptime'
export type LatencyType = 'ping' | 'tcp_ping'
```

### Interface Composition
Interfaces reference other interfaces:
```tsx
export interface Node {
  uuid: string
  source: string
  online: boolean
  meta: NodeMeta          // references NodeMeta
  static: StaticData      // references StaticData
  dynamic: DynamicSummary | null  // nullable
  history: HistorySample[]
}
```

### Pick for Partial Views
Use `Pick` to create focused type subsets:
```tsx
type Agent = Pick<Node, 'uuid' | 'source' | 'meta' | 'static'>
```

---

## Type Import Pattern

Always use `import type` for type-only imports:
```tsx
import type { Sort, View } from '../types'
import type { Node } from '../types'
import type { ReactNode } from 'react'
import type { LucideIcon } from 'lucide-react'
```

---

## Generic Type Patterns

### RPC Client Call
The RPC client uses generics for typed responses:
```tsx
async call<T = unknown>(
  method: string,
  params: Record<string, unknown> = {},
  timeout = CALL_TIMEOUT_MS,
): Promise<T>
```

### Typed API Methods
API methods specify the expected return type:
```tsx
export const listAgentUuids = (c: RpcClient) =>
  c.call<{ uuids?: string[] }>('nodeget-server_list_all_agent_uuid', {})
    .then(r => r?.uuids || [])

export const staticDataMulti = (c: RpcClient, uuids: string[], fields: string[]) =>
  c.call<StaticData[]>('agent_static_data_multi_last_query', { uuids, fields })
```

---

## Null/Undefined Handling

Since `strict: false` is off, the project uses defensive checks manually:

```tsx
// Optional chaining for nested optional properties
const code = n.meta?.region?.trim().toUpperCase()

// Nullish coalescing for defaults
const logo = config.site_logo || DEFAULT_LOGO
const order = (a.meta?.order ?? 0) - (b.meta?.order ?? 0)

// Type guard for nullable values
const num = (v?: number) => (Number.isFinite(v) ? (v as number) : -Infinity)

// Explicit null checks in formatting functions
export function pct(v?: number | null) {
  if (v == null || !Number.isFinite(v)) return '—'
  return `${v.toFixed(1)}%`
}
```

---

## Component Props Types

### Inline Type for Simple Props
```tsx
export function StatusDot({ online }: { online: boolean }) { ... }
export function NodeCard({ node }: { node: Node }) { ... }
```

### Named Interface for Complex Props
```tsx
interface Props {
  siteName: string
  logo?: string
  query: string
  onQuery: (v: string) => void
  view: View
  onView: (v: View) => void
}
export function Navbar({ siteName, logo, query, onQuery, view, onView }: Props) { ... }
```

### forwardRef Props
Use `ComponentPropsWithoutRef` for UI primitives:
```tsx
type DivProps = ComponentPropsWithoutRef<'div'>
type ButtonProps = ComponentPropsWithoutRef<'button'> & VariantProps<typeof buttonVariants>
```

---

## Forbidden Patterns

- **DO NOT** add `eslint-disable` comments to suppress type errors
- **DO NOT** use `as any` — use proper type narrowing or `unknown`
- **DO NOT** create separate type files per component — use `src/types.ts`
- **DO NOT** use TypeScript `enum` — use string literal unions
- **DO NOT** add runtime validation (Zod, Yup) — the project relies on TypeScript only
- **DO NOT** enable `strict: true` without team discussion — it would flag many existing patterns

---

## Common Mistakes

1. **Forgetting optional chaining** on nested optional properties:
   ```tsx
   // BAD — crashes if meta is undefined
   const tags = node.meta.tags
   // GOOD
   const tags = node.meta?.tags ?? []
   ```

2. **Using `enum` instead of union types**:
   ```tsx
   // BAD
   enum View { Cards = 'cards', Table = 'table' }
   // GOOD
   type View = 'cards' | 'table' | 'map'
   ```

3. **Not using `import type`** for type-only imports:
   ```tsx
   // BAD — may cause issues with bundler tree-shaking
   import { Node } from '../types'
   // GOOD
   import type { Node } from '../types'
   ```

4. **Missing null checks** on RPC responses — backend data is often incomplete:
   ```tsx
   // BAD — assumes data exists
   const memPercent = row.used_memory / row.total_memory
   // GOOD
   const memPercent = row.total_memory ? row.used_memory / row.total_memory : 0
   ```
