# API Versioning Strategies

## Why Version APIs?

APIs evolve. New fields are added, old ones removed, response formats change. Versioning allows you to **make breaking changes without breaking existing clients**.

> [!info] The Core Problem
> Client A uses `/api/users` expecting `{ name: string }`.
> You change it to `{ firstName: string, lastName: string }`.
> Client A breaks. Versioning prevents this.

---

## Breaking vs Non-Breaking Changes

### Non-Breaking (Safe)

```
✅ Adding a new optional field to the response
✅ Adding a new optional query parameter
✅ Adding a new endpoint
✅ Adding a new enum value (if client handles unknown values)
✅ Increasing rate limits
```

### Breaking (Requires Version Bump)

```
❌ Removing a field from the response
❌ Renaming a field
❌ Changing a field's type (string → number)
❌ Changing URL structure
❌ Making a previously optional param required
❌ Changing authentication method
❌ Changing error response format
❌ Changing pagination format
```

> [!tip] Rule of Thumb
> If existing clients would break without code changes, it's a breaking change and needs a new version.

---

## Strategy 1: URL Path Versioning

The version is part of the URL path. Most common and most explicit.

```
GET /api/v1/users
GET /api/v2/users
GET /api/v1/users/123/orders
GET /api/v2/users/123/orders
```

### Next.js Implementation

```
app/
├── api/
│   ├── v1/
│   │   ├── users/
│   │   │   └── route.ts        ← /api/v1/users
│   │   └── orders/
│   │       └── route.ts        ← /api/v1/orders
│   └── v2/
│       ├── users/
│       │   └── route.ts        ← /api/v2/users
│       └── orders/
│           └── route.ts        ← /api/v2/orders
```

```typescript
// app/api/v1/users/route.ts
export async function GET() {
  const users = await db.user.findMany();
  return Response.json(
    users.map((u) => ({
      id: u.id,
      name: u.name, // v1 format: single "name" field
      email: u.email,
    })),
  );
}

// app/api/v2/users/route.ts
export async function GET() {
  const users = await db.user.findMany();
  return Response.json(
    users.map((u) => ({
      id: u.id,
      firstName: u.firstName, // v2 format: split name fields
      lastName: u.lastName,
      email: u.email,
      avatar: u.avatar, // v2: new field
    })),
  );
}
```

### Share Logic Between Versions

```typescript
// lib/users/getUsersV1.ts
export function formatUserV1(user: DbUser) {
  return { id: user.id, name: user.name, email: user.email };
}

// lib/users/getUsersV2.ts
export function formatUserV2(user: DbUser) {
  return {
    id: user.id,
    firstName: user.firstName,
    lastName: user.lastName,
    email: user.email,
    avatar: user.avatar,
  };
}

// Route handlers import the appropriate formatter
```

> [!success] URL Versioning Pros
>
> - Most visible and explicit
> - Easy to route and test
> - Cacheable (different URLs = different cache entries)
> - Clear in docs and client SDKs

> [!warning] URL Versioning Cons
>
> - URL changes for every version
> - Can lead to code duplication between versions
> - Clients need to update their base URL

---

## Strategy 2: Header Versioning

The version is sent in a request header. URL stays the same.

```
GET /api/users
Accept: application/vnd.myapp.v2+json

# Or custom header
GET /api/users
X-API-Version: 2
```

```typescript
// app/api/users/route.ts
export async function GET(request: Request) {
  const version = request.headers.get("X-API-Version") || "1";
  const users = await db.user.findMany();

  switch (version) {
    case "2":
      return Response.json(users.map(formatUserV2));
    case "1":
    default:
      return Response.json(users.map(formatUserV1));
  }
}
```

> [!tip] When to Use Header Versioning
>
> - When you want clean, version-free URLs
> - APIs consumed by controlled clients (internal, mobile apps)
> - **Not ideal for browser testing** — you can't paste a URL into the browser with custom headers

---

## Strategy 3: Query Parameter Versioning

```
GET /api/users?version=2
GET /api/users?v=2
```

```typescript
// app/api/users/route.ts
import { NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const version = request.nextUrl.searchParams.get("v") || "1";
  const users = await db.user.findMany();

  if (version === "2") {
    return Response.json(users.map(formatUserV2));
  }
  return Response.json(users.map(formatUserV1));
}
```

> [!warning] Downsides
>
> - Can be forgotten by clients
> - Mixes concerns (versioning + data query params)
> - Less explicit than URL versioning

---

## Strategy Comparison

| Strategy           | Visibility | Caching               | Simplicity  | Use Case                |
| ------------------ | ---------- | --------------------- | ----------- | ----------------------- |
| URL path `/v1/`    | ✅ High    | ✅ Cached separately  | ✅ Simple   | Public APIs, most teams |
| Header             | ❌ Hidden  | ⚠️ Vary header needed | ⚠️ Moderate | Internal APIs, mobile   |
| Query param `?v=2` | ⚠️ Medium  | ⚠️ Varies             | ✅ Simple   | Quick/informal APIs     |

---

## Semantic Versioning for APIs

Apply SemVer principles to APIs:

```
MAJOR.MINOR.PATCH

MAJOR — Breaking changes (new version needed)
MINOR — New features, backwards-compatible
PATCH — Bug fixes, no API surface change

Example:
v1.0.0 → v1.1.0 (added `avatar` field — non-breaking)
v1.1.0 → v1.1.1 (fixed date format bug)
v1.1.1 → v2.0.0 (renamed `name` → `firstName`/`lastName` — breaking)
```

> [!info] In Practice
> Most public APIs version by MAJOR only (`v1`, `v2`, `v3`) and absorb minor additions into the current version. Only bump when you make breaking changes.

---

## Migration Strategies

### 1. Sunset Policy

```
HTTP/1.1 200 OK
Sunset: Sat, 01 Jul 2026 00:00:00 GMT
Deprecation: true
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

```typescript
// Middleware: add deprecation headers to v1 routes
export function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith("/api/v1")) {
    const response = NextResponse.next();
    response.headers.set("Sunset", "Sat, 01 Jul 2026 00:00:00 GMT");
    response.headers.set("Deprecation", "true");
    response.headers.set("Link", '</api/v2>; rel="successor-version"');
    return response;
  }
}
```

### 2. Parallel Running

Run v1 and v2 simultaneously:

1. Deploy v2 alongside v1
2. Notify clients of v2 availability
3. Set sunset date for v1
4. Monitor v1 usage — when near zero, remove it

### 3. Feature Flags / Gradual Rollout

```typescript
// Roll out v2 to a percentage of clients
export async function GET(request: Request) {
  const clientId = request.headers.get("X-Client-ID");
  const useV2 = await isFeatureEnabled("api-v2", clientId);

  const users = await db.user.findMany();
  return Response.json(users.map(useV2 ? formatUserV2 : formatUserV1));
}
```

---

## Best Practices

> [!abstract] Summary
>
> - **URL versioning** (`/api/v1/`) is the default choice — simple, visible, cacheable
> - Only bump versions for **breaking changes**; add new fields without versioning
> - Use **Sunset** headers to announce deprecation of old versions
> - Share business logic between versions — only the response formatting should differ
> - Document each version clearly in your API docs
> - Monitor usage of old versions before removing them
> - Consider **one version behind** policy: support current and previous version
