# Reusability

Reusability is the ability to use existing software components, functions, modules, services, or designs in multiple places without unnecessarily duplicating their implementation.

It is an important software engineering principle because it reduces repeated work, improves consistency, and makes systems easier to maintain.

A reusable component provides functionality through a clearly defined interface and can be used in different contexts without depending on unnecessary implementation details.

Reusability does not mean making every piece of code generic. It means identifying functionality that genuinely benefits from being shared and designing it appropriately.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand software reusability.
* Identify opportunities for code reuse.
* Distinguish useful abstraction from overengineering.
* Design reusable functions, classes, and modules.
* Apply composition and dependency injection.
* Build reusable frontend components and backend services.
* Understand shared libraries and package management.
* Avoid common code reuse mistakes.

# 🗁 Understanding Reusability

### 🖆 Definition

Reusability is the ability to use an existing software asset in multiple contexts with minimal modification.

Software assets that can be reused include:

* Functions.
* Classes.
* Components.
* Modules.
* Libraries.
* Packages.
* APIs.
* Services.
* Frameworks.
* Architectural patterns.
* Infrastructure configurations.

### 🖆 Example of Code Duplication

Consider two functions that perform the same calculation:

```typescript
function calculateProductTax(price: number): number {
  return price * 0.15;
}

function calculateServiceTax(price: number): number {
  return price * 0.15;
}
```

If both functions implement the same business rule, the calculation can be shared.

### 🖆 Reusable Implementation

```typescript
function calculateTax(
  amount: number,
  taxRate: number
): number {
  return amount * taxRate;
}

const productTax = calculateTax(1000, 0.15);
const serviceTax = calculateTax(2000, 0.15);
```

The shared function reduces duplication and allows the calculation to evolve in one place.

### 🖆 Reusability vs. Duplication

| Reusability | Duplication |
|---|---|
| Shares an appropriate implementation | Repeats implementation |
| Centralizes common behavior | Allows behavior to diverge |
| Can reduce maintenance effort | Can increase maintenance effort |
| Requires suitable abstraction | May be simpler initially |
| Introduces shared dependencies | Keeps implementations independent |

Duplication is not always harmful. Two similar implementations may represent different business rules and should remain separate when their reasons for changing differ.

# 🗁 Benefits of Reusability

### 🖆 Reduced Development Time

Existing components can be used instead of implementing the same functionality repeatedly.

Examples:

* Reusing authentication middleware.
* Reusing form validation logic.
* Reusing database access utilities.
* Reusing API response structures.

### 🖆 Improved Consistency

When multiple parts of an application use the same implementation, they are more likely to follow the same behavior and conventions.

For example, a shared date formatter can ensure consistent date presentation.

### 🖆 Easier Maintenance

A shared implementation can be updated centrally when the underlying behavior is genuinely common.

This reduces the number of places that need modification.

### 🖆 Better Testability

Reusable components can be tested independently and then used by multiple consumers.

A well-tested validation utility, for example, can provide consistent behavior throughout an application.

### 🖆 Reduced Defects

Centralized implementation can prevent inconsistent copies of the same logic from developing different bugs.

However, defects in shared components can also affect multiple consumers, so reusable components require careful testing.

# 🗁 Levels of Reusability

### 🖆 Function-Level Reusability

Small functions encapsulate operations that can be used in multiple places.

```typescript
function formatCurrency(
  amount: number,
  currency = "USD"
): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency
  }).format(amount);
}

console.log(formatCurrency(1200));
console.log(formatCurrency(850, "EUR"));
```

### 🖆 Class-Level Reusability

Classes can encapsulate reusable state and behavior.

```typescript
class Pagination {
  constructor(
    public page: number,
    public limit: number
  ) {}

  getOffset(): number {
    return (this.page - 1) * this.limit;
  }

  getTotalPages(totalItems: number): number {
    return Math.ceil(totalItems / this.limit);
  }
}

const pagination = new Pagination(2, 10);

console.log(pagination.getOffset());
console.log(pagination.getTotalPages(95));
```

### 🖆 Module-Level Reusability

A module groups related functionality behind an importable interface.

```typescript
// utils/string.ts

export function capitalize(value: string): string {
  if (!value) {
    return value;
  }

  return value[0].toUpperCase() + value.slice(1);
}

export function truncate(
  value: string,
  maxLength: number
): string {
  if (value.length <= maxLength) {
    return value;
  }

  return `${value.slice(0, maxLength)}...`;
}
```

Consumers can import the functions:

```typescript
import {
  capitalize,
  truncate
} from "./utils/string";

console.log(capitalize("hello"));
console.log(truncate("A long description", 10));
```

### 🖆 Component-Level Reusability

UI components can be reused across multiple pages and features.

```tsx
type ButtonProps = {
  label: string;
  disabled?: boolean;
  onClick: () => void;
};

function Button({
  label,
  disabled = false,
  onClick
}: ButtonProps) {
  return (
    <button
      disabled={disabled}
      onClick={onClick}
    >
      {label}
    </button>
  );
}
```

Usage:

```tsx
function LoginPage() {
  return (
    <Button
      label="Sign In"
      onClick={() => console.log("Signing in")}
    />
  );
}

function RegisterPage() {
  return (
    <Button
      label="Create Account"
      onClick={() => console.log("Registering")}
    />
  );
}
```

### 🖆 Service-Level Reusability

Services expose reusable business capabilities through interfaces or APIs.

Examples:

* Authentication services.
* Notification services.
* Payment services.
* File storage services.
* Reporting services.

### 🖆 Package-Level Reusability

A package provides functionality that can be shared across projects.

Examples:

* A shared TypeScript validation package.
* An internal logging library.
* A reusable API client.
* A design system package.

# 🗁 Principles of Reusable Design

### 🖆 Single Responsibility

A reusable component should have a clear responsibility.

A function that performs validation, database operations, email delivery, and response formatting is difficult to reuse independently.

Prefer focused components.

```typescript
function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}
```

### 🖆 High Cohesion

Related functionality should be grouped together.

A string utility module should contain string-related operations rather than unrelated database or payment functionality.

### 🖆 Low Coupling

Reusable components should avoid unnecessary dependencies on specific implementations.

Use interfaces and dependency injection where they provide meaningful flexibility.

### 🖆 Encapsulation

Expose only the functionality consumers need.

Keep implementation details private whenever possible.

### 🖆 Explicit Interfaces

Reusable components should have understandable inputs, outputs, and behavior.

```typescript
interface Notification {
  recipient: string;
  subject: string;
  message: string;
}

interface NotificationService {
  send(notification: Notification): Promise<void>;
}
```

### 🖆 Configuration Over Hardcoding

Reusable components should accept appropriate configuration instead of depending on project-specific constants.

```typescript
function paginate<T>(
  items: T[],
  page: number,
  limit: number
): T[] {
  const start = (page - 1) * limit;

  return items.slice(start, start + limit);
}
```

The function works with different item types and pagination settings.

# 🗁 Generic Programming

### 🖆 What Is Generic Programming?

Generic programming allows components to operate on different data types while preserving type safety.

TypeScript generics are useful for creating reusable functions, classes, and interfaces.

### 🖆 Generic Function

```typescript
function identity<T>(value: T): T {
  return value;
}

const name = identity<string>("Alex");
const age = identity<number>(25);
const active = identity<boolean>(true);
```

The same implementation supports different types.

### 🖆 Generic Repository Interface

```typescript
interface Repository<T, ID> {
  findById(id: ID): Promise<T | null>;
  findAll(): Promise<T[]>;
  create(data: Partial<T>): Promise<T>;
  delete(id: ID): Promise<void>;
}
```

Different repositories can implement the same contract.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

interface Product {
  id: number;
  name: string;
  price: number;
}
```

```typescript
class UserRepository implements Repository<User, string> {
  async findById(id: string): Promise<User | null> {
    // Database lookup
    return null;
  }

  async findAll(): Promise<User[]> {
    return [];
  }

  async create(data: Partial<User>): Promise<User> {
    return data as User;
  }

  async delete(id: string): Promise<void> {
    // Delete user
  }
}
```

### 🖆 Generic Constraints

Constraints restrict which types can be supplied to a generic.

```typescript
interface Identifiable {
  id: string | number;
}

function getEntityId<T extends Identifiable>(
  entity: T
): string | number {
  return entity.id;
}
```

The function accepts different objects as long as they contain a compatible `id`.

### 🖆 Avoid Excessive Generic Abstraction

Generics are valuable when they express real shared behavior.

Avoid complicated type systems that make a simple component harder to understand or use.

# 🗁 Composition and Reusability

### 🖆 What Is Composition?

Composition builds larger functionality by combining smaller components.

Instead of creating a large class hierarchy, a system can assemble behavior from independent objects or functions.

### 🖆 Example

```typescript
interface Logger {
  log(message: string): void;
}

interface EmailSender {
  send(to: string, message: string): Promise<void>;
}

class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(message);
  }
}

class WelcomeService {
  constructor(
    private readonly logger: Logger,
    private readonly emailSender: EmailSender
  ) {}

  async welcomeUser(email: string): Promise<void> {
    this.logger.log(`Welcoming ${email}`);

    await this.emailSender.send(
      email,
      "Welcome to our application"
    );
  }
}
```

The service composes logging and email capabilities without owning their implementations.

### 🖆 Composition vs. Inheritance

| Composition | Inheritance |
|---|---|
| Combines independent capabilities | Extends an existing class |
| Favors explicit dependencies | Establishes an inheritance relationship |
| Often offers flexible behavior assembly | Can create rigid hierarchies |
| Supports substituting implementations | Depends on inheritance contracts |

Inheritance remains useful when there is a genuine subtype relationship. Composition is often preferable when the goal is simply to reuse behavior.

# 🗁 Reusable Architecture

### 🖆 Layered Architecture

A layered architecture separates responsibilities into distinct areas.

```mermaid
flowchart TD
    A["Presentation Layer"] --> B["Application Layer"]
    B --> C["Domain Layer"]
    B --> D["Infrastructure Layer"]
    D --> E["Database"]
    D --> F["External Services"]
```

Reusable business logic should generally remain independent of presentation details.

For example, a pricing calculation should not depend on Express request objects or React components.

### 🖆 Hexagonal Architecture

Hexagonal architecture organizes an application around its domain logic and uses ports and adapters to interact with external systems.

```mermaid
flowchart TD
    A["HTTP Adapter"] --> B["Application Core"]
    C["CLI Adapter"] --> B
    B --> D["Repository Port"]
    B --> E["Notification Port"]
    D --> F["Database Adapter"]
    E --> G["Email Adapter"]
```

This approach supports reuse of application logic across different delivery mechanisms.

### 🖆 Domain-Driven Design

Domain-driven design encourages the organization of software around business domains.

Reusable domain concepts may include:

* Value objects.
* Entities.
* Domain services.
* Domain events.
* Shared domain policies.

However, separate bounded contexts should not automatically share one implementation simply because their concepts have similar names.

Each context may have different rules and meanings.

# 🗁 Reusable Frontend Components

### 🖆 Component Design

Reusable frontend components should provide clear APIs and predictable behavior.

Consider:

* Component responsibilities.
* Props and configuration.
* Accessibility.
* State ownership.
* Event handling.
* Styling boundaries.
* Composition.
* Error and loading states.

### 🖆 Example: Reusable Input Component

```tsx
type InputProps = {
  label: string;
  name: string;
  type?: "text" | "email" | "password";
  value: string;
  error?: string;
  onChange: (value: string) => void;
};

function Input({
  label,
  name,
  type = "text",
  value,
  error,
  onChange
}: InputProps) {
  return (
    <div>
      <label htmlFor={name}>{label}</label>

      <input
        id={name}
        name={name}
        type={type}
        value={value}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? `${name}-error` : undefined}
        onChange={(event) => onChange(event.target.value)}
      />

      {error && (
        <p id={`${name}-error`}>
          {error}
        </p>
      )}
    </div>
  );
}
```

### 🖆 Composition-Based Components

A reusable component does not always need to handle every possible configuration through props.

Composition can provide flexibility.

```tsx
type CardProps = {
  children: React.ReactNode;
};

function Card({ children }: CardProps) {
  return <section className="card">{children}</section>;
}
```

Usage:

```tsx
<Card>
  <h2>Account Details</h2>
  <p>Manage your account information.</p>
  <button>Update</button>
</Card>
```

The card can support different content without requiring specialized variants for every use case.

# 🗁 Reusable Backend Components

### 🖆 Middleware

Middleware is reusable application logic that executes during request processing.

Examples include:

* Authentication.
* Authorization.
* Request logging.
* Rate limiting.
* Input validation.
* Error handling.

```typescript
import type {
  Request,
  Response,
  NextFunction
} from "express";

function requestLogger(
  req: Request,
  res: Response,
  next: NextFunction
): void {
  console.log(`${req.method} ${req.path}`);

  next();
}
```

The same middleware can be registered across multiple routes or applications.

### 🖆 Service Classes

Services encapsulate reusable business operations.

```typescript
class DiscountService {
  calculate(
    price: number,
    discountRate: number
  ): number {
    if (price < 0) {
      throw new Error("Price cannot be negative");
    }

    if (discountRate < 0 || discountRate > 1) {
      throw new Error("Invalid discount rate");
    }

    return price * (1 - discountRate);
  }
}
```

Multiple application features can use the same service when they share the same discount policy.

### 🖆 Shared Validation

Validation schemas can be reused across API endpoints when the validation requirements are identical.

For example, a shared email validation function may be used during registration, profile updates, and invitation workflows.

Keep transport-specific validation separate from domain invariants when their responsibilities differ.

# 🗁 Shared Libraries and Packages

### 🖆 What Is a Shared Library?

A shared library packages reusable functionality so that multiple applications can consume it.

A library might contain:

* Common TypeScript types.
* Date utilities.
* Validation functions.
* API clients.
* Logging abstractions.
* Domain-specific helpers.

### 🖆 Example Monorepo Structure

```text
workspace/
├── apps/
│   ├── web/
│   ├── api/
│   └── admin/
├── packages/
│   ├── shared-types/
│   ├── validation/
│   ├── logger/
│   └── utilities/
├── package.json
└── tsconfig.json
```

### 🖆 Benefits

* Shared implementation.
* Consistent behavior.
* Centralized maintenance.
* Easier collaboration.
* Reduced duplication across applications.

### 🖆 Risks

* Shared packages can become tightly coupled to every consumer.
* Changes may affect multiple applications.
* Versioning becomes important.
* Release coordination may become more complicated.
* Shared libraries can accumulate unrelated functionality.

### 🖆 Package Boundaries

A package should have a focused purpose and a stable public interface.

Avoid turning a shared package into a collection of unrelated utilities.

# 🗁 API Reusability

### 🖆 Reusable APIs

An API exposes capabilities that different consumers can use through a defined contract.

Good API design considers:

* Consistent naming.
* Predictable responses.
* Clear error behavior.
* Input validation.
* Authentication and authorization.
* Versioning.
* Backward compatibility.
* Documentation.

### 🖆 Example REST API

```http
GET /api/users/:id
POST /api/users
PATCH /api/users/:id
DELETE /api/users/:id
```

Different clients can consume the same user management API.

### 🖆 Reusable API Client

```typescript
class ApiClient {
  constructor(
    private readonly baseUrl: string
  ) {}

  async get<T>(path: string): Promise<T> {
    const response = await fetch(
      `${this.baseUrl}${path}`
    );

    if (!response.ok) {
      throw new Error(
        `Request failed: ${response.status}`
      );
    }

    return response.json() as Promise<T>;
  }
}
```

Usage:

```typescript
const api = new ApiClient("https://api.example.com");

const user = await api.get<User>("/users/123");
```

A shared API client can centralize common transport behavior.

Production implementations should also consider authentication, timeouts, cancellation, response validation, and consistent error types.

# 🗁 Reusability and Design Patterns

### 🖆 Factory Pattern

A factory centralizes object creation and can provide reusable construction logic.

### 🖆 Strategy Pattern

A strategy allows interchangeable implementations of an operation.

### 🖆 Adapter Pattern

An adapter allows incompatible interfaces to work together.

### 🖆 Decorator Pattern

A decorator adds behavior to an existing component without changing its core implementation.

### 🖆 Template Method Pattern

A template method defines a reusable algorithm structure while allowing selected steps to vary.

Design patterns are useful when they solve recurring design problems. They should not be introduced merely to make code appear more abstract.

# 🗁 Avoiding Overengineering

### 🖆 The Abstraction Trap

Creating an abstraction too early can increase complexity.

For example, two functions may currently look similar but represent different business rules.

Combining them into a generic framework could make future changes harder.

### 🖆 Premature Generalization

Avoid building complex configuration systems for requirements that do not exist.

Start with the simplest design that satisfies current needs.

### 🖆 Rule of Three

A practical heuristic is to consider abstraction when similar behavior appears in three places.

This is not a strict rule. Some functionality deserves a shared abstraction earlier, especially when it represents an important business invariant or security requirement.

### 🖆 Signs of Overengineering

* Too many interfaces for trivial operations.
* Excessive generic parameters.
* Deep inheritance hierarchies.
* Configuration for hypothetical scenarios.
* Multiple abstraction layers with no meaningful separation.
* Difficult navigation for simple functionality.

### 🖆 Choosing Between Reuse and Duplication

Ask:

1. Do these implementations represent the same responsibility?
2. Do they follow the same business rules?
3. Are they likely to change for the same reasons?
4. Would sharing them reduce maintenance effort?
5. Would the abstraction be understandable to consumers?

If the implementations have different reasons to change, keeping them separate may be the better design.

# 🗁 Reusability Best Practices

### 🖆 Design

* [ ] Identify genuinely shared behavior.
* [ ] Give components clear responsibilities.
* [ ] Use explicit interfaces.
* [ ] Keep coupling low.
* [ ] Maintain high cohesion.
* [ ] Prefer composition when it provides flexibility.
* [ ] Use generics when they improve type-safe reuse.
* [ ] Avoid unnecessary abstraction.

### 🖆 Implementation

* [ ] Use meaningful function and module names.
* [ ] Validate inputs appropriately.
* [ ] Avoid hidden global dependencies.
* [ ] Make configuration explicit.
* [ ] Keep public interfaces small.
* [ ] Handle errors consistently.
* [ ] Avoid exposing internal implementation details.

### 🖆 Maintenance

* [ ] Test shared components independently.
* [ ] Document public interfaces.
* [ ] Review changes for consumer impact.
* [ ] Manage package versions.
* [ ] Preserve backward compatibility where required.
* [ ] Remove unused abstractions.
* [ ] Monitor dependencies and security issues.

# 🗁 Practical Exercises

### 🖆 Exercise: Extract Reusable Functions

Find repeated calculations or transformations in an existing project.

Extract appropriate shared functions and update their consumers.

Verify that the behavior remains unchanged.

### 🖆 Exercise: Build a Generic Utility Library

Create a TypeScript package containing:

* A generic pagination utility.
* A date formatting function.
* A string normalization function.
* A reusable result type.
* A validation helper.

Write unit tests for every exported function.

### 🖆 Exercise: Build Reusable React Components

Create:

* Button.
* Input.
* Select.
* Card.
* Modal.
* Loading indicator.

Use clear props and accessible HTML elements.

### 🖆 Exercise: Design a Reusable Backend Service

Create a notification service with an interface that supports multiple providers.

Implement at least two notification adapters.

Use dependency injection to select the implementation.

### 🖆 Exercise: Identify Overengineering

Inspect a project containing multiple abstraction layers.

Identify abstractions that do not provide meaningful reuse or flexibility.

Simplify them while preserving behavior.

### 🖆 Exercise: Create a Shared Package

Create a monorepo package for shared TypeScript types.

Consume it from two applications.

Document its public API and versioning strategy.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is software reusability?
2. What types of software assets can be reused?
3. How does reusability reduce duplication?
4. What are the benefits of reusable components?
5. Why should reusable components have clear responsibilities?
6. How do cohesion and coupling affect reusability?
7. What is generic programming?
8. How do TypeScript generics support reusable implementations?
9. What is the difference between composition and inheritance?
10. How does dependency injection support reusability?
11. What is a shared library?
12. What are the risks of shared packages?
13. How can APIs provide reusable functionality?
14. What is premature generalization?
15. When might duplication be preferable to abstraction?
16. What is the Rule of Three?
17. How do design patterns support reusable architecture?
18. Why should shared components have independent tests?
19. How can versioning affect reusable packages?
20. What factors should be evaluated before introducing an abstraction?

# 🗁 Key Takeaways

* Reusability allows software assets to serve multiple appropriate contexts.
* Reusable functions, classes, modules, components, services, and packages reduce unnecessary duplication.
* High cohesion and low coupling support effective reuse.
* Generic programming enables type-safe reusable implementations.
* Composition provides a flexible way to combine independent capabilities.
* Dependency injection allows components to use interchangeable implementations.
* Shared libraries and APIs support reuse across applications.
* Design patterns provide established approaches to recurring design problems.
* Premature abstraction and overengineering can reduce maintainability.
* Similar-looking code should not automatically be combined if its business responsibilities differ.
* Reusable components require clear interfaces, appropriate tests, and deliberate version management.
* The goal is useful reuse, not maximum abstraction.
