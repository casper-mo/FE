# Generators, Iterators, and Async Iterators

## Overview

Iterators and generators provide a protocol for producing sequences of values on-demand (**lazy evaluation**). Instead of computing everything upfront, values are generated one at a time — perfect for large datasets, infinite sequences, and async data streams.

---

## The Iterable/Iterator Protocol

### Iterator Protocol

An object is an **iterator** if it has a `next()` method that returns `{ value, done }`.

```js
function createRangeIterator(start, end) {
  let current = start;

  return {
    next() {
      if (current <= end) {
        return { value: current++, done: false };
      }
      return { value: undefined, done: true };
    },
  };
}

const iter = createRangeIterator(1, 3);
console.log(iter.next()); // { value: 1, done: false }
console.log(iter.next()); // { value: 2, done: false }
console.log(iter.next()); // { value: 3, done: false }
console.log(iter.next()); // { value: undefined, done: true }
```

### Iterable Protocol

An object is **iterable** if it has a `[Symbol.iterator]()` method that returns an iterator.

```js
const range = {
  from: 1,
  to: 5,

  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;

    return {
      next() {
        if (current <= last) {
          return { value: current++, done: false };
        }
        return { done: true };
      },
    };
  },
};

// Now it works with for...of
for (const num of range) {
  console.log(num); // 1, 2, 3, 4, 5
}

// And spread operator
console.log([...range]); // [1, 2, 3, 4, 5]

// And destructuring
const [a, b, c] = range;
console.log(a, b, c); // 1, 2, 3
```

### Built-in Iterables

These types implement `Symbol.iterator` natively:
- `String`
- `Array`
- `Map`
- `Set`
- `TypedArray`
- `arguments`
- `NodeList`

```js
const str = "Hello";
for (const char of str) {
  console.log(char); // H, e, l, l, o
}

const map = new Map([
  ["a", 1],
  ["b", 2],
]);
for (const [key, value] of map) {
  console.log(key, value); // a 1, b 2
}
```

---

## Generator Functions

Generators are functions that can **pause and resume** execution. Defined with `function*` and use `yield` to produce values.

### Basic Generator

```js
function* numberGenerator() {
  console.log("Start");
  yield 1;
  console.log("After first yield");
  yield 2;
  console.log("After second yield");
  yield 3;
  console.log("End");
}

const gen = numberGenerator();

console.log(gen.next()); // "Start" → { value: 1, done: false }
console.log(gen.next()); // "After first yield" → { value: 2, done: false }
console.log(gen.next()); // "After second yield" → { value: 3, done: false }
console.log(gen.next()); // "End" → { value: undefined, done: true }
```

> **Key insight:** The function body doesn't execute when you call `numberGenerator()`. It returns a generator object. Code only runs when you call `.next()`.

### Generators Are Iterable

```js
function* colors() {
  yield "red";
  yield "green";
  yield "blue";
}

for (const color of colors()) {
  console.log(color); // red, green, blue
}

console.log([...colors()]); // ["red", "green", "blue"]
```

### Passing Values INTO a Generator

`next(value)` sends a value back into the generator. The value becomes the result of the `yield` expression.

```js
function* calculator() {
  const a = yield "Enter first number:";
  const b = yield "Enter second number:";
  return a + b;
}

const calc = calculator();
console.log(calc.next()); // { value: "Enter first number:", done: false }
console.log(calc.next(10)); // { value: "Enter second number:", done: false }  — a = 10
console.log(calc.next(20)); // { value: 30, done: true }  — b = 20, returns 10 + 20
```

> **Note:** The first `next()` call cannot pass a value (there's no `yield` to receive it). It just starts the generator.

### `yield*` — Delegating to Another Generator

```js
function* innerGen() {
  yield "a";
  yield "b";
}

function* outerGen() {
  yield 1;
  yield* innerGen(); // Delegates to innerGen
  yield 2;
}

console.log([...outerGen()]); // [1, "a", "b", 2]
```

`yield*` also works with any iterable:

```js
function* flatten(arr) {
  for (const item of arr) {
    if (Array.isArray(item)) {
      yield* flatten(item); // Recursive delegation
    } else {
      yield item;
    }
  }
}

console.log([...flatten([1, [2, [3, 4]], 5])]); // [1, 2, 3, 4, 5]
```

### Generator Return and Throw

```js
function* gen() {
  try {
    const val = yield 1;
    console.log("Got:", val);
    yield 2;
  } catch (err) {
    console.log("Error:", err.message);
  } finally {
    console.log("Cleanup");
  }
}

const g = gen();
console.log(g.next()); // { value: 1, done: false }

// g.return("early") — forces generator to finish
// g.throw(new Error("oops")) — throws error inside generator
```

```js
const g2 = gen();
g2.next(); // { value: 1, done: false }
g2.throw(new Error("oops")); // "Error: oops" → "Cleanup"
```

---

## Lazy Evaluation with Generators

Generators compute values **on-demand**, making them memory-efficient for large or infinite sequences.

### Infinite Sequence

```js
function* fibonacci() {
  let a = 0,
    b = 1;
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

// Take first 10 Fibonacci numbers
function take(n, iterable) {
  const result = [];
  for (const value of iterable) {
    result.push(value);
    if (result.length >= n) break;
  }
  return result;
}

console.log(take(10, fibonacci()));
// [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### Lazy Pipeline

```js
function* map(iterable, fn) {
  for (const item of iterable) {
    yield fn(item);
  }
}

function* filter(iterable, predicate) {
  for (const item of iterable) {
    if (predicate(item)) yield item;
  }
}

function* naturals() {
  let n = 1;
  while (true) yield n++;
}

// Lazy: nothing computes until we iterate
const result = take(
  5,
  map(
    filter(naturals(), (n) => n % 2 === 0),
    (n) => n * n
  )
);

console.log(result); // [4, 16, 36, 64, 100]
// Only computed the minimum needed — didn't process all naturals!
```

### Unique ID Generator

```js
function* idGenerator(prefix = "id") {
  let id = 0;
  while (true) {
    yield `${prefix}_${id++}`;
  }
}

const userIds = idGenerator("user");
console.log(userIds.next().value); // "user_0"
console.log(userIds.next().value); // "user_1"
console.log(userIds.next().value); // "user_2"
```

---

## Async Generators and `for await...of`

Async generators combine generators with Promises — perfect for streaming data.

### Async Iterable Protocol

```js
const asyncIterable = {
  [Symbol.asyncIterator]() {
    let i = 0;
    return {
      async next() {
        if (i < 3) {
          await new Promise((r) => setTimeout(r, 100));
          return { value: i++, done: false };
        }
        return { done: true };
      },
    };
  },
};

(async () => {
  for await (const value of asyncIterable) {
    console.log(value); // 0, 1, 2 (with 100ms delay each)
  }
})();
```

### Async Generator Functions

```js
async function* fetchPages(baseUrl, totalPages) {
  for (let page = 1; page <= totalPages; page++) {
    const response = await fetch(`${baseUrl}?page=${page}`);
    const data = await response.json();
    yield data;
  }
}

// Usage
(async () => {
  for await (const pageData of fetchPages("/api/users", 5)) {
    console.log("Got page:", pageData);
    // Process each page as it arrives
  }
})();
```

### Streaming Data

```js
async function* readLines(stream) {
  const reader = stream.getReader();
  const decoder = new TextDecoder();
  let buffer = "";

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;

      buffer += decoder.decode(value, { stream: true });
      const lines = buffer.split("\n");
      buffer = lines.pop(); // Keep incomplete line in buffer

      for (const line of lines) {
        yield line;
      }
    }
    if (buffer) yield buffer;
  } finally {
    reader.releaseLock();
  }
}
```

### Paginated API with Auto-Loading

```js
async function* paginatedFetch(url) {
  let nextUrl = url;

  while (nextUrl) {
    const response = await fetch(nextUrl);
    const data = await response.json();

    for (const item of data.results) {
      yield item;
    }

    nextUrl = data.next; // null when no more pages
  }
}

// Get all users across all pages
(async () => {
  const allUsers = [];
  for await (const user of paginatedFetch("/api/users")) {
    allUsers.push(user);
    if (allUsers.length >= 50) break; // Can stop early!
  }
})();
```

---

## Practical Examples

### State Machine

```js
function* trafficLight() {
  while (true) {
    yield "green";
    yield "yellow";
    yield "red";
  }
}

const light = trafficLight();
console.log(light.next().value); // "green"
console.log(light.next().value); // "yellow"
console.log(light.next().value); // "red"
console.log(light.next().value); // "green" (cycles)
```

### Cooperative Multitasking

```js
function* task1() {
  console.log("Task 1 - step 1");
  yield;
  console.log("Task 1 - step 2");
  yield;
  console.log("Task 1 - step 3");
}

function* task2() {
  console.log("Task 2 - step 1");
  yield;
  console.log("Task 2 - step 2");
}

function runTasks(...tasks) {
  const generators = tasks.map((t) => t());
  let active = [...generators];

  while (active.length > 0) {
    active = active.filter((gen) => !gen.next().done);
  }
}

runTasks(task1, task2);
// Task 1 - step 1
// Task 2 - step 1
// Task 1 - step 2
// Task 2 - step 2
// Task 1 - step 3
```

---

## Key Takeaways

- **Iterator protocol:** `next()` returning `{ value, done }`.
- **Iterable protocol:** `[Symbol.iterator]()` returning an iterator.
- **Generators** (`function*`) can pause with `yield` and resume with `next()`.
- `yield*` delegates to another iterable/generator.
- Generators enable **lazy evaluation** — perfect for infinite sequences and pipelines.
- **Async generators** (`async function*`) + `for await...of` handle async streams.
- Use generators for: pagination, streaming, state machines, unique IDs, cooperative multitasking.

---

## Related Notes

- [[Event-Loop]] — Async generators interact with the event loop
- [[Proxy-Reflect]] — Proxy can intercept iterator protocol access
- [[Module-Systems]] — Generators can be exported like any other function
