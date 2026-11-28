# Render Tree

The Render Tree is an internal browser representation used to determine how visible document content should be displayed on the screen.

After processing HTML and CSS, the browser calculates styles and constructs the rendering information needed for layout and painting.

The Render Tree is primarily concerned with the visual presentation of document elements.

Understanding the Render Tree helps developers understand:

* How DOM and CSSOM contribute to rendering.
* How browsers determine which elements are visually rendered.
* Why some elements do not appear on the screen.
* How computed styles affect rendering.
* How layout and painting use rendering information.
* How DOM and CSS changes affect performance.

# 🗁 What Is the Render Tree?

The Render Tree represents the visual structure of a webpage.

It contains rendering information for content that participates in visual rendering.

Unlike the DOM, which represents the document structure, the Render Tree focuses on how content should be displayed.

Consider this HTML:

```html
<body>
  <h1>Hello World</h1>
  <p>Welcome to my website.</p>
</body>
```

CSS:

```css
h1 {
  color: blue;
}

p {
  font-size: 18px;
}
```

The browser uses the DOM and CSSOM to calculate the styles applied to the elements.

Conceptually, the rendering structure contains information about:

* The heading and its visual style.
* The paragraph and its visual style.
* Their relationships in the rendered document.
* The visual properties needed for layout and painting.

The exact internal representation differs between browser engines.

# 🗁 DOM, CSSOM, and Render Tree Relationship

The DOM and CSSOM provide the information needed to determine the visual presentation of a document.

A simplified relationship:

```text
             HTML
              │
              ▼
         HTML Parser
              │
              ▼
             DOM


              CSS
               │
               ▼
          CSS Parser
               │
               ▼
             CSSOM


       DOM + CSSOM
             │
             ▼
      Style Calculation
             │
             ▼
         Render Tree
             │
             ▼
           Layout
             │
             ▼
            Paint
             │
             ▼
         Compositing
             │
             ▼
        Display Output
```

The browser uses DOM structure and CSS styling information to determine what needs to be rendered.

The resulting rendering information is used by subsequent layout and painting stages.

# 🗁 DOM vs Render Tree

The DOM and Render Tree have different responsibilities.

| Feature | DOM | Render Tree |
| --- | --- | --- |
| Purpose | Represents document structure | Represents visual rendering information |
| Source | HTML parsing and DOM operations | Browser rendering calculations |
| Includes | Document nodes and elements | Content participating in rendering |
| Hidden Elements | Includes hidden elements | Generally excludes elements with `display: none` |
| Text Nodes | Represents text nodes | Includes visual text information |
| JavaScript Access | Directly accessible | No standard direct DOM API |
| Main Usage | Document manipulation | Layout and painting |

Example:

```html
<body>
  <h1>Visible Heading</h1>

  <p style="display: none;">
    Hidden Paragraph
  </p>
</body>
```

The DOM contains both the heading and paragraph.

However, the paragraph with `display: none` does not generate a normal rendered box and is excluded from the visual rendering structure.

# 🗁 How the Browser Builds the Render Tree

A simplified process includes:

* Parse HTML and construct the DOM.
* Parse CSS and construct the CSSOM.
* Calculate the styles applied to elements.
* Determine which elements generate rendered boxes.
* Build the necessary rendering structures.
* Continue with layout calculations.

Example HTML:

```html
<div class="container">
  <h1>Welcome</h1>
  <p>This is a paragraph.</p>
  <span class="hidden">Hidden Content</span>
</div>
```

CSS:

```css
.container {
  padding: 20px;
}

h1 {
  color: blue;
}

.hidden {
  display: none;
}
```

The browser calculates the styles and rendering requirements.

The visible container, heading, and paragraph participate in rendering.

The hidden `span` does not generate a normal rendered box.

# 🗁 Elements Excluded from Visual Rendering

Not every DOM element produces a rendered box.

The most common example is `display: none`.

Example:

```html
<div class="box">Visible</div>
<div class="hidden">Hidden</div>
```

```css
.hidden {
  display: none;
}
```

The second element remains in the DOM but does not participate in normal visual layout.

Other examples require more careful distinction.

| CSS or Element | DOM Presence | Visual Behavior |
| --- | --- | --- |
| `display: none` | Present | No generated box |
| `visibility: hidden` | Present | Box remains, content is invisible |
| `opacity: 0` | Present | Box remains, content is fully transparent |
| `display: contents` | Present | Element itself does not generate a principal box; descendants can still render |
| `position: absolute` | Present | Generates a box outside normal flow |
| `script` | Present | Normally does not generate a visual box |

The Render Tree is concerned with visual rendering, so the presence of a DOM node does not guarantee that it creates a visible box.

# 🗁 display: none vs visibility: hidden

These properties behave differently.

**display: none**

```css
.hidden {
  display: none;
}
```

* Element remains in the DOM.
* No principal box is generated.
* It does not occupy normal layout space.
* Its descendants are not rendered as normal descendants.

**visibility: hidden**

```css
.hidden {
  visibility: hidden;
}
```

* Element remains in the DOM.
* Its box remains in layout.
* It occupies space.
* Its content is not visible.
* Descendants can explicitly override visibility in applicable cases.

Example:

```html
<div class="visible">First</div>
<div class="hidden">Second</div>
<div class="visible">Third</div>
```

```css
.hidden {
  visibility: hidden;
}
```

The second element occupies space even though it is invisible.

# 🗁 Render Tree and Text Nodes

Text content also participates in visual rendering.

Example:

```html
<div>
  Hello
  <strong>World</strong>
</div>
```

The DOM contains:

* A `div` element.
* A text node containing `Hello`.
* A `strong` element.
* A text node containing `World`.

The browser uses this information to create the necessary text and inline rendering structures.

Text rendering also depends on:

* Font family.
* Font size.
* Font weight.
* Line height.
* Text direction.
* White-space handling.
* Available layout width.

The browser uses these properties during layout and painting.

# 🗁 Render Tree and CSS Computed Values

The Render Tree uses the results of style calculation.

Example:

```css
.card {
  width: 300px;
  padding: 20px;
  background-color: lightgray;
}
```

HTML:

```html
<div class="card">Product Card</div>
```

The browser calculates the applicable styles, including inherited and resolved values.

JavaScript can inspect computed styles:

```javascript
const card = document.querySelector(".card");

const styles = getComputedStyle(card);

console.log(styles.width);
console.log(styles.padding);
console.log(styles.backgroundColor);
```

These computed values help explain the appearance of the rendered element.

However, `getComputedStyle()` exposes computed CSS values, not the browser's internal Render Tree.

# 🗁 Render Tree and Layout

Once the browser has the necessary rendering information, it calculates element geometry.

Layout determines:

* Width and height.
* Position.
* Margin and padding.
* Text line wrapping.
* Box relationships.
* Normal-flow placement.
* Positioned element geometry.

Example:

```css
.container {
  width: 800px;
}

.card {
  width: 50%;
  padding: 20px;
}
```

The browser calculates the card's actual dimensions based on its containing block and applicable box-sizing rules.

Layout is often called reflow.

Changes to an element's dimensions or positioning can cause layout recalculation.

# 🗁 Render Tree and Painting

After layout, the browser determines how visual content should be painted.

Painting can include:

* Text.
* Backgrounds.
* Borders.
* Shadows.
* Images.
* Gradients.
* Outlines.

Example:

```css
.card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgb(0 0 0 / 10%);
}
```

The browser uses the calculated styles and geometry to produce drawing instructions.

The paint process prepares the visual content for subsequent rendering and compositing.

# 🗁 Render Tree Updates

The rendering structure can change when DOM or CSS changes.

Example:

```javascript
const element = document.querySelector(".box");

element.style.display = "none";
```

The element remains in the DOM, but it no longer generates its normal rendered box.

Another example:

```javascript
element.style.display = "block";
```

The element can participate in visual rendering again.

Changing styles can require different amounts of rendering work depending on the affected property.

| Change | Possible Rendering Work |
| --- | --- |
| Change `display` | Style recalculation, layout, and paint |
| Change `width` | Style recalculation, layout, and paint |
| Change `color` | Style recalculation and paint |
| Change `background-color` | Style recalculation and paint |
| Change `transform` | Style recalculation and potentially compositing |
| Remove an element | Style recalculation, layout, and paint as needed |

The browser optimizes these updates and does not necessarily rebuild every rendering structure for every change.

# 🗁 Browser Implementation Differences

The Render Tree is a useful conceptual model for understanding browser rendering.

However, modern browser engines do not necessarily implement one explicit, universal Render Tree data structure.

Different engines use different internal architectures.

Examples include:

* Chromium uses Blink.
* Firefox uses Gecko.
* Safari uses WebKit.

Their internal structures and rendering algorithms differ.

For this reason, the Render Tree should be understood as a conceptual representation of the information required for visual rendering rather than a standardized browser object.

# 🗁 Debugging Rendering Issues

Browser Developer Tools can help investigate problems related to rendering.

Useful techniques include:

* Inspect elements in the Elements panel.
* Check computed CSS values.
* Inspect layout dimensions.
* Toggle `display` and `visibility`.
* Examine element positioning.
* Record rendering activity in the Performance panel.
* Inspect style recalculation and layout events.
* Use paint flashing when supported by browser Developer Tools.

Example debugging:

```javascript
const element = document.querySelector(".box");

console.log({
  display: getComputedStyle(element).display,
  visibility: getComputedStyle(element).visibility,
  opacity: getComputedStyle(element).opacity,
  width: element.getBoundingClientRect().width,
  height: element.getBoundingClientRect().height
});
```

This helps identify whether an element is hidden, transparent, or has unexpected dimensions.

# 🗁 Best Practices

* Understand that DOM structure and visual rendering are different concepts.
* Remember that `display: none` prevents an element from generating a normal rendered box.
* Use `visibility: hidden` when layout space should remain reserved.
* Use computed styles to investigate unexpected visual behavior.
* Avoid unnecessary DOM and CSS changes.
* Use browser performance tools to investigate rendering bottlenecks.
* Do not assume every DOM node creates a visual box.
* Remember that browser engines can implement rendering internally in different ways.

# 🗁 Key Takeaways

* The Render Tree is a conceptual representation of visual rendering information.
* DOM represents document structure.
* CSSOM represents stylesheet information.
* Style calculation determines the styles applied to elements.
* Elements with `display: none` do not generate normal rendered boxes.
* Elements with `visibility: hidden` retain their layout space.
* Layout calculates element geometry.
* Painting produces drawing instructions.
* Different browser engines use different internal rendering architectures.
* Understanding the Render Tree helps developers diagnose visual and performance issues.
