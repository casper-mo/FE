# Client-Side Rendering (CSR)

## Overview

Client-Side Rendering means the component renders **entirely in the browser**. The server sends minimal HTML (or a loading state), and JavaScript handles all rendering on the client. While Next.js favors server rendering, CSR is still the right choice for certain use cases.

> [!info] When CSR Makes Sense
> CSR is appropriate for **highly interactive** features that don't need SEO, depend on browser APIs, or require real-time updates that would be wasteful to server-render.

---

## When to Use CSR

| Use Case                          | Why CSR?                                    |
| --------------------------------- | ------------------------------------------- |
| Admin dashboards                  | No SEO needed, heavy interactivity           |
| Real-time chat / collaboration    | WebSocket-driven, constant updates            |
| Interactive charts / data viz     | Libraries like D3, Chart.js need `window`     |
| Rich text editors                 | TipTap, Slate, Lexical need DOM access        |
| Maps (Google Maps, Mapbox)        | Depends on browser APIs and `window`          |
| User preferences / settings      | Behind auth, no SEO value                     |
| Canvas / WebGL applications       | Requires `canvas` and browser APIs            |
| Drag-and-drop interfaces          | Heavy DOM manipulation                        |

---

## `next/dynamic` with `ssr: false`

The primary way to do CSR in Next.js is using `next/dynamic` with `ssr: false`. This prevents the component from rendering on the server entirely.

### Basic Usage

```tsx
// app/dashboard/page.tsx
import dynamic from "next/dynamic";

// This component will ONLY render on the client
const Chart = dynamic(() => import("@/components/Chart"), {
  ssr: false,
  loading: () => <div className="h-64 animate-pulse bg-gray-100 rounded" />,
});

export default function DashboardPage() {
  return (
    <div>
      <h1>Analytics Dashboard</h1>
      <Chart />
    </div>
  );
}
```

```tsx
// components/Chart.tsx
"use client";

import { useEffect, useRef } from "react";
import { Chart as ChartJS, registerables } from "chart.js";

ChartJS.register(...registerables);

export default function Chart() {
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    if (!canvasRef.current) return;

    const chart = new ChartJS(canvasRef.current, {
      type: "bar",
      data: {
        labels: ["Jan", "Feb", "Mar", "Apr", "May"],
        datasets: [
          {
            label: "Revenue",
            data: [12000, 19000, 15000, 22000, 18000],
            backgroundColor: "rgba(59, 130, 246, 0.5)",
          },
        ],
      },
    });

    return () => chart.destroy();
  }, []);

  return <canvas ref={canvasRef} />;
}
```

### Rich Text Editor

```tsx
// app/editor/page.tsx
import dynamic from "next/dynamic";

const RichEditor = dynamic(() => import("@/components/RichEditor"), {
  ssr: false,
  loading: () => (
    <div className="h-96 rounded border border-gray-300 bg-gray-50 p-4">
      <p className="text-gray-400">Loading editor...</p>
    </div>
  ),
});

export default function EditorPage() {
  return (
    <div className="max-w-3xl mx-auto py-8">
      <h1>Create Post</h1>
      <RichEditor />
    </div>
  );
}
```

### Map Component

```tsx
// app/locations/page.tsx
import dynamic from "next/dynamic";

const Map = dynamic(() => import("@/components/Map"), {
  ssr: false,
  loading: () => (
    <div className="h-[500px] w-full animate-pulse bg-gray-200 rounded" />
  ),
});

export default function LocationsPage() {
  return (
    <div>
      <h1>Our Locations</h1>
      <Map
        center={{ lat: 40.7128, lng: -74.006 }}
        zoom={12}
        markers={[
          { lat: 40.7128, lng: -74.006, label: "NYC Office" },
          { lat: 40.758, lng: -73.9855, label: "Times Square" },
        ]}
      />
    </div>
  );
}
```

---

## CSR with `useEffect`

For simpler cases, you can use `useEffect` to render client-only content inside a Client Component:

```tsx
// components/BrowserInfo.tsx
"use client";

import { useState, useEffect } from "react";

export default function BrowserInfo() {
  const [info, setInfo] = useState<{
    width: number;
    height: number;
    userAgent: string;
  } | null>(null);

  useEffect(() => {
    setInfo({
      width: window.innerWidth,
      height: window.innerHeight,
      userAgent: navigator.userAgent,
    });
  }, []);

  if (!info) return <p>Loading browser info...</p>;

  return (
    <div>
      <p>Window: {info.width} x {info.height}</p>
      <p>Browser: {info.userAgent}</p>
    </div>
  );
}
```

---

## CSR with React Query / SWR

For data that needs to be fetched and refreshed on the client:

```tsx
// components/LiveDashboard.tsx
"use client";

import useSWR from "swr";

const fetcher = (url: string) => fetch(url).then((r) => r.json());

interface Stats {
  activeUsers: number;
  revenue: number;
  orders: number;
}

export default function LiveDashboard() {
  const { data, error, isLoading } = useSWR<Stats>(
    "/api/dashboard/stats",
    fetcher,
    {
      refreshInterval: 5000, // Refresh every 5 seconds
    }
  );

  if (isLoading) return <DashboardSkeleton />;
  if (error) return <p>Failed to load dashbaord</p>;
  if (!data) return null;

  return (
    <div className="grid grid-cols-3 gap-4">
      <StatCard title="Active Users" value={data.activeUsers} />
      <StatCard title="Revenue" value={`$${data.revenue}`} />
      <StatCard title="Orders" value={data.orders} />
    </div>
  );
}

function StatCard({ title, value }: { title: string; value: string | number }) {
  return (
    <div className="rounded-lg border p-4">
      <p className="text-sm text-gray-500">{title}</p>
      <p className="text-2xl font-bold">{value}</p>
    </div>
  );
}

function DashboardSkeleton() {
  return (
    <div className="grid grid-cols-3 gap-4">
      {[1, 2, 3].map((i) => (
        <div key={i} className="h-24 animate-pulse rounded-lg bg-gray-200" />
      ))}
    </div>
  );
}
```

---

## Real-Time Features with WebSocket

```tsx
// components/ChatWidget.tsx
"use client";

import { useState, useEffect, useRef } from "react";

interface Message {
  id: string;
  user: string;
  text: string;
  timestamp: number;
}

export default function ChatWidget({ roomId }: { roomId: string }) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState("");
  const wsRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    const ws = new WebSocket(`wss://chat.example.com/rooms/${roomId}`);
    wsRef.current = ws;

    ws.onmessage = (event) => {
      const message: Message = JSON.parse(event.data);
      setMessages((prev) => [...prev, message]);
    };

    return () => ws.close();
  }, [roomId]);

  function sendMessage() {
    if (!input.trim() || !wsRef.current) return;
    wsRef.current.send(JSON.stringify({ text: input }));
    setInput("");
  }

  return (
    <div className="flex flex-col h-96 border rounded">
      <div className="flex-1 overflow-y-auto p-4 space-y-2">
        {messages.map((msg) => (
          <div key={msg.id}>
            <strong>{msg.user}:</strong> {msg.text}
          </div>
        ))}
      </div>
      <div className="flex border-t p-2">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && sendMessage()}
          className="flex-1 rounded border px-3 py-1"
          placeholder="Type a message..."
        />
        <button onClick={sendMessage} className="ml-2 rounded bg-blue-500 px-4 py-1 text-white">
          Send
        </button>
      </div>
    </div>
  );
}
```

---

## Trade-offs

| Aspect           | CSR                                  | Server Rendering (SSR/SSG)              |
| ---------------- | ------------------------------------ | --------------------------------------- |
| **SEO**          | ❌ No content in initial HTML         | ✅ Full content in HTML                  |
| **TTFB**         | ✅ Fast (minimal HTML)                | Varies (depends on data)                |
| **FCP**          | ❌ Slower (JS must load + execute)    | ✅ Faster (HTML ready)                   |
| **Interactivity**| ✅ Full interactivity                 | Needs hydration                         |
| **Bundle size**  | ❌ Larger (more JS shipped)           | ✅ Smaller (logic on server)             |
| **Loading state**| ⚠️ Users see loading spinners        | Content appears faster                  |
| **Real-time**    | ✅ WebSocket, polling, etc.           | Requires client component anyway        |

> [!warning] SEO Impact
> Content rendered via CSR is **not visible to search engine crawlers** in the initial HTML. If SEO matters for the page, use Server Components with streaming instead.

---

## Hybrid Pattern: Server Shell + Client Islands

The best approach is often a **hybrid** — server-render what you can, CSR only what you must:

```tsx
// app/dashboard/page.tsx (Server Component)
import { Suspense } from "react";
import DashboardHeader from "./DashboardHeader";
import dynamic from "next/dynamic";

// Server-rendered
import RecentActivity from "./RecentActivity";

// Client-only
const LiveChart = dynamic(() => import("./LiveChart"), { ssr: false });
const RealTimeNotifications = dynamic(
  () => import("./RealTimeNotifications"),
  { ssr: false }
);

export default function DashboardPage() {
  return (
    <div>
      {/* Server rendered — fast, SEO-friendly */}
      <DashboardHeader />

      <Suspense fallback={<p>Loading activity...</p>}>
        <RecentActivity />
      </Suspense>

      {/* Client-only — needs browser APIs */}
      <LiveChart />
      <RealTimeNotifications />
    </div>
  );
}
```

---

## Key Takeaways

> [!summary]
> - Use CSR for **interactive features** that don't need SEO: dashboards, editors, maps, real-time
> - `next/dynamic` with `ssr: false` is the primary CSR tool in Next.js
> - Always provide a `loading` component for a better UX
> - CSR increases **client JS bundle size** and leads to slower FCP
> - Prefer the **hybrid approach**: server-render the shell, CSR only the interactive islands
> - Use SWR or React Query for client-side data fetching with caching and revalidation
> - WebSocket-based features inherently require CSR
> - If SEO matters, **don't use CSR** — use Server Components with streaming instead
