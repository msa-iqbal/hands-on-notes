# Separation of Concerns

Separation of Concerns (SoC) is a software design principle that divides an application into distinct parts, where each part handles a specific responsibility.

The goal is to prevent unrelated responsibilities from becoming tightly coupled.

In frontend development, an application may involve several concerns:

* User interface rendering.
* User interaction.
* State management.
* Business logic.
* Data fetching.
* Form validation.
* Routing.
* Authentication.
* Styling.
* Error handling.

When these concerns are mixed together, components and modules become difficult to understand, test, reuse, and maintain.

Separation of concerns encourages developers to organize code so that each part has a clear purpose and changes can be made with minimal impact on unrelated functionality.

# 🗁 Understanding Separation of Concerns

Consider a React component responsible for displaying users.

A poorly structured component might handle everything:

```tsx
import { useEffect, useState } from "react";

export function UsersPage() {
  const [users, setUsers] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://api.example.com/users")
      .then((response) => response.json())
      .then((data) => setUsers(data))
      .finally(() => setLoading(false));
  }, []);

  function calculateActiveUsers() {
    return users.filter(
      (user) => user.active
    ).length;
  }

  return (
    <main>
      <h1>Users</h1>

      {loading ? (
        <p>Loading...</p>
      ) : (
        <>
          <p>
            Active users: {calculateActiveUsers()}
          </p>

          {users.map((user) => (
            <article key={user.id}>
              <h2>{user.name}</h2>
              <p>{user.email}</p>
            </article>
          ))}
        </>
      )}
    </main>
  );
}
```

This component handles:

* HTTP communication.
* Data management.
* Business calculations.
* Loading state.
* UI rendering.

It works, but all these responsibilities are coupled.

If the API changes, the component must change. If the business calculation changes, the same component must be modified. Testing the calculation independently is also difficult.

A better design separates these responsibilities.

```text
UsersPage
    │
    ├── UserList
    │     └── UserCard
    │
    ├── useUsers
    │     └── userService
    │
    └── userUtilities
          └── Business calculations
```

Each module has a more focused responsibility.

# 🗁 What Is a Concern?

A concern is a specific responsibility, behavior, or aspect of an application.

Examples:

| Concern | Responsibility |
| --- | --- |
| Presentation | Displaying information |
| State management | Managing application state |
| Data fetching | Retrieving remote data |
| Business logic | Enforcing application rules |
| Validation | Checking input correctness |
| Routing | Managing navigation |
| Authentication | Establishing user identity |
| Authorization | Controlling access |
| Styling | Defining visual presentation |
| Error handling | Managing failures |

A concern does not always require its own file, class, or directory.

The important thing is that responsibilities remain understandable and appropriately separated.

# 🗁 Single Responsibility Principle

The Single Responsibility Principle (SRP) is closely related to separation of concerns.

It states that a module should have one reason to change.

For example, a `UserCard` component should primarily be responsible for displaying user information.

It should not also:

* Retrieve users from an API.
* Manage application-wide authentication.
* Calculate order totals.
* Handle unrelated routing decisions.

A focused component:

```tsx
type User = {
  id: string;
  name: string;
  email: string;
};

type UserCardProps = {
  user: User;
};

export function UserCard({
  user,
}: UserCardProps) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </article>
  );
}
```

This component has a clear responsibility: presenting a user's information.

SRP does not mean every component must contain only one function or one line of code. It means responsibilities should be cohesive and changes should have a clear reason.

# 🗁 Separating UI and Business Logic

One of the most important applications of separation of concerns is keeping business logic independent from UI rendering.

Consider an e-commerce application that calculates a discount.

A tightly coupled component:

```tsx
type Product = {
  name: string;
  price: number;
};

export function ProductPrice({
  product,
}: {
  product: Product;
}) {
  const discount = 10;

  const discountedPrice =
    product.price -
    (product.price * discount) / 100;

  return (
    <div>
      <p>{product.name}</p>
      <p>
        Original: ${product.price}
      </p>
      <p>
        Discounted: ${discountedPrice}
      </p>
    </div>
  );
}
```

The calculation is embedded inside the presentation component.

Extracting the business logic:

```ts
export function calculateDiscountedPrice(
  price: number,
  discountPercentage: number
): number {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (
    discountPercentage < 0 ||
    discountPercentage > 100
  ) {
    throw new Error("Invalid discount percentage");
  }

  return price * (1 - discountPercentage / 100);
}
```

The component can now focus on rendering:

```tsx
import { calculateDiscountedPrice } from "./pricing";

type Product = {
  name: string;
  price: number;
};

export function ProductPrice({
  product,
}: {
  product: Product;
}) {
  const discountedPrice =
    calculateDiscountedPrice(product.price, 10);

  return (
    <div>
      <p>{product.name}</p>
      <p>Original: ${product.price}</p>
      <p>Discounted: ${discountedPrice}</p>
    </div>
  );
}
```

The calculation can be tested independently and reused in other parts of the application.

# 🗁 Separating Data Fetching and UI

Data fetching should not unnecessarily complicate presentation components.

A common approach is to move remote data access into a service and expose it through a custom hook.

**API service**

```ts
export type User = {
  id: string;
  name: string;
  email: string;
};

export async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "https://api.example.com/users"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json() as Promise<User[]>;
}
```

**Custom hook**

```tsx
import { useEffect, useState } from "react";
import { getUsers, type User } from "./user-service";

export function useUsers() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let active = true;

    async function loadUsers() {
      try {
        const result = await getUsers();

        if (active) {
          setUsers(result);
        }
      } catch {
        if (active) {
          setError("Unable to load users");
        }
      } finally {
        if (active) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    return () => {
      active = false;
    };
  }, []);

  return {
    users,
    loading,
    error,
  };
}
```

**Presentation component**

```tsx
import { useUsers } from "./use-users";

export function UsersPage() {
  const {
    users,
    loading,
    error,
  } = useUsers();

  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

Now:

* The service handles HTTP communication.
* The hook manages the component-facing data lifecycle.
* The component renders the UI.

For larger applications, a server-state library or framework-native data-fetching mechanism may own caching, deduplication, retries, and request lifecycle management. Separation of concerns still applies.

# 🗁 Separating State Management

State management is another concern that can become mixed with presentation logic.

Consider a shopping cart component that manages:

* Cart items.
* Quantity updates.
* Total calculations.
* Modal visibility.
* Checkout operations.

These responsibilities may become difficult to maintain in one component.

A better approach separates business-related state and behavior from presentation-specific state.

For example:

```tsx
import { useState } from "react";

type CartItem = {
  id: string;
  name: string;
  price: number;
  quantity: number;
};

export function useCart() {
  const [items, setItems] = useState<CartItem[]>([]);

  function addItem(item: CartItem) {
    setItems((current) => [
      ...current,
      item,
    ]);
  }

  function removeItem(id: string) {
    setItems((current) =>
      current.filter((item) => item.id !== id)
    );
  }

  function updateQuantity(
    id: string,
    quantity: number
  ) {
    setItems((current) =>
      current.map((item) =>
        item.id === id
          ? { ...item, quantity }
          : item
      )
    );
  }

  const total = items.reduce(
    (sum, item) =>
      sum + item.price * item.quantity,
    0
  );

  return {
    items,
    total,
    addItem,
    removeItem,
    updateQuantity,
  };
}
```

The cart hook owns cart behavior.

A component can focus on displaying the cart and forwarding user actions.

# 🗁 Separating Form Validation

Form validation is another responsibility that should not become scattered throughout a large form component.

Consider registration validation.

```ts
type RegistrationInput = {
  name: string;
  email: string;
  password: string;
};

type ValidationErrors = Partial<
  Record<keyof RegistrationInput, string>
>;

export function validateRegistration(
  input: RegistrationInput
): ValidationErrors {
  const errors: ValidationErrors = {};

  if (!input.name.trim()) {
    errors.name = "Name is required";
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(input.email)) {
    errors.email = "Enter a valid email address";
  }

  if (input.password.length < 8) {
    errors.password =
      "Password must contain at least 8 characters";
  }

  return errors;
}
```

A form component can call this function without containing every validation rule.

```tsx
import { useState } from "react";
import { validateRegistration } from "./validation";

export function RegistrationForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const errors = validateRegistration({
      name,
      email,
      password,
    });

    if (Object.keys(errors).length > 0) {
      console.log(errors);
      return;
    }

    console.log("Registration submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={name}
        onChange={(event) =>
          setName(event.target.value)
        }
        placeholder="Name"
      />

      <input
        type="email"
        value={email}
        onChange={(event) =>
          setEmail(event.target.value)
        }
        placeholder="Email"
      />

      <input
        type="password"
        value={password}
        onChange={(event) =>
          setPassword(event.target.value)
        }
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

The example separates validation rules from form rendering. A production form should also display validation errors and perform server-side validation.

# 🗁 Separating Styling and Structure

Styling is a presentation concern.

Mixing extensive styling rules with application logic can make components harder to maintain.

Several approaches can help:

**CSS Modules**

```text
components/
└── Button/
    ├── Button.tsx
    └── Button.module.css
```

**Tailwind CSS**

```tsx
export function Button() {
  return (
    <button className="rounded-md bg-blue-600 px-4 py-2 text-white">
      Save
    </button>
  );
}
```

**Design tokens**

```css
:root {
  --color-primary: #2563eb;
  --spacing-medium: 1rem;
  --radius-medium: 0.5rem;
}
```

Each approach can support separation of styling decisions from business behavior.

The right choice depends on the styling system and project requirements.

# 🗁 Separation of Concerns in Frontend Architecture

Separation of concerns can be applied at multiple levels.

**Component level**

A component should have a cohesive UI responsibility.

**Module level**

A module should expose a clear set of related functionality.

**Feature level**

A feature should own a distinct business capability.

**Application level**

Application layers should separate presentation, workflows, business rules, and infrastructure.

**System level**

The frontend should interact with backend services and external systems through defined contracts.

These levels complement one another.

For example, a well-designed component can still belong to a poorly structured feature. Good architecture requires appropriate separation at each level.

# 🗁 Separation of Concerns vs Single Responsibility Principle

These concepts are related but not identical.

| Aspect | Separation of Concerns | Single Responsibility Principle |
| --- | --- | --- |
| Main idea | Separate distinct responsibilities | Give a module one reason to change |
| Scope | Components, modules, layers, systems | Individual modules or units |
| Focus | Organization of responsibilities | Cohesion and change boundaries |
| Application | Broad architectural design principle | Specific design principle |

Separation of concerns is a broader architectural principle.

SRP is one way to apply separation of concerns when designing modules and components.

# 🗁 Separation of Concerns vs Separation of Layers

Layered architecture is one architectural approach that applies separation of concerns.

For example:

* Presentation layer handles UI.
* Application layer coordinates workflows.
* Domain layer handles business rules.
* Infrastructure layer communicates with external systems.

However, separation of concerns does not require a layered architecture.

A feature-based application can also separate concerns inside each feature.

The principle is broader than any particular folder structure or architectural pattern.

# 🗁 Benefits of Separation of Concerns

**Improved maintainability**

Changes are easier when responsibilities are clearly organized.

**Better testability**

Business logic and utility functions can be tested independently of UI rendering.

**Improved reusability**

Independent modules can be reused in different contexts.

**Reduced coupling**

Changes in one concern are less likely to break unrelated functionality.

**Better readability**

Developers can understand what a component or module is responsible for.

**Easier collaboration**

Developers can work on different concerns with clearer boundaries.

**Simpler debugging**

Problems can be investigated within the relevant responsibility.

# 🗁 Common Mistakes

**Over-separating everything**

Not every small function requires its own file, service, or abstraction.

**Creating unnecessary hooks**

A custom hook is useful when it encapsulates reusable React behavior or meaningfully separates component logic. Moving a few lines into a hook does not automatically improve architecture.

**Duplicating logic**

Separating concerns should not lead to multiple implementations of the same business rule.

**Mixing unrelated responsibilities**

A component that handles authentication, product calculations, API requests, and UI rendering has too many reasons to change.

**Confusing folder structure with separation**

Creating folders named `services`, `components`, and `utils` does not guarantee that responsibilities are actually separated.

**Creating excessive abstraction layers**

Too many wrappers and pass-through functions can make code harder to follow.

**Ignoring data flow**

Separating components and services is not enough if dependencies and state ownership remain unclear.

# 🗁 Best Practices

* Give components and modules clear responsibilities.
* Keep business rules independent of UI rendering.
* Separate infrastructure communication from business logic.
* Keep state close to the functionality that owns it.
* Extract reusable validation and calculation logic.
* Use custom hooks when they provide meaningful behavioral reuse.
* Prefer cohesive modules over arbitrary file fragmentation.
* Keep dependencies explicit.
* Avoid unnecessary abstractions.
* Apply separation at component, feature, and application levels.
* Refactor when responsibilities become difficult to understand or test.

# 🗁 Practical Exercises

**Exercise: Refactor a Large Component**

Create a component that handles:

* API requests.
* Loading and error states.
* Business calculations.
* Data rendering.
* User interactions.

Refactor it into focused modules.

**Exercise: Extract Business Logic**

Create a product pricing component and extract discount calculations into independent functions.

**Exercise: Separate Data Access**

Move HTTP requests into a service and expose the required operations through a custom hook or application service.

**Exercise: Extract Validation**

Create reusable validation functions for login and registration forms.

**Exercise: Review Component Responsibilities**

Inspect an existing React application and identify components with multiple unrelated responsibilities.

Refactor them where doing so improves cohesion.

**Exercise: Test Independently**

Write unit tests for extracted business logic without rendering React components.

# 🗁 Key Takeaways

* Separation of Concerns divides an application into distinct responsibilities.
* A concern represents a particular aspect of application behavior.
* Components should focus on cohesive presentation responsibilities.
* Business logic should remain independent of UI rendering.
* Data fetching and infrastructure communication can be separated from presentation.
* State management and validation should have clear ownership.
* The Single Responsibility Principle supports separation of concerns at the module level.
* Layered and feature-based architectures both apply this principle.
* Good separation improves maintainability, testability, and reusability.
* Separation should be meaningful rather than creating unnecessary abstractions.

Separation of concerns is fundamental to maintainable frontend engineering. The objective is to make each part of an application responsible for a coherent purpose while keeping communication between parts clear and controlled.
