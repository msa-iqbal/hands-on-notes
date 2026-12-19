# Tailwind CSS

Tailwind CSS is a utility-first CSS framework that allows developers to build user interfaces by composing small, reusable utility classes directly in HTML or component markup.

Instead of writing separate CSS rules for every component, developers use predefined classes to control:

* Layout.
* Spacing.
* Typography.
* Colors.
* Backgrounds.
* Borders.
* Flexbox.
* CSS Grid.
* Responsive behavior.
* Hover, focus, and other interactive states.

Tailwind CSS generates the CSS required by the utility classes detected in project source files.

It is commonly used with React, Next.js, Vue, and other frontend frameworks.

This document focuses on integrating Tailwind CSS into frontend applications and using it effectively in component-based architectures.

# 🗁 What Is Tailwind CSS?

Traditional CSS separates styling rules from markup.

Example:

```html
<button class="save-button">Save</button>
```

```css
.save-button {
  background-color: #2563eb;
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.save-button:hover {
  background-color: #1d4ed8;
}
```

With Tailwind CSS, the same styling can be expressed using utility classes:

```html
<button class="rounded-md border-0 bg-blue-600 px-4 py-2.5 text-white hover:bg-blue-700">
  Save
</button>
```

Each utility class represents a specific styling responsibility.

For example:

| Class | CSS responsibility |
| --- | --- |
| `bg-blue-600` | Background color |
| `text-white` | Text color |
| `px-4` | Horizontal padding |
| `py-2.5` | Vertical padding |
| `rounded-md` | Border radius |
| `hover:bg-blue-700` | Hover background color |

Tailwind CSS provides a consistent styling vocabulary without requiring a separate class definition for every component.

# 🗁 Tailwind CSS v4

Tailwind CSS v4 introduced a CSS-first configuration approach.

The main CSS entry point uses:

```css
@import "tailwindcss";
```

Theme customization is commonly performed directly in CSS using `@theme`.

Example:

```css
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --font-display: "Inter", sans-serif;
  --radius-card: 12px;
}
```

These theme variables generate corresponding utilities.

For example:

```html
<div class="bg-brand font-display rounded-card">
  Welcome
</div>
```

Tailwind CSS v4 also provides automatic source detection, so a basic project generally does not require manually defining content paths.

# 🗁 Installation with Vite

For React applications using Vite, install Tailwind CSS and its Vite plugin.

Install packages:

```bash
npm install tailwindcss @tailwindcss/vite
```

Configure the Vite plugin:

```ts
// vite.config.ts

import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
});
```

Add Tailwind CSS to the main stylesheet:

```css
/* src/index.css */

@import "tailwindcss";
```

Import the stylesheet into the application entry point:

```tsx
// src/main.tsx

import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(
  document.getElementById("root")!
).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Start the development server:

```bash
npm run dev
```

Tailwind CSS is now available throughout the application.

# 🗁 Installation with Next.js

For Next.js applications using the App Router, install Tailwind CSS and its PostCSS integration.

Install packages:

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

Configure PostCSS:

```js
// postcss.config.mjs

const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

Import Tailwind CSS into the global stylesheet:

```css
/* app/globals.css */

@import "tailwindcss";
```

Import the stylesheet from the root layout:

```tsx
// app/layout.tsx

import "./globals.css";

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

Start the development server:

```bash
npm run dev
```

Tailwind utilities can now be used in Server Components and Client Components.

# 🗁 Basic Utility Classes

Tailwind CSS provides utilities for common CSS properties.

Examples:

```html
<div class="p-4">
  Padding
</div>

<div class="m-4">
  Margin
</div>

<div class="flex">
  Flex container
</div>

<div class="grid grid-cols-3 gap-4">
  Grid layout
</div>

<p class="text-lg font-semibold text-gray-800">
  Styled text
</p>

<div class="rounded-lg border border-gray-300 shadow-md">
  Styled card
</div>
```

A utility class generally maps to one or more CSS declarations.

The benefit is that developers can build layouts without repeatedly creating custom CSS selectors.

# 🗁 Responsive Design

Tailwind CSS uses responsive prefixes to apply utilities at specific viewport widths.

Common default breakpoints include:

| Prefix | Minimum viewport width |
| --- | ---: |
| `sm:` | 640px |
| `md:` | 768px |
| `lg:` | 1024px |
| `xl:` | 1280px |
| `2xl:` | 1536px |

Example:

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
  <div class="rounded-lg bg-white p-4">Card One</div>
  <div class="rounded-lg bg-white p-4">Card Two</div>
  <div class="rounded-lg bg-white p-4">Card Three</div>
</div>
```

Behavior:

* Mobile: one column.
* Medium screens: two columns.
* Large screens: three columns.

Tailwind's responsive approach is mobile-first.

An unprefixed utility applies by default. A prefixed utility overrides or supplements it at the specified breakpoint and above.

# 🗁 Hover, Focus, and Other States

Tailwind CSS supports state variants for interactive styling.

Example:

```html
<button
  class="rounded-md bg-blue-600 px-4 py-2 text-white
         hover:bg-blue-700
         focus-visible:outline-2
         focus-visible:outline-offset-2
         focus-visible:outline-blue-600
         active:bg-blue-800
         disabled:cursor-not-allowed
         disabled:opacity-50"
>
  Submit
</button>
```

Common state variants:

| Variant | Purpose |
| --- | --- |
| `hover:` | Pointer hover |
| `focus:` | Focused element |
| `focus-visible:` | Keyboard-visible focus |
| `active:` | Active interaction |
| `disabled:` | Disabled element |
| `checked:` | Checked form control |
| `invalid:` | Invalid form control |
| `first:` | First child |
| `last:` | Last child |
| `group-hover:` | Parent group hovered |
| `peer-checked:` | Peer element checked |

These variants make interactive styling easier to maintain.

# 🗁 Tailwind CSS with React

Tailwind CSS works naturally with React because JSX accepts class strings through the `className` attribute.

Example:

```tsx
type ButtonProps = {
  children: React.ReactNode;
};

export function Button({ children }: ButtonProps) {
  return (
    <button className="rounded-md bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
      {children}
    </button>
  );
}
```

A reusable component can encapsulate both behavior and visual styling.

# 🗁 Conditional Classes in React

React applications often need to change styles based on component state or props.

Example:

```tsx
type ButtonProps = {
  primary?: boolean;
  children: React.ReactNode;
};

export function Button({
  primary = true,
  children,
}: ButtonProps) {
  return (
    <button
      className={
        primary
          ? "bg-blue-600 text-white hover:bg-blue-700"
          : "bg-gray-200 text-gray-900 hover:bg-gray-300"
      }
    >
      {children}
    </button>
  );
}
```

This approach works well for a small number of conditions.

For larger components, a class composition utility can improve readability.

# 🗁 Using clsx

`clsx` is a small utility for conditionally constructing class strings.

Installation:

```bash
npm install clsx
```

Example:

```tsx
import clsx from "clsx";

type ButtonProps = {
  primary?: boolean;
  disabled?: boolean;
  children: React.ReactNode;
};

export function Button({
  primary,
  disabled,
  children,
}: ButtonProps) {
  return (
    <button
      disabled={disabled}
      className={clsx(
        "rounded-md px-4 py-2 font-medium",
        primary
          ? "bg-blue-600 text-white"
          : "bg-gray-200 text-gray-900",
        disabled && "cursor-not-allowed opacity-50"
      )}
    >
      {children}
    </button>
  );
}
```

`clsx` combines conditional class names but does not resolve conflicting Tailwind utilities.

# 🗁 Using tailwind-merge

`tailwind-merge` removes conflicting Tailwind utility classes according to its conflict-resolution rules.

Installation:

```bash
npm install tailwind-merge
```

Example:

```tsx
import { twMerge } from "tailwind-merge";

const className = twMerge(
  "px-4 py-2 bg-blue-600",
  "px-6 bg-red-600"
);

console.log(className);
```

The resulting classes retain the later conflicting padding and background utilities.

A common reusable component pattern combines `clsx` and `tailwind-merge`.

```tsx
import clsx, { type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Usage:

```tsx
type ButtonProps = {
  className?: string;
  children: React.ReactNode;
};

export function Button({
  className,
  children,
}: ButtonProps) {
  return (
    <button
      className={cn(
        "rounded-md bg-blue-600 px-4 py-2 text-white",
        "hover:bg-blue-700",
        className
      )}
    >
      {children}
    </button>
  );
}
```

Now consumers can customize the component without accidentally retaining conflicting utilities.

# 🗁 Dynamic Class Names

Tailwind CSS detects utility class names by scanning source files.

It does not execute application JavaScript to discover every possible class.

This pattern is problematic:

```tsx
type Color = "red" | "blue" | "green";

function Button({ color }: { color: Color }) {
  return (
    <button className={`bg-${color}-600 text-white`}>
      Save
    </button>
  );
}
```

The complete utility class names may not appear in the source, so Tailwind may not generate the expected CSS.

Use complete class names instead:

```tsx
const colorClasses = {
  red: "bg-red-600 hover:bg-red-700",
  blue: "bg-blue-600 hover:bg-blue-700",
  green: "bg-green-600 hover:bg-green-700",
} as const;

type Color = keyof typeof colorClasses;

function Button({ color }: { color: Color }) {
  return (
    <button className={`${colorClasses[color]} text-white`}>
      Save
    </button>
  );
}
```

This ensures the utility class names are statically detectable.

For values that are genuinely arbitrary at runtime, consider CSS custom properties:

```tsx
type CardProps = {
  color: string;
};

export function Card({ color }: CardProps) {
  return (
    <div
      style={{ "--card-color": color } as React.CSSProperties}
      className="border-l-4 border-[var(--card-color)] p-4"
    >
      Dynamic card
    </div>
  );
}
```

This keeps the CSS utility static while allowing the value to change dynamically.

# 🗁 Custom CSS with Tailwind

Tailwind CSS does not eliminate the need for custom CSS.

You can write ordinary CSS alongside Tailwind utilities.

Example:

```css
@import "tailwindcss";

.custom-card {
  background: white;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgb(0 0 0 / 8%);
}
```

Usage:

```html
<div class="custom-card">
  Custom styled card
</div>
```

Use custom CSS when:

* A style is too complex for existing utilities.
* A reusable semantic selector improves readability.
* You need advanced CSS features.
* You are integrating a third-party stylesheet.

# 🗁 Custom Utilities

Tailwind CSS v4 provides the `@utility` directive for defining custom utilities.

Example:

```css
@import "tailwindcss";

@utility text-shadow {
  text-shadow: 2px 2px 4px rgb(0 0 0 / 30%);
}
```

Usage:

```html
<h1 class="text-shadow text-3xl font-bold">
  Welcome
</h1>
```

Custom utilities can also support variants when their definitions are compatible with Tailwind's utility processing.

Use `@utility` when you want a custom class to participate in Tailwind's utility system.

# 🗁 Source Detection

Tailwind CSS v4 automatically detects source files in most standard project structures.

However, some projects may need explicit source registration.

Use `@source` to register additional source paths.

Example:

```css
@import "tailwindcss";

@source "../shared-components";
```

You can also explicitly include utility candidates:

```css
@source inline("underline");
@source inline("font-semibold");
@source inline("text-blue-600");
```

This is useful when utility classes are stored in locations that automatic detection does not cover or when classes are required by external templates.

# 🗁 Dark Mode

Tailwind CSS supports dark mode through the `dark:` variant.

By default, the variant follows the user's operating system preference through `prefers-color-scheme`.

Example:

```html
<div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-white">
  Dark mode content
</div>
```

For class-based dark mode, configure the variant in your CSS:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Then apply the `dark` class to an ancestor element:

```html
<html class="dark">
  <body>
    <div class="bg-white text-black dark:bg-gray-900 dark:text-white">
      Theme-aware content
    </div>
  </body>
</html>
```

This approach allows the application to control dark mode independently of the operating system preference.

# 🗁 Tailwind CSS with Design Systems

Tailwind CSS can support a design system through centralized theme values and reusable components.

Example:

```css
@import "tailwindcss";

@theme {
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-success: #16a34a;
  --color-danger: #dc2626;

  --radius-card: 12px;
  --radius-button: 8px;
}
```

These values can be used through generated utility classes.

```tsx
export function Card() {
  return (
    <div className="rounded-card border border-secondary bg-white p-6">
      <h2 className="text-primary text-xl font-semibold">
        Dashboard
      </h2>
    </div>
  );
}
```

A design system can combine:

* Theme variables.
* Reusable React components.
* Consistent spacing and typography.
* Accessibility requirements.
* Component variants.
* Shared interaction patterns.

Tailwind provides the styling foundation, while component architecture provides the reusable interface.

# 🗁 Common Mistakes

**Using dynamically constructed utility names**

Avoid building incomplete class strings such as `bg-${color}-500`.

Use complete class names in mappings.

**Putting every style in one component**

Large class strings can make components difficult to understand.

Extract reusable components when a pattern is repeated or has a meaningful interface.

**Ignoring accessibility states**

Do not style only the hover state.

Include visible keyboard focus, disabled states, and appropriate contrast.

**Overusing arbitrary values**

Classes such as `w-[347px]` are useful when necessary, but excessive arbitrary values can weaken design consistency.

Prefer shared theme values and standard utilities where practical.

**Repeating long class strings**

Repeated styling is a sign that a reusable component or abstraction may be appropriate.

**Assuming Tailwind replaces CSS**

Tailwind works alongside CSS. Understanding CSS fundamentals remains essential.

# 🗁 Best Practices

* Use Tailwind's responsive and state variants consistently.
* Define shared design values using `@theme`.
* Keep utility classes statically detectable.
* Use `clsx` for conditional class composition.
* Use `tailwind-merge` when component consumers need to override conflicting utilities.
* Extract reusable components for repeated interface patterns.
* Use custom CSS when it improves clarity or handles advanced requirements.
* Maintain accessible focus and interaction states.
* Avoid unnecessary arbitrary values.
* Organize large components into smaller, focused components.
* Keep application logic separate from presentation concerns.
* Use the official installation method appropriate for the framework.

# 🗁 Practical Exercises

**Exercise: Build a Responsive Card**

Create a card using Tailwind CSS.

Include:

* Image.
* Title.
* Description.
* Action button.
* Responsive layout.
* Hover effect.

**Exercise: Create a Reusable Button**

Build a React Button component supporting:

* Primary.
* Secondary.
* Danger.
* Disabled.
* Custom class names.

Use `clsx` and `tailwind-merge`.

**Exercise: Build a Responsive Navigation Bar**

Create a navigation bar with:

* Desktop navigation.
* Mobile menu.
* Active link styling.
* Hover states.
* Keyboard focus states.

**Exercise: Implement Dark Mode**

Create a theme toggle that switches between light and dark themes using the class-based dark variant.

**Exercise: Create a Mini Design System**

Define theme values for:

* Colors.
* Typography.
* Border radius.
* Spacing.
* Shadows.

Then create reusable Button, Card, Input, and Badge components.

# 🗁 Key Takeaways

* Tailwind CSS is a utility-first CSS framework.
* It allows developers to style interfaces directly through utility classes.
* Tailwind CSS v4 uses a CSS-first configuration approach.
* `@import "tailwindcss";` is the primary stylesheet entry point.
* `@theme` defines theme variables and generates related utilities.
* Responsive and state variants make common styling patterns straightforward.
* React components can encapsulate reusable Tailwind styles.
* `clsx` helps construct conditional class strings.
* `tailwind-merge` resolves conflicting Tailwind utility classes.
* Dynamic utility names must remain statically detectable.
* Custom CSS and `@utility` extend Tailwind when necessary.
* A consistent theme and reusable component architecture help scale Tailwind projects.

Tailwind CSS makes styling efficient by providing a consistent utility vocabulary. Its strongest results come from combining utility classes with thoughtful component design, reusable patterns, and a well-defined design system.
