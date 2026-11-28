# Express.js File Responses

File responses allow an Express.js application to send files from the server to a client through HTTP.

They are commonly used for:

* Downloading documents.
* Serving images and videos.
* Delivering PDF reports.
* Exporting CSV and Excel files.
* Providing invoices and receipts.
* Serving static resources.
* Streaming large files.

Express provides several methods for working with files, including `res.sendFile()` and `res.download()`.

Understanding these methods helps build applications that handle file delivery efficiently and securely.

# 🗁 Understanding File Responses

A file response is an HTTP response whose body contains file content.

For example, when a client requests a PDF document, Express can locate the file and send its contents to the browser.

```text
Client
  |
  | GET /documents/report
  v
Express Server
  |
  v
Locate File
  |
  v
Read File
  |
  v
Set Response Headers
  |
  v
Send File Content
  |
  v
Client Receives File
```

The browser decides whether to display the file or download it based on factors such as its content type, response headers, and browser capabilities.

# 🗁 Serving a File with res.sendFile()

The `res.sendFile()` method sends a file to the client.

It accepts an absolute file path or a relative path when a suitable `root` option is provided.

**Basic example**

```javascript
app.get("/document", (req, res) => {
  res.sendFile("/absolute/path/to/report.pdf");
});
```

The file is sent as the HTTP response body.

**Using the root option**

```javascript
app.get("/document", (req, res) => {
  res.sendFile("report.pdf", {
    root: "./public/documents",
  });
});
```

The `root` option allows Express to resolve the relative path within a specified directory.

This is useful when serving files from a controlled directory.

# 🗁 Using path.resolve()

In Node.js applications, `path.resolve()` is useful for constructing absolute file paths.

```javascript
import express from "express";
import path from "node:path";

const app = express();

const documentsDirectory = path.resolve(
  "storage/documents"
);

app.get("/documents/report", (req, res, next) => {
  res.sendFile(
    "report.pdf",
    {
      root: documentsDirectory,
    },
    (error) => {
      if (error) {
        next(error);
      }
    }
  );
});
```

Using a known directory makes file access easier to control.

# 🗁 Downloading Files with res.download()

The `res.download()` method sends a file as an attachment.

Browsers generally interpret this as a download rather than displaying the file inline.

```javascript
app.get("/download", (req, res) => {
  res.download("./files/report.pdf");
});
```

You can provide a custom filename:

```javascript
app.get("/download", (req, res) => {
  res.download(
    "./files/annual-report.pdf",
    "report.pdf"
  );
});
```

The downloaded filename will be `report.pdf`, even though the original server-side file is named `annual-report.pdf`.

# 🗁 res.sendFile() vs res.download()

Both methods send files, but they serve different purposes.

| Feature | `res.sendFile()` | `res.download()` |
| --- | --- | --- |
| Primary purpose | Send a file | Download a file |
| Browser behavior | May display inline | Generally prompts download |
| Content-Disposition | Usually inline behavior | Attachment |
| Custom download filename | Requires configuring headers | Supported directly |
| Common use | Images, PDFs, documents | Reports, exports, attachments |

Use `res.sendFile()` when the browser should be able to display the resource.

Use `res.download()` when the client should download the file.

# 🗁 Setting Content-Disposition

The `Content-Disposition` response header tells the browser how to handle the returned content.

Common values:

```http
Content-Disposition: inline
```

The browser may display the content if it supports the file type.

```http
Content-Disposition: attachment
```

The browser generally treats the response as a downloadable attachment.

**Using res.set()**

```javascript
app.get("/report", (req, res) => {
  res.set(
    "Content-Disposition",
    'attachment; filename="report.pdf"'
  );

  res.sendFile(
    "/absolute/path/to/report.pdf"
  );
});
```

For normal downloads, `res.download()` is more convenient because it handles the attachment disposition.

# 🗁 Serving Static Files

Express provides the built-in `express.static()` middleware for serving static files.

It is commonly used for:

* Images.
* CSS files.
* JavaScript files.
* Fonts.
* Public documents.
* Other static assets.

**Project structure**

```text
project/
├── public/
│   ├── images/
│   │   └── logo.png
│   ├── documents/
│   │   └── guide.pdf
│   └── css/
│       └── style.css
├── server.js
└── package.json
```

**Configure static middleware**

```javascript
import express from "express";
import path from "node:path";

const app = express();

app.use(
  express.static(
    path.resolve("public")
  )
);

app.listen(3000);
```

Now files can be accessed directly:

```text
http://localhost:3000/images/logo.png
http://localhost:3000/documents/guide.pdf
http://localhost:3000/css/style.css
```

**Using a virtual path prefix**

```javascript
app.use(
  "/static",
  express.static(
    path.resolve("public")
  )
);
```

The files are now accessible through URLs such as:

```text
http://localhost:3000/static/images/logo.png
```

Static middleware is useful for public assets. Private files should generally be delivered through controlled routes that perform authorization checks.

# 🗁 Sending Images

An Express application can send images using `res.sendFile()`.

```javascript
import path from "node:path";

app.get("/images/logo", (req, res, next) => {
  res.sendFile(
    path.resolve("public/images/logo.png"),
    (error) => {
      if (error) {
        next(error);
      }
    }
  );
});
```

Express can infer common content types from file extensions.

You can also explicitly set the content type when necessary.

```javascript
app.get("/image", (req, res) => {
  res.type("png");

  res.sendFile(
    path.resolve("public/images/logo.png")
  );
});
```

# 🗁 Sending PDF Files

PDF files can be displayed in compatible browsers or downloaded.

**Display a PDF**

```javascript
app.get("/pdf", (req, res) => {
  res.type("pdf");

  res.sendFile(
    path.resolve("files/report.pdf")
  );
});
```

**Download a PDF**

```javascript
app.get("/pdf/download", (req, res) => {
  res.download(
    path.resolve("files/report.pdf"),
    "annual-report.pdf"
  );
});
```

Use the appropriate method depending on whether the PDF should be displayed or downloaded.

# 🗁 Sending CSV Files

CSV files are commonly generated for data exports.

For a small CSV file, you can construct the content in memory and send it directly.

```javascript
app.get("/export/users", (req, res) => {
  const users = [
    {
      id: 1,
      name: "John",
      email: "john@example.com",
    },
    {
      id: 2,
      name: "Jane",
      email: "jane@example.com",
    },
  ];

  const csv = [
    "id,name,email",
    ...users.map(
      (user) =>
        `${user.id},${user.name},${user.email}`
    ),
  ].join("\n");

  res
    .type("text/csv")
    .attachment("users.csv")
    .send(csv);
});
```

The `res.attachment()` method sets the `Content-Disposition` header to attachment and can infer the content type from a filename extension.

For production CSV exports, use a CSV serialization library rather than manually joining values. Proper serialization handles commas, quotes, line breaks, and escaping.

# 🗁 Streaming Large Files

Loading an entire large file into memory before sending it can consume significant resources.

Node.js streams allow file content to be processed and transmitted in chunks.

For advanced streaming scenarios, you can use `createReadStream()` from Node.js's filesystem module.

```javascript
import fs from "node:fs";
import path from "node:path";

app.get("/large-file", (req, res, next) => {
  const filePath = path.resolve(
    "files/large-video.mp4"
  );

  const stream = fs.createReadStream(filePath);

  stream.on("error", next);

  res.type("mp4");

  stream.pipe(res);
});
```

For production streaming, account for response errors, client disconnections, and stream cleanup. The example demonstrates the basic mechanism rather than a complete streaming implementation.

For ordinary file delivery, `res.sendFile()` and `res.download()` are usually preferable because Express and Node.js handle many file-response details for you.

# 🗁 Handling File Response Errors

File operations can fail for several reasons:

* The requested file does not exist.
* The server does not have permission to read the file.
* The file path is invalid.
* A filesystem error occurs.
* The client disconnects during transmission.

Express file-response methods support callbacks for handling errors.

```javascript
app.get("/document", (req, res, next) => {
  res.sendFile(
    "report.pdf",
    {
      root: path.resolve("files"),
    },
    (error) => {
      if (error) {
        next(error);
      }
    }
  );
});
```

The error can then be handled by centralized error-handling middleware.

```javascript
app.use((err, req, res, next) => {
  console.error(err);

  if (res.headersSent) {
    return next(err);
  }

  res.status(500).json({
    message: "Unable to send the requested file",
  });
});
```

Not every file error should produce a `500` response. For example, a missing requested file may be represented by `404`, while permission failures may require different handling.

If a file response has already started, the server cannot safely replace it with a new JSON response.

# 🗁 Protecting Private Files

Not every file should be publicly accessible.

For example, an application may store:

* User identity documents.
* Private invoices.
* Financial reports.
* Internal company documents.
* Confidential attachments.

Such files should be delivered through routes that verify the user's identity and permissions.

**Example**

```javascript
const documents = new Map([
  [
    "report-001",
    {
      ownerId: 42,
      fileName: "report.pdf",
      filePath: path.resolve(
        "private/reports/report.pdf"
      ),
    },
  ],
]);

app.get(
  "/documents/:id",
  authenticate,
  (req, res, next) => {
    const document = documents.get(req.params.id);

    if (!document) {
      return res.status(404).json({
        message: "Document not found",
      });
    }

    if (document.ownerId !== req.user.id) {
      return res.status(403).json({
        message: "Access denied",
      });
    }

    res.download(
      document.filePath,
      document.fileName,
      (error) => {
        if (error) {
          next(error);
        }
      }
    );
  }
);
```

In this example:

* Authentication middleware identifies the user.
* The application retrieves the requested document.
* Ownership is checked before file delivery.
* Unauthorized users cannot download the document.

The `authenticate` middleware and `req.user` are application-defined components. They must be implemented by the application.

# 🗁 Preventing Path Traversal

Path traversal occurs when an attacker manipulates a file path to access files outside the intended directory.

For example, an attacker may attempt to use:

```text
../../../../etc/passwd
```

Never directly trust a client-provided file path.

**Unsafe example**

```javascript
app.get("/files/:name", (req, res) => {
  res.sendFile(
    `/var/app/files/${req.params.name}`
  );
});
```

This approach can become vulnerable if user-controlled input is allowed to influence file resolution.

**Safer approach: Use an allowlist**

```javascript
const allowedFiles = {
  guide: "guide.pdf",
  manual: "manual.pdf",
  policy: "policy.pdf",
};

app.get("/files/:name", (req, res, next) => {
  const fileName = allowedFiles[req.params.name];

  if (!fileName) {
    return res.status(404).json({
      message: "File not found",
    });
  }

  res.sendFile(fileName, {
    root: path.resolve("public/documents"),
  }, (error) => {
    if (error) {
      next(error);
    }
  });
});
```

Using an allowlist prevents arbitrary client input from determining the filesystem path.

For dynamic file identifiers, retrieve the stored file metadata from a trusted database and verify authorization before sending the file.

# 🗁 File Response Headers

File responses commonly use several HTTP headers.

| Header | Purpose |
| --- | --- |
| `Content-Type` | Identifies the file's media type |
| `Content-Length` | Indicates the response body size in bytes |
| `Content-Disposition` | Controls inline display or attachment behavior |
| `Cache-Control` | Controls caching behavior |
| `Last-Modified` | Indicates when the resource was last modified |
| `ETag` | Provides a resource validator |
| `Accept-Ranges` | Indicates support for byte-range requests |
| `Content-Range` | Identifies the portion of a resource being transferred |

These headers help browsers and intermediary systems process file responses efficiently.

Express's file-response methods can set several of these headers automatically when applicable.

# 🗁 File Caching

Static files can often be cached to improve performance.

For example:

```javascript
app.use(
  express.static(
    path.resolve("public"),
    {
      maxAge: "1d",
      etag: true,
      lastModified: true,
    }
  )
);
```

This configuration allows public static resources to be cached for one day and enables entity tags and modification timestamps.

For files that change frequently, use an appropriate caching strategy.

For private or sensitive files, consider restrictive caching headers:

```javascript
app.get("/private/report", (req, res) => {
  res.set("Cache-Control", "private, no-store");

  res.sendFile(
    path.resolve("private/report.pdf")
  );
});
```

Caching policies should reflect the sensitivity of the file and the application's requirements.

# 🗁 Supporting HTTP Range Requests

HTTP range requests allow a client to request only a portion of a resource.

They are particularly useful for:

* Video streaming.
* Audio streaming.
* Resuming interrupted downloads.
* Large file transfers.

A client may send:

```http
GET /video HTTP/1.1
Range: bytes=0-1023
```

The server can respond with:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1023/5000000
Accept-Ranges: bytes
Content-Length: 1024
```

Express's `res.sendFile()` supports range requests when the underlying file response and request conditions allow them.

For example:

```javascript
app.get("/video", (req, res) => {
  res.sendFile(
    path.resolve("media/video.mp4")
  );
});
```

For advanced media streaming, custom range handling may be required depending on the application's requirements.

# 🗁 Complete Example

The following example demonstrates static file serving, protected document downloads, and file error handling.

```javascript
import express from "express";
import path from "node:path";

const app = express();

const publicDirectory = path.resolve("public");
const privateDirectory = path.resolve("private");

app.use(
  "/static",
  express.static(publicDirectory, {
    maxAge: "1d",
    etag: true,
  })
);

// Example authentication middleware.
function authenticate(req, res, next) {
  const userId = req.get("X-Demo-User");

  if (!userId) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  req.user = {
    id: Number(userId),
  };

  next();
}

app.get("/documents/guide", (req, res, next) => {
  res.sendFile(
    "guide.pdf",
    {
      root: publicDirectory,
    },
    (error) => {
      if (error) {
        next(error);
      }
    }
  );
});

app.get(
  "/documents/private-report",
  authenticate,
  (req, res, next) => {
    if (req.user.id !== 42) {
      return res.status(403).json({
        message: "Access denied",
      });
    }

    res.download(
      "report.pdf",
      "private-report.pdf",
      {
        root: privateDirectory,
      },
      (error) => {
        if (error) {
          next(error);
        }
      }
    );
  }
);

app.use((err, req, res, next) => {
  console.error(err);

  if (res.headersSent) {
    return next(err);
  }

  res.status(500).json({
    message: "File operation failed",
  });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

This example demonstrates:

* Serving public static files.
* Sending a PDF using `res.sendFile()`.
* Downloading a private PDF using `res.download()`.
* Performing an authorization check.
* Forwarding file errors to error-handling middleware.

The authentication mechanism is simplified for demonstration. A real application should use established authentication and authorization middleware.

# 🗁 Common Mistakes

* Using `res.download()` when the file should be displayed inline.
* Using `res.sendFile()` with untrusted file paths.
* Exposing private files through public static middleware.
* Forgetting to handle file-system errors.
* Ignoring client disconnections during streaming.
* Loading large files entirely into memory unnecessarily.
* Setting incorrect content types.
* Using unsafe filenames supplied directly by clients.
* Forgetting authorization checks before delivering private files.
* Applying public caching policies to confidential resources.
* Assuming every file response completes successfully.

# 🗁 Best Practices

* Use `res.sendFile()` for controlled file delivery.
* Use `res.download()` when the client should download an attachment.
* Use `express.static()` for public static assets.
* Keep private files outside publicly served directories.
* Validate and authorize every private file request.
* Prefer allowlisted file identifiers over user-controlled filesystem paths.
* Use Node.js streams for custom large-file processing.
* Handle file errors and client disconnections.
* Configure appropriate content types and caching headers.
* Avoid exposing absolute server filesystem paths.
* Use object storage or dedicated file storage systems when application requirements grow.

# 🗁 Key Takeaways

* Express supports file delivery through `res.sendFile()` and `res.download()`.
* `res.sendFile()` sends a file that browsers may display inline.
* `res.download()` sends a file as an attachment.
* `express.static()` serves public static resources.
* `Content-Disposition` influences browser file handling.
* Streams help process large files efficiently.
* Private file delivery requires authentication and authorization.
* Path traversal must be prevented by controlling file paths.
* File responses should handle errors and client disconnections.
* Caching policies must reflect the sensitivity of the resource.

File responses complete the core Express request-response topics. The next section focuses on error handling, beginning with understanding errors in Express applications.
