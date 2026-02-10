# Event Loop, Microtasks vs Macrotasks, Call Stack

## Overview

JavaScript is **single-threaded** — it can only execute one piece of code at a time. Yet it handles asynchronous operations (network requests, timers, user events) seamlessly. The **event loop** is the mechanism that makes this possible.

---

## The Call Stack

The call stack is a **LIFO (Last In, First Out)** data structure that tracks function execution.

- When a function is called, it's **pushed** onto the stack.
- When a function returns, it's **popped** off the stack.
- If the stack is not empty, JS is "busy" — nothing else can run.

```js
function greet() {
  console.log("Hello");
}

function main() {
  console.log("Start");
  greet();
  console.log("End");
}

main();
// Call stack sequence:
// 1. main() pushed
// 2. console.log("Start") pushed → executed → popped
// 3. greet() pushed
// 4. console.log("Hello") pushed → executed → popped
// 5. greet() popped
// 6. console.log("End") pushed → executed → popped
// 7. main() popped
```

> **Note:** If the call stack gets too deep (e.g., infinite recursion), you'll get a **"Maximum call stack size exceeded"** error — a stack overflow.

---

## What the Event Loop Does

The event loop is a continuous process that:

1. Checks if the **call stack** is empty.
2. If empty, picks the next task from the **task queues** and pushes it onto the call stack.
3. Repeats forever.

```
┌───────────────────────────────┐
│         Call Stack             │
│  (executes synchronous code)  │
└──────────┬────────────────────┘
           │ empty?
           ▼
┌───────────────────────────────┐
│        Event Loop              │
│  (checks queues, schedules)   │
└──────┬──────────┬─────────────┘
       │          │
       ▼          ▼
┌────────────┐ ┌────────────────┐
│ Microtask  │ │  Macrotask     │
│   Queue    │ │    Queue       │
│ (Promises) │ │ (setTimeout)   │
└────────────┘ └────────────────┘
```

---

## Microtask Queue vs Macrotask Queue

### Microtasks (Higher Priority)

Microtasks are processed **after the current script/task finishes** but **before any macrotask**. The entire microtask queue is drained before moving to the next macrotask.

Sources of microtasks:
- `Promise.then()` / `Promise.catch()` / `Promise.finally()`
- `queueMicrotask()`
- `MutationObserver`
- `process.nextTick()` (Node.js — even higher priority than other microtasks)

### Macrotasks (Lower Priority)

Macrotasks are processed **one at a time**, with microtask queue drained between each.

Sources of macrotasks:
- `setTimeout()` / `setInterval()`
- `setImmediate()` (Node.js)
- I/O operations
- UI rendering events
- `requestAnimationFrame()` (browser — runs before repaint)
- `MessageChannel`

---

## Execution Order — The Key Rule

```
1. Execute all synchronous code (call stack)
2. Drain the entire microtask queue
3. Execute ONE macrotask
4. Drain the entire microtask queue again
5. Render (if needed — browser only)
6. Repeat from step 3
```

> **Key insight:** ALL microtasks run before the next macrotask. This is why Promises resolve before setTimeout callbacks.

---

## Code Examples — Execution Order

### Example 1: Basic Promise vs setTimeout

```js
console.log("1 - sync");

setTimeout(() => {
  console.log("2 - macrotask (setTimeout)");
}, 0);

Promise.resolve().then(() => {
  console.log("3 - microtask (Promise)");
});

console.log("4 - sync");

// Output:
// 1 - sync
// 4 - sync
// 3 - microtask (Promise)
// 2 - macrotask (setTimeout)
```

**Why?** Synchronous code runs first (1, 4). Then microtasks (3). Then macrotasks (2).

### Example 2: Nested Microtasks

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve()
  .then(() => {
    console.log("C");
    Promise.resolve().then(() => console.log("D"));
  })
  .then(() => console.log("E"));

console.log("F");

// Output:
// A
// F
// C
// D
// E
// B
```

**Why?**
1. Sync: A, F
2. Microtask queue: C runs → schedules D as new microtask
3. D runs (microtask queue keeps draining)
4. E runs (next `.then` in the chain)
5. Macrotask: B

### Example 3: setTimeout inside a Promise

```js
Promise.resolve().then(() => {
  console.log("promise 1");
  setTimeout(() => {
    console.log("setTimeout inside promise");
  }, 0);
});

setTimeout(() => {
  console.log("setTimeout 1");
  Promise.resolve().then(() => {
    console.log("promise inside setTimeout");
  });
}, 0);

// Output:
// promise 1
// setTimeout 1
// promise inside setTimeout
// setTimeout inside promise
```

### Example 4: queueMicrotask

```js
console.log("start");

queueMicrotask(() => {
  console.log("microtask 1");
});

setTimeout(() => {
  console.log("macrotask 1");
}, 0);

queueMicrotask(() => {
  console.log("microtask 2");
});

console.log("end");

// Output:
// start
// end
// microtask 1
// microtask 2
// macrotask 1
```

### Example 5: async/await Desugaring

```js
async function foo() {
  console.log("foo start");
  await bar();
  console.log("foo end"); // This is a microtask!
}

async function bar() {
  console.log("bar");
}

console.log("script start");
foo();
console.log("script end");

// Output:
// script start
// foo start
// bar
// script end
// foo end
```

> **Note:** Everything after `await` is essentially wrapped in a `.then()` — it becomes a microtask.

---

## Visual Mental Model

Think of it as a **restaurant**:

- **Call Stack** = the chef (can only cook one dish at a time)
- **Microtask Queue** = VIP orders (always served next)
- **Macrotask Queue** = regular orders (served one at a time, VIP orders checked between each)

```
Event Loop Cycle:
═══════════════════════════════════════════
│ Run all sync code (empty the call stack) │
═══════════════════════════════════════════
              ↓
═══════════════════════════════════════════
│ Drain ALL microtasks                     │
│ (including newly added ones)             │
═══════════════════════════════════════════
              ↓
═══════════════════════════════════════════
│ Run ONE macrotask                        │
═══════════════════════════════════════════
              ↓
═══════════════════════════════════════════
│ Drain ALL microtasks again               │
═══════════════════════════════════════════
              ↓
═══════════════════════════════════════════
│ Render / Paint (browser)                 │
═══════════════════════════════════════════
              ↓
        (repeat from macrotask)
```

---

## requestAnimationFrame (rAF)

`requestAnimationFrame` is special — it runs **before the browser paints**, after microtasks but before the next macrotask iteration visually.

```js
console.log("sync");

setTimeout(() => console.log("setTimeout"), 0);

requestAnimationFrame(() => console.log("rAF"));

Promise.resolve().then(() => console.log("promise"));

// Typical output:
// sync
// promise
// rAF
// setTimeout
```

> **Note:** rAF timing can vary. It's tied to the display refresh rate (~16.67ms at 60fps), not the task queue.

---

## Node.js Specifics

Node.js has additional phases in its event loop (libuv):

```
   ┌───────────────────────────┐
┌─>│           timers          │  ← setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  ← I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  ← incoming connections, data
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  ← setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │      close callbacks      │  ← socket.on('close')
│  └───────────────────────────┘
```

`process.nextTick()` runs **before** any other microtask (even Promises).

```js
Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));

// Node.js output:
// nextTick
// promise
```

---

## Common Interview Questions

### Q1: What's the output?
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
Promise.resolve().then(() => setTimeout(() => console.log(4), 0));
Promise.resolve().then(() => console.log(5));
setTimeout(() => console.log(6), 0);
console.log(7);

// Answer: 1, 7, 3, 5, 2, 6, 4
```

### Q2: Will setTimeout(fn, 0) execute immediately?
No. Even with 0ms delay, it goes to the macrotask queue. It will execute only after:
1. The current synchronous code completes
2. All microtasks are drained

The minimum delay is typically **4ms** in browsers (after nested calls).

### Q3: Can microtasks block the UI?
Yes! If microtasks keep adding more microtasks, the queue never empties, and the browser can't render:

```js
// ⚠️ This will freeze the browser!
function blockForever() {
  Promise.resolve().then(blockForever);
}
blockForever();
```

### Q4: What's the difference between `queueMicrotask()` and `Promise.resolve().then()`?
Functionally similar — both schedule microtasks. But `queueMicrotask()` is:
- More explicit in intent
- Slightly more performant (no Promise object created)
- The standard way to queue a microtask

---

## Key Takeaways

- The **call stack** executes synchronous code; when empty, the event loop kicks in.
- **Microtasks** (Promises, queueMicrotask) always run before **macrotasks** (setTimeout, setInterval).
- The **entire** microtask queue is drained before the next macrotask.
- `async/await` is syntactic sugar — code after `await` becomes a microtask.
- Microtasks can starve macrotasks and block rendering if they keep scheduling more microtasks.
- `requestAnimationFrame` runs before paint, making it ideal for visual updates.

---

## Related Notes

- [[Closures]] — Understanding execution context helps with event loop mental model
- [[Memory-Management]] — Event loop and garbage collection interact during idle time
- [[Generators-Iterators]] — Generators can be used with the event loop for cooperative multitasking
