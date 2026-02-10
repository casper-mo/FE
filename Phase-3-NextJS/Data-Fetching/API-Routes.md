# API Routes (`route.ts`)

## Overview

Route Handlers in the App Router are the equivalent of API Routes from the Pages Router. They let you create custom request handlers for a given route using the Web `Request` and `Response` APIs.

> [!info] When to Use Route Handlers
> Server Components and Server Actions handle most data needs. Use Route Handlers for:
> - Webhook endpoints (Stripe, GitHub, etc.)
> - External API consumption (third-party services calling your app)
> - File uploads/downloads
> - Streaming responses
> - Auth callbacks (OAuth redirects)

---

## Basic Setup

Route Handlers are defined in `route.ts` files inside the App Router:

```
app/
├── api/
│   ├── posts/
│   │   └── route.ts       ← GET /api/posts, POST /api/posts
│   ├── posts/
│   │   └── [id]/
│   │       └── route.ts   ← GET /api/posts/:id, PUT, DELETE
│   └── webhook/
│       └── route.ts       ← POST /api/webhook
```

> [!warning] Route Conflict
> A `route.ts` file cannot coexist with a `page.tsx` file in the same directory. They handle the same URL differently (API vs page).

---

## HTTP Methods

### GET

```tsx
// app/api/posts/route.ts
import { NextResponse } from "next/server";
import { db } from "@/lib/db";

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const page = Number(searchParams.get("page")) || 1;
  const limit = Number(searchParams.get("limit")) || 10;

  const posts = await db.post.findMany({
    skip: (page - 1) * limit,
    take: limit,
    orderBy: { createdAt: "desc" },
  });

  const total = await db.post.count();

  return NextResponse.json({
    data: posts,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit),
    },
  });
}
```

### POST

```tsx
// app/api/posts/route.ts
import { NextResponse } from "next/server";
import { db } from "@/lib/db";

export async function POST(request: Request) {
  try {
    const body = await request.json();

    // Validate
    if (!body.title || !body.content) {
      return NextResponse.json(
        { error: "Title and content are required" },
        { status: 400 }
      );
    }

    const post = await db.post.create({
      data: {
        title: body.title,
        content: body.content,
        authorId: body.authorId,
      },
    });

    return NextResponse.json(post, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: "Failed to create post" },
      { status: 500 }
    );
  }
}
```

### PUT and DELETE

```tsx
// app/api/posts/[id]/route.ts
import { NextResponse } from "next/server";
import { db } from "@/lib/db";

export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const post = await db.post.findUnique({ where: { id } });

  if (!post) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  return NextResponse.json(post);
}

export async function PUT(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const body = await request.json();

  try {
    const post = await db.post.update({
      where: { id },
      data: {
        title: body.title,
        content: body.content,
      },
    });

    return NextResponse.json(post);
  } catch (error) {
    return NextResponse.json({ error: "Post not found" }, { status: 404 });
  }
}

export async function DELETE(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;

  try {
    await db.post.delete({ where: { id } });
    return NextResponse.json({ message: "Deleted" });
  } catch (error) {
    return NextResponse.json({ error: "Post not found" }, { status: 404 });
  }
}
```

---

## Request and Response Objects

### Reading Headers

```tsx
export async function GET(request: Request) {
  const authHeader = request.headers.get("authorization");
  const contentType = request.headers.get("content-type");
  const userAgent = request.headers.get("user-agent");

  // With NextRequest for additional helpers
  // import { NextRequest } from "next/server";
  // export async function GET(request: NextRequest) {
  //   const ip = request.ip;
  //   const geo = request.geo;
  // }
}
```

### Setting Headers & Cookies

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  const response = NextResponse.json({ message: "Hello" });

  // Set headers
  response.headers.set("X-Custom-Header", "custom-value");
  response.headers.set("Cache-Control", "public, max-age=3600");

  // Set cookies
  response.cookies.set("session", "abc123", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    maxAge: 60 * 60 * 24, // 1 day
  });

  return response;
}
```

### Returning Different Response Types

```tsx
// JSON
return NextResponse.json({ data: "value" });

// Text
return new Response("Hello World", {
  headers: { "Content-Type": "text/plain" },
});

// Redirect
return NextResponse.redirect(new URL("/login", request.url));

// No Content
return new Response(null, { status: 204 });

// Stream
return new Response(readableStream, {
  headers: { "Content-Type": "text/event-stream" },
});
```

---

## Dynamic Route Handlers

```tsx
// app/api/users/[userId]/posts/[postId]/route.ts
export async function GET(
  request: Request,
  { params }: { params: Promise<{ userId: string; postId: string }> }
) {
  const { userId, postId } = await params;

  const post = await db.post.findFirst({
    where: { id: postId, authorId: userId },
  });

  if (!post) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  return NextResponse.json(post);
}
```

---

## Middleware Patterns in Route Handlers

### Auth Middleware

```tsx
// lib/auth.ts
import { NextResponse } from "next/server";

export async function withAuth(
  request: Request,
  handler: (request: Request, userId: string) => Promise<Response>
): Promise<Response> {
  const authHeader = request.headers.get("authorization");

  if (!authHeader?.startsWith("Bearer ")) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const token = authHeader.split(" ")[1];

  try {
    const decoded = await verifyToken(token);
    return handler(request, decoded.userId);
  } catch {
    return NextResponse.json({ error: "Invalid token" }, { status: 401 });
  }
}
```

```tsx
// app/api/profile/route.ts
import { withAuth } from "@/lib/auth";
import { db } from "@/lib/db";

export async function GET(request: Request) {
  return withAuth(request, async (req, userId) => {
    const user = await db.user.findUnique({ where: { id: userId } });
    return NextResponse.json(user);
  });
}
```

---

## Streaming Responses

### Server-Sent Events (SSE)

```tsx
// app/api/stream/route.ts
export async function GET() {
  const encoder = new TextEncoder();

  const readable = new ReadableStream({
    async start(controller) {
      for (let i = 0; i < 10; i++) {
        const data = JSON.stringify({ count: i, time: new Date().toISOString() });
        controller.enqueue(encoder.encode(`data: ${data}\n\n`));
        await new Promise((resolve) => setTimeout(resolve, 1000));
      }
      controller.close();
    },
  });

  return new Response(readable, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      Connection: "keep-alive",
    },
  });
}
```

### File Download

```tsx
// app/api/download/[filename]/route.ts
import { readFile } from "fs/promises";
import path from "path";

export async function GET(
  request: Request,
  { params }: { params: Promise<{ filename: string }> }
) {
  const { filename } = await params;
  const filePath = path.join(process.cwd(), "uploads", filename);

  try {
    const file = await readFile(filePath);

    return new Response(file, {
      headers: {
        "Content-Disposition": `attachment; filename="${filename}"`,
        "Content-Type": "application/octet-stream",
      },
    });
  } catch {
    return NextResponse.json({ error: "File not found" }, { status: 404 });
  }
}
```

---

## Caching Route Handlers

```tsx
// GET routes are cached by default when they don't read request data
export async function GET() {
  const data = await fetch("https://api.example.com/data", {
    next: { revalidate: 3600 },
  });
  return NextResponse.json(await data.json());
}

// Opt out of caching
export const dynamic = "force-dynamic";

// Or use dynamic functions (automatically disables caching)
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url); // Reading request = dynamic
  // ...
}
```

---

## Webhook Handler Example

```tsx
// app/api/webhooks/stripe/route.ts
import { NextResponse } from "next/server";
import Stripe from "stripe";
import { headers } from "next/headers";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: Request) {
  const body = await request.text();
  const headersList = await headers();
  const signature = headersList.get("stripe-signature")!;

  try {
    const event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );

    switch (event.type) {
      case "payment_intent.succeeded":
        await handlePaymentSuccess(event.data.object);
        break;
      case "customer.subscription.deleted":
        await handleSubscriptionCancelled(event.data.object);
        break;
    }

    return NextResponse.json({ received: true });
  } catch (err) {
    console.error("Webhook error:", err);
    return NextResponse.json({ error: "Webhook failed" }, { status: 400 });
  }
}
```

---

## Key Takeaways

> [!summary]
> - Route Handlers use `route.ts` files and export `GET`, `POST`, `PUT`, `DELETE` functions
> - Use the Web `Request`/`Response` APIs (or `NextRequest`/`NextResponse` for helpers)
> - `route.ts` cannot coexist with `page.tsx` in the same directory
> - GET handlers are **cached by default** unless they read dynamic request data
> - Use for webhooks, file handling, streaming, and external API endpoints
> - Prefer **Server Actions** for form mutations and **Server Components** for data fetching over Route Handlers
> - Implement auth and validation as middleware wrapper functions
> - Support streaming via `ReadableStream` for SSE and real-time responses
