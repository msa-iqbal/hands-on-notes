# Tailwind CSS Fonts

Typography is a fundamental part of user interface design. Font selection affects readability, visual hierarchy, accessibility, brand identity, and the overall appearance of an application.

Tailwind CSS provides utility classes for controlling font families, font weights, font styles, and related typography properties.

This document focuses on font management in **Tailwind CSS v4**.

# 🗁 Font Families

The CSS `font-family` property defines which typeface an element uses.

Tailwind provides utilities for common font-family categories.

| Utility | Description |
| --- | --- |
| `font-sans` | Sans-serif font family |
| `font-serif` | Serif font family |
| `font-mono` | Monospace font family |

Example:

```html
<div class="space-y-4">
  <p class="font-sans">
    This text uses a sans-serif font.
  </p>

  <p class="font-serif">
    This text uses a serif font.
  </p>

  <p class="font-mono">
    This text uses a monospace font.
  </p>
</div>
```

Common use cases:

* Sans-serif fonts are frequently used for application interfaces and general reading.
* Serif fonts are useful for editorial layouts and traditional visual styles.
* Monospace fonts are commonly used for code, technical information, and terminal output.

# 🗁 Font Weight

The `font-weight` property controls how thick or thin text appears.

Tailwind provides these utilities:

| Utility | CSS value |
| --- | ---: |
| `font-thin` | 100 |
| `font-extralight` | 200 |
| `font-light` | 300 |
| `font-normal` | 400 |
| `font-medium` | 500 |
| `font-semibold` | 600 |
| `font-bold` | 700 |
| `font-extrabold` | 800 |
| `font-black` | 900 |

Example:

```html
<div class="space-y-2">
  <p class="font-light">Light text</p>
  <p class="font-normal">Normal text</p>
  <p class="font-medium">Medium text</p>
  <p class="font-semibold">Semibold text</p>
  <p class="font-bold">Bold text</p>
  <p class="font-black">Black text</p>
</div>
```

**Important:** Font-family and font-weight are separate properties.

* `font-sans` changes the font family.
* `font-bold` changes the font weight.

# 🗁 Font Style

The `font-style` property controls whether text appears normal or italic.

| Utility | Description |
| --- | --- |
| `italic` | Applies italic styling |
| `not-italic` | Removes italic styling |

Example:

```html
<div class="space-y-2">
  <p class="italic">
    This text is italic.
  </p>

  <p class="not-italic">
    This text is not italic.
  </p>
</div>
```

# 🗁 Custom Font Families with Theme Variables

Tailwind CSS v4 uses CSS-first configuration through the `@theme` directive.

You can define custom font families using `--font-*` theme variables. Tailwind generates corresponding font-family utilities.

Example:

```css
@import "tailwindcss";

@theme {
  --font-display: "Poppins", sans-serif;
  --font-body: "Inter", sans-serif;
  --font-code: "Fira Code", monospace;
}
```

You can now use these utilities:

```html
<h1 class="font-display text-4xl font-bold">
  Welcome to My Website
</h1>

<p class="font-body">
  This paragraph uses the body font.
</p>

<code class="font-code">
  const message = "Hello World";
</code>
```

The generated utilities are:

* `font-display`
* `font-body`
* `font-code`

The corresponding CSS variables are also available:

```css
font-family: var(--font-display);
font-family: var(--font-body);
font-family: var(--font-code);
```

# 🗁 Loading Custom Fonts

Defining a font family in Tailwind does not automatically download or load the font file.

You must make the font available to the browser before using it.

There are several common approaches.

# 🗁 Using Google Fonts

Google Fonts provides hosted font files that can be loaded through CSS.

For example, import Poppins and Inter:

```css
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Poppins:wght@400;500;600;700&display=swap");

@import "tailwindcss";

@theme {
  --font-display: "Poppins", sans-serif;
  --font-body: "Inter", sans-serif;
}
```

Usage:

```html
<h1 class="font-display text-3xl font-bold">
  My Application
</h1>

<p class="font-body">
  Welcome to the application.
</p>
```

For production applications, consider font loading performance, privacy requirements, and external network dependencies.

# 🗁 Using Local Font Files

You can store font files inside your project's public directory.

Example project structure:

```text
public/
└── fonts/
    ├── inter-regular.woff2
    ├── inter-medium.woff2
    └── inter-bold.woff2

src/
└── styles/
    └── globals.css
```

Define the fonts using `@font-face`:

```css
@import "tailwindcss";

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-medium.woff2") format("woff2");
  font-weight: 500;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

@theme {
  --font-body: "Inter", sans-serif;
}
```

Usage:

```html
<div class="font-body">
  <h1 class="text-3xl font-bold">
    Local Font Example
  </h1>

  <p class="font-normal">
    This paragraph uses the locally hosted Inter font.
  </p>
</div>
```

The browser selects the appropriate font file based on the requested weight.

# 🗁 Variable Fonts

Variable fonts contain multiple font weights or other adjustable properties in a single font file.

Instead of loading separate files for regular, medium, and bold weights, you can load one variable font.

Example:

```css
@import "tailwindcss";

@font-face {
  font-family: "Inter Variable";
  src: url("/fonts/inter-variable.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@theme {
  --font-body: "Inter Variable", sans-serif;
}
```

Usage:

```html
<h1 class="font-body font-light">
  Lightweight Heading
</h1>

<h2 class="font-body font-medium">
  Medium Heading
</h2>

<h3 class="font-body font-bold">
  Bold Heading
</h3>
```

Variable fonts can reduce the number of font files required and provide more flexible typography.

The declared weight range must match the actual capabilities of the font file.

# 🗁 Font Loading Strategies

Font loading affects how quickly text becomes visible and how stable the page layout remains.

The CSS `font-display` property controls how browsers display text while a custom font is loading.

| Value | Behavior |
| --- | --- |
| `auto` | Browser chooses the loading behavior |
| `block` | Initially hides text while waiting for the font |
| `swap` | Shows fallback text immediately, then switches to the custom font |
| `fallback` | Uses a short block period and limited swap period |
| `optional` | Allows the browser to decide whether to use the custom font |

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
```

`font-display: swap` is a common choice because it allows users to read text without waiting for the custom font.

However, a significant difference between the fallback font and custom font metrics can cause layout shifts.

# 🗁 Fallback Font Stacks

Always provide fallback fonts.

If the preferred font cannot load, the browser uses the next available font in the stack.

Example:

```css
@theme {
  --font-body:
    "Inter",
    "Segoe UI",
    Arial,
    sans-serif;
}
```

A good fallback stack improves reliability across operating systems and browsers.

# 🗁 Font Weight Availability

A font family may not support every weight.

For example, a font file containing only weight `400` does not automatically provide a true weight `700`.

If the browser cannot find the requested weight, it may select another available weight or synthesize a heavier appearance.

For predictable typography:

* Load the weights your interface actually needs.
* Use variable fonts when appropriate.
* Declare accurate weight ranges in `@font-face`.
* Avoid loading unnecessary font files.

# 🗁 Font Optimization Best Practices

Use these practices when working with fonts in production applications:

* Prefer WOFF2 for modern web font delivery.
* Load only the font families and weights required by the interface.
* Use `font-display: swap` when appropriate.
* Prefer locally hosted fonts when external font requests are undesirable.
* Use variable fonts when they reduce the number of required files.
* Provide sensible fallback font stacks.
* Avoid loading several font families without a clear design purpose.
* Preload only critical fonts that are needed immediately.
* Use consistent font families across related interface elements.
* Test typography on different operating systems and screen sizes.

Example of preloading a critical local font:

```html
<link
  rel="preload"
  href="/fonts/inter-regular.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

Place the preload link in the document head. Preload only fonts that are genuinely important for the initial rendering.

# 🗁 Practical Example: Typography System

A typical application can use separate font families for headings, body text, and code.

**CSS configuration:**

```css
@import "tailwindcss";

@theme {
  --font-heading: "Poppins", sans-serif;
  --font-body: "Inter", sans-serif;
  --font-code: "Fira Code", monospace;
}
```

**HTML:**

```html
<main class="mx-auto max-w-4xl space-y-8 p-6">

  <header class="space-y-3">
    <h1 class="font-heading text-4xl font-bold">
      Modern Web Development
    </h1>

    <p class="font-body text-lg text-gray-600">
      Learn how to build scalable and maintainable applications.
    </p>
  </header>

  <section class="space-y-3">
    <h2 class="font-heading text-2xl font-semibold">
      Getting Started
    </h2>

    <p class="font-body leading-7">
      A consistent typography system improves readability,
      visual hierarchy, and the overall user experience.
    </p>
  </section>

  <section class="space-y-3">
    <h2 class="font-heading text-xl font-semibold">
      Example Code
    </h2>

    <pre class="overflow-x-auto rounded-lg bg-gray-900 p-4 text-gray-100">
      <code class="font-code text-sm">
const message = "Hello World";
console.log(message);
      </code>
    </pre>
  </section>

</main>
```

# 🗁 Key Takeaways

* Tailwind provides font-family utilities such as `font-sans`, `font-serif`, and `font-mono`.
* Font-weight utilities control text thickness, from `font-thin` to `font-black`.
* `italic` and `not-italic` control font style.
* Tailwind CSS v4 uses `@theme` and `--font-*` variables to define custom font families.
* Custom fonts must be loaded separately through Google Fonts, local font files, or another font provider.
* `@font-face` provides control over local font files and their available weights.
* Variable fonts can provide multiple weights through a single font file.
* Proper font loading and fallback strategies improve performance and readability.

# 🗁 Practice Exercises

* Apply `font-sans`, `font-serif`, and `font-mono` to different elements.
* Create a heading hierarchy using different font weights.
* Define a custom `font-display` utility using `@theme`.
* Load a local WOFF2 font using `@font-face`.
* Configure a variable font with a weight range.
* Build a typography system with separate heading, body, and code fonts.
* Experiment with `font-display: swap` and fallback font stacks.
