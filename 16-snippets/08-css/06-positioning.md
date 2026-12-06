# CSS Positioning

CSS positioning controls how elements are placed within a document and how they relate to their containing blocks, surrounding elements, and viewport.

The `position` property determines the positioning scheme used by an element.

CSS positioning is essential for building:

* Navigation menus
* Dropdown menus
* Tooltips
* Modal dialogs
* Sticky headers
* Floating buttons
* Notification badges
* Overlays
* Fixed sidebars
* Layered interfaces

# 🗁 Understanding the Position Property

The `position` property accepts five commonly used values:

| Value | Description |
|---|---|
| `static` | Default positioning in normal document flow |
| `relative` | Remains in normal flow but can be visually offset |
| `absolute` | Removed from normal flow and positioned relative to a containing block |
| `fixed` | Removed from normal flow and usually positioned relative to the viewport |
| `sticky` | Behaves relatively until a scrolling threshold is reached |

Basic syntax:

```css
.element {
    position: relative;
}
```

The positioning properties work with offsets such as:

* `top`
* `right`
* `bottom`
* `left`
* `inset`
* `inset-block`
* `inset-inline`

Example:

```css
.element {
    position: absolute;
    top: 20px;
    left: 30px;
}
```

These offsets specify the position of the element according to its positioning scheme and containing block.

# 🗁 Static Positioning

`position: static` is the default positioning behavior of HTML elements.

Static elements follow the normal document flow.

```css
.element {
    position: static;
}
```

Characteristics:

* Elements appear in their normal document order.
* Block elements normally occupy their available horizontal space.
* Inline elements participate in inline formatting.
* `top`, `right`, `bottom`, and `left` do not reposition static elements.
* Static elements do not establish a containing block for absolutely positioned descendants merely because they are positioned with `static`.

Example:

```html
<div class="box box-one">First</div>
<div class="box box-two">Second</div>
<div class="box box-three">Third</div>
```

```css
.box {
    padding: 20px;
    margin-bottom: 10px;
    background-color: lightblue;
    position: static;
}
```

The elements remain in their normal document flow.

# 🗁 Relative Positioning

`position: relative` keeps an element in the normal document flow but allows it to be visually offset from its original position.

```css
.element {
    position: relative;
    top: 20px;
    left: 30px;
}
```

The element moves:

* 20 pixels downward.
* 30 pixels to the right.

Its original space remains reserved in the document flow.

Example:

```html
<div class="box">Normal Element</div>
<div class="box relative">Relative Element</div>
<div class="box">Another Element</div>
```

```css
.box {
    padding: 20px;
    margin: 10px;
    background-color: lightblue;
}

.relative {
    position: relative;
    top: 20px;
    left: 30px;
    background-color: orange;
}
```

The relative element moves visually, but the following element does not move into its original space.

**Relative positioning as a containing block**

A relatively positioned element can establish the containing block for absolutely positioned descendants.

```html
<div class="card">
    <h2>Product</h2>
    <span class="badge">New</span>
</div>
```

```css
.card {
    position: relative;
    padding: 30px;
    border: 1px solid #ccc;
}

.badge {
    position: absolute;
    top: 10px;
    right: 10px;
}
```

The badge is positioned relative to the card's padding box.

This is one of the most common practical uses of `position: relative`.

# 🗁 Absolute Positioning

`position: absolute` removes an element from normal document flow and positions it relative to its containing block.

```css
.element {
    position: absolute;
    top: 20px;
    right: 30px;
}
```

An absolutely positioned element:

* Does not reserve its original space in normal flow.
* Can overlap other elements.
* Uses its containing block to resolve positional offsets.
* Can be layered using `z-index`.
* Does not affect the normal flow of sibling elements.

**Containing block**

For an absolutely positioned element, the containing block is generally established by the nearest ancestor that establishes an absolute-positioning containing block.

Common examples include ancestors with:

* `position: relative`
* `position: absolute`
* `position: fixed`
* `position: sticky`

Other CSS properties, including certain transform and containment properties, can also establish containing blocks.

Example:

```html
<div class="parent">
    <div class="child">Absolute Element</div>
</div>
```

```css
.parent {
    position: relative;
    width: 400px;
    height: 250px;
    background-color: lightblue;
}

.child {
    position: absolute;
    top: 20px;
    right: 20px;

    padding: 15px;
    background-color: orange;
}
```

The child is positioned relative to the parent rather than the viewport.

**Absolute positioning without a positioned ancestor**

If no ancestor establishes the relevant containing block, an absolutely positioned element generally uses the initial containing block.

For typical web documents, this is associated with the viewport-sized initial containing block, although the exact behavior depends on the document and layout context.

# 🗁 Fixed Positioning

`position: fixed` removes an element from normal document flow and usually positions it relative to the viewport.

```css
.element {
    position: fixed;
    top: 20px;
    right: 20px;
}
```

Characteristics:

* The element does not reserve space in normal document flow.
* It generally remains in the same viewport position while the document scrolls.
* It can overlap other content.
* Its stacking behavior can be controlled with `z-index`.
* Certain ancestor properties can establish a different containing block.

**Fixed navigation bar**

```html
<header class="navbar">
    My Website
</header>

<main>
    <h1>Welcome</h1>
    <p>Page content goes here.</p>
</main>
```

```css
.navbar {
    position: fixed;
    top: 0;
    left: 0;

    width: 100%;
    padding: 20px;

    background-color: #1e293b;
    color: white;
    z-index: 1000;
}

main {
    padding-top: 80px;
}
```

The additional top padding prevents the fixed navigation bar from covering the beginning of the page content.

**Floating action button**

```html
<button class="floating-button">
    +
</button>
```

```css
.floating-button {
    position: fixed;
    right: 24px;
    bottom: 24px;

    width: 56px;
    height: 56px;

    border: none;
    border-radius: 50%;

    background-color: #2563eb;
    color: white;

    font-size: 28px;
    cursor: pointer;
}
```

The button stays near the bottom-right corner of the viewport while scrolling.

**Fixed positioning and transformed ancestors**

A fixed element is not always positioned relative to the viewport.

An ancestor with certain properties, such as `transform`, `filter`, or `perspective`, can establish a containing block for fixed descendants.

Example:

```css
.wrapper {
    transform: translateZ(0);
}

.fixed-child {
    position: fixed;
    top: 20px;
    right: 20px;
}
```

The fixed child may be positioned relative to `.wrapper` rather than the viewport.

This is important when debugging fixed elements inside transformed application components.

# 🗁 Sticky Positioning

`position: sticky` combines aspects of relative and fixed positioning.

An element behaves like a relatively positioned element until it reaches a specified scrolling threshold. It then sticks within the boundaries of its containing block.

```css
.element {
    position: sticky;
    top: 0;
}
```

Characteristics:

* The element remains in normal document flow.
* It can stick when a scroll threshold is reached.
* It remains constrained by its containing block.
* At least one relevant inset threshold should be specified.
* Its behavior depends on the nearest scroll container.

**Sticky header**

```html
<header class="header">
    Sticky Header
</header>

<main>
    <p>Long page content...</p>
</main>
```

```css
.header {
    position: sticky;
    top: 0;

    padding: 20px;
    background-color: #1e293b;
    color: white;

    z-index: 100;
}
```

The header sticks to the top of its scrolling area when it reaches the specified threshold.

**Sticky sidebar**

```html
<div class="layout">
    <aside class="sidebar">
        Sidebar Content
    </aside>

    <main class="content">
        Long Main Content
    </main>
</div>
```

```css
.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 24px;
}

.sidebar {
    position: sticky;
    top: 20px;
    align-self: start;
}

.content {
    min-height: 200vh;
}
```

The sidebar remains near the top while its containing block has sufficient scrollable space.

**Important sticky behavior**

Sticky positioning can fail to behave as expected when:

* No inset threshold is specified.
* An ancestor creates an unexpected scrolling mechanism.
* The sticky element is constrained by a parent that is not tall enough.
* The element's own size prevents it from moving as expected.
* Grid or flex alignment causes the item to stretch across its available area.

For example, a sticky grid item may need:

```css
.sidebar {
    position: sticky;
    top: 20px;
    align-self: start;
}
```

# 🗁 Position Offsets

The offset properties control the position of positioned elements.

| Property | Description |
|---|---|
| `top` | Offset from the top inset edge |
| `right` | Offset from the right inset edge |
| `bottom` | Offset from the bottom inset edge |
| `left` | Offset from the left inset edge |

Example:

```css
.box {
    position: absolute;

    top: 20px;
    right: 30px;
    bottom: 10px;
    left: 40px;
}
```

For an absolutely positioned element, these offsets can define its position and available size within the containing block.

**Negative offsets**

Negative values are valid.

```css
.element {
    position: relative;
    top: -10px;
    left: -20px;
}
```

This moves the element upward and to the left relative to its original position.

**Percentage offsets**

Percentage offsets are calculated relative to the corresponding dimension of the containing block.

```css
.element {
    position: absolute;
    top: 10%;
    left: 20%;
}
```

For example, `top: 10%` uses the containing block's height, while `left: 20%` uses its width.

# 🗁 Inset Properties

The `inset` property is a shorthand for the physical offset properties.

```css
.element {
    position: absolute;
    inset: 10px;
}
```

Equivalent declaration:

```css
.element {
    position: absolute;

    top: 10px;
    right: 10px;
    bottom: 10px;
    left: 10px;
}
```

Different values can be supplied:

```css
.element {
    position: absolute;
    inset: 10px 20px;
}
```

This sets:

* Top and bottom: `10px`
* Left and right: `20px`

Another example:

```css
.element {
    position: absolute;
    inset: 10px 20px 30px 40px;
}
```

The values follow the same order as the `margin` shorthand:

```text
top right bottom left
```

**Inset block and inline**

Logical inset properties adapt to the writing mode and text direction.

```css
.element {
    position: absolute;

    inset-block-start: 10px;
    inset-block-end: 20px;

    inset-inline-start: 15px;
    inset-inline-end: 25px;
}
```

Shorthand forms:

```css
.element {
    position: absolute;

    inset-block: 10px 20px;
    inset-inline: 15px 25px;
}
```

These properties are particularly useful for multilingual layouts.

# 🗁 Centering with Positioning

Absolute positioning can center an element within a positioned parent.

**Horizontal and vertical centering**

```html
<div class="parent">
    <div class="child">
        Centered Content
    </div>
</div>
```

```css
.parent {
    position: relative;
    width: 400px;
    height: 300px;

    background-color: #e2e8f0;
}

.child {
    position: absolute;

    top: 50%;
    left: 50%;

    transform: translate(-50%, -50%);
}
```

The `top` and `left` properties move the child's top-left corner to the parent's center.

The `transform` shifts the child backward by half of its own dimensions.

**Horizontal centering**

```css
.child {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
}
```

**Vertical centering**

```css
.child {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
}
```

For simple centering, Flexbox or Grid is often easier to maintain.

Flexbox example:

```css
.parent {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

Grid example:

```css
.parent {
    display: grid;
    place-items: center;
}
```

# 🗁 Z-Index

The `z-index` property controls the stacking order of positioned elements and certain other layout items.

Elements with higher stacking levels generally appear in front of elements with lower stacking levels within the same stacking context.

```css
.element-one {
    position: absolute;
    z-index: 1;
}

.element-two {
    position: absolute;
    z-index: 2;
}
```

The second element appears above the first when they overlap and participate in the same stacking context.

**Negative z-index**

```css
.background {
    position: absolute;
    z-index: -1;
}
```

Negative values place an element behind other elements within its stacking context, subject to the stacking rules of its ancestors.

**Auto value**

```css
.element {
    position: relative;
    z-index: auto;
}
```

`auto` is the default value.

It generally means the element does not establish a new stacking context solely because of its `z-index` value.

# 🗁 Stacking Context

A stacking context is an independent three-dimensional stacking environment used to determine how elements are painted.

Stacking contexts are created by several CSS conditions.

Common examples include:

* The root element.
* Positioned elements with a `z-index` other than `auto`.
* Elements with `position: fixed` or `position: sticky`.
* Flex or grid items with a `z-index` other than `auto`.
* Elements with `opacity` less than `1`.
* Elements with transforms other than `none`.
* Elements with filters other than `none`.
* Elements with certain containment properties.
* Elements using `isolation: isolate`.

Example:

```html
<div class="parent">
    <div class="child">Child</div>
</div>

<div class="overlay">
    Overlay
</div>
```

```css
.parent {
    position: relative;
    z-index: 1;
}

.child {
    position: absolute;
    z-index: 9999;
}

.overlay {
    position: relative;
    z-index: 2;
}
```

Even though `.child` has a very high `z-index`, it remains inside the stacking context created by `.parent`.

The `.overlay` can appear above the entire parent stacking context.

```mermaid
flowchart TD
    A["Root Stacking Context"] --> B["Parent Context: z-index 1"]
    A --> C["Overlay Context: z-index 2"]
    B --> D["Child: z-index 9999"]
    C --> E["Overlay Content"]
```

The child's `z-index` is compared within its parent stacking context, not directly against the overlay's stacking level.

**Common stacking-context troubleshooting**

When an element refuses to appear above another element:

* Inspect its ancestor stacking contexts.
* Check whether an ancestor has `transform`.
* Check whether an ancestor has `opacity` below `1`.
* Check whether an ancestor has a lower stacking level.
* Check whether the element is trapped inside another stacking context.
* Inspect the stacking order using browser developer tools.

Increasing `z-index` repeatedly does not solve every stacking problem.

# 🗁 Overflow and Positioning

The `overflow` property controls what happens when content exceeds an element's box.

Common values:

| Value | Description |
|---|---|
| `visible` | Content can extend outside the box |
| `hidden` | Overflow is clipped |
| `clip` | Overflow is clipped without creating a scroll container |
| `scroll` | Scrollbars are provided |
| `auto` | Scrollbars appear when needed |

Example:

```css
.container {
    width: 300px;
    height: 200px;
    overflow: auto;
}
```

Overflow can affect sticky positioning because sticky elements use their nearest relevant scroll container.

**Clipping positioned elements**

```css
.parent {
    position: relative;
    overflow: hidden;
}

.child {
    position: absolute;
    top: -20px;
    left: -20px;
}
```

Parts of the child outside the parent's clipping area may not be visible.

This is useful for image cards and decorative effects, but it can unintentionally hide dropdowns and tooltips.

# 🗁 Transform and Positioning

The `transform` property changes an element's visual coordinate system.

It can move, rotate, scale, or skew an element.

Example:

```css
.element {
    transform: translate(20px, 30px);
}
```

Unlike relative positioning, transforms do not change the element's position in normal document flow.

**Translate**

```css
.element {
    transform: translateX(20px);
}
```

Moves an element along the horizontal axis.

**Scale**

```css
.element {
    transform: scale(1.1);
}
```

Scales an element to 110% of its original size.

**Rotate**

```css
.element {
    transform: rotate(45deg);
}
```

Rotates an element by 45 degrees.

**Combined transforms**

```css
.element {
    transform: translate(20px, 10px) rotate(5deg) scale(1.05);
}
```

Transforms can also create stacking contexts and containing blocks for positioned descendants.

# 🗁 Positioning and the Containing Block

A containing block determines the reference area used to calculate the size and position of an element.

The containing block depends on the element's positioning scheme.

| Positioning | Typical containing block |
|---|---|
| `static` | Normal formatting context |
| `relative` | Normal flow position |
| `absolute` | Nearest ancestor establishing an absolute-positioning containing block |
| `fixed` | Viewport or an ancestor establishing a fixed-positioning containing block |
| `sticky` | Normal flow layout constrained by its scroll container and containing block |

For absolutely positioned elements, the containing block is commonly established by the padding box of the nearest qualifying ancestor.

Understanding containing blocks is essential when positioning nested elements.

# 🗁 Positioning and Normal Document Flow

Normal document flow determines how elements occupy space before positioning adjustments are applied.

The following positioning schemes have different effects:

| Position | Participates in normal flow | Keeps original space |
|---|---|---|
| `static` | Yes | Yes |
| `relative` | Yes | Yes |
| `absolute` | No | No |
| `fixed` | No | No |
| `sticky` | Yes | Yes |

Example:

```html
<div class="box">One</div>
<div class="box relative">Two</div>
<div class="box absolute">Three</div>
<div class="box">Four</div>
```

```css
.box {
    padding: 20px;
    margin: 10px;
    background-color: lightblue;
}

.relative {
    position: relative;
    top: 20px;
}

.absolute {
    position: absolute;
    top: 100px;
    left: 200px;
}
```

The relative element keeps its original space, while the absolutely positioned element is removed from normal flow.

# 🗁 Dropdown Menu Positioning

Dropdown menus commonly use a relatively positioned parent and an absolutely positioned menu.

```html
<nav class="navigation">
    <div class="dropdown">
        <button class="dropdown-button">
            Services
        </button>

        <div class="dropdown-menu">
            <a href="#web">Web Development</a>
            <a href="#design">UI Design</a>
            <a href="#support">Support</a>
        </div>
    </div>
</nav>
```

```css
.dropdown {
    position: relative;
    display: inline-block;
}

.dropdown-menu {
    display: none;

    position: absolute;
    top: 100%;
    left: 0;

    min-width: 200px;
    padding: 8px;

    background-color: white;
    border: 1px solid #e2e8f0;
    box-shadow: 0 8px 20px rgb(0 0 0 / 10%);
    z-index: 100;
}

.dropdown:hover .dropdown-menu,
.dropdown:focus-within .dropdown-menu {
    display: block;
}

.dropdown-menu a {
    display: block;
    padding: 10px;
    color: #1e293b;
    text-decoration: none;
}
```

The menu is positioned relative to the dropdown wrapper.

Using `:focus-within` allows keyboard users to reveal the menu while interacting with its descendants.

For production interfaces, consider explicit keyboard interaction and accessible menu behavior.

# 🗁 Notification Badge Positioning

A notification badge can be positioned relative to an icon or button.

```html
<button class="notification">
    Notifications
    <span class="notification-badge">3</span>
</button>
```

```css
.notification {
    position: relative;
    padding: 12px 20px;
}

.notification-badge {
    position: absolute;
    top: -8px;
    right: -8px;

    min-width: 20px;
    height: 20px;

    display: grid;
    place-items: center;

    padding: 2px;
    border-radius: 50%;

    background-color: red;
    color: white;
    font-size: 12px;
}
```

The badge is positioned relative to the notification button.

# 🗁 Modal Overlay Positioning

A modal overlay commonly uses fixed positioning to cover the viewport.

```html
<div class="modal-overlay">
    <div class="modal">
        <h2>Confirm Action</h2>
        <p>Are you sure you want to continue?</p>

        <button>Cancel</button>
        <button>Confirm</button>
    </div>
</div>
```

```css
.modal-overlay {
    position: fixed;
    inset: 0;

    display: grid;
    place-items: center;

    padding: 20px;
    background-color: rgb(0 0 0 / 50%);

    z-index: 1000;
}

.modal {
    width: min(100%, 500px);
    padding: 24px;

    background-color: white;
    border-radius: 12px;
}
```

The overlay covers the viewport, and Grid centers the modal.

For production applications, modal behavior should also include focus management, keyboard interaction, and appropriate dialog semantics.

# 🗁 Responsive Positioning

Positioning should adapt to different screen sizes.

Example:

```css
.sidebar {
    position: sticky;
    top: 20px;
}

@media (max-width: 768px) {
    .sidebar {
        position: static;
    }
}
```

On smaller screens, the sidebar returns to normal document flow.

**Responsive floating button**

```css
.floating-button {
    position: fixed;
    right: 24px;
    bottom: 24px;
}

@media (max-width: 480px) {
    .floating-button {
        right: 12px;
        bottom: 12px;
    }
}
```

Use media queries when positioning requirements change significantly across screen sizes.

# 🗁 Logical Positioning Properties

Logical properties express positioning relative to writing direction rather than physical screen directions.

Physical properties:

```css
.element {
    top: 10px;
    right: 20px;
    bottom: 10px;
    left: 20px;
}
```

Logical properties:

```css
.element {
    inset-block-start: 10px;
    inset-inline-end: 20px;
    inset-block-end: 10px;
    inset-inline-start: 20px;
}
```

Logical properties adapt to different writing modes and text directions.

Useful logical properties include:

| Property | Purpose |
|---|---|
| `inset-block-start` | Block-start offset |
| `inset-block-end` | Block-end offset |
| `inset-inline-start` | Inline-start offset |
| `inset-inline-end` | Inline-end offset |
| `inset-block` | Block-axis shorthand |
| `inset-inline` | Inline-axis shorthand |
| `inset` | Physical inset shorthand |

# 🗁 Anchor Positioning

CSS Anchor Positioning is a modern CSS feature that allows an element to be positioned relative to another element designated as an anchor.

It can simplify certain floating UI patterns such as tooltips, popovers, and contextual menus.

A basic example:

```html
<button class="anchor">
    Open Information
</button>

<div class="popover">
    Additional information
</div>
```

```css
.anchor {
    anchor-name: --information-anchor;
}

.popover {
    position: absolute;
    position-anchor: --information-anchor;

    top: anchor(bottom);
    left: anchor(left);

    margin-top: 8px;
}
```

The button establishes an anchor name, and the popover references that anchor.

Anchor positioning supports more advanced placement and fallback strategies. Browser support and implementation details should be checked before using it as a production dependency.

Reference: [MDN — CSS Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning)

# 🗁 Common Positioning Patterns

**Top-right close button**

```css
.modal {
    position: relative;
}

.close-button {
    position: absolute;
    top: 12px;
    right: 12px;
}
```

**Image overlay**

```css
.image-card {
    position: relative;
    overflow: hidden;
}

.image-card img {
    display: block;
    width: 100%;
}

.image-card .caption {
    position: absolute;
    inset: auto 0 0;

    padding: 20px;
    color: white;
    background: linear-gradient(
        transparent,
        rgb(0 0 0 / 70%)
    );
}
```

**Back-to-top button**

```css
.back-to-top {
    position: fixed;
    right: 20px;
    bottom: 20px;
    z-index: 100;
}
```

**Sticky table header**

```css
.table-container {
    max-height: 400px;
    overflow: auto;
}

thead th {
    position: sticky;
    top: 0;
    background-color: #e2e8f0;
    z-index: 2;
}
```

**Overlapping cards**

```css
.card-wrapper {
    position: relative;
}

.card {
    position: relative;
    z-index: 1;
}

.card-featured {
    position: relative;
    z-index: 2;
    margin-top: -30px;
}
```

# 🗁 Common Mistakes

* Using absolute positioning for entire page layouts that should use Grid or Flexbox.
* Forgetting to establish a positioned ancestor for an absolutely positioned child.
* Assuming `position: fixed` always uses the viewport as its containing block.
* Expecting relative positioning to remove an element from normal flow.
* Forgetting that absolute and fixed elements do not reserve their original space.
* Using large `z-index` values without understanding stacking contexts.
* Assuming a child can escape its parent's stacking context by increasing `z-index`.
* Forgetting that sticky positioning needs a suitable inset threshold.
* Creating sticky elements inside containers that do not provide sufficient scrolling space.
* Ignoring overflow and scroll-container behavior when debugging sticky elements.
* Forgetting that `overflow: hidden` can clip positioned descendants.
* Using physical offsets in multilingual interfaces when logical properties would be more appropriate.
* Overusing absolute positioning for layouts that should adapt naturally to content.
* Forgetting to account for fixed headers when designing page spacing.

# 🗁 Best Practices

* Use normal document flow for ordinary content layouts.
* Use `position: relative` to establish containing blocks for absolutely positioned descendants.
* Use absolute positioning for badges, overlays, decorative elements, and local component placement.
* Use fixed positioning for viewport-level controls when appropriate.
* Use sticky positioning for elements that should remain visible within a scrolling region.
* Use Grid and Flexbox for the main structure of responsive interfaces.
* Understand stacking contexts before changing `z-index`.
* Prefer `inset` and logical inset properties where appropriate.
* Test positioning at different viewport sizes.
* Consider keyboard navigation and accessibility when implementing dropdowns and overlays.
* Inspect containing blocks, overflow, and stacking contexts in browser developer tools.
* Avoid unnecessary fixed dimensions that cause content to overflow.

# 🗁 Key Takeaways

* The `position` property controls how elements are positioned in a document.
* `static` is the default positioning scheme.
* `relative` keeps the element in normal flow while allowing visual offsets.
* `absolute` removes the element from normal flow and positions it relative to a containing block.
* `fixed` generally positions an element relative to the viewport.
* `sticky` combines normal-flow positioning with scroll-dependent sticking behavior.
* `top`, `right`, `bottom`, and `left` control physical offsets.
* `inset` provides a shorthand for physical offsets.
* Logical inset properties adapt to writing direction.
* `z-index` controls stacking order within stacking contexts.
* Stacking contexts determine how overlapping elements are painted.
* `overflow` can affect clipping and sticky positioning.
* Transforms can affect stacking contexts and containing blocks.
* Grid and Flexbox are generally better choices for complete page layouts.
* Understanding containing blocks and stacking contexts is essential for debugging complex interfaces.

# 🗁 Further Learning

* [MDN — CSS Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
* [MDN — Positioning](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Positioning)
* [MDN — Understanding the Containing Block](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_display/Containing_block)
* [MDN — Stacking Context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context)
* [MDN — Z-Index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)
* [MDN — Inset](https://developer.mozilla.org/en-US/docs/Web/CSS/inset)
* [MDN — Overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
* [MDN — CSS Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning)
* [CSS Tricks — Absolute, Relative, Fixed, and Sticky Positioning](https://css-tricks.com/absolute-relative-fixed-positioining-how-do-they-differ/)
