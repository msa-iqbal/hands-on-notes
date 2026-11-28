# Modifying DOM Elements

JavaScript provides several APIs for modifying existing DOM elements. Developers use these APIs to update text, replace HTML content, change element attributes, insert new content, remove nodes, and move elements within the document.

DOM modification is fundamental to building dynamic web applications because it allows the interface to respond to user interactions, application state, and external data.

Common DOM modification operations include:

* Updating text content.
* Replacing HTML content.
* Inserting new nodes.
* Replacing existing elements.
* Removing elements.
* Moving elements.
* Updating element properties.

# 🗁 Understanding DOM Modification

Consider this HTML:

```html
<div id="container">
  <h1 id="heading">Original Heading</h1>
  <p id="description">Original description.</p>
</div>
```

JavaScript can modify its content without reloading the page.

```javascript
const heading = document.querySelector("#heading");

heading.textContent = "Updated Heading";
```

The browser updates the corresponding DOM node and renders the changed content.

# 🗁 textContent

The `textContent` property gets or sets the text content of an element and its descendants.

**Reading text content**

```html
<div id="container">
  <h1>Hello</h1>
  <p>Welcome to JavaScript.</p>
</div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.textContent);
```

The returned string contains the text from the element and its descendants.

**Setting text content**

```javascript
const heading = document.querySelector("h1");

heading.textContent = "New Heading";
```

The existing child content is replaced with a text node containing the assigned string.

**Inserting text containing HTML characters**

```javascript
const container = document.querySelector("#container");

container.textContent = "<strong>Hello</strong>";
```

The browser displays the literal text:

```text
<strong>Hello</strong>
```

It does not interpret the string as HTML markup.

This makes `textContent` a good choice when inserting untrusted or user-provided text.

# 🗁 innerText

The `innerText` property gets or sets the rendered text of an element.

Example:

```html
<div id="container">
  <h1>Hello</h1>
  <p>Welcome to JavaScript.</p>
</div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.innerText);
```

Unlike `textContent`, `innerText` considers rendered appearance and CSS visibility.

For example:

```html
<div id="container">
  <p>Visible text</p>
  <p hidden>Hidden text</p>
</div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.textContent);
console.log(container.innerText);
```

The `textContent` result includes the hidden paragraph's text, while `innerText` generally excludes text that is not rendered.

**textContent vs innerText**

| Feature | textContent | innerText |
| --- | --- | --- |
| Reads text | Yes | Yes |
| Considers CSS rendering | No | Yes |
| Includes hidden descendant text | Yes | Generally no |
| May trigger layout calculation | Generally no | Can |
| Sets text content | Yes | Yes |
| Parses HTML | No | No |

Use `textContent` for most programmatic text updates. Use `innerText` when rendered text behavior is specifically required.

# 🗁 innerHTML

The `innerHTML` property gets or sets the HTML markup inside an element.

**Reading HTML content**

```html
<div id="container">
  <h1>Hello</h1>
  <p>Welcome to JavaScript.</p>
</div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.innerHTML);
```

The result contains the serialized markup of the element's descendants.

**Setting HTML content**

```javascript
const container = document.querySelector("#container");

container.innerHTML = `
  <h2>Updated Heading</h2>
  <p>Updated description.</p>
`;
```

The browser parses the supplied HTML string and replaces the existing children with the resulting nodes.

**Adding multiple elements**

```javascript
const container = document.querySelector("#container");

container.innerHTML = `
  <article class="card">
    <h2>JavaScript</h2>
    <p>Learn DOM manipulation.</p>
  </article>

  <article class="card">
    <h2>TypeScript</h2>
    <p>Learn static typing.</p>
  </article>
`;
```

**Appending HTML without replacing existing content**

Using `innerHTML +=` may appear convenient:

```javascript
container.innerHTML += "<p>New paragraph</p>";
```

However, this reads and serializes the existing markup, concatenates the new string, and reparses the result. Existing descendant nodes are replaced, which can remove event listeners and other node-specific state.

Prefer DOM insertion methods when adding new content:

```javascript
const paragraph = document.createElement("p");

paragraph.textContent = "New paragraph";

container.appendChild(paragraph);
```

# 🗁 outerHTML

The `outerHTML` property gets or sets the HTML serialization of an element, including the element itself.

**Reading outerHTML**

```html
<div id="container">
  <p>Hello</p>
</div>
```

```javascript
const container = document.querySelector("#container");

console.log(container.outerHTML);
```

Output:

```html
<div id="container">
  <p>Hello</p>
</div>
```

**Replacing an element**

```javascript
const container = document.querySelector("#container");

container.outerHTML = `
  <section id="new-container">
    <h2>New Section</h2>
    <p>New content.</p>
  </section>
`;
```

The original element is replaced in its parent with the parsed replacement markup.

An important detail: the JavaScript variable `container` still references the original, detached element. It does not automatically become a reference to the newly created section.

```javascript
const oldElement = document.querySelector("#container");

oldElement.outerHTML = "<section>Replacement</section>";

console.log(oldElement.isConnected); // false
```

# 🗁 replaceChildren()

The `replaceChildren()` method replaces all existing child nodes of an element with the supplied nodes or strings.

```html
<div id="container">
  <h1>Old Heading</h1>
  <p>Old paragraph</p>
</div>
```

```javascript
const container = document.querySelector("#container");

const heading = document.createElement("h2");
heading.textContent = "New Heading";

const paragraph = document.createElement("p");
paragraph.textContent = "New paragraph";

container.replaceChildren(heading, paragraph);
```

You can also pass strings:

```javascript
container.replaceChildren("New content");
```

If called without arguments, it removes all children.

```javascript
container.replaceChildren();
```

This method is useful when replacing an element's complete content while retaining the parent element itself.

# 🗁 replaceChild()

The `replaceChild()` method replaces an existing child node with another node.

Syntax:

```javascript
parent.replaceChild(newNode, oldNode);
```

Example:

```html
<div id="container">
  <p id="old">Old paragraph</p>
</div>
```

```javascript
const container = document.querySelector("#container");

const oldParagraph = document.querySelector("#old");

const newParagraph = document.createElement("p");
newParagraph.textContent = "New paragraph";

container.replaceChild(newParagraph, oldParagraph);
```

The new paragraph takes the position of the old paragraph.

The method returns the removed node.

```javascript
const removedNode = container.replaceChild(
  newParagraph,
  oldParagraph
);
```

# 🗁 replaceWith()

The `replaceWith()` method replaces an element with one or more nodes or strings.

```html
<div id="old-container">
  <p>Old content</p>
</div>
```

```javascript
const oldContainer = document.querySelector("#old-container");

const newContainer = document.createElement("section");
newContainer.textContent = "New content";

oldContainer.replaceWith(newContainer);
```

It can also accept multiple arguments:

```javascript
oldContainer.replaceWith(
  document.createElement("hr"),
  "Replacement text"
);
```

Unlike `replaceChild()`, this method is called directly on the element being replaced.

# 🗁 append() and prepend()

The `append()` method inserts nodes or strings at the end of an element.

```javascript
const container = document.querySelector("#container");

const paragraph = document.createElement("p");
paragraph.textContent = "Appended paragraph";

container.append(paragraph);
```

The `prepend()` method inserts content at the beginning.

```javascript
const heading = document.createElement("h2");
heading.textContent = "New Heading";

container.prepend(heading);
```

Both methods accept multiple arguments.

```javascript
container.append("Some text", paragraph);
```

# 🗁 before() and after()

The `before()` method inserts content immediately before an element in its parent's child list.

```javascript
const heading = document.querySelector("h1");

const paragraph = document.createElement("p");
paragraph.textContent = "Content before heading";

heading.before(paragraph);
```

The `after()` method inserts content immediately after an element.

```javascript
const heading = document.querySelector("h1");

const paragraph = document.createElement("p");
paragraph.textContent = "Content after heading";

heading.after(paragraph);
```

These methods are useful when inserting elements relative to an existing element without directly accessing its parent.

# 🗁 remove()

The `remove()` method removes an element from the DOM.

```html
<div id="container">
  <p id="message">Hello, World!</p>
</div>
```

```javascript
const message = document.querySelector("#message");

message.remove();
```

The paragraph is removed from the document.

The JavaScript variable still references the detached element until that reference is released.

# 🗁 removeChild()

The `removeChild()` method removes a specified child node from its parent.

Syntax:

```javascript
parent.removeChild(child);
```

Example:

```javascript
const container = document.querySelector("#container");

const paragraph = container.querySelector("p");

container.removeChild(paragraph);
```

It returns the removed node.

```javascript
const removedNode = container.removeChild(paragraph);

console.log(removedNode);
```

**remove() vs removeChild()**

| Feature | remove() | removeChild() |
| --- | --- | --- |
| Called on | Element or Node being removed | Parent node |
| Requires parent reference | No | Yes |
| Returns removed node | No | Yes |
| Removes from DOM | Yes | Yes |

Use `remove()` when you already have a reference to the element. Use `removeChild()` when working through its parent node.

# 🗁 Moving DOM Elements

Appending or inserting an existing node into another parent moves it rather than creating a duplicate.

HTML:

```html
<div id="first">
  <p id="message">Hello</p>
</div>

<div id="second"></div>
```

JavaScript:

```javascript
const message = document.querySelector("#message");

const second = document.querySelector("#second");

second.appendChild(message);
```

The paragraph is removed from the first container and inserted into the second.

The original node remains the same object.

```javascript
console.log(message.parentElement.id); // second
```

To create a separate copy, use `cloneNode()`:

```javascript
const copy = message.cloneNode(true);

second.appendChild(copy);
```

# 🗁 Modifying Element Properties

DOM elements expose JavaScript properties that can be modified directly.

**Changing input values**

```html
<input id="username" type="text" value="Guest">
```

```javascript
const input = document.querySelector("#username");

input.value = "Muhammad";
```

**Changing image sources**

```html
<img id="logo" src="old-logo.png" alt="Logo">
```

```javascript
const image = document.querySelector("#logo");

image.src = "new-logo.png";
image.alt = "Updated Logo";
```

**Changing link destinations**

```html
<a id="website" href="https://example.com">Visit</a>
```

```javascript
const link = document.querySelector("#website");

link.href = "https://developer.mozilla.org";
link.textContent = "MDN Web Docs";
```

**Changing checkbox state**

```html
<input id="subscribe" type="checkbox">
```

```javascript
const checkbox = document.querySelector("#subscribe");

checkbox.checked = true;
```

Property changes update the corresponding DOM element state. Not every property assignment necessarily changes the original HTML attribute.

# 🗁 DOM Modification and Event Listeners

Some DOM modification methods replace existing nodes or descendants. This can affect event listeners attached to those nodes.

Example:

```javascript
const container = document.querySelector("#container");

const button = document.querySelector("#button");

button.addEventListener("click", () => {
  console.log("Button clicked");
});

container.innerHTML = "<button id='button'>New Button</button>";
```

The original button is removed and replaced with a new button. The event listener attached to the original button does not transfer to the replacement.

To avoid this, you can:

* Modify only the required text or attributes.
* Use `append()` or `insertBefore()` when adding content.
* Re-register listeners on newly created elements.
* Use event delegation when handling events on dynamic child elements.

# 🗁 Security Considerations

DOM modification can introduce security vulnerabilities when untrusted data is treated as HTML.

**Unsafe approach**

```javascript
const userInput = '<img src=x onerror=alert("XSS")>';

container.innerHTML = userInput;
```

The browser parses the input as markup, potentially creating executable event-handler attributes.

**Safer approach for plain text**

```javascript
const userInput = '<img src=x onerror=alert("XSS")>';

container.textContent = userInput;
```

The content is inserted as text instead of being interpreted as HTML.

When HTML insertion is genuinely required, use a trusted sanitization library and consider Trusted Types and an appropriate Content Security Policy.

# 🗁 Practical Example: Dynamic Product Management

HTML:

```html
<div class="product-manager">
  <h1>Product Manager</h1>

  <div id="product-list">
    <article class="product" data-id="1">
      <h2>Keyboard</h2>
      <p>Price: $100</p>
      <button class="remove-product" type="button">Remove</button>
    </article>

    <article class="product" data-id="2">
      <h2>Mouse</h2>
      <p>Price: $50</p>
      <button class="remove-product" type="button">Remove</button>
    </article>
  </div>

  <button id="add-product" type="button">Add Product</button>
</div>
```

JavaScript:

```javascript
const productList = document.querySelector("#product-list");
const addButton = document.querySelector("#add-product");

let nextId = 3;

function createProduct(name, price, id) {
  const article = document.createElement("article");
  article.classList.add("product");
  article.dataset.id = id;

  const heading = document.createElement("h2");
  heading.textContent = name;

  const paragraph = document.createElement("p");
  paragraph.textContent = `Price: $${price}`;

  const removeButton = document.createElement("button");
  removeButton.type = "button";
  removeButton.classList.add("remove-product");
  removeButton.textContent = "Remove";

  article.append(heading, paragraph, removeButton);

  return article;
}

addButton.addEventListener("click", () => {
  const product = createProduct(
    "New Product",
    100,
    nextId++
  );

  productList.appendChild(product);
});

productList.addEventListener("click", (event) => {
  const removeButton = event.target.closest(".remove-product");

  if (!removeButton || !productList.contains(removeButton)) {
    return;
  }

  const product = removeButton.closest(".product");

  product.remove();
});
```

This example demonstrates:

* Creating elements dynamically.
* Updating element content.
* Managing custom data attributes.
* Appending new products.
* Removing existing products.
* Using event delegation for dynamically created elements.

# 🗁 Best Practices

* Use `textContent` for plain text updates.
* Use `innerHTML` only when HTML parsing is intentionally required.
* Avoid replacing entire containers when a smaller update is sufficient.
* Prefer `append()`, `prepend()`, and `replaceChildren()` for clear DOM operations.
* Use `remove()` when directly removing an element.
* Use `replaceWith()` when replacing an existing element.
* Understand that inserting an existing node moves it.
* Use `cloneNode()` when a separate copy is required.
* Be aware that replacing nodes removes listeners attached to the original nodes.
* Use event delegation for frequently generated child elements.
* Avoid unnecessary DOM mutations.
* Sanitize untrusted HTML before inserting it into the document.

# 🗁 Common Mistakes

* Confusing `textContent`, `innerText`, and `innerHTML`.
* Assuming `innerHTML +=` preserves existing descendant nodes.
* Expecting `outerHTML` replacement to update the original JavaScript reference.
* Trying to remove an element using `removeChild()` from the wrong parent.
* Assuming `appendChild()` duplicates an existing node.
* Replacing an element and expecting its event listeners to remain attached.
* Treating user input as trusted HTML.
* Updating the entire DOM when only one element needs modification.
* Confusing DOM properties with HTML attributes.

# 🗁 Summary

JavaScript provides several APIs for modifying DOM elements and their content.

Use `textContent` and `innerText` to manage text, `innerHTML` and `outerHTML` when HTML serialization or parsing is required, and methods such as `append()`, `prepend()`, `replaceWith()`, and `remove()` to update document structure.

Understanding how these methods affect existing nodes, event listeners, and document state is essential for building reliable and secure web applications.

# 🗁 Further Reading

* [MDN — Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
* [MDN — HTMLElement.innerText](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText)
* [MDN — Element.innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML)
* [MDN — Element.outerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/outerHTML)
* [MDN — Element.replaceChildren()](https://developer.mozilla.org/en-US/docs/Web/API/Element/replaceChildren)
* [MDN — Element.replaceWith()](https://developer.mozilla.org/en-US/docs/Web/API/Element/replaceWith)
* [MDN — Element.remove()](https://developer.mozilla.org/en-US/docs/Web/API/Element/remove)
* [MDN — Node.removeChild()](https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild)
* [MDN — DOM-based XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)
