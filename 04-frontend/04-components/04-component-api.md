# Component API

A component API defines how developers interact with, configure, and reuse a frontend component.

It describes the properties a component accepts, the events it exposes, the content it renders, and the behavior consumers can expect.

A well-designed component API makes components predictable, flexible, reusable, and easy to maintain.

In React, component APIs are primarily built using props, TypeScript interfaces, callbacks, children, and composition patterns.

# 🗁 What Is a Component API?

A component API is the public interface of a component.

It defines how other components or developers can use it without depending on its internal implementation.

For example:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
  onClick?: () => void;
};

function Button({
  children,
  variant = "primary",
  size = "md",
  disabled = false,
  onClick,
}: ButtonProps) {
  return (
    <button
      type="button"
      disabled={disabled}
      onClick={onClick}
      className="rounded-lg bg-blue-600 px-4 py-2 text-white"
    >
      {children}
    </button>
  );
}
```

Its API includes:

* `children`: Content displayed inside the button.
* `variant`: Visual appearance.
* `size`: Button dimensions.
* `disabled`: Whether interaction is disabled.
* `onClick`: Callback invoked when the button is activated.

Consumers interact with these properties without needing to understand the component's internal implementation.

# 🗁 Why Component API Design Matters

A component may work correctly internally but still be difficult to use because of a poorly designed API.

For example:

```tsx
<Button
  type="primary"
  mode="large"
  action="save"
  customValue="Submit"
/>
```

The meaning of these properties is unclear.

A better API communicates intent:

```tsx
<Button
  variant="primary"
  size="lg"
  onClick={handleSave}
>
  Submit
</Button>
```

Good API design provides several benefits:

* Better developer experience.
* Predictable component behavior.
* Fewer implementation mistakes.
* Easier component reuse.
* Improved TypeScript support.
* Reduced coupling.
* Easier documentation and testing.

# 🗁 Use Descriptive Property Names

Property names should clearly communicate their purpose.

Prefer:

```tsx
type UserCardProps = {
  userName: string;
  emailAddress: string;
  isOnline: boolean;
};
```

Avoid:

```tsx
type UserCardProps = {
  name: string;
  value: string;
  flag: boolean;
};
```

The first interface communicates the meaning of each property more clearly.

For boolean properties, names beginning with `is`, `has`, `can`, or `should` often improve readability.

Examples:

```tsx
type DialogProps = {
  isOpen: boolean;
  isLoading?: boolean;
  hasFooter?: boolean;
  canClose?: boolean;
  shouldFocusOnOpen?: boolean;
};
```

Use naming conventions consistently throughout a component library.

# 🗁 Required and Optional Props

Component properties can be required or optional.

**Required props**

Consumers must provide them.

```tsx
type UserProps = {
  name: string;
  email: string;
};
```

Usage:

```tsx
<User name="Alex" email="alex@example.com" />
```

**Optional props**

Consumers may omit them.

```tsx
type UserProps = {
  name: string;
  email?: string;
};
```

Usage:

```tsx
<User name="Alex" />
```

In TypeScript, the `?` modifier indicates that a property is optional.

Use required properties for information the component genuinely needs.

Use optional properties when the component can provide a sensible default or operate correctly without the value.

# 🗁 Define Sensible Default Values

Default values reduce unnecessary configuration.

Example:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary";
  size?: "sm" | "md" | "lg";
};

function Button({
  children,
  variant = "primary",
  size = "md",
}: ButtonProps) {
  return (
    <button className={`${variant} ${size}`}>
      {children}
    </button>
  );
}
```

Consumers can use the default behavior:

```tsx
<Button>Save</Button>
```

Or override it:

```tsx
<Button variant="secondary" size="lg">
  Cancel
</Button>
```

A good default should represent the most common or safest behavior.

Avoid defaults that introduce surprising side effects.

# 🗁 Use Union Types for Controlled Variants

When a component supports a fixed set of options, use TypeScript union types.

Example:

```tsx
type AlertVariant = "success" | "warning" | "error" | "info";

type AlertProps = {
  message: string;
  variant?: AlertVariant;
};
```

This prevents unsupported values.

```tsx
<Alert variant="success" message="Changes saved." />

<Alert variant="warning" message="Check your information." />
```

An invalid value produces a TypeScript error:

```tsx
// TypeScript error
<Alert variant="purple" message="Hello" />
```

Controlled variants are especially useful for:

* Buttons.
* Badges.
* Alerts.
* Cards.
* Inputs.
* Navigation items.

# 🗁 Use TypeScript Interfaces and Types

TypeScript provides a way to define explicit component contracts.

Example using a type alias:

```tsx
type InputProps = {
  label: string;
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
};
```

The same contract can be defined with an interface:

```tsx
interface InputProps {
  label: string;
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
}
```

Both approaches are valid.

A useful convention is:

* Use `type` for union types, intersections, and complex type compositions.
* Use `interface` when defining extendable object-shaped contracts.
* Maintain a consistent style across the project.

Example:

```tsx
interface User {
  id: string;
  name: string;
}

interface UserCardProps extends User {
  showEmail?: boolean;
  email?: string;
}
```

Choose the approach that makes the API easiest to understand.

# 🗁 Support Children for Flexible Content

The `children` property allows consumers to pass arbitrary React content into a component.

Example:

```tsx
type CardProps = {
  children: React.ReactNode;
};

function Card({ children }: CardProps) {
  return (
    <article className="rounded-xl border p-5">
      {children}
    </article>
  );
}
```

Usage:

```tsx
<Card>
  <h2>Dashboard</h2>
  <p>Welcome to your account.</p>
  <button type="button">Continue</button>
</Card>
```

`React.ReactNode` supports a broad range of renderable content, including:

* JSX elements.
* Strings.
* Numbers.
* Fragments.
* Arrays of nodes.
* `null`.
* `undefined`.
* Booleans, which React does not render as visible content.

Use `children` when consumers need control over a component's internal content.

# 🗁 Support Callback Props

Callback properties allow components to communicate user interactions to their consumers.

Example:

```tsx
type SearchInputProps = {
  value: string;
  onChange: (value: string) => void;
  onSearch: () => void;
};

function SearchInput({
  value,
  onChange,
  onSearch,
}: SearchInputProps) {
  return (
    <div>
      <input
        value={value}
        onChange={(event) => onChange(event.target.value)}
      />

      <button type="button" onClick={onSearch}>
        Search
      </button>
    </div>
  );
}
```

Usage:

```tsx
function SearchPage() {
  const [query, setQuery] = React.useState("");

  function handleSearch() {
    console.log("Searching for:", query);
  }

  return (
    <SearchInput
      value={query}
      onChange={setQuery}
      onSearch={handleSearch}
    />
  );
}
```

Callback naming conventions should communicate the event clearly.

Common examples:

* `onClick`.
* `onChange`.
* `onSubmit`.
* `onClose`.
* `onOpen`.
* `onSelect`.
* `onDelete`.

# 🗁 Preserve Native HTML Props

Reusable components should support useful native HTML properties whenever appropriate.

For example, a custom button should preserve the standard attributes of an HTML button.

React and TypeScript provide `ComponentPropsWithoutRef` for this purpose.

```tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary";
};

function Button({
  variant = "primary",
  className = "",
  children,
  ...props
}: ButtonProps) {
  const variants = {
    primary: "bg-blue-600 text-white",
    secondary: "bg-gray-100 text-gray-900",
  };

  return (
    <button
      {...props}
      className={[
        "rounded-lg px-4 py-2 font-medium",
        variants[variant],
        className,
      ].join(" ")}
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
  onClick={() => console.log("Settings")}
>
  Settings
</Button>
```

This approach avoids manually redefining every standard button property.

Be intentional about which native attributes a component exposes. Not every HTML property makes sense for every component.

# 🗁 Use Generic Props for Data-Driven Components

Some reusable components work with different data types.

TypeScript generics allow a component API to preserve information about the supplied data.

For example, a reusable list component:

```tsx
type ListProps<T> = {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  getKey: (item: T) => string;
};

function List<T>({
  items,
  renderItem,
  getKey,
}: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>
          {renderItem(item)}
        </li>
      ))}
    </ul>
  );
}
```

Usage:

```tsx
type User = {
  id: string;
  name: string;
};

const users: User[] = [
  { id: "1", name: "Alex" },
  { id: "2", name: "Sarah" },
];

<List
  items={users}
  getKey={(user) => user.id}
  renderItem={(user) => <span>{user.name}</span>}
/>
```

TypeScript infers the item type from the `items` property.

Inside `renderItem` and `getKey`, the item is correctly recognized as a `User`.

Generics are particularly useful for:

* Data tables.
* Lists.
* Select components.
* Autocomplete components.
* Form utilities.
* Reusable data-display components.

# 🗁 Design Controlled and Uncontrolled APIs

Form components can expose controlled or uncontrolled APIs.

**Controlled component**

The parent owns the value and passes it through props.

```tsx
type ControlledInputProps = {
  value: string;
  onChange: (value: string) => void;
};

function ControlledInput({
  value,
  onChange,
}: ControlledInputProps) {
  return (
    <input
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}
```

Usage:

```tsx
function Form() {
  const [name, setName] = React.useState("");

  return (
    <ControlledInput
      value={name}
      onChange={setName}
    />
  );
}
```

**Uncontrolled component**

The component allows the DOM to maintain the input value.

```tsx
function UncontrolledInput() {
  return (
    <input
      defaultValue=""
      placeholder="Enter your name"
    />
  );
}
```

The parent can access the value through a ref or form submission.

Controlled APIs are useful when the parent needs to coordinate state, validation, or conditional behavior.

Uncontrolled APIs can be convenient when direct state synchronization is unnecessary.

Some reusable form libraries support both approaches.

# 🗁 Avoid Excessive Boolean Props

Too many independent boolean properties can create complicated combinations.

Example:

```tsx
type DialogProps = {
  isOpen?: boolean;
  isCentered?: boolean;
  hasHeader?: boolean;
  hasFooter?: boolean;
  showCloseButton?: boolean;
  showBackdrop?: boolean;
  isScrollable?: boolean;
  isFullscreen?: boolean;
};
```

As the number of boolean properties increases, the number of possible configurations grows rapidly.

For example, eight independent boolean properties allow up to:

\[
2^8 = 256
\]

possible combinations.

Not all combinations will be meaningful.

Better approaches include:

* Using composition.
* Grouping related options.
* Defining explicit variants.
* Removing options that are not required.
* Splitting unrelated behaviors into separate components.

Example:

```tsx
type DialogProps = {
  size?: "sm" | "md" | "lg" | "fullscreen";
  children: React.ReactNode;
};
```

Use boolean props when they represent genuinely independent features.

# 🗁 Use Discriminated Unions for Related Properties

When different component modes require different properties, discriminated unions provide stronger type safety.

Example:

```tsx
type AlertProps =
  | {
      variant: "success";
      message: string;
      action?: never;
    }
  | {
      variant: "confirm";
      message: string;
      action: () => void;
    };

function Alert(props: AlertProps) {
  if (props.variant === "confirm") {
    return (
      <div>
        <p>{props.message}</p>

        <button type="button" onClick={props.action}>
          Confirm
        </button>
      </div>
    );
  }

  return <p>{props.message}</p>;
}
```

Usage:

```tsx
<Alert
  variant="success"
  message="Your changes were saved."
/>

<Alert
  variant="confirm"
  message="Delete this record?"
  action={() => console.log("Confirmed")}
/>
```

The `variant` property determines which other properties are valid.

This prevents consumers from creating invalid component configurations.

# 🗁 Avoid Exposing Internal Implementation Details

A component API should describe what consumers can do, not how the component is internally implemented.

Avoid exposing internal state variables or implementation-specific references unless they are genuinely part of the component's public contract.

For example, a consumer should not need to understand how a dropdown internally manages its menu state.

A clear API might be:

```tsx
<Dropdown
  options={options}
  value={selectedValue}
  onChange={setSelectedValue}
/>
```

The dropdown remains responsible for its internal presentation and interaction details.

# 🗁 Controlled and Uncontrolled Compound APIs

Complex components may support both controlled and uncontrolled usage.

For example, a dialog can accept an external `open` value and `onOpenChange` callback, or use its own initial default state.

```tsx
type DialogProps = {
  open?: boolean;
  defaultOpen?: boolean;
  onOpenChange?: (open: boolean) => void;
  children: React.ReactNode;
};
```

These properties have different responsibilities:

| Property | Purpose |
| --- | --- |
| `open` | Current externally controlled state |
| `defaultOpen` | Initial state for uncontrolled usage |
| `onOpenChange` | Notification when the state should change |

A well-designed implementation must define precedence and behavior clearly.

For example, when `open` is provided, the component should behave as controlled and notify the parent rather than independently overriding the supplied value.

Avoid allowing `open` and `defaultOpen` to create ambiguous behavior.

# 🗁 Use Composition to Keep APIs Small

If a component requires many properties to control its internal structure, consider composition.

Instead of:

```tsx
<Panel
  title="Account"
  description="Manage your account"
  showHeader
  showFooter
  footerText="Save changes"
  showIcon
/>
```

Consider:

```tsx
<Panel>
  <Panel.Header>
    <h2>Account</h2>
    <p>Manage your account</p>
  </Panel.Header>

  <Panel.Content>
    <p>Account settings go here.</p>
  </Panel.Content>

  <Panel.Footer>
    <button type="button">Save Changes</button>
  </Panel.Footer>
</Panel>
```

Composition makes the API more flexible without requiring a property for every possible layout variation.

# 🗁 Document Component APIs

Public components should have clear documentation.

For each component, document:

* Component purpose.
* Required properties.
* Optional properties.
* Property types.
* Default values.
* Supported variants.
* Event callbacks.
* Usage examples.
* Accessibility behavior.
* Known limitations.

Example documentation:

```tsx
type BadgeProps = {
  children: React.ReactNode;
  variant?: "success" | "warning" | "danger";
  size?: "sm" | "md";
};
```

| Property | Type | Required | Default |
| --- | --- | --- | --- |
| `children` | `ReactNode` | Yes | — |
| `variant` | `"success" \| "warning" \| "danger"` | No | `"success"` |
| `size` | `"sm" \| "md"` | No | `"md"` |

Good documentation allows other developers to use a component without reading its entire implementation.

# 🗁 Component API Versioning

When a component library is shared across multiple applications, changes to public APIs must be managed carefully.

Some changes are backward-compatible:

* Adding an optional property.
* Adding a new supported variant.
* Improving internal implementation without changing behavior.

Other changes can break existing consumers:

* Renaming a property.
* Removing a supported variant.
* Changing a required property.
* Changing callback signatures.
* Altering established behavior.

For shared libraries, use semantic versioning where appropriate:

* **Major:** Breaking API changes.
* **Minor:** Backward-compatible functionality.
* **Patch:** Backward-compatible bug fixes.

Document breaking changes and provide migration guidance when necessary.

# 🗁 Common Component API Mistakes

| Mistake | Better approach |
| --- | --- |
| Vague property names | Use descriptive names |
| Too many optional properties | Require essential data |
| No sensible defaults | Define predictable defaults |
| Unrestricted string variants | Use TypeScript unions |
| Excessive boolean configuration | Use composition or grouped options |
| Ignoring native HTML attributes | Extend appropriate native prop types |
| Exposing internal implementation | Keep the public API focused |
| Inconsistent callback names | Use consistent event naming |
| Weak generic types | Use appropriate TypeScript generics |
| Undocumented behavior | Document public contracts |
| Breaking APIs without migration | Version and document changes |

# 🗁 Practical Exercise: Design a Button API

Design a reusable button component with the following requirements:

* Support `primary`, `secondary`, and `danger` variants.
* Support `sm`, `md`, and `lg` sizes.
* Support disabled and loading states.
* Accept custom content through `children`.
* Support native button attributes.
* Allow click callbacks.
* Provide accessible behavior.

Create a TypeScript interface and implement the component.

# 🗁 Practical Exercise: Design a Data Table API

Design a generic data table component.

Required capabilities:

* Accept an array of records.
* Define columns.
* Render custom cell content.
* Support row selection.
* Support loading and empty states.
* Preserve TypeScript types for each record.

Think about:

* Which properties should be required?
* Which properties should be optional?
* How should column definitions be typed?
* Should row selection be controlled?
* How should consumers customize rendering?

# 🗁 Key Takeaways

* A component API defines how consumers interact with a component.
* Good APIs are explicit, predictable, and easy to understand.
* TypeScript improves component contracts and prevents invalid configurations.
* Use required and optional properties intentionally.
* Provide sensible defaults.
* Use union types for controlled variants.
* Preserve native HTML attributes where appropriate.
* Use generics for reusable data-driven components.
* Controlled and uncontrolled APIs should have clearly defined behavior.
* Discriminated unions help model different component modes.
* Composition can reduce excessive configuration properties.
* Document and version shared component APIs carefully.
