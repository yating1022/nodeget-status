# Quality Guidelines

> Code quality standards for frontend development.

---

## Overview

This project has minimal tooling overhead — no ESLint config, no Prettier config, no test framework.
Quality is maintained through consistent patterns and TypeScript type checking.
The project uses `tsc` for type checking (`npm run typecheck`).

> **AI 工具使用规范**: 语义代码搜索工具优先级见 [mcp-tools.md](../mcp-tools.md)

---

## Build & Check Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build (includes `prebuild` config generation) |
| `npm run typecheck` | TypeScript type checking (`tsc -p tsconfig.json`) |
| `npm run preview` | Preview production build locally |

**Always run `npm run typecheck` before committing.**

---

## Forbidden Patterns

### 1. Default Exports
```tsx
// BAD
export default function NodeCard() { ... }
export default App

// GOOD — named exports only
export function NodeCard() { ... }
export function App() { ... }
```
**Why**: Named exports improve tree-shaking, auto-import, and refactoring.

### 2. Barrel Files (index.ts re-exports)
```tsx
// BAD — do not create these
// src/components/index.ts
export { NodeCard } from './NodeCard'
export { Navbar } from './Navbar'

// GOOD — import directly from source
import { NodeCard } from './components/NodeCard'
```
**Why**: Barrel files hurt tree-shaking and IDE performance.

### 3. External State Libraries
```tsx
// BAD
import { create } from 'zustand'
import { useSelector } from 'react-redux'

// GOOD — use React primitives
const [state, setState] = useState(initialValue)
const derived = useMemo(() => compute(state), [state])
```
**Why**: The project intentionally uses only React built-in state management.

### 4. React Query / SWR
```tsx
// BAD
import { useQuery } from '@tanstack/react-query'

// GOOD — custom hooks with direct RPC
export function useNodes(config: SiteConfig | null) { ... }
```
**Why**: Data fetching uses custom hooks with WebSocket RPC, not HTTP REST.

### 5. Inline Styles
```tsx
// BAD
<div style={{ padding: '16px', color: '#666' }}>

// GOOD — Tailwind classes
<div className="p-4 text-muted-foreground">
```

### 6. Raw Color Values in Classes
```tsx
// BAD — not theme-aware
className="text-gray-500 bg-white border-gray-200"

// GOOD — CSS variable tokens
className="text-muted-foreground bg-background border-border"
```

### 7. CSS-in-JS Libraries
```tsx
// BAD
import styled from 'styled-components'
import { css } from '@emotion/react'

// GOOD — Tailwind CSS only
className="flex items-center gap-2"
```

---

## Required Patterns

### 1. cn() for Class Name Merging
Always use `cn()` from `src/utils/cn.ts` for conditional or merged classes:
```tsx
import { cn } from '../utils/cn'

className={cn('base-class', condition && 'conditional-class', className)}
```

### 2. import type for Type Imports
```tsx
import type { Node, Sort, View } from '../types'
```

### 3. Named Function Exports
```tsx
export function ComponentName() { ... }
export function useHookName() { ... }
export const utilityFunction = () => { ... }
```

### 4. Cleanup in useEffect
Always return a cleanup function when using timers, intervals, or event listeners:
```tsx
useEffect(() => {
  const timer = setInterval(fn, 2000)
  const handler = () => { ... }
  window.addEventListener('event', handler)
  return () => {
    clearInterval(timer)
    window.removeEventListener('event', handler)
  }
}, [])
```

### 5. Null-Safe Data Access
Since `strict: false`, manually guard against null/undefined:
```tsx
const tags = Array.isArray(node.meta?.tags) ? node.meta.tags : []
const value = row.total_memory ? row.used_memory / row.total_memory : 0
```

---

## Testing Requirements

**Currently: No test framework is configured.** The project has no Jest, Vitest, or other testing setup.

If tests are added in the future:
- Use **Vitest** (natural fit with Vite)
- Test utility functions in `src/utils/` first (pure functions, easy to test)
- Test custom hooks with `@testing-library/react-hooks`
- Component tests are lower priority for this monitoring dashboard

---

## Code Review Checklist

Before submitting changes, verify:

- [ ] `npm run typecheck` passes with no errors
- [ ] `npm run build` produces a working production build
- [ ] Named exports only (no default exports)
- [ ] `cn()` used for all conditional class names
- [ ] `import type` used for type-only imports
- [ ] CSS variable tokens used instead of raw colors
- [ ] useEffect has proper cleanup functions
- [ ] Optional chaining (`?.`) used for nullable nested properties
- [ ] No new npm dependencies without team discussion
- [ ] No external state management or data fetching libraries added

---

## Language

- **UI text**: Chinese (Simplified) — all user-facing strings are in Chinese
  ```tsx
  <span>加载中…</span>
  <span>{errors.length} 个后端错误</span>
  ```
- **Code**: English — all variable names, function names, comments in English
- **Commit messages**: English
