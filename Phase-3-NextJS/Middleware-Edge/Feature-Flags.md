# Feature Flags, Geolocation & A/B Testing in Middleware

## Overview

Next.js middleware runs at the Edge before a request reaches your page, making it the perfect place to implement **feature flags**, **geolocation-based routing**, and **A/B testing**. These patterns enable personalization without client-side flicker or layout shifts.

---

## Geolocation in Middleware

Next.js exposes geolocation data via `NextRequest.geo` when deployed on platforms like Vercel:

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  const { geo } = request;
  const country = geo?.country ?? "US";
  const city = geo?.city ?? "unknown";
  const region = geo?.region ?? "unknown";

  console.log(`Visitor from: ${city}, ${region}, ${country}`);

  // Pass geo data downstream via headers
  const response = NextResponse.next();
  response.headers.set("x-user-country", country);
  response.headers.set("x-user-city", city);
  response.headers.set("x-user-region", region);

  return response;
}
```

### Geo-Based Redirects

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

const BLOCKED_COUNTRIES = ["XX", "YY"]; // Replace with actual ISO codes
const EU_COUNTRIES = [
  "AT", "BE", "BG", "HR", "CY", "CZ", "DK", "EE", "FI", "FR",
  "DE", "GR", "HU", "IE", "IT", "LV", "LT", "LU", "MT", "NL",
  "PL", "PT", "RO", "SK", "SI", "ES", "SE",
];

export function middleware(request: NextRequest) {
  const country = request.geo?.country ?? "US";

  // Block restricted countries
  if (BLOCKED_COUNTRIES.includes(country)) {
    return NextResponse.redirect(new URL("/unavailable", request.url));
  }

  // Show GDPR consent banner for EU users
  if (EU_COUNTRIES.includes(country)) {
    const response = NextResponse.next();
    response.headers.set("x-show-gdpr-banner", "true");
    return response;
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

> [!info] `request.geo` is populated by the hosting platform (Vercel, Cloudflare). In local development, it returns `undefined`. Use `x-forwarded-for` or a geo IP service for local testing.

### Reading Geo Data in Server Components

```tsx
// app/page.tsx
import { headers } from "next/headers";

export default async function HomePage() {
  const headersList = await headers();
  const country = headersList.get("x-user-country") ?? "US";
  const showGDPR = headersList.get("x-show-gdpr-banner") === "true";

  return (
    <div>
      <h1>Welcome from {country}</h1>
      {showGDPR && <GDPRBanner />}
    </div>
  );
}
```

---

## A/B Testing with Middleware

A/B testing in middleware assigns users to a variant via cookies, then rewrites to variant pages — no client-side flicker.

### Basic A/B Test Setup

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

const AB_COOKIE = "ab-variant";
const VARIANTS = ["control", "variant-a", "variant-b"] as const;

function getRandomVariant(): string {
  // Weighted distribution: 50% control, 25% variant-a, 25% variant-b
  const random = Math.random();
  if (random < 0.5) return "control";
  if (random < 0.75) return "variant-a";
  return "variant-b";
}

export function middleware(request: NextRequest) {
  // Only apply A/B testing to specific pages
  if (!request.nextUrl.pathname.startsWith("/pricing")) {
    return NextResponse.next();
  }

  // Check for existing variant assignment
  let variant = request.cookies.get(AB_COOKIE)?.value;

  // Assign a variant if not set
  if (!variant || !VARIANTS.includes(variant as any)) {
    variant = getRandomVariant();
  }

  // Rewrite to the variant page
  const url = request.nextUrl.clone();
  url.pathname = `/pricing/${variant}`;

  const response = NextResponse.rewrite(url);

  // Set cookie so the user always sees the same variant
  response.cookies.set(AB_COOKIE, variant, {
    maxAge: 60 * 60 * 24 * 30, // 30 days
    httpOnly: false, // Allow analytics JS to read it
    sameSite: "lax",
    path: "/",
  });

  return response;
}

export const config = {
  matcher: ["/pricing"],
};
```

### A/B Test Page Structure

```
app/
  pricing/
    page.tsx           ← Original (won't be hit; middleware rewrites)
    control/
      page.tsx         ← Control variant
    variant-a/
      page.tsx         ← Test variant A
    variant-b/
      page.tsx         ← Test variant B
```

```tsx
// app/pricing/control/page.tsx
export default function PricingControl() {
  return (
    <div>
      <h1>Pricing</h1>
      <p>Standard pricing page — $29/mo</p>
    </div>
  );
}
```

```tsx
// app/pricing/variant-a/page.tsx
export default function PricingVariantA() {
  return (
    <div>
      <h1>Choose Your Plan</h1>
      <p>Most popular — $24/mo (annual billing)</p>
    </div>
  );
}
```

> [!tip] The URL stays as `/pricing` in the browser because we use `NextResponse.rewrite()`, not `redirect()`. Users don't see the variant in the URL.

### Tracking A/B Test Results

```tsx
"use client";

import { useEffect } from "react";

function getCookie(name: string): string | null {
  const match = document.cookie.match(new RegExp(`(^| )${name}=([^;]+)`));
  return match ? match[2] : null;
}

export function ABTestTracker({ testName }: { testName: string }) {
  useEffect(() => {
    const variant = getCookie("ab-variant");

    // Track to your analytics service
    if (typeof window.gtag === "function") {
      window.gtag("event", "ab_test_impression", {
        test_name: testName,
        variant: variant,
      });
    }

    // Or send to a custom endpoint
    fetch("/api/analytics/ab-impression", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ testName, variant }),
    });
  }, [testName]);

  return null;
}
```

---

## Feature Flags in Middleware

Feature flags allow you to enable or disable features without redeploying. Middleware can check flags and route users accordingly.

### Simple Cookie-Based Feature Flags

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

interface FeatureFlags {
  newDashboard: boolean;
  darkMode: boolean;
  betaAPI: boolean;
}

function getFeatureFlags(request: NextRequest): FeatureFlags {
  const flagsCookie = request.cookies.get("feature-flags")?.value;

  const defaults: FeatureFlags = {
    newDashboard: false,
    darkMode: false,
    betaAPI: false,
  };

  if (!flagsCookie) return defaults;

  try {
    return { ...defaults, ...JSON.parse(flagsCookie) };
  } catch {
    return defaults;
  }
}

export function middleware(request: NextRequest) {
  const flags = getFeatureFlags(request);

  // Rewrite to new dashboard if flag is enabled
  if (
    flags.newDashboard &&
    request.nextUrl.pathname.startsWith("/dashboard")
  ) {
    const url = request.nextUrl.clone();
    url.pathname = url.pathname.replace("/dashboard", "/dashboard-v2");
    return NextResponse.rewrite(url);
  }

  // Pass flags to Server Components via headers
  const response = NextResponse.next();
  response.headers.set("x-feature-flags", JSON.stringify(flags));

  return response;
}
```

### Remote Feature Flags (with Edge Config / Upstash)

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";
import { get } from "@vercel/edge-config";

export async function middleware(request: NextRequest) {
  // Fetch feature flags from Vercel Edge Config (extremely fast)
  const showNewFeature = await get<boolean>("show-new-feature");
  const maintenanceMode = await get<boolean>("maintenance-mode");

  if (maintenanceMode) {
    return NextResponse.rewrite(new URL("/maintenance", request.url));
  }

  if (showNewFeature && request.nextUrl.pathname === "/checkout") {
    return NextResponse.rewrite(new URL("/checkout-v2", request.url));
  }

  return NextResponse.next();
}
```

> [!info] **Vercel Edge Config** is a global, low-latency key-value store designed for feature flags in middleware. Reads take ~1ms at the Edge. Alternatives include **Upstash Redis**, **LaunchDarkly**, or **Statsig**.

### Feature Flag React Hook

```tsx
// hooks/use-feature-flags.ts
"use client";

import { useEffect, useState } from "react";

interface FeatureFlags {
  newDashboard: boolean;
  darkMode: boolean;
  betaAPI: boolean;
}

const defaultFlags: FeatureFlags = {
  newDashboard: false,
  darkMode: false,
  betaAPI: false,
};

export function useFeatureFlags(): FeatureFlags {
  const [flags, setFlags] = useState<FeatureFlags>(defaultFlags);

  useEffect(() => {
    async function fetchFlags() {
      try {
        const res = await fetch("/api/feature-flags");
        const data = await res.json();
        setFlags(data);
      } catch {
        setFlags(defaultFlags);
      }
    }

    fetchFlags();
  }, []);

  return flags;
}
```

```tsx
"use client";

import { useFeatureFlags } from "@/hooks/use-feature-flags";

export function Dashboard() {
  const { newDashboard, darkMode } = useFeatureFlags();

  if (newDashboard) {
    return <NewDashboard darkMode={darkMode} />;
  }

  return <LegacyDashboard />;
}
```

---

## Combining Geo + Feature Flags + A/B Tests

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  const country = request.geo?.country ?? "US";
  const pathname = request.nextUrl.pathname;

  // Geo-based: Show region-specific landing page
  if (pathname === "/" && country === "JP") {
    return NextResponse.rewrite(new URL("/jp", request.url));
  }

  // A/B test: Only for US users on /pricing
  if (pathname === "/pricing" && country === "US") {
    let variant = request.cookies.get("pricing-ab")?.value;

    if (!variant) {
      variant = Math.random() < 0.5 ? "control" : "variant-a";
    }

    const response = NextResponse.rewrite(
      new URL(`/pricing/${variant}`, request.url)
    );
    response.cookies.set("pricing-ab", variant, { maxAge: 86400 * 30 });
    return response;
  }

  // Feature flag: new checkout for beta users
  const isBetaUser = request.cookies.get("beta-user")?.value === "true";
  if (pathname === "/checkout" && isBetaUser) {
    return NextResponse.rewrite(new URL("/checkout-v2", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/", "/pricing", "/checkout"],
};
```

---

## Key Takeaways

> [!summary]
> - **Geolocation** data is available via `request.geo` at the Edge — use it for regional redirects, GDPR banners, and localized content
> - **A/B testing** in middleware uses cookies for variant assignment and `rewrite()` to serve variants without URL changes
> - Always persist A/B variant in a cookie so users see consistent experiences
> - **Feature flags** can be cookie-based (simple) or remote (Edge Config, Upstash, LaunchDarkly)
> - Middleware runs before rendering, eliminating client-side flicker for all these patterns
> - Combine geo, A/B, and feature flags in a single middleware for comprehensive personalization
> - Track variant impressions via analytics for data-driven decisions
