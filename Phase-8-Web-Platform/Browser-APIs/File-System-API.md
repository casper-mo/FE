# File System Access API

## Overview

The File System Access API allows web apps to **read and write files** on the user's local file system. It provides a more powerful alternative to `<input type="file">` and enables building apps like text editors, IDEs, and image editors.

> [!warning]
> This API requires **user interaction** (click) and is only available in **secure contexts** (HTTPS). Currently best supported in Chromium browsers.

---

## Opening Files

### `showOpenFilePicker()`

```typescript
async function openFile(): Promise<{
  content: string;
  handle: FileSystemFileHandle;
}> {
  // Show file picker dialog
  const [fileHandle] = await window.showOpenFilePicker({
    types: [
      {
        description: "Text Files",
        accept: { "text/plain": [".txt", ".md", ".json"] },
      },
      {
        description: "JavaScript Files",
        accept: { "application/javascript": [".js", ".ts", ".jsx", ".tsx"] },
      },
    ],
    multiple: false,
  });

  // Read file content
  const file = await fileHandle.getFile();
  const content = await file.text();

  return { content, handle: fileHandle };
}

// Open multiple files
async function openMultipleFiles() {
  const handles = await window.showOpenFilePicker({
    multiple: true,
  });

  const files = await Promise.all(
    handles.map(async (handle) => {
      const file = await handle.getFile();
      return {
        name: file.name,
        content: await file.text(),
        handle,
      };
    }),
  );

  return files;
}
```

---

## Saving Files

### `showSaveFilePicker()`

```typescript
async function saveFile(content: string, suggestedName = "untitled.txt") {
  const handle = await window.showSaveFilePicker({
    suggestedName,
    types: [
      {
        description: "Text Files",
        accept: { "text/plain": [".txt"] },
      },
      {
        description: "Markdown",
        accept: { "text/markdown": [".md"] },
      },
    ],
  });

  // Write to file
  const writable = await handle.createWritable();
  await writable.write(content);
  await writable.close();

  return handle;
}

// Save to an existing file handle (no dialog)
async function saveToExistingFile(
  handle: FileSystemFileHandle,
  content: string,
) {
  const writable = await handle.createWritable();
  await writable.write(content);
  await writable.close();
}
```

---

## Directory Picker

### `showDirectoryPicker()`

```typescript
async function openDirectory() {
  const dirHandle = await window.showDirectoryPicker({
    mode: "readwrite", // 'read' or 'readwrite'
  });

  console.log("Directory:", dirHandle.name);

  // List all files and folders
  const entries: { name: string; kind: string }[] = [];

  for await (const [name, handle] of dirHandle.entries()) {
    entries.push({ name, kind: handle.kind }); // 'file' or 'directory'
  }

  return { dirHandle, entries };
}

// Recursively read directory
async function readDirectoryRecursive(
  dirHandle: FileSystemDirectoryHandle,
  path = "",
): Promise<{ path: string; kind: string }[]> {
  const entries: { path: string; kind: string }[] = [];

  for await (const [name, handle] of dirHandle.entries()) {
    const fullPath = path ? `${path}/${name}` : name;

    if (handle.kind === "file") {
      entries.push({ path: fullPath, kind: "file" });
    } else {
      entries.push({ path: fullPath, kind: "directory" });
      const subEntries = await readDirectoryRecursive(
        handle as FileSystemDirectoryHandle,
        fullPath,
      );
      entries.push(...subEntries);
    }
  }

  return entries;
}
```

### Create Files and Directories

```typescript
async function createFileInDir(
  dirHandle: FileSystemDirectoryHandle,
  fileName: string,
  content: string,
) {
  const fileHandle = await dirHandle.getFileHandle(fileName, { create: true });
  const writable = await fileHandle.createWritable();
  await writable.write(content);
  await writable.close();
  return fileHandle;
}

async function createSubDirectory(
  dirHandle: FileSystemDirectoryHandle,
  name: string,
) {
  return dirHandle.getDirectoryHandle(name, { create: true });
}
```

---

## Reading and Writing Files

### Reading Different Types

```typescript
async function readFile(handle: FileSystemFileHandle) {
  const file = await handle.getFile();

  // As text
  const text = await file.text();

  // As ArrayBuffer (binary)
  const buffer = await file.arrayBuffer();

  // As stream (for large files)
  const stream = file.stream();
  const reader = stream.getReader();
  let result = "";
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    result += new TextDecoder().decode(value);
  }

  return {
    text,
    size: file.size,
    type: file.type,
    lastModified: file.lastModified,
  };
}
```

### Writing with WritableStream

```typescript
async function writeFile(
  handle: FileSystemFileHandle,
  data: string | Blob | ArrayBuffer,
) {
  const writable = await handle.createWritable();

  if (typeof data === "string") {
    await writable.write(data);
  } else if (data instanceof Blob) {
    await writable.write(data);
  } else {
    await writable.write(data);
  }

  await writable.close();
}

// Write at specific position
async function writeAtPosition(handle: FileSystemFileHandle) {
  const writable = await handle.createWritable({ keepExistingData: true });

  // Seek to position and write
  await writable.write({ type: "seek", position: 10 });
  await writable.write({ type: "write", data: "inserted text" });
  await writable.write({ type: "truncate", size: 100 }); // Truncate file

  await writable.close();
}
```

---

## Browser Support and Feature Detection

```typescript
function isFileSystemAccessSupported(): boolean {
  return (
    "showOpenFilePicker" in window &&
    "showSaveFilePicker" in window &&
    "showDirectoryPicker" in window
  );
}

// Fallback for unsupported browsers
async function openFileWithFallback(): Promise<{
  name: string;
  content: string;
}> {
  if (isFileSystemAccessSupported()) {
    const [handle] = await window.showOpenFilePicker();
    const file = await handle.getFile();
    return { name: file.name, content: await file.text() };
  }

  // Fallback: Use <input type="file">
  return new Promise((resolve) => {
    const input = document.createElement("input");
    input.type = "file";
    input.onchange = async () => {
      const file = input.files![0];
      resolve({ name: file.name, content: await file.text() });
    };
    input.click();
  });
}
```

> [!note]
> File System Access API is primarily supported in **Chromium-based browsers** (Chrome, Edge). Safari and Firefox have limited or no support. Always provide fallbacks.

---

## Origin Private File System (OPFS)

OPFS is a sandboxed file system accessible only to your origin — no user picker needed.

```typescript
// Get OPFS root
const root = await navigator.storage.getDirectory();

// Create a file
const fileHandle = await root.getFileHandle("data.json", { create: true });
const writable = await fileHandle.createWritable();
await writable.write(JSON.stringify({ saved: true }));
await writable.close();

// Read the file
const file = await fileHandle.getFile();
const content = await file.text();
console.log(JSON.parse(content));

// Create directories
const subDir = await root.getDirectoryHandle("cache", { create: true });

// Delete
await root.removeEntry("data.json");
await root.removeEntry("cache", { recursive: true });
```

> [!tip]
> OPFS is great for **caching large files**, **SQLite databases** (via WASM), or **offline-first** data. It doesn't require user permission and has no file picker.

---

## Use Case: Simple Text Editor

```tsx
import { useState, useRef } from "react";

function TextEditor() {
  const [content, setContent] = useState("");
  const [fileName, setFileName] = useState("untitled.txt");
  const handleRef = useRef<FileSystemFileHandle | null>(null);

  async function handleOpen() {
    try {
      const [handle] = await window.showOpenFilePicker();
      const file = await handle.getFile();
      setContent(await file.text());
      setFileName(file.name);
      handleRef.current = handle;
    } catch (err) {
      if ((err as Error).name !== "AbortError") console.error(err);
    }
  }

  async function handleSave() {
    try {
      if (handleRef.current) {
        const writable = await handleRef.current.createWritable();
        await writable.write(content);
        await writable.close();
      } else {
        const handle = await window.showSaveFilePicker({
          suggestedName: fileName,
        });
        const writable = await handle.createWritable();
        await writable.write(content);
        await writable.close();
        handleRef.current = handle;
        setFileName(handle.name);
      }
    } catch (err) {
      if ((err as Error).name !== "AbortError") console.error(err);
    }
  }

  return (
    <div>
      <div className="toolbar">
        <button onClick={handleOpen}>Open</button>
        <button onClick={handleSave}>Save</button>
        <span>{fileName}</span>
      </div>
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        rows={30}
        cols={80}
      />
    </div>
  );
}
```

---

## Key Takeaways

- `showOpenFilePicker()` / `showSaveFilePicker()` replace `<input type="file">` with richer UX
- `showDirectoryPicker()` gives access to entire directories
- File handles can be reused for **save without dialog** (like Ctrl+S)
- **OPFS** provides a sandboxed file system without user prompts
- Always provide **fallbacks** for unsupported browsers
- Requires **user gesture** and **secure context** (HTTPS)
- Best supported in Chromium; Safari/Firefox have limited support
