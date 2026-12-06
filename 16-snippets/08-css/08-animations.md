# CSS Animations

CSS animations allow elements to change their styles over time, creating movement, transitions, and visual effects without requiring JavaScript.

Animations can improve user interfaces by providing visual feedback, communicating state changes, and making interactions more engaging.

Common applications include:

* Loading indicators
* Button interactions
* Hover effects
* Notification animations
* Image transitions
* Navigation menus
* Modal appearances
* Progress indicators
* Skeleton loading screens
* Animated backgrounds

CSS provides two primary mechanisms for animation:

* **Transitions:** Animate changes between CSS property values.
* **Keyframe animations:** Define multiple animation stages using `@keyframes`.

# 🗁 CSS Transitions

CSS transitions gradually change property values over a specified duration.

A transition occurs when a CSS property changes from one value to another, such as during a hover interaction.

Basic syntax:

```css
.element {
    transition: property duration timing-function delay;
}
```

Example:

```css
.button {
    background-color: blue;
    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: darkblue;
}
```

When the user moves the pointer over the button, the background color changes gradually.

**Transition properties**

| Property | Description |
|---|---|
| `transition-property` | Specifies which CSS properties should transition |
| `transition-duration` | Defines how long the transition takes |
| `transition-timing-function` | Controls the transition's acceleration curve |
| `transition-delay` | Specifies when the transition starts |
| `transition` | Shorthand for all transition properties |

# 🗁 Transition Property

The `transition-property` property specifies which CSS properties should be animated.

```css
.element {
    transition-property: background-color;
}
```

Multiple properties can be specified:

```css
.element {
    transition-property: background-color, transform, opacity;
}
```

The `all` keyword applies transitions to all eligible properties that change.

```css
.element {
    transition-property: all;
}
```

Although convenient, `all` can cause unintended animations. Explicitly listing properties is generally easier to maintain.

# 🗁 Transition Duration

The `transition-duration` property defines how long a transition takes.

```css
.element {
    transition-duration: 0.5s;
}
```

Time values can use seconds or milliseconds.

```css
.element {
    transition-duration: 300ms;
}
```

Examples:

| Value | Duration |
|---|---|
| `0.1s` | 100 milliseconds |
| `0.3s` | 300 milliseconds |
| `0.5s` | 500 milliseconds |
| `1s` | 1000 milliseconds |
| `2s` | 2000 milliseconds |

Multiple durations can be specified for multiple properties.

```css
.element {
    transition-property: opacity, transform;
    transition-duration: 200ms, 500ms;
}
```

The first duration corresponds to the first property, and the second duration corresponds to the second property.

# 🗁 Transition Timing Function

The `transition-timing-function` property controls how the transition progresses over time.

Common values:

| Value | Description |
|---|---|
| `ease` | Starts slowly, accelerates, then slows down |
| `linear` | Maintains a constant rate |
| `ease-in` | Starts slowly |
| `ease-out` | Ends slowly |
| `ease-in-out` | Starts and ends slowly |
| `step-start` | Jumps immediately to the end state |
| `step-end` | Remains at the starting state until the end |

Example:

```css
.box {
    transition: transform 0.5s ease-in-out;
}

.box:hover {
    transform: translateX(100px);
}
```

**Linear timing**

```css
.element {
    transition-timing-function: linear;
}
```

The animation progresses at a constant rate.

**Ease timing**

```css
.element {
    transition-timing-function: ease;
}
```

The transition accelerates and decelerates.

**Custom cubic Bézier**

The `cubic-bezier()` function creates a custom acceleration curve.

```css
.element {
    transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
```

Its four parameters define the curve's control points.

**Steps timing**

The `steps()` function divides an animation into discrete intervals.

```css
.element {
    transition: width 1s steps(5);
}
```

Instead of changing continuously, the width changes through five discrete steps.

# 🗁 Transition Delay

The `transition-delay` property determines how long the browser waits before starting a transition.

```css
.element {
    transition: opacity 0.5s ease 0.2s;
}
```

The transition starts after a delay of 200 milliseconds.

Separate declaration:

```css
.element {
    transition-property: opacity;
    transition-duration: 0.5s;
    transition-delay: 0.2s;
}
```

A negative delay is also valid.

```css
.element {
    transition-delay: -0.2s;
}
```

A negative delay causes the transition to begin as though part of its duration has already elapsed.

# 🗁 Transition Shorthand

The `transition` shorthand combines transition properties into one declaration.

```css
.element {
    transition: transform 0.3s ease-in-out;
}
```

A more explicit example:

```css
.element {
    transition:
        opacity 0.3s ease,
        transform 0.5s ease-in-out,
        background-color 0.2s linear;
}
```

This assigns different transition settings to different properties.

**Practical button transition**

```html
<button class="button">
    Submit
</button>
```

```css
.button {
    padding: 12px 24px;
    border: none;
    border-radius: 6px;

    background-color: #2563eb;
    color: white;

    cursor: pointer;

    transition:
        background-color 0.2s ease,
        transform 0.2s ease,
        box-shadow 0.2s ease;
}

.button:hover {
    background-color: #1d4ed8;
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgb(0 0 0 / 15%);
}

.button:active {
    transform: translateY(0);
}
```

# 🗁 Understanding CSS Keyframes

Keyframe animations allow developers to define multiple stages of an animation.

The `@keyframes` rule describes how an element changes throughout the animation.

Basic syntax:

```css
@keyframes animation-name {
    from {
        /* Starting styles */
    }

    to {
        /* Ending styles */
    }
}
```

Example:

```css
@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}
```

Apply the animation:

```css
.box {
    animation: move 2s;
}
```

The box moves horizontally over two seconds.

# 🗁 Keyframe Percentage Values

Keyframes can define multiple stages using percentages.

```css
@keyframes color-change {
    0% {
        background-color: red;
    }

    25% {
        background-color: orange;
    }

    50% {
        background-color: yellow;
    }

    75% {
        background-color: green;
    }

    100% {
        background-color: blue;
    }
}
```

Apply the animation:

```css
.box {
    width: 100px;
    height: 100px;

    animation: color-change 4s;
}
```

The percentage values represent progress through the animation timeline.

* `0%` represents the beginning.
* `50%` represents the midpoint.
* `100%` represents the end.

Intermediate keyframes allow more precise control over animation behavior.

# 🗁 Animation Name

The `animation-name` property specifies which keyframe animation should be applied.

```css
.box {
    animation-name: move;
}
```

The name must match the name defined in an `@keyframes` rule.

```css
@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(100px);
    }
}
```

Multiple animation names can be specified.

```css
.box {
    animation-name: move, fade;
}
```

Each animation can have corresponding duration, timing, and other settings.

# 🗁 Animation Duration

The `animation-duration` property defines how long one animation cycle takes.

```css
.box {
    animation-duration: 2s;
}
```

Examples:

```css
.fast {
    animation-duration: 0.3s;
}

.normal {
    animation-duration: 1s;
}

.slow {
    animation-duration: 3s;
}
```

A duration of `0s` means no visible time-based progression occurs, although animation events and other animation behavior may still apply.

# 🗁 Animation Timing Function

The `animation-timing-function` property controls the animation's progress curve.

```css
.box {
    animation-name: move;
    animation-duration: 2s;
    animation-timing-function: ease-in-out;
}
```

Common values:

```css
.element-one {
    animation-timing-function: linear;
}

.element-two {
    animation-timing-function: ease;
}

.element-three {
    animation-timing-function: ease-in;
}

.element-four {
    animation-timing-function: ease-out;
}

.element-five {
    animation-timing-function: ease-in-out;
}
```

Custom curves:

```css
.element {
    animation-timing-function: cubic-bezier(0.68, -0.55, 0.27, 1.55);
}
```

Step-based animation:

```css
.element {
    animation-timing-function: steps(4, end);
}
```

Timing functions can also be specified directly inside keyframe declarations.

```css
@keyframes move {
    0% {
        transform: translateX(0);
        animation-timing-function: ease-in;
    }

    50% {
        transform: translateX(100px);
        animation-timing-function: ease-out;
    }

    100% {
        transform: translateX(200px);
    }
}
```

# 🗁 Animation Delay

The `animation-delay` property specifies when an animation begins.

```css
.box {
    animation-name: move;
    animation-duration: 2s;
    animation-delay: 1s;
}
```

The animation starts after one second.

Negative delays are supported:

```css
.box {
    animation-delay: -1s;
}
```

The animation begins as if one second of its timeline has already elapsed.

# 🗁 Animation Iteration Count

The `animation-iteration-count` property specifies how many times an animation runs.

```css
.box {
    animation-iteration-count: 3;
}
```

The animation plays three times.

**Infinite animation**

```css
.loader {
    animation: spin 1s linear infinite;
}
```

The `infinite` keyword repeats the animation continuously.

# 🗁 Animation Direction

The `animation-direction` property determines the direction in which keyframes are played.

| Value | Description |
|---|---|
| `normal` | Plays forward |
| `reverse` | Plays backward |
| `alternate` | Alternates between forward and backward |
| `alternate-reverse` | Starts backward and alternates |

Example:

```css
.normal {
    animation-direction: normal;
}

.reverse {
    animation-direction: reverse;
}

.alternate {
    animation-direction: alternate;
}

.alternate-reverse {
    animation-direction: alternate-reverse;
}
```

**Alternate animation**

```css
@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}

.box {
    animation: move 2s ease-in-out infinite alternate;
}
```

The element moves forward and then backward repeatedly.

# 🗁 Animation Fill Mode

The `animation-fill-mode` property determines how styles are applied before and after an animation executes.

| Value | Description |
|---|---|
| `none` | No animation styles are retained outside the active interval |
| `forwards` | Retains the final keyframe styles |
| `backwards` | Applies the appropriate starting keyframe styles during the delay |
| `both` | Applies both backwards and forwards behavior |

Example:

```css
.box {
    animation: fade-in 1s ease;
    animation-fill-mode: forwards;
}
```

Keyframes:

```css
@keyframes fade-in {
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

The element retains the final animated styles after the animation completes.

# 🗁 Animation Play State

The `animation-play-state` property controls whether an animation is running or paused.

```css
.box {
    animation: move 3s linear infinite;
}
```

Pause the animation:

```css
.box:hover {
    animation-play-state: paused;
}
```

Resume the animation:

```css
.box {
    animation-play-state: running;
}
```

This is useful for interactive animations and animated content that users may want to pause.

# 🗁 Animation Composition

CSS animations can be configured using multiple animation properties.

```css
.box {
    animation-name: move, fade;
    animation-duration: 2s, 1s;
    animation-timing-function: ease-in-out, linear;
    animation-delay: 0s, 0.5s;
    animation-iteration-count: infinite, 1;
}
```

Each comma-separated value corresponds to the animation at the same position.

For example:

* `move` runs for two seconds.
* `fade` runs for one second.
* The fade animation starts after half a second.
* The move animation repeats indefinitely.
* The fade animation runs once.

# 🗁 Animation Shorthand

The `animation` shorthand combines multiple animation properties.

General syntax:

```css
.element {
    animation: name duration timing-function delay iteration-count direction fill-mode play-state;
}
```

Example:

```css
.box {
    animation: move 2s ease-in-out 0s infinite alternate both running;
}
```

A simpler example:

```css
.loader {
    animation: spin 1s linear infinite;
}
```

Multiple animations can be applied:

```css
.element {
    animation:
        move 2s ease-in-out infinite alternate,
        fade 1s ease forwards;
}
```

# 🗁 CSS Transform Animations

The `transform` property is commonly used to create efficient visual animations.

It supports:

* `translate()`
* `translateX()`
* `translateY()`
* `scale()`
* `scaleX()`
* `scaleY()`
* `rotate()`
* `skew()`

**Translate animation**

```css
@keyframes slide {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}

.box {
    animation: slide 2s ease-in-out infinite alternate;
}
```

**Scale animation**

```css
@keyframes zoom {
    from {
        transform: scale(1);
    }

    to {
        transform: scale(1.5);
    }
}

.image {
    animation: zoom 2s ease-in-out infinite alternate;
}
```

**Rotation animation**

```css
@keyframes rotate {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}

.icon {
    animation: rotate 2s linear infinite;
}
```

**Combined transformation**

```css
@keyframes transform-effect {
    from {
        transform: translateX(0) rotate(0deg) scale(1);
    }

    to {
        transform: translateX(100px) rotate(180deg) scale(1.2);
    }
}

.box {
    animation: transform-effect 2s ease-in-out infinite alternate;
}
```

# 🗁 Opacity Animations

The `opacity` property controls transparency.

It is commonly used for fade-in and fade-out effects.

**Fade-in**

```css
@keyframes fade-in {
    from {
        opacity: 0;
    }

    to {
        opacity: 1;
    }
}

.element {
    animation: fade-in 1s ease forwards;
}
```

**Fade-out**

```css
@keyframes fade-out {
    from {
        opacity: 1;
    }

    to {
        opacity: 0;
    }
}

.element {
    animation: fade-out 1s ease forwards;
}
```

**Fade and slide**

```css
@keyframes fade-slide {
    from {
        opacity: 0;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.element {
    animation: fade-slide 0.8s ease forwards;
}
```

# 🗁 Background Animations

CSS can animate background properties and background-related effects.

**Background color**

```css
@keyframes background-change {
    0% {
        background-color: #2563eb;
    }

    50% {
        background-color: #7c3aed;
    }

    100% {
        background-color: #db2777;
    }
}

.box {
    animation: background-change 4s ease infinite alternate;
}
```

**Background position**

```css
@keyframes background-move {
    from {
        background-position: 0% center;
    }

    to {
        background-position: 100% center;
    }
}

.hero {
    background-image: linear-gradient(
        90deg,
        #2563eb,
        #7c3aed,
        #db2777
    );

    background-size: 200% 100%;
    animation: background-move 5s linear infinite alternate;
}
```

# 🗁 Loading Animations

Loading indicators communicate that an operation is in progress.

**Rotating spinner**

```html
<div class="spinner"></div>
```

```css
.spinner {
    width: 40px;
    height: 40px;

    border: 4px solid #e2e8f0;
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

**Pulsing loader**

```html
<div class="pulse"></div>
```

```css
.pulse {
    width: 40px;
    height: 40px;

    background-color: #2563eb;
    border-radius: 50%;

    animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
    0%,
    100% {
        transform: scale(1);
        opacity: 1;
    }

    50% {
        transform: scale(1.4);
        opacity: 0.5;
    }
}
```

**Bouncing dots**

```html
<div class="loading-dots">
    <span></span>
    <span></span>
    <span></span>
</div>
```

```css
.loading-dots {
    display: flex;
    gap: 8px;
}

.loading-dots span {
    width: 10px;
    height: 10px;

    background-color: #2563eb;
    border-radius: 50%;

    animation: bounce 0.6s ease-in-out infinite alternate;
}

.loading-dots span:nth-child(2) {
    animation-delay: 0.2s;
}

.loading-dots span:nth-child(3) {
    animation-delay: 0.4s;
}

@keyframes bounce {
    to {
        transform: translateY(-12px);
    }
}
```

# 🗁 Skeleton Loading Animation

Skeleton screens display placeholder shapes while content is loading.

```html
<div class="skeleton-card">
    <div class="skeleton-image"></div>
    <div class="skeleton-title"></div>
    <div class="skeleton-text"></div>
    <div class="skeleton-text short"></div>
</div>
```

```css
.skeleton-card {
    width: 300px;
    padding: 16px;
    border-radius: 12px;
    background-color: #f1f5f9;
}

.skeleton-image,
.skeleton-title,
.skeleton-text {
    background: linear-gradient(
        90deg,
        #e2e8f0 25%,
        #f8fafc 50%,
        #e2e8f0 75%
    );

    background-size: 200% 100%;
    animation: shimmer 1.5s infinite linear;
}

.skeleton-image {
    height: 150px;
    border-radius: 8px;
}

.skeleton-title {
    width: 70%;
    height: 20px;
    margin-top: 16px;
}

.skeleton-text {
    width: 100%;
    height: 12px;
    margin-top: 12px;
}

.skeleton-text.short {
    width: 50%;
}

@keyframes shimmer {
    to {
        background-position: -200% 0;
    }
}
```

When skeleton content is decorative, avoid exposing unnecessary placeholder elements to assistive technologies.

# 🗁 Staggered Animations

Staggered animations start multiple elements at different times.

This is commonly used for lists, cards, and navigation items.

```html
<div class="list">
    <div class="item">Item One</div>
    <div class="item">Item Two</div>
    <div class="item">Item Three</div>
    <div class="item">Item Four</div>
</div>
```

```css
.item {
    opacity: 0;
    animation: appear 0.5s ease forwards;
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

@keyframes appear {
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

The elements appear sequentially rather than simultaneously.

# 🗁 Hover Animations

Hover animations provide visual feedback when a pointer interacts with an element.

```css
.card {
    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgb(0 0 0 / 12%);
}
```

**Image zoom**

```css
.image-wrapper {
    overflow: hidden;
}

.image-wrapper img {
    display: block;
    width: 100%;
    transition: transform 0.4s ease;
}

.image-wrapper:hover img {
    transform: scale(1.1);
}
```

**Underline animation**

```css
.link {
    position: relative;
    text-decoration: none;
}

.link::after {
    content: "";
    position: absolute;
    left: 0;
    bottom: -4px;

    width: 0;
    height: 2px;

    background-color: currentColor;
    transition: width 0.3s ease;
}

.link:hover::after {
    width: 100%;
}
```

Hover effects should not be the only way to communicate important functionality, especially on touch devices.

# 🗁 Animation Events

CSS animations generate events that JavaScript can listen to.

Common animation events:

| Event | Description |
|---|---|
| `animationstart` | Fired when an animation starts |
| `animationiteration` | Fired when an animation iteration completes |
| `animationend` | Fired when an animation finishes |
| `animationcancel` | Fired when an animation is canceled |

Example:

```html
<div class="box"></div>
```

```css
.box {
    width: 100px;
    height: 100px;
    background-color: blue;

    animation: move 2s ease forwards;
}

@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}
```

JavaScript:

```javascript
const box = document.querySelector(".box");

box.addEventListener("animationstart", () => {
    console.log("Animation started");
});

box.addEventListener("animationend", () => {
    console.log("Animation completed");
});

box.addEventListener("animationiteration", () => {
    console.log("Animation iteration completed");
});

box.addEventListener("animationcancel", () => {
    console.log("Animation canceled");
});
```

These events are useful when JavaScript needs to respond to animation lifecycle changes.

# 🗁 Web Animations API

The Web Animations API provides JavaScript interfaces for creating and controlling animations.

It offers more programmatic control than CSS animation declarations.

Example:

```javascript
const element = document.querySelector(".box");

const animation = element.animate(
    [
        {
            transform: "translateX(0)",
            opacity: 0
        },
        {
            transform: "translateX(200px)",
            opacity: 1
        }
    ],
    {
        duration: 1000,
        easing: "ease-in-out",
        iterations: 1,
        fill: "forwards"
    }
);
```

The returned animation object can be controlled:

```javascript
animation.pause();

animation.play();

animation.reverse();

animation.cancel();
```

Inspect its state:

```javascript
console.log(animation.playState);
console.log(animation.currentTime);
```

The Web Animations API is useful when animations need to respond dynamically to application state or user interaction.

# 🗁 CSS Animation Performance

Not all CSS properties have the same rendering cost.

Browser rendering generally involves several stages:

```mermaid
flowchart TD
    A["CSS Style Changes"] --> B["Style Calculation"]
    B --> C["Layout"]
    C --> D["Paint"]
    D --> E["Compositing"]
    E --> F["Rendered Frame"]
```

Some property changes can trigger layout or painting, while others can often be handled more efficiently by the compositor.

**Prefer transform and opacity**

```css
.card {
    transition:
        transform 0.3s ease,
        opacity 0.3s ease;
}

.card:hover {
    transform: translateY(-5px);
    opacity: 0.9;
}
```

These properties are commonly suitable for performant animations.

**Avoid unnecessarily animating layout properties**

```css
/* Can trigger layout during animation */
.box {
    transition: width 0.5s;
}

.box:hover {
    width: 300px;
}
```

A transform-based alternative:

```css
.box {
    transition: transform 0.5s;
}

.box:hover {
    transform: scaleX(1.2);
}
```

These approaches are not visually identical, but transforms can avoid repeated layout calculations.

**Will-change**

The `will-change` property informs the browser that an element is likely to change.

```css
.animated-element {
    will-change: transform;
}
```

Use it selectively and only when there is a real performance need.

Excessive use can increase memory consumption and create unnecessary rendering resources.

Remove or reset the hint when it is no longer needed.

# 🗁 Animation Accessibility

Animations should support usability rather than interfere with it.

Important considerations:

* Avoid excessive movement.
* Avoid rapidly flashing content.
* Respect reduced-motion preferences.
* Provide alternatives for essential animated information.
* Do not communicate important information through motion alone.
* Ensure animated controls remain keyboard accessible.
* Avoid animations that prevent users from completing tasks.
* Allow users to pause or stop animations when necessary.

**Reduced-motion media query**

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}
```

This is a broad approach to minimizing motion. For complex interfaces, provide more targeted reduced-motion behavior so that essential state changes and feedback remain understandable.

**Avoiding automatic infinite motion**

```css
@media (prefers-reduced-motion: reduce) {
    .loader {
        animation: none;
    }
}
```

For an essential loading indicator, provide a static visual state or text such as "Loading" so users can still understand the current state.

# 🗁 Scroll-Driven Animations

Modern CSS supports scroll-driven animations that link animation progress to scrolling rather than ordinary time.

A scroll-driven animation can be useful for:

* Reading progress indicators
* Scroll-based visual effects
* Section reveals
* Timeline animations
* Image transformations

**Scroll timeline**

```css
@keyframes reading-progress {
    from {
        transform: scaleX(0);
    }

    to {
        transform: scaleX(1);
    }
}

.progress-bar {
    position: fixed;
    top: 0;
    left: 0;

    width: 100%;
    height: 4px;

    background-color: #2563eb;
    transform-origin: left;

    animation: reading-progress linear both;
    animation-timeline: scroll(root block);
}
```

The animation progresses according to the root document's block-axis scrolling.

**View timeline**

A view timeline links an animation to an element's visibility within a scroll container.

```css
@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(40px);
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

This example animates the card as it enters the scrollport.

Scroll-driven animation support varies across browser versions. Check current compatibility before depending on it in production.

# 🗁 View Transitions

The View Transition API provides a mechanism for animating visual changes between document states or application views.

It can create smooth transitions when content changes.

**Basic document view transition**

```css
@view-transition {
    navigation: auto;
}
```

For supported same-origin navigations, this enables browser-managed view transitions.

**JavaScript view transition**

```javascript
document.startViewTransition(() => {
    document.querySelector(".content").textContent =
        "Updated Content";
});
```

**Custom transition styles**

```css
::view-transition-old(root) {
    animation: fade-out 0.3s ease;
}

::view-transition-new(root) {
    animation: fade-in 0.3s ease;
}

@keyframes fade-out {
    to {
        opacity: 0;
    }
}

@keyframes fade-in {
    from {
        opacity: 0;
    }
}
```

The View Transition API is useful for improving visual continuity between interface states.

Check browser compatibility and provide a functional experience when transitions are unavailable.

# 🗁 CSS Transitions vs CSS Animations

Transitions and keyframe animations serve different purposes.

| Feature | Transitions | Keyframe Animations |
|---|---|---|
| Trigger | Usually requires a property change | Can start automatically |
| Stages | Generally from one state to another | Supports multiple keyframes |
| Repetition | Does not repeat automatically | Supports iteration counts |
| Direction | Reverses when the target state changes | Supports direction settings |
| Delay | Supported | Supported |
| Pausing | Not directly controlled through transition properties | Supports play-state control |
| Best use | Hover and state changes | Loading, movement, and multi-stage effects |

Use transitions for simple state changes and keyframe animations for more complex sequences.

# 🗁 Common Animation Mistakes

* Forgetting to define the corresponding `@keyframes` rule.
* Using an incorrect animation name.
* Forgetting to specify an animation duration.
* Using `animation: all` instead of explicitly selecting relevant properties.
* Applying animations to too many elements simultaneously.
* Animating layout-heavy properties unnecessarily.
* Using excessively long or distracting animations.
* Forgetting `animation-fill-mode` when the final state must persist.
* Using infinite animations without a clear purpose.
* Forgetting to respect reduced-motion preferences.
* Relying exclusively on hover interactions.
* Using large numbers of `will-change` declarations.
* Assuming all CSS properties animate smoothly.
* Ignoring browser compatibility for newer animation APIs.
* Creating animations that interfere with keyboard or touch interactions.

# 🗁 Best Practices

* Use transitions for simple visual state changes.
* Use keyframe animations for multi-stage effects.
* Prefer `transform` and `opacity` for frequently animated elements.
* Keep animation durations appropriate to the interaction.
* Use easing functions to create natural movement.
* Avoid unnecessary infinite animations.
* Use `animation-fill-mode` when the final state needs to persist.
* Respect `prefers-reduced-motion`.
* Keep animations consistent throughout the interface.
* Use `will-change` only when profiling indicates a need.
* Test performance on lower-powered devices.
* Use JavaScript animation APIs when dynamic programmatic control is required.
* Check browser support for modern animation features.
* Make sure animations do not block important user interactions.

# 🗁 Key Takeaways

* CSS transitions animate changes between property values.
* CSS keyframes define animations with multiple stages.
* `transition` is the shorthand for transition-related properties.
* `@keyframes` defines animation stages.
* `animation` is the shorthand for animation-related properties.
* Timing functions control animation progression.
* Iteration counts determine how many times an animation runs.
* Animation direction controls forward and reverse playback.
* Fill modes determine how styles apply outside the active animation interval.
* Transform and opacity are common choices for efficient animations.
* JavaScript can listen to animation events.
* The Web Animations API provides programmatic animation control.
* Scroll-driven animations connect animation progress to scrolling.
* The View Transition API helps animate changes between interface states.
* Accessibility and reduced-motion preferences must be considered.

# 🗁 Further Learning

* [MDN — Using CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
* [MDN — Using CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)
* [MDN — CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations)
* [MDN — CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions)
* [MDN — CSS Easing Functions](https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function)
* [MDN — Transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
* [MDN — Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)
* [MDN — Scroll-Driven Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)
* [MDN — View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)
* [web.dev — Animation](https://web.dev/learn/css/animations/)
