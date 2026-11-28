# CSS Specificity

CSS specificity is the algorithm browsers use to determine which selector has higher priority when multiple CSS rules target the same element and declare conflicting values.

It is an important part of the CSS Cascade.

Understanding specificity helps developers resolve styling conflicts, avoid unnecessary `!important` declarations, and write maintainable stylesheets.

# 🗁 Understanding Specificity

Consider the following HTML:

```html
<h1 id="title" class="heading">Hello CSS</h1>
```

CSS:

```css
h1 {
  color: blue;
}

.heading {
  color: green;
}

#title {
  color: red;
}
```

All three selectors target the same heading, but their specificity values differ.

| Selector | Specificity | Color |
| --- | ---: | --- |
| `h1` | `0-0-1` | Blue |
| `.heading` | `0-1-0` | Green |
| `#title` | `1-0-0` | Red |

The heading becomes red because the ID selector has the highest specificity.

# 🗁 Specificity Calculation

Specificity is commonly represented using three components:

```text
A - B - C
```

* **A:** ID selectors.
* **B:** Class selectors, attribute selectors, and pseudo-classes.
* **C:** Type selectors and pseudo-elements.

The browser compares these components from left to right.

A larger value in an earlier component takes priority over any number of values in later components.

For example:

```text
1-0-0 > 0-100-100
```

An ID selector has greater specificity than any combination of class and type selectors.

Specificity is not a simple decimal number. It should be compared component by component.

# 🗁 ID Selectors

Each ID selector contributes one point to the first specificity component.

```css
#header {
  color: red;
}
```

Specificity:

```text
1-0-0
```

Multiple ID selectors increase the first component:

```css
#header #navigation {
  color: blue;
}
```

Specificity:

```text
2-0-0
```

# 🗁 Class Selectors

Each class selector contributes one point to the second component.

```css
.title {
  color: blue;
}
```

Specificity:

```text
0-1-0
```

Multiple classes increase the same component:

```css
.card.featured.active {
  border: 1px solid red;
}
```

Specificity:

```text
0-3-0
```

# 🗁 Attribute Selectors

Attribute selectors contribute to the second component, just like class selectors.

```css
[type="text"] {
  border: 1px solid gray;
}
```

Specificity:

```text
0-1-0
```

Multiple attribute selectors increase the second component:

```css
input[type="text"][required] {
  border-color: red;
}
```

Specificity:

```text
0-2-1
```

The `input` type selector contributes to the third component.

# 🗁 Pseudo-Classes

Most pseudo-classes contribute to the second specificity component.

```css
:hover {
  color: red;
}
```

Specificity:

```text
0-1-0
```

Common pseudo-classes include:

* `:hover`
* `:focus`
* `:active`
* `:checked`
* `:disabled`
* `:first-child`
* `:last-child`
* `:nth-child()`
* `:not()`

Example:

```css
button:hover:focus {
  background-color: blue;
}
```

Specificity:

```text
0-2-1
```

The two pseudo-classes contribute `0-2-0`, and the `button` type selector contributes `0-0-1`.

# 🗁 Type Selectors

Type selectors contribute to the third specificity component.

```css
h1 {
  color: blue;
}
```

Specificity:

```text
0-0-1
```

Multiple type selectors increase the third component:

```css
main section article p {
  color: gray;
}
```

Specificity:

```text
0-0-4
```

# 🗁 Pseudo-Elements

Pseudo-elements contribute to the third specificity component.

```css
p::first-line {
  color: blue;
}
```

Specificity:

```text
0-0-2
```

Here:

* `p` contributes `0-0-1`.
* `::first-line` contributes `0-0-1`.

Common pseudo-elements include:

* `::before`
* `::after`
* `::first-letter`
* `::first-line`
* `::selection`
* `::placeholder`

# 🗁 Universal Selector

The universal selector `*` contributes zero specificity.

```css
* {
  box-sizing: border-box;
}
```

Specificity:

```text
0-0-0
```

This also applies to the universal selector when used with combinators.

```css
* > * {
  margin: 0;
}
```

Specificity:

```text
0-0-0
```

# 🗁 Combinators

Combinators describe relationships between selectors but do not contribute to specificity.

Common combinators include:

* Descendant combinator: whitespace
* Child combinator: `>`
* Adjacent sibling combinator: `+`
* General sibling combinator: `~`
* Column combinator: `||`

Example:

```css
div > p {
  color: blue;
}
```

Specificity:

```text
0-0-2
```

The `div` and `p` type selectors contribute to specificity. The child combinator does not.

Another example:

```css
#app .card > p + span {
  color: red;
}
```

Specificity:

```text
1-1-2
```

# 🗁 The `:where()` Pseudo-Class

The `:where()` pseudo-class and all selectors inside its argument contribute zero specificity.

Example:

```css
:where(#app, .container) p {
  color: blue;
}
```

Specificity:

```text
0-0-1
```

Only the `p` selector contributes specificity.

This makes `:where()` useful for writing low-specificity default styles that are easy to override.

Example:

```css
:where(.card) {
  padding: 20px;
  border: 1px solid #ddd;
}

.card.featured {
  border-color: blue;
}
```

The default `.card` styling has zero specificity because it is inside `:where()`. The second selector can override it easily.

# 🗁 The `:is()`, `:not()`, and `:has()` Pseudo-Classes

The pseudo-classes `:is()`, `:not()`, and `:has()` do not add specificity through their own pseudo-class names.

Instead, their specificity is determined by the most specific selector in their argument list.

**Using `:is()`**

```css
:is(#header, .navigation) p {
  color: blue;
}
```

Specificity:

```text
1-0-1
```

The highest-specificity argument is `#header`, and `p` contributes one type selector.

**Using `:not()`**

```css
p:not(.active) {
  color: red;
}
```

Specificity:

```text
0-1-1
```

The `.active` argument contributes class specificity, and `p` contributes type specificity.

**Using `:has()`**

```css
.card:has(#featured) {
  border-color: red;
}
```

Specificity:

```text
1-1-0
```

The `#featured` argument contributes ID specificity, and `.card` contributes class specificity.

**Important:** The highest-specificity argument determines the contribution even when another argument is the one that matches the element.

# 🗁 The `:nth-child()` and `:nth-of-type()` Pseudo-Classes

These pseudo-classes contribute their own pseudo-class specificity.

Their `of` selector syntax can add additional specificity.

Example:

```css
li:nth-child(2) {
  color: red;
}
```

Specificity:

```text
0-1-1
```

The pseudo-class contributes one class point, and `li` contributes one type point.

With an `of` selector:

```css
li:nth-child(2 of .featured) {
  color: blue;
}
```

Specificity:

```text
0-2-1
```

The calculation includes:

* `li`: `0-0-1`
* `:nth-child()`: `0-1-0`
* `.featured`: `0-1-0`

# 🗁 Inline Styles

Inline styles are written directly in an HTML element's `style` attribute.

```html
<p style="color: red;">Hello CSS</p>
```

Inline styles are not represented using the normal three-component selector specificity calculation.

For normal author declarations, inline styles have higher priority than normal declarations in author stylesheets.

Example:

```html
<p id="message" style="color: red;">
  Hello CSS
</p>
```

```css
#message {
  color: blue;
}
```

The paragraph becomes red because the normal inline declaration takes priority over the normal author stylesheet declaration.

However, an important author declaration can override a normal inline declaration:

```css
#message {
  color: blue !important;
}
```

The paragraph becomes blue.

# 🗁 The `!important` Annotation and Specificity

The `!important` annotation changes cascade priority rather than increasing selector specificity.

Example:

```css
#message {
  color: blue;
}

p {
  color: red !important;
}
```

The paragraph becomes red even though the ID selector is more specific.

This happens because the important declaration has higher cascade priority than the normal declaration.

When two declarations are both important and otherwise compete within the same cascade origin and layer priority, specificity is considered normally.

```css
p {
  color: blue !important;
}

#message {
  color: red !important;
}
```

The ID selector wins because both declarations are important and the ID selector has greater specificity.

# 🗁 Cascade Layers and Specificity

Cascade layers are evaluated before specificity.

For normal declarations, later layers have higher priority than earlier layers.

```css
@layer base, components;

@layer base {
  #message {
    color: blue;
  }
}

@layer components {
  p {
    color: red;
  }
}
```

Even though `#message` is more specific than `p`, the paragraph becomes red because the normal declaration in the later `components` layer has higher layer priority.

Specificity is compared only after the relevant cascade layer priority is resolved.

# 🗁 Specificity Calculation Examples

The following table demonstrates common selector specificity values.

| Selector | Specificity |
| --- | ---: |
| `*` | `0-0-0` |
| `p` | `0-0-1` |
| `div p` | `0-0-2` |
| `.box` | `0-1-0` |
| `.box p` | `0-1-1` |
| `.box.active` | `0-2-0` |
| `[type="text"]` | `0-1-0` |
| `p:hover` | `0-1-1` |
| `p::before` | `0-0-2` |
| `#header` | `1-0-0` |
| `#header p` | `1-0-1` |
| `#header .box p` | `1-1-1` |
| `#app #header .box p` | `2-1-1` |
| `:where(#app) p` | `0-0-1` |
| `:is(#app, .box) p` | `1-0-1` |
| `p:not(.hidden)` | `0-1-1` |
| `div:has(> #featured)` | `1-0-1` |

# 🗁 Practical Specificity Example

Consider the following HTML:

```html
<div id="app">
  <section class="content">
    <p class="message">Understanding specificity</p>
  </section>
</div>
```

CSS:

```css
p {
  color: blue;
}

.message {
  color: green;
}

.content .message {
  color: orange;
}

#app p {
  color: red;
}
```

Specificity comparison:

| Selector | Specificity | Result |
| --- | ---: | --- |
| `p` | `0-0-1` | Lowest |
| `.message` | `0-1-0` | Overridden |
| `.content .message` | `0-2-0` | Overridden |
| `#app p` | `1-0-1` | Highest |

The paragraph becomes red.

# 🗁 Browser Developer Tools

Browser developer tools make specificity conflicts easier to investigate.

In Chrome or other Chromium-based browsers:

* Open Developer Tools.
* Select the Elements panel.
* Inspect the target HTML element.
* Find the Styles panel.
* Review the matching CSS declarations.
* Look for crossed-out declarations.
* Identify the selector and cascade information responsible for the winning value.

The Computed panel shows the final computed property values.

This is useful when styles come from multiple stylesheets, frameworks, component libraries, or dynamically generated CSS.

# 🗁 Common Specificity Mistakes

| Mistake | Correct understanding |
| --- | --- |
| Treating specificity as a decimal number | Compare its components from left to right |
| Assuming more selectors always mean higher priority | Earlier specificity components take precedence |
| Assuming `!important` increases specificity | It changes cascade priority |
| Assuming inline styles cannot be overridden | Important declarations can override normal inline styles |
| Ignoring cascade layers | Layer priority is resolved before specificity |
| Assuming combinators add specificity | Combinators contribute zero specificity |
| Assuming `:where()` adds specificity | Its entire argument contributes zero |
| Assuming `:is()` adds its own specificity | Its highest-specificity argument determines the contribution |

# 🗁 Best Practices

* Prefer class selectors for reusable component styling.
* Keep selector specificity low and predictable.
* Avoid unnecessary ID selectors in stylesheets.
* Use `:where()` when writing easily overridable default styles.
* Avoid deeply nested selectors.
* Organize large stylesheets with cascade layers.
* Avoid using `!important` as a routine solution.
* Inspect computed styles and overridden declarations in browser developer tools.
* Prefer changing the source of a styling conflict instead of continually increasing specificity.

# 🗁 Key Takeaways

* Specificity determines which matching selector has higher priority when relevant cascade criteria are tied.
* ID selectors contribute to the first specificity component.
* Class, attribute, and most pseudo-class selectors contribute to the second component.
* Type selectors and pseudo-elements contribute to the third component.
* Universal selectors and combinators contribute zero specificity.
* `:where()` contributes zero specificity, including its arguments.
* `:is()`, `:not()`, and `:has()` use the highest specificity among their arguments.
* Inline styles have special priority and are not calculated using the normal selector specificity tuple.
* Cascade layers and importance are evaluated before specificity.
* Low-specificity CSS is generally easier to maintain and override.
