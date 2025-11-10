# Common Patterns

Frequently used patterns for Quantum's Next.js 16 frontend: forms, authentication, URLs, and common UI components.

---

## Authentication (Clerk)

### Server Component Auth

```typescript
// apps/frontend/src/app/(private)/profile/page.tsx
import { currentUser } from '@clerk/nextjs/server';
import { redirect } from 'next/navigation';

export default async function ProfilePage() {
  const user = await currentUser();

  if (!user) {
    redirect('/login');
  }

  // user properties:
  // - user.id: string (Clerk user ID)
  // - user.emailAddresses: EmailAddress[]
  // - user.firstName: string | null
  // - user.lastName: string | null

  return (
    <div>
      <h1>Welcome, {user.firstName}!</h1>
      <p>{user.emailAddresses[0].emailAddress}</p>
    </div>
  );
}
```

### Client Component Auth

```typescript
'use client';

import { useUser } from '@clerk/nextjs';

export function UserProfile() {
  const { user, isLoaded, isSignedIn } = useUser();

  if (!isLoaded) return <Spinner />;
  if (!isSignedIn) return <SignInPrompt />;

  return (
    <div>
      <p>Email: {user.primaryEmailAddress?.emailAddress}</p>
    </div>
  );
}
```

---

## Forms

### Basic Form Pattern

```typescript
'use client';

import { useState } from 'react';
import { cn } from '@/lib/utils';

export function ContactForm() {
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setIsSubmitting(true);
    setError(null);

    const formData = new FormData(e.currentTarget);
    const data = {
      name: formData.get('name') as string,
      email: formData.get('email') as string,
    };

    try {
      const response = await fetch('/internal/v1/contact', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      });

      if (!response.ok) throw new Error('Failed to submit');

      // Success
      e.currentTarget.reset();
    } catch (err) {
      setError('Failed to submit form');
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label htmlFor="name" className="block text-sm font-medium">
          Name
        </label>
        <input
          type="text"
          id="name"
          name="name"
          required
          className="w-full rounded-md border px-3 py-2"
        />
      </div>

      <div>
        <label htmlFor="email" className="block text-sm font-medium">
          Email
        </label>
        <input
          type="email"
          id="email"
          name="email"
          required
          className="w-full rounded-md border px-3 py-2"
        />
      </div>

      {error && (
        <div className="rounded-md bg-red-50 p-3 text-red-800">{error}</div>
      )}

      <button
        type="submit"
        disabled={isSubmitting}
        className={cn(
          'rounded bg-blue-500 px-4 py-2 text-white',
          isSubmitting && 'cursor-not-allowed opacity-50'
        )}
      >
        {isSubmitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}
```

---

## URL State Management (nuqs)

### Search Params Pattern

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
    <div className="flex gap-4">
      <select value={category} onChange={(e) => setCategory(e.target.value)}>
        <option value="all">All</option>
        <option value="cleanser">Cleanser</option>
        <option value="moisturizer">Moisturizer</option>
      </select>

      <select value={sort} onChange={(e) => setSort(e.target.value)}>
        <option value="newest">Newest</option>
        <option value="price-low">Price: Low to High</option>
        <option value="price-high">Price: High to Low</option>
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

## File Upload (Camera/Image)

### FormData Upload Pattern

```typescript
'use client';

import { useState } from 'react';
import { validateFrame } from '@/lib/api/skin-analysis';

export function ImageUpload() {
  const [isUploading, setIsUploading] = useState(false);

  const handleFileSelect = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    setIsUploading(true);
    try {
      // Validate first
      const validation = await validateFrame(file);

      if (!validation.valid) {
        alert(`Invalid image: ${validation.reason}`);
        return;
      }

      // Upload validated image
      const formData = new FormData();
      formData.append('image', file);

      const response = await fetch('/internal/v1/analysis', {
        method: 'POST',
        body: formData, // Don't set Content-Type, browser handles it
      });

      const result = await response.json();
      console.log('Analysis result:', result);
    } finally {
      setIsUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={handleFileSelect}
        disabled={isUploading}
      />
      {isUploading && <p>Uploading...</p>}
    </div>
  );
}
```

---

## Modal/Dialog Pattern

### Tailwind Modal

```typescript
'use client';

import { useState } from 'react';
import { X } from 'lucide-react';

interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  title: string;
  children: React.ReactNode;
}

export function Modal({ isOpen, onClose, title, children }: ModalProps) {
  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center">
      {/* Backdrop */}
      <div
        className="absolute inset-0 bg-black/50"
        onClick={onClose}
      />

      {/* Modal */}
      <div className="relative z-10 w-full max-w-md rounded-lg bg-white p-6">
        <div className="mb-4 flex items-center justify-between">
          <h2 className="text-xl font-bold">{title}</h2>
          <button onClick={onClose} className="text-gray-500 hover:text-gray-700">
            <X className="h-6 w-6" />
          </button>
        </div>

        <div>{children}</div>
      </div>
    </div>
  );
}

// Usage
export function Example() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Open Modal</button>
      <Modal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="Confirm Action"
      >
        <p>Are you sure?</p>
        <div className="mt-4 flex gap-2">
          <button onClick={() => setIsOpen(false)}>Cancel</button>
          <button onClick={() => { /* confirm */ }}>Confirm</button>
        </div>
      </Modal>
    </>
  );
}
```

---

## Toast Notifications

### Pattern

```typescript
'use client';

// Use a lightweight toast library or build custom
import toast from 'react-hot-toast';

export function useToast() {
  return {
    success: (message: string) => toast.success(message),
    error: (message: string) => toast.error(message),
    info: (message: string) => toast(message),
  };
}

// Usage in component
export function Example() {
  const { success, error } = useToast();

  const handleAction = async () => {
    try {
      await fetch('/internal/v1/action', { method: 'POST' });
      success('Action completed!');
    } catch (err) {
      error('Action failed!');
    }
  };

  return <button onClick={handleAction}>Do Action</button>;
}
```

---

## Pagination Pattern

### URL-Based Pagination

```typescript
'use client';

import { useQueryState } from 'nuqs';

export function PaginatedList({ items }: { items: Item[] }) {
  const [page, setPage] = useQueryState('page', {
    defaultValue: '1',
    parse: (value) => value,
  });

  const currentPage = parseInt(page);
  const itemsPerPage = 10;
  const startIndex = (currentPage - 1) * itemsPerPage;
  const endIndex = startIndex + itemsPerPage;
  const currentItems = items.slice(startIndex, endIndex);
  const totalPages = Math.ceil(items.length / itemsPerPage);

  return (
    <div>
      <div className="space-y-4">
        {currentItems.map(item => (
          <div key={item.id}>{item.name}</div>
        ))}
      </div>

      <div className="mt-4 flex gap-2">
        <button
          onClick={() => setPage(String(currentPage - 1))}
          disabled={currentPage === 1}
        >
          Previous
        </button>

        <span>Page {currentPage} of {totalPages}</span>

        <button
          onClick={() => setPage(String(currentPage + 1))}
          disabled={currentPage === totalPages}
        >
          Next
        </button>
      </div>
    </div>
  );
}
```

---

## Summary

**Quantum Common Patterns:**

1. **Auth**: `currentUser()` (Server), `useUser()` (Client)
2. **Forms**: Native FormData + Tailwind styling
3. **URL State**: nuqs for shareable state
4. **File Upload**: FormData + validation
5. **Modals**: Tailwind + portal pattern
6. **Toasts**: react-hot-toast or custom
7. **Pagination**: URL-based with nuqs

**See Also:**
- [component-patterns.md](component-patterns.md) - Component structure
- [data-fetching.md](data-fetching.md) - API calls
- [routing-guide.md](routing-guide.md) - URL patterns
