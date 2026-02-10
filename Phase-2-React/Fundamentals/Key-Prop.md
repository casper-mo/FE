# Key Prop — Why It Matters and Re-mounting Behavior

The `key` prop is one of the most misunderstood features in React. It's not just a way to suppress warnings — it's a **critical hint** that tells React how to match elements across renders during reconciliation.

---

## How React Uses Keys

When React renders a list of elements, it needs to figure out which items are **new**, **removed**, or **reordered**. Without keys, React compares elements **by position** (index). With keys, React matches elements **by identity**.

### Without Keys (Positional Matching)

```jsx
// Render 1:
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

// Render 2 — "Cherry" inserted at the beginning:
<ul>
  <li>Cherry</li>   // React thinks: Apple → Cherry (update text)
  <li>Apple</li>    // React thinks: Banana → Apple (update text)
  <li>Banana</li>   // React thinks: new element (mount)
</ul>

// Result: React updates ALL three items instead of just inserting one.
```

### With Keys (Identity Matching)

```jsx
// Render 1:
<ul>
  <li key="a">Apple</li>
  <li key="b">Banana</li>
</ul>

// Render 2 — "Cherry" inserted at the beginning:
<ul>
  <li key="c">Cherry</li>  // React: new key "c" → mount
  <li key="a">Apple</li>   // React: key "a" exists → reuse, move
  <li key="b">Banana</li>  // React: key "b" exists → reuse, move
</ul>

// Result: React only mounts "Cherry" and reorders the rest.
```

---

## Why Index as Key is Problematic

Using `index` as a key is the most common mistake. It works **only** when the list is static and never reordered.

### The Bug: State Gets Mixed Up

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Buy milk' },
    { id: 2, text: 'Walk dog' },
    { id: 3, text: 'Clean house' },
  ]);

  const removeTodo = (id) => {
    setTodos(todos.filter((t) => t.id !== id));
  };

  return (
    <ul>
      {todos.map((todo, index) => (
        // ❌ Using index as key
        <TodoItem key={index} todo={todo} onRemove={removeTodo} />
      ))}
    </ul>
  );
}

function TodoItem({ todo, onRemove }) {
  const [checked, setChecked] = useState(false);

  return (
    <li>
      <input
        type="checkbox"
        checked={checked}
        onChange={() => setChecked(!checked)}
      />
      {todo.text}
      <button onClick={() => onRemove(todo.id)}>Remove</button>
    </li>
  );
}
```

**Scenario:**

1. User checks "Buy milk" (index 0).
2. User removes "Buy milk".
3. "Walk dog" moves to index 0.
4. React sees: key `0` still exists → **reuses** the component.
5. The checkbox state (checked=true) stays on "Walk dog"!

```
Before removal:
  key=0 → "Buy milk" ✅ (checked)
  key=1 → "Walk dog"
  key=2 → "Clean house"

After removing "Buy milk":
  key=0 → "Walk dog" ✅ (checked!) ← BUG: inherited old state
  key=1 → "Clean house"
```

### The Fix: Use Stable IDs

```jsx
{todos.map((todo) => (
  // ✅ Using stable, unique ID from data
  <TodoItem key={todo.id} todo={todo} onRemove={removeTodo} />
))}
```

---

## When Index as Key is Acceptable

Index keys are fine **only** when ALL of these are true:

1. The list is **static** (no additions, removals, or reordering).
2. Items have **no state** or controlled inputs.
3. Items have **no unique IDs** available.

```jsx
// ✅ OK — static list, no state in items
const colors = ['Red', 'Green', 'Blue'];

function ColorList() {
  return (
    <ul>
      {colors.map((color, index) => (
        <li key={index}>{color}</li>
      ))}
    </ul>
  );
}
```

---

## Generating Stable Keys

### From Data (Best)

```jsx
// Database records have IDs
{users.map(user => <UserCard key={user.id} user={user} />)}

// API responses usually have unique identifiers
{posts.map(post => <Post key={post.slug} post={post} />)}
```

### Composite Keys

```jsx
// Combine fields for uniqueness when no single ID exists
{events.map(event => (
  <Event key={`${event.date}-${event.title}`} event={event} />
))}
```

### Generated IDs (On Creation, Not Render)

```jsx
import { v4 as uuid } from 'uuid';

// ✅ Generate ID when creating the item
const addTodo = (text) => {
  setTodos([...todos, { id: uuid(), text }]);
};

// ❌ NEVER generate keys during render
{todos.map(todo => (
  <TodoItem key={uuid()} todo={todo} /> // 🔴 New key every render = remount every time!
))}
```

> [!danger] Never use `Math.random()` or `uuid()` as a key inside `map()`. A new key on every render forces React to unmount and remount every item, destroying state and killing performance.

---

## Forcing Re-mount with Key Change

You can **intentionally** change a key to force React to destroy and recreate a component. This is a powerful pattern for resetting state.

### Resetting a Form

```jsx
function App() {
  const [selectedUserId, setSelectedUserId] = useState(1);

  return (
    <div>
      <UserSelector onSelect={setSelectedUserId} />
      {/* When selectedUserId changes, the key changes → 
          ProfileForm unmounts and remounts with fresh state */}
      <ProfileForm key={selectedUserId} userId={selectedUserId} />
    </div>
  );
}

function ProfileForm({ userId }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  // No need to manually reset state when userId changes —
  // the key change handles it by remounting the component.

  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Name" />
      <input value={email} onChange={(e) => setEmail(e.target.value)} placeholder="Email" />
    </form>
  );
}
```

### Restarting an Animation

```jsx
function App() {
  const [messageId, setMessageId] = useState(1);

  return (
    <div>
      {/* Key change → component remounts → animation restarts */}
      <Toast key={messageId} message={`Message #${messageId}`} />
      <button onClick={() => setMessageId((id) => id + 1)}>Next Message</button>
    </div>
  );
}
```

### Resetting Uncontrolled Inputs

```jsx
function SearchPage() {
  const [category, setCategory] = useState('all');

  return (
    <div>
      <CategoryTabs selected={category} onSelect={setCategory} />
      {/* Key forces the search input to reset when switching categories */}
      <SearchBar key={category} category={category} />
    </div>
  );
}
```

---

## Performance Implications

### Bad Keys = Poor Performance

```jsx
// ❌ Random keys — every item remounts on every render
{items.map(item => (
  <ExpensiveComponent key={Math.random()} data={item} />
))}
// Result: n items × full mount cycle = terrible performance
```

### Duplicate Keys = Unpredictable Behavior

```jsx
// ❌ Duplicate keys — React can't distinguish elements
const items = [
  { id: 1, name: 'A' },
  { id: 1, name: 'B' }, // same id!
];

{items.map(item => (
  <Item key={item.id} name={item.name} />
))}
// React warns: "Encountered two children with the same key"
// Behavior is undefined — one item may be skipped or overwritten
```

### Good Keys = Efficient Updates

```jsx
// ✅ Stable, unique keys — React can precisely track each element
{items.map(item => (
  <Item key={item.id} data={item} />
))}
// Result: only changed items update, reordering is efficient
```

---

## Keys Outside of Lists

Keys aren't only for lists. Any element can have a key, and changing it forces a remount.

```jsx
// Using key to reset a component when a prop changes
function Editor({ documentId }) {
  return <TextEditor key={documentId} docId={documentId} />;
}

// Using key on non-list siblings
function Layout({ page }) {
  return (
    <div>
      <Sidebar key="sidebar" />
      <Content key={page} pageId={page} /> {/* remounts on page change */}
    </div>
  );
}
```

---

## Quick Decision Tree

```
Do I need a key?
├── Rendering a list with .map()? → YES, always add a key
│   ├── Data has unique IDs? → Use the ID
│   ├── Data has unique combination of fields? → Use composite key
│   └── Static list, no state in items? → Index is acceptable
├── Want to reset component state on prop change? → Use key={prop}
└── Not rendering a list? → Usually not needed
```

---

## Key Takeaways

- Keys help React **identify** which elements changed, were added, or removed.
- **Index as key** causes bugs when the list is reordered or items are added/removed — state gets attached to the wrong elements.
- Always use **stable, unique identifiers** from your data.
- **Never generate keys during render** (`Math.random()`, `uuid()` in `map()`).
- Changing a key **forces a full remount** — use this intentionally to reset state.
- Duplicate keys cause unpredictable behavior.
- Good keys improve performance; bad keys destroy it.
