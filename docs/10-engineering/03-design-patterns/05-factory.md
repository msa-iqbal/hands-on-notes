# Factory Pattern

The Factory pattern is a creational design pattern that provides a structured way to create objects without requiring the client to depend directly on their concrete classes.

Instead of constructing objects throughout an application using `new`, object creation is delegated to a dedicated factory.

Factories centralize creation logic, hide implementation details, and make applications easier to extend and maintain.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of the Factory pattern.
* Identify problems caused by direct object construction.
* Implement Simple Factory and Factory Method approaches.
* Understand how factories support polymorphism.
* Apply factory abstractions in TypeScript.
* Compare Factory with Abstract Factory, Builder, and Dependency Injection.
* Recognize when a factory is useful and when it introduces unnecessary complexity.

# 🗁 Understanding the Factory Pattern

### 🖆 What Is a Factory?

A factory is an object or function responsible for creating other objects.

The client requests an object from the factory without needing to know all the details of its construction.

For example, an application may support multiple notification channels:

* Email notification.
* SMS notification.
* Push notification.

Instead of constructing each notification implementation directly, the application can request an appropriate notification object from a factory.

### 🖆 Without a Factory

```typescript
interface Notification {
  send(message: string): void;
}

class EmailNotification implements Notification {
  send(message: string): void {
    console.log(`Email: ${message}`);
  }
}

class SMSNotification implements Notification {
  send(message: string): void {
    console.log(`SMS: ${message}`);
  }
}

class NotificationService {
  sendNotification(
    type: string,
    message: string
  ): void {
    let notification: Notification;

    if (type === "email") {
      notification = new EmailNotification();
    } else if (type === "sms") {
      notification = new SMSNotification();
    } else {
      throw new Error("Unsupported notification");
    }

    notification.send(message);
  }
}
```

The service is responsible for both selecting and constructing notification implementations.

As the number of notification types increases, the construction logic becomes more complicated.

### 🖆 With a Factory

```mermaid
flowchart TD
    A[Client] --> B[Notification Factory]
    B --> C{Notification Type}
    C --> D[Email Notification]
    C --> E[SMS Notification]
    D --> F[Notification Interface]
    E --> F
    F --> G[Client Uses Result]
```

The factory handles construction, while the application service focuses on its primary responsibility.

# 🗁 Factory Participants

| Participant | Responsibility |
|---|---|
| Product Interface | Defines the common product contract |
| Concrete Product | Implements a specific product |
| Factory | Encapsulates object creation |
| Client | Requests and uses the created object |

### 🖆 Product Interface

Defines the operations supported by all products.

```typescript
interface Notification {
  send(message: string): void;
}
```

### 🖆 Concrete Products

Implement the common product interface.

```typescript
class EmailNotification implements Notification {
  send(message: string): void {
    console.log(`Email notification: ${message}`);
  }
}

class SMSNotification implements Notification {
  send(message: string): void {
    console.log(`SMS notification: ${message}`);
  }
}

class PushNotification implements Notification {
  send(message: string): void {
    console.log(`Push notification: ${message}`);
  }
}
```

### 🖆 Factory

Creates the appropriate product.

```typescript
type NotificationType =
  | "email"
  | "sms"
  | "push";

class NotificationFactory {
  static create(
    type: NotificationType
  ): Notification {
    switch (type) {
      case "email":
        return new EmailNotification();

      case "sms":
        return new SMSNotification();

      case "push":
        return new PushNotification();
    }
  }
}
```

### 🖆 Client

Uses the factory without depending on concrete implementations.

```typescript
class NotificationService {
  send(
    type: NotificationType,
    message: string
  ): void {
    const notification =
      NotificationFactory.create(type);

    notification.send(message);
  }
}

const service = new NotificationService();

service.send("email", "Welcome!");
service.send("sms", "Your OTP is 123456");
service.send("push", "New message received");
```

The client depends on the `Notification` abstraction rather than constructing each concrete implementation.

# 🗁 Simple Factory

### 🖆 Definition

Simple Factory is a commonly used object-creation technique in which a single factory method selects and creates an appropriate concrete object.

It is not one of the original GoF design patterns, but it is frequently discussed alongside Factory Method and Abstract Factory.

### 🖆 Structure

```mermaid
classDiagram
    class Client
    class SimpleFactory {
        +create(type) Product
    }
    class Product {
        <<interface>>
        +execute()
    }
    class ProductA {
        +execute()
    }
    class ProductB {
        +execute()
    }

    Client --> SimpleFactory
    SimpleFactory --> Product
    Product <|.. ProductA
    Product <|.. ProductB
```

### 🖆 Implementation

```typescript
interface PaymentProcessor {
  process(amount: number): void;
}

class CardPayment implements PaymentProcessor {
  process(amount: number): void {
    console.log(`Card payment: ${amount}`);
  }
}

class BankPayment implements PaymentProcessor {
  process(amount: number): void {
    console.log(`Bank payment: ${amount}`);
  }
}

class PaymentFactory {
  static create(
    type: "card" | "bank"
  ): PaymentProcessor {
    switch (type) {
      case "card":
        return new CardPayment();

      case "bank":
        return new BankPayment();
    }
  }
}

const processor = PaymentFactory.create("card");

processor.process(500);
```

### 🖆 Advantages

* Centralizes object construction.
* Keeps construction details away from clients.
* Makes product selection straightforward.
* Provides a simple introduction to factory-based design.

### 🖆 Disadvantages

* Adding new product types requires changing the factory.
* Large selection statements can become difficult to maintain.
* The factory can become a responsibility-heavy class.

### 🖆 When to Use

Use Simple Factory when:

* Object creation is relatively straightforward.
* A small number of related implementations exist.
* Construction logic should be centralized.
* There is no need for independently extensible factory subclasses.

# 🗁 Factory Method Pattern

### 🖆 Definition

Factory Method is a creational design pattern that defines an interface for creating an object while allowing subclasses to decide which concrete class to instantiate.

The superclass delegates object creation to a factory method.

Unlike Simple Factory, Factory Method uses inheritance and polymorphism to vary object creation.

### 🖆 Problem

Suppose an application supports multiple document exporters:

* PDF exporter.
* CSV exporter.
* JSON exporter.

A base reporting workflow needs an exporter, but it should not depend on a particular concrete exporter.

If the base class directly constructs exporters, adding new formats may require modifying the base class.

### 🖆 Solution

Define a factory method in an abstract creator and let concrete creators override it.

```mermaid
classDiagram
    class Exporter {
        <<interface>>
        +export(data)
    }

    class PdfExporter {
        +export(data)
    }

    class CsvExporter {
        +export(data)
    }

    class ExporterCreator {
        <<abstract>>
        +createExporter()* Exporter
        +generateReport(data)
    }

    class PdfExporterCreator {
        +createExporter() Exporter
    }

    class CsvExporterCreator {
        +createExporter() Exporter
    }

    Exporter <|.. PdfExporter
    Exporter <|.. CsvExporter
    ExporterCreator <|-- PdfExporterCreator
    ExporterCreator <|-- CsvExporterCreator
    ExporterCreator ..> Exporter
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Product | Defines the product interface |
| Concrete Product | Implements the product |
| Creator | Declares the factory method |
| Concrete Creator | Overrides the factory method |
| Client | Uses the creator abstraction |

### 🖆 TypeScript Implementation

**Product Interface**

```typescript
interface DocumentExporter {
  export(data: string): string;
}
```

**Concrete Products**

```typescript
class PDFExporter implements DocumentExporter {
  export(data: string): string {
    return `PDF document: ${data}`;
  }
}

class CSVExporter implements DocumentExporter {
  export(data: string): string {
    return `CSV document: ${data}`;
  }
}

class JSONExporter implements DocumentExporter {
  export(data: string): string {
    return JSON.stringify({ content: data });
  }
}
```

**Abstract Creator**

```typescript
abstract class ExporterCreator {
  protected abstract createExporter():
    DocumentExporter;

  generateReport(data: string): string {
    const exporter = this.createExporter();

    return exporter.export(data);
  }
}
```

**Concrete Creators**

```typescript
class PDFExporterCreator extends ExporterCreator {
  protected createExporter(): DocumentExporter {
    return new PDFExporter();
  }
}

class CSVExporterCreator extends ExporterCreator {
  protected createExporter(): DocumentExporter {
    return new CSVExporter();
  }
}

class JSONExporterCreator extends ExporterCreator {
  protected createExporter(): DocumentExporter {
    return new JSONExporter();
  }
}
```

**Client**

```typescript
function generateDocument(
  creator: ExporterCreator,
  data: string
): void {
  console.log(creator.generateReport(data));
}

generateDocument(
  new PDFExporterCreator(),
  "Monthly Sales"
);

generateDocument(
  new CSVExporterCreator(),
  "Monthly Sales"
);

generateDocument(
  new JSONExporterCreator(),
  "Monthly Sales"
);
```

### 🖆 Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant CR as Concrete Creator
    participant P as Concrete Product

    C->>CR: generateReport(data)
    CR->>CR: createExporter()
    CR->>P: Construct product
    P-->>CR: Product instance
    CR->>P: export(data)
    P-->>CR: Export result
    CR-->>C: Return result
```

### 🖆 Advantages

* Separates product creation from product usage.
* Supports polymorphic object creation.
* Allows new concrete creators to be added.
* Reduces direct dependencies on concrete products.
* Supports extensible frameworks and libraries.

### 🖆 Disadvantages

* Introduces additional creator subclasses.
* Can increase the number of classes.
* May be excessive for simple object construction.
* Inheritance-based extension may become cumbersome.

### 🖆 When to Use

Use Factory Method when:

* A base workflow needs to create objects but should not choose their concrete types.
* Subclasses should control product creation.
* A framework should allow applications to customize object creation.
* New product implementations should be introduced through polymorphism.

# 🗁 Factory Method Versus Simple Factory

These techniques are related but have different structures.

| Simple Factory | Factory Method |
|---|---|
| Usually uses one factory class or function | Uses a creator hierarchy |
| Selects products through a condition or registry | Delegates creation to subclasses |
| Often relies on composition | Relies on inheritance and polymorphism |
| Easier for small creation problems | Better suited to extensible creation workflows |
| Adding products may require modifying the factory | Adding products can involve adding new creators |

### 🖆 Choosing Between Them

Choose Simple Factory when object selection is straightforward.

Choose Factory Method when different application extensions or subclasses must control which products are created.

# 🗁 Factory with Registry

### 🖆 Definition

A factory registry stores product constructors or creation functions under identifiable keys.

Instead of maintaining a large `switch` statement, the factory looks up a registered creator.

This is a practical extension technique rather than a separate GoF pattern.

### 🖆 Implementation

```typescript
interface Logger {
  log(message: string): void;
}

class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(message);
  }
}

class FileLogger implements Logger {
  log(message: string): void {
    console.log(`Writing to file: ${message}`);
  }
}

type LoggerFactory = () => Logger;

class LoggerRegistry {
  private static factories =
    new Map<string, LoggerFactory>();

  static register(
    name: string,
    factory: LoggerFactory
  ): void {
    if (this.factories.has(name)) {
      throw new Error(
        `Logger already registered: ${name}`
      );
    }

    this.factories.set(name, factory);
  }

  static create(name: string): Logger {
    const factory = this.factories.get(name);

    if (!factory) {
      throw new Error(
        `Unknown logger: ${name}`
      );
    }

    return factory();
  }
}

LoggerRegistry.register(
  "console",
  () => new ConsoleLogger()
);

LoggerRegistry.register(
  "file",
  () => new FileLogger()
);

const logger = LoggerRegistry.create("console");

logger.log("Application started");
```

### 🖆 Registry Flow

```mermaid
flowchart TD
    A[Application Startup] --> B[Register Factories]
    B --> C[Logger Registry]
    D[Client Request] --> E[Lookup Factory]
    E --> C
    C --> F[Create Product]
    F --> G[Return Product]
```

### 🖆 Registry Best Practices

* Use explicit registration.
* Avoid duplicate registrations.
* Validate factory keys.
* Define clear lifecycle ownership.
* Avoid uncontrolled global mutable registries.
* Keep dependency configuration visible.
* Consider lazy initialization where appropriate.

### 🖆 When to Use

Use a registry when applications need to register implementations dynamically or support extensible plugin-like product creation.

# 🗁 Asynchronous Factories

### 🖆 Definition

Some objects require asynchronous initialization.

Examples include:

* Loading configuration.
* Establishing database connections.
* Reading certificates.
* Initializing external SDK clients.
* Retrieving credentials from a secure service.

An asynchronous factory returns a `Promise` containing the constructed object.

### 🖆 TypeScript Implementation

```typescript
interface DatabaseConnection {
  query(sql: string): Promise<unknown>;
}

class PostgreSQLConnection
  implements DatabaseConnection {

  private constructor(
    private readonly connectionString: string
  ) {}

  static async create(
    connectionString: string
  ): Promise<PostgreSQLConnection> {
    const connection =
      new PostgreSQLConnection(connectionString);

    await connection.initialize();

    return connection;
  }

  private async initialize(): Promise<void> {
    console.log("Connecting to PostgreSQL...");
  }

  async query(sql: string): Promise<unknown> {
    console.log("Executing:", sql);

    return [];
  }
}

async function main(): Promise<void> {
  const database =
    await PostgreSQLConnection.create(
      "postgresql://localhost/application"
    );

  await database.query("SELECT * FROM users");
}

void main();
```

This example demonstrates the asynchronous factory structure. A production connection implementation should use the database driver's actual connection and cleanup APIs.

### 🖆 Important Considerations

* Handle initialization failures.
* Avoid exposing partially initialized objects.
* Define connection ownership.
* Support cleanup and disposal.
* Avoid unnecessary repeated initialization.
* Consider caching when appropriate.

# 🗁 Factories and Dependency Injection

### 🖆 Definition

Dependency Injection (DI) is a technique in which an object receives its dependencies from an external source rather than constructing them internally.

A factory can be used by a dependency injection container to create and configure objects.

### 🖆 Factory Versus Dependency Injection

| Factory | Dependency Injection |
|---|---|
| Focuses on object creation | Focuses on supplying dependencies |
| Client may request an object from a factory | Client receives dependencies from an external mechanism |
| Can choose implementations | Can configure and manage object graphs |
| May construct dependencies internally | Commonly delegates construction to a container or composition root |

### 🖆 Example

```typescript
interface PaymentGateway {
  charge(amount: number): void;
}

class StripeGateway implements PaymentGateway {
  charge(amount: number): void {
    console.log(`Stripe charge: ${amount}`);
  }
}

class CheckoutService {
  constructor(
    private readonly gateway: PaymentGateway
  ) {}

  checkout(amount: number): void {
    this.gateway.charge(amount);
  }
}

const gateway = new StripeGateway();

const checkout = new CheckoutService(gateway);

checkout.checkout(1000);
```

The `CheckoutService` does not construct its payment gateway. Its dependency is injected by the composition root.

A factory could be responsible for creating the `StripeGateway`, but the two concepts solve different problems.

# 🗁 Factory Versus Abstract Factory

### 🖆 Abstract Factory Overview

Abstract Factory is another GoF creational pattern.

It provides an interface for creating families of related objects without specifying their concrete classes.

For example, a user interface may support multiple themes:

* Light theme.
* Dark theme.

Each theme creates a consistent family of related components:

* Button.
* Input.
* Dialog.

### 🖆 Comparison

| Factory Method | Abstract Factory |
|---|---|
| Creates a product through an overridable method | Creates families of related products |
| Usually focuses on one product hierarchy | Coordinates multiple product hierarchies |
| Uses creator inheritance | Uses an abstract factory interface |
| Suitable for varying one product creation decision | Suitable for maintaining product-family consistency |

### 🖆 Abstract Factory Example

```typescript
interface Button {
  render(): void;
}

interface Input {
  render(): void;
}

class LightButton implements Button {
  render(): void {
    console.log("Light button");
  }
}

class LightInput implements Input {
  render(): void {
    console.log("Light input");
  }
}

class DarkButton implements Button {
  render(): void {
    console.log("Dark button");
  }
}

class DarkInput implements Input {
  render(): void {
    console.log("Dark input");
  }
}

interface UIThemeFactory {
  createButton(): Button;
  createInput(): Input;
}

class LightThemeFactory
  implements UIThemeFactory {

  createButton(): Button {
    return new LightButton();
  }

  createInput(): Input {
    return new LightInput();
  }
}

class DarkThemeFactory
  implements UIThemeFactory {

  createButton(): Button {
    return new DarkButton();
  }

  createInput(): Input {
    return new DarkInput();
  }
}

function renderApplication(
  factory: UIThemeFactory
): void {
  const button = factory.createButton();
  const input = factory.createInput();

  button.render();
  input.render();
}

renderApplication(new LightThemeFactory());
renderApplication(new DarkThemeFactory());
```

### 🖆 Abstract Factory Structure

```mermaid
classDiagram
    class UIThemeFactory {
        <<interface>>
        +createButton() Button
        +createInput() Input
    }

    class LightThemeFactory {
        +createButton() Button
        +createInput() Input
    }

    class DarkThemeFactory {
        +createButton() Button
        +createInput() Input
    }

    class Button {
        <<interface>>
    }

    class Input {
        <<interface>>
    }

    UIThemeFactory <|.. LightThemeFactory
    UIThemeFactory <|.. DarkThemeFactory
    UIThemeFactory ..> Button
    UIThemeFactory ..> Input
```

# 🗁 Real-World Factory Applications

### 🖆 Notification Systems

A notification service may create different notification implementations based on configuration or business requirements.

### 🖆 Database Drivers

An application may create database clients for PostgreSQL, MySQL, or MongoDB.

### 🖆 Payment Processing

A factory may create payment adapters for different payment providers.

### 🖆 File Processing

A factory may create parsers for CSV, JSON, XML, or other file formats.

### 🖆 Logging Systems

A factory may construct console, file, or remote logging implementations.

### 🖆 Cloud Storage

A factory may create storage adapters for local filesystems or cloud providers.

### 🖆 Plugin Architecture

A registry-based factory may create plugin implementations using registered identifiers.

# 🗁 Factory Pattern Best Practices

### 🖆 Depend on Interfaces

Return an abstraction when multiple implementations share a common contract.

```typescript
function createLogger(): Logger {
  return new ConsoleLogger();
}
```

Avoid exposing concrete implementation details unless the client genuinely needs them.

### 🖆 Keep Creation Logic Focused

Factories should construct and configure objects.

Avoid putting unrelated business workflows into factory classes.

### 🖆 Validate Input

Reject unsupported factory keys and invalid configuration early.

### 🖆 Avoid Giant Factories

A single factory containing dozens of unrelated product types may indicate that responsibilities should be separated.

### 🖆 Avoid Unnecessary Factories

Direct construction is often perfectly reasonable:

```typescript
const user = new User("Alice");
```

If construction is simple, stable, and does not need to be abstracted, adding a factory may create unnecessary indirection.

### 🖆 Consider Object Lifecycle

Decide whether the factory creates:

* A new object every time.
* A shared instance.
* A cached instance.
* A pooled object.
* An asynchronously initialized object.

These decisions affect memory usage, concurrency, and resource management.

### 🖆 Keep Configuration Explicit

Factories should receive required configuration through constructor arguments or well-defined configuration objects.

Avoid hidden dependencies on global environment state.

# 🗁 Practical Exercises

### 🖆 Exercise: Notification Factory

Build a notification factory.

Requirements:

* Define a notification interface.
* Implement email, SMS, and push notifications.
* Create a factory for selecting implementations.
* Validate unsupported notification types.
* Write tests for each implementation.

### 🖆 Exercise: Payment Factory

Build a payment processor factory.

Requirements:

* Support card payments.
* Support bank transfers.
* Support digital wallet payments.
* Use a common payment interface.
* Keep payment processing separate from object creation.

### 🖆 Exercise: Document Export Factory Method

Build an extensible document-exporting system.

Requirements:

* Create an abstract exporter creator.
* Implement PDF, CSV, and JSON creators.
* Define a common export operation.
* Add a new Markdown exporter without modifying the client workflow.

### 🖆 Exercise: Logger Registry

Build a logger registry.

Requirements:

* Support console and file loggers.
* Register implementations dynamically.
* Reject duplicate registration.
* Handle unknown logger identifiers.
* Test registration and creation.

### 🖆 Exercise: Database Connection Factory

Build an asynchronous database connection factory.

Requirements:

* Create a common database connection interface.
* Implement PostgreSQL and MySQL connection adapters.
* Support asynchronous initialization.
* Handle initialization failures.
* Define a cleanup mechanism.

### 🖆 Exercise: Theme Abstract Factory

Build a UI theme system.

Requirements:

* Support light and dark themes.
* Create button and input families.
* Ensure components from the same theme remain consistent.
* Allow the application to switch theme factories.

# 🗁 Knowledge Check

### 🖆 Questions

**What is the primary purpose of the Factory pattern?**

A. Manage object state.

B. Encapsulate object creation.

C. Traverse collections.

D. Notify observers.

**Which approach commonly uses a single factory method and a selection statement?**

A. Simple Factory.

B. Memento.

C. Iterator.

D. Visitor.

**Which GoF pattern allows subclasses to decide which concrete product to instantiate?**

A. Strategy.

B. Factory Method.

C. Observer.

D. Decorator.

**What is the primary responsibility of a product interface?**

A. Create factory instances.

B. Define a common product contract.

C. Manage application configuration.

D. Store object history.

**What is a factory registry used for?**

A. Storing product constructors or creation functions.

B. Managing database transactions.

C. Tracking object state changes.

D. Implementing algorithms.

**What is the main difference between Factory Method and Abstract Factory?**

A. Factory Method focuses on product creation through an overridable method; Abstract Factory creates related product families.

B. Both are identical.

C. Abstract Factory only creates one product.

D. Factory Method only works with primitive values.

**Does Dependency Injection mean the same thing as Factory?**

A. Yes.

B. No. They address different concerns.

C. Only in TypeScript.

D. Only in backend applications.

**When is a factory unnecessary?**

A. When object creation is simple and stable.

B. When multiple implementations need selection.

C. When construction is complex.

D. When creation logic must be centralized.

### 🖆 Answers

| Question | Correct Answer |
|---|---|
| Factory purpose | B. Encapsulate object creation |
| Single factory with selection logic | A. Simple Factory |
| Subclass-controlled creation | B. Factory Method |
| Product interface responsibility | B. Define a common product contract |
| Registry responsibility | A. Store constructors or creation functions |
| Factory Method versus Abstract Factory | A. Their creation responsibilities differ |
| Factory versus DI | B. They address different concerns |
| Unnecessary factory | A. When construction is simple and stable |

# 🗁 Key Takeaways

* Factory is a creational design pattern focused on object construction.
* A factory separates object creation from object usage.
* Simple Factory centralizes product selection but is not an original GoF pattern.
* Factory Method delegates product creation to subclasses.
* A registry can support extensible factory registration.
* Asynchronous factories are useful for objects requiring initialization.
* Abstract Factory creates families of related products.
* Dependency Injection supplies dependencies rather than defining a particular object-creation pattern.
* Factories should depend on clear contracts and validate construction inputs.
* Object lifecycle, resource ownership, and initialization failures must be considered.
* Factories should be introduced when they solve a real construction or coupling problem.

### 🖆 Final Engineering Principle

The purpose of a factory is not to eliminate every `new` expression.

Its purpose is to make object creation an intentional, controlled responsibility when construction complexity, implementation variation, or dependency management justifies that abstraction.
