# Compositing

Compositing is a stage of the browser rendering pipeline that combines different rendered layers into a final visual frame displayed on the screen.

Modern browsers use compositing to manage visual content efficiently, particularly during animations, scrolling, and other dynamic interactions.

Compositing helps browsers update certain visual changes without repeating expensive layout and painting operations.

Understanding compositing is important for:

* Optimizing CSS animations.
* Understanding GPU acceleration.
* Improving rendering performance.
* Debugging visual glitches.
* Understanding browser layers.
* Reducing unnecessary layout and paint operations.

# 🗁 What Is Browser Compositing?

Compositing is the process of combining multiple visual layers into a single image.

A webpage may contain different elements that the browser renders independently.

The browser combines their rendered output according to properties such as:

* Position.
* Stacking order.
* Transform.
* Opacity.
* Clipping.
* Other visual effects.

Example:

```html
<div class="container">
  <div class="background">Background</div>
  <div class="modal">Modal Content</div>
</div>
```

```css
.container {
  position: relative;
}

.background {
  background: lightblue;
  padding: 40px;
}

.modal {
  position: absolute;
  top: 20px;
  left: 20px;
  padding: 20px;
  background: white;
  box-shadow: 0 5px 20px rgb(0 0 0 / 20%);
}
```

The browser determines how these elements overlap and combines their visual output into the final frame.

# 🗁 Compositing in the Rendering Pipeline

Compositing is part of the browser rendering pipeline.

A simplified sequence:

```text
HTML
 │
 ▼
DOM Construction
 │
 ▼
CSSOM Construction
 │
 ▼
Style Calculation
 │
 ▼
Layout
 │
 ▼
Paint
 │
 ▼
Rasterization
 │
 ▼
Compositing
 │
 ▼
Display
```

Each stage has a different responsibility.

| Stage | Responsibility |
| --- | --- |
| Style Calculation | Determines computed CSS values |
| Layout | Calculates element geometry |
| Paint | Generates drawing instructions |
| Rasterization | Converts drawing instructions into pixels |
| Compositing | Combines rendered layers |
| Display | Presents the resulting frame |

This is a simplified model. Modern browser engines can overlap and optimize these operations.

# 🗁 What Is a Compositing Layer?

A compositing layer is a browser-managed rendering surface that can be composited independently from other content.

Browsers may use separate layers when independent updates or visual effects make this beneficial.

For example:

```css
.box {
  transform: translateX(100px);
}
```

The browser may promote the element to a separate compositing layer.

This can allow the browser to update its position through compositing without repainting its contents.

However, applying `transform` does not guarantee layer creation. Layer promotion depends on browser implementation and rendering conditions.

# 🗁 Why Browsers Use Compositing Layers

Compositing layers help browsers manage rendering work efficiently.

Potential benefits include:

* Updating animated elements independently.
* Reducing repeated painting.
* Supporting smooth scrolling.
* Handling opacity changes efficiently.
* Applying transformations without repeating layout.
* Separating content that needs independent rendering.

Consider a moving element:

```css
.box {
  width: 100px;
  height: 100px;
  background: blue;

  animation: move 2s infinite alternate;
}

@keyframes move {
  to {
    transform: translateX(200px);
  }
}
```

If the animation is composited efficiently, the browser may reuse the already rasterized content and update its position during compositing.

# 🗁 GPU Compositing

Modern browsers can use GPU resources to accelerate compositing operations.

The GPU is particularly useful for combining visual surfaces and performing certain graphics transformations.

A simplified process:

```text
DOM and CSS
    │
    ▼
Layout and Paint
    │
    ▼
Rasterization
    │
    ▼
Rendered Layers
    │
    ▼
GPU Compositing
    │
    ▼
Final Frame
```

GPU acceleration can improve performance for suitable workloads.

However:

* Not every rendering operation uses the GPU.
* Not every element receives a separate layer.
* Some painting and rasterization work may involve the CPU.
* GPU usage does not automatically make every animation faster.

The browser decides how to distribute rendering work.

# 🗁 Transform and Compositing

The CSS `transform` property changes the visual transformation of an element.

Common transformations include:

* Translation.
* Rotation.
* Scaling.
* Skewing.

Example:

```css
.box {
  transform: translateX(100px);
}
```

Transforms generally do not change the element's normal-flow layout geometry.

For suitable animations, browsers can apply transforms during compositing.

Example:

```css
.box {
  transition: transform 300ms ease;
}

.box:hover {
  transform: translateY(-10px);
}
```

This is often more efficient than animating properties that repeatedly trigger layout.

# 🗁 Opacity and Compositing

Opacity controls the transparency of an element.

Example:

```css
.modal {
  opacity: 0;
  transition: opacity 300ms ease;
}

.modal.visible {
  opacity: 1;
}
```

Opacity animations can often be handled through compositing without repainting the element's contents on every frame.

However, the browser may need additional work when opacity interacts with complex content, blending, filters, or other effects.

Also, `opacity: 0` does not remove an element from layout or the DOM.

# 🗁 CSS Properties and Rendering Performance

Different CSS properties can require different rendering work.

| CSS Property | Typical Rendering Work |
| --- | --- |
| `width` | Layout and paint |
| `height` | Layout and paint |
| `margin` | Layout and paint |
| `padding` | Layout and paint |
| `background-color` | Paint |
| `box-shadow` | Paint |
| `transform` | Often compositing |
| `opacity` | Often compositing |

These are common patterns rather than absolute guarantees.

The actual rendering behavior depends on browser implementation, layer promotion, property combinations, and surrounding content.

# 🗁 Stacking Context vs Compositing Layer

Stacking contexts and compositing layers are related concepts, but they are not the same.

**Stacking Context**

A stacking context is a CSS concept that defines an independent stacking order for descendant elements.

It determines how elements are layered visually.

Example:

```css
.container {
  position: relative;
  z-index: 1;
}

.child {
  position: absolute;
  z-index: 999;
}
```

A child cannot escape its ancestor's stacking context simply by having a very large `z-index`.

**Compositing Layer**

A compositing layer is an internal browser rendering structure used to manage independently composited content.

A stacking context does not necessarily create a separate compositing layer.

Likewise, a compositing layer does not necessarily correspond to exactly one stacking context.

# 🗁 will-change and Layer Promotion

The `will-change` property provides the browser with a hint that an element is expected to change.

Example:

```css
.animated-element {
  will-change: transform;
}
```

This may allow the browser to prepare optimizations for an upcoming transformation.

However, `will-change` does not guarantee that the browser will create a compositing layer.

Using it excessively can increase memory consumption and rendering complexity.

A better approach is to apply it only when necessary.

```javascript
const element = document.querySelector(".animated-element");

element.addEventListener("mouseenter", () => {
  element.style.willChange = "transform";
});

element.addEventListener("animationend", () => {
  element.style.willChange = "auto";
});
```

# 🗁 Compositing and Scrolling

Modern browsers can use compositing to support smooth scrolling.

Some content may be managed independently from the main document rendering work.

This can allow scrolling to continue smoothly while the main JavaScript thread is busy, depending on the browser, scrolling mode, and event handlers.

However, certain interactions can interfere with scrolling performance.

Examples include:

* Expensive scroll event handlers.
* Synchronous JavaScript execution.
* Complex visual effects.
* Excessive layer creation.
* Large rasterization workloads.

Use passive event listeners when the handler does not need to cancel scrolling.

```javascript
window.addEventListener(
  "scroll",
  () => {
    console.log(window.scrollY);
  },
  { passive: true }
);
```

# 🗁 Compositing and CSS Animations

CSS animations that modify `transform` and `opacity` are often suitable for compositor-driven animation.

Example:

```css
.card {
  opacity: 1;
  transform: translateY(0);

  transition:
    transform 300ms ease,
    opacity 300ms ease;
}

.card:hover {
  opacity: 0.8;
  transform: translateY(-8px);
}
```

These properties can often be animated without repeating layout and paint for every frame.

Compare with:

```css
.card {
  transition: width 300ms ease;
}

.card:hover {
  width: 400px;
}
```

Animating width usually requires layout recalculation and painting as the element changes size.

For smooth animations, prefer compositing-friendly properties when they produce the required visual result.

# 🗁 Compositing and Memory Usage

Compositing layers consume memory because browsers must manage their rendered content.

Creating too many large layers can increase:

* Graphics memory usage.
* Rasterization workload.
* Layer management overhead.
* Texture memory consumption.
* Overall rendering complexity.

For example:

```css
* {
  will-change: transform;
}
```

This is generally a poor optimization strategy because it hints that every element may change independently.

Apply compositing-related optimizations selectively.

# 🗁 Debugging Compositing Issues

Browser Developer Tools can help inspect compositing behavior.

In Chromium-based browsers:

* Open Developer Tools.
* Open the More Tools menu.
* Select Layers when available.
* Inspect layer boundaries and properties.
* Open the Rendering panel.
* Enable Paint flashing.
* Enable layer-related visualization options when available.
* Use the Performance panel to inspect rendering activity.

Useful debugging targets include:

* Unexpected layer creation.
* Excessive memory usage.
* Animation stuttering.
* Large rasterization workloads.
* Unexpected repainting.
* Incorrect stacking behavior.

The available tools and visualization options vary between browsers and versions.

# 🗁 Compositing Performance Optimization

Useful optimization practices include:

* Prefer `transform` for suitable movement animations.
* Prefer `opacity` for suitable fade animations.
* Avoid animating layout properties unnecessarily.
* Use `will-change` selectively.
* Avoid creating excessive compositing layers.
* Keep large visual surfaces manageable.
* Avoid unnecessary filters and expensive effects.
* Profile animations using browser Developer Tools.
* Test on devices with limited GPU resources.

# 🗁 Best Practices

* Understand the difference between painting, rasterization, and compositing.
* Use `transform` and `opacity` for suitable animations.
* Do not assume every transformed element gets its own layer.
* Do not confuse stacking contexts with compositing layers.
* Avoid excessive use of `will-change`.
* Monitor graphics memory usage.
* Use browser Developer Tools to inspect rendering layers.
* Optimize for actual performance rather than assuming GPU acceleration is always beneficial.

# 🗁 Key Takeaways

* Compositing combines rendered layers into a final visual frame.
* Browsers may manage some elements as independent compositing layers.
* GPU acceleration can improve suitable rendering operations.
* `transform` and `opacity` can often be updated efficiently through compositing.
* Stacking contexts and compositing layers are different concepts.
* `will-change` provides an optimization hint but does not guarantee layer promotion.
* Excessive layers can increase memory usage.
* Browser Developer Tools help investigate compositing and animation performance.
