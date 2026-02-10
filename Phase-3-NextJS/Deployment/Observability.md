# OpenTelemetry and Observability

**Observability** is the ability to understand what your application is doing in production — which functions are slow, where errors occur, and how requests flow through your system. Next.js has built-in support for **OpenTelemetry** (OTel), the industry-standard framework for distributed tracing, metrics, and logging.

---

## Why Observability Matters

In production, `console.log` isn't enough. You need:

- **Tracing** — Follow a request through Server Components, data fetches, and API calls
- **Metrics** — Track response times, error rates, cache hit ratios
- **Logging** — Structured logs correlated with request traces

```
User Request → Middleware → Layout → Page → DB Query → External API
                 ↓            ↓       ↓        ↓           ↓
              [Span 1]    [Span 2] [Span 3] [Span 4]   [Span 5]
                         └────── Trace ──────────────────┘
```

> [!note]
> A **trace** represents the full lifecycle of a request. It's made up of **spans** — individual operations (rendering a component, querying a database, calling an API). Together they show you exactly where time is spent.

---

## Setting Up `instrumentation.ts`

Next.js automatically loads `instrumentation.ts` from the root of your project (or `src/`):

```tsx
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    // Only register on the Node.js runtime (not Edge)
    const { NodeSDK } = await import("@opentelemetry/sdk-node");
    const { OTLPTraceExporter } = await import(
      "@opentelemetry/exporter-trace-otlp-http"
    );
    const { Resource } = await import("@opentelemetry/resources");
    const {
      ATTR_SERVICE_NAME,
      ATTR_SERVICE_VERSION,
    } = await import("@opentelemetry/semantic-conventions");
    const { SimpleSpanProcessor } = await import(
      "@opentelemetry/sdk-trace-node"
    );

    const sdk = new NodeSDK({
      resource: new Resource({
        [ATTR_SERVICE_NAME]: "my-nextjs-app",
        [ATTR_SERVICE_VERSION]: "1.0.0",
      }),
      spanProcessor: new SimpleSpanProcessor(
        new OTLPTraceExporter({
          url:
            process.env.OTEL_EXPORTER_OTLP_ENDPOINT ||
            "http://localhost:4318/v1/traces",
        })
      ),
    });

    sdk.start();
  }
}
```

### Install Dependencies

```bash
npm install @opentelemetry/sdk-node \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/resources \
  @opentelemetry/semantic-conventions \
  @opentelemetry/sdk-trace-node \
  @opentelemetry/api
```

> [!tip]
> The `instrumentation.ts` file runs **once** when the server starts. It's the perfect place to set up tracing, monitoring SDKs, or other global initialization.

---

## What Next.js Auto-Instruments

Once OpenTelemetry is configured, Next.js automatically creates spans for:

| Operation | Span Name | Details |
|-----------|-----------|---------|
| HTTP request | `GET /path` | Full request lifecycle |
| Rendering | `rendering route (app) /path` | Server Component rendering |
| Route resolution | `resolve route` | Which route handles the request |
| fetch() calls | `fetch GET https://...` | All server-side fetch requests |
| API routes | `executing api route /api/path` | Route Handler execution |
| Middleware | `middleware` | Middleware execution |
| `generateMetadata` | `generateMetadata /path` | Metadata generation |

---

## Custom Spans

Add your own spans to track specific operations:

```tsx
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("my-nextjs-app");

export async function getProducts() {
  return tracer.startActiveSpan("getProducts", async (span) => {
    try {
      span.setAttribute("db.system", "postgresql");
      span.setAttribute("db.operation", "SELECT");

      const products = await db.products.findMany();

      span.setAttribute("result.count", products.length);
      span.setStatus({ code: 0 }); // OK

      return products;
    } catch (error) {
      span.setStatus({
        code: 2, // ERROR
        message: error instanceof Error ? error.message : "Unknown error",
      });
      span.recordException(error as Error);
      throw error;
    } finally {
      span.end();
    }
  });
}
```

### Custom Span in a Server Component

```tsx
// app/products/page.tsx
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("product-page");

export default async function ProductsPage() {
  return tracer.startActiveSpan("ProductsPage.render", async (span) => {
    const products = await getProducts(); // Creates a child span

    span.setAttribute("products.count", products.length);
    span.end();

    return (
      <div>
        <h1>Products ({products.length})</h1>
        {products.map((p: { id: string; name: string }) => (
          <div key={p.id}>{p.name}</div>
        ))}
      </div>
    );
  });
}
```

---

## Setting Up Jaeger (Local Development)

Jaeger is a popular open-source distributed tracing platform:

```yaml
# docker-compose.yml
version: "3.8"
services:
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686" # Jaeger UI
      - "4318:4318"   # OTLP HTTP receiver
    environment:
      - COLLECTOR_OTLP_ENABLED=true
```

```bash
docker compose up -d

# Jaeger UI available at http://localhost:16686
```

Set the endpoint:

```bash
# .env.local
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

> [!tip]
> After starting your Next.js app and making some requests, open Jaeger UI at `http://localhost:16686`. Select your service name and view traces — you'll see the full breakdown of every request.

---

## Setting Up Grafana (Tempo + Grafana)

For a more production-ready stack:

```yaml
# docker-compose.yml
version: "3.8"
services:
  tempo:
    image: grafana/tempo:latest
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml
    ports:
      - "4317:4317"  # OTLP gRPC
      - "4318:4318"  # OTLP HTTP
      - "3200:3200"  # Tempo query

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
    volumes:
      - ./grafana-datasources.yaml:/etc/grafana/provisioning/datasources/ds.yaml
```

```yaml
# grafana-datasources.yaml
apiVersion: 1
datasources:
  - name: Tempo
    type: tempo
    access: proxy
    url: http://tempo:3200
    isDefault: true
```

> [!note]
> Grafana + Tempo is a powerful combination for production tracing. Grafana provides rich visualization and alerting, while Tempo stores traces efficiently.

---

## Production Setup (Vercel)

On Vercel, use their built-in observability or send traces to your collector:

```bash
# Environment variables on Vercel
OTEL_EXPORTER_OTLP_ENDPOINT=https://otel-collector.your-infra.com
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer your-token
```

### Popular Trace Backends

| Service | Description |
|---------|-------------|
| Jaeger | Open source, self-hosted |
| Grafana Tempo | Open source, scalable |
| Honeycomb | SaaS, great DX |
| Datadog | SaaS, APM + tracing |
| New Relic | SaaS, full observability |
| Axiom | SaaS, log + trace |

---

## Structured Logging with Traces

Correlate your logs with trace IDs for easy debugging:

```tsx
import { trace, context } from "@opentelemetry/api";

function log(message: string, data?: Record<string, unknown>) {
  const span = trace.getSpan(context.active());
  const traceId = span?.spanContext().traceId;
  const spanId = span?.spanContext().spanId;

  console.log(
    JSON.stringify({
      timestamp: new Date().toISOString(),
      message,
      traceId,
      spanId,
      ...data,
    })
  );
}

// Usage
export async function getProducts() {
  log("Fetching products from database");

  const products = await db.products.findMany();

  log("Products fetched", { count: products.length });
  return products;
}
```

Output:

```json
{
  "timestamp": "2026-02-09T10:30:00.000Z",
  "message": "Fetching products from database",
  "traceId": "abc123def456",
  "spanId": "span789"
}
```

> [!tip]
> With trace IDs in your logs, you can click a trace in Jaeger/Grafana and jump directly to the corresponding log entries. This makes debugging production issues dramatically faster.

---

## Middleware Tracing

```tsx
// middleware.ts
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("middleware");

export function middleware(request: Request) {
  return tracer.startActiveSpan("custom-middleware", (span) => {
    span.setAttribute("http.url", request.url);
    span.setAttribute("http.method", request.method);

    // ... middleware logic

    span.end();
  });
}
```

---

## `next.config.ts` for Instrumentation

Ensure your config allows instrumentation:

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    instrumentationHook: true, // Enable in older Next.js versions
  },
};

export default nextConfig;
```

> [!note]
> In Next.js 15+, the instrumentation hook is enabled by default. You don't need the `experimental` flag.

---

## Key Takeaways

- Use `instrumentation.ts` to set up OpenTelemetry — it runs once at server start
- Next.js auto-instruments routes, rendering, fetch, middleware, and metadata generation
- Add custom spans with `tracer.startActiveSpan()` for database queries and business logic
- Use **Jaeger** for local development tracing — easy to set up with Docker
- Use **Grafana + Tempo** or a SaaS provider (Honeycomb, Datadog) for production
- Correlate logs with trace IDs for powerful debugging in production
- Always set `span.end()` and handle errors with `span.recordException()`
- OTel is the industry standard — skills transfer across any framework and language
