# Design Tokens

Design tokens are named, reusable values that represent the visual decisions of a design system.

They provide a centralized way to manage properties such as:

* Colors.
* Typography.
* Spacing.
* Border radius.
* Shadows.
* Borders.
* Breakpoints.
* Opacity.
* Animation durations.
* Z-index levels.

Instead of scattering hardcoded design values throughout an application, developers define tokens and reuse them across components.

Design tokens help maintain visual consistency, simplify theme management, and make large frontend applications easier to maintain.

# 🗁 What Are Design Tokens?

Consider an application with several buttons, cards, navigation elements, and forms.

Without design tokens, developers might repeatedly write:

```css
.primary-button {
  background-color: #2563eb;
}

.navigation-link {
  color: #2563eb;
}

.card-heading {
  color: #2563eb;
}

.form-submit {
  background-color: #2563eb;
}
```

The same color is repeated in multiple places.

If the primary brand color changes, every occurrence may need to be updated.

Design tokens solve this problem by defining a shared value.

```css
:root {
  --color-primary: #2563eb;
}
```

Components can then reference the token:

```css
.primary-button {
  background-color: var(--color-primary);
}

.navigation-link {
  color: var(--color-primary);
}

.card-heading {
  color: var(--color-primary);
}
```

Now the primary color can be changed in one place.

# 🗁 Why Design Tokens Matter

Design tokens establish a shared language between design and development.

They provide several benefits.

**Consistency**

Components use the same approved visual values.

**Maintainability**

A centralized value can be updated without manually editing every component.

**Scalability**

Large applications can share a consistent design foundation.

**Theming**

Different themes can provide different values for the same token names.

**Reusability**

Design decisions can be reused across applications and components.

**Collaboration**

Designers and developers can communicate using shared names rather than repeatedly discussing raw values.

# 🗁 Types of Design Tokens

Design tokens can represent almost any reusable visual property.

Common categories include:

| Category | Examples |
| --- | --- |
| Colors | Primary, secondary, success, danger |
| Typography | Font family, size, weight, line height |
| Spacing | Small, medium, large |
| Sizing | Container width, icon size |
| Borders | Border width, border color |
| Radius | Small, medium, large |
| Shadows | Small, medium, large |
| Breakpoints | Mobile, tablet, desktop |
| Opacity | Disabled, subtle, overlay |
| Z-index | Dropdown, modal, tooltip |
| Motion | Duration, easing, delay |

A good token system uses meaningful names instead of exposing raw values everywhere.

# 🗁 Primitive Tokens

Primitive tokens represent raw design values.

They are the foundation of a design system.

Example:

```css
:root {
  --blue-50: #eff6ff;
  --blue-100: #dbeafe;
  --blue-500: #3b82f6;
  --blue-600: #2563eb;
  --blue-700: #1d4ed8;

  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-500: #6b7280;
  --gray-700: #374151;
  --gray-900: #111827;
}
```

Primitive tokens describe values without assigning them a specific application purpose.

For example, `--blue-600` identifies a color in a palette.

It does not explain whether that color should be used for buttons, links, or borders.

# 🗁 Semantic Tokens

Semantic tokens assign meaning to primitive values.

Instead of referencing a color by its appearance, components reference its purpose.

Example:

```css
:root {
  --color-primary: var(--blue-600);
  --color-text: var(--gray-900);
  --color-muted: var(--gray-500);
  --color-surface: white;
  --color-border: var(--gray-100);
}
```

Usage:

```css
.button {
  background-color: var(--color-primary);
}

.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
}

.description {
  color: var(--color-muted);
}
```

Semantic tokens make the design system easier to understand and change.

For example, `--color-primary` can reference a different primitive value in another theme without changing component styles.

# 🗁 Component Tokens

Component tokens represent values specific to a particular component.

Example:

```css
:root {
  --button-background: var(--color-primary);
  --button-radius: 8px;
  --button-padding-x: 16px;
  --button-padding-y: 10px;

  --card-background: var(--color-surface);
  --card-radius: 12px;
  --card-padding: 24px;
}
```

Usage:

```css
.button {
  background-color: var(--button-background);
  border-radius: var(--button-radius);
  padding:
    var(--button-padding-y)
    var(--button-padding-x);
}

.card {
  background-color: var(--card-background);
  border-radius: var(--card-radius);
  padding: var(--card-padding);
}
```

Component tokens allow individual components to evolve without unnecessarily changing global design decisions.

# 🗁 Token Hierarchy

A mature design system often organizes tokens into three conceptual layers.

```text
Primitive Tokens
      |
      v
Semantic Tokens
      |
      v
Component Tokens
      |
      v
UI Components
```

Example:

```css
:root {
  /* Primitive */
  --blue-600: #2563eb;

  /* Semantic */
  --color-primary: var(--blue-600);

  /* Component */
  --button-background: var(--color-primary);
}
```

The component uses the component token:

```css
.button {
  background-color: var(--button-background);
}
```

This separation makes the design system more flexible.

Not every project needs all three layers. A smaller application may only require primitive and semantic tokens.

# 🗁 Color Tokens

Color tokens should describe both visual values and their intended meaning.

Example:

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #64748b;

  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-danger: #dc2626;
  --color-info: #0284c7;

  --color-background: #ffffff;
  --color-surface: #f8fafc;

  --color-text-primary: #0f172a;
  --color-text-secondary: #475569;

  --color-border: #e2e8f0;
}
```

Usage:

```css
.alert-success {
  background-color: var(--color-success);
  color: white;
}

.page {
  background-color: var(--color-background);
  color: var(--color-text-primary);
}
```

A complete color system should also consider contrast, hover states, disabled states, and dark mode.

# 🗁 Typography Tokens

Typography tokens define consistent text styles.

Example:

```css
:root {
  --font-family-base: Arial, sans-serif;
  --font-family-heading: Georgia, serif;

  --font-size-xs: 0.75rem;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.25rem;
  --font-size-2xl: 1.5rem;
  --font-size-3xl: 1.875rem;

  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;

  --line-height-tight: 1.25;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.75;
}
```

Usage:

```css
.heading {
  font-family: var(--font-family-heading);
  font-size: var(--font-size-3xl);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
}

.paragraph {
  font-family: var(--font-family-base);
  font-size: var(--font-size-base);
  line-height: var(--line-height-normal);
}
```

Typography tokens help maintain a consistent hierarchy throughout the application.

# 🗁 Spacing Tokens

Spacing tokens establish a consistent spacing scale.

Example:

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;
}
```

Usage:

```css
.card {
  padding: var(--space-5);
}

.card-content {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.section {
  margin-bottom: var(--space-8);
}
```

A consistent spacing scale helps create predictable layouts.

# 🗁 Border and Radius Tokens

Border and radius tokens define the appearance of component boundaries.

Example:

```css
:root {
  --border-width-thin: 1px;
  --border-width-medium: 2px;

  --border-color: #e2e8f0;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;
}
```

Usage:

```css
.input {
  border: var(--border-width-thin) solid var(--border-color);
  border-radius: var(--radius-md);
}

.avatar {
  border-radius: var(--radius-full);
}
```

# 🗁 Shadow Tokens

Shadow tokens provide consistent elevation effects.

Example:

```css
:root {
  --shadow-sm: 0 1px 2px rgb(0 0 0 / 5%);
  --shadow-md: 0 4px 8px rgb(0 0 0 / 10%);
  --shadow-lg: 0 10px 20px rgb(0 0 0 / 12%);
}
```

Usage:

```css
.card {
  box-shadow: var(--shadow-md);
}

.modal {
  box-shadow: var(--shadow-lg);
}
```

A consistent shadow scale makes elevation easier to manage.

# 🗁 Design Tokens with CSS Custom Properties

CSS custom properties are a practical way to implement design tokens in frontend applications.

They can be defined globally:

```css
:root {
  --color-primary: #2563eb;
  --color-text: #0f172a;
  --color-background: #ffffff;
  --space-md: 16px;
  --radius-md: 8px;
}
```

They can also be scoped to specific elements:

```css
.dashboard {
  --color-primary: #7c3aed;
}
```

Descendants of `.dashboard` inherit the custom property unless they override it.

This makes CSS variables useful for component-level customization and theme management.

# 🗁 Light and Dark Theme Tokens

Semantic tokens make theme switching straightforward.

The same token names can represent different values in different themes.

Example:

```css
:root {
  color-scheme: light;

  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #0f172a;
  --color-border: #e2e8f0;
}

[data-theme="dark"] {
  color-scheme: dark;

  --color-background: #0f172a;
  --color-surface: #1e293b;
  --color-text: #f8fafc;
  --color-border: #334155;
}
```

Component styles remain unchanged:

```css
.card {
  background-color: var(--color-surface);
  color: var(--color-text);
  border: 1px solid var(--color-border);
}
```

Switching the theme only requires changing the attribute:

```tsx
document.documentElement.dataset.theme = "dark";
```

In a React application, theme changes should normally be managed through application state or a theme provider rather than manipulating the DOM independently.

# 🗁 Design Tokens with React

React components can consume CSS custom properties without importing a token value into every component.

Example:

```css
:root {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --radius-card: 12px;
}
```

```tsx
type CardProps = {
  title: string;
  children: React.ReactNode;
};

export function Card({ title, children }: CardProps) {
  return (
    <section
      className="card"
      aria-label={title}
    >
      <h2>{title}</h2>
      {children}
    </section>
  );
}
```

```css
.card {
  background: var(--color-surface);
  border-radius: var(--radius-card);
  padding: 24px;
}

.card h2 {
  color: var(--color-primary);
}
```

The React component focuses on structure and behavior, while the token system provides shared visual values.

# 🗁 Design Tokens with Tailwind CSS v4

Tailwind CSS v4 provides the `@theme` directive for defining theme variables.

Example:

```css
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --color-secondary: #64748b;

  --font-display: "Inter", sans-serif;

  --radius-card: 12px;

  --spacing-section: 4rem;
}
```

These theme variables can generate utility classes.

Example:

```html
<div class="rounded-card bg-primary p-6">
  <h2 class="font-display text-white">
    Dashboard
  </h2>
</div>
```

Tailwind's theme system provides a convenient way to expose design values through utility classes.

For values that should be CSS variables but should not generate utility APIs, ordinary CSS custom properties can be defined outside the `@theme` namespace.

# 🗁 Design Tokens and TypeScript

A TypeScript application can represent design tokens as typed objects.

Example:

```ts
export const tokens = {
  colors: {
    primary: "#2563eb",
    secondary: "#64748b",
    success: "#16a34a",
    danger: "#dc2626",
  },

  spacing: {
    sm: "8px",
    md: "16px",
    lg: "24px",
  },

  radius: {
    sm: "4px",
    md: "8px",
    lg: "12px",
  },
} as const;
```

Usage:

```ts
import { tokens } from "./tokens";

const primaryColor = tokens.colors.primary;
const cardRadius = tokens.radius.lg;
```

Because of `as const`, TypeScript preserves the literal values and provides stronger type inference.

However, a JavaScript token object and CSS custom properties serve different purposes.

* TypeScript tokens are directly accessible from JavaScript and TypeScript.
* CSS custom properties are accessible directly from CSS.
* A project can use both when their responsibilities are clearly defined.

# 🗁 Design Tokens as JSON

Design tokens can also be represented in JSON.

This is useful when multiple tools or platforms need to share the same design decisions.

Example:

```json
{
  "color": {
    "primary": {
      "$value": "#2563eb",
      "$type": "color"
    },
    "text": {
      "primary": {
        "$value": "#0f172a",
        "$type": "color"
      }
    }
  },
  "spacing": {
    "medium": {
      "$value": "16px",
      "$type": "dimension"
    }
  }
}
```

The example follows the general structure used by the Design Tokens Community Group format.

JSON-based tokens can be transformed into:

* CSS custom properties.
* JavaScript or TypeScript constants.
* Platform-specific resources.
* Documentation.
* Design-tool integrations.

# 🗁 Design Token Transformation

A token transformation pipeline converts source token definitions into formats required by different environments.

For example:

```text
Design Token JSON
        |
        v
   Token Processor
        |
        +------------------+
        |                  |
        v                  v
    CSS Output        TypeScript Output
        |                  |
        v                  v
   Web Application    JavaScript Logic
```

Tools such as Style Dictionary can transform design tokens into platform-specific outputs.

A typical workflow includes:

* Define source tokens.
* Organize primitive and semantic values.
* Configure transformation rules.
* Generate CSS variables.
* Generate platform-specific files.
* Integrate generated outputs into applications.

This becomes particularly useful when a design system supports multiple applications or platforms.

# 🗁 Naming Conventions

Good token names should communicate purpose rather than implementation details.

Prefer:

```css
--color-text-primary: #0f172a;
--color-surface: #ffffff;
--space-card-padding: 24px;
--radius-button: 8px;
```

Avoid unclear names:

```css
--blue: #2563eb;
--gray: #0f172a;
--value1: 24px;
--size2: 8px;
```

Primitive names can describe visual values, but semantic names should describe their intended role.

A consistent naming convention makes tokens easier to discover and maintain.

# 🗁 Common Design Token Mistakes

**Using raw values everywhere**

Repeated hardcoded values make global changes difficult.

Use shared tokens for recurring design decisions.

**Creating too many tokens**

Not every individual CSS value needs to become a design token.

Promote values into tokens when they represent meaningful, reusable design decisions.

**Using unclear names**

Names such as `--blue-2` may not communicate their purpose.

Use semantic naming for application-level roles.

**Mixing primitive and semantic tokens**

Primitive values and semantic roles serve different purposes.

Keep their responsibilities distinct.

**Duplicating token sources**

Maintaining separate CSS, TypeScript, and JSON token definitions manually can cause inconsistencies.

Use a single source of truth or an automated generation pipeline when multiple outputs are required.

**Ignoring accessibility**

Color tokens should be evaluated for contrast and meaningful visual distinctions.

**Overengineering small projects**

A small application may only need a modest set of CSS custom properties.

Build token architecture according to actual project complexity.

# 🗁 Design Token Best Practices

* Establish a consistent naming convention.
* Separate primitive and semantic tokens.
* Use component tokens when component-specific control is useful.
* Define a consistent spacing and typography scale.
* Centralize shared colors and visual values.
* Use CSS custom properties for runtime theme changes.
* Keep token definitions as a single source of truth.
* Use TypeScript types for tokens consumed by application logic.
* Automate token transformation when supporting multiple platforms.
* Document token purpose and intended usage.
* Validate color contrast and accessibility.
* Avoid creating tokens for every isolated CSS value.

# 🗁 Practical Exercises

**Exercise: Create a Primitive Token System**

Define tokens for:

* Brand colors.
* Neutral colors.
* Spacing.
* Typography.
* Border radius.
* Shadows.

**Exercise: Create Semantic Tokens**

Map primitive colors to semantic roles:

* Primary.
* Secondary.
* Background.
* Surface.
* Text.
* Border.
* Success.
* Warning.
* Danger.

**Exercise: Implement Theme Switching**

Create light and dark themes using the same semantic token names.

Implement a React theme toggle that updates the active theme.

**Exercise: Build a Component Token Layer**

Create component-specific tokens for:

* Buttons.
* Cards.
* Inputs.
* Navigation.
* Modals.

Use semantic tokens as their underlying values.

**Exercise: Create a Token Transformation Workflow**

Represent a small design system in JSON and investigate generating CSS variables and TypeScript definitions using Style Dictionary.

# 🗁 Key Takeaways

* Design tokens are named values representing reusable design decisions.
* Primitive tokens store raw visual values.
* Semantic tokens describe the purpose of those values.
* Component tokens provide component-specific customization.
* CSS custom properties are a practical implementation mechanism.
* Design tokens make theme switching easier.
* Tailwind CSS v4 supports theme variables through `@theme`.
* TypeScript can provide typed access to application-level token values.
* JSON-based token formats support cross-platform design systems.
* Tools such as Style Dictionary can automate token transformation.
* A good token architecture improves consistency without introducing unnecessary complexity.

Design tokens provide the foundation for a maintainable design system. They turn scattered visual decisions into a structured set of reusable values that can evolve consistently across an entire application.
