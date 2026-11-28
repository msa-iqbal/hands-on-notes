# Flexbox Item Properties

Flexbox item properties control how individual flex items behave inside a flex container.

Unlike container properties, which are applied to the parent element, item properties are applied directly to the flex items.

The main Flexbox item properties are:

* `order`
* `flex-grow`
* `flex-shrink`
* `flex-basis`
* `flex`
* `align-self`

These properties allow developers to control item ordering, growth, shrinking, initial sizing, and individual alignment.

# 🗁 order

The `order` property determines the visual order of flex items inside a flex container.

By default, every flex item has an order value of `0`.

Items are arranged according to their order values in ascending order.

**Syntax**

```css
.item {
    order: 0;
}
```

**Example**

```html
<div class="container">
    <div class="item item-one">One</div>
    <div class="item item-two">Two</div>
    <div class="item item-three">Three</div>
</div>
```

```css
.container {
    display: flex;
}

.item-one {
    order: 2;
}

.item-two {
    order: 0;
}

.item-three {
    order: 1;
}
```

Visual order:

* Two
* Three
* One

**Important points**

* The default value is `0`.
* Negative values are allowed.
* Positive values are allowed.
* Items with the same order value retain their relative source order.
* Changing visual order does not change the actual DOM order.

Use `order` carefully because keyboard navigation and screen-reader reading order generally follow the document structure rather than the visual arrangement.

# 🗁 flex-grow

The `flex-grow` property defines how much a flex item can grow when additional free space is available in the flex container.

Its default value is `0`, meaning the item does not grow to consume extra space.

**Syntax**

```css
.item {
    flex-grow: 1;
}
```

**Example**

```html
<div class="container">
    <div class="item item-one">One</div>
    <div class="item item-two">Two</div>
    <div class="item item-three">Three</div>
</div>
```

```css
.container {
    display: flex;
    width: 900px;
}

.item {
    flex-grow: 1;
}
```

All three items share the available free space equally, subject to their other sizing constraints.

**Different flex-grow values**

```css
.item-one {
    flex-grow: 1;
}

.item-two {
    flex-grow: 2;
}

.item-three {
    flex-grow: 1;
}
```

The free space is distributed in a `1:2:1` ratio.

The second item receives twice as much of the distributable free space as either of the other items.

**Important points**

* The default value is `0`.
* A value of `1` allows an item to participate in growing.
* Larger values receive proportionally more free space.
* Negative values are invalid.
* Growth depends on available free space and the items' flex bases and constraints.

# 🗁 flex-shrink

The `flex-shrink` property determines how much a flex item can shrink when the total size of the items exceeds the available space.

Its default value is `1`, meaning flex items are allowed to shrink.

**Syntax**

```css
.item {
    flex-shrink: 1;
}
```

**Example**

```html
<div class="container">
    <div class="item item-one">One</div>
    <div class="item item-two">Two</div>
    <div class="item item-three">Three</div>
</div>
```

```css
.container {
    display: flex;
    width: 600px;
}

.item {
    flex-basis: 300px;
    flex-shrink: 1;
}
```

The combined base size is 900px, but the container is only 600px wide.

The items shrink to fit the available space, subject to their minimum-size constraints.

**Different flex-shrink values**

```css
.item-one {
    flex-shrink: 1;
}

.item-two {
    flex-shrink: 2;
}

.item-three {
    flex-shrink: 1;
}
```

The second item has a greater shrink factor.

However, shrink distribution is not always a simple ratio of the declared values. Flexbox calculates shrinkage using the scaled shrink factor, which considers both `flex-shrink` and the flex base size of each item.

**Important points**

* The default value is `1`.
* A value of `0` prevents the item from shrinking through the flex-shrink mechanism.
* Larger values indicate a greater relative contribution to shrinking.
* Negative values are invalid.
* Minimum-size constraints can prevent an item from shrinking as much as expected.

# 🗁 flex-basis

The `flex-basis` property defines the initial main size of a flex item before the remaining free space is distributed.

Its meaning depends on the main axis.

* With `flex-direction: row`, it generally defines the initial width.
* With `flex-direction: column`, it generally defines the initial height.

**Syntax**

```css
.item {
    flex-basis: 200px;
}
```

**Common values**

| Value | Description |
| --- | --- |
| `auto` | Uses the item's main-size property when appropriate. |
| `0` | Uses a zero flex base size. |
| `200px` | Defines a fixed initial main size. |
| `30%` | Defines a percentage of the flex container's inner main size when definite. |
| `content` | Uses the item's content-based size as the flex base size. |

**Example**

```css
.container {
    display: flex;
}

.item {
    flex-basis: 200px;
}
```

Each item starts with a main size of 200px before growing or shrinking.

**Using auto**

```css
.item {
    width: 250px;
    flex-basis: auto;
}
```

For a row-oriented flex container, `flex-basis: auto` generally uses the item's `width` as its initial main size.

For a column-oriented container, it generally uses `height`.

**Using zero**

```css
.item {
    flex-basis: 0;
    flex-grow: 1;
}
```

This allows available free space to be distributed according to the grow factors without starting from the items' content-based main sizes.

The final sizes can still be affected by minimum and maximum size constraints.

# 🗁 flex

The `flex` property is a shorthand for:

* `flex-grow`
* `flex-shrink`
* `flex-basis`

**Syntax**

```css
.item {
    flex: 1 1 200px;
}
```

The values represent:

```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```

**Common shorthand values**

| Shorthand | Equivalent declaration |
| --- | --- |
| `flex: 1` | Commonly expands to `1 1 0%` |
| `flex: auto` | `1 1 auto` |
| `flex: none` | `0 0 auto` |
| `flex: initial` | `0 1 auto` |
| `flex: 0 0 200px` | No growing or shrinking, with a 200px basis |
| `flex: 1 1 200px` | Can grow and shrink, starting at 200px |

**Using flex: 1**

```css
.container {
    display: flex;
}

.item {
    flex: 1;
}
```

This is a common pattern for creating equally distributed flexible items.

**Using flex: auto**

```css
.item {
    flex: auto;
}
```

Items can grow and shrink while their content-based or specified main sizes influence their initial sizing.

**Using flex: none**

```css
.item {
    flex: none;
}
```

Items do not grow or shrink through the Flexbox algorithm.

**Using flex: 0 0 200px**

```css
.item {
    flex: 0 0 200px;
}
```

This prevents growing and shrinking and sets the flex basis to 200px.

# 🗁 align-self

The `align-self` property allows an individual flex item to override the container's `align-items` setting.

It controls alignment along the cross axis.

**Syntax**

```css
.item {
    align-self: center;
}
```

**Available values**

| Value | Description |
| --- | --- |
| `auto` | Uses the parent's `align-items` value. |
| `flex-start` | Aligns the item at the cross-axis start. |
| `flex-end` | Aligns the item at the cross-axis end. |
| `center` | Centers the item along the cross axis. |
| `baseline` | Aligns the item according to its baseline. |
| `stretch` | Stretches the item when its cross size is automatic. |
| `start` | Aligns the item at the logical start. |
| `end` | Aligns the item at the logical end. |

**Example**

```html
<div class="container">
    <div class="item">One</div>
    <div class="item special">Two</div>
    <div class="item">Three</div>
</div>
```

```css
.container {
    display: flex;
    align-items: flex-start;
    height: 200px;
}

.item {
    padding: 20px;
    background-color: lightblue;
}

.special {
    align-self: center;
}
```

The first and third items align at the cross-axis start, while the second item is centered.

**Important points**

* The default value is `auto`.
* It overrides the parent's `align-items` value for an individual item.
* It does not affect main-axis alignment.
* It is useful when individual items need different cross-axis positioning.

# 🗁 Understanding flex-grow, flex-shrink, and flex-basis

These three properties work together to determine the final main size of a flex item.

| Property | Purpose | Default |
| --- | --- | --- |
| `flex-grow` | Controls how an item grows | `0` |
| `flex-shrink` | Controls how an item shrinks | `1` |
| `flex-basis` | Defines the initial main size | `auto` |

Consider the following example:

```css
.container {
    display: flex;
    width: 900px;
}

.item-one {
    flex: 1 1 200px;
}

.item-two {
    flex: 2 1 200px;
}

.item-three {
    flex: 1 1 200px;
}
```

The combined flex basis is 600px, leaving 300px of positive free space.

The grow factors have a total of 4.

The free space is distributed as follows:

| Item | Grow Factor | Additional Space |
| --- | ---: | ---: |
| Item One | 1 | 75px |
| Item Two | 2 | 150px |
| Item Three | 1 | 75px |

Final main sizes:

| Item | Base Size | Additional Space | Final Size |
| --- | ---: | ---: | ---: |
| Item One | 200px | 75px | 275px |
| Item Two | 200px | 150px | 350px |
| Item Three | 200px | 75px | 275px |

These values assume no minimum-size, maximum-size, or other constraints alter the distribution.

# 🗁 Practical Example: Equal Width Columns

```html
<div class="container">
    <div class="column">Column One</div>
    <div class="column">Column Two</div>
    <div class="column">Column Three</div>
</div>
```

```css
.container {
    display: flex;
    gap: 20px;
}

.column {
    flex: 1;
    padding: 30px;
    background-color: #e8f0fe;
}
```

Each column shares the available space equally.

The `gap` is accounted for before the remaining space is distributed.

# 🗁 Practical Example: Sidebar and Main Content

```html
<div class="layout">
    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main-content">
        Main Content
    </main>
</div>
```

```css
.layout {
    display: flex;
    gap: 20px;
}

.sidebar {
    flex: 0 0 250px;
}

.main-content {
    flex: 1;
    min-width: 0;
}
```

Explanation:

* The sidebar has a fixed flex basis of 250px.
* The sidebar does not grow or shrink.
* The main content occupies the remaining available space.
* `min-width: 0` allows the main content to shrink below its automatic content-based minimum size when necessary.

# 🗁 Practical Example: Custom Item Alignment

```html
<div class="container">
    <div class="item">Top</div>
    <div class="item center">Center</div>
    <div class="item">Top</div>
    <div class="item bottom">Bottom</div>
</div>
```

```css
.container {
    display: flex;
    align-items: flex-start;
    height: 250px;
    gap: 15px;
}

.item {
    padding: 20px;
    background-color: lightblue;
}

.center {
    align-self: center;
}

.bottom {
    align-self: flex-end;
}
```

The individual items use different cross-axis alignments without changing the container's general alignment rule.

# 🗁 Common Mistakes

**Confusing `flex-grow` with width**

`flex-grow` distributes available free space. It does not simply assign a percentage width.

**Assuming `flex-shrink: 2` always means half the size**

Shrink distribution depends on scaled shrink factors, base sizes, and constraints.

**Using `flex-basis` without considering the main axis**

The property controls the main size, which changes when `flex-direction` changes.

**Expecting `align-self` to control horizontal alignment in every layout**

It controls the cross axis, not necessarily the horizontal axis.

**Forgetting the default minimum size of flex items**

Flex items can resist shrinking because of their automatic minimum size. Consider `min-width: 0` or `min-height: 0` where appropriate.

**Using `order` to replace meaningful document structure**

Visual ordering does not change the DOM reading or keyboard navigation order.

# 🗁 Best Practices

* Use `flex: 1` for equally distributed flexible items when appropriate.
* Use `flex: 0 0 <size>` when an item should maintain a specific flex basis.
* Use `flex-basis` instead of relying exclusively on fixed widths in flexible layouts.
* Use `align-self` only when an item needs alignment different from its siblings.
* Use `order` carefully to preserve logical reading and navigation order.
* Understand how minimum and maximum size constraints affect flex calculations.
* Prefer shorthand declarations when they make the intended behavior easier to understand.
* Test flex items with long content and narrow containers.

# 🗁 Summary

Flexbox item properties control the individual behavior of elements inside a flex container.

The important properties are:

* `order` — Changes the visual order of flex items.
* `flex-grow` — Controls how items consume additional free space.
* `flex-shrink` — Controls how items respond to insufficient space.
* `flex-basis` — Defines the initial main size.
* `flex` — Shorthand for grow, shrink, and basis.
* `align-self` — Overrides the container's cross-axis alignment for an individual item.

Together, these properties provide precise control over flexible layouts and responsive component sizing.
