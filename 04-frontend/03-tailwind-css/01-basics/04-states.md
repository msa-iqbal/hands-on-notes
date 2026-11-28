# Tailwind CSS States

State variants in Tailwind CSS allow developers to apply styles conditionally based on an element's interaction state, position in the document, attributes, or the state of related elements.

For example, you can change a button's background when a user hovers over it, highlight an input when it receives focus, or style a checkbox when it is checked.

Instead of writing separate CSS selectors and pseudo-classes, Tailwind provides state modifiers that can be combined with utility classes.

# 🗁 Understanding State Variants

A state variant is a modifier that applies a utility class only when a particular condition is satisfied.

The general syntax is:

```text
variant:utility
```

For example:

```html
<button class="bg-blue-500 hover:bg-blue-700">
  Click Me
</button>
```

Here:

* `bg-blue-500` defines the default background color.
* `hover:bg-blue-700` changes the background when the button is hovered.

You can combine multiple state variants:

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-3 text-white
         hover:bg-blue-700
         focus-visible:outline-2
         focus-visible:outline-offset-2
         focus-visible:outline-blue-600
         active:bg-blue-800"
>
  Submit
</button>
```

Each variant represents a different interaction state.

# 🗁 Hover State

The `hover:` variant applies styles when the user points to an element with a mouse or another hover-capable input.

Example:

```html
<button class="rounded-lg bg-blue-500 px-5 py-3 text-white hover:bg-blue-700">
  Hover Me
</button>
```

Common hover effects include:

**Background color**

```html
<button class="bg-gray-200 hover:bg-gray-300">
  Hover Background
</button>
```

**Text color**

```html
<a href="#" class="text-blue-600 hover:text-blue-800">
  Read More
</a>
```

**Scale transformation**

```html
<div class="transition-transform duration-200 hover:scale-105">
  Hover to enlarge
</div>
```

**Shadow**

```html
<div class="shadow-sm transition-shadow hover:shadow-lg">
  Hover to increase shadow
</div>
```

Hover effects should enhance interaction without being the only way users can discover important functionality.

# 🗁 Focus State

The `focus:` variant applies styles when an element receives keyboard or programmatic focus.

It is especially important for form controls and interactive elements.

Example:

```html
<input
  type="text"
  placeholder="Enter your name"
  class="rounded-lg border border-gray-300 px-4 py-3 focus:border-blue-500 focus:outline-none"
/>
```

When the input receives focus, its border becomes blue.

**Focus ring**

Tailwind provides ring utilities that can be used to create visible focus indicators.

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-3 text-white focus:ring-4 focus:ring-blue-300"
>
  Focus Me
</button>
```

**Focus-visible**

The `focus-visible:` variant applies styles when the browser determines that a visible focus indicator is appropriate, commonly during keyboard navigation.

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-3 text-white
         focus-visible:outline-2
         focus-visible:outline-offset-2
         focus-visible:outline-blue-600"
>
  Keyboard Accessible Button
</button>
```

`focus-visible:` is useful for providing keyboard users with a clear indication of which element is currently focused without necessarily displaying the same indicator after every pointer interaction.

Do not remove focus indicators without providing an accessible replacement.

# 🗁 Active State

The `active:` variant applies styles while an element is being activated, such as while a mouse button is pressed.

Example:

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-3 text-white hover:bg-blue-700 active:bg-blue-800"
>
  Press Me
</button>
```

Common active effects include:

* Changing background colors.
* Reducing element scale.
* Changing border colors.
* Adjusting shadows.

Example:

```html
<button class="rounded-lg bg-blue-600 px-5 py-3 text-white transition-transform active:scale-95">
  Press Me
</button>
```

The active state provides immediate visual feedback during interaction.

# 🗁 Disabled State

The `disabled:` variant applies styles when a form control or button is disabled.

Example:

```html
<button
  disabled
  class="rounded-lg bg-blue-600 px-5 py-3 text-white disabled:cursor-not-allowed disabled:opacity-50"
>
  Submit
</button>
```

Common disabled utilities:

| Utility | Purpose |
| --- | --- |
| `disabled:opacity-50` | Reduce opacity |
| `disabled:cursor-not-allowed` | Change cursor |
| `disabled:bg-gray-400` | Change background |
| `disabled:text-gray-200` | Change text color |

A disabled button cannot be activated through normal user interaction.

For controls that should remain focusable but unavailable for interaction, consider whether `aria-disabled="true"` is more appropriate. Unlike the native `disabled` attribute, `aria-disabled` does not automatically prevent interaction, so application logic must enforce the disabled behavior.

# 🗁 Checked State

The `checked:` variant applies styles when a checkbox or radio input is checked.

Example:

```html
<label class="flex items-center gap-3">
  <input
    type="checkbox"
    class="size-5 accent-blue-600"
    checked
  />

  <span>Accept the terms</span>
</label>
```

You can also use `checked:` to customize the appearance of supported form controls.

```html
<input
  type="checkbox"
  class="size-5 appearance-none rounded border border-gray-400 checked:border-blue-600 checked:bg-blue-600"
/>
```

The checkbox starts unchecked and receives the specified border and background when checked.

# 🗁 Form Validation States

Tailwind provides variants for common form validation states.

**Required**

The `required:` variant applies styles to controls that have the `required` attribute.

```html
<input
  type="email"
  required
  class="rounded-lg border border-gray-300 px-4 py-3 required:border-blue-500"
/>
```

**Invalid**

The `invalid:` variant applies styles when a form control is considered invalid by browser validation.

```html
<input
  type="email"
  required
  placeholder="Enter your email"
  class="rounded-lg border border-gray-300 px-4 py-3 invalid:border-red-500"
/>
```

**Valid**

The `valid:` variant applies styles when the control satisfies its validation constraints.

```html
<input
  type="email"
  required
  placeholder="Enter your email"
  class="rounded-lg border border-gray-300 px-4 py-3 valid:border-green-500"
/>
```

**Placeholder**

The `placeholder:` variant styles placeholder text.

```html
<input
  type="text"
  placeholder="Your name"
  class="rounded-lg border border-gray-300 px-4 py-3 placeholder:text-gray-400"
/>
```

These variants are useful for building forms with visual validation feedback.

# 🗁 First and Last Child States

Tailwind provides structural variants for selecting elements according to their position among siblings.

**First child**

The `first:` variant targets the first child.

```html
<ul>
  <li class="border-b py-3 first:pt-0">Item One</li>
  <li class="border-b py-3 first:pt-0">Item Two</li>
  <li class="border-b py-3 first:pt-0">Item Three</li>
</ul>
```

**Last child**

The `last:` variant targets the last child.

```html
<ul>
  <li class="border-b py-3 last:border-b-0">Item One</li>
  <li class="border-b py-3 last:border-b-0">Item Two</li>
  <li class="border-b py-3 last:border-b-0">Item Three</li>
</ul>
```

**Odd and even children**

The `odd:` and `even:` variants are useful for alternating styles.

```html
<table class="w-full">
  <tbody>
    <tr class="odd:bg-gray-100 even:bg-white">
      <td class="p-3">Row One</td>
    </tr>

    <tr class="odd:bg-gray-100 even:bg-white">
      <td class="p-3">Row Two</td>
    </tr>

    <tr class="odd:bg-gray-100 even:bg-white">
      <td class="p-3">Row Three</td>
    </tr>
  </tbody>
</table>
```

Other useful structural variants include:

| Variant | Purpose |
| --- | --- |
| `first:` | First child |
| `last:` | Last child |
| `only:` | Only child |
| `odd:` | Odd-numbered children |
| `even:` | Even-numbered children |
| `first-of-type:` | First element of its type |
| `last-of-type:` | Last element of its type |
| `empty:` | Element with no children |

# 🗁 Group State

The `group` utility allows a child element to respond to the state of its parent.

This is useful when hovering over a card should change the appearance of its title, image, or other nested elements.

Example:

```html
<article class="group rounded-xl border p-5 transition-shadow hover:shadow-lg">
  <h2 class="text-lg font-semibold text-gray-900 group-hover:text-blue-600">
    Product Title
  </h2>

  <p class="mt-2 text-gray-600">
    Product description.
  </p>

  <span class="mt-4 inline-block text-blue-600 opacity-0 transition-opacity group-hover:opacity-100">
    View Details
  </span>
</article>
```

Here:

* `group` marks the parent as a group.
* `group-hover:` allows descendants to respond to the parent's hover state.
* The title changes color when the card is hovered.
* The details link becomes visible when the card is hovered.

**Named groups**

Named groups help distinguish between different parent groups in nested layouts.

```html
<div class="group/card rounded-xl border p-5">
  <div class="group/title">
    <h2 class="group-hover/card:text-blue-600">
      Product Title
    </h2>
  </div>
</div>
```

The `group/card` parent defines a named group, and `group-hover/card:` targets that specific group.

This is helpful when nested components contain multiple interactive groups.

# 🗁 Peer State

The `peer` utility allows an element to respond to the state of a preceding sibling.

Unlike `group`, which uses a parent-child relationship, `peer` works through sibling relationships.

Example:

```html
<div>
  <input
    type="checkbox"
    id="terms"
    class="peer sr-only"
  />

  <label
    for="terms"
    class="cursor-pointer rounded-lg border p-4 peer-checked:border-blue-600 peer-checked:bg-blue-50"
  >
    Accept the terms and conditions
  </label>
</div>
```

When the checkbox is checked, the label receives the corresponding styles.

Important characteristics:

* The peer element must precede the element using the `peer-*` variant.
* The elements must share the relevant parent context.
* The relationship is based on CSS sibling selectors.

**Named peers**

Named peers help distinguish between multiple peer elements.

```html
<div>
  <input
    type="radio"
    name="plan"
    id="basic"
    class="peer/basic sr-only"
  />

  <label
    for="basic"
    class="rounded-lg border p-4 peer-checked/basic:border-blue-600"
  >
    Basic Plan
  </label>
</div>
```

# 🗁 Has Variant

The `has-*` variant allows an element to be styled based on whether it contains a descendant or related element matching a particular selector.

It is based on the CSS `:has()` pseudo-class.

Example:

```html
<label class="flex items-center gap-3 rounded-lg border p-4 has-checked:border-blue-600 has-checked:bg-blue-50">
  <input type="checkbox" />

  <span>Enable notifications</span>
</label>
```

When the checkbox inside the label is checked, the label receives the corresponding styles.

Another example:

```html
<div class="border p-4 has-[input:invalid]:border-red-500">
  <input type="email" required placeholder="Email address" />
</div>
```

This allows a parent container to respond to the validation state of a nested input.

# 🗁 ARIA and Data Attribute Variants

Tailwind can also style elements based on accessibility attributes and custom data attributes.

**ARIA variants**

ARIA attributes communicate accessibility-related states and properties.

For example:

```html
<button
  aria-pressed="true"
  class="rounded-lg bg-gray-200 px-4 py-2 aria-pressed:bg-blue-600 aria-pressed:text-white"
>
  Toggle
</button>
```

The `aria-pressed:` variant applies styles when the attribute has the corresponding value.

**Data attribute variants**

Data attributes are useful for exposing application-specific state to CSS.

```html
<div
  data-state="open"
  class="rounded-lg border p-4 data-[state=open]:border-blue-600"
>
  Dropdown content
</div>
```

The `data-[state=open]:` variant applies when the element has `data-state="open"`.

This pattern is common in component libraries where JavaScript controls component state and data attributes expose that state to styling.

# 🗁 Dark Mode State

Tailwind provides the `dark:` variant for styling elements in dark mode.

Example:

```html
<div class="bg-white p-6 text-gray-900 dark:bg-gray-900 dark:text-white">
  Dark mode content
</div>
```

The behavior depends on the dark mode configuration.

In Tailwind CSS v4, the default dark variant follows the user's `prefers-color-scheme` preference.

For class-based dark mode, configure a custom variant:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Now applying the `dark` class to an ancestor enables dark-mode styles for its descendants.

```html
<div class="dark">
  <div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-white">
    Class-based dark mode
  </div>
</div>
```

# 🗁 Combining Multiple State Variants

Tailwind allows multiple variants to be combined on a single utility.

For example:

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-3 text-white
         hover:bg-blue-700
         focus-visible:outline-2
         focus-visible:outline-offset-2
         active:scale-95
         disabled:cursor-not-allowed
         disabled:opacity-50"
>
  Submit
</button>
```

You can also combine responsive and state variants.

```html
<button class="w-full bg-blue-600 px-4 py-3 text-white hover:bg-blue-700 md:w-auto">
  Continue
</button>
```

This creates a full-width button on smaller screens and an automatically sized button from the medium breakpoint upward.

# 🗁 Transition Utilities for State Changes

State variants can be combined with transition utilities to make visual changes smoother.

Example:

```html
<button class="rounded-lg bg-blue-600 px-5 py-3 text-white transition-colors duration-300 hover:bg-blue-800">
  Smooth Hover
</button>
```

Common transition utilities:

| Utility | Purpose |
| --- | --- |
| `transition` | Transition common properties |
| `transition-colors` | Transition color-related properties |
| `transition-opacity` | Transition opacity |
| `transition-transform` | Transition transforms |
| `transition-shadow` | Transition shadows |
| `duration-150` | 150ms transition duration |
| `duration-300` | 300ms transition duration |
| `ease-in` | Ease-in timing function |
| `ease-out` | Ease-out timing function |
| `ease-in-out` | Ease-in-out timing function |

Example with a card:

```html
<article class="rounded-xl border p-6 shadow-sm transition-all duration-300 hover:-translate-y-1 hover:shadow-lg">
  <h2 class="text-xl font-semibold">
    Interactive Card
  </h2>

  <p class="mt-2 text-gray-600">
    A card with smooth hover feedback.
  </p>
</article>
```

For accessibility, consider reduced-motion preferences when adding substantial animations.

```html
<div class="transition-transform motion-reduce:transition-none hover:scale-105">
  Motion-aware component
</div>
```

# 🗁 Practical Example: Interactive Login Form

The following example combines several state variants in a realistic form.

```html
<form class="mx-auto max-w-md space-y-5 rounded-xl border bg-white p-6 shadow-lg">
  <div>
    <label for="email" class="mb-2 block font-medium text-gray-700">
      Email Address
    </label>

    <input
      id="email"
      type="email"
      required
      placeholder="you@example.com"
      class="w-full rounded-lg border border-gray-300 px-4 py-3
             placeholder:text-gray-400
             focus:border-blue-500
             focus:outline-none
             focus:ring-2
             focus:ring-blue-100
             invalid:border-red-500"
    />
  </div>

  <div>
    <label for="password" class="mb-2 block font-medium text-gray-700">
      Password
    </label>

    <input
      id="password"
      type="password"
      required
      placeholder="Enter your password"
      class="w-full rounded-lg border border-gray-300 px-4 py-3
             focus:border-blue-500
             focus:outline-none
             focus:ring-2
             focus:ring-blue-100"
    />
  </div>

  <label class="flex items-center gap-3">
    <input
      type="checkbox"
      class="size-4 accent-blue-600"
    />

    <span class="text-sm text-gray-600">
      Remember me
    </span>
  </label>

  <button
    type="submit"
    class="w-full rounded-lg bg-blue-600 px-4 py-3 font-semibold text-white
           transition-colors
           hover:bg-blue-700
           active:bg-blue-800
           focus-visible:outline-2
           focus-visible:outline-offset-2
           focus-visible:outline-blue-600"
  >
    Sign In
  </button>
</form>
```

This example demonstrates:

* `focus:` for input focus.
* `focus:ring-2` for a visible focus ring.
* `invalid:` for invalid email input.
* `placeholder:` for placeholder styling.
* `hover:` for button hover feedback.
* `active:` for button activation.
* `focus-visible:` for keyboard-visible focus.

The example provides browser-level visual validation. A production login form still needs application-level validation, authentication logic, and appropriate error handling.

# 🗁 Best Practices

* Provide visible keyboard focus indicators.
* Do not rely exclusively on hover for important interactions.
* Use `focus-visible:` when appropriate for keyboard navigation.
* Use `disabled:` for native disabled controls.
* Prefer `group` for parent-to-child interaction states.
* Use `peer` for preceding sibling relationships.
* Use named groups and peers when nested relationships become complex.
* Use ARIA attributes for accessibility semantics, not merely visual styling.
* Use data attributes to expose meaningful application state.
* Combine state variants with transitions when they improve usability.
* Respect reduced-motion preferences.
* Keep interactive behavior accessible to keyboard and assistive technology users.

# 🗁 Official Documentation

* [Hover, Focus, and Other States](https://tailwindcss.com/docs/hover-focus-and-other-states)
* [Styling with Pseudo-Classes](https://tailwindcss.com/docs/hover-focus-and-other-states#pseudo-classes)
* [Styling with Pseudo-Elements](https://tailwindcss.com/docs/hover-focus-and-other-states#pseudo-elements)
* [Styling Based on Parent State](https://tailwindcss.com/docs/hover-focus-and-other-states#styling-based-on-parent-state)
* [Styling Based on Sibling State](https://tailwindcss.com/docs/hover-focus-and-other-states#styling-based-on-sibling-state)
* [Dark Mode](https://tailwindcss.com/docs/dark-mode)
* [Transition Property](https://tailwindcss.com/docs/transition-property)

# 🗁 Key Takeaways

* State variants apply utility classes when specific conditions are satisfied.
* `hover:`, `focus:`, `focus-visible:`, and `active:` handle common interaction states.
* `disabled:`, `checked:`, `valid:`, and `invalid:` support form controls.
* `first:`, `last:`, `odd:`, and `even:` handle structural states.
* `group-*` allows descendants to respond to parent states.
* `peer-*` allows following siblings to respond to preceding sibling states.
* `has-*` allows elements to respond to matching descendants or related elements.
* ARIA and data attribute variants connect application state with visual styling.
* State variants can be combined with responsive modifiers and transition utilities.
