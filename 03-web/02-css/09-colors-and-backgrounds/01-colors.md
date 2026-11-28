# CSS Colors

CSS colors control the visual appearance of text, backgrounds, borders, shadows, and other interface elements.

CSS provides several color models and formats that allow developers to define colors precisely.

Colors are commonly used for:

* Text and typography.
* Backgrounds and surfaces.
* Borders and outlines.
* Shadows and visual effects.
* Interactive states.
* Branding and design systems.
* Accessibility and visual hierarchy.

# 🗁 The Color Property

The `color` property defines the foreground color of an element's text and text decorations.

```css
.heading {
  color: blue;
}

.description {
  color: #333333;
}

.link {
  color: rgb(37 99 235);
}
```

The `color` property is inherited by default.

# 🗁 Named Colors

CSS supports predefined color names.

```css
.box {
  color: white;
  background-color: black;
  border-color: red;
}
```

Examples of named colors:

| Color name | Description |
| --- | --- |
| `red` | Red |
| `blue` | Blue |
| `green` | Green |
| `yellow` | Yellow |
| `orange` | Orange |
| `purple` | Purple |
| `pink` | Pink |
| `black` | Black |
| `white` | White |
| `gray` | Gray |
| `transparent` | Fully transparent color |

CSS includes many additional named colors, such as `tomato`, `coral`, `steelblue`, and `rebeccapurple`.

# 🗁 HEX Color Format

HEX represents colors using hexadecimal notation.

Syntax:

```css
#RRGGBB
```

The format contains three pairs:

* `RR`: Red component.
* `GG`: Green component.
* `BB`: Blue component.

Each component ranges from `00` to `FF`.

Example:

```css
.red {
  color: #ff0000;
}

.green {
  color: #00ff00;
}

.blue {
  color: #0000ff;
}

.black {
  color: #000000;
}

.white {
  color: #ffffff;
}
```

**Short HEX notation**

CSS also supports three-digit HEX notation.

```css
.box {
  color: #f00;
}
```

This is equivalent to:

```css
.box {
  color: #ff0000;
}
```

Each hexadecimal digit is duplicated.

**HEX with alpha transparency**

Eight-digit HEX notation includes an alpha channel.

Syntax:

```css
#RRGGBBAA
```

The final pair represents opacity.

```css
.transparent-red {
  background-color: #ff000080;
}
```

The alpha value `80` represents approximately 50% opacity.

# 🗁 RGB Color Format

RGB stands for Red, Green, and Blue.

It defines colors by combining different intensities of these three primary light components.

Each component can range from `0` to `255`.

Syntax:

```css
rgb(red, green, blue)
```

Example:

```css
.red {
  color: rgb(255, 0, 0);
}

.green {
  color: rgb(0, 255, 0);
}

.blue {
  color: rgb(0, 0, 255);
}
```

Modern CSS also supports space-separated RGB syntax:

```css
.box {
  color: rgb(37 99 235);
}
```

**RGB with alpha**

The `rgba()` function supports an alpha channel.

```css
.overlay {
  background-color: rgba(0, 0, 0, 0.5);
}
```

Modern syntax can also express alpha directly through `rgb()`:

```css
.overlay {
  background-color: rgb(0 0 0 / 50%);
}
```

The alpha value controls transparency:

| Alpha | Appearance |
| --- | --- |
| `0` | Fully transparent |
| `0.25` | 25% opaque |
| `0.5` | 50% opaque |
| `0.75` | 75% opaque |
| `1` | Fully opaque |

# 🗁 HSL Color Format

HSL stands for Hue, Saturation, and Lightness.

It represents colors using three components:

* **Hue:** The color angle on the color wheel.
* **Saturation:** The intensity or vividness of the color.
* **Lightness:** How light or dark the color appears.

Syntax:

```css
hsl(hue saturation lightness)
```

Hue is expressed as an angle, while saturation and lightness are percentages.

```css
.red {
  color: hsl(0 100% 50%);
}

.green {
  color: hsl(120 100% 50%);
}

.blue {
  color: hsl(240 100% 50%);
}
```

**HSL with alpha**

```css
.overlay {
  background-color: hsl(220 80% 50% / 50%);
}
```

HSL is useful for generating consistent color variations because hue, saturation, and lightness can be adjusted independently.

# 🗁 HWB Color Format

HWB stands for Hue, Whiteness, and Blackness.

It describes a color using:

* **Hue:** The base color angle.
* **Whiteness:** The amount of white mixed into the color.
* **Blackness:** The amount of black mixed into the color.

Syntax:

```css
hwb(hue whiteness blackness)
```

Example:

```css
.red {
  color: hwb(0 0% 0%);
}

.light-red {
  color: hwb(0 50% 0%);
}

.dark-red {
  color: hwb(0 0% 50%);
}
```

HWB provides another intuitive way to create lighter and darker color variations.

# 🗁 Lab Color Format

The `lab()` function represents colors using the CIE Lab color space.

Its components are:

* **L:** Lightness.
* **a:** Green-to-red color dimension.
* **b:** Blue-to-yellow color dimension.

Example:

```css
.box {
  background-color: lab(60% 40 50);
}
```

Unlike RGB, Lab is designed to represent color differences more consistently with human visual perception.

# 🗁 LCH Color Format

LCH represents colors using:

* **L:** Lightness.
* **C:** Chroma or color intensity.
* **H:** Hue angle.

Example:

```css
.box {
  background-color: lch(60% 50 240);
}
```

LCH is useful for creating perceptually organized color palettes.

# 🗁 OKLab and OKLCH

OKLab and OKLCH are modern perceptual color spaces designed to provide more consistent control over color appearance.

**OKLab**

```css
.box {
  background-color: oklab(60% 0.1 0.1);
}
```

**OKLCH**

```css
.box {
  background-color: oklch(65% 0.15 250);
}
```

OKLCH is particularly useful for creating design-system palettes because developers can adjust lightness while maintaining a similar hue and chroma.

# 🗁 Color Transparency

CSS supports transparent colors through alpha channels.

Example:

```css
.box {
  background-color: rgb(0 0 0 / 50%);
}
```

The `transparent` keyword represents a fully transparent color.

```css
.overlay {
  background-color: transparent;
}
```

**Color transparency vs element opacity**

The `opacity` property controls the transparency of an entire element, including its descendants.

```css
.card {
  opacity: 0.5;
}
```

By contrast, an alpha channel in `background-color` affects only that background color.

```css
.card {
  background-color: rgb(0 0 0 / 50%);
}
```

Use alpha colors when the text and other child elements should remain fully opaque.

# 🗁 The CurrentColor Keyword

The `currentColor` keyword represents the computed value of the element's `color` property.

It allows related colors to remain consistent.

```css
.button {
  color: #2563eb;
  border: 1px solid currentColor;
  box-shadow: 0 0 4px currentColor;
}
```

The border and shadow automatically use the same color as the text.

It is also useful for SVG icons and reusable components.

# 🗁 Color Mixing

The CSS `color-mix()` function mixes two colors in a specified color space.

Syntax:

```css
color-mix(in color-space, color1 percentage, color2)
```

Example:

```css
.button {
  background-color: color-mix(
    in srgb,
    blue 70%,
    white
  );
}
```

A more explicit example:

```css
:root {
  --primary: #2563eb;
}

.button-hover {
  background-color: color-mix(
    in oklch,
    var(--primary),
    black 15%
  );
}
```

This is useful for generating hover colors, subtle backgrounds, and design-system variations.

# 🗁 Relative Color Syntax

Relative color syntax allows a new color to be derived from an existing color by modifying its components.

Example:

```css
:root {
  --primary: oklch(60% 0.2 250);
}

.button {
  background-color: var(--primary);
}

.button-hover {
  background-color: oklch(
    from var(--primary)
    calc(l - 10%)
    c
    h
  );
}
```

The hover color is derived from the original color with reduced lightness.

Relative color syntax supports several color spaces, including RGB, HSL, HWB, Lab, LCH, OKLab, and OKLCH.

# 🗁 Color Variables

CSS custom properties make color management easier across an entire application.

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-success: #16a34a;
  --color-danger: #dc2626;
  --color-warning: #f59e0b;
  --color-background: #ffffff;
  --color-text: #1f2937;
}

button {
  background-color: var(--color-primary);
  color: white;
}

body {
  background-color: var(--color-background);
  color: var(--color-text);
}
```

Benefits include:

* Consistent colors across components.
* Easier theme management.
* Reduced duplication.
* Centralized design-system configuration.

# 🗁 Color Contrast and Accessibility

Color contrast describes the difference in luminance between foreground and background colors.

Sufficient contrast helps users distinguish text and interface elements.

WCAG 2.2 contrast requirements include:

| Content | Minimum contrast ratio |
| --- | ---: |
| Normal text | 4.5:1 |
| Large text | 3:1 |
| Essential non-text UI components | 3:1 against adjacent colors |

Large text generally means at least 18pt regular or 14pt bold.

Important practices:

* Do not use color as the only way to communicate information.
* Maintain sufficient text contrast.
* Test text against its actual background.
* Check hover, focus, disabled, and error states.
* Consider users with color vision deficiencies.
* Use icons, labels, or patterns alongside color-based indicators.

# 🗁 Practical Example

A reusable color system for a web application:

```css
:root {
  /* Brand colors */
  --color-primary: #2563eb;
  --color-secondary: #64748b;

  /* Status colors */
  --color-success: #16a34a;
  --color-danger: #dc2626;
  --color-warning: #d97706;

  /* Surface colors */
  --color-background: #ffffff;
  --color-surface: #f8fafc;

  /* Text colors */
  --color-heading: #0f172a;
  --color-text: #334155;
  --color-muted: #64748b;
}

body {
  background-color: var(--color-background);
  color: var(--color-text);
}

h1,
h2,
h3 {
  color: var(--color-heading);
}

.button {
  background-color: var(--color-primary);
  color: white;
  border: 1px solid var(--color-primary);
}

.button:hover {
  background-color: color-mix(
    in oklch,
    var(--color-primary),
    black 15%
  );
}

.success-message {
  color: var(--color-success);
}

.error-message {
  color: var(--color-danger);
}
```

This approach provides a centralized color foundation for a consistent interface.

# 🗁 Best Practices

* Use CSS custom properties for reusable colors.
* Choose color formats based on the task.
* Prefer HSL, LCH, or OKLCH when creating systematic color variations.
* Use alpha channels for transparent colors.
* Use `currentColor` for consistent component styling.
* Avoid relying exclusively on color to communicate meaning.
* Maintain sufficient contrast between text and backgrounds.
* Test colors across different displays and browsers.
* Keep color naming semantic rather than tied only to visual appearance.
* Use consistent color tokens throughout the design system.

# 🗁 Summary

CSS provides multiple ways to define and manipulate colors.

Important concepts include:

* Named colors.
* HEX notation.
* RGB and RGBA.
* HSL and HWB.
* Lab and LCH.
* OKLab and OKLCH.
* Alpha transparency.
* `currentColor`.
* `color-mix()`.
* Relative color syntax.
* CSS custom properties.
* Color contrast and accessibility.

Understanding CSS color systems helps developers create consistent, accessible, and maintainable visual designs.
