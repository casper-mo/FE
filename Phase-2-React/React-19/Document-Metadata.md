# Document Metadata — `<title>`, `<meta>`, `<link>` in Components

## Overview

React 19 adds **built-in support** for rendering document metadata tags (`<title>`, `<meta>`, `<link>`) directly inside any component. React automatically **hoists** these elements into the `<head>` of the document.

This eliminates the need for third-party libraries like `react-helmet` or `react-helmet-async`.

```tsx
function BlogPost({ post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="description" content={post.summary} />
      <meta property="og:title" content={post.title} />
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

> [!note]
> When React encounters `<title>`, `<meta>`, or `<link>` tags inside a component, it **automatically moves them** to the document `<head>`. You don't need to use portals or any special API.

---

## Supported Tags

| Tag | Example | Behavior |
|---|---|---|
| `<title>` | `<title>My Page</title>` | Sets the document title |
| `<meta>` | `<meta name="description" content="..." />` | Added to `<head>` |
| `<link>` (stylesheets) | `<link rel="stylesheet" href="..." />` | Added to `<head>`, deduplicated |
| `<link>` (other) | `<link rel="canonical" href="..." />` | Added to `<head>` |
| `<script>` (async) | `<script async src="..." />` | Added to `<head>` |
| `<style>` | `<style>{css}</style>` | Added to `<head>` with precedence |

---

## Setting Title Per Page

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return (
    <div>
      <title>About Us — My App</title>
      <meta name="description" content="Learn about our company and team." />

      <h1>About Us</h1>
      <p>We build great products.</p>
    </div>
  );
}
```

```tsx
// app/contact/page.tsx
export default function ContactPage() {
  return (
    <div>
      <title>Contact — My App</title>
      <meta name="description" content="Get in touch with us." />

      <h1>Contact Us</h1>
      <p>Reach out anytime.</p>
    </div>
  );
}
```

> [!tip]
> Each page component sets its own title and meta tags. React handles deduplication — the most recently rendered `<title>` wins.

---

## Dynamic Metadata Based on Data

```tsx
async function ProductPage({ params }: { params: { id: string } }) {
  const product = await getProduct(params.id);

  return (
    <div>
      {/* Dynamic metadata from fetched data */}
      <title>{product.name} — My Store</title>
      <meta name="description" content={product.description} />
      <meta property="og:title" content={product.name} />
      <meta property="og:description" content={product.description} />
      <meta property="og:image" content={product.imageUrl} />
      <link rel="canonical" href={`https://mystore.com/products/${product.id}`} />

      <h1>{product.name}</h1>
      <p>${product.price}</p>
      <img src={product.imageUrl} alt={product.name} />
    </div>
  );
}
```

---

## Full SEO Component Pattern

Create a reusable SEO component:

```tsx
interface SEOProps {
  title: string;
  description: string;
  canonical?: string;
  ogImage?: string;
  noIndex?: boolean;
}

export function SEO({
  title,
  description,
  canonical,
  ogImage,
  noIndex = false,
}: SEOProps) {
  return (
    <>
      <title>{title}</title>
      <meta name="description" content={description} />

      {/* Open Graph */}
      <meta property="og:title" content={title} />
      <meta property="og:description" content={description} />
      <meta property="og:type" content="website" />
      {ogImage && <meta property="og:image" content={ogImage} />}

      {/* Twitter Card */}
      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={title} />
      <meta name="twitter:description" content={description} />
      {ogImage && <meta name="twitter:image" content={ogImage} />}

      {/* Canonical */}
      {canonical && <link rel="canonical" href={canonical} />}

      {/* Robots */}
      {noIndex && <meta name="robots" content="noindex, nofollow" />}
    </>
  );
}
```

Usage:

```tsx
export default function BlogPost({ post }) {
  return (
    <article>
      <SEO
        title={`${post.title} — My Blog`}
        description={post.excerpt}
        canonical={`https://myblog.com/posts/${post.slug}`}
        ogImage={post.coverImage}
      />
      <h1>{post.title}</h1>
      <div>{post.content}</div>
    </article>
  );
}
```

---

## Stylesheet Linking with Precedence

React 19 supports `<link rel="stylesheet">` with a `precedence` prop to control the order of stylesheets:

```tsx
function ComponentWithStyles() {
  return (
    <div>
      {/* precedence controls insertion order in <head> */}
      <link rel="stylesheet" href="/styles/base.css" precedence="low" />
      <link rel="stylesheet" href="/styles/theme.css" precedence="medium" />
      <link rel="stylesheet" href="/styles/overrides.css" precedence="high" />

      <p>Styled content</p>
    </div>
  );
}
```

> [!note]
> The `precedence` prop is a React-specific addition. It determines the order stylesheets appear in `<head>`. Same-precedence stylesheets maintain their render order. React also **deduplicates** — the same stylesheet href won't be added twice.

---

## How It Replaces `react-helmet`

### Before (react-helmet):

```tsx
import { Helmet } from "react-helmet-async";

function MyPage() {
  return (
    <>
      <Helmet>
        <title>My Page</title>
        <meta name="description" content="A great page" />
      </Helmet>
      <h1>My Page</h1>
    </>
  );
}
```

### After (React 19 — no library needed):

```tsx
function MyPage() {
  return (
    <>
      <title>My Page</title>
      <meta name="description" content="A great page" />
      <h1>My Page</h1>
    </>
  );
}
```

| Aspect | `react-helmet` | React 19 Built-in |
|---|---|---|
| Bundle size | ~10KB | 0 (built into React) |
| Server rendering | Needs `react-helmet-async` | Works natively |
| API | `<Helmet>` wrapper | Standard HTML tags |
| Streaming SSR | Limited | Full support |
| Deduplication | Custom logic | Built into React |

---

## Server-Rendering Behavior

During server-side rendering:

1. React collects all `<title>`, `<meta>`, and `<link>` tags from the component tree
2. They are emitted inside the `<head>` of the HTML response
3. On the client, React hydrates and manages them reactively

```tsx
// Server-rendered HTML output:
// <html>
//   <head>
//     <title>My Blog Post</title>
//     <meta name="description" content="An interesting article" />
//     <link rel="canonical" href="https://example.com/post/1" />
//   </head>
//   <body>
//     <article>
//       <h1>My Blog Post</h1>
//       ...
//     </article>
//   </body>
// </html>
```

> [!tip]
> Because metadata is server-rendered in the initial HTML, search engine crawlers and social media link previews see the correct metadata immediately — no JavaScript execution needed.

---

## Nested Components and Deduplication

When multiple components render metadata, React handles it intelligently:

```tsx
function Layout({ children }) {
  return (
    <div>
      <title>My App</title>
      <meta name="viewport" content="width=device-width, initial-scale=1" />
      {children}
    </div>
  );
}

function Page() {
  return (
    <Layout>
      {/* This <title> overrides the layout's <title> */}
      <title>Specific Page — My App</title>
      <meta name="description" content="Page-specific description" />
      <h1>Page Content</h1>
    </Layout>
  );
}

// Result in <head>:
// <title>Specific Page — My App</title>  ← Page wins
// <meta name="viewport" content="..." />  ← From layout
// <meta name="description" content="..." /> ← From page
```

---

## Comparison with Next.js `metadata` Export

> [!warning]
> In **Next.js App Router**, the recommended way to set metadata is still the `metadata` export or `generateMetadata()` function. React 19's built-in metadata is a lower-level API. Next.js's metadata API adds extra features like template strings, automatic Open Graph images, and JSON-LD.

```tsx
// Next.js way (recommended in Next.js projects)
export const metadata = {
  title: "My Page",
  description: "A great page",
};

// React 19 way (works everywhere, including Next.js)
function MyPage() {
  return (
    <>
      <title>My Page</title>
      <meta name="description" content="A great page" />
    </>
  );
}
```

---

## Key Takeaways

- React 19 natively supports `<title>`, `<meta>`, `<link>` inside any component
- Tags are **automatically hoisted** to `<head>` — no portals needed
- **Replaces `react-helmet`** — zero extra dependencies
- Works with SSR and streaming — metadata appears in the initial HTML for SEO
- `<link rel="stylesheet">` supports `precedence` for ordering and deduplication
- Nested components can override metadata (deepest `<title>` wins)
- In Next.js projects, prefer the `metadata` / `generateMetadata` API for advanced features
