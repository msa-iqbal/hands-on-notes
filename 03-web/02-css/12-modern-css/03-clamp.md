# CSS clamp()

The CSS `clamp()` function allows you to define a value that dynamically adjusts within a specified minimum and maximum range.

It is particularly useful for creating fluid and responsive designs without relying on numerous media queries.

The function accepts three arguments:

```css
clamp(minimum, preferred, maximum)
```

* **Minimum:** The lowest permitted value.
* **Preferred:** The ideal or flexible value.
* **Maximum:** The highest permitted value.

The browser calculates the preferred value and constrains the result between the minimum and maximum.

# 🗁 Basic Syntax

```css
property: clamp(minimum, preferred, maximum);
```

Example:

```css
.container {
  width: clamp(300px, 80%, 1200px);
}
```

In this example:

* The width will never be smaller than `300px`.
* The preferred width is `80%` of the containing block.
* The width will never exceed `1200px`.

# 🗁 How clamp() Works

Consider the following declaration:

```css
.heading {
  font-size: clamp(1.5rem, 5vw, 4rem);
}
```

The browser evaluates `5vw` and compares it with the minimum and maximum values.

* If `5vw` is smaller than `1.5rem`, the result is `1.5rem`.
* If `5vw` is between `1.5rem` and `4rem`, the result is `5vw`.
* If `5vw` is larger than `4rem`, the result is `4rem`.

Conceptually:

```text
Final value = max(minimum, min(preferred, maximum))
```

# 🗁 Fluid Typography

One of the most common applications of `clamp()` is responsive typography.

Instead of defining multiple font sizes through media queries, you can create a fluid font size that adjusts with the viewport.

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}

h2 {
  font-size: clamp(1.5rem, 3.5vw, 2.5rem);
}

p {
  font-size: clamp(1rem, 1.5vw, 1.25rem);
}
```

This approach provides:

* Smaller typography on narrow screens.
* Gradually increasing typography on larger screens.
* A predictable maximum font size.
* Fewer responsive breakpoints.

For better accessibility, avoid relying exclusively on viewport units for text sizing. A `vw`-based preferred value may not respond adequately to browser text-size preferences. Combining relative units such as `rem` with viewport units helps preserve user-controlled scaling.

```css
h1 {
  font-size: clamp(2rem, calc(1.5rem + 2vw), 4rem);
}
```

# 🗁 Fluid Spacing

You can also use `clamp()` to create responsive margins, padding, and gaps.

```css
section {
  padding: clamp(1rem, 4vw, 4rem);
}

.card {
  padding: clamp(1rem, 2vw, 2rem);
}

.grid {
  gap: clamp(1rem, 3vw, 2.5rem);
}

.container {
  margin-inline: auto;
  padding-inline: clamp(1rem, 5vw, 3rem);
}
```

This allows spacing to grow naturally with available screen space while remaining within reasonable limits.

# 🗁 Responsive Container Width

The `clamp()` function is useful for controlling container dimensions.

```css
.container {
  width: clamp(320px, 90%, 1200px);
  margin-inline: auto;
}
```

For layouts where the container must never exceed its parent's available width, consider combining `clamp()` with `100%`:

```css
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}
```

The second example uses `min()` to prevent horizontal overflow while maintaining a maximum content width.

# 🗁 Using clamp() with Viewport Units

Viewport units make fluid values possible.

Common viewport units include:

* `vw`: 1% of the viewport width.
* `vh`: 1% of the viewport height.
* `vmin`: 1% of the smaller viewport dimension.
* `vmax`: 1% of the larger viewport dimension.
* `dvw`: 1% of the dynamic viewport width.
* `dvh`: 1% of the dynamic viewport height.

Example:

```css
.hero {
  min-height: clamp(400px, 70vh, 800px);
}

.hero-title {
  font-size: clamp(2rem, 5vw, 5rem);
}

.hero-content {
  padding: clamp(1.5rem, 5vw, 5rem);
}
```

Viewport units can be useful for fluid layouts, but remember that viewport dimensions do not always represent the available space inside an individual component.

# 🗁 Using clamp() with Container Query Units

Container query units allow fluid values to respond to a component's container rather than the entire viewport.

For example:

```css
.card-wrapper {
  container-type: inline-size;
}

.card-title {
  font-size: clamp(1.25rem, 5cqi, 2.5rem);
}

.card-content {
  padding: clamp(1rem, 3cqi, 2rem);
}
```

Here, `cqi` represents 1% of the query container's inline size.

This is particularly useful for reusable components that may appear in different layout contexts.

# 🗁 Combining clamp() with CSS Custom Properties

You can define reusable fluid values using CSS custom properties.

```css
:root {
  --font-size-heading: clamp(2rem, 5vw, 4rem);
  --font-size-body: clamp(1rem, 1.5vw, 1.25rem);

  --spacing-small: clamp(0.5rem, 1vw, 1rem);
  --spacing-medium: clamp(1rem, 2vw, 2rem);
  --spacing-large: clamp(2rem, 4vw, 4rem);
}

h1 {
  font-size: var(--font-size-heading);
}

p {
  font-size: var(--font-size-body);
}

section {
  padding: var(--spacing-large);
}
```

This makes responsive design values easier to maintain and adjust across an application.

# 🗁 Practical Example: Responsive Card Layout

```css
* {
  box-sizing: border-box;
}

.card {
  width: min(100%, 400px);
  padding: clamp(1rem, 3vw, 2rem);
  border-radius: 12px;
}

.card-title {
  font-size: clamp(1.25rem, 4vw, 2rem);
}

.card-description {
  font-size: clamp(0.9rem, 1.5vw, 1.1rem);
  line-height: 1.6;
}

.card-button {
  padding: clamp(0.6rem, 1.5vw, 1rem)
           clamp(1rem, 2vw, 1.5rem);
}
```

The card's typography and spacing adjust according to the available viewport width while remaining within defined limits.

# 🗁 Common Mistakes

* **Incorrect argument order:** Always provide minimum, preferred, and maximum values in that order.
* **Minimum greater than maximum:** Avoid confusing constraints. Use a meaningful minimum and maximum range.
* **Excessive viewport dependence:** Using only `vw` for typography can interfere with user text scaling.
* **Ignoring parent dimensions:** Viewport units may not represent the available width of a component.
* **Using unnecessary media queries:** Avoid adding breakpoints when a simple fluid range is sufficient.
* **Unreasonable maximum values:** Ensure that the maximum size remains appropriate on large screens.

# 🗁 Best Practices

* Use `rem` for minimum and maximum font sizes to support user scaling.
* Use viewport units for fluid preferred values where appropriate.
* Use `cqi` when a component should respond to its container.
* Apply `clamp()` to typography, spacing, widths, and component dimensions.
* Choose minimum and maximum values based on actual design requirements.
* Test layouts at narrow, intermediate, and wide viewport sizes.
* Verify text readability at increased browser zoom levels.
* Avoid introducing fluid behavior where a fixed value is more appropriate.

# 🗁 Browser Support

`clamp()` is supported by all modern major browsers, including current versions of Chrome, Firefox, Safari, and Edge.

For modern web development, it is generally safe to use without a fallback.
