# Selecting DOM Elements

Selecting DOM elements is one of the most common operations in JavaScript web development. Before modifying an element, handling its events, or reading its content, you usually need to locate it in the DOM tree.

JavaScript provides several methods for selecting elements, including:

* `getElementById()`
* `getElementsByClassName()`
* `getElementsByTagName()`
* `querySelector()`
* `querySelectorAll()`

Understanding their differences helps you write efficient, readable, and maintainable DOM code.

# 🗁 Why Element Selection Matters

Consider the following HTML:

```html
<div class="container">
  <h1 id="title">Welcome</h1>
  <p class="description">Learn JavaScript DOM.</p>
  <button id="submit">Submit</button>
</div>
```

JavaScript can select individual elements and interact with them.

```javascript
const title = document.getElementById("title");

title.textContent = "DOM Selection";
```

The browser updates the heading because JavaScript has selected the corresponding DOM element.

# 🗁 getElementById()

The `getElementById()` method selects an element using its `id` attribute.

Syntax:

```javascript
document.getElementById(id);
```

Example:

```html
<h1 id="main-title">Hello, World!</h1>
```

```javascript
const heading = document.getElementById("main-title");

console.log(heading);
console.log(heading.textContent);
```

Output:

```text
Hello, World!
```

Important characteristics:

* Selects an element by its ID.
* Returns the matching element.
* Returns `null` if no matching element exists.
* IDs are expected to be unique within a document.
* Does not require the `#` symbol.

Correct:

```javascript
document.getElementById("main-title");
```

Incorrect:

```javascript
document.getElementById("#main-title");
```

You can also use it to modify an element:

```javascript
const heading = document.getElementById("main-title");

if (heading) {
  heading.style.color = "blue";
}
```

# 🗁 getElementsByClassName()

The `getElementsByClassName()` method selects elements based on their class names.

Syntax:

```javascript
document.getElementsByClassName(classNames);
```

Example:

```html
<p class="description">First paragraph</p>
<p class="description">Second paragraph</p>
<p class="description">Third paragraph</p>
```

```javascript
const paragraphs = document.getElementsByClassName("description");

console.log(paragraphs);
console.log(paragraphs.length);
```

Output:

```text
3
```

It returns an `HTMLCollection` containing matching elements.

**Selecting multiple classes**

You can provide multiple class names separated by spaces.

```html
<div class="card active">Card One</div>
<div class="card">Card Two</div>
<div class="card active">Card Three</div>
```

```javascript
const activeCards = document.getElementsByClassName("card active");

console.log(activeCards.length);
```

Both classes must be present on the matching element.

**Accessing collection elements**

```javascript
const cards = document.getElementsByClassName("card");

console.log(cards[0]);
console.log(cards[1]);
console.log(cards.item(0));
```

**Iterating over an HTMLCollection**

An `HTMLCollection` is iterable in modern browsers, so you can use `for...of`.

```javascript
const cards = document.getElementsByClassName("card");

for (const card of cards) {
  console.log(card.textContent);
}
```

You can also convert it into an array:

```javascript
const cards = Array.from(
  document.getElementsByClassName("card")
);

cards.forEach((card) => {
  console.log(card.textContent);
});
```

# 🗁 getElementsByTagName()

The `getElementsByTagName()` method selects elements by their HTML tag names.

Syntax:

```javascript
document.getElementsByTagName(tagName);
```

Example:

```html
<h2>First Heading</h2>
<h2>Second Heading</h2>
<p>Paragraph</p>
```

```javascript
const headings = document.getElementsByTagName("h2");

console.log(headings.length);
```

It returns an `HTMLCollection`.

You can select all elements:

```javascript
const allElements = document.getElementsByTagName("*");

console.log(allElements);
```

The wildcard `*` matches all elements in the document.

**Iterating over elements**

```javascript
const paragraphs = document.getElementsByTagName("p");

for (const paragraph of paragraphs) {
  console.log(paragraph.textContent);
}
```

Tag names are case-insensitive for HTML documents, but XML documents have different case-sensitivity rules.

# 🗁 querySelector()

The `querySelector()` method selects the first element matching a CSS selector.

Syntax:

```javascript
document.querySelector(selectors);
```

Unlike the previous methods, it accepts CSS selector syntax.

**Selecting by element name**

```javascript
const heading = document.querySelector("h1");
```

**Selecting by ID**

```javascript
const heading = document.querySelector("#main-title");
```

**Selecting by class**

```javascript
const container = document.querySelector(".container");
```

**Selecting by attribute**

```javascript
const input = document.querySelector('input[type="email"]');
```

**Selecting descendants**

```javascript
const button = document.querySelector(".container button");
```

**Selecting direct children**

```javascript
const item = document.querySelector(".list > li");
```

**Selecting pseudo-classes**

```javascript
const firstItem = document.querySelector("li:first-child");

const checkedInput = document.querySelector(
  'input[type="checkbox"]:checked'
);
```

**Combining selectors**

```javascript
const element = document.querySelector(
  "div.container > p.description"
);
```

Important characteristics:

* Returns only the first matching element.
* Returns `null` if no match exists.
* Accepts valid CSS selector strings.
* Uses the document tree to find matching elements.

# 🗁 querySelectorAll()

The `querySelectorAll()` method selects all elements matching a CSS selector.

Syntax:

```javascript
document.querySelectorAll(selectors);
```

Example:

```html
<p class="description">First paragraph</p>
<p class="description">Second paragraph</p>
<p class="description">Third paragraph</p>
```

```javascript
const paragraphs = document.querySelectorAll(".description");

console.log(paragraphs);
console.log(paragraphs.length);
```

It returns a static `NodeList`.

**Selecting different elements**

```javascript
const elements = document.querySelectorAll("h1, h2, p");

console.log(elements);
```

This selects all matching headings and paragraphs in document order.

**Selecting nested elements**

```javascript
const items = document.querySelectorAll(".container .item");
```

**Selecting elements by attribute**

```javascript
const inputs = document.querySelectorAll(
  'input[type="text"]'
);
```

**Selecting elements using pseudo-classes**

```javascript
const firstItems = document.querySelectorAll("li:first-child");
```

**Iterating over a NodeList**

```javascript
const paragraphs = document.querySelectorAll("p");

paragraphs.forEach((paragraph) => {
  console.log(paragraph.textContent);
});
```

You can also use `for...of`:

```javascript
for (const paragraph of paragraphs) {
  console.log(paragraph.textContent);
}
```

**Converting a NodeList into an array**

```javascript
const paragraphs = Array.from(
  document.querySelectorAll("p")
);

const filtered = paragraphs.filter((paragraph) => {
  return paragraph.textContent.length > 10;
});
```

# 🗁 HTMLCollection vs NodeList

`getElementsByClassName()` and `getElementsByTagName()` return an `HTMLCollection`.

`querySelectorAll()` returns a `NodeList`.

An important difference is how these collections respond to DOM changes.

| Feature | HTMLCollection | NodeList from querySelectorAll() |
| --- | --- | --- |
| Contains | Elements only | Matching nodes, normally elements |
| Live or static | Live | Static |
| Indexed access | Yes | Yes |
| `length` | Yes | Yes |
| `item()` | Yes | Yes |
| `forEach()` | Not directly available | Available |
| `for...of` | Supported | Supported |

**Understanding live collections**

A live collection automatically reflects changes in the DOM.

```html
<div class="item">First</div>
<div class="item">Second</div>
```

```javascript
const items = document.getElementsByClassName("item");

console.log(items.length); // 2

const newItem = document.createElement("div");
newItem.className = "item";

document.body.appendChild(newItem);

console.log(items.length); // 3
```

The collection updates automatically.

**Understanding static collections**

A static collection represents the elements that matched when the selection was performed.

```html
<div class="item">First</div>
<div class="item">Second</div>
```

```javascript
const items = document.querySelectorAll(".item");

console.log(items.length); // 2

const newItem = document.createElement("div");
newItem.className = "item";

document.body.appendChild(newItem);

console.log(items.length); // 2
```

The original `NodeList` does not automatically include the newly inserted element.

To include new elements, run the selection again:

```javascript
const updatedItems = document.querySelectorAll(".item");

console.log(updatedItems.length); // 3
```

# 🗁 Selecting Elements Within Another Element

Selection methods are also available on individual elements.

This allows you to search within a particular section of the DOM instead of searching the entire document.

HTML:

```html
<div class="container">
  <p class="description">First container paragraph</p>
</div>

<div class="container">
  <p class="description">Second container paragraph</p>
</div>
```

JavaScript:

```javascript
const container = document.querySelector(".container");

const paragraph = container.querySelector(".description");

console.log(paragraph.textContent);
```

You can also select multiple descendants:

```javascript
const paragraphs = container.querySelectorAll("p");

console.log(paragraphs.length);
```

The search is scoped to the selected element's descendants.

**Important distinction:** `getElementById()` is a method of `Document`, not `Element`. For an element-scoped ID selector, use `querySelector()`.

```javascript
const container = document.querySelector(".container");

const heading = container.querySelector("#title");
```

# 🗁 Selecting Elements Using CSS Selectors

The selector methods support many CSS selector patterns.

**Basic selectors**

```javascript
document.querySelector("p");
document.querySelector("#title");
document.querySelector(".container");
document.querySelector("*");
```

**Grouping selectors**

```javascript
document.querySelectorAll("h1, h2, h3");
```

**Descendant selectors**

```javascript
document.querySelectorAll(".container p");
```

**Child selectors**

```javascript
document.querySelectorAll(".container > p");
```

**Attribute selectors**

```javascript
document.querySelectorAll("[data-role]");

document.querySelectorAll('[data-role="admin"]');

document.querySelectorAll('input[type="email"]');
```

**Pseudo-class selectors**

```javascript
document.querySelectorAll("li:first-child");

document.querySelectorAll("li:last-child");

document.querySelectorAll("li:nth-child(2)");

document.querySelectorAll("input:checked");
```

**Pseudo-element limitation**

`querySelector()` and `querySelectorAll()` select actual DOM elements. They cannot return CSS pseudo-elements such as `::before` and `::after` because those are not ordinary DOM nodes.

Use `getComputedStyle()` when you need to inspect pseudo-element styles.

```javascript
const element = document.querySelector(".card");

const styles = getComputedStyle(element, "::before");

console.log(styles.content);
```

# 🗁 Handling Missing Elements

Selection methods can return `null` when no matching element exists.

Always account for this possibility when an element is not guaranteed to exist.

```javascript
const heading = document.querySelector("#heading");

if (heading) {
  heading.textContent = "Updated Heading";
}
```

You can also use optional chaining when accessing properties:

```javascript
const heading = document.querySelector("#heading");

console.log(heading?.textContent);
```

Optional chaining prevents an error when the selected element is `null` or `undefined`.

However, it does not replace proper handling when an element is required for application behavior.

# 🗁 Escaping Special Characters in Selectors

Some IDs and class names contain characters that have special meanings in CSS selectors.

Consider:

```html
<div id="user:profile">Profile</div>
```

This selector may not work as expected:

```javascript
document.querySelector("#user:profile");
```

The colon has a special meaning in CSS selector syntax.

Use `CSS.escape()` to escape dynamic identifiers:

```javascript
const id = "user:profile";

const element = document.querySelector(
  `#${CSS.escape(id)}`
);

console.log(element);
```

For `getElementById()`, escaping is unnecessary because the method accepts the raw ID:

```javascript
const element = document.getElementById("user:profile");
```

When building selectors from dynamic values, escaping helps avoid invalid selectors and unintended matching.

# 🗁 Selection Methods Comparison

| Method | Selection criteria | Return value | Collection behavior |
| --- | --- | --- | --- |
| `getElementById()` | ID | Element or `null` | Single result |
| `getElementsByClassName()` | Class name | HTMLCollection | Live |
| `getElementsByTagName()` | Tag name | HTMLCollection | Live |
| `querySelector()` | CSS selector | Element or `null` | Single result |
| `querySelectorAll()` | CSS selector | NodeList | Static |

# 🗁 Practical Example: Interactive Product List

HTML:

```html
<div class="product-container">
  <h1 id="page-title">Products</h1>

  <div class="product-list">
    <article class="product" data-price="100">
      <h2 class="product-name">Keyboard</h2>
      <p class="price">$100</p>
    </article>

    <article class="product" data-price="50">
      <h2 class="product-name">Mouse</h2>
      <p class="price">$50</p>
    </article>

    <article class="product" data-price="200">
      <h2 class="product-name">Monitor</h2>
      <p class="price">$200</p>
    </article>
  </div>

  <p>Total products: <span id="total">0</span></p>
</div>
```

JavaScript:

```javascript
const pageTitle = document.getElementById("page-title");

const products = document.querySelectorAll(".product");

const productNames = document.querySelectorAll(".product-name");

const prices = document.querySelectorAll(".price");

const total = document.querySelector("#total");

pageTitle.textContent = "Available Products";

total.textContent = products.length;

products.forEach((product, index) => {
  const name = productNames[index].textContent;
  const price = product.dataset.price;

  console.log(`${name}: $${price}`);
});

prices.forEach((price) => {
  price.style.color = "green";
});
```

This example demonstrates:

* Selecting elements by ID.
* Selecting elements by class.
* Selecting multiple elements.
* Accessing element attributes through `dataset`.
* Iterating over a `NodeList`.
* Modifying element content and styles.

# 🗁 Best Practices

* Use `getElementById()` when selecting a single element by ID.
* Use `querySelector()` for flexible single-element selection.
* Use `querySelectorAll()` when selecting multiple elements with CSS selectors.
* Use element-scoped selection to avoid searching the entire document unnecessarily.
* Check for `null` before accessing elements that may not exist.
* Understand the difference between live and static collections.
* Convert collections to arrays when array-specific methods are required.
* Use `CSS.escape()` when constructing selectors from dynamic identifiers.
* Avoid repeatedly querying the same element when a reusable reference is appropriate.
* Prefer clear, stable selectors over selectors that depend on fragile document structure.

# 🗁 Common Mistakes

* Passing `#` to `getElementById()`.
* Assuming `querySelector()` returns every matching element.
* Assuming `querySelectorAll()` returns a live collection.
* Treating `HTMLCollection` and `NodeList` as interchangeable.
* Accessing properties of `null` without checking.
* Using an invalid CSS selector string.
* Forgetting that class names passed to `getElementsByClassName()` are separated by spaces.
* Expecting element-scoped selectors to search outside the selected element.
* Attempting to select `::before` or `::after` as ordinary DOM elements.

# 🗁 Summary

JavaScript provides multiple methods for selecting DOM elements.

Use `getElementById()` for IDs, `getElementsByClassName()` for classes, and `getElementsByTagName()` for tag names. Use `querySelector()` and `querySelectorAll()` when CSS selector flexibility is needed.

Understanding their return values, collection behavior, and selector syntax is essential for reliable DOM manipulation.

# 🗁 Further Reading

* [MDN — Document.querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
* [MDN — Document.querySelectorAll()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll)
* [MDN — Document.getElementById()](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)
* [MDN — Document.getElementsByClassName()](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementsByClassName)
* [MDN — HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)
* [MDN — NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList)
* [MDN — CSS.escape()](https://developer.mozilla.org/en-US/docs/Web/API/CSS/escape_static)
