# Notifications API and Push API

## Overview

The **Notifications API** displays system-level notifications to the user. The **Push API** allows servers to send messages to a web app even when it's not in the foreground, using Service Workers.

---

## Notifications API

### Requesting Permission

```typescript
async function requestNotificationPermission(): Promise<NotificationPermission> {
  if (!("Notification" in window)) {
    console.log("Notifications not supported");
    return "denied";
  }

  if (Notification.permission === "granted") {
    return "granted";
  }

  if (Notification.permission === "denied") {
    console.log("User previously denied notifications");
    return "denied";
  }

  // Ask user
  const permission = await Notification.requestPermission();
  return permission;
}
```

> [!warning]
> Only ask for notification permission **after a user action** (button click). Asking on page load annoys users and browsers may auto-deny.

### Creating Notifications

```typescript
async function showNotification(title: string, options?: NotificationOptions) {
  const permission = await requestNotificationPermission();
  if (permission !== "granted") return;

  const notification = new Notification(title, {
    body: "You have a new message from Alice",
    icon: "/icons/notification-icon.png",
    badge: "/icons/badge-icon.png",
    image: "/images/preview.jpg",
    tag: "message-1", // Replaces notifications with same tag
    renotify: true, // Vibrate/sound even if replacing
    requireInteraction: false, // Auto-dismiss after short time
    silent: false,
    data: { url: "/messages/1" }, // Custom data
    actions: [
      { action: "reply", title: "Reply" },
      { action: "dismiss", title: "Dismiss" },
    ],
  });

  // Handle click
  notification.onclick = (event) => {
    event.preventDefault();
    window.focus();
    window.location.href = notification.data?.url ?? "/";
    notification.close();
  };

  // Handle close
  notification.onclose = () => {
    console.log("Notification closed");
  };
}
```

### Notifications via Service Worker

```typescript
// Service Worker notifications persist even after the page closes
async function showSWNotification(title: string, body: string) {
  const registration = await navigator.serviceWorker.ready;

  await registration.showNotification(title, {
    body,
    icon: "/icons/icon-192.png",
    badge: "/icons/badge-72.png",
    vibrate: [200, 100, 200],
    tag: "sw-notification",
    actions: [
      { action: "open", title: "Open App" },
      { action: "close", title: "Dismiss" },
    ],
  });
}
```

```typescript
// SW: Handle notification click
self.addEventListener("notificationclick", (event: NotificationEvent) => {
  event.notification.close();

  if (event.action === "open") {
    event.waitUntil((self as any).clients.openWindow("/"));
  }
});
```

---

## Push API

The Push API allows the server to send messages to the browser even when the app is closed.

### Architecture

```
Server → Push Service (FCM/VAPID) → Browser → Service Worker → Notification
```

### Push Subscription

```typescript
// Generate VAPID keys (run once on server)
// npx web-push generate-vapid-keys

const VAPID_PUBLIC_KEY = "BEl62iUYgU..."; // Your public key

function urlBase64ToUint8Array(base64String: string): Uint8Array {
  const padding = "=".repeat((4 - (base64String.length % 4)) % 4);
  const base64 = (base64String + padding).replace(/-/g, "+").replace(/_/g, "/");
  const rawData = window.atob(base64);
  return Uint8Array.from(rawData, (char) => char.charCodeAt(0));
}

async function subscribeToPush(): Promise<PushSubscription | null> {
  const permission = await Notification.requestPermission();
  if (permission !== "granted") return null;

  const registration = await navigator.serviceWorker.ready;

  // Check existing subscription
  let subscription = await registration.pushManager.getSubscription();

  if (!subscription) {
    // Create new subscription
    subscription = await registration.pushManager.subscribe({
      userVisibleOnly: true, // Required: show notification for every push
      applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
    });
  }

  // Send subscription to your server
  await fetch("/api/push/subscribe", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(subscription),
  });

  return subscription;
}
```

### Handling Push in Service Worker

```typescript
// sw.ts — receive push messages
self.addEventListener("push", (event: PushEvent) => {
  let data = { title: "Notification", body: "", url: "/" };

  if (event.data) {
    try {
      data = event.data.json();
    } catch {
      data.body = event.data.text();
    }
  }

  event.waitUntil(
    (self as any).registration.showNotification(data.title, {
      body: data.body,
      icon: "/icons/icon-192.png",
      badge: "/icons/badge-72.png",
      data: { url: data.url },
      tag: "push-notification",
    }),
  );
});

// Handle notification click
self.addEventListener("notificationclick", (event: NotificationEvent) => {
  event.notification.close();

  const urlToOpen = event.notification.data?.url || "/";

  event.waitUntil(
    (self as any).clients
      .matchAll({ type: "window", includeUncontrolled: true })
      .then((windowClients: any[]) => {
        // Focus existing window if open
        for (const client of windowClients) {
          if (client.url.includes(urlToOpen) && "focus" in client) {
            return client.focus();
          }
        }
        // Open new window
        return (self as any).clients.openWindow(urlToOpen);
      }),
  );
});
```

### Backend: Sending Push (Node.js)

```bash
npm install web-push
```

```typescript
import webPush from "web-push";

// Set VAPID details (generate with: npx web-push generate-vapid-keys)
webPush.setVapidDetails(
  "mailto:admin@example.com",
  process.env.VAPID_PUBLIC_KEY!,
  process.env.VAPID_PRIVATE_KEY!,
);

// Send push notification
async function sendPush(subscription: PushSubscription, payload: object) {
  try {
    await webPush.sendNotification(subscription, JSON.stringify(payload));
  } catch (error: any) {
    if (error.statusCode === 410) {
      // Subscription expired — remove from database
      await removeSubscription(subscription.endpoint);
    }
  }
}

// Usage
await sendPush(userSubscription, {
  title: "New Message",
  body: "Alice sent you a message",
  url: "/messages/42",
});
```

---

## React Integration

### Notification Permission Component

```tsx
import { useState, useEffect } from "react";

function NotificationPermission() {
  const [permission, setPermission] = useState<NotificationPermission>(
    "Notification" in window ? Notification.permission : "denied",
  );

  async function handleEnable() {
    const result = await Notification.requestPermission();
    setPermission(result);

    if (result === "granted") {
      await subscribeToPush();
    }
  }

  if (permission === "granted") {
    return <p>Notifications enabled ✅</p>;
  }

  if (permission === "denied") {
    return <p>Notifications blocked. Enable in browser settings.</p>;
  }

  return <button onClick={handleEnable}>Enable Notifications</button>;
}
```

> [!tip]
> Don't request notification permission on page load. Show a custom UI explaining the value first, then request on button click. This dramatically improves opt-in rates.

---

## Key Takeaways

- Use `Notification.requestPermission()` only after a **user gesture**
- The **Push API** requires a Service Worker and VAPID keys
- Push messages work **even when the app is closed**
- Handle `notificationclick` in the SW to deep-link users
- Track subscription status and handle expired subscriptions (410 errors)
- Always provide a way for users to manage their notification preferences
