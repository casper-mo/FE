# Proxy and Reflect API

## Overview

**Proxy** lets you intercept and customize fundamental operations on objects (property access, assignment, function calls, etc.). **Reflect** provides methods that mirror those operations with proper default behavior. Together, they enable powerful metaprogramming patterns like validation, logging, reactive systems, and access control.

---

## What Is a Proxy?

A Proxy wraps a **target** object and intercepts operations via a **handler** object containing **traps** (interceptor methods).

```js
const target = { name: "Alice", age: 25 };

const handler = {
  get(target, prop, receiver) {
    console.log(`Getting "${prop}"`);
    return target[prop];
  },
  set(target, prop, value, receiver) {
    console.log(`Setting "${prop}" to ${value}`);
    target[prop] = value;
    return true; // Must return true to indicate success
  },
};

const proxy = new Proxy(target, handler);

proxy.name; // Logs: Getting "name" → "Alice"
proxy.age = 30; // Logs: Setting "age" to 30
```

---

## Trap Handlers

### `get(target, property, receiver)`

Intercepts property reads.

```js
const handler = {
  get(target, prop) {
    if (prop in target) {
      return target[prop];
    }
    return `Property "${prop}" not found`;
  },
};

const obj = new Proxy({ x: 1, y: 2 }, handler);
console.log(obj.x); // 1
console.log(obj.z); // "Property "z" not found"
```

### `set(target, property, value, receiver)`

Intercepts property writes. Must return `true` (success) or `false`/throw (failure).

```js
const handler = {
  set(target, prop, value) {
    if (prop === "age" && typeof value !== "number") {
      throw new TypeError("Age must be a number");
    }
    if (prop === "age" && (value < 0 || value > 150)) {
      throw new RangeError("Age must be 0-150");
    }
    target[prop] = value;
    return true;
  },
};

const person = new Proxy({}, handler);
person.age = 25; // ✅
person.age = -5; // ❌ RangeError
person.age = "old"; // ❌ TypeError
```

### `has(target, property)`

Intercepts the `in` operator.

```js
const handler = {
  has(target, prop) {
    if (prop.startsWith("_")) {
      return false; // Hide "private" properties
    }
    return prop in target;
  },
};

const obj = new Proxy({ _secret: "hidden", name: "Alice" }, handler);
console.log("name" in obj); // true
console.log("_secret" in obj); // false (hidden!)
```

### `deleteProperty(target, property)`

Intercepts `delete` operator.

```js
const handler = {
  deleteProperty(target, prop) {
    if (prop.startsWith("_")) {
      throw new Error(`Cannot delete private property "${prop}"`);
    }
    delete target[prop];
    return true;
  },
};

const obj = new Proxy({ _id: 1, name: "Alice" }, handler);
delete obj.name; // ✅
delete obj._id; // ❌ Error: Cannot delete private property "_id"
```

### `apply(target, thisArg, argumentsList)`

Intercepts function calls (only for function targets).

```js
function sum(a, b) {
  return a + b;
}

const handler = {
  apply(target, thisArg, args) {
    console.log(`Called with args: ${args}`);
    const result = target.apply(thisArg, args);
    console.log(`Result: ${result}`);
    return result;
  },
};

const proxiedSum = new Proxy(sum, handler);
proxiedSum(1, 2);
// "Called with args: 1,2"
// "Result: 3"
```

### Other Common Traps

| Trap | Intercepts |
|------|-----------|
| `construct(target, args)` | `new` operator |
| `getPrototypeOf(target)` | `Object.getPrototypeOf()` |
| `setPrototypeOf(target, proto)` | `Object.setPrototypeOf()` |
| `ownKeys(target)` | `Object.keys()`, `for...in` |
| `getOwnPropertyDescriptor(target, prop)` | `Object.getOwnPropertyDescriptor()` |
| `defineProperty(target, prop, descriptor)` | `Object.defineProperty()` |
| `isExtensible(target)` | `Object.isExtensible()` |
| `preventExtensions(target)` | `Object.preventExtensions()` |

---

## Reflect API

`Reflect` provides static methods that correspond to each Proxy trap, implementing the default behavior.

### Why Use Reflect?

1. **Consistent return values** — `Reflect.set()` returns `true/false` instead of throwing.
2. **Proper `this` handling** — `Reflect.get(target, prop, receiver)` respects the receiver.
3. **Default behavior in traps** — forward operations cleanly.

```js
// Without Reflect — manual forwarding
const handler = {
  get(target, prop) {
    return target[prop]; // Doesn't handle getters/receivers correctly
  },
};

// With Reflect — proper forwarding
const betterHandler = {
  get(target, prop, receiver) {
    console.log(`Accessing: ${prop}`);
    return Reflect.get(target, prop, receiver); // Handles everything correctly
  },
  set(target, prop, value, receiver) {
    console.log(`Setting: ${prop} = ${value}`);
    return Reflect.set(target, prop, value, receiver);
  },
};
```

### Reflect Methods

```js
const obj = { a: 1 };

Reflect.get(obj, "a"); // 1
Reflect.set(obj, "b", 2); // true
Reflect.has(obj, "a"); // true
Reflect.deleteProperty(obj, "a"); // true
Reflect.ownKeys(obj); // ["b"]
Reflect.defineProperty(obj, "c", { value: 3 }); // true
Reflect.getPrototypeOf(obj); // Object.prototype
Reflect.apply(Math.max, null, [1, 2, 3]); // 3
Reflect.construct(Date, [2025, 0, 1]); // Date object
```

---

## Practical Examples

### 1. Validation Layer

```js
function createValidated(schema) {
  return new Proxy(
    {},
    {
      set(target, prop, value) {
        const validator = schema[prop];
        if (validator && !validator(value)) {
          throw new TypeError(`Invalid value for "${prop}": ${value}`);
        }
        return Reflect.set(target, prop, value);
      },
    }
  );
}

const user = createValidated({
  name: (v) => typeof v === "string" && v.length > 0,
  age: (v) => typeof v === "number" && v >= 0 && v <= 150,
  email: (v) => typeof v === "string" && v.includes("@"),
});

user.name = "Alice"; // ✅
user.age = 25; // ✅
user.email = "not-an-email"; // ❌ TypeError
```

### 2. Logging / Debugging Proxy

```js
function createLogger(target, label = "Object") {
  return new Proxy(target, {
    get(target, prop, receiver) {
      const value = Reflect.get(target, prop, receiver);
      console.log(`[${label}] GET ${String(prop)} → ${JSON.stringify(value)}`);
      return value;
    },
    set(target, prop, value, receiver) {
      console.log(`[${label}] SET ${String(prop)} = ${JSON.stringify(value)}`);
      return Reflect.set(target, prop, value, receiver);
    },
    deleteProperty(target, prop) {
      console.log(`[${label}] DELETE ${String(prop)}`);
      return Reflect.deleteProperty(target, prop);
    },
  });
}

const config = createLogger({ theme: "dark", lang: "en" }, "Config");
config.theme; // [Config] GET theme → "dark"
config.lang = "fr"; // [Config] SET lang = "fr"
delete config.theme; // [Config] DELETE theme
```

### 3. Reactive System (Vue-like Reactivity)

```js
const subscribers = new Map();
let activeEffect = null;

function reactive(target) {
  return new Proxy(target, {
    get(target, prop, receiver) {
      // Track dependency
      if (activeEffect) {
        if (!subscribers.has(prop)) {
          subscribers.set(prop, new Set());
        }
        subscribers.get(prop).add(activeEffect);
      }
      return Reflect.get(target, prop, receiver);
    },
    set(target, prop, value, receiver) {
      const result = Reflect.set(target, prop, value, receiver);
      // Trigger effects
      if (subscribers.has(prop)) {
        subscribers.get(prop).forEach((effect) => effect());
      }
      return result;
    },
  });
}

function watchEffect(fn) {
  activeEffect = fn;
  fn(); // Run once to establish dependencies
  activeEffect = null;
}

// Usage
const state = reactive({ count: 0, name: "Alice" });

watchEffect(() => {
  console.log(`Count is: ${state.count}`);
});

state.count = 1; // Automatically logs: "Count is: 1"
state.count = 2; // Automatically logs: "Count is: 2"
```

### 4. Negative Array Indexing

```js
function createNegativeArray(arr) {
  return new Proxy(arr, {
    get(target, prop, receiver) {
      const index = Number(prop);
      if (!isNaN(index) && index < 0) {
        return Reflect.get(target, target.length + index, receiver);
      }
      return Reflect.get(target, prop, receiver);
    },
  });
}

const arr = createNegativeArray([1, 2, 3, 4, 5]);
console.log(arr[-1]); // 5
console.log(arr[-2]); // 4
console.log(arr[0]); // 1
```

### 5. Default Values / Auto-Vivification

```js
function createDeepObject() {
  const handler = {
    get(target, prop) {
      if (!(prop in target)) {
        target[prop] = new Proxy({}, handler); // Auto-create nested objects
      }
      return target[prop];
    },
  };
  return new Proxy({}, handler);
}

const config = createDeepObject();
config.database.host.primary = "localhost";
// No errors! Intermediate objects are auto-created
console.log(config.database.host.primary); // "localhost"
```

### 6. Observable Object (Change Detection)

```js
function createObservable(target, onChange) {
  return new Proxy(target, {
    set(target, prop, value, receiver) {
      const oldValue = target[prop];
      const result = Reflect.set(target, prop, value, receiver);
      if (oldValue !== value) {
        onChange(prop, oldValue, value);
      }
      return result;
    },
    deleteProperty(target, prop) {
      const oldValue = target[prop];
      const result = Reflect.deleteProperty(target, prop);
      onChange(prop, oldValue, undefined);
      return result;
    },
  });
}

const data = createObservable({ x: 1, y: 2 }, (prop, oldVal, newVal) => {
  console.log(`${prop}: ${oldVal} → ${newVal}`);
});

data.x = 10; // "x: 1 → 10"
data.z = 30; // "z: undefined → 30"
delete data.y; // "y: 2 → undefined"
```

---

## Revocable Proxies

`Proxy.revocable()` creates a proxy that can be disabled:

```js
const { proxy, revoke } = Proxy.revocable(
  { name: "Alice" },
  {
    get(target, prop) {
      return Reflect.get(target, prop);
    },
  }
);

console.log(proxy.name); // "Alice"

revoke(); // Disable the proxy permanently

proxy.name; // TypeError: Cannot perform 'get' on a proxy that has been revoked
```

> **Use case:** Grant temporary access to an object, then revoke it (e.g., session-based access).

---

## Limitations

1. **Performance** — Proxies add overhead to every operation. Don't use in hot paths.
2. **Identity** — `proxy !== target`. This can break `===` checks and WeakMap lookups.
3. **Internal slots** — Some built-in objects (Map, Set, Date, Promise) use internal slots that Proxy can't intercept directly.

```js
// ❌ This won't work out of the box with Map
const map = new Map();
const proxiedMap = new Proxy(map, {});
proxiedMap.set("key", "value"); // TypeError: Method Map.prototype.set called on incompatible receiver

// ✅ Fix: bind methods to the original target
const proxiedMap2 = new Proxy(map, {
  get(target, prop, receiver) {
    const value = Reflect.get(target, prop, receiver);
    if (typeof value === "function") {
      return value.bind(target);
    }
    return value;
  },
});
proxiedMap2.set("key", "value"); // ✅ Works!
```

4. **Non-configurable properties** — Proxy traps must be consistent with the target's property descriptors.

---

## Key Takeaways

- **Proxy** intercepts 13+ fundamental operations on objects via trap handlers.
- **Reflect** provides the default implementation for each trap — always use it to forward operations.
- Use Proxies for: validation, logging, reactivity, access control, default values.
- **Revocable proxies** allow temporary access that can be cut off.
- **Limitations:** performance overhead, identity issues, internal slots on built-ins.
- Proxy is what powers reactivity in Vue 3, MobX, and similar libraries.

---

## Related Notes

- [[Prototypal-Inheritance]] — Proxy can intercept prototype chain lookups
- [[WeakMap-WeakSet-WeakRef]] — Use WeakMap to store metadata about proxied objects
- [[This-Keyword]] — `this` inside trap handlers and receiver parameter
- [[Generators-Iterators]] — Proxy can intercept iterator protocol
