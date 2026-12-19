# CSS Grid Container Properties

The CSS Grid container is the parent element that establishes a grid formatting context. By applying `display: grid` or `display: inline-grid`, an element becomes a grid container, and its direct children become grid items.

Grid container properties control the overall grid structure, including track definitions, spacing, alignment, and the placement of implicit tracks.

# 🗁 Displaying a Grid Container

Use `display: grid` to create a block-level grid container.

```css
.container {
  display: grid;
}
```

Use `display: inline-grid` to create an inline-level grid container.

```css
.container {
  display: inline-grid;
}
```

The primary difference is how the container participates in its parent layout. Both establish a grid formatting context for their children.

# 🗁 Defining Grid Columns

The `grid-template-columns` property defines the number and size of columns in an explicit grid.

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px;
}
```

This creates three columns, each 200 pixels wide.

You can use different units and sizing functions.

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr 2fr;
}
```

* `200px`: fixed-width column.
* `1fr`: one fraction of the available space.
* `2fr`: twice the fractional space allocated to the `1fr` track.

The `fr` unit distributes available space after accounting for fixed-size tracks and other relevant constraints.

# 🗁 Defining Grid Rows

The `grid-template-rows` property defines the size of rows in the explicit grid.

```css
.container {
  display: grid;
  grid-template-rows: 100px 200px 100px;
}
```

This creates three explicit rows with different heights.

You can also use flexible sizing.

```css
.container {
  display: grid;
  grid-template-rows: 100px 1fr 2fr;
  height: 500px;
}
```

Flexible row sizing depends on the available space in the grid container. Without a definite available block size, fractional row tracks may not behave as expected.

# 🗁 The Repeat Function

The `repeat()` function avoids repeating the same track definition manually.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

This creates three equal-width columns.

You can combine repeated tracks with other track definitions.

```css
.container {
  display: grid;
  grid-template-columns: 200px repeat(3, 1fr) 100px;
}
```

You can also repeat multiple track sizes.

```css
.container {
  display: grid;
  grid-template-columns: repeat(2, 100px 1fr);
}
```

This produces four columns:

* `100px`
* `1fr`
* `100px`
* `1fr`

# 🗁 Grid Gap

The `gap` property defines the spacing between grid rows and columns.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```

You can control row and column spacing independently.

```css
.container {
  display: grid;
  row-gap: 20px;
  column-gap: 30px;
}
```

You can also use the longhand properties:

```css
.container {
  grid-row-gap: 20px;
  grid-column-gap: 30px;
}
```

The modern properties `row-gap` and `column-gap` are preferred. The `grid-row-gap` and `grid-column-gap` names are legacy aliases.

# 🗁 Grid Auto Flow

The `grid-auto-flow` property controls how automatically placed grid items are inserted into the grid.

```css
.container {
  display: grid;
  grid-auto-flow: row;
}
```

Available values:

* `row`: places items across rows, creating additional rows when necessary.
* `column`: places items down columns, creating additional columns when necessary.
* `dense`: attempts to fill earlier empty spaces with later items.
* `row dense`: uses row-based placement with dense packing.
* `column dense`: uses column-based placement with dense packing.

Example:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-flow: row;
}
```

With `dense`, smaller items may be placed into earlier gaps.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-flow: row dense;
}
```

Dense packing can change the visual order of items relative to their source order. This is important when designing accessible interfaces.

# 🗁 Implicit Grid Track Sizing

When grid items require additional rows or columns beyond the explicitly defined grid, the browser creates implicit tracks.

The `grid-auto-rows` property controls the size of implicitly created rows.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 150px;
}
```

The `grid-auto-columns` property controls the size of implicitly created columns.

```css
.container {
  display: grid;
  grid-template-rows: repeat(2, 100px);
  grid-auto-columns: 200px;
  grid-auto-flow: column;
}
```

You can use flexible sizing functions for implicit tracks.

```css
.container {
  display: grid;
  grid-auto-rows: minmax(100px, auto);
}
```

This ensures that implicit rows are at least 100 pixels tall but can grow to accommodate their content.

# 🗁 Minimum and Maximum Track Sizing

The `minmax()` function defines a minimum and maximum size for a grid track.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, minmax(150px, 1fr));
}
```

Each column has a minimum size of 150 pixels and can grow to consume available space.

The `min-content` and `max-content` keywords provide content-based sizing.

```css
.container {
  display: grid;
  grid-template-columns: min-content max-content 1fr;
}
```

* `min-content`: uses the smallest size the content can take without avoidable overflow.
* `max-content`: uses the size required to display content without soft wrapping.
* `auto`: uses automatic track sizing based on available space and content constraints.

# 🗁 Auto-Fit and Auto-Fill

The `auto-fit` and `auto-fill` keywords dynamically determine how many repeated tracks can fit into the available space.

**Using auto-fit:**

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

`auto-fit` collapses empty repeated tracks when possible, allowing occupied tracks to expand.

**Using auto-fill:**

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

`auto-fill` preserves empty repeated tracks, maintaining the available grid structure.

Both are useful for responsive layouts without requiring media queries for every screen width.

# 🗁 Grid Container Alignment

Grid container alignment properties control how the grid tracks and grid items are positioned inside the container.

**Aligning the entire grid:**

```css
.container {
  display: grid;
  height: 500px;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(2, 100px);

  justify-content: center;
  align-content: center;
}
```

* `justify-content`: distributes the grid tracks along the inline axis.
* `align-content`: distributes the grid tracks along the block axis.

Common values include:

* `start`
* `end`
* `center`
* `stretch`
* `space-between`
* `space-around`
* `space-evenly`

**Aligning items inside their grid areas:**

```css
.container {
  display: grid;
  justify-items: center;
  align-items: center;
}
```

* `justify-items`: controls inline-axis alignment of grid items.
* `align-items`: controls block-axis alignment of grid items.

The `place-items` shorthand combines both properties.

```css
.container {
  display: grid;
  place-items: center;
}
```

# 🗁 Place Content Shorthand

The `place-content` property combines `align-content` and `justify-content`.

```css
.container {
  display: grid;
  place-content: center;
}
```

You can provide separate values for each axis.

```css
.container {
  display: grid;
  place-content: center space-between;
}
```

The first value applies to `align-content`, and the second applies to `justify-content`.

# 🗁 Grid Shorthand Property

The `grid` shorthand can configure several grid container properties in one declaration.

```css
.container {
  display: grid;
  grid: auto-flow 100px / repeat(3, 1fr);
}
```

This shorthand combines explicit grid definitions and auto-placement configuration.

For most production layouts, using the individual properties is easier to read and maintain.

# 🗁 Practical Example

The following example creates a responsive card layout using several grid container properties.

```html
<div class="container">
  <article class="card">Card One</article>
  <article class="card">Card Two</article>
  <article class="card">Card Three</article>
  <article class="card">Card Four</article>
  <article class="card">Card Five</article>
  <article class="card">Card Six</article>
</div>
```

```css
.container {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(200px, 1fr)
  );

  grid-auto-rows: minmax(150px, auto);

  gap: 20px;

  justify-items: stretch;
  align-items: stretch;
}

.card {
  padding: 20px;
  background-color: #e5e7eb;
  border-radius: 8px;
}
```

This layout automatically adjusts the number of columns according to the available width.

# 🗁 Best Practices

* Use `display: grid` to establish a grid formatting context.
* Prefer `repeat()` for repetitive track definitions.
* Use `fr` for flexible track sizing.
* Use `minmax()` to establish minimum and maximum track sizes.
* Use `auto-fit` for responsive layouts where occupied tracks should expand.
* Use `auto-fill` when preserving empty repeated tracks is useful.
* Use `gap` instead of margins for spacing between grid tracks.
* Use `grid-auto-rows` and `grid-auto-columns` to control implicit tracks.
* Avoid unnecessary fixed dimensions when building responsive layouts.
* Use dense packing carefully because it can change visual placement relative to source order.
* Keep container-level alignment separate from individual grid-item alignment.

# 🗁 Summary

CSS Grid container properties define the structure and behavior of a grid layout.

Important properties include:

| Property | Purpose |
| --- | --- |
| `display` | Establishes a grid container |
| `grid-template-columns` | Defines explicit columns |
| `grid-template-rows` | Defines explicit rows |
| `grid-auto-columns` | Sizes implicit columns |
| `grid-auto-rows` | Sizes implicit rows |
| `grid-auto-flow` | Controls automatic item placement |
| `gap` | Defines spacing between tracks |
| `justify-content` | Aligns tracks along the inline axis |
| `align-content` | Aligns tracks along the block axis |
| `justify-items` | Aligns items along the inline axis |
| `align-items` | Aligns items along the block axis |
| `place-content` | Shorthand for content alignment |
| `place-items` | Shorthand for item alignment |
