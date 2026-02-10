# Prototypal Inheritance & The Prototype Chain

## Overview

JavaScript uses **prototypal inheritance** — objects can inherit directly from other objects. Unlike classical inheritance (Java, C++), there are no classes at the engine level. The `class` keyword is syntactic sugar over prototype-based delegation.

---

## How JavaScript Objects Delegate to Prototypes

Every JavaScript object has an internal link to another object called its **prototype**. When you access a property on an object, if the object doesn't have it, JavaScript looks at its prototype, then the prototype's prototype, and so on — this is the **prototype chain**.

```js
const animal = {
  eats: true,
  walk() {
    console.log("Animal walks");
  },
};

const rabbit = {
  jumps: true,
  __proto__: animal, // rabbit inherits from animal
};

console.log(rabbit.jumps); // true (own property)
console.log(rabbit.eats); // true (inherited from animal)
rabbit.walk(); // "Animal walks" (inherited)
```

---

## `__proto__` vs `prototype` vs `Object.getPrototypeOf()`

These three are commonly confused:

### `__proto__` (Accessor on every object)

- The **actual link** to the object's prototype.
- Every object has it (it's a getter/setter on `Object.prototype`).
- **Deprecated** for direct use — use `Object.getPrototypeOf()` / `Object.setPrototypeOf()` instead.

```js
const obj = {};
console.log(obj.__proto__ === Object.prototype); // true
```

### `prototype` (Property on functions only)

- Only **functions** (specifically constructor functions) have a `prototype` property.
- It's the object that will become the `__proto__` of instances created with `new`.

```js
function Dog(name) {
  this.name = name;
}

Dog.prototype.bark = function () {
  console.log(`${this.name} barks!`);
};

const rex = new Dog("Rex");
console.log(rex.__proto__ === Dog.prototype); // true
rex.bark(); // "Rex barks!"
```

### `Object.getPrototypeOf()` (The correct way)

```js
const parent = { greet: () => "hello" };
const child = Object.create(parent);

console.log(Object.getPrototypeOf(child) === parent); // true
```

### Summary Table

| Concept | What it is | Exists on |
|---------|-----------|-----------|
| `__proto__` | Link to the prototype object | Every object |
| `prototype` | Blueprint for instances created with `new` | Functions only |
| `Object.getPrototypeOf(obj)` | Standard way to get `__proto__` | Function call |

---

## The Prototype Chain Lookup

```js
const grandparent = {
  surname: "Smith",
  greet() {
    return `Hello, I'm a ${this.surname}`;
  },
};

const parent = Object.create(grandparent);
parent.firstName = "John";

const child = Object.create(parent);
child.age = 10;

// Chain: child → parent → grandparent → Object.prototype → null

console.log(child.age); // 10 (own property)
console.log(child.firstName); // "John" (from parent)
console.log(child.surname); // "Smith" (from grandparent)
console.log(child.greet()); // "Hello, I'm a Smith" (from grandparent)
console.log(child.toString()); // "[object Object]" (from Object.prototype)
```

### Visualizing the Chain

```
child
  ├── age: 10
  └── [[Prototype]] → parent
                        ├── firstName: "John"
                        └── [[Prototype]] → grandparent
                                              ├── surname: "Smith"
                                              ├── greet: [Function]
                                              └── [[Prototype]] → Object.prototype
                                                                    ├── toString()
                                                                    ├── hasOwnProperty()
                                                                    ├── ...
                                                                    └── [[Prototype]] → null
```

### Property Lookup Steps

1. Check the object itself.
2. Check `object.__proto__`.
3. Check `object.__proto__.__proto__`.
4. Continue until `null` is reached.
5. If not found → return `undefined`.

---

## `Object.create()` for Creating Objects

`Object.create(proto)` creates a new object with the specified prototype.

```js
const vehicle = {
  type: "vehicle",
  describe() {
    return `This is a ${this.type} with ${this.wheels} wheels`;
  },
};

const car = Object.create(vehicle);
car.type = "car";
car.wheels = 4;

const bike = Object.create(vehicle);
bike.type = "bike";
bike.wheels = 2;

console.log(car.describe()); // "This is a car with 4 wheels"
console.log(bike.describe()); // "This is a bike with 2 wheels"
```

### `Object.create(null)` — No Prototype

Creates a "pure dictionary" with NO prototype chain:

```js
const dict = Object.create(null);
dict.key = "value";

console.log(dict.toString); // undefined — no prototype!
console.log("key" in dict); // true
console.log("toString" in dict); // false — truly clean
```

> **Use case:** Safe dictionaries where you don't want inherited properties interfering (e.g., `toString`, `constructor`).

---

## Constructor Functions and `new`

Before `class`, this was the standard pattern:

```js
function Person(name, age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function () {
  return `Hi, I'm ${this.name}, ${this.age} years old`;
};

Person.prototype.isAdult = function () {
  return this.age >= 18;
};

const alice = new Person("Alice", 25);
const bob = new Person("Bob", 16);

console.log(alice.greet()); // "Hi, I'm Alice, 25 years old"
console.log(bob.isAdult()); // false
console.log(alice.__proto__ === Person.prototype); // true
```

### What `new` Does (4 Steps)

```js
// new Person("Alice", 25) is roughly equivalent to:
function simulateNew(Constructor, ...args) {
  // 1. Create a new empty object
  const obj = {};

  // 2. Set its prototype to Constructor.prototype
  Object.setPrototypeOf(obj, Constructor.prototype);

  // 3. Call the constructor with `this` = new object
  const result = Constructor.apply(obj, args);

  // 4. If constructor returns an object, use that; otherwise use obj
  return result instanceof Object ? result : obj;
}
```

---

## `class` Syntax as Syntactic Sugar

ES6 `class` is **syntactic sugar** over prototypal inheritance. Under the hood, it uses the exact same prototype mechanism.

```js
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return `${this.name} makes a sound`;
  }

  static create(name) {
    return new Animal(name);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Must call super() before using `this`
    this.breed = breed;
  }

  speak() {
    return `${this.name} barks`;
  }

  info() {
    return `${this.name} is a ${this.breed}`;
  }
}

const dog = new Dog("Rex", "Labrador");
console.log(dog.speak()); // "Rex barks"
console.log(dog.info()); // "Rex is a Labrador"
```

### Proof It's Prototypal

```js
console.log(typeof Animal); // "function" — not a special "class" type!
console.log(dog.__proto__ === Dog.prototype); // true
console.log(Dog.prototype.__proto__ === Animal.prototype); // true
console.log(Animal.prototype.__proto__ === Object.prototype); // true

// Methods live on the prototype, not the instance
console.log(dog.hasOwnProperty("speak")); // false
console.log(Dog.prototype.hasOwnProperty("speak")); // true
```

---

## Checking Prototypes and Properties

### `instanceof`

```js
console.log(dog instanceof Dog); // true
console.log(dog instanceof Animal); // true
console.log(dog instanceof Object); // true
```

### `hasOwnProperty()`

```js
console.log(dog.hasOwnProperty("name")); // true (own)
console.log(dog.hasOwnProperty("speak")); // false (inherited)
```

### `in` operator

```js
console.log("name" in dog); // true (own)
console.log("speak" in dog); // true (inherited — checks chain)
```

### `Object.keys()` vs `for...in`

```js
// Object.keys — own enumerable properties only
console.log(Object.keys(dog)); // ["name", "breed"]

// for...in — own + inherited enumerable properties
for (const key in dog) {
  console.log(key); // name, breed, speak, info
}

// Filter to own properties:
for (const key in dog) {
  if (dog.hasOwnProperty(key)) {
    console.log(key); // name, breed
  }
}
```

---

## Property Shadowing

When you set a property on an object, it **shadows** the same-named property on the prototype:

```js
const proto = { x: 10 };
const obj = Object.create(proto);

console.log(obj.x); // 10 (from proto)

obj.x = 20; // Creates own property — doesn't modify proto!
console.log(obj.x); // 20 (own property)
console.log(proto.x); // 10 (unchanged)

delete obj.x;
console.log(obj.x); // 10 (back to proto)
```

> **Gotcha with reference types:**

```js
const proto = { items: [1, 2, 3] };
const obj = Object.create(proto);

obj.items.push(4); // ⚠️ Modifies proto.items! (no shadowing — it's a mutation)
console.log(proto.items); // [1, 2, 3, 4]

obj.items = [5, 6]; // Now it shadows (assignment creates own property)
console.log(obj.items); // [5, 6]
console.log(proto.items); // [1, 2, 3, 4]
```

---

## Inheritance Patterns

### Composition over Inheritance

```js
// Instead of deep class hierarchies, compose behaviors:
const canFly = {
  fly() {
    return `${this.name} is flying`;
  },
};

const canSwim = {
  swim() {
    return `${this.name} is swimming`;
  },
};

const canWalk = {
  walk() {
    return `${this.name} is walking`;
  },
};

function createDuck(name) {
  return Object.assign({ name }, canFly, canSwim, canWalk);
}

function createPenguin(name) {
  return Object.assign({ name }, canSwim, canWalk);
}

const duck = createDuck("Donald");
console.log(duck.fly()); // "Donald is flying"
console.log(duck.swim()); // "Donald is swimming"

const penguin = createPenguin("Tux");
// penguin.fly() → TypeError (penguins can't fly!)
console.log(penguin.swim()); // "Tux is swimming"
```

---

## Common Pitfalls

### 1. Forgetting `new`

```js
function User(name) {
  this.name = name;
}

const user = User("Alice"); // Forgot `new`!
console.log(user); // undefined
console.log(globalThis.name); // "Alice" — polluted global! 🚨
```

### 2. Modifying `Object.prototype`

```js
// ⚠️ NEVER do this
Object.prototype.myMethod = function () {};
// Now every single object in your app has myMethod
```

### 3. Setting prototype in a loop

```js
// ⚠️ Object.setPrototypeOf is very slow — avoid in hot paths
// Prefer Object.create() for setting up prototype chains
```

---

## Key Takeaways

- JavaScript objects inherit from other objects via the **prototype chain**.
- `__proto__` is the actual link; `prototype` is a property on constructor functions; use `Object.getPrototypeOf()`.
- Property lookup walks up the chain until `null`.
- `Object.create(proto)` is the cleanest way to set up inheritance.
- `class` is syntactic sugar — it uses prototypes under the hood.
- Prefer **composition over inheritance** for complex behaviors.
- Property assignment **shadows** prototype properties; mutation does not.

---

## Related Notes

- [[This-Keyword]] — `this` behavior in prototype methods
- [[Closures]] — Alternative to prototype-based private data
- [[Module-Systems]] — How modules interact with prototypes
