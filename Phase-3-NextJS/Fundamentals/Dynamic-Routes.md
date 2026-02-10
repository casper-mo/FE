# Dynamic Routes

## Overview

Dynamic routes in Next.js allow you to create pages from dynamic data. Use square brackets in folder names to define dynamic segments: `[slug]`, `[...slug]`, and `[[...slug]]`.

---

## `[slug]` — Single Dynamic Segment

A single dynamic segment matches **one** URL part.

```
app/
└── blog/
    └── [slug]/
        └── page.tsx      → /blog/hello-world, /blog/my-post, etc.
```

```tsx
// app/blog/[slug]/page.tsx
interface BlogPostProps {
  params: Promise<{ slug: string }>;
}

export default async function BlogPost({ params }: BlogPostProps) {
  const { slug } = await params;
  const post = await getPostBySlug(slug);

  return (
    <article className="max-w-3xl mx-auto p-8">
      <h1 className="text-4xl font-bold">{post.title}</h1>
      <time className="text-gray-500">{post.date}</time>
      <div className="prose mt-6">{post.content}</div>
    </article>
  );
}
```

| Route | URL | `params` |
|---|---|---|
| `app/blog/[slug]/page.tsx` | `/blog/hello-world` | `{ slug: 'hello-world' }` |
| `app/shop/[category]/page.tsx` | `/shop/electronics` | `{ category: 'electronics' }` |
| `app/users/[id]/page.tsx` | `/users/42` | `{ id: '42' }` |

> [!note] Params Are Always Strings
> Dynamic params are always `string` values — even if the URL looks like a number (`/users/42` → `id: '42'`). Parse them if needed.

---

## Multiple Dynamic Segments

You can have multiple dynamic segments in nested routes.

```
app/
└── shop/
    └── [category]/
        └── [product]/
            └── page.tsx   → /shop/electronics/iphone-15
```

```tsx
// app/shop/[category]/[product]/page.tsx
interface ProductProps {
  params: Promise<{
    category: string;
    product: string;
  }>;
}

export default async function ProductPage({ params }: ProductProps) {
  const { category, product } = await params;

  return (
    <div>
      <nav className="text-sm text-gray-500">
        Home / {category} / {product}
      </nav>
      <h1 className="text-3xl font-bold mt-4 capitalize">{product.replace(/-/g, ' ')}</h1>
      <p>Category: {category}</p>
    </div>
  );
}
```

---

## `[...slug]` — Catch-All Segments

Catch-all segments match **one or more** URL parts. The param is an **array of strings**.

```
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```

| URL | `params.slug` |
|---|---|
| `/docs/getting-started` | `['getting-started']` |
| `/docs/api/auth` | `['api', 'auth']` |
| `/docs/api/auth/providers` | `['api', 'auth', 'providers']` |
| `/docs` | ❌ **404** — at least one segment required |

```tsx
// app/docs/[...slug]/page.tsx
interface DocsProps {
  params: Promise<{ slug: string[] }>;
}

export default async function DocsPage({ params }: DocsProps) {
  const { slug } = await params;
  // slug = ['api', 'auth', 'providers']

  const path = slug.join('/');
  const doc = await getDoc(path);

  return (
    <div className="flex">
      <aside className="w-64 border-r p-4">
        <DocsSidebar activePath={path} />
      </aside>
      <main className="flex-1 p-8">
        <nav className="text-sm text-gray-500 mb-4">
          {slug.map((segment, i) => (
            <span key={i}>
              {i > 0 && ' / '}
              <span className="capitalize">{segment}</span>
            </span>
          ))}
        </nav>
        <article className="prose">{doc.content}</article>
      </main>
    </div>
  );
}
```

> [!tip] Use Cases for Catch-All
> - Documentation sites with nested sections
> - CMS pages with arbitrary depth
> - File browser UIs
> - Multi-level category navigation

---

## `[[...slug]]` — Optional Catch-All

Optional catch-all matches **zero or more** URL parts. The route also matches the base path (without any segments).

```
app/
└── docs/
    └── [[...slug]]/
        └── page.tsx
```

| URL | `params.slug` |
|---|---|
| `/docs` | `undefined` |
| `/docs/getting-started` | `['getting-started']` |
| `/docs/api/auth` | `['api', 'auth']` |

```tsx
// app/docs/[[...slug]]/page.tsx
interface DocsProps {
  params: Promise<{ slug?: string[] }>;
}

export default async function DocsPage({ params }: DocsProps) {
  const { slug } = await params;

  // If no slug → render docs index
  if (!slug || slug.length === 0) {
    return (
      <main className="p-8">
        <h1 className="text-3xl font-bold">Documentation</h1>
        <p>Welcome to the docs. Choose a topic from the sidebar.</p>
      </main>
    );
  }

  // Otherwise, render the specific doc
  const path = slug.join('/');
  const doc = await getDoc(path);

  return (
    <main className="p-8">
      <article className="prose">{doc.content}</article>
    </main>
  );
}
```

> [!note] `[...slug]` vs `[[...slug]]`
> | | `[...slug]` | `[[...slug]]` |
> |---|---|---|
> | Base path (`/docs`) | ❌ 404 | ✅ matches |
> | One segment (`/docs/intro`) | ✅ `['intro']` | ✅ `['intro']` |
> | Multiple (`/docs/a/b`) | ✅ `['a','b']` | ✅ `['a','b']` |
> | Param when no segments | N/A | `undefined` |

---

## `generateStaticParams` for Static Generation

Pre-render dynamic routes at build time by exporting `generateStaticParams`.

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await getAllPosts();

  return posts.map((post) => ({
    slug: post.slug,
  }));
  // Returns: [{ slug: 'hello-world' }, { slug: 'my-post' }, ...]
}

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPostBySlug(slug);
  return <article>{post.content}</article>;
}
```

### With Multiple Dynamic Segments

```tsx
// app/shop/[category]/[product]/page.tsx
export async function generateStaticParams() {
  const products = await getAllProducts();

  return products.map((product) => ({
    category: product.category,
    product: product.slug,
  }));
}
```

### With Catch-All Routes

```tsx
// app/docs/[...slug]/page.tsx
export async function generateStaticParams() {
  const docs = await getAllDocs();

  return docs.map((doc) => ({
    slug: doc.path.split('/'),
    // e.g., { slug: ['api', 'auth', 'providers'] }
  }));
}
```

> [!tip] Dynamic Params Behavior
> By default, segments not returned by `generateStaticParams` are generated **on demand**. To return 404 for unknown segments:
> ```tsx
> export const dynamicParams = false;
> // Now /blog/unknown-slug returns 404 if not in generateStaticParams
> ```

---

## Type Safety for Params

Create proper TypeScript types for your dynamic route params:

```tsx
// types/routes.ts
export interface BlogParams {
  slug: string;
}

export interface ShopParams {
  category: string;
  product: string;
}

export interface DocsParams {
  slug: string[];
}

export interface OptionalDocsParams {
  slug?: string[];
}
```

```tsx
// app/blog/[slug]/page.tsx
import type { BlogParams } from '@/types/routes';

interface PageProps {
  params: Promise<BlogParams>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}

export default async function Page({ params, searchParams }: PageProps) {
  const { slug } = await params;
  const { sort, page } = await searchParams;

  // slug: string ✅
  // sort: string | string[] | undefined ✅
  return <div>Post: {slug}</div>;
}
```

### Using `searchParams`

```tsx
// app/products/page.tsx — /products?category=shoes&sort=price
interface ProductsPageProps {
  searchParams: Promise<{
    category?: string;
    sort?: string;
    page?: string;
  }>;
}

export default async function ProductsPage({ searchParams }: ProductsPageProps) {
  const { category, sort, page } = await searchParams;

  const products = await getProducts({
    category,
    sort: sort || 'newest',
    page: parseInt(page || '1'),
  });

  return (
    <div>
      <h1>Products {category && `— ${category}`}</h1>
      <ProductGrid products={products} />
    </div>
  );
}
```

> [!warning] `searchParams` Is Dynamic
> Using `searchParams` opts the page into **dynamic rendering** at request time. It cannot be statically generated since query strings are unknown at build time.

---

## Accessing Params in Nested Layouts

Layouts also receive `params` for their segment and parents:

```tsx
// app/blog/[slug]/layout.tsx
export default async function BlogLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  return (
    <div>
      <header>
        <h1>Blog: {slug}</h1>
      </header>
      <main>{children}</main>
    </div>
  );
}
```

---

## Key Takeaways

> [!tip] Summary
> - **`[slug]`** matches a single segment → param is a `string`
> - **`[...slug]`** catch-all matches one or more segments → param is `string[]`
> - **`[[...slug]]`** optional catch-all matches zero or more → param is `string[] | undefined`
> - All params are **strings** — parse numbers/booleans yourself
> - Use **`generateStaticParams`** to pre-render dynamic routes at build time
> - Set `dynamicParams = false` to 404 on unknown segments
> - `searchParams` makes a page **dynamically rendered**
> - `params` is a `Promise` in Server Components — use `await` to access values
