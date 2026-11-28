# JavaScript Script Loading

JavaScript script loading refers to how a browser discovers, downloads, parses, and executes JavaScript files referenced by an HTML document.

The way scripts are loaded affects:

* HTML parsing.
* JavaScript execution order.
* Page rendering.
* Application initialization.
* Overall page performance.
* Dependencies between scripts.

Understanding script loading is important for building fast, reliable, and maintainable web applications.

# 🗁 Including JavaScript in HTML

The HTML `<script>` element is used to include JavaScript in a webpage.

There are several ways to include JavaScript.

**Inline JavaScript**

JavaScript code can be written directly inside a `<script>` element.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Inline JavaScript</title>
</head>
<body>

  <h1>Hello World</h1>

  <script>
    console.log("Hello from JavaScript!");
  </script>

</body>
</html>
```

Advantages:

* Useful for small scripts.
* Does not require a separate JavaScript file.
* Convenient for simple demonstrations.

Disadvantages:

* Mixes JavaScript with HTML.
* Difficult to maintain in large applications.
* Cannot be cached independently as an external script.
* May conflict with strict Content Security Policy configurations.

**External JavaScript**

JavaScript can be stored in a separate `.js` file and referenced through the `src` attribute.

```html
<script src="./script.js"></script>
```

Example project structure:

```text
project/
├── index.html
└── script.js
```

**script.js**

```javascript
console.log("External JavaScript loaded!");
```

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>External JavaScript</title>
</head>
<body>

  <h1>Hello World</h1>

  <script src="./script.js"></script>

</body>
</html>
```

Advantages:

* Separates structure from behavior.
* Improves maintainability.
* Allows browser caching.
* Supports code reuse across multiple pages.
* Works well with build tools and modern development workflows.

External JavaScript files are generally preferred for production applications.

# 🗁 Script Loading Process

When a browser encounters a traditional external script without special loading attributes, it generally follows this process:

```text
HTML Parsing
     |
     v
Encounter <script src="script.js">
     |
     v
Pause HTML Parsing
     |
     v
Download JavaScript
     |
     v
Execute JavaScript
     |
     v
Resume HTML Parsing
     |
     v
Continue Building DOM
```

This behavior is known as parser-blocking script execution.

The browser pauses HTML parsing while it fetches and executes the script.

This can delay page rendering, especially when scripts are large or hosted on slow servers.

# 🗁 Script Placement in HTML

The location of a script can affect when it executes.

**Script in the Head**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Script in Head</title>

  <script src="./script.js"></script>
</head>
<body>

  <h1>Hello World</h1>

</body>
</html>
```

A traditional script in the head blocks HTML parsing while it downloads and executes.

If the script tries to access HTML elements that have not yet been parsed, those elements may not exist.

**Script at the End of Body**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Script at the End</title>
</head>
<body>

  <h1>Hello World</h1>

  <script src="./script.js"></script>

</body>
</html>
```

In this approach, the browser parses most of the HTML before encountering the script.

Advantages:

* HTML elements are generally available when the script executes.
* Avoids blocking the initial HTML parsing for most of the document.
* Simple approach for traditional scripts.

Disadvantages:

* The browser does not discover the script until it reaches the end of the document.
* Large scripts can still delay completion of page loading.

**Modern Approach**

For most external scripts that do not need to execute immediately during parsing, `defer` is a good default.

```html
<script src="./script.js" defer></script>
```

# 🗁 The script Element

The `<script>` element supports several attributes that control script loading and execution.

Important attributes include:

| Attribute | Purpose |
| --- | --- |
| `src` | Specifies an external JavaScript file |
| `type` | Defines the script type |
| `async` | Loads the script asynchronously |
| `defer` | Defers execution until HTML parsing completes |
| `integrity` | Provides a Subresource Integrity hash |
| `crossorigin` | Controls CORS handling for external resources |
| `referrerpolicy` | Controls the referrer information sent with the request |
| `nomodule` | Prevents execution in browsers supporting JavaScript modules |
| `fetchpriority` | Provides a loading priority hint |

Example:

```html
<script
  src="./script.js"
  defer
></script>
```

# 🗁 Script Loading and HTML Parsing

HTML parsing and JavaScript execution are closely related.

A traditional parser-blocking script can interrupt HTML parsing because JavaScript may modify the document while it is being constructed.

For example:

```html
<body>

  <h1 id="heading">Original Heading</h1>

  <script>
    const heading = document.getElementById("heading");

    heading.textContent = "Updated Heading";
  </script>

</body>
```

The script executes after the heading has been parsed, so the element can be selected and modified.

However, if the script were placed in the head without an appropriate loading strategy, the heading might not yet exist.

# 🗁 DOMContentLoaded Event

The `DOMContentLoaded` event fires when the initial HTML document has been completely parsed and deferred scripts have executed.

It does not wait for images, subframes, and other resources to finish loading.

Example:

```javascript
document.addEventListener("DOMContentLoaded", () => {
  console.log("DOM is ready!");

  const heading = document.querySelector("h1");

  console.log(heading);
});
```

This event is useful when JavaScript needs to access DOM elements after HTML parsing.

A traditional script placed at the end of the body can often access the elements already parsed before it executes, without needing this event.

# 🗁 Load Event

The `load` event fires when the page and its dependent resources have finished loading.

```javascript
window.addEventListener("load", () => {
  console.log("Page and dependent resources loaded!");
});
```

It generally waits for resources such as:

* Images.
* Stylesheets.
* Frames.
* Scripts.
* Other load-dependent resources.

# 🗁 DOMContentLoaded vs Load

These events represent different loading stages.

| Feature | DOMContentLoaded | Load |
| --- | --- | --- |
| HTML parsing | Completed | Completed |
| Deferred scripts | Executed | Completed |
| Images | Does not wait | Generally waits |
| Stylesheets | Does not directly wait for all stylesheets | Waits for load-dependent resources |
| Main purpose | DOM initialization | Full page resource loading |

Typical sequence:

```text
HTML Parsing
     |
     v
Deferred Scripts Execute
     |
     v
DOMContentLoaded
     |
     v
Remaining Page Resources Finish Loading
     |
     v
Window Load Event
```

The exact timing can vary depending on resource dependencies and script behavior.

# 🗁 Loading External Scripts from Different Origins

JavaScript files can be loaded from another domain.

```html
<script src="https://cdn.example.com/library.js"></script>
```

This is commonly used for third-party libraries and Content Delivery Networks (CDNs).

For cross-origin scripts, browsers apply security and resource-loading rules.

Depending on the resource and attributes used, these rules can affect:

* Error reporting.
* Cross-Origin Resource Sharing (CORS).
* Subresource Integrity verification.
* Referrer information.

# 🗁 Script Caching

Browsers can cache external JavaScript files to avoid downloading the same resources repeatedly.

For example:

```html
<script src="/assets/app.js"></script>
```

The server can provide caching headers such as:

* `Cache-Control`
* `ETag`
* `Last-Modified`
* `Expires`

Modern build tools commonly generate filenames containing content hashes.

```text
assets/
├── app.a82f91c.js
├── vendor.9d8a31f.js
└── main.4b72c10.js
```

When file content changes, its hash changes, allowing browsers to retrieve the updated resource while retaining cached versions of unchanged files.

# 🗁 Best Practices

* Prefer external JavaScript files for maintainable applications.
* Use `defer` for classic scripts that depend on the parsed HTML.
* Use `async` for independent scripts that do not require a specific execution order.
* Use module scripts for modern JavaScript module-based applications.
* Avoid unnecessary parser-blocking scripts in the document head.
* Avoid loading duplicate JavaScript files.
* Use appropriate caching headers.
* Minimize unnecessary JavaScript payloads.
* Use Content Security Policy to control permitted script sources.
* Use Subresource Integrity when appropriate for externally hosted scripts.

# 🗁 Key Takeaways

* The browser processes JavaScript according to script type and loading attributes.
* Traditional scripts can block HTML parsing.
* Script placement affects when JavaScript executes.
* External scripts improve separation and maintainability.
* `DOMContentLoaded` indicates that HTML parsing and deferred script execution are complete.
* `load` indicates that the page and its dependent resources have finished loading.
* `async`, `defer`, and module scripts provide different loading and execution strategies.
