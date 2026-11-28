# CSS Grid Areas

CSS Grid Areas provide a convenient way to organize a grid layout by assigning names to specific regions of the grid.

Instead of positioning every grid item using row and column line numbers, you can define named areas inside the grid container and assign those areas to individual elements.

This approach makes complex layouts easier to read, understand, and maintain.

# 🗁 Understanding Grid Areas

A grid area is a rectangular region consisting of one or more grid cells.

You can create named areas using the `grid-template-areas` property.

```css
.container {
  display: grid;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

This defines a grid with three rows and two columns.

The layout contains four named areas:

* `header`: occupies both columns in the first row.
* `sidebar`: occupies the first column in the second row.
* `content`: occupies the second column in the second row.
* `footer`: occupies both columns in the third row.

# 🗁 Basic Syntax

```css
.container {
  display: grid;

  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

The `grid-template-areas` property uses quoted strings to describe the layout.

Each quoted string represents one row, and each name represents a grid area occupying one cell in that row.

# 🗁 Assigning Grid Areas to Elements

After defining named areas, use the `grid-area` property to assign elements to those areas.

```html
<div class="container">
  <header class="header">Header</header>

  <aside class="sidebar">Sidebar</aside>

  <main class="content">Main Content</main>

  <footer class="footer">Footer</footer>
</div>
```

```css
.container {
  display: grid;

  grid-template-columns: 200px 1fr;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";

  gap: 20px;
}

.header {
  grid-area: header;
}

.sidebar {
  grid-area: sidebar;
}

.content {
  grid-area: content;
}

.footer {
  grid-area: footer;
}
```

Each element is placed in its corresponding named grid area.

# 🗁 Grid Area Spanning

A named grid area can occupy multiple columns or rows.

For example, the header and footer span two columns.

```css
.container {
  display: grid;

  grid-template-columns: 200px 1fr;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

You can also create layouts where an area spans multiple rows.

```css
.container {
  display: grid;

  grid-template-columns: 200px 1fr;

  grid-template-areas:
    "sidebar header"
    "sidebar content"
    "sidebar footer";
}
```

Here, the sidebar occupies the first column across all three rows.

# 🗁 Empty Grid Cells

You can leave empty spaces in a grid layout using a period (`.`).

```css
.container {
  display: grid;

  grid-template-columns: repeat(3, 1fr);

  grid-template-areas:
    "header header header"
    "sidebar content ."
    "footer footer footer";
}
```

The period represents an empty grid cell.

You can use multiple periods to represent multiple consecutive empty cells.

```css
.container {
  display: grid;

  grid-template-areas:
    "header header header"
    "sidebar content ."
    "footer footer .";
}
```

Periods do not create named grid areas. They simply reserve empty positions in the layout.

# 🗁 Grid Area Naming Rules

CSS Grid has specific rules for defining named areas.

* Area names must form rectangles.
* Each row must contain the same number of cells.
* Each row must be represented by a quoted string.
* An area cannot have disconnected cells.
* A period (`.`) represents an empty cell.
* Consecutive periods are treated as a single unnamed area.

Valid example:

```css
.container {
  display: grid;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

Invalid example:

```css
.container {
  display: grid;

  grid-template-areas:
    "header header"
    "header content";
}
```

The `header` area does not form a rectangle because its cells occupy an irregular shape.

# 🗁 Grid Template Areas and Explicit Tracks

The `grid-template-areas` property defines named grid areas, but it does not specify the actual sizes of the rows and columns.

Use `grid-template-columns` and `grid-template-rows` to define track sizes.

```css
.container {
  display: grid;

  grid-template-columns: 250px 1fr;

  grid-template-rows:
    80px
    1fr
    60px;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

This creates:

* A sidebar column of 250 pixels.
* A flexible content column.
* A header row of 80 pixels.
* A flexible content row.
* A footer row of 60 pixels.

# 🗁 Responsive Grid Areas

You can change the grid area arrangement using media queries.

This is particularly useful for adapting desktop layouts to mobile screens.

```css
.container {
  display: grid;

  grid-template-columns: 250px 1fr;

  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";

  gap: 20px;
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;

    grid-template-areas:
      "header"
      "content"
      "sidebar"
      "footer";
  }
}
```

On larger screens, the layout uses two columns.

On smaller screens, all areas are arranged in a single column.

The DOM structure remains unchanged.

# 🗁 Practical Example: Complete Website Layout

The following example demonstrates a complete website layout using named grid areas.

**HTML:**

```html
<div class="page">
  <header class="header">
    Website Header
  </header>

  <nav class="navigation">
    Navigation
  </nav>

  <aside class="sidebar">
    Sidebar
  </aside>

  <main class="main">
    Main Content
  </main>

  <section class="widgets">
    Widgets
  </section>

  <footer class="footer">
    Website Footer
  </footer>
</div>
```

**CSS:**

```css
.page {
  display: grid;

  min-height: 100vh;

  grid-template-columns: 200px 1fr 200px;

  grid-template-rows:
    80px
    60px
    1fr
    60px;

  grid-template-areas:
    "header header header"
    "navigation navigation navigation"
    "sidebar main widgets"
    "footer footer footer";

  gap: 15px;
}

.header {
  grid-area: header;
}

.navigation {
  grid-area: navigation;
}

.sidebar {
  grid-area: sidebar;
}

.main {
  grid-area: main;
}

.widgets {
  grid-area: widgets;
}

.footer {
  grid-area: footer;
}

.page > * {
  padding: 20px;
  background-color: #e5e7eb;
  border-radius: 8px;
}
```

**Responsive CSS:**

```css
@media (max-width: 768px) {
  .page {
    grid-template-columns: 1fr;

    grid-template-rows:
      80px
      60px
      auto
      1fr
      auto
      60px;

    grid-template-areas:
      "header"
      "navigation"
      "sidebar"
      "main"
      "widgets"
      "footer";
  }
}
```

The desktop layout uses three columns, while the mobile layout rearranges all sections into one column.

# 🗁 Grid Area Shorthand

The `grid-area` property can also define explicit row and column placement instead of referencing a named area.

```css
.item {
  grid-area: 1 / 1 / 3 / 3;
}
```

The value order is:

```text
grid-row-start / grid-column-start /
grid-row-end / grid-column-end
```

For named area placement, use the area name:

```css
.header {
  grid-area: header;
}
```

These are two different uses of the same property.

# 🗁 Named Areas vs Named Grid Lines

CSS Grid supports both named areas and named grid lines.

**Named areas:**

```css
.container {
  display: grid;

  grid-template-areas:
    "sidebar content";
}

.sidebar {
  grid-area: sidebar;
}
```

**Named grid lines:**

```css
.container {
  display: grid;

  grid-template-columns:
    [sidebar-start] 200px
    [sidebar-end content-start] 1fr
    [content-end];
}

.sidebar {
  grid-column: sidebar-start / sidebar-end;
}
```

Named areas are useful for describing complete rectangular layout regions.

Named grid lines provide more precise control over individual track boundaries.

# 🗁 Best Practices

* Use meaningful names such as `header`, `sidebar`, `main`, and `footer`.
* Define track sizes separately using `grid-template-columns` and `grid-template-rows`.
* Use periods (`.`) for intentional empty grid cells.
* Ensure every named area forms a rectangle.
* Keep the number of cells consistent across all area-definition rows.
* Use media queries to rearrange areas for different screen sizes.
* Keep the HTML source order logical and accessible.
* Avoid using grid areas for unnecessarily simple layouts.
* Prefer named areas when the overall page structure is more important than individual line positions.

# 🗁 Summary

| Property or Value | Purpose |
| --- | --- |
| `grid-template-areas` | Defines named grid areas |
| `grid-area` | Assigns an item to a named area or explicit grid lines |
| `.` | Represents an empty grid cell |
| `grid-template-columns` | Defines column track sizes |
| `grid-template-rows` | Defines row track sizes |
| `@media` | Changes the grid arrangement at different viewport sizes |

CSS Grid Areas make page layouts more readable by describing the visual structure directly in CSS rather than requiring every item to be positioned manually.
