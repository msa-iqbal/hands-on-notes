# yt-dlp + FFmpeg on Ubuntu

A practical command reference for downloading, converting, organizing, inspecting, and processing video and audio using **yt-dlp, FFmpeg, and FFprobe** on Ubuntu Linux.

# 🗁 Introduction

### 🖆 What is yt-dlp?

**yt-dlp** is a command-line audio and video downloader that supports thousands of websites.

Its main capabilities include:

* Video and audio downloads
* Playlist and channel downloads
* Format and quality selection
* Subtitle downloads
* Thumbnail downloads
* Metadata extraction and embedding
* Download archives
* Custom output templates
* Browser cookie integration
* Authentication options
* Post-processing through FFmpeg
* Batch downloads and automation

Basic syntax:

```bash
yt-dlp [OPTIONS] URL
```

### 🖆 What is FFmpeg?

**FFmpeg** is a multimedia framework used for processing audio, video, and other media formats.

Its ecosystem includes:

| Component | Purpose |
|---|---|
| `ffmpeg` | Convert, encode, decode, filter, record, and stream media |
| `ffprobe` | Inspect media streams, codecs, formats, and metadata |
| `ffplay` | Play and test media |
| `libavcodec` | Audio and video codec support |
| `libavformat` | Container and format handling |
| `libavfilter` | Audio and video filters |
| `libswscale` | Video scaling and pixel-format conversion |
| `libswresample` | Audio resampling |

Check which formats, codecs, encoders, and filters your installed build supports:

```bash
ffmpeg -formats
ffmpeg -codecs
ffmpeg -encoders
ffmpeg -filters
```

Official documentation: [FFmpeg Documentation](https://ffmpeg.org/documentation.html)

### 🖆 How yt-dlp and FFmpeg Work Together

Many platforms provide video and audio as separate streams. yt-dlp downloads those streams, while FFmpeg can combine or process them.

```text
                    yt-dlp
                       |
           ┌───────────┼───────────┐
           ↓           ↓           ↓
         Video       Audio      Subtitles
           |           |           |
           └───────────┼───────────┘
                       ↓
                    FFmpeg
                       |
           ┌───────────┼───────────┐
           ↓           ↓           ↓
          Merge      Convert     Process
                       |
                       ↓
                  Final Media
```

In simple terms:

```text
yt-dlp  → Download
FFmpeg  → Merge / Convert / Process
FFprobe → Inspect
FFplay  → Play / Test
```

### 🖆 Container vs Codec

Understanding the difference between a container and a codec is important when selecting formats and converting downloaded media.

**Containers** hold media streams and related information.

Examples:

```text
MP4
MKV
MOV
WebM
AVI
```

**Video codecs** encode and decode video.

Examples:

```text
H.264
H.265 / HEVC
AV1
VP9
ProRes
```

**Audio codecs** encode and decode audio.

Examples:

```text
AAC
MP3
Opus
Vorbis
FLAC
PCM
```

A media file can contain different combinations:

```text
video.mp4
|
├── Container: MP4
├── Video: H.264
└── Audio: AAC
```

```text
video.mkv
|
├── Container: Matroska
├── Video: H.265
└── Audio: Opus
```

Changing a container does not necessarily require re-encoding. FFmpeg can sometimes copy existing streams into another compatible container using `-c copy`. This operation is called **remuxing**.

### 🖆 Prerequisites

This guide assumes:

* Ubuntu Linux
* Internet connection
* Terminal access
* `sudo` privileges for system-wide installation

Check your Ubuntu version:

```bash
lsb_release -a
```

Alternatively:

```bash
cat /etc/os-release
```

# 🗁 Installation and Verification

### 🖆 Install FFmpeg

Update package lists and install FFmpeg:

```bash
sudo apt update
sudo apt install ffmpeg -y
```

Ubuntu's native package is a convenient choice for command-line multimedia tools.

Verify the installation:

```bash
ffmpeg -version
ffprobe -version
ffplay -version
```

Check executable locations:

```bash
which ffmpeg
which ffprobe
which ffplay
```

### 🖆 Install yt-dlp

Install curl:

```bash
sudo apt update
sudo apt install curl -y
```

Download the latest standalone yt-dlp binary:

```bash
sudo curl -L \
  https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp \
  -o /usr/local/bin/yt-dlp
```

Make it executable:

```bash
sudo chmod a+rx /usr/local/bin/yt-dlp
```

Verify:

```bash
yt-dlp --version
which yt-dlp
```

Expected executable path:

```text
/usr/local/bin/yt-dlp
```

### 🖆 Install a JavaScript Runtime

Some YouTube extraction workflows require a supported JavaScript runtime to solve player challenges.

Deno is one available option.

Install Deno using its official installer:

```bash
curl -fsSL https://deno.land/install.sh | sh
```

Add Deno to the current terminal's PATH:

```bash
export PATH="$HOME/.deno/bin:$PATH"
```

Make the PATH configuration permanent for Bash:

```bash
echo 'export PATH="$HOME/.deno/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
deno --version
which deno
```

Expected executable path:

```text
/home/YOUR_USERNAME/.deno/bin/deno
```

The exact installation path may vary depending on the installation method.

### 🖆 Verify All Installations

Run:

```bash
ffmpeg -version
ffprobe -version
ffplay -version
yt-dlp --version
deno --version
```

### 🖆 Test a YouTube Download

Download the best available MP4 video up to 1080p with M4A audio:

```bash
yt-dlp \
  --remote-components ejs:npm \
  -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/b[height<=1080][ext=mp4]/best" \
  --merge-output-format mp4 \
  --embed-thumbnail \
  --no-playlist \
  "https://youtu.be/VIDEO_ID"
```

Replace the example URL with the actual video URL.

Command options:

* `--remote-components ejs:npm`: permits yt-dlp to obtain the EJS component from npm when required by the configured extraction workflow.
* `-f`: selects the desired video and audio formats.
* `--merge-output-format mp4`: requests an MP4 container when separate streams need merging.
* `--embed-thumbnail`: embeds the thumbnail when supported.
* `--no-playlist`: downloads only the specified video rather than its containing playlist.

The JavaScript runtime and remote-component requirements depend on the extractor and current yt-dlp configuration. Consult yt-dlp's documentation when extraction requirements change.

### 🖆 Update yt-dlp

For a standalone binary installed in `/usr/local/bin`:

```bash
sudo yt-dlp -U
```

Check the installed version:

```bash
yt-dlp --version
```

If the stable release has a newly reported extractor issue, the nightly channel can be tested:

```bash
sudo yt-dlp --update-to nightly
```

Return to stable:

```bash
sudo yt-dlp --update-to stable
```

### 🖆 Update FFmpeg

Update Ubuntu packages:

```bash
sudo apt update
sudo apt upgrade
```

Verify:

```bash
ffmpeg -version
```

Ubuntu repository versions and upstream FFmpeg releases do not necessarily match. The package version depends on the Ubuntu release and enabled repositories.

# 🗁 yt-dlp Video Downloads

### 🖆 Basic Download

Download a video:

```bash
yt-dlp "YOUTUBE_URL"
```

By default, yt-dlp saves the downloaded file in the current directory.

Check the downloaded file:

```bash
ls -lh
```

### 🖆 Best Available Quality

Download the best available video and audio:

```bash
yt-dlp -f "bv*+ba/b" "YOUTUBE_URL"
```

Format expression:

```text
bv* = Best video format, including formats that may contain audio
ba  = Best audio-only format
/b  = Fallback to the best combined format
```

When separate streams are selected, FFmpeg is normally required to merge them.

### 🖆 List Available Formats

Inspect available formats before downloading:

```bash
yt-dlp -F "YOUTUBE_URL"
```

Equivalent:

```bash
yt-dlp --list-formats "YOUTUBE_URL"
```

Example output:

```text
ID     EXT     RESOLUTION
--------------------------
18     mp4     360p
22     mp4     720p
137    mp4     1080p
271    webm    1440p
313    webm    2160p
140    m4a     audio
251    webm    audio
```

Format IDs are specific to the extracted media. Do not blindly reuse IDs from another video.

### 🖆 Download by Resolution

Maximum 720p:

```bash
yt-dlp \
  -f "bv*[height<=720]+ba/b[height<=720]" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

Maximum 1080p:

```bash
yt-dlp \
  -f "bv*[height<=1080]+ba/b[height<=1080]" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

Maximum 1440p:

```bash
yt-dlp \
  -f "bv*[height<=1440]+ba/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

Maximum 4K:

```bash
yt-dlp \
  -f "bv*[height<=2160]+ba/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

Maximum 8K:

```bash
yt-dlp \
  -f "bv*[height<=4320]+ba/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

These commands set maximum height limits. They do not guarantee that the requested resolution exists.

### 🖆 Download MP4

General MP4 preference:

```bash
yt-dlp \
  -f "bv*+ba/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

Prefer MP4 video and M4A audio:

```bash
yt-dlp \
  -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

The format selector controls which streams are downloaded. The merge option controls the output container when merging is required. It does not convert every codec into a different codec.

### 🖆 Download 1080p MP4

Single video:

```bash
yt-dlp \
  -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/b[height<=1080][ext=mp4]" \
  --merge-output-format mp4 \
  --embed-thumbnail \
  --no-playlist \
  "YOUTUBE_URL"
```

Expected workflow:

```text
Video     → MP4 video stream
Audio     → M4A audio stream
Merge     → MP4 container
Thumbnail → Embedded when supported
Playlist  → Disabled
```

### 🖆 Download 720p MP4

Single video:

```bash
yt-dlp \
  -f "bv*[height<=720][ext=mp4]+ba[ext=m4a]/b[height<=720][ext=mp4]" \
  --merge-output-format mp4 \
  --embed-thumbnail \
  --no-playlist \
  "YOUTUBE_URL"
```

Playlist:

```bash
yt-dlp \
  -f "bv*[height<=720][ext=mp4]+ba[ext=m4a]/b[height<=720][ext=mp4]" \
  --merge-output-format mp4 \
  --write-thumbnail \
  --convert-thumbnails jpg \
  --embed-thumbnail \
  -o "%(playlist)s/%(playlist_index)02d - %(title)s.%(ext)s" \
  "PLAYLIST_URL"
```

If you want to remove temporary thumbnails, use a dedicated download directory and clean only the files generated for that operation. Avoid deleting every JPG file from an unrelated working directory.

### 🖆 Download Playlists

Download an entire playlist:

```bash
yt-dlp "PLAYLIST_URL"
```

Download the best available quality:

```bash
yt-dlp \
  -f "bv*+ba/b" \
  --merge-output-format mp4 \
  "PLAYLIST_URL"
```

Download items 1–10:

```bash
yt-dlp \
  --playlist-items 1-10 \
  "PLAYLIST_URL"
```

Download specific items:

```bash
yt-dlp \
  --playlist-items 1,5,10 \
  "PLAYLIST_URL"
```

Download items 1–10 and 20–25:

```bash
yt-dlp \
  --playlist-items 1-10,20-25 \
  "PLAYLIST_URL"
```

### 🖆 Download a Single Video from a Playlist

Use:

```bash
yt-dlp \
  --no-playlist \
  "YOUTUBE_URL"
```

This prevents yt-dlp from downloading the entire containing playlist when the supplied URL includes playlist information.

### 🖆 Continue Interrupted Downloads

Continue an interrupted download:

```bash
yt-dlp -c "YOUTUBE_URL"
```

The `-c` option enables continuation where the server and download format support it.

### 🖆 Download Using an Archive

Maintain a record of already downloaded videos:

```bash
yt-dlp \
  --download-archive archive.txt \
  "PLAYLIST_URL"
```

The archive stores downloaded video IDs.

Future runs skip entries already recorded in the archive.

This is useful for regularly downloading new uploads from a channel or playlist.

# 🗁 yt-dlp Audio Downloads

### 🖆 Audio Only

Download the best available audio:

```bash
yt-dlp -f "ba" "YOUTUBE_URL"
```

Equivalent:

```bash
yt-dlp -f "bestaudio" "YOUTUBE_URL"
```

### 🖆 Extract MP3

Basic MP3 extraction:

```bash
yt-dlp \
  -x \
  --audio-format mp3 \
  "YOUTUBE_URL"
```

The `-x` option means:

```text
Extract audio
```

FFmpeg performs the conversion.

### 🖆 MP3 320K

```bash
yt-dlp \
  -f "ba/b" \
  --extract-audio \
  --audio-format mp3 \
  --audio-quality 320K \
  --no-playlist \
  -o "%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

Output:

```text
Song Title.mp3
```

`320K` specifies the target MP3 bitrate. It does not create additional source quality. Converting a lower-quality source to 320 kbps cannot restore information that was not present in the original.

### 🖆 MP3 with Thumbnail

```bash
yt-dlp \
  -f "ba/b" \
  --extract-audio \
  --audio-format mp3 \
  --audio-quality 320K \
  --write-thumbnail \
  --convert-thumbnails jpg \
  --embed-thumbnail \
  --no-playlist \
  -o "%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

Thumbnail workflow:

```text
Source
  |
  ↓
Download audio
  |
  ↓
Convert to MP3
  |
  ↓
Download thumbnail
  |
  ↓
Convert thumbnail to JPG
  |
  ↓
Embed artwork when supported
  |
  ↓
Final MP3
```

### 🖆 Download Playlist as MP3

```bash
yt-dlp \
  -f "ba/b" \
  --extract-audio \
  --audio-format mp3 \
  --audio-quality 320K \
  --write-thumbnail \
  --convert-thumbnails jpg \
  --embed-thumbnail \
  -o "%(playlist)s/%(playlist_index)02d - %(title)s.%(ext)s" \
  "PLAYLIST_URL"
```

Example output:

```text
Playlist Name/
├── 01 - Song One.mp3
├── 02 - Song Two.mp3
├── 03 - Song Three.mp3
└── ...
```

The output template uses:

```bash
%(playlist)s/
```

to create a playlist directory.

```bash
%(playlist_index)02d
```

to create two-digit numbering.

```bash
%(title)s
```

to use the video title.

### 🖆 Other Audio Formats

M4A:

```bash
yt-dlp \
  -x \
  --audio-format m4a \
  "YOUTUBE_URL"
```

FLAC:

```bash
yt-dlp \
  -x \
  --audio-format flac \
  "YOUTUBE_URL"
```

WAV:

```bash
yt-dlp \
  -x \
  --audio-format wav \
  "YOUTUBE_URL"
```

Opus:

```bash
yt-dlp \
  -x \
  --audio-format opus \
  "YOUTUBE_URL"
```

FFmpeg performs the conversion. Converting lossy audio into a lossless container or codec does not restore the original lost audio information.

### 🖆 Audio Quality Options

For MP3:

```bash
--audio-quality 128K
--audio-quality 192K
--audio-quality 256K
--audio-quality 320K
```

For better source-quality preservation, consider downloading the original available audio format instead of transcoding it:

```bash
yt-dlp -f "ba" "YOUTUBE_URL"
```

# 🗁 Subtitles, Thumbnails, and Metadata

### 🖆 List Available Subtitles

```bash
yt-dlp --list-subs "YOUTUBE_URL"
```

### 🖆 Download English Subtitles

```bash
yt-dlp \
  --write-subs \
  --sub-langs en \
  "YOUTUBE_URL"
```

### 🖆 Download Automatic Subtitles

```bash
yt-dlp \
  --write-auto-subs \
  --sub-langs en \
  "YOUTUBE_URL"
```

### 🖆 Download Multiple Subtitle Languages

```bash
yt-dlp \
  --write-subs \
  --sub-langs "en,bn" \
  "YOUTUBE_URL"
```

### 🖆 Convert Subtitles to SRT

```bash
yt-dlp \
  --write-subs \
  --sub-langs en \
  --convert-subs srt \
  "YOUTUBE_URL"
```

### 🖆 Embed Subtitles

```bash
yt-dlp \
  -f "bv*+ba/b" \
  --merge-output-format mkv \
  --write-subs \
  --sub-langs en \
  --embed-subs \
  "YOUTUBE_URL"
```

MKV is a flexible container for multiple subtitle formats. MP4 subtitle support is more limited and may require conversion to a compatible subtitle codec.

### 🖆 Download Thumbnail

```bash
yt-dlp \
  --write-thumbnail \
  "YOUTUBE_URL"
```

Convert the downloaded thumbnail to JPG:

```bash
yt-dlp \
  --write-thumbnail \
  --convert-thumbnails jpg \
  "YOUTUBE_URL"
```

### 🖆 Embed Metadata

```bash
yt-dlp \
  --embed-metadata \
  "YOUTUBE_URL"
```

Embed metadata and thumbnail:

```bash
yt-dlp \
  --embed-metadata \
  --embed-thumbnail \
  "YOUTUBE_URL"
```

### 🖆 Download Metadata as JSON

```bash
yt-dlp \
  --write-info-json \
  "YOUTUBE_URL"
```

This saves metadata in a JSON file alongside the media.

To avoid downloading media while collecting metadata:

```bash
yt-dlp \
  --skip-download \
  --write-info-json \
  "YOUTUBE_URL"
```

### 🖆 Download Description

```bash
yt-dlp \
  --write-description \
  "YOUTUBE_URL"
```

### 🖆 Download Comments

Where supported by the extractor:

```bash
yt-dlp \
  --write-comments \
  "YOUTUBE_URL"
```

# 🗁 Output Organization

### 🖆 Create a Dedicated Download Directory

```bash
mkdir -p ~/Downloads/YouTube
```

Download into it:

```bash
yt-dlp \
  -P ~/Downloads/YouTube \
  "YOUTUBE_URL"
```

### 🖆 Customize Filenames

Use the video title:

```bash
yt-dlp \
  -o "%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

Useful output fields:

```text
%(title)s
%(id)s
%(uploader)s
%(channel)s
%(upload_date)s
%(playlist)s
%(playlist_index)s
%(ext)s
```

### 🖆 Organize by Channel

```bash
yt-dlp \
  -P "$HOME/Downloads/YouTube/%(uploader)s" \
  -o "%(title)s.%(ext)s" \
  "YOUTUBE_URL"
```

Example:

```text
YouTube/
└── Channel Name/
    ├── Video One.mp4
    ├── Video Two.mp4
    └── Video Three.mp4
```

### 🖆 Organize by Playlist

```bash
yt-dlp \
  -P "$HOME/Downloads/YouTube/%(uploader)s/%(playlist)s" \
  -o "%(playlist_index)02d - %(title)s.%(ext)s" \
  "PLAYLIST_URL"
```

Example:

```text
YouTube/
└── Channel/
    └── Playlist/
        ├── 01 - Video One.mp4
        ├── 02 - Video Two.mp4
        └── 03 - Video Three.mp4
```

### 🖆 Avoid Filename Conflicts

Include the video ID in filenames:

```bash
yt-dlp \
  -o "%(title)s [%(id)s].%(ext)s" \
  "YOUTUBE_URL"
```

This is useful when different videos have identical titles.

# 🗁 Browser Cookies and Authentication

### 🖆 Use Browser Cookies

Some websites require an authenticated browser session.

For Chrome:

```bash
yt-dlp \
  --cookies-from-browser chrome \
  "YOUTUBE_URL"
```

For Firefox:

```bash
yt-dlp \
  --cookies-from-browser firefox \
  "YOUTUBE_URL"
```

For Chromium:

```bash
yt-dlp \
  --cookies-from-browser chromium \
  "YOUTUBE_URL"
```

The browser must have an accessible profile containing the required session cookies.

### 🖆 Use a Specific Browser Profile

The browser cookie option supports additional profile selection. Check the installed version's help for the exact syntax:

```bash
yt-dlp --help
```

Search the relevant options:

```bash
yt-dlp --help | grep -A 8 cookies-from-browser
```

### 🖆 Use a Cookies File

```bash
yt-dlp \
  --cookies cookies.txt \
  "YOUTUBE_URL"
```

Cookies are authentication credentials. Keep cookie files private, do not upload them to public repositories, and remove temporary copies when no longer needed.

# 🗁 FFmpeg Media Inspection

### 🖆 Inspect a Media File

Before converting or processing a downloaded file, inspect its streams:

```bash
ffprobe video.mp4
```

More detailed output:

```bash
ffprobe -hide_banner \
  -v error \
  -show_format \
  -show_streams \
  video.mp4
```

### 🖆 Inspect Video Information

```bash
ffprobe -v error \
  -select_streams v:0 \
  -show_entries stream=codec_name,width,height,r_frame_rate \
  -of default=noprint_wrappers=1 \
  video.mp4
```

This reports information such as:

* Video codec
* Width
* Height
* Frame rate

### 🖆 Inspect Audio Information

```bash
ffprobe -v error \
  -select_streams a:0 \
  -show_entries stream=codec_name,sample_rate,channels \
  -of default=noprint_wrappers=1 \
  video.mp4
```

### 🖆 Inspect Metadata

```bash
ffprobe -v quiet \
  -show_entries format_tags \
  video.mp4
```

### 🖆 List FFmpeg Capabilities

Version:

```bash
ffmpeg -version
```

Help:

```bash
ffmpeg -h
```

Full help:

```bash
ffmpeg -h full
```

Formats:

```bash
ffmpeg -formats
```

Codecs:

```bash
ffmpeg -codecs
```

Encoders:

```bash
ffmpeg -encoders
```

Decoders:

```bash
ffmpeg -decoders
```

Filters:

```bash
ffmpeg -filters
```

Protocols:

```bash
ffmpeg -protocols
```

### 🖆 Find Specific Encoders

H.264:

```bash
ffmpeg -encoders | grep libx264
```

H.265:

```bash
ffmpeg -encoders | grep libx265
```

AV1:

```bash
ffmpeg -encoders | grep -i av1
```

Opus:

```bash
ffmpeg -encoders | grep libopus
```

The available encoders depend on the installed FFmpeg build.

# 🗁 FFmpeg Conversion and Remuxing

### 🖆 Understand FFmpeg Syntax

The general command structure is:

```bash
ffmpeg [input-options] -i INPUT [output-options] OUTPUT
```

Example:

```bash
ffmpeg -i input.mkv output.mp4
```

FFmpeg generally follows this workflow:

```text
Input
  |
  ↓
Decode
  |
  ↓
Filter / Process
  |
  ↓
Encode
  |
  ↓
Output
```

### 🖆 Convert MKV to MP4

```bash
ffmpeg -i input.mkv output.mp4
```

This may decode and re-encode the streams depending on the selected output format and default encoder behavior.

### 🖆 Convert MOV to MP4

```bash
ffmpeg -i input.mov output.mp4
```

### 🖆 Convert AVI to MP4

```bash
ffmpeg -i input.avi output.mp4
```

### 🖆 Convert WebM to MP4

```bash
ffmpeg -i input.webm output.mp4
```

### 🖆 Remux Without Re-encoding

When the streams are compatible with the destination container:

```bash
ffmpeg -i input.mkv \
  -map 0 \
  -c copy \
  output.mp4
```

This copies streams instead of decoding and encoding them.

Advantages:

* Very fast processing
* No additional generational quality loss
* Lower CPU usage

Not every codec or stream type is supported by every container. If a stream is incompatible, choose a compatible container or re-encode that stream.

### 🖆 Extract Audio from Video

Copy the audio stream when its codec and output container are compatible:

```bash
ffmpeg -i video.mp4 \
  -vn \
  -c:a copy \
  audio.m4a
```

Convert audio to MP3:

```bash
ffmpeg -i video.mp4 \
  -vn \
  -c:a libmp3lame \
  -b:a 192k \
  audio.mp3
```

`-vn` disables video output.

### 🖆 Convert Audio Formats

WAV to MP3:

```bash
ffmpeg -i input.wav \
  -c:a libmp3lame \
  -b:a 192k \
  output.mp3
```

MP3 to WAV:

```bash
ffmpeg -i input.mp3 output.wav
```

WAV to FLAC:

```bash
ffmpeg -i input.wav output.flac
```

FLAC to MP3:

```bash
ffmpeg -i input.flac \
  -c:a libmp3lame \
  -b:a 192k \
  output.mp3
```

MP3 to AAC:

```bash
ffmpeg -i input.mp3 \
  -c:a aac \
  -b:a 192k \
  output.m4a
```

MP3 to Opus:

```bash
ffmpeg -i input.mp3 \
  -c:a libopus \
  -b:a 128k \
  output.opus
```

### 🖆 Convert Video to H.264 MP4

A compatibility-oriented conversion:

```bash
ffmpeg -i input.mkv \
  -c:v libx264 \
  -preset medium \
  -crf 23 \
  -c:a aac \
  -b:a 192k \
  output.mp4
```

### 🖆 Understand CRF

CRF means **Constant Rate Factor**.

For x264, approximate starting points are:

| CRF | General result |
|---:|---|
| 18 | Very high quality, larger file |
| 20 | High quality |
| 23 | General-purpose starting point |
| 26 | Smaller file |
| 28 | More compression |

Lower CRF generally means higher quality and larger files. Higher CRF generally means more compression and smaller files.

These values are not universal quality guarantees. Evaluate the result using your actual content.

### 🖆 Convert to H.265 / HEVC

```bash
ffmpeg -i input.mp4 \
  -c:v libx265 \
  -crf 28 \
  -c:a aac \
  output.mp4
```

H.265 can provide better compression than H.264 at comparable visual quality, but encoding can be slower and device compatibility varies.

### 🖆 Convert to AV1

If your FFmpeg build includes an AV1 encoder such as `libsvtav1`:

```bash
ffmpeg -i input.mp4 \
  -c:v libsvtav1 \
  -c:a libopus \
  output.mkv
```

Check available AV1 encoders:

```bash
ffmpeg -encoders | grep -i av1
```

Do not assume a particular encoder is installed.

### 🖆 Control File Size with Bitrate

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 \
  -b:v 2M \
  -c:a aac \
  -b:a 128k \
  output.mp4
```

This targets approximately:

```text
Video: 2 Mbps
Audio: 128 kbps
```

Bitrate-based encoding is useful when you need more predictable file-size or bandwidth characteristics.

### 🖆 Two-Pass Encoding

Two-pass encoding can help when targeting a specific average bitrate.

First pass:

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 \
  -b:v 2M \
  -pass 1 \
  -an \
  -f null /dev/null
```

Second pass:

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 \
  -b:v 2M \
  -pass 2 \
  -c:a aac \
  -b:a 128k \
  output.mp4
```

### 🖆 Understand Encoding Presets

Common x264 presets:

```text
ultrafast
superfast
veryfast
faster
fast
medium
slow
slower
veryslow
```

General principle:

```text
Faster preset
    ↓
Less encoding time
    ↓
Usually larger file at comparable quality

Slower preset
    ↓
More encoding time
    ↓
Usually smaller file at comparable quality
```

A reasonable starting point:

```bash
-preset medium
```

Use a faster preset when encoding speed is more important than compression efficiency.

# 🗁 FFmpeg Stream Mapping

### 🖆 Understand Stream Mapping

A media file may contain multiple streams:

```text
movie.mkv
|
├── Stream 0:0 → Video
├── Stream 0:1 → English audio
├── Stream 0:2 → Bengali audio
├── Stream 0:3 → Subtitle
└── Stream 0:4 → Subtitle
```

FFmpeg uses `-map` to select streams.

### 🖆 Select the First Video Stream

```bash
-map 0:v:0
```

### 🖆 Select the First Audio Stream

```bash
-map 0:a:0
```

### 🖆 Select the Second Audio Stream

```bash
-map 0:a:1
```

### 🖆 Select the First Subtitle Stream

```bash
-map 0:s:0
```

### 🖆 Keep a Specific Audio Track

```bash
ffmpeg -i movie.mkv \
  -map 0:v:0 \
  -map 0:a:1 \
  -c copy \
  output.mkv
```

### 🖆 Keep All Video and Audio Streams

```bash
ffmpeg -i movie.mkv \
  -map 0:v \
  -map 0:a \
  -c copy \
  output.mkv
```

### 🖆 Keep Only Video

```bash
ffmpeg -i input.mkv \
  -map 0:v:0 \
  -c:v copy \
  output.mkv
```

### 🖆 Keep Only Audio

```bash
ffmpeg -i input.mkv \
  -map 0:a:0 \
  -c:a copy \
  output.m4a
```

### 🖆 Replace Original Audio

Replace a video's audio with another audio file:

```bash
ffmpeg \
  -i video.mp4 \
  -i music.mp3 \
  -map 0:v:0 \
  -map 1:a:0 \
  -c:v copy \
  -c:a aac \
  output.mp4
```

This keeps the original video stream and encodes the replacement audio as AAC.

### 🖆 Mix Two Audio Streams

```bash
ffmpeg \
  -i video.mp4 \
  -i music.mp3 \
  -filter_complex "[0:a][1:a]amix=inputs=2:duration=first" \
  -c:v copy \
  -c:a aac \
  output.mp4
```

This mixes the original audio with the additional audio track. Adjust volume levels when the combined audio becomes too loud.

# 🗁 FFmpeg Video and Audio Filters

### 🖆 Understand Filters

FFmpeg provides video and audio filters.

Video filters use:

```bash
-vf
```

Audio filters use:

```bash
-af
```

Example:

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1280:-2,fps=30" \
  output.mp4
```

A filter chain can perform multiple operations:

```text
Scale
  |
  ↓
Frame-rate conversion
  |
  ↓
Crop
  |
  ↓
Overlay
  |
  ↓
Encode
```

### 🖆 Resize Video

Resize to 1920×1080:

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1920:1080" \
  output.mp4
```

Resize to 1280×720:

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1280:720" \
  output.mp4
```

Maintain aspect ratio:

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1280:-2" \
  output.mp4
```

The `-2` instructs FFmpeg to calculate the other dimension while maintaining an even dimension suitable for many video encoders.

### 🖆 Change Frame Rate

Convert to 30 FPS:

```bash
ffmpeg -i input.mp4 \
  -vf "fps=30" \
  output.mp4
```

### 🖆 Crop Video

```bash
ffmpeg -i input.mp4 \
  -vf "crop=1280:720:0:0" \
  output.mp4
```

Syntax:

```text
crop=width:height:x:y
```

For example:

```text
crop=1280:720:100:50
```

### 🖆 Rotate Video

Rotate 90 degrees clockwise:

```bash
ffmpeg -i input.mp4 \
  -vf "transpose=1" \
  output.mp4
```

Rotate 90 degrees counter-clockwise:

```bash
ffmpeg -i input.mp4 \
  -vf "transpose=2" \
  output.mp4
```

### 🖆 Extract a Thumbnail

Extract a frame at 10 seconds:

```bash
ffmpeg -ss 00:00:10 \
  -i video.mp4 \
  -frames:v 1 \
  thumbnail.jpg
```

Create one thumbnail every 10 seconds:

```bash
ffmpeg -i video.mp4 \
  -vf "fps=1/10" \
  thumb_%04d.jpg
```

### 🖆 Add a Watermark

```bash
ffmpeg -i video.mp4 \
  -i logo.png \
  -filter_complex "overlay=10:10" \
  output.mp4
```

Place the watermark at the bottom-right:

```bash
ffmpeg -i video.mp4 \
  -i logo.png \
  -filter_complex "overlay=W-w-20:H-h-20" \
  output.mp4
```

### 🖆 Adjust Audio Volume

Increase volume:

```bash
ffmpeg -i input.mp4 \
  -af "volume=2" \
  output.mp4
```

Reduce volume:

```bash
ffmpeg -i input.mp4 \
  -af "volume=0.5" \
  output.mp4
```

Normalize audio:

```bash
ffmpeg -i input.mp4 \
  -af loudnorm \
  output.mp4
```

### 🖆 Fade Audio In and Out

Fade in:

```bash
ffmpeg -i input.mp3 \
  -af "afade=t=in:st=0:d=3" \
  output.mp3
```

Fade out:

```bash
ffmpeg -i input.mp3 \
  -af "afade=t=out:st=57:d=3" \
  output.mp3
```

Adjust the start time and duration to match the actual media length.

# 🗁 FFmpeg Subtitles and Metadata

### 🖆 Extract Subtitles

Inspect subtitle streams:

```bash
ffprobe -hide_banner input.mkv
```

Extract the first subtitle stream:

```bash
ffmpeg -i input.mkv \
  -map 0:s:0 \
  subtitles.srt
```

The output subtitle format must be supported by the source subtitle codec and FFmpeg's subtitle handling.

### 🖆 Add a Selectable Subtitle Track

```bash
ffmpeg \
  -i video.mp4 \
  -i subtitles.srt \
  -map 0:v:0 \
  -map 0:a? \
  -map 1:0 \
  -c:v copy \
  -c:a copy \
  -c:s mov_text \
  output.mp4
```

The `?` in `-map 0:a?` makes the audio mapping optional.

### 🖆 Burn Subtitles into Video

```bash
ffmpeg -i video.mp4 \
  -vf "subtitles=subtitles.srt" \
  output.mp4
```

Burned subtitles become part of the video image and cannot be switched off as a separate track.

### 🖆 Set Metadata

Set a title:

```bash
ffmpeg -i input.mp4 \
  -metadata title="My Video" \
  -c copy \
  output.mp4
```

Set an artist:

```bash
ffmpeg -i input.mp3 \
  -metadata artist="Artist Name" \
  -c copy \
  output.mp3
```

# 🗁 FFmpeg Editing and Media Operations

### 🖆 Cut a Video

Extract one minute beginning at the one-minute mark:

```bash
ffmpeg -ss 00:01:00 \
  -i input.mp4 \
  -t 00:01:00 \
  output.mp4
```

### 🖆 Fast Cut Without Re-encoding

```bash
ffmpeg -ss 00:01:00 \
  -i input.mp4 \
  -t 00:01:00 \
  -c copy \
  output.mp4
```

Stream-copy cuts are fast, but the exact cut may depend on keyframes and stream structure.

### 🖆 Remove Audio

```bash
ffmpeg -i input.mp4 \
  -an \
  output.mp4
```

`-an` disables audio output.

### 🖆 Remove Video

```bash
ffmpeg -i input.mp4 \
  -vn \
  output.mp3
```

### 🖆 Concatenate Compatible Videos

Create a file named `files.txt`:

```text
file 'video1.mp4'
file 'video2.mp4'
file 'video3.mp4'
```

Concatenate compatible streams:

```bash
ffmpeg -f concat \
  -safe 0 \
  -i files.txt \
  -c copy \
  output.mp4
```

The input files should have compatible stream parameters. If they differ, normalize or transcode them before concatenation.

# 🗁 FFmpeg Hardware Acceleration

### 🖆 Check Available Hardware Acceleration

```bash
ffmpeg -hwaccels
```

Depending on the hardware, drivers, and FFmpeg build, the output may include:

```text
vaapi
cuda
vulkan
qsv
```

### 🖆 Check Hardware Encoders

```bash
ffmpeg -encoders | grep -Ei 'nvenc|vaapi|qsv|amf'
```

NVIDIA encoders:

```bash
ffmpeg -encoders | grep nvenc
```

Intel and AMD Linux systems may use VA-API when the necessary drivers and FFmpeg support are available.

NVIDIA systems may use NVENC when the driver and FFmpeg build support it.

### 🖆 Hardware Acceleration Considerations

Hardware encoding can improve throughput, but:

* Available encoders vary by hardware generation.
* Driver compatibility matters.
* Some formats or filters may not be supported.
* Hardware encoding may produce different quality at the same bitrate compared with software encoding.
* Hardware decoding and hardware encoding are separate capabilities.

Always inspect the actual FFmpeg build and test the output before using a hardware-accelerated command in an automated workflow.

# 🗁 FFmpeg Automation and Development

### 🖆 Batch Video Conversion

Convert every MKV file in the current directory to MP4:

```bash
for file in *.mkv; do
  [ -e "$file" ] || continue

  ffmpeg -i "$file" \
    -c:v libx264 \
    -crf 23 \
    -c:a aac \
    "${file%.mkv}.mp4"
done
```

### 🖆 Batch Audio Conversion

Convert WAV files to MP3:

```bash
for file in *.wav; do
  [ -e "$file" ] || continue

  ffmpeg -i "$file" \
    -c:a libmp3lame \
    -b:a 192k \
    "${file%.wav}.mp3"
done
```

### 🖆 Batch Download with yt-dlp

Create a text file named `urls.txt`:

```text
https://www.youtube.com/watch?v=VIDEO_ID_1
https://www.youtube.com/watch?v=VIDEO_ID_2
https://www.youtube.com/watch?v=VIDEO_ID_3
```

Download each URL:

```bash
while IFS= read -r url; do
  [ -z "$url" ] && continue
  yt-dlp "$url"
done < urls.txt
```

### 🖆 Create a Download Script

Create a file:

```bash
nano download-video.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

if [ "$#" -lt 1 ]; then
  echo "Usage: $0 URL"
  exit 1
fi

URL="$1"
OUTPUT_DIR="$HOME/Downloads/YouTube"

mkdir -p "$OUTPUT_DIR"

yt-dlp \
  -f "bv*+ba/b" \
  --merge-output-format mp4 \
  --embed-metadata \
  -P "$OUTPUT_DIR" \
  -o "%(title)s [%(id)s].%(ext)s" \
  "$URL"
```

Make it executable:

```bash
chmod +x download-video.sh
```

Run:

```bash
./download-video.sh "YOUTUBE_URL"
```

### 🖆 Machine-readable FFmpeg Progress

FFmpeg can report progress for automation:

```bash
ffmpeg -i input.mp4 \
  -progress progress.txt \
  output.mp4
```

The progress output can be consumed by a script or application.

### 🖆 FFmpeg with Node.js

A typical backend media-processing architecture:

```text
Node.js API
     |
     ↓
Receive upload
     |
     ↓
Temporary storage
     |
     ↓
FFprobe
     |
     ↓
Inspect media
     |
     ↓
FFmpeg
     |
     ├── Transcode
     ├── Generate thumbnails
     ├── Extract audio
     └── Process metadata
     |
     ↓
Object storage
     |
     ↓
Database
```

Node.js can invoke FFmpeg through `child_process` or a wrapper library.

For production applications, understand the actual FFmpeg command and control its arguments, execution time, resource usage, and output paths.

Never concatenate untrusted user input directly into a shell command. Prefer argument arrays with `spawn()` or an equivalent safe process API.

# 🗁 yt-dlp Configuration

### 🖆 Create a Configuration Directory

Create the configuration directory:

```bash
mkdir -p ~/.config/yt-dlp
```

Create the configuration file:

```bash
nano ~/.config/yt-dlp/config
```

Example configuration:

```text
--no-mtime
--embed-metadata
--embed-thumbnail
--restrict-filenames
-o ~/Downloads/YouTube/%(title)s [%(id)s].%(ext)s
```

The configuration file applies these options to future yt-dlp commands unless overridden.

### 🖆 Use a Custom Configuration File

```bash
yt-dlp \
  --config-locations ~/.config/yt-dlp/config \
  "YOUTUBE_URL"
```

### 🖆 Inspect Available Configuration Options

```bash
yt-dlp --help
```

Search for a particular option:

```bash
yt-dlp --help | grep -i archive
```

# 🗁 Troubleshooting

### 🖆 `yt-dlp: command not found`

Check:

```bash
ls -l /usr/local/bin/yt-dlp
```

Check PATH:

```bash
echo "$PATH"
```

Temporarily add `/usr/local/bin`:

```bash
export PATH="/usr/local/bin:$PATH"
```

Verify:

```bash
yt-dlp --version
```

### 🖆 `ffmpeg: command not found`

Install FFmpeg:

```bash
sudo apt update
sudo apt install ffmpeg -y
```

Verify:

```bash
ffmpeg -version
```

### 🖆 FFmpeg Is Not Detected by yt-dlp

Check:

```bash
which ffmpeg
which ffprobe
```

Specify the FFmpeg directory:

```bash
yt-dlp \
  --ffmpeg-location /usr/bin \
  "YOUTUBE_URL"
```

### 🖆 Download Only Gives Low Resolution

Inspect available formats:

```bash
yt-dlp -F "YOUTUBE_URL"
```

Try selecting separate video and audio streams:

```bash
yt-dlp \
  -f "bv*+ba/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

High-resolution formats frequently require separate video and audio streams. FFmpeg must be available to merge them.

### 🖆 MP3 Conversion Fails

Check FFmpeg:

```bash
ffmpeg -version
```

Retry:

```bash
yt-dlp \
  -x \
  --audio-format mp3 \
  "YOUTUBE_URL"
```

Check that the installed FFmpeg build includes the required MP3 encoder:

```bash
ffmpeg -encoders | grep libmp3lame
```

### 🖆 YouTube Extraction Errors

Update yt-dlp:

```bash
sudo yt-dlp -U
```

Check the installed version:

```bash
yt-dlp --version
```

Check the JavaScript runtime:

```bash
deno --version
```

Check whether the remote-component configuration is supported by the installed version:

```bash
yt-dlp --help | grep -A 5 remote-components
```

Test extraction without downloading:

```bash
yt-dlp \
  --simulate \
  --verbose \
  "YOUTUBE_URL"
```

If necessary, test the nightly build:

```bash
sudo yt-dlp --update-to nightly
```

### 🖆 Authentication or Private Video Errors

Some media requires an authenticated session.

Try browser cookies:

```bash
yt-dlp \
  --cookies-from-browser chrome \
  "YOUTUBE_URL"
```

A video may also be private, deleted, region-restricted, age-restricted, or unavailable to the authenticated account.

### 🖆 Verbose Debugging

Run:

```bash
yt-dlp --verbose "YOUTUBE_URL"
```

For format-related problems:

```bash
yt-dlp \
  --verbose \
  -f "bv*+ba/b" \
  "YOUTUBE_URL"
```

Verbose output can reveal:

* yt-dlp version
* Runtime information
* Extractor details
* Selected formats
* FFmpeg detection
* Network behavior
* Post-processing errors

Remove or redact authentication details before sharing debug logs.

### 🖆 FFmpeg Conversion Fails

Inspect the input:

```bash
ffprobe -hide_banner input.mp4
```

Check available codecs:

```bash
ffmpeg -codecs
```

Check encoders:

```bash
ffmpeg -encoders
```

Run FFmpeg with visible diagnostic output:

```bash
ffmpeg -hide_banner \
  -i input.mp4 \
  output.mp4
```

### 🖆 Output Container Does Not Support a Stream

A stream may not be compatible with the selected container.

Inspect the source:

```bash
ffprobe -hide_banner input.mkv
```

Try a compatible container such as MKV:

```bash
ffmpeg -i input.mp4 \
  -map 0 \
  -c copy \
  output.mkv
```

If you need a particular codec or container combination, re-encode the incompatible stream instead of copying it.

### 🖆 Check FFmpeg Hardware Support

```bash
ffmpeg -hwaccels
```

```bash
ffmpeg -encoders | grep -Ei 'nvenc|vaapi|qsv|amf'
```

A listed hardware interface does not guarantee that the required device, driver, or codec is available and working.

# 🗁 Practical Labs

### 🖆 Lab: Download a Video in 1080p

1. Inspect the available formats.
2. Select an MP4 video stream and M4A audio stream.
3. Merge the streams.
4. Verify the output with FFprobe.

Commands:

```bash
yt-dlp -F "YOUTUBE_URL"
```

```bash
yt-dlp \
  -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/b" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

```bash
ffprobe -hide_banner output.mp4
```

### 🖆 Lab: Extract MP3 with Artwork

```bash
yt-dlp \
  -f "ba" \
  -x \
  --audio-format mp3 \
  --audio-quality 320K \
  --write-thumbnail \
  --convert-thumbnails jpg \
  --embed-thumbnail \
  "YOUTUBE_URL"
```

Verify the output:

```bash
ffprobe -hide_banner output.mp3
```

### 🖆 Lab: Download a Playlist with an Archive

```bash
yt-dlp \
  --download-archive archive.txt \
  -f "bv*+ba/b" \
  --merge-output-format mp4 \
  -o "%(playlist)s/%(playlist_index)02d - %(title)s.%(ext)s" \
  "PLAYLIST_URL"
```

Run the command again and verify that previously archived entries are skipped.

### 🖆 Lab: Remux MKV to MP4

Inspect the input:

```bash
ffprobe -hide_banner input.mkv
```

Attempt a stream-copy remux:

```bash
ffmpeg -i input.mkv \
  -map 0 \
  -c copy \
  output.mp4
```

Verify the output:

```bash
ffprobe -hide_banner output.mp4
```

If a stream is incompatible with MP4, select a compatible stream or re-encode it.

### 🖆 Lab: Convert Video to H.264

```bash
ffmpeg -i input.mkv \
  -c:v libx264 \
  -preset medium \
  -crf 23 \
  -c:a aac \
  -b:a 192k \
  output.mp4
```

Compare the original and converted files:

```bash
ffprobe -hide_banner input.mkv
ffprobe -hide_banner output.mp4
```

### 🖆 Lab: Extract a Thumbnail

```bash
ffmpeg -ss 00:00:10 \
  -i video.mp4 \
  -frames:v 1 \
  thumbnail.jpg
```

### 🖆 Lab: Create a Batch Download Script

Create a `urls.txt` file containing multiple URLs, then write a Bash script that downloads each entry into a dedicated directory.

Test it with a small list before using it for a large playlist or channel.

# 🗁 Command Reference

### 🖆 yt-dlp Options

| Option | Purpose |
|---|---|
| `-F` | List available formats |
| `-f` | Select formats |
| `-x` | Extract audio |
| `-P` | Set output directory |
| `-o` | Set output template |
| `-c` | Continue interrupted download |
| `--no-playlist` | Download only the specified video |
| `--playlist-items` | Select playlist entries |
| `--download-archive` | Track previously downloaded IDs |
| `--write-subs` | Download subtitles |
| `--write-auto-subs` | Download automatic subtitles |
| `--write-thumbnail` | Download thumbnail |
| `--embed-thumbnail` | Embed thumbnail |
| `--embed-metadata` | Embed metadata |
| `--write-info-json` | Save metadata as JSON |
| `--cookies-from-browser` | Read browser cookies |
| `--cookies` | Use a cookies file |
| `--ffmpeg-location` | Specify FFmpeg location |
| `--verbose` | Enable detailed diagnostic output |
| `--simulate` | Simulate without downloading media |
| `--config-locations` | Specify configuration files |

### 🖆 FFmpeg Options

| Option | Purpose |
|---|---|
| `-i` | Input |
| `-c:v` | Video codec |
| `-c:a` | Audio codec |
| `-c copy` | Copy streams without re-encoding |
| `-vn` | Disable video |
| `-an` | Disable audio |
| `-sn` | Disable subtitles |
| `-map` | Select streams |
| `-vf` | Video filter |
| `-af` | Audio filter |
| `-filter_complex` | Complex filter graph |
| `-b:v` | Video bitrate |
| `-b:a` | Audio bitrate |
| `-crf` | Quality factor |
| `-preset` | Encoding speed/compression trade-off |
| `-r` | Frame rate |
| `-s` | Video size |
| `-ar` | Audio sample rate |
| `-ac` | Audio channels |
| `-ss` | Seek/start time |
| `-t` | Duration |
| `-to` | End position |
| `-y` | Overwrite output |
| `-n` | Never overwrite output |
| `-metadata` | Set metadata |
| `-progress` | Write machine-readable progress |

# 🗁 Recommended Daily Workflow

### 🖆 Video Download

```bash
yt-dlp "YOUTUBE_URL"
```

### 🖆 Best Video and Audio

```bash
yt-dlp -f "bv*+ba/b" "YOUTUBE_URL"
```

### 🖆 Best MP4

```bash
yt-dlp \
  -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" \
  --merge-output-format mp4 \
  "YOUTUBE_URL"
```

### 🖆 1080p MP4

```bash
yt-dlp \
  -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/b[height<=1080][ext=mp4]" \
  --merge-output-format mp4 \
  --no-playlist \
  "YOUTUBE_URL"
```

### 🖆 MP3 320K

```bash
yt-dlp \
  -x \
  --audio-format mp3 \
  --audio-quality 320K \
  "YOUTUBE_URL"
```

### 🖆 MP3 with Thumbnail

```bash
yt-dlp \
  -x \
  --audio-format mp3 \
  --audio-quality 320K \
  --write-thumbnail \
  --convert-thumbnails jpg \
  --embed-thumbnail \
  "YOUTUBE_URL"
```

### 🖆 List Formats

```bash
yt-dlp -F "YOUTUBE_URL"
```

### 🖆 Download Playlist

```bash
yt-dlp "PLAYLIST_URL"
```

### 🖆 Continue Download

```bash
yt-dlp -c "YOUTUBE_URL"
```

### 🖆 Download Archive

```bash
yt-dlp \
  --download-archive archive.txt \
  "PLAYLIST_URL"
```

### 🖆 Browser Cookies

```bash
yt-dlp \
  --cookies-from-browser chrome \
  "YOUTUBE_URL"
```

### 🖆 Inspect Media

```bash
ffprobe -hide_banner video.mp4
```

### 🖆 Remux Media

```bash
ffmpeg -i input.mkv \
  -c copy \
  output.mp4
```

### 🖆 Debug

```bash
yt-dlp --verbose "YOUTUBE_URL"
```

### 🖆 Update yt-dlp

```bash
sudo yt-dlp -U
```

# 🗁 Learning Roadmap

### 🖆 Level 1: Download Fundamentals

* yt-dlp installation
* Basic downloads
* Format inspection
* Video and audio selection
* Output templates

### 🖆 Level 2: Media Processing

* FFmpeg installation
* Container and codec concepts
* Remuxing
* Audio extraction
* Video conversion
* Metadata inspection

### 🖆 Level 3: Advanced Downloads

* Playlists and channels
* Subtitles
* Thumbnails
* Cookies and authentication
* Download archives
* Configuration files

### 🖆 Level 4: FFmpeg Processing

* Stream mapping
* Bitrate and CRF
* Encoding presets
* Video and audio filters
* Subtitle processing
* Metadata manipulation

### 🖆 Level 5: Automation

* Bash scripts
* Batch downloads
* Batch conversion
* Error handling
* Progress reporting
* Download archives

### 🖆 Level 6: Advanced Media Workflows

* Hardware acceleration
* Multiple audio and subtitle streams
* Media inspection
* Node.js integration
* Media-processing pipelines
* Server-side processing

# 🗁 References

### 🖆 Official yt-dlp Resources

* [yt-dlp GitHub Repository](https://github.com/yt-dlp/yt-dlp)
* [yt-dlp Documentation](https://github.com/yt-dlp/yt-dlp#readme)
* [yt-dlp Command-Line Options](https://github.com/yt-dlp/yt-dlp#usage-and-options)
* [yt-dlp FAQ](https://github.com/yt-dlp/yt-dlp#faq)

### 🖆 Official FFmpeg Resources

* [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
* [FFmpeg Formats](https://ffmpeg.org/ffmpeg-formats.html)
* [FFmpeg Codecs](https://ffmpeg.org/ffmpeg-codecs.html)
* [FFmpeg Filters](https://ffmpeg.org/ffmpeg-filters.html)
* [FFmpeg Download and Releases](https://ffmpeg.org/download.html)

### 🖆 Ubuntu Resources

* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Ubuntu Packages](https://packages.ubuntu.com/)

# 🗁 Conclusion

The combination of yt-dlp, FFmpeg, and FFprobe provides a flexible command-line multimedia workflow.

The responsibilities are straightforward:

```text
yt-dlp
  |
  └── Download media

FFprobe
  |
  └── Inspect streams and metadata

FFmpeg
  |
  ├── Merge streams
  ├── Remux containers
  ├── Convert codecs
  ├── Extract audio
  ├── Process subtitles
  ├── Apply filters
  └── Automate media processing
```

For everyday use, learn format selection, output templates, playlists, audio extraction, and metadata embedding first. Then build on that foundation with FFmpeg stream mapping, remuxing, encoding, filters, and Bash automation.
