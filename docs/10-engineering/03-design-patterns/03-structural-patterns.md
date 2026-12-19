# Structural Design Patterns

Structural design patterns describe how classes and objects can be combined to form larger, flexible, and maintainable structures.

They focus on relationships between components rather than primarily on object creation or communication algorithms.

As applications grow, individual classes and services often need to work together. Directly connecting every component can create tight coupling and complicated dependencies.

Structural patterns help organize these relationships through composition, delegation, abstraction, and controlled access.

The seven Gang of Four structural patterns are:

* Adapter
* Bridge
* Composite
* Decorator
* Facade
* Flyweight
* Proxy

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain the purpose of structural design patterns.
* Understand the seven GoF structural patterns.
* Identify problems involving incompatible interfaces.
* Distinguish inheritance from composition.
* Understand how Decorator adds behavior dynamically.
* Simplify complex subsystems using Facade.
* Control object access using Proxy.
* Recognize when structural patterns improve maintainability.

# 🗁 What Are Structural Patterns?

Structural patterns organize relationships between classes and objects.

They help developers:

* Combine independent components.
* Adapt incompatible interfaces.
* Separate abstractions from implementations.
* Add responsibilities dynamically.
* Simplify complicated subsystems.
* Control access to expensive or sensitive resources.
* Reduce unnecessary dependencies.

### 🖆 Structural Pattern Categories

Structural patterns can be understood through two broad implementation approaches.

**Class structural patterns** use inheritance to establish relationships between classes.

**Object structural patterns** use composition and object references to combine behavior.

Many modern applications favor composition because it provides flexibility at runtime and avoids deeply coupled inheritance hierarchies.

# 🗁 Adapter Pattern

### 🖆 Intent

Adapter converts the interface of an existing class into another interface expected by its consumers.

It allows incompatible components to collaborate without modifying their original implementations.

### 🖆 Problem

Suppose an application expects a payment processor with this contract:

```typescript
interface PaymentProcessor {
  pay(amount: number): Promise<void>;
}
```

However, an external payment provider exposes a different interface:

```typescript
class ExternalPaymentSDK {
  async makePayment(
    amountInCents: number
  ): Promise<void> {
    console.log(
      `Processing ${amountInCents} cents`
    );
  }
}
```

The external SDK does not implement the application's expected interface.

Changing the SDK may be impossible because it is maintained by another organization.

### 🖆 Solution

Create an adapter that translates between the interfaces.

```typescript
class PaymentAdapter implements PaymentProcessor {
  constructor(
    private readonly sdk: ExternalPaymentSDK
  ) {}

  async pay(amount: number): Promise<void> {
    const amountInCents = Math.round(amount * 100);

    await this.sdk.makePayment(amountInCents);
  }
}
```

Usage:

```typescript
const sdk = new ExternalPaymentSDK();

const payment: PaymentProcessor =
  new PaymentAdapter(sdk);

await payment.pay(25.50);
```

The application uses its own payment contract while the adapter handles provider-specific details.

### 🖆 Structure

```mermaid
classDiagram
    class PaymentProcessor {
        <<interface>>
        +pay(amount)
    }

    class ExternalPaymentSDK {
        +makePayment(amountInCents)
    }

    class PaymentAdapter {
        -sdk ExternalPaymentSDK
        +pay(amount)
    }

    PaymentProcessor <|.. PaymentAdapter
    PaymentAdapter --> ExternalPaymentSDK
```

### 🖆 Advantages

* Integrates incompatible interfaces.
* Avoids modifying external libraries.
* Isolates integration-specific transformations.
* Reduces coupling between application logic and providers.
* Makes external integrations easier to replace.

### 🖆 Disadvantages

* Adds another abstraction layer.
* Can introduce conversion overhead.
* Poorly designed adapters may hide important provider limitations.

### 🖆 When to Use

Use Adapter when:

* Integrating third-party APIs.
* Migrating from an old interface to a new one.
* Working with legacy systems.
* Connecting components that expose incompatible contracts.

# 🗁 Bridge Pattern

### 🖆 Intent

Bridge separates an abstraction from its implementation so that both can evolve independently.

It is useful when two independent dimensions of variation would otherwise produce many subclasses.

### 🖆 Problem

Suppose an application supports multiple notification types and delivery providers.

Notification types:

* Alert.
* Reminder.

Delivery providers:

* Email.
* SMS.

A naive inheritance design might create:

* EmailAlert.
* SMSAlert.
* EmailReminder.
* SMSReminder.

Adding more notification types and providers causes the number of subclasses to grow.

### 🖆 Solution

Separate notification abstractions from delivery implementations.

```typescript
interface MessageSender {
  sendMessage(message: string): void;
}

class EmailSender implements MessageSender {
  sendMessage(message: string): void {
    console.log(`Email: ${message}`);
  }
}

class SMSSender implements MessageSender {
  sendMessage(message: string): void {
    console.log(`SMS: ${message}`);
  }
}
```

Create the abstraction.

```typescript
abstract class Notification {
  constructor(
    protected readonly sender: MessageSender
  ) {}

  abstract notify(message: string): void;
}
```

Create concrete notification types.

```typescript
class AlertNotification extends Notification {
  notify(message: string): void {
    this.sender.sendMessage(
      `ALERT: ${message}`
    );
  }
}

class ReminderNotification extends Notification {
  notify(message: string): void {
    this.sender.sendMessage(
      `REMINDER: ${message}`
    );
  }
}
```

Usage:

```typescript
const emailSender = new EmailSender();
const smsSender = new SMSSender();

const alert = new AlertNotification(emailSender);
const reminder = new ReminderNotification(smsSender);

alert.notify("Server is unavailable");
reminder.notify("Meeting starts at 10 AM");
```

Notification types and delivery mechanisms can evolve independently.

### 🖆 Structure

```mermaid
classDiagram
    class Notification {
        <<abstract>>
        #sender MessageSender
        +notify(message)*
    }

    class AlertNotification {
        +notify(message)
    }

    class ReminderNotification {
        +notify(message)
    }

    class MessageSender {
        <<interface>>
        +sendMessage(message)
    }

    class EmailSender {
        +sendMessage(message)
    }

    class SMSSender {
        +sendMessage(message)
    }

    Notification <|-- AlertNotification
    Notification <|-- ReminderNotification
    MessageSender <|.. EmailSender
    MessageSender <|.. SMSSender
    Notification o-- MessageSender
```

### 🖆 Advantages

* Separates two independent dimensions of variation.
* Reduces subclass explosion.
* Supports independent implementation changes.
* Encourages composition and abstraction.

### 🖆 Disadvantages

* Introduces additional abstractions.
* Can be difficult to understand initially.
* May be unnecessary when only one dimension varies.

### 🖆 When to Use

Use Bridge when:

* An abstraction and its implementation need independent extension.
* Multiple combinations of behaviors are required.
* Inheritance would create too many subclasses.
* Different implementations must be interchangeable.

# 🗁 Composite Pattern

### 🖆 Intent

Composite composes objects into tree structures to represent part-whole hierarchies.

It allows clients to treat individual objects and groups of objects uniformly.

### 🖆 Problem

Consider a file-management application.

A filesystem contains:

* Files.
* Directories.
* Directories containing other directories.

A client should be able to calculate the size of a file or an entire directory through a common interface.

### 🖆 Solution

Define a common component contract.

```typescript
interface FileSystemComponent {
  getSize(): number;
}
```

Create a leaf component.

```typescript
class File implements FileSystemComponent {
  constructor(
    private readonly name: string,
    private readonly size: number
  ) {}

  getSize(): number {
    return this.size;
  }
}
```

Create a composite component.

```typescript
class Directory implements FileSystemComponent {
  private readonly children: FileSystemComponent[] = [];

  constructor(
    private readonly name: string
  ) {}

  add(component: FileSystemComponent): void {
    this.children.push(component);
  }

  remove(component: FileSystemComponent): void {
    const index = this.children.indexOf(component);

    if (index !== -1) {
      this.children.splice(index, 1);
    }
  }

  getSize(): number {
    return this.children.reduce(
      (total, child) => total + child.getSize(),
      0
    );
  }
}
```

Usage:

```typescript
const root = new Directory("root");

const documents = new Directory("documents");

documents.add(new File("report.pdf", 1200));
documents.add(new File("notes.txt", 300));

root.add(documents);
root.add(new File("image.png", 2500));

console.log(root.getSize());
// 4000
```

The directory can contain files and other directories using the same component contract.

### 🖆 Structure

```mermaid
classDiagram
    class FileSystemComponent {
        <<interface>>
        +getSize()
    }

    class File {
        +getSize()
    }

    class Directory {
        -children FileSystemComponent[]
        +add(component)
        +remove(component)
        +getSize()
    }

    FileSystemComponent <|.. File
    FileSystemComponent <|.. Directory
    Directory o-- FileSystemComponent
```

### 🖆 Advantages

* Represents hierarchical structures naturally.
* Treats individual and composite objects uniformly.
* Simplifies recursive operations.
* Supports flexible tree construction.

### 🖆 Disadvantages

* Can make component-level restrictions harder to enforce.
* Some operations may not make sense for every component.
* Recursive structures require careful handling.

### 🖆 When to Use

Use Composite when:

* Working with tree-like structures.
* Objects contain other objects of the same general type.
* Clients should treat individual objects and groups uniformly.

Common examples include:

* Filesystems.
* Organizational hierarchies.
* UI component trees.
* Menu structures.
* Product category trees.

# 🗁 Decorator Pattern

### 🖆 Intent

Decorator attaches additional responsibilities to an object dynamically without changing its original class.

It provides a flexible alternative to subclassing for extending behavior.

### 🖆 Problem

Suppose an application sends messages through a notification service.

Additional capabilities are needed:

* Logging.
* Retry handling.
* Metrics.
* Message transformation.

Creating a subclass for every combination can quickly become difficult.

### 🖆 Solution

Define a common interface.

```typescript
interface Notifier {
  send(message: string): Promise<void>;
}
```

Create the base implementation.

```typescript
class EmailNotifier implements Notifier {
  async send(message: string): Promise<void> {
    console.log(`Sending email: ${message}`);
  }
}
```

Create a decorator base class.

```typescript
abstract class NotifierDecorator implements Notifier {
  constructor(
    protected readonly notifier: Notifier
  ) {}

  abstract send(message: string): Promise<void>;
}
```

Add logging behavior.

```typescript
class LoggingNotifier extends NotifierDecorator {
  async send(message: string): Promise<void> {
    console.log("Notification started");

    await this.notifier.send(message);

    console.log("Notification completed");
  }
}
```

Add metrics behavior.

```typescript
class MetricsNotifier extends NotifierDecorator {
  async send(message: string): Promise<void> {
    const start = Date.now();

    await this.notifier.send(message);

    const duration = Date.now() - start;

    console.log(`Notification took ${duration}ms`);
  }
}
```

Compose the decorators.

```typescript
const notifier: Notifier =
  new MetricsNotifier(
    new LoggingNotifier(
      new EmailNotifier()
    )
  );

await notifier.send("Your order has shipped.");
```

Each decorator adds behavior while preserving the same interface.

### 🖆 Structure

```mermaid
classDiagram
    class Notifier {
        <<interface>>
        +send(message)
    }

    class EmailNotifier {
        +send(message)
    }

    class NotifierDecorator {
        <<abstract>>
        #notifier Notifier
        +send(message)*
    }

    class LoggingNotifier {
        +send(message)
    }

    class MetricsNotifier {
        +send(message)
    }

    Notifier <|.. EmailNotifier
    Notifier <|.. NotifierDecorator
    NotifierDecorator <|-- LoggingNotifier
    NotifierDecorator <|-- MetricsNotifier
    NotifierDecorator o-- Notifier
```

### 🖆 Advantages

* Adds behavior without modifying the original component.
* Supports flexible runtime composition.
* Avoids large inheritance hierarchies.
* Allows individual responsibilities to remain separate.

### 🖆 Disadvantages

* Multiple decorators can make execution order difficult to understand.
* Debugging nested wrappers may be harder.
* Object identity and concrete type assumptions can become problematic.

### 🖆 When to Use

Use Decorator when:

* Behavior needs to be added dynamically.
* Multiple optional capabilities must be combined.
* Subclassing would create too many combinations.
* Existing components should remain unchanged.

Common examples include:

* Logging wrappers.
* Caching layers.
* Compression and encryption streams.
* HTTP middleware.
* Authorization wrappers.

# 🗁 Facade Pattern

### 🖆 Intent

Facade provides a simplified interface to a complex subsystem.

It hides internal implementation details and gives clients a convenient entry point.

### 🖆 Problem

Consider an order checkout process involving:

* Inventory.
* Payment.
* Shipping.
* Notifications.

Without a facade, a controller may need to coordinate every subsystem directly.

### 🖆 Solution

Create focused subsystem components.

```typescript
class InventoryService {
  reserve(productId: string): void {
    console.log(`Reserving ${productId}`);
  }
}

class PaymentService {
  charge(amount: number): void {
    console.log(`Charging ${amount}`);
  }
}

class ShippingService {
  createShipment(orderId: string): void {
    console.log(`Creating shipment ${orderId}`);
  }
}

class NotificationService {
  sendConfirmation(orderId: string): void {
    console.log(`Sending confirmation for ${orderId}`);
  }
}
```

Create a facade that coordinates the workflow.

```typescript
class CheckoutFacade {
  constructor(
    private readonly inventory: InventoryService,
    private readonly payment: PaymentService,
    private readonly shipping: ShippingService,
    private readonly notification: NotificationService
  ) {}

  checkout(
    productId: string,
    orderId: string,
    amount: number
  ): void {
    this.inventory.reserve(productId);
    this.payment.charge(amount);
    this.shipping.createShipment(orderId);
    this.notification.sendConfirmation(orderId);
  }
}
```

Usage:

```typescript
const checkout = new CheckoutFacade(
  new InventoryService(),
  new PaymentService(),
  new ShippingService(),
  new NotificationService()
);

checkout.checkout(
  "product-101",
  "order-501",
  250
);
```

The client interacts with one simplified interface.

### 🖆 Structure

```mermaid
classDiagram
    class CheckoutFacade {
        -inventory InventoryService
        -payment PaymentService
        -shipping ShippingService
        -notification NotificationService
        +checkout(productId, orderId, amount)
    }

    class InventoryService
    class PaymentService
    class ShippingService
    class NotificationService

    CheckoutFacade --> InventoryService
    CheckoutFacade --> PaymentService
    CheckoutFacade --> ShippingService
    CheckoutFacade --> NotificationService
```

### 🖆 Advantages

* Simplifies subsystem usage.
* Reduces coupling between clients and subsystem details.
* Provides a convenient entry point.
* Makes common workflows easier to understand.

### 🖆 Disadvantages

* Can become a large class if too many responsibilities are added.
* May hide important subsystem capabilities.
* Can become a central dependency if poorly designed.

### 🖆 When to Use

Use Facade when:

* A subsystem has many interacting components.
* Clients need a simpler interface.
* Common workflows involve several services.
* Internal implementation details should be isolated.

# 🗁 Flyweight Pattern

### 🖆 Intent

Flyweight minimizes memory usage by sharing common object state among many objects.

It is particularly useful when applications create large numbers of similar objects.

### 🖆 Problem

Consider a text editor containing millions of characters.

If every character object stores identical font information independently, memory consumption can become unnecessarily high.

### 🖆 Solution

Separate state into two categories.

**Intrinsic state** is shared and stored inside the flyweight.

**Extrinsic state** varies by usage and is supplied externally.

For a text editor:

* Shared state: character glyph, font family, font size.
* External state: character position, line number, formatting context.

```typescript
interface CharacterStyle {
  fontFamily: string;
  fontSize: number;
  color: string;
}

class CharacterStyleFlyweight {
  constructor(
    public readonly style: CharacterStyle
  ) {}
}
```

Create a factory that reuses shared styles.

```typescript
class CharacterStyleFactory {
  private readonly styles =
    new Map<string, CharacterStyleFlyweight>();

  getStyle(
    fontFamily: string,
    fontSize: number,
    color: string
  ): CharacterStyleFlyweight {
    const key = `${fontFamily}:${fontSize}:${color}`;

    let style = this.styles.get(key);

    if (!style) {
      style = new CharacterStyleFlyweight({
        fontFamily,
        fontSize,
        color
      });

      this.styles.set(key, style);
    }

    return style;
  }
}
```

Represent individual characters using shared styles.

```typescript
class Character {
  constructor(
    public readonly value: string,
    public readonly position: number,
    public readonly style: CharacterStyleFlyweight
  ) {}
}
```

Usage:

```typescript
const styles = new CharacterStyleFactory();

const normalStyle = styles.getStyle(
  "Arial",
  14,
  "black"
);

const first = new Character("H", 0, normalStyle);
const second = new Character("i", 1, normalStyle);

console.log(first.style === second.style);
// true
```

The character objects share the same style instance.

### 🖆 Structure

```mermaid
classDiagram
    class Character {
        +value
        +position
        +style CharacterStyleFlyweight
    }

    class CharacterStyleFlyweight {
        +style
    }

    class CharacterStyleFactory {
        -styles Map
        +getStyle(key)
    }

    Character --> CharacterStyleFlyweight
    CharacterStyleFactory --> CharacterStyleFlyweight
```

### 🖆 Advantages

* Reduces duplicate object state.
* Can reduce memory consumption.
* Supports large collections of similar objects.
* Centralizes shared-object creation.

### 🖆 Disadvantages

* Adds complexity to state management.
* Requires careful separation of shared and external state.
* Shared mutable state can introduce unexpected side effects.
* The memory benefit depends on the number of reusable instances.

### 🖆 When to Use

Use Flyweight when:

* A very large number of similar objects exists.
* Many objects share substantial common state.
* Memory consumption is an important concern.
* Shared state can be separated cleanly from instance-specific state.

Common examples include:

* Text rendering.
* Game objects.
* Large icon collections.
* Repeated graphical elements.

# 🗁 Proxy Pattern

### 🖆 Intent

Proxy provides a substitute object that controls access to another object.

The proxy exposes the same interface while adding behavior around access to the real object.

### 🖆 Problem

Suppose an application loads large documents from remote storage.

Loading every document immediately may be expensive.

The application may need:

* Lazy initialization.
* Access control.
* Caching.
* Logging.
* Remote communication.

### 🖆 Solution

Define a common interface.

```typescript
interface Document {
  display(): Promise<void>;
}
```

Create the real object.

```typescript
class RealDocument implements Document {
  constructor(
    private readonly filename: string
  ) {}

  async display(): Promise<void> {
    console.log(`Loading ${this.filename}`);
    console.log("Displaying document");
  }
}
```

Create a proxy.

```typescript
class DocumentProxy implements Document {
  private document?: RealDocument;

  constructor(
    private readonly filename: string,
    private readonly userRole: string
  ) {}

  async display(): Promise<void> {
    if (this.userRole !== "admin") {
      throw new Error("Access denied");
    }

    if (!this.document) {
      this.document = new RealDocument(
        this.filename
      );
    }

    await this.document.display();
  }
}
```

Usage:

```typescript
const document = new DocumentProxy(
  "confidential.pdf",
  "admin"
);

await document.display();
```

The real document is created only when access is requested.

### 🖆 Structure

```mermaid
classDiagram
    class Document {
        <<interface>>
        +display()
    }

    class RealDocument {
        +display()
    }

    class DocumentProxy {
        -document RealDocument
        +display()
    }

    Document <|.. RealDocument
    Document <|.. DocumentProxy
    DocumentProxy --> RealDocument
```

### 🖆 Types of Proxy

**Virtual Proxy**

Delays creation of an expensive object until it is needed.

**Protection Proxy**

Controls access based on permissions or authorization rules.

**Remote Proxy**

Represents an object located in another process or system.

**Caching Proxy**

Stores results to avoid repeated expensive operations.

**Logging Proxy**

Records access or execution information.

### 🖆 Advantages

* Controls access to real objects.
* Supports lazy initialization.
* Can add caching and monitoring.
* Separates access-related behavior from the real implementation.
* Can reduce unnecessary resource consumption.

### 🖆 Disadvantages

* Adds another layer of indirection.
* Can introduce latency.
* May complicate debugging.
* Can become a performance bottleneck if poorly designed.

### 🖆 When to Use

Use Proxy when:

* Access to an object must be controlled.
* Object initialization is expensive.
* Remote objects need local representations.
* Caching or logging should be added transparently.

For production authorization, enforce access control at the actual resource boundary as well. A client-side proxy alone is not a security boundary.

# 🗁 Structural Pattern Comparison

| Pattern | Main Purpose | Typical Example |
|---|---|---|
| Adapter | Converts incompatible interfaces. | Third-party API integration. |
| Bridge | Separates abstraction from implementation. | Notification types and delivery channels. |
| Composite | Represents part-whole hierarchies. | Filesystem trees. |
| Decorator | Adds behavior dynamically. | Logging and caching wrappers. |
| Facade | Simplifies a complex subsystem. | Checkout orchestration. |
| Flyweight | Shares common object state. | Text rendering. |
| Proxy | Controls access to another object. | Lazy document loading. |

# 🗁 Structural Patterns in Real Applications

### 🖆 Backend Development

Structural patterns commonly appear in:

* API integration layers.
* Database adapters.
* Service decorators.
* Request middleware.
* External service proxies.
* Application facades.

### 🖆 Frontend Development

Common applications include:

* UI component composition.
* Theme and rendering abstractions.
* API response adapters.
* Lazy-loaded components.
* Shared graphical resources.

### 🖆 Enterprise Applications

Structural patterns can help with:

* Legacy-system integration.
* Database access abstraction.
* Third-party provider integration.
* Distributed service communication.
* Large subsystem organization.

# 🗁 Practical Exercises

### 🖆 Exercise: Payment Adapter

Create an adapter for a third-party payment SDK.

Requirements:

* Define an internal payment interface.
* Create an external SDK with a different method signature.
* Implement an adapter.
* Convert currency units correctly.
* Test successful and failed payments.

### 🖆 Exercise: Notification Bridge

Create a notification system supporting:

* Alert notifications.
* Reminder notifications.
* Email delivery.
* SMS delivery.
* Push delivery.

Requirements:

* Separate notification types from delivery mechanisms.
* Avoid creating a separate subclass for every combination.
* Allow notification and delivery implementations to evolve independently.

### 🖆 Exercise: Filesystem Composite

Build a filesystem structure containing:

* Files.
* Directories.
* Nested directories.

Requirements:

* Add and remove components.
* Calculate total directory size.
* Support recursive traversal.
* Prevent accidental circular directory relationships.

### 🖆 Exercise: Logging Decorator

Add logging, metrics, and retry decorators to an HTTP client.

Requirements:

* Keep the original HTTP client unchanged.
* Allow decorators to be composed.
* Test execution order.
* Ensure errors propagate correctly.

### 🖆 Exercise: Application Facade

Create a registration facade coordinating:

* User validation.
* User persistence.
* Email verification.
* Audit logging.

Requirements:

* Keep individual services independent.
* Expose one simple registration operation.
* Define how partial failures are handled.

### 🖆 Exercise: Flyweight Text Renderer

Create a text renderer that shares style objects.

Requirements:

* Store font family, size, and color in shared objects.
* Store character position separately.
* Compare memory usage with a design that duplicates style data.
* Ensure shared style objects are not accidentally mutated.

### 🖆 Exercise: Caching Proxy

Create a proxy around an API client.

Requirements:

* Cache successful responses.
* Support cache expiration.
* Avoid caching failed requests.
* Allow the underlying client to be replaced.
* Test cache hits and misses.

# 🗁 Knowledge Check

### 🖆 Questions

1. What problem do structural patterns solve?
2. How does Adapter differ from Bridge?
3. Why does Composite use a common component interface?
4. How does Decorator differ from subclass-based extension?
5. What is the primary purpose of Facade?
6. What are intrinsic and extrinsic states in Flyweight?
7. How does Proxy differ from Decorator?
8. Why can multiple decorators make debugging difficult?
9. When should Bridge be considered instead of inheritance?
10. Why should a proxy not be treated as the only security boundary?

### 🖆 Suggested Answers

1. They organize relationships and composition between classes and objects.
2. Adapter converts an incompatible interface; Bridge separates an abstraction from its implementation so both can vary independently.
3. It allows clients to treat individual objects and groups uniformly.
4. Decorator adds behavior through object composition, often at runtime, rather than requiring a new subclass for every combination.
5. To provide a simplified interface to a complex subsystem.
6. Intrinsic state is shared; extrinsic state varies and is supplied by the client.
7. Proxy controls access to an object, while Decorator primarily adds responsibilities. Their structures may look similar, but their intents differ.
8. Nested wrappers introduce multiple execution layers and ordering dependencies.
9. When multiple independent dimensions of variation would otherwise create excessive subclasses.
10. Security must be enforced at the actual resource or service boundary, not only through a local wrapper.

# 🗁 Key Takeaways

* Structural patterns organize how objects and classes are combined.
* Adapter integrates incompatible interfaces.
* Bridge separates abstractions from implementations.
* Composite represents hierarchical part-whole structures.
* Decorator adds behavior dynamically.
* Facade simplifies access to complex subsystems.
* Flyweight reduces memory usage by sharing common state.
* Proxy controls access to another object.
* Composition provides flexibility but requires thoughtful interface design.
* Each pattern introduces trade-offs and should solve a real design problem.
