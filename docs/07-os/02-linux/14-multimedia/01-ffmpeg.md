# FFmpeg on Linux

FFmpeg is a powerful, open-source multimedia framework used to process audio, video, and other multimedia data.

It provides command-line tools for converting media formats, compressing videos, extracting audio, resizing videos, recording screens, streaming media, processing subtitles, and inspecting multimedia files.

FFmpeg is widely used by developers, system administrators, content creators, media professionals, and automation engineers.

On Linux, FFmpeg is particularly useful for building media-processing workflows, automating video conversion, preparing web-compatible media, and integrating multimedia processing into applications.

### 🖆 What Is FFmpeg?

FFmpeg is a collection of libraries and command-line tools for handling multimedia data.

Its major components include:

| Component | Purpose |
|---|---|
| `ffmpeg` | Processes, converts, records, and streams multimedia |
| `ffprobe` | Inspects multimedia files and streams |
| `ffplay` | Plays multimedia files using FFmpeg libraries |
| `libavcodec` | Provides audio and video encoding and decoding |
| `libavformat` | Handles multimedia containers and protocols |
| `libavfilter` | Provides audio and video filtering |
| `libavutil` | Provides shared multimedia utilities |
| `libswscale` | Handles image scaling and pixel format conversion |
| `libswresample` | Handles audio resampling and format conversion |

FFmpeg supports many multimedia formats, codecs, containers, and streaming protocols.

Official website:

<https://ffmpeg.org/>

Official documentation:

<https://ffmpeg.org/documentation.html>

### 🖆 FFmpeg Architecture

FFmpeg processes multimedia through a pipeline involving input demuxing, decoding, filtering, encoding, and output muxing.

A simplified workflow:

```mermaid
flowchart TD
    A["Input Media"] --> B["Demuxer"]
    B --> C["Decoder"]
    C --> D["Filter Graph"]
    D --> E["Encoder"]
    E --> F["Muxer"]
    F --> G["Output Media"]
```

Important concepts:

* **Container:** Holds audio, video, subtitles, and metadata together.
* **Codec:** Defines how audio or video is encoded and decoded.
* **Demuxer:** Separates streams from a multimedia container.
* **Decoder:** Converts encoded media into a processable representation.
* **Filter:** Modifies audio or video data.
* **Encoder:** Converts processed media into an encoded format.
* **Muxer:** Combines encoded streams into an output container.

A file extension does not necessarily identify its codec. For example, an MP4 file can contain H.264 or H.265 video and AAC audio.

### 🖆 Check Existing FFmpeg Installation

Before installing FFmpeg, check whether it is already available.

Check the version:

```bash
ffmpeg -version
```

Check FFprobe:

```bash
ffprobe -version
```

Check FFplay:

```bash
ffplay -version
```

Locate the executables:

```bash
command -v ffmpeg
command -v ffprobe
command -v ffplay
```

If the commands are unavailable, FFmpeg may not be installed or may not be included in your `PATH`.

### 🖆 Install FFmpeg on Ubuntu and Debian

Update package information:

```bash
sudo apt update
```

Install FFmpeg:

```bash
sudo apt install ffmpeg
```

Verify the installation:

```bash
ffmpeg -version
```

Check the installed package:

```bash
apt policy ffmpeg
```

The version available through Ubuntu or Debian repositories depends on the distribution release and enabled repositories.

### 🖆 Install FFmpeg on Other Linux Distributions

**Fedora**

```bash
sudo dnf install ffmpeg
```

Availability may depend on enabled repositories, including RPM Fusion.

**Arch Linux**

```bash
sudo pacman -S ffmpeg
```

**openSUSE**

```bash
sudo zypper install ffmpeg
```

Package names, codec support, and repository policies can vary between distributions.

### 🖆 Understand FFmpeg Version Information

Display version and build configuration:

```bash
ffmpeg -version
```

The output includes:

* FFmpeg version.
* Compiler information.
* Build configuration.
* Enabled libraries.
* Supported build features.

Display supported formats:

```bash
ffmpeg -formats
```

Display supported codecs:

```bash
ffmpeg -codecs
```

Display supported encoders:

```bash
ffmpeg -encoders
```

Display supported decoders:

```bash
ffmpeg -decoders
```

Display available filters:

```bash
ffmpeg -filters
```

Search for a specific encoder:

```bash
ffmpeg -encoders | grep -i h264
```

### 🖆 Understanding FFmpeg Command Syntax

A typical FFmpeg command follows this structure:

```bash
ffmpeg [global_options] -i input_file [input_options] [output_options] output_file
```

Example:

```bash
ffmpeg -i input.mp4 output.mkv
```

Important options:

| Option | Purpose |
|---|---|
| `-i` | Specifies an input file |
| `-c:v` | Selects the video codec |
| `-c:a` | Selects the audio codec |
| `-b:v` | Sets video bitrate |
| `-b:a` | Sets audio bitrate |
| `-r` | Sets frame rate |
| `-s` | Sets output resolution |
| `-vf` | Applies a video filter |
| `-af` | Applies an audio filter |
| `-ss` | Specifies a seek position |
| `-t` | Specifies an output duration |
| `-map` | Selects input streams |
| `-an` | Disables audio output |
| `-vn` | Disables video output |
| `-y` | Overwrites output files without prompting |
| `-n` | Refuses to overwrite existing output files |
| `-progress` | Reports machine-readable progress |

FFmpeg processes options in order. Input-specific options generally need to appear before the corresponding `-i` input, while output options appear before the output filename.

# 🗁 Inspect Multimedia Files with FFprobe

FFprobe is the companion utility used to inspect multimedia containers and streams.

It is useful for determining:

* File duration.
* Video resolution.
* Frame rate.
* Audio sample rate.
* Video codec.
* Audio codec.
* Bitrate.
* Stream information.
* Container metadata.

### 🖆 Display Basic File Information

```bash
ffprobe input.mp4
```

Display a more readable summary:

```bash
ffprobe -hide_banner input.mp4
```

### 🖆 Inspect Video Information

Display video stream information:

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,width,height,r_frame_rate,bit_rate \
  -of default=noprint_wrappers=1 input.mp4
```

### 🖆 Inspect Audio Information

```bash
ffprobe -v error -select_streams a:0 \
  -show_entries stream=codec_name,sample_rate,channels,channel_layout,bit_rate \
  -of default=noprint_wrappers=1 input.mp4
```

### 🖆 Display Media Duration

```bash
ffprobe -v error -show_entries format=duration \
  -of default=noprint_wrappers=1:nokey=1 input.mp4
```

### 🖆 Display JSON Metadata

JSON output is useful when integrating FFprobe with scripts or applications.

```bash
ffprobe -v error -show_format -show_streams \
  -of json input.mp4
```

This output can be consumed by Python, JavaScript, and other programming languages.

# 🗁 Video Format Conversion

FFmpeg supports conversion between many video containers and codecs.

### 🖆 Convert MP4 to MKV

```bash
ffmpeg -i input.mp4 output.mkv
```

FFmpeg selects compatible default codecs when re-encoding is necessary.

### 🖆 Convert MKV to MP4

```bash
ffmpeg -i input.mkv output.mp4
```

### 🖆 Convert Without Re-Encoding

When the source streams are compatible with the destination container, copy them directly:

```bash
ffmpeg -i input.mkv -c copy output.mp4
```

This avoids video and audio re-encoding.

Advantages:

* Faster processing.
* No additional generation loss.
* Lower CPU usage.

However, stream copying only works when the codecs and stream configuration are supported by the destination container.

### 🖆 Convert Using H.264

```bash
ffmpeg -i input.mov -c:v libx264 -c:a aac output.mp4
```

H.264 is widely supported by browsers, devices, and media players.

### 🖆 Convert Using H.265

```bash
ffmpeg -i input.mp4 -c:v libx265 -c:a aac output.mp4
```

H.265, also known as HEVC, can provide better compression efficiency than H.264 at comparable visual quality.

However, encoding and playback compatibility depend on hardware, software, and licensing considerations.

### 🖆 Convert to WebM

```bash
ffmpeg -i input.mp4 -c:v libvpx-vp9 -c:a libopus output.webm
```

WebM commonly uses VP9 or AV1 video with Opus audio.

### 🖆 Convert to AV1

```bash
ffmpeg -i input.mp4 -c:v libsvtav1 -crf 35 -preset 6 \
  -c:a libopus output.mkv
```

AV1 offers modern compression efficiency, but encoding can require significant CPU resources.

The `libsvtav1` encoder must be available in the installed FFmpeg build.

Check:

```bash
ffmpeg -encoders | grep svtav1
```

# 🗁 Video Compression

Video compression reduces file size by adjusting encoding parameters.

The resulting size and visual quality depend on the codec, bitrate, resolution, frame rate, and content complexity.

### 🖆 Compress Video Using H.264 CRF

```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 23 \
  -preset medium -c:a aac -b:a 128k output.mp4
```

CRF means Constant Rate Factor.

For x264:

* Lower CRF generally produces higher quality and larger files.
* Higher CRF generally produces lower quality and smaller files.

Typical starting values:

| CRF | Approximate Quality |
|---|---|
| 18 | High quality |
| 20 | Very good quality |
| 23 | Balanced quality and size |
| 26 | More compression |
| 28 | Lower quality |

These values are starting points, not universal quality measurements.

### 🖆 Choose an Encoding Preset

Common x264 presets include:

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

Example:

```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 23 \
  -preset slow -c:a aac output.mp4
```

Slower presets generally use more computation to improve compression efficiency.

### 🖆 Compress Video Using a Target Bitrate

```bash
ffmpeg -i input.mp4 -c:v libx264 \
  -b:v 2000k -c:a aac -b:a 128k output.mp4
```

This specifies a target video bitrate of approximately 2 Mbps.

For more controlled bitrate encoding, use two-pass encoding.

First pass:

```bash
ffmpeg -y -i input.mp4 -c:v libx264 \
  -b:v 2000k -pass 1 -an -f null /dev/null
```

Second pass:

```bash
ffmpeg -i input.mp4 -c:v libx264 \
  -b:v 2000k -pass 2 -c:a aac -b:a 128k output.mp4
```

Two-pass encoding is useful when targeting a predictable average video bitrate or approximate file size.

# 🗁 Resize and Scale Videos

The video filter system provides flexible resizing capabilities.

### 🖆 Resize to 1280×720

```bash
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4
```

This forces the specified dimensions and may distort the original aspect ratio.

### 🖆 Preserve Aspect Ratio

Use automatic height calculation:

```bash
ffmpeg -i input.mp4 -vf "scale=1280:-2" output.mp4
```

The `-2` value calculates an even height while preserving the aspect ratio.

### 🖆 Fit Video Within a Maximum Resolution

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1280:720:force_original_aspect_ratio=decrease" \
  output.mp4
```

This scales the video to fit within the specified dimensions without stretching it.

### 🖆 Crop Video

```bash
ffmpeg -i input.mp4 -vf "crop=1280:720" output.mp4
```

A crop filter can also specify the position:

```bash
ffmpeg -i input.mp4 -vf "crop=1280:720:100:50" output.mp4
```

The crop parameters represent width, height, horizontal offset, and vertical offset.

### 🖆 Rotate Video

Rotate clockwise by 90 degrees:

```bash
ffmpeg -i input.mp4 -vf "transpose=1" output.mp4
```

Rotate counterclockwise by 90 degrees:

```bash
ffmpeg -i input.mp4 -vf "transpose=2" output.mp4
```

Other transpose values and filters can handle additional rotation requirements.

# 🗁 Frame Rate Conversion

Frame rate determines how many frames are displayed per second.

Common frame rates include:

* 24 FPS.
* 25 FPS.
* 30 FPS.
* 50 FPS.
* 60 FPS.

### 🖆 Convert to 30 FPS

```bash
ffmpeg -i input.mp4 -r 30 output.mp4
```

### 🖆 Convert to 60 FPS

```bash
ffmpeg -i input.mp4 -r 60 output.mp4
```

Changing the frame rate does not necessarily create new motion information. Depending on the conversion, frames may be duplicated or dropped.

### 🖆 Use an FPS Filter

```bash
ffmpeg -i input.mp4 -vf "fps=30" output.mp4
```

The FPS filter provides explicit frame-rate conversion within the video filtering pipeline.

# 🗁 Extract Audio from Video

FFmpeg can extract audio streams from video files.

### 🖆 Extract Audio Without Re-Encoding

```bash
ffmpeg -i input.mp4 -vn -c:a copy output.aac
```

This works only when the output container supports the source audio codec.

### 🖆 Extract Audio as MP3

```bash
ffmpeg -i input.mp4 -vn -c:a libmp3lame \
  -q:a 2 output.mp3
```

The quality scale is encoder-specific. Lower `-q:a` values generally indicate higher MP3 quality.

### 🖆 Extract Audio as WAV

```bash
ffmpeg -i input.mp4 -vn -c:a pcm_s16le output.wav
```

WAV files containing uncompressed PCM audio can be considerably larger than compressed formats.

### 🖆 Extract Audio as FLAC

```bash
ffmpeg -i input.mp4 -vn -c:a flac output.flac
```

FLAC provides lossless audio compression when the source audio itself is lossless.

Converting a lossy source into FLAC does not restore the original lost information.

# 🗁 Audio Conversion

FFmpeg supports many audio formats and codecs.

### 🖆 Convert MP3 to WAV

```bash
ffmpeg -i input.mp3 output.wav
```

### 🖆 Convert WAV to MP3

```bash
ffmpeg -i input.wav -c:a libmp3lame -b:a 192k output.mp3
```

### 🖆 Convert to FLAC

```bash
ffmpeg -i input.wav -c:a flac output.flac
```

### 🖆 Convert to AAC

```bash
ffmpeg -i input.wav -c:a aac -b:a 192k output.m4a
```

### 🖆 Convert to Opus

```bash
ffmpeg -i input.wav -c:a libopus -b:a 128k output.opus
```

### 🖆 Change Audio Sample Rate

Convert to 48 kHz:

```bash
ffmpeg -i input.wav -ar 48000 output.wav
```

### 🖆 Change Audio Channels

Convert to stereo:

```bash
ffmpeg -i input.wav -ac 2 output.wav
```

Convert to mono:

```bash
ffmpeg -i input.wav -ac 1 output.wav
```

# 🗁 Audio Volume and Filtering

FFmpeg provides audio filters for volume control, normalization, noise reduction, and other processing tasks.

### 🖆 Increase Audio Volume

```bash
ffmpeg -i input.mp3 -af "volume=2.0" output.mp3
```

A multiplier of `2.0` represents approximately a 6 dB increase in amplitude.

Increasing volume too much can cause clipping.

### 🖆 Reduce Audio Volume

```bash
ffmpeg -i input.mp3 -af "volume=0.5" output.mp3
```

### 🖆 Normalize Audio Loudness

```bash
ffmpeg -i input.mp3 \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11" output.mp3
```

This uses loudness normalization targeting:

* Integrated loudness: -16 LUFS.
* True peak: -1.5 dBTP.
* Loudness range: 11 LU.

These values are an example starting point. Appropriate targets depend on the distribution platform and content.

### 🖆 Apply a Fade-In

```bash
ffmpeg -i input.mp3 \
  -af "afade=t=in:st=0:d=3" output.mp3
```

### 🖆 Apply a Fade-Out

```bash
ffmpeg -i input.mp3 \
  -af "afade=t=out:st=27:d=3" output.mp3
```

The example assumes the source is long enough for the specified fade interval.

### 🖆 Remove Audio Noise

FFmpeg includes filters such as `afftdn` for basic frequency-domain noise reduction.

Example:

```bash
ffmpeg -i input.wav -af "afftdn" output.wav
```

Noise reduction settings should be adjusted according to the noise profile and desired audio quality.

# 🗁 Trim and Cut Videos

FFmpeg can extract sections of a video using timestamps.

### 🖆 Extract a 10-Second Clip

```bash
ffmpeg -i input.mp4 -ss 00:00:10 -t 10 output.mp4
```

### 🖆 Extract a Clip Between Two Timestamps

```bash
ffmpeg -i input.mp4 -ss 00:00:30 -to 00:01:00 output.mp4
```

### 🖆 Fast Cutting Without Re-Encoding

```bash
ffmpeg -ss 00:00:30 -i input.mp4 \
  -t 10 -c copy output.mp4
```

Stream-copy cutting is fast, but the resulting start position may not be frame-accurate because video decoding often depends on keyframes.

For accurate cuts, re-encode the output:

```bash
ffmpeg -i input.mp4 -ss 00:00:30 -t 10 \
  -c:v libx264 -crf 20 -c:a aac output.mp4
```

# 🗁 Merge and Concatenate Videos

FFmpeg can combine multiple media files.

### 🖆 Create a File List

Create `files.txt`:

```text
file 'video1.mp4'
file 'video2.mp4'
file 'video3.mp4'
```

### 🖆 Concatenate Compatible Videos Without Re-Encoding

```bash
ffmpeg -f concat -safe 0 -i files.txt \
  -c copy output.mp4
```

This method works best when the input files have compatible streams, codecs, time bases, and other relevant parameters.

### 🖆 Concatenate Videos with Re-Encoding

```bash
ffmpeg -f concat -safe 0 -i files.txt \
  -c:v libx264 -crf 23 -preset medium \
  -c:a aac output.mp4
```

Re-encoding is useful when the input files have incompatible stream configurations.

# 🗁 Combine Audio and Video

You can combine separate audio and video sources into one container.

### 🖆 Add Audio to a Video

```bash
ffmpeg -i video.mp4 -i audio.mp3 \
  -map 0:v:0 -map 1:a:0 \
  -c:v copy -c:a aac output.mp4
```

This copies the video stream and encodes the audio stream.

### 🖆 Replace Existing Audio

```bash
ffmpeg -i video.mp4 -i new-audio.mp3 \
  -map 0:v:0 -map 1:a:0 \
  -c:v copy -c:a aac output.mp4
```

The mapping selects the original video and the new audio.

### 🖆 Add Background Music with Lower Volume

```bash
ffmpeg -i video.mp4 -i music.mp3 \
  -filter_complex "[1:a]volume=0.2[a]" \
  -map 0:v -map "[a]" \
  -c:v copy -c:a aac output.mp4
```

This example replaces the video's original audio with the selected background audio.

# 🗁 Extract Images from Videos

FFmpeg can extract individual frames or image sequences.

### 🖆 Extract a Single Frame

```bash
ffmpeg -i input.mp4 -ss 00:00:05 -frames:v 1 frame.jpg
```

### 🖆 Extract One Frame Every Second

```bash
ffmpeg -i input.mp4 -vf "fps=1" frame_%04d.jpg
```

### 🖆 Extract Thumbnails

```bash
ffmpeg -i input.mp4 -ss 00:00:10 \
  -frames:v 1 thumbnail.jpg
```

### 🖆 Create a Contact Sheet

Extract frames and combine them into a thumbnail sheet:

```bash
ffmpeg -i input.mp4 \
  -vf "fps=1/10,scale=320:-1,tile=4x4" \
  -frames:v 1 contact-sheet.jpg
```

This creates a contact sheet using frames sampled at approximately ten-second intervals.

# 🗁 Create Animated GIFs

FFmpeg can convert video clips into animated GIFs.

### 🖆 Basic Video to GIF

```bash
ffmpeg -i input.mp4 output.gif
```

### 🖆 Create an Optimized GIF

A palette improves color selection and often reduces GIF size.

Generate a palette:

```bash
ffmpeg -i input.mp4 \
  -vf "fps=15,scale=640:-1:flags=lanczos,palettegen" \
  palette.png
```

Generate the GIF:

```bash
ffmpeg -i input.mp4 -i palette.png \
  -filter_complex "fps=15,scale=640:-1:flags=lanczos[x];[x][1:v]paletteuse" \
  output.gif
```

Adjust the frame rate and dimensions to balance visual quality and file size.

# 🗁 Add Subtitles to Videos

FFmpeg supports subtitle streams and subtitle rendering.

### 🖆 Add a Subtitle Stream

```bash
ffmpeg -i input.mp4 -i subtitles.srt \
  -c:v copy -c:a copy -c:s mov_text output.mp4
```

The `mov_text` subtitle codec is commonly used for MP4 subtitle streams.

### 🖆 Burn Subtitles into a Video

```bash
ffmpeg -i input.mp4 \
  -vf "subtitles=subtitles.srt" \
  -c:v libx264 -crf 23 -c:a copy output.mp4
```

Burning subtitles permanently modifies the video image and requires video re-encoding.

### 🖆 Extract Subtitles

```bash
ffmpeg -i input.mkv -map 0:s:0 subtitles.srt
```

The output format must be compatible with the subtitle codec. Some subtitle formats require conversion or additional processing.

# 🗁 Screen Recording on Linux

FFmpeg can record screen content on Linux.

The capture method depends on the display server and desktop environment.

### 🖆 Record a Screen Using X11

A common X11 workflow uses the `x11grab` input device.

```bash
ffmpeg -f x11grab -framerate 30 \
  -video_size 1920x1080 -i :0.0 \
  -c:v libx264 -preset ultrafast -crf 23 \
  recording.mp4
```

The display name and screen dimensions must match your actual X11 session.

Check your display environment:

```bash
echo "$XDG_SESSION_TYPE"
echo "$DISPLAY"
```

### 🖆 Record a Screen Using Wayland

Wayland restricts direct screen capture by ordinary applications.

Use a supported desktop portal or capture tool such as:

* GNOME screen recording and capture interfaces.
* OBS Studio.
* PipeWire-based screen capture tools.

FFmpeg can process captured media from supported PipeWire or other capture sources, but the exact input method depends on the installed environment and FFmpeg build.

### 🖆 Stop Recording

For a foreground FFmpeg recording process, press:

```text
q
```

or use:

```text
Ctrl + C
```

FFmpeg normally finalizes the output container when it receives a graceful shutdown signal.

# 🗁 Streaming with FFmpeg

FFmpeg supports network streaming protocols and multimedia delivery workflows.

### 🖆 Stream to an RTMP Server

```bash
ffmpeg -re -i input.mp4 \
  -c:v libx264 -preset veryfast -b:v 2500k \
  -c:a aac -b:a 128k \
  -f flv rtmp://server.example/live/stream-key
```

Replace the example endpoint with the actual RTMP server URL and stream key.

Avoid exposing stream keys in shell history, shared scripts, or public repositories.

### 🖆 Read an HLS Stream

```bash
ffmpeg -i https://example.com/stream.m3u8 output.mp4
```

### 🖆 Generate HLS Output

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls -hls_time 6 \
  -hls_playlist_type vod \
  output.m3u8
```

FFmpeg also creates the associated media segments.

HLS is widely used for adaptive streaming and HTTP-based media delivery.

# 🗁 Hardware-Accelerated Encoding

FFmpeg supports hardware acceleration through compatible GPU and media APIs.

Available methods depend on the GPU, driver, operating system, and FFmpeg build.

Common technologies include:

| Technology | Typical Hardware |
|---|---|
| VA-API | Intel and AMD GPUs |
| NVENC | NVIDIA GPUs |
| Quick Sync Video | Supported Intel processors |
| VideoToolbox | Apple hardware |
| Vulkan | Supported GPU processing workflows |

### 🖆 Check Hardware Acceleration Support

```bash
ffmpeg -hwaccels
```

Check available encoders:

```bash
ffmpeg -encoders | grep -Ei 'nvenc|vaapi|qsv'
```

Check supported hardware devices:

```bash
ffmpeg -devices
```

### 🖆 NVIDIA NVENC

Check for NVIDIA hardware:

```bash
nvidia-smi
```

Check available NVENC encoders:

```bash
ffmpeg -encoders | grep nvenc
```

Example H.264 encoding:

```bash
ffmpeg -i input.mp4 \
  -c:v h264_nvenc -preset p4 \
  -c:a aac output.mp4
```

The NVIDIA driver and FFmpeg build must support NVENC.

### 🖆 Intel and AMD VA-API

Inspect available VA-API devices:

```bash
ls -l /dev/dri/
```

Common device nodes include:

```text
/dev/dri/card0
/dev/dri/renderD128
```

Check VA-API capabilities:

```bash
vainfo
```

An example VA-API encoding command is:

```bash
ffmpeg -vaapi_device /dev/dri/renderD128 \
  -i input.mp4 \
  -vf "format=nv12,hwupload" \
  -c:v h264_vaapi -b:v 5M \
  -c:a aac output.mp4
```

The GPU must support the requested encoding format, and the installed FFmpeg build must include the VA-API encoder.

### 🖆 Software Encoding vs Hardware Encoding

| Aspect | Software Encoding | Hardware Encoding |
|---|---|---|
| Processing | CPU | Dedicated media hardware or GPU |
| CPU usage | Often higher | Often lower |
| Encoding speed | Depends on CPU and preset | Often faster |
| Quality at similar bitrate | Depends on encoder and settings | Depends on hardware encoder |
| Compatibility | Broad | Hardware-dependent |
| Configuration | Usually simpler | Requires supported drivers and libraries |

Hardware encoding is not automatically better in every situation. Compare quality, file size, performance, and compatibility for your workload.

# 🗁 FFmpeg Batch Processing

FFmpeg can process many files through shell scripts.

### 🖆 Convert All MP4 Files to MKV

```bash
for file in *.mp4; do
  ffmpeg -i "$file" -c copy "${file%.mp4}.mkv"
done
```

### 🖆 Convert All WAV Files to MP3

```bash
for file in *.wav; do
  ffmpeg -i "$file" -c:a libmp3lame \
    -b:a 192k "${file%.wav}.mp3"
done
```

### 🖆 Resize All Videos

```bash
for file in *.mp4; do
  ffmpeg -i "$file" \
    -vf "scale=1280:-2" \
    -c:v libx264 -crf 23 \
    -c:a aac "${file%.mp4}-720p.mp4"
done
```

These examples process files in the current directory. Test batch operations on copies before applying them to important media collections.

# 🗁 FFmpeg Automation with Bash

A simple Bash script can automate video compression.

Create a script:

```bash
nano compress-video.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

if [[ $# -ne 2 ]]; then
  echo "Usage: $0 input.mp4 output.mp4"
  exit 1
fi

input="$1"
output="$2"

if [[ ! -f "$input" ]]; then
  echo "Input file does not exist: $input"
  exit 1
fi

ffmpeg -i "$input" \
  -c:v libx264 \
  -crf 23 \
  -preset medium \
  -c:a aac \
  -b:a 128k \
  "$output"

echo "Compression completed: $output"
```

Make it executable:

```bash
chmod +x compress-video.sh
```

Run it:

```bash
./compress-video.sh input.mp4 compressed.mp4
```

This example demonstrates argument validation, file checking, and automated media conversion.

# 🗁 FFmpeg in Software Development

FFmpeg is frequently integrated into backend systems, media platforms, and automation pipelines.

Common applications include:

* Video upload processing.
* Thumbnail generation.
* Audio extraction.
* Media transcoding.
* Video compression.
* Streaming preparation.
* Subtitle processing.
* Media metadata extraction.
* Automated media quality checks.

### 🖆 Integrate FFmpeg with Node.js

Node.js applications can execute FFmpeg through child processes.

Example:

```javascript
import { spawn } from "node:child_process";

const process = spawn("ffmpeg", [
  "-i",
  "input.mp4",
  "-c:v",
  "libx264",
  "-crf",
  "23",
  "-c:a",
  "aac",
  "output.mp4"
]);

process.stderr.on("data", (data) => {
  console.log(data.toString());
});

process.on("close", (code) => {
  console.log(`FFmpeg exited with code ${code}`);
});
```

FFmpeg commonly writes progress and diagnostic information to standard error.

For production applications:

* Validate uploaded file types.
* Use unique temporary filenames.
* Restrict allowed input formats.
* Avoid constructing shell commands from untrusted input.
* Manage process timeouts.
* Monitor CPU and memory usage.
* Clean up temporary files.
* Limit concurrent transcoding jobs.
* Validate output files before publishing them.

### 🖆 FFmpeg and Backend Architecture

A typical media-processing workflow:

```mermaid
flowchart TD
    A["Client Upload"] --> B["Backend API"]
    B --> C["Validate File"]
    C --> D["Store Original Media"]
    D --> E["Queue Processing Job"]
    E --> F["Worker Executes FFmpeg"]
    F --> G["Generate Video Variants"]
    F --> H["Generate Thumbnails"]
    F --> I["Extract Metadata"]
    G --> J["Object Storage"]
    H --> J
    I --> K["Database"]
    J --> L["CDN or Media Delivery"]
    K --> L
```

This architecture separates upload handling from expensive media processing and makes it easier to scale background workers independently.

# 🗁 FFmpeg Troubleshooting

### 🖆 FFmpeg Command Not Found

Check whether FFmpeg is installed:

```bash
command -v ffmpeg
```

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install ffmpeg
```

### 🖆 Unsupported Codec

Inspect the input file:

```bash
ffprobe -hide_banner input.mp4
```

Check supported encoders:

```bash
ffmpeg -encoders
```

Install a suitable FFmpeg build through your distribution's supported package sources if the required codec is unavailable.

### 🖆 Encoder Not Found

For example, if `libx264` is unavailable:

```bash
ffmpeg -encoders | grep libx264
```

The installed FFmpeg build may not include the requested encoder.

Use a distribution package with the required support or an appropriate FFmpeg build.

### 🖆 Invalid Data or Corrupted Input

Inspect the media:

```bash
ffprobe -v error input.mp4
```

Run a diagnostic decode:

```bash
ffmpeg -v warning -i input.mp4 -f null -
```

This can help identify decoding errors or damaged media streams.

### 🖆 Output File Is Too Large

Consider:

* Increasing CRF for x264 or x265.
* Choosing a slower encoding preset.
* Reducing output resolution.
* Reducing audio bitrate.
* Removing unnecessary streams.
* Choosing a more efficient codec.

Example:

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 26 -preset slow \
  -c:a aac -b:a 96k output.mp4
```

### 🖆 Conversion Is Too Slow

Check CPU usage:

```bash
htop
```

Check available encoders:

```bash
ffmpeg -encoders | grep -Ei 'nvenc|vaapi|qsv'
```

Consider hardware encoding if supported and appropriate for your quality requirements.

### 🖆 Audio and Video Are Out of Sync

Inspect stream timing:

```bash
ffprobe -show_streams -show_format input.mp4
```

Check the input timestamps and stream durations.

For some files, timestamp handling may require options such as:

```bash
ffmpeg -fflags +genpts -i input.mp4 output.mp4
```

The correct approach depends on the source file and the nature of the synchronization problem.

### 🖆 Output Container Does Not Support a Codec

Check the source streams:

```bash
ffprobe -show_streams input.mkv
```

Choose a compatible container or re-encode the incompatible streams.

For example:

```bash
ffmpeg -i input.mkv \
  -c:v libx264 -c:a aac output.mp4
```

# 🗁 FFmpeg Best Practices

* Inspect media files with FFprobe before processing them.
* Understand the difference between containers and codecs.
* Use stream copying when re-encoding is unnecessary.
* Choose encoding settings according to the target platform.
* Use CRF for quality-oriented H.264 encoding workflows.
* Use two-pass encoding when targeting a specific average bitrate.
* Preserve the original files before performing batch operations.
* Verify hardware acceleration before relying on it.
* Test output files after conversion.
* Avoid unnecessary repeated lossy conversions.
* Use temporary directories for automated processing.
* Validate user-uploaded media in backend applications.
* Limit concurrent media-processing jobs.
* Keep FFmpeg updated through trusted package sources.

# 🗁 Practical Exercises

### 🖆 Exercise: Install FFmpeg

1. Update Ubuntu package information.
2. Install FFmpeg.
3. Check the FFmpeg version.
4. Inspect available encoders.
5. Inspect available filters.

### 🖆 Exercise: Inspect a Video

1. Select an MP4 file.
2. Inspect its video codec.
3. Identify its resolution.
4. Check its frame rate.
5. Inspect its audio codec.
6. Export the metadata as JSON.

### 🖆 Exercise: Convert and Compress Video

1. Convert an MP4 file to MKV.
2. Convert a video to H.264.
3. Compress the video using CRF.
4. Resize it to 720p.
5. Compare the original and output file sizes.
6. Compare visual quality.

### 🖆 Exercise: Audio Processing

1. Extract audio from a video.
2. Convert MP3 to WAV.
3. Convert WAV to FLAC.
4. Change the audio sample rate.
5. Apply a volume filter.
6. Add fade-in and fade-out effects.

### 🖆 Exercise: Video Editing

1. Extract a ten-second clip.
2. Rotate a video.
3. Extract a thumbnail.
4. Create an animated GIF.
5. Add subtitles.
6. Concatenate compatible video files.

### 🖆 Exercise: FFmpeg Automation

1. Create a Bash compression script.
2. Accept input and output filenames.
3. Validate input files.
4. Execute FFmpeg.
5. Handle command failures.
6. Test the script with multiple video files.

### 🖆 Exercise: Developer Integration

1. Create a Node.js application.
2. Execute FFmpeg through `child_process`.
3. Capture process output.
4. Handle process completion.
5. Validate generated files.
6. Implement temporary-file cleanup.

# 🗁 Knowledge Check

1. What is FFmpeg?
2. What is the difference between a codec and a container?
3. What is the purpose of FFprobe?
4. What is the difference between demuxing and muxing?
5. What does `-c copy` do?
6. What is the purpose of CRF?
7. How can FFmpeg resize a video while preserving its aspect ratio?
8. How can you extract audio without re-encoding?
9. What is the difference between software and hardware encoding?
10. What is VA-API?
11. How can FFmpeg extract a thumbnail?
12. What is the purpose of the concat demuxer?
13. How can FFmpeg add subtitles to a video?
14. Why should backend applications validate uploaded media?
15. How can FFmpeg be integrated into a Node.js application?

# 🗁 Key Takeaways

* FFmpeg is a powerful multimedia processing framework.
* Its command-line tools include FFmpeg, FFprobe, and FFplay.
* It supports video conversion, compression, resizing, audio processing, and streaming.
* FFprobe provides useful multimedia metadata and stream information.
* Stream copying avoids unnecessary re-encoding when compatible.
* CRF and bitrate-based encoding serve different compression requirements.
* FFmpeg supports software and hardware-accelerated encoding.
* Bash and Node.js can automate multimedia workflows.
* FFmpeg is widely used in backend media-processing architectures.
* Reliable media workflows require validation, monitoring, and careful resource management.

# 🗁 Further Reading

* FFmpeg Official Website: <https://ffmpeg.org/>
* FFmpeg Documentation: <https://ffmpeg.org/documentation.html>
* FFmpeg Command-Line Documentation: <https://ffmpeg.org/ffmpeg.html>
* FFprobe Documentation: <https://ffmpeg.org/ffprobe.html>
* FFmpeg Filters Documentation: <https://ffmpeg.org/ffmpeg-filters.html>
* FFmpeg Formats Documentation: <https://ffmpeg.org/ffmpeg-formats.html>
* FFmpeg Codecs Documentation: <https://ffmpeg.org/ffmpeg-codecs.html>
* FFmpeg Hardware Acceleration: <https://ffmpeg.org/ffmpeg.html#Hardware-Acceleration>
