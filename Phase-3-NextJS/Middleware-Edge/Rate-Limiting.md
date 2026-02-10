# Rate Limiting at the Edge

## Overview

Rate limiting controls how many requests a client can make within a time window. Implementing it in Next.js middleware (which runs at the Edge) means abusive requests are blocked **before** they reach your Server Components, API routes, or database.

---

## Rate Limiting Algorithms

### 1. Fixed Window

Counts requests in fixed time buckets (e.g., per minute).

```
Window: 12:00:00 – 12:01:00 → 100 requests allowed
Window: 12:01:00 – 12:02:00 → Counter resets
```

- **Pros**: Simple, low memory
- **Cons**: Burst at window boundaries (up to 2x limit if timed right)

### 2. Sliding Window

Smooths the boundary issue by interpolating between the current and previous windows.

```
Previous window (12:00–12:01): 80 requests
Current window (12:01–12:02, 30s in): 40 requests
Weighted count = 80 * 0.5 + 40 = 80
```

- **Pros**: Smoother rate enforcement
- **Cons**: Slightly more complex

### 3. Token Bucket

A bucket holds tokens. Each request consumes one token. Tokens refill at a fixed rate.

```
Bucket capacity: 10 tokens
Refill rate: 1 token/second
Request arrives → consume 1 token
Bucket empty → reject request (429)
```

- **Pros**: Handles bursts naturally, smooth over time
- **Cons**: Requires storing bucket state

### 4. Sliding Window Log

Stores timestamps of each request and counts those within the window.

- **Pros**: Most accurate
- **Cons**: Higher memory usage

> [!tip] For most applications, **sliding window** with Redis gives the best balance of accuracy and simplicity. **Token bucket** is ideal when you want to allow short bursts.

---

## Upstash Redis Rate Limiting

[Upstash](https://upstash.com/) provides a serverless Redis that works at the Edge (no persistent connections needed — uses HTTP).

### Installation

```bash
npm install @upstash/ratelimit @upstash/redis
```

### Environment Variables

```env
UPSTASH_REDIS_REST_URL=https://your-redis.upstash.io
UPSTASH_REDIS_REST_TOKEN=your_token_here
```

### Basic Middleware Implementation

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
});

// Allow 10 requests per 10 seconds per IP
const ratelimit = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(10, "10 s"),
  analytics: true, // Track analytics in Upstash dashboard
  prefix: "@upstash/ratelimit",
});

export async function middleware(request: NextRequest) {
  // Skip rate limiting for static assets
  if (
    request.nextUrl.pathname.startsWith("/_next") ||
    request.nextUrl.pathname.startsWith("/favicon.ico")
  ) {
    return NextResponse.next();
  }

  // Use IP address as identifier
  const ip = request.headers.get("x-forwarded-for")
    ?? request.headers.get("x-real-ip")
    ?? "127.0.0.1";

  const { success, limit, reset, remaining } = await ratelimit.limit(ip);

  if (!success) {
    return NextResponse.json(
      {
        error: "Too Many Requests",
        message: `Rate limit exceeded. Try again in ${Math.ceil((reset - Date.now()) / 1000)} seconds.`,
      },
      {
        status: 429,
        headers: {
          "X-RateLimit-Limit": limit.toString(),
          "X-RateLimit-Remaining": "0",
          "X-RateLimit-Reset": reset.toString(),
          "Retry-After": Math.ceil((reset - Date.now()) / 1000).toString(),
        },
      }
    );
  }

  // Add rate limit headers to successful responses
  const response = NextResponse.next();
  response.headers.set("X-RateLimit-Limit", limit.toString());
  response.headers.set("X-RateLimit-Remaining", remaining.toString());
  response.headers.set("X-RateLimit-Reset", reset.toString());

  return response;
}

export const config = {
  matcher: ["/api/:path*"],
};
```

> [!info] Upstash Redis communicates over HTTP (REST API), so it's compatible with Edge Runtime which doesn't support TCP connections.

---

## Different Limits for Different Routes

```ts
// lib/rate-limit.ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
});

export const rateLimiters = {
  // General API: 60 requests per minute
  api: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(60, "1 m"),
    prefix: "rl:api",
  }),

  // Auth endpoints: 5 requests per minute (prevent brute force)
  auth: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(5, "1 m"),
    prefix: "rl:auth",
  }),

  // File upload: 10 per hour
  upload: new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(10, "1 h"),
    prefix: "rl:upload",
  }),

  // Search: 30 per minute
  search: new Ratelimit({
    redis,
    limiter: Ratelimit.tokenBucket(30, "1 m", 30),
    prefix: "rl:search",
  }),
};
```

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";
import { rateLimiters } from "@/lib/rate-limit";

function getRateLimiter(pathname: string) {
  if (pathname.startsWith("/api/auth")) return rateLimiters.auth;
  if (pathname.startsWith("/api/upload")) return rateLimiters.upload;
  if (pathname.startsWith("/api/search")) return rateLimiters.search;
  return rateLimiters.api;
}

export async function middleware(request: NextRequest) {
  if (!request.nextUrl.pathname.startsWith("/api")) {
    return NextResponse.next();
  }

  const ip = request.headers.get("x-forwarded-for") ?? "127.0.0.1";
  const limiter = getRateLimiter(request.nextUrl.pathname);

  const { success, limit, reset, remaining } = await limiter.limit(ip);

  if (!success) {
    return NextResponse.json(
      { error: "Rate limit exceeded" },
      {
        status: 429,
        headers: {
          "Retry-After": Math.ceil((reset - Date.now()) / 1000).toString(),
        },
      }
    );
  }

  const response = NextResponse.next();
  response.headers.set("X-RateLimit-Limit", limit.toString());
  response.headers.set("X-RateLimit-Remaining", remaining.toString());

  return response;
}

export const config = {
  matcher: ["/api/:path*"],
};
```

---

## Authenticated User Rate Limiting

Rate limit by user ID instead of IP for authenticated users (prevents unfair limits for users behind shared IPs):

```ts
// middleware.ts
import { getToken } from "next-auth/jwt";
import { NextRequest, NextResponse } from "next/server";
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
});

const ratelimit = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(100, "1 m"),
  prefix: "rl:user",
});

export async function middleware(request: NextRequest) {
  const token = await getToken({ req: request, secret: process.env.AUTH_SECRET });

  // Use user ID if authenticated, otherwise IP
  const identifier = token?.sub
    ?? request.headers.get("x-forwarded-for")
    ?? "anonymous";

  const { success, remaining, reset } = await ratelimit.limit(identifier);

  if (!success) {
    return NextResponse.json(
      { error: "Too many requests" },
      {
        status: 429,
        headers: {
          "Retry-After": Math.ceil((reset - Date.now()) / 1000).toString(),
        },
      }
    );
  }

  return NextResponse.next();
}
```

---

## In-Memory Rate Limiting (No Redis)

For simple cases or local development, use an in-memory approach:

```ts
// lib/rate-limit-memory.ts

interface RateLimitEntry {
  count: number;
  resetTime: number;
}

const store = new Map<string, RateLimitEntry>();

export function rateLimit(
  identifier: string,
  limit: number = 10,
  windowMs: number = 60_000
): { success: boolean; remaining: number } {
  const now = Date.now();
  const entry = store.get(identifier);

  // Clean expired entries periodically
  if (store.size > 10000) {
    for (const [key, val] of store) {
      if (val.resetTime < now) store.delete(key);
    }
  }

  if (!entry || entry.resetTime < now) {
    store.set(identifier, { count: 1, resetTime: now + windowMs });
    return { success: true, remaining: limit - 1 };
  }

  if (entry.count >= limit) {
    return { success: false, remaining: 0 };
  }

  entry.count++;
  return { success: true, remaining: limit - entry.count };
}
```

> [!warning] In-memory rate limiting **does not work** across multiple serverless function instances or Edge locations. It's only suitable for single-process environments or development. Use Redis for production.

---

## Rate Limiting Server Actions

```ts
"use server";

import { headers } from "next/headers";
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(5, "1 m"),
  prefix: "rl:action",
});

export async function submitContactForm(formData: FormData) {
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "127.0.0.1";

  const { success } = await ratelimit.limit(`contact:${ip}`);

  if (!success) {
    return { error: "Too many submissions. Please wait a minute." };
  }

  // Process form...
  const email = formData.get("email") as string;
  const message = formData.get("message") as string;

  await saveContactMessage({ email, message });
  return { success: true };
}
```

---

## Client-Side: Handling 429 Responses

```tsx
"use client";

import { useState } from "react";

export function ApiButton() {
  const [error, setError] = useState<string | null>(null);
  const [retryAfter, setRetryAfter] = useState<number>(0);

  async function handleClick() {
    setError(null);

    const res = await fetch("/api/data");

    if (res.status === 429) {
      const retrySeconds = parseInt(res.headers.get("Retry-After") ?? "60");
      setRetryAfter(retrySeconds);
      setError(`Rate limited. Retry in ${retrySeconds}s.`);

      // Auto-retry after delay
      setTimeout(() => {
        setRetryAfter(0);
        setError(null);
      }, retrySeconds * 1000);

      return;
    }

    const data = await res.json();
    console.log(data);
  }

  return (
    <div>
      <button onClick={handleClick} disabled={retryAfter > 0}>
        {retryAfter > 0 ? `Wait ${retryAfter}s` : "Fetch Data"}
      </button>
      {error && <p className="text-red-500">{error}</p>}
    </div>
  );
}
```

---

## Key Takeaways

> [!summary]
> - Rate limiting in middleware blocks abusive traffic **before** it hits your app logic
> - **Sliding window** is the best general-purpose algorithm; **token bucket** handles bursts well
> - **Upstash Redis** is the go-to for Edge-compatible rate limiting (HTTP-based, no TCP)
> - Use different limits for different routes (strict on auth, relaxed on reads)
> - Identify users by **user ID** when authenticated, **IP** when anonymous
> - In-memory rate limiting doesn't scale across serverless instances — use Redis in production
> - Always return `429` status with `Retry-After` header for proper client handling
> - Rate limit Server Actions too, not just API routes
