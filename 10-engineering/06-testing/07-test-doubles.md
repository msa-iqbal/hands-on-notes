# Test Doubles

A **test double** is a replacement for a real dependency used during testing. It provides controlled behavior so that a test can focus on the component under examination without relying on external systems or unpredictable conditions.

Test doubles are useful when working with dependencies such as:

* Databases and repositories
* HTTP clients and external APIs
* Payment gateways
* File systems
* Message queues
* Email and notification services
* System clocks and random number generators

For example, a payment service might depend on an external payment gateway. Calling the real gateway during every unit test would introduce network dependencies, execution costs, and unpredictable responses.

A test double allows the test to simulate the gateway's behavior without making an actual payment.

# 🗁 Why Test Doubles Matter

Test doubles help create tests that are isolated, deterministic, fast, and repeatable.

**Isolation**

A test can focus on one component without requiring all its dependencies to be operational.

**Deterministic behavior**

The test controls dependency responses instead of depending on external conditions.

**Failure simulation**

Tests can simulate network errors, timeouts, unavailable services, and other failure scenarios.

**Reduced execution cost**

Tests avoid unnecessary database connections, API calls, and external service usage.

**Improved test coverage**

Developers can exercise exceptional and unusual scenarios that might be difficult to reproduce using real dependencies.

# 🗁 Five Common Types of Test Doubles

A commonly used classification identifies five types:

* Dummy
* Stub
* Fake
* Spy
* Mock

These terms come from established test-double terminology, although some testing frameworks and communities use them somewhat differently. This document uses the distinctions described below.

# 🗁 Dummy Objects

A **dummy** is an object or value passed to a component because its interface requires an argument, but the test does not use that argument.

A dummy does not need meaningful behavior.

Example:

```typescript
interface Logger {
  info(message: string): void;
}

function calculateTotal(
  price: number,
  quantity: number,
  logger: Logger
): number {
  return price * quantity;
}

const dummyLogger: Logger = {
  info() {
    // Intentionally unused.
  },
};

const total = calculateTotal(100, 3, dummyLogger);

console.log(total); // 300
```

The logger exists only to satisfy the function's dependency contract.

**When to use:**

* An argument is required but irrelevant to the test.
* A dependency is part of an interface but is not exercised.
* A lightweight placeholder is sufficient.

# 🗁 Stubs

A **stub** provides predefined responses to calls made by the component under test.

It controls indirect inputs so that the test can verify the component's behavior under specific conditions.

Example:

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
}

interface User {
  id: string;
  name: string;
}

class UserService {
  constructor(private repository: UserRepository) {}

  async getUserName(id: string): Promise<string> {
    const user = await this.repository.findById(id);

    if (!user) {
      throw new Error("User not found");
    }

    return user.name;
  }
}

const stubRepository: UserRepository = {
  async findById(id) {
    if (id === "user-1") {
      return {
        id: "user-1",
        name: "Alex",
      };
    }

    return null;
  },
};

const service = new UserService(stubRepository);

console.log(await service.getUserName("user-1"));
// Alex
```

The stub returns predetermined data without accessing a real database.

**When to use:**

* A component needs specific dependency responses.
* You want to test success and failure scenarios.
* External behavior should remain predictable.

# 🗁 Fakes

A **fake** is a simplified but functional implementation of a dependency.

Unlike a stub, a fake can implement meaningful behavior and maintain state. It is not intended to reproduce every feature or operational characteristic of the production implementation.

Example:

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

interface User {
  id: string;
  name: string;
}

class InMemoryUserRepository implements UserRepository {
  private users = new Map<string, User>();

  async findById(id: string): Promise<User | null> {
    return this.users.get(id) ?? null;
  }

  async save(user: User): Promise<void> {
    this.users.set(user.id, user);
  }
}
```

A test can use the fake repository:

```typescript
const repository = new InMemoryUserRepository();

await repository.save({
  id: "user-1",
  name: "Alex",
});

const user = await repository.findById("user-1");

console.log(user);
// { id: "user-1", name: "Alex" }
```

The fake repository provides working storage behavior without requiring a database server.

**When to use:**

* A simplified implementation is sufficient.
* Tests need realistic stateful behavior.
* A real dependency would be expensive or inconvenient.
* Several tests need a reusable in-memory implementation.

**Important:** A fake should preserve the relevant behavioral contract of the real implementation. If the real repository enforces uniqueness or sorting, the fake should implement those behaviors when the tests depend on them.

# 🗁 Spies

A **spy** records information about calls made to a dependency or function.

It can help verify:

* Whether a function was called.
* How many times it was called.
* Which arguments were passed.
* In which order calls occurred.

Example:

```typescript
interface EmailSender {
  send(to: string, subject: string): Promise<void>;
}

class EmailService {
  constructor(private sender: EmailSender) {}

  async sendWelcomeEmail(email: string): Promise<void> {
    await this.sender.send(
      email,
      "Welcome to our platform"
    );
  }
}

const calls: Array<{
  to: string;
  subject: string;
}> = [];

const spyEmailSender: EmailSender = {
  async send(to, subject) {
    calls.push({ to, subject });
  },
};

const service = new EmailService(spyEmailSender);

await service.sendWelcomeEmail("alex@example.com");

console.log(calls);
```

Expected recorded call:

```typescript
[
  {
    to: "alex@example.com",
    subject: "Welcome to our platform",
  },
]
```

The spy records the interaction without sending an actual email.

**When to use:**

* You need to observe interactions.
* You want to inspect arguments passed to dependencies.
* You need to verify call counts or ordering.
* You want to observe behavior while retaining a controlled implementation.

# 🗁 Mocks

A **mock** is a test double configured with expected interactions.

A mock can specify expectations such as:

* A particular method must be called.
* A method must receive specific arguments.
* A method must be called a particular number of times.
* Certain interactions must occur in a defined order.

Conceptual example:

```typescript
const paymentGateway = createMockPaymentGateway({
  expectedCalls: [
    {
      method: "charge",
      arguments: ["order-123", 500],
      times: 1,
    },
  ],
});
```

The example is illustrative rather than an API from a particular testing framework.

A mock is useful when an interaction itself is part of the behavior being tested.

For example, a payment service should invoke the payment gateway with the correct order identifier and amount.

**When to use:**

* A specific interaction is an explicit requirement.
* You need to verify collaboration between components.
* Calling a dependency incorrectly would violate the component's contract.

Detailed mock configuration, expectations, and framework APIs are covered in the next document, `08-mocking.md`.

# 🗁 Comparison of Test Double Types

| Type | Primary purpose | Typical behavior |
|---|---|---|
| Dummy | Satisfy an unused dependency | No meaningful behavior |
| Stub | Control indirect inputs | Returns predefined responses |
| Fake | Provide simplified functionality | Implements working behavior |
| Spy | Observe interactions | Records calls and arguments |
| Mock | Verify expected interactions | Enforces configured expectations |

A useful distinction:

* Stubs primarily control what a dependency returns.
* Spies primarily record what happens.
* Mocks primarily verify expected interactions.
* Fakes provide simplified working implementations.
* Dummies simply fill a required dependency position.

Some tools combine these capabilities. For example, a framework may create a stub that also records calls.

# 🗁 Test Doubles in a Service Architecture

Consider an order service that depends on a repository, payment gateway, and notification service.

```mermaid
flowchart TD
    A[Order Service] --> B[Order Repository]
    A --> C[Payment Gateway]
    A --> D[Notification Service]

    B --> E[Database]
    C --> F[External Payment API]
    D --> G[Email Provider]

    H[Test Suite] --> A
    H -.-> I[Repository Fake]
    H -.-> J[Payment Stub]
    H -.-> K[Notification Spy]

    I -.-> B
    J -.-> C
    K -.-> D
```

During a unit test:

* The repository can be replaced with an in-memory fake.
* The payment gateway can be replaced with a stub.
* The notification service can be replaced with a spy.

This allows the order service to be tested without connecting to a database, charging a real payment method, or sending an actual notification.

# 🗁 Dependency Injection and Test Seams

A **test seam** is a point in a program where behavior can be replaced or controlled during testing without changing the component's core logic.

Dependency injection is one of the most effective ways to create test seams.

Example:

```typescript
interface PaymentGateway {
  charge(orderId: string, amount: number): Promise<boolean>;
}

class CheckoutService {
  constructor(
    private paymentGateway: PaymentGateway
  ) {}

  async checkout(
    orderId: string,
    amount: number
  ): Promise<void> {
    const successful = await this.paymentGateway.charge(
      orderId,
      amount
    );

    if (!successful) {
      throw new Error("Payment failed");
    }
  }
}
```

Production code can inject a real payment gateway:

```typescript
const checkout = new CheckoutService(
  productionPaymentGateway
);
```

A test can inject a controlled stub:

```typescript
const successfulPaymentStub: PaymentGateway = {
  async charge() {
    return true;
  },
};

const checkout = new CheckoutService(
  successfulPaymentStub
);
```

The service does not need to know whether it is using a real implementation or a test double.

**Prefer explicit dependency injection over extensive global monkeypatching.** Global replacement of functions, modules, or shared state can create hidden dependencies and make tests interfere with one another.

# 🗁 Testing Asynchronous Dependencies

Modern applications frequently depend on asynchronous operations.

Examples include:

* Database queries.
* HTTP requests.
* File operations.
* Message publishing.
* Payment processing.

Test doubles should reproduce the asynchronous interface of the real dependency.

Example:

```typescript
interface ProductRepository {
  findById(id: string): Promise<Product | null>;
}

interface Product {
  id: string;
  price: number;
}

const successfulStub: ProductRepository = {
  async findById() {
    return {
      id: "product-1",
      price: 250,
    };
  },
};

const failingStub: ProductRepository = {
  async findById() {
    throw new Error("Database unavailable");
  },
};
```

Both implementations return promises, matching the production contract.

When testing asynchronous behavior:

* Await the operation under test.
* Simulate rejected promises when testing failures.
* Avoid arbitrary delays when deterministic synchronization is possible.
* Verify that errors are propagated or handled correctly.
* Ensure that asynchronous work finishes before the test completes.

# 🗁 Simulating Common Failure Scenarios

Test doubles are especially useful for testing conditions that are difficult to reproduce consistently.

| Scenario | Suitable test double behavior |
|---|---|
| Database record missing | Stub returns `null` |
| Database unavailable | Stub rejects with an error |
| Payment declined | Payment stub returns `false` |
| Network timeout | HTTP stub simulates a timeout |
| Email delivery | Spy records the attempted send |
| File not found | Stub rejects with a file-system error |
| Repository persistence | Fake stores data in memory |

Example of a simulated payment failure:

```typescript
const declinedPayment: PaymentGateway = {
  async charge() {
    return false;
  },
};

const checkout = new CheckoutService(declinedPayment);

try {
  await checkout.checkout("order-123", 500);
} catch (error) {
  console.log((error as Error).message);
  // Payment failed
}
```

This test exercises failure handling without communicating with a real payment provider.

# 🗁 Test Doubles vs Real Dependencies

Test doubles and real dependencies serve different purposes.

| Consideration | Test double | Real dependency |
|---|---|---|
| Execution speed | Usually fast | May be slower |
| Isolation | High | Depends on environment |
| Predictability | Controlled | May vary |
| External infrastructure | Usually unnecessary | Often required |
| Real integration behavior | Limited | Can be verified |
| Failure simulation | Easy to control | May be difficult |

Do not replace every dependency with a test double.

A unit test should isolate the component's behavior. An integration test should verify that real components work together at an important boundary.

For example:

* Use a repository fake to test business logic.
* Use a real test database to verify SQL queries and repository integration.
* Use a controlled payment gateway double to test checkout behavior.
* Use a payment provider's sandbox or contract-testing environment to verify external integration behavior.

# 🗁 Choosing the Right Test Double

Choose the simplest test double that supports the behavior being tested.

| Testing requirement | Recommended choice |
|---|---|
| An unused parameter is required | Dummy |
| A dependency must return specific data | Stub |
| A simplified stateful implementation is needed | Fake |
| Calls and arguments must be recorded | Spy |
| Expected interactions must be enforced | Mock |

A practical decision process:

```mermaid
flowchart TD
    A[Identify the dependency] --> B{Is the dependency used?}
    B -->|No| C[Use a Dummy]
    B -->|Yes| D{Need simplified working behavior?}
    D -->|Yes| E[Use a Fake]
    D -->|No| F{Need predefined responses?}
    F -->|Yes| G[Use a Stub]
    F -->|No| H{Need to observe calls?}
    H -->|Yes| I[Use a Spy]
    H -->|No| J{Must enforce interaction expectations?}
    J -->|Yes| K[Use a Mock]
    J -->|No| L[Reconsider whether a double is necessary]
```

This is a practical selection guide, not a strict taxonomy. A single test double may provide more than one capability.

# 🗁 Best Practices

**Keep test doubles simple**

A test double should support the behavior needed by the test, not reproduce an entire external system.

**Preserve dependency contracts**

Method names, argument types, return types, error behavior, and relevant semantics should match the production interface.

**Use realistic fake behavior**

An in-memory fake should reproduce important rules that the application relies on.

**Avoid excessive interaction assertions**

Verifying every internal method call can make tests brittle. Prefer assertions about externally observable behavior unless a particular interaction is itself part of the requirement.

**Make test behavior explicit**

A reader should be able to identify what the double returns, records, or simulates.

**Keep doubles isolated**

Avoid shared mutable test-double state that can leak between test cases.

**Use real dependencies at integration boundaries**

Do not rely exclusively on test doubles to prove that database queries, serialization, network protocols, or external integrations work correctly.

**Centralize reusable doubles carefully**

Shared fakes and fixtures can reduce duplication, but avoid creating a large testing framework that is more complicated than the production code.

# 🗁 Common Mistakes

**Using mocks for every dependency**

Excessive interaction-based testing can couple tests to implementation details.

**Creating unrealistic fakes**

A fake that behaves differently from the production implementation can allow incorrect code to pass tests.

**Confusing spies and mocks**

A spy records interactions. A mock additionally establishes expectations about interactions. Some frameworks combine both capabilities, but the conceptual distinction remains useful.

**Ignoring asynchronous behavior**

Returning ordinary values from a double when the production interface returns promises can produce misleading tests.

**Sharing mutable doubles across tests**

State left by one test can affect another test and create order-dependent failures.

**Testing only the double**

A test should validate the component under test, not merely prove that a test double returns its configured value.

**Replacing integration tests with unit tests**

A passing unit test does not prove that real infrastructure and external services work correctly.

# 🗁 Practical Exercise

Build a small inventory service with a repository dependency.

Requirements:

* Create an `InventoryRepository` interface.
* Implement an `InventoryService` that retrieves product stock.
* Create a stub repository that returns a predefined stock quantity.
* Create a fake repository that stores stock quantities in memory.
* Create a spy repository that records calls to `findStock`.
* Test available stock, missing products, and repository failures.

Suggested interface:

```typescript
interface InventoryRepository {
  findStock(productId: string): Promise<number | null>;
}

class InventoryService {
  constructor(
    private repository: InventoryRepository
  ) {}

  async getAvailableStock(
    productId: string
  ): Promise<number> {
    const stock = await this.repository.findStock(productId);

    if (stock === null) {
      throw new Error("Product not found");
    }

    return stock;
  }
}
```

Expected test scenarios:

| Scenario | Expected result |
|---|---|
| Product has 20 units | Returns `20` |
| Product has zero units | Returns `0` |
| Product does not exist | Throws an error |
| Repository fails | Propagates or handles the failure according to the service contract |
| Repository is called | Spy records the product identifier |

# 🗁 Knowledge Check

**What is a test double?**

A replacement dependency used to control or observe behavior during testing.

**Which test double provides predefined responses?**

A stub.

**Which test double provides a simplified working implementation?**

A fake.

**Which test double records function calls and arguments?**

A spy.

**Which test double is configured with expected interactions?**

A mock.

**Why should a fake preserve the real dependency's relevant contract?**

Because unrealistic fake behavior can cause tests to pass even when the production implementation would fail.

**Should every unit test use mocks?**

No. Use the simplest suitable double, and prefer behavior-focused assertions where possible.

# 🗁 Key Takeaways

* Test doubles replace real dependencies during testing.
* Dummies satisfy unused dependency requirements.
* Stubs provide predefined responses.
* Fakes implement simplified working behavior.
* Spies record interactions.
* Mocks verify expected interactions.
* Dependency injection creates clean test seams.
* Asynchronous test doubles should preserve asynchronous contracts.
* Real dependencies remain important for integration testing.
* Test doubles should improve isolation without sacrificing meaningful behavioral fidelity.
