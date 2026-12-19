# Flexbox Basics

Flexbox (Flexible Box Layout) is a CSS layout model designed to arrange elements inside a container along a single dimension: either a row or a column.

It provides a flexible way to distribute available space, align items, control their order, and handle different screen sizes.

Flexbox is particularly useful for:

* Navigation bars.
* Headers and footers.
* Card layouts.
* Centering content.
* Form layouts.
* Responsive components.
* Aligning icons and text.
* Distributing space between elements.

# 🗁 Flex Container and Flex Items

Flexbox works through two primary concepts:

* **Flex container:** The parent element that establishes a flex formatting context.
* **Flex items:** The direct children of the flex container.

To create a flex container, apply `display: flex` or `display: inline-flex`.

```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
</div>
```

```css
.container {
    display: flex;
}

.item {
    padding: 20px;
    background-color: lightblue;
}
```

The direct children automatically become flex items and are arranged in a row by default.

# 🗁 Enabling Flexbox

CSS provides two display values for creating flex containers.

**display: flex**

Creates a block-level flex container.

```css
.container {
    display: flex;
}
```

The container behaves like a block-level element, occupying the available width by default.

**display: inline-flex**

Creates an inline-level flex container.

```css
.container {
    display: inline-flex;
}
```

The container participates in inline formatting while its children still follow Flexbox layout rules.

# 🗁 Main Axis and Cross Axis

Flexbox uses two axes to arrange and align items.

**Main Axis**

The primary direction in which flex items are arranged.

**Cross Axis**

The direction perpendicular to the main axis.

The axes depend on the `flex-direction` property.

When the direction is `row`:

* Main axis: Horizontal.
* Cross axis: Vertical.

When the direction is `column`:

* Main axis: Vertical.
* Cross axis: Horizontal.

Understanding these axes is essential because Flexbox alignment properties operate relative to them.

# 🗁 Default Flexbox Behavior

When `display: flex` is applied without additional properties, the following defaults are used:

```css
.container {
    display: flex;

    flex-direction: row;
    flex-wrap: nowrap;
    justify-content: flex-start;
    align-items: stretch;
    align-content: normal;
}
```

Important default behaviors:

* Items are arranged horizontally from left to right in the default writing direction.
* Items remain on a single line.
* Items begin at the start of the main axis.
* Items stretch along the cross axis when their cross size is automatic.
* Flex items can shrink when the available space is insufficient.
* Direct children become flex items.

# 🗁 Flex Direction Overview

The `flex-direction` property determines the main axis and the direction in which items are arranged.

Available values:

| Value | Description |
| --- | --- |
| `row` | Arranges items horizontally in the inline direction. |
| `row-reverse` | Reverses the horizontal item direction. |
| `column` | Arranges items vertically in the block direction. |
| `column-reverse` | Reverses the vertical item direction. |

Example:

```css
.container {
    display: flex;
    flex-direction: row;
}
```

For a vertical layout:

```css
.container {
    display: flex;
    flex-direction: column;
}
```

# 🗁 Flexbox and Normal Document Flow

Flexbox changes how direct child elements participate in layout.

Before Flexbox:

* Block elements generally stack vertically.
* Inline elements generally flow horizontally.
* Alignment often requires additional layout techniques.

With Flexbox:

* Direct children become flex items.
* Items are arranged along the main axis.
* Available space can be distributed between items.
* Alignment can be controlled through dedicated properties.
* Items can grow or shrink based on available space.

Flexbox only affects the direct children of the flex container. Nested elements require their own layout rules.

# 🗁 Nested Flex Containers

A flex item can also become a flex container.

This allows complex layouts to be built by combining multiple Flexbox containers.

```html
<div class="page">
    <header class="header">
        <div class="logo">Logo</div>

        <nav class="navigation">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </nav>
    </header>
</div>
```

```css
.page {
    display: flex;
    flex-direction: column;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.navigation {
    display: flex;
    gap: 20px;
}
```

Here:

* `.page` is a flex container.
* `.header` is both a flex item and a flex container.
* `.navigation` is also both a flex item and a flex container.
* Navigation links are flex items.

# 🗁 Flex Items and Their Behavior

Some important characteristics of flex items:

* Only direct children become flex items.
* Flex items can grow to consume available space.
* Flex items can shrink when space is insufficient.
* Their order can be changed using the `order` property.
* Their alignment can be controlled individually.
* Margins can be used to create additional spacing or consume free space.

Flex items also have automatic minimum-size behavior. For example, a long word or unbreakable content may prevent an item from shrinking as expected.

The following rule is commonly useful when a flex item needs to shrink inside a constrained container:

```css
.item {
    min-width: 0;
}
```

For vertical flex layouts, `min-height: 0` can be useful when an item needs to shrink below its content-based minimum height.

# 🗁 Practical Example: Centering Content

One of the most common Flexbox use cases is centering an element horizontally and vertically.

```html
<div class="container">
    <div class="content">
        Centered Content
    </div>
</div>
```

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;

    min-height: 100vh;
}

.content {
    padding: 30px;
    background-color: lightblue;
}
```

Explanation:

* `display: flex` enables Flexbox.
* `justify-content: center` centers the item along the main axis.
* `align-items: center` centers the item along the cross axis.
* `min-height: 100vh` provides sufficient container height.

# 🗁 Practical Example: Basic Navigation Layout

```html
<header class="header">
    <div class="logo">My Website</div>

    <nav class="navigation">
        <a href="#">Home</a>
        <a href="#">Services</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </nav>
</header>
```

```css
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;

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
    gap: 20px;
}

.navigation a {
    color: white;
    text-decoration: none;
}
```

This example demonstrates how Flexbox can position a logo and navigation links on opposite sides of a header.

# 🗁 Flexbox vs CSS Grid

Both Flexbox and Grid are modern CSS layout systems, but they solve different layout problems.

| Feature | Flexbox | CSS Grid |
| --- | --- | --- |
| Layout dimension | Primarily one-dimensional | Two-dimensional |
| Main focus | Content alignment and distribution | Rows and columns |
| Layout control | Along one primary axis | Across rows and columns |
| Typical use cases | Navigation, components, toolbars | Page layouts, dashboards |
| Item placement | Primarily sequential | Explicit row and column placement |

Use Flexbox when arranging items in one direction.

Use CSS Grid when controlling rows and columns together.

They can also be combined in the same application.

# 🗁 Common Flexbox Mistakes

**Applying Flexbox to the wrong element**

Only direct children of the flex container become flex items.

**Confusing main axis with horizontal direction**

The main axis is not always horizontal. It depends on `flex-direction`.

**Expecting nested elements to become flex items**

Only direct children participate in the parent's flex layout.

**Using Flexbox for every layout**

Flexbox is excellent for one-dimensional layouts, but CSS Grid may be more suitable for complex two-dimensional layouts.

**Ignoring minimum-size constraints**

Long content can prevent flex items from shrinking. Consider `min-width: 0` when necessary.

**Confusing `justify-content` and `align-items`**

`justify-content` controls distribution along the main axis, while `align-items` controls alignment along the cross axis.

# 🗁 Best Practices

* Use Flexbox for one-dimensional layouts.
* Understand the main axis and cross axis before applying alignment properties.
* Prefer `gap` for spacing between flex items.
* Use nested flex containers for independent layout sections.
* Avoid unnecessary fixed widths and heights.
* Consider `min-width: 0` for flexible content areas.
* Use CSS Grid when a layout requires coordinated rows and columns.
* Test layouts with different content lengths and viewport sizes.
* Prefer logical and responsive layout techniques over unnecessary positional adjustments.

# 🗁 Summary

Flexbox is a one-dimensional CSS layout system that simplifies the arrangement, alignment, and distribution of elements.

Its foundation consists of:

* Flex containers.
* Flex items.
* Main axis.
* Cross axis.
* `display: flex`.
* `display: inline-flex`.
* `flex-direction`.

Understanding these concepts provides the foundation for working with advanced Flexbox properties and building responsive interfaces.
