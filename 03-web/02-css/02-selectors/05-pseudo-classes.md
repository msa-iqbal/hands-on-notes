# CSS Pseudo-Classes

CSS pseudo-classes select HTML elements based on their state, position, user interaction, or relationship with other elements.

Unlike regular selectors, which target elements using names, classes, IDs, or attributes, pseudo-classes allow developers to style elements dynamically based on specific conditions.

A pseudo-class is written using a colon (`:`) followed by its name.

Pseudo-classes are commonly used for:

* Hover and focus effects.
* Link states.
* Form validation.
* Checkbox and radio button states.
* Selecting elements based on their position.
* Styling elements based on their relationships with other elements.
* Managing interactive components without JavaScript.

# 🗁 Basic Syntax

```css
selector:pseudo-class {
  property: value;
}
```

Example:

```css
button:hover {
  background-color: royalblue;
  color: white;
}
```

HTML:

```html
<button>Hover Me</button>
```

When the user moves the pointer over the button, the `:hover` pseudo-class becomes active and applies the specified styles.

# 🗁 Pseudo-Classes vs Pseudo-Elements

Pseudo-classes and pseudo-elements are different CSS selector features.

| Feature | Pseudo-Class | Pseudo-Element |
| --- | --- | --- |
| Syntax | `:` | `::` |
| Purpose | Selects an element in a particular state or condition | Targets a specific part of an element or generated content |
| Examples | `:hover`, `:focus`, `:checked` | `::before`, `::after`, `::first-line` |
| Common use | Interactive states and structural selection | Decorative content and styling element parts |

Examples:

```css
button:hover {
  background-color: blue;
}

p::first-line {
  font-weight: bold;
}
```

Pseudo-classes use a single colon, while modern pseudo-element syntax uses a double colon.

# 🗁 Link Pseudo-Classes

Link pseudo-classes target hyperlinks based on their navigation state.

Common link pseudo-classes include:

| Pseudo-Class | Description |
| --- | --- |
| `:link` | Targets unvisited links |
| `:visited` | Targets links the user has visited |
| `:hover` | Targets links while the pointer is over them |
| `:active` | Targets links while they are being activated |

Example:

```css
a:link {
  color: blue;
}

a:visited {
  color: purple;
}

a:hover {
  color: red;
}

a:active {
  color: orange;
}
```

HTML:

```html
<a href="https://example.com">Visit Website</a>
```

The browser applies the relevant style depending on the link's current state.

**Recommended order:**

```css
a:link,
a:visited,
a:hover,
a:active
```

This ordering is commonly remembered as LVHA.

Browsers restrict which CSS properties can be applied through `:visited` to prevent websites from discovering users' browsing history.

# 🗁 Interaction Pseudo-Classes

Interaction pseudo-classes respond to user actions and element states.

**`:hover`**

Selects an element when the pointer is positioned over it.

```css
.button:hover {
  background-color: darkblue;
  color: white;
}
```

**`:active`**

Selects an element while it is being activated, such as during a mouse click or equivalent activation.

```css
.button:active {
  transform: scale(0.98);
}
```

**`:focus`**

Selects an element when it receives focus.

```css
input:focus {
  border-color: royalblue;
  outline: 2px solid lightblue;
}
```

**`:focus-visible`**

Selects an element when the browser determines that focus should be visibly indicated, commonly during keyboard navigation.

```css
button:focus-visible {
  outline: 3px solid orange;
  outline-offset: 3px;
}
```

**`:focus-within`**

Selects an element when it or any of its descendants has focus.

```css
.form-group:focus-within {
  border-color: royalblue;
  background-color: #f5f9ff;
}
```

HTML:

```html
<div class="form-group">
  <label for="email">Email</label>
  <input type="email" id="email">
</div>
```

When the input receives focus, the parent `.form-group` also matches `:focus-within`.

# 🗁 Structural Pseudo-Classes

Structural pseudo-classes select elements according to their position or relationships within the document tree.

They are particularly useful for styling lists, tables, navigation menus, and repeated components.

**`:first-child`**

Selects an element when it is the first child of its parent.

```css
li:first-child {
  color: green;
}
```

**`:last-child`**

Selects an element when it is the last child of its parent.

```css
li:last-child {
  color: red;
}
```

**`:only-child`**

Selects an element when it is the only child of its parent.

```css
p:only-child {
  font-weight: bold;
}
```

**`:first-of-type`**

Selects the first sibling of its element type.

```css
p:first-of-type {
  color: blue;
}
```

**`:last-of-type`**

Selects the last sibling of its element type.

```css
p:last-of-type {
  color: green;
}
```

**`:only-of-type`**

Selects an element when it is the only sibling of its type.

```css
h2:only-of-type {
  color: purple;
}
```

Example HTML:

```html
<div class="article">
  <h2>Article Title</h2>
  <p>First paragraph.</p>
  <p>Second paragraph.</p>
  <p>Third paragraph.</p>
</div>
```

CSS:

```css
.article p:first-of-type {
  color: blue;
}

.article p:last-of-type {
  color: red;
}
```

The first paragraph becomes blue, and the last paragraph becomes red.

# 🗁 nth-child() Pseudo-Class

The `:nth-child()` pseudo-class selects elements based on their position among their parent's children.

Syntax:

```css
selector:nth-child(n) {
  property: value;
}
```

Examples:

**Select the second child:**

```css
li:nth-child(2) {
  color: red;
}
```

**Select every odd child:**

```css
li:nth-child(odd) {
  background-color: #f2f2f2;
}
```

**Select every even child:**

```css
li:nth-child(even) {
  background-color: #e6e6e6;
}
```

**Select every third child:**

```css
li:nth-child(3n) {
  color: blue;
}
```

**Select children starting from the second, then every third:**

```css
li:nth-child(3n + 2) {
  color: green;
}
```

**Select the first three children:**

```css
li:nth-child(-n + 3) {
  font-weight: bold;
}
```

Example HTML:

```html
<ul>
  <li>Item One</li>
  <li>Item Two</li>
  <li>Item Three</li>
  <li>Item Four</li>
  <li>Item Five</li>
  <li>Item Six</li>
</ul>
```

CSS:

```css
li:nth-child(odd) {
  background-color: #f2f2f2;
}
```

Odd-positioned items receive the background color.

# 🗁 nth-last-child() Pseudo-Class

The `:nth-last-child()` pseudo-class selects elements by counting backward from the last child.

Syntax:

```css
selector:nth-last-child(n) {
  property: value;
}
```

Examples:

```css
li:nth-last-child(1) {
  color: red;
}

li:nth-last-child(2) {
  color: blue;
}

li:nth-last-child(3) {
  color: green;
}
```

These selectors target the last, second-to-last, and third-to-last children respectively.

It also supports formulas:

```css
li:nth-last-child(odd) {
  background-color: #eee;
}
```

# 🗁 nth-of-type() Pseudo-Class

The `:nth-of-type()` pseudo-class selects elements based on their position among siblings of the same element type.

Syntax:

```css
selector:nth-of-type(n) {
  property: value;
}
```

Example:

```html
<div>
  <h2>First Heading</h2>
  <p>First Paragraph</p>
  <p>Second Paragraph</p>
  <h2>Second Heading</h2>
  <p>Third Paragraph</p>
</div>
```

CSS:

```css
p:nth-of-type(2) {
  color: red;
}
```

The second paragraph is selected.

Unlike `:nth-child()`, `:nth-of-type()` counts only siblings of the same element type.

# 🗁 nth-last-of-type() Pseudo-Class

The `:nth-last-of-type()` pseudo-class selects elements by counting backward among siblings of the same element type.

Example:

```css
p:nth-last-of-type(1) {
  color: red;
}

p:nth-last-of-type(2) {
  color: blue;
}
```

The first selector targets the last paragraph, while the second targets the second-to-last paragraph.

# 🗁 nth-child() vs nth-of-type()

These pseudo-classes are similar, but they calculate positions differently.

HTML:

```html
<div>
  <h2>Heading</h2>
  <p>First Paragraph</p>
  <p>Second Paragraph</p>
  <p>Third Paragraph</p>
</div>
```

CSS:

```css
p:nth-child(2) {
  color: red;
}

p:nth-of-type(2) {
  color: blue;
}
```

Explanation:

* `p:nth-child(2)` selects a paragraph only if it is the second child of its parent.
* `p:nth-of-type(2)` selects the second paragraph among its siblings of the same type.

The second paragraph matches both selectors in this example? No. The second child is the first paragraph, while the second paragraph is the third child. Therefore, the first paragraph becomes red and the second paragraph becomes blue.

# 🗁 Empty Pseudo-Class

The `:empty` pseudo-class selects elements that have no children.

An element matches `:empty` when it contains no child elements and no text nodes.

Example:

```html
<div class="message"></div>

<div class="message">Hello</div>

<div class="message"><span></span></div>
```

CSS:

```css
.message:empty {
  display: none;
}
```

Only the first `div` matches.

An element containing whitespace text also does not match `:empty`.

# 🗁 Root Pseudo-Class

The `:root` pseudo-class selects the document's root element.

In an HTML document, it matches the `<html>` element.

It is commonly used to define global CSS custom properties.

```css
:root {
  --primary-color: royalblue;
  --secondary-color: #333;
  --spacing: 16px;
}

button {
  background-color: var(--primary-color);
}

.card {
  padding: var(--spacing);
}
```

Using `:root` makes global design values easy to maintain.

# 🗁 Target Pseudo-Class

The `:target` pseudo-class selects an element whose ID matches the current URL fragment.

HTML:

```html
<a href="#features">View Features</a>

<section id="features">
  <h2>Features</h2>
  <p>Our product features.</p>
</section>
```

CSS:

```css
section:target {
  background-color: #fff3cd;
  border: 2px solid orange;
}
```

When the browser navigates to `#features`, the corresponding section matches `:target`.

This is useful for table-of-contents navigation and highlighting linked sections.

# 🗁 Negation Pseudo-Class

The `:not()` pseudo-class selects elements that do not match a specified selector.

Syntax:

```css
selector:not(condition) {
  property: value;
}
```

Example:

```css
button:not(.primary) {
  background-color: gray;
}
```

This selects buttons that do not have the `primary` class.

Another example:

```css
input:not([type="submit"]) {
  border: 1px solid #ccc;
}
```

This selects input elements whose type is not `submit`.

Modern `:not()` accepts a complex selector list, allowing more advanced exclusions.

```css
.card:not(.featured, .disabled) {
  border: 1px solid #ddd;
}
```

This selects cards that have neither the `featured` nor the `disabled` class.

# 🗁 is() Pseudo-Class

The `:is()` pseudo-class groups multiple selectors into one selector list.

It matches an element if it matches at least one selector in the list.

Example:

```css
:is(h1, h2, h3) {
  font-family: Arial, sans-serif;
}
```

This applies the same font family to all three heading levels.

Without `:is()`, the selectors would need to be repeated:

```css
h1,
h2,
h3 {
  font-family: Arial, sans-serif;
}
```

It is especially useful for simplifying complex selector lists.

```css
:is(header, main, footer) a {
  color: royalblue;
}
```

This selects links inside `header`, `main`, or `footer`.

# 🗁 where() Pseudo-Class

The `:where()` pseudo-class works similarly to `:is()`, but it always has zero specificity.

Example:

```css
:where(h1, h2, h3) {
  margin-block: 0;
}
```

This applies the styles to all three heading types without increasing selector specificity.

Compare:

```css
:is(h1, h2, h3) {
  color: navy;
}

:where(h1, h2, h3) {
  margin-block: 0;
}
```

The specificity of `:is()` is determined by the most specific selector in its argument list.

The specificity of `:where()` and all its arguments is always zero.

This makes `:where()` useful for writing low-specificity base styles that are easy to override.

# 🗁 has() Pseudo-Class

The `:has()` pseudo-class selects an element based on whether it contains descendants or relative elements matching a specified selector.

It is commonly described as a parent selector, although it can also evaluate other relative relationships.

Example:

```css
.card:has(img) {
  display: grid;
}
```

This selects cards that contain an image.

Another example:

```css
.form-group:has(input:invalid) {
  border-color: red;
}
```

This selects form groups containing an invalid input.

It can also select an element based on a direct child:

```css
.card:has(> .badge) {
  padding-top: 30px;
}
```

This selects cards that have a direct child with the `badge` class.

`:has()` is powerful for relationship-based styling that previously often required JavaScript.

# 🗁 Form State Pseudo-Classes

Form pseudo-classes target form controls based on their values, validation states, and interaction states.

Common form pseudo-classes include:

| Pseudo-Class | Description |
| --- | --- |
| `:enabled` | Selects enabled form controls |
| `:disabled` | Selects disabled form controls |
| `:checked` | Selects checked checkboxes and radio buttons |
| `:required` | Selects controls with the `required` attribute |
| `:optional` | Selects controls without the `required` attribute |
| `:valid` | Selects elements that satisfy their validation constraints |
| `:invalid` | Selects elements that fail their validation constraints |
| `:in-range` | Selects values within a defined range |
| `:out-of-range` | Selects values outside a defined range |
| `:read-only` | Selects elements that are not user-editable |
| `:read-write` | Selects user-editable elements |
| `:placeholder-shown` | Selects inputs currently displaying placeholder text |
| `:default` | Selects default form controls, such as the initially selected option |
| `:indeterminate` | Selects controls in an indeterminate state |

# 🗁 Enabled and Disabled States

`:enabled` selects enabled form controls.

`:disabled` selects disabled form controls.

```css
input:enabled {
  background-color: white;
}

input:disabled {
  background-color: #eee;
  cursor: not-allowed;
}
```

HTML:

```html
<input type="text">

<input type="text" disabled>
```

The first input is enabled, while the second is disabled.

# 🗁 Checked State

The `:checked` pseudo-class selects checked checkboxes, radio buttons, and selected options.

```css
input:checked {
  accent-color: green;
}
```

HTML:

```html
<label>
  <input type="checkbox" checked>
  Accept Terms
</label>

<label>
  <input type="radio" name="gender" value="male" checked>
  Male
</label>

<label>
  <input type="radio" name="gender" value="female">
  Female
</label>
```

The checked controls match the selector.

# 🗁 Required and Optional States

`:required` selects form controls with the `required` attribute.

`:optional` selects form controls that do not have the `required` attribute.

```css
input:required {
  border-left: 3px solid red;
}

input:optional {
  border-left: 3px solid gray;
}
```

HTML:

```html
<input type="text" required>

<input type="text">
```

The first input is required, while the second is optional.

# 🗁 Valid and Invalid States

`:valid` and `:invalid` select form elements according to their constraint validation state.

```css
input:valid {
  border-color: green;
}

input:invalid {
  border-color: red;
}
```

HTML:

```html
<form>
  <input type="email" required>
  <button type="submit">Submit</button>
</form>
```

The email input is invalid when it is empty because it is required.

When a valid email value is entered, it matches `:valid`.

For better user experience, validation styles can be applied after interaction:

```css
input:user-invalid {
  border-color: red;
}
```

`:user-invalid` targets controls that the browser considers user-invalid after user interaction.

# 🗁 In-Range and Out-of-Range States

These pseudo-classes are useful for numeric and date-related form controls with minimum and maximum constraints.

```css
input:in-range {
  border-color: green;
}

input:out-of-range {
  border-color: red;
}
```

HTML:

```html
<input type="number" min="1" max="100" value="50">

<input type="number" min="1" max="100" value="150">
```

The first input is within the specified range, while the second is outside it.

# 🗁 Read-Only and Read-Write States

`:read-only` selects elements that cannot be edited by the user.

`:read-write` selects elements that are editable.

```css
input:read-only {
  background-color: #eee;
}

input:read-write {
  background-color: white;
}
```

HTML:

```html
<input type="text" value="Editable">

<input type="text" value="Read Only" readonly>
```

These pseudo-classes can also apply to other elements depending on their editing state.

# 🗁 Placeholder-Shown State

The `:placeholder-shown` pseudo-class selects input elements that are currently displaying placeholder text.

```css
input:placeholder-shown {
  background-color: #f5f5f5;
}

input:not(:placeholder-shown) {
  background-color: white;
}
```

HTML:

```html
<input type="text" placeholder="Enter your name">
```

When the input is empty and displaying its placeholder, it matches `:placeholder-shown`.

# 🗁 Default and Indeterminate States

`:default` selects form controls that are in their default state, such as the initially selected radio button or option.

```css
input:default {
  outline: 2px solid green;
}
```

`:indeterminate` selects controls whose state is neither checked nor unchecked in the normal binary sense.

For example, a checkbox can be placed into an indeterminate state through JavaScript.

HTML:

```html
<input type="checkbox" id="select-all">
```

JavaScript:

```javascript
const checkbox = document.getElementById("select-all");

checkbox.indeterminate = true;
```

CSS:

```css
input:indeterminate {
  outline: 2px solid orange;
}
```

This state is useful for interfaces such as hierarchical selection controls.

# 🗁 Language Pseudo-Class

The `:lang()` pseudo-class selects elements based on their language.

```css
:lang(en) {
  font-family: Arial, sans-serif;
}

:lang(fr) {
  font-family: Georgia, serif;
}
```

HTML:

```html
<p lang="en">Hello World</p>

<p lang="fr">Bonjour le monde</p>
```

The language can be inherited from ancestor elements when an element does not specify its own language.

# 🗁 Direction Pseudo-Class

The `:dir()` pseudo-class selects elements based on their text direction.

It accepts `ltr` or `rtl`.

```css
:dir(rtl) {
  text-align: right;
}

:dir(ltr) {
  text-align: left;
}
```

HTML:

```html
<p dir="ltr">Left-to-right content.</p>

<p dir="rtl">Right-to-left content.</p>
```

This is useful for multilingual interfaces that support both left-to-right and right-to-left languages.

# 🗁 Scope Pseudo-Class

The `:scope` pseudo-class represents the reference element used for matching selectors.

In ordinary document-level stylesheet matching, it generally represents the document's root element.

It is especially useful with DOM methods such as `querySelector()` and `querySelectorAll()`.

Example:

```javascript
const container = document.querySelector(".container");

const items = container.querySelectorAll(":scope > .item");
```

This selects only direct children with the `item` class inside the container.

Without `:scope`, a selector such as `.item` would also match deeper descendants.

# 🗁 Custom State Pseudo-Class

The `:state()` pseudo-class can target custom states exposed by custom elements through the Custom State Pseudo-Class mechanism.

Example CSS:

```css
custom-element:state(loading) {
  opacity: 0.5;
}
```

A custom element can expose a state using `ElementInternals`:

```javascript
class CustomElement extends HTMLElement {
  constructor() {
    super();

    this.internals = this.attachInternals();
    this.internals.states.add("loading");
  }
}

customElements.define("custom-element", CustomElement);
```

This provides a way for custom elements to expose internal states to CSS without adding extra classes or attributes.

# 🗁 Pseudo-Class Specificity

Pseudo-classes generally contribute to the class component of specificity.

Their standard specificity is:

```text
0-1-0
```

Examples:

| Selector | Specificity |
| --- | --- |
| `:hover` | `0-1-0` |
| `a:hover` | `0-1-1` |
| `input:focus` | `0-1-1` |
| `li:nth-child(2)` | `0-1-1` |
| `.card:has(img)` | `0-1-0` |
| `:not(.active)` | `0-1-0` |
| `:is(.active, #main)` | `1-0-0` |
| `:where(#main)` | `0-0-0` |

Important specificity rules:

* Most pseudo-classes contribute `0-1-0`.
* The `:is()`, `:not()`, and `:has()` pseudo-classes take the specificity of their most specific argument selector.
* The `:where()` pseudo-class and its arguments contribute zero specificity.
* Combinators do not contribute specificity.

# 🗁 Common Pseudo-Class Mistakes

| Mistake | Explanation | Correct Approach |
| --- | --- | --- |
| Using one colon incorrectly | Pseudo-elements and pseudo-classes use different syntax | Use `:` for pseudo-classes and `::` for pseudo-elements |
| Confusing `:first-child` with `:first-of-type` | They calculate positions differently | Choose based on the required sibling relationship |
| Using `:hover` as the only interaction state | Keyboard users may not receive equivalent feedback | Provide appropriate focus styles |
| Assuming `:valid` only checks whether a field is filled | It checks applicable constraint validation rules | Understand the input's validation constraints |
| Using `:nth-child()` incorrectly | It counts all element siblings | Use `:nth-of-type()` when counting a particular element type |
| Overusing complex selectors | Makes CSS harder to maintain | Prefer simpler and more readable selectors |
| Assuming `:visited` supports every CSS property | Browsers restrict it for privacy | Use supported link-state styling |

# 🗁 Best Practices

* Use pseudo-classes to style element states and structural relationships.
* Provide visible keyboard focus indicators with `:focus-visible`.
* Do not rely exclusively on hover interactions.
* Use `:nth-child()` and `:nth-of-type()` carefully.
* Prefer `:where()` for low-specificity base styles.
* Use `:is()` to simplify repeated selector lists.
* Use `:has()` when styling based on the presence or state of related elements.
* Use form validation pseudo-classes to improve form feedback.
* Keep selectors readable and avoid unnecessary complexity.
* Test interactive states with keyboard navigation and different input methods.

# 🗁 Key Takeaways

* Pseudo-classes select elements based on states, conditions, and structural relationships.
* A pseudo-class begins with a single colon (`:`).
* Link pseudo-classes target visited, unvisited, hovered, and active links.
* Interaction pseudo-classes include `:hover`, `:active`, `:focus`, `:focus-visible`, and `:focus-within`.
* Structural pseudo-classes include `:first-child`, `:last-child`, `:nth-child()`, and `:nth-of-type()`.
* Logical pseudo-classes include `:not()`, `:is()`, `:where()`, and `:has()`.
* Form pseudo-classes target validation and interaction states.
* Most pseudo-classes contribute `0-1-0` specificity, with important exceptions such as `:is()`, `:not()`, `:has()`, and `:where()`.
* Pseudo-classes make CSS more dynamic and reduce the need for JavaScript-based styling logic.
