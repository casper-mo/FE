# Closures, Lexical Scope, and Execution Context

## Overview

Closures are one of the most fundamental concepts in JavaScript. A **closure** is a function that retains access to its **lexical scope** even after the outer function has returned. Understanding closures requires understanding how JavaScript creates execution contexts and resolves variable lookups.

---

## Lexical Scope

**Lexical scope** (also called static scope) means that the scope of a variable is determined by its **position in the source code**, not by how or where a function is called.

```js
const name = "global";

function outer() {
  const name = "outer";

  function inner() {
    console.log(name); // "outer" — looks up the scope chain
  }

  inner();
}

outer();
```

> **Key insight:** JavaScript resolves variables by looking at where the function was **defined**, not where it was **called**.

### Scope Chain

When a variable is referenced, JS looks for it in this order:
1. **Local scope** (current function)
2. **Outer function scope** (enclosing function)
3. **...up the chain...**
4. **Global scope**
5. If not found → `ReferenceError`

```js
const a = "global a";

function first() {
  const b = "first b";

  function second() {
    const c = "second c";

    function third() {
      console.log(a); // ✅ found in global scope
      console.log(b); // ✅ found in first()
      console.log(c); // ✅ found in second()
      console.log(d); // ❌ ReferenceError
    }

    third();
  }

  second();
}

first();
```

---

## Execution Context

Every time a function is invoked, JavaScript creates an **execution context** containing:

1. **Variable Environment** — `let`, `const`, `var` declarations, function declarations
2. **Scope Chain** — reference to the outer environment
3. **`this` binding** — determined by how the function is called

### Creation Phase vs Execution Phase

```js
function example() {
  console.log(x); // undefined (hoisted with var)
  console.log(y); // ReferenceError (TDZ with let)

  var x = 10;
  let y = 20;
}
```

**Creation phase:**
- `var` declarations are hoisted and initialized to `undefined`
- `let`/`const` declarations are hoisted but NOT initialized (Temporal Dead Zone)
- Function declarations are hoisted entirely

**Execution phase:**
- Code runs line by line
- Variables are assigned values

---

## How Closures Work

A **closure** is created when a function "remembers" variables from its outer scope, even after the outer function has finished executing.

```js
function createCounter() {
  let count = 0; // This variable is "closed over"

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

**What happens:**
1. `createCounter()` runs, creates `count = 0`, returns the inner function.
2. `createCounter()` finishes — its execution context is popped off the stack.
3. But `count` is NOT garbage collected because the returned function holds a **reference** to it.
4. Each call to `counter()` accesses and modifies the same `count`.

> **Note:** The closure doesn't capture the *value* of the variable — it captures a *reference* to the variable. This means it sees the latest value.

### Each Call Creates a New Closure

```js
const counter1 = createCounter();
const counter2 = createCounter();

console.log(counter1()); // 1
console.log(counter1()); // 2
console.log(counter2()); // 1 — independent closure!
console.log(counter2()); // 2
```

---

## Classic Closure Pitfall: Loop + var

### The Problem

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 100);
}
// Output: 3, 3, 3 (NOT 0, 1, 2!)
```

**Why?** `var` is function-scoped (not block-scoped). There's only ONE `i` shared by all closures. By the time the timeouts fire, the loop has finished and `i` is 3.

### Fix 1: Use `let` (block-scoped)

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 100);
}
// Output: 0, 1, 2 ✅
```

`let` creates a new binding for each iteration — each closure captures its own `i`.

### Fix 2: IIFE (Immediately Invoked Function Expression)

```js
for (var i = 0; i < 3; i++) {
  (function (j) {
    setTimeout(() => {
      console.log(j);
    }, 100);
  })(i);
}
// Output: 0, 1, 2 ✅
```

The IIFE creates a new scope for each iteration, capturing the current value of `i` as `j`.

### Fix 3: setTimeout's third argument

```js
for (var i = 0; i < 3; i++) {
  setTimeout(
    (j) => {
      console.log(j);
    },
    100,
    i
  );
}
// Output: 0, 1, 2 ✅
```

---

## Practical Uses of Closures

### 1. Data Privacy / Encapsulation

```js
function createBankAccount(initialBalance) {
  let balance = initialBalance; // Private variable

  return {
    deposit(amount) {
      if (amount > 0) {
        balance += amount;
        return `Deposited ${amount}. Balance: ${balance}`;
      }
      return "Invalid amount";
    },
    withdraw(amount) {
      if (amount > 0 && amount <= balance) {
        balance -= amount;
        return `Withdrew ${amount}. Balance: ${balance}`;
      }
      return "Insufficient funds or invalid amount";
    },
    getBalance() {
      return balance;
    },
  };
}

const account = createBankAccount(100);
console.log(account.getBalance()); // 100
console.log(account.deposit(50)); // "Deposited 50. Balance: 150"
console.log(account.withdraw(30)); // "Withdrew 30. Balance: 120"
// account.balance → undefined (can't access directly!)
```

### 2. Currying

Currying transforms a function with multiple arguments into a sequence of functions, each taking a single argument.

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function (...args2) {
      return curried.apply(this, args.concat(args2));
    };
  };
}

function add(a, b, c) {
  return a + b + c;
}

const curriedAdd = curry(add);
console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6
```

### 3. Partial Application

```js
function multiply(a, b) {
  return a * b;
}

function partial(fn, ...presetArgs) {
  return function (...laterArgs) {
    return fn(...presetArgs, ...laterArgs);
  };
}

const double = partial(multiply, 2);
const triple = partial(multiply, 3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

### 4. Memoization

```js
function memoize(fn) {
  const cache = new Map(); // Closed over

  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log("From cache");
      return cache.get(key);
    }
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalc = memoize((n) => {
  console.log("Computing...");
  return n * n;
});

console.log(expensiveCalc(5)); // Computing... 25
console.log(expensiveCalc(5)); // From cache 25
```

### 5. Event Handler Factories

```js
function createClickHandler(color) {
  return function (event) {
    event.target.style.backgroundColor = color;
  };
}

// Each button gets its own handler with a different color
document.getElementById("btn1").addEventListener("click", createClickHandler("red"));
document.getElementById("btn2").addEventListener("click", createClickHandler("blue"));
```

### 6. Module Pattern (Pre-ES6)

```js
const Logger = (function () {
  let logs = [];

  return {
    log(message) {
      logs.push({ message, timestamp: Date.now() });
      console.log(message);
    },
    getHistory() {
      return [...logs];
    },
    clear() {
      logs = [];
    },
  };
})();

Logger.log("Hello");
Logger.log("World");
console.log(Logger.getHistory()); // [{message: "Hello", ...}, {message: "World", ...}]
```

---

## Closures and Memory

Since closures retain references to outer variables, they can **prevent garbage collection**:

```js
function createHeavyClosure() {
  const bigArray = new Array(1000000).fill("data"); // 🚨 This stays in memory

  return function () {
    return bigArray.length;
  };
}

const fn = createHeavyClosure();
// bigArray can't be GC'd as long as fn exists
```

> **Best practice:** If you only need part of the data, extract it before creating the closure:

```js
function createLightClosure() {
  const bigArray = new Array(1000000).fill("data");
  const length = bigArray.length; // Extract what you need

  return function () {
    return length; // Only closes over the number, not the array
  };
}
```

---

## Closure vs `this`

Closures capture **variables** from the lexical scope. `this` is different — it's determined by how the function is **called**, not where it's defined (except for arrow functions).

```js
const obj = {
  name: "Alice",
  greet() {
    // Regular function — `this` depends on call site
    setTimeout(function () {
      console.log(this.name); // undefined (or global in non-strict)
    }, 100);

    // Arrow function — `this` is lexically inherited (closure-like)
    setTimeout(() => {
      console.log(this.name); // "Alice" ✅
    }, 100);
  },
};

obj.greet();
```

---

## Key Takeaways

- **Lexical scope** means scope is determined by code position at write time.
- A **closure** = a function + its outer lexical environment.
- Closures capture **references**, not values — they see the latest value of closed-over variables.
- The classic `var` in a loop pitfall happens because `var` is function-scoped; use `let` instead.
- Closures enable: data privacy, currying, partial application, memoization, module pattern.
- Be mindful of **memory** — closures can prevent garbage collection of large objects.

---

## Related Notes

- [[This-Keyword]] — How `this` differs from closure-based variable access
- [[Event-Loop]] — Closures interact with the event loop in setTimeout/Promise callbacks
- [[Memory-Management]] — Closures and garbage collection
- [[Prototypal-Inheritance]] — Class methods vs closure-based private data
