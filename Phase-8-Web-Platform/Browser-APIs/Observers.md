# ResizeObserver & MutationObserver

## Overview

- **`ResizeObserver`** — monitors changes to an element's dimensions
- **`MutationObserver`** — monitors changes to the DOM tree (attributes, children, text)

Both are performant alternatives to polling or event-listener hacks.

---

## ResizeObserver

### Basic Usage

```typescript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    console.log(`Element resized: ${width}x${height}`);

    // Different box models
    console.log({
      contentBoxSize: entry.contentBoxSize, // Content only
      borderBoxSize: entry.borderBoxSize,   // Content + padding + border
      devicePixelContentBoxSize: entry.devicePixelContentBoxSize, // In device pixels
    });
  }
});

// Start observing
const element = document.querySelector('.resizable')!;
observer.observe(element);

// Observe with specific box model
observer.observe(element, { box: 'border-box' });

// Stop observing
observer.unobserve(element);
observer.disconnect();
```

### Use Cases

#### Responsive Component (Container Queries Polyfill)

```typescript
const resizeObserver = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;
    const el = entry.target as HTMLElement;

    // Add size-based classes
    el.classList.toggle('compact', width < 400);
    el.classList.toggle('medium', width >= 400 && width < 800);
    el.classList.toggle('wide', width >= 800);
  }
});

resizeObserver.observe(document.querySelector('.card-container')!);
```

#### Auto-resizing Textarea

```typescript
function autoResizeTextarea(textarea: HTMLTextAreaElement) {
  const observer = new ResizeObserver(() => {
    textarea.style.height = 'auto';
    textarea.style.height = `${textarea.scrollHeight}px`;
  });

  observer.observe(textarea);
  return () => observer.disconnect();
}
```

### React Hook: `useResizeObserver`

```tsx
import { useEffect, useRef, useState, type RefObject } from 'react';

interface Size {
  width: number;
  height: number;
}

function useResizeObserver<T extends HTMLElement = HTMLDivElement>(): {
  ref: RefObject<T | null>;
  size: Size;
} {
  const ref = useRef<T | null>(null);
  const [size, setSize] = useState<Size>({ width: 0, height: 0 });

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new ResizeObserver((entries) => {
      const entry = entries[0];
      if (entry) {
        setSize({
          width: entry.contentRect.width,
          height: entry.contentRect.height,
        });
      }
    });

    observer.observe(element);
    return () => observer.disconnect();
  }, []);

  return { ref, size };
}

// Usage
function ResponsiveChart() {
  const { ref, size } = useResizeObserver<HTMLDivElement>();

  return (
    <div ref={ref} style={{ width: '100%', height: '400px' }}>
      <canvas width={size.width} height={size.height} />
      <p>Container: {size.width}x{size.height}</p>
    </div>
  );
}
```

---

## MutationObserver

### Basic Usage

```typescript
const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    switch (mutation.type) {
      case 'childList':
        console.log('Children changed:', {
          added: mutation.addedNodes,
          removed: mutation.removedNodes,
        });
        break;
      case 'attributes':
        console.log('Attribute changed:', {
          name: mutation.attributeName,
          oldValue: mutation.oldValue,
          newValue: (mutation.target as Element).getAttribute(mutation.attributeName!),
        });
        break;
      case 'characterData':
        console.log('Text changed:', mutation.target.textContent);
        break;
    }
  }
});

// Start observing
observer.observe(document.getElementById('app')!, {
  childList: true,      // Watch for added/removed children
  attributes: true,     // Watch for attribute changes
  characterData: true,  // Watch for text content changes
  subtree: true,        // Watch the entire subtree
  attributeOldValue: true, // Record old attribute values
  characterDataOldValue: true, // Record old text values
  attributeFilter: ['class', 'style', 'data-state'], // Only specific attributes
});

// Stop
observer.disconnect();

// Get pending mutations
const pendingMutations = observer.takeRecords();
```

### Options

| Option                   | Description                          | Default |
| ------------------------ | ------------------------------------ | ------- |
| `childList`              | Added/removed child nodes            | `false` |
| `attributes`             | Attribute changes                    | `false` |
| `characterData`          | Text content changes                 | `false` |
| `subtree`                | Watch entire subtree                 | `false` |
| `attributeOldValue`      | Record previous attribute value      | `false` |
| `characterDataOldValue`  | Record previous text value           | `false` |
| `attributeFilter`        | Only watch specific attributes       | all     |

### Use Cases

#### Detect Dark Mode Changes

```typescript
function watchThemeChanges(callback: (theme: string) => void) {
  const observer = new MutationObserver((mutations) => {
    for (const mutation of mutations) {
      if (mutation.attributeName === 'data-theme' || mutation.attributeName === 'class') {
        const theme = document.documentElement.dataset.theme
          || (document.documentElement.classList.contains('dark') ? 'dark' : 'light');
        callback(theme);
      }
    }
  });

  observer.observe(document.documentElement, {
    attributes: true,
    attributeFilter: ['data-theme', 'class'],
  });

  return () => observer.disconnect();
}
```

#### Watch for Dynamic Script Injection (Security)

```typescript
function watchForScriptInjection() {
  const observer = new MutationObserver((mutations) => {
    for (const mutation of mutations) {
      for (const node of mutation.addedNodes) {
        if (node instanceof HTMLScriptElement) {
          console.warn('Script injected:', node.src || node.textContent?.substring(0, 100));
          // Could block or report suspicious scripts
        }
      }
    }
  });

  observer.observe(document.documentElement, {
    childList: true,
    subtree: true,
  });
}
```

#### Auto-scroll to New Messages

```typescript
function autoScrollOnNewMessage(container: HTMLElement) {
  const observer = new MutationObserver((mutations) => {
    for (const mutation of mutations) {
      if (mutation.addedNodes.length > 0) {
        // Check if user is near the bottom
        const isNearBottom =
          container.scrollHeight - container.scrollTop - container.clientHeight < 100;

        if (isNearBottom) {
          container.scrollTop = container.scrollHeight;
        }
      }
    }
  });

  observer.observe(container, { childList: true });
  return () => observer.disconnect();
}
```

### React Hook: `useMutationObserver`

```tsx
import { useEffect, useRef, type RefObject } from 'react';

function useMutationObserver<T extends HTMLElement>(
  callback: MutationCallback,
  options: MutationObserverInit = { childList: true, subtree: true }
): RefObject<T | null> {
  const ref = useRef<T | null>(null);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new MutationObserver(callback);
    observer.observe(element, options);

    return () => observer.disconnect();
  }, [callback, options]);

  return ref;
}

// Usage: Watch for child changes
function DynamicList() {
  const listRef = useMutationObserver<HTMLUListElement>(
    (mutations) => {
      const addedCount = mutations.reduce(
        (sum, m) => sum + m.addedNodes.length,
        0
      );
      if (addedCount > 0) {
        console.log(`${addedCount} items added`);
      }
    },
    { childList: true }
  );

  return <ul ref={listRef}>...</ul>;
}
```

---

## Performance Considerations

> [!warning]
> Both observers are powerful but can cause performance issues if callbacks do heavy work. Keep callbacks lightweight and debounce if needed.

```typescript
// Debounce ResizeObserver to avoid excessive updates
function useDebouncedResizeObserver(delay = 100) {
  const ref = useRef<HTMLDivElement | null>(null);
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    let timeoutId: ReturnType<typeof setTimeout>;

    const observer = new ResizeObserver((entries) => {
      clearTimeout(timeoutId);
      timeoutId = setTimeout(() => {
        const { width, height } = entries[0].contentRect;
        setSize({ width, height });
      }, delay);
    });

    observer.observe(element);
    return () => {
      observer.disconnect();
      clearTimeout(timeoutId);
    };
  }, [delay]);

  return { ref, size };
}
```

---

## Key Takeaways

- **`ResizeObserver`** — watch element size changes (replaces `resize` event hacks)
- **`MutationObserver`** — watch DOM changes (children, attributes, text)
- Both are **asynchronous** and more performant than polling
- Always **disconnect** observers in cleanup functions
- **Debounce** callbacks if they trigger expensive operations
- Use `subtree: true` carefully — it observes the entire descendant tree
- ResizeObserver is ideal for **responsive components** and **canvas resizing**
