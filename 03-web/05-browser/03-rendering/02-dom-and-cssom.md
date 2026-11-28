# DOM and CSSOM

The Document Object Model (DOM) and CSS Object Model (CSSOM) are fundamental browser data structures used to represent webpage content and styling.

The browser builds these structures by processing HTML and CSS.

* **DOM:** Represents the structure and content of an HTML document.
* **CSSOM:** Represents CSS stylesheets and their rules.

Together, the DOM and CSSOM provide the information the browser needs to calculate styles and render a webpage.

Understanding both models helps developers understand browser rendering, JavaScript DOM manipulation, CSS behavior, and performance optimization.

# 🗁 Document Object Model (DOM)

The DOM is a programming interface that represents an HTML document as a hierarchical tree of objects called nodes.

Each HTML element, attribute, and text content can be represented by nodes in the DOM.

Example HTML:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Website</title>
</head>
<body>
  <main>
    <h1>Hello World</h1>
    <p>Welcome to my website.</p>
  </main>
</body>
</html>
```

Conceptual DOM tree:

```text
Document
  │
  └── html
       │
       ├── head
       │    │
       │    └── title
       │         └── "My Website"
       │
       └── body
            │
            └── main
                 │
                 ├── h1
                 │    └── "Hello World"
                 │
                 └── p
                      └── "Welcome to my website."
```

The browser constructs this tree while parsing HTML.

JavaScript can access and modify the DOM through browser APIs.

# 🗁 DOM Node Types

The DOM contains different types of nodes.

Common node types include:

| Node Type | Description | Example |
| --- | --- | --- |
| Document | Represents the entire document | `document` |
| Element | Represents an HTML element | `<div>` |
| Text | Represents text content | `Hello World` |
| Attribute | Represents an element attribute | `class="container"` |
| Comment | Represents an HTML comment | `<!-- comment -->` |
| DocumentFragment | Represents a lightweight document fragment | `document.createDocumentFragment()` |

Example:

```html
<div class="container">
  Hello World
  <!-- This is a comment -->
</div>
```

In this example:

* `div` is an element node.
* `class` is an attribute.
* `Hello World` is a text node.
* The comment is a comment node.

# 🗁 DOM Node Relationships

DOM nodes have relationships that describe their position in the document tree.

Important relationships include:

| Relationship | Description |
| --- | --- |
| Parent | The node directly containing another node |
| Child | A node directly contained by another node |
| Sibling | Nodes sharing the same parent |
| Ancestor | Any node higher in the hierarchy |
| Descendant | Any node nested inside another node |

Example:

```html
<div>
  <h1>Title</h1>
  <p>Description</p>
</div>
```

Here:

* `div` is the parent of `h1` and `p`.
* `h1` and `p` are children of `div`.
* `h1` and `p` are siblings.
* `div` is an ancestor of both elements.

JavaScript can navigate these relationships:

```javascript
const heading = document.querySelector("h1");

console.log(heading.parentElement);
console.log(heading.nextElementSibling);
console.log(heading.previousElementSibling);
console.log(heading.children);
```

# 🗁 DOM Interfaces

The browser provides several interfaces for interacting with the DOM.

| Interface | Responsibility |
| --- | --- |
| `Node` | Provides common functionality for DOM nodes |
| `Document` | Represents the document |
| `Element` | Represents an element |
| `HTMLElement` | Provides functionality specific to HTML elements |
| `Text` | Represents text nodes |
| `DocumentFragment` | Represents a lightweight document fragment |
| `NodeList` | Represents a collection of nodes |
| `HTMLCollection` | Represents a live collection of HTML elements |

Example:

```javascript
const element = document.querySelector(".container");

console.log(element instanceof Element);
console.log(element instanceof HTMLElement);
console.log(element.nodeType);
console.log(element.nodeName);
```

# 🗁 CSS Object Model (CSSOM)

The CSS Object Model represents the stylesheets and CSS rules associated with a document.

It allows browsers and JavaScript to work with CSS programmatically.

Example CSS:

```css
body {
  font-family: Arial, sans-serif;
}

.container {
  width: 800px;
  margin: auto;
}

h1 {
  color: blue;
  font-size: 32px;
}
```

Conceptual CSSOM representation:

```text
CSSOM
 │
 ├── body
 │    └── font-family: Arial, sans-serif
 │
 ├── .container
 │    ├── width: 800px
 │    └── margin: auto
 │
 └── h1
      ├── color: blue
      └── font-size: 32px
```

This is a simplified conceptual representation, not the exact internal structure used by browser engines.

The CSSOM contains stylesheet rules and their associated declarations.

# 🗁 CSSOM Interfaces

Browsers expose CSSOM functionality through several interfaces.

| Interface | Responsibility |
| --- | --- |
| `CSSStyleSheet` | Represents a stylesheet |
| `CSSRule` | Represents a CSS rule |
| `CSSStyleRule` | Represents a style rule |
| `CSSStyleDeclaration` | Represents CSS property declarations |
| `CSSStyleSheetList` | Represents a collection of stylesheets |
| `CSSGroupingRule` | Represents grouping rules such as media queries |

Example:

```javascript
const stylesheet = document.styleSheets[0];

console.log(stylesheet);
console.log(stylesheet.cssRules);
```

You can inspect individual rules:

```javascript
const stylesheet = document.styleSheets[0];

for (const rule of stylesheet.cssRules) {
  console.log(rule.cssText);
}
```

Access to stylesheet rules can be restricted by cross-origin security rules.

# 🗁 Accessing Stylesheets Through JavaScript

The `document.styleSheets` property provides access to stylesheets associated with the document.

Example:

```html
<style>
  .card {
    color: blue;
    padding: 20px;
  }
</style>
```

JavaScript:

```javascript
const stylesheet = document.styleSheets[0];

console.log(stylesheet.cssRules.length);
```

You can inspect the CSS rules:

```javascript
const stylesheet = document.styleSheets[0];

for (const rule of stylesheet.cssRules) {
  console.log(rule.selectorText);
  console.log(rule.style.cssText);
}
```

The `selectorText` property is available on style rules such as `CSSStyleRule`.

# 🗁 Modifying CSSOM Through JavaScript

JavaScript can modify stylesheet rules using CSSOM APIs.

Example:

```javascript
const stylesheet = document.styleSheets[0];

stylesheet.insertRule(
  ".card { background-color: lightblue; }",
  stylesheet.cssRules.length
);
```

You can also delete a rule:

```javascript
stylesheet.deleteRule(0);
```

These operations modify the stylesheet itself.

The browser may need to recalculate styles and update rendering after stylesheet changes.

# 🗁 Inline Styles and CSSOM

An element's `style` property provides access to its inline CSS declarations through `CSSStyleDeclaration`.

Example:

```html
<div id="box" style="color: red; padding: 10px;">
  Hello
</div>
```

JavaScript:

```javascript
const box = document.querySelector("#box");

console.log(box.style.color);
console.log(box.style.padding);
```

Modify inline styles:

```javascript
box.style.color = "blue";
box.style.backgroundColor = "lightgray";
box.style.padding = "20px";
```

The `style` property represents inline declarations, not every computed or inherited style applied to the element.

# 🗁 Computed Styles

Computed styles represent the values obtained after the browser applies the CSS cascade and resolves applicable style information.

Use `getComputedStyle()` to inspect them.

Example:

```html
<style>
  .box {
    color: blue;
    font-size: 20px;
  }
</style>

<div class="box">Hello World</div>
```

JavaScript:

```javascript
const box = document.querySelector(".box");

const styles = getComputedStyle(box);

console.log(styles.color);
console.log(styles.fontSize);
console.log(styles.display);
```

Unlike `element.style`, `getComputedStyle()` can return values from external stylesheets, embedded stylesheets, inherited styles, and browser defaults.

It returns a read-only style declaration.

# 🗁 DOM vs CSSOM

DOM and CSSOM serve different purposes.

| Feature | DOM | CSSOM |
| --- | --- | --- |
| Full Name | Document Object Model | CSS Object Model |
| Represents | Document structure and content | Stylesheets and CSS rules |
| Built From | HTML | CSS |
| Main Purpose | Manage document content | Manage styling information |
| JavaScript Access | `document` and DOM APIs | `document.styleSheets` and CSSOM APIs |
| Modification | Add, remove, or update nodes | Add, remove, or update CSS rules |
| Rendering Role | Provides document structure | Provides style information |

Example:

```html
<div class="card">
  <h1>Hello</h1>
</div>
```

```css
.card {
  background-color: lightgray;
  padding: 20px;
}
```

The DOM represents the `div` and `h1` elements.

The CSSOM represents the `.card` styling rule.

The browser uses both when calculating the visual appearance of the document.

# 🗁 DOM and CSSOM in the Rendering Pipeline

DOM and CSSOM are important inputs to the browser's rendering process.

A simplified sequence:

```text
HTML
 │
 ▼
HTML Parser
 │
 ▼
DOM
 │
 │
CSS
 │
 ▼
CSS Parser
 │
 ▼
CSSOM
 │
 │
 ▼
Style Calculation
 │
 ▼
Layout
 │
 ▼
Paint
 │
 ▼
Compositing
```

The browser combines document structure and stylesheet information to calculate the styles applied to elements.

It then determines layout, paints visual content, and composites the final result.

JavaScript can modify the DOM or CSSOM, causing the browser to perform the necessary rendering updates.

# 🗁 DOM and CSSOM Performance Considerations

DOM and CSSOM operations can influence rendering performance.

Important considerations include:

* Avoid unnecessary DOM modifications.
* Avoid repeatedly rebuilding large portions of the DOM.
* Batch multiple DOM updates.
* Avoid excessive stylesheet rule modifications.
* Avoid repeatedly reading layout-dependent properties between DOM writes.
* Prefer efficient selectors and manageable CSS structures.
* Use `DocumentFragment` when assembling multiple nodes before insertion.
* Use browser Developer Tools to identify expensive style recalculations and layout operations.

Example using `DocumentFragment`:

```javascript
const list = document.querySelector("ul");

const fragment = document.createDocumentFragment();

for (let index = 1; index <= 5; index++) {
  const item = document.createElement("li");

  item.textContent = `Item ${index}`;

  fragment.appendChild(item);
}

list.appendChild(fragment);
```

The fragment allows multiple nodes to be assembled before insertion into the document.

This can reduce repeated document updates during construction, although actual performance benefits depend on the operation and browser.

# 🗁 Best Practices

* Understand the difference between DOM and CSSOM.
* Use appropriate DOM interfaces for document manipulation.
* Use CSSOM APIs when dynamically modifying stylesheet rules.
* Use `getComputedStyle()` when computed values are required.
* Remember that `element.style` only represents inline styles.
* Avoid unnecessary DOM and stylesheet updates.
* Batch DOM operations where practical.
* Be aware of cross-origin stylesheet access restrictions.
* Use browser Developer Tools to inspect DOM, styles, and rendering behavior.

# 🗁 Key Takeaways

* DOM represents the document as a tree of nodes.
* CSSOM represents stylesheets and CSS rules.
* The browser constructs the DOM from HTML.
* The browser constructs the CSSOM from CSS.
* JavaScript can access and modify both models.
* `document.styleSheets` provides access to stylesheets.
* `element.style` provides access to inline CSS declarations.
* `getComputedStyle()` provides computed style information.
* DOM and CSSOM work together during style calculation and rendering.
