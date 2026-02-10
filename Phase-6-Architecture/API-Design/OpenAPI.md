# OpenAPI / Swagger: Specification and Code Generation

## What is OpenAPI?

OpenAPI (formerly Swagger) is a **specification for describing REST APIs** in a machine-readable format (YAML or JSON). It defines endpoints, parameters, request/response bodies, authentication, and more.

> [!info] OpenAPI vs Swagger
> **OpenAPI** is the specification (currently v3.1). **Swagger** is a set of tools (Swagger UI, Swagger Editor) that work with OpenAPI specs. The terms are often used interchangeably.

---

## Why Use OpenAPI?

| Benefit             | Description                                                   |
| ------------------- | ------------------------------------------------------------- |
| **Documentation**   | Auto-generate interactive API docs                            |
| **Code generation** | Generate typed API clients, server stubs                      |
| **Validation**      | Validate requests/responses against the spec                  |
| **Consistency**     | Single source of truth for API contracts                      |
| **Collaboration**   | Frontend and backend agree on contracts before implementation |

---

## Writing an OpenAPI Spec

```yaml
# openapi.yaml
openapi: 3.1.0
info:
  title: My App API
  version: 1.0.0
  description: REST API for My App
  contact:
    name: API Support
    email: api@example.com

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: http://localhost:3000/api/v1
    description: Development

paths:
  /users:
    get:
      summary: List users
      operationId: listUsers
      tags: [Users]
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: role
          in: query
          schema:
            $ref: "#/components/schemas/UserRole"
      responses:
        "200":
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/User"
                  meta:
                    $ref: "#/components/schemas/PaginationMeta"
        "401":
          $ref: "#/components/responses/Unauthorized"

    post:
      summary: Create a user
      operationId: createUser
      tags: [Users]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUserInput"
      responses:
        "201":
          description: User created
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        "400":
          $ref: "#/components/responses/ValidationError"
        "401":
          $ref: "#/components/responses/Unauthorized"

  /users/{id}:
    get:
      summary: Get user by ID
      operationId: getUserById
      tags: [Users]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        "200":
          description: Successful response
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
        "404":
          $ref: "#/components/responses/NotFound"

    patch:
      summary: Update user
      operationId: updateUser
      tags: [Users]
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/UpdateUserInput"
      responses:
        "200":
          description: User updated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"

    delete:
      summary: Delete user
      operationId: deleteUser
      tags: [Users]
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        "204":
          description: User deleted

components:
  schemas:
    User:
      type: object
      required: [id, name, email, role, createdAt]
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          example: John Doe
        email:
          type: string
          format: email
        avatar:
          type: string
          format: uri
          nullable: true
        role:
          $ref: "#/components/schemas/UserRole"
        createdAt:
          type: string
          format: date-time

    UserRole:
      type: string
      enum: [admin, user, viewer]

    CreateUserInput:
      type: object
      required: [name, email, password]
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        email:
          type: string
          format: email
        password:
          type: string
          minLength: 8

    UpdateUserInput:
      type: object
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        avatar:
          type: string
          format: uri

    PaginationMeta:
      type: object
      properties:
        page:
          type: integer
        limit:
          type: integer
        total:
          type: integer
        totalPages:
          type: integer

    Error:
      type: object
      properties:
        type:
          type: string
        title:
          type: string
        status:
          type: integer
        detail:
          type: string

  responses:
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/Error"
    ValidationError:
      description: Validation failed
      content:
        application/json:
          schema:
            allOf:
              - $ref: "#/components/schemas/Error"
              - type: object
                properties:
                  errors:
                    type: array
                    items:
                      type: object
                      properties:
                        field:
                          type: string
                        message:
                          type: string

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

---

## Tools

### Swagger UI — Interactive Documentation

```bash
npm install swagger-ui-react
```

```typescript
// app/docs/page.tsx
'use client';

import SwaggerUI from 'swagger-ui-react';
import 'swagger-ui-react/swagger-ui.css';

export default function ApiDocs() {
  return <SwaggerUI url="/openapi.yaml" />;
}
```

### Swagger Editor

Use the [online editor](https://editor.swagger.io/) or run locally:

```bash
docker run -p 8080:8080 swaggerapi/swagger-editor
```

### Redoc — Alternative Documentation

```bash
npm install redoc
```

---

## Code Generation: `openapi-typescript`

Generate TypeScript types from an OpenAPI spec:

```bash
npm install -D openapi-typescript
npx openapi-typescript openapi.yaml -o src/types/api.ts
```

### Generated Types

```typescript
// src/types/api.ts (auto-generated)
export interface paths {
  "/users": {
    get: {
      parameters: {
        query: {
          page?: number;
          limit?: number;
          role?: components["schemas"]["UserRole"];
        };
      };
      responses: {
        200: {
          content: {
            "application/json": {
              data: components["schemas"]["User"][];
              meta: components["schemas"]["PaginationMeta"];
            };
          };
        };
      };
    };
    post: {
      requestBody: {
        content: {
          "application/json": components["schemas"]["CreateUserInput"];
        };
      };
      responses: {
        201: {
          content: {
            "application/json": components["schemas"]["User"];
          };
        };
      };
    };
  };
  // ... more paths
}

export interface components {
  schemas: {
    User: {
      id: string;
      name: string;
      email: string;
      avatar: string | null;
      role: "admin" | "user" | "viewer";
      createdAt: string;
    };
    CreateUserInput: {
      name: string;
      email: string;
      password: string;
    };
    // ... more schemas
  };
}
```

### Using with `openapi-fetch`

```bash
npm install openapi-fetch
```

```typescript
// lib/api.ts
import createClient from "openapi-fetch";
import type { paths } from "@/types/api";

export const api = createClient<paths>({
  baseUrl: process.env.NEXT_PUBLIC_API_URL,
});

// Type-safe API calls
const { data, error } = await api.GET("/users", {
  params: {
    query: { page: 1, limit: 20, role: "admin" },
  },
});
// data is typed as { data: User[], meta: PaginationMeta }

const { data: newUser } = await api.POST("/users", {
  body: {
    name: "John Doe",
    email: "john@example.com",
    password: "securepassword",
  },
});
// newUser is typed as User
```

---

## Code Generation: Orval

Orval generates fully typed API clients with React Query hooks.

```bash
npm install -D orval
```

```typescript
// orval.config.ts
import { defineConfig } from "orval";

export default defineConfig({
  myApi: {
    input: "./openapi.yaml",
    output: {
      mode: "tags-split",
      target: "src/api/generated",
      schemas: "src/api/models",
      client: "react-query",
      override: {
        mutator: {
          path: "./src/lib/api-client.ts",
          name: "customFetch",
        },
        query: {
          useQuery: true,
          useMutation: true,
        },
      },
    },
  },
});
```

```bash
npx orval
```

### Generated Hooks

```typescript
// Auto-generated by Orval — do not edit!
// src/api/generated/users.ts

export function useListUsers(params?: ListUsersParams) {
  return useQuery({
    queryKey: ["users", params],
    queryFn: () =>
      customFetch<ListUsersResponse>({ url: "/users", method: "GET", params }),
  });
}

export function useCreateUser() {
  return useMutation({
    mutationFn: (data: CreateUserInput) =>
      customFetch<User>({ url: "/users", method: "POST", data }),
  });
}

export function useGetUserById(id: string) {
  return useQuery({
    queryKey: ["users", id],
    queryFn: () => customFetch<User>({ url: `/users/${id}`, method: "GET" }),
    enabled: !!id,
  });
}
```

### Using in Components

```typescript
'use client';

import { useListUsers, useCreateUser } from '@/api/generated/users';

function UserList() {
  const { data, isLoading } = useListUsers({ page: 1, limit: 20 });
  const createUser = useCreateUser();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {data?.data.map((user) => <p key={user.id}>{user.name}</p>)}
      <button onClick={() => createUser.mutate({ name: 'Jane', email: 'jane@test.com', password: 'pass1234' })}>
        Add User
      </button>
    </div>
  );
}
```

---

## Workflow: API-First Development

```
1. Write OpenAPI spec (openapi.yaml)
         ↓
2. Review spec with frontend + backend teams
         ↓
3. Generate types and client (openapi-typescript / Orval)
         ↓
4. Frontend builds UI using generated types (mock data)
   Backend implements endpoints matching the spec
         ↓
5. Integrate — everything is type-safe and matches
         ↓
6. Run spec validation in CI to ensure conformance
```

---

## Key Takeaways

> [!abstract] Summary
>
> - OpenAPI = machine-readable API description (YAML/JSON)
> - Use **Swagger UI** or **Redoc** for interactive documentation
> - **`openapi-typescript`** generates types; **`openapi-fetch`** provides type-safe HTTP calls
> - **Orval** generates full API clients with React Query hooks
> - **API-first development**: write the spec first, then generate code
> - Validate requests/responses against the spec in CI
> - Single source of truth eliminates type mismatches between frontend and backend
