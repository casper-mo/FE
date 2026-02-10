# Vercel Deployment

**Vercel** is the company behind Next.js and the most optimized platform for deploying Next.js applications. It provides zero-config deployment with built-in support for every Next.js feature — Server Components, ISR, Middleware, Edge Functions, and more.

---

## Getting Started

### Deploy from Git

1. Push your Next.js project to GitHub, GitLab, or Bitbucket
2. Go to [vercel.com](https://vercel.com) → "Add New Project"
3. Import your repository
4. Vercel auto-detects Next.js and configures everything
5. Click "Deploy"

```bash
# Or use the Vercel CLI
npm i -g vercel
vercel
```

> [!tip]
> Vercel automatically detects your framework, installs dependencies, runs `next build`, and deploys. Zero configuration needed for most projects.

---

## Environment Variables

### Setting Env Vars

Go to **Project Settings → Environment Variables** or use the CLI:

```bash
# Add via CLI
vercel env add NEXT_PUBLIC_API_URL
vercel env add DATABASE_URL

# Pull env vars to local .env.local
vercel env pull
```

### Environments

Vercel supports three environments, each with its own set of variables:

| Environment | When Used | Branch |
|-------------|-----------|--------|
| Production | Main/master branch deploys | `main` |
| Preview | All other branch deploys & PRs | Feature branches |
| Development | Local development (`vercel dev`) | Local |

```bash
# Set a variable for production only
vercel env add SECRET_KEY production

# Set for all environments
vercel env add NEXT_PUBLIC_APP_NAME production preview development
```

> [!warning]
> Variables prefixed with `NEXT_PUBLIC_` are bundled into the client-side JavaScript and **visible to users**. Never put secrets in `NEXT_PUBLIC_` variables.

### Using Env Vars in Code

```tsx
// Server-side only (safe for secrets)
const dbUrl = process.env.DATABASE_URL;

// Available on both client and server
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

---

## Preview Deployments

Every push to a non-production branch creates a **Preview Deployment** with a unique URL:

```
https://my-app-git-feature-auth-username.vercel.app
```

### Features

- **Unique URL per commit** — share with teammates for review
- **Automatic** — triggers on every push and PR
- **Comments on PRs** — Vercel bot posts the preview link on GitHub PRs
- **Separate env vars** — Preview deployments use "Preview" environment variables
- **Password protection** — Optionally require authentication for previews

```bash
# Preview deployments happen automatically when you push
git checkout -b feature/new-header
git push origin feature/new-header
# → Vercel creates a preview deployment automatically
```

> [!note]
> Preview deployments are production-quality builds. They run `next build` and serve the full app — not a dev server. This means you're testing exactly what will go to production.

---

## Build Settings

### Custom Build Configuration

In **Project Settings → General**:

| Setting | Default | Override |
|---------|---------|---------|
| Build Command | `next build` | Custom command |
| Output Directory | `.next` | Custom path |
| Install Command | `npm install` | `yarn install`, `pnpm install` |
| Root Directory | `/` | Monorepo sub-path |
| Node.js Version | 20.x | 18.x, 20.x, 22.x |

### `vercel.json` Configuration

```json
{
  "buildCommand": "next build",
  "installCommand": "pnpm install",
  "framework": "nextjs",
  "regions": ["iad1"],
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "no-store"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/old-blog/:slug",
      "destination": "/blog/:slug",
      "permanent": true
    }
  ]
}
```

---

## Regions and Edge

### Serverless Function Regions

By default, serverless functions deploy to **Washington, D.C. (iad1)**. You can configure regions:

```tsx
// next.config.ts — set default region for all functions
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Applies to serverless functions
};

export default nextConfig;
```

```json
// vercel.json — set specific regions
{
  "regions": ["iad1", "sfo1", "lhr1"]
}
```

### Per-Route Region Configuration

```tsx
// app/api/users/route.ts
export const runtime = "edge"; // Run on the Edge network (all regions)

// Or for Node.js runtime with specific region
export const preferredRegion = "fra1"; // Frankfurt
```

### Available Regions (Common)

| Region ID | Location |
|-----------|----------|
| `iad1` | Washington, D.C. |
| `sfo1` | San Francisco |
| `lhr1` | London |
| `fra1` | Frankfurt |
| `hnd1` | Tokyo |
| `sin1` | Singapore |
| `syd1` | Sydney |

> [!tip]
> Place your serverless functions **close to your database** for lowest latency. If your DB is in `us-east-1`, use region `iad1`.

---

## Analytics and Monitoring

### Vercel Analytics

```tsx
// app/layout.tsx
import { Analytics } from "@vercel/analytics/react";
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics /> {/* Web Analytics — page views, visitors */}
        <SpeedInsights /> {/* Performance monitoring — Core Web Vitals */}
      </body>
    </html>
  );
}
```

```bash
# Install the packages
npm install @vercel/analytics @vercel/speed-insights
```

### What You Get

- **Web Analytics** — Page views, unique visitors, referrers, countries, top pages
- **Speed Insights** — Real-user Core Web Vitals (LCP, FID, CLS, TTFB, INP)
- **Logs** — Real-time serverless function logs
- **Build Logs** — Detailed build output for every deployment

> [!note]
> Vercel Analytics uses a privacy-friendly approach — no cookies, GDPR-compliant by default. Speed Insights collects real-user performance data (RUM), not synthetic tests.

---

## Deployment Protection

```json
// vercel.json
{
  "passwordProtection": {
    "deploymentType": "preview"
  }
}
```

Or in the dashboard: **Project Settings → Deployment Protection**

Options:
- **Vercel Authentication** — Only your team can access
- **Password Protection** — Set a shared password
- **Trusted IPs** — Allow only specific IP ranges

---

## Monorepo Support

For monorepos (Turborepo, Nx, etc.):

```json
// vercel.json at the root
{
  "buildCommand": "cd ../.. && npx turbo build --filter=web",
  "installCommand": "cd ../.. && npm install"
}
```

Or set the Root Directory in project settings to `apps/web` and let Vercel handle it.

> [!tip]
> Vercel integrates natively with **Turborepo**. It uses Remote Caching to share build artifacts across team members and CI, dramatically speeding up builds.

---

## Key Takeaways

- Vercel provides **zero-config deployment** for Next.js — push to Git and it builds automatically
- Every PR gets a **preview deployment** with a unique URL
- Environment variables are separated into **Production**, **Preview**, and **Development** scopes
- Place serverless functions **near your database** using region configuration
- Use `@vercel/analytics` and `@vercel/speed-insights` for monitoring
- `NEXT_PUBLIC_` vars are exposed to the client — keep secrets server-only
- Use `vercel.json` for headers, redirects, regions, and other custom config
- Supports monorepos natively with Turborepo integration
