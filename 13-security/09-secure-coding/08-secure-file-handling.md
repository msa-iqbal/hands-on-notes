# Secure File Handling

Secure file handling is the practice of safely creating, reading, uploading, downloading, modifying, storing, and deleting files within an application.

Files are common sources of security vulnerabilities because they interact with user-controlled input, filesystem permissions, application processes, and external storage systems.

An insecure file-handling implementation can expose sensitive information, overwrite important files, execute malicious content, or allow unauthorized access to the server filesystem.

Secure file handling requires strict validation, controlled storage, appropriate permissions, and safe filesystem operations.

# 🗁 What Is Secure File Handling?

Secure file handling ensures that an application processes files without allowing attackers to abuse filesystem operations or uploaded content.

Important security objectives include:

* Preventing unauthorized file access.
* Restricting file uploads to approved formats.
* Preventing path traversal.
* Avoiding arbitrary file overwrites.
* Preventing malicious file execution.
* Protecting sensitive files.
* Enforcing file-size limits.
* Managing file permissions correctly.
* Safely processing archives and compressed files.
* Preventing temporary-file vulnerabilities.

# 🗁 Common File Handling Vulnerabilities

| Vulnerability | Description |
|---|---|
| Path Traversal | Accessing files outside an intended directory |
| Unrestricted File Upload | Uploading dangerous or unexpected file types |
| Arbitrary File Write | Writing files to unauthorized locations |
| Arbitrary File Read | Reading files without proper authorization |
| File Overwrite | Replacing existing files without permission |
| Malicious File Execution | Executing uploaded or processed files |
| Symbolic Link Attacks | Abusing filesystem links to access unintended locations |
| ZIP Slip | Extracting archive entries outside the destination directory |
| Insecure Temporary Files | Exposing temporary files through predictable names or permissions |
| Resource Exhaustion | Consuming excessive storage or processing resources |

# 🗁 Path Traversal

Path traversal occurs when an attacker manipulates a file path to access resources outside the application's intended directory.

A common traversal sequence is:

```text
../
```

It represents the parent directory in many filesystem path conventions.

Example malicious input:

```text
../../../../etc/passwd
```

Unsafe implementation:

```javascript
import fs from "node:fs/promises";
import path from "node:path";

app.get("/download", async (req, res) => {
  const filePath = path.join(
    process.cwd(),
    "uploads",
    req.query.file
  );

  const content = await fs.readFile(filePath);

  res.send(content);
});
```

The application trusts the supplied filename without ensuring that the resolved path remains inside the permitted directory.

Safer implementation:

```javascript
import path from "node:path";
import fs from "node:fs/promises";

const uploadDirectory = path.resolve("uploads");

function resolveSafePath(filename) {
  if (
    typeof filename !== "string" ||
    filename.length === 0 ||
    filename.includes("\0")
  ) {
    throw new Error("Invalid filename");
  }

  const resolvedPath = path.resolve(
    uploadDirectory,
    filename
  );

  const relativePath = path.relative(
    uploadDirectory,
    resolvedPath
  );

  if (
    relativePath === ".." ||
    relativePath.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relativePath)
  ) {
    throw new Error("Path traversal detected");
  }

  return resolvedPath;
}
```

Usage:

```javascript
app.get("/download", async (req, res, next) => {
  try {
    const filePath = resolveSafePath(req.query.file);

    res.download(filePath);
  } catch {
    res.status(400).json({
      success: false,
      message: "Invalid file path."
    });
  }
});
```

This is a basic path-containment check. For sensitive file operations, also account for symbolic links, concurrent filesystem changes, and authorization. Prefer server-generated file identifiers mapped to trusted storage records instead of accepting arbitrary filesystem paths from clients.

# 🗁 Directory Traversal Prevention

Directory traversal prevention should be enforced at every filesystem boundary.

Recommended controls:

* Avoid accepting complete filesystem paths from users.
* Use server-generated filenames.
* Resolve paths against a fixed storage directory.
* Verify that resolved paths remain within the allowed directory.
* Reject null bytes and unexpected path formats.
* Avoid following untrusted symbolic links.
* Restrict filesystem permissions.
* Use dedicated storage directories.
* Apply authorization before accessing files.

A particularly effective architecture is to accept an opaque file identifier rather than a filesystem path.

Example:

```javascript
app.get("/files/:id", async (req, res) => {
  const file = await fileRepository.findById(req.params.id);

  if (!file) {
    return res.status(404).json({
      message: "File not found."
    });
  }

  if (!canAccessFile(req.user, file)) {
    return res.status(403).json({
      message: "Access denied."
    });
  }

  return res.download(file.storagePath);
});
```

The storage path is retrieved from trusted server-side metadata rather than supplied by the requester.

# 🗁 Unrestricted File Upload

Unrestricted file upload occurs when an application accepts files without sufficiently controlling their type, size, content, or destination.

Attackers may upload:

* Executable files.
* Malicious scripts.
* Unexpected archive files.
* Oversized files.
* Files containing malicious content.
* Files designed to exploit image or document-processing libraries.

Unsafe implementation:

```javascript
app.post("/upload", upload.single("file"), (req, res) => {
  res.json({
    message: "File uploaded",
    filename: req.file.originalname
  });
});
```

This implementation is insufficient if the upload configuration does not enforce appropriate file restrictions.

# 🗁 File Extension Validation

File extension validation checks whether an uploaded filename ends with an allowed extension.

Example:

```javascript
const allowedExtensions = [
  ".jpg",
  ".jpeg",
  ".png",
  ".pdf"
];

function hasAllowedExtension(filename) {
  const extension = path.extname(filename).toLowerCase();

  return allowedExtensions.includes(extension);
}
```

However, extension validation alone is not sufficient.

An attacker can rename a malicious file using an allowed extension.

For example:

```text
malicious.exe
```

can be renamed to:

```text
document.pdf
```

Use extension validation as one layer of a broader validation strategy.

# 🗁 MIME Type Validation

MIME types describe the media type associated with file content.

Examples:

| File format | MIME type |
|---|---|
| JPEG | `image/jpeg` |
| PNG | `image/png` |
| PDF | `application/pdf` |
| Plain text | `text/plain` |
| JSON | `application/json` |
| ZIP | `application/zip` |

Browsers and multipart parsers often receive a MIME type supplied by the client.

This value must not be trusted as proof of the actual file format.

Use content inspection or format-specific parsers to validate uploaded files.

# 🗁 File Signature Validation

File signatures, sometimes called magic bytes, help identify file formats based on their binary content.

For example:

| Format | Typical signature |
|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| JPEG | `FF D8 FF` |
| PDF | `%PDF-` |
| ZIP | `50 4B 03 04` |

Example PNG signature validation:

```javascript
function isPng(buffer) {
  const signature = Buffer.from([
    0x89, 0x50, 0x4E, 0x47,
    0x0D, 0x0A, 0x1A, 0x0A
  ]);

  return (
    buffer.length >= signature.length &&
    buffer.subarray(0, signature.length).equals(signature)
  );
}
```

Signature validation improves format detection but does not prove that the entire file is valid or safe.

A secure upload process should also use format-aware parsing and consider malware scanning.

# 🗁 Secure File Upload with Express and Multer

Multer is a middleware commonly used to handle multipart form-data uploads in Express.

Example:

```typescript
import express from "express";
import multer from "multer";
import path from "node:path";
import { randomUUID } from "node:crypto";

const app = express();

const uploadDirectory = path.resolve("private-uploads");

const allowedMimeTypes = new Set([
  "image/jpeg",
  "image/png",
  "application/pdf"
]);

const storage = multer.diskStorage({
  destination: uploadDirectory,

  filename: (req, file, callback) => {
    const extension = path.extname(file.originalname).toLowerCase();

    callback(null, `${randomUUID()}${extension}`);
  }
});

const upload = multer({
  storage,

  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1
  },

  fileFilter: (req, file, callback) => {
    if (!allowedMimeTypes.has(file.mimetype)) {
      return callback(
        new Error("Unsupported file type")
      );
    }

    callback(null, true);
  }
});

app.post(
  "/upload",
  upload.single("file"),
  async (req, res) => {
    if (!req.file) {
      return res.status(400).json({
        message: "File is required."
      });
    }

    res.status(201).json({
      message: "File uploaded successfully.",
      filename: req.file.filename
    });
  }
);
```

This example demonstrates:

* Server-generated filenames.
* Restricted MIME types.
* File-size limits.
* A controlled storage directory.
* Limited upload count.

The MIME type is still client-controlled in this example. Production systems should additionally inspect file signatures, validate the actual format, and scan files where appropriate.

The upload directory should not be directly executable or publicly accessible.

# 🗁 Secure Filename Generation

Never depend on user-provided filenames as the physical storage filename.

Original filenames may contain:

* Path separators.
* Special characters.
* Unicode variations.
* Reserved filesystem names.
* Duplicate names.
* Misleading extensions.

Use unpredictable server-generated identifiers.

Example:

```javascript
import { randomUUID } from "node:crypto";

const storedFilename = `${randomUUID()}.pdf`;
```

Store the original filename separately as metadata if it is needed for display or download.

Before displaying an original filename, treat it as untrusted text and encode it appropriately.

# 🗁 File Storage Isolation

Uploaded files should be stored separately from application source code and executable directories.

Recommended storage architecture:

```mermaid
flowchart TD
    A["Client Upload"] --> B["Upload Endpoint"]
    B --> C["Validate Request"]
    C --> D["Inspect File Content"]
    D --> E["Malware Scanning"]
    E --> F["Private Storage"]
    F --> G["File Metadata Database"]
    G --> H["Authorized Download Endpoint"]
    H --> I["Access Control Check"]
    I --> J["Stream File to Client"]
```

Possible storage locations include:

* Dedicated private filesystem directories.
* Object storage services.
* Isolated file-storage servers.
* Private cloud storage buckets.

Do not place untrusted uploads inside directories where the web server executes scripts.

# 🗁 File Permissions

Filesystem permissions determine which users and processes can access files.

On Linux, permissions are commonly represented by:

* Read (`r`)
* Write (`w`)
* Execute (`x`)

Example:

```bash
chmod 640 uploaded-document.pdf
```

This gives the owner read/write access and the group read access, with no permissions for others.

For a private upload directory:

```bash
chmod 750 private-uploads
```

Use appropriate ownership and group membership as well.

Avoid unnecessarily permissive settings such as:

```bash
chmod 777 private-uploads
```

The application process should receive only the filesystem permissions required for its responsibilities.

# 🗁 File Download Security

File downloads must enforce authentication, authorization, and safe response headers.

Example:

```typescript
app.get("/files/:id/download", async (req, res) => {
  const file = await fileRepository.findById(req.params.id);

  if (!file) {
    return res.status(404).json({
      message: "File not found."
    });
  }

  if (!canAccessFile(req.user, file)) {
    return res.status(403).json({
      message: "Access denied."
    });
  }

  res.setHeader(
    "X-Content-Type-Options",
    "nosniff"
  );

  res.setHeader(
    "Content-Disposition",
    "attachment"
  );

  res.download(file.storagePath, file.downloadName);
});
```

Additional considerations:

* Verify file ownership or access permissions.
* Avoid exposing internal storage paths.
* Use safe download filenames.
* Set appropriate content types.
* Use `Content-Disposition: attachment` when downloading untrusted content.
* Prevent public access to private files.
* Use short-lived signed URLs when supported by the storage platform.

# 🗁 Content-Type and Browser Execution

Browsers may interpret downloaded or served files according to their content type and response headers.

Serving untrusted HTML or SVG content directly from the application's primary origin can create security risks.

For potentially active content:

* Prefer downloading rather than inline rendering.
* Use appropriate content types.
* Apply `X-Content-Type-Options: nosniff`.
* Consider serving user content from a separate origin.
* Avoid sharing sensitive authentication cookies with the upload origin.
* Apply restrictive security headers.

A separate origin provides additional isolation, but its configuration must also prevent unintended access to application resources.

# 🗁 ZIP Slip and Archive Extraction

ZIP Slip is a path traversal vulnerability that can occur when extracting archive files.

A malicious archive may contain entries with paths that escape the intended extraction directory.

Example archive entry:

```text
../../application/config.js
```

Unsafe extraction code may write files outside the destination directory.

A safer approach validates every archive entry before extraction:

```javascript
import path from "node:path";

function resolveArchiveEntry(
  destination,
  entryName
) {
  const root = path.resolve(destination);

  const target = path.resolve(root, entryName);

  const relative = path.relative(root, target);

  if (
    relative === ".." ||
    relative.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relative)
  ) {
    throw new Error("Unsafe archive entry");
  }

  return target;
}
```

Archive extraction also requires protection against:

* Symbolic links.
* Excessive entry counts.
* Excessive decompressed size.
* Nested archive expansion.
* Unexpected file types.
* Duplicate filenames.
* Resource exhaustion.

Use maintained archive libraries and verify their extraction behavior rather than implementing archive parsing manually.

# 🗁 Symbolic Link Security

A symbolic link is a filesystem object that references another file or directory.

An attacker may exploit symbolic links to redirect file operations outside an intended storage directory.

For example, a link inside an upload directory might reference a sensitive system file.

Security considerations:

* Avoid following untrusted symbolic links.
* Restrict permissions on storage directories.
* Use trusted directory ownership.
* Validate file types with filesystem metadata.
* Prefer operating-system APIs that safely operate relative to trusted directory descriptors where available.
* Consider race conditions between validation and file access.

A simple path-containment check alone does not eliminate symbolic-link attacks.

# 🗁 Temporary File Security

Temporary files are used for intermediate processing, uploads, exports, and generated reports.

Insecure temporary-file handling can expose sensitive data or allow attackers to overwrite files.

Avoid predictable filenames:

```javascript
const filename = "/tmp/uploaded-file.txt";
```

Multiple requests may collide with the same filename.

Use secure temporary-file creation mechanisms:

```javascript
import { mkdtemp, rm } from "node:fs/promises";
import { tmpdir } from "node:os";
import path from "node:path";

const directory = await mkdtemp(
  path.join(tmpdir(), "myapp-")
);

try {
  // Process temporary files inside this directory.
} finally {
  await rm(directory, {
    recursive: true,
    force: true
  });
}
```

Additional practices:

* Use unpredictable temporary directory names.
* Restrict permissions.
* Avoid exposing temporary paths.
* Delete temporary data after processing.
* Prevent concurrent requests from sharing unsafe temporary filenames.
* Avoid storing sensitive data in globally accessible temporary locations.

# 🗁 File Upload Resource Limits

File uploads can consume significant memory, storage, CPU, and network bandwidth.

An attacker may exploit unrestricted uploads to cause denial of service.

Apply limits to:

* Maximum file size.
* Number of files per request.
* Total request-body size.
* Upload rate.
* Concurrent uploads.
* Archive decompression size.
* Image dimensions.
* Document-processing time.
* Storage quotas per user.

For large files, prefer streaming or direct-to-object-storage uploads instead of buffering entire files in application memory.

# 🗁 File Integrity Verification

File integrity verification determines whether file content has changed unexpectedly.

Cryptographic hashes can identify changes to file contents.

Example using SHA-256:

```javascript
import { createHash } from "node:crypto";
import { createReadStream } from "node:fs";

function calculateFileHash(filePath) {
  return new Promise((resolve, reject) => {
    const hash = createHash("sha256");

    const stream = createReadStream(filePath);

    stream.on("data", chunk => {
      hash.update(chunk);
    });

    stream.on("error", reject);

    stream.on("end", () => {
      resolve(hash.digest("hex"));
    });
  });
}
```

Usage:

```javascript
const hash = await calculateFileHash(
  "./private-uploads/document.pdf"
);

console.log(hash);
```

File hashes can help with:

* Detecting unexpected modifications.
* Verifying downloaded artifacts.
* Comparing stored file versions.
* Identifying duplicate content.

A hash alone does not establish authenticity. For authenticity, compare against a trusted expected hash or use an appropriate digital signature.

# 🗁 Malware Scanning

Uploaded documents and archives may contain malicious content.

A secure upload workflow can include malware scanning before files become available to other users.

Possible approaches:

* Antivirus scanning.
* Dedicated malware scanning services.
* Isolated document-processing environments.
* Content disarm and reconstruction for supported formats.
* File-format validation.
* Quarantine storage.

Files that fail validation or scanning should not be released into normal application workflows.

Scanning reduces risk but does not guarantee that every malicious file will be detected.

# 🗁 File Handling in Cloud Storage

Cloud object storage introduces additional security considerations.

Examples include Amazon S3, Google Cloud Storage, and Azure Blob Storage.

Important practices:

* Keep storage buckets private by default.
* Use least-privilege IAM permissions.
* Avoid public write access.
* Restrict object access through application authorization.
* Use short-lived signed URLs.
* Encrypt sensitive objects.
* Enable access logging where appropriate.
* Apply lifecycle and retention policies.
* Prevent unauthorized object overwrites.
* Validate object metadata and uploaded content.

Never embed long-lived storage credentials in frontend applications.

# 🗁 Secure File Handling Workflow

A complete secure file-processing workflow can be represented as follows:

```mermaid
flowchart TD
    A["Receive File"] --> B["Authenticate Request"]
    B --> C["Authorize Upload"]
    C --> D["Check Request and File Size"]
    D --> E["Validate Extension and MIME Type"]
    E --> F["Inspect File Signature"]
    F --> G["Parse and Validate File"]
    G --> H["Scan for Malicious Content"]
    H --> I["Generate Server-Side Filename"]
    I --> J["Store in Private Location"]
    J --> K["Save File Metadata"]
    K --> L["Make Available Through Authorized Access"]
```

# 🗁 Secure File Handling Best Practices

1. Never trust user-provided file paths or filenames.
2. Generate unpredictable server-side filenames.
3. Validate file extensions and inspect actual content.
4. Enforce file-size and upload-count limits.
5. Store uploads outside publicly accessible application directories.
6. Prevent path traversal and symbolic-link attacks.
7. Enforce authentication and authorization for file access.
8. Use restrictive filesystem permissions.
9. Avoid executing uploaded files.
10. Validate archive entries before extraction.
11. Protect temporary files and clean them up.
12. Use maintained libraries for file parsing and processing.
13. Apply malware scanning where appropriate.
14. Use safe download headers and content types.
15. Protect cloud storage through least-privilege access policies.
16. Monitor storage usage and suspicious upload activity.
17. Verify file integrity when required.
18. Keep file-processing dependencies updated.

# 🗁 Key Takeaways

* File handling introduces security risks at upload, storage, processing, and download stages.
* Path traversal can expose files outside intended directories.
* File extension and MIME type checks alone are insufficient.
* Server-generated filenames and private storage reduce filesystem risks.
* Archive extraction requires protection against ZIP Slip and resource exhaustion.
* File access must enforce authentication and authorization.
* Temporary files, symbolic links, and filesystem permissions require careful management.
* Malware scanning and integrity verification provide additional security controls.

Secure file handling protects application data and server infrastructure by ensuring that every file operation is validated, authorized, isolated, and performed within clearly defined boundaries.
