# File Uploads

File uploads allow clients to transfer files from their local devices to a backend application for storage, validation, and further processing.

Common examples include:

* Profile pictures and avatars.
* Product images.
* Documents and reports.
* PDF files and spreadsheets.
* Video and audio files.
* Attachments in messaging applications.
* Importing CSV or JSON data.

File uploads are a fundamental backend capability, but they introduce concerns beyond simply receiving a file. A reliable implementation must consider validation, security, storage, performance, access control, and failure handling.

# 🗁 How File Uploads Work

A typical file upload follows this process:

* The user selects a file in the frontend.
* The frontend sends the file to the backend.
* The backend authenticates and authorizes the request.
* The backend validates the file.
* The backend stores the file or forwards it to a storage service.
* The backend saves file metadata.
* The backend returns a response containing the uploaded file information.

The general architecture looks like this:

```text
Client
  |
  | HTTP multipart/form-data
  v
Backend API
  |
  |-- Authentication
  |-- Authorization
  |-- File validation
  |-- Size and type checks
  |
  v
Storage Service
  |
  |-- Local filesystem
  |-- Object storage
  |
  v
Database
  |
  |-- File ID
  |-- Original filename
  |-- Storage key
  |-- MIME type
  |-- File size
  |-- Owner ID
  |
  v
API Response
```

The database generally stores file metadata and storage references rather than the actual file contents.

# 🗁 Multipart Form Data

HTTP requests can transfer files using `multipart/form-data`.

Unlike JSON requests, multipart requests can contain multiple parts, each with its own headers and content.

A multipart request may contain:

* Text fields.
* One or more files.
* Metadata associated with the uploaded files.

Example HTML form:

```html
<form
  action="/api/uploads"
  method="POST"
  enctype="multipart/form-data"
>
  <input type="text" name="title" />

  <input
    type="file"
    name="file"
    accept="image/*"
  />

  <button type="submit">
    Upload
  </button>
</form>
```

The `enctype="multipart/form-data"` attribute tells the browser to encode the form as multipart data.

Without it, a traditional HTML form will not submit the selected file as expected.

# 🗁 Uploading Files with Fetch API

Modern frontend applications commonly use the Fetch API and `FormData`.

```javascript
const formData = new FormData();

formData.append("title", "Profile Picture");
formData.append("file", fileInput.files[0]);

const response = await fetch("/api/uploads", {
  method: "POST",
  body: formData,
});

const result = await response.json();

console.log(result);
```

When sending `FormData`, do not manually set the `Content-Type` header.

The browser automatically generates the multipart boundary and includes it in the request header.

Incorrect:

```javascript
fetch("/api/uploads", {
  method: "POST",
  headers: {
    "Content-Type": "multipart/form-data",
  },
  body: formData,
});
```

The manually specified header does not include the boundary required to parse the multipart request correctly.

# 🗁 File Upload Approaches

There are several ways to implement file uploads, depending on application requirements.

### 🖆 Backend-mediated uploads

The client sends the file directly to the backend, and the backend stores it.

```text
Client
  |
  v
Backend
  |
  v
Storage
```

Advantages:

* Centralized authentication and authorization.
* Backend-controlled validation.
* Simple application architecture.
* Easier integration with business logic.

Disadvantages:

* Backend handles the entire file transfer.
* Large uploads consume application bandwidth.
* Application servers may become bottlenecks.

Suitable for:

* Small and medium-sized files.
* Internal applications.
* Applications with straightforward upload requirements.

### 🖆 Direct-to-object-storage uploads

The backend generates a temporary upload URL, and the client uploads directly to object storage.

```text
Client
  |
  | Request upload authorization
  v
Backend
  |
  | Generate presigned URL
  v
Client
  |
  | Upload file directly
  v
Object Storage
  |
  | Notify backend or confirm upload
  v
Backend
```

Advantages:

* Reduces application server bandwidth.
* Handles large files more efficiently.
* Scales well with object storage services.
* Separates file transfer from application processing.

Disadvantages:

* Requires additional upload authorization logic.
* Requires careful validation after upload.
* Temporary URLs must be protected.
* Upload completion must be tracked reliably.

Suitable for:

* Large files.
* High-volume applications.
* Image and video platforms.
* Applications using cloud object storage.

### 🖆 Chunked uploads

Chunked uploads divide a large file into smaller pieces.

Instead of uploading one large request, the client transfers multiple chunks.

```text
Original File
     |
     v
+---------+---------+---------+---------+
| Chunk 1 | Chunk 2 | Chunk 3 | Chunk 4 |
+---------+---------+---------+---------+
     |         |         |         |
     v         v         v         v
       Upload Individual Chunks
                  |
                  v
            Combine Chunks
                  |
                  v
             Final File
```

Advantages:

* Supports large file transfers.
* Failed chunks can be retried independently.
* Uploads can resume after interruption.
* Can improve reliability on unstable networks.

Disadvantages:

* Requires upload session management.
* Requires chunk tracking.
* Requires final assembly and cleanup.
* Introduces additional implementation complexity.

# 🗁 Handling Uploads in Node.js

Node.js applications commonly use middleware to parse multipart requests.

Popular libraries include:

* Multer.
* Busboy.
* Formidable.

Multer is commonly used with Express applications.

Install it:

```bash
npm install multer
```

Create an Express application:

```javascript
import express from "express";
import multer from "multer";

const app = express();

const upload = multer({
  dest: "uploads/",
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
      message: "File uploaded successfully",
      file: {
        originalName: req.file.originalname,
        mimeType: req.file.mimetype,
        size: req.file.size,
        path: req.file.path,
      },
    });
  }
);

app.listen(3000);
```

The `upload.single("file")` middleware processes one uploaded file from the multipart field named `file`.

After successful parsing, Multer exposes the uploaded file through `req.file`.

For multiple files, use:

```javascript
upload.array("files", 5)
```

This accepts up to five files from a field named `files`.

# 🗁 Disk Storage and Memory Storage

Multer supports different storage strategies.

### 🖆 Disk storage

Disk storage writes uploaded files to the filesystem.

```javascript
import multer from "multer";
import path from "node:path";

const storage = multer.diskStorage({
  destination: "uploads/",

  filename: (req, file, callback) => {
    const extension = path.extname(file.originalname);

    callback(
      null,
      `${crypto.randomUUID()}${extension}`
    );
  },
});

const upload = multer({
  storage,
});
```

Advantages:

* Does not require keeping the entire file in application memory.
* Suitable for larger files within configured limits.
* Files can be processed from disk.

Disadvantages:

* Requires filesystem management.
* Temporary files need cleanup.
* Local storage can be unsuitable for horizontally scaled deployments.

### 🖆 Memory storage

Memory storage keeps the uploaded file in a Buffer.

```javascript
const upload = multer({
  storage: multer.memoryStorage(),
});
```

The file becomes available through:

```javascript
req.file.buffer
```

Advantages:

* Convenient for forwarding files to object storage.
* Avoids writing temporary files to disk.
* Useful for small files and short processing pipelines.

Disadvantages:

* Consumes application memory.
* Large or concurrent uploads can exhaust available memory.
* Requires strict file-size and concurrency limits.

Memory storage should not be used without carefully controlling upload size and concurrency.

# 🗁 File Validation

Never assume an uploaded file is safe simply because the frontend restricts the file picker.

Frontend validation improves user experience, but backend validation is essential because clients can bypass frontend restrictions.

A reliable validation strategy checks several properties.

### 🖆 File size

Limit the maximum size of uploaded files.

```javascript
const upload = multer({
  dest: "uploads/",

  limits: {
    fileSize: 5 * 1024 * 1024,
  },
});
```

This example limits each file to 5 MB.

Other useful limits include:

* Maximum number of files.
* Maximum number of multipart fields.
* Maximum number of parts.
* Maximum field size.

These limits help prevent resource exhaustion.

### 🖆 MIME type

MIME types describe the media type of a file.

Examples:

| MIME type | File type |
| --- | --- |
| `image/jpeg` | JPEG image |
| `image/png` | PNG image |
| `image/webp` | WebP image |
| `application/pdf` | PDF document |
| `text/csv` | CSV document |
| `application/zip` | ZIP archive |

A basic Multer filter:

```javascript
const allowedMimeTypes = [
  "image/jpeg",
  "image/png",
  "image/webp",
];

const upload = multer({
  dest: "uploads/",

  fileFilter: (req, file, callback) => {
    if (!allowedMimeTypes.includes(file.mimetype)) {
      return callback(
        new Error("Unsupported file type")
      );
    }

    callback(null, true);
  },
});
```

However, `file.mimetype` is supplied through request metadata. It is not reliable proof of the file's actual contents.

### 🖆 File signature validation

File signatures, also called magic bytes, help identify file formats using their binary contents.

For example:

* JPEG files commonly begin with `FF D8 FF`.
* PNG files begin with `89 50 4E 47`.
* PDF files commonly begin with `%PDF-`.

A stronger validation process checks the actual file contents using a file-type detection library.

```bash
npm install file-type
```

Example:

```javascript
import { fileTypeFromBuffer } from "file-type";

const detectedType = await fileTypeFromBuffer(
  req.file.buffer
);

if (
  !detectedType ||
  !["image/jpeg", "image/png"].includes(
    detectedType.mime
  )
) {
  return res.status(400).json({
    message: "Invalid file format",
  });
}
```

File signature validation is stronger than trusting extensions or client-provided MIME types, although it does not prove that a file is harmless.

For complex formats, additional content validation may be necessary.

# 🗁 File Naming and Storage Keys

Never rely on the original filename as the physical storage filename.

User-provided filenames can contain:

* Path traversal sequences.
* Special characters.
* Unexpected extensions.
* Duplicate names.
* Misleading file extensions.

Generate a unique storage key instead.

```javascript
import crypto from "node:crypto";

const storageKey = crypto.randomUUID();
```

Example:

```text
Original filename:
my-profile-picture.png

Generated storage key:
8d1c9e7a-2d7b-4c3f-9a20-1f5b8c6d4e31
```

The original filename can be stored separately as metadata.

A useful file metadata structure:

```javascript
const fileMetadata = {
  id: "file_123",
  originalName: "my-profile-picture.png",
  storageKey: "8d1c9e7a-2d7b-4c3f-9a20-1f5b8c6d4e31",
  mimeType: "image/png",
  size: 245760,
  ownerId: "user_456",
  createdAt: new Date(),
};
```

The storage key identifies the physical object, while the metadata describes the file and its relationship to the application.

# 🗁 File Upload Security

File uploads are a common attack surface because uploaded content comes from untrusted clients.

Important security considerations include:

### 🖆 Path traversal

An attacker may submit filenames containing path traversal sequences.

Example:

```text
../../../../etc/passwd
```

Never construct storage paths directly from untrusted filenames.

Generate server-controlled storage keys and ensure files remain inside the intended storage location.

### 🖆 Executable files

Uploaded files should not automatically become executable content.

Avoid storing untrusted uploads inside directories that execute scripts.

For web applications, keep uploaded content outside the application source and executable directories.

### 🖆 Malicious content

Files may contain malicious payloads even when their extensions appear harmless.

Depending on the application, consider:

* File signature validation.
* Antivirus or malware scanning.
* Content disarm and reconstruction for supported document types.
* Sandboxed document processing.
* Restrictions on active content.

### 🖆 Authorization

Authentication alone does not establish permission to upload files to a particular resource.

Check:

* Whether the user is allowed to upload files.
* Whether the user owns the target resource.
* Whether the user can replace an existing file.
* Whether the user can access the uploaded file afterward.

### 🖆 Storage isolation

Use separate storage locations for public and private files.

Private documents should not become publicly accessible simply because they have been uploaded successfully.

### 🖆 Resource exhaustion

Attackers may attempt to exhaust resources using:

* Extremely large files.
* Excessive numbers of files.
* Many concurrent uploads.
* Malformed multipart requests.
* Repeated failed uploads.

Apply request limits, file-size limits, concurrency controls, and rate limiting.

# 🗁 Database Design for Uploaded Files

A relational database can store metadata associated with uploaded files.

Example SQL schema:

```sql
CREATE TABLE files (
  id UUID PRIMARY KEY,

  owner_id UUID NOT NULL,

  original_name VARCHAR(255) NOT NULL,

  storage_key VARCHAR(500) NOT NULL UNIQUE,

  mime_type VARCHAR(150) NOT NULL,

  size_bytes BIGINT NOT NULL,

  storage_provider VARCHAR(50) NOT NULL,

  status VARCHAR(30) NOT NULL DEFAULT 'pending',

  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Possible file statuses:

* `pending`: Upload or processing has not finished.
* `uploaded`: File has been stored successfully.
* `processing`: Background processing is in progress.
* `ready`: File is available for use.
* `failed`: Upload or processing failed.
* `deleted`: File has been logically deleted.

The exact status lifecycle depends on the application.

A useful distinction is that the database record and the physical file are separate resources. They do not automatically participate in one atomic transaction.

For example:

* The file upload may succeed while the database insert fails.
* The database record may exist while the storage operation fails.
* A file may be stored successfully but fail subsequent malware scanning.

A robust design needs cleanup, reconciliation, or retry mechanisms for these situations.

# 🗁 Upload Error Handling

A file upload endpoint should return clear and consistent error responses.

Common errors include:

| HTTP status | Situation |
| --- | --- |
| `400 Bad Request` | Invalid multipart request |
| `401 Unauthorized` | Authentication is required |
| `403 Forbidden` | User is not allowed to upload |
| `413 Content Too Large` | File exceeds the configured limit |
| `415 Unsupported Media Type` | Unsupported file format |
| `429 Too Many Requests` | Upload rate limit exceeded |
| `500 Internal Server Error` | Unexpected server-side failure |
| `503 Service Unavailable` | Storage service is unavailable |

Example error response:

```json
{
  "error": {
    "code": "FILE_TOO_LARGE",
    "message": "The uploaded file exceeds the maximum allowed size."
  }
}
```

Avoid exposing internal filesystem paths, storage credentials, stack traces, or sensitive implementation details.

# 🗁 Upload Lifecycle and Background Processing

Some files require additional processing after upload.

Examples include:

* Generating image thumbnails.
* Extracting PDF text.
* Scanning documents for malware.
* Transcoding videos.
* Importing spreadsheet data.
* Generating previews.

These operations can be expensive and should often run asynchronously.

A typical workflow:

```text
Client
  |
  v
Upload API
  |
  v
Validate File
  |
  v
Store Original File
  |
  v
Save Metadata
  |
  v
Publish Processing Job
  |
  v
Background Worker
  |
  |-- Scan file
  |-- Generate preview
  |-- Extract metadata
  |
  v
Update File Status
  |
  v
File Ready
```

The upload endpoint can return a successful response once the file has been safely accepted and stored, while processing continues in the background.

For this architecture, job retries should be safe, and processing tasks should be idempotent.

# 🗁 Upload API Design

A file upload API should have a clear contract.

Example endpoint:

```http
POST /api/files
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

Request fields:

| Field | Type | Description |
| --- | --- | --- |
| `file` | File | Uploaded file |
| `category` | String | File category |
| `description` | String | Optional description |

Example successful response:

```json
{
  "data": {
    "id": "file_123",
    "originalName": "report.pdf",
    "mimeType": "application/pdf",
    "size": 524288,
    "status": "uploaded",
    "createdAt": "2026-11-22T08:00:00.000Z"
  }
}
```

Do not expose internal filesystem paths or private storage credentials in API responses.

For multiple uploads, decide whether the endpoint should accept partial success or treat the entire batch as one logical operation. Document that behavior clearly.

# 🗁 Upload Progress

For large uploads, users benefit from knowing how much data has been transferred.

The frontend can track upload progress using `XMLHttpRequest`:

```javascript
const formData = new FormData();

formData.append("file", file);

const xhr = new XMLHttpRequest();

xhr.open("POST", "/api/files");

xhr.upload.addEventListener("progress", (event) => {
  if (event.lengthComputable) {
    const percentage = Math.round(
      (event.loaded / event.total) * 100
    );

    console.log(`${percentage}% uploaded`);
  }
});

xhr.addEventListener("load", () => {
  if (xhr.status >= 200 && xhr.status < 300) {
    console.log("Upload completed");
  } else {
    console.error("Upload failed");
  }
});

xhr.addEventListener("error", () => {
  console.error("Network error");
});

xhr.send(formData);
```

This reports transfer progress, not necessarily server-side processing progress.

For applications with asynchronous processing, expose the file's processing status through a separate API or notification mechanism.

# 🗁 Temporary Files and Cleanup

Temporary files can accumulate when uploads fail or processing is interrupted.

A cleanup strategy should account for:

* Incomplete uploads.
* Abandoned upload sessions.
* Failed processing jobs.
* Orphaned storage objects.
* Expired temporary files.
* Deleted database records with remaining physical files.

A scheduled cleanup worker can remove files that have exceeded a defined retention period.

Cleanup should verify that a file is no longer needed before deleting it.

For object storage, lifecycle policies can automatically expire objects under designated temporary prefixes.

# 🗁 Common File Upload Problems

| Problem | Possible cause | Solution |
| --- | --- | --- |
| Upload fails immediately | Incorrect multipart configuration | Use `multipart/form-data` |
| Backend receives no file | Field name mismatch | Match frontend and backend field names |
| Request exceeds limit | File-size restriction | Adjust limits according to requirements |
| Server memory increases | Memory storage or excessive concurrency | Use disk or streaming-based processing |
| Duplicate filenames | Original names used as storage keys | Generate unique storage keys |
| Invalid files are accepted | Only extensions are checked | Validate MIME type and file signatures |
| Upload works locally but fails in production | Local filesystem assumptions | Use shared or object storage |
| Files become publicly accessible | Incorrect storage permissions | Separate public and private access |
| Database records reference missing files | Storage and database operations failed independently | Implement reconciliation and cleanup |
| Processing takes too long | Expensive work runs in the request cycle | Move processing to background workers |

# 🗁 Best Practices

* Treat every uploaded file as untrusted input.
* Validate files on the backend.
* Enforce strict file-size and request limits.
* Validate file signatures where appropriate.
* Generate unique server-controlled storage keys.
* Never trust original filenames as storage paths.
* Keep private files outside publicly accessible directories.
* Implement authentication and resource-level authorization.
* Use object storage for scalable production workloads.
* Use streaming or disk-based processing for large files.
* Avoid holding large uploads in application memory.
* Move expensive processing into background workers.
* Track upload and processing states.
* Handle storage failures and database inconsistencies.
* Clean up abandoned temporary files.
* Monitor upload failures, storage usage, and processing duration.
* Apply retention policies to temporary and obsolete files.

# 🗁 Practical Exercises

* Build an Express endpoint that accepts one file using Multer.
* Add a maximum file-size limit.
* Restrict uploads to JPEG, PNG, and WebP images.
* Validate actual file signatures.
* Generate unique storage keys for uploaded files.
* Store file metadata in a database.
* Implement an endpoint that returns a user's uploaded files.
* Add authorization to prevent users from accessing other users' private files.
* Implement multiple-file uploads with a maximum file count.
* Add upload progress reporting to a frontend.
* Move image thumbnail generation into a background worker.
* Implement cleanup for abandoned temporary uploads.
* Design a direct-to-object-storage upload workflow using presigned URLs.

# 🗁 Key Takeaways

* File uploads transfer untrusted data from clients into backend systems.
* `multipart/form-data` is a common format for transferring files through HTTP.
* Node.js applications can use Multer, Busboy, or Formidable to parse multipart requests.
* File validation should include size, type, and content checks.
* MIME types and filename extensions are not sufficient proof of file validity.
* Storage keys should be generated by the server rather than taken from user input.
* File contents and file metadata are usually stored separately.
* Object storage and direct uploads are useful for scalable applications.
* Large files may require streaming or chunked uploads.
* Background workers are useful for expensive post-upload processing.

# 🗁 Further Reading

* MDN — FormData: <https://developer.mozilla.org/en-US/docs/Web/API/FormData>
* MDN — Using FormData Objects: <https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects>
* Express — Middleware: <https://expressjs.com/en/guide/using-middleware.html>
* Multer — Express File Upload Middleware: <https://github.com/expressjs/multer>
* Busboy — Multipart Parser: <https://github.com/mscdex/busboy>
* OWASP — File Upload Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html>
