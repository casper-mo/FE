# Web Share API

## Overview

The Web Share API allows web apps to invoke the **native sharing dialog** of the operating system, enabling users to share content to installed apps (messaging, social media, email, etc.).

> [!note]
> The Web Share API works primarily on **mobile devices** and some desktop browsers (Chrome, Edge, Safari). It requires a **secure context** (HTTPS) and a **user gesture** (click/tap).

---

## `navigator.share()`

### Basic Usage

```typescript
async function shareContent() {
  try {
    await navigator.share({
      title: 'Check out this article',
      text: 'A great article about web development',
      url: 'https://example.com/article/web-dev-tips',
    });
    console.log('Shared successfully');
  } catch (error) {
    if ((error as Error).name === 'AbortError') {
      console.log('User cancelled sharing');
    } else {
      console.error('Share failed:', error);
    }
  }
}
```

### Shareable Data

```typescript
interface ShareData {
  title?: string;  // Title of the shared content
  text?: string;   // Body text
  url?: string;    // URL to share
  files?: File[];  // Files to share (images, documents)
}
```

> [!tip]
> Not all share targets support all fields. Many apps only use `url` and `text`. Keep `title` and `text` concise for best results.

---

## `navigator.canShare()` — Feature Detection

```typescript
function canShare(data?: ShareData): boolean {
  if (!navigator.share) return false;
  if (!navigator.canShare) return true; // Old browsers without canShare

  return navigator.canShare(data ?? {});
}

// Check if file sharing is supported
function canShareFiles(files: File[]): boolean {
  if (!navigator.canShare) return false;
  return navigator.canShare({ files });
}

// Full feature detection
const shareSupported = 'share' in navigator;
const canShareSupported = 'canShare' in navigator;
```

---

## Sharing Files

```typescript
async function shareImage(imageBlob: Blob, fileName = 'image.png') {
  const file = new File([imageBlob], fileName, { type: imageBlob.type });

  if (!navigator.canShare?.({ files: [file] })) {
    console.log('File sharing not supported');
    return false;
  }

  try {
    await navigator.share({
      title: 'Check out this image',
      files: [file],
    });
    return true;
  } catch {
    return false;
  }
}

// Share canvas as image
async function shareCanvas(canvas: HTMLCanvasElement) {
  const blob = await new Promise<Blob>((resolve) =>
    canvas.toBlob((b) => resolve(b!), 'image/png')
  );

  await shareImage(blob, 'screenshot.png');
}

// Share multiple files
async function shareFiles(files: File[]) {
  if (!navigator.canShare?.({ files })) {
    alert('File sharing not supported on this device');
    return;
  }

  await navigator.share({
    title: 'Shared Files',
    files,
  });
}
```

---

## Mobile vs Desktop Support

| Browser        | Platform | `share()` | `canShare()` | File sharing |
| -------------- | -------- | --------- | ------------ | ------------ |
| Chrome         | Android  | ✅        | ✅           | ✅           |
| Safari         | iOS      | ✅        | ✅           | ✅           |
| Chrome         | Desktop  | ✅        | ✅           | ✅ (Win/Mac) |
| Edge           | Desktop  | ✅        | ✅           | ✅ (Win)     |
| Firefox        | Android  | ✅        | ✅           | ❌           |
| Firefox        | Desktop  | ❌        | ❌           | ❌           |

> [!warning]
> Firefox desktop does **not** support the Web Share API at all. Always provide a fallback.

---

## Fallback Strategies

### Copy to Clipboard Fallback

```typescript
async function shareOrCopy(data: { title: string; url: string; text?: string }) {
  // Try native share first
  if (navigator.share) {
    try {
      await navigator.share(data);
      return 'shared';
    } catch (error) {
      if ((error as Error).name === 'AbortError') return 'cancelled';
    }
  }

  // Fallback: copy URL to clipboard
  try {
    await navigator.clipboard.writeText(data.url);
    return 'copied';
  } catch {
    return 'failed';
  }
}
```

### Custom Share Dialog Fallback

```tsx
import { useState } from 'react';

function ShareButton({ title, url, text }: { title: string; url: string; text?: string }) {
  const [showFallback, setShowFallback] = useState(false);
  const [copied, setCopied] = useState(false);

  async function handleShare() {
    if (navigator.share) {
      try {
        await navigator.share({ title, url, text });
        return;
      } catch {
        // User cancelled or error — show fallback
      }
    }
    setShowFallback(true);
  }

  async function handleCopy() {
    await navigator.clipboard.writeText(url);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  }

  const encodedUrl = encodeURIComponent(url);
  const encodedText = encodeURIComponent(text || title);

  return (
    <>
      <button onClick={handleShare}>Share</button>

      {showFallback && (
        <div className="share-fallback">
          <h4>Share via</h4>
          <a
            href={`https://twitter.com/intent/tweet?url=${encodedUrl}&text=${encodedText}`}
            target="_blank"
            rel="noopener noreferrer"
          >
            Twitter / X
          </a>
          <a
            href={`https://www.facebook.com/sharer/sharer.php?u=${encodedUrl}`}
            target="_blank"
            rel="noopener noreferrer"
          >
            Facebook
          </a>
          <a
            href={`https://www.linkedin.com/sharing/share-offsite/?url=${encodedUrl}`}
            target="_blank"
            rel="noopener noreferrer"
          >
            LinkedIn
          </a>
          <a href={`mailto:?subject=${encodeURIComponent(title)}&body=${encodedText}%20${encodedUrl}`}>
            Email
          </a>
          <button onClick={handleCopy}>
            {copied ? 'Copied!' : 'Copy Link'}
          </button>
          <button onClick={() => setShowFallback(false)}>Close</button>
        </div>
      )}
    </>
  );
}
```

---

## React Hook: `useShare`

```tsx
import { useCallback, useMemo } from 'react';

interface UseShareOptions {
  title?: string;
  text?: string;
  url?: string;
  files?: File[];
  onSuccess?: () => void;
  onError?: (error: Error) => void;
  fallback?: () => void;
}

function useShare({
  title,
  text,
  url,
  files,
  onSuccess,
  onError,
  fallback,
}: UseShareOptions) {
  const isSupported = useMemo(() => !!navigator.share, []);

  const canShareData = useMemo(() => {
    if (!navigator.canShare) return isSupported;
    const data: ShareData = {};
    if (title) data.title = title;
    if (text) data.text = text;
    if (url) data.url = url;
    if (files) data.files = files;
    return navigator.canShare(data);
  }, [isSupported, title, text, url, files]);

  const share = useCallback(async () => {
    if (!isSupported) {
      fallback?.();
      return;
    }

    try {
      const data: ShareData = {};
      if (title) data.title = title;
      if (text) data.text = text;
      if (url) data.url = url;
      if (files) data.files = files;

      await navigator.share(data);
      onSuccess?.();
    } catch (error) {
      if ((error as Error).name !== 'AbortError') {
        onError?.(error as Error);
      }
    }
  }, [title, text, url, files, isSupported, onSuccess, onError, fallback]);

  return { share, isSupported, canShareData };
}

// Usage
function ArticleShare({ article }: { article: { title: string; url: string } }) {
  const { share, isSupported } = useShare({
    title: article.title,
    url: article.url,
    onSuccess: () => console.log('Shared!'),
    fallback: () => navigator.clipboard.writeText(article.url),
  });

  return (
    <button onClick={share}>
      {isSupported ? 'Share' : 'Copy Link'}
    </button>
  );
}
```

---

## Key Takeaways

- `navigator.share()` invokes the **native OS sharing dialog**
- Requires **HTTPS** and a **user gesture** (click, tap)
- Use `navigator.canShare()` to check if specific data types are shareable
- **File sharing** is supported on mobile and some desktop browsers
- Always provide a **fallback** (copy to clipboard, custom share links)
- Firefox desktop does **not** support the Web Share API
- Keep shared text concise — not all apps display all fields
