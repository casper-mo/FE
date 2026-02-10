# Design a Search with Autocomplete and Filters

## Requirements

Design a search experience with instant autocomplete suggestions, faceted filters, keyboard navigation, and recent searches — like Amazon, Airbnb, or GitHub.

### Functional Requirements

```markdown
- Search input with autocomplete suggestions
- Debounced API calls as user types
- Highlight matched text in suggestions
- Recent searches (persisted)
- Keyboard navigation (arrow keys, enter, escape)
- Filter sidebar with multiple facets
- URL-driven filter state (shareable, bookmarkable)
- Search result count and sort options
- Empty state and no-results state
```

### Non-Functional Requirements

```markdown
- Autocomplete response < 200ms
- Search results < 500ms
- Works offline for recent searches
- Accessible: ARIA combobox pattern
- Mobile-responsive filter drawer
```

---

## Architecture and Component Breakdown

```mermaid
graph TD
    subgraph Search Page
        A[SearchPage] --> B[SearchBar]
        A --> C[FilterSidebar]
        A --> D[SearchResults]
        A --> E[SortDropdown]
        B --> F[AutocompleteDropdown]
        F --> G[SuggestionItem]
        F --> H[RecentSearches]
        C --> I[FilterGroup]
        I --> J[CheckboxFilter]
        I --> K[RangeFilter]
        I --> L[RatingFilter]
        D --> M[ResultCard]
        D --> N[Pagination / InfiniteScroll]
    end

    subgraph Data Layer
        O[useSearch Hook] --> P[React Query]
        P --> Q[Search API]
        R[URL State] --> O
        S[localStorage] --> H
    end
```

---

## Debounced Search Input

```tsx
import { useState, useDeferredValue, useCallback } from "react";

function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

function SearchBar({ onSearch }: { onSearch: (query: string) => void }) {
  const [inputValue, setInputValue] = useState("");
  const debouncedQuery = useDebounce(inputValue, 300);
  const [showSuggestions, setShowSuggestions] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1);

  // Fetch suggestions based on debounced input
  const { data: suggestions } = useQuery({
    queryKey: ["autocomplete", debouncedQuery],
    queryFn: () => fetchSuggestions(debouncedQuery),
    enabled: debouncedQuery.length >= 2,
    staleTime: 1000 * 60 * 5, // Cache for 5 minutes
  });

  const handleSubmit = (query: string) => {
    setShowSuggestions(false);
    saveRecentSearch(query);
    onSearch(query);
  };

  return (
    <div className="relative" role="combobox" aria-expanded={showSuggestions}>
      <input
        type="search"
        value={inputValue}
        onChange={(e) => {
          setInputValue(e.target.value);
          setShowSuggestions(true);
          setActiveIndex(-1);
        }}
        onFocus={() => setShowSuggestions(true)}
        onKeyDown={(e) =>
          handleKeyDown(
            e,
            suggestions,
            activeIndex,
            setActiveIndex,
            handleSubmit,
          )
        }
        placeholder="Search products..."
        className="w-full px-4 py-3 border rounded-xl text-lg 
                   focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        role="searchbox"
        aria-autocomplete="list"
        aria-controls="suggestion-list"
        aria-activedescendant={
          activeIndex >= 0 ? `suggestion-${activeIndex}` : undefined
        }
      />

      {showSuggestions && (
        <AutocompleteDropdown
          query={inputValue}
          suggestions={suggestions ?? []}
          activeIndex={activeIndex}
          onSelect={handleSubmit}
          onClose={() => setShowSuggestions(false)}
        />
      )}
    </div>
  );
}
```

> [!tip] 300ms debounce is the sweet spot
> Less than 200ms causes too many API calls. More than 500ms feels sluggish. 300ms balances responsiveness and efficiency.

---

## API Design for Search

```typescript
// Request
interface SearchRequest {
  query: string;
  filters: {
    category?: string[];
    priceMin?: number;
    priceMax?: number;
    rating?: number;
    brand?: string[];
    inStock?: boolean;
  };
  sort: "relevance" | "price_asc" | "price_desc" | "rating" | "newest";
  cursor?: string;
  limit: number;
}

// Response
interface SearchResponse {
  results: SearchResult[];
  total: number;
  facets: {
    categories: FacetBucket[];
    brands: FacetBucket[];
    priceRanges: FacetBucket[];
    ratings: FacetBucket[];
  };
  nextCursor: string | null;
  queryTime: number; // ms
}

interface FacetBucket {
  value: string;
  label: string;
  count: number;
}

// Autocomplete endpoint (separate, faster)
interface AutocompleteResponse {
  suggestions: {
    text: string;
    type: "product" | "category" | "brand";
    highlight: string; // HTML with <mark> tags
  }[];
}
```

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as Search API
    participant ES as Elasticsearch

    U->>FE: Types "wire"
    Note over FE: Debounce 300ms
    FE->>API: GET /autocomplete?q=wire
    API->>ES: Prefix query
    ES-->>API: Suggestions
    API-->>FE: [{text: "wireless headphones"}, ...]
    FE-->>U: Show dropdown

    U->>FE: Selects "wireless headphones"
    FE->>API: GET /search?q=wireless+headphones&filters=...
    API->>ES: Full-text search + aggregations
    ES-->>API: Results + facets
    API-->>FE: {results, facets, total}
    FE-->>U: Show results + filter sidebar
```

---

## Highlighting Matched Text

```tsx
function HighlightMatch({ text, query }: { text: string; query: string }) {
  if (!query.trim()) return <span>{text}</span>;

  const regex = new RegExp(`(${escapeRegex(query)})`, "gi");
  const parts = text.split(regex);

  return (
    <span>
      {parts.map((part, i) =>
        regex.test(part) ? (
          <mark
            key={i}
            className="bg-yellow-200 text-inherit rounded-sm px-0.5"
          >
            {part}
          </mark>
        ) : (
          <span key={i}>{part}</span>
        ),
      )}
    </span>
  );
}

function escapeRegex(string: string): string {
  return string.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}

// Usage
<HighlightMatch text="Wireless Bluetooth Headphones" query="wire" />;
// Renders: <mark>Wire</mark>less Bluetooth Headphones
```

---

## Recent Searches

```tsx
const RECENT_SEARCHES_KEY = "recent_searches";
const MAX_RECENT = 10;

function getRecentSearches(): string[] {
  const saved = localStorage.getItem(RECENT_SEARCHES_KEY);
  return saved ? JSON.parse(saved) : [];
}

function saveRecentSearch(query: string) {
  const recent = getRecentSearches().filter((q) => q !== query);
  const updated = [query, ...recent].slice(0, MAX_RECENT);
  localStorage.setItem(RECENT_SEARCHES_KEY, JSON.stringify(updated));
}

function clearRecentSearches() {
  localStorage.removeItem(RECENT_SEARCHES_KEY);
}

function RecentSearchesList({
  onSelect,
}: {
  onSelect: (query: string) => void;
}) {
  const recent = getRecentSearches();

  if (recent.length === 0) return null;

  return (
    <div>
      <div className="flex justify-between items-center px-4 py-2">
        <span className="text-sm font-medium text-gray-500">Recent</span>
        <button
          onClick={clearRecentSearches}
          className="text-xs text-blue-600 hover:underline"
        >
          Clear all
        </button>
      </div>
      <ul role="listbox">
        {recent.map((query, i) => (
          <li key={i}>
            <button
              onClick={() => onSelect(query)}
              className="w-full text-left px-4 py-2 hover:bg-gray-50 
                         flex items-center gap-2"
            >
              <ClockIcon className="w-4 h-4 text-gray-400" />
              <span>{query}</span>
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Keyboard Navigation

```tsx
function handleKeyDown(
  e: React.KeyboardEvent,
  suggestions: Suggestion[],
  activeIndex: number,
  setActiveIndex: (i: number) => void,
  onSelect: (query: string) => void,
) {
  switch (e.key) {
    case "ArrowDown":
      e.preventDefault();
      setActiveIndex(Math.min(activeIndex + 1, suggestions.length - 1));
      break;

    case "ArrowUp":
      e.preventDefault();
      setActiveIndex(Math.max(activeIndex - 1, -1));
      break;

    case "Enter":
      e.preventDefault();
      if (activeIndex >= 0 && suggestions[activeIndex]) {
        onSelect(suggestions[activeIndex].text);
      } else {
        onSelect((e.target as HTMLInputElement).value);
      }
      break;

    case "Escape":
      (e.target as HTMLInputElement).blur();
      break;
  }
}
```

> [!note] ARIA Combobox Pattern
> The search input should follow the [WAI-ARIA Combobox](https://www.w3.org/WAI/ARIA/apd/patterns/combobox/) pattern:
>
> - `role="combobox"` on the container
> - `role="searchbox"` on the input
> - `role="listbox"` on the suggestion list
> - `role="option"` on each suggestion
> - `aria-activedescendant` pointing to the highlighted option
> - `aria-expanded` indicating dropdown visibility

---

## Filter Sidebar with URL State

```tsx
import { useSearchParams, useRouter, usePathname } from "next/navigation";

function useSearchFilters() {
  const searchParams = useSearchParams();
  const router = useRouter();
  const pathname = usePathname();

  const filters = {
    query: searchParams.get("q") ?? "",
    categories: searchParams.getAll("category"),
    brands: searchParams.getAll("brand"),
    priceMin: searchParams.get("priceMin")
      ? Number(searchParams.get("priceMin"))
      : undefined,
    priceMax: searchParams.get("priceMax")
      ? Number(searchParams.get("priceMax"))
      : undefined,
    rating: searchParams.get("rating")
      ? Number(searchParams.get("rating"))
      : undefined,
    sort: (searchParams.get("sort") ?? "relevance") as SearchSort,
  };

  const setFilter = (key: string, value: string | string[] | null) => {
    const params = new URLSearchParams(searchParams);

    if (value === null) {
      params.delete(key);
    } else if (Array.isArray(value)) {
      params.delete(key);
      value.forEach((v) => params.append(key, v));
    } else {
      params.set(key, value);
    }

    // Reset cursor when filters change
    params.delete("cursor");
    router.push(`${pathname}?${params.toString()}`);
  };

  return { filters, setFilter };
}
```

### Filter Sidebar UI

```tsx
function FilterSidebar({ facets }: { facets: SearchFacets }) {
  const { filters, setFilter } = useSearchFilters();

  return (
    <aside className="w-64 space-y-6" aria-label="Search filters">
      {/* Categories */}
      <FilterGroup title="Category">
        {facets.categories.map((bucket) => (
          <label key={bucket.value} className="flex items-center gap-2 py-1">
            <input
              type="checkbox"
              checked={filters.categories.includes(bucket.value)}
              onChange={(e) => {
                const newCats = e.target.checked
                  ? [...filters.categories, bucket.value]
                  : filters.categories.filter((c) => c !== bucket.value);
                setFilter("category", newCats);
              }}
              className="rounded border-gray-300"
            />
            <span className="text-sm">{bucket.label}</span>
            <span className="text-xs text-gray-400 ml-auto">
              ({bucket.count})
            </span>
          </label>
        ))}
      </FilterGroup>

      {/* Price Range */}
      <FilterGroup title="Price">
        <div className="flex gap-2">
          <input
            type="number"
            placeholder="Min"
            value={filters.priceMin ?? ""}
            onChange={(e) => setFilter("priceMin", e.target.value || null)}
            className="w-full border rounded px-2 py-1 text-sm"
          />
          <span className="text-gray-400">-</span>
          <input
            type="number"
            placeholder="Max"
            value={filters.priceMax ?? ""}
            onChange={(e) => setFilter("priceMax", e.target.value || null)}
            className="w-full border rounded px-2 py-1 text-sm"
          />
        </div>
      </FilterGroup>

      {/* Rating */}
      <FilterGroup title="Rating">
        {[4, 3, 2, 1].map((rating) => (
          <button
            key={rating}
            onClick={() => setFilter("rating", String(rating))}
            className={cn(
              "flex items-center gap-1 py-1 text-sm",
              filters.rating === rating ? "font-bold" : "",
            )}
          >
            {"★".repeat(rating)}
            {"☆".repeat(5 - rating)}
            <span className="ml-1">& up</span>
          </button>
        ))}
      </FilterGroup>
    </aside>
  );
}
```

> [!tip] URL state makes search shareable
> When filters are in the URL, users can bookmark searches, share links, and use the browser back button. This is critical for e-commerce and any search-heavy application.

---

## Autocomplete Dropdown

```tsx
function AutocompleteDropdown({
  query,
  suggestions,
  activeIndex,
  onSelect,
  onClose,
}: AutocompleteProps) {
  const recent = getRecentSearches();
  const showRecent = query.length < 2 && recent.length > 0;

  return (
    <div
      className="absolute top-full left-0 right-0 mt-1 bg-white 
                 rounded-xl shadow-lg border max-h-96 overflow-y-auto z-50"
      role="listbox"
      id="suggestion-list"
    >
      {showRecent && <RecentSearchesList onSelect={onSelect} />}

      {!showRecent && suggestions.length === 0 && query.length >= 2 && (
        <div className="p-4 text-center text-gray-400 text-sm">
          No suggestions found
        </div>
      )}

      {suggestions.map((suggestion, index) => (
        <button
          key={suggestion.text}
          id={`suggestion-${index}`}
          role="option"
          aria-selected={index === activeIndex}
          onClick={() => onSelect(suggestion.text)}
          className={cn(
            "w-full text-left px-4 py-3 flex items-center gap-3",
            "hover:bg-gray-50 transition-colors",
            index === activeIndex && "bg-blue-50",
          )}
        >
          {suggestion.type === "product" && (
            <SearchIcon className="w-4 h-4 text-gray-400" />
          )}
          {suggestion.type === "category" && (
            <FolderIcon className="w-4 h-4 text-gray-400" />
          )}
          {suggestion.type === "brand" && (
            <TagIcon className="w-4 h-4 text-gray-400" />
          )}
          <div>
            <HighlightMatch text={suggestion.text} query={query} />
            <span className="text-xs text-gray-400 ml-2">
              {suggestion.type}
            </span>
          </div>
        </button>
      ))}
    </div>
  );
}
```

---

## Complete Data Flow

```mermaid
flowchart TD
    A[User Types in Search] --> B[Debounce 300ms]
    B --> C[Fetch Autocomplete Suggestions]
    C --> D[Show Dropdown]
    D --> E{User Action}

    E -->|Selects Suggestion| F[Update URL: ?q=query]
    E -->|Presses Enter| F
    E -->|Clicks Search| F

    F --> G[Fetch Search Results + Facets]
    G --> H[Render Results]
    G --> I[Render Filter Sidebar]

    I --> J{User Clicks Filter}
    J --> K[Update URL: &category=X]
    K --> G

    H --> L{User Sorts}
    L --> M[Update URL: &sort=price_asc]
    M --> G
```

---

## Key Takeaways

> [!tip] Search autocomplete design principles
>
> 1. **Debounce at 300ms** — balance between responsiveness and API efficiency
> 2. **Cursor-based pagination** — for search results
> 3. **URL-driven state** — shareable, bookmarkable, back-button friendly
> 4. **Keyboard navigation** — arrow keys, enter, escape
> 5. **ARIA combobox pattern** — accessible to screen readers
> 6. **Recent searches in localStorage** — personalization without a backend
> 7. **Highlight matched text** — helps users scan suggestions quickly
> 8. **Faceted filters** — show counts per filter value from the API

---

## Further Reading

- [[Design-Ecommerce-Page]] — Product search context
- [[Design-Infinite-Scroll]] — Search results with infinite scroll
- [[Design-Dashboard]] — Search within dashboard data
