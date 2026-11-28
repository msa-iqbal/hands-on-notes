# CSS Logical Properties

CSS Logical Properties provide a way to define layout, spacing, sizing, and positioning based on an element's writing direction and text flow rather than fixed physical directions.

Traditional CSS properties use physical directions:

* `top`
* `right`
* `bottom`
* `left`
* `width`
* `height`
* `margin-left`
* `padding-right`

Logical properties use flow-relative directions:

* `block-start`
* `block-end`
* `inline-start`
* `inline-end`
* `block-size`
* `inline-size`

This makes CSS more adaptable to different writing systems, including left-to-right, right-to-left, and vertical writing modes.

# 🗁 Physical Properties vs Logical Properties

Physical properties are tied to the screen's physical directions.

Logical properties are determined by the writing mode and text direction.

| Physical property | Logical equivalent |
| --- | --- |
| `width` | `inline-size` |
| `height` | `block-size` |
| `min-width` | `min-inline-size` |
| `max-width` | `max-inline-size` |
| `min-height` | `min-block-size` |
| `max-height` | `max-block-size` |
| `margin-top` | `margin-block-start` |
| `margin-bottom` | `margin-block-end` |
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `border-left` | `border-inline-start` |
| `border-right` | `border-inline-end` |

# 🗁 Understanding Block and Inline Directions

Logical properties are based on two dimensions.

**Block direction**

The block direction follows the flow in which blocks are arranged.

In a typical horizontal writing mode, block direction runs vertically.

* `block-start`: Top.
* `block-end`: Bottom.

**Inline direction**

The inline direction follows the flow of text within a line.

In a typical left-to-right horizontal writing mode:

* `inline-start`: Left.
* `inline-end`: Right.

In a right-to-left horizontal writing mode:

* `inline-start`: Right.
* `inline-end`: Left.

<text>Typical horizontal writing mode:</text>

```text
Left-to-Right (LTR)

block-start
     |
     v
+----------------------+
| inline-start         |
|                      |
|       CONTENT        |
|                      |
|         inline-end   |
+----------------------+
     |
     v
block-end
```

# 🗁 Understanding Writing Modes

The `writing-mode` property determines how text and inline content flow.

Common values include:

| Value | Description |
| --- | --- |
| `horizontal-tb` | Horizontal text, top-to-bottom block flow |
| `vertical-rl` | Vertical text, right-to-left block flow |
| `vertical-lr` | Vertical text, left-to-right block flow |

Example:

```css
.horizontal {
  writing-mode: horizontal-tb;
}

.vertical-right {
  writing-mode: vertical-rl;
}

.vertical-left {
  writing-mode: vertical-lr;
}
```

Logical properties automatically adapt to the selected writing mode.

# 🗁 Understanding Text Direction

The `direction` property controls the inline direction of text.

```css
.ltr {
  direction: ltr;
}

.rtl {
  direction: rtl;
}
```

* `ltr`: Left-to-right.
* `rtl`: Right-to-left.

Example:

```html
<div class="ltr">
  Hello World
</div>

<div class="rtl">
  مرحبا بالعالم
</div>
```

For document-wide language and direction, prefer semantic HTML attributes:

```html
<html lang="ar" dir="rtl">
```

Use `dir="ltr"` for left-to-right content when needed.

# 🗁 Logical Sizing Properties

Logical sizing properties define element dimensions relative to the writing mode.

**inline-size**

Replaces the physical `width` property in a typical horizontal writing mode.

```css
.container {
  inline-size: 500px;
}
```

**block-size**

Replaces the physical `height` property in a typical horizontal writing mode.

```css
.container {
  block-size: 300px;
}
```

**min-inline-size and max-inline-size**

Control minimum and maximum inline dimensions.

```css
.container {
  min-inline-size: 200px;
  max-inline-size: 800px;
}
```

**min-block-size and max-block-size**

Control minimum and maximum block dimensions.

```css
.container {
  min-block-size: 100px;
  max-block-size: 500px;
}
```

# 🗁 Logical Margin Properties

Logical margin properties define spacing around an element according to its writing direction.

**Individual properties:**

```css
.card {
  margin-block-start: 16px;
  margin-block-end: 24px;

  margin-inline-start: 12px;
  margin-inline-end: 12px;
}
```

**Shorthand properties:**

```css
.card {
  margin-block: 16px 24px;
  margin-inline: 12px 12px;
}
```

The first value represents the start side, and the second represents the end side.

# 🗁 Logical Padding Properties

Logical padding properties define internal spacing.

```css
.card {
  padding-block-start: 20px;
  padding-block-end: 20px;

  padding-inline-start: 24px;
  padding-inline-end: 24px;
}
```

Shorthand:

```css
.card {
  padding-block: 20px;
  padding-inline: 24px;
}
```

These properties automatically adapt when the text direction changes.

# 🗁 Logical Border Properties

Logical border properties control borders relative to the writing mode.

```css
.card {
  border-inline-start: 4px solid blue;
  border-inline-end: 1px solid gray;

  border-block-start: 1px solid gray;
  border-block-end: 1px solid gray;
}
```

Individual border properties are also available:

```css
.card {
  border-inline-start-width: 4px;
  border-inline-start-style: solid;
  border-inline-start-color: blue;
}
```

# 🗁 Logical Positioning Properties

Logical inset properties control positioning relative to the block and inline directions.

| Logical property | Meaning |
| --- | --- |
| `inset-block-start` | Block start position |
| `inset-block-end` | Block end position |
| `inset-inline-start` | Inline start position |
| `inset-inline-end` | Inline end position |

Example:

```css
.badge {
  position: absolute;

  inset-block-start: 12px;
  inset-inline-end: 12px;
}
```

The badge stays at the logical start of the block and end of the inline direction, regardless of whether the text direction is LTR or RTL.

Shorthand:

```css
.badge {
  inset-block: 12px 16px;
  inset-inline: 20px 24px;
}
```

# 🗁 Logical Border Radius Properties

Logical border-radius properties adapt rounded corners to the writing mode.

```css
.card {
  border-start-start-radius: 12px;
  border-start-end-radius: 12px;

  border-end-start-radius: 4px;
  border-end-end-radius: 4px;
}
```

These correspond to the logical corners of an element.

For example, `border-start-start-radius` refers to the corner where the block-start and inline-start sides meet.

# 🗁 Logical Text Alignment

The `text-align` property supports logical values.

```css
.text {
  text-align: start;
}
```

Other logical values include:

```css
.text {
  text-align: end;
}
```

* `start`: Aligns text to the inline-start side.
* `end`: Aligns text to the inline-end side.

Unlike `left` and `right`, these values adapt to text direction.

# 🗁 Logical Float and Clear

CSS also provides logical values for floating and clearing elements.

```css
.image {
  float: inline-start;
}

.sidebar {
  float: inline-end;
}
```

For clearing:

```css
.content {
  clear: inline-start;
}
```

These values adapt to the inline direction.

# 🗁 Practical Example: RTL-Compatible Card

HTML:

```html
<div class="card">
  <img src="profile.jpg" alt="Profile" />

  <div class="card-content">
    <h2>Profile Name</h2>
    <p>Developer and designer.</p>
  </div>
</div>
```

CSS:

```css
.card {
  display: flex;
  align-items: center;
  gap: 16px;

  padding-block: 16px;
  padding-inline: 20px;

  border: 1px solid #e2e8f0;
  border-radius: 12px;

  text-align: start;
}

.card img {
  inline-size: 64px;
  block-size: 64px;
  border-radius: 50%;
  object-fit: cover;
}

.card-content {
  flex: 1;
}
```

The same CSS can support right-to-left content:

```html
<div class="card" dir="rtl">
  <img src="profile.jpg" alt="الملف الشخصي" />

  <div class="card-content">
    <h2>اسم الملف الشخصي</h2>
    <p>مطور ومصمم.</p>
  </div>
</div>
```

The inline direction changes without requiring separate margin, padding, or alignment rules.

# 🗁 Practical Example: Navigation Layout

HTML:

```html
<nav class="navigation" dir="rtl">
  <a href="#">الرئيسية</a>
  <a href="#">الخدمات</a>
  <a href="#">اتصل بنا</a>
</nav>
```

CSS:

```css
.navigation {
  display: flex;
  gap: 24px;

  padding-block: 12px;
  padding-inline: 20px;

  border-block-end: 1px solid #e2e8f0;
}

.navigation a {
  text-align: start;
}
```

The navigation adapts to RTL direction without changing its CSS.

# 🗁 Practical Example: Logical Properties with Vertical Writing

```css
.vertical-text {
  writing-mode: vertical-rl;

  inline-size: 200px;
  block-size: 300px;

  padding-inline: 16px;
  padding-block: 24px;

  margin-inline-start: 20px;

  border-inline-start: 3px solid blue;
}
```

In this writing mode, inline and block dimensions no longer correspond to the familiar horizontal and vertical physical dimensions.

This demonstrates why logical properties are useful for multilingual and specialized layouts.

# 🗁 Logical Properties vs Physical Properties

| Requirement | Physical CSS | Logical CSS |
| --- | --- | --- |
| Text start spacing | `margin-left` | `margin-inline-start` |
| Text end spacing | `margin-right` | `margin-inline-end` |
| Block start spacing | `margin-top` | `margin-block-start` |
| Block end spacing | `margin-bottom` | `margin-block-end` |
| Element inline size | `width` | `inline-size` |
| Element block size | `height` | `block-size` |
| Text start alignment | `text-align: left` | `text-align: start` |
| Position at inline end | `right: 0` | `inset-inline-end: 0` |

# 🗁 Best Practices

* Prefer logical properties for reusable multilingual components.
* Use `margin-inline` and `padding-inline` for inline spacing.
* Use `margin-block` and `padding-block` for block spacing.
* Use `inline-size` and `block-size` when dimensions should follow writing mode.
* Use `start` and `end` instead of hardcoded left and right alignment when appropriate.
* Use HTML `dir` and `lang` attributes for document direction and language.
* Avoid mixing physical and logical properties unnecessarily.
* Test components in both LTR and RTL layouts.
* Remember that logical properties depend on both `writing-mode` and `direction`.

# 🗁 Summary

CSS Logical Properties provide a direction-independent way to manage layouts, spacing, sizing, borders, and positioning.

Important concepts include:

* Block and inline directions.
* Writing modes.
* Text direction.
* Logical sizing.
* Logical margin and padding.
* Logical borders and positioning.
* Logical border radius.
* Logical text alignment.
* RTL-compatible layouts.
* Vertical writing modes.

Logical properties make CSS more flexible, reusable, and suitable for international applications.
