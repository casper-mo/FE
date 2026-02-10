# Dependency Injection in React Applications

## What is Dependency Injection?

Dependency Injection (DI) is a design pattern where a component receives its dependencies from the outside rather than creating them internally. This decouples components from concrete implementations, making code more testable and flexible.

> [!info] Core Principle
> **Don't create your dependencies — receive them.** Instead of `new ApiService()` inside a component, inject `ApiService` from the outside.

---

## Why DI Matters in Frontend

| Without DI | With DI |
|---|---|
| Component creates its own services | Component receives services |
| Hard to test (can't mock dependencies) | Easy to mock for testing |
| Tightly coupled to implementations | Loosely coupled via interfaces |
| Changing a service requires changing consumers | Swap implementations without touching consumers |

---

## 1. Constructor Injection via Props

The simplest form of DI — pass dependencies as props.

```typescript
// types.ts
export interface NotificationService {
  send(message: string): Promise<void>;
}

// EmailNotificationService.ts
export class EmailNotificationService implements NotificationService {
  async send(message: string): Promise<void> {
    await fetch('/api/email', {
      method: 'POST',
      body: JSON.stringify({ message }),
    });
  }
}

// SlackNotificationService.ts
export class SlackNotificationService implements NotificationService {
  async send(message: string): Promise<void> {
    await fetch('/api/slack', {
      method: 'POST',
      body: JSON.stringify({ text: message }),
    });
  }
}
```

```typescript
// ContactForm.tsx
interface ContactFormProps {
  notificationService: NotificationService;
}

function ContactForm({ notificationService }: ContactFormProps) {
  const handleSubmit = async (data: FormData) => {
    await notificationService.send(`New contact: ${data.get('name')}`);
  };

  return (
    <form onSubmit={(e) => { e.preventDefault(); handleSubmit(new FormData(e.currentTarget)); }}>
      <input name="name" placeholder="Name" required />
      <button type="submit">Submit</button>
    </form>
  );
}

// Usage — inject whichever implementation you want
<ContactForm notificationService={new EmailNotificationService()} />
<ContactForm notificationService={new SlackNotificationService()} />
```

> [!tip] Prop Injection
> Simple and explicit. Best for leaf components or when there are only 1-2 dependencies. For deeply nested trees, use Context instead.

---

## 2. React Context as a DI Container

React Context acts as a natural DI container — provide implementations at the top, consume anywhere below.

### Define the Service Interface

```typescript
// services/types.ts
export interface AuthService {
  login(email: string, password: string): Promise<{ token: string }>;
  logout(): Promise<void>;
  getUser(): Promise<User | null>;
}

export interface AnalyticsService {
  track(event: string, properties?: Record<string, unknown>): void;
  identify(userId: string): void;
}

export interface StorageService {
  get<T>(key: string): T | null;
  set<T>(key: string, value: T): void;
  remove(key: string): void;
}
```

### Create the DI Context

```typescript
// di/ServiceContext.tsx
import { createContext, useContext, type ReactNode } from 'react';
import type { AuthService, AnalyticsService, StorageService } from '../services/types';

interface ServiceContainer {
  auth: AuthService;
  analytics: AnalyticsService;
  storage: StorageService;
}

const ServiceContext = createContext<ServiceContainer | null>(null);

export function ServiceProvider({
  services,
  children,
}: {
  services: ServiceContainer;
  children: ReactNode;
}) {
  return <ServiceContext.Provider value={services}>{children}</ServiceContext.Provider>;
}

export function useServices(): ServiceContainer {
  const context = useContext(ServiceContext);
  if (!context) {
    throw new Error('useServices must be used within a ServiceProvider');
  }
  return context;
}

// Convenience hooks
export function useAuthService(): AuthService {
  return useServices().auth;
}

export function useAnalyticsService(): AnalyticsService {
  return useServices().analytics;
}

export function useStorageService(): StorageService {
  return useServices().storage;
}
```

### Implementations

```typescript
// services/implementations/FirebaseAuthService.ts
import { signInWithEmailAndPassword, signOut } from 'firebase/auth';
import { auth } from '@/lib/firebase';
import type { AuthService } from '../types';

export class FirebaseAuthService implements AuthService {
  async login(email: string, password: string) {
    const result = await signInWithEmailAndPassword(auth, email, password);
    const token = await result.user.getIdToken();
    return { token };
  }

  async logout() {
    await signOut(auth);
  }

  async getUser() {
    const user = auth.currentUser;
    if (!user) return null;
    return { id: user.uid, email: user.email!, name: user.displayName ?? '' };
  }
}

// services/implementations/MixpanelAnalyticsService.ts
import mixpanel from 'mixpanel-browser';
import type { AnalyticsService } from '../types';

export class MixpanelAnalyticsService implements AnalyticsService {
  constructor(token: string) {
    mixpanel.init(token);
  }

  track(event: string, properties?: Record<string, unknown>) {
    mixpanel.track(event, properties);
  }

  identify(userId: string) {
    mixpanel.identify(userId);
  }
}

// services/implementations/LocalStorageService.ts
import type { StorageService } from '../types';

export class LocalStorageService implements StorageService {
  get<T>(key: string): T | null {
    const item = localStorage.getItem(key);
    return item ? JSON.parse(item) : null;
  }

  set<T>(key: string, value: T): void {
    localStorage.setItem(key, JSON.stringify(value));
  }

  remove(key: string): void {
    localStorage.removeItem(key);
  }
}
```

### Wire It Up at the Root

```typescript
// app/providers.tsx
'use client';

import { ServiceProvider } from '@/di/ServiceContext';
import { FirebaseAuthService } from '@/services/implementations/FirebaseAuthService';
import { MixpanelAnalyticsService } from '@/services/implementations/MixpanelAnalyticsService';
import { LocalStorageService } from '@/services/implementations/LocalStorageService';

const services = {
  auth: new FirebaseAuthService(),
  analytics: new MixpanelAnalyticsService(process.env.NEXT_PUBLIC_MIXPANEL_TOKEN!),
  storage: new LocalStorageService(),
};

export function Providers({ children }: { children: React.ReactNode }) {
  return <ServiceProvider services={services}>{children}</ServiceProvider>;
}
```

### Consume in Components

```typescript
// features/auth/components/LoginButton.tsx
'use client';

import { useAuthService, useAnalyticsService } from '@/di/ServiceContext';

export function LoginButton() {
  const auth = useAuthService();
  const analytics = useAnalyticsService();

  const handleLogin = async () => {
    const result = await auth.login('user@example.com', 'password');
    analytics.track('user_logged_in');
  };

  return <button onClick={handleLogin}>Log In</button>;
}
```

---

## 3. Factory Pattern

Create dependencies through factory functions — useful for conditional or environment-based injection.

```typescript
// services/factory.ts
import type { AuthService, AnalyticsService } from './types';
import { FirebaseAuthService } from './implementations/FirebaseAuthService';
import { MockAuthService } from './__mocks__/MockAuthService';
import { MixpanelAnalyticsService } from './implementations/MixpanelAnalyticsService';
import { NoopAnalyticsService } from './implementations/NoopAnalyticsService';

export function createAuthService(): AuthService {
  if (process.env.NODE_ENV === 'test') {
    return new MockAuthService();
  }
  return new FirebaseAuthService();
}

export function createAnalyticsService(): AnalyticsService {
  if (process.env.NODE_ENV === 'development') {
    // Don't send real analytics in dev
    return new NoopAnalyticsService();
  }
  return new MixpanelAnalyticsService(process.env.NEXT_PUBLIC_MIXPANEL_TOKEN!);
}
```

---

## 4. Testing Benefits of DI

> [!success] Why DI Makes Testing Easy
> You swap real implementations with mock/stub implementations — no monkey-patching, no `jest.mock()`.

```typescript
// __tests__/LoginButton.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { ServiceProvider } from '@/di/ServiceContext';
import { LoginButton } from '../LoginButton';

// Mock implementations
const mockAuth = {
  login: vi.fn().mockResolvedValue({ token: 'fake-token' }),
  logout: vi.fn(),
  getUser: vi.fn().mockResolvedValue(null),
};

const mockAnalytics = {
  track: vi.fn(),
  identify: vi.fn(),
};

const mockStorage = {
  get: vi.fn(),
  set: vi.fn(),
  remove: vi.fn(),
};

function renderWithServices(ui: React.ReactElement) {
  return render(
    <ServiceProvider services={{ auth: mockAuth, analytics: mockAnalytics, storage: mockStorage }}>
      {ui}
    </ServiceProvider>
  );
}

test('calls auth.login and tracks analytics event', async () => {
  renderWithServices(<LoginButton />);

  fireEvent.click(screen.getByText('Log In'));

  expect(mockAuth.login).toHaveBeenCalledWith('user@example.com', 'password');
  // After async resolution
  await screen.findByText('Log In');
  expect(mockAnalytics.track).toHaveBeenCalledWith('user_logged_in');
});
```

---

## DI Patterns Comparison

| Pattern | Best For | Trade-Off |
|---|---|---|
| Props injection | Leaf components, 1-2 deps | Prop drilling in deep trees |
| Context-based DI | App-wide services | Requires provider setup |
| Factory functions | Environment-based switching | Less explicit than Context |
| Module-level singletons | Simple apps | Harder to test, tightly coupled |

---

## Key Takeaways

> [!abstract] Summary
> - DI = receive dependencies instead of creating them
> - **React Context** is a natural DI container — define interfaces, provide implementations
> - Create convenience hooks (`useAuthService()`) for clean consumption
> - **Factory pattern** for environment-based or conditional dependency creation
> - **Testing** becomes trivial — inject mocks through the same Context
> - Start with prop injection for simple cases; upgrade to Context DI as the app grows
