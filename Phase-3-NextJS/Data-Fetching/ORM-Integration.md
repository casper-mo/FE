# Data Fetching with ORM (Prisma, Drizzle)

## Overview

In the App Router, Server Components can query databases **directly** using an ORM — no API layer needed. This guide covers Prisma and Drizzle setup, the singleton pattern, and best practices for production.

> [!info] Direct Database Access
> Server Components run only on the server, so you can safely import and use your ORM client directly. The database connection details never reach the client bundle.

---

## Prisma Setup in Next.js

### Installation

```bash
npm install prisma @prisma/client
npx prisma init
```

### The Singleton Pattern

In development, Next.js hot-reloads modules frequently, which creates **new Prisma Client instances** each time. This exhausts database connections. The singleton pattern prevents this.

```tsx
// lib/prisma.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query"] : [],
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

> [!warning] Why the Singleton?
> Without this pattern, `next dev` creates a new `PrismaClient` on every hot reload. After a few minutes of development, you'll see `Error: Too many database connections`. The singleton stores the instance on `globalThis` which persists across hot reloads.

### Schema Example

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  name      String
  email     String   @unique
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Server Components + Prisma Queries

```tsx
// app/posts/page.tsx
import { prisma } from "@/lib/prisma";

export default async function PostsPage() {
  const posts = await prisma.post.findMany({
    where: { published: true },
    include: {
      author: {
        select: { name: true },
      },
    },
    orderBy: { createdAt: "desc" },
  });

  return (
    <div>
      <h1>Blog Posts</h1>
      <ul>
        {posts.map((post) => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <p>By {post.author.name}</p>
            <time>{post.createdAt.toLocaleDateString()}</time>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Server Actions + Prisma Mutations

```tsx
// app/posts/actions.ts
"use server";

import { prisma } from "@/lib/prisma";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;
  const authorId = formData.get("authorId") as string;

  const post = await prisma.post.create({
    data: {
      title,
      content,
      authorId,
      published: false,
    },
  });

  revalidatePath("/posts");
  redirect(`/posts/${post.id}`);
}

export async function togglePublish(postId: string) {
  const post = await prisma.post.findUnique({ where: { id: postId } });
  if (!post) throw new Error("Post not found");

  await prisma.post.update({
    where: { id: postId },
    data: { published: !post.published },
  });

  revalidatePath("/posts");
  revalidatePath(`/posts/${postId}`);
}

export async function deletePost(postId: string) {
  await prisma.post.delete({ where: { id: postId } });
  revalidatePath("/posts");
}
```

---

## Drizzle Setup

### Installation

```bash
npm install drizzle-orm postgres
npm install -D drizzle-kit
```

### Schema Definition

```tsx
// db/schema.ts
import { pgTable, text, boolean, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: text("id").primaryKey().$defaultFn(() => crypto.randomUUID()),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

export const posts = pgTable("posts", {
  id: text("id").primaryKey().$defaultFn(() => crypto.randomUUID()),
  title: text("title").notNull(),
  content: text("content").notNull(),
  published: boolean("published").default(false).notNull(),
  authorId: text("author_id")
    .references(() => users.id)
    .notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});
```

### Database Client (Singleton)

```tsx
// db/index.ts
import { drizzle } from "drizzle-orm/postgres-js";
import postgres from "postgres";
import * as schema from "./schema";

const globalForDb = globalThis as unknown as {
  conn: postgres.Sql | undefined;
};

const conn = globalForDb.conn ?? postgres(process.env.DATABASE_URL!);

if (process.env.NODE_ENV !== "production") {
  globalForDb.conn = conn;
}

export const db = drizzle(conn, { schema });
```

### Drizzle Config

```tsx
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./db/schema.ts",
  out: "./db/migrations",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

### Server Components + Drizzle Queries

```tsx
// app/posts/page.tsx
import { db } from "@/db";
import { posts, users } from "@/db/schema";
import { desc, eq } from "drizzle-orm";

export default async function PostsPage() {
  const allPosts = await db
    .select({
      id: posts.id,
      title: posts.title,
      content: posts.content,
      authorName: users.name,
      createdAt: posts.createdAt,
    })
    .from(posts)
    .innerJoin(users, eq(posts.authorId, users.id))
    .where(eq(posts.published, true))
    .orderBy(desc(posts.createdAt));

  return (
    <div>
      <h1>Blog Posts</h1>
      <ul>
        {allPosts.map((post) => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <p>By {post.authorName}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Server Actions + Drizzle Mutations

```tsx
// app/posts/actions.ts
"use server";

import { db } from "@/db";
import { posts } from "@/db/schema";
import { eq } from "drizzle-orm";
import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  await db.insert(posts).values({
    title: formData.get("title") as string,
    content: formData.get("content") as string,
    authorId: formData.get("authorId") as string,
  });

  revalidatePath("/posts");
}

export async function deletePost(postId: string) {
  await db.delete(posts).where(eq(posts.id, postId));
  revalidatePath("/posts");
}
```

---

## Connection Pooling

> [!warning] Serverless Connection Limits
> In serverless environments (Vercel, AWS Lambda), each function invocation may create a new database connection. Use a connection pooler to avoid exhausting your database's connection limit.

### Prisma + Connection Pooler (PgBouncer / Prisma Accelerate)

```prisma
// prisma/schema.prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")        // Direct connection for migrations
  directUrl = env("DIRECT_DATABASE_URL") // Pooled URL for queries
}
```

### Drizzle + Neon Serverless

```tsx
// db/index.ts
import { drizzle } from "drizzle-orm/neon-http";
import { neon } from "@neondatabase/serverless";
import * as schema from "./schema";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

---

## Prisma vs Drizzle Comparison

| Feature             | Prisma                          | Drizzle                          |
| ------------------- | ------------------------------- | -------------------------------- |
| **Query Style**     | Method chaining (ORM-style)     | SQL-like builder                 |
| **Schema**          | `.prisma` file (custom DSL)     | TypeScript files                 |
| **Type Safety**     | Generated types                 | Inferred from schema             |
| **Migrations**      | `prisma migrate`                | `drizzle-kit`                    |
| **Bundle Size**     | Larger (client + engine)        | Lightweight                      |
| **SQL Closeness**   | Abstracted                      | Very close to raw SQL            |
| **Learning Curve**  | Easier for beginners            | Easier for SQL-experienced devs  |
| **Edge Runtime**    | Via Prisma Accelerate           | Native support                   |

---

## Key Takeaways

> [!summary]
> - **Always use the singleton pattern** for ORM clients in Next.js to prevent connection leaks during dev
> - Server Components can query databases **directly** — no API layer needed
> - Server Actions handle **mutations** (create, update, delete) with `revalidatePath` for cache invalidation
> - Use **connection pooling** in serverless environments (PgBouncer, Neon, Prisma Accelerate)
> - **Prisma** is more abstracted with a custom schema DSL; **Drizzle** is closer to raw SQL with TypeScript schemas
> - Protect database imports with the `server-only` package to prevent accidental client-side imports
> - Store the singleton on `globalThis` to survive hot module reloads in development
