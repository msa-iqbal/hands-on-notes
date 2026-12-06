# CSS Box Model

The CSS box model describes how browsers calculate the dimensions and spacing of HTML elements.

Every element rendered as a box consists of four areas:

* Content
* Padding
* Border
* Margin

Understanding the box model is essential for controlling element dimensions, spacing, alignment, and layout.

# 🗁 Understanding the CSS Box Model

The box model consists of four nested areas.

```mermaid
flowchart TD
    A["Margin"] --> B["Border"]
    B --> C["Padding"]
    C --> D["Content"]

    style A fill:#fef3c7,stroke:#d97706,color:#78350f
    style B fill:#fed7aa,stroke:#ea580c,color:#7c2d12
    style C fill:#bfdbfe,stroke:#2563eb,color:#1e3a8a
    style D fill:#bbf7d0,stroke:#16a34a,color:#14532d
```

| Area | Description |
|---|---|
| Content | The actual text, image, or other content inside an element |
| Padding | Space between the content and border |
| Border | Line surrounding the padding and content |
| Margin | Space outside the border, separating the element from other elements |

Example:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 5px solid #2563eb;
    margin: 15px;
}
```

Under the default `content-box` model, the total horizontal space occupied by this element is:

```text
Content width:       300px
Left padding:         20px
Right padding:        20px
Left border:           5px
Right border:          5px
Left margin:          15px
Right margin:         15px
--------------------------------
Total width:         380px
```

# 🗁 Content Area

The content area contains the actual content of an element.

It may contain:

* Text
* Images
* Videos
* Form controls
* Other HTML elements

The `width` and `height` properties define the content dimensions when `box-sizing: content-box` is used.

```css
.box {
    width: 300px;
    height: 150px;
    background-color: lightblue;
}
```

The content area has a width of `300px` and a height of `150px`.

Padding and borders are added outside these dimensions under the default box-sizing model.

# 🗁 Padding

Padding creates space between the content and the element's border.

Padding belongs to the element's visible box and has the same background painting as the content area.

**Individual padding properties**

```css
.box {
    padding-top: 20px;
    padding-right: 30px;
    padding-bottom: 20px;
    padding-left: 30px;
}
```

**Padding shorthand**

The `padding` property allows all four sides to be configured using one declaration.

```css
.box {
    padding: 20px;
}
```

The number of values determines which sides receive the specified padding.

| Values | Result |
|---|---|
| One value | All four sides |
| Two values | Top and bottom; left and right |
| Three values | Top; left and right; bottom |
| Four values | Top; right; bottom; left |

Examples:

```css
/* All sides */
.box-one {
    padding: 20px;
}

/* Vertical: 20px, horizontal: 30px */
.box-two {
    padding: 20px 30px;
}

/* Top: 10px, horizontal: 20px, bottom: 30px */
.box-three {
    padding: 10px 20px 30px;
}

/* Top, right, bottom, left */
.box-four {
    padding: 10px 20px 30px 40px;
}
```

The four-value shorthand follows the clockwise order:

```text
Top → Right → Bottom → Left
```

**Logical padding properties**

Logical properties adapt to the writing direction and text orientation.

```css
.box {
    padding-block-start: 20px;
    padding-block-end: 20px;
    padding-inline-start: 30px;
    padding-inline-end: 30px;
}
```

Related shorthand properties:

```css
.box {
    padding-block: 20px;
    padding-inline: 30px;
}
```

* `padding-block` controls the start and end of the block direction.
* `padding-inline` controls the start and end of the inline direction.

Logical properties are especially useful for multilingual interfaces and right-to-left layouts.

**Padding does not accept negative values**

Unlike margin, padding cannot be negative.

```css
/* Invalid */
.box {
    padding: -10px;
}
```

# 🗁 Border

A border surrounds an element's padding and content.

The border can have different widths, styles, and colors.

**Border width**

```css
.box {
    border-width: 2px;
}
```

**Border style**

```css
.box {
    border-style: solid;
}
```

Common border styles include:

| Value | Description |
|---|---|
| `none` | No border |
| `solid` | Continuous line |
| `dashed` | Dashed line |
| `dotted` | Dotted line |
| `double` | Two parallel lines |
| `groove` | Three-dimensional groove effect |
| `ridge` | Three-dimensional ridge effect |
| `inset` | Three-dimensional inset effect |
| `outset` | Three-dimensional outset effect |
| `hidden` | Hidden border, relevant to border conflict resolution in tables |

**Border color**

```css
.box {
    border-color: #2563eb;
}
```

**Border shorthand**

```css
.box {
    border: 2px solid #2563eb;
}
```

The shorthand combines:

```text
border-width border-style border-color
```

**Individual borders**

```css
.box {
    border-top: 2px solid red;
    border-right: 2px dashed blue;
    border-bottom: 2px solid green;
    border-left: 2px dotted orange;
}
```

**Individual border components**

```css
.box {
    border-top-width: 2px;
    border-top-style: solid;
    border-top-color: red;
}
```

**Logical border properties**

```css
.box {
    border-block-start: 2px solid blue;
    border-block-end: 2px solid blue;
    border-inline-start: 2px solid gray;
    border-inline-end: 2px solid gray;
}
```

Logical border properties adapt to writing direction and orientation.

# 🗁 Border Radius

The `border-radius` property rounds an element's corners.

```css
.box {
    border-radius: 10px;
}
```

**Individual corners**

```css
.box {
    border-top-left-radius: 10px;
    border-top-right-radius: 10px;
    border-bottom-right-radius: 10px;
    border-bottom-left-radius: 10px;
}
```

**Border radius shorthand**

```css
.box {
    border-radius: 10px 20px 30px 40px;
}
```

The values follow the clockwise order:

```text
Top-left → Top-right → Bottom-right → Bottom-left
```

**Circular elements**

```css
.avatar {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
}
```

**Elliptical corners**

A slash separates horizontal and vertical radius values.

```css
.box {
    border-radius: 30px / 15px;
}
```

This creates corners with different horizontal and vertical radii.

# 🗁 Margin

Margin creates space outside an element's border.

It separates an element from neighboring elements.

**Individual margin properties**

```css
.box {
    margin-top: 20px;
    margin-right: 30px;
    margin-bottom: 20px;
    margin-left: 30px;
}
```

**Margin shorthand**

```css
.box {
    margin: 20px;
}
```

The same one-, two-, three-, and four-value shorthand patterns used by padding also apply to margin.

```css
/* All sides */
.box-one {
    margin: 20px;
}

/* Vertical and horizontal */
.box-two {
    margin: 20px 30px;
}

/* Top, horizontal, bottom */
.box-three {
    margin: 10px 20px 30px;
}

/* Top, right, bottom, left */
.box-four {
    margin: 10px 20px 30px 40px;
}
```

**Negative margins**

Unlike padding, margins can be negative.

```css
.box {
    margin-top: -20px;
}
```

Negative margins can move elements closer together or cause them to overlap.

Use them carefully because they can make layouts harder to maintain.

**Automatic margins**

The `auto` value allows the browser to distribute available space.

A common example is horizontally centering a block with a constrained width.

```css
.container {
    width: 800px;
    max-width: 100%;
    margin-inline: auto;
}
```

The browser distributes the available inline space between the two sides.

For a responsive container, `max-width` prevents it from exceeding its available space.

**Logical margin properties**

```css
.box {
    margin-block: 20px;
    margin-inline: auto;
}
```

Other logical properties include:

```css
.box {
    margin-block-start: 10px;
    margin-block-end: 20px;
    margin-inline-start: 15px;
    margin-inline-end: 15px;
}
```

# 🗁 Box Sizing

The `box-sizing` property determines how the browser calculates an element's declared width and height.

The two commonly used values are:

* `content-box`
* `border-box`

**Content-box**

`content-box` is the default box-sizing behavior.

The declared width and height apply only to the content area.

```css
.box {
    box-sizing: content-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

The total width is:

```text
Content width:       300px
Left padding:         20px
Right padding:        20px
Left border:           5px
Right border:          5px
--------------------------------
Total width:         350px
```

The general formula is:

```text
Total width =
    content width
    + left padding
    + right padding
    + left border
    + right border
```

Similarly:

```text
Total height =
    content height
    + top padding
    + bottom padding
    + top border
    + bottom border
```

Margins are outside the border box and are not included in the calculated border-box dimensions.

**Border-box**

With `border-box`, the declared width and height include content, padding, and border.

```css
.box {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

The total width remains `300px`.

The content width becomes:

```text
Declared width:      300px
Left padding:         20px
Right padding:        20px
Left border:           5px
Right border:          5px
--------------------------------
Content width:       250px
```

The browser subtracts padding and border from the declared dimensions to calculate the available content area.

**Global border-box reset**

Many modern projects use `border-box` for predictable sizing.

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

This applies the same sizing model to elements and their pseudo-elements.

A commonly used alternative is:

```css
html {
    box-sizing: border-box;
}

*,
*::before,
*::after {
    box-sizing: inherit;
}
```

This allows components to inherit the root sizing model while preserving the ability to override it at specific levels.

# 🗁 Box Model Dimensions

The total dimensions of an element depend on its box-sizing model.

Consider:

```css
.box {
    width: 400px;
    height: 200px;
    padding: 20px;
    border: 5px solid black;
    margin: 30px;
}
```

With `content-box`:

```text
Border-box width  = 400 + 20 + 20 + 5 + 5 = 450px
Border-box height = 200 + 20 + 20 + 5 + 5 = 250px

Total horizontal space including margins = 450 + 30 + 30 = 510px
Total vertical space including margins   = 250 + 30 + 30 = 310px
```

With `border-box`:

```text
Border-box width  = 400px
Border-box height = 200px

Total horizontal space including margins = 400 + 30 + 30 = 460px
Total vertical space including margins   = 200 + 30 + 30 = 260px
```

The margin is outside the border box in both models.

# 🗁 Margin Collapsing

Vertical margins of block-level elements can collapse.

Margin collapsing means that adjacent vertical margins may combine into a single margin instead of being added together.

For two adjacent block elements:

```css
.first {
    margin-bottom: 30px;
}

.second {
    margin-top: 20px;
}
```

The resulting vertical separation is generally `30px`, not `50px`.

For positive margins, the larger margin wins.

```mermaid
flowchart TD
    A["First block: margin-bottom 30px"] --> B["Adjacent vertical margins"]
    C["Second block: margin-top 20px"] --> B
    B --> D["Collapsed margin: 30px"]
```

**Positive and negative margins**

When positive and negative margins collapse, the positive margin is reduced by the absolute value of the negative margin.

For example:

```css
.first {
    margin-bottom: 30px;
}

.second {
    margin-top: -10px;
}
```

The resulting collapsed margin is `20px`.

When both margins are negative, the more negative value determines the resulting collapsed margin.

**When margins collapse**

Margin collapsing can occur:

* Between adjacent block-level siblings in normal flow.
* Between a parent and its first or last in-flow block child when no border, padding, inline content, or other separator prevents it.
* Between the top and bottom margins of certain empty block elements.

Margin collapsing does not occur in the same way for:

* Flex containers and their items.
* Grid containers and their items.
* Absolutely positioned elements.
* Floated elements.
* Inline elements.

**Preventing margin collapsing**

A new block formatting context can prevent certain parent-child margin collapsing behavior.

```css
.parent {
    display: flow-root;
}
```

Other approaches include adding a border or padding where appropriate.

Use `display: flow-root` when you want a block container to establish a new formatting context without introducing unnecessary layout behavior.

# 🗁 Block and Inline Box Behavior

HTML elements can participate in different layout formatting contexts.

Their display behavior affects how their boxes are sized and positioned.

**Block-level boxes**

Block-level boxes normally:

* Start on a new line.
* Extend across the available inline space by default.
* Accept width and height.
* Accept margin and padding on all sides.

```css
.box {
    display: block;
    width: 300px;
    height: 100px;
    padding: 20px;
    margin: 20px;
}
```

Examples of commonly block-level HTML elements include `div`, `p`, `section`, and `article`.

**Inline boxes**

Inline boxes participate in inline formatting and flow alongside text.

For ordinary non-replaced inline elements:

* Width and height do not control the inline box in the same way as block boxes.
* Horizontal padding, borders, and margins affect inline layout.
* Vertical padding and borders can extend visually beyond the line box without increasing its line-box height in the same way as block layout.

```css
span {
    display: inline;
    padding: 5px;
    border: 1px solid blue;
}
```

**Inline-block boxes**

`inline-block` combines inline participation with a block-like internal box.

```css
.button {
    display: inline-block;
    width: 150px;
    padding: 10px 20px;
    margin: 10px;
}
```

An inline-block element can sit alongside other inline-level content while accepting explicit width and height.

# 🗁 Intrinsic and Extrinsic Sizing

CSS sizing can be influenced by content or by explicitly assigned dimensions.

**Intrinsic sizing**

Intrinsic sizing is based on an element's content and its natural dimensions.

Important sizing keywords include:

| Value | Meaning |
|---|---|
| `min-content` | Minimum size needed without avoidable overflow |
| `max-content` | Preferred size without soft wrapping opportunities |
| `fit-content` | Sizes the box using available space while respecting intrinsic limits |

Example:

```css
.container {
    width: max-content;
}
```

```css
.text {
    width: min-content;
}
```

**Extrinsic sizing**

Extrinsic sizing uses dimensions specified by CSS.

```css
.container {
    width: 500px;
    height: 300px;
}
```

**Min and max dimensions**

The `min-width`, `max-width`, `min-height`, and `max-height` properties constrain an element's dimensions.

```css
.container {
    width: 100%;
    max-width: 1200px;
    min-height: 300px;
}
```

A common responsive pattern is:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin-inline: auto;
}
```

# 🗁 Overflow and the Box Model

The `overflow` property controls what happens when content exceeds an element's content box.

Common values:

| Value | Behavior |
|---|---|
| `visible` | Content can extend outside the box |
| `hidden` | Overflow is clipped |
| `clip` | Overflow is clipped without creating a scroll container |
| `scroll` | Scrollbars are provided |
| `auto` | Scrollbars appear when necessary |

Example:

```css
.card {
    width: 300px;
    height: 150px;
    overflow: auto;
}
```

Horizontal and vertical overflow can be controlled separately.

```css
.container {
    overflow-x: auto;
    overflow-y: hidden;
}
```

Overflow is useful for controlling content that exceeds fixed or constrained dimensions.

# 🗁 Box Model and Developer Tools

Browser developer tools provide a visual representation of the CSS box model.

In Chromium-based browsers:

* Open Developer Tools.
* Inspect an HTML element.
* Select the Computed panel.
* Find the Box Model diagram.

The diagram displays:

* Content dimensions.
* Padding values.
* Border widths.
* Margin values.

The Styles panel also shows which CSS declarations determine the element's dimensions.

Use these tools to diagnose unexpected spacing, sizing, and alignment issues.

# 🗁 Practical Examples

**Responsive card**

```html
<div class="card">
    <h2>CSS Box Model</h2>
    <p>
        Learn how content, padding, borders,
        and margins determine element dimensions.
    </p>
    <a href="#">Learn More</a>
</div>
```

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

.card {
    width: 100%;
    max-width: 400px;

    padding: 24px;
    margin: 20px auto;

    border: 1px solid #e2e8f0;
    border-radius: 12px;

    background-color: white;
}

.card h2 {
    margin-top: 0;
}

.card p {
    margin-bottom: 20px;
}

.card a {
    display: inline-block;
    padding: 10px 16px;

    background-color: #2563eb;
    color: white;

    text-decoration: none;
    border-radius: 6px;
}
```

**Centered container**

```css
.container {
    width: 90%;
    max-width: 1200px;

    margin-inline: auto;
    padding-inline: 20px;
}
```

**Consistent form controls**

```css
.form-control {
    display: block;
    width: 100%;

    padding: 12px 14px;

    border: 1px solid #cbd5e1;
    border-radius: 6px;

    box-sizing: border-box;
}
```

**Circular avatar**

```css
.avatar {
    width: 80px;
    height: 80px;

    border-radius: 50%;
    border: 3px solid white;

    object-fit: cover;
}
```

**Spacing with logical properties**

```css
.article {
    padding-block: 32px;
    padding-inline: 24px;
}

.article h2 {
    margin-block-end: 16px;
}

.article p {
    margin-block-end: 20px;
}
```

# 🗁 Common Mistakes

* Forgetting that the default `content-box` model adds padding and borders outside the declared width and height.
* Assuming margin is included in the element's border-box dimensions.
* Using fixed widths without considering available viewport space.
* Confusing padding with margin.
* Using negative padding, which is invalid.
* Expecting vertical margins of adjacent block elements always to add together.
* Forgetting that `auto` margins require available space to distribute.
* Applying width and height to ordinary inline elements and expecting block-like sizing behavior.
* Adding unnecessary fixed heights that cause content overflow.
* Using large margins to compensate for an incorrectly structured layout.
* Forgetting that `border-radius` rounds corners but does not necessarily clip overflowing child content.
* Ignoring logical properties when developing multilingual or right-to-left interfaces.

# 🗁 Best Practices

* Use `box-sizing: border-box` consistently across a project.
* Prefer responsive widths and `max-width` over unnecessary fixed widths.
* Use padding for internal spacing and margin for external spacing.
* Use logical properties such as `margin-inline` and `padding-block` for direction-aware layouts.
* Avoid fixed heights when content may grow dynamically.
* Use `gap` in Flexbox and Grid layouts when spacing between items is required.
* Use browser developer tools to inspect unexpected dimensions and spacing.
* Keep spacing values consistent through CSS custom properties.

Example spacing system:

```css
:root {
    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-5: 24px;
    --space-6: 32px;
    --space-7: 48px;
}

.card {
    padding: var(--space-5);
    margin-block: var(--space-4);
}
```

# 🗁 Key Takeaways

* Every CSS box consists of content, padding, border, and margin.
* Padding creates space inside the border.
* Margin creates space outside the border.
* Borders surround content and padding.
* `content-box` adds padding and borders outside declared dimensions.
* `border-box` includes padding and borders within declared dimensions.
* Negative margins are valid, but negative padding is not.
* Vertical margins can collapse under specific block-layout conditions.
* Block, inline, and inline-block elements have different box behavior.
* Intrinsic sizing keywords help size elements according to content.
* Overflow controls how excess content is handled.
* Developer tools help inspect and debug box dimensions.

# 🗁 Further Learning

* [MDN — Introduction to the CSS Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Introduction_to_the_CSS_box_model)
* [MDN — CSS Box Sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)
* [MDN — CSS Margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)
* [MDN — CSS Padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)
* [MDN — CSS Border](https://developer.mozilla.org/en-US/docs/Web/CSS/border)
* [MDN — CSS Margin Collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing)
* [MDN — CSS Overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
