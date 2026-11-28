# Cumulative Layout Shift (CLS)

**Cumulative Layout Shift (CLS)** is a Core Web Vital that measures the visual stability of a web page.

It evaluates unexpected movement of visible page elements while the page is loading or during its lifecycle.

A layout shift occurs when a visible element changes its position from one rendered frame to another without a corresponding user interaction that would reasonably explain the movement.

For example:

* A heading moves downward when an advertisement loads above it.
* An image appears without reserved space and pushes content downward.
* A web font loads and changes the dimensions of text.
* A banner appears and moves the navigation or page content.
* Dynamically inserted content shifts existing elements.

These movements can disrupt users, especially when they are reading content or attempting to interact with a button.

CLS helps measure and improve this visual stability.

# 🗁 CLS Performance Thresholds

CLS is evaluated at the 75th percentile (P75) of real user visits.

| Rating | CLS |
| --- | --- |
| Good | ≤ 0.1 |
| Needs Improvement | > 0.1 and ≤ 0.25 |
| Poor | > 0.25 |

Lower CLS values indicate better visual stability.

Measurements should be evaluated separately for mobile and desktop experiences when sufficient field data is available.

# 🗁 Understanding Layout Shifts

A layout shift happens when an element changes its visible position between rendered frames.

Consider this example:

```text
Initial Layout:

+----------------------+
| Navigation           |
+----------------------+
| Article Heading      |
+----------------------+
| Article Content      |
+----------------------+

After Advertisement Loads:

+----------------------+
| Navigation           |
+----------------------+
| Advertisement        |
+----------------------+
| Article Heading      |
+----------------------+
| Article Content      |
+----------------------+
```

The advertisement occupies space that was not reserved previously.

As a result, the heading and article content move downward.

This unexpected movement contributes to CLS.

# 🗁 How CLS Is Calculated

CLS is calculated using layout shift scores.

A layout shift score is determined by two factors:

* Impact Fraction.
* Distance Fraction.

The formula is:

```text
Layout Shift Score =
Impact Fraction × Distance Fraction
```

**Impact Fraction**

Impact Fraction measures the portion of the viewport affected by the layout shift.

It considers the combined area occupied by the affected elements before and after the movement.

**Distance Fraction**

Distance Fraction measures the greatest distance an affected element moves relative to the viewport's largest dimension.

For example, if an element moves vertically by 100 pixels in a viewport that is 1000 pixels tall, its distance fraction is:

```text
Distance Fraction = 100 / 1000

Distance Fraction = 0.1
```

The final layout shift score is the product of both fractions.

Example:

```text
Impact Fraction = 0.25
Distance Fraction = 0.10

Layout Shift Score = 0.25 × 0.10

Layout Shift Score = 0.025
```

# 🗁 CLS and Session Windows

Modern CLS measurement does not simply add every layout shift that happens throughout the entire page lifetime.

Instead, it uses the largest session window of layout shifts.

A session window:

* Groups consecutive layout shifts.
* Has a maximum duration of five seconds.
* Allows no more than one second between consecutive shifts.

The CLS value is the maximum sum of layout shift scores within any qualifying session window.

Example:

```text
Session Window A:

Shift 1 = 0.02
Shift 2 = 0.03
Shift 3 = 0.01

Total = 0.06


Session Window B:

Shift 1 = 0.04
Shift 2 = 0.05

Total = 0.09


CLS = 0.09
```

The largest session window determines the CLS value.

This approach better represents a user's experience than accumulating every shift across a long browsing session.

# 🗁 Understanding Recent Input Exclusion

Not every layout shift contributes to CLS.

Layout shifts that occur shortly after qualifying user input can be excluded from the CLS calculation.

For example, when a user clicks an accordion button and the content expands, the resulting movement is generally an expected consequence of the interaction.

The browser uses the `hadRecentInput` property to identify layout shifts associated with recent user input.

Example:

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {
      console.log("Unexpected layout shift:", entry.value);
    }
  }
});

observer.observe({
  type: "layout-shift",
  buffered: true
});
```

The browser uses a short recent-input window, generally 500 milliseconds.

Important: A layout shift caused by user interaction is not automatically harmless. The interface should still behave predictably and avoid confusing movement.

# 🗁 Common Causes of CLS

Several implementation problems can cause unexpected layout shifts.

**Images Without Dimensions**

Images may load after the browser has already laid out surrounding content.

Without reserved space, the image can push existing content downward.

**Advertisements and Embeds**

Advertisements, videos, social media embeds, and third-party widgets may load asynchronously and occupy previously unreserved space.

**Dynamically Injected Content**

Content inserted above existing content can move everything below it.

Examples include:

* Promotional banners.
* Cookie consent notices.
* Notifications.
* Recommendation widgets.
* Dynamically loaded search results.

**Web Font Loading**

A custom font may have different character widths and metrics from the fallback font.

When the custom font replaces the fallback, text can reflow and change the dimensions of surrounding elements.

**Animations and Transitions**

Animations that change layout-related properties can move surrounding elements unexpectedly.

**Late-Loading UI Components**

Components that appear after JavaScript execution may change the page layout if their space was not reserved.

# 🗁 Reserve Space for Images and Videos

One of the most effective CLS optimization techniques is to provide intrinsic dimensions for images and videos.

Use `width` and `height` attributes:

```html
<img
  src="/images/article.webp"
  width="1200"
  height="800"
  alt="Article illustration"
/>
```

The browser uses these dimensions to calculate the image's aspect ratio and reserve layout space before the image finishes downloading.

CSS can then control the rendered dimensions:

```css
.article-image {
  width: 100%;
  height: auto;
  display: block;
}
```

For responsive images, the browser can still preserve the correct aspect ratio when the image's intrinsic dimensions are known.

For video elements:

```html
<video
  width="1280"
  height="720"
  controls
  poster="/images/video-poster.webp"
>
  <source src="/videos/tutorial.mp4" type="video/mp4" />
</video>
```

The declared dimensions help reserve the expected video area.

# 🗁 Use CSS aspect-ratio

The `aspect-ratio` property allows developers to reserve space for elements before their content loads.

Example:

```css
.video-container {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #111;
}
```

For a responsive image container:

```css
.hero-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

HTML:

```html
<img
  class="hero-image"
  src="/images/hero.webp"
  alt="Featured landscape"
/>
```

This helps maintain predictable dimensions across different viewport sizes.

# 🗁 Reserve Space for Advertisements and Embeds

Advertisements and third-party embeds can cause significant layout shifts when their dimensions are unknown.

Reserve an appropriate container before loading the external content.

Example:

```html
<div class="ad-container">
  <div id="advertisement"></div>
</div>
```

```css
.ad-container {
  width: 100%;
  min-height: 250px;
}
```

For a responsive advertisement area:

```css
.ad-container {
  width: 100%;
  min-height: 250px;
  aspect-ratio: 16 / 5;
}
```

The reserved dimensions should match the expected advertisement format.

Avoid reserving unnecessarily large empty areas because that can negatively affect the initial layout and user experience.

# 🗁 Handle Dynamically Injected Content

Inserting content above existing elements can move the entire page.

For example:

```javascript
const banner = document.createElement("div");

banner.textContent = "Special announcement";

document.body.prepend(banner);
```

If the banner appears after the page has rendered, it can push existing content downward.

Better approaches:

* Reserve space for the banner in the initial layout.
* Display non-critical notices in an overlay when appropriate.
* Insert new content below existing content when suitable.
* Use a fixed-position notification when it does not obscure important content.
* Avoid inserting unexpected content above the user's current reading position.

Example using a reserved container:

```html
<div class="announcement-slot" id="announcement"></div>

<main>
  <h1>Welcome to Our Website</h1>
  <p>Page content goes here.</p>
</main>
```

```css
.announcement-slot {
  min-height: 48px;
}
```

The container reserves space before the announcement content is inserted.

# 🗁 Optimize Web Font Loading

Web fonts can cause layout shifts when the fallback font and custom font have significantly different metrics.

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

`font-display: swap` allows fallback text to render while the custom font loads.

However, the fallback font may have different dimensions, causing text reflow when the custom font replaces it.

Useful optimization techniques:

* Use efficient WOFF2 font files.
* Load only required font weights.
* Preload critical fonts selectively.
* Choose a fallback font with similar metrics.
* Use CSS font metric override descriptors when appropriate.

Example:

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 100%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

These descriptors help adjust fallback font metrics to more closely match the intended web font.

The exact values should be determined from the fonts being used rather than copied blindly.

# 🗁 Avoid Layout-Triggering Animations

Some CSS properties can trigger layout recalculation when animated.

For example:

```css
.card {
  transition: height 300ms ease;
}

.card:hover {
  height: 300px;
}
```

Changing `height` can affect the position of surrounding elements.

When appropriate, prefer animations using `transform` and `opacity`:

```css
.card {
  transition: transform 300ms ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

Transform-based animations generally avoid changing normal document flow.

However, transforms can still visually overlap other elements and should be designed carefully.

# 🗁 Handle Accordions and Expandable Content

Accordions naturally change layout when expanded.

When the expansion is triggered by user interaction, the resulting layout shift is generally excluded from CLS if it occurs within the recent-input window.

Example:

```html
<details>
  <summary>What is CLS?</summary>
  <p>
    Cumulative Layout Shift measures unexpected visual movement.
  </p>
</details>
```

For a better experience:

* Make expansion behavior predictable.
* Avoid automatically opening large sections after loading.
* Avoid moving unrelated content unexpectedly.
* Use appropriate transitions.
* Preserve keyboard accessibility.

# 🗁 Avoid Inserting Content Above the Viewport

Infinite scrolling and dynamically loaded feeds can create layout instability when new content is inserted before existing content.

For example, inserting new posts above the current reading position can move the content the user is viewing.

Better approaches:

* Append new content below existing content.
* Preserve the user's current reading position.
* Reserve space for asynchronously loaded content.
* Avoid automatically inserting advertisements above the current viewport.
* Use explicit user actions when appropriate.

# 🗁 Measuring CLS with PerformanceObserver

The Performance API exposes layout shift entries.

Example:

```javascript
let clsValue = 0;

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {
      clsValue += entry.value;

      console.log("Current CLS:", clsValue);
    }
  }
});

observer.observe({
  type: "layout-shift",
  buffered: true
});
```

This example demonstrates how to observe layout shifts, but it does not implement the complete modern CLS session-window calculation.

For production monitoring, use the `web-vitals` library.

# 🗁 Measuring CLS with the Web Vitals Library

The `web-vitals` library provides a reliable implementation of CLS measurement.

Install:

```bash
npm install web-vitals
```

Example:

```javascript
import { onCLS } from "web-vitals";

onCLS((metric) => {
  console.log({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    id: metric.id
  });
});
```

The callback provides the CLS metric and its performance rating.

For production monitoring, send the measurements to an analytics or monitoring endpoint.

The library handles important measurement lifecycle details that a basic `PerformanceObserver` example does not cover.

# 🗁 Debugging CLS with Chrome DevTools

Chrome DevTools provides tools for identifying layout shifts.

Useful workflow:

* Open the page in Chrome.
* Open DevTools.
* Navigate to the Performance panel.
* Start recording with page reload.
* Inspect the layout shifts track.
* Select individual layout shift events.
* Examine affected elements.
* Investigate the DOM and CSS responsible for movement.
* Reproduce the issue under slower network conditions.

The Performance panel can help identify:

* When layout shifts occurred.
* Which elements moved.
* The relationship between loading resources and layout changes.
* Layout and rendering activity around the shift.

The Rendering panel also provides a **Layout Shift Regions** visualization in supported Chrome versions.

It highlights areas of the page that have experienced layout shifts.

# 🗁 Finding Layout Shift Sources

When investigating a layout shift, ask:

* Did an image load without reserved dimensions?
* Did an advertisement or embed appear late?
* Did a font replacement change text dimensions?
* Did JavaScript insert content above existing elements?
* Did a component expand after initialization?
* Did an animation change the layout?
* Was space reserved for asynchronous content?

Identifying the actual cause is more effective than applying arbitrary CSS fixes.

# 🗁 CLS and Other Core Web Vitals

CLS is one of the three Core Web Vitals.

| Metric | Measures | Good Threshold |
| --- | --- | --- |
| LCP | Loading performance | ≤ 2.5 seconds |
| INP | Interaction responsiveness | ≤ 200 milliseconds |
| CLS | Visual stability | ≤ 0.1 |

A page should optimize all three metrics because they measure different aspects of user experience.

# 🗁 Common CLS Optimization Mistakes

* Loading images without dimensions.
* Using `width: 100%` without preserving aspect ratio.
* Injecting banners above existing content.
* Allowing advertisements to occupy unreserved space.
* Loading web fonts with significantly different fallback metrics.
* Animating layout-related properties unnecessarily.
* Inserting content above the user's reading position.
* Reserving excessive empty space.
* Assuming every layout shift contributes to CLS.
* Using a basic cumulative observer as a complete CLS implementation.
* Testing only the initial viewport and ignoring later layout changes.

# 🗁 CLS Optimization Checklist

* [ ] Keep CLS within 0.1 at P75.
* [ ] Define image width and height attributes.
* [ ] Reserve space for videos and embeds.
* [ ] Use `aspect-ratio` where appropriate.
* [ ] Reserve space for advertisements.
* [ ] Avoid unexpected content insertion.
* [ ] Optimize web font loading.
* [ ] Use suitable fallback font metrics.
* [ ] Avoid unnecessary layout-triggering animations.
* [ ] Preserve reading position during dynamic updates.
* [ ] Inspect layout shifts using Chrome DevTools.
* [ ] Monitor real-user CLS measurements.

# 🗁 Summary

Cumulative Layout Shift measures unexpected visual movement during a page visit.

Its layout shift score depends on:

* **Impact Fraction:** How much of the viewport is affected.
* **Distance Fraction:** How far affected elements move.

The modern CLS metric uses the largest qualifying session window rather than simply adding every shift throughout the page lifetime.

Effective CLS optimization focuses on reserving space for images, advertisements, embeds, and dynamic content while ensuring fonts and animations do not cause unexpected movement.
