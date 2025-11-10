# Component Patterns

Modern React 19.2 component architecture for Quantum's Next.js 16 App Router, emphasizing Server Components, type safety, and minimal client-side JavaScript.

---

## Server Components First (Default)

### Why Server Components

**Server Components are the default in Next.js 16 App Router:**
- No JavaScript sent to client
- Direct database access via `backendJson()`
- Better performance and SEO
- Simplified data fetching (async functions)
- Automatic code splitting

**Use Server Components for:**
- Pages and layouts
- Data fetching from backend
- Static content rendering
- Components that don't need interactivity

### Server Component Pattern

```typescript
// apps/frontend/src/app/(private)/history/page.tsx
import { currentUser } from '@clerk/nextjs/server';
import { backendJson } from '@/lib/server/backend';
import { HistoryList } from '@/components/history/HistoryList';

async function HistoryContent({ user }: { user: User | null }) {
  if (!user) {
    return <AccessDenied />;
  }

  // Direct backend call from Server Component
  const result = await backendJson<{
    items: Array<{
      scanId: string;
      capturedAt: string;
      imageUrl: string;
    }>;
  }>('/v1/history?limit=10');

  return (
    <HistoryList
      initialScans={result.items}
      initialHasMore={!!result.nextCursor}
    />
  );
}

export default async function HistoryPage() {
  const user = await currentUser();

  return (
    <div className="min-h-screen bg-brand-background p-6">
      <Suspense fallback={<HistoryLoadingSkeleton />}>
        <HistoryContent user={user} />
      </Suspense>
    </div>
  );
}
```

**Key Points:**
- `async function` for Server Components
- No `'use client'` directive
- Direct backend calls with `backendJson()`
- Clerk's `currentUser()` for auth
- Suspense boundary for loading state

---

## Client Components (Selective Use)

### When to Use 'use client'

**Only use Client Components for:**
- Browser APIs (localStorage, navigator, window)
- Event handlers (onClick, onChange, onSubmit)
- React hooks (useState, useEffect, useReducer)
- Third-party libraries that require browser context
- Interactive UI (forms, modals, dropdowns)

### Client Component Pattern

```typescript
// apps/frontend/src/components/camera/CameraCapture.tsx
'use client';

import { useState, useCallback } from 'react';
import { validateFrame } from '@/lib/api/skin-analysis';

interface CameraCaptureProps {
  onCapture: (image: Blob) => void;
}

export function CameraCapture({ onCapture }: CameraCaptureProps) {
  const [isValidating, setIsValidating] = useState(false);

  const handleCapture = useCallback(async (blob: Blob) => {
    setIsValidating(true);
    try {
      // Client calls /internal/* proxy routes
      const result = await validateFrame(blob);
      if (result.valid) {
        onCapture(blob);
      }
    } finally {
      setIsValidating(false);
    }
  }, [onCapture]);

  return (
    <div>
      <video ref={videoRef} />
      <button onClick={handleCapture}>Capture</button>
    </div>
  );
}
```

**Key Points:**
- `'use client'` at top of file
- Props use TypeScript interfaces (not React.FC)
- Event handlers with `useCallback`
- API calls via `/internal/*` proxy routes
- No direct backend calls

---

## React 19.2 Features

### useEffectEvent (Recommended)

**Problem:** useCallback dependencies cause unnecessary re-renders when tracking analytics or logging.

**Solution:** React 19.2's `useEffectEvent` extracts non-reactive logic from effects.

```typescript
'use client';

import { useEffect } from 'react';
import { useEffectEvent } from 'react';

interface AnalyticsProps {
  userId: string;
  pageUrl: string;
}

export function AnalyticsTracker({ userId, pageUrl }: AnalyticsProps) {
  // ✅ PREFERRED - useEffectEvent (React 19.2)
  const logPageView = useEffectEvent(() => {
    // userId can be used here without adding to deps
    analytics.track('page_view', { userId, pageUrl });
  });

  useEffect(() => {
    logPageView();
  }, [pageUrl]); // Only re-run when pageUrl changes

  return null;
}

// ❌ AVOID - Old pattern with useCallback
export function OldAnalyticsTracker({ userId, pageUrl }: AnalyticsProps) {
  const logPageView = useCallback(() => {
    analytics.track('page_view', { userId, pageUrl });
  }, [userId, pageUrl]); // Re-creates on every userId/pageUrl change

  useEffect(() => {
    logPageView();
  }, [logPageView]); // Effect re-runs unnecessarily
}
```

**When to use:**
- Analytics tracking
- Logging
- Event handlers inside effects
- Non-reactive callbacks

---

### Activity Component (React 19.2)

**Purpose:** Shows loading state during async transitions without blocking UI.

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

**What it does:**
- Shows loading indicator during async state transitions
- Non-blocking (UI remains interactive)
- Replaces manual `isPending` state management

**Use cases:**
- Page transitions
- Form submissions
- Data refetching

---

### cache() and cacheSignal() (React 19.2)

**Purpose:** Deduplicate identical requests within a single render.

```typescript
// apps/frontend/src/lib/data/products.ts
import { cache } from 'react';

// Server Component data fetching with deduplication
export const getProduct = cache(async (id: string) => {
  const response = await fetch(`${API_URL}/v1/products/${id}`, {
    cache: 'no-store', // Disable Next.js cache for user-specific data
  });
  return response.json();
});

// Multiple calls in same render only execute once
async function ProductPage({ id }: { id: string }) {
  const product = await getProduct(id); // First call
  const sameProduct = await getProduct(id); // Cached, no fetch

  return <ProductDetails product={product} />;
}
```

**cacheSignal() for cache invalidation:**

```typescript
import { cache, cacheSignal } from 'react';

const productSignal = cacheSignal();

export const getProduct = cache(async (id: string) => {
  productSignal.read(); // Subscribe to signal
  return await fetchProduct(id);
});

// Invalidate cache
function invalidateProductCache() {
  productSignal.write(); // Triggers refetch
}
```

**When to use:**
- Server Component data fetching
- Deduplicating multiple component requests
- Cache invalidation across component tree

---

## Component Structure

### Recommended File Organization

```typescript
/**
 * Component description
 * Purpose and usage notes
 */
'use client'; // Only if needed

import { useState, useCallback } from 'react';
import { useUser } from '@clerk/nextjs';
import { cn } from '@/lib/utils';

// 1. TYPE DEFINITIONS
interface MyComponentProps {
  /** User ID to display */
  userId: string;
  /** Optional callback */
  onAction?: () => void;
  className?: string;
}

// 2. COMPONENT DEFINITION
export function MyComponent({ userId, onAction, className }: MyComponentProps) {
  // 3. HOOKS (in order)
  // - Context/auth hooks
  const { user } = useUser();

  // - Local state
  const [isOpen, setIsOpen] = useState(false);

  // 4. EVENT HANDLERS
  const handleClick = useCallback(() => {
    setIsOpen(true);
    onAction?.();
  }, [onAction]);

  // 5. RENDER
  return (
    <div className={cn('p-4', className)}>
      <button onClick={handleClick}>
        Action
      </button>
    </div>
  );
}
```

**Key Points:**
- Function declaration (not `const` or `React.FC`)
- Props interface with JSDoc
- Hooks before handlers
- Tailwind for styling
- `cn()` for conditional classes

---

## Component Size Guidelines

### When to Split Components

**Component Size:**
- Ideal: < 150 lines
- Warning: 150-300 lines (consider splitting)
- Refactor: > 300 lines (must split)

**Split when:**
- Multiple responsibilities
- Reusable sections
- Complex nested JSX
- Testing becomes difficult

**Example:**

```typescript
// ❌ AVOID - Monolithic (500+ lines)
function MassiveComponent() {
  // Camera logic
  // Validation logic
  // Upload logic
  // Results display
}

// ✅ PREFERRED - Modular
function SkinAnalysisPage() {
  return (
    <div>
      <CameraCapture onCapture={handleCapture} />
      <ValidationStatus status={validationState} />
      <UploadProgress progress={uploadProgress} />
      <AnalysisResults results={results} />
    </div>
  );
}
```

---

## Suspense Boundaries

### Page-Level Suspense

```typescript
// apps/frontend/src/app/(private)/history/page.tsx
import { Suspense } from 'react';
import { HistoryLoadingSkeleton } from '@/components/history';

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

### Component-Level Suspense

```typescript
function DashboardPage() {
  return (
    <div>
      <Suspense fallback={<HeaderSkeleton />}>
        <Header />
      </Suspense>

      <Suspense fallback={<StatsSkeleton />}>
        <StatsCards />
      </Suspense>

      <Suspense fallback={<ChartSkeleton />}>
        <AnalyticsChart />
      </Suspense>
    </div>
  );
}
```

**Benefits:**
- Each section loads independently
- Better perceived performance
- Granular loading states

---

## Next.js 16 Specific Patterns

### Route-Level Loading States

```typescript
// apps/frontend/src/app/(private)/history/loading.tsx
export default function HistoryLoading() {
  return <HistoryLoadingSkeleton />;
}
```

Auto-shows while page loads.

### Error Boundaries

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
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

---

## Component Communication

### Props Down, Events Up

```typescript
// Parent (Server Component)
async function ParentPage() {
  const data = await backendJson('/v1/data');

  return <ChildComponent data={data} />;
}

// Child (Client Component)
'use client';

interface ChildComponentProps {
  data: Data[];
}

export function ChildComponent({ data }: ChildComponentProps) {
  const [selected, setSelected] = useState<string | null>(null);

  return (
    <div>
      {data.map(item => (
        <button key={item.id} onClick={() => setSelected(item.id)}>
          {item.name}
        </button>
      ))}
    </div>
  );
}
```

### Avoid Prop Drilling

**Use Context for deep nesting:**

```typescript
// ❌ AVOID - Prop drilling
<A user={user}>
  <B user={user}>
    <C user={user}>
      <D user={user} />
    </C>
  </B>
</A>

// ✅ PREFERRED - React Context
'use client';

const UserContext = createContext<User | null>(null);

export function UserProvider({ children, user }: { children: React.ReactNode; user: User }) {
  return <UserContext.Provider value={user}>{children}</UserContext.Provider>;
}

function DeepChild() {
  const user = useContext(UserContext);
  // Use user directly
}
```

---

## Styling Patterns

### Tailwind CSS v4

```typescript
import { cn } from '@/lib/utils';
import { tv } from 'tailwind-variants';

// Basic styling
export function Button({ className }: { className?: string }) {
  return (
    <button className={cn('rounded bg-blue-500 px-4 py-2 text-white', className)}>
      Click me
    </button>
  );
}

// Variants with tailwind-variants
const buttonVariants = tv({
  base: 'rounded px-4 py-2 font-medium',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white',
      secondary: 'bg-gray-200 text-gray-900',
      danger: 'bg-red-500 text-white',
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

export function VariantButton({ variant, size, className }: {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  className?: string;
}) {
  return (
    <button className={buttonVariants({ variant, size, className })}>
      Click me
    </button>
  );
}
```

---

## Summary

**Modern Quantum Component Recipe:**
1. **Server Components by default** (async functions, no 'use client')
2. **Client Components** only for interactivity ('use client' directive)
3. **React 19.2**: useEffectEvent, Activity, cache/cacheSignal
4. **TypeScript**: Interface props with JSDoc
5. **Tailwind v4**: cn() for conditional classes, tv() for variants
6. **Size**: < 150 lines ideal, refactor at 300+
7. **Suspense**: Granular boundaries for better UX
8. **Next.js 16**: loading.tsx, error.tsx for route-level states

**See Also:**
- [data-fetching.md](data-fetching.md) - Server/Client data patterns
- [loading-and-error-states.md](loading-and-error-states.md) - Suspense and Activity
- [styling-guide.md](styling-guide.md) - Tailwind v4 details
- [complete-examples.md](complete-examples.md) - Real Quantum examples
