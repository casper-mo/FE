# GraphQL: Queries, Mutations, Fragments, Caching

## Overview

GraphQL is a query language for APIs that allows clients to request exactly the data they need. Unlike REST (multiple endpoints), GraphQL uses a single endpoint with a flexible query language.

> [!info] REST vs GraphQL
> **REST:** Multiple endpoints, server decides response shape, over/under-fetching common.
> **GraphQL:** Single endpoint, client decides response shape, precise data fetching.

---

## Queries

```graphql
# Simple query
query GetUser {
  user(id: "123") {
    id
    name
    email
    avatar
  }
}

# Nested query — get user with their orders
query GetUserWithOrders {
  user(id: "123") {
    id
    name
    orders {
      id
      total
      status
      items {
        name
        quantity
        price
      }
    }
  }
}

# Query with arguments and aliases
query GetTwoUsers {
  admin: user(id: "1") {
    ...UserFields
  }
  viewer: user(id: "2") {
    ...UserFields
  }
}
```

---

## Mutations

```graphql
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    id
    name
    email
    createdAt
  }
}

# Variables
{
  "input": {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepassword"
  }
}

mutation UpdateOrder($id: ID!, $status: OrderStatus!) {
  updateOrder(id: $id, status: $status) {
    id
    status
    updatedAt
  }
}
```

---

## Subscriptions (Real-Time)

```graphql
subscription OnNewMessage($channelId: ID!) {
  messageCreated(channelId: $channelId) {
    id
    text
    sender {
      id
      name
    }
    createdAt
  }
}
```

---

## Fragments for Reuse

Fragments extract common fields to avoid repetition.

```graphql
fragment UserFields on User {
  id
  name
  email
  avatar
  role
}

fragment OrderFields on Order {
  id
  total
  status
  createdAt
}

query GetDashboard {
  me {
    ...UserFields
    recentOrders {
      ...OrderFields
    }
  }
}

query GetUserProfile($id: ID!) {
  user(id: $id) {
    ...UserFields
    bio
    website
  }
}
```

---

## Variables and Directives

```graphql
query GetUsers($first: Int!, $includeEmail: Boolean!, $skipAvatar: Boolean!) {
  users(first: $first) {
    id
    name
    email @include(if: $includeEmail)
    avatar @skip(if: $skipAvatar)
  }
}
```

| Directive                     | Behavior                                |
| ----------------------------- | --------------------------------------- |
| `@include(if: Boolean)`       | Include field only if condition is true |
| `@skip(if: Boolean)`          | Skip field if condition is true         |
| `@deprecated(reason: String)` | Mark field as deprecated in schema      |

---

## Apollo Client

### Setup

```bash
npm install @apollo/client graphql
```

```typescript
// lib/apollo-client.ts
import { ApolloClient, InMemoryCache, HttpLink, from } from "@apollo/client";
import { onError } from "@apollo/client/link/error";

const httpLink = new HttpLink({
  uri: process.env.NEXT_PUBLIC_GRAPHQL_URL,
  headers: {
    "Content-Type": "application/json",
  },
});

const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message, locations, path }) => {
      console.error(`[GraphQL error]: Message: ${message}, Path: ${path}`);
    });
  }
  if (networkError) {
    console.error(`[Network error]: ${networkError}`);
  }
});

export const apolloClient = new ApolloClient({
  link: from([errorLink, httpLink]),
  cache: new InMemoryCache({
    typePolicies: {
      Query: {
        fields: {
          // Cursor-based pagination for users
          users: {
            keyArgs: ["filter"],
            merge(existing = { edges: [] }, incoming) {
              return {
                ...incoming,
                edges: [...existing.edges, ...incoming.edges],
              };
            },
          },
        },
      },
    },
  }),
  defaultOptions: {
    watchQuery: {
      fetchPolicy: "cache-and-network",
    },
  },
});
```

### Provider

```typescript
// app/providers.tsx
'use client';

import { ApolloProvider } from '@apollo/client';
import { apolloClient } from '@/lib/apollo-client';

export function Providers({ children }: { children: React.ReactNode }) {
  return <ApolloProvider client={apolloClient}>{children}</ApolloProvider>;
}
```

### `useQuery`

```typescript
import { gql, useQuery } from '@apollo/client';

const GET_USERS = gql`
  query GetUsers($limit: Int, $offset: Int) {
    users(limit: $limit, offset: $offset) {
      id
      name
      email
      avatar
    }
  }
`;

function UserList() {
  const { data, loading, error, fetchMore } = useQuery(GET_USERS, {
    variables: { limit: 10, offset: 0 },
  });

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <div>
      {data.users.map((user) => (
        <div key={user.id}>
          <p>{user.name} — {user.email}</p>
        </div>
      ))}
      <button onClick={() => fetchMore({ variables: { offset: data.users.length } })}>
        Load More
      </button>
    </div>
  );
}
```

### `useMutation`

```typescript
import { gql, useMutation } from '@apollo/client';

const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      id
      name
      email
    }
  }
`;

function CreateUserForm() {
  const [createUser, { loading, error }] = useMutation(CREATE_USER, {
    // Update cache after mutation
    update(cache, { data: { createUser } }) {
      cache.modify({
        fields: {
          users(existing = []) {
            const newRef = cache.writeFragment({
              data: createUser,
              fragment: gql`
                fragment NewUser on User {
                  id
                  name
                  email
                }
              `,
            });
            return [...existing, newRef];
          },
        },
      });
    },
    onCompleted: () => {
      console.log('User created');
    },
  });

  const handleSubmit = (data: { name: string; email: string }) => {
    createUser({ variables: { input: data } });
  };

  return (
    <form onSubmit={(e) => { e.preventDefault(); handleSubmit({ name: 'John', email: 'john@test.com' }); }}>
      <button type="submit" disabled={loading}>Create User</button>
      {error && <p className="text-red-500">{error.message}</p>}
    </form>
  );
}
```

### Cache Policies

| Policy              | Behavior                                                  |
| ------------------- | --------------------------------------------------------- |
| `cache-first`       | Read from cache first; fetch only if not cached (default) |
| `cache-and-network` | Return cached data immediately, then update from network  |
| `network-only`      | Always fetch from network, update cache                   |
| `cache-only`        | Only read from cache, never fetch                         |
| `no-cache`          | Always fetch, don't store in cache                        |

---

## urql — Lightweight Alternative

```bash
npm install urql graphql @urql/exchange-graphcache
```

```typescript
import { Client, cacheExchange, fetchExchange, Provider } from 'urql';

const client = new Client({
  url: process.env.NEXT_PUBLIC_GRAPHQL_URL!,
  exchanges: [cacheExchange, fetchExchange],
});

function App() {
  return (
    <Provider value={client}>
      <UserList />
    </Provider>
  );
}
```

```typescript
import { useQuery } from 'urql';

const UsersQuery = `
  query GetUsers($limit: Int) {
    users(limit: $limit) { id name email }
  }
`;

function UserList() {
  const [result] = useQuery({ query: UsersQuery, variables: { limit: 10 } });
  const { data, fetching, error } = result;

  if (fetching) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return data.users.map((u) => <p key={u.id}>{u.name}</p>);
}
```

---

## Schema-First vs Code-First

| Approach     | Description                                            | Tools                        |
| ------------ | ------------------------------------------------------ | ---------------------------- |
| Schema-first | Write `.graphql` schema files, generate resolvers      | Apollo Server, graphql-tools |
| Code-first   | Define schema in code, TypeScript types auto-generated | Nexus, Pothos, TypeGraphQL   |

```typescript
// Code-first example with Pothos
import SchemaBuilder from "@pothos/core";

const builder = new SchemaBuilder({});

builder.queryType({
  fields: (t) => ({
    user: t.field({
      type: UserType,
      args: { id: t.arg.id({ required: true }) },
      resolve: (_, { id }) => getUserById(id),
    }),
  }),
});
```

---

## N+1 Problem and DataLoader

> [!warning] The N+1 Problem
> When fetching a list of users with their orders, the resolver may fire one query for users, then one query _per user_ for orders = N+1 queries.

```typescript
// Solution: DataLoader batches multiple individual loads into one query
import DataLoader from "dataloader";

const orderLoader = new DataLoader(async (userIds: readonly string[]) => {
  const orders = await db.order.findMany({
    where: { userId: { in: [...userIds] } },
  });

  // Map orders back to each user ID
  const ordersByUser = new Map<string, Order[]>();
  orders.forEach((order) => {
    const existing = ordersByUser.get(order.userId) || [];
    ordersByUser.set(order.userId, [...existing, order]);
  });

  return userIds.map((id) => ordersByUser.get(id) || []);
});

// In resolver
const resolvers = {
  User: {
    orders: (user) => orderLoader.load(user.id), // Batched!
  },
};
```

---

## Key Takeaways

> [!abstract] Summary
>
> - GraphQL: single endpoint, client controls response shape
> - **Fragments** reduce duplication; **variables** parameterize queries
> - **Apollo Client**: full-featured (cache, devtools, subscriptions)
> - **urql**: lighter alternative with good cache exchange
> - Use `cache-and-network` for best UX (instant cache + fresh data)
> - **DataLoader** solves the N+1 problem by batching resolves
> - Code-first (Pothos, Nexus) gives type safety; schema-first gives explicit contracts
