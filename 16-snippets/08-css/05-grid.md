# CSS Grid

CSS Grid Layout is a two-dimensional CSS layout system designed to organize elements into rows and columns.

Unlike Flexbox, which primarily handles one-dimensional layouts, Grid provides control over both dimensions simultaneously.

CSS Grid is particularly useful for:

* Website page layouts
* Dashboard interfaces
* Responsive card collections
* Image galleries
* Application layouts
* Complex content arrangements
* Magazine-style layouts
* Nested component layouts

# 🗁 Understanding CSS Grid

CSS Grid consists of two main parts:

* Grid container: The parent element that establishes a grid formatting context.
* Grid items: The direct children of the grid container.

Example:

```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item">Item 4</div>
</div>
```

```css
.container {
    display: grid;
}
```

The `.container` becomes a grid container, and its direct children become grid items.

```mermaid
flowchart TD
    A["Grid Container<br/>display: grid"] --> B["Grid Item 1"]
    A --> C["Grid Item 2"]
    A --> D["Grid Item 3"]
    A --> E["Grid Item 4"]
```

Grid affects the direct children of the grid container. Nested elements become grid items only when their own parent establishes a grid formatting context.

# 🗁 Grid Terminology

Understanding Grid terminology makes complex layouts easier to work with.

| Term | Description |
|---|---|
| Grid container | Parent element with `display: grid` |
| Grid item | Direct child of a grid container |
| Grid line | Horizontal or vertical dividing line in a grid |
| Grid track | Space between two adjacent grid lines |
| Grid cell | Single unit formed by intersecting row and column tracks |
| Grid area | Rectangular region consisting of one or more grid cells |
| Grid gap | Space between grid tracks |
| Explicit grid | Tracks explicitly defined by grid properties |
| Implicit grid | Additional tracks automatically created when needed |

**Grid lines**

Grid lines define the boundaries of rows and columns.

```text
Column lines:
1       2       3       4
|-------|-------|-------|
|       |       |       |
|       |       |       |
|-------|-------|-------|
2
|       |       |       |
|       |       |       |
|-------|-------|-------|
3
```

Grid lines can be used to position items precisely.

**Grid tracks**

A grid track is the space between two adjacent grid lines.

Tracks can be defined using fixed dimensions, percentages, fractional units, and intrinsic sizing keywords.

**Grid cells**

A grid cell is the intersection of one row track and one column track.

**Grid areas**

A grid area can contain one or more grid cells.

It is useful for defining regions such as headers, sidebars, main content, and footers.

# 🗁 Display Grid

The `display` property establishes a grid container.

```css
.container {
    display: grid;
}
```

This creates a block-level grid container.

**Inline Grid**

```css
.container {
    display: inline-grid;
}
```

`inline-grid` creates an inline-level grid container.

It participates in its surrounding layout as an inline-level element while arranging its children using CSS Grid.

# 🗁 Grid Columns

The `grid-template-columns` property defines the column tracks of an explicit grid.

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

This creates three columns, each with a width of `200px`.

**Equal-width columns**

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

The `fr` unit represents a fraction of the available grid space.

The three columns receive equal shares of the available space after fixed sizing and gaps are accounted for.

**Different column sizes**

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 300px;
}
```

This creates:

* First column: `200px`
* Second column: Flexible remaining space
* Third column: `300px`

**Using repeat()**

The `repeat()` function avoids repeating the same track definition.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

Equivalent declaration:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

**Different repeated patterns**

```css
.container {
    display: grid;
    grid-template-columns: repeat(2, 100px 1fr);
}
```

This creates two repetitions of a `100px` column followed by a flexible column.

# 🗁 Grid Rows

The `grid-template-rows` property defines explicit row tracks.

```css
.container {
    display: grid;
    grid-template-rows: 100px 200px 100px;
}
```

This creates three rows with specified heights.

**Equal-height rows**

```css
.container {
    display: grid;
    grid-template-rows: repeat(3, 1fr);
    height: 600px;
}
```

Each row receives an equal share of the available grid space, subject to track sizing constraints.

**Flexible rows**

```css
.container {
    display: grid;
    grid-template-rows: 100px 1fr 80px;
    min-height: 100vh;
}
```

This is useful for layouts where the header and footer have defined minimum track sizes while the main region receives remaining space.

# 🗁 The Fractional Unit

The `fr` unit represents a fraction of the available space in a grid container.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

The available flexible space is distributed in the ratio:

```text
1 : 2 : 1
```

The middle column receives twice as much flexible space as either outer column.

The `fr` unit is not simply a percentage. Grid track sizing also considers intrinsic sizes, minimum constraints, and other sizing rules.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 2fr;
    gap: 20px;
}
```

The first column has a fixed size, while the remaining available space is distributed between the other two columns.

# 🗁 Grid Gap

The `gap` property defines the spacing between grid tracks.

```css
.container {
    display: grid;
    gap: 20px;
}
```

The `row-gap` and `column-gap` properties control spacing independently.

```css
.container {
    display: grid;
    row-gap: 20px;
    column-gap: 30px;
}
```

The shorthand can specify both values:

```css
.container {
    display: grid;
    gap: 20px 30px;
}
```

The first value represents row spacing, and the second represents column spacing.

Gap creates space between tracks but does not create spacing around the outer edges of the grid container.

# 🗁 Grid Template Shorthand

The `grid-template` shorthand combines:

* `grid-template-rows`
* `grid-template-columns`
* `grid-template-areas`

Example:

```css
.container {
    display: grid;

    grid-template:
        "header header" 80px
        "sidebar main" 1fr
        "footer footer" 60px
        / 250px 1fr;
}
```

This defines named areas, row sizes, and column sizes in one declaration.

The equivalent longhand version is:

```css
.container {
    display: grid;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";

    grid-template-rows: 80px 1fr 60px;
    grid-template-columns: 250px 1fr;
}
```

# 🗁 Grid Template Areas

The `grid-template-areas` property defines named regions of a grid.

Each string represents a row, and each name represents a grid area.

```css
.container {
    display: grid;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";

    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;
}
```

Assign elements to the named areas using `grid-area`.

```css
.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

Example HTML:

```html
<div class="layout">
    <header class="header">Header</header>
    <aside class="sidebar">Sidebar</aside>
    <main class="main">Main Content</main>
    <footer class="footer">Footer</footer>
</div>
```

Complete CSS:

```css
.layout {
    display: grid;

    min-height: 100vh;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";

    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;

    gap: 16px;
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

**Empty grid cells**

A period represents an empty cell in a grid template.

```css
.layout {
    display: grid;

    grid-template-areas:
        "header header"
        "sidebar main"
        ". footer";

    grid-template-columns: 250px 1fr;
}
```

Each named area must form a single rectangular region.

# 🗁 Grid Auto Flow

The `grid-auto-flow` property controls how automatically placed grid items are inserted into the grid.

Available values:

| Value | Description |
|---|---|
| `row` | Places items row by row |
| `column` | Places items column by column |
| `dense` | Attempts to fill earlier empty spaces |
| `row dense` | Row-based placement with dense packing |
| `column dense` | Column-based placement with dense packing |

**Row flow**

```css
.container {
    display: grid;
    grid-auto-flow: row;
}
```

This is the default behavior.

Items are placed across rows before moving to subsequent rows.

**Column flow**

```css
.container {
    display: grid;
    grid-auto-flow: column;
}
```

Items are placed down columns before moving to subsequent columns.

**Dense packing**

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-flow: row dense;
}
```

Dense packing attempts to fill available earlier gaps with later items.

It can produce a visual order that differs from the DOM order. Use it carefully when reading and keyboard-navigation order matters.

# 🗁 Implicit Grid

An implicit grid is created when grid items require tracks beyond the explicitly defined grid.

For example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
}
```

If there are more items than can fit in the explicit grid, additional rows are created automatically.

The `grid-auto-rows` and `grid-auto-columns` properties control the size of automatically generated tracks.

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    grid-auto-rows: 150px;
}
```

**Implicit column sizing**

```css
.container {
    display: grid;

    grid-template-rows: repeat(2, 100px);
    grid-auto-columns: 200px;
    grid-auto-flow: column;
}
```

Additional columns created by automatic placement receive a width of `200px`.

# 🗁 Grid Item Placement

Grid items can be positioned using grid lines.

The main properties are:

* `grid-column-start`
* `grid-column-end`
* `grid-row-start`
* `grid-row-end`

**Column placement**

```css
.item {
    grid-column-start: 1;
    grid-column-end: 3;
}
```

This places the item between column lines 1 and 3, spanning two column tracks.

**Row placement**

```css
.item {
    grid-row-start: 1;
    grid-row-end: 3;
}
```

This places the item across two row tracks.

**Shorthand properties**

```css
.item {
    grid-column: 1 / 3;
    grid-row: 1 / 3;
}
```

The first value represents the starting grid line, and the second represents the ending grid line.

**Span keyword**

The `span` keyword specifies how many tracks an item should occupy.

```css
.item {
    grid-column: span 2;
}
```

This makes the item span two columns.

Another example:

```css
.item {
    grid-row: span 3;
}
```

This makes the item span three rows.

**Grid area shorthand**

```css
.item {
    grid-area: 1 / 1 / 3 / 3;
}
```

The four values represent:

```text
grid-row-start /
grid-column-start /
grid-row-end /
grid-column-end
```

# 🗁 Grid Area

The `grid-area` property can assign a named area or specify an item's grid-line placement.

Named area:

```css
.header {
    grid-area: header;
}
```

Line-based placement:

```css
.featured {
    grid-area: 1 / 1 / 3 / 3;
}
```

This shorthand is useful for concise grid placement.

# 🗁 Justify Items

The `justify-items` property aligns grid items along the inline axis within their grid areas.

Common values:

| Value | Description |
|---|---|
| `start` | Aligns items toward the inline start |
| `end` | Aligns items toward the inline end |
| `center` | Centers items |
| `stretch` | Stretches items across available space |

Example:

```css
.container {
    display: grid;
    justify-items: center;
}
```

This centers grid items horizontally in a typical horizontal writing mode.

**Stretch**

```css
.container {
    display: grid;
    justify-items: stretch;
}
```

This is the default behavior for many grid items with automatic inline sizing.

# 🗁 Align Items

The `align-items` property aligns grid items along the block axis within their grid areas.

Common values include:

* `start`
* `end`
* `center`
* `stretch`
* `baseline`

Example:

```css
.container {
    display: grid;
    align-items: center;
}
```

This centers items along the block axis.

**Combined alignment**

```css
.container {
    display: grid;
    justify-items: center;
    align-items: center;
}
```

This centers each item within its own grid area.

# 🗁 Place Items

The `place-items` shorthand combines `align-items` and `justify-items`.

```css
.container {
    display: grid;
    place-items: center;
}
```

Equivalent declarations:

```css
.container {
    display: grid;

    align-items: center;
    justify-items: center;
}
```

Different values can be supplied for each axis:

```css
.container {
    display: grid;
    place-items: center start;
}
```

The first value controls block-axis alignment, and the second controls inline-axis alignment.

# 🗁 Justify Content

The `justify-content` property distributes the grid tracks along the inline axis when the grid's total size is smaller than its container's available space.

Common values:

* `start`
* `end`
* `center`
* `stretch`
* `space-between`
* `space-around`
* `space-evenly`

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 150px);
    justify-content: center;
}
```

The grid tracks are centered horizontally in a typical horizontal writing mode.

**Space between**

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 150px);
    justify-content: space-between;
}
```

Free space is distributed between the grid tracks.

# 🗁 Align Content

The `align-content` property distributes the grid tracks along the block axis when the grid is smaller than the container.

```css
.container {
    display: grid;

    grid-template-rows: repeat(2, 100px);

    height: 400px;

    align-content: center;
}
```

The grid tracks are centered along the block axis.

Other values include:

* `start`
* `end`
* `center`
* `stretch`
* `space-between`
* `space-around`
* `space-evenly`

# 🗁 Place Content

The `place-content` shorthand combines `align-content` and `justify-content`.

```css
.container {
    display: grid;
    place-content: center;
}
```

Equivalent declarations:

```css
.container {
    display: grid;

    align-content: center;
    justify-content: center;
}
```

Different values can be supplied for each axis:

```css
.container {
    display: grid;
    place-content: center space-between;
}
```

The first value controls block-axis distribution, and the second controls inline-axis distribution.

# 🗁 Justify Self

The `justify-self` property controls an individual grid item's alignment along the inline axis.

```css
.item {
    justify-self: center;
}
```

Common values:

* `start`
* `end`
* `center`
* `stretch`

Example:

```css
.item-one {
    justify-self: start;
}

.item-two {
    justify-self: center;
}

.item-three {
    justify-self: end;
}
```

# 🗁 Align Self

The `align-self` property controls an individual grid item's alignment along the block axis.

```css
.item {
    align-self: center;
}
```

Example:

```css
.item-one {
    align-self: start;
}

.item-two {
    align-self: center;
}

.item-three {
    align-self: end;
}
```

# 🗁 Place Self

The `place-self` shorthand combines `align-self` and `justify-self`.

```css
.item {
    place-self: center;
}
```

Equivalent declarations:

```css
.item {
    align-self: center;
    justify-self: center;
}
```

Different values can be specified for the two axes:

```css
.item {
    place-self: center end;
}
```

# 🗁 The Minmax Function

The `minmax()` function defines a minimum and maximum size for a grid track.

Syntax:

```css
minmax(minimum, maximum)
```

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(150px, 1fr));
}
```

Each column has a minimum size of `150px` and can grow to use available space.

Another example:

```css
.container {
    display: grid;
    grid-template-rows: minmax(100px, auto) 1fr;
}
```

The first row has a minimum size of `100px` and can grow according to its content.

The maximum can also be fixed:

```css
.container {
    display: grid;
    grid-template-columns: minmax(200px, 400px) 1fr;
}
```

# 🗁 Auto Fill and Auto Fit

The `auto-fill` and `auto-fit` keywords work with `repeat()` to create responsive grid tracks.

They are particularly useful for responsive card layouts.

**Auto fill**

`auto-fill` creates as many tracks as can fit into the available space, retaining empty tracks when there is sufficient room.

```css
.container {
    display: grid;
    grid-template-columns: repeat(
        auto-fill,
        minmax(200px, 1fr)
    );

    gap: 20px;
}
```

**Auto fit**

`auto-fit` creates as many tracks as can fit and collapses empty tracks, allowing occupied tracks to expand.

```css
.container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );

    gap: 20px;
}
```

**Difference between auto-fill and auto-fit**

| Feature | `auto-fill` | `auto-fit` |
|---|---|---|
| Creates available tracks | Yes | Yes |
| Keeps empty tracks | Yes | No, collapses empty tracks |
| Allows occupied tracks to expand | Depends on remaining space | Can expand into collapsed space |
| Typical use | Preserving a track pattern | Flexible card layouts |

# 🗁 The Min-Content and Max-Content Keywords

Grid supports intrinsic sizing keywords.

**Min-content**

The `min-content` keyword represents the minimum size required by an item's content under its intrinsic sizing rules.

```css
.container {
    display: grid;
    grid-template-columns: min-content 1fr;
}
```

**Max-content**

The `max-content` keyword represents the preferred size of content without soft wrapping opportunities.

```css
.container {
    display: grid;
    grid-template-columns: max-content 1fr;
}
```

**Fit-content**

The `fit-content()` function constrains a track using an available maximum size while respecting its intrinsic sizing limits.

```css
.container {
    display: grid;
    grid-template-columns: fit-content(300px) 1fr;
}
```

These sizing tools are useful when layouts need to respond to content dimensions.

# 🗁 The Auto Keyword

The `auto` keyword allows Grid to determine a track size based on available space and content-sizing rules.

```css
.container {
    display: grid;
    grid-template-columns: auto 1fr;
}
```

The first column is sized according to its content and available space, while the second column receives flexible space.

Example:

```css
.container {
    display: grid;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}
```

This is useful for header, main content, and footer structures.

# 🗁 Responsive Grid Layouts

CSS Grid can create responsive layouts without requiring many media queries.

**Responsive card grid**

```html
<div class="cards">
    <article class="card">Card One</article>
    <article class="card">Card Two</article>
    <article class="card">Card Three</article>
    <article class="card">Card Four</article>
    <article class="card">Card Five</article>
</div>
```

```css
.cards {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(250px, 1fr)
    );

    gap: 20px;
}

.card {
    padding: 24px;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
}
```

The number of columns adjusts automatically according to available space.

**Responsive layout with media queries**

```css
.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 20px;
}

@media (max-width: 768px) {
    .layout {
        grid-template-columns: 1fr;
    }
}
```

On smaller screens, the layout changes from two columns to one.

**Responsive image gallery**

```css
.gallery {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(180px, 1fr)
    );

    gap: 12px;
}

.gallery img {
    display: block;
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    border-radius: 8px;
}
```

# 🗁 Nested Grid

A grid item can establish another grid container.

```html
<div class="outer-grid">
    <header>Header</header>

    <main class="inner-grid">
        <article>Article One</article>
        <article>Article Two</article>
        <article>Article Three</article>
        <article>Article Four</article>
    </main>

    <footer>Footer</footer>
</div>
```

```css
.outer-grid {
    display: grid;
    grid-template-rows: auto 1fr auto;
    gap: 20px;
}

.inner-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
}
```

Nested grids allow different layout structures to be used inside individual grid areas.

# 🗁 Subgrid

The `subgrid` value allows a nested grid to use the parent grid's tracks along one or both axes.

It is useful when nested components need to align with the same parent columns or rows.

Example:

```html
<div class="container">
    <article class="card">
        <h2>Card One</h2>
        <p>Card description.</p>
        <button>Read More</button>
    </article>

    <article class="card">
        <h2>Card Two</h2>
        <p>A longer card description with additional content.</p>
        <button>Read More</button>
    </article>
</div>
```

```css
.container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}

.card {
    display: grid;
    grid-template-rows: subgrid;
    grid-row: span 3;

    padding: 20px;
    border: 1px solid #cbd5e1;
    border-radius: 10px;
}
```

The cards participate in the parent's row tracks, helping their corresponding content rows align.

Subgrid can be used independently on rows and columns.

# 🗁 Grid and Flexbox Together

Grid and Flexbox are complementary layout systems.

A common approach is to use Grid for the overall page structure and Flexbox for alignment inside individual components.

Example:

```html
<div class="dashboard">
    <aside class="sidebar">Sidebar</aside>

    <main class="main">
        <header class="toolbar">
            <h1>Dashboard</h1>
            <button>Settings</button>
        </header>

        <section class="cards">
            <article class="card">Card One</article>
            <article class="card">Card Two</article>
            <article class="card">Card Three</article>
        </section>
    </main>
</div>
```

```css
.dashboard {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 20px;
}

.main {
    min-width: 0;
}

.toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.cards {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );

    gap: 20px;
}
```

Grid handles the dashboard's two-dimensional structure, while Flexbox handles the toolbar's one-dimensional alignment.

# 🗁 Grid Auto Placement

Grid automatically places items when explicit placement is not provided.

For example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}
```

Items are placed sequentially into available cells.

```mermaid
flowchart TD
    A["Start Grid Placement"] --> B["Find Next Available Cell"]
    B --> C["Place Grid Item"]
    C --> D{"More Items?"}
    D -->|Yes| B
    D -->|No| E["Complete Layout"]
```

Automatic placement reduces the need to manually assign grid lines to every item.

# 🗁 Grid Layering and Overlapping

Grid items can occupy the same grid area.

This makes it possible to create overlapping layouts without relying on absolute positioning.

```html
<div class="hero">
    <img src="hero.jpg" alt="Mountain landscape">
    <div class="hero-content">
        <h1>Explore the World</h1>
    </div>
</div>
```

```css
.hero {
    display: grid;
}

.hero img,
.hero-content {
    grid-area: 1 / 1;
}

.hero img {
    width: 100%;
    height: 400px;
    object-fit: cover;
}

.hero-content {
    align-self: end;
    justify-self: start;

    padding: 30px;
    color: white;
}
```

Both elements occupy the same grid area, allowing the content to appear over the image.

Use `z-index` when explicit stacking control is required.

# 🗁 Grid Line Naming

Grid lines can be assigned custom names.

```css
.container {
    display: grid;

    grid-template-columns:
        [sidebar-start] 250px
        [sidebar-end content-start] 1fr
        [content-end];
}
```

Items can reference these named lines.

```css
.sidebar {
    grid-column: sidebar-start / sidebar-end;
}

.main {
    grid-column: content-start / content-end;
}
```

Named lines improve readability in complex grid structures.

**Repeated named lines**

The `repeat()` function can create repeated named grid lines.

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(3, [col-start] 1fr [col-end]);
}
```

Repeated line names can be referenced using their occurrence index when necessary.

# 🗁 Grid Auto Rows and Columns

The `grid-auto-rows` property controls automatically created rows.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: minmax(100px, auto);
}
```

The `grid-auto-columns` property controls automatically created columns.

```css
.container {
    display: grid;
    grid-template-rows: repeat(2, 100px);
    grid-auto-columns: minmax(150px, 1fr);
    grid-auto-flow: column;
}
```

These properties are particularly useful when the number of grid items is dynamic.

# 🗁 Grid Shorthand

The `grid` shorthand combines several grid properties.

It can define explicit tracks, implicit track sizes, and automatic placement behavior.

Example:

```css
.container {
    display: grid;
    grid: auto-flow 100px / repeat(3, 1fr);
}
```

This defines automatic row placement with rows sized at `100px` and three explicit columns.

The `grid` shorthand is powerful but can reset multiple grid-related properties. Use the longhand properties when readability and maintainability are more important than brevity.

# 🗁 Grid and Box Sizing

Grid tracks and items participate in the CSS box model.

Using `border-box` makes declared dimensions include padding and borders.

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.card {
    padding: 20px;
    border: 1px solid #cbd5e1;
}
```

For grid items containing long content, `min-width: 0` may be necessary to prevent their automatic minimum size from causing unexpected overflow.

```css
.grid-item {
    min-width: 0;
}
```

# 🗁 Practical Examples

**Complete website layout**

```html
<div class="page">
    <header class="header">
        Website Header
    </header>

    <nav class="navigation">
        Navigation
    </nav>

    <main class="content">
        Main Content
    </main>

    <aside class="sidebar">
        Sidebar
    </aside>

    <footer class="footer">
        Footer
    </footer>
</div>
```

```css
.page {
    display: grid;

    min-height: 100vh;

    grid-template-areas:
        "header header"
        "navigation navigation"
        "content sidebar"
        "footer footer";

    grid-template-columns: 1fr 280px;
    grid-template-rows: auto auto 1fr auto;

    gap: 16px;
    padding: 16px;
}

.header {
    grid-area: header;
}

.navigation {
    grid-area: navigation;
}

.content {
    grid-area: content;
    min-width: 0;
}

.sidebar {
    grid-area: sidebar;
}

.footer {
    grid-area: footer;
}

@media (max-width: 768px) {
    .page {
        grid-template-areas:
            "header"
            "navigation"
            "content"
            "sidebar"
            "footer";

        grid-template-columns: 1fr;
    }
}
```

**Dashboard cards**

```html
<section class="dashboard">
    <article class="stat-card">Users</article>
    <article class="stat-card">Revenue</article>
    <article class="stat-card">Orders</article>
    <article class="stat-card">Visitors</article>
</section>
```

```css
.dashboard {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );

    gap: 20px;
}

.stat-card {
    padding: 24px;
    background-color: #f1f5f9;
    border-radius: 10px;
}
```

**Image gallery with featured image**

```html
<div class="gallery">
    <img class="featured" src="featured.jpg" alt="Featured landscape">
    <img src="image-2.jpg" alt="Landscape two">
    <img src="image-3.jpg" alt="Landscape three">
    <img src="image-4.jpg" alt="Landscape four">
    <img src="image-5.jpg" alt="Landscape five">
</div>
```

```css
.gallery {
    display: grid;

    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 180px;

    gap: 12px;
}

.gallery img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 8px;
}

.gallery .featured {
    grid-column: span 2;
    grid-row: span 2;
}

@media (max-width: 600px) {
    .gallery {
        grid-template-columns: repeat(2, 1fr);
    }

    .gallery .featured {
        grid-column: span 2;
        grid-row: span 1;
    }
}
```

**Pricing table**

```html
<section class="pricing">
    <article class="plan">
        <h2>Basic</h2>
        <p>$10 / month</p>
        <button>Choose Plan</button>
    </article>

    <article class="plan">
        <h2>Professional</h2>
        <p>$25 / month</p>
        <button>Choose Plan</button>
    </article>

    <article class="plan">
        <h2>Enterprise</h2>
        <p>$50 / month</p>
        <button>Choose Plan</button>
    </article>
</section>
```

```css
.pricing {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(240px, 1fr)
    );

    gap: 24px;
}

.plan {
    display: grid;
    align-content: start;
    gap: 16px;

    padding: 24px;
    border: 1px solid #cbd5e1;
    border-radius: 12px;
}
```

# 🗁 Common Mistakes

* Forgetting to set `display: grid` on the parent element.
* Confusing grid containers with grid items.
* Assuming `grid-template-columns` automatically defines the number of rows.
* Using `fr` without understanding available space and intrinsic sizing constraints.
* Confusing `justify-items` with `justify-content`.
* Confusing `align-items` with `align-content`.
* Expecting `align-content` or `justify-content` to work visibly when the grid already fills the container.
* Forgetting that `gap` does not create outer spacing.
* Creating non-rectangular named grid areas, which are invalid.
* Using dense auto-placement without considering visual and source order.
* Forgetting that implicit tracks can be created automatically.
* Using fixed track dimensions that cause overflow on smaller screens.
* Ignoring the automatic minimum size of grid items.
* Using Grid for every layout when Flexbox would be simpler.
* Overusing shorthand declarations that make complex layouts difficult to understand.

# 🗁 Best Practices

* Use Grid for two-dimensional layouts involving rows and columns.
* Use Flexbox for one-dimensional alignment and distribution.
* Prefer `repeat()` when defining repeated tracks.
* Use `minmax()` to create flexible track sizing.
* Use `auto-fit` and `auto-fill` for responsive collections.
* Use named grid areas for readable page layouts.
* Use `gap` instead of unnecessary margins between grid items.
* Prefer responsive track definitions over fixed widths.
* Use `min-width: 0` when content must shrink inside flexible tracks.
* Keep visual placement consistent with DOM order.
* Use nested grids when components require independent layout structures.
* Use subgrid when nested components need to align with parent tracks.
* Inspect grid overlays in browser developer tools when debugging complex layouts.

# 🗁 Key Takeaways

* CSS Grid is a two-dimensional layout system.
* A grid container is created with `display: grid` or `display: inline-grid`.
* Direct children of a grid container become grid items.
* `grid-template-columns` defines explicit columns.
* `grid-template-rows` defines explicit rows.
* The `fr` unit distributes available flexible space.
* `gap` controls spacing between grid tracks.
* `grid-template-areas` creates named layout regions.
* Grid items can be positioned using grid lines and the `span` keyword.
* `minmax()` controls minimum and maximum track sizes.
* `auto-fit` and `auto-fill` create responsive track patterns.
* `grid-auto-flow` controls automatic item placement.
* `align-items`, `justify-items`, and `place-items` control item alignment.
* `align-content`, `justify-content`, and `place-content` control grid track distribution.
* Subgrid allows nested grids to reuse parent tracks.
* Grid and Flexbox can work together to build maintainable interfaces.

# 🗁 Further Learning

* [MDN — CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
* [MDN — Basic Concepts of Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout)
* [MDN — Grid Template Columns](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns)
* [MDN — Grid Template Rows](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-rows)
* [MDN — Grid Template Areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas)
* [MDN — Grid Auto Flow](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-flow)
* [MDN — Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid)
* [CSS Tricks — A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
* [Grid Garden](https://cssgridgarden.com/) — Interactive CSS Grid practice
