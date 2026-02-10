# State Machines in React (XState)

## Overview

**State machines** are a formal way to model system behavior as a finite set of **states**, **events**, and **transitions**. They make complex UI logic predictable by making **impossible states impossible**.

---

## What Are State Machines?

A state machine has:
- **States** — finite set of named states (idle, loading, success, error)
- **Events** — things that can happen (FETCH, RESOLVE, REJECT)
- **Transitions** — rules for moving between states based on events

```
           FETCH           RESOLVE
  idle ──────────► loading ──────────► success
                     │
                     │ REJECT
                     ▼
                   error ──────────► idle
                          RETRY
```

### Why State Machines?

Traditional state management can lead to **impossible states**:

```tsx
// ❌ Boolean soup — these can conflict
const [isLoading, setIsLoading] = useState(false);
const [isError, setIsError] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
// What if isLoading AND isError are both true? Impossible state!

// ✅ State machine — only one state at a time
type State = "idle" | "loading" | "success" | "error";
const [state, setState] = useState<State>("idle");
// Can never be loading AND error simultaneously
```

> [!tip] The Core Principle
> State machines eliminate **impossible states** and **impossible transitions**. The machine defines exactly which states exist and how to move between them.

---

## XState Basics

[XState](https://xstate.js.org/) is the most popular state machine library for JavaScript/React.

### Installation

```bash
npm install xstate @xstate/react
```

### Creating a Machine

```tsx
import { createMachine } from "xstate";

const fetchMachine = createMachine({
  id: "fetch",
  initial: "idle",
  context: {
    data: null as any,
    error: null as string | null,
  },
  states: {
    idle: {
      on: {
        FETCH: "loading",
      },
    },
    loading: {
      invoke: {
        src: "fetchData",
        onDone: {
          target: "success",
          actions: ({ context, event }) => {
            context.data = event.output;
          },
        },
        onError: {
          target: "error",
          actions: ({ context, event }) => {
            context.error = event.error.message;
          },
        },
      },
    },
    success: {
      on: {
        REFRESH: "loading",
      },
    },
    error: {
      on: {
        RETRY: "loading",
      },
    },
  },
});
```

### Using in React with `useMachine`

```tsx
import { useMachine } from "@xstate/react";

function DataFetcher({ url }: { url: string }) {
  const [state, send] = useMachine(fetchMachine, {
    actors: {
      fetchData: async () => {
        const response = await fetch(url);
        if (!response.ok) throw new Error("Fetch failed");
        return response.json();
      },
    },
  });

  return (
    <div>
      {state.matches("idle") && (
        <button onClick={() => send({ type: "FETCH" })}>Load Data</button>
      )}

      {state.matches("loading") && <Spinner />}

      {state.matches("success") && (
        <div>
          <pre>{JSON.stringify(state.context.data, null, 2)}</pre>
          <button onClick={() => send({ type: "REFRESH" })}>Refresh</button>
        </div>
      )}

      {state.matches("error") && (
        <div>
          <p className="text-red-500">{state.context.error}</p>
          <button onClick={() => send({ type: "RETRY" })}>Retry</button>
        </div>
      )}
    </div>
  );
}
```

---

## Example: Multi-Step Form

```tsx
import { createMachine } from "xstate";
import { useMachine } from "@xstate/react";

interface FormContext {
  personalInfo: { name: string; email: string } | null;
  address: { street: string; city: string; zip: string } | null;
  payment: { cardNumber: string; expiry: string } | null;
}

const formMachine = createMachine({
  id: "checkoutForm",
  initial: "personalInfo",
  context: {
    personalInfo: null,
    address: null,
    payment: null,
  } as FormContext,
  states: {
    personalInfo: {
      on: {
        NEXT: {
          target: "address",
          actions: ({ context, event }) => {
            context.personalInfo = event.data;
          },
        },
      },
    },
    address: {
      on: {
        NEXT: {
          target: "payment",
          actions: ({ context, event }) => {
            context.address = event.data;
          },
        },
        BACK: "personalInfo",
      },
    },
    payment: {
      on: {
        SUBMIT: "submitting",
        BACK: "address",
      },
    },
    submitting: {
      invoke: {
        src: "submitOrder",
        onDone: "success",
        onError: "payment", // Go back to payment on failure
      },
    },
    success: {
      type: "final",
    },
  },
});

function CheckoutForm() {
  const [state, send] = useMachine(formMachine, {
    actors: {
      submitOrder: async ({ context }) => {
        const response = await fetch("/api/order", {
          method: "POST",
          body: JSON.stringify(context),
        });
        return response.json();
      },
    },
  });

  const currentStep = state.value as string;
  const steps = ["personalInfo", "address", "payment"];
  const currentIndex = steps.indexOf(currentStep);

  return (
    <div>
      {/* Progress indicator */}
      <div className="flex gap-2 mb-6">
        {steps.map((step, i) => (
          <div
            key={step}
            className={`h-2 flex-1 rounded ${
              i <= currentIndex ? "bg-blue-500" : "bg-gray-200"
            }`}
          />
        ))}
      </div>

      {state.matches("personalInfo") && (
        <PersonalInfoForm
          defaultValues={state.context.personalInfo}
          onSubmit={(data) => send({ type: "NEXT", data })}
        />
      )}

      {state.matches("address") && (
        <AddressForm
          defaultValues={state.context.address}
          onSubmit={(data) => send({ type: "NEXT", data })}
          onBack={() => send({ type: "BACK" })}
        />
      )}

      {state.matches("payment") && (
        <PaymentForm
          onSubmit={() => send({ type: "SUBMIT" })}
          onBack={() => send({ type: "BACK" })}
        />
      )}

      {state.matches("submitting") && <Spinner />}

      {state.matches("success") && (
        <div className="text-center">
          <h2>Order Placed! ✓</h2>
        </div>
      )}
    </div>
  );
}
```

---

## Example: Authentication Flow

```tsx
const authMachine = createMachine({
  id: "auth",
  initial: "checking",
  context: {
    user: null as User | null,
    error: null as string | null,
  },
  states: {
    checking: {
      invoke: {
        src: "checkSession",
        onDone: {
          target: "authenticated",
          actions: ({ context, event }) => {
            context.user = event.output;
          },
        },
        onError: "unauthenticated",
      },
    },
    unauthenticated: {
      on: {
        LOGIN: "loggingIn",
      },
    },
    loggingIn: {
      invoke: {
        src: "loginUser",
        input: ({ event }) => event,
        onDone: {
          target: "authenticated",
          actions: ({ context, event }) => {
            context.user = event.output;
            context.error = null;
          },
        },
        onError: {
          target: "unauthenticated",
          actions: ({ context, event }) => {
            context.error = event.error.message;
          },
        },
      },
    },
    authenticated: {
      on: {
        LOGOUT: {
          target: "unauthenticated",
          actions: ({ context }) => {
            context.user = null;
          },
        },
      },
    },
  },
});
```

---

## Visualizing with XState Inspector

XState has a visual **inspector** that lets you see your state machine in real-time:

### Setup

```bash
npm install @xstate/inspect
```

```tsx
// main.tsx — call before any machines are created
import { inspect } from "@xstate/inspect";

if (process.env.NODE_ENV === "development") {
  inspect({
    iframe: false, // Opens in a new tab
    url: "https://stately.ai/viz",
  });
}
```

### Stately Visual Editor

Visit [stately.ai/editor](https://stately.ai/editor) to:
- **Visually design** state machines with drag and drop
- **Simulate** transitions
- **Export** to XState code
- **Share** machines with your team

> [!tip] The Stately Editor is the best way to design and debug complex state machines. Design visually, export to code.

---

## When to Use State Machines

### Good Fit

- **Multi-step forms** — clear sequence with back/forward navigation
- **Authentication flows** — login, logout, session checking
- **Modals/Wizards** — open, close, confirm states
- **Async operations** — loading, success, error, retry
- **Complex UI interactions** — drag and drop, drawing tools
- **Workflows** — approval processes, order status

### Not Needed

- Simple boolean toggles
- Basic forms with one state
- Simple CRUD without complex transitions
- When `useReducer` with a simple reducer is sufficient

---

## XState vs useReducer

```tsx
// useReducer — good for simpler state + actions
function reducer(state, action) {
  switch (action.type) {
    case "FETCH":
      return { ...state, status: "loading" };
    case "SUCCESS":
      return { status: "success", data: action.data };
    case "ERROR":
      return { status: "error", error: action.error };
    // ⚠️ Nothing prevents dispatching SUCCESS when status is "idle"
  }
}

// XState — enforces valid transitions
// You CANNOT transition from "idle" to "success" directly
// The machine defines the only valid paths
```

---

## Key Takeaways

1. State machines model behavior as **states**, **events**, and **transitions**
2. They **eliminate impossible states** — only one state at a time, only valid transitions
3. XState provides `createMachine` for defining machines and `useMachine` for React
4. Use the **Stately visual editor** to design and debug machines
5. Best for: **multi-step flows**, **auth**, **complex async**, **workflows**
6. Overkill for: simple toggles, basic forms, standard CRUD
7. The `invoke` property handles **async side effects** (API calls) within the machine
8. XState machines are **framework-agnostic** — the same machine works with React, Vue, Svelte, or vanilla JS
