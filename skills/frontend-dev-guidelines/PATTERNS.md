# Frontend Development Patterns

Detailed examples and patterns for Next.js 16 + React 19.2 development.

## Table of Contents

- [Data Fetching Patterns](#data-fetching-patterns)
- [Styling Patterns](#styling-patterns)
- [Authentication Patterns](#authentication-patterns)
- [Loading State Patterns](#loading-state-patterns)
- [Form Validation Patterns](#form-validation-patterns)
- [URL State Patterns](#url-state-patterns)

---

## Data Fetching Patterns

### Server Components (Preferred)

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

### With cache() for Deduplication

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

### Client Components (Via API Routes)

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

---

## Styling Patterns

### Basic cn() Pattern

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

### Tailwind Variants (Complex Components)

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

### Custom Theme (global.css)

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

---

## Authentication Patterns

### Server Component Auth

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

### Middleware Auth + Consent Check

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

### Client Component Auth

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

---

## Loading State Patterns

### Suspense (Custom Fallback)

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

### Activity (React 19.2 - Default Spinner)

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

### Route-Level Loading

```typescript
// app/(private)/history/loading.tsx
export default function Loading() {
    return <HistoryLoadingSkeleton />;
}
```

---

## Form Validation Patterns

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

## URL State Patterns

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
