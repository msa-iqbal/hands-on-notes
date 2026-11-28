# CSS Media Queries

CSS Media Queries allow developers to apply CSS rules conditionally based on device characteristics and user preferences.

They are one of the fundamental technologies behind Responsive Web Design (RWD).

Media queries make it possible to change layouts, typography, spacing, visibility, and other styles depending on conditions such as viewport width, viewport height, orientation, and color scheme.

# 🗁 Basic Syntax

```css
@media media-type and (media-feature) {
  /* CSS rules */
}
```

Example:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

The container initially displays three columns.

When the viewport width becomes 768 pixels or less, the layout changes to one column.

# 🗁 Media Types

Media types describe the general category of device or output environment.

Common media types include:

| Media Type | Description |
| --- | --- |
| `all` | Applies to all media devices |
| `screen` | Applies to screen-based devices |
| `print` | Applies to printed documents and print previews |

**Screen:**

```css
@media screen {
  body {
    font-size: 16px;
  }
}
```

**Print:**

```css
@media print {
  nav,
  .sidebar,
  .advertisement {
    display: none;
  }
}
```

Print styles are useful for creating cleaner printed versions of web pages.

**All:**

```css
@media all {
  body {
    font-family: Arial, sans-serif;
  }
}
```

If no media type is specified, the query defaults to `all`.

# 🗁 Viewport Width

The `width` media feature checks the width of the viewport.

**Maximum width:**

```css
@media (max-width: 768px) {
  body {
    background-color: lightblue;
  }
}
```

The styles apply when the viewport width is 768 pixels or less.

**Minimum width:**

```css
@media (min-width: 1024px) {
  body {
    background-color: lightgray;
  }
}
```

The styles apply when the viewport width is 1024 pixels or greater.

**Width range:**

```css
@media (width >= 768px) {
  .container {
    max-width: 900px;
  }
}
```

You can also define a range:

```css
@media (768px <= width <= 1024px) {
  .container {
    max-width: 900px;
  }
}
```

Range syntax provides a readable alternative to combining minimum and maximum width conditions.

# 🗁 Viewport Height

The `height` media feature checks the viewport height.

```css
@media (max-height: 600px) {
  .hero {
    min-height: 400px;
  }
}
```

You can also use a minimum height condition.

```css
@media (min-height: 800px) {
  .hero {
    padding-block: 100px;
  }
}
```

This can be useful when designing interfaces for devices with unusual viewport proportions.

# 🗁 Orientation

The `orientation` media feature checks whether the viewport is in portrait or landscape orientation.

**Portrait:**

```css
@media (orientation: portrait) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

**Landscape:**

```css
@media (orientation: landscape) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

Available values:

* `portrait`: The viewport height is greater than or equal to its width.
* `landscape`: The viewport width is greater than its height.

Orientation describes the viewport dimensions, not necessarily the physical orientation of the device.

# 🗁 Combining Multiple Conditions

You can combine multiple media features using logical operators.

**Using AND:**

Both conditions must match.

```css
@media screen and (min-width: 768px) and (max-width: 1200px) {
  .container {
    max-width: 900px;
  }
}
```

**Using OR:**

The comma separates alternative media queries.

```css
@media (max-width: 600px), (orientation: portrait) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

The styles apply when either condition matches.

**Using NOT:**

The `not` operator negates a media query.

```css
@media not screen {
  body {
    color: black;
  }
}
```

**Using NOT with a feature condition:**

```css
@media not (min-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

# 🗁 Common Media Features

Media queries support many features beyond viewport width and height.

| Feature | Purpose |
| --- | --- |
| `width` | Checks viewport width |
| `height` | Checks viewport height |
| `aspect-ratio` | Checks viewport width-to-height ratio |
| `orientation` | Checks portrait or landscape orientation |
| `resolution` | Checks output resolution |
| `hover` | Checks whether the primary input mechanism can hover |
| `pointer` | Checks the accuracy of the primary pointing device |
| `prefers-color-scheme` | Checks the user's preferred color scheme |
| `prefers-reduced-motion` | Checks the user's motion preference |
| `prefers-contrast` | Checks the user's contrast preference |
| `forced-colors` | Checks whether a forced color mode is active |

# 🗁 Aspect Ratio

The `aspect-ratio` media feature checks the ratio between viewport width and height.

```css
@media (aspect-ratio: 16 / 9) {
  .hero {
    min-height: 400px;
  }
}
```

You can also use comparison operators.

```css
@media (min-aspect-ratio: 16 / 9) {
  .container {
    max-width: 1400px;
  }
}
```

This can be useful for interfaces that need to adapt to unusually wide or narrow viewports.

# 🗁 Resolution

The `resolution` media feature checks the output resolution of the device.

```css
@media (min-resolution: 2dppx) {
  .logo {
    background-image: url("logo-high-resolution.png");
  }
}
```

Common resolution units include:

* `dpi`: dots per inch.
* `dpcm`: dots per centimeter.
* `dppx`: dots per CSS pixel.

This feature can be useful when serving high-resolution images or assets.

# 🗁 Hover Capability

The `hover` media feature checks whether the primary input mechanism can conveniently hover over elements.

```css
@media (hover: hover) {
  .button:hover {
    background-color: darkblue;
  }
}
```

Available values:

* `hover`: The primary input mechanism can hover.
* `none`: The primary input mechanism cannot conveniently hover.

For devices with touch and mouse input, the `any-hover` feature can check whether any available input mechanism supports hovering.

```css
@media (any-hover: hover) {
  .card:hover {
    transform: translateY(-5px);
  }
}
```

# 🗁 Pointer Accuracy

The `pointer` media feature checks the accuracy of the primary pointing device.

Available values:

* `none`: No pointing device.
* `coarse`: A less precise pointing device, commonly a touchscreen.
* `fine`: A precise pointing device, commonly a mouse or trackpad.

Example:

```css
@media (pointer: coarse) {
  button {
    min-height: 48px;
    padding-inline: 20px;
  }
}
```

You can use `any-pointer` to check whether any available pointing device matches a particular accuracy.

```css
@media (any-pointer: fine) {
  .interactive-element {
    cursor: pointer;
  }
}
```

# 🗁 Preferred Color Scheme

The `prefers-color-scheme` media feature detects the user's operating system or browser color scheme preference.

**Dark mode:**

```css
@media (prefers-color-scheme: dark) {
  body {
    background-color: #111827;
    color: white;
  }
}
```

**Light mode:**

```css
@media (prefers-color-scheme: light) {
  body {
    background-color: white;
    color: #111827;
  }
}
```

You can also use CSS custom properties to manage themes.

```css
:root {
  color-scheme: light dark;

  --background: white;
  --text: #111827;
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #111827;
    --text: white;
  }
}

body {
  background-color: var(--background);
  color: var(--text);
}
```

# 🗁 Reduced Motion Preference

Some users prefer reduced animations and transitions because of motion sensitivity or accessibility requirements.

The `prefers-reduced-motion` feature detects this preference.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

A more targeted approach is often preferable because some animations communicate important interface information.

```css
.card {
  transition: transform 0.3s ease;
}

@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }
}
```

# 🗁 Preferred Contrast

The `prefers-contrast` feature detects whether the user has requested increased or reduced contrast.

```css
@media (prefers-contrast: more) {
  button {
    border: 2px solid currentColor;
    font-weight: bold;
  }
}
```

Common values include:

* `no-preference`
* `more`
* `less`
* `custom`

Use this feature to improve readability when users request a particular contrast level.

# 🗁 Forced Colors

The `forced-colors` feature detects whether the browser is using a forced color mode, commonly associated with Windows High Contrast Mode.

```css
@media (forced-colors: active) {
  .button {
    border: 2px solid ButtonText;
    color: ButtonText;
    background-color: ButtonFace;
  }
}
```

System color keywords such as `ButtonText`, `ButtonFace`, `Canvas`, and `CanvasText` allow interfaces to work with user-selected system colors.

Avoid unnecessarily disabling forced color adjustments.

# 🗁 Media Queries in HTML

Media queries can also be used directly in HTML elements.

**Using the link element:**

```html
<link
  rel="stylesheet"
  href="mobile.css"
  media="(max-width: 600px)"
>
```

The stylesheet is associated with the media condition.

**Using the picture element:**

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="mobile.jpg"
  >

  <source
    media="(min-width: 601px)"
    srcset="desktop.jpg"
  >

  <img src="desktop.jpg" alt="Landscape">
</picture>
```

The browser selects an appropriate image source based on the matching condition.

# 🗁 Media Queries and Breakpoint Strategy

A breakpoint is a condition at which a responsive layout changes.

Example:

```css
/* Base styles */
.container {
  display: grid;
  grid-template-columns: 1fr;
}

/* Tablet and larger */
@media (min-width: 768px) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop and larger */
@media (min-width: 1024px) {
  .container {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

This example uses a mobile-first strategy.

The base layout applies to smaller screens, while larger-screen layouts progressively enhance it.

The actual breakpoint values should be chosen based on where the content or layout needs to change.

# 🗁 Practical Example

The following example combines several media query features to create a responsive interface.

**HTML:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Media Queries Example</title>

  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header class="header">
    <h1>My Website</h1>
  </header>

  <main class="container">
    <article class="card">Card One</article>
    <article class="card">Card Two</article>
    <article class="card">Card Three</article>
  </main>

</body>
</html>
```

**CSS:**

```css
* {
  box-sizing: border-box;
}

:root {
  --background: #ffffff;
  --surface: #e5e7eb;
  --text: #111827;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: var(--background);
  color: var(--text);
}

.header {
  padding: 20px;
  background-color: #1f2937;
  color: white;
}

.container {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
  padding: 20px;
}

.card {
  min-height: 180px;
  padding: 24px;
  background-color: var(--surface);
  border-radius: 8px;
}

@media (min-width: 600px) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .container {
    grid-template-columns: repeat(3, 1fr);
    max-width: 1200px;
    margin-inline: auto;
  }
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #111827;
    --surface: #374151;
    --text: #ffffff;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation: none !important;
    transition: none !important;
  }
}
```

This example supports responsive column changes, automatic dark mode, and reduced-motion preferences.

# 🗁 Best Practices

* Use media queries to adapt layouts when content requires a change.
* Prefer mobile-first CSS when it suits the project.
* Choose breakpoints based on layout requirements rather than specific device names.
* Combine media features when multiple conditions must be satisfied.
* Use `prefers-color-scheme` to support light and dark preferences.
* Respect `prefers-reduced-motion` for accessible interfaces.
* Use `hover` and `pointer` to adapt interactions to input capabilities.
* Test media queries at intermediate viewport widths.
* Avoid excessive media queries when CSS Grid, Flexbox, and intrinsic sizing can handle the layout naturally.
* Keep media query rules organized and maintainable.

# 🗁 Summary

| Media Feature | Purpose |
| --- | --- |
| `width` | Checks viewport width |
| `height` | Checks viewport height |
| `orientation` | Checks viewport orientation |
| `aspect-ratio` | Checks viewport proportions |
| `resolution` | Checks output resolution |
| `hover` | Checks primary hover capability |
| `pointer` | Checks primary pointer accuracy |
| `prefers-color-scheme` | Detects preferred color scheme |
| `prefers-reduced-motion` | Detects reduced-motion preference |
| `prefers-contrast` | Detects contrast preference |
| `forced-colors` | Detects forced color mode |

CSS Media Queries make responsive interfaces more adaptable by allowing styles to respond to viewport dimensions, input capabilities, and user preferences.
