# CSS Element Selectors

CSS element selectors, also called type selectors, target HTML elements based on their element names.

They allow developers to apply styles to every matching HTML element without adding classes or IDs.

Element selectors are useful for defining global styles, establishing typography, and creating consistent default styling across a website.

# 🗁 Basic Syntax

The basic syntax of an element selector is:

```css
element-name {
  property: value;
}
```

* `element-name` identifies the HTML element.
* `property` specifies the CSS property.
* `value` defines the property's value.

Example:

```css
p {
  color: blue;
  font-size: 16px;
}
```

This rule applies to every `<p>` element in the document.

HTML:

```html
<p>This is the first paragraph.</p>
<p>This is the second paragraph.</p>
<p>This is the third paragraph.</p>
```

All three paragraphs receive blue text and a font size of `16px`.

# 🗁 Selecting Common HTML Elements

Element selectors can target almost any HTML element.

**Heading elements:**

```css
h1 {
  font-size: 32px;
  color: navy;
}

h2 {
  font-size: 26px;
  color: darkblue;
}

h3 {
  font-size: 22px;
  color: teal;
}
```

**Paragraph elements:**

```css
p {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: #333;
}
```

**Link elements:**

```css
a {
  color: royalblue;
  text-decoration: none;
}
```

**Button elements:**

```css
button {
  padding: 10px 20px;
  background-color: royalblue;
  color: white;
  border: none;
  border-radius: 5px;
}
```

**Image elements:**

```css
img {
  max-width: 100%;
  height: auto;
}
```

**Input elements:**

```css
input {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
```

# 🗁 Universal Selector vs Element Selector

The universal selector `*` targets all elements, whereas an element selector targets only elements with a specific name.

Example:

```css
/* Targets every element */
* {
  box-sizing: border-box;
}

/* Targets only paragraph elements */
p {
  color: gray;
}
```

Comparison:

| Selector | Targets |
| --- | --- |
| `*` | All elements |
| `p` | All paragraph elements |
| `h1` | All level-one headings |
| `div` | All division elements |
| `button` | All button elements |
| `img` | All image elements |

The universal selector has zero specificity, while an element selector contributes `0-0-1`.

# 🗁 Grouping Element Selectors

Multiple element selectors can share the same declaration block using commas.

This is called selector grouping.

```css
h1,
h2,
h3 {
  font-family: Arial, sans-serif;
  color: #222;
}
```

All three heading elements receive the same styles.

Another example:

```css
header,
main,
footer {
  padding: 20px;
}
```

This is equivalent to writing three separate rules:

```css
header {
  padding: 20px;
}

main {
  padding: 20px;
}

footer {
  padding: 20px;
}
```

Grouping reduces duplication and keeps stylesheets concise.

# 🗁 Combining Element Selectors

Element selectors can be combined with other selectors to target more specific elements.

**Element and class selector:**

```css
p.warning {
  color: red;
}
```

This targets only paragraph elements that have the `warning` class.

HTML:

```html
<p class="warning">Important message.</p>

<div class="warning">This is not targeted.</div>
```

**Element and ID selector:**

```css
h1#page-title {
  color: navy;
}
```

This targets an `<h1>` element with the ID `page-title`.

**Element and attribute selector:**

```css
input[type="email"] {
  border-color: blue;
}
```

This targets input elements whose `type` attribute is `email`.

These combinations allow developers to make element selectors more precise.

# 🗁 Case Sensitivity

In HTML documents, element names are ASCII case-insensitive.

For example, these selectors match the same HTML element:

```css
p {
  color: red;
}
```

```css
P {
  color: red;
}
```

However, lowercase element names are the standard convention and are recommended for readability.

In XML-based documents and other contexts with different naming rules, element-name matching can be case-sensitive.

# 🗁 Element Selectors and Specificity

An element selector contributes one point to the type-selector component of specificity.

Specificity examples:

| Selector | Specificity |
| --- | --- |
| `p` | `0-0-1` |
| `h1` | `0-0-1` |
| `div p` | `0-0-2` |
| `main section p` | `0-0-3` |
| `p.warning` | `0-1-1` |
| `#content p` | `1-0-1` |

Element selectors generally have lower specificity than class and ID selectors.

Example:

```css
p {
  color: blue;
}

.message {
  color: green;
}
```

HTML:

```html
<p class="message">Hello CSS</p>
```

The paragraph becomes green because the class selector has greater specificity.

# 🗁 Practical Example

Consider a simple webpage:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Element Selectors</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <header>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
  </header>

  <main>
    <h2>About Us</h2>
    <p>We build modern web applications.</p>

    <h2>Our Services</h2>
    <p>We provide web development services.</p>

    <a href="/services">Explore Services</a>

    <button>Learn More</button>
  </main>

  <footer>
    <p>Copyright 2026 My Website.</p>
  </footer>

</body>
</html>
```

CSS:

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: #333;
  background-color: #f5f5f5;
}

header,
main,
footer {
  padding: 20px;
}

h1 {
  color: navy;
}

h2 {
  color: royalblue;
}

p {
  line-height: 1.6;
}

a {
  color: blue;
  text-decoration: none;
}

button {
  padding: 10px 20px;
  background-color: royalblue;
  color: white;
  border: none;
  cursor: pointer;
}
```

The element selectors provide consistent styling throughout the page without requiring additional classes for every element.

# 🗁 Advantages

* Simple and easy to understand.
* Useful for global styling.
* Reduces the need for repetitive class names.
* Helps establish consistent typography and default styles.
* Works well with semantic HTML.
* Supports selector grouping and combinations.

# 🗁 Limitations

* Targets every matching element unless combined with other selectors.
* Can unintentionally affect elements in unrelated components.
* Less flexible than class selectors for component-specific styling.
* Large stylesheets may become difficult to maintain if element selectors are used too broadly.

# 🗁 Best Practices

* Use element selectors for global defaults and shared base styles.
* Prefer semantic HTML elements such as `header`, `main`, `nav`, `article`, and `footer`.
* Use classes for component-specific styling.
* Avoid overly broad styling that unintentionally affects unrelated components.
* Group selectors when they genuinely share the same declarations.
* Keep element selectors lowercase for consistency.
* Use browser developer tools to inspect which element selectors are affecting an element.

# 🗁 Key Takeaways

* Element selectors target HTML elements by their names.
* They apply styles to every matching element.
* Their specificity is `0-0-1`.
* Multiple element selectors can be grouped using commas.
* Element selectors can be combined with classes, IDs, and attribute selectors.
* They are useful for global styles and consistent base styling.
* Class selectors are generally more suitable for reusable component-specific styles.
