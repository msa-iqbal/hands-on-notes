# CSS Stacking Context

A stacking context is an independent three-dimensional rendering environment in which HTML elements are arranged along the z-axis according to CSS painting rules.

It determines how overlapping elements are displayed in front of or behind one another.

Every web page has a root stacking context created by the root HTML element.

Additional stacking contexts can be created by elements with specific CSS properties.

A stacking context behaves like an independent layer group:

* Its child elements are stacked within that context.
* Its stacking order is determined within its parent context.
* The entire context is treated as a single unit in its parent.
* Child elements cannot escape their ancestor's stacking context by increasing their `z-index`.

# 🗁 Understanding the Z-Axis

CSS layout primarily works with two dimensions:

* X-axis: Horizontal direction.
* Y-axis: Vertical direction.
* Z-axis: Visual stacking depth.

When elements overlap, the browser determines which elements appear in front of others using stacking and painting rules.

Example:

```css
.box-one {
  position: absolute;
  z-index: 1;
}

.box-two {
  position: absolute;
  z-index: 2;
}
```

When both elements belong to the same stacking context, `box-two` generally appears in front of `box-one`.

# 🗁 How Stacking Contexts Work

Consider this structure:

```html
<div class="parent">
  <div class="child">Child</div>
</div>

<div class="sibling">Sibling</div>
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

.sibling {
  position: relative;
  z-index: 2;
}
```

Although the child has `z-index: 9999`, it cannot appear above the sibling simply because of that large value.

The parent establishes a stacking context with a stacking level of `1`.

The sibling belongs to the parent stacking context and has a stacking level of `2`.

The browser compares the parent stacking contexts first:

```text
Root Stacking Context
│
├── Parent Context (z-index: 1)
│   └── Child (z-index: 9999)
│
└── Sibling (z-index: 2)
```

The sibling's stacking context level is higher than the parent's.

Therefore, the entire parent context is painted below the sibling.

# 🗁 What Creates a Stacking Context?

Several CSS properties and conditions can establish a new stacking context.

Common examples include:

| Property or Condition | Stacking Context Creation |
| --- | --- |
| Root HTML element | Always |
| Positioned element with non-auto `z-index` | Yes |
| `position: fixed` | Yes |
| `position: sticky` | Yes |
| Flex item with non-auto `z-index` | Yes |
| Grid item with non-auto `z-index` | Yes |
| `opacity` less than `1` | Yes |
| `transform` other than `none` | Yes |
| `filter` other than `none` | Yes |
| `perspective` other than `none` | Yes |
| `isolation: isolate` | Yes |
| `mix-blend-mode` other than `normal` | Yes |
| `contain: layout` or `contain: paint` | Yes |
| Certain `will-change` values | Yes |

Some additional properties and rendering conditions can also create stacking contexts.

# 🗁 Root Stacking Context

The root stacking context is the highest-level stacking context in a document.

It is established by the root HTML element.

```html
<html>
  <head></head>
  <body>
    <div class="container"></div>
  </body>
</html>
```

The root stacking context contains the other stacking contexts created throughout the document.

All document-level stacking contexts ultimately participate in the root stacking context.

# 🗁 Stacking Context Through Positioning

A positioned element with a `z-index` value other than `auto` creates a stacking context.

```css
.parent {
  position: relative;
  z-index: 1;
}
```

The element establishes an independent stacking context.

A positioned element with `z-index: auto` does not create a stacking context solely because of that declaration.

However, `fixed` and `sticky` positioning create stacking contexts even when their `z-index` is `auto`.

# 🗁 Stacking Context Through Opacity

An element with an opacity value below `1` creates a stacking context.

```css
.container {
  opacity: 0.9;
}
```

The element and its descendants are rendered together as a group with the specified opacity applied.

This is important because child elements cannot visually escape the parent's stacking context.

For example:

```css
.parent {
  opacity: 0.9;
}

.child {
  position: relative;
  z-index: 9999;
}
```

The child remains inside the parent's stacking context.

# 🗁 Stacking Context Through Transform

A transform other than `none` creates a stacking context.

```css
.container {
  transform: translateX(10px);
}
```

Even a transform that does not visibly move an element can establish a stacking context.

```css
.container {
  transform: translate(0);
}
```

This can affect how descendant elements overlap other components.

A transform can also establish a containing block for absolutely and fixed-positioned descendants.

# 🗁 Stacking Context Through Isolation

The `isolation` property controls whether an element establishes a new stacking context.

```css
.component {
  isolation: isolate;
}
```

The `isolate` value creates an independent stacking context without requiring positioning or a specific `z-index`.

This is useful for component-level layering.

Example:

```html
<div class="card">
  <div class="card-background"></div>
  <div class="card-content">Card Content</div>
</div>
```

```css
.card {
  position: relative;
  isolation: isolate;
}

.card-background {
  position: absolute;
  inset: 0;
  z-index: -1;
  background-color: lightblue;
}

.card-content {
  position: relative;
}
```

The card establishes its own stacking context, keeping its internal layering isolated from surrounding components.

# 🗁 Nested Stacking Contexts

Stacking contexts can contain other stacking contexts.

Each nested context has its own stacking order.

Example:

```html
<div class="layer-one">
  <div class="layer-two">
    <div class="layer-three"></div>
  </div>
</div>
```

```css
.layer-one {
  position: relative;
  z-index: 1;
}

.layer-two {
  position: relative;
  z-index: 5;
}

.layer-three {
  position: absolute;
  z-index: 9999;
}
```

The stacking hierarchy looks like this:

```text
Root Stacking Context
│
└── Layer One (z-index: 1)
    │
    └── Layer Two (z-index: 5)
        │
        └── Layer Three (z-index: 9999)
```

The value `9999` is meaningful only within the stacking context of `layer-two`.

It does not allow `layer-three` to compete directly with elements outside `layer-one`.

# 🗁 Stacking Context vs Stacking Order

These concepts are related but different.

| Concept | Meaning |
| --- | --- |
| Stacking context | An independent rendering environment for layered elements. |
| Stacking order | The order in which elements are painted within a stacking context. |
| `z-index` | A property that influences stacking level in applicable layout contexts. |
| Painting order | The browser's rules for drawing backgrounds, borders, content, and overlapping elements. |

A stacking context defines the boundary within which stacking order is evaluated.

# 🗁 Simplified CSS Painting Order

Within a stacking context, the browser follows defined painting-order rules.

A simplified overview is:

* The stacking context's background and border.
* Positioned descendants with negative stacking levels.
* In-flow block-level content.
* Floated content.
* Inline-level content.
* Positioned descendants with `z-index: auto` or `0`, including stacking contexts at that level.
* Positioned descendants with positive stacking levels.

The actual painting algorithm includes additional categories and ordering rules, especially for nested contexts, flex/grid items, and special rendering features.

This simplified sequence is useful for understanding why elements can appear behind or in front of other content.

# 🗁 Common Stacking Context Problems

**A child cannot appear above another component**

Cause: Its ancestor creates a lower stacking context.

Solution: Adjust the stacking order of the relevant ancestor contexts rather than endlessly increasing the child's `z-index`.

**A dropdown appears behind a neighboring section**

Possible causes:

* A parent has a lower stacking level.
* An ancestor creates a stacking context.
* A transform or opacity creates an unexpected stacking boundary.
* The dropdown is constrained by clipping or overflow.

Solution: Inspect the dropdown's ancestors and identify the stacking-context hierarchy.

**A fixed element behaves unexpectedly**

Cause: An ancestor may establish a fixed-position containing block through properties such as `transform`, `filter`, or `perspective`.

Solution: Inspect the ancestor styles and determine whether the fixed element should be moved outside that ancestor.

**A negative z-index element disappears**

Cause: The element may be painted behind its parent's background or other content.

Solution: Establish an intentional stacking context on the parent and manage the child's stacking level within it.

# 🗁 Practical Example: Component Layering

A common application component contains several visual layers:

```html
<div class="profile-card">
  <div class="background"></div>

  <div class="profile-content">
    <h2>John Doe</h2>
    <p>Software Developer</p>
  </div>

  <span class="badge">Featured</span>
</div>
```

```css
.profile-card {
  position: relative;
  isolation: isolate;
  padding: 30px;
  border-radius: 12px;
}

.background {
  position: absolute;
  inset: 0;
  z-index: -1;
  background-color: lightblue;
  border-radius: inherit;
}

.profile-content {
  position: relative;
  z-index: 1;
}

.badge {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 2;
  padding: 5px 10px;
  background-color: darkblue;
  color: white;
  border-radius: 20px;
}
```

The component uses an isolated stacking context to manage its background, content, and badge independently of surrounding page elements.

# 🗁 Stacking Context and the Top Layer

The browser provides a special rendering mechanism called the top layer.

Certain browser-managed elements can enter the top layer, including:

* Elements displayed through the Popover API.
* Modal dialogs opened with `showModal()`.
* Fullscreen elements.

The top layer is rendered above ordinary document content and stacking contexts.

This means an element in the top layer can appear above an ordinary document element even when that element has an extremely large `z-index`.

For example:

```html
<dialog id="dialog">
  <h2>Modal Dialog</h2>
  <p>This dialog is displayed in the top layer.</p>
</dialog>

<button onclick="document.querySelector('#dialog').showModal()">
  Open Dialog
</button>
```

A modal dialog opened with `showModal()` enters the top layer.

Its rendering is not controlled by the ordinary document stacking hierarchy.

# 🗁 Debugging Stacking Contexts

When debugging overlapping elements:

* Inspect the element's computed `z-index`.
* Check whether it creates a stacking context.
* Inspect every ancestor for stacking-context-creating properties.
* Compare the stacking order of the relevant ancestor contexts.
* Check for transforms, opacity, filters, and isolation.
* Inspect overflow clipping separately from stacking order.
* Check whether the element is in the browser's top layer.
* Use browser DevTools to inspect computed styles and layout relationships.

A useful debugging approach is to temporarily remove suspicious properties such as `transform`, `opacity`, or `isolation` and observe whether the stacking behavior changes.

# 🗁 Best Practices

* Keep stacking-context creation intentional.
* Use `isolation: isolate` to create component-level stacking boundaries when appropriate.
* Establish a consistent `z-index` scale.
* Avoid arbitrary high `z-index` values.
* Avoid unnecessary transforms on parent containers.
* Understand the complete ancestor hierarchy before changing stacking levels.
* Use the top layer for browser-managed modal and popover behavior when appropriate.
* Separate overflow clipping problems from stacking-order problems.
* Test complex overlays across different browsers.

# 🗁 Key Takeaways

* A stacking context is an independent environment for rendering layered elements.
* The root HTML element establishes the root stacking context.
* Properties such as `z-index`, `opacity`, `transform`, and `isolation` can create additional stacking contexts.
* Nested stacking contexts have independent internal stacking orders.
* A child cannot escape its ancestor's stacking context by increasing `z-index`.
* The browser uses defined painting-order rules to render overlapping elements.
* The top layer is separate from the ordinary document stacking hierarchy.
* Understanding stacking contexts is essential for debugging dropdowns, overlays, modals, and complex interfaces.
