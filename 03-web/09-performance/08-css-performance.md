# CSS Performance

CSS performance refers to how efficiently the browser processes stylesheets and applies styles to HTML elements.

CSS affects several stages of the browser rendering pipeline, including:

* Style calculation.
* Layout.
* Paint.
* Compositing.

Poorly optimized CSS can increase rendering work, cause unnecessary layout recalculations, delay visual updates, and reduce animation smoothness.

CSS performance optimization focuses on reducing unnecessary style calculations, minimizing expensive rendering operations, and keeping visual updates efficient.

# 🗁 How CSS Affects Browser Rendering

When a browser loads a web page, it parses HTML and CSS to construct the DOM and CSSOM.

The browser combines these structures to determine how elements should appear.

A simplified rendering pipeline:

```text
HTML
  |
  v
DOM Construction

CSS
  |
  v
CSSOM Construction
  |
  v
Render Tree
  |
  v
Style Calculation
  |
  v
Layout
  |
  v
Paint
  |
  v
Compositing
  |
  v
Screen
```

CSS influences multiple rendering stages.

For example:

* Changing `width` can trigger layout.
* Changing `background-color` generally triggers paint.
* Changing `transform` can often be handled through compositing.
* Changing a class can cause style recalculation and potentially layout or paint.

Understanding these stages helps identify which CSS operations are expensive.

# 🗁 Understanding Style Calculation

Style calculation determines which CSS rules apply to each element.

The browser evaluates selectors, cascade rules, inheritance, and computed values to determine the final styles.

Example:

```css
body main section article h2 {
  color: #222;
  font-size: 24px;
}
```

Complex selectors are not automatically slow, and modern browsers optimize selector matching extensively.

However, unnecessarily broad or complicated styling systems can make stylesheets harder to maintain and may increase the amount of work required when styles change.

Optimization strategies:

* Avoid unnecessarily complex selectors.
* Prefer clear class-based styling.
* Keep CSS rules maintainable.
* Remove unused styles.
* Avoid excessive DOM-dependent styling patterns.
* Limit unnecessary style recalculations.

Example:

```css
.article-title {
  color: #222;
  font-size: 24px;
}
```

A simple class selector is generally easier to understand and maintain.

# 🗁 Avoid Excessive DOM Complexity

CSS styling operates on elements in the document.

A very large DOM tree can increase the amount of work required for style calculation, layout, and painting.

Example of deeply nested markup:

```html
<div class="wrapper">
  <div class="container">
    <div class="section">
      <div class="content">
        <div class="article">
          <h1>Article Title</h1>
        </div>
      </div>
    </div>
  </div>
</div>
```

Prefer simpler structures when additional wrappers are unnecessary:

```html
<main class="article">
  <h1>Article Title</h1>
</main>
```

Benefits:

* Easier CSS maintenance.
* Less unnecessary DOM complexity.
* Simpler layout relationships.
* Easier debugging.

Reducing DOM complexity does not guarantee a measurable speed improvement in every application, but avoiding unnecessary elements is generally beneficial.

# 🗁 Minimize Render-Blocking CSS

Stylesheets are generally render-blocking resources because the browser needs the relevant CSS before it can safely render styled content.

Example:

```html
<link rel="stylesheet" href="/css/styles.css" />
```

When a stylesheet is required for the current document, the browser typically waits for it before rendering content that depends on those styles.

Optimization strategies:

* Remove unused CSS.
* Reduce unnecessary stylesheet dependencies.
* Minimize CSS file size.
* Inline critical CSS selectively.
* Load non-critical styles when needed.
* Avoid excessive stylesheet imports.

# 🗁 Critical CSS

Critical CSS is the minimum CSS required to render the initially visible portion of a page.

It can be placed directly inside the HTML document.

Example:

```html
<head>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .hero {
      min-height: 400px;
      display: grid;
      place-items: center;
    }
  </style>

  <link rel="stylesheet" href="/css/styles.css" />
</head>
```

Benefits:

* Reduces the dependency on an external stylesheet for initial rendering.
* Can improve initial visual presentation.
* Helps prioritize above-the-fold styling.

However, excessive inline CSS increases HTML size and can make caching less effective.

Critical CSS should be generated or maintained carefully and should include only the styles necessary for initial rendering.

# 🗁 Load Non-Critical CSS Efficiently

Some styles are not required for the initial viewport.

For example, styles used by a large footer or a page section far below the fold may not be needed immediately.

A stylesheet can be loaded using an appropriate media condition:

```html
<link
  rel="stylesheet"
  href="/css/print.css"
  media="print"
/>
```

For genuinely non-critical styles, more advanced loading strategies can be used.

Example:

```html
<link
  rel="preload"
  href="/css/non-critical.css"
  as="style"
  onload="this.onload=null;this.rel='stylesheet'"
/>

<noscript>
  <link rel="stylesheet" href="/css/non-critical.css" />
</noscript>
```

This technique should be used carefully because it introduces additional loading complexity and may cause a flash of unstyled content if applied incorrectly.

# 🗁 Remove Unused CSS

Unused CSS increases stylesheet size and can introduce unnecessary maintenance overhead.

Example:

```css
.old-header {
  background: #222;
}

.old-sidebar {
  width: 300px;
}

.old-modal {
  display: none;
}
```

If these styles are no longer used, remove them.

Useful tools include:

* Chrome DevTools Coverage.
* PurgeCSS.
* Build-tool CSS analysis.
* Framework-specific CSS optimization tools.

Chrome DevTools Coverage helps identify CSS rules that were not used during a particular recording.

Important: A rule that appears unused during one page load may be needed on another route, after a user interaction, or under a different responsive breakpoint.

Do not remove styles solely because they were unused in one test.

# 🗁 Minify CSS

CSS minification removes unnecessary characters without changing the intended styling behavior.

Original:

```css
.card {
  background-color: #ffffff;
  padding: 20px;
  margin-bottom: 20px;
}
```

Minified:

```css
.card{background-color:#fff;padding:20px;margin-bottom:20px}
```

Minification can reduce transfer size.

Common tools:

* Lightning CSS.
* cssnano.
* PostCSS.
* Build-tool CSS minifiers.

Modern production build tools often perform CSS minification automatically.

# 🗁 Use Efficient CSS Properties

Different CSS properties can trigger different rendering operations.

Understanding these differences helps optimize animations and visual updates.

| Property | Typical Rendering Work |
| --- | --- |
| `width` | Layout and potentially paint |
| `height` | Layout and potentially paint |
| `margin` | Layout and potentially paint |
| `padding` | Layout and potentially paint |
| `top` | Layout for positioned elements |
| `left` | Layout for positioned elements |
| `background-color` | Paint |
| `box-shadow` | Paint |
| `border-radius` | Paint |
| `transform` | Often compositing when eligible |
| `opacity` | Often compositing when eligible |

These are typical behaviors, not absolute guarantees. Actual rendering work depends on the browser, element, property values, and rendering context.

# 🗁 Prefer Transform and Opacity for Animations

Animations that change layout-related properties can cause repeated layout calculations.

Less efficient:

```css
.box {
  position: relative;
  transition: left 300ms ease;
}

.box:hover {
  left: 100px;
}
```

Better:

```css
.box {
  transition: transform 300ms ease;
}

.box:hover {
  transform: translateX(100px);
}
```

For fading effects:

```css
.fade {
  transition: opacity 300ms ease;
}

.fade:hover {
  opacity: 0.5;
}
```

`transform` and `opacity` can often be handled by the compositor without triggering layout or paint on every frame.

However, compositor promotion is not guaranteed, and excessive layers can increase memory usage.

# 🗁 Use will-change Carefully

The `will-change` property hints that an element is likely to change in the future.

It can allow the browser to prepare optimizations for certain properties.

Example:

```css
.card {
  will-change: transform;
}
```

However, applying `will-change` to too many elements can consume additional memory and rendering resources.

Use it selectively, preferably only when an actual performance problem has been identified.

Avoid applying it globally:

```css
* {
  will-change: transform;
}
```

A better approach is to apply it temporarily when an interaction is about to happen:

```javascript
const card = document.querySelector(".card");

card.addEventListener("mouseenter", () => {
  card.style.willChange = "transform";
});

card.addEventListener("mouseleave", () => {
  card.style.willChange = "auto";
});
```

For many ordinary animations, the browser can optimize performance without an explicit `will-change` declaration.

# 🗁 Avoid Expensive Visual Effects

Some CSS effects can increase paint and compositing costs.

Examples include:

* Large blurred shadows.
* Heavy filters.
* Large blur regions.
* Complex gradients.
* Expensive backdrop filters.
* Multiple overlapping visual effects.

Example:

```css
.modal {
  backdrop-filter: blur(20px);
  box-shadow: 0 20px 80px rgba(0, 0, 0, 0.4);
}
```

Such effects can be expensive on lower-powered devices.

Optimization strategies:

* Reduce blur radius.
* Avoid unnecessary filters.
* Simplify shadows.
* Limit overlapping effects.
* Use simpler visual alternatives when appropriate.
* Profile before removing effects that are not actually problematic.

# 🗁 Avoid Layout Thrashing from CSS Changes

JavaScript and CSS can work together to cause repeated layout calculations.

For example:

```javascript
const element = document.querySelector(".box");

element.style.width = "200px";

const height = element.offsetHeight;

element.style.height = `${height + 50}px`;
```

Changing the width can invalidate layout.

Reading `offsetHeight` afterward may force the browser to calculate layout synchronously.

A better approach is to group DOM reads and writes:

```javascript
const element = document.querySelector(".box");

const height = element.offsetHeight;

element.style.width = "200px";
element.style.height = `${height + 50}px`;
```

This reduces unnecessary read-write alternation.

# 🗁 Use Containment Where Appropriate

CSS containment allows developers to limit how certain operations affect parts of the document.

The `contain` property can help isolate an element's layout, paint, or size behavior.

Example:

```css
.widget {
  contain: layout paint;
}
```

This can limit some layout and painting effects outside the contained element.

For independently laid-out components, containment can improve rendering efficiency.

However, containment changes layout and painting behavior, so it should be used only when the component structure supports it.

# 🗁 Use content-visibility for Offscreen Content

The `content-visibility` property allows the browser to skip rendering work for content that is not currently needed.

Example:

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px;
}
```

Benefits:

* Reduces initial rendering work for offscreen sections.
* Can improve performance on long pages.
* Allows the browser to defer some rendering work until content approaches the viewport.

`contain-intrinsic-size` provides an estimated size while content rendering is skipped.

This helps reduce layout changes when the browser later renders the content.

Use this technique carefully for content-heavy pages.

Avoid applying it indiscriminately to above-the-fold content or elements that must be immediately rendered and measured.

# 🗁 Optimize Responsive CSS

Responsive stylesheets can contain many media queries and layout rules.

Example:

```css
.container {
  width: 100%;
  padding: 20px;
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

Responsive CSS does not automatically create a performance problem.

However, avoid unnecessary duplication and overly complicated breakpoint logic.

Optimization strategies:

* Use reusable layout rules.
* Avoid duplicated declarations.
* Prefer modern layout systems such as Flexbox and Grid.
* Keep media queries maintainable.
* Avoid unnecessary DOM changes for responsive behavior.
* Test on realistic viewport sizes.

# 🗁 Optimize CSS Selectors

Browsers use selector matching to determine which rules apply to elements.

Simple selectors are generally easier to maintain.

Example:

```css
.button {
  background: blue;
}

.navigation .menu .item .button {
  background: green;
}
```

Prefer a direct component class when it provides the same intended behavior:

```css
.navigation-button {
  background: green;
}
```

Avoid treating every descendant selector as a performance problem. Modern browser engines are optimized for selector matching.

The main goals are maintainability, predictable styling, and reducing unnecessary complexity.

# 🗁 Reduce CSS Duplication

Repeated CSS declarations increase stylesheet size and make maintenance harder.

Less maintainable:

```css
.card-one {
  padding: 20px;
  border-radius: 8px;
}

.card-two {
  padding: 20px;
  border-radius: 8px;
}

.card-three {
  padding: 20px;
  border-radius: 8px;
}
```

Better:

```css
.card {
  padding: 20px;
  border-radius: 8px;
}
```

HTML:

```html
<div class="card">First card</div>
<div class="card">Second card</div>
<div class="card">Third card</div>
```

Reusable CSS reduces duplication and simplifies optimization.

# 🗁 Use CSS Variables Carefully

CSS custom properties help maintain consistent values across an application.

Example:

```css
:root {
  --primary-color: #2563eb;
  --spacing: 16px;
  --border-radius: 8px;
}

.button {
  background: var(--primary-color);
  padding: var(--spacing);
  border-radius: var(--border-radius);
}
```

CSS variables improve maintainability and theming.

However, frequently changing inherited custom properties on high-level elements can cause style recalculation for many descendants.

For frequently updated values, consider placing the custom property closer to the elements that actually depend on it.

# 🗁 Avoid Unnecessary @import Chains

CSS `@import` can introduce additional stylesheet dependencies.

Example:

```css
@import url("reset.css");
@import url("typography.css");
@import url("layout.css");
```

Imported stylesheets may be discovered after the parent stylesheet is downloaded and parsed.

This can delay resource discovery.

Prefer combining stylesheets through a build process when appropriate:

```html
<link rel="stylesheet" href="/css/app.css" />
```

A production build tool can bundle and optimize CSS resources.

# 🗁 Use Font Loading Efficiently

Web fonts are CSS-related resources that can affect rendering performance.

Optimization strategies:

* Use WOFF2 where appropriate.
* Load only required font weights.
* Avoid unnecessary font families.
* Preload critical fonts selectively.
* Use `font-display` appropriately.
* Cache font files.
* Use suitable fallback fonts.

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

Avoid loading every available font weight if the application uses only a few.

# 🗁 Measure CSS Performance with Chrome DevTools

Chrome DevTools provides several tools for investigating CSS-related performance problems.

Useful workflow:

* Open Chrome DevTools.
* Navigate to the Performance panel.
* Record a page load or interaction.
* Inspect style recalculation events.
* Examine layout and paint operations.
* Identify repeated rendering work.
* Inspect long tasks related to style or layout.
* Test changes and compare recordings.

Useful tools include:

* Performance panel.
* Rendering panel.
* Coverage panel.
* Elements panel.
* Layers panel.

The Coverage panel helps identify unused CSS.

The Performance panel helps investigate style recalculation, layout, and paint costs.

# 🗁 CSS Performance and Core Web Vitals

CSS can affect all three Core Web Vitals.

| Metric | How CSS Can Affect It |
| --- | --- |
| LCP | Render-blocking CSS can delay initial content rendering |
| INP | Expensive style recalculation and layout can delay visual responses |
| CLS | Late style changes, font changes, and layout modifications can move elements |

CSS optimization should therefore be part of the overall web performance strategy.

# 🗁 Common CSS Performance Mistakes

* Loading large unused stylesheets.
* Using unnecessary CSS imports.
* Blocking initial rendering with non-critical CSS.
* Animating layout-related properties unnecessarily.
* Applying `will-change` to every element.
* Using expensive visual effects without measuring their impact.
* Creating unnecessarily complex DOM and styling structures.
* Triggering repeated synchronous layout calculations.
* Applying `content-visibility` without considering layout behavior.
* Loading unnecessary font files.
* Optimizing selectors based on myths rather than profiling.
* Ignoring actual rendering performance on mobile devices.

# 🗁 CSS Performance Optimization Checklist

* [ ] Remove unused CSS.
* [ ] Minify production stylesheets.
* [ ] Reduce unnecessary stylesheet dependencies.
* [ ] Optimize critical CSS.
* [ ] Load non-critical styles appropriately.
* [ ] Keep DOM and styling structures maintainable.
* [ ] Avoid unnecessary layout recalculations.
* [ ] Prefer `transform` and `opacity` for suitable animations.
* [ ] Use `will-change` selectively.
* [ ] Simplify expensive visual effects when needed.
* [ ] Use CSS containment where appropriate.
* [ ] Apply `content-visibility` carefully to offscreen content.
* [ ] Optimize font loading.
* [ ] Profile style, layout, paint, and compositing work.
* [ ] Validate performance on realistic devices.

# 🗁 Summary

CSS performance optimization focuses on reducing unnecessary work during style calculation, layout, paint, and compositing.

Important techniques include:

* Removing unused CSS.
* Minimizing render-blocking stylesheets.
* Optimizing critical CSS.
* Using efficient animation properties.
* Avoiding layout thrashing.
* Applying containment where appropriate.
* Using `content-visibility` for suitable offscreen content.
* Optimizing font loading.
* Measuring actual rendering performance with browser developer tools.

The best CSS optimization strategy is to identify expensive rendering operations, make targeted improvements, and verify their impact through profiling.
