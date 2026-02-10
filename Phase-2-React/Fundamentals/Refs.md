# Refs: `useRef`, `forwardRef`, `useImperativeHandle`

Refs provide a way to access DOM nodes or persist mutable values across renders **without triggering a re-render**.

---

## `useRef` — The Basics

`useRef` returns a mutable object with a `.current` property that persists for the full lifetime of the component.

```jsx
const ref = useRef(initialValue);
// ref = { current: initialValue }
```

### Two Primary Use Cases

1. **Accessing DOM elements**
2. **Storing mutable values that don't trigger re-renders**

---

## Use Case 1: DOM References

```jsx
import { useRef, useEffect } from 'react';

function AutoFocusInput() {
  const inputRef = useRef(null);

  useEffect(() => {
    // inputRef.current is the actual DOM <input> element
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} placeholder="I auto-focus on mount" />;
}
```

### Scrolling to an Element

```jsx
function ScrollToSection() {
  const sectionRef = useRef(null);

  const handleClick = () => {
    sectionRef.current.scrollIntoView({ behavior: 'smooth' });
  };

  return (
    <div>
      <button onClick={handleClick}>Scroll Down</button>
      {/* ... lots of content ... */}
      <section ref={sectionRef}>
        <h2>Target Section</h2>
      </section>
    </div>
  );
}
```

### Measuring DOM Elements

```jsx
function MeasureBox() {
  const boxRef = useRef(null);
  const [dimensions, setDimensions] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const { width, height } = boxRef.current.getBoundingClientRect();
    setDimensions({ width, height });
  }, []);

  return (
    <div>
      <div ref={boxRef} style={{ padding: 20, border: '1px solid black' }}>
        Measure me!
      </div>
      <p>Width: {dimensions.width}px, Height: {dimensions.height}px</p>
    </div>
  );
}
```

---

## Use Case 2: Mutable Values (No Re-render)

> [!important] Changing `ref.current` does **NOT** trigger a re-render. This is the key difference between `useRef` and `useState`.

### Tracking Previous Value

```jsx
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;
  });

  return ref.current; // returns the value from the PREVIOUS render
}

function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);

  return (
    <div>
      <p>Now: {count}, Before: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

### Storing Interval/Timeout IDs

```jsx
function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef(null);

  const start = () => {
    if (intervalRef.current) return; // prevent multiple intervals
    intervalRef.current = setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);
  };

  const stop = () => {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  };

  useEffect(() => {
    return () => clearInterval(intervalRef.current); // cleanup on unmount
  }, []);

  return (
    <div>
      <p>{seconds}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

### Render Count Tracker

```jsx
function RenderCounter() {
  const renderCount = useRef(0);

  renderCount.current += 1; // mutating ref — no re-render triggered

  return <p>This component rendered {renderCount.current} times</p>;
}
```

---

## `useRef` vs `useState`

| Feature                | `useRef`                     | `useState`                    |
| ---------------------- | ---------------------------- | ----------------------------- |
| Triggers re-render     | ❌ No                        | ✅ Yes                        |
| Persists across renders| ✅ Yes                        | ✅ Yes                        |
| Mutable               | ✅ Yes (directly)             | ❌ No (use setter)            |
| Use case              | DOM refs, timers, prev values | UI state that affects render  |

---

## `forwardRef` — Passing Refs to Child Components

By default, you **cannot** pass a `ref` prop to a function component — it doesn't have a DOM node to attach to. `forwardRef` solves this.

```jsx
import { forwardRef, useRef } from 'react';

// Child component that forwards its ref to the inner <input>
const FancyInput = forwardRef(function FancyInput(props, ref) {
  return (
    <div className="fancy-wrapper">
      <input ref={ref} {...props} />
    </div>
  );
});

// Parent can now get a ref to the <input> inside FancyInput
function Parent() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus(); // focuses the inner <input>
  };

  return (
    <div>
      <FancyInput ref={inputRef} placeholder="Type here" />
      <button onClick={focusInput}>Focus</button>
    </div>
  );
}
```

### Without forwardRef

```jsx
// ❌ This does NOT work — ref is not forwarded
function BrokenInput(props) {
  // 'ref' is not in props — React strips it
  return <input {...props} />;
}

// Using it:
<BrokenInput ref={myRef} /> // ⚠️ Warning: Function components cannot be given refs
```

---

## React 19: `ref` as a Regular Prop

> [!info] In React 19+, `forwardRef` is no longer needed. You can pass `ref` as a regular prop.

```jsx
// React 19+ — ref is just a prop, no forwardRef needed
function FancyInput({ ref, ...props }) {
  return (
    <div className="fancy-wrapper">
      <input ref={ref} {...props} />
    </div>
  );
}

// Usage is the same:
function Parent() {
  const inputRef = useRef(null);
  return <FancyInput ref={inputRef} placeholder="Type here" />;
}
```

This makes the code simpler and `forwardRef` will be deprecated in a future version.

---

## `useImperativeHandle` — Customizing Exposed Ref Values

Sometimes you don't want to expose the entire DOM node. `useImperativeHandle` lets you customize what the parent sees through the ref.

```jsx
import { useRef, useImperativeHandle, forwardRef } from 'react';

const VideoPlayer = forwardRef(function VideoPlayer(props, ref) {
  const videoRef = useRef(null);

  // Expose only specific methods to the parent
  useImperativeHandle(ref, () => ({
    play() {
      videoRef.current.play();
    },
    pause() {
      videoRef.current.pause();
    },
    restart() {
      videoRef.current.currentTime = 0;
      videoRef.current.play();
    },
    // Parent CANNOT access videoRef.current directly
  }));

  return <video ref={videoRef} src={props.src} />;
});

function App() {
  const playerRef = useRef(null);

  return (
    <div>
      <VideoPlayer ref={playerRef} src="/video.mp4" />
      <button onClick={() => playerRef.current.play()}>Play</button>
      <button onClick={() => playerRef.current.pause()}>Pause</button>
      <button onClick={() => playerRef.current.restart()}>Restart</button>
    </div>
  );
}
```

### React 19 Version (No forwardRef)

```jsx
function VideoPlayer({ ref, src }) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play: () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
  }));

  return <video ref={videoRef} src={src} />;
}
```

### Another Example: Custom Input Methods

```jsx
const CustomInput = forwardRef(function CustomInput({ label }, ref) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => {
      inputRef.current.value = '';
      inputRef.current.focus();
    },
    getValue: () => inputRef.current.value,
  }));

  return (
    <label>
      {label}
      <input ref={inputRef} />
    </label>
  );
});

function Form() {
  const inputRef = useRef(null);

  return (
    <div>
      <CustomInput ref={inputRef} label="Name:" />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
      <button onClick={() => inputRef.current.clear()}>Clear</button>
      <button onClick={() => alert(inputRef.current.getValue())}>Get Value</button>
    </div>
  );
}
```

---

## Callback Refs

Instead of passing a ref object, you can pass a **function** (callback ref). React calls this function with the DOM node when it mounts and `null` when it unmounts.

```jsx
function CallbackRefExample() {
  const [height, setHeight] = useState(0);

  // Callback ref — called when the element mounts
  const measuredRef = (node) => {
    if (node !== null) {
      setHeight(node.getBoundingClientRect().height);
    }
  };

  return (
    <div>
      <div ref={measuredRef} style={{ padding: '20px', background: '#eee' }}>
        <p>Some content</p>
        <p>More content</p>
      </div>
      <p>Height: {height}px</p>
    </div>
  );
}
```

### When to Use Callback Refs

- When you need to **know** when a ref is attached/detached.
- When measuring elements that **conditionally render**.
- When you need to track **multiple refs** dynamically.

```jsx
function DynamicRefs({ items }) {
  const refsMap = useRef(new Map());

  const setRef = (id) => (node) => {
    if (node) {
      refsMap.current.set(id, node);
    } else {
      refsMap.current.delete(id);
    }
  };

  const scrollToItem = (id) => {
    refsMap.current.get(id)?.scrollIntoView({ behavior: 'smooth' });
  };

  return (
    <div>
      {items.map((item) => (
        <div key={item.id} ref={setRef(item.id)}>
          {item.name}
        </div>
      ))}
      <button onClick={() => scrollToItem(items[5].id)}>Go to item 5</button>
    </div>
  );
}
```

---

## Summary Table

| API                      | Purpose                                          | Re-renders? |
| ------------------------ | ------------------------------------------------ | ----------- |
| `useRef`                 | DOM access / mutable values                      | No          |
| `forwardRef`             | Pass ref from parent to child component           | N/A         |
| `useImperativeHandle`    | Customize what the parent sees via ref             | No          |
| Callback ref             | Know when ref attaches/detaches, measure elements  | N/A         |
| `ref` as prop (React 19) | Replaces `forwardRef` — simpler API               | N/A         |

---

## Key Takeaways

- `useRef` returns `{ current: value }` that persists across renders without causing re-renders.
- Use refs for DOM access (focus, scroll, measure) and mutable values (timers, previous values).
- `forwardRef` lets parent components access a child's DOM node — **unnecessary in React 19+**.
- `useImperativeHandle` restricts what the parent can do with the ref (encapsulation).
- **Callback refs** are useful for dynamic lists and conditional elements.
- Don't use refs for state that should affect rendering — use `useState` instead.
