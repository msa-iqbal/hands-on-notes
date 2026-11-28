# Screen Capture API

The **Screen Capture API** allows web applications to capture a user's screen, application window, or browser tab as a media stream.

It is commonly used for screen sharing, online meetings, remote collaboration, tutorials, technical support, presentations, and screen recording.

The primary method is:

```javascript
navigator.mediaDevices.getDisplayMedia()
```

Unlike camera and microphone access, screen capture requires the user to explicitly choose what they want to share through the browser's built-in selection interface.

# 🗁 What Is Screen Capture?

Screen capture allows a web application to receive video and optionally audio from a display surface.

A display surface can be:

* **Browser tab:** A specific browser tab.
* **Window:** An application window.
* **Monitor:** An entire display or screen.

Common use cases include:

* Sharing a screen during video conferences.
* Recording application workflows.
* Creating software tutorials.
* Streaming gameplay or presentations.
* Building remote support applications.
* Capturing visual content for collaboration tools.

The API returns a `MediaStream`, similar to the stream returned by `getUserMedia()`.

# 🗁 Screen Capture vs Camera Capture

Both APIs return media streams, but their purposes and permission models differ.

| Feature | `getUserMedia()` | `getDisplayMedia()` |
| --- | --- | --- |
| Primary purpose | Camera and microphone | Screen, window, or tab |
| User selection | Device selection may be controlled through constraints | User chooses the surface through browser UI |
| User activation | Permission interaction may be required | Transient user activation is required |
| Persistent permission | May be remembered by the browser | User must choose a display surface for each request |
| Video source | Camera | Display surface |
| Audio source | Microphone | Optional system, tab, or other supported audio |
| Typical use | Video calls | Screen sharing and recording |

# 🗁 Browser Requirements

Screen capture requires a secure context.

Supported environments generally include:

* HTTPS websites.
* Local development environments such as `localhost`.

Check whether the API is available:

```javascript
if (navigator.mediaDevices?.getDisplayMedia) {
  console.log("Screen capture is supported.");
} else {
  console.log("Screen capture is not supported.");
}
```

The request must also be initiated through a transient user activation, usually a click or tap.

For example:

```javascript
shareButton.addEventListener("click", async () => {
  const stream = await navigator.mediaDevices.getDisplayMedia({
    video: true
  });
});
```

Calling `getDisplayMedia()` automatically during page loading or from an unrelated background task will not satisfy this requirement.

# 🗁 Requesting Screen Capture

The simplest screen capture request:

```javascript
async function startScreenCapture() {
  try {
    const stream = await navigator.mediaDevices.getDisplayMedia({
      video: true
    });

    console.log(stream);
  } catch (error) {
    console.error("Screen capture failed:", error);
  }
}
```

The browser displays a selection interface where the user chooses a tab, window, or monitor.

The selected surface becomes the source of the returned video stream.

**Important:** The application cannot silently choose a particular screen or bypass the browser's selection interface.

# 🗁 Screen Capture Constraints

The `video` option is required and must not be `false`.

A basic request:

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true
});
```

You can also provide video constraints:

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: {
    frameRate: 30,
    width: {
      max: 1920
    },
    height: {
      max: 1080
    }
  }
});
```

Common video constraints include:

| Constraint | Purpose |
| --- | --- |
| `width` | Desired or maximum video width |
| `height` | Desired or maximum video height |
| `frameRate` | Desired frame rate |
| `displaySurface` | Identifies the type of display surface in relevant settings |

Unlike `getUserMedia()`, display capture constraints cannot be used to silently force the browser to capture a particular source.

The user must make the selection.

The browser may adjust the resulting capture to satisfy supported constraints.

# 🗁 Requesting Audio Capture

Screen capture can include audio when the browser and selected surface support it.

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: true
});
```

Possible audio sources include:

* Browser tab audio.
* System audio.
* Audio associated with a shared application or window.

Availability depends on browser, operating system, selected surface, and browser implementation.

For example, some browsers support tab audio capture but do not offer system-wide audio capture on every platform.

Always inspect the returned stream instead of assuming audio is available.

```javascript
const audioTracks = stream.getAudioTracks();

if (audioTracks.length > 0) {
  console.log("Audio capture is available.");
} else {
  console.log("No audio track was returned.");
}
```

# 🗁 Display Capture Options

`getDisplayMedia()` accepts an options object with capture settings and browser-selection hints.

Example:

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: {
    frameRate: 30
  },
  audio: true,
  preferCurrentTab: true,
  selfBrowserSurface: "exclude",
  surfaceSwitching: "include",
  systemAudio: "include",
  monitorTypeSurfaces: "include"
});
```

These options influence the browser's selection experience where supported.

| Option | Purpose |
| --- | --- |
| `video` | Enables video capture and provides video constraints |
| `audio` | Requests audio capture |
| `preferCurrentTab` | Hints that the current tab should be preferred |
| `selfBrowserSurface` | Indicates whether the current browser surface should be offered |
| `surfaceSwitching` | Hints whether the user should be able to switch shared surfaces |
| `systemAudio` | Hints whether system audio should be offered |
| `monitorTypeSurfaces` | Hints whether monitor surfaces should be offered |

These selection options are browser-dependent hints, not guarantees. A browser may ignore unsupported options.

The user still controls the final selection.

# 🗁 Display Surface Detection

After capture begins, you can inspect the selected surface through the video track's settings.

```javascript
const [videoTrack] = stream.getVideoTracks();

const settings = videoTrack.getSettings();

console.log(settings.displaySurface);
```

Possible values include:

| Value | Meaning |
| --- | --- |
| `browser` | Browser tab |
| `window` | Application window |
| `monitor` | Entire monitor or display |

The property may not be available in every browser.

You can inspect the complete settings object:

```javascript
console.log(videoTrack.getSettings());
```

This is useful for adapting the application's interface to the selected capture source.

# 🗁 Displaying the Captured Screen

A returned `MediaStream` can be displayed using an HTML video element.

```html
<video id="screenPreview" autoplay playsinline></video>
```

JavaScript:

```javascript
const preview = document.querySelector("#screenPreview");

async function startScreenCapture() {
  try {
    const stream = await navigator.mediaDevices.getDisplayMedia({
      video: true,
      audio: true
    });

    preview.srcObject = stream;
  } catch (error) {
    console.error(error);
  }
}
```

The `srcObject` property connects the media stream directly to the video element.

The `autoplay` attribute starts playback automatically when permitted by the browser.

`playsinline` helps keep playback inline on browsers that otherwise prefer full-screen playback.

# 🗁 Capture Lifecycle

Screen capture has a lifecycle that should be managed carefully.

A typical lifecycle:

* The user clicks the share button.
* The browser displays the screen-selection interface.
* The user selects a display surface.
* The application receives a `MediaStream`.
* The application displays, records, or transmits the stream.
* The user stops sharing or the application stops the tracks.
* The application releases resources and clears the preview.

The browser provides a `ended` event on the captured video track when the user stops sharing through the browser's interface.

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true
});

const videoTrack = stream.getVideoTracks()[0];

videoTrack.addEventListener("ended", () => {
  console.log("Screen sharing ended.");
});
```

This event is important because users can stop sharing outside your application's interface.

# 🗁 Stopping Screen Capture

Stop every track in the stream to release the associated media resources.

```javascript
function stopScreenCapture(stream) {
  stream.getTracks().forEach(track => {
    track.stop();
  });
}
```

If you only want to stop video capture:

```javascript
stream.getVideoTracks().forEach(track => {
  track.stop();
});
```

If the stream contains audio tracks, stop those as well when ending the entire capture session.

Removing the stream from the preview:

```javascript
preview.srcObject = null;
```

Disabling a track is different from stopping it:

```javascript
videoTrack.enabled = false;
```

Setting `enabled` to `false` disables the track's output but does not end the browser's screen-sharing session.

Use `track.stop()` when you actually want to terminate capture.

# 🗁 Recording Screen Capture

Because screen capture returns a `MediaStream`, it can be recorded using the MediaRecorder API.

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: true
});

const recorder = new MediaRecorder(stream);

const chunks = [];

recorder.addEventListener("dataavailable", event => {
  if (event.data.size > 0) {
    chunks.push(event.data);
  }
});

recorder.addEventListener("stop", () => {
  const blob = new Blob(chunks, {
    type: recorder.mimeType
  });

  const url = URL.createObjectURL(blob);

  const link = document.createElement("a");

  link.href = url;
  link.download = "screen-recording.webm";
  link.click();

  URL.revokeObjectURL(url);

  stream.getTracks().forEach(track => {
    track.stop();
  });
});

recorder.start();
```

Stop recording:

```javascript
recorder.stop();
```

Calling `stop()` triggers the recorder's final data delivery and then its `stop` event.

For production applications, manage the recorder and capture stream separately so that stopping a recording does not accidentally leave the screen-sharing session active.

# 🗁 Checking Recording Format Support

MediaRecorder format support varies between browsers.

Use `MediaRecorder.isTypeSupported()` to check available MIME types.

```javascript
const mimeTypes = [
  "video/webm;codecs=vp9",
  "video/webm;codecs=vp8",
  "video/webm"
];

const supportedType = mimeTypes.find(type => {
  return MediaRecorder.isTypeSupported(type);
});

if (supportedType) {
  const recorder = new MediaRecorder(stream, {
    mimeType: supportedType
  });

  console.log("Recording format:", supportedType);
}
```

Do not assume every browser supports WebM or the same video codecs.

For a robust implementation, handle the case where no preferred MIME type is supported and allow the browser to select its default format.

# 🗁 Capturing a Screenshot

You can capture a still image from a screen-sharing stream using a video element and canvas.

```html
<video id="screenPreview" autoplay playsinline></video>

<button id="captureButton">
  Capture Screenshot
</button>

<canvas id="screenshotCanvas"></canvas>
```

JavaScript:

```javascript
const video = document.querySelector("#screenPreview");
const canvas = document.querySelector("#screenshotCanvas");

document.querySelector("#captureButton").addEventListener("click", () => {
  if (!video.videoWidth || !video.videoHeight) {
    return;
  }

  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;

  const context = canvas.getContext("2d");

  context.drawImage(
    video,
    0,
    0,
    canvas.width,
    canvas.height
  );

  const image = canvas.toDataURL("image/png");

  console.log(image);
});
```

The canvas contains the captured video frame.

You can also export the screenshot as a downloadable file:

```javascript
canvas.toBlob(blob => {
  if (!blob) return;

  const url = URL.createObjectURL(blob);

  const link = document.createElement("a");

  link.href = url;
  link.download = "screenshot.png";
  link.click();

  URL.revokeObjectURL(url);
}, "image/png");
```

# 🗁 Combining Screen and Microphone Streams

A screen-sharing application may need both display audio and microphone audio.

You can capture the screen and microphone separately, then combine their tracks into a new `MediaStream`.

```javascript
async function createCombinedStream() {
  const screenStream = await navigator.mediaDevices.getDisplayMedia({
    video: true,
    audio: true
  });

  const microphoneStream = await navigator.mediaDevices.getUserMedia({
    audio: true
  });

  const combinedStream = new MediaStream([
    ...screenStream.getVideoTracks(),
    ...screenStream.getAudioTracks(),
    ...microphoneStream.getAudioTracks()
  ]);

  return {
    combinedStream,
    screenStream,
    microphoneStream
  };
}
```

This approach allows an application to record or transmit screen video together with microphone audio.

You should keep references to the original streams because the combined stream does not automatically manage the lifecycle of their underlying tracks.

Cleanup:

```javascript
function stopCombinedCapture({
  screenStream,
  microphoneStream
}) {
  screenStream.getTracks().forEach(track => {
    track.stop();
  });

  microphoneStream.getTracks().forEach(track => {
    track.stop();
  });
}
```

# 🗁 Screen Sharing with WebRTC

The Screen Capture API can be integrated with WebRTC to transmit a captured screen to another user.

A simplified example:

```javascript
const screenStream = await navigator.mediaDevices.getDisplayMedia({
  video: true,
  audio: true
});

screenStream.getTracks().forEach(track => {
  peerConnection.addTrack(track, screenStream);
});
```

The receiving peer can access the remote stream through the `track` event.

```javascript
peerConnection.addEventListener("track", event => {
  remoteVideo.srcObject = event.streams[0];
});
```

In an established WebRTC connection, `RTCRtpSender.replaceTrack()` can replace an existing video sender's track with a screen-capture track.

```javascript
const sender = peerConnection
  .getSenders()
  .find(item => item.track?.kind === "video");

if (sender) {
  await sender.replaceTrack(screenStream.getVideoTracks()[0]);
}
```

This can be useful when switching between camera video and screen sharing.

Depending on the connection and media configuration, adding or removing tracks may require renegotiation.

# 🗁 Handling Screen Capture Errors

Screen capture can fail for several reasons.

| Error | Possible cause |
| --- | --- |
| `NotAllowedError` | User denies or cancels the request, or capture is blocked by policy |
| `NotFoundError` | No suitable display surface is available |
| `NotReadableError` | The selected surface cannot be accessed because of a system or hardware-level problem |
| `AbortError` | Capture could not be completed because of an unexpected interruption |
| `InvalidStateError` | The request was made without the required transient user activation or from an invalid document state |
| `TypeError` | Invalid or unsupported options were provided |
| `OverconstrainedError` | Requested constraints cannot be satisfied |

A practical error-handling example:

```javascript
async function startScreenCapture() {
  try {
    const stream = await navigator.mediaDevices.getDisplayMedia({
      video: true,
      audio: true
    });

    return stream;

  } catch (error) {
    switch (error.name) {
      case "NotAllowedError":
        console.log("Screen sharing was denied or cancelled.");
        break;

      case "NotFoundError":
        console.log("No suitable display surface was found.");
        break;

      case "NotReadableError":
        console.log("The selected display surface could not be captured.");
        break;

      case "InvalidStateError":
        console.log("Screen capture requires a valid user interaction.");
        break;

      default:
        console.error("Screen capture error:", error);
    }

    return null;
  }
}
```

Some error names can have multiple underlying causes. Use the error name and application context together when deciding how to respond.

# 🗁 Browser Compatibility

Screen capture support varies across browsers and operating systems.

The core `getDisplayMedia()` API is supported by modern desktop browsers, but individual capabilities are not uniform.

Important compatibility differences include:

* System audio capture availability.
* Browser tab audio capture.
* Window audio capture.
* Monitor selection behavior.
* Supported video constraints.
* Selection-interface hints.
* Recording codec support.

Mobile browsers may have more limited screen-capture capabilities than desktop browsers.

Feature detection should be combined with runtime error handling rather than relying exclusively on browser identification.

# 🗁 Permissions Policy and Iframes

The `display-capture` Permissions Policy controls whether a document is allowed to request screen capture.

A page can restrict the capability through an HTTP response header:

```http
Permissions-Policy: display-capture=()
```

This disables display capture for the document.

An embedded application may be allowed to request capture through an iframe policy:

```html
<iframe
  src="https://example.com"
  allow="display-capture">
</iframe>
```

The effective policy depends on the parent document's policy and the iframe configuration.

Even when allowed by Permissions Policy, the browser's normal user-selection and activation requirements still apply.

# 🗁 Security and Privacy

Screen capture can expose highly sensitive information, including:

* Personal messages.
* Password managers.
* Financial information.
* Private documents.
* Browser tabs and URLs.
* Internal dashboards.
* Application notifications.

Follow these practices:

* Explain what will be shared before requesting capture.
* Make the sharing state visible in the application.
* Respect the browser's screen-sharing indicator.
* Provide an obvious stop-sharing control.
* Handle the browser's stop-sharing action.
* Avoid recording or transmitting data without clear user understanding.
* Release media tracks when capture is no longer needed.
* Avoid displaying sensitive content unnecessarily.

The browser's selection interface provides an important user-controlled privacy boundary.

# 🗁 Performance Considerations

Screen capture can consume significant CPU, memory, and network bandwidth.

Performance depends on:

* Display resolution.
* Frame rate.
* Screen content complexity.
* Video encoding settings.
* Number of active media tracks.
* Recording duration.
* WebRTC network conditions.

For applications that do not require high-quality capture, consider limiting the frame rate and resolution.

```javascript
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: {
    frameRate: {
      ideal: 15,
      max: 30
    },
    width: {
      max: 1920
    },
    height: {
      max: 1080
    }
  }
});
```

Lower frame rates can reduce encoding workload and bandwidth requirements.

Static presentations and document sharing often do not require the same frame rate as gameplay or animation capture.

# 🗁 Complete Screen Sharing Example

The following example demonstrates:

* Starting screen capture.
* Previewing the selected display.
* Detecting when sharing ends.
* Stopping capture through an application button.
* Releasing media resources.

HTML:

```html
<div>
  <button id="startButton">
    Start Sharing
  </button>

  <button id="stopButton" disabled>
    Stop Sharing
  </button>
</div>

<p id="status">Not sharing</p>

<video
  id="screenPreview"
  autoplay
  playsinline
  muted>
</video>
```

JavaScript:

```javascript
const startButton = document.querySelector("#startButton");
const stopButton = document.querySelector("#stopButton");
const preview = document.querySelector("#screenPreview");
const status = document.querySelector("#status");

let screenStream = null;

async function startSharing() {
  if (!navigator.mediaDevices?.getDisplayMedia) {
    status.textContent = "Screen capture is not supported.";
    return;
  }

  try {
    screenStream = await navigator.mediaDevices.getDisplayMedia({
      video: {
        frameRate: 30
      },
      audio: true
    });

    preview.srcObject = screenStream;

    const videoTrack = screenStream.getVideoTracks()[0];

    videoTrack.addEventListener("ended", () => {
      stopSharing();
    });

    startButton.disabled = true;
    stopButton.disabled = false;

    status.textContent = "Screen sharing is active.";

    console.log("Display settings:", videoTrack.getSettings());

  } catch (error) {
    console.error(error);

    status.textContent = `Unable to share screen: ${error.name}`;
  }
}

function stopSharing() {
  if (screenStream) {
    screenStream.getTracks().forEach(track => {
      track.stop();
    });

    screenStream = null;
  }

  preview.srcObject = null;

  startButton.disabled = false;
  stopButton.disabled = true;

  status.textContent = "Not sharing.";
}

startButton.addEventListener("click", startSharing);

stopButton.addEventListener("click", stopSharing);
```

The `muted` attribute prevents the local preview from playing captured audio through the same speakers, which could otherwise create feedback.

The user can stop sharing through either the application button or the browser's screen-sharing interface.

# 🗁 Production Best Practices

* Request screen capture directly from a user interaction.
* Use feature detection before accessing the API.
* Request only the media tracks your application needs.
* Treat browser-selection options as hints rather than guarantees.
* Check returned tracks instead of assuming audio is available.
* Listen for the video track's `ended` event.
* Stop all tracks when the session ends.
* Keep recording lifecycle separate from capture lifecycle.
* Check MediaRecorder MIME type support.
* Revoke object URLs after their use.
* Handle permission, device, and runtime errors.
* Test across browsers and operating systems.
* Consider bandwidth and CPU requirements when transmitting screen video.

# 🗁 Summary

The Screen Capture API enables web applications to capture a user's screen, browser tab, or application window through `navigator.mediaDevices.getDisplayMedia()`.

It returns a `MediaStream` that can be used for:

* Live screen previews.
* Screen recording with MediaRecorder.
* Screenshot generation with Canvas.
* Combining screen and microphone audio.
* Real-time screen sharing through WebRTC.

The most important implementation details are user activation, explicit surface selection, browser-dependent audio support, proper track lifecycle management, and privacy-conscious handling of captured content.
