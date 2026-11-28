# Introduction to CSS

CSS (Cascading Style Sheets) is a stylesheet language used to describe how HTML elements should be displayed in a browser.

It controls the visual presentation of web pages, including colors, typography, spacing, dimensions, positioning, layouts, transitions, and animations.

HTML provides the structure of a web page, while CSS controls its appearance.

# 🗁 What Is CSS?

CSS stands for **Cascading Style Sheets**.

It allows developers to separate a web page's content and structure from its visual presentation.

Consider this HTML:

```html
<h1>Hello, World!</h1>
<p>Welcome to my website.</p>
```

Without additional CSS, the browser displays these elements using its default styles.

With CSS, we can customize their appearance:

```css
h1 {
  color: royalblue;
  font-size: 36px;
}

p {
  color: #555;
  font-size: 18px;
}
```

The result is a heading with a blue color and larger font size, while the paragraph uses a dark gray color and a smaller font size.

# 🗁 Why Do We Use CSS?

CSS helps developers create attractive, consistent, and user-friendly interfaces.

Its major purposes include:

* **Styling:** Control colors, backgrounds, borders, shadows, and other visual properties.
* **Typography:** Customize font families, sizes, weights, and text spacing.
* **Spacing:** Manage margins, padding, and gaps between elements.
* **Layout:** Arrange elements using Flexbox, Grid, positioning, and normal document flow.
* **Responsive Design:** Adapt layouts to desktops, tablets, and mobile devices.
* **Animation:** Add transitions, transformations, and keyframe animations.
* **Consistency:** Reuse styles across multiple pages and components.
* **Maintainability:** Separate presentation from HTML structure.

# 🗁 HTML, CSS, and JavaScript

These three technologies form the foundation of front-end web development.

| Technology | Responsibility | Example |
| --- | --- | --- |
| HTML | Structure and content | Heading, paragraph, button |
| CSS | Presentation and layout | Colors, spacing, positioning |
| JavaScript | Behavior and interaction | Click events, validation, dynamic content |

Example:

```html
<button id="myButton">Click Me</button>
```

```css
button {
  background-color: royalblue;
  color: white;
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
```

```javascript
const button = document.querySelector("#myButton");

button.addEventListener("click", () => {
  alert("Button clicked!");
});
```

Here:

* HTML creates the button.
* CSS styles the button.
* JavaScript responds when the button is clicked.

# 🗁 How CSS Works

A browser processes HTML and CSS to construct and render the visual representation of a web page.

At a simplified level:

* The browser receives an HTML document.
* The HTML parser creates the DOM (Document Object Model).
* The browser parses CSS and creates the CSSOM (CSS Object Model).
* The browser combines relevant DOM and CSSOM information to construct the render tree.
* Layout determines the size and position of elements.
* Painting and compositing produce the final visible page.

The CSS rendering process is closely connected to the browser's rendering pipeline.

# 🗁 CSS Rule Structure

A CSS rule consists of a selector and a declaration block.

```css
h1 {
  color: blue;
  font-size: 32px;
}
```

Its components are:

* **Selector:** `h1` identifies the HTML elements to style.
* **Declaration Block:** `{ }` contains the CSS declarations.
* **Property:** `color` and `font-size` identify which characteristics to change.
* **Value:** `blue` and `32px` specify the desired settings.
* **Declaration:** A property and its value together form a declaration.

General syntax:

```css
selector {
  property: value;
  property: value;
}
```

# 🗁 Advantages of CSS

* Separates content from presentation.
* Makes websites easier to maintain.
* Allows consistent styling across multiple pages.
* Reduces repeated styling code.
* Supports responsive and adaptive layouts.
* Provides powerful layout and animation capabilities.
* Improves the visual experience across different devices.
* Supports reusable design systems and component-based interfaces.

# 🗁 Types of CSS

CSS can be applied to HTML documents in three common ways:

* **Inline CSS:** Written directly inside an HTML element using the `style` attribute.
* **Internal CSS:** Written inside a `<style>` element in an HTML document.
* **External CSS:** Written in a separate `.css` file and connected to HTML.

Example of inline CSS:

```html
<h1 style="color: blue;">Hello World</h1>
```

Example of internal CSS:

```html
<head>
  <style>
    h1 {
      color: blue;
    }
  </style>
</head>
```

Example of external CSS:

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

External CSS is generally preferred for maintainable projects because it separates styling from HTML and allows stylesheets to be reused.

# 🗁 CSS Versions and Evolution

CSS has evolved continuously to support modern web development.

Important milestones include:

* **CSS1:** Introduced foundational styling features such as colors, fonts, text, and margins.
* **CSS2:** Expanded styling, positioning, media types, and layout capabilities.
* **CSS2.1:** Refined and standardized many CSS2 features.
* **CSS3:** Introduced modular specifications and many modern capabilities, including advanced selectors, animations, transitions, and media queries.
* **Modern CSS:** Continues to evolve through independent modules, including Flexbox, Grid, container queries, custom properties, and logical properties.

Modern CSS is not a single version called CSS4. Its specifications evolve through separate modules maintained by the CSS Working Group.

# 🗁 CSS Specifications and Browser Support

CSS is standardized primarily through specifications developed by the W3C CSS Working Group.

Different browsers may implement new CSS features at different times.

Useful resources:

* [MDN CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [W3C CSS Specifications](https://www.w3.org/Style/CSS/)
* [Can I Use](https://caniuse.com/) — Check browser support for CSS features.

# 🗁 Practical Example

Create a simple HTML page and style it using CSS.

**HTML (`index.html`):**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Introduction to CSS</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main class="container">
    <h1>Welcome to CSS</h1>
    <p>
      CSS makes web pages attractive, responsive, and user-friendly.
    </p>
    <button>Get Started</button>
  </main>
</body>
</html>
```

**CSS (`styles.css`):**

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
  margin: 0;
}

.container {
  max-width: 600px;
  margin: 80px auto;
  padding: 30px;
  background-color: white;
  border-radius: 10px;
  text-align: center;
}

h1 {
  color: royalblue;
}

p {
  color: #555;
  line-height: 1.6;
}

button {
  padding: 12px 24px;
  background-color: royalblue;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: darkblue;
}
```

# 🗁 Key Takeaways

* CSS stands for Cascading Style Sheets.
* CSS controls the presentation of HTML documents.
* CSS separates visual styling from document structure.
* A CSS rule contains a selector and declarations.
* CSS can be applied inline, internally, or externally.
* Browsers parse CSS and use it during the rendering process.
* Modern CSS provides powerful tools for responsive layouts, animations, and reusable design systems.
