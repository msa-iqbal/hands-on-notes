# Image MIME Types

Image MIME types identify the format of image resources exchanged between browsers, web servers, APIs, applications, and storage systems.

The top-level media type for image content is:

```text
image
```

A complete image media type follows this structure:

```text
image/subtype
```

Examples:

* `image/jpeg` — JPEG images.
* `image/png` — PNG images.
* `image/gif` — GIF images.
* `image/svg+xml` — SVG vector graphics.
* `image/webp` — WebP images.
* `image/avif` — AVIF images.
* `image/bmp` — Bitmap images.
* `image/tiff` — TIFF images.
* `image/x-icon` — ICO icon files.

# 🗁 Common Image MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `image/jpeg` | `.jpg`, `.jpeg` | JPEG compressed images |
| `image/png` | `.png` | Portable Network Graphics |
| `image/gif` | `.gif` | Graphics Interchange Format |
| `image/webp` | `.webp` | WebP image format |
| `image/avif` | `.avif` | AV1 Image File Format |
| `image/svg+xml` | `.svg` | Scalable Vector Graphics |
| `image/bmp` | `.bmp` | Bitmap images |
| `image/tiff` | `.tif`, `.tiff` | Tagged Image File Format |
| `image/x-icon` | `.ico` | Icon files |
| `image/vnd.microsoft.icon` | `.ico` | Microsoft icon media type |
| `image/apng` | `.apng` | Animated Portable Network Graphics |
| `image/heic` | `.heic` | High Efficiency Image Container |
| `image/heif` | `.heif` | High Efficiency Image File Format |
| `image/jxl` | `.jxl` | JPEG XL |
| `image/avif` | `.avif` | AVIF images |
| `image/vnd.adobe.photoshop` | `.psd` | Adobe Photoshop document format |
| `image/x-portable-pixmap` | `.ppm` | Portable Pixmap |
| `image/x-portable-graymap` | `.pgm` | Portable Graymap |
| `image/x-portable-bitmap` | `.pbm` | Portable Bitmap |
| `image/x-portable-anymap` | `.pnm` | Portable Anymap |

The IANA Media Types Registry is the authoritative reference for registered media types. Some formats also have historical or implementation-specific MIME aliases.

# 🗁 JPEG — image/jpeg

JPEG is a widely used raster image format designed for photographic images.

Common characteristics:

* Lossy compression.
* Small file sizes for photographs.
* Broad browser and application support.
* Does not support transparency.
* Commonly used for website images and digital photography.

File extensions:

```text
.jpg
.jpeg
```

MIME type:

```text
image/jpeg
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 125000
```

HTML usage:

```html
<img
  src="/images/photo.jpg"
  alt="Landscape photograph"
>
```

JPEG is suitable for photographs where reducing file size is important and some compression loss is acceptable.

# 🗁 PNG — image/png

PNG is a lossless raster image format that supports transparency.

Common characteristics:

* Lossless compression.
* Supports alpha transparency.
* Suitable for logos, screenshots, and interface graphics.
* Supports indexed and true-color images.
* Often produces larger files than JPEG for photographs.

File extension:

```text
.png
```

MIME type:

```text
image/png
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/png
```

HTML usage:

```html
<img
  src="/images/logo.png"
  alt="Company logo"
>
```

PNG is particularly useful when image quality and transparency are important.

# 🗁 GIF — image/gif

GIF is a bitmap image format that supports simple animation and indexed color.

Common characteristics:

* Supports animation.
* Supports transparency with a single transparent palette entry.
* Uses lossless LZW compression for indexed image data.
* Limited to a palette of up to 256 colors per frame.
* Commonly used for simple animations.

File extension:

```text
.gif
```

MIME type:

```text
image/gif
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/gif
```

HTML usage:

```html
<img
  src="/images/animation.gif"
  alt="Animated illustration"
>
```

GIF is useful for simple animations, but modern formats may provide better compression and visual quality.

# 🗁 WebP — image/webp

WebP is an image format developed by Google for efficient web delivery.

Common characteristics:

* Supports lossy and lossless compression.
* Supports transparency.
* Supports animation.
* Often produces smaller files than JPEG and PNG at comparable visual quality.
* Supported by modern browsers.

File extension:

```text
.webp
```

MIME type:

```text
image/webp
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/webp
```

HTML usage:

```html
<img
  src="/images/photo.webp"
  alt="Optimized photograph"
>
```

WebP is a useful choice for reducing image transfer sizes in web applications.

# 🗁 AVIF — image/avif

AVIF is an image format based on the AV1 video coding technology.

Common characteristics:

* High compression efficiency.
* Supports lossy and lossless image encoding.
* Supports transparency.
* Supports high dynamic range.
* Supports animation.
* Can provide smaller files than many traditional image formats.

File extension:

```text
.avif
```

MIME type:

```text
image/avif
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/avif
```

HTML usage:

```html
<img
  src="/images/photo.avif"
  alt="AVIF image"
>
```

AVIF is useful for image optimization when the target browsers and processing tools support it.

# 🗁 SVG — image/svg+xml

SVG is an XML-based vector graphics format.

Unlike raster formats, SVG represents graphics using shapes, paths, text, and other vector elements.

Common characteristics:

* Resolution-independent rendering.
* Scales without pixelation.
* Supports paths, shapes, gradients, and text.
* Can be styled using CSS.
* Can include scripting and external references.
* Suitable for logos, icons, and diagrams.

File extension:

```text
.svg
```

MIME type:

```text
image/svg+xml
```

Example SVG:

```xml
<svg
  xmlns="http://www.w3.org/2000/svg"
  width="200"
  height="100"
  viewBox="0 0 200 100"
>
  <rect
    width="200"
    height="100"
    fill="#2563eb"
  />

  <text
    x="100"
    y="58"
    font-size="20"
    fill="white"
    text-anchor="middle"
  >
    SVG
  </text>
</svg>
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/svg+xml
```

HTML usage:

```html
<img
  src="/images/logo.svg"
  alt="Company logo"
>
```

SVG can also be embedded inline in HTML or referenced as an external resource.

**SVG security considerations**

SVG supports features that can introduce security risks when untrusted SVG content is handled incorrectly.

* Validate and sanitize untrusted SVG files.
* Avoid injecting untrusted SVG markup into the DOM.
* Apply an appropriate Content Security Policy.
* Consider serving untrusted SVG files from a separate origin.
* Do not assume SVG is harmless merely because it is an image format.

# 🗁 BMP — image/bmp

BMP is a raster image format traditionally associated with Microsoft Windows.

Common characteristics:

* Supports several color depths.
* Often stores uncompressed pixel data.
* Can produce relatively large files.
* Commonly used in Windows-related applications and legacy workflows.

File extension:

```text
.bmp
```

MIME type:

```text
image/bmp
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/bmp
```

BMP is generally less suitable for optimized web delivery than modern compressed formats.

# 🗁 TIFF — image/tiff

TIFF is a flexible image format commonly used in professional imaging and document workflows.

Common characteristics:

* Supports high-quality image storage.
* Supports multiple compression methods.
* Can store multiple pages or images.
* Used in scanning, publishing, and archival workflows.
* Supports several color spaces and image configurations.

File extensions:

```text
.tif
.tiff
```

MIME type:

```text
image/tiff
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/tiff
```

TIFF is useful for high-quality image workflows, but browser support for displaying TIFF images directly is not as universal as JPEG or PNG.

# 🗁 ICO — image/x-icon

ICO is a Windows icon container format commonly used for website favicons and application icons.

File extension:

```text
.ico
```

Common MIME types:

```text
image/x-icon
image/vnd.microsoft.icon
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/x-icon
```

HTML usage:

```html
<link
  rel="icon"
  href="/favicon.ico"
  sizes="any"
>
```

ICO files can contain multiple icon images at different dimensions and color depths.

# 🗁 APNG — image/apng

APNG is an extension of the PNG format that supports animation.

Common characteristics:

* Supports animated frames.
* Supports alpha transparency.
* Retains PNG-style lossless image capabilities.
* Can provide higher color depth than GIF.

File extension:

```text
.apng
```

MIME type:

```text
image/apng
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/apng
```

APNG is useful when animation and transparency are required without GIF's color limitations.

# 🗁 HEIF and HEIC

HEIF is a container format for storing images and image sequences. HEIC commonly refers to HEIF content encoded using HEVC.

Common characteristics:

* Efficient image compression.
* Can store high-quality photographs.
* Supports image sequences.
* Can store additional image metadata.
* Commonly used in mobile photography workflows.

File extensions:

```text
.heif
.heic
```

Common MIME types:

```text
image/heif
image/heic
```

These formats are useful for efficient image storage, although browser and application support varies.

# 🗁 JPEG XL — image/jxl

JPEG XL is a modern image format designed for efficient compression and high-quality image representation.

Common characteristics:

* Supports lossy and lossless compression.
* Supports high bit depths.
* Supports transparency.
* Supports animation and image sequences.
* Supports progressive decoding.

File extension:

```text
.jxl
```

MIME type:

```text
image/jxl
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/jxl
```

Check target browser and application support before using JPEG XL as the only image format.

# 🗁 Raster vs Vector Images

Image formats can be broadly classified as raster or vector formats.

| Feature | Raster | Vector |
|---|---|---|
| Representation | Pixels | Mathematical shapes and paths |
| Scaling | Can become pixelated | Resolution-independent |
| Typical formats | JPEG, PNG, GIF, WebP | SVG |
| Best suited for | Photographs and detailed images | Logos, icons, illustrations |
| Editing | Pixel-level editing | Object and path editing |

Example:

```text
Raster:
JPEG, PNG, GIF, WebP, AVIF, BMP

Vector:
SVG
```

# 🗁 Image MIME Types in HTML

HTML provides several elements and attributes for using image resources.

**Standard image**

```html
<img
  src="/images/photo.jpg"
  alt="Example photograph"
  width="800"
  height="600"
>
```

**Responsive image**

```html
<img
  src="/images/photo-800.webp"
  srcset="
    /images/photo-400.webp 400w,
    /images/photo-800.webp 800w,
    /images/photo-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 800px"
  alt="Responsive photograph"
>
```

**Multiple image formats**

```html
<picture>
  <source
    srcset="/images/photo.avif"
    type="image/avif"
  >

  <source
    srcset="/images/photo.webp"
    type="image/webp"
  >

  <img
    src="/images/photo.jpg"
    alt="Landscape photograph"
  >
</picture>
```

The browser selects a supported source from the available alternatives.

**SVG image**

```html
<img
  src="/images/logo.svg"
  alt="Application logo"
>
```

# 🗁 Image MIME Types in HTTP

The HTTP `Content-Type` header identifies the media type of an image response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 45210
Cache-Control: public, max-age=31536000, immutable

[Binary image data]
```

Important headers:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the image media type |
| `Content-Length` | Indicates the message content length when applicable |
| `Cache-Control` | Controls caching behavior |
| `ETag` | Provides a representation validator |
| `Last-Modified` | Indicates when the resource was last modified |
| `Content-Disposition` | Suggests inline display or download behavior |

# 🗁 Image MIME Types in Nginx

Nginx uses MIME mappings to identify image file types.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;

        location /images/ {
            try_files $uri =404;

            expires 30d;
            add_header Cache-Control "public";
        }
    }
}
```

Inspect image MIME mappings:

```bash
grep 'image/' /etc/nginx/mime.types
```

Check configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

The actual mappings depend on the installed MIME configuration file.

# 🗁 Image MIME Types in Apache

Apache HTTP Server uses `mod_mime` to associate image file extensions with media types.

Example configuration:

```apache
AddType image/jpeg .jpg .jpeg
AddType image/png .png
AddType image/gif .gif
AddType image/webp .webp
AddType image/avif .avif
AddType image/svg+xml .svg
AddType image/bmp .bmp
AddType image/tiff .tif .tiff
AddType image/x-icon .ico
AddType image/apng .apng
AddType image/jxl .jxl
```

These directives can be configured in the main server configuration or an appropriate `.htaccess` file when overrides are enabled.

# 🗁 Image MIME Types in Node.js

A Node.js HTTP server can serve an image with an explicit MIME type.

```javascript
import { createServer } from "node:http";
import { readFile } from "node:fs/promises";

const server = createServer(async (request, response) => {
    try {
        const image = await readFile("./public/logo.png");

        response.writeHead(200, {
            "Content-Type": "image/png",
            "Content-Length": image.length
        });

        response.end(image);
    } catch {
        response.writeHead(404, {
            "Content-Type": "text/plain; charset=UTF-8"
        });

        response.end("Image not found");
    }
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

For production applications, use appropriate routing, file validation, caching, and error handling rather than hardcoding a single image path.

# 🗁 Image MIME Types in Python

Python provides the `mimetypes` module for mapping filenames to media types.

```python
import mimetypes

files = [
    "photo.jpg",
    "logo.png",
    "animation.gif",
    "banner.webp",
    "illustration.svg",
    "image.avif",
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)

    print(f"{filename}: {mime_type}")
```

Example output may include:

```text
photo.jpg: image/jpeg
logo.png: image/png
animation.gif: image/gif
banner.webp: image/webp
illustration.svg: image/svg+xml
```

The exact results depend on the Python version and its MIME database.

# 🗁 Image MIME Type Detection on Linux

The `file` command can inspect file content and identify common image formats.

```bash
# Identify image format
file photo.jpg

# Display MIME type
file --mime-type photo.jpg

# Inspect all images in a directory
file --mime-type images/*
```

Example output:

```text
photo.jpg: image/jpeg
logo.png: image/png
banner.webp: image/webp
```

Unlike extension-based lookup, file-signature inspection can identify the actual format even when a file has an incorrect extension.

# 🗁 Image Optimization Best Practices

* Choose an image format appropriate to the content.
* Use AVIF or WebP where supported and beneficial.
* Use JPEG for photographic images when appropriate.
* Use PNG when lossless quality or transparency is required.
* Use SVG for suitable vector graphics.
* Compress images before deployment.
* Generate responsive image sizes.
* Use descriptive filenames and meaningful alternative text.
* Specify image dimensions to reduce layout shifts.
* Use lazy loading for non-critical below-the-fold images.
* Use appropriate caching headers for static assets.
* Avoid serving unnecessarily large images.
* Preserve important image metadata when required.
* Test image rendering across target browsers and devices.

Example:

```html
<img
  src="/images/product.webp"
  alt="Wireless keyboard"
  width="800"
  height="600"
  loading="lazy"
  decoding="async"
>
```

# 🗁 Image MIME Type Security

Image files can contain malformed data, unexpected content, or malicious payloads targeting vulnerable image-processing software.

Recommended practices:

* Validate image formats using content inspection.
* Do not trust client-provided MIME types.
* Restrict accepted image formats.
* Enforce maximum file-size and image-dimension limits.
* Decode and re-encode uploaded images when appropriate.
* Keep image-processing libraries updated.
* Store uploaded files safely.
* Prevent untrusted uploads from being executed as application code.
* Sanitize SVG files or isolate them from trusted application content.
* Serve files with the correct `Content-Type`.
* Use `X-Content-Type-Options: nosniff` where appropriate.

Example response headers:

```http
Content-Type: image/png
X-Content-Type-Options: nosniff
```

# 🗁 Troubleshooting Image MIME Types

**Problem: Browser downloads an image instead of displaying it**

Check:

```bash
curl -I https://example.com/images/photo.png
```

Expected response:

```http
Content-Type: image/png
```

Also inspect whether the response includes:

```http
Content-Disposition: attachment
```

**Problem: Image displays as a broken resource**

Possible causes:

* Incorrect image URL.
* Missing file.
* Incorrect MIME mapping.
* Invalid image data.
* Unsupported image format.
* Server permissions.
* HTTP access restrictions.

Check the resource:

```bash
curl -I https://example.com/images/photo.webp
```

**Problem: SVG image is not rendered**

Check:

* The file contains valid SVG markup.
* The response uses `image/svg+xml`.
* The SVG has the correct XML namespace.
* Browser console errors.
* Content Security Policy restrictions.

**Problem: Image appears with incorrect colors or quality**

Possible causes:

* Lossy compression artifacts.
* Incorrect color profile handling.
* Unsupported image features.
* Image conversion problems.
* Incorrect source image.

**Problem: New image format does not work in some browsers**

Provide a fallback using the HTML `picture` element.

```html
<picture>
  <source
    srcset="/images/photo.avif"
    type="image/avif"
  >

  <source
    srcset="/images/photo.webp"
    type="image/webp"
  >

  <img
    src="/images/photo.jpg"
    alt="Example photograph"
  >
</picture>
```

# 🗁 Quick Reference

| Format | MIME Type | Raster / Vector | Transparency | Animation |
|---|---|---|---|---|
| JPEG | `image/jpeg` | Raster | No | No |
| PNG | `image/png` | Raster | Yes | No |
| GIF | `image/gif` | Raster | Limited | Yes |
| WebP | `image/webp` | Raster | Yes | Yes |
| AVIF | `image/avif` | Raster | Yes | Yes |
| SVG | `image/svg+xml` | Vector | Yes | Yes, through supported SVG features |
| BMP | `image/bmp` | Raster | Format-dependent | No |
| TIFF | `image/tiff` | Raster | Format-dependent | Not commonly used for animation |
| ICO | `image/x-icon` | Raster | Format-dependent | No |
| APNG | `image/apng` | Raster | Yes | Yes |
| HEIC | `image/heic` | Raster | Format-dependent | Image sequences supported |
| HEIF | `image/heif` | Raster | Format-dependent | Image sequences supported |
| JPEG XL | `image/jxl` | Raster | Yes | Yes |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [MDN – Image File Type and Format Guide](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Image_types)
* [MDN – The Picture Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture)
* [MDN – The Img Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [W3C – Scalable Vector Graphics (SVG)](https://www.w3.org/TR/SVG2/)
* [Google Developers – WebP](https://developers.google.com/speed/webp)
* [AVIF – AOMedia](https://aomedia.org/av1-features/get-started-av1/)
* [JPEG XL – Official Website](https://jpeg.org/jpegxl/)
