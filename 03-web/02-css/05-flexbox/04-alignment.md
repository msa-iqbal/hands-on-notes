# Flexbox Alignment

Flexbox alignment controls the positioning and distribution of flex items inside a flex container.

It allows developers to align items horizontally, vertically, at the beginning or end of an axis, and relative to text baselines.

Flexbox alignment primarily involves these properties:

* `justify-content`
* `align-items`
* `align-self`
* `align-content`
* `place-content` (not a Flexbox alignment shorthand)
* `margin: auto`
* `gap`

Understanding the main axis and cross axis is essential for using these properties correctly.

# 🗁 Understanding Main Axis and Cross Axis

Flexbox uses two axes to determine item alignment.

**Main Axis**

The direction in which flex items are arranged.

**Cross Axis**

The direction perpendicular to the main axis.

The axes depend on `flex-direction`.

| flex-direction | Main Axis | Cross Axis |
| --- | --- | --- |
| `row` | Horizontal inline direction | Vertical block direction |
| `row-reverse` | Reverse inline direction | Vertical block direction |
| `column` | Vertical block direction | Horizontal inline direction |
| `column-reverse` | Reverse block direction | Horizontal inline direction |

Remember:

* `justify-content` aligns items along the main axis.
* `align-items` aligns items along the cross axis.
* `align-self` overrides cross-axis alignment for an individual item.
* `align-content` distributes multiple flex lines along the cross axis.

# 🗁 justify-content

The `justify-content` property controls the distribution of flex items along the main axis.

**Common values**

| Value | Behavior |
| --- | --- |
| `flex-start` | Items move toward the main-axis start. |
| `flex-end` | Items move toward the main-axis end. |
| `center` | Items are centered. |
| `space-between` | Equal spacing between items. |
| `space-around` | Equal space around each item. |
| `space-evenly` | Equal spacing between items and container edges. |

**Example: Center alignment**

```css
.container {
    display: flex;
    justify-content: center;
}
```

**Example: Space between**

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

**Example: Space evenly**

```css
.container {
    display: flex;
    justify-content: space-evenly;
}
```

These values are particularly useful for navigation bars, toolbars, and horizontal component layouts.

# 🗁 align-items

The `align-items` property controls the alignment of flex items along the cross axis.

**Common values**

| Value | Behavior |
| --- | --- |
| `stretch` | Stretches items when their cross size is automatic. |
| `flex-start` | Aligns items at the cross-axis start. |
| `flex-end` | Aligns items at the cross-axis end. |
| `center` | Centers items along the cross axis. |
| `baseline` | Aligns items according to their text baselines. |

**Example: Center vertically**

```css
.container {
    display: flex;
    align-items: center;
    height: 300px;
}
```

For a row-oriented container, this centers items vertically.

**Example: Stretch**

```css
.container {
    display: flex;
    align-items: stretch;
    height: 300px;
}
```

Items stretch along the cross axis when their cross size is automatic and other constraints permit it.

# 🗁 align-self

The `align-self` property controls the cross-axis alignment of an individual flex item.

It overrides the container's `align-items` setting for that item.

**Available values**

* `auto`
* `flex-start`
* `flex-end`
* `center`
* `baseline`
* `stretch`
* `start`
* `end`

**Example**

```html
<div class="container">
    <div class="item">Item One</div>
    <div class="item special">Item Two</div>
    <div class="item">Item Three</div>
</div>
```

```css
.container {
    display: flex;
    align-items: flex-start;
    height: 250px;
}

.special {
    align-self: center;
}
```

The second item is centered along the cross axis while the other items remain at the cross-axis start.

# 🗁 align-content

The `align-content` property controls the distribution of multiple flex lines along the cross axis.

It is useful when a flex container has wrapping enabled and contains multiple lines.

**Example**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
    height: 500px;
}
```

**Common values**

| Value | Behavior |
| --- | --- |
| `flex-start` | Groups lines at the cross-axis start. |
| `flex-end` | Groups lines at the cross-axis end. |
| `center` | Centers all lines. |
| `space-between` | Distributes space between lines. |
| `space-around` | Distributes space around lines. |
| `space-evenly` | Distributes equal space between lines and edges. |
| `stretch` | Stretches lines to use available space. |

**Important distinction**

* `align-items` aligns items within each flex line.
* `align-content` distributes the flex lines themselves.

A single flex line generally provides no visible effect for `align-content`.

# 🗁 Auto Margins for Alignment

Flexbox supports automatic margins, which can consume available free space and push items away from other items.

This is a powerful technique for component alignment.

**Push an item to the right**

```css
.container {
    display: flex;
}

.item:last-child {
    margin-left: auto;
}
```

In a left-to-right row layout, the last item moves toward the right edge.

**Push an item to the bottom**

```css
.container {
    display: flex;
    flex-direction: column;
    height: 400px;
}

.item:last-child {
    margin-top: auto;
}
```

The last item moves toward the bottom of the container.

**Center an individual item**

```css
.item {
    margin: auto;
}
```

Automatic margins can center an item when sufficient free space is available.

When automatic margins consume free space, they take precedence over the container's alignment distribution for that free space.

# 🗁 Centering Elements with Flexbox

Centering is one of the most common Flexbox use cases.

**Horizontal centering**

```css
.container {
    display: flex;
    justify-content: center;
}
```

**Vertical centering**

```css
.container {
    display: flex;
    align-items: center;
    height: 300px;
}
```

**Horizontal and vertical centering**

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

This pattern is useful for:

* Login forms.
* Loading indicators.
* Modal content.
* Empty states.
* Hero sections.
* Full-screen landing pages.

# 🗁 Baseline Alignment

The `baseline` value aligns flex items according to their text baselines.

This is useful when items contain text with different font sizes.

**Example**

```html
<div class="container">
    <span class="small">Small Text</span>
    <span class="large">Large Text</span>
    <span class="medium">Medium Text</span>
</div>
```

```css
.container {
    display: flex;
    align-items: baseline;
}

.small {
    font-size: 14px;
}

.large {
    font-size: 32px;
}

.medium {
    font-size: 20px;
}
```

The text baselines are aligned rather than the top or bottom edges of the elements.

# 🗁 Practical Example: Header Alignment

A common website header contains a logo, navigation links, and an action button.

```html
<header class="header">
    <div class="logo">My Website</div>

    <nav class="navigation">
        <a href="#">Home</a>
        <a href="#">Services</a>
        <a href="#">About</a>
    </nav>

    <button class="login-button">Login</button>
</header>
```

```css
.header {
    display: flex;
    align-items: center;
    gap: 30px;

    padding: 20px;
}

.navigation {
    display: flex;
    gap: 20px;
}

.login-button {
    margin-left: auto;
}
```

The navigation stays beside the logo, while the login button moves to the opposite side.

# 🗁 Practical Example: Card Footer Alignment

Sometimes card content has different lengths, but all action buttons should appear at the bottom.

```html
<div class="cards">
    <article class="card">
        <h3>Basic Plan</h3>
        <p>Basic features for individual users.</p>
        <button>Choose Plan</button>
    </article>

    <article class="card">
        <h3>Professional Plan</h3>
        <p>Advanced features for professional users with additional storage and collaboration capabilities.</p>
        <button>Choose Plan</button>
    </article>
</div>
```

```css
.cards {
    display: flex;
    gap: 20px;
    align-items: stretch;
}

.card {
    display: flex;
    flex-direction: column;
    flex: 1;

    padding: 20px;
    border: 1px solid #ddd;
}

.card button {
    margin-top: auto;
}
```

Each card becomes a nested flex container, allowing its button to move to the bottom regardless of the paragraph length.

# 🗁 Common Alignment Mistakes

**Confusing main-axis and cross-axis alignment**

The effect of `justify-content` and `align-items` changes with `flex-direction`.

**Expecting vertical centering without container height**

A container needs sufficient cross-axis space for vertical centering in a row layout.

**Using `align-content` for a single flex line**

`align-content` is intended to distribute multiple flex lines.

**Expecting `align-self` to control the main axis**

`align-self` only controls cross-axis alignment.

**Using margins when `gap` is more appropriate**

Use `gap` for consistent spacing between siblings. Use auto margins when an item needs to consume free space.

**Forgetting automatic minimum sizes**

Long content can prevent flex items from shrinking as expected. Consider `min-width: 0` when necessary.

# 🗁 Best Practices

* Understand the main and cross axes before selecting alignment properties.
* Use `justify-content` for main-axis distribution.
* Use `align-items` for general cross-axis alignment.
* Use `align-self` for individual alignment adjustments.
* Use `align-content` when distributing multiple flex lines.
* Use `margin: auto` for flexible item positioning.
* Use `gap` for consistent spacing between items.
* Avoid unnecessary absolute positioning for ordinary alignment.
* Test alignment with different content lengths and viewport sizes.

# 🗁 Summary

Flexbox alignment makes it possible to position and distribute elements efficiently.

The essential alignment techniques are:

* `justify-content` — Main-axis distribution.
* `align-items` — Cross-axis alignment of items.
* `align-self` — Individual cross-axis alignment.
* `align-content` — Distribution of multiple flex lines.
* `margin: auto` — Flexible positioning using available free space.
* `gap` — Consistent spacing between flex items.

Mastering these techniques makes it easier to build predictable and responsive component layouts.
