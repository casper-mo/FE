# Web Storage: localStorage, sessionStorage, IndexedDB

## Overview

Web Storage APIs provide client-side data persistence. Choose the right one based on **size**, **persistence**, and **complexity** needs.

| Feature          | localStorage   | sessionStorage   | IndexedDB              |
| ---------------- | -------------- | ---------------- | ---------------------- |
| Storage limit    | ~5-10 MB       | ~5-10 MB         | 100s of MBs            |
| Persistence      | Until cleared  | Until tab closes | Until cleared          |
| API              | Sync key-value | Sync key-value   | Async, transactional   |
| Data types       | Strings only   | Strings only     | Any (structured clone) |
| Cross-tab access | ✅ Yes         | ❌ Same tab only | ✅ Yes                 |

---

## localStorage

Persists data across browser sessions (until manually cleared).

```typescript
// Set item
localStorage.setItem("theme", "dark");
localStorage.setItem("user", JSON.stringify({ id: 1, name: "Alice" }));

// Get item
const theme = localStorage.getItem("theme"); // 'dark' or null
const user = JSON.parse(localStorage.getItem("user") ?? "null");

// Remove item
localStorage.removeItem("theme");

// Clear all
localStorage.clear();

// Check storage size
const used = new Blob(Object.values(localStorage)).size;
console.log(`localStorage used: ${(used / 1024).toFixed(2)} KB`);
```

### Type-Safe Wrapper

```typescript
class TypedStorage<T extends Record<string, unknown>> {
  constructor(private prefix = "") {}

  set<K extends keyof T>(key: K, value: T[K]): void {
    localStorage.setItem(`${this.prefix}${String(key)}`, JSON.stringify(value));
  }

  get<K extends keyof T>(key: K): T[K] | null {
    const item = localStorage.getItem(`${this.prefix}${String(key)}`);
    if (item === null) return null;
    try {
      return JSON.parse(item) as T[K];
    } catch {
      return null;
    }
  }

  remove<K extends keyof T>(key: K): void {
    localStorage.removeItem(`${this.prefix}${String(key)}`);
  }
}

// Usage
interface AppStorage {
  theme: "light" | "dark";
  user: { id: number; name: string };
  lastVisit: string;
}

const storage = new TypedStorage<AppStorage>("app_");
storage.set("theme", "dark"); // ✅ Type-checked
storage.set("theme", "blue"); // ❌ Type error
const theme = storage.get("theme"); // 'light' | 'dark' | null
```

---

## sessionStorage

Identical API to localStorage, but data persists only for the **current tab session**.

```typescript
// Store temporary form data
sessionStorage.setItem("formDraft", JSON.stringify(formData));

// Restore on page reload
const draft = JSON.parse(sessionStorage.getItem("formDraft") ?? "{}");

// Store navigation state
sessionStorage.setItem("scrollPosition", String(window.scrollY));
```

> [!note]
> `sessionStorage` is unique per tab. Opening the same URL in a new tab creates a fresh `sessionStorage`.

---

## Storage Events — Cross-Tab Sync

When `localStorage` changes in one tab, other tabs receive a `storage` event.

```typescript
// Listen for storage changes from other tabs
window.addEventListener("storage", (event: StorageEvent) => {
  console.log({
    key: event.key, // Changed key
    oldValue: event.oldValue, // Previous value
    newValue: event.newValue, // New value
    url: event.url, // URL of the tab that changed it
    storageArea: event.storageArea, // localStorage or sessionStorage
  });

  // React to auth changes across tabs
  if (event.key === "auth_token" && !event.newValue) {
    // Token removed → user logged out in another tab
    window.location.href = "/login";
  }
});
```

> [!tip]
> The `storage` event fires only in **other tabs** — not in the tab that made the change. It's perfect for cross-tab synchronization.

---

## IndexedDB

A low-level API for storing **large amounts of structured data**, including files and blobs.

### Raw IndexedDB API

```typescript
function openDB(name: string, version = 1): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(name, version);

    request.onupgradeneeded = (event) => {
      const db = (event.target as IDBOpenDBRequest).result;
      // Create object stores (like tables)
      if (!db.objectStoreNames.contains("users")) {
        const store = db.createObjectStore("users", { keyPath: "id" });
        store.createIndex("email", "email", { unique: true });
        store.createIndex("name", "name", { unique: false });
      }
    };

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

// CRUD operations
async function addUser(db: IDBDatabase, user: User) {
  return new Promise<void>((resolve, reject) => {
    const tx = db.transaction("users", "readwrite");
    const store = tx.objectStore("users");
    const request = store.add(user);
    request.onsuccess = () => resolve();
    request.onerror = () => reject(request.error);
  });
}
```

### `idb` Library — Promise-based IndexedDB

```bash
npm install idb
```

```typescript
import { openDB, type IDBPDatabase } from "idb";

interface MyDB {
  users: {
    key: number;
    value: { id: number; name: string; email: string };
    indexes: { "by-email": string };
  };
  settings: {
    key: string;
    value: { key: string; value: unknown };
  };
}

// Open database
const db = await openDB<MyDB>("my-app", 1, {
  upgrade(db) {
    const userStore = db.createObjectStore("users", { keyPath: "id" });
    userStore.createIndex("by-email", "email");

    db.createObjectStore("settings", { keyPath: "key" });
  },
});

// Create
await db.add("users", { id: 1, name: "Alice", email: "alice@example.com" });

// Read
const user = await db.get("users", 1);

// Read by index
const userByEmail = await db.getFromIndex(
  "users",
  "by-email",
  "alice@example.com",
);

// Read all
const allUsers = await db.getAll("users");

// Update
await db.put("users", {
  id: 1,
  name: "Alice Updated",
  email: "alice@example.com",
});

// Delete
await db.delete("users", 1);

// Transactions
const tx = db.transaction("users", "readwrite");
await Promise.all([
  tx.store.add({ id: 2, name: "Bob", email: "bob@example.com" }),
  tx.store.add({ id: 3, name: "Charlie", email: "charlie@example.com" }),
  tx.done,
]);
```

---

## Storage Limits and Quotas

```typescript
// Check available storage
if (navigator.storage && navigator.storage.estimate) {
  const { quota, usage } = await navigator.storage.estimate();
  console.log(`Used: ${(usage! / 1024 / 1024).toFixed(2)} MB`);
  console.log(`Quota: ${(quota! / 1024 / 1024).toFixed(2)} MB`);
  console.log(`Usage: ${((usage! / quota!) * 100).toFixed(1)}%`);
}

// Request persistent storage (won't be evicted)
if (navigator.storage && navigator.storage.persist) {
  const persistent = await navigator.storage.persist();
  console.log("Persistent storage:", persistent ? "granted" : "denied");
}
```

| Storage Type   | Typical Limit           |
| -------------- | ----------------------- |
| localStorage   | 5-10 MB                 |
| sessionStorage | 5-10 MB                 |
| IndexedDB      | Up to 50% of disk space |
| Cache API      | Up to 50% of disk space |

> [!warning]
> Browsers can evict non-persistent IndexedDB data under storage pressure. Use `navigator.storage.persist()` for critical data.

---

## React Hooks

### `useLocalStorage`

```tsx
import { useState, useEffect, useCallback } from "react";

function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored ? (JSON.parse(stored) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  // Sync across tabs
  useEffect(() => {
    function handleStorageChange(e: StorageEvent) {
      if (e.key === key && e.newValue) {
        setValue(JSON.parse(e.newValue));
      }
    }
    window.addEventListener("storage", handleStorageChange);
    return () => window.removeEventListener("storage", handleStorageChange);
  }, [key]);

  const remove = useCallback(() => {
    localStorage.removeItem(key);
    setValue(initialValue);
  }, [key, initialValue]);

  return [value, setValue, remove] as const;
}

// Usage
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage<"light" | "dark">("theme", "light");

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      {theme === "light" ? "🌙" : "☀️"}
    </button>
  );
}
```

---

## Key Takeaways

- **localStorage** — simple key-value, persists across sessions, sync API
- **sessionStorage** — same API, scoped to current tab only
- **IndexedDB** — for large/complex data; use `idb` library for cleaner API
- Use `storage` events for **cross-tab synchronization**
- localStorage/sessionStorage store **strings only** — serialize with `JSON.stringify`
- Check quotas with `navigator.storage.estimate()`
- Request persistent storage for critical data
