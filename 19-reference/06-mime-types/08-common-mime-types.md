# Common MIME Types Reference

MIME types identify the format and nature of data exchanged between applications, web browsers, servers, APIs, and operating systems.

MIME stands for Multipurpose Internet Mail Extensions. Although originally developed for email, MIME media types are now fundamental to HTTP communication, file handling, content negotiation, and web application development.

A MIME type generally follows this structure:

```text
type/subtype
```

Examples:

```text
text/html
application/json
image/png
audio/mpeg
video/mp4
font/woff2
```

A media type may also include parameters:

```http
Content-Type: text/html; charset=utf-8
```

The type identifies the general category, the subtype identifies the specific format, and parameters provide additional information.

# 🗁 MIME Type Structure

A media type consists of a top-level type and a subtype.

```text
type/subtype; parameter=value
```

Examples:

| Component | Example | Meaning |
|---|---|---|
| Type | `application` | General media category |
| Subtype | `json` | Specific format |
| Parameter | `charset=utf-8` | Additional format information |
| Complete value | `application/json; charset=utf-8` | Full media type |

Common top-level types:

| Type | Purpose |
|---|---|
| `application` | Application data and binary formats |
| `audio` | Audio resources |
| `font` | Font resources |
| `image` | Image resources |
| `message` | Encapsulated messages |
| `model` | 3D and model data |
| `multipart` | Multiple body parts |
| `text` | Human-readable text formats |
| `video` | Video resources |

# 🗁 Common MIME Types by Category

**Text and web documents**

| MIME Type | Extension | Description |
|---|---|---|
| `text/plain` | `.txt` | Plain text |
| `text/html` | `.html`, `.htm` | HTML document |
| `text/css` | `.css` | CSS stylesheet |
| `text/csv` | `.csv` | Comma-separated values |
| `text/javascript` | `.js`, `.mjs` | JavaScript |
| `text/xml` | `.xml` | XML text document |
| `text/markdown` | `.md`, `.markdown` | Markdown document |
| `text/calendar` | `.ics` | Calendar data |
| `text/vcard` | `.vcf` | Contact information |
| `text/event-stream` | — | Server-Sent Events |

**Application and structured data**

| MIME Type | Extension | Description |
|---|---|---|
| `application/json` | `.json` | JSON data |
| `application/xml` | `.xml` | XML data |
| `application/pdf` | `.pdf` | PDF document |
| `application/zip` | `.zip` | ZIP archive |
| `application/gzip` | `.gz` | Gzip-compressed data |
| `application/x-tar` | `.tar` | TAR archive |
| `application/x-7z-compressed` | `.7z` | 7-Zip archive |
| `application/vnd.rar` | `.rar` | RAR archive |
| `application/octet-stream` | varies | Generic binary data |
| `application/wasm` | `.wasm` | WebAssembly module |
| `application/sql` | `.sql` | SQL data |
| `application/rtf` | `.rtf` | Rich Text Format |
| `application/epub+zip` | `.epub` | EPUB publication |
| `application/manifest+json` | `.webmanifest` | Web application manifest |
| `application/ld+json` | `.jsonld` | JSON-LD data |
| `application/problem+json` | — | JSON problem details |

**Images**

| MIME Type | Extension | Description |
|---|---|---|
| `image/jpeg` | `.jpg`, `.jpeg` | JPEG image |
| `image/png` | `.png` | PNG image |
| `image/gif` | `.gif` | GIF image |
| `image/webp` | `.webp` | WebP image |
| `image/avif` | `.avif` | AVIF image |
| `image/svg+xml` | `.svg` | SVG vector image |
| `image/bmp` | `.bmp` | Bitmap image |
| `image/tiff` | `.tif`, `.tiff` | TIFF image |
| `image/x-icon` | `.ico` | Icon image |
| `image/heic` | `.heic` | HEIC image |
| `image/heif` | `.heif` | HEIF image |

**Audio**

| MIME Type | Extension | Description |
|---|---|---|
| `audio/mpeg` | `.mp3` | MP3 audio |
| `audio/wav` | `.wav` | WAV audio |
| `audio/ogg` | `.ogg` | Ogg audio |
| `audio/opus` | `.opus` | Opus audio |
| `audio/aac` | `.aac` | AAC audio |
| `audio/flac` | `.flac` | FLAC audio |
| `audio/mp4` | `.m4a` | MPEG-4 audio |
| `audio/webm` | `.weba` | WebM audio |
| `audio/midi` | `.mid`, `.midi` | MIDI data |

**Video**

| MIME Type | Extension | Description |
|---|---|---|
| `video/mp4` | `.mp4` | MPEG-4 video |
| `video/webm` | `.webm` | WebM video |
| `video/ogg` | `.ogv` | Ogg video |
| `video/quicktime` | `.mov` | QuickTime video |
| `video/x-msvideo` | `.avi` | AVI video |
| `video/x-matroska` | `.mkv` | Matroska video |
| `video/mpeg` | `.mpeg`, `.mpg` | MPEG video |
| `video/3gpp` | `.3gp` | 3GPP video |
| `video/3gpp2` | `.3g2` | 3GPP2 video |

**Fonts**

| MIME Type | Extension | Description |
|---|---|---|
| `font/woff` | `.woff` | Web Open Font Format |
| `font/woff2` | `.woff2` | Web Open Font Format 2 |
| `font/ttf` | `.ttf` | TrueType Font |
| `font/otf` | `.otf` | OpenType Font |
| `font/collection` | `.ttc`, `.otc` | Font collection |
| `application/vnd.ms-fontobject` | `.eot` | Embedded OpenType |

# 🗁 Important HTTP Content Headers

HTTP headers communicate the media type and handling requirements of request and response bodies.

| Header | Purpose | Example |
|---|---|---|
| `Content-Type` | Identifies the representation's media type | `application/json` |
| `Accept` | Lists acceptable response media types | `application/json` |
| `Content-Encoding` | Identifies content encoding | `gzip` |
| `Content-Disposition` | Suggests inline display or download | `attachment` |
| `Content-Length` | Indicates message content length where applicable | `1024` |
| `X-Content-Type-Options` | Controls MIME sniffing behavior in browsers | `nosniff` |

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Length: 45
X-Content-Type-Options: nosniff

{"id":101,"name":"Muhammad","active":true}
```

# 🗁 Content-Type

The `Content-Type` header identifies the media type of the representation in an HTTP message.

Example:

```http
Content-Type: application/json
```

HTML response:

```http
Content-Type: text/html; charset=utf-8
```

PDF response:

```http
Content-Type: application/pdf
```

Image response:

```http
Content-Type: image/png
```

The server should provide a media type that accurately describes the response content.

# 🗁 Accept

The `Accept` header allows a client to express which response media types it can process.

Example request:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

A client can request multiple formats:

```http
Accept: application/json, application/xml;q=0.8, text/plain;q=0.5
```

The optional `q` parameter represents a relative preference. Its default value is `1.0`.

# 🗁 Content-Encoding vs Content-Type

These headers describe different aspects of an HTTP representation.

* `Content-Type` identifies the media type.
* `Content-Encoding` identifies a coding applied to the representation.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: gzip
```

This response contains JSON data compressed using GZIP.

The underlying media type remains `application/json`.

# 🗁 Content-Disposition

The `Content-Disposition` header suggests how a resource should be presented.

Inline example:

```http
Content-Disposition: inline; filename="report.pdf"
```

Attachment example:

```http
Content-Disposition: attachment; filename="report.pdf"
```

Common directives:

| Directive | Purpose |
|---|---|
| `inline` | Suggests displaying content within the browser |
| `attachment` | Suggests downloading the content |
| `filename` | Provides a suggested filename |
| `filename*` | Supports extended filename encoding |

# 🗁 Common MIME Types in HTML

HTML elements can reference resources with specific media types.

HTML document:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>MIME Types</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <h1>MIME Type Example</h1>

    <script src="/js/app.js"></script>
</body>
</html>
```

Image:

```html
<img src="/images/logo.png" alt="Logo">
```

Audio:

```html
<audio controls>
    <source src="/media/audio.mp3" type="audio/mpeg">
</audio>
```

Video:

```html
<video controls width="640">
    <source src="/media/video.mp4" type="video/mp4">
</video>
```

Download:

```html
<a href="/downloads/report.pdf" download>
    Download Report
</a>
```

# 🗁 MIME Types in JavaScript Fetch API

The Fetch API provides access to HTTP response headers.

Example:

```javascript
async function getUsers() {
    const response = await fetch("/api/users");

    if (!response.ok) {
        throw new Error(`HTTP error: ${response.status}`);
    }

    const contentType = response.headers.get("Content-Type");

    if (!contentType?.includes("application/json")) {
        throw new Error("Expected a JSON response");
    }

    return response.json();
}

const users = await getUsers();

console.log(users);
```

For JSON requests:

```javascript
async function createUser() {
    const response = await fetch("/api/users", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Accept": "application/json"
        },
        body: JSON.stringify({
            name: "Muhammad",
            role: "Software Engineer"
        })
    });

    if (!response.ok) {
        throw new Error(`Request failed: ${response.status}`);
    }

    return response.json();
}
```

# 🗁 MIME Types in Node.js

Node.js applications can set response media types explicitly.

Example:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
    const data = {
        id: 101,
        name: "Muhammad",
        role: "Software Engineer"
    };

    response.writeHead(200, {
        "Content-Type": "application/json; charset=utf-8"
    });

    response.end(JSON.stringify(data));
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

For file-based MIME lookup, a package such as `mime-types` can map file extensions to media types.

```bash
npm install mime-types
```

```javascript
import mime from "mime-types";

console.log(mime.lookup("report.pdf"));
console.log(mime.lookup("logo.png"));
console.log(mime.lookup("application.woff2"));
```

Example output:

```text
application/pdf
image/png
font/woff2
```

A filename-based lookup does not verify the actual file content.

# 🗁 MIME Types in Python

Python provides the `mimetypes` module for mapping filenames to MIME types.

Example:

```python
import mimetypes

files = [
    "index.html",
    "style.css",
    "data.json",
    "report.pdf",
    "logo.png",
    "video.mp4",
    "font.woff2",
    "archive.zip"
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)
    print(f"{filename}: {mime_type}")
```

Example output:

```text
index.html: text/html
style.css: text/css
data.json: application/json
report.pdf: application/pdf
logo.png: image/png
video.mp4: video/mp4
font.woff2: font/woff2
archive.zip: application/zip
```

Exact mappings may differ depending on the Python version and operating-system MIME database.

# 🗁 MIME Type Detection on Linux

The `file` command can identify file formats using file signatures and detection rules.

Inspect a file:

```bash
file report.pdf
```

Display its MIME type:

```bash
file --mime-type report.pdf
```

Inspect all files:

```bash
file --mime-type *
```

Inspect multiple file details:

```bash
file -i report.pdf
```

Example output:

```text
report.pdf: application/pdf
logo.png: image/png
data.json: application/json
archive.zip: application/zip
```

The `file` command can often identify content independently of the filename extension.

# 🗁 MIME Type Detection vs File Extension

A file extension is a naming convention. A MIME type describes the media format.

Example:

```text
report.pdf
```

The extension suggests PDF, but it does not prove that the file contains valid PDF data.

Three common approaches to identifying a file format:

| Method | Description | Limitation |
|---|---|---|
| Extension lookup | Maps filename extensions to MIME types | Can be misleading |
| File signature detection | Examines identifying bytes | Not every format has a unique signature |
| Content parsing | Uses a format-specific parser | Requires appropriate libraries and validation |

For security-sensitive applications, combine multiple validation methods.

# 🗁 Common MIME Type Parameters

MIME types may include parameters after the subtype.

Examples:

```http
Content-Type: text/html; charset=utf-8
Content-Type: application/json; charset=utf-8
Content-Type: multipart/form-data; boundary=----ExampleBoundary
```

Common parameters:

| Parameter | Purpose |
|---|---|
| `charset` | Specifies a character encoding where applicable |
| `boundary` | Separates parts in multipart content |
| `q` | Expresses relative preference in negotiation fields such as `Accept` |
| `profile` | Can identify a representation profile when defined by a media type |

Parameters are media-type-specific. Do not assume that every parameter is meaningful for every MIME type.

# 🗁 Multipart MIME Types

Multipart media types represent multiple body parts within one message.

Common types:

| MIME Type | Purpose |
|---|---|
| `multipart/form-data` | HTML form submissions and file uploads |
| `multipart/mixed` | Multiple independent body parts |
| `multipart/alternative` | Alternative representations of the same content |
| `multipart/related` | Related resources packaged together |
| `multipart/byteranges` | Multiple byte ranges of a resource |

Example:

```http
POST /upload HTTP/1.1
Host: example.com
Content-Type: multipart/form-data; boundary=----ExampleBoundary

------ExampleBoundary
Content-Disposition: form-data; name="title"

Technical Document
------ExampleBoundary
Content-Disposition: form-data; name="file"; filename="report.pdf"
Content-Type: application/pdf

[Binary file content]
------ExampleBoundary--
```

The boundary is generated for the message and separates its parts.

# 🗁 Common Vendor-Specific MIME Types

Some media types use vendor-specific naming conventions.

Examples:

| MIME Type | Description |
|---|---|
| `application/vnd.api+json` | JSON:API resources |
| `application/vnd.ms-excel` | Legacy Excel workbook |
| `application/vnd.ms-powerpoint` | Legacy PowerPoint presentation |
| `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | Excel Open XML workbook |
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | Word Open XML document |
| `application/vnd.openxmlformats-officedocument.presentationml.presentation` | PowerPoint Open XML presentation |
| `application/vnd.rar` | RAR archive |
| `application/vnd.android.package-archive` | Android APK package |
| `application/vnd.ms-fontobject` | Embedded OpenType font |

The `vnd.` convention identifies vendor-specific media types. Their exact meaning and structure are defined by their respective registrations or specifications.

# 🗁 Common MIME Type Suffixes

Structured syntax suffixes indicate the underlying syntax of a media type.

| Suffix | Meaning | Example |
|---|---|---|
| `+json` | JSON-based representation | `application/problem+json` |
| `+xml` | XML-based representation | `application/soap+xml` |
| `+zip` | ZIP-based representation | `application/epub+zip` |
| `+ber` | Basic Encoding Rules representation | Defined ASN.1 media types |
| `+der` | Distinguished Encoding Rules representation | Defined ASN.1 media types |

A structured syntax suffix does not replace the full media type. It provides information about the underlying representation syntax.

# 🗁 MIME Types in Nginx

Nginx uses MIME mappings to determine the `Content-Type` of static resources.

The standard configuration commonly includes:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;
    }
}
```

Check the configured mappings:

```bash
grep -E 'application/|text/|image/|audio/|video/|font/' \
    /etc/nginx/mime.types
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

# 🗁 MIME Types in Apache

Apache uses `mod_mime` to map filename extensions to media types.

Example:

```apache
AddType text/html .html .htm
AddType text/css .css
AddType text/javascript .js .mjs

AddType application/json .json
AddType application/xml .xml
AddType application/pdf .pdf
AddType application/zip .zip

AddType image/png .png
AddType image/jpeg .jpg .jpeg
AddType image/svg+xml .svg

AddType audio/mpeg .mp3
AddType video/mp4 .mp4

AddType font/woff2 .woff2
AddType font/woff .woff
```

Use the existing system MIME database where possible rather than maintaining a conflicting duplicate list.

# 🗁 Security Best Practices

Incorrect MIME handling can introduce security problems, especially when applications accept and serve user-uploaded files.

Recommended practices:

* Set accurate `Content-Type` headers.
* Never trust client-provided MIME types.
* Validate uploaded files on the server.
* Inspect file signatures and content.
* Use allowlists for accepted formats.
* Restrict upload size and processing time.
* Store untrusted uploads outside executable directories.
* Apply access controls to private downloads.
* Avoid serving untrusted content from the application's trusted origin when isolation is required.
* Set `X-Content-Type-Options: nosniff` where appropriate.
* Use safe `Content-Disposition` handling.
* Keep file parsers and processing libraries updated.
* Validate archives before extraction.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="report.pdf"
```

# 🗁 Troubleshooting MIME Types

**Problem: Browser downloads a file instead of displaying it**

Check:

```bash
curl -I https://example.com/documents/report.pdf
```

Inspect:

```http
Content-Type: application/pdf
Content-Disposition: attachment
```

The `attachment` directive suggests downloading the file.

**Problem: Browser displays raw content**

Possible causes:

* Incorrect `Content-Type`.
* Missing server MIME mapping.
* Wrong file extension mapping.
* Resource served with a generic content type.

Inspect the response headers and correct the server configuration.

**Problem: JavaScript module fails to load**

Modern JavaScript modules require an appropriate JavaScript MIME type.

Preferred response:

```http
Content-Type: text/javascript
```

Check the browser console and Network panel for MIME-related errors.

**Problem: API rejects a request**

Check the request's `Content-Type` header.

For JSON:

```http
Content-Type: application/json
```

For URL-encoded forms:

```http
Content-Type: application/x-www-form-urlencoded
```

For multipart uploads, use `multipart/form-data` with a valid boundary. When using browser `FormData`, allow the browser to generate the boundary automatically.

**Problem: Uploaded file has the wrong MIME type**

Inspect the file:

```bash
file --mime-type uploaded-file
```

Compare the detected format with:

* The file extension.
* The declared MIME type.
* The expected application format.

Do not accept an upload based on only one of these values.

# 🗁 Quick Reference: Most Frequently Used MIME Types

| MIME Type | Extension | Category |
|---|---|---|
| `text/plain` | `.txt` | Text |
| `text/html` | `.html` | Web |
| `text/css` | `.css` | Web |
| `text/javascript` | `.js` | Programming |
| `text/csv` | `.csv` | Data |
| `application/json` | `.json` | Data |
| `application/xml` | `.xml` | Data |
| `application/pdf` | `.pdf` | Document |
| `application/zip` | `.zip` | Archive |
| `application/octet-stream` | varies | Binary |
| `image/jpeg` | `.jpg` | Image |
| `image/png` | `.png` | Image |
| `image/svg+xml` | `.svg` | Image |
| `image/webp` | `.webp` | Image |
| `audio/mpeg` | `.mp3` | Audio |
| `audio/wav` | `.wav` | Audio |
| `audio/ogg` | `.ogg` | Audio |
| `video/mp4` | `.mp4` | Video |
| `video/webm` | `.webm` | Video |
| `video/ogg` | `.ogv` | Video |
| `font/woff2` | `.woff2` | Font |
| `font/woff` | `.woff` | Font |
| `font/ttf` | `.ttf` | Font |
| `font/otf` | `.otf` | Font |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2045 – MIME Part One: Format of Internet Message Bodies](https://www.rfc-editor.org/rfc/rfc2045)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 6838 – Media Type Specifications and Registration Procedures](https://www.rfc-editor.org/rfc/rfc6838)
* [RFC 7303 – XML Media Types](https://www.rfc-editor.org/rfc/rfc7303)
* [RFC 8259 – The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9111 – HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
* [RFC 7578 – multipart/form-data](https://www.rfc-editor.org/rfc/rfc7578)
* [MDN – MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [MDN – Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept)
* [MDN – Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)
* [Python – mimetypes Module](https://docs.python.org/3/library/mimetypes.html)
* [Nginx – ngx_http_core_module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
* [Apache – mod_mime](https://httpd.apache.org/docs/current/mod/mod_mime.html)
