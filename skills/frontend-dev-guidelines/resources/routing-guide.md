# Routing Guide

Next.js 16 App Router implementation with file-based routing, route groups, and Server Components.

---

## Next.js 16 App Router Overview

**Key Features:**
- File-system based routing (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`)
- Route groups for auth separation: `(private)` and `(public)`
- Server Components by default
- Nested layouts and streaming
- Automatic code splitting

---

## File-Based Routing

### Basic Routes

```
app/
├── page.tsx                  # / (root)
├── about/
│   └── page.tsx              # /about
├── blog/
│   └── page.tsx              # /blog
└── contact/
    └── page.tsx              # /contact
```

### Dynamic Routes

```
app/
├── shop/
│   ├── page.tsx              # /shop
│   └── [productId]/
│       └── page.tsx          # /shop/:productId
└── users/
    └── [userId]/
        └── page.tsx          # /users/:userId
```

**Accessing params:**

```typescript
// app/shop/[productId]/page.tsx
export default async function ProductPage({
  params,
}: {
  params: { productId: string };
}) {
  const product = await backendJson(`/v1/products/${params.productId}`);
  return <ProductDetails product={product} />;
}
```

---

## Route Groups

### (private) - Protected Routes

```
app/(private)/
├── layout.tsx                # Auth check + protected layout
├── admin/
│   └── page.tsx              # /admin
├── cart/
│   └── page.tsx              # /cart
├── history/
│   └── page.tsx              # /history
├── profile/
│   └── page.tsx              # /profile
└── shop/
    ├── page.tsx              # /shop
    └── [productId]/
        └── page.tsx          # /shop/:productId
```

**Protected Layout:**

```typescript
// app/(private)/layout.tsx
import { currentUser } from '@clerk/nextjs/server';
import { redirect } from 'next/navigation';

export default async function PrivateLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await currentUser();

  if (!user) {
    redirect('/login');
  }

  return (
    <div>
      <Navbar user={user} />
      <main>{children}</main>
    </div>
  );
}
```

### (public) - Public Routes

```
app/(public)/
├── layout.tsx                # Public layout (no auth)
├── login/
│   └── page.tsx              # /login
├── register/
│   └── page.tsx              # /register
├── privacy/
│   └── page.tsx              # /privacy
└── terms/
    └── page.tsx              # /terms
```

**Public Layout:**

```typescript
// app/(public)/layout.tsx
export default function PublicLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <PublicNav />
      <main>{children}</main>
    </div>
  );
}
```

---

## Special Files

### page.tsx - Route Component

```typescript
// app/(private)/history/page.tsx
import { Suspense } from 'react';
import { currentUser } from '@clerk/nextjs/server';
import { backendJson } from '@/lib/server/backend';
import { HistoryList } from '@/components/history/HistoryList';
import { HistoryLoadingSkeleton } from '@/components/history';

async function HistoryContent() {
  const user = await currentUser();
  if (!user) return <AccessDenied />;

  const history = await backendJson('/v1/history');
  return <HistoryList data={history.items} />;
}

export default async function HistoryPage() {
  return (
    <div className="min-h-screen bg-brand-background p-6">
      <h1 className="mb-4 text-3xl font-bold">Scan History</h1>
      <Suspense fallback={<HistoryLoadingSkeleton />}>
        <HistoryContent />
      </Suspense>
    </div>
  );
}
```

### layout.tsx - Shared Layout

```typescript
// app/(private)/layout.tsx
import { Navbar } from '@/components/navigation/Navbar';

export default function PrivateLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <Navbar />
      <main className="container mx-auto p-4">{children}</main>
    </div>
  );
}
```

### loading.tsx - Loading State

```typescript
// app/(private)/history/loading.tsx
import { HistoryLoadingSkeleton } from '@/components/history';

export default function HistoryLoading() {
  return <HistoryLoadingSkeleton />;
}
```

### error.tsx - Error Boundary

```typescript
// app/(private)/history/error.tsx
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

### not-found.tsx - 404 Page

```typescript
// app/not-found.tsx
import Link from 'next/link';

export default function NotFound() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center">
      <h2 className="text-2xl font-bold">404 - Page Not Found</h2>
      <Link href="/" className="mt-4 text-blue-500 hover:underline">
        Return Home
      </Link>
    </div>
  );
}
```

---

## Navigation

### Link Component

```typescript
import Link from 'next/link';

export function Navbar() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/shop">Shop</Link>
      <Link href="/history">History</Link>
      <Link href="/profile">Profile</Link>
    </nav>
  );
}
```

### Programmatic Navigation

```typescript
'use client';

import { useRouter } from 'next/navigation';

export function SubmitButton() {
  const router = useRouter();

  const handleSubmit = async () => {
    // ... submit logic
    router.push('/success');
  };

  return <button onClick={handleSubmit}>Submit</button>;
}
```

### useSearchParams (URL State)

```typescript
'use client';

import { useSearchParams } from 'next/navigation';

export function ProductFilter() {
  const searchParams = useSearchParams();
  const category = searchParams.get('category') || 'all';

  return <div>Current category: {category}</div>;
}
```

---

## Metadata (SEO)

### Static Metadata

```typescript
// app/(private)/history/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Scan History | Quantum Skincare',
  description: 'View your past skin analysis scans',
};

export default async function HistoryPage() {
  return <div>...</div>;
}
```

### Dynamic Metadata

```typescript
// app/shop/[productId]/page.tsx
import type { Metadata } from 'next';
import { backendJson } from '@/lib/server/backend';

export async function generateMetadata({
  params,
}: {
  params: { productId: string };
}): Promise<Metadata> {
  const product = await backendJson(`/v1/products/${params.productId}`);

  return {
    title: `${product.name} | Quantum Skincare`,
    description: product.description,
  };
}

export default async function ProductPage() {
  return <div>...</div>;
}
```

---

## Middleware (Auth Check)

```typescript
// middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isProtectedRoute = createRouteMatcher([
  '/admin(.*)',
  '/cart(.*)',
  '/history(.*)',
  '/profile(.*)',
  '/shop(.*)',
  '/skin-analysis(.*)',
]);

export default clerkMiddleware(async (auth, req) => {
  if (isProtectedRoute(req)) {
    await auth.protect();
  }
});

export const config = {
  matcher: ['/((?!.*\\..*|_next).*)', '/', '/(api|trpc)(.*)'],
};
```

---

## Parallel Routes (Advanced)

```
app/
└── dashboard/
    ├── @stats/
    │   └── page.tsx
    ├── @charts/
    │   └── page.tsx
    └── layout.tsx
```

```typescript
// app/dashboard/layout.tsx
export default function DashboardLayout({
  stats,
  charts,
}: {
  stats: React.ReactNode;
  charts: React.ReactNode;
}) {
  return (
    <div>
      <div>{stats}</div>
      <div>{charts}</div>
    </div>
  );
}
```

---

## Intercepting Routes (Advanced)

```
app/
└── shop/
    ├── page.tsx
    ├── [productId]/
    │   └── page.tsx
    └── (.)product/
        └── [productId]/
            └── page.tsx        # Modal view
```

**Use case**: Opening product modal without full page navigation.

---

## Route Handlers (API Routes)

### Basic Route Handler

```typescript
// app/internal/v1/analysis/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { proxyToBackend } from '@/lib/server/proxy';

export async function POST(request: NextRequest) {
  return proxyToBackend(request, '/v1/analysis');
}
```

### Dynamic Route Handler

```typescript
// app/internal/v1/products/[productId]/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(
  request: NextRequest,
  { params }: { params: { productId: string } }
) {
  const product = await fetchProduct(params.productId);
  return NextResponse.json(product);
}
```

---

## Complete Page Example

```typescript
// app/(private)/shop/[productId]/page.tsx
import { Suspense } from 'react';
import { notFound } from 'next/navigation';
import type { Metadata } from 'next';
import { backendJson } from '@/lib/server/backend';
import { ProductDetails } from '@/components/shop/ProductDetails';
import { ProductSkeleton } from '@/components/shop/ProductSkeleton';

// Dynamic metadata
export async function generateMetadata({
  params,
}: {
  params: { productId: string };
}): Promise<Metadata> {
  try {
    const product = await backendJson(`/v1/products/${params.productId}`);
    return {
      title: `${product.name} | Quantum Skincare`,
      description: product.description,
    };
  } catch {
    return {
      title: 'Product Not Found',
    };
  }
}

// Server Component with data fetching
async function ProductContent({ productId }: { productId: string }) {
  try {
    const product = await backendJson(`/v1/products/${productId}`, {
      cache: 'force-cache',
      next: { revalidate: 3600 }, // Revalidate every hour
    });

    return <ProductDetails product={product} />;
  } catch (error) {
    notFound();
  }
}

// Page component
export default async function ProductPage({
  params,
}: {
  params: { productId: string };
}) {
  return (
    <div className="container mx-auto p-6">
      <Suspense fallback={<ProductSkeleton />}>
        <ProductContent productId={params.productId} />
      </Suspense>
    </div>
  );
}
```

---

## Summary

**Next.js 16 App Router Checklist:**

1. **File-based routing**: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`
2. **Route groups**: `(private)` for auth, `(public)` for public pages
3. **Server Components**: Default for pages, use `'use client'` only when needed
4. **Dynamic routes**: `[param]/page.tsx` for URL parameters
5. **Navigation**: `<Link>` for client navigation, `router.push()` for programmatic
6. **Metadata**: `metadata` object or `generateMetadata()` function for SEO
7. **Middleware**: Clerk auth protection for protected routes
8. **Loading states**: `loading.tsx` or Suspense boundaries
9. **Error handling**: `error.tsx` for error boundaries

**See Also:**
- [component-patterns.md](component-patterns.md) - Server/Client Component patterns
- [data-fetching.md](data-fetching.md) - Data fetching in Server Components
- [file-organization.md](file-organization.md) - App Router directory structure
- [complete-examples.md](complete-examples.md) - Full routing examples
