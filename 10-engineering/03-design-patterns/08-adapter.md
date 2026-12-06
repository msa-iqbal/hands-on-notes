# Adapter Pattern

The Adapter pattern is a structural design pattern that allows objects with incompatible interfaces to work together.

It acts as a bridge between a client and an existing component by translating the interface expected by the client into the interface provided by the component.

Adapters are especially useful when integrating:

* Third-party libraries.
* Legacy systems.
* External APIs.
* Different payment providers.
* Database drivers.
* Services with incompatible data formats.

The Adapter pattern allows existing components to be reused without modifying their original implementation.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Explain the purpose of the Adapter pattern.
* Identify interface incompatibility problems.
* Understand object adapters and class adapters.
* Implement adapters using TypeScript.
* Integrate third-party services through adapter interfaces.
* Distinguish Adapter from related structural patterns.
* Apply adapters to real-world application architecture.

# 🗁 What Is the Adapter Pattern?

Suppose an application expects a service with this interface:

```typescript
interface PaymentProcessor {
  pay(amount: number): void;
}
```

However, an external payment library provides a different interface:

```typescript
class ExternalPaymentGateway {
  makePayment(
    amountInCents: number,
    currencyCode: string
  ): void {
    console.log(
      `Payment: ${amountInCents} ${currencyCode}`
    );
  }
}
```

The application cannot directly use the external gateway because its method signature differs from the expected interface.

The Adapter pattern solves this incompatibility by introducing an adapter that translates the application's request into the format required by the external service.

# 🗁 Problem Without Adapter

A client may become tightly coupled to the implementation details of an external dependency.

```typescript
class CheckoutService {
  private gateway = new ExternalPaymentGateway();

  checkout(amount: number): void {
    this.gateway.makePayment(amount * 100, "USD");
  }
}
```

This creates several problems:

* The checkout service depends directly on a concrete gateway.
* Replacing the payment provider requires modifying application code.
* Different providers may expose different interfaces.
* Unit testing becomes more difficult.
* Integration-specific conversion logic spreads throughout the application.

# 🗁 Solution

Introduce an adapter that implements the interface expected by the application and internally delegates to the external service.

```mermaid
flowchart TD
    A[Client] --> B[Target Interface]
    B --> C[Adapter]
    C --> D[Adaptee]
    D --> E[External Service]
```

The client communicates with the target interface. The adapter translates the request and delegates it to the adaptee.

# 🗁 Main Components

### 🖆 Target Interface

Defines the interface expected by the client.

### 🖆 Adaptee

The existing component whose interface is incompatible with the target interface.

### 🖆 Adapter

Implements the target interface and translates requests into the adaptee's interface.

### 🖆 Client

Uses the target interface without needing to understand the adaptee's internal API.

# 🗁 Object Adapter

An object adapter uses composition. It receives an instance of the adaptee and delegates operations to it.

This is the most common approach in TypeScript and JavaScript.

### 🖆 TypeScript Implementation

```typescript
interface PaymentProcessor {
  pay(amount: number): void;
}

class ExternalPaymentGateway {
  makePayment(
    amountInCents: number,
    currencyCode: string
  ): void {
    console.log(
      `Processing ${amountInCents} ${currencyCode}`
    );
  }
}

class PaymentAdapter implements PaymentProcessor {
  constructor(
    private gateway: ExternalPaymentGateway
  ) {}

  pay(amount: number): void {
    if (!Number.isFinite(amount) || amount <= 0) {
      throw new Error("Invalid payment amount");
    }

    const amountInCents = Math.round(amount * 100);

    this.gateway.makePayment(amountInCents, "USD");
  }
}

class CheckoutService {
  constructor(
    private paymentProcessor: PaymentProcessor
  ) {}

  checkout(amount: number): void {
    this.paymentProcessor.pay(amount);
  }
}

const gateway = new ExternalPaymentGateway();
const adapter = new PaymentAdapter(gateway);

const checkout = new CheckoutService(adapter);

checkout.checkout(25.50);
```

### 🖆 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Checkout
    participant Adapter
    participant Gateway

    Client->>Checkout: checkout(25.50)
    Checkout->>Adapter: pay(25.50)
    Adapter->>Adapter: Convert to cents
    Adapter->>Gateway: makePayment(2550, USD)
    Gateway-->>Adapter: Payment result
    Adapter-->>Checkout: Completion
    Checkout-->>Client: Result
```

### 🖆 Benefits

* The checkout service depends on an abstraction.
* The external gateway remains unchanged.
* Conversion logic stays inside the adapter.
* Another provider can be integrated through the same target interface.

# 🗁 Class Adapter

A class adapter uses inheritance to adapt one interface into another.

In languages that support multiple inheritance of classes, a class adapter can inherit from both the target and adaptee types.

TypeScript does not support multiple class inheritance. However, it can use class extension together with interface implementation.

```typescript
interface PaymentProcessor {
  pay(amount: number): void;
}

class LegacyPaymentGateway {
  processPayment(amountInCents: number): void {
    console.log(`Legacy payment: ${amountInCents}`);
  }
}

class LegacyPaymentAdapter
  extends LegacyPaymentGateway
  implements PaymentProcessor
{
  pay(amount: number): void {
    if (!Number.isFinite(amount) || amount <= 0) {
      throw new Error("Invalid payment amount");
    }

    this.processPayment(Math.round(amount * 100));
  }
}

const processor: PaymentProcessor =
  new LegacyPaymentAdapter();

processor.pay(50);
```

### 🖆 Object Adapter vs Class Adapter

| Object Adapter | Class Adapter |
|---|---|
| Uses composition | Uses inheritance |
| Receives an adaptee instance | Extends an adaptee class |
| Can adapt different instances | Tied to a specific inheritance hierarchy |
| More flexible in TypeScript | Requires careful inheritance design |
| Usually preferred | Useful in suitable inheritance-based designs |

# 🗁 Practical Example: Notification Provider

Imagine an application that expects every notification service to expose a common interface.

Different providers may have different method names and parameter structures.

### 🖆 Application Interface

```typescript
interface NotificationService {
  send(
    recipient: string,
    message: string
  ): Promise<void>;
}
```

### 🖆 External Email Provider

```typescript
class ExternalEmailClient {
  async dispatchEmail(
    emailAddress: string,
    subject: string,
    body: string
  ): Promise<void> {
    console.log(
      `Email sent to ${emailAddress}: ${subject} - ${body}`
    );
  }
}
```

### 🖆 Adapter Implementation

```typescript
class EmailNotificationAdapter
  implements NotificationService
{
  constructor(
    private client: ExternalEmailClient
  ) {}

  async send(
    recipient: string,
    message: string
  ): Promise<void> {
    await this.client.dispatchEmail(
      recipient,
      "Application Notification",
      message
    );
  }
}
```

### 🖆 Application Service

```typescript
class UserRegistrationService {
  constructor(
    private notification: NotificationService
  ) {}

  async register(email: string): Promise<void> {
    console.log(`Registering ${email}`);

    await this.notification.send(
      email,
      "Your account has been created."
    );
  }
}

const emailClient = new ExternalEmailClient();

const notificationAdapter =
  new EmailNotificationAdapter(emailClient);

const registrationService =
  new UserRegistrationService(notificationAdapter);

await registrationService.register("user@example.com");
```

The registration service does not need to know which email provider is being used.

A different provider can be integrated by creating another adapter that implements `NotificationService`.

# 🗁 Practical Example: Legacy Data Adapter

Legacy systems often return data in formats that differ from modern application models.

An adapter can transform the legacy response into the domain representation expected by the application.

### 🖆 Legacy Service

```typescript
interface LegacyUserRecord {
  USER_ID: number;
  FULL_NAME: string;
  EMAIL_ADDRESS: string;
}

class LegacyUserService {
  findUser(id: number): LegacyUserRecord | undefined {
    if (id !== 1) {
      return undefined;
    }

    return {
      USER_ID: 1,
      FULL_NAME: "Alice Johnson",
      EMAIL_ADDRESS: "alice@example.com",
    };
  }
}
```

### 🖆 Application Domain Model

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}
```

### 🖆 Adapter

```typescript
interface UserRepository {
  findById(id: number): User | undefined;
}

class LegacyUserAdapter implements UserRepository {
  constructor(
    private legacyService: LegacyUserService
  ) {}

  findById(id: number): User | undefined {
    const record = this.legacyService.findUser(id);

    if (!record) {
      return undefined;
    }

    return {
      id: record.USER_ID,
      name: record.FULL_NAME,
      email: record.EMAIL_ADDRESS,
    };
  }
}
```

### 🖆 Usage

```typescript
const legacyService = new LegacyUserService();

const userRepository =
  new LegacyUserAdapter(legacyService);

const user = userRepository.findById(1);

console.log(user);
```

The domain layer receives a consistent `User` model without depending on legacy field names.

# 🗁 Adapter in Layered and Hexagonal Architecture

The Adapter pattern is particularly useful in architectures that isolate business logic from external infrastructure.

In Hexagonal Architecture, application logic communicates through ports. Adapters implement those ports for external systems.

```mermaid
flowchart TD
    A[HTTP Controller] --> B[Application Service]
    B --> C[Repository Port]
    C --> D[Database Adapter]
    D --> E[(Database)]
    B --> F[Notification Port]
    F --> G[Email Adapter]
    G --> H[Email Provider]
```

### 🖆 Architectural Responsibilities

* **Port:** Defines the interface required by the application.
* **Adapter:** Implements the port using an external technology.
* **Application Service:** Coordinates business operations.
* **Infrastructure:** Provides external resources such as databases and APIs.

An adapter should translate between boundaries. It should not become a place for unrelated business rules.

# 🗁 Adapter and API Integration

External APIs frequently have different naming conventions, response structures, authentication requirements, and error formats.

An adapter can normalize these differences.

For example:

```typescript
interface WeatherProvider {
  getTemperature(city: string): Promise<number>;
}

interface ExternalWeatherResponse {
  temp_celsius: number;
}

class ExternalWeatherClient {
  async fetchWeather(
    cityName: string
  ): Promise<ExternalWeatherResponse> {
    console.log(`Fetching weather for ${cityName}`);

    return {
      temp_celsius: 28,
    };
  }
}

class WeatherAdapter implements WeatherProvider {
  constructor(
    private client: ExternalWeatherClient
  ) {}

  async getTemperature(city: string): Promise<number> {
    const response = await this.client.fetchWeather(city);

    return response.temp_celsius;
  }
}
```

The application uses a stable interface even if the external provider changes its API.

In production integrations, the adapter may also handle:

* Authentication configuration.
* Request and response mapping.
* Error translation.
* Timeout handling.
* Provider-specific pagination.
* Retry policies.
* Data validation.

These concerns should be implemented deliberately rather than allowing the adapter to become an oversized integration service.

# 🗁 Advantages

* Enables incompatible interfaces to work together.
* Reuses existing components without modifying them.
* Reduces coupling to external libraries.
* Centralizes data and interface conversion.
* Supports replacing external providers.
* Improves testability through stable abstractions.
* Helps isolate legacy systems from modern application code.

# 🗁 Disadvantages

* Introduces additional classes or abstraction layers.
* Can add unnecessary complexity for simple integrations.
* Poorly designed adapters may hide important provider-specific behavior.
* Complex transformations can make adapters difficult to maintain.
* An adapter cannot automatically make fundamentally incompatible behaviors equivalent.

# 🗁 When to Use Adapter

Use Adapter when:

* An existing class has the wrong interface for a client.
* Integrating a third-party library.
* Reusing a legacy component.
* Normalizing multiple external service APIs.
* Translating data structures between application layers.
* Replacing an infrastructure dependency without changing business logic.

Avoid Adapter when:

* The existing interface already satisfies the client's requirements.
* A simple function or mapping is sufficient.
* The adapter would merely duplicate an existing abstraction.
* The underlying behavior cannot safely satisfy the target contract.

# 🗁 Adapter vs Related Patterns

### 🖆 Adapter vs Decorator

| Adapter | Decorator |
|---|---|
| Changes an interface | Adds responsibilities |
| Makes incompatible interfaces compatible | Extends existing behavior |
| Focuses on translation | Focuses on enhancement |
| Usually implements a target interface | Usually implements the same interface as the wrapped component |

Example:

* Adapter: Converts a legacy payment API into the application's payment interface.
* Decorator: Adds logging or caching around an existing payment service.

### 🖆 Adapter vs Facade

| Adapter | Facade |
|---|---|
| Converts one interface into another | Provides a simplified interface to a subsystem |
| Focuses on compatibility | Focuses on simplification |
| Often wraps one adaptee | Often coordinates several subsystem components |
| Preserves the target contract | Defines a convenient higher-level contract |

Example:

* Adapter: Converts an external email client into a notification interface.
* Facade: Provides one `checkout()` operation that coordinates inventory, payment, and shipping.

### 🖆 Adapter vs Proxy

| Adapter | Proxy |
|---|---|
| Changes the interface | Controls access to an object |
| Translates requests | Delegates requests while adding access behavior |
| Focuses on compatibility | Focuses on access control or lifecycle behavior |

Example:

* Adapter: Converts an incompatible storage API.
* Proxy: Checks authorization before allowing access to a storage service.

# 🗁 Best Practices

### 🖆 Depend on Target Interfaces

Application services should depend on stable interfaces rather than concrete external libraries.

```typescript
interface Storage {
  save(key: string, value: string): Promise<void>;
}

class ApplicationService {
  constructor(private storage: Storage) {}
}
```

### 🖆 Keep Translation Logic Inside the Adapter

Avoid spreading provider-specific field mappings and method conversions throughout the application.

### 🖆 Preserve Meaningful Error Information

Translate provider errors into application-level errors where appropriate.

Do not silently discard useful error details.

### 🖆 Validate Data at Integration Boundaries

External responses should be validated before being trusted by the application.

TypeScript interfaces alone do not validate runtime API responses.

### 🖆 Keep Adapters Focused

An adapter should translate interfaces and data. Complex business workflows should normally remain in application or domain services.

### 🖆 Test Contract Compatibility

Verify that each adapter fulfills the behavior promised by its target interface.

Test edge cases such as:

* Missing values.
* Invalid input.
* Unexpected response structures.
* External service failures.
* Timeout behavior.
* Unit conversion and rounding.

# 🗁 Common Mistakes

* Putting business logic into an adapter unnecessarily.
* Allowing external provider types to spread throughout the domain layer.
* Assuming TypeScript types validate external JSON responses.
* Converting values without considering precision or units.
* Swallowing errors during translation.
* Creating adapters for interfaces that are already compatible.
* Using inheritance when composition would provide greater flexibility.
* Exposing implementation-specific details through the target interface.

# 🗁 Practical Exercise

### 🖆 Exercise: Build a Payment Provider Adapter

Create an application that supports two payment providers with different APIs.

### 🖆 Requirements

Define a common interface:

```typescript
interface PaymentGateway {
  charge(
    amount: number,
    currency: string
  ): Promise<void>;
}
```

Implement two external providers:

* Provider A accepts amounts in cents.
* Provider B accepts decimal amounts and uses a method named `createTransaction()`.

Create an adapter for each provider.

Build a checkout service that depends only on `PaymentGateway`.

### 🖆 Additional Challenges

* Add input validation.
* Translate provider-specific errors into application errors.
* Write unit tests for both adapters.
* Replace one provider without modifying the checkout service.
* Simulate an external API timeout.
* Document how currency and precision are handled.

# 🗁 Knowledge Check

### 🖆 Questions

1. What problem does the Adapter pattern solve?
2. What is the target interface?
3. What is an adaptee?
4. How does an object adapter differ from a class adapter?
5. Why is composition commonly preferred for adapters in TypeScript?
6. How can Adapter help integrate a legacy system?
7. What is the difference between Adapter and Decorator?
8. What is the difference between Adapter and Facade?
9. Why should external API responses be validated at runtime?
10. Where should provider-specific conversion logic be placed?

### 🖆 Answers

1. It allows incompatible interfaces to work together.
2. The interface expected by the client.
3. The existing component that provides an incompatible interface.
4. An object adapter uses composition, while a class adapter uses inheritance.
5. Composition supports flexible adaptee instances and avoids unnecessary inheritance coupling.
6. It translates the legacy interface and data structures into application-compatible contracts.
7. Adapter changes interface compatibility; Decorator adds responsibilities while preserving the wrapped interface.
8. Adapter translates an interface; Facade simplifies access to a subsystem.
9. TypeScript interfaces do not validate data received at runtime.
10. Inside the adapter, at the integration boundary.

# 🗁 Key Takeaways

* Adapter is a structural design pattern for interface compatibility.
* It allows existing components to work with clients that expect different interfaces.
* Object adapters use composition and are commonly preferred in TypeScript.
* Class adapters use inheritance and are less flexible in many designs.
* Adapters are valuable for integrating external APIs, legacy systems, and third-party libraries.
* They help isolate infrastructure details from application logic.
* Adapter differs from Decorator, Facade, and Proxy in its intent.
* Keep translation logic focused, validate external data, and preserve meaningful errors.
* Use the pattern when it removes real interface incompatibility rather than introducing abstraction without benefit.
