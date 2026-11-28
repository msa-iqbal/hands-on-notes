# File Uploads

File uploads allow users to transfer files from their devices to a server or cloud storage system. They are commonly used for profile pictures, document submissions, attachments, product images, reports, and media management.

A robust file upload implementation involves more than selecting a file. It must handle file selection, validation, previews, upload requests, progress tracking, cancellation, error handling, accessibility, and server-side security.

# 🗁 What Are File Uploads?

A file upload transfers a file from a user's local device to a remote application.

Common use cases include:

* Profile pictures and avatars.
* Documents such as PDFs, Word files, and spreadsheets.
* Product images and galleries.
* Audio and video uploads.
* Chat attachments.
* Importing CSV or JSON data.
* Submitting assignments and application documents.

A typical upload workflow looks like this:

```text
User selects file
       |
       v
Browser receives File object
       |
       v
Client-side validation
       |
       v
Optional preview
       |
       v
Create multipart request
       |
       v
Send file to server
       |
       v
Server validates and processes file
       |
       v
Store file and return response
```

Client-side validation improves the user experience, while server-side validation protects the application.

# 🗁 HTML File Input

The browser provides a native file input through `<input type="file">`.

```html
<input type="file" />
```

When the user selects a file, the browser exposes it through the input element's `files` property.

**Selecting multiple files:**

```html
<input type="file" multiple />
```

**Restricting the file picker:**

```html
<input
  type="file"
  accept="image/png, image/jpeg"
/>
```

**Selecting documents:**

```html
<input
  type="file"
  accept=".pdf,.doc,.docx"
/>
```

**Allowing image capture on supported devices:**

```html
<input
  type="file"
  accept="image/*"
  capture="environment"
/>
```

The `capture` attribute is a hint to supported devices. Its behavior depends on the browser and operating system.

# 🗁 File Input Attributes

| Attribute | Purpose |
| --- | --- |
| `type="file"` | Creates a file selector |
| `multiple` | Allows multiple file selection |
| `accept` | Suggests acceptable file types |
| `capture` | Hints which capture device to use |
| `required` | Requires at least one selected file |
| `disabled` | Disables file selection |

The `accept` attribute helps users choose appropriate files, but it does not validate or secure uploads. Users and clients can bypass it.

# 🗁 File and FileList Objects

When a user selects files, the browser provides a `FileList`.

```javascript
const input = document.querySelector(
  'input[type="file"]'
);

const files = input.files;

console.log(files);
```

A `FileList` is an array-like collection of `File` objects.

Access the first selected file:

```javascript
const file = input.files?.[0];

console.log(file);
```

Convert the collection into a regular array when array methods are needed:

```javascript
const selectedFiles = Array.from(
  input.files ?? []
);

selectedFiles.forEach((file) => {
  console.log(file.name);
});
```

# 🗁 File Object Properties

A `File` object represents an individual file selected by the user.

Important properties include:

| Property | Description |
| --- | --- |
| `name` | Original filename |
| `size` | File size in bytes |
| `type` | Browser-reported MIME type |
| `lastModified` | Last modified timestamp |
| `lastModifiedDate` | Deprecated legacy property |

Example:

```javascript
const file = input.files?.[0];

if (file) {
  console.log(file.name);
  console.log(file.size);
  console.log(file.type);
  console.log(file.lastModified);
}
```

Convert bytes into readable units:

```javascript
function formatFileSize(bytes) {
  if (bytes < 1024) {
    return `${bytes} B`;
  }

  if (bytes < 1024 ** 2) {
    return `${(bytes / 1024).toFixed(2)} KB`;
  }

  if (bytes < 1024 ** 3) {
    return `${(bytes / 1024 ** 2).toFixed(2)} MB`;
  }

  return `${(bytes / 1024 ** 3).toFixed(2)} GB`;
}

console.log(formatFileSize(file.size));
```

The `type` property may be empty or inaccurate. It is metadata supplied by the browser, not proof that the file contains the claimed format.

# 🗁 Working with File Inputs in React

File inputs are inherently uncontrolled components in React.

Unlike text inputs, you cannot control their selected file by assigning a file path to the `value` prop.

This is not a valid way to select a local file:

```tsx
<input
  type="file"
  value="/uploads/photo.png"
/>
```

Instead, access the selected files through the change event.

```tsx
import { useState } from "react";
import type { ChangeEvent } from "react";

function FilePicker() {
  const [file, setFile] = useState<File | null>(
    null
  );

  function handleChange(
    event: ChangeEvent<HTMLInputElement>
  ) {
    const selectedFile =
      event.target.files?.[0] ?? null;

    setFile(selectedFile);
  }

  return (
    <div>
      <label htmlFor="document">
        Select a document
      </label>

      <input
        id="document"
        type="file"
        onChange={handleChange}
      />

      {file && <p>{file.name}</p>}
    </div>
  );
}

export default FilePicker;
```

The selected file is stored in React state as a `File` object. This allows the component to display its name, size, validation status, or preview.

# 🗁 Using useRef with File Inputs

You can also access the native file input through `useRef`.

```tsx
import { useRef } from "react";

function FilePicker() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleSubmit() {
    const file = inputRef.current?.files?.[0];

    if (!file) {
      console.log("No file selected");
      return;
    }

    console.log(file.name);
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="file"
      />

      <button
        type="button"
        onClick={handleSubmit}
      >
        Read Selected File
      </button>
    </div>
  );
}
```

Use state when the selected file affects the rendered UI. Use refs when you need imperative access to the native input.

# 🗁 Resetting a File Input

To clear the selected file, set the native input's value to an empty string.

```tsx
function resetFileInput(
  input: HTMLInputElement
) {
  input.value = "";
}
```

In React:

```tsx
import { useRef } from "react";

function FilePicker() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleReset() {
    if (inputRef.current) {
      inputRef.current.value = "";
    }
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="file"
      />

      <button
        type="button"
        onClick={handleReset}
      >
        Clear Selection
      </button>
    </div>
  );
}
```

Clearing the input also allows the user to select the same file again and trigger another change event.

# 🗁 Reading Files in the Browser

The browser provides several APIs for reading selected files.

Choose an API based on what you need to do with the file.

**FileReader**

`FileReader` reads file contents asynchronously and supports several output formats.

```javascript
const reader = new FileReader();

reader.onload = () => {
  console.log(reader.result);
};

reader.onerror = () => {
  console.error(reader.error);
};

reader.readAsText(file);
```

Common methods:

| Method | Result |
| --- | --- |
| `readAsText()` | Text content |
| `readAsDataURL()` | Base64-encoded data URL |
| `readAsArrayBuffer()` | Binary data |
| `readAsBinaryString()` | Legacy binary string API |

For modern applications, prefer `File.text()` and `File.arrayBuffer()` when they meet your requirements.

**File.text()**

Useful for reading text files.

```javascript
async function readTextFile(file) {
  const content = await file.text();

  console.log(content);
}
```

**File.arrayBuffer()**

Useful for accessing binary data.

```javascript
async function readBinaryFile(file) {
  const buffer = await file.arrayBuffer();

  console.log(buffer);
}
```

**File.stream()**

Provides a readable stream of file contents.

```javascript
async function readFileStream(file) {
  const reader = file.stream().getReader();

  try {
    while (true) {
      const { done, value } = await reader.read();

      if (done) break;

      console.log(value);
    }
  } finally {
    reader.releaseLock();
  }
}
```

Streaming is useful when processing large files incrementally rather than loading the entire file into memory.

# 🗁 Previewing Images with Object URLs

A common requirement is displaying an image preview before uploading it.

`URL.createObjectURL()` creates a temporary URL referencing a browser-managed object.

```javascript
const previewUrl = URL.createObjectURL(file);

console.log(previewUrl);
```

Use the URL as an image source:

```html
<img src="blob:..." alt="Selected image" />
```

In React:

```tsx
import { useEffect, useState } from "react";
import type { ChangeEvent } from "react";

function ImagePreview() {
  const [file, setFile] = useState<File | null>(
    null
  );

  const [preview, setPreview] = useState("");

  function handleChange(
    event: ChangeEvent<HTMLInputElement>
  ) {
    const selectedFile =
      event.target.files?.[0] ?? null;

    setFile(selectedFile);
  }

  useEffect(() => {
    if (!file) {
      setPreview("");
      return;
    }

    const objectUrl = URL.createObjectURL(file);

    setPreview(objectUrl);

    return () => {
      URL.revokeObjectURL(objectUrl);
    };
  }, [file]);

  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={handleChange}
      />

      {preview && (
        <img
          src={preview}
          alt="Selected image preview"
          width={240}
        />
      )}
    </div>
  );
}
```

The effect creates an object URL whenever the selected file changes. Its cleanup function releases the previous URL.

Always revoke object URLs when they are no longer needed. Otherwise, browser-managed resources may remain allocated longer than necessary.

# 🗁 Object URLs vs Data URLs

There are two common approaches to displaying local file previews.

| Feature | Object URL | Data URL |
| --- | --- | --- |
| API | `URL.createObjectURL()` | `FileReader.readAsDataURL()` |
| Representation | Browser-managed reference | Encoded file content |
| Memory overhead | Generally lower | Higher for large files |
| Cleanup | Revoke URL | Release references |
| Best use | File previews | When an encoded representation is needed |

For ordinary image previews, object URLs are usually the better choice.

# 🗁 Client-Side File Validation

File validation should happen before starting an upload.

Common validation requirements include:

* Allowed file types.
* Maximum file size.
* Minimum or maximum file count.
* Maximum image dimensions.
* Required file selection.
* Duplicate file detection.

Define validation rules:

```typescript
const MAX_FILE_SIZE = 5 * 1024 * 1024;

const ALLOWED_TYPES = [
  "image/jpeg",
  "image/png",
  "image/webp",
];

function validateFile(file: File): string | null {
  if (!ALLOWED_TYPES.includes(file.type)) {
    return "Only JPEG, PNG, and WebP images are allowed.";
  }

  if (file.size > MAX_FILE_SIZE) {
    return "File size must not exceed 5 MB.";
  }

  return null;
}
```

Usage:

```typescript
const error = validateFile(file);

if (error) {
  console.error(error);
} else {
  console.log("File is valid");
}
```

**Validate file extensions**

```typescript
function hasAllowedExtension(file: File) {
  const allowedExtensions = [
    ".jpg",
    ".jpeg",
    ".png",
    ".webp",
  ];

  const extension = file.name
    .slice(file.name.lastIndexOf("."))
    .toLowerCase();

  return allowedExtensions.includes(extension);
}
```

Extension checks can improve user feedback, but filenames are untrusted and can be misleading.

**Validate multiple files**

```typescript
function validateFiles(files: File[]) {
  const MAX_FILES = 5;

  if (files.length === 0) {
    return "Please select at least one file.";
  }

  if (files.length > MAX_FILES) {
    return `You can upload a maximum of ${MAX_FILES} files.`;
  }

  for (const file of files) {
    const error = validateFile(file);

    if (error) {
      return `${file.name}: ${error}`;
    }
  }

  return null;
}
```

Client-side validation improves usability. The server must independently validate every uploaded file.

# 🗁 File Upload with FormData

The `FormData` API creates multipart form data that can include files and ordinary form fields.

Create a `FormData` object:

```javascript
const formData = new FormData();

formData.append("avatar", file);
```

Add additional fields:

```javascript
formData.append("name", "Muhammad");
formData.append("email", "user@example.com");
formData.append("avatar", file);
```

Append multiple files using the same field name:

```javascript
const formData = new FormData();

for (const file of files) {
  formData.append("attachments", file);
}
```

The server must be configured to interpret repeated values under the same field name.

**Submit files with fetch**

```javascript
async function uploadFile(file) {
  const formData = new FormData();

  formData.append("file", file);

  const response = await fetch("/api/uploads", {
    method: "POST",
    body: formData,
  });

  if (!response.ok) {
    throw new Error("File upload failed");
  }

  return response.json();
}
```

Do not manually set the `Content-Type` header when sending `FormData` through `fetch`.

The browser automatically generates the multipart content type and its boundary. Setting the header manually can result in an invalid request.

# 🗁 React File Upload Example

A reusable file upload component should handle:

* File selection.
* File validation.
* Loading state.
* Success and error messages.
* Duplicate submission prevention.
* Clearing the selected file.

```tsx
import { useState } from "react";
import type { ChangeEvent, FormEvent } from "react";

type UploadStatus =
  | "idle"
  | "uploading"
  | "success"
  | "error";

const MAX_FILE_SIZE = 5 * 1024 * 1024;

const ALLOWED_TYPES = [
  "image/jpeg",
  "image/png",
  "image/webp",
];

function FileUploader() {
  const [file, setFile] = useState<File | null>(null);
  const [status, setStatus] =
    useState<UploadStatus>("idle");

  const [error, setError] = useState("");
  const [message, setMessage] = useState("");

  function handleChange(
    event: ChangeEvent<HTMLInputElement>
  ) {
    const selectedFile =
      event.target.files?.[0] ?? null;

    setFile(null);
    setError("");
    setMessage("");
    setStatus("idle");

    if (!selectedFile) return;

    if (!ALLOWED_TYPES.includes(selectedFile.type)) {
      setError("Unsupported file type.");
      return;
    }

    if (selectedFile.size > MAX_FILE_SIZE) {
      setError("Maximum file size is 5 MB.");
      return;
    }

    setFile(selectedFile);
  }

  async function handleSubmit(
    event: FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    if (!file || status === "uploading") {
      return;
    }

    setStatus("uploading");
    setError("");
    setMessage("");

    try {
      const formData = new FormData();

      formData.append("file", file);

      const response = await fetch("/api/uploads", {
        method: "POST",
        body: formData,
      });

      if (!response.ok) {
        throw new Error("Upload failed.");
      }

      setStatus("success");
      setMessage("File uploaded successfully.");
    } catch (err) {
      setStatus("error");

      setError(
        err instanceof Error
          ? err.message
          : "An unexpected error occurred."
      );
    }
  }

  function handleReset() {
    setFile(null);
    setStatus("idle");
    setError("");
    setMessage("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="upload">
        Choose an image
      </label>

      <input
        id="upload"
        type="file"
        accept="image/jpeg,image/png,image/webp"
        onChange={handleChange}
        disabled={status === "uploading"}
      />

      {file && (
        <p>
          {file.name} ({formatFileSize(file.size)})
        </p>
      )}

      {error && (
        <p role="alert">
          {error}
        </p>
      )}

      {message && (
        <p role="status">
          {message}
        </p>
      )}

      <button
        type="submit"
        disabled={!file || status === "uploading"}
      >
        {status === "uploading"
          ? "Uploading..."
          : "Upload File"}
      </button>

      <button
        type="button"
        onClick={handleReset}
        disabled={status === "uploading"}
      >
        Clear
      </button>
    </form>
  );
}

function formatFileSize(bytes: number) {
  return `${(bytes / 1024 / 1024).toFixed(2)} MB`;
}

export default FileUploader;
```

This example handles the basic upload lifecycle. A production component should also consider cancellation, progress reporting, retries, and server-provided validation errors.

# 🗁 Upload Progress

The browser's `fetch` API does not provide a conventional upload progress event.

When upload progress is required, `XMLHttpRequest` provides an upload progress event.

```javascript
function uploadWithProgress(file, onProgress) {
  return new Promise((resolve, reject) => {
    const formData = new FormData();

    formData.append("file", file);

    const xhr = new XMLHttpRequest();

    xhr.open("POST", "/api/uploads");

    xhr.upload.addEventListener("progress", (event) => {
      if (!event.lengthComputable) return;

      const percentage = Math.round(
        (event.loaded / event.total) * 100
      );

      onProgress(percentage);
    });

    xhr.addEventListener("load", () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        try {
          resolve(JSON.parse(xhr.responseText));
        } catch {
          resolve(xhr.responseText);
        }
      } else {
        reject(new Error("Upload failed"));
      }
    });

    xhr.addEventListener("error", () => {
      reject(new Error("Network error"));
    });

    xhr.addEventListener("abort", () => {
      reject(new Error("Upload cancelled"));
    });

    xhr.send(formData);
  });
}
```

Usage:

```javascript
const result = await uploadWithProgress(
  file,
  (percentage) => {
    console.log(`Uploaded: ${percentage}%`);
  }
);
```

The progress event reports bytes transferred by the browser, not necessarily the amount of processing completed by the server.

# 🗁 Upload Cancellation

For uploads using `fetch`, `AbortController` provides request cancellation.

```javascript
const controller = new AbortController();

async function uploadFile(file) {
  const formData = new FormData();

  formData.append("file", file);

  const response = await fetch("/api/uploads", {
    method: "POST",
    body: formData,
    signal: controller.signal,
  });

  return response.json();
}

function cancelUpload() {
  controller.abort();
}
```

Handle cancellation separately from ordinary errors:

```javascript
try {
  await uploadFile(file);
} catch (error) {
  if (error instanceof Error && error.name === "AbortError") {
    console.log("Upload cancelled");
  } else {
    console.error("Upload failed", error);
  }
}
```

For `XMLHttpRequest`, call:

```javascript
xhr.abort();
```

Cancellation stops the client-side request, but it does not guarantee that the server has rolled back work already received or stored. The server may need an explicit cleanup operation.

# 🗁 Drag and Drop Uploads

Drag and drop allows users to drop files into a designated upload area.

The browser exposes dropped files through `DataTransfer.files`.

```html
<div id="drop-zone">
  Drop files here
</div>
```

Basic implementation:

```javascript
const dropZone = document.querySelector("#drop-zone");

dropZone.addEventListener("dragover", (event) => {
  event.preventDefault();
});

dropZone.addEventListener("drop", (event) => {
  event.preventDefault();

  const files = Array.from(
    event.dataTransfer.files
  );

  console.log(files);
});
```

Calling `preventDefault()` during `dragover` allows the element to accept dropped files.

A reusable React example:

```tsx
import { useState } from "react";

function DropZone() {
  const [files, setFiles] = useState<File[]>([]);
  const [isDragging, setIsDragging] = useState(false);

  function handleDrop(
    event: React.DragEvent<HTMLDivElement>
  ) {
    event.preventDefault();
    setIsDragging(false);

    const droppedFiles = Array.from(
      event.dataTransfer.files
    );

    setFiles(droppedFiles);
  }

  return (
    <div
      onDragOver={(event) => event.preventDefault()}
      onDragEnter={() => setIsDragging(true)}
      onDragLeave={() => setIsDragging(false)}
      onDrop={handleDrop}
      aria-label="File drop area"
    >
      <p>
        {isDragging
          ? "Drop files here"
          : "Drag files here"}
      </p>

      {files.map((file) => (
        <p key={`${file.name}-${file.lastModified}`}>
          {file.name}
        </p>
      ))}
    </div>
  );
}
```

A production drop zone should also:

* Validate dropped files.
* Support multiple files when appropriate.
* Display an obvious drag-over state.
* Handle nested drag events carefully.
* Provide a normal file input as an alternative.
* Allow keyboard users to select files.
* Avoid making drag and drop the only available interaction.

# 🗁 Upload States

A file uploader should represent its lifecycle explicitly.

| State | Meaning |
| --- | --- |
| `idle` | No upload is active |
| `selected` | File has been selected |
| `validating` | File is being checked |
| `uploading` | File is being transferred |
| `success` | Upload completed successfully |
| `error` | Upload failed |
| `cancelled` | Upload was cancelled |

A typical state transition:

```text
Idle
 |
 v
Selected
 |
 v
Validating
 |
 +------ Invalid ------> Error
 |
 v
Uploading
 |
 +------ Failure ------> Error
 |
 +------ Cancel -------> Cancelled
 |
 v
Success
```

For complex upload workflows, a state machine can make transitions and permitted operations easier to manage.

# 🗁 File Upload User Experience

A good upload interface should communicate what is happening.

Useful features include:

* Selected filename and file size.
* File type and size restrictions.
* Preview for supported media.
* Upload progress.
* Cancel upload action.
* Remove selected file action.
* Retry after failure.
* Clear success and error messages.
* Multiple file support when needed.

For accessibility, associate a visible label with the file input and use a status region for asynchronous feedback.

```tsx
<label htmlFor="attachment">
  Attach a document
</label>

<input
  id="attachment"
  type="file"
  aria-describedby="attachment-help"
/>

<p id="attachment-help">
  PDF files only. Maximum size: 10 MB.
</p>

<p role="status" aria-live="polite">
  Uploading document...
</p>
```

Use `role="alert"` for important errors that need immediate announcement.

# 🗁 Server-Side File Validation

Client-side validation is not a security boundary.

An attacker can bypass the browser interface and send an upload request directly to the server.

The server must independently enforce:

* Allowed file formats.
* Maximum file size.
* Maximum number of files.
* Actual file content and signature.
* User authorization.
* Storage restrictions.
* Application-specific business rules.

**Validate file signatures**

File signatures, sometimes called magic bytes, are byte patterns associated with file formats.

For example, a PNG file begins with a recognizable signature.

Checking file signatures provides stronger evidence of file type than trusting the filename or browser-reported MIME type.

However, signature validation alone is not sufficient. A file may contain malicious content even when its signature is valid.

**Use an allowlist**

Prefer explicitly permitted formats over attempting to block dangerous extensions.

For example:

```javascript
const allowedExtensions = new Set([
  ".jpg",
  ".jpeg",
  ".png",
  ".pdf",
]);
```

The backend should validate the extension, detected content type, and application-specific rules together.

**Limit file sizes**

Enforce upload limits at multiple layers:

* Reverse proxy or web server.
* Application request parser.
* Upload service.
* Storage provider.
* User quota system.

This reduces resource exhaustion and oversized upload attacks.

# 🗁 File Upload Security

File uploads introduce security risks because the application accepts content created outside its trust boundary.

Important security practices include:

**Never trust original filenames**

An uploaded filename may contain unexpected characters, path separators, or misleading extensions.

Generate a random server-side storage name instead.

```javascript
import { randomUUID } from "node:crypto";

const storageName = randomUUID();
```

Preserve the original filename separately as metadata when necessary, after applying appropriate normalization and output encoding.

**Prevent path traversal**

Never construct filesystem paths directly from untrusted filenames.

Avoid trusting paths such as:

```text
../../config/secrets.txt
```

Generate storage paths on the server and ensure files remain inside the intended storage directory.

**Store uploads outside the public web root**

Private documents should not be directly accessible through predictable public URLs.

Use controlled download endpoints or private object storage with authorization.

**Scan uploaded files**

Depending on the application, consider:

* Antivirus or malware scanning.
* Content disarm and reconstruction for supported document types.
* File format validation.
* Image decoding and re-encoding.
* Quarantine before publication.

**Be careful with SVG files**

SVG is an XML-based image format that can contain active content and external references.

Treat user-supplied SVG files as potentially active content. Avoid serving them inline from a trusted application origin without an appropriate sanitization and isolation strategy.

**Protect against archive attacks**

ZIP and other archive files can contain:

* Extremely large decompressed content.
* Excessive numbers of files.
* Nested archives.
* Path traversal entries.
* Unexpected file types.

Apply decompression limits, entry-count limits, path validation, and processing timeouts.

**Protect upload endpoints**

Use appropriate authentication, authorization, CSRF protections where applicable, rate limiting, and per-user storage quotas.

# 🗁 Upload Architecture

Different applications require different upload architectures.

**Direct backend upload**

```text
Browser
   |
   | Multipart request
   v
Application Server
   |
   | Validate and process
   v
File Storage
```

The browser sends the file to the application server, which validates it and stores it.

Advantages:

* Simple architecture.
* Centralized authorization.
* Server controls validation and storage.

Disadvantages:

* Application server handles file transfer traffic.
* Large uploads consume server bandwidth and resources.

Suitable for small and medium-sized uploads.

**Direct-to-object-storage upload**

For larger applications, the backend can authorize a direct upload to object storage.

```text
Browser
   |
   | Request upload authorization
   v
Application Server
   |
   | Generate presigned upload URL
   v
Browser
   |
   | Upload file directly
   v
Object Storage
   |
   | Confirm upload
   v
Application Server
```

A typical workflow:

* Browser requests permission to upload a file.
* Backend authenticates the user and validates the upload request.
* Backend creates a short-lived presigned upload URL.
* Browser uploads directly to object storage.
* Backend verifies the resulting object and records its metadata.

The backend must still enforce authorization, allowed object keys, size constraints, and file validation. A presigned URL grants limited access to a specific storage operation; it does not make the uploaded content trustworthy.

**Multipart and resumable uploads**

Large files may need to be uploaded in chunks.

```text
Original File
     |
     +---- Chunk A
     |
     +---- Chunk B
     |
     +---- Chunk C
     |
     v
Server or Storage
     |
     v
Combine Chunks
     |
     v
Completed File
```

Benefits include:

* Retrying failed chunks.
* Resuming interrupted uploads.
* Better handling of unreliable networks.
* Parallel transfer where supported.
* Reduced need to restart large uploads.

A robust resumable upload protocol should track upload identifiers, chunk positions, checksums, expiration, and incomplete-upload cleanup.

# 🗁 Backend File Handling with Node.js

A standard JSON body parser does not automatically parse multipart file uploads.

In Node.js applications using Express, middleware such as Multer can process `multipart/form-data`.

Installation:

```bash
npm install express multer
```

Basic example:

```javascript
import express from "express";
import multer from "multer";

const app = express();

const upload = multer({
  dest: "uploads/",
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1,
  },
});

app.post(
  "/api/uploads",
  upload.single("file"),
  (req, res) => {
    if (!req.file) {
      return res.status(400).json({
        message: "No file uploaded",
      });
    }

    return res.status(201).json({
      message: "Upload successful",
      filename: req.file.filename,
      size: req.file.size,
    });
  }
);
```

The field name in `upload.single("file")` must match the name used by the browser:

```javascript
formData.append("file", file);
```

This is a basic demonstration, not a complete secure upload service. Production implementations should add content validation, authorization, safe storage configuration, malware scanning where appropriate, and controlled download access.

For large uploads, streaming to storage can avoid buffering the entire file in application memory.

# 🗁 Common File Upload Mistakes

| Mistake | Better approach |
| --- | --- |
| Trusting `accept` as validation | Validate independently on the server |
| Trusting `file.type` | Inspect actual file content |
| Trusting the original filename | Generate safe storage names |
| Manually setting multipart `Content-Type` | Let the browser set the boundary |
| Keeping object URLs forever | Revoke URLs during cleanup |
| Loading huge files entirely into memory | Use streams or chunked processing |
| Allowing unlimited file sizes | Enforce layered size limits |
| Ignoring upload failures | Provide clear errors and retry options |
| Making drag and drop mandatory | Provide a keyboard-accessible file picker |
| Assuming cancellation rolls back storage | Implement server-side cleanup when necessary |
| Serving arbitrary uploads from the application origin | Use safe storage and controlled delivery |

# 🗁 Best Practices

* Use native file inputs as the foundation of upload interfaces.
* Keep file inputs uncontrolled and manage selected `File` objects through events or refs.
* Validate file count, size, and supported formats before upload.
* Treat client-side checks as usability features, not security controls.
* Always validate uploaded content on the backend.
* Use `FormData` for multipart requests.
* Never manually set the multipart `Content-Type` boundary.
* Revoke object URLs after previews are no longer needed.
* Use progress reporting for large or long-running uploads.
* Support cancellation and retry where appropriate.
* Use random storage identifiers instead of trusting filenames.
* Keep private uploads outside public storage paths.
* Use resumable uploads when large files or unreliable networks justify the complexity.
* Provide accessible feedback for every upload state.
* Apply rate limits, authorization checks, and storage quotas.

# 🗁 Practice Exercises

**Exercise: Basic file picker**

Build a React component that selects one file and displays its name, type, and size.

**Exercise: Multiple file selection**

Allow users to select multiple files and display them in a list.

**Exercise: File validation**

Accept only JPEG, PNG, and WebP images with a maximum size of 5 MB.

**Exercise: Image preview**

Display an image preview using `URL.createObjectURL()` and clean up the URL when the selected file changes.

**Exercise: FormData upload**

Create a form that sends a selected file and additional text fields to an API endpoint.

**Exercise: Upload progress**

Use `XMLHttpRequest` to display upload progress as a percentage.

**Exercise: Upload cancellation**

Add a cancel button using `AbortController` or `XMLHttpRequest.abort()`.

**Exercise: Drag and drop**

Build an accessible drop zone that supports both drag-and-drop and ordinary file selection.

**Exercise: Secure backend upload**

Create an Express endpoint that enforces file size limits, validates file content, generates safe storage names, and restricts access to uploaded files.

**Exercise: Production upload architecture**

Design a direct-to-object-storage workflow with presigned URLs, upload verification, authorization, and incomplete-upload cleanup.

# 🗁 Key Takeaways

* A browser-selected file is represented by a `File` object.
* A `FileList` contains the selected files.
* React file inputs are inherently uncontrolled.
* `FileReader`, `File.text()`, `File.arrayBuffer()`, and `File.stream()` provide different ways to read file contents.
* Object URLs are useful for previews and must be revoked when no longer needed.
* `FormData` is the standard browser API for multipart file submissions.
* `XMLHttpRequest` supports conventional upload progress events.
* `AbortController` can cancel fetch requests.
* Drag-and-drop should complement, not replace, an accessible file picker.
* Backend validation and secure storage are essential for production file upload systems.
