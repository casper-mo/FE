# Design an Image/File Upload System with Progress

## Requirements

Design a file upload system with drag-and-drop, progress tracking, image previews, and multi-file support.

### Functional Requirements

```markdown
- Drag and drop file upload
- Click to browse files
- Multiple file selection
- File type validation (images, PDFs, etc.)
- File size validation (configurable max)
- Upload progress bar per file
- Image preview before upload
- Cancel individual uploads
- Retry failed uploads
- Resume interrupted uploads (chunked)
```

### Non-Functional Requirements

```markdown
- Support files up to 5GB (chunked upload)
- Upload speed limited by user's connection, not our system
- Works on mobile (camera capture)
- Accessible drag-and-drop zone
- Graceful handling of network failures
```

---

## Architecture

```mermaid
graph TD
    subgraph Client
        A[DropZone Component] --> B[File Validator]
        B --> C[Preview Generator]
        B --> D[Upload Manager]
        D --> E[Chunk Splitter]
        E --> F[Upload Queue]
        F --> G[HTTP Requests]
    end

    subgraph Server
        G -->|Presigned URL| H[API Server]
        G -->|Direct Upload| I[S3 / Cloud Storage]
        H --> J[File Metadata DB]
        H --> K[Generate Presigned URLs]
        K --> I
    end

    subgraph Post-Upload
        I --> L[Image Processing]
        L --> M[Thumbnails]
        L --> N[Optimization]
    end
```

---

## File Validation

```typescript
interface FileValidationConfig {
  maxSizeBytes: number;
  allowedTypes: string[]; // MIME types
  allowedExtensions: string[]; // File extensions
  maxFiles: number;
}

const defaultConfig: FileValidationConfig = {
  maxSizeBytes: 10 * 1024 * 1024, // 10MB
  allowedTypes: ["image/jpeg", "image/png", "image/webp", "application/pdf"],
  allowedExtensions: [".jpg", ".jpeg", ".png", ".webp", ".pdf"],
  maxFiles: 10,
};

interface ValidationResult {
  valid: boolean;
  errors: string[];
}

function validateFile(
  file: File,
  config: FileValidationConfig,
): ValidationResult {
  const errors: string[] = [];

  // Check file size
  if (file.size > config.maxSizeBytes) {
    const maxMB = (config.maxSizeBytes / (1024 * 1024)).toFixed(0);
    errors.push(
      `File size (${formatBytes(file.size)}) exceeds maximum (${maxMB}MB)`,
    );
  }

  // Check MIME type
  if (!config.allowedTypes.includes(file.type)) {
    errors.push(`File type "${file.type}" is not allowed`);
  }

  // Check extension
  const ext = "." + file.name.split(".").pop()?.toLowerCase();
  if (!config.allowedExtensions.includes(ext)) {
    errors.push(`File extension "${ext}" is not allowed`);
  }

  return { valid: errors.length === 0, errors };
}

function formatBytes(bytes: number): string {
  if (bytes < 1024) return bytes + " B";
  if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
  return (bytes / (1024 * 1024)).toFixed(1) + " MB";
}
```

> [!warning] Validate on both client AND server
> Client-side validation is for UX. Server-side validation is for security. Never trust client-side checks alone.

---

## Chunked Upload for Large Files

Split large files into chunks for reliable uploads:

```typescript
const CHUNK_SIZE = 5 * 1024 * 1024; // 5MB chunks

interface ChunkUploadState {
  fileId: string;
  totalChunks: number;
  uploadedChunks: number[];
  status: "uploading" | "paused" | "completed" | "failed";
}

async function uploadFileInChunks(
  file: File,
  onProgress: (progress: number) => void,
  signal?: AbortSignal,
): Promise<string> {
  const totalChunks = Math.ceil(file.size / CHUNK_SIZE);

  // 1. Initialize upload session
  const { uploadId } = await api.post("/uploads/init", {
    fileName: file.name,
    fileSize: file.size,
    mimeType: file.type,
    totalChunks,
  });

  // 2. Upload each chunk
  for (let i = 0; i < totalChunks; i++) {
    if (signal?.aborted)
      throw new DOMException("Upload cancelled", "AbortError");

    const start = i * CHUNK_SIZE;
    const end = Math.min(start + CHUNK_SIZE, file.size);
    const chunk = file.slice(start, end);

    const formData = new FormData();
    formData.append("chunk", chunk);
    formData.append("chunkIndex", String(i));
    formData.append("uploadId", uploadId);

    await fetch("/api/uploads/chunk", {
      method: "POST",
      body: formData,
      signal,
    });

    onProgress(((i + 1) / totalChunks) * 100);
  }

  // 3. Complete the upload
  const { fileUrl } = await api.post("/uploads/complete", { uploadId });
  return fileUrl;
}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant Store as S3

    C->>S: POST /uploads/init (fileName, size)
    S-->>C: uploadId

    loop For each chunk
        C->>S: POST /uploads/chunk (uploadId, chunkIndex, data)
        S->>Store: Put chunk
        Store-->>S: OK
        S-->>C: Chunk received
    end

    C->>S: POST /uploads/complete (uploadId)
    S->>Store: Assemble chunks
    Store-->>S: Final file URL
    S-->>C: { fileUrl }
```

---

## Progress Tracking with XHR

XMLHttpRequest provides better progress tracking than fetch:

```typescript
function uploadWithProgress(
  url: string,
  file: File,
  onProgress: (percent: number) => void,
  signal?: AbortSignal,
): Promise<UploadResponse> {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();

    xhr.upload.addEventListener("progress", (e) => {
      if (e.lengthComputable) {
        onProgress((e.loaded / e.total) * 100);
      }
    });

    xhr.addEventListener("load", () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        resolve(JSON.parse(xhr.responseText));
      } else {
        reject(new Error(`Upload failed: ${xhr.status}`));
      }
    });

    xhr.addEventListener("error", () => reject(new Error("Network error")));
    xhr.addEventListener("abort", () =>
      reject(new DOMException("Cancelled", "AbortError")),
    );

    if (signal) {
      signal.addEventListener("abort", () => xhr.abort());
    }

    const formData = new FormData();
    formData.append("file", file);

    xhr.open("POST", url);
    xhr.send(formData);
  });
}
```

---

## Image Preview with FileReader / URL.createObjectURL

```tsx
function useImagePreview(file: File | null): string | null {
  const [preview, setPreview] = useState<string | null>(null);

  useEffect(() => {
    if (!file) {
      setPreview(null);
      return;
    }

    if (!file.type.startsWith("image/")) {
      setPreview(null);
      return;
    }

    // URL.createObjectURL is more performant than FileReader
    const objectUrl = URL.createObjectURL(file);
    setPreview(objectUrl);

    return () => URL.revokeObjectURL(objectUrl);
  }, [file]);

  return preview;
}
```

> [!tip] Prefer `URL.createObjectURL` over `FileReader`
> `createObjectURL` is synchronous and doesn't load the entire file into memory. `FileReader.readAsDataURL` creates a base64 string which is 33% larger.

---

## Upload to S3 with Presigned URLs

The most secure approach: the client uploads directly to S3, never touching your server.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Your API
    participant S3 as AWS S3

    C->>API: GET /uploads/presign?filename=photo.jpg&type=image/jpeg
    API->>API: Generate presigned URL (valid 15 min)
    API-->>C: { url, fields }
    C->>S3: PUT (direct upload with presigned URL)
    S3-->>C: 200 OK
    C->>API: POST /uploads/confirm (fileKey)
    API->>API: Save metadata to DB
```

### Server: Generate Presigned URL

```typescript
// api/uploads/presign.ts
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { nanoid } from "nanoid";

const s3 = new S3Client({ region: "us-east-1" });

export async function generatePresignedUrl(
  fileName: string,
  contentType: string,
  userId: string,
) {
  const key = `uploads/${userId}/${nanoid()}-${fileName}`;

  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
  });

  const url = await getSignedUrl(s3, command, { expiresIn: 900 }); // 15 minutes

  return { url, key };
}
```

### Client: Upload to S3

```typescript
async function uploadToS3(
  file: File,
  onProgress: (percent: number) => void,
): Promise<string> {
  // 1. Get presigned URL from our API
  const { url, key } = await api.get("/uploads/presign", {
    params: { filename: file.name, type: file.type },
  });

  // 2. Upload directly to S3
  await uploadWithProgress(url, file, onProgress);

  // 3. Confirm upload with our API
  await api.post("/uploads/confirm", { key });

  return `https://cdn.example.com/${key}`;
}
```

---

## Resume Failed Uploads

```typescript
interface UploadSession {
  uploadId: string;
  fileName: string;
  totalChunks: number;
  completedChunks: Set<number>;
}

function saveUploadSession(session: UploadSession) {
  localStorage.setItem(
    `upload_${session.uploadId}`,
    JSON.stringify({
      ...session,
      completedChunks: [...session.completedChunks],
    }),
  );
}

function getUploadSession(uploadId: string): UploadSession | null {
  const saved = localStorage.getItem(`upload_${uploadId}`);
  if (!saved) return null;
  const parsed = JSON.parse(saved);
  return {
    ...parsed,
    completedChunks: new Set(parsed.completedChunks),
  };
}

async function resumeUpload(
  file: File,
  uploadId: string,
  onProgress: (percent: number) => void,
) {
  const session = getUploadSession(uploadId);
  if (!session) throw new Error("No session found");

  const totalChunks = session.totalChunks;

  for (let i = 0; i < totalChunks; i++) {
    // Skip already uploaded chunks
    if (session.completedChunks.has(i)) continue;

    const start = i * CHUNK_SIZE;
    const end = Math.min(start + CHUNK_SIZE, file.size);
    const chunk = file.slice(start, end);

    await uploadChunk(uploadId, i, chunk);

    session.completedChunks.add(i);
    saveUploadSession(session);
    onProgress((session.completedChunks.size / totalChunks) * 100);
  }
}
```

---

## Drag & Drop Component

```tsx
function DropZone({ onFiles, config }: DropZoneProps) {
  const [isDragOver, setIsDragOver] = useState(false);
  const inputRef = useRef<HTMLInputElement>(null);

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault();
    setIsDragOver(false);

    const files = Array.from(e.dataTransfer.files);
    const validated = files.map((file) => ({
      file,
      validation: validateFile(file, config),
    }));

    onFiles(validated);
  };

  return (
    <div
      onDragOver={(e) => {
        e.preventDefault();
        setIsDragOver(true);
      }}
      onDragLeave={() => setIsDragOver(false)}
      onDrop={handleDrop}
      onClick={() => inputRef.current?.click()}
      role="button"
      tabIndex={0}
      aria-label="Upload files. Click or drag and drop."
      onKeyDown={(e) => {
        if (e.key === "Enter") inputRef.current?.click();
      }}
      className={cn(
        "border-2 border-dashed rounded-xl p-8 text-center cursor-pointer",
        "transition-colors duration-200",
        isDragOver
          ? "border-blue-500 bg-blue-50"
          : "border-gray-300 hover:border-gray-400",
      )}
    >
      <CloudUploadIcon className="w-12 h-12 mx-auto text-gray-400" />
      <p className="mt-4 text-gray-600">
        <span className="font-semibold text-blue-600">Click to upload</span> or
        drag and drop
      </p>
      <p className="text-sm text-gray-400 mt-1">
        PNG, JPG, PDF up to {formatBytes(config.maxSizeBytes)}
      </p>
      <input
        ref={inputRef}
        type="file"
        multiple
        accept={config.allowedTypes.join(",")}
        onChange={(e) => {
          const files = Array.from(e.target.files ?? []);
          onFiles(
            files.map((f) => ({
              file: f,
              validation: validateFile(f, config),
            })),
          );
        }}
        className="hidden"
      />
    </div>
  );
}
```

---

## Upload Progress UI

```tsx
function UploadItem({ upload }: { upload: FileUpload }) {
  const preview = useImagePreview(upload.file);

  return (
    <div className="flex items-center gap-4 p-3 border rounded-lg">
      {/* Preview */}
      <div className="w-12 h-12 rounded-lg overflow-hidden bg-gray-100 flex-shrink-0">
        {preview ? (
          <img src={preview} alt="" className="w-full h-full object-cover" />
        ) : (
          <FileIcon className="w-6 h-6 m-3 text-gray-400" />
        )}
      </div>

      {/* Info & Progress */}
      <div className="flex-1 min-w-0">
        <p className="text-sm font-medium truncate">{upload.file.name}</p>
        <p className="text-xs text-gray-400">{formatBytes(upload.file.size)}</p>
        {upload.status === "uploading" && (
          <div className="mt-1 h-1.5 bg-gray-200 rounded-full overflow-hidden">
            <div
              className="h-full bg-blue-600 rounded-full transition-all duration-300"
              style={{ width: `${upload.progress}%` }}
            />
          </div>
        )}
        {upload.status === "error" && (
          <p className="text-xs text-red-500 mt-1">{upload.error}</p>
        )}
      </div>

      {/* Actions */}
      <div className="flex-shrink-0">
        {upload.status === "uploading" && (
          <button onClick={upload.cancel} aria-label="Cancel upload">
            <XIcon className="w-5 h-5 text-gray-400 hover:text-red-500" />
          </button>
        )}
        {upload.status === "error" && (
          <button
            onClick={upload.retry}
            className="text-sm text-blue-600 hover:underline"
          >
            Retry
          </button>
        )}
        {upload.status === "completed" && (
          <CheckCircleIcon className="w-5 h-5 text-green-500" />
        )}
      </div>
    </div>
  );
}
```

---

## Key Takeaways

> [!tip] File upload design principles
>
> 1. **Validate client + server** — never trust the client alone
> 2. **Chunked uploads** — required for files > 10MB
> 3. **Presigned URLs** — upload directly to S3, skip your server
> 4. **Progress tracking** — XHR provides better progress than fetch
> 5. **Preview with createObjectURL** — faster and more memory-efficient
> 6. **Resume support** — save chunk progress to localStorage
> 7. **Accessible drop zone** — keyboard navigable with ARIA labels

---

## Further Reading

- [[Design-Form-Wizard]] — File upload as a form step
- [[Design-Collaborative-Editor]] — Uploading images into documents
- [[Design-Ecommerce-Page]] — Product image uploads
