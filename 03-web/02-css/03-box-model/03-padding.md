# CSS Padding

The CSS `padding` property controls the space between an element's content and its border.

Padding is an important part of the CSS box model. It creates internal spacing, improves readability, and prevents content from touching an element's border.

The CSS box model consists of four main areas:

* Content
* Padding
* Border
* Margin

Padding is located between the content area and the border.

# 🗁 Padding Properties

CSS provides individual properties for controlling padding on each side of an element.

| Property | Description |
| --- | --- |
| `padding-top` | Sets the top padding |
| `padding-right` | Sets the right padding |
| `padding-bottom` | Sets the bottom padding |
| `padding-left` | Sets the left padding |

**Example**

```css
.box {
  padding-top: 20px;
  padding-right: 30px;
  padding-bottom: 20px;
  padding-left: 30px;
}
```

This creates:

* 20px of internal space above the content.
* 30px of internal space to the right.
* 20px of internal space below the content.
* 30px of internal space to the left.

# 🗁 Padding Shorthand Property

The `padding` shorthand property allows you to set all four sides in a single declaration.

**Syntax**

```css
selector {
  padding: top right bottom left;
}
```

CSS supports four common shorthand patterns.

**One value**

```css
.box {
  padding: 20px;
}
```

All four sides receive the same padding.

```text
Top:    20px
Right:  20px
Bottom: 20px
Left:   20px
```

**Two values**

```css
.box {
  padding: 10px 20px;
}
```

The first value applies to the top and bottom.

The second value applies to the left and right.

```text
Top:    10px
Right:  20px
Bottom: 10px
Left:   20px
```

**Three values**

```css
.box {
  padding: 10px 20px 30px;
}
```

The values represent:

```text
Top:    10px
Right:  20px
Bottom: 30px
Left:   20px
```

**Four values**

```css
.box {
  padding: 10px 20px 30px 40px;
}
```

The values are applied clockwise, starting from the top.

```text
Top:    10px
Right:  20px
Bottom: 30px
Left:   40px
```

# 🗁 Padding and Box Model

By default, CSS uses the `content-box` box-sizing model.

In this model, the declared `width` and `height` apply only to the content area. Padding increases the element's total dimensions.

**Example**

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

The total width becomes:

```text
Content width:  300px
Left padding:    20px
Right padding:   20px
Left border:      5px
Right border:     5px
----------------------
Total width:    350px
```

The same calculation applies vertically when determining the total height.

**Using border-box**

The `box-sizing: border-box` property includes padding and borders within the declared width and height.

```css
.box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

The total width remains `300px`.

A common global reset is:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This makes element dimensions easier to predict.

# 🗁 Padding Units

Padding accepts non-negative CSS length values and percentages.

**Pixels**

```css
.box {
  padding: 20px;
}
```

Pixels are useful when precise spacing is required.

**Relative font units**

```css
.button {
  padding: 0.8em 1.2em;
}
```

`em` values are relative to the element's font size for the padding property.

**Root-relative units**

```css
.card {
  padding: 1.5rem;
}
```

`rem` values are relative to the root element's font size.

**Percentage values**

```css
.container {
  padding: 5%;
}
```

Percentage padding is calculated relative to the inline size of the containing block, including top and bottom padding.

This behavior is important when building responsive layouts.

# 🗁 Padding with Different Values

You can assign different padding values to individual sides.

```css
.card {
  padding-top: 24px;
  padding-right: 20px;
  padding-bottom: 24px;
  padding-left: 20px;
}
```

You can also combine shorthand and individual declarations.

```css
.card {
  padding: 20px;
  padding-top: 30px;
}
```

The final top padding is `30px`, while the other sides remain `20px`.

The cascade determines which declaration wins.

# 🗁 Logical Padding Properties

CSS logical properties define padding according to the writing direction and text flow rather than fixed physical directions.

They are useful for internationalized interfaces and right-to-left languages.

**Logical properties**

| Logical Property | Purpose |
| --- | --- |
| `padding-block-start` | Padding at the start of the block axis |
| `padding-block-end` | Padding at the end of the block axis |
| `padding-inline-start` | Padding at the start of the inline axis |
| `padding-inline-end` | Padding at the end of the inline axis |
| `padding-block` | Shorthand for block-start and block-end |
| `padding-inline` | Shorthand for inline-start and inline-end |

**Example**

```css
.box {
  padding-block: 20px;
  padding-inline: 30px;
}
```

This sets:

* 20px at the start and end of the block axis.
* 30px at the start and end of the inline axis.

In a typical horizontal left-to-right writing mode:

* Block start corresponds to the top.
* Block end corresponds to the bottom.
* Inline start corresponds to the left.
* Inline end corresponds to the right.

In right-to-left writing modes, the inline direction changes automatically.

**Individual logical padding**

```css
.box {
  padding-inline-start: 20px;
  padding-inline-end: 10px;
  padding-block-start: 30px;
  padding-block-end: 15px;
}
```

# 🗁 Padding in Different Layouts

Padding works with different CSS layout systems.

**Normal flow**

Padding creates internal spacing inside block-level elements.

```css
.article {
  padding: 24px;
}
```

**Flexbox**

Padding can be applied to flex containers and flex items.

```css
.flex-container {
  display: flex;
  padding: 20px;
}

.flex-item {
  padding: 15px;
}
```

**Grid**

Padding can be used inside grid containers and grid items.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  padding: 20px;
  gap: 20px;
}

.grid-item {
  padding: 15px;
}
```

The `gap` property controls spacing between grid tracks, while padding controls internal spacing within the container or its items.

# 🗁 Padding vs Margin

Both padding and margin create spacing, but they operate in different areas of the CSS box model.

| Feature | Padding | Margin |
| --- | --- | --- |
| Location | Inside the border | Outside the border |
| Background | Background extends through padding | Background does not extend into margin |
| Border distance | Separates content from border | Separates elements from each other |
| Negative values | Not allowed | Allowed |
| Auto value | Not supported | Supported in applicable layout contexts |
| Margin collapse | Does not occur | Can occur |

**Example**

```css
.box {
  margin: 20px;
  padding: 15px;
  border: 2px solid black;
}
```

* `padding: 15px` creates space between the content and border.
* `margin: 20px` creates space outside the border.

# 🗁 Padding vs Gap

The `gap` property controls spacing between rows and columns in flexbox, grid, and multi-column layouts.

Padding creates internal spacing within an element.

**Using padding**

```css
.container {
  padding: 20px;
}
```

This creates space between the container's content and its border.

**Using gap**

```css
.container {
  display: flex;
  gap: 20px;
}
```

This creates space between adjacent flex items.

Use padding for internal spacing and gap for spacing between layout items.

# 🗁 Common Practical Patterns

**Card component**

```css
.card {
  padding: 24px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

**Button component**

```css
.button {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
```

**Form input**

```css
.input {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
```

**Page container**

```css
.container {
  width: min(100% - 32px, 1200px);
  margin-inline: auto;
  padding-block: 30px;
}
```

**Navigation item**

```css
.nav-link {
  display: inline-block;
  padding: 12px 16px;
  text-decoration: none;
}
```

**Responsive section**

```css
.section {
  padding-block: clamp(24px, 5vw, 64px);
  padding-inline: clamp(16px, 4vw, 48px);
}
```

This adjusts internal spacing based on the available viewport width.

# 🗁 Best Practices

* Use padding to create internal spacing between content and borders.
* Use margin to create external spacing between elements.
* Prefer logical padding properties for internationalized layouts.
* Use `box-sizing: border-box` for predictable dimensions.
* Use relative units such as `rem` for scalable spacing systems.
* Use `clamp()` when padding should adapt to different screen sizes.
* Use consistent spacing values across related components.
* Use `gap` instead of item margins when controlling spacing in flexbox or grid layouts.
* Avoid excessive padding that makes components unnecessarily large.
* Test padding with different content lengths and viewport sizes.

# 🗁 Common Mistakes

**Expecting padding to accept negative values**

```css
.box {
  padding: -10px;
}
```

Negative padding is invalid and the declaration is ignored.

Use a negative margin when a layout genuinely requires negative spacing.

**Forgetting padding increases dimensions**

```css
.box {
  width: 300px;
  padding: 20px;
}
```

With the default `content-box` model, the total width becomes `340px`, excluding borders.

Use `box-sizing: border-box` when the declared width should include padding.

**Using padding to separate sibling elements**

```css
.item {
  padding-bottom: 20px;
}
```

This adds internal space to every item rather than directly defining the distance between layout items.

For flexbox and grid layouts, consider:

```css
.container {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
```

**Confusing physical and logical directions**

```css
.box {
  padding-left: 20px;
}
```

This always applies to the physical left side.

For writing-direction-aware spacing, use:

```css
.box {
  padding-inline-start: 20px;
}
```

# 🗁 Summary

The CSS `padding` property controls internal spacing between an element's content and border.

Important concepts include:

* Individual padding properties and shorthand syntax.
* Padding calculations in the CSS box model.
* The relationship between padding and `box-sizing`.
* Absolute, relative, and percentage padding values.
* Logical padding properties for writing-direction-aware layouts.
* Padding in normal flow, flexbox, and grid.
* The difference between padding, margin, and gap.

Understanding padding is essential for creating well-spaced components, readable interfaces, and predictable layouts.
