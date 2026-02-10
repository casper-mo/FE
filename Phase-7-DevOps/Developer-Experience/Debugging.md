# Debugging

## Chrome DevTools Debugging

### Elements Panel

- Inspect and modify DOM in real-time
- Edit CSS properties live
- View computed styles and box model
- Force element states (`:hover`, `:focus`, `:active`)

### Sources Panel: Breakpoints

```
Types of breakpoints:
├── Line breakpoints          → Click line number
├── Conditional breakpoints   → Right-click → "Add conditional..."
├── Logpoints                 → Right-click → "Add logpoint..."
├── DOM breakpoints           → Elements → right-click → "Break on..."
├── Event listener breakpoints→ Sources → Event Listener Breakpoints
├── XHR/Fetch breakpoints     → Sources → XHR/Fetch Breakpoints
└── Exception breakpoints     → Toggle in Sources panel
```

### Conditional Breakpoints

```js
// Right-click the line number → "Add conditional breakpoint"
// Only breaks when condition is true

// Condition: user.role === 'admin'
function processUser(user) {
  console.log(user); // Only breaks for admin users
}
```

### Logpoints (Non-Breaking Logs)

```
// Right-click → "Add logpoint..."
// Logs without stopping execution

// Expression: `User: ${user.name}, Items: ${cart.length}`
```

> [!tip] Logpoints Over console.log
> Logpoints don't require code changes and survive page refreshes. They're perfect for debugging production-like environments.

---

## VS Code Debugger

### `launch.json` Configuration

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    // ── Chrome Debugging ─────────────────────
    {
      "name": "Chrome: React App",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}/src",
      "sourceMaps": true,
      "sourceMapPathOverrides": {
        "webpack:///src/*": "${webRoot}/*"
      }
    },

    // ── Node.js Debugging ────────────────────
    {
      "name": "Node: Debug Script",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.ts",
      "runtimeArgs": ["-r", "ts-node/register"],
      "skipFiles": ["<node_internals>/**"]
    },

    // ── Attach to Running Process ────────────
    {
      "name": "Attach to Port 9229",
      "type": "node",
      "request": "attach",
      "port": 9229,
      "restart": true,
      "skipFiles": ["<node_internals>/**"]
    },

    // ── Jest Test Debugging ──────────────────
    {
      "name": "Jest: Current File",
      "type": "node",
      "request": "launch",
      "runtimeExecutable": "npx",
      "runtimeArgs": ["jest", "--runInBand", "${relativeFile}"],
      "console": "integratedTerminal"
    }
  ]
}
```

---

## Debugging Next.js

### Server-Side Debugging

```json
// .vscode/launch.json
{
  "configurations": [
    {
      "name": "Next.js: Full-stack",
      "type": "node",
      "request": "launch",
      "runtimeExecutable": "npx",
      "runtimeArgs": ["next", "dev"],
      "skipFiles": ["<node_internals>/**"],
      "serverReadyAction": {
        "action": "debugWithChrome",
        "killOnServerStop": true,
        "pattern": "- Local:.+(https?://.+)",
        "uriFormat": "%s",
        "webRoot": "${workspaceFolder}"
      }
    }
  ]
}
```

### Client-Side Debugging

```json
{
  "name": "Next.js: Client",
  "type": "chrome",
  "request": "launch",
  "url": "http://localhost:3000",
  "webRoot": "${workspaceFolder}",
  "sourceMaps": true
}
```

### Using `NODE_OPTIONS`

```bash
# Start Next.js with debugger attached
NODE_OPTIONS='--inspect' next dev
```

> [!tip] Server + Client Debugging
> Use a **compound launch config** to debug both server and client simultaneously in VS Code.

```json
{
  "compounds": [
    {
      "name": "Full Stack",
      "configurations": ["Next.js: Server", "Next.js: Client"]
    }
  ]
}
```

---

## Source Maps

Source maps link compiled/minified code back to original source.

### Types

| Type         | devtool Value       | Use Case                      |
| ------------ | ------------------- | ----------------------------- |
| **Inline**   | `inline-source-map` | Dev only (fast)               |
| **External** | `source-map`        | Production (separate file)    |
| **Hidden**   | `hidden-source-map` | Production (no ref in bundle) |
| **Eval**     | `eval-source-map`   | Dev (fast rebuilds)           |

### Next.js Source Maps

```js
// next.config.js
module.exports = {
  productionBrowserSourceMaps: true, // Enable for production debugging

  webpack: (config, { dev }) => {
    if (dev) {
      config.devtool = "eval-source-map";
    }
    return config;
  },
};
```

> [!warning] Production Source Maps
> Enabling production source maps exposes your original source code. Use `hidden-source-map` and upload to error tracking services (Sentry) only.

---

## `debugger` Statement

```ts
function calculateTotal(items: CartItem[]) {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0);

  debugger; // Execution pauses here when DevTools is open

  const tax = subtotal * 0.08;
  return subtotal + tax;
}
```

```ts
// Conditional debugger
function processOrder(order: Order) {
  if (order.total > 1000) {
    debugger; // Only debug high-value orders
  }
  // ...
}
```

---

## Console Methods Beyond `console.log`

```ts
// ── Grouping ───────────────────────────────
console.group("User Processing");
console.log("Fetching user...");
console.log("Validating...");
console.groupEnd();

// ── Table (arrays/objects) ─────────────────
console.table([
  { name: "Alice", role: "Admin" },
  { name: "Bob", role: "User" },
]);

// ── Timing ─────────────────────────────────
console.time("fetch");
await fetch("/api/data");
console.timeEnd("fetch"); // fetch: 142.3ms

// ── Counting ───────────────────────────────
function handleClick() {
  console.count("click"); // click: 1, click: 2, ...
}

// ── Assertions ─────────────────────────────
console.assert(user != null, "User should exist!");

// ── Trace (call stack) ─────────────────────
console.trace("How did we get here?");

// ── Styled output ──────────────────────────
console.log(
  "%c Warning! %c This is important",
  "background: orange; color: white; padding: 2px 6px; border-radius: 3px;",
  "color: orange; font-weight: bold;",
);

// ── Dir (object tree) ──────────────────────
console.dir(document.body, { depth: 2 });
```

---

## Network Tab Debugging

### Filtering Requests

```
Filter keywords:
  /api         → API calls only
  method:POST  → POST requests only
  status-code:400  → Failed requests
  larger-than:1M   → Large responses
  -png -jpg    → Exclude images
```

### Replay and Copy

- **Copy as cURL** — Right-click → Copy → Copy as cURL
- **Copy as fetch** — Right-click → Copy → Copy as fetch
- **Replay XHR** — Right-click → Replay XHR

### Throttling

```
Presets:
  Slow 3G:   Download 400 KB/s, Upload 400 KB/s, Latency 2000ms
  Fast 3G:   Download 1.5 MB/s, Upload 750 KB/s, Latency 562ms
  Offline:   No connectivity
```

> [!tip] Custom Throttle Profiles
> Create custom profiles for specific network conditions your users experience. This helps test loading states and timeout handling.

---

## React DevTools

### Components Tab

- Inspect component tree and props
- Edit props/state in real-time
- Search components by name
- Filter by component type

### Profiler Tab

```
Profiler workflow:
1. Click "Record"
2. Interact with your app
3. Click "Stop"
4. Analyze:
   - Flame chart: What rendered and why
   - Ranked chart: Slowest components
   - Component details: Props/state that changed
```

### Highlight Re-renders

```
React DevTools → Settings → General
  ✅ Highlight updates when components render
```

---

## Debugging Strategies

### 1. Binary Search Debugging

```ts
// When a bug is in a large function, comment out half the code
// If bug disappears → it's in the commented half
// Repeat until found
function complexFunction() {
  stepA();
  stepB();
  // --- Bug is above or below this line? ---
  stepC();
  stepD();
}
```

### 2. Git Bisect

```bash
# Find the commit that introduced a bug
git bisect start
git bisect bad           # Current commit is broken
git bisect good v1.2.0   # This version worked
# Git checks out middle commit — test and mark:
git bisect good  # or  git bisect bad
# Repeat until the bad commit is found
git bisect reset
```

### 3. Error Boundary Isolation

```tsx
// Wrap suspect components to isolate crashes
<ErrorBoundary fallback={<p>Header crashed</p>}>
  <Header />
</ErrorBoundary>
<ErrorBoundary fallback={<p>Content crashed</p>}>
  <MainContent />
</ErrorBoundary>
```

---

## Key Takeaways

- Use **VS Code debugger** with `launch.json` instead of `console.log` for complex bugs
- **Conditional breakpoints** and **logpoints** avoid cluttering code
- Next.js supports both server and client debugging — use compound configs
- Use `console.table`, `console.time`, `console.trace` for better insights
- **React DevTools Profiler** identifies unnecessary re-renders
- Network tab throttling helps test slow connection scenarios
- `git bisect` efficiently finds which commit introduced a bug
- Source maps in production should be hidden or uploaded only to error trackers
