# CSS Keyframes

CSS `@keyframes` allows developers to create custom animations by defining styles at different points during an animation sequence.

Unlike CSS transitions, which animate changes between two states, keyframe animations can contain multiple intermediate states and run automatically without requiring a hover or other interaction.

CSS animations are commonly used for:

* Loading indicators.
* Spinning icons.
* Fading effects.
* Sliding elements.
* Bouncing elements.
* Pulsing buttons.
* Notification effects.
* Animated backgrounds.
* Complex UI interactions.

# 🗁 The @keyframes Rule

The `@keyframes` at-rule defines the stages of a CSS animation.

Syntax:

```css
@keyframes animation-name {
  from {
    property: value;
  }

  to {
    property: value;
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

The animation starts at the `from` state and finishes at the `to` state.

Defining keyframes alone does not start an animation. You must apply the animation to an element using animation properties.

```css
.box {
  animation: move 2s;
}
```

# 🗁 From and To

The `from` and `to` keywords represent the beginning and ending states of an animation.

They are equivalent to `0%` and `100%`.

```css
@keyframes fade {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}
```

Equivalent:

```css
@keyframes fade {
  0% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}
```

# 🗁 Percentage Keyframes

CSS allows developers to define multiple animation stages using percentages.

Percentages represent positions along the animation timeline.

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

This animation gradually changes the background color through several stages.

You can also combine multiple CSS properties:

```css
@keyframes move-and-scale {
  0% {
    transform: translateX(0) scale(1);
    opacity: 1;
  }

  50% {
    transform: translateX(100px) scale(1.2);
    opacity: 0.7;
  }

  100% {
    transform: translateX(200px) scale(1);
    opacity: 1;
  }
}
```

# 🗁 Animation Name

The `animation-name` property specifies which keyframe animation should be applied to an element.

```css
.box {
  animation-name: move;
}
```

The name must match a previously defined `@keyframes` rule.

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

If the animation name is `none`, no animation is applied.

# 🗁 Animation Duration

The `animation-duration` property defines how long one animation cycle takes to complete.

Values are expressed in seconds or milliseconds.

```css
.box {
  animation-name: move;
  animation-duration: 2s;
}
```

Equivalent:

```css
.box {
  animation-duration: 2000ms;
}
```

A duration of `0s` means the animation does not visibly progress through time.

# 🗁 Animation Timing Function

The `animation-timing-function` property controls the speed progression of an animation.

Common values:

| Value | Description |
| --- | --- |
| `ease` | Starts slowly, speeds up, then slows down |
| `linear` | Maintains constant speed |
| `ease-in` | Starts slowly |
| `ease-out` | Finishes slowly |
| `ease-in-out` | Starts and finishes slowly |
| `step-start` | Jumps immediately to the next state |
| `step-end` | Holds the initial state until the end, then jumps |

Example:

```css
.box {
  animation-name: move;
  animation-duration: 2s;
  animation-timing-function: ease-in-out;
}
```

You can also define custom easing with `cubic-bezier()`.

```css
.box {
  animation-timing-function: cubic-bezier(
    0.68,
    -0.55,
    0.27,
    1.55
  );
}
```

The `steps()` function creates discrete animation changes.

```css
.box {
  animation-timing-function: steps(5, end);
}
```

# 🗁 Animation Delay

The `animation-delay` property specifies how long the browser waits before starting an animation.

```css
.box {
  animation-name: move;
  animation-duration: 2s;
  animation-delay: 1s;
}
```

The animation begins after one second.

Negative delays are also supported.

```css
.box {
  animation-delay: -1s;
  animation-duration: 3s;
}
```

A negative delay starts the animation as though it had already been running for the specified amount of time.

# 🗁 Animation Iteration Count

The `animation-iteration-count` property determines how many times an animation repeats.

Example:

```css
.box {
  animation-name: rotate;
  animation-duration: 2s;
  animation-iteration-count: 3;
}
```

The animation runs three times.

To repeat continuously:

```css
.box {
  animation-iteration-count: infinite;
}
```

Common values:

* `1` — Runs once.
* `2` — Runs twice.
* `3` — Runs three times.
* `infinite` — Repeats continuously.

# 🗁 Animation Direction

The `animation-direction` property controls the direction in which an animation plays.

Available values:

| Value | Description |
| --- | --- |
| `normal` | Plays forward |
| `reverse` | Plays backward |
| `alternate` | Alternates between forward and backward |
| `alternate-reverse` | Starts backward, then alternates |

Example:

```css
.box {
  animation-name: move;
  animation-duration: 2s;
  animation-iteration-count: infinite;
  animation-direction: alternate;
}
```

The element moves forward and then backward continuously.

# 🗁 Animation Fill Mode

The `animation-fill-mode` property controls how an element is styled before and after its animation runs.

Available values:

| Value | Description |
| --- | --- |
| `none` | Does not retain animation styles outside the active interval |
| `forwards` | Retains the final keyframe styles |
| `backwards` | Applies the initial keyframe styles during the delay |
| `both` | Applies both backwards and forwards behavior |

Example:

```css
.box {
  animation-name: fade;
  animation-duration: 2s;
  animation-fill-mode: forwards;
}
```

The element retains the final animation state after completion.

# 🗁 Animation Play State

The `animation-play-state` property controls whether an animation is running or paused.

Available values:

* `running`
* `paused`

Example:

```css
.box {
  animation: move 3s infinite;
}

.box:hover {
  animation-play-state: paused;
}
```

The animation pauses while the pointer is over the element.

You can also control it using JavaScript by changing the CSS class or the `animation-play-state` property.

# 🗁 Animation Shorthand

The `animation` shorthand combines multiple animation properties into one declaration.

Syntax:

```css
animation: name duration timing-function delay iteration-count direction fill-mode play-state;
```

Example:

```css
.box {
  animation: move 2s ease-in 1s 3 alternate forwards running;
}
```

This defines:

* Animation name: `move`
* Duration: `2s`
* Timing function: `ease-in`
* Delay: `1s`
* Iteration count: `3`
* Direction: `alternate`
* Fill mode: `forwards`
* Play state: `running`

A simpler example:

```css
.box {
  animation: move 2s ease-in-out infinite alternate;
}
```

# 🗁 Multiple Animations

CSS allows multiple animations to run on the same element.

Separate animations using commas.

```css
.box {
  animation:
    move 3s ease-in-out infinite,
    rotate 2s linear infinite;
}
```

Define the animations:

```css
@keyframes move {
  0% {
    transform: translateX(0);
  }

  100% {
    transform: translateX(100px);
  }
}

@keyframes rotate {
  0% {
    rotate: 0deg;
  }

  100% {
    rotate: 360deg;
  }
}
```

Each animation runs independently according to its own timing configuration.

When multiple animations affect the same CSS property, their effects can interact or override one another depending on their composition and order.

# 🗁 Animation Events

CSS animations generate events that JavaScript can listen for.

Important animation events:

| Event | Description |
| --- | --- |
| `animationstart` | Fires when an animation starts |
| `animationiteration` | Fires when an iteration completes |
| `animationend` | Fires when an animation finishes |
| `animationcancel` | Fires when an animation is canceled |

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
  to {
    transform: translateX(200px);
  }
}
```

```javascript
const box = document.querySelector(".box");

box.addEventListener("animationstart", () => {
  console.log("Animation started");
});

box.addEventListener("animationend", () => {
  console.log("Animation completed");
});

box.addEventListener("animationcancel", () => {
  console.log("Animation canceled");
});
```

These events are useful when JavaScript needs to respond to animation lifecycle changes.

# 🗁 Animation with CSS Variables

CSS custom properties can be used inside keyframe animations.

```css
:root {
  --animation-distance: 200px;
  --animation-color: #2563eb;
}

.box {
  background-color: var(--animation-color);
  animation: move 2s ease-in-out infinite alternate;
}

@keyframes move {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(var(--animation-distance));
  }
}
```

This makes animations easier to customize and maintain.

# 🗁 Animating Custom Properties

CSS custom properties can also be registered using `@property` so that the browser can interpolate their values.

```css
@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.progress {
  width: 200px;
  height: 12px;
  background:
    linear-gradient(
      to right,
      #2563eb var(--progress),
      #e2e8f0 var(--progress)
    );

  animation: fill 2s ease forwards;
}

@keyframes fill {
  to {
    --progress: 100%;
  }
}
```

Without registration, custom properties generally animate discretely rather than interpolating smoothly.

# 🗁 Practical Example: Loading Spinner

HTML:

```html
<div class="spinner"></div>
```

CSS:

```css
.spinner {
  width: 50px;
  height: 50px;

  border: 5px solid #e2e8f0;
  border-top-color: #2563eb;
  border-radius: 50%;

  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

This creates a continuously rotating loading indicator.

# 🗁 Practical Example: Bouncing Animation

HTML:

```html
<div class="ball"></div>
```

CSS:

```css
.ball {
  width: 60px;
  height: 60px;

  border-radius: 50%;
  background-color: #2563eb;

  animation: bounce 1s ease-in-out infinite;
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-100px);
  }
}
```

The element moves upward and returns to its original position repeatedly.

# 🗁 Practical Example: Fade-In Animation

```css
.fade-in {
  opacity: 0;
  animation: fade-in 0.8s ease forwards;
}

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

This creates a smooth appearance effect while moving the element upward.

# 🗁 Practical Example: Pulsing Button

HTML:

```html
<button class="pulse-button">
  Subscribe
</button>
```

CSS:

```css
.pulse-button {
  padding: 12px 24px;

  border: none;
  border-radius: 8px;

  background-color: #2563eb;
  color: white;

  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
  }

  50% {
    transform: scale(1.08);
  }
}
```

# 🗁 Reduced Motion Preferences

Some users prefer reduced motion because continuous or large animations can cause discomfort.

Use the `prefers-reduced-motion` media feature to provide an alternative.

```css
.box {
  animation: bounce 1s ease-in-out infinite;
}

@media (prefers-reduced-motion: reduce) {
  .box {
    animation: none;
  }
}
```

For more complex interfaces, replace unnecessary motion with simpler visual state changes rather than removing important feedback.

# 🗁 Animation Performance

Not all CSS properties have the same rendering cost.

Properties such as `transform` and `opacity` are often good choices for smooth animations because browsers can frequently animate them without triggering layout.

Properties such as `width`, `height`, `top`, and `left` may cause layout recalculation.

A useful preference:

```css
@keyframes slide {
  from {
    transform: translateX(0);
    opacity: 0;
  }

  to {
    transform: translateX(100px);
    opacity: 1;
  }
}
```

Avoid animating layout-heavy properties continuously when a transform can achieve the same visual result.

The `will-change` property can sometimes help with performance, but it should be used sparingly and only when profiling indicates a benefit.

# 🗁 Best Practices

* Use meaningful names for keyframe animations.
* Keep animation durations appropriate for the interaction.
* Use timing functions that match the intended motion.
* Prefer `transform` and `opacity` for many frequently animated effects.
* Avoid unnecessary infinite animations.
* Use `animation-fill-mode` when the final state must be retained.
* Use `animation-play-state` for pause and resume behavior.
* Separate unrelated animations when maintainability matters.
* Respect `prefers-reduced-motion`.
* Avoid excessive use of `will-change`.
* Test animations on mobile and lower-powered devices.
* Use JavaScript animation events when application logic depends on animation completion.

# 🗁 Summary

CSS keyframes provide a powerful way to create multi-stage animations.

Important concepts include:

* `@keyframes`
* `from` and `to`
* Percentage-based keyframes.
* `animation-name`
* `animation-duration`
* `animation-timing-function`
* `animation-delay`
* `animation-iteration-count`
* `animation-direction`
* `animation-fill-mode`
* `animation-play-state`
* `animation` shorthand.
* Multiple animations.
* Animation events.
* CSS custom properties.
* `@property`
* Reduced motion preferences.
* Animation performance.

Understanding keyframes helps developers create loading indicators, interactive components, animated backgrounds, and sophisticated UI experiences.
