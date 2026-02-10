# Server-Sent Events (SSE)

## What is SSE?

Server-Sent Events (SSE) is a standard for **one-way server-to-client** streaming over HTTP. The server pushes events to the client over a long-lived connection. The client uses the `EventSource` API to listen.

> [!info] Key Characteristic
> SSE is **unidirectional** — only the server sends data. The client just listens. For bidirectional communication, use WebSockets.

---

## SSE vs WebSocket

| Feature                 | SSE                                | WebSocket                   |
| ----------------------- | ---------------------------------- | --------------------------- |
| Direction               | Server → Client only               | Bidirectional               |
| Protocol                | HTTP/1.1 or HTTP/2                 | Custom (ws:// or wss://)    |
| Reconnection            | Automatic (built-in)               | Manual implementation       |
| Browser support         | All modern browsers                | All modern browsers         |
| Data format             | Text only (UTF-8)                  | Text and binary             |
| Connection limit        | 6 per domain (HTTP/1.1)            | No hard limit               |
| Proxy/firewall friendly | ✅ Yes (regular HTTP)              | ❌ May be blocked           |
| Complexity              | Simple                             | More complex                |
| Best for                | Notifications, feeds, AI streaming | Chat, gaming, collaboration |

> [!tip] When to Use SSE
>
> - Server → client streaming (notifications, stock prices, AI responses)
> - You don't need client → server messaging (use HTTP POST for that)
> - You want automatic reconnection without extra code
> - Your infrastructure may block WebSockets (proxies, firewalls)

---

## SSE Message Format

```
event: notification
data: {"title":"New message","body":"Hello world"}
id: 123
retry: 5000

event: heartbeat
data: ping

```

| Field    | Purpose                                                                        |
| -------- | ------------------------------------------------------------------------------ |
| `data:`  | The event payload (required). Multiple `data:` lines are joined with `\n`.     |
| `event:` | Named event type. Client listens with `addEventListener('notification', ...)`. |
| `id:`    | Event ID for reconnection. Browser sends `Last-Event-ID` header on reconnect.  |
| `retry:` | Reconnection delay in ms. Browser waits this long before reconnecting.         |

---

## `EventSource` API

```typescript
// Basic usage
const source = new EventSource("/api/events");

// Default "message" event
source.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log("Message:", data);
};

// Named events
source.addEventListener("notification", (event) => {
  const notification = JSON.parse(event.data);
  showNotification(notification);
});

source.addEventListener("heartbeat", () => {
  console.log("Server is alive");
});

// Connection events
source.onopen = () => console.log("Connected");
source.onerror = (error) => {
  console.error("SSE error:", error);
  if (source.readyState === EventSource.CLOSED) {
    console.log("Connection closed permanently");
  }
};

// Close the connection
source.close();
```

---

## Implementing SSE in Next.js

### Route Handler (App Router)

```typescript
// app/api/events/route.ts
export const dynamic = "force-dynamic"; // Disable caching

export async function GET(request: Request) {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    start(controller) {
      // Send initial connection message
      controller.enqueue(
        encoder.encode('event: connected\ndata: {"status":"ok"}\n\n'),
      );

      // Heartbeat every 30 seconds to keep connection alive
      const heartbeat = setInterval(() => {
        controller.enqueue(encoder.encode(": heartbeat\n\n"));
      }, 30000);

      // Simulate real-time events
      let eventId = 0;
      const interval = setInterval(() => {
        eventId++;
        const data = {
          id: eventId,
          message: `Event ${eventId}`,
          timestamp: new Date().toISOString(),
        };

        controller.enqueue(
          encoder.encode(
            `id: ${eventId}\nevent: notification\ndata: ${JSON.stringify(data)}\n\n`,
          ),
        );
      }, 5000);

      // Cleanup on disconnect
      request.signal.addEventListener("abort", () => {
        clearInterval(heartbeat);
        clearInterval(interval);
        controller.close();
      });
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
      Connection: "keep-alive",
    },
  });
}
```

### With Authentication

```typescript
// app/api/events/route.ts
import { getServerSession } from "next-auth";

export async function GET(request: Request) {
  const session = await getServerSession();
  if (!session?.user) {
    return new Response("Unauthorized", { status: 401 });
  }

  const userId = session.user.id;
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      // Subscribe to user-specific events
      const unsubscribe = subscribeToUserEvents(userId, (event) => {
        controller.enqueue(
          encoder.encode(
            `event: ${event.type}\ndata: ${JSON.stringify(event.data)}\n\n`,
          ),
        );
      });

      request.signal.addEventListener("abort", () => {
        unsubscribe();
        controller.close();
      });
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
      Connection: "keep-alive",
    },
  });
}
```

> [!warning] EventSource Limitation
> The native `EventSource` API doesn't support custom headers (no `Authorization` header). For auth, use cookies or token via query params. Alternatively, use `fetch()` with `ReadableStream`.

### Fetch-Based SSE (Custom Headers)

```typescript
// hooks/useSSE.ts
"use client";

import { useEffect, useRef, useState, useCallback } from "react";

interface SSEOptions {
  url: string;
  headers?: Record<string, string>;
  onMessage?: (event: { type: string; data: unknown }) => void;
  onError?: (error: Error) => void;
}

export function useSSE({ url, headers, onMessage, onError }: SSEOptions) {
  const [isConnected, setIsConnected] = useState(false);
  const abortRef = useRef<AbortController | null>(null);

  const connect = useCallback(async () => {
    abortRef.current = new AbortController();

    try {
      const response = await fetch(url, {
        headers: {
          Accept: "text/event-stream",
          ...headers,
        },
        signal: abortRef.current.signal,
      });

      if (!response.ok) throw new Error(`SSE failed: ${response.status}`);
      if (!response.body) throw new Error("No response body");

      setIsConnected(true);
      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let buffer = "";

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const events = buffer.split("\n\n");
        buffer = events.pop() || "";

        for (const event of events) {
          const lines = event.split("\n");
          let type = "message";
          let data = "";

          for (const line of lines) {
            if (line.startsWith("event:")) type = line.slice(6).trim();
            if (line.startsWith("data:")) data += line.slice(5).trim();
          }

          if (data) {
            try {
              onMessage?.({ type, data: JSON.parse(data) });
            } catch {
              onMessage?.({ type, data });
            }
          }
        }
      }
    } catch (error) {
      if ((error as Error).name !== "AbortError") {
        onError?.(error as Error);
        setIsConnected(false);
      }
    }
  }, [url, headers, onMessage, onError]);

  const disconnect = useCallback(() => {
    abortRef.current?.abort();
    setIsConnected(false);
  }, []);

  useEffect(() => {
    connect();
    return disconnect;
  }, [connect, disconnect]);

  return { isConnected, disconnect, reconnect: connect };
}
```

---

## Use Cases

### 1. Live Notifications

```typescript
function NotificationBell() {
  const [notifications, setNotifications] = useState<Notification[]>([]);

  useSSE({
    url: '/api/events/notifications',
    onMessage: ({ type, data }) => {
      if (type === 'notification') {
        setNotifications((prev) => [data as Notification, ...prev]);
      }
    },
  });

  return (
    <div>
      <span className="badge">{notifications.length}</span>
      {notifications.map((n) => (
        <div key={n.id}>{n.title}</div>
      ))}
    </div>
  );
}
```

### 2. AI Streaming Responses

```typescript
// app/api/chat/route.ts
import { OpenAI } from "openai";

const openai = new OpenAI();

export async function POST(request: Request) {
  const { message } = await request.json();
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      const completion = await openai.chat.completions.create({
        model: "gpt-4",
        messages: [{ role: "user", content: message }],
        stream: true,
      });

      for await (const chunk of completion) {
        const text = chunk.choices[0]?.delta?.content || "";
        if (text) {
          controller.enqueue(
            encoder.encode(`data: ${JSON.stringify({ text })}\n\n`),
          );
        }
      }

      controller.enqueue(encoder.encode("event: done\ndata: {}\n\n"));
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
    },
  });
}
```

### 3. Stock Price Updates

```typescript
// app/api/stocks/route.ts
export async function GET(request: Request) {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    start(controller) {
      const interval = setInterval(() => {
        const stocks = {
          AAPL: (150 + Math.random() * 10).toFixed(2),
          GOOGL: (140 + Math.random() * 8).toFixed(2),
          MSFT: (380 + Math.random() * 15).toFixed(2),
        };
        controller.enqueue(
          encoder.encode(
            `event: stock-update\ndata: ${JSON.stringify(stocks)}\n\n`,
          ),
        );
      }, 1000);

      request.signal.addEventListener("abort", () => {
        clearInterval(interval);
        controller.close();
      });
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
    },
  });
}
```

---

## Key Takeaways

> [!abstract] Summary
>
> - SSE = **one-way server-to-client** streaming over standard HTTP
> - Uses `EventSource` API — built-in automatic reconnection
> - Message format: `event:`, `data:`, `id:`, `retry:` fields
> - In Next.js, use `ReadableStream` in route handlers
> - For custom headers (auth), use `fetch()` + `ReadableStream` reader instead of `EventSource`
> - Ideal for: notifications, AI streaming, live feeds, stock tickers
> - Not suitable for: chat (bidirectional), gaming, collaborative editing
