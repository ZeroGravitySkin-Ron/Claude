# Frontend Anti-Patterns

Common mistakes to avoid in Next.js 16 + React 19.2 development.

## Table of Contents

- [Component Patterns](#component-patterns)
- [Data Fetching](#data-fetching)
- [API Routes](#api-routes)
- [Optimization](#optimization)
- [Caching](#caching)

---

## Component Patterns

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

---

## Data Fetching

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

### ❌ Don't Call Backend Directly from Browser

```typescript
// BAD: Exposes backend URL
'use client';
const data = await fetch('http://backend:5000/v1/users/me');

// GOOD: Via Next.js API route under /internal/*
const data = await fetch('/internal/v1/users/me');
```

---

## API Routes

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

---

## Optimization

### ❌ Don't Prematurely Use useMemo/useCallback

**React Compiler handles optimization automatically in most cases.**

```typescript
// ❌ BAD: Premature optimization
'use client';
export function Component({ data }: Props) {
    const sorted = useMemo(() => data.sort(), [data]);
    const handleClick = useCallback(() => console.log('clicked'), []);

    return <button onClick={handleClick}>{sorted[0]}</button>;
}

// ✅ GOOD: Simple code, let React Compiler optimize
export function Component({ data }: Props) {
    const sorted = data.sort();
    const handleClick = () => console.log('clicked');

    return <button onClick={handleClick}>{sorted[0]}</button>;
}

// ✅ GOOD: Only use when actually needed (extremely expensive operation)
export function Component({ data }: Props) {
    const processed = useMemo(() =>
        processMillionsOfRecords(data), [data]
    );

    return <div>{processed}</div>;
}
```

### ❌ Don't Use useCallback for Event Handlers in Effects

**Prefer `useEffectEvent` instead.**

```typescript
// ❌ BAD: Effect re-runs when logEvent changes
'use client';
export function Tracker({ userId, page }: Props) {
    const logEvent = useCallback(() => {
        analytics.track(userId, page);
    }, [userId, page]);

    useEffect(() => {
        logEvent();
    }, [logEvent]); // Re-runs when userId OR page change
}

// ✅ GOOD: useEffectEvent for stable reference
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

## Caching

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
