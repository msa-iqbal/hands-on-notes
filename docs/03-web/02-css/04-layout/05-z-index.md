# CSS Z-Index

The CSS `z-index` property controls the stacking order of positioned elements and certain other elements within a stacking context.

It determines which element appears in front of or behind another element when they overlap.

CSS layouts operate across three conceptual dimensions:

* X-axis: Horizontal positioning.
* Y-axis: Vertical positioning.
* Z-axis: Stacking order, which determines visual depth.

Example:

```css
.box {
  position: absolute;
  z-index: 10;
}
```

An element with a higher stacking level generally appears in front of an element with a lower stacking level when both participate in the same stacking context.

# 🗁 Z-Index Property

The `z-index` property accepts the following values:

| Value | Description |
| --- | --- |
| `auto` | Uses the default stacking behavior. |
| Integer | Assigns an explicit stacking level. |

Example:

```css
.element {
  position: relative;
  z-index: 5;
}
```

A positive value generally places an element in front of elements with lower stacking levels within the same stacking context.

Negative values can place an element behind other content.

```css
.background {
  position: absolute;
  z-index: -1;
}
```

# 🗁 Understanding Stacking Order

Consider two overlapping elements:

```html
<div class="box box-one">One</div>
<div class="box box-two">Two</div>
```

```css
.box {
  position: absolute;
  width: 150px;
  height: 150px;
}

.box-one {
  top: 50px;
  left: 50px;
  background-color: lightblue;
  z-index: 1;
}

.box-two {
  top: 100px;
  left: 100px;
  background-color: lightcoral;
  z-index: 2;
}
```

The second box appears in front because its stacking level is higher.

<caption>Conceptual stacking order</caption>

```text
Front
  z-index: 2  → Box Two
  z-index: 1  → Box One
Back
```

This comparison assumes both elements belong to the same stacking context.

# 🗁 Positive Z-Index

Positive `z-index` values place elements at higher stacking levels.

```css
.modal {
  position: fixed;
  z-index: 1000;
}

.dropdown {
  position: absolute;
  z-index: 100;
}

.content {
  position: relative;
  z-index: 1;
}
```

Within the same stacking context, the modal appears above the dropdown and content.

Common use cases:

* Modal dialogs.
* Dropdown menus.
* Tooltips.
* Notification badges.
* Floating interface elements.

# 🗁 Negative Z-Index

Negative values place elements at lower stacking levels.

```css
.background-decoration {
  position: absolute;
  z-index: -1;
}
```

Negative stacking levels are useful for decorative backgrounds and visual effects.

However, a negative `z-index` element can appear behind its parent's background or become hidden by other ancestor content, depending on the stacking context.

Use negative values carefully.

# 🗁 Z-Index Auto

`auto` is the default value.

```css
.element {
  position: relative;
  z-index: auto;
}
```

With `z-index: auto`, the element does not establish a local stacking context solely because of this property.

It participates in the stacking order according to the normal painting rules of its parent stacking context.

Compare:

```css
.element-one {
  position: relative;
  z-index: auto;
}

.element-two {
  position: relative;
  z-index: 1;
}
```

The second element establishes a stacking context because it has a positioned layout and a non-auto `z-index`.

# 🗁 Which Elements Support Z-Index?

The `z-index` property applies to:

* Positioned elements (`relative`, `absolute`, `fixed`, and `sticky`).
* Flex items.
* Grid items.

It also participates in stacking-context creation through other CSS properties, even when an element is not positioned.

For example:

```css
.flex-item {
  z-index: 2;
}
```

A flex item can use `z-index` without explicitly setting `position`.

# 🗁 Why Z-Index Sometimes Does Not Work

One of the most common CSS problems is increasing `z-index` without changing the visible stacking order.

The reason is often a stacking context.

Consider:

```html
<div class="parent-one">
  <div class="child-one">Child One</div>
</div>

<div class="parent-two">
  <div class="child-two">Child Two</div>
</div>
```

```css
.parent-one {
  position: relative;
  z-index: 1;
}

.child-one {
  position: absolute;
  z-index: 9999;
}

.parent-two {
  position: relative;
  z-index: 2;
}

.child-two {
  position: absolute;
  z-index: 1;
}
```

Even though `child-one` has `z-index: 9999`, it cannot appear above `parent-two` simply by increasing its own value.

The parent stacking contexts are compared first:

* `parent-one`: stacking level 1.
* `parent-two`: stacking level 2.

The entire first stacking context is painted below the second one.

This is why `z-index: 999999` does not solve every stacking problem.

# 🗁 Common Properties That Create Stacking Contexts

A stacking context can be created by several CSS conditions.

Common examples include:

| Property or Condition | Stacking Context Creation |
| --- | --- |
| Root HTML element | Always creates the root stacking context. |
| Positioned element with non-auto `z-index` | Yes. |
| `position: fixed` | Yes. |
| `position: sticky` | Yes. |
| Flex or grid item with non-auto `z-index` | Yes. |
| `opacity` less than `1` | Yes. |
| `transform` other than `none` | Yes. |
| `filter` other than `none` | Yes. |
| `perspective` other than `none` | Yes. |
| `isolation: isolate` | Yes. |
| `mix-blend-mode` other than `normal` | Yes. |
| `contain: layout` or `contain: paint` | Yes. |
| `will-change` naming a property that would create a stacking context | Can create one. |

This list covers common cases, not every stacking-context creation rule.

# 🗁 Stacking Context

A stacking context is an independent group of elements that are stacked together according to CSS painting rules.

Each stacking context is treated as a single unit within its parent stacking context.

For example:

```css
.card {
  position: relative;
  z-index: 1;
  opacity: 0.99;
}

.card-tooltip {
  position: absolute;
  z-index: 9999;
}
```

The card establishes a stacking context.

The tooltip's stacking level is evaluated within that context, not directly against every element on the page.

A child cannot escape its ancestor's stacking context by using a larger `z-index`.

Stacking contexts can be nested, creating a hierarchy.

# 🗁 Z-Index and DOM Order

When elements have the same stacking level within the same stacking context, their painting order is generally influenced by their order in the document.

For example:

```html
<div class="box first">First</div>
<div class="box second">Second</div>
```

```css
.box {
  position: absolute;
  z-index: 1;
}

.first {
  background-color: lightblue;
}

.second {
  background-color: lightcoral;
}
```

When both elements occupy the same position, the later element in the document generally paints above the earlier element.

This behavior can also be affected by other stacking categories and painting rules.

# 🗁 Isolation Property

The `isolation` property can create a new stacking context.

```css
.container {
  isolation: isolate;
}
```

The `isolate` value establishes a new stacking context without requiring positioning or a specific `z-index`.

This is useful when components need predictable internal stacking behavior.

The default value is:

```css
.container {
  isolation: auto;
}
```

# 🗁 Managing Z-Index with a Scale

Large applications often define a consistent stacking scale instead of assigning arbitrary values throughout the stylesheet.

Example:

```css
:root {
  --z-base: 0;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-overlay: 400;
  --z-modal: 500;
  --z-tooltip: 600;
}
```

Usage:

```css
.dropdown {
  position: absolute;
  z-index: var(--z-dropdown);
}

.header {
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
}

.modal {
  position: fixed;
  z-index: var(--z-modal);
}
```

A scale improves consistency and makes stacking behavior easier to maintain.

Remember that these values are only comparable within the relevant stacking-context hierarchy.

# 🗁 Practical Example: Modal Dialog

```html
<div class="page">
  <h1>Dashboard</h1>
  <button>Open Modal</button>
</div>

<div class="modal-overlay">
  <div class="modal">
    <h2>Modal Title</h2>
    <p>This is a modal dialog.</p>
    <button>Close</button>
  </div>
</div>
```

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 1000;

  display: grid;
  place-items: center;

  background-color: rgb(0 0 0 / 50%);
}

.modal {
  position: relative;
  width: min(90%, 400px);
  padding: 24px;
  border-radius: 12px;
  background-color: white;
}
```

The overlay covers the viewport and appears above ordinary page content.

In a real application, modal behavior should also account for keyboard focus, accessibility, and dialog interaction.

# 🗁 Debugging Z-Index Problems

When an element appears behind another element unexpectedly:

* Inspect the element's computed `z-index`.
* Check whether it establishes a stacking context.
* Inspect its ancestors for stacking-context-creating properties.
* Compare the stacking levels of the relevant ancestor contexts.
* Check whether the element is positioned or is a flex/grid item.
* Inspect `transform`, `opacity`, `filter`, and `isolation`.
* Check whether another element creates a higher stacking context.
* Use browser DevTools to inspect the layout and computed styles.

Do not immediately increase `z-index` to an extremely large value. Identify the stacking-context hierarchy first.

# 🗁 Best Practices

* Define a consistent `z-index` scale for application components.
* Keep stacking-context creation intentional.
* Avoid arbitrary large `z-index` values.
* Use `isolation: isolate` when a component needs an independent stacking context.
* Understand ancestor stacking contexts before debugging overlapping elements.
* Avoid unnecessary transforms and opacity changes on layout containers.
* Use semantic layering for dropdowns, overlays, modals, and tooltips.
* Remember that stacking order is hierarchical, not a single global number line.

# 🗁 Key Takeaways

* `z-index` controls the stacking order of elements.
* Higher stacking levels generally appear in front of lower ones within the same stacking context.
* `auto` is the default stacking behavior.
* Positioned elements and flex/grid items can use `z-index`.
* Stacking contexts create independent stacking environments.
* A child cannot escape its ancestor's stacking context.
* Properties such as `transform`, `opacity`, and `isolation` can create stacking contexts.
* DOM order influences painting when relevant stacking levels are equal.
* Understanding stacking contexts is essential for debugging complex interface layering.
