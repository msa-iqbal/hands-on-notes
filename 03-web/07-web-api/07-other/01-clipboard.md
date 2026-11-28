# Clipboard API

The **Clipboard API** allows web applications to read and write data to the system clipboard.

It enables users to copy text, paste content, and interact with clipboard data directly from browser-based applications.

Common use cases include:

* Copying text, URLs, and code snippets.
* Pasting text into forms and editors.
* Copying generated configuration files.
* Building rich-text editors.
* Copying images and other supported data formats.
* Implementing custom copy and paste functionality.

The modern Clipboard API is available through:

```javascript
navigator.clipboard
```

It provides asynchronous methods for reading and writing clipboard content.

# 🗁 What Is the Clipboard?

The clipboard is a temporary storage area managed by the operating system.

When a user copies something, the selected content is placed into the clipboard so it can be pasted into another application.

For example:

* Copying text from a website.
* Pasting code into an editor.
* Copying an image from an application.
* Pasting a URL into an address bar.

Web applications can interact with the clipboard through browser-provided APIs, subject to browser security and permission rules.

# 🗁 Clipboard API Overview

The modern Clipboard API exposes several important methods.

| Method | Purpose |
| --- | --- |
| `navigator.clipboard.writeText()` | Writes plain text to the clipboard |
| `navigator.clipboard.readText()` | Reads plain text from the clipboard |
| `navigator.clipboard.write()` | Writes supported clipboard data formats |
| `navigator.clipboard.read()` | Reads supported clipboard data formats |

Example:

```javascript
console.log(navigator.clipboard);
```

The Clipboard API is asynchronous and returns Promises.

# 🗁 Browser Requirements

Clipboard access generally requires a secure context.

Supported environments typically include:

* HTTPS websites.
* Local development environments such as `localhost`.

Check API availability:

```javascript
if (navigator.clipboard) {
  console.log("Clipboard API is available.");
} else {
  console.log("Clipboard API is unavailable.");
}
```

Clipboard operations may also require user activation or browser permission.

For example, reading clipboard content is more restricted than writing text.

# 🗁 Writing Text to the Clipboard

Use `navigator.clipboard.writeText()` to copy plain text.

```javascript
async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text);

    console.log("Text copied successfully.");
  } catch (error) {
    console.error("Unable to copy text:", error);
  }
}
```

Usage:

```javascript
copyText("Hello, Clipboard API!");
```

The method returns a Promise that resolves when the clipboard write operation succeeds.

A common implementation connects it to a button:

```html
<button id="copyButton">
  Copy Text
</button>
```

```javascript
const button = document.querySelector("#copyButton");

button.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText("Hello, World!");

    button.textContent = "Copied!";
  } catch (error) {
    console.error("Copy failed:", error);
  }
});
```

The button click provides the user activation commonly required by browsers.

# 🗁 Reading Text from the Clipboard

Use `navigator.clipboard.readText()` to retrieve plain text.

```javascript
async function readClipboard() {
  try {
    const text = await navigator.clipboard.readText();

    console.log(text);

    return text;
  } catch (error) {
    console.error("Unable to read clipboard:", error);

    return null;
  }
}
```

A practical example:

```html
<button id="pasteButton">
  Paste Text
</button>

<textarea id="editor"></textarea>
```

```javascript
const pasteButton = document.querySelector("#pasteButton");
const editor = document.querySelector("#editor");

pasteButton.addEventListener("click", async () => {
  try {
    const text = await navigator.clipboard.readText();

    editor.value = text;
  } catch (error) {
    console.error("Paste failed:", error);
  }
});
```

Clipboard reading may trigger a browser permission prompt or require an appropriate user gesture, depending on the browser.

# 🗁 Writing Rich Clipboard Data

The `write()` method supports writing multiple clipboard representations through `ClipboardItem`.

For example, an application can write plain text and HTML representations of the same content.

```javascript
async function copyRichContent() {
  const html = "<strong>Hello, World!</strong>";
  const text = "Hello, World!";

  const item = new ClipboardItem({
    "text/html": new Blob([html], {
      type: "text/html"
    }),

    "text/plain": new Blob([text], {
      type: "text/plain"
    })
  });

  try {
    await navigator.clipboard.write([item]);

    console.log("Rich content copied.");
  } catch (error) {
    console.error("Clipboard write failed:", error);
  }
}
```

Providing multiple representations allows the destination application to choose the format it supports.

For example:

* A rich-text editor may use `text/html`.
* A plain text editor may use `text/plain`.

# 🗁 Reading Rich Clipboard Data

Use `navigator.clipboard.read()` to inspect clipboard items and their available formats.

```javascript
async function inspectClipboard() {
  try {
    const items = await navigator.clipboard.read();

    for (const item of items) {
      console.log("Available formats:", item.types);

      for (const type of item.types) {
        const blob = await item.getType(type);

        console.log(type, blob);
      }
    }
  } catch (error) {
    console.error("Clipboard read failed:", error);
  }
}
```

Each `ClipboardItem` can contain one or more representations.

The `types` property returns the MIME types available for that item.

# 🗁 Reading Clipboard HTML

You can retrieve HTML content from the clipboard when the browser and clipboard data provide the `text/html` format.

```javascript
async function readClipboardHTML() {
  try {
    const items = await navigator.clipboard.read();

    for (const item of items) {
      if (item.types.includes("text/html")) {
        const blob = await item.getType("text/html");

        const html = await blob.text();

        console.log(html);
      }
    }
  } catch (error) {
    console.error("Unable to read HTML:", error);
  }
}
```

Clipboard HTML is external input.

Do not insert retrieved HTML directly into the document using `innerHTML` without appropriate sanitization. Clipboard content can contain unsafe markup or malicious URLs.

# 🗁 Copying Images

The Clipboard API can write image data using supported MIME types.

For example, copying a PNG image:

```javascript
async function copyImage(imageUrl) {
  try {
    const response = await fetch(imageUrl);

    const blob = await response.blob();

    if (blob.type !== "image/png") {
      throw new Error("PNG image data is required.");
    }

    const item = new ClipboardItem({
      "image/png": blob
    });

    await navigator.clipboard.write([item]);

    console.log("Image copied.");
  } catch (error) {
    console.error("Unable to copy image:", error);
  }
}
```

Usage:

```javascript
copyImage("/images/logo.png");
```

The image must be accessible to the page, and cross-origin restrictions may affect fetching it.

Browser and operating system support for clipboard image formats can vary.

# 🗁 Checking Clipboard Permissions

The Permissions API can be used to inspect clipboard permission states where supported.

```javascript
async function checkClipboardPermission() {
  try {
    const result = await navigator.permissions.query({
      name: "clipboard-read"
    });

    console.log(result.state);
  } catch (error) {
    console.log("Clipboard permission query is unsupported.");
  }
}
```

Possible permission states include:

| State | Meaning |
| --- | --- |
| `granted` | Access is permitted |
| `denied` | Access is denied |
| `prompt` | User permission may be requested |

Clipboard permission support and behavior vary across browsers.

Do not assume that querying permission guarantees that a subsequent operation will succeed.

# 🗁 Clipboard Events

The Clipboard API also includes clipboard-related DOM events.

Important events include:

| Event | Purpose |
| --- | --- |
| `copy` | Triggered when content is copied |
| `cut` | Triggered when content is cut |
| `paste` | Triggered when content is pasted |

These events are useful when implementing custom clipboard behavior.

# 🗁 Copy Event

The `copy` event fires when the user performs a copy operation.

```javascript
document.addEventListener("copy", event => {
  console.log("Copy operation detected.");
});
```

You can modify the copied data using `event.clipboardData`.

```javascript
document.addEventListener("copy", event => {
  event.clipboardData.setData(
    "text/plain",
    "Custom copied content"
  );

  event.preventDefault();
});
```

Calling `preventDefault()` tells the browser to use the custom clipboard data instead of its default copy behavior.

# 🗁 Cut Event

The `cut` event fires when the user performs a cut operation.

```javascript
document.addEventListener("cut", event => {
  console.log("Cut operation detected.");
});
```

You can customize the copied content:

```javascript
document.addEventListener("cut", event => {
  event.clipboardData.setData(
    "text/plain",
    "Custom cut content"
  );

  event.preventDefault();
});
```

The application is responsible for handling any corresponding removal of selected content when replacing the browser's default cut behavior.

# 🗁 Paste Event

The `paste` event fires when clipboard content is pasted into an element.

```javascript
document.addEventListener("paste", event => {
  const text = event.clipboardData.getData("text/plain");

  console.log("Pasted text:", text);
});
```

You can prevent the default paste behavior:

```javascript
document.addEventListener("paste", event => {
  event.preventDefault();

  const text = event.clipboardData.getData("text/plain");

  console.log("Custom paste handling:", text);
});
```

This is useful for custom editors, input formatting, and paste validation.

# 🗁 ClipboardData Object

Clipboard events expose clipboard content through the `DataTransfer` interface.

The `clipboardData` property provides methods for reading and writing clipboard representations.

Important methods:

| Method | Purpose |
| --- | --- |
| `getData(type)` | Reads data in a specified format |
| `setData(type, data)` | Writes data in a specified format |
| `clearData(type)` | Removes a specified format |

Example:

```javascript
document.addEventListener("paste", event => {
  const clipboard = event.clipboardData;

  const plainText = clipboard.getData("text/plain");
  const html = clipboard.getData("text/html");

  console.log({
    plainText,
    html
  });
});
```

Clipboard event handling and asynchronous clipboard access are related but distinct mechanisms.

The event-based API is especially useful when customizing an active copy, cut, or paste operation.

# 🗁 Legacy Clipboard API

Older web applications sometimes use:

```javascript
document.execCommand("copy");
```

For example:

```javascript
const input = document.querySelector("#copyInput");

input.select();

document.execCommand("copy");
```

However, `document.execCommand()` is deprecated.

New applications should prefer the modern asynchronous Clipboard API.

Legacy techniques may still be useful as compatibility fallbacks in older environments, but they should not be the primary implementation.

# 🗁 Error Handling

Clipboard operations can fail because of permission restrictions, unsupported formats, or browser security rules.

Common errors include:

| Error | Possible cause |
| --- | --- |
| `NotAllowedError` | Clipboard access is denied or not permitted |
| `NotFoundError` | Requested clipboard data or format is unavailable |
| `TypeError` | Invalid data or unsupported format |
| `SecurityError` | The operation is blocked by security restrictions |

Example:

```javascript
async function safeCopy(text) {
  try {
    await navigator.clipboard.writeText(text);

    return {
      success: true,
      message: "Copied successfully."
    };
  } catch (error) {
    return {
      success: false,
      message: error.message
    };
  }
}
```

Applications should provide clear feedback when clipboard operations fail.

# 🗁 Security Considerations

Clipboard access can expose sensitive information.

Reading clipboard content without the user's knowledge can violate privacy expectations.

Follow these practices:

* Read clipboard content only when the user expects it.
* Request clipboard access in response to an appropriate user action.
* Avoid automatically reading clipboard data when a page loads.
* Treat pasted content as untrusted input.
* Sanitize HTML before inserting it into the DOM.
* Avoid copying passwords or sensitive information without clear user intent.
* Provide feedback after successful copy operations.
* Handle permission failures gracefully.

# 🗁 Browser Compatibility

The modern Clipboard API is supported by current major browsers, but support differs across individual operations and formats.

Important differences include:

* Clipboard read permission behavior.
* Clipboard write permission behavior.
* Supported MIME types.
* Image clipboard support.
* HTML clipboard support.
* User activation requirements.
* Browser-specific security restrictions.

Feature detection:

```javascript
const supportsTextClipboard =
  typeof navigator.clipboard?.writeText === "function";

const supportsRichClipboard =
  typeof navigator.clipboard?.write === "function";

console.log({
  supportsTextClipboard,
  supportsRichClipboard
});
```

Feature detection should be combined with error handling because an available method does not guarantee permission to use it.

# 🗁 Production Best Practices

* Prefer `navigator.clipboard.writeText()` for plain text.
* Use `navigator.clipboard.readText()` only when clipboard reading is necessary.
* Use `ClipboardItem` for supported rich clipboard formats.
* Trigger clipboard operations through meaningful user interactions.
* Check API availability before using clipboard methods.
* Handle rejected Promises.
* Provide visible success and failure feedback.
* Sanitize clipboard HTML before using it.
* Avoid unnecessary clipboard reads.
* Test supported MIME types across target browsers.
* Treat clipboard content as untrusted external input.

# 🗁 Summary

The Clipboard API provides browser applications with asynchronous access to system clipboard data.

Its primary methods are:

* `writeText()` for copying plain text.
* `readText()` for reading plain text.
* `write()` for writing rich clipboard data.
* `read()` for reading supported clipboard formats.

Clipboard events such as `copy`, `cut`, and `paste` provide additional control over user-initiated clipboard operations.

The modern Clipboard API makes it possible to build convenient copy-and-paste experiences while respecting browser security and user privacy.
