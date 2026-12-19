# CSS Line Height

The CSS `line-height` property controls the height of a line box containing text.

It determines the vertical spacing between lines of text and directly affects readability, visual balance, and typography.

A suitable line height makes paragraphs easier to read, while an inappropriate value can make text appear crowded or excessively spread out.

```css
p {
  font-size: 1rem;
  line-height: 1.6;
}
```

# 🗁 Line Height Property

The `line-height` property specifies the height of a line box.

```css
p {
  line-height: 24px;
}
```

The value determines the line box height, not the height of the font's visible glyphs.

For example, if the font size is `16px` and the line height is `24px`, the line box is `24px` high.

The additional space is distributed around the text according to the font's metrics and line-box calculations.

# 🗁 Line Height Values

CSS supports several types of values for `line-height`.

**Normal**

The `normal` keyword allows the browser to calculate an appropriate line height based on the font.

```css
body {
  line-height: normal;
}
```

The actual computed behavior depends on the font and browser.

**Number**

A unitless number multiplies the element's computed font size to determine its line height.

```css
p {
  font-size: 16px;
  line-height: 1.5;
}
```

Calculation:

```text
16px × 1.5 = 24px
```

The resulting line height is `24px`.

**Length**

A fixed length can be specified using CSS length units.

```css
p {
  font-size: 16px;
  line-height: 24px;
}
```

The line box height is `24px`.

**Percentage**

A percentage calculates the line height relative to the element's own computed font size.

```css
p {
  font-size: 16px;
  line-height: 150%;
}
```

Calculation:

```text
16px × 150% = 24px
```

# 🗁 Unitless vs Fixed Line Height

Unitless line heights are generally recommended for scalable typography.

**Unitless example**

```css
.parent {
  font-size: 16px;
  line-height: 1.5;
}

.child {
  font-size: 24px;
}
```

The child inherits the unitless multiplier and calculates its own line height:

```text
24px × 1.5 = 36px
```

**Fixed length example**

```css
.parent {
  font-size: 16px;
  line-height: 24px;
}

.child {
  font-size: 24px;
}
```

The child inherits the computed line-height value of `24px`, which may be too small for its larger text.

**Comparison**

| Value type | Behavior |
| --- | --- |
| Unitless number | Inherits as a multiplier |
| Fixed length | Inherits a fixed computed length |
| Percentage | Resolves relative to the element's font size |
| `normal` | Uses browser and font-dependent normal line spacing |

# 🗁 Line Height and Readability

Different text elements often require different line-height values.

Typical starting points:

| Text type | Suggested line height |
| --- | ---: |
| Large headings | 1.1 – 1.3 |
| Small headings | 1.2 – 1.4 |
| Body paragraphs | 1.5 – 1.7 |
| Small text | 1.4 – 1.6 |
| Buttons | 1.2 – 1.5 |

These are design guidelines rather than mandatory CSS values.

Example:

```css
h1 {
  font-size: 3rem;
  line-height: 1.15;
}

h2 {
  font-size: 2rem;
  line-height: 1.25;
}

p {
  font-size: 1rem;
  line-height: 1.6;
}
```

# 🗁 Line Height Inheritance

The `line-height` property is inherited.

When a unitless value is inherited, descendants inherit the number rather than a fixed pixel result.

```css
body {
  line-height: 1.6;
}

h1 {
  font-size: 2.5rem;
}

p {
  font-size: 1rem;
}
```

Each element calculates its line height using its own font size and the inherited multiplier.

# 🗁 Line Height in Flexbox and Grid

Line height can influence the overall dimensions and alignment of elements inside Flexbox and Grid layouts.

```css
.card {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card h2 {
  line-height: 1.2;
}

.card p {
  line-height: 1.6;
}
```

A consistent line-height system helps maintain predictable component spacing.

# 🗁 Line Height and Vertical Alignment

Line height contributes to the height of inline formatting boxes and line boxes.

It can affect how inline text aligns vertically with neighboring inline elements.

```css
.icon-text {
  line-height: 1.5;
}

.icon-text img {
  vertical-align: middle;
}
```

For precise alignment in interface components, Flexbox and Grid are often more predictable than relying on line height alone.

# 🗁 Responsive Line Height

Line height can be adjusted across different viewport sizes.

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.15;
}

p {
  font-size: 1rem;
  line-height: 1.6;
}

@media (min-width: 64rem) {
  p {
    line-height: 1.7;
  }
}
```

A unitless line height naturally scales with a fluid font size.

# 🗁 Line Height and Accessibility

Appropriate line spacing improves readability, particularly for users with visual or reading difficulties.

Important considerations:

* Avoid excessively tight line spacing.
* Use sufficient spacing for long paragraphs.
* Ensure text does not overlap when users increase font size.
* Test layouts with browser zoom and text resizing.
* Avoid fixed-height text containers that clip content.
* Consider user-defined spacing preferences.

WCAG 2.2 Success Criterion 1.4.12, Text Spacing, defines user-adjustable spacing requirements. It includes a line-height setting of at least 1.5 times the font size as one of its specified conditions.

# 🗁 Practical Example

A reusable typography system with consistent line heights:

```css
:root {
  --line-height-tight: 1.2;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.7;
}

body {
  font-family: system-ui, sans-serif;
  font-size: 1rem;
  line-height: var(--line-height-normal);
}

h1,
h2,
h3 {
  line-height: var(--line-height-tight);
}

p {
  line-height: var(--line-height-relaxed);
}

small {
  line-height: var(--line-height-normal);
}
```

This approach makes typography consistent and allows line-height values to be managed centrally.

# 🗁 Best Practices

* Prefer unitless line-height values.
* Use approximately `1.5` to `1.7` for many body-text contexts.
* Use tighter line heights for large headings when appropriate.
* Adjust line height according to font size and typeface.
* Avoid fixed line heights for flexible text content.
* Test multilingual text because different scripts have different vertical metrics.
* Ensure text remains readable at increased zoom levels.
* Use Flexbox or Grid for component alignment instead of relying on line height as a layout technique.

# 🗁 Summary

The CSS `line-height` property controls the height of text line boxes.

Important concepts include:

* `normal` line height.
* Unitless numeric values.
* Fixed length values.
* Percentage values.
* Inheritance behavior.
* Responsive line spacing.
* Typography readability and accessibility.

Unitless line-height values provide a flexible foundation for scalable and maintainable typography.
