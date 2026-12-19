# File Upload Security

File upload security focuses on protecting applications that allow users to upload files.

File uploads are a common feature in modern web applications. Users may upload profile pictures, documents, spreadsheets, videos, archives, and other resources.

However, accepting files from untrusted users introduces several security risks.

An uploaded file may contain malicious content, exploit vulnerable file-processing software, consume excessive resources, or be stored in a location where it can execute as server-side code.

Secure file upload handling requires multiple layers of validation, storage isolation, access control, and resource management.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common file upload vulnerabilities.
* Validate file extensions and MIME types.
* Inspect file signatures and content.
* Prevent path traversal and filename attacks.
* Store uploaded files securely.
* Prevent executable file uploads.
* Protect against malicious documents and archives.
* Implement secure uploads in Node.js and Express.
* Apply file size and resource limits.
* Test file upload security.

# 🗁 Understanding File Upload Risks

A basic file upload workflow usually involves:

1. A user selects a file.
2. The browser sends the file to the application.
3. The backend receives the uploaded content.
4. The application validates the file.
5. The file is stored.
6. The application makes the file available when authorized.

A vulnerability can occur when the application trusts the uploaded file without sufficient validation.

### 🖆 Normal File Upload Flow

```mermaid
flowchart TD
    A["User Selects File"] --> B["Browser Sends Upload"]
    B --> C["Backend Receives File"]
    C --> D["Validate File"]
    D --> E{"Valid?"}
    E -->|Yes| F["Store File Safely"]
    E -->|No| G["Reject Upload"]
    F --> H["Return Upload Result"]
```

### 🖆 Vulnerable File Upload Flow

```mermaid
flowchart TD
    A["User Selects Untrusted File"] --> B["Backend Receives File"]
    B --> C["Insufficient Validation"]
    C --> D["Store in Public or Executable Location"]
    D --> E["File Becomes Accessible"]
    E --> F["Potential Security Impact"]
```

# 🗁 Common File Upload Vulnerabilities

### 🖆 Unrestricted File Upload

An application accepts arbitrary file types without enforcing an appropriate file policy.

An attacker may upload:

* Executable files.
* Server-side scripts.
* Malicious HTML documents.
* Unexpected archive formats.
* Files designed to exploit document processors.

The impact depends on where files are stored and how the application processes or serves them.

### 🖆 Malicious File Execution

If an uploaded file is stored in a directory where the web server executes scripts, an attacker may be able to execute uploaded code.

This risk is especially serious when the upload directory shares the application's executable document root.

### 🖆 Stored Cross-Site Scripting Through Uploads

An uploaded HTML or SVG file may contain active content.

If the application serves that content from a trusted application origin, it may create a stored XSS risk.

The danger depends on the content type, browser handling, response headers, and origin isolation.

### 🖆 Path Traversal

An attacker may manipulate a filename or file path to attempt to write outside the intended upload directory.

The application must never trust user-supplied path information.

### 🖆 Denial of Service

Large files or excessive uploads can consume:

* Disk space.
* Memory.
* CPU resources.
* Network bandwidth.
* Image-processing capacity.
* Archive extraction resources.

### 🖆 Malicious Document Processing

PDFs, images, office documents, and archives may exploit vulnerabilities in file-processing libraries.

Even when the uploaded file is not executable by the web server, processing it can introduce security risks.

### 🖆 Archive Extraction Attacks

An archive may contain entries that attempt to write files outside the intended extraction directory.

Archives can also contain extremely large expanded data relative to their compressed size.

### 🖆 Metadata and Privacy Exposure

Uploaded documents and images may contain:

* GPS coordinates.
* Author names.
* Device information.
* Internal document paths.
* Embedded comments.
* Revision history.

Applications may need to remove sensitive metadata before public distribution.

# 🗁 File Extension Validation

File extensions indicate the expected file format, but they are not reliable proof of file content.

For example:

```text
profile.jpg
profile.png
profile.pdf
profile.exe
```

An attacker can rename a file without changing its actual content.

Therefore, extension validation should be one layer of a broader validation strategy.

### 🖆 Use an Extension Allowlist

Define exactly which file types the application needs.

Example:

```javascript
const allowedExtensions = new Set([
  ".jpg",
  ".jpeg",
  ".png",
  ".webp",
  ".pdf"
]);
```

Reject unsupported extensions.

Avoid maintaining a blocklist of dangerous extensions because new and unexpected file types may be overlooked.

### 🖆 Normalize Extensions

File extensions should be handled consistently.

Consider:

* Uppercase and lowercase extensions.
* Multiple extensions.
* Leading and trailing whitespace.
* Unexpected Unicode characters.
* Filenames with multiple dots.

Use a well-maintained path utility to extract the extension and apply a strict allowlist.

Do not use the supplied filename as the storage path.

# 🗁 MIME Type Validation

MIME types describe the intended media type of a resource.

An HTTP upload request commonly includes a `Content-Type` value for each file.

Examples:

| MIME Type | Typical Format |
|---|---|
| `image/jpeg` | JPEG image |
| `image/png` | PNG image |
| `image/webp` | WebP image |
| `application/pdf` | PDF document |
| `text/plain` | Plain text |
| `application/zip` | ZIP archive |

### 🖆 Why MIME Type Validation Is Not Enough

The MIME type is supplied by the client and can be manipulated.

For example, a client may claim that an executable file is an image.

Therefore:

* Do not trust the browser-provided MIME type.
* Compare it against the allowed file policy.
* Inspect the actual file content.
* Use file signature detection where appropriate.
* Use format-specific parsers for complex formats.

# 🗁 File Signature Validation

A file signature, also called a magic number, is a sequence of bytes commonly associated with a file format.

Examples include:

| Format | Common Signature |
|---|---|
| JPEG | `FF D8 FF` |
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| PDF | `%PDF-` |
| ZIP | `50 4B 03 04` |

A file signature provides stronger evidence about a file's format than its filename or declared MIME type.

However, signatures alone do not prove that a file is safe.

A malicious file may contain a valid signature, and some formats support complex structures or embedded content.

### 🖆 Validation Strategy

Use multiple independent checks:

1. Validate the extension.
2. Inspect the declared MIME type.
3. Detect the file signature.
4. Parse the file using a suitable library.
5. Apply format-specific security rules.
6. Scan files when appropriate.

# 🗁 File Validation in Node.js

The `file-type` package can detect file formats by inspecting file signatures.

### 🖆 Install Dependencies

```bash
npm install express multer file-type
```

### 🖆 Example: Detect File Type

```javascript
import { fileTypeFromBuffer } from "file-type";

async function validateImage(buffer) {
  const detected = await fileTypeFromBuffer(buffer);

  const allowedTypes = new Set([
    "image/jpeg",
    "image/png",
    "image/webp"
  ]);

  if (!detected || !allowedTypes.has(detected.mime)) {
    throw new Error("Unsupported image format");
  }

  return detected;
}
```

This example validates the detected format against an allowlist.

It does not establish that the image is harmless. For images, decode and re-encode using a maintained image-processing library when appropriate.

# 🗁 Secure Filename Handling

User-supplied filenames should never be treated as trusted filesystem paths.

An attacker may supply filenames containing:

* Path separators.
* Relative path components.
* Control characters.
* Unexpected Unicode.
* Very long names.
* Special filesystem characters.

### 🖆 Use Generated Filenames

A safer approach is to generate a unique storage identifier on the server.

Example:

```javascript
import { randomUUID } from "node:crypto";

function generateStorageName(extension) {
  return `${randomUUID()}${extension}`;
}
```

The original filename can be stored separately as display metadata after appropriate validation.

### 🖆 Separate Storage Identity from Display Name

Example database record:

```json
{
  "id": "file-123",
  "storageName": "c9b7c5e1-9a4f-4e3d-aad8-8c6f9c5f6b12.png",
  "originalName": "profile-picture.png",
  "mimeType": "image/png",
  "size": 245760
}
```

The storage name is generated by the application.

The original name is metadata and should not be used to construct filesystem paths.

# 🗁 Secure File Storage

File storage location is a critical security decision.

### 🖆 Avoid Executable Web Directories

Do not store untrusted uploads inside directories where the web server may execute scripts.

For example, avoid storing uploaded files alongside:

* Express application source code.
* PHP scripts.
* Server-side templates.
* Application configuration.
* Executable web content.

### 🖆 Store Files Outside the Web Root

A safer architecture stores files in a dedicated directory or object storage service that is not directly executable by the web server.

Example:

```text
application/
├── src/
├── config/
├── public/
└── storage/
    └── uploads/
```

The `storage/uploads/` directory should not be exposed as an executable application directory.

### 🖆 Object Storage

Cloud object storage can provide useful isolation.

Examples include:

* Amazon S3.
* Google Cloud Storage.
* Azure Blob Storage.
* S3-compatible object storage.

Apply:

* Private bucket policies by default.
* Least-privilege access.
* Restricted upload permissions.
* Encryption at rest where required.
* Object size limits.
* Lifecycle policies.
* Access logging.
* Controlled download URLs.

### 🖆 Access Through an Application Endpoint

Instead of exposing storage paths directly, the application can authorize access before returning a file.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant D as Database
    participant S as Private Storage

    U->>A: Request file ID
    A->>D: Check ownership and permissions
    D-->>A: Authorization result
    alt Authorized
        A->>S: Retrieve stored file
        S-->>A: Return file data
        A-->>U: Send file response
    else Unauthorized
        A-->>U: Return access denied
    end
```

This allows the application to enforce ownership and permission checks.

# 🗁 File Upload Size Limits

File size restrictions protect application resources.

Set limits at multiple layers:

* Reverse proxy.
* Web server.
* Application middleware.
* Storage service.
* File-processing worker.

### 🖆 Express and Multer

Multer supports file upload limits.

Example:

```javascript
import multer from "multer";

const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1,
    fields: 10,
    parts: 12
  }
});
```

This example limits an individual uploaded file to 5 MB.

Memory storage keeps the uploaded file in application memory, so it is appropriate only for suitably small uploads and controlled workloads.

For larger files, use disk-backed temporary storage or streaming approaches with strict resource limits.

### 🖆 Additional Resource Limits

Consider limiting:

* Total request size.
* Number of files per request.
* Number of upload requests per user.
* Concurrent uploads.
* Image dimensions.
* Archive entry count.
* Archive expanded size.
* Processing time.
* Temporary storage usage.

# 🗁 Secure File Upload with Express and Multer

The following example demonstrates a basic controlled image upload endpoint.

It uses:

* Authentication middleware.
* Upload size limits.
* An extension allowlist.
* File signature detection.
* Server-generated filenames.
* Storage outside the public web root.

For production systems, add format-specific decoding and re-encoding, malware scanning where appropriate, rate limiting, authorization, and cleanup of rejected temporary files.

### 🖆 Install Dependencies

```bash
npm install express multer file-type
```

### 🖆 Project Structure

```text
src/
├── middleware/
│   └── upload.js
├── routes/
│   └── uploads.js
└── server.js

storage/
└── uploads/
```

### 🖆 Upload Middleware

```javascript
import multer from "multer";

const allowedExtensions = new Set([
  ".jpg",
  ".jpeg",
  ".png",
  ".webp"
]);

const storage = multer.diskStorage({
  destination: "storage/uploads",

  filename: (req, file, callback) => {
    const extension = file.originalname
      .slice(file.originalname.lastIndexOf("."))
      .toLowerCase();

    callback(null, `${crypto.randomUUID()}${extension}`);
  }
});

export const upload = multer({
  storage,
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1
  },

  fileFilter: (req, file, callback) => {
    const extension = file.originalname
      .slice(file.originalname.lastIndexOf("."))
      .toLowerCase();

    if (!allowedExtensions.has(extension)) {
      return callback(new Error("Unsupported file extension"));
    }

    callback(null, true);
  }
});
```

The filename callback above illustrates server-generated naming. In a complete implementation, import `randomUUID` from `node:crypto` and ensure the upload directory exists with appropriate filesystem permissions.

### 🖆 Upload Route

```javascript
import express from "express";
import { readFile, unlink } from "node:fs/promises";
import { fileTypeFromBuffer } from "file-type";
import { upload } from "../middleware/upload.js";

const router = express.Router();

const allowedMimeTypes = new Set([
  "image/jpeg",
  "image/png",
  "image/webp"
]);

router.post(
  "/",
  requireAuthentication,
  upload.single("image"),
  async (req, res, next) => {
    if (!req.file) {
      return res.status(400).json({
        message: "No file uploaded"
      });
    }

    try {
      const buffer = await readFile(req.file.path);
      const detected = await fileTypeFromBuffer(buffer);

      if (!detected || !allowedMimeTypes.has(detected.mime)) {
        await unlink(req.file.path);

        return res.status(400).json({
          message: "Invalid image content"
        });
      }

      return res.status(201).json({
        message: "Upload accepted",
        file: {
          id: req.file.filename,
          size: req.file.size,
          mimeType: detected.mime
        }
      });
    } catch (error) {
      await unlink(req.file.path).catch(() => {});
      next(error);
    }
  }
);

export default router;
```

`requireAuthentication` represents application-specific authentication middleware.

The example demonstrates layered validation, but a production implementation should also:

* Use a maintained image decoder.
* Re-encode accepted images.
* Avoid reading large files entirely into memory.
* Persist upload metadata.
* Enforce per-user authorization and quotas.
* Scan files when required by the threat model.
* Handle upload failures and temporary file cleanup.
* Use a dedicated storage abstraction.

# 🗁 Image Upload Security

Images are among the most common uploaded resources.

However, image files may contain:

* Malformed image structures.
* Embedded metadata.
* Unexpected dimensions.
* Excessive processing complexity.
* Content that exploits vulnerable image libraries.

### 🖆 Decode and Re-encode

For applications that accept user images, consider:

1. Detect the file format.
2. Decode using a maintained image library.
3. Enforce width and height limits.
4. Re-encode into an approved format.
5. Remove unnecessary metadata.
6. Store the newly generated image.

This reduces the risk of serving unexpected original content and can remove embedded metadata.

### 🖆 Image Dimension Limits

A compressed image may expand into a very large bitmap.

Limit:

* Width.
* Height.
* Total pixel count.
* Processing time.
* Memory consumption.

# 🗁 PDF and Document Upload Security

PDF and office documents can contain complex structures and active content.

Depending on the format and viewer, documents may contain:

* Embedded files.
* External references.
* Scripts or macros.
* Forms.
* Rich media.
* Metadata.
* Links to external resources.

### 🖆 Document Security Controls

* Restrict accepted document formats.
* Validate file signatures.
* Use maintained parsing libraries.
* Keep document-processing software updated.
* Process documents in isolated workers.
* Apply CPU and memory limits.
* Scan files when appropriate.
* Avoid automatically opening or executing uploaded content.
* Consider content disarm and reconstruction for high-risk environments.

### 🖆 Content Disarm and Reconstruction

Content Disarm and Reconstruction (CDR) attempts to produce a safer version of a document by removing or reconstructing potentially dangerous features.

It can be useful for document-heavy environments, but it does not eliminate every risk.

# 🗁 Archive Upload Security

ZIP and other archive formats introduce additional risks.

### 🖆 Archive Extraction Risks

Potential issues include:

* Path traversal during extraction.
* Excessive expanded size.
* Excessive archive entry counts.
* Nested archives.
* Malformed archive structures.
* Symbolic links.
* Resource exhaustion.

### 🖆 Zip Slip

Zip Slip is a path traversal vulnerability involving archive extraction.

An archive entry may contain a path that attempts to escape the intended extraction directory.

A vulnerable extraction process may write files outside the designated location.

### 🖆 Safe Archive Extraction

* Resolve every extracted path against a fixed extraction directory.
* Verify that the resolved destination remains inside that directory.
* Reject absolute paths and unexpected path components.
* Apply file-count and expanded-size limits.
* Handle symbolic links carefully.
* Limit nested archive processing.
* Extract inside an isolated environment.

Do not assume that a compressed archive's reported size represents its final expanded size.

# 🗁 Secure File Download

Upload security also includes how stored files are served to users.

### 🖆 Content-Type

Set the correct response content type based on the validated stored format.

Do not blindly trust an uploaded `Content-Type` value.

### 🖆 Content-Disposition

For files that should be downloaded rather than displayed inline, use:

```http
Content-Disposition: attachment; filename="document.pdf"
```

This instructs browsers to treat the response as a downloadable attachment.

### 🖆 X-Content-Type-Options

Use:

```http
X-Content-Type-Options: nosniff
```

This helps prevent browsers from interpreting a response as a different content type through MIME sniffing.

### 🖆 Separate Origin for User Content

For applications that serve user-controlled content, consider hosting those files on a separate origin that does not share application authentication cookies or sensitive privileges.

This provides an additional isolation boundary.

# 🗁 Malware Scanning

Malware scanning can provide another layer of protection for uploaded files.

A scanning workflow may include:

1. Receive the uploaded file.
2. Store it in a restricted quarantine area.
3. Calculate a cryptographic hash.
4. Scan the file.
5. Apply the scan result.
6. Promote approved files to normal storage.
7. Reject or isolate suspicious files.

### 🖆 Quarantine Workflow

```mermaid
flowchart TD
    A["Receive Upload"] --> B["Temporary Quarantine Storage"]
    B --> C["Validate File Format"]
    C --> D["Malware Scanning"]
    D --> E{"Approved?"}
    E -->|Yes| F["Move to Approved Storage"]
    E -->|No| G["Reject or Isolate"]
    F --> H["Make Available to Authorized Users"]
```

Scanning is not a guarantee that a file is safe.

Use it alongside file validation, storage isolation, access controls, and secure processing.

# 🗁 Upload Rate Limiting

An application should control how frequently users can upload files.

Without appropriate limits, attackers may consume storage, processing capacity, and network resources.

Useful controls include:

* Per-user upload limits.
* Per-IP request limits.
* Daily storage quotas.
* Concurrent upload restrictions.
* File-count restrictions.
* Temporary upload expiration.
* Monitoring for abnormal upload activity.

Apply limits at the application and infrastructure levels.

# 🗁 Secure File Upload Architecture

A production upload system should separate receiving, validating, scanning, storing, and serving files.

```mermaid
flowchart TD
    A["Authenticated User"] --> B["Upload API"]
    B --> C["Request and Size Validation"]
    C --> D["Temporary Quarantine Storage"]
    D --> E["Extension and MIME Validation"]
    E --> F["Signature and Content Validation"]
    F --> G["Malware Scanning"]
    G --> H{"Approved?"}
    H -->|Yes| I["Private Permanent Storage"]
    H -->|No| J["Reject or Isolate"]
    I --> K["Save Metadata"]
    K --> L["Authorized Download Endpoint"]
    L --> M["User"]
```

The application should not expose a file to other users before the required validation and approval steps have completed.

# 🗁 File Upload Security Testing

Test upload behavior using an authorized test environment.

### 🖆 Validation Testing

Verify that the application:

* Rejects unsupported extensions.
* Rejects mismatched file content.
* Rejects invalid file signatures.
* Handles unusual filenames safely.
* Rejects oversized files.
* Handles empty files.
* Rejects malformed multipart requests.

### 🖆 Storage Testing

Verify that:

* Files are stored outside executable directories.
* Storage names are generated by the server.
* User filenames cannot control storage paths.
* Unauthorized users cannot access private files.
* Rejected files are cleaned up.
* Temporary files expire.

### 🖆 Processing Testing

Verify that:

* Image dimensions are limited.
* Document processors run with restricted permissions.
* Archive extraction prevents path traversal.
* Processing time and memory are bounded.
* Malware scanning failures do not accidentally approve files.

### 🖆 Security Testing Tools

| Tool | Purpose |
|---|---|
| OWASP ZAP | Web application upload testing |
| Burp Suite | Multipart request inspection |
| ClamAV | Malware scanning |
| Semgrep | Static source-code analysis |
| CodeQL | Security-focused code analysis |
| ImageMagick | Image processing and validation |
| Sharp | Image decoding and transformation in Node.js |

# 🗁 Common File Upload Security Mistakes

### 🖆 Trusting the File Extension

An attacker can rename a file without changing its content.

Validate actual file content.

### 🖆 Trusting the Client MIME Type

The client controls the MIME type in the upload request.

Inspect file signatures and parse the content.

### 🖆 Using the Original Filename

An untrusted filename can introduce path traversal, collisions, and unexpected filesystem behavior.

Generate storage names on the server.

### 🖆 Storing Files in the Public Web Root

This may expose files directly and can create execution risks.

Use isolated storage outside executable application directories.

### 🖆 Allowing Unlimited File Sizes

Large files can exhaust memory, disk space, and processing capacity.

Apply limits across the upload pipeline.

### 🖆 Serving Active Content from the Application Origin

Uploaded HTML or SVG content may execute in a trusted origin context.

Use appropriate response headers and separate-origin isolation where necessary.

### 🖆 Extracting Archives Without Validation

Unsafe extraction can write files outside the intended directory.

Validate every destination path and enforce extraction limits.

### 🖆 Treating Malware Scanning as Complete Protection

Scanning tools cannot guarantee that every malicious file will be detected.

Maintain multiple independent security controls.

# 🗁 File Upload Security Checklist

* [ ] Define a strict file extension allowlist.
* [ ] Validate declared MIME types.
* [ ] Detect file signatures.
* [ ] Parse or decode accepted file formats.
* [ ] Generate server-side storage filenames.
* [ ] Never trust user-supplied filesystem paths.
* [ ] Store uploads outside executable web directories.
* [ ] Use private storage by default.
* [ ] Apply file size and request limits.
* [ ] Limit upload frequency and storage quotas.
* [ ] Validate archive extraction paths.
* [ ] Isolate document-processing workloads.
* [ ] Scan files when appropriate.
* [ ] Re-encode user-uploaded images where practical.
* [ ] Remove unnecessary metadata.
* [ ] Set safe download response headers.
* [ ] Enforce authorization before file access.
* [ ] Clean up rejected and temporary files.
* [ ] Monitor upload activity.
* [ ] Keep file-processing libraries updated.

# 🗁 Practical Exercises

### 🖆 Exercise: Build an Image Upload API

Create an Express.js API that accepts profile images.

Requirements:

* Authenticate users.
* Accept JPEG, PNG, and WebP.
* Enforce a 5 MB file size limit.
* Validate file signatures.
* Generate unique filenames.
* Store files outside the public directory.
* Re-encode accepted images.
* Save upload metadata.

### 🖆 Exercise: Build a Private Document Upload System

Create an API that allows users to upload PDF documents.

Requirements:

* Validate file signatures.
* Apply file size limits.
* Store documents privately.
* Associate files with user accounts.
* Verify authorization before downloads.
* Set appropriate response headers.

### 🖆 Exercise: Secure Archive Extraction

Create a service that extracts approved ZIP archives.

Requirements:

* Reject absolute paths.
* Prevent path traversal.
* Enforce file-count limits.
* Enforce expanded-size limits.
* Handle nested archives safely.
* Run extraction in an isolated directory.

### 🖆 Exercise: Implement Quarantine and Scanning

Create an upload pipeline that uses a quarantine directory.

Requirements:

* Receive files into quarantine.
* Validate file content.
* Scan using an available malware scanner.
* Promote approved files.
* Reject suspicious files.
* Log validation and scanning results.

# 🗁 Key Takeaways

* File uploads introduce risks involving execution, storage, processing, and resource exhaustion.
* File extensions and client-provided MIME types are not trustworthy security boundaries.
* Validate actual file content using signatures and suitable parsers.
* Generate filenames on the server.
* Store untrusted files outside executable web directories.
* Apply strict file size, request, and processing limits.
* Treat archives and complex documents as untrusted input.
* Use private storage and enforce authorization on downloads.
* Consider image re-encoding, malware scanning, and document sanitization.
* Combine application-level validation with infrastructure isolation.

# 🗁 Further Reading

* [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
* [OWASP Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)
* [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
* [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [Multer Documentation](https://github.com/expressjs/multer)
* [file-type Documentation](https://github.com/sindresorhus/file-type)
* [Sharp Documentation](https://sharp.pixelplumbing.com/)
* [ClamAV Documentation](https://docs.clamav.net/)
