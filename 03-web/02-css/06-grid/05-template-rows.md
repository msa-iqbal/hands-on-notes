# CSS Grid Template Rows

The `grid-template-rows` property defines the number, size, and structure of rows in a CSS Grid container.

It controls how available vertical space is divided between grid tracks. You can create fixed-height rows, flexible rows, content-based rows, and responsive row structures using CSS sizing units and functions.

# 🗁 Basic Syntax

```css
.container {
  display: grid;
  grid-template-rows: value;
}
```

The property accepts one or more track-size values.

```css
.container {
  display: grid;
  grid-template-rows: 100px 200px 150px;
}
```

This creates three explicit rows:

* First row: `100px`
* Second row: `200px`
* Third row: `150px`

# 🗁 Fixed-Height Rows

Fixed-height rows use absolute CSS units such as `px`, `rem`, or other valid length units.

```css
.container {
  display: grid;
  grid-template-rows: 100px 150px 200px;
}
```

Each row receives its specified height.

Fixed-height rows are useful for predictable interface sections such as headers, navigation bars, and fixed-size panels.

However, fixed heights can cause content overflow when the content requires more space than the assigned track size.

# 🗁 Fractional Unit (fr)

The `fr` unit distributes available space among flexible grid tracks.

```css
.container {
  display: grid;
  height: 600px;

  grid-template-rows: 1fr 1fr 1fr;
}
```

This creates three equally sized rows, assuming the container has a definite available height.

You can use different fractional values.

```css
.container {
  display: grid;
  height: 600px;

  grid-template-rows: 1fr 2fr 1fr;
}
```

The available space is distributed in a ratio of `1:2:1`.

The middle row receives twice as much fractional space as either outer row.

You can combine fixed and flexible rows.

```css
.container {
  display: grid;
  height: 600px;

  grid-template-rows: 80px 1fr 60px;
}
```

This creates:

* A fixed header row of 80 pixels.
* A flexible middle row.
* A fixed footer row of 60 pixels.

# 🗁 Repeat Function

The `repeat()` function simplifies repetitive row definitions.

```css
.container {
  display: grid;
  grid-template-rows: repeat(3, 150px);
}
```

This creates three rows, each 150 pixels tall.

It is equivalent to:

```css
.container {
  display: grid;
  grid-template-rows: 150px 150px 150px;
}
```

You can repeat flexible rows.

```css
.container {
  display: grid;
  height: 600px;

  grid-template-rows: repeat(3, 1fr);
}
```

You can also combine repeated and non-repeated rows.

```css
.container {
  display: grid;

  grid-template-rows:
    80px
    repeat(2, 1fr)
    60px;
}
```

This creates a fixed header, two flexible middle rows, and a fixed footer.

# 🗁 Minimum and Maximum Track Sizing

The `minmax()` function defines the minimum and maximum size of a grid row.

```css
.container {
  display: grid;

  grid-template-rows: minmax(100px, 300px);
}
```

The row has a minimum size of 100 pixels and a maximum size of 300 pixels.

You can use `auto` as the maximum value.

```css
.container {
  display: grid;

  grid-template-rows: minmax(100px, auto);
}
```

The row is at least 100 pixels tall and can grow according to its content requirements.

You can also use `minmax()` with `repeat()`.

```css
.container {
  display: grid;

  grid-template-rows: repeat(
    3,
    minmax(100px, auto)
  );
}
```

This creates three rows, each with a minimum height of 100 pixels and the ability to grow based on content.

# 🗁 Content-Based Row Sizing

CSS Grid provides intrinsic sizing keywords that determine track sizes based on content.

```css
.container {
  display: grid;

  grid-template-rows:
    min-content
    max-content
    auto;
}
```

Common values include:

* `min-content`: uses the minimum size required by the content.
* `max-content`: uses the size required to display content without soft wrapping.
* `auto`: calculates the row size based on available space and content constraints.

These values are useful when row dimensions should adapt naturally to their content.

# 🗁 Implicit Row Sizing

The `grid-template-rows` property defines explicit rows.

However, when more rows are needed than those explicitly defined, CSS Grid automatically creates implicit rows.

The `grid-auto-rows` property controls their sizing.

```css
.container {
  display: grid;

  grid-template-rows: 100px 200px;
  grid-auto-rows: 150px;
}
```

The first two rows are explicitly defined. Additional automatically created rows receive a height of 150 pixels.

You can also use flexible sizing.

```css
.container {
  display: grid;

  grid-auto-rows: minmax(100px, auto);
}
```

Each implicit row has a minimum height of 100 pixels and can grow to accommodate its content.

# 🗁 Named Grid Lines

You can assign custom names to grid row lines.

```css
.container {
  display: grid;

  grid-template-rows:
    [header-start] 80px
    [header-end content-start] 1fr
    [content-end footer-start] 60px
    [footer-end];
}
```

Grid items can reference these names.

```css
.header {
  grid-row: header-start / header-end;
}

.content {
  grid-row: content-start / content-end;
}

.footer {
  grid-row: footer-start / footer-end;
}
```

Named grid lines improve readability and maintainability in complex layouts.

# 🗁 Row Gap

The `row-gap` property defines the spacing between grid rows.

```css
.container {
  display: grid;

  grid-template-rows: repeat(3, 150px);
  row-gap: 20px;
}
```

The `gap` shorthand can define both row and column spacing.

```css
.container {
  display: grid;
  gap: 20px;
}
```

You can specify different values for each direction.

```css
.container {
  display: grid;
  gap: 20px 30px;
}
```

The first value represents row spacing, and the second represents column spacing.

# 🗁 Auto-Fit and Auto-Fill

The `auto-fit` and `auto-fill` keywords are commonly used with `grid-template-rows` when creating automatically repeated tracks.

For example:

```css
.container {
  display: grid;

  grid-template-rows: repeat(
    auto-fit,
    minmax(100px, 1fr)
  );
}
```

However, automatic repetition along the row axis has important sizing requirements.

For `auto-fit` or `auto-fill` to determine the number of repeated rows, the grid container generally needs a definite available block size so the browser can calculate how many rows fit.

These keywords are more commonly used with `grid-template-columns` because responsive layouts usually need to adapt their column count to the available inline size.

# 🗁 Practical Example

The following example creates a page layout with a header, main content, sidebar, and footer.

```html
<div class="layout">
  <header class="header">Header</header>

  <main class="main">Main Content</main>

  <aside class="sidebar">Sidebar</aside>

  <footer class="footer">Footer</footer>
</div>
```

```css
.layout {
  display: grid;

  min-height: 100vh;

  grid-template-columns: 1fr 250px;

  grid-template-rows:
    80px
    1fr
    60px;

  grid-template-areas:
    "header header"
    "main sidebar"
    "footer footer";

  gap: 20px;
}

.header {
  grid-area: header;
}

.main {
  grid-area: main;
}

.sidebar {
  grid-area: sidebar;
}

.footer {
  grid-area: footer;
}

.layout > * {
  padding: 20px;
  background-color: #e5e7eb;
  border-radius: 8px;
}
```

The header and footer have fixed heights, while the middle row expands to fill the available space.

# 🗁 Common Mistakes

**Using fractional rows without a definite container height**

```css
.container {
  display: grid;
  grid-template-rows: 1fr 1fr;
}
```

Without a definite available block size, fractional rows may not distribute space as expected.

A better approach when equal distribution is required:

```css
.container {
  display: grid;
  height: 500px;
  grid-template-rows: 1fr 1fr;
}
```

**Using fixed heights for content that can grow**

```css
.container {
  display: grid;
  grid-template-rows: 100px 200px;
}
```

If content exceeds the available track size, it may overflow.

A more flexible alternative:

```css
.container {
  display: grid;
  grid-template-rows: 100px minmax(200px, auto);
}
```

**Confusing explicit and implicit rows**

```css
.container {
  display: grid;
  grid-template-rows: 100px 100px;
  grid-auto-rows: 200px;
}
```

The first two rows are explicit. The 200-pixel size applies only to additional implicit rows.

# 🗁 Best Practices

* Use fixed heights only when predictable dimensions are necessary.
* Use `fr` for flexible row distribution when the container has a definite available height.
* Use `minmax()` to prevent rows from becoming too small or excessively large.
* Prefer `minmax(100px, auto)` for content-driven rows with a minimum height.
* Use `grid-auto-rows` to control automatically generated rows.
* Use named grid lines when working with complex layouts.
* Use `gap` or `row-gap` instead of margins for spacing between grid tracks.
* Avoid fixed heights for sections containing unpredictable content.
* Consider `min-height` when a layout needs to fill the viewport but also grow with its content.

# 🗁 Summary

| Property or Function | Purpose |
| --- | --- |
| `grid-template-rows` | Defines explicit grid rows |
| `grid-auto-rows` | Defines implicit row sizes |
| `fr` | Distributes available space |
| `repeat()` | Repeats row definitions |
| `minmax()` | Defines minimum and maximum track sizes |
| `min-content` | Sizes according to minimum content requirements |
| `max-content` | Sizes according to maximum content requirements |
| `auto` | Uses automatic track sizing |
| `row-gap` | Defines spacing between rows |
| `gap` | Defines spacing between rows and columns |
| `auto-fit` | Collapses empty repeated tracks when applicable |
| `auto-fill` | Preserves empty repeated tracks when applicable |
