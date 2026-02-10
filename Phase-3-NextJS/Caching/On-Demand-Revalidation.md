# On-Demand Revalidation

**On-demand revalidation** lets you purge cached data **immediately** when content changes — rather than waiting for a time interval to expire. This is essential for CMS-driven sites, e-commerce, and any app where stale content is unacceptable after an update.

---

## Why On-Demand?

Time-based revalidation (`next: { revalidate: 60 }`) is a good default, but it has a problem: your content can be **stale for up to N seconds** after an update. On-demand revalidation solves this by triggering cache purges the moment a change occurs.

```
Time-Based:
  Content updated → Wait up to 60s → Stale data served → Eventually refreshes

On-Demand:
  Content updated → Webhook fires → Cache purged → Next request gets fresh data
```

> [!tip]
> Use on-demand revalidation for content that **must be fresh immediately** after updates (blog posts, product prices, inventory). Use time-based revalidation for content where slight staleness is acceptable (analytics, trending posts).

---

## Setting Up a Revalidation API Route

The most common pattern is an API route that accepts webhook calls from your CMS or backend:

### Basic Route Handler

```tsx
// app/api/revalidate/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidatePath, revalidateTag } from "next/cache";

export async function POST(request: NextRequest) {
  const body = await request.json();

  try {
    if (body.tag) {
      revalidateTag(body.tag);
      return NextResponse.json({
        revalidated: true,
        tag: body.tag,
        now: Date.now(),
      });
    }

    if (body.path) {
      revalidatePath(body.path);
      return NextResponse.json({
        revalidated: true,
        path: body.path,
        now: Date.now(),
      });
    }

    return NextResponse.json(
      { error: "Missing tag or path" },
      { status: 400 }
    );
  } catch (err) {
    return NextResponse.json(
      { error: "Revalidation failed" },
      { status: 500 }
    );
  }
}
```

### Calling It

```bash
# Revalidate by tag
curl -X POST https://myapp.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"tag": "posts"}'

# Revalidate by path
curl -X POST https://myapp.com/api/revalidate \
  -H "Content-Type: application/json" \
  -d '{"path": "/blog"}'
```

---

## Securing with Tokens

> [!warning]
> **Never leave revalidation endpoints unprotected.** Anyone who can call your revalidation endpoint can flush your cache, potentially causing a surge of origin requests (cache stampede).

### Secret Token Approach

```tsx
// app/api/revalidate/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidateTag } from "next/cache";

const REVALIDATION_SECRET = process.env.REVALIDATION_SECRET;

export async function POST(request: NextRequest) {
  // 1. Verify the secret token
  const authHeader = request.headers.get("authorization");

  if (authHeader !== `Bearer ${REVALIDATION_SECRET}`) {
    return NextResponse.json(
      { error: "Unauthorized" },
      { status: 401 }
    );
  }

  // 2. Parse the body
  const body = await request.json();

  if (!body.tag) {
    return NextResponse.json(
      { error: "Missing tag" },
      { status: 400 }
    );
  }

  // 3. Revalidate
  revalidateTag(body.tag);

  return NextResponse.json({
    revalidated: true,
    tag: body.tag,
    now: Date.now(),
  });
}
```

Set the secret in your environment variables:

```bash
# .env.local
REVALIDATION_SECRET=my-super-secret-token-12345
```

### Query Parameter Token (Alternative)

```tsx
// app/api/revalidate/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidateTag } from "next/cache";

export async function GET(request: NextRequest) {
  const secret = request.nextUrl.searchParams.get("secret");
  const tag = request.nextUrl.searchParams.get("tag");

  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: "Invalid token" }, { status: 401 });
  }

  if (!tag) {
    return NextResponse.json({ error: "Missing tag" }, { status: 400 });
  }

  revalidateTag(tag);
  return NextResponse.json({ revalidated: true, tag });
}
```

```bash
# Call via URL
curl "https://myapp.com/api/revalidate?secret=my-super-secret-token-12345&tag=posts"
```

> [!note]
> The `Bearer` token approach (via headers) is more secure than query parameters since URLs can appear in server logs, browser history, and referrer headers.

---

## CMS Webhook Integration

### Sanity CMS

```tsx
// app/api/revalidate/sanity/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidateTag } from "next/cache";
import { parseBody } from "next-sanity/webhook";

export async function POST(request: NextRequest) {
  try {
    const { isValidSignature, body } = await parseBody<{
      _type: string;
      slug?: { current: string };
    }>(request, process.env.SANITY_REVALIDATE_SECRET!);

    if (!isValidSignature) {
      return NextResponse.json({ error: "Invalid signature" }, { status: 401 });
    }

    if (!body?._type) {
      return NextResponse.json({ error: "Bad request" }, { status: 400 });
    }

    // Revalidate based on content type
    switch (body._type) {
      case "post":
        revalidateTag("posts");
        if (body.slug?.current) {
          revalidateTag(`post-${body.slug.current}`);
        }
        break;
      case "product":
        revalidateTag("products");
        break;
      default:
        revalidateTag(body._type);
    }

    return NextResponse.json({ revalidated: true, type: body._type });
  } catch (err) {
    return NextResponse.json({ error: "Webhook error" }, { status: 500 });
  }
}
```

### Contentful

```tsx
// app/api/revalidate/contentful/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidateTag } from "next/cache";
import crypto from "crypto";

function verifyWebhookSignature(
  body: string,
  secret: string,
  signature: string
): boolean {
  const hmac = crypto.createHmac("sha256", secret);
  hmac.update(body);
  const digest = hmac.digest("hex");
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(digest)
  );
}

export async function POST(request: NextRequest) {
  const rawBody = await request.text();
  const signature = request.headers.get("x-contentful-signature") ?? "";

  if (
    !verifyWebhookSignature(
      rawBody,
      process.env.CONTENTFUL_WEBHOOK_SECRET!,
      signature
    )
  ) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 401 });
  }

  const payload = JSON.parse(rawBody);
  const contentType = payload.sys?.contentType?.sys?.id;

  if (contentType) {
    revalidateTag(contentType);
  }

  return NextResponse.json({ revalidated: true, contentType });
}
```

---

## Webhook Flow Diagram

```
CMS (Sanity / Contentful / Strapi)
  → Content Updated
    → Fires Webhook to /api/revalidate
      → Verify secret / signature
        → revalidateTag("posts")
          → Data Cache purged
          → Full Route Cache purged
            → Next visitor gets fresh content
```

> [!tip]
> Most headless CMS platforms (Sanity, Contentful, Strapi, WordPress) support webhooks. Configure them to POST to your revalidation endpoint whenever content is created, updated, or deleted.

---

## Revalidation from Server Actions

For user-initiated changes (form submissions), use Server Actions directly:

```tsx
"use server";

import { revalidateTag, revalidatePath } from "next/cache";

export async function publishArticle(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  // Save to database
  await db.articles.create({ data: { title, content, status: "published" } });

  // Immediately revalidate
  revalidateTag("articles");
  revalidatePath("/articles");
}
```

---

## Error Handling and Retry

```tsx
// Robust revalidation endpoint with logging
export async function POST(request: NextRequest) {
  const startTime = Date.now();

  try {
    const body = await request.json();

    // Validate
    if (!body.tag && !body.path) {
      return NextResponse.json(
        { error: "Provide 'tag' or 'path'" },
        { status: 400 }
      );
    }

    // Revalidate
    const results: string[] = [];

    if (body.tag) {
      revalidateTag(body.tag);
      results.push(`tag:${body.tag}`);
    }

    if (body.path) {
      revalidatePath(body.path);
      results.push(`path:${body.path}`);
    }

    console.log(
      `[Revalidation] Purged: ${results.join(", ")} in ${Date.now() - startTime}ms`
    );

    return NextResponse.json({
      revalidated: true,
      results,
      duration: `${Date.now() - startTime}ms`,
    });
  } catch (err) {
    console.error("[Revalidation Error]", err);
    return NextResponse.json(
      { error: "Internal error" },
      { status: 500 }
    );
  }
}
```

> [!note]
> Configure your CMS webhook to **retry** on failure (most CMSs support this). Use logging to monitor revalidation events in production.

---

## Key Takeaways

- On-demand revalidation purges cache **instantly** when content changes
- Create a dedicated API route (`/api/revalidate`) for external webhook calls
- **Always secure** your revalidation endpoints with secret tokens or HMAC signatures
- CMS webhooks trigger revalidation automatically on content updates
- Server Actions can call `revalidatePath` / `revalidateTag` directly for user-initiated changes
- Log revalidation events for debugging and monitoring in production
- Combine on-demand with time-based revalidation as a safety net
