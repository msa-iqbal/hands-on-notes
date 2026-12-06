# SOLID Practical Examples

The SOLID principles become most useful when they are applied together to solve real software design problems.

Rather than treating each principle as an isolated rule, this document demonstrates how to combine them when designing maintainable applications.

We will use practical examples involving:

* E-commerce order processing
* Payment handling
* Notification delivery
* File storage
* User management
* Automated testing

The examples use TypeScript because its interfaces, types, and dependency injection patterns make architectural boundaries easier to demonstrate.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Recognize SOLID violations in application code.
* Refactor classes with multiple responsibilities.
* Extend behavior without repeatedly modifying stable code.
* Design implementations that respect behavioral contracts.
* Split large interfaces into focused contracts.
* Depend on abstractions instead of concrete infrastructure.
* Apply SOLID without introducing unnecessary complexity.

# 🗁 E-Commerce Order Processing

Consider an application that processes customer orders.

An order-processing service must:

1. Validate an order.
2. Calculate its total.
3. Process payment.
4. Save the order.
5. Send a confirmation notification.

A straightforward implementation might combine all these responsibilities into one class.

### 🖆 Initial Implementation

```typescript
class OrderService {
  async process(order: Order): Promise<void> {
    if (order.items.length === 0) {
      throw new Error("Order cannot be empty");
    }

    const total = order.items.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0
    );

    const response = await fetch(
      "https://payment.example.com/charge",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          amount: total,
          customerId: order.customerId
        })
      }
    );

    if (!response.ok) {
      throw new Error("Payment failed");
    }

    await database.orders.insert({
      ...order,
      total
    });

    await emailClient.send({
      to: order.customerEmail,
      subject: "Order confirmation",
      body: `Your order total is ${total}`
    });
  }
}
```

This implementation has several design problems:

* Validation, pricing, payment, persistence, and notification are combined.
* Changing the payment provider requires modifying the service.
* Replacing the database affects the same class.
* Testing the order workflow requires several external dependencies.
* Adding another notification channel increases complexity.

These problems indicate violations of several SOLID principles.

### 🖆 Step 1: Apply Single Responsibility Principle

Separate responsibilities into focused components.

```typescript
class OrderValidator {
  validate(order: Order): void {
    if (order.items.length === 0) {
      throw new Error("Order cannot be empty");
    }

    for (const item of order.items) {
      if (item.quantity <= 0 || item.price < 0) {
        throw new Error("Invalid order item");
      }
    }
  }
}

class OrderCalculator {
  calculate(order: Order): number {
    return order.items.reduce(
      (total, item) =>
        total + item.price * item.quantity,
      0
    );
  }
}
```

The payment, persistence, and notification responsibilities should also have dedicated components.

```typescript
interface PaymentGateway {
  charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult>;
}

interface OrderRepository {
  save(order: Order, total: number): Promise<void>;
}

interface NotificationService {
  sendOrderConfirmation(
    email: string,
    total: number
  ): Promise<void>;
}
```

Each component now has a focused responsibility and a clearer reason to change.

### 🖆 Step 2: Apply Open-Closed Principle

Different payment providers may have different implementations.

Instead of embedding provider-specific logic inside the order service, define a stable payment contract.

```typescript
class StripePaymentGateway
  implements PaymentGateway {

  async charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult> {
    // Stripe-specific API integration.
    return {
      successful: true,
      transactionId: "stripe-transaction"
    };
  }
}

class PayPalPaymentGateway
  implements PaymentGateway {

  async charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult> {
    // PayPal-specific API integration.
    return {
      successful: true,
      transactionId: "paypal-transaction"
    };
  }
}
```

The order-processing workflow does not need to know which provider performs the payment.

Adding another provider requires a new implementation rather than rewriting the workflow.

### 🖆 Step 3: Apply Liskov Substitution Principle

Every payment gateway must honor the behavior promised by `PaymentGateway`.

A valid implementation should:

* Accept valid customer identifiers and amounts.
* Follow the declared asynchronous contract.
* Return a meaningful payment result.
* Report payment failures consistently.
* Avoid silently claiming that an unsuccessful payment succeeded.

For example, this implementation violates the expected contract:

```typescript
class FakePaymentGateway
  implements PaymentGateway {

  async charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult> {
    return {
      successful: true,
      transactionId: "fake-success"
    };
  }
}
```

If this implementation is used in production, it reports successful payments without processing them.

A test double can legitimately simulate success in tests, but its intended scope must be explicit. It must not be treated as a real payment provider.

The important point is that matching a TypeScript interface is not sufficient to establish behavioral substitutability.

### 🖆 Step 4: Apply Interface Segregation Principle

Avoid creating one large interface for every external operation.

For example, this interface combines unrelated capabilities:

```typescript
interface ApplicationInfrastructure {
  chargePayment(): Promise<void>;
  saveOrder(): Promise<void>;
  sendEmail(): Promise<void>;
  uploadFile(): Promise<void>;
  createUser(): Promise<void>;
}
```

An order repository does not need file-upload or user-management capabilities.

Use focused interfaces instead:

```typescript
interface PaymentGateway {
  charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult>;
}

interface OrderRepository {
  save(order: Order, total: number): Promise<void>;
}

interface NotificationService {
  sendOrderConfirmation(
    email: string,
    total: number
  ): Promise<void>;
}
```

Each consumer depends only on the operations it needs.

### 🖆 Step 5: Apply Dependency Inversion Principle

The high-level order workflow should depend on abstractions, not infrastructure implementations.

```typescript
class OrderProcessor {
  constructor(
    private readonly validator: OrderValidator,
    private readonly calculator: OrderCalculator,
    private readonly paymentGateway: PaymentGateway,
    private readonly repository: OrderRepository,
    private readonly notifier: NotificationService
  ) {}

  async process(order: Order): Promise<void> {
    this.validator.validate(order);

    const total = this.calculator.calculate(order);

    const payment = await this.paymentGateway.charge(
      order.customerId,
      total
    );

    if (!payment.successful) {
      throw new Error("Payment was unsuccessful");
    }

    await this.repository.save(order, total);

    await this.notifier.sendOrderConfirmation(
      order.customerEmail,
      total
    );
  }
}
```

The processor knows the contracts required to complete an order. It does not know the details of Stripe, PayPal, PostgreSQL, or an email provider.

This is dependency inversion.

Dependency injection is the mechanism used to provide the concrete implementations.

### 🖆 Complete Order-Processing Architecture

```mermaid
flowchart TD
    A[Order Request] --> B[Order Processor]
    B --> C[Order Validator]
    B --> D[Order Calculator]
    B --> E[Payment Gateway]
    B --> F[Order Repository]
    B --> G[Notification Service]

    E --> H[Stripe or PayPal]
    F --> I[Database]
    G --> J[Email Provider]
```

The application workflow depends on abstractions. Infrastructure adapters implement those abstractions.

# 🗁 Notification System

A notification system may deliver messages through email, SMS, and push notifications.

### 🖆 Initial Implementation

```typescript
class NotificationManager {
  send(
    channel: string,
    message: string
  ): void {
    if (channel === "email") {
      console.log("Sending email:", message);
    } else if (channel === "sms") {
      console.log("Sending SMS:", message);
    } else if (channel === "push") {
      console.log("Sending push notification:", message);
    }
  }
}
```

This design has several weaknesses:

* Every new channel modifies the same class.
* Channel-specific behavior is mixed together.
* The string parameter permits invalid values.
* Testing individual channels is difficult.

### 🖆 Refactor Using SOLID

Define a focused notification contract.

```typescript
interface NotificationChannel {
  send(
    recipient: string,
    message: string
  ): Promise<void>;
}
```

Implement separate channels.

```typescript
class EmailChannel implements NotificationChannel {
  async send(
    recipient: string,
    message: string
  ): Promise<void> {
    console.log(`Email to ${recipient}: ${message}`);
  }
}

class SmsChannel implements NotificationChannel {
  async send(
    recipient: string,
    message: string
  ): Promise<void> {
    console.log(`SMS to ${recipient}: ${message}`);
  }
}

class PushChannel implements NotificationChannel {
  async send(
    recipient: string,
    message: string
  ): Promise<void> {
    console.log(`Push to ${recipient}: ${message}`);
  }
}
```

Create a service that depends on the abstraction.

```typescript
class NotificationService {
  constructor(
    private readonly channel: NotificationChannel
  ) {}

  async notify(
    recipient: string,
    message: string
  ): Promise<void> {
    await this.channel.send(recipient, message);
  }
}
```

Usage:

```typescript
const emailService = new NotificationService(
  new EmailChannel()
);

const smsService = new NotificationService(
  new SmsChannel()
);

await emailService.notify(
  "customer@example.com",
  "Your order has shipped."
);

await smsService.notify(
  "+8801700000000",
  "Your order has shipped."
);
```

This design supports additional channels without modifying `NotificationService`.

### 🖆 Supporting Multiple Channels

If the application needs to send notifications through several channels, compose multiple implementations.

```typescript
class MultiChannelNotifier {
  constructor(
    private readonly channels: NotificationChannel[]
  ) {}

  async notifyAll(
    recipient: string,
    message: string
  ): Promise<void> {
    await Promise.all(
      this.channels.map(channel =>
        channel.send(recipient, message)
      )
    );
  }
}
```

In a production system, consider whether one channel failing should fail the entire operation. You may need independent retries, delivery tracking, and partial-failure reporting.

# 🗁 File Storage System

An application may initially store files on a local filesystem and later need cloud storage.

### 🖆 Initial Implementation

```typescript
class FileService {
  async upload(
    filename: string,
    content: Buffer
  ): Promise<void> {
    await localFileSystem.writeFile(
      `/uploads/${filename}`,
      content
    );
  }
}
```

The service is directly coupled to local storage.

Moving to Amazon S3, Azure Blob Storage, or another provider would require modifying its implementation.

### 🖆 Introduce a Storage Abstraction

```typescript
interface FileStorage {
  upload(
    filename: string,
    content: Buffer
  ): Promise<string>;

  delete(filename: string): Promise<void>;

  download(filename: string): Promise<Buffer>;
}
```

Implement local storage:

```typescript
class LocalFileStorage implements FileStorage {
  async upload(
    filename: string,
    content: Buffer
  ): Promise<string> {
    await localFileSystem.writeFile(
      `/uploads/${filename}`,
      content
    );

    return `/uploads/${filename}`;
  }

  async delete(filename: string): Promise<void> {
    await localFileSystem.deleteFile(
      `/uploads/${filename}`
    );
  }

  async download(filename: string): Promise<Buffer> {
    return localFileSystem.readFile(
      `/uploads/${filename}`
    );
  }
}
```

Implement cloud storage:

```typescript
class CloudFileStorage implements FileStorage {
  async upload(
    filename: string,
    content: Buffer
  ): Promise<string> {
    // Upload through a cloud storage SDK.
    return `https://storage.example.com/${filename}`;
  }

  async delete(filename: string): Promise<void> {
    // Delete the cloud object.
  }

  async download(filename: string): Promise<Buffer> {
    // Retrieve and return the cloud object.
    return Buffer.from([]);
  }
}
```

The cloud example shows the contract boundary; its storage operations must be implemented using the chosen provider SDK.

### 🖆 High-Level File Service

```typescript
class FileService {
  constructor(
    private readonly storage: FileStorage
  ) {}

  async uploadFile(
    filename: string,
    content: Buffer
  ): Promise<string> {
    if (!filename.trim()) {
      throw new Error("Filename is required");
    }

    if (content.length === 0) {
      throw new Error("File cannot be empty");
    }

    return this.storage.upload(filename, content);
  }
}
```

The application can now select its storage implementation through configuration or dependency injection.

```typescript
const storage: FileStorage =
  process.env.STORAGE_PROVIDER === "cloud"
    ? new CloudFileStorage()
    : new LocalFileStorage();

const fileService = new FileService(storage);
```

For production systems, also consider file-size limits, content validation, access control, filename normalization, malware scanning, and storage lifecycle policies.

# 🗁 User Management System

User management often becomes difficult when one service handles registration, authentication, profile updates, password recovery, and email delivery.

### 🖆 Initial Implementation

```typescript
class UserManager {
  async register(email: string, password: string) {
    // Validate email.
    // Hash password.
    // Save user.
    // Send welcome email.
  }

  async login(email: string, password: string) {
    // Find user.
    // Verify password.
    // Generate access token.
  }

  async updateProfile(userId: string, name: string) {
    // Find user.
    // Update profile.
    // Save changes.
  }
}
```

This class has multiple responsibilities and becomes difficult to maintain as features grow.

### 🖆 Separate Responsibilities

```typescript
class UserValidator {
  validateEmail(email: string): void {
    if (!email.includes("@")) {
      throw new Error("Invalid email");
    }
  }
}

interface PasswordHasher {
  hash(password: string): Promise<string>;
  verify(
    password: string,
    hash: string
  ): Promise<boolean>;
}

interface UserRepository {
  findByEmail(email: string): Promise<User | null>;
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

interface TokenService {
  createAccessToken(userId: string): Promise<string>;
}
```

Now the authentication service can depend on focused abstractions.

```typescript
class AuthenticationService {
  constructor(
    private readonly users: UserRepository,
    private readonly passwords: PasswordHasher,
    private readonly tokens: TokenService
  ) {}

  async login(
    email: string,
    password: string
  ): Promise<string> {
    const user = await this.users.findByEmail(email);

    if (!user) {
      throw new Error("Invalid credentials");
    }

    const valid = await this.passwords.verify(
      password,
      user.passwordHash
    );

    if (!valid) {
      throw new Error("Invalid credentials");
    }

    return this.tokens.createAccessToken(user.id);
  }
}
```

This design separates authentication workflow from password hashing, persistence, and token generation.

### 🖆 Why This Design Is Better

* Password hashing can be replaced independently.
* The repository can use different database implementations.
* Token generation can be adapted to different identity providers.
* Each dependency can be tested independently.
* The authentication workflow remains focused.

# 🗁 Combining SOLID in a Real Application

SOLID principles reinforce one another.

Consider an order-processing application with the following architecture:

```mermaid
flowchart TD
    A[HTTP Controller] --> B[Order Application Service]

    B --> C[Order Validator]
    B --> D[Order Calculator]
    B --> E[Payment Contract]
    B --> F[Order Repository Contract]
    B --> G[Notification Contract]

    E --> H[Payment Adapter]
    F --> I[Database Adapter]
    G --> J[Notification Adapter]

    H --> K[External Payment Provider]
    I --> L[(Database)]
    J --> M[Email or SMS Provider]
```

The architecture demonstrates several principles:

| Principle | Application |
|---|---|
| Single Responsibility | Controllers, validators, repositories, and adapters have focused responsibilities. |
| Open-Closed | New payment providers can be introduced through new adapters. |
| Liskov Substitution | Each adapter must honor its declared behavioral contract. |
| Interface Segregation | Consumers receive focused interfaces rather than one large interface. |
| Dependency Inversion | Application services depend on contracts instead of infrastructure details. |

# 🗁 Testing SOLID-Based Designs

SOLID makes testing easier because components have smaller responsibilities and explicit dependencies.

### 🖆 Testing Order Calculation

```typescript
describe("OrderCalculator", () => {
  const calculator = new OrderCalculator();

  it("calculates the total correctly", () => {
    const order = {
      customerId: "customer-1",
      customerEmail: "customer@example.com",
      items: [
        { price: 100, quantity: 2 },
        { price: 50, quantity: 3 }
      ]
    };

    expect(calculator.calculate(order)).toBe(350);
  });
});
```

This is a focused unit test. It does not require a database or payment provider.

### 🖆 Testing Order Processing with Test Doubles

```typescript
class FakePaymentGateway implements PaymentGateway {
  async charge(
    customerId: string,
    amount: number
  ): Promise<PaymentResult> {
    return {
      successful: true,
      transactionId: "test-transaction"
    };
  }
}

class FakeOrderRepository implements OrderRepository {
  savedOrders: Order[] = [];

  async save(order: Order, total: number): Promise<void> {
    this.savedOrders.push(order);
  }
}

class FakeNotificationService
  implements NotificationService {

  async sendOrderConfirmation(
    email: string,
    total: number
  ): Promise<void> {
    // Simulate successful notification delivery.
  }
}
```

A test can assemble the processor with these test doubles and verify the workflow without calling external services.

```typescript
describe("OrderProcessor", () => {
  it("processes a valid order", async () => {
    const repository = new FakeOrderRepository();

    const processor = new OrderProcessor(
      new OrderValidator(),
      new OrderCalculator(),
      new FakePaymentGateway(),
      repository,
      new FakeNotificationService()
    );

    const order = {
      customerId: "customer-1",
      customerEmail: "customer@example.com",
      items: [
        { price: 100, quantity: 2 }
      ]
    };

    await processor.process(order);

    expect(repository.savedOrders).toHaveLength(1);
  });
});
```

A complete production test suite should additionally verify:

* Invalid orders are rejected.
* Failed payments prevent order persistence.
* Payment failures are propagated correctly.
* Notification failures are handled according to the business policy.
* Repository failures do not produce false success responses.
* Each payment adapter honors the same behavioral contract.

# 🗁 Common SOLID Implementation Mistakes

### 🖆 Overengineering

Creating an interface for every class does not automatically improve architecture.

Use abstractions when they establish meaningful boundaries, support multiple implementations, or isolate volatile dependencies.

### 🖆 Confusing Dependency Inversion with Dependency Injection

Dependency Inversion is a design principle.

Dependency Injection is a technique for supplying dependencies from outside a class.

A system can use constructor injection without having a well-designed dependency architecture.

### 🖆 Treating Interfaces as Proof of Liskov Substitution

A class may satisfy a TypeScript interface while violating its behavioral expectations.

For example, an implementation could return incorrect results, silently ignore operations, or introduce unexpected side effects.

Behavioral contracts require tests and careful design.

### 🖆 Making Interfaces Too Generic

A generic interface with many unrelated methods can create unnecessary coupling.

Prefer small, purpose-specific contracts.

### 🖆 Applying Open-Closed Principle Everywhere

Not every conditional requires a plugin system or abstraction.

Apply the principle where variation is expected and where extension provides a meaningful maintenance benefit.

### 🖆 Ignoring Business Transactions

An order workflow may involve payment, persistence, and notification.

These operations do not automatically form one atomic transaction.

A production implementation may require:

* Payment authorization and capture strategies.
* Database transactions.
* Idempotency keys.
* Compensation or refund workflows.
* Transactional outbox patterns.
* Retry policies and delivery tracking.

SOLID improves code organization, but it does not replace distributed-systems design.

# 🗁 Practical Exercises

### 🖆 Exercise: Refactor an Invoice Service

Start with this implementation:

```typescript
class InvoiceService {
  async create(invoice: Invoice): Promise<void> {
    // Validate invoice.
    // Calculate tax.
    // Generate PDF.
    // Save invoice.
    // Email customer.
  }
}
```

Refactor it by introducing suitable components and abstractions.

Requirements:

* Separate invoice validation.
* Separate tax calculation.
* Isolate PDF generation.
* Introduce an invoice repository.
* Introduce a notification contract.
* Make the application service depend on abstractions.

### 🖆 Exercise: Add a New Payment Provider

Extend the order-processing example with a new payment provider.

Requirements:

* Implement the existing payment contract.
* Do not modify the order-processing workflow.
* Verify that the implementation honors the payment contract.
* Add tests for success and failure cases.

### 🖆 Exercise: Improve a Notification System

Add a webhook notification channel.

Requirements:

* Implement the existing notification contract.
* Avoid modifying existing channel implementations.
* Support multiple notification channels.
* Define how partial delivery failures are reported.

### 🖆 Exercise: Review an Existing Application

Choose an application you have developed and identify:

* Classes with multiple responsibilities.
* Concrete infrastructure dependencies inside business logic.
* Interfaces containing unrelated methods.
* Implementations that violate expected behavioral contracts.
* Areas where new features require modifying stable code.

Propose a small refactoring that improves one or more of these areas without unnecessarily increasing complexity.

# 🗁 SOLID Review Checklist

### 🖆 Single Responsibility

* [ ] Does each class have a focused responsibility?
* [ ] Does each module have a clear purpose?
* [ ] Are unrelated operations separated?

### 🖆 Open-Closed

* [ ] Can expected variations be introduced through extensions?
* [ ] Are stable workflows protected from provider-specific changes?
* [ ] Are abstractions justified by real variation?

### 🖆 Liskov Substitution

* [ ] Do implementations honor their contracts?
* [ ] Are preconditions and postconditions compatible?
* [ ] Are errors and side effects consistent with expectations?
* [ ] Are behavioral tests available?

### 🖆 Interface Segregation

* [ ] Are interfaces focused?
* [ ] Do consumers depend only on methods they need?
* [ ] Are unrelated capabilities separated?

### 🖆 Dependency Inversion

* [ ] Does business logic depend on abstractions?
* [ ] Are infrastructure details isolated?
* [ ] Are dependencies supplied externally?
* [ ] Can important components be tested independently?

# 🗁 Knowledge Check

### 🖆 Questions

1. Why should an order-processing service not directly implement payment, database, and notification operations?
2. How does a payment interface support the Open-Closed Principle?
3. Why is implementing a TypeScript interface not enough to guarantee Liskov Substitution?
4. What problem does Interface Segregation solve?
5. What is the difference between Dependency Inversion and Dependency Injection?
6. Why should a notification service depend on a notification contract?
7. When can introducing additional abstractions become overengineering?
8. Why might a payment failure require a different workflow from a notification failure?

### 🖆 Suggested Answers

1. Combining unrelated responsibilities increases coupling and makes changes and testing harder.
2. New payment providers can implement the existing contract without changing the order-processing workflow.
3. Structural compatibility does not guarantee correct behavior or compliance with behavioral expectations.
4. It prevents consumers from depending on operations they do not need.
5. Dependency Inversion is a design principle; Dependency Injection is a way of supplying dependencies.
6. It allows the implementation to change without changing the notification workflow.
7. When abstractions do not isolate meaningful variation, reduce coupling, or provide another practical benefit.
8. A failed payment may require stopping order processing, while a failed notification may be handled through retries or asynchronous delivery.

# 🗁 Key Takeaways

* SOLID principles work together to improve software design.
* Single Responsibility separates unrelated reasons for change.
* Open-Closed supports extension without repeatedly modifying stable workflows.
* Liskov Substitution requires behavioral compatibility, not merely matching method signatures.
* Interface Segregation keeps contracts focused.
* Dependency Inversion separates business policy from infrastructure details.
* Dependency Injection provides implementations to consumers.
* Automated tests help verify both individual responsibilities and behavioral contracts.
* SOLID should improve maintainability without creating unnecessary abstractions.
* Real-world workflows still require careful handling of transactions, retries, failures, and consistency.
