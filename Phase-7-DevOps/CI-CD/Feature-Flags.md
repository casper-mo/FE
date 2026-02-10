# Feature Flags

## What Are Feature Flags?

Feature flags (also called feature toggles) are a technique for **controlling feature visibility at runtime** without deploying new code. They decouple deployment from release.

```
Deploy code  ──→  Flag OFF  ──→  Feature hidden
                     │
                  Flag ON   ──→  Feature visible
```

---

## Use Cases

| Use Case            | Description                                         |
| ------------------- | --------------------------------------------------- |
| **Gradual rollout** | Release to 5% → 25% → 50% → 100% of users           |
| **A/B testing**     | Show variant A to half, variant B to the other half |
| **Kill switch**     | Instantly disable a broken feature without rollback |
| **Beta features**   | Enable for internal users or beta testers only      |
| **Trunk-based dev** | Merge incomplete features behind flags              |
| **Entitlements**    | Enable premium features per subscription tier       |

> [!tip] Ship When Ready
> Feature flags let you merge to main and deploy continuously. The feature is only "released" when the flag is turned on.

---

## LaunchDarkly

LaunchDarkly is the most popular **managed feature flag platform**.

### SDK Setup

```bash
npm install launchdarkly-react-client-sdk
```

### Provider Setup

```tsx
// app/providers.tsx
import { LDProvider } from "launchdarkly-react-client-sdk";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <LDProvider
      clientSideID="YOUR_CLIENT_SIDE_ID"
      context={{
        kind: "user",
        key: "user-123",
        name: "Jane Doe",
        email: "jane@example.com",
        custom: {
          plan: "premium",
          company: "Acme",
        },
      }}
    >
      {children}
    </LDProvider>
  );
}
```

### Using Flags in Components

```tsx
import { useFlags, useLDClient } from "launchdarkly-react-client-sdk";

function Dashboard() {
  const { newDashboard, darkMode, maxItems } = useFlags();
  const ldClient = useLDClient();

  // Boolean flag
  if (newDashboard) {
    return <NewDashboard />;
  }

  // Multivariate flags
  return (
    <div className={darkMode ? "dark" : "light"}>
      <ItemList limit={maxItems} /> {/* Number flag */}
    </div>
  );
}
```

### Tracking Events

```tsx
const ldClient = useLDClient();

function handlePurchase() {
  ldClient?.track("purchase-completed", {
    amount: 49.99,
    plan: "premium",
  });
}
```

---

## Unleash (Self-Hosted)

Unleash is an **open-source** feature flag platform you can self-host.

### Setup

```bash
# Docker
docker run -d -p 4242:4242 unleashorg/unleash-server

# Client SDK
npm install @unleash/proxy-client-react
```

### Provider Setup

```tsx
import { FlagProvider } from "@unleash/proxy-client-react";

const config = {
  url: "https://your-unleash-instance.com/api/frontend",
  clientKey: "your-proxy-key",
  appName: "my-app",
  refreshInterval: 15, // seconds
};

function App() {
  return (
    <FlagProvider config={config}>
      <MyApp />
    </FlagProvider>
  );
}
```

### Using Flags

```tsx
import { useFlag, useVariant } from "@unleash/proxy-client-react";

function FeatureComponent() {
  const isEnabled = useFlag("new-checkout");
  const variant = useVariant("checkout-design");

  if (!isEnabled) return <OldCheckout />;

  if (variant.name === "design-a") return <CheckoutA />;
  if (variant.name === "design-b") return <CheckoutB />;

  return <DefaultCheckout />;
}
```

---

## Building a Custom Feature Flag System

For simpler needs, you can build your own.

### API-Based Approach

```ts
// lib/feature-flags.ts
type FlagValue = boolean | string | number;

interface FeatureFlags {
  [key: string]: FlagValue;
}

class FeatureFlagService {
  private flags: FeatureFlags = {};
  private listeners: Set<() => void> = new Set();

  async initialize(userId: string) {
    // Fetch flags from your API
    const response = await fetch(`/api/flags?userId=${userId}`);
    this.flags = await response.json();
    this.notify();
  }

  isEnabled(flag: string): boolean {
    return this.flags[flag] === true;
  }

  getValue<T extends FlagValue>(flag: string, defaultValue: T): T {
    return (this.flags[flag] as T) ?? defaultValue;
  }

  subscribe(listener: () => void) {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }

  private notify() {
    this.listeners.forEach((listener) => listener());
  }
}

export const featureFlags = new FeatureFlagService();
```

### React Hook

```tsx
// hooks/useFeatureFlag.ts
import { useSyncExternalStore, useCallback } from "react";
import { featureFlags } from "@/lib/feature-flags";

export function useFeatureFlag(flag: string): boolean {
  const getSnapshot = useCallback(() => featureFlags.isEnabled(flag), [flag]);

  return useSyncExternalStore(
    featureFlags.subscribe.bind(featureFlags),
    getSnapshot,
  );
}

export function useFeatureFlagValue<T>(flag: string, defaultValue: T): T {
  const getSnapshot = useCallback(
    () => featureFlags.getValue(flag, defaultValue),
    [flag, defaultValue],
  );

  return useSyncExternalStore(
    featureFlags.subscribe.bind(featureFlags),
    getSnapshot,
  );
}
```

### API Route (Next.js)

```ts
// app/api/flags/route.ts
import { NextRequest, NextResponse } from "next/server";

const FLAGS_CONFIG = {
  "new-dashboard": {
    enabled: true,
    rolloutPercentage: 50,
    allowedUsers: ["user-123", "user-456"],
  },
  "dark-mode": {
    enabled: true,
    rolloutPercentage: 100,
  },
  "beta-feature": {
    enabled: true,
    rolloutPercentage: 0,
    allowedUsers: ["internal-*"],
  },
};

function isEnabledForUser(
  config: (typeof FLAGS_CONFIG)[string],
  userId: string,
): boolean {
  if (!config.enabled) return false;

  // Check allowed users
  if (
    config.allowedUsers?.some((pattern) => {
      if (pattern.endsWith("*")) {
        return userId.startsWith(pattern.slice(0, -1));
      }
      return userId === pattern;
    })
  ) {
    return true;
  }

  // Percentage-based rollout (deterministic hash)
  const hash = simpleHash(userId) % 100;
  return hash < config.rolloutPercentage;
}

function simpleHash(str: string): number {
  let hash = 0;
  for (let i = 0; i < str.length; i++) {
    hash = (hash << 5) - hash + str.charCodeAt(i);
    hash |= 0;
  }
  return Math.abs(hash);
}

export async function GET(request: NextRequest) {
  const userId = request.nextUrl.searchParams.get("userId") ?? "anonymous";

  const flags: Record<string, boolean> = {};
  for (const [flag, config] of Object.entries(FLAGS_CONFIG)) {
    flags[flag] = isEnabledForUser(config, userId);
  }

  return NextResponse.json(flags);
}
```

### Usage in Components

```tsx
function Navigation() {
  const showNewDashboard = useFeatureFlag("new-dashboard");

  return (
    <nav>
      <Link href="/">Home</Link>
      {showNewDashboard && <Link href="/dashboard-v2">New Dashboard</Link>}
      <Link href="/settings">Settings</Link>
    </nav>
  );
}
```

> [!warning] Clean Up Old Flags
> Feature flags are temporary. Once a feature is fully rolled out, **remove the flag** and the conditional code. Stale flags create technical debt.

---

## Server-Side Flags in Next.js

```tsx
// app/dashboard/page.tsx
import { cookies } from "next/headers";

async function getFlags(userId: string) {
  const res = await fetch(
    `${process.env.FLAG_SERVICE_URL}/flags?userId=${userId}`,
    {
      next: { revalidate: 60 }, // Cache for 60s
    },
  );
  return res.json();
}

export default async function DashboardPage() {
  const cookieStore = await cookies();
  const userId = cookieStore.get("userId")?.value ?? "anonymous";
  const flags = await getFlags(userId);

  return flags.newDashboard ? <NewDashboard /> : <OldDashboard />;
}
```

---

## Best Practices

1. **Name flags clearly**: `enable-new-checkout`, not `flag-1`
2. **Set expiration dates**: Track when flags should be removed
3. **Limit active flags**: Too many flags = hard to reason about state
4. **Test both states**: Unit tests should cover flag on AND off
5. **Use typed flags**: Define a TypeScript interface for your flags
6. **Log flag evaluations**: Know which users got which experience
7. **Default to off**: New flags should be false by default

```ts
// Type-safe flags
interface AppFlags {
  "new-dashboard": boolean;
  "dark-mode": boolean;
  "max-upload-size": number;
  "checkout-variant": "control" | "variant-a" | "variant-b";
}
```

---

## Key Takeaways

- Feature flags **decouple deployment from release**
- Use **LaunchDarkly** for enterprise grade, **Unleash** for self-hosted
- A custom system works for simpler needs (API + React hook)
- Always **clean up** flags after full rollout
- Use percentage-based rollout with deterministic hashing
- Test both flag states in your test suite
- Server-side flags prevent flash of wrong content
