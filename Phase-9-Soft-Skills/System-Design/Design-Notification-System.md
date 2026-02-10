# Design a Notification System

## Requirements

Design an in-app notification system with real-time delivery, read/unread tracking, user preferences, and category-based filtering.

### Functional Requirements

```markdown
- Real-time notification delivery (< 1 second)
- Notification bell with unread count badge
- Notification list with infinite scroll
- Mark as read (individual and all)
- Notification categories (mentions, comments, system, updates)
- User notification preferences (per channel, per category)
- Push notifications (browser + mobile)
- Notification grouping (e.g., "5 people liked your post")
```

### Non-Functional Requirements

```markdown
- Supports 100K+ concurrent users
- Delivery latency < 1 second
- Handles millions of notifications per day
- Works across multiple tabs/windows
- Graceful degradation to polling if WebSocket fails
```

---

## Architecture Diagram

```mermaid
graph TD
    subgraph Event Sources
        A[User Actions] --> B[Event Bus]
        C[System Events] --> B
        D[Scheduled Jobs] --> B
    end

    subgraph Notification Service
        B --> E[Notification Processor]
        E --> F{User Preferences}
        F -->|In-App| G[WebSocket Server]
        F -->|Push| H[Push Service - FCM/APNs]
        F -->|Email| I[Email Service]
        E --> J[(Notification DB)]
    end

    subgraph Client
        G <-->|WebSocket| K[Browser Client]
        K --> L[Notification Bell]
        K --> M[Notification List]
        K --> N[Toast Notifications]
    end
```

---

## Push Notifications vs In-App

| Feature              | In-App           | Browser Push        | Mobile Push |
| -------------------- | ---------------- | ------------------- | ----------- |
| User must be on site | Yes              | No                  | No          |
| Permission needed    | No               | Yes                 | Yes         |
| Custom UI            | Full control     | Limited (OS native) | Limited     |
| Delivery guarantee   | Only when online | High                | High        |
| Rich content         | Yes (HTML/React) | Limited             | Limited     |
| Dismissal tracking   | Easy             | Hard                | Hard        |

> [!tip] Implement in-app first, then add push
> In-app notifications are the foundation. Push is an enhancement for when users are away.

---

## WebSocket Connection Management

```typescript
class NotificationConnection {
  private ws: WebSocket | null = null;
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;
  private reconnectAttempts = 0;
  private maxReconnectDelay = 30000; // 30 seconds
  private listeners = new Set<(notification: Notification) => void>();

  connect(token: string) {
    if (this.ws?.readyState === WebSocket.OPEN) return;

    this.ws = new WebSocket(`wss://api.example.com/ws/notifications`);

    this.ws.onopen = () => {
      // Authenticate
      this.ws!.send(JSON.stringify({ type: "auth", token }));
      this.reconnectAttempts = 0;
      console.log("Notification WebSocket connected");
    };

    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data);
      if (message.type === "notification") {
        this.listeners.forEach((cb) => cb(message.data));
      }
    };

    this.ws.onclose = (event) => {
      if (!event.wasClean) {
        this.scheduleReconnect(token);
      }
    };

    this.ws.onerror = () => {
      this.ws?.close();
    };
  }

  private scheduleReconnect(token: string) {
    const delay = Math.min(
      1000 * 2 ** this.reconnectAttempts,
      this.maxReconnectDelay,
    );
    this.reconnectAttempts++;

    this.reconnectTimer = setTimeout(() => {
      console.log(`Reconnecting... attempt ${this.reconnectAttempts}`);
      this.connect(token);
    }, delay);
  }

  subscribe(callback: (notification: Notification) => void) {
    this.listeners.add(callback);
    return () => this.listeners.delete(callback);
  }

  disconnect() {
    if (this.reconnectTimer) clearTimeout(this.reconnectTimer);
    this.ws?.close();
    this.ws = null;
  }
}

// Singleton instance
export const notificationConnection = new NotificationConnection();
```

### React Hook

```tsx
function useNotifications() {
  const [notifications, setNotifications] = useState<Notification[]>([]);
  const [unreadCount, setUnreadCount] = useState(0);
  const { data: session } = useSession();

  // Initial fetch
  const { data, fetchNextPage, hasNextPage } = useInfiniteQuery({
    queryKey: ["notifications"],
    queryFn: ({ pageParam }) => fetchNotifications(pageParam),
    getNextPageParam: (lastPage) => lastPage.nextCursor,
    initialPageParam: undefined as string | undefined,
  });

  // Real-time updates via WebSocket
  useEffect(() => {
    if (!session?.token) return;

    notificationConnection.connect(session.token);

    const unsubscribe = notificationConnection.subscribe((notification) => {
      setNotifications((prev) => [notification, ...prev]);
      setUnreadCount((prev) => prev + 1);

      // Show toast for important notifications
      if (notification.priority === "high") {
        toast(notification.title, { description: notification.body });
      }
    });

    return () => {
      unsubscribe();
      notificationConnection.disconnect();
    };
  }, [session?.token]);

  return { notifications, unreadCount, fetchNextPage, hasNextPage };
}
```

---

## Notification Bell with Count Badge

```tsx
function NotificationBell() {
  const { unreadCount } = useNotifications();
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div className="relative">
      <button
        onClick={() => setIsOpen(!isOpen)}
        className="relative p-2 rounded-full hover:bg-gray-100"
        aria-label={`Notifications${unreadCount > 0 ? `, ${unreadCount} unread` : ""}`}
      >
        <BellIcon className="w-6 h-6" />
        {unreadCount > 0 && (
          <span
            className="absolute -top-1 -right-1 w-5 h-5 bg-red-500 text-white 
                       text-xs rounded-full flex items-center justify-center
                       animate-in fade-in"
            aria-hidden="true"
          >
            {unreadCount > 99 ? "99+" : unreadCount}
          </span>
        )}
      </button>

      {isOpen && <NotificationPanel onClose={() => setIsOpen(false)} />}
    </div>
  );
}
```

---

## Notification List with Infinite Scroll

```tsx
function NotificationPanel({ onClose }: { onClose: () => void }) {
  const { notifications, fetchNextPage, hasNextPage, markAllAsRead } =
    useNotifications();
  const [filter, setFilter] = useState<NotificationCategory | "all">("all");

  const filtered =
    filter === "all"
      ? notifications
      : notifications.filter((n) => n.category === filter);

  const loadMoreRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!loadMoreRef.current || !hasNextPage) return;
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) fetchNextPage();
    });
    observer.observe(loadMoreRef.current);
    return () => observer.disconnect();
  }, [fetchNextPage, hasNextPage]);

  return (
    <div
      className="absolute right-0 top-full mt-2 w-96 bg-white rounded-xl 
                    shadow-lg border max-h-[32rem] overflow-hidden flex flex-col z-50"
    >
      {/* Header */}
      <div className="flex items-center justify-between p-4 border-b">
        <h2 className="font-semibold text-lg">Notifications</h2>
        <button
          onClick={markAllAsRead}
          className="text-sm text-blue-600 hover:underline"
        >
          Mark all as read
        </button>
      </div>

      {/* Category Tabs */}
      <div className="flex gap-1 p-2 border-b overflow-x-auto">
        {["all", "mentions", "comments", "system", "updates"].map((cat) => (
          <button
            key={cat}
            onClick={() => setFilter(cat as NotificationCategory | "all")}
            className={cn(
              "px-3 py-1 rounded-full text-sm whitespace-nowrap",
              filter === cat
                ? "bg-blue-100 text-blue-700"
                : "text-gray-600 hover:bg-gray-100",
            )}
          >
            {cat.charAt(0).toUpperCase() + cat.slice(1)}
          </button>
        ))}
      </div>

      {/* Notification List */}
      <div className="overflow-y-auto flex-1">
        {filtered.length === 0 ? (
          <div className="p-8 text-center text-gray-400">No notifications</div>
        ) : (
          filtered.map((notification) => (
            <NotificationItem
              key={notification.id}
              notification={notification}
            />
          ))
        )}
        <div ref={loadMoreRef} />
      </div>
    </div>
  );
}
```

---

## Mark as Read (Optimistic)

```tsx
function useMarkAsRead() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (notificationId: string) =>
      api.patch(`/notifications/${notificationId}/read`),

    onMutate: async (notificationId) => {
      await queryClient.cancelQueries({ queryKey: ["notifications"] });

      const previous = queryClient.getQueryData(["notifications"]);

      // Optimistically mark as read
      queryClient.setQueryData(["notifications"], (old: any) => ({
        ...old,
        pages: old.pages.map((page: any) => ({
          ...page,
          data: page.data.map((n: Notification) =>
            n.id === notificationId
              ? { ...n, readAt: new Date().toISOString() }
              : n,
          ),
        })),
      }));

      return { previous };
    },

    onError: (_err, _id, context) => {
      queryClient.setQueryData(["notifications"], context?.previous);
    },
  });
}
```

---

## Notification Item Component

```tsx
function NotificationItem({ notification }: { notification: Notification }) {
  const markAsRead = useMarkAsRead();
  const isUnread = !notification.readAt;

  return (
    <button
      onClick={() => {
        if (isUnread) markAsRead.mutate(notification.id);
        if (notification.actionUrl) {
          window.location.href = notification.actionUrl;
        }
      }}
      className={cn(
        "w-full text-left p-4 hover:bg-gray-50 border-b flex gap-3",
        isUnread && "bg-blue-50/50",
      )}
    >
      {/* Avatar / Icon */}
      <div className="flex-shrink-0">
        {notification.actor ? (
          <img
            src={notification.actor.avatarUrl}
            alt={notification.actor.name}
            className="w-10 h-10 rounded-full"
          />
        ) : (
          <div className="w-10 h-10 rounded-full bg-gray-200 flex items-center justify-center">
            <NotificationIcon category={notification.category} />
          </div>
        )}
      </div>

      {/* Content */}
      <div className="flex-1 min-w-0">
        <p className="text-sm">
          <span className="font-medium">{notification.actor?.name}</span>{" "}
          {notification.body}
        </p>
        <time className="text-xs text-gray-400 mt-1 block">
          {formatRelativeTime(notification.createdAt)}
        </time>
      </div>

      {/* Unread indicator */}
      {isUnread && (
        <div className="w-2 h-2 rounded-full bg-blue-600 flex-shrink-0 mt-2" />
      )}
    </button>
  );
}
```

---

## User Preferences

```tsx
interface NotificationPreferences {
  channels: {
    inApp: boolean;
    email: boolean;
    push: boolean;
  };
  categories: {
    mentions: { inApp: boolean; email: boolean; push: boolean };
    comments: { inApp: boolean; email: boolean; push: boolean };
    system: { inApp: boolean; email: boolean; push: boolean };
    updates: { inApp: boolean; email: boolean; push: boolean };
  };
  quietHours: {
    enabled: boolean;
    start: string; // "22:00"
    end: string; // "08:00"
  };
}
```

```mermaid
flowchart TD
    A[Event Occurs] --> B{Check User Preferences}
    B -->|In-App Enabled| C[Send WebSocket]
    B -->|Email Enabled| D{Quiet Hours?}
    D -->|No| E[Send Email]
    D -->|Yes| F[Queue for Later]
    B -->|Push Enabled| G[Send Push Notification]
    B -->|Disabled| H[Skip]
```

---

## Data Model

```typescript
interface Notification {
  id: string;
  userId: string;
  category: "mention" | "comment" | "system" | "update";
  priority: "low" | "medium" | "high";
  title: string;
  body: string;
  actor?: {
    id: string;
    name: string;
    avatarUrl: string;
  };
  actionUrl?: string;
  metadata?: Record<string, unknown>;
  groupKey?: string; // For notification grouping
  readAt: string | null;
  createdAt: string;
}

interface NotificationGroup {
  groupKey: string;
  notifications: Notification[];
  latestAt: string;
  count: number;
  summary: string; // "Alice and 4 others liked your post"
}
```

> [!warning] Don't fetch all notifications at once
> Use cursor-based pagination. Most users only look at the first 20-30 notifications.

---

## Multi-Tab Synchronization

Use `BroadcastChannel` to sync notification state across tabs:

```typescript
const channel = new BroadcastChannel("notifications");

// When a notification is marked as read in one tab
channel.postMessage({ type: "MARK_READ", notificationId: "123" });

// Listen in all other tabs
channel.onmessage = (event) => {
  if (event.data.type === "MARK_READ") {
    queryClient.invalidateQueries({ queryKey: ["notifications"] });
  }
};
```

---

## Key Takeaways

> [!tip] Notification system design principles
>
> 1. **WebSocket for real-time** — with polling fallback
> 2. **Optimistic updates** — mark-as-read should feel instant
> 3. **Respect user preferences** — per-category, per-channel controls
> 4. **Paginate the list** — cursor-based with infinite scroll
> 5. **Group related notifications** — "5 people liked..." beats 5 separate items
> 6. **Multi-tab sync** — BroadcastChannel keeps tabs consistent
> 7. **Exponential backoff** — for WebSocket reconnection

---

## Further Reading

- [[Design-Infinite-Scroll]] — Notification list scrolling
- [[Design-Collaborative-Editor]] — Real-time presence patterns
- [[Design-Dashboard]] — Alert notifications for metrics
