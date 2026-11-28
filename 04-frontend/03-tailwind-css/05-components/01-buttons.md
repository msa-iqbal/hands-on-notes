# Tailwind CSS Buttons

Buttons are essential interactive elements in modern web applications. They allow users to perform actions such as submitting forms, navigating workflows, opening dialogs, saving information, and triggering application functionality.

Tailwind CSS provides utility classes for creating buttons with consistent styling, responsive layouts, hover effects, focus states, and interactive behavior.

This guide follows **Tailwind CSS v4**.

# 🗁 Basic Button

A basic button can be styled using background, text, padding, border-radius, and font utilities.

```html
<button class="rounded-md bg-blue-600 px-4 py-2 text-white">
  Click Me
</button>
```

Important utilities:

| Utility | Purpose |
| --- | --- |
| `bg-blue-600` | Sets the background color |
| `text-white` | Sets the text color |
| `px-4` | Adds horizontal padding |
| `py-2` | Adds vertical padding |
| `rounded-md` | Adds rounded corners |
| `font-medium` | Sets medium font weight |

# 🗁 Button Variants

A button system usually provides several visual variants to communicate different levels of importance.

**Primary Button**

Used for the main action on a page or within a component.

```html
<button class="rounded-lg bg-blue-600 px-5 py-2.5 font-semibold text-white hover:bg-blue-700">
  Save Changes
</button>
```

**Secondary Button**

Used for supporting actions.

```html
<button class="rounded-lg border border-gray-300 bg-white px-5 py-2.5 font-semibold text-gray-800 hover:bg-gray-100">
  Cancel
</button>
```

**Outline Button**

Uses a transparent background with a visible border.

```html
<button class="rounded-lg border border-blue-600 px-5 py-2.5 font-semibold text-blue-600 hover:bg-blue-50">
  Learn More
</button>
```

**Ghost Button**

Uses minimal styling and usually has no visible border.

```html
<button class="rounded-lg px-5 py-2.5 font-semibold text-gray-700 hover:bg-gray-100">
  View Details
</button>
```

**Danger Button**

Used for destructive or potentially irreversible actions.

```html
<button class="rounded-lg bg-red-600 px-5 py-2.5 font-semibold text-white hover:bg-red-700">
  Delete Account
</button>
```

**Success Button**

Used for actions associated with successful completion or confirmation.

```html
<button class="rounded-lg bg-green-600 px-5 py-2.5 font-semibold text-white hover:bg-green-700">
  Confirm
</button>
```

# 🗁 Button Sizes

A reusable button system should support multiple sizes.

```html
<!-- Small -->
<button class="rounded-md bg-blue-600 px-3 py-1.5 text-sm text-white">
  Small
</button>

<!-- Medium -->
<button class="rounded-md bg-blue-600 px-4 py-2 text-base text-white">
  Medium
</button>

<!-- Large -->
<button class="rounded-md bg-blue-600 px-6 py-3 text-lg text-white">
  Large
</button>
```

A typical size system:

| Size | Horizontal Padding | Vertical Padding | Text Size |
| --- | --- | --- | --- |
| Small | `px-3` | `py-1.5` | `text-sm` |
| Medium | `px-4` | `py-2` | `text-base` |
| Large | `px-6` | `py-3` | `text-lg` |

These values are design choices rather than mandatory standards.

# 🗁 Button States

Interactive buttons should communicate their current state clearly.

**Hover State**

Use `hover:` to change the appearance when a user points to the button with a hover-capable input.

```html
<button class="rounded-lg bg-blue-600 px-5 py-2 text-white hover:bg-blue-700">
  Hover Me
</button>
```

**Active State**

Use `active:` to style a button while it is being activated.

```html
<button class="rounded-lg bg-blue-600 px-5 py-2 text-white active:scale-95">
  Press Me
</button>
```

**Focus State**

Use `focus:` to style a button when it receives keyboard or programmatic focus.

```html
<button class="rounded-lg bg-blue-600 px-5 py-2 text-white focus:outline-2 focus:outline-offset-2 focus:outline-blue-600">
  Focus Me
</button>
```

**Disabled State**

Use `disabled:` to style a disabled button.

```html
<button
  disabled
  class="rounded-lg bg-blue-600 px-5 py-2 text-white disabled:cursor-not-allowed disabled:opacity-50"
>
  Disabled
</button>
```

The native `disabled` attribute prevents ordinary user interaction with a button.

**Combined States**

```html
<button
  class="rounded-lg bg-blue-600 px-5 py-2 text-white transition-colors hover:bg-blue-700 active:bg-blue-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600 disabled:cursor-not-allowed disabled:opacity-50"
>
  Submit
</button>
```

# 🗁 Focus and Keyboard Accessibility

Buttons should be usable through a keyboard without requiring a mouse.

Important considerations:

* Use the native `<button>` element for actions.
* Preserve a visible keyboard focus indicator.
* Use `focus-visible:` for focus styling intended primarily for keyboard navigation.
* Do not remove outlines without providing an accessible replacement.
* Provide meaningful button text or an accessible name for icon-only buttons.

Example:

```html
<button
  class="rounded-lg bg-indigo-600 px-5 py-2.5 text-white hover:bg-indigo-700 focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-indigo-600"
>
  Continue
</button>
```

# 🗁 Full-Width Buttons

Use `w-full` when a button should occupy the full width of its parent container.

```html
<button class="w-full rounded-lg bg-blue-600 px-5 py-3 font-semibold text-white hover:bg-blue-700">
  Sign In
</button>
```

A responsive full-width button can change its width at larger breakpoints:

```html
<button class="w-full rounded-lg bg-blue-600 px-5 py-3 text-white sm:w-auto">
  Get Started
</button>
```

# 🗁 Buttons with Icons

Icons can improve button clarity and help users recognize common actions.

Example:

```html
<button class="inline-flex items-center gap-2 rounded-lg bg-blue-600 px-5 py-2.5 text-white hover:bg-blue-700">
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    class="size-5"
    aria-hidden="true"
  >
    <path d="M12 5v14M5 12h14" />
  </svg>

  Add Item
</button>
```

Useful utilities:

* `inline-flex`: Places the icon and text in a flex layout.
* `items-center`: Aligns them vertically.
* `gap-2`: Adds spacing between the icon and text.
* `size-5`: Sets the icon dimensions.

For icon-only buttons, provide an accessible name:

```html
<button
  type="button"
  aria-label="Close dialog"
  class="rounded-md p-2 text-gray-600 hover:bg-gray-100 focus-visible:outline-2 focus-visible:outline-blue-600"
>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    class="size-5"
    aria-hidden="true"
  >
    <path d="m18 6-12 12M6 6l12 12" />
  </svg>
</button>
```

# 🗁 Loading Buttons

A loading button communicates that an operation is in progress.

Example:

```html
<button
  disabled
  class="inline-flex items-center gap-2 rounded-lg bg-blue-600 px-5 py-2.5 text-white opacity-70 disabled:cursor-wait"
>
  <svg
    class="size-5 animate-spin"
    xmlns="http://www.w3.org/2000/svg"
    fill="none"
    viewBox="0 0 24 24"
    aria-hidden="true"
  >
    <circle
      class="opacity-25"
      cx="12"
      cy="12"
      r="10"
      stroke="currentColor"
      stroke-width="4"
    />
    <path
      class="opacity-75"
      fill="currentColor"
      d="M4 12a8 8 0 0 1 8-8v4a4 4 0 0 0-4 4H4Z"
    />
  </svg>

  Processing...
</button>
```

The `animate-spin` utility creates a spinning animation.

In a real application, loading state should be controlled by application logic rather than permanently hardcoded.

# 🗁 Button Transitions and Animations

Tailwind provides transition utilities to make interactive changes smoother.

**Transition Colors**

```html
<button class="rounded-lg bg-blue-600 px-5 py-2.5 text-white transition-colors duration-300 hover:bg-purple-600">
  Smooth Color
</button>
```

**Transition Transform**

```html
<button class="rounded-lg bg-indigo-600 px-5 py-2.5 text-white transition-transform duration-200 hover:scale-105 active:scale-95">
  Scale Effect
</button>
```

**Transition All**

```html
<button class="rounded-lg bg-blue-600 px-5 py-2.5 text-white shadow-md transition-all duration-300 hover:-translate-y-1 hover:shadow-xl">
  Animated Button
</button>
```

Prefer specific transition utilities such as `transition-colors` or `transition-transform` when possible. They make the intended animation behavior clearer.

# 🗁 Button Groups

Button groups combine related actions into a single visual unit.

Example:

```html
<div class="inline-flex overflow-hidden rounded-lg border border-gray-300">
  <button class="bg-white px-4 py-2 text-gray-700 hover:bg-gray-100">
    Day
  </button>

  <button class="border-x border-gray-300 bg-blue-600 px-4 py-2 text-white">
    Week
  </button>

  <button class="bg-white px-4 py-2 text-gray-700 hover:bg-gray-100">
    Month
  </button>
</div>
```

Use button groups for related actions such as:

* View switching.
* Formatting controls.
* Filtering options.
* Related toolbar actions.

For mutually exclusive selections, consider using an appropriate radio-group pattern with keyboard interaction and accessible state semantics.

# 🗁 Reusable Button Component

In larger applications, repeating button styles across multiple pages makes maintenance difficult.

A reusable component centralizes styling and supports consistent variants.

Example using React and TypeScript:

```tsx
import type { ButtonHTMLAttributes } from "react";

type ButtonVariant = "primary" | "secondary" | "danger" | "outline";

type ButtonSize = "sm" | "md" | "lg";

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
}

const variants: Record<ButtonVariant, string> = {
  primary: "bg-blue-600 text-white hover:bg-blue-700",
  secondary: "bg-gray-200 text-gray-900 hover:bg-gray-300",
  danger: "bg-red-600 text-white hover:bg-red-700",
  outline: "border border-blue-600 text-blue-600 hover:bg-blue-50",
};

const sizes: Record<ButtonSize, string> = {
  sm: "px-3 py-1.5 text-sm",
  md: "px-4 py-2 text-base",
  lg: "px-6 py-3 text-lg",
};

export function Button({
  variant = "primary",
  size = "md",
  className = "",
  type = "button",
  ...props
}: ButtonProps) {
  return (
    <button
      type={type}
      className={[
        "inline-flex items-center justify-center rounded-lg font-semibold",
        "transition-colors duration-200",
        "focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600",
        "disabled:cursor-not-allowed disabled:opacity-50",
        variants[variant],
        sizes[size],
        className,
      ]
        .filter(Boolean)
        .join(" ")}
      {...props}
    />
  );
}
```

Usage:

```tsx
import { Button } from "./Button";

export default function Example() {
  return (
    <div className="flex flex-wrap gap-3">
      <Button>Save</Button>

      <Button variant="secondary">
        Cancel
      </Button>

      <Button variant="danger">
        Delete
      </Button>

      <Button variant="outline" size="lg">
        Learn More
      </Button>
    </div>
  );
}
```

Important design decisions:

* Use variants for visual differences.
* Use sizes for dimensional differences.
* Extend native button attributes to support standard HTML behavior.
* Default to `type="button"` to avoid accidental form submission.
* Allow `className` for controlled customization.
* Keep application behavior separate from visual styling.

# 🗁 Buttons vs Links

Buttons and links may look similar, but they represent different actions.

| Element | Purpose | Example |
| --- | --- | --- |
| `<button>` | Performs an action | Save, Delete, Submit |
| `<a>` | Navigates to a destination | Open page, Visit website |

Use a button for actions:

```html
<button type="button" class="rounded-lg bg-blue-600 px-5 py-2 text-white">
  Open Dialog
</button>
```

Use an anchor for navigation:

```html
<a href="/dashboard" class="inline-flex rounded-lg bg-blue-600 px-5 py-2 text-white">
  Go to Dashboard
</a>
```

Do not use a button for navigation or an anchor with a fake `href="#"` for an action.

# 🗁 Best Practices

* Use semantic `<button>` elements for interactive actions.
* Use anchors for navigation.
* Define explicit button types inside forms: `button`, `submit`, or `reset`.
* Maintain consistent variants and sizes throughout the application.
* Provide visible focus indicators for keyboard users.
* Ensure sufficient contrast between button text and its background.
* Use descriptive labels such as `Save Changes` instead of vague labels such as `Click Here`.
* Provide an accessible name for icon-only buttons.
* Use native `disabled` when an action is unavailable.
* Avoid unnecessary animations and respect reduced-motion preferences.
* Keep button responsibilities focused on one clear action.
* Use reusable components when the same button patterns appear throughout the application.

# 🗁 Practical Exercises

**Exercise: Build a Button Component Library**

Create a page showcasing a reusable button system.

Requirements:

* Create primary, secondary, outline, ghost, danger, and success buttons.
* Create small, medium, and large sizes.
* Add hover, active, focus-visible, and disabled states.
* Create full-width and icon buttons.
* Create a loading button.
* Create a button group.
* Build a reusable React button component with TypeScript variants and sizes.
* Verify keyboard accessibility and semantic HTML usage.

# 🗁 Key Takeaways

* Tailwind CSS provides utility classes for building flexible button designs.
* Button variants communicate different action priorities.
* Button sizes create consistent dimensions.
* State variants such as `hover:`, `active:`, `focus-visible:`, and `disabled:` control interactive styling.
* `transition-*` utilities create smooth visual changes.
* `inline-flex`, `items-center`, and `gap-*` help build buttons with icons.
* Reusable React components centralize button styling and behavior.
* Semantic HTML and keyboard accessibility are essential for production-ready buttons.
