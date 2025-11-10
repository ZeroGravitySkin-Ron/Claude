# Styling Guide

Modern styling patterns for Quantum using Tailwind CSS v4 with `cn()`, `tailwind-variants`, and CSS variable theming.

---

## Tailwind CSS v4 Overview

**Quantum's styling approach:**
- **Primary**: Tailwind v4 utility classes
- **Helpers**: `clsx` for conditional classes, `tailwind-merge` for deduplication
- **Variants**: `tailwind-variants` (tv) for component variants
- **Theming**: CSS variables via Tailwind config

---

## Basic Tailwind Patterns

### Utility Classes

```typescript
export function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className="rounded-lg bg-white p-6 shadow-md">
      {children}
    </div>
  );
}
```

### Responsive Design

```typescript
export function ResponsiveGrid() {
  return (
    <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4">
      <div>Item 1</div>
      <div>Item 2</div>
      <div>Item 3</div>
    </div>
  );
}
```

### Flexbox Layouts

```typescript
export function FlexLayout() {
  return (
    <div className="flex items-center justify-between gap-4">
      <div>Left</div>
      <div>Right</div>
    </div>
  );
}
```

---

## cn() Helper (clsx + tailwind-merge)

### Setup

```typescript
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Usage - Conditional Classes

```typescript
import { cn } from '@/lib/utils';

export function Button({
  isActive,
  className,
}: {
  isActive: boolean;
  className?: string;
}) {
  return (
    <button
      className={cn(
        'rounded px-4 py-2 font-medium',
        isActive ? 'bg-blue-500 text-white' : 'bg-gray-200 text-gray-900',
        className
      )}
    >
      Click me
    </button>
  );
}
```

### Usage - Merging Classes

```typescript
// Tailwind-merge automatically handles conflicts
const buttonClass = cn(
  'bg-red-500 text-white',  // Base
  'bg-blue-500'             // Override - blue wins
);
// Result: 'text-white bg-blue-500'
```

---

## tailwind-variants (tv)

### Basic Variants

```typescript
import { tv } from 'tailwind-variants';

const button = tv({
  base: 'rounded px-4 py-2 font-medium transition-colors',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white hover:bg-blue-600',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
      danger: 'bg-red-500 text-white hover:bg-red-600',
    },
    size: {
      sm: 'px-2 py-1 text-sm',
      md: 'px-4 py-2',
      lg: 'px-6 py-3 text-lg',
    },
  },
  defaultVariants: {
    variant: 'primary',
    size: 'md',
  },
});

export function Button({
  variant,
  size,
  className,
  children,
}: {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  className?: string;
  children: React.ReactNode;
}) {
  return (
    <button className={button({ variant, size, className })}>
      {children}
    </button>
  );
}

// Usage
<Button variant="primary" size="lg">Submit</Button>
<Button variant="danger" size="sm">Delete</Button>
```

### Compound Variants

```typescript
const button = tv({
  base: 'rounded font-medium',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white',
      secondary: 'bg-gray-200 text-gray-900',
    },
    size: {
      sm: 'px-2 py-1 text-sm',
      lg: 'px-6 py-3 text-lg',
    },
    disabled: {
      true: 'cursor-not-allowed opacity-50',
    },
  },
  compoundVariants: [
    {
      variant: 'primary',
      size: 'lg',
      className: 'shadow-lg',
    },
  ],
});
```

---

## CSS Variables for Theming

### Brand Colors

Quantum uses CSS variables for brand-specific theming:

```css
/* apps/frontend/src/app/global.css */
:root {
  --brand-background: #ffffff;
  --brand-foreground: #000000;
  --brand-text-primary: #1a1a1a;
  --brand-text-secondary: #6b7280;
  --brand-border: #e5e7eb;
}
```

### Using in Tailwind

```typescript
export function BrandedCard() {
  return (
    <div className="bg-brand-background text-brand-text-primary border-brand-border rounded-lg border p-6">
      <h2 className="text-brand-text-primary">Title</h2>
      <p className="text-brand-text-secondary">Description</p>
    </div>
  );
}
```

---

## Common Patterns

### Card Component

```typescript
import { tv } from 'tailwind-variants';

const card = tv({
  base: 'rounded-lg border bg-white p-6 shadow-sm',
  variants: {
    variant: {
      default: 'border-gray-200',
      highlighted: 'border-blue-500 shadow-blue-100',
      error: 'border-red-500 shadow-red-100',
    },
  },
});

export function Card({
  variant = 'default',
  className,
  children,
}: {
  variant?: 'default' | 'highlighted' | 'error';
  className?: string;
  children: React.ReactNode;
}) {
  return <div className={card({ variant, className })}>{children}</div>;
}
```

### Form Input

```typescript
import { cn } from '@/lib/utils';

export function Input({
  error,
  className,
  ...props
}: {
  error?: boolean;
  className?: string;
} & React.InputHTMLAttributes<HTMLInputElement>) {
  return (
    <input
      className={cn(
        'w-full rounded-md border px-3 py-2 outline-none transition-colors',
        'focus:border-blue-500 focus:ring-2 focus:ring-blue-100',
        error && 'border-red-500 focus:border-red-500 focus:ring-red-100',
        className
      )}
      {...props}
    />
  );
}
```

### Loading Skeleton

```typescript
export function Skeleton({ className }: { className?: string }) {
  return (
    <div
      className={cn('animate-pulse rounded-md bg-gray-200', className)}
    />
  );
}

// Usage
<Skeleton className="h-4 w-full" />
<Skeleton className="h-8 w-32" />
```

---

## Spacing and Layout

### Padding/Margin

```typescript
// Padding
p-2    // 0.5rem (8px)
p-4    // 1rem (16px)
p-6    // 1.5rem (24px)
px-4   // Horizontal
py-2   // Vertical
pt-4   // Top only

// Margin
m-4, mx-4, my-2, mt-4, mr-2
```

### Flexbox

```typescript
// Row layout
<div className="flex items-center gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

// Column layout
<div className="flex flex-col gap-2">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

// Space between
<div className="flex items-center justify-between">
  <div>Left</div>
  <div>Right</div>
</div>
```

### Grid

```typescript
<div className="grid grid-cols-3 gap-4">
  <div>Cell 1</div>
  <div>Cell 2</div>
  <div>Cell 3</div>
</div>

// Responsive
<div className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
  ...
</div>
```

---

## Responsive Design

### Breakpoints

```typescript
// Tailwind breakpoints
sm: 640px   // @media (min-width: 640px)
md: 768px   // @media (min-width: 768px)
lg: 1024px  // @media (min-width: 1024px)
xl: 1280px  // @media (min-width: 1280px)
2xl: 1536px // @media (min-width: 1536px)
```

### Mobile-First Examples

```typescript
// Hidden on mobile, visible on desktop
<div className="hidden md:block">
  Desktop only
</div>

// Stack on mobile, row on desktop
<div className="flex flex-col md:flex-row">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

// Different padding
<div className="p-4 md:p-8 lg:p-12">
  Responsive padding
</div>
```

---

## Hover, Focus, Active States

### Interactive States

```typescript
<button className="rounded bg-blue-500 px-4 py-2 text-white transition-colors hover:bg-blue-600 active:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
  Interactive Button
</button>
```

### Group Hover

```typescript
<div className="group rounded-lg p-4 hover:bg-gray-100">
  <h3 className="group-hover:text-blue-500">Title</h3>
  <p className="group-hover:text-gray-700">Description</p>
</div>
```

---

## Dark Mode (Optional)

### Setup

```typescript
// tailwind.config.ts
export default {
  darkMode: 'class',
  // ...
}
```

### Usage

```typescript
<div className="bg-white text-black dark:bg-gray-900 dark:text-white">
  Content
</div>
```

---

## Component Examples

### Button with Variants

```typescript
import { tv } from 'tailwind-variants';

const button = tv({
  base: 'inline-flex items-center justify-center rounded-md font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white hover:bg-blue-600 focus:ring-blue-500',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
      outline: 'border border-gray-300 bg-transparent hover:bg-gray-100 focus:ring-gray-500',
      ghost: 'bg-transparent hover:bg-gray-100 focus:ring-gray-500',
      danger: 'bg-red-500 text-white hover:bg-red-600 focus:ring-red-500',
    },
    size: {
      sm: 'h-8 px-3 text-sm',
      md: 'h-10 px-4',
      lg: 'h-12 px-6 text-lg',
    },
    fullWidth: {
      true: 'w-full',
    },
  },
  defaultVariants: {
    variant: 'primary',
    size: 'md',
  },
});

export function Button({
  variant,
  size,
  fullWidth,
  className,
  children,
  ...props
}: {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  fullWidth?: boolean;
  className?: string;
  children: React.ReactNode;
} & React.ButtonHTMLAttributes<HTMLButtonElement>) {
  return (
    <button className={button({ variant, size, fullWidth, className })} {...props}>
      {children}
    </button>
  );
}
```

### Card with Header

```typescript
import { cn } from '@/lib/utils';

export function Card({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) {
  return (
    <div className={cn('rounded-lg border bg-white p-6 shadow-sm', className)}>
      {children}
    </div>
  );
}

export function CardHeader({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) {
  return <div className={cn('mb-4 border-b pb-4', className)}>{children}</div>;
}

export function CardTitle({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) {
  return <h3 className={cn('text-lg font-semibold', className)}>{children}</h3>;
}

export function CardContent({
  className,
  children,
}: {
  className?: string;
  children: React.ReactNode;
}) {
  return <div className={cn('text-sm text-gray-600', className)}>{children}</div>;
}

// Usage
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>
    Content goes here
  </CardContent>
</Card>
```

---

## Accessibility

### Focus Styles

```typescript
// Always include focus styles
<button className="rounded px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
  Accessible Button
</button>
```

### Screen Reader Only

```typescript
<span className="sr-only">
  Screen reader only text
</span>
```

---

## Anti-Patterns to Avoid

### ❌ Inline Styles

```typescript
// ❌ AVOID
<div style={{ padding: '1rem', backgroundColor: 'blue' }}>
  Content
</div>

// ✅ PREFERRED
<div className="bg-blue-500 p-4">
  Content
</div>
```

### ❌ CSS Modules

```typescript
// ❌ AVOID - Not used in Quantum
import styles from './Component.module.css';

<div className={styles.container}>...</div>

// ✅ PREFERRED - Tailwind
<div className="container mx-auto px-4">...</div>
```

### ❌ Styled Components

```typescript
// ❌ AVOID - Not used in Quantum
import styled from 'styled-components';

const StyledDiv = styled.div`
  padding: 1rem;
  background: blue;
`;

// ✅ PREFERRED - Tailwind
<div className="bg-blue-500 p-4">...</div>
```

---

## Summary

**Quantum Styling Checklist:**

1. **Primary**: Tailwind v4 utility classes
2. **Conditional**: `cn()` helper for merging classes
3. **Variants**: `tv()` from tailwind-variants for component variants
4. **Theming**: CSS variables (`--brand-*`) for brand colors
5. **Responsive**: Mobile-first breakpoints (sm, md, lg)
6. **States**: hover, focus, active, group-hover
7. **Accessibility**: Always include focus styles
8. **Avoid**: Inline styles, CSS modules, styled-components

**See Also:**
- [component-patterns.md](component-patterns.md) - Component structure
- [common-patterns.md](common-patterns.md) - Common UI patterns
- [complete-examples.md](complete-examples.md) - Full styled examples
