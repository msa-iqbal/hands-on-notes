# Application MIME Types

Application MIME types identify application-specific data, documents, executable resources, structured data, archives, and other digital content exchanged between systems.

The top-level media type for application data is:

```text
application
```

A complete application media type follows this structure:

```text
application/subtype
```

Examples:

* `application/json` — JSON data.
* `application/xml` — XML documents.
* `application/pdf` — PDF documents.
* `application/zip` — ZIP archives.
* `application/gzip` — Gzip-compressed files.
* `application/octet-stream` — Arbitrary binary data.
* `application/javascript` — JavaScript resources.
* `application/sql` — SQL data.
* `application/wasm` — WebAssembly modules.
* `application/manifest+json` — JSON web application manifests.

Application MIME types are widely used in HTTP APIs, file uploads, downloads, software distribution, configuration management, and browser applications.

# 🗁 Common Application MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `application/json` | `.json` | JSON data |
| `application/xml` | `.xml` | XML documents |
| `application/pdf` | `.pdf` | PDF documents |
| `application/zip` | `.zip` | ZIP archives |
| `application/gzip` | `.gz` | Gzip-compressed files |
| `application/x-tar` | `.tar` | TAR archives |
| `application/x-7z-compressed` | `.7z` | 7-Zip archives |
| `application/vnd.rar` | `.rar` | RAR archives |
| `application/octet-stream` | varies | Arbitrary binary data |
| `application/javascript` | `.js`, `.mjs` | JavaScript resources |
| `application/wasm` | `.wasm` | WebAssembly modules |
| `application/sql` | `.sql` | SQL data |
| `application/rtf` | `.rtf` | Rich Text Format |
| `application/epub+zip` | `.epub` | EPUB publications |
| `application/vnd.ms-excel` | `.xls` | Microsoft Excel workbook |
| `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | `.xlsx` | Office Open XML spreadsheet |
| `application/msword` | `.doc` | Microsoft Word document |
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | `.docx` | Office Open XML document |
| `application/vnd.ms-powerpoint` | `.ppt` | Microsoft PowerPoint presentation |
| `application/vnd.openxmlformats-officedocument.presentationml.presentation` | `.pptx` | Office Open XML presentation |
| `application/vnd.android.package-archive` | `.apk` | Android application package |
| `application/x-sh` | `.sh` | Shell script convention |
| `application/x-httpd-php` | `.php` | PHP script convention |
| `application/x-www-form-urlencoded` | — | URL-encoded form data |
| `multipart/form-data` | — | Multipart form submissions |

Some types are registered standards, while others are legacy or vendor-specific conventions. The MIME type used in production should match the actual content and the requirements of the receiving application.

# 🗁 JSON — application/json

JSON stands for JavaScript Object Notation.

It is a lightweight data-interchange format used by APIs, web applications, configuration systems, and distributed services.

File extension:

```text
.json
```

MIME type:

```text
application/json
```

Example JSON document:

```json
{
  "id": 101,
  "name": "Muhammad",
  "role": "Software Engineer",
  "active": true,
  "skills": [
    "JavaScript",
    "TypeScript",
    "Node.js"
  ]
}
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

HTTP request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "Muhammad",
  "role": "Software Engineer"
}
```

Common use cases:

* REST API request and response bodies.
* Application configuration.
* Data exchange between services.
* Frontend and backend communication.
* Structured application storage.

# 🗁 XML — application/xml

XML stands for Extensible Markup Language.

It represents structured data using elements and attributes.

File extension:

```text
.xml
```

MIME type:

```text
application/xml
```

Example XML document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
    <id>101</id>
    <name>Muhammad</name>
    <role>Software Engineer</role>
</user>
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/xml; charset=utf-8
```

XML is commonly used in:

* Enterprise integrations.
* SOAP web services.
* Configuration files.
* Document formats.
* Data exchange systems.

For XML intended specifically for web pages, `text/xml` is also encountered. Choose the appropriate type according to the resource and application requirements.

# 🗁 PDF — application/pdf

PDF stands for Portable Document Format.

It is designed to preserve document layout, typography, images, and other page content across different devices and platforms.

File extension:

```text
.pdf
```

MIME type:

```text
application/pdf
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: inline; filename="report.pdf"
```

For downloads:

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
```

HTML usage:

```html
<a href="/documents/report.pdf">
    Download Report
</a>
```

Embedding a PDF:

```html
<iframe
    src="/documents/report.pdf"
    width="100%"
    height="600"
    title="PDF Document"
></iframe>
```

Common use cases:

* Reports.
* Invoices.
* Technical documentation.
* Forms.
* Manuals.
* Official documents.

# 🗁 ZIP — application/zip

ZIP is a widely used archive format that stores one or more files and directories in a single compressed archive.

File extension:

```text
.zip
```

MIME type:

```text
application/zip
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="backup.zip"
```

Common use cases:

* File downloads.
* Software distribution.
* Project backups.
* Document packaging.
* Data transfer.

# 🗁 Gzip — application/gzip

Gzip is a compression format commonly used for individual files and HTTP content compression.

File extension:

```text
.gz
```

MIME type:

```text
application/gzip
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/gzip
Content-Disposition: attachment; filename="backup.sql.gz"
```

Gzip is also used for HTTP response compression through the `Content-Encoding` header.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: gzip
```

Important distinction:

* `Content-Type` identifies the underlying representation.
* `Content-Encoding` identifies a transformation applied to the representation.

For example, a compressed JSON response can have `Content-Type: application/json` and `Content-Encoding: gzip`. It should not automatically be labeled `application/gzip`.

# 🗁 TAR — application/x-tar

TAR stands for Tape Archive.

It combines multiple files and directories into one archive without necessarily compressing the contents.

File extension:

```text
.tar
```

Common MIME type:

```text
application/x-tar
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/x-tar
Content-Disposition: attachment; filename="project.tar"
```

TAR archives are commonly used in:

* Linux software distribution.
* System backups.
* Source-code packaging.
* Deployment workflows.
* Container image layers.

# 🗁 7-Zip — application/x-7z-compressed

7-Zip is an archive format supporting high compression ratios and multiple compression algorithms.

File extension:

```text
.7z
```

Common MIME type:

```text
application/x-7z-compressed
```

Common use cases:

* Large file compression.
* Backup archives.
* Software distribution.
* Data packaging.

# 🗁 RAR — application/vnd.rar

RAR is a proprietary archive format.

File extension:

```text
.rar
```

MIME type:

```text
application/vnd.rar
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.rar
```

RAR files are commonly encountered in downloaded archives and compressed file collections.

# 🗁 Binary Data — application/octet-stream

`application/octet-stream` is a generic media type for arbitrary binary data.

It is useful when a more specific media type is unknown or unavailable.

MIME type:

```text
application/octet-stream
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="download.bin"
```

Common use cases:

* Generic binary downloads.
* Unknown file formats.
* Application-generated binary data.
* Files that should be downloaded rather than rendered as known media types.

Prefer a specific MIME type when the actual format is known.

# 🗁 JavaScript — application/javascript

JavaScript is a programming language used to implement interactive web applications and application logic.

File extensions:

```text
.js
.mjs
```

Registered MIME type:

```text
text/javascript
```

The `application/javascript` type is historically common, but `text/javascript` is the preferred media type for JavaScript according to current web standards.

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/javascript
```

HTML usage:

```html
<script src="/js/app.js"></script>
```

JavaScript modules:

```html
<script type="module" src="/js/main.js"></script>
```

For new web applications, use `text/javascript` rather than introducing the legacy `application/javascript` mapping.

# 🗁 WebAssembly — application/wasm

WebAssembly is a binary instruction format designed for execution in compatible runtime environments, including modern browsers.

File extension:

```text
.wasm
```

MIME type:

```text
application/wasm
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/wasm
```

JavaScript usage:

```javascript
const result = await WebAssembly.instantiateStreaming(
    fetch("/modules/app.wasm")
);

console.log(result.instance.exports);
```

The correct MIME type is important for APIs such as `WebAssembly.instantiateStreaming()`.

# 🗁 SQL — application/sql

SQL files contain Structured Query Language statements.

File extension:

```text
.sql
```

MIME type:

```text
application/sql
```

Example:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

SQL files are commonly used for:

* Database schema definitions.
* Database migrations.
* Data exports.
* Database backups.
* Initial database setup.

The MIME type does not guarantee that a SQL file is safe to execute.

# 🗁 Rich Text Format — application/rtf

Rich Text Format is a document format that supports basic text formatting and document structure.

File extension:

```text
.rtf
```

MIME type:

```text
application/rtf
```

Common use cases:

* Text documents.
* Cross-application document exchange.
* Legacy office workflows.

# 🗁 EPUB — application/epub+zip

EPUB is an electronic publication format commonly used for digital books.

File extension:

```text
.epub
```

MIME type:

```text
application/epub+zip
```

EPUB packages use ZIP-based structures and contain publication resources such as:

* XHTML documents.
* CSS stylesheets.
* Images.
* Fonts.
* Navigation information.
* Metadata.

Common use cases:

* E-books.
* Digital publications.
* Educational reading materials.
* Electronic manuals.

# 🗁 Microsoft Office MIME Types

Microsoft Office documents use different MIME types depending on their file formats.

| Format | Extension | MIME Type |
|---|---|---|
| Word 97–2003 | `.doc` | `application/msword` |
| Word Open XML | `.docx` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| Excel 97–2003 | `.xls` | `application/vnd.ms-excel` |
| Excel Open XML | `.xlsx` | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` |
| PowerPoint 97–2003 | `.ppt` | `application/vnd.ms-powerpoint` |
| PowerPoint Open XML | `.pptx` | `application/vnd.openxmlformats-officedocument.presentationml.presentation` |

Example Excel response:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Content-Disposition: attachment; filename="report.xlsx"
```

Example Word response:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document
Content-Disposition: attachment; filename="document.docx"
```

# 🗁 Android Application Package — application/vnd.android.package-archive

APK is the package file format used to distribute and install Android applications.

File extension:

```text
.apk
```

MIME type:

```text
application/vnd.android.package-archive
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.android.package-archive
Content-Disposition: attachment; filename="application.apk"
```

APK files contain application code, resources, assets, and metadata required for installation.

# 🗁 URL-Encoded Form Data

HTML forms can submit data using URL encoding.

MIME type:

```text
application/x-www-form-urlencoded
```

Example HTTP request:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=muhammad&password=example
```

The data is encoded as key-value pairs.

JavaScript example:

```javascript
const params = new URLSearchParams({
    username: "muhammad",
    role: "developer"
});

fetch("/api/users", {
    method: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded"
    },
    body: params
});
```

Common use cases:

* Traditional HTML form submissions.
* Simple key-value request bodies.
* Compatibility with existing web applications.

# 🗁 Multipart Form Data

Multipart form data allows multiple fields and files to be sent in a single HTTP request.

MIME type:

```text
multipart/form-data
```

Common use cases:

* Image uploads.
* Document uploads.
* Profile picture submissions.
* Multiple file submissions.
* Forms containing both text and binary data.

HTML example:

```html
<form
    action="/upload"
    method="POST"
    enctype="multipart/form-data"
>
    <input type="text" name="title">

    <input type="file" name="document">

    <button type="submit">Upload</button>
</form>
```

JavaScript example:

```javascript
const formData = new FormData();

formData.append("title", "Technical Document");
formData.append("document", fileInput.files[0]);

await fetch("/upload", {
    method: "POST",
    body: formData
});
```

Do not manually set the `Content-Type` header when using browser `FormData`. The browser must generate the multipart boundary parameter.

# 🗁 MIME Types for Structured Application Data

Some application formats use structured syntax suffixes.

Examples:

| MIME Type | Description |
|---|---|
| `application/problem+json` | JSON problem details |
| `application/ld+json` | JSON-LD linked data |
| `application/manifest+json` | Web application manifest |
| `application/geo+json` | GeoJSON data |
| `application/vnd.api+json` | JSON:API resources |
| `application/activity+json` | ActivityStreams data |
| `application/hal+json` | HAL JSON representation |
| `application/vnd.oai.openapi+json` | OpenAPI document representation |

The `+json` suffix indicates that the media type uses JSON syntax. It does not mean every JSON-based media type has identical application semantics.

Similarly, XML-based formats may use `+xml`.

Examples:

| MIME Type | Description |
|---|---|
| `application/soap+xml` | SOAP XML messages |
| `application/xhtml+xml` | XHTML documents |
| `application/atom+xml` | Atom feeds |
| `application/rss+xml` | RSS XML convention |
| `application/dash+xml` | MPEG-DASH manifest |

# 🗁 MIME Types in HTTP Requests

The `Content-Type` header identifies the representation included in an HTTP request or response.

Example JSON request:

```http
POST /api/products HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json

{
    "name": "Keyboard",
    "price": 50
}
```

Important headers:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the request or response body media type |
| `Accept` | Specifies acceptable response media types |
| `Content-Encoding` | Identifies content encoding such as gzip |
| `Content-Disposition` | Suggests inline display or download behavior |

Example content negotiation:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

The server can use the `Accept` header to select a suitable response representation.

# 🗁 MIME Types in Node.js

Node.js applications can set MIME types when serving files or responding to API requests.

Example JSON response:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
    const user = {
        id: 101,
        name: "Muhammad",
        role: "Software Engineer"
    };

    response.writeHead(200, {
        "Content-Type": "application/json; charset=utf-8"
    });

    response.end(JSON.stringify(user));
});

server.listen(3000);
```

Example file download:

```javascript
import { createServer } from "node:http";
import { createReadStream } from "node:fs";

const server = createServer((request, response) => {
    response.writeHead(200, {
        "Content-Type": "application/pdf",
        "Content-Disposition": 'attachment; filename="report.pdf"'
    });

    createReadStream("./public/report.pdf").pipe(response);
});

server.listen(3000);
```

For production applications, use reliable MIME mappings and validate file paths before serving files.

# 🗁 MIME Types in Python

Python's `mimetypes` module maps filenames to MIME types.

```python
import mimetypes

files = [
    "data.json",
    "document.xml",
    "report.pdf",
    "backup.zip",
    "archive.gz",
    "database.sql",
    "application.wasm",
    "report.xlsx",
    "document.docx"
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)

    print(f"{filename}: {mime_type}")
```

Example output:

```text
data.json: application/json
document.xml: application/xml
report.pdf: application/pdf
backup.zip: application/zip
archive.gz: application/gzip
database.sql: application/sql
application.wasm: application/wasm
```

The exact output depends on the Python version and installed system MIME database.

# 🗁 MIME Type Detection on Linux

The `file` command can inspect files and identify their MIME types.

```bash
# Identify file type
file document.pdf

# Display MIME type
file --mime-type document.pdf

# Inspect all files in a directory
file --mime-type *
```

Example output:

```text
document.pdf: application/pdf
data.json: application/json
backup.zip: application/zip
```

For more detailed file information:

```bash
file -i document.pdf
```

The `file` command uses file signatures and other detection rules. Its result may differ from a filename-extension-based MIME mapping.

# 🗁 MIME Type Detection with Node.js

A Node.js application can use a MIME lookup library to map file extensions.

Example using the `mime-types` package:

```bash
npm install mime-types
```

Usage:

```javascript
import mime from "mime-types";

const files = [
    "report.pdf",
    "data.json",
    "backup.zip",
    "application.wasm"
];

for (const filename of files) {
    console.log(filename, mime.lookup(filename));
}
```

Example output:

```text
report.pdf application/pdf
data.json application/json
backup.zip application/zip
application.wasm application/wasm
```

A filename lookup is not sufficient validation for uploaded files. Inspect the actual file content when security or correctness matters.

# 🗁 MIME Types in Nginx

Nginx uses MIME mappings to determine response `Content-Type` values.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;

        location /downloads/ {
            try_files $uri =404;

            add_header X-Content-Type-Options nosniff;
        }
    }
}
```

Inspect the MIME configuration:

```bash
grep -E 'application/|text/' /etc/nginx/mime.types
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

# 🗁 MIME Types in Apache

Apache HTTP Server uses `mod_mime` to associate file extensions with media types.

Example configuration:

```apache
AddType application/json .json
AddType application/xml .xml
AddType application/pdf .pdf
AddType application/zip .zip
AddType application/gzip .gz
AddType application/x-tar .tar
AddType application/wasm .wasm
AddType application/sql .sql
AddType application/epub+zip .epub
```

These mappings can be configured in the main Apache configuration or an appropriate `.htaccess` file when overrides are enabled.

# 🗁 File Upload MIME Type Validation

File uploads are a common source of security vulnerabilities when applications trust client-provided metadata.

A browser may send a MIME type with the uploaded file, but that value is not proof of the actual file format.

A robust validation strategy should combine:

* Extension allowlists.
* Server-side MIME detection.
* File signature inspection.
* Application-specific parsing.
* File-size limits.
* Authorization checks.
* Safe storage locations.
* Malware scanning where appropriate.

Example validation concept:

```javascript
const allowedMimeTypes = new Set([
    "application/pdf",
    "application/json",
    "application/zip"
]);

function validateMimeType(mimeType) {
    return allowedMimeTypes.has(mimeType);
}
```

This checks a MIME string only. It does not validate the actual file contents and must not be treated as a complete upload security solution.

# 🗁 Content-Disposition

The `Content-Disposition` header controls whether a resource should be displayed inline or treated as a download.

Inline example:

```http
Content-Type: application/pdf
Content-Disposition: inline; filename="report.pdf"
```

Attachment example:

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
```

Common directives:

| Directive | Purpose |
|---|---|
| `inline` | Suggests displaying the content in the browser |
| `attachment` | Suggests downloading the content |
| `filename` | Provides a suggested filename |
| `filename*` | Supports extended filename encoding |

For user-controlled filenames, apply safe encoding and avoid allowing path separators or header injection.

# 🗁 MIME Type Security Best Practices

* Use accurate MIME types for known resources.
* Do not trust MIME types supplied by clients.
* Inspect uploaded file signatures and content.
* Validate files on the server.
* Restrict permitted file formats.
* Set upload size limits.
* Generate safe server-side filenames.
* Store uploaded files outside executable web directories.
* Prevent user-controlled paths from being used directly.
* Use `X-Content-Type-Options: nosniff` where appropriate.
* Apply authorization checks to sensitive downloads.
* Avoid serving untrusted uploads as executable content.
* Keep document parsers and archive-processing libraries updated.
* Protect archive extraction against path traversal and decompression bombs.

Example response header:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
X-Content-Type-Options: nosniff
```

# 🗁 Troubleshooting Application MIME Types

**Problem: Browser downloads a file instead of displaying it**

Check the response:

```bash
curl -I https://example.com/documents/report.pdf
```

Expected:

```http
Content-Type: application/pdf
```

Also check whether the server sends:

```http
Content-Disposition: attachment
```

This header may intentionally trigger a download.

**Problem: Browser displays raw JSON or XML**

Possible causes:

* Incorrect `Content-Type`.
* Browser handling of the resource.
* Response generated as plain text.
* Incorrect server MIME configuration.

Inspect:

```bash
curl -I https://example.com/api/data
```

For JSON, use:

```http
Content-Type: application/json
```

For XML, use:

```http
Content-Type: application/xml
```

**Problem: File upload is rejected**

Possible causes:

* Unsupported file extension.
* MIME type not in the allowlist.
* File signature mismatch.
* File-size limit exceeded.
* Invalid or corrupted content.
* Application validation failure.

Inspect the file:

```bash
file --mime-type uploaded-file
```

**Problem: Downloaded file cannot be opened**

Possible causes:

* Incorrect MIME type mapping.
* File content does not match its extension.
* Corrupted download.
* Incomplete transfer.
* Unsupported file format.

Compare the actual file type:

```bash
file uploaded-file
```

Check the response headers:

```bash
curl -I https://example.com/downloads/file
```

**Problem: JavaScript module fails to load**

Check the response MIME type.

Modern JavaScript modules should be served with a JavaScript MIME type such as:

```http
Content-Type: text/javascript
```

A server returning `text/plain` or an unrelated media type may cause strict module loading to fail.

# 🗁 Quick Reference

| MIME Type | Common Extension | Category |
|---|---|---|
| `application/json` | `.json` | Structured data |
| `application/xml` | `.xml` | Structured data |
| `application/pdf` | `.pdf` | Document |
| `application/zip` | `.zip` | Archive |
| `application/gzip` | `.gz` | Compression |
| `application/x-tar` | `.tar` | Archive |
| `application/x-7z-compressed` | `.7z` | Archive |
| `application/vnd.rar` | `.rar` | Archive |
| `application/octet-stream` | varies | Binary data |
| `text/javascript` | `.js`, `.mjs` | JavaScript |
| `application/wasm` | `.wasm` | WebAssembly |
| `application/sql` | `.sql` | Database |
| `application/rtf` | `.rtf` | Document |
| `application/epub+zip` | `.epub` | E-book |
| `application/msword` | `.doc` | Office document |
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | `.docx` | Office document |
| `application/vnd.ms-excel` | `.xls` | Spreadsheet |
| `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | `.xlsx` | Spreadsheet |
| `application/vnd.ms-powerpoint` | `.ppt` | Presentation |
| `application/vnd.openxmlformats-officedocument.presentationml.presentation` | `.pptx` | Presentation |
| `application/vnd.android.package-archive` | `.apk` | Application package |
| `application/x-www-form-urlencoded` | — | Form data |
| `multipart/form-data` | — | Form data |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 8259 – The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
* [RFC 7303 – XML Media Types](https://www.rfc-editor.org/rfc/rfc7303)
* [RFC 7578 – Returning Values from Forms: multipart/form-data](https://www.rfc-editor.org/rfc/rfc7578)
* [RFC 8187 – Indicating Character Encoding and Language for HTTP Header Field Parameters](https://www.rfc-editor.org/rfc/rfc8187)
* [MDN – MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [MDN – Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)
* [MDN – FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [Python – mimetypes Module](https://docs.python.org/3/library/mimetypes.html)
* [Nginx – ngx_http_core_module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
