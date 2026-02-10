# Clipboard API

## Overview

The Clipboard API provides asynchronous methods to read from and write to the system clipboard. It replaces the deprecated `document.execCommand('copy')` approach.

> [!note]
> Clipboard access requires **user gesture** (click, keypress) and **secure context** (HTTPS or localhost). Some operations also require explicit permission.

---

## Writing Text

### `navigator.clipboard.writeText()`

```typescript
async function copyToClipboard(text: string): Promise<boolean> {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch (err) {
    console.error("Failed to copy:", err);
    return false;
  }
}

// Usage
await copyToClipboard("Hello, World!");
```

---

## Reading Text

### `navigator.clipboard.readText()`

```typescript
async function pasteFromClipboard(): Promise<string | null> {
  try {
    const text = await navigator.clipboard.readText();
    return text;
  } catch (err) {
    console.error("Failed to read clipboard:", err);
    return null;
  }
}
```

> [!warning]
> `readText()` requires the `clipboard-read` permission. The browser will prompt the user for permission the first time.

---

## Rich Content (HTML, Images)

### `navigator.clipboard.write()`

```typescript
// Copy HTML to clipboard
async function copyHTML(html: string) {
  const blob = new Blob([html], { type: "text/html" });
  const item = new ClipboardItem({ "text/html": blob });
  await navigator.clipboard.write([item]);
}

// Copy an image to clipboard
async function copyImage(imageBlob: Blob) {
  const item = new ClipboardItem({ "image/png": imageBlob });
  await navigator.clipboard.write([item]);
}

// Copy image from canvas
async function copyCanvas(canvas: HTMLCanvasElement) {
  const blob = await new Promise<Blob>((resolve) =>
    canvas.toBlob((b) => resolve(b!), "image/png"),
  );
  await navigator.clipboard.write([new ClipboardItem({ "image/png": blob })]);
}
```

### `navigator.clipboard.read()`

```typescript
// Read clipboard (may contain multiple types)
async function readClipboard() {
  const items = await navigator.clipboard.read();

  for (const item of items) {
    for (const type of item.types) {
      const blob = await item.getType(type);
      console.log(`Type: ${type}, Size: ${blob.size}`);

      if (type === "text/plain") {
        console.log("Text:", await blob.text());
      } else if (type === "image/png") {
        const url = URL.createObjectURL(blob);
        console.log("Image URL:", url);
      }
    }
  }
}
```

---

## Permissions

```typescript
// Check clipboard permission
async function checkClipboardPermission(
  name: "clipboard-read" | "clipboard-write",
): Promise<PermissionState> {
  try {
    const result = await navigator.permissions.query({
      name: name as PermissionName,
    });
    return result.state; // 'granted', 'denied', 'prompt'
  } catch {
    return "prompt"; // API not supported
  }
}

// Usage
const writePermission = await checkClipboardPermission("clipboard-write");
console.log("Write permission:", writePermission);
```

> [!note]
> `clipboard-write` is typically auto-granted for the active tab. `clipboard-read` always requires explicit user permission.

---

## Fallback: `document.execCommand('copy')`

For older browsers that don't support the Clipboard API:

```typescript
function fallbackCopyToClipboard(text: string): boolean {
  const textarea = document.createElement("textarea");
  textarea.value = text;

  // Make invisible
  textarea.style.position = "fixed";
  textarea.style.left = "-9999px";
  textarea.style.top = "-9999px";

  document.body.appendChild(textarea);
  textarea.focus();
  textarea.select();

  let success = false;
  try {
    success = document.execCommand("copy");
  } catch {
    success = false;
  }

  document.body.removeChild(textarea);
  return success;
}
```

### Universal Copy Function

```typescript
async function copyText(text: string): Promise<boolean> {
  // Try modern API first
  if (navigator.clipboard?.writeText) {
    try {
      await navigator.clipboard.writeText(text);
      return true;
    } catch {
      // Fall through to fallback
    }
  }

  // Fallback for older browsers
  return fallbackCopyToClipboard(text);
}
```

---

## Copy Button Component (React)

```tsx
import { useState, useCallback } from "react";

interface CopyButtonProps {
  text: string;
  children?: React.ReactNode;
}

function CopyButton({ text, children }: CopyButtonProps) {
  const [copied, setCopied] = useState(false);

  const handleCopy = useCallback(async () => {
    try {
      await navigator.clipboard.writeText(text);
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    } catch (err) {
      console.error("Copy failed:", err);
    }
  }, [text]);

  return (
    <button onClick={handleCopy} aria-label="Copy to clipboard">
      {copied ? "✓ Copied!" : (children ?? "Copy")}
    </button>
  );
}

// Usage
<CopyButton text="npm install react">Copy Command</CopyButton>;
```

### Copy Code Block Component

```tsx
function CodeBlock({ code, language }: { code: string; language: string }) {
  const [copied, setCopied] = useState(false);

  async function handleCopy() {
    await navigator.clipboard.writeText(code);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  }

  return (
    <div className="code-block">
      <div className="code-header">
        <span>{language}</span>
        <button onClick={handleCopy} className="copy-btn">
          {copied ? "Copied!" : "Copy"}
        </button>
      </div>
      <pre>
        <code>{code}</code>
      </pre>
    </div>
  );
}
```

### `useCopyToClipboard` Custom Hook

```tsx
import { useState, useCallback } from "react";

function useCopyToClipboard(resetDelay = 2000) {
  const [copied, setCopied] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  const copy = useCallback(
    async (text: string) => {
      try {
        await navigator.clipboard.writeText(text);
        setCopied(true);
        setError(null);
        setTimeout(() => setCopied(false), resetDelay);
        return true;
      } catch (err) {
        setError(err instanceof Error ? err : new Error("Copy failed"));
        setCopied(false);
        return false;
      }
    },
    [resetDelay],
  );

  return { copy, copied, error };
}

// Usage
function ShareLink({ url }: { url: string }) {
  const { copy, copied } = useCopyToClipboard();

  return (
    <button onClick={() => copy(url)}>
      {copied ? "Link copied!" : "Share link"}
    </button>
  );
}
```

---

## Key Takeaways

- Use `navigator.clipboard.writeText()` for copying text (modern API)
- Use `navigator.clipboard.write()` for rich content (HTML, images)
- Reading clipboard requires **user permission**
- Always provide a **fallback** using `document.execCommand('copy')`
- Clipboard API requires **secure context** (HTTPS) and **user gesture**
- Build reusable `useCopyToClipboard` hooks for React apps
