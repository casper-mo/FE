# URL State Management

> The URL is a state container. Anything that affects what the user sees — filters, pagination, search queries, selected tabs — belongs in the URL.

---

## Why URL State Matters

| Benefit | Explanation |
|---|---|
| **Shareable** | Copy the URL → Same view for another user |
| **Bookmarkable** | Save for later with exact state preserved |
| **Back/Forward** | Browser navigation "just works" |
| **Deep linking** | Link directly to a filtered/sorted view |
| **SSR-friendly** | Server can read URL params to pre-render |
| **Analytics** | Track which filters/pages users visit |

### What Belongs in the URL?

| ✅ URL State | ❌ UI State |
|---|---|
| Search query | Modal open/closed |
| Pagination (page, limit) | Hover effects |
| Sort column / direction | Loading spinners |
| Filter values | Form input (before submit) |
| Selected tab | Dropdown open state |
| View mode (grid/list) | Animation state |

---

## useSearchParams (React Router)

### Basic Usage

```tsx
import { useSearchParams } from 'react-router-dom';

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();

  // Read params
  const query = searchParams.get('q') || '';
  const page = Number(searchParams.get('page')) || 1;
  const sort = searchParams.get('sort') || 'newest';

  // Update a single param (preserving others)
  const setQuery = (q: string) => {
    setSearchParams((prev) => {
      prev.set('q', q);
      prev.set('page', '1'); // Reset to page 1 on new search
      return prev;
    });
  };

  // Update page
  const setPage = (p: number) => {
    setSearchParams((prev) => {
      prev.set('page', String(p));
      return prev;
    });
  };

  // Clear a param
  const clearSort = () => {
    setSearchParams((prev) => {
      prev.delete('sort');
      return prev;
    });
  };

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />

      <select
        value={sort}
        onChange={(e) => {
          setSearchParams((prev) => {
            prev.set('sort', e.target.value);
            return prev;
          });
        }}
      >
        <option value="newest">Newest</option>
        <option value="price-asc">Price: Low to High</option>
        <option value="price-desc">Price: High to Low</option>
      </select>

      {/* URL: /products?q=shoes&page=1&sort=newest */}
    </div>
  );
}
```

### Combining with TanStack Query

```tsx
function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();

  const query = searchParams.get('q') || '';
  const page = Number(searchParams.get('page')) || 1;
  const sort = searchParams.get('sort') || 'newest';

  // Query key reflects URL state → automatic refetch when URL changes
  const { data, isLoading } = useQuery({
    queryKey: ['products', { query, page, sort }],
    queryFn: () => fetchProducts({ query, page, sort }),
  });

  return (
    <div>
      <SearchInput value={query} onChange={setQuery} />
      <ProductGrid products={data?.items} />
      <Pagination page={page} total={data?.total} onChange={setPage} />
    </div>
  );
}
```

---

## useSearchParams (Next.js App Router)

```tsx
'use client';

import { useSearchParams, useRouter, usePathname } from 'next/navigation';

function Filters() {
  const searchParams = useSearchParams();
  const router = useRouter();
  const pathname = usePathname();

  const updateParam = (key: string, value: string) => {
    const params = new URLSearchParams(searchParams.toString());
    params.set(key, value);
    router.push(`${pathname}?${params.toString()}`);
  };

  const deleteParam = (key: string) => {
    const params = new URLSearchParams(searchParams.toString());
    params.delete(key);
    router.push(`${pathname}?${params.toString()}`);
  };

  const category = searchParams.get('category') || 'all';
  const sort = searchParams.get('sort') || 'name';

  return (
    <div>
      <select
        value={category}
        onChange={(e) => updateParam('category', e.target.value)}
      >
        <option value="all">All</option>
        <option value="electronics">Electronics</option>
        <option value="clothing">Clothing</option>
      </select>

      <select
        value={sort}
        onChange={(e) => updateParam('sort', e.target.value)}
      >
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>
    </div>
  );
}
```

> [!warning] Next.js `useSearchParams` is read-only
> You must use `useRouter().push()` or `useRouter().replace()` to update the URL. This is different from React Router's `setSearchParams`.

---

## nuqs — Type-Safe URL State

[`nuqs`](https://nuqs.47ng.com/) provides type-safe URL state management with automatic serialization / deserialization.

### Installation

```bash
npm install nuqs
```

### Basic Usage

```tsx
import { useQueryState, parseAsInteger, parseAsString } from 'nuqs';

function ProductList() {
  // Type-safe URL state with defaults and parsers
  const [query, setQuery] = useQueryState('q', parseAsString.withDefault(''));
  const [page, setPage] = useQueryState('page', parseAsInteger.withDefault(1));
  const [sort, setSort] = useQueryState('sort', parseAsString.withDefault('newest'));

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />

      <select value={sort} onChange={(e) => setSort(e.target.value)}>
        <option value="newest">Newest</option>
        <option value="price-asc">Price ↑</option>
        <option value="price-desc">Price ↓</option>
      </select>

      <button onClick={() => setPage(page + 1)}>Next Page</button>

      {/* URL: /products?q=shoes&page=2&sort=newest */}
    </div>
  );
}
```

### Available Parsers

```tsx
import {
  parseAsString,
  parseAsInteger,
  parseAsFloat,
  parseAsBoolean,
  parseAsStringEnum,
  parseAsArrayOf,
  parseAsJson,
  parseAsTimestamp,
  parseAsIsoDateTime,
} from 'nuqs';

// String enum
const [sort, setSort] = useQueryState(
  'sort',
  parseAsStringEnum(['newest', 'price-asc', 'price-desc']).withDefault('newest')
);

// Boolean
const [showGrid, setShowGrid] = useQueryState(
  'grid',
  parseAsBoolean.withDefault(true)
);

// Array
const [tags, setTags] = useQueryState(
  'tags',
  parseAsArrayOf(parseAsString, ',').withDefault([])
);
// URL: ?tags=react,typescript,nextjs

// JSON (for complex objects)
const [filters, setFilters] = useQueryState(
  'filters',
  parseAsJson<{ min: number; max: number }>().withDefault({ min: 0, max: 100 })
);
```

### Coordinated Updates (Batching)

```tsx
import { useQueryStates, parseAsInteger, parseAsString } from 'nuqs';

function Filters() {
  // Multiple params updated atomically
  const [params, setParams] = useQueryStates({
    q: parseAsString.withDefault(''),
    page: parseAsInteger.withDefault(1),
    sort: parseAsString.withDefault('newest'),
    category: parseAsString.withDefault('all'),
  });

  const handleSearch = (query: string) => {
    // Update multiple params in a single URL change
    setParams({
      q: query,
      page: 1, // Reset pagination
    });
  };

  const handleReset = () => {
    setParams({
      q: null,       // null removes the param from URL
      page: null,
      sort: null,
      category: null,
    });
  };

  return (
    <div>
      <input
        value={params.q}
        onChange={(e) => handleSearch(e.target.value)}
      />
      <button onClick={handleReset}>Reset Filters</button>
    </div>
  );
}
```

### Server-Side Access (Next.js)

```tsx
// app/products/page.tsx
import { searchParamsCache, parseAsInteger, parseAsString } from 'nuqs/server';

// Define the search params parser on the server
export const searchParamsParser = {
  q: parseAsString.withDefault(''),
  page: parseAsInteger.withDefault(1),
  sort: parseAsString.withDefault('newest'),
};

export default async function ProductsPage({
  searchParams,
}: {
  searchParams: Promise<Record<string, string | string[]>>;
}) {
  const { q, page, sort } = searchParamsCache.parse(await searchParams);

  const products = await fetchProducts({ q, page, sort });

  return <ProductList initialProducts={products} />;
}
```

---

## Encoding Complex State in URLs

### Array Values

```tsx
// Comma-separated
// URL: ?tags=react,typescript,nextjs
const tags = searchParams.get('tags')?.split(',') || [];

// Multiple values with same key
// URL: ?tag=react&tag=typescript&tag=nextjs
const tags = searchParams.getAll('tag');
```

### Object State (JSON)

```tsx
// Encode as JSON
const filters = { minPrice: 10, maxPrice: 100, inStock: true };
searchParams.set('filters', JSON.stringify(filters));
// URL: ?filters=%7B%22minPrice%22%3A10%2C%22maxPrice%22%3A100%2C%22inStock%22%3Atrue%7D

// Decode
const filters = JSON.parse(searchParams.get('filters') || '{}');
```

> [!warning] Keep URLs readable
> - Prefer flat params: `?minPrice=10&maxPrice=100&inStock=true`
> - Use JSON encoding only for truly complex structures
> - URL length limit is ~2000 characters in some browsers

---

## Debouncing URL Updates

For search inputs, debounce to avoid excessive URL changes:

```tsx
import { useDeferredValue } from 'react';

function SearchWithURL() {
  const [searchParams, setSearchParams] = useSearchParams();
  const [inputValue, setInputValue] = useState(searchParams.get('q') || '');
  const deferredQuery = useDeferredValue(inputValue);

  // Update URL only when deferred value changes
  useEffect(() => {
    setSearchParams((prev) => {
      if (deferredQuery) {
        prev.set('q', deferredQuery);
      } else {
        prev.delete('q');
      }
      return prev;
    });
  }, [deferredQuery, setSearchParams]);

  return (
    <input
      value={inputValue}
      onChange={(e) => setInputValue(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

---

## Pattern: Custom useURLState Hook

```tsx
function useURLState<T>(
  key: string,
  defaultValue: T,
  serialize: (value: T) => string = String,
  deserialize: (value: string) => T = (v) => v as T
) {
  const [searchParams, setSearchParams] = useSearchParams();

  const value = searchParams.has(key)
    ? deserialize(searchParams.get(key)!)
    : defaultValue;

  const setValue = (newValue: T | null) => {
    setSearchParams((prev) => {
      if (newValue === null || newValue === defaultValue) {
        prev.delete(key);
      } else {
        prev.set(key, serialize(newValue));
      }
      return prev;
    });
  };

  return [value, setValue] as const;
}

// Usage
const [page, setPage] = useURLState('page', 1, String, Number);
const [sort, setSort] = useURLState('sort', 'newest');
```

---

## Key Takeaways

| Concept | Details |
|---|---|
| URL as state | Filters, pagination, sort, search belong in the URL |
| `useSearchParams` | React Router: read + write; Next.js: read only |
| `nuqs` | Type-safe URL state with parsers and batching |
| Combine with TanStack Query | Query keys include URL params → auto-refetch |
| Debounce | Use `useDeferredValue` or debounce for text inputs |
| Keep it flat | Prefer flat params over JSON-encoded objects |
| SSR-friendly | Server can read URL params for initial render |

---

## Related Notes

- [[TanStack-Query]] — pairs perfectly with URL state
- [[Choosing-State-Solution]] — URL state in the bigger picture
