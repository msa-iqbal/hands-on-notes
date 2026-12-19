# Design Patterns Overview

Design patterns provide reusable approaches to common software design problems. Understanding their structure, participants, collaboration, and trade-offs is essential before implementing individual patterns.

This document explores the major concepts behind design patterns, including their classification, components, relationships, implementation approaches, and practical selection criteria.

The focus is not simply memorizing pattern names. It is learning how to recognize design problems and choose an appropriate solution.

# 🗁 Anatomy of a Design Pattern

A design pattern generally describes several elements.

### 🖆 Pattern Name

A short, recognizable name that identifies the solution.

Examples:

* Factory Method
* Adapter
* Strategy
* Observer
* Decorator

Pattern names make technical communication more precise.

### 🖆 Intent

The intent explains what the pattern accomplishes.

For example:

* Strategy: encapsulates interchangeable algorithms.
* Adapter: allows incompatible interfaces to work together.
* Observer: notifies dependent objects when an observed subject changes.

### 🖆 Problem

The problem describes the design situation that makes the pattern useful.

For example, an application may need to support several payment providers without coupling its order-processing logic to individual provider APIs.

### 🖆 Structure

The structure identifies the classes, interfaces, objects, and relationships involved in the solution.

A structure is commonly represented using UML class diagrams or other architectural diagrams.

### 🖆 Participants

Participants are the components that collaborate to implement the pattern.

For example, the Strategy pattern typically contains:

* Strategy interface.
* Concrete strategies.
* Context.

### 🖆 Collaboration

Collaboration explains how the participants communicate and perform their responsibilities.

### 🖆 Consequences

Consequences describe the advantages, limitations, and trade-offs introduced by the pattern.

A pattern may improve extensibility while adding interfaces, objects, or indirection.

# 🗁 Design Pattern Classification

The Gang of Four catalog contains 23 patterns divided into three categories.

### 🖆 Creational Patterns

Creational patterns abstract or organize object creation.

| Pattern | Primary Purpose |
|---|---|
| Factory Method | Defines a creation contract while allowing subclasses to select concrete products. |
| Abstract Factory | Creates families of related objects. |
| Builder | Constructs complex objects step by step. |
| Prototype | Creates objects by cloning existing instances. |
| Singleton | Controls access to a single shared instance. |

These patterns are useful when object construction becomes complicated, varies by configuration, or needs to be separated from business logic.

### 🖆 Structural Patterns

Structural patterns organize relationships between classes and objects.

| Pattern | Primary Purpose |
|---|---|
| Adapter | Converts one interface into another expected interface. |
| Bridge | Separates an abstraction from its implementation. |
| Composite | Represents individual objects and groups through a common interface. |
| Decorator | Adds responsibilities dynamically through composition. |
| Facade | Provides a simplified interface to a complex subsystem. |
| Flyweight | Shares common state to reduce object memory usage. |
| Proxy | Controls access to another object. |

These patterns are useful when integrating components, simplifying complex systems, or organizing flexible object structures.

### 🖆 Behavioral Patterns

Behavioral patterns organize communication, algorithms, and responsibility between objects.

| Pattern | Primary Purpose |
|---|---|
| Chain of Responsibility | Passes a request through a sequence of handlers. |
| Command | Encapsulates an operation as an object. |
| Interpreter | Represents and evaluates a language or grammar. |
| Iterator | Provides sequential access to a collection. |
| Mediator | Centralizes communication between collaborating objects. |
| Memento | Captures and restores an object's previous state. |
| Observer | Notifies subscribers when an observed subject changes. |
| State | Changes behavior according to an object's state. |
| Strategy | Encapsulates interchangeable algorithms. |
| Template Method | Defines an algorithm structure while allowing specific steps to vary. |
| Visitor | Adds operations to an object structure without changing the participating element classes. |

These patterns are useful when application behavior changes, objects communicate in complex ways, or operations need to be represented independently.

# 🗁 Pattern Structure and Relationships

A design pattern is not merely a collection of classes. It describes how responsibilities are distributed and how components collaborate.

### 🖆 Example: Strategy Pattern Structure

Suppose an application calculates shipping costs using different algorithms.

```mermaid
classDiagram
    class ShippingStrategy {
        <<interface>>
        +calculate(weight) number
    }

    class StandardShipping {
        +calculate(weight) number
    }

    class ExpressShipping {
        +calculate(weight) number
    }

    class InternationalShipping {
        +calculate(weight) number
    }

    class ShippingCalculator {
        -strategy ShippingStrategy
        +setStrategy(strategy)
        +calculate(weight) number
    }

    ShippingStrategy <|.. StandardShipping
    ShippingStrategy <|.. ExpressShipping
    ShippingStrategy <|.. InternationalShipping
    ShippingCalculator --> ShippingStrategy
```

The `ShippingCalculator` depends on the strategy abstraction rather than a specific shipping algorithm.

Each concrete strategy implements the same contract.

### 🖆 Example Implementation

```typescript
interface ShippingStrategy {
  calculate(weight: number): number;
}

class StandardShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 5;
  }
}

class ExpressShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 12;
  }
}

class ShippingCalculator {
  constructor(
    private strategy: ShippingStrategy
  ) {}

  setStrategy(strategy: ShippingStrategy): void {
    this.strategy = strategy;
  }

  calculate(weight: number): number {
    return this.strategy.calculate(weight);
  }
}
```

Usage:

```typescript
const calculator = new ShippingCalculator(
  new StandardShipping()
);

console.log(calculator.calculate(10));

calculator.setStrategy(new ExpressShipping());

console.log(calculator.calculate(10));
```

The same calculator supports different algorithms without embedding shipping-specific conditional logic.

# 🗁 Class-Based and Object-Based Patterns

Patterns can organize relationships at different levels.

### 🖆 Class-Based Patterns

Class-based patterns primarily describe relationships established through inheritance.

They commonly rely on:

* Inheritance.
* Method overriding.
* Abstract classes.
* Subclass specialization.

For example, Factory Method can allow subclasses to determine which concrete product is created.

### 🖆 Object-Based Patterns

Object-based patterns primarily describe relationships established through object composition and delegation.

They commonly rely on:

* Composition.
* Interfaces.
* Object references.
* Runtime dependency selection.
* Delegation.

Strategy and Decorator are common examples.

### 🖆 Composition Versus Inheritance

Inheritance creates an "is-a" relationship.

Composition creates a "has-a" relationship.

Consider a notification system.

An email notification is a type of notification, so implementing a shared notification contract may be appropriate.

However, adding logging, metrics, and retry behavior through multiple inheritance layers can become difficult.

Composition allows these capabilities to be combined more flexibly.

```mermaid
flowchart TD
    A[Notification Service] --> B[Logging Decorator]
    B --> C[Retry Decorator]
    C --> D[Email Notification]
```

Composition is often preferable when behavior needs to be combined dynamically.

Inheritance remains useful when there is a genuine subtype relationship and the behavioral contract can be preserved.

# 🗁 Design Patterns and Abstraction

Abstraction is a major concept behind many design patterns.

It separates what a component does from how it performs the operation.

### 🖆 Interface Abstraction

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}
```

The application can depend on this contract without knowing the payment provider.

```typescript
class StripeGateway implements PaymentGateway {
  async charge(amount: number): Promise<boolean> {
    // Stripe integration.
    return true;
  }
}

class PayPalGateway implements PaymentGateway {
  async charge(amount: number): Promise<boolean> {
    // PayPal integration.
    return true;
  }
}
```

The interface defines the expected capability, while each implementation supplies its own behavior.

### 🖆 Abstraction Benefits

* Reduces direct dependencies.
* Supports interchangeable implementations.
* Improves testability.
* Separates business logic from infrastructure.
* Makes future extensions easier.

However, unnecessary abstraction can make simple code harder to understand. Introduce it when it establishes a meaningful boundary.

# 🗁 Design Patterns and Object Collaboration

Patterns differ in how objects communicate.

### 🖆 Direct Collaboration

One object directly invokes another object's methods.

```typescript
class OrderService {
  constructor(
    private readonly payment: PaymentService
  ) {}

  async checkout(amount: number): Promise<void> {
    await this.payment.charge(amount);
  }
}
```

This is straightforward but creates a direct dependency on the payment service's interface.

### 🖆 Collaboration Through Abstraction

```typescript
interface PaymentProcessor {
  charge(amount: number): Promise<void>;
}

class OrderService {
  constructor(
    private readonly payment: PaymentProcessor
  ) {}

  async checkout(amount: number): Promise<void> {
    await this.payment.charge(amount);
  }
}
```

The order service now depends on a contract that different implementations can satisfy.

### 🖆 Event-Based Collaboration

In event-driven systems, a publisher can announce that an event occurred while multiple subscribers react independently.

```mermaid
flowchart TD
    A[Order Service] --> B[Order Created Event]
    B --> C[Inventory Subscriber]
    B --> D[Email Subscriber]
    B --> E[Analytics Subscriber]
```

This style is related to the Observer pattern.

In distributed applications, the implementation may use a message broker, event bus, or persistent event log rather than direct in-memory subscriptions.

# 🗁 Design Patterns and Software Architecture

Design patterns generally operate at a smaller scope than architectural patterns.

However, many small-scale patterns contribute to larger architectural structures.

| Scope | Example | Purpose |
|---|---|---|
| Object design | Strategy | Select interchangeable algorithms. |
| Component design | Adapter | Isolate interface incompatibilities. |
| Application architecture | Repository | Separate persistence from business logic. |
| System architecture | Event-driven architecture | Coordinate distributed components through events. |

The term *design pattern* is sometimes used broadly in software engineering, but the original Gang of Four patterns specifically describe object-oriented design solutions.

# 🗁 Choosing the Right Design Pattern

Selecting a pattern should begin with understanding the problem.

### 🖆 Step 1: Identify the Design Problem

Describe the problem without mentioning a pattern.

For example:

"Payment processing contains provider-specific conditional logic, and adding a provider requires changing the order service."

### 🖆 Step 2: Identify the Variation

Determine what changes and what should remain stable.

In this example:

* Payment algorithms and providers vary.
* The order-processing workflow should remain stable.

### 🖆 Step 3: Identify the Required Collaboration

Determine which components need to communicate and what contracts they require.

### 🖆 Step 4: Compare Candidate Patterns

Potential solutions include:

* Strategy for interchangeable payment behavior.
* Factory Method for creating provider-specific implementations.
* Adapter for converting incompatible provider APIs into an internal contract.

These patterns can be combined, but each should solve a distinct problem.

### 🖆 Step 5: Evaluate Trade-Offs

Consider:

* Number of additional classes and interfaces.
* Complexity of object construction.
* Runtime flexibility.
* Testability.
* Performance implications.
* Long-term maintenance cost.

### 🖆 Step 6: Implement the Simplest Suitable Solution

A pattern is useful only when it makes the design better than the alternatives.

# 🗁 Common Design Pattern Mistakes

### 🖆 Pattern Overuse

Using patterns everywhere creates unnecessary abstractions and makes simple code harder to maintain.

### 🖆 Pattern Misidentification

Two implementations may look similar but solve different problems.

For example, Factory Method and Abstract Factory both create objects, but Abstract Factory focuses on creating families of related products.

### 🖆 Ignoring Pattern Consequences

Every pattern introduces trade-offs.

A Decorator can provide flexible behavior composition but may produce deeply nested object structures.

### 🖆 Applying Patterns Without Understanding Them

Copying an implementation without understanding its responsibilities and collaboration often produces fragile code.

### 🖆 Treating Patterns as Mandatory Rules

Patterns are optional design tools, not mandatory architectural requirements.

A simple conditional or direct object construction may be the best solution.

# 🗁 Practical Exercises

### 🖆 Exercise: Classify Design Problems

Identify a suitable pattern category for each problem.

* An application needs different object creation strategies.
* An external service exposes an incompatible API.
* Several components need to react to an event.
* An object needs additional behavior without modifying its original implementation.
* A complex subsystem needs a simplified entry point.

### 🖆 Exercise: Design a Shipping System

Design a shipping application supporting:

* Standard delivery.
* Express delivery.
* International delivery.

Requirements:

* Define a common shipping contract.
* Implement three interchangeable algorithms.
* Allow runtime strategy selection.
* Test each implementation independently.

### 🖆 Exercise: Evaluate a Pattern

Choose one pattern from the Gang of Four catalog and document:

* Its intent.
* The problem it solves.
* Its participants.
* Its collaboration structure.
* Its advantages.
* Its limitations.
* A real-world application.

# 🗁 Knowledge Check

### 🖆 Questions

1. What elements commonly describe a design pattern?
2. How do creational, structural, and behavioral patterns differ?
3. What is the difference between class-based and object-based patterns?
4. Why is composition often preferred for combining optional behavior?
5. What role does abstraction play in design patterns?
6. How does the Strategy pattern support interchangeable algorithms?
7. How do object-level patterns relate to larger software architecture?
8. Why should developers evaluate pattern trade-offs?
9. When might a simple implementation be better than a design pattern?
10. Can multiple patterns be combined in one application?

### 🖆 Suggested Answers

1. Name, intent, problem, structure, participants, collaboration, and consequences.
2. They focus on object creation, object composition, and object collaboration respectively.
3. Class-based patterns emphasize inheritance, while object-based patterns emphasize composition and delegation.
4. Composition allows behavior to be combined without creating complex inheritance hierarchies.
5. Abstraction separates a component's contract from its concrete implementation.
6. It encapsulates algorithms behind a common contract and allows the application to select an implementation.
7. Object-level patterns can support component and system architecture, but they operate at different design scopes.
8. Patterns introduce complexity and should provide benefits that justify their cost.
9. When the problem is simple and additional abstractions provide no meaningful benefit.
10. Yes. Patterns can complement one another when each addresses a distinct design concern.

# 🗁 Key Takeaways

* Design patterns describe reusable solutions to recurring design problems.
* A pattern includes intent, problem context, structure, participants, collaboration, and consequences.
* The Gang of Four catalog contains 23 patterns.
* Creational patterns organize object construction.
* Structural patterns organize object composition and relationships.
* Behavioral patterns organize communication and responsibilities.
* Composition and abstraction are important foundations of many patterns.
* Design patterns operate at different scopes and can support larger architectural designs.
* Pattern selection should begin with the problem, not the pattern name.
* The best design is the simplest one that satisfies the application's requirements.
