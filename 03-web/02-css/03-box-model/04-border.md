# CSS Border

The CSS `border` property allows you to create visible boundaries around HTML elements.

Borders are part of the CSS box model and are positioned between padding and margin.

A border can be customized by controlling its:

* Width
* Style
* Color
* Individual sides
* Corner radius

Borders are commonly used for cards, buttons, form controls, containers, tables, and other interface components.

# 🗁 Border Properties

CSS provides several properties for controlling borders.

| Property | Description |
| --- | --- |
| `border-width` | Sets the border thickness |
| `border-style` | Sets the border appearance |
| `border-color` | Sets the border color |
| `border` | Shorthand for width, style, and color |
| `border-top` | Sets the top border |
| `border-right` | Sets the right border |
| `border-bottom` | Sets the bottom border |
| `border-left` | Sets the left border |
| `border-radius` | Rounds the corners of an element |

# 🗁 Border Width

The `border-width` property specifies the thickness of an element's border.

**Syntax**

```css
selector {
  border-width: value;
}
```

**Example**

```css
.box {
  border-width: 5px;
  border-style: solid;
}
```

Common border width values:

```css
.box {
  border-width: thin;
}

.box {
  border-width: medium;
}

.box {
  border-width: thick;
}

.box {
  border-width: 2px;
}
```

You can also specify different widths for individual sides.

```css
.box {
  border-width: 2px 4px 6px 8px;
  border-style: solid;
}
```

The values follow the same clockwise shorthand order as margin and padding.

* One value: All four sides.
* Two values: Top and bottom, then left and right.
* Three values: Top, left and right, then bottom.
* Four values: Top, right, bottom, then left.

**Important:** A border must have a visible border style before its width can be rendered.

# 🗁 Border Style

The `border-style` property defines how the border appears.

Common border styles include:

| Value | Description |
| --- | --- |
| `none` | No border |
| `hidden` | Hidden border, mainly relevant to table border conflict resolution |
| `solid` | Single solid line |
| `dashed` | Dashed line |
| `dotted` | Dotted line |
| `double` | Double line |
| `groove` | Three-dimensional grooved effect |
| `ridge` | Three-dimensional ridged effect |
| `inset` | Three-dimensional inset effect |
| `outset` | Three-dimensional outset effect |

**Example**

```css
.solid {
  border: 2px solid black;
}

.dashed {
  border: 2px dashed blue;
}

.dotted {
  border: 2px dotted red;
}

.double {
  border: 4px double green;
}
```

**Individual border styles**

```css
.box {
  border-top-style: solid;
  border-right-style: dashed;
  border-bottom-style: dotted;
  border-left-style: double;
}
```

# 🗁 Border Color

The `border-color` property specifies the color of an element's border.

**Example**

```css
.box {
  border-style: solid;
  border-width: 2px;
  border-color: red;
}
```

CSS supports different color formats.

```css
.box {
  border-color: red;
}

.box {
  border-color: #ff0000;
}

.box {
  border-color: rgb(255 0 0);
}

.box {
  border-color: hsl(0 100% 50%);
}
```

**Different colors for each side**

```css
.box {
  border-style: solid;
  border-color: red green blue orange;
}
```

The colors are applied clockwise, starting from the top.

# 🗁 Border Shorthand Property

The `border` shorthand property allows you to define border width, style, and color in a single declaration.

**Syntax**

```css
selector {
  border: width style color;
}
```

**Example**

```css
.box {
  border: 2px solid black;
}
```

This creates a 2px solid black border on all four sides.

The order of width, style, and color components is flexible.

```css
.box {
  border: solid 2px blue;
}
```

**Important:** The border style must be specified to create a visible border. If omitted, its initial value is `none`.

# 🗁 Individual Border Sides

CSS allows you to style each side of an element independently.

| Property | Description |
| --- | --- |
| `border-top` | Controls the top border |
| `border-right` | Controls the right border |
| `border-bottom` | Controls the bottom border |
| `border-left` | Controls the left border |

**Example**

```css
.box {
  border-top: 2px solid red;
  border-right: 3px dashed blue;
  border-bottom: 4px dotted green;
  border-left: 5px double orange;
}
```

You can also control each side's width, style, and color separately.

```css
.box {
  border-top-width: 2px;
  border-top-style: solid;
  border-top-color: red;
}
```

# 🗁 Border Radius

The `border-radius` property rounds the corners of an element's border box.

**Syntax**

```css
selector {
  border-radius: value;
}
```

**Example**

```css
.box {
  border: 2px solid black;
  border-radius: 10px;
}
```

All four corners receive a 10px radius.

**One value**

```css
.box {
  border-radius: 10px;
}
```

All corners receive the same radius.

**Two values**

```css
.box {
  border-radius: 10px 20px;
}
```

The first value applies to the top-left and bottom-right corners.

The second value applies to the top-right and bottom-left corners.

**Three values**

```css
.box {
  border-radius: 10px 20px 30px;
}
```

The values represent:

* Top-left: 10px
* Top-right and bottom-left: 20px
* Bottom-right: 30px

**Four values**

```css
.box {
  border-radius: 10px 20px 30px 40px;
}
```

The values follow clockwise order:

* Top-left: 10px
* Top-right: 20px
* Bottom-right: 30px
* Bottom-left: 40px

**Creating a circle**

```css
.circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background-color: lightblue;
}
```

For a perfect circle, the element should have equal width and height.

**Creating a pill-shaped button**

```css
.button {
  padding: 12px 24px;
  border: none;
  border-radius: 999px;
}
```

**Elliptical border radius**

You can specify separate horizontal and vertical radii using a slash.

```css
.box {
  border-radius: 50% / 25%;
}
```

This creates elliptical corner shapes.

# 🗁 Individual Corner Radius

Each corner can also be customized independently.

| Property | Description |
| --- | --- |
| `border-top-left-radius` | Top-left corner |
| `border-top-right-radius` | Top-right corner |
| `border-bottom-right-radius` | Bottom-right corner |
| `border-bottom-left-radius` | Bottom-left corner |

**Example**

```css
.box {
  border-top-left-radius: 20px;
  border-top-right-radius: 10px;
  border-bottom-right-radius: 30px;
  border-bottom-left-radius: 5px;
}
```

# 🗁 Logical Border Properties

CSS logical border properties define borders according to the writing direction and text flow.

They are useful for internationalized interfaces, including right-to-left languages.

**Logical border sides**

| Property | Description |
| --- | --- |
| `border-block-start` | Border at the start of the block axis |
| `border-block-end` | Border at the end of the block axis |
| `border-inline-start` | Border at the start of the inline axis |
| `border-inline-end` | Border at the end of the inline axis |

**Example**

```css
.box {
  border-inline-start: 4px solid blue;
  border-block-end: 1px solid gray;
}
```

In a typical horizontal left-to-right writing mode:

* Block start corresponds to the top.
* Block end corresponds to the bottom.
* Inline start corresponds to the left.
* Inline end corresponds to the right.

The browser adjusts these logical sides according to the writing mode and direction.

# 🗁 Border Image

The `border-image` property allows you to use an image or gradient as an element's border.

It uses several related properties:

| Property | Description |
| --- | --- |
| `border-image-source` | Specifies the image or gradient |
| `border-image-slice` | Defines how the image is divided |
| `border-image-width` | Defines the border image width |
| `border-image-outset` | Extends the border image beyond the border box |
| `border-image-repeat` | Controls how border image sections are repeated |

**Example**

```css
.box {
  border: 10px solid transparent;
  border-image-source: linear-gradient(
    45deg,
    red,
    blue
  );
  border-image-slice: 1;
}
```

A shorter shorthand is:

```css
.box {
  border: 10px solid;
  border-image: linear-gradient(45deg, red, blue) 1;
}
```

The border must have a nonzero width for the border image to be visible.

# 🗁 Border and Box Sizing

Borders affect the total dimensions of an element.

With the default `content-box` model, borders are added outside the declared content width and height.

**Example**

```css
.box {
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

The total dimensions become:

```text
Content width:  300px
Left padding:    20px
Right padding:   20px
Left border:      5px
Right border:     5px
----------------------
Total width:    350px
```

The total height is:

```text
Content height: 200px
Top padding:     20px
Bottom padding:  20px
Top border:       5px
Bottom border:    5px
----------------------
Total height:   250px
```

Using `box-sizing: border-box` includes padding and borders within the declared dimensions.

```css
.box {
  box-sizing: border-box;
  width: 300px;
  height: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

The total dimensions remain `300px × 200px`.

# 🗁 Outline vs Border

The CSS `outline` property draws a line outside an element's border.

Although outlines look similar to borders, they behave differently.

| Feature | Border | Outline |
| --- | --- | --- |
| Position | Part of the box model | Outside the border |
| Layout space | Affects element dimensions unless included through `box-sizing` | Does not affect layout dimensions |
| Individual sides | Supported | No individual-side outline properties |
| Border radius | Supports rounded corners | Does not provide equivalent corner-specific control |
| Common use | Element boundaries | Focus indicators and visual highlighting |

**Example**

```css
.box {
  border: 2px solid black;
  outline: 3px solid red;
  outline-offset: 4px;
}
```

The outline appears outside the border without increasing the element's layout dimensions.

**Focus indicator example**

```css
button:focus-visible {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

Outlines are particularly useful for accessible keyboard focus indicators.

# 🗁 Border in Different Layouts

Borders can be applied to elements regardless of whether they participate in normal flow, flexbox, or grid layouts.

**Normal flow**

```css
.article {
  border-bottom: 1px solid #ddd;
}
```

**Flexbox**

```css
.flex-item {
  border: 1px solid #ccc;
}
```

**Grid**

```css
.grid-item {
  border: 1px solid #ddd;
}
```

Borders affect the element's box dimensions according to its box-sizing model.

# 🗁 Common Practical Patterns

**Card border**

```css
.card {
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: 24px;
}
```

**Input border**

```css
.input {
  border: 1px solid #ccc;
  border-radius: 6px;
  padding: 10px 12px;
}

.input:focus {
  border-color: blue;
  outline: 2px solid transparent;
}
```

**Bottom-only border**

```css
.heading {
  border-bottom: 2px solid #333;
  padding-bottom: 10px;
}
```

**Left accent border**

```css
.alert {
  border-left: 4px solid orange;
  padding: 16px;
}
```

**Dashed container**

```css
.upload-area {
  border: 2px dashed #999;
  border-radius: 10px;
  padding: 40px;
}
```

**Circular avatar**

```css
.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 2px solid white;
  object-fit: cover;
}
```

# 🗁 Best Practices

* Use the border shorthand when width, style, and color are defined together.
* Use individual border properties when different sides require different styles.
* Use `border-radius` for rounded corners and circular elements.
* Use logical border properties for writing-direction-aware interfaces.
* Remember that borders affect dimensions under the `content-box` model.
* Use `box-sizing: border-box` for predictable component dimensions.
* Use outlines for visible keyboard focus indicators.
* Maintain consistent border colors, widths, and radii across related components.
* Avoid using borders as the only method of communicating important information.

# 🗁 Common Mistakes

**Forgetting border style**

```css
.box {
  border-width: 2px;
  border-color: red;
}
```

The border remains invisible because the default `border-style` is `none`.

Correct approach:

```css
.box {
  border: 2px solid red;
}
```

**Using border radius without understanding element dimensions**

```css
.circle {
  width: 100px;
  height: 80px;
  border-radius: 50%;
}
```

This creates an elliptical shape rather than a perfect circle.

For a perfect circle:

```css
.circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;
}
```

**Forgetting borders affect dimensions**

```css
.box {
  width: 300px;
  border: 5px solid black;
}
```

Under `content-box`, the total width becomes `310px`.

Use `box-sizing: border-box` if the total width should remain `300px`.

**Removing focus indicators**

```css
button:focus {
  outline: none;
}
```

Removing focus indicators without providing an accessible replacement makes keyboard navigation harder.

Provide a visible alternative:

```css
button:focus-visible {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

# 🗁 Summary

The CSS `border` property controls the visible boundary around an element.

Important concepts include:

* Border width, style, and color.
* Border shorthand and individual side properties.
* Rounded corners using `border-radius`.
* Logical border properties.
* Image-based borders using `border-image`.
* Border effects on box dimensions.
* Differences between borders and outlines.

Understanding borders is essential for creating visually consistent components, clear element boundaries, and accessible interfaces.
