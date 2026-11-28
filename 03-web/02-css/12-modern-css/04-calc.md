# CSS calc()

The CSS `calc()` function allows you to perform mathematical calculations directly inside CSS property values.

It is useful when dimensions depend on multiple units, dynamic values, or combinations of fixed and flexible measurements.

For example, you can subtract a fixed sidebar width from the available viewport width without manually calculating the result.

```css
.container {
  width: calc(100% - 250px);
}
```

The browser calculates the expression and applies the resulting value.

# 🗁 Basic Syntax

```css
property: calc(expression);
```

Example:

```css
.box {
  width: calc(100% - 40px);
}
```

The expression subtracts `40px` from the available width of the containing block.

# 🗁 Mathematical Operators

The `calc()` function supports four basic mathematical operators.

**Addition (`+`)**

Adds two or more values.

```css
.container {
  width: calc(50% + 100px);
}
```

**Subtraction (`-`)**

Subtracts one value from another.

```css
.container {
  width: calc(100% - 200px);
}
```

**Multiplication (`*`)**

Multiplies numeric values.

```css
.box {
  width: calc(100px * 2);
}
```

**Division (`/`)**

Divides one numeric value by another.

```css
.box {
  width: calc(400px / 2);
}
```

Multiplication and division require compatible numeric expressions. In particular, division by zero is invalid.

# 🗁 Combining Different Units

One of the most useful features of `calc()` is combining different CSS units in a single expression.

```css
.container {
  width: calc(100% - 2rem);
}

.hero {
  height: calc(100vh - 80px);
}

.title {
  font-size: calc(1rem + 1vw);
}
```

Common combinations include:

* `%` with `px`
* `rem` with `px`
* `vw` with `rem`
* `vh` with `px`
* `em` with `%`

The browser resolves compatible expressions when computing the property's value.

# 🗁 Using calc() with Layouts

The `calc()` function is particularly useful when creating layouts with fixed and flexible dimensions.

**Sidebar Layout**

```css
.layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 250px;
  flex-shrink: 0;
}

.main-content {
  width: calc(100% - 250px);
}
```

**Header and Main Content**

```css
:root {
  --header-height: 70px;
}

.header {
  height: var(--header-height);
}

.main {
  min-height: calc(100vh - var(--header-height));
}
```

**Two-Column Layout**

```css
.column {
  width: calc((100% - 2rem) / 2);
}
```

This divides the available width into two equal columns while accounting for a total of `2rem` of spacing.

# 🗁 Using calc() with CSS Custom Properties

You can combine `calc()` with CSS custom properties to create reusable mathematical expressions.

```css
:root {
  --base-spacing: 1rem;
  --spacing-scale: 2;
}

.section {
  padding: calc(var(--base-spacing) * var(--spacing-scale));
}
```

You can also use custom properties for layout calculations.

```css
:root {
  --sidebar-width: 260px;
  --header-height: 70px;
}

.main-content {
  width: calc(100% - var(--sidebar-width));
  min-height: calc(100vh - var(--header-height));
}
```

This makes it easier to maintain and update layout dimensions from a central location.

# 🗁 Using calc() with Typography

The `calc()` function can combine relative and viewport-based units to create fluid typography.

```css
h1 {
  font-size: calc(1.5rem + 2vw);
}

p {
  font-size: calc(1rem + 0.25vw);
}
```

However, these expressions have no inherent minimum or maximum limits.

For controlled responsive typography, combine `calc()` with `clamp()`:

```css
h1 {
  font-size: clamp(2rem, calc(1.5rem + 2vw), 4rem);
}
```

# 🗁 Using calc() with Positioning

You can use `calc()` to calculate offsets and positions.

```css
.element {
  position: absolute;
  left: calc(50% - 100px);
  top: calc(100% + 20px);
}
```

This is useful when an element's position depends on a percentage and an additional fixed distance.

**Centering an Element**

```css
.element {
  position: absolute;
  width: 200px;
  height: 100px;

  left: calc(50% - 100px);
  top: calc(50% - 50px);
}
```

For this example, modern CSS provides a simpler alternative:

```css
.element {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}
```

# 🗁 Using calc() with Grid and Flexbox

You can use `calc()` to calculate track sizes and flexible dimensions.

**CSS Grid**

```css
.grid {
  display: grid;
  grid-template-columns: repeat(
    2,
    calc((100% - 1rem) / 2)
  );
  gap: 1rem;
}
```

**Flexbox**

```css
.flex-container {
  display: flex;
  gap: 1rem;
}

.flex-item {
  flex: 0 0 calc((100% - 2rem) / 3);
}
```

These examples divide available space while accounting for gaps.

For many layouts, Grid's `fr` unit or Flexbox's flexible sizing is simpler and more maintainable than manual calculations.

# 🗁 Whitespace Requirements

When using addition and subtraction, include whitespace around the operators.

Correct:

```css
.box {
  width: calc(100% - 20px);
  height: calc(100vh + 50px);
}
```

Incorrect:

```css
.box {
  width: calc(100%-20px);
}
```

The `+` and `-` operators require whitespace on both sides. Multiplication and division do not have this requirement.

# 🗁 Nested Calculations

You can combine multiple mathematical expressions inside `calc()`.

```css
.container {
  width: calc((100% - 40px) / 2);
}
```

You can also nest `calc()` calls, although additional nesting is often unnecessary.

```css
.box {
  width: calc(100% - calc(20px + 10px));
}
```

A simpler equivalent is:

```css
.box {
  width: calc(100% - 30px);
}
```

# 🗁 Common Mistakes

* **Missing whitespace:** Forgetting spaces around `+` or `-` can make an expression invalid.
* **Incompatible dimensions:** Mathematical operations must produce a value compatible with the target property.
* **Division by zero:** Dividing by zero produces an invalid calculation.
* **Ignoring the containing block:** Percentage values depend on the relevant containing block and property.
* **Overusing calculations:** Prefer Grid, Flexbox, `min()`, `max()`, or `clamp()` when they express the layout more clearly.
* **Forgetting constraints:** `calc()` does not automatically impose minimum or maximum limits.

# 🗁 Best Practices

* Use `calc()` when combining different CSS units or calculating dynamic dimensions.
* Combine it with CSS custom properties for maintainable layouts.
* Use `clamp()` when calculations need minimum and maximum boundaries.
* Prefer Grid and Flexbox for standard layout distribution.
* Keep mathematical expressions readable.
* Avoid unnecessary nested calculations.
* Test calculated dimensions across different viewport sizes.

# 🗁 Browser Support

`calc()` is supported by all modern major browsers, including Chrome, Firefox, Safari, and Edge.

It is a standard CSS feature and is suitable for modern production applications.
