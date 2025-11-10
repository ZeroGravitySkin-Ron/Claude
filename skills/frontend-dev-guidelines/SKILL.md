---
name: frontend-dev-guidelines
description: Frontend development guidelines for Quantum Skincare's Next.js 16 App Router application with React 19.2, Tailwind CSS v4, Clerk authentication, and TypeScript. Covers Server/Client Components, React 19.2 features (useEffectEvent, Activity component, cache signals), data fetching patterns, Tailwind styling, route groups, form validation, and performance optimization. Use when creating pages, components, API routes, styling, or working with frontend code.
---

# Frontend Development Guidelines - Quantum Skincare

## Purpose

Comprehensive guide for Quantum Skincare's Next.js 16 App Router frontend with React 19.2, emphasizing Server Components, Tailwind CSS v4, Clerk authentication, and modern React patterns including useEffectEvent, cache signals, and Activity component.

## When to Use This Skill

- Creating new pages or components
- Implementing Server or Client Components
- Using React 19.2 features (useEffectEvent, Activity, cache signals)
- Data fetching with Server Components or client-side
- Styling with Tailwind CSS v4
- Setting up authentication with Clerk
- Form validation with Zod
- URL state management with nuqs
- Performance optimization
- TypeScript best practices

---

## Quick Start

### New Page Checklist

- [ ] Create in `app/(private)/` or `app/(public)/` route group
- [ ] Default to Server Component (async function)
- [ ] Use `currentUser()` from Clerk for auth
- [ ] Fetch data with `fetch` + `{ cache: 'no-store' }` or `backendJson()`
- [ ] Use Tailwind CSS v4 for styling
- [ ] Wrap async content in `<Suspense>` with fallback
- [ ] Add `loading.tsx` for route-level loading state
- [ ] Use `'use client'` only for interactivity
- [ ] Keep components < 150 lines (refactor at 300+)

### New Component Checklist

- [ ] Server Component by default (no 'use client')
- [ ] Add `'use client'` only if using hooks/events/browser APIs
- [ ] Use Tailwind classes for styling
- [ ] TypeScript props interface with JSDoc
- [ ] Named exports for components, default for pages
- [ ] Co-locate in feature directory (e.g., `components/history/`)
- [ ] Use `cn()` helper from tailwind-merge for conditional classes
- [ ] Consider React 19.2 features: useEffectEvent for stable callbacks, Activity for async loading

---

## React 19.2 New Features

### useEffectEvent (Stable Event Callbacks)

Use for callbacks that should NOT trigger effect re-runs:

```typescript
'use client';

import { useEffect } from 'react';
import { useEffectEvent } from 'react';

export function AnalyticsTracker({ userId, pageUrl }: Props) {
    // ✅ Event function - won't trigger effect re-run when it changes
    const logPageView = useEffectEvent(() => {
        // Can safely access latest userId without adding it to dependencies
        analytics.track('page_view', { userId, pageUrl });
    });

    useEffect(() => {
        logPageView();
    }, [pageUrl]); // Only re-run when pageUrl changes, not userId

    return <div>...</div>;
}
```

**When to use:**
- Event handlers used inside effects
- Callbacks that access latest props/state but shouldn't trigger re-runs
- Logging, analytics, side effects that need fresh data

### Activity Component (Async Loading States)

Built-in loading UI without Suspense wrapper:

```typescript
import { Activity } from 'react';

export default async function DashboardPage() {
    return (
        <div>
            <h1>Dashboard</h1>
            {/* ✅ Activity shows spinner while async content loads */}
            <Activity>
                <AsyncContent />
            </Activity>
        </div>
    );
}

// Alternative to:
<Suspense fallback={<Spinner />}>
    <AsyncContent />
</Suspense>
```

**When to use:**
- Quick loading states without custom fallback
- Prototyping async UI
- Default loading behavior

**When to use Suspense instead:**
- Custom loading UI needed
- Multiple loading states to orchestrate
- Fine-grained control over boundaries

### cache() and cacheSignal (Server-Side Caching)

Memoize expensive server-side operations:

```typescript
import { cache } from 'react';
import 'server-only';

// ✅ Cache expensive database queries per request
export const getUserData = cache(async (userId: string) => {
    const user = await db.users.findUnique({ where: { id: userId } });
    const stats = await db.stats.findMany({ where: { userId } });
    return { user, stats };
});

// Called multiple times in different components, only runs once per request
const data1 = await getUserData('123');
const data2 = await getUserData('123'); // Cached!
```

**cacheSignal (Advanced):**
```typescript
import { cache, cacheSignal } from 'react';

const [getConfig, invalidateConfig] = cacheSignal(async () => {
    return await fetchConfig();
});

// Invalidate cache when needed
invalidateConfig();
```

**When to use:**
- Expensive computations called multiple times per request
- Database queries used across components
- API calls that should be deduplicated

---

## Architecture Overview

### Next.js 16 App Router Structure

```
apps/frontend/src/
├── app/
│   ├── (private)/          # Protected routes (auth required)
│   │   ├── layout.tsx      # Auth check + layout
│   │   ├── admin/          # Admin-only pages (tier check)
│   │   ├── cart/           # Shopping cart
│   │   ├── history/        # Scan history
│   │   ├── order-history/  # Order history
│   │   ├── profile/        # User profile
│   │   ├── shop/           # E-commerce products
│   │   │   └── [productId]/ # Dynamic product pages
│   │   └── skin-analysis/  # Camera + results
│   ├── (public)/           # Public routes
│   │   ├── layout.tsx
│   │   ├── login/
│   │   ├── register/
│   │   ├── forgot-password/
│   │   ├── sso-callback/
│   │   ├── post-auth/      # Post-login redirect
│   │   ├── privacy/
│   │   ├── terms/
│   │   └── cookie-policy/
│   ├── internal/           # API routes (proxy to backend)
│   ├── consent/            # Consent gate (standalone)
│   ├── survey/             # User onboarding survey
│   ├── layout.tsx          # Root layout (Clerk provider)
│   ├── loading.tsx         # Global loading
│   ├── page.tsx            # Landing page
│   └── global.css          # Tailwind base + custom styles
│
├── components/             # Feature-specific components
│   ├── auth/              # Auth forms + flows
│   ├── consent/           # Consent UI
│   ├── history/           # Scan history list
│   ├── landing/           # Landing page sections
│   ├── legal/             # Legal docs rendering
│   ├── navigation/        # Navbar, footer
│   ├── profile/           # Profile sections
│   ├── skin-analysis/     # Camera + results
│   │   ├── camera/        # Camera capture + validation
│   │   │   ├── hooks/     # useAnalysis, useValidGate
│   │   │   └── __tests__/
│   │   ├── hooks/         # Analysis schedulers
│   │   └── results/       # Result cards + visualizations
│   ├── survey/            # Survey form fields
│   └── ui/                # Reusable UI primitives
│
├── lib/
│   ├── api/               # Client-side API functions
│   │   └── fetch.ts       # API client wrapper
│   ├── server/            # Server-only utilities
│   │   └── backend.ts     # backendJson() helper
│   ├── auth/              # Clerk adapter + cookie utils
│   ├── utils/             # Utility functions (cn, etc.)
│   └── validation/        # Client-side Zod validation
│
├── context/                # React Context providers
├── data/                   # Static data (countries, etc.)
├── types/                  # Frontend-specific types
├── hooks/                  # Custom React hooks
└── middleware.ts           # Clerk auth + consent checks
```

### Route Groups

**Purpose:** Share layouts and apply auth logic

- **(private)** - Authenticated routes; layout checks `currentUser()`
- **(public)** - Public routes; no auth required

---

## Core Principles

### 1. Server Components by Default

```typescript
// ✅ Server Component (default) - better performance
export default async function HistoryPage() {
    const user = await currentUser(); // Clerk server-side auth

    const scans = await fetch(`${API_URL}/v1/history`, {
        cache: 'no-store', // User-specific data
        headers: { Authorization: `Bearer ${token}` }
    });

    return <HistoryList scans={scans} />;
}

// ❌ Don't make it client unnecessarily
'use client';
export default function HistoryPage() {
    const [scans, setScans] = useState([]);
    useEffect(() => { /* fetch */ }, []);
    // Worse: larger bundle, slower, no RSC benefits
}
```

**Benefits:**
- Zero JavaScript sent to client for static parts
- Direct backend access (no API route needed)
- Better SEO and initial load time
- Automatic code splitting

### 2. Use 'use client' Only When Needed

**Require Client Component for:**
- React hooks (useState, useEffect, useCallback, useEffectEvent)
- Event handlers (onClick, onChange, onSubmit)
- Browser APIs (window, document, localStorage)
- Client-only libraries (chart libraries, etc.)

```typescript
// ✅ Client Component - needs interactivity
'use client';

import { useState } from 'react';
import { useQueryState } from 'nuqs';

export function HistoryFilters() {
    const [sortBy, setSortBy] = useQueryState('sort', { defaultValue: 'date' });

    return (
        <select value={sortBy} onChange={(e) => setSortBy(e.target.value)}>
            <option value="date">Date</option>
            <option value="score">Score</option>
        </select>
    );
}
```

### 3. Component Size Guidelines

- **< 150 lines**: Ideal size
- **150-300 lines**: Acceptable
- **> 300 lines**: Refactor required

**Refactoring Strategies:**
1. Extract hooks for logic
2. Split into subcomponents
3. Move utils to `lib/utils/`
4. Extract constants/types

### 4. Data Fetching Patterns

**Server Components (Preferred):**
```typescript
import 'server-only';

export default async function ProductPage({ params }: Props) {
    // ✅ Direct fetch in Server Component
    const product = await fetch(`${API_URL}/v1/products/${params.id}`, {
        cache: 'force-cache', // Static product data
    }).then(res => res.json());

    return <ProductDetails product={product} />;
}
```

**With cache() for deduplication:**
```typescript
import { cache } from 'react';
import 'server-only';

const getProduct = cache(async (id: string) => {
    return await fetch(`${API_URL}/v1/products/${id}`).then(r => r.json());
});

export default async function ProductPage({ params }: Props) {
    // Called multiple times, only fetches once
    const product = await getProduct(params.id);
    return <ProductDetails product={product} />;
}
```

**Client Components (Via API Routes):**
```typescript
'use client';

import { apiClient } from '@/lib/api/fetch';

export function CameraCapture() {
    const handleCapture = async (blob: Blob) => {
        // ✅ Calls /internal/v1/analysis which proxies to backend
        const result = await apiClient<StreamFrameData>(
            '/internal/v1/analysis/stream/frame/validate',
            { method: 'POST', body: formData }
        );
    };
}
```

### 5. Tailwind CSS v4 Styling

**Basic Patterns:**
```typescript
import { cn } from '@/lib/utils/cn';
import { clsx } from 'clsx';

export function Button({ variant, className, ...props }: ButtonProps) {
    return (
        <button
            className={cn(
                // Base styles
                'px-4 py-2 rounded-lg font-medium transition-colors',
                // Conditional styles
                variant === 'primary' && 'bg-blue-600 text-white hover:bg-blue-700',
                variant === 'secondary' && 'bg-gray-200 text-gray-900 hover:bg-gray-300',
                // User overrides
                className
            )}
            {...props}
        />
    );
}
```

**Tailwind Variants (Complex Components):**
```typescript
import { tv } from 'tailwind-variants';

const button = tv({
    base: 'px-4 py-2 rounded-lg font-medium transition-colors disabled:opacity-50',
    variants: {
        variant: {
            primary: 'bg-blue-600 text-white hover:bg-blue-700',
            secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
            danger: 'bg-red-600 text-white hover:bg-red-700',
        },
        size: {
            sm: 'text-sm px-3 py-1.5',
            md: 'text-base px-4 py-2',
            lg: 'text-lg px-5 py-3',
        },
    },
    compoundVariants: [
        {
            variant: 'primary',
            size: 'lg',
            class: 'shadow-lg',
        },
    ],
    defaultVariants: {
        variant: 'primary',
        size: 'md',
    },
});

export function Button({ variant, size, className, ...props }: ButtonProps) {
    return <button className={button({ variant, size, className })} {...props} />;
}
```

**Custom Theme (global.css):**
```css
@import "tailwindcss";

@theme {
    --color-brand-background: #f8f9fa;
    --color-brand-text: #1a1a1a;
    --color-brand-text-secondary: #6b7280;
    --color-brand-primary: #3b82f6;
}

/* Use as: bg-brand-background, text-brand-text, etc. */
```

### 6. Authentication with Clerk

**Server Component Auth:**
```typescript
import { currentUser } from '@clerk/nextjs/server';
import { redirect } from 'next/navigation';

export default async function DashboardPage() {
    const user = await currentUser();

    if (!user) {
        redirect('/login');
    }

    // Check tier for admin pages
    if (user.publicMetadata.tier !== 'Admin') {
        redirect('/');
    }

    return <Dashboard user={user} />;
}
```

**Middleware Auth + Consent Check:**
```typescript
// middleware.ts
import { clerkMiddleware } from '@clerk/nextjs/server';

export default clerkMiddleware((auth, req) => {
    const { userId } = auth();

    // Check if private route
    if (req.nextUrl.pathname.startsWith('/(private)')) {
        if (!userId) {
            return redirect('/login');
        }

        // Check consent version
        // Redirect to /consent if outdated
    }
});
```

**Client Component Auth:**
```typescript
'use client';

import { useUser } from '@clerk/nextjs';

export function UserMenu() {
    const { user, isLoaded, isSignedIn } = useUser();

    if (!isLoaded) return <MenuSkeleton />;
    if (!isSignedIn) return <SignInButton />;

    return (
        <div>
            <img src={user.imageUrl} alt={user.fullName} />
            <span>{user.fullName}</span>
        </div>
    );
}
```

### 7. Suspense + Activity for Loading States

**Option 1: Suspense (Custom Fallback):**
```typescript
import { Suspense } from 'react';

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

**Option 2: Activity (React 19.2 - Default Spinner):**
```typescript
import { Activity } from 'react';

export default async function DashboardPage() {
    return (
        <div>
            <h1>Dashboard</h1>
            <Activity>
                <DashboardContent />
            </Activity>
        </div>
    );
}
```

**Route-Level Loading:**
```typescript
// app/(private)/history/loading.tsx
export default function Loading() {
    return <HistoryLoadingSkeleton />;
}
```

### 8. URL State with nuqs

```typescript
'use client';

import { useQueryState, parseAsInteger } from 'nuqs';

export function Pagination() {
    const [page, setPage] = useQueryState('page', parseAsInteger.withDefault(1));
    const [limit] = useQueryState('limit', parseAsInteger.withDefault(10));

    return (
        <div>
            <button onClick={() => setPage(page - 1)} disabled={page === 1}>
                Previous
            </button>
            <span>Page {page}</span>
            <button onClick={() => setPage(page + 1)}>
                Next
            </button>
        </div>
    );
}
```

### 9. Form Validation with Zod

```typescript
'use client';

import { useState } from 'react';
import { z } from 'zod';
import { personalInfoSchema } from '@quantum/shared-validation';

export function ProfileForm() {
    const [errors, setErrors] = useState<Record<string, string[]>>({});

    const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
        e.preventDefault();
        const formData = new FormData(e.currentTarget);

        const data = {
            name: formData.get('name'),
            age: Number(formData.get('age')),
            // ...
        };

        const result = personalInfoSchema.safeParse(data);

        if (!result.success) {
            setErrors(result.error.flatten().fieldErrors);
            return;
        }

        await submitProfile(result.data);
    };

    return (
        <form onSubmit={handleSubmit}>
            <input name="name" />
            {errors.name && <span className="text-red-500">{errors.name[0]}</span>}
            {/* ... */}
        </form>
    );
}
```

---

## Common Imports Cheatsheet

```typescript
// React 19.2
import { Suspense, use, useOptimistic, useFormStatus } from 'react';
import { Activity } from 'react'; // Loading component
import { useEffectEvent } from 'react'; // Stable callbacks
import { cache, cacheSignal } from 'react'; // Server-side caching

// Next.js 16
import type { Metadata } from 'next';
import { redirect, notFound } from 'next/navigation';
import { headers, cookies } from 'next/headers';

// Clerk Auth
import { currentUser } from '@clerk/nextjs/server';  // Server
import { useUser, useAuth } from '@clerk/nextjs';    // Client
import { ClerkProvider } from '@clerk/nextjs';

// Server-only
import 'server-only';
import { backendJson } from '@/lib/server/backend';

// Client-side API
import { apiClient } from '@/lib/api/fetch';

// Styling
import { cn } from '@/lib/utils/cn';
import { tv } from 'tailwind-variants';
import { clsx } from 'clsx';

// URL State
import { useQueryState, parseAsInteger, parseAsString } from 'nuqs';

// Validation
import { z } from 'zod';
import { personalInfoSchema } from '@quantum/shared-validation';

// Shared Types
import type { UserApp, ScanResult, ConsentProfile } from '@quantum/shared-types';

// Icons
import { Camera, History, ShieldX, User } from 'lucide-react';
```

---

## Next.js 16 Devtools MCP

**Usage:** Debug and inspect your Next.js application

```bash
# Install Next.js Devtools MCP
npx @modelcontextprotocol/create-server nextjs-devtools

# Features:
# - Inspect route tree
# - View build info
# - Check bundle sizes
# - Analyze Server/Client component distribution
# - Monitor cache usage
```

**When to use:**
- Debugging route issues
- Optimizing bundle size
- Understanding RSC boundaries
- Analyzing performance

---

## Anti-Patterns

### ❌ Don't Fetch Client-Side When Server-Side Works

```typescript
// BAD: Unnecessary client fetch
'use client';
export default function HistoryPage() {
    const [scans, setScans] = useState([]);
    useEffect(() => { fetch('/api/history').then(/*...*/) }, []);
    return <HistoryList scans={scans} />;
}

// GOOD: Server Component
export default async function HistoryPage() {
    const scans = await backendJson('/v1/history');
    return <HistoryList scans={scans} />;
}
```

### ❌ Don't Add 'use client' Without Reason

```typescript
// BAD
'use client';
export function StaticCard({ title, description }: Props) {
    return <div>{title}</div>; // No interactivity!
}

// GOOD: Server Component
export function StaticCard({ title, description }: Props) {
    return <div>{title}</div>;
}
```

### ❌ Don't Call Backend Directly from Browser

```typescript
// BAD: Exposes backend URL
'use client';
const data = await fetch('http://backend:5000/v1/users/me');

// GOOD: Via Next.js API route under /internal/*
const data = await fetch('/internal/v1/users/me');
```

### ❌ Don't Create Routes Under /api/*

**IMPORTANT: All Next.js API routes MUST go under `/internal/*` for consistency.**

```typescript
// ❌ BAD: Route under /api/*
// File: app/api/quota/route.ts
export async function GET() {
  const response = await fetch(`${backendUrl}/v1/quota/status`);
  return NextResponse.json(response);
}

// ✅ GOOD: Route under /internal/* with caching
// File: app/internal/v1/quota/status/route.ts
export async function GET(request: NextRequest) {
  return proxyToBackend(request, {
    path: '/v1/quota/status',
    cache: {
      revalidate: 60,    // Cache for 60 seconds
      tags: ['quota'],   // Manual invalidation support
    },
  });
}
```

**Why `/internal/*` only:**
- **Consistency**: Single pattern for all API routes
- **Convention**: `/internal/*` mirrors backend versioning (`/v1/*`)
- **Caching**: `proxyToBackend()` supports Next.js cache features
- **Security**: Centralized auth and header forwarding
- **Maintainability**: One pattern to learn and follow

**When you need caching:**
Use the `cache` option in `proxyToBackend()` instead of creating separate `/api/*` routes.

### ❌ Don't Forget cache() for Repeated Queries

```typescript
// BAD: Fetches 3 times
async function Header() {
    const config = await getConfig(); // Fetch 1
}
async function Sidebar() {
    const config = await getConfig(); // Fetch 2
}
async function Footer() {
    const config = await getConfig(); // Fetch 3
}

// GOOD: cache() deduplicates
import { cache } from 'react';
const getConfig = cache(async () => await fetchConfig());
// All 3 components share one fetch!
```

### ❌ Don't Use useEffect for Event Handlers in Effects

```typescript
// BAD: Effect re-runs when logEvent changes
'use client';
export function Tracker({ userId, page }: Props) {
    const logEvent = useCallback(() => {
        analytics.track(userId, page);
    }, [userId, page]);

    useEffect(() => {
        logEvent();
    }, [logEvent]); // Re-runs when userId OR page change
}

// GOOD: useEffectEvent for stable reference
export function Tracker({ userId, page }: Props) {
    const logEvent = useEffectEvent(() => {
        analytics.track(userId, page); // Always latest values
    });

    useEffect(() => {
        logEvent();
    }, [page]); // Only re-runs when page changes
}
```

---

## Navigation Guide

| Need to... | Pattern |
|------------|---------|
| Create a page | Add `page.tsx` in `app/(private)/` or `app/(public)/` |
| Fetch data server-side | Use `fetch` with `cache: 'no-store'` or `backendJson()` |
| Fetch data client-side | Use `apiClient()` from `lib/api/fetch.ts` |
| Add authentication | Use `currentUser()` (server) or `useUser()` (client) |
| Style component | Use Tailwind with `cn()` or `tv()` |
| Validate form | Use Zod from `@quantum/shared-validation` |
| Manage URL state | Use `useQueryState` from nuqs |
| Create API route | Add `route.ts` in `app/internal/*` (NEVER `/api/*`) |
| Add caching to API route | Use `proxyToBackend({ cache: { revalidate, tags } })` |
| Loading state | Use `<Suspense>`, `<Activity>`, or `loading.tsx` |
| Stable callback | Use `useEffectEvent` (React 19.2) |
| Cache expensive query | Use `cache()` wrapper |
| Debug app | Use Next.js Devtools MCP |

---

## Related Skills

- **backend-dev-guidelines** - Backend API patterns
- **route-tester** - Testing authenticated routes

---

**Skill Status**: Updated for Quantum Skincare ✅
**Stack**: Next.js 16, React 19.2, Tailwind v4, Clerk, TypeScript
**React 19.2 Features**: useEffectEvent, Activity, cache, cacheSignal
**Next.js 16 Features**: Devtools MCP, enhanced App Router
