# Design Tokens

Design tokens are reusable values that represent the visual decisions of a design system.

They provide a centralized way to manage colors, typography, spacing, borders, shadows, dimensions, and other design properties.

Instead of repeating the same values throughout an application, developers define tokens once and reuse them across components.

Design tokens help maintain visual consistency, simplify customization, and make large frontend applications easier to maintain.

# 🗁 What Are Design Tokens?

A design token is a named value that represents a design decision.

For example, instead of repeatedly writing a color value:

```css
.button {
  background-color: #2563eb;
}

.link {
  color: #2563eb;
}

.badge {
  background-color: #2563eb;
}
```

Define a reusable token:

```css
:root {
  --color-primary: #2563eb;
}
```

Then reference it:

```css
.button {
  background-color: var(--color-primary);
}

.link {
  color: var(--color-primary);
}

.badge {
  background-color: var(--color-primary);
}
```

Now, changing the primary color requires updating only one variable.

The token communicates the purpose of the value rather than forcing developers to remember a particular hexadecimal color.

# 🗁 Why Design Tokens Matter

Without design tokens, design values often become scattered throughout stylesheets and components.

This creates several problems:

* Inconsistent colors and spacing.
* Repeated values across components.
* Difficult global design changes.
* More complicated theme management.
* Poor collaboration between designers and developers.
* Increased maintenance effort.

Design tokens solve these problems by introducing a shared vocabulary for design decisions.

Important benefits include:

* **Consistency:** Components use the same design values.
* **Maintainability:** Update a token instead of modifying many files.
* **Scalability:** Support large applications and component libraries.
* **Theming:** Switch between light, dark, and custom themes.
* **Reusability:** Share design decisions across multiple applications.
* **Collaboration:** Designers and developers can work with consistent token names.

# 🗁 Types of Design Tokens

Design tokens can represent almost any reusable visual property.

Common categories include:

| Category | Examples |
| --- | --- |
| Colors | Primary, secondary, background, text |
| Typography | Font family, size, weight, line height |
| Spacing | Small, medium, large, section spacing |
| Borders | Border color, width, style |
| Border radius | Small, medium, large, full |
| Shadows | Small, medium, large, elevated |
| Sizing | Container width, component height |
| Breakpoints | Mobile, tablet, desktop |
| Opacity | Disabled, muted, overlay |
| Z-index | Dropdown, modal, tooltip |
| Motion | Duration, easing, transition |

A design system should define tokens according to its actual requirements rather than introducing unnecessary categories.

# 🗁 Color Tokens

Color tokens define the colors used throughout an application.

A useful color system separates colors according to their purpose.

Example:

```css
:root {
  /* Brand */
  --color-primary: #2563eb;
  --color-secondary: #7c3aed;

  /* Background */
  --color-background: #ffffff;
  --color-surface: #f8fafc;

  /* Text */
  --color-text-primary: #0f172a;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;

  /* Status */
  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-danger: #dc2626;
  --color-info: #0284c7;

  /* Border */
  --color-border: #e2e8f0;
}
```

Usage:

```css
body {
  background: var(--color-background);
  color: var(--color-text-primary);
}

.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
}

.button {
  background: var(--color-primary);
  color: white;
}
```

Semantic names describe why a color is used.

This is generally more maintainable than using names based only on their appearance.

For example:

```css
--color-danger: #dc2626;
```

is more meaningful for an error message than:

```css
--red-600: #dc2626;
```

Both naming approaches can be useful, but semantic tokens make component styles less dependent on the underlying palette.

# 🗁 Primitive and Semantic Tokens

A mature token architecture often separates primitive tokens from semantic tokens.

**Primitive tokens**

Primitive tokens represent raw design values.

They do not necessarily describe where or how a value is used.

```css
:root {
  --blue-500: #3b82f6;
  --blue-600: #2563eb;

  --gray-100: #f1f5f9;
  --gray-500: #64748b;
  --gray-900: #0f172a;
}
```

**Semantic tokens**

Semantic tokens describe the purpose of a design value.

```css
:root {
  --color-primary: var(--blue-600);
  --color-background: white;
  --color-surface: var(--gray-100);
  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-500);
}
```

This creates two levels of abstraction:

```text
Primitive Tokens
       |
       v
Semantic Tokens
       |
       v
Components
```

For example:

```css
.button {
  background: var(--color-primary);
}
```

The button does not need to know which exact blue value is used.

If the brand color changes, update the semantic token mapping rather than rewriting every component.

# 🗁 Typography Tokens

Typography tokens centralize font-related design decisions.

They can define:

* Font families.
* Font sizes.
* Font weights.
* Line heights.
* Letter spacing.
* Text transformations.

Example:

```css
:root {
  /* Font families */
  --font-body: Arial, sans-serif;
  --font-heading: Georgia, serif;

  /* Font sizes */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;

  /* Font weights */
  --font-regular: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;

  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}
```

Usage:

```css
body {
  font-family: var(--font-body);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
}

h1 {
  font-family: var(--font-heading);
  font-size: var(--text-3xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
}
```

Centralized typography makes it easier to maintain a consistent visual hierarchy.

# 🗁 Spacing Tokens

Spacing tokens define reusable distances between elements.

A spacing scale prevents arbitrary values from spreading throughout the application.

Example:

```css
:root {
  --space-0: 0;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
}
```

Usage:

```css
.card {
  padding: var(--space-6);
}

.card-title {
  margin-bottom: var(--space-3);
}

.card-content {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}
```

A consistent spacing scale helps establish visual rhythm.

Avoid creating a token for every possible distance. Start with a manageable scale and introduce additional values when there is a genuine design requirement.

# 🗁 Border and Radius Tokens

Border tokens define border appearance and component separation.

```css
:root {
  --border-width-thin: 1px;
  --border-width-medium: 2px;

  --color-border: #e2e8f0;
  --color-border-strong: #94a3b8;

  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-xl: 1rem;
  --radius-full: 9999px;
}
```

Usage:

```css
.input {
  border: var(--border-width-thin) solid var(--color-border);
  border-radius: var(--radius-md);
}

.card {
  border: var(--border-width-thin) solid var(--color-border);
  border-radius: var(--radius-xl);
}

.avatar {
  border-radius: var(--radius-full);
}
```

These tokens help maintain consistent shapes across the interface.

# 🗁 Shadow Tokens

Shadow tokens define elevation and depth.

```css
:root {
  --shadow-sm: 0 1px 2px rgb(0 0 0 / 0.05);

  --shadow-md:
    0 4px 6px -1px rgb(0 0 0 / 0.1),
    0 2px 4px -2px rgb(0 0 0 / 0.1);

  --shadow-lg:
    0 10px 15px -3px rgb(0 0 0 / 0.1),
    0 4px 6px -4px rgb(0 0 0 / 0.1);
}
```

Usage:

```css
.card {
  box-shadow: var(--shadow-md);
}

.dialog {
  box-shadow: var(--shadow-lg);
}
```

Use shadows consistently to communicate visual hierarchy.

For example, a dialog may require greater elevation than an ordinary card.

# 🗁 Z-Index Tokens

Z-index tokens establish a consistent stacking system.

Without a shared scale, applications can accumulate arbitrary values such as `999`, `9999`, and `100000`.

Example:

```css
:root {
  --z-base: 0;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-overlay: 300;
  --z-modal: 400;
  --z-popover: 500;
  --z-tooltip: 600;
}
```

Usage:

```css
.dropdown {
  z-index: var(--z-dropdown);
}

.modal {
  z-index: var(--z-modal);
}

.tooltip {
  z-index: var(--z-tooltip);
}
```

Remember that CSS stacking contexts can affect how z-index values interact.

A child element with a very high z-index cannot escape the stacking context of its ancestor.

# 🗁 Breakpoint Tokens

Breakpoint tokens define responsive layout thresholds.

```css
:root {
  --breakpoint-sm: 40rem;
  --breakpoint-md: 48rem;
  --breakpoint-lg: 64rem;
  --breakpoint-xl: 80rem;
}
```

These values can be used in CSS media queries:

```css
.container {
  padding: 1rem;
}

@media (min-width: 48rem) {
  .container {
    padding: 2rem;
  }
}

@media (min-width: 64rem) {
  .container {
    max-width: 72rem;
    margin-inline: auto;
  }
}
```

CSS custom properties cannot generally be substituted directly into media-query conditions using `var()`.

If you need shared breakpoint values, consider build-time variables, framework configuration, or a design-token toolchain that can generate appropriate media queries.

# 🗁 Motion and Animation Tokens

Motion tokens standardize animation durations and easing functions.

```css
:root {
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;

  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --ease-emphasized: cubic-bezier(0.2, 0, 0, 1.2);
}
```

Usage:

```css
.button {
  transition:
    background-color var(--duration-fast) var(--ease-standard),
    transform var(--duration-fast) var(--ease-standard);
}

.button:hover {
  transform: translateY(-2px);
}
```

Respect reduced-motion preferences:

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

Motion should improve feedback and usability rather than create unnecessary distraction.

# 🗁 Organize Tokens with CSS Custom Properties

CSS custom properties are a practical way to implement design tokens.

A project might organize them as follows:

```text
src/
└── styles/
    ├── tokens/
    │   ├── colors.css
    │   ├── typography.css
    │   ├── spacing.css
    │   └── effects.css
    │
    ├── themes/
    │   ├── light.css
    │   └── dark.css
    │
    └── globals.css
```

Example `colors.css`:

```css
:root {
  --blue-600: #2563eb;
  --gray-100: #f1f5f9;
  --gray-900: #0f172a;

  --color-primary: var(--blue-600);
  --color-background: white;
  --color-surface: var(--gray-100);
  --color-text-primary: var(--gray-900);
}
```

Example `globals.css`:

```css
@import "./tokens/colors.css";
@import "./tokens/typography.css";
@import "./tokens/spacing.css";
@import "./tokens/effects.css";
```

The exact file organization depends on the project. Small applications may keep all tokens in one file.

# 🗁 Implement Light and Dark Themes

Semantic tokens make theme switching straightforward.

Define the default theme:

```css
:root {
  color-scheme: light;

  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text-primary: #0f172a;
  --color-text-secondary: #475569;
  --color-border: #e2e8f0;
}
```

Define a dark theme:

```css
[data-theme="dark"] {
  color-scheme: dark;

  --color-background: #0f172a;
  --color-surface: #1e293b;
  --color-text-primary: #f8fafc;
  --color-text-secondary: #cbd5e1;
  --color-border: #334155;
}
```

Use the tokens in components:

```css
body {
  background: var(--color-background);
  color: var(--color-text-primary);
}

.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
}
```

Switch themes by changing the attribute:

```html
<html data-theme="dark">
```

The same component styles automatically adapt because the semantic token values change.

A theme can also be switched through JavaScript:

```tsx
function setTheme(theme: "light" | "dark") {
  document.documentElement.dataset.theme = theme;
}
```

For a production application, persist the user's preference if required and consider how the initial theme is selected to avoid a flash of the wrong theme.

# 🗁 Design Tokens in React

React components can consume CSS custom properties without importing token values into JavaScript.

Example:

```css
:root {
  --color-primary: #2563eb;
  --space-4: 1rem;
  --radius-md: 0.5rem;
}
```

Component:

```tsx
type CardProps = {
  children: React.ReactNode;
};

function Card({ children }: CardProps) {
  return (
    <article className="card">
      {children}
    </article>
  );
}
```

Styles:

```css
.card {
  padding: var(--space-4);
  border-radius: var(--radius-md);
  border: 1px solid #e2e8f0;
}
```

For dynamic values, inline styles can reference custom properties:

```tsx
type ProgressProps = {
  progress: number;
};

function Progress({ progress }: ProgressProps) {
  const normalizedProgress = Math.min(
    100,
    Math.max(0, progress)
  );

  return (
    <div
      className="progress"
      style={
        {
          "--progress": `${normalizedProgress}%`,
        } as React.CSSProperties
      }
    >
      <div className="progress__bar" />
    </div>
  );
}
```

CSS:

```css
.progress {
  height: 0.5rem;
  background: #e2e8f0;
  border-radius: 9999px;
  overflow: hidden;
}

.progress__bar {
  width: var(--progress);
  height: 100%;
  background: var(--color-primary);
}
```

The token system remains in CSS while React provides dynamic application values.

# 🗁 Design Tokens with Tailwind CSS v4

Tailwind CSS v4 supports CSS-first theme configuration through the `@theme` directive.

Theme variables define design values and generate corresponding utility classes.

Example:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --color-surface: #f8fafc;

  --font-display: "Inter", sans-serif;

  --spacing-18: 4.5rem;

  --radius-card: 1rem;
  --shadow-card: 0 4px 12px rgb(0 0 0 / 0.08);
}
```

Usage:

```tsx
function ProductCard() {
  return (
    <article className="rounded-card bg-surface p-6 shadow-card">
      <h2 className="font-display text-brand text-xl">
        Product Name
      </h2>

      <p className="mt-4">
        Product description goes here.
      </p>
    </article>
  );
}
```

Tailwind can generate utilities from recognized theme namespaces.

Examples:

| Theme variable | Generated utility examples |
| --- | --- |
| `--color-brand` | `bg-brand`, `text-brand`, `border-brand` |
| `--font-display` | `font-display` |
| `--spacing-18` | `p-18`, `m-18`, `gap-18` |
| `--radius-card` | `rounded-card` |
| `--shadow-card` | `shadow-card` |

The exact available utility families depend on the namespace and Tailwind's supported theme features.

You can also define CSS variables that are not intended to generate Tailwind utilities:

```css
:root {
  --application-sidebar-width: 17rem;
}
```

Use them directly:

```css
.sidebar {
  width: var(--application-sidebar-width);
}
```

Keep Tailwind theme variables and ordinary CSS custom properties conceptually separate: one participates in Tailwind's utility generation, while the other can serve any CSS purpose.

# 🗁 Design Tokens in a Shared Component Library

When multiple applications share a component library, design tokens can be distributed independently from component implementations.

For example:

```text
packages/
├── design-tokens/
│   ├── colors.css
│   ├── typography.css
│   ├── spacing.css
│   └── index.css
│
├── ui/
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── Input.tsx
│   └── index.ts
│
└── shared/
    └── types/
```

The UI package consumes the token package.

Applications can import both:

```tsx
import "@company/design-tokens";
import { Button, Card } from "@company/ui";
```

This approach helps multiple applications maintain a consistent visual language.

For larger organizations, tokens may be distributed as CSS, JSON, JavaScript, or platform-specific outputs.

# 🗁 Design Token Naming Conventions

A consistent naming convention makes tokens easier to discover and maintain.

Common strategies include:

**Purpose-based naming**

```css
--color-primary
--color-background
--color-text-muted
--space-section
--radius-card
```

**Scale-based naming**

```css
--blue-100
--blue-500
--blue-900

--space-1
--space-2
--space-4
```

**Component-specific naming**

```css
--button-height
--card-padding
--dialog-radius
```

A practical token architecture often combines these approaches:

* Primitive tokens describe raw values.
* Semantic tokens describe design intent.
* Component tokens describe specialized component requirements.

Avoid excessively deep or inconsistent naming structures.

# 🗁 Common Design Token Mistakes

| Mistake | Better approach |
| --- | --- |
| Repeating raw values everywhere | Define reusable tokens |
| Naming every token by color appearance | Prefer semantic names where appropriate |
| Creating too many tokens | Start with a manageable system |
| Mixing primitive and semantic values | Separate raw values from design intent |
| Using inconsistent naming | Establish naming conventions |
| Hardcoding values inside components | Consume shared tokens |
| Ignoring dark mode | Design semantic tokens for themes |
| Creating tokens without actual use cases | Introduce tokens based on real requirements |
| Using arbitrary z-index values | Establish a stacking scale |
| Ignoring reduced motion | Include accessible motion behavior |

# 🗁 Practical Exercise: Build a Token System

Create a design-token stylesheet for a dashboard application.

Include:

* Brand colors.
* Background and surface colors.
* Primary and secondary text colors.
* Success, warning, and error colors.
* Typography scales.
* Spacing scales.
* Border radius values.
* Shadow levels.
* Z-index levels.
* Animation durations.

Then create a card, button, input, and modal that use only the shared tokens for their design values.

# 🗁 Practical Exercise: Implement Theme Switching

Extend your token system with light and dark themes.

Requirements:

* Use semantic CSS custom properties.
* Keep component styles independent of theme-specific colors.
* Implement a theme-switching function in React.
* Persist the selected theme.
* Verify that all components adapt correctly.

# 🗁 Key Takeaways

* Design tokens represent reusable visual decisions.
* They centralize colors, typography, spacing, shadows, borders, and other design values.
* Primitive tokens represent raw values; semantic tokens represent design intent.
* CSS custom properties provide a practical token implementation.
* Semantic tokens simplify theme switching.
* React components can consume CSS tokens without duplicating design values in JavaScript.
* Tailwind CSS v4 supports CSS-first design tokens through `@theme`.
* Shared token packages help maintain consistency across multiple applications.
* Good naming conventions improve discoverability and maintainability.
* A useful token system should be intentional, consistent, and based on real design requirements.
