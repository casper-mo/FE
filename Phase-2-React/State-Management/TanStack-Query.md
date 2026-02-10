# TanStack Query (React Query)

> Server state is fundamentally different from client state. TanStack Query manages the complexities of fetching, caching, synchronization, and stale data — so you don't have to.

---

## Server State vs Client State

| | Client State | Server State |
|---|---|---|
| **Owned by** | The browser / user | A remote server |
| **Persistence** | In-memory (lost on refresh) | Database (persisted) |
| **Staleness** | Always up-to-date | Can become stale immediately |
| **Shared** | Only this user / tab | Shared across all users |
| **Examples** | Theme, sidebar open, form input | User profile, posts, products |
| **Tool** | useState, Zustand, Context | TanStack Query, SWR |

> [!important] Don't manage server state with Redux/Zustand
> You end up manually handling loading, error, caching, refetching, deduplication, stale data, and pagination. TanStack Query does all of this automatically.

---

## Setup

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes
      gcTime: 1000 * 60 * 30,   // 30 minutes (garbage collection)
      retry: 3,
      refetchOnWindowFocus: true,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Router />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

---

## useQuery — Fetching Data

```tsx
import { useQuery } from '@tanstack/react-query';

type Post = { id: number; title: string; body: string };

function PostsList() {
  const {
    data,        // The fetched data (undefined until resolved)
    isLoading,   // First load, no cached data
    isFetching,  // Any fetch in progress (including background)
    isError,     // Fetch failed
    error,       // Error object
    isSuccess,   // Data is available
    refetch,     // Manual refetch function
  } = useQuery({
    queryKey: ['posts'],         // Cache key (unique identifier)
    queryFn: async () => {       // Fetch function
      const res = await fetch('/api/posts');
      if (!res.ok) throw new Error('Failed to fetch posts');
      return res.json() as Promise<Post[]>;
    },
  });

  if (isLoading) return <p>Loading...</p>;
  if (isError) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {data?.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### With Parameters

```tsx
function PostDetail({ postId }: { postId: number }) {
  const { data: post } = useQuery({
    queryKey: ['posts', postId],   // Key includes the parameter
    queryFn: () => fetchPost(postId),
    enabled: !!postId,             // Don't fetch if postId is falsy
  });

  return <h1>{post?.title}</h1>;
}
```

---

## Query Keys Best Practices

Query keys determine caching and automatic refetching.

```tsx
// ✅ Structured, hierarchical keys
['posts']                           // All posts
['posts', 'list', { page: 1 }]     // Paginated list
['posts', 5]                        // Single post by ID
['posts', 5, 'comments']            // Comments for post 5
['users', userId, 'profile']        // User profile

// ❌ Avoid flat, ambiguous keys
['data']
['fetch']
```

### Key Factory Pattern

```tsx
const postKeys = {
  all: ['posts'] as const,
  lists: () => [...postKeys.all, 'list'] as const,
  list: (filters: Filters) => [...postKeys.lists(), filters] as const,
  details: () => [...postKeys.all, 'detail'] as const,
  detail: (id: number) => [...postKeys.details(), id] as const,
};

// Usage
useQuery({ queryKey: postKeys.detail(5), queryFn: () => fetchPost(5) });

// Invalidate all posts (list + details)
queryClient.invalidateQueries({ queryKey: postKeys.all });

// Invalidate only lists
queryClient.invalidateQueries({ queryKey: postKeys.lists() });
```

---

## Stale Time vs GC Time

```
Request → Cache → staleTime expires → Background refetch → Cache updated
                                                              ↓
                                      gcTime expires → Cache garbage collected
```

| Setting | Default | Meaning |
|---|---|---|
| `staleTime` | 0 | How long data is considered "fresh" |
| `gcTime` | 5 min | How long unused cache persists in memory |

```tsx
// Data stays fresh for 5 minutes — no background refetch during this window
useQuery({
  queryKey: ['posts'],
  queryFn: fetchPosts,
  staleTime: 1000 * 60 * 5,
});

// Infinite stale time — data is never considered stale
useQuery({
  queryKey: ['config'],
  queryFn: fetchConfig,
  staleTime: Infinity,
});
```

---

## useMutation — Creating / Updating / Deleting

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

function CreatePost() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (newPost: { title: string; body: string }) => {
      const res = await fetch('/api/posts', {
        method: 'POST',
        body: JSON.stringify(newPost),
        headers: { 'Content-Type': 'application/json' },
      });
      return res.json() as Promise<Post>;
    },
    onSuccess: () => {
      // Invalidate and refetch the posts list
      queryClient.invalidateQueries({ queryKey: ['posts'] });
    },
    onError: (error) => {
      console.error('Failed to create post:', error);
    },
  });

  return (
    <button
      onClick={() =>
        mutation.mutate({ title: 'New Post', body: 'Hello world' })
      }
      disabled={mutation.isPending}
    >
      {mutation.isPending ? 'Creating...' : 'Create Post'}
    </button>
  );
}
```

### Optimistic Updates

Update the UI immediately before the server responds:

```tsx
const updatePostMutation = useMutation({
  mutationFn: updatePost,
  onMutate: async (updatedPost) => {
    // 1. Cancel outgoing refetches
    await queryClient.cancelQueries({ queryKey: ['posts', updatedPost.id] });

    // 2. Snapshot the previous value
    const previousPost = queryClient.getQueryData(['posts', updatedPost.id]);

    // 3. Optimistically update to the new value
    queryClient.setQueryData(['posts', updatedPost.id], updatedPost);

    // 4. Return context with the snapshot
    return { previousPost };
  },
  onError: (err, updatedPost, context) => {
    // 5. Rollback on error
    if (context?.previousPost) {
      queryClient.setQueryData(
        ['posts', updatedPost.id],
        context.previousPost
      );
    }
  },
  onSettled: () => {
    // 6. Always refetch to ensure consistency
    queryClient.invalidateQueries({ queryKey: ['posts'] });
  },
});
```

---

## Infinite Queries

For "load more" or infinite scroll patterns:

```tsx
import { useInfiniteQuery } from '@tanstack/react-query';

function InfinitePostList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['posts', 'infinite'],
    queryFn: async ({ pageParam }) => {
      const res = await fetch(`/api/posts?cursor=${pageParam}&limit=10`);
      return res.json() as Promise<{
        posts: Post[];
        nextCursor: string | null;
      }>;
    },
    initialPageParam: '',
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });

  return (
    <div>
      {data?.pages.map((page, i) => (
        <div key={i}>
          {page.posts.map((post) => (
            <PostCard key={post.id} post={post} />
          ))}
        </div>
      ))}

      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage
          ? 'Loading more...'
          : hasNextPage
          ? 'Load More'
          : 'No more posts'}
      </button>
    </div>
  );
}
```

---

## Prefetching

Load data before the user navigates to a page:

```tsx
// Prefetch on hover
function PostLink({ postId }: { postId: number }) {
  const queryClient = useQueryClient();

  const handleHover = () => {
    queryClient.prefetchQuery({
      queryKey: ['posts', postId],
      queryFn: () => fetchPost(postId),
      staleTime: 1000 * 60 * 5, // Only prefetch if data is older than 5 min
    });
  };

  return (
    <Link to={`/posts/${postId}`} onMouseEnter={handleHover}>
      View Post
    </Link>
  );
}
```

### SSR Hydration (Next.js)

```tsx
// app/posts/page.tsx (Next.js App Router)
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query';

export default async function PostsPage() {
  const queryClient = new QueryClient();

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  });

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <PostsList />
    </HydrationBoundary>
  );
}
```

---

## Full CRUD Example

```tsx
// api.ts
const API_BASE = '/api/posts';

export const postsApi = {
  getAll: async (): Promise<Post[]> => {
    const res = await fetch(API_BASE);
    return res.json();
  },

  getById: async (id: number): Promise<Post> => {
    const res = await fetch(`${API_BASE}/${id}`);
    return res.json();
  },

  create: async (post: CreatePost): Promise<Post> => {
    const res = await fetch(API_BASE, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(post),
    });
    return res.json();
  },

  update: async (post: Post): Promise<Post> => {
    const res = await fetch(`${API_BASE}/${post.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(post),
    });
    return res.json();
  },

  delete: async (id: number): Promise<void> => {
    await fetch(`${API_BASE}/${id}`, { method: 'DELETE' });
  },
};

// hooks/usePosts.ts
export function usePosts() {
  return useQuery({
    queryKey: postKeys.lists(),
    queryFn: postsApi.getAll,
  });
}

export function usePost(id: number) {
  return useQuery({
    queryKey: postKeys.detail(id),
    queryFn: () => postsApi.getById(id),
    enabled: !!id,
  });
}

export function useCreatePost() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: postsApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: postKeys.lists() });
    },
  });
}

export function useUpdatePost() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: postsApi.update,
    onSuccess: (data) => {
      queryClient.invalidateQueries({ queryKey: postKeys.detail(data.id) });
      queryClient.invalidateQueries({ queryKey: postKeys.lists() });
    },
  });
}

export function useDeletePost() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: postsApi.delete,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: postKeys.lists() });
    },
  });
}
```

---

## Key Takeaways

| Concept | Details |
|---|---|
| Query Key | Unique cache identifier — use structured, hierarchical keys |
| `staleTime` | How long data is "fresh" — prevents unnecessary refetches |
| `gcTime` | How long unused cache stays in memory |
| Invalidation | `queryClient.invalidateQueries()` triggers refetch |
| Optimistic updates | Update UI before server responds, rollback on error |
| Infinite queries | `useInfiniteQuery` for pagination / infinite scroll |
| Prefetching | `prefetchQuery` on hover/route change for instant navigation |
| SSR | `dehydrate` + `HydrationBoundary` for server-rendered data |

---

## Related Notes

- [[Redux-Toolkit]] — RTK Query is the Redux alternative
- [[URL-State]] — complementary: URL for navigation state, TanStack Query for server state
- [[Choosing-State-Solution]] — when to use TanStack Query
