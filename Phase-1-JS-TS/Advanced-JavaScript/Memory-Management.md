# Memory Management & Garbage Collection

## Overview

JavaScript automatically manages memory — you don't manually allocate or free it like in C/C++. But understanding **how** it works is critical for avoiding memory leaks, writing performant code, and debugging production issues.

---

## How JavaScript Manages Memory

Memory lifecycle follows three steps:

```
1. Allocation   → Memory is allocated when values are created
2. Use          → Memory is read/written during program execution
3. Release      → Memory is freed when no longer needed (garbage collection)
```

### Allocation Examples

```js
// Primitives — allocated on the stack (or engine-optimized)
const num = 42;
const str = "hello";
const bool = true;

// Objects — allocated on the heap
const obj = { name: "Alice" };
const arr = [1, 2, 3];
const fn = () => {};

// Strings (can be large — heap allocated)
const bigStr = "x".repeat(1_000_000);
```

> **Note:** The JS engine decides where to actually store data. V8 uses various optimization strategies, but conceptually: primitives → stack, objects → heap.

---

## Mark-and-Sweep Algorithm

The primary GC algorithm in modern JS engines (V8, SpiderMonkey, JavaScriptCore).

### How It Works

1. **Mark phase:** Starting from **roots** (global object, current call stack, active closures), the GC traverses all reachable objects and marks them as "alive."
2. **Sweep phase:** Any objects NOT marked are considered garbage and their memory is freed.

```
Roots (Global, Stack, Closures)
    │
    ├── obj1 ✅ (reachable → keep)
    │     ├── obj2 ✅ (reachable → keep)
    │     └── obj3 ✅ (reachable → keep)
    │
    └── obj4 ✅ (reachable → keep)

    obj5 ❌ (unreachable → garbage collected)
    obj6 ❌ (unreachable → garbage collected)
```

### Roots Include:
- Global object (`window` / `globalThis`)
- Variables on the current call stack
- Closures referencing outer variables
- Active timers and event handlers
- Objects in Maps, Sets, Arrays

### Generational Collection (V8)

V8 uses a **generational** approach:

- **Young generation (Nursery):** Newly created objects. Collected frequently with a fast "Scavenge" algorithm.
- **Old generation (Tenure):** Objects that survived multiple young-gen collections. Collected less frequently with Mark-Sweep-Compact.

```
┌─────────────────────────────────────┐
│          Young Generation           │
│  (short-lived objects, fast GC)     │
│  - Most objects die here            │
│  - Scavenge collector               │
└─────────────┬───────────────────────┘
              │ survived multiple GCs
              ▼
┌─────────────────────────────────────┐
│          Old Generation             │
│  (long-lived objects, slower GC)    │
│  - Mark-Sweep-Compact              │
│  - Less frequent                   │
└─────────────────────────────────────┘
```

> **Insight:** Creating lots of short-lived objects is generally fine — the young generation collector is very fast. It's long-lived leaks that cause problems.

---

## Reference Counting (Historical)

An older approach: each object has a count of references pointing to it. When the count reaches 0, the object is freed.

```js
let a = { name: "Alice" }; // ref count: 1
let b = a; // ref count: 2
a = null; // ref count: 1
b = null; // ref count: 0 → freed
```

### The Circular Reference Problem

```js
function createCycle() {
  const objA = {};
  const objB = {};
  objA.ref = objB; // objA → objB
  objB.ref = objA; // objB → objA (circular!)
}

createCycle();
// With pure reference counting: objA and objB each have ref count 1
// They'll NEVER reach 0 — memory leak! 🚨
```

> **Note:** Modern engines use mark-and-sweep, which handles circular references correctly (unreachable cycles are collected). Reference counting's circular reference issue was mainly a problem in older IE's DOM/JS bridge.

---

## Common Memory Leaks

### 1. Detached DOM Nodes

```js
// ❌ LEAK: DOM node removed but still referenced in JS
let button = document.getElementById("myButton");
const data = { element: button, info: "lots of data" };

button.parentNode.removeChild(button); // Removed from DOM
// BUT `data.element` still references the button → it can't be GC'd!

// ✅ FIX: Null out the reference
button.parentNode.removeChild(button);
data.element = null;
button = null;
```

### 2. Forgotten Timers

```js
// ❌ LEAK: Timer keeps running and holds references
function startPolling(element) {
  setInterval(() => {
    // This closure keeps `element` alive even after it's removed from DOM
    element.textContent = new Date().toISOString();
  }, 1000);
}

// ✅ FIX: Store and clear the interval
function startPolling(element) {
  const intervalId = setInterval(() => {
    if (!document.contains(element)) {
      clearInterval(intervalId); // Clean up!
      return;
    }
    element.textContent = new Date().toISOString();
  }, 1000);

  return intervalId;
}
```

### 3. Forgotten Event Listeners

```js
// ❌ LEAK: Listeners not removed
class Component {
  constructor() {
    this.data = new Array(10000).fill("data");
    window.addEventListener("resize", this.handleResize);
  }

  handleResize = () => {
    console.log("resized", this.data.length);
  };

  // Missing cleanup! If component is "destroyed", the listener persists
}

// ✅ FIX: Remove listeners on cleanup
class Component {
  constructor() {
    this.data = new Array(10000).fill("data");
    this.handleResize = this.handleResize.bind(this);
    window.addEventListener("resize", this.handleResize);
  }

  handleResize() {
    console.log("resized", this.data.length);
  }

  destroy() {
    window.removeEventListener("resize", this.handleResize);
    this.data = null;
  }
}
```

> **Tip:** Use `AbortController` for easier listener cleanup:

```js
class Component {
  #controller = new AbortController();

  constructor() {
    window.addEventListener("resize", this.handleResize, {
      signal: this.#controller.signal,
    });
    document.addEventListener("click", this.handleClick, {
      signal: this.#controller.signal,
    });
  }

  destroy() {
    this.#controller.abort(); // Removes ALL listeners at once! ✅
  }
}
```

### 4. Closures Retaining Large Objects

```js
// ❌ LEAK: Closure keeps entire large object alive
function processData(hugeData) {
  // Only need the length, but the closure captures the whole object
  return function logLength() {
    console.log(hugeData.length);
  };
}

// ✅ FIX: Extract only what you need
function processData(hugeData) {
  const length = hugeData.length; // Extract the value
  return function logLength() {
    console.log(length); // Only captures the number
  };
}
```

### 5. Global Variables

```js
// ❌ LEAK: Accidentally creating globals
function processData() {
  results = []; // Missing `const`/`let` → global variable!
  for (let i = 0; i < 10000; i++) {
    results.push({ data: i });
  }
}

// ✅ FIX: Always use const/let, and use strict mode
"use strict";
function processData() {
  const results = []; // Block-scoped
  // ...
}
```

### 6. Growing Collections Without Bounds

```js
// ❌ LEAK: Map/Array grows without ever shrinking
const cache = new Map();

function addToCache(key, value) {
  cache.set(key, value); // Only adding, never removing
}

// ✅ FIX: Implement a size limit (LRU cache pattern)
class LRUCache {
  #maxSize;
  #cache = new Map();

  constructor(maxSize = 100) {
    this.#maxSize = maxSize;
  }

  get(key) {
    if (!this.#cache.has(key)) return undefined;
    const value = this.#cache.get(key);
    // Move to end (most recently used)
    this.#cache.delete(key);
    this.#cache.set(key, value);
    return value;
  }

  set(key, value) {
    if (this.#cache.has(key)) this.#cache.delete(key);
    this.#cache.set(key, value);
    if (this.#cache.size > this.#maxSize) {
      // Delete oldest entry (first key in Map)
      const firstKey = this.#cache.keys().next().value;
      this.#cache.delete(firstKey);
    }
  }
}
```

### 7. Console.log in Production

```js
// ❌ console.log retains references to logged objects in DevTools
console.log(hugeObject); // DevTools keeps a reference for inspection!

// ✅ FIX: Remove or guard console.log in production
if (process.env.NODE_ENV === "development") {
  console.log(hugeObject);
}
```

---

## Detecting Memory Leaks with Chrome DevTools

### 1. Heap Snapshot

**Steps:**
1. Open DevTools → **Memory** tab
2. Select **"Heap snapshot"**
3. Click **"Take snapshot"**
4. Perform the action that might leak
5. Take another snapshot
6. Compare snapshots — look for growing object counts

**What to look for:**
- Objects whose count increases but never decreases
- Detached DOM nodes (search for "Detached" in the snapshot)
- Large retained size objects

### 2. Allocation Timeline

1. Memory tab → Select **"Allocation instrumentation on timeline"**
2. Start recording
3. Perform suspect actions
4. Stop recording
5. Blue bars = allocations that survived GC (potential leaks)
6. Gray bars = allocations that were properly collected

### 3. Performance Monitor

1. DevTools → More tools → **Performance Monitor**
2. Watch **"JS heap size"** and **"DOM Nodes"** counters
3. If they keep growing without dropping — likely a leak

### 4. Task Manager (Chrome)

`Shift + Esc` → Shows memory per tab. Watch if a tab's memory keeps growing.

### 5. Performance Tab — Memory Checkbox

1. Performance tab → Check **"Memory"** checkbox
2. Record a session
3. Look for the JS Heap line — should have a sawtooth pattern (allocate → GC → allocate)
4. If the baseline keeps rising → memory leak

```
Normal (sawtooth pattern):
    /\    /\    /\
   /  \  /  \  /  \
  /    \/    \/    \

Leak (rising baseline):
           /\
          /  \   /\
         /    \ /  \
    /\  /      
   /  \/
  /
```

---

## Best Practices

### Prevent Leaks

1. **Always clean up** — Remove event listeners, clear timers, abort fetch requests.
2. **Use `const`/`let`** — Never accidentally create globals.
3. **Null out references** — Set large objects to `null` when done.
4. **Use WeakMap/WeakSet** — For caches and metadata tied to object lifetimes.
5. **Limit collection sizes** — Use LRU caches, not unbounded Maps/Arrays.
6. **AbortController** — Modern way to batch-cancel listeners and fetches.

### Optimize Allocations

1. **Object pooling** — Reuse objects instead of creating new ones in hot loops.
2. **Avoid mega closures** — Extract only needed values from large scopes.
3. **Use `structuredClone()`** wisely — Deep cloning creates new allocations.
4. **TypedArrays for numeric data** — More memory-efficient than regular arrays.
5. **String interning** — V8 interns repeated strings automatically, but be aware of string concatenation creating many intermediate strings.

```js
// ❌ Many intermediate strings
let result = "";
for (let i = 0; i < 10000; i++) {
  result += `item ${i}, `;
}

// ✅ Array.join — one allocation
const parts = [];
for (let i = 0; i < 10000; i++) {
  parts.push(`item ${i}`);
}
const result = parts.join(", ");
```

### Framework-Specific Patterns

```js
// React: Clean up in useEffect return
useEffect(() => {
  const controller = new AbortController();

  fetch("/api/data", { signal: controller.signal })
    .then((res) => res.json())
    .then(setData);

  const interval = setInterval(poll, 5000);

  return () => {
    controller.abort();        // Cancel fetch
    clearInterval(interval);   // Clear timer
  };
}, []);

// Vue: Clean up in onUnmounted
onMounted(() => {
  window.addEventListener("resize", handler);
});
onUnmounted(() => {
  window.removeEventListener("resize", handler);
});
```

---

## Key Takeaways

- JS uses **mark-and-sweep** GC — reachable objects live, unreachable objects are collected.
- Modern engines use **generational GC** — young and old generations with different collection strategies.
- **Common leaks:** detached DOM nodes, forgotten timers/listeners, closures holding large objects, unbounded collections, accidental globals.
- Use Chrome DevTools **Heap Snapshots** and **Allocation Timeline** to detect leaks.
- Always **clean up** in component destroy/unmount/cleanup hooks.
- **`AbortController`** is the modern way to batch-cancel event listeners and fetch requests.
- Use **WeakMap/WeakSet/WeakRef** for data that should be GC-eligible.

---

## Related Notes

- [[Closures]] — Closures can cause memory leaks by retaining outer scope variables
- [[WeakMap-WeakSet-WeakRef]] — Weak references for GC-friendly data structures
- [[Event-Loop]] — GC runs during idle time between event loop cycles
- [[Structured-Clone]] — Deep cloning and its memory implications
