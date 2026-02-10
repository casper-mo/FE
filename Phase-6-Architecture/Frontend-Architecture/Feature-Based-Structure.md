# Feature-Based Folder Structure (Vertical Slicing)

## What is Vertical Slicing?

Vertical slicing organizes code **by feature** rather than by technical layer. Each feature contains everything it needs: components, hooks, utils, types, and tests — all colocated together.

> [!info] Vertical vs Horizontal
> **Horizontal (layer-based):** `components/`, `hooks/`, `utils/`, `services/` — groups by technical role.
> **Vertical (feature-based):** `features/auth/`, `features/dashboard/`, `features/billing/` — groups by business domain.

---

## Why Layer-Based Falls Apart

```
src/
├── components/
│   ├── Button.tsx
│   ├── UserCard.tsx          ← belongs to "users" feature
│   ├── InvoiceTable.tsx      ← belongs to "billing" feature
│   ├── DashboardChart.tsx    ← belongs to "dashboard" feature
│   └── LoginForm.tsx         ← belongs to "auth" feature
├── hooks/
│   ├── useAuth.ts
│   ├── useInvoices.ts
│   └── useDashboard.ts
├── utils/
│   ├── formatCurrency.ts     ← only used by billing
│   └── validateEmail.ts      ← only used by auth
└── services/
    ├── authService.ts
    ├── billingService.ts
    └── dashboardService.ts
```

> [!warning] Problems with Layer-Based
> - Files related to a single feature are scattered across many folders
> - Changing one feature requires touching 5+ directories
> - Hard for teams to work independently — merge conflicts everywhere
> - No clear ownership boundaries

---

## Feature-Based Structure

```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   ├── RegisterForm.tsx
│   │   │   └── ForgotPasswordForm.tsx
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   └── useSession.ts
│   │   ├── services/
│   │   │   └── authService.ts
│   │   ├── utils/
│   │   │   └── validateCredentials.ts
│   │   ├── types/
│   │   │   └── auth.types.ts
│   │   ├── __tests__/
│   │   │   ├── LoginForm.test.tsx
│   │   │   └── useAuth.test.ts
│   │   └── index.ts           ← public API of this feature
│   │
│   ├── billing/
│   │   ├── components/
│   │   │   ├── InvoiceTable.tsx
│   │   │   ├── PricingCard.tsx
│   │   │   └── PaymentForm.tsx
│   │   ├── hooks/
│   │   │   ├── useInvoices.ts
│   │   │   └── useSubscription.ts
│   │   ├── services/
│   │   │   └── billingService.ts
│   │   ├── types/
│   │   │   └── billing.types.ts
│   │   └── index.ts
│   │
│   └── dashboard/
│       ├── components/
│       │   ├── DashboardChart.tsx
│       │   ├── StatsCard.tsx
│       │   └── RecentActivity.tsx
│       ├── hooks/
│       │   └── useDashboardData.ts
│       ├── types/
│       │   └── dashboard.types.ts
│       └── index.ts
│
├── shared/                     ← truly shared, cross-feature code
│   ├── components/
│   │   ├── Button.tsx
│   │   ├── Modal.tsx
│   │   ├── Input.tsx
│   │   └── DataTable.tsx
│   ├── hooks/
│   │   ├── useDebounce.ts
│   │   └── useLocalStorage.ts
│   ├── utils/
│   │   ├── formatDate.ts
│   │   └── cn.ts
│   ├── types/
│   │   └── common.types.ts
│   └── lib/
│       ├── api-client.ts
│       └── query-client.ts
│
├── app/                        ← Next.js App Router pages
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── dashboard/page.tsx
│   └── billing/page.tsx
│
└── config/
    └── env.ts
```

---

## Feature Module: Public API Pattern

Each feature exposes a **barrel file** (`index.ts`) that acts as its public API. Other features import only from this file — never reach into internal folders.

```typescript
// features/auth/index.ts — public API
export { LoginForm } from './components/LoginForm';
export { RegisterForm } from './components/RegisterForm';
export { useAuth } from './hooks/useAuth';
export { useSession } from './hooks/useSession';
export type { User, AuthState, LoginCredentials } from './types/auth.types';
```

```typescript
// features/billing/components/InvoiceTable.tsx
// ✅ Good — import from feature's public API
import { useAuth } from '@/features/auth';

// ❌ Bad — reaching into another feature's internals
import { useAuth } from '@/features/auth/hooks/useAuth';
```

> [!tip] Enforce with ESLint
> Use `eslint-plugin-boundaries` or `eslint-plugin-import` to enforce that features only import from each other's `index.ts`.

---

## Shared Modules vs Feature-Specific

| Category | Location | Rule |
|---|---|---|
| Used by 1 feature | `features/billing/utils/` | Keep inside the feature |
| Used by 2+ features | `shared/utils/` | Promote to shared |
| UI primitives | `shared/components/` | Button, Input, Modal, etc. |
| Feature UI | `features/auth/components/` | LoginForm, RegisterForm |
| API client | `shared/lib/api-client.ts` | One centralized client |
| Feature service | `features/billing/services/` | Feature-specific API calls |

---

## Full Code Example: Auth Feature

### Types

```typescript
// features/auth/types/auth.types.ts
export interface User {
  id: string;
  email: string;
  name: string;
  avatar?: string;
  role: 'admin' | 'user' | 'viewer';
  createdAt: string;
}

export interface LoginCredentials {
  email: string;
  password: string;
}

export interface RegisterData extends LoginCredentials {
  name: string;
  confirmPassword: string;
}

export interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;
}

export interface AuthResponse {
  user: User;
  token: string;
  refreshToken: string;
}
```

### Service

```typescript
// features/auth/services/authService.ts
import { apiClient } from '@/shared/lib/api-client';
import type { LoginCredentials, RegisterData, AuthResponse, User } from '../types/auth.types';

export const authService = {
  async login(credentials: LoginCredentials): Promise<AuthResponse> {
    const response = await apiClient.post<AuthResponse>('/auth/login', credentials);
    return response.data;
  },

  async register(data: RegisterData): Promise<AuthResponse> {
    const response = await apiClient.post<AuthResponse>('/auth/register', data);
    return response.data;
  },

  async logout(): Promise<void> {
    await apiClient.post('/auth/logout');
  },

  async getMe(): Promise<User> {
    const response = await apiClient.get<User>('/auth/me');
    return response.data;
  },

  async refreshToken(refreshToken: string): Promise<AuthResponse> {
    const response = await apiClient.post<AuthResponse>('/auth/refresh', { refreshToken });
    return response.data;
  },
};
```

### Hook

```typescript
// features/auth/hooks/useAuth.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { authService } from '../services/authService';
import type { LoginCredentials, RegisterData } from '../types/auth.types';

export function useAuth() {
  const queryClient = useQueryClient();

  const { data: user, isLoading } = useQuery({
    queryKey: ['auth', 'me'],
    queryFn: authService.getMe,
    retry: false,
    staleTime: 5 * 60 * 1000,
  });

  const loginMutation = useMutation({
    mutationFn: (credentials: LoginCredentials) => authService.login(credentials),
    onSuccess: (data) => {
      localStorage.setItem('token', data.token);
      queryClient.setQueryData(['auth', 'me'], data.user);
    },
  });

  const registerMutation = useMutation({
    mutationFn: (data: RegisterData) => authService.register(data),
    onSuccess: (data) => {
      localStorage.setItem('token', data.token);
      queryClient.setQueryData(['auth', 'me'], data.user);
    },
  });

  const logout = async () => {
    await authService.logout();
    localStorage.removeItem('token');
    queryClient.clear();
  };

  return {
    user,
    isLoading,
    isAuthenticated: !!user,
    login: loginMutation.mutateAsync,
    register: registerMutation.mutateAsync,
    logout,
    loginError: loginMutation.error,
    registerError: registerMutation.error,
  };
}
```

### Component

```typescript
// features/auth/components/LoginForm.tsx
'use client';

import { useState } from 'react';
import { useAuth } from '../hooks/useAuth';
import { Button } from '@/shared/components/Button';
import { Input } from '@/shared/components/Input';
import type { LoginCredentials } from '../types/auth.types';

export function LoginForm() {
  const { login, loginError } = useAuth();
  const [credentials, setCredentials] = useState<LoginCredentials>({
    email: '',
    password: '',
  });
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSubmitting(true);
    try {
      await login(credentials);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <Input
        label="Email"
        type="email"
        value={credentials.email}
        onChange={(e) => setCredentials((prev) => ({ ...prev, email: e.target.value }))}
        required
      />
      <Input
        label="Password"
        type="password"
        value={credentials.password}
        onChange={(e) => setCredentials((prev) => ({ ...prev, password: e.target.value }))}
        required
      />
      {loginError && (
        <p className="text-sm text-red-500">
          {loginError instanceof Error ? loginError.message : 'Login failed'}
        </p>
      )}
      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Signing in...' : 'Sign In'}
      </Button>
    </form>
  );
}
```

---

## Benefits of Feature-Based Structure

> [!success] Why Feature-Based Wins
> 1. **Scalability** — Add features without touching existing code
> 2. **Team Autonomy** — Teams own features end-to-end
> 3. **Colocation** — Related code lives together, easier to reason about
> 4. **Deletability** — Remove a feature by deleting one folder
> 5. **Onboarding** — New devs focus on one feature folder at a time
> 6. **Reduced Merge Conflicts** — Teams rarely touch the same files

---

## Key Takeaways

> [!abstract] Summary
> - Organize by **feature**, not by technical layer
> - Each feature exposes a **public API** via `index.ts`
> - Shared code lives in `shared/` — only if truly cross-feature
> - Enforce boundaries with ESLint rules
> - Start simple; move to features when the app grows beyond ~10 pages
> - Feature folders map naturally to team ownership
