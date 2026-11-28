# File Downloads

File downloads allow clients to retrieve files stored by a backend application.

Common examples include:

* Downloading profile images and documents.
* Exporting reports and invoices.
* Retrieving PDF files.
* Downloading generated CSV or Excel files.
* Accessing attachments in messaging applications.
* Downloading backups and archived data.
* Retrieving files from cloud object storage.

A file download system must do more than return file contents. It should also handle authorization, content types, filenames, caching, large-file transfers, and storage access.

# 🗁 How File Downloads Work

A typical file download follows this process:

* The client requests a file using its identifier.
* The backend authenticates the user.
* The backend checks whether the user can access the file.
* The backend retrieves the file metadata.
* The backend locates the file in storage.
* The backend streams or redirects the file to the client.
* The client receives and saves the file.

General architecture:

```text
Client
  |
  | GET /api/files/:id/download
  v
Backend API
  |
  |-- Authentication
  |-- Authorization
  |-- File metadata lookup
  |
  v
Storage Service
  |
  |-- Local filesystem
  |-- Object storage
  |
  v
File Stream / Download URL
  |
  v
Client
```

The backend should verify access before returning file contents or generating a download URL.

# 🗁 Downloading Files with HTTP

A basic file download uses the HTTP `GET` method.

Example:

```http
GET /api/files/file_123/download
Authorization: Bearer <token>
```

A successful response may contain:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
Content-Length: 524288
```

The response body contains the actual file bytes.

Important response headers include:

| Header | Purpose |
| --- | --- |
| `Content-Type` | Describes the media type |
| `Content-Disposition` | Controls inline display or download behavior |
| `Content-Length` | Indicates the response size in bytes |
| `Content-Encoding` | Describes content encoding when applied |
| `Cache-Control` | Defines caching behavior |
| `ETag` | Identifies a particular representation |
| `Last-Modified` | Indicates the last modification time |
| `Accept-Ranges` | Indicates support for byte-range requests |

# 🗁 Content-Disposition

The `Content-Disposition` header controls how a browser handles returned content.

Two common values are:

**Inline**

```http
Content-Disposition: inline
```

The browser may display supported content directly, such as images or PDFs.

**Attachment**

```http
Content-Disposition: attachment; filename="report.pdf"
```

The browser is instructed to treat the response as a downloadable attachment.

For filenames containing non-ASCII characters, use the extended `filename*` parameter with UTF-8 encoding.

Example:

```http
Content-Disposition: attachment; filename="report.pdf"; filename*=UTF-8''monthly-report.pdf
```

When constructing this header, use a standards-compliant library or framework utility rather than inserting untrusted filenames directly.

# 🗁 File Downloads in Node.js

Node.js provides filesystem APIs for reading files.

The `fs` module supports both buffered file reads and streaming.

### 🖆 Reading an entire file

```javascript
import fs from "node:fs/promises";

const file = await fs.readFile(
  "./uploads/report.pdf"
);
```

This returns the complete file as a Buffer.

It is convenient for small files, but large files can consume significant memory.

### 🖆 Streaming a file

For larger files, use `createReadStream()`.

```javascript
import fs from "node:fs";

const stream = fs.createReadStream(
  "./uploads/report.pdf"
);
```

A readable stream produces file data incrementally instead of loading the entire file into memory.

This makes streaming suitable for large downloads.

# 🗁 File Downloads with Express

An Express application can use `res.download()` to send a file as an attachment.

```javascript
import express from "express";
import path from "node:path";

const app = express();

app.get("/api/download", (req, res, next) => {
  const filePath = path.resolve(
    "uploads/report.pdf"
  );

  res.download(
    filePath,
    "report.pdf",
    (error) => {
      if (error) {
        next(error);
      }
    }
  );
});

app.listen(3000);
```

`res.download()` sets the appropriate attachment response headers and sends the file.

Express also provides `res.sendFile()` for sending a file, with options that can control how it is served.

```javascript
res.sendFile(
  path.resolve("uploads/report.pdf")
);
```

The distinction:

| Method | Purpose |
|---|---|
| `res.download()` | Sends a file as an attachment |
| `res.sendFile()` | Sends a file for browser handling |

The browser may display supported content when using `res.sendFile()`.

# 🗁 Building a Secure Download Endpoint

A production download endpoint should retrieve files using a database identifier rather than accepting arbitrary filesystem paths from clients.

Example metadata:

```javascript
const file = {
  id: "file_123",
  ownerId: "user_456",
  originalName: "report.pdf",
  storageKey: "a8d2f4c9-report",
  mimeType: "application/pdf",
  size: 524288,
};
```

A simplified Express implementation:

```javascript
import express from "express";
import path from "node:path";
import fs from "node:fs";

const app = express();

app.get(
  "/api/files/:id/download",
  async (req, res, next) => {
    try {
      const file = await findFileById(req.params.id);

      if (!file) {
        return res.status(404).json({
          message: "File not found",
        });
      }

      if (file.ownerId !== req.user.id) {
        return res.status(403).json({
          message: "Access denied",
        });
      }

      const filePath = path.resolve(
        "uploads",
        file.storageKey
      );

      const stream = fs.createReadStream(filePath);

      stream.on("error", next);

      res.setHeader(
        "Content-Type",
        file.mimeType
      );

      res.setHeader(
        "Content-Disposition",
        "attachment; filename*=UTF-8''" +
          encodeURIComponent(file.originalName)
      );

      stream.pipe(res);
    } catch (error) {
      next(error);
    }
  }
);
```

This is an illustrative implementation. A production implementation should also handle missing storage objects, safe header construction, stream errors after response headers have been sent, and authorization policies for shared files.

The storage key must be generated and controlled by the backend. Never use a user-provided path to locate the physical file.

# 🗁 Authorization and Access Control

A file identifier should not be treated as proof of permission.

For example, knowing this URL:

```text
/api/files/file_123/download
```

does not mean the requesting user should be allowed to download the file.

A secure system checks ownership or another explicit access policy.

Common authorization models include:

**Owner-based access**

Only the file owner can download the file.

**Role-based access**

Users with specific roles can access certain files.

**Resource-based access**

Access depends on permissions associated with a resource, such as a project, organization, or conversation.

**Public access**

Files are intentionally accessible without authentication.

**Temporary access**

Users receive time-limited access through signed URLs.

For shared files, authorization should be checked against the sharing relationship rather than relying only on file ownership.

# 🗁 Downloading from Object Storage

Production applications often store files in object storage rather than on application servers.

Examples include:

* Amazon S3.
* Google Cloud Storage.
* Azure Blob Storage.
* Cloudflare R2.

A backend can retrieve an object and stream it to the client, or generate a temporary signed URL.

The architecture:

```text
Client
  |
  | Request download
  v
Backend
  |
  | Authenticate and authorize
  |
  | Generate signed URL
  v
Client
  |
  | Download directly
  v
Object Storage
```

Direct downloads reduce the bandwidth and processing load on application servers.

# 🗁 Presigned Download URLs

A presigned URL grants temporary access to a specific object in storage.

It generally includes:

* The target object.
* The permitted operation.
* An expiration time.
* A cryptographic signature.
* Optional restrictions supported by the storage provider.

Example using AWS SDK for JavaScript v3:

```bash
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

Generate a temporary download URL:

```javascript
import {
  S3Client,
  GetObjectCommand,
} from "@aws-sdk/client-s3";

import {
  getSignedUrl,
} from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({
  region: process.env.AWS_REGION,
});

async function createDownloadUrl(storageKey) {
  const command = new GetObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: storageKey,
    ResponseContentDisposition:
      'attachment; filename="report.pdf"',
  });

  return getSignedUrl(s3, command, {
    expiresIn: 300,
  });
}
```

The generated URL is valid for up to five minutes, subject to the underlying credentials and storage policies.

An API endpoint can authorize the request before generating the URL:

```javascript
app.get(
  "/api/files/:id/download-url",
  async (req, res, next) => {
    try {
      const file = await findFileById(req.params.id);

      if (!file) {
        return res.status(404).json({
          message: "File not found",
        });
      }

      if (file.ownerId !== req.user.id) {
        return res.status(403).json({
          message: "Access denied",
        });
      }

      const url = await createDownloadUrl(
        file.storageKey
      );

      return res.json({
        data: {
          downloadUrl: url,
          expiresIn: 300,
        },
      });
    } catch (error) {
      next(error);
    }
  }
);
```

Presigned URLs are bearer credentials: anyone possessing a valid URL may be able to use it within its permissions and expiration period.

Do not log them unnecessarily, expose them in public pages, or store them as permanent file references.

# 🗁 Streaming Large Files

Loading a large file into memory before sending it can cause memory pressure.

Consider this approach:

```javascript
const file = await fs.readFile(filePath);

res.send(file);
```

The entire file is loaded into memory before the response is sent.

For larger files, use a stream:

```javascript
import fs from "node:fs";

const stream = fs.createReadStream(filePath);

stream.pipe(res);
```

Streaming offers several advantages:

* Lower memory consumption.
* Incremental data transfer.
* Better handling of large files.
* More efficient use of Node.js streams.

For production code, use a pipeline that handles stream errors and response cleanup correctly.

```javascript
import fs from "node:fs";
import { pipeline } from "node:stream/promises";

const stream = fs.createReadStream(filePath);

await pipeline(stream, res);
```

The HTTP response must not already be completed or have incompatible headers set when the pipeline starts.

# 🗁 Range Requests and Resumable Downloads

HTTP range requests allow clients to request specific portions of a resource.

They are useful for:

* Resuming interrupted downloads.
* Downloading large files in sections.
* Seeking within audio and video files.
* Efficiently retrieving portions of a file.

A client may send:

```http
GET /api/files/video.mp4
Range: bytes=0-999999
```

The server may respond:

```http
HTTP/1.1 206 Partial Content
Accept-Ranges: bytes
Content-Range: bytes 0-999999/5000000
Content-Length: 1000000
```

The response contains only the requested byte range.

Important status codes:

| Status | Meaning |
| --- | --- |
| `200 OK` | Complete representation returned |
| `206 Partial Content` | Requested range returned |
| `416 Range Not Satisfiable` | Requested range cannot be served |

The `Accept-Ranges: bytes` header indicates that the server supports byte-range requests.

A server should also handle malformed, unsatisfiable, and multiple-range requests according to its supported range implementation.

For large downloads, object storage and reverse proxies can often handle range requests more efficiently than custom application code.

# 🗁 Downloading Files in the Frontend

The browser can download a file by navigating to a download endpoint.

```javascript
window.location.href =
  "/api/files/file_123/download";
```

For authenticated applications using cookie-based sessions, this is often a simple approach.

For bearer-token authentication, the application may need to fetch the file with an authorization header.

Example:

```javascript
const response = await fetch(
  "/api/files/file_123/download",
  {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  }
);

if (!response.ok) {
  throw new Error("Download failed");
}

const blob = await response.blob();

const url = URL.createObjectURL(blob);

const link = document.createElement("a");

link.href = url;
link.download = "report.pdf";

document.body.appendChild(link);

link.click();

link.remove();

URL.revokeObjectURL(url);
```

This approach creates a browser-managed object URL from the downloaded Blob.

For very large files, fetching the entire response as a Blob can consume substantial browser memory. Prefer browser navigation to an authorized endpoint or a direct signed URL when appropriate.

# 🗁 Caching Downloaded Files

Caching can improve download performance and reduce repeated storage requests.

HTTP provides several caching headers.

### 🖆 Cache-Control

Controls caching behavior.

Example:

```http
Cache-Control: private, max-age=3600
```

This allows private browser caching for one hour.

For highly sensitive content:

```http
Cache-Control: no-store
```

This instructs caches not to store the response.

### 🖆 ETag

An ETag identifies a particular representation of a resource.

Example:

```http
ETag: "a1b2c3d4"
```

A client can send:

```http
If-None-Match: "a1b2c3d4"
```

If the representation has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
```

No response body is needed for a `304` response.

### 🖆 Last-Modified

This header communicates when the resource was last modified.

```http
Last-Modified: Sun, 22 Nov 2026 08:00:00 GMT
```

A client may use `If-Modified-Since` to request a representation only if it has changed.

For private files, caching policies must account for the sensitivity of the content and the risk of exposing cached data to other users.

# 🗁 Download Security

File downloads introduce security concerns because they expose stored content to clients.

Important practices include:

**Authorization**

Verify access permissions for every download request.

**Path traversal protection**

Never accept arbitrary filesystem paths from users.

**Safe response headers**

Use server-controlled content types and safely construct filenames.

**Content sniffing protection**

Consider:

```http
X-Content-Type-Options: nosniff
```

This instructs browsers not to reinterpret the declared content type through MIME sniffing.

**Private storage**

Keep private files inaccessible through unrestricted public storage URLs.

**Temporary URLs**

Use short expiration periods and narrowly scoped permissions.

**Sensitive information**

Avoid exposing internal storage keys, filesystem locations, credentials, or unnecessary metadata.

**Audit logging**

For sensitive files, record relevant download events, including the user, file, timestamp, and outcome.

# 🗁 Error Handling

Download endpoints should provide consistent responses.

| HTTP status | Situation |
| --- | --- |
| `400 Bad Request` | Invalid download request |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | User cannot access the file |
| `404 Not Found` | File metadata or object does not exist |
| `416 Range Not Satisfiable` | Requested byte range is invalid |
| `429 Too Many Requests` | Download rate limit exceeded |
| `500 Internal Server Error` | Unexpected server failure |
| `503 Service Unavailable` | Storage service unavailable |

For missing files, decide whether to return `404` when the user is not authorized as well. Some applications deliberately use the same response for missing and inaccessible resources to reduce resource enumeration.

Once response headers or file bytes have been sent, the server may no longer be able to return a normal JSON error response. Handle streaming errors with that limitation in mind.

# 🗁 Performance Optimization

Large-scale download systems should optimize both application and storage infrastructure.

Useful techniques include:

* Stream large files instead of buffering them.
* Use object storage for persistent file delivery.
* Generate temporary signed URLs for direct downloads.
* Support HTTP range requests where appropriate.
* Use a CDN for frequently accessed public files.
* Apply appropriate cache-control policies.
* Avoid unnecessary database queries.
* Use efficient metadata indexes.
* Apply download rate limits when necessary.
* Monitor transfer failures and storage latency.

A CDN can serve cached content from geographically distributed edge locations, reducing latency and origin bandwidth usage.

Private content requires suitable CDN authorization controls, such as signed URLs or signed cookies.

# 🗁 Common File Download Problems

| Problem | Possible cause | Solution |
| --- | --- | --- |
| Browser displays a file instead of downloading it | Inline content disposition | Use attachment disposition |
| Download returns `404` | Missing metadata or storage object | Verify database and storage consistency |
| Download returns `403` | Authorization failure | Review ownership and access policies |
| Large downloads crash the application | Entire file loaded into memory | Use streaming |
| Filename is corrupted | Incorrect header encoding | Use UTF-8 extended filename handling |
| Downloads are slow | Application server handles all traffic | Consider object storage and CDN delivery |
| Interrupted downloads restart | No range request support | Implement byte-range support |
| Private files become accessible publicly | Incorrect storage permissions | Use private storage and authorized access |
| Browser refuses to interpret the file correctly | Incorrect MIME type | Set the correct content type |
| Download URL stops working | Signed URL expired | Generate a new authorized URL |

# 🗁 Best Practices

* Use file identifiers rather than client-provided filesystem paths.
* Authenticate and authorize every private download.
* Keep storage keys separate from original filenames.
* Use `Content-Disposition` appropriately.
* Set the correct `Content-Type`.
* Use streaming for large files.
* Support range requests when resumable downloads are needed.
* Use object storage for scalable file delivery.
* Generate short-lived signed URLs for controlled direct downloads.
* Apply appropriate caching policies.
* Protect sensitive files from public access.
* Handle storage failures and missing objects.
* Avoid exposing signed URLs in logs or public application data.
* Monitor download latency, failures, and bandwidth.
* Use a CDN when it provides a meaningful performance benefit.

# 🗁 Practical Exercises

* Create an Express endpoint that downloads a file by ID.
* Retrieve file metadata from a database.
* Implement owner-based download authorization.
* Set `Content-Type` and `Content-Disposition` headers.
* Stream large files from the local filesystem.
* Generate presigned download URLs using AWS SDK v3.
* Implement private and public file access policies.
* Add download audit logging.
* Test browser downloads with bearer-token authentication.
* Implement conditional requests using ETags.
* Explore HTTP range requests and resumable downloads.
* Design a scalable download architecture using object storage and a CDN.

# 🗁 Key Takeaways

* File downloads retrieve stored content through HTTP responses or storage URLs.
* `Content-Disposition` controls whether supported content is displayed inline or downloaded as an attachment.
* Express provides `res.download()` and `res.sendFile()` for file delivery.
* Node.js streams are preferable for large files.
* File identifiers must not replace authorization checks.
* Presigned URLs enable temporary direct access to private object storage.
* HTTP range requests support partial and resumable downloads.
* Caching and CDN delivery can improve performance.
* Secure downloads require access control, safe headers, and private storage policies.

# 🗁 Further Reading

* MDN — Content-Disposition: <https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition>
* MDN — Range Requests: <https://developer.mozilla.org/en-US/docs/Web/HTTP/Range_requests>
* MDN — HTTP Caching: <https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching>
* Express — Response API: <https://expressjs.com/en/4x/api.html#res.download>
* Node.js — File System: <https://nodejs.org/api/fs.html>
* Node.js — Streams: <https://nodejs.org/api/stream.html>
* AWS — Downloading Objects from Amazon S3: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/download-objects.html>
