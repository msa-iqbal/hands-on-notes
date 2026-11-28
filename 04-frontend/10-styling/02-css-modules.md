# CSS Modules

CSS Modules is a CSS styling approach that provides locally scoped class names by default.

It allows developers to write ordinary CSS while preventing class-name conflicts between different components.

CSS Modules are particularly useful in component-based applications such as React and Next.js, where multiple components may define similar class names.

# 🗁 What Are CSS Modules?

In traditional CSS, class names are global by default.

For example, consider two stylesheets:

```css
/* Button.css */
.title {
  color: blue;
}
```

```css
/* Card.css */
.title {
  color: red;
}
```

Both stylesheets define `.title`.

If both are loaded into the same document, their rules can conflict. The final appearance depends on the cascade, specificity, and source order.

CSS Modules solve this problem by generating unique class names for locally scoped CSS classes.

For example:

```text
Button_title__a8f3k
Card_title__p2x7m
```

The original class name remains meaningful in the source code, but the build system transforms it into a unique name.

# 🗁 How CSS Modules Work

CSS Modules are processed by the application's build system.

The process generally works as follows:

* A CSS file is named using the `.module.css` extension.
* The build system identifies it as a CSS Module.
* Class and animation names are transformed into locally scoped identifiers.
* The generated class names are exported as a JavaScript object.
* Components import that object and use its properties in their markup.

Consider this file:

```text
Button.module.css
```

CSS:

```css
.button {
  padding: 10px 16px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
}
```

React component:

```tsx
import styles from "./Button.module.css";

export function Button() {
  return (
    <button className={styles.button}>
      Click me
    </button>
  );
}
```

The imported `styles` object contains the generated class name.

Conceptually:

```javascript
{
  button: "Button_button__a8f3k"
}
```

The browser receives the generated class rather than the original local class name.

# 🗁 Setting Up CSS Modules in React

CSS Modules are supported by many modern frontend build tools, including Vite and Next.js.

For a Vite React application, no additional CSS Modules package is normally required.

Create a component:

```text
src/
└── components/
    └── Button/
        ├── Button.tsx
        └── Button.module.css
```

Define the styles:

```css
/* Button.module.css */

.button {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  background-color: #2563eb;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

.button:hover {
  background-color: #1d4ed8;
}
```

Import and apply the styles:

```tsx
import styles from "./Button.module.css";

export function Button() {
  return (
    <button className={styles.button}>
      Save
    </button>
  );
}
```

The `.module.css` extension tells the build system to process the file as a CSS Module.

# 🗁 CSS Modules with Multiple Classes

A component may require multiple CSS classes.

For example:

```css
.button {
  padding: 12px 20px;
  border-radius: 8px;
}

.primary {
  background: #2563eb;
  color: white;
}

.large {
  font-size: 18px;
}
```

Apply multiple classes using template literals:

```tsx
import styles from "./Button.module.css";

export function Button() {
  return (
    <button className={`${styles.button} ${styles.primary} ${styles.large}`}>
      Submit
    </button>
  );
}
```

The resulting element receives all three generated class names.

For more complex conditional combinations, a helper library such as `clsx` can improve readability.

```tsx
import clsx from "clsx";
import styles from "./Button.module.css";

type ButtonProps = {
  variant?: "primary" | "secondary";
  disabled?: boolean;
};

export function Button({
  variant = "primary",
  disabled = false,
}: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        styles[variant],
        disabled && styles.disabled,
      )}
      disabled={disabled}
    >
      Submit
    </button>
  );
}
```

This approach keeps conditional class logic readable.

# 🗁 CSS Modules with Component Variants

Reusable components frequently need different visual variants.

CSS Modules can organize these variations using separate classes.

CSS:

```css
.button {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
}

.primary {
  background: #2563eb;
  color: white;
}

.secondary {
  background: #e2e8f0;
  color: #1e293b;
}

.danger {
  background: #dc2626;
  color: white;
}
```

Component:

```tsx
import styles from "./Button.module.css";

type ButtonVariant = "primary" | "secondary" | "danger";

type ButtonProps = {
  children: React.ReactNode;
  variant?: ButtonVariant;
};

export function Button({
  children,
  variant = "primary",
}: ButtonProps) {
  return (
    <button className={`${styles.button} ${styles[variant]}`}>
      {children}
    </button>
  );
}
```

Usage:

```tsx
<Button variant="primary">Save</Button>

<Button variant="secondary">Cancel</Button>

<Button variant="danger">Delete</Button>
```

This pattern separates component structure from visual variations.

# 🗁 CSS Modules with Conditional Styling

CSS Modules work well with conditional rendering and component state.

Example:

```css
.button {
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  background: #2563eb;
  color: white;
}

.loading {
  opacity: 0.6;
  cursor: wait;
}

.disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
```

React component:

```tsx
import clsx from "clsx";
import styles from "./Button.module.css";

type ButtonProps = {
  loading?: boolean;
  disabled?: boolean;
};

export function Button({
  loading = false,
  disabled = false,
}: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        loading && styles.loading,
        disabled && styles.disabled,
      )}
      disabled={disabled || loading}
    >
      {loading ? "Loading..." : "Submit"}
    </button>
  );
}
```

The component applies styling based on its current state.

# 🗁 CSS Modules with Nested Selectors

CSS Modules support ordinary CSS selectors, including descendant and child selectors.

Example:

```css
.card {
  padding: 20px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.card .title {
  font-size: 20px;
  font-weight: 700;
}

.card .description {
  color: #64748b;
}
```

Component:

```tsx
import styles from "./Card.module.css";

export function Card() {
  return (
    <article className={styles.card}>
      <h2 className={styles.title}>
        Product
      </h2>

      <p className={styles.description}>
        Product description.
      </p>
    </article>
  );
}
```

Both `.card` and `.title` are locally scoped.

The build system transforms their class names while preserving the selector relationship.

Although nesting is supported, avoid unnecessarily deep selectors.

Prefer clear, simple component styles that do not depend excessively on the internal HTML structure.

# 🗁 Global Styles in CSS Modules

CSS Modules scope local class names, but sometimes an application needs to target global classes or elements.

The `:global()` syntax allows developers to define selectors that should remain global.

Example:

```css
:global(body) {
  margin: 0;
  font-family: system-ui, sans-serif;
}

:global(.theme-dark) {
  background: #0f172a;
  color: white;
}
```

A global class can also be referenced within a locally scoped selector:

```css
.card :global(.external-widget) {
  margin-top: 16px;
}
```

The global selector is not transformed into a local CSS Module class.

Use global selectors carefully because they can affect unrelated parts of the application.

For application-wide resets, typography, and shared global rules, a dedicated global stylesheet is usually clearer.

# 🗁 CSS Modules with Composition

CSS Modules support class composition through the `composes` declaration.

This allows one local class to reuse declarations from another local class.

Example:

```css
/* shared.module.css */

.baseButton {
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  font-weight: 600;
}
```

Another module:

```css
/* button.module.css */

.primaryButton {
  composes: baseButton from "./shared.module.css";

  background: #2563eb;
  color: white;
}
```

The exported `primaryButton` class includes the generated class names associated with the composed classes.

Usage:

```tsx
import styles from "./button.module.css";

export function Button() {
  return (
    <button className={styles.primaryButton}>
      Save
    </button>
  );
}
```

Composition can reduce duplicated declarations.

However, it should not become a complicated dependency system. If a shared styling abstraction becomes difficult to understand, consider design tokens or a reusable component instead.

# 🗁 CSS Modules with CSS Variables

CSS Modules can use CSS custom properties to share values and support dynamic styling.

Example:

```css
/* Button.module.css */

.button {
  background: var(--button-background, #2563eb);
  color: var(--button-color, white);
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
}
```

Component:

```tsx
import type { CSSProperties } from "react";
import styles from "./Button.module.css";

type ButtonProps = {
  background: string;
  color: string;
};

export function Button({
  background,
  color,
}: ButtonProps) {
  const style = {
    "--button-background": background,
    "--button-color": color,
  } as CSSProperties;

  return (
    <button className={styles.button} style={style}>
      Custom Button
    </button>
  );
}
```

This approach allows component styles to remain locally scoped while accepting dynamic values.

For large design systems, shared CSS variables are especially useful for themes and design tokens.

# 🗁 CSS Modules with Media Queries

Responsive styles work normally inside CSS Modules.

Example:

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

The classes remain locally scoped regardless of the media query.

CSS Modules do not introduce a separate responsive design system. They use standard CSS capabilities.

# 🗁 CSS Modules in Next.js

Next.js supports CSS Modules directly.

Create a module stylesheet:

```text
app/
└── components/
    └── Button/
        ├── Button.tsx
        └── Button.module.css
```

CSS:

```css
.button {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: white;
}
```

Component:

```tsx
import styles from "./Button.module.css";

export function Button() {
  return (
    <button className={styles.button}>
      Save
    </button>
  );
}
```

Use the component in a page:

```tsx
import { Button } from "./components/Button/Button";

export default function Page() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Button />
    </main>
  );
}
```

Next.js handles CSS Module compilation and class-name generation.

CSS Modules can be imported by both Server Components and Client Components.

They do not require a component to use the `"use client"` directive.

# 🗁 CSS Modules and TypeScript

TypeScript projects can use CSS Modules without sacrificing type safety.

Some build tools automatically provide types for imported CSS Module classes. Others may require declaration files or additional tooling.

A basic declaration file can look like this:

```typescript
// global.d.ts

declare module "*.module.css" {
  const classes: {
    readonly [key: string]: string;
  };

  export default classes;
}
```

Now TypeScript understands imports such as:

```tsx
import styles from "./Button.module.css";

export function Button() {
  return (
    <button className={styles.button}>
      Save
    </button>
  );
}
```

The basic declaration allows arbitrary class-name access, so misspelled class names may not always produce useful type errors.

For stricter checking, use tooling that generates specific TypeScript definitions from CSS Module files.

# 🗁 CSS Modules vs Global CSS

| Feature | Global CSS | CSS Modules |
| --- | --- | --- |
| Class-name scope | Global by default | Local by default |
| Naming conflicts | More likely | Greatly reduced |
| Component isolation | Must be managed manually | Built into class scoping |
| Reusability | Through shared selectors | Through imports and composition |
| Learning curve | Low | Low |
| Build processing | Depends on tooling | Requires CSS Module support |
| Best use | Resets and shared foundations | Component-specific styling |

Global CSS remains useful for application-wide foundations.

CSS Modules are useful when component styles should remain isolated.

They complement each other rather than competing as mutually exclusive approaches.

# 🗁 CSS Modules vs CSS-in-JS

CSS Modules and CSS-in-JS both support component-oriented styling, but they use different approaches.

| Feature | CSS Modules | CSS-in-JS |
| --- | --- | --- |
| Styling language | CSS | Usually JavaScript or CSS syntax in JavaScript |
| Scope | Local class names | Depends on library |
| Runtime styling | Usually no runtime styling engine required | Depends on library |
| Dynamic values | CSS variables and conditional classes | Often JavaScript-driven |
| Build processing | CSS Module transformation | Library-specific processing |
| CSS knowledge | Standard CSS | CSS plus library APIs |

CSS Modules are often a good choice when a project needs ordinary CSS with local scoping.

CSS-in-JS may be useful when dynamic styling and JavaScript-based styling abstractions are important requirements.

# 🗁 Advantages of CSS Modules

**Local class-name scoping**

Reduces accidental class-name collisions.

**Standard CSS**

Developers can use familiar CSS selectors, properties, media queries, and pseudo-classes.

**Component isolation**

Styles can remain close to the components that use them.

**No required styling runtime**

CSS Modules generally compile into CSS during the build process.

**Good framework support**

They are supported by common frontend tooling, including Vite and Next.js.

**Flexible composition**

Styles can be combined through classes, CSS variables, and supported composition features.

# 🗁 Limitations of CSS Modules

**Additional stylesheet files**

Each styled component may require a separate CSS Module file.

**Generated class names**

Browser developer tools show transformed class names rather than only the original names.

**Dynamic styling requires planning**

Highly dynamic values may need CSS variables or conditional class selection.

**Global styles still require management**

CSS Modules do not eliminate the need for global styling conventions.

**Not a complete design system**

They solve class-name scoping, not design consistency, component APIs, or application-wide visual architecture.

# 🗁 CSS Modules Best Practices

* Use the `.module.css` extension consistently.
* Keep component styles close to their components.
* Prefer descriptive local class names.
* Avoid unnecessarily complex selectors.
* Use CSS variables for shared values.
* Keep global styles in dedicated global stylesheets.
* Use conditional class composition for component states.
* Use `clsx` when conditional class combinations become complex.
* Avoid excessive use of `:global()`.
* Avoid duplicating common styling rules.
* Use responsive media queries normally.
* Keep component styles independent of unrelated page structures.
* Use TypeScript declarations or generated types where appropriate.
* Do not introduce CSS Modules simply to replace every existing styling technique; choose them where local scoping provides value.

# 🗁 Practical Exercises

**Exercise: Create a Button Component**

Create a reusable React Button component using CSS Modules.

Support:

* Primary variant.
* Secondary variant.
* Danger variant.
* Disabled state.
* Hover state.
* Focus-visible state.

**Exercise: Build a Card Component**

Create a ProductCard component with:

* Image.
* Title.
* Description.
* Price.
* Action button.

Keep all component-specific classes locally scoped.

**Exercise: Implement Responsive Styling**

Create a responsive product grid using CSS Modules.

Requirements:

* One column on small screens.
* Two columns on medium screens.
* Three columns on larger screens.

**Exercise: Implement Dynamic Styling**

Create a Button component that accepts custom background and text colors through CSS custom properties.

**Exercise: Organize Global and Local Styles**

Create an application containing:

* Global reset.
* Global typography.
* Shared CSS variables.
* Locally scoped Button styles.
* Locally scoped Card styles.

Verify that similarly named classes in different modules do not conflict.

# 🗁 Key Takeaways

* CSS Modules provide locally scoped CSS class names.
* The `.module.css` extension identifies a CSS Module in supported build systems.
* Imported styles are exposed through a JavaScript object.
* Generated class names help prevent accidental naming conflicts.
* CSS Modules support standard CSS features, including media queries and pseudo-classes.
* Multiple classes can be combined conditionally.
* `:global()` allows intentional access to global selectors.
* CSS variables provide a convenient way to support dynamic values and shared design tokens.
* React and Next.js support component-level CSS Modules.
* CSS Modules work alongside global CSS rather than replacing it.
* They provide styling isolation but do not replace a complete design system.

CSS Modules offer a practical balance between traditional CSS and component-based development: familiar stylesheet syntax with predictable local scoping.
