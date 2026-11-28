# Document Object

The **Document object** represents an HTML or XML document loaded in the browser. It is the primary entry point for accessing and manipulating the DOM.

Through the `document` object, JavaScript can select elements, inspect document information, create new nodes, modify existing content, and respond to document-related events.

The `document` object is available as a property of the browser's `window` object.

```javascript
console.log(window.document);
console.log(document);
```

Both expressions reference the same document in the current browsing context.

# 🗁 What Is the Document Object?

The `document` object is an instance of the `Document` interface, which extends the `Node` interface.

It represents the entire document tree, including:

* The document type declaration.
* The root HTML element.
* The document head.
* The document body.
* Other elements, text nodes, and comments.

Example HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document Example</title>
</head>
<body>
  <h1>Hello, World!</h1>
  <p>Learning the Document object.</p>
</body>
</html>
```

JavaScript can access the document:

```javascript
console.log(document);
console.log(document.documentElement);
console.log(document.head);
console.log(document.body);
```

# 🗁 Document Object Hierarchy

The `Document` interface inherits functionality from the `Node` interface.

A simplified interface relationship:

```text
EventTarget
    |
    v
Node
    |
    v
Document
    |
    v
HTMLDocument
```

In browsers, an HTML document exposes HTML-specific functionality through the `HTMLDocument` interface.

The inheritance chain provides common node functionality as well as document-specific properties and methods.

# 🗁 Important Document Properties

The `document` object provides properties for accessing document structure and metadata.

**Document structure properties**

| Property | Description |
| --- | --- |
| `document.documentElement` | Returns the root `<html>` element |
| `document.head` | Returns the document's `<head>` element |
| `document.body` | Returns the document's `<body>` element |
| `document.doctype` | Returns the document type declaration |
| `document.childNodes` | Returns the document's child nodes |

Example:

```javascript
console.log(document.documentElement);
console.log(document.head);
console.log(document.body);
console.log(document.doctype);
console.log(document.childNodes);
```

**Document information properties**

| Property | Description |
| --- | --- |
| `document.title` | Gets or sets the document title |
| `document.URL` | Returns the document URL |
| `document.documentURI` | Returns the document URI |
| `document.domain` | Gets or sets the document's domain where permitted |
| `document.referrer` | Returns the URL of the referring page |
| `document.characterSet` | Returns the document's character encoding |
| `document.contentType` | Returns the document's MIME type |
| `document.compatMode` | Indicates the document's rendering mode |

Example:

```javascript
console.log(document.title);
console.log(document.URL);
console.log(document.referrer);
console.log(document.characterSet);
console.log(document.contentType);
console.log(document.compatMode);
```

The `document.domain` property is deprecated and should not be used for modern cross-origin communication. Prefer mechanisms such as `postMessage()` when cross-origin communication is required.

# 🗁 Changing the Document Title

The `document.title` property can be used to read or update the page title.

```javascript
console.log(document.title);

document.title = "My Web Application";
```

This changes the title displayed in the browser tab and the document's title metadata.

# 🗁 Accessing the Root HTML Element

The `document.documentElement` property returns the root element of the document.

For an HTML document, this is the `<html>` element.

```javascript
const root = document.documentElement;

console.log(root);
console.log(root.tagName);
console.log(root.lang);
```

You can also access and modify its attributes:

```javascript
document.documentElement.lang = "en";
document.documentElement.setAttribute("data-theme", "dark");
```

# 🗁 Accessing the Head and Body

The document provides direct references to its `<head>` and `<body>` elements.

```javascript
const head = document.head;
const body = document.body;

console.log(head);
console.log(body);
```

You can inspect their contents:

```javascript
console.log(document.head.children);
console.log(document.body.children);
```

You can also modify the body:

```javascript
document.body.style.backgroundColor = "#f5f5f5";
```

Avoid replacing the entire body with `innerHTML` unless that behavior is intentional, because doing so removes its existing child nodes and their associated event listeners.

# 🗁 Selecting Elements Through Document

The `document` object provides several methods for finding elements.

**getElementById()**

Selects an element by its ID.

```html
<h1 id="heading">Welcome</h1>
```

```javascript
const heading = document.getElementById("heading");

console.log(heading);
```

Returns the matching element or `null` if no matching element exists.

**getElementsByClassName()**

Selects elements by class name.

```html
<p class="description">First paragraph</p>
<p class="description">Second paragraph</p>
```

```javascript
const elements = document.getElementsByClassName("description");

console.log(elements);
console.log(elements.length);
```

Returns a live `HTMLCollection`.

**getElementsByTagName()**

Selects elements by tag name.

```javascript
const paragraphs = document.getElementsByTagName("p");

console.log(paragraphs);
```

Returns a live `HTMLCollection`.

**querySelector()**

Returns the first element matching a CSS selector.

```javascript
const heading = document.querySelector("h1");
const element = document.querySelector(".container");
const button = document.querySelector("#submit-button");
```

Returns an element or `null`.

**querySelectorAll()**

Returns all elements matching a CSS selector.

```javascript
const paragraphs = document.querySelectorAll("p");

console.log(paragraphs);
```

Returns a static `NodeList`.

These selection methods are covered in detail in the dedicated element-selection topic.

# 🗁 Document Collections

The document exposes collections of specific element types.

| Property | Description |
| --- | --- |
| `document.forms` | Collection of forms |
| `document.images` | Collection of images |
| `document.links` | Collection of links with `href` attributes |
| `document.scripts` | Collection of script elements |
| `document.embeds` | Collection of embedded elements |
| `document.plugins` | Legacy collection related to embedded plugins |

Example:

```html
<form>
  <input type="text">
</form>

<img src="logo.png" alt="Logo">

<a href="https://example.com">Example</a>

<script src="app.js"></script>
```

```javascript
console.log(document.forms);
console.log(document.images);
console.log(document.links);
console.log(document.scripts);
```

These properties generally return live `HTMLCollection` objects.

# 🗁 Creating DOM Nodes

The `document` object provides methods for creating new nodes.

**createElement()**

Creates a new element.

```javascript
const heading = document.createElement("h1");

heading.textContent = "Hello, World!";

console.log(heading);
```

Creating an element does not automatically insert it into the document.

**createTextNode()**

Creates a text node.

```javascript
const text = document.createTextNode("Welcome to JavaScript");

console.log(text);
```

**createComment()**

Creates a comment node.

```javascript
const comment = document.createComment("Application content");

console.log(comment);
```

**createDocumentFragment()**

Creates a lightweight container for DOM nodes.

```javascript
const fragment = document.createDocumentFragment();

const item = document.createElement("li");
item.textContent = "First item";

fragment.appendChild(item);

console.log(fragment);
```

A `DocumentFragment` can be used to prepare multiple nodes before inserting them into the document.

# 🗁 Adding an Element to the Document

After creating an element, you can insert it into the document using DOM insertion methods.

```javascript
const heading = document.createElement("h1");

heading.textContent = "New Heading";

document.body.appendChild(heading);
```

The new heading is now part of the document tree.

Another example:

```javascript
const paragraph = document.createElement("p");

paragraph.textContent = "This paragraph was created with JavaScript.";

document.body.append(paragraph);
```

The methods `append()` and `appendChild()` are covered in the element-manipulation topics.

# 🗁 Document Ready State

The `document.readyState` property indicates the current loading state of the document.

It can return three values:

| State | Description |
| --- | --- |
| `loading` | The document is still being parsed |
| `interactive` | HTML parsing has completed |
| `complete` | The document and its dependent resources have finished loading |

Example:

```javascript
console.log(document.readyState);
```

You can use the `readystatechange` event to monitor changes:

```javascript
document.addEventListener("readystatechange", () => {
  console.log(document.readyState);
});
```

A typical progression is:

```text
loading
   |
   v
interactive
   |
   v
complete
```

The `interactive` state does not mean every resource has loaded. It indicates that HTML parsing has completed.

# 🗁 DOMContentLoaded Event

The `DOMContentLoaded` event fires when the HTML document has been completely parsed and deferred scripts and module scripts have executed.

```javascript
document.addEventListener("DOMContentLoaded", () => {
  console.log("DOM is ready");
});
```

It is useful when JavaScript needs to interact with document elements after HTML parsing.

If your script is loaded using `defer` or as a standard module script, it normally executes after parsing, so an additional `DOMContentLoaded` listener is often unnecessary.

# 🗁 Detecting an Already Loaded Document

A script may execute after `DOMContentLoaded` has already fired.

In that situation, simply registering an event listener will not invoke it retroactively.

Use `document.readyState` to handle both situations:

```javascript
function initializeApp() {
  console.log("Application initialized");
}

if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", initializeApp, {
    once: true
  });
} else {
  initializeApp();
}
```

This pattern ensures initialization runs whether the document is still loading or has already been parsed.

# 🗁 Finding the Currently Focused Element

The `document.activeElement` property returns the element currently receiving keyboard focus.

```html
<input id="username" type="text">
<button id="submit">Submit</button>
```

```javascript
const active = document.activeElement;

console.log(active);
console.log(active.id);
```

You can also programmatically focus an element:

```javascript
document.querySelector("#username").focus();
```

The active element is useful for form interactions, keyboard accessibility, and focus management.

# 🗁 Document Visibility State

The Page Visibility API provides information about whether a document is visible to the user.

The `document.visibilityState` property can return:

* `visible` — the document is visible.
* `hidden` — the document is not visible.

Example:

```javascript
console.log(document.visibilityState);
```

You can listen for visibility changes:

```javascript
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState === "hidden") {
    console.log("Page is hidden");
  } else {
    console.log("Page is visible");
  }
});
```

This can be useful for pausing unnecessary animations, reducing background activity, and managing resource-intensive operations.

# 🗁 Document Location and Referrer

The document exposes information about the current resource.

```javascript
console.log(document.URL);
console.log(document.documentURI);
console.log(document.referrer);
```

For navigation and URL modification, use the `window.location` API.

```javascript
console.log(window.location.href);
```

The `document.referrer` property contains the referring URL when available. It may be empty depending on how the document was opened and the applicable browser and referrer policies.

# 🗁 Document Write

The `document.write()` method writes HTML or text into the document stream.

```javascript
document.write("<h1>Hello, World!</h1>");
```

This method is legacy functionality and should generally be avoided in modern applications.

Calling `document.write()` after a document has finished loading can implicitly open the document stream and replace the existing document.

Prefer DOM methods such as:

```javascript
const heading = document.createElement("h1");

heading.textContent = "Hello, World!";

document.body.appendChild(heading);
```

# 🗁 Practical Example: Document Information Dashboard

The following example displays useful information about the current document.

HTML:

```html
<div id="document-info">
  <h1>Document Information</h1>

  <p>Title: <span id="title"></span></p>
  <p>URL: <span id="url"></span></p>
  <p>Character Set: <span id="charset"></span></p>
  <p>Content Type: <span id="content-type"></span></p>
  <p>Ready State: <span id="ready-state"></span></p>
  <p>Visibility: <span id="visibility"></span></p>
</div>

<script src="app.js" defer></script>
```

JavaScript:

```javascript
const title = document.querySelector("#title");
const url = document.querySelector("#url");
const charset = document.querySelector("#charset");
const contentType = document.querySelector("#content-type");
const readyState = document.querySelector("#ready-state");
const visibility = document.querySelector("#visibility");

title.textContent = document.title;
url.textContent = document.URL;
charset.textContent = document.characterSet;
contentType.textContent = document.contentType;
readyState.textContent = document.readyState;
visibility.textContent = document.visibilityState;

document.addEventListener("readystatechange", () => {
  readyState.textContent = document.readyState;
});

document.addEventListener("visibilitychange", () => {
  visibility.textContent = document.visibilityState;
});
```

This example demonstrates how the Document object provides access to document metadata, loading state, and visibility information.

# 🗁 Common Mistakes

* Assuming `document` and `window` are the same object.
* Assuming `document.body` is always available before the browser parses the body.
* Confusing `document.documentElement` with `document.body`.
* Assuming `DOMContentLoaded` waits for images and every external resource.
* Using `document.write()` to dynamically update modern applications.
* Assuming `getElementsByClassName()` returns a static collection.
* Assuming `querySelectorAll()` returns a live collection.
* Trying to access elements before they exist in the document.
* Using `document.domain` for modern cross-origin communication.
* Replacing document content unnecessarily and removing existing event listeners.

# 🗁 Best Practices

* Use `document` as the entry point for DOM operations.
* Use `document.documentElement` to access the root HTML element.
* Use `document.head` and `document.body` for direct document structure access.
* Prefer `querySelector()` and `querySelectorAll()` for flexible CSS-based selection.
* Use `defer` or module scripts to manage script execution timing.
* Use `document.readyState` when initialization may happen before or after DOM readiness.
* Use `textContent` for plain text.
* Use the Page Visibility API when background activity should be reduced.
* Avoid deprecated or legacy APIs when modern alternatives exist.
* Keep document initialization logic organized and predictable.

# 🗁 Summary

The `document` object is the main interface for interacting with a loaded web document.

It provides access to document structure, metadata, collections, element-selection methods, node-creation methods, loading state, and document events.

Understanding the Document object is essential before moving into element selection, DOM traversal, and dynamic document manipulation.

# 🗁 Further Reading

* [MDN — Document](https://developer.mozilla.org/en-US/docs/Web/API/Document)
* [MDN — Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
* [MDN — Document.readyState](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState)
* [MDN — DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event)
* [MDN — Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
* [WHATWG — DOM Standard](https://dom.spec.whatwg.org/)
