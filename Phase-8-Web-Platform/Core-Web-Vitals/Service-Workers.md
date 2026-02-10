# Service Workers and Offline Capabilities (PWA)

## Overview

A Service Worker is a **JavaScript file that runs in the background**, separate from the web page. It acts as a programmable network proxy, enabling offline support, push notifications, and background sync.

> [!note]
> Service Workers require **HTTPS** (except on `localhost`). They cannot access the DOM directly — they communicate with pages via `postMessage`.

---

## Service Worker Lifecycle

```
Register → Install → Activate → Fetch (intercept requests)
                ↓
        Waiting (if old SW still active)
```

### 1. Registration

```typescript
// Register the service worker
if ("serviceWorker" in navigator) {
  window.addEventListener("load", async () => {
    try {
      const registration = await navigator.serviceWorker.register("/sw.js", {
        scope: "/", // Controls all pages under this path
      });
      console.log("SW registered:", registration.scope);
    } catch (error) {
      console.error("SW registration failed:", error);
    }
  });
}
```

### 2. Install Event — Pre-cache Assets

```typescript
// sw.js
const CACHE_NAME = "app-v1";
const PRECACHE_ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js",
  "/offline.html",
  "/icons/icon-192.png",
];

self.addEventListener("install", (event: ExtendableEvent) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      console.log("Pre-caching assets");
      return cache.addAll(PRECACHE_ASSETS);
    }),
  );
  // Activate immediately without waiting for old SW to finish
  (self as any).skipWaiting();
});
```

### 3. Activate Event — Clean Old Caches

```typescript
self.addEventListener("activate", (event: ExtendableEvent) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name)),
      );
    }),
  );
  // Take control of all pages immediately
  (self as any).clients.claim();
});
```

### 4. Fetch Event — Intercept Requests

```typescript
self.addEventListener("fetch", (event: FetchEvent) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    }),
  );
});
```

---

## Caching Strategies

### Cache-First (Offline-First)

Best for: static assets (images, fonts, CSS)

```typescript
self.addEventListener("fetch", (event: FetchEvent) => {
  if (
    event.request.destination === "image" ||
    event.request.url.includes("/static/")
  ) {
    event.respondWith(
      caches.match(event.request).then((cached) => {
        if (cached) return cached;

        return fetch(event.request).then((response) => {
          const clone = response.clone();
          caches
            .open(CACHE_NAME)
            .then((cache) => cache.put(event.request, clone));
          return response;
        });
      }),
    );
  }
});
```

### Network-First

Best for: API calls, dynamic content

```typescript
async function networkFirst(
  request: Request,
  cacheName: string,
): Promise<Response> {
  try {
    const networkResponse = await fetch(request);
    // Cache the fresh response
    const cache = await caches.open(cacheName);
    cache.put(request, networkResponse.clone());
    return networkResponse;
  } catch (error) {
    // Network failed, try cache
    const cachedResponse = await caches.match(request);
    if (cachedResponse) return cachedResponse;
    // Both failed, return offline page
    return caches.match("/offline.html") as Promise<Response>;
  }
}

self.addEventListener("fetch", (event: FetchEvent) => {
  if (event.request.url.includes("/api/")) {
    event.respondWith(networkFirst(event.request, "api-cache"));
  }
});
```

### Stale-While-Revalidate

Best for: content that updates but stale is acceptable (news, articles)

```typescript
async function staleWhileRevalidate(
  request: Request,
  cacheName: string,
): Promise<Response> {
  const cache = await caches.open(cacheName);
  const cachedResponse = await cache.match(request);

  // Fetch in background regardless
  const fetchPromise = fetch(request).then((networkResponse) => {
    cache.put(request, networkResponse.clone());
    return networkResponse;
  });

  // Return cached immediately, or wait for network
  return cachedResponse || fetchPromise;
}

self.addEventListener("fetch", (event: FetchEvent) => {
  if (event.request.mode === "navigate") {
    event.respondWith(staleWhileRevalidate(event.request, "pages-cache"));
  }
});
```

> [!tip]
> **Cache-first** = fastest but may show stale data. **Network-first** = freshest but slower. **Stale-while-revalidate** = best of both worlds.

---

## Offline Fallback Page

```html
<!-- offline.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Offline</title>
    <style>
      body {
        display: flex;
        align-items: center;
        justify-content: center;
        min-height: 100vh;
        font-family: system-ui;
        text-align: center;
      }
    </style>
  </head>
  <body>
    <div>
      <h1>You're offline</h1>
      <p>Please check your internet connection and try again.</p>
      <button onclick="location.reload()">Retry</button>
    </div>
  </body>
</html>
```

```typescript
// In SW fetch handler — serve offline page for failed navigations
self.addEventListener("fetch", (event: FetchEvent) => {
  if (event.request.mode === "navigate") {
    event.respondWith(
      fetch(event.request).catch(() => {
        return caches.match("/offline.html") as Promise<Response>;
      }),
    );
  }
});
```

---

## Workbox — Simplified Service Worker Development

[Workbox](https://developer.chrome.com/docs/workbox) is a Google library that simplifies common SW patterns.

```bash
npm install workbox-webpack-plugin      # Webpack
npm install @vite-plugin-pwa/vite       # Vite
```

```typescript
// sw.js with Workbox
import { precacheAndRoute } from "workbox-precaching";
import { registerRoute } from "workbox-routing";
import {
  CacheFirst,
  NetworkFirst,
  StaleWhileRevalidate,
} from "workbox-strategies";
import { ExpirationPlugin } from "workbox-expiration";

// Precache build assets (injected by build tool)
precacheAndRoute(self.__WB_MANIFEST);

// Cache images — cache-first
registerRoute(
  ({ request }) => request.destination === "image",
  new CacheFirst({
    cacheName: "images",
    plugins: [
      new ExpirationPlugin({
        maxEntries: 100,
        maxAgeSeconds: 30 * 24 * 60 * 60,
      }),
    ],
  }),
);

// API calls — network-first
registerRoute(
  ({ url }) => url.pathname.startsWith("/api/"),
  new NetworkFirst({
    cacheName: "api-responses",
    plugins: [new ExpirationPlugin({ maxEntries: 50, maxAgeSeconds: 5 * 60 })],
  }),
);

// Pages — stale-while-revalidate
registerRoute(
  ({ request }) => request.mode === "navigate",
  new StaleWhileRevalidate({ cacheName: "pages" }),
);
```

---

## Background Sync

Defer actions when offline and execute when connectivity returns.

```typescript
// In your app code
async function sendMessage(data: object) {
  try {
    await fetch("/api/messages", {
      method: "POST",
      body: JSON.stringify(data),
    });
  } catch {
    // Offline: register for background sync
    const registration = await navigator.serviceWorker.ready;
    await (registration as any).sync.register("send-message");

    // Store the data in IndexedDB for later
    const db = await openDB("outbox");
    await db.add("messages", data);
  }
}

// In service worker
self.addEventListener("sync", (event: any) => {
  if (event.tag === "send-message") {
    event.waitUntil(
      (async () => {
        const db = await openDB("outbox");
        const messages = await db.getAll("messages");
        for (const msg of messages) {
          await fetch("/api/messages", {
            method: "POST",
            body: JSON.stringify(msg),
          });
          await db.delete("messages", msg.id);
        }
      })(),
    );
  }
});
```

---

## Push Notifications

```typescript
// Request permission and subscribe
async function subscribeToPush() {
  const permission = await Notification.requestPermission();
  if (permission !== "granted") return;

  const registration = await navigator.serviceWorker.ready;
  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
  });

  // Send subscription to your server
  await fetch("/api/push/subscribe", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(subscription),
  });
}

// In service worker — handle push
self.addEventListener("push", (event: PushEvent) => {
  const data = event.data?.json() ?? { title: "Notification", body: "" };

  event.waitUntil(
    (self as any).registration.showNotification(data.title, {
      body: data.body,
      icon: "/icons/icon-192.png",
      badge: "/icons/badge-72.png",
      data: { url: data.url },
    }),
  );
});

// Handle notification click
self.addEventListener("notificationclick", (event: NotificationEvent) => {
  event.notification.close();
  event.waitUntil(
    (self as any).clients.openWindow(event.notification.data.url || "/"),
  );
});
```

---

## PWA Manifest

```json
// manifest.json
{
  "name": "My App",
  "short_name": "App",
  "description": "A Progressive Web App",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3b82f6",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    {
      "src": "/icons/icon-512-maskable.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ],
  "screenshots": [
    { "src": "/screenshots/home.png", "sizes": "1280x720", "type": "image/png" }
  ]
}
```

```html
<!-- Link in HTML -->
<link rel="manifest" href="/manifest.json" />
<meta name="theme-color" content="#3b82f6" />
<link rel="apple-touch-icon" href="/icons/icon-192.png" />
```

> [!warning]
> For PWA install prompt, you need: HTTPS, a valid `manifest.json`, and a registered service worker with a `fetch` handler.

---

## Key Takeaways

- Service Workers enable **offline-first** apps and run in background threads
- Three main caching strategies: **cache-first**, **network-first**, **stale-while-revalidate**
- Use **Workbox** for production-ready service workers
- Background Sync lets you defer network requests when offline
- Push Notifications require VAPID keys and user permission
- PWA manifest enables "Add to Home Screen" on mobile
- Always clean up old caches in the `activate` event
