# CSS Grid Items

Grid items are the direct children of a grid container. CSS Grid provides several properties to control their placement, size, alignment, and behavior within the grid.

Grid item properties allow developers to position elements precisely without relying on traditional layout techniques such as floats or complex positioning.

# 🗁 Understanding Grid Items

An element becomes a grid item when its parent establishes a grid formatting context using `display: grid` or `display: inline-grid`.

```html
<div class="container">
  <div class="item">Item One</div>
  <div class="item">Item Two</div>
  <div class="item">Item Three</div>
</div>
```

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```

The three direct child elements become grid items.

Nested elements inside a grid item do not automatically become grid items of the outer grid.

# 🗁 Grid Column Placement

The `grid-column-start` and `grid-column-end` properties control the starting and ending grid lines of an item along the column axis.

```css
.item {
  grid-column-start: 1;
  grid-column-end: 3;
}
```

This places the item between column lines 1 and 3, allowing it to occupy two column tracks.

The `grid-column` shorthand combines both properties.

```css
.item {
  grid-column: 1 / 3;
}
```

You can also use the `span` keyword to specify how many tracks an item should occupy.

```css
.item {
  grid-column: span 2;
}
```

This makes the item span two columns from its automatically determined placement position.

# 🗁 Grid Row Placement

The `grid-row-start` and `grid-row-end` properties control an item's position along the row axis.

```css
.item {
  grid-row-start: 1;
  grid-row-end: 3;
}
```

This makes the item occupy two row tracks.

The `grid-row` shorthand combines both properties.

```css
.item {
  grid-row: 1 / 3;
}
```

You can also use `span`.

```css
.item {
  grid-row: span 2;
}
```

This allows an item to span two rows.

# 🗁 Grid Area Shorthand

The `grid-area` property can specify an item's row and column placement.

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

This example places the item from row line 1 to row line 3 and column line 1 to column line 3.

The property can also reference a named grid area.

```css
.container {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar content";
}

.header {
  grid-area: header;
}
```

Named grid areas are useful for creating readable page layouts.

# 🗁 Named Grid Lines

Grid lines can be assigned custom names in the grid container.

```css
.container {
  display: grid;

  grid-template-columns:
    [sidebar-start] 250px
    [sidebar-end content-start] 1fr
    [content-end];
}
```

Grid items can reference these names.

```css
.sidebar {
  grid-column: sidebar-start / sidebar-end;
}

.content {
  grid-column: content-start / content-end;
}
```

Named lines make complex grid structures easier to understand and maintain.

# 🗁 Grid Item Alignment

Grid item alignment properties control how individual items are positioned inside their assigned grid areas.

**Aligning an individual item along the inline axis:**

```css
.item {
  justify-self: center;
}
```

**Aligning an individual item along the block axis:**

```css
.item {
  align-self: center;
}
```

Common alignment values include:

* `start`
* `end`
* `center`
* `stretch`
* `self-start`
* `self-end`

The `place-self` shorthand combines `align-self` and `justify-self`.

```css
.item {
  place-self: center;
}
```

You can also specify separate values.

```css
.item {
  place-self: center end;
}
```

The first value controls block-axis alignment, and the second controls inline-axis alignment.

# 🗁 Grid Item Order

The `order` property controls the visual ordering of grid items.

```css
.item:first-child {
  order: 2;
}

.item:last-child {
  order: 1;
}
```

Items with lower `order` values are placed before items with higher values. Items with the same order value follow their source order.

The default value is `0`.

Although `order` changes visual placement, it does not change the underlying DOM order or keyboard navigation order.

# 🗁 Grid Item Layering

Grid items can overlap when they occupy the same grid area or when their placement ranges intersect.

The `z-index` property controls their stacking order.

```css
.item-one {
  grid-column: 1 / 3;
  grid-row: 1 / 3;
  z-index: 2;
}

.item-two {
  grid-column: 2 / 4;
  grid-row: 2 / 4;
  z-index: 1;
}
```

The item with the higher stacking order appears above the other item when their painted areas overlap.

Grid items can use `z-index` even when their `position` is `static`.

# 🗁 Controlling Item Size

Grid items can have their own width and height constraints.

```css
.item {
  width: 200px;
  height: 150px;
}
```

You can also use minimum and maximum dimensions.

```css
.item {
  min-width: 150px;
  max-width: 300px;

  min-height: 100px;
  max-height: 250px;
}
```

However, the final size of a grid item depends on both its own sizing properties and the constraints imposed by its grid area.

The `min-width`, `max-width`, `min-height`, and `max-height` properties can help prevent unwanted shrinking or excessive expansion.

# 🗁 Min-Width and Grid Overflow

Grid items have an automatic minimum size in certain circumstances. This can cause content to prevent a track from shrinking as expected.

Consider a grid with a long piece of text:

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr;
}
```

If the second item contains long unbreakable content, it may cause horizontal overflow.

A common solution is to allow the grid item to shrink below its automatic minimum size.

```css
.content {
  min-width: 0;
}
```

You can also use `minmax(0, 1fr)` on the grid track.

```css
.container {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr);
}
```

For vertical layouts, `min-height: 0` can solve similar problems involving constrained grid areas and overflowing content.

# 🗁 Practical Example

The following example demonstrates column spanning, row spanning, alignment, and layering.

```html
<div class="container">
  <div class="item header">Header</div>
  <div class="item sidebar">Sidebar</div>
  <div class="item content">Main Content</div>
  <div class="item extra">Extra Content</div>
  <div class="item footer">Footer</div>
</div>
```

```css
.container {
  display: grid;

  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 120px);

  gap: 15px;
}

.item {
  padding: 20px;
  background-color: #e5e7eb;
  border-radius: 8px;
}

.header {
  grid-column: 1 / 4;
}

.sidebar {
  grid-row: 2 / 4;
}

.content {
  grid-column: 2 / 4;
}

.extra {
  grid-column: 2 / 3;
}

.footer {
  grid-column: 3 / 4;
}
```

The header spans all three columns, the sidebar spans two rows, and the remaining items occupy their assigned grid positions.

# 🗁 Best Practices

* Use `grid-column` and `grid-row` for explicit item placement.
* Prefer `span` when the exact ending grid line is unnecessary.
* Use named grid lines or grid areas for complex layouts.
* Use `justify-self` and `align-self` when an individual item needs different alignment from other items.
* Use `place-self` when both alignment axes need to be configured together.
* Use `z-index` to control overlapping grid items.
* Use `min-width: 0` when long content prevents a grid item from shrinking.
* Avoid excessive explicit positioning when automatic placement can produce a simpler layout.
* Preserve meaningful DOM order for accessibility and keyboard navigation.
* Test overlapping and spanning layouts at different viewport sizes.

# 🗁 Summary

| Property | Purpose |
| --- | --- |
| `grid-column-start` | Defines the starting column line |
| `grid-column-end` | Defines the ending column line |
| `grid-column` | Shorthand for column placement |
| `grid-row-start` | Defines the starting row line |
| `grid-row-end` | Defines the ending row line |
| `grid-row` | Shorthand for row placement |
| `grid-area` | Defines grid area placement |
| `justify-self` | Aligns an item along the inline axis |
| `align-self` | Aligns an item along the block axis |
| `place-self` | Shorthand for individual item alignment |
| `order` | Controls visual ordering |
| `z-index` | Controls stacking order |
