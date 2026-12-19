# Audio MIME Types

Audio MIME types identify audio resources exchanged between browsers, web servers, APIs, media platforms, and applications.

The top-level media type for audio content is:

```text
audio
```

A complete audio media type follows this structure:

```text
audio/subtype
```

Examples:

* `audio/mpeg` — MPEG audio, commonly MP3.
* `audio/wav` — WAV audio.
* `audio/ogg` — Ogg audio container.
* `audio/webm` — WebM audio.
* `audio/aac` — Advanced Audio Coding.
* `audio/flac` — Free Lossless Audio Codec.
* `audio/mp4` — MPEG-4 audio container.
* `audio/opus` — Opus audio codec.
* `audio/midi` — MIDI audio data.

Audio MIME types help applications identify the format of audio content and determine how it should be processed or played.

# 🗁 Common Audio MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `audio/mpeg` | `.mp3` | MPEG audio, commonly MP3 |
| `audio/wav` | `.wav` | WAV audio |
| `audio/x-wav` | `.wav` | Historical or non-standard WAV alias |
| `audio/ogg` | `.ogg` | Ogg audio container |
| `audio/opus` | `.opus` | Opus audio |
| `audio/webm` | `.webm` | WebM audio container |
| `audio/aac` | `.aac` | Advanced Audio Coding |
| `audio/mp4` | `.m4a`, `.mp4` | MPEG-4 audio container |
| `audio/flac` | `.flac` | Free Lossless Audio Codec |
| `audio/midi` | `.mid`, `.midi` | Musical Instrument Digital Interface |
| `audio/basic` | `.au`, `.snd` | Basic audio format |
| `audio/3gpp` | `.3gp` | 3GPP multimedia audio |
| `audio/3gpp2` | `.3g2` | 3GPP2 multimedia audio |
| `audio/amr` | `.amr` | Adaptive Multi-Rate audio |
| `audio/amr-wb` | `.awb` | Adaptive Multi-Rate Wideband |
| `audio/vnd.wave` | `.wav` | Registered WAV media type |
| `audio/x-aiff` | `.aif`, `.aiff` | AIFF audio, commonly used alias |
| `audio/aiff` | `.aiff` | AIFF audio |
| `audio/vnd.rn-realaudio` | `.ra`, `.ram` | RealAudio |
| `audio/midi` | `.mid`, `.midi` | MIDI sequence data |

The IANA Media Types Registry is the authoritative source for registered media types. Some MIME names in this table are historical or implementation-specific aliases.

# 🗁 MP3 — audio/mpeg

MP3 is a widely used lossy audio compression format.

Common characteristics:

* Uses lossy compression.
* Provides relatively small audio files.
* Broad compatibility with browsers and media players.
* Commonly used for music, podcasts, and audio downloads.
* Supports metadata through ID3 tags.

File extension:

```text
.mp3
```

MIME type:

```text
audio/mpeg
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/mpeg
```

HTML usage:

```html
<audio controls>
  <source src="/audio/music.mp3" type="audio/mpeg">
  Your browser does not support audio playback.
</audio>
```

MP3 is a practical choice when broad device and browser compatibility is important.

# 🗁 WAV — audio/wav

WAV is an audio container format commonly used to store uncompressed PCM audio.

Common characteristics:

* Often stores uncompressed audio.
* Supports high-quality audio recording.
* Can contain different audio encodings.
* Commonly used in recording and editing workflows.
* Usually produces larger files than compressed formats.

File extension:

```text
.wav
```

Registered MIME type:

```text
audio/wav
```

Historical alias:

```text
audio/x-wav
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/wav
```

HTML usage:

```html
<audio controls>
  <source src="/audio/recording.wav" type="audio/wav">
</audio>
```

WAV is useful for recording, editing, and exchanging high-quality audio.

# 🗁 Ogg — audio/ogg

Ogg is a multimedia container format that can contain audio streams encoded with different codecs, including Vorbis and Opus.

Common characteristics:

* Open container format.
* Supports different audio codecs.
* Commonly used for web audio.
* Can contain multiple logical streams.
* Often used with Vorbis or Opus audio.

File extension:

```text
.ogg
```

MIME type:

```text
audio/ogg
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/ogg
```

HTML usage:

```html
<audio controls>
  <source src="/audio/music.ogg" type="audio/ogg">
</audio>
```

The `.ogg` extension usually identifies an Ogg container, not a particular audio codec.

# 🗁 Opus — audio/opus

Opus is a modern audio codec designed for interactive communication and general audio streaming.

Common characteristics:

* Efficient compression.
* Supports a wide range of bitrates.
* Low encoding and decoding latency.
* Suitable for speech and music.
* Commonly used in WebRTC applications.
* Can be stored in Ogg and WebM containers.

File extension:

```text
.opus
```

MIME type:

```text
audio/opus
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/opus
```

Opus is particularly useful for voice communication, conferencing, and real-time audio applications.

# 🗁 AAC — audio/aac

Advanced Audio Coding (AAC) is a lossy audio compression format commonly used in digital media.

Common characteristics:

* Efficient lossy compression.
* Good audio quality at relatively low bitrates.
* Widely used in streaming and mobile devices.
* Supported by many media players and browsers.
* Often stored in MPEG-4 containers.

File extension:

```text
.aac
```

MIME type:

```text
audio/aac
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/aac
```

AAC is frequently used for streaming music, podcasts, and mobile media.

# 🗁 M4A — audio/mp4

M4A commonly identifies an audio-only MPEG-4 media file.

It is a filename extension, not a separate MIME type.

Common characteristics:

* Commonly contains AAC audio.
* Can also contain other supported audio codecs.
* Supports metadata.
* Commonly used by music applications and mobile devices.

File extension:

```text
.m4a
```

Common MIME type:

```text
audio/mp4
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/mp4
```

HTML usage:

```html
<audio controls>
  <source src="/audio/podcast.m4a" type="audio/mp4">
</audio>
```

The actual codec depends on the contents of the MPEG-4 container.

# 🗁 FLAC — audio/flac

FLAC stands for Free Lossless Audio Codec.

It compresses audio without discarding audio information.

Common characteristics:

* Lossless compression.
* Preserves original decoded audio samples.
* Smaller files than uncompressed PCM in many cases.
* Supports metadata.
* Suitable for music archiving and high-quality audio libraries.

File extension:

```text
.flac
```

MIME type:

```text
audio/flac
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/flac
```

FLAC is useful when preserving audio quality is more important than minimizing file size.

# 🗁 WebM Audio — audio/webm

WebM is an open media container format commonly used for web video and audio.

It can contain audio encoded with codecs such as Opus or Vorbis.

Common characteristics:

* Open media container.
* Supports audio and video.
* Commonly used for web streaming.
* Efficient compression with supported codecs.
* Supported by many modern browsers.

File extension:

```text
.webm
```

MIME type for audio-only WebM:

```text
audio/webm
```

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/webm
```

Example:

```html
<audio controls>
  <source src="/audio/recording.webm" type="audio/webm">
</audio>
```

For WebM resources containing both audio and video, the `video/webm` media type is generally appropriate.

# 🗁 MIDI — audio/midi

MIDI stands for Musical Instrument Digital Interface.

MIDI files contain musical performance instructions rather than conventional recorded audio samples.

Common characteristics:

* Stores musical events and timing information.
* Can represent notes, instruments, and control changes.
* Usually requires a synthesizer or sound library for playback.
* Very small compared with recorded audio files.
* Used in music production and electronic instruments.

File extensions:

```text
.mid
.midi
```

MIME type:

```text
audio/midi
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: audio/midi
```

A MIDI file is not directly equivalent to an MP3 or WAV recording because it describes musical events rather than storing a conventional audio waveform.

# 🗁 AIFF — Audio Interchange File Format

AIFF is an audio container format commonly associated with Apple systems and professional audio workflows.

Common characteristics:

* Commonly stores uncompressed PCM audio.
* Supports metadata.
* Used in audio production and archival workflows.
* Often produces relatively large files.

File extensions:

```text
.aif
.aiff
```

Common MIME aliases include:

```text
audio/aiff
audio/x-aiff
```

Check the IANA registry and server MIME database for the mapping used by a particular environment.

# 🗁 AMR — audio/amr

AMR stands for Adaptive Multi-Rate.

It is an audio codec family designed primarily for speech compression.

Common characteristics:

* Optimized for speech.
* Supports different encoding bitrates.
* Used in mobile telecommunications.
* Designed for efficient voice storage and transmission.

File extension:

```text
.amr
```

MIME type:

```text
audio/amr
```

AMR-WB is a wideband variant.

```text
.awb
```

Its media type is:

```text
audio/amr-wb
```

# 🗁 Audio Containers vs Audio Codecs

An audio container stores encoded audio data and may also include metadata and other streams.

An audio codec encodes and decodes audio.

| Container or Format | Common Audio Codec |
|---|---|
| MP3 | MPEG Audio Layer III |
| WAV | PCM, among other encodings |
| Ogg | Vorbis, Opus, FLAC |
| WebM | Opus, Vorbis |
| MP4 / M4A | AAC, ALAC, among other supported codecs |
| AIFF | PCM, among other encodings |
| FLAC | FLAC lossless codec |

Important distinction:

* A container describes how media streams are packaged.
* A codec describes how audio is encoded.
* A MIME type identifies the media representation or container format.

For example, an `.m4a` file commonly contains AAC audio, but the file extension alone does not prove which codec is used.

# 🗁 Audio MIME Types in HTML

HTML provides the `<audio>` element for embedding audio content.

**Basic audio playback**

```html
<audio controls>
  <source src="/audio/song.mp3" type="audio/mpeg">
</audio>
```

**Multiple audio formats**

```html
<audio controls>
  <source src="/audio/song.ogg" type="audio/ogg">
  <source src="/audio/song.mp3" type="audio/mpeg">

  Your browser does not support audio playback.
</audio>
```

The browser selects a supported source.

**Audio with preload**

```html
<audio
  controls
  preload="metadata"
>
  <source src="/audio/podcast.mp3" type="audio/mpeg">
</audio>
```

Common `preload` values:

| Value | Meaning |
|---|---|
| `none` | Do not preload audio data |
| `metadata` | Preload metadata only |
| `auto` | Allow the browser to preload audio data |

`preload` is a hint. Browser behavior can vary, and autoplay policies may also affect playback.

**Audio with loop**

```html
<audio controls loop>
  <source src="/audio/background.mp3" type="audio/mpeg">
</audio>
```

**Audio with autoplay**

```html
<audio controls autoplay muted>
  <source src="/audio/notification.mp3" type="audio/mpeg">
</audio>
```

Browsers commonly restrict autoplay with audible sound. Muted autoplay is more widely permitted.

# 🗁 Audio MIME Types in HTTP

The HTTP `Content-Type` header identifies the media type of an audio response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: audio/mpeg
Content-Length: 5242880
Accept-Ranges: bytes
Cache-Control: public, max-age=3600

[Binary audio data]
```

Important headers:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the audio media type |
| `Content-Length` | Indicates the message content length when applicable |
| `Content-Range` | Identifies the portion of a representation returned |
| `Accept-Ranges` | Indicates support for range requests |
| `Cache-Control` | Controls caching behavior |
| `ETag` | Provides a representation validator |
| `Last-Modified` | Indicates when the resource was last modified |

# 🗁 HTTP Range Requests for Audio Streaming

Audio players often request portions of a media file rather than downloading the entire file immediately.

HTTP range requests allow clients to retrieve specific byte ranges.

Example request:

```http
GET /audio/podcast.mp3 HTTP/1.1
Host: example.com
Range: bytes=0-1023
```

Possible response:

```http
HTTP/1.1 206 Partial Content
Content-Type: audio/mpeg
Content-Range: bytes 0-1023/5242880
Content-Length: 1024
Accept-Ranges: bytes

[Requested audio bytes]
```

Important status codes:

| Status Code | Meaning |
|---|---|
| `200 OK` | Complete representation returned |
| `206 Partial Content` | Requested range returned |
| `416 Range Not Satisfiable` | Requested range cannot be satisfied |

Range requests are useful for seeking, resuming, and efficiently delivering large audio files.

# 🗁 Audio MIME Types in Nginx

Nginx uses MIME mappings to determine the `Content-Type` header for audio files.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        root /var/www/html;

        location /audio/ {
            try_files $uri =404;

            expires 7d;
            add_header Cache-Control "public";
        }
    }
}
```

Inspect audio MIME mappings:

```bash
grep 'audio/' /etc/nginx/mime.types
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

The installed MIME database determines the available mappings.

# 🗁 Audio MIME Types in Apache

Apache HTTP Server uses `mod_mime` to map file extensions to media types.

Example configuration:

```apache
AddType audio/mpeg .mp3
AddType audio/wav .wav
AddType audio/ogg .ogg
AddType audio/opus .opus
AddType audio/webm .webm
AddType audio/aac .aac
AddType audio/mp4 .m4a
AddType audio/flac .flac
AddType audio/midi .mid .midi
AddType audio/amr .amr
AddType audio/amr-wb .awb
```

These directives can be configured in the main server configuration or an appropriate `.htaccess` file when overrides are enabled.

# 🗁 Audio MIME Types in Node.js

A Node.js HTTP server can serve an audio resource with an explicit MIME type.

```javascript
import { createServer } from "node:http";
import { readFile } from "node:fs/promises";

const server = createServer(async (request, response) => {
    try {
        const audio = await readFile("./public/audio.mp3");

        response.writeHead(200, {
            "Content-Type": "audio/mpeg",
            "Content-Length": audio.length
        });

        response.end(audio);
    } catch {
        response.writeHead(404, {
            "Content-Type": "text/plain; charset=UTF-8"
        });

        response.end("Audio file not found");
    }
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

For production streaming, consider streaming from a file or object storage rather than loading the complete audio file into memory. Implement byte-range support when seeking is required.

# 🗁 Audio MIME Types in Python

Python's standard library provides the `mimetypes` module for mapping filenames to media types.

```python
import mimetypes

files = [
    "music.mp3",
    "recording.wav",
    "podcast.ogg",
    "voice.opus",
    "audio.webm",
    "track.flac",
    "sound.m4a",
]

for filename in files:
    mime_type, encoding = mimetypes.guess_type(filename)

    print(f"{filename}: {mime_type}")
```

The exact mappings depend on the Python version and the system MIME database.

# 🗁 Audio MIME Type Detection on Linux

The `file` command can inspect audio files and identify their media formats.

```bash
# Identify audio format
file music.mp3

# Display MIME type
file --mime-type music.mp3

# Inspect multiple audio files
file --mime-type audio/*
```

Example output:

```text
music.mp3: audio/mpeg
recording.wav: audio/x-wav
podcast.ogg: audio/ogg
track.flac: audio/flac
```

The output may vary depending on the installed `file` database. A system may report an alias rather than the preferred registered media type.

# 🗁 Audio Conversion with FFmpeg

FFmpeg is a widely used multimedia framework for inspecting, converting, and processing audio and video.

Install on Ubuntu:

```bash
sudo apt update
sudo apt install ffmpeg
```

Check the version:

```bash
ffmpeg -version
```

Inspect audio metadata:

```bash
ffprobe -v error \
  -show_format \
  -show_streams \
  audio.mp3
```

Convert MP3 to WAV:

```bash
ffmpeg -i input.mp3 output.wav
```

Convert WAV to MP3:

```bash
ffmpeg -i input.wav -c:a libmp3lame -b:a 192k output.mp3
```

Convert audio to FLAC:

```bash
ffmpeg -i input.wav output.flac
```

Convert audio to Opus:

```bash
ffmpeg -i input.wav -c:a libopus -b:a 128k output.opus
```

The output file extension and MIME type should correspond to the actual output container and format.

# 🗁 Audio Optimization Best Practices

* Choose an audio codec based on compatibility and quality requirements.
* Use MP3 when broad compatibility is important.
* Consider Opus for voice communication and supported web streaming.
* Use AAC when working with compatible MPEG-4 media workflows.
* Use FLAC or WAV when lossless audio preservation is required.
* Select an appropriate bitrate for the content.
* Avoid unnecessary repeated lossy conversions.
* Use metadata consistently.
* Compress audio before deployment when appropriate.
* Configure correct MIME types on the server.
* Use HTTP caching for static audio assets.
* Implement range requests for large files when seeking is required.
* Provide accessible controls and transcripts where appropriate.
* Test playback across target browsers and devices.

# 🗁 Audio MIME Type Security

Audio files are untrusted input when uploaded by users or received from external sources.

Recommended practices:

* Validate audio content instead of trusting file extensions.
* Do not trust the MIME type supplied by the client.
* Restrict supported formats.
* Enforce maximum file-size and duration limits.
* Validate audio metadata and stream structure.
* Keep media-processing libraries updated.
* Store uploaded files outside executable application directories.
* Generate server-side filenames.
* Apply malware scanning where appropriate.
* Avoid processing untrusted media using outdated tools.
* Set the correct response `Content-Type`.
* Use `X-Content-Type-Options: nosniff` where appropriate.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: audio/mpeg
X-Content-Type-Options: nosniff
```

# 🗁 Troubleshooting Audio MIME Types

**Problem: Audio file downloads instead of playing**

Check the response headers:

```bash
curl -I https://example.com/audio/music.mp3
```

Expected:

```http
Content-Type: audio/mpeg
```

Also inspect whether the response contains:

```http
Content-Disposition: attachment
```

**Problem: Browser reports an unsupported audio format**

Possible causes:

* Unsupported codec.
* Unsupported container.
* Incorrect MIME type.
* Corrupted media file.
* Browser-specific playback limitations.

Inspect the actual media streams:

```bash
ffprobe -v error \
  -show_format \
  -show_streams \
  music.mp3
```

**Problem: Audio plays but seeking does not work**

Possible causes:

* Server does not support byte-range requests.
* Reverse proxy removes or mishandles range headers.
* Application does not implement partial responses correctly.
* Media resource is delivered through an incompatible streaming mechanism.

Check:

```bash
curl -I https://example.com/audio/podcast.mp3
```

Look for:

```http
Accept-Ranges: bytes
```

Test a range request:

```bash
curl -i \
  -H "Range: bytes=0-1023" \
  https://example.com/audio/podcast.mp3
```

A server supporting the requested range should normally return `206 Partial Content`.

**Problem: Audio does not autoplay**

Possible causes:

* Browser autoplay restrictions.
* Audio is not muted.
* User interaction is required.
* Browser or operating-system playback settings.

Use a user-operated audio control when autoplay is not essential.

**Problem: Audio quality is poor**

Possible causes:

* Low bitrate.
* Lossy source material.
* Repeated lossy conversions.
* Incorrect sample rate or channel configuration.
* Inappropriate codec settings.

Inspect the file:

```bash
ffprobe -v error \
  -show_entries stream=codec_name,sample_rate,channels,bit_rate \
  -of default=noprint_wrappers=1 \
  audio.mp3
```

# 🗁 Quick Reference

| Format | MIME Type | Compression | Common Use |
|---|---|---|---|
| MP3 | `audio/mpeg` | Lossy | Music and podcasts |
| WAV | `audio/wav` | Often uncompressed | Recording and editing |
| Ogg | `audio/ogg` | Container | Web audio |
| Opus | `audio/opus` | Lossy | Voice and streaming |
| AAC | `audio/aac` | Lossy | Digital audio |
| M4A | `audio/mp4` | Container | Audio libraries |
| FLAC | `audio/flac` | Lossless | Archival and high-quality audio |
| WebM | `audio/webm` | Container | Web media |
| MIDI | `audio/midi` | Event data | Musical instructions |
| AIFF | `audio/aiff` | Often uncompressed | Audio production |
| AMR | `audio/amr` | Lossy | Speech and telephony |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 7233 – HTTP/1.1 Range Requests](https://www.rfc-editor.org/rfc/rfc7233)
* [RFC 7845 – Ogg Encapsulation for the Opus Audio Codec](https://www.rfc-editor.org/rfc/rfc7845)
* [RFC 6716 – Definition of the Opus Audio Codec](https://www.rfc-editor.org/rfc/rfc6716)
* [MDN – Audio and Video Delivery](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Audio_and_video_delivery)
* [MDN – HTML Audio Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/audio)
* [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
* [Opus Interactive Audio Codec](https://opus-codec.org/)
* [Xiph.Org Foundation](https://xiph.org/)
