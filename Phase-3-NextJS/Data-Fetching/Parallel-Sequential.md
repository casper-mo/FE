# Parallel and Sequential Data Fetching

## Overview

How you structure your data fetching has a direct impact on **page load performance**. Understanding when data fetching happens sequentially (waterfall) vs in parallel is critical for building fast Next.js applications.

> [!info] The Waterfall Problem
> Sequential (waterfall) fetching means each request waits for the previous one to complete. If you have 3 fetches taking 1s each, total time = 3s. With parallel fetching, total time ≈ 1s (the slowest one).

---

## Sequential: Waterfall Pattern

By default, nested components create a **waterfall** — each component waits for its parent to finish rendering (and fetching) before it starts.

### The Problem

```tsx
// app/dashboard/page.tsx
export default async function Dashboard() {
  // Fetch 1: 500ms
  const user = await getUser();

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      {/* UserPosts won't start fetching until getUser() completes */}
      <UserPosts userId={user.id} />
    </div>
  );
}

// This component creates a second waterfall step
async function UserPosts({ userId }: { userId: string }) {
  // Fetch 2: 800ms — starts AFTER getUser finishes
  const posts = await getPostsByUser(userId);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>
          {post.title}
          {/* Another waterfall step */}
          <PostComments postId={post.id} />
        </li>
      ))}
    </ul>
  );
}

async function PostComments({ postId }: { postId: string }) {
  // Fetch 3: 300ms — starts AFTER getPostsByUser finishes
  const comments = await getComments(postId);
  return <p>{comments.length} comments</p>;
}
```

```
Timeline (Sequential):
|-- getUser (500ms) --|-- getPostsByUser (800ms) --|-- getComments (300ms) --|
Total: 1600ms 😢
```

### When Sequential Is Appropriate

- When Fetch B **depends on the result** of Fetch A
- When you need to check auth before fetching data
- When the previous result determines what to fetch next

```tsx
// Sequential makes sense here — can't fetch orders without userId
export default async function OrdersPage() {
  const user = await authenticate(); // Must verify auth first
  const orders = await getOrders(user.id); // Depends on user.id

  return <OrderList orders={orders} />;
}
```

---

## Parallel: `Promise.all()`

When fetches are **independent**, run them in parallel:

### Basic Parallel Fetching

```tsx
// app/dashboard/page.tsx
export default async function Dashboard() {
  // All 3 fetches start simultaneously!
  const [user, posts, analytics] = await Promise.all([
    getUser(),        // 500ms
    getLatestPosts(), // 800ms
    getAnalytics(),   // 600ms
  ]);

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <section>
        <h2>Latest Posts</h2>
        <PostList posts={posts} />
      </section>
      <section>
        <h2>Analytics</h2>
        <AnalyticsChart data={analytics} />
      </section>
    </div>
  );
}
```

```
Timeline (Parallel):
|-- getUser (500ms)      --|
|-- getLatestPosts (800ms)    --|
|-- getAnalytics (600ms)    --|
Total: 800ms (slowest) 🚀
```

### `Promise.allSettled()` for Resilient Fetching

Use when you want partial results even if some fetches fail:

```tsx
export default async function Dashboard() {
  const results = await Promise.allSettled([
    getUser(),
    getNotifications(),
    getAnalytics(),
  ]);

  const user = results[0].status === "fulfilled" ? results[0].value : null;
  const notifications = results[1].status === "fulfilled" ? results[1].value : [];
  const analytics = results[2].status === "fulfilled" ? results[2].value : null;

  return (
    <div>
      {user ? <h1>Welcome, {user.name}</h1> : <h1>Welcome</h1>}

      {notifications.length > 0 && (
        <NotificationBar notifications={notifications} />
      )}

      {analytics ? (
        <AnalyticsChart data={analytics} />
      ) : (
        <p>Analytics unavailable</p>
      )}
    </div>
  );
}
```

> [!tip] `Promise.all` vs `Promise.allSettled`
> - **`Promise.all`** — rejects if ANY promise rejects (all or nothing)
> - **`Promise.allSettled`** — always resolves with results for all promises (partial success ok)

---

## Parallel Fetching with Suspense

The most powerful pattern: let **each component fetch its own data** and stream independently via Suspense.

```tsx
// app/dashboard/page.tsx
import { Suspense } from "react";

export default function Dashboard() {
  return (
    <div className="grid gap-6">
      <h1>Dashboard</h1>

      <div className="grid grid-cols-3 gap-4">
        <Suspense fallback={<CardSkeleton />}>
          <UserCard />
        </Suspense>

        <Suspense fallback={<CardSkeleton />}>
          <RevenueCard />
        </Suspense>

        <Suspense fallback={<CardSkeleton />}>
          <OrdersCard />
        </Suspense>
      </div>

      <Suspense fallback={<TableSkeleton />}>
        <RecentOrders />
      </Suspense>
    </div>
  );
}
```

```tsx
// Each component fetches independently and streams when ready
async function UserCard() {
  const user = await getUser(); // 500ms
  return <Card title="User" value={user.name} />;
}

async function RevenueCard() {
  const revenue = await getRevenue(); // 800ms
  return <Card title="Revenue" value={`$${revenue.total}`} />;
}

async function OrdersCard() {
  const orders = await getOrderCount(); // 300ms — appears first!
  return <Card title="Orders" value={orders.count} />;
}

async function RecentOrders() {
  const orders = await getRecentOrders(); // 1000ms
  return (
    <table>
      <tbody>
        {orders.map((order) => (
          <tr key={order.id}>
            <td>{order.id}</td>
            <td>${order.total}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

> [!tip] Suspense = Automatic Parallelism
> With Suspense, you don't need `Promise.all()`. Each component **automatically starts fetching in parallel** and streams its result to the page independently. Components appear as they resolve — the fastest one shows up first.

---

## Preloading Data

Start loading data before a component renders using the preload pattern:

```tsx
// lib/data.ts
import { cache } from "react";

export const getPost = cache(async (slug: string) => {
  const res = await fetch(`https://api.example.com/posts/${slug}`);
  return res.json();
});

// Preload function — starts the fetch without awaiting
export function preloadPost(slug: string) {
  void getPost(slug);
}
```

```tsx
// app/blog/[slug]/page.tsx
import { getPost, preloadPost } from "@/lib/data";
import { getComments, preloadComments } from "@/lib/comments";

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  // Start both fetches immediately (parallel preload)
  preloadPost(slug);
  preloadComments(slug);

  // Await results — data may already be ready
  const post = await getPost(slug);
  const comments = await getComments(slug);

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      <section>
        <h2>Comments ({comments.length})</h2>
        {comments.map((c: { id: string; text: string }) => (
          <p key={c.id}>{c.text}</p>
        ))}
      </section>
    </article>
  );
}
```

---

## Decision Guide

| Scenario                                              | Pattern                      |
| ----------------------------------------------------- | ---------------------------- |
| Fetches are independent, same component                | `Promise.all()`              |
| Fetches are independent, different components          | Suspense boundaries          |
| Fetch B depends on result of Fetch A                   | Sequential (waterfall)       |
| Some fetches may fail, need partial results            | `Promise.allSettled()`       |
| Want to start fetch early, consume later               | Preload pattern              |
| Mix of dependent + independent fetches                 | Hybrid (parallel where possible) |

### Hybrid Example

```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  // Step 1: Fetch product (needed for everything below)
  const product = await getProduct(id);

  // Step 2: Fetch independent data IN PARALLEL
  const [reviews, relatedProducts, inventory] = await Promise.all([
    getReviews(product.id),
    getRelatedProducts(product.categoryId),
    getInventory(product.sku),
  ]);

  return (
    <div>
      <ProductDetails product={product} inventory={inventory} />
      <ReviewSection reviews={reviews} />
      <RelatedProducts products={relatedProducts} />
    </div>
  );
}
```

---

## Key Takeaways

> [!summary]
> - **Sequential** (waterfall): each fetch waits for the previous — use only when there's a real dependency
> - **Parallel** with `Promise.all()`: all independent fetches start simultaneously — much faster
> - **Parallel** with Suspense: each component fetches and streams independently — best UX
> - `Promise.allSettled()` for graceful handling when some fetches may fail
> - **Preload pattern**: start fetches early using `cache()` + void call
> - Default component nesting creates waterfalls — be intentional about data fetching order
> - Audit your pages for unnecessary sequential fetches — the biggest performance wins come from parallelizing
