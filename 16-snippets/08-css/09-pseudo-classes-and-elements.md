# CSS Pseudo-Classes and Pseudo-Elements

CSS pseudo-classes and pseudo-elements allow developers to style elements based on their state, position, relationships, or specific parts of their content without adding unnecessary HTML elements.

They extend the capabilities of CSS selectors and are essential for building interactive, accessible, and maintainable interfaces.

CSS provides two related mechanisms:

* **Pseudo-classes:** Select elements based on their state, position, or relationship with other elements.
* **Pseudo-elements:** Select and style specific parts of an element or create virtual elements that do not exist in the HTML document.

# 🗁 Pseudo-Classes

A pseudo-class is a keyword added to a selector to specify a particular state or condition of an element.

Syntax:

```css
selector:pseudo-class {
    property: value;
}
```

Example:

```css
button:hover {
    background-color: blue;
}
```

The `:hover` pseudo-class applies styles when the pointer is over the button.

Pseudo-classes are identified by a single colon (`:`).

# 🗁 User Action Pseudo-Classes

User action pseudo-classes select elements based on user interaction.

**`:hover`**

Selects an element when the pointer is positioned over it.

```css
button:hover {
    background-color: #2563eb;
    color: white;
}
```

**`:active`**

Selects an element while it is being activated, such as during a mouse click.

```css
button:active {
    transform: scale(0.96);
}
```

**`:focus`**

Selects an element when it receives focus.

```css
input:focus {
    border-color: #2563eb;
    outline: 2px solid #bfdbfe;
}
```

**`:focus-visible`**

Selects an element when the browser determines that a visible focus indicator should be displayed, commonly during keyboard navigation.

```css
button:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

**`:focus-within`**

Selects an element when it or one of its descendants has focus.

```css
.form-group:focus-within {
    border-color: #2563eb;
    background-color: #eff6ff;
}
```

This is useful for highlighting an entire form group when one of its inputs receives focus.

# 🗁 Link Pseudo-Classes

Link pseudo-classes style hyperlinks based on their interaction state.

**`:link`**

Selects links that have not been visited.

```css
a:link {
    color: blue;
}
```

**`:visited`**

Selects links that have been visited.

```css
a:visited {
    color: purple;
}
```

Browsers restrict which properties can be applied to visited links for privacy reasons.

**`:hover`**

Selects a link while the pointer is over it.

```css
a:hover {
    color: red;
    text-decoration: underline;
}
```

**`:active`**

Selects a link while it is being activated.

```css
a:active {
    color: orange;
}
```

A conventional link styling example:

```css
a:link {
    color: #2563eb;
}

a:visited {
    color: #7c3aed;
}

a:hover {
    color: #1d4ed8;
    text-decoration: underline;
}

a:active {
    color: #dc2626;
}
```

# 🗁 Structural Pseudo-Classes

Structural pseudo-classes select elements according to their position or relationship within the document tree.

**`:first-child`**

Selects an element if it is the first child of its parent.

```css
li:first-child {
    font-weight: bold;
}
```

**`:last-child`**

Selects an element if it is the last child of its parent.

```css
li:last-child {
    color: red;
}
```

**`:only-child`**

Selects an element when it is the only child of its parent.

```css
p:only-child {
    color: green;
}
```

**`:first-of-type`**

Selects the first sibling of a particular element type.

```css
p:first-of-type {
    font-weight: bold;
}
```

**`:last-of-type`**

Selects the last sibling of a particular element type.

```css
p:last-of-type {
    color: red;
}
```

**`:only-of-type`**

Selects an element when it is the only sibling of its type.

```css
img:only-of-type {
    display: block;
}
```

**`:nth-child()`**

Selects elements based on their position among all siblings.

```css
li:nth-child(2) {
    color: blue;
}
```

Select every second child:

```css
li:nth-child(2n) {
    background-color: #f1f5f9;
}
```

Select every odd child:

```css
li:nth-child(odd) {
    background-color: #e2e8f0;
}
```

Select every even child:

```css
li:nth-child(even) {
    background-color: #f8fafc;
}
```

Select every third child:

```css
li:nth-child(3n) {
    color: red;
}
```

Select the first three children:

```css
li:nth-child(-n + 3) {
    font-weight: bold;
}
```

**`:nth-last-child()`**

Counts children from the end.

```css
li:nth-last-child(2) {
    color: red;
}
```

**`:nth-of-type()`**

Selects elements based on their position among siblings of the same element type.

```css
p:nth-of-type(2) {
    color: blue;
}
```

**`:nth-last-of-type()`**

Counts matching element types from the end.

```css
p:nth-last-of-type(2) {
    color: red;
}
```

# 🗁 Understanding `nth-child()` and `nth-of-type()`

These selectors are similar but use different counting rules.

Consider this HTML:

```html
<div class="container">
    <h2>Heading</h2>
    <p>First paragraph</p>
    <p>Second paragraph</p>
    <p>Third paragraph</p>
</div>
```

Using `:nth-child(2)`:

```css
p:nth-child(2) {
    color: red;
}
```

The second child is the first paragraph, so it is selected.

Using `:nth-of-type(2)`:

```css
p:nth-of-type(2) {
    color: blue;
}
```

The second paragraph is selected because the browser counts only paragraph siblings.

| Selector | Counting behavior |
|---|---|
| `:nth-child(2)` | Selects the second child regardless of element type |
| `:nth-of-type(2)` | Selects the second element of its type |
| `:nth-last-child(2)` | Selects the second child counting backward |
| `:nth-last-of-type(2)` | Selects the second matching element type counting backward |

# 🗁 Functional Pseudo-Classes

Functional pseudo-classes accept arguments or selectors.

**`:not()`**

Selects elements that do not match a specified selector.

```css
button:not(.primary) {
    background-color: gray;
}
```

Multiple simple selectors can be passed:

```css
input:not([type="checkbox"], [type="radio"]) {
    padding: 10px;
}
```

**`:is()`**

Groups multiple selectors into one selector.

```css
:is(h1, h2, h3) {
    font-family: Arial, sans-serif;
}
```

This is equivalent to:

```css
h1,
h2,
h3 {
    font-family: Arial, sans-serif;
}
```

The main advantage of `:is()` is reducing selector repetition.

It also uses the specificity of its most specific argument.

**`:where()`**

Works similarly to `:is()`, but always contributes zero specificity.

```css
:where(h1, h2, h3) {
    margin-bottom: 1rem;
}
```

This is useful for writing default styles that are easy to override.

**`:has()`**

Selects an element based on whether it contains or is related to elements matching a specified selector.

```css
.card:has(img) {
    border: 1px solid #ddd;
}
```

Select a form group containing an invalid input:

```css
.form-group:has(input:invalid) {
    border-color: red;
}
```

Select a parent containing a checked checkbox:

```css
.card:has(input:checked) {
    background-color: #eff6ff;
}
```

`:has()` is commonly described as a relational pseudo-class because it allows selection based on relationships with other elements.

**`:empty`**

Selects elements that have no children.

```css
div:empty {
    display: none;
}
```

An element containing whitespace text is not considered empty.

**`:root`**

Selects the document's root element. In HTML, this is normally the `html` element.

```css
:root {
    --primary-color: #2563eb;
    --text-color: #1e293b;
}
```

It is commonly used to define global CSS custom properties.

# 🗁 Form State Pseudo-Classes

Form pseudo-classes select inputs and controls according to their current state.

**`:enabled`**

Selects enabled form controls.

```css
input:enabled {
    background-color: white;
}
```

**`:disabled`**

Selects disabled form controls.

```css
input:disabled {
    background-color: #e5e7eb;
    cursor: not-allowed;
}
```

**`:checked`**

Selects checked checkboxes, radio buttons, and selected options.

```css
input:checked {
    accent-color: #2563eb;
}
```

Style a label based on its checked checkbox:

```html
<label class="option">
    <input type="checkbox">
    Accept terms and conditions
</label>
```

```css
.option:has(input:checked) {
    color: green;
    font-weight: bold;
}
```

**`:indeterminate`**

Selects controls whose state is indeterminate.

```css
input:indeterminate {
    outline: 2px solid orange;
}
```

A checkbox can be placed into an indeterminate state using JavaScript:

```javascript
const checkbox = document.querySelector("#select-all");

checkbox.indeterminate = true;
```

**`:required`**

Selects required form controls.

```css
input:required {
    border-left: 3px solid red;
}
```

**`:optional`**

Selects form controls that are not required.

```css
input:optional {
    border-left: 3px solid gray;
}
```

**`:valid`**

Selects controls whose current values satisfy their validation constraints.

```css
input:valid {
    border-color: green;
}
```

**`:invalid`**

Selects controls whose current values fail their validation constraints.

```css
input:invalid {
    border-color: red;
}
```

**`:in-range`**

Selects inputs whose values are within the specified range.

```css
input[type="number"]:in-range {
    border-color: green;
}
```

**`:out-of-range`**

Selects inputs whose values are outside the specified range.

```css
input[type="number"]:out-of-range {
    border-color: red;
}
```

**`:placeholder-shown`**

Selects an input or textarea while its placeholder text is being displayed.

```css
input:placeholder-shown {
    background-color: #f8fafc;
}
```

**`:read-only`**

Selects elements that cannot be edited by the user.

```css
input:read-only {
    background-color: #f1f5f9;
}
```

**`:read-write`**

Selects elements that can be edited by the user.

```css
input:read-write {
    background-color: white;
}
```

**`:default`**

Selects the default option or control in certain form-control groups.

```css
input:default {
    accent-color: blue;
}
```

For example, it can match a radio button that is checked by default through its HTML attributes.

**`:user-valid` and `:user-invalid`**

These pseudo-classes reflect validity after user interaction according to browser validation behavior.

```css
input:user-valid {
    border-color: green;
}

input:user-invalid {
    border-color: red;
}
```

They can help avoid showing validation feedback before the user has interacted with a field.

# 🗁 Language and Direction Pseudo-Classes

**`:lang()`**

Selects elements based on their language.

```css
:lang(en) {
    font-family: Arial, sans-serif;
}

:lang(bn) {
    font-family: "Noto Sans Bengali", sans-serif;
}
```

Example HTML:

```html
<p lang="en">Welcome to CSS.</p>

<p lang="bn">সিএসএস শেখার জন্য স্বাগতম।</p>
```

**`:dir()`**

Selects elements according to their text direction.

```css
:dir(rtl) {
    text-align: right;
}

:dir(ltr) {
    text-align: left;
}
```

This is useful for interfaces supporting both left-to-right and right-to-left languages.

# 🗁 Target and Document State Pseudo-Classes

**`:target`**

Selects the element whose ID matches the URL fragment.

```html
<a href="#about">About</a>

<section id="about">
    About section
</section>
```

```css
section:target {
    background-color: #dbeafe;
    outline: 2px solid #2563eb;
}
```

**`:fullscreen`**

Selects an element currently displayed in fullscreen mode.

```css
.video-container:fullscreen {
    background-color: black;
}
```

**`:modal`**

Selects elements currently in a modal state, such as a dialog opened using `showModal()`.

```css
dialog:modal {
    border: none;
    border-radius: 12px;
}
```

**`:defined`**

Selects elements that have been defined, including registered custom elements.

```css
my-component:defined {
    display: block;
}
```

# 🗁 Media and Resource State Pseudo-Classes

Certain pseudo-classes apply to media and resource-related elements.

**`:playing`**

Selects media elements that are currently playing.

```css
video:playing {
    outline: 2px solid green;
}
```

**`:paused`**

Selects media elements that are paused.

```css
video:paused {
    opacity: 0.8;
}
```

**`:picture-in-picture`**

Selects a video currently displayed in picture-in-picture mode.

```css
video:picture-in-picture {
    border: 2px solid blue;
}
```

**`:buffering` and `:stalled`**

These media-related pseudo-classes can represent buffering or stalled playback states where supported.

```css
video:buffering {
    outline: 2px solid orange;
}
```

```css
video:stalled {
    outline: 2px solid red;
}
```

Browser support and applicability vary for specialized media pseudo-classes.

# 🗁 Pseudo-Elements

A pseudo-element allows developers to style a specific part of an element or create a virtual element.

Syntax:

```css
selector::pseudo-element {
    property: value;
}
```

Pseudo-elements are generally identified by a double colon (`::`).

Example:

```css
p::first-letter {
    font-size: 2rem;
    font-weight: bold;
}
```

The first letter of each matching paragraph receives the specified styles.

# 🗁 `::before`

The `::before` pseudo-element creates a virtual element as the first child of the selected element's contents.

```css
.title::before {
    content: "★ ";
    color: orange;
}
```

Example HTML:

```html
<h2 class="title">Featured Products</h2>
```

The browser visually displays a star before the heading text.

**Decorative icon**

```css
.external-link::before {
    content: "↗";
    margin-right: 6px;
}
```

**Colored indicator**

```css
.status::before {
    content: "";
    display: inline-block;

    width: 8px;
    height: 8px;

    margin-right: 8px;

    background-color: green;
    border-radius: 50%;
}
```

The `content` property is required for generated content to appear.

# 🗁 `::after`

The `::after` pseudo-element creates a virtual element as the last child of the selected element's contents.

```css
.title::after {
    content: " ✓";
    color: green;
}
```

Example:

```html
<h2 class="title">Completed</h2>
```

**Underline effect**

```css
.link {
    position: relative;
    text-decoration: none;
}

.link::after {
    content: "";

    position: absolute;
    left: 0;
    bottom: -4px;

    width: 0;
    height: 2px;

    background-color: blue;

    transition: width 0.3s ease;
}

.link:hover::after {
    width: 100%;
}
```

**Clearfix pattern**

```css
.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

This is a traditional clearfix technique for containing floated children. Modern layouts generally favor Flexbox or Grid instead of floats.

# 🗁 `::first-letter`

The `::first-letter` pseudo-element styles the first typographic letter or punctuation of the first formatted line of a block container.

```css
p::first-letter {
    font-size: 2.5rem;
    font-weight: bold;
    color: #2563eb;
}
```

This is commonly used for decorative drop caps.

# 🗁 `::first-line`

The `::first-line` pseudo-element styles the first formatted line of a block container.

```css
p::first-line {
    font-weight: bold;
    color: #2563eb;
}
```

The actual first line depends on the available width, font size, and layout.

Only certain CSS properties are supported by `::first-line`.

# 🗁 `::selection`

The `::selection` pseudo-element styles the portion of text selected by the user.

```css
::selection {
    background-color: #2563eb;
    color: white;
}
```

It can also target selections within particular elements:

```css
.article::selection {
    background-color: yellow;
    color: black;
}
```

# 🗁 `::placeholder`

The `::placeholder` pseudo-element styles placeholder text in form controls.

```css
input::placeholder {
    color: #94a3b8;
    font-style: italic;
}
```

Example:

```html
<input type="text" placeholder="Enter your name">
```

# 🗁 `::marker`

The `::marker` pseudo-element styles list-item markers, such as bullets and numbering.

```css
li::marker {
    color: #2563eb;
    font-size: 1.2em;
}
```

Change the marker content:

```css
li::marker {
    content: "✓ ";
    color: green;
}
```

This is useful for custom list designs without adding additional HTML elements.

# 🗁 `::backdrop`

The `::backdrop` pseudo-element styles the backdrop behind an element displayed in the top layer, such as a modal dialog or fullscreen element.

```css
dialog::backdrop {
    background-color: rgb(0 0 0 / 60%);
    backdrop-filter: blur(4px);
}
```

Example HTML:

```html
<dialog id="my-dialog">
    <h2>Confirmation</h2>
    <p>Are you sure?</p>
    <button>Close</button>
</dialog>
```

JavaScript:

```javascript
const dialog = document.querySelector("#my-dialog");

dialog.showModal();
```

The backdrop appears behind the modal dialog.

# 🗁 `::file-selector-button`

The `::file-selector-button` pseudo-element styles the button portion of file input controls.

```css
input[type="file"]::file-selector-button {
    padding: 10px 16px;
    border: none;
    border-radius: 6px;

    background-color: #2563eb;
    color: white;

    cursor: pointer;
}
```

Example:

```html
<input type="file">
```

# 🗁 `::placeholder` and `:placeholder-shown`

These selectors serve different purposes.

**`::placeholder`**

Styles the placeholder text itself.

```css
input::placeholder {
    color: gray;
}
```

**`:placeholder-shown`**

Selects the input while its placeholder is visible.

```css
input:placeholder-shown {
    background-color: #f8fafc;
}
```

# 🗁 `::before` and `::after` Positioning

Pseudo-elements can be positioned using normal CSS layout techniques.

```html
<div class="card">
    <h2>Product Card</h2>
    <p>Product description.</p>
</div>
```

```css
.card {
    position: relative;
    padding: 24px;

    border: 1px solid #ddd;
    border-radius: 12px;
}

.card::before {
    content: "";

    position: absolute;
    top: 0;
    left: 0;

    width: 5px;
    height: 100%;

    background-color: #2563eb;
    border-radius: 12px 0 0 12px;
}

.card::after {
    content: "NEW";

    position: absolute;
    top: 12px;
    right: 12px;

    padding: 4px 8px;

    background-color: #dc2626;
    color: white;

    font-size: 0.7rem;
    font-weight: bold;
    border-radius: 4px;
}
```

This creates a decorative border and a badge without adding extra HTML elements.

# 🗁 Pseudo-Class and Pseudo-Element Differences

| Feature | Pseudo-Class | Pseudo-Element |
|---|---|---|
| Purpose | Selects elements based on state or conditions | Selects a specific part or virtual element |
| Syntax | Single colon (`:`) | Double colon (`::`) |
| Selects | Existing elements | Parts of elements or generated content |
| Examples | `:hover`, `:focus`, `:checked` | `::before`, `::after`, `::selection` |
| Common use | Interaction and structural selection | Decorative styling and content presentation |

Example pseudo-class:

```css
button:hover {
    background-color: blue;
}
```

Example pseudo-element:

```css
button::after {
    content: " →";
}
```

# 🗁 CSS Selector Specificity

Pseudo-classes and pseudo-elements contribute differently to selector specificity.

CSS specificity is represented using three main components:

* ID selectors
* Class selectors, attributes, and pseudo-classes
* Type selectors and pseudo-elements

Examples:

```css
button:hover {
    color: red;
}
```

Specificity: `0-1-1`

```css
p::first-letter {
    color: blue;
}
```

Specificity: `0-0-2`

**Functional pseudo-class specificity**

`:is()`, `:not()`, and `:has()` take the specificity of their most specific argument.

```css
:is(.card, #featured) {
    color: red;
}
```

The selector receives the specificity of `#featured`.

`:where()` always has zero specificity.

```css
:where(.card, #featured) {
    margin: 1rem;
}
```

The selector contributes zero specificity from the `:where()` function and its arguments.

# 🗁 Practical Example: Interactive Navigation Menu

HTML:

```html
<nav class="navigation">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>
```

CSS:

```css
.navigation {
    display: flex;
    gap: 20px;

    padding: 16px;
    background-color: #f1f5f9;
}

.navigation a {
    position: relative;

    color: #334155;
    text-decoration: none;

    transition: color 0.3s ease;
}

.navigation a:hover {
    color: #2563eb;
}

.navigation a:focus-visible {
    outline: 2px solid #2563eb;
    outline-offset: 4px;
}

.navigation a::after {
    content: "";

    position: absolute;
    left: 0;
    bottom: -5px;

    width: 0;
    height: 2px;

    background-color: #2563eb;

    transition: width 0.3s ease;
}

.navigation a:hover::after,
.navigation a:focus-visible::after {
    width: 100%;
}
```

This example combines:

* `:hover` for pointer interaction.
* `:focus-visible` for keyboard focus.
* `::after` for a decorative underline.
* `transition` for smooth visual feedback.

# 🗁 Practical Example: Form Validation Styling

HTML:

```html
<form class="registration-form">
    <label>
        Name
        <input type="text" required minlength="3">
    </label>

    <label>
        Email
        <input type="email" required>
    </label>

    <label>
        Password
        <input type="password" required minlength="8">
    </label>

    <button type="submit">Register</button>
</form>
```

CSS:

```css
.registration-form {
    display: grid;
    gap: 16px;

    max-width: 400px;
}

.registration-form label {
    display: grid;
    gap: 6px;
}

.registration-form input {
    padding: 10px;

    border: 1px solid #cbd5e1;
    border-radius: 6px;
}

.registration-form input:focus {
    outline: 2px solid #bfdbfe;
    border-color: #2563eb;
}

.registration-form input:user-invalid {
    border-color: #dc2626;
}

.registration-form input:user-valid {
    border-color: #16a34a;
}

.registration-form button:hover {
    background-color: #1d4ed8;
}
```

This demonstrates how pseudo-classes can reflect input validation and interaction states.

# 🗁 Practical Example: Responsive Card List

HTML:

```html
<div class="cards">
    <article class="card">
        <h3>Card One</h3>
        <p>First card description.</p>
    </article>

    <article class="card">
        <h3>Card Two</h3>
        <p>Second card description.</p>
    </article>

    <article class="card">
        <h3>Card Three</h3>
        <p>Third card description.</p>
    </article>

    <article class="card">
        <h3>Card Four</h3>
        <p>Fourth card description.</p>
    </article>
</div>
```

CSS:

```css
.cards {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
}

.card {
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
}

.card:nth-child(odd) {
    background-color: #eff6ff;
}

.card:nth-child(even) {
    background-color: #f8fafc;
}

.card:hover {
    border-color: #2563eb;
}

.card:has(h3) {
    position: relative;
}

.card:has(p:empty) {
    display: none;
}
```

This example demonstrates structural selection, interaction states, and relational selection.

# 🗁 Common Mistakes

* Confusing `:first-child` with `:first-of-type`.
* Using a single colon for modern pseudo-element syntax when double-colon syntax is appropriate.
* Forgetting the `content` property when creating `::before` and `::after`.
* Assuming pseudo-elements are actual HTML elements.
* Using `:hover` as the only interaction state.
* Ignoring keyboard focus styles.
* Overusing `:nth-child()` without considering the actual document structure.
* Using `:has()` without checking browser support requirements.
* Assuming `:visited` allows arbitrary styling.
* Confusing `::placeholder` with `:placeholder-shown`.
* Using generated content for essential information that should exist in the document.
* Writing selectors that are unnecessarily complex and difficult to maintain.
* Ignoring specificity when combining functional pseudo-classes.

# 🗁 Best Practices

* Use pseudo-classes to represent interaction and element states.
* Use structural pseudo-classes to reduce unnecessary classes in HTML.
* Prefer `:focus-visible` for keyboard-oriented focus indicators.
* Use `:focus-within` when a parent should respond to descendant focus.
* Use `:is()` to simplify selector groups.
* Use `:where()` when writing low-specificity defaults.
* Use `:has()` when parent selection based on descendants improves clarity.
* Use pseudo-elements for decorative content and visual enhancements.
* Keep essential content in HTML rather than relying on generated content.
* Maintain accessible keyboard interaction.
* Test selectors against the actual document structure.
* Avoid overly complicated selectors.
* Check compatibility before using newer pseudo-classes and pseudo-elements.

# 🗁 Key Takeaways

* Pseudo-classes select elements based on state, structure, or relationships.
* Pseudo-elements style specific parts of elements or create virtual elements.
* Pseudo-classes use single-colon syntax.
* Pseudo-elements use double-colon syntax.
* `:hover`, `:focus`, and `:active` support interaction styling.
* `:first-child`, `:last-child`, and `:nth-child()` provide structural selection.
* `:is()`, `:not()`, `:where()`, and `:has()` support advanced selection.
* Form pseudo-classes represent validation and control states.
* `::before` and `::after` generate virtual content.
* `::first-letter` and `::first-line` style parts of text.
* `::selection` styles selected text.
* `::marker` styles list markers.
* Specificity determines how competing CSS declarations are resolved.
* Accessible interaction states should be included in every well-designed interface.

# 🗁 Further Learning

* [MDN — Pseudo-Classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
* [MDN — Pseudo-Elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
* [MDN — CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
* [MDN — `:has()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
* [MDN — `:is()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:is)
* [MDN — `:where()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:where)
* [MDN — `:nth-child()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)
* [MDN — `::before`](https://developer.mozilla.org/en-US/docs/Web/CSS/::before)
* [MDN — `::after`](https://developer.mozilla.org/en-US/docs/Web/CSS/::after)
* [MDN — CSS Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Specificity)
