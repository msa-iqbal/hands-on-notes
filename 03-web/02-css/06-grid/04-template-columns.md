# CSS Grid Template Columns

The `grid-template-columns` property defines the number, size, and structure of columns in a CSS Grid container.

It is one of the most important CSS Grid properties because it determines how available horizontal space is divided between grid tracks.

You can create fixed-width columns, flexible columns, responsive columns, and complex column structures using different CSS sizing units and functions.

# 🗁 Basic Syntax

```css
.container {
  display: grid;
  grid-template-columns: value;
}
```

The property accepts one or more track-size values.

```css
.container {
  display: grid;
  grid-template-columns: 200px 300px 200px;
}
```

This creates three columns:

* First column: `200px`
* Second column: `300px`
* Third column: `200px`

# 🗁 Fixed-Width Columns

Fixed-width columns use absolute CSS units such as `px`, `rem`, or other valid length units.

```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px;
}
```

All three columns have a fixed width of 200 pixels.

You can define columns with different widths.

```css
.container {
  display: grid;
  grid-template-columns: 150px 250px 350px;
}
```

Fixed-width columns are useful when a layout requires predictable dimensions, such as sidebars or navigation panels.

However, they may cause horizontal overflow on smaller screens if the total width exceeds the available space.

# 🗁 Fractional Unit (fr)

The `fr` unit represents a fraction of the available space in a grid container.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

This creates three equally sized columns.

You can use different fractional values.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
}
```

The available space is distributed in a ratio of `1:2:1`.

The middle column receives twice as much fractional space as either outer column.

You can combine fixed and flexible columns.

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr 100px;
}
```

The first and third columns have fixed widths. The middle column receives the remaining available space.

# 🗁 Repeat Function

The `repeat()` function simplifies repetitive column definitions.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

This is equivalent to:

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

You can repeat fixed-width columns.

```css
.container {
  display: grid;
  grid-template-columns: repeat(4, 200px);
}
```

You can also combine repeated and non-repeated columns.

```css
.container {
  display: grid;
  grid-template-columns: 250px repeat(3, 1fr) 150px;
}
```

This creates a fixed sidebar, three flexible columns, and a fixed final column.

# 🗁 Minimum and Maximum Track Sizing

The `minmax()` function defines the minimum and maximum size of a grid track.

```css
.container {
  display: grid;
  grid-template-columns: minmax(200px, 1fr) 300px;
}
```

The first column has a minimum size of 200 pixels and can grow to consume available space.

The second column has a fixed width of 300 pixels.

You can combine `minmax()` with `repeat()`.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, minmax(150px, 1fr));
}
```

Each column has a minimum width of 150 pixels and can expand to share available space.

You can also use intrinsic sizing keywords.

```css
.container {
  display: grid;
  grid-template-columns: minmax(min-content, 1fr) max-content;
}
```

Common sizing values include:

* `min-content`: the minimum size required by the content.
* `max-content`: the maximum content-based size without soft wrapping.
* `auto`: automatic sizing based on the grid layout algorithm.
* `minmax()`: defines a minimum and maximum track size.

# 🗁 Auto-Fit

The `auto-fit` keyword automatically creates as many repeated columns as can fit in the available space.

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

The browser calculates how many columns can fit based on the available width and the minimum track size.

Empty repeated tracks are collapsed when possible, allowing occupied tracks to expand.

This is particularly useful for responsive card layouts.

# 🗁 Auto-Fill

The `auto-fill` keyword also creates as many repeated columns as can fit in the available space.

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

Unlike `auto-fit`, `auto-fill` preserves empty repeated tracks.

This can leave empty spaces in the layout when there are fewer items than available columns.

# 🗁 Auto-Fit vs Auto-Fill

Both keywords dynamically calculate the number of repeated tracks.

| Feature | auto-fit | auto-fill |
| --- | --- | --- |
| Calculates available columns | Yes | Yes |
| Collapses empty tracks | Yes | No |
| Expands occupied tracks | Yes, when space is available | Not into preserved empty tracks |
| Useful for responsive cards | Yes | Yes |
| Preserves empty track positions | No | Yes |

Example using `auto-fit`:

```css
.container {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(200px, 1fr)
  );
}
```

Example using `auto-fill`:

```css
.container {
  display: grid;
  grid-template-columns: repeat(
    auto-fill,
    minmax(200px, 1fr)
  );
}
```

Use `auto-fit` when you want existing items to expand and fill available space.

Use `auto-fill` when preserving the repeated column structure is important.

# 🗁 Combining Different Column Sizes

You can combine fixed sizes, fractional units, and sizing functions in one declaration.

```css
.container {
  display: grid;
  grid-template-columns:
    200px
    minmax(250px, 1fr)
    150px;
}
```

This creates:

* A fixed 200-pixel column.
* A flexible column with a minimum width of 250 pixels.
* A fixed 150-pixel column.

This approach is useful for application layouts containing sidebars, main content, and secondary panels.

# 🗁 Named Grid Lines

You can assign custom names to grid column lines.

```css
.container {
  display: grid;

  grid-template-columns:
    [sidebar-start] 250px
    [sidebar-end content-start] 1fr
    [content-end];
}
```

Grid items can use these names for placement.

```css
.sidebar {
  grid-column: sidebar-start / sidebar-end;
}

.content {
  grid-column: content-start / content-end;
}
```

Named grid lines improve readability in complex grid layouts.

You can also assign multiple names to the same grid line.

```css
.container {
  display: grid;
  grid-template-columns:
    [start] 200px
    [middle content-start] 1fr
    [end];
}
```

# 🗁 Using the min() and max() Functions

CSS sizing functions can also be used inside grid track definitions.

The `min()` function selects the smallest value from its arguments.

```css
.container {
  display: grid;
  grid-template-columns: min(50%, 400px) 1fr;
}
```

The first column cannot exceed 400 pixels or 50% of the containing block, whichever is smaller.

The `max()` function selects the largest value.

```css
.container {
  display: grid;
  grid-template-columns: max(200px, 30%) 1fr;
}
```

The first column uses at least 200 pixels or 30% of the containing block, whichever is larger.

# 🗁 Responsive Column Layout

CSS Grid can create responsive layouts without requiring multiple media queries.

```css
.container {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );

  gap: 20px;
}
```

This layout:

* Creates as many columns as the available space allows.
* Keeps columns at least 250 pixels wide when the container is wide enough.
* Allows a column to shrink when the container is narrower than 250 pixels.
* Expands available columns to fill the remaining space.

This is a useful pattern for responsive card collections.

# 🗁 Practical Example

The following example creates a responsive product card layout.

```html
<div class="products">
  <article class="product">Product One</article>
  <article class="product">Product Two</article>
  <article class="product">Product Three</article>
  <article class="product">Product Four</article>
  <article class="product">Product Five</article>
  <article class="product">Product Six</article>
</div>
```

```css
.products {
  display: grid;

  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );

  gap: 24px;
}

.product {
  min-height: 180px;
  padding: 24px;

  background-color: #e5e7eb;
  border-radius: 8px;
}
```

The number of columns changes automatically as the available container width changes.

# 🗁 Common Mistakes

**Using fixed widths without considering available space**

```css
.container {
  display: grid;
  grid-template-columns: 300px 300px 300px;
}
```

This can cause horizontal overflow on smaller screens.

A responsive alternative:

```css
.container {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 250px), 1fr)
  );
}
```

**Using `1fr` without understanding minimum track sizing**

```css
.container {
  display: grid;
  grid-template-columns: 200px 1fr;
}
```

Long unbreakable content may prevent the flexible track from shrinking as expected.

A common solution:

```css
.container {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr);
}
```

**Using `auto-fit` without a minimum track size**

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, 1fr);
}
```

The `auto-fit` and `auto-fill` keywords require a definite repeated track size or a valid sizing function with a definite minimum.

A better approach:

```css
.container {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(200px, 1fr)
  );
}
```

# 🗁 Best Practices

* Use `fr` for flexible column sizing.
* Use `repeat()` to avoid repetitive track definitions.
* Use `minmax()` to establish track size constraints.
* Prefer `auto-fit` for responsive layouts that should expand occupied tracks.
* Use `auto-fill` when empty track positions should remain available.
* Combine fixed and flexible columns for dashboard and application layouts.
* Use named grid lines for complex grid structures.
* Consider long content when defining flexible columns.
* Use `minmax(0, 1fr)` when a flexible column must shrink below its automatic minimum size.
* Avoid unnecessary media queries when intrinsic responsive grid sizing can solve the problem.

# 🗁 Summary

| Value or Function | Purpose |
| --- | --- |
| `px`, `rem`, `%` | Defines fixed or relative track sizes |
| `fr` | Distributes available space |
| `repeat()` | Repeats track definitions |
| `minmax()` | Defines minimum and maximum track sizes |
| `min-content` | Sizes according to minimum content requirements |
| `max-content` | Sizes according to maximum content requirements |
| `auto` | Uses automatic track sizing |
| `auto-fit` | Creates and collapses empty repeated tracks |
| `auto-fill` | Creates repeated tracks while preserving empty ones |
| `min()` | Selects the smallest sizing value |
| `max()` | Selects the largest sizing value |
