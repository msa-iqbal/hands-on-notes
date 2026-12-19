# Design Patterns

Design patterns are reusable solutions to commonly occurring software design problems.

They describe proven ways to organize classes, objects, and their interactions without prescribing one exact implementation.

Design patterns help developers:

* Solve recurring architectural and design problems.
* Reduce unnecessary coupling between components.
* Improve code readability and maintainability.
* Communicate design decisions using shared terminology.
* Make systems easier to extend and test.
* Recognize common structures in unfamiliar codebases.

A design pattern is not a ready-made library or a piece of code that must be copied into every project. It is a reusable design idea that should be adapted to the problem.

# 🗁 Learning Objectives

By the end of this section, you should understand:

* What design patterns are and why they exist.
* The three major categories of design patterns.
* The difference between creational, structural, and behavioral patterns.
* How design patterns relate to object-oriented principles.
* When to use a pattern and when to avoid it.
* How common design patterns appear in real applications.

# 🗁 What Is a Design Pattern?

A design pattern describes a general solution to a recurring software design problem.

It typically identifies:

* **Problem:** The design situation that needs to be addressed.
* **Context:** The conditions under which the problem occurs.
* **Solution:** A reusable structure of collaborating objects or components.
* **Consequences:** The benefits, trade-offs, and limitations of the solution.

For example, consider an application that sends notifications through email, SMS, and push notifications.

If the application directly creates each notification implementation throughout its codebase, changing providers becomes difficult.

A design pattern can provide a common structure for creating and using notification implementations.

### 🖆 Pattern Versus Implementation

A pattern is an architectural idea, while an implementation is concrete code.

The same pattern can be implemented using different languages and programming paradigms.

For example, the Strategy pattern can be implemented using:

* Classes and interfaces.
* Functions and closures.
* Objects with interchangeable behavior.
* Dependency injection.

The underlying idea remains the same: encapsulate interchangeable behavior behind a common contract.

# 🗁 History of Design Patterns

The modern software design pattern movement was strongly influenced by the book *Design Patterns: Elements of Reusable Object-Oriented Software*, published in 1994.

Its authors are commonly known as the Gang of Four (GoF):

* Erich Gamma
* Richard Helm
* Ralph Johnson
* John Vlissides

The book documented 23 object-oriented design patterns and organized them into three categories.

These patterns became a widely recognized vocabulary for discussing object-oriented software architecture.

### 🖆 The Gang of Four Patterns

The original catalog contains:

* 5 creational patterns.
* 7 structural patterns.
* 11 behavioral patterns.

The patterns address different kinds of design problems, from object construction to collaboration between objects.

# 🗁 Categories of Design Patterns

Design patterns are commonly divided into three categories.

### 🖆 Creational Patterns

Creational patterns deal with object creation.

They help control how objects are instantiated and configured.

Common creational patterns include:

* Factory Method
* Abstract Factory
* Builder
* Prototype
* Singleton

Example problems:

* Creating different payment providers.
* Constructing complex configuration objects.
* Managing shared application instances.
* Creating related families of objects.

### 🖆 Structural Patterns

Structural patterns deal with the composition of classes and objects.

They help organize components into larger structures while managing relationships and dependencies.

Common structural patterns include:

* Adapter
* Bridge
* Composite
* Decorator
* Facade
* Flyweight
* Proxy

Example problems:

* Integrating an external API with an internal interface.
* Adding functionality without modifying an existing class.
* Simplifying access to a complicated subsystem.
* Controlling access to expensive resources.

### 🖆 Behavioral Patterns

Behavioral patterns deal with communication and responsibility between objects.

They help organize how objects collaborate and how behavior is selected or distributed.

Common behavioral patterns include:

* Chain of Responsibility
* Command
* Interpreter
* Iterator
* Mediator
* Memento
* Observer
* State
* Strategy
* Template Method
* Visitor

Example problems:

* Implementing event-driven communication.
* Selecting algorithms dynamically.
* Executing queued operations.
* Managing state transitions.
* Coordinating multiple objects.

# 🗁 Design Pattern Classification

```mermaid
flowchart TD
    A[Design Patterns] --> B[Creational]
    A --> C[Structural]
    A --> D[Behavioral]

    B --> B1[Factory Method]
    B --> B2[Abstract Factory]
    B --> B3[Builder]
    B --> B4[Prototype]
    B --> B5[Singleton]

    C --> C1[Adapter]
    C --> C2[Bridge]
    C --> C3[Composite]
    C --> C4[Decorator]
    C --> C5[Facade]
    C --> C6[Flyweight]
    C --> C7[Proxy]

    D --> D1[Chain of Responsibility]
    D --> D2[Command]
    D --> D3[Interpreter]
    D --> D4[Iterator]
    D --> D5[Mediator]
    D --> D6[Memento]
    D --> D7[Observer]
    D --> D8[State]
    D --> D9[Strategy]
    D --> D10[Template Method]
    D --> D11[Visitor]
```

# 🗁 Design Patterns and SOLID Principles

Design patterns and SOLID principles address related but different aspects of software design.

SOLID describes principles for organizing maintainable object-oriented code.

Design patterns describe reusable structures for solving recurring design problems.

They often complement each other.

| SOLID Principle | Related Design Pattern Examples |
|---|---|
| Single Responsibility | Command, Strategy |
| Open-Closed | Decorator, Strategy, Factory Method |
| Liskov Substitution | Strategy, Template Method |
| Interface Segregation | Adapter, Strategy |
| Dependency Inversion | Factory Method, Abstract Factory, Bridge |

These relationships are not strict rules. A pattern may support several principles, and the same principle can be applied without using a named pattern.

### 🖆 Example: Strategy and Open-Closed Principle

Suppose an application supports multiple discount algorithms.

Without a clear abstraction, the application may contain repeated conditional logic.

A Strategy implementation encapsulates each algorithm behind a common interface.

```typescript
interface DiscountStrategy {
  calculate(amount: number): number;
}

class RegularDiscount implements DiscountStrategy {
  calculate(amount: number): number {
    return amount * 0.05;
  }
}

class PremiumDiscount implements DiscountStrategy {
  calculate(amount: number): number {
    return amount * 0.15;
  }
}
```

The application can use either implementation without changing its main calculation workflow.

This supports the Open-Closed Principle by allowing new discount strategies to be added through extensions.

# 🗁 Why Use Design Patterns?

### 🖆 Reusability

Patterns provide reusable solutions to recurring design problems.

Developers do not need to rediscover every architectural approach independently.

### 🖆 Maintainability

Well-applied patterns can make responsibilities and relationships clearer.

For example, the Adapter pattern isolates integration-specific conversion logic from the application's business logic.

### 🖆 Extensibility

Patterns can make it easier to introduce new behavior.

The Strategy pattern allows an application to support new algorithms without changing the consumer.

### 🖆 Loose Coupling

Many patterns reduce direct dependencies between components.

The Observer pattern, for example, allows publishers to notify subscribers without knowing the concrete details of every subscriber.

### 🖆 Communication

Patterns provide a shared vocabulary for software teams.

Instead of describing every implementation detail, a developer can say:

"We use a Factory Method to create payment providers."

This communicates a recognizable design approach.

# 🗁 When Should You Use Design Patterns?

A design pattern is useful when it addresses an actual design problem.

Before applying one, consider:

* Is there a recurring problem?
* Does the pattern simplify the design?
* Does it reduce coupling or improve extensibility?
* Is the expected variation likely to occur?
* Can the team understand and maintain the resulting structure?
* Are the benefits greater than the additional abstraction?

For example, the Strategy pattern is useful when an application genuinely supports interchangeable algorithms.

It may be unnecessary when there is only one simple algorithm and no realistic expectation of variation.

### 🖆 Signs That a Pattern May Be Appropriate

* Multiple classes contain similar conditional behavior.
* Object construction has become complicated.
* A component is tightly coupled to an external provider.
* Several objects need to react to the same event.
* A subsystem exposes too many implementation details.
* New features repeatedly require changes to unrelated classes.

### 🖆 Signs of Overengineering

* Creating multiple interfaces for a simple operation without a clear benefit.
* Introducing a Factory that only creates one trivial object.
* Building an elaborate abstraction for a feature unlikely to change.
* Applying a pattern because it is popular rather than useful.
* Making a straightforward implementation harder to understand.

# 🗁 Design Patterns in Modern Application Development

Design patterns are not limited to traditional object-oriented applications.

They appear in many modern development environments.

### 🖆 Backend Development

Common examples include:

* Factory Method for service creation.
* Strategy for payment and pricing algorithms.
* Observer for event-driven workflows.
* Adapter for third-party integrations.
* Decorator for middleware and additional behavior.

### 🖆 Frontend Development

Common examples include:

* Observer-like patterns for reactive state updates.
* Strategy for interchangeable validation or rendering logic.
* Adapter for API response transformations.
* Facade for simplifying complex client-side operations.

### 🖆 Database Applications

Common examples include:

* Repository for separating persistence from business logic.
* Unit of Work for coordinating persistence operations.
* Data Mapper for translating between objects and database records.

Repository and Unit of Work are widely used architectural patterns, although they are not part of the original 23 GoF patterns.

### 🖆 Distributed Systems

Common examples include:

* Observer-like event subscription.
* Proxy for controlled access to remote services.
* Adapter for protocol integration.
* Command for representing executable operations.
* Strategy for selecting retry or routing policies.

# 🗁 Pattern Selection Guide

| Design Problem | Possible Pattern |
|---|---|
| Complex object construction | Builder |
| Creating objects through a common creation contract | Factory Method |
| Creating related families of objects | Abstract Factory |
| Ensuring one controlled shared instance | Singleton |
| Integrating incompatible interfaces | Adapter |
| Adding behavior dynamically | Decorator |
| Simplifying a complex subsystem | Facade |
| Controlling access to an object | Proxy |
| Selecting interchangeable algorithms | Strategy |
| Notifying multiple subscribers | Observer |
| Encapsulating an operation as an object | Command |
| Defining an algorithm's fixed structure with customizable steps | Template Method |

This table is a starting point, not a substitute for understanding the actual problem and the pattern's trade-offs.

# 🗁 How to Learn Design Patterns

A practical learning sequence is:

1. Understand the problem before learning the pattern.
2. Study a simple implementation.
3. Identify the participating classes and their responsibilities.
4. Understand how those components collaborate.
5. Examine the benefits and trade-offs.
6. Implement the pattern in a small project.
7. Compare the pattern with a simpler alternative.
8. Practice recognizing the pattern in existing codebases.

### 🖆 Recommended Practice Projects

* Build a payment system with multiple providers.
* Create a notification service with email and SMS channels.
* Implement a configurable application logger.
* Build a file storage abstraction.
* Create a shopping cart with interchangeable discount algorithms.
* Implement an event subscription system.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a software design pattern?
2. What are the three major categories of design patterns?
3. Which category focuses on object creation?
4. Which category focuses on object composition?
5. Which category focuses on communication and collaboration?
6. What is the Gang of Four?
7. How are design patterns related to SOLID principles?
8. Why should developers avoid applying patterns unnecessarily?
9. Which pattern is suitable for interchangeable algorithms?
10. Which pattern can help integrate incompatible interfaces?

### 🖆 Suggested Answers

1. A reusable design solution to a recurring software design problem.
2. Creational, structural, and behavioral.
3. Creational patterns.
4. Structural patterns.
5. Behavioral patterns.
6. The four authors of the influential 1994 design patterns book.
7. Patterns provide reusable structures that can help implement sound design principles.
8. Unnecessary patterns introduce complexity and additional maintenance.
9. Strategy.
10. Adapter.

# 🗁 Key Takeaways

* Design patterns provide reusable approaches to recurring software design problems.
* The Gang of Four catalog introduced 23 widely recognized object-oriented patterns.
* Creational patterns organize object creation.
* Structural patterns organize relationships and composition.
* Behavioral patterns organize communication and responsibilities.
* Design patterns complement SOLID principles.
* Patterns can improve maintainability, extensibility, and communication.
* A pattern should be selected based on the problem, not popularity.
* Simpler solutions are preferable when they meet the requirements effectively.
