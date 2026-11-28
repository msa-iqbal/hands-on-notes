# CSS Overflow

In CSS, `overflow` controls what happens when an element's content exceeds the available space inside its content box.

Overflow commonly occurs when:

* Text is longer than the available width.
* An image is larger than its container.
* A fixed-height container contains too much content.
* Child elements extend beyond their parent's boundaries.

The `overflow` property determines whether excess content remains visible, gets clipped, or becomes scrollable.

# 🗁 The Overflow Property

The `overflow` property accepts several values:

```css
.container {
  overflow: visible;
}
```

| Value | Description |
| --- | --- |
| `visible` | Content extends outside the element. |
| `hidden` | Excess content is clipped without scrollbars. |
| `scroll` | Scrollbars are provided, even when content fits. |
| `auto` | Scrollbars appear when necessary. |
| `clip` | Content is clipped without scrolling. |

# 🗁 Overflow Visible

`visible` is the default value.

Content can extend beyond the element's boundaries without being clipped.

```css
.container {
  width: 200px;
  height: 100px;
  overflow: visible;
  border: 2px solid black;
}
```

This is useful when content must extend outside its container, such as dropdown menus, tooltips, and decorative elements.

# 🗁 Overflow Hidden

`hidden` clips content that exceeds the element's boundaries.

```css
.container {
  width: 200px;
  height: 100px;
  overflow: hidden;
  border: 2px solid black;
}
```

The excess content is not visible, and the browser does not display scrollbars.

The content can still be scrolled programmatically, for example through JavaScript.

Common use cases:

* Cropping images.
* Hiding overflowing decorative elements.
* Creating clipped content regions.
* Containing certain visual effects.

# 🗁 Overflow Scroll

`scroll` provides scrolling for overflowing content.

```css
.container {
  width: 200px;
  height: 100px;
  overflow: scroll;
  border: 2px solid black;
}
```

Scrollbars are provided even when the content does not overflow, although their visual appearance depends on the operating system and browser.

This can be useful when a component should consistently expose a scrollable area.

# 🗁 Overflow Auto

`auto` allows the browser to determine whether scrolling is necessary.

```css
.container {
  width: 200px;
  height: 100px;
  overflow: auto;
  border: 2px solid black;
}
```

* If content fits, no scrolling is necessary.
* If content overflows, the browser provides scrolling.

`auto` is commonly used for scrollable panels, tables, code blocks, and content containers.

# 🗁 Overflow Clip

`clip` clips content at the element's overflow clip edge.

```css
.container {
  overflow: clip;
}
```

Unlike `hidden`, `clip` does not create a scroll container and does not support programmatic scrolling.

It is useful when content must be strictly clipped without introducing scrolling behavior.

# 🗁 Controlling Horizontal and Vertical Overflow

CSS provides two separate properties:

* `overflow-x`: Controls horizontal overflow.
* `overflow-y`: Controls vertical overflow.

```css
.container {
  width: 300px;
  height: 200px;

  overflow-x: auto;
  overflow-y: hidden;
}
```

This configuration allows horizontal scrolling while clipping vertical overflow.

You can also use the shorthand property:

```css
.container {
  overflow: auto;
}
```

Specify separate values for each axis:

```css
.container {
  overflow: hidden auto;
}
```

The first value controls horizontal overflow, and the second controls vertical overflow.

# 🗁 Text Overflow

The `text-overflow` property controls how text is visually represented when it overflows an inline direction boundary in a block container.

Common values:

* `clip`: Cuts off overflowing text.
* `ellipsis`: Displays an ellipsis (`...`) to indicate hidden text.

Example:

```css
.text {
  width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

The three properties work together:

* `white-space: nowrap` prevents text from wrapping.
* `overflow: hidden` clips overflowing content.
* `text-overflow: ellipsis` displays an ellipsis at the clipping boundary.

# 🗁 Multi-Line Text Truncation

For truncating text after multiple lines, use the line-clamping technique.

```css
.description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

This limits the visible text to three lines.

The `line-clamp` property is also available as a modern CSS property:

```css
.description {
  line-clamp: 3;
}
```

For consistent browser behavior, the widely supported `-webkit-line-clamp` combination remains commonly used.

# 🗁 Image Overflow

Images can exceed their parent container when their dimensions are not constrained.

```html
<div class="image-container">
  <img src="image.jpg" alt="Example image">
</div>
```

```css
.image-container {
  width: 300px;
  height: 200px;
  overflow: hidden;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

The parent clips excess content, while `object-fit: cover` scales and crops the image to fill the available area.

# 🗁 Common Layout Problems

**Horizontal page scrolling**

Unexpected horizontal scrolling can occur when an element is wider than the viewport.

Common causes:

* Fixed widths.
* Large images.
* Long unbreakable text.
* Grid or flex items with minimum-content sizing.
* Positioned elements extending outside the viewport.

Useful debugging CSS:

```css
img {
  max-width: 100%;
}

pre {
  max-width: 100%;
  overflow-x: auto;
}

body {
  overflow-x: hidden;
}
```

Avoid applying `overflow-x: hidden` to the entire page as a first solution. Identify and fix the element causing the overflow whenever possible.

**Flexbox and Grid overflow**

Flex and grid items can sometimes refuse to shrink below their minimum content size.

A common solution is:

```css
.flex-item {
  min-width: 0;
}

.grid-item {
  min-width: 0;
}
```

For vertical layouts, `min-height: 0` may also be necessary.

# 🗁 Overflow and Scroll Containers

An element becomes a scroll container when its overflow behavior establishes a scrolling mechanism.

Values such as `auto`, `scroll`, and `hidden` can establish scroll-container behavior.

For example:

```css
.sidebar {
  height: 100vh;
  overflow-y: auto;
}
```

This allows the sidebar to scroll independently when its content exceeds the available viewport height.

Be aware that scroll containers can affect:

* Sticky positioning.
* Scroll chaining.
* Scroll snapping.
* Scrollbar appearance.
* Programmatic scrolling.

# 🗁 Practical Example

Create a scrollable content panel:

```html
<div class="content-panel">
  <h2>Article Content</h2>

  <p>
    This is an example of a scrollable content panel.
    Add more content to observe the scrolling behavior.
  </p>

  <p>
    Additional content can extend beyond the available
    height of the container.
  </p>

  <p>
    The browser provides a scrollbar when the content
    exceeds the container's dimensions.
  </p>
</div>
```

```css
.content-panel {
  width: 350px;
  height: 200px;
  padding: 16px;
  border: 1px solid #ccc;
  overflow-y: auto;
  overflow-x: hidden;
  box-sizing: border-box;
}
```

# 🗁 Best Practices

* Use `overflow: auto` when scrolling should happen only when necessary.
* Use `overflow: hidden` when content should be clipped but may still need programmatic scrolling.
* Use `overflow: clip` when scrolling must not be possible.
* Use `overflow-x` and `overflow-y` to control each axis independently.
* Use `text-overflow: ellipsis` for single-line text truncation.
* Use line clamping for multi-line text truncation.
* Constrain images with `max-width: 100%` when appropriate.
* Investigate the source of unexpected page overflow instead of automatically hiding it.
* Test scroll behavior on touch devices and different browsers.

# 🗁 Key Takeaways

* Overflow controls content that exceeds an element's available space.
* `visible` allows content to extend outside the container.
* `hidden` clips excess content but can still allow programmatic scrolling.
* `scroll` provides scrolling regardless of whether overflow exists.
* `auto` provides scrolling when necessary.
* `clip` clips content without creating a scroll container.
* `overflow-x` and `overflow-y` control horizontal and vertical overflow.
* `text-overflow` handles visual text truncation.
* Understanding overflow is essential for building reliable layouts and scrollable interfaces.
