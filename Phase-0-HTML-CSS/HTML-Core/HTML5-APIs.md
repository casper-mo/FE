# HTML5 APIs

## Overview

HTML5 introduced powerful JavaScript APIs that enable rich, app-like experiences in the browser without plugins.

---

## 1. Drag and Drop API

The native Drag and Drop API lets users drag elements and drop them onto targets.

### Key Concepts

| Attribute / Event | Description |
|---|---|
| `draggable="true"` | Makes an element draggable |
| `dragstart` | Fires when drag begins |
| `drag` | Fires continuously while dragging |
| `dragenter` | Fires when dragged item enters a drop target |
| `dragover` | Fires when dragged item is over a drop target (must `preventDefault` to allow drop) |
| `dragleave` | Fires when dragged item leaves a drop target |
| `drop` | Fires when item is dropped |
| `dragend` | Fires when drag operation ends |

> [!warning] Common Gotcha
> You **must** call `e.preventDefault()` on `dragover` — otherwise the browser won't allow the drop.

### Code Example

```html
<div id="item" draggable="true">Drag me</div>
<div id="target" style="width:200px;height:200px;border:2px dashed gray;">
  Drop here
</div>

<script>
const item = document.getElementById('item');
const target = document.getElementById('target');

item.addEventListener('dragstart', (e) => {
  e.dataTransfer.setData('text/plain', e.target.id);
  e.dataTransfer.effectAllowed = 'move';
});

target.addEventListener('dragover', (e) => {
  e.preventDefault(); // Required to allow drop
  e.dataTransfer.dropEffect = 'move';
});

target.addEventListener('drop', (e) => {
  e.preventDefault();
  const id = e.dataTransfer.getData('text/plain');
  target.appendChild(document.getElementById(id));
});
</script>
```

### Interview Q: How does the HTML5 Drag and Drop API work?

**A:** You set `draggable="true"` on an element, listen for `dragstart` to store data via `dataTransfer.setData()`, call `preventDefault()` on `dragover` to allow drops, and handle the `drop` event to process the data. The `dataTransfer` object acts as the data carrier between drag source and drop target.

---

## 2. Geolocation API

Access the user's geographic location (requires permission).

```javascript
// One-time position
navigator.geolocation.getCurrentPosition(
  (position) => {
    console.log('Lat:', position.coords.latitude);
    console.log('Lng:', position.coords.longitude);
    console.log('Accuracy:', position.coords.accuracy, 'meters');
  },
  (error) => {
    switch (error.code) {
      case error.PERMISSION_DENIED:
        console.log('User denied geolocation');
        break;
      case error.POSITION_UNAVAILABLE:
        console.log('Position unavailable');
        break;
      case error.TIMEOUT:
        console.log('Request timed out');
        break;
    }
  },
  {
    enableHighAccuracy: true,
    timeout: 5000,
    maximumAge: 0
  }
);

// Continuous tracking
const watchId = navigator.geolocation.watchPosition(
  (position) => {
    console.log('Updated:', position.coords.latitude, position.coords.longitude);
  }
);

// Stop tracking
navigator.geolocation.clearWatch(watchId);
```

> [!note] Security
> Geolocation only works on **HTTPS** (or localhost). The user must explicitly grant permission.

### Interview Q: How does the Geolocation API handle errors?

**A:** The error callback receives a `GeolocationPositionError` with a `code` property: `PERMISSION_DENIED` (1), `POSITION_UNAVAILABLE` (2), or `TIMEOUT` (3). Always provide an error handler and fallback behavior.

---

## 3. Web Storage API

### localStorage vs sessionStorage

| Feature | `localStorage` | `sessionStorage` |
|---|---|---|
| Persistence | Until explicitly cleared | Until tab/window is closed |
| Scope | Same origin, all tabs | Same origin, same tab only |
| Capacity | ~5–10 MB | ~5–10 MB |
| Accessible from | Any tab on same origin | Only the creating tab |
| Survives refresh | ✅ Yes | ✅ Yes |
| Survives tab close | ✅ Yes | ❌ No |

### API Methods

```javascript
// Set
localStorage.setItem('user', JSON.stringify({ name: 'Alice', age: 30 }));

// Get
const user = JSON.parse(localStorage.getItem('user'));

// Remove one
localStorage.removeItem('user');

// Clear all
localStorage.clear();

// Length & key
console.log(localStorage.length);
console.log(localStorage.key(0));
```

> [!warning] Limitations
> - Storage is **synchronous** — can block the main thread with large data
> - Only stores **strings** — must `JSON.stringify` / `JSON.parse` objects
> - No expiration mechanism — must implement manually
> - Vulnerable to **XSS** — never store sensitive tokens

### Storage Event (Cross-Tab Communication)

```javascript
// Fires in OTHER tabs when localStorage changes
window.addEventListener('storage', (e) => {
  console.log('Key changed:', e.key);
  console.log('Old value:', e.oldValue);
  console.log('New value:', e.newValue);
  console.log('URL:', e.url);
});
```

### Interview Q: What's the difference between localStorage, sessionStorage, and cookies?

**A:** `localStorage` persists indefinitely across all tabs for the same origin. `sessionStorage` persists only for the tab's session. Cookies are sent with **every HTTP request** to the server, have a max size of ~4KB, and can have expiration dates. localStorage/sessionStorage are ~5–10MB but are never sent to the server automatically.

---

## 4. Canvas API

The `<canvas>` element provides a 2D drawing surface controlled by JavaScript.

```html
<canvas id="myCanvas" width="400" height="300"></canvas>

<script>
const canvas = document.getElementById('myCanvas');
const ctx = canvas.getContext('2d');

// Rectangle
ctx.fillStyle = '#3498db';
ctx.fillRect(10, 10, 150, 100);

// Stroke rectangle
ctx.strokeStyle = '#e74c3c';
ctx.strokeRect(180, 10, 150, 100);

// Line
ctx.beginPath();
ctx.moveTo(10, 150);
ctx.lineTo(200, 250);
ctx.strokeStyle = '#2ecc71';
ctx.lineWidth = 3;
ctx.stroke();

// Circle
ctx.beginPath();
ctx.arc(300, 200, 50, 0, Math.PI * 2);
ctx.fillStyle = '#f39c12';
ctx.fill();

// Text
ctx.font = '24px Arial';
ctx.fillStyle = '#333';
ctx.fillText('Hello Canvas', 10, 290);
</script>
```

### Interview Q: What's the difference between Canvas and SVG?

**A:** Canvas is **pixel-based** (raster), draw-and-forget, better for complex scenes with many objects (games, data visualizations). SVG is **vector-based**, retained-mode (DOM elements you can style/animate with CSS), better for scalable graphics, icons, and interactive diagrams. Canvas doesn't support event handlers on individual shapes; SVG does.

---

## 5. Web Workers

Web Workers run JavaScript in a **background thread**, keeping the UI responsive.

### Main Thread (main.js)

```javascript
const worker = new Worker('worker.js');

// Send data to worker
worker.postMessage({ numbers: [1, 2, 3, 4, 5] });

// Receive results
worker.onmessage = (e) => {
  console.log('Sum from worker:', e.data.sum);
};

// Handle errors
worker.onerror = (e) => {
  console.error('Worker error:', e.message);
};

// Terminate worker
// worker.terminate();
```

### Worker Thread (worker.js)

```javascript
self.onmessage = (e) => {
  const { numbers } = e.data;
  const sum = numbers.reduce((a, b) => a + b, 0);
  
  // Send result back
  self.postMessage({ sum });
};
```

> [!warning] Web Worker Limitations
> - **No access** to DOM, `window`, `document`, or `parent`
> - Cannot use `alert()`, `confirm()`, or `prompt()`
> - Communication only via `postMessage` (data is **cloned**, not shared)
> - Must be served from the **same origin**
> - Has access to `fetch`, `setTimeout`, `IndexedDB`, `WebSocket`

### Interview Q: When would you use a Web Worker?

**A:** Use Web Workers for CPU-intensive tasks that would block the main thread: heavy computations, data processing, image manipulation, parsing large JSON, encryption/hashing. They keep the UI responsive by offloading work to a background thread.

---

## 6. History API

Manipulate the browser's history stack without full page reloads (foundation of client-side routing).

```javascript
// Push new state (URL changes, no page reload)
history.pushState(
  { page: 'about' },  // state object
  '',                  // title (ignored by most browsers)
  '/about'             // new URL
);

// Replace current state
history.replaceState({ page: 'home' }, '', '/');

// Listen for back/forward navigation
window.addEventListener('popstate', (e) => {
  console.log('State:', e.state);
  // Render the appropriate page based on e.state
});

// Navigate programmatically
history.back();
history.forward();
history.go(-2); // Go back 2 pages
```

> [!tip] SPA Routing
> React Router, Vue Router, and Next.js all use the History API under the hood to manage client-side navigation without full page reloads.

### Interview Q: What's the difference between pushState and replaceState?

**A:** `pushState` adds a new entry to the history stack — the user can hit Back to return. `replaceState` modifies the current entry without adding a new one — useful for updating the URL without creating extra back-navigation steps (e.g., after a redirect).

---

## 7. Additional HTML5 APIs (Brief)

| API | Purpose |
|---|---|
| **Intersection Observer** | Detect when elements enter/leave the viewport (lazy loading, infinite scroll) |
| **Resize Observer** | React to element size changes |
| **Mutation Observer** | Watch for DOM tree changes |
| **Notifications API** | Show system-level notifications |
| **Clipboard API** | Read/write to clipboard (`navigator.clipboard.writeText()`) |
| **Fullscreen API** | Enter/exit fullscreen (`element.requestFullscreen()`) |
| **Page Visibility API** | Detect when tab is visible/hidden (`document.hidden`, `visibilitychange`) |

### Page Visibility Example

```javascript
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    // Pause video, reduce polling frequency
    console.log('Tab is hidden');
  } else {
    // Resume activity
    console.log('Tab is visible');
  }
});
```

---

## Summary Interview Quick Reference

| API | Key Method | Use Case |
|---|---|---|
| Drag & Drop | `dataTransfer.setData()` | Sortable lists, file drop zones |
| Geolocation | `getCurrentPosition()` | Location-based services, maps |
| Web Storage | `localStorage.setItem()` | Persisting user preferences |
| Canvas | `getContext('2d')` | Games, charts, image processing |
| Web Workers | `worker.postMessage()` | Heavy computation off main thread |
| History | `history.pushState()` | SPA client-side routing |

> [!tip] Interview Takeaway
> Know when to use each API, their limitations, and security implications. Be ready to write basic code for any of them.
