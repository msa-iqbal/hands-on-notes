# Tailwind CSS Grid

CSS Grid is a two-dimensional layout system that allows developers to arrange elements into rows and columns.

Unlike Flexbox, which primarily manages items along one dimension, Grid provides simultaneous control over both dimensions.

Tailwind CSS provides utility classes for defining grid containers, columns, rows, gaps, item placement, alignment, and responsive layouts.

Grid is particularly useful for:

* Dashboard layouts.
* Product galleries.
* Image grids.
* Card collections.
* Page layouts.
* Complex responsive interfaces.
* Data visualization layouts.

# 🗁 Understanding CSS Grid

CSS Grid works through two main concepts:

* **Grid container:** The parent element that establishes a grid formatting context.
* **Grid items:** The direct children of the grid container.

To create a Grid container, use the `grid` utility.

```html
<div class="grid">
  <div>Item One</div>
  <div>Item Two</div>
  <div>Item Three</div>
</div>
```

Creating a grid container alone does not define its columns. Without an explicit or implicit track definition, items are placed into a single column.

The equivalent CSS is:

```css
.container {
  display: grid;
}
```

# 🗁 Grid Columns

The `grid-template-columns` property defines the number and size of columns.

Tailwind provides utilities such as:

| Utility | CSS value | Purpose |
| --- | --- | --- |
| `grid-cols-1` | `repeat(1, minmax(0, 1fr))` | One column |
| `grid-cols-2` | `repeat(2, minmax(0, 1fr))` | Two equal columns |
| `grid-cols-3` | `repeat(3, minmax(0, 1fr))` | Three equal columns |
| `grid-cols-4` | `repeat(4, minmax(0, 1fr))` | Four equal columns |
| `grid-cols-6` | `repeat(6, minmax(0, 1fr))` | Six equal columns |
| `grid-cols-12` | `repeat(12, minmax(0, 1fr))` | Twelve equal columns |

**Two-column layout**

```html
<div class="grid grid-cols-2 gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
</div>
```

The items are distributed across two equal-width columns.

**Three-column layout**

```html
<div class="grid grid-cols-3 gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
  <div class="bg-blue-500 p-4">Five</div>
  <div class="bg-blue-600 p-4">Six</div>
</div>
```

The items automatically flow into additional rows when necessary.

# 🗁 Grid Rows

The `grid-template-rows` property defines the size and number of explicitly defined rows.

Tailwind provides utilities such as:

* `grid-rows-1`
* `grid-rows-2`
* `grid-rows-3`
* `grid-rows-4`
* `grid-rows-6`
* `grid-rows-none`
* `grid-rows-subgrid`

Example:

```html
<div class="grid grid-rows-3 gap-4">
  <div class="bg-blue-100 p-4">Row One</div>
  <div class="bg-blue-200 p-4">Row Two</div>
  <div class="bg-blue-300 p-4">Row Three</div>
</div>
```

Grid items are placed into the available rows according to the automatic placement algorithm.

Additional items can create implicit rows when the explicitly defined grid is filled.

# 🗁 Grid Template Columns with Arbitrary Values

Sometimes predefined column utilities are insufficient.

Tailwind supports arbitrary values using square bracket notation.

```html
<div class="grid grid-cols-[200px_1fr] gap-4">
  <aside class="bg-gray-100 p-4">
    Sidebar
  </aside>

  <main class="bg-blue-100 p-4">
    Main Content
  </main>
</div>
```

The layout creates:

* A fixed-width sidebar of `200px`.
* A flexible main column occupying the remaining space.

Another example:

```html
<div class="grid grid-cols-[1fr_2fr_1fr] gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
</div>
```

The middle column receives twice the available fractional space of either outer column.

Arbitrary values are useful when implementing custom design requirements.

# 🗁 Grid Column Span

The `grid-column` property controls how many columns an item occupies.

Tailwind provides utilities such as:

* `col-span-1`
* `col-span-2`
* `col-span-3`
* `col-span-4`
* `col-span-full`
* `col-auto`

Example:

```html
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 bg-blue-100 p-4">
    Wide Item
  </div>

  <div class="bg-blue-200 p-4">
    Normal Item
  </div>

  <div class="bg-blue-300 p-4">
    Normal Item
  </div>

  <div class="col-span-2 bg-blue-400 p-4">
    Wide Item
  </div>
</div>
```

The first and last items occupy two columns each.

**Full-width item**

```html
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-full bg-blue-100 p-4">
    Full Width Header
  </div>

  <div class="bg-blue-200 p-4">One</div>
  <div class="bg-blue-300 p-4">Two</div>
  <div class="bg-blue-400 p-4">Three</div>
</div>
```

`col-span-full` makes an item span the entire grid column range.

# 🗁 Grid Row Span

The `grid-row` property controls how many rows an item occupies.

Tailwind provides utilities such as:

* `row-span-1`
* `row-span-2`
* `row-span-3`
* `row-span-4`
* `row-span-full`
* `row-auto`

Example:

```html
<div class="grid grid-cols-3 grid-rows-2 gap-4">
  <div class="row-span-2 bg-blue-100 p-4">
    Tall Item
  </div>

  <div class="bg-blue-200 p-4">Item Two</div>
  <div class="bg-blue-300 p-4">Item Three</div>
  <div class="bg-blue-400 p-4">Item Four</div>
  <div class="bg-blue-500 p-4">Item Five</div>
</div>
```

The first item spans two rows.

# 🗁 Grid Column and Row Placement

Grid items can be positioned using grid lines rather than only specifying their span.

Useful Tailwind utilities include:

* `col-start-*`
* `col-end-*`
* `row-start-*`
* `row-end-*`

Example:

```html
<div class="grid grid-cols-4 grid-rows-3 gap-4">
  <div class="col-start-1 col-end-3 row-start-1 row-end-3 bg-blue-100 p-4">
    Main Area
  </div>

  <div class="col-start-3 col-end-5 row-start-1 bg-blue-200 p-4">
    Top Right
  </div>

  <div class="col-start-3 col-end-5 row-start-2 row-end-4 bg-blue-300 p-4">
    Right Area
  </div>

  <div class="col-start-1 col-end-3 row-start-3 bg-blue-400 p-4">
    Bottom Area
  </div>
</div>
```

This creates a custom arrangement by explicitly controlling grid line positions.

# 🗁 Grid Auto Flow

The `grid-auto-flow` property controls how automatically placed items are inserted into the grid.

Tailwind provides:

| Utility | CSS value | Behavior |
| --- | --- | --- |
| `grid-flow-row` | `row` | Fill rows before moving to another row |
| `grid-flow-col` | `column` | Fill columns before moving to another column |
| `grid-flow-dense` | `dense` | Allow later items to fill earlier available gaps |
| `grid-flow-row-dense` | `row dense` | Row-based dense placement |
| `grid-flow-col-dense` | `column dense` | Column-based dense placement |

Example:

```html
<div class="grid grid-flow-row grid-cols-3 gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
  <div class="bg-blue-500 p-4">Five</div>
</div>
```

The items are placed row by row.

**Dense placement**

```html
<div class="grid grid-flow-row-dense grid-cols-3 gap-4">
  <div class="col-span-2 bg-blue-100 p-4">Wide One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="col-span-2 bg-blue-400 p-4">Wide Two</div>
  <div class="bg-blue-500 p-4">Five</div>
</div>
```

Dense placement can fill earlier empty grid spaces with later items.

However, dense placement may change the visual order relative to the DOM order. Use it carefully when preserving a predictable reading and keyboard navigation sequence matters.

# 🗁 Grid Auto Columns and Rows

Explicit grid tracks are defined through `grid-template-columns` and `grid-template-rows`.

Implicit tracks are created automatically when items are placed outside the explicitly defined grid.

Tailwind provides:

**Auto columns**

* `auto-cols-auto`
* `auto-cols-min`
* `auto-cols-max`
* `auto-cols-fr`

**Auto rows**

* `auto-rows-auto`
* `auto-rows-min`
* `auto-rows-max`
* `auto-rows-fr`

Example:

```html
<div class="grid grid-flow-col auto-cols-fr gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
</div>
```

The automatically created columns share the available fractional space.

# 🗁 Gap Utilities

Gap utilities control the spacing between grid tracks.

| Utility | Purpose |
| --- | --- |
| `gap-2` | Gap between rows and columns |
| `gap-4` | Gap between rows and columns |
| `gap-6` | Gap between rows and columns |
| `gap-x-4` | Horizontal gap |
| `gap-y-4` | Vertical gap |

Example:

```html
<div class="grid grid-cols-3 gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
  <div class="bg-blue-500 p-4">Five</div>
  <div class="bg-blue-600 p-4">Six</div>
</div>
```

You can control each direction independently:

```html
<div class="grid grid-cols-3 gap-x-8 gap-y-4">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
  <div>Four</div>
  <div>Five</div>
  <div>Six</div>
</div>
```

# 🗁 Justify Items

The `justify-items` property controls the alignment of grid items along the inline axis within their grid areas.

Tailwind provides:

| Utility | CSS value |
| --- | --- |
| `justify-items-start` | `start` |
| `justify-items-end` | `end` |
| `justify-items-center` | `center` |
| `justify-items-stretch` | `stretch` |

Example:

```html
<div class="grid grid-cols-2 justify-items-center gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-4">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
  <div class="bg-blue-400 p-4">Four</div>
</div>
```

Each item is centered inside its grid area rather than stretching to fill it.

# 🗁 Align Items

The `align-items` property controls the alignment of grid items along the block axis within their grid areas.

Tailwind provides:

* `items-start`
* `items-end`
* `items-center`
* `items-baseline`
* `items-stretch`

Example:

```html
<div class="grid grid-cols-3 items-center gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-200 p-8">Two</div>
  <div class="bg-blue-300 p-4">Three</div>
</div>
```

The items are centered along the block axis of their grid areas.

# 🗁 Place Items

The `place-items` property combines `align-items` and `justify-items`.

Tailwind provides:

* `place-items-start`
* `place-items-end`
* `place-items-center`
* `place-items-stretch`

Example:

```html
<div class="grid grid-cols-2 place-items-center gap-4">
  <div class="size-24 bg-blue-100">One</div>
  <div class="size-24 bg-blue-200">Two</div>
  <div class="size-24 bg-blue-300">Three</div>
  <div class="size-24 bg-blue-400">Four</div>
</div>
```

Both alignment directions are controlled using a single utility.

# 🗁 Justify Content and Align Content

These properties control the placement of the entire grid track collection inside the grid container when there is extra space.

**Justify content**

Controls distribution along the inline axis.

Common utilities:

* `justify-start`
* `justify-end`
* `justify-center`
* `justify-between`
* `justify-around`
* `justify-evenly`
* `justify-stretch`

**Align content**

Controls distribution along the block axis.

Common utilities:

* `content-start`
* `content-end`
* `content-center`
* `content-between`
* `content-around`
* `content-evenly`
* `content-stretch`

Example:

```html
<div class="grid h-80 grid-cols-2 content-center justify-center gap-4 bg-gray-100">
  <div class="w-32 bg-blue-100 p-4">One</div>
  <div class="w-32 bg-blue-200 p-4">Two</div>
  <div class="w-32 bg-blue-300 p-4">Three</div>
  <div class="w-32 bg-blue-400 p-4">Four</div>
</div>
```

The grid tracks are positioned around the center of the available container space.

# 🗁 Place Content

The `place-content` property combines `align-content` and `justify-content`.

Common Tailwind utilities include:

* `place-content-center`
* `place-content-start`
* `place-content-end`
* `place-content-between`
* `place-content-around`
* `place-content-evenly`
* `place-content-stretch`

Example:

```html
<div class="grid h-80 grid-cols-2 place-content-center gap-4 bg-gray-100">
  <div class="w-32 bg-blue-100 p-4">One</div>
  <div class="w-32 bg-blue-200 p-4">Two</div>
  <div class="w-32 bg-blue-300 p-4">Three</div>
  <div class="w-32 bg-blue-400 p-4">Four</div>
</div>
```

This centers the complete grid track collection along both axes.

# 🗁 Individual Grid Item Alignment

Sometimes one grid item needs different alignment from the others.

Tailwind provides:

**Justify self**

* `justify-self-auto`
* `justify-self-start`
* `justify-self-end`
* `justify-self-center`
* `justify-self-stretch`

**Align self**

* `self-auto`
* `self-start`
* `self-end`
* `self-center`
* `self-stretch`
* `self-baseline`

**Place self**

* `place-self-auto`
* `place-self-start`
* `place-self-end`
* `place-self-center`
* `place-self-stretch`

Example:

```html
<div class="grid grid-cols-2 gap-4">
  <div class="bg-blue-100 p-4">Normal</div>

  <div class="justify-self-end bg-blue-200 p-4">
    Aligned Right
  </div>

  <div class="self-center bg-blue-300 p-4">
    Aligned Center
  </div>

  <div class="place-self-center bg-blue-400 p-4">
    Centered Both Ways
  </div>
</div>
```

These utilities override the corresponding container-level alignment for individual items.

# 🗁 Responsive Grid Layouts

Tailwind responsive modifiers allow grid layouts to adapt to different screen sizes.

Example:

```html
<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
  <div class="rounded-lg bg-blue-100 p-6">Card One</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Two</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Three</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Four</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Five</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Six</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Seven</div>
  <div class="rounded-lg bg-blue-100 p-6">Card Eight</div>
</div>
```

The layout changes as follows:

| Screen size | Columns |
| --- | ---: |
| Default | 1 |
| `sm` and above | 2 |
| `lg` and above | 3 |
| `xl` and above | 4 |

Tailwind's default breakpoints are mobile-first. A responsive modifier applies at its breakpoint and above.

# 🗁 Auto-Fit and Auto-Fill Layouts

CSS Grid provides `auto-fit` and `auto-fill` for creating responsive grids without explicitly defining a different column count at every breakpoint.

Tailwind supports these through arbitrary grid template values.

**Auto-fit**

```html
<div class="grid grid-cols-[repeat(auto-fit,minmax(220px,1fr))] gap-4">
  <div class="bg-blue-100 p-6">Card One</div>
  <div class="bg-blue-200 p-6">Card Two</div>
  <div class="bg-blue-300 p-6">Card Three</div>
  <div class="bg-blue-400 p-6">Card Four</div>
</div>
```

`auto-fit` creates as many columns as can fit and collapses unused empty tracks, allowing existing tracks to expand.

**Auto-fill**

```html
<div class="grid grid-cols-[repeat(auto-fill,minmax(220px,1fr))] gap-4">
  <div class="bg-blue-100 p-6">Card One</div>
  <div class="bg-blue-200 p-6">Card Two</div>
  <div class="bg-blue-300 p-6">Card Three</div>
</div>
```

`auto-fill` preserves empty tracks when additional columns could fit.

The difference becomes noticeable when there are fewer items than available columns:

* `auto-fit` collapses empty tracks.
* `auto-fill` preserves empty tracks.

Both approaches are useful for responsive card galleries.

# 🗁 Grid Areas

CSS Grid supports named areas through the `grid-template-areas` property.

Tailwind does not provide a dedicated named-area utility for every possible layout, but arbitrary properties allow you to define grid areas directly.

Example:

```html
<div class="grid grid-cols-1 gap-4 [grid-template-areas:'header''sidebar''main''footer'] md:grid-cols-[200px_1fr] md:[grid-template-areas:'header_header''sidebar_main''footer_footer']">
  <header class="[grid-area:header] bg-blue-100 p-4">
    Header
  </header>

  <aside class="[grid-area:sidebar] bg-blue-200 p-4">
    Sidebar
  </aside>

  <main class="[grid-area:main] bg-blue-300 p-4">
    Main Content
  </main>

  <footer class="[grid-area:footer] bg-blue-400 p-4">
    Footer
  </footer>
</div>
```

Named grid areas can make complex page layouts easier to understand.

# 🗁 Subgrid

Subgrid allows a nested grid to inherit the track sizing of its parent grid.

This is useful when nested components need to align with the same columns or rows as surrounding content.

Tailwind provides:

* `grid-cols-subgrid`
* `grid-rows-subgrid`

Example:

```html
<div class="grid grid-cols-3 gap-4">
  <article class="col-span-3 grid grid-cols-subgrid gap-4">
    <h2 class="bg-blue-100 p-4">Title</h2>
    <p class="col-span-2 bg-blue-200 p-4">
      Description aligned with the parent grid.
    </p>
  </article>
</div>
```

The nested grid inherits the parent grid's column tracks across the area occupied by the article.

Subgrid is useful for aligning repeated components with shared layouts.

# 🗁 Practical Grid Layout Patterns

**Dashboard layout**

```html
<div class="grid min-h-screen grid-cols-1 md:grid-cols-[240px_1fr]">
  <aside class="bg-gray-900 p-6 text-white">
    Sidebar
  </aside>

  <main class="min-w-0 p-6">
    <h1 class="text-2xl font-bold">Dashboard</h1>

    <div class="mt-6 grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <div class="rounded-lg bg-blue-100 p-6">Users</div>
      <div class="rounded-lg bg-blue-100 p-6">Revenue</div>
      <div class="rounded-lg bg-blue-100 p-6">Orders</div>
      <div class="rounded-lg bg-blue-100 p-6">Growth</div>
    </div>
  </main>
</div>
```

**Product gallery**

```html
<div class="grid grid-cols-[repeat(auto-fit,minmax(220px,1fr))] gap-6">
  <article class="rounded-xl border p-4">
    <img src="/images/product-1.jpg" alt="Product One" class="aspect-square w-full object-cover" />
    <h2 class="mt-3 font-bold">Product One</h2>
    <p class="text-gray-600">$25.00</p>
  </article>

  <article class="rounded-xl border p-4">
    <img src="/images/product-2.jpg" alt="Product Two" class="aspect-square w-full object-cover" />
    <h2 class="mt-3 font-bold">Product Two</h2>
    <p class="text-gray-600">$35.00</p>
  </article>

  <article class="rounded-xl border p-4">
    <img src="/images/product-3.jpg" alt="Product Three" class="aspect-square w-full object-cover" />
    <h2 class="mt-3 font-bold">Product Three</h2>
    <p class="text-gray-600">$45.00</p>
  </article>
</div>
```

**Asymmetric image gallery**

```html
<div class="grid grid-cols-2 gap-4 md:grid-cols-4">
  <img
    src="/images/gallery-1.jpg"
    alt="Gallery image one"
    class="col-span-2 row-span-2 size-full rounded-lg object-cover"
  />

  <img
    src="/images/gallery-2.jpg"
    alt="Gallery image two"
    class="aspect-square size-full rounded-lg object-cover"
  />

  <img
    src="/images/gallery-3.jpg"
    alt="Gallery image three"
    class="aspect-square size-full rounded-lg object-cover"
  />

  <img
    src="/images/gallery-4.jpg"
    alt="Gallery image four"
    class="col-span-2 aspect-video size-full rounded-lg object-cover"
  />
</div>
```

**Feature section**

```html
<section class="grid grid-cols-1 items-center gap-8 md:grid-cols-2">
  <div>
    <h2 class="text-3xl font-bold">
      Build Better Interfaces
    </h2>

    <p class="mt-4 text-gray-600">
      Create responsive interfaces with flexible and reusable layouts.
    </p>

    <button class="mt-6 rounded-lg bg-blue-600 px-6 py-3 text-white">
      Get Started
    </button>
  </div>

  <div class="rounded-xl bg-blue-100 p-12">
    Illustration or Image
  </div>
</section>
```

# 🗁 Flexbox vs Grid: Choosing the Right Tool

Choosing between Flexbox and Grid depends on the structure of the layout.

Use Flexbox when:

* Elements follow a primary row or column.
* You need flexible distribution of available space.
* You are building navigation bars or toolbars.
* Content size should influence the layout naturally.
* You need simple one-dimensional alignment.

Use Grid when:

* You need coordinated rows and columns.
* You are building dashboards or page layouts.
* Items need to span multiple tracks.
* You need precise two-dimensional placement.
* You want responsive galleries with automatic column sizing.

You do not need to choose only one. A Grid container can contain Flexbox components, and a Flexbox container can contain Grid components.

# 🗁 Common Grid Problems

**Grid items are overflowing**

Grid tracks can have minimum sizing constraints based on their contents.

Use `minmax(0, 1fr)` when you need flexible columns that can shrink below their automatic minimum size.

```html
<div class="grid grid-cols-[minmax(0,1fr)_240px] gap-4">
  <main class="min-w-0 overflow-hidden">
    Main content
  </main>

  <aside>Sidebar</aside>
</div>
```

**Columns are not responsive**

A fixed column count may not work well on narrow screens.

Use responsive modifiers:

```html
<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

**Items have unexpected heights**

Grid rows may stretch to accommodate the tallest item in a shared row.

Use alignment utilities or explicit row sizing when the design requires different behavior.

**Items appear in unexpected positions**

Check:

* `grid-cols-*`
* `grid-rows-*`
* `col-span-*`
* `row-span-*`
* `col-start-*`
* `row-start-*`
* `grid-flow-*`

These utilities determine how grid items are placed.

**Content creates unexpectedly wide columns**

Consider using `minmax(0, 1fr)` or `min-w-0` to control minimum sizing.

# 🗁 Best Practices

* Use Grid for layouts that need control over both rows and columns.
* Use `grid-cols-*` to define column structures.
* Use `grid-rows-*` when explicit row definitions are necessary.
* Use `gap-*` instead of unnecessary margins between grid items.
* Use `col-span-*` and `row-span-*` for items that occupy multiple tracks.
* Use responsive modifiers to adapt layouts to different screen sizes.
* Use `auto-fit` and `minmax()` for flexible responsive galleries.
* Use `minmax(0, 1fr)` when content should not force columns beyond their intended size.
* Use named grid areas when they improve the readability of complex layouts.
* Use subgrid when nested layouts need to align with parent tracks.
* Preserve meaningful DOM order and avoid visual arrangements that confuse keyboard navigation.
* Prefer Flexbox for simpler one-dimensional component layouts.

# 🗁 Practical Exercise

Build a responsive admin dashboard using CSS Grid.

Requirements:

* Create a sidebar and main content area.
* Use a fixed-width sidebar on larger screens.
* Stack the sidebar above the main content on smaller screens.
* Create four statistic cards.
* Display the statistic cards in one column on mobile, two columns on medium screens, and four columns on larger screens.
* Create a two-column content section for a chart and recent activity.
* Use `gap-*` for consistent spacing.
* Use `min-w-0` where flexible content needs to shrink.

Suggested structure:

```html
<div class="grid min-h-screen grid-cols-1 md:grid-cols-[240px_minmax(0,1fr)]">
  <aside class="bg-gray-900 p-6 text-white">
    <h2 class="text-xl font-bold">Admin Panel</h2>

    <nav class="mt-6 grid gap-4">
      <a href="#">Overview</a>
      <a href="#">Analytics</a>
      <a href="#">Users</a>
      <a href="#">Settings</a>
    </nav>
  </aside>

  <main class="min-w-0 p-6">
    <h1 class="text-2xl font-bold">Dashboard</h1>

    <section class="mt-6 grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <div class="rounded-lg bg-blue-100 p-6">Total Users</div>
      <div class="rounded-lg bg-green-100 p-6">Revenue</div>
      <div class="rounded-lg bg-yellow-100 p-6">Orders</div>
      <div class="rounded-lg bg-purple-100 p-6">Growth</div>
    </section>

    <section class="mt-6 grid grid-cols-1 gap-6 lg:grid-cols-2">
      <div class="rounded-lg border p-6">
        Analytics Chart
      </div>

      <div class="rounded-lg border p-6">
        Recent Activity
      </div>
    </section>
  </main>
</div>
```

Experiment with different column counts, track sizes, spans, and responsive breakpoints.

# 🗁 Official Documentation

* [Grid Template Columns](https://tailwindcss.com/docs/grid-template-columns)
* [Grid Template Rows](https://tailwindcss.com/docs/grid-template-rows)
* [Grid Column](https://tailwindcss.com/docs/grid-column)
* [Grid Row](https://tailwindcss.com/docs/grid-row)
* [Grid Auto Flow](https://tailwindcss.com/docs/grid-auto-flow)
* [Grid Auto Columns](https://tailwindcss.com/docs/grid-auto-columns)
* [Grid Auto Rows](https://tailwindcss.com/docs/grid-auto-rows)
* [Gap](https://tailwindcss.com/docs/gap)
* [Justify Items](https://tailwindcss.com/docs/justify-items)
* [Align Items](https://tailwindcss.com/docs/align-items)
* [Place Items](https://tailwindcss.com/docs/place-items)
* [Grid Template Areas](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Grid_template_areas)
* [Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid)

# 🗁 Key Takeaways

* CSS Grid is a two-dimensional layout system.
* `grid` creates a Grid container.
* `grid-cols-*` defines columns.
* `grid-rows-*` defines rows.
* `col-span-*` and `row-span-*` allow items to occupy multiple tracks.
* `grid-flow-*` controls automatic item placement.
* `gap-*` controls spacing between tracks.
* `justify-items` and `align-items` control individual item alignment within grid areas.
* `justify-content` and `align-content` control the grid track collection.
* `auto-fit`, `auto-fill`, and `minmax()` help create flexible responsive layouts.
* Subgrid helps nested layouts align with parent grid tracks.
* Grid and Flexbox work together to build complex interfaces.
