# Animation Libraries: Framer Motion and GSAP

## When to Use Animation Libraries

CSS animations handle simple transitions. For **orchestrated sequences, layout animations, gestures, scroll-driven effects, and physics-based motion**, reach for a library.

> [!tip] Library Choice
> **Framer Motion** = React-first, declarative, layout animations, gestures.
> **GSAP** = Framework-agnostic, timeline-based, ScrollTrigger, complex sequences.

---

## Framer Motion

### Basic Animation

```tsx
import { motion } from "framer-motion";

// Animate on mount
function FadeIn({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.5, ease: "easeOut" }}
    >
      {children}
    </motion.div>
  );
}

// Hover and tap interactions
function InteractiveCard() {
  return (
    <motion.div
      className="rounded-xl bg-white p-6 shadow-md cursor-pointer"
      whileHover={{ scale: 1.02, boxShadow: "0 10px 30px rgba(0,0,0,0.12)" }}
      whileTap={{ scale: 0.98 }}
      transition={{ type: "spring", stiffness: 300, damping: 20 }}
    >
      <h3>Click me</h3>
    </motion.div>
  );
}
```

### Variants (Orchestrated Animations)

```tsx
import { motion } from "framer-motion";

const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1, // each child animates 0.1s after the previous
    },
  },
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.4, ease: "easeOut" },
  },
};

function StaggeredList({ items }: { items: string[] }) {
  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
      className="space-y-3"
    >
      {items.map((item) => (
        <motion.li
          key={item}
          variants={itemVariants}
          className="rounded-lg bg-white p-4 shadow-sm"
        >
          {item}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

### AnimatePresence (Exit Animations)

```tsx
import { motion, AnimatePresence } from "framer-motion";

function NotificationList({
  notifications,
}: {
  notifications: Notification[];
}) {
  return (
    <div className="fixed bottom-4 right-4 space-y-2">
      <AnimatePresence>
        {notifications.map((n) => (
          <motion.div
            key={n.id}
            initial={{ opacity: 0, x: 100, scale: 0.9 }}
            animate={{ opacity: 1, x: 0, scale: 1 }}
            exit={{ opacity: 0, x: 100, scale: 0.9 }}
            transition={{ type: "spring", damping: 25, stiffness: 300 }}
            className="rounded-lg bg-white p-4 shadow-lg"
          >
            {n.message}
          </motion.div>
        ))}
      </AnimatePresence>
    </div>
  );
}
```

> [!warning] AnimatePresence Rules
>
> - Must be a **direct parent** of the animated elements.
> - Children must have unique `key` props.
> - Set `mode="wait"` to wait for exit before entering the next item.

### Layout Animations

```tsx
import { motion, LayoutGroup } from "framer-motion";
import { useState } from "react";

function Tabs({ tabs }: { tabs: { id: string; label: string }[] }) {
  const [activeTab, setActiveTab] = useState(tabs[0].id);

  return (
    <div className="flex gap-1 rounded-lg bg-gray-100 p-1">
      {tabs.map((tab) => (
        <button
          key={tab.id}
          onClick={() => setActiveTab(tab.id)}
          className="relative rounded-md px-4 py-2 text-sm font-medium"
        >
          {activeTab === tab.id && (
            <motion.div
              layoutId="activeTab"
              className="absolute inset-0 rounded-md bg-white shadow-sm"
              transition={{ type: "spring", bounce: 0.2, duration: 0.4 }}
            />
          )}
          <span className="relative z-10">{tab.label}</span>
        </button>
      ))}
    </div>
  );
}
```

> [!tip] `layoutId` Magic
> When an element with `layoutId` unmounts and another with the same `layoutId` mounts, Framer Motion automatically animates between their positions. Perfect for shared element transitions.

### Gesture Animations

```tsx
import { motion, useMotionValue, useTransform } from "framer-motion";

function SwipeCard({ children }: { children: React.ReactNode }) {
  const x = useMotionValue(0);
  const rotate = useTransform(x, [-200, 200], [-15, 15]);
  const opacity = useTransform(x, [-200, -100, 0, 100, 200], [0, 1, 1, 1, 0]);

  return (
    <motion.div
      style={{ x, rotate, opacity }}
      drag="x"
      dragConstraints={{ left: 0, right: 0 }}
      onDragEnd={(_, info) => {
        if (Math.abs(info.offset.x) > 150) {
          // Swiped away
          console.log(info.offset.x > 0 ? "Liked!" : "Passed");
        }
      }}
      className="w-72 rounded-2xl bg-white p-6 shadow-xl cursor-grab active:cursor-grabbing"
    >
      {children}
    </motion.div>
  );
}
```

---

## GSAP (GreenSock Animation Platform)

### Basic Animation

```tsx
import { useRef, useEffect } from "react";
import gsap from "gsap";

function GsapFadeIn({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    gsap.from(ref.current, {
      opacity: 0,
      y: 30,
      duration: 0.6,
      ease: "power2.out",
    });
  }, []);

  return <div ref={ref}>{children}</div>;
}
```

### Timeline (Sequence)

```tsx
import { useRef, useEffect } from "react";
import gsap from "gsap";

function HeroAnimation() {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      const tl = gsap.timeline({ defaults: { ease: "power3.out" } });

      tl.from(".hero-badge", { opacity: 0, y: -20, duration: 0.5 })
        .from(".hero-title", { opacity: 0, y: 30, duration: 0.7 }, "-=0.2")
        .from(
          ".hero-description",
          { opacity: 0, y: 20, duration: 0.5 },
          "-=0.3",
        )
        .from(".hero-cta", { opacity: 0, scale: 0.9, duration: 0.4 }, "-=0.2")
        .from(
          ".hero-image",
          {
            opacity: 0,
            x: 50,
            duration: 0.8,
            ease: "power2.out",
          },
          "-=0.4",
        );
    }, containerRef);

    return () => ctx.revert(); // Cleanup
  }, []);

  return (
    <div ref={containerRef}>
      <span className="hero-badge">New Release</span>
      <h1 className="hero-title">Build something amazing</h1>
      <p className="hero-description">The best developer experience.</p>
      <button className="hero-cta">Get Started</button>
      <img className="hero-image" src="/hero.png" alt="" />
    </div>
  );
}
```

### ScrollTrigger

```tsx
import { useRef, useEffect } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

function ScrollReveal({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      gsap.from(ref.current, {
        scrollTrigger: {
          trigger: ref.current,
          start: "top 80%", // When top of element hits 80% of viewport
          end: "bottom 20%",
          toggleActions: "play none none reverse",
          // markers: true,    // Uncomment for debugging
        },
        opacity: 0,
        y: 60,
        duration: 0.8,
        ease: "power2.out",
      });
    }, ref);

    return () => ctx.revert();
  }, []);

  return <div ref={ref}>{children}</div>;
}
```

> [!warning] GSAP Cleanup in React
> Always use `gsap.context()` and call `ctx.revert()` in the cleanup function. This properly kills all animations and ScrollTriggers when the component unmounts.

---

## Performance Tips

```
✅ DO:
- Use transform and opacity (GPU-accelerated)
- Add will-change: transform on animated elements
- Use Framer Motion's layout animations instead of manual position calc
- Debounce scroll-triggered animations
- Use GSAP's overwrite: 'auto' to prevent animation conflicts

❌ DON'T:
- Animate width, height, top, left (triggers layout)
- Animate box-shadow or border (triggers paint)
- Forget to cleanup GSAP animations on unmount
- Use heavy animations on mobile without testing
- Animate hundreds of elements simultaneously
```

```css
/* Promote to GPU layer for smooth animation */
.animate-target {
  will-change: transform, opacity;
  transform: translateZ(0); /* force GPU layer */
}
```

---

## Choosing Between Them

| Feature                | Framer Motion       | GSAP                      |
| ---------------------- | ------------------- | ------------------------- |
| React integration      | Native              | Requires refs + useEffect |
| Layout animations      | Built-in `layoutId` | Manual calculation        |
| Gestures (drag, swipe) | Built-in            | Requires Draggable plugin |
| Exit animations        | `AnimatePresence`   | Manual                    |
| Complex timelines      | Limited             | Excellent                 |
| ScrollTrigger          | Basic (whileInView) | Industry-leading          |
| Bundle size            | ~30KB               | ~25KB (core)              |
| Performance            | Good                | Excellent                 |

---

## Key Takeaways

> [!tip] Summary
>
> - **Framer Motion**: Best for React — `motion.div`, `AnimatePresence`, `layoutId`, gestures. Declarative API.
> - **GSAP**: Best for complex timelines, ScrollTrigger, framework-agnostic. Imperative API.
> - Always animate `transform` and `opacity` — they're GPU-accelerated.
> - Use `gsap.context()` + cleanup in React to avoid memory leaks.
> - `AnimatePresence` handles exit animations — requires unique `key` props.
> - `layoutId` creates shared element transitions without position math.
> - Test animation performance on real devices, especially mobile.
