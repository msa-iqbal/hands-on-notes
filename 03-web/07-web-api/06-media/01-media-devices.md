# Media Devices API

The **Media Devices API** allows web applications to discover and interact with media input and output devices connected to a user's system.

These devices include:

* Cameras
* Microphones
* Speakers
* Headsets
* Audio input devices
* Video input devices

The API is part of the broader Media Capture and Streams functionality provided by modern browsers.

It is commonly used in applications that support:

* Video conferencing
* Voice and video calls
* Audio recording
* Video recording
* Live streaming
* Screen and camera capture
* Audio device selection
* Device configuration

The main interface is `navigator.mediaDevices`.

# 🗁 MediaDevices Interface

The `navigator.mediaDevices` property provides access to the MediaDevices interface.

```javascript
const mediaDevices = navigator.mediaDevices;

console.log(mediaDevices);
```

The interface provides several important methods:

| Method | Description |
| --- | --- |
| `enumerateDevices()` | Returns available media devices |
| `getUserMedia()` | Requests access to camera and microphone |
| `getDisplayMedia()` | Requests screen or window capture |
| `addEventListener()` | Listens for media device changes |

The availability of individual methods depends on browser support and security requirements.

# 🗁 Enumerating Media Devices

Use `enumerateDevices()` to retrieve a list of media input and output devices.

```javascript
async function getDevices() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  console.log(devices);
}

getDevices();
```

The method returns a Promise that resolves to an array of `MediaDeviceInfo` objects.

Each object describes a media device.

# 🗁 MediaDeviceInfo Properties

A MediaDeviceInfo object provides information about an available device.

| Property | Description |
| --- | --- |
| `deviceId` | Identifier for the device |
| `kind` | Type of media device |
| `label` | Human-readable device name |
| `groupId` | Identifier grouping related devices |

The `kind` property can have these values:

| Value | Description |
| --- | --- |
| `audioinput` | Microphone or other audio input |
| `audiooutput` | Speaker or other audio output |
| `videoinput` | Camera or other video input |

Example:

```javascript
async function listDevices() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  devices.forEach((device) => {
    console.log({
      id: device.deviceId,
      kind: device.kind,
      label: device.label,
      group: device.groupId,
    });
  });
}

listDevices();
```

Device labels and identifiers may be restricted until the user grants appropriate permission or otherwise makes the devices available to the page.

# 🗁 Filtering Devices by Type

You can filter the device list using the `kind` property.

Get cameras:

```javascript
async function getCameras() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  return devices.filter(
    (device) => device.kind === "videoinput"
  );
}
```

Get microphones:

```javascript
async function getMicrophones() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  return devices.filter(
    (device) => device.kind === "audioinput"
  );
}
```

Get audio output devices:

```javascript
async function getSpeakers() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  return devices.filter(
    (device) => device.kind === "audiooutput"
  );
}
```

This is useful when building device-selection interfaces.

# 🗁 Requesting Media Permissions

Before accessing a camera or microphone, a web application must request permission from the user.

The `getUserMedia()` method requests access to the selected media sources.

For example:

```javascript
async function requestCameraPermission() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    console.log("Camera permission granted");

    return stream;
  } catch (error) {
    console.error("Camera access failed:", error);
  }
}
```

The browser displays a permission prompt when permission has not already been granted.

The user can grant or deny access.

The returned MediaStream contains the requested media tracks.

# 🗁 Accessing Camera and Microphone

You can request camera and microphone access together.

```javascript
async function startMedia() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      audio: true,
      video: true,
    });

    console.log("Media stream:", stream);

    return stream;
  } catch (error) {
    console.error("Unable to access media devices:", error);
  }
}
```

The returned stream can contain:

* One or more audio tracks
* One or more video tracks

Use the stream with a video element, an audio element, or a recording interface.

# 🗁 Media Constraints

The `getUserMedia()` method accepts a constraints object.

Constraints specify the media characteristics requested by the application.

```javascript
const constraints = {
  audio: true,
  video: true,
};

const stream = await navigator.mediaDevices.getUserMedia(
  constraints
);
```

You can request more specific media settings.

```javascript
const constraints = {
  audio: {
    echoCancellation: true,
    noiseSuppression: true,
    autoGainControl: true,
  },

  video: {
    width: {
      ideal: 1280,
    },

    height: {
      ideal: 720,
    },

    frameRate: {
      ideal: 30,
    },
  },
};

const stream = await navigator.mediaDevices.getUserMedia(
  constraints
);
```

Common video constraints include:

| Constraint | Description |
| --- | --- |
| `width` | Video width |
| `height` | Video height |
| `aspectRatio` | Video aspect ratio |
| `frameRate` | Frames per second |
| `facingMode` | Front-facing or environment-facing camera |
| `deviceId` | Specific camera identifier |

Common audio constraints include:

| Constraint | Description |
| --- | --- |
| `echoCancellation` | Echo cancellation |
| `noiseSuppression` | Background noise reduction |
| `autoGainControl` | Automatic audio level adjustment |
| `sampleRate` | Requested audio sample rate |
| `channelCount` | Requested number of audio channels |

# 🗁 Selecting a Specific Device

You can select a particular camera or microphone by providing its `deviceId`.

First, retrieve available devices:

```javascript
const devices = await navigator.mediaDevices.enumerateDevices();

const cameras = devices.filter(
  (device) => device.kind === "videoinput"
);
```

Select a camera:

```javascript
const selectedCamera = cameras[0];

const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    deviceId: {
      exact: selectedCamera.deviceId,
    },
  },
});
```

The `exact` constraint requires the specified device. If it cannot be used, the request rejects rather than silently selecting another device.

For a preferred device that can be substituted, use `ideal` instead.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    deviceId: {
      ideal: selectedCamera.deviceId,
    },
  },
});
```

# 🗁 Switching Between Cameras

A common application requirement is switching between front and rear cameras.

Use the `facingMode` constraint.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    facingMode: "environment",
  },
});
```

Common values include:

| Value | Description |
| --- | --- |
| `user` | Front-facing camera |
| `environment` | Rear-facing camera |
| `left` | Left-facing camera |
| `right` | Right-facing camera |

Use `exact` when the requested facing mode must be enforced.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: {
    facingMode: {
      exact: "environment",
    },
  },
});
```

When switching devices, stop the previous stream's tracks before requesting a new stream.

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

  return currentStream;
}
```

# 🗁 Device Change Events

The `devicechange` event fires when the set of available media devices changes.

This can happen when:

* A USB camera is connected.
* A microphone is disconnected.
* A headset is plugged in.
* A device becomes unavailable.

Listen for changes:

```javascript
navigator.mediaDevices.addEventListener(
  "devicechange",
  async () => {
    console.log("Media devices changed");

    const devices =
      await navigator.mediaDevices.enumerateDevices();

    console.log(devices);
  }
);
```

This allows applications to refresh their device-selection interfaces automatically.

Browser support and event behavior can vary depending on the device and permission state.

# 🗁 Media Stream Tracks

A MediaStream contains one or more media tracks.

Use the following methods to inspect them:

| Method | Description |
| --- | --- |
| `getTracks()` | Returns all tracks |
| `getAudioTracks()` | Returns audio tracks |
| `getVideoTracks()` | Returns video tracks |

Example:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true,
});

console.log(stream.getTracks());
console.log(stream.getAudioTracks());
console.log(stream.getVideoTracks());
```

Each track represents an individual media source or stream component.

# 🗁 Track Information and Settings

A MediaStreamTrack provides information about its current configuration.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: true,
});

const videoTrack = stream.getVideoTracks()[0];

console.log(videoTrack.kind);
console.log(videoTrack.label);
console.log(videoTrack.enabled);
console.log(videoTrack.muted);
console.log(videoTrack.readyState);
console.log(videoTrack.getSettings());
```

The `getSettings()` method returns the actual settings currently used by the track.

For example:

```javascript
const settings = videoTrack.getSettings();

console.log(settings.width);
console.log(settings.height);
console.log(settings.frameRate);
```

Requested constraints are not necessarily identical to the actual settings selected by the browser and device.

# 🗁 Applying Track Constraints

You can modify supported constraints on an existing track using `applyConstraints()`.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: true,
});

const videoTrack = stream.getVideoTracks()[0];

await videoTrack.applyConstraints({
  width: {
    ideal: 1920,
  },

  height: {
    ideal: 1080,
  },

  frameRate: {
    ideal: 60,
  },
});
```

The browser attempts to apply the requested settings.

If the constraints cannot be satisfied, the Promise may reject with an error.

# 🗁 Stopping Media Tracks

Media tracks should be stopped when they are no longer needed.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true,
});

stream.getTracks().forEach((track) => {
  track.stop();
});
```

Calling `stop()` ends the track's use of its media source for that track.

Stopping tracks is important when:

* A user leaves a video call.
* Recording is finished.
* A camera is switched.
* A component is unmounted.
* Media capture is no longer required.

Do not rely on closing a video element alone to release media capture.

# 🗁 Error Handling

Media device operations can fail for several reasons.

Common errors include:

| Error | Description |
| --- | --- |
| `NotAllowedError` | Permission denied or access blocked |
| `NotFoundError` | No suitable device found |
| `NotReadableError` | Device cannot be accessed, often due to hardware or operating-system issues |
| `OverconstrainedError` | Requested constraints cannot be satisfied |
| `AbortError` | Media acquisition was aborted |
| `InvalidStateError` | Document is not in a valid state for the operation |
| `SecurityError` | Media access is disabled by the document's security configuration |

Handle errors using `try...catch`.

```javascript
async function accessCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    return stream;
  } catch (error) {
    switch (error.name) {
      case "NotAllowedError":
        console.error("Camera permission was denied");
        break;

      case "NotFoundError":
        console.error("No camera was found");
        break;

      case "NotReadableError":
        console.error("Camera is unavailable");
        break;

      case "OverconstrainedError":
        console.error("Requested camera settings are unavailable");
        break;

      default:
        console.error("Media error:", error);
    }
  }
}
```

# 🗁 Browser Security Requirements

Media device access is subject to browser security restrictions.

Important requirements include:

* Use a secure context, normally HTTPS.
* Obtain permission before accessing protected devices.
* Respect browser and operating-system privacy controls.
* Use appropriate iframe permissions when embedding media applications.
* Handle permission denial gracefully.

Local development environments such as `localhost` are generally treated as secure contexts.

For cross-origin iframes, the embedding page may need to grant camera and microphone permissions through the iframe's `allow` attribute and an appropriate Permissions Policy.

Example:

```html
<iframe
  src="https://video.example.com"
  allow="camera; microphone"
></iframe>
```

A browser permission grant does not override restrictions imposed by the embedding document or operating system.

# 🗁 Practical Example: Media Device Selector

The following example retrieves available cameras and allows a user to select one.

```html
<select id="cameraSelect">
  <option value="">Select a camera</option>
</select>

<video id="preview" autoplay playsinline></video>
```

JavaScript:

```javascript
const cameraSelect = document.querySelector("#cameraSelect");
const preview = document.querySelector("#preview");

let currentStream = null;

async function loadCameras() {
  const devices = await navigator.mediaDevices.enumerateDevices();

  const cameras = devices.filter(
    (device) => device.kind === "videoinput"
  );

  cameraSelect.innerHTML = `
    <option value="">Select a camera</option>
  `;

  cameras.forEach((camera, index) => {
    const option = document.createElement("option");

    option.value = camera.deviceId;
    option.textContent = camera.label || `Camera ${index + 1}`;

    cameraSelect.appendChild(option);
  });
}

async function selectCamera(deviceId) {
  currentStream?.getTracks().forEach((track) => {
    track.stop();
  });

  if (!deviceId) {
    preview.srcObject = null;
    currentStream = null;
    return;
  }

  currentStream = await navigator.mediaDevices.getUserMedia({
    video: {
      deviceId: {
        exact: deviceId,
      },
    },
  });

  preview.srcObject = currentStream;
}

cameraSelect.addEventListener("change", async (event) => {
  try {
    await selectCamera(event.target.value);
  } catch (error) {
    console.error("Unable to switch camera:", error);
  }
});

async function initialize() {
  try {
    // Request permission so device labels can become available.
    const permissionStream =
      await navigator.mediaDevices.getUserMedia({
        video: true,
      });

    permissionStream.getTracks().forEach((track) => {
      track.stop();
    });

    await loadCameras();
  } catch (error) {
    console.error("Camera initialization failed:", error);
  }
}

navigator.mediaDevices.addEventListener("devicechange", loadCameras);

initialize();
```

This example demonstrates device enumeration, permission handling, device selection, camera switching, and stream cleanup.

# 🗁 Best Practices

* Check whether `navigator.mediaDevices` and required methods are available before using them.
* Request only the devices and media capabilities the application needs.
* Request permissions in response to a clear user action when appropriate.
* Explain why camera or microphone access is required.
* Use `enumerateDevices()` to build device-selection interfaces.
* Stop media tracks when they are no longer needed.
* Handle permission denial and unavailable devices.
* Listen for `devicechange` when device selection must remain synchronized.
* Use `getSettings()` to inspect actual media configurations.
* Avoid assuming requested constraints will always be supported.
* Keep media permissions and capture state visible to the user.

# 🗁 Summary

The Media Devices API provides browser applications with access to connected media input and output devices.

Its central interface, `navigator.mediaDevices`, supports device enumeration, media capture, and device-change notifications.

The `enumerateDevices()` method discovers available devices, while `getUserMedia()` requests access to cameras and microphones.

Combined with MediaStream and MediaStreamTrack, this API provides the foundation for browser-based video conferencing, audio recording, video recording, and other media applications.
