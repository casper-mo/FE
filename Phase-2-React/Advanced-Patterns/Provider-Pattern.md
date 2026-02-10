# Provider Pattern and Dependency Injection

## Overview

The **Provider pattern** uses React Context to inject dependencies (data, services, configuration) into the component tree without prop drilling. It functions as a form of **dependency injection (DI)** — components declare what they need, and providers supply it.

---

## React Context as a DI Container

### The Basic Pattern

```tsx
// 1. Create the context (the "interface")
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
  isAuthenticated: boolean;
}

const AuthContext = createContext<AuthContextType | null>(null);

// 2. Create the provider (the "implementation")
function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (credentials: Credentials) => {
    const user = await authService.login(credentials);
    setUser(user);
  };

  const logout = () => {
    authService.logout();
    setUser(null);
  };

  const value: AuthContextType = {
    user,
    login,
    logout,
    isAuthenticated: user !== null,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

// 3. Create the consumer hook (safe access)
function useAuth(): AuthContextType {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used within an AuthProvider");
  }
  return context;
}
```

### Usage

```tsx
// Wrap your app
function App() {
  return (
    <AuthProvider>
      <Router />
    </AuthProvider>
  );
}

// Any component can access auth — no prop drilling
function UserMenu() {
  const { user, logout, isAuthenticated } = useAuth();

  if (!isAuthenticated) return <LoginButton />;

  return (
    <div>
      <span>{user?.name}</span>
      <button onClick={logout}>Sign Out</button>
    </div>
  );
}
```

---

## Multi-Provider Composition

Real apps have many providers. Compose them cleanly.

### Naive Approach (Provider Hell)

```tsx
// ❌ Provider pyramid
function App() {
  return (
    <ThemeProvider>
      <AuthProvider>
        <QueryClientProvider client={queryClient}>
          <NotificationProvider>
            <ModalProvider>
              <ToastProvider>
                <Router />
              </ToastProvider>
            </ModalProvider>
          </NotificationProvider>
        </QueryClientProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}
```

### Clean Approach: ComposeProviders Utility

```tsx
interface ProviderProps {
  children: ReactNode;
}

type Provider = React.ComponentType<ProviderProps>;

function ComposeProviders({
  providers,
  children,
}: {
  providers: Provider[];
  children: ReactNode;
}) {
  return providers.reduceRight(
    (acc, Provider) => <Provider>{acc}</Provider>,
    children
  );
}
```

### Usage

```tsx
function App() {
  return (
    <ComposeProviders
      providers={[
        ThemeProvider,
        AuthProvider,
        ({ children }) => (
          <QueryClientProvider client={queryClient}>
            {children}
          </QueryClientProvider>
        ),
        NotificationProvider,
        ModalProvider,
        ToastProvider,
      ]}
    >
      <Router />
    </ComposeProviders>
  );
}
```

> [!tip] Provider Order Matters
> Providers wrap from outer to inner. The first provider in the array is the **outermost** wrapper. If `AuthProvider` depends on `QueryClientProvider`, put `QueryClientProvider` first.

---

## Avoiding Provider Hell

### Strategy 1: Group Related Providers

```tsx
// Combine related contexts into a single provider
function AppProviders({ children }: { children: ReactNode }) {
  return (
    <ThemeProvider>
      <AuthProvider>
        <QueryClientProvider client={queryClient}>
          {children}
        </QueryClientProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}

// Feature-specific providers stay local
function DashboardPage() {
  return (
    <DashboardProvider>
      <FilterProvider>
        <Dashboard />
      </FilterProvider>
    </DashboardProvider>
  );
}
```

### Strategy 2: Colocate Providers with Features

Don't put everything at the root. Put providers **where they're needed**:

```tsx
// ❌ Cart provider at root — every page loads cart logic
<CartProvider>
  <App /> {/* includes Home, Blog, About — none need cart */}
</CartProvider>

// ✅ Cart provider only where needed
function ShopPage() {
  return (
    <CartProvider>
      <ProductGrid />
      <CartSidebar />
    </CartProvider>
  );
}
```

---

## Provider Pattern for Testing (Mock Providers)

One of the biggest advantages of the provider pattern — **easy testing** by swapping implementations.

### Creating a Test Wrapper

```tsx
// test-utils.tsx
import { render, type RenderOptions } from "@testing-library/react";

interface MockAuthState {
  user?: User | null;
  isAuthenticated?: boolean;
}

function createMockAuthProvider(overrides: MockAuthState = {}) {
  const defaultValue: AuthContextType = {
    user: overrides.user ?? null,
    isAuthenticated: overrides.isAuthenticated ?? false,
    login: vi.fn(),
    logout: vi.fn(),
  };

  return function MockAuthProvider({ children }: { children: ReactNode }) {
    return (
      <AuthContext.Provider value={defaultValue}>
        {children}
      </AuthContext.Provider>
    );
  };
}

function AllProviders({ children }: { children: ReactNode }) {
  return (
    <ThemeProvider defaultTheme="light">
      <AuthContext.Provider
        value={{
          user: { id: "1", name: "Test User", email: "test@test.com" },
          isAuthenticated: true,
          login: vi.fn(),
          logout: vi.fn(),
        }}
      >
        <QueryClientProvider client={new QueryClient()}>
          {children}
        </QueryClientProvider>
      </AuthContext.Provider>
    </ThemeProvider>
  );
}

function renderWithProviders(
  ui: React.ReactElement,
  options?: Omit<RenderOptions, "wrapper">
) {
  return render(ui, { wrapper: AllProviders, ...options });
}

export { renderWithProviders, createMockAuthProvider };
```

### Testing Components That Use Context

```tsx
import { renderWithProviders, createMockAuthProvider } from "./test-utils";

describe("UserMenu", () => {
  it("shows user name when authenticated", () => {
    const MockAuth = createMockAuthProvider({
      user: { id: "1", name: "Ali", email: "ali@test.com" },
      isAuthenticated: true,
    });

    render(
      <MockAuth>
        <UserMenu />
      </MockAuth>
    );

    expect(screen.getByText("Ali")).toBeInTheDocument();
  });

  it("shows login button when not authenticated", () => {
    const MockAuth = createMockAuthProvider({
      isAuthenticated: false,
    });

    render(
      <MockAuth>
        <UserMenu />
      </MockAuth>
    );

    expect(screen.getByText("Sign In")).toBeInTheDocument();
  });
});
```

---

## Advanced: Service Provider

Inject entire service objects:

```tsx
// Define service interfaces
interface AnalyticsService {
  track: (event: string, data?: Record<string, unknown>) => void;
  identify: (userId: string) => void;
}

// Real implementation
class MixpanelAnalytics implements AnalyticsService {
  track(event: string, data?: Record<string, unknown>) {
    mixpanel.track(event, data);
  }
  identify(userId: string) {
    mixpanel.identify(userId);
  }
}

// Mock implementation for testing
class MockAnalytics implements AnalyticsService {
  events: Array<{ event: string; data?: Record<string, unknown> }> = [];
  track(event: string, data?: Record<string, unknown>) {
    this.events.push({ event, data });
  }
  identify() {}
}

// Context + Provider
const AnalyticsContext = createContext<AnalyticsService | null>(null);

function useAnalytics(): AnalyticsService {
  const ctx = useContext(AnalyticsContext);
  if (!ctx) throw new Error("useAnalytics must be within AnalyticsProvider");
  return ctx;
}

// In app:
<AnalyticsContext.Provider value={new MixpanelAnalytics()}>
  <App />
</AnalyticsContext.Provider>

// In tests:
<AnalyticsContext.Provider value={new MockAnalytics()}>
  <ComponentUnderTest />
</AnalyticsContext.Provider>
```

---

## Stable Provider Values

> [!warning] Avoid Unnecessary Context Re-renders
> If you create the value object inline, it gets a new reference every render, causing **all consumers** to re-render.

```tsx
// ❌ New object every render → all consumers re-render
function BadProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState(null);
  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// ✅ Memoize the value
function GoodProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState(null);

  const value = useMemo(
    () => ({ user, login, logout }),
    [user] // login/logout are stable if using useCallback
  );

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}
```

---

## Key Takeaways

1. The Provider pattern uses Context as a **dependency injection container**
2. Always create a **custom hook** (`useAuth`) with a null check for safe access
3. Use **ComposeProviders** utility to avoid deeply nested provider trees
4. **Colocate** providers with features — don't put everything at the root
5. Providers make testing easy — **swap implementations** via mock providers
6. **Memoize** provider values to prevent unnecessary consumer re-renders
7. Split state/dispatch contexts for fine-grained re-render control
8. Provider order matters — outer providers are available to inner ones
