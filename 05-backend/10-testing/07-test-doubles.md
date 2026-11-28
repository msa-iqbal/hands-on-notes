# Test Doubles

Test doubles are substitute objects or components used in tests instead of real dependencies. They allow developers to isolate application logic, control dependency behavior, and verify interactions without requiring the actual implementation.

In backend development, services often depend on databases, HTTP clients, message brokers, payment gateways, file systems, and other infrastructure.

Replacing these dependencies with test doubles makes unit tests faster, more predictable, and easier to maintain.

# 🗁 What Are Test Doubles?

A test double is a generic term for an object that replaces a real dependency during testing.

The term comes from the idea of a stunt double in filmmaking: a substitute performs a role that would otherwise be performed by the original.

For example, consider a service that retrieves users from a database.

```typescript
interface UserRepository {
  findById(id: number): Promise<User | null>;
}

class UserService {
  constructor(private userRepository: UserRepository) {}

  async getUser(id: number) {
    const user = await this.userRepository.findById(id);

    if (!user) {
      throw new Error("User not found");
    }

    return user;
  }
}
```

A real `UserRepository` might connect to PostgreSQL. However, a unit test does not need an actual database connection.

Instead, we can provide a substitute:

```typescript
const fakeUserRepository: UserRepository = {
  findById: async (id) => ({
    id,
    name: "John",
    email: "john@example.com",
  }),
};
```

Now the service can be tested independently of the database.

# 🗁 Why Use Test Doubles?

Test doubles help solve common testing problems:

* **Dependency isolation:** Test one component without executing the entire dependency chain.
* **Controlled behavior:** Return specific values or simulate failures.
* **Execution speed:** Avoid unnecessary database and network operations.
* **Repeatability:** Produce consistent results across test runs.
* **Failure simulation:** Test conditions that are difficult to reproduce with real infrastructure.
* **Interaction verification:** Confirm that a component communicates with dependencies correctly.
* **Reduced infrastructure requirements:** Run unit tests without external services.

# 🗁 Types of Test Doubles

The commonly recognized categories are:

* Dummy
* Stub
* Fake
* Spy
* Mock

Each type has a different purpose.

<text weight="semibold" color="default">Test double classification</text>

<box border radius="lg" padding={3} gap={3}>
  <box gap={1}>
    **Test Doubles**
    <text color="secondary" size="xs">General category of substitute dependencies</text>
  </box>
  <box padding={{left:3}} gap={2}>
    {#each [{name:"Dummy",description:"Fills a required parameter but is not used."},{name:"Stub",description:"Provides predefined responses."},{name:"Fake",description:"Provides a simplified working implementation."},{name:"Spy",description:"Records interactions for later verification."},{name:"Mock",description:"Defines expected interactions and verifies them."}] as item}
      <box border radius="md" padding={2} gap={1}>
        **{item.name}**
        <text color="secondary" size="sm">{item.description}</text>
      </box>
    {/each}
  </box>
</box>

These categories describe different testing roles. In practice, some test frameworks combine several behaviors in one object.

# 🗁 Dummy Objects

A dummy is a simple object passed into a component because the dependency is required by its interface, but the test does not actually use it.

Example:

```typescript
interface Logger {
  log(message: string): void;
}

class UserService {
  constructor(private logger: Logger) {}

  getUserName(name: string) {
    return name.toUpperCase();
  }
}
```

The `logger` dependency is required by the constructor, but the tested method does not use it.

We can provide a dummy:

```typescript
const dummyLogger: Logger = {
  log: () => {},
};

const userService = new UserService(dummyLogger);

expect(userService.getUserName("john")).toBe("JOHN");
```

The dummy satisfies the dependency requirement without performing meaningful work.

**When to use dummy objects:**

* A constructor requires a dependency that is irrelevant to the test.
* A function requires an argument that is not used in the tested execution path.
* A test needs to satisfy an interface without implementing actual behavior.

A dummy should not be confused with a stub. A stub provides behavior; a dummy generally exists only to fill a required position.

# 🗁 Stubs

A stub provides predefined responses to calls made during a test.

It is useful when the tested component needs specific dependency results.

Example:

```typescript
interface ProductRepository {
  findById(id: number): Promise<Product | null>;
}

interface Product {
  id: number;
  name: string;
  price: number;
}

class ProductService {
  constructor(private repository: ProductRepository) {}

  async getProductPrice(id: number): Promise<number> {
    const product = await this.repository.findById(id);

    if (!product) {
      throw new Error("Product not found");
    }

    return product.price;
  }
}
```

Create a stub repository:

```typescript
const stubRepository: ProductRepository = {
  findById: async () => ({
    id: 1,
    name: "Keyboard",
    price: 50,
  }),
};

const productService = new ProductService(stubRepository);

expect(await productService.getProductPrice(1)).toBe(50);
```

The stub always returns a predefined product.

**Testing different scenarios**

A stub can return different responses depending on the input.

```typescript
const stubRepository: ProductRepository = {
  findById: async (id) => {
    if (id === 1) {
      return {
        id: 1,
        name: "Keyboard",
        price: 50,
      };
    }

    return null;
  },
};
```

Now the test can exercise both successful and unsuccessful scenarios.

**When to use stubs:**

* Simulating database query results.
* Returning predefined API responses.
* Simulating configuration values.
* Controlling the output of an external service.
* Testing application behavior under specific conditions.

A stub primarily focuses on controlling what a dependency returns, not verifying how it was called.

# 🗁 Fakes

A fake is a simplified working implementation of a dependency.

Unlike a stub, which usually returns predefined values, a fake can implement actual behavior while avoiding the complexity of the production implementation.

A common example is an in-memory repository.

Consider a real repository that stores products in PostgreSQL. A fake repository can store them in an array.

```typescript
interface Product {
  id: number;
  name: string;
}

interface ProductRepository {
  findById(id: number): Promise<Product | null>;
  create(product: Product): Promise<Product>;
  findAll(): Promise<Product[]>;
}

class FakeProductRepository implements ProductRepository {
  private products: Product[] = [];

  async findById(id: number): Promise<Product | null> {
    return this.products.find((product) => product.id === id) ?? null;
  }

  async create(product: Product): Promise<Product> {
    this.products.push(product);

    return product;
  }

  async findAll(): Promise<Product[]> {
    return [...this.products];
  }
}
```

Use the fake repository:

```typescript
describe("ProductRepository", () => {
  let repository: FakeProductRepository;

  beforeEach(() => {
    repository = new FakeProductRepository();
  });

  it("should create and retrieve a product", async () => {
    const product = {
      id: 1,
      name: "Keyboard",
    };

    await repository.create(product);

    const result = await repository.findById(1);

    expect(result).toEqual(product);
  });

  it("should return all products", async () => {
    await repository.create({
      id: 1,
      name: "Keyboard",
    });

    await repository.create({
      id: 2,
      name: "Mouse",
    });

    const result = await repository.findAll();

    expect(result).toHaveLength(2);
  });
});
```

The fake behaves like a small repository without requiring a real database.

**When to use fakes:**

* In-memory repositories.
* Lightweight file storage implementations.
* Simplified message brokers.
* Local implementations of external service contracts.
* Test environments where a real dependency would be unnecessarily expensive.

A fake must preserve the relevant behavior of the real dependency. Otherwise, tests may pass against the fake but fail with the production implementation.

# 🗁 Spies

A spy records information about interactions with a function or object.

It allows tests to verify whether a dependency was called, how many times it was called, and which arguments it received.

Example:

```typescript
interface NotificationService {
  send(message: string): Promise<void>;
}

class OrderService {
  constructor(private notificationService: NotificationService) {}

  async createOrder() {
    // Create an order.

    await this.notificationService.send("Order created");
  }
}
```

A spy can be created with Jest:

```typescript
describe("OrderService", () => {
  it("should send an order notification", async () => {
    const notificationService = {
      send: jest.fn().mockResolvedValue(undefined),
    };

    const orderService = new OrderService(notificationService);

    await orderService.createOrder();

    expect(notificationService.send).toHaveBeenCalledTimes(1);

    expect(notificationService.send).toHaveBeenCalledWith(
      "Order created",
    );
  });
});
```

Jest's `jest.spyOn()` can also observe an existing object's method:

```typescript
const logger = {
  log(message: string) {
    console.log(message);
  },
};

const spy = jest.spyOn(logger, "log");

logger.log("User created");

expect(spy).toHaveBeenCalledWith("User created");

spy.mockRestore();
```

By default, `jest.spyOn()` calls the original method. It can be configured to replace the implementation.

```typescript
jest.spyOn(logger, "log").mockImplementation(() => {});
```

**When to use spies:**

* Verifying that an email service was called.
* Checking that an event was published.
* Confirming that a repository received the expected arguments.
* Counting function invocations.
* Observing calls to existing methods without replacing their behavior.

# 🗁 Mocks

A mock is a test double configured with expectations about how a dependency should be used.

It can provide controlled behavior and verify interactions.

Example:

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}

class CheckoutService {
  constructor(private paymentGateway: PaymentGateway) {}

  async checkout(amount: number) {
    return this.paymentGateway.charge(amount);
  }
}
```

Using a Jest mock:

```typescript
describe("CheckoutService", () => {
  it("should charge the requested amount", async () => {
    const paymentGateway = {
      charge: jest.fn().mockResolvedValue(true),
    };

    const checkoutService = new CheckoutService(paymentGateway);

    const result = await checkoutService.checkout(100);

    expect(result).toBe(true);

    expect(paymentGateway.charge).toHaveBeenCalledTimes(1);

    expect(paymentGateway.charge).toHaveBeenCalledWith(100);
  });
});
```

The mock replaces the payment gateway's behavior and verifies the interaction.

**When to use mocks:**

* Verifying payment gateway calls.
* Checking message publication.
* Confirming notification requests.
* Ensuring external APIs receive correct parameters.
* Testing whether a dependency is called only under specific conditions.

Mocks are particularly useful for interaction-based testing.

# 🗁 Comparing Test Doubles

| Type | Main purpose | Typical behavior |
| --- | --- | --- |
| Dummy | Satisfy a dependency requirement | No meaningful behavior |
| Stub | Control returned values | Predefined responses |
| Fake | Provide simplified working behavior | Functional implementation |
| Spy | Observe interactions | Records calls |
| Mock | Verify expected interactions | Configured behavior and expectations |

The distinction is primarily about the role a substitute plays in a test, not necessarily the API used to create it.

For example, a Jest object created with `jest.fn()` may function as a stub when configured with a return value, or as a mock when its interactions are verified.

# 🗁 State-Based vs Interaction-Based Testing

Test doubles are commonly used in two testing approaches.

**State-based testing**

Verifies the final state or output produced by the component.

Example:

```typescript
const repository = {
  findById: async () => ({
    id: 1,
    name: "Keyboard",
    price: 50,
  }),
};

const service = new ProductService(repository);

const result = await service.getProductPrice(1);

expect(result).toBe(50);
```

The test focuses on the returned value.

**Interaction-based testing**

Verifies how the component communicates with its dependencies.

Example:

```typescript
const repository = {
  findById: jest.fn().mockResolvedValue({
    id: 1,
    name: "Keyboard",
    price: 50,
  }),
};

const service = new ProductService(repository);

await service.getProductPrice(1);

expect(repository.findById).toHaveBeenCalledWith(1);
```

The test focuses on the interaction with the repository.

Both approaches are useful. Prefer testing observable behavior and meaningful contracts rather than implementation details that may change during refactoring.

# 🗁 Choosing the Right Test Double

Choose a test double according to the requirement of the test.

| Testing requirement | Recommended test double |
| --- | --- |
| Fill an unused constructor argument | Dummy |
| Return a specific database result | Stub |
| Simulate a repository in memory | Fake |
| Observe an existing method | Spy |
| Verify a dependency interaction | Mock |
| Simulate an external API failure | Stub or mock |
| Test business logic with lightweight storage | Fake |
| Verify that an event was published | Mock or spy |

A useful decision process:

* If the dependency is only required as an argument, use a dummy.
* If the test needs a controlled response, use a stub.
* If the test needs a simplified working implementation, use a fake.
* If the test needs to observe an interaction, use a spy.
* If the test needs to verify expected interactions, use a mock.

# 🗁 Test Doubles in Backend Architecture

Test doubles are particularly valuable when an application follows dependency inversion and dependency injection.

Consider this architecture:

```text
Controller
    |
    v
Service
    |
    v
Repository Interface
    |
    +----------------------+
    |                      |
    v                      v
PostgreSQL Repository   Fake Repository
    |                      |
    v                      v
PostgreSQL Database     In-Memory Storage
```

The service depends on a repository abstraction rather than a specific database implementation.

During production, the application uses the PostgreSQL repository.

During unit testing, the application uses a fake, stub, or mock repository.

This makes business logic independent of infrastructure and easier to test.

# 🗁 Test Doubles with TypeScript Interfaces

TypeScript interfaces help define the contract that a test double must satisfy.

Example:

```typescript
interface EmailService {
  sendWelcomeEmail(email: string): Promise<void>;
  sendPasswordResetEmail(email: string): Promise<void>;
}
```

A fake implementation:

```typescript
class FakeEmailService implements EmailService {
  sentEmails: string[] = [];

  async sendWelcomeEmail(email: string): Promise<void> {
    this.sentEmails.push(email);
  }

  async sendPasswordResetEmail(email: string): Promise<void> {
    this.sentEmails.push(email);
  }
}
```

Test:

```typescript
it("should record the welcome email recipient", async () => {
  const emailService = new FakeEmailService();

  await emailService.sendWelcomeEmail("user@example.com");

  expect(emailService.sentEmails).toContain("user@example.com");
});
```

The interface ensures that the fake provides the required methods.

If the production contract changes, TypeScript can identify test doubles that no longer satisfy it.

# 🗁 Test Doubles in NestJS

NestJS supports replacing providers with test doubles through its dependency injection system.

Example service:

```typescript
@Injectable()
export class NotificationService {
  async send(message: string) {
    // Send a real notification.
  }
}

@Injectable()
export class OrderService {
  constructor(
    private readonly notificationService: NotificationService,
  ) {}

  async createOrder() {
    await this.notificationService.send("Order created");

    return {
      status: "created",
    };
  }
}
```

Create a fake notification service:

```typescript
class FakeNotificationService {
  messages: string[] = [];

  async send(message: string) {
    this.messages.push(message);
  }
}
```

Use it in a testing module:

```typescript
describe("OrderService", () => {
  let orderService: OrderService;
  let fakeNotificationService: FakeNotificationService;

  beforeEach(async () => {
    fakeNotificationService = new FakeNotificationService();

    const module = await Test.createTestingModule({
      providers: [
        OrderService,
        {
          provide: NotificationService,
          useValue: fakeNotificationService,
        },
      ],
    }).compile();

    orderService = module.get<OrderService>(OrderService);
  });

  it("should send an order notification", async () => {
    const result = await orderService.createOrder();

    expect(result.status).toBe("created");

    expect(fakeNotificationService.messages).toContain(
      "Order created",
    );
  });
});
```

This test uses a fake rather than a real notification service.

# 🗁 Common Mistakes When Using Test Doubles

**Using mocks for everything**

Mocking every dependency can create tests that are tightly coupled to implementation details.

**Creating unrealistic fakes**

A fake repository that behaves differently from the production repository can hide defects.

**Confusing stubs and mocks**

A stub primarily controls responses, while a mock is used to verify expected interactions.

**Ignoring the real dependency contract**

A test double should implement the same relevant contract as the production dependency.

**Sharing mutable fake state**

A fake repository may retain records between tests. Create fresh instances or reset its state.

**Testing only interactions**

A method being called does not necessarily mean the application produced the correct result. Verify important outputs and state changes too.

**Using test doubles in every testing layer**

Unit tests benefit from test doubles, but integration tests must also verify that real infrastructure works correctly.

# 🗁 Best Practices

* Depend on interfaces or abstractions where appropriate.
* Keep test doubles focused on one responsibility.
* Use stubs for controlled responses.
* Use fakes when simplified working behavior is more useful than individual mocked calls.
* Use spies to observe existing behavior.
* Use mocks for important interaction expectations.
* Keep fake implementations simple and realistic.
* Reset state between tests.
* Avoid duplicating complex production business logic inside test doubles.
* Combine unit tests with integration and end-to-end tests.
* Prefer behavior-focused assertions over excessive implementation-specific assertions.

# 🗁 Practical Exercise

Build a small order management module with these dependencies:

* `OrderRepository`
* `PaymentGateway`
* `EmailService`

Implement an `OrderService` that:

* Creates an order.
* Charges the customer.
* Saves the order.
* Sends a confirmation email.

Create the following test doubles:

* A dummy logger that satisfies a constructor dependency.
* A stub payment gateway that returns successful and failed payment responses.
* A fake order repository that stores orders in memory.
* A spy that records email service calls.
* A mock payment gateway that verifies the requested charge amount.

Write tests covering:

* Successful order creation.
* Failed payment.
* Repository persistence.
* Email notification.
* Invalid order amounts.
* Prevention of order creation when payment fails.

# 🗁 Knowledge Check

* What is a test double?
* What is the difference between a dummy and a stub?
* How does a fake differ from a stub?
* What is the purpose of a spy?
* How does a mock verify interactions?
* What is the difference between state-based and interaction-based testing?
* Why should fake implementations follow the production dependency contract?
* Why are test doubles particularly useful with dependency injection?
* Why should integration tests still verify real infrastructure?

# 🗁 Key Takeaways

* Test doubles are substitutes for real dependencies used during testing.
* Dummy objects satisfy dependency requirements without meaningful behavior.
* Stubs provide predefined responses.
* Fakes provide simplified working implementations.
* Spies record interactions.
* Mocks verify expected interactions.
* Test doubles help isolate backend business logic from infrastructure.
* TypeScript interfaces and dependency injection make test doubles easier to implement.
* Effective testing combines test doubles with real integration and end-to-end tests.

# 🗁 Further Reading

* [Martin Fowler — Test Double](https://martinfowler.com/bliki/TestDouble.html)
* [Martin Fowler — Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
* [Jest — Mock Functions](https://jestjs.io/docs/mock-functions)
* [Jest — The Jest Object](https://jestjs.io/docs/jest-object)
* [NestJS — Testing](https://docs.nestjs.com/fundamentals/testing)
