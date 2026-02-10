# Design a Real-Time Collaborative Editor

## Requirements

| Requirement         | Details                                              |
| ------------------- | ---------------------------------------------------- |
| Multi-user editing  | Multiple users edit the same document simultaneously |
| Cursor presence     | See other users' cursors and selections in real-time |
| Conflict resolution | No data loss when two users edit the same section    |
| Undo/redo           | Per-user undo history that doesn't affect others     |
| Offline support     | Queue changes while offline, sync when reconnected   |
| Persistence         | Auto-save to server, version history                 |
| Rich text           | Bold, italic, headings, lists, code blocks           |

> [!note] This is one of the hardest frontend system design problems
> Google Docs, Notion, and Figma each spent years perfecting this. The goal here is to understand the architecture and trade-offs.

---

## Architecture Overview

```mermaid
graph TD
    subgraph Clients
        A[User A - Browser]
        B[User B - Browser]
        C[User C - Browser]
    end

    subgraph Server
        D[WebSocket Server]
        E[CRDT/OT Engine]
        F[Persistence Layer]
    end

    subgraph Storage
        G[(Document DB)]
        H[(Change History)]
    end

    A <-->|WebSocket| D
    B <-->|WebSocket| D
    C <-->|WebSocket| D
    D <--> E
    E <--> F
    F --> G
    F --> H
```

---

## CRDT vs OT (Operational Transform)

This is the core architectural decision. How do you handle simultaneous edits?

### Operational Transform (OT)

Used by Google Docs. A central server transforms operations to resolve conflicts.

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Server
    participant B as User B

    A->>S: Insert "hello" at pos 0
    B->>S: Insert "world" at pos 0
    S->>S: Transform: B's op becomes pos 5
    S->>A: Insert "world" at pos 5
    S->>B: Insert "hello" at pos 0
    Note over A,B: Both see "helloworld"
```

**Pros:** Well-understood, works with server authority
**Cons:** Requires central server, complex transformation functions, hard to implement for rich text

### CRDT (Conflict-free Replicated Data Type)

Used by Figma and many modern editors. Each client can resolve conflicts independently.

```mermaid
sequenceDiagram
    participant A as User A
    participant B as User B

    Note over A: Insert 'H' with unique ID
    Note over B: Insert 'W' with unique ID
    A->>B: Broadcast change
    B->>A: Broadcast change
    Note over A,B: Both converge to same state<br/>using deterministic merge rules
```

**Pros:** Works peer-to-peer, no central authority needed, offline-friendly
**Cons:** Larger memory footprint, eventual consistency, complex data structures

### Comparison

| Factor             | OT                  | CRDT                    |
| ------------------ | ------------------- | ----------------------- |
| Server requirement | Required (central)  | Optional (P2P possible) |
| Offline support    | Limited             | Excellent               |
| Memory usage       | Lower               | Higher                  |
| Complexity         | Transform functions | Merge algorithms        |
| Consistency        | Strong (via server) | Eventual                |
| Latency            | Server round-trip   | Local-first             |
| Used by            | Google Docs         | Figma, Notion           |

> [!tip] For most new projects, go with CRDT
> Libraries like Yjs and Automerge make it practical. OT is harder to implement and requires server coordination.

---

## Libraries

### Yjs

The most popular CRDT library for JavaScript.

```typescript
import * as Y from "yjs";
import { WebsocketProvider } from "y-websocket";
import { yCollab } from "y-codemirror.next";

// Create a shared document
const ydoc = new Y.Doc();

// Connect to sync server
const provider = new WebsocketProvider(
  "wss://your-server.com",
  "document-id-123",
  ydoc,
);

// Get shared text type
const ytext = ydoc.getText("content");

// Observe changes
ytext.observe((event) => {
  console.log("Text changed:", event.changes);
});

// Make local edit
ytext.insert(0, "Hello, world!");
```

### Automerge

Alternative CRDT library with a more document-oriented API:

```typescript
import { next as Automerge } from "@automerge/automerge";

// Create a document
let doc = Automerge.init();
doc = Automerge.change(doc, (d) => {
  d.text = new Automerge.Text();
  d.text.insertAt(0, ..."Hello".split(""));
});

// Merge changes from another peer
const merged = Automerge.merge(doc, remoteDoc);
```

---

## WebSocket for Real-Time Sync

### Connection Management

```typescript
class CollaborationClient {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 10;
  private pendingChanges: Change[] = [];

  connect(documentId: string, userId: string) {
    this.ws = new WebSocket(
      `wss://api.example.com/collab/${documentId}?userId=${userId}`,
    );

    this.ws.onopen = () => {
      this.reconnectAttempts = 0;
      this.flushPendingChanges();
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      this.handleMessage(message);
    };

    this.ws.onclose = () => {
      this.attemptReconnect(documentId, userId);
    };
  }

  private attemptReconnect(docId: string, userId: string) {
    if (this.reconnectAttempts >= this.maxReconnectAttempts) return;

    const delay = Math.min(1000 * Math.pow(2, this.reconnectAttempts), 30000); // Exponential backoff, max 30s

    setTimeout(() => {
      this.reconnectAttempts++;
      this.connect(docId, userId);
    }, delay);
  }

  sendChange(change: Change) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify({ type: "change", payload: change }));
    } else {
      this.pendingChanges.push(change); // Queue for offline
    }
  }

  private flushPendingChanges() {
    while (this.pendingChanges.length > 0) {
      const change = this.pendingChanges.shift()!;
      this.sendChange(change);
    }
  }

  private handleMessage(message: CollabMessage) {
    switch (message.type) {
      case "change":
        // Apply remote change to local CRDT
        break;
      case "presence":
        // Update cursor/selection display
        break;
      case "sync":
        // Full document sync on reconnect
        break;
    }
  }
}
```

---

## Presence Indicators

Show real-time cursor positions and selections of other users.

```typescript
interface UserPresence {
  userId: string;
  name: string;
  color: string; // Unique color per user
  cursor: {
    line: number;
    column: number;
  } | null;
  selection: {
    anchor: { line: number; column: number };
    head: { line: number; column: number };
  } | null;
  lastActive: number; // Timestamp
}

// Broadcast presence on cursor move (throttled)
const broadcastPresence = throttle((cursor: CursorPosition) => {
  provider.awareness.setLocalStateField("cursor", cursor);
}, 100); // Max 10 updates/second
```

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Server
    participant B as User B

    A->>S: Cursor at line 5, col 10
    S->>B: User A cursor: line 5, col 10
    Note over B: Render User A's cursor<br/>with their color & name

    B->>S: Selection: line 3-7
    S->>A: User B selecting: line 3-7
    Note over A: Render User B's selection<br/>highlight
```

### Presence UI Component

```tsx
function CollaboratorCursor({ presence }: { presence: UserPresence }) {
  if (!presence.cursor) return null;

  return (
    <div
      className="absolute pointer-events-none"
      style={{
        top: `${presence.cursor.line * LINE_HEIGHT}px`,
        left: `${presence.cursor.column * CHAR_WIDTH}px`,
      }}
    >
      {/* Cursor line */}
      <div className="w-0.5 h-5" style={{ backgroundColor: presence.color }} />
      {/* Name tag */}
      <span
        className="text-xs text-white px-1 rounded-sm whitespace-nowrap"
        style={{ backgroundColor: presence.color }}
      >
        {presence.name}
      </span>
    </div>
  );
}
```

---

## Undo/Redo in Collaborative Context

Undo in a collaborative editor is fundamentally different from single-user undo:

> [!warning] Naive undo breaks collaboration
> If User A types "hello" and User B types "world", pressing Ctrl+Z should undo YOUR last action, not the global last action.

### Per-User Undo Stack

```typescript
// Each user maintains their own undo stack
// CRDT handles this natively in Yjs:
const undoManager = new Y.UndoManager(ytext, {
  // Only undo changes made by this user
  trackedOrigins: new Set([ydoc.clientID]),
});

// Undo: reverts this user's last change
undoManager.undo();

// Redo: re-applies this user's last undone change
undoManager.redo();
```

---

## Data Model

```typescript
interface Document {
  id: string;
  title: string;
  content: Y.Text; // CRDT text type
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
  collaborators: Collaborator[];
  version: number;
}

interface Collaborator {
  userId: string;
  name: string;
  avatar: string;
  color: string;
  permission: "owner" | "editor" | "viewer";
  lastActive: Date;
}

interface ChangeHistory {
  documentId: string;
  userId: string;
  timestamp: Date;
  snapshot: Uint8Array; // CRDT state snapshot
  description?: string; // "Added introduction section"
}
```

---

## Full Architecture Diagram

```mermaid
graph TD
    subgraph "Client (Browser)"
        A[Editor UI<br/>TipTap / ProseMirror] --> B[CRDT Layer<br/>Yjs]
        B --> C[Awareness Protocol<br/>Presence]
        B --> D[Undo Manager<br/>Per-user stack]
        B --> E[WebSocket Provider<br/>y-websocket]
        A --> F[Toolbar<br/>Formatting]
    end

    subgraph "Sync Server"
        E <-->|WebSocket| G[y-websocket Server]
        G --> H[Document State<br/>In-memory CRDT]
        G --> I[Persistence<br/>Debounced save]
    end

    subgraph "Storage"
        I --> J[(PostgreSQL<br/>Metadata)]
        I --> K[(S3/R2<br/>CRDT Snapshots)]
        I --> L[(Redis<br/>Active sessions)]
    end

    subgraph "API Server"
        M[REST API] --> J
        M --> N[Auth & Permissions]
    end
```

---

## Key Takeaways

> [!tip] Collaborative editor design principles
>
> 1. **Choose CRDT over OT** for new projects — better offline support, simpler architecture
> 2. **Use Yjs** — mature, well-tested, great ecosystem of bindings
> 3. **Throttle presence updates** — 10/second is plenty
> 4. **Per-user undo stacks** — never undo someone else's work
> 5. **Exponential backoff for reconnection** — don't flood the server
> 6. **Queue changes offline** — sync when connection restores
> 7. **Snapshot periodically** — for version history and fast initial load
> 8. **Test with latency simulation** — real networks are unreliable

---

## Further Reading

- [[Design-Notification-System]] — Real-time communication patterns
- [[Design-Dashboard]] — Real-time data display
