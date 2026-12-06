# MIME Types

MIME (Multipurpose Internet Mail Extensions) types identify the format and nature of files and data exchanged over the internet.

In HTTP, MIME types are commonly used in the `Content-Type` and `Accept` headers to describe the media format of request and response bodies.

MIME types help browsers, servers, APIs, and applications determine how content should be interpreted, processed, displayed, or downloaded.

# 🗁 What Is a MIME Type?

A MIME type is a standardized identifier consisting of a media type and a subtype.

Its general structure is:

```text
type/subtype
```

Examples:

| MIME Type | Description |
|---|---|
| `text/html` | HTML document |
| `text/css` | CSS stylesheet |
| `text/plain` | Plain text |
| `application/json` | JSON data |
| `application/xml` | XML document |
| `image/jpeg` | JPEG image |
| `image/png` | PNG image |
| `audio/mpeg` | MPEG audio |
| `video/mp4` | MP4 video |
| `application/pdf` | PDF document |

# 🗁 MIME Type Structure

A MIME type can include optional parameters after the media type and subtype.

```text
type/subtype; parameter=value
```

Example:

```http
Content-Type: text/html; charset=UTF-8
```

Components:

* `text`: Top-level media type.
* `html`: Media subtype.
* `charset=UTF-8`: Optional parameter specifying character encoding.

A MIME type may also include structured suffixes, such as `+json` and `+xml`, indicating that the representation follows a particular structured syntax.

Examples:

```text
application/problem+json
application/ld+json
application/soap+xml
```

# 🗁 MIME Type Categories

MIME types are organized into top-level media type categories.

| Category | Purpose | Examples |
|---|---|---|
| `application` | Application-specific and binary data | JSON, PDF, ZIP |
| `audio` | Audio content | MP3, WAV, OGG |
| `font` | Font resources | WOFF, WOFF2 |
| `image` | Image content | PNG, JPEG, SVG |
| `model` | 3D and model data | glTF, STL |
| `multipart` | Multiple independent body parts | Form data, mixed content |
| `text` | Text-based content | HTML, CSS, JavaScript |
| `video` | Video content | MP4, WebM |

# 🗁 MIME Types Directory Structure

This directory organizes common MIME types by category.

```text
06-MIME-TYPES/
├── README.md
├── 01-text.md
├── 02-images.md
├── 03-audio.md
├── 04-video.md
├── 05-application.md
├── 06-fonts.md
├── 07-archives.md
└── 08-common-mime-types.md
```

# 🗁 MIME Types and HTTP Headers

HTTP uses MIME types to communicate the format of request and response content.

**Content-Type**

The `Content-Type` header identifies the media type of the message body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Hello World"
}
```

**Accept**

The `Accept` header tells the server which response media types the client can process.

Example:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

**Content-Encoding**

The `Content-Encoding` header identifies the encoding applied to the representation, such as compression.

Example:

```http
Content-Type: application/json
Content-Encoding: gzip
```

`Content-Encoding` is not a MIME type. It describes how the representation is encoded for transfer or storage.

**X-Content-Type-Options**

The `X-Content-Type-Options: nosniff` response header instructs browsers not to override the declared MIME type through MIME sniffing in applicable contexts.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/plain
X-Content-Type-Options: nosniff
```

# 🗁 MIME Type Wildcards

The `Accept` header supports wildcards for matching media types.

| Wildcard | Meaning | Example |
|---|---|---|
| `*/*` | Any media type | `Accept: */*` |
| `type/*` | Any subtype under a specific type | `Accept: image/*` |
| Exact type | A specific media type | `Accept: application/json` |

Example:

```http
GET /api/resource HTTP/1.1
Host: example.com
Accept: application/json, text/plain;q=0.8, */*;q=0.5
```

The `q` parameter represents a relative preference value used during content negotiation. Its default value is `1.0`.

# 🗁 MIME Types in HTML

HTML elements can use MIME types to describe linked resources and embedded content.

**CSS stylesheet**

```html
<link
  rel="stylesheet"
  href="/assets/style.css"
  type="text/css"
>
```

**JavaScript module**

```html
<script
  type="module"
  src="/assets/app.js"
></script>
```

For JavaScript, browsers generally use the module type and the server's correct JavaScript media type. The `type="text/javascript"` attribute is generally unnecessary.

**Image**

```html
<img
  src="/images/logo.png"
  alt="Company Logo"
>
```

**Video**

```html
<video controls>
  <source
    src="/videos/demo.mp4"
    type="video/mp4"
  >
</video>
```

**Audio**

```html
<audio controls>
  <source
    src="/audio/sample.mp3"
    type="audio/mpeg"
  >
</audio>
```

# 🗁 MIME Types in Form Uploads

When a browser uploads files using `multipart/form-data`, individual file parts can include their own `Content-Type` headers.

Example:

```http
POST /upload HTTP/1.1
Host: example.com
Content-Type: multipart/form-data; boundary=----Boundary123

------Boundary123
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

[Binary file content]
------Boundary123--
```

The multipart request uses the overall media type:

```text
multipart/form-data
```

The uploaded file part uses its own media type:

```text
application/pdf
```

# 🗁 MIME Types and File Extensions

File extensions and MIME types are related but are not interchangeable.

| File Extension | Common MIME Type |
|---|---|
| `.html` | `text/html` |
| `.css` | `text/css` |
| `.js` | `text/javascript` |
| `.json` | `application/json` |
| `.xml` | `application/xml` |
| `.txt` | `text/plain` |
| `.jpg` | `image/jpeg` |
| `.png` | `image/png` |
| `.svg` | `image/svg+xml` |
| `.pdf` | `application/pdf` |
| `.zip` | `application/zip` |
| `.mp3` | `audio/mpeg` |
| `.mp4` | `video/mp4` |
| `.woff2` | `font/woff2` |

A file extension does not prove the actual content format. A file named `document.pdf` might contain something other than PDF data.

Applications should not trust file extensions or client-provided MIME types as proof of file safety.

# 🗁 MIME Type Detection

Applications and operating systems can determine MIME types through several methods:

* File extension lookup.
* Operating-system MIME databases.
* File signature or magic-byte inspection.
* Content inspection.
* Application-specific metadata.

On Linux, the `file` command can inspect file content.

```bash
# Identify a file
file document.pdf

# Display MIME type
file --mime-type document.pdf

# Display MIME type and character encoding
file --mime document.txt

# Inspect multiple files
file --mime-type *
```

Example output:

```text
document.pdf: application/pdf
image.png: image/png
document.txt: text/plain
```

# 🗁 MIME Types in Web Servers

Web servers map file extensions to MIME types when serving static resources.

For example, Nginx uses MIME mappings to determine the response `Content-Type`.

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;
        index index.html;
    }
}
```

The `mime.types` file typically contains mappings such as:

```nginx
types {
    text/html       html htm;
    text/css        css;
    text/javascript js;
    application/json json;
    image/jpeg      jpeg jpg;
    image/png       png;
    application/pdf pdf;
}
```

The actual mappings depend on the server's MIME configuration.

# 🗁 MIME Types in Programming Languages

**JavaScript**

```javascript
const response = await fetch("/api/users");

console.log(response.headers.get("Content-Type"));

const users = await response.json();
```

**Node.js**

```javascript
import { readFile } from "node:fs/promises";

const content = await readFile("data.json", "utf8");

console.log(content);
```

A Node.js application or framework may use a MIME lookup library to map file extensions to media types.

**Python**

```python
import mimetypes

mime_type, encoding = mimetypes.guess_type("document.pdf")

print(mime_type)
print(encoding)
```

Example output:

```text
application/pdf
None
```

The `mimetypes` module primarily performs extension-based lookup. It does not inspect file contents to verify the actual format.

# 🗁 MIME Type Security Best Practices

Incorrect MIME type handling can create security vulnerabilities.

Important practices:

* Set the correct `Content-Type` response header.
* Use `X-Content-Type-Options: nosniff` where appropriate.
* Validate uploaded file content instead of trusting its extension.
* Do not trust the MIME type supplied by the browser.
* Enforce file-size limits.
* Restrict allowed file formats for upload endpoints.
* Store untrusted uploads outside publicly executable directories.
* Generate server-side filenames for uploaded files.
* Apply malware scanning where appropriate.
* Use safe content-disposition handling for downloadable files.
* Avoid serving untrusted HTML or SVG content from a trusted application origin without appropriate isolation.

# 🗁 Content-Disposition and MIME Types

The `Content-Disposition` header controls whether a response is displayed inline or treated as an attachment.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
```

Common values:

| Header Value | Purpose |
|---|---|
| `inline` | Suggests displaying content in the browser. |
| `attachment` | Suggests downloading the content. |
| `filename` | Provides a suggested filename. |

The MIME type describes the content format, while `Content-Disposition` describes how the response should be presented.

# 🗁 Quick Reference

| Concept | Description |
|---|---|
| MIME | Multipurpose Internet Mail Extensions |
| Media type | Identifier for a content format |
| `Content-Type` | Describes the message body format |
| `Accept` | Lists acceptable response media types |
| `Content-Encoding` | Describes representation encoding |
| `multipart/form-data` | Format commonly used for file uploads |
| `application/octet-stream` | Generic binary data |
| `X-Content-Type-Options` | Controls MIME sniffing behavior in browsers |
| MIME database | Maps file extensions to media types |
| Magic bytes | File signatures used to identify formats |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2045 – MIME Part One: Format of Internet Message Bodies](https://www.rfc-editor.org/rfc/rfc2045)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 7578 – Returning Values from Forms: multipart/form-data](https://www.rfc-editor.org/rfc/rfc7578)
* [MDN – Media Types (MIME Types)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [MDN – Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept)
* [MDN – X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)
* [OWASP – File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
