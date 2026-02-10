# API Testing and Contract Testing

## Overview

API testing verifies that your API endpoints return correct responses, handle errors gracefully, and conform to their contracts. For frontend-focused teams, this means testing Next.js route handlers, validating API contracts between frontend and backend, and ensuring integration with databases and external services.

---

## 1. Testing Next.js Route Handlers (route.ts)

### Unit Testing with Vitest

```ts
// app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";
import { z } from "zod";

const CreateUserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const page = Number(searchParams.get("page") || 1);
  const limit = Number(searchParams.get("limit") || 10);

  const users = await db.user.findMany({
    skip: (page - 1) * limit,
    take: limit,
  });

  const total = await db.user.count();

  return NextResponse.json({
    users,
    pagination: { page, limit, total },
  });
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const parsed = CreateUserSchema.safeParse(body);

    if (!parsed.success) {
      return NextResponse.json(
        { errors: parsed.error.flatten().fieldErrors },
        { status: 400 },
      );
    }

    const user = await db.user.create({ data: parsed.data });
    return NextResponse.json(user, { status: 201 });
  } catch (error) {
    return NextResponse.json(
      { error: "Internal Server Error" },
      { status: 500 },
    );
  }
}
```

```ts
// app/api/users/route.test.ts
import { describe, it, expect, vi, beforeEach } from "vitest";
import { NextRequest } from "next/server";
import { GET, POST } from "./route";

// Mock the database
vi.mock("@/lib/db", () => ({
  db: {
    user: {
      findMany: vi.fn(),
      count: vi.fn(),
      create: vi.fn(),
    },
  },
}));

import { db } from "@/lib/db";

describe("GET /api/users", () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it("returns paginated users", async () => {
    const mockUsers = [
      { id: 1, name: "Alice", email: "alice@test.com" },
      { id: 2, name: "Bob", email: "bob@test.com" },
    ];

    vi.mocked(db.user.findMany).mockResolvedValue(mockUsers);
    vi.mocked(db.user.count).mockResolvedValue(25);

    const request = new NextRequest(
      "http://localhost/api/users?page=1&limit=10",
    );
    const response = await GET(request);
    const data = await response.json();

    expect(response.status).toBe(200);
    expect(data.users).toEqual(mockUsers);
    expect(data.pagination).toEqual({ page: 1, limit: 10, total: 25 });
    expect(db.user.findMany).toHaveBeenCalledWith({
      skip: 0,
      take: 10,
    });
  });

  it("handles page 2 correctly", async () => {
    vi.mocked(db.user.findMany).mockResolvedValue([]);
    vi.mocked(db.user.count).mockResolvedValue(25);

    const request = new NextRequest(
      "http://localhost/api/users?page=3&limit=5",
    );
    const response = await GET(request);
    const data = await response.json();

    expect(db.user.findMany).toHaveBeenCalledWith({
      skip: 10,
      take: 5,
    });
  });
});

describe("POST /api/users", () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it("creates a new user with valid data", async () => {
    const newUser = { id: 1, name: "Alice", email: "alice@test.com" };
    vi.mocked(db.user.create).mockResolvedValue(newUser);

    const request = new NextRequest("http://localhost/api/users", {
      method: "POST",
      body: JSON.stringify({ name: "Alice", email: "alice@test.com" }),
      headers: { "Content-Type": "application/json" },
    });

    const response = await POST(request);
    const data = await response.json();

    expect(response.status).toBe(201);
    expect(data).toEqual(newUser);
  });

  it("returns 400 for invalid data", async () => {
    const request = new NextRequest("http://localhost/api/users", {
      method: "POST",
      body: JSON.stringify({ name: "A", email: "not-email" }),
      headers: { "Content-Type": "application/json" },
    });

    const response = await POST(request);
    expect(response.status).toBe(400);

    const data = await response.json();
    expect(data.errors).toBeDefined();
  });

  it("returns 500 on database error", async () => {
    vi.mocked(db.user.create).mockRejectedValue(new Error("DB Error"));

    const request = new NextRequest("http://localhost/api/users", {
      method: "POST",
      body: JSON.stringify({ name: "Alice", email: "alice@test.com" }),
      headers: { "Content-Type": "application/json" },
    });

    const response = await POST(request);
    expect(response.status).toBe(500);
  });
});
```

---

## 2. Contract Testing with OpenAPI / Zod

### Schema-first Approach: Shared Types

```ts
// lib/contracts/user.ts
import { z } from "zod";

// Both frontend and backend use the same schema
export const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(2),
  email: z.string().email(),
  role: z.enum(["admin", "user"]),
  createdAt: z.string().datetime(),
});

export const CreateUserSchema = UserSchema.omit({
  id: true,
  createdAt: true,
});

export const UsersResponseSchema = z.object({
  users: z.array(UserSchema),
  pagination: z.object({
    page: z.number(),
    limit: z.number(),
    total: z.number(),
  }),
});

export type User = z.infer<typeof UserSchema>;
export type CreateUserInput = z.infer<typeof CreateUserSchema>;
export type UsersResponse = z.infer<typeof UsersResponseSchema>;
```

```ts
// Contract test: validate API responses against schema
// tests/contracts/users-api.contract.test.ts
import { describe, it, expect } from "vitest";
import { UsersResponseSchema, UserSchema } from "@/lib/contracts/user";

describe("Users API Contract", () => {
  it("GET /api/users should match UsersResponse schema", async () => {
    const response = await fetch("http://localhost:3000/api/users");
    const data = await response.json();

    // Validate the response matches the contract
    const result = UsersResponseSchema.safeParse(data);
    expect(result.success).toBe(true);

    if (!result.success) {
      console.error("Schema validation errors:", result.error.errors);
    }
  });

  it("POST /api/users should return a valid User", async () => {
    const response = await fetch("http://localhost:3000/api/users", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        name: "Test",
        email: "test@test.com",
        role: "user",
      }),
    });
    const data = await response.json();

    const result = UserSchema.safeParse(data);
    expect(result.success).toBe(true);
  });
});
```

> [!tip] Contract testing ensures frontend and backend agree
> If the backend changes the response shape, contract tests fail — catching breaking changes before they reach production.

---

## 3. Pact (Consumer-Driven Contracts)

```ts
// pact/userApi.pact.test.ts
import { PactV3, MatchersV3 } from "@pact-foundation/pact";
import { describe, it, expect } from "vitest";

const { like, eachLike, integer, string } = MatchersV3;

const provider = new PactV3({
  consumer: "Frontend",
  provider: "UserAPI",
  dir: "./pacts",
});

describe("Users API Pact", () => {
  it("returns a list of users", async () => {
    // Define the expected interaction
    provider
      .given("users exist")
      .uponReceiving("a request for users")
      .withRequest({
        method: "GET",
        path: "/api/users",
      })
      .willRespondWith({
        status: 200,
        headers: { "Content-Type": "application/json" },
        body: {
          users: eachLike({
            id: integer(1),
            name: string("Alice"),
            email: string("alice@test.com"),
          }),
          pagination: {
            page: integer(1),
            limit: integer(10),
            total: integer(1),
          },
        },
      });

    await provider.executeTest(async (mockServer) => {
      // Call YOUR fetch function against the mock server
      const response = await fetch(`${mockServer.url}/api/users`);
      const data = await response.json();

      expect(data.users).toBeDefined();
      expect(data.users[0]).toHaveProperty("name");
      expect(data.pagination.page).toBe(1);
    });
  });
});
```

> [!note] Consumer-Driven Contracts
> With Pact, the **frontend** (consumer) defines what it expects from the API. The generated pact file is then verified against the **backend** (provider). Both sides must agree on the contract.

---

## 4. Integration Testing with Test Database

```ts
// Using Testcontainers for a real PostgreSQL instance
// tests/integration/users.integration.test.ts
import { describe, it, expect, beforeAll, afterAll } from "vitest";
import {
  PostgreSqlContainer,
  StartedPostgreSqlContainer,
} from "@testcontainers/postgresql";
import { PrismaClient } from "@prisma/client";

let container: StartedPostgreSqlContainer;
let prisma: PrismaClient;

beforeAll(async () => {
  // Start a real PostgreSQL container
  container = await new PostgreSqlContainer().start();

  prisma = new PrismaClient({
    datasources: {
      db: { url: container.getConnectionUri() },
    },
  });

  // Run migrations
  // In real setup, use prisma migrate or seed scripts
  await prisma.$executeRaw`
    CREATE TABLE IF NOT EXISTS users (
      id SERIAL PRIMARY KEY,
      name VARCHAR(255) NOT NULL,
      email VARCHAR(255) UNIQUE NOT NULL
    )
  `;
}, 30_000); // 30s timeout for container startup

afterAll(async () => {
  await prisma.$disconnect();
  await container.stop();
});

describe("Users Integration Tests", () => {
  it("should create and retrieve a user", async () => {
    // Create
    const created = await prisma.user.create({
      data: { name: "Alice", email: "alice@test.com" },
    });

    expect(created.id).toBeDefined();

    // Retrieve
    const found = await prisma.user.findUnique({
      where: { id: created.id },
    });

    expect(found?.name).toBe("Alice");
    expect(found?.email).toBe("alice@test.com");
  });

  it("should enforce unique email", async () => {
    await prisma.user.create({
      data: { name: "Bob", email: "unique@test.com" },
    });

    await expect(
      prisma.user.create({
        data: { name: "Charlie", email: "unique@test.com" },
      }),
    ).rejects.toThrow();
  });
});
```

---

## 5. Testing Webhooks

```ts
// app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from "next/server";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: NextRequest) {
  const body = await request.text();
  const sig = request.headers.get("stripe-signature")!;

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!,
    );
  } catch (err) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  switch (event.type) {
    case "checkout.session.completed":
      // Process successful payment
      break;
    case "customer.subscription.deleted":
      // Handle cancellation
      break;
  }

  return NextResponse.json({ received: true });
}
```

```ts
// Testing webhook handler
import { describe, it, expect, vi } from "vitest";
import { NextRequest } from "next/server";
import { POST } from "./route";

// Mock Stripe
vi.mock("stripe", () => ({
  default: vi.fn(() => ({
    webhooks: {
      constructEvent: vi.fn(),
    },
  })),
}));

describe("Stripe Webhook", () => {
  it("returns 400 for invalid signature", async () => {
    const Stripe = (await import("stripe")).default;
    const mockStripe = new Stripe("fake");
    vi.mocked(mockStripe.webhooks.constructEvent).mockImplementation(() => {
      throw new Error("Invalid signature");
    });

    const request = new NextRequest("http://localhost/api/webhooks/stripe", {
      method: "POST",
      body: "{}",
      headers: {
        "stripe-signature": "invalid",
        "Content-Type": "application/json",
      },
    });

    const response = await POST(request);
    expect(response.status).toBe(400);
  });

  it("processes checkout.session.completed event", async () => {
    // Similar test with valid event...
  });
});
```

---

## 6. E2E API Testing with Playwright

```ts
// e2e/api.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Users API E2E", () => {
  test("GET /api/users returns users", async ({ request }) => {
    const response = await request.get("/api/users");

    expect(response.ok()).toBeTruthy();
    expect(response.status()).toBe(200);

    const data = await response.json();
    expect(data.users).toBeInstanceOf(Array);
    expect(data.pagination).toHaveProperty("total");
  });

  test("POST /api/users creates a user", async ({ request }) => {
    const response = await request.post("/api/users", {
      data: { name: "NewUser", email: "new@test.com" },
    });

    expect(response.status()).toBe(201);

    const user = await response.json();
    expect(user.name).toBe("NewUser");
    expect(user.id).toBeDefined();
  });

  test("POST /api/users validates input", async ({ request }) => {
    const response = await request.post("/api/users", {
      data: { name: "", email: "invalid" },
    });

    expect(response.status()).toBe(400);
    const body = await response.json();
    expect(body.errors).toBeDefined();
  });
});
```

---

## Key Takeaways

> [!tip] API Testing Strategy
>
> 1. **Unit test route handlers** with mocked DB — fast, isolated, covers validation
> 2. **Contract tests** ensure frontend and backend agree on the API shape
> 3. **Zod schemas** serve as both runtime validation and contract definition
> 4. **Pact** for consumer-driven contracts across separate services
> 5. **Testcontainers** for integration tests with real databases
> 6. **Playwright `request`** for E2E API testing against a running server
> 7. **Test webhooks** by mocking the signature verification
> 8. **Always test error cases** — 400, 404, 500, invalid input
