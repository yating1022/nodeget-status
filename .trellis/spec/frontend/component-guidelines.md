# Component Guidelines

> How components are built in this project.

---

## Overview

Components follow a **function component** pattern with inline TypeScript props.
UI primitives use `forwardRef` for DOM access. All components use Tailwind CSS for styling
via the `cn()` utility from `src/utils/cn.ts`.

---

## Component Structure

### Business Components (e.g., `NodeCard.tsx`, `Navbar.tsx`)

```tsx
// 1. Imports (grouped: libs → ui → business → utils → types)
import { ArrowDown, ArrowUp, Clock, type LucideIcon } from 'lucide-react'
import { Badge } from './ui/badge'
import { Card } from './ui/card'
import { cn } from '../utils/cn'
import type { Node } from '../types'
import type { ReactNode } from 'react'

// 2. Component — function declaration with inline props type
export function NodeCard({ node }: { node: Node }) {
  // 3. Derived values at top
  const u = deriveUsage(node)

  // 4. JSX
  return (
    <Card className={cn('p-4 ...', !node.online && 'opacity-60')}>
      ...
    </Card>
  )
}

// 5. Private helper components at bottom (not exported)
function Stat({ icon: Icon, children }: { icon: LucideIcon; children: ReactNode }) {
  return (
    <span className="inline-flex items-center gap-1">
      <Icon className="h-3 w-3" />
      {children}
    </span>
  )
}
```

### UI Primitive Components (e.g., `ui/card.tsx`)

```tsx
import { type ComponentPropsWithoutRef, forwardRef } from 'react'
import { cn } from '../../utils/cn'

type DivProps = ComponentPropsWithoutRef<'div'>

export const Card = forwardRef<HTMLDivElement, DivProps>(
  ({ className, ...props }, ref) => (
    <div
      ref={ref}
      className={cn('rounded-xl border bg-card text-card-foreground card-soft', className)}
      {...props}
    />
  )
)
Card.displayName = 'Card'
```

---

## Props Conventions

### Inline Props Type (preferred for business components)
Define props inline in the function signature for simple components:
```tsx
export function StatusDot({ online }: { online: boolean }) { ... }
```

### Interface Props (for complex components with many props)
Use a named `Props` interface when there are 5+ props:
```tsx
interface Props {
  siteName: string
  logo?: string
  query: string
  onQuery: (v: string) => void
  view: View
  onView: (v: View) => void
  sort: Sort
  onSort: (v: Sort) => void
}

export function Navbar({ siteName, logo, query, onQuery, view, onView, sort, onSort }: Props) { ... }
```

### Event Handler Naming
Use `on*` prefix for callback props:
```tsx
onQuery: (v: string) => void
onView: (v: View) => void
onSort: (v: Sort) => void
onClose: () => void
onOpen: (uuid: string) => void
```

---

## Styling Patterns

### Tailwind CSS + cn() Utility
Always use `cn()` for conditional/merged class names:
```tsx
import { cn } from '../utils/cn'

// Conditional classes
<Card className={cn('p-4 transition', !node.online && 'opacity-60')} />

// Merging classes
<div className={cn('rounded-xl border bg-card', className)} {...props} />
```

### CSS Variables for Theming
Use HSL CSS variables (defined in `global.css`) for theme-aware colors:
```tsx
// Use semantic color tokens
className="text-muted-foreground bg-card border-border"
// NOT raw color values
className="text-gray-500 bg-white border-gray-200"
```

### Responsive Design
Use Tailwind responsive prefixes with mobile-first approach:
```tsx
className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4"
className="px-4 sm:px-6 py-6 sm:py-8"
```

### Dark Mode
Use Tailwind `dark:` prefix (configured with `darkMode: 'class'`):
```tsx
// Handled automatically via CSS variables in global.css
// For component-specific dark styles:
className="bg-background text-foreground"  // auto-adapts via CSS vars
```

---

## Component Composition

### Wrapper Pattern
Components accept `className` to allow parent customization:
```tsx
export function Card({ className, ...props }: DivProps) {
  return <div className={cn('rounded-xl border bg-card', className)} {...props} />
}
```

### Slot/Render Props
Use `children` for composition, avoid render props when possible:
```tsx
function Stat({ icon: Icon, children }: { icon: LucideIcon; children: ReactNode }) {
  return (
    <span className="inline-flex items-center gap-1">
      <Icon className="h-3 w-3" />
      {children}
    </span>
  )
}
```

### ForwardRef Pattern
UI primitives use `forwardRef` to expose DOM refs:
```tsx
export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, ...props }, ref) => (
    <button ref={ref} className={cn(buttonVariants({ variant, size }), className)} {...props} />
  )
)
Button.displayName = 'Button'
```

---

## Accessibility

- Use semantic HTML elements (`header`, `main`, `footer`, `a`, `button`)
- Add `aria-label` for icon-only buttons:
  ```tsx
  <Button aria-label={searchOpen ? '关闭搜索' : '搜索'}>...</Button>
  ```
- Use `aria-hidden` for decorative/conditional content:
  ```tsx
  <div aria-hidden={!searchOpen}>...</div>
  ```
- Use `title` attribute for truncated text:
  ```tsx
  <span className="truncate" title={displayName(node)}>{displayName(node)}</span>
  ```

---

## Common Mistakes

1. **Using `className` string concatenation** instead of `cn()`:
   ```tsx
   // BAD — can produce conflicting classes
   className={`p-4 ${active ? 'bg-primary' : ''} ${className}`}
   // GOOD — cn() deduplicates and merges properly
   className={cn('p-4', active && 'bg-primary', className)}
   ```

2. **Using raw color values** instead of CSS variable tokens:
   ```tsx
   // BAD
   className="text-gray-500 bg-white"
   // GOOD — theme-aware
   className="text-muted-foreground bg-background"
   ```

3. **Default exports** — always use named exports:
   ```tsx
   // BAD
   export default function NodeCard() { ... }
   // GOOD
   export function NodeCard() { ... }
   ```

4. **Putting business logic in UI primitives** — `ui/` components should be generic, stateless building blocks only.
