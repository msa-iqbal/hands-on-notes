# Path Traversal

Path Traversal, also known as **Directory Traversal**, is a security vulnerability that occurs when an application allows user-controlled input to influence file-system paths without properly validating or restricting the resulting location.

An attacker may manipulate a filename or path parameter to access files outside the intended directory. Depending on application permissions, this can expose configuration files, credentials, source code, application data, or other sensitive resources.

Path traversal can affect:

* File download endpoints
* File upload and storage systems
* Image and document processing services
* Static file servers
* Archive extraction functionality
* Template and configuration loaders
* APIs that accept file paths

The fundamental security requirement is that user-controlled input must never allow file operations outside an explicitly authorized storage boundary.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What path traversal is and how it occurs.
* How relative and absolute paths affect file-system access.
* How path normalization and encoding influence validation.
* How to securely resolve paths in Node.js.
* How symlinks and race conditions complicate path validation.
* How to protect file downloads, uploads, and archive extraction.
* How to test applications for path traversal vulnerabilities.

# 🗁 Understanding Path Traversal

### 🖆 How Path Traversal Works

Applications frequently construct file-system paths using user-provided values.

Consider an endpoint that downloads a document:

```javascript
app.get("/download", async (req, res) => {
  const filename = req.query.file;
  const filePath = `/app/storage/${filename}`;

  res.download(filePath);
});
```

The application intends to serve files from:

```text
/app/storage/
```

However, it does not verify whether the resulting path remains inside that directory.

A manipulated input containing parent-directory references may cause the application to resolve a path outside the intended storage location.

The problem is not the presence of a particular character. The underlying vulnerability is the application's failure to enforce a file-system access boundary.

### 🖆 Directory Structure Example

Assume an application has the following directory structure:

```text
app/
├── src/
│   ├── server.js
│   └── config/
│       └── database.json
├── storage/
│   ├── reports/
│   │   └── report.pdf
│   └── images/
│       └── logo.png
└── package.json
```

The application should only allow users to access files inside:

```text
app/storage/
```

A vulnerable implementation may accidentally allow access to files elsewhere in the application directory.

### 🖆 Relative Path Components

Common path components include:

| Component | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `/` | Root directory on POSIX systems |
| `\` | Path separator on Windows |
| `./file.txt` | File relative to the current directory |
| `../file.txt` | File in the parent directory |

Applications must account for the path semantics of the operating system on which they run.

# 🗁 Path Traversal Variants

### 🖆 Relative Path Traversal

Relative path traversal occurs when an attacker manipulates a relative path so that it resolves outside the intended directory.

The `..` component represents the parent directory.

For example, this path:

```text
storage/reports/2026/report.pdf
```

may be resolved relative to an application directory.

If untrusted input can introduce parent-directory components, the final location may escape the intended storage directory.

**Security principle:** Validate the final resolved path rather than attempting to detect a specific traversal string.

### 🖆 Absolute Path Injection

An absolute path identifies a location independently of the current working directory.

Examples include:

```text
/etc/application.conf
```

On Windows:

```text
C:\application\config.json
```

Some path-resolution functions allow an absolute user-provided path to override the intended base directory.

Therefore, applications should reject absolute user-controlled paths when they expect only a filename or relative identifier.

### 🖆 Encoded Path Traversal

Applications may receive URL-encoded path components.

For example, special characters can be represented using percent encoding.

Security problems occur when validation happens before decoding, but file-system access happens after decoding.

A secure implementation must establish a consistent decoding and normalization strategy.

Important considerations:

* Decode input only at the appropriate application boundary.
* Avoid repeated decoding.
* Validate the value that will actually be used.
* Reject malformed encodings.
* Do not assume that URL encoding makes a path safe.

### 🖆 Double Encoding

Double encoding occurs when an encoded value is encoded again.

Different application layers may decode the value independently, potentially producing different representations.

For example:

```text
Original value
    ↓
URL encoding
    ↓
Additional encoding
    ↓
Multiple decoding stages
    ↓
Unexpected path representation
```

**Defensive approach:** Ensure that decoding occurs exactly where intended and that validation is performed against the final canonical representation.

### 🖆 Platform-Specific Path Traversal

Different operating systems use different path conventions.

| Platform | Typical separator | Example |
|---|---|---|
| Linux | `/` | `/var/app/storage/file.txt` |
| macOS | `/` | `/Users/app/storage/file.txt` |
| Windows | `\` | `C:\app\storage\file.txt` |

Security checks that only recognize one separator may behave incorrectly on another platform.

Use the platform's path utilities instead of manually manipulating path strings.

# 🗁 Common Vulnerable Scenarios

### 🖆 File Download Endpoints

A file download API may accept a filename from a query parameter.

Vulnerable implementation:

```javascript
app.get("/download", (req, res) => {
  const filePath = path.join(
    process.cwd(),
    "storage",
    req.query.filename
  );

  res.download(filePath);
});
```

Although `path.join()` performs path joining and normalization, it does not enforce that the final path remains inside the intended directory.

**Remediation:** Resolve the final path and enforce directory containment before accessing the file.

### 🖆 File Upload Systems

Upload functionality can become vulnerable when user-controlled filenames determine storage locations.

Potential problems include:

* Writing files outside the upload directory.
* Overwriting existing application files.
* Creating unexpected directory structures.
* Exploiting inconsistent path normalization.
* Exposing uploaded files through unintended locations.

Generate server-controlled filenames and store uploads in a dedicated directory.

### 🖆 Archive Extraction

ZIP and other archive formats can contain file entries with paths.

An unsafe extraction process may trust those paths and write files outside the extraction directory.

This is commonly called **Zip Slip**.

Secure archive extraction must validate every entry before writing it.

### 🖆 Template and Configuration Loading

Applications sometimes load templates or configuration files based on user input.

If the input directly influences a file-system path, an attacker may access unintended files.

Use predefined identifiers mapped to known resources rather than accepting arbitrary file paths.

### 🖆 Static File Serving

Static file servers expose files from a configured directory.

A secure static file server must:

* Restrict access to its configured root.
* Normalize and validate requested paths.
* Avoid exposing sensitive files.
* Handle symlinks appropriately.
* Prevent access to application configuration and private storage.

# 🗁 Secure Path Handling in Node.js

### 🖆 The Node.js Path Module

Node.js provides the built-in `node:path` module for handling file-system paths.

```javascript
const path = require("node:path");
```

Important methods:

| Method | Purpose |
|---|---|
| `path.join()` | Joins path segments |
| `path.resolve()` | Resolves segments into an absolute path |
| `path.normalize()` | Normalizes path separators and segments |
| `path.relative()` | Calculates a relative path between locations |
| `path.isAbsolute()` | Determines whether a path is absolute |
| `path.basename()` | Extracts the final path component |
| `path.dirname()` | Extracts the directory component |
| `path.extname()` | Extracts the file extension |

These functions help manipulate paths correctly, but using them does not automatically make user-controlled paths safe.

### 🖆 Define a Trusted Storage Directory

Start with a fixed directory controlled by the application.

```javascript
const path = require("node:path");

const STORAGE_ROOT = path.resolve(
  process.cwd(),
  "storage"
);
```

The storage root should not be derived from untrusted request input.

It should also have appropriate operating-system permissions.

### 🖆 Resolve and Validate Path Containment

A secure path-validation function should verify that the resolved path is inside the intended directory.

```javascript
const path = require("node:path");

function resolveInsideDirectory(baseDirectory, userInput) {
  if (typeof userInput !== "string" || userInput.length === 0) {
    throw new Error("Invalid file path");
  }

  if (userInput.includes("\0")) {
    throw new Error("Invalid file path");
  }

  if (path.isAbsolute(userInput)) {
    throw new Error("Absolute paths are not allowed");
  }

  const basePath = path.resolve(baseDirectory);
  const resolvedPath = path.resolve(basePath, userInput);

  const relativePath = path.relative(
    basePath,
    resolvedPath
  );

  if (
    relativePath === "" ||
    relativePath === ".." ||
    relativePath.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relativePath)
  ) {
    throw new Error("Path is outside the allowed directory");
  }

  return resolvedPath;
}
```

Usage:

```javascript
const STORAGE_ROOT = path.resolve(
  process.cwd(),
  "storage"
);

const filePath = resolveInsideDirectory(
  STORAGE_ROOT,
  "reports/report.pdf"
);

console.log(filePath);
```

The containment check is based on the relative path from the trusted root to the resolved destination.

It avoids a common mistake:

```javascript
resolvedPath.startsWith(basePath);
```

A string-prefix check is insufficient because a sibling directory can share the same textual prefix as the intended directory.

For example:

```text
/app/storage
/app/storage-backup
```

The second path starts with the same characters as the first, but it is not inside the first directory.

**Important:** This function provides lexical path containment. It does not independently protect against symlinks, filesystem races, or every platform-specific filesystem behavior.

### 🖆 Secure Express File Download

A safer download endpoint can use a server-controlled storage root and a containment check.

```javascript
const express = require("express");
const path = require("node:path");
const fs = require("node:fs");

const app = express();

const STORAGE_ROOT = path.resolve(
  process.cwd(),
  "storage"
);

function resolveInsideDirectory(baseDirectory, filename) {
  if (
    typeof filename !== "string" ||
    filename.length === 0 ||
    filename.includes("\0") ||
    path.isAbsolute(filename)
  ) {
    throw new Error("Invalid filename");
  }

  const basePath = path.resolve(baseDirectory);
  const resolvedPath = path.resolve(basePath, filename);

  const relativePath = path.relative(
    basePath,
    resolvedPath
  );

  if (
    relativePath === "" ||
    relativePath === ".." ||
    relativePath.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relativePath)
  ) {
    throw new Error("Invalid file location");
  }

  return resolvedPath;
}

app.get("/download", (req, res) => {
  try {
    const filePath = resolveInsideDirectory(
      STORAGE_ROOT,
      req.query.filename
    );

    if (!fs.existsSync(filePath)) {
      return res.status(404).json({
        message: "File not found"
      });
    }

    const stats = fs.statSync(filePath);

    if (!stats.isFile()) {
      return res.status(400).json({
        message: "Invalid file"
      });
    }

    return res.download(filePath);
  } catch {
    return res.status(400).json({
      message: "Invalid file request"
    });
  }
});
```

This example demonstrates lexical containment and basic file checks. A production implementation should additionally consider:

* Authorization for the requested file.
* Symlink handling.
* Asynchronous file operations.
* File ownership and permissions.
* Consistent error handling.
* Audit logging.
* Race conditions between validation and file access.

Where possible, use an opaque file identifier and retrieve the corresponding storage location from trusted database metadata instead of accepting a path from the client.

### 🖆 Use Opaque File Identifiers

A stronger application design separates a public file identifier from its physical storage path.

For example, a database record might contain:

```json
{
  "id": "file_8f21a9",
  "ownerId": "user_104",
  "storageKey": "2026/reports/report-001.pdf",
  "originalName": "annual-report.pdf"
}
```

The client requests:

```text
GET /files/file_8f21a9
```

The server then:

1. Finds the file record.
2. Verifies the user's authorization.
3. Retrieves the trusted storage key.
4. Resolves the key against the configured storage root.
5. Performs the file operation.

This design prevents clients from choosing arbitrary file-system paths.

# 🗁 Symlinks and Filesystem Security

### 🖆 What Are Symbolic Links?

A symbolic link, or symlink, is a filesystem object that points to another file or directory.

Example:

```text
storage/
├── reports/
│   └── report.pdf
└── external -> /some/other/location
```

A path may appear to be inside the storage directory while resolving through a symlink to a location outside it.

This means lexical path validation alone cannot establish the actual filesystem destination.

### 🖆 Real Path Validation

Node.js provides `fs.realpath()` and `fs.realpathSync()` to resolve filesystem paths to their canonical locations.

Illustrative validation:

```javascript
const fs = require("node:fs/promises");
const path = require("node:path");

async function resolveExistingFileInside(baseDirectory, input) {
  const baseRealPath = await fs.realpath(baseDirectory);

  const candidatePath = resolveInsideDirectory(
    baseRealPath,
    input
  );

  const candidateRealPath = await fs.realpath(candidatePath);

  const relativePath = path.relative(
    baseRealPath,
    candidateRealPath
  );

  if (
    relativePath === "" ||
    relativePath === ".." ||
    relativePath.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relativePath)
  ) {
    throw new Error("File is outside the allowed directory");
  }

  return candidateRealPath;
}
```

This approach checks the canonical location of an existing file.

It is useful for detecting symlinks that resolve outside the permitted directory.

However, it does not eliminate time-of-check-to-time-of-use race conditions.

### 🖆 Time-of-Check-to-Time-of-Use

A TOCTOU vulnerability occurs when a program checks a resource and later uses it, while the resource can change between those operations.

For example:

```text
Validate path
     |
     v
Check filesystem location
     |
     v
Filesystem entry changes
     |
     v
Open file
```

If an attacker can modify the relevant filesystem entries, the path may resolve differently when the application eventually opens the file.

Mitigation strategies include:

* Restricting write access to storage directories.
* Preventing untrusted users from creating symlinks.
* Using operating-system APIs that support safe directory-relative operations.
* Keeping validation and file operations within a controlled filesystem boundary.
* Using isolated storage services for untrusted uploads.
* Avoiding attacker-controlled filesystem paths altogether.

On systems that support them, directory-relative file operations with no-follow semantics can provide stronger guarantees than a separate path check followed by an open operation.

# 🗁 Secure Archive Extraction

### 🖆 Understanding Zip Slip

Zip Slip is a path traversal vulnerability involving archive extraction.

An archive may contain entries whose names are interpreted as paths rather than simple filenames.

If an extraction program writes entries without checking their destinations, files may be written outside the extraction directory.

### 🖆 Safe Extraction Principles

Before extracting an archive:

1. Define a trusted extraction directory.
2. Inspect every archive entry.
3. Reject absolute paths.
4. Resolve each entry against the extraction root.
5. Verify destination containment.
6. Reject unexpected symlink entries.
7. Enforce file-count and decompressed-size limits.
8. Prevent overwriting sensitive files.
9. Apply restrictive filesystem permissions.
10. Extract into an isolated temporary directory when possible.

Conceptual validation:

```javascript
function resolveArchiveEntry(extractionRoot, entryName) {
  if (
    typeof entryName !== "string" ||
    entryName.length === 0 ||
    entryName.includes("\0") ||
    path.isAbsolute(entryName)
  ) {
    throw new Error("Invalid archive entry");
  }

  const destination = path.resolve(
    extractionRoot,
    entryName
  );

  const relativePath = path.relative(
    path.resolve(extractionRoot),
    destination
  );

  if (
    relativePath === "" ||
    relativePath === ".." ||
    relativePath.startsWith(`..${path.sep}`) ||
    path.isAbsolute(relativePath)
  ) {
    throw new Error("Archive entry escapes extraction directory");
  }

  return destination;
}
```

This is only a destination-path validation example. A production extractor must also handle archive metadata, symbolic links, hard links, platform-specific paths, duplicate entries, and filesystem race conditions.

Use maintained archive libraries with documented path traversal protections rather than implementing archive extraction from scratch.

# 🗁 Prevention Strategies

### 🖆 Use Server-Controlled Filenames

Avoid using client-provided filenames as physical storage paths.

Generate internal filenames:

```javascript
const crypto = require("node:crypto");

const storageFilename = `${crypto.randomUUID()}.pdf`;
```

Keep the original filename as metadata when it is needed for display or download headers.

### 🖆 Use Allowlisted File Identifiers

Prefer identifiers such as:

```text
GET /documents/12345
```

Instead of:

```text
GET /download?path=some/client/supplied/path
```

The server should resolve identifiers through trusted records and enforce ownership and authorization.

### 🖆 Validate File Extensions

If a feature supports only specific file types, use an allowlist.

```javascript
const path = require("node:path");

const allowedExtensions = new Set([
  ".pdf",
  ".png",
  ".jpg",
  ".jpeg"
]);

function validateExtension(filename) {
  const extension = path.extname(filename).toLowerCase();

  if (!allowedExtensions.has(extension)) {
    throw new Error("Unsupported file type");
  }
}
```

Extension validation is not a path traversal defense by itself. It should complement path containment and content validation.

### 🖆 Store Files Outside the Web Root

Keep private uploads and application data outside publicly served directories.

Example:

```text
application/
├── public/
│   ├── css/
│   └── images/
├── src/
├── private-storage/
│   ├── uploads/
│   └── reports/
└── package.json
```

Serve private files through authenticated application endpoints or a controlled storage service.

### 🖆 Apply Least Privilege

The application process should have only the filesystem permissions it requires.

For example:

* Read only the files needed for its operation.
* Write only to designated storage directories.
* Avoid running application services as root or administrator.
* Restrict access to configuration files and credentials.
* Separate public uploads from sensitive application data.

### 🖆 Normalize Before Validation

Path normalization should be part of a consistent path-handling strategy.

Do not attempt to solve traversal by checking only for strings such as:

```text
../
```

Such checks are fragile because paths can have different representations across platforms and application layers.

Use trusted path APIs, reject unexpected input forms, and verify the resolved destination.

### 🖆 Restrict Filesystem Access

Additional protections include:

* Dedicated storage volumes.
* Container filesystem restrictions.
* Read-only application directories.
* Filesystem permission boundaries.
* Separate services for file storage.
* Storage quotas and upload limits.
* Monitoring of unusual file access.

# 🗁 Testing for Path Traversal

### 🖆 Security Testing Checklist

Test file-handling features to verify that:

* Files inside the authorized directory can be accessed.
* Files outside the authorized directory cannot be accessed.
* Absolute paths are rejected when only relative identifiers are expected.
* Parent-directory references cannot escape the storage root.
* Encoded input is handled consistently.
* Repeated decoding does not bypass validation.
* Windows and POSIX path conventions are handled appropriately.
* Symlinks cannot expose external files.
* Archive entries cannot escape the extraction directory.
* Unauthorized users cannot access another user's files.
* Error messages do not disclose sensitive filesystem information.

### 🖆 Unit Testing Path Containment

Example using Node.js and Jest:

```javascript
const path = require("node:path");

describe("resolveInsideDirectory", () => {
  const root = path.resolve("/app/storage");

  test("allows a valid relative path", () => {
    const result = resolveInsideDirectory(
      root,
      "reports/report.pdf"
    );

    expect(result).toBe(
      path.join(root, "reports", "report.pdf")
    );
  });

  test("rejects absolute paths", () => {
    expect(() => {
      resolveInsideDirectory(root, "/etc/config.json");
    }).toThrow();
  });

  test("rejects parent-directory traversal", () => {
    expect(() => {
      resolveInsideDirectory(root, "../config.json");
    }).toThrow();
  });

  test("rejects paths that resolve to the root itself", () => {
    expect(() => {
      resolveInsideDirectory(root, ".");
    }).toThrow();
  });
});
```

These tests demonstrate lexical path containment. Add integration tests against a real temporary filesystem to cover symlinks, permissions, and actual file operations.

### 🖆 Logging and Monitoring

Log security-relevant file access events, including:

* User identity.
* Requested resource identifier.
* Authorization result.
* Operation type.
* Validation failure category.
* Timestamp.
* Request correlation ID.

Avoid logging sensitive file contents, secrets, or unnecessarily detailed absolute paths.

Repeated invalid file requests may indicate probing or an automated vulnerability scan.

# 🗁 Path Traversal Security Architecture

A secure file-access workflow should separate user input, authorization, path resolution, and filesystem operations.

```mermaid
flowchart TD
    A["Client File Request"] --> B["Validate Request Format"]
    B --> C{"Valid Identifier?"}
    C -->|No| D["Reject Request"]
    C -->|Yes| E["Retrieve File Metadata"]
    E --> F["Authorize User"]
    F --> G{"Authorized?"}
    G -->|No| H["Return Forbidden"]
    G -->|Yes| I["Resolve Trusted Storage Key"]
    I --> J["Validate Filesystem Boundary"]
    J --> K{"Path Is Contained?"}
    K -->|No| D
    K -->|Yes| L["Perform Safe File Operation"]
    L --> M["Return File"]
```

The application should never treat an untrusted client path as proof that a user is authorized to access a file.

# 🗁 Common Mistakes

### 🖆 Checking Only for Parent-Directory Strings

**Incorrect approach:**

```javascript
if (filename.includes("..")) {
  throw new Error("Invalid filename");
}
```

This is not a complete validation strategy. It may reject legitimate names while failing to account for different path representations.

**Better approach:** Resolve the path and verify containment against a trusted root.

### 🖆 Assuming `path.join()` Provides Security

`path.join()` joins and normalizes path segments. It does not enforce an authorization boundary.

**Better approach:** Validate the final resolved path and apply filesystem-level protections.

### 🖆 Using String Prefix Checks

**Incorrect approach:**

```javascript
if (!resolvedPath.startsWith(storageRoot)) {
  throw new Error("Invalid path");
}
```

Sibling directories may share the same string prefix.

**Better approach:** Use `path.relative()` and verify that the result does not escape the root.

### 🖆 Trusting File Extensions

A filename ending in `.pdf` does not prove that the file is a valid PDF or that its path is safe.

**Better approach:** Validate storage location independently from file type and content.

### 🖆 Ignoring Symlinks

A lexically contained path may resolve through a symlink to an external location.

**Better approach:** Control symlink creation, use canonical-path checks where appropriate, and prefer safe filesystem operations.

### 🖆 Forgetting Authorization

Preventing traversal does not prevent unauthorized access to files that legitimately exist inside the storage directory.

**Better approach:** Perform object-level authorization before serving or modifying a file.

# 🗁 Practical Exercises

### 🖆 Exercise: Secure a Download Endpoint

Create an Express endpoint that:

* Accepts a file identifier.
* Retrieves file metadata from a database or in-memory mapping.
* Verifies the requesting user's authorization.
* Resolves the trusted storage key.
* Checks path containment.
* Returns the requested file.
* Handles missing files and invalid requests.

### 🖆 Exercise: Test Path Normalization

Create unit tests for:

* Normal relative paths.
* Parent-directory references.
* Absolute paths.
* Empty paths.
* Null-byte input.
* Encoded input after the application's decoding stage.
* Platform-specific path separators.

### 🖆 Exercise: Secure Archive Extraction

Build a test suite that verifies:

* Valid archive entries are extracted.
* Entries outside the extraction directory are rejected.
* Symlink entries follow an explicit safe policy.
* Duplicate entries are handled safely.
* Decompressed size and file-count limits are enforced.

### 🖆 Exercise: Review a File Storage Design

Design a private document storage system with:

* Server-generated storage filenames.
* Database-backed file identifiers.
* User-level access control.
* Private storage outside the web root.
* Safe download functionality.
* Security event logging.

# 🗁 Key Takeaways

* Path traversal occurs when untrusted input can influence filesystem operations outside an authorized directory.
* Relative paths, absolute paths, encoding differences, and platform-specific separators must be handled consistently.
* `path.join()` and `path.resolve()` do not independently guarantee filesystem security.
* Use `path.relative()` to enforce lexical containment rather than relying on string-prefix checks.
* Symlinks and TOCTOU race conditions require additional filesystem protections.
* Archive extraction must validate every entry before writing files.
* Server-generated filenames and opaque file identifiers reduce exposure to user-controlled paths.
* Authorization, least privilege, and isolated storage are essential defense layers.
* Use maintained libraries for archive processing and filesystem operations.

**The central security principle:** Never allow a client to determine an unrestricted filesystem location. Resolve resources through trusted identifiers, enforce authorization, and keep every file operation within a controlled storage boundary.
