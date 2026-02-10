# Prisma ORM: Schema, Migrations, Relations, Queries

## What is Prisma?

Prisma is a **next-generation ORM** for Node.js and TypeScript. It provides a type-safe database client generated from your schema, automatic migrations, and an intuitive query API.

> [!info] Prisma Components
>
> - **Prisma Schema** — Define models, fields, relations in `prisma/schema.prisma`
> - **Prisma Client** — Auto-generated, type-safe query builder
> - **Prisma Migrate** — Declarative migrations
> - **Prisma Studio** — Visual database browser

---

## Prisma Schema

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── User Model ───────────────────────────────────────
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  avatar    String?
  role      Role     @default(USER)
  password  String
  bio       String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // Relations
  posts     Post[]
  comments  Comment[]
  profile   Profile?
  orders    Order[]

  @@index([email])
  @@map("users")   // table name in DB
}

enum Role {
  ADMIN
  USER
  VIEWER
}

// ─── Profile (One-to-One) ─────────────────────────────
model Profile {
  id       String  @id @default(cuid())
  website  String?
  github   String?
  twitter  String?
  userId   String  @unique
  user     User    @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("profiles")
}

// ─── Post Model ───────────────────────────────────────
model Post {
  id          String    @id @default(cuid())
  title       String
  slug        String    @unique
  content     String
  excerpt     String?
  published   Boolean   @default(false)
  publishedAt DateTime?
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  // Relations
  authorId    String
  author      User      @relation(fields: [authorId], references: [id], onDelete: Cascade)
  comments    Comment[]
  categories  CategoriesOnPosts[]

  @@index([authorId])
  @@index([slug])
  @@map("posts")
}

// ─── Comment Model ────────────────────────────────────
model Comment {
  id        String   @id @default(cuid())
  text      String
  createdAt DateTime @default(now())

  authorId  String
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  postId    String
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)

  @@map("comments")
}

// ─── Category (Many-to-Many) ──────────────────────────
model Category {
  id    String @id @default(cuid())
  name  String @unique
  slug  String @unique
  posts CategoriesOnPosts[]

  @@map("categories")
}

model CategoriesOnPosts {
  postId     String
  post       Post     @relation(fields: [postId], references: [id])
  categoryId String
  category   Category @relation(fields: [categoryId], references: [id])
  assignedAt DateTime @default(now())

  @@id([postId, categoryId])
  @@map("categories_on_posts")
}

// ─── Order Model ──────────────────────────────────────
model Order {
  id        String      @id @default(cuid())
  total     Decimal     @db.Decimal(10, 2)
  status    OrderStatus @default(PENDING)
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  userId    String
  user      User        @relation(fields: [userId], references: [id])
  items     OrderItem[]

  @@index([userId])
  @@map("orders")
}

model OrderItem {
  id        String  @id @default(cuid())
  name      String
  quantity  Int
  price     Decimal @db.Decimal(10, 2)
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)

  @@map("order_items")
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}
```

---

## Migrations

```bash
# Create and apply a migration
npx prisma migrate dev --name init

# Apply migrations in production
npx prisma migrate deploy

# Reset database (drop all data, reapply migrations)
npx prisma migrate reset

# Generate Prisma Client (after schema changes)
npx prisma generate

# Open Prisma Studio (visual DB browser)
npx prisma studio
```

> [!tip] Migration Workflow
>
> 1. Edit `schema.prisma`
> 2. Run `prisma migrate dev --name describe_change`
> 3. Prisma generates SQL migration file + applies it
> 4. Prisma Client is auto-regenerated with new types

---

## Singleton Pattern in Next.js

> [!warning] Why Singleton?
> Next.js hot-reloads in development, which can create multiple Prisma Client instances. This exhausts database connections.

```typescript
// lib/db.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log:
      process.env.NODE_ENV === "development"
        ? ["query", "error", "warn"]
        : ["error"],
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = db;
}
```

---

## Prisma Client: CRUD Operations

### Create

```typescript
// Create a single user
const user = await db.user.create({
  data: {
    name: "John Doe",
    email: "john@example.com",
    password: hashedPassword,
    profile: {
      create: {
        // Create related record inline
        website: "https://johndoe.com",
        github: "johndoe",
      },
    },
  },
  include: {
    profile: true,
  },
});

// Create many
const users = await db.user.createMany({
  data: [
    { name: "Alice", email: "alice@example.com", password: hash1 },
    { name: "Bob", email: "bob@example.com", password: hash2 },
  ],
  skipDuplicates: true, // Ignore conflicts
});
```

### Read

```typescript
// Find unique
const user = await db.user.findUnique({
  where: { email: "john@example.com" },
  include: { profile: true, posts: true },
});

// Find first (with filter)
const admin = await db.user.findFirst({
  where: { role: "ADMIN" },
});

// Find many with filters
const users = await db.user.findMany({
  where: {
    role: "USER",
    name: { contains: "John", mode: "insensitive" },
    createdAt: { gte: new Date("2025-01-01") },
  },
  select: {
    id: true,
    name: true,
    email: true,
    _count: { select: { posts: true } },
  },
  orderBy: { createdAt: "desc" },
  take: 20,
  skip: 0,
});

// Count
const total = await db.user.count({
  where: { role: "USER" },
});
```

### Update

```typescript
// Update one
const updated = await db.user.update({
  where: { id: "user-123" },
  data: {
    name: "John Smith",
    profile: {
      update: {
        website: "https://johnsmith.dev",
      },
    },
  },
  include: { profile: true },
});

// Upsert (create if not exists, update if exists)
const user = await db.user.upsert({
  where: { email: "john@example.com" },
  create: { name: "John", email: "john@example.com", password: hash },
  update: { name: "John Updated" },
});

// Update many
await db.post.updateMany({
  where: { authorId: "user-123", published: false },
  data: { published: true, publishedAt: new Date() },
});
```

### Delete

```typescript
// Delete one
await db.user.delete({
  where: { id: "user-123" },
});

// Delete many
await db.post.deleteMany({
  where: {
    published: false,
    createdAt: { lt: new Date("2024-01-01") },
  },
});
```

---

## Pagination with Prisma

### Offset Pagination

```typescript
async function getUsers(page: number, limit: number) {
  const [users, total] = await Promise.all([
    db.user.findMany({
      skip: (page - 1) * limit,
      take: limit,
      orderBy: { createdAt: "desc" },
    }),
    db.user.count(),
  ]);

  return {
    data: users,
    meta: { page, limit, total, totalPages: Math.ceil(total / limit) },
  };
}
```

### Cursor Pagination

```typescript
async function getUsersCursor(cursor: string | null, limit: number) {
  const users = await db.user.findMany({
    take: limit + 1,
    ...(cursor && {
      cursor: { id: cursor },
      skip: 1,
    }),
    orderBy: { id: "asc" },
  });

  const hasMore = users.length > limit;
  const data = hasMore ? users.slice(0, -1) : users;

  return {
    data,
    nextCursor: hasMore ? data[data.length - 1].id : null,
    hasMore,
  };
}
```

---

## Relations

### One-to-One: `User` ↔ `Profile`

```typescript
const userWithProfile = await db.user.findUnique({
  where: { id: "user-123" },
  include: { profile: true },
});
// userWithProfile.profile?.website
```

### One-to-Many: `User` → `Post[]`

```typescript
const userWithPosts = await db.user.findUnique({
  where: { id: "user-123" },
  include: {
    posts: {
      where: { published: true },
      orderBy: { createdAt: "desc" },
      take: 5,
    },
  },
});
```

### Many-to-Many: `Post` ↔ `Category`

```typescript
// Create post with categories
const post = await db.post.create({
  data: {
    title: "My Post",
    slug: "my-post",
    content: "Content here...",
    authorId: "user-123",
    categories: {
      create: [
        { category: { connect: { slug: "typescript" } } },
        { category: { connect: { slug: "react" } } },
      ],
    },
  },
  include: {
    categories: { include: { category: true } },
  },
});

// Query posts with specific category
const typescriptPosts = await db.post.findMany({
  where: {
    categories: {
      some: { category: { slug: "typescript" } },
    },
  },
});
```

---

## Transactions

```typescript
// Sequential transaction — operations run in sequence
const [updatedUser, newOrder] = await db.$transaction([
  db.user.update({
    where: { id: userId },
    data: { balance: { decrement: total } },
  }),
  db.order.create({ data: { userId, total, items: { create: orderItems } } }),
]);

// Interactive transaction — full control
const order = await db.$transaction(async (tx) => {
  const user = await tx.user.findUnique({ where: { id: userId } });
  if (!user || user.balance < total) {
    throw new Error("Insufficient balance");
  }

  await tx.user.update({
    where: { id: userId },
    data: { balance: { decrement: total } },
  });

  return tx.order.create({
    data: { userId, total, status: "CONFIRMED", items: { create: orderItems } },
  });
});
```

---

## Key Takeaways

> [!abstract] Summary
>
> - Prisma Schema defines models, relations, and enums in a readable DSL
> - `prisma migrate dev` generates SQL migrations from schema changes
> - Use the **singleton pattern** in Next.js to avoid connection exhaustion
> - Prisma Client provides type-safe CRUD, filters, pagination, and relation queries
> - Support for one-to-one, one-to-many, many-to-many relations
> - Use `$transaction` for atomic multi-step operations
> - `include` fetches relations; `select` picks specific fields
