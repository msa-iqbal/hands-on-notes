# CSS Grid Basics

CSS Grid Layout is a two-dimensional CSS layout system designed to arrange elements into rows and columns.

Unlike Flexbox, which primarily handles one-dimensional layouts, CSS Grid provides control over both dimensions simultaneously.

Grid makes it possible to create complex page layouts without relying on floats, positioning hacks, or unnecessary nested containers.

CSS Grid is commonly used for:

* Website page layouts.
* Dashboard interfaces.
* Product grids.
* Image galleries.
* Responsive card layouts.
* Magazine-style layouts.
* Application interfaces.
* Complex component arrangements.

# 🗁 Grid Container and Grid Items

CSS Grid uses two primary concepts:

* **Grid container:** The parent element that establishes a grid formatting context.
* **Grid items:** The direct children of the grid container.

To create a grid container, use `display: grid` or `display: inline-grid`.

**HTML**

```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item">Item 4</div>
</div>
```

**CSS**

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px;
    gap: 20px;
}

.item {
    padding: 20px;
    background-color: lightblue;
}
```

The direct children become grid items and are placed into the defined grid cells.

# 🗁 Enabling CSS Grid

CSS provides two display values for creating grid containers.

**display: grid**

Creates a block-level grid container.

```css
.container {
    display: grid;
}
```

The container behaves like a block-level element while its direct children follow Grid layout rules.

**display: inline-grid**

Creates an inline-level grid container.

```css
.container {
    display: inline-grid;
}
```

The container participates in inline formatting while maintaining a grid layout for its children.

# 🗁 Understanding Grid Rows and Columns

A CSS Grid layout consists of rows and columns.

**Grid Columns**

Vertical tracks that divide the grid into columns.

**Grid Rows**

Horizontal tracks that divide the grid into rows.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
    grid-template-rows: 100px 100px;
}
```

This creates:

* Three explicit columns.
* Two explicit rows.
* Six grid cells.

The grid can also generate additional implicit rows or columns when items require them.

# 🗁 Grid Lines

Grid lines are the dividing lines between rows and columns.

They define the boundaries of grid tracks and provide reference points for positioning grid items.

For example, a grid with three columns has four vertical grid lines.

A grid with two rows has three horizontal grid lines.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 100px 100px;
}
```

Grid lines can be used to position items explicitly.

```css
.item {
    grid-column: 1 / 3;
    grid-row: 1 / 2;
}
```

This places an item from column line 1 to column line 3 and row line 1 to row line 2.

# 🗁 Grid Tracks

A grid track is the space between two adjacent grid lines.

Tracks can represent rows or columns.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: 100px auto;
}
```

This creates:

* A 200px first column.
* A flexible second column.
* A 200px third column.
* A 100px first row.
* A second row whose size is determined by its content and available space.

# 🗁 Grid Cells

A grid cell is the smallest unit of a grid layout, formed by the intersection of one row track and one column track.

For example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 100px);
}
```

This creates six grid cells arranged into three columns and two rows.

A grid item can occupy one cell or span multiple cells.

# 🗁 Grid Areas

A grid area is a rectangular region of the grid that can contain one or more grid items.

An item can occupy multiple rows, multiple columns, or both.

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 100px 100px;
}

.item {
    grid-column: 1 / 3;
    grid-row: 1 / 3;
}
```

The item occupies the first two columns and both rows.

Grid areas can also be named using `grid-template-areas`, making complex layouts easier to understand.

# 🗁 Grid Gap

The `gap` property controls the spacing between grid rows and columns.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

Separate row and column spacing can be defined using:

```css
.container {
    display: grid;
    row-gap: 20px;
    column-gap: 30px;
}
```

Or using the shorthand:

```css
.container {
    display: grid;
    gap: 20px 30px;
}
```

The first value represents row spacing, and the second represents column spacing.

The gap creates space between tracks, not around the outer edges of the grid container.

# 🗁 Explicit and Implicit Grids

CSS Grid supports two types of grid tracks.

**Explicit Grid**

Tracks explicitly defined using properties such as:

* `grid-template-columns`
* `grid-template-rows`
* `grid-template-areas`

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: 100px 200px;
}
```

**Implicit Grid**

Additional tracks automatically created when grid items are placed outside the explicitly defined grid.

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 150px;
}
```

If there are more items than the explicit rows can accommodate, additional rows are generated automatically.

The `grid-auto-rows` property controls the size of automatically generated rows.

The `grid-auto-columns` property controls the size of automatically generated columns.

# 🗁 Understanding the fr Unit

The `fr` unit represents a fraction of the available space in a grid container.

It is one of the most useful CSS Grid sizing units.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

This creates three columns that share the available space equally.

**Different fractions**

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

The middle column receives twice the flexible space of either outer column, assuming no additional sizing constraints.

**Combining fixed and flexible sizes**

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
}
```

The first and third columns have fixed track sizes, while the middle column consumes the remaining available space.

# 🗁 Grid Auto Placement

CSS Grid automatically places grid items when explicit positioning is not provided.

By default, items are placed in rows from left to right in the default writing direction.

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

With six direct children, the browser places them in this order:

* First row: Items 1, 2, and 3.
* Second row: Items 4, 5, and 6.

The placement behavior can be changed using `grid-auto-flow`.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-flow: column;
}
```

This changes the auto-placement direction to columns.

# 🗁 Grid vs Flexbox

CSS Grid and Flexbox are complementary layout systems.

| Feature | CSS Grid | Flexbox |
| --- | --- | --- |
| Layout dimension | Two-dimensional | Primarily one-dimensional |
| Main purpose | Rows and columns | Arrangement along one axis |
| Track control | Explicit row and column control | No shared row-column track system |
| Item placement | Explicit or automatic | Primarily sequential |
| Complex page layouts | Excellent | Possible, but often less suitable |
| Component alignment | Excellent | Excellent |

**Use CSS Grid when:**

* You need to control rows and columns together.
* You are building a dashboard or page layout.
* Items need to span multiple rows or columns.
* You need named layout areas.

**Use Flexbox when:**

* Items need to be arranged in one direction.
* You are building navigation bars or toolbars.
* You need simple alignment and space distribution.
* Content size should influence the layout naturally.

Both systems can be used together in the same application.

# 🗁 Practical Example: Basic Grid Layout

**HTML**

```html
<div class="container">
    <div class="item">One</div>
    <div class="item">Two</div>
    <div class="item">Three</div>
    <div class="item">Four</div>
    <div class="item">Five</div>
    <div class="item">Six</div>
</div>
```

**CSS**

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.item {
    padding: 30px;
    text-align: center;
    background-color: #e8f0fe;
    border-radius: 8px;
}
```

This creates a three-column layout with equal-width columns and consistent spacing.

# 🗁 Practical Example: Website Page Layout

CSS Grid is particularly useful for creating complete website layouts.

**HTML**

```html
<div class="page">
    <header class="header">
        Header
    </header>

    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main-content">
        Main Content
    </main>

    <footer class="footer">
        Footer
    </footer>
</div>
```

**CSS**

```css
.page {
    display: grid;
    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;

    min-height: 100vh;
}

.header {
    grid-column: 1 / -1;
    padding: 20px;
    background-color: #222;
    color: white;
}

.sidebar {
    padding: 20px;
    background-color: #eee;
}

.main-content {
    padding: 20px;
}

.footer {
    grid-column: 1 / -1;
    padding: 20px;
    background-color: #333;
    color: white;
}
```

This creates:

* A full-width header.
* A sidebar and main content section.
* A full-width footer.

The `1fr` column occupies the remaining available horizontal space.

# 🗁 Common CSS Grid Mistakes

**Confusing grid container and grid items**

Only direct children of the grid container become grid items.

**Confusing rows and columns**

Rows are horizontal tracks, while columns are vertical tracks.

**Using `fr` as a fixed measurement**

The `fr` unit distributes available flexible space. It does not represent a fixed pixel size.

**Assuming every grid item occupies only one cell**

Grid items can span multiple rows and columns.

**Forgetting implicit tracks**

Additional rows or columns may be created automatically when items require them.

**Using Flexbox when a two-dimensional layout is required**

Flexbox can create complex layouts, but Grid is often more suitable when both rows and columns need coordinated control.

# 🗁 Best Practices

* Use CSS Grid for two-dimensional layouts.
* Use meaningful track definitions.
* Prefer `fr` for distributing available flexible space.
* Use `repeat()` to avoid repeating similar track definitions.
* Use `gap` instead of unnecessary margins between grid items.
* Use named grid areas for complex page layouts.
* Understand explicit and implicit grid behavior.
* Combine Grid and Flexbox when each solves a different part of the layout.
* Test layouts with different viewport sizes and content lengths.

# 🗁 Summary

CSS Grid is a powerful two-dimensional layout system that provides control over rows, columns, tracks, cells, and areas.

Its foundational concepts include:

* Grid containers.
* Grid items.
* Grid rows and columns.
* Grid lines.
* Grid tracks.
* Grid cells.
* Grid areas.
* Grid gaps.
* Explicit and implicit grids.
* The `fr` unit.
* Automatic item placement.

Understanding these concepts provides the foundation for building advanced CSS Grid layouts.
