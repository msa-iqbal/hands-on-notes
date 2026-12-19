# Tailwind CSS Gradients

Tailwind CSS provides utility classes for creating linear, radial, and conic gradients. Gradients allow developers to create smooth color transitions without writing custom CSS for every design.

This guide follows **Tailwind CSS v4** syntax.

# 🗁 What Are Gradients?

A gradient is a gradual transition between two or more colors.

Gradients are commonly used for:

* Hero section backgrounds.
* Buttons and call-to-action elements.
* Cards and banners.
* Decorative backgrounds.
* Text effects.
* Overlay effects on images.

CSS supports several gradient types:

* **Linear gradient:** Colors transition along a straight line.
* **Radial gradient:** Colors transition outward from a central point.
* **Conic gradient:** Colors transition around a central point in a circular direction.

# 🗁 Linear Gradients

A linear gradient transitions between colors along a straight line.

Tailwind CSS v4 provides `bg-linear-to-*` utilities to control the direction.

| Class | Direction |
| --- | --- |
| `bg-linear-to-r` | Left to right |
| `bg-linear-to-l` | Right to left |
| `bg-linear-to-t` | Bottom to top |
| `bg-linear-to-b` | Top to bottom |
| `bg-linear-to-tr` | Bottom left to top right |
| `bg-linear-to-tl` | Bottom right to top left |
| `bg-linear-to-br` | Top left to bottom right |
| `bg-linear-to-bl` | Top right to bottom left |

Example:

```html
<div class="bg-linear-to-r from-blue-500 to-purple-500 p-8 text-white">
  Linear Gradient
</div>
```

The gradient starts with blue on the left and transitions to purple on the right.

# 🗁 Gradient Color Stops

Color stops define the colors used in a gradient.

Tailwind provides three primary utilities:

* `from-*`: Starting color.
* `via-*`: Intermediate color.
* `to-*`: Ending color.

Example:

```html
<div class="bg-linear-to-r from-red-500 via-yellow-500 to-green-500 p-8">
  Three Color Gradient
</div>
```

You can use two or more color stops to create different visual effects.

Example with multiple stops:

```html
<div
  class="bg-linear-to-r from-indigo-500 via-purple-500 to-pink-500 p-8 text-white"
>
  Colorful Gradient
</div>
```

# 🗁 Gradient Stop Positions

Tailwind CSS v4 supports percentage-based gradient stop positions.

These utilities control where a color begins or ends within the gradient.

```html
<div class="bg-linear-to-r from-blue-500 from-10% to-purple-500 to-90% p-8">
  Positioned Gradient
</div>
```

You can also position an intermediate color:

```html
<div
  class="bg-linear-to-r from-blue-500 from-0% via-purple-500 via-50% to-pink-500 to-100% p-8"
>
  Gradient With Positioned Stops
</div>
```

Stop positions are useful when you need more precise control over color transitions.

# 🗁 Radial Gradients

A radial gradient transitions between colors outward from a central point.

Use the `bg-radial` utility.

```html
<div class="bg-radial from-blue-400 to-indigo-900 p-12 text-white">
  Radial Gradient
</div>
```

You can combine radial gradients with multiple color stops:

```html
<div
  class="bg-radial from-yellow-300 via-orange-500 to-red-700 p-12 text-white"
>
  Colorful Radial Gradient
</div>
```

You can also customize the gradient's position:

```html
<div
  class="bg-radial-[at_25%_25%] from-blue-400 to-transparent p-12"
>
  Positioned Radial Gradient
</div>
```

The position is specified using CSS gradient-position syntax.

# 🗁 Conic Gradients

A conic gradient transitions between colors around a central point.

Use the `bg-conic` utility.

```html
<div class="bg-conic from-blue-500 via-purple-500 to-pink-500 p-12 text-white">
  Conic Gradient
</div>
```

Conic gradients are useful for:

* Circular visual effects.
* Decorative backgrounds.
* Progress indicators.
* Color wheels.
* Charts and visual elements.

Example:

```html
<div class="bg-conic from-red-500 via-yellow-500 to-red-500 size-48 rounded-full">
</div>
```

# 🗁 Custom Gradient Values

Tailwind CSS supports arbitrary values when built-in utilities do not provide the exact gradient you need.

Use square bracket notation to define a custom CSS gradient.

Example:

```html
<div
  class="bg-[linear-gradient(135deg,#2563eb_0%,#7c3aed_50%,#ec4899_100%)] p-12 text-white"
>
  Custom Linear Gradient
</div>
```

Another example using a radial gradient:

```html
<div
  class="bg-[radial-gradient(circle_at_top_left,#60a5fa,transparent_60%)] p-12"
>
  Custom Radial Gradient
</div>
```

Arbitrary values are useful for complex gradients that are difficult to express using standard utility classes.

# 🗁 Gradient Text

You can apply a gradient to text using background clipping.

The main utilities are:

* `bg-linear-to-r`: Creates a linear gradient.
* `from-*`, `via-*`, `to-*`: Define gradient colors.
* `bg-clip-text`: Clips the background to the text shape.
* `text-transparent`: Makes the original text color transparent so the background gradient becomes visible.

Example:

```html
<h1 class="bg-linear-to-r from-blue-500 to-purple-500 bg-clip-text text-transparent text-5xl font-bold">
  Gradient Text
</h1>
```

Another example:

```html
<h2 class="bg-linear-to-r from-pink-500 via-purple-500 to-indigo-500 bg-clip-text text-transparent text-4xl font-extrabold">
  Modern Web Design
</h2>
```

# 🗁 Gradient Buttons

Gradients can make buttons more visually attractive.

Example:

```html
<button
  class="rounded-lg bg-linear-to-r from-blue-500 to-purple-600 px-6 py-3 font-semibold text-white transition hover:brightness-110"
>
  Get Started
</button>
```

You can also change gradient colors when hovering:

```html
<button
  class="rounded-lg bg-linear-to-r from-blue-500 to-purple-500 px-6 py-3 text-white transition-all hover:from-purple-500 hover:to-pink-500"
>
  Explore Now
</button>
```

# 🗁 Gradient Overlays

Gradients are frequently used as overlays on images to improve text readability.

Example:

```html
<div class="relative h-80 overflow-hidden rounded-xl">
  <img
    src="/images/mountain.jpg"
    alt="Mountain landscape"
    class="h-full w-full object-cover"
  />

  <div class="absolute inset-0 bg-linear-to-t from-black/80 via-black/20 to-transparent"></div>

  <div class="absolute bottom-0 p-6 text-white">
    <h2 class="text-2xl font-bold">Explore Nature</h2>
    <p class="mt-2">Discover beautiful destinations.</p>
  </div>
</div>
```

The gradient creates a darker area near the bottom, making the text easier to read.

# 🗁 Gradient Background Patterns

You can combine gradients with other background utilities to create decorative effects.

Example:

```html
<div
  class="rounded-2xl bg-linear-to-br from-indigo-600 via-purple-600 to-pink-500 p-10 text-white shadow-xl"
>
  <h2 class="text-3xl font-bold">Welcome Back</h2>
  <p class="mt-3">Build something amazing today.</p>
</div>
```

Multiple background layers can also be defined using arbitrary CSS values.

```html
<div
  class="bg-[linear-gradient(to_right,rgba(59,130,246,0.2)_1px,transparent_1px),linear-gradient(to_bottom,rgba(59,130,246,0.2)_1px,transparent_1px)] bg-[size:40px_40px] p-12"
>
  Grid Background
</div>
```

# 🗁 Gradient Configuration with CSS

For reusable gradients, you can define CSS custom properties and reference them from arbitrary background utilities.

```css
:root {
  --gradient-primary: linear-gradient(
    135deg,
    #2563eb,
    #7c3aed,
    #ec4899
  );
}
```

Use the variable in HTML:

```html
<div class="bg-[var(--gradient-primary)] p-10 text-white">
  Reusable Gradient
</div>
```

For gradients that should generate reusable Tailwind utilities, you can also define a custom utility:

```css
@utility bg-brand-gradient {
  background-image: linear-gradient(
    135deg,
    #2563eb,
    #7c3aed,
    #ec4899
  );
}
```

Usage:

```html
<div class="bg-brand-gradient p-10 text-white">
  Brand Gradient
</div>
```

# 🗁 Tailwind CSS v3 vs v4 Gradient Syntax

Tailwind CSS v4 introduced updated gradient utility naming.

| Purpose | Tailwind v3 | Tailwind v4 |
| --- | --- | --- |
| Left to right | `bg-gradient-to-r` | `bg-linear-to-r` |
| Right to left | `bg-gradient-to-l` | `bg-linear-to-l` |
| Bottom to top | `bg-gradient-to-t` | `bg-linear-to-t` |
| Radial gradient | Custom CSS or plugin | `bg-radial` |
| Conic gradient | Custom CSS or plugin | `bg-conic` |

For this curriculum, use the Tailwind CSS v4 syntax unless working with an existing v3 project.

# 🗁 Best Practices

* Choose gradient colors that complement the overall design.
* Maintain sufficient contrast between text and background.
* Use gradients consistently across related components.
* Avoid excessive color combinations that make interfaces visually distracting.
* Use overlays when text appears on top of images.
* Prefer reusable custom utilities or CSS variables for frequently used brand gradients.
* Use arbitrary gradient values only when standard utilities are insufficient.
* Test gradients on different screen sizes and display conditions.
* Do not rely on color alone to communicate important information.

# 🗁 Practical Exercises

**Exercise: Build a Gradient Showcase**

Create a page containing different gradient examples.

Requirements:

* Create a left-to-right linear gradient.
* Create a three-color gradient.
* Create a radial gradient.
* Create a conic gradient.
* Create gradient text.
* Create a gradient button with hover effects.
* Create an image card with a gradient overlay.
* Create a reusable custom gradient utility.

# 🗁 Key Takeaways

* Gradients create smooth transitions between colors.
* `bg-linear-to-*` controls linear gradient direction in Tailwind CSS v4.
* `from-*`, `via-*`, and `to-*` define gradient color stops.
* `bg-radial` creates radial gradients.
* `bg-conic` creates conic gradients.
* `bg-clip-text` and `text-transparent` create gradient text.
* Arbitrary values provide precise control over custom gradients.
* `@utility` allows reusable custom gradient utilities.
