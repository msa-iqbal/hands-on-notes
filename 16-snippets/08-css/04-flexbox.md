# CSS Flexbox

CSS Flexible Box Layout, commonly called Flexbox, is a one-dimensional CSS layout system designed to arrange elements in rows or columns.

Flexbox makes it easier to distribute available space, align items, control their order, and create responsive layouts.

It is particularly useful for:

* Navigation bars
* Toolbars
* Card layouts
* Form layouts
* Centering content
* Responsive headers
* Application interfaces
* Component-level alignment

# 🗁 Understanding Flexbox

Flexbox consists of two main parts:

* Flex container: The parent element that establishes a flex formatting context.
* Flex items: The direct children of the flex container.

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
```

The `.container` becomes a flex container, and its direct children become flex items.

```mermaid
flowchart TD
    A["Flex Container<br/>display: flex"] --> B["Flex Item 1"]
    A --> C["Flex Item 2"]
    A --> D["Flex Item 3"]
```

Flexbox affects the direct children of the flex container. Nested elements do not automatically become flex items unless their own parent also establishes a flex formatting context.

# 🗁 Main Axis and Cross Axis

Flexbox uses two axes to determine item placement.

* Main axis: The primary direction in which flex items are arranged.
* Cross axis: The direction perpendicular to the main axis.

The axes depend on the `flex-direction` property.

**Row direction**

```css
.container {
    display: flex;
    flex-direction: row;
}
```

The main axis runs horizontally, and the cross axis runs vertically in a typical horizontal writing mode.

```mermaid
flowchart LR
    A["Start"] --> B["Item 1"]
    B --> C["Item 2"]
    C --> D["Item 3"]
    D --> E["End"]
```

**Column direction**

```css
.container {
    display: flex;
    flex-direction: column;
}
```

The main axis runs vertically, and the cross axis runs horizontally in a typical horizontal writing mode.

```mermaid
flowchart TD
    A["Start"] --> B["Item 1"]
    B --> C["Item 2"]
    C --> D["Item 3"]
    D --> E["End"]
```

Flexbox alignment properties operate relative to these axes rather than always referring to horizontal and vertical directions.

# 🗁 Display Flex

The `display` property establishes a flex container.

```css
.container {
    display: flex;
}
```

This creates a block-level flex container.

The container participates in its parent's formatting context as a block-level box, while its direct children participate in a flex formatting context.

**Inline flex**

```css
.container {
    display: inline-flex;
}
```

`inline-flex` creates an inline-level flex container.

It behaves like an inline-level element in its surrounding layout while arranging its children using Flexbox.

# 🗁 Flex Direction

The `flex-direction` property defines the main axis and the direction of flex items.

Available values:

| Value | Description |
|---|---|
| `row` | Arranges items along the inline direction |
| `row-reverse` | Reverses the row direction |
| `column` | Arranges items along the block direction |
| `column-reverse` | Reverses the column direction |

**Row**

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Items are arranged from the main-start side toward the main-end side.

**Row reverse**

```css
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

Items are arranged in the reverse main-axis direction.

**Column**

```css
.container {
    display: flex;
    flex-direction: column;
}
```

Items are arranged vertically in a typical horizontal writing mode.

**Column reverse**

```css
.container {
    display: flex;
    flex-direction: column-reverse;
}
```

Items are arranged in the reverse column direction.

Reversing visual order does not change the underlying DOM order. Keyboard navigation and screen-reader reading order generally continue to follow the document structure.

# 🗁 Flex Wrap

The `flex-wrap` property determines whether flex items remain on one line or move onto multiple lines.

Available values:

| Value | Description |
|---|---|
| `nowrap` | Keeps items on a single flex line |
| `wrap` | Allows items to wrap onto additional lines |
| `wrap-reverse` | Allows wrapping in the reverse cross-axis direction |

**No wrapping**

```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

This is the default behavior.

When the items require more space than available, they may shrink according to their flex sizing rules.

**Wrapping**

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

Items move onto additional lines when necessary.

**Reverse wrapping**

```css
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

Additional flex lines are placed in the reverse cross-axis direction.

# 🗁 Flex Flow

The `flex-flow` shorthand combines `flex-direction` and `flex-wrap`.

```css
.container {
    display: flex;
    flex-flow: row wrap;
}
```

Equivalent longhand declarations:

```css
.container {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
}
```

Another example:

```css
.container {
    display: flex;
    flex-flow: column nowrap;
}
```

# 🗁 Justify Content

The `justify-content` property controls how flex items are distributed along the main axis.

Common values:

| Value | Description |
|---|---|
| `flex-start` | Groups items toward the main-start side |
| `flex-end` | Groups items toward the main-end side |
| `center` | Centers items along the main axis |
| `space-between` | Distributes free space between items |
| `space-around` | Distributes space around items |
| `space-evenly` | Distributes equal space between items and container edges |

**Flex start**

```css
.container {
    display: flex;
    justify-content: flex-start;
}
```

Items are grouped at the beginning of the main axis.

**Flex end**

```css
.container {
    display: flex;
    justify-content: flex-end;
}
```

Items are grouped at the end of the main axis.

**Center**

```css
.container {
    display: flex;
    justify-content: center;
}
```

Items are centered along the main axis.

**Space between**

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

The first item is placed at the main-start edge, the last item at the main-end edge, and remaining space is distributed between items.

**Space around**

```css
.container {
    display: flex;
    justify-content: space-around;
}
```

Each item receives equal space around it. The space between neighboring items is consequently twice the space at either outer edge.

**Space evenly**

```css
.container {
    display: flex;
    justify-content: space-evenly;
}
```

Available space is distributed equally between items and the container edges.

# 🗁 Align Items

The `align-items` property aligns flex items along the cross axis within each flex line.

Common values:

| Value | Description |
|---|---|
| `stretch` | Stretches items across the cross axis when permitted |
| `flex-start` | Aligns items toward the cross-start side |
| `flex-end` | Aligns items toward the cross-end side |
| `center` | Centers items along the cross axis |
| `baseline` | Aligns items according to their baselines |

**Stretch**

```css
.container {
    display: flex;
    align-items: stretch;
}
```

This is the default value.

Items stretch to fill the available cross-axis space when their cross-axis size is automatic.

**Flex start**

```css
.container {
    display: flex;
    align-items: flex-start;
}
```

Items are aligned toward the cross-start side.

**Flex end**

```css
.container {
    display: flex;
    align-items: flex-end;
}
```

Items are aligned toward the cross-end side.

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

Items are aligned according to their text baselines.

This is useful when items have different font sizes or typography.

# 🗁 Align Content

The `align-content` property controls the distribution of multiple flex lines along the cross axis.

It only has a meaningful effect when:

* The flex container has multiple lines.
* There is available space along the cross axis.

Common values include:

* `stretch`
* `flex-start`
* `flex-end`
* `center`
* `space-between`
* `space-around`
* `space-evenly`

Example:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;

    height: 400px;
}
```

The multiple flex lines are grouped around the center of the cross axis.

**Space between**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
    height: 400px;
}
```

Free space is distributed between flex lines.

**Stretch**

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: stretch;
    height: 400px;
}
```

Available cross-axis space is distributed to stretch the flex lines.

Unlike `align-items`, which aligns items within each flex line, `align-content` distributes the flex lines themselves.

# 🗁 Gap

The `gap` property controls the spacing between flex items.

It is often preferable to margins when creating consistent spacing between items.

```css
.container {
    display: flex;
    gap: 20px;
}
```

The `row-gap` and `column-gap` properties control spacing independently.

```css
.container {
    display: flex;
    flex-wrap: wrap;

    row-gap: 20px;
    column-gap: 30px;
}
```

The shorthand can specify both values:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px 30px;
}
```

The first value represents row spacing, and the second represents column spacing.

Gap creates space between items and flex lines, but it does not add space around the outer edges of the container.

# 🗁 Order

The `order` property changes the visual order of individual flex items.

The default value is `0`.

```css
.item-one {
    order: 2;
}

.item-two {
    order: 1;
}

.item-three {
    order: 3;
}
```

Items are displayed in ascending order values.

Items with equal `order` values retain their relative source order.

The `order` property changes visual presentation, not the actual DOM order.

For accessibility, keep the source order meaningful and avoid using `order` to create a confusing reading or keyboard-navigation sequence.

# 🗁 Flex Grow

The `flex-grow` property determines how much a flex item can grow when positive free space is available.

The default value is `0`.

```css
.container {
    display: flex;
}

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

The available positive free space is distributed according to the grow factors.

In this example, the grow-factor ratio is:

```text
1 : 2 : 1
```

The second item receives twice as much of the distributed free space as either of the other items.

`flex-grow` does not directly specify an element's final width. The result also depends on the flex base sizes, available space, and other flex sizing constraints.

# 🗁 Flex Shrink

The `flex-shrink` property determines how much a flex item can shrink when the items collectively require more space than available.

The default value is `1`.

```css
.container {
    display: flex;
}

.item-one {
    flex-shrink: 1;
}

.item-two {
    flex-shrink: 0;
}

.item-three {
    flex-shrink: 2;
}
```

A value of `0` prevents the item from shrinking through the flex-shrink algorithm.

Positive values determine proportional shrink distribution, taking the flex base size into account.

An item with a larger flex base size can shrink more than a smaller item even when both have the same `flex-shrink` value.

**Prevent unwanted shrinking**

```css
.sidebar {
    flex-shrink: 0;
    width: 250px;
}
```

This is useful when a sidebar must retain its intended width while neighboring content adjusts.

# 🗁 Flex Basis

The `flex-basis` property defines an item's initial main size before remaining free space is distributed.

```css
.item {
    flex-basis: 200px;
}
```

The meaning of the main size depends on `flex-direction`.

* In a row layout, it generally controls the initial width.
* In a column layout, it generally controls the initial height.

Common values include:

```css
.item-one {
    flex-basis: 200px;
}

.item-two {
    flex-basis: auto;
}

.item-three {
    flex-basis: 0;
}

.item-four {
    flex-basis: 30%;
}
```

The default value is `auto`.

With `auto`, the flex basis is generally based on the item's main-size property when specified, otherwise its content-based sizing rules apply.

# 🗁 Flex Shorthand

The `flex` shorthand combines:

* `flex-grow`
* `flex-shrink`
* `flex-basis`

Syntax:

```css
.item {
    flex: flex-grow flex-shrink flex-basis;
}
```

Examples:

```css
.item-one {
    flex: 1 1 200px;
}

.item-two {
    flex: 0 1 auto;
}

.item-three {
    flex: 0 0 250px;
}
```

Common shorthand values:

| Value | Meaning |
|---|---|
| `flex: initial` | Equivalent to `0 1 auto` |
| `flex: auto` | Equivalent to `1 1 auto` |
| `flex: none` | Equivalent to `0 0 auto` |
| `flex: 1` | Commonly expands to `1 1 0%` |

**Equal-width items**

```css
.container {
    display: flex;
    gap: 20px;
}

.item {
    flex: 1;
}
```

Each item receives an equal share of the available flexible space, subject to sizing constraints.

**Fixed-width item**

```css
.sidebar {
    flex: 0 0 250px;
}
```

The sidebar does not grow or shrink through the flex algorithm and starts with a basis of `250px`.

# 🗁 Align Self

The `align-self` property overrides the container's `align-items` setting for an individual flex item.

Available values include:

* `auto`
* `normal`
* `stretch`
* `flex-start`
* `flex-end`
* `center`
* `baseline`

Example:

```css
.container {
    display: flex;
    align-items: center;
}

.item-one {
    align-self: flex-start;
}

.item-two {
    align-self: center;
}

.item-three {
    align-self: flex-end;
}
```

This allows individual items to use different cross-axis alignment rules.

# 🗁 Auto Margins in Flexbox

Auto margins can absorb available free space inside a flex container.

They are useful for positioning individual items without changing the entire container's alignment.

**Push an item to the right**

```css
.container {
    display: flex;
}

.push-right {
    margin-left: auto;
}
```

**Push an item to the end of a horizontal layout**

```css
.container {
    display: flex;
    align-items: center;
}

.logo {
    margin-right: auto;
}
```

**Center an individual item**

```css
.container {
    display: flex;
}

.item {
    margin: auto;
}
```

Auto margins absorb available free space before alignment properties distribute any remaining free space.

# 🗁 Flexbox and Responsive Design

Flexbox naturally adapts to different available space.

Combining wrapping, flexible sizing, and media queries creates responsive layouts.

**Responsive card layout**

```html
<div class="cards">
    <article class="card">Card One</article>
    <article class="card">Card Two</article>
    <article class="card">Card Three</article>
</div>
```

```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 250px;
    padding: 24px;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
}
```

Cards grow when space is available and wrap onto additional lines when necessary.

**Responsive navigation**

```html
<nav class="navbar">
    <a class="logo" href="/">My Website</a>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </div>
</nav>
```

```css
.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 16px;
}

.nav-links {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.nav-links a {
    text-decoration: none;
    color: #1e293b;
}

@media (max-width: 600px) {
    .navbar {
        flex-direction: column;
        align-items: flex-start;
    }

    .nav-links {
        flex-direction: column;
        gap: 12px;
    }
}
```

# 🗁 Common Flexbox Patterns

**Perfect centering**

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;

    min-height: 100vh;
}
```

This centers an item horizontally and vertically in a typical horizontal writing mode with a row direction.

**Equal-width columns**

```css
.container {
    display: flex;
    gap: 20px;
}

.column {
    flex: 1;
}
```

**Sidebar and main content**

```css
.layout {
    display: flex;
    gap: 24px;
}

.sidebar {
    flex: 0 0 260px;
}

.main-content {
    flex: 1;
    min-width: 0;
}
```

`min-width: 0` allows the main content to shrink below its automatic minimum size when necessary.

**Sticky-footer page structure**

```html
<div class="page">
    <header>Header</header>

    <main>
        Main content
    </main>

    <footer>Footer</footer>
</div>
```

```css
.page {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.page main {
    flex: 1;
}

.page footer {
    padding: 20px;
}
```

The main area expands to fill available vertical space, helping keep the footer at the bottom of short pages.

**Media object pattern**

```css
.media {
    display: flex;
    align-items: flex-start;
    gap: 16px;
}

.media img {
    width: 80px;
    height: 80px;
    object-fit: cover;
    border-radius: 50%;
}

.media-content {
    flex: 1;
    min-width: 0;
}
```

This pattern places an image beside flexible content.

# 🗁 Flexbox and Writing Direction

Flexbox follows the document's writing mode and direction.

The meaning of `row`, `row-reverse`, `flex-start`, and `flex-end` depends on the main axis and writing direction.

For example, in a right-to-left document:

```html
<div dir="rtl" class="container">
    <div>الأول</div>
    <div>الثاني</div>
    <div>الثالث</div>
</div>
```

```css
.container {
    display: flex;
    flex-direction: row;
}
```

The main-start side follows the inline-start direction of the writing mode.

For multilingual interfaces, prefer logical alignment concepts rather than assuming that start always means left or end always means right.

# 🗁 Flexbox vs CSS Grid

Flexbox and Grid are both modern CSS layout systems, but they solve different layout problems.

| Feature | Flexbox | CSS Grid |
|---|---|---|
| Layout model | One-dimensional | Two-dimensional |
| Primary organization | Row or column | Rows and columns |
| Item placement | Mainly sequential | Explicit row and column placement |
| Space distribution | Flexible item sizing | Track sizing and alignment |
| Best suited for | Component-level layouts | Page-level and structured layouts |
| Wrapping | `flex-wrap` | Grid auto-placement |
| Alignment | Main and cross axes | Grid alignment properties |

Use Flexbox when the layout is primarily organized along one dimension.

Use Grid when precise control over rows and columns is required.

They can also be combined in the same interface.

# 🗁 Flexbox Troubleshooting

**Items are unexpectedly shrinking**

Flex items have a default `flex-shrink` value of `1`.

Prevent shrinking when necessary:

```css
.sidebar {
    flex-shrink: 0;
}
```

**Content overflows a flex item**

Flex items have automatic minimum-size behavior that can prevent them from shrinking below their content-based minimum size.

Allow the item to shrink:

```css
.main-content {
    min-width: 0;
}
```

For column layouts, `min-height: 0` may be necessary when a child needs to shrink within a constrained height.

**Items are not wrapping**

Check whether wrapping is enabled:

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

**Vertical centering does not work**

For a row-oriented container, vertical alignment is controlled by the cross-axis alignment property.

```css
.container {
    display: flex;
    align-items: center;
}
```

For a column-oriented container, vertical alignment is controlled by the main-axis alignment property:

```css
.container {
    display: flex;
    flex-direction: column;
    justify-content: center;
}
```

**Align-content has no visible effect**

`align-content` requires multiple flex lines and available cross-axis space.

Enable wrapping and give the container sufficient dimensions:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
    height: 400px;
}
```

**Gap does not create outer spacing**

`gap` only creates space between items and flex lines.

Use padding on the container when outer spacing is also required:

```css
.container {
    display: flex;
    gap: 20px;
    padding: 20px;
}
```

# 🗁 Common Mistakes

* Applying `justify-content` when the intended alignment is on the cross axis.
* Confusing `align-items` with `align-content`.
* Forgetting that `align-content` works with multiple flex lines.
* Assuming `flex-basis` always represents width.
* Using `flex-shrink: 0` without considering overflow on small screens.
* Forgetting that only direct children become flex items.
* Using `order` to create a visual sequence that conflicts with DOM and keyboard order.
* Expecting `gap` to create space around the container edges.
* Assuming `flex: 1` always means exactly equal final dimensions regardless of content constraints.
* Forgetting `min-width: 0` when flexible content contains long or unbreakable content.
* Using Flexbox for complex two-dimensional page layouts when Grid may be more suitable.

# 🗁 Best Practices

* Use Flexbox for one-dimensional layouts and component alignment.
* Prefer `gap` for consistent spacing between flex items.
* Use `flex-wrap: wrap` when items should adapt to available space.
* Use `min-width: 0` for flexible content that must shrink.
* Use `flex: 0 0 <size>` for fixed-size items when appropriate.
* Prefer logical layout concepts when building multilingual interfaces.
* Keep the DOM order meaningful for accessibility.
* Avoid unnecessary fixed widths and heights.
* Combine Flexbox with CSS Grid when each layout system has a clear responsibility.
* Use browser developer tools to inspect flex containers, item sizes, and alignment.

# 🗁 Key Takeaways

* Flexbox is a one-dimensional CSS layout system.
* A flex container is created with `display: flex` or `display: inline-flex`.
* Direct children of a flex container become flex items.
* `flex-direction` determines the main axis.
* `flex-wrap` controls whether items can move onto additional lines.
* `justify-content` distributes items along the main axis.
* `align-items` aligns items along the cross axis.
* `align-content` distributes multiple flex lines.
* `gap` creates consistent spacing between items.
* `flex-grow`, `flex-shrink`, and `flex-basis` control flexible item sizing.
* `flex` combines the three sizing properties.
* `align-self` overrides cross-axis alignment for an individual item.
* Auto margins can position individual items within a flex container.
* Flexbox is particularly effective for navigation, cards, toolbars, and component-level layouts.

# 🗁 Further Learning

* [MDN — CSS Flexible Box Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
* [MDN — Basic Concepts of Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)
* [MDN — Aligning Items in a Flex Container](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Aligning_items_in_a_flex_container)
* [MDN — Controlling Ratios of Flex Items](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Controlling_ratios_of_flex_items_along_the_main_axis)
* [MDN — Mastering Wrapping of Flex Items](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Mastering_wrapping_of_flex_items)
* [CSS Tricks — A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [Flexbox Froggy](https://flexboxfroggy.com/) — Interactive Flexbox practice
