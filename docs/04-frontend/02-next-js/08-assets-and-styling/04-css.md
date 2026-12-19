# CSS in Next.js

CSS is the foundation of visual presentation in web applications. Next.js supports several styling approaches, including global CSS, CSS Modules, Sass, and utility-first frameworks such as Tailwind CSS.

The Next.js App Router provides a flexible styling architecture that allows styles to be organized by application layout, route, and component.

Understanding these options helps you build maintainable, reusable, and scalable user interfaces.

# 🗁 CSS Styling Options in Next.js

Next.js supports multiple approaches to styling:

| Styling approach | Purpose |
| --- | --- |
| Global CSS | Application-wide styles |
| CSS Modules | Component-scoped styles |
| Sass / SCSS | CSS with variables, nesting, and mixins |
| Tailwind CSS | Utility-first styling |
| CSS-in-JS | Styling through JavaScript libraries |
| Inline styles | Dynamic element-level styling |

Each approach has different trade-offs. You can combine multiple approaches when necessary.

# 🗁 Global CSS

Global CSS defines styles that can affect elements throughout your application.

It is commonly used for:

* CSS resets and normalization.
* Typography defaults.
* Global colors and design tokens.
* Base element styles.
* Shared utility classes.

In an App Router project, global CSS is typically imported from the root layout.

**Project structure:**

```text
app/
├── globals.css
├── layout.tsx
└── page.tsx
```

**globals.css:**

```css
@import "tailwindcss";

:root {
  --background: #ffffff;
  --foreground: #171717;
  --primary: #2563eb;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: var(--background);
  color: var(--foreground);
  font-family: Arial, sans-serif;
}
```

**app/layout.tsx:**

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "My Application",
  description: "A Next.js application",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

The global stylesheet is imported once at the root layout and becomes available throughout the application.

Global styles should be used carefully because selectors can affect unrelated components.

# 🗁 CSS Modules

CSS Modules provide locally scoped CSS classes.

Unlike ordinary global CSS classes, CSS Module class names are generated and scoped to the component or module where they are imported.

This helps prevent accidental style conflicts between components.

**Project structure:**

```text
app/
├── components/
│   ├── Button.tsx
│   └── Button.module.css
├── layout.tsx
└── page.tsx
```

**Button.module.css:**

```css
.button {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background-color: #2563eb;
  color: white;
  cursor: pointer;
}

.button:hover {
  background-color: #1d4ed8;
}
```

**Button.tsx:**

```tsx
import styles from "./Button.module.css";

export default function Button() {
  return (
    <button className={styles.button}>
      Click Me
    </button>
  );
}
```

The `styles.button` reference resolves to a generated class name.

**Using CSS Modules with multiple classes:**

```css
.button {
  padding: 10px 20px;
}

.primary {
  background: blue;
  color: white;
}

.secondary {
  background: gray;
  color: white;
}
```

```tsx
import styles from "./Button.module.css";

export default function Button() {
  return (
    <div>
      <button className={`${styles.button} ${styles.primary}`}>
        Primary
      </button>

      <button className={`${styles.button} ${styles.secondary}`}>
        Secondary
      </button>
    </div>
  );
}
```

**Using conditional classes:**

```tsx
import styles from "./Button.module.css";

type ButtonProps = {
  primary?: boolean;
};

export default function Button({
  primary = false,
}: ButtonProps) {
  return (
    <button
      className={
        primary
          ? `${styles.button} ${styles.primary}`
          : styles.button
      }
    >
      Submit
    </button>
  );
}
```

CSS Modules are particularly useful for reusable components because their styles remain isolated.

# 🗁 CSS Modules with App Router

CSS Modules can be imported into components used by both Server Components and Client Components.

They do not require the `"use client"` directive.

Example:

```text
app/
├── components/
│   ├── Header.tsx
│   └── Header.module.css
├── dashboard/
│   └── page.tsx
└── layout.tsx
```

**Header.module.css:**

```css
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px;
  background: #111827;
  color: white;
}
```

**Header.tsx:**

```tsx
import styles from "./Header.module.css";

export default function Header() {
  return (
    <header className={styles.header}>
      <h1>Dashboard</h1>
      <nav>Navigation</nav>
    </header>
  );
}
```

**dashboard/page.tsx:**

```tsx
import Header from "../components/Header";

export default function DashboardPage() {
  return (
    <main>
      <Header />
      <h2>Welcome to Dashboard</h2>
    </main>
  );
}
```

The component can be rendered without introducing a client-side JavaScript boundary.

# 🗁 Component-Level Styling

Component-level styling means keeping a component's styles close to its implementation.

A common approach is colocating the component and its CSS Module.

```text
components/
├── Button/
│   ├── Button.tsx
│   └── Button.module.css
├── Card/
│   ├── Card.tsx
│   └── Card.module.css
└── Navbar/
    ├── Navbar.tsx
    └── Navbar.module.css
```

Benefits include:

* Better maintainability.
* Easier component reuse.
* Reduced CSS naming conflicts.
* Clear ownership of styles.
* Easier refactoring.

This approach works particularly well in feature-based and component-based architectures.

# 🗁 Sass and SCSS

Sass is a CSS preprocessor that provides additional features for organizing and writing styles.

Next.js supports Sass after installing the Sass package.

**Installation:**

```bash
npm install sass
```

Sass supports two syntax formats:

| Format | Extension | Syntax |
| --- | --- | --- |
| Sass | `.sass` | Indentation-based |
| SCSS | `.scss` | CSS-like syntax |

SCSS is commonly used because its syntax is similar to standard CSS.

**Example SCSS:**

```scss
$primary-color: #2563eb;
$border-radius: 8px;

.button {
  padding: 10px 20px;
  border-radius: $border-radius;
  background: $primary-color;
  color: white;

  &:hover {
    background: darkblue;
  }
}
```

**Using SCSS Modules:**

```text
components/
├── Button.tsx
└── Button.module.scss
```

```tsx
import styles from "./Button.module.scss";

export default function Button() {
  return (
    <button className={styles.button}>
      Submit
    </button>
  );
}
```

Sass is useful when a project requires variables, mixins, nesting, and other preprocessing features.

# 🗁 CSS Variables and Design Tokens

CSS custom properties allow you to define reusable values that can be accessed throughout your stylesheets.

They are useful for implementing a consistent design system.

**globals.css:**

```css
:root {
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-background: #ffffff;
  --color-text: #111827;

  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;

  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
}

body {
  background: var(--color-background);
  color: var(--color-text);
}

.button {
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-md);
  background: var(--color-primary);
}
```

**Using variables in CSS Modules:**

```css
.card {
  padding: var(--spacing-lg);
  border-radius: var(--radius-lg);
  background: var(--color-background);
  color: var(--color-text);
}
```

CSS variables can also support theme switching.

**Dark mode example:**

```css
:root {
  color-scheme: light;
  --background: #ffffff;
  --foreground: #111827;
}

[data-theme="dark"] {
  color-scheme: dark;
  --background: #111827;
  --foreground: #ffffff;
}

body {
  background: var(--background);
  color: var(--foreground);
}
```

You can apply the theme attribute to the root HTML element:

```tsx
<html lang="en" data-theme="dark">
```

For interactive theme switching, a Client Component or a dedicated theme-management solution can update the attribute.

# 🗁 CSS-in-JS

CSS-in-JS libraries allow styles to be defined or generated through JavaScript or TypeScript.

Examples include:

* styled-components.
* Emotion.
* Panda CSS.
* Other runtime or build-time styling libraries.

However, CSS-in-JS libraries differ in their compatibility with Server Components, server rendering, and streaming.

Some runtime CSS-in-JS solutions require additional configuration to collect and inject styles during rendering.

For example, a traditional styled-components component might look like this:

```tsx
"use client";

import styled from "styled-components";

const Button = styled.button`
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
`;

export default function SubmitButton() {
  return <Button>Submit</Button>;
}
```

This example requires the appropriate styled-components installation and Next.js compiler or registry configuration for the selected Next.js version.

Do not assume every CSS-in-JS library works automatically with Server Components.

# 🗁 Inline Styles

React supports inline styles through the `style` prop.

The value must be a JavaScript object using camelCase property names.

```tsx
export default function Card() {
  return (
    <div
      style={{
        padding: "20px",
        backgroundColor: "#f3f4f6",
        borderRadius: "8px",
      }}
    >
      Card Content
    </div>
  );
}
```

Inline styles are useful when values are dynamic.

```tsx
type ProgressProps = {
  percentage: number;
};

export default function Progress({
  percentage,
}: ProgressProps) {
  const normalized = Math.max(
    0,
    Math.min(100, percentage)
  );

  return (
    <div
      style={{
        width: "100%",
        height: "10px",
        backgroundColor: "#e5e7eb",
        borderRadius: "10px",
        overflow: "hidden",
      }}
    >
      <div
        style={{
          width: `${normalized}%`,
          height: "100%",
          backgroundColor: "#2563eb",
        }}
      />
    </div>
  );
}
```

Avoid using inline styles for large styling systems because they make styling harder to maintain and do not support ordinary CSS pseudo-classes or media queries.

# 🗁 Styling Server and Client Components

CSS itself does not determine whether a component must be a Server Component or Client Component.

Both component types can use CSS Modules and other supported styling approaches.

For example:

```tsx
import styles from "./Profile.module.css";

export default function Profile() {
  return (
    <section className={styles.profile}>
      <h2>User Profile</h2>
    </section>
  );
}
```

This component can remain a Server Component.

A Client Component can also import a CSS Module:

```tsx
"use client";

import { useState } from "react";
import styles from "./Counter.module.css";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button
      className={styles.button}
      onClick={() => setCount((value) => value + 1)}
    >
      Count: {count}
    </button>
  );
}
```

The styling approach does not require a client boundary. Interactivity and browser-dependent behavior determine when `"use client"` is needed.

# 🗁 Styling Best Practices

Follow these practices when designing a Next.js styling architecture:

* Use global CSS for application-wide styles.
* Use CSS Modules for component-specific styles.
* Keep component styles close to their components.
* Define reusable design tokens with CSS variables.
* Avoid unnecessary global selectors.
* Use consistent naming conventions.
* Prefer reusable components over duplicated styles.
* Keep responsive styles organized.
* Maintain accessible color contrast and visible focus states.
* Avoid excessive inline styling.
* Choose styling libraries based on project requirements.
* Avoid mixing too many styling approaches without a clear reason.

# 🗁 Choosing the Right Styling Approach

| Requirement | Recommended approach |
| --- | --- |
| Global typography and resets | Global CSS |
| Isolated component styles | CSS Modules |
| Complex CSS preprocessing | Sass / SCSS |
| Utility-first development | Tailwind CSS |
| Dynamic values | Inline styles or CSS variables |
| Runtime component styling | Compatible CSS-in-JS library |
| Shared theme system | CSS variables and design tokens |

For most Next.js applications, global CSS combined with CSS Modules or Tailwind CSS provides a practical and maintainable foundation.

# 🗁 Practical Exercises

**Exercise: Create a global stylesheet**

* Configure global colors and typography.
* Add a CSS reset.
* Define reusable CSS variables.
* Import the stylesheet into the root layout.

**Exercise: Build reusable components with CSS Modules**

Create the following components:

```text
components/
├── Button/
│   ├── Button.tsx
│   └── Button.module.css
├── Card/
│   ├── Card.tsx
│   └── Card.module.css
└── Navbar/
    ├── Navbar.tsx
    └── Navbar.module.css
```

Implement reusable styles for each component.

**Exercise: Implement dark mode**

* Define light and dark theme variables.
* Create a theme-switching Client Component.
* Update the root HTML element's theme attribute.
* Verify that component styles respond to the theme.

**Exercise: Build a responsive dashboard**

* Use global CSS for typography and design tokens.
* Use CSS Modules for dashboard components.
* Create a responsive sidebar.
* Build reusable cards and buttons.
* Add visible keyboard focus states.

# 🗁 Key Takeaways

* Next.js supports multiple CSS styling strategies.
* Global CSS is appropriate for application-wide styles.
* CSS Modules provide component-level style isolation.
* Sass adds preprocessing capabilities.
* CSS variables help build reusable design systems and themes.
* CSS-in-JS requires library-specific compatibility and configuration.
* Server Components and Client Components can both use supported CSS approaches.
* A consistent styling architecture improves maintainability and scalability.
