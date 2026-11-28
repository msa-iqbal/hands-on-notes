# CSS Text Properties

CSS text properties control the appearance, alignment, spacing, decoration, transformation, and behavior of text inside HTML elements.

They help developers create readable content, establish visual hierarchy, and maintain consistent typography across a website.

Common text properties include:

* `color`
* `text-align`
* `text-decoration`
* `text-transform`
* `text-indent`
* `text-shadow`
* `letter-spacing`
* `word-spacing`
* `white-space`
* `overflow-wrap`
* `word-break`
* `text-overflow`
* `vertical-align`
* `direction`
* `writing-mode`

# 🗁 Text Color

The `color` property specifies the foreground color of text.

```css
.heading {
  color: #2563eb;
}

.description {
  color: #333;
}
```

CSS supports different color formats:

```css
.text {
  color: red;
}

.hex {
  color: #2563eb;
}

.rgb {
  color: rgb(37 99 235);
}

.hsl {
  color: hsl(221 83% 53%);
}
```

The `color` property is inherited by default.

# 🗁 Text Alignment

The `text-align` property controls the horizontal alignment of inline content inside a block container.

Common values:

| Value | Description |
| --- | --- |
| `left` | Aligns text to the left |
| `right` | Aligns text to the right |
| `center` | Centers text |
| `justify` | Distributes text across the available line width |
| `start` | Aligns according to the writing direction |
| `end` | Aligns opposite to the start direction |

Example:

```css
.left {
  text-align: left;
}

.center {
  text-align: center;
}

.right {
  text-align: right;
}

.justified {
  text-align: justify;
}
```

For multilingual layouts, `start` and `end` are often more flexible than explicitly using `left` and `right`.

```css
.article {
  text-align: start;
}
```

# 🗁 Text Decoration

The `text-decoration` property adds decorative lines to text.

Common values:

| Value | Description |
| --- | --- |
| `none` | Removes text decoration |
| `underline` | Adds a line below text |
| `overline` | Adds a line above text |
| `line-through` | Adds a line through text |

Example:

```css
a {
  text-decoration: none;
}

.underline {
  text-decoration: underline;
}

.overline {
  text-decoration: overline;
}

.deleted {
  text-decoration: line-through;
}
```

The property is shorthand for several decoration-related properties.

**text-decoration-line**

Controls which decorative line appears.

```css
.heading {
  text-decoration-line: underline;
}
```

**text-decoration-color**

Controls the decoration color.

```css
.heading {
  text-decoration-line: underline;
  text-decoration-color: red;
}
```

**text-decoration-style**

Controls the decoration line style.

```css
.heading {
  text-decoration-line: underline;
  text-decoration-style: wavy;
}
```

Common styles include:

* `solid`
* `double`
* `dotted`
* `dashed`
* `wavy`

**text-decoration-thickness**

Controls the thickness of the decoration line.

```css
.heading {
  text-decoration-line: underline;
  text-decoration-thickness: 2px;
}
```

**text-underline-offset**

Controls the distance between text and its underline.

```css
a {
  text-decoration: underline;
  text-underline-offset: 4px;
}
```

# 🗁 Text Transformation

The `text-transform` property controls the capitalization of text without changing the original HTML content.

Common values:

| Value | Description |
| --- | --- |
| `none` | Preserves the original text casing |
| `uppercase` | Converts text to uppercase |
| `lowercase` | Converts text to lowercase |
| `capitalize` | Capitalizes the first letter of each word |
| `full-width` | Converts characters to full-width forms where applicable |
| `full-size-kana` | Converts small Kana characters to full-size Kana |

Example:

```css
.uppercase {
  text-transform: uppercase;
}

.lowercase {
  text-transform: lowercase;
}

.capitalize {
  text-transform: capitalize;
}
```

This property changes visual presentation, not the actual text stored in the HTML or exposed as the underlying text content.

# 🗁 Text Indentation

The `text-indent` property specifies the indentation of the first line of text in a block container.

```css
p {
  text-indent: 2rem;
}
```

It is commonly used in article and book-style layouts.

Negative indentation is also possible:

```css
p {
  text-indent: -1rem;
}
```

Additional values can control hanging indentation and indentation of all lines.

```css
p {
  text-indent: 2rem hanging each-line;
}
```

# 🗁 Text Shadow

The `text-shadow` property adds a shadow effect to text.

Syntax:

```css
text-shadow: horizontal-offset vertical-offset blur-radius color;
```

Example:

```css
.heading {
  text-shadow: 2px 2px 4px #888;
}
```

Multiple shadows can be applied by separating them with commas.

```css
.heading {
  text-shadow:
    1px 1px 2px black,
    0 0 8px blue;
}
```

The blur radius and offsets control the shadow's appearance.

# 🗁 Letter Spacing

The `letter-spacing` property controls the spacing between characters.

```css
.heading {
  letter-spacing: 2px;
}
```

Negative values reduce the spacing between characters.

```css
.compact {
  letter-spacing: -0.5px;
}
```

The default value is `normal`.

Letter spacing is useful for headings, labels, navigation items, and uppercase text.

# 🗁 Word Spacing

The `word-spacing` property controls the spacing between words.

```css
p {
  word-spacing: 4px;
}
```

Negative values reduce the spacing between words.

```css
p {
  word-spacing: -1px;
}
```

The default value is `normal`.

# 🗁 White Space Handling

The `white-space` property controls how whitespace characters, spaces, and line breaks are handled.

Common values:

| Value | Behavior |
| --- | --- |
| `normal` | Collapses whitespace and wraps text normally |
| `nowrap` | Collapses whitespace but prevents wrapping |
| `pre` | Preserves whitespace and line breaks without wrapping |
| `pre-wrap` | Preserves whitespace and line breaks while allowing wrapping |
| `pre-line` | Preserves line breaks but collapses sequences of spaces |
| `break-spaces` | Preserves whitespace and allows wrapping at preserved spaces |

Example:

```css
.normal {
  white-space: normal;
}

.nowrap {
  white-space: nowrap;
}

.preformatted {
  white-space: pre;
}

.pre-wrap {
  white-space: pre-wrap;
}
```

This property is especially useful for code blocks, navigation items, and content containing user-generated text.

# 🗁 Text Overflow

The `text-overflow` property controls how overflowing inline text is visually indicated when content cannot fit within its available space.

Common values:

* `clip`: Clips overflowing text.
* `ellipsis`: Displays an ellipsis (`...`) to indicate hidden content.

Example:

```css
.title {
  width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

The three properties work together:

* `white-space: nowrap` prevents wrapping.
* `overflow: hidden` clips overflowing content.
* `text-overflow: ellipsis` indicates that text has been truncated.

For multiline truncation, modern CSS supports `line-clamp`.

```css
.description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

This example visually limits the description to three lines.

# 🗁 Word Breaking

The `word-break` property controls how words can break when they reach the edge of their container.

Common values:

| Value | Description |
| --- | --- |
| `normal` | Uses normal line-breaking rules |
| `break-all` | Allows breaking between any two characters |
| `keep-all` | Prevents breaks between CJK characters where normal rules would allow them |
| `break-word` | Deprecated legacy value; use `overflow-wrap: anywhere` or `word-break: normal` with an appropriate wrapping strategy |

Example:

```css
.break-all {
  word-break: break-all;
}

.keep-all {
  word-break: keep-all;
}
```

Avoid using `break-all` indiscriminately because it can make ordinary text difficult to read.

# 🗁 Overflow Wrap

The `overflow-wrap` property allows long words or unbreakable strings to wrap when they would otherwise overflow their container.

Common values:

| Value | Description |
| --- | --- |
| `normal` | Uses normal line-breaking rules |
| `break-word` | Allows emergency breaks when necessary |
| `anywhere` | Allows emergency breaks and considers those opportunities during min-content sizing |

Example:

```css
.content {
  overflow-wrap: anywhere;
}
```

This is particularly useful for:

* Long URLs.
* Email addresses.
* Hashes.
* Identifiers.
* User-generated content.

# 🗁 Vertical Alignment

The `vertical-align` property controls the vertical alignment of inline-level, inline-block, and table-cell elements.

Common values:

* `baseline`
* `top`
* `middle`
* `bottom`
* `text-top`
* `text-bottom`
* `sub`
* `super`

Example:

```css
img {
  vertical-align: middle;
}

sup {
  vertical-align: super;
}

sub {
  vertical-align: sub;
}
```

It is commonly used to align icons, images, mathematical notation, and inline elements with surrounding text.

For general component layout, Flexbox and Grid are usually more appropriate.

# 🗁 Text Direction

The `direction` property specifies the base text direction of an element.

Common values:

| Value | Description |
|---|---|
| `ltr` | Left to right |
| `rtl` | Right to left |

Example:

```css
.english {
  direction: ltr;
}

.arabic {
  direction: rtl;
}
```

The `direction` property is particularly important for languages such as Arabic and Hebrew.

For multilingual documents, the HTML `dir` attribute is often preferable because it communicates text direction semantically.

```html
<p dir="rtl">مرحبا بالعالم</p>
```

# 🗁 Writing Mode

The `writing-mode` property controls whether text is laid out horizontally or vertically.

Common values:

| Value | Description |
| --- | --- |
| `horizontal-tb` | Horizontal text, top to bottom |
| `vertical-rl` | Vertical text, right to left |
| `vertical-lr` | Vertical text, left to right |
| `sideways-rl` | Sideways text, right to left |
| `sideways-lr` | Sideways text, left to right |

Example:

```css
.vertical-text {
  writing-mode: vertical-rl;
}
```

Writing modes are useful for vertical typography, multilingual layouts, and specialized editorial designs.

# 🗁 Text Rendering

The `text-rendering` property provides the browser with a preference for certain text-rendering optimizations.

Common values:

* `auto`
* `optimizeSpeed`
* `optimizeLegibility`
* `geometricPrecision`

Example:

```css
.heading {
  text-rendering: optimizeLegibility;
}
```

This property is a rendering hint, not a guarantee that the browser will apply a specific optimization.

# 🗁 Practical Example

A reusable text styling system:

```css
:root {
  --text-color: #1f2937;
  --muted-color: #64748b;
  --link-color: #2563eb;
}

body {
  color: var(--text-color);
  line-height: 1.6;
}

h1,
h2,
h3 {
  text-align: start;
  text-wrap: balance;
}

p {
  text-align: start;
  overflow-wrap: anywhere;
}

a {
  color: var(--link-color);
  text-decoration: underline;
  text-underline-offset: 3px;
}

small {
  color: var(--muted-color);
}

.truncated-title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.uppercase-label {
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
```

This example combines text color, alignment, decoration, wrapping, spacing, and overflow handling.

# 🗁 Best Practices

* Use readable text colors with sufficient contrast.
* Prefer logical alignment values such as `start` and `end` for multilingual layouts.
* Avoid excessive letter and word spacing.
* Use `text-overflow` only when truncation is appropriate.
* Provide access to important content that is visually truncated.
* Use `overflow-wrap` to prevent long strings from breaking layouts.
* Avoid excessive use of `word-break: break-all`.
* Use `text-decoration` thoughtfully for links and interactive elements.
* Test right-to-left and multilingual content.
* Prefer Flexbox and Grid for general layout alignment.

# 🗁 Summary

CSS text properties control how text is displayed and arranged.

Important properties include:

* `color`: Text foreground color.
* `text-align`: Text alignment.
* `text-decoration`: Decorative lines.
* `text-transform`: Text capitalization.
* `text-indent`: First-line indentation.
* `text-shadow`: Text shadow effects.
* `letter-spacing`: Character spacing.
* `word-spacing`: Word spacing.
* `white-space`: Whitespace handling.
* `text-overflow`: Overflow indication.
* `word-break` and `overflow-wrap`: Text wrapping behavior.
* `vertical-align`: Inline vertical alignment.
* `direction` and `writing-mode`: Text direction and layout orientation.

Understanding these properties helps developers create readable, accessible, and visually consistent web content.
