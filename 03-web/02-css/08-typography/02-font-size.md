# CSS Font Size

The CSS `font-size` property controls the size of text displayed on a web page.

Font size affects readability, visual hierarchy, accessibility, and responsive typography.

CSS supports several types of font-size values, including:

* Absolute length units.
* Relative length units.
* Percentage values.
* CSS functions such as `clamp()`, `min()`, and `max()`.

Example:

```css
h1 {
  font-size: 2rem;
}

p {
  font-size: 1rem;
}
```

# 🗁 Font Size Property

The `font-size` property specifies the size of the font.

```css
.heading {
  font-size: 2rem;
}

.description {
  font-size: 1rem;
}
```

The browser uses the selected font's metrics to determine how the text is rendered.

# 🗁 Absolute Font Size Keywords

CSS provides predefined absolute font-size keywords.

| Keyword | Description |
| --- | --- |
| `xx-small` | Extremely small |
| `x-small` | Extra small |
| `small` | Small |
| `medium` | Medium; initial value |
| `large` | Large |
| `x-large` | Extra large |
| `xx-large` | Extremely large |
| `xxx-large` | Very large |

Example:

```css
.small-text {
  font-size: small;
}

.normal-text {
  font-size: medium;
}

.large-text {
  font-size: large;
}
```

These keywords are relative to the browser's font-size scale rather than fixed pixel values.

# 🗁 Relative Font Size Keywords

Relative font-size keywords depend on the computed font size of the parent element.

| Keyword | Description |
| --- | --- |
| `smaller` | Smaller than the parent's font size |
| `larger` | Larger than the parent's font size |

Example:

```css
.parent {
  font-size: 1.5rem;
}

.child {
  font-size: smaller;
}
```

The child text is rendered smaller than its parent's computed font size.

# 🗁 Absolute Length Units

Absolute length units specify font sizes using fixed CSS length values.

Common units include:

| Unit | Description |
| --- | --- |
| `px` | CSS pixels |
| `cm` | Centimeters |
| `mm` | Millimeters |
| `in` | Inches |
| `pt` | Points |
| `pc` | Picas |

Example:

```css
.heading {
  font-size: 32px;
}

.description {
  font-size: 16px;
}
```

The CSS pixel is a reference unit and does not necessarily correspond to one physical screen pixel.

For most web typography, `rem` and other relative units are generally more flexible than physical units.

# 🗁 Relative Length Units

Relative units calculate font sizes based on another font size or available layout dimensions.

Common font-related units:

| Unit | Relative to |
| --- | --- |
| `em` | Computed font size of the parent for `font-size` |
| `rem` | Font size of the root element |
| `%` | Parent's computed font size |
| `ex` | x-height of the current font |
| `ch` | Width of the `0` character in the current font |
| `cap` | Cap height of the current font |
| `ic` | Advance measure of the CJK water ideograph character |
| `lh` | Computed line height of the element |
| `rlh` | Computed line height of the root element |

Example using `rem`:

```css
html {
  font-size: 16px;
}

h1 {
  font-size: 2rem;
}

p {
  font-size: 1rem;
}
```

The resulting font sizes are:

* Heading: `32px`.
* Paragraph: `16px`.

# 🗁 EM vs REM

Both `em` and `rem` are relative units, but they use different reference points.

**EM**

For the `font-size` property, `em` is calculated relative to the parent's computed font size.

```css
.parent {
  font-size: 20px;
}

.child {
  font-size: 1.5em;
}
```

The child font size becomes `30px`.

Nested elements can accumulate scaling:

```css
.parent {
  font-size: 1.2em;
}

.child {
  font-size: 1.2em;
}
```

Each level calculates its size relative to its parent.

**REM**

The `rem` unit is calculated relative to the root element's computed font size.

```css
html {
  font-size: 16px;
}

.heading {
  font-size: 2rem;
}

.description {
  font-size: 1rem;
}
```

The heading remains `32px` and the description remains `16px`, regardless of the font size of their immediate parent.

**Comparison**

| Feature | `em` | `rem` |
| --- | --- | --- |
| Reference | Parent's computed font size for `font-size` | Root element's computed font size |
| Nested scaling | Can accumulate | Does not accumulate through nesting |
| Common use | Component-level scaling | Consistent global typography |
| Predictability | Depends on parent context | Depends on root font size |

# 🗁 Percentage Font Size

Percentage values calculate the font size relative to the parent's computed font size.

```css
.parent {
  font-size: 20px;
}

.child {
  font-size: 150%;
}
```

The child font size becomes `30px`.

Percentages are useful when text should scale proportionally within a component.

# 🗁 Viewport-Based Font Size

Viewport units allow font sizes to respond to the dimensions of the browser viewport.

Common units include:

| Unit | Meaning |
| --- | --- |
| `vw` | 1% of viewport width |
| `vh` | 1% of viewport height |
| `vmin` | 1% of the smaller viewport dimension |
| `vmax` | 1% of the larger viewport dimension |
| `svw`, `svh` | Small viewport width and height |
| `lvw`, `lvh` | Large viewport width and height |
| `dvw`, `dvh` | Dynamic viewport width and height |

Example:

```css
.heading {
  font-size: 5vw;
}
```

The font size changes as the viewport width changes.

However, using viewport units alone can produce text that becomes excessively small or large.

# 🗁 Fluid Typography

Fluid typography allows text to scale smoothly between a minimum and maximum size.

The CSS `clamp()` function is commonly used for this purpose.

Syntax:

```css
font-size: clamp(minimum, preferred, maximum);
```

Example:

```css
h1 {
  font-size: clamp(1.75rem, 4vw, 3.5rem);
}
```

The browser calculates the preferred value while keeping the final size within the specified minimum and maximum.

This provides:

* A minimum readable size.
* Smooth scaling across viewport widths.
* A maximum size that prevents excessive growth.

# 🗁 Using MIN and MAX Functions

The `min()` and `max()` functions can also control responsive font sizes.

**MIN**

Selects the smallest value from the provided expressions.

```css
.heading {
  font-size: min(5vw, 3rem);
}
```

The font size never exceeds `3rem`.

**MAX**

Selects the largest value from the provided expressions.

```css
.heading {
  font-size: max(1.5rem, 4vw);
}
```

The font size never becomes smaller than `1.5rem`.

# 🗁 Browser Default Font Size

Most browsers use `16px` as the default initial font size for the root element, although users can change their browser preferences.

```css
html {
  font-size: 100%;
}
```

Using `100%` preserves the browser's preferred default size.

A common reset approach is:

```css
html {
  font-size: 100%;
}

body {
  font-size: 1rem;
}
```

This approach respects user font-size preferences more effectively than assuming a fixed root size.

# 🗁 Font Size and Accessibility

Font size directly affects how easily users can read and interact with a website.

Important considerations:

* Use readable default text sizes.
* Avoid unnecessarily small text.
* Prefer relative units such as `rem`.
* Allow browser zoom and text resizing.
* Avoid fixed-height containers that clip enlarged text.
* Test layouts with increased text size.
* Ensure text remains readable at different viewport widths.

For accessibility testing, verify that text can be resized to at least 200% without loss of content or functionality, where applicable under WCAG requirements.

# 🗁 Practical Example

A responsive typography system using CSS custom properties and fluid sizing:

```css
:root {
  --font-size-small: 0.875rem;
  --font-size-body: 1rem;
  --font-size-subheading: clamp(1.25rem, 2.5vw, 2rem);
  --font-size-heading: clamp(2rem, 5vw, 4rem);
}

body {
  font-size: var(--font-size-body);
}

small {
  font-size: var(--font-size-small);
}

h2 {
  font-size: var(--font-size-subheading);
}

h1 {
  font-size: var(--font-size-heading);
}
```

This creates a consistent typography scale while allowing major headings to adapt smoothly to viewport size.

# 🗁 Best Practices

* Prefer `rem` for predictable, scalable typography.
* Use `em` when component-level relative scaling is needed.
* Use `clamp()` for fluid font sizes.
* Avoid relying exclusively on viewport units.
* Respect browser and user font-size preferences.
* Establish a consistent typography scale.
* Test text at different zoom levels.
* Ensure responsive layouts do not clip enlarged text.
* Avoid unnecessarily small font sizes.

# 🗁 Summary

The CSS `font-size` property controls the rendered size of text.

Important concepts include:

* Absolute font-size keywords.
* Relative font-size keywords.
* Absolute and relative length units.
* Differences between `em` and `rem`.
* Percentage-based font sizing.
* Viewport-relative units.
* Fluid typography using `clamp()`, `min()`, and `max()`.
* Accessible and responsive text sizing.

Understanding font-size units helps developers build scalable, flexible, and accessible typography systems.
