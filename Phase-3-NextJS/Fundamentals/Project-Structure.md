# Project Structure Best Practices

## Overview

A well-organized Next.js project structure makes code easier to navigate, maintain, and scale. There's no single "correct" structure — but there are proven patterns and conventions that work well as projects grow.

---

## Default Next.js Structure

After `create-next-app`, you get:

```
my-app/
├── app/                  ← App Router routes
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── public/               ← Static assets (served at /)
│   ├── favicon.ico
│   └── images/
├── next.config.ts
├── package.json
├── tsconfig.json
└── tailwind.config.ts
```

---

## `src/` Directory

You can optionally place your application code inside a `src/` directory to separate config files from source code.

```
my-app/
├── src/
│   ├── app/              ← routes
│   ├── components/
│   ├── lib/
│   └── hooks/
├── public/
├── next.config.ts        ← stays at root
├── tsconfig.json         ← stays at root
└── package.json
```

> [!tip] `src/` Benefits
> - Cleaner root — config files are separated from source code
> - Easier to set up path aliases (`@/` → `src/`)
> - Consistent import paths across the project
> - Most teams prefer this for medium+ projects

### Path Alias with `src/`

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```tsx
// Now you can import like:
import { Button } from '@/components/ui/Button';
import { getUser } from '@/lib/auth';
import { useDebounce } from '@/hooks/useDebounce';
```

---

## Feature-Based vs Layer-Based Organization

### Layer-Based (by Type)

Group files by their **type** — all components together, all hooks together, etc.

```
src/
├── app/
├── components/
│   ├── Button.tsx
│   ├── Modal.tsx
│   ├── ProductCard.tsx
│   ├── UserAvatar.tsx
│   └── CheckoutForm.tsx
├── hooks/
│   ├── useAuth.ts
│   ├── useCart.ts
│   └── useProducts.ts
├── lib/
│   ├── auth.ts
│   ├── api.ts
│   └── stripe.ts
├── types/
│   ├── user.ts
│   ├── product.ts
│   └── order.ts
└── utils/
    ├── formatCurrency.ts
    └── cn.ts
```

> [!note] Layer-Based Pros/Cons
> **Pros**: Simple, easy to find files by type, good for small projects
> **Cons**: Related files are scattered, hard to navigate at scale, unclear ownership

### Feature-Based (by Domain)

Group files by **feature/domain** — everything related to auth lives together.

```
src/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (shop)/
│   │   ├── products/page.tsx
│   │   ├── cart/page.tsx
│   │   └── checkout/page.tsx
│   └── (dashboard)/
│       ├── layout.tsx
│       └── page.tsx
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── RegisterForm.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── lib/
│   │   │   └── auth.ts
│   │   ├── types/
│   │   │   └── auth.types.ts
│   │   └── index.ts          ← public API barrel
│   ├── products/
│   │   ├── components/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   └── ProductFilters.tsx
│   │   ├── hooks/
│   │   │   └── useProducts.ts
│   │   ├── lib/
│   │   │   └── products.ts
│   │   ├── types/
│   │   │   └── product.types.ts
│   │   └── index.ts
│   └── cart/
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       ├── types/
│       └── index.ts
├── components/               ← shared/global components
│   └── ui/
│       ├── Button.tsx
│       ├── Input.tsx
│       └── Modal.tsx
├── lib/                      ← shared utilities
│   ├── api.ts
│   └── db.ts
└── types/                    ← shared types
    └── globals.d.ts
```

> [!tip] Feature-Based Is Better for Scale
> As your project grows, feature-based organization:
> - Keeps related code close together
> - Makes it obvious what a feature depends on
> - Allows teams to own features independently
> - Simplifies code reviews — changes are localized

### Barrel Exports for Features

```tsx
// src/features/auth/index.ts
export { LoginForm } from './components/LoginForm';
export { RegisterForm } from './components/RegisterForm';
export { useAuth } from './hooks/useAuth';
export type { User, Session } from './types/auth.types';
```

```tsx
// Usage in app/ routes
import { LoginForm, useAuth } from '@/features/auth';
```

---

## Private Folders `_folder`

Prefix a folder with `_` to **exclude it from routing**. Useful for colocating helpers, components, and utilities alongside routes.

```
app/
├── dashboard/
│   ├── _components/         ← not a route, private to dashboard
│   │   ├── DashboardChart.tsx
│   │   ├── RevenueCard.tsx
│   │   └── ActivityFeed.tsx
│   ├── _lib/
│   │   └── dashboard-utils.ts
│   ├── layout.tsx
│   └── page.tsx
```

```tsx
// app/dashboard/page.tsx
import { DashboardChart } from './_components/DashboardChart';
import { RevenueCard } from './_components/RevenueCard';
import { fetchDashboardData } from './_lib/dashboard-utils';

export default async function DashboardPage() {
  const data = await fetchDashboardData();

  return (
    <div className="grid grid-cols-2 gap-6">
      <DashboardChart data={data.chart} />
      <RevenueCard revenue={data.revenue} />
    </div>
  );
}
```

> [!note] Colocation with Private Folders
> Files inside `app/` that aren't `page.tsx`, `layout.tsx`, etc. are already ignored by the router. But `_folder` makes the intent **explicit** and prevents accidentally adding a `page.tsx` inside.

---

## Shared vs Feature Components

### Shared Components (`src/components/`)

Reusable, generic UI primitives used across the entire app:

```
src/components/
├── ui/                     ← design system primitives
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Select.tsx
│   ├── Modal.tsx
│   ├── Badge.tsx
│   ├── Card.tsx
│   └── index.ts
├── layout/                 ← layout components
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Sidebar.tsx
│   └── Container.tsx
└── providers/              ← context providers
    ├── ThemeProvider.tsx
    ├── AuthProvider.tsx
    └── Providers.tsx       ← composes all providers
```

```tsx
// src/components/providers/Providers.tsx
'use client';

import { ThemeProvider } from './ThemeProvider';
import { AuthProvider } from './AuthProvider';

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <AuthProvider>
      <ThemeProvider>{children}</ThemeProvider>
    </AuthProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from '@/components/providers/Providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

### Feature Components (`src/features/*/components/`)

Components specific to a feature — not reusable elsewhere:

```tsx
// src/features/products/components/ProductCard.tsx
import { Card } from '@/components/ui/Card';
import { Badge } from '@/components/ui/Badge';
import type { Product } from '../types/product.types';

interface ProductCardProps {
  product: Product;
}

export function ProductCard({ product }: ProductCardProps) {
  return (
    <Card>
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
      <p>${product.price}</p>
      {product.isNew && <Badge>New</Badge>}
    </Card>
  );
}
```

---

## Common Directories Reference

| Directory | Purpose | Example Contents |
|---|---|---|
| `app/` | Routes, layouts, pages | `page.tsx`, `layout.tsx`, `loading.tsx` |
| `components/` | Shared UI components | `Button`, `Modal`, `Header` |
| `features/` | Feature modules | `auth/`, `products/`, `cart/` |
| `lib/` | Core utilities, API clients | `db.ts`, `api.ts`, `auth.ts` |
| `hooks/` | Shared custom React hooks | `useDebounce`, `useMediaQuery` |
| `types/` | Shared TypeScript types | `globals.d.ts`, `api.types.ts` |
| `utils/` | Pure utility functions | `cn.ts`, `formatDate.ts` |
| `config/` | App configuration | `site.ts`, `nav.ts`, `constants.ts` |
| `styles/` | Global styles | `globals.css`, `variables.css` |
| `public/` | Static assets | `images/`, `fonts/`, `favicon.ico` |
| `middleware.ts` | Edge middleware | Auth checks, redirects |
| `actions/` | Server Actions | `createPost.ts`, `updateUser.ts` |

---

## Recommended Structure (Medium-Large Project)

```
my-app/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   ├── (marketing)/
│   │   │   ├── page.tsx              → /
│   │   │   ├── about/page.tsx
│   │   │   └── layout.tsx
│   │   ├── (dashboard)/
│   │   │   ├── dashboard/
│   │   │   │   ├── _components/
│   │   │   │   ├── page.tsx
│   │   │   │   └── layout.tsx
│   │   │   └── settings/
│   │   │       └── page.tsx
│   │   ├── api/
│   │   │   └── webhooks/
│   │   │       └── route.ts
│   │   ├── layout.tsx
│   │   └── not-found.tsx
│   ├── features/
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── actions/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   └── products/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── lib/
│   │       ├── actions/
│   │       ├── types/
│   │       └── index.ts
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── providers/
│   ├── lib/
│   │   ├── db.ts
│   │   ├── api.ts
│   │   └── utils.ts
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   └── useMediaQuery.ts
│   ├── types/
│   │   └── globals.d.ts
│   ├── config/
│   │   ├── site.ts
│   │   └── navigation.ts
│   ├── styles/
│   │   └── globals.css
│   └── middleware.ts
├── public/
│   ├── images/
│   └── fonts/
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── .env.local
└── package.json
```

---

## Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Components | PascalCase | `ProductCard.tsx` |
| Hooks | camelCase, `use` prefix | `useDebounce.ts` |
| Utilities | camelCase | `formatCurrency.ts` |
| Types | PascalCase or `*.types.ts` | `product.types.ts` |
| Constants | UPPER_SNAKE or camelCase | `API_BASE_URL`, `siteConfig` |
| Route files | lowercase (`page.tsx`) | `page.tsx`, `layout.tsx` |
| Folders | kebab-case or camelCase | `user-profile/`, `auth/` |

---

## Server Actions Organization

```
src/
├── app/
│   └── dashboard/
│       ├── actions.ts         ← route-specific actions (colocated)
│       └── page.tsx
├── features/
│   └── auth/
│       └── actions/
│           ├── login.ts       ← feature-specific actions
│           └── register.ts
└── actions/                   ← shared global actions
    ├── revalidate.ts
    └── feedback.ts
```

```tsx
// src/features/auth/actions/login.ts
'use server';

import { redirect } from 'next/navigation';
import { createSession } from '@/lib/auth';

export async function loginAction(formData: FormData) {
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

  const user = await authenticate(email, password);
  if (!user) {
    return { error: 'Invalid credentials' };
  }

  await createSession(user.id);
  redirect('/dashboard');
}
```

---

## Key Takeaways

> [!tip] Summary
> - Use **`src/`** to separate source code from config files
> - **Feature-based** organization scales better than layer-based for larger projects
> - Use **`_folder`** for private, non-routable colocated files in the `app/` directory
> - Shared components go in `components/ui/`; feature-specific components in `features/*/components/`
> - Set up **`@/` path alias** for clean imports
> - Colocate related code: keep hooks, types, utils next to the components that use them
> - Use **barrel exports** (`index.ts`) for clean public APIs per feature
> - Server Actions can live colocated with routes, inside features, or in a shared `actions/` folder
