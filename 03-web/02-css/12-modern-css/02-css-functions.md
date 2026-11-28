# CSS Functions

CSS Functions are built-in functions that perform calculations, manipulate values, generate colors, and provide dynamic behavior in stylesheets.

They allow developers to write flexible CSS without relying on JavaScript for many styling operations.

Common uses include:

* Calculating dimensions.
* Creating responsive layouts.
* Managing colors and transparency.
* Defining fallback values.
* Working with mathematical expressions.
* Transforming and positioning elements.
* Creating gradients.
* Referencing custom properties.

# 🗁 Understanding CSS Function Syntax

CSS functions use a function name followed by parentheses containing arguments.

```css
property: function-name(arguments);
```

Example:

```css
.container {
  width: calc(100% - 40px);
}
```

Here:

* `calc()` is the function.
* `100% - 40px` is the argument.
* The browser evaluates the expression and calculates the resulting width.

# 🗁 Mathematical Functions

CSS provides mathematical functions for calculating dimensions and other numeric values.

Common mathematical functions:

| Function | Purpose |
| --- | --- |
| `calc()` | Performs mathematical calculations |
| `min()` | Returns the smallest value |
| `max()` | Returns the largest value |
| `clamp()` | Constrains a value between minimum and maximum |
| `round()` | Rounds a value according to a specified strategy |
| `mod()` | Returns the remainder using a mathematical modulo operation |
| `rem()` | Returns the remainder using a remainder operation |
| `abs()` | Returns the absolute value |
| `sign()` | Returns the sign of a number |

Example:

```css
.container {
  width: calc(100% - 40px);
  padding: max(16px, 2vw);
  font-size: clamp(16px, 2vw, 24px);
}
```

# 🗁 calc()

The `calc()` function performs mathematical calculations using CSS values.

```css
.container {
  width: calc(100% - 40px);
}
```

Supported arithmetic operators:

* Addition (`+`)
* Subtraction (`-`)
* Multiplication (`*`)
* Division (`/`)

Example:

```css
.box {
  width: calc(100% / 3);
  height: calc(200px + 50px);
  margin-left: calc(20px * 2);
  padding: calc(100px / 4);
}
```

Whitespace around addition and subtraction operators is required.

```css
/* Correct */
width: calc(100% - 20px);

/* Incorrect */
width: calc(100%-20px);
```

# 🗁 min()

The `min()` function returns the smallest value from a list of expressions.

```css
.container {
  width: min(100%, 1200px);
}
```

The container never exceeds `1200px`, while remaining responsive to its available width.

# 🗁 max()

The `max()` function returns the largest value from a list of expressions.

```css
.container {
  padding: max(16px, 3vw);
}
```

The padding never becomes smaller than `16px`.

# 🗁 clamp()

The `clamp()` function constrains a value between a minimum and maximum.

Syntax:

```css
clamp(minimum, preferred, maximum)
```

Example:

```css
.heading {
  font-size: clamp(24px, 5vw, 48px);
}
```

The font size:

* Never becomes smaller than `24px`.
* Scales according to `5vw` when appropriate.
* Never becomes larger than `48px`.

# 🗁 CSS Color Functions

CSS provides several functions for defining and manipulating colors.

| Function | Purpose |
| --- | --- |
| `rgb()` | Defines a color using red, green, and blue |
| `rgba()` | Legacy notation for RGB with alpha |
| `hsl()` | Defines a color using hue, saturation, and lightness |
| `hsla()` | Legacy notation for HSL with alpha |
| `hwb()` | Defines a color using hue, whiteness, and blackness |
| `lab()` | Defines a color in the CIE Lab color space |
| `lch()` | Defines a color using lightness, chroma, and hue |
| `oklab()` | Defines a color in the Oklab color space |
| `oklch()` | Defines a color in the Oklch color space |
| `color()` | Defines colors in a specified color space |
| `color-mix()` | Mixes two colors |
| `light-dark()` | Selects a color based on the active color scheme |
| `device-cmyk()` | Defines a color using CMYK components |

# 🗁 rgb()

The `rgb()` function defines colors using red, green, and blue components.

```css
.element {
  color: rgb(255 0 0);
}
```

Each component represents an amount of red, green, or blue.

An alpha channel can also be included:

```css
.element {
  background-color: rgb(0 0 0 / 50%);
}
```

# 🗁 hsl()

The `hsl()` function defines colors using:

* Hue: The color angle.
* Saturation: The intensity of the color.
* Lightness: How light or dark the color is.

```css
.element {
  color: hsl(220 90% 50%);
}
```

With transparency:

```css
.element {
  background-color: hsl(220 90% 50% / 50%);
}
```

# 🗁 color-mix()

The `color-mix()` function combines two colors in a specified color space.

```css
.element {
  background-color: color-mix(
    in srgb,
    blue 50%,
    white
  );
}
```

This creates a color by mixing blue and white.

It is useful for generating related colors without manually calculating their values.

# 🗁 light-dark()

The `light-dark()` function selects between two colors according to the active color scheme.

```css
:root {
  color-scheme: light dark;
}

.element {
  color: light-dark(#1e293b, #f8fafc);
  background-color: light-dark(#ffffff, #0f172a);
}
```

The first argument represents the light scheme, and the second represents the dark scheme.

# 🗁 Gradient Functions

Gradient functions create smooth transitions between multiple colors.

Common gradient functions:

* `linear-gradient()`
* `radial-gradient()`
* `conic-gradient()`
* `repeating-linear-gradient()`
* `repeating-radial-gradient()`
* `repeating-conic-gradient()`

Example:

```css
.linear {
  background: linear-gradient(to right, blue, purple);
}

.radial {
  background: radial-gradient(circle, white, blue);
}

.conic {
  background: conic-gradient(red, yellow, green, blue, red);
}
```

# 🗁 var()

The `var()` function retrieves the value of a CSS custom property.

```css
:root {
  --primary-color: #2563eb;
  --spacing: 16px;
}

.button {
  background-color: var(--primary-color);
  padding: var(--spacing);
}
```

A fallback value can also be supplied.

```css
.button {
  color: var(--text-color, black);
}
```

# 🗁 url()

The `url()` function references external resources or embedded data.

```css
.hero {
  background-image: url("/images/hero.jpg");
}
```

It can also reference fonts:

```css
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom-font.woff2") format("woff2");
}
```

# 🗁 Image Functions

CSS provides functions for generating or modifying image content.

| Function | Purpose |
| --- | --- |
| `url()` | References an image resource |
| `image()` | Defines image values with fallback options |
| `image-set()` | Selects an image based on resolution or supported formats |
| `cross-fade()` | Blends multiple images |
| `element()` | Uses a rendered element as an image |
| `paint()` | Invokes a CSS Paint API worklet |

Example using `image-set()`:

```css
.hero {
  background-image: image-set(
    url("/images/hero-1x.webp") 1x,
    url("/images/hero-2x.webp") 2x
  );
}
```

The browser can select an appropriate image based on the device's display resolution.

# 🗁 Transform Functions

Transform functions change an element's visual position, size, rotation, or shape.

| Function | Purpose |
| --- | --- |
| `translate()` | Moves an element |
| `translateX()` | Moves horizontally |
| `translateY()` | Moves vertically |
| `translateZ()` | Moves along the depth axis |
| `scale()` | Resizes an element |
| `scaleX()` | Resizes horizontally |
| `scaleY()` | Resizes vertically |
| `rotate()` | Rotates an element |
| `rotateX()` | Rotates around the X-axis |
| `rotateY()` | Rotates around the Y-axis |
| `rotateZ()` | Rotates around the Z-axis |
| `skew()` | Skews an element |
| `matrix()` | Applies a 2D transformation matrix |
| `matrix3d()` | Applies a 3D transformation matrix |
| `perspective()` | Defines perspective for a 3D transformation |

Example:

```css
.card {
  transform: translateY(-10px) scale(1.05) rotate(2deg);
}
```

# 🗁 Filter Functions

Filter functions apply visual effects to elements.

| Function | Purpose |
| --- | --- |
| `blur()` | Applies blur |
| `brightness()` | Adjusts brightness |
| `contrast()` | Adjusts contrast |
| `grayscale()` | Converts colors to grayscale |
| `sepia()` | Applies a sepia effect |
| `saturate()` | Adjusts color saturation |
| `hue-rotate()` | Rotates the hue |
| `invert()` | Inverts colors |
| `opacity()` | Adjusts transparency |
| `drop-shadow()` | Applies a shadow based on the element's alpha shape |

Example:

```css
.image {
  filter: grayscale(100%);
}

.image:hover {
  filter: grayscale(0%);
}

.card {
  filter: drop-shadow(0 4px 8px rgb(0 0 0 / 20%));
}
```

# 🗁 Backdrop Filter Functions

The `backdrop-filter` property applies effects to the area behind an element.

```css
.glass-card {
  background-color: rgb(255 255 255 / 20%);
  backdrop-filter: blur(12px);
}
```

Multiple functions can be combined:

```css
.glass-card {
  backdrop-filter: blur(10px) brightness(1.1) saturate(150%);
}
```

This technique is commonly used for glassmorphism interfaces.

# 🗁 Trigonometric Functions

CSS supports trigonometric functions for mathematical calculations.

| Function | Purpose |
| --- | --- |
| `sin()` | Calculates sine |
| `cos()` | Calculates cosine |
| `tan()` | Calculates tangent |
| `asin()` | Calculates inverse sine |
| `acos()` | Calculates inverse cosine |
| `atan()` | Calculates inverse tangent |
| `atan2()` | Calculates the angle from two coordinates |

Example:

```css
.element {
  transform: translateX(calc(sin(45deg) * 100px));
}
```

These functions are useful for circular layouts, mathematical positioning, and advanced animation effects.

# 🗁 Exponential Functions

CSS also provides exponential and logarithmic mathematical functions.

| Function | Purpose |
| --- | --- |
| `pow()` | Raises a number to a power |
| `sqrt()` | Calculates the square root |
| `hypot()` | Calculates the hypotenuse |
| `log()` | Calculates a logarithm |
| `exp()` | Calculates the exponential function |

Example:

```css
.element {
  width: calc(pow(2, 4) * 10px);
}
```

The calculated width is `160px`.

# 🗁 CSS Functions for Typography

Several CSS functions are useful for responsive typography and text styling.

```css
.heading {
  font-size: clamp(24px, 5vw, 48px);
}

.paragraph {
  font-size: calc(1rem + 0.25vw);
}

.text {
  color: color-mix(in srgb, blue 70%, white);
}
```

These functions help create flexible typography systems.

# 🗁 CSS Functions for Responsive Layouts

CSS functions can make layouts adapt to available space.

```css
.container {
  width: min(100% - 32px, 1200px);
  margin-inline: auto;
}

.grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );
  gap: clamp(12px, 2vw, 24px);
}
```

This approach reduces the need for many manually defined breakpoints.

# 🗁 CSS Functions with Custom Properties

CSS functions can be combined with custom properties to build reusable design systems.

```css
:root {
  --base-spacing: 8px;
  --primary-color: #2563eb;
  --minimum-size: 16px;
  --maximum-size: 48px;
}

.card {
  padding: calc(var(--base-spacing) * 3);
  background-color: var(--primary-color);
}

.heading {
  font-size: clamp(
    var(--minimum-size),
    4vw,
    var(--maximum-size)
  );
}
```

This makes values easier to manage and customize.

# 🗁 Advanced CSS Functions

Some functions support more specialized CSS behavior.

| Function | Purpose |
| --- | --- |
| `attr()` | Retrieves an HTML attribute value |
| `counter()` | Returns a counter value |
| `counters()` | Returns nested counter values |
| `toggle()` | Cycles through a list of values |
| `var()` | Retrieves a custom property |
| `env()` | Retrieves environment variables |
| `sibling-index()` | Returns an element's index among siblings |
| `sibling-count()` | Returns the number of siblings |

Example using `counter()`:

```css
body {
  counter-reset: section;
}

h2::before {
  counter-increment: section;
  content: "Section " counter(section) ": ";
}
```

Example using `attr()`:

```html
<div class="tooltip" data-message="Hello">
  Hover over me
</div>
```

```css
.tooltip:hover::after {
  content: attr(data-message);
}
```

These functions have different browser-support characteristics and should be checked before being used in production.

# 🗁 Best Practices

* Use mathematical functions for responsive dimensions.
* Prefer `clamp()` for fluid typography and spacing.
* Use `min()` and `max()` to constrain layouts.
* Use `var()` to centralize reusable values.
* Use color functions to generate consistent color systems.
* Combine functions carefully to keep CSS readable.
* Avoid unnecessarily complex mathematical expressions.
* Check browser support for newer CSS functions.
* Prefer native CSS solutions when JavaScript is not required.
* Test responsive layouts at different viewport sizes.

# 🗁 Summary

CSS Functions provide powerful tools for calculations, color manipulation, transformations, filtering, image selection, and responsive styling.

Important categories include:

* Mathematical functions.
* Color functions.
* Gradient functions.
* Custom property functions.
* Image functions.
* Transform functions.
* Filter and backdrop-filter functions.
* Trigonometric functions.
* Exponential functions.
* Typography and responsive layout functions.
* Advanced functions such as `attr()`, `counter()`, and `env()`.

Understanding CSS functions helps developers write more dynamic, reusable, and maintainable stylesheets.
