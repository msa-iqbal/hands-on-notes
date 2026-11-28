# Layered Architecture

Layered architecture is a software architectural pattern that organizes an application into logical layers, where each layer has a specific responsibility.

Each layer handles a particular part of the application and communicates with other layers through defined interfaces.

In frontend development, layered architecture helps separate:

* User interface rendering.
* Application workflows.
* Business rules.
* Data access.
* External infrastructure.

The primary objective is to separate responsibilities so that changes in one part of the application have minimal impact on other parts.

# 🗁 Understanding Layered Architecture

Consider a frontend application that displays a list of users.

Without clear separation, a React component might handle everything:

* Rendering the user interface.
* Making HTTP requests.
* Validating data.
* Applying business rules.
* Transforming API responses.
* Managing errors.

This creates a component with too many responsibilities.

Layered architecture separates these responsibilities into different layers.

<text></text>

```text
┌──────────────────────────────┐
│     Presentation Layer       │
│   React Components and UI    │
├──────────────────────────────┤
│     Application Layer        │
│  Use Cases and Workflows     │
├──────────────────────────────┤
│       Domain Layer           │
│   Business Rules and Models  │
├──────────────────────────────┤
│    Infrastructure Layer      │
│ APIs, Storage, External I/O   │
└──────────────────────────────┘
```

Each layer has a distinct responsibility:

| Layer | Responsibility |
| --- | --- |
| Presentation | Displays information and handles user interaction |
| Application | Coordinates application operations and workflows |
| Domain | Contains business rules and domain concepts |
| Infrastructure | Communicates with APIs, databases, storage, and external services |

This is a common layered design inspired by broader software architecture principles. A frontend application does not necessarily need every layer as a separate directory or package.

# 🗁 Presentation Layer

The presentation layer is responsible for the user interface.

In React applications, it commonly contains:

* Pages.
* Components.
* Layouts.
* UI state.
* Event handlers.
* Form presentation.
* Loading and error displays.

Example:

```tsx
type User = {
  id: string;
  name: string;
  email: string;
};

type UserListProps = {
  users: User[];
  onSelect: (user: User) => void;
};

export function UserList({
  users,
  onSelect,
}: UserListProps) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          <button
            type="button"
            onClick={() => onSelect(user)}
          >
            {user.name}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

The component focuses on rendering users and forwarding user interactions.

It does not need to know how users are retrieved from the backend.

**Presentation layer responsibilities:**

* Render UI.
* Display application data.
* Capture user input.
* Handle presentation-specific state.
* Communicate user actions to the application layer.

Avoid placing complex business rules and infrastructure logic directly inside presentation components.

# 🗁 Application Layer

The application layer coordinates operations that fulfill application requirements.

These operations are often called use cases or application services.

Examples include:

* Register a user.
* Log in.
* Create an order.
* Update a profile.
* Retrieve products.
* Submit a payment.

A use case coordinates the required operations without owning the low-level details of external infrastructure.

Example:

```ts
type User = {
  id: string;
  name: string;
  email: string;
};

type UserRepository = {
  getAll(): Promise<User[]>;
};

export function createGetUsers(
  userRepository: UserRepository
) {
  return async function getUsers(): Promise<User[]> {
    return userRepository.getAll();
  };
}
```

This application operation depends on an abstraction rather than a specific HTTP client.

The repository implementation can change without requiring the use case to understand the implementation details.

**Application layer responsibilities:**

* Coordinate use cases.
* Control application workflows.
* Invoke domain operations.
* Coordinate repositories and services.
* Handle application-level errors.
* Return results suitable for presentation.

# 🗁 Domain Layer

The domain layer contains the business concepts and rules of the application.

It should represent what the application is supposed to do, independent of UI frameworks and external infrastructure.

For an e-commerce application, domain concepts might include:

* Product.
* Cart.
* Order.
* Customer.
* Payment.
* Discount.

Example:

```ts
export type CartItem = {
  productId: string;
  price: number;
  quantity: number;
};

export function calculateCartTotal(
  items: CartItem[]
): number {
  return items.reduce(
    (total, item) =>
      total + item.price * item.quantity,
    0
  );
}
```

This function implements a business calculation without depending on React, HTTP requests, or browser APIs.

A more complex domain rule:

```ts
export type OrderItem = {
  price: number;
  quantity: number;
};

export function calculateOrderTotal(
  items: OrderItem[],
  discountPercentage: number
): number {
  if (
    discountPercentage < 0 ||
    discountPercentage > 100
  ) {
    throw new Error("Invalid discount percentage");
  }

  const subtotal = items.reduce(
    (total, item) =>
      total + item.price * item.quantity,
    0
  );

  return subtotal * (1 - discountPercentage / 100);
}
```

The domain layer should not depend on React components or browser-specific APIs.

**Domain layer responsibilities:**

* Business rules.
* Domain models.
* Business calculations.
* Domain validation.
* Domain-specific policies.
* Business invariants.

Not every frontend application needs a sophisticated domain layer. Its usefulness depends on how complex the business logic is.

# 🗁 Infrastructure Layer

The infrastructure layer implements communication with external systems.

It commonly contains:

* HTTP clients.
* API repositories.
* Browser storage adapters.
* Authentication SDK integrations.
* Analytics integrations.
* Third-party service clients.

Example repository implementation:

```ts
type User = {
  id: string;
  name: string;
  email: string;
};

export class HttpUserRepository {
  constructor(
    private readonly baseUrl: string
  ) {}

  async getAll(): Promise<User[]> {
    const response = await fetch(
      `${this.baseUrl}/users`
    );

    if (!response.ok) {
      throw new Error("Failed to retrieve users");
    }

    return response.json() as Promise<User[]>;
  }
}
```

This implementation knows how to communicate with the backend.

The application layer can depend on the repository contract without depending directly on this HTTP implementation.

**Infrastructure layer responsibilities:**

* HTTP communication.
* API response handling.
* External SDK integration.
* Browser storage access.
* Network error translation.
* Implementation of repository interfaces.

# 🗁 Dependency Direction

Dependency direction is one of the most important architectural decisions.

In a dependency-controlled design, high-level business policies should not depend directly on low-level implementation details.

For example:

```text
Presentation Layer
        │
        ▼
Application Layer
        │
        ▼
Domain Layer

Infrastructure Layer
        │
        └──── Implements interfaces
              required by application
```

The application layer defines the contracts it needs.

Infrastructure implements those contracts.

This prevents business operations from becoming tightly coupled to specific APIs or libraries.

For example:

* Application code requires a `UserRepository`.
* Infrastructure provides an `HttpUserRepository`.
* The application uses the repository contract.
* The HTTP implementation can be replaced without rewriting the application workflow.

This is closely related to the Dependency Inversion Principle.

# 🗁 Repository Pattern

The Repository Pattern provides an abstraction for accessing data.

It separates the application or domain-facing interface from the underlying data source.

A repository contract:

```ts
export type User = {
  id: string;
  name: string;
  email: string;
};

export interface UserRepository {
  getAll(): Promise<User[]>;
  getById(id: string): Promise<User | null>;
}
```

An HTTP implementation:

```ts
import type {
  User,
  UserRepository,
} from "./user-repository";

export class HttpUserRepository
  implements UserRepository {
  constructor(
    private readonly baseUrl: string
  ) {}

  async getAll(): Promise<User[]> {
    const response = await fetch(
      `${this.baseUrl}/users`
    );

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    return response.json() as Promise<User[]>;
  }

  async getById(id: string): Promise<User | null> {
    const response = await fetch(
      `${this.baseUrl}/users/${id}`
    );

    if (response.status === 404) {
      return null;
    }

    if (!response.ok) {
      throw new Error("Failed to fetch user");
    }

    return response.json() as Promise<User>;
  }
}
```

A use case can consume the interface:

```ts
import type {
  User,
  UserRepository,
} from "./user-repository";

export function createGetUser(
  repository: UserRepository
) {
  return async (
    id: string
  ): Promise<User | null> => {
    return repository.getById(id);
  };
}
```

This separation makes it possible to use different data sources without changing the application operation.

For example, a test can provide an in-memory repository instead of making real HTTP requests.

# 🗁 Dependency Injection

Dependency Injection is a technique for supplying a module with the dependencies it needs instead of allowing it to construct those dependencies internally.

Without dependency injection:

```ts
class UserService {
  private repository = new HttpUserRepository(
    "https://api.example.com"
  );

  async getUsers() {
    return this.repository.getAll();
  }
}
```

The service is tightly coupled to a specific repository implementation and API URL.

With dependency injection:

```ts
class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  async getUsers() {
    return this.repository.getAll();
  }
}
```

Now the dependency is supplied externally:

```ts
const repository = new HttpUserRepository(
  "https://api.example.com"
);

const userService = new UserService(repository);
```

Benefits include:

* Easier testing.
* Reduced coupling.
* Flexible implementations.
* Better control over configuration.
* Clearer dependencies.

Dependency injection does not require a dedicated DI framework. Constructor parameters and function arguments are often sufficient in frontend applications.

# 🗁 Example Layered Project Structure

A React and TypeScript application might use:

```text
src/
├── presentation/
│   ├── components/
│   │   └── UserList.tsx
│   ├── pages/
│   │   └── UsersPage.tsx
│   └── hooks/
│       └── useUsers.ts
│
├── application/
│   ├── use-cases/
│   │   └── get-users.ts
│   └── contracts/
│       └── user-repository.ts
│
├── domain/
│   ├── models/
│   │   └── user.ts
│   └── rules/
│
├── infrastructure/
│   ├── repositories/
│   │   └── http-user-repository.ts
│   └── api/
│       └── api-client.ts
│
└── main.tsx
```

This structure makes the architectural layers explicit.

For smaller applications, the same principles can be applied without creating separate top-level directories for every layer.

# 🗁 Complete Example: Retrieving Users

Consider an application that retrieves users from an API and displays them.

**Domain layer**

Define the user model:

```ts
// domain/models/user.ts

export type User = {
  id: string;
  name: string;
  email: string;
};
```

**Application layer**

Define the repository contract:

```ts
// application/contracts/user-repository.ts

import type { User } from "../../domain/models/user";

export interface UserRepository {
  getAll(): Promise<User[]>;
}
```

Create the use case:

```ts
// application/use-cases/get-users.ts

import type { UserRepository } from "../contracts/user-repository";

export function createGetUsers(
  repository: UserRepository
) {
  return () => repository.getAll();
}
```

**Infrastructure layer**

Implement the repository:

```ts
// infrastructure/repositories/http-user-repository.ts

import type { User } from "../../domain/models/user";
import type { UserRepository } from "../../application/contracts/user-repository";

export class HttpUserRepository
  implements UserRepository {
  async getAll(): Promise<User[]> {
    const response = await fetch(
      "https://api.example.com/users"
    );

    if (!response.ok) {
      throw new Error("Unable to load users");
    }

    return response.json() as Promise<User[]>;
  }
}
```

**Application composition**

Create the concrete dependencies:

```ts
// main.tsx

import { createGetUsers } from "./application/use-cases/get-users";
import { HttpUserRepository } from "./infrastructure/repositories/http-user-repository";

export const userRepository =
  new HttpUserRepository();

export const getUsers =
  createGetUsers(userRepository);
```

**Presentation layer**

A React component can use the application operation:

```tsx
// presentation/pages/UsersPage.tsx

import { useEffect, useState } from "react";
import type { User } from "../../domain/models/user";
import { getUsers } from "../../main";

export function UsersPage() {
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

  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} — {user.email}
        </li>
      ))}
    </ul>
  );
}
```

This example demonstrates the separation of responsibilities:

* Presentation displays the result.
* Application coordinates the retrieval operation.
* Domain defines the user model.
* Infrastructure performs the HTTP request.

In a production application, the composition root should be kept outside individual UI modules, and imports should follow the intended dependency direction. The example is deliberately small to demonstrate the pattern.

# 🗁 Testing Layered Applications

Layered architecture makes isolated testing easier.

Each layer can be tested according to its responsibility.

**Domain testing**

Test business rules without React or network requests.

```ts
import {
  calculateCartTotal,
} from "./cart";

test("calculates the cart total", () => {
  const total = calculateCartTotal([
    {
      productId: "p1",
      price: 10,
      quantity: 2,
    },
    {
      productId: "p2",
      price: 5,
      quantity: 3,
    },
  ]);

  expect(total).toBe(35);
});
```

**Application testing**

Use a fake repository:

```ts
const fakeRepository = {
  getAll: async () => [
    {
      id: "1",
      name: "Alice",
      email: "alice@example.com",
    },
  ],
};

const getUsers = createGetUsers(fakeRepository);

test("returns users from the repository", async () => {
  const users = await getUsers();

  expect(users).toHaveLength(1);
  expect(users[0].name).toBe("Alice");
});
```

**Infrastructure testing**

Test HTTP communication, response parsing, and error handling using mocked network requests.

**Presentation testing**

Test that the interface displays loading, success, and error states correctly.

# 🗁 Layered Architecture vs Feature-Based Architecture

These approaches solve different organizational problems and can be combined.

| Aspect | Layered architecture | Feature-based architecture |
| --- | --- | --- |
| Primary organization | Technical responsibility | Business capability |
| Main grouping | Presentation, application, domain, infrastructure | Users, products, orders |
| Focus | Separation of concerns | Feature ownership |
| Main benefit | Clear responsibility boundaries | Feature cohesion |
| Common challenge | Cross-layer navigation | Cross-feature dependencies |
| Suitable for | Separating application responsibilities | Organizing business functionality |

A layered project might organize the entire application by technical layers.

A feature-based project organizes it by business capabilities.

A hybrid architecture combines both.

Example:

```text
src/
├── features/
│   ├── users/
│   │   ├── presentation/
│   │   ├── application/
│   │   ├── domain/
│   │   └── infrastructure/
│   │
│   └── products/
│       ├── presentation/
│       ├── application/
│       ├── domain/
│       └── infrastructure/
│
└── shared/
    ├── components/
    └── infrastructure/
```

This can work well for complex applications, but it may introduce unnecessary nesting in smaller projects.

# 🗁 Advantages of Layered Architecture

* Clear separation of responsibilities.
* Better maintainability.
* Reduced coupling between business logic and infrastructure.
* Easier unit testing.
* More flexible infrastructure implementations.
* Better dependency management.
* Improved code organization.
* Easier replacement of external services.

# 🗁 Disadvantages and Trade-Offs

* More files and abstractions.
* Additional setup and dependency wiring.
* More navigation between layers.
* Potentially unnecessary complexity for small applications.
* Risk of creating pass-through layers with no meaningful responsibility.
* Poorly designed interfaces can still produce tight coupling.

A layered architecture should simplify change, not create additional ceremony without practical benefits.

# 🗁 Common Mistakes

**Putting business logic inside components**

Complex business rules should not be coupled to UI rendering.

**Making the domain depend on infrastructure**

Domain logic should not require a particular HTTP client or React component.

**Creating unnecessary abstractions**

Not every function needs an interface, repository, or service class.

**Using layers only as folder names**

A directory called `domain/` does not automatically make its contents independent of infrastructure.

**Allowing uncontrolled dependency direction**

Low-level implementation details should not become dependencies of high-level business policies.

**Creating pass-through services**

A layer that merely forwards every method without adding meaningful separation may not be necessary.

**Mixing application and domain responsibilities**

Application workflows coordinate operations; domain logic enforces business rules.

# 🗁 Best Practices

* Give each layer a clear responsibility.
* Keep business rules independent of UI and infrastructure.
* Define interfaces around meaningful dependencies.
* Use dependency injection where it improves flexibility.
* Keep dependencies explicit.
* Avoid unnecessary abstraction.
* Test domain and application logic independently.
* Keep the composition root responsible for wiring concrete implementations.
* Use repository abstractions when they provide meaningful value.
* Combine layered and feature-based organization when application complexity justifies it.
* Follow the simplest architecture that satisfies the application's requirements.

# 🗁 Practical Exercises

**Exercise: Identify Application Layers**

Take an existing React application and classify its code into:

* Presentation.
* Application.
* Domain.
* Infrastructure.

Identify responsibilities that currently overlap.

**Exercise: Build a Repository**

Create a `UserRepository` interface and implement it using `fetch`.

**Exercise: Implement Dependency Injection**

Modify a service so that its repository is supplied through its constructor or function arguments.

**Exercise: Separate Business Logic**

Extract a cart calculation from a React component into a domain function.

**Exercise: Test Application Logic**

Create a fake repository and test a use case without making HTTP requests.

**Exercise: Compare Architectural Approaches**

Organize a small application using:

* Technical layers.
* Feature modules.
* A hybrid structure.

Compare complexity, discoverability, and maintainability.

# 🗁 Key Takeaways

* Layered architecture organizes software by logical responsibilities.
* Presentation handles user interaction and UI rendering.
* Application coordinates workflows and use cases.
* Domain contains business rules and concepts.
* Infrastructure handles external systems and technical implementations.
* Dependency direction helps protect high-level business policies from low-level implementation details.
* Repository interfaces separate data access contracts from implementations.
* Dependency injection improves flexibility and testability.
* Layered and feature-based architectures can be combined.
* Architecture should provide practical benefits rather than unnecessary abstraction.

Layered architecture helps keep frontend applications maintainable by separating user interfaces, application workflows, business rules, and infrastructure concerns into understandable responsibilities.
