# Browser-Specific JavaScript

Browser-specific JavaScript refers to JavaScript features, APIs, objects, and execution behaviors provided by web browsers.

JavaScript itself is a programming language, but browsers provide additional capabilities that allow JavaScript to interact with web pages, browser features, and the user's environment.

These capabilities make it possible to:

* Manipulate HTML elements.
* Handle user interactions.
* Navigate between pages.
* Access browser storage.
* Make HTTP requests.
* Detect browser capabilities.
* Interact with device features.
* Control parts of the browser environment.

# 🗁 JavaScript Runtime Environments

JavaScript can execute in different runtime environments.

Common examples include:

* Web browsers.
* Node.js.
* Deno.
* Bun.

Each environment provides its own APIs and runtime capabilities.

For example:

| Feature | Browser | Node.js |
| --- | --- | --- |
| JavaScript engine | Yes | Yes |
| DOM API | Yes | No, by default |
| `window` object | Yes | No |
| `document` object | Yes | No |
| `console` | Yes | Yes |
| `fetch()` | Yes | Yes, in modern Node.js |
| File system API | Browser-specific restrictions and APIs | Node.js APIs |
| `process` object | No, by default | Yes |

The JavaScript language is largely shared, but environment-specific APIs differ.

# 🗁 The window Object

The `window` object represents the browser window and acts as the global object in traditional browser page contexts.

It provides access to many browser APIs and properties.

```javascript
console.log(window);
console.log(window.innerWidth);
console.log(window.innerHeight);
console.log(window.location.href);
```

Common properties and methods include:

| Property / Method | Description |
| --- | --- |
| `window.innerWidth` | Viewport width in CSS pixels |
| `window.innerHeight` | Viewport height in CSS pixels |
| `window.location` | Current document URL information |
| `window.history` | Browser session history |
| `window.navigator` | Browser and device-related information |
| `window.localStorage` | Local storage |
| `window.sessionStorage` | Session storage |
| `window.alert()` | Displays an alert dialog |
| `window.confirm()` | Displays a confirmation dialog |
| `window.open()` | Opens a browsing context, subject to browser policies |
| `window.setTimeout()` | Schedules a callback |
| `window.setInterval()` | Repeatedly schedules a callback |

The `window` object is specific to browser window contexts. It is not available in every JavaScript environment.

# 🗁 The globalThis Object

`globalThis` provides a standard way to access the global object across different JavaScript environments.

```javascript
console.log(globalThis);
```

In a traditional browser page:

```javascript
console.log(globalThis === window);
```

Output:

```text
true
```

In Node.js, `globalThis` refers to the Node.js global object instead.

Unlike `window`, `globalThis` is part of the JavaScript language standard and is not limited to browsers.

# 🗁 The document Object

The `document` object represents the currently loaded HTML document.

It provides the DOM API for accessing and manipulating page content.

```javascript
console.log(document);
console.log(document.title);
console.log(document.URL);
console.log(document.body);
```

Example:

```javascript
document.title = "My JavaScript Application";

document.body.style.backgroundColor = "lightblue";
```

Common document properties and methods:

| Property / Method | Description |
| --- | --- |
| `document.title` | Gets or sets the document title |
| `document.URL` | Returns the document URL |
| `document.body` | Returns the body element |
| `document.head` | Returns the head element |
| `document.documentElement` | Returns the root HTML element |
| `document.querySelector()` | Selects the first matching element |
| `document.querySelectorAll()` | Selects all matching elements |
| `document.createElement()` | Creates an HTML element |
| `document.getElementById()` | Selects an element by ID |

The DOM is covered in detail in the DOM section of this knowledge base.

# 🗁 The navigator Object

The `navigator` object provides information about the browser and access to certain browser capabilities.

```javascript
console.log(navigator);
```

Common properties include:

```javascript
console.log(navigator.language);
console.log(navigator.languages);
console.log(navigator.onLine);
console.log(navigator.cookieEnabled);
console.log(navigator.userAgent);
```

| Property | Description |
| --- | --- |
| `navigator.language` | Preferred browser language |
| `navigator.languages` | List of preferred languages |
| `navigator.onLine` | Browser's reported online status |
| `navigator.cookieEnabled` | Whether cookies are enabled |
| `navigator.userAgent` | User-agent string |

The `navigator.onLine` property does not guarantee that the internet is reachable. It indicates the browser's reported network connectivity state.

The user-agent string should not be treated as a reliable way to identify browser capabilities. Feature detection is generally preferable.

# 🗁 The location Object

The `location` object provides information about the current URL and allows navigation to other URLs.

```javascript
console.log(location.href);
console.log(location.hostname);
console.log(location.pathname);
console.log(location.protocol);
```

Example URL:

```text
https://example.com/products?id=10#details
```

Relevant properties:

| Property | Example Value |
| --- | --- |
| `location.href` | `https://example.com/products?id=10#details` |
| `location.protocol` | `https:` |
| `location.hostname` | `example.com` |
| `location.pathname` | `/products` |
| `location.search` | `?id=10` |
| `location.hash` | `#details` |

Navigation example:

```javascript
location.href = "https://example.com";
```

Reload the current page:

```javascript
location.reload();
```

The `location` object is also accessible through `window.location`.

# 🗁 The history Object

The `history` object provides access to the browser's session history for the current browsing context.

```javascript
console.log(history.length);
```

Common methods:

```javascript
history.back();

history.forward();

history.go(-2);
```

The History API also allows applications to update the current URL without performing a full page navigation.

```javascript
history.pushState(
  { page: "products" },
  "",
  "/products"
);
```

Replace the current history entry:

```javascript
history.replaceState(
  { page: "home" },
  "",
  "/home"
);
```

These methods are useful when building single-page applications.

# 🗁 Browser Dialogs

Browsers provide built-in dialog methods for simple user interactions.

**Alert dialog**

```javascript
alert("Welcome to our website!");
```

Displays a message with an acknowledgment button.

**Confirmation dialog**

```javascript
const confirmed = confirm("Do you want to continue?");

if (confirmed) {
  console.log("User confirmed");
} else {
  console.log("User cancelled");
}
```

Returns a boolean value.

**Prompt dialog**

```javascript
const username = prompt("Enter your name:");

if (username !== null) {
  console.log(`Hello, ${username}`);
}
```

Returns the entered string or `null` when cancelled.

These dialogs are synchronous and block interaction with the page while open. For modern application interfaces, custom accessible dialogs are often more flexible.

# 🗁 Browser Timers

Browsers provide timer functions for scheduling JavaScript execution.

**setTimeout()**

Executes a callback after a specified delay.

```javascript
setTimeout(() => {
  console.log("Executed after approximately 2 seconds");
}, 2000);
```

**setInterval()**

Repeatedly executes a callback at a specified interval.

```javascript
const intervalId = setInterval(() => {
  console.log("Running repeatedly");
}, 1000);
```

Stop an interval:

```javascript
clearInterval(intervalId);
```

Cancel a timeout:

```javascript
const timeoutId = setTimeout(() => {
  console.log("This will not execute");
}, 3000);

clearTimeout(timeoutId);
```

Timer delays are not exact execution guarantees. Browser scheduling, background-tab throttling, and other tasks can delay callbacks.

# 🗁 Browser Events

Browsers provide an event system that allows JavaScript to respond to user actions and browser activity.

Common events include:

| Event | Description |
| --- | --- |
| `click` | User clicks an element |
| `dblclick` | User double-clicks an element |
| `mouseover` | Pointer enters an element or its descendant |
| `keydown` | A keyboard key is pressed |
| `keyup` | A keyboard key is released |
| `input` | An input value changes |
| `change` | An input's value is committed or changed |
| `submit` | A form is submitted |
| `DOMContentLoaded` | HTML parsing is complete and deferred scripts have executed |
| `load` | A resource or document finishes loading |
| `resize` | Browser viewport is resized |
| `scroll` | An element or document is scrolled |

Example:

```javascript
document.addEventListener("click", (event) => {
  console.log("Clicked:", event.target);
});
```

Browser events are covered in detail in the DOM and event-handling sections.

# 🗁 Browser Storage

Browsers provide storage mechanisms that allow applications to save information on the client side.

Common storage technologies include:

* Cookies.
* Local Storage.
* Session Storage.
* IndexedDB.
* Cache Storage.

Example using Local Storage:

```javascript
localStorage.setItem("username", "Iqbal");

const username = localStorage.getItem("username");

console.log(username);
```

Example using Session Storage:

```javascript
sessionStorage.setItem("theme", "dark");
```

Each storage mechanism has different capabilities, lifetimes, and security characteristics.

These technologies are covered in the Browser Storage and Web API sections.

# 🗁 Browser Network APIs

Browsers provide APIs for communicating with servers and other network resources.

Examples include:

**Fetch API**

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then((users) => console.log(users))
  .catch((error) => console.error(error));
```

**XMLHttpRequest**

```javascript
const xhr = new XMLHttpRequest();

xhr.open("GET", "https://api.example.com/users");

xhr.onload = () => {
  console.log(xhr.responseText);
};

xhr.send();
```

**WebSocket**

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  socket.send("Hello Server");
});
```

These APIs enable HTTP requests, real-time communication, and other network operations.

# 🗁 Browser Feature Detection

Different browsers and environments may support different APIs and features.

Feature detection checks whether a capability exists before using it.

Example:

```javascript
if ("geolocation" in navigator) {
  console.log("Geolocation is supported");
} else {
  console.log("Geolocation is not supported");
}
```

Another example:

```javascript
if ("IntersectionObserver" in window) {
  console.log("IntersectionObserver is supported");
}
```

Feature detection is generally more reliable than identifying browsers through user-agent strings.

However, checking whether an API exists does not guarantee that an operation will succeed. Permissions, security requirements, and runtime conditions may still affect it.

# 🗁 Secure Contexts

Some browser APIs are available only in secure contexts.

A secure context generally means a page is served over HTTPS or through a browser-recognized trustworthy origin, such as localhost.

Examples of APIs that commonly require secure contexts include:

* Geolocation API.
* Service Workers.
* Clipboard API.
* Certain device and media APIs.

Check whether the current page is considered secure:

```javascript
console.log(window.isSecureContext);
```

Output:

```text
true
```

The actual result depends on the page's origin and browser environment.

# 🗁 Browser Compatibility

Not every browser supports every JavaScript API in the same way.

Before using a browser feature, consider:

* Whether the target browsers support it.
* Whether the API requires HTTPS.
* Whether user permission is necessary.
* Whether the API behaves differently across environments.
* Whether a fallback is needed.

Useful compatibility resources include:

* MDN Web Docs.
* Can I Use.
* Browser vendor documentation.
* Web Platform Tests.

# 🗁 Practical Example

The following example combines several browser-specific APIs.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Browser APIs Example</title>
</head>
<body>
  <h1 id="heading">Browser Information</h1>

  <button id="show-info">Show Information</button>

  <pre id="output"></pre>

  <script>
    const button = document.querySelector("#show-info");
    const output = document.querySelector("#output");

    button.addEventListener("click", () => {
      const browserInfo = {
        language: navigator.language,
        online: navigator.onLine,
        screenWidth: window.innerWidth,
        screenHeight: window.innerHeight,
        currentURL: location.href,
        secureContext: window.isSecureContext
      };

      output.textContent = JSON.stringify(
        browserInfo,
        null,
        2
      );
    });
  </script>
</body>
</html>
```

This example uses:

* `document` to select HTML elements.
* `addEventListener()` to handle a click event.
* `navigator` to access browser information.
* `window` to access viewport dimensions.
* `location` to retrieve the current URL.
* `JSON.stringify()` to format the output.

# 🗁 Best Practices

* Understand the difference between JavaScript language features and browser-provided APIs.
* Use feature detection instead of relying on user-agent strings.
* Avoid unnecessary global variables.
* Use secure contexts when required by browser APIs.
* Handle API failures and permission errors.
* Avoid blocking dialogs in production interfaces.
* Do not assume that `navigator.onLine` guarantees internet connectivity.
* Consider browser compatibility before adopting newer APIs.
* Use the appropriate browser API for each task.
* Keep environment-specific code separate from reusable application logic when practical.

# 🗁 Key Takeaways

* Browsers provide APIs that extend JavaScript beyond the core language.
* `window` represents a browser window context.
* `document` provides access to the HTML document.
* `navigator` exposes browser and device-related capabilities.
* `location` provides URL information and navigation controls.
* `history` manages session history.
* Browser timers schedule JavaScript callbacks.
* Browser events allow applications to respond to user and browser activity.
* Browser storage provides client-side data persistence.
* Feature detection helps build applications that work across different browsers.
* Some browser APIs require secure contexts or user permission.
