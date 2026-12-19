# Tailwind CSS Flexbox

Flexbox (Flexible Box Layout) is a CSS layout model designed to arrange elements in one-dimensional layouts.

It allows developers to align, distribute, reorder, and resize elements within a container, either horizontally or vertically.

Tailwind CSS provides utility classes for controlling Flexbox properties without writing traditional CSS declarations.

Flexbox is particularly useful for:

* Navigation bars.
* Headers and footers.
* Button groups.
* Card layouts.
* Form layouts.
* Centering content.
* Responsive component arrangements.

# 🗁 Understanding Flexbox

Flexbox works through two main concepts:

* **Flex container:** The parent element that establishes a Flexbox formatting context.
* **Flex items:** The direct children of the flex container.

To create a Flexbox layout, apply the `flex` utility to the parent element.

```html
<div class="flex">
  <div>Item One</div>
  <div>Item Two</div>
  <div>Item Three</div>
</div>
```

This generates a Flexbox layout where the direct children are arranged horizontally by default.

The equivalent CSS is:

```css
.container {
  display: flex;
}
```

# 🗁 Flex Direction

The `flex-direction` property controls the direction in which flex items are arranged.

Tailwind provides four utilities:

| Utility | CSS value | Behavior |
| --- | --- | --- |
| `flex-row` | `row` | Left to right in a typical LTR layout |
| `flex-row-reverse` | `row-reverse` | Reverse horizontal direction |
| `flex-col` | `column` | Top to bottom |
| `flex-col-reverse` | `column-reverse` | Reverse vertical direction |

**Horizontal layout**

```html
<div class="flex flex-row gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-100 p-4">Two</div>
  <div class="bg-blue-100 p-4">Three</div>
</div>
```

**Vertical layout**

```html
<div class="flex flex-col gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-100 p-4">Two</div>
  <div class="bg-blue-100 p-4">Three</div>
</div>
```

**Reverse direction**

```html
<div class="flex flex-row-reverse gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-100 p-4">Two</div>
  <div class="bg-blue-100 p-4">Three</div>
</div>
```

Flex direction is especially useful when changing layouts responsively.

```html
<div class="flex flex-col gap-4 md:flex-row">
  <aside>Sidebar</aside>
  <main>Main content</main>
</div>
```

The elements are stacked on smaller screens and arranged horizontally from the medium breakpoint upward.

# 🗁 Justify Content

The `justify-content` property controls how flex items are distributed along the main axis.

Tailwind provides these utilities:

| Utility | CSS value | Behavior |
| --- | --- | --- |
| `justify-start` | `flex-start` | Align items at the start |
| `justify-end` | `flex-end` | Align items at the end |
| `justify-center` | `center` | Center items |
| `justify-between` | `space-between` | Space between items |
| `justify-around` | `space-around` | Space around items |
| `justify-evenly` | `space-evenly` | Equal spacing |

**Start alignment**

```html
<div class="flex justify-start gap-4">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

**Center alignment**

```html
<div class="flex justify-center gap-4">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

**Space between**

```html
<div class="flex justify-between">
  <div>Logo</div>
  <div>Navigation</div>
  <div>Profile</div>
</div>
```

**Space evenly**

```html
<div class="flex justify-evenly">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

The main axis depends on `flex-direction`.

For `flex-row`, the main axis is horizontal. For `flex-col`, the main axis is vertical.

# 🗁 Align Items

The `align-items` property controls the alignment of flex items along the cross axis.

Tailwind provides:

| Utility | CSS value | Behavior |
| --- | --- | --- |
| `items-start` | `flex-start` | Align at the cross-axis start |
| `items-end` | `flex-end` | Align at the cross-axis end |
| `items-center` | `center` | Center items |
| `items-baseline` | `baseline` | Align text baselines |
| `items-stretch` | `stretch` | Stretch items |

**Center alignment**

```html
<div class="flex h-32 items-center gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-100 p-8">Two</div>
  <div class="bg-blue-100 p-6">Three</div>
</div>
```

The items are vertically centered in a horizontal Flexbox layout.

**Stretch alignment**

```html
<div class="flex h-40 items-stretch gap-4">
  <div class="flex-1 bg-blue-100">One</div>
  <div class="flex-1 bg-blue-200">Two</div>
  <div class="flex-1 bg-blue-300">Three</div>
</div>
```

The items stretch along the cross axis when their sizes permit it.

# 🗁 Align Content

The `align-content` property controls the distribution of multiple flex lines along the cross axis when wrapping is enabled.

Unlike `align-items`, which aligns individual items within a line, `align-content` distributes the lines themselves.

Common Tailwind utilities include:

| Utility | CSS value |
| --- | --- |
| `content-normal` | `normal` |
| `content-center` | `center` |
| `content-start` | `flex-start` |
| `content-end` | `flex-end` |
| `content-between` | `space-between` |
| `content-around` | `space-around` |
| `content-evenly` | `space-evenly` |
| `content-baseline` | `baseline` |
| `content-stretch` | `stretch` |

Example:

```html
<div class="flex h-64 flex-wrap content-center gap-4">
  <div class="w-32 bg-blue-100 p-4">One</div>
  <div class="w-32 bg-blue-200 p-4">Two</div>
  <div class="w-32 bg-blue-300 p-4">Three</div>
  <div class="w-32 bg-blue-400 p-4">Four</div>
</div>
```

This distributes the wrapped flex lines around the center of the container.

For a single flex line, `align-content` generally has no visible effect.

# 🗁 Flex Wrap

By default, flex items try to remain on one line.

The `flex-wrap` property controls whether items can move onto additional lines.

Tailwind provides:

| Utility | CSS value | Behavior |
| --- | --- | --- |
| `flex-nowrap` | `nowrap` | Keep items on one line |
| `flex-wrap` | `wrap` | Allow items to wrap |
| `flex-wrap-reverse` | `wrap-reverse` | Wrap in reverse cross-axis direction |

**Wrapping items**

```html
<div class="flex flex-wrap gap-4">
  <div class="w-40 bg-blue-100 p-4">Item One</div>
  <div class="w-40 bg-blue-200 p-4">Item Two</div>
  <div class="w-40 bg-blue-300 p-4">Item Three</div>
  <div class="w-40 bg-blue-400 p-4">Item Four</div>
</div>
```

When there is insufficient horizontal space, the items move to another line.

**Prevent wrapping**

```html
<div class="flex flex-nowrap gap-4 overflow-x-auto">
  <div class="w-40 shrink-0 bg-blue-100 p-4">One</div>
  <div class="w-40 shrink-0 bg-blue-200 p-4">Two</div>
  <div class="w-40 shrink-0 bg-blue-300 p-4">Three</div>
</div>
```

This pattern is useful for horizontally scrollable lists.

# 🗁 Gap Utilities

Gap utilities control spacing between flex items.

```html
<div class="flex gap-4">
  <div class="bg-blue-100 p-4">One</div>
  <div class="bg-blue-100 p-4">Two</div>
  <div class="bg-blue-100 p-4">Three</div>
</div>
```

Common gap utilities:

| Utility | Purpose |
| --- | --- |
| `gap-2` | Gap in both directions |
| `gap-4` | Gap in both directions |
| `gap-6` | Gap in both directions |
| `gap-x-4` | Column gap |
| `gap-y-4` | Row gap |

When using wrapped Flexbox layouts, `gap-x-*` and `gap-y-*` allow independent control of horizontal and vertical spacing.

# 🗁 Flex Grow and Shrink

Flexbox allows items to grow or shrink to use available space.

Tailwind provides utilities for controlling these behaviors.

**Flex grow**

The `grow` utility allows an item to grow and occupy available space.

```html
<div class="flex gap-4">
  <div class="w-32 bg-blue-100 p-4">Sidebar</div>

  <div class="grow bg-blue-200 p-4">
    Main content expands
  </div>
</div>
```

The main content occupies the remaining available space.

**Prevent growing**

```html
<div class="flex">
  <div class="grow-0 w-40 bg-blue-100 p-4">
    Fixed-size item
  </div>

  <div class="grow bg-blue-200 p-4">
    Flexible item
  </div>
</div>
```

**Flex shrink**

By default, flex items can shrink when the container does not have enough space.

```html
<div class="flex w-64 gap-2">
  <div class="w-64 bg-blue-100 p-4">
    Item One
  </div>

  <div class="w-64 bg-blue-200 p-4">
    Item Two
  </div>
</div>
```

The items may shrink to fit the available space.

Use `shrink-0` to prevent an item from shrinking:

```html
<div class="flex w-64 gap-2">
  <div class="w-64 shrink-0 bg-blue-100 p-4">
    Item One
  </div>

  <div class="min-w-0 bg-blue-200 p-4">
    Item Two
  </div>
</div>
```

Common utilities:

| Utility | Purpose |
| --- | --- |
| `grow` | Allow an item to grow |
| `grow-0` | Prevent growing |
| `shrink` | Allow an item to shrink |
| `shrink-0` | Prevent shrinking |

# 🗁 Flex Basis

The `flex-basis` property defines an item's initial main size before remaining space is distributed.

Tailwind provides utilities such as:

* `basis-0`
* `basis-auto`
* `basis-full`
* `basis-1/2`
* `basis-1/3`
* `basis-1/4`

Example:

```html
<div class="flex flex-wrap gap-4">
  <div class="basis-full bg-blue-100 p-4">
    Full-width item
  </div>

  <div class="basis-1/2 bg-blue-200 p-4">
    Half-width basis
  </div>

  <div class="basis-1/2 bg-blue-300 p-4">
    Half-width basis
  </div>
</div>
```

Flex basis is especially useful when creating flexible columns.

# 🗁 Flex Shorthand Utilities

Tailwind provides shorthand utilities that combine several Flexbox properties.

| Utility | CSS shorthand | Purpose |
| --- | --- | --- |
| `flex-1` | `flex: 1` | Grow and shrink with a zero basis |
| `flex-auto` | `flex: auto` | Grow and shrink with an automatic basis |
| `flex-initial` | `flex: 0 auto` | Allow shrinking without growing |
| `flex-none` | `flex: none` | Prevent growing and shrinking |

Example:

```html
<div class="flex gap-4">
  <aside class="flex-none w-48 bg-blue-100 p-4">
    Sidebar
  </aside>

  <main class="flex-1 bg-blue-200 p-4">
    Main content
  </main>
</div>
```

The sidebar retains its defined width while the main content occupies the remaining available space.

# 🗁 Align Self

The `align-self` property allows an individual flex item to override the container's `align-items` setting.

Tailwind provides:

| Utility | CSS value |
| --- | --- |
| `self-auto` | `auto` |
| `self-start` | `flex-start` |
| `self-end` | `flex-end` |
| `self-center` | `center` |
| `self-stretch` | `stretch` |
| `self-baseline` | `baseline` |

Example:

```html
<div class="flex h-40 items-start gap-4 bg-gray-100">
  <div class="bg-blue-100 p-4">Start</div>

  <div class="self-center bg-blue-200 p-4">
    Center
  </div>

  <div class="self-end bg-blue-300 p-4">
    End
  </div>
</div>
```

Each item can have a different cross-axis alignment.

# 🗁 Order Utilities

The `order` property controls the visual order of flex items.

Tailwind provides utilities such as:

* `order-first`
* `order-last`
* `order-none`
* `order-1`
* `order-2`
* `order-3`

Example:

```html
<div class="flex gap-4">
  <div class="order-3 bg-blue-100 p-4">One</div>
  <div class="order-1 bg-blue-200 p-4">Two</div>
  <div class="order-2 bg-blue-300 p-4">Three</div>
</div>
```

The visual order becomes:

* Two.
* Three.
* One.

Order utilities change visual presentation, not the underlying DOM order or keyboard reading order. Avoid using them to create a confusing experience for keyboard and assistive technology users.

# 🗁 Centering Elements with Flexbox

One of the most common Flexbox use cases is centering content horizontally and vertically.

Tailwind makes this straightforward.

```html
<div class="flex min-h-screen items-center justify-center">
  <div class="rounded-xl bg-blue-600 p-8 text-white">
    Perfectly Centered Content
  </div>
</div>
```

Explanation:

* `flex` creates a Flexbox container.
* `min-h-screen` provides at least the viewport height.
* `items-center` centers items along the cross axis.
* `justify-center` centers items along the main axis.

This pattern is useful for:

* Login screens.
* Loading screens.
* Empty states.
* Modal content.
* Landing page hero sections.

# 🗁 Common Flexbox Layout Patterns

**Navigation bar**

```html
<header class="flex items-center justify-between border-b px-6 py-4">
  <a href="/" class="text-xl font-bold">
    MyWebsite
  </a>

  <nav class="flex items-center gap-6">
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
  </nav>

  <button class="rounded-lg bg-blue-600 px-4 py-2 text-white">
    Sign In
  </button>
</header>
```

**Sidebar layout**

```html
<div class="flex min-h-screen">
  <aside class="w-64 shrink-0 bg-gray-900 p-6 text-white">
    Sidebar
  </aside>

  <main class="min-w-0 flex-1 p-8">
    Main content
  </main>
</div>
```

`min-w-0` allows the main content to shrink below its automatic minimum size, which can prevent long content from forcing the layout wider than its container.

**Card with footer pushed to the bottom**

```html
<article class="flex min-h-72 flex-col rounded-xl border p-5">
  <h2 class="text-xl font-bold">Product Card</h2>

  <p class="mt-3 text-gray-600">
    Product description goes here.
  </p>

  <div class="mt-auto pt-5">
    <button class="w-full rounded-lg bg-blue-600 p-3 text-white">
      View Product
    </button>
  </div>
</article>
```

The `mt-auto` utility consumes available vertical space and pushes the button toward the bottom of the card.

**Responsive layout**

```html
<div class="flex flex-col gap-6 md:flex-row">
  <aside class="w-full rounded-lg bg-gray-100 p-6 md:w-64">
    Sidebar
  </aside>

  <main class="min-w-0 flex-1 rounded-lg bg-blue-50 p-6">
    Main content
  </main>
</div>
```

This layout stacks vertically on smaller screens and becomes horizontal on medium and larger screens.

# 🗁 Flexbox vs Grid

Flexbox and CSS Grid are both powerful layout systems, but they solve different problems.

| Feature | Flexbox | Grid |
| --- | --- | --- |
| Layout dimension | One-dimensional | Two-dimensional |
| Primary direction | Row or column | Rows and columns |
| Item alignment | Excellent | Excellent |
| Space distribution | Along one main axis | Across two dimensions |
| Typical use | Navigation, toolbars, components | Page layouts, dashboards, galleries |
| Wrapping | Supported | Grid placement controls layout |

Use Flexbox when the layout primarily follows one direction.

Use Grid when you need control over rows and columns simultaneously.

They can also be combined within the same application.

# 🗁 Common Flexbox Problems

**Items are shrinking unexpectedly**

Flex items can shrink by default.

Use `shrink-0` when an item must preserve its size.

```html
<div class="flex">
  <img
    src="/images/avatar.jpg"
    alt="Avatar"
    class="size-16 shrink-0 rounded-full"
  />

  <div class="min-w-0">
    <h2 class="font-bold">User Name</h2>
    <p class="truncate text-gray-600">
      A long description that should not expand the layout.
    </p>
  </div>
</div>
```

**Content overflows its container**

Flex items have an automatic minimum size that can prevent them from shrinking sufficiently.

Use `min-w-0` where appropriate.

```html
<div class="flex">
  <aside class="w-48 shrink-0">Sidebar</aside>

  <main class="min-w-0 flex-1 overflow-auto">
    Main content
  </main>
</div>
```

**Vertical centering does not work**

The container needs sufficient cross-axis space.

For example:

```html
<div class="flex min-h-screen items-center justify-center">
  Centered content
</div>
```

**Items do not wrap**

Use `flex-wrap` instead of the default `flex-nowrap`.

```html
<div class="flex flex-wrap gap-4">
  <div class="w-40">One</div>
  <div class="w-40">Two</div>
  <div class="w-40">Three</div>
</div>
```

**Spacing behaves unexpectedly**

Remember that `justify-*` distributes available space along the main axis, while `items-*` controls alignment along the cross axis.

Understanding the main and cross axes makes Flexbox debugging much easier.

# 🗁 Best Practices

* Use `flex` to establish a Flexbox container.
* Choose `flex-row` or `flex-col` according to the layout direction.
* Use `justify-*` for main-axis distribution.
* Use `items-*` for cross-axis alignment.
* Use `gap-*` instead of unnecessary margins between flex items.
* Use `flex-1` for elements that should occupy remaining space.
* Use `shrink-0` for elements that must retain their dimensions.
* Use `min-w-0` when flexible content needs to shrink below its intrinsic minimum width.
* Use responsive modifiers to adapt layouts to different screen sizes.
* Prefer Grid for layouts that require coordinated rows and columns.
* Preserve meaningful DOM order for accessibility.
* Avoid excessive nesting of Flexbox containers when a simpler structure is sufficient.

# 🗁 Practical Exercise

Build a responsive dashboard layout using Flexbox.

Requirements:

* Create a sidebar and main content area.
* Keep the sidebar fixed in width.
* Allow the main content to occupy the remaining space.
* Center a welcome message vertically and horizontally inside a section.
* Build a navigation bar using `justify-between`.
* Create a card with its action button aligned at the bottom.
* On smaller screens, stack the sidebar and main content vertically.

Suggested structure:

```html
<div class="flex min-h-screen flex-col md:flex-row">
  <aside class="bg-gray-900 p-6 text-white md:w-64 md:shrink-0">
    <h2 class="text-xl font-bold">Dashboard</h2>

    <nav class="mt-6 flex flex-col gap-4">
      <a href="#">Overview</a>
      <a href="#">Projects</a>
      <a href="#">Settings</a>
    </nav>
  </aside>

  <main class="min-w-0 flex-1 p-6">
    <header class="flex items-center justify-between">
      <h1 class="text-2xl font-bold">Welcome Back</h1>
      <button class="rounded-lg bg-blue-600 px-4 py-2 text-white">
        Profile
      </button>
    </header>

    <section class="mt-8 flex min-h-64 items-center justify-center rounded-xl bg-gray-100">
      <p class="text-xl font-semibold">
        Dashboard Content
      </p>
    </section>
  </main>
</div>
```

Experiment with different Flexbox utilities and observe how the layout changes.

# 🗁 Official Documentation

* [Flexbox and Grid](https://tailwindcss.com/docs/display)
* [Flex Direction](https://tailwindcss.com/docs/flex-direction)
* [Flex Wrap](https://tailwindcss.com/docs/flex-wrap)
* [Flex](https://tailwindcss.com/docs/flex)
* [Flex Grow](https://tailwindcss.com/docs/flex-grow)
* [Flex Shrink](https://tailwindcss.com/docs/flex-shrink)
* [Flex Basis](https://tailwindcss.com/docs/flex-basis)
* [Justify Content](https://tailwindcss.com/docs/justify-content)
* [Align Items](https://tailwindcss.com/docs/align-items)
* [Gap](https://tailwindcss.com/docs/gap)

# 🗁 Key Takeaways

* Flexbox is a one-dimensional CSS layout model.
* `flex` creates a Flexbox container.
* `flex-row` and `flex-col` control the main axis direction.
* `justify-*` controls main-axis distribution.
* `items-*` controls cross-axis alignment.
* `flex-wrap` allows items to move onto additional lines.
* `grow`, `shrink`, and `basis` control how items use available space.
* `flex-1` is useful for distributing remaining space.
* `min-w-0` helps flexible content shrink when necessary.
* Flexbox is ideal for navigation, toolbars, component layouts, and one-dimensional arrangements.
