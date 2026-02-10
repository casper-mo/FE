# Design an Infinite Scroll Feed

## Requirements

Design an infinite scroll feed — like Twitter/X, Instagram, or Reddit — that loads content as the user scrolls down.

### Functional Requirements

```markdown
- Load initial batch of items on page load
- Automatically load more items as user scrolls near the bottom
- Show loading indicators while fetching
- Handle empty states and error states
- Maintain scroll position on navigation and return
- Pull-to-refresh on mobile
- Support different content types (text, images, video)
```

### Non-Functional Requirements

```markdown
- Smooth 60fps scrolling
- Handles 10,000+ items without lag
- Low memory footprint (virtualization)
- Works on mobile with touch scrolling
- API response < 200ms
- Accessible (keyboard navigation, screen readers)
```

---

## Architecture and Data Flow

```mermaid
graph TD
    subgraph Client
        A[Feed Component] --> B[Virtual List]
        A --> C[Intersection Observer]
        A --> D[React Query / Infinite Query]
        B --> E[Rendered Items ~20]
        C -->|Trigger| D
        D -->|Fetch| F[API Client]
    end

    subgraph Server
        F -->|GET /feed?cursor=X| G[API Server]
        G --> H[Feed Service]
        H --> I[(Database)]
        H --> J[(Cache - Redis)]
    end

    D -->|Cache| K[Query Cache]
```

---

## Cursor-Based vs Offset Pagination

### Offset Pagination

```
GET /api/posts?page=3&limit=20
```

| Pros                 | Cons                                  |
| -------------------- | ------------------------------------- |
| Simple to implement  | Inconsistent with real-time data      |
| Can jump to any page | Duplicates or skips if items change   |
| Easy total count     | Performance degrades on large offsets |

### Cursor-Based Pagination (Recommended)

```
GET /api/posts?cursor=abc123&limit=20
```

| Pros                           | Cons                           |
| ------------------------------ | ------------------------------ |
| Consistent with real-time data | Can't jump to arbitrary pages  |
| No duplicates or skips         | Slightly more complex          |
| O(1) performance               | Need a unique, sortable cursor |

> [!tip] Always use cursor-based pagination for infinite scroll
> Offset pagination breaks when items are added or removed in real-time.

### API Response Shape

```typescript
interface PaginatedResponse<T> {
  data: T[];
  nextCursor: string | null; // null means no more items
  hasMore: boolean;
}

// Example response
{
  "data": [
    { "id": "post_1", "title": "Hello", "createdAt": "2026-02-09T10:00:00Z" },
    { "id": "post_2", "title": "World", "createdAt": "2026-02-09T09:55:00Z" }
  ],
  "nextCursor": "eyJpZCI6InBvc3RfMiJ9", // Base64 encoded cursor
  "hasMore": true
}
```

---

## Implementing with React Query (TanStack Query)

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";

interface Post {
  id: string;
  title: string;
  content: string;
  author: string;
  createdAt: string;
}

async function fetchFeed(cursor?: string): Promise<PaginatedResponse<Post>> {
  const params = new URLSearchParams({ limit: "20" });
  if (cursor) params.set("cursor", cursor);

  const res = await fetch(`/api/feed?${params}`);
  if (!res.ok) throw new Error("Failed to fetch feed");
  return res.json();
}

function useFeed() {
  return useInfiniteQuery({
    queryKey: ["feed"],
    queryFn: ({ pageParam }) => fetchFeed(pageParam),
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
    initialPageParam: undefined as string | undefined,
    staleTime: 1000 * 60, // 1 minute
  });
}
```

---

## Virtualization with TanStack Virtual

Virtualization renders only visible items, keeping the DOM small even with thousands of items.

```mermaid
graph LR
    subgraph DOM - Only Visible Items
        A["Item 47"]
        B["Item 48"]
        C["Item 49"]
        D["Item 50"]
        E["Item 51"]
    end

    subgraph Virtual - All Items in Memory
        F["Items 1-46 (not rendered)"]
        G["Items 47-51 (rendered)"]
        H["Items 52-500 (not rendered)"]
    end
```

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";
import { useRef, useCallback } from "react";

function VirtualFeed() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage, status } =
    useFeed();
  const parentRef = useRef<HTMLDivElement>(null);

  const allItems = data?.pages.flatMap((page) => page.data) ?? [];

  const virtualizer = useVirtualizer({
    count: hasNextPage ? allItems.length + 1 : allItems.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 120, // Estimated item height in px
    overscan: 5, // Render 5 extra items above/below viewport
  });

  const virtualItems = virtualizer.getVirtualItems();

  // Fetch more when last item is visible
  const lastItem = virtualItems[virtualItems.length - 1];
  if (
    lastItem &&
    lastItem.index >= allItems.length - 1 &&
    hasNextPage &&
    !isFetchingNextPage
  ) {
    fetchNextPage();
  }

  if (status === "pending") return <FeedSkeleton />;
  if (status === "error") return <FeedError onRetry={() => {}} />;

  return (
    <div ref={parentRef} className="h-screen overflow-auto">
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: "100%",
          position: "relative",
        }}
      >
        {virtualItems.map((virtualItem) => {
          const isLoader = virtualItem.index >= allItems.length;
          const post = allItems[virtualItem.index];

          return (
            <div
              key={virtualItem.key}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                transform: `translateY(${virtualItem.start}px)`,
              }}
              ref={virtualizer.measureElement}
              data-index={virtualItem.index}
            >
              {isLoader ? <LoadingSpinner /> : <FeedItem post={post} />}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Intersection Observer for Trigger

An alternative to virtualization calculations — use Intersection Observer to detect when to load more:

```tsx
function useIntersectionTrigger(onIntersect: () => void, enabled: boolean) {
  const triggerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!enabled || !triggerRef.current) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          onIntersect();
        }
      },
      { rootMargin: "200px" }, // Trigger 200px before visible
    );

    observer.observe(triggerRef.current);
    return () => observer.disconnect();
  }, [onIntersect, enabled]);

  return triggerRef;
}

// Usage in feed component
function Feed() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useFeed();

  const loadMoreRef = useIntersectionTrigger(
    () => fetchNextPage(),
    hasNextPage && !isFetchingNextPage,
  );

  return (
    <div>
      {data?.pages.flatMap((page) =>
        page.data.map((post) => <FeedItem key={post.id} post={post} />),
      )}
      <div ref={loadMoreRef}>{isFetchingNextPage && <LoadingSpinner />}</div>
    </div>
  );
}
```

> [!tip] Use `rootMargin: '200px'` for early trigger
> This starts loading before the user reaches the bottom, creating a seamless experience.

---

## Maintaining Scroll Position

### On Route Navigation

When users click into a post and press back, they should return to their scroll position:

```tsx
import { useLayoutEffect, useRef } from "react";

function useScrollRestoration(key: string) {
  const scrollRef = useRef<HTMLDivElement>(null);

  // Save position on unmount
  useEffect(() => {
    const el = scrollRef.current;
    return () => {
      if (el) {
        sessionStorage.setItem(`scroll_${key}`, String(el.scrollTop));
      }
    };
  }, [key]);

  // Restore position on mount
  useLayoutEffect(() => {
    const saved = sessionStorage.getItem(`scroll_${key}`);
    if (saved && scrollRef.current) {
      scrollRef.current.scrollTop = Number(saved);
    }
  }, [key]);

  return scrollRef;
}
```

---

## Pull-to-Refresh

```tsx
function usePullToRefresh(onRefresh: () => Promise<void>) {
  const [isRefreshing, setIsRefreshing] = useState(false);
  const startY = useRef(0);
  const pullDistance = useRef(0);

  const handleTouchStart = useCallback((e: TouchEvent) => {
    if (window.scrollY === 0) {
      startY.current = e.touches[0].clientY;
    }
  }, []);

  const handleTouchMove = useCallback((e: TouchEvent) => {
    if (startY.current === 0) return;
    pullDistance.current = e.touches[0].clientY - startY.current;
  }, []);

  const handleTouchEnd = useCallback(async () => {
    if (pullDistance.current > 80) {
      // 80px threshold
      setIsRefreshing(true);
      await onRefresh();
      setIsRefreshing(false);
    }
    startY.current = 0;
    pullDistance.current = 0;
  }, [onRefresh]);

  // Register event listeners...

  return { isRefreshing };
}
```

---

## Skeleton Loading States

```tsx
function FeedSkeleton() {
  return (
    <div className="space-y-4 p-4">
      {Array.from({ length: 5 }).map((_, i) => (
        <div key={i} className="animate-pulse">
          <div className="flex items-center gap-3 mb-3">
            <div className="w-10 h-10 bg-gray-200 rounded-full" />
            <div className="space-y-1">
              <div className="h-4 w-24 bg-gray-200 rounded" />
              <div className="h-3 w-16 bg-gray-200 rounded" />
            </div>
          </div>
          <div className="space-y-2">
            <div className="h-4 w-full bg-gray-200 rounded" />
            <div className="h-4 w-3/4 bg-gray-200 rounded" />
          </div>
          <div className="h-48 w-full bg-gray-200 rounded-lg mt-3" />
        </div>
      ))}
    </div>
  );
}
```

> [!warning] Match skeleton shape to real content
> Skeletons should closely resemble the actual layout to prevent layout shift when content loads.

---

## Component Breakdown

```mermaid
graph TD
    A[FeedPage] --> B[FeedHeader]
    A --> C[FeedList]
    A --> D[PullToRefresh]
    C --> E[VirtualList]
    E --> F[FeedItem]
    F --> G[AuthorAvatar]
    F --> H[PostContent]
    F --> I[MediaAttachment]
    F --> J[ActionBar]
    E --> K[LoadingTrigger]
    E --> L[FeedSkeleton]
    E --> M[EmptyState]
    E --> N[ErrorState]
```

---

## Key Takeaways

> [!tip] Infinite scroll design principles
>
> 1. **Cursor-based pagination** — consistent, no duplicates
> 2. **Virtualize large lists** — TanStack Virtual for 60fps scrolling
> 3. **Intersection Observer** — prefetch before the user reaches bottom
> 4. **Skeleton loading** — match the shape of real content
> 5. **Scroll restoration** — preserve position on back navigation
> 6. **Error boundaries** — graceful degradation on failures
> 7. **Pull-to-refresh** — mobile-first interaction pattern

---

## Further Reading

- [[Design-Search-Autocomplete]] — Feed with search and filters
- [[Design-Dashboard]] — Data-heavy scrollable layouts
- [[Design-Notification-System]] — Real-time updates in the feed
