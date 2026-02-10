# Virtualization in React

## Overview

Virtualization (or "windowing") is a technique where **only visible items** in a list are rendered to the DOM. Instead of rendering 10,000 rows, you render only the ~20 that are visible in the viewport plus a small overscan buffer.

---

## Why Virtualize?

### The Problem with Long Lists

```tsx
// ❌ Rendering 10,000 items = 10,000 DOM nodes
function NaiveList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          <ItemCard item={item} />
        </li>
      ))}
    </ul>
  );
}
```

Problems:
- **10,000+ DOM nodes** → Slow initial render, high memory usage
- **Scroll jank** → Browser can't paint fast enough
- **Layout thrashing** — the browser recalculates layout for all nodes

> [!tip] When to Virtualize
> If your list has **100+ items** and you notice performance degradation, virtualization is the answer. For lists with **1000+** items, it's almost always necessary.

---

## react-window

`react-window` is a lightweight virtualization library by Brian Vaughn (React core team). It's the successor to `react-virtualized`, with a smaller bundle size.

```bash
npm install react-window
npm install -D @types/react-window
```

### FixedSizeList

All items have the **same height**:

```tsx
import { FixedSizeList as List } from "react-window";

interface RowProps {
  index: number;
  style: React.CSSProperties;
}

function Row({ index, style }: RowProps) {
  return (
    <div style={style} className="list-row">
      Row {index}
    </div>
  );
}

function VirtualList() {
  return (
    <List
      height={600}        // Viewport height
      width="100%"         // Viewport width
      itemCount={10000}    // Total items
      itemSize={50}        // Each row = 50px
    >
      {Row}
    </List>
  );
}
```

### VariableSizeList

Items have **different heights**:

```tsx
import { VariableSizeList as List } from "react-window";

const getItemSize = (index: number) => {
  // Alternate between 50px and 100px
  return index % 2 === 0 ? 50 : 100;
};

function VariableList({ items }: { items: Item[] }) {
  return (
    <List
      height={600}
      width="100%"
      itemCount={items.length}
      itemSize={getItemSize}
    >
      {({ index, style }) => (
        <div style={style}>
          <ItemCard item={items[index]} />
        </div>
      )}
    </List>
  );
}
```

### FixedSizeGrid (2D Virtualization)

```tsx
import { FixedSizeGrid as Grid } from "react-window";

function VirtualGrid() {
  return (
    <Grid
      columnCount={100}
      columnWidth={120}
      height={600}
      rowCount={1000}
      rowHeight={50}
      width={800}
    >
      {({ columnIndex, rowIndex, style }) => (
        <div style={style}>
          Cell {rowIndex},{columnIndex}
        </div>
      )}
    </Grid>
  );
}
```

### AutoSizer (Fill Container)

```bash
npm install react-virtualized-auto-sizer
```

```tsx
import AutoSizer from "react-virtualized-auto-sizer";
import { FixedSizeList as List } from "react-window";

function ResponsiveList({ items }: { items: Item[] }) {
  return (
    <div style={{ height: "100vh" }}>
      <AutoSizer>
        {({ height, width }) => (
          <List
            height={height}
            width={width}
            itemCount={items.length}
            itemSize={50}
          >
            {({ index, style }) => (
              <div style={style}>{items[index].name}</div>
            )}
          </List>
        )}
      </AutoSizer>
    </div>
  );
}
```

---

## TanStack Virtual

`@tanstack/react-virtual` is a **headless** virtualization library — it provides the logic, you provide the markup. More flexible than `react-window`.

```bash
npm install @tanstack/react-virtual
```

### Basic Setup

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";
import { useRef } from "react";

function VirtualList({ items }: { items: string[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50, // Estimated row height
  });

  return (
    <div
      ref={parentRef}
      style={{ height: "600px", overflow: "auto" }}
    >
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: "100%",
          position: "relative",
        }}
      >
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            style={{
              position: "absolute",
              top: 0,
              left: 0,
              width: "100%",
              height: `${virtualItem.size}px`,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {items[virtualItem.index]}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Variable Size with Measurement

```tsx
function DynamicList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 80,
    // Enable dynamic measurement
    measureElement: (el) => el.getBoundingClientRect().height,
  });

  return (
    <div ref={parentRef} style={{ height: "600px", overflow: "auto" }}>
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          position: "relative",
        }}
      >
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            ref={virtualizer.measureElement}
            data-index={virtualItem.index}
            style={{
              position: "absolute",
              top: 0,
              left: 0,
              width: "100%",
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            <ItemCard item={items[virtualItem.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Infinite Scrolling with Virtualization

Combine virtualization with data fetching for infinite lists:

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";
import { useInfiniteQuery } from "@tanstack/react-query";
import { useEffect, useRef } from "react";

function InfiniteVirtualList() {
  const parentRef = useRef<HTMLDivElement>(null);

  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ["items"],
    queryFn: ({ pageParam = 0 }) => fetchItems(pageParam),
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    initialPageParam: 0,
  });

  const allItems = data?.pages.flatMap((page) => page.items) ?? [];

  const virtualizer = useVirtualizer({
    count: hasNextPage ? allItems.length + 1 : allItems.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 80,
    overscan: 5,
  });

  const virtualItems = virtualizer.getVirtualItems();

  // Fetch next page when last item is visible
  useEffect(() => {
    const lastItem = virtualItems[virtualItems.length - 1];
    if (!lastItem) return;

    if (
      lastItem.index >= allItems.length - 1 &&
      hasNextPage &&
      !isFetchingNextPage
    ) {
      fetchNextPage();
    }
  }, [virtualItems, hasNextPage, isFetchingNextPage, allItems.length, fetchNextPage]);

  return (
    <div ref={parentRef} style={{ height: "600px", overflow: "auto" }}>
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          position: "relative",
        }}
      >
        {virtualItems.map((virtualItem) => {
          const isLoading = virtualItem.index >= allItems.length;

          return (
            <div
              key={virtualItem.key}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                height: `${virtualItem.size}px`,
                transform: `translateY(${virtualItem.start}px)`,
              }}
            >
              {isLoading ? (
                <div>Loading more...</div>
              ) : (
                <ItemCard item={allItems[virtualItem.index]} />
              )}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Comparison: react-window vs TanStack Virtual

| Feature | react-window | TanStack Virtual |
|---|---|---|
| Bundle size | ~6KB | ~3KB |
| API style | Component-based | Hook-based (headless) |
| Styling control | Limited (via style prop) | Full control |
| Dynamic sizing | VariableSizeList | `measureElement` |
| Grid support | FixedSizeGrid | `useVirtualizer` with columns |
| Framework support | React only | React, Vue, Solid, Svelte |
| Maintained | Low activity | Actively maintained |

> [!tip] Which One to Choose?
> - **react-window**: Simpler API, good for straightforward lists
> - **TanStack Virtual**: More flexible, headless approach, better for custom layouts and actively maintained

---

## Key Takeaways

1. **Virtualize** whenever you render **100+** items — the DOM can't handle thousands efficiently
2. Only **visible items** + a small **overscan** buffer are rendered
3. `react-window` offers simple component-based API for common use cases
4. `TanStack Virtual` is headless — you control the markup, it handles the math
5. Combine virtualization with **infinite queries** for paginated data
6. Always use `position: absolute` + `transform: translateY()` for item positioning — avoids layout thrashing
7. Set **overscan** (extra items rendered above/below viewport) to prevent flashing during fast scroll
