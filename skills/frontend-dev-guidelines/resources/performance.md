# Performance Optimization

Performance patterns for Quantum's Next.js 16 App Router with React 19.2 cache/cacheSignal patterns and Server Components.

---

## React 19.2 cache() for Deduplication

### Problem: Multiple Components Fetching Same Data

```typescript
// ❌ WITHOUT cache() - Fetches 3 times in one render
async function Page() {
  const user = await getUser(userId);  // Fetch 1
  return (
    <div>
      <Header userId={userId} />  {/* Fetch 2 */}
      <Profile userId={userId} /> {/* Fetch 3 */}
    </div>
  );
}
```

### Solution: cache() Wrapper

```typescript
// apps/frontend/src/lib/data/users.ts
import { cache } from 'react';
import { backendJson } from '@/lib/server/backend';

// ✅ WITH cache() - Fetches once per render
export const getUser = cache(async (userId: string) => {
  return await backendJson<User>(`/v1/users/${userId}`);
});

// Multiple calls in same render only execute once
async function Page() {
  const user = await getUser(userId);  // Fetch 1
  return (
    <div>
      <Header userId={userId} />  {/* Cached */}
      <Profile userId={userId} /> {/* Cached */}
    </div>
  );
}

async function Header({ userId }: { userId: string }) {
  const user = await getUser(userId);  // Uses cached result
  return <h1>{user.name}</h1>;
}
```

---

## cacheSignal() for Cache Invalidation

### Pattern

```typescript
import { cache, cacheSignal } from 'react';

// Create signal
const treatmentSignal = cacheSignal();

export const getTreatmentSelection = cache(async () => {
  treatmentSignal.read(); // Subscribe to signal
  return await backendJson<Treatment>('/v1/treatment-selection');
});

// Invalidate cache after mutation
export function invalidateTreatmentCache() {
  treatmentSignal.write(); // Triggers refetch
}
```

**Use cases:**
- Server Actions that update data
- After mutations
- Real-time cache updates

---

## Server Component Performance

### Static Generation

```typescript
// Force static generation (cached indefinitely)
export const dynamic = 'force-static';

export default async function ProductsPage() {
  const products = await backendJson('/v1/products', {
    cache: 'force-cache',
  });

  return <ProductGrid products={products} />;
}
```

### Revalidation

```typescript
// Revalidate every hour
const products = await backendJson('/v1/products', {
  cache: 'force-cache',
  next: { revalidate: 3600 },
});
```

### No Cache for User Data

```typescript
// Never cache user-specific data
const user = await backendJson('/v1/users/me', {
  cache: 'no-store',
});
```

---

## Client Component Performance

### useCallback for Event Handlers

```typescript
'use client';

import { useCallback } from 'react';

export function ParentComponent() {
  // ✅ Stable function reference
  const handleClick = useCallback((id: string) => {
    console.log('Clicked:', id);
  }, []);

  return <ChildComponent onClick={handleClick} />;
}
```

### useMemo for Expensive Computations

```typescript
'use client';

import { useMemo } from 'react';

export function DataDisplay({ items, searchTerm }: { items: Item[]; searchTerm: string }) {
  // ✅ Memoized filtering
  const filteredItems = useMemo(() => {
    return items
      .filter(item => item.name.toLowerCase().includes(searchTerm.toLowerCase()))
      .sort((a, b) => a.name.localeCompare(b.name));
  }, [items, searchTerm]);

  return <List items={filteredItems} />;
}
```

---

## Lazy Loading

### Dynamic Imports for Heavy Libraries

```typescript
// ✅ PREFERRED - Load only when needed
const handleExportPDF = async () => {
  const { jsPDF } = await import('jspdf');
  const doc = new jsPDF();
  // Use it
};

// ❌ AVOID - Loaded in initial bundle
import jsPDF from 'jspdf';
```

---

## Image Optimization

### Next.js Image Component

```typescript
import Image from 'next/image';

export function ProductCard({ product }: { product: Product }) {
  return (
    <div>
      <Image
        src={product.imageUrl}
        alt={product.name}
        width={400}
        height={300}
        loading="lazy"
        placeholder="blur"
        blurDataURL="/placeholder.jpg"
      />
    </div>
  );
}
```

---

## List Rendering

### Stable Keys

```typescript
// ✅ CORRECT - Stable unique keys
{items.map(item => (
  <div key={item.id}>{item.name}</div>
))}

// ❌ AVOID - Index as key (unstable if list changes)
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}
```

---

## Summary

**Quantum Performance Checklist:**

1. **React 19.2 cache()**: Deduplicate Server Component data fetching
2. **cacheSignal()**: Invalidate cache after mutations
3. **Static/Revalidation**: Use `force-cache` + revalidation for static data
4. **No cache**: Use `no-store` for user-specific data
5. **useCallback**: Stable event handlers for Client Components
6. **useMemo**: Expensive computations in Client Components
7. **Dynamic imports**: Load heavy libraries on demand
8. **Image optimization**: Use Next.js Image component
9. **Stable keys**: Use IDs, not indexes

**See Also:**
- [data-fetching.md](data-fetching.md) - cache() and cacheSignal() details
- [component-patterns.md](component-patterns.md) - Server/Client Component patterns
