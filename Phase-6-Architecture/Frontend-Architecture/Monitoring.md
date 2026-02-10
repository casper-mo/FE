# Logging and Monitoring (Sentry, LogRocket, DataDog)

## Why Monitoring Matters

Production errors are invisible without monitoring. Users don't file bug reports — they leave. Monitoring gives you visibility into errors, performance, and user experience in real-time.

> [!info] The Three Pillars
> 1. **Error Tracking** — Capture and alert on exceptions (Sentry)
> 2. **Performance Monitoring** — Track Web Vitals, API latency, slow renders
> 3. **Session Replay** — Watch real user sessions to understand bugs (LogRocket)

---

## Sentry Setup in Next.js

### Installation

```bash
npx @sentry/wizard@latest -i nextjs
```

This wizard creates the required config files:

```
├── sentry.client.config.ts    ← Client-side initialization
├── sentry.server.config.ts    ← Server-side initialization
├── sentry.edge.config.ts      ← Edge runtime initialization
├── next.config.js             ← Updated with Sentry plugin
└── .env.local                 ← DSN and auth token
```

### Client Configuration

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,

  // Performance Monitoring
  tracesSampleRate: 1.0,        // 100% in dev, lower in production
  
  // Session Replay
  replaysSessionSampleRate: 0.1, // 10% of sessions
  replaysOnErrorSampleRate: 1.0, // 100% of sessions with errors

  integrations: [
    Sentry.replayIntegration(),
    Sentry.browserTracingIntegration(),
  ],

  // Filter out noisy errors
  ignoreErrors: [
    'ResizeObserver loop limit exceeded',
    'Non-Error promise rejection captured',
    /Loading chunk \d+ failed/,
  ],

  beforeSend(event) {
    // Scrub sensitive data
    if (event.request?.headers) {
      delete event.request.headers['Authorization'];
    }
    return event;
  },
});
```

### Server Configuration

```typescript
// sentry.server.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 1.0,
  
  // Capture unhandled promise rejections
  integrations: [
    Sentry.prismaIntegration(),  // If using Prisma
  ],
});
```

### Edge Configuration

```typescript
// sentry.edge.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 1.0,
});
```

### Next.js Config

```javascript
// next.config.js
const { withSentryConfig } = require('@sentry/nextjs');

const nextConfig = {
  // your Next.js config
};

module.exports = withSentryConfig(nextConfig, {
  // Upload source maps for readable stack traces
  org: 'my-org',
  project: 'my-next-app',
  authToken: process.env.SENTRY_AUTH_TOKEN,

  // Suppress source map upload logs
  silent: true,

  // Hides source maps from generated client bundles
  hideSourceMaps: true,

  // Automatically tree-shake Sentry logger statements
  disableLogger: true,
});
```

### Capturing Errors Manually

```typescript
import * as Sentry from '@sentry/nextjs';

// Capture an exception
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error, {
    tags: { feature: 'checkout', page: 'payment' },
    extra: { orderId: '12345', userId: 'user-abc' },
  });
}

// Capture a message
Sentry.captureMessage('User hit rate limit', 'warning');

// Set user context (who experienced the error)
Sentry.setUser({
  id: 'user-abc',
  email: 'user@example.com',
  username: 'johndoe',
});

// Add breadcrumbs (trail of events before an error)
Sentry.addBreadcrumb({
  category: 'ui',
  message: 'User clicked "Buy Now"',
  level: 'info',
});
```

### Error Boundary Integration

```typescript
// app/global-error.tsx
'use client';

import * as Sentry from '@sentry/nextjs';
import { useEffect } from 'react';

export default function GlobalError({ error, reset }: { error: Error; reset: () => void }) {
  useEffect(() => {
    Sentry.captureException(error);
  }, [error]);

  return (
    <html>
      <body>
        <h1>Something went wrong!</h1>
        <button onClick={reset}>Try Again</button>
      </body>
    </html>
  );
}
```

---

## Source Maps Upload

Source maps convert minified stack traces back to readable source code.

```bash
# In CI/CD — upload source maps
npx @sentry/cli sourcemaps upload --org my-org --project my-next-app ./next/static
```

> [!tip] Hide Source Maps
> Set `hideSourceMaps: true` in the Sentry config to upload maps to Sentry but not expose them publicly in the browser.

---

## Performance Monitoring

```typescript
// Track a custom transaction
const transaction = Sentry.startTransaction({
  name: 'checkout-flow',
  op: 'navigation',
});

// Create spans within the transaction
const span = transaction.startChild({
  op: 'api.call',
  description: 'POST /api/orders',
});

await createOrder(orderData);
span.finish();

transaction.finish();
```

### Web Vitals Tracking

Sentry automatically captures Web Vitals (LCP, FID, CLS, FCP, TTFB) — visible in the Performance dashboard.

---

## LogRocket — Session Replay

LogRocket records user sessions so you can "replay" exactly what the user saw and did when an error occurred.

### Setup

```bash
npm install logrocket
```

```typescript
// lib/logrocket.ts
import LogRocket from 'logrocket';

export function initLogRocket() {
  if (process.env.NODE_ENV === 'production') {
    LogRocket.init('your-app-id/your-project');
  }
}

export function identifyUser(user: { id: string; name: string; email: string }) {
  LogRocket.identify(user.id, {
    name: user.name,
    email: user.email,
  });
}

// Integrate with Sentry — attach session URL to Sentry errors
export function integrateSentryWithLogRocket() {
  LogRocket.getSessionURL((sessionURL) => {
    Sentry.setContext('logRocket', { sessionURL });
  });
}
```

```typescript
// app/layout.tsx
'use client';

import { useEffect } from 'react';
import { initLogRocket, integrateSentryWithLogRocket } from '@/lib/logrocket';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    initLogRocket();
    integrateSentryWithLogRocket();
  }, []);

  return <html><body>{children}</body></html>;
}
```

> [!success] LogRocket + Sentry
> When a Sentry error fires, the LogRocket session URL is attached. Click through from Sentry to see the exact user session that caused the error.

---

## DataDog RUM (Real User Monitoring)

DataDog RUM tracks real user sessions, performance metrics, and errors.

### Setup

```bash
npm install @datadog/browser-rum
```

```typescript
// lib/datadog.ts
import { datadogRum } from '@datadog/browser-rum';

export function initDataDogRUM() {
  datadogRum.init({
    applicationId: process.env.NEXT_PUBLIC_DD_APPLICATION_ID!,
    clientToken: process.env.NEXT_PUBLIC_DD_CLIENT_TOKEN!,
    site: 'datadoghq.com',
    service: 'my-next-app',
    env: process.env.NODE_ENV,
    version: '1.0.0',
    sessionSampleRate: 100,
    sessionReplaySampleRate: 20,
    trackUserInteractions: true,
    trackResources: true,
    trackLongTasks: true,
    defaultPrivacyLevel: 'mask-user-input',
  });

  datadogRum.startSessionReplayRecording();
}

export function setDataDogUser(user: { id: string; name: string; email: string }) {
  datadogRum.setUser({
    id: user.id,
    name: user.name,
    email: user.email,
  });
}

export function trackDataDogAction(name: string, context?: Record<string, unknown>) {
  datadogRum.addAction(name, context);
}

export function trackDataDogError(error: Error, context?: Record<string, unknown>) {
  datadogRum.addError(error, context);
}
```

---

## Custom Error Logging Utility

A unified logger that routes to multiple services:

```typescript
// lib/logger.ts
import * as Sentry from '@sentry/nextjs';

type LogLevel = 'debug' | 'info' | 'warn' | 'error' | 'fatal';

interface LogContext {
  tags?: Record<string, string>;
  extra?: Record<string, unknown>;
  user?: { id: string; email?: string };
}

class Logger {
  private isDev = process.env.NODE_ENV === 'development';

  debug(message: string, context?: LogContext) {
    if (this.isDev) console.debug(`[DEBUG] ${message}`, context);
  }

  info(message: string, context?: LogContext) {
    if (this.isDev) console.info(`[INFO] ${message}`, context);
    Sentry.captureMessage(message, { level: 'info', ...this.toSentry(context) });
  }

  warn(message: string, context?: LogContext) {
    console.warn(`[WARN] ${message}`, context);
    Sentry.captureMessage(message, { level: 'warning', ...this.toSentry(context) });
  }

  error(error: Error | string, context?: LogContext) {
    const err = typeof error === 'string' ? new Error(error) : error;
    console.error(`[ERROR]`, err, context);
    Sentry.captureException(err, this.toSentry(context));
  }

  fatal(error: Error, context?: LogContext) {
    console.error(`[FATAL]`, error, context);
    Sentry.captureException(error, { level: 'fatal', ...this.toSentry(context) });
  }

  private toSentry(context?: LogContext) {
    return {
      tags: context?.tags,
      extra: context?.extra,
      user: context?.user,
    };
  }
}

export const logger = new Logger();
```

### Usage

```typescript
import { logger } from '@/lib/logger';

// In API routes
try {
  const order = await processOrder(data);
  logger.info('Order processed', { tags: { orderId: order.id } });
} catch (error) {
  logger.error(error instanceof Error ? error : new Error('Order failed'), {
    tags: { feature: 'checkout' },
    extra: { orderData: data },
  });
}

// In components
logger.warn('Deprecated API endpoint used', {
  tags: { endpoint: '/api/v1/users' },
});
```

---

## Comparison Table

| Feature | Sentry | LogRocket | DataDog |
|---|---|---|---|
| Error tracking | ✅ Excellent | ✅ Good | ✅ Good |
| Performance monitoring | ✅ Web Vitals | ❌ Limited | ✅ RUM + APM |
| Session replay | ✅ (add-on) | ✅ Core feature | ✅ Yes |
| Source maps | ✅ Built-in | ✅ Supported | ✅ Supported |
| Alerting | ✅ Advanced | ✅ Basic | ✅ Advanced |
| Pricing | Free tier available | Free tier available | Expensive |
| Best for | Error tracking | Debugging UX issues | Full observability |

---

## Key Takeaways

> [!abstract] Summary
> - **Sentry** — Best-in-class error tracking; set up client, server, and edge configs
> - Upload **source maps** for readable stack traces
> - Use **`beforeSend`** to scrub sensitive data
> - **LogRocket** — Session replay to see exactly what users experienced
> - **DataDog RUM** — Full observability (errors, performance, sessions)
> - Build a **unified logger** that routes to your monitoring services
> - Integrate monitoring with error boundaries for automatic capture
> - Always set **user context** so you know who experienced the error
