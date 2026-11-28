# Secure Contexts

A **Secure Context** is a browser environment that meets specific security requirements and is considered sufficiently trustworthy to access powerful web platform features.

Browsers use secure contexts to protect sensitive capabilities that could otherwise expose users to security risks.

Examples of browser features that commonly require secure contexts include:

* Geolocation API.
* Service Workers.
* Web Bluetooth.
* WebUSB.
* Web Authentication API.
* Clipboard API.
* MediaDevices APIs for camera and microphone access.
* Notifications API.

A secure context generally requires HTTPS or another browser-recognized trustworthy origin.

# 🗁 Why Secure Contexts Are Needed

Modern browsers expose powerful APIs that interact with devices, user data, and operating-system capabilities.

For example:

* Geolocation can reveal a user's physical location.
* Camera APIs can access video input.
* Microphone APIs can access audio input.
* Clipboard APIs can interact with clipboard contents.
* Service Workers can intercept network requests and manage offline functionality.
* Web Bluetooth can communicate with nearby Bluetooth devices.

If these features were freely available to every HTTP website, attackers could exploit insecure network connections to interfere with sensitive operations.

Secure contexts provide an additional security boundary by restricting access to powerful browser capabilities.

# 🗁 What Makes an Origin Secure?

An origin is generally considered potentially trustworthy when it uses a secure scheme or belongs to a browser-recognized trustworthy category.

Common examples include:

| Origin | Secure Context? |
| --- | --- |
| `https://example.com` | Yes, with a valid secure connection |
| `http://example.com` | No |
| `http://localhost` | Yes |
| `http://127.0.0.1` | Yes |
| `http://192.168.1.10` | Generally no |
| `file:///path/index.html` | Browser-dependent; commonly treated as potentially trustworthy |
| `ws://example.com` | No |
| `wss://example.com` | Secure transport, but context eligibility depends on the environment |

HTTPS is the standard way to deploy secure web applications.

Local development origins such as `localhost` are treated as trustworthy for development purposes.

# 🗁 HTTPS and Secure Contexts

HTTPS protects communication between browsers and servers through TLS.

It provides:

* Encryption.
* Server authentication.
* Message integrity.
* Protection against many network-level interception attacks.

Example:

```text
http://example.com
```

This uses an unencrypted HTTP connection.

```text
https://example.com
```

This uses HTTPS and can qualify as a secure context when the connection is valid and the remaining context requirements are satisfied.

A secure context is not simply a page that contains HTTPS links or loads HTTPS resources. The security status of the execution context matters.

# 🗁 Potentially Trustworthy Origins

The Secure Contexts standard defines the concept of a **potentially trustworthy origin**.

Common potentially trustworthy origins include:

* HTTPS origins.
* WSS origins.
* Loopback IP addresses such as `127.0.0.1`.
* `localhost` and its subdomains.
* Certain browser-specific or implementation-defined origins.

A potentially trustworthy origin does not automatically mean every document or embedded context is secure.

The browser evaluates the complete environment and relevant ancestor contexts.

# 🗁 Localhost as a Secure Context

Browsers generally treat localhost as trustworthy even when it uses HTTP.

Example:

```text
http://localhost:3000
```

This is useful for local development because developers can test secure-context APIs without configuring HTTPS for every local project.

Other loopback addresses include:

```text
http://127.0.0.1:3000
http://[::1]:3000
```

These represent loopback addresses.

However, a local network address is different:

```text
http://192.168.1.10:3000
```

A private LAN address is not automatically considered trustworthy simply because it belongs to a local network.

# 🗁 Secure Contexts and JavaScript

JavaScript can determine whether the current environment is a secure context through:

```javascript
console.log(window.isSecureContext);
```

The property returns a Boolean value.

Example:

```javascript
if (window.isSecureContext) {
  console.log("Secure context available");
} else {
  console.log("Secure context required");
}
```

This is useful when developing applications that depend on secure-context browser APIs.

# 🗁 Secure Contexts and Geolocation API

The Geolocation API allows websites to request the user's geographical location.

It generally requires a secure context and user permission.

Example:

```javascript
if ("geolocation" in navigator) {
  navigator.geolocation.getCurrentPosition(
    (position) => {
      console.log(position.coords.latitude);
      console.log(position.coords.longitude);
    },
    (error) => {
      console.error(error.message);
    }
  );
}
```

The browser may ask the user for permission before sharing location information.

A website running in an insecure context cannot normally use the Geolocation API.

# 🗁 Secure Contexts and Camera Access

The MediaDevices API provides access to media input devices such as cameras and microphones.

Example:

```javascript
async function startCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
    });

    const video = document.querySelector("video");

    video.srcObject = stream;
  } catch (error) {
    console.error("Camera access failed:", error);
  }
}
```

The API generally requires:

* A secure context.
* User permission.
* An available camera.
* Appropriate browser support.

Example HTML:

```html
<video autoplay playsinline></video>

<button id="start-camera">
  Start Camera
</button>
```

A camera permission prompt does not appear merely because the API is available. The application must request access.

# 🗁 Secure Contexts and Clipboard API

The Clipboard API provides programmatic access to clipboard operations.

Example:

```javascript
async function copyText() {
  try {
    await navigator.clipboard.writeText("Hello World");

    console.log("Text copied");
  } catch (error) {
    console.error("Clipboard access failed:", error);
  }
}
```

The modern Clipboard API generally requires a secure context.

Depending on the operation and browser, additional requirements such as user activation or permission may apply.

# 🗁 Secure Contexts and Service Workers

Service Workers run in the background and can intercept network requests, manage caching, and support offline functionality.

They generally require secure contexts.

Example:

```javascript
if ("serviceWorker" in navigator) {
  navigator.serviceWorker
    .register("/service-worker.js")
    .then((registration) => {
      console.log("Service Worker registered:", registration);
    })
    .catch((error) => {
      console.error("Registration failed:", error);
    });
}
```

A typical Service Worker registration requires an HTTPS page.

Localhost is an exception for development.

# 🗁 Secure Contexts and Web Bluetooth

The Web Bluetooth API allows supported browsers to communicate with nearby Bluetooth Low Energy devices.

Example:

```javascript
async function connectBluetooth() {
  try {
    const device = await navigator.bluetooth.requestDevice({
      acceptAllDevices: true,
    });

    console.log("Selected device:", device.name);
  } catch (error) {
    console.error("Bluetooth request failed:", error);
  }
}
```

This API generally requires:

* A secure context.
* Browser support.
* User interaction.
* Permission to select a device.

Web Bluetooth is not supported by every browser.

# 🗁 Secure Contexts and Notifications

The Notifications API allows websites to display system notifications.

Example:

```javascript
async function requestNotificationPermission() {
  const permission = await Notification.requestPermission();

  if (permission === "granted") {
    new Notification("Hello!", {
      body: "You have a new notification.",
    });
  }
}
```

The Notifications API generally requires a secure context.

Permission requirements and notification behavior can vary by browser and platform.

# 🗁 Secure Contexts and Permissions

A secure context does not automatically grant access to protected browser APIs.

It only satisfies an important security requirement.

Other conditions may still apply:

* Browser support.
* User permission.
* User activation.
* Permissions Policy.
* Device availability.
* Operating-system permissions.
* API-specific restrictions.

For example, a secure website may still be unable to access the camera if the user denies permission.

# 🗁 Secure Contexts and Iframes

An iframe can access certain secure-context features when its environment satisfies the relevant requirements.

For example:

```html
<iframe
  src="https://app.example.com"
  title="Application"
></iframe>
```

A secure iframe may also need appropriate feature delegation.

Example:

```html
<iframe
  src="https://app.example.com"
  title="Location application"
  allow="geolocation"
></iframe>
```

The `allow` attribute controls delegated permissions through Permissions Policy.

The iframe must also satisfy secure-context requirements and the user may still need to grant permission.

An insecure ancestor context can prevent a nested document from being considered a secure context.

# 🗁 Secure Contexts and Mixed Content

**Mixed content** occurs when an HTTPS page loads resources over insecure HTTP connections.

Example:

```html
<img src="http://example.com/image.jpg" alt="Image" />
```

An HTTPS page containing insecure HTTP resources may expose users to security risks.

Browsers block or upgrade many types of mixed content.

Common examples include:

* Insecure scripts.
* Insecure stylesheets.
* Insecure iframe content.
* Insecure images in certain contexts.
* Insecure media resources.

Use HTTPS consistently for application resources.

# 🗁 Checking Secure Contexts in Browser DevTools

You can verify secure-context behavior through browser Developer Tools.

Open the Console panel and execute:

```javascript
window.isSecureContext
```

Expected output:

```javascript
true
```

or:

```javascript
false
```

You can also inspect API availability:

```javascript
console.log("Geolocation:", "geolocation" in navigator);

console.log(
  "Service Worker:",
  "serviceWorker" in navigator
);

console.log(
  "Clipboard:",
  "clipboard" in navigator
);

console.log(
  "Media Devices:",
  "mediaDevices" in navigator
);
```

Remember that API availability does not guarantee that the API can be used successfully.

# 🗁 Practical Example: Secure Feature Detection

A reusable helper can check whether a required browser feature is available.

```javascript
function checkSecureFeatures() {
  const features = {
    secureContext: window.isSecureContext,
    geolocation: "geolocation" in navigator,
    clipboard: "clipboard" in navigator,
    serviceWorker: "serviceWorker" in navigator,
    mediaDevices: "mediaDevices" in navigator,
  };

  console.table(features);

  return features;
}

checkSecureFeatures();
```

This is useful when building applications that depend on secure browser capabilities.

For production applications, also handle permission failures and API-specific errors.

# 🗁 Common Secure Context Misconceptions

**Every HTTPS website automatically has access to every powerful browser API.**

Incorrect. HTTPS satisfies an important requirement, but permissions, browser support, and other restrictions still apply.

**Localhost must use HTTPS.**

Incorrect. Browsers generally treat localhost as a trustworthy origin for development.

**Every private IP address is a secure context.**

Incorrect. A private LAN address is not automatically trustworthy.

**Secure context means the website is completely secure.**

Incorrect. Secure contexts provide a browser security requirement for certain capabilities. They do not eliminate application vulnerabilities.

**CORS and secure contexts are the same mechanism.**

Incorrect. CORS controls cross-origin resource access, while secure contexts determine whether an environment meets browser trust requirements.

**User permission is unnecessary in a secure context.**

Incorrect. APIs such as geolocation, camera, and microphone access generally require explicit permission.

# 🗁 Best Practices

* Serve production applications over HTTPS.
* Use valid TLS certificates.
* Avoid insecure HTTP resources on HTTPS pages.
* Use `window.isSecureContext` when secure-context capability detection is useful.
* Check browser API availability before using an API.
* Handle permission denials and API failures.
* Request sensitive permissions only when needed.
* Use localhost for local development.
* Configure feature delegation carefully when using iframes.
* Use Permissions Policy to restrict unnecessary browser capabilities.
* Keep browser and operating-system requirements in mind.

# 🗁 Related Topics

* HTTPS and TLS
* Same-Origin Policy (SOP)
* Cross-Origin Resource Sharing (CORS)
* Content Security Policy (CSP)
* Permissions Policy
* Geolocation API
* MediaDevices API
* Clipboard API
* Service Workers
* Web Bluetooth
* Mixed Content
