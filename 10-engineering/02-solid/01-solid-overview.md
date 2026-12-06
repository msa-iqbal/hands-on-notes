# SOLID Principles Overview

SOLID is a set of five object-oriented design principles that guide developers in structuring software components with clear responsibilities, controlled dependencies, and predictable behavior.

These principles help reduce the cost of change by making software easier to understand, test, extend, and maintain.

SOLID is not a programming language feature or a mandatory architectural pattern. It is a collection of design guidelines that can be applied using classes, interfaces, composition, modules, and other abstraction mechanisms.

# 🗁 What Are the SOLID Principles?

SOLID represents five principles:

| Letter | Principle | Primary Concern |
|---|---|---|
| S | Single Responsibility Principle | Responsibility and cohesion |
| O | Open/Closed Principle | Extensibility and modification |
| L | Liskov Substitution Principle | Behavioral substitutability |
| I | Interface Segregation Principle | Interface design |
| D | Dependency Inversion Principle | Dependency management |

Together, these principles help developers create components that are focused, replaceable, and loosely coupled.

# 🗁 Historical Background

The principles originated from ideas in object-oriented software design developed and discussed by Robert C. Martin.

The individual principles were established over time, and the SOLID acronym became a convenient way to remember five important design guidelines.

The principles are widely used in discussions about:

* Object-oriented programming.
* Software architecture.
* Domain-driven design.
* Maintainable application development.
* Dependency injection.
* Automated testing.
* Enterprise software development.

# 🗁 Understanding the Five Principles

### 🖆 Single Responsibility Principle

A module should have one reason to change.

A class should group responsibilities that belong together rather than combining unrelated operations.

For example, an invoice class might calculate invoice totals, while a separate service handles invoice delivery.

### 🖆 Open/Closed Principle

Software entities should be open for extension but closed for modification.

Developers should be able to introduce new behavior through suitable abstractions without repeatedly changing stable, existing code.

For example, a payment system can support additional payment providers through interchangeable payment implementations.

### 🖆 Liskov Substitution Principle

Subtypes must be usable wherever their base types are expected without changing the correctness of the program.

An implementation must honor the behavioral contract of the abstraction it represents.

For example, a read-only storage implementation should not pretend to satisfy an interface that promises unrestricted write operations.

### 🖆 Interface Segregation Principle

Clients should not depend on methods they do not need.

Instead of creating one large interface for unrelated capabilities, define smaller interfaces that represent specific client requirements.

For example, printing and scanning can be separate capabilities.

### 🖆 Dependency Inversion Principle

High-level modules should depend on abstractions rather than low-level implementation details.

For example, an order service should depend on a payment abstraction instead of directly constructing a specific payment provider.

# 🗁 How the Principles Work Together

Consider an order-processing system.

A poorly structured implementation might contain one class responsible for:

* Validating customer information.
* Calculating order totals.
* Saving orders.
* Processing payments.
* Sending email notifications.
* Generating invoices.

This design creates excessive coupling and makes changes risky.

A SOLID-oriented design separates responsibilities and introduces meaningful abstractions.

```mermaid
flowchart TD
    A["Order Application"] --> B["Order Service"]
    B --> C["Order Validator"]
    B --> D["Pricing Service"]
    B --> E["Payment Interface"]
    B --> F["Order Repository Interface"]
    B --> G["Notification Interface"]
    E --> H["Card Payment"]
    E --> I["Wallet Payment"]
    F --> J["SQL Repository"]
    F --> K["In-Memory Repository"]
    G --> L["Email Notification"]
    G --> M["SMS Notification"]
```

The design illustrates several principles:

* SRP: Each component has a focused responsibility.
* OCP: New payment and notification implementations can be introduced through existing abstractions.
* LSP: Implementations must honor their interface contracts.
* ISP: Components depend only on the capabilities they require.
* DIP: The order service depends on abstractions instead of concrete infrastructure implementations.

# 🗁 Cohesion and Coupling

Two important software design concepts help explain why SOLID is useful.

### 🖆 Cohesion

Cohesion measures how closely the responsibilities within a module are related.

High cohesion means a component has a focused purpose.

For example, a `PaymentService` that validates and coordinates payment operations has stronger cohesion than a class that also manages users, generates reports, and sends unrelated notifications.

### 🖆 Coupling

Coupling describes the degree of dependency between software components.

High coupling means changes in one component can significantly affect others.

Low coupling means components interact through controlled boundaries and are less dependent on implementation details.

A good design generally aims for:

* High cohesion within components.
* Low unnecessary coupling between components.
* Clear contracts between interacting components.

# 🗁 SOLID and Dependency Relationships

A component can depend on another component in different ways.

**Concrete dependency**

```javascript
class OrderService {
  constructor() {
    this.payment = new StripePayment();
  }

  checkout(order) {
    return this.payment.charge(order.total);
  }
}
```

The service directly creates a specific payment implementation. Replacing the provider requires changing the service.

**Abstraction-based dependency**

```javascript
class OrderService {
  constructor(paymentGateway) {
    this.paymentGateway = paymentGateway;
  }

  checkout(order) {
    return this.paymentGateway.charge(order.total);
  }
}

class StripePayment {
  charge(amount) {
    console.log(`Charging ${amount} through Stripe`);
  }
}

const paymentGateway = new StripePayment();
const orderService = new OrderService(paymentGateway);
```

The service receives its dependency from outside. This makes it easier to replace the payment implementation and test the service independently.

The second example demonstrates dependency injection and supports the Dependency Inversion Principle.

# 🗁 SOLID in JavaScript and TypeScript

SOLID can be applied in both JavaScript and TypeScript.

JavaScript supports these principles through:

* Classes and objects.
* Functions and closures.
* Modules.
* Composition.
* Dependency injection.
* Structural contracts.

TypeScript adds compile-time tools such as:

* Interfaces.
* Type aliases.
* Abstract classes.
* Generics.
* Access modifiers.
* Structural typing.

For example, a TypeScript payment abstraction can be defined as:

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}

class CardPayment implements PaymentGateway {
  async charge(amount: number): Promise<boolean> {
    console.log(`Processing card payment: ${amount}`);
    return true;
  }
}

class OrderService {
  constructor(
    private readonly paymentGateway: PaymentGateway
  ) {}

  async checkout(total: number): Promise<boolean> {
    return this.paymentGateway.charge(total);
  }
}

const paymentGateway = new CardPayment();
const orderService = new OrderService(paymentGateway);

await orderService.checkout(150);
```

The `OrderService` depends on the `PaymentGateway` contract rather than a particular payment provider.

# 🗁 Benefits of SOLID

| Benefit | Explanation |
|---|---|
| Maintainability | Focused components are easier to modify |
| Extensibility | New implementations can be introduced with less disruption |
| Testability | Dependencies can be replaced with test doubles |
| Reusability | Components can serve multiple application contexts |
| Readability | Responsibilities and dependencies are easier to understand |
| Flexibility | Implementations can be replaced behind stable contracts |
| Reliability | Clear behavioral contracts reduce unexpected interactions |

# 🗁 Limitations and Trade-offs

SOLID does not automatically make every software system better.

Applying the principles without considering the problem can introduce unnecessary complexity.

Common trade-offs include:

* Too many small classes can make navigation difficult.
* Excessive interfaces can obscure straightforward behavior.
* Unnecessary abstraction can increase maintenance costs.
* Overuse of inheritance can create fragile hierarchies.
* Premature extensibility can make simple systems harder to understand.
* Dependency injection can become cumbersome when used without a clear composition strategy.

A practical design should balance flexibility with simplicity.

# 🗁 Common Design Problems SOLID Helps Address

| Design problem | Relevant principle |
|---|---|
| One class handles unrelated responsibilities | SRP |
| Every new feature requires modifying existing logic | OCP |
| Subclasses violate expected parent behavior | LSP |
| Classes implement methods they never use | ISP |
| Business logic directly constructs infrastructure dependencies | DIP |

These problems can overlap. A single poorly designed class may violate several SOLID principles simultaneously.

# 🗁 Applying SOLID During Development

Use the following workflow when reviewing a component:

```mermaid
flowchart TD
    A["Review a Component"] --> B{"Does it have unrelated responsibilities?"}
    B -->|Yes| C["Separate Responsibilities"]
    B -->|No| D{"Does every new behavior require modifying stable code?"}
    C --> D
    D -->|Yes| E["Introduce Suitable Extension Points"]
    D -->|No| F{"Do implementations preserve expected contracts?"}
    E --> F
    F -->|No| G["Correct Behavioral Contracts"]
    F -->|Yes| H{"Are clients forced to depend on unused methods?"}
    G --> H
    H -->|Yes| I["Split Interfaces"]
    H -->|No| J{"Does Business Logic Depend on Concrete Infrastructure?"}
    I --> J
    J -->|Yes| K["Introduce Appropriate Abstractions"]
    J -->|No| L["Test and Review the Design"]
    K --> L
```

# 🗁 Practical Exercise

Create a simple notification system with these requirements:

* Send email notifications.
* Send SMS notifications.
* Send push notifications.
* Allow the notification provider to be replaced.
* Test notification behavior without contacting real services.

Complete the following tasks:

1. Identify the responsibilities of the notification service.
2. Define an abstraction for notification delivery.
3. Create separate implementations for email, SMS, and push notifications.
4. Ensure each implementation honors the expected contract.
5. Avoid forcing implementations to support unrelated operations.
6. Inject the notification dependency into the application service.
7. Write unit tests using a fake notification implementation.
8. Evaluate the design against all five SOLID principles.

# 🗁 Knowledge Check

1. What does each letter in SOLID represent?
2. What is the relationship between cohesion and SRP?
3. How does OCP support extensibility?
4. Why must a subtype preserve its parent's behavioral contract?
5. What is the main purpose of ISP?
6. How does DIP differ from dependency injection?
7. Why are abstractions useful in application architecture?
8. Can SOLID be applied without object-oriented classes?
9. What problems can excessive abstraction introduce?
10. Why should SOLID be applied according to actual requirements?

# 🗁 Key Takeaways

* SOLID is a collection of five object-oriented design principles.
* Each principle addresses a different aspect of software design.
* High cohesion and low unnecessary coupling are important design goals.
* Abstractions help separate business logic from implementation details.
* Dependency injection is a technique that supports dependency management.
* The five principles work together but should not be applied mechanically.
* Good software design balances maintainability, flexibility, and simplicity.
