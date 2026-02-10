# tRPC: End-to-End Type Safety

## What is tRPC?

tRPC lets you build fully typesafe APIs **without any API layer** — no REST endpoints, no GraphQL schema, no code generation. The server defines procedures, and the client calls them with full TypeScript inference.

> [!info] Key Insight
> tRPC removes the API boundary entirely. Your client "calls" server functions directly (via HTTP under the hood), and TypeScript ensures type safety at both ends — from input validation to the return type.

---

## How It Works

```
┌──────────────┐     Full type inference     ┌──────────────┐
│    Client     │ ◄──────────────────────────►│    Server    │
│  (React)      │    No codegen needed        │  (Node.js)   │
│               │                              │              │
│  trpc.user    │    Input: { id: string }    │  router      │
│    .get       │ ──────────────────────────► │  .query()    │
│    .useQuery()│    Output: User             │              │
└──────────────┘ ◄──────────────────────────  └──────────────┘
```

---

## Server Setup

### Install

```bash
npm install @trpc/server @trpc/client @trpc/react-query @trpc/next @tanstack/react-query zod
```

### Initialize tRPC

```typescript
// server/trpc.ts
import { initTRPC, TRPCError } from "@trpc/server";
import superjson from "superjson";
import { ZodError } from "zod";
import { type Context } from "./context";

const t = initTRPC.context<Context>().create({
  transformer: superjson,
  errorFormatter({ shape, error }) {
    return {
      ...shape,
      data: {
        ...shape.data,
        zodError:
          error.cause instanceof ZodError ? error.cause.flatten() : null,
      },
    };
  },
});

export const router = t.router;
export const publicProcedure = t.procedure;
export const protectedProcedure = t.procedure.use(({ ctx, next }) => {
  if (!ctx.session?.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({
    ctx: {
      session: { ...ctx.session, user: ctx.session.user },
    },
  });
});
```

### Context

```typescript
// server/context.ts
import { type CreateNextContextOptions } from "@trpc/server/adapters/next";
import { getServerSession } from "next-auth";
import { authOptions } from "@/lib/auth";
import { db } from "@/lib/db";

export async function createContext(opts: CreateNextContextOptions) {
  const session = await getServerSession(authOptions);
  return {
    db,
    session,
    req: opts.req,
    res: opts.res,
  };
}

export type Context = Awaited<ReturnType<typeof createContext>>;
```

---

## Router and Procedure Definitions

### User Router

```typescript
// server/routers/user.ts
import { z } from "zod";
import { router, publicProcedure, protectedProcedure } from "../trpc";

export const userRouter = router({
  // Query — read operations
  getById: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ ctx, input }) => {
      const user = await ctx.db.user.findUnique({
        where: { id: input.id },
        select: { id: true, name: true, email: true, avatar: true },
      });
      if (!user)
        throw new TRPCError({ code: "NOT_FOUND", message: "User not found" });
      return user;
    }),

  // List with pagination
  list: publicProcedure
    .input(
      z.object({
        cursor: z.string().nullish(),
        limit: z.number().min(1).max(100).default(20),
      }),
    )
    .query(async ({ ctx, input }) => {
      const users = await ctx.db.user.findMany({
        take: input.limit + 1,
        cursor: input.cursor ? { id: input.cursor } : undefined,
        orderBy: { createdAt: "desc" },
      });

      let nextCursor: string | undefined;
      if (users.length > input.limit) {
        const nextItem = users.pop();
        nextCursor = nextItem!.id;
      }

      return { users, nextCursor };
    }),

  // Mutation — write operations
  update: protectedProcedure
    .input(
      z.object({
        name: z.string().min(1).max(100),
        bio: z.string().max(500).optional(),
      }),
    )
    .mutation(async ({ ctx, input }) => {
      return ctx.db.user.update({
        where: { id: ctx.session.user.id },
        data: input,
      });
    }),

  // Delete
  delete: protectedProcedure.mutation(async ({ ctx }) => {
    await ctx.db.user.delete({ where: { id: ctx.session.user.id } });
    return { success: true };
  }),
});
```

### Post Router

```typescript
// server/routers/post.ts
import { z } from "zod";
import { router, publicProcedure, protectedProcedure } from "../trpc";

export const postRouter = router({
  list: publicProcedure
    .input(z.object({ authorId: z.string().optional() }))
    .query(async ({ ctx, input }) => {
      return ctx.db.post.findMany({
        where: input.authorId ? { authorId: input.authorId } : undefined,
        include: { author: { select: { name: true, avatar: true } } },
        orderBy: { createdAt: "desc" },
      });
    }),

  create: protectedProcedure
    .input(
      z.object({
        title: z.string().min(1).max(200),
        content: z.string().min(1),
        published: z.boolean().default(false),
      }),
    )
    .mutation(async ({ ctx, input }) => {
      return ctx.db.post.create({
        data: { ...input, authorId: ctx.session.user.id },
      });
    }),
});
```

### Root Router

```typescript
// server/routers/_app.ts
import { router } from "../trpc";
import { userRouter } from "./user";
import { postRouter } from "./post";

export const appRouter = router({
  user: userRouter,
  post: postRouter,
});

export type AppRouter = typeof appRouter;
```

---

## Client Setup in Next.js

### tRPC Client

```typescript
// lib/trpc.ts
import { createTRPCReact } from "@trpc/react-query";
import { type AppRouter } from "@/server/routers/_app";

export const trpc = createTRPCReact<AppRouter>();
```

### Provider

```typescript
// app/providers.tsx
'use client';

import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { httpBatchLink } from '@trpc/client';
import { trpc } from '@/lib/trpc';
import { useState } from 'react';
import superjson from 'superjson';

export function TRPCProvider({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: { queries: { staleTime: 5 * 60 * 1000 } },
  }));

  const [trpcClient] = useState(() =>
    trpc.createClient({
      links: [
        httpBatchLink({
          url: '/api/trpc',
          transformer: superjson,
          headers() {
            return {
              // Add auth headers if needed
            };
          },
        }),
      ],
    })
  );

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
    </trpc.Provider>
  );
}
```

### API Route Handler

```typescript
// app/api/trpc/[trpc]/route.ts
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter } from "@/server/routers/_app";
import { createContext } from "@/server/context";

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter,
    createContext: () => createContext({ req, res: undefined as any }),
  });

export { handler as GET, handler as POST };
```

---

## React Query Integration

tRPC wraps TanStack Query, so you get all its features.

```typescript
'use client';

import { trpc } from '@/lib/trpc';

// useQuery — fetch data
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading, error } = trpc.user.getById.useQuery({ id: userId });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}

// useInfiniteQuery — paginated data
function UserList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
    trpc.user.list.useInfiniteQuery(
      { limit: 20 },
      { getNextPageParam: (lastPage) => lastPage.nextCursor }
    );

  return (
    <div>
      {data?.pages.flatMap((page) =>
        page.users.map((user) => <p key={user.id}>{user.name}</p>)
      )}
      {hasNextPage && (
        <button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </div>
  );
}

// useMutation — modify data
function CreatePostForm() {
  const utils = trpc.useUtils();
  const createPost = trpc.post.create.useMutation({
    onSuccess: () => {
      utils.post.list.invalidate(); // Refetch posts list
    },
  });

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    createPost.mutate({
      title: formData.get('title') as string,
      content: formData.get('content') as string,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="title" required />
      <textarea name="content" required />
      <button type="submit" disabled={createPost.isPending}>
        {createPost.isPending ? 'Creating...' : 'Create Post'}
      </button>
      {createPost.error && <p className="text-red-500">{createPost.error.message}</p>}
    </form>
  );
}
```

---

## Middleware and Context

```typescript
// Logging middleware
const loggedProcedure = t.procedure.use(async ({ path, type, next }) => {
  const start = Date.now();
  const result = await next();
  const duration = Date.now() - start;
  console.log(`${type} ${path} — ${duration}ms`);
  return result;
});

// Rate limiting middleware
const rateLimited = t.procedure.use(async ({ ctx, next }) => {
  const ip = ctx.req?.headers?.["x-forwarded-for"] || "unknown";
  const allowed = await checkRateLimit(ip);
  if (!allowed) {
    throw new TRPCError({ code: "TOO_MANY_REQUESTS" });
  }
  return next();
});
```

---

## Key Takeaways

> [!abstract] Summary
>
> - tRPC provides **end-to-end type safety** with zero code generation
> - Define procedures with **Zod input validation** on the server
> - Client gets **full type inference** — autocomplete on inputs and outputs
> - Built on **TanStack Query** — useQuery, useMutation, infinite queries
> - Use `protectedProcedure` middleware for authentication
> - Best for **full-stack TypeScript** projects (Next.js, T3 Stack)
> - Not suitable when client and server are in different languages
