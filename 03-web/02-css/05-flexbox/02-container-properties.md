# Flexbox Container Properties

Flexbox container properties control how flex items are arranged, wrapped, aligned, and distributed inside a flex container.

These properties are applied to the parent element that has `display: flex` or `display: inline-flex`.

The main Flexbox container properties are:

* `flex-direction`
* `flex-wrap`
* `flex-flow`
* `justify-content`
* `align-items`
* `align-content`
* `gap`
* `row-gap`
* `column-gap`

Understanding these properties allows developers to create flexible and responsive layouts without relying on unnecessary margins, floats, or positioning.

# 🗁 flex-direction

The `flex-direction` property defines the main axis and the direction in which flex items are placed.

**Syntax**

```css
.container {
    flex-direction: row;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `row` | Arranges items along the inline direction. |
| `row-reverse` | Reverses the inline direction. |
| `column` | Arranges items along the block direction. |
| `column-reverse` | Reverses the block direction. |

**Row**

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Items are arranged horizontally in the inline direction.

**Row Reverse**

```css
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

Items are arranged in the reverse inline direction.

**Column**

```css
.container {
    display: flex;
    flex-direction: column;
}
```

Items are arranged vertically in the block direction.

**Column Reverse**

```css
.container {
    display: flex;
    flex-direction: column-reverse;
}
```

Items are arranged in the reverse block direction.

The direction of the axes also determines how `justify-content` and `align-items` behave.

# 🗁 flex-wrap

The `flex-wrap` property determines whether flex items remain on a single line or wrap onto additional lines when the container runs out of space.

**Syntax**

```css
.container {
    flex-wrap: nowrap;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `nowrap` | Keeps all items on a single flex line. |
| `wrap` | Allows items to move onto additional lines. |
| `wrap-reverse` | Allows wrapping in the reverse cross-axis direction. |

**Nowrap**

```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

This is the default behavior.

Items remain on one line and may shrink to fit the available space.

**Wrap**

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

When there is insufficient space, items move onto additional flex lines.

**Wrap Reverse**

```css
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

Items wrap onto additional lines in the reverse cross-axis direction.

The main axis direction does not change.

# 🗁 flex-flow

The `flex-flow` property is a shorthand for `flex-direction` and `flex-wrap`.

**Syntax**

```css
.container {
    flex-flow: row wrap;
}
```

The first value defines the direction, and the second defines the wrapping behavior.

**Examples**

```css
.container {
    flex-flow: row nowrap;
}
```

```css
.container {
    flex-flow: column wrap;
}
```

```css
.container {
    flex-flow: row-reverse wrap-reverse;
}
```

Using `flex-flow` can make container declarations more concise.

# 🗁 justify-content

The `justify-content` property controls how flex items are distributed along the main axis.

It becomes especially useful when the items do not occupy all the available space.

**Syntax**

```css
.container {
    justify-content: flex-start;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `flex-start` | Places items at the start of the main axis. |
| `flex-end` | Places items at the end of the main axis. |
| `center` | Centers items along the main axis. |
| `space-between` | Distributes items with equal space between them. |
| `space-around` | Distributes equal space around each item. |
| `space-evenly` | Distributes equal space between items and container edges. |
| `start` | Aligns items at the logical start. |
| `end` | Aligns items at the logical end. |
| `left` | Aligns items toward the left side when supported by the layout context. |
| `right` | Aligns items toward the right side when supported by the layout context. |

**Flex Start**

```css
.container {
    display: flex;
    justify-content: flex-start;
}
```

Items are positioned at the beginning of the main axis.

**Flex End**

```css
.container {
    display: flex;
    justify-content: flex-end;
}
```

Items are positioned at the end of the main axis.

**Center**

```css
.container {
    display: flex;
    justify-content: center;
}
```

Items are centered along the main axis.

**Space Between**

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

The first item is positioned at the beginning, the last item at the end, and remaining space is distributed between items.

**Space Around**

```css
.container {
    display: flex;
    justify-content: space-around;
}
```

Each item receives equal space around it. The spaces between adjacent items are effectively twice the space at the outer edges.

**Space Evenly**

```css
.container {
    display: flex;
    justify-content: space-evenly;
}
```

All spaces between items and container edges are equal.

# 🗁 align-items

The `align-items` property controls how flex items are aligned along the cross axis.

Unlike `justify-content`, which controls the main axis, `align-items` controls the perpendicular axis.

**Syntax**

```css
.container {
    align-items: stretch;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `stretch` | Stretches items along the cross axis when their cross size is automatic. |
| `flex-start` | Aligns items at the start of the cross axis. |
| `flex-end` | Aligns items at the end of the cross axis. |
| `center` | Centers items along the cross axis. |
| `baseline` | Aligns items according to their text baselines. |
| `start` | Aligns items at the logical cross-start. |
| `end` | Aligns items at the logical cross-end. |

**Stretch**

```css
.container {
    display: flex;
    align-items: stretch;
}
```

Items stretch to fill the available cross-axis space when their cross size is automatic.

**Flex Start**

```css
.container {
    display: flex;
    align-items: flex-start;
}
```

Items are aligned at the beginning of the cross axis.

**Flex End**

```css
.container {
    display: flex;
    align-items: flex-end;
}
```

Items are aligned at the end of the cross axis.

**Center**

```css
.container {
    display: flex;
    align-items: center;
}
```

Items are centered along the cross axis.

**Baseline**

```css
.container {
    display: flex;
    align-items: baseline;
}
```

Items are aligned according to their first text baselines, allowing text with different font sizes to line up.

# 🗁 align-content

The `align-content` property controls the distribution of multiple flex lines along the cross axis.

It only has a visible effect when:

* The flex container has multiple lines.
* There is additional available space along the cross axis.

It is commonly used with `flex-wrap: wrap`.

**Syntax**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `normal` | Uses the normal alignment behavior. |
| `flex-start` | Packs flex lines at the cross-axis start. |
| `flex-end` | Packs flex lines at the cross-axis end. |
| `center` | Centers all flex lines along the cross axis. |
| `space-between` | Distributes equal space between flex lines. |
| `space-around` | Distributes equal space around flex lines. |
| `space-evenly` | Distributes equal space between lines and container edges. |
| `stretch` | Stretches flex lines to occupy available cross-axis space. |
| `start` | Aligns lines at the logical start. |
| `end` | Aligns lines at the logical end. |

**Center**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
}
```

All flex lines are grouped around the center of the cross axis.

**Space Between**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

Flex lines are distributed with equal space between them.

**Stretch**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: stretch;
}
```

Flex lines expand to use the available cross-axis space.

**Important distinction**

`align-items` aligns individual items within each flex line.

`align-content` distributes multiple flex lines within the container.

If there is only one flex line, `align-content` generally has no visible effect.

# 🗁 gap

The `gap` property defines the spacing between flex items.

It provides a cleaner alternative to adding margins to individual items.

**Syntax**

```css
.container {
    display: flex;
    gap: 20px;
}
```

A single value applies the same spacing between rows and columns.

Two values can specify separate row and column spacing.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px 30px;
}
```

The first value represents row spacing, and the second represents column spacing.

# 🗁 row-gap

The `row-gap` property defines the spacing between flex lines.

It is particularly useful when flex items wrap onto multiple rows.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 20px;
}
```

The spacing is applied between rows, not around the outer edges of the container.

# 🗁 column-gap

The `column-gap` property defines the spacing between items along the inline axis.

```css
.container {
    display: flex;
    column-gap: 30px;
}
```

This property is useful for maintaining consistent horizontal spacing between items in a row-oriented layout.

# 🗁 Understanding the Difference Between Alignment Properties

The most important Flexbox container properties are `justify-content`, `align-items`, and `align-content`.

| Property | Controls | Axis or Area |
| --- | --- | --- |
| `justify-content` | Distribution of items | Main axis |
| `align-items` | Alignment of items within a flex line | Cross axis |
| `align-content` | Distribution of multiple flex lines | Cross axis |

Remember:

* `justify-content` controls the main axis.
* `align-items` controls the cross axis for individual items.
* `align-content` controls multiple flex lines.

# 🗁 Practical Example: Responsive Card Layout

```html
<div class="card-container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
    <div class="card">Card 4</div>
    <div class="card">Card 5</div>
    <div class="card">Card 6</div>
</div>
```

```css
.card-container {
    display: flex;
    flex-flow: row wrap;
    justify-content: center;
    align-items: stretch;
    gap: 20px;

    padding: 20px;
}

.card {
    flex: 1 1 200px;
    max-width: 300px;
    padding: 30px;
    background-color: #e8f0fe;
    border-radius: 8px;
}
```

Explanation:

* `display: flex` creates a flex container.
* `flex-flow: row wrap` arranges cards horizontally and allows wrapping.
* `justify-content: center` centers the cards along the main axis.
* `align-items: stretch` aligns cards along the cross axis.
* `gap: 20px` creates consistent spacing.
* `flex: 1 1 200px` allows cards to grow and shrink with a 200px flex basis.
* `max-width: 300px` limits the maximum width of each card.

# 🗁 Practical Example: Header with Logo and Navigation

```html
<header class="header">
    <div class="logo">My Website</div>

    <nav class="navigation">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>
</header>
```

```css
.header {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 20px;

    padding: 20px;
    background-color: #222;
}

.logo {
    color: white;
    font-size: 24px;
    font-weight: bold;
}

.navigation {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.navigation a {
    color: white;
    text-decoration: none;
}
```

This layout keeps the logo and navigation separated while allowing the navigation to wrap when space becomes limited.

# 🗁 Common Mistakes

**Using `align-content` instead of `align-items`**

`align-content` distributes multiple flex lines. It does not replace `align-items` for aligning individual items.

**Expecting `align-content` to work without wrapping**

A single flex line does not provide multiple lines for `align-content` to distribute.

**Confusing `gap` with margins**

`gap` creates spacing between items without adding spacing around the outside edges of the flex container.

**Using `justify-content` without understanding the main axis**

Changing `flex-direction` also changes the main axis, which changes how `justify-content` behaves.

**Forgetting that `flex-wrap` defaults to `nowrap`**

Items do not automatically move to another line unless wrapping is enabled.

# 🗁 Best Practices

* Use `gap` for consistent spacing between flex items.
* Use `flex-flow` when direction and wrapping need to be declared together.
* Use `justify-content` for main-axis distribution.
* Use `align-items` for cross-axis alignment of individual items.
* Use `align-content` only when managing multiple flex lines.
* Prefer `flex-start` and `flex-end` when working with Flexbox-specific alignment behavior.
* Use logical `start` and `end` values when appropriate for writing-mode-aware layouts.
* Test layouts with long text, different content sizes, and narrow viewports.
* Avoid unnecessary fixed dimensions that restrict flexible behavior.

# 🗁 Summary

Flexbox container properties determine how items are arranged, wrapped, spaced, and aligned.

The most important properties are:

* `flex-direction` — Controls the main axis direction.
* `flex-wrap` — Controls whether items wrap.
* `flex-flow` — Shorthand for direction and wrapping.
* `justify-content` — Distributes items along the main axis.
* `align-items` — Aligns items along the cross axis.
* `align-content` — Distributes multiple flex lines.
* `gap` — Controls spacing between rows and columns.
* `row-gap` — Controls spacing between flex lines.
* `column-gap` — Controls spacing between items along the inline axis.

These properties provide the foundation for building flexible, maintainable, and responsive layouts.
