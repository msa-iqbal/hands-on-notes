# Text MIME Types

Text MIME types identify content represented primarily as human-readable text. They are commonly used by web servers, browsers, APIs, email systems, and applications to describe how textual resources should be interpreted.

The top-level media type for text-based content is:

```text
text
```

A complete media type consists of the `text` type and a subtype:

```text
text/subtype
```

Examples include:

* `text/plain` — Plain text.
* `text/html` — HTML documents.
* `text/css` — CSS stylesheets.
* `text/csv` — Comma-separated values.
* `text/xml` — XML documents.
* `text/markdown` — Markdown documents.

# 🗁 Text MIME Type Categories

Text media types cover several formats used in web development, documentation, data exchange, and configuration.

| MIME Type | File Extension | Description |
|---|---|---|
| `text/plain` | `.txt` | Plain text |
| `text/html` | `.html`, `.htm` | HTML documents |
| `text/css` | `.css` | CSS stylesheets |
| `text/csv` | `.csv` | Comma-separated values |
| `text/xml` | `.xml` | XML documents |
| `text/markdown` | `.md`, `.markdown` | Markdown documents |
| `text/calendar` | `.ics` | Calendar data |
| `text/javascript` | `.js`, `.mjs` | JavaScript source |
| `text/tab-separated-values` | `.tsv` | Tab-separated values |
| `text/vcard` | `.vcf` | Electronic business cards |
| `text/rtf` | `.rtf` | Rich Text Format |
| `text/event-stream` | — | Server-Sent Events streams |

The IANA registry is the authoritative source for registered media types. File extensions are conventions and can vary by operating system or application.

# 🗁 Plain Text — text/plain

`text/plain` represents unformatted text without HTML markup or other document-specific presentation instructions.

Common uses:

* Text files.
* Application logs.
* Plain-text API responses.
* Email text bodies.
* Command-line output.
* Simple configuration content.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8

Hello, World!
```

Example file:

```text
Welcome to Hands-on-Notes.

This is a plain-text document.
It contains no HTML markup.
```

# 🗁 HTML — text/html

`text/html` identifies HTML documents used to structure web pages.

Common uses:

* Website pages.
* Web application interfaces.
* Email templates.
* Browser-rendered documents.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Example Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is an HTML document.</p>
</body>
</html>
```

Browsers parse HTML documents and construct a Document Object Model (DOM).

# 🗁 CSS — text/css

`text/css` identifies Cascading Style Sheets.

CSS controls the presentation and layout of HTML and other supported document structures.

Common uses:

* Website styling.
* Responsive layouts.
* Typography.
* Animations.
* Component styling.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/css; charset=UTF-8

body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

h1 {
    color: #333;
}
```

HTML reference:

```html
<link rel="stylesheet" href="/assets/styles.css">
```

# 🗁 JavaScript — text/javascript

`text/javascript` is the standard media type for JavaScript source code.

Common file extensions include:

* `.js`
* `.mjs`
* `.cjs`

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/javascript; charset=UTF-8

console.log("Hello, World!");
```

HTML reference:

```html
<script src="/assets/app.js"></script>
```

JavaScript modules:

```html
<script type="module" src="/assets/main.js"></script>
```

Although JavaScript is historically associated with several legacy MIME type names, `text/javascript` is the current standard media type.

# 🗁 CSV — text/csv

`text/csv` identifies Comma-Separated Values data.

CSV is commonly used for:

* Spreadsheet exports.
* Data imports.
* Reports.
* Database exports.
* Data exchange between applications.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/csv; charset=UTF-8
Content-Disposition: attachment; filename="users.csv"

id,name,email
1,John,john@example.com
2,Jane,jane@example.com
```

Example CSV file:

```csv
id,name,email
1,John,john@example.com
2,Jane,jane@example.com
```

CSV fields containing commas, quotes, or line breaks require appropriate quoting and escaping according to the CSV format.

# 🗁 XML — text/xml

`text/xml` identifies XML documents represented as text.

XML is used for structured data exchange, configuration, document formats, and integration between systems.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/xml; charset=UTF-8

<?xml version="1.0" encoding="UTF-8"?>
<users>
    <user>
        <id>1</id>
        <name>John</name>
    </user>
</users>
```

XML also has the registered media type:

```text
application/xml
```

Use the media type appropriate to the application and protocol. Both identify XML representations, but they are distinct registered media types.

# 🗁 Markdown — text/markdown

`text/markdown` identifies Markdown-formatted text.

Markdown is a lightweight markup format commonly used for:

* Technical documentation.
* README files.
* Notes.
* Tutorials.
* Static site content.
* Project documentation.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=UTF-8

# Welcome

This is a Markdown document.

- Easy to read
- Easy to write
- Supports code blocks
```

Common file extensions:

```text
.md
.markdown
```

Markdown rendering depends on the consuming application. A browser does not necessarily render a Markdown document as formatted HTML simply because its MIME type is `text/markdown`.

# 🗁 TSV — text/tab-separated-values

`text/tab-separated-values` identifies tab-separated values.

TSV is useful for exchanging tabular data when commas may frequently occur inside field values.

Example:

```text
id name department
1 John Engineering
2 Jane Finance
3 David Support
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/tab-separated-values; charset=UTF-8
```

# 🗁 Calendar — text/calendar

`text/calendar` identifies calendar data using the iCalendar format.

Common uses:

* Calendar invitations.
* Event exports.
* Meeting schedules.
* Calendar synchronization.

File extension:

```text
.ics
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/calendar; charset=UTF-8
Content-Disposition: attachment; filename="meeting.ics"
```

Example calendar content:

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Example Corp//Calendar//EN
BEGIN:VEVENT
UID:meeting-001@example.com
DTSTAMP:20261206T090000Z
DTSTART:20261210T100000Z
DTEND:20261210T110000Z
SUMMARY:Project Meeting
END:VEVENT
END:VCALENDAR
```

# 🗁 vCard — text/vcard

`text/vcard` identifies electronic business card data.

It is used to exchange contact information between applications and devices.

File extension:

```text
.vcf
```

Example:

```text
BEGIN:VCARD
VERSION:4.0
FN:John Doe
EMAIL:john@example.com
TEL:+12025550123
END:VCARD
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/vcard; charset=UTF-8
Content-Disposition: attachment; filename="contact.vcf"
```

# 🗁 Rich Text Format — text/rtf

`text/rtf` identifies Rich Text Format documents.

RTF supports formatted text, including:

* Font styles.
* Font sizes.
* Text colors.
* Paragraph formatting.
* Basic document layout.

File extension:

```text
.rtf
```

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/rtf
Content-Disposition: attachment; filename="document.rtf"
```

RTF is commonly supported by word processors and document-editing applications.

# 🗁 Server-Sent Events — text/event-stream

`text/event-stream` identifies a stream of server-sent events (SSE).

SSE allows a server to send continuous event updates to a browser over an HTTP connection.

Common uses:

* Live notifications.
* Real-time dashboards.
* Progress updates.
* Streaming application events.

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

event: notification
data: New message received

event: update
data: {"status":"processing"}
```

JavaScript client:

```javascript
const events = new EventSource("/events");

events.onmessage = (event) => {
    console.log(event.data);
};

events.onerror = (error) => {
    console.error("SSE connection error:", error);
};
```

SSE uses a persistent HTTP response stream. The server sends events using the event-stream format rather than returning a single completed response body.

# 🗁 Character Encoding and Charset

Text representations may use different character encodings.

UTF-8 is the recommended encoding for modern web content.

Example:

```http
Content-Type: text/plain; charset=UTF-8
```

HTML documents should declare their encoding:

```html
<meta charset="UTF-8">
```

Common character encodings:

| Encoding | Description |
|---|---|
| UTF-8 | Variable-length Unicode encoding |
| UTF-16 | Unicode encoding using 16-bit code units |
| ISO-8859-1 | Legacy Western European character encoding |
| Windows-1252 | Legacy Windows Western European encoding |
| ASCII | Basic 7-bit character encoding |

The `charset` parameter is useful for text media types that support it. It should not be added indiscriminately to every media type.

# 🗁 MIME Type vs Character Encoding

A MIME type identifies the media format, while character encoding describes how characters are represented as bytes.

For example:

```http
Content-Type: text/plain; charset=UTF-8
```

In this example:

* `text/plain` identifies the content format.
* `UTF-8` identifies the character encoding.

These are separate concepts.

# 🗁 Text MIME Types in Nginx

Nginx uses MIME mappings to determine the `Content-Type` header for static files.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

Inspect the MIME mappings:

```bash
grep -E 'text/|javascript' /etc/nginx/mime.types
```

Validate and reload Nginx after configuration changes:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

# 🗁 Text MIME Types in Apache

Apache HTTP Server uses `mod_mime` to associate file extensions with media types.

Example configuration:

```apache
AddType text/plain .txt
AddType text/html .html .htm
AddType text/css .css
AddType text/javascript .js .mjs
AddType text/csv .csv
AddType text/markdown .md .markdown
AddType text/xml .xml
```

These directives can be configured in the server configuration or an appropriate `.htaccess` file when overrides are permitted.

# 🗁 Text MIME Types in Node.js

A basic Node.js HTTP server can explicitly set a text media type.

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
    response.writeHead(200, {
        "Content-Type": "text/plain; charset=UTF-8"
    });

    response.end("Hello from Node.js");
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

Check the response:

```bash
curl -I http://localhost:3000
```

# 🗁 Text MIME Types in Python

Python's standard library provides the `mimetypes` module for mapping filenames to media types.

```python
import mimetypes

files = [
    "index.html",
    "styles.css",
    "app.js",
    "users.csv",
    "notes.md",
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)

    print(f"{filename}: {mime_type}")
```

The returned mappings depend on the Python environment and its MIME database.

# 🗁 Testing Text MIME Types

Use `curl` to inspect the HTTP response headers.

```bash
# Inspect response headers
curl -I https://example.com/

# Display response headers and body
curl -i https://example.com/

# Request a plain-text representation
curl -H "Accept: text/plain" https://example.com/api/status

# Inspect a specific resource
curl -I https://example.com/assets/styles.css
```

Look for the response header:

```http
Content-Type: text/css
```

A server may return a different media type depending on the resource, content negotiation, or its configuration.

# 🗁 Common Problems and Troubleshooting

**Problem: Browser downloads a text resource instead of displaying it**

Possible causes:

* The server returns an unexpected `Content-Type`.
* The response includes `Content-Disposition: attachment`.
* The resource is intentionally configured for download.

Check:

```bash
curl -I https://example.com/document.txt
```

**Problem: CSS file does not load**

Possible causes:

* Incorrect stylesheet URL.
* Missing static file.
* Incorrect MIME configuration.
* HTTP error response.
* Browser security policy restrictions.

Check:

```bash
curl -I https://example.com/assets/styles.css
```

Expected media type:

```http
Content-Type: text/css
```

**Problem: JavaScript module fails to load**

Module scripts require a valid JavaScript MIME type. A server returning `text/plain` or `application/octet-stream` for a JavaScript module can cause browsers to reject it.

Check:

```bash
curl -I https://example.com/assets/app.js
```

Expected media type:

```http
Content-Type: text/javascript
```

**Problem: Special characters display incorrectly**

Possible causes:

* Incorrect character encoding.
* Missing or incorrect `charset` declaration.
* Incorrect byte conversion.
* Inconsistent encoding between the file and server response.

Recommended response header:

```http
Content-Type: text/plain; charset=UTF-8
```

**Problem: CSV data appears incorrectly in a spreadsheet**

Possible causes:

* Incorrect delimiter.
* Incorrect quoting or escaping.
* Character encoding mismatch.
* Spreadsheet-specific import behavior.

Check the CSV structure and encoding before changing the MIME type.

# 🗁 Best Practices

* Use the correct registered MIME type for each resource.
* Prefer UTF-8 for modern text content.
* Configure web servers with accurate MIME mappings.
* Use `text/plain` for unformatted textual content.
* Use `text/html` for HTML documents.
* Use `text/css` for stylesheets.
* Use `text/javascript` for JavaScript resources.
* Use `text/csv` for CSV data.
* Do not assume that a file extension guarantees its content format.
* Avoid using `text/plain` as a universal substitute for all text-based formats.
* Set `X-Content-Type-Options: nosniff` where appropriate.
* Validate untrusted uploaded files independently of their declared MIME types.

# 🗁 Quick Reference

| MIME Type | Common Extension | Typical Purpose |
|---|---|---|
| `text/plain` | `.txt` | Plain text |
| `text/html` | `.html`, `.htm` | Web documents |
| `text/css` | `.css` | Stylesheets |
| `text/javascript` | `.js`, `.mjs` | JavaScript |
| `text/csv` | `.csv` | Tabular data |
| `text/xml` | `.xml` | XML documents |
| `text/markdown` | `.md` | Markdown documents |
| `text/calendar` | `.ics` | Calendar data |
| `text/tab-separated-values` | `.tsv` | Tabular data |
| `text/vcard` | `.vcf` | Contact information |
| `text/rtf` | `.rtf` | Rich text documents |
| `text/event-stream` | — | Server-Sent Events |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 6657 – Update to MIME regarding Charset Parameter Handling](https://www.rfc-editor.org/rfc/rfc6657)
* [RFC 7111 – CSV Media Type Parameters](https://www.rfc-editor.org/rfc/rfc7111)
* [RFC 7303 – XML Media Types](https://www.rfc-editor.org/rfc/rfc7303)
* [RFC 4180 – Common Format and MIME Type for CSV Files](https://www.rfc-editor.org/rfc/rfc4180)
* [RFC 8259 – The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
* [WHATWG – MIME Sniffing Standard](https://mimesniff.spec.whatwg.org/)
* [MDN – MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [MDN – Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
