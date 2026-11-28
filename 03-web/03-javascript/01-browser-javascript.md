# Browser JavaScript

Browser JavaScript refers to JavaScript code that executes inside a web browser.

Browsers provide a JavaScript execution environment that allows scripts to interact with HTML documents, CSS styles, user interactions, network requests, and browser features.

Unlike standalone JavaScript runtimes, browser JavaScript has direct access to browser-specific APIs such as the DOM, Window, Document, and Fetch APIs.

Understanding the browser environment is essential for building interactive and reliable web applications.

# 🗁 JavaScript Execution Environment

When JavaScript executes in a browser, several components work together.

| Component | Responsibility |
| --- | --- |
| JavaScript Engine | Parses, compiles, and executes JavaScript |
| Web APIs | Provides browser functionality |
| DOM | Represents HTML document structure |
| CSSOM | Represents CSS stylesheets |
| Event Loop | Coordinates asynchronous execution |
| Rendering Engine | Calculates and displays visual output |

A simplified execution architecture:

```text
              Web Browser
                   |
          JavaScript Environment
                   |
       +-----------+-----------+
       |           |           |
  JS Engine    Web APIs    Browser APIs
       |           |           |
       +-----------+-----------+
                   |
                Event Loop
                   |
          Rendering and Updates
```

# 🗁 JavaScript Engine

A JavaScript engine is responsible for executing JavaScript code.

Popular JavaScript engines include:

| Engine | Browser / Environment |
| --- | --- |
| V8 | Google Chrome, Chromium, Node.js |
| SpiderMonkey | Mozilla Firefox |
| JavaScriptCore | Safari |
| Chakra | Legacy Microsoft Edge |

A JavaScript engine generally performs these operations:

* Parses JavaScript source code.
* Performs syntax and semantic analysis.
* Compiles code into executable instructions.
* Executes JavaScript.
* Optimizes frequently executed code.
* Manages memory through garbage collection.

Modern JavaScript engines use a combination of interpretation and compilation techniques, including Just-In-Time (JIT) optimization.

# 🗁 Window Object

The `window` object represents the browser window and serves as the global object in a traditional browser page environment.

It provides access to many browser-related features.

```javascript
console.log(window);
console.log(window.innerWidth);
console.log(window.innerHeight);
console.log(window.location);
console.log(window.history);
```

Common Window properties and methods:

| Property / Method | Purpose |
| --- | --- |
| `window.document` | Accesses the current document |
| `window.location` | Provides information about the current URL |
| `window.history` | Provides session history access |
| `window.navigator` | Provides browser and device information |
| `window.innerWidth` | Returns the viewport's inner width |
| `window.innerHeight` | Returns the viewport's inner height |
| `window.alert()` | Displays an alert dialog |
| `window.confirm()` | Displays a confirmation dialog |
| `window.prompt()` | Requests text input |
| `window.setTimeout()` | Schedules a callback |
| `window.setInterval()` | Repeatedly schedules a callback |

Many Window properties and methods can be accessed directly without writing the `window` prefix.

```javascript
console.log(innerWidth);
console.log(location.href);
console.log(document.title);
```

# 🗁 Document Object

The `document` object represents the current HTML document.

It is the main entry point for interacting with the DOM.

```javascript
console.log(document);
console.log(document.title);
console.log(document.URL);
console.log(document.body);
console.log(document.head);
```

Common Document properties and methods:

| Property / Method | Purpose |
| --- | --- |
| `document.documentElement` | Returns the root HTML element |
| `document.head` | Returns the document head |
| `document.body` | Returns the document body |
| `document.title` | Gets or sets the document title |
| `document.URL` | Returns the document URL |
| `document.cookie` | Reads or modifies accessible cookies |
| `document.querySelector()` | Selects the first matching element |
| `document.querySelectorAll()` | Selects all matching elements |
| `document.createElement()` | Creates an HTML element |
| `document.createTextNode()` | Creates a text node |

Detailed DOM operations are covered in the DOM section.

# 🗁 Browser APIs

Browsers provide Web APIs that allow JavaScript to interact with browser capabilities.

These APIs are not all part of the core ECMAScript language. They are provided by the browser environment.

Common browser APIs include:

| API | Purpose |
| --- | --- |
| DOM API | Manipulates document elements |
| Fetch API | Performs network requests |
| Web Storage API | Stores browser-side data |
| History API | Manages session history |
| URL API | Parses and manipulates URLs |
| Clipboard API | Accesses clipboard functionality |
| Geolocation API | Provides device location |
| Notification API | Displays notifications |
| WebSocket API | Enables bidirectional communication |
| Intersection Observer | Detects element visibility |
| Resize Observer | Observes element size changes |
| Web Workers API | Runs scripts in background threads |

Example using the Fetch API:

```javascript
async function loadUsers() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const users = await response.json();

  console.log(users);
}

loadUsers();
```

# 🗁 Global Objects and Functions

The browser environment provides several globally accessible objects and functions.

**Global Objects**

```javascript
console.log(window);
console.log(document);
console.log(navigator);
console.log(location);
console.log(history);
console.log(screen);
```

**Global Functions**

```javascript
alert("Hello!");

const result = confirm("Continue?");

const username = prompt("Enter your name:");

console.log(result, username);
```

Some browser globals are available only in specific contexts, such as secure contexts, worker environments, or particular browser features.

# 🗁 Navigator Object

The `navigator` object provides information about the browser environment and exposes certain browser capabilities.

```javascript
console.log(navigator.userAgent);
console.log(navigator.language);
console.log(navigator.languages);
console.log(navigator.onLine);
console.log(navigator.cookieEnabled);
```

Common properties:

| Property | Purpose |
| --- | --- |
| `navigator.userAgent` | Returns the browser's user-agent string |
| `navigator.language` | Returns the preferred browser language |
| `navigator.languages` | Returns the user's preferred languages |
| `navigator.onLine` | Indicates the browser's online status |
| `navigator.cookieEnabled` | Indicates whether cookies are enabled |
| `navigator.geolocation` | Provides access to geolocation functionality |
| `navigator.clipboard` | Provides clipboard access where supported |

Do not rely on user-agent strings for dependable browser feature detection. Prefer checking whether the required API or feature exists.

Example:

```javascript
if ("geolocation" in navigator) {
  console.log("Geolocation API is available.");
}
```

# 🗁 Location Object

The `location` object provides information about the current page URL and allows navigation to another URL.

```javascript
console.log(location.href);
console.log(location.hostname);
console.log(location.pathname);
console.log(location.protocol);
console.log(location.search);
console.log(location.hash);
```

Example:

```javascript
console.log(location.href);

// Navigate to another page
location.href = "https://example.com";
```

Common Location properties:

| Property | Purpose |
| --- | --- |
| `href` | Complete URL |
| `protocol` | URL protocol |
| `hostname` | Hostname |
| `host` | Hostname and port |
| `pathname` | URL path |
| `search` | Query string |
| `hash` | URL fragment |
| `origin` | URL origin |

# 🗁 Console Object

The `console` object provides methods for debugging and inspecting JavaScript applications.

```javascript
console.log("Normal message");

console.info("Information message");

console.warn("Warning message");

console.error("Error message");

console.table([
  { name: "John", age: 25 },
  { name: "Sarah", age: 30 }
]);
```

Common Console methods:

| Method | Purpose |
| --- | --- |
| `console.log()` | Displays general information |
| `console.info()` | Displays informational messages |
| `console.warn()` | Displays warnings |
| `console.error()` | Displays errors |
| `console.debug()` | Displays debugging messages |
| `console.table()` | Displays tabular data |
| `console.group()` | Starts a grouped section |
| `console.groupEnd()` | Ends a grouped section |
| `console.time()` | Starts a timer |
| `console.timeEnd()` | Ends a timer |
| `console.clear()` | Clears the console |

# 🗁 Browser Events

Browser JavaScript can respond to events generated by users and the browser.

Common events include:

| Event | Description |
| --- | --- |
| `DOMContentLoaded` | HTML parsing has completed and the DOM is ready |
| `load` | The page and its dependent resources have loaded |
| `beforeunload` | The document is about to be unloaded |
| `resize` | The browser viewport has been resized |
| `scroll` | The document or an element has been scrolled |
| `online` | The browser reports a transition to online |
| `offline` | The browser reports a transition to offline |
| `focus` | The window or element receives focus |
| `blur` | The window or element loses focus |

Example:

```javascript
window.addEventListener("resize", () => {
  console.log("Viewport width:", window.innerWidth);
});

window.addEventListener("online", () => {
  console.log("Browser is online.");
});

window.addEventListener("offline", () => {
  console.log("Browser is offline.");
});
```

# 🗁 Browser JavaScript vs Node.js

JavaScript can execute in both browser environments and server-side runtimes.

However, their available APIs and execution environments are different.

| Feature | Browser JavaScript | Node.js |
| --- | --- | --- |
| Execution environment | Web browser | Node.js runtime |
| Global object | `window` in traditional page contexts | `globalThis` |
| DOM API | Available in normal browser pages | Not built in |
| Document object | Available in normal browser pages | Not built in |
| File system API | Restricted browser APIs | Node.js filesystem APIs |
| HTTP requests | Fetch API and other browser APIs | Fetch API and Node.js networking APIs |
| Main purpose | Frontend development | Backend and tooling development |

Both environments support standard JavaScript language features such as variables, functions, classes, promises, and modules.

# 🗁 Practical Example

The following example demonstrates how browser JavaScript interacts with the browser environment.

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Browser JavaScript</title>
</head>
<body>

  <h1>Browser Information</h1>

  <p id="browser-width"></p>
  <p id="browser-height"></p>
  <p id="browser-language"></p>
  <p id="current-url"></p>

  <script src="./script.js"></script>
</body>
</html>
```

**script.js**

```javascript
const widthElement = document.getElementById("browser-width");
const heightElement = document.getElementById("browser-height");
const languageElement = document.getElementById("browser-language");
const urlElement = document.getElementById("current-url");

function updateBrowserInformation() {
  widthElement.textContent = `Width: ${window.innerWidth}px`;
  heightElement.textContent = `Height: ${window.innerHeight}px`;
  languageElement.textContent = `Language: ${navigator.language}`;
  urlElement.textContent = `URL: ${location.href}`;
}

updateBrowserInformation();

window.addEventListener("resize", updateBrowserInformation);
```

This example demonstrates:

* Accessing the DOM through `document`.
* Reading viewport dimensions through `window`.
* Accessing browser language through `navigator`.
* Reading the current URL through `location`.
* Responding to browser resize events.

# 🗁 Best Practices

* Understand the difference between ECMAScript and browser-provided APIs.
* Use browser APIs according to their documented capabilities.
* Prefer feature detection over browser-name detection.
* Avoid unnecessary global variables.
* Use event listeners to handle browser and user events.
* Remove event listeners when they are no longer needed.
* Handle asynchronous operations properly.
* Use browser developer tools for debugging.
* Avoid blocking the main thread with expensive synchronous operations.
* Test browser functionality across different browsers.

# 🗁 Key Takeaways

* Browser JavaScript executes inside a browser-provided environment.
* JavaScript engines execute JavaScript source code.
* The `window` object exposes browser-window functionality.
* The `document` object provides access to the DOM.
* Browser APIs extend JavaScript with platform capabilities.
* Browser events allow applications to respond to user and browser activity.
* Browser JavaScript and Node.js share the language but provide different runtime APIs.
