# Design a Dashboard with Complex Data Visualizations

## Requirements

Design a dashboard for displaying complex data — real-time metrics, charts, filters, and downloadable reports.

### Functional Requirements

```markdown
- Multiple chart types: line, bar, pie, area, scatter
- Real-time data updates (polling or streaming)
- Interactive filters: date range, categories, segments
- Responsive layouts that adapt charts to screen size
- Export data as CSV/PDF
- Customizable dashboard (drag-and-drop widgets)
- Drill-down from summary to detail views
```

### Non-Functional Requirements

```markdown
- Handle datasets with 100K+ data points
- Charts render in < 500ms
- Dashboard loads in < 3 seconds
- Works on tablets and desktops
- Accessible chart descriptions
```

---

## Architecture and Component Breakdown

```mermaid
graph TD
    subgraph Dashboard Page
        A[DashboardLayout] --> B[FilterBar]
        A --> C[WidgetGrid]
        C --> D[ChartWidget]
        C --> E[MetricCard]
        C --> F[TableWidget]
        D --> G[LineChart]
        D --> H[BarChart]
        D --> I[PieChart]
    end
    
    subgraph Data Layer
        J[React Query] --> K[REST API]
        J --> L[WebSocket Stream]
        J --> M[Cache Layer]
    end
    
    subgraph Export
        N[CSV Generator]
        O[PDF Generator]
    end
    
    B -->|Filter State| J
    J --> C
    C --> N
    C --> O
```

---

## Chart Libraries Comparison

| Library | Best For | Bundle Size | React Support |
|---|---|---|---|
| **Recharts** | Simple, declarative charts | ~60KB | First-class (React components) |
| **Victory** | Customizable, animated | ~50KB | First-class |
| **Chart.js + react-chartjs-2** | Quick setup, many chart types | ~70KB | Wrapper |
| **D3.js** | Custom, complex visualizations | ~30KB (core) | Manual integration |
| **Nivo** | Beautiful defaults, many types | ~varies | First-class |
| **Visx** (Airbnb) | Low-level D3 + React | ~modular | First-class |

> [!tip] Start with Recharts for most dashboards
> It's declarative, composable, and handles 90% of dashboard charting needs. Reach for D3 only when you need something Recharts can't do.

### Recharts Example

```tsx
import {
  LineChart, Line, XAxis, YAxis, CartesianGrid,
  Tooltip, Legend, ResponsiveContainer,
} from 'recharts';

interface MetricData {
  date: string;
  revenue: number;
  orders: number;
  visitors: number;
}

function RevenueChart({ data }: { data: MetricData[] }) {
  return (
    <ResponsiveContainer width="100%" height={400}>
      <LineChart data={data} margin={{ top: 5, right: 30, left: 20, bottom: 5 }}>
        <CartesianGrid strokeDasharray="3 3" />
        <XAxis 
          dataKey="date" 
          tickFormatter={(date) => new Date(date).toLocaleDateString('en-US', { 
            month: 'short', day: 'numeric' 
          })}
        />
        <YAxis yAxisId="left" tickFormatter={(v) => `$${v.toLocaleString()}`} />
        <YAxis yAxisId="right" orientation="right" />
        <Tooltip 
          formatter={(value: number, name: string) => [
            name === 'revenue' ? `$${value.toLocaleString()}` : value.toLocaleString(),
            name.charAt(0).toUpperCase() + name.slice(1)
          ]}
        />
        <Legend />
        <Line yAxisId="left" type="monotone" dataKey="revenue" stroke="#3b82f6" strokeWidth={2} />
        <Line yAxisId="right" type="monotone" dataKey="orders" stroke="#10b981" strokeWidth={2} />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

---

## Data Fetching Strategy

### Polling for Near Real-Time

```tsx
import { useQuery } from '@tanstack/react-query';

function useDashboardMetrics(filters: DashboardFilters) {
  return useQuery({
    queryKey: ['dashboard', 'metrics', filters],
    queryFn: () => fetchMetrics(filters),
    refetchInterval: 30_000, // Poll every 30 seconds
    staleTime: 15_000,       // Data fresh for 15 seconds
    placeholderData: (prev) => prev, // Keep showing old data while fetching
  });
}
```

### Server-Sent Events (SSE) for Streaming

```tsx
function useRealtimeMetrics(dashboardId: string) {
  const [metrics, setMetrics] = useState<RealtimeMetric[]>([]);

  useEffect(() => {
    const eventSource = new EventSource(`/api/dashboards/${dashboardId}/stream`);

    eventSource.onmessage = (event) => {
      const data = JSON.parse(event.data) as RealtimeMetric;
      setMetrics((prev) => [...prev.slice(-99), data]); // Keep last 100
    };

    eventSource.onerror = () => {
      eventSource.close();
      // Reconnect logic...
    };

    return () => eventSource.close();
  }, [dashboardId]);

  return metrics;
}
```

### WebSocket for Bidirectional Real-Time

```tsx
function useWebSocketMetrics(dashboardId: string) {
  const [metrics, setMetrics] = useState<MetricUpdate[]>([]);
  const wsRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    const ws = new WebSocket(`wss://api.example.com/ws/dashboard/${dashboardId}`);
    wsRef.current = ws;

    ws.onopen = () => {
      ws.send(JSON.stringify({ type: 'subscribe', channels: ['revenue', 'orders'] }));
    };

    ws.onmessage = (event) => {
      const update = JSON.parse(event.data);
      setMetrics((prev) => [...prev, update]);
    };

    return () => ws.close();
  }, [dashboardId]);

  return metrics;
}
```

```mermaid
flowchart LR
    A[Polling] -->|Simple, HTTP-based| B[Every 30s]
    C[SSE] -->|Server push, one-way| D[As events occur]
    E[WebSocket] -->|Bidirectional, persistent| F[Sub-second latency]
    
    style A fill:#ffd93d,color:#333
    style C fill:#6bcb77,color:#fff
    style E fill:#3b82f6,color:#fff
```

> [!note] Choose based on requirements
> - **Polling:** Simple, works everywhere, good for 30s+ intervals
> - **SSE:** One-way server push, automatic reconnection, good for event streams
> - **WebSocket:** Bidirectional, lowest latency, needed for interactive features

---

## Caching and Data Aggregation

### Client-Side Aggregation

```typescript
interface RawDataPoint {
  timestamp: string;
  value: number;
}

function aggregateByPeriod(
  data: RawDataPoint[],
  period: 'hour' | 'day' | 'week' | 'month'
): AggregatedPoint[] {
  const grouped = new Map<string, number[]>();

  data.forEach((point) => {
    const key = getGroupKey(point.timestamp, period);
    const group = grouped.get(key) ?? [];
    group.push(point.value);
    grouped.set(key, group);
  });

  return Array.from(grouped.entries()).map(([key, values]) => ({
    period: key,
    avg: values.reduce((a, b) => a + b, 0) / values.length,
    min: Math.min(...values),
    max: Math.max(...values),
    sum: values.reduce((a, b) => a + b, 0),
    count: values.length,
  }));
}
```

---

## Responsive Layouts for Charts

```tsx
function DashboardGrid({ widgets }: { widgets: Widget[] }) {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6">
      {widgets.map((widget) => (
        <div
          key={widget.id}
          className={cn(
            'bg-white rounded-xl shadow-sm border p-6',
            widget.size === 'full' && 'md:col-span-2 xl:col-span-3',
            widget.size === 'half' && 'xl:col-span-2',
          )}
        >
          <WidgetHeader title={widget.title} onSettings={() => {}} />
          <div className="mt-4">
            <WidgetContent widget={widget} />
          </div>
        </div>
      ))}
    </div>
  );
}
```

### Metric Cards

```tsx
function MetricCard({ title, value, change, trend }: MetricCardProps) {
  return (
    <div className="bg-white rounded-xl shadow-sm border p-6">
      <p className="text-sm text-gray-500 font-medium">{title}</p>
      <p className="text-3xl font-bold mt-2">{value}</p>
      <div className={cn(
        'flex items-center mt-2 text-sm font-medium',
        trend === 'up' ? 'text-green-600' : 'text-red-600'
      )}>
        {trend === 'up' ? '↑' : '↓'} {change}%
        <span className="text-gray-400 ml-1">vs last period</span>
      </div>
    </div>
  );
}
```

---

## Export / Download Functionality

### CSV Export

```typescript
function exportToCsv(data: Record<string, unknown>[], filename: string) {
  if (data.length === 0) return;

  const headers = Object.keys(data[0]);
  const csvRows = [
    headers.join(','),
    ...data.map((row) =>
      headers.map((h) => {
        const val = String(row[h] ?? '');
        // Escape values with commas or quotes
        return val.includes(',') || val.includes('"') 
          ? `"${val.replace(/"/g, '""')}"` 
          : val;
      }).join(',')
    ),
  ];

  const blob = new Blob([csvRows.join('\n')], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${filename}-${new Date().toISOString().split('T')[0]}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}
```

### PDF Export (via server)

```tsx
async function exportToPdf(dashboardId: string, filters: DashboardFilters) {
  const res = await fetch('/api/dashboards/export/pdf', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ dashboardId, filters }),
  });

  const blob = await res.blob();
  const url = URL.createObjectURL(blob);
  window.open(url, '_blank');
  URL.revokeObjectURL(url);
}
```

---

## Filter Bar with URL State

```tsx
import { useSearchParams, useRouter } from 'next/navigation';

function FilterBar() {
  const searchParams = useSearchParams();
  const router = useRouter();

  const updateFilter = (key: string, value: string) => {
    const params = new URLSearchParams(searchParams);
    params.set(key, value);
    router.push(`?${params.toString()}`);
  };

  return (
    <div className="flex gap-4 flex-wrap">
      <DateRangePicker
        value={searchParams.get('dateRange') ?? 'last7d'}
        onChange={(v) => updateFilter('dateRange', v)}
      />
      <Select
        value={searchParams.get('category') ?? 'all'}
        onChange={(v) => updateFilter('category', v)}
        options={categories}
      />
      <Select
        value={searchParams.get('segment') ?? 'all'}
        onChange={(v) => updateFilter('segment', v)}
        options={segments}
      />
    </div>
  );
}
```

---

## Key Takeaways

> [!tip] Dashboard design principles
> 1. **Start with Recharts** — covers 90% of dashboard charts
> 2. **Use polling for simplicity** — SSE/WebSocket for sub-second updates
> 3. **Aggregate on the server** — don't send raw data to the client
> 4. **Responsive grid layout** — charts must work on tablets
> 5. **URL-based filters** — shareable, bookmarkable dashboard views
> 6. **Export to CSV/PDF** — stakeholders always need downloadable data
> 7. **Loading states per widget** — don't block the whole dashboard

---

## Further Reading

- [[Design-Infinite-Scroll]] — Data tables with pagination
- [[Design-Notification-System]] — Alert on metric thresholds
- [[Design-Search-Autocomplete]] — Search within dashboard data
