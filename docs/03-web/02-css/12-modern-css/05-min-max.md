# CSS min() and max()

CSS provides two mathematical functions, `min()` and `max()`, that allow you to choose the smallest or largest value from multiple expressions.

These functions are useful for creating flexible layouts, controlling element dimensions, and applying responsive design constraints without writing multiple media queries.

* `min()` returns the smallest calculated value.
* `max()` returns the largest calculated value.

Both functions can accept multiple comma-separated values, including values with different compatible CSS units.

# 🗁 min() Function

The `min()` function returns the smallest value from the supplied expressions.

**Syntax**

```css
property: min(value1, value2, ...);
```

**Example**

```css
.container {
  width: min(90%, 1200px);
}
```

The browser compares `90%` with `1200px` and uses whichever value is smaller.

This ensures that the container never exceeds `1200px` while remaining flexible on smaller screens.

# 🗁 max() Function

The `max()` function returns the largest value from the supplied expressions.

**Syntax**

```css
property: max(value1, value2, ...);
```

**Example**

```css
.container {
  width: max(300px, 50%);
}
```

The browser compares `300px` with `50%` and uses whichever value is larger.

This ensures that the width never falls below `300px`, although the result may overflow a narrow containing block.

# 🗁 Comparing min() and max()

Consider these declarations:

```css
.box {
  width: min(50%, 500px);
}

.box-large {
  width: max(50%, 500px);
}
```

| Function | Behavior |
| --- | --- |
| `min()` | Selects the smallest value |
| `max()` | Selects the largest value |

For example, if the containing block is `800px` wide:

* `50%` equals `400px`.
* `min(50%, 500px)` returns `400px`.
* `max(50%, 500px)` returns `500px`.

# 🗁 Using min() for Responsive Containers

One of the most common applications of `min()` is limiting container width.

```css
.container {
  width: min(90%, 1200px);
  margin-inline: auto;
}
```

This provides:

* Flexible width on smaller screens.
* A maximum width of `1200px`.
* Automatic horizontal centering.
* Consistent content spacing.

You can also use subtraction to preserve space around the container.

```css
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}
```

This keeps the container within the available width while maintaining `1rem` of space on each side.

# 🗁 Using max() for Minimum Spacing

The `max()` function is useful when an element needs a minimum amount of spacing.

```css
section {
  padding: max(1rem, 3vw);
}
```

The browser selects whichever value is larger.

This ensures that the section padding never becomes smaller than `1rem`.

Another example:

```css
.card {
  padding-inline: max(16px, 2vw);
}
```

This is useful when responsive spacing should grow but must not become too small.

# 🗁 Using min() and max() with Typography

You can use these functions to control responsive font sizes.

**Using min()**

```css
h1 {
  font-size: min(5vw, 4rem);
}
```

The heading grows with the viewport but cannot exceed `4rem`.

**Using max()**

```css
p {
  font-size: max(1rem, 1.2vw);
}
```

The paragraph font size cannot become smaller than `1rem`.

For typography requiring both minimum and maximum boundaries, `clamp()` is generally more convenient.

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
```

# 🗁 Combining min() and max()

You can combine both functions to establish a lower and upper boundary.

```css
.container {
  width: max(300px, min(90%, 1200px));
}
```

This expression means:

* First, `min(90%, 1200px)` selects the smaller value.
* Then, `max(300px, ...)` ensures the result is at least `300px`.

Conceptually:

```text
Final value = max(minimum, min(preferred, maximum))
```

This is the same general behavior provided by `clamp()`.

```css
.container {
  width: clamp(300px, 90%, 1200px);
}
```

However, be careful with minimum widths. A minimum of `300px` can cause horizontal overflow when the available container width is smaller than `300px`.

# 🗁 Using min() and max() with Grid

These functions are particularly useful in CSS Grid layouts.

**Responsive Grid Columns**

```css
.grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(250px, 1fr)
  );
  gap: 1rem;
}
```

Here, `minmax()` is a separate CSS Grid function that defines minimum and maximum track sizes.

**Flexible Grid Container**

```css
.grid {
  display: grid;
  grid-template-columns: repeat(
    3,
    minmax(0, 1fr)
  );

  width: min(100%, 1200px);
  margin-inline: auto;
}
```

The container never exceeds `1200px`, while the grid columns share the available space.

# 🗁 Using min() and max() with Viewport Units

Viewport units allow these functions to respond to the browser's viewport dimensions.

```css
.hero {
  height: min(80vh, 800px);
}

.sidebar {
  width: max(250px, 20vw);
}

.content {
  padding: max(1rem, 3vw);
}
```

These techniques help control dimensions across different screen sizes.

For layouts that must respond to a component's available space rather than the viewport, consider container query units.

# 🗁 Practical Example: Responsive Website Layout

```css
* {
  box-sizing: border-box;
}

:root {
  --header-height: 70px;
}

.header {
  height: var(--header-height);
  padding-inline: max(1rem, 3vw);
}

.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}

.main {
  min-height: calc(100vh - var(--header-height));
  padding-block: max(2rem, 4vw);
}

.heading {
  font-size: min(5vw + 1rem, 4rem);
}

.grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );
  gap: max(1rem, 2vw);
}
```

This example combines `min()`, `max()`, `minmax()`, and `calc()` to create a flexible layout.

# 🗁 Difference Between min(), max(), minmax(), and clamp()

These functions serve related but different purposes.

| Function | Purpose |
| --- | --- |
| `min()` | Selects the smallest value |
| `max()` | Selects the largest value |
| `minmax()` | Defines minimum and maximum Grid track sizes |
| `clamp()` | Restricts a preferred value within minimum and maximum boundaries |

Example:

```css
.box {
  width: min(90%, 1200px);
  min-height: max(200px, 30vh);
  font-size: clamp(1rem, 3vw, 2rem);
}

.grid {
  display: grid;
  grid-template-columns: minmax(200px, 1fr);
}
```

# 🗁 Common Mistakes

* **Ignoring minimum width constraints:** `max()` can produce a width larger than the available space.
* **Confusing min() with minmax():** They are different CSS functions with different purposes.
* **Using unnecessary calculations:** Prefer a simpler expression when possible.
* **Ignoring box sizing:** Padding and borders can affect the final rendered dimensions depending on `box-sizing`.
* **Mixing incompatible dimensions:** Expressions must produce a value compatible with the target property.
* **Overcomplicating layouts:** Grid and Flexbox often provide simpler solutions than nested mathematical functions.

# 🗁 Best Practices

* Use `min()` to establish maximum limits.
* Use `max()` to establish minimum limits.
* Use `clamp()` when a value needs both boundaries.
* Use `minmax()` specifically for Grid track sizing.
* Combine these functions with CSS custom properties for reusable design systems.
* Test layouts at narrow and wide viewport sizes.
* Avoid fixed minimum dimensions that can cause overflow on small screens.

# 🗁 Browser Support

`min()`, `max()`, `minmax()`, and `clamp()` are supported by all modern major browsers.

They are suitable for modern responsive web development.
