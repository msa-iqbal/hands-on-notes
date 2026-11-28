# Camera API

The **Camera API** in web development is primarily built on the Media Capture and Streams API, which allows web applications to access cameras and capture live video.

The browser provides camera access through:

* `navigator.mediaDevices.getUserMedia()`
* `MediaStream`
* `MediaStreamTrack`
* HTML `<video>` elements
* Canvas API for capturing video frames

Camera functionality is commonly used in:

* Video conferencing
* Video recording
* Face detection
* QR code scanning
* Document scanning
* Live streaming
* Webcam previews
* Augmented reality applications

# 🗁 How Camera Access Works

A browser application requests access to the camera using `getUserMedia()`.

The browser asks the user for permission when required. If access is granted, the browser returns a MediaStream containing video tracks.

```text
Web Application
      |
      | getUserMedia()
      |
      v
Browser Permission
      |
      | User grants access
      |
      v
Camera Device
      |
      | Live video stream
      |
      v
MediaStream
      |
      v
Video Element / Canvas
```

The application can display, process, record, or transmit the captured video.

# 🗁 Requesting Camera Access

Use `getUserMedia()` with the `video` constraint.

```javascript
async function startCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    console.log("Camera started:", stream);

    return stream;
  } catch (error) {
    console.error("Camera access failed:", error);
  }
}

startCamera();
```

The returned value is a MediaStream object.

It contains the video tracks provided by the selected camera.

# 🗁 Displaying Camera Preview

An HTML `<video>` element can display the camera stream.

```html
<video id="cameraPreview" autoplay playsinline></video>
```

Assign the MediaStream to the element's `srcObject` property.

```javascript
const video = document.querySelector("#cameraPreview");

async function startCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    video.srcObject = stream;
  } catch (error) {
    console.error("Unable to start camera:", error);
  }
}

startCamera();
```

Important video attributes:

| Attribute | Purpose |
| --- | --- |
| `autoplay` | Starts playback automatically |
| `playsinline` | Allows inline playback on supported mobile browsers |
| `muted` | Mutes the video element's audio playback |

A camera preview normally does not need audio, so `muted` is useful when the stream also contains an audio track.

```html
<video
  id="cameraPreview"
  autoplay
  playsinline
  muted
></video>
```

# 🗁 Camera Resolution

You can request a preferred camera resolution through video constraints.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    width: {
      ideal: 1280,
    },

    height: {
      ideal: 720,
    },
  },
});
```

Common resolution examples:

| Resolution | Dimensions |
| --- | --- |
| 480p | 854 × 480 |
| 720p | 1280 × 720 |
| 1080p | 1920 × 1080 |
| 4K | 3840 × 2160 |

These values represent common formats, not guaranteed camera capabilities.

Use `ideal` to express a preference.

Use `exact` or `min` and `max` when the application requires specific constraints.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    width: {
      min: 1280,
      ideal: 1920,
    },

    height: {
      min: 720,
      ideal: 1080,
    },
  },
});
```

The browser attempts to select a configuration that satisfies the constraints.

# 🗁 Frame Rate

The `frameRate` constraint specifies the desired number of video frames per second.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    frameRate: {
      ideal: 30,
    },
  },
});
```

Common frame rates include:

* 24 FPS
* 30 FPS
* 60 FPS

Higher frame rates can produce smoother video but may increase CPU usage, bandwidth consumption, and power usage.

Inspect the actual frame rate:

```javascript
const videoTrack = stream.getVideoTracks()[0];

const settings = videoTrack.getSettings();

console.log(settings.frameRate);
```

# 🗁 Selecting Front and Rear Cameras

Mobile devices commonly have front-facing and rear-facing cameras.

The `facingMode` constraint can request a particular camera direction.

Front-facing camera:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    facingMode: "user",
  },
});
```

Rear-facing camera:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    facingMode: "environment",
  },
});
```

You can also require a specific facing mode.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    facingMode: {
      exact: "environment",
    },
  },
});
```

If the required camera is unavailable, the request may reject with an `OverconstrainedError`.

# 🗁 Switching Cameras

A camera can be switched by stopping the existing video track and requesting another camera.

```javascript
let currentStream = null;

async function switchCamera(facingMode) {
  currentStream?.getTracks().forEach((track) => {
    track.stop();
  });

  currentStream = await navigator.mediaDevices.getUserMedia({
    video: {
      facingMode,
    },
  });

  video.srcObject = currentStream;
}
```

Usage:

```javascript
await switchCamera("user");
await switchCamera("environment");
```

Stopping the old track before requesting the new stream can help release the previous camera resource.

# 🗁 Selecting a Camera by Device ID

Applications can enumerate available cameras and allow users to select a specific device.

```javascript
async function getCameras() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  return devices.filter(
    (device) => device.kind === "videoinput"
  );
}
```

Request a particular camera:

```javascript
async function useCamera(deviceId) {
  const stream = await navigator.mediaDevices.getUserMedia({
    video: {
      deviceId: {
        exact: deviceId,
      },
    },
  });

  return stream;
}
```

Device identifiers and labels may be restricted until the user grants appropriate permission.

# 🗁 Capturing a Video Frame

The Canvas API can capture a still image from a live camera stream.

HTML:

```html
<video id="camera" autoplay playsinline muted></video>

<canvas id="canvas"></canvas>

<button id="captureButton">Capture</button>
```

JavaScript:

```javascript
const video = document.querySelector("#camera");
const canvas = document.querySelector("#canvas");
const captureButton = document.querySelector("#captureButton");

async function startCamera() {
  const stream = await navigator.mediaDevices.getUserMedia({
    video: true,
  });

  video.srcObject = stream;
}

function captureFrame() {
  const context = canvas.getContext("2d");

  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;

  context.drawImage(
    video,
    0,
    0,
    canvas.width,
    canvas.height
  );
}

captureButton.addEventListener("click", captureFrame);

startCamera();
```

The `drawImage()` method copies the current video frame into the canvas.

The captured frame can then be exported as an image.

```javascript
const image = canvas.toDataURL("image/png");

console.log(image);
```

For large images or more efficient file handling, `canvas.toBlob()` is generally preferable to creating a Base64 data URL.

```javascript
canvas.toBlob((blob) => {
  if (!blob) return;

  const imageUrl = URL.createObjectURL(blob);

  console.log(imageUrl);
}, "image/png");
```

Release object URLs when they are no longer needed.

```javascript
URL.revokeObjectURL(imageUrl);
```

# 🗁 Recording Camera Video

The MediaRecorder API can record a MediaStream.

First, obtain camera access.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: true,
  audio: true,
});
```

Create a MediaRecorder instance:

```javascript
const recorder = new MediaRecorder(stream);

const chunks = [];

recorder.addEventListener("dataavailable", (event) => {
  if (event.data.size > 0) {
    chunks.push(event.data);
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

When recording stops, create a Blob from the collected chunks.

```javascript
recorder.addEventListener("stop", () => {
  const blob = new Blob(chunks, {
    type: recorder.mimeType,
  });

  const videoUrl = URL.createObjectURL(blob);

  console.log(videoUrl);
});
```

The resulting Blob can be played, downloaded, or uploaded to a server.

The supported recording format depends on browser capabilities. Use `MediaRecorder.isTypeSupported()` when selecting a specific MIME type.

# 🗁 Camera Track Controls

A MediaStreamTrack provides controls for managing camera capture.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: true,
});

const videoTrack = stream.getVideoTracks()[0];
```

#### Enable and Disable

Use the `enabled` property to control whether the track produces media.

```javascript
videoTrack.enabled = false;
```

Enable it again:

```javascript
videoTrack.enabled = true;
```

Disabling a track generally produces empty video frames rather than releasing the camera hardware.

This is useful for implementing a camera on/off button.

#### Stop Camera

Use `stop()` to end the track.

```javascript
videoTrack.stop();
```

After stopping, the track's `readyState` becomes `ended`.

Stopping a track is different from disabling it. A stopped track cannot be restarted; a new stream must be requested.

# 🗁 Detecting Camera State

MediaStreamTrack provides events and properties for monitoring camera state.

```javascript
const videoTrack = stream.getVideoTracks()[0];

console.log(videoTrack.readyState);
console.log(videoTrack.enabled);
console.log(videoTrack.muted);
```

Listen for track events:

```javascript
videoTrack.addEventListener("mute", () => {
  console.log("Camera temporarily stopped providing media");
});

videoTrack.addEventListener("unmute", () => {
  console.log("Camera resumed providing media");
});

videoTrack.addEventListener("ended", () => {
  console.log("Camera track ended");
});
```

A track can become muted temporarily when its source is unable to provide media.

An ended track indicates that it is no longer providing media.

# 🗁 Handling Camera Errors

Camera access can fail for several reasons.

| Error | Description |
| --- | --- |
| `NotAllowedError` | Permission denied or access blocked |
| `NotFoundError` | No suitable camera found |
| `NotReadableError` | Camera hardware cannot be accessed |
| `OverconstrainedError` | Requested camera constraints cannot be satisfied |
| `AbortError` | Camera acquisition was aborted |
| `InvalidStateError` | Document is not in a valid state for the operation |

Example:

```javascript
async function startCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    video.srcObject = stream;
  } catch (error) {
    switch (error.name) {
      case "NotAllowedError":
        console.error("Camera permission denied");
        break;

      case "NotFoundError":
        console.error("No camera available");
        break;

      case "NotReadableError":
        console.error("Camera is already in use or unavailable");
        break;

      case "OverconstrainedError":
        console.error("Camera settings are unsupported");
        break;

      default:
        console.error("Camera error:", error);
    }
  }
}
```

# 🗁 Browser Security Requirements

Camera access is protected by browser security policies.

Important requirements include:

* Use HTTPS or another secure context.
* Request permission before capturing video.
* Respect user permission decisions.
* Use appropriate iframe permissions when embedding camera applications.
* Handle camera access failures.
* Stop tracks when capture is no longer required.

Camera access generally requires a secure context. `localhost` is treated as a potentially trustworthy origin for local development.

For an embedded camera application:

```html
<iframe
  src="https://video.example.com"
  allow="camera"
></iframe>
```

The embedding page's Permissions Policy must also permit camera access.

# 🗁 Practical Example: Camera Application

This example combines camera preview, camera switching, image capture, and camera cleanup.

HTML:

```html
<div>
  <video
    id="preview"
    autoplay
    playsinline
    muted
  ></video>

  <canvas id="canvas" hidden></canvas>

  <button id="start">Start Camera</button>
  <button id="switch">Switch Camera</button>
  <button id="capture">Capture Photo</button>
  <button id="stop">Stop Camera</button>

  <img id="photo" alt="Captured photo" />
</div>
```

JavaScript:

```javascript
const preview = document.querySelector("#preview");
const canvas = document.querySelector("#canvas");
const photo = document.querySelector("#photo");

let stream = null;
let facingMode = "user";
let photoUrl = null;

async function startCamera() {
  stopCamera();

  stream = await navigator.mediaDevices.getUserMedia({
    video: {
      facingMode,
    },
  });

  preview.srcObject = stream;
}

function stopCamera() {
  stream?.getTracks().forEach((track) => {
    track.stop();
  });

  stream = null;
  preview.srcObject = null;
}

async function switchCamera() {
  facingMode =
    facingMode === "user" ? "environment" : "user";

  await startCamera();
}

function capturePhoto() {
  if (!stream || !preview.videoWidth) {
    return;
  }

  const context = canvas.getContext("2d");

  canvas.width = preview.videoWidth;
  canvas.height = preview.videoHeight;

  context.drawImage(
    preview,
    0,
    0,
    canvas.width,
    canvas.height
  );

  canvas.toBlob((blob) => {
    if (!blob) return;

    if (photoUrl) {
      URL.revokeObjectURL(photoUrl);
    }

    photoUrl = URL.createObjectURL(blob);
    photo.src = photoUrl;
  }, "image/jpeg");
}

document.querySelector("#start").addEventListener(
  "click",
  async () => {
    try {
      await startCamera();
    } catch (error) {
      console.error(error);
    }
  }
);

document.querySelector("#switch").addEventListener(
  "click",
  async () => {
    try {
      await switchCamera();
    } catch (error) {
      console.error(error);
    }
  }
);

document.querySelector("#capture").addEventListener(
  "click",
  capturePhoto
);

document.querySelector("#stop").addEventListener(
  "click",
  stopCamera
);

window.addEventListener("pagehide", () => {
  stopCamera();

  if (photoUrl) {
    URL.revokeObjectURL(photoUrl);
  }
});
```

This example demonstrates the basic lifecycle of a camera application.

# 🗁 Best Practices

* Request camera access only when needed.
* Explain why camera permission is required.
* Use `facingMode` for front and rear camera selection.
* Use `deviceId` when users need to select a specific camera.
* Prefer `ideal` constraints when strict resolution requirements are unnecessary.
* Inspect actual camera settings with `getSettings()`.
* Stop previous tracks when switching cameras.
* Release camera resources when capture ends.
* Handle permission denial and hardware failures.
* Use `playsinline` for mobile camera previews.
* Use `canvas.toBlob()` for efficient image export.
* Check recording format support before using MediaRecorder.
* Do not assume that every browser or camera supports the same resolutions and frame rates.

# 🗁 Summary

Camera functionality in web applications is built primarily on `navigator.mediaDevices.getUserMedia()` and the MediaStream API.

The browser requests permission, obtains a live video stream, and provides video tracks that can be displayed in a video element, processed with Canvas, or recorded using MediaRecorder.

By combining media constraints, device selection, track management, and proper resource cleanup, developers can build reliable browser-based camera applications.
