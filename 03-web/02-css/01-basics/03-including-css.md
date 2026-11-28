# Including CSS

CSS can be added to an HTML document in several ways. Each method determines where styles are written, how they are loaded, and how easily they can be reused across pages.

The main methods of including CSS are:

* External CSS
* Internal CSS
* Inline CSS
* Imported CSS using `@import`

Choosing the appropriate method helps maintain clean, reusable, and maintainable stylesheets.

# 🗁 External CSS

External CSS is written in a separate `.css` file and connected to an HTML document using the `<link>` element.

This is the recommended approach for most websites and applications because it separates presentation from HTML structure.

**HTML file: `index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>External CSS Example</title>

  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1>Hello, CSS!</h1>
  <p>This page uses an external stylesheet.</p>
</body>
</html>
```

**CSS file: `styles.css`**

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
}

h1 {
  color: royalblue;
}

p {
  font-size: 18px;
}
```

The browser loads `styles.css` and applies its rules to the HTML document.

**Common stylesheet paths:**

```html
<!-- Same directory -->
<link rel="stylesheet" href="styles.css">

<!-- Inside a CSS directory -->
<link rel="stylesheet" href="css/styles.css">

<!-- Parent directory -->
<link rel="stylesheet" href="../styles.css">

<!-- Root-relative path -->
<link rel="stylesheet" href="/assets/css/styles.css">

<!-- Absolute URL -->
<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
>
```

The `href` attribute specifies the stylesheet location.

# 🗁 Internal CSS

Internal CSS is written inside a `<style>` element, usually in the HTML document's `<head>` section.

It is useful when styles are specific to a single HTML page.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Internal CSS Example</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
    }

    h1 {
      color: green;
    }

    p {
      font-size: 18px;
    }
  </style>
</head>
<body>
  <h1>Hello, CSS!</h1>
  <p>This page uses internal CSS.</p>
</body>
</html>
```

The browser processes the CSS inside the `<style>` element as part of the document.

**Advantages:**

* No separate stylesheet file is required.
* Suitable for page-specific styles.
* Useful for small standalone HTML documents.
* Styles are available directly within the document.

**Disadvantages:**

* Styles cannot be reused across multiple HTML pages without duplication.
* HTML files become larger.
* Maintaining styles across multiple pages becomes difficult.

# 🗁 Inline CSS

Inline CSS is written directly inside an HTML element using the `style` attribute.

It applies styles to the specific element containing that attribute.

```html
<h1 style="color: blue; font-size: 32px;">
  Hello, CSS!
</h1>

<p style="color: gray; line-height: 1.6;">
  This paragraph uses inline CSS.
</p>

<button style="background-color: green; color: white; padding: 10px 20px;">
  Click Me
</button>
```

Each inline declaration follows the same CSS property-value syntax.

**Advantages:**

* Quick for testing individual styles.
* Useful when styles must be assigned dynamically by JavaScript.
* Does not require a separate stylesheet or `<style>` element.

**Disadvantages:**

* Difficult to maintain across large applications.
* Reusing styles requires repeating declarations.
* Mixes presentation with HTML structure.
* Inline declarations have high specificity in the cascade, making them harder to override with ordinary stylesheet rules.

Inline CSS should generally be avoided for normal application styling.

# 🗁 CSS Using the `@import` Rule

The `@import` rule allows one stylesheet to include another stylesheet.

It can be written inside an external stylesheet or a `<style>` element.

**Example:**

```css
/* main.css */

@import url("reset.css");
@import url("typography.css");

body {
  font-family: Arial, sans-serif;
}

h1 {
  color: royalblue;
}
```

The imported stylesheets become part of the stylesheet's CSS rules.

You can also import stylesheets conditionally:

```css
@import url("print.css") print;
```

This imports the stylesheet when the document is being rendered for print.

Another example:

```css
@import url("mobile.css") screen and (max-width: 768px);
```

This applies the imported stylesheet under the specified media condition.

**Important rules:**

* `@import` rules must appear before ordinary style rules in a stylesheet, except for permitted statements such as `@charset` and layer-order statements.
* Imported stylesheets can themselves import other stylesheets.
* Excessive imports can make stylesheet loading harder to optimize.
* Imported CSS can introduce additional network dependencies.

For most application stylesheets, using `<link>` elements in HTML is preferable because the browser can discover those resources directly while processing the document.

# 🗁 Comparing CSS Inclusion Methods

| Feature | External CSS | Internal CSS | Inline CSS | `@import` |
| --- | --- | --- | --- | --- |
| Location | Separate `.css` file | HTML `<style>` element | HTML `style` attribute | Inside a stylesheet or `<style>` |
| Reusability | High | Limited | Low | High |
| Maintainability | High | Medium | Low | Medium |
| Separation of concerns | Excellent | Partial | Poor | Excellent |
| Browser caching | Separate file can be cached | Part of HTML document | Part of HTML document | Imported resource can be cached |
| Best use | Website-wide styling | Page-specific styling | Dynamic or exceptional styling | Organizing stylesheet dependencies |

# 🗁 Combining Multiple CSS Methods

A single HTML document can use multiple CSS inclusion methods.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Multiple CSS Methods</title>

  <!-- External CSS -->
  <link rel="stylesheet" href="styles.css">

  <!-- Internal CSS -->
  <style>
    h1 {
      color: green;
    }
  </style>
</head>
<body>
  <h1 style="font-size: 32px;">
    Welcome!
  </h1>

  <p>This page combines multiple CSS methods.</p>
</body>
</html>
```

In this example:

* External CSS provides shared styling.
* Internal CSS defines page-specific styling.
* Inline CSS applies a style directly to the heading.

When multiple CSS rules target the same element and property, the browser resolves conflicts through the CSS cascade. The result depends on factors such as origin, importance, cascade layers, specificity, and source order.

The order in which CSS is included does not, by itself, determine which declaration wins.

# 🗁 Loading External CSS Correctly

External stylesheets are normally placed in the document's `<head>` section.

```html
<head>
  <link rel="stylesheet" href="css/reset.css">
  <link rel="stylesheet" href="css/global.css">
  <link rel="stylesheet" href="css/components.css">
</head>
```

This organization separates different responsibilities:

* `reset.css`: Normalizes browser default styles.
* `global.css`: Defines global styles, typography, and design tokens.
* `components.css`: Contains reusable component styles.

The browser processes linked stylesheets and uses their rules when rendering the document.

**Useful `<link>` attributes:**

| Attribute | Purpose |
| --- | --- |
| `rel` | Defines the relationship between the current document and the linked resource |
| `href` | Specifies the stylesheet URL |
| `media` | Specifies the media conditions for applying the stylesheet |
| `integrity` | Provides a cryptographic hash for Subresource Integrity |
| `crossorigin` | Configures cross-origin request behavior |
| `disabled` | Indicates whether a stylesheet is disabled |

Example:

```html
<link
  rel="stylesheet"
  href="styles.css"
  media="screen"
>
```

For a stylesheet hosted on another domain, Subresource Integrity can be used to verify that the downloaded resource matches an expected hash.

```html
<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
  integrity="sha384-REPLACE_WITH_VALID_HASH"
  crossorigin="anonymous"
>
```

The hash shown here is a placeholder, not a usable integrity value.

# 🗁 Choosing the Right Method

Use external CSS for most production websites and applications.

Use internal CSS when a small standalone page needs a limited amount of page-specific styling.

Use inline CSS sparingly, especially for dynamically generated styles or situations where an element-specific style is genuinely necessary.

Use `@import` when stylesheet composition requires it, but avoid unnecessary import chains that complicate loading and debugging.

For larger projects, organize stylesheets by responsibility or component rather than placing all styles in one large file.

# 🗁 Practical Project Structure

A simple project can organize CSS files like this:

```text
project/
├── index.html
├── about.html
├── contact.html
└── css/
    ├── reset.css
    ├── variables.css
    ├── global.css
    ├── layout.css
    └── components.css
```

The HTML document can load the required stylesheets:

```html
<head>
  <link rel="stylesheet" href="css/reset.css">
  <link rel="stylesheet" href="css/variables.css">
  <link rel="stylesheet" href="css/global.css">
  <link rel="stylesheet" href="css/layout.css">
  <link rel="stylesheet" href="css/components.css">
</head>
```

This structure makes styles easier to locate, reuse, and maintain as the project grows.

# 🗁 Key Takeaways

* External CSS uses a separate `.css` file connected through `<link>`.
* Internal CSS uses the `<style>` element inside an HTML document.
* Inline CSS uses the `style` attribute on an individual HTML element.
* The `@import` rule includes another stylesheet.
* External CSS is generally the preferred approach for maintainable websites.
* Multiple CSS methods can coexist in one document.
* The CSS cascade determines which declaration takes effect when rules conflict.
