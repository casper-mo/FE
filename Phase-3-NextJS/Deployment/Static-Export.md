# Static Export

Next.js can export your entire application as **static HTML files** — no Node.js server required. This is perfect for hosting on S3, CloudFront, GitHub Pages, Netlify, or any static file host.

---

## Enabling Static Export

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

After running `next build`, your static site is in the `out/` directory:

```bash
next build

# Output structure:
out/
  ├── index.html
  ├── about.html
  ├── about/
  │   └── index.html
  ├── blog/
  │   ├── index.html
  │   ├── post-1.html
  │   └── post-2.html
  ├── _next/
  │   └── static/
  │       ├── css/
  │       ├── chunks/
  │       └── media/
  └── favicon.ico
```

> [!note]
> The `out/` directory contains plain HTML, CSS, and JS files. Upload them anywhere — no server-side runtime needed.

---

## What Works with Static Export

| Feature | Supported |
|---------|-----------|
| Server Components (static) | ✅ Yes (rendered at build time) |
| Client Components | ✅ Yes |
| Static data fetching | ✅ Yes |
| `generateStaticParams` | ✅ Yes |
| Image Optimization (external) | ✅ With custom loader |
| CSS Modules, Tailwind | ✅ Yes |
| Metadata API | ✅ Yes |
| Client-side navigation | ✅ Yes |
| Internationalized routing | ✅ Yes |

---

## What Does NOT Work

| Feature | Supported | Why |
|---------|-----------|-----|
| Server Actions | ❌ No | Requires a server |
| Route Handlers (dynamic) | ❌ No | No server to handle requests |
| Middleware | ❌ No | Runs on the server |
| ISR / Revalidation | ❌ No | Needs a running server |
| `cookies()`, `headers()` | ❌ No | Request-time APIs |
| Draft Mode | ❌ No | Server-side feature |
| Dynamic routes without `generateStaticParams` | ❌ No | Can't generate pages without knowing paths |

> [!warning]
> If your app uses **Server Actions**, **Middleware**, **ISR**, or any request-time APIs, static export is **not** an option. You need a Node.js server or Vercel.

---

## Static Data Fetching

Fetch data at build time — it's baked into the HTML:

```tsx
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch("https://api.example.com/posts");
  return res.json();
}

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <div>
      <h1>Blog</h1>
      <ul>
        {posts.map((post: { id: string; title: string }) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Dynamic Routes with `generateStaticParams`

```tsx
// app/posts/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) =>
    r.json()
  );

  return posts.map((post: { slug: string }) => ({
    slug: post.slug,
  }));
}

export default async function PostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await fetch(`https://api.example.com/posts/${slug}`).then(
    (r) => r.json()
  );

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}
```

> [!tip]
> With static export, **every dynamic route must define `generateStaticParams`**. Next.js needs to know all possible paths at build time to generate HTML files for each.

---

## Image Optimization

The default Next.js Image Optimization requires a server. For static export, use a custom loader:

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
  images: {
    loader: "custom",
    loaderFile: "./lib/image-loader.ts",
  },
};

export default nextConfig;
```

```tsx
// lib/image-loader.ts
interface ImageLoaderParams {
  src: string;
  width: number;
  quality?: number;
}

export default function cloudinaryLoader({
  src,
  width,
  quality,
}: ImageLoaderParams): string {
  const params = [
    "f_auto",
    "c_limit",
    `w_${width}`,
    `q_${quality || "auto"}`,
  ];
  return `https://res.cloudinary.com/demo/image/upload/${params.join(",")}${src}`;
}
```

```tsx
// Use images normally — the loader handles optimization
import Image from "next/image";

export default function Hero() {
  return (
    <Image
      src="/images/hero.jpg"
      alt="Hero"
      width={1200}
      height={600}
      priority
    />
  );
}
```

---

## Deploying to S3 + CloudFront

### 1. Build Your Site

```bash
next build
# Output is in the 'out/' directory
```

### 2. Upload to S3

```bash
# Create an S3 bucket
aws s3 mb s3://my-nextjs-site

# Sync the output
aws s3 sync out/ s3://my-nextjs-site \
  --delete \
  --cache-control "public, max-age=31536000, immutable"

# Set shorter cache for HTML files
aws s3 sync out/ s3://my-nextjs-site \
  --exclude "*" \
  --include "*.html" \
  --cache-control "public, max-age=0, must-revalidate"
```

### 3. CloudFront Distribution

```bash
aws cloudfront create-distribution \
  --origin-domain-name my-nextjs-site.s3.amazonaws.com \
  --default-root-object index.html
```

> [!tip]
> Set **long cache times** for `_next/static/*` assets (they have hashed filenames and are immutable). Set **short cache times** for HTML files so users always get the latest version.

### 4. Handle Client-Side Routing

Configure CloudFront to return `index.html` for 404 errors (for client-side routing):

```json
{
  "CustomErrorResponses": [
    {
      "ErrorCode": 404,
      "ResponseCode": 200,
      "ResponsePagePath": "/404.html",
      "ErrorCachingMinTTL": 0
    }
  ]
}
```

---

## Deploying to Other Static Hosts

### GitHub Pages

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./out
```

### Netlify

```toml
# netlify.toml
[build]
  command = "next build"
  publish = "out"
```

> [!note]
> For GitHub Pages, you may need to set `basePath` and `assetPrefix` in `next.config.ts` if hosting under a subpath (e.g., `username.github.io/repo-name`).

```tsx
// next.config.ts for GitHub Pages
const nextConfig: NextConfig = {
  output: "export",
  basePath: "/repo-name",
  assetPrefix: "/repo-name/",
};
```

---

## When to Use Static Export

### Good Fit ✅

- Marketing sites and landing pages
- Documentation sites
- Blogs with infrequent updates
- Portfolio sites
- Sites where rebuild on content change is acceptable
- JAMstack architecture

### Bad Fit ❌

- E-commerce with real-time inventory
- Apps with user authentication / dashboards
- Content that changes frequently (use ISR instead)
- Apps requiring Server Actions or API routes
- Apps needing Middleware (redirects, auth checks)

---

## Trailing Slashes

Configure trailing slash behavior for compatibility with different hosts:

```tsx
// next.config.ts
const nextConfig: NextConfig = {
  output: "export",
  trailingSlash: true, // /about → /about/index.html
};
```

> [!tip]
> S3 static hosting works better with `trailingSlash: true` because it maps cleanly to `/about/index.html`. Without it, you may need custom routing rules.

---

## Key Takeaways

- `output: 'export'` generates a fully static site in the `out/` directory
- No Node.js server needed — host on S3, CloudFront, GitHub Pages, Netlify, etc.
- All dynamic routes must have `generateStaticParams` defined
- Server Actions, Middleware, ISR, and request-time APIs are **not available**
- Use a custom image loader (Cloudinary, Imgix) since built-in optimization requires a server
- Set long cache headers for hashed static assets, short cache for HTML files
- Best for content-heavy sites where a full rebuild on change is acceptable
