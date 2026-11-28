# CSS Width and Height

The CSS `width` and `height` properties control the dimensions of an element.

* `width` defines the horizontal size of an element.
* `height` defines the vertical size of an element.

These properties are fundamental to the CSS box model and are used to control the size of containers, images, buttons, sections, and other HTML elements.

# 🗁 Width Property

The `width` property specifies the width of an element's content area by default.

**Syntax**

```css
selector {
  width: value;
}
```

**Example**

```html
<div class="box">This is a box.</div>
```

```css
.box {
  width: 300px;
  background-color: lightblue;
}
```

The content area of `.box` has a width of `300px`.

# 🗁 Height Property

The `height` property specifies the height of an element's content area by default.

**Syntax**

```css
selector {
  height: value;
}
```

**Example**

```css
.box {
  width: 300px;
  height: 200px;
  background-color: lightgreen;
}
```

The content area has a width of `300px` and a height of `200px`.

# 🗁 CSS Dimension Units

CSS supports different units for defining element dimensions.

**Absolute units**

Absolute units represent fixed physical or CSS dimensions.

| Unit | Description |
| --- | --- |
| `px` | CSS pixels |
| `cm` | Centimeters |
| `mm` | Millimeters |
| `in` | Inches |
| `pt` | Points |
| `pc` | Picas |

Example:

```css
.box {
  width: 300px;
  height: 150px;
}
```

Pixels are commonly used for precise interface dimensions.

**Relative units**

Relative units calculate dimensions based on another value or context.

| Unit | Description |
| --- | --- |
| `%` | Percentage of a reference dimension |
| `em` | Relative to the element's font size for the relevant property |
| `rem` | Relative to the root element's font size |
| `vw` | Percentage of the viewport width |
| `vh` | Percentage of the viewport height |
| `vmin` | Percentage of the smaller viewport dimension |
| `vmax` | Percentage of the larger viewport dimension |
| `dvw` | Percentage of the dynamic viewport width |
| `dvh` | Percentage of the dynamic viewport height |

Example:

```css
.container {
  width: 80%;
  min-height: 50vh;
}
```

The container occupies 80% of its containing block's width and has a minimum height equal to 50% of the viewport height.

# 🗁 Percentage Width and Height

Percentage dimensions depend on the containing block.

**Percentage width**

```html
<div class="parent">
  <div class="child">Child element</div>
</div>
```

```css
.parent {
  width: 600px;
}

.child {
  width: 50%;
}
```

The child element's width is `300px`, assuming the parent's content width is `600px`.

**Percentage height**

```css
.parent {
  height: 400px;
}

.child {
  height: 50%;
}
```

The child element's height is `200px` when its containing block has a definite height of `400px`.

A percentage height may behave differently when the containing block's height is not explicitly determined. Percentage heights generally require a definite containing-block height to resolve as expected.

# 🗁 Min-Width and Max-Width

The `min-width` and `max-width` properties define the minimum and maximum width an element can have.

**min-width**

Prevents an element from becoming narrower than a specified value.

```css
.container {
  min-width: 300px;
}
```

**max-width**

Prevents an element from becoming wider than a specified value.

```css
.container {
  max-width: 1200px;
}
```

**Combined example**

```css
.container {
  width: 90%;
  min-width: 300px;
  max-width: 1200px;
  margin-inline: auto;
}
```

This creates a responsive container that:

* Occupies 90% of the available containing-block width.
* Does not become narrower than `300px`.
* Does not become wider than `1200px`.
* Is horizontally centered when its containing block provides additional space.

# 🗁 Min-Height and Max-Height

The `min-height` and `max-height` properties control the vertical dimension limits of an element.

**min-height**

Defines the minimum height of an element.

```css
.content {
  min-height: 300px;
}
```

The element can grow beyond `300px` when its content requires more space.

**max-height**

Defines the maximum height of an element's content area.

```css
.content {
  max-height: 400px;
  overflow-y: auto;
}
```

When content exceeds the available height, vertical scrolling is enabled.

**Combined example**

```css
.panel {
  min-height: 200px;
  max-height: 500px;
  overflow-y: auto;
}
```

# 🗁 Width and Height with Box Sizing

By default, CSS uses the `content-box` box-sizing model.

In this model, the declared width and height apply only to the content area. Padding and borders are added outside those dimensions.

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

Using `box-sizing: border-box` includes padding and borders within the declared dimensions.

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

# 🗁 Auto Width and Height

The `auto` value allows the browser to calculate dimensions according to the layout rules and available space.

**Auto width**

```css
.container {
  width: auto;
}
```

For a typical block-level element in normal flow, `width: auto` generally fills the available width of its containing block, subject to other layout constraints.

**Auto height**

```css
.container {
  height: auto;
}
```

For a typical block-level element, the height grows according to its content and layout.

**Example**

```html
<div class="container">
  <p>First paragraph.</p>
  <p>Second paragraph.</p>
  <p>Third paragraph.</p>
</div>
```

```css
.container {
  width: 500px;
  height: auto;
  padding: 20px;
}
```

The height adjusts as the content changes.

# 🗁 Viewport-Based Dimensions

Viewport units are useful for creating layouts based on the browser's visible area.

**Viewport width**

```css
.hero {
  width: 100vw;
}
```

`100vw` represents 100% of the viewport width.

**Viewport height**

```css
.hero {
  height: 100vh;
}
```

`100vh` represents 100% of the viewport height.

**Dynamic viewport height**

```css
.hero {
  min-height: 100dvh;
}
```

`100dvh` follows the dynamic viewport height, which can change as mobile browser interface elements expand or collapse.

**Small and large viewport units**

* `svh`: Based on the small viewport height.
* `lvh`: Based on the large viewport height.
* `dvh`: Based on the dynamic viewport height.

These units are useful when designing full-screen layouts for mobile browsers.

**Practical example**

```css
.hero {
  min-height: 100vh;
  min-height: 100dvh;
  display: grid;
  place-items: center;
}
```

The first declaration provides a fallback, while the second uses dynamic viewport height in browsers that support it.

# 🗁 Intrinsic Sizing Keywords

CSS provides intrinsic sizing keywords that allow dimensions to adapt to an element's content.

| Keyword | Description |
| --- | --- |
| `min-content` | Uses the smallest size the content can take without avoidable overflow |
| `max-content` | Uses the maximum intrinsic content size without wrapping where applicable |
| `fit-content` | Fits the available space while respecting intrinsic size constraints |
| `stretch` | Stretches the element to fill the available space in the relevant sizing context |

**Example**

```css
.container {
  width: max-content;
}

.button {
  width: fit-content;
}

.sidebar {
  width: min-content;
}
```

**Using fit-content()**

The `fit-content()` function can constrain an element's size within an available space.

```css
.container {
  width: fit-content(500px);
}
```

# 🗁 Responsive Width and Height

Responsive dimensions allow elements to adapt to different screen sizes and available space.

**Using percentage width**

```css
.container {
  width: 90%;
  margin-inline: auto;
}
```

**Using maximum width**

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin-inline: auto;
}
```

**Using CSS clamp()**

```css
.hero {
  width: clamp(300px, 80%, 1200px);
  min-height: clamp(300px, 60vh, 700px);
  margin-inline: auto;
}
```

The `clamp()` function defines a minimum, preferred, and maximum value.

**Using media queries**

```css
.container {
  width: 100%;
  padding: 16px;
}

@media (min-width: 768px) {
  .container {
    max-width: 720px;
    margin-inline: auto;
  }
}

@media (min-width: 1200px) {
  .container {
    max-width: 1140px;
  }
}
```

# 🗁 Aspect Ratio

The `aspect-ratio` property defines a preferred width-to-height ratio for an element.

**Syntax**

```css
selector {
  aspect-ratio: width / height;
}
```

**Example**

```css
.video {
  width: 100%;
  aspect-ratio: 16 / 9;
  background-color: black;
}
```

The browser calculates the preferred height based on the available width.

Other common ratios include:

```css
.square {
  aspect-ratio: 1 / 1;
}

.portrait {
  aspect-ratio: 3 / 4;
}

.landscape {
  aspect-ratio: 4 / 3;
}
```

The aspect ratio provides a preferred sizing relationship. Explicit width and height constraints, content, and layout rules can affect the final rendered dimensions.

# 🗁 Common Practical Patterns

**Centered container**

```css
.container {
  width: min(90%, 1200px);
  margin-inline: auto;
}
```

**Full-screen section**

```css
.section {
  min-height: 100vh;
  min-height: 100dvh;
}
```

**Responsive image**

```css
img {
  display: block;
  max-width: 100%;
  height: auto;
}
```

**Fixed-size icon**

```css
.icon {
  width: 24px;
  height: 24px;
}
```

**Responsive card**

```css
.card {
  width: 100%;
  max-width: 350px;
  min-height: 200px;
}
```

**Scrollable content panel**

```css
.panel {
  max-height: 400px;
  overflow-y: auto;
}
```

# 🗁 Best Practices

* Use `max-width` to prevent content containers from becoming excessively wide.
* Prefer flexible dimensions for responsive layouts.
* Use `min-height` when content may grow beyond an initial design height.
* Avoid fixed heights for text-heavy content unless the layout requires them.
* Use `box-sizing: border-box` for more predictable element dimensions.
* Use `aspect-ratio` for images, videos, and media containers.
* Use viewport units carefully, particularly on mobile devices.
* Use `min()`, `max()`, and `clamp()` for flexible dimension constraints.
* Always test layouts with different content lengths and viewport sizes.

# 🗁 Common Mistakes

**Using fixed width without considering smaller screens**

```css
.container {
  width: 1200px;
}
```

This can cause horizontal overflow on smaller screens.

A more responsive approach:

```css
.container {
  width: 100%;
  max-width: 1200px;
  padding-inline: 16px;
  margin-inline: auto;
}
```

**Using fixed height for dynamic content**

```css
.card {
  height: 200px;
}
```

Content may overflow when its amount increases.

A more flexible approach:

```css
.card {
  min-height: 200px;
}
```

**Forgetting padding and border calculations**

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
}
```

The total width is `350px` under the default `content-box` model.

Use `box-sizing: border-box` when the declared width should include padding and borders.

**Using percentage height without a definite containing-block height**

```css
.parent {
  height: auto;
}

.child {
  height: 50%;
}
```

The percentage height may not resolve to the expected value.

Provide a definite containing-block height when percentage height is required.

# 🗁 Summary

The CSS `width` and `height` properties control the dimensions of elements.

Important related properties and concepts include:

* `min-width` and `max-width` for horizontal constraints.
* `min-height` and `max-height` for vertical constraints.
* `auto` for automatic sizing.
* Percentage and viewport units for flexible dimensions.
* Intrinsic sizing keywords for content-based sizing.
* `aspect-ratio` for maintaining proportional dimensions.
* `box-sizing` for controlling how padding and borders affect dimensions.

Understanding CSS dimensions is essential for building predictable, responsive, and maintainable layouts.
