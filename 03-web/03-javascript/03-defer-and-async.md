# Defer and Async

The `defer` and `async` attributes control how external JavaScript files are downloaded and executed by the browser.

Both allow the browser to download JavaScript while HTML parsing continues. However, they differ in execution timing, execution order, and their effect on document parsing.

Understanding these attributes helps improve page loading performance and prevent JavaScript execution from interfering with HTML parsing.

# 🗁 Default Script Behavior

A classic external script without `async` or `defer` is parser-blocking.

```html
<head>
  <script src="app.js"></script>
</head>
```

The browser performs the following operations:

* Stops parsing HTML.
* Downloads the JavaScript file if it is not already available.
* Executes the JavaScript.
* Resumes HTML parsing.

This can delay page rendering, especially when scripts are large or hosted on slow servers.

# 🗁 The defer Attribute

The `defer` attribute tells the browser to download an external classic script in parallel with HTML parsing but execute it after the HTML document has been fully parsed.

```html
<head>
  <script src="app.js" defer></script>
</head>
```

**How it works:**

* The browser starts downloading the JavaScript file.
* HTML parsing continues while the file downloads.
* The browser finishes parsing the HTML document.
* The deferred script executes.
* The browser fires the `DOMContentLoaded` event after deferred scripts have executed.

**Important characteristics:**

* Works with external classic scripts.
* Does not block HTML parsing during download.
* Executes after HTML parsing completes.
* Preserves document order among deferred classic scripts.
* Executes before the `DOMContentLoaded` event.
* Does not delay HTML parsing while waiting for the download.

# 🗁 The async Attribute

The `async` attribute tells the browser to download an external script in parallel with HTML parsing and execute it as soon as the download completes.

```html
<head>
  <script src="analytics.js" async></script>
</head>
```

**How it works:**

* The browser starts downloading the JavaScript file.
* HTML parsing continues during the download.
* When the file finishes downloading, HTML parsing may pause.
* The browser executes the script immediately.
* HTML parsing resumes after execution.

**Important characteristics:**

* Works with external classic scripts.
* Does not block HTML parsing during download.
* Executes as soon as the script is ready.
* Does not guarantee execution order among async scripts.
* May interrupt HTML parsing during execution.
* Does not delay the `DOMContentLoaded` event by itself.

# 🗁 defer vs async

| Feature | defer | async |
| --- | --- | --- |
| Downloads in parallel | Yes | Yes |
| Blocks HTML parsing during download | No | No |
| Can interrupt HTML parsing during execution | Yes | Yes |
| Execution timing | After HTML parsing | As soon as downloaded |
| Execution order | Preserved | Not guaranteed |
| Runs before DOMContentLoaded | Yes | Not necessarily |
| Suitable for dependent scripts | Yes, with correct order | Generally no |
| Suitable for independent scripts | Yes | Yes |

# 🗁 Execution Order Example

Consider the following scripts:

```html
<head>
  <script src="first.js" defer></script>
  <script src="second.js" defer></script>
  <script src="third.js" defer></script>
</head>
```

Even if `second.js` downloads before `first.js`, the browser executes them in document order:

```text
first.js
   ↓
second.js
   ↓
third.js
```

With `async`:

```html
<head>
  <script src="first.js" async></script>
  <script src="second.js" async></script>
  <script src="third.js" async></script>
</head>
```

Execution depends on download completion:

```text
second.js
   ↓
third.js
   ↓
first.js
```

This is only an illustrative possibility. The actual execution order is not guaranteed.

# 🗁 defer and DOMContentLoaded

The `DOMContentLoaded` event fires after the HTML document has been parsed and deferred scripts have executed.

```html
<head>
  <script src="app.js" defer></script>
</head>

<body>
  <h1>Hello World</h1>
</body>
```

```javascript
document.addEventListener("DOMContentLoaded", () => {
  console.log("HTML parsed and deferred scripts executed");
});
```

Deferred classic scripts execute before this event.

Module scripts also behave as deferred scripts by default.

# 🗁 async and DOMContentLoaded

Async scripts do not delay `DOMContentLoaded` by themselves.

```html
<head>
  <script src="analytics.js" async></script>
</head>
```

The `DOMContentLoaded` event can fire before or after an async script executes, depending on when the script finishes downloading and other document dependencies.

Do not rely on async scripts being available when `DOMContentLoaded` fires.

# 🗁 defer and async on Inline Scripts

The `defer` and `async` attributes do not control the execution timing of ordinary inline classic scripts without a `src` attribute.

```html
<script defer>
  console.log("Executes immediately during parsing");
</script>

<script async>
  console.log("Also executes immediately during parsing");
</script>
```

Both execute when the HTML parser reaches them.

# 🗁 Combining defer and async

Both attributes can appear on the same external classic script.

```html
<script src="app.js" async defer></script>
```

For modern browsers, `async` takes precedence when both are specified on a classic external script.

The `defer` attribute can act as a fallback for older browsers that support `defer` but not `async`.

# 🗁 Choosing the Right Attribute

Use `defer` when:

* Your JavaScript depends on DOM elements.
* Multiple scripts depend on one another.
* Scripts must execute in document order.
* You want scripts to execute after HTML parsing.
* You want predictable initialization before `DOMContentLoaded`.

Use `async` when:

* A script is independent of other scripts.
* Execution order does not matter.
* The script does not need the DOM to be fully parsed.
* You are loading independent analytics or tracking scripts.
* You want the script to execute as soon as it becomes available.

# 🗁 Practical Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Defer and Async Example</title>

  <!-- Executes after HTML parsing -->
  <script src="app.js" defer></script>

  <!-- Executes as soon as downloading completes -->
  <script src="analytics.js" async></script>
</head>
<body>
  <h1 id="heading">Hello World</h1>
</body>
</html>
```

`app.js`:

```javascript
const heading = document.querySelector("#heading");

heading.textContent = "JavaScript Loaded";
```

`analytics.js`:

```javascript
console.log("Analytics script loaded");
```

The deferred application script can safely access the parsed DOM. The independent analytics script can execute whenever its download completes.

# 🗁 Best Practices

* Prefer `defer` for classic application scripts that depend on the DOM.
* Use `async` for independent scripts that do not rely on execution order.
* Avoid parser-blocking scripts in the document `<head>` when they are not necessary.
* Do not use `async` for scripts that depend on other scripts executing first.
* Do not assume async scripts execute before `DOMContentLoaded`.
* Use module scripts for applications that benefit from JavaScript modules and their dependency management.
* Test script-loading behavior when changing loading attributes, especially when scripts depend on global variables or initialization order.

# 🗁 Key Takeaways

* `defer` downloads scripts in parallel and executes them after HTML parsing.
* `async` downloads scripts in parallel and executes them as soon as they are ready.
* Deferred classic scripts preserve their document order.
* Async scripts have no guaranteed execution order.
* Both attributes prevent download time from blocking HTML parsing.
* Script execution itself can still interrupt HTML parsing.
* Both attributes are designed for external scripts, not ordinary inline classic scripts.
