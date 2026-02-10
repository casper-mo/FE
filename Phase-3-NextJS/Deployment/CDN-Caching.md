# CDN and Edge Caching Strategies

A well-configured CDN (Content Delivery Network) can serve your Next.js pages from edge locations worldwide, dramatically reducing latency. This guide covers `Cache-Control` headers, CDN configuration, and patterns for CloudFront and Cloudflare.

---

## Cache-Control Headers

The `Cache-Control` HTTP header is the primary mechanism for controlling how CDNs, browsers, and proxies cache your responses.

### Common Directives

| Directive | Meaning |
|-----------|---------|
| `public` | Any cache (CDN, browser) can store this |
| `private` | Only the browser can cache (not CDN) |
| `max-age=N` | Cache for N seconds |
| `s-maxage=N` | Cache on shared caches (CDN) for N seconds |
| `no-store` | Never cache anywhere |
| `no-cache` | Cache but always revalidate before serving |
| `must-revalidate` | After max-age expires, must revalidate before serving stale |
| `stale-while-revalidate=N` | Serve stale for N seconds while fetching fresh in background |
| `immutable` | Content will never change (used for hashed assets) |

---

## Setting Headers in Next.js

### Via `next.config.ts`

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  headers: async () => [
    {
      // Static assets with hashed filenames — cache forever
      source: "/_next/static/:path*",
      headers: [
        {
          key: "Cache-Control",
          value: "public, max-age=31536000, immutable",
        },
      ],
    },
    {
      // Public images — cache for 1 day, revalidate in background
      source: "/images/:path*",
      headers: [
        {
          key: "Cache-Control",
          value: "public, max-age=86400, stale-while-revalidate=43200",
        },
      ],
    },
    {
      // API routes — no CDN caching
      source: "/api/:path*",
      headers: [
        {
          key: "Cache-Control",
          value: "private, no-store",
        },
      ],
    },
    {
      // HTML pages — short cache with stale-while-revalidate
      source: "/:path*",
      headers: [
        {
          key: "Cache-Control",
          value: "public, s-maxage=60, stale-while-revalidate=300",
        },
      ],
    },
  ],
};

export default nextConfig;
```

### Via Route Handlers

```tsx
// app/api/products/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  const products = await getProducts();

  return NextResponse.json(products, {
    headers: {
      "Cache-Control": "public, s-maxage=120, stale-while-revalidate=600",
    },
  });
}
```

### Via Middleware

```tsx
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // Cache marketing pages aggressively
  if (request.nextUrl.pathname.startsWith("/marketing")) {
    response.headers.set(
      "Cache-Control",
      "public, s-maxage=3600, stale-while-revalidate=86400"
    );
  }

  // Never cache authenticated routes on CDN
  if (request.nextUrl.pathname.startsWith("/dashboard")) {
    response.headers.set("Cache-Control", "private, no-store");
  }

  return response;
}
```

> [!warning]
> Be very careful caching pages that contain user-specific data. Using `public` on a page that shows a user's name or dashboard will serve **one user's data to everyone**.

---

## The Stale-While-Revalidate Pattern

This is the most important caching pattern for performance:

```
Cache-Control: public, s-maxage=60, stale-while-revalidate=3600
```

What happens:
1. **0–60s**: CDN serves cached response (fresh)
2. **60–3660s**: CDN serves stale cached response AND fetches fresh content in background
3. **After 3660s**: Cache entry is removed; next request goes to origin

```
T=0     → CDN MISS → Fetch from origin → Cache → Serve
T=30s   → CDN HIT (fresh)
T=90s   → CDN HIT (stale) + background refetch to origin
T=91s   → CDN HIT (fresh, new content)
```

> [!tip]
> `stale-while-revalidate` gives you the **best of both worlds**: users always get instant responses (even if slightly stale), while the CDN updates itself in the background.

---

## CloudFront Configuration

### Next.js with CloudFront

```tsx
// next.config.ts — Headers for CloudFront
const nextConfig: NextConfig = {
  headers: async () => [
    {
      // ISR-like behavior via CDN headers
      source: "/blog/:path*",
      headers: [
        {
          key: "Cache-Control",
          value: "public, s-maxage=300, stale-while-revalidate=86400",
        },
      ],
    },
  ],
};
```

### CloudFront Cache Policy (Terraform Example)

```hcl
resource "aws_cloudfront_cache_policy" "nextjs" {
  name        = "nextjs-cache-policy"
  min_ttl     = 0
  default_ttl = 0       # Respect origin Cache-Control headers
  max_ttl     = 31536000 # 1 year max

  parameters_in_cache_key_and_forwarded_to_origin {
    headers_config {
      header_behavior = "whitelist"
      headers {
        items = ["Host", "RSC", "Next-Router-State-Tree", "Next-Router-Prefetch"]
      }
    }
    cookies_config {
      cookie_behavior = "none"  # Don't include cookies in cache key
    }
    query_strings_config {
      query_string_behavior = "all"
    }
  }
}
```

> [!note]
> When using CloudFront with Next.js, you must forward the `RSC`, `Next-Router-State-Tree`, and `Next-Router-Prefetch` headers. Next.js uses these to differentiate between HTML and RSC payload requests for the same URL.

### Cache Behavior for Static Assets

```hcl
resource "aws_cloudfront_distribution" "nextjs" {
  # Static assets — long cache
  ordered_cache_behavior {
    path_pattern     = "/_next/static/*"
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "nextjs-origin"

    min_ttl     = 31536000
    default_ttl = 31536000
    max_ttl     = 31536000
    compress    = true
  }

  # Default — respect origin headers
  default_cache_behavior {
    allowed_methods  = ["DELETE", "GET", "HEAD", "OPTIONS", "PATCH", "POST", "PUT"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "nextjs-origin"

    min_ttl     = 0
    default_ttl = 0
    max_ttl     = 31536000
  }
}
```

---

## Cloudflare Configuration

### Page Rules

```
# Cache blog pages for 5 minutes
URL: myapp.com/blog/*
Cache Level: Cache Everything
Edge Cache TTL: 300
Browser Cache TTL: 60

# Bypass cache for dashboard
URL: myapp.com/dashboard/*
Cache Level: Bypass
```

### Cache Rules (Modern)

```tsx
// Cloudflare Worker for advanced caching
export default {
  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    // Static assets — cache aggressively
    if (url.pathname.startsWith("/_next/static/")) {
      const response = await fetch(request);
      const headers = new Headers(response.headers);
      headers.set(
        "Cache-Control",
        "public, max-age=31536000, immutable"
      );
      return new Response(response.body, { ...response, headers });
    }

    // API routes — never cache on CDN
    if (url.pathname.startsWith("/api/")) {
      const response = await fetch(request);
      const headers = new Headers(response.headers);
      headers.set("Cache-Control", "private, no-store");
      return new Response(response.body, { ...response, headers });
    }

    // All other pages — SWR pattern
    return fetch(request, {
      cf: {
        cacheTtl: 60,
        cacheEverything: true,
      },
    });
  },
};
```

> [!tip]
> Cloudflare supports `stale-while-revalidate` via their `cf` fetch options in Workers. For simple setups, Page Rules or Cache Rules are sufficient.

---

## Caching Strategy by Content Type

| Content | `Cache-Control` | Why |
|---------|----------------|-----|
| `/_next/static/*` | `public, max-age=31536000, immutable` | Hashed filenames, never changes |
| `/images/*` (public) | `public, max-age=86400, stale-while-revalidate=604800` | Change rarely |
| Marketing pages | `public, s-maxage=3600, stale-while-revalidate=86400` | Acceptable staleness |
| Blog posts | `public, s-maxage=300, stale-while-revalidate=3600` | Updated occasionally |
| API responses (public) | `public, s-maxage=60, stale-while-revalidate=300` | Changes more often |
| User-specific pages | `private, no-store` | Personalized content |
| Auth endpoints | `private, no-store, no-cache` | Security sensitive |

---

## Purging the CDN Cache

When content updates, you may need to purge the CDN cache:

### CloudFront Invalidation

```bash
aws cloudfront create-invalidation \
  --distribution-id E12345 \
  --paths "/blog/*" "/products/*"
```

### Cloudflare Purge

```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/ZONE_ID/purge_cache" \
  -H "Authorization: Bearer CF_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"files":["https://myapp.com/blog/post-1"]}'
```

### Integrating with Next.js Revalidation

```tsx
// app/api/revalidate/route.ts
import { revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const { tag, paths } = await request.json();

  // 1. Revalidate Next.js cache
  revalidateTag(tag);

  // 2. Purge CDN cache
  await fetch(`https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/purge_cache`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.CF_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ files: paths }),
  });

  return NextResponse.json({ revalidated: true });
}
```

> [!warning]
> CDN invalidation can take seconds to minutes to propagate globally. Always design your app to handle brief periods of stale content.

---

## Key Takeaways

- `Cache-Control` headers are the primary tool for controlling CDN behavior
- Use `s-maxage` for CDN cache duration (separate from browser `max-age`)
- `stale-while-revalidate` provides instant responses while updating in the background
- Use `immutable` for hashed static assets that never change
- **Never** cache user-specific pages publicly (`private, no-store`)
- Forward Next.js-specific headers (`RSC`, `Next-Router-State-Tree`) in your CDN config
- Combine Next.js revalidation with CDN cache purging for comprehensive invalidation
- Set different cache policies per path: aggressive for static, conservative for dynamic
