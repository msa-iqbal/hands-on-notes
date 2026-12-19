# Font MIME Types

Font MIME types identify font resources delivered through web servers, content delivery networks (CDNs), application servers, and local development environments.

Web browsers use font files to render text with specific typefaces, weights, styles, and glyph sets.

Common font formats include:

* WOFF — Web Open Font Format.
* WOFF2 — Web Open Font Format 2.
* TTF — TrueType Font.
* OTF — OpenType Font.
* EOT — Embedded OpenType.
* Collection formats such as TTC and OTC.

The top-level MIME type for modern web fonts is generally:

```text
font
```

A complete font media type follows this structure:

```text
font/subtype
```

However, some older font formats and compatibility mappings use the `application` or `application/vnd` top-level type.

# 🗁 Common Font MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `font/woff` | `.woff` | Web Open Font Format |
| `font/woff2` | `.woff2` | Web Open Font Format 2 |
| `font/ttf` | `.ttf` | TrueType Font |
| `font/otf` | `.otf` | OpenType Font |
| `font/collection` | `.ttc`, `.otc` | Font collection |
| `application/vnd.ms-fontobject` | `.eot` | Embedded OpenType |
| `application/font-woff` | `.woff` | Historical WOFF mapping |
| `application/x-font-ttf` | `.ttf` | Legacy TrueType mapping |
| `application/x-font-opentype` | `.otf` | Legacy OpenType mapping |
| `application/x-font-woff` | `.woff` | Legacy WOFF mapping |
| `application/x-font-woff2` | `.woff2` | Non-standard legacy mapping |

For modern web deployments, prefer the registered `font/*` media types where available. Legacy `application/x-font-*` mappings may still appear in older server configurations.

# 🗁 WOFF — Web Open Font Format

WOFF is a font format designed for web distribution.

File extension:

```text
.woff
```

MIME type:

```text
font/woff
```

WOFF packages font data with metadata and compression, making it suitable for browser delivery.

Common characteristics:

* Designed for web font distribution.
* Supports TrueType and OpenType font data.
* Includes optional metadata.
* Supported by modern browsers.
* Usually smaller than equivalent uncompressed font files.

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: font/woff
```

CSS usage:

```css
@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-sans.woff") format("woff");
    font-weight: 400;
    font-style: normal;
}
```

# 🗁 WOFF2 — Web Open Font Format 2

WOFF2 is the successor to WOFF and is generally preferred for modern web font delivery.

File extension:

```text
.woff2
```

MIME type:

```text
font/woff2
```

WOFF2 uses Brotli-based compression and additional font-specific transformations to reduce file size.

Advantages:

* Better compression than WOFF in typical use.
* Faster font delivery for many web applications.
* Designed specifically for web distribution.
* Supported by modern browsers.
* Reduces bandwidth consumption.

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: font/woff2
```

CSS usage:

```css
@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-sans.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
}
```

When both WOFF2 and WOFF versions are available, browsers can use the format they support.

```css
@font-face {
    font-family: "Example Sans";
    src:
        url("/fonts/example-sans.woff2") format("woff2"),
        url("/fonts/example-sans.woff") format("woff");
    font-weight: 400;
    font-style: normal;
}
```

# 🗁 TTF — TrueType Font

TrueType is a font format originally developed by Apple and later widely adopted across operating systems.

File extension:

```text
.ttf
```

Modern MIME type:

```text
font/ttf
```

Common characteristics:

* Supports scalable vector outlines.
* Includes hinting information for rasterization.
* Widely supported by operating systems and font tools.
* Commonly used for desktop and application fonts.

Example CSS:

```css
@font-face {
    font-family: "Example Serif";
    src: url("/fonts/example-serif.ttf") format("truetype");
    font-weight: 400;
    font-style: normal;
}
```

TTF is widely supported, but WOFF2 is generally a better choice for web delivery when available.

# 🗁 OTF — OpenType Font

OpenType is a font format developed through collaboration between Microsoft and Adobe.

File extension:

```text
.otf
```

Modern MIME type:

```text
font/otf
```

OpenType supports advanced typographic features, including:

* Ligatures.
* Kerning.
* Alternate glyphs.
* Multiple language scripts.
* Advanced character substitutions.
* Variable font capabilities.

Example CSS:

```css
@font-face {
    font-family: "Example Display";
    src: url("/fonts/example-display.otf") format("opentype");
    font-weight: 400;
    font-style: normal;
}
```

OpenType fonts may contain either TrueType outlines or CFF/CFF2 outlines. The `.otf` extension alone does not describe every internal font technology.

# 🗁 Font Collection — font/collection

Font collection files package multiple fonts into a single resource.

Common extensions:

```text
.ttc
.otc
```

MIME type:

```text
font/collection
```

Font collections can contain multiple related font faces, such as:

* Different weights.
* Different styles.
* Multiple typefaces.
* Regional or language-specific variants.

Collection formats help group related fonts into a shared file.

# 🗁 EOT — Embedded OpenType

EOT is a legacy font format developed for web font embedding, historically associated with Internet Explorer.

File extension:

```text
.eot
```

MIME type:

```text
application/vnd.ms-fontobject
```

EOT is primarily relevant to older browser compatibility.

Modern web applications should generally use WOFF2 and, where needed, WOFF rather than introducing EOT dependencies.

# 🗁 Font MIME Types in CSS

The `@font-face` rule allows websites to load external font files.

Basic example:

```css
@font-face {
    font-family: "My Web Font";
    src: url("/fonts/my-font.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
}

body {
    font-family: "My Web Font", sans-serif;
}
```

A font declaration can define multiple properties:

| Property | Purpose |
|---|---|
| `font-family` | Internal name used by CSS |
| `src` | Font resource location and format |
| `font-weight` | Supported font weight |
| `font-style` | Normal, italic, or oblique style |
| `font-stretch` | Width characteristics |
| `font-display` | Controls font rendering behavior during loading |
| `unicode-range` | Restricts the characters served by a font resource |

# 🗁 Font Weights and Styles

A font family may contain several weights and styles.

Common font weights:

| Weight | Name |
|---|---|
| `100` | Thin |
| `200` | Extra Light |
| `300` | Light |
| `400` | Regular |
| `500` | Medium |
| `600` | Semi Bold |
| `700` | Bold |
| `800` | Extra Bold |
| `900` | Black |

Example:

```css
@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-regular.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
}

@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-bold.woff2") format("woff2");
    font-weight: 700;
    font-style: normal;
}

@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-italic.woff2") format("woff2");
    font-weight: 400;
    font-style: italic;
}

body {
    font-family: "Example Sans", sans-serif;
    font-weight: 400;
}

strong {
    font-weight: 700;
}

em {
    font-style: italic;
}
```

The browser selects the closest available font face for the requested weight and style.

# 🗁 Variable Fonts

Variable fonts contain multiple design variations within a single font file.

They can support continuous ranges of properties such as:

* Weight.
* Width.
* Slant.
* Optical size.

Example:

```css
@font-face {
    font-family: "Variable Sans";
    src: url("/fonts/variable-sans.woff2") format("woff2");
    font-weight: 100 900;
    font-style: normal;
}

body {
    font-family: "Variable Sans", sans-serif;
    font-weight: 450;
}
```

A variable font can reduce the number of separate font files required by an application.

The available axes depend on the specific font file.

# 🗁 Font Display Behavior

The `font-display` descriptor controls how a browser handles text while a web font is loading.

Common values:

| Value | Behavior |
|---|---|
| `auto` | Browser chooses the display strategy |
| `block` | Uses a short invisible text period before fallback behavior |
| `swap` | Displays fallback text immediately and swaps when the font loads |
| `fallback` | Uses a short block period followed by a limited swap period |
| `optional` | Allows the browser to decide whether to use the downloaded font |

Example:

```css
@font-face {
    font-family: "Example Sans";
    src: url("/fonts/example-sans.woff2") format("woff2");
    font-display: swap;
}
```

`swap` is commonly used to keep text readable while a custom font downloads.

# 🗁 Font Preloading

Critical fonts can be preloaded to improve rendering performance.

Example:

```html
<link
    rel="preload"
    href="/fonts/example-sans.woff2"
    as="font"
    type="font/woff2"
    crossorigin
/>
```

Important considerations:

* Preload only fonts needed early in the page lifecycle.
* Use the correct `type` value.
* Include `crossorigin` for font preloads, including same-origin resources.
* Avoid preloading every font weight and style.
* Ensure the URL matches the resource referenced by CSS.

Unnecessary preloads can compete with more important resources for network bandwidth.

# 🗁 CORS and Cross-Origin Font Loading

Browsers apply cross-origin restrictions to web font resources.

If fonts are hosted on another domain or CDN, the server may need to provide appropriate CORS headers.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: font/woff2
Access-Control-Allow-Origin: https://example.com
```

For public font resources, a server may allow all origins:

```http
Access-Control-Allow-Origin: *
```

Use an appropriate origin policy for the application's security requirements.

Example Nginx configuration:

```nginx
location ~* \.(woff2|woff|ttf|otf)$ {
    add_header Access-Control-Allow-Origin "*" always;
}
```

For restricted resources, replace the wildcard with an explicit trusted origin and configure credential handling correctly if required.

# 🗁 MIME Types in Nginx

Nginx uses MIME mappings to determine the `Content-Type` header for static resources.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    types {
        font/woff2 woff2;
        font/woff woff;
        font/ttf ttf;
        font/otf otf;
        font/collection ttc otc;
        application/vnd.ms-fontobject eot;
    }

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;
    }
}
```

The example explicitly defines common font mappings. Check the existing `mime.types` file before adding entries to avoid duplicate or conflicting mappings.

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Inspect a font response:

```bash
curl -I https://example.com/fonts/example-sans.woff2
```

Expected header:

```http
Content-Type: font/woff2
```

# 🗁 MIME Types in Apache

Apache HTTP Server can map font extensions using `mod_mime`.

Example configuration:

```apache
AddType font/woff2 .woff2
AddType font/woff .woff
AddType font/ttf .ttf
AddType font/otf .otf
AddType font/collection .ttc .otc
AddType application/vnd.ms-fontobject .eot
```

These directives can be placed in the main server configuration or an appropriate `.htaccess` file when overrides are enabled.

Verify that `mod_mime` is enabled and that the configuration is valid before reloading Apache.

# 🗁 MIME Types in Node.js

A Node.js application can use the `mime-types` package to map font extensions to media types.

Install:

```bash
npm install mime-types
```

Example:

```javascript
import mime from "mime-types";

const fonts = [
    "example.woff2",
    "example.woff",
    "example.ttf",
    "example.otf",
    "example.eot"
];

for (const filename of fonts) {
    console.log(filename, mime.lookup(filename));
}
```

Example output may include:

```text
example.woff2 font/woff2
example.woff font/woff
example.ttf font/ttf
example.otf font/otf
example.eot application/vnd.ms-fontobject
```

Actual mappings depend on the installed package and its MIME database.

# 🗁 MIME Types in Python

Python's `mimetypes` module can identify font MIME types from file extensions.

Example:

```python
import mimetypes

fonts = [
    "example.woff2",
    "example.woff",
    "example.ttf",
    "example.otf",
    "example.eot"
]

for filename in fonts:
    mime_type, encoding = mimetypes.guess_type(filename)
    print(f"{filename}: {mime_type}")
```

Example output depends on the Python version and operating-system MIME database.

For a specific deployment, verify the actual mapping rather than assuming every environment returns identical results.

# 🗁 Testing Font MIME Types

Use `curl` to inspect response headers:

```bash
curl -I https://example.com/fonts/example.woff2
```

Check only the `Content-Type` header:

```bash
curl -sI https://example.com/fonts/example.woff2 \
    | grep -i '^content-type:'
```

Expected:

```text
Content-Type: font/woff2
```

Inspect the actual file:

```bash
file --mime-type example.woff2
```

The result should identify a font-related media type, although local MIME databases may use legacy mappings.

# 🗁 Troubleshooting Font MIME Types

**Problem: Font fails to load**

Possible causes:

* Incorrect font URL.
* Missing font file.
* Incorrect `Content-Type`.
* CORS restrictions.
* Unsupported font format.
* Browser cache containing an outdated resource.
* Invalid font file.

Check the browser developer tools:

1. Open the Network panel.
2. Reload the page.
3. Filter requests by Font.
4. Inspect the font request.
5. Check its HTTP status and response headers.
6. Review browser console errors.

**Problem: Browser reports an incorrect MIME type**

Check the response:

```bash
curl -I https://example.com/fonts/example.woff2
```

For WOFF2, the expected type is:

```http
Content-Type: font/woff2
```

Correct the server MIME mapping if necessary.

**Problem: CORS error while loading a font**

Inspect the response:

```bash
curl -I \
    -H "Origin: https://example.com" \
    https://cdn.example.net/fonts/example.woff2
```

Check whether the server returns an appropriate `Access-Control-Allow-Origin` header.

**Problem: Font loads but text looks incorrect**

Possible causes:

* Wrong font family name.
* Incorrect `font-weight` declaration.
* Missing italic font face.
* Missing glyphs for the selected language.
* Incorrect font file.
* Browser selecting a fallback font.

Inspect the CSS `@font-face` declarations and confirm that the font contains the required character coverage.

**Problem: Font appears slowly**

Possible improvements:

* Use WOFF2 where supported.
* Enable suitable caching.
* Preload only critical fonts.
* Reduce unnecessary font weights.
* Use `font-display: swap`.
* Serve fonts through an efficient CDN.
* Subset fonts when language and glyph requirements are well understood.

# 🗁 Font MIME Type Best Practices

* Prefer WOFF2 for modern web applications.
* Use WOFF as a fallback when older browser support is required.
* Use accurate `Content-Type` headers.
* Avoid unnecessary legacy font formats.
* Configure CORS for cross-origin font delivery.
* Use long-lived caching for versioned font assets.
* Preload only critical fonts.
* Define correct font weights and styles.
* Use `font-display` deliberately.
* Verify that fonts include required language glyphs.
* Avoid downloading multiple unnecessary font families.
* Keep font licenses and redistribution requirements in mind.

# 🗁 Quick Reference

| Format | Extension | MIME Type | Typical Use |
|---|---|---|---|
| WOFF2 | `.woff2` | `font/woff2` | Modern web fonts |
| WOFF | `.woff` | `font/woff` | Web fonts |
| TrueType | `.ttf` | `font/ttf` | Desktop and web fonts |
| OpenType | `.otf` | `font/otf` | Desktop and web fonts |
| Font Collection | `.ttc`, `.otc` | `font/collection` | Multiple related font faces |
| Embedded OpenType | `.eot` | `application/vnd.ms-fontobject` | Legacy web compatibility |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 8081 – The `font` Top-Level Media Type](https://www.rfc-editor.org/rfc/rfc8081)
* [W3C – CSS Fonts Module Level 4](https://www.w3.org/TR/css-fonts-4/)
* [W3C – Web Open Font Format (WOFF) 1.0](https://www.w3.org/TR/WOFF/)
* [W3C – WOFF File Format 2.0](https://www.w3.org/TR/WOFF2/)
* [MDN – @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)
* [MDN – font-display](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display)
* [MDN – Font Loading](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_fonts)
* [MDN – CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [Google Fonts – Knowledge](https://fonts.google.com/knowledge)
