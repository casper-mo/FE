# `this` Keyword in All Contexts

## Overview

`this` in JavaScript is one of the most confusing aspects of the language. Unlike most languages where `this` always refers to the current instance, in JS `this` is determined by **how a function is called**, not where it's defined — with the exception of arrow functions.

---

## The Four Binding Rules

### 1. Default Binding — Standalone Function Call

When a function is called without any context, `this` defaults to:
- **`globalThis`** (window in browsers, global in Node) in non-strict mode
- **`undefined`** in strict mode

```js
function showThis() {
  console.log(this);
}

showThis(); // window (browser) or global (Node) in non-strict
// undefined in strict mode ("use strict")
```

```js
"use strict";

function showThis() {
  console.log(this);
}

showThis(); // undefined
```

> **Note:** Always use strict mode in production code. Modules (`import`/`export`) are strict by default.

---

### 2. Implicit Binding — Method Call

When a function is called as a method of an object, `this` refers to the **object before the dot**.

```js
const user = {
  name: "Alice",
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  },
};

user.greet(); // "Hello, I'm Alice" — this = user
```

#### Implicit Binding Loss

The most common `this` bug — losing the context when extracting a method:

```js
const user = {
  name: "Alice",
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  },
};

const greetFn = user.greet; // Extracting the method
greetFn(); // "Hello, I'm undefined" — implicit binding lost!

// Same thing happens with callbacks:
setTimeout(user.greet, 100); // "Hello, I'm undefined"

// And when passing as argument:
function callFn(fn) {
  fn();
}
callFn(user.greet); // "Hello, I'm undefined"
```

---

### 3. Explicit Binding — `call`, `apply`, `bind`

You can explicitly set `this` using:

#### `call(thisArg, arg1, arg2, ...)`

```js
function greet(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const user = { name: "Alice" };

greet.call(user, "Hello", "!"); // "Hello, I'm Alice!"
```

#### `apply(thisArg, [argsArray])`

Same as `call`, but arguments are passed as an array:

```js
greet.apply(user, ["Hi", "?"]); // "Hi, I'm Alice?"
```

> **Mnemonic:** **a**pply takes an **a**rray, **c**all takes **c**omma-separated args.

#### `bind(thisArg, ...args)` — Returns a new function

```js
const boundGreet = greet.bind(user, "Hey");
boundGreet("!"); // "Hey, I'm Alice!"
boundGreet("."); // "Hey, I'm Alice."

// bind fixes the implicit binding loss:
const safeFn = user.greet.bind(user);
setTimeout(safeFn, 100); // "Hello, I'm Alice" ✅
```

> **Key:** `bind` returns a new function — it does NOT call the original. Calling `bind` on an already-bound function does NOT rebind `this`.

```js
const fn1 = greet.bind({ name: "Alice" });
const fn2 = fn1.bind({ name: "Bob" }); // Doesn't work!
fn2("Hi", "!"); // "Hi, I'm Alice!" — still bound to Alice
```

---

### 4. `new` Binding — Constructor Call

When a function is called with `new`, `this` refers to the newly created object.

```js
function Person(name) {
  // this = {} (new empty object)
  this.name = name;
  this.greet = function () {
    return `Hi, I'm ${this.name}`;
  };
  // implicit: return this;
}

const p = new Person("Alice");
console.log(p.name); // "Alice"
console.log(p.greet()); // "Hi, I'm Alice"
```

---

## Arrow Functions and Lexical `this`

Arrow functions **do not have their own `this`**. They inherit `this` from the enclosing lexical scope.

```js
const user = {
  name: "Alice",
  friends: ["Bob", "Charlie"],

  listFriends() {
    // Arrow function inherits `this` from listFriends
    this.friends.forEach((friend) => {
      console.log(`${this.name} knows ${friend}`);
    });
  },
};

user.listFriends();
// "Alice knows Bob"
// "Alice knows Charlie"
```

### Arrow functions CANNOT be rebound

```js
const arrowFn = () => {
  console.log(this);
};

arrowFn.call({ name: "Alice" }); // Still the enclosing `this`, NOT {name: "Alice"}
arrowFn.bind({ name: "Bob" })(); // Still the enclosing `this`
new arrowFn(); // TypeError: arrowFn is not a constructor
```

### Arrow function as a method — DON'T

```js
const obj = {
  name: "Alice",
  // ⚠️ Arrow function as method — `this` is NOT obj!
  greet: () => {
    console.log(`Hi, ${this.name}`); // `this` = enclosing scope (probably window/undefined)
  },
};

obj.greet(); // "Hi, undefined" ❌
```

> **Rule:** Never use arrow functions as object methods if you need `this`.

---

## `this` in Specific Contexts

### In Event Handlers

```js
const button = document.querySelector("button");

// Regular function — `this` = the element
button.addEventListener("click", function () {
  console.log(this); // <button> element
  this.classList.toggle("active");
});

// Arrow function — `this` = enclosing scope (probably window)
button.addEventListener("click", () => {
  console.log(this); // window ❌
});
```

### In Class Methods

```js
class Timer {
  constructor() {
    this.seconds = 0;
  }

  start() {
    // ❌ Regular function — `this` is NOT the Timer instance
    setInterval(function () {
      this.seconds++; // TypeError or NaN
    }, 1000);
  }

  startCorrect() {
    // ✅ Arrow function — inherits `this` from startCorrect
    setInterval(() => {
      this.seconds++;
      console.log(this.seconds);
    }, 1000);
  }
}
```

#### Class Field Arrow Functions

```js
class Button {
  // Arrow function as class field — `this` is always the instance
  handleClick = () => {
    console.log("Clicked:", this);
  };

  constructor() {
    document.querySelector("button").addEventListener("click", this.handleClick);
    // No need for .bind(this)!
  }
}
```

> **Trade-off:** Class field arrow functions create a new function per instance (not shared on prototype). Regular methods with `.bind(this)` in the constructor have the same cost but are more explicit.

### In setTimeout / setInterval

```js
const obj = {
  value: 42,

  // ❌ Problem
  badMethod() {
    setTimeout(function () {
      console.log(this.value); // undefined
    }, 100);
  },

  // ✅ Fix 1: Arrow function
  goodMethod1() {
    setTimeout(() => {
      console.log(this.value); // 42
    }, 100);
  },

  // ✅ Fix 2: bind
  goodMethod2() {
    setTimeout(
      function () {
        console.log(this.value); // 42
      }.bind(this),
      100
    );
  },

  // ✅ Fix 3: Save reference (old pattern)
  goodMethod3() {
    const self = this;
    setTimeout(function () {
      console.log(self.value); // 42
    }, 100);
  },
};
```

---

## Binding Priority Rules

When multiple rules could apply, the priority is (highest to lowest):

```
1. new binding            → this = newly created object
2. Explicit binding       → this = specified object (call/apply/bind)
3. Implicit binding       → this = object before the dot
4. Default binding        → this = globalThis or undefined (strict)
```

### Proof of Priority

```js
function foo() {
  console.log(this.a);
}

const obj1 = { a: 1, foo };
const obj2 = { a: 2 };

// Implicit vs Explicit: explicit wins
obj1.foo.call(obj2); // 2 (explicit beats implicit)

// new vs Implicit: new wins
function Bar(val) {
  this.a = val;
}
const obj3 = { a: 3, Bar };
const baz = new obj3.Bar(4);
console.log(baz.a); // 4 (new beats implicit)

// new vs bind: new wins
const BoundBar = Bar.bind({ a: 5 });
const qux = new BoundBar(6);
console.log(qux.a); // 6 (new beats bind)
```

---

## `this` in Special Scenarios

### Chaining with `this`

```js
class QueryBuilder {
  constructor() {
    this.query = {};
  }

  select(fields) {
    this.query.select = fields;
    return this; // Enable chaining
  }

  where(condition) {
    this.query.where = condition;
    return this;
  }

  limit(n) {
    this.query.limit = n;
    return this;
  }

  build() {
    return this.query;
  }
}

const query = new QueryBuilder()
  .select(["name", "age"])
  .where({ age: { $gt: 18 } })
  .limit(10)
  .build();

console.log(query);
// { select: ["name", "age"], where: { age: { $gt: 18 } }, limit: 10 }
```

### `this` in `eval`

```js
const obj = {
  x: 10,
  getX() {
    return eval("this.x"); // `this` matches the calling context
  },
};

console.log(obj.getX()); // 10
```

### `this` with Proxy

```js
const handler = {
  get(target, prop, receiver) {
    console.log("this in trap:", this === handler); // true
    return Reflect.get(target, prop, receiver);
  },
};
```

---

## Common Mistakes and Fixes

| Mistake | Fix |
|---------|-----|
| Extracting a method loses context | Use `.bind()` or arrow function |
| Arrow function as object method | Use regular function |
| `this` in callback of `forEach`/`map` | Use arrow function or pass thisArg |
| `this` in `setTimeout` | Arrow function, `.bind()`, or `const self = this` |
| Assuming `this` in nested function = outer `this` | Arrow function or bind |

### Quick Cheat Sheet

```js
// Regular function: `this` = how it's called
function regular() { return this; }

// Arrow function: `this` = where it's defined (lexical)
const arrow = () => this;

// Method: `this` = object before the dot
obj.method();  // this = obj

// Standalone: `this` = globalThis | undefined
regular();     // this = window/undefined

// new: `this` = new object
new Regular(); // this = {}

// call/apply/bind: `this` = specified
regular.call(obj); // this = obj
```

---

## Key Takeaways

- `this` is determined by the **call site**, not the definition site (except arrow functions).
- **Arrow functions** lexically inherit `this` — they can't be rebound.
- **`new`** has the highest binding priority.
- Always be careful when **extracting methods** or **passing callbacks** — `this` is easily lost.
- In React and DOM: arrow functions or `.bind(this)` solve most `this` issues.
- **Class field arrow functions** auto-bind `this` to the instance.

---

## Related Notes

- [[Closures]] — Closures vs `this` for private data
- [[Prototypal-Inheritance]] — `this` in prototype methods
- [[Proxy-Reflect]] — `this` in Proxy traps
