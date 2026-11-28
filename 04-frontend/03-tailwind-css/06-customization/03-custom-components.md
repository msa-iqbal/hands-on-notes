# Custom Components in Tailwind CSS

Custom components are reusable interface elements built by combining HTML, CSS, JavaScript, and Tailwind utility classes.

In real-world applications, developers repeatedly build similar interface elements, such as buttons, cards, navigation bars, forms, modals, and dropdowns.

Instead of recreating these elements throughout an application, developers can build reusable components with consistent styling and behavior.

Tailwind CSS provides a utility-first approach to styling these components. React and other frontend frameworks make it possible to encapsulate their structure, styling, and behavior into reusable units.

This guide follows **Tailwind CSS v4** and uses React with TypeScript for component examples.

# 🗁 What Are Custom Components?

A custom component is a reusable UI element created to fulfill a particular interface responsibility.

For example, a button might contain:

* Background color.
* Text color.
* Padding.
* Border radius.
* Font weight.
* Hover behavior.
* Focus behavior.
* Disabled state.

Instead of repeating these styles everywhere, you can create a reusable component.

Example:

```tsx
function PrimaryButton() {
  return (
    <button className="rounded-lg bg-blue-600 px-5 py-3 font-semibold text-white hover:bg-blue-700">
      Get Started
    </button>
  );
}

export default PrimaryButton;
```

Usage:

```tsx
function App() {
  return (
    <div>
      <PrimaryButton />
      <PrimaryButton />
    </div>
  );
}
```

The same component can be reused throughout the application.

# 🗁 Why Build Custom Components?

Custom components provide several benefits.

**Reusability**

Write the component once and reuse it in multiple locations.

**Consistency**

Maintain consistent colors, spacing, typography, and interaction patterns.

**Maintainability**

Update the component implementation in one place instead of modifying multiple copies.

**Scalability**

Build larger interfaces from smaller, independently understandable components.

**Separation of concerns**

Keep component responsibilities organized and avoid mixing unrelated interface logic.

# 🗁 Component Styling Approaches

There are several ways to style reusable components with Tailwind CSS.

Common approaches include:

* Inline utility classes.
* Reusable React components.
* Component variants.
* Conditional class names.
* Custom CSS classes.
* Design-system components.

The appropriate approach depends on component complexity and project requirements.

# 🗁 Building a Reusable Button

Buttons are among the most common reusable components.

A simple implementation:

```tsx
type ButtonProps = {
  children: React.ReactNode;
};

function Button({ children }: ButtonProps) {
  return (
    <button className="rounded-lg bg-blue-600 px-5 py-3 font-semibold text-white hover:bg-blue-700">
      {children}
    </button>
  );
}

export default Button;
```

Usage:

```tsx
<Button>
  Save Changes
</Button>

<Button>
  Submit Form
</Button>
```

The component accepts different content through its `children` prop.

# 🗁 Adding Button Variants

Real applications usually require different button styles.

For example:

* Primary.
* Secondary.
* Danger.
* Outline.
* Ghost.

You can implement these variants using a lookup object.

```tsx
import type { ReactNode } from "react";

type ButtonVariant =
  | "primary"
  | "secondary"
  | "danger"
  | "outline"
  | "ghost";

type ButtonProps = {
  children: ReactNode;
  variant?: ButtonVariant;
};

const variants: Record<ButtonVariant, string> = {
  primary:
    "bg-blue-600 text-white hover:bg-blue-700",

  secondary:
    "bg-gray-200 text-gray-900 hover:bg-gray-300",

  danger:
    "bg-red-600 text-white hover:bg-red-700",

  outline:
    "border border-gray-300 bg-transparent text-gray-900 hover:bg-gray-100",

  ghost:
    "bg-transparent text-gray-700 hover:bg-gray-100",
};

function Button({
  children,
  variant = "primary",
}: ButtonProps) {
  return (
    <button
      className={`rounded-lg px-5 py-3 font-semibold transition-colors ${variants[variant]}`}
    >
      {children}
    </button>
  );
}

export default Button;
```

Usage:

```tsx
<Button variant="primary">
  Save
</Button>

<Button variant="secondary">
  Cancel
</Button>

<Button variant="danger">
  Delete
</Button>

<Button variant="outline">
  Learn More
</Button>

<Button variant="ghost">
  Settings
</Button>
```

The lookup object contains complete, statically detectable class names, allowing Tailwind to generate the required CSS.

# 🗁 Adding Button Sizes

A reusable component may also support multiple sizes.

```tsx
import type { ReactNode } from "react";

type ButtonSize = "sm" | "md" | "lg";

type ButtonProps = {
  children: ReactNode;
  size?: ButtonSize;
};

const sizes: Record<ButtonSize, string> = {
  sm: "px-3 py-1.5 text-sm",
  md: "px-5 py-2.5 text-base",
  lg: "px-7 py-3.5 text-lg",
};

function Button({
  children,
  size = "md",
}: ButtonProps) {
  return (
    <button
      className={`rounded-lg bg-blue-600 font-semibold text-white hover:bg-blue-700 ${sizes[size]}`}
    >
      {children}
    </button>
  );
}

export default Button;
```

Usage:

```tsx
<Button size="sm">
  Small
</Button>

<Button size="md">
  Medium
</Button>

<Button size="lg">
  Large
</Button>
```

You can combine variants and sizes in one component API.

# 🗁 Supporting Native Button Attributes

A reusable button should support native HTML button attributes.

This includes:

* `type`
* `disabled`
* `onClick`
* `name`
* `value`
* `aria-label`

React's `ComponentPropsWithoutRef` can provide these attributes automatically.

```tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "danger";
};

const variants = {
  primary: "bg-blue-600 hover:bg-blue-700",
  danger: "bg-red-600 hover:bg-red-700",
};

function Button({
  children,
  variant = "primary",
  className = "",
  type = "button",
  ...props
}: ButtonProps) {
  return (
    <button
      type={type}
      className={`rounded-lg px-5 py-3 font-semibold text-white transition-colors disabled:cursor-not-allowed disabled:opacity-50 ${variants[variant]} ${className}`}
      {...props}
    >
      {children}
    </button>
  );
}

export default Button;
```

Usage:

```tsx
<Button onClick={() => console.log("Saved")}>
  Save
</Button>

<Button type="submit">
  Submit
</Button>

<Button variant="danger" disabled>
  Delete
</Button>
```

This implementation preserves native button behavior and allows callers to provide additional HTML attributes.

# 🗁 Building a Reusable Card

Cards are commonly used to display products, users, articles, statistics, and other content.

Example:

```tsx
import type { ReactNode } from "react";

type CardProps = {
  title: string;
  description: string;
  children?: ReactNode;
};

function Card({
  title,
  description,
  children,
}: CardProps) {
  return (
    <article className="rounded-xl border border-gray-200 bg-white p-6 shadow-sm">
      <h2 className="text-xl font-bold text-gray-900">
        {title}
      </h2>

      <p className="mt-2 text-gray-600">
        {description}
      </p>

      {children && (
        <div className="mt-4">
          {children}
        </div>
      )}
    </article>
  );
}

export default Card;
```

Usage:

```tsx
<Card
  title="React Development"
  description="Learn modern React development."
>
  <button className="rounded-lg bg-blue-600 px-4 py-2 text-white">
    Learn More
  </button>
</Card>
```

This card accepts both structured properties and additional child content.

# 🗁 Component Composition

Composition allows developers to build complex components using smaller components.

For example, a product card can be separated into:

* Product image.
* Product information.
* Product price.
* Product actions.

Example:

```tsx
type Product = {
  name: string;
  price: number;
  image: string;
};

function ProductImage({ src }: { src: string }) {
  return (
    <img
      src={src}
      alt=""
      className="h-48 w-full rounded-lg object-cover"
    />
  );
}

function ProductInfo({
  name,
  price,
}: {
  name: string;
  price: number;
}) {
  return (
    <div>
      <h3 className="text-lg font-semibold">
        {name}
      </h3>

      <p className="mt-1 text-gray-600">
        ${price.toFixed(2)}
      </p>
    </div>
  );
}

function ProductCard({ product }: { product: Product }) {
  return (
    <article className="rounded-xl border p-4">
      <ProductImage src={product.image} />

      <div className="mt-4">
        <ProductInfo
          name={product.name}
          price={product.price}
        />

        <button className="mt-4 w-full rounded-lg bg-blue-600 py-2 text-white">
          Add to Cart
        </button>
      </div>
    </article>
  );
}
```

Smaller components make the overall implementation easier to understand and maintain.

# 🗁 Conditional Component Styling

Sometimes a component needs different styling depending on its state or properties.

Example:

```tsx
type AlertProps = {
  type: "success" | "error" | "warning";
  message: string;
};

const alertStyles = {
  success: "border-green-300 bg-green-50 text-green-800",
  error: "border-red-300 bg-red-50 text-red-800",
  warning: "border-yellow-300 bg-yellow-50 text-yellow-800",
};

function Alert({ type, message }: AlertProps) {
  return (
    <div
      role="alert"
      className={`rounded-lg border p-4 ${alertStyles[type]}`}
    >
      {message}
    </div>
  );
}
```

Usage:

```tsx
<Alert
  type="success"
  message="Your changes have been saved."
/>

<Alert
  type="error"
  message="Something went wrong."
/>

<Alert
  type="warning"
  message="Please review your information."
/>
```

The component changes its visual appearance based on the `type` property.

# 🗁 Using clsx for Conditional Classes

As component complexity increases, constructing class names with string concatenation can become difficult.

The `clsx` package provides a convenient way to combine conditional class names.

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
  className?: string;
};

function Button({
  primary,
  disabled,
  className,
}: ButtonProps) {
  return (
    <button
      disabled={disabled}
      className={clsx(
        "rounded-lg px-5 py-3 font-semibold",
        primary
          ? "bg-blue-600 text-white"
          : "bg-gray-200 text-gray-900",
        disabled && "cursor-not-allowed opacity-50",
        className
      )}
    >
      Submit
    </button>
  );
}
```

`clsx` combines class names based on JavaScript conditions.

It does not automatically resolve conflicting Tailwind utilities. For that purpose, developers commonly combine `clsx` with `tailwind-merge`.

# 🗁 Using tailwind-merge

Sometimes different class names conflict with each other.

For example:

```tsx
<div className="p-4 p-8">
  Content
</div>
```

Both classes set padding, so one overrides the other according to the generated CSS order.

The `tailwind-merge` package helps resolve conflicting Tailwind utility classes.

Installation:

```bash
npm install tailwind-merge
```

Example:

```tsx
import { twMerge } from "tailwind-merge";

const className = twMerge(
  "rounded-lg bg-blue-600 p-4",
  "p-8 bg-red-600"
);

console.log(className);
```

The resulting classes retain the non-conflicting utilities and resolve recognized conflicts.

You can combine `clsx` and `tailwind-merge` in a reusable helper.

```tsx
import clsx, { type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

Usage:

```tsx
<div className={cn(
  "rounded-lg bg-blue-600 p-4",
  "bg-red-600 p-8"
)}>
  Content
</div>
```

This `cn()` helper is commonly used in React and Tailwind component libraries.

# 🗁 Building a Reusable Input Component

Forms also benefit from reusable components.

Example:

```tsx
import type { ComponentPropsWithoutRef } from "react";

type InputProps = ComponentPropsWithoutRef<"input"> & {
  label: string;
  error?: string;
};

function Input({
  label,
  error,
  id,
  className = "",
  ...props
}: InputProps) {
  const inputId = id ?? props.name;

  return (
    <div className="flex flex-col gap-2">
      <label
        htmlFor={inputId}
        className="font-medium text-gray-700"
      >
        {label}
      </label>

      <input
        id={inputId}
        className={`rounded-lg border px-4 py-3 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100 ${className}`}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? `${inputId}-error` : undefined}
        {...props}
      />

      {error && (
        <p
          id={`${inputId}-error`}
          className="text-sm text-red-600"
        >
          {error}
        </p>
      )}
    </div>
  );
}

export default Input;
```

Usage:

```tsx
<Input
  label="Email Address"
  type="email"
  name="email"
  placeholder="you@example.com"
  required
/>

<Input
  label="Username"
  name="username"
  error="Username is already taken."
/>
```

A reusable input should preserve native HTML behavior and maintain proper label associations and accessible error information.

# 🗁 Component Variants with Class Variance Authority

For larger design systems, managing multiple component variants manually can become difficult.

The `class-variance-authority` package, commonly called CVA, provides a structured approach to defining variants.

Installation:

```bash
npm install class-variance-authority
```

Example:

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-lg font-semibold transition-colors disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-gray-200 text-gray-900 hover:bg-gray-300",
        danger: "bg-red-600 text-white hover:bg-red-700",
        outline: "border border-gray-300 hover:bg-gray-100",
      },

      size: {
        sm: "px-3 py-1.5 text-sm",
        md: "px-5 py-2.5 text-base",
        lg: "px-7 py-3 text-lg",
      },
    },

    defaultVariants: {
      variant: "primary",
      size: "md",
    },
  }
);

type ButtonProps =
  React.ComponentPropsWithoutRef<"button"> &
  VariantProps<typeof buttonVariants>;

function Button({
  variant,
  size,
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={buttonVariants({
        variant,
        size,
        className,
      })}
      {...props}
    />
  );
}

export default Button;
```

Usage:

```tsx
<Button variant="primary" size="lg">
  Get Started
</Button>

<Button variant="danger" size="sm">
  Delete
</Button>
```

CVA is especially useful when a component has multiple independent styling options.

# 🗁 Using Custom Components in Next.js

Custom Tailwind components work the same way in Next.js as they do in regular React applications.

Example structure:

```text
src/
├── app/
│   ├── page.tsx
│   └── layout.tsx
│
├── components/
│   ├── ui/
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   └── alert.tsx
│   │
│   └── layout/
│       ├── navbar.tsx
│       └── footer.tsx
│
└── styles/
    └── globals.css
```

Example button:

```tsx
// components/ui/button.tsx

export function Button({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <button className="rounded-lg bg-blue-600 px-5 py-3 text-white hover:bg-blue-700">
      {children}
    </button>
  );
}
```

Using the component:

```tsx
// app/page.tsx

import { Button } from "@/components/ui/button";

export default function HomePage() {
  return (
    <main className="p-8">
      <h1 className="text-3xl font-bold">
        Dashboard
      </h1>

      <Button>
        Create Project
      </Button>
    </main>
  );
}
```

A component that only renders markup can remain a Server Component in the Next.js App Router.

If a component needs client-side state, event handlers, or browser APIs, it must be implemented within a Client Component boundary.

# 🗁 Component Organization Best Practices

Organize components according to their responsibilities.

A practical structure:

```text
src/
├── components/
│   ├── ui/
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   └── badge.tsx
│   │
│   ├── layout/
│   │   ├── navbar.tsx
│   │   ├── sidebar.tsx
│   │   └── footer.tsx
│   │
│   └── feedback/
│       ├── alert.tsx
│       ├── modal.tsx
│       └── spinner.tsx
│
├── features/
│   ├── auth/
│   ├── dashboard/
│   └── products/
│
└── styles/
    └── globals.css
```

Consider the following principles:

* Keep components focused on a clear responsibility.
* Prefer composition over unnecessarily complex components.
* Use meaningful component names.
* Define clear and predictable component APIs.
* Support native HTML attributes where appropriate.
* Keep styling consistent through shared design tokens.
* Use variants for legitimate visual differences.
* Avoid unnecessary dependencies.
* Preserve accessibility and semantic HTML.
* Keep feature-specific components close to the feature that owns them.
* Avoid building abstractions before repeated patterns actually emerge.

# 🗁 Common Mistakes

**Duplicating utility classes everywhere**

Repeated styling makes maintenance harder. Extract genuinely reusable patterns into components.

**Creating components that are too generic**

A component with dozens of unrelated properties becomes difficult to understand and maintain.

**Using dynamic Tailwind class fragments**

Avoid constructing incomplete utility names at runtime.

Incorrect:

```tsx
<div className={`text-${color}-600`}>
  Content
</div>
```

Prefer a mapping containing complete class names.

**Ignoring native HTML attributes**

Reusable components should not unnecessarily remove standard HTML capabilities.

**Using buttons for navigation**

Use links for navigation and buttons for actions.

**Ignoring accessibility**

Provide accessible names, labels, keyboard interaction, focus states, and appropriate semantic elements.

**Overusing component abstractions**

Not every small markup section needs its own component. Extract components when doing so improves reuse, clarity, or maintainability.

# 🗁 Practical Exercises

**Exercise: Build a UI Component Library**

Create reusable components for:

* Button.
* Input.
* Textarea.
* Select.
* Card.
* Badge.
* Alert.
* Modal.
* Spinner.

Use Tailwind CSS utilities for styling.

**Exercise: Implement Component Variants**

Build a button component supporting:

* Primary.
* Secondary.
* Danger.
* Outline.
* Ghost.
* Small.
* Medium.
* Large.
* Disabled.

Use TypeScript to define valid properties.

**Exercise: Build a Dashboard Interface**

Combine reusable components to build a dashboard containing:

* Navigation bar.
* Sidebar.
* Statistic cards.
* Data table.
* Search input.
* Action buttons.
* Alert messages.

Ensure the interface is responsive and accessible.

**Exercise: Build a Reusable Component API**

Create a component library using:

* TypeScript.
* Tailwind CSS.
* `clsx`.
* `tailwind-merge`.
* Class Variance Authority.

Define consistent APIs and document how each component should be used.

# 🗁 Key Takeaways

* Custom components turn repeated UI patterns into reusable building blocks.
* Tailwind utilities provide a consistent way to style components.
* Component variants support multiple visual appearances.
* Composition helps build complex interfaces from smaller components.
* `clsx` handles conditional class names.
* `tailwind-merge` resolves recognized conflicting Tailwind utilities.
* CVA provides structured component variant management.
* TypeScript improves component API safety.
* Good components preserve semantic HTML and accessibility.
* Reusable components form the foundation of scalable frontend architecture.
