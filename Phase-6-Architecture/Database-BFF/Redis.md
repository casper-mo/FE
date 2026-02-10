# Redis for Caching and Sessions

## What is Redis?

Redis is an **in-memory data store** used as a database, cache, message broker, and session store. It's extremely fast because data lives in RAM, not on disk.

> [!info] Why Redis?
>
> - **Speed**: Sub-millisecond reads/writes (in-memory)
> - **Versatility**: Strings, hashes, lists, sets, sorted sets, streams
> - **Persistence**: Optional disk persistence (RDB snapshots, AOF logs)
> - **Pub/Sub**: Real-time messaging between services

---

## Data Types

### Strings

The simplest type — key-value pairs.

```bash
SET user:123:name "John Doe"
GET user:123:name                    # → "John Doe"
SET user:123:session "abc123" EX 3600  # expires in 1 hour
TTL user:123:session                 # → remaining time in seconds
INCR page:views                      # atomic increment
```

### Hashes

Like an object — field-value pairs under one key.

```bash
HSET user:123 name "John" email "john@example.com" role "admin"
HGET user:123 name                   # → "John"
HGETALL user:123                     # → all fields and values
HDEL user:123 role
```

### Lists

Ordered collection — good for queues, recent items.

```bash
LPUSH recent:posts "post:456"        # push to left (front)
RPUSH recent:posts "post:789"        # push to right (back)
LRANGE recent:posts 0 9              # get first 10 items
LPOP recent:posts                    # pop from left
```

### Sets

Unordered collection of unique values.

```bash
SADD user:123:likes "post:1" "post:2" "post:3"
SISMEMBER user:123:likes "post:1"    # → 1 (true)
SMEMBERS user:123:likes              # → all members
SCARD user:123:likes                 # → count
```

### Sorted Sets

Like sets, but each member has a score — great for leaderboards, rankings.

```bash
ZADD leaderboard 100 "user:1" 85 "user:2" 92 "user:3"
ZRANGE leaderboard 0 -1 WITHSCORES  # → all, by score ascending
ZREVRANGE leaderboard 0 2           # → top 3
ZINCRBY leaderboard 5 "user:2"      # → increment score
```

---

## Caching Patterns

### Cache-Aside (Lazy Loading)

The most common pattern. Application checks cache first, falls back to DB, then populates cache.

```typescript
import Redis from "ioredis";

const redis = new Redis(process.env.REDIS_URL);

async function getUser(userId: string) {
  // 1. Check cache
  const cached = await redis.get(`user:${userId}`);
  if (cached) {
    return JSON.parse(cached);
  }

  // 2. Cache miss — fetch from DB
  const user = await db.user.findUnique({ where: { id: userId } });
  if (!user) return null;

  // 3. Store in cache (TTL: 5 minutes)
  await redis.set(`user:${userId}`, JSON.stringify(user), "EX", 300);

  return user;
}

// Invalidate on update
async function updateUser(userId: string, data: UpdateUserInput) {
  const user = await db.user.update({ where: { id: userId }, data });
  await redis.del(`user:${userId}`); // Invalidate cache
  return user;
}
```

### Write-Through

Write to cache and DB simultaneously. Cache is always up to date.

```typescript
async function createPost(data: CreatePostInput) {
  // 1. Write to DB
  const post = await db.post.create({ data });

  // 2. Write to cache immediately
  await redis.set(`post:${post.id}`, JSON.stringify(post), "EX", 600);

  // 3. Invalidate list cache
  await redis.del("posts:latest");

  return post;
}
```

### Cache with Stale-While-Revalidate

```typescript
async function getPostsWithSWR() {
  const cacheKey = "posts:latest";
  const cached = await redis.get(cacheKey);

  if (cached) {
    // Return cached data immediately
    const data = JSON.parse(cached);

    // Check if nearing expiry — refresh in background
    const ttl = await redis.ttl(cacheKey);
    if (ttl < 60) {
      // Less than 60 seconds left — refresh async
      refreshPostsCache().catch(console.error);
    }

    return data;
  }

  return refreshPostsCache();
}

async function refreshPostsCache() {
  const posts = await db.post.findMany({
    where: { published: true },
    orderBy: { createdAt: "desc" },
    take: 20,
  });
  await redis.set("posts:latest", JSON.stringify(posts), "EX", 300);
  return posts;
}
```

---

## Session Storage with Redis

```typescript
// lib/session.ts
import Redis from "ioredis";
import { nanoid } from "nanoid";

const redis = new Redis(process.env.REDIS_URL);
const SESSION_TTL = 60 * 60 * 24 * 7; // 7 days

interface SessionData {
  userId: string;
  email: string;
  role: string;
}

export async function createSession(data: SessionData): Promise<string> {
  const sessionId = nanoid(32);
  await redis.set(
    `session:${sessionId}`,
    JSON.stringify(data),
    "EX",
    SESSION_TTL,
  );
  return sessionId;
}

export async function getSession(
  sessionId: string,
): Promise<SessionData | null> {
  const data = await redis.get(`session:${sessionId}`);
  if (!data) return null;

  // Extend session on access (sliding expiry)
  await redis.expire(`session:${sessionId}`, SESSION_TTL);
  return JSON.parse(data);
}

export async function destroySession(sessionId: string): Promise<void> {
  await redis.del(`session:${sessionId}`);
}

// Destroy all sessions for a user (e.g., on password change)
export async function destroyAllUserSessions(userId: string): Promise<void> {
  const keys = await redis.keys(`session:*`);
  for (const key of keys) {
    const data = await redis.get(key);
    if (data && JSON.parse(data).userId === userId) {
      await redis.del(key);
    }
  }
}
```

---

## Upstash Redis (Serverless)

Upstash is a **serverless Redis** service designed for edge and serverless environments. It uses HTTP-based connections (no persistent TCP), making it ideal for Vercel, Cloudflare Workers, etc.

```bash
npm install @upstash/redis
```

```typescript
// lib/redis.ts
import { Redis } from "@upstash/redis";

export const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL!,
  token: process.env.UPSTASH_REDIS_REST_TOKEN!,
});

// Usage is the same — HTTP under the hood
await redis.set("key", "value", { ex: 300 });
const value = await redis.get("key");
```

> [!success] Why Upstash for Serverless?
>
> - **HTTP-based** — no connection pool needed
> - **Pay per request** — no idle costs
> - **Edge compatible** — works in Vercel Edge, Cloudflare Workers
> - **Global replication** — low latency worldwide

---

## Next.js Integration

### Rate Limiting with Redis

```typescript
// middleware.ts
import { Redis } from "@upstash/redis";
import { Ratelimit } from "@upstash/ratelimit";
import { NextResponse, type NextRequest } from "next/server";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, "10 s"), // 10 requests per 10 seconds
  analytics: true,
});

export async function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith("/api")) {
    const ip = request.headers.get("x-forwarded-for") ?? "127.0.0.1";
    const { success, limit, remaining, reset } = await ratelimit.limit(ip);

    if (!success) {
      return NextResponse.json(
        { error: "Too many requests" },
        {
          status: 429,
          headers: {
            "X-RateLimit-Limit": limit.toString(),
            "X-RateLimit-Remaining": remaining.toString(),
            "X-RateLimit-Reset": reset.toString(),
          },
        },
      );
    }
  }

  return NextResponse.next();
}
```

### Caching API Responses

```typescript
// app/api/products/route.ts
import { redis } from "@/lib/redis";
import { db } from "@/lib/db";

export async function GET() {
  const cacheKey = "api:products";

  // Check cache
  const cached = await redis.get<Product[]>(cacheKey);
  if (cached) {
    return Response.json(cached, {
      headers: { "X-Cache": "HIT" },
    });
  }

  // Fetch from DB
  const products = await db.product.findMany({
    where: { active: true },
    orderBy: { name: "asc" },
  });

  // Cache for 5 minutes
  await redis.set(cacheKey, products, { ex: 300 });

  return Response.json(products, {
    headers: { "X-Cache": "MISS" },
  });
}
```

---

## Key Takeaways

> [!abstract] Summary
>
> - Redis = **in-memory data store** — sub-millisecond speed
> - Data types: strings, hashes, lists, sets, sorted sets
> - **Cache-aside** is the most common pattern (check cache → miss → fetch DB → populate cache)
> - Always set **TTL** (expiry) on cached data to prevent stale data
> - Use Redis for **session storage** — faster than DB, supports sliding expiry
> - **Upstash** for serverless — HTTP-based, pay-per-request, edge-compatible
> - Great for rate limiting, leaderboards, queues, and pub/sub
