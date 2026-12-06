# Creational Design Patterns

Creational design patterns deal with object creation mechanisms.

In small applications, creating objects directly is usually straightforward:

```typescript
const user = new User("Muhammad", "muhammad@example.com");
```

However, object creation can become complicated when:

* Different implementations must be selected at runtime.
* Objects require many configuration options.
* Several related objects must be created together.
* Construction involves multiple steps.
* The application needs to control object creation and sharing.
* Business logic should remain independent of concrete implementations.

Creational patterns address these problems by separating object creation from object usage.

The five Gang of Four creational patterns are:

* Factory Method
* Abstract Factory
* Builder
* Prototype
* Singleton

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain the purpose of creational design patterns.
* Understand the five GoF creational patterns.
* Identify object creation problems.
* Distinguish Factory Method from Abstract Factory.
* Understand when Builder is preferable to direct construction.
* Explain Prototype and object cloning.
* Understand Singleton's benefits and limitations.
* Select an appropriate object creation strategy.

# 🗁 Why Creational Patterns Matter

Consider an application that supports multiple payment providers.

A straightforward implementation might create payment objects directly throughout the application.

```typescript
class CheckoutService {
  async checkout(
    provider: string,
    amount: number
  ): Promise<void> {
    if (provider === "stripe") {
      const payment = new StripePayment();
      await payment.charge(amount);
    } else if (provider === "paypal") {
      const payment = new PayPalPayment();
      await payment.charge(amount);
    }
  }
}
```

As the number of providers increases, object creation logic spreads throughout the application.

Problems include:

* Repeated conditional statements.
* Direct dependencies on concrete classes.
* Difficult testing.
* Difficult provider replacement.
* Increased maintenance cost.

A creational pattern can centralize or abstract the creation process.

### 🖆 Separation of Creation and Usage

```mermaid
flowchart TD
    A[Application] --> B[Creation Mechanism]
    B --> C[Concrete Object]
    A --> D[Object Usage]
    C --> D
```

The application can use an object without needing to know every detail of how it was created.

# 🗁 Factory Method Pattern

### 🖆 Intent

Factory Method defines an interface for creating an object while allowing subclasses to decide which concrete class to instantiate.

It separates the creation decision from the code that uses the product.

### 🖆 Problem

Suppose an application supports different notification types.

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
```

A service might create notifications using conditional logic.

```typescript
class NotificationService {
  send(
    type: string,
    message: string
  ): void {
    let notification: Notification;

    if (type === "email") {
      notification = new EmailNotification();
    } else if (type === "sms") {
      notification = new SMSNotification();
    } else {
      throw new Error("Unsupported notification type");
    }

    notification.send(message);
  }
}
```

The service is responsible for both selecting the notification type and using it.

### 🖆 Solution

Introduce an abstract creator with a factory method.

```typescript
interface Notification {
  send(message: string): void;
}

abstract class NotificationCreator {
  abstract createNotification(): Notification;

  send(message: string): void {
    const notification = this.createNotification();
    notification.send(message);
  }
}
```

Create concrete creators.

```typescript
class EmailNotificationCreator
  extends NotificationCreator {

  createNotification(): Notification {
    return new EmailNotification();
  }
}

class SMSNotificationCreator
  extends NotificationCreator {

  createNotification(): Notification {
    return new SMSNotification();
  }
}
```

Usage:

```typescript
const creator: NotificationCreator =
  new EmailNotificationCreator();

creator.send("Your order has shipped.");
```

### 🖆 Structure

```mermaid
classDiagram
    class Notification {
        <<interface>>
        +send(message)
    }

    class EmailNotification {
        +send(message)
    }

    class SMSNotification {
        +send(message)
    }

    class NotificationCreator {
        <<abstract>>
        +createNotification()* Notification
        +send(message)
    }

    class EmailNotificationCreator {
        +createNotification() Notification
    }

    class SMSNotificationCreator {
        +createNotification() Notification
    }

    Notification <|.. EmailNotification
    Notification <|.. SMSNotification
    NotificationCreator <|-- EmailNotificationCreator
    NotificationCreator <|-- SMSNotificationCreator
    NotificationCreator ..> Notification
```

### 🖆 Participants

* Product: Common interface for created objects.
* Concrete Product: Actual implementation of the product.
* Creator: Declares the factory method and may contain operations using the product.
* Concrete Creator: Overrides the factory method to create a specific product.

### 🖆 Advantages

* Separates creation from usage.
* Reduces direct dependencies on concrete products.
* Allows subclasses to select implementations.
* Supports extension through new creators.
* Improves testability.

### 🖆 Disadvantages

* Introduces additional creator classes.
* Can increase inheritance complexity.
* May be unnecessary for simple object creation.

### 🖆 When to Use

Use Factory Method when:

* A class should not decide which concrete product it creates.
* Subclasses need to control object creation.
* Product creation varies between implementations.
* A stable creation contract is useful.

# 🗁 Abstract Factory Pattern

### 🖆 Intent

Abstract Factory provides an interface for creating families of related or compatible objects without specifying their concrete classes.

Unlike Factory Method, which commonly focuses on creating one product through an overridable method, Abstract Factory coordinates the creation of multiple related products.

### 🖆 Problem

Consider a cross-platform application supporting Windows and macOS interfaces.

Each platform requires compatible UI components:

* Buttons.
* Checkboxes.
* Dialogs.

Creating a Windows button alongside a macOS checkbox may produce an inconsistent interface.

### 🖆 Solution

Define abstract product interfaces.

```typescript
interface Button {
  render(): void;
}

interface Checkbox {
  render(): void;
}
```

Implement Windows products.

```typescript
class WindowsButton implements Button {
  render(): void {
    console.log("Rendering Windows button");
  }
}

class WindowsCheckbox implements Checkbox {
  render(): void {
    console.log("Rendering Windows checkbox");
  }
}
```

Implement macOS products.

```typescript
class MacOSButton implements Button {
  render(): void {
    console.log("Rendering macOS button");
  }
}

class MacOSCheckbox implements Checkbox {
  render(): void {
    console.log("Rendering macOS checkbox");
  }
}
```

Define the abstract factory.

```typescript
interface UIFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
}
```

Create concrete factories.

```typescript
class WindowsUIFactory implements UIFactory {
  createButton(): Button {
    return new WindowsButton();
  }

  createCheckbox(): Checkbox {
    return new WindowsCheckbox();
  }
}

class MacOSUIFactory implements UIFactory {
  createButton(): Button {
    return new MacOSButton();
  }

  createCheckbox(): Checkbox {
    return new MacOSCheckbox();
  }
}
```

The application consumes the abstract factory.

```typescript
class Application {
  constructor(
    private readonly factory: UIFactory
  ) {}

  render(): void {
    const button = this.factory.createButton();
    const checkbox = this.factory.createCheckbox();

    button.render();
    checkbox.render();
  }
}
```

Usage:

```typescript
const application = new Application(
  new WindowsUIFactory()
);

application.render();
```

Changing the factory changes the entire compatible product family.

### 🖆 Structure

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }

    class WindowsUIFactory
    class MacOSUIFactory

    class Button {
        <<interface>>
        +render()
    }

    class Checkbox {
        <<interface>>
        +render()
    }

    class WindowsButton
    class WindowsCheckbox
    class MacOSButton
    class MacOSCheckbox

    UIFactory <|.. WindowsUIFactory
    UIFactory <|.. MacOSUIFactory

    Button <|.. WindowsButton
    Button <|.. MacOSButton
    Checkbox <|.. WindowsCheckbox
    Checkbox <|.. MacOSCheckbox

    WindowsUIFactory ..> WindowsButton
    WindowsUIFactory ..> WindowsCheckbox
    MacOSUIFactory ..> MacOSButton
    MacOSUIFactory ..> MacOSCheckbox
```

### 🖆 Advantages

* Creates compatible families of related objects.
* Reduces coupling to concrete product implementations.
* Centralizes product-family creation.
* Makes changing product families easier.
* Helps enforce consistency across related components.

### 🖆 Disadvantages

* Introduces multiple interfaces and concrete factories.
* Adding a new product type may require updating every factory.
* Can become excessive for applications with only one or two simple products.

### 🖆 When to Use

Use Abstract Factory when:

* Multiple related products must be created together.
* Product compatibility matters.
* The application supports multiple platforms or environments.
* Product families may change independently of application logic.

# 🗁 Builder Pattern

### 🖆 Intent

Builder separates the construction of a complex object from its representation.

It allows an object to be created step by step.

### 🖆 Problem

Consider a configuration object with many optional properties.

```typescript
interface UserProfile {
  name: string;
  email: string;
  age?: number;
  phone?: string;
  address?: string;
  avatar?: string;
  isActive: boolean;
}
```

Direct construction may become difficult to read.

```typescript
const user: UserProfile = {
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 30,
  phone: "+8801700000000",
  address: "Dhaka",
  isActive: true
};
```

Large constructors with many positional arguments are even harder to maintain.

### 🖆 Solution

Create a builder that configures the object incrementally.

```typescript
class UserProfileBuilder {
  private profile: Partial<UserProfile> = {
    isActive: true
  };

  setName(name: string): this {
    this.profile.name = name;
    return this;
  }

  setEmail(email: string): this {
    this.profile.email = email;
    return this;
  }

  setAge(age: number): this {
    this.profile.age = age;
    return this;
  }

  setPhone(phone: string): this {
    this.profile.phone = phone;
    return this;
  }

  setAddress(address: string): this {
    this.profile.address = address;
    return this;
  }

  setAvatar(avatar: string): this {
    this.profile.avatar = avatar;
    return this;
  }

  build(): UserProfile {
    if (!this.profile.name || !this.profile.email) {
      throw new Error(
        "Name and email are required"
      );
    }

    return {
      name: this.profile.name,
      email: this.profile.email,
      age: this.profile.age,
      phone: this.profile.phone,
      address: this.profile.address,
      avatar: this.profile.avatar,
      isActive: this.profile.isActive ?? true
    };
  }
}
```

Usage:

```typescript
const user = new UserProfileBuilder()
  .setName("Muhammad")
  .setEmail("muhammad@example.com")
  .setAge(30)
  .setAddress("Dhaka")
  .build();
```

The builder makes object construction explicit and readable.

### 🖆 Structure

```mermaid
classDiagram
    class UserProfileBuilder {
        -profile
        +setName(name)
        +setEmail(email)
        +setAge(age)
        +setPhone(phone)
        +build() UserProfile
    }

    class UserProfile {
        +name
        +email
        +age
        +phone
        +address
        +isActive
    }

    UserProfileBuilder ..> UserProfile : creates
```

### 🖆 Fluent Interface

The Builder pattern frequently uses method chaining.

Each configuration method returns the current builder instance.

```typescript
builder
  .setName("Muhammad")
  .setEmail("muhammad@example.com")
  .setAge(30);
```

This style is called a fluent interface.

### 🖆 Advantages

* Makes complex construction easier to understand.
* Separates construction from the resulting object.
* Supports optional configuration.
* Allows validation before returning the object.
* Avoids constructors with many positional parameters.

### 🖆 Disadvantages

* Requires additional builder code.
* Can be unnecessary for simple objects.
* Mutable builders require careful handling.
* Shared builder instances can cause state leakage.

### 🖆 When to Use

Use Builder when:

* Objects have many optional properties.
* Construction involves multiple steps.
* Different representations share a construction process.
* Construction requires validation.
* Readability is important for complex configuration.

For simple data objects, object literals or parameter objects may be sufficient.

# 🗁 Prototype Pattern

### 🖆 Intent

Prototype creates new objects by cloning existing objects rather than constructing them from scratch.

It is useful when object creation is expensive or when an application needs to create configured copies of existing objects.

### 🖆 Problem

Suppose an application creates report templates with many configuration properties.

Repeatedly initializing every property can be unnecessary.

A configured prototype can be copied and adjusted.

### 🖆 Solution

```typescript
interface Prototype<T> {
  clone(): T;
}

class ReportTemplate implements Prototype<ReportTemplate> {
  constructor(
    public title: string,
    public columns: string[],
    public settings: {
      pageSize: string;
      orientation: string;
    }
  ) {}

  clone(): ReportTemplate {
    return new ReportTemplate(
      this.title,
      [...this.columns],
      { ...this.settings }
    );
  }
}
```

Usage:

```typescript
const original = new ReportTemplate(
  "Monthly Report",
  ["Date", "Revenue", "Expenses"],
  {
    pageSize: "A4",
    orientation: "portrait"
  }
);

const copy = original.clone();

copy.title = "Quarterly Report";
copy.columns.push("Profit");
```

The copy can be modified without changing the original's array or settings object.

### 🖆 Shallow Copy and Deep Copy

Understanding cloning depth is essential.

A shallow copy duplicates the outer object but preserves references to nested objects.

A deep copy duplicates nested structures as well, subject to the types and semantics being copied.

Example of a shallow copy:

```typescript
const original = {
  name: "Report",
  settings: {
    format: "PDF"
  }
};

const copy = { ...original };

copy.settings.format = "HTML";

console.log(original.settings.format);
// HTML
```

The nested `settings` object is shared.

A structured deep copy can be created for supported data types:

```typescript
const deepCopy = structuredClone(original);

deepCopy.settings.format = "CSV";

console.log(original.settings.format);
// HTML
```

`structuredClone` supports many built-in data types, but it does not preserve every JavaScript object behavior, such as custom prototype chains or function properties.

For complex domain objects, define cloning behavior explicitly.

### 🖆 Structure

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone()
    }

    class ReportTemplate {
        +title
        +columns
        +settings
        +clone()
    }

    Prototype <|.. ReportTemplate
```

### 🖆 Advantages

* Reduces repeated initialization.
* Supports creation from configured templates.
* Can be useful when construction is expensive.
* Allows runtime variation of copied objects.

### 🖆 Disadvantages

* Deep cloning can be complicated.
* Circular references require special handling.
* Shared mutable references can cause bugs.
* Cloning may be inappropriate for objects containing external resources.

### 🖆 When to Use

Use Prototype when:

* Creating an object from an existing configured instance is useful.
* Object initialization is expensive.
* Applications need templates or predefined configurations.
* Cloning behavior can be defined safely.

# 🗁 Singleton Pattern

### 🖆 Intent

Singleton ensures that a class has one controlled instance and provides a shared access point to it.

### 🖆 Problem

Some application components may require shared coordination or shared configuration.

Examples include:

* A process-wide configuration manager.
* A registry with controlled initialization.
* A process-wide resource coordinator.

Creating multiple independent instances may cause inconsistent state or duplicated resource management.

### 🖆 Solution

A class can control its own instance creation.

```typescript
class ApplicationConfig {
  private static instance: ApplicationConfig;

  private constructor() {}

  static getInstance(): ApplicationConfig {
    if (!ApplicationConfig.instance) {
      ApplicationConfig.instance =
        new ApplicationConfig();
    }

    return ApplicationConfig.instance;
  }
}
```

Usage:

```typescript
const configA = ApplicationConfig.getInstance();
const configB = ApplicationConfig.getInstance();

console.log(configA === configB);
// true
```

The private constructor prevents external code from creating instances directly.

### 🖆 Structure

```mermaid
classDiagram
    class ApplicationConfig {
        -instance ApplicationConfig$
        -constructor()
        +getInstance() ApplicationConfig$
    }
```

### 🖆 Advantages

* Controls instance creation.
* Provides a shared access point.
* Can coordinate shared process-level resources.
* Prevents accidental creation of multiple instances through the class interface.

### 🖆 Disadvantages

* Introduces global shared state.
* Can make unit testing harder.
* Creates hidden dependencies.
* Can complicate parallel tests.
* May create concurrency problems in environments with multiple execution threads.
* Can encourage excessive coupling.

### 🖆 Singleton in TypeScript Modules

JavaScript and TypeScript modules are cached within a module-loading context.

A module can export one shared object without implementing a Singleton class.

```typescript
class Configuration {
  readonly environment: string;

  constructor(environment: string) {
    this.environment = environment;
  }
}

export const configuration = new Configuration(
  process.env.NODE_ENV ?? "development"
);
```

Consumers import the same exported object within that module-loading context.

This is often simpler than a class-based Singleton.

### 🖆 When to Use

Use Singleton cautiously when:

* A single process-wide instance is a genuine requirement.
* Instance creation needs explicit control.
* The shared object's lifecycle is well understood.
* Testing and concurrency implications have been considered.

Do not use Singleton simply because a service is used by many classes. Dependency injection can provide a shared instance while keeping dependencies explicit.

# 🗁 Comparison of Creational Patterns

| Pattern | Main Concern | Typical Use Case |
|---|---|---|
| Factory Method | Delegate product creation to creator implementations. | Provider-specific object creation. |
| Abstract Factory | Create related product families. | Platform-specific UI components. |
| Builder | Construct complex objects step by step. | Complex configuration objects. |
| Prototype | Create objects by cloning existing instances. | Configured templates. |
| Singleton | Control access to a shared instance. | Process-wide shared resources. |

# 🗁 Choosing a Creational Pattern

Use the following decision guide as a starting point.

```mermaid
flowchart TD
    A[Object Creation Problem] --> B{Need related product families?}
    B -->|Yes| C[Abstract Factory]
    B -->|No| D{Need subclass-controlled creation?}
    D -->|Yes| E[Factory Method]
    D -->|No| F{Complex step-by-step construction?}
    F -->|Yes| G[Builder]
    F -->|No| H{Create from existing configured object?}
    H -->|Yes| I[Prototype]
    H -->|No| J{Require controlled shared instance?}
    J -->|Yes| K[Consider Singleton]
    J -->|No| L[Use Direct Construction]
```

This is a simplified selection guide. Real design decisions depend on the problem's constraints and the consequences of each approach.

# 🗁 Practical Exercises

### 🖆 Exercise: Payment Factory

Build a payment creation system supporting:

* Stripe.
* PayPal.
* A simulated payment provider.

Requirements:

* Define a common payment contract.
* Create provider-specific implementations.
* Centralize creation.
* Test that each implementation satisfies the contract.

### 🖆 Exercise: UI Abstract Factory

Build a UI component system supporting two themes:

* Light theme.
* Dark theme.

Each theme must create compatible:

* Buttons.
* Input fields.
* Dialogs.

The application should switch themes by changing the factory.

### 🖆 Exercise: Query Builder

Create a SQL query builder supporting:

* SELECT columns.
* FROM table.
* WHERE conditions.
* ORDER BY.
* LIMIT.

Example usage:

```typescript
const query = new QueryBuilder()
  .select(["id", "name"])
  .from("users")
  .where("active = true")
  .orderBy("name")
  .limit(10)
  .build();
```

The output should be:

```sql
SELECT id, name
FROM users
WHERE active = true
ORDER BY name
LIMIT 10;
```

For a real implementation, use parameterized values rather than directly concatenating untrusted input into SQL.

### 🖆 Exercise: Prototype Configuration

Create a report configuration prototype that supports:

* Cloning.
* Changing report titles.
* Adding columns.
* Modifying export settings.

Verify that changing a clone does not unexpectedly modify the original.

### 🖆 Exercise: Singleton Evaluation

Implement a configuration manager using:

1. A class-based Singleton.
2. A module-level exported instance.
3. A dependency-injected shared instance.

Compare their testability, lifecycle management, and coupling.

# 🗁 Knowledge Check

### 🖆 Questions

1. What problem do creational patterns solve?
2. How does Factory Method differ from Abstract Factory?
3. When is Builder preferable to a constructor with many parameters?
4. What is the difference between shallow and deep cloning?
5. Why can Prototype be useful for expensive object initialization?
6. What is the main responsibility of Singleton?
7. Why can Singleton make testing difficult?
8. How does dependency injection provide shared instances without requiring Singleton?
9. When should direct object construction be preferred?
10. Can creational patterns be combined?

### 🖆 Suggested Answers

1. They organize and control object creation while reducing unnecessary coupling.
2. Factory Method delegates creation of a product to creator implementations; Abstract Factory creates families of related products.
3. When construction involves multiple configuration steps or many optional properties.
4. Shallow cloning copies the outer object while sharing nested references; deep cloning duplicates supported nested structures.
5. It can reuse an existing configured object instead of repeating expensive initialization.
6. Controlling instance creation and providing a shared access point.
7. Global state and hidden dependencies can make tests difficult to isolate.
8. A dependency injection container or composition root can create one instance and provide it to multiple consumers.
9. When object creation is simple, stable, and does not need additional abstraction.
10. Yes, when each pattern addresses a distinct creation concern.

# 🗁 Key Takeaways

* Creational patterns organize how objects are created.
* Factory Method delegates product creation to creator implementations.
* Abstract Factory creates compatible families of related objects.
* Builder constructs complex objects through explicit steps.
* Prototype creates new objects from existing instances.
* Singleton controls access to a shared instance.
* Shallow and deep cloning have different reference-sharing behavior.
* Dependency injection can provide shared instances without global Singleton access.
* Every creational pattern introduces trade-offs.
* Direct construction is often the best choice for simple objects.
