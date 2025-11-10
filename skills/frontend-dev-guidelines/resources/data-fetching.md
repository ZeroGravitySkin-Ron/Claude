# Data Fetching Patterns

Modern data fetching for Quantum's Next.js 16 App Router with Server Components, Client Components, and React 19.2 cache patterns.

---

## Architecture Overview

**Two Data Fetching Contexts:**

1. **Server Components** → `backendJson()` → Backend (direct internal network call)
2. **Client Components** → `/internal/*` proxy routes → Next.js Route Handler → Backend

**CRITICAL RULE**: Client components NEVER call backend directly. They use Next.js API routes (`/internal/*`) as a proxy layer.

---

## Server Component Data Fetching (Preferred)

### Why Server Components for Data Fetching

**Server Components are the primary data fetching pattern:**
- Direct backend access via `backendJson()`
- No client-side JavaScript for data fetching
- Better performance and SEO
- Simplified error handling
- Automatic streaming with Suspense

**Use Server Components for:**
- Page-level data fetching
- User-specific data that requires auth
- Database/API queries
- Static or semi-static content

### Basic Server Component Pattern

```typescript
// apps/frontend/src/app/(private)/history/page.tsx
import { Suspense } from 'react';
import { currentUser } from '@clerk/nextjs/server';
import { backendJson } from '@/lib/server/backend';
import { HistoryList } from '@/components/history/HistoryList';

async function HistoryContent({ user }: { user: User | null }) {
  if (!user) {
    return <AccessDenied />;
  }

  // Direct backend call (server-side only)
  const result = await backendJson<{
    items: Array<{
      scanId: string;
      capturedAt: string;
      imageUrl: string;
    }>;
    nextCursor?: string;
  }>('/v1/history?limit=10', {
    method: 'GET',
  });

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
    <div>
      <Suspense fallback={<HistoryLoadingSkeleton />}>
        <HistoryContent user={user} />
      </Suspense>
    </div>
  );
}
```

**Key Points:**
- `async function` for Server Component
- No `'use client'` directive
- `backendJson<T>()` with TypeScript generics
- Direct backend endpoint (`/v1/...`)
- `currentUser()` from Clerk for auth
- Suspense boundary for streaming

### backendJson() Helper

```typescript
// apps/frontend/src/lib/server/backend.ts
export async function backendJson<T>(
  endpoint: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(`${BACKEND_URL}${endpoint}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
    cache: 'no-store', // Disable cache for user-specific data
  });

  if (!response.ok) {
    throw new Error(`Backend error: ${response.statusText}`);
  }

  return response.json();
}
```

**Options:**
- `method`: 'GET', 'POST', 'PUT', 'DELETE'
- `headers`: Additional headers
- `body`: Request body (JSON.stringify if object)
- `cache`: 'no-store' for user data, 'force-cache' for static

---

## React 19.2 cache() for Deduplication

### Problem: Multiple Components Fetching Same Data

```typescript
// ❌ WITHOUT cache() - Fetches 3 times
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

// Multiple calls in same render tree only execute once
async function Page() {
  const user = await getUser(userId);  // Fetch 1
  return (
    <div>
      <Header userId={userId} />  {/* Cached, no fetch */}
      <Profile userId={userId} /> {/* Cached, no fetch */}
    </div>
  );
}

async function Header({ userId }: { userId: string }) {
  const user = await getUser(userId);  // Uses cached result
  return <h1>{user.name}</h1>;
}
```

**When to use:**
- Server Component data fetching
- Shared data across multiple components
- Deduplicating identical requests within a render

---

## cacheSignal() for Cache Invalidation

### Basic Pattern

```typescript
import { cache, cacheSignal } from 'react';

// Create signal for invalidation
const treatmentSignal = cacheSignal();

export const getTreatmentSelection = cache(async (userId: string) => {
  treatmentSignal.read(); // Subscribe to signal
  return await backendJson<TreatmentSelection>('/v1/treatment-selection');
});

// Invalidate cache when treatment changes
export function invalidateTreatmentCache() {
  treatmentSignal.write(); // Triggers refetch on next access
}
```

**Use cases:**
- Invalidating cache after mutations
- Server Actions that update data
- Real-time data refresh

---

## Client Component Data Fetching

### When to Use Client Components

**Only use Client Components for:**
- Interactive data fetching (search, filters)
- File uploads (camera, image capture)
- Real-time updates (polling, WebSockets)
- Browser-only APIs (FormData, Blob)

### CRITICAL: Client → Next.js Proxy Architecture

**Client components call `/internal/*` Next.js API routes, NOT backend directly.**

```typescript
// ✅ CORRECT - Client calls Next.js proxy route
// apps/frontend/src/lib/api/skin-analysis.ts
export async function validateFrame(imageBlob: Blob) {
  const formData = new FormData();
  formData.append('image', imageBlob);

  // Calls /internal/* (Next.js API route)
  const response = await fetch('/internal/v1/analysis/stream/frame/validate', {
    method: 'POST',
    body: formData,
  });

  return response.json();
}

// ❌ WRONG - Client calling backend directly
export async function validateFrameWrong(imageBlob: Blob) {
  // NEVER do this from client!
  const response = await fetch('http://backend:5000/v1/analysis/stream/frame/validate', {
    method: 'POST',
    body: formData,
  });
}
```

### Next.js Route Handler (Proxy Layer)

```typescript
// apps/frontend/src/app/internal/v1/analysis/stream/frame/validate/route.ts
import { proxyToBackend } from '@/lib/server/proxy';

export async function POST(request: Request) {
  return proxyToBackend(request, '/v1/analysis/stream/frame/validate');
}
```

**proxyToBackend() features:**
- Automatically adds Clerk JWT token
- Forwards specific headers (`X-Frame-Seq`, etc.)
- Handles FormData for file uploads
- Returns proper error responses

### Client Component Example

```typescript
// apps/frontend/src/components/camera/CameraCapture.tsx
'use client';

import { useState, useCallback } from 'react';
import { validateFrame } from '@/lib/api/skin-analysis';

export function CameraCapture({ onCapture }: { onCapture: (blob: Blob) => void }) {
  const [isValidating, setIsValidating] = useState(false);
  const [validationError, setValidationError] = useState<string | null>(null);

  const handleCapture = useCallback(async (blob: Blob) => {
    setIsValidating(true);
    setValidationError(null);

    try {
      // Calls /internal/* proxy route
      const result = await validateFrame(blob);

      if (result.valid) {
        onCapture(blob);
      } else {
        setValidationError(result.reason);
      }
    } catch (error) {
      setValidationError('Validation failed');
    } finally {
      setIsValidating(false);
    }
  }, [onCapture]);

  return (
    <div>
      {isValidating && <Spinner />}
      {validationError && <ErrorMessage message={validationError} />}
      <button onClick={() => handleCapture(currentBlob)}>
        Capture
      </button>
    </div>
  );
}
```

---

## API Service Layer Pattern

### File Structure

```
apps/frontend/src/lib/api/
├── skin-analysis.ts    # Skin analysis API client
├── users.ts            # User API client
└── products.ts         # Product API client
```

### API Service Pattern

```typescript
// apps/frontend/src/lib/api/skin-analysis.ts
/**
 * Client-side API service for skin analysis
 * All endpoints call /internal/* proxy routes
 */

interface ValidationResult {
  valid: boolean;
  reason?: string;
  face_detected?: boolean;
}

interface AnalysisResult {
  scanId: string;
  results: {
    overallScore: number;
    skinType: string;
  };
}

/**
 * Validate a single camera frame
 */
export async function validateFrame(imageBlob: Blob): Promise<ValidationResult> {
  const formData = new FormData();
  formData.append('image', imageBlob);

  const response = await fetch('/internal/v1/analysis/stream/frame/validate', {
    method: 'POST',
    body: formData,
  });

  if (!response.ok) {
    throw new Error(`Validation failed: ${response.statusText}`);
  }

  return response.json();
}

/**
 * Submit final image for analysis
 */
export async function submitAnalysis(imageBlob: Blob): Promise<AnalysisResult> {
  const formData = new FormData();
  formData.append('image', imageBlob);

  const response = await fetch('/internal/v1/analysis', {
    method: 'POST',
    body: formData,
  });

  if (!response.ok) {
    throw new Error(`Analysis failed: ${response.statusText}`);
  }

  return response.json();
}

/**
 * Get analysis results
 */
export async function getAnalysisResults(scanId: string): Promise<AnalysisResult> {
  const response = await fetch(`/internal/v1/analysis/${scanId}`, {
    method: 'GET',
  });

  if (!response.ok) {
    throw new Error(`Failed to fetch results: ${response.statusText}`);
  }

  return response.json();
}
```

**Key Points:**
- All endpoints use `/internal/*` prefix
- TypeScript interfaces for request/response types
- JSDoc comments for each function
- Proper error handling
- FormData for file uploads

---

## Server Component Data Patterns

### Pattern 1: Page-Level Fetch with Suspense

```typescript
// apps/frontend/src/app/(private)/profile/page.tsx
import { Suspense } from 'react';
import { currentUser } from '@clerk/nextjs/server';
import { backendJson } from '@/lib/server/backend';
import { ProfileForm } from '@/components/profile/ProfileForm';

async function ProfileContent() {
  const user = await currentUser();
  if (!user) return <Redirect to="/login" />;

  const personalInfo = await backendJson<PersonalInfo>('/v1/users/me/personal');

  return <ProfileForm initialData={personalInfo} />;
}

export default function ProfilePage() {
  return (
    <div>
      <h1>Profile</h1>
      <Suspense fallback={<ProfileSkeleton />}>
        <ProfileContent />
      </Suspense>
    </div>
  );
}
```

### Pattern 2: Parallel Data Fetching

```typescript
// Fetch multiple resources in parallel
async function DashboardContent() {
  const user = await currentUser();

  // Parallel fetches (Promise.all)
  const [stats, treatments, history] = await Promise.all([
    backendJson<Stats>('/v1/stats'),
    backendJson<Treatment[]>('/v1/treatment-selection'),
    backendJson<ScanHistory>('/v1/history?limit=5'),
  ]);

  return (
    <div>
      <StatsCards stats={stats} />
      <TreatmentCard treatment={treatments[0]} />
      <RecentScans scans={history.items} />
    </div>
  );
}

export default function DashboardPage() {
  return (
    <Suspense fallback={<DashboardSkeleton />}>
      <DashboardContent />
    </Suspense>
  );
}
```

### Pattern 3: Nested Suspense Boundaries

```typescript
// Granular loading states for each section
async function StatsSection() {
  const stats = await backendJson<Stats>('/v1/stats');
  return <StatsCards stats={stats} />;
}

async function TreatmentSection() {
  const treatments = await backendJson<Treatment[]>('/v1/treatment-selection');
  return <TreatmentCard treatment={treatments[0]} />;
}

export default function DashboardPage() {
  return (
    <div>
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<TreatmentSkeleton />}>
        <TreatmentSection />
      </Suspense>
    </div>
  );
}
```

**Benefits:**
- Each section loads independently
- Better perceived performance
- User sees partial content faster

---

## Error Handling

### Server Component Error Handling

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
      <button onClick={reset} className="mt-4 rounded bg-blue-500 px-4 py-2 text-white">
        Try again
      </button>
    </div>
  );
}
```

### Client Component Error Handling

```typescript
'use client';

import { useState } from 'react';

export function DataFetcher() {
  const [error, setError] = useState<string | null>(null);
  const [data, setData] = useState<Data | null>(null);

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
    return <ErrorDisplay message={error} onRetry={fetchData} />;
  }

  return <DataDisplay data={data} />;
}
```

---

## Caching Strategies

### No Cache for User-Specific Data

```typescript
// Server Component - user-specific data
const user = await backendJson<User>('/v1/users/me', {
  cache: 'no-store', // Never cache user data
});
```

### Force Cache for Static Data

```typescript
// Server Component - static product data
const products = await backendJson<Product[]>('/v1/products', {
  cache: 'force-cache', // Cache indefinitely
  next: {
    revalidate: 3600, // Revalidate every hour
  },
});
```

### React 19.2 cache() for Deduplication

```typescript
import { cache } from 'react';

// Deduplicate within single render
export const getProduct = cache(async (id: string) => {
  return await backendJson<Product>(`/v1/products/${id}`);
});
```

---

## URL State Management (nuqs)

### Client Component with URL State

```typescript
'use client';

import { useQueryState } from 'nuqs';

export function ProductFilter() {
  const [category, setCategory] = useQueryState('category', {
    defaultValue: 'all',
  });
  const [sort, setSort] = useQueryState('sort', {
    defaultValue: 'newest',
  });

  return (
    <div>
      <select value={category} onChange={(e) => setCategory(e.target.value)}>
        <option value="all">All</option>
        <option value="moisturizer">Moisturizer</option>
        <option value="cleanser">Cleanser</option>
      </select>

      <select value={sort} onChange={(e) => setSort(e.target.value)}>
        <option value="newest">Newest</option>
        <option value="price-low">Price: Low to High</option>
      </select>
    </div>
  );
}
```

**Benefits:**
- Shareable URLs
- Browser back/forward support
- SEO-friendly

---

## Complete Examples

### Example 1: Server Component Data Fetch

```typescript
// apps/frontend/src/app/(private)/shop/[productId]/page.tsx
import { Suspense } from 'react';
import { notFound } from 'next/navigation';
import { backendJson } from '@/lib/server/backend';
import { ProductDetails } from '@/components/shop/ProductDetails';

async function ProductContent({ productId }: { productId: string }) {
  try {
    const product = await backendJson<Product>(`/v1/products/${productId}`, {
      cache: 'force-cache',
      next: { revalidate: 3600 },
    });

    return <ProductDetails product={product} />;
  } catch (error) {
    notFound();
  }
}

export default function ProductPage({ params }: { params: { productId: string } }) {
  return (
    <div>
      <Suspense fallback={<ProductSkeleton />}>
        <ProductContent productId={params.productId} />
      </Suspense>
    </div>
  );
}
```

### Example 2: Client Component with Proxy Route

```typescript
// apps/frontend/src/components/camera/CameraStream.tsx
'use client';

import { useState, useCallback, useRef } from 'react';
import { validateFrame, submitAnalysis } from '@/lib/api/skin-analysis';

export function CameraStream() {
  const [validationState, setValidationState] = useState<'idle' | 'validating' | 'valid' | 'invalid'>('idle');
  const videoRef = useRef<HTMLVideoElement>(null);

  const handleCapture = useCallback(async () => {
    if (!videoRef.current) return;

    // Convert video frame to Blob
    const canvas = document.createElement('canvas');
    canvas.width = videoRef.current.videoWidth;
    canvas.height = videoRef.current.videoHeight;
    const ctx = canvas.getContext('2d');
    ctx?.drawImage(videoRef.current, 0, 0);

    const blob = await new Promise<Blob>((resolve) =>
      canvas.toBlob((b) => resolve(b!), 'image/jpeg', 0.95)
    );

    // Validate frame via /internal/* proxy
    setValidationState('validating');
    try {
      const result = await validateFrame(blob);

      if (result.valid) {
        setValidationState('valid');
        // Submit for analysis
        const analysisResult = await submitAnalysis(blob);
        console.log('Analysis complete:', analysisResult);
      } else {
        setValidationState('invalid');
      }
    } catch (error) {
      setValidationState('invalid');
      console.error('Validation error:', error);
    }
  }, []);

  return (
    <div>
      <video ref={videoRef} autoPlay />
      <button onClick={handleCapture} disabled={validationState === 'validating'}>
        {validationState === 'validating' ? 'Validating...' : 'Capture'}
      </button>
      {validationState === 'invalid' && <p>Frame validation failed</p>}
    </div>
  );
}
```

---

## Summary

**Quantum Data Fetching Recipe:**

1. **Server Components First**: Use `backendJson()` for all server-side data fetching
2. **React 19.2 cache()**: Deduplicate identical requests within a render
3. **Client → Next.js Proxy**: Client components call `/internal/*` routes, NOT backend directly
4. **Suspense Boundaries**: Granular loading states for better UX
5. **Error Boundaries**: Route-level `error.tsx` for Server Components
6. **Caching Strategy**: `no-store` for user data, `force-cache` for static data
7. **Type Safety**: TypeScript interfaces for all request/response types
8. **URL State (nuqs)**: Shareable state for filters, search, pagination

**See Also:**
- [component-patterns.md](component-patterns.md) - Server/Client Component patterns
- [loading-and-error-states.md](loading-and-error-states.md) - Suspense and error handling
- [routing-guide.md](routing-guide.md) - Next.js 16 App Router
- [complete-examples.md](complete-examples.md) - Real Quantum examples
