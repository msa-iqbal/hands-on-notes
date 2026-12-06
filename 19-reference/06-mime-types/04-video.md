# Video MIME Types

Video MIME types identify video resources exchanged between browsers, web servers, APIs, media platforms, and applications.

The top-level media type for video content is:

```text
video
```

A complete video media type follows this structure:

```text
video/subtype
```

Examples:

* `video/mp4` — MPEG-4 video.
* `video/webm` — WebM video.
* `video/ogg` — Ogg video.
* `video/mpeg` — MPEG video.
* `video/quicktime` — QuickTime video.
* `video/x-msvideo` — AVI video.
* `video/x-matroska` — Matroska video.
* `video/3gpp` — 3GPP video.
* `video/3gpp2` — 3GPP2 video.
* `video/x-ms-wmv` — Windows Media Video.

MIME types allow clients and servers to identify video representations and determine how they should be handled.

# 🗁 Common Video MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `video/mp4` | `.mp4` | MPEG-4 video container |
| `video/webm` | `.webm` | WebM video container |
| `video/ogg` | `.ogv`, `.ogg` | Ogg video container |
| `video/mpeg` | `.mpeg`, `.mpg` | MPEG video |
| `video/quicktime` | `.mov` | Apple QuickTime container |
| `video/x-msvideo` | `.avi` | Audio Video Interleave |
| `video/x-matroska` | `.mkv` | Matroska video container |
| `video/3gpp` | `.3gp` | 3GPP multimedia |
| `video/3gpp2` | `.3g2` | 3GPP2 multimedia |
| `video/x-ms-wmv` | `.wmv` | Windows Media Video |
| `video/x-flv` | `.flv` | Flash Video |
| `video/mp2t` | `.ts` | MPEG-2 Transport Stream |
| `video/mp2p` | `.m2p` | MPEG-2 Program Stream |
| `video/vnd.avi` | `.avi` | Registered AVI media type |
| `video/vnd.dlna.mpeg-tts` | `.m2ts`, `.ts` | MPEG transport stream profile |
| `video/vnd.rn-realvideo` | `.rv` | RealVideo |
| `video/x-f4v` | `.f4v` | Flash MP4 video |
| `video/x-m4v` | `.m4v` | MPEG-4 video variant |
| `video/x-mng` | `.mng` | Multiple-image network graphics |
| `video/x-nsv` | `.nsv` | Nullsoft Streaming Video |

Some entries are legacy or vendor-specific media types. For production systems, prefer registered media types where applicable and verify the mappings used by the target environment.

# 🗁 MP4 — video/mp4

MP4 is a widely used multimedia container based on the ISO Base Media File Format.

It can contain video, audio, subtitles, and metadata.

Common characteristics:

* Broad browser and device compatibility.
* Supports different video and audio codecs.
* Commonly uses H.264 video and AAC audio.
* Supports metadata and subtitles.
* Suitable for web streaming and downloadable media.

File extension:

```text
.mp4
```

MIME type:

```text
video/mp4
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/mp4
```

HTML usage:

```html
<video controls width="800">
  <source src="/videos/demo.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
```

MP4 is a practical default for web video delivery when its contained codecs are supported by the target browsers.

# 🗁 WebM — video/webm

WebM is an open multimedia container format designed for web delivery.

Common video codecs include VP8, VP9, and AV1. Audio streams may use Opus or Vorbis.

Common characteristics:

* Open media container.
* Designed for web usage.
* Supports video and audio.
* Efficient compression with suitable codecs.
* Supported by many modern browsers.

File extension:

```text
.webm
```

MIME type:

```text
video/webm
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/webm
```

HTML usage:

```html
<video controls width="800">
  <source src="/videos/demo.webm" type="video/webm">
</video>
```

WebM is useful when browser support and encoding compatibility meet application requirements.

# 🗁 Ogg Video — video/ogg

Ogg is an open multimedia container that can carry audio and video streams.

Common characteristics:

* Open container format.
* Supports different media codecs.
* Commonly associated with Theora video and Vorbis audio.
* Can contain multiple logical streams.

File extensions:

```text
.ogv
.ogg
```

MIME type:

```text
video/ogg
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/ogg
```

HTML usage:

```html
<video controls>
  <source src="/videos/demo.ogv" type="video/ogg">
</video>
```

The Ogg container does not identify a single codec. The contained video and audio codecs determine actual playback compatibility.

# 🗁 MPEG — video/mpeg

MPEG is a family of digital video and audio compression standards.

The `video/mpeg` media type is used for MPEG video representations.

Common characteristics:

* Used in legacy video workflows.
* Supports different MPEG video generations.
* Found in older media files and broadcasting systems.
* May contain multiplexed audio and video.

File extensions:

```text
.mpeg
.mpg
```

MIME type:

```text
video/mpeg
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/mpeg
```

MPEG files may use different codecs and profiles, so the extension alone does not identify the exact encoding.

# 🗁 QuickTime — video/quicktime

QuickTime is a multimedia container format developed by Apple.

It commonly uses the `.mov` extension.

Common characteristics:

* Supports multiple audio and video codecs.
* Supports metadata and time-based media tracks.
* Used in video production and editing.
* Can contain high-quality media.

File extension:

```text
.mov
```

MIME type:

```text
video/quicktime
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/quicktime
```

QuickTime files are common in professional video workflows, but browser playback depends on the codecs and container features used.

# 🗁 AVI — video/x-msvideo

AVI stands for Audio Video Interleave.

It is a multimedia container originally introduced by Microsoft.

Common characteristics:

* Can contain different video and audio codecs.
* Common in older Windows workflows.
* Supports interleaved audio and video streams.
* May produce large files depending on the codecs used.

File extension:

```text
.avi
```

Common MIME type:

```text
video/x-msvideo
```

Another registered media type is:

```text
video/vnd.avi
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/x-msvideo
```

AVI is widely recognized by desktop media software, but direct browser playback is less consistent than MP4 or WebM.

# 🗁 Matroska — video/x-matroska

Matroska is a flexible multimedia container format.

It can store video, audio, subtitles, chapters, and metadata.

Common characteristics:

* Supports multiple audio and video codecs.
* Supports multiple subtitle tracks.
* Supports chapters and metadata.
* Suitable for high-quality media storage.
* Commonly used for video archives.

File extension:

```text
.mkv
```

Common MIME type:

```text
video/x-matroska
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/x-matroska
```

Matroska is useful for storing complex media files, but browser support for MKV playback is not universal.

# 🗁 3GPP — video/3gpp

3GPP is a multimedia container format developed for mobile communication systems.

Common characteristics:

* Designed for mobile multimedia.
* Can contain video and audio.
* Used in older mobile recording and messaging workflows.
* Supports different codecs depending on the file profile.

File extension:

```text
.3gp
```

MIME type:

```text
video/3gpp
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/3gpp
```

# 🗁 3GPP2 — video/3gpp2

3GPP2 is a multimedia format associated with the 3GPP2 mobile standards.

File extension:

```text
.3g2
```

MIME type:

```text
video/3gpp2
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/3gpp2
```

It is mainly encountered in legacy mobile multimedia workflows.

# 🗁 Windows Media Video — video/x-ms-wmv

Windows Media Video (WMV) is a video format developed by Microsoft.

Common characteristics:

* Designed for Windows media workflows.
* Uses Windows Media codecs.
* Common in older Windows applications.
* Browser playback support varies.

File extension:

```text
.wmv
```

MIME type:

```text
video/x-ms-wmv
```

WMV is primarily encountered in legacy media libraries and Windows-based environments.

# 🗁 Flash Video — video/x-flv

Flash Video is a legacy video format associated with Adobe Flash Player.

File extension:

```text
.flv
```

MIME type:

```text
video/x-flv
```

Flash-based browser playback is obsolete. Existing FLV files may still be converted or processed using modern multimedia tools.

# 🗁 MPEG-2 Transport Stream — video/mp2t

MPEG-2 Transport Stream is a container format designed for transmitting and storing multimedia streams.

File extension:

```text
.ts
```

MIME type:

```text
video/mp2t
```

Common characteristics:

* Used in digital television and broadcasting.
* Supports multiplexed audio and video streams.
* Can carry multiple programs.
* Supports transport-oriented packetization.
* Commonly encountered in streaming workflows.

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: video/mp2t
```

Transport streams are also used in HTTP-based video delivery systems such as HLS.

# 🗁 Video Containers vs Video Codecs

A video container packages video, audio, subtitles, and metadata. A codec compresses and decompresses individual media streams.

| Container | Common Video Codecs | Common Audio Codecs |
|---|---|---|
| MP4 | H.264, H.265, AV1 | AAC, MP3 |
| WebM | VP8, VP9, AV1 | Opus, Vorbis |
| Ogg | Theora | Vorbis, Opus |
| Matroska | H.264, H.265, VP9, AV1 | AAC, Opus, FLAC |
| AVI | DivX, Xvid, MJPEG | MP3, PCM |
| QuickTime MOV | ProRes, H.264, HEVC | AAC, PCM |
| MPEG-TS | H.264, MPEG-2, HEVC | AAC, MPEG audio |

These are common combinations, not exhaustive restrictions.

Important distinctions:

* A container defines how streams are packaged.
* A codec defines how a stream is encoded.
* A MIME type identifies the media representation or container.
* A file extension is a filename convention, not proof of the actual encoding.

For example, two `.mp4` files can contain different video and audio codecs and therefore have different playback compatibility.

# 🗁 Common Video Codecs

| Codec | Full Name | Common Use |
|---|---|---|
| H.264 | Advanced Video Coding (AVC) | General web and device playback |
| H.265 | High Efficiency Video Coding (HEVC) | High-efficiency video compression |
| VP8 | VP8 Video Codec | WebM video |
| VP9 | VP9 Video Codec | Web streaming |
| AV1 | AOMedia Video 1 | Modern web streaming |
| MPEG-2 | MPEG-2 Video | Broadcasting and legacy media |
| Theora | Theora Video Codec | Ogg video |
| ProRes | Apple ProRes | Professional video production |

Codec support depends on browser, operating system, hardware, licensing, and application capabilities.

# 🗁 Video MIME Types in HTML

HTML provides the `<video>` element for embedding video resources.

**Basic video playback**

```html
<video controls width="800">
  <source src="/videos/demo.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
```

**Multiple video formats**

```html
<video controls width="800">
  <source src="/videos/demo.webm" type="video/webm">
  <source src="/videos/demo.mp4" type="video/mp4">

  Your browser does not support video playback.
</video>
```

The browser selects a supported source.

**Video with poster image**

```html
<video
  controls
  width="800"
  poster="/images/video-thumbnail.jpg"
>
  <source src="/videos/demo.mp4" type="video/mp4">
</video>
```

The `poster` attribute specifies an image displayed before video playback begins.

**Responsive video**

```html
<video
  controls
  width="100%"
  preload="metadata"
>
  <source src="/videos/demo.mp4" type="video/mp4">
</video>
```

CSS can be used to control responsive dimensions:

```css
video {
    display: block;
    width: 100%;
    height: auto;
    max-width: 100%;
}
```

**Video with captions**

```html
<video controls width="800">
  <source src="/videos/tutorial.mp4" type="video/mp4">

  <track
    src="/captions/tutorial-en.vtt"
    kind="captions"
    srclang="en"
    label="English"
    default
  >
</video>
```

WebVTT caption files normally use the `text/vtt` media type when served independently.

**Video with autoplay and muted playback**

```html
<video
  autoplay
  muted
  loop
  playsinline
>
  <source src="/videos/background.mp4" type="video/mp4">
</video>
```

Browsers commonly restrict autoplay with audible sound. Muted autoplay is more widely permitted.

# 🗁 HTML Video Attributes

| Attribute | Purpose |
|---|---|
| `controls` | Displays playback controls |
| `autoplay` | Requests automatic playback |
| `muted` | Starts with audio muted |
| `loop` | Repeats playback |
| `poster` | Specifies a preview image |
| `preload` | Hints how much media to preload |
| `width` | Sets the display width |
| `height` | Sets the display height |
| `playsinline` | Requests inline playback on supported devices |
| `crossorigin` | Configures cross-origin media requests |

Common `preload` values:

| Value | Meaning |
|---|---|
| `none` | Do not preload video data |
| `metadata` | Preload metadata only |
| `auto` | Allow the browser to preload video data |

The browser may interpret preload as a hint rather than a strict instruction.

# 🗁 Video MIME Types in HTTP

The HTTP `Content-Type` header identifies the media type of a video response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: video/mp4
Content-Length: 52428800
Accept-Ranges: bytes
Cache-Control: public, max-age=3600

[Binary video data]
```

Important headers:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the video media type |
| `Content-Length` | Indicates message content length when applicable |
| `Content-Range` | Identifies the returned portion of a representation |
| `Accept-Ranges` | Indicates support for range requests |
| `Cache-Control` | Controls caching behavior |
| `ETag` | Provides a representation validator |
| `Last-Modified` | Indicates when the resource was last modified |
| `Content-Disposition` | Suggests inline display or download behavior |

# 🗁 HTTP Range Requests for Video Streaming

Video players commonly retrieve only the portions of a file needed for playback.

HTTP range requests allow clients to request specific byte ranges.

Example request:

```http
GET /videos/demo.mp4 HTTP/1.1
Host: example.com
Range: bytes=0-1023
```

Possible response:

```http
HTTP/1.1 206 Partial Content
Content-Type: video/mp4
Content-Range: bytes 0-1023/52428800
Content-Length: 1024
Accept-Ranges: bytes

[Requested video bytes]
```

Important status codes:

| Status Code | Meaning |
|---|---|
| `200 OK` | Complete representation returned |
| `206 Partial Content` | Requested byte range returned |
| `416 Range Not Satisfiable` | Requested range cannot be satisfied |

Range support is important for:

* Seeking to different playback positions.
* Resuming interrupted downloads.
* Efficient playback of large files.
* Retrieving media metadata and portions of a resource.

# 🗁 Progressive Download vs Adaptive Streaming

Video delivery can use different streaming approaches.

**Progressive download**

The browser downloads a media file over HTTP and can begin playback before the entire file is downloaded.

Characteristics:

* Usually uses a single media resource.
* Can support HTTP byte-range requests.
* Simple to configure.
* Does not automatically adapt quality to changing network conditions.

**Adaptive bitrate streaming**

Adaptive streaming divides media into segments and provides multiple quality levels.

The player selects segments according to network conditions and playback capabilities.

Common technologies:

| Technology | Full Name | Manifest |
|---|---|---|
| HLS | HTTP Live Streaming | `.m3u8` |
| MPEG-DASH | Dynamic Adaptive Streaming over HTTP | `.mpd` |

Typical HLS media resources may use:

```text
application/vnd.apple.mpegurl
application/x-mpegURL
video/mp2t
```

The HLS playlist media type is not the same as the MIME type of the video segments.

MPEG-DASH manifests commonly use:

```text
application/dash+xml
```

The actual segment MIME type depends on the media container and encoding.

# 🗁 Video MIME Types in Nginx

Nginx uses MIME mappings to determine the `Content-Type` header for video resources.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;

        location /videos/ {
            try_files $uri =404;

            expires 7d;
            add_header Cache-Control "public";
        }
    }
}
```

Inspect video MIME mappings:

```bash
grep 'video/' /etc/nginx/mime.types
```

Validate configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

The installed MIME database determines which extensions are mapped.

# 🗁 Video MIME Types in Apache

Apache HTTP Server uses `mod_mime` to map file extensions to media types.

Example configuration:

```apache
AddType video/mp4 .mp4
AddType video/webm .webm
AddType video/ogg .ogv
AddType video/mpeg .mpeg .mpg
AddType video/quicktime .mov
AddType video/x-msvideo .avi
AddType video/x-matroska .mkv
AddType video/3gpp .3gp
AddType video/3gpp2 .3g2
AddType video/x-ms-wmv .wmv
AddType video/x-flv .flv
AddType video/mp2t .ts
```

These directives can be configured in the main server configuration or an appropriate `.htaccess` file when overrides are enabled.

# 🗁 Video MIME Types in Node.js

A Node.js HTTP server can serve a video file with an explicit MIME type.

```javascript
import { createServer } from "node:http";
import { createReadStream } from "node:fs";
import { stat } from "node:fs/promises";

const server = createServer(async (request, response) => {
    const filePath = "./public/demo.mp4";

    try {
        const fileInfo = await stat(filePath);

        response.writeHead(200, {
            "Content-Type": "video/mp4",
            "Content-Length": fileInfo.size
        });

        createReadStream(filePath).pipe(response);
    } catch {
        response.writeHead(404, {
            "Content-Type": "text/plain; charset=UTF-8"
        });

        response.end("Video not found");
    }
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

This example streams the file instead of loading it completely into memory. It does not implement HTTP byte-range requests, so seeking may not work as expected in every player.

For production video delivery, consider using a web server, object storage, or media service with appropriate range-request support.

# 🗁 Video MIME Types in Python

Python's standard library provides the `mimetypes` module for mapping filenames to media types.

```python
import mimetypes

files = [
    "movie.mp4",
    "video.webm",
    "clip.ogv",
    "recording.mov",
    "animation.mkv",
    "broadcast.ts",
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)

    print(f"{filename}: {mime_type}")
```

The exact mappings depend on the Python version and the system MIME database.

# 🗁 Video MIME Type Detection on Linux

The `file` command can inspect video files and identify their media formats.

```bash
# Identify video format
file movie.mp4

# Display MIME type
file --mime-type movie.mp4

# Inspect video files in a directory
file --mime-type videos/*
```

Example output:

```text
movie.mp4: video/mp4
clip.webm: video/webm
recording.mov: video/quicktime
```

The output depends on the installed file-type database.

For detailed information about streams and codecs, use FFprobe.

```bash
ffprobe -v error \
  -show_format \
  -show_streams \
  movie.mp4
```

# 🗁 Video Conversion with FFmpeg

FFmpeg is a widely used multimedia framework for inspecting, converting, and processing video and audio.

Install on Ubuntu:

```bash
sudo apt update
sudo apt install ffmpeg
```

Check the version:

```bash
ffmpeg -version
```

Inspect video metadata:

```bash
ffprobe -v error \
  -show_format \
  -show_streams \
  video.mp4
```

Convert MKV to MP4:

```bash
ffmpeg -i input.mkv output.mp4
```

Convert video to WebM:

```bash
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 \
  -c:a libopus \
  output.webm
```

Convert video to H.264:

```bash
ffmpeg -i input.mov \
  -c:v libx264 \
  -crf 23 \
  -preset medium \
  -c:a aac \
  output.mp4
```

Extract audio from video:

```bash
ffmpeg -i input.mp4 \
  -vn \
  -c:a mp3 \
  output.mp3
```

Extract a thumbnail:

```bash
ffmpeg -i input.mp4 \
  -ss 00:00:05 \
  -frames:v 1 \
  thumbnail.jpg
```

The output file extension and MIME type should match the actual output container.

# 🗁 Video Optimization Best Practices

* Choose containers and codecs supported by target browsers and devices.
* Use H.264 in MP4 when broad compatibility is important.
* Consider WebM with VP9 or AV1 where supported.
* Select a suitable resolution and bitrate.
* Avoid unnecessarily high video resolutions.
* Compress videos before deployment.
* Use adaptive streaming for large-scale video delivery.
* Enable byte-range requests when progressive playback requires seeking.
* Place metadata appropriately to support playback startup.
* Generate poster images for video previews.
* Provide captions and subtitles.
* Use responsive video dimensions.
* Apply appropriate caching policies.
* Use a content delivery network for large-scale distribution.
* Test playback on different devices and network conditions.

# 🗁 Video Accessibility

Video content should be accessible to users with different needs.

Recommended practices:

* Provide synchronized captions for spoken content.
* Include subtitles when multiple languages are supported.
* Provide audio descriptions when important visual information is not conveyed through narration.
* Provide transcripts where appropriate.
* Ensure playback controls are keyboard accessible.
* Avoid autoplay with sound.
* Use meaningful video titles and descriptions.

Example with captions:

```html
<video controls>
  <source src="/videos/tutorial.mp4" type="video/mp4">

  <track
    src="/captions/tutorial-en.vtt"
    kind="captions"
    srclang="en"
    label="English"
    default
  >
</video>
```

# 🗁 Video MIME Type Security

Video files are untrusted input when uploaded by users or received from external sources.

Recommended practices:

* Validate the actual media format rather than trusting extensions.
* Do not trust MIME types supplied by clients.
* Restrict supported containers and codecs.
* Enforce maximum file-size, duration, and resolution limits.
* Validate container structure and media streams.
* Keep FFmpeg and other media-processing libraries updated.
* Process untrusted media in isolated environments.
* Store uploads outside executable application directories.
* Generate server-side filenames.
* Scan files where appropriate.
* Prevent user-controlled paths from reaching media-processing commands.
* Set correct response MIME types.
* Use `X-Content-Type-Options: nosniff` where appropriate.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: video/mp4
X-Content-Type-Options: nosniff
```

# 🗁 Troubleshooting Video MIME Types

**Problem: Browser downloads the video instead of playing it**

Check the response headers:

```bash
curl -I https://example.com/videos/demo.mp4
```

Expected:

```http
Content-Type: video/mp4
```

Also inspect whether the response includes:

```http
Content-Disposition: attachment
```

**Problem: Browser reports an unsupported video format**

Possible causes:

* Unsupported container.
* Unsupported video codec.
* Unsupported audio codec.
* Incorrect MIME type.
* Corrupted video file.
* Browser or operating-system limitations.

Inspect the actual streams:

```bash
ffprobe -v error \
  -show_format \
  -show_streams \
  demo.mp4
```

**Problem: Video plays but seeking does not work**

Possible causes:

* Server does not support byte-range requests.
* Reverse proxy removes range headers.
* Application does not implement partial responses correctly.
* Media is being delivered through an incompatible streaming mechanism.

Check:

```bash
curl -I https://example.com/videos/demo.mp4
```

Look for:

```http
Accept-Ranges: bytes
```

Test a range request:

```bash
curl -i \
  -H "Range: bytes=0-1023" \
  https://example.com/videos/demo.mp4
```

A server supporting the requested range should normally return `206 Partial Content`.

**Problem: Video plays without audio**

Possible causes:

* Missing audio stream.
* Unsupported audio codec.
* Muted video element.
* Audio track configuration problem.
* Browser playback limitations.

Inspect streams:

```bash
ffprobe -v error \
  -select_streams a \
  -show_entries stream=codec_name,channels,sample_rate \
  -of default=noprint_wrappers=1 \
  demo.mp4
```

**Problem: Video playback starts slowly**

Possible causes:

* Large file size.
* High bitrate.
* Poor network conditions.
* Inefficient encoding.
* Metadata positioned near the end of the file.
* Server or CDN latency.

Possible improvements:

* Optimize the encoding settings.
* Use an appropriate bitrate.
* Move MP4 metadata to the beginning when suitable.
* Use adaptive streaming.
* Use a CDN for geographically distributed users.

# 🗁 Quick Reference

| Format | MIME Type | Container / Format | Common Use |
|---|---|---|---|
| MP4 | `video/mp4` | Container | General web video |
| WebM | `video/webm` | Container | Web streaming |
| Ogg | `video/ogg` | Container | Open multimedia |
| MPEG | `video/mpeg` | Video format | Legacy video |
| MOV | `video/quicktime` | Container | Video production |
| AVI | `video/x-msvideo` | Container | Legacy Windows video |
| MKV | `video/x-matroska` | Container | Media archives |
| 3GP | `video/3gpp` | Container | Mobile multimedia |
| 3G2 | `video/3gpp2` | Container | Legacy mobile multimedia |
| WMV | `video/x-ms-wmv` | Video format / container | Windows media |
| FLV | `video/x-flv` | Container | Legacy Flash video |
| MPEG-TS | `video/mp2t` | Container | Broadcasting and streaming |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 7233 – HTTP/1.1 Range Requests](https://www.rfc-editor.org/rfc/rfc7233)
* [MDN – Video and Audio Content](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Audio_and_video_delivery)
* [MDN – HTML Video Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [W3C – HTML Media Elements](https://html.spec.whatwg.org/multipage/media.html)
* [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
* [WebM Project](https://www.webmproject.org/)
* [Matroska Specifications](https://www.matroska.org/technical/specs/index.html)
* [Apple – HTTP Live Streaming](https://developer.apple.com/streaming/)
* [MPEG-DASH Industry Forum](https://dashif.org/)
