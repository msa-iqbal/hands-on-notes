# Microphone API

The **Microphone API** allows web applications to access a user's microphone and capture live audio.

Microphone access is provided primarily through the Media Capture and Streams API using `navigator.mediaDevices.getUserMedia()`.

The captured audio can be used for:

* Voice recording
* Voice and video calls
* Audio conferencing
* Voice messages
* Speech recognition
* Audio visualization
* Noise analysis
* Live audio streaming
* Voice-controlled applications

The browser provides audio as a MediaStream containing one or more audio tracks.

# 🗁 How Microphone Access Works

A web application requests microphone access through `getUserMedia()`.

The browser requests permission when necessary. If access is granted, the application receives an audio stream.

```text
Web Application
      |
      | getUserMedia({ audio: true })
      |
      v
Browser Permission
      |
      | User grants access
      |
      v
Microphone Device
      |
      | Live audio
      |
      v
MediaStream
      |
      +------ Audio Processing
      |
      +------ Audio Recording
      |
      +------ Voice Communication
```

The application can process, record, or transmit the captured audio.

# 🗁 Requesting Microphone Access

Use `getUserMedia()` with the `audio` constraint.

```javascript
async function startMicrophone() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      audio: true,
    });

    console.log("Microphone stream:", stream);

    return stream;
  } catch (error) {
    console.error("Microphone access failed:", error);
  }
}

startMicrophone();
```

The returned value is a MediaStream containing audio tracks.

The browser may display a permission prompt if microphone access has not already been granted.

# 🗁 Audio Constraints

The `getUserMedia()` method accepts an audio constraints object.

These constraints allow an application to request specific audio processing and capture characteristics.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: {
    echoCancellation: true,
    noiseSuppression: true,
    autoGainControl: true,
  },
});
```

Common audio constraints include:

| Constraint | Description |
| --- | --- |
| `echoCancellation` | Requests echo cancellation |
| `noiseSuppression` | Requests background noise suppression |
| `autoGainControl` | Requests automatic audio level adjustment |
| `sampleRate` | Requests a sampling frequency |
| `sampleSize` | Requests the number of bits per sample |
| `channelCount` | Requests the number of audio channels |
| `deviceId` | Selects a specific microphone |

Actual settings depend on browser support, operating-system audio processing, and hardware capabilities.

# 🗁 Echo Cancellation

Echo cancellation reduces audio feedback caused by microphone input capturing sound from speakers.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: {
    echoCancellation: true,
  },
});
```

This is particularly useful in:

* Video conferencing
* Voice calls
* Online meetings
* Browser-based communication applications

# 🗁 Noise Suppression

Noise suppression attempts to reduce unwanted background sounds.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: {
    noiseSuppression: true,
  },
});
```

It can improve voice clarity when users are recording or communicating in noisy environments.

# 🗁 Automatic Gain Control

Automatic gain control adjusts microphone input levels automatically.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: {
    autoGainControl: true,
  },
});
```

It helps maintain more consistent audio levels when the speaker's distance from the microphone changes.

# 🗁 Selecting a Specific Microphone

Applications can retrieve available microphones using `enumerateDevices()`.

```javascript
async function getMicrophones() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  return devices.filter(
    (device) => device.kind === "audioinput"
  );
}
```

Each microphone is represented by a MediaDeviceInfo object.

Useful properties include:

* `deviceId`
* `kind`
* `label`
* `groupId`

Request a specific microphone using its device identifier.

```javascript
async function selectMicrophone(deviceId) {
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: {
      deviceId: {
        exact: deviceId,
      },
    },
  });

  return stream;
}
```

The `exact` constraint requires the requested device. If it is unavailable, the request can reject with an `OverconstrainedError`.

Device labels may not be available until the user has granted permission or otherwise made the devices available to the page.

# 🗁 Switching Microphones

A user may want to switch between a built-in microphone, USB microphone, or headset microphone.

The application can stop the current audio track and request another device.

```javascript
let currentStream = null;

async function switchMicrophone(deviceId) {
  currentStream?.getTracks().forEach((track) => {
    track.stop();
  });

  currentStream = await navigator.mediaDevices.getUserMedia({
    audio: {
      deviceId: {
        exact: deviceId,
      },
    },
  });

  return currentStream;
}
```

Stopping the old track releases that track's use of the previous audio source.

# 🗁 Inspecting Audio Track Settings

A MediaStreamTrack provides information about the active audio configuration.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
});

const audioTrack = stream.getAudioTracks()[0];

console.log(audioTrack.kind);
console.log(audioTrack.label);
console.log(audioTrack.enabled);
console.log(audioTrack.muted);
console.log(audioTrack.readyState);
```

Use `getSettings()` to inspect the actual audio settings.

```javascript
const settings = audioTrack.getSettings();

console.log(settings.sampleRate);
console.log(settings.channelCount);
console.log(settings.echoCancellation);
console.log(settings.noiseSuppression);
console.log(settings.autoGainControl);
```

Some settings may be unavailable or omitted depending on browser and device support.

# 🗁 Applying Audio Constraints

You can update supported constraints on an existing audio track using `applyConstraints()`.

```javascript
await audioTrack.applyConstraints({
  echoCancellation: true,
  noiseSuppression: true,
  autoGainControl: true,
});
```

The method returns a Promise.

If the requested constraints cannot be satisfied, the Promise may reject.

# 🗁 Recording Audio with MediaRecorder

The MediaRecorder API allows applications to record microphone audio.

First, request microphone access.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
});
```

Create a MediaRecorder instance.

```javascript
const recorder = new MediaRecorder(stream);

const audioChunks = [];

recorder.addEventListener("dataavailable", (event) => {
  if (event.data.size > 0) {
    audioChunks.push(event.data);
  }
});
```

Start recording:

```javascript
recorder.start();
```

Stop recording:

```javascript
recorder.stop();
```

When recording stops, create a Blob containing the recorded audio.

```javascript
recorder.addEventListener("stop", () => {
  const audioBlob = new Blob(audioChunks, {
    type: recorder.mimeType,
  });

  const audioUrl = URL.createObjectURL(audioBlob);

  console.log(audioUrl);
});
```

The resulting audio can be played using an HTML audio element.

```html
<audio id="audioPlayer" controls></audio>
```

```javascript
audioPlayer.src = audioUrl;
```

The supported recording format depends on the browser. Use `MediaRecorder.isTypeSupported()` before requesting a specific MIME type.

# 🗁 Checking Recording Format Support

Browsers support different audio recording formats and codecs.

Use `MediaRecorder.isTypeSupported()` to check whether a particular format is supported.

```javascript
const mimeType = "audio/webm;codecs=opus";

if (MediaRecorder.isTypeSupported(mimeType)) {
  console.log("Audio format supported");
} else {
  console.log("Audio format not supported");
}
```

Create a recorder with the selected format:

```javascript
const recorder = new MediaRecorder(stream, {
  mimeType: "audio/webm;codecs=opus",
});
```

Do not assume that every browser produces the same recording format.

# 🗁 Recording in Time Slices

The `start()` method optionally accepts a time slice in milliseconds.

This allows the browser to periodically emit recorded data through the `dataavailable` event.

```javascript
const recorder = new MediaRecorder(stream);

recorder.addEventListener("dataavailable", (event) => {
  console.log("Audio chunk:", event.data);
});

recorder.start(1000);
```

The browser periodically produces chunks while recording continues.

This is useful for:

* Streaming recorded chunks to a server
* Processing audio incrementally
* Limiting the amount of audio data held in memory

The time slice is a requested interval, not a guarantee of exact timing.

# 🗁 Microphone Volume Visualization

The Web Audio API can analyze live microphone audio.

The `AudioContext` interface provides an audio-processing environment.

An `AnalyserNode` can measure audio frequency and time-domain data.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
});

const audioContext = new AudioContext();

const source = audioContext.createMediaStreamSource(stream);

const analyser = audioContext.createAnalyser();

source.connect(analyser);

analyser.fftSize = 2048;

const buffer = new Uint8Array(analyser.fftSize);

function analyzeAudio() {
  analyser.getByteTimeDomainData(buffer);

  const average = buffer.reduce(
    (sum, value) => sum + value,
    0
  ) / buffer.length;

  console.log("Average audio level:", average);

  requestAnimationFrame(analyzeAudio);
}

analyzeAudio();
```

This example reads waveform samples from the microphone stream.

For a production volume meter, calculate an RMS value or another suitable signal-level measurement rather than relying on the simple arithmetic average.

# 🗁 Audio Processing with AudioContext

The Web Audio API provides a flexible audio-processing graph.

A typical microphone processing pipeline looks like this:

```text
Microphone
    |
    v
MediaStream
    |
    v
MediaStreamAudioSourceNode
    |
    v
Audio Processing Nodes
    |
    v
Destination / Analyser / Recorder
```

Create an audio source from a microphone stream:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
});

const audioContext = new AudioContext();

const source = audioContext.createMediaStreamSource(stream);

const analyser = audioContext.createAnalyser();

source.connect(analyser);
```

You can connect additional audio nodes to perform filtering, gain adjustment, or other processing.

# 🗁 Muting the Microphone

Use the `enabled` property of an audio track to mute or unmute its media output.

```javascript
const audioTrack = stream.getAudioTracks()[0];
```

Mute:

```javascript
audioTrack.enabled = false;
```

Unmute:

```javascript
audioTrack.enabled = true;
```

This is useful for implementing microphone controls in video conferencing applications.

Disabling the track does not necessarily release the microphone hardware.

To stop microphone capture completely, call `stop()`.

# 🗁 Stopping Microphone Access

Stop audio tracks when microphone access is no longer required.

```javascript
stream.getAudioTracks().forEach((track) => {
  track.stop();
});
```

You can also stop every track in a stream.

```javascript
stream.getTracks().forEach((track) => {
  track.stop();
});
```

Stopping tracks is important when:

* Recording is complete.
* A voice call ends.
* A user leaves a meeting.
* The microphone is switched.
* Audio processing is no longer needed.

A stopped track cannot be restarted. Request a new stream to capture audio again.

# 🗁 Handling Microphone Errors

Microphone access can fail for several reasons.

| Error | Description |
| --- | --- |
| `NotAllowedError` | Permission denied or access blocked |
| `NotFoundError` | No suitable microphone found |
| `NotReadableError` | Microphone cannot be accessed |
| `OverconstrainedError` | Requested audio constraints cannot be satisfied |
| `AbortError` | Audio acquisition was aborted |
| `InvalidStateError` | Document is not in a valid state for the operation |

Example:

```javascript
async function startMicrophone() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      audio: true,
    });

    return stream;
  } catch (error) {
    switch (error.name) {
      case "NotAllowedError":
        console.error("Microphone permission denied");
        break;

      case "NotFoundError":
        console.error("No microphone found");
        break;

      case "NotReadableError":
        console.error("Microphone is unavailable");
        break;

      case "OverconstrainedError":
        console.error("Requested audio settings are unavailable");
        break;

      default:
        console.error("Microphone error:", error);
    }
  }
}
```

# 🗁 Device Change Events

The `devicechange` event allows applications to detect changes in available media devices.

```javascript
navigator.mediaDevices.addEventListener(
  "devicechange",
  async () => {
    const devices =
      await navigator.mediaDevices.enumerateDevices();

    const microphones = devices.filter(
      (device) => device.kind === "audioinput"
    );

    console.log("Available microphones:", microphones);
  }
);
```

This is useful when a user connects or disconnects an external microphone or headset.

# 🗁 Browser Security Requirements

Microphone access is protected by browser security policies.

Important requirements include:

* Use HTTPS or another secure context.
* Request permission before accessing the microphone.
* Respect user permission decisions.
* Use appropriate iframe permissions for embedded applications.
* Handle unavailable devices and permission errors.
* Stop microphone tracks when they are no longer required.

Local development environments such as `localhost` are generally treated as secure contexts.

For an embedded application:

```html
<iframe
  src="https://meeting.example.com"
  allow="microphone"
></iframe>
```

The embedding document's Permissions Policy must also allow microphone access.

# 🗁 Practical Example: Voice Recorder

This example combines microphone access, recording, playback, and cleanup.

HTML:

```html
<div>
  <button id="start">Start Recording</button>
  <button id="stop" disabled>Stop Recording</button>

  <audio id="player" controls></audio>
</div>
```

JavaScript:

```javascript
const startButton = document.querySelector("#start");
const stopButton = document.querySelector("#stop");
const player = document.querySelector("#player");

let stream = null;
let recorder = null;
let chunks = [];
let audioUrl = null;

async function startRecording() {
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      audio: {
        echoCancellation: true,
        noiseSuppression: true,
        autoGainControl: true,
      },
    });

    chunks = [];

    recorder = new MediaRecorder(stream);

    recorder.addEventListener("dataavailable", (event) => {
      if (event.data.size > 0) {
        chunks.push(event.data);
      }
    });

    recorder.addEventListener("stop", () => {
      const blob = new Blob(chunks, {
        type: recorder.mimeType,
      });

      if (audioUrl) {
        URL.revokeObjectURL(audioUrl);
      }

      audioUrl = URL.createObjectURL(blob);

      player.src = audioUrl;

      stream.getTracks().forEach((track) => {
        track.stop();
      });

      stream = null;
    });

    recorder.start();

    startButton.disabled = true;
    stopButton.disabled = false;
  } catch (error) {
    console.error("Unable to start recording:", error);
  }
}

function stopRecording() {
  if (recorder?.state === "recording") {
    recorder.stop();
  }

  startButton.disabled = false;
  stopButton.disabled = true;
}

startButton.addEventListener("click", startRecording);
stopButton.addEventListener("click", stopRecording);

window.addEventListener("pagehide", () => {
  if (recorder?.state === "recording") {
    recorder.stop();
  }

  stream?.getTracks().forEach((track) => {
    track.stop();
  });

  if (audioUrl) {
    URL.revokeObjectURL(audioUrl);
  }
});
```

This example demonstrates the basic microphone recording lifecycle.

# 🗁 Best Practices

* Request microphone access only when necessary.
* Explain why microphone permission is required.
* Allow users to select their preferred microphone.
* Use audio constraints appropriate for the application.
* Inspect actual audio settings with `getSettings()`.
* Handle permission denial and device failures.
* Stop microphone tracks when recording or communication ends.
* Check recording MIME type support.
* Use `AudioContext` for real-time audio processing.
* Avoid keeping microphone streams active unnecessarily.
* Use `MediaRecorder` for recording and the Web Audio API for audio analysis or processing.
* Provide clear microphone mute and recording controls.

# 🗁 Summary

The Microphone API enables browser applications to capture and process live audio through `navigator.mediaDevices.getUserMedia()`.

The returned MediaStream contains audio tracks that can be recorded using MediaRecorder, analyzed using the Web Audio API, or transmitted through real-time communication technologies.

By combining microphone constraints, device selection, audio processing, recording, and proper resource management, developers can build browser-based voice recorders, communication tools, and audio applications.
