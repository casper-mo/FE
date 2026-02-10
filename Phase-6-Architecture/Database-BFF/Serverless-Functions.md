# Serverless Functions: Cold Starts, Limits, Best Practices

## What is Serverless?

Serverless functions are **event-driven compute units** that run on demand. You write a function, deploy it, and the cloud provider handles scaling, infrastructure, and billing (pay per invocation, not per server).

> [!info] Serverless in Next.js
> Every **API Route** and **Server Action** in Next.js runs as a serverless function on Vercel. Each request spins up a function instance, executes, and shuts down.

---

## How Serverless Works

```
Request → Cold Start (if no warm instance)
              ↓
          Initialize runtime (Node.js)
              ↓
          Load your code + dependencies
              ↓
          Execute handler
              ↓
          Return response
              ↓
          Function stays "warm" for ~5-15 mins
              ↓
          Next request hits warm instance (fast!)
              ↓
          After idle period → function shuts down
              ↓
          Next request → Cold start again
```

---

## Cold Starts

A **cold start** happens when a serverless function must initialize from scratch — no warm instance is available.

### What Causes Cold Starts?

| Cause                                 | Impact                    |
| ------------------------------------- | ------------------------- |
| First request after deployment        | Always cold               |
| Idle timeout (5-15 min on Vercel)     | Cold on next request      |
| Scaling up (new concurrent instances) | Each new instance is cold |
| Large bundle size                     | Slower initialization     |
| Many dependencies                     | More to load              |
| Database connections                  | Connection setup time     |

### Cold Start Mitigation

#### 1. Reduce Bundle Size

```typescript
// ❌ Bad — imports entire library
import _ from "lodash";
const result = _.pick(obj, ["name", "email"]);

// ✅ Good — import only what you need
import pick from "lodash/pick";
const result = pick(obj, ["name", "email"]);

// ✅ Better — use native JS
const { name, email } = obj;
```

#### 2. Move Initialization Outside the Handler

```typescript
// ❌ Bad — creates client on every request
export async function GET() {
  const db = new PrismaClient(); // Cold on every invocation
  const users = await db.user.findMany();
  return Response.json(users);
}

// ✅ Good — initialize once, reuse across warm invocations
import { db } from "@/lib/db"; // Singleton, initialized once

export async function GET() {
  const users = await db.user.findMany();
  return Response.json(users);
}
```

#### 3. Use Edge Runtime for Lightweight Functions

```typescript
// app/api/hello/route.ts
export const runtime = "edge"; // Starts in ~1ms instead of ~250ms

export function GET() {
  return Response.json({ message: "Hello from the edge!" });
}
```

> [!tip] Edge vs Node.js Runtime
> | | Edge Runtime | Node.js Runtime |
> |---|---|---|
> | Cold start | ~1-5ms | ~250-500ms |
> | API surface | Limited (Web APIs only) | Full Node.js |
> | Max execution | 30s | 10s-300s (plan dependent) |
> | Bundle limit | 4MB | 250MB |
> | Best for | Simple, fast responses | Heavy computation, DB access |

---

## Execution Limits

### Vercel Limits

| Resource              | Hobby       | Pro         | Enterprise  |
| --------------------- | ----------- | ----------- | ----------- |
| Execution time        | 10s         | 60s         | 900s        |
| Memory                | 1024 MB     | 3008 MB     | 3008 MB     |
| Request body          | 4.5 MB      | 4.5 MB      | 4.5 MB      |
| Response body         | 4.5 MB      | 4.5 MB      | 4.5 MB      |
| Environment variables | 64 KB total | 64 KB total | 64 KB total |

### Common Limit Issues

```typescript
// ❌ Will timeout — processing large files in a serverless function
export async function POST(request: Request) {
  const file = await request.blob(); // 50MB file
  const processed = await processVideo(file); // Takes 120 seconds
  return Response.json({ url: processed.url });
}

// ✅ Solution — use background jobs or streaming
export async function POST(request: Request) {
  const file = await request.blob();
  // Queue for background processing
  await queue.send({ fileId: await uploadToS3(file) });
  return Response.json({
    status: "processing",
    message: "Check back in a few minutes",
  });
}
```

---

## Connection Pooling

> [!warning] The Serverless Connection Problem
> Each serverless function instance opens its own database connection. At scale, hundreds of concurrent functions can overwhelm the database connection limit (typically 50-200).

### PgBouncer (Connection Pooler)

```
Functions → PgBouncer → PostgreSQL
  (100s)     (pool)      (20 conns)
```

### Prisma Accelerate

```bash
# Use Prisma Accelerate — managed connection pooling
npm install @prisma/extension-accelerate
```

```typescript
// lib/db.ts
import { PrismaClient } from "@prisma/client/edge";
import { withAccelerate } from "@prisma/extension-accelerate";

export const db = new PrismaClient().$extends(withAccelerate());

// Now your Prisma Client uses Prisma's connection pool
// instead of opening direct connections
```

### Neon Serverless Driver (HTTP)

```typescript
// Uses HTTP — no persistent connections needed
import { neon } from "@neondatabase/serverless";
const sql = neon(process.env.DATABASE_URL!);
const result = await sql`SELECT * FROM users LIMIT 10`;
```

### Upstash Redis (HTTP)

```typescript
// HTTP-based — no connection pool needed
import { Redis } from "@upstash/redis";
const redis = Redis.fromEnv();
await redis.set("key", "value");
```

---

## Function Bundling and Tree-Shaking

### Keep Functions Small

```typescript
// Each route handler is bundled separately
// app/api/users/route.ts only bundles what it imports

// ❌ Bad — barrel file imports everything
import {
  userService,
  orderService,
  paymentService,
  notificationService,
} from "@/services";
// Even if you only use userService, the bundler may include all

// ✅ Good — direct imports
import { userService } from "@/services/userService";
```

### Analyze Bundle Size

```bash
# Check what's in your serverless function bundle
npx @next/bundle-analyzer

# Or use Vercel's function size indicator in the dashboard
```

### Dynamic Imports for Conditional Dependencies

```typescript
export async function POST(request: Request) {
  const { action } = await request.json();

  if (action === "generate-pdf") {
    // Only loaded when needed — not in every invocation
    const { generatePDF } = await import("@/lib/pdf-generator");
    const pdf = await generatePDF(data);
    return new Response(pdf, {
      headers: { "Content-Type": "application/pdf" },
    });
  }

  return Response.json({ error: "Unknown action" }, { status: 400 });
}
```

---

## Best Practices for Next.js API Routes and Server Actions

### 1. Validate Input Early

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
  password: z.string().min(8),
});

export async function POST(request: Request) {
  const body = await request.json();
  const result = createUserSchema.safeParse(body);

  if (!result.success) {
    return Response.json(
      { error: "Validation failed", details: result.error.flatten() },
      { status: 400 },
    );
  }

  // Proceed with validated data
  const user = await createUser(result.data);
  return Response.json(user, { status: 201 });
}
```

### 2. Handle Errors Gracefully

```typescript
export async function GET(request: Request) {
  try {
    const data = await fetchData();
    return Response.json(data);
  } catch (error) {
    console.error("API Error:", error);

    if (error instanceof AuthError) {
      return Response.json({ error: "Unauthorized" }, { status: 401 });
    }
    if (error instanceof NotFoundError) {
      return Response.json({ error: "Not found" }, { status: 404 });
    }

    return Response.json({ error: "Internal server error" }, { status: 500 });
  }
}
```

### 3. Set Proper Cache Headers

```typescript
export async function GET() {
  const products = await db.product.findMany({ where: { active: true } });

  return Response.json(products, {
    headers: {
      "Cache-Control": "public, s-maxage=60, stale-while-revalidate=300",
    },
  });
}
```

### 4. Use Streaming for Long Responses

```typescript
export async function GET() {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      for await (const chunk of generateLargeReport()) {
        controller.enqueue(encoder.encode(JSON.stringify(chunk) + "\n"));
      }
      controller.close();
    },
  });

  return new Response(stream, {
    headers: { "Content-Type": "application/x-ndjson" },
  });
}
```

### 5. Server Actions Best Practices

```typescript
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";

const updateProfileSchema = z.object({
  name: z.string().min(1).max(100),
  bio: z.string().max(500).optional(),
});

export async function updateProfile(formData: FormData) {
  // 1. Authenticate
  const session = await getSession();
  if (!session) throw new Error("Unauthorized");

  // 2. Validate
  const data = updateProfileSchema.parse({
    name: formData.get("name"),
    bio: formData.get("bio"),
  });

  // 3. Perform action
  await db.user.update({
    where: { id: session.userId },
    data,
  });

  // 4. Revalidate cached data
  revalidatePath("/profile");
}
```

---

## Key Takeaways

> [!abstract] Summary
>
> - Serverless functions run **on demand** — pay per invocation, auto-scale
> - **Cold starts** are the main performance concern — reduce bundle size, initialize outside handler
> - **Edge runtime** has ~1ms cold start but limited API surface
> - Use **connection pooling** (PgBouncer, Prisma Accelerate, HTTP-based drivers) to avoid connection exhaustion
> - Keep functions **small and focused** — one responsibility per route
> - **Validate input**, handle errors, set cache headers, stream long responses
> - Know your platform's limits (execution time, memory, payload size)
