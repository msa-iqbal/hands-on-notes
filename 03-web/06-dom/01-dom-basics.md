# DOM Basics

The **Document Object Model (DOM)** is a programming interface that represents an HTML or XML document as a structured tree of objects. JavaScript uses the DOM to access, inspect, create, modify, and remove elements and their content.

The DOM connects web page structure with JavaScript, allowing developers to build interactive and dynamic user interfaces.

# 🗁 What Is the DOM?

When a browser loads an HTML document, it parses the markup and creates an in-memory representation of the document. This representation is called the DOM tree.

Consider the following HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>DOM Example</title>
</head>
<body>
  <h1>Hello, World!</h1>
  <p>Learning the DOM.</p>
</body>
</html>
```

The browser creates a tree-like structure representing the document. JavaScript can access that structure through the `document` object.

```javascript
const heading = document.querySelector("h1");

console.log(heading.textContent);
```

Output:

```text
Hello, World!
```

# 🗁 DOM Is an API, Not the HTML Source

HTML is a markup language used to describe document structure. The DOM is the browser's object-based representation of that structure.

Although the DOM is initially constructed from HTML, it is not simply the original HTML source.

For example:

```javascript
const heading = document.querySelector("h1");

heading.textContent = "Updated Heading";
```

This changes the DOM and the rendered page, but it does not rewrite the original HTML file on the server.

The browser may also modify the DOM during parsing, such as inserting implied elements or correcting certain invalid markup structures.

# 🗁 How the Browser Builds the DOM

The browser generally follows this process when processing an HTML document:

* Receives HTML from the network, cache, or another source.
* Parses HTML markup into tokens.
* Processes tokens and creates DOM nodes.
* Connects nodes according to document structure.
* Builds the DOM tree.
* Makes the resulting document available to scripts.

A simplified representation:

```text
HTML Source
    |
    v
HTML Parser
    |
    v
HTML Tokens
    |
    v
DOM Node Creation
    |
    v
DOM Tree
    |
    v
JavaScript Interaction
```

The browser can construct and update the DOM incrementally while parsing the document. JavaScript execution and rendering may also affect when particular parts of the page become available.

# 🗁 Understanding the DOM Tree

The DOM represents a document as a hierarchy of nodes.

Consider this HTML:

```html
<body>
  <main>
    <h1>Welcome</h1>
    <p>Learn JavaScript.</p>
  </main>
</body>
```

Its simplified DOM tree looks like this:

```text
Document
└── html
    ├── head
    └── body
        └── main
            ├── h1
            │   └── "Welcome"
            └── p
                └── "Learn JavaScript."
```

Each item represents a node in the document.

The tree structure establishes relationships between nodes, making it possible to navigate from one node to another.

# 🗁 Types of DOM Nodes

The DOM defines several node types. The most commonly encountered types include:

| Node type | Description | Example |
| --- | --- | --- |
| Document | Represents the entire document | `document` |
| Element | Represents an HTML element | `<div>` |
| Text | Represents text content | `Hello` |
| Comment | Represents a comment | `<!-- note -->` |
| DocumentType | Represents the document type declaration | `<!DOCTYPE html>` |
| DocumentFragment | Represents a lightweight container for DOM nodes | `document.createDocumentFragment()` |

Example:

```html
<body>
  <h1>Hello</h1>
  <!-- Page description -->
  <p>Welcome to the website.</p>
</body>
```

Here:

* `document` is a Document node.
* `body`, `h1`, and `p` are Element nodes.
* `Hello` and `Welcome to the website.` are Text nodes.
* `Page description` is represented by a Comment node.

Whitespace between elements can also produce text nodes.

# 🗁 Node vs Element

A **Node** is a general object representing a part of the document tree.

An **Element** is a specific type of Node representing an HTML or XML element.

Therefore, every Element is a Node, but not every Node is an Element.

For example:

```html
<div>
  Hello
  <p>Welcome</p>
</div>
```

The following objects are nodes:

* The `div` element.
* The text node containing `Hello`.
* The `p` element.
* The text node containing `Welcome`.

Only `div` and `p` are elements.

JavaScript example:

```javascript
const container = document.querySelector("div");

console.log(container.nodeType);
console.log(container.nodeName);

console.log(container.firstChild.nodeType);
console.log(container.firstElementChild.nodeName);
```

Common node type values:

| Constant | Value | Meaning |
| --- | ---: | --- |
| `Node.ELEMENT_NODE` | 1 | Element node |
| `Node.ATTRIBUTE_NODE` | 2 | Attribute node |
| `Node.TEXT_NODE` | 3 | Text node |
| `Node.COMMENT_NODE` | 8 | Comment node |
| `Node.DOCUMENT_NODE` | 9 | Document node |
| `Node.DOCUMENT_TYPE_NODE` | 10 | Document type node |
| `Node.DOCUMENT_FRAGMENT_NODE` | 11 | Document fragment node |

Attributes have their own DOM interfaces, but they are not ordinary child nodes of an element.

# 🗁 Parent, Child, and Sibling Relationships

The DOM tree provides relationships between nodes.

Consider:

```html
<div id="parent">
  <h1>Title</h1>
  <p>Description</p>
  <button>Submit</button>
</div>
```

The relationships are:

* `div` is the parent of `h1`, `p`, and `button`.
* `h1`, `p`, and `button` are children of `div`.
* `h1` is the first child element.
* `button` is the last child element.
* `h1`, `p`, and `button` are sibling elements.

JavaScript provides properties for navigating these relationships.

```javascript
const parent = document.querySelector("#parent");
const heading = parent.firstElementChild;

console.log(heading.parentElement);
console.log(parent.children);
console.log(parent.firstElementChild);
console.log(parent.lastElementChild);
console.log(heading.nextElementSibling);
console.log(heading.previousElementSibling);
```

Important navigation properties:

| Property | Description |
| --- | --- |
| `parentNode` | Returns the parent node |
| `parentElement` | Returns the parent if it is an element |
| `childNodes` | Returns all child nodes, including text and comments |
| `children` | Returns child elements only |
| `firstChild` | Returns the first child node |
| `lastChild` | Returns the last child node |
| `firstElementChild` | Returns the first child element |
| `lastElementChild` | Returns the last child element |
| `nextSibling` | Returns the next sibling node |
| `previousSibling` | Returns the previous sibling node |
| `nextElementSibling` | Returns the next sibling element |
| `previousElementSibling` | Returns the previous sibling element |

**Important distinction:**

* `childNodes` includes whitespace text nodes and comments.
* `children` includes only element nodes.
* `nextSibling` may return a text node.
* `nextElementSibling` returns the next element sibling.

# 🗁 The Document Object

The global `document` object represents the currently loaded HTML document.

It provides methods and properties for accessing and manipulating the DOM.

```javascript
console.log(document.title);
console.log(document.URL);
console.log(document.documentElement);
console.log(document.head);
console.log(document.body);
```

Important document properties:

| Property | Description |
| --- | --- |
| `document.documentElement` | Returns the root `<html>` element |
| `document.head` | Returns the `<head>` element |
| `document.body` | Returns the `<body>` element |
| `document.title` | Gets or sets the document title |
| `document.URL` | Returns the document URL |
| `document.forms` | Returns a collection of forms |
| `document.images` | Returns a collection of images |
| `document.links` | Returns a collection of links |
| `document.scripts` | Returns a collection of scripts |
| `document.activeElement` | Returns the currently focused element |

The `document` object also provides methods such as:

```javascript
document.getElementById("app");
document.querySelector(".container");
document.querySelectorAll("p");
document.createElement("div");
document.createTextNode("Hello");
document.createDocumentFragment();
```

These methods are covered in the dedicated DOM API topics.

# 🗁 The Node Interface

The `Node` interface provides fundamental properties and methods shared by DOM nodes.

Example:

```javascript
const element = document.querySelector("main");

console.log(element.nodeType);
console.log(element.nodeName);
console.log(element.parentNode);
console.log(element.childNodes);
console.log(element.textContent);
```

Important Node properties and methods:

| Member | Description |
| --- | --- |
| `nodeType` | Returns the node type |
| `nodeName` | Returns the node name |
| `nodeValue` | Gets or sets the node value where applicable |
| `textContent` | Gets or sets the text content of a node and its descendants |
| `parentNode` | Returns the parent node |
| `childNodes` | Returns child nodes |
| `hasChildNodes()` | Checks whether a node has children |
| `appendChild()` | Adds a node as the last child |
| `removeChild()` | Removes a child node |
| `cloneNode()` | Creates a copy of a node |
| `contains()` | Checks whether a node contains another node |
| `isConnected` | Indicates whether a node is connected to a document |

# 🗁 The Element Interface

The `Element` interface extends `Node` and represents an element in the document.

It provides element-specific functionality for working with HTML attributes, classes, selectors, and relationships.

Example:

```javascript
const element = document.querySelector("main");

console.log(element.tagName);
console.log(element.id);
console.log(element.className);
console.log(element.children);

element.setAttribute("data-status", "active");
element.classList.add("visible");
```

Important Element properties and methods:

| Member | Description |
| --- | --- |
| `tagName` | Returns the element's tag name |
| `id` | Gets or sets the element ID |
| `className` | Gets or sets the class attribute |
| `classList` | Provides methods for managing CSS classes |
| `attributes` | Returns the element's attribute collection |
| `children` | Returns child elements |
| `innerHTML` | Gets or sets HTML markup inside an element |
| `outerHTML` | Gets or sets the element's HTML representation |
| `getAttribute()` | Reads an attribute |
| `setAttribute()` | Sets an attribute |
| `removeAttribute()` | Removes an attribute |
| `matches()` | Checks whether an element matches a CSS selector |
| `closest()` | Finds the nearest matching ancestor or the element itself |

# 🗁 DOM and JavaScript

JavaScript interacts with the DOM through browser-provided APIs.

For example, JavaScript can:

* Read document information.
* Select HTML elements.
* Change text and HTML content.
* Modify attributes and CSS classes.
* Change inline styles.
* Create and remove elements.
* Handle user interactions.
* Respond to browser events.
* Observe changes in the document.

Example:

```html
<h1 id="heading">Original Heading</h1>
<button id="change-button">Change Heading</button>

<script>
  const heading = document.querySelector("#heading");
  const button = document.querySelector("#change-button");

  button.addEventListener("click", () => {
    heading.textContent = "Updated Heading";
  });
</script>
```

When the user clicks the button, JavaScript updates the DOM. The browser then updates the rendered page as needed.

# 🗁 DOM vs HTML

| HTML | DOM |
| --- | --- |
| Markup language | Programming interface |
| Describes document structure | Represents document structure as objects |
| Written in HTML files or generated dynamically | Created and maintained by the browser |
| Uses tags and attributes | Uses nodes, objects, properties, and methods |
| Can be sent from a server | Exists as an in-memory document representation |
| Does not itself provide interaction logic | Can be manipulated using JavaScript |

# 🗁 DOM vs BOM

The **Document Object Model (DOM)** represents the web page, while the **Browser Object Model (BOM)** refers to browser-related objects and APIs outside the document itself.

Examples of browser-related APIs include:

* `window` — represents a browser window or browsing context.
* `location` — provides information about the current URL.
* `history` — provides access to session history.
* `navigator` — exposes information and capabilities related to the browser environment.
* `screen` — provides information about the display screen.

The `window` object is the global object in a traditional browser window context, and `document` is available through it.

```javascript
console.log(window.document);
console.log(window.location.href);
console.log(window.history);
console.log(window.navigator.userAgent);
```

Modern browser APIs are defined across multiple web platform specifications, so BOM is a useful conceptual term rather than one single formal API specification.

# 🗁 DOM vs Virtual DOM

The real DOM is the browser's actual document representation.

A **Virtual DOM** is an in-memory representation used by some UI libraries and frameworks to describe interface changes.

| Real DOM | Virtual DOM |
| --- | --- |
| Provided by the browser | Implemented by a library or framework |
| Represents the actual document | Represents UI structure in application memory |
| Directly affects the document when modified | Changes are processed before being applied to the real DOM |
| Provides native DOM APIs | Provides framework-specific rendering and update mechanisms |

A Virtual DOM is not a replacement for the browser DOM. It is an abstraction that some frameworks use to manage UI updates.

Not every modern framework relies on a traditional Virtual DOM architecture.

# 🗁 DOM Manipulation and Rendering

Changing the DOM can cause the browser to update the rendered page.

Depending on the type of change, the browser may need to perform:

* **Style recalculation:** Determines which CSS rules apply to affected elements.
* **Layout:** Calculates element sizes and positions.
* **Paint:** Produces visual output for elements.
* **Compositing:** Combines rendered layers for display.

Not every DOM change triggers all these stages. For example, changing an attribute that does not affect styling or layout may not require a layout recalculation.

Repeatedly reading layout-dependent properties and writing styles can cause performance problems when those operations force synchronous layout calculations.

# 🗁 DOM Readiness

JavaScript must interact with elements after they are available in the document.

For a script loaded with `defer`, the browser executes it after HTML parsing has completed.

```html
<head>
  <script src="app.js" defer></script>
</head>
```

For a regular script placed at the end of the body, the preceding HTML has already been parsed when the script executes.

```html
<body>
  <h1 id="heading">Hello</h1>

  <script src="app.js"></script>
</body>
```

For code that may execute before the document is ready, listen for `DOMContentLoaded`:

```javascript
document.addEventListener("DOMContentLoaded", () => {
  const heading = document.querySelector("#heading");

  console.log(heading.textContent);
});
```

`DOMContentLoaded` fires after the HTML document has been parsed and deferred scripts and module scripts have executed. It does not wait for every image or other external resource to finish loading.

# 🗁 Common DOM Misconceptions

* The DOM is not the same thing as the original HTML source.
* The DOM is not a JavaScript framework.
* Every DOM node is not an element.
* Text nodes and comments can exist between HTML elements.
* Changing the DOM does not automatically change the original server-side HTML file.
* `childNodes` and `children` do not return the same type of collection.
* The DOM is not limited to HTML; it can also represent XML documents.
* The Virtual DOM is not the browser's actual DOM.
* Every DOM update does not necessarily trigger layout and paint.
* The DOM is not exclusively controlled by JavaScript; browser parsing and other browser APIs can also modify it.

# 🗁 Best Practices

* Understand the difference between nodes and elements.
* Use semantic HTML to create meaningful document structures.
* Use `defer` or module scripts when appropriate to avoid unnecessary parser-blocking scripts.
* Prefer `textContent` when inserting plain text.
* Avoid inserting untrusted content using `innerHTML`.
* Use `children` when only element nodes are needed.
* Use `childNodes` when text nodes and comments are relevant.
* Avoid unnecessary DOM updates.
* Batch related DOM changes when practical.
* Use browser DevTools to inspect and debug the DOM tree.
* Understand DOM relationships before implementing complex traversal logic.

# 🗁 Summary

The DOM is the browser's object-based representation of a document. It organizes document content into a tree of nodes and exposes APIs that allow JavaScript to interact with that structure.

Understanding these fundamentals provides the foundation for selecting elements, traversing the DOM, modifying content, handling events, and building interactive web applications.

# 🗁 Further Reading

* [MDN — Introduction to the DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
* [MDN — Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
* [MDN — Node](https://developer.mozilla.org/en-US/docs/Web/API/Node)
* [MDN — Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)
* [WHATWG — DOM Standard](https://dom.spec.whatwg.org/)
