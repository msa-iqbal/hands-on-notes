# Paint

Painting is a stage of the browser rendering pipeline that converts the visual representation of webpage elements into drawing instructions.

After style calculation and layout, the browser determines how visual content should be drawn.

Painting handles visual properties such as:

* Text.
* Background colors.
* Borders.
* Shadows.
* Images.
* Gradients.
* Outlines.
* Decorations.
* Other visual effects.

Understanding browser painting helps developers diagnose rendering performance issues, optimize animations, and build smoother web applications.

# 🗁 What Is Browser Painting?

Browser painting is the process of generating drawing operations for the visual content of a webpage.

Consider this HTML:

```html
<div class="card">
  <h2>Product</h2>
  <p>Product description</p>
</div>
```

CSS:

```css
.card {
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}

h2 {
  color: blue;
}
```

The browser calculates the element geometry during layout.

During painting, it generates drawing instructions for the card's background, border, text, and shadow.

These instructions are then processed by the browser's rendering and rasterization systems.

# 🗁 Painting in the Rendering Pipeline

Painting is part of the browser rendering pipeline.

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

The stages have different responsibilities:

| Stage | Responsibility |
| --- | --- |
| Style Calculation | Determines computed CSS values |
| Layout | Calculates element geometry |
| Paint | Generates drawing instructions |
| Rasterization | Converts drawing instructions into pixels |
| Compositing | Combines layers into the final frame |

Painting and rasterization are related but different operations.

# 🗁 What Happens During Painting?

During painting, the browser determines the visual operations required to display content.

Examples include:

* Filling an element's background.
* Drawing borders.
* Rendering text.
* Drawing images.
* Applying shadows.
* Drawing outlines.
* Rendering gradients.
* Applying visual effects.

Example:

```css
.card {
  background: linear-gradient(
    135deg,
    #ffffff,
    #eeeeee
  );

  border: 1px solid #cccccc;
  border-radius: 12px;

  box-shadow: 0 5px 15px rgb(0 0 0 / 15%);
}
```

The browser generates the necessary drawing operations for these properties.

The exact painting implementation depends on the browser engine.

# 🗁 Paint Order

The browser must determine the order in which visual content is painted.

CSS painting order is influenced by stacking contexts, positioned elements, stacking levels, and other painting rules.

Consider:

```html
<div class="container">
  <div class="box box-one">One</div>
  <div class="box box-two">Two</div>
</div>
```

```css
.container {
  position: relative;
}

.box {
  position: absolute;
  width: 150px;
  height: 150px;
}

.box-one {
  background: blue;
  left: 20px;
  top: 20px;
}

.box-two {
  background: red;
  left: 80px;
  top: 80px;
}
```

The boxes overlap.

Their visual order depends on CSS painting and stacking rules.

Understanding stacking contexts is important when debugging overlapping elements.

# 🗁 Paint Invalidation

Paint invalidation occurs when a visual change makes previously generated painting information outdated.

The browser identifies the affected content and schedules the necessary repainting work.

Example:

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "red";
```

Changing the background color generally requires repainting the affected visual area.

Other examples include:

```javascript
box.style.color = "blue";

box.style.borderColor = "green";

box.style.boxShadow = "0 5px 10px gray";
```

The browser attempts to limit painting work to the affected areas when possible.

A repaint does not necessarily mean that the entire page must be painted again.

# 🗁 Properties That Commonly Trigger Painting

Some CSS properties primarily affect visual appearance without changing layout geometry.

Examples include:

| Property | Typical Rendering Effect |
| --- | --- |
| `color` | Paint |
| `background-color` | Paint |
| `background-image` | Paint |
| `border-color` | Paint |
| `box-shadow` | Paint |
| `text-decoration-color` | Paint |
| `outline-color` | Paint |
| `visibility` | Can affect painting and visibility |

These are common patterns, not universal guarantees. Browser implementations and surrounding styles can influence the actual work required.

# 🗁 Repaint vs Reflow

Repaint and reflow describe different rendering operations.

**Reflow (Layout)**

Reflow occurs when the browser recalculates element geometry.

Example:

```javascript
const box = document.querySelector(".box");

box.style.width = "500px";
```

Changing width can affect the element's geometry and surrounding layout.

**Repaint**

Repaint occurs when visual appearance changes without requiring layout recalculation.

Example:

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "red";
```

Changing the background color generally requires repainting but not layout recalculation.

| Operation | Reflow | Repaint |
| --- | --- | --- |
| Change width | Usually | Usually afterward |
| Change height | Usually | Usually afterward |
| Change margin | Usually | Usually afterward |
| Change padding | Usually | Usually afterward |
| Change background color | No | Usually |
| Change text color | No | Usually |
| Change box shadow | Usually not | Usually |
| Change transform | Usually not | May be avoided through compositing |

# 🗁 Rasterization

Rasterization converts drawing instructions into pixels.

Painting determines what needs to be drawn, while rasterization produces the pixel-based representation.

Modern browsers may divide rendering work into layers and tiles.

A simplified process:

```text
Paint Instructions
       │
       ▼
  Rasterization
       │
       ▼
 Pixel Representation
       │
       ▼
   Compositing
```

Rasterization can involve CPU-based or GPU-accelerated operations depending on the browser and rendering implementation.

# 🗁 Paint Layers

Browsers may organize painting and rendering work into layers.

Layers help browsers manage content that can be rendered or updated independently.

Examples of content that may receive separate layers include:

* Certain animated elements.
* Some transformed elements.
* Certain fixed-position elements.
* Video content.
* Elements with specific compositing requirements.

However, not every HTML element automatically receives its own compositing layer.

Layer creation depends on browser heuristics and rendering requirements.

# 🗁 Paint and CSS Animations

CSS animations can trigger different rendering operations depending on the properties being animated.

Example:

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

Animating `transform` can often be handled through compositing without repeating layout and paint for every frame.

Compare this with:

```css
@keyframes resize {
  to {
    width: 300px;
  }
}
```

Animating width usually requires repeated layout calculations and painting.

For suitable animations, prefer `transform` and `opacity`.

These properties can often be optimized by the browser, although actual performance depends on the animation and rendering conditions.

# 🗁 will-change Property

The `will-change` CSS property allows developers to indicate that an element is expected to change.

Example:

```css
.animated-box {
  will-change: transform;
}
```

This hint can help browsers prepare optimizations for upcoming changes.

However, excessive use can consume additional memory and create unnecessary compositing layers.

Use it selectively and remove it when the optimization is no longer needed.

Example:

```javascript
const box = document.querySelector(".box");

box.addEventListener("mouseenter", () => {
  box.style.willChange = "transform";
});

box.addEventListener("animationend", () => {
  box.style.willChange = "auto";
});
```

# 🗁 Paint Flashing

Paint flashing is a browser Developer Tools feature that visually highlights areas being repainted.

It is useful for identifying unnecessary painting activity.

In Chromium-based browsers:

* Open Developer Tools.
* Open the More Tools menu.
* Select Rendering.
* Enable Paint flashing.
* Interact with the webpage.
* Observe highlighted areas.

Paint flashing can help identify:

* Large repaint regions.
* Repeated repainting.
* Unexpected painting during animations.
* Visual changes affecting more content than expected.

# 🗁 Debugging Painting Performance

Browser Developer Tools can help investigate expensive painting operations.

A practical workflow:

* Open the webpage.
* Open Developer Tools.
* Select the Performance panel.
* Start recording.
* Perform the interaction that causes slow rendering.
* Stop recording.
* Inspect the Main thread.
* Look for Paint and Raster activity.
* Check whether large regions are repeatedly repainted.
* Identify expensive visual effects.
* Optimize the affected CSS or rendering logic.
* Record again and compare the results.

Useful areas to investigate include:

* Large shadows and blur effects.
* Complex gradients.
* Large painted surfaces.
* Repeated visual updates.
* Expensive filters.
* Excessive DOM complexity.

# 🗁 Paint Performance Optimization

Painting performance can affect smooth scrolling, animations, and interactions.

Useful optimization techniques include:

* Avoid unnecessary visual changes.
* Reduce expensive visual effects where appropriate.
* Avoid repeatedly updating large painted regions.
* Prefer `transform` and `opacity` for suitable animations.
* Use `will-change` selectively.
* Avoid unnecessary CSS filters and large blur effects.
* Keep DOM complexity manageable.
* Use browser performance profiling tools.
* Test on devices with limited graphics resources.

# 🗁 Best Practices

* Understand the difference between layout, painting, and rasterization.
* Avoid unnecessary repainting.
* Use `transform` and `opacity` for suitable animations.
* Avoid excessive use of `will-change`.
* Investigate large repaint regions with Paint flashing.
* Optimize expensive visual effects.
* Use the Performance panel to identify rendering bottlenecks.
* Test animations on lower-powered devices.

# 🗁 Key Takeaways

* Painting generates drawing instructions for webpage content.
* Layout determines geometry before painting.
* Painting handles text, backgrounds, borders, shadows, and other visual effects.
* Rasterization converts drawing instructions into pixels.
* Paint invalidation identifies outdated visual content.
* Repainting does not necessarily require layout recalculation.
* Browsers may organize rendering work into layers and tiles.
* `transform` and `opacity` can often support efficient animations.
* Paint flashing helps identify repainting activity.
* Efficient painting contributes to smooth and responsive interfaces.
