# NextAuth.js (Auth.js v5)

Auth.js v5 is the next evolution of NextAuth.js, redesigned for the App Router with first-class support for Server Components, Server Actions, and Edge Runtime.

---

## Installation

```bash
npm install next-auth@beta
```

Generate an auth secret:

```bash
npx auth secret
```

This adds `AUTH_SECRET` to your `.env.local`.

---

## Core Setup

### `auth.ts` — Central Auth Configuration

```ts
// auth.ts
import NextAuth from "next-auth";
import Google from "next-auth/providers/google";
import GitHub from "next-auth/providers/github";
import Credentials from "next-auth/providers/credentials";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";
import bcrypt from "bcryptjs";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    GitHub({
      clientId: process.env.GITHUB_ID!,
      clientSecret: process.env.GITHUB_SECRET!,
    }),
    Credentials({
      name: "credentials",
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) return null;

        const user = await prisma.user.findUnique({
          where: { email: credentials.email as string },
        });

        if (!user || !user.hashedPassword) return null;

        const isValid = await bcrypt.compare(
          credentials.password as string,
          user.hashedPassword
        );

        return isValid ? user : null;
      },
    }),
  ],
  session: {
    strategy: "jwt", // or "database"
  },
  pages: {
    signIn: "/login",
    error: "/auth/error",
  },
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      if (session.user) {
        session.user.id = token.sub!;
        session.user.role = token.role as string;
      }
      return session;
    },
  },
});
```

> [!tip] The `auth()` function exported here is the universal way to get the session on the server side — works in Server Components, Server Actions, Route Handlers, and Middleware.

---

## Route Handler Setup

```ts
// app/api/auth/[...nextauth]/route.ts
import { handlers } from "@/auth";

export const { GET, POST } = handlers;
```

This single file handles all OAuth callbacks, sign-in, sign-out, and session endpoints.

---

## Providers

### OAuth Providers (Google, GitHub)

OAuth providers redirect users to the provider's login page and return with an authorization code.

```tsx
// app/login/page.tsx
import { signIn } from "@/auth";

export default function LoginPage() {
  return (
    <div className="flex flex-col gap-4">
      <form
        action={async () => {
          "use server";
          await signIn("google", { redirectTo: "/dashboard" });
        }}
      >
        <button type="submit">Sign in with Google</button>
      </form>

      <form
        action={async () => {
          "use server";
          await signIn("github", { redirectTo: "/dashboard" });
        }}
      >
        <button type="submit">Sign in with GitHub</button>
      </form>
    </div>
  );
}
```

### Credentials Provider

Used for email/password authentication. **Does not support database sessions** — must use JWT strategy.

> [!warning] Credentials provider doesn't manage password resets, email verification, or account lockout. You must implement these yourself.

---

## Session Strategies

### JWT Strategy (Default)

```ts
session: {
  strategy: "jwt",
  maxAge: 30 * 24 * 60 * 60, // 30 days
}
```

- Session data is stored in an encrypted JWT cookie
- No database calls needed to read the session
- Ideal for serverless / edge deployments
- Token size grows with added data

### Database Strategy

```ts
session: {
  strategy: "database",
  maxAge: 30 * 24 * 60 * 60,
}
```

- Session stored in the database, cookie only holds a session ID
- Allows server-side session revocation
- Requires a database adapter (Prisma, Drizzle, etc.)
- Better for apps needing strict session control

| Feature                | JWT              | Database           |
| ---------------------- | ---------------- | ------------------ |
| Storage                | Cookie (client)  | Database (server)  |
| Read speed             | Fast (no DB)     | Requires DB lookup |
| Session revocation     | Hard             | Easy               |
| Works with Credentials | ✅               | ❌                 |
| Edge compatible        | ✅               | Depends on DB      |

---

## Server-Side Session Access — `auth()`

```tsx
// app/dashboard/page.tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return (
    <div>
      <h1>Welcome, {session.user.name}</h1>
      <p>Email: {session.user.email}</p>
      <p>Role: {session.user.role}</p>
    </div>
  );
}
```

### In Server Actions

```ts
"use server";

import { auth } from "@/auth";

export async function createPost(formData: FormData) {
  const session = await auth();
  if (!session?.user) throw new Error("Unauthorized");

  // proceed with creating post...
}
```

### In Route Handlers

```ts
// app/api/profile/route.ts
import { auth } from "@/auth";
import { NextResponse } from "next/server";

export async function GET() {
  const session = await auth();

  if (!session?.user) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  return NextResponse.json({ user: session.user });
}
```

---

## Client-Side Session — `useSession()`

Wrap your app in `SessionProvider`:

```tsx
// app/layout.tsx
import { SessionProvider } from "next-auth/react";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <SessionProvider>{children}</SessionProvider>
      </body>
    </html>
  );
}
```

Then use `useSession()` in client components:

```tsx
"use client";

import { useSession, signOut } from "next-auth/react";

export function UserMenu() {
  const { data: session, status } = useSession();

  if (status === "loading") return <p>Loading...</p>;
  if (!session) return <a href="/login">Sign in</a>;

  return (
    <div>
      <p>{session.user?.name}</p>
      <button onClick={() => signOut()}>Sign out</button>
    </div>
  );
}
```

> [!tip] `status` can be `"loading"`, `"authenticated"`, or `"unauthenticated"`. Always handle the loading state.

---

## Extending Session Types

```ts
// types/next-auth.d.ts
import { DefaultSession } from "next-auth";

declare module "next-auth" {
  interface User {
    role: string;
  }

  interface Session {
    user: {
      role: string;
    } & DefaultSession["user"];
  }
}
```

---

## Sign Out

```tsx
// Server Action approach
import { signOut } from "@/auth";

export default function SignOutButton() {
  return (
    <form
      action={async () => {
        "use server";
        await signOut({ redirectTo: "/" });
      }}
    >
      <button type="submit">Sign out</button>
    </form>
  );
}
```

---

## Key Takeaways

- Auth.js v5 exports `auth()`, `signIn()`, `signOut()`, and `handlers` from a single config file
- Use JWT strategy for serverless/edge, database strategy for strict session control
- `auth()` works everywhere on the server; `useSession()` is for client components
- Always validate the session in Server Actions and Route Handlers — never trust the client
- Credentials provider requires JWT strategy and manual security implementations
