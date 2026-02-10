# Web Workers for CPU-Intensive Tasks

## Overview

Web Workers run JavaScript in a **background thread**, allowing CPU-intensive operations without blocking the main thread (which handles UI rendering and user interactions).

> [!note]
> Web Workers **cannot** access the DOM, `window`, or `document`. They communicate with the main thread via message passing (`postMessage`).

---

## Dedicated Workers

A dedicated worker is used by a single script.

### Basic Setup

```typescript
// main.ts — create and use a worker
const worker = new Worker(new URL("./heavy-worker.ts", import.meta.url));

// Send data to worker
worker.postMessage({ data: largeDataset, operation: "sort" });

// Receive results
worker.onmessage = (event: MessageEvent) => {
  console.log("Sorted data:", event.data);
};

// Handle errors
worker.onerror = (error) => {
  console.error("Worker error:", error.message);
};

// Terminate when done
worker.terminate();
```

```typescript
// heavy-worker.ts — the worker script
self.onmessage = (event: MessageEvent) => {
  const { data, operation } = event.data;

  let result: unknown;

  switch (operation) {
    case "sort":
      result = data.sort((a: number, b: number) => a - b);
      break;
    case "filter":
      result = data.filter((item: any) => item.active);
      break;
    case "transform":
      result = data.map((item: any) => ({ ...item, processed: true }));
      break;
  }

  // Send result back to main thread
  self.postMessage(result);
};
```

> [!tip]
> Use `new URL('./worker.ts', import.meta.url)` for bundler compatibility (Vite, Webpack 5).

---

## Shared Workers

A Shared Worker can be accessed by **multiple scripts** (tabs, iframes, other workers).

```typescript
// shared-worker.ts
const connections: MessagePort[] = [];

self.onconnect = (event: MessageEvent) => {
  const port = event.ports[0];
  connections.push(port);

  port.onmessage = (e: MessageEvent) => {
    // Broadcast to all connected tabs
    connections.forEach((conn) => {
      conn.postMessage({
        source: "shared-worker",
        data: e.data,
        tabCount: connections.length,
      });
    });
  };
};
```

```typescript
// main.ts — connect to shared worker
const sharedWorker = new SharedWorker(
  new URL("./shared-worker.ts", import.meta.url),
);

sharedWorker.port.onmessage = (event: MessageEvent) => {
  console.log("From shared worker:", event.data);
};

sharedWorker.port.postMessage({ type: "hello", tab: "Tab 1" });
```

---

## `postMessage` Communication

### Structured Clone

By default, `postMessage` creates a **structured clone** (deep copy) of the data. This is safe but can be expensive for large objects.

```typescript
// Main thread
worker.postMessage({
  numbers: new Float64Array(1_000_000),
  metadata: { type: "sensor-data" },
});

// Worker receives a COPY of the data
self.onmessage = (e: MessageEvent) => {
  const { numbers, metadata } = e.data;
  // Modifying numbers here does NOT affect the original
};
```

### Transferable Objects (Zero-Copy)

Transferable objects are **moved**, not copied. The original side loses access.

```typescript
// Main thread — transfer an ArrayBuffer
const buffer = new ArrayBuffer(1024 * 1024 * 100); // 100MB
console.log(buffer.byteLength); // 104857600

// Transfer ownership to worker (zero-copy, instant)
worker.postMessage({ buffer }, [buffer]);
console.log(buffer.byteLength); // 0 — no longer accessible!

// Worker
self.onmessage = (e: MessageEvent) => {
  const { buffer } = e.data;
  console.log(buffer.byteLength); // 104857600 — now owned by worker

  // Process...
  const result = new ArrayBuffer(1024);
  // Transfer back to main thread
  self.postMessage({ result }, [result]);
};
```

> [!warning]
> After transferring, the original side's reference becomes a zero-length, unusable buffer. Only transfer when you're done with the data on the sending side.

**Transferable types:** `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas`, `ReadableStream`, `WritableStream`, `TransformStream`

---

## Comlink — Simplified Worker API

[Comlink](https://github.com/nickerplus/comlink) makes workers look like normal async functions using Proxy and postMessage under the hood.

```bash
npm install comlink
```

```typescript
// worker.ts — expose functions
import * as Comlink from "comlink";

const api = {
  async processImage(imageData: ImageData): Promise<ImageData> {
    // Heavy computation in background thread
    const pixels = imageData.data;
    for (let i = 0; i < pixels.length; i += 4) {
      const gray =
        pixels[i] * 0.299 + pixels[i + 1] * 0.587 + pixels[i + 2] * 0.114;
      pixels[i] = pixels[i + 1] = pixels[i + 2] = gray;
    }
    return imageData;
  },

  async sortData(data: number[]): Promise<number[]> {
    return data.sort((a, b) => a - b);
  },

  async parseCSV(csv: string): Promise<Record<string, string>[]> {
    const [header, ...rows] = csv.split("\n");
    const keys = header.split(",");
    return rows.map((row) => {
      const values = row.split(",");
      return Object.fromEntries(keys.map((k, i) => [k, values[i]]));
    });
  },
};

Comlink.expose(api);
export type WorkerApi = typeof api;
```

```typescript
// main.ts — use worker like a regular module
import * as Comlink from "comlink";
import type { WorkerApi } from "./worker";

const worker = new Worker(new URL("./worker.ts", import.meta.url));
const api = Comlink.wrap<WorkerApi>(worker);

// Call functions as if they were local (they're async)
const sorted = await api.sortData([5, 3, 8, 1, 9]);
console.log(sorted); // [1, 3, 5, 8, 9]

const parsed = await api.parseCSV("name,age\nAlice,30\nBob,25");
console.log(parsed); // [{name: 'Alice', age: '30'}, ...]
```

---

## React Hook for Web Workers

```tsx
import { useEffect, useRef, useState, useCallback } from "react";

function useWorker<TInput, TOutput>(
  workerFactory: () => Worker,
): {
  result: TOutput | null;
  error: Error | null;
  isProcessing: boolean;
  run: (input: TInput) => void;
} {
  const workerRef = useRef<Worker | null>(null);
  const [result, setResult] = useState<TOutput | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [isProcessing, setIsProcessing] = useState(false);

  useEffect(() => {
    workerRef.current = workerFactory();

    workerRef.current.onmessage = (e: MessageEvent<TOutput>) => {
      setResult(e.data);
      setIsProcessing(false);
    };

    workerRef.current.onerror = (e) => {
      setError(new Error(e.message));
      setIsProcessing(false);
    };

    return () => {
      workerRef.current?.terminate();
    };
  }, [workerFactory]);

  const run = useCallback((input: TInput) => {
    setIsProcessing(true);
    setError(null);
    workerRef.current?.postMessage(input);
  }, []);

  return { result, error, isProcessing, run };
}

// Usage
function ImageProcessor() {
  const { result, isProcessing, run } = useWorker<ImageData, ImageData>(
    () => new Worker(new URL("./image-worker.ts", import.meta.url)),
  );

  const handleProcess = () => {
    const canvas = document.querySelector("canvas")!;
    const ctx = canvas.getContext("2d")!;
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    run(imageData);
  };

  return (
    <div>
      <button onClick={handleProcess} disabled={isProcessing}>
        {isProcessing ? "Processing..." : "Apply Filter"}
      </button>
    </div>
  );
}
```

---

## Use Cases

| Use Case            | Why Workers Help                        |
| ------------------- | --------------------------------------- |
| Image processing    | Pixel manipulation is CPU-heavy         |
| CSV/JSON parsing    | Large file parsing blocks main thread   |
| Sorting/filtering   | Large dataset operations                |
| Encryption          | Crypto operations are compute-intensive |
| Markdown rendering  | Parsing + rendering large docs          |
| Syntax highlighting | Tokenizing code is CPU-intensive        |
| WebAssembly         | Run WASM modules without blocking UI    |

---

## OffscreenCanvas — Canvas in Workers

```typescript
// main.ts
const canvas = document.querySelector("canvas")!;
const offscreen = canvas.transferControlToOffscreen();

const worker = new Worker(new URL("./canvas-worker.ts", import.meta.url));
worker.postMessage({ canvas: offscreen }, [offscreen]);
```

```typescript
// canvas-worker.ts
self.onmessage = (e: MessageEvent) => {
  const canvas: OffscreenCanvas = e.data.canvas;
  const ctx = canvas.getContext("2d")!;

  // Render loop runs in the worker — doesn't block main thread
  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = `hsl(${Date.now() % 360}, 70%, 50%)`;
    ctx.fillRect(50, 50, 200, 200);
    requestAnimationFrame(draw);
  }

  draw();
};
```

---

## Key Takeaways

- Web Workers run JS in **background threads** — keeping UI responsive
- Use **Dedicated Workers** for single-page tasks, **Shared Workers** for cross-tab
- **Transferable objects** enable zero-copy data transfer (critical for large data)
- **Comlink** simplifies worker API to look like normal async functions
- Don't overuse workers — overhead of serialization can outweigh benefits for small tasks
- Workers cannot access DOM — they communicate via `postMessage`
- Use `OffscreenCanvas` for heavy canvas rendering in workers
