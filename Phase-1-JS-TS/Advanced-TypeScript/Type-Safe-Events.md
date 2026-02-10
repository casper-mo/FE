# Type-Safe Event Emitters and Pub/Sub Patterns

> [!info] Core Concept
> By combining generics with mapped types, you can build event systems where the **event names** and their **payload types** are fully checked at compile time.

---

## Typing an EventEmitter with Generics

### Basic Typed EventEmitter

```ts
type EventMap = Record<string, any>;

type EventHandler<T = any> = (payload: T) => void;

class TypedEventEmitter<TEvents extends EventMap> {
  private listeners: {
    [K in keyof TEvents]?: EventHandler<TEvents[K]>[];
  } = {};

  on<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): void {
    if (!this.listeners[event]) {
      this.listeners[event] = [];
    }
    this.listeners[event]!.push(handler);
  }

  off<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): void {
    const handlers = this.listeners[event];
    if (handlers) {
      this.listeners[event] = handlers.filter((h) => h !== handler) as any;
    }
  }

  emit<K extends keyof TEvents>(event: K, payload: TEvents[K]): void {
    const handlers = this.listeners[event];
    if (handlers) {
      handlers.forEach((handler) => handler(payload));
    }
  }

  once<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): void {
    const wrapper = (payload: TEvents[K]) => {
      handler(payload);
      this.off(event, wrapper);
    };
    this.on(event, wrapper);
  }
}
```

---

## Type-Safe Custom Events Map

Define your events as an interface — keys are event names, values are payload types:

```ts
interface AppEvents {
  "user:login": { userId: string; email: string; timestamp: Date };
  "user:logout": { userId: string };
  "cart:add": { productId: string; quantity: number; price: number };
  "cart:remove": { productId: string };
  "cart:clear": void;
  "notification:show": { message: string; type: "success" | "error" | "info" };
  "theme:change": { theme: "light" | "dark" };
}

const emitter = new TypedEventEmitter<AppEvents>();

// ✅ Fully typed!
emitter.on("user:login", (payload) => {
  console.log(payload.userId);  // string
  console.log(payload.email);   // string
});

emitter.on("cart:add", (payload) => {
  console.log(payload.productId); // string
  console.log(payload.quantity);  // number
});

// ✅ Emit with correct payload
emitter.emit("user:login", {
  userId: "123",
  email: "a@b.com",
  timestamp: new Date(),
});

// ❌ Type errors:
// emitter.on("unknown:event", () => {}); // event doesn't exist
// emitter.emit("cart:add", { productId: "1" }); // missing quantity, price
```

---

## Building a Type-Safe Pub/Sub System

A more complete pub/sub with subscription management:

```ts
type Unsubscribe = () => void;

interface PubSub<TEvents extends EventMap> {
  publish<K extends keyof TEvents>(event: K, payload: TEvents[K]): void;
  subscribe<K extends keyof TEvents>(
    event: K,
    handler: EventHandler<TEvents[K]>
  ): Unsubscribe;
  subscribeAll(handler: <K extends keyof TEvents>(event: K, payload: TEvents[K]) => void): Unsubscribe;
  clear(): void;
}

function createPubSub<TEvents extends EventMap>(): PubSub<TEvents> {
  const listeners = new Map<keyof TEvents, Set<EventHandler>>();
  const globalListeners = new Set<(event: any, payload: any) => void>();

  return {
    publish<K extends keyof TEvents>(event: K, payload: TEvents[K]) {
      // Notify specific listeners
      const handlers = listeners.get(event);
      if (handlers) {
        handlers.forEach((handler) => handler(payload));
      }
      // Notify global listeners
      globalListeners.forEach((handler) => handler(event, payload));
    },

    subscribe<K extends keyof TEvents>(
      event: K,
      handler: EventHandler<TEvents[K]>
    ): Unsubscribe {
      if (!listeners.has(event)) {
        listeners.set(event, new Set());
      }
      listeners.get(event)!.add(handler);

      return () => {
        listeners.get(event)?.delete(handler);
      };
    },

    subscribeAll(handler) {
      globalListeners.add(handler);
      return () => globalListeners.delete(handler);
    },

    clear() {
      listeners.clear();
      globalListeners.clear();
    },
  };
}

// Usage
interface StoreEvents {
  "state:changed": { path: string; value: unknown };
  "error:occurred": { error: Error; context: string };
  "analytics:track": { event: string; properties?: Record<string, unknown> };
}

const bus = createPubSub<StoreEvents>();

const unsub = bus.subscribe("state:changed", (payload) => {
  console.log(`${payload.path} changed to`, payload.value);
});

bus.publish("state:changed", { path: "user.name", value: "Ahmed" });

// Clean up
unsub();
```

---

## Typing DOM Events

TypeScript has built-in types for DOM events:

```ts
// Element event listeners
const button = document.querySelector("button")!;

// TypeScript infers MouseEvent from "click"
button.addEventListener("click", (event) => {
  event.clientX; // number
  event.clientY; // number
});

// TypeScript infers KeyboardEvent from "keydown"
document.addEventListener("keydown", (event) => {
  event.key;  // string
  event.code; // string
});

// Custom event typing
interface CustomEventMap {
  "app:ready": CustomEvent<{ version: string }>;
  "app:error": CustomEvent<{ error: Error }>;
}

// Extending WindowEventMap
declare global {
  interface WindowEventMap {
    "app:ready": CustomEvent<{ version: string }>;
    "app:error": CustomEvent<{ error: Error }>;
  }
}

// Now these are typed
window.addEventListener("app:ready", (event) => {
  event.detail.version; // string
});

// Dispatching
window.dispatchEvent(
  new CustomEvent("app:ready", {
    detail: { version: "1.0.0" },
  })
);
```

### Creating a Typed DOM Event Wrapper

```ts
type DOMEventHandlers<T extends HTMLElement> = {
  [K in keyof HTMLElementEventMap as `on${Capitalize<K & string>}`]?: (
    this: T,
    event: HTMLElementEventMap[K]
  ) => void;
};

// Usage
type ButtonEvents = DOMEventHandlers<HTMLButtonElement>;
// {
//   onClick?: (this: HTMLButtonElement, event: MouseEvent) => void;
//   onKeydown?: (this: HTMLButtonElement, event: KeyboardEvent) => void;
//   onFocus?: (this: HTMLButtonElement, event: FocusEvent) => void;
//   ... all other events
// }
```

---

## Practical Patterns for React

### Type-Safe Custom Hook for Events

```ts
import { useEffect, useRef, useCallback } from "react";

function useEventEmitter<TEvents extends EventMap>() {
  const emitterRef = useRef(new TypedEventEmitter<TEvents>());

  const on = useCallback(<K extends keyof TEvents>(
    event: K,
    handler: EventHandler<TEvents[K]>
  ) => {
    emitterRef.current.on(event, handler);
    return () => emitterRef.current.off(event, handler);
  }, []);

  const emit = useCallback(<K extends keyof TEvents>(
    event: K,
    payload: TEvents[K]
  ) => {
    emitterRef.current.emit(event, payload);
  }, []);

  return { on, emit };
}

// Usage in component
interface ModalEvents {
  open: { id: string };
  close: void;
  confirm: { id: string; data: unknown };
}

function useModal() {
  const { on, emit } = useEventEmitter<ModalEvents>();

  const openModal = (id: string) => emit("open", { id });
  const closeModal = () => emit("close", undefined as void);

  return { on, openModal, closeModal };
}
```

### React Event Bus with Context

```ts
import React, { createContext, useContext, useEffect } from "react";

interface UIEvents {
  "sidebar:toggle": void;
  "modal:open": { name: string; props?: Record<string, unknown> };
  "modal:close": void;
  "toast:show": { message: string; type: "success" | "error" | "info" };
  "theme:toggle": void;
}

const EventBusContext = createContext<PubSub<UIEvents> | null>(null);

export function EventBusProvider({ children }: { children: React.ReactNode }) {
  const bus = React.useMemo(() => createPubSub<UIEvents>(), []);

  return (
    <EventBusContext.Provider value={bus}>
      {children}
    </EventBusContext.Provider>
  );
}

export function useEventBus() {
  const bus = useContext(EventBusContext);
  if (!bus) throw new Error("useEventBus must be used within EventBusProvider");
  return bus;
}

// Hook for subscribing with auto-cleanup
export function useEvent<K extends keyof UIEvents>(
  event: K,
  handler: EventHandler<UIEvents[K]>
) {
  const bus = useEventBus();

  useEffect(() => {
    const unsub = bus.subscribe(event, handler);
    return unsub;
  }, [bus, event, handler]);
}

// Component usage
function Sidebar() {
  const [open, setOpen] = React.useState(true);

  useEvent("sidebar:toggle", () => {
    setOpen((prev) => !prev);
  });

  return open ? <aside>Sidebar content</aside> : null;
}

function Header() {
  const bus = useEventBus();

  return (
    <button onClick={() => bus.publish("sidebar:toggle", undefined as void)}>
      Toggle Sidebar
    </button>
  );
}
```

---

## Key Takeaways

- Define events as an **interface/type map**: keys = event names, values = payload types
- Use **generics** on the emitter class so `on`, `off`, `emit` are all type-checked
- TypeScript auto-completes event names and checks payload shapes
- For DOM events, extend `WindowEventMap` or `HTMLElementEventMap` via declaration merging
- In React, wrap event emitters in hooks with `useEffect` cleanup to prevent memory leaks
- Type-safe pub/sub decouples components while keeping full type safety

> [!tip] When to Use This Pattern
> - Cross-component communication without prop drilling
> - Micro-frontends or decoupled modules
> - WebSocket message handling
> - Analytics event tracking
> - State change notifications
