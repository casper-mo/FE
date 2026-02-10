# Broadcast Channel for Cross-Tab Communication

## Overview

The `BroadcastChannel` API enables **simple communication between browsing contexts** (tabs, windows, iframes) of the **same origin**. It's like a pub/sub system for browser tabs.

> [!note]
> `BroadcastChannel` only works between contexts of the **same origin** (protocol + host + port). It's simpler than `SharedWorker` or `localStorage` events for cross-tab messaging.

---

## Basic API

```typescript
// Create a channel (same name = same channel)
const channel = new BroadcastChannel("my-app");

// Send a message to all other tabs
channel.postMessage({ type: "THEME_CHANGED", theme: "dark" });

// Receive messages from other tabs
channel.onmessage = (event: MessageEvent) => {
  console.log("Received:", event.data);
};

// Error handling
channel.onmessageerror = (event) => {
  console.error("Message error:", event);
};

// Close the channel when done
channel.close();
```

> [!tip]
> Messages are received by **all other** contexts listening on the same channel name. The sender does NOT receive its own message.

---

## Use Cases

### 1. Auth State Sync (Logout Across Tabs)

```typescript
// auth-channel.ts
const authChannel = new BroadcastChannel("auth");

// When user logs out in one tab
function logout() {
  clearSession();
  authChannel.postMessage({ type: "LOGOUT" });
  window.location.href = "/login";
}

// When user logs in
function login(token: string) {
  setSession(token);
  authChannel.postMessage({ type: "LOGIN", token });
}

// Listen in all tabs
authChannel.onmessage = (event: MessageEvent) => {
  switch (event.data.type) {
    case "LOGOUT":
      clearSession();
      window.location.href = "/login";
      break;
    case "LOGIN":
      setSession(event.data.token);
      window.location.reload();
      break;
  }
};
```

### 2. Theme Sync Across Tabs

```typescript
const themeChannel = new BroadcastChannel("theme");

function setTheme(theme: "light" | "dark") {
  document.documentElement.dataset.theme = theme;
  localStorage.setItem("theme", theme);
  themeChannel.postMessage({ type: "THEME_CHANGE", theme });
}

themeChannel.onmessage = (event: MessageEvent) => {
  if (event.data.type === "THEME_CHANGE") {
    document.documentElement.dataset.theme = event.data.theme;
    localStorage.setItem("theme", event.data.theme);
  }
};
```

### 3. Data Invalidation (Cache Busting)

```typescript
const dataChannel = new BroadcastChannel("data-sync");

// When data is updated in one tab
async function updateProduct(id: string, data: object) {
  await fetch(`/api/products/${id}`, {
    method: "PUT",
    body: JSON.stringify(data),
  });

  // Tell other tabs to refetch
  dataChannel.postMessage({
    type: "DATA_INVALIDATED",
    entity: "product",
    id,
  });
}

// Other tabs listen and refetch
dataChannel.onmessage = (event: MessageEvent) => {
  if (event.data.type === "DATA_INVALIDATED") {
    // If using React Query / TanStack Query
    queryClient.invalidateQueries({
      queryKey: [event.data.entity, event.data.id],
    });
  }
};
```

---

## React Hook

```tsx
import { useEffect, useCallback, useRef } from "react";

function useBroadcastChannel<T>(
  channelName: string,
  onMessage: (data: T) => void,
) {
  const channelRef = useRef<BroadcastChannel | null>(null);

  useEffect(() => {
    const channel = new BroadcastChannel(channelName);
    channelRef.current = channel;

    channel.onmessage = (event: MessageEvent<T>) => {
      onMessage(event.data);
    };

    return () => {
      channel.close();
      channelRef.current = null;
    };
  }, [channelName, onMessage]);

  const postMessage = useCallback((data: T) => {
    channelRef.current?.postMessage(data);
  }, []);

  return { postMessage };
}

// Usage: Auth sync
type AuthMessage = { type: "LOGIN"; token: string } | { type: "LOGOUT" };

function useAuthSync() {
  const handleMessage = useCallback((message: AuthMessage) => {
    if (message.type === "LOGOUT") {
      // Clear local auth state and redirect
      clearAuth();
      window.location.href = "/login";
    }
  }, []);

  const { postMessage } = useBroadcastChannel<AuthMessage>(
    "auth",
    handleMessage,
  );

  const broadcastLogout = useCallback(() => {
    postMessage({ type: "LOGOUT" });
  }, [postMessage]);

  return { broadcastLogout };
}
```

---

## Fallback with localStorage Events

For browsers that don't support `BroadcastChannel`:

```typescript
class CrossTabChannel<T = unknown> {
  private channel: BroadcastChannel | null = null;
  private channelName: string;
  private listeners: ((data: T) => void)[] = [];

  constructor(name: string) {
    this.channelName = name;

    if ("BroadcastChannel" in window) {
      this.channel = new BroadcastChannel(name);
      this.channel.onmessage = (e) => this.notifyListeners(e.data);
    } else {
      // Fallback: localStorage events
      window.addEventListener("storage", (e) => {
        if (e.key === `channel_${name}` && e.newValue) {
          this.notifyListeners(JSON.parse(e.newValue));
        }
      });
    }
  }

  postMessage(data: T) {
    if (this.channel) {
      this.channel.postMessage(data);
    } else {
      // Fallback: write to localStorage (triggers storage event in other tabs)
      localStorage.setItem(`channel_${this.channelName}`, JSON.stringify(data));
      // Remove immediately — we only use it for the event
      localStorage.removeItem(`channel_${this.channelName}`);
    }
  }

  onMessage(callback: (data: T) => void) {
    this.listeners.push(callback);
  }

  private notifyListeners(data: T) {
    this.listeners.forEach((fn) => fn(data));
  }

  close() {
    this.channel?.close();
    this.listeners = [];
  }
}

// Usage
const channel = new CrossTabChannel<{ type: string }>("my-channel");
channel.onMessage((data) => console.log("Received:", data));
channel.postMessage({ type: "SYNC" });
```

> [!note]
> The localStorage fallback works by temporarily writing a value (triggering the `storage` event in other tabs) and immediately removing it.

---

## BroadcastChannel vs Alternatives

| Feature          | BroadcastChannel | localStorage Events | SharedWorker |
| ---------------- | ---------------- | ------------------- | ------------ |
| Simplicity       | ✅ Simple        | ✅ Simple           | ❌ Complex   |
| Structured data  | ✅ Any cloneable | ❌ Strings only     | ✅ Any       |
| Works in workers | ✅ Yes           | ❌ No               | ✅ Yes       |
| Browser support  | Good             | ✅ Universal        | Moderate     |
| Bidirectional    | ✅ Yes           | ⚠️ One-way events   | ✅ Yes       |

---

## Key Takeaways

- `BroadcastChannel` is the simplest cross-tab communication API
- Same channel name = same channel (like a pub/sub topic)
- Sender does **not** receive its own messages
- Use for **auth sync**, **theme sync**, **cache invalidation**
- Provide a **localStorage fallback** for wider browser support
- Always `close()` the channel when the component unmounts
