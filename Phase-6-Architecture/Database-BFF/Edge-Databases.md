# Edge Databases: Turso, PlanetScale, Neon

## What Are Edge Databases?

Edge databases are **distributed, low-latency databases** designed to run close to users. They're optimized for serverless and edge computing environments (Vercel Edge Functions, Cloudflare Workers, etc.).

> [!info] Why Edge Databases?
> Traditional databases run in a single region. If your user is in Tokyo and your DB is in Virginia, every query adds ~150ms of network latency. Edge databases replicate data globally, reducing latency to single-digit milliseconds.

---

## Comparison Table

| Feature         | Turso                     | PlanetScale           | Neon                          |
| --------------- | ------------------------- | --------------------- | ----------------------------- |
| Engine          | libSQL (SQLite fork)      | MySQL (Vitess)        | PostgreSQL                    |
| Architecture    | Embedded replicas         | Distributed MySQL     | Serverless Postgres           |
| Branching       | ❌                        | ✅ DB branching       | ✅ DB branching               |
| Edge support    | ✅ Excellent              | ✅ Good               | ✅ Good                       |
| Connection type | HTTP or embedded          | HTTP or TCP           | HTTP (serverless driver), TCP |
| Cold start      | Minimal                   | Minimal               | ~100ms (scales to zero)       |
| Free tier       | 9GB, 500 DBs              | 5GB, 1 billion reads  | 0.5GB, 100 hours compute      |
| ORM support     | Drizzle, Prisma (adapter) | Prisma, Drizzle       | Prisma, Drizzle               |
| Best for        | Global low-latency reads  | MySQL apps, branching | Postgres apps, branching      |

---

## Turso (libSQL)

Turso uses **libSQL**, a fork of SQLite, with the ability to create **embedded read replicas** at the edge. Reads are instant (local replica), writes go to the primary.

### Setup

```bash
# Install Turso CLI
brew install tursodatabase/tap/turso

# Create a database
turso db create my-app

# Get connection URL
turso db show my-app --url

# Create an auth token
turso db tokens create my-app
```

### Drizzle + Turso

```bash
npm install @libsql/client drizzle-orm
npm install -D drizzle-kit
```

```typescript
// db/index.ts
import { drizzle } from "drizzle-orm/libsql";
import { createClient } from "@libsql/client";
import * as schema from "./schema";

const client = createClient({
  url: process.env.TURSO_DATABASE_URL!,
  authToken: process.env.TURSO_AUTH_TOKEN!,
});

export const db = drizzle(client, { schema });
```

```typescript
// db/schema.ts
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core";

export const users = sqliteTable("users", {
  id: text("id")
    .primaryKey()
    .$defaultFn(() => crypto.randomUUID()),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: integer("created_at", { mode: "timestamp" }).$defaultFn(
    () => new Date(),
  ),
});

export const posts = sqliteTable("posts", {
  id: text("id")
    .primaryKey()
    .$defaultFn(() => crypto.randomUUID()),
  title: text("title").notNull(),
  content: text("content").notNull(),
  published: integer("published", { mode: "boolean" }).default(false),
  authorId: text("author_id")
    .notNull()
    .references(() => users.id),
});
```

### Embedded Replicas

```typescript
// For even lower latency — embedded replica that syncs from primary
import { createClient } from "@libsql/client";

const client = createClient({
  url: "file:local-replica.db", // Local embedded replica
  syncUrl: process.env.TURSO_DATABASE_URL!,
  authToken: process.env.TURSO_AUTH_TOKEN!,
  syncInterval: 60, // Sync every 60 seconds
});

// Reads are instant (local file), writes go to primary
```

> [!success] Turso Strengths
>
> - Embedded replicas = near-zero read latency
> - SQLite-based — simple, reliable, well-understood
> - Tiny runtime — perfect for edge functions
> - Free tier is generous (9GB storage)

---

## PlanetScale (MySQL-Compatible)

PlanetScale is a **serverless MySQL platform** built on Vitess (the same technology that scales YouTube's database). It offers database branching for safe schema changes.

### Setup

```bash
# Install CLI
brew install planetscale/tap/pscale

# Login
pscale auth login

# Create database
pscale database create my-app --region us-east

# Create a branch (like git branches for your DB)
pscale branch create my-app add-orders-table
```

### Database Branching

```
main (production)
  └── add-orders-table (dev branch)
        ├── Make schema changes
        ├── Test with real data
        └── Create deploy request → merge to main
```

> [!tip] Branching Workflow
>
> 1. Create a branch from `main`
> 2. Make schema changes on the branch
> 3. Test locally against the branch
> 4. Create a **deploy request** (like a PR for your DB)
> 5. Review and merge — PlanetScale handles the migration

### Drizzle + PlanetScale

```bash
npm install @planetscale/database drizzle-orm
```

```typescript
// db/index.ts
import { drizzle } from "drizzle-orm/planetscale-serverless";
import { connect } from "@planetscale/database";
import * as schema from "./schema";

const connection = connect({
  host: process.env.DATABASE_HOST!,
  username: process.env.DATABASE_USERNAME!,
  password: process.env.DATABASE_PASSWORD!,
});

export const db = drizzle(connection, { schema });
```

```typescript
// db/schema.ts
import {
  mysqlTable,
  varchar,
  boolean,
  datetime,
  text,
} from "drizzle-orm/mysql-core";

export const users = mysqlTable("users", {
  id: varchar("id", { length: 36 })
    .primaryKey()
    .$defaultFn(() => crypto.randomUUID()),
  name: varchar("name", { length: 100 }).notNull(),
  email: varchar("email", { length: 255 }).notNull().unique(),
  createdAt: datetime("created_at").$defaultFn(() => new Date()),
});

export const posts = mysqlTable("posts", {
  id: varchar("id", { length: 36 })
    .primaryKey()
    .$defaultFn(() => crypto.randomUUID()),
  title: varchar("title", { length: 200 }).notNull(),
  content: text("content").notNull(),
  published: boolean("published").default(false),
  authorId: varchar("author_id", { length: 36 }).notNull(),
});
```

> [!warning] PlanetScale Note
> PlanetScale doesn't support foreign key constraints at the DB level (by Vitess design). Enforce relationships in your application code or ORM.

---

## Neon (Serverless Postgres)

Neon is a **serverless PostgreSQL** platform that separates storage and compute. It scales to zero when idle and supports database branching.

### Setup

```bash
# Create project at https://neon.tech
# Get connection string from dashboard
```

### Neon Serverless Driver

```bash
npm install @neondatabase/serverless drizzle-orm
```

```typescript
// db/index.ts
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";
import * as schema from "./schema";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

### With Connection Pooling (for long-running servers)

```typescript
// For non-serverless environments (Node.js servers)
import { Pool } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-serverless";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool, { schema });
```

### Neon Branching

```bash
# Create a branch (instant, copy-on-write)
neonctl branches create --name feature/add-orders --project-id my-project

# Each branch gets its own connection string
# Test schema changes without affecting production

# Delete branch when done
neonctl branches delete feature/add-orders --project-id my-project
```

> [!success] Neon Strengths
>
> - **Full PostgreSQL** — all Postgres features, extensions (PostGIS, pgvector)
> - **Scale to zero** — no cost when idle
> - **Instant branching** — copy-on-write, no data duplication
> - **Serverless driver** — works over HTTP in edge functions

---

## Connecting from Edge Functions

### Vercel Edge Function + Neon

```typescript
// app/api/users/route.ts
export const runtime = "edge"; // Run at the edge

import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";
import { users } from "@/db/schema";

export async function GET() {
  const sql = neon(process.env.DATABASE_URL!);
  const db = drizzle(sql);

  const allUsers = await db.select().from(users);

  return Response.json(allUsers);
}
```

### Vercel Edge Function + Turso

```typescript
// app/api/posts/route.ts
export const runtime = "edge";

import { createClient } from "@libsql/client/web"; // Web-compatible client
import { drizzle } from "drizzle-orm/libsql";
import { posts } from "@/db/schema";
import { eq } from "drizzle-orm";

export async function GET() {
  const client = createClient({
    url: process.env.TURSO_DATABASE_URL!,
    authToken: process.env.TURSO_AUTH_TOKEN!,
  });

  const db = drizzle(client);
  const publishedPosts = await db
    .select()
    .from(posts)
    .where(eq(posts.published, true));

  return Response.json(publishedPosts);
}
```

---

## Choosing the Right Edge Database

> [!tip] Decision Guide
>
> - Need **PostgreSQL** features/extensions? → **Neon**
> - Need **MySQL** compatibility or DB branching workflow? → **PlanetScale**
> - Need **lowest possible read latency** with embedded replicas? → **Turso**
> - Need **scale-to-zero** for cost savings? → **Neon** or **Turso**
> - Using **Vercel Edge Functions**? → All three work; Turso and Neon have best DX

---

## Key Takeaways

> [!abstract] Summary
>
> - Edge databases bring data **close to users** for low-latency queries
> - **Turso** — libSQL/SQLite with embedded replicas, tiny runtime, great for edge
> - **PlanetScale** — Serverless MySQL with DB branching, no foreign keys
> - **Neon** — Serverless PostgreSQL with branching and scale-to-zero
> - All support **HTTP-based connections** for edge/serverless compatibility
> - Use **Drizzle ORM** for the smallest bundle size at the edge
> - Database branching (PlanetScale, Neon) enables safe schema changes like git branches
