# CSS Selectors

CSS selectors identify the HTML elements that CSS rules target. They determine which elements receive specific styles, allowing developers to control appearance without modifying the HTML structure.

Selectors are a fundamental part of CSS because they connect document structure with presentation.

# 🗁 Basic Selector Syntax

A CSS rule consists of a selector and a declaration block.

```css
selector {
    property: value;
}
```

Example:

```css
p {
    color: blue;
    font-size: 16px;
}
```

Here:

* `p` is the selector.
* `color` and `font-size` are CSS properties.
* `blue` and `16px` are property values.
* The declaration block contains the styles applied to matching elements.

The browser evaluates the selector and applies the declarations to every matching element.

# 🗁 Universal Selector

The universal selector (`*`) matches every element in the document.

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

This is commonly used for CSS resets and consistent box-sizing behavior.

The universal selector can also be combined with other selectors.

```css
.container * {
    color: inherit;
}
```

This targets every descendant element inside an element with the `container` class.

# 🗁 Type Selector

A type selector, also called an element selector, matches elements by their HTML tag name.

```css
h1 {
    color: navy;
}

p {
    font-size: 16px;
}

button {
    cursor: pointer;
}
```

Every matching element receives the corresponding styles.

HTML:

```html
<h1>Welcome</h1>

<p>First paragraph.</p>
<p>Second paragraph.</p>

<button>Submit</button>
```

The `h1` selector matches the heading, while the `p` selector matches both paragraphs.

Type selectors are useful when styling all elements of a particular HTML type consistently.

# 🗁 Class Selector

A class selector targets elements that contain a specified class name in their `class` attribute.

The selector begins with a period (`.`).

```css
.card {
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
}
```

HTML:

```html
<div class="card">
    <h2>Product One</h2>
    <p>Product description.</p>
</div>

<div class="card">
    <h2>Product Two</h2>
    <p>Another product description.</p>
</div>
```

Both elements receive the `.card` styles.

**Multiple classes on one element**

An HTML element can have multiple classes separated by spaces.

```html
<button class="button primary large">
    Save
</button>
```

Each class can define a separate responsibility.

```css
.button {
    padding: 10px 16px;
}

.primary {
    background-color: blue;
    color: white;
}

.large {
    font-size: 18px;
}
```

**Combining classes in a selector**

A selector without spaces can target an element that has all specified classes.

```css
.button.primary {
    background-color: blue;
}
```

This matches elements containing both `button` and `primary` classes.

It does not match an element containing only one of them.

# 🗁 ID Selector

An ID selector targets an element using its `id` attribute.

The selector begins with a hash (`#`).

```css
#main-header {
    background-color: #222;
    color: white;
    padding: 20px;
}
```

HTML:

```html
<header id="main-header">
    <h1>My Website</h1>
</header>
```

An ID should uniquely identify an element within an HTML document.

**ID versus class**

| Feature | Class | ID |
|---|---|---|
| CSS syntax | `.name` | `#name` |
| HTML attribute | `class` | `id` |
| Reusability | Can be reused | Intended to be unique |
| Multiple values | Multiple classes allowed | One ID value per element |
| Specificity | Lower | Higher |
| Common usage | Reusable styling | Unique element identification |

Classes are generally preferred for reusable component styling. IDs are useful for unique document elements, fragment navigation, and JavaScript identification.

# 🗁 Attribute Selectors

Attribute selectors target elements based on the presence or value of HTML attributes.

**Attribute exists**

Matches elements containing the specified attribute.

```css
input[required] {
    border: 2px solid red;
}
```

HTML:

```html
<input type="text" required>

<input type="email">
```

Only the input containing the `required` attribute matches.

**Exact attribute value**

The `=` operator matches an exact attribute value.

```css
input[type="email"] {
    border-color: blue;
}
```

**Attribute contains a word**

The `~=` operator matches an attribute value containing a specific whitespace-separated word.

```css
[class~="active"] {
    color: green;
}
```

HTML:

```html
<div class="menu active">Active menu</div>
<div class="menu inactive">Inactive menu</div>
```

**Attribute starts with a value**

The `^=` operator matches values beginning with the specified text.

```css
a[href^="https"] {
    color: green;
}
```

**Attribute ends with a value**

The `$=` operator matches values ending with the specified text.

```css
a[href$=".pdf"] {
    color: red;
}
```

**Attribute contains a substring**

The `*=` operator matches values containing the specified substring.

```css
a[href*="example"] {
    font-weight: bold;
}
```

**Attribute begins with a value followed by a hyphen**

The `|=` operator matches an exact value or a value beginning with that value followed by a hyphen.

```css
[lang|="en"] {
    font-family: Arial, sans-serif;
}
```

This can match `en` and `en-US`.

**Case-insensitive attribute matching**

The `i` flag makes an attribute value comparison case-insensitive.

```css
input[type="EMAIL" i] {
    border-color: blue;
}
```

# 🗁 Pseudo-Classes

Pseudo-classes select elements based on their state, position, or relationship with other elements.

They begin with a single colon (`:`).

**Interactive states**

```css
button:hover {
    background-color: blue;
    color: white;
}

button:active {
    transform: scale(0.98);
}

input:focus {
    outline: 2px solid royalblue;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}
```

Common interaction pseudo-classes:

| Pseudo-class | Purpose |
|---|---|
| `:hover` | Element is being hovered |
| `:active` | Element is being activated |
| `:focus` | Element has keyboard or programmatic focus |
| `:focus-visible` | Focus indicator should be visibly presented |
| `:focus-within` | Element or one of its descendants has focus |
| `:disabled` | Form control is disabled |
| `:enabled` | Form control is enabled |
| `:checked` | Checkbox or radio input is checked |
| `:required` | Form control is required |
| `:optional` | Form control is optional |
| `:valid` | Form control satisfies its validation rules |
| `:invalid` | Form control fails its validation rules |
| `:read-only` | Element is read-only |
| `:read-write` | Element is editable |

**Structural pseudo-classes**

These selectors identify elements based on their position among siblings.

```css
li:first-child {
    font-weight: bold;
}

li:last-child {
    color: red;
}

li:only-child {
    list-style: none;
}
```

Common structural pseudo-classes:

| Pseudo-class | Purpose |
|---|---|
| `:first-child` | First child of its parent |
| `:last-child` | Last child of its parent |
| `:only-child` | Element with no sibling elements |
| `:nth-child(n)` | Element at a specified sibling position |
| `:nth-last-child(n)` | Element counted from the end |
| `:first-of-type` | First sibling of its element type |
| `:last-of-type` | Last sibling of its element type |
| `:only-of-type` | Only sibling of its element type |
| `:nth-of-type(n)` | Element at a specified position among siblings of the same type |
| `:nth-last-of-type(n)` | Element counted from the end among siblings of the same type |
| `:empty` | Element with no children, including text nodes |

**Understanding `:nth-child()`**

The `:nth-child()` pseudo-class supports several expressions.

```css
/* First child */
li:nth-child(1) {
    color: red;
}

/* Every second child */
li:nth-child(2n) {
    background-color: #eee;
}

/* Odd positions */
li:nth-child(odd) {
    color: blue;
}

/* Even positions */
li:nth-child(even) {
    color: green;
}

/* First three children */
li:nth-child(-n + 3) {
    font-weight: bold;
}

/* Starting from the third child */
li:nth-child(n + 3) {
    border-left: 2px solid gray;
}
```

The general formula is:

```text
:nth-child(an + b)
```

Where:

* `a` determines the repeating interval.
* `n` represents a non-negative integer.
* `b` determines the starting offset.

**Logical pseudo-classes**

```css
/* Match elements that satisfy at least one selector */
:is(h1, h2, h3) {
    font-family: Arial, sans-serif;
}

/* Match elements only when every selector matches */
article:not(.featured) {
    opacity: 0.8;
}

/* Match an element containing a specific descendant */
.card:has(img) {
    padding-top: 0;
}
```

Important logical pseudo-classes:

| Pseudo-class | Purpose |
|---|---|
| `:is()` | Matches any selector in its selector list |
| `:where()` | Matches any selector in its list with zero specificity |
| `:not()` | Excludes elements matching the supplied selector |
| `:has()` | Matches elements based on their relative descendants or related elements |

**Link pseudo-classes**

```css
a:link {
    color: blue;
}

a:visited {
    color: purple;
}

a:hover {
    text-decoration: none;
}

a:active {
    color: red;
}
```

These selectors represent different states of hyperlinks.

# 🗁 Pseudo-Elements

Pseudo-elements target a specific part of an element or create generated content.

They generally use a double colon (`::`).

**First line**

```css
p::first-line {
    font-weight: bold;
    color: navy;
}
```

Styles the first formatted line of a paragraph.

**First letter**

```css
p::first-letter {
    font-size: 32px;
    font-weight: bold;
}
```

Styles the first letter of the element's formatted text.

**Before**

```css
.required::before {
    content: "* ";
    color: red;
}
```

Creates generated content before the element's content.

**After**

```css
.external-link::after {
    content: " ↗";
}
```

Creates generated content after the element's content.

**Selection**

```css
::selection {
    background-color: navy;
    color: white;
}
```

Styles text selected by the user.

**Placeholder**

```css
input::placeholder {
    color: gray;
    font-style: italic;
}
```

Styles placeholder text in supported form controls.

**Marker**

```css
li::marker {
    color: red;
    font-size: 18px;
}
```

Styles list-item markers, such as bullets and numbers.

**File selector button**

```css
input[type="file"]::file-selector-button {
    padding: 8px 14px;
    background-color: navy;
    color: white;
    border: none;
    cursor: pointer;
}
```

Styles the button used to select files.

**Backdrop**

```css
dialog::backdrop {
    background-color: rgb(0 0 0 / 60%);
}
```

Styles the backdrop displayed behind a modal dialog or other supported top-layer element.

# 🗁 Combinators

Combinators describe relationships between elements and allow selectors to target elements based on their position in the document tree.

**Descendant combinator**

A space matches elements located anywhere inside another element.

```css
article p {
    color: gray;
}
```

This selects every `p` element that is a descendant of an `article`.

HTML:

```html
<article>
    <p>Direct child paragraph.</p>

    <section>
        <p>Nested paragraph.</p>
    </section>
</article>
```

Both paragraphs match.

**Child combinator**

The greater-than sign (`>`) selects only direct children.

```css
article > p {
    color: blue;
}
```

In the previous HTML example, only the direct child paragraph matches.

**Next-sibling combinator**

The plus sign (`+`) selects the immediately following sibling.

```css
h2 + p {
    margin-top: 0;
}
```

This selects a paragraph immediately following an `h2` with the same parent.

**Subsequent-sibling combinator**

The tilde sign (`~`) selects all following siblings that match the selector.

```css
h2 ~ p {
    color: gray;
}
```

This selects every paragraph that follows the `h2` under the same parent, not just the immediately following paragraph.

**Combinator comparison**

| Combinator | Syntax | Relationship |
|---|---|---|
| Descendant | `A B` | Any descendant |
| Child | `A > B` | Direct child |
| Next sibling | `A + B` | Immediately following sibling |
| Subsequent sibling | `A ~ B` | All following matching siblings |

# 🗁 Selector Lists

A selector list allows multiple selectors to share the same declaration block.

Selectors are separated by commas.

```css
h1,
h2,
h3 {
    font-family: Arial, sans-serif;
    color: navy;
}
```

This applies the same declarations to all matching heading elements.

Without a selector list, the rules would need to be repeated separately.

```css
h1 {
    color: navy;
}

h2 {
    color: navy;
}

h3 {
    color: navy;
}
```

Selector lists improve maintainability and reduce duplicated CSS.

# 🗁 Selector Specificity

Specificity is the algorithm browsers use to determine which competing CSS declaration wins when multiple declarations apply to the same element and origin.

Specificity is commonly represented using four components:

```text
Inline styles | IDs | Classes/Attributes/Pseudo-classes | Types/Pseudo-elements
```

Examples:

| Selector | Specificity |
|---|---|
| `*` | `0-0-0-0` |
| `p` | `0-0-0-1` |
| `.card` | `0-0-1-0` |
| `#header` | `0-1-0-0` |
| `div.card` | `0-0-1-1` |
| `#header .card` | `0-1-1-0` |
| `ul li.active` | `0-0-1-2` |
| `style=""` | `1-0-0-0` |

**Specificity example**

```html
<p id="message" class="notice">
    Hello CSS
</p>
```

```css
p {
    color: blue;
}

.notice {
    color: green;
}

#message {
    color: red;
}
```

The paragraph appears red because the ID selector has higher specificity than the class and type selectors.

**Important specificity rules**

* ID selectors have greater specificity than class selectors.
* Class, attribute, and ordinary pseudo-class selectors contribute to the class component.
* Type and pseudo-element selectors contribute to the type component.
* The universal selector contributes no specificity.
* Combinators contribute no specificity.
* `:is()`, `:not()`, and `:has()` take the specificity of the most specific selector in their argument list.
* `:where()` always contributes zero specificity.
* `!important` is not a specificity value; it changes declaration priority within the cascade.
* Specificity is evaluated only after higher-priority cascade factors have been considered.

**Using `:where()` to reduce specificity**

```css
:where(.card, .panel) p {
    color: gray;
}
```

The `:where()` portion contributes zero specificity, making the rule easier to override.

**Using `:is()`**

```css
:is(#header, .header) p {
    color: navy;
}
```

The specificity of `:is()` is based on its most specific argument, even when a particular matched element corresponds to a less specific argument.

# 🗁 Selector Matching and the DOM Tree

CSS selectors operate on the document tree rather than merely matching visible text.

Consider this HTML:

```html
<div class="container">
    <h2>Products</h2>

    <div class="card featured">
        <h3>Product One</h3>
        <p>Featured product.</p>
    </div>

    <div class="card">
        <h3>Product Two</h3>
        <p>Regular product.</p>
    </div>
</div>
```

The following selectors target different elements:

```css
/* Every element with the card class */
.card {
    padding: 20px;
}

/* Only the featured card */
.card.featured {
    border: 2px solid gold;
}

/* Every paragraph inside a card */
.card p {
    color: gray;
}

/* Only direct children of the container */
.container > .card {
    margin-bottom: 16px;
}

/* The paragraph immediately following an h3 */
h3 + p {
    font-size: 14px;
}

/* Cards containing an h3 */
.card:has(h3) {
    display: block;
}
```

Understanding the DOM hierarchy is essential when building selectors for complex interfaces.

# 🗁 Practical Selector Examples

**Navigation menu**

```html
<nav class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact" class="active">Contact</a>
</nav>
```

```css
.navigation {
    display: flex;
    gap: 20px;
}

.navigation a {
    color: #333;
    text-decoration: none;
}

.navigation a:hover {
    color: blue;
}

.navigation a.active {
    font-weight: bold;
    color: blue;
}
```

**Form validation styling**

```html
<form>
    <input type="email" required placeholder="Email address">
    <input type="password" required placeholder="Password">
    <button type="submit">Login</button>
</form>
```

```css
input:required {
    border-left: 3px solid orange;
}

input:focus {
    outline: 2px solid royalblue;
}

input:invalid {
    border-color: red;
}

input:valid {
    border-color: green;
}

button:disabled {
    opacity: 0.5;
}
```

**Table row styling**

```html
<table>
    <tbody>
        <tr><td>One</td></tr>
        <tr><td>Two</td></tr>
        <tr><td>Three</td></tr>
        <tr><td>Four</td></tr>
    </tbody>
</table>
```

```css
tr:nth-child(odd) {
    background-color: #f5f5f5;
}

tr:hover {
    background-color: #e0eaff;
}
```

**Card with generated content**

```html
<div class="card">
    <h2>Premium Plan</h2>
    <p>Access premium features.</p>
</div>
```

```css
.card {
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
}

.card h2::after {
    content: " NEW";
    color: green;
    font-size: 12px;
}
```

# 🗁 CSS Selector Best Practices

* Prefer reusable class selectors for component styling.
* Use semantic HTML elements where appropriate.
* Avoid unnecessary ID selectors for ordinary styling.
* Keep selector specificity as low and predictable as practical.
* Avoid deeply nested selectors that tightly couple styles to document structure.
* Use attribute selectors when styling elements based on meaningful HTML attributes.
* Use pseudo-classes for interactive and structural states.
* Use pseudo-elements for decorative generated content.
* Use `:where()` when you want complex matching with low specificity.
* Use `:is()` to simplify repeated selector lists.
* Use `:has()` for parent or relational styling when supported by your target browsers.
* Keep accessibility in mind when styling focus states.
* Avoid removing visible keyboard focus indicators without providing an accessible replacement.

# 🗁 Common Selector Mistakes

**Confusing descendant and child combinators**

```css
/* Matches all nested paragraphs */
.container p {
    color: red;
}

/* Matches only direct child paragraphs */
.container > p {
    color: blue;
}
```

These selectors are not interchangeable.

**Confusing class and ID syntax**

```css
/* Class selector */
.card {
    padding: 20px;
}

/* ID selector */
#card {
    padding: 20px;
}
```

The selector must match the corresponding HTML attribute.

**Using a space when combining classes**

```css
/* Matches an element with both classes */
.card.featured {
    border-color: gold;
}

/* Matches a featured descendant inside an element with class card */
.card .featured {
    border-color: gold;
}
```

The first selector matches one element with both classes. The second describes a parent-descendant relationship.

**Assuming `:nth-child()` counts only matching element types**

```css
p:nth-child(2) {
    color: red;
}
```

This selects a paragraph only when it is the second element child of its parent. It does not mean the second paragraph.

Use `p:nth-of-type(2)` when you want the second paragraph among sibling paragraphs.

**Using pseudo-elements with a single colon**

Modern CSS convention uses double colons for pseudo-elements.

```css
p::before {
    content: "Note: ";
}
```

Some legacy pseudo-elements also support the older single-colon syntax, but double-colon notation is preferred.

# 🗁 Browser Developer Tools

Browser developer tools help inspect selector matching and diagnose styling problems.

In Chrome or Chromium-based browsers:

* Open Developer Tools using `F12` or `Ctrl + Shift + I`.
* Select an element using the Elements panel.
* Inspect its matched CSS rules.
* Review computed styles.
* Identify overridden declarations.
* Test selector changes directly in the Styles panel.

Understanding the browser's matched rules is especially useful when debugging specificity and cascade conflicts.

# 🗁 Key Takeaways

* CSS selectors determine which HTML elements receive styles.
* Type selectors target HTML elements by tag name.
* Class selectors provide reusable styling.
* ID selectors target uniquely identified elements.
* Attribute selectors match elements based on their attributes.
* Pseudo-classes select elements based on state, position, or relationships.
* Pseudo-elements style specific parts of elements or generate content.
* Combinators describe relationships between elements.
* Selector lists allow multiple selectors to share declarations.
* Specificity helps resolve competing declarations, but it is only one part of the CSS cascade.
* Maintainable CSS generally uses reusable classes, simple selectors, and predictable specificity.

# 🗁 Further Learning

* [MDN — CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
* [MDN — CSS Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Specificity)
* [MDN — Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
* [MDN — Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
* [W3C — Selectors Level 4](https://www.w3.org/TR/selectors-4/)
