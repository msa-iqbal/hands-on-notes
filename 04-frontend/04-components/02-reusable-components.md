# Reusable Components

Reusable components are UI building blocks designed to be used in multiple places within an application or across different projects.

Instead of repeatedly implementing the same interface, developers create a component once and reuse it wherever needed.

Reusable components are a fundamental part of scalable frontend development. They reduce duplication, improve consistency, simplify maintenance, and establish common design patterns.

However, reusability does not mean making every component generic. A good reusable component solves a recurring problem through a clear and predictable API.

# 🗁 What Are Reusable Components?

A reusable component is a component designed to support multiple use cases without duplicating its implementation.

For example, an application might need buttons in several places:

* Login form.
* Registration form.
* Dashboard.
* Settings page.
* Confirmation dialog.

Instead of implementing a separate button for every page, create one reusable component.

```tsx
type ButtonProps = {
  children: React.ReactNode;
  onClick?: () => void;
};

function Button({ children, onClick }: ButtonProps) {
  return (
    <button
      type="button"
      onClick={onClick}
      className="rounded-lg bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700"
    >
      {children}
    </button>
  );
}
```

Usage:

```tsx
function LoginPage() {
  return <Button>Login</Button>;
}

function DashboardPage() {
  return <Button>Create Project</Button>;
}

function SettingsPage() {
  return <Button>Save Changes</Button>;
}
```

All three pages share the same button implementation.

# 🗁 Benefits of Reusable Components

**Reduced code duplication**

Shared functionality is implemented once rather than copied across multiple pages.

**Consistent user interfaces**

Common components maintain consistent colors, spacing, typography, and interaction behavior.

**Simplified maintenance**

A shared component can be updated centrally.

**Improved testability**

Components can be tested independently of the pages that use them.

**Faster development**

Developers can assemble new interfaces using existing building blocks.

**Better collaboration**

Teams can agree on shared component APIs and implementation conventions.

**Scalable architecture**

A well-organized component library provides a foundation for growing applications.

# 🗁 Identify Reusable UI Patterns

Before creating a reusable component, identify patterns that appear repeatedly in the application.

Common examples include:

| Category | Reusable components |
| --- | --- |
| Actions | Button, IconButton, LinkButton |
| Forms | Input, Checkbox, Select, Textarea |
| Feedback | Alert, Badge, Toast, Spinner |
| Layout | Container, Stack, Grid, Divider |
| Navigation | Navbar, Breadcrumbs, Tabs |
| Data display | Card, Table, Avatar, List |
| Overlays | Modal, Dialog, Tooltip, Dropdown |

For example, multiple forms may use the same input structure:

```text
Input
├── Label
├── InputControl
└── ErrorMessage
```

This pattern can become a reusable `FormField` component.

# 🗁 Design Reusable Component APIs

A reusable component needs a clear API that describes how consumers can configure and interact with it.

Consider a button component.

A basic API:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
  onClick?: React.MouseEventHandler<HTMLButtonElement>;
};
```

This API provides:

* Content through `children`.
* Visual variations through `variant`.
* Size options through `size`.
* Disabled behavior through `disabled`.
* Interaction through `onClick`.

Usage:

```tsx
<Button variant="primary" size="md">
  Save
</Button>

<Button variant="secondary" size="sm">
  Cancel
</Button>

<Button variant="danger" disabled>
  Delete
</Button>
```

**API design principles:**

* Use descriptive property names.
* Provide sensible defaults.
* Make optional properties genuinely optional.
* Avoid unnecessary configuration.
* Use explicit TypeScript types.
* Preserve native HTML behavior where possible.
* Support composition through `children` when appropriate.

# 🗁 Use Variants for Visual Differences

Reusable components often need multiple visual appearances.

Variants provide a structured way to handle these differences.

Example:

```tsx
import type { ReactNode } from "react";

type ButtonProps = {
  children: ReactNode;
  variant?: "primary" | "secondary" | "danger";
};

const variantClasses = {
  primary: "bg-blue-600 text-white hover:bg-blue-700",
  secondary: "bg-gray-100 text-gray-900 hover:bg-gray-200",
  danger: "bg-red-600 text-white hover:bg-red-700",
};

function Button({
  children,
  variant = "primary",
}: ButtonProps) {
  return (
    <button
      type="button"
      className={`rounded-lg px-4 py-2 font-medium transition-colors ${variantClasses[variant]}`}
    >
      {children}
    </button>
  );
}
```

Usage:

```tsx
<Button variant="primary">Continue</Button>

<Button variant="secondary">Cancel</Button>

<Button variant="danger">Delete</Button>
```

Using complete class strings also ensures Tailwind can detect the utility classes during source scanning.

Avoid dynamically constructing incomplete class names such as:

```tsx
// Avoid
const className = `bg-${color}-600`;
```

Tailwind cannot reliably detect classes assembled from runtime fragments.

# 🗁 Support Component Sizes

Components frequently need different sizes depending on their context.

A size configuration can handle these variations.

```tsx
type ButtonSize = "sm" | "md" | "lg";

const sizeClasses: Record<ButtonSize, string> = {
  sm: "px-3 py-1.5 text-sm",
  md: "px-4 py-2 text-base",
  lg: "px-6 py-3 text-lg",
};
```

Combine size and variant configurations:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  size?: ButtonSize;
  variant?: "primary" | "secondary";
};

const variants = {
  primary: "bg-blue-600 text-white hover:bg-blue-700",
  secondary: "bg-gray-100 text-gray-900 hover:bg-gray-200",
};

function Button({
  children,
  size = "md",
  variant = "primary",
}: ButtonProps) {
  return (
    <button
      type="button"
      className={[
        "rounded-lg font-medium transition-colors",
        sizeClasses[size],
        variants[variant],
      ].join(" ")}
    >
      {children}
    </button>
  );
}
```

This keeps the configuration organized and avoids complicated conditional expressions.

# 🗁 Use Composition for Flexible Components

A reusable component should not force every consumer into one fixed layout.

Composition allows consumers to provide their own content and structure.

Example:

```tsx
type CardProps = {
  children: React.ReactNode;
  className?: string;
};

function Card({ children, className = "" }: CardProps) {
  return (
    <article
      className={`rounded-xl border border-gray-200 bg-white p-5 shadow-sm ${className}`}
    >
      {children}
    </article>
  );
}
```

Usage:

```tsx
<Card>
  <h2 className="text-lg font-semibold">
    Account Overview
  </h2>

  <p className="mt-2 text-gray-600">
    Manage your account information.
  </p>
</Card>

<Card className="bg-blue-50">
  <h2 className="text-lg font-semibold">
    Notifications
  </h2>

  <p className="mt-2 text-gray-600">
    You have three unread notifications.
  </p>
</Card>
```

The component provides a consistent foundation while allowing consumers to control the internal content.

For more complex APIs, consider dedicated subcomponents such as `Card.Header`, `Card.Content`, and `Card.Footer`, or export them as separate components.

# 🗁 Preserve Native HTML Attributes

Reusable components should preserve useful behavior from their underlying HTML elements.

For example, a button should support native properties such as:

* `type`.
* `disabled`.
* `name`.
* `value`.
* `form`.
* `aria-*` attributes.
* Event handlers.

In React with TypeScript, native button attributes can be reused through `ComponentPropsWithoutRef`.

```tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary";
};

const buttonVariants = {
  primary: "bg-blue-600 text-white hover:bg-blue-700",
  secondary: "bg-gray-100 text-gray-900 hover:bg-gray-200",
};

function Button({
  variant = "primary",
  className = "",
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      {...props}
      className={[
        "rounded-lg px-4 py-2 font-medium",
        buttonVariants[variant],
        className,
      ].filter(Boolean).join(" ")}
    >
      {children}
    </button>
  );
}
```

Usage:

```tsx
<Button type="submit" disabled>
  Submit
</Button>

<Button
  type="button"
  aria-label="Open settings"
  onClick={() => console.log("Settings opened")}
>
  Settings
</Button>
```

This approach makes the component more flexible without manually recreating every native button property.

# 🗁 Support Custom className Carefully

Allowing consumers to pass `className` can be useful for layout-specific customization.

For example:

```tsx
<Button className="w-full">
  Continue
</Button>
```

However, simple string concatenation does not resolve conflicting Tailwind classes.

For example:

```tsx
<Button className="px-8">
  Continue
</Button>
```

If the component already defines `px-4`, both classes may appear in the output. Their final effect depends on generated CSS ordering, not necessarily the order of class names in the HTML attribute.

For projects that intentionally support Tailwind utility overrides, `tailwind-merge` can help resolve conflicting utility classes.

Example:

```tsx
import { twMerge } from "tailwind-merge";

function Button({
  className = "",
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      {...props}
      className={twMerge(
        "rounded-lg bg-blue-600 px-4 py-2 text-white",
        className
      )}
    >
      {children}
    </button>
  );
}
```

Use such a dependency when the component API genuinely needs utility-level overrides.

# 🗁 Avoid Overengineering Reusable Components

A reusable component should not become a universal component that supports every imaginable feature.

Consider an unnecessarily complicated button API:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: string;
  size?: string;
  color?: string;
  background?: string;
  border?: string;
  animation?: string;
  alignment?: string;
  loading?: boolean;
  icon?: React.ReactNode;
  iconPosition?: string;
  rounded?: string;
  shadow?: string;
  fullWidth?: boolean;
  // Many additional options...
};
```

A better approach is to support the variations that the application actually requires.

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
  loading?: boolean;
};
```

If an entirely different behavior is needed, a separate component or composition pattern may be more appropriate.

# 🗁 Separate Reusable Components from Business Logic

Reusable UI components should generally avoid depending directly on application-specific business rules.

For example, a generic button should not know:

* How authentication works.
* Which API endpoint creates a user.
* How an order is processed.
* Which database stores application data.

Instead, the consuming feature provides the necessary behavior.

```tsx
function CreateOrderButton() {
  async function handleCreateOrder() {
    // Application-specific order creation logic.
  }

  return (
    <Button onClick={handleCreateOrder}>
      Create Order
    </Button>
  );
}
```

The reusable button handles presentation and interaction.

The feature component handles the business operation.

# 🗁 Organize Reusable Components

A shared component library should have a predictable directory structure.

Example:

```text
src/
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   └── Dialog.tsx
│   │
│   ├── forms/
│   │   ├── FormField.tsx
│   │   ├── FormLabel.tsx
│   │   └── FormError.tsx
│   │
│   ├── layout/
│   │   ├── Container.tsx
│   │   ├── Header.tsx
│   │   └── Sidebar.tsx
│   │
│   └── feedback/
│       ├── Alert.tsx
│       ├── Spinner.tsx
│       └── Toast.tsx
│
├── features/
│   ├── auth/
│   ├── products/
│   └── orders/
│
└── App.tsx
```

The `components/` directory contains broadly reusable building blocks.

The `features/` directory contains components primarily associated with specific business features.

This separation prevents application-specific components from unnecessarily becoming part of the shared UI library.

# 🗁 Build a Reusable Input Component

A reusable input component demonstrates how to combine native HTML attributes, TypeScript, accessibility, and styling.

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
  return (
    <div className="space-y-2">
      <label
        htmlFor={id}
        className="block text-sm font-medium text-gray-900"
      >
        {label}
      </label>

      <input
        {...props}
        id={id}
        aria-invalid={error ? true : undefined}
        aria-describedby={error && id ? `${id}-error` : undefined}
        className={[
          "w-full rounded-lg border px-3 py-2 outline-none",
          "focus-visible:ring-2 focus-visible:ring-blue-500",
          error ? "border-red-500" : "border-gray-300",
          className,
        ].join(" ")}
      />

      {error && (
        <p
          id={id ? `${id}-error` : undefined}
          className="text-sm text-red-600"
          role="alert"
        >
          {error}
        </p>
      )}
    </div>
  );
}
```

Usage:

```tsx
<Input
  id="email"
  label="Email address"
  type="email"
  placeholder="you@example.com"
  error="Please enter a valid email address"
/>
```

This component provides:

* A consistent input structure.
* A visible label.
* Native input attributes.
* Optional validation feedback.
* Accessible error association.
* Shared styling.

The caller remains responsible for supplying a stable, unique `id`.

# 🗁 Build a Reusable Card Component

A card is another common reusable interface pattern.

```tsx
type CardProps = {
  title: string;
  description?: string;
  children: React.ReactNode;
};

function Card({
  title,
  description,
  children,
}: CardProps) {
  return (
    <article className="rounded-xl border border-gray-200 bg-white p-5 shadow-sm">
      <header className="mb-4">
        <h2 className="text-lg font-semibold text-gray-900">
          {title}
        </h2>

        {description && (
          <p className="mt-1 text-sm text-gray-500">
            {description}
          </p>
        )}
      </header>

      <div>{children}</div>
    </article>
  );
}
```

Usage:

```tsx
<Card
  title="Total Revenue"
  description="Revenue generated this month"
>
  <p className="text-3xl font-bold">
    $24,500
  </p>
</Card>
```

The component provides a consistent card structure while allowing flexible content.

# 🗁 Reusable Components and Design Systems

A reusable component library is often the implementation foundation of a design system.

A design system provides broader standards, including:

* Design principles.
* Color palettes.
* Typography.
* Spacing scales.
* Component specifications.
* Accessibility standards.
* Interaction patterns.
* Documentation.

Reusable components implement these standards in code.

For example, a design system may define a primary button with specific colors, dimensions, and interaction states.

The reusable `Button` component implements those specifications so the same behavior and appearance can be used throughout the application.

# 🗁 Test Reusable Components Independently

Reusable components should be tested because defects in shared components can affect many pages.

For a button, test:

* Default rendering.
* Supported variants.
* Disabled behavior.
* Click callbacks.
* Accessible name.
* Native attributes.

Example using Vitest and React Testing Library:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";

it("calls the click handler", async () => {
  const user = userEvent.setup();
  const onClick = vi.fn();

  render(
    <Button onClick={onClick}>
      Save
    </Button>
  );

  await user.click(
    screen.getByRole("button", { name: "Save" })
  );

  expect(onClick).toHaveBeenCalledOnce();
});
```

Testing shared components helps prevent regressions across the application.

# 🗁 Reusable Component Best Practices

Follow these practices when designing reusable components:

* Identify repeated UI patterns before creating abstractions.
* Give each component a focused responsibility.
* Design explicit and predictable APIs.
* Use TypeScript for component contracts.
* Prefer composition for flexible structures.
* Support native HTML attributes where appropriate.
* Provide sensible defaults.
* Use variants for controlled visual differences.
* Keep business logic outside generic UI components.
* Make accessibility part of the default implementation.
* Avoid excessive configuration properties.
* Avoid unnecessary dependencies.
* Test components independently.
* Document important component behavior.
* Avoid creating abstractions that make simple usage more complicated.

# 🗁 Practical Exercises

**Exercise: Build a UI Component Library**

Create the following reusable components:

* Button.
* Input.
* Textarea.
* Checkbox.
* Select.
* Badge.
* Card.
* Alert.
* Spinner.
* Modal.

**Exercise: Add Component Variants**

Implement:

* Primary, secondary, and danger buttons.
* Small, medium, and large sizes.
* Success, warning, and error alerts.
* Different card layouts.

**Exercise: Create a Form Component System**

Build reusable components for:

* FormField.
* FormLabel.
* Input.
* FormError.
* SubmitButton.

Use them to create a registration form.

**Exercise: Improve an Existing Application**

Find repeated markup in an existing frontend project.

* Identify duplicated UI patterns.
* Extract suitable reusable components.
* Define their TypeScript APIs.
* Replace duplicated implementations.
* Verify visual consistency.
* Add component tests.

# 🗁 Key Takeaways

* Reusable components eliminate unnecessary duplication.
* A good component supports multiple use cases through a clear API.
* Variants and sizes provide controlled customization.
* Composition enables flexible component structures.
* Native HTML attributes should be preserved where practical.
* Reusable UI components should remain independent of unrelated business logic.
* Component libraries should have predictable organization.
* Accessibility and testing are essential for shared components.
* Avoid overengineering and premature abstraction.
* Reusability should simplify development, not introduce unnecessary complexity.
