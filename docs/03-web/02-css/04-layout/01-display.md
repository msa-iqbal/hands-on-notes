# CSS Display

The CSS `display` property determines how an HTML element participates in the layout system.

It controls:

* Whether an element generates a layout box.
* How an element behaves in relation to surrounding elements.
* How its child elements are arranged.
* Whether an element behaves as a block, inline, flex, grid, or another layout type.

Example:

```css
.container {
  display: block;
}
```

The `display` property is one of the fundamental tools for controlling CSS layouts.

# 🗁 Common Display Values

| Value | Description |
| --- | --- |
| `block` | Creates a block-level box. |
| `inline` | Creates an inline-level box. |
| `inline-block` | Behaves inline while supporting block-style dimensions. |
| `none` | Removes the element and its descendants from the layout. |
| `flex` | Creates a flex container. |
| `inline-flex` | Creates an inline-level flex container. |
| `grid` | Creates a grid container. |
| `inline-grid` | Creates an inline-level grid container. |
| `flow-root` | Creates a block container with a new formatting context. |
| `contents` | Removes the element's own principal box while keeping its children in the layout. |

# 🗁 Block Elements

A block-level element generally:

* Starts on a new line.
* Occupies the available inline space by default.
* Supports `width` and `height`.
* Supports margin and padding on all sides.
* Participates in normal block layout.

Example:

```html
<div class="box">First Box</div>
<div class="box">Second Box</div>
```

```css
.box {
  display: block;
  width: 200px;
  height: 80px;
  background-color: lightblue;
  margin-bottom: 10px;
}
```

The elements appear vertically, one after another.

Common block-level HTML elements include:

* `div`
* `p`
* `section`
* `article`
* `header`
* `footer`
* `main`

# 🗁 Inline Elements

An inline-level element participates in the inline formatting context.

Characteristics:

* Does not normally start on a new line.
* Occupies only the space required by its content.
* `width` and `height` generally do not apply to non-replaced inline elements.
* Horizontal margins and padding are supported.
* Vertical padding and borders can visually extend beyond the line box.

Example:

```html
<p>
  Learn <span class="highlight">HTML</span>,
  <span class="highlight">CSS</span>, and JavaScript.
</p>
```

```css
.highlight {
  display: inline;
  color: blue;
  font-weight: bold;
}
```

The elements remain within the same line when sufficient space is available.

Common inline elements include:

* `span`
* `a`
* `strong`
* `em`
* `code`
* `label`

# 🗁 Inline-Block Elements

`inline-block` combines characteristics of inline and block-level boxes.

Characteristics:

* Participates in inline formatting.
* Does not force a new line.
* Supports explicit width and height.
* Supports margins and padding on all sides.
* Can be aligned with surrounding inline content.

Example:

```html
<div class="item">Item One</div>
<div class="item">Item Two</div>
<div class="item">Item Three</div>
```

```css
.item {
  display: inline-block;
  width: 120px;
  height: 80px;
  padding: 10px;
  margin: 5px;
  background-color: lightgreen;
}
```

The elements can appear side by side while maintaining their specified dimensions.

# 🗁 Display None

`display: none` removes an element's box from the layout.

```css
.hidden {
  display: none;
}
```

The element:

* Does not occupy layout space.
* Does not affect the positioning of surrounding elements.
* Is generally removed from the accessibility tree.

To show it again:

```css
.hidden {
  display: block;
}
```

Use `display: none` when an element should not participate in the rendered layout.

# 🗁 Visibility Hidden vs Display None

Both properties hide an element visually, but they behave differently.

| Property | Visible | Occupies Space | Participates in Layout |
| --- | --- | --- | --- |
| `display: none` | No | No | No |
| `visibility: hidden` | No | Yes | Yes |
| `opacity: 0` | No | Yes | Yes |

Example:

```css
.element-one {
  display: none;
}

.element-two {
  visibility: hidden;
}

.element-three {
  opacity: 0;
}
```

Important differences:

* `display: none` removes the element's layout box.
* `visibility: hidden` preserves its layout space.
* `opacity: 0` makes the element transparent but does not automatically disable pointer interaction or keyboard focus.

# 🗁 Display Flex

`display: flex` creates a flex container.

Its direct children become flex items and participate in the Flexbox layout algorithm.

```css
.container {
  display: flex;
  gap: 16px;
}
```

Flexbox is useful for:

* Navigation bars.
* Toolbars.
* Card layouts.
* Centering content.
* Aligning elements horizontally or vertically.

Flexbox properties are covered in the dedicated Flexbox section.

# 🗁 Display Grid

`display: grid` creates a grid container.

Its direct children become grid items.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

CSS Grid is useful for:

* Page layouts.
* Product galleries.
* Dashboard interfaces.
* Card grids.
* Two-dimensional layouts.

Grid properties are covered in the dedicated CSS Grid section.

# 🗁 Display Flow-Root

`display: flow-root` creates a block container that establishes a new block formatting context.

It is useful for containing floated child elements without using clearfix hacks.

```html
<div class="container">
  <img src="photo.jpg" alt="Example photo">
  <p>
    Text content flows around the floated image.
  </p>
</div>
```

```css
.container {
  display: flow-root;
}

.container img {
  float: left;
  margin-right: 16px;
}
```

The container accounts for its floated descendants when calculating its height.

# 🗁 Display Contents

`display: contents` removes the element's own principal box while allowing its children to participate in the parent's layout.

Example:

```html
<div class="container">
  <div class="wrapper">
    <div class="item">One</div>
    <div class="item">Two</div>
  </div>
</div>
```

```css
.container {
  display: flex;
  gap: 16px;
}

.wrapper {
  display: contents;
}
```

The wrapper does not generate its own principal layout box, so its children participate directly in the flex layout.

Use this property carefully because its interaction with accessibility and semantic structure can vary across browser and assistive-technology combinations.

# 🗁 Outer and Inner Display Types

Modern CSS defines display behavior using two dimensions:

* Outer display type: Determines how the element participates in its surrounding layout.
* Inner display type: Determines how the element lays out its children.

For example:

```css
.container {
  display: block flex;
}
```

This means:

* `block`: The element participates as a block-level box externally.
* `flex`: Its children are arranged using Flexbox internally.

Similarly:

```css
.container {
  display: inline grid;
}
```

This creates an inline-level grid container.

Traditional single-keyword values remain valid:

```css
.block {
  display: block;
}

.flex {
  display: flex;
}

.grid {
  display: grid;
}
```

The two-keyword syntax makes the relationship between outer and inner display behavior explicit.

# 🗁 Practical Example: Navigation Bar

```html
<nav class="navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/services">Services</a>
  <a href="/contact">Contact</a>
</nav>
```

```css
.navigation {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 16px;
  background-color: #222;
}

.navigation a {
  color: white;
  text-decoration: none;
}
```

The navigation links are arranged horizontally using Flexbox.

# 🗁 Best Practices

* Use `block` for elements that should occupy their own layout row.
* Use `inline` for text-level elements.
* Use `inline-block` when inline placement and explicit dimensions are both required.
* Use `display: none` when an element should not occupy layout space.
* Use `visibility: hidden` when an element should remain in the layout but become invisible.
* Use Flexbox for one-dimensional layouts.
* Use Grid for two-dimensional layouts.
* Use `flow-root` when a block container needs to contain floated descendants.
* Preserve meaningful HTML semantics when changing display behavior.
* Remember that `display` controls layout behavior, not the semantic meaning of an HTML element.

# 🗁 Key Takeaways

* The `display` property controls how elements participate in CSS layout.
* `block`, `inline`, and `inline-block` define common layout behaviors.
* `none` removes an element's box from the layout.
* `flex` and `grid` establish modern layout systems.
* `flow-root` creates a new block formatting context.
* `contents` removes an element's principal box while retaining its children in the layout.
* Modern display syntax separates outer and inner display types.
* Understanding display behavior is essential for building structured, responsive interfaces.
