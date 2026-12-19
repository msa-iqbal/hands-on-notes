# CSS Transitions

CSS transitions allow developers to smoothly change CSS property values over a specified duration.

Without transitions, property changes generally happen immediately. Transitions make these changes gradual and visually appealing.

CSS transitions are commonly used for:

* Button hover effects.
* Navigation menus.
* Card interactions.
* Image effects.
* Dropdown interfaces.
* Color changes.
* Transform effects.
* Interactive UI components.

# 🗁 Transition Property

The `transition` shorthand controls how property changes are animated.

Syntax:

```css
selector {
  transition: property duration timing-function delay;
}
```

Example:

```css
.button {
  background-color: blue;
  transition: background-color 0.3s;
}

.button:hover {
  background-color: purple;
}
```

When the pointer moves over the button, its background color gradually changes from blue to purple.

# 🗁 Transition Property

The `transition-property` property specifies which CSS properties should transition.

```css
.box {
  transition-property: background-color;
}
```

You can specify multiple properties:

```css
.box {
  transition-property: background-color, transform, opacity;
}
```

To transition all eligible properties:

```css
.box {
  transition-property: all;
}
```

The `all` value can be convenient, but explicitly listing properties generally provides better control and avoids unintended transitions.

# 🗁 Transition Duration

The `transition-duration` property defines how long a transition takes to complete.

Values are expressed in seconds (`s`) or milliseconds (`ms`).

```css
.box {
  transition-duration: 0.5s;
}
```

Equivalent:

```css
.box {
  transition-duration: 500ms;
}
```

Multiple durations can be specified for multiple properties:

```css
.box {
  transition-property: background-color, transform;
  transition-duration: 0.3s, 0.6s;
}
```

The background color transitions over 0.3 seconds, while the transform transitions over 0.6 seconds.

# 🗁 Transition Timing Function

The `transition-timing-function` property controls the speed progression of a transition.

It determines how quickly a transition starts, progresses, and finishes.

Common values:

| Value | Description |
| --- | --- |
| `ease` | Starts slowly, speeds up, then slows down |
| `linear` | Maintains a constant speed |
| `ease-in` | Starts slowly |
| `ease-out` | Finishes slowly |
| `ease-in-out` | Starts and finishes slowly |
| `step-start` | Jumps immediately to the final state |
| `step-end` | Holds the initial state until the end, then jumps |

Example:

```css
.box {
  transition: transform 0.5s ease-in-out;
}
```

**Linear**

```css
.box {
  transition-timing-function: linear;
}
```

**Ease-in**

```css
.box {
  transition-timing-function: ease-in;
}
```

**Ease-out**

```css
.box {
  transition-timing-function: ease-out;
}
```

# 🗁 Cubic Bezier Timing Function

The `cubic-bezier()` function allows developers to create custom transition timing curves.

Syntax:

```css
cubic-bezier(x1, y1, x2, y2)
```

Example:

```css
.box {
  transition: transform 0.5s cubic-bezier(
    0.68,
    -0.55,
    0.27,
    1.55
  );
}
```

The four values define two control points for a cubic Bézier curve.

This allows developers to create effects such as:

* Smooth acceleration.
* Smooth deceleration.
* Overshooting motion.
* Custom easing effects.

# 🗁 Steps Timing Function

The `steps()` function divides a transition into a specified number of discrete steps.

Syntax:

```css
steps(number, position)
```

Example:

```css
.box {
  transition: width 1s steps(5, end);
}
```

The width changes in five discrete steps rather than continuously.

Common positions include:

* `jump-start`
* `jump-end`
* `jump-none`
* `jump-both`
* `start`
* `end`

This function is useful for pixel-style effects and stepped visual changes.

# 🗁 Transition Delay

The `transition-delay` property specifies how long the browser waits before starting a transition.

```css
.box {
  transition-property: transform;
  transition-duration: 0.5s;
  transition-delay: 0.3s;
}
```

The transition starts after a delay of 0.3 seconds.

Negative delays are also supported:

```css
.box {
  transition: transform 1s -0.5s;
}
```

A negative delay causes the transition to begin as though part of its duration has already elapsed.

# 🗁 Transition Shorthand

The `transition` shorthand combines the transition-related properties.

Syntax:

```css
transition: property duration timing-function delay;
```

Example:

```css
.button {
  transition: background-color 0.3s ease 0.1s;
}
```

This means:

* Property: `background-color`
* Duration: `0.3s`
* Timing function: `ease`
* Delay: `0.1s`

Multiple transitions can be defined using commas.

```css
.card {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease,
    background-color 0.2s linear;
}
```

# 🗁 Transitions on Hover

One of the most common uses of transitions is the `:hover` pseudo-class.

```css
.button {
  padding: 12px 24px;
  background-color: #2563eb;
  color: white;

  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: #1d4ed8;
}
```

The background color changes smoothly when the pointer enters or leaves the button.

# 🗁 Transitions on Transform

Transitions can animate transformations such as movement, scaling, and rotation.

**Movement**

```css
.box {
  transition: transform 0.3s ease;
}

.box:hover {
  transform: translateX(20px);
}
```

**Scaling**

```css
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: scale(1.05);
}
```

**Rotation**

```css
.icon {
  transition: transform 0.3s ease;
}

.icon:hover {
  transform: rotate(45deg);
}
```

**Combining transforms**

```css
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-8px) scale(1.03);
}
```

# 🗁 Transitions on Opacity

Opacity transitions are useful for fading effects.

```css
.image {
  opacity: 1;
  transition: opacity 0.4s ease;
}

.image:hover {
  opacity: 0.6;
}
```

A simple fade-in effect can also be created by changing an element from transparent to visible.

```css
.message {
  opacity: 0;
  transition: opacity 0.5s ease;
}

.message.visible {
  opacity: 1;
}
```

The `visible` class can be added or removed using JavaScript.

# 🗁 Transitions on Height and Width

Transitions can animate changes to dimensions when the values are interpolable.

```css
.box {
  width: 100px;
  height: 100px;

  transition:
    width 0.3s ease,
    height 0.3s ease;
}

.box:hover {
  width: 200px;
  height: 150px;
}
```

For expanding and collapsing interfaces, animating `height` can be more complicated when the content's natural height is unknown.

A common alternative is animating `max-height`, although it requires a suitable upper limit.

```css
.content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
}

.content.open {
  max-height: 300px;
}
```

The maximum height must be large enough to contain the content.

# 🗁 Animatable and Non-Animatable Properties

Not every CSS property can be smoothly transitioned.

Properties with compatible computed values can generally be interpolated.

Examples of commonly transitioned properties:

| Property | Example |
| --- | --- |
| `opacity` | `0` to `1` |
| `color` | Red to blue |
| `background-color` | White to black |
| `width` | `100px` to `200px` |
| `height` | `100px` to `200px` |
| `transform` | `scale(1)` to `scale(1.2)` |
| `margin` | `10px` to `30px` |
| `padding` | `10px` to `20px` |
| `border-radius` | `0` to `20px` |

Some properties are discrete rather than continuously interpolated.

Examples include:

* `display`
* `visibility` (with special transition behavior)
* `position`

The `transition-behavior` property can enable transitions for certain discrete properties.

# 🗁 Transition Behavior

The `transition-behavior` property controls whether transitions can apply to discrete properties.

Its values are:

* `normal`
* `allow-discrete`

Example:

```css
.dialog {
  display: none;
  opacity: 0;

  transition:
    opacity 0.3s ease,
    display 0.3s allow-discrete;
}

.dialog.open {
  display: block;
  opacity: 1;
}
```

For entry and exit transitions involving `display`, additional starting-style rules may be necessary.

# 🗁 Starting Style with @starting-style

The `@starting-style` at-rule defines the starting styles for elements that are being rendered for the first time or transitioning from `display: none`.

Example:

```css
.dialog {
  display: none;
  opacity: 0;
  transform: translateY(20px);

  transition:
    opacity 0.3s ease,
    transform 0.3s ease,
    display 0.3s allow-discrete;
}

.dialog.open {
  display: block;
  opacity: 1;
  transform: translateY(0);
}

@starting-style {
  .dialog.open {
    opacity: 0;
    transform: translateY(20px);
  }
}
```

This enables entry transitions when the element becomes displayed.

# 🗁 Reduced Motion Preferences

Some users prefer reduced motion because animations can cause discomfort or distraction.

CSS provides the `prefers-reduced-motion` media feature to detect this preference.

```css
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-8px);
}

@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }

  .card:hover {
    transform: none;
  }
}
```

Respecting reduced-motion preferences improves accessibility.

# 🗁 Practical Example: Interactive Card

HTML:

```html
<div class="card">
  <img src="/images/product.jpg" alt="Product">

  <div class="card-content">
    <h2>Modern Product</h2>
    <p>A beautifully designed product card.</p>
    <button>Learn More</button>
  </div>
</div>
```

CSS:

```css
.card {
  max-width: 320px;
  overflow: hidden;

  border-radius: 12px;
  background-color: white;

  box-shadow: 0 4px 12px rgb(0 0 0 / 10%);

  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.card img {
  display: block;
  width: 100%;
}

.card-content {
  padding: 20px;
}

.card button {
  padding: 10px 18px;

  border: none;
  border-radius: 6px;

  background-color: #2563eb;
  color: white;

  transition: background-color 0.3s ease;
}

.card button:hover {
  background-color: #1d4ed8;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 24px rgb(0 0 0 / 15%);
}
```

# 🗁 Best Practices

* Specify the exact properties that need transitions.
* Use appropriate durations, generally around 150ms to 400ms for common UI interactions.
* Choose timing functions that match the intended movement.
* Prefer `transform` and `opacity` for many frequently animated effects.
* Avoid transitioning every property with `all` unless necessary.
* Avoid unnecessarily long transitions on interactive controls.
* Use `@starting-style` when animating elements entering from `display: none`.
* Consider reduced-motion preferences.
* Keep animations consistent throughout the interface.
* Test transitions on actual devices and browsers.

# 🗁 Summary

CSS transitions provide smooth visual changes between CSS property values.

Important properties and concepts include:

* `transition`
* `transition-property`
* `transition-duration`
* `transition-timing-function`
* `transition-delay`
* `cubic-bezier()`
* `steps()`
* `transition-behavior`
* `@starting-style`
* `prefers-reduced-motion`

Understanding transitions helps developers create responsive, interactive, and polished user interfaces.
