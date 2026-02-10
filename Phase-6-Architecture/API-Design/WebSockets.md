# WebSockets and Real-Time Data

## WebSocket Protocol Basics

WebSockets provide a **persistent, full-duplex** communication channel between client and server over a single TCP connection. Unlike HTTP (request-response), WebSockets allow both sides to send messages at any time.

> [!info] HTTP vs WebSocket
> **HTTP:** Client requests, server responds, connection closes (or keep-alive with overhead).
> **WebSocket:** Client and server exchange messages freely over a persistent connection. Started via an HTTP upgrade handshake.

```
HTTP Upgrade Handshake:
Client → GET /chat HTTP/1.1
         Upgrade: websocket
         Connection: Upgrade

Server → HTTP/1.1 101 Switching Protocols
         Upgrade: websocket
         Connection: Upgrade

→ Now both sides can send/receive messages freely
```

### Native WebSocket API

```typescript
// Basic WebSocket client
const ws = new WebSocket("wss://api.example.com/ws");

ws.onopen = () => {
  console.log("Connected");
  ws.send(JSON.stringify({ type: "subscribe", channel: "notifications" }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log("Received:", data);
};

ws.onclose = (event) => {
  console.log(`Disconnected: code=${event.code}, reason=${event.reason}`);
};

ws.onerror = (error) => {
  console.error("WebSocket error:", error);
};

// Send a message
ws.send(JSON.stringify({ type: "chat", text: "Hello!" }));

// Close the connection
ws.close(1000, "Normal closure");
```

---

## Socket.io

Socket.io is a library built on top of WebSockets that adds features like automatic reconnection, rooms, namespaces, and fallback to long-polling.

### Server Setup (Node.js)

```typescript
// server.ts
import { createServer } from "http";
import { Server } from "socket.io";

const httpServer = createServer();
const io = new Server(httpServer, {
  cors: {
    origin: "http://localhost:3000",
    methods: ["GET", "POST"],
  },
});

// Connection handler
io.on("connection", (socket) => {
  console.log(`User connected: ${socket.id}`);

  // Join a room
  socket.on("join-room", (roomId: string) => {
    socket.join(roomId);
    socket.to(roomId).emit("user-joined", { userId: socket.id });
    console.log(`${socket.id} joined room ${roomId}`);
  });

  // Chat message
  socket.on(
    "send-message",
    (data: { roomId: string; text: string; sender: string }) => {
      io.to(data.roomId).emit("new-message", {
        id: crypto.randomUUID(),
        text: data.text,
        sender: data.sender,
        timestamp: new Date().toISOString(),
      });
    },
  );

  // Typing indicator
  socket.on("typing", (data: { roomId: string; userName: string }) => {
    socket.to(data.roomId).emit("user-typing", { userName: data.userName });
  });

  // Disconnect
  socket.on("disconnect", (reason) => {
    console.log(`User disconnected: ${socket.id}, reason: ${reason}`);
  });
});

httpServer.listen(3001, () => console.log("Socket.io server on port 3001"));
```

### Rooms and Namespaces

```typescript
// Namespaces — separate concerns
const chatNamespace = io.of("/chat");
const notificationsNamespace = io.of("/notifications");

chatNamespace.on("connection", (socket) => {
  // Only handles chat events
  socket.on("message", (data) => {
    /* ... */
  });
});

notificationsNamespace.on("connection", (socket) => {
  // Only handles notification events
  socket.on("mark-read", (notifId) => {
    /* ... */
  });
});

// Rooms — group sockets within a namespace
// Rooms are server-side only (clients don't know about them)
io.on("connection", (socket) => {
  // Join by project
  socket.join(`project:${projectId}`);

  // Emit to everyone in the project
  io.to(`project:${projectId}`).emit("update", data);

  // Emit to everyone EXCEPT the sender
  socket.to(`project:${projectId}`).emit("update", data);
});
```

### React Client Hook

```typescript
// hooks/useSocket.ts
"use client";

import { useEffect, useRef, useCallback, useState } from "react";
import { io, type Socket } from "socket.io-client";

interface UseSocketOptions {
  url: string;
  autoConnect?: boolean;
}

export function useSocket({ url, autoConnect = true }: UseSocketOptions) {
  const socketRef = useRef<Socket | null>(null);
  const [isConnected, setIsConnected] = useState(false);

  useEffect(() => {
    const socket = io(url, {
      autoConnect,
      reconnection: true,
      reconnectionAttempts: 5,
      reconnectionDelay: 1000,
    });

    socket.on("connect", () => setIsConnected(true));
    socket.on("disconnect", () => setIsConnected(false));

    socketRef.current = socket;

    return () => {
      socket.disconnect();
    };
  }, [url, autoConnect]);

  const emit = useCallback((event: string, data?: unknown) => {
    socketRef.current?.emit(event, data);
  }, []);

  const on = useCallback(
    (event: string, callback: (...args: any[]) => void) => {
      socketRef.current?.on(event, callback);
      return () => {
        socketRef.current?.off(event, callback);
      };
    },
    [],
  );

  return { socket: socketRef.current, isConnected, emit, on };
}
```

### Chat Component

```typescript
// components/Chat.tsx
'use client';

import { useState, useEffect, useRef } from 'react';
import { useSocket } from '@/hooks/useSocket';

interface Message {
  id: string;
  text: string;
  sender: string;
  timestamp: string;
}

export function Chat({ roomId, userName }: { roomId: string; userName: string }) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [typingUser, setTypingUser] = useState<string | null>(null);
  const { emit, on, isConnected } = useSocket({ url: 'http://localhost:3001' });

  useEffect(() => {
    emit('join-room', roomId);

    const unsub1 = on('new-message', (message: Message) => {
      setMessages((prev) => [...prev, message]);
    });

    const unsub2 = on('user-typing', ({ userName }: { userName: string }) => {
      setTypingUser(userName);
      setTimeout(() => setTypingUser(null), 2000);
    });

    return () => { unsub1(); unsub2(); };
  }, [roomId, emit, on]);

  const sendMessage = () => {
    if (!input.trim()) return;
    emit('send-message', { roomId, text: input, sender: userName });
    setInput('');
  };

  const handleTyping = () => {
    emit('typing', { roomId, userName });
  };

  return (
    <div className="flex flex-col h-[500px]">
      <div className="flex-1 overflow-y-auto p-4 space-y-2">
        {messages.map((msg) => (
          <div key={msg.id} className="p-2 bg-gray-100 rounded">
            <span className="font-bold">{msg.sender}:</span> {msg.text}
          </div>
        ))}
      </div>

      {typingUser && <p className="text-sm text-gray-400 px-4">{typingUser} is typing...</p>}

      <div className="flex gap-2 p-4 border-t">
        <input
          value={input}
          onChange={(e) => { setInput(e.target.value); handleTyping(); }}
          onKeyDown={(e) => e.key === 'Enter' && sendMessage()}
          placeholder="Type a message..."
          className="flex-1 border rounded px-3 py-2"
        />
        <button onClick={sendMessage} className="bg-blue-600 text-white px-4 py-2 rounded">
          Send
        </button>
      </div>

      <div className="px-4 pb-2">
        <span className={`text-xs ${isConnected ? 'text-green-500' : 'text-red-500'}`}>
          {isConnected ? '● Connected' : '○ Disconnected'}
        </span>
      </div>
    </div>
  );
}
```

---

## Managed Services (Ably, Pusher)

For serverless or when you don't want to manage WebSocket infrastructure.

### Pusher Example

```typescript
// Server — trigger events
import Pusher from "pusher";

const pusher = new Pusher({
  appId: process.env.PUSHER_APP_ID!,
  key: process.env.PUSHER_KEY!,
  secret: process.env.PUSHER_SECRET!,
  cluster: "us2",
});

// In API route
await pusher.trigger("notifications", "new-notification", {
  id: crypto.randomUUID(),
  title: "New message",
  body: "You have a new message from John",
});
```

```typescript
// Client — subscribe to events
import Pusher from "pusher-js";

const pusher = new Pusher(process.env.NEXT_PUBLIC_PUSHER_KEY!, {
  cluster: "us2",
});
const channel = pusher.subscribe("notifications");

channel.bind("new-notification", (data: Notification) => {
  showNotification(data);
});
```

---

## Connection Management and Reconnection

```typescript
// Robust WebSocket with exponential backoff
class ReconnectingWebSocket {
  private ws: WebSocket | null = null;
  private retries = 0;
  private maxRetries = 10;
  private baseDelay = 1000;

  constructor(
    private url: string,
    private onMessage: (data: unknown) => void,
  ) {
    this.connect();
  }

  private connect() {
    this.ws = new WebSocket(this.url);

    this.ws.onopen = () => {
      this.retries = 0; // Reset on successful connection
    };

    this.ws.onmessage = (event) => {
      this.onMessage(JSON.parse(event.data));
    };

    this.ws.onclose = () => {
      if (this.retries < this.maxRetries) {
        const delay = this.baseDelay * Math.pow(2, this.retries);
        setTimeout(() => {
          this.retries++;
          this.connect();
        }, delay);
      }
    };
  }

  send(data: unknown) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(data));
    }
  }

  disconnect() {
    this.ws?.close(1000, "Client disconnect");
  }
}
```

---

## Key Takeaways

> [!abstract] Summary
>
> - WebSockets = persistent, full-duplex communication
> - **Socket.io** adds rooms, namespaces, auto-reconnection on top of WebSockets
> - Use **rooms** to group users (chat rooms, project channels)
> - Use **namespaces** to separate concerns (`/chat`, `/notifications`)
> - **Managed services** (Pusher, Ably) for serverless or when you don't want to manage infra
> - Always implement **reconnection** with exponential backoff
> - Clean up listeners in `useEffect` return functions to prevent memory leaks
