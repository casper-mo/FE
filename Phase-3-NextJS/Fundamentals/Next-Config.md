# next.config.js / next.config.ts

## Overview

`next.config.js` (or `next.config.ts` with TypeScript support) is the central configuration file for a Next.js project. It lives at the project root and customizes build behavior, routing, images, headers, and more.

---

## Basic Setup

### JavaScript Config

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
};

module.exports = nextConfig;
```

### TypeScript Config

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

> [!tip] TypeScript Config
> Next.js supports `next.config.ts` natively since v15. You get full type checking and autocompletion without any additional setup.

---

## `images` — Image Optimization

Configure allowed remote image sources and preferred formats.

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  images: {
    // Allow remote images from these domains
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.unsplash.com',
        port: '',
        pathname: '/**',
      },
      {
        protocol: 'https',
        hostname: 'cdn.example.com',
        pathname: '/uploads/**',
      },
      {
        protocol: 'https',
        hostname: '*.amazonaws.com', // wildcard subdomain
      },
    ],
    // Preferred output formats (default: ['image/webp'])
    formats: ['image/avif', 'image/webp'],
    // Custom device sizes for responsive images
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    // Image sizes for the `sizes` prop
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
    // Disable image optimization (for custom CDN)
    // unoptimized: true,
  },
};

export default nextConfig;
```

> [!warning] Remote Images Must Be Whitelisted
> Without `remotePatterns`, using `<Image src="https://..." />` with external URLs will throw an error. Always add your image CDN domains.

---

## `redirects` — URL Redirects

Define server-side redirects. Evaluated **before** the filesystem (pages/routes).

```ts
const nextConfig: NextConfig = {
  async redirects() {
    return [
      // Simple redirect
      {
        source: '/old-blog',
        destination: '/blog',
        permanent: true, // 308 status (SEO: passes link equity)
      },
      // With dynamic segments
      {
        source: '/old-blog/:slug',
        destination: '/blog/:slug',
        permanent: true,
      },
      // Wildcard matching
      {
        source: '/docs/:path*',
        destination: 'https://docs.example.com/:path*',
        permanent: false, // 307 status
      },
      // With query string matching
      {
        source: '/search',
        has: [
          { type: 'query', key: 'q', value: '(?<query>.*)' },
        ],
        destination: '/results?search=:query',
        permanent: false,
      },
      // Regex path matching
      {
        source: '/post/:slug(\\d{4}-\\d{2}-\\d{2}-.+)',
        destination: '/blog/:slug',
        permanent: true,
      },
    ];
  },
};
```

---

## `rewrites` — URL Rewrites

Rewrites map a URL path to a different destination **without changing the URL** in the browser. Useful for proxying APIs or masking URLs.

```ts
const nextConfig: NextConfig = {
  async rewrites() {
    return [
      // Proxy API requests to a backend
      {
        source: '/api/:path*',
        destination: 'https://api.backend.com/:path*',
      },
      // Mask external documentation
      {
        source: '/docs/:path*',
        destination: 'https://docs.example.com/:path*',
      },
      // A/B testing — serve different page
      {
        source: '/pricing',
        destination: '/pricing-v2',
      },
    ];
  },
};
```

### Advanced: Before/After Files Rewrites

```ts
async rewrites() {
  return {
    // Checked before pages/public files
    beforeFiles: [
      {
        source: '/old-page',
        destination: '/new-page',
      },
    ],
    // Checked after pages but before public files
    afterFiles: [
      {
        source: '/non-existent',
        destination: '/somewhere-else',
      },
    ],
    // Checked after both pages and public files (acts as fallback)
    fallback: [
      {
        source: '/:path*',
        destination: 'https://legacy-app.com/:path*',
      },
    ],
  };
},
```

> [!note] Redirects vs Rewrites
> - **Redirect**: Changes the URL in the browser (user sees new URL)
> - **Rewrite**: Keeps the original URL (user sees `/api/data`, server fetches from backend)

---

## `headers` — Custom HTTP Headers

Add security and caching headers to responses.

```ts
const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        // Apply to all routes
        source: '/(.*)',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=()',
          },
        ],
      },
      {
        // Content Security Policy
        source: '/(.*)',
        headers: [
          {
            key: 'Content-Security-Policy',
            value: "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline';",
          },
        ],
      },
      {
        // Cache static assets aggressively
        source: '/static/(.*)',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
    ];
  },
};
```

> [!tip] Security Headers Checklist
> Always set these for production:
> - `X-Frame-Options: DENY` — prevents clickjacking
> - `X-Content-Type-Options: nosniff` — prevents MIME sniffing
> - `Referrer-Policy` — controls referrer information
> - `Content-Security-Policy` — prevents XSS attacks
> - `Strict-Transport-Security` — enforces HTTPS

---

## Environment Variables

### In `next.config.ts`

```ts
const nextConfig: NextConfig = {
  env: {
    CUSTOM_API_URL: 'https://api.example.com',
    APP_VERSION: '1.0.0',
  },
};
```

### Using `.env` Files

```bash
# .env.local — loaded in all environments, not committed to git
DATABASE_URL=postgresql://localhost:5432/mydb
API_SECRET=super-secret-key

# .env.development — loaded in dev only
NEXT_PUBLIC_API_URL=http://localhost:3001

# .env.production — loaded in production only
NEXT_PUBLIC_API_URL=https://api.example.com

# .env — default for all environments
NEXT_PUBLIC_APP_NAME=My App
```

```tsx
// Server Components / API routes — access all env vars
const dbUrl = process.env.DATABASE_URL;        // ✅ server only
const secret = process.env.API_SECRET;         // ✅ server only

// Client Components — only NEXT_PUBLIC_ prefixed vars
const apiUrl = process.env.NEXT_PUBLIC_API_URL;  // ✅ client + server
const secret = process.env.API_SECRET;           // ❌ undefined on client
```

> [!warning] `NEXT_PUBLIC_` Prefix
> Only variables prefixed with `NEXT_PUBLIC_` are exposed to the browser. All others are **server-only**. Never put secrets in `NEXT_PUBLIC_` variables.

### Load Order

1. `process.env` (system environment)
2. `.env.$(NODE_ENV).local` (e.g., `.env.development.local`)
3. `.env.local` (not loaded in test environment)
4. `.env.$(NODE_ENV)` (e.g., `.env.production`)
5. `.env`

---

## `experimental` — Feature Flags

Enable experimental or upcoming features:

```ts
const nextConfig: NextConfig = {
  experimental: {
    // Enable PPR (Partial Prerendering)
    ppr: true,

    // Server Actions
    serverActions: {
      bodySizeLimit: '2mb',
      allowedOrigins: ['my-domain.com'],
    },

    // Typed routes (type-safe Link hrefs)
    typedRoutes: true,

    // Turbopack for dev server
    turbo: {
      rules: {
        '*.svg': {
          loaders: ['@svgr/webpack'],
          as: '*.js',
        },
      },
    },
  },
};
```

> [!note] Experimental Features Change Frequently
> These flags may be promoted to stable or removed between Next.js versions. Check the official docs for your version.

---

## `output` — Build Output Mode

Control how Next.js builds your application.

```ts
const nextConfig: NextConfig = {
  // Standalone — minimal output for Docker/serverless
  output: 'standalone',

  // OR: Static export — generates pure static HTML
  // output: 'export',
};
```

### Standalone Output

```ts
// Produces a self-contained build in .next/standalone/
output: 'standalone',
```

Ideal for Docker deployments:

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

### Static Export

```ts
// Generates static HTML in /out directory
output: 'export',
```

> [!warning] Static Export Limitations
> - No Server Components that fetch at request time
> - No API routes
> - No ISR (Incremental Static Regeneration)
> - No middleware
> - No image optimization (use `unoptimized: true`)
> - All pages must be statically generatable

---

## Other Useful Options

```ts
const nextConfig: NextConfig = {
  // Base path — serve app at /app instead of /
  basePath: '/app',

  // Trailing slashes — /about/ instead of /about
  trailingSlash: true,

  // Powered by header — remove X-Powered-By
  poweredByHeader: false,

  // Compression — disable if handled by reverse proxy
  compress: true,

  // Enable/disable React strict mode
  reactStrictMode: true,

  // Custom page extensions
  pageExtensions: ['mdx', 'md', 'tsx', 'ts'],

  // Webpack customization
  webpack: (config, { isServer }) => {
    if (!isServer) {
      config.resolve.fallback = { fs: false, net: false };
    }
    return config;
  },

  // Disable ESLint during builds
  eslint: {
    ignoreDuringBuilds: true,
  },

  // Disable TypeScript errors during builds
  typescript: {
    ignoreBuildErrors: true, // ⚠️ use cautiously
  },
};
```

---

## Complete Example Config

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactStrictMode: true,
  poweredByHeader: false,

  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.unsplash.com' },
      { protocol: 'https', hostname: 'cdn.myapp.com' },
    ],
    formats: ['image/avif', 'image/webp'],
  },

  async redirects() {
    return [
      { source: '/old', destination: '/new', permanent: true },
    ];
  },

  async rewrites() {
    return [
      { source: '/api/:path*', destination: 'https://api.backend.com/:path*' },
    ];
  },

  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
        ],
      },
    ];
  },

  output: 'standalone',
};

export default nextConfig;
```

---

## Key Takeaways

> [!tip] Summary
> - Use **`next.config.ts`** for type-safe configuration with autocompletion
> - **`images.remotePatterns`** must whitelist all external image domains
> - **Redirects** change the URL (SEO); **Rewrites** mask the URL (proxying)
> - Always set **security headers** (`X-Frame-Options`, CSP, etc.) in production
> - Only `NEXT_PUBLIC_` env vars are exposed to the client — keep secrets server-only
> - **`output: 'standalone'`** for Docker; **`output: 'export'`** for static sites
> - `experimental` flags let you opt into upcoming features early
