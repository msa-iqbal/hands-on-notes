# CSS Normal Flow

Normal flow is the default layout behavior browsers use to arrange HTML elements when no special positioning or layout techniques change their placement.

It determines how elements are positioned and how they interact with surrounding content.

Normal flow primarily includes:

* Block formatting context.
* Inline formatting context.
* Inline and block-level layout behavior.
* Vertical margin collapsing.
* Line box generation.

Understanding normal flow is essential before learning Flexbox, Grid, positioning, and other CSS layout techniques.

# 🗁 How Normal Flow Works

In normal flow, elements are arranged according to their formatting context and display behavior.

For example:

```html
<div class="box">First Box</div>
<div class="box">Second Box</div>
<div class="box">Third Box</div>
```

```css
.box {
  padding: 20px;
  background-color: lightblue;
  margin-bottom: 10px;
}
```

The block elements appear vertically, one after another.

The browser automatically calculates their positions based on their dimensions, margins, padding, borders, and surrounding content.

# 🗁 Block Formatting Context

Block-level boxes participate in block layout.

In a typical horizontal writing mode:

* Block boxes are laid out vertically.
* Each block normally starts on a new line.
* Their outer width generally fills the available inline space.
* Their vertical position depends on preceding content and margins.

Example:

```html
<div class="container">
  <div class="box">Box One</div>
  <div class="box">Box Two</div>
  <div class="box">Box Three</div>
</div>
```

```css
.container {
  width: 400px;
}

.box {
  padding: 20px;
  background-color: lightblue;
  border: 1px solid black;
}
```

Each box occupies its own row.

# 🗁 Inline Formatting Context

Inline-level content is arranged horizontally within line boxes.

Examples include:

* Text.
* `span`.
* `strong`.
* `em`.
* Inline links.

Example:

```html
<p>
  Learn <strong>HTML</strong>,
  <span>CSS</span>, and
  <a href="#">JavaScript</a>.
</p>
```

The inline elements participate in the same line when sufficient space is available.

When content exceeds the available width, the browser creates additional line boxes and wraps content onto subsequent lines.

# 🗁 Line Boxes

A line box is the rectangular area that contains inline-level content within a block container.

The browser creates line boxes to arrange text and inline elements.

Example:

```css
.article {
  width: 300px;
  font-size: 18px;
  line-height: 1.6;
}
```

If the text cannot fit on one line, it wraps into additional line boxes.

The `line-height` property controls the height of the inline formatting line box and influences vertical spacing between lines.

Inline elements with different font sizes, vertical alignment, and other text properties can influence line box dimensions.

# 🗁 How Elements Occupy Space

An element's position in normal flow depends on its box dimensions.

The CSS box model consists of:

* Content.
* Padding.
* Border.
* Margin.

Example:

```css
.box {
  width: 200px;
  height: 100px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

With the default `box-sizing: content-box`, the total rendered width is:

```text
Content width: 200px
Left and right padding: 40px
Left and right border: 10px

Total width: 250px
```

The margins create additional external spacing between surrounding boxes.

With `box-sizing: border-box`, the declared width includes content, padding, and borders.

# 🗁 Vertical Margin Collapsing

In normal flow, vertical margins of certain block-level boxes can collapse.

Margin collapsing means adjacent vertical margins combine into a single margin rather than being added together.

Example:

```html
<div class="first">First Element</div>
<div class="second">Second Element</div>
```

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

Important rules:

* Adjacent vertical margins can collapse.
* Horizontal margins do not collapse.
* Parent and child vertical margins can collapse under certain conditions.
* Margins of empty blocks can collapse.
* Borders, padding, inline content, and certain formatting contexts can prevent margin collapsing.

Negative margins introduce additional rules. When positive and negative margins collapse together, the result is based on the largest positive margin plus the most negative margin.

# 🗁 Parent and Child Margin Collapsing

A parent's top or bottom margin can sometimes collapse with the corresponding margin of its first or last in-flow child.

Example:

```html
<div class="parent">
  <div class="child">Content</div>
</div>
```

```css
.parent {
  background-color: lightblue;
}

.child {
  margin-top: 30px;
}
```

Depending on the layout conditions, the child's top margin can appear outside the parent rather than creating space inside it.

A common way to establish a separate formatting context is:

```css
.parent {
  display: flow-root;
}
```

This prevents the parent's margins from collapsing with its in-flow children.

Adding a border or padding can also prevent this type of collapsing.

# 🗁 Normal Flow and Floated Elements

Floated elements are removed from the normal block flow, but surrounding inline content can flow around them.

Example:

```html
<article>
  <img src="photo.jpg" alt="Example photo">
  <p>
    This text flows around the floated image.
    Additional content continues beside the image.
  </p>
</article>
```

```css
article img {
  float: left;
  width: 150px;
  margin-right: 16px;
}
```

The image is floated, allowing text to wrap around it.

Floats affect normal flow differently from absolutely positioned elements.

# 🗁 Normal Flow and Positioned Elements

Some positioning methods change how elements participate in normal flow.

| Position | Normal Flow Behavior |
| --- | --- |
| `static` | Remains in normal flow. |
| `relative` | Remains in normal flow; visually offset from its normal position. |
| `absolute` | Removed from normal flow. |
| `fixed` | Removed from normal flow. |
| `sticky` | Remains in normal flow and can become visually stuck during scrolling. |

Example:

```css
.relative {
  position: relative;
  top: 10px;
}

.absolute {
  position: absolute;
  top: 20px;
  right: 20px;
}
```

The relatively positioned element retains its original layout space, while the absolutely positioned element does not occupy its original flow position.

These positioning behaviors are covered in the dedicated positioning section.

# 🗁 Normal Flow and Flexbox

Flexbox changes how direct children are arranged.

Example:

```css
.container {
  display: flex;
  gap: 16px;
}
```

Instead of following ordinary block layout, the children become flex items and participate in the Flexbox layout algorithm.

# 🗁 Normal Flow and Grid

CSS Grid establishes a grid formatting context.

Example:

```css
.container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
}
```

The children are positioned according to grid tracks rather than ordinary block flow.

# 🗁 Practical Example

Consider a simple article layout:

```html
<main class="article">
  <h1>Understanding CSS Layout</h1>

  <p>
    Normal flow is the default way browsers arrange
    elements on a web page.
  </p>

  <p>
    Block elements are generally arranged vertically,
    while inline content flows within line boxes.
  </p>

  <section>
    <h2>Why It Matters</h2>
    <p>
      Understanding normal flow helps developers
      build predictable and maintainable layouts.
    </p>
  </section>
</main>
```

```css
.article {
  max-width: 700px;
  margin-inline: auto;
  padding: 20px;
}

.article h1 {
  margin-bottom: 20px;
}

.article p {
  line-height: 1.6;
  margin-bottom: 16px;
}

.article section {
  padding: 16px;
  background-color: #f2f2f2;
}
```

The browser arranges the heading, paragraphs, and section through normal flow without requiring Flexbox or Grid.

# 🗁 Best Practices

* Understand normal flow before applying advanced layout techniques.
* Use normal flow for ordinary document content whenever possible.
* Use semantic HTML elements to establish meaningful document structure.
* Avoid unnecessary absolute positioning for primary page layouts.
* Understand margin collapsing when debugging unexpected vertical spacing.
* Use `display: flow-root` when a new block formatting context is needed.
* Use Flexbox or Grid when normal flow does not provide the required arrangement.
* Remember that floats and positioned elements interact with normal flow differently.

# 🗁 Key Takeaways

* Normal flow is the browser's default layout algorithm for ordinary document content.
* Block-level elements generally stack vertically.
* Inline-level content flows within line boxes.
* The box model determines the space occupied by elements.
* Vertical margins can collapse under specific conditions.
* Floated elements affect surrounding inline content.
* Absolute and fixed positioning remove elements from normal flow.
* Flexbox and Grid establish alternative layout systems.
* Understanding normal flow makes CSS layout behavior easier to predict and debug.
