# Intercepting Routes

## Overview

Intercepting routes let you load a route from another part of your application **within the current layout** during client-side navigation, while still rendering the full page on direct URL access or hard refresh. The classic use case is the **Instagram-like photo modal**.

---

## Convention

Intercepting routes use a special folder naming convention with dots in parentheses:

| Convention | Matches | Description |
|---|---|---|
| `(.)` | Same level | Intercepts a sibling route segment |
| `(..)` | One level up | Intercepts a parent route segment |
| `(..)(..)` | Two levels up | Intercepts a grandparent segment |
| `(...)` | Root (`app/`) | Intercepts from the root of the app |

> [!warning] Segment-Based, Not File System
> The `(..)` convention is based on **route segments**, not the file system. A route segment is a folder that maps to a URL part. Route groups `(group)` and slots `@slot` don't count as segments.

---

## How It Works

```
Client Navigation (Link click):
  User clicks photo → intercepts route → shows modal overlay

Direct URL / Refresh:
  User visits /photo/123 directly → renders full photo page
```

- **Soft navigation** (clicking `<Link>`): The intercepting route renders in the current context (e.g., a modal)
- **Hard navigation** (direct URL, refresh): The original route renders as a full page

---

## `(.)` — Same Level Interception

Intercept a sibling route at the same segment level.

```
app/
├── feed/
│   ├── page.tsx                     → /feed
│   └── (.)photo/[id]/
│       └── page.tsx                 ← intercepts /feed/photo/:id
└── feed/photo/[id]/
    └── page.tsx                     → /feed/photo/:id (full page)
```

Wait — this example is slightly off. Let me show the correct pattern. If both the interceptor and the target are at the same routing level:

```
app/
├── feed/
│   ├── page.tsx
│   ├── (.)photo/[id]/
│   │   └── page.tsx              ← intercepts /feed/photo/:id (modal)
│   └── photo/[id]/
│       └── page.tsx              → /feed/photo/:id (full page)
```

```tsx
// app/feed/(.)photo/[id]/page.tsx — intercepted view (modal)
export default async function InterceptedPhoto({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const photo = await getPhoto(id);

  return (
    <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-4 max-w-2xl">
        <img src={photo.url} alt={photo.title} className="rounded" />
        <p className="mt-2">{photo.title}</p>
      </div>
    </div>
  );
}
```

```tsx
// app/feed/photo/[id]/page.tsx — full page view (on refresh/direct)
export default async function PhotoPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const photo = await getPhoto(id);

  return (
    <main className="max-w-4xl mx-auto p-8">
      <img src={photo.url} alt={photo.title} className="w-full rounded" />
      <h1 className="text-3xl font-bold mt-4">{photo.title}</h1>
      <p className="mt-2 text-gray-600">{photo.description}</p>
      <p className="mt-4">By {photo.author}</p>
    </main>
  );
}
```

---

## `(..)` — One Level Up

Intercept a route one segment above.

```
app/
├── gallery/
│   ├── page.tsx                   → /gallery (shows grid of photos)
│   └── (..)photo/[id]/
│       └── page.tsx               ← intercepts /photo/:id from /gallery
└── photo/[id]/
    └── page.tsx                   → /photo/:id (full page)
```

When on `/gallery` and clicking a link to `/photo/123`, the intercepting route renders **within the gallery context** instead of navigating away.

---

## `(...)` — Root Level Interception

Intercept from the app root, regardless of how deep you are.

```
app/
├── page.tsx
├── photo/[id]/
│   └── page.tsx                   → /photo/:id (full page)
└── @modal/
    └── (...)photo/[id]/
        └── page.tsx               ← intercepts /photo/:id from root
```

This is the most common pattern — combined with a parallel `@modal` slot.

---

## Full Instagram-Like Modal Example

This is the complete pattern combining **intercepting routes** + **parallel routes**:

### File Structure

```
app/
├── layout.tsx                      ← renders children + modal slot
├── page.tsx                        ← home page with photo grid
├── photo/[id]/
│   └── page.tsx                    ← full photo page (direct URL)
├── @modal/
│   ├── default.tsx                 ← returns null (no modal by default)
│   └── (...)photo/[id]/
│       └── page.tsx                ← intercepted modal view
```

### Root Layout

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
  modal,
}: {
  children: React.ReactNode;
  modal: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        {modal}
      </body>
    </html>
  );
}
```

### Home Page (Photo Grid)

```tsx
// app/page.tsx
import Link from 'next/link';

const photos = [
  { id: '1', url: '/img/1.jpg', title: 'Sunset' },
  { id: '2', url: '/img/2.jpg', title: 'Mountains' },
  { id: '3', url: '/img/3.jpg', title: 'Ocean' },
];

export default function HomePage() {
  return (
    <main className="p-8">
      <h1 className="text-3xl font-bold mb-6">Photo Gallery</h1>
      <div className="grid grid-cols-3 gap-4">
        {photos.map((photo) => (
          <Link key={photo.id} href={`/photo/${photo.id}`}>
            <img
              src={photo.url}
              alt={photo.title}
              className="rounded hover:opacity-80 transition"
            />
          </Link>
        ))}
      </div>
    </main>
  );
}
```

### Modal Slot Default

```tsx
// app/@modal/default.tsx
export default function Default() {
  return null;
}
```

### Intercepted Modal View

```tsx
// app/@modal/(...)photo/[id]/page.tsx
'use client';

import { useRouter } from 'next/navigation';

export default function PhotoModal({
  params,
}: {
  params: { id: string };
}) {
  const router = useRouter();

  return (
    <div
      className="fixed inset-0 bg-black/70 flex items-center justify-center z-50"
      onClick={() => router.back()}
    >
      <div
        className="bg-white rounded-xl p-4 max-w-lg"
        onClick={(e) => e.stopPropagation()}
      >
        <img
          src={`/img/${params.id}.jpg`}
          alt="Photo"
          className="rounded-lg w-full"
        />
        <div className="mt-4 flex justify-between items-center">
          <h2 className="text-xl font-semibold">Photo {params.id}</h2>
          <button
            onClick={() => router.back()}
            className="text-gray-500 hover:text-gray-800"
          >
            ✕ Close
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Full Page View (Direct URL)

```tsx
// app/photo/[id]/page.tsx
import Link from 'next/link';

export default async function PhotoPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return (
    <main className="max-w-4xl mx-auto p-8">
      <Link href="/" className="text-blue-500 hover:underline">
        ← Back to Gallery
      </Link>
      <img
        src={`/img/${id}.jpg`}
        alt={`Photo ${id}`}
        className="w-full rounded-xl mt-4"
      />
      <h1 className="text-3xl font-bold mt-6">Photo {id}</h1>
      <p className="mt-2 text-gray-600">
        Full page view with all photo details, comments, etc.
      </p>
    </main>
  );
}
```

### Behavior

| Action | Result |
|---|---|
| Click photo link from `/` | Modal opens, URL changes to `/photo/1` |
| Press back button | Modal closes, URL returns to `/` |
| Visit `/photo/1` directly | Full page renders (no modal) |
| Refresh on `/photo/1` | Full page renders (no modal) |

---

## Common Gotchas

> [!warning] Pitfalls to Avoid
> 1. **Segment mismatch**: `(..)` counts route segments, not filesystem directories. `@modal` and `(group)` are not segments.
> 2. **Missing `default.tsx`**: Parallel slots without `default.tsx` cause 404 on hard refresh.
> 3. **Server vs Client Components**: The modal version often needs `'use client'` for `useRouter().back()`, but the full page can stay a Server Component.
> 4. **Interception only on soft navigation**: If you type the URL directly, the original (non-intercepted) route always renders.

---

## Key Takeaways

> [!tip] Summary
> - Intercepting routes let you show a **different view** on client navigation vs direct URL
> - Conventions: `(.)` same level, `(..)` one level up, `(...)` root
> - The **modal pattern** = `@modal` parallel slot + `(...)` intercepting route
> - Always pair with `default.tsx` in parallel slots
> - Interception only works on **soft navigation** (client-side `<Link>` clicks)
> - On hard navigation (refresh, direct URL), the original route always renders
