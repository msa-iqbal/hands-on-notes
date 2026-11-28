# CSS Animation Patterns

CSS animation patterns are reusable techniques for creating common visual effects in web interfaces.

Instead of designing every animation from scratch, developers can use established patterns to create consistent, maintainable, and performant animations.

Common animation patterns include:

* Fade-in and fade-out.
* Slide-in and slide-out.
* Scale and zoom.
* Bounce and elastic motion.
* Pulse effects.
* Spinners and loading indicators.
* Skeleton loading.
* Hover animations.
* Notification animations.
* Accordion transitions.
* Staggered animations.
* Page and route transitions.

# 🗁 Fade-In Animation

A fade-in animation gradually increases an element's opacity from invisible to visible.

```css
.fade-in {
  animation: fade-in 0.5s ease forwards;
}

@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
```

Use cases:

* Displaying content.
* Opening dialogs.
* Showing notifications.
* Revealing images.

# 🗁 Fade-Out Animation

A fade-out animation gradually makes an element transparent.

```css
.fade-out {
  animation: fade-out 0.5s ease forwards;
}

@keyframes fade-out {
  from {
    opacity: 1;
  }

  to {
    opacity: 0;
  }
}
```

The `forwards` fill mode retains the final opacity after the animation completes.

Note that changing opacity does not remove an element from the document or prevent it from receiving pointer events.

# 🗁 Slide-In Animation

Slide-in animations move elements into view from a particular direction.

**Slide from the left:**

```css
.slide-in-left {
  animation: slide-in-left 0.5s ease-out forwards;
}

@keyframes slide-in-left {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }

  to {
    opacity: 1;
    transform: translateX(0);
  }
}
```

**Slide from the right:**

```css
.slide-in-right {
  animation: slide-in-right 0.5s ease-out forwards;
}

@keyframes slide-in-right {
  from {
    opacity: 0;
    transform: translateX(50px);
  }

  to {
    opacity: 1;
    transform: translateX(0);
  }
}
```

**Slide from the top:**

```css
.slide-in-top {
  animation: slide-in-top 0.5s ease-out forwards;
}

@keyframes slide-in-top {
  from {
    opacity: 0;
    transform: translateY(-50px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

**Slide from the bottom:**

```css
.slide-in-bottom {
  animation: slide-in-bottom 0.5s ease-out forwards;
}

@keyframes slide-in-bottom {
  from {
    opacity: 0;
    transform: translateY(50px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

# 🗁 Scale and Zoom Animation

Scale animations increase or decrease an element's size.

**Zoom in:**

```css
.zoom-in {
  animation: zoom-in 0.4s ease-out forwards;
}

@keyframes zoom-in {
  from {
    opacity: 0;
    transform: scale(0.8);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}
```

**Zoom out:**

```css
.zoom-out {
  animation: zoom-out 0.4s ease-in forwards;
}

@keyframes zoom-out {
  from {
    opacity: 1;
    transform: scale(1);
  }

  to {
    opacity: 0;
    transform: scale(0.8);
  }
}
```

Common use cases:

* Dialogs.
* Dropdown menus.
* Image previews.
* Cards.
* Modal windows.

# 🗁 Bounce Animation

Bounce animations simulate an object moving up and down.

```css
.bounce {
  animation: bounce 1s ease-in-out infinite;
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-30px);
  }
}
```

Common use cases:

* Scroll indicators.
* Attention indicators.
* Animated icons.
* Interactive buttons.

# 🗁 Pulse Animation

Pulse animations repeatedly increase and decrease an element's scale or opacity.

```css
.pulse {
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
    opacity: 1;
  }

  50% {
    transform: scale(1.1);
    opacity: 0.7;
  }
}
```

Common use cases:

* Notification indicators.
* Call-to-action buttons.
* Status indicators.
* Live activity indicators.

# 🗁 Shake Animation

Shake animations move an element horizontally to indicate an error or draw attention.

```css
.shake {
  animation: shake 0.4s ease-in-out;
}

@keyframes shake {
  0%,
  100% {
    transform: translateX(0);
  }

  20%,
  60% {
    transform: translateX(-8px);
  }

  40%,
  80% {
    transform: translateX(8px);
  }
}
```

Common use cases:

* Invalid form fields.
* Incorrect passwords.
* Error messages.
* Validation feedback.

# 🗁 Rotation Animation

Rotation animations turn an element around its transform origin.

```css
.rotate {
  animation: rotate 2s linear infinite;
}

@keyframes rotate {
  from {
    transform: rotate(0deg);
  }

  to {
    transform: rotate(360deg);
  }
}
```

Common use cases:

* Loading indicators.
* Refresh icons.
* Decorative elements.
* Animated illustrations.

# 🗁 Flip Animation

Flip animations rotate elements to reveal another side.

```css
.flip-card {
  perspective: 1000px;
}

.flip-card-inner {
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s;
}

.flip-card:hover .flip-card-inner {
  transform: rotateY(180deg);
}

.flip-card-front,
.flip-card-back {
  backface-visibility: hidden;
}

.flip-card-back {
  transform: rotateY(180deg);
}
```

Common use cases:

* Product cards.
* Profile cards.
* Interactive educational cards.
* Image galleries.

A complete flip-card implementation also needs both faces positioned within the same card container, typically using absolute positioning and a defined card size.

# 🗁 Hover Animation

Hover animations provide visual feedback when users interact with elements.

**Button hover:**

```css
.button {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;

  background-color: #2563eb;
  color: white;

  transition:
    transform 0.2s ease,
    background-color 0.2s ease;
}

.button:hover {
  background-color: #1d4ed8;
  transform: translateY(-3px);
}
```

**Card hover:**

```css
.card {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 24px rgb(0 0 0 / 12%);
}
```

For keyboard accessibility, provide equivalent feedback with `:focus-visible` where appropriate.

# 🗁 Loading Spinner

A spinner communicates that an operation is in progress.

HTML:

```html
<div class="spinner" role="status" aria-label="Loading"></div>
```

CSS:

```css
.spinner {
  width: 40px;
  height: 40px;

  border: 4px solid #e5e7eb;
  border-top-color: #2563eb;
  border-radius: 50%;

  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

# 🗁 Skeleton Loading

Skeleton loading displays placeholder shapes while content is being fetched.

```css
.skeleton {
  background: linear-gradient(
    90deg,
    #e5e7eb 25%,
    #f3f4f6 50%,
    #e5e7eb 75%
  );

  background-size: 200% 100%;

  animation: skeleton-loading 1.5s ease-in-out infinite;
}

@keyframes skeleton-loading {
  from {
    background-position: 100% 0;
  }

  to {
    background-position: -100% 0;
  }
}
```

Example:

```html
<div class="skeleton" style="width: 200px; height: 20px;"></div>
<div class="skeleton" style="width: 150px; height: 20px;"></div>
```

Skeleton placeholders should approximate the dimensions of the content they represent to reduce layout shifts.

# 🗁 Notification Animation

Notifications can use slide and fade effects to appear smoothly.

```css
.notification {
  animation: notification-enter 0.4s ease-out forwards;
}

@keyframes notification-enter {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

For dismissal:

```css
.notification.is-closing {
  animation: notification-exit 0.3s ease-in forwards;
}

@keyframes notification-exit {
  to {
    opacity: 0;
    transform: translateY(-20px);
  }
}
```

Application logic should remove the notification after the exit animation completes.

# 🗁 Staggered Animation

Staggered animations introduce multiple elements with small delays between them.

```css
.item {
  opacity: 0;
  animation: item-enter 0.5s ease forwards;
}

.item:nth-child(1) {
  animation-delay: 0.1s;
}

.item:nth-child(2) {
  animation-delay: 0.2s;
}

.item:nth-child(3) {
  animation-delay: 0.3s;
}

.item:nth-child(4) {
  animation-delay: 0.4s;
}

@keyframes item-enter {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Common use cases:

* Navigation menus.
* Product grids.
* Feature lists.
* Dashboard cards.
* Search results.

# 🗁 Accordion Animation

Accordions expand and collapse content when users interact with a section.

A CSS grid technique can animate between zero and a flexible content height.

HTML:

```html
<details class="accordion">
  <summary>What is CSS?</summary>

  <div class="accordion-content">
    CSS is a stylesheet language used to describe
    the presentation of web documents.
  </div>
</details>
```

CSS:

```css
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.accordion[open] .accordion-content {
  grid-template-rows: 1fr;
}

.accordion-content > * {
  min-height: 0;
  overflow: hidden;
}
```

The inner content must be wrapped in an element that can participate in the grid sizing behavior. Browser support and interaction behavior should be tested in the target browsers.

# 🗁 Scroll-Triggered Animation

Modern CSS supports scroll-driven animations through scroll timelines and view timelines.

These animations can be linked to scrolling rather than a traditional time-based animation.

Example:

```css
@keyframes reveal {
  from {
    opacity: 0;
    transform: translateY(50px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 100%;
}
```

The animation progresses as the element enters the scrollport.

For a scroll-progress animation:

```css
@keyframes progress {
  from {
    transform: scaleX(0);
  }

  to {
    transform: scaleX(1);
  }
}

.progress-bar {
  transform-origin: left;
  animation: progress linear;
  animation-timeline: scroll(root block);
}
```

Scroll-driven animations depend on browser support and should be tested before being used as essential interface behavior.

# 🗁 Page Transition Animation

Page transitions can improve the perceived continuity between views.

A basic fade transition can be created with CSS:

```css
.page {
  animation: page-enter 0.3s ease-out;
}

@keyframes page-enter {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
```

For more advanced navigation transitions, the View Transition API can coordinate visual changes between DOM states.

# 🗁 Animation with JavaScript

JavaScript can control CSS animations by adding or removing classes.

HTML:

```html
<button id="animate-button">Animate</button>

<div class="box"></div>
```

CSS:

```css
.box {
  width: 80px;
  height: 80px;
  background-color: #2563eb;
}

.box.animate {
  animation: move 1s ease forwards;
}

@keyframes move {
  to {
    transform: translateX(200px);
  }
}
```

JavaScript:

```javascript
const button = document.querySelector("#animate-button");
const box = document.querySelector(".box");

button.addEventListener("click", () => {
  box.classList.remove("animate");

  // Restart the animation after removing its class.
  void box.offsetWidth;

  box.classList.add("animate");
});
```

Reading `offsetWidth` forces a layout calculation, allowing the browser to recognize the removal before the class is added again. Use this technique selectively because forced synchronous layout can affect performance.

For more advanced control, the Web Animations API provides methods such as `play()`, `pause()`, `reverse()`, and `cancel()`.

# 🗁 Reusable Animation Utilities

A reusable animation utility file can centralize common effects.

```css
/* Fade */
.animate-fade {
  animation: fade 0.5s ease both;
}

/* Slide */
.animate-slide-up {
  animation: slide-up 0.5s ease-out both;
}

/* Zoom */
.animate-zoom {
  animation: zoom 0.4s ease-out both;
}

/* Spin */
.animate-spin {
  animation: spin 1s linear infinite;
}

/* Pulse */
.animate-pulse {
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes fade {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes zoom {
  from {
    opacity: 0;
    transform: scale(0.9);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes pulse {
  50% {
    transform: scale(1.08);
  }
}
```

This approach allows animation classes to be reused across multiple components.

# 🗁 Accessibility and Reduced Motion

Animations should not create unnecessary discomfort or interfere with user interaction.

Use `prefers-reduced-motion` to respect the user's operating-system preference.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

For production applications, prefer targeted overrides when possible. Some animations communicate important state changes, so preserve the information even when reducing motion.

# 🗁 Animation Performance Best Practices

* Prefer `transform` and `opacity` for frequently animated elements.
* Avoid repeatedly animating layout-heavy properties.
* Keep animation durations appropriate to the interaction.
* Avoid unnecessary infinite animations.
* Use `will-change` only when profiling demonstrates a benefit.
* Avoid animating too many elements simultaneously.
* Use staggered animations carefully.
* Test animations on mobile devices.
* Avoid forced synchronous layout when restarting animations.
* Respect reduced-motion preferences.
* Ensure animations do not hide important content or delay essential interactions.

# 🗁 Choosing the Right Animation Pattern

| Requirement | Recommended pattern |
| --- | --- |
| Reveal content | Fade-in |
| Display a menu | Slide-in |
| Open a dialog | Scale or zoom |
| Show loading activity | Spinner |
| Show loading placeholders | Skeleton loading |
| Draw attention | Pulse |
| Indicate validation failure | Shake |
| Reveal multiple cards | Staggered animation |
| Rotate an icon | Rotation |
| Expand content | Accordion animation |
| Animate while scrolling | Scroll-driven animation |
| Transition between pages | Page transition |

# 🗁 Summary

CSS animation patterns provide reusable solutions for common interface interactions.

Important patterns include:

* Fade and slide animations.
* Scale and zoom effects.
* Bounce, pulse, and shake effects.
* Rotation and flip animations.
* Hover interactions.
* Loading spinners and skeletons.
* Notification and staggered animations.
* Accordion and scroll-driven animations.
* Page transitions.
* JavaScript-controlled animations.
* Accessibility and performance optimization.

Combining these patterns with CSS transitions and keyframes helps developers build responsive, interactive, and polished user interfaces.
