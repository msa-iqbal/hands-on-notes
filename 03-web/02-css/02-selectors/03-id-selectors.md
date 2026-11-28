# CSS ID Selectors

CSS ID selectors target an HTML element using its `id` attribute.

An ID selector is commonly used to apply styles to a specific element within a document. Unlike class selectors, which are designed for reuse, an ID is intended to uniquely identify one element within an HTML document.

ID selectors are also useful for fragment navigation, JavaScript element selection, and identifying specific sections of a webpage.

# 🗁 Basic Syntax

An ID selector begins with a hash symbol (`#`), followed by the ID name.

```css
#id-name {
  property: value;
}
```

Example:

```css
#header {
  background-color: navy;
  color: white;
  padding: 20px;
}
```

HTML:

```html
<header id="header">
  <h1>My Website</h1>
</header>
```

The `#header` selector targets the element whose `id` attribute is `header`.

# 🗁 Assigning IDs to HTML Elements

The `id` attribute can be assigned to HTML elements to identify individual elements.

```html
<header id="site-header">
  Website Header
</header>

<main id="main-content">
  Main Content
</main>

<footer id="site-footer">
  Website Footer
</footer>
```

CSS:

```css
#site-header {
  background-color: #222;
  color: white;
}

#main-content {
  min-height: 500px;
}

#site-footer {
  background-color: #eee;
  padding: 20px;
}
```

Each selector targets the element with the corresponding ID.

# 🗁 ID Uniqueness

An ID is intended to be unique within an HTML document.

Recommended:

```html
<header id="site-header">
  Header
</header>

<main id="main-content">
  Main Content
</main>

<footer id="site-footer">
  Footer
</footer>
```

Avoid:

```html
<div id="card">First Card</div>

<div id="card">Second Card</div>

<div id="card">Third Card</div>
```

Using the same ID on multiple elements violates the uniqueness requirement of HTML.

Browsers may still render such documents, but APIs and selectors that expect a unique ID can behave unexpectedly.

Use classes when multiple elements need the same styling or behavior.

# 🗁 IDs Are Case-Sensitive

HTML ID values are case-sensitive when matched by CSS selectors.

Example:

```html
<div id="mainContent">
  Main Content
</div>
```

CSS:

```css
#mainContent {
  color: blue;
}
```

The selector `#maincontent` does not match the ID `mainContent`.

For consistency, use predictable lowercase naming conventions.

# 🗁 IDs with Element Selectors

An ID selector can be combined with an element selector.

```css
header#site-header {
  background-color: navy;
}

main#main-content {
  padding: 20px;
}

footer#site-footer {
  background-color: #eee;
}
```

This targets elements that match both the specified element name and ID.

However, adding an element name is often unnecessary when the ID is already unique.

For example:

```css
#site-header {
  background-color: navy;
}
```

is usually sufficient.

# 🗁 IDs with Class Selectors

An ID selector can be combined with a class selector without whitespace.

```css
#profile-card.featured {
  border: 2px solid royalblue;
}
```

This targets an element that has both the `profile-card` ID and the `featured` class.

HTML:

```html
<div id="profile-card" class="featured">
  User Profile
</div>
```

The selector does not match an element with only one of these attributes.

# 🗁 Descendant ID Selectors

An ID selector can be combined with descendant selectors to target nested elements.

```css
#main-content .title {
  color: navy;
}
```

HTML:

```html
<main id="main-content">
  <h1 class="title">Page Title</h1>
  <p>Page description.</p>
</main>
```

The selector targets elements with the `title` class that are descendants of the element with the `main-content` ID.

Another example:

```css
#sidebar a {
  color: gray;
  text-decoration: none;
}
```

This targets links inside the element identified by `sidebar`.

# 🗁 ID Selectors with Pseudo-Classes

ID selectors can be combined with pseudo-classes to target elements in specific states.

```css
#submit-button:hover {
  background-color: darkblue;
}

#search-input:focus {
  border-color: royalblue;
}

#terms-checkbox:checked {
  accent-color: green;
}
```

These selectors allow state-based styling without requiring JavaScript.

# 🗁 ID Selectors with Pseudo-Elements

ID selectors can also be combined with pseudo-elements.

```css
#page-title::after {
  content: "";
  display: block;
  width: 80px;
  height: 3px;
  background-color: royalblue;
}
```

HTML:

```html
<h1 id="page-title">About Us</h1>
```

The pseudo-element adds a decorative line after the heading's content.

# 🗁 ID Selectors and Specificity

ID selectors have higher specificity than class selectors and type selectors.

An ID selector contributes to the ID component of specificity.

Its specificity is:

```text
1-0-0
```

Examples:

| Selector | Specificity |
| --- | --- |
| `#header` | `1-0-0` |
| `#header.active` | `1-1-0` |
| `#header .title` | `1-1-0` |
| `header#header` | `1-0-1` |
| `#header:hover` | `1-1-0` |
| `#header::before` | `1-0-1` |

Combinators do not contribute to specificity.

Example:

```css
.title {
  color: green;
}

#page-title {
  color: red;
}
```

HTML:

```html
<h1 id="page-title" class="title">Welcome</h1>
```

The heading becomes red because the ID selector has greater specificity.

Even if the class selector appears later in the stylesheet, the ID selector still wins under these conditions.

# 🗁 IDs and CSS Specificity Problems

Excessive use of ID selectors can make stylesheets difficult to maintain.

Example:

```css
#app #header #navigation .link {
  color: blue;
}
```

This selector has high specificity and may be difficult to override with simpler selectors.

A more maintainable approach is often:

```css
.navigation-link {
  color: blue;
}
```

Using classes for reusable styling provides more flexibility when components need variations or overrides.

# 🗁 ID Selectors vs Class Selectors

Both selectors identify HTML elements, but they serve different purposes.

| Feature | ID Selector | Class Selector |
| --- | --- | --- |
| CSS syntax | `#name` | `.name` |
| HTML attribute | `id` | `class` |
| Intended uniqueness | Unique per document | Reusable |
| Multiple values | One ID value per element | Multiple classes per element |
| Specificity | `1-0-0` | `0-1-0` |
| Common use | Unique element identification | Reusable styling |

Example:

```html
<header id="site-header" class="header">
  <h1 class="header__title">My Website</h1>
</header>
```

CSS:

```css
#site-header {
  padding: 20px;
}

.header {
  background-color: #f5f5f5;
}

.header__title {
  color: navy;
}
```

A practical convention is to use IDs when unique identification is necessary and classes for most CSS styling.

# 🗁 IDs and HTML Fragment Navigation

IDs are commonly used to create links that navigate to specific sections of the same page.

HTML:

```html
<nav>
  <a href="#about">About</a>
  <a href="#services">Services</a>
  <a href="#contact">Contact</a>
</nav>

<section id="about">
  <h2>About Us</h2>
  <p>About section content.</p>
</section>

<section id="services">
  <h2>Our Services</h2>
  <p>Services section content.</p>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p>Contact section content.</p>
</section>
```

When a user clicks a link, the browser navigates to the element whose ID matches the URL fragment.

CSS can provide smooth scrolling:

```css
html {
  scroll-behavior: smooth;
}
```

For fixed headers, scroll positioning can be adjusted:

```css
section {
  scroll-margin-top: 80px;
}
```

# 🗁 IDs and JavaScript

JavaScript provides several ways to access elements by ID.

**Using `getElementById()`:**

```javascript
const header = document.getElementById("site-header");

console.log(header);
```

This method returns the first matching element with the specified ID, or `null` if no matching element exists.

**Using `querySelector()`:**

```javascript
const header = document.querySelector("#site-header");

console.log(header);
```

The `querySelector()` method accepts CSS selector syntax.

**Modifying an element:**

```javascript
const message = document.getElementById("message");

if (message) {
  message.textContent = "Welcome to our website!";
}
```

**Changing a class using an ID:**

```javascript
const button = document.getElementById("submit-button");

if (button) {
  button.classList.add("active");
}
```

IDs provide a convenient way to retrieve specific elements for DOM manipulation.

# 🗁 IDs and Form Labels

IDs are important for associating form labels with their corresponding input elements.

HTML:

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
>
```

The `for` attribute of the label references the input's ID.

When users click the label, the browser focuses the associated input.

The ID also provides a stable target for CSS and JavaScript.

# 🗁 IDs in Accessibility

IDs can connect interface elements to accessibility-related attributes.

Example:

```html
<label for="password">Password</label>

<input
  type="password"
  id="password"
  aria-describedby="password-help"
>

<p id="password-help">
  Use at least 12 characters.
</p>
```

The `aria-describedby` attribute references the ID of an element containing additional descriptive information.

This relationship helps assistive technologies associate the description with the input.

# 🗁 IDs with Special Characters

CSS ID selectors can contain escaped characters, but simple naming conventions make selectors easier to write and maintain.

Example:

```html
<div id="user:profile">
  User Profile
</div>
```

The colon has special meaning in CSS selector syntax, so it must be escaped when used literally.

```css
#user\:profile {
  color: blue;
}
```

Alternatively, use `CSS.escape()` when dynamically constructing selectors from arbitrary ID values.

```javascript
const id = "user:profile";

const element = document.querySelector(`#${CSS.escape(id)}`);
```

A simpler ID such as `user-profile` avoids this complexity.

# 🗁 Common ID Selector Mistakes

| Mistake | Incorrect | Correct |
| --- | --- | --- |
| Missing hash symbol | `header {}` when targeting an ID | `#header {}` |
| Duplicate IDs | Multiple elements using `id="card"` | Use a shared class |
| Case mismatch | `#maincontent` for `id="mainContent"` | `#mainContent` |
| Excessive specificity | Deeply nested ID selectors | Prefer simpler class selectors |
| Using an ID for reusable styling | Assigning the same ID to many buttons | Use a shared class |
| Invalid selector characters | `#user:profile` | `#user\:profile` |

# 🗁 Best Practices

* Use unique IDs within each HTML document.
* Prefer classes for reusable CSS styling.
* Use meaningful and descriptive ID names.
* Keep ID names simple and predictable.
* Avoid unnecessary ID selectors in complex stylesheets.
* Use IDs for fragment navigation and form-label associations.
* Use IDs when a unique element reference is needed in JavaScript.
* Avoid building deeply nested selectors with multiple IDs.
* Use `CSS.escape()` when dynamically constructing selectors from arbitrary ID values.

# 🗁 Key Takeaways

* ID selectors target elements using the HTML `id` attribute.
* An ID selector begins with a hash symbol (`#`).
* An ID is intended to be unique within an HTML document.
* ID selectors have a specificity of `1-0-0`.
* IDs can be combined with classes, pseudo-classes, and pseudo-elements.
* IDs support fragment navigation and form-label associations.
* JavaScript can access elements using `getElementById()` and `querySelector()`.
* Classes are generally preferable for reusable CSS styling.
* Using too many ID selectors can create specificity and maintenance problems.
