# App Router vs Pages Router

## Overview

Next.js has two routing systems: the **Pages Router** (stable since Next.js 1) and the **App Router** (stable since Next.js 13.4). The App Router is the recommended approach for new projects, built on React Server Components.

---

## Pages Router (Legacy)

The Pages Router uses a `pages/` directory where each file becomes a route.

### Data Fetching

```tsx
// pages/posts/[id].tsx
import { GetStaticProps, GetStaticPaths, GetServerSideProps } from 'next';

interface Post {
  id: string;
  title: string;
  content: string;
}

// Static Generation — runs at build time
export const getStaticProps: GetStaticProps<{ post: Post }> = async ({ params }) => {
  const res = await fetch(`https://api.example.com/posts/${params?.id}`);
  const post = await res.json();

  return {
    props: { post },
    revalidate: 60, // ISR: regenerate every 60s
  };
};

// Define which dynamic paths to pre-render
export const getStaticPaths: GetStaticPaths = async () => {
  const res = await fetch('https://api.example.com/posts');
  const posts: Post[] = await res.json();

  return {
    paths: posts.map((post) => ({ params: { id: post.id } })),
    fallback: 'blocking',
  };
};

export default function PostPage({ post }: { post: Post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

```tsx
// pages/dashboard.tsx — Server-Side Rendering
export const getServerSideProps: GetServerSideProps = async (context) => {
  const { req, res, query } = context;
  const session = await getSession(req);

  if (!session) {
    return { redirect: { destination: '/login', permanent: false } };
  }

  const data = await fetchDashboardData(session.user.id);
  return { props: { data } };
};

export default function Dashboard({ data }: { data: DashboardData }) {
  return <DashboardView data={data} />;
}
```

### Custom `_app.js` and `_document.js`

```tsx
// pages/_app.tsx — wraps every page
import type { AppProps } from 'next/app';
import '../styles/globals.css';

export default function MyApp({ Component, pageProps }: AppProps) {
  return (
    <ThemeProvider>
      <Layout>
        <Component {...pageProps} />
      </Layout>
    </ThemeProvider>
  );
}
```

```tsx
// pages/_document.tsx — customizes <html> and <body>
import { Html, Head, Main, NextScript } from 'next/document';

export default function Document() {
  return (
    <Html lang="en">
      <Head>
        <link rel="preconnect" href="https://fonts.googleapis.com" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
```

---

## App Router (Recommended)

The App Router uses an `app/` directory with React Server Components by default.

### React Server Components

```tsx
// app/posts/[id]/page.tsx — Server Component by default
interface PageProps {
  params: Promise<{ id: string }>;
}

export default async function PostPage({ params }: PageProps) {
  const { id } = await params;
  // Direct data fetching — no getStaticProps needed
  const post = await fetch(`https://api.example.com/posts/${id}`, {
    next: { revalidate: 60 }, // ISR equivalent
  }).then((res) => res.json());

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

### Layouts, Loading, and Error

```tsx
// app/layout.tsx — Root Layout (replaces _app and _document)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>Global Nav</nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/posts/loading.tsx — automatic Suspense boundary
export default function Loading() {
  return <PostsSkeleton />;
}
```

```tsx
// app/posts/error.tsx — automatic Error Boundary
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

---

## Architecture Differences

| Feature | Pages Router | App Router |
|---|---|---|
| Directory | `pages/` | `app/` |
| Components | Client by default | Server by default (RSC) |
| Data Fetching | `getStaticProps`, `getServerSideProps` | `async` Server Components, `fetch` with caching |
| Layouts | `_app.tsx` (single) | Nested `layout.tsx` (per segment) |
| Loading States | Manual | `loading.tsx` (automatic Suspense) |
| Error Handling | `_error.tsx` (global) | `error.tsx` (per segment) |
| Streaming | Limited | Built-in with Suspense |
| Metadata | `<Head>` component | `metadata` export / `generateMetadata` |
| Bundling | All JS sent to client | Server Components = zero client JS |
| Caching | ISR via `revalidate` | Extended `fetch` cache + route cache |

---

## Migration Considerations

> [!warning] Don't Migrate Everything at Once
> Next.js supports running both routers simultaneously. Migrate page by page.

### Incremental Adoption Strategy

1. Start with the `app/` directory alongside `pages/`
2. Move static/simple pages first
3. Convert data fetching patterns (`getStaticProps` → async components)
4. Replace `_app.tsx` providers with `layout.tsx`
5. Adopt `loading.tsx` and `error.tsx` per route

### Key Changes When Migrating

```tsx
// BEFORE: Pages Router
// pages/about.tsx
export const getStaticProps = async () => {
  const data = await fetchAboutData();
  return { props: { data } };
};
export default function About({ data }) {
  return <AboutSection data={data} />;
}

// AFTER: App Router
// app/about/page.tsx
export default async function About() {
  const data = await fetchAboutData(); // direct fetch in component
  return <AboutSection data={data} />;
}
```

> [!tip] Metadata Migration
> Replace `next/head` imports with the `metadata` export or `generateMetadata` function.
> ```tsx
> // App Router metadata
> export const metadata = {
>   title: 'About Us',
>   description: 'Learn about our company',
> };
> ```

---

## Which to Use for New Projects?

> [!note] Recommendation
> **Use the App Router** for all new projects. It's the future of Next.js and provides:
> - Better performance via React Server Components
> - Simplified data fetching
> - Built-in loading/error handling per route
> - Streaming and partial rendering
> - Better SEO with `metadata` API

Use the Pages Router only if:
- You're maintaining an existing Pages Router project
- You depend on libraries that only support the Pages Router
- Your team isn't ready for the RSC mental model

---

## Key Takeaways

> [!tip] Summary
> - App Router is built on **React Server Components** — components are server-rendered by default with zero client JS
> - Pages Router uses **`getStaticProps`/`getServerSideProps`** for data; App Router uses **async components with `fetch`**
> - App Router supports **nested layouts**, Pages Router has a single `_app.tsx`
> - Both routers can coexist during migration — adopt incrementally
> - App Router provides **per-route** loading, error, and not-found handling
