# Server-Side Session Validation

Server-side session validation ensures that every request to a protected resource is authenticated by checking the session on the server — never trusting the client alone.

---

## Why Server-Side Validation Matters

- Client-side session state can be spoofed or stale
- JWTs can be expired or revoked
- Server Actions and Route Handlers execute user-triggered logic — they **must** verify identity
- Prevents unauthorized data access even if the UI is bypassed

---

## Validating Sessions in Server Components

### Using `auth()` from Auth.js

```tsx
// app/profile/page.tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";
import { prisma } from "@/lib/prisma";

export default async function ProfilePage() {
  const session = await auth();

  if (!session?.user?.id) {
    redirect("/login");
  }

  // Always fetch fresh data based on the validated session
  const user = await prisma.user.findUnique({
    where: { id: session.user.id },
    select: {
      name: true,
      email: true,
      role: true,
      createdAt: true,
    },
  });

  if (!user) {
    redirect("/login"); // User was deleted
  }

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <p>Member since: {user.createdAt.toLocaleDateString()}</p>
    </div>
  );
}
```

> [!tip] Even after verifying the session, fetch user data from the database. The JWT may contain stale data (e.g., changed name or role).

---

## Database Session Lookup

If using the **database session strategy**, Auth.js stores sessions in a table:

```prisma
model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

### Manual Session Lookup

```ts
// lib/session.ts
import { prisma } from "@/lib/prisma";
import { cookies } from "next/headers";

export async function getServerSession() {
  const cookieStore = await cookies();
  const sessionToken = cookieStore.get("next-auth.session-token")?.value;

  if (!sessionToken) return null;

  const session = await prisma.session.findUnique({
    where: { sessionToken },
    include: { user: true },
  });

  if (!session || session.expires < new Date()) {
    return null; // Expired session
  }

  return {
    user: {
      id: session.user.id,
      name: session.user.name,
      email: session.user.email,
      role: session.user.role,
    },
    expires: session.expires,
  };
}
```

> [!warning] Database sessions require a database call on every request. Use connection pooling (e.g., Prisma with PgBouncer) to handle this efficiently.

---

## Token Rotation and Expiry

### JWT Rotation

Auth.js supports token rotation through the `jwt` callback:

```ts
// auth.ts
export const { handlers, auth } = NextAuth({
  callbacks: {
    async jwt({ token, user, account }) {
      // Initial sign-in
      if (account && user) {
        return {
          ...token,
          accessToken: account.access_token,
          refreshToken: account.refresh_token,
          accessTokenExpires: account.expires_at! * 1000,
          role: user.role,
        };
      }

      // Token is still valid
      if (Date.now() < (token.accessTokenExpires as number)) {
        return token;
      }

      // Token expired — refresh it
      return await refreshAccessToken(token);
    },
  },
});

async function refreshAccessToken(token: any) {
  try {
    const response = await fetch("https://oauth2.googleapis.com/token", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: new URLSearchParams({
        client_id: process.env.GOOGLE_CLIENT_ID!,
        client_secret: process.env.GOOGLE_CLIENT_SECRET!,
        grant_type: "refresh_token",
        refresh_token: token.refreshToken,
      }),
    });

    const refreshed = await response.json();

    if (!response.ok) throw refreshed;

    return {
      ...token,
      accessToken: refreshed.access_token,
      accessTokenExpires: Date.now() + refreshed.expires_in * 1000,
      refreshToken: refreshed.refresh_token ?? token.refreshToken,
    };
  } catch (error) {
    console.error("Error refreshing access token:", error);
    return { ...token, error: "RefreshTokenError" };
  }
}
```

### Handling Token Errors on the Client

```tsx
"use client";

import { useSession, signIn } from "next-auth/react";
import { useEffect } from "react";

export function TokenRefreshHandler() {
  const { data: session } = useSession();

  useEffect(() => {
    if (session?.error === "RefreshTokenError") {
      signIn(); // Force re-authentication
    }
  }, [session]);

  return null;
}
```

---

## Securing Server Actions with Auth Checks

Server Actions are callable from the client, so they **must** validate the session:

```ts
"use server";

import { auth } from "@/auth";
import { prisma } from "@/lib/prisma";
import { revalidatePath } from "next/cache";

export async function createComment(postId: string, content: string) {
  // 1. Validate session
  const session = await auth();
  if (!session?.user?.id) {
    throw new Error("You must be logged in to comment.");
  }

  // 2. Validate input
  if (!content || content.trim().length === 0) {
    throw new Error("Comment cannot be empty.");
  }

  if (content.length > 1000) {
    throw new Error("Comment is too long.");
  }

  // 3. Verify the post exists
  const post = await prisma.post.findUnique({ where: { id: postId } });
  if (!post) {
    throw new Error("Post not found.");
  }

  // 4. Create the comment
  await prisma.comment.create({
    data: {
      content: content.trim(),
      postId,
      authorId: session.user.id,
    },
  });

  revalidatePath(`/posts/${postId}`);
}
```

### Reusable Auth Wrapper for Server Actions

```ts
// lib/action-auth.ts
import { auth } from "@/auth";

type Session = NonNullable<Awaited<ReturnType<typeof auth>>>;

export function withAuth<T extends any[], R>(
  action: (session: Session, ...args: T) => Promise<R>
) {
  return async (...args: T): Promise<R> => {
    const session = await auth();
    if (!session?.user) {
      throw new Error("Unauthorized");
    }
    return action(session, ...args);
  };
}
```

Usage:

```ts
"use server";

import { withAuth } from "@/lib/action-auth";

export const deletePost = withAuth(async (session, postId: string) => {
  // session is guaranteed to exist here
  await prisma.post.delete({
    where: {
      id: postId,
      authorId: session.user.id, // Only delete own posts
    },
  });
});
```

---

## Session Validation in Route Handlers

```ts
// app/api/posts/route.ts
import { auth } from "@/auth";
import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

export async function POST(request: Request) {
  const session = await auth();

  if (!session?.user?.id) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const body = await request.json();

  const post = await prisma.post.create({
    data: {
      title: body.title,
      content: body.content,
      authorId: session.user.id,
    },
  });

  return NextResponse.json(post, { status: 201 });
}
```

---

## Session Expiry Strategy

| Strategy          | Duration       | Use Case                         |
| ----------------- | -------------- | -------------------------------- |
| Short-lived JWT   | 15 min         | High security (banking app)      |
| Medium JWT        | 1 hour         | Standard SaaS applications       |
| Long-lived JWT    | 30 days        | Low-risk, convenience-first apps |
| Sliding sessions  | Extends on use | Active users stay logged in      |
| Absolute sessions | Fixed expiry   | Compliance-required apps         |

### Sliding Session Implementation

```ts
// auth.ts
export const { handlers, auth } = NextAuth({
  session: {
    strategy: "jwt",
    maxAge: 60 * 60, // 1 hour
  },
  callbacks: {
    async jwt({ token }) {
      // Extend token expiry on each request
      token.exp = Math.floor(Date.now() / 1000) + 60 * 60;
      return token;
    },
  },
});
```

---

## Key Takeaways

- Always validate sessions on the server — never trust client-side state
- `auth()` is the primary method for server-side session validation in Auth.js v5
- Implement token rotation for OAuth providers to maintain access
- Wrap Server Actions in auth checks — they're callable from the client
- Use a `withAuth` helper to reduce boilerplate in Server Actions
- Choose session expiry based on your security requirements
- Database sessions enable immediate revocation; JWT sessions are stateless but harder to revoke
