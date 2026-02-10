# Role-Based Access Control (RBAC)

RBAC restricts access to resources based on a user's assigned role. In a Next.js application, roles are enforced at multiple layers: middleware, server components, server actions, and UI rendering.

---

## Common Role Hierarchy

```
ADMIN → Full access (manage users, content, settings)
EDITOR → Create/edit content, no user management
VIEWER → Read-only access
```

---

## Database Schema for Roles

### Prisma Example

```prisma
// prisma/schema.prisma
enum Role {
  ADMIN
  EDITOR
  VIEWER
}

model User {
  id            String   @id @default(cuid())
  name          String?
  email         String   @unique
  hashedPassword String?
  role          Role     @default(VIEWER)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  posts         Post[]
}

model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  published Boolean  @default(false)
  authorId  String
  author    User     @relation(fields: [authorId], references: [id])
}
```

> [!tip] Default new users to the most restrictive role (`VIEWER`). Admins should manually promote users.

---

## Including Role in the Session

### Auth.js Configuration

```ts
// auth.ts
import NextAuth from "next-auth";

export const { handlers, auth, signIn, signOut } = NextAuth({
  // ... providers
  callbacks: {
    async jwt({ token, user }) {
      // On initial sign-in, persist role into token
      if (user) {
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      if (session.user) {
        session.user.role = token.role as string;
        session.user.id = token.sub!;
      }
      return session;
    },
  },
});
```

### Type Extensions

```ts
// types/next-auth.d.ts
import { DefaultSession } from "next-auth";

declare module "next-auth" {
  interface User {
    role: "ADMIN" | "EDITOR" | "VIEWER";
  }

  interface Session {
    user: {
      id: string;
      role: "ADMIN" | "EDITOR" | "VIEWER";
    } & DefaultSession["user"];
  }
}

declare module "next-auth/jwt" {
  interface JWT {
    role: "ADMIN" | "EDITOR" | "VIEWER";
  }
}
```

---

## Checking Roles in Server Components

```tsx
// app/admin/page.tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function AdminPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  if (session.user.role !== "ADMIN") {
    redirect("/unauthorized");
  }

  return (
    <div>
      <h1>Admin Dashboard</h1>
      <p>Manage users, settings, and content.</p>
    </div>
  );
}
```

### Reusable Authorization Helper

```ts
// lib/authorization.ts
import { auth } from "@/auth";
import { redirect } from "next/navigation";

type Role = "ADMIN" | "EDITOR" | "VIEWER";

export async function requireRole(allowedRoles: Role[]) {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  if (!allowedRoles.includes(session.user.role as Role)) {
    redirect("/unauthorized");
  }

  return session;
}

export async function requireAuth() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return session;
}
```

Usage:

```tsx
// app/editor/page.tsx
import { requireRole } from "@/lib/authorization";

export default async function EditorPage() {
  const session = await requireRole(["ADMIN", "EDITOR"]);

  return <h1>Welcome, {session.user.name}</h1>;
}
```

---

## Middleware-Level Role Checks

```ts
// middleware.ts
import { auth } from "@/auth";
import { NextResponse } from "next/server";

const roleRoutes: Record<string, string[]> = {
  "/admin": ["ADMIN"],
  "/editor": ["ADMIN", "EDITOR"],
  "/dashboard": ["ADMIN", "EDITOR", "VIEWER"],
};

export default auth((req) => {
  const { pathname } = req.nextUrl;
  const userRole = req.auth?.user?.role;

  // Find matching route prefix
  for (const [route, allowedRoles] of Object.entries(roleRoutes)) {
    if (pathname.startsWith(route)) {
      if (!req.auth) {
        return NextResponse.redirect(new URL("/login", req.nextUrl));
      }

      if (!allowedRoles.includes(userRole as string)) {
        return NextResponse.redirect(new URL("/unauthorized", req.nextUrl));
      }

      break;
    }
  }
});

export const config = {
  matcher: ["/admin/:path*", "/editor/:path*", "/dashboard/:path*"],
};
```

> [!warning] Middleware role checks are based on the JWT token. If a user's role changes in the database, the JWT may still contain the old role until it's refreshed or re-issued.

---

## Protecting Server Actions

```ts
"use server";

import { auth } from "@/auth";

export async function deleteUser(userId: string) {
  const session = await auth();

  if (!session?.user) {
    throw new Error("Unauthorized");
  }

  if (session.user.role !== "ADMIN") {
    throw new Error("Forbidden: Admin access required");
  }

  await prisma.user.delete({ where: { id: userId } });

  return { success: true };
}

export async function updatePost(postId: string, data: { title: string }) {
  const session = await auth();

  if (!session?.user) {
    throw new Error("Unauthorized");
  }

  if (!["ADMIN", "EDITOR"].includes(session.user.role)) {
    throw new Error("Forbidden: Editor access required");
  }

  await prisma.post.update({
    where: { id: postId },
    data,
  });

  return { success: true };
}
```

---

## UI Conditional Rendering Based on Roles

### Server Component

```tsx
// components/Navbar.tsx (Server Component)
import { auth } from "@/auth";

export default async function Navbar() {
  const session = await auth();

  return (
    <nav className="flex gap-4">
      <a href="/">Home</a>

      {session?.user && (
        <>
          <a href="/dashboard">Dashboard</a>

          {["ADMIN", "EDITOR"].includes(session.user.role) && (
            <a href="/editor">Editor</a>
          )}

          {session.user.role === "ADMIN" && (
            <a href="/admin">Admin</a>
          )}
        </>
      )}
    </nav>
  );
}
```

### Client Component

```tsx
"use client";

import { useSession } from "next-auth/react";

export function AdminPanel() {
  const { data: session } = useSession();

  if (session?.user?.role !== "ADMIN") {
    return null;
  }

  return (
    <div className="p-4 bg-red-50 rounded">
      <h2>Admin Controls</h2>
      <button>Delete All Posts</button>
      <button>Manage Users</button>
    </div>
  );
}
```

> [!warning] **Never rely solely on client-side role checks for security.** Always enforce roles on the server (Server Components, Server Actions, API routes). Client-side checks are only for UX — hiding buttons a user can't use.

---

## Permission-Based Access (Advanced)

For finer control beyond roles:

```ts
// lib/permissions.ts
type Permission =
  | "posts:read"
  | "posts:write"
  | "posts:delete"
  | "users:read"
  | "users:manage"
  | "settings:manage";

const rolePermissions: Record<string, Permission[]> = {
  ADMIN: [
    "posts:read", "posts:write", "posts:delete",
    "users:read", "users:manage",
    "settings:manage",
  ],
  EDITOR: [
    "posts:read", "posts:write", "posts:delete",
    "users:read",
  ],
  VIEWER: [
    "posts:read",
    "users:read",
  ],
};

export function hasPermission(role: string, permission: Permission): boolean {
  return rolePermissions[role]?.includes(permission) ?? false;
}
```

Usage in a Server Action:

```ts
"use server";

import { auth } from "@/auth";
import { hasPermission } from "@/lib/permissions";

export async function deletePost(postId: string) {
  const session = await auth();
  if (!session?.user) throw new Error("Unauthorized");

  if (!hasPermission(session.user.role, "posts:delete")) {
    throw new Error("Forbidden");
  }

  await prisma.post.delete({ where: { id: postId } });
}
```

---

## Key Takeaways

- Store roles in the database and include them in the JWT/session via callbacks
- Enforce roles at **every layer**: middleware, server components, server actions, API routes
- Client-side role checks are for UX only — never for security
- Use a reusable `requireRole()` helper to reduce boilerplate
- Consider permission-based access for fine-grained control beyond basic roles
- Default new users to the least-privileged role
- Handle role changes carefully — JWTs may cache stale roles
