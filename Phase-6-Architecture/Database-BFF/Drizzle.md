# Drizzle ORM: Type-Safe SQL

## What is Drizzle?

Drizzle is a **lightweight, type-safe ORM** for TypeScript that sits closer to raw SQL than Prisma. You define schemas in TypeScript, and the query builder generates SQL that maps directly to your schema types.

> [!info] Drizzle Philosophy
> "If you know SQL, you know Drizzle." — Drizzle doesn't abstract away SQL; it makes it type-safe. The query builder mirrors SQL syntax closely.

---

## Drizzle vs Prisma

| Feature           | Drizzle                    | Prisma              |
| ----------------- | -------------------------- | ------------------- |
| Schema definition | TypeScript files           | `.prisma` DSL file  |
| Query style       | SQL-like builder           | Method chaining     |
| Bundle size       | ~7.4KB                     | ~200KB+ (client)    |
| Runtime           | Zero runtime overhead      | Generated client    |
| Migrations        | SQL files or push          | Auto-generated SQL  |
| Learning curve    | Know SQL → know Drizzle    | Custom query API    |
| Relations         | Explicit joins             | Automatic includes  |
| Serverless fit    | ✅ Excellent (tiny bundle) | ⚠️ Large cold start |
| Studio            | ✅ Drizzle Studio          | ✅ Prisma Studio    |

> [!tip] When to Choose Drizzle
>
> - Serverless/edge (small bundle matters)
> - You prefer SQL-like syntax
> - You want zero runtime generation
> - Working with Turso, Neon, or PlanetScale edge databases

---

## Setup

```bash
npm install drizzle-orm postgres
npm install -D drizzle-kit
```

---

## Schema Definition

```typescript
// db/schema.ts
import {
  pgTable,
  text,
  varchar,
  boolean,
  timestamp,
  integer,
  decimal,
  pgEnum,
  uuid,
  uniqueIndex,
} from "drizzle-orm/pg-core";
import { relations } from "drizzle-orm";

// ─── Enums ────────────────────────────────────────────
export const roleEnum = pgEnum("role", ["admin", "user", "viewer"]);
export const orderStatusEnum = pgEnum("order_status", [
  "pending",
  "confirmed",
  "shipped",
  "delivered",
  "cancelled",
]);

// ─── Users ────────────────────────────────────────────
export const users = pgTable(
  "users",
  {
    id: uuid("id").defaultRandom().primaryKey(),
    name: varchar("name", { length: 100 }).notNull(),
    email: varchar("email", { length: 255 }).notNull().unique(),
    password: text("password").notNull(),
    avatar: text("avatar"),
    role: roleEnum("role").default("user").notNull(),
    bio: text("bio"),
    createdAt: timestamp("created_at").defaultNow().notNull(),
    updatedAt: timestamp("updated_at").defaultNow().notNull(),
  },
  (table) => ({
    emailIdx: uniqueIndex("email_idx").on(table.email),
  }),
);

// ─── Profiles (One-to-One) ───────────────────────────
export const profiles = pgTable("profiles", {
  id: uuid("id").defaultRandom().primaryKey(),
  website: text("website"),
  github: varchar("github", { length: 100 }),
  twitter: varchar("twitter", { length: 100 }),
  userId: uuid("user_id")
    .notNull()
    .unique()
    .references(() => users.id, { onDelete: "cascade" }),
});

// ─── Posts ────────────────────────────────────────────
export const posts = pgTable("posts", {
  id: uuid("id").defaultRandom().primaryKey(),
  title: varchar("title", { length: 200 }).notNull(),
  slug: varchar("slug", { length: 250 }).notNull().unique(),
  content: text("content").notNull(),
  excerpt: text("excerpt"),
  published: boolean("published").default(false).notNull(),
  publishedAt: timestamp("published_at"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
  authorId: uuid("author_id")
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),
});

// ─── Comments ─────────────────────────────────────────
export const comments = pgTable("comments", {
  id: uuid("id").defaultRandom().primaryKey(),
  text: text("text").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  authorId: uuid("author_id")
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),
  postId: uuid("post_id")
    .notNull()
    .references(() => posts.id, { onDelete: "cascade" }),
});

// ─── Orders ───────────────────────────────────────────
export const orders = pgTable("orders", {
  id: uuid("id").defaultRandom().primaryKey(),
  total: decimal("total", { precision: 10, scale: 2 }).notNull(),
  status: orderStatusEnum("status").default("pending").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  userId: uuid("user_id")
    .notNull()
    .references(() => users.id),
});

export const orderItems = pgTable("order_items", {
  id: uuid("id").defaultRandom().primaryKey(),
  name: varchar("name", { length: 200 }).notNull(),
  quantity: integer("quantity").notNull(),
  price: decimal("price", { precision: 10, scale: 2 }).notNull(),
  orderId: uuid("order_id")
    .notNull()
    .references(() => orders.id, { onDelete: "cascade" }),
});
```

---

## Relations

```typescript
// db/schema.ts (continued)
export const usersRelations = relations(users, ({ one, many }) => ({
  profile: one(profiles, {
    fields: [users.id],
    references: [profiles.userId],
  }),
  posts: many(posts),
  comments: many(comments),
  orders: many(orders),
}));

export const postsRelations = relations(posts, ({ one, many }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id],
  }),
  comments: many(comments),
}));

export const commentsRelations = relations(comments, ({ one }) => ({
  author: one(users, {
    fields: [comments.authorId],
    references: [users.id],
  }),
  post: one(posts, {
    fields: [comments.postId],
    references: [posts.id],
  }),
}));

export const ordersRelations = relations(orders, ({ one, many }) => ({
  user: one(users, {
    fields: [orders.userId],
    references: [users.id],
  }),
  items: many(orderItems),
}));

export const orderItemsRelations = relations(orderItems, ({ one }) => ({
  order: one(orders, {
    fields: [orderItems.orderId],
    references: [orders.id],
  }),
}));
```

---

## Database Client

```typescript
// db/index.ts
import { drizzle } from "drizzle-orm/postgres-js";
import postgres from "postgres";
import * as schema from "./schema";

const connectionString = process.env.DATABASE_URL!;

// For query (connection pool)
const client = postgres(connectionString);
export const db = drizzle(client, { schema });

// Type exports
export type Database = typeof db;
```

---

## Query Builder

### Select (Read)

```typescript
import { eq, and, like, gte, desc, count, sql } from "drizzle-orm";
import { db } from "@/db";
import { users, posts, comments } from "@/db/schema";

// Find all users
const allUsers = await db.select().from(users);

// Find by ID
const user = await db.select().from(users).where(eq(users.id, userId)).limit(1);

// Select specific fields
const userEmails = await db
  .select({ id: users.id, email: users.email, name: users.name })
  .from(users);

// Filters
const admins = await db
  .select()
  .from(users)
  .where(
    and(
      eq(users.role, "admin"),
      like(users.name, "%John%"),
      gte(users.createdAt, new Date("2025-01-01")),
    ),
  )
  .orderBy(desc(users.createdAt))
  .limit(20)
  .offset(0);

// Count
const [{ total }] = await db
  .select({ total: count() })
  .from(users)
  .where(eq(users.role, "user"));
```

### Relational Queries (like Prisma `include`)

```typescript
// Using the relational query API
const usersWithPosts = await db.query.users.findMany({
  with: {
    posts: {
      where: eq(posts.published, true),
      orderBy: desc(posts.createdAt),
      limit: 5,
    },
    profile: true,
  },
});

const singleUser = await db.query.users.findFirst({
  where: eq(users.email, "john@example.com"),
  with: {
    profile: true,
    posts: {
      with: {
        comments: {
          with: { author: true },
        },
      },
    },
  },
});
```

### Joins

```typescript
// Inner join
const postsWithAuthors = await db
  .select({
    postTitle: posts.title,
    authorName: users.name,
    authorEmail: users.email,
  })
  .from(posts)
  .innerJoin(users, eq(posts.authorId, users.id))
  .where(eq(posts.published, true));

// Left join
const usersWithOrderCount = await db
  .select({
    userId: users.id,
    userName: users.name,
    orderCount: count(orders.id),
  })
  .from(users)
  .leftJoin(orders, eq(users.id, orders.userId))
  .groupBy(users.id, users.name);
```

### Insert

```typescript
// Insert one
const [newUser] = await db
  .insert(users)
  .values({
    name: "John Doe",
    email: "john@example.com",
    password: hashedPassword,
  })
  .returning();

// Insert many
await db
  .insert(users)
  .values([
    { name: "Alice", email: "alice@test.com", password: hash1 },
    { name: "Bob", email: "bob@test.com", password: hash2 },
  ])
  .onConflictDoNothing();
```

### Update

```typescript
const [updated] = await db
  .update(users)
  .set({ name: "John Smith", updatedAt: new Date() })
  .where(eq(users.id, userId))
  .returning();
```

### Delete

```typescript
await db.delete(users).where(eq(users.id, userId));
```

### Raw SQL

```typescript
const result = await db.execute(
  sql`SELECT * FROM users WHERE email = ${email} LIMIT 1`,
);
```

---

## Migrations

### `drizzle.config.ts`

```typescript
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

### Commands

```bash
# Generate migration from schema changes
npx drizzle-kit generate

# Apply migrations
npx drizzle-kit migrate

# Push schema directly (dev only, no migration files)
npx drizzle-kit push

# Open Drizzle Studio
npx drizzle-kit studio
```

---

## Transactions

```typescript
await db.transaction(async (tx) => {
  const [user] = await tx.select().from(users).where(eq(users.id, userId));

  if (Number(user.balance) < total) {
    tx.rollback();
    return;
  }

  await tx
    .update(users)
    .set({ balance: sql`${users.balance} - ${total}` })
    .where(eq(users.id, userId));

  await tx.insert(orders).values({ userId, total, status: "confirmed" });
});
```

---

## Key Takeaways

> [!abstract] Summary
>
> - Drizzle = **SQL-like, type-safe ORM** defined entirely in TypeScript
> - **Tiny bundle** (~7KB) — ideal for serverless and edge
> - Schema defined with `pgTable()`, `mysqlTable()`, or `sqliteTable()`
> - Two query styles: **SQL-like builder** and **relational queries** (like Prisma `include`)
> - Supports JOINs, aggregations, raw SQL, and transactions
> - Choose Drizzle over Prisma when bundle size, edge compat, or SQL closeness matters
> - Use `drizzle-kit generate` for SQL migration files
