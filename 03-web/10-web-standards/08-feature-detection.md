# Feature Detection

Feature detection is a web development technique used to determine whether a browser or runtime environment supports a particular web platform capability.

It allows developers to check for specific functionality before using it.

Instead of assuming that a feature exists in every browser, an application can detect its availability and choose an appropriate implementation or fallback.

Feature detection is an important part of browser compatibility and progressive enhancement.

# 🗁 What Is Feature Detection?

Feature detection checks whether a specific browser feature is available.

For example, an application may need to use the `IntersectionObserver` API to detect when elements enter the viewport.

Before using it, the application can check whether the API exists.

```javascript
if ("IntersectionObserver" in window) {
  console.log("IntersectionObserver is supported");
} else {
  console.log("IntersectionObserver is not supported");
}
```

The application can then decide how to handle each environment.

Feature detection focuses on capabilities rather than browser identity.

# 🗁 Why Feature Detection Matters

Different browsers and runtime environments support different web platform capabilities.

Feature detection helps developers:

* Improve browser compatibility.
* Avoid calling unsupported APIs.
* Provide alternative implementations.
* Apply progressive enhancement.
* Reduce browser-specific workarounds.
* Support different devices and environments.
* Handle optional browser capabilities.
* Build more resilient applications.

# 🗁 Feature Detection vs Browser Detection

Feature detection and browser detection solve different problems.

| Feature detection | Browser detection |
| --- | --- |
| Checks whether a capability exists. | Identifies a browser or environment. |
| Focuses on functionality. | Focuses on browser identity. |
| Usually more reliable for compatibility decisions. | Can be unreliable because user-agent strings vary. |
| Helps select an implementation. | May encourage unnecessary browser-specific code. |

Browser detection commonly uses the user-agent string.

```javascript
console.log(navigator.userAgent);
```

However, user-agent strings can be modified, reduced, or contain compatibility information that makes browser identification difficult.

Prefer feature detection when the actual requirement is to determine whether a capability is available.

# 🗁 JavaScript Feature Detection

JavaScript provides several ways to check whether an object, property, or method exists.

**Using the `in` operator**

The `in` operator checks whether a property exists on an object or anywhere in its prototype chain.

```javascript
if ("fetch" in window) {
  console.log("Fetch API is available");
}
```

**Using `typeof`**

The `typeof` operator can check whether a global function or variable is available without causing a `ReferenceError` for an undeclared identifier.

```javascript
if (typeof fetch === "function") {
  console.log("Fetch is available");
}
```

**Checking a method**

When an application requires a callable method, verify that the property is actually a function.

```javascript
if (
  navigator.clipboard &&
  typeof navigator.clipboard.writeText === "function"
) {
  console.log("Clipboard writing is available");
}
```

**Checking nested capabilities**

Some APIs expose multiple methods. Check the exact methods required by the application.

```javascript
if (
  window.crypto &&
  window.crypto.subtle &&
  typeof window.crypto.subtle.digest === "function"
) {
  console.log("Crypto digest is available");
}
```

The existence of an API does not always guarantee that every operation will succeed. Permissions, security requirements, user activation, and runtime conditions may still affect its behavior.

# 🗁 Detecting IntersectionObserver

`IntersectionObserver` allows an application to observe whether an element intersects with a viewport or another specified root element.

Feature detection:

```javascript
if ("IntersectionObserver" in window) {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        console.log("Element entered the viewport");
      }
    });
  });

  const target = document.querySelector(".target");

  if (target) {
    observer.observe(target);
  }
} else {
  console.log("Use an alternative visibility strategy");
}
```

This allows an application to avoid using an unavailable API.

# 🗁 Detecting Clipboard API

The Clipboard API provides methods for reading and writing clipboard content.

Example:

```javascript
async function copyText(text) {
  if (
    !navigator.clipboard ||
    typeof navigator.clipboard.writeText !== "function"
  ) {
    console.log("Clipboard writing is unavailable");
    return false;
  }

  try {
    await navigator.clipboard.writeText(text);

    console.log("Text copied");
    return true;
  } catch (error) {
    console.error("Clipboard operation failed:", error);
    return false;
  }
}
```

The Clipboard API generally requires a secure context and may also require user activation or permission.

Checking for the method is only the first step. The actual operation must still be handled appropriately.

# 🗁 Detecting Local Storage

Local Storage is a Web Storage API that provides persistent key-value storage.

A simple feature check is:

```javascript
if ("localStorage" in window) {
  console.log("Local Storage property exists");
}
```

However, property existence does not guarantee that storage is usable.

Access can fail because of browser settings, security restrictions, or storage policies.

A more robust check attempts a small storage operation:

```javascript
function isLocalStorageAvailable() {
  try {
    const key = "__storage_test__";

    localStorage.setItem(key, key);
    localStorage.removeItem(key);

    return true;
  } catch {
    return false;
  }
}

if (isLocalStorageAvailable()) {
  console.log("Local Storage is available");
} else {
  console.log("Local Storage is unavailable");
}
```

This checks whether the application can actually perform the required operation.

# 🗁 CSS Feature Detection with @supports

CSS provides the `@supports` at-rule for checking whether a browser supports a particular CSS declaration.

Example:

```css
.container {
  display: block;
}

@supports (display: grid) {
  .container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
  }
}
```

The browser applies the declarations inside `@supports` when the tested condition is supported.

You can also check multiple conditions.

```css
@supports (display: grid) and (gap: 1rem) {
  .layout {
    display: grid;
    gap: 1rem;
  }
}
```

Use `not` to target environments that do not support a declaration.

```css
@supports not (display: grid) {
  .layout {
    display: block;
  }
}
```

Feature queries are useful for progressively enhancing layouts and visual behavior.

# 🗁 CSS.supports() in JavaScript

JavaScript provides `CSS.supports()` to check CSS feature support programmatically.

Example:

```javascript
if (CSS.supports("display", "grid")) {
  console.log("CSS Grid is supported");
} else {
  console.log("CSS Grid is not supported");
}
```

It can also evaluate a complete CSS condition.

```javascript
if (CSS.supports("(display: grid) and (gap: 1rem)")) {
  console.log("Required CSS features are supported");
}
```

This is useful when JavaScript behavior depends on a particular CSS capability.

A CSS support result indicates that the browser recognizes the declaration or condition. It does not guarantee that the feature behaves perfectly in every situation.

# 🗁 HTML Feature Detection

HTML features can also be detected through JavaScript.

For example, browsers may recognize an input type but fall back to another behavior when they do not support it.

The following example checks whether the browser provides a native date input interface.

```javascript
function supportsDateInput() {
  const input = document.createElement("input");

  input.setAttribute("type", "date");

  return input.type === "date";
}

console.log(supportsDateInput());
```

This is useful when deciding whether to provide a custom date picker.

However, input support can vary in appearance and behavior across browsers and operating systems.

# 🗁 Detecting Media Format Support

The `canPlayType()` method helps determine whether a browser can play a particular media type.

Example:

```javascript
const video = document.createElement("video");

const webmSupport = video.canPlayType(
  'video/webm; codecs="vp9"'
);

const mp4Support = video.canPlayType(
  'video/mp4; codecs="avc1.42E01E"'
);

console.log("WebM:", webmSupport);
console.log("MP4:", mp4Support);
```

Possible return values include:

* An empty string: The browser cannot play the specified media type.
* `"maybe"`: The browser may be able to play it.
* `"probably"`: The browser probably supports it.

These values are estimates, not guarantees of successful playback.

# 🗁 Detecting WebP Image Support

WebP is a modern image format that can provide efficient image compression.

One approach is to test whether the browser can decode a small WebP image.

```javascript
function supportsWebP() {
  const canvas = document.createElement("canvas");

  if (!canvas.getContext) {
    return false;
  }

  return canvas.toDataURL("image/webp").startsWith(
    "data:image/webp"
  );
}

console.log(supportsWebP());
```

For normal responsive image delivery, the HTML `picture` element often provides a simpler solution.

```html
<picture>
  <source
    srcset="/images/photo.webp"
    type="image/webp"
  >

  <img
    src="/images/photo.jpg"
    alt="A landscape"
  >
</picture>
```

The browser selects a supported source without requiring custom JavaScript.

# 🗁 Detecting Browser and Device Preferences

Some browser capabilities represent user or device preferences rather than ordinary API support.

The `matchMedia()` method can check media queries from JavaScript.

Example:

```javascript
const darkModeQuery = window.matchMedia(
  "(prefers-color-scheme: dark)"
);

if (darkModeQuery.matches) {
  console.log("Dark color scheme is preferred");
} else {
  console.log("Light color scheme is preferred");
}
```

You can also listen for changes:

```javascript
darkModeQuery.addEventListener("change", (event) => {
  console.log(
    event.matches ? "Dark mode enabled" : "Light mode enabled"
  );
});
```

Other useful media queries include:

```javascript
const reducedMotion = window.matchMedia(
  "(prefers-reduced-motion: reduce)"
);

const hoverSupport = window.matchMedia(
  "(hover: hover)"
);

const wideViewport = window.matchMedia(
  "(min-width: 768px)"
);
```

These checks help applications adapt to user preferences and device capabilities.

# 🗁 Detecting Web Font Support

The CSS Font Loading API provides methods for checking and managing font loading.

Example:

```javascript
if (document.fonts) {
  const fontAvailable = document.fonts.check(
    '16px "Roboto"'
  );

  console.log("Font check:", fontAvailable);
}
```

The `document.fonts.check()` method checks whether text can be rendered without triggering an additional font load for the specified font shorthand.

A successful check does not necessarily prove that the intended font file was downloaded. A fallback font may also be available.

For reliable typography, provide sensible fallback font families in CSS.

```css
body {
  font-family: "Roboto", Arial, sans-serif;
}
```

# 🗁 API Support vs Runtime Availability

One of the most important feature detection concepts is the difference between API support and successful runtime operation.

A browser may expose an API while the application cannot use it in the current context.

For example:

* Clipboard operations may require user activation or permission.
* Geolocation requires user permission and a secure context.
* Camera access depends on permissions and available devices.
* Service workers require a secure context, subject to localhost development exceptions.
* Storage operations may fail because of browser policies or quota restrictions.

Consider Geolocation:

```javascript
if ("geolocation" in navigator) {
  navigator.geolocation.getCurrentPosition(
    (position) => {
      console.log(position.coords.latitude);
      console.log(position.coords.longitude);
    },
    (error) => {
      console.error("Location request failed:", error.message);
    }
  );
} else {
  console.log("Geolocation is not supported");
}
```

The feature check confirms that the API exists.

The success and error callbacks handle the actual runtime outcome.

# 🗁 Feature Detection with Modernizr

Modernizr is a JavaScript library designed to detect browser capabilities.

It provides a convenient way to identify supported features and apply conditional styling or JavaScript behavior.

Example:

```javascript
if (Modernizr.flexbox) {
  console.log("Flexbox is supported");
} else {
  console.log("Flexbox is not supported");
}
```

Modernizr can also add feature-related classes to the HTML element.

Example:

```css
.flexbox .layout {
  display: flex;
}

.no-flexbox .layout {
  display: block;
}
```

Modernizr is useful in projects that need centralized feature detection.

However, native JavaScript checks and CSS feature queries are often sufficient for modern applications.

# 🗁 Feature Detection vs Polyfills

Feature detection identifies whether functionality exists.

A polyfill provides an implementation when a feature is missing.

These concepts work together.

Example:

```javascript
if (!("IntersectionObserver" in window)) {
  console.log("IntersectionObserver fallback required");
} else {
  console.log("IntersectionObserver is available");
}
```

The application can then:

* Use the native API.
* Load an appropriate polyfill.
* Provide a simpler alternative.
* Disable an optional enhancement.

Not every feature can be polyfilled. Some depend on native browser capabilities, hardware, permissions, or operating-system integration.

Avoid loading large polyfills for features that your target environments already support.

# 🗁 Feature Detection Best Practices

Follow these practices when implementing feature detection:

* Check the exact capability your application needs.
* Prefer capability checks over user-agent sniffing.
* Verify that methods are callable before invoking them.
* Check runtime conditions when necessary.
* Handle rejected promises and API errors.
* Provide appropriate fallbacks.
* Prefer CSS `@supports` for CSS-only enhancements.
* Use native HTML alternatives where possible.
* Avoid unnecessary polyfills.
* Test detection logic across supported browsers.
* Keep feature checks close to the functionality that depends on them.

# 🗁 Common Feature Detection Mistakes

**Checking only browser identity**

```javascript
if (navigator.userAgent.includes("Chrome")) {
  // Assume a feature exists
}
```

A browser name does not guarantee that a particular capability is available.

**Checking only property existence**

```javascript
if ("clipboard" in navigator) {
  navigator.clipboard.writeText("Hello");
}
```

The API may exist while the required method is unavailable or the operation is not permitted.

**Ignoring runtime errors**

```javascript
navigator.geolocation.getCurrentPosition(() => {});
```

A successful feature check does not remove the need for error handling.

**Using unnecessary polyfills**

Adding polyfills for every modern API can increase application size and maintenance complexity.

**Assuming CSS support guarantees correct behavior**

A browser may recognize a CSS feature but still contain implementation bugs.

# 🗁 Practical Feature Detection Utility

For larger applications, small reusable detection utilities can help organize capability checks.

Example:

```javascript
export const browserFeatures = {
  fetch: typeof window.fetch === "function",

  intersectionObserver:
    "IntersectionObserver" in window,

  resizeObserver:
    "ResizeObserver" in window,

  serviceWorker:
    "serviceWorker" in navigator,

  clipboardWrite:
    typeof navigator.clipboard?.writeText === "function",

  cssGrid:
    typeof CSS !== "undefined" &&
    CSS.supports("display", "grid"),

  localStorage: (() => {
    try {
      const key = "__feature_test__";

      localStorage.setItem(key, "1");
      localStorage.removeItem(key);

      return true;
    } catch {
      return false;
    }
  })()
};
```

Usage:

```javascript
import { browserFeatures } from "./browser-features.js";

if (browserFeatures.intersectionObserver) {
  console.log("Lazy loading enhancement available");
}

if (browserFeatures.cssGrid) {
  console.log("CSS Grid is supported");
}
```

This utility demonstrates centralized detection for simple application requirements.

For complex APIs, prefer dedicated functions that also handle permissions, runtime failures, and operational requirements.

# 🗁 Testing Feature Detection

Feature detection logic should be tested just like other application code.

Useful testing approaches include:

* Test supported and unsupported environments.
* Mock missing browser APIs.
* Verify fallback behavior.
* Test APIs that exist but reject operations.
* Check secure-context requirements.
* Test permission-denied scenarios.
* Verify CSS fallback layouts.
* Test on actual browsers and devices.

Example using a simple capability check:

```javascript
function supportsIntersectionObserver(environment = window) {
  return "IntersectionObserver" in environment;
}
```

Test:

```javascript
const supportedEnvironment = {
  IntersectionObserver: function () {}
};

const unsupportedEnvironment = {};

console.log(
  supportsIntersectionObserver(supportedEnvironment)
);

console.log(
  supportsIntersectionObserver(unsupportedEnvironment)
);
```

Injecting the environment makes simple detection functions easier to test without relying on the actual browser.

# 🗁 Practical Development Workflow

Use the following workflow when introducing a browser feature:

* Identify the required capability.
* Check browser support information.
* Determine whether native HTML or CSS already provides a solution.
* Implement feature detection.
* Verify runtime requirements.
* Choose a fallback or polyfill when necessary.
* Handle runtime errors and permission failures.
* Test supported and unsupported scenarios.
* Verify the enhanced and fallback experiences.

# 🗁 Checklist

* [ ] Understand feature detection.
* [ ] Understand the difference between feature and browser detection.
* [ ] Use the `in` operator appropriately.
* [ ] Use `typeof` to check callable functions.
* [ ] Check nested API methods.
* [ ] Detect CSS features with `@supports`.
* [ ] Use `CSS.supports()` when JavaScript needs CSS capability information.
* [ ] Understand HTML feature detection.
* [ ] Detect media format support.
* [ ] Understand runtime availability and permissions.
* [ ] Know when to use polyfills.
* [ ] Understand Modernizr.
* [ ] Provide appropriate fallbacks.
* [ ] Test supported and unsupported environments.

# 🗁 Summary

Feature detection determines whether a browser or runtime environment supports a specific capability.

It allows applications to use modern web features safely while providing alternatives when those features are unavailable.

Use JavaScript capability checks for Web APIs, CSS feature queries for CSS capabilities, and native HTML alternatives wherever possible.

The key principle is to detect the functionality your application needs rather than assuming that every browser behaves the same way.
