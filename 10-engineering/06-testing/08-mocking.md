# Mocking

**Mocking** is a testing technique in which a dependency is replaced with a controlled test double that allows a test to verify expected interactions.

Mocking is particularly useful when testing components that collaborate with external services, repositories, APIs, message brokers, or other modules.

For example, an order service may need to:

* Retrieve an order from a repository.
* Charge a payment through a payment gateway.
* Publish an order-confirmation event.

A unit test can replace these dependencies with mocks and verify that the service interacts with them correctly.

Mocking helps answer questions such as:

* Was the payment gateway called?
* Was the correct order identifier passed?
* Was the payment attempted exactly once?
* Was an event published after a successful payment?
* Was a notification skipped when payment failed?

# 🗁 Mocking vs Other Test Double Techniques

Mocking is closely related to other test-double techniques, but their purposes differ.

| Technique | Primary purpose |
|---|---|
| Dummy | Satisfy an unused dependency |
| Stub | Control dependency responses |
| Fake | Provide simplified working behavior |
| Spy | Record interactions |
| Mock | Verify expected interactions |

A mock is usually configured with expectations before the component is executed.

A spy generally records what happened so that assertions can be made afterward.

Some testing frameworks combine mocking and spying capabilities.

# 🗁 Why Mocking Is Useful

**Verify collaboration**

Confirm that components communicate with dependencies correctly.

**Control external behavior**

Prevent tests from depending on real APIs, databases, or infrastructure.

**Test exceptional scenarios**

Simulate failures, declined payments, unavailable services, and other conditions.

**Avoid expensive operations**

Prevent actual email delivery, payment processing, or external network requests.

**Verify interaction contracts**

Ensure that a component uses its dependencies according to their expected interfaces.

# 🗁 Basic Mocking Example

Consider a payment gateway:

```typescript
interface PaymentGateway {
  charge(
    orderId: string,
    amount: number
  ): Promise<boolean>;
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

A test double can record the interaction:

```typescript
const calls: Array<{
  orderId: string;
  amount: number;
}> = [];

const paymentMock: PaymentGateway = {
  async charge(orderId, amount) {
    calls.push({ orderId, amount });
    return true;
  },
};

const checkout = new CheckoutService(paymentMock);

await checkout.checkout("order-123", 500);

console.log(calls);
```

The test can verify that the expected payment request was made:

```typescript
console.assert(calls.length === 1);

console.assert(
  calls[0].orderId === "order-123"
);

console.assert(
  calls[0].amount === 500
);
```

This is a lightweight hand-written mock implementation. Dedicated testing frameworks provide APIs for configuring expectations and verifying interactions.

# 🗁 Mocking with Node.js Test Runner

Node.js provides a built-in test runner through the `node:test` module.

Its mocking utilities include `mock.fn()` for creating mock functions.

Example:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

test("checkout charges the correct order", async (t) => {
  const charge = t.mock.fn(async () => true);

  const gateway: PaymentGateway = {
    charge,
  };

  const checkout = new CheckoutService(gateway);

  await checkout.checkout("order-123", 500);

  assert.equal(charge.mock.callCount(), 1);

  assert.deepEqual(
    charge.mock.calls[0].arguments,
    ["order-123", 500]
  );
});
```

The test verifies:

* The payment function was called.
* It was called exactly once.
* The correct arguments were supplied.

Mock APIs and available capabilities can differ across Node.js versions. Use the documentation for the runtime version used by your project.

# 🗁 Mock Function Behavior

A mock function can be configured to return values, resolve promises, reject promises, or execute custom behavior.

**Return a predefined value**

```typescript
const isAvailable = t.mock.fn(() => true);

console.log(isAvailable()); // true
```

**Return different values**

```typescript
let attempts = 0;

const retryableOperation = t.mock.fn(() => {
  attempts++;

  return attempts < 3;
});
```

**Resolve a promise**

```typescript
const fetchUser = t.mock.fn(async () => ({
  id: "user-1",
  name: "Alex",
}));
```

**Reject a promise**

```typescript
const fetchUser = t.mock.fn(async () => {
  throw new Error("Service unavailable");
});
```

These techniques allow tests to control the behavior of asynchronous dependencies.

# 🗁 Verifying Mock Interactions

Interaction verification is one of the main purposes of mocking.

Common verification requirements include:

* Call count.
* Arguments.
* Call order.
* Return behavior.
* Whether a method was called at all.

Example using Node.js test runner:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

test("notification is sent after successful payment", async (t) => {
  const charge = t.mock.fn(async () => true);
  const sendNotification = t.mock.fn(async () => {});

  const gateway: PaymentGateway = {
    charge,
  };

  const notificationService = {
    send: sendNotification,
  };

  const checkout = new CheckoutService(gateway);

  await checkout.checkout("order-123", 500);

  assert.equal(charge.mock.callCount(), 1);
  assert.equal(sendNotification.mock.callCount(), 0);
});
```

This example deliberately does not integrate the notification service into `CheckoutService`; it only demonstrates function verification. In a real application, test the actual component that owns the notification workflow rather than asserting unrelated interactions.

# 🗁 Testing Success and Failure

A good mocking strategy tests both successful and unsuccessful dependency behavior.

**Successful payment**

```typescript
const successfulGateway: PaymentGateway = {
  async charge() {
    return true;
  },
};
```

Expected behavior:

```typescript
await checkout.checkout("order-123", 500);
```

The operation completes successfully.

**Declined payment**

```typescript
const declinedGateway: PaymentGateway = {
  async charge() {
    return false;
  },
};
```

Expected behavior:

```typescript
await assert.rejects(
  checkoutWithDeclinedGateway.checkout("order-123", 500),
  {
    message: "Payment failed",
  }
);
```

**Payment provider unavailable**

```typescript
const unavailableGateway: PaymentGateway = {
  async charge() {
    throw new Error("Payment provider unavailable");
  },
};
```

The test can verify whether the service propagates or transforms the error according to its contract.

# 🗁 Mocking Asynchronous Operations

Asynchronous operations require special attention because the test must wait for the operation and verify its outcome.

Example:

```typescript
interface UserApi {
  getUser(id: string): Promise<User>;
}

async function loadUser(
  api: UserApi,
  id: string
): Promise<string> {
  const user = await api.getUser(id);

  return user.name;
}
```

Mock implementation:

```typescript
const apiMock: UserApi = {
  async getUser(id) {
    return {
      id,
      name: "Alex",
    };
  },
};

const name = await loadUser(apiMock, "user-1");

console.log(name); // Alex
```

For asynchronous mocking:

* Await the function under test.
* Return promises from asynchronous mock implementations.
* Simulate rejected promises to test error handling.
* Avoid arbitrary timeouts when controlled synchronization is available.
* Verify that the application handles asynchronous failures correctly.

# 🗁 Mocking External APIs

External APIs should generally not be called during ordinary unit tests.

Consider a service that retrieves exchange rates:

```typescript
interface ExchangeRateApi {
  getRate(
    base: string,
    target: string
  ): Promise<number>;
}

class CurrencyService {
  constructor(
    private api: ExchangeRateApi
  ) {}

  async convert(
    amount: number,
    base: string,
    target: string
  ): Promise<number> {
    const rate = await this.api.getRate(base, target);

    return amount * rate;
  }
}
```

Mock implementation:

```typescript
const apiMock: ExchangeRateApi = {
  async getRate(base, target) {
    if (base === "USD" && target === "EUR") {
      return 0.9;
    }

    throw new Error("Unsupported currency pair");
  },
};

const currencyService = new CurrencyService(apiMock);

const result = await currencyService.convert(
  100,
  "USD",
  "EUR"
);

console.log(result); // 90
```

This test verifies conversion logic without depending on an external exchange-rate provider.

# 🗁 Mocking Repositories

Repositories are common mocking targets because they isolate business logic from data persistence.

Example:

```typescript
interface UserRepository {
  findByEmail(email: string): Promise<User | null>;
}

class RegistrationService {
  constructor(
    private repository: UserRepository
  ) {}

  async register(email: string): Promise<void> {
    const existing = await this.repository.findByEmail(email);

    if (existing) {
      throw new Error("Email already registered");
    }
  }
}
```

A mock repository can simulate an existing user:

```typescript
const repositoryMock: UserRepository = {
  async findByEmail() {
    return {
      id: "user-1",
      name: "Alex",
    };
  },
};
```

The test can verify that duplicate registration is rejected.

Use a real test database in integration tests when the goal is to verify SQL queries, database constraints, transactions, or ORM behavior.

# 🗁 Mocking Time and Randomness

Time and randomness can make tests unpredictable.

For example, application behavior may depend on:

* Current date and time.
* Token expiration.
* Scheduled execution.
* Random identifiers.
* Retry delays.

A cleaner approach is to inject a clock or random-number provider.

Example:

```typescript
interface Clock {
  now(): Date;
}

class SubscriptionService {
  constructor(private clock: Clock) {}

  isExpired(expiresAt: Date): boolean {
    return this.clock.now().getTime() >
      expiresAt.getTime();
  }
}
```

Test implementation:

```typescript
const fixedClock: Clock = {
  now() {
    return new Date("2026-01-01T00:00:00Z");
  },
};

const service = new SubscriptionService(fixedClock);

console.log(
  service.isExpired(
    new Date("2025-12-31T00:00:00Z")
  )
); // true
```

Injected clocks make time-dependent behavior deterministic.

# 🗁 Mocking and Call Order

Sometimes the order of interactions is part of the requirement.

For example, an application must save an order before publishing an event.

```mermaid
sequenceDiagram
    participant S as Order Service
    participant R as Repository
    participant E as Event Publisher

    S->>R: Save order
    R-->>S: Saved
    S->>E: Publish OrderCreated
    E-->>S: Published
```

A test can record events:

```typescript
const events: string[] = [];

const repository = {
  async save() {
    events.push("save");
  },
};

const publisher = {
  async publish() {
    events.push("publish");
  },
};
```

Expected order:

```typescript
assert.deepEqual(events, [
  "save",
  "publish",
]);
```

Only assert call ordering when it represents a meaningful behavioral requirement. Otherwise, ordering assertions can make tests unnecessarily brittle.

# 🗁 Avoiding Over-Mocking

Mocking every dependency can produce tests that verify implementation details rather than application behavior.

Consider a service that calls three internal helper methods. If a test mocks all three helpers, it may pass even though the actual business workflow is incorrect.

Prefer testing observable outcomes.

**Over-mocked test**

* Verifies every internal helper call.
* Depends heavily on implementation structure.
* Breaks when harmless refactoring changes internal calls.

**Behavior-focused test**

* Verifies the returned result.
* Verifies important externally observable effects.
* Allows internal implementation to change without rewriting the test.

Use mocks when interaction is part of the contract, not merely because a mocking API is available.

# 🗁 Common Mocking Mistakes

**Mocking the component under test**

The test should exercise the real component whose behavior it intends to verify.

**Incorrect mock return types**

A mock should follow the real dependency's interface, including asynchronous return types.

**Overly strict expectations**

Unnecessary call-order and call-count assertions can make tests fragile.

**Mocking implementation details**

Avoid asserting private methods and internal execution steps unless they represent a genuine contract.

**Ignoring mock state**

Reset or recreate mocks between tests when their recorded calls or configured behavior could leak across cases.

**Testing only the success path**

Include failures, empty responses, rejected promises, and boundary conditions.

**Treating mocks as proof of integration**

A mock can verify how a component uses an interface. It cannot prove that the real external service behaves correctly.

# 🗁 Best Practices

* Create mocks through explicit dependency injection.
* Keep mock implementations small and readable.
* Use realistic input and output values.
* Verify only meaningful interactions.
* Test both successful and unsuccessful dependency behavior.
* Await asynchronous operations.
* Reset or recreate mock state between tests.
* Avoid mocking stable, simple functions unnecessarily.
* Use real infrastructure in suitable integration tests.
* Keep mocks aligned with production interfaces.
* Prefer behavior-focused assertions over excessive implementation-specific assertions.

# 🗁 Practical Exercise

Create a notification service with two dependencies:

```typescript
interface NotificationRepository {
  save(message: string): Promise<void>;
}

interface EmailProvider {
  send(email: string, message: string): Promise<boolean>;
}
```

Implement a `NotificationService` that:

* Saves a notification.
* Sends an email.
* Handles unsuccessful email delivery.
* Propagates repository failures.

Write tests using mocks to verify:

* The repository receives the correct message.
* The email provider receives the correct recipient.
* The email provider is called exactly once.
* A failed email delivery is handled correctly.
* Repository failures produce the expected result.
* Calls happen in the required order, if that order is part of the service contract.

Use Node.js's built-in test runner or a framework such as Jest or Vitest.

# 🗁 Knowledge Check

**What is the main purpose of mocking?**

To verify expected interactions between a component and its dependencies.

**What is the difference between a stub and a mock?**

A stub primarily provides controlled responses, while a mock primarily verifies expected interactions.

**Why should mocks follow production interfaces?**

To ensure tests exercise the same dependency contract used by production code.

**Should every internal method call be verified?**

No. Verify interactions that represent meaningful behavioral requirements.

**Can a mocked database prove that SQL queries are correct?**

No. Database integration tests are needed to verify actual database behavior.

**Why inject a clock into a service?**

To make time-dependent behavior predictable and deterministic during testing.

# 🗁 Key Takeaways

* Mocking verifies interactions between components and dependencies.
* Mock functions can record calls, arguments, and execution counts.
* Mocks can simulate successful responses and failures.
* Asynchronous mocks should preserve promise-based interfaces.
* Dependency injection makes mocking easier and more maintainable.
* Interaction assertions should represent meaningful contracts.
* Excessive mocking creates brittle tests.
* Mock-based unit tests complement, rather than replace, integration tests.
