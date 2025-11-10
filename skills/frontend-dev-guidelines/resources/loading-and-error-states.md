# Loading & Error States

Loading and error state patterns for Quantum's Next.js 16 App Router with Server Components, Suspense, and React 19.2 Activity component.

---

## Server Component Loading States

### Suspense Boundaries (Primary Pattern)

```typescript
// apps/frontend/src/app/(private)/history/page.tsx
import { Suspense } from 'react';
import { HistoryLoadingSkeleton } from '@/components/history';

async function HistoryContent() {
  const history = await backendJson('/v1/history');
  return <HistoryList data={history.items} />;
}

export default async function HistoryPage() {
  return (
    <div>
      <h1>Scan History</h1>
      <Suspense fallback={<HistoryLoadingSkeleton />}>
        <HistoryContent />
      </Suspense>
    </div>
  );
}
```

**Key Points:**
- Server Components suspend automatically during data fetching
- Suspense boundary catches suspension and shows fallback
- No loading state needed in component itself

### Route-Level loading.tsx

```typescript
// apps/frontend/src/app/(private)/history/loading.tsx
import { HistoryLoadingSkeleton } from '@/components/history';

export default function HistoryLoading() {
  return <HistoryLoadingSkeleton />;
}
```

**Auto-shown while page loads**

---

## React 19.2 Activity Component

### Purpose

Shows loading indicator during async state transitions without blocking UI.

```typescript
'use client';

import { Activity } from 'react';
import { DashboardContent } from './DashboardContent';

export function Dashboard() {
  return (
    <Activity>
      <DashboardContent />
    </Activity>
  );
}
```

**Use cases:**
- Page transitions
- Form submissions
- Data refetching after mutations

**vs Suspense:**
- Activity: Non-blocking loading indicator (UI stays interactive)
- Suspense: Blocks and shows fallback during initial load

---

## Client Component Loading States

### useState for Local Loading

```typescript
'use client';

import { useState } from 'react';
import { validateFrame } from '@/lib/api/skin-analysis';

export function CameraCapture() {
  const [isValidating, setIsValidating] = useState(false);

  const handleCapture = async (blob: Blob) => {
    setIsValidating(true);
    try {
      const result = await validateFrame(blob);
      // Handle result
    } finally {
      setIsValidating(false);
    }
  };

  return (
    <div>
      {isValidating && <Spinner />}
      <button onClick={handleCapture} disabled={isValidating}>
        Capture
      </button>
    </div>
  );
}
```

---

## Loading Skeleton Patterns

### Matching Layout

```typescript
export function HistoryLoadingSkeleton() {
  return (
    <div className="space-y-4">
      {[...Array(5)].map((_, i) => (
        <div key={i} className="rounded-lg border p-4">
          <Skeleton className="mb-2 h-6 w-32" />
          <Skeleton className="mb-2 h-4 w-full" />
          <Skeleton className="h-4 w-3/4" />
        </div>
      ))}
    </div>
  );
}

export function Skeleton({ className }: { className?: string }) {
  return <div className={cn('animate-pulse rounded-md bg-gray-200', className)} />;
}
```

**Critical**: Skeleton must match actual content layout to prevent shift.

---

## Error Handling

### Route-Level error.tsx

```typescript
// apps/frontend/src/app/(private)/history/error.tsx
'use client';

export default function HistoryError({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="p-6">
      <h2 className="text-xl font-bold">Failed to load scan history</h2>
      <p className="text-gray-600">{error.message}</p>
      <button
        onClick={reset}
        className="mt-4 rounded bg-blue-500 px-4 py-2 text-white"
      >
        Try again
      </button>
    </div>
  );
}
```

### Client Component Error States

```typescript
'use client';

import { useState } from 'react';

export function DataFetcher() {
  const [error, setError] = useState<string | null>(null);

  const fetchData = async () => {
    setError(null);
    try {
      const result = await fetch('/internal/v1/data');
      if (!result.ok) throw new Error('Failed to fetch');
      setData(await result.json());
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error');
    }
  };

  if (error) {
    return (
      <div className="rounded-lg border border-red-500 bg-red-50 p-4">
        <p className="text-red-800">{error}</p>
        <button onClick={fetchData}>Retry</button>
      </div>
    );
  }

  return <DataDisplay />;
}
```

---

## Multiple Suspense Boundaries

### Granular Loading States

```typescript
export default async function DashboardPage() {
  return (
    <div className="space-y-6">
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<TreatmentSkeleton />}>
        <TreatmentSection />
      </Suspense>

      <Suspense fallback={<HistorySkeleton />}>
        <HistorySection />
      </Suspense>
    </div>
  );
}
```

**Benefits:**
- Each section loads independently
- User sees partial content faster
- Better perceived performance

---

## Anti-Patterns to Avoid

### ❌ Early Returns (Never Do This)

```typescript
// ❌ NEVER - Causes layout shift
async function PageContent() {
  const data = await fetch('/api/data');

  if (!data) {
    return <Spinner />;  // Layout shift when data loads!
  }

  return <Content data={data} />;
}

// ✅ PREFERRED - Use Suspense
<Suspense fallback={<Spinner />}>
  <PageContent />
</Suspense>
```

### ❌ Conditional Rendering with Different Layouts

```typescript
// ❌ AVOID - Different heights cause layout shift
{isLoading ? (
  <div className="h-20">
    <Spinner />
  </div>
) : (
  <div className="h-64">
    <Content />
  </div>
)}

// ✅ PREFERRED - Same height
<div className="h-64">
  {isLoading ? <Skeleton className="h-full" /> : <Content />}
</div>
```

---

## Summary

**Quantum Loading State Patterns:**

1. **Server Components**: Suspense boundaries + loading.tsx
2. **React 19.2 Activity**: Non-blocking async transitions
3. **Client Components**: useState for local loading state
4. **Skeletons**: Must match actual content layout
5. **Errors**: Route-level error.tsx + client error states
6. **Multiple Suspense**: Granular loading for independent sections

**Avoid:**
- Early returns causing layout shift
- Conditional rendering with different layouts
- Showing loading states without preserving space

**See Also:**
- [component-patterns.md](component-patterns.md) - Server/Client Component patterns
- [data-fetching.md](data-fetching.md) - Data fetching patterns
- [routing-guide.md](routing-guide.md) - Route-level loading/error files
