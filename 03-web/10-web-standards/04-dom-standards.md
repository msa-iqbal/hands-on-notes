# DOM Standards

The DOM (Document Object Model) is a programming interface that represents documents as structured objects.

It allows JavaScript and other programming languages to access, navigate, modify, and interact with document content.

DOM standards define how documents are represented, how nodes relate to one another, how events work, and how applications interact with document structures.

The modern DOM Standard is maintained by WHATWG.

Official specification: <https://dom.spec.whatwg.org/>

# 🗁 What Is the DOM?

The DOM represents an HTML document as a hierarchical tree of objects called nodes.

Each HTML element becomes an object that can be accessed and manipulated through JavaScript.

Consider this HTML:

```html
<!DOCTYPE html>
<html>
<head>
  <title>DOM Example</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>Learning DOM standards.</p>
</body>
</html>
```

The browser creates a document tree representing the document structure.

```text
Document
└── html
    ├── head
    │   └── title
    │       └── "DOM Example"
    └── body
        ├── h1
        │   └── "Hello World"
        └── p
            └── "Learning DOM standards."
```

JavaScript can use this tree to access and modify document content.

# 🗁 Purpose of DOM Standards

DOM standards establish consistent behavior for document manipulation and interaction.

Their main objectives include:

* **Document representation:** Define how documents are represented as objects.
* **Navigation:** Provide interfaces for accessing parent, child, and sibling nodes.
* **Manipulation:** Define how elements and nodes can be created, inserted, replaced, and removed.
* **Events:** Establish a common event handling model.
* **Interoperability:** Ensure browsers expose consistent document interfaces.
* **Integration:** Provide interfaces that work with HTML, CSS, and JavaScript.
* **Extensibility:** Support new web platform capabilities through standardized interfaces.

# 🗁 DOM Standard and Its History

The DOM has evolved through several generations of specifications.

Historically, DOM specifications were organized into numbered levels.

**DOM Level 1**

Introduced foundational interfaces for document navigation and manipulation.

**DOM Level 2**

Expanded DOM capabilities with features such as events, traversal, and styling interfaces.

**DOM Level 3**

Added further functionality, including document loading, saving, and other interfaces.

Modern DOM development no longer follows this numbered-level model.

The WHATWG DOM Standard continuously maintains the modern DOM specification as a living standard.

# 🗁 DOM Core Interfaces

The DOM defines several interfaces used to represent and manipulate documents.

Important interfaces include:

| Interface | Purpose |
| --- | --- |
| `Node` | Represents a node in a document tree. |
| `Document` | Represents the entire document. |
| `Element` | Represents an element node. |
| `HTMLElement` | Provides the base interface for HTML elements. |
| `Text` | Represents text content. |
| `Comment` | Represents a comment node. |
| `DocumentFragment` | Represents a lightweight document fragment. |
| `NodeList` | Represents a collection of nodes. |
| `NamedNodeMap` | Represents a collection of attributes. |
| `Event` | Represents an event. |
| `EventTarget` | Provides event-listener functionality. |

These interfaces form the foundation of DOM programming.

# 🗁 DOM Node Types

The DOM defines different node types.

Common examples include:

| Node type | Constant | Description |
| --- | --- | --- |
| Element | `Node.ELEMENT_NODE` | An HTML or XML element. |
| Attribute | `Node.ATTRIBUTE_NODE` | An attribute node. |
| Text | `Node.TEXT_NODE` | Text inside a document. |
| Comment | `Node.COMMENT_NODE` | A document comment. |
| Document | `Node.DOCUMENT_NODE` | The complete document. |
| Document type | `Node.DOCUMENT_TYPE_NODE` | The document type declaration. |
| Document fragment | `Node.DOCUMENT_FRAGMENT_NODE` | A lightweight document fragment. |

Example:

```html
<p id="message">Hello DOM</p>
```

```javascript
const paragraph = document.querySelector("#message");

console.log(paragraph.nodeType); 
// 1: ELEMENT_NODE

console.log(paragraph.firstChild.nodeType);
// 3: TEXT_NODE
```

# 🗁 Document Interface

The `Document` interface represents a web document and provides methods for accessing its contents.

Example:

```javascript
console.log(document.title);
console.log(document.URL);
console.log(document.documentElement);
console.log(document.body);
```

Common methods include:

```javascript
document.getElementById("app");

document.querySelector(".card");

document.querySelectorAll("button");

document.createElement("div");

document.createTextNode("Hello");
```

The `Document` interface is central to browser-based DOM manipulation.

# 🗁 Element Interface

The `Element` interface represents an element within a document.

It provides methods and properties for inspecting and modifying elements.

Example:

```html
<div id="app" class="container">
  <p>Hello World</p>
</div>
```

```javascript
const app = document.querySelector("#app");

console.log(app.tagName);
console.log(app.id);
console.log(app.className);

app.setAttribute("data-status", "active");

console.log(app.getAttribute("data-status"));
```

Common element methods include:

* `getAttribute()`
* `setAttribute()`
* `removeAttribute()`
* `hasAttribute()`
* `matches()`
* `closest()`
* `querySelector()`
* `querySelectorAll()`
* `insertAdjacentElement()`

# 🗁 DOM Tree Navigation

The DOM defines relationships between nodes.

Common navigation properties include:

| Property | Description |
| --- | --- |
| `parentNode` | Returns the parent node. |
| `parentElement` | Returns the parent element, if available. |
| `childNodes` | Returns all child nodes. |
| `children` | Returns child elements. |
| `firstChild` | Returns the first child node. |
| `lastChild` | Returns the last child node. |
| `firstElementChild` | Returns the first child element. |
| `lastElementChild` | Returns the last child element. |
| `nextSibling` | Returns the next sibling node. |
| `previousSibling` | Returns the previous sibling node. |
| `nextElementSibling` | Returns the next sibling element. |
| `previousElementSibling` | Returns the previous sibling element. |

Example:

```javascript
const list = document.querySelector("ul");

console.log(list.parentElement);
console.log(list.children);
console.log(list.firstElementChild);
console.log(list.lastElementChild);
```

The distinction between nodes and elements is important because text and comment nodes can exist between HTML elements.

# 🗁 DOM Manipulation Standards

DOM standards define methods for modifying document structures.

Example:

```javascript
const container = document.querySelector("#app");

const heading = document.createElement("h1");

heading.textContent = "Welcome";

container.appendChild(heading);
```

Modern DOM methods include:

* `append()`
* `prepend()`
* `before()`
* `after()`
* `replaceWith()`
* `remove()`
* `replaceChildren()`
* `appendChild()`
* `insertBefore()`
* `removeChild()`

These methods allow developers to update document structures dynamically.

# 🗁 DocumentFragment

A `DocumentFragment` is a lightweight document container that can hold nodes before they are inserted into a document.

It is useful when constructing multiple elements before adding them to the live DOM.

Example:

```javascript
const fragment = document.createDocumentFragment();

for (let index = 1; index <= 3; index++) {
  const item = document.createElement("li");

  item.textContent = `Item ${index}`;

  fragment.appendChild(item);
}

document.querySelector("ul").appendChild(fragment);
```

The fragment itself is not inserted as a separate element. Its children are moved into the target document.

# 🗁 DOM Events Standard

The DOM Standard defines the event model used by browsers.

Events represent actions or occurrences such as:

* Mouse interactions.
* Keyboard input.
* Form submission.
* Focus changes.
* Document loading-related events.
* Custom application events.

Example:

```javascript
const button = document.querySelector("button");

button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

The `EventTarget` interface provides the event-listener functionality used by many DOM objects.

# 🗁 Event Propagation

DOM events can travel through different phases.

The standard event flow consists of:

* **Capturing phase:** The event travels from the root toward the target.
* **Target phase:** The event reaches the target object.
* **Bubbling phase:** The event propagates back through ancestors when bubbling applies.

Example:

```javascript
document.querySelector("#parent").addEventListener(
  "click",
  () => console.log("Parent"),
  true
);

document.querySelector("#child").addEventListener(
  "click",
  () => console.log("Child")
);
```

The third argument enables capture when set to `true`.

Event propagation is important for event delegation and complex interactive interfaces.

# 🗁 Event Listener Options

The DOM Standard defines options for registering event listeners.

Example:

```javascript
const button = document.querySelector("button");

button.addEventListener(
  "click",
  handleClick,
  {
    capture: false,
    once: true,
    passive: true
  }
);
```

Important options:

| Option | Purpose |
| --- | --- |
| `capture` | Registers the listener for the capturing phase. |
| `once` | Automatically removes the listener after its first invocation. |
| `passive` | Indicates that the listener will not call `preventDefault()`. |
| `signal` | Uses an `AbortSignal` to control listener registration lifetime. |

Example using an abort signal:

```javascript
const controller = new AbortController();

button.addEventListener("click", handleClick, {
  signal: controller.signal
});

// Remove the listener.
controller.abort();
```

# 🗁 Custom Events

The DOM Standard provides `CustomEvent` for creating application-specific events.

Example:

```javascript
const event = new CustomEvent("user-login", {
  detail: {
    username: "developer"
  },
  bubbles: true
});

document.dispatchEvent(event);
```

Listening for the custom event:

```javascript
document.addEventListener("user-login", (event) => {
  console.log(event.detail.username);
});
```

Custom events allow different parts of an application to communicate through the standard event system.

# 🗁 DOM and CSSOM

The DOM and CSSOM are related but represent different aspects of a web document.

**DOM**

Represents document structure and content.

**CSSOM**

Represents CSS stylesheets and their rules.

Browsers use information from both to calculate how document elements should be rendered.

Example:

```javascript
const heading = document.querySelector("h1");

heading.style.color = "blue";
```

The JavaScript code accesses an element through the DOM and modifies its inline CSS declaration through the CSSOM-related style interface.

# 🗁 DOM Collections

The DOM provides different collection interfaces.

Two commonly encountered collections are `NodeList` and `HTMLCollection`.

| Feature | NodeList | HTMLCollection |
| --- | --- | --- |
| Contains | Nodes | Elements |
| Can contain text nodes | Yes, depending on how obtained | No |
| Common source | `querySelectorAll()` | `getElementsByClassName()` |
| Live or static | Depends on the API | Commonly live |
| Array methods | Limited; modern NodeLists are iterable | Not a full array |

Example:

```javascript
const staticList = document.querySelectorAll("p");

const liveCollection = document.getElementsByTagName("p");
```

`querySelectorAll()` returns a static `NodeList`, while `getElementsByTagName()` returns a live `HTMLCollection`.

# 🗁 DOM Security Considerations

DOM manipulation can introduce security vulnerabilities when untrusted input is treated as executable HTML.

One important example is Cross-Site Scripting (XSS).

Unsafe:

```javascript
const userInput = "<img src=x onerror=alert(1)>";

document.querySelector("#output").innerHTML = userInput;
```

Safer for displaying plain text:

```javascript
const userInput = "<img src=x onerror=alert(1)>";

document.querySelector("#output").textContent = userInput;
```

Important practices:

* Prefer `textContent` for plain text.
* Avoid inserting untrusted content through `innerHTML`.
* Sanitize HTML when rich user-generated markup is genuinely required.
* Use trusted sanitization libraries and appropriate security controls.
* Avoid unsafe DOM APIs when handling external data.
* Treat data from URLs, forms, and APIs as untrusted.

# 🗁 DOM Compatibility

Modern browsers generally provide a shared set of DOM interfaces, but implementation bugs and differences can still occur.

Compatibility considerations include:

* Support for newer DOM methods.
* Event behavior.
* Shadow DOM capabilities.
* Mutation Observer behavior.
* Custom element support.
* Browser-specific implementation bugs.

Useful references:

* DOM Standard: <https://dom.spec.whatwg.org/>
* MDN DOM documentation: <https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model>
* Can I Use: <https://caniuse.com/>

# 🗁 DOM Testing and Validation

DOM behavior should be tested in actual browser environments.

Useful testing approaches include:

* Unit testing DOM-related functions.
* Integration testing interactive components.
* Browser automation.
* Event propagation testing.
* Accessibility testing.
* Cross-browser testing.

Useful tools include:

* Web Platform Tests.
* Playwright.
* WebDriver.
* Browser developer tools.
* Testing Library.

DOM conformance tests help verify platform behavior, while application tests verify that the application uses those interfaces correctly.

# 🗁 Practical DOM Standards Workflow

When working with the DOM:

* Understand the DOM Standard and its interfaces.
* Use appropriate document and element methods.
* Respect node relationships and document structure.
* Use standard event listeners.
* Understand event propagation.
* Prefer semantic HTML before adding custom DOM behavior.
* Avoid unsafe insertion of untrusted HTML.
* Test interactions across relevant browsers.
* Verify keyboard and assistive technology behavior.
* Use automated tests for important DOM functionality.

# 🗁 Common DOM Standards Mistakes

* Treating every node as an element.
* Assuming all DOM collections are static.
* Confusing event capturing with bubbling.
* Using `innerHTML` with untrusted content.
* Modifying the DOM unnecessarily.
* Assuming DOM Level 1, 2, and 3 remain the current specification model.
* Treating the DOM and CSSOM as the same object model.
* Assuming browser support is identical for every newer DOM API.
* Forgetting to remove event listeners when their lifecycle requires it.

# 🗁 Checklist

* [ ] Understand the purpose of DOM standards.
* [ ] Know where the modern DOM Standard is maintained.
* [ ] Understand the DOM tree structure.
* [ ] Recognize common DOM interfaces.
* [ ] Understand node types.
* [ ] Use document and element methods correctly.
* [ ] Understand node navigation.
* [ ] Know how DOM manipulation works.
* [ ] Understand event propagation.
* [ ] Use event listener options correctly.
* [ ] Understand custom events.
* [ ] Distinguish DOM from CSSOM.
* [ ] Understand DOM collection behavior.
* [ ] Apply secure DOM manipulation practices.
* [ ] Test DOM behavior across browsers.

# 🗁 Summary

DOM standards define how web documents are represented, accessed, manipulated, and interacted with through programming interfaces.

The modern DOM Standard provides a common model for document nodes, elements, events, and related browser functionality.

Developers should understand DOM interfaces, event propagation, collection behavior, and security considerations to build reliable and maintainable browser applications.
