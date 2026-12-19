# Component Design

Component design is the process of deciding how frontend components should be structured, what responsibilities they should have, how they communicate, and how they can be reused.

Good component design is essential for building maintainable frontend applications. Poorly designed components often become tightly coupled, difficult to test, and expensive to modify as an application grows.

The goal is not simply to create more components. It is to create components with clear responsibilities, predictable interfaces, and appropriate boundaries.

# 🗁 What Is Component Design?

Component design defines the structure and behavior of individual UI components before or during implementation.

It answers important questions:

* What problem does this component solve?
* What should the component be responsible for?
* What data does it need?
* What should it expose to other components?
* Should it manage its own state?
* Should it communicate with other components?
* Can it be reused?
* How should it handle errors and accessibility?

For example, consider a user profile interface.

```text
UserProfile
├── UserAvatar
├── UserInformation
├── ContactInformation
└── ProfileActions
    ├── EditButton
    └── DeleteButton
```

Instead of implementing everything inside one component, responsibilities are distributed among smaller components.

# 🗁 Identify Component Responsibilities

The first step in component design is identifying what each component should do.

A component should have a clearly defined responsibility.

Consider a poorly designed component:

```tsx
function UserDashboard() {
  // Fetch users
  // Validate login
  // Manage authentication
  // Handle profile updates
  // Render navigation
  // Render statistics
  // Display notifications
  // Manage modal dialogs

  return (
    <div>
      {/* Entire dashboard */}
    </div>
  );
}
```

This component has too many responsibilities.

A better structure separates them:

```text
UserDashboard
├── DashboardHeader
├── DashboardNavigation
├── DashboardStatistics
├── UserProfile
└── NotificationPanel
```

Each component focuses on a particular part of the interface.

**Benefits:**

* Easier maintenance.
* Better testability.
* Clearer code organization.
* Reduced complexity.
* Easier collaboration.

# 🗁 Single Responsibility Principle

The Single Responsibility Principle (SRP) is a software design principle stating that a module should have one reason to change.

Applied to frontend components, a component should have a cohesive responsibility rather than managing unrelated functionality.

For example, a `SearchInput` component should handle search input presentation and interaction.

```tsx
type SearchInputProps = {
  value: string;
  onChange: (value: string) => void;
};

function SearchInput({
  value,
  onChange,
}: SearchInputProps) {
  return (
    <input
      type="search"
      value={value}
      onChange={(event) => onChange(event.target.value)}
      placeholder="Search..."
      className="rounded-lg border px-4 py-2"
    />
  );
}
```

It does not need to know how the application retrieves search results or stores them in a database.

Those responsibilities belong elsewhere.

The principle does not mean every component must contain only one function or one HTML element. It means its responsibilities should form a coherent unit.

# 🗁 Determine Component Boundaries

A component boundary defines what belongs inside a component and what should remain outside it.

Good boundaries reduce unnecessary dependencies and make components easier to understand.

Consider a product listing page:

```text
ProductPage
├── ProductFilters
├── ProductToolbar
├── ProductGrid
│   └── ProductCard
│       ├── ProductImage
│       ├── ProductDetails
│       └── ProductPrice
└── Pagination
```

Each component has a meaningful boundary.

For example:

* `ProductFilters` manages or displays filter controls.
* `ProductGrid` organizes product cards.
* `ProductCard` presents an individual product.
* `Pagination` handles page navigation controls.

A useful rule is to extract a component when a part of the interface has a distinct responsibility, repeated usage, meaningful state, or a need for independent testing.

Avoid splitting components solely because a JSX block contains many lines.

# 🗁 Presentational and Container Components

A traditional component design pattern separates presentation from application coordination.

**Presentational components**

Focus on displaying information and exposing interaction callbacks.

Typical characteristics:

* Receive data through props.
* Render UI.
* Apply styling.
* Notify parents about user interactions.
* Contain little application-specific data-fetching logic.

Example:

```tsx
type UserCardProps = {
  name: string;
  email: string;
  onViewProfile: () => void;
};

function UserCard({
  name,
  email,
  onViewProfile,
}: UserCardProps) {
  return (
    <article className="rounded-xl border p-4">
      <h2 className="font-semibold">{name}</h2>
      <p className="text-sm text-gray-500">{email}</p>

      <button onClick={onViewProfile}>
        View Profile
      </button>
    </article>
  );
}
```

**Container components**

Coordinate application behavior, such as retrieving data, managing state, and providing props to presentation components.

Example:

```tsx
function UserCardContainer() {
  const user = {
    name: "Alex",
    email: "alex@example.com",
  };

  function handleViewProfile() {
    console.log("Opening profile");
  }

  return (
    <UserCard
      name={user.name}
      email={user.email}
      onViewProfile={handleViewProfile}
    />
  );
}
```

This pattern can improve separation of concerns.

However, it is not mandatory to create separate container and presentational components for every feature. Modern React also supports custom hooks, server components, and other approaches to separating application logic.

# 🗁 Design Components Around Data Requirements

A component should receive the data it actually needs.

Avoid passing an entire application object when only a few properties are required.

Unnecessarily broad API:

```tsx
type UserCardProps = {
  user: {
    id: string;
    name: string;
    email: string;
    passwordHash: string;
    createdAt: string;
    internalRole: string;
  };
};
```

Better:

```tsx
type UserCardProps = {
  name: string;
  email: string;
};
```

Usage:

```tsx
<UserCard
  name={user.name}
  email={user.email}
/>
```

This creates a smaller interface and reduces coupling to the application's internal data model.

Never pass sensitive data to presentation components when it is not required.

# 🗁 Design Predictable Component APIs

A component API is the interface through which other parts of the application configure and use the component.

Good APIs should be easy to understand and difficult to misuse.

Example:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
  onClick?: () => void;
};
```

This API clearly communicates:

* What content the button accepts.
* Which visual variants are supported.
* Which sizes are available.
* Whether it can be disabled.
* Which interaction callback it supports.

Avoid vague property names such as:

```tsx
type BadButtonProps = {
  type?: string;
  mode?: string;
  value?: any;
  action?: any;
};
```

Explicit types make components easier to use and maintain.

# 🗁 Use Composition Instead of Excessive Props

A common component design problem is creating a component with too many configuration properties.

For example:

```tsx
type ModalProps = {
  title: string;
  description?: string;
  showIcon?: boolean;
  showHeader?: boolean;
  showFooter?: boolean;
  showCloseButton?: boolean;
  showCancelButton?: boolean;
  showConfirmButton?: boolean;
  confirmText?: string;
  cancelText?: string;
  children: React.ReactNode;
};
```

Such a component can become difficult to understand and maintain.

Composition provides an alternative:

```tsx
type ModalProps = {
  children: React.ReactNode;
};

function Modal({ children }: ModalProps) {
  return (
    <div className="fixed inset-0 grid place-items-center bg-black/50 p-4">
      <section
        role="dialog"
        aria-modal="true"
        className="w-full max-w-md rounded-xl bg-white p-6"
      >
        {children}
      </section>
    </div>
  );
}
```

Usage:

```tsx
<Modal>
  <header>
    <h2 className="text-xl font-semibold">
      Delete Account
    </h2>
    <p>Are you sure you want to continue?</p>
  </header>

  <footer className="mt-6 flex justify-end gap-3">
    <button type="button">Cancel</button>
    <button type="button">Delete</button>
  </footer>
</Modal>
```

This example demonstrates composition, although a production modal also needs focus management, keyboard dismissal, and appropriate dialog behavior.

# 🗁 Decide Where State Belongs

State ownership is one of the most important component design decisions.

A component should own state when that state is relevant only to its internal behavior.

For example:

```tsx
import { useState } from "react";

function PasswordInput() {
  const [visible, setVisible] = useState(false);

  return (
    <div>
      <input
        type={visible ? "text" : "password"}
        placeholder="Enter password"
      />

      <button
        type="button"
        onClick={() => setVisible((current) => !current)}
      >
        {visible ? "Hide" : "Show"}
      </button>
    </div>
  );
}
```

The visibility state belongs inside `PasswordInput` because it does not need to be shared.

However, when multiple components need the same state, move ownership to their closest appropriate common parent or use a suitable shared-state mechanism.

Example:

```text
ProductPage
├── ProductFilters
└── ProductList
```

If both components need the selected category, the parent can own that state and pass the necessary values and callbacks to its children.

Avoid placing every piece of state in a global store. Keep state as close as practical to the components that need it.

# 🗁 Reduce Component Coupling

Coupling describes how strongly one component depends on another component's internal implementation.

Highly coupled components are difficult to modify independently.

Example of excessive coupling:

```tsx
function UserProfile() {
  return (
    <div>
      <div className="user-profile-header">
        {/* Internal implementation of another feature */}
      </div>
    </div>
  );
}
```

A better approach is to depend on a component's public interface:

```tsx
function UserProfile() {
  return (
    <div>
      <UserProfileHeader
        title="My Profile"
        subtitle="Manage your personal information"
      />
    </div>
  );
}
```

The parent depends on the component API rather than its internal markup.

**Techniques for reducing coupling:**

* Use explicit props.
* Prefer composition.
* Avoid accessing another component's internal state.
* Keep shared logic in appropriate modules.
* Avoid unnecessary global dependencies.
* Define clear ownership of data and state.

# 🗁 Improve Component Cohesion

Cohesion describes how closely the responsibilities within a component relate to one another.

A highly cohesive component performs a focused task.

For example, `ProductPrice` might display:

* Current price.
* Original price.
* Discount information.

These responsibilities are related.

However, adding authentication management or unrelated navigation behavior would reduce its cohesion.

Good component design aims for:

* High cohesion.
* Low coupling.

This combination helps create components that can evolve independently.

# 🗁 Design Components for Error and Empty States

Components should account for more than successful data rendering.

Real applications frequently encounter:

* Missing data.
* Empty collections.
* Loading operations.
* Failed requests.
* Invalid input.
* Permission restrictions.

Example:

```tsx
type UserListProps = {
  users: Array<{
    id: string;
    name: string;
  }>;
  loading: boolean;
  error?: string;
};

function UserList({
  users,
  loading,
  error,
}: UserListProps) {
  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  if (users.length === 0) {
    return <p>No users found.</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

A component API should make important states explicit when its consumers need to control them.

For more complex components, consider whether loading, error, and empty-state rendering should be handled internally or supplied through composition.

# 🗁 Design Accessible Components

Accessibility should be considered during component design, not added as an afterthought.

For example, a button should use the native `<button>` element rather than a clickable `<div>`.

```tsx
type ActionButtonProps = {
  children: React.ReactNode;
  onClick: () => void;
  disabled?: boolean;
};

function ActionButton({
  children,
  onClick,
  disabled = false,
}: ActionButtonProps) {
  return (
    <button
      type="button"
      onClick={onClick}
      disabled={disabled}
      className="rounded-lg bg-blue-600 px-4 py-2 text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600 disabled:cursor-not-allowed disabled:opacity-50"
    >
      {children}
    </button>
  );
}
```

A reusable component should provide accessible defaults wherever possible.

Consider:

* Semantic HTML.
* Keyboard interaction.
* Focus management.
* Accessible names.
* Form labels.
* Color contrast.
* Appropriate ARIA attributes.

Complex interactive components such as dialogs, menus, and comboboxes require additional accessibility behavior.

# 🗁 Avoid Premature Abstraction

Not every piece of JSX needs to become a reusable component.

Premature abstraction occurs when developers create generalized components before understanding whether the abstraction is actually useful.

For example, extracting a component used only once does not automatically improve the architecture.

A useful decision process:

* Is the same interface repeated?
* Does the section have a distinct responsibility?
* Does it have meaningful state or behavior?
* Would independent testing be useful?
* Does extraction improve readability?
* Is the proposed API simpler than the original implementation?

If the answer to most of these questions is no, keeping the markup in its current component may be the better decision.

# 🗁 Component Design Workflow

A practical component design workflow can be followed for new features.

**Understand the requirement**

Determine what the interface should accomplish and what user interactions it supports.

**Identify responsibilities**

Divide the feature into logical areas with clear responsibilities.

**Define component boundaries**

Determine which parts should be independent components and which should remain together.

**Design component APIs**

Define required props, optional props, callbacks, and composition points.

**Determine state ownership**

Decide whether state belongs locally, in a parent, in context, or in an external store.

**Plan accessibility**

Identify semantic elements, keyboard behavior, labels, and focus requirements.

**Implement components**

Build the components using the chosen framework and styling approach.

**Test behavior**

Verify rendering, interactions, edge cases, and accessibility.

**Refine the architecture**

Remove unnecessary abstractions and improve unclear boundaries.

# 🗁 Practical Exercise: Design a Product Feature

Design a product details feature for an e-commerce application.

Required functionality:

* Display product information.
* Display product images.
* Select product variants.
* Change product quantity.
* Add the product to the cart.
* Display product availability.

Suggested component hierarchy:

```text
ProductDetailsPage
├── ProductGallery
│   ├── MainProductImage
│   └── ProductThumbnails
├── ProductInformation
│   ├── ProductTitle
│   ├── ProductRating
│   ├── ProductPrice
│   └── ProductAvailability
└── ProductPurchase
    ├── VariantSelector
    ├── QuantitySelector
    └── AddToCartButton
```

**Tasks:**

* Define the responsibility of every component.
* Identify which components should be reusable.
* Design TypeScript prop interfaces.
* Determine where selected variant and quantity state should live.
* Define callbacks for user interactions.
* Identify loading, error, and unavailable-product states.
* Consider keyboard and screen-reader accessibility.

# 🗁 Key Takeaways

* Component design defines the structure, responsibilities, and interfaces of UI components.
* Every component should have a cohesive responsibility.
* Good component boundaries reduce coupling.
* High cohesion and low coupling support maintainable architecture.
* Component APIs should be explicit and predictable.
* Composition helps avoid components with excessive configuration properties.
* State should be owned by the closest appropriate component or shared-state layer.
* Components should account for errors, empty states, and accessibility.
* Avoid premature abstraction and unnecessary component fragmentation.
* Good component design makes frontend applications easier to extend, test, and maintain.
