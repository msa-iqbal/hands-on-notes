# CSS Syntax

CSS syntax defines how style rules are written so that browsers can understand and apply them to HTML elements.

Understanding CSS syntax is essential for writing readable stylesheets, debugging styling issues, and maintaining consistent design systems.

# 🗁 Basic CSS Rule Structure

A CSS rule consists of a selector and a declaration block.

```css
selector {
  property: value;
}
```

The main parts are:

* **Selector:** Identifies the HTML element or elements to style.
* **Declaration block:** Contains one or more CSS declarations enclosed in curly braces.
* **Property:** Specifies which visual characteristic to change.
* **Value:** Defines how that property should be applied.
* **Declaration:** A property-value pair ending with a semicolon.

Example:

```css
p {
  color: blue;
  font-size: 16px;
}
```

Explanation:

* `p` is the selector.
* `{ ... }` is the declaration block.
* `color` and `font-size` are properties.
* `blue` and `16px` are values.
* `color: blue;` and `font-size: 16px;` are declarations.

# 🗁 Selectors

A selector determines which HTML elements receive a set of CSS declarations.

```css
/* Element selector */
p {
  color: #333;
}

/* Class selector */
.card {
  padding: 20px;
}

/* ID selector */
#header {
  background-color: navy;
}

/* Universal selector */
* {
  box-sizing: border-box;
}
```

Selectors can target elements using their names, classes, IDs, attributes, relationships, and states.

Selector types are covered in detail in the CSS Selectors section.

# 🗁 CSS Properties and Values

A CSS property controls a particular aspect of an element's appearance or layout.

A value specifies the setting assigned to that property.

```css
h1 {
  color: darkgreen;
  font-size: 32px;
  font-weight: 700;
  text-align: center;
}
```

Common property categories include:

| Category | Examples |
| --- | --- |
| Color | `color`, `background-color` |
| Typography | `font-size`, `font-family`, `line-height` |
| Spacing | `margin`, `padding` |
| Dimensions | `width`, `height`, `max-width` |
| Layout | `display`, `position`, `grid-template-columns` |
| Borders | `border`, `border-radius` |
| Effects | `box-shadow`, `opacity`, `transform` |

A property accepts only values supported by its definition. For example, `font-size` accepts length values and certain keywords, while `display` accepts values such as `block`, `inline`, `flex`, and `grid`.

# 🗁 CSS Declaration Syntax

Each declaration normally follows this pattern:

```css
property: value;
```

Multiple declarations are written inside the same declaration block.

```css
.button {
  background-color: royalblue;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
```

The semicolon separates declarations.

The final declaration's semicolon is optional in some contexts, but using it consistently is recommended.

# 🗁 CSS Comments

Comments explain code or temporarily disable declarations.

CSS comments begin with `/*` and end with `*/`.

```css
/* Main heading styles */
h1 {
  color: darkblue;
  font-size: 32px;
}

/*
  This is a
  multi-line comment.
*/
p {
  line-height: 1.6;
}
```

Comments can also be used to temporarily disable a declaration:

```css
.card {
  padding: 20px;
  /* margin: 10px; */
  border: 1px solid #ddd;
}
```

CSS comments do not appear as visible content on the rendered webpage.

# 🗁 Whitespace and Formatting

CSS generally ignores unnecessary whitespace, including spaces, tabs, and line breaks between tokens.

These examples are equivalent:

```css
h1 {
  color: red;
  font-size: 30px;
}
```

```css
h1{color:red;font-size:30px;}
```

The first format is recommended because it is easier to read, debug, and maintain.

Recommended formatting practices:

* Put the opening curly brace on the same line as the selector.
* Put each declaration on a separate line.
* Use consistent indentation.
* Add a space after the colon.
* End declarations with semicolons.
* Separate unrelated rule blocks with blank lines.

# 🗁 Multiple Selectors

A single declaration block can be applied to multiple selectors by separating them with commas.

```css
h1,
h2,
h3 {
  font-family: Arial, sans-serif;
  color: #222;
}
```

All three heading elements receive the same declarations.

You can also group class and element selectors:

```css
button,
.button,
input[type="submit"] {
  cursor: pointer;
}
```

A comma means each selector independently matches elements.

# 🗁 Nested Selectors

Modern CSS supports native nesting, allowing related selectors to be written inside a parent rule.

```css
.card {
  padding: 20px;
  border: 1px solid #ddd;

  & h2 {
    color: navy;
  }

  & p {
    color: #555;
  }

  &:hover {
    border-color: royalblue;
  }
}
```

The `&` nesting selector represents the parent selector.

For example:

```css
.card {
  &:hover {
    border-color: royalblue;
  }
}
```

This is equivalent to:

```css
.card:hover {
  border-color: royalblue;
}
```

Nesting improves organization when related styles belong to the same component. Avoid excessive nesting because deeply nested rules can become difficult to understand and maintain.

# 🗁 CSS Values and Units

CSS properties accept different types of values depending on their definitions.

Common value categories include:

* Keywords: `auto`, `none`, `inherit`, `initial`
* Numbers: `0`, `1`, `100`
* Lengths: `10px`, `2rem`, `50vw`
* Percentages: `50%`
* Colors: `red`, `#ffffff`, `rgb(0 0 0)`
* Functions: `calc()`, `min()`, `max()`, `clamp()`
* URLs: `url("image.png")`

Example:

```css
.container {
  width: 80%;
  max-width: 1200px;
  padding: 2rem;
  margin-inline: auto;
  background-color: rgb(245 245 245);
}
```

Length units are commonly divided into:

| Unit | Description |
| --- | --- |
| `px` | CSS pixel |
| `em` | Relative to the element's font size in most length contexts |
| `rem` | Relative to the root element's font size |
| `%` | Relative to a property-specific reference |
| `vw` | 1% of the viewport width |
| `vh` | 1% of the viewport height |
| `dvh` | 1% of the dynamic viewport height |

A unit is generally required for non-zero length values. Zero can usually be written without a unit.

```css
.box {
  margin: 0;
  padding: 16px;
  width: 50%;
}
```

# 🗁 CSS At-Rules

At-rules are CSS instructions that begin with the `@` symbol.

They control stylesheet behavior, define conditions, load external resources, or introduce reusable definitions.

Common at-rules include:

| At-rule | Purpose |
| --- | --- |
| `@import` | Imports another stylesheet |
| `@media` | Applies styles under media conditions |
| `@supports` | Applies styles when a feature is supported |
| `@font-face` | Defines a custom font |
| `@keyframes` | Defines animation stages |
| `@layer` | Defines cascade layers |
| `@container` | Applies styles based on a container's conditions |

Examples:

```css
@media (max-width: 768px) {
  .container {
    padding: 16px;
  }
}
```

```css
@supports (display: grid) {
  .layout {
    display: grid;
  }
}
```

```css
@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
```

At-rules have different syntax depending on their purpose. Some contain declaration blocks, while others end with a semicolon.

# 🗁 CSS Custom Properties

Custom properties allow developers to define reusable values.

They are declared using names beginning with two hyphens (`--`) and accessed through the `var()` function.

```css
:root {
  --primary-color: royalblue;
  --text-color: #222;
  --spacing: 16px;
}

.button {
  background-color: var(--primary-color);
  color: white;
  padding: var(--spacing);
}

p {
  color: var(--text-color);
}
```

Custom properties are particularly useful for design tokens, themes, and maintaining consistent values across a project.

# 🗁 Complete CSS Syntax Example

The following example combines selectors, declarations, comments, custom properties, grouping, and media queries.

```css
/* Reusable design values */
:root {
  --primary-color: #2563eb;
  --text-color: #1f2937;
  --surface-color: #ffffff;
  --spacing: 16px;
}

/* Global styles */
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: var(--text-color);
  background-color: #f3f4f6;
}

/* Shared heading styles */
h1,
h2 {
  color: var(--primary-color);
}

/* Component styles */
.card {
  padding: var(--spacing);
  background-color: var(--surface-color);
  border: 1px solid #ddd;
  border-radius: 8px;
}

.card:hover {
  border-color: var(--primary-color);
}

/* Responsive styles */
@media (max-width: 768px) {
  .card {
    padding: 12px;
  }
}
```

# 🗁 Common Syntax Mistakes

| Mistake | Incorrect | Correct |
| --- | --- | --- |
| Missing colon | `color red;` | `color: red;` |
| Missing semicolon between declarations | `color: red font-size: 20px;` | `color: red; font-size: 20px;` |
| Missing closing brace | `.box { color: red;` | `.box { color: red; }` |
| Invalid property name | `fontcolor: red;` | `color: red;` |
| Invalid property value | `display: powerful;` | `display: flex;` |
| Missing unit | `width: 100;` | `width: 100px;` |
| Incorrect comment syntax | `// comment` | `/* comment */` |

Browsers generally attempt to recover from CSS syntax errors. An invalid declaration is usually ignored, while valid declarations elsewhere in the stylesheet can still be applied.

# 🗁 Best Practices

* Write readable and consistently formatted CSS.
* Use meaningful class names.
* Prefer reusable classes over unnecessary ID selectors for styling.
* Group related selectors when they share declarations.
* Use custom properties for repeated design values.
* Keep selector specificity manageable.
* Avoid excessive nesting.
* Use comments to explain non-obvious decisions rather than every declaration.
* Validate CSS using browser developer tools and CSS linters.
* Follow a consistent naming convention across the project.

# 🗁 Key Takeaways

* A CSS rule consists of a selector and a declaration block.
* A declaration contains a property and a value.
* Curly braces enclose declaration blocks.
* Semicolons separate declarations.
* Comments use `/* ... */`.
* Commas group multiple selectors.
* At-rules begin with `@`.
* Custom properties provide reusable CSS values.
* Consistent formatting improves readability and maintainability.
