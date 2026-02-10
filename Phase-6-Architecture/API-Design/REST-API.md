# REST API Best Practices

## Resource Naming Conventions

Resources are **nouns**, not verbs. Use plural names and hierarchical paths.

```
✅ Good
GET    /api/users
GET    /api/users/123
GET    /api/users/123/orders
POST   /api/users/123/orders
GET    /api/users/123/orders/456

❌ Bad
GET    /api/getUsers
POST   /api/createUser
GET    /api/user-list
POST   /api/users/123/createOrder
```

> [!tip] Naming Rules
>
> - Use **plural nouns**: `/users`, `/orders`, `/products`
> - Use **kebab-case** for multi-word: `/order-items`, `/payment-methods`
> - Nest resources for relationships: `/users/123/orders`
> - Max 2-3 levels of nesting; beyond that, use query params or flat routes

---

## HTTP Methods and Status Codes

### Methods

| Method   | Purpose                 | Idempotent | Safe |
| -------- | ----------------------- | ---------- | ---- |
| `GET`    | Read resource(s)        | ✅         | ✅   |
| `POST`   | Create a resource       | ❌         | ❌   |
| `PUT`    | Replace entire resource | ✅         | ❌   |
| `PATCH`  | Partial update          | ❌         | ❌   |
| `DELETE` | Delete a resource       | ✅         | ❌   |

### Status Codes

```
2xx Success
  200 OK              — Successful GET, PUT, PATCH, DELETE
  201 Created         — Successful POST (return Location header)
  204 No Content      — Successful DELETE (no body)

3xx Redirection
  301 Moved Permanently
  304 Not Modified

4xx Client Errors
  400 Bad Request     — Validation error, malformed request
  401 Unauthorized    — Missing or invalid authentication
  403 Forbidden       — Authenticated but not authorized
  404 Not Found       — Resource doesn't exist
  409 Conflict        — Resource conflict (duplicate, state conflict)
  422 Unprocessable   — Semantic validation error
  429 Too Many Reqs   — Rate limit exceeded

5xx Server Errors
  500 Internal Error  — Unhandled server error
  502 Bad Gateway     — Upstream service error
  503 Unavailable     — Service temporarily down
```

---

## Pagination

### Offset-Based Pagination

```
GET /api/users?page=2&limit=20

Response:
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 20,
    "total": 156,
    "totalPages": 8
  }
}
```

```typescript
// Next.js Route Handler — offset pagination
import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const page = Math.max(1, Number(searchParams.get("page") || 1));
  const limit = Math.min(
    100,
    Math.max(1, Number(searchParams.get("limit") || 20)),
  );
  const offset = (page - 1) * limit;

  const [users, total] = await Promise.all([
    db.user.findMany({
      skip: offset,
      take: limit,
      orderBy: { createdAt: "desc" },
    }),
    db.user.count(),
  ]);

  return NextResponse.json({
    data: users,
    meta: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  });
}
```

> [!warning] Offset Pagination Limitations
>
> - **Slow on large datasets** — `OFFSET 100000` scans 100K rows
> - **Inconsistent results** — If items are inserted/deleted between pages, you may skip or duplicate items

### Cursor-Based Pagination

Uses a pointer (cursor) to the last item returned. Much more performant for large datasets.

```
GET /api/users?cursor=eyJpZCI6MTIzfQ&limit=20

Response:
{
  "data": [...],
  "meta": {
    "nextCursor": "eyJpZCI6MTQzfQ",
    "hasMore": true
  }
}
```

```typescript
// Next.js Route Handler — cursor pagination
export async function GET(request: NextRequest) {
  const { searchParams } = request.nextUrl;
  const cursor = searchParams.get("cursor");
  const limit = Math.min(100, Number(searchParams.get("limit") || 20));

  const users = await db.user.findMany({
    take: limit + 1, // Fetch one extra to determine hasMore
    ...(cursor && {
      cursor: { id: cursor },
      skip: 1, // Skip the cursor item itself
    }),
    orderBy: { id: "asc" },
  });

  const hasMore = users.length > limit;
  const data = hasMore ? users.slice(0, -1) : users;
  const nextCursor = hasMore ? data[data.length - 1].id : null;

  return NextResponse.json({
    data,
    meta: {
      nextCursor,
      hasMore,
    },
  });
}
```

> [!success] When to Use Which
>
> - **Offset** — Simple, good for admin panels with "page 5 of 20" UI
> - **Cursor** — Better performance, ideal for infinite scroll, feeds, real-time data

---

## Filtering, Sorting, Field Selection

```
# Filtering
GET /api/users?role=admin&status=active

# Sorting (prefix with - for descending)
GET /api/users?sort=createdAt        # ascending
GET /api/users?sort=-createdAt       # descending
GET /api/users?sort=-createdAt,name  # multiple fields

# Field selection (sparse fieldsets)
GET /api/users?fields=id,name,email

# Combined
GET /api/users?role=admin&sort=-createdAt&fields=id,name&page=1&limit=10
```

```typescript
// Parsing sort parameter
function parseSortParam(sort: string | null) {
  if (!sort) return { createdAt: "desc" as const };

  return sort.split(",").reduce((acc, field) => {
    const direction = field.startsWith("-") ? "desc" : "asc";
    const name = field.replace(/^-/, "");
    return { ...acc, [name]: direction };
  }, {});
}

// Parsing fields parameter
function parseFieldsParam(fields: string | null) {
  if (!fields) return undefined;
  return fields.split(",").reduce((acc, field) => {
    return { ...acc, [field.trim()]: true };
  }, {});
}
```

---

## Error Response Format (RFC 7807)

> [!info] RFC 7807 — Problem Details for HTTP APIs
> A standard format for error responses that provides consistent, machine-readable error information.

```json
{
  "type": "https://api.example.com/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "One or more fields failed validation",
  "instance": "/api/users",
  "errors": [
    {
      "field": "email",
      "message": "Must be a valid email address",
      "code": "INVALID_EMAIL"
    },
    {
      "field": "password",
      "message": "Must be at least 8 characters",
      "code": "MIN_LENGTH"
    }
  ]
}
```

```typescript
// lib/api-error.ts
export class ApiError extends Error {
  constructor(
    public status: number,
    public title: string,
    public detail: string,
    public errors?: { field: string; message: string; code: string }[],
  ) {
    super(detail);
  }

  toResponse() {
    return Response.json(
      {
        type: `https://api.example.com/errors/${this.title.toLowerCase().replace(/ /g, "-")}`,
        title: this.title,
        status: this.status,
        detail: this.detail,
        ...(this.errors && { errors: this.errors }),
      },
      { status: this.status },
    );
  }
}

// Usage in route handler
export async function POST(request: NextRequest) {
  const body = await request.json();
  const result = createUserSchema.safeParse(body);

  if (!result.success) {
    throw new ApiError(
      422,
      "Validation Error",
      "One or more fields failed validation",
      result.error.issues.map((issue) => ({
        field: issue.path.join("."),
        message: issue.message,
        code: issue.code,
      })),
    );
  }

  const user = await createUser(result.data);
  return NextResponse.json(user, { status: 201 });
}
```

---

## Rate Limiting Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100         ← Max requests per window
X-RateLimit-Remaining: 87      ← Remaining requests
X-RateLimit-Reset: 1702300800  ← Unix timestamp when window resets
Retry-After: 60                ← Seconds to wait (on 429)
```

```typescript
// middleware.ts — simple rate limiter
import { NextResponse, type NextRequest } from "next/server";

const rateLimit = new Map<string, { count: number; resetTime: number }>();

export function middleware(request: NextRequest) {
  const ip = request.headers.get("x-forwarded-for") || "unknown";
  const now = Date.now();
  const windowMs = 60 * 1000; // 1 minute
  const maxRequests = 100;

  const record = rateLimit.get(ip);

  if (!record || now > record.resetTime) {
    rateLimit.set(ip, { count: 1, resetTime: now + windowMs });
  } else {
    record.count++;
    if (record.count > maxRequests) {
      return NextResponse.json(
        {
          title: "Too Many Requests",
          status: 429,
          detail: "Rate limit exceeded",
        },
        {
          status: 429,
          headers: {
            "Retry-After": String(Math.ceil((record.resetTime - now) / 1000)),
          },
        },
      );
    }
  }

  return NextResponse.next();
}
```

---

## API Versioning

```
# URL versioning (most common)
GET /api/v1/users
GET /api/v2/users

# Header versioning
GET /api/users
Accept: application/vnd.api+json; version=2
```

---

## Key Takeaways

> [!abstract] Summary
>
> - Use **plural nouns** for resource paths, proper HTTP methods and status codes
> - **Cursor pagination** for large datasets and infinite scroll; offset for admin UIs
> - Support **filtering** (`?role=admin`), **sorting** (`?sort=-createdAt`), and **field selection** (`?fields=id,name`)
> - Use **RFC 7807** for consistent, machine-readable error responses
> - Include **rate limiting headers** to communicate limits to clients
> - Version your API — URL versioning (`/v1/`) is simplest and most common
