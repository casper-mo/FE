# WeakMap, WeakSet, WeakRef, and FinalizationRegistry

## Overview

JavaScript's weak reference types allow you to hold references to objects **without preventing garbage collection**. This is crucial for caching, metadata storage, and resource management where you don't want your data structures to keep objects alive unnecessarily.

---

## Why Weak References Matter

In normal collections (Map, Set, Array), holding a reference to an object **prevents garbage collection**:

```js
let user = { name: "Alice" };
const cache = new Map();
cache.set(user, "some data");

user = null; // We're done with the user object
// BUT the Map still has a reference → user object is NOT garbage collected! 🚨
```

Weak collections solve this — they don't prevent GC:

```js
let user = { name: "Alice" };
const cache = new WeakMap();
cache.set(user, "some data");

user = null; // No more strong references
// The WeakMap entry is automatically removed when user is GC'd ✅
```

---

## WeakMap

A `WeakMap` is like a `Map`, but:
- **Keys must be objects** (or non-registered symbols) — not primitives.
- Keys are held **weakly** — they don't prevent GC.
- **Not iterable** — no `forEach`, `keys()`, `values()`, `entries()`, or `size`.

### API

```js
const wm = new WeakMap();

const obj = {};
wm.set(obj, "value");
wm.get(obj); // "value"
wm.has(obj); // true
wm.delete(obj); // true
```

### Use Case 1: Private Data

```js
const privateData = new WeakMap();

class User {
  constructor(name, password) {
    this.name = name;
    // Password is stored privately — not accessible from outside
    privateData.set(this, { password });
  }

  checkPassword(input) {
    return privateData.get(this).password === input;
  }
}

const user = new User("Alice", "secret123");
console.log(user.name); // "Alice"
console.log(user.password); // undefined (not on the instance)
console.log(user.checkPassword("secret123")); // true
console.log(user.checkPassword("wrong")); // false

// When user is GC'd, the private data is automatically cleaned up
```

### Use Case 2: Caching / Memoization

```js
const cache = new WeakMap();

function expensiveComputation(obj) {
  if (cache.has(obj)) {
    console.log("From cache");
    return cache.get(obj);
  }

  console.log("Computing...");
  const result = { ...obj, computed: obj.value * 2 };
  cache.set(obj, result);
  return result;
}

let data = { value: 42 };
expensiveComputation(data); // "Computing..."
expensiveComputation(data); // "From cache"

data = null; // Cache entry is automatically eligible for GC
```

### Use Case 3: DOM Node Metadata

```js
const elementData = new WeakMap();

function trackElement(element) {
  elementData.set(element, {
    clickCount: 0,
    lastClicked: null,
  });

  element.addEventListener("click", () => {
    const data = elementData.get(element);
    data.clickCount++;
    data.lastClicked = Date.now();
  });
}

// When the DOM element is removed and GC'd,
// the metadata is automatically cleaned up — no memory leak!
```

### Use Case 4: Association Without Modifying Objects

```js
const timestamps = new WeakMap();

function recordTimestamp(obj) {
  timestamps.set(obj, Date.now());
}

function getTimestamp(obj) {
  return timestamps.get(obj);
}

const request = { url: "/api/data" };
recordTimestamp(request);
// The request object is unchanged — no new properties added
console.log(getTimestamp(request)); // timestamp
```

---

## WeakSet

A `WeakSet` is like a `Set`, but:
- **Values must be objects** (or non-registered symbols).
- Values are held **weakly**.
- **Not iterable** — no `forEach`, `keys()`, `values()`, `size`.

### API

```js
const ws = new WeakSet();

const obj = {};
ws.add(obj);
ws.has(obj); // true
ws.delete(obj); // true
```

### Use Case 1: Tracking Objects Without Preventing GC

```js
const visited = new WeakSet();

function processNode(node) {
  if (visited.has(node)) {
    console.log("Already processed");
    return;
  }

  visited.add(node);
  // Process the node...
  console.log("Processing:", node.id);
}

let node1 = { id: 1 };
let node2 = { id: 2 };

processNode(node1); // "Processing: 1"
processNode(node1); // "Already processed"
processNode(node2); // "Processing: 2"

node1 = null; // node1 can be GC'd — WeakSet doesn't prevent it
```

### Use Case 2: Marking Objects (Branding)

```js
const validated = new WeakSet();

function validate(obj) {
  // Perform validation...
  if (obj.name && obj.email) {
    validated.add(obj);
    return true;
  }
  return false;
}

function save(obj) {
  if (!validated.has(obj)) {
    throw new Error("Object must be validated before saving");
  }
  console.log("Saving:", obj.name);
}

const user = { name: "Alice", email: "alice@example.com" };
validate(user);
save(user); // "Saving: Alice"

const badUser = { name: "Bob" };
save(badUser); // Error: Object must be validated before saving
```

### Use Case 3: Preventing Circular Processing

```js
function deepClone(obj, seen = new WeakSet()) {
  if (obj === null || typeof obj !== "object") return obj;

  if (seen.has(obj)) {
    return undefined; // Circular reference detected — skip
  }

  seen.add(obj);

  if (Array.isArray(obj)) {
    return obj.map((item) => deepClone(item, seen));
  }

  const clone = {};
  for (const key of Object.keys(obj)) {
    clone[key] = deepClone(obj[key], seen);
  }
  return clone;
}
```

---

## WeakRef

`WeakRef` lets you hold a **weak reference** to an object. The referenced object can be garbage collected at any time.

### API

```js
let target = { name: "Alice" };
const ref = new WeakRef(target);

// Access the referenced object (may return undefined if GC'd)
console.log(ref.deref()); // { name: "Alice" }
console.log(ref.deref()?.name); // "Alice"

target = null;
// At some point after GC runs:
// ref.deref() → undefined
```

> **Warning:** Don't rely on `deref()` returning a value — GC timing is non-deterministic. Always check the return value.

### Use Case: Cache with WeakRef

```js
class WeakCache {
  #cache = new Map();

  get(key) {
    const ref = this.#cache.get(key);
    if (ref) {
      const value = ref.deref();
      if (value !== undefined) {
        return value;
      }
      // Object was GC'd — clean up the entry
      this.#cache.delete(key);
    }
    return undefined;
  }

  set(key, value) {
    this.#cache.set(key, new WeakRef(value));
  }

  has(key) {
    return this.get(key) !== undefined;
  }
}

const cache = new WeakCache();
let bigData = { data: new Array(1000000).fill("x") };

cache.set("data", bigData);
console.log(cache.has("data")); // true

bigData = null; // Allow GC
// Eventually: cache.has("data") → false
```

### Use Case: DOM Element Reference

```js
class Tooltip {
  #targetRef;

  constructor(target, message) {
    this.#targetRef = new WeakRef(target);
    this.message = message;
  }

  show() {
    const target = this.#targetRef.deref();
    if (!target) {
      console.log("Target element was removed from DOM");
      return;
    }

    const tooltip = document.createElement("div");
    tooltip.className = "tooltip";
    tooltip.textContent = this.message;
    target.appendChild(tooltip);
  }
}
```

---

## FinalizationRegistry

`FinalizationRegistry` lets you register a **cleanup callback** that runs when a registered object is garbage collected.

### API

```js
const registry = new FinalizationRegistry((heldValue) => {
  console.log(`Object with value "${heldValue}" was garbage collected`);
});

let obj = { name: "Alice" };
registry.register(obj, "Alice's object"); // Register with a held value

obj = null; // Allow GC
// Eventually logs: Object with value "Alice's object" was garbage collected
```

### Unregistering

You can pass an **unregister token** (usually the object itself or another object) to cancel the cleanup:

```js
const registry = new FinalizationRegistry((heldValue) => {
  console.log(`Cleanup: ${heldValue}`);
});

let obj = { data: "important" };
const token = {};

registry.register(obj, "my-data", token);

// Later, if you don't need the cleanup anymore:
registry.unregister(token);
```

### Use Case: Resource Cleanup

```js
class ResourceManager {
  #registry = new FinalizationRegistry((resourceId) => {
    console.log(`Releasing resource: ${resourceId}`);
    this.#releaseResource(resourceId);
  });

  #resources = new Map();

  acquire(id) {
    const resource = this.#createResource(id);
    this.#resources.set(id, resource);
    this.#registry.register(resource, id);
    return resource;
  }

  #createResource(id) {
    console.log(`Acquiring resource: ${id}`);
    return { id, handle: `handle_${id}` };
  }

  #releaseResource(id) {
    this.#resources.delete(id);
    // Close file handle, database connection, etc.
  }
}
```

### Use Case: Cache with Automatic Cleanup

```js
class AutoCleanCache {
  #cache = new Map();
  #registry = new FinalizationRegistry((key) => {
    // Only delete if the WeakRef is dead
    const ref = this.#cache.get(key);
    if (ref && ref.deref() === undefined) {
      this.#cache.delete(key);
      console.log(`Cache entry "${key}" cleaned up`);
    }
  });

  set(key, value) {
    const ref = new WeakRef(value);
    this.#cache.set(key, ref);
    this.#registry.register(value, key);
  }

  get(key) {
    const ref = this.#cache.get(key);
    if (!ref) return undefined;

    const value = ref.deref();
    if (value === undefined) {
      this.#cache.delete(key);
      return undefined;
    }
    return value;
  }
}
```

> **Warning:** Don't use FinalizationRegistry for critical cleanup logic. GC timing is unpredictable, and cleanup callbacks may never run (e.g., if the process exits).

---

## Comparison Table

| Feature | WeakMap | WeakSet | WeakRef | FinalizationRegistry |
|---------|---------|---------|---------|---------------------|
| Purpose | Key-value pairs with weak keys | Set of weakly-held objects | Single weak reference | Cleanup callback on GC |
| Iterable | No | No | N/A | N/A |
| Has `.size` | No | No | N/A | N/A |
| Keys/values | Objects only | Objects only | N/A | N/A |
| Use case | Private data, caching | Tracking, branding | Caching, lazy refs | Resource cleanup |

---

## When NOT to Use Weak References

- **Critical cleanup** — FinalizationRegistry callbacks may not run.
- **Debugging** — Weak collections are not inspectable (no iteration).
- **Primitive keys** — WeakMap/WeakSet require object keys.
- **Deterministic behavior** — GC timing varies between engines and runs.

---

## Key Takeaways

- **WeakMap**: Key-value store where keys are weakly held — perfect for private data and caches tied to objects.
- **WeakSet**: Set of objects without preventing GC — great for tracking/marking objects.
- **WeakRef**: Holds a single weak reference; use `deref()` to access (may return `undefined`).
- **FinalizationRegistry**: Runs a callback when an object is GC'd — use for non-critical cleanup only.
- None of these are iterable or have `.size` — by design, since content depends on GC.
- Always check `ref.deref()` for `undefined` before using the value.

---

## Related Notes

- [[Memory-Management]] — Understanding garbage collection is essential for weak references
- [[Closures]] — Closures can cause memory leaks that weak references can help prevent
- [[Proxy-Reflect]] — WeakMap is commonly used to store proxy metadata
