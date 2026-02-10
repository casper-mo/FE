# Fetch API and AbortController

## Overview

The Fetch API is the modern way to make HTTP requests in JavaScript. Combined with `AbortController`, it provides a clean, Promise-based interface with request cancellation support.

---

## Fetch Basics

### GET Request

```typescript
// Simple GET
const response = await fetch('https://api.example.com/users');
const data = await response.json();

// With query parameters
const params = new URLSearchParams({ page: '1', limit: '10', sort: 'name' });
const response = await fetch(`https://api.example.com/users?${params}`);
```

### POST Request

```typescript
const response = await fetch('https://api.example.com/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: 'Bearer token123',
  },
  body: JSON.stringify({
    name: 'Alice',
    email: 'alice@example.com',
  }),
});

const newUser = await response.json();
```

### Other Methods

```typescript
// PUT
await fetch('/api/users/1', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Updated Name' }),
});

// PATCH
await fetch('/api/users/1', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Partial Update' }),
});

// DELETE
await fetch('/api/users/1', { method: 'DELETE' });
```

### Headers

```typescript
// Using Headers object
const headers = new Headers();
headers.append('Content-Type', 'application/json');
headers.append('Authorization', 'Bearer token');
headers.append('X-Custom-Header', 'value');

const response = await fetch('/api/data', { headers });

// Reading response headers
console.log(response.headers.get('content-type'));
console.log(response.headers.get('x-total-count'));
```

---

## Response Handling

```typescript
const response = await fetch('/api/data');

// Check status
console.log(response.status);      // 200
console.log(response.statusText);  // "OK"
console.log(response.ok);          // true (status 200-299)
console.log(response.url);         // Full URL
console.log(response.redirected);  // Was redirected?

// Parse body (can only be read ONCE)
const json = await response.json();     // Parse as JSON
const text = await response.text();     // Parse as text
const blob = await response.blob();     // Parse as Blob
const buffer = await response.arrayBuffer(); // Parse as ArrayBuffer
const formData = await response.formData();  // Parse as FormData

// Clone to read body multiple times
const clone = response.clone();
const json = await response.json();
const text = await clone.text();
```

> [!warning]
> A response body can only be consumed **once**. If you need to read it multiple times, use `response.clone()` before reading.

---

## AbortController for Cancellation

`AbortController` lets you cancel in-flight fetch requests.

```typescript
const controller = new AbortController();

// Pass signal to fetch
const response = await fetch('/api/data', {
  signal: controller.signal,
});

// Cancel the request
controller.abort();

// The fetch will throw an AbortError
try {
  const response = await fetch('/api/data', { signal: controller.signal });
} catch (error) {
  if (error instanceof DOMException && error.name === 'AbortError') {
    console.log('Request was cancelled');
  } else {
    throw error; // Re-throw non-abort errors
  }
}
```

### Abort with Reason

```typescript
const controller = new AbortController();

controller.abort('User navigated away');

try {
  await fetch('/api/data', { signal: controller.signal });
} catch (error) {
  if (error instanceof DOMException && error.name === 'AbortError') {
    console.log('Abort reason:', controller.signal.reason);
  }
}
```

---

## Timeout with `AbortSignal.timeout()`

```typescript
// Auto-cancel after 5 seconds
const response = await fetch('/api/slow-endpoint', {
  signal: AbortSignal.timeout(5000),
});
```

### Combine Timeout with Manual Abort

```typescript
// Cancel on user action OR after timeout
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort('Timeout'), 10000);

try {
  const response = await fetch('/api/data', { signal: controller.signal });
  clearTimeout(timeoutId);
  return await response.json();
} catch (error) {
  clearTimeout(timeoutId);
  throw error;
}
```

### `AbortSignal.any()` — Combine Multiple Signals

```typescript
// Cancel if EITHER the timeout OR manual abort fires
const controller = new AbortController();
const timeoutSignal = AbortSignal.timeout(5000);

const combinedSignal = AbortSignal.any([
  controller.signal,
  timeoutSignal,
]);

const response = await fetch('/api/data', { signal: combinedSignal });

// Cancel manually at any time
controller.abort();
```

---

## Error Handling Patterns

```typescript
// Comprehensive fetch wrapper
async function fetchJSON<T>(
  url: string,
  options?: RequestInit & { timeout?: number }
): Promise<T> {
  const { timeout = 10000, ...fetchOptions } = options ?? {};

  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort('Timeout'), timeout);

  try {
    const response = await fetch(url, {
      ...fetchOptions,
      signal: controller.signal,
    });

    if (!response.ok) {
      throw new FetchError(
        `HTTP ${response.status}: ${response.statusText}`,
        response.status,
        await response.text()
      );
    }

    return (await response.json()) as T;
  } catch (error) {
    if (error instanceof DOMException && error.name === 'AbortError') {
      throw new FetchError('Request timed out', 408);
    }
    if (error instanceof TypeError) {
      throw new FetchError('Network error — check your connection', 0);
    }
    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}

class FetchError extends Error {
  constructor(
    message: string,
    public status: number,
    public body?: string
  ) {
    super(message);
    this.name = 'FetchError';
  }
}
```

> [!note]
> `fetch()` only rejects on **network failure** (no internet, DNS failure). HTTP errors (404, 500) resolve normally — you must check `response.ok`.

---

## Fetch in React (Cleanup on Unmount)

```tsx
import { useEffect, useState } from 'react';

function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUser() {
      try {
        setLoading(true);
        const response = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const data = await response.json();
        setUser(data);
        setError(null);
      } catch (err) {
        if (err instanceof DOMException && err.name === 'AbortError') {
          return; // Component unmounted, ignore
        }
        setError(err instanceof Error ? err.message : 'Unknown error');
      } finally {
        setLoading(false);
      }
    }

    fetchUser();

    // Cleanup: abort fetch when component unmounts or userId changes
    return () => controller.abort();
  }, [userId]);

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage message={error} />;
  return <div>{user?.name}</div>;
}
```

> [!tip]
> Always abort fetch requests in the `useEffect` cleanup function to prevent state updates on unmounted components and avoid race conditions when deps change rapidly.

---

## Sending Files

```typescript
// Upload a file with FormData
async function uploadFile(file: File) {
  const formData = new FormData();
  formData.append('file', file);
  formData.append('name', file.name);

  const response = await fetch('/api/upload', {
    method: 'POST',
    body: formData, // Don't set Content-Type — browser sets it with boundary
  });

  return response.json();
}

// Upload with progress (using XMLHttpRequest — fetch doesn't support upload progress)
function uploadWithProgress(
  file: File,
  onProgress: (percent: number) => void
): Promise<void> {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.upload.onprogress = (e) => {
      if (e.lengthComputable) onProgress((e.loaded / e.total) * 100);
    };
    xhr.onload = () => (xhr.status < 400 ? resolve() : reject());
    xhr.onerror = reject;
    xhr.open('POST', '/api/upload');
    const fd = new FormData();
    fd.append('file', file);
    xhr.send(fd);
  });
}
```

---

## Key Takeaways

- `fetch()` returns a Promise that rejects only on **network errors**, not HTTP errors
- Always check `response.ok` or `response.status` before parsing the body
- Use **`AbortController`** to cancel requests (cleanup, timeout, user action)
- `AbortSignal.timeout()` provides simple timeout support
- In React, abort fetches in `useEffect` cleanup to prevent memory leaks
- Response body can only be read **once** — use `clone()` if needed
- Don't set `Content-Type` for `FormData` uploads — the browser handles it
