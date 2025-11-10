# File Organization

File and directory structure for Quantum's Next.js 16 App Router with React 19.2, emphasizing Server Components, route groups, and clear separation between features and reusable UI.

---

## Next.js 16 App Router Structure

### Directory Overview

```
apps/frontend/src/
├── app/                       # Next.js App Router
│   ├── (private)/             # Protected routes (auth required)
│   ├── (public)/              # Public routes (no auth)
│   ├── internal/              # Next.js API routes (proxy to backend)
│   ├── layout.tsx             # Root layout
│   ├── page.tsx               # Landing page (/)
│   └── global.css             # Global styles
├── components/                # Reusable UI components
│   ├── auth/                  # Auth-related components
│   ├── camera/                # Camera components
│   ├── history/               # History components
│   ├── navigation/            # Navbar, etc.
│   └── ui/                    # UI primitives
├── lib/                       # Utilities and services
│   ├── api/                   # Client-side API calls
│   ├── auth/                  # Clerk utilities
│   ├── server/                # Server-only utilities
│   └── validation/            # Client validation
├── context/                   # React Context providers
├── data/                      # Static data
└── types/                     # Frontend-specific types
```

---

## Route Groups: (private) vs (public)

### (private) Routes - Auth Required

```
app/(private)/
├── layout.tsx                 # Auth check + protected layout
├── admin/                     # Admin-only pages
│   └── page.tsx
├── cart/                      # Shopping cart
│   └── page.tsx
├── history/                   # Scan history
│   ├── page.tsx
│   ├── loading.tsx
│   └── error.tsx
├── order-history/             # Order history
│   └── page.tsx
├── profile/                   # User profile
│   └── page.tsx
├── shop/                      # E-commerce
│   ├── page.tsx
│   └── [productId]/
│       └── page.tsx
└── skin-analysis/             # Camera + results
    └── page.tsx
```

**Key Points:**
- Wrapped by `(private)/layout.tsx` which checks auth
- Requires Clerk session
- Redirects to `/login` if not authenticated
- Server Components can use `currentUser()`

### (public) Routes - No Auth

```
app/(public)/
├── layout.tsx                 # Public layout (no auth check)
├── login/
│   └── page.tsx
├── register/
│   └── page.tsx
├── forgot-password/
│   └── page.tsx
├── sso-callback/
│   └── page.tsx
├── privacy/
│   └── page.tsx
├── terms/
│   └── page.tsx
└── cookie-policy/
    └── page.tsx
```

**Key Points:**
- No authentication required
- Accessible without login
- Can redirect authenticated users (e.g., login → dashboard)

---

## components/ Organization

### Principle: Feature-Based Grouping

**Organize by feature, not by component type**

```
components/
├── auth/                      # Authentication components
│   ├── LoginForm.tsx
│   ├── RegisterForm.tsx
│   └── ForgotPasswordForm.tsx
├── camera/                    # Camera and image capture
│   ├── CameraStream.tsx
│   ├── CameraControls.tsx
│   └── hooks/
│       └── useCamera.ts
├── consent/                   # Consent UI
│   ├── ConsentForm.tsx
│   └── ConsentModal.tsx
├── history/                   # Scan history
│   ├── HistoryList.tsx
│   ├── HistoryCard.tsx
│   └── HistoryLoadingSkeleton.tsx
├── landing/                   # Landing page sections
│   ├── Hero.tsx
│   ├── Features.tsx
│   └── Testimonials.tsx
├── navigation/                # Navigation components
│   └── Navbar.tsx
├── profile/                   # Profile sections
│   ├── ProfileForm.tsx
│   └── ProfileHeader.tsx
├── skin-analysis/             # Analysis UI
│   ├── camera/
│   │   ├── CameraCapture.tsx
│   │   ├── ValidationIndicator.tsx
│   │   └── hooks/
│   │       ├── useAnalysis.ts
│   │       └── useValidation.ts
│   └── results/
│       ├── ResultsCard.tsx
│       ├── SkinScoreChart.tsx
│       └── RecommendationsPanel.tsx
├── survey/                    # Survey form
│   ├── SurveyForm.tsx
│   └── SurveyQuestion.tsx
└── ui/                        # Reusable UI primitives
    ├── Button.tsx
    ├── Card.tsx
    ├── Input.tsx
    └── Modal.tsx
```

### When to Create New Component Directory

**Create new feature directory when:**
- 3+ related components
- Has feature-specific logic
- Will grow over time
- Shared state/context

**Add to ui/ when:**
- Generic, reusable component
- No domain logic
- Used across 3+ features
- Pure presentation

---

## lib/ Organization

### lib/api/ - Client-Side API Services

```
lib/api/
├── skin-analysis.ts           # Skin analysis endpoints
├── users.ts                   # User endpoints
└── products.ts                # Product endpoints
```

**Pattern:**
```typescript
// lib/api/skin-analysis.ts
/**
 * Client-side API service for skin analysis
 * All endpoints call /internal/* proxy routes
 */

export async function validateFrame(imageBlob: Blob) {
  const formData = new FormData();
  formData.append('image', imageBlob);

  const response = await fetch('/internal/v1/analysis/stream/frame/validate', {
    method: 'POST',
    body: formData,
  });

  return response.json();
}
```

### lib/server/ - Server-Only Utilities

```
lib/server/
├── backend.ts                 # backendJson() helper
└── proxy.ts                   # proxyToBackend() helper
```

**CRITICAL**: Server-only code must never be imported by Client Components!

### lib/auth/ - Clerk Utilities

```
lib/auth/
├── clerk.ts                   # Clerk adapter
└── cookies.ts                 # Cookie utilities
```

---

## File Naming Conventions

### Components

**Pattern**: PascalCase with `.tsx` extension

```
CameraCapture.tsx
HistoryList.tsx
ProfileForm.tsx
```

### Hooks

**Pattern**: camelCase with `use` prefix, `.ts` extension

```
useCamera.ts
useAnalysis.ts
useValidation.ts
```

### API Services

**Pattern**: kebab-case, `.ts` extension

```
skin-analysis.ts
user-profile.ts
treatment-selection.ts
```

### Pages (App Router)

**Pattern**: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`

```
app/(private)/history/
  page.tsx                     # Main page component
  loading.tsx                  # Loading skeleton
  error.tsx                    # Error boundary
```

---

## Import Aliases

### Available Aliases

From `tsconfig.json`:

| Alias | Resolves To | Use For |
|-------|-------------|---------|
| `@/` | `src/` | Absolute imports from src root |

### Usage Examples

```typescript
// ✅ PREFERRED - Use @/ for absolute imports
import { backendJson } from '@/lib/server/backend';
import { validateFrame } from '@/lib/api/skin-analysis';
import { CameraCapture } from '@/components/camera/CameraCapture';
import { useAnalysis } from '@/components/skin-analysis/camera/hooks/useAnalysis';

// ❌ AVOID - Relative paths from deep nesting
import { backendJson } from '../../../lib/server/backend';
import { CameraCapture } from '../../components/camera/CameraCapture';
```

**Rule**: Always use `@/` for imports outside current directory.

---

## Page File Structure (App Router)

### Basic Page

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
  return <HistoryList data={history} />;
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

### With Loading State

```typescript
// app/(private)/history/loading.tsx
export default function HistoryLoading() {
  return <HistoryLoadingSkeleton />;
}
```

### With Error Boundary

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
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

---

## Import Organization

### Import Order (Recommended)

```typescript
// 1. React and Next.js
import { Suspense } from 'react';
import { currentUser } from '@clerk/nextjs/server';

// 2. Third-party libraries (alphabetical)
import { clsx } from 'clsx';
import { tv } from 'tailwind-variants';

// 3. Absolute imports (@/)
import { backendJson } from '@/lib/server/backend';
import { validateFrame } from '@/lib/api/skin-analysis';
import { CameraCapture } from '@/components/camera/CameraCapture';
import { useAnalysis } from '@/components/skin-analysis/camera/hooks/useAnalysis';

// 4. Type imports
import type { User } from '@clerk/nextjs/server';
import type { ScanHistory } from '@quantum/shared-types';

// 5. Relative imports (same directory)
import { HistoryCard } from './HistoryCard';
import { HistoryFilters } from './HistoryFilters';
```

---

## Next.js API Routes (Proxy Layer)

### internal/ Directory

```
app/internal/
└── v1/
    ├── analysis/
    │   ├── route.ts
    │   └── stream/
    │       └── frame/
    │           └── validate/
    │               └── route.ts
    ├── history/
    │   └── route.ts
    └── users/
        └── me/
            └── route.ts
```

### Route Handler Pattern

```typescript
// app/internal/v1/analysis/stream/frame/validate/route.ts
import { proxyToBackend } from '@/lib/server/proxy';

export async function POST(request: Request) {
  return proxyToBackend(request, '/v1/analysis/stream/frame/validate');
}
```

**Purpose**: Proxy client requests to backend with auth injection.

---

## Directory Structure Visualization

```
apps/frontend/src/
├── app/                               # Next.js App Router
│   ├── (private)/                     # Protected routes
│   │   ├── layout.tsx                 # Auth check + layout
│   │   ├── admin/
│   │   ├── cart/
│   │   ├── history/
│   │   │   ├── page.tsx
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── order-history/
│   │   ├── profile/
│   │   ├── shop/
│   │   │   ├── page.tsx
│   │   │   └── [productId]/
│   │   │       └── page.tsx
│   │   └── skin-analysis/
│   │
│   ├── (public)/                      # Public routes
│   │   ├── layout.tsx
│   │   ├── login/
│   │   ├── register/
│   │   ├── forgot-password/
│   │   ├── privacy/
│   │   ├── terms/
│   │   └── cookie-policy/
│   │
│   ├── internal/                      # Next.js API routes (proxy)
│   │   └── v1/
│   │       ├── analysis/
│   │       ├── history/
│   │       └── users/
│   │
│   ├── consent/                       # Consent gate (standalone)
│   ├── survey/                        # Survey (standalone)
│   ├── layout.tsx                     # Root layout
│   ├── page.tsx                       # Landing page
│   └── global.css
│
├── components/                        # Feature components
│   ├── auth/
│   ├── camera/
│   ├── consent/
│   ├── history/
│   ├── landing/
│   ├── navigation/
│   ├── profile/
│   ├── skin-analysis/
│   │   ├── camera/
│   │   │   ├── hooks/
│   │   │   └── __tests__/
│   │   └── results/
│   ├── survey/
│   └── ui/
│
├── lib/                               # Utilities
│   ├── api/                           # Client API services
│   │   ├── skin-analysis.ts
│   │   ├── users.ts
│   │   └── products.ts
│   ├── auth/                          # Clerk utilities
│   ├── server/                        # Server-only utilities
│   │   ├── backend.ts
│   │   └── proxy.ts
│   └── validation/                    # Client validation
│
├── context/                           # React Context
├── data/                              # Static data
├── types/                             # Frontend types
└── middleware.ts                      # Next.js middleware (auth)
```

---

## Summary

**Quantum File Organization Principles:**

1. **App Router**: Route groups for auth separation `(private)` vs `(public)`
2. **Components**: Feature-based grouping (auth/, camera/, history/)
3. **lib/**: Separated by context (api/ for client, server/ for server-only)
4. **Import Aliases**: Use `@/` for all absolute imports
5. **Naming**: PascalCase components, camelCase hooks, kebab-case API services
6. **Page Files**: `page.tsx`, `loading.tsx`, `error.tsx` per route
7. **Proxy Layer**: `/internal/*` routes proxy client → backend

**See Also:**
- [component-patterns.md](component-patterns.md) - Component structure
- [data-fetching.md](data-fetching.md) - API service patterns
- [routing-guide.md](routing-guide.md) - App Router details
- [complete-examples.md](complete-examples.md) - Full examples
