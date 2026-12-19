# Tailwind CSS Colors

Color is one of the most important elements of user interface design. It communicates meaning, establishes visual hierarchy, creates brand identity, and helps users understand interactive elements.

Tailwind CSS provides utility classes for applying colors to text, backgrounds, borders, outlines, rings, shadows, and other interface elements.

Tailwind CSS v4 also introduces a CSS-first theme configuration system that allows developers to define reusable color tokens.

This document focuses on color utilities and customization in **Tailwind CSS v4**.

# 🗁 Understanding the Tailwind Color System

Tailwind provides a predefined color palette containing multiple color families and shade levels.

Common color families include:

* Red
* Orange
* Amber
* Yellow
* Lime
* Green
* Emerald
* Teal
* Cyan
* Sky
* Blue
* Indigo
* Violet
* Purple
* Fuchsia
* Pink
* Rose
* Slate
* Gray
* Zinc
* Neutral
* Stone

Each color family generally contains shades ranging from 50 to 950.

Example:

```html
<div class="space-y-2">
  <p class="text-blue-50">Blue 50</p>
  <p class="text-blue-100">Blue 100</p>
  <p class="text-blue-200">Blue 200</p>
  <p class="text-blue-300">Blue 300</p>
  <p class="text-blue-400">Blue 400</p>
  <p class="text-blue-500">Blue 500</p>
  <p class="text-blue-600">Blue 600</p>
  <p class="text-blue-700">Blue 700</p>
  <p class="text-blue-800">Blue 800</p>
  <p class="text-blue-900">Blue 900</p>
  <p class="text-blue-950">Blue 950</p>
</div>
```

Lower shade numbers are generally lighter, while higher shade numbers are generally darker.

# 🗁 Color Utility Naming Convention

Tailwind color utilities follow a consistent naming pattern.

```text
{property}-{color}-{shade}
```

Examples:

```text
text-blue-600
bg-green-500
border-gray-300
ring-indigo-500
```

The property determines where the color is applied.

The color and shade determine the actual color value.

Some utilities use different naming patterns, particularly when applying arbitrary values or theme variables.

# 🗁 Text Colors

The `text-*` utilities control the foreground color of text.

Example:

```html
<div class="space-y-3">
  <h1 class="text-3xl font-bold text-blue-700">
    Welcome
  </h1>

  <p class="text-gray-600">
    This is a description with gray text.
  </p>

  <p class="text-green-600">
    Operation completed successfully.
  </p>

  <p class="text-red-600">
    Something went wrong.
  </p>
</div>
```

Common use cases:

* Primary headings
* Supporting text
* Error messages
* Success messages
* Navigation links
* Labels and descriptions

# 🗁 Background Colors

The `bg-*` utilities control the background color of an element.

Example:

```html
<div class="space-y-4">
  <div class="rounded-lg bg-blue-500 p-4 text-white">
    Primary background
  </div>

  <div class="rounded-lg bg-green-500 p-4 text-white">
    Success background
  </div>

  <div class="rounded-lg bg-red-500 p-4 text-white">
    Danger background
  </div>

  <div class="rounded-lg bg-gray-100 p-4 text-gray-900">
    Light background
  </div>
</div>
```

Background colors are commonly used for:

* Buttons
* Cards
* Navigation bars
* Page sections
* Alerts
* Badges
* Modals

# 🗁 Border Colors

The `border-*` utilities control the color of element borders.

Example:

```html
<div class="space-y-4">
  <div class="rounded-lg border-2 border-blue-500 p-4">
    Blue border
  </div>

  <div class="rounded-lg border-2 border-green-500 p-4">
    Green border
  </div>

  <div class="rounded-lg border-2 border-red-500 p-4">
    Red border
  </div>

  <div class="rounded-lg border border-gray-300 p-4">
    Gray border
  </div>
</div>
```

Border color is especially useful for:

* Input fields
* Cards
* Dividers
* Selected elements
* Validation states

# 🗁 Outline Colors

The `outline-*` utilities control the color of an element's outline.

Outlines are commonly used to communicate focus states.

Example:

```html
<input
  type="text"
  placeholder="Enter your name"
  class="rounded-lg border border-gray-300 px-4 py-2 outline-2 outline-blue-500 focus:outline-2"
/>
```

You can also use focus variants:

```html
<input
  type="email"
  placeholder="Email address"
  class="rounded-lg border border-gray-300 px-4 py-2 focus:outline-2 focus:outline-blue-600"
/>
```

Do not remove keyboard focus indicators without providing an accessible replacement.

# 🗁 Ring Colors

The `ring-*` utilities control the color of an element's ring.

Rings are frequently used for interactive focus states.

Example:

```html
<input
  type="text"
  placeholder="Search..."
  class="rounded-lg border border-gray-300 px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
/>
```

Another example:

```html
<button class="rounded-lg bg-blue-600 px-5 py-3 text-white focus:ring-4 focus:ring-blue-300">
  Submit
</button>
```

A ring can make an interactive element's focus state easier to identify.

# 🗁 Shadow Colors

Tailwind allows you to customize the color of shadows.

Example:

```html
<div class="space-y-6 p-6">
  <div class="rounded-xl bg-white p-6 shadow-lg shadow-blue-500/20">
    Blue shadow
  </div>

  <div class="rounded-xl bg-white p-6 shadow-lg shadow-green-500/20">
    Green shadow
  </div>

  <div class="rounded-xl bg-white p-6 shadow-lg shadow-red-500/20">
    Red shadow
  </div>
</div>
```

The `/20` suffix represents 20% opacity.

Colored shadows are useful for visual emphasis, but should be applied consistently.

# 🗁 Color Opacity

Tailwind supports opacity modifiers for many color utilities.

The general syntax is:

```text
{utility}-{color}/{opacity}
```

Examples:

```html
<div class="space-y-4">
  <div class="rounded-lg bg-blue-500/100 p-4 text-white">
    100% opacity
  </div>

  <div class="rounded-lg bg-blue-500/75 p-4 text-white">
    75% opacity
  </div>

  <div class="rounded-lg bg-blue-500/50 p-4 text-white">
    50% opacity
  </div>

  <div class="rounded-lg bg-blue-500/25 p-4 text-white">
    25% opacity
  </div>

  <div class="rounded-lg bg-blue-500/10 p-4 text-gray-900">
    10% opacity
  </div>
</div>
```

Opacity modifiers are useful for:

* Transparent backgrounds
* Hover effects
* Overlay layers
* Colored shadows
* Subtle borders
* Decorative elements

# 🗁 Arbitrary Color Values

Tailwind allows arbitrary color values when the predefined palette does not meet a design requirement.

You can use hexadecimal, RGB, HSL, and other valid CSS color formats.

Example:

```html
<div class="space-y-4">
  <p class="text-[#2563eb]">
    Custom hexadecimal text color
  </p>

  <div class="bg-[#f1f5f9] p-4">
    Custom hexadecimal background
  </div>

  <div class="border border-[rgb(34,197,94)] p-4">
    Custom RGB border
  </div>

  <button class="bg-[hsl(220,90%,56%)] px-4 py-2 text-white">
    Custom HSL background
  </button>
</div>
```

Arbitrary values are useful when implementing exact design specifications.

However, reusable theme colors are preferable when the same colors appear throughout an application.

# 🗁 Custom Colors with Theme Variables

Tailwind CSS v4 uses the `@theme` directive to define custom design tokens.

You can define custom colors using `--color-*` variables.

Example:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --color-brand-light: #dbeafe;
  --color-brand-dark: #1e40af;

  --color-success: #16a34a;
  --color-warning: #f59e0b;
  --color-danger: #dc2626;
}
```

Tailwind generates corresponding utilities.

Examples:

```html
<div class="bg-brand p-4 text-white">
  Brand background
</div>

<p class="text-brand-dark">
  Brand-colored text
</p>

<div class="border border-success p-4">
  Success border
</div>

<div class="bg-warning/20 p-4 text-gray-900">
  Warning background
</div>

<div class="bg-danger p-4 text-white">
  Danger background
</div>
```

This approach allows you to maintain a centralized color system.

# 🗁 Custom Color Scales

You can define multiple shades for a custom color family.

Example:

```css
@import "tailwindcss";

@theme {
  --color-primary-50: #eff6ff;
  --color-primary-100: #dbeafe;
  --color-primary-200: #bfdbfe;
  --color-primary-300: #93c5fd;
  --color-primary-400: #60a5fa;
  --color-primary-500: #3b82f6;
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;
  --color-primary-800: #1e40af;
  --color-primary-900: #1e3a8a;
  --color-primary-950: #172554;
}
```

Usage:

```html
<div class="space-y-3">
  <div class="bg-primary-50 p-3">Primary 50</div>
  <div class="bg-primary-100 p-3">Primary 100</div>
  <div class="bg-primary-200 p-3">Primary 200</div>
  <div class="bg-primary-300 p-3">Primary 300</div>
  <div class="bg-primary-400 p-3">Primary 400</div>
  <div class="bg-primary-500 p-3 text-white">Primary 500</div>
  <div class="bg-primary-600 p-3 text-white">Primary 600</div>
  <div class="bg-primary-700 p-3 text-white">Primary 700</div>
  <div class="bg-primary-800 p-3 text-white">Primary 800</div>
  <div class="bg-primary-900 p-3 text-white">Primary 900</div>
  <div class="bg-primary-950 p-3 text-white">Primary 950</div>
</div>
```

A custom scale provides flexibility when designing a complete brand palette.

# 🗁 CSS Variables and Colors

Theme variables are also available as CSS custom properties.

For example:

```css
@theme {
  --color-brand: #2563eb;
}
```

This creates a corresponding CSS variable:

```css
:root {
  --color-brand: #2563eb;
}
```

You can reference it directly:

```css
.custom-element {
  color: var(--color-brand);
}
```

You can also use arbitrary values with CSS variables in utility classes:

```html
<div class="bg-(--color-brand) text-white">
  Custom variable background
</div>
```

This is useful when working with values managed outside Tailwind utilities.

# 🗁 Dynamic Colors with Inline Styles

Sometimes a color comes from an API, database, or user-selected value.

In such cases, the value may not be known when Tailwind scans the source files.

Do not construct utility class names dynamically.

Incorrect:

```jsx
function Badge({ color }) {
  return (
    <span className={`bg-${color}-500 text-white`}>
      Status
    </span>
  );
}
```

Tailwind may not detect the complete class names during compilation.

A better approach is to use a mapping of complete class names:

```jsx
const variants = {
  success: "bg-green-500 text-white",
  warning: "bg-yellow-400 text-gray-900",
  danger: "bg-red-500 text-white",
};

function Badge({ variant = "success" }) {
  return (
    <span className={`rounded px-3 py-1 ${variants[variant] ?? variants.success}`}>
      Status
    </span>
  );
}
```

When a color is truly dynamic, use an inline style or CSS custom property:

```jsx
function ColorBadge({ color }) {
  return (
    <span
      className="rounded px-3 py-1 text-white"
      style={{ backgroundColor: color }}
    >
      Dynamic Color
    </span>
  );
}
```

This separates compile-time utility generation from runtime color values.

# 🗁 Dark Mode Color Strategies

Dark mode requires a coordinated set of colors for both light and dark interfaces.

Tailwind provides the `dark:` variant.

By default, the dark variant follows the user's operating-system preference through `prefers-color-scheme`.

Example:

```html
<div class="bg-white p-6 text-gray-900 dark:bg-gray-900 dark:text-white">
  <h2 class="text-xl font-bold">
    Dark Mode Example
  </h2>

  <p class="mt-2 text-gray-600 dark:text-gray-300">
    The colors change automatically according to
    the user's preferred color scheme.
  </p>
</div>
```

For manual class-based dark mode, configure the dark variant in your CSS:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Now a parent element with the `dark` class activates dark-mode utilities:

```html
<div class="dark">
  <section class="bg-white p-6 text-gray-900 dark:bg-gray-950 dark:text-white">
    <h1 class="text-2xl font-bold">
      Manual Dark Mode
    </h1>

    <p class="mt-2 text-gray-600 dark:text-gray-300">
      This section uses the manually activated dark variant.
    </p>
  </section>
</div>
```

The application must manage the `dark` class on the appropriate root element.

# 🗁 Semantic Color Systems

A semantic color system assigns meaning to colors instead of using arbitrary colors throughout the application.

For example:

| Semantic token | Purpose |
| --- | --- |
| Primary | Main actions and brand identity |
| Secondary | Supporting actions |
| Success | Successful operations |
| Warning | Cautionary messages |
| Danger | Errors and destructive actions |
| Info | Informational messages |
| Surface | Cards and component backgrounds |
| Muted | Secondary text and subtle backgrounds |

Define semantic tokens:

```css
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --color-secondary: #64748b;

  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-danger: #dc2626;
  --color-info: #0891b2;

  --color-surface: #ffffff;
  --color-muted: #f1f5f9;
}
```

Usage:

```html
<div class="space-y-4">
  <button class="rounded-lg bg-primary px-4 py-2 text-white">
    Primary Action
  </button>

  <div class="rounded-lg bg-success/10 p-4 text-success">
    Changes saved successfully.
  </div>

  <div class="rounded-lg bg-warning/10 p-4 text-warning">
    Please review your information.
  </div>

  <div class="rounded-lg bg-danger/10 p-4 text-danger">
    Something went wrong.
  </div>
</div>
```

Semantic colors make applications easier to maintain and help keep the visual language consistent.

# 🗁 Color Contrast and Accessibility

Color contrast determines how easily users can distinguish foreground content from its background.

Insufficient contrast can make text difficult to read, especially for users with visual impairments.

The Web Content Accessibility Guidelines define contrast requirements:

| Content type | Minimum contrast ratio |
| --- | ---: |
| Normal text | 4.5:1 |
| Large text | 3:1 |
| UI components and graphical objects | 3:1 |

Large text generally means at least 24 CSS pixels, or approximately 18.66 CSS pixels when bold.

Examples of contrast considerations:

* Dark text on a light background.
* Light text on a dark background.
* Visible focus indicators.
* Clear error and success states.
* Sufficient contrast for disabled or secondary content where applicable.

Do not communicate status through color alone.

For example, an error message should include descriptive text or an appropriate icon rather than relying only on a red background.

# 🗁 Practical Example: Color System for an Application

The following example combines theme colors, semantic states, borders, text, and dark mode.

**CSS configuration:**

```css
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --color-primary-light: #dbeafe;
  --color-primary-dark: #1e40af;

  --color-success: #15803d;
  --color-warning: #b45309;
  --color-danger: #b91c1c;

  --color-surface: #ffffff;
  --color-muted: #f8fafc;
}
```

**HTML:**

```html
<main class="min-h-screen bg-muted p-6 text-gray-900 dark:bg-gray-950 dark:text-white">

  <section class="mx-auto max-w-3xl space-y-6">

    <header>
      <h1 class="text-3xl font-bold text-primary">
        Dashboard
      </h1>

      <p class="mt-2 text-gray-600 dark:text-gray-300">
        Application overview and notifications.
      </p>
    </header>

    <div class="rounded-xl border border-gray-200 bg-surface p-6 dark:border-gray-800 dark:bg-gray-900">

      <h2 class="text-xl font-semibold">
        Account Status
      </h2>

      <p class="mt-2 text-success">
        Your account is active.
      </p>

      <div class="mt-4 rounded-lg bg-primary-light p-4 text-primary-dark">
        Your profile information is up to date.
      </div>

    </div>

    <div class="rounded-lg border border-yellow-300 bg-yellow-50 p-4 text-yellow-900">
      <p class="font-semibold">
        Warning
      </p>

      <p class="mt-1 text-sm">
        Your subscription will expire soon.
      </p>
    </div>

    <button class="rounded-lg bg-primary px-5 py-3 font-semibold text-white hover:bg-primary-dark focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary">
      Manage Account
    </button>

  </section>

</main>
```

# 🗁 Best Practices

* Use a consistent color palette throughout the application.
* Prefer semantic theme variables for reusable colors.
* Use predefined Tailwind shades whenever possible.
* Maintain sufficient text and background contrast.
* Avoid using color as the only indicator of meaning.
* Use opacity modifiers for subtle backgrounds and decorative effects.
* Design light and dark color schemes together.
* Avoid excessive use of highly saturated colors.
* Use complete static utility class names for dynamically selected variants.
* Use inline styles or CSS variables for genuinely dynamic runtime colors.
* Keep brand colors centralized in the theme configuration.
* Test color combinations with accessibility contrast tools.

# 🗁 Key Takeaways

* Tailwind provides predefined color families with multiple shades.
* `text-*`, `bg-*`, and `border-*` control common color properties.
* `ring-*`, `outline-*`, and `shadow-*` provide additional color controls.
* Opacity modifiers allow transparent color variations.
* Arbitrary values support custom CSS color formats.
* Tailwind CSS v4 uses `@theme` and `--color-*` variables for custom colors.
* Semantic color tokens improve consistency and maintainability.
* The `dark:` variant supports dark-mode styling.
* Runtime colors should use CSS variables or inline styles when their values are dynamic.
* Accessible color combinations require sufficient contrast.

# 🗁 Practice Exercises

* Create a color palette using Tailwind's predefined color shades.
* Build a button system with primary, secondary, success, and danger variants.
* Create custom brand colors using `@theme`.
* Define a complete custom color scale from 50 to 950.
* Build notification components with semantic colors.
* Create a dark-mode card using the `dark:` variant.
* Experiment with background opacity and colored shadows.
* Implement runtime colors using CSS custom properties.
* Test your text and background combinations against WCAG contrast requirements.
