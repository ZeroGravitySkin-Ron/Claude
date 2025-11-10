# TypeScript Standards

TypeScript best practices for Quantum's Next.js 16 frontend with strict type safety.

---

## Component Typing

### Function Declaration (Not React.FC)

```typescript
// ✅ PREFERRED - Function declaration with interface
interface ButtonProps {
  variant?: 'primary' | 'secondary';
  className?: string;
  children: React.ReactNode;
}

export function Button({ variant = 'primary', className, children }: ButtonProps) {
  return <button className={cn(buttonVariants({ variant }), className)}>{children}</button>;
}

// ❌ AVOID - React.FC (deprecated pattern)
export const Button: React.FC<ButtonProps> = ({ variant, className, children }) => {
  // ...
};
```

### Props Interface with JSDoc

```typescript
/**
 * Camera capture component for skin analysis
 */
interface CameraCaptureProps {
  /** Callback when valid image is captured */
  onCapture: (image: Blob) => void;

  /** Optional validation settings */
  validationSettings?: ValidationSettings;

  /** Additional CSS classes */
  className?: string;
}

export function CameraCapture({ onCapture, validationSettings, className }: CameraCaptureProps) {
  // ...
}
```

---

## Server Component Typing

### Async Server Component

```typescript
// Server Component with params
export default async function ProductPage({ params }: { params: { productId: string } }) {
  const product = await backendJson<Product>(`/v1/products/${params.productId}`);
  return <ProductDetails product={product} />;
}

// Server Component with searchParams
export default async function SearchPage({
  searchParams,
}: {
  searchParams: { query?: string; page?: string };
}) {
  const query = searchParams.query || '';
  const page = Number(searchParams.page) || 1;

  const results = await backendJson<SearchResults>(`/v1/search?q=${query}&page=${page}`);
  return <SearchResults results={results} />;
}
```

---

## API Response Typing

### backendJson with Generics

```typescript
import { backendJson } from '@/lib/server/backend';

// Define response type
interface HistoryResponse {
  items: Array<{
    scanId: string;
    capturedAt: string;
    imageUrl: string;
  }>;
  nextCursor?: string;
}

// Use generic type parameter
async function HistoryContent() {
  const result = await backendJson<HistoryResponse>('/v1/history?limit=10');
  // result is typed as HistoryResponse
  return <HistoryList scans={result.items} />;
}
```

---

## Type Imports

### Use 'import type'

```typescript
// ✅ CORRECT - Explicitly mark as type import
import type { User } from '@clerk/nextjs/server';
import type { Product, Category } from '@quantum/shared-types';

// For component imports (values)
import { Button } from '@/components/ui/Button';

// Mixed imports
import { type ButtonProps, Button } from '@/components/ui/Button';
```

---

## Utility Types

### Pick for Partial Types

```typescript
import type { User } from '@quantum/shared-types';

// Select only needed properties
type UserPreview = Pick<User, 'id' | 'email' | 'tier'>;

const preview: UserPreview = {
  id: 'user_123',
  email: 'user@example.com',
  tier: 'Standard',
};
```

### Omit for Excluding Properties

```typescript
// Exclude sensitive properties
type PublicUser = Omit<User, 'passwordHash' | 'consentVersion'>;
```

### Partial for Updates

```typescript
function updateProfile(userId: string, updates: Partial<User>) {
  // updates can have any subset of User properties
}
```

---

## Client Component Hooks Typing

### useState

```typescript
'use client';

import { useState } from 'react';

export function DataFetcher() {
  // Type inference
  const [count, setCount] = useState(0);

  // Explicit type for complex state
  const [user, setUser] = useState<User | null>(null);

  // Union types
  const [status, setStatus] = useState<'idle' | 'loading' | 'success' | 'error'>('idle');

  return <div>{count}</div>;
}
```

### Event Handlers

```typescript
'use client';

export function Form() {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    // ...
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);
  };

  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    console.log('Clicked');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} />
      <button onClick={handleClick}>Submit</button>
    </form>
  );
}
```

---

## Tailwind Styling Types

### tailwind-variants Typing

```typescript
import { tv, type VariantProps } from 'tailwind-variants';

const button = tv({
  base: 'rounded px-4 py-2',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white',
      secondary: 'bg-gray-200',
    },
    size: {
      sm: 'px-2 py-1',
      lg: 'px-6 py-3',
    },
  },
});

// Extract variant types
type ButtonVariants = VariantProps<typeof button>;

interface ButtonProps extends ButtonVariants {
  className?: string;
  children: React.ReactNode;
}

export function Button({ variant, size, className, children }: ButtonProps) {
  return <button className={button({ variant, size, className })}>{children}</button>;
}
```

---

## Avoid any

### Use unknown Instead

```typescript
// ❌ AVOID
function processData(data: any) {
  return data.something;
}

// ✅ PREFERRED - Use unknown + type guard
function processData(data: unknown) {
  if (isValidData(data)) {
    return data.something;  // Type-safe after guard
  }
}

function isValidData(data: unknown): data is { something: string } {
  return (
    typeof data === 'object' &&
    data !== null &&
    'something' in data &&
    typeof (data as any).something === 'string'
  );
}
```

---

## Null/Undefined Handling

### Optional Chaining

```typescript
// ✅ Safe property access
const name = user?.profile?.name;

// ✅ Safe function call
const result = onSubmit?.();

// ✅ Safe array access
const firstItem = items?.[0];
```

### Nullish Coalescing

```typescript
// ✅ Default only for null/undefined
const displayName = user?.name ?? 'Anonymous';

// Different from || which triggers on '', 0, false
const count = user.loginCount ?? 0;  // 0 is valid, only null/undefined use default
```

---

## Summary

**Quantum TypeScript Checklist:**

1. **Function declarations**: Not `React.FC`
2. **Props interfaces**: Separate interface with JSDoc
3. **Server Components**: Type params and searchParams
4. **API responses**: Use generic types with `backendJson<T>()`
5. **Type imports**: Use `import type` for types
6. **Utility types**: Pick, Omit, Partial for transformations
7. **useState**: Explicit types for complex state
8. **Event handlers**: Proper React event types
9. **Avoid any**: Use `unknown` + type guards
10. **Null handling**: Optional chaining and nullish coalescing

**See Also:**
- [component-patterns.md](component-patterns.md) - Component typing patterns
- [data-fetching.md](data-fetching.md) - API response typing
- [styling-guide.md](styling-guide.md) - tailwind-variants typing
