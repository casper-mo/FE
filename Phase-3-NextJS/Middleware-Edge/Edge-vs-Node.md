# Edge Runtime vs Node.js Runtime

Next.js supports two server runtimes: **Edge** and **Node.js**. Understanding their differences is key to choosing the right runtime for each route.

---

## What Is the Edge Runtime?

The Edge Runtime is a lightweight JavaScript runtime that runs on CDN edge nodes close to users. It's based on **Web APIs** (like Service Workers) rather than Node.js APIs.

```
User in Tokyo → Edge node in Tokyo → Response
User in Berlin → Edge node in Berlin → Response
```

vs Node.js:

```
User in Tokyo → Server in US-East → Response (higher latency)
```

---

## Setting the Runtime

### Per-Route (App Router)

```tsx
// app/api/fast/route.ts
export const runtime = "edge";

export async function GET() {
  return new Response("Hello from the edge!");
}
```

```tsx
// app/fast-page/page.tsx
export const runtime = "edge";

export default function FastPage() {
  return <h1>Rendered at the edge</h1>;
}
```

### Default (Node.js)

If you don't specify, routes use the Node.js runtime:

```tsx
// app/api/data/route.ts
// No runtime export = Node.js runtime (default)

export async function GET() {
  const fs = await import("fs");
  // Node.js APIs work here
  return Response.json({ data: "Hello from Node.js" });
}
```

---

## Comparison Table

| Feature                  | Edge Runtime              | Node.js Runtime           |
| ------------------------ | ------------------------- | ------------------------- |
| Startup time             | ~0ms (cold start)         | ~250ms+ (cold start)      |
| Location                 | CDN edge nodes            | Single/multi region       |
| Max execution time       | ~30s (Vercel)             | ~300s (Vercel)            |
| Max bundle size          | ~4MB (Vercel)             | ~250MB                    |
| `fs` module              | ❌                        | ✅                        |
| Native Node modules      | ❌                        | ✅                        |
| Full Node.js APIs        | ❌                        | ✅                        |
| Web APIs (fetch, crypto) | ✅                        | ✅                        |
| WebAssembly              | ✅                        | ✅                        |
| Database connections     | HTTP-based only           | TCP + HTTP                |
| Streaming                | ✅                        | ✅                        |
| Middleware               | ✅ (always edge)          | N/A                       |

---

## Available APIs on Edge

The Edge Runtime provides standard Web APIs:

```ts
// ✅ Available on Edge
fetch("https://api.example.com/data");

crypto.randomUUID();
crypto.subtle.digest("SHA-256", data);

new TextEncoder().encode("hello");
new TextDecoder().decode(buffer);

new URL("https://example.com/path");
new URLSearchParams("a=1&b=2");

atob("base64string");
btoa("string");

setTimeout(() => {}, 1000);
setInterval(() => {}, 1000);

structuredClone(obj);

AbortController;
ReadableStream;
WritableStream;
TransformStream;
```

---

## What's NOT Available on Edge

```ts
// ❌ Not available on Edge
import fs from "fs";                    // No file system
import path from "path";                // No path module
import { createServer } from "http";    // No HTTP server
import { createConnection } from "net"; // No TCP sockets
import crypto from "crypto";            // Limited — use globalThis.crypto
import { exec } from "child_process";   // No child processes
import os from "os";                    // No OS module

// ❌ No native addons (C++ modules)
// ❌ No __dirname or __filename
// ❌ No process.env mutations (read-only)
// ❌ No Buffer (use Uint8Array instead)
```

> [!warning] If a library uses any Node.js-specific API internally (like `fs` or `net`), it will fail on the Edge Runtime — even if you don't use that functionality directly.

---

## Database Access on Edge

Traditional database drivers use TCP connections, which aren't available on Edge. Use HTTP-based alternatives:

```ts
// ✅ Edge-compatible database access

// Neon (Serverless PostgreSQL)
import { neon } from "@neondatabase/serverless";
const sql = neon(process.env.DATABASE_URL!);
const rows = await sql`SELECT * FROM users`;

// PlanetScale (MySQL)
import { connect } from "@planetscale/database";
const conn = connect({ url: process.env.DATABASE_URL });
const results = await conn.execute("SELECT * FROM users");

// Upstash Redis (HTTP-based)
import { Redis } from "@upstash/redis";
const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
});
await redis.set("key", "value");

// Prisma with Edge adapter
// prisma/schema.prisma: generator client { previewFeatures = ["driverAdapters"] }
import { PrismaClient } from "@prisma/client/edge";
```

> [!tip] If you need edge-compatible database access, look for libraries that use HTTP/WebSocket protocols instead of TCP connections.

---

## When to Use Edge Runtime

### ✅ Good Use Cases

- **Authentication/authorization** — Check tokens, redirect unauthenticated users
- **A/B testing** — Rewrite to variants based on cookies
- **Geolocation routing** — Serve localized content
- **Rate limiting** — Quick checks with Redis/KV stores
- **Header manipulation** — Add security headers, CORS
- **URL rewrites** — Proxy or rewrite requests
- **Simple API responses** — Return cached/precomputed data

### ❌ Bad Use Cases

- **Heavy computation** — CPU-intensive tasks (image processing, ML)
- **Long-running operations** — Background jobs, file processing
- **Direct database queries** — Unless using HTTP-based database
- **File system access** — Reading/writing files
- **Native module dependencies** — Libraries using C++ addons

---

## Performance Considerations

### Cold Start

```
Edge:   ~0ms  (pre-warmed V8 isolates)
Node:   ~250ms+ (full Node.js process spin-up)
```

### Latency

```
Edge:   Low (runs near user)
Node:   Depends on region (may be far from user)
```

### Execution Time

```
Edge:   Short tasks (< 30s)
Node:   Long tasks (up to 300s)
```

### Memory

```
Edge:   Limited (~128MB)
Node:   More generous (~1024MB+)
```

---

## Middleware Is Always Edge

```ts
// middleware.ts — ALWAYS runs on Edge Runtime
// You cannot change this — middleware is edge-only

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // This runs on every edge node globally
  return NextResponse.next();
}
```

> [!tip] Since middleware is always edge, use lightweight edge-compatible libraries (like `jose` instead of `jsonwebtoken`).

---

## Hybrid Approach

Use edge for fast middleware and routing, Node.js for heavy processing:

```tsx
// middleware.ts — Edge (auth check, redirect)
export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  if (!token) return NextResponse.redirect(new URL("/login", request.url));
  return NextResponse.next();
}
```

```tsx
// app/api/process-image/route.ts — Node.js (heavy processing)
// No runtime export = Node.js (default)
import sharp from "sharp"; // Native module, needs Node.js

export async function POST(request: Request) {
  const formData = await request.formData();
  const file = formData.get("image") as File;
  const buffer = await file.arrayBuffer();

  const optimized = await sharp(Buffer.from(buffer))
    .resize(800, 600)
    .webp({ quality: 80 })
    .toBuffer();

  return new Response(optimized, {
    headers: { "Content-Type": "image/webp" },
  });
}
```

```tsx
// app/api/geo/route.ts — Edge (fast geolocation lookup)
export const runtime = "edge";

export async function GET(request: Request) {
  const country = request.headers.get("x-vercel-ip-country") || "US";
  return Response.json({ country });
}
```

---

## Checking Runtime in Code

```ts
export async function GET() {
  const isEdge = typeof EdgeRuntime !== "undefined";
  const runtime = isEdge ? "edge" : "node";

  return Response.json({ runtime });
}
```

---

## Key Takeaways

- Edge Runtime runs on CDN edge nodes → near-zero cold starts, low latency
- Node.js Runtime supports all Node.js APIs → full flexibility, higher latency
- Edge cannot use `fs`, native modules, or TCP-based database drivers
- Use Edge for auth, redirects, geo-routing, rate limiting
- Use Node.js for heavy computation, file access, native dependencies
- Middleware always runs on Edge — use edge-compatible libraries
- Choose HTTP-based database clients for Edge (Neon, PlanetScale, Upstash)
- Default runtime is Node.js — explicitly set `export const runtime = "edge"` when needed
