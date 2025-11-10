# Complete Examples

Full working examples from Quantum's codebase demonstrating Next.js 16, React 19.2, and modern patterns.

---

## Example 1: History Page (Server Component)

Real example from [apps/frontend/src/app/(private)/history/page.tsx](apps/frontend/src/app/(private)/history/page.tsx)

```typescript
// apps/frontend/src/app/(private)/history/page.tsx
import { Suspense } from 'react';
import { currentUser } from '@clerk/nextjs/server';
import type { User } from '@clerk/nextjs/server';
import { ShieldX } from 'lucide-react';
import { backendJson } from '@/lib/server/backend';
import { HistoryList } from '@/components/history/HistoryList';
import { HistoryLoadingSkeleton } from '@/components/history';

async function HistoryContent({ user }: { user: User | null }) {
  if (!user) {
    return (
      <div className="flex min-h-[60vh] items-center justify-center">
        <div className="text-center">
          <div className="mb-6 flex justify-center">
            <ShieldX className="h-16 w-16 text-red-500" />
          </div>
          <h1 className="mb-4 text-2xl font-bold">Access Denied</h1>
          <p className="text-brand-text-secondary">
            Please sign in to view your scan history.
          </p>
        </div>
      </div>
    );
  }

  try {
    const result = await backendJson<{
      items: Array<{
        scanId: string;
        capturedAt: string;
        imageUrl: string;
        artifactUrl?: string;
        analysisSummary?: {
          overallScore?: number;
          skinType?: string;
          skinAge?: number;
        };
      }>;
      nextCursor?: string;
    }>('/v1/history?limit=10', {
      method: 'GET',
    });

    // Transform backend response to match frontend types
    const scans = result.items.map((item) => ({
      id: item.scanId,
      imageUrl: item.imageUrl,
      artifactUrl: item.artifactUrl,
      capturedAt: item.capturedAt,
      analysisSummary: item.analysisSummary,
    }));

    return (
      <HistoryList
        initialScans={scans}
        initialHasMore={!!result.nextCursor}
        initialCursor={result.nextCursor}
      />
    );
  } catch (error) {
    console.error('Failed to load scan history:', error);
    throw new Error('Failed to load scan history');
  }
}

export default async function HistoryPage() {
  const user = await currentUser();

  return (
    <div className="min-h-screen bg-brand-background p-6">
      <div className="mx-auto max-w-7xl">
        {!!user && (
          <div className="mb-8">
            <h1 className="mb-2 text-3xl font-bold">Scan History</h1>
            <p className="text-brand-text-secondary">
              View and manage your past skin analysis scans
            </p>
          </div>
        )}
        <Suspense fallback={<HistoryLoadingSkeleton />}>
          <HistoryContent user={user} />
        </Suspense>
      </div>
    </div>
  );
}
```

**Key Patterns:**
- Server Component with `async function`
- Clerk auth with `currentUser()`
- Direct backend call with `backendJson<T>()`
- Suspense boundary for loading state
- Error handling with try/catch
- TypeScript generics for type safety
- Tailwind CSS for styling

---

## Example 2: Client API Service

Real pattern from Quantum's client-side API layer:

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
  confidence?: number;
}

interface AnalysisResult {
  scanId: string;
  imageUrl: string;
  results: {
    overallScore: number;
    skinType: string;
    skinAge: number;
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
 * Submit final image for full analysis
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
```

**Key Patterns:**
- Type-safe API functions
- FormData for file uploads
- `/internal/*` proxy routes
- Error handling
- JSDoc comments

---

## Example 3: Camera Capture (Client Component)

Simplified from Quantum's camera component:

```typescript
// apps/frontend/src/components/camera/CameraCapture.tsx
'use client';

import { useState, useCallback, useRef } from 'react';
import { validateFrame } from '@/lib/api/skin-analysis';
import { cn } from '@/lib/utils';

interface CameraCaptureProps {
  onCapture: (image: Blob) => void;
  className?: string;
}

export function CameraCapture({ onCapture, className }: CameraCaptureProps) {
  const [isValidating, setIsValidating] = useState(false);
  const [validationError, setValidationError] = useState<string | null>(null);
  const videoRef = useRef<HTMLVideoElement>(null);

  const captureFrame = useCallback(async () => {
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

    // Validate frame
    setIsValidating(true);
    setValidationError(null);

    try {
      const result = await validateFrame(blob);

      if (result.valid) {
        onCapture(blob);
      } else {
        setValidationError(result.reason || 'Frame validation failed');
      }
    } catch (error) {
      setValidationError('Validation failed');
      console.error('Validation error:', error);
    } finally {
      setIsValidating(false);
    }
  }, [onCapture]);

  return (
    <div className={cn('relative', className)}>
      <video
        ref={videoRef}
        autoPlay
        playsInline
        className="h-full w-full rounded-lg"
      />

      {validationError && (
        <div className="absolute bottom-4 left-4 right-4 rounded-md bg-red-500 p-3 text-white">
          {validationError}
        </div>
      )}

      <button
        onClick={captureFrame}
        disabled={isValidating}
        className={cn(
          'absolute bottom-4 left-1/2 -translate-x-1/2 rounded-full bg-blue-500 px-6 py-3 text-white',
          isValidating && 'cursor-not-allowed opacity-50'
        )}
      >
        {isValidating ? 'Validating...' : 'Capture'}
      </button>
    </div>
  );
}
```

**Key Patterns:**
- 'use client' directive
- useState for local state
- useCallback for event handlers
- useRef for DOM access
- Browser APIs (canvas)
- Error state management
- Tailwind styling with cn()

---

## Example 4: Next.js Route Handler (Proxy)

```typescript
// apps/frontend/src/app/internal/v1/analysis/stream/frame/validate/route.ts
import { NextRequest } from 'next/server';
import { proxyToBackend } from '@/lib/server/proxy';

export async function POST(request: NextRequest) {
  return proxyToBackend(request, '/v1/analysis/stream/frame/validate');
}
```

**Proxy Helper:**

```typescript
// apps/frontend/src/lib/server/proxy.ts
import { NextRequest, NextResponse } from 'next/server';
import { auth } from '@clerk/nextjs/server';

export async function proxyToBackend(request: NextRequest, backendPath: string) {
  const { getToken } = auth();
  const token = await getToken();

  if (!token) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  // Forward request to backend
  const backendUrl = `${process.env.BACKEND_URL}${backendPath}`;

  const response = await fetch(backendUrl, {
    method: request.method,
    headers: {
      Authorization: `Bearer ${token}`,
      // Forward specific headers
      ...(request.headers.get('X-Frame-Seq') && {
        'X-Frame-Seq': request.headers.get('X-Frame-Seq')!,
      }),
    },
    body: request.body,
    duplex: 'half',
  } as RequestInit);

  return new NextResponse(response.body, {
    status: response.status,
    headers: response.headers,
  });
}
```

**Key Patterns:**
- Route handler exports
- proxyToBackend helper
- Clerk token injection
- Header forwarding

---

## Example 5: Loading Skeleton

```typescript
// apps/frontend/src/components/history/HistoryLoadingSkeleton.tsx
import { cn } from '@/lib/utils';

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
  return (
    <div
      className={cn('animate-pulse rounded-md bg-gray-200', className)}
    />
  );
}
```

---

## Example 6: React 19.2 cache() Usage

```typescript
// apps/frontend/src/lib/data/products.ts
import { cache } from 'react';
import { backendJson } from '@/lib/server/backend';

// Deduplicate product fetches within a single render
export const getProduct = cache(async (productId: string) => {
  return await backendJson<Product>(`/v1/products/${productId}`);
});

// Multiple components calling getProduct(id) only fetch once
async function ProductPage({ productId }: { productId: string }) {
  const product = await getProduct(productId);  // Fetch 1

  return (
    <div>
      <ProductHeader productId={productId} />  {/* Cached */}
      <ProductDetails productId={productId} /> {/* Cached */}
    </div>
  );
}

async function ProductHeader({ productId }: { productId: string }) {
  const product = await getProduct(productId);  // Uses cache
  return <h1>{product.name}</h1>;
}
```

---

## Example 7: tailwind-variants Button

```typescript
// apps/frontend/src/components/ui/Button.tsx
import { tv, type VariantProps } from 'tailwind-variants';
import { cn } from '@/lib/utils';

const button = tv({
  base: 'inline-flex items-center justify-center rounded-md font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50',
  variants: {
    variant: {
      primary: 'bg-blue-500 text-white hover:bg-blue-600 focus:ring-blue-500',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
      outline: 'border border-gray-300 bg-transparent hover:bg-gray-100',
      danger: 'bg-red-500 text-white hover:bg-red-600 focus:ring-red-500',
    },
    size: {
      sm: 'h-8 px-3 text-sm',
      md: 'h-10 px-4',
      lg: 'h-12 px-6 text-lg',
    },
  },
  defaultVariants: {
    variant: 'primary',
    size: 'md',
  },
});

type ButtonVariants = VariantProps<typeof button>;

interface ButtonProps extends ButtonVariants, React.ButtonHTMLAttributes<HTMLButtonElement> {
  className?: string;
  children: React.ReactNode;
}

export function Button({
  variant,
  size,
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button className={button({ variant, size, className })} {...props}>
      {children}
    </button>
  );
}

// Usage
<Button variant="primary" size="lg">Submit</Button>
<Button variant="danger" size="sm">Delete</Button>
```

---

## Summary

**Quantum Complete Examples Show:**

1. **Server Components**: Async functions with `backendJson()` and Suspense
2. **Client Components**: 'use client' with hooks and browser APIs
3. **API Layer**: Type-safe services calling `/internal/*` routes
4. **Route Handlers**: Proxy pattern with auth injection
5. **Loading States**: Skeleton matching actual layout
6. **React 19.2**: cache() for deduplication
7. **Styling**: Tailwind v4 + tailwind-variants
8. **TypeScript**: Generics, interfaces, type safety

**See other resource files for detailed pattern explanations.**
