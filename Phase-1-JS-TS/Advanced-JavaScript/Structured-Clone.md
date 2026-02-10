# Structured Clone, Transferable Objects

## Overview

Deep copying objects in JavaScript has historically been messy (`JSON.parse(JSON.stringify(...))`, spread operators, lodash). The **`structuredClone()`** API provides a standardized, built-in way to create deep copies. Understanding its capabilities and limitations — plus how **transferable objects** work — is essential for working with Web Workers and complex data.

---

## `structuredClone()` Function

Added to the web platform as a global function. It creates a **deep clone** of a value using the structured clone algorithm.

```js
const original = {
  name: "Alice",
  scores: [95, 87, 92],
  nested: {
    deep: {
      value: 42,
    },
  },
  date: new Date("2025-01-01"),
  regex: /hello/gi,
  map: new Map([["key", "value"]]),
  set: new Set([1, 2, 3]),
};

const clone = structuredClone(original);

// Deep clone — nested objects are independent
clone.nested.deep.value = 100;
console.log(original.nested.deep.value); // 42 (unchanged ✅)

// Types are preserved
console.log(clone.date instanceof Date); // true
console.log(clone.regex instanceof RegExp); // true
console.log(clone.map instanceof Map); // true
console.log(clone.set instanceof Set); // true
```

### Supported Types

`structuredClone()` can clone:

- Primitives (string, number, boolean, null, undefined, BigInt)
- `Date`
- `RegExp`
- `Array`, `Map`, `Set`
- `ArrayBuffer`, `SharedArrayBuffer`
- `TypedArray` (Uint8Array, Float32Array, etc.)
- `Blob`, `File`, `FileList`
- `ImageData`, `ImageBitmap`
- Plain objects (own enumerable properties)
- `Error` types (Error, TypeError, RangeError, etc.)
- Nested / recursive structures (handles circular references!)

### Circular References — Handled!

```js
const obj = { name: "circular" };
obj.self = obj; // Circular reference

const clone = structuredClone(obj); // ✅ Works!
console.log(clone.self === clone); // true (circular ref preserved)
console.log(clone.self === obj); // false (it's a clone)
```

> **Note:** This is a major advantage over `JSON.parse(JSON.stringify())` which throws on circular references.

---

## What structuredClone CANNOT Clone

```js
// ❌ Functions
structuredClone({ fn: () => {} });
// DOMException: Failed to execute 'structuredClone'

// ❌ DOM Nodes
structuredClone(document.body);
// DOMException

// ❌ Symbols
structuredClone({ key: Symbol("test") });
// DOMException

// ❌ Property descriptors (getters/setters are lost)
const obj = {};
Object.defineProperty(obj, "x", {
  get() {
    return 42;
  },
  enumerable: true,
});
const clone = structuredClone(obj);
// clone.x is 42 (the value), but the getter is gone

// ❌ Prototype chain (not preserved)
class MyClass {
  constructor(val) {
    this.val = val;
  }
}
const instance = new MyClass(10);
const clone2 = structuredClone(instance);
console.log(clone2 instanceof MyClass); // false — just a plain object
console.log(clone2.val); // 10 — data is there

// ❌ Non-enumerable properties (skipped)
// ❌ WeakMap, WeakSet, WeakRef
```

### Summary of Limitations

| Cannot clone | Workaround |
|-------------|------------|
| Functions | Serialize separately; reassign after clone |
| DOM Nodes | Use `node.cloneNode(true)` |
| Symbols | Re-create manually |
| Prototype chain | Manually `Object.setPrototypeOf()` after clone |
| Getters/Setters | Re-define with `Object.defineProperty()` |
| WeakMap/WeakSet | Not possible (tied to GC) |

---

## Comparison with Other Cloning Methods

### Spread Operator / `Object.assign()` — Shallow Only

```js
const original = { a: 1, nested: { b: 2 } };

const shallow = { ...original };
shallow.a = 10;
shallow.nested.b = 20;

console.log(original.a); // 1 (primitive — independent)
console.log(original.nested.b); // 20 🚨 (reference — shared!)
```

### `JSON.parse(JSON.stringify())` — Deep but Limited

```js
const original = {
  name: "Alice",
  date: new Date(),
  regex: /test/gi,
  undef: undefined,
  fn: () => "hello",
  nan: NaN,
  infinity: Infinity,
  map: new Map([["a", 1]]),
};

const jsonClone = JSON.parse(JSON.stringify(original));

console.log(jsonClone.date); // String, not Date! 🚨
console.log(jsonClone.regex); // {} (empty object) 🚨
console.log(jsonClone.undef); // undefined (key is removed) 🚨
console.log(jsonClone.fn); // undefined (functions removed) 🚨
console.log(jsonClone.nan); // null 🚨
console.log(jsonClone.infinity); // null 🚨
console.log(jsonClone.map); // {} 🚨
```

### `structuredClone()` — Deep and Robust

```js
const original = {
  name: "Alice",
  date: new Date(),
  regex: /test/gi,
  undef: undefined,
  nan: NaN,
  infinity: Infinity,
  map: new Map([["a", 1]]),
  set: new Set([1, 2, 3]),
};

const clone = structuredClone(original);

console.log(clone.date instanceof Date); // true ✅
console.log(clone.regex instanceof RegExp); // true ✅
console.log(clone.undef); // undefined ✅
console.log(Number.isNaN(clone.nan)); // true ✅
console.log(clone.infinity); // Infinity ✅
console.log(clone.map instanceof Map); // true ✅
console.log(clone.set instanceof Set); // true ✅
```

### Comparison Table

| Feature | `{...obj}` | `JSON round-trip` | `structuredClone()` |
|---------|-----------|-------------------|---------------------|
| Deep clone | ❌ | ✅ | ✅ |
| Circular refs | ❌ | ❌ (throws) | ✅ |
| Date | N/A (shallow) | ❌ (string) | ✅ |
| RegExp | N/A (shallow) | ❌ ({}) | ✅ |
| Map / Set | N/A (shallow) | ❌ ({}) | ✅ |
| undefined | N/A | ❌ (removed) | ✅ |
| NaN / Infinity | N/A | ❌ (null) | ✅ |
| Functions | N/A (ref copy) | ❌ (removed) | ❌ (throws) |
| DOM Nodes | N/A | ❌ | ❌ |
| Prototype | ❌ (lost) | ❌ (lost) | ❌ (lost) |
| Performance | Fastest | Medium | Medium |

---

## Transferable Objects

**Transferable objects** allow you to **move** data between contexts (e.g., main thread ↔ Web Worker) instead of copying it. After transfer, the original becomes **unusable** (neutered/detached).

### Why Transfer Instead of Copy?

Copying large data (like an ArrayBuffer of hundreds of megabytes) is expensive. Transferring is nearly instantaneous because it moves ownership of the memory without copying.

### Transferable Types

- `ArrayBuffer`
- `MessagePort`
- `ReadableStream`
- `WritableStream`
- `TransformStream`
- `ImageBitmap`
- `OffscreenCanvas`

### Using with `structuredClone()`

```js
const buffer = new ArrayBuffer(1024 * 1024); // 1MB
console.log(buffer.byteLength); // 1048576

// Transfer the buffer (second argument lists transferable objects)
const cloned = structuredClone(buffer, { transfer: [buffer] });

console.log(cloned.byteLength); // 1048576 ✅ (new owner)
console.log(buffer.byteLength); // 0 🚨 (original is neutered!)
```

### Using with `postMessage()` (Web Workers)

```js
// Main thread
const worker = new Worker("worker.js");

const buffer = new ArrayBuffer(1024 * 1024);
const data = { count: 42, buffer };

// Transfer the buffer to the worker
worker.postMessage(data, [buffer]);

console.log(buffer.byteLength); // 0 — transferred out
```

```js
// worker.js
self.onmessage = (event) => {
  const { count, buffer } = event.data;
  console.log(buffer.byteLength); // 1048576 — we own it now

  // Process and transfer back
  const result = new Float32Array(buffer);
  // ... do heavy computation ...
  self.postMessage({ result: result.buffer }, [result.buffer]);
};
```

### Transfer vs Clone with structuredClone

```js
// Clone (copy) — both remain usable
const buf1 = new ArrayBuffer(100);
const buf2 = structuredClone(buf1);
console.log(buf1.byteLength); // 100 (still valid)
console.log(buf2.byteLength); // 100 (new copy)

// Transfer (move) — original is neutered
const buf3 = new ArrayBuffer(100);
const buf4 = structuredClone(buf3, { transfer: [buf3] });
console.log(buf3.byteLength); // 0 (neutered)
console.log(buf4.byteLength); // 100 (new owner)
```

---

## Practical Use Cases

### 1. Undoable State (Deep Clone for History)

```js
class UndoableState {
  #history = [];
  #current;

  constructor(initialState) {
    this.#current = structuredClone(initialState);
    this.#history.push(structuredClone(initialState));
  }

  update(modifier) {
    modifier(this.#current);
    this.#history.push(structuredClone(this.#current));
  }

  undo() {
    if (this.#history.length > 1) {
      this.#history.pop();
      this.#current = structuredClone(this.#history.at(-1));
    }
  }

  get state() {
    return structuredClone(this.#current); // Return a clone, not the reference
  }
}

const editor = new UndoableState({ text: "Hello", styles: { bold: false } });
editor.update((s) => (s.text = "Hello World"));
editor.update((s) => (s.styles.bold = true));
console.log(editor.state); // { text: "Hello World", styles: { bold: true } }
editor.undo();
console.log(editor.state); // { text: "Hello World", styles: { bold: false } }
```

### 2. Isolating Data Between Modules

```js
// Config that shouldn't be mutated by consumers
const defaultConfig = Object.freeze({
  api: { baseUrl: "https://api.example.com", timeout: 5000 },
  features: { darkMode: true, notifications: true },
});

function getConfig() {
  return structuredClone(defaultConfig); // Safe deep copy
}

const myConfig = getConfig();
myConfig.api.timeout = 10000; // Doesn't affect defaultConfig ✅
```

### 3. Web Worker Communication with Transfer

```js
// Process an image in a worker using transfer for performance
async function processImage(imageData) {
  const worker = new Worker("image-worker.js");

  return new Promise((resolve) => {
    worker.onmessage = (e) => {
      resolve(e.data);
      worker.terminate();
    };

    // Transfer the buffer — zero-copy!
    worker.postMessage(imageData, [imageData.data.buffer]);
  });
}
```

---

## Browser Support

`structuredClone()` is supported in:
- Chrome 98+
- Firefox 94+
- Safari 15.4+
- Node.js 17+
- Deno 1.14+

> **Note:** For older environments, polyfills exist, or you can use `new MessageChannel()` as a workaround (which uses the same structured clone algorithm internally).

---

## Key Takeaways

- **`structuredClone()`** is the standard way to deep clone objects in JavaScript.
- It handles `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`, circular references, and more.
- It **cannot** clone functions, DOM nodes, symbols, or preserve prototype chains.
- **Transferable objects** allow zero-copy data transfer between contexts (main thread ↔ Worker).
- After transfer, the original becomes neutered (detached) — `byteLength` becomes 0.
- Prefer `structuredClone()` over `JSON.parse(JSON.stringify())` for reliability.
- Use spread (`{...obj}`) only for shallow copies of simple objects.

---

## Related Notes

- [[Memory-Management]] — How cloning affects memory allocation
- [[WeakMap-WeakSet-WeakRef]] — Cannot be structurally cloned
- [[Module-Systems]] — Transferable objects in Worker module contexts
