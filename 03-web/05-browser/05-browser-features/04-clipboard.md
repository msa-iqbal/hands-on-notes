# Clipboard API

The Clipboard API allows web applications to read from and write to the system clipboard.

The clipboard is a temporary storage area used for copying and pasting data between applications.

JavaScript developers commonly use clipboard functionality for:

* Copying text, URLs, and code snippets.
* Pasting text into web applications.
* Copying generated API keys or tokens.
* Copying formatted content.
* Reading images and other supported clipboard data.
* Building custom copy and paste interfaces.

# 🗁 What Is the Clipboard API?

The Clipboard API is a browser-provided interface available through `navigator.clipboard`.

```javascript
console.log(navigator.clipboard);
```

It provides asynchronous methods for interacting with clipboard data.

Important methods:

| Method | Description |
| --- | --- |
| `writeText()` | Writes plain text to the clipboard |
| `readText()` | Reads plain text from the clipboard |
| `write()` | Writes supported clipboard data |
| `read()` | Reads supported clipboard data |

The modern Clipboard API generally requires a secure context, such as HTTPS or localhost, and may require user activation or permission depending on the operation and browser.

# 🗁 Checking Clipboard API Availability

Before using the Clipboard API, check whether the browser supports it.

```javascript
if (navigator.clipboard) {
  console.log("Clipboard API is available");
} else {
  console.log("Clipboard API is not available");
}
```

For a specific operation, check the relevant method:

```javascript
if (navigator.clipboard?.writeText) {
  console.log("Text writing is supported");
}
```

This is useful when supporting different browsers and execution environments.

# 🗁 Copying Text with `writeText()`

The `writeText()` method writes plain text to the system clipboard.

Syntax:

```javascript
navigator.clipboard.writeText(text);
```

Example:

```javascript
navigator.clipboard.writeText("Hello, Clipboard!");
```

The method returns a Promise.

Use `async` and `await` to handle completion:

```javascript
async function copyText() {
  try {
    await navigator.clipboard.writeText("Hello, Clipboard!");

    console.log("Text copied successfully");
  } catch (error) {
    console.error("Unable to copy text:", error);
  }
}
```

The Promise resolves when the clipboard write operation completes successfully.

# 🗁 Practical Example: Copy Button

HTML:

```html
<input
  type="text"
  id="copyInput"
  value="https://example.com"
/>

<button id="copyButton">Copy URL</button>
<p id="copyStatus"></p>
```

JavaScript:

```javascript
const copyInput = document.getElementById("copyInput");
const copyButton = document.getElementById("copyButton");
const copyStatus = document.getElementById("copyStatus");

copyButton.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(copyInput.value);

    copyStatus.textContent = "Copied successfully!";
  } catch (error) {
    copyStatus.textContent = "Copy failed.";
    console.error(error);
  }
});
```

This example copies the input value when the user clicks the button.

# 🗁 Reading Text with `readText()`

The `readText()` method reads plain text from the system clipboard.

```javascript
const text = await navigator.clipboard.readText();
```

Example:

```javascript
async function pasteText() {
  try {
    const text = await navigator.clipboard.readText();

    console.log("Clipboard content:", text);
  } catch (error) {
    console.error("Unable to read clipboard:", error);
  }
}
```

Clipboard reading is more restricted than writing in many browser environments. It may require user activation, permission, or browser-specific approval.

# 🗁 Practical Example: Paste Button

HTML:

```html
<textarea id="pasteInput" placeholder="Paste content here"></textarea>

<button id="pasteButton">Paste</button>
```

JavaScript:

```javascript
const pasteInput = document.getElementById("pasteInput");
const pasteButton = document.getElementById("pasteButton");

pasteButton.addEventListener("click", async () => {
  try {
    const text = await navigator.clipboard.readText();

    pasteInput.value = text;
  } catch (error) {
    console.error("Unable to paste:", error);
  }
});
```

The browser may display a permission prompt or reject the operation if clipboard access is not allowed.

# 🗁 Writing Multiple Clipboard Formats with `write()`

The `write()` method supports writing richer clipboard data than plain text.

For example, an application can write both plain text and HTML representations of the same content.

```javascript
const clipboardItem = new ClipboardItem({
  "text/plain": new Blob(
    ["Hello from Clipboard API"],
    { type: "text/plain" }
  ),

  "text/html": new Blob(
    ["<strong>Hello from Clipboard API</strong>"],
    { type: "text/html" }
  )
});

await navigator.clipboard.write([clipboardItem]);
```

Different applications may use different representations depending on their paste capabilities.

This is useful for rich-text editors, document applications, and content management tools.

# 🗁 Reading Multiple Clipboard Formats with `read()`

The `read()` method retrieves supported clipboard items.

```javascript
const clipboardItems = await navigator.clipboard.read();

for (const item of clipboardItems) {
  console.log(item.types);
}
```

Each `ClipboardItem` provides information about the available data formats.

Use `getType()` to retrieve a specific representation:

```javascript
const clipboardItems = await navigator.clipboard.read();

for (const item of clipboardItems) {
  if (item.types.includes("text/plain")) {
    const blob = await item.getType("text/plain");

    const text = await blob.text();

    console.log(text);
  }
}
```

The browser may restrict which clipboard formats can be accessed.

# 🗁 Copying Images to the Clipboard

The Clipboard API can write supported image formats, such as PNG.

```javascript
async function copyImage(blob) {
  try {
    const item = new ClipboardItem({
      "image/png": blob
    });

    await navigator.clipboard.write([item]);

    console.log("Image copied successfully");
  } catch (error) {
    console.error("Unable to copy image:", error);
  }
}
```

Example using an image fetched from a server:

```javascript
async function copyImageFromURL(imageURL) {
  try {
    const response = await fetch(imageURL);

    if (!response.ok) {
      throw new Error("Unable to fetch image");
    }

    const blob = await response.blob();

    if (blob.type !== "image/png") {
      throw new Error("A PNG image is required");
    }

    await navigator.clipboard.write([
      new ClipboardItem({
        "image/png": blob
      })
    ]);

    console.log("Image copied successfully");
  } catch (error) {
    console.error(error);
  }
}
```

Cross-origin image fetching may require appropriate CORS permissions from the server.

# 🗁 Clipboard Permissions

Clipboard access is controlled by browser security policies.

The browser may consider:

* Whether the document is in a secure context.
* Whether the user recently interacted with the page.
* Whether the requested operation requires permission.
* Whether the browser supports the requested clipboard format.
* Whether the document is allowed to access the clipboard.

The Permissions API can be used to inspect permission states where supported.

```javascript
const permission = await navigator.permissions.query({
  name: "clipboard-read"
});

console.log(permission.state);
```

Possible permission states:

| State | Description |
| --- | --- |
| `granted` | Permission is granted |
| `denied` | Permission is denied |
| `prompt` | Browser approval may be required |

Support for clipboard permission descriptors varies between browsers. A permission query is not a substitute for handling errors from the actual clipboard operation.

# 🗁 Clipboard Access in Iframes

An embedded document may need explicit permission from its parent page to access clipboard functionality.

The parent can grant clipboard permissions through the iframe's `allow` attribute:

```html
<iframe
  src="https://editor.example"
  allow="clipboard-read; clipboard-write"
></iframe>
```

The server's Permissions Policy may also restrict clipboard access.

Even when permission is delegated, browser activation and other clipboard security requirements still apply.

# 🗁 The Legacy `document.execCommand()` Method

Older web applications often use:

```javascript
document.execCommand("copy");
```

It was commonly used to copy selected text programmatically.

Example:

```javascript
const input = document.createElement("textarea");

input.value = "Text to copy";

document.body.appendChild(input);

input.select();

document.execCommand("copy");

input.remove();
```

However, `document.execCommand()` is deprecated.

It should not be the primary approach for new applications. Prefer the modern Clipboard API.

Legacy fallback implementations should be isolated and tested carefully because browser behavior can differ.

# 🗁 Handling Clipboard Errors

Clipboard operations can fail for several reasons:

* The document is not in a secure context.
* Browser permissions are denied.
* User activation requirements are not satisfied.
* The browser does not support the requested format.
* The clipboard operation is unavailable in the current environment.

A reusable copy function:

```javascript
async function copyToClipboard(text) {
  if (!navigator.clipboard?.writeText) {
    throw new Error("Clipboard API is unavailable");
  }

  try {
    await navigator.clipboard.writeText(text);

    return true;
  } catch (error) {
    console.error("Clipboard operation failed:", error);

    return false;
  }
}
```

Usage:

```javascript
const copied = await copyToClipboard("Hello World");

if (copied) {
  console.log("Copied!");
} else {
  console.log("Copy failed.");
}
```

# 🗁 Practical Example: Copying an API Key

HTML:

```html
<div>
  <input
    id="apiKey"
    type="password"
    value="example-secret-api-key"
    readonly
  />

  <button id="toggleKey">Show</button>
  <button id="copyKey">Copy API Key</button>

  <p id="status"></p>
</div>
```

JavaScript:

```javascript
const apiKey = document.getElementById("apiKey");
const toggleKey = document.getElementById("toggleKey");
const copyKey = document.getElementById("copyKey");
const status = document.getElementById("status");

toggleKey.addEventListener("click", () => {
  const isHidden = apiKey.type === "password";

  apiKey.type = isHidden ? "text" : "password";
  toggleKey.textContent = isHidden ? "Hide" : "Show";
});

copyKey.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(apiKey.value);

    status.textContent = "API key copied successfully.";
  } catch (error) {
    status.textContent = "Unable to copy API key.";
    console.error(error);
  }
});
```

In production, avoid exposing sensitive credentials unnecessarily in the DOM, and provide clear feedback after clipboard operations.

# 🗁 Clipboard API vs Traditional Copy and Paste

| Feature | Clipboard API | Traditional Copy and Paste |
| --- | --- | --- |
| JavaScript access | Programmatic | Primarily user-driven |
| Asynchronous | Yes | Browser-managed |
| Text support | Yes | Yes |
| Rich content | Supported formats | Supported formats |
| Permission restrictions | Browser-controlled | Browser-controlled |
| Modern development | Recommended | Useful for native user interactions |

The Clipboard API complements normal keyboard shortcuts and context-menu operations. It does not replace the browser's built-in copy and paste experience.

# 🗁 Best Practices

* Prefer `navigator.clipboard` over deprecated `document.execCommand()`.
* Use HTTPS or another secure context.
* Trigger clipboard operations from meaningful user interactions.
* Handle rejected Promises with `try...catch`.
* Check API availability before calling clipboard methods.
* Use `writeText()` and `readText()` for plain text.
* Use `write()` and `read()` for supported rich clipboard formats.
* Do not assume permission is automatically granted.
* Validate clipboard content before using it in sensitive operations.
* Avoid automatically reading clipboard contents without a clear user action.
* Provide visible feedback when copying or pasting succeeds or fails.

# 🗁 Key Takeaways

* `navigator.clipboard` provides modern clipboard functionality.
* `writeText()` copies plain text.
* `readText()` reads plain text.
* `write()` supports writing multiple clipboard formats.
* `read()` retrieves supported clipboard data.
* `ClipboardItem` represents clipboard content in different formats.
* Clipboard access generally requires a secure context.
* User activation and browser permissions affect clipboard operations.
* `document.execCommand()` is deprecated.
* Clipboard operations should always handle errors gracefully.
