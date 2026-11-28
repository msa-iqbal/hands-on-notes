# CSS Class Selectors

CSS class selectors target HTML elements based on their `class` attribute.

They are one of the most commonly used selector types in modern web development because they allow developers to apply reusable styles to multiple elements without depending on their HTML element names.

Class selectors are particularly useful for component styling, reusable UI patterns, and maintaining consistent designs across an application.

# 🗁 Basic Syntax

A class selector begins with a period (`.`), followed by the class name.

```css
.class-name {
  property: value;
}
```

Example:

```css
.button {
  background-color: royalblue;
  color: white;
  padding: 10px 20px;
  border-radius: 5px;
}
```

HTML:

```html
<button class="button">Click Me</button>
```

The `.button` selector targets the element whose class attribute contains `button`.

# 🗁 Applying Classes to HTML Elements

A class can be assigned to almost any HTML element using the `class` attribute.

```html
<h1 class="title">Welcome</h1>

<p class="description">This is a paragraph.</p>

<button class="button">Submit</button>

<div class="card">Card content</div>
```

CSS:

```css
.title {
  color: navy;
}

.description {
  font-size: 16px;
}

.button {
  background-color: green;
  color: white;
}

.card {
  padding: 20px;
  border: 1px solid #ddd;
}
```

Each class applies its corresponding styles to the matching element.

# 🗁 Reusing Classes

The main advantage of class selectors is reusability.

The same class can be assigned to multiple elements, even when they have different HTML element names.

HTML:

```html
<h1 class="highlight">Important Heading</h1>

<p class="highlight">Important paragraph.</p>

<span class="highlight">Important text.</span>
```

CSS:

```css
.highlight {
  color: red;
  font-weight: bold;
}
```

All three elements receive the same styling.

This reduces duplicated CSS and makes design changes easier.

# 🗁 Multiple Classes on One Element

An HTML element can have multiple classes.

Class names are separated by whitespace in the `class` attribute.

HTML:

```html
<button class="button primary large">
  Save Changes
</button>
```

CSS:

```css
.button {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

.primary {
  background-color: royalblue;
  color: white;
}

.large {
  font-size: 18px;
  padding: 14px 28px;
}
```

The button receives styles from all three classes.

This technique is useful for combining reusable base styles with variations.

# 🗁 Combining Class Selectors

Multiple class selectors can be combined without spaces.

```css
.button.primary {
  background-color: royalblue;
  color: white;
}
```

This selector targets an element that has both `button` and `primary` classes.

HTML:

```html
<button class="button primary">Save</button>

<button class="button secondary">Cancel</button>
```

Only the first button matches `.button.primary`.

**Important distinction:**

```css
.button.primary {
  color: white;
}
```

Targets one element that has both classes.

```css
.button .primary {
  color: white;
}
```

Targets an element with the `primary` class that is a descendant of an element with the `button` class.

Whitespace changes the selector relationship.

# 🗁 Descendant Class Selectors

A class selector can target elements nested inside another class.

```css
.card .title {
  color: navy;
}
```

This targets elements with the `title` class that are descendants of an element with the `card` class.

HTML:

```html
<div class="card">
  <h2 class="title">Card Title</h2>
  <p>Card description.</p>
</div>
```

The heading receives the specified color.

Another example:

```css
.navigation .link {
  text-decoration: none;
}
```

This targets elements with the `link` class inside an element with the `navigation` class.

# 🗁 Child Class Selectors

The child combinator (`>`) targets direct children.

```css
.card > .title {
  color: blue;
}
```

HTML:

```html
<div class="card">
  <h2 class="title">Direct Child</h2>

  <div>
    <h2 class="title">Nested Descendant</h2>
  </div>
</div>
```

Only the direct child heading matches the selector.

The nested heading is not selected because it is not a direct child of `.card`.

# 🗁 Class Selectors with Element Selectors

Class selectors can be combined with element selectors to target specific HTML element types.

```css
p.warning {
  color: red;
}

button.primary {
  background-color: blue;
}

div.container {
  width: 100%;
}
```

HTML:

```html
<p class="warning">Warning message.</p>

<button class="primary">Submit</button>

<div class="container">Content</div>
```

For example, `p.warning` selects paragraph elements with the `warning` class, not every element with that class.

# 🗁 Class Selectors with Pseudo-Classes

Class selectors can be combined with pseudo-classes to target elements in specific states.

```css
.button:hover {
  background-color: darkblue;
}

.input:focus {
  border-color: royalblue;
}

.link:visited {
  color: purple;
}

.checkbox:checked {
  accent-color: green;
}
```

These selectors allow developers to create interactive visual states without JavaScript.

# 🗁 Class Selectors with Pseudo-Elements

Class selectors can also be combined with pseudo-elements.

```css
.required::after {
  content: " *";
  color: red;
}

.card::before {
  content: "";
  display: block;
  height: 4px;
  background-color: royalblue;
}
```

This is useful for adding decorative content and visual indicators.

# 🗁 Class Naming Conventions

Meaningful class names make stylesheets easier to understand and maintain.

**Descriptive naming:**

```css
.product-card {
  padding: 20px;
}

.product-title {
  font-size: 20px;
}

.product-price {
  color: green;
}
```

**Avoid unclear names:**

```css
.a {
  padding: 20px;
}

.box1 {
  font-size: 20px;
}

.red-text {
  color: green;
}
```

The last example also demonstrates a naming mismatch: `red-text` describes a color that the declaration does not apply.

Common naming approaches include:

| Convention | Example | Description |
| --- | --- | --- |
| Descriptive | `product-card` | Describes the component |
| Utility | `text-center` | Describes a single reusable style |
| BEM | `card__title` | Identifies a component element |
| State modifier | `is-active` | Describes a component state |

# 🗁 BEM Class Naming

BEM stands for Block, Element, Modifier.

It is a naming methodology for organizing reusable component styles.

The general structure is:

```text
block__element--modifier
```

Example:

```html
<div class="card">
  <h2 class="card__title">Product Name</h2>
  <p class="card__description">Product description.</p>
  <button class="card__button card__button--primary">
    Buy Now
  </button>
</div>
```

CSS:

```css
.card {
  padding: 20px;
  border: 1px solid #ddd;
}

.card__title {
  font-size: 20px;
}

.card__description {
  color: #666;
}

.card__button {
  padding: 10px 20px;
}

.card__button--primary {
  background-color: royalblue;
  color: white;
}
```

BEM helps prevent naming conflicts and makes component relationships easier to identify.

# 🗁 Class Selectors and Specificity

A class selector contributes one point to the class component of specificity.

Its specificity is:

```text
0-1-0
```

Examples:

| Selector | Specificity |
| --- | --- |
| `.title` | `0-1-0` |
| `.card.active` | `0-2-0` |
| `p.title` | `0-1-1` |
| `.card .title` | `0-2-0` |
| `.card > .title` | `0-2-0` |
| `#app .title` | `1-1-0` |

The child and descendant combinators do not contribute to specificity.

Example:

```css
p {
  color: blue;
}

.message {
  color: green;
}

.card .message {
  color: red;
}
```

HTML:

```html
<div class="card">
  <p class="message">Hello CSS</p>
</div>
```

The paragraph becomes red because `.card .message` has greater specificity than `.message` and `p`.

# 🗁 Class Selectors vs ID Selectors

Class and ID selectors both target elements using HTML attributes, but they serve different purposes.

| Feature | Class Selector | ID Selector |
| --- | --- | --- |
| CSS syntax | `.name` | `#name` |
| HTML attribute | `class` | `id` |
| Reusability | Can be reused | Intended to be unique within a document |
| Multiple values | An element can have multiple classes | An element has one ID value |
| Specificity | `0-1-0` | `1-0-0` |
| Common use | Reusable styling | Unique document elements and fragment targets |

Example:

```html
<header id="site-header" class="header">
  <h1 class="title">My Website</h1>
</header>
```

CSS:

```css
.header {
  background-color: #f5f5f5;
}

.title {
  color: navy;
}

#site-header {
  padding: 20px;
}
```

Use classes for reusable styling in most component-based applications.

# 🗁 Class Selectors and JavaScript

Class names are commonly used to connect CSS styling with JavaScript behavior.

JavaScript provides several methods for working with classes.

**Adding a class:**

```javascript
const element = document.querySelector(".card");

element.classList.add("active");
```

**Removing a class:**

```javascript
element.classList.remove("active");
```

**Toggling a class:**

```javascript
element.classList.toggle("active");
```

**Checking whether a class exists:**

```javascript
if (element.classList.contains("active")) {
  console.log("Element is active");
}
```

**Replacing a class:**

```javascript
element.classList.replace("inactive", "active");
```

These methods are useful for interactive components such as dropdowns, modals, tabs, navigation menus, and accordions.

# 🗁 Practical Example: Reusable Card Components

HTML:

```html
<div class="card">
  <h2 class="card__title">Basic Plan</h2>
  <p class="card__price">$10/month</p>
  <button class="button button--primary">Choose Plan</button>
</div>

<div class="card card--featured">
  <h2 class="card__title">Pro Plan</h2>
  <p class="card__price">$25/month</p>
  <button class="button button--primary">Choose Plan</button>
</div>
```

CSS:

```css
.card {
  padding: 24px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: white;
}

.card--featured {
  border-color: royalblue;
  box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}

.card__title {
  font-size: 22px;
  color: #222;
}

.card__price {
  font-size: 18px;
  font-weight: bold;
}

.button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.button--primary {
  background-color: royalblue;
  color: white;
}
```

Both cards reuse the same component styles, while the featured card adds a modifier class for its unique appearance.

# 🗁 Common Class Selector Mistakes

| Mistake | Incorrect | Correct |
| --- | --- | --- |
| Missing period in CSS | `button {}` when targeting `.button` | `.button {}` |
| Using whitespace between classes | `.button .primary` | `.button.primary` when both classes belong to the same element |
| Invalid class attribute syntax | `class="button, primary"` | `class="button primary"` |
| Using duplicate class names unnecessarily | Creating multiple conflicting `.active` rules | Organizing component-specific state classes |
| Overly generic names | `.box`, `.item`, `.text` everywhere | `.product-card`, `.navigation-item`, `.article-text` |
| Styling every element through one class | Repeating unrelated declarations in `.common` | Creating focused reusable classes |

# 🗁 Best Practices

* Use descriptive and meaningful class names.
* Prefer classes for reusable component styling.
* Use multiple classes to compose reusable styles.
* Follow a consistent naming convention.
* Keep selectors simple and avoid unnecessary nesting.
* Avoid relying on HTML element names when styling reusable components.
* Use modifier classes for component variations.
* Use JavaScript's `classList` API for dynamic class manipulation.
* Avoid excessive specificity that makes styles difficult to override.

# 🗁 Key Takeaways

* Class selectors target elements using the `class` attribute.
* A class selector begins with a period (`.`).
* The same class can be reused across multiple elements.
* An element can have multiple classes.
* Multiple classes can be combined without spaces to target elements containing all those classes.
* Whitespace creates a descendant relationship between selectors.
* Class selectors have a specificity of `0-1-0`.
* BEM is a popular naming methodology for organizing component classes.
* Classes work naturally with JavaScript through the `classList` API.
* Class selectors are fundamental to reusable and maintainable CSS.
