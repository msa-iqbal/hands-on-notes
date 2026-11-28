# Mocking

Mocking is a testing technique used to replace real dependencies with controlled substitutes. It allows developers to isolate the code being tested, simulate specific conditions, and verify how a component interacts with external dependencies.

In backend development, applications frequently depend on databases, APIs, email services, payment gateways, message brokers, file systems, and other infrastructure. Testing all these dependencies together is not always necessary.

Mocking makes it possible to test application behavior without requiring every real dependency to be available.

# 🗁 What Is Mocking?

Mocking replaces a real dependency with a simulated implementation that developers can control during tests.

For example, consider a service that sends an email after a user registers.

```typescript
class EmailService {
  async sendWelcomeEmail(email: string): Promise<void> {
    // Send an actual email.
  }
}

class UserService {
  constructor(private emailService: EmailService) {}

  async register(email: string): Promise<string> {
    // Save the user to the database.

    await this.emailService.sendWelcomeEmail(email);

    return "User registered successfully";
  }
}
```

When testing `UserService`, sending a real email is unnecessary. Instead, we can replace `EmailService` with a mock.

```typescript
describe("UserService", () => {
  it("should send a welcome email after registration", async () => {
    const mockEmailService = {
      sendWelcomeEmail: jest.fn().mockResolvedValue(undefined),
    };

    const userService = new UserService(
      mockEmailService as unknown as EmailService,
    );

    const result = await userService.register("user@example.com");

    expect(result).toBe("User registered successfully");

    expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalledWith(
      "user@example.com",
    );
  });
});
```

The test verifies the interaction without sending an actual email.

# 🗁 Why Use Mocking?

Mocking is useful when a component depends on systems that are expensive, slow, unreliable, or difficult to control.

Common reasons include:

* **Isolation:** Test one component without executing its dependencies.
* **Speed:** Avoid unnecessary network requests and database operations.
* **Predictability:** Control dependency responses and errors.
* **Failure simulation:** Test how application code handles external failures.
* **Cost reduction:** Avoid calling paid third-party APIs during tests.
* **Independent development:** Test components even when external services are unavailable.
* **Interaction verification:** Confirm that dependencies receive the expected calls and arguments.

# 🗁 Mocking vs Real Dependencies

Consider a payment service that calls an external payment gateway.

| Testing with a real dependency | Testing with a mock |
| --- | --- |
| Requires an actual payment gateway or sandbox | Does not require the gateway |
| May require network connectivity | Runs without external network calls |
| Can be slower | Usually faster |
| Responses may vary | Responses are controlled |
| Useful for integration testing | Useful for isolated unit testing |
| May incur external costs | Avoids external API costs |

Mocks are not replacements for all integration tests. They are most useful when the purpose is to verify application logic independently of external infrastructure.

# 🗁 Mock Functions with Jest

Jest provides `jest.fn()` to create mock functions.

A mock function records information about how it was called and allows developers to define its behavior.

**Creating a mock function**

```typescript
const mockFunction = jest.fn();

mockFunction();

expect(mockFunction).toHaveBeenCalled();
```

**Mocking a function with a return value**

```typescript
const getUser = jest.fn().mockReturnValue({
  id: 1,
  name: "John",
});

expect(getUser()).toEqual({
  id: 1,
  name: "John",
});
```

**Mocking an asynchronous function**

```typescript
const getUser = jest.fn().mockResolvedValue({
  id: 1,
  name: "John",
});

const user = await getUser();

expect(user.name).toBe("John");
```

**Mocking a rejected promise**

```typescript
const getUser = jest
  .fn()
  .mockRejectedValue(new Error("Database unavailable"));

await expect(getUser()).rejects.toThrow("Database unavailable");
```

**Mocking an implementation**

```typescript
const calculateTotal = jest.fn((price: number, quantity: number) => {
  return price * quantity;
});

expect(calculateTotal(100, 3)).toBe(300);
```

# 🗁 Understanding Mock Function Results

Jest mock functions expose information about their execution through the `.mock` property.

```typescript
const sendEmail = jest.fn();

sendEmail("user@example.com");
sendEmail("admin@example.com");

expect(sendEmail).toHaveBeenCalledTimes(2);

expect(sendEmail).toHaveBeenCalledWith("user@example.com");

expect(sendEmail).toHaveBeenLastCalledWith("admin@example.com");
```

Important mock properties include:

| Property | Description |
| --- | --- |
| `mock.calls` | Arguments received by each invocation |
| `mock.results` | Results returned or thrown by invocations |
| `mock.instances` | Instances created when called with `new` |
| `mock.lastCall` | Arguments from the most recent invocation |

Example:

```typescript
const mockFunction = jest.fn();

mockFunction("first");
mockFunction("second");

console.log(mockFunction.mock.calls);
```

Output:

```typescript
[
  ["first"],
  ["second"],
]
```

# 🗁 Mocking Class Dependencies

Backend services commonly depend on other classes through dependency injection.

Consider a user service that depends on a repository.

```typescript
interface UserRepository {
  findById(id: number): Promise<User | null>;
  create(data: Partial<User>): Promise<User>;
}

interface User {
  id: number;
  name: string;
  email: string;
}

class UserService {
  constructor(private userRepository: UserRepository) {}

  async getUser(id: number): Promise<User> {
    const user = await this.userRepository.findById(id);

    if (!user) {
      throw new Error("User not found");
    }

    return user;
  }
}
```

A mock repository can replace the actual database repository.

```typescript
describe("UserService", () => {
  const mockUserRepository: jest.Mocked<UserRepository> = {
    findById: jest.fn(),
    create: jest.fn(),
  };

  const userService = new UserService(mockUserRepository);

  beforeEach(() => {
    jest.clearAllMocks();
  });

  it("should return a user when the user exists", async () => {
    const expectedUser = {
      id: 1,
      name: "John",
      email: "john@example.com",
    };

    mockUserRepository.findById.mockResolvedValue(expectedUser);

    const result = await userService.getUser(1);

    expect(result).toEqual(expectedUser);

    expect(mockUserRepository.findById).toHaveBeenCalledWith(1);
  });

  it("should throw an error when the user does not exist", async () => {
    mockUserRepository.findById.mockResolvedValue(null);

    await expect(userService.getUser(999)).rejects.toThrow(
      "User not found",
    );
  });
});
```

This test verifies both successful and unsuccessful behavior without connecting to a database.

# 🗁 Mocking HTTP Requests

Backend applications frequently communicate with external APIs.

Suppose an application retrieves weather information from an external service.

```typescript
interface HttpClient {
  get<T>(url: string): Promise<T>;
}

class WeatherService {
  constructor(private httpClient: HttpClient) {}

  async getWeather(city: string) {
    return this.httpClient.get(
      `https://api.example.com/weather?city=${city}`,
    );
  }
}
```

We can mock the HTTP client:

```typescript
describe("WeatherService", () => {
  it("should retrieve weather information", async () => {
    const mockHttpClient = {
      get: jest.fn().mockResolvedValue({
        city: "London",
        temperature: 18,
      }),
    };

    const weatherService = new WeatherService(mockHttpClient);

    const result = await weatherService.getWeather("London");

    expect(result).toEqual({
      city: "London",
      temperature: 18,
    });

    expect(mockHttpClient.get).toHaveBeenCalledWith(
      "https://api.example.com/weather?city=London",
    );
  });
});
```

This test verifies the service's behavior without making an HTTP request.

# 🗁 Mocking Database Operations

Database operations can be mocked when testing business logic that does not require a real database.

For example:

```typescript
interface ProductRepository {
  findById(id: number): Promise<Product | null>;
  update(id: number, data: Partial<Product>): Promise<Product>;
}

interface Product {
  id: number;
  name: string;
  stock: number;
}

class InventoryService {
  constructor(private productRepository: ProductRepository) {}

  async decreaseStock(id: number, quantity: number): Promise<Product> {
    const product = await this.productRepository.findById(id);

    if (!product) {
      throw new Error("Product not found");
    }

    if (product.stock < quantity) {
      throw new Error("Insufficient stock");
    }

    return this.productRepository.update(id, {
      stock: product.stock - quantity,
    });
  }
}
```

Test the successful operation:

```typescript
it("should decrease product stock", async () => {
  const product = {
    id: 1,
    name: "Keyboard",
    stock: 10,
  };

  const mockRepository = {
    findById: jest.fn().mockResolvedValue(product),
    update: jest.fn().mockImplementation(async (id, data) => ({
      ...product,
      ...data,
    })),
  };

  const inventoryService = new InventoryService(mockRepository);

  const result = await inventoryService.decreaseStock(1, 3);

  expect(result.stock).toBe(7);

  expect(mockRepository.update).toHaveBeenCalledWith(1, {
    stock: 7,
  });
});
```

The test focuses on inventory business rules rather than database implementation details.

# 🗁 Mocking Error Scenarios

One of the most useful applications of mocking is simulating failures that are difficult to reproduce consistently with real services.

For example, a payment gateway may:

* Reject a payment.
* Become unavailable.
* Return an invalid response.
* Take too long to respond.
* Reject a request because of invalid credentials.

A mocked payment gateway can simulate these conditions.

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<{ transactionId: string }>;
}

class PaymentService {
  constructor(private gateway: PaymentGateway) {}

  async processPayment(amount: number) {
    if (amount <= 0) {
      throw new Error("Invalid payment amount");
    }

    return this.gateway.charge(amount);
  }
}
```

Testing a successful payment:

```typescript
it("should process a payment successfully", async () => {
  const mockGateway = {
    charge: jest.fn().mockResolvedValue({
      transactionId: "txn_123",
    }),
  };

  const paymentService = new PaymentService(mockGateway);

  const result = await paymentService.processPayment(100);

  expect(result.transactionId).toBe("txn_123");
});
```

Testing a failed payment:

```typescript
it("should propagate payment gateway errors", async () => {
  const mockGateway = {
    charge: jest.fn().mockRejectedValue(
      new Error("Payment declined"),
    ),
  };

  const paymentService = new PaymentService(mockGateway);

  await expect(paymentService.processPayment(100)).rejects.toThrow(
    "Payment declined",
  );
});
```

# 🗁 Mocking Modules

Sometimes a dependency is imported directly instead of being injected through a constructor.

Jest provides `jest.mock()` to mock imported modules.

Consider a module:

```typescript
// notification.ts

export async function sendNotification(message: string) {
  // Send an actual notification.
}
```

Application code:

```typescript
// order-service.ts

import { sendNotification } from "./notification";

export async function createOrder() {
  // Create an order.

  await sendNotification("Order created");

  return "Order created successfully";
}
```

Test:

```typescript
jest.mock("./notification", () => ({
  sendNotification: jest.fn(),
}));

import { sendNotification } from "./notification";
import { createOrder } from "./order-service";

const mockedSendNotification = jest.mocked(sendNotification);

describe("createOrder", () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it("should send a notification after creating an order", async () => {
    mockedSendNotification.mockResolvedValue(undefined);

    const result = await createOrder();

    expect(result).toBe("Order created successfully");

    expect(mockedSendNotification).toHaveBeenCalledWith(
      "Order created",
    );
  });
});
```

Module mocking is useful for legacy code and dependencies that cannot easily be injected.

However, dependency injection usually makes dependencies more explicit and easier to replace in tests.

# 🗁 Mocking Timers

Some backend operations depend on time, such as:

* Token expiration.
* Scheduled tasks.
* Retry delays.
* Cache expiration.
* Rate limiting.
* Temporary account locks.

Waiting for real time intervals makes tests slow and unreliable.

Jest provides fake timers to control timer-based operations.

```typescript
function scheduleTask(callback: () => void) {
  setTimeout(callback, 5000);
}
```

Test:

```typescript
describe("scheduleTask", () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it("should execute the callback after five seconds", () => {
    const callback = jest.fn();

    scheduleTask(callback);

    expect(callback).not.toHaveBeenCalled();

    jest.advanceTimersByTime(5000);

    expect(callback).toHaveBeenCalledTimes(1);
  });
});
```

For asynchronous timer callbacks, use the appropriate asynchronous timer APIs, such as `jest.advanceTimersByTimeAsync()`.

# 🗁 Mocking in NestJS

NestJS provides a testing module that supports dependency injection and makes it straightforward to override providers.

Consider a service:

```typescript
@Injectable()
export class UserService {
  constructor(
    private readonly userRepository: UserRepository,
  ) {}

  async findUser(id: number) {
    return this.userRepository.findById(id);
  }
}
```

A test can provide a mock implementation:

```typescript
describe("UserService", () => {
  let userService: UserService;

  const mockUserRepository = {
    findById: jest.fn(),
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: UserRepository,
          useValue: mockUserRepository,
        },
      ],
    }).compile();

    userService = module.get<UserService>(UserService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it("should return a user", async () => {
    const expectedUser = {
      id: 1,
      name: "John",
    };

    mockUserRepository.findById.mockResolvedValue(expectedUser);

    const result = await userService.findUser(1);

    expect(result).toEqual(expectedUser);
  });
});
```

Important NestJS provider replacement strategies include:

| Strategy | Purpose |
| --- | --- |
| `useValue` | Provide an existing object or mock |
| `useClass` | Replace a provider with another class |
| `useFactory` | Create a provider using a factory function |
| `overrideProvider()` | Override an existing provider in a testing module |

Example using `overrideProvider()`:

```typescript
const module = await Test.createTestingModule({
  providers: [
    UserService,
    UserRepository,
  ],
})
  .overrideProvider(UserRepository)
  .useValue(mockUserRepository)
  .compile();
```

This approach is especially useful when testing larger NestJS modules with multiple providers.

# 🗁 Clearing and Resetting Mocks

Mock functions maintain execution history and configuration. Tests should manage this state to prevent one test from affecting another.

Jest provides several methods:

| Method | Behavior |
| --- | --- |
| `mockClear()` | Clears call history and recorded results |
| `mockReset()` | Clears history and removes the mock implementation |
| `mockRestore()` | Restores the original implementation of a spy |
| `jest.clearAllMocks()` | Clears all mock histories |
| `jest.resetAllMocks()` | Resets all mock functions |
| `jest.restoreAllMocks()` | Restores spies created with `jest.spyOn()` |

Example:

```typescript
const mockFunction = jest.fn().mockReturnValue("success");

mockFunction();

mockFunction.mockClear();

expect(mockFunction).not.toHaveBeenCalled();

expect(mockFunction()).toBe("success");
```

The implementation remains available after `mockClear()`.

With `mockReset()`:

```typescript
const mockFunction = jest.fn().mockReturnValue("success");

mockFunction();

mockFunction.mockReset();

expect(mockFunction).not.toHaveBeenCalled();

expect(mockFunction()).toBeUndefined();
```

The original implementation of a spy can be restored:

```typescript
const spy = jest.spyOn(console, "log");

console.log("Testing");

expect(spy).toHaveBeenCalled();

spy.mockRestore();
```

Use these methods deliberately. Resetting a mock can remove an implementation that a test expects to remain configured.

# 🗁 Mocking vs Spying

Mocking and spying are related but have different purposes.

**Mocking** replaces a dependency's behavior with a controlled implementation.

**Spying** observes calls to an existing function and can optionally replace its implementation.

Example:

```typescript
const user = {
  getName: () => "John",
};

const spy = jest.spyOn(user, "getName");

expect(user.getName()).toBe("John");

expect(spy).toHaveBeenCalledTimes(1);

spy.mockRestore();
```

The original function executes because the spy does not replace its implementation by default.

A spy can also be configured:

```typescript
jest.spyOn(user, "getName").mockReturnValue("Alice");

expect(user.getName()).toBe("Alice");
```

Use spies when you want to observe an existing object's behavior. Use mocks when you need to control a dependency's behavior.

# 🗁 Partial Mocking

Sometimes an entire module does not need to be mocked. You may want to replace only one exported function while keeping other implementations intact.

Jest supports partial module mocking through `jest.requireActual()`.

```typescript
jest.mock("./user-utils", () => {
  const actual = jest.requireActual("./user-utils");

  return {
    ...actual,
    sendWelcomeEmail: jest.fn(),
  };
});
```

This retains the real module exports except for the function being replaced.

Partial mocking can be useful when a module contains several independent utilities, but excessive partial mocking may make tests harder to understand.

# 🗁 Mocking Best Practices

Follow these practices to keep tests reliable and maintainable:

* Mock external dependencies rather than every internal function.
* Prefer dependency injection for services that need replaceable dependencies.
* Keep mock implementations simple and predictable.
* Verify meaningful interactions instead of every internal function call.
* Test successful responses and failure scenarios.
* Reset mock state when tests share mock instances.
* Avoid reproducing the complete production implementation inside a mock.
* Use real implementations when they are inexpensive and appropriate.
* Keep integration tests to verify that real dependencies work together.
* Avoid excessive mocking that makes tests pass while production behavior is broken.
* Use descriptive mock names that communicate their purpose.
* Ensure mock data reflects realistic application scenarios.

# 🗁 Common Mocking Mistakes

**Mocking everything**

When every dependency and internal function is mocked, a test may verify implementation details rather than actual business behavior.

**Testing only successful responses**

External services fail. Test how the application responds to rejected promises, invalid responses, and unavailable dependencies.

**Sharing mutable mocks between tests**

A previous test may leave unexpected state in a mock. Clear or reset mocks appropriately.

**Creating unrealistic mock data**

A mock response that does not resemble the real API response can hide integration problems.

**Overusing module mocking**

Directly mocking many imported modules can make dependencies difficult to understand and refactor.

**Confusing unit tests with integration tests**

A unit test using mocks does not prove that the actual database, API, or message broker integration works.

# 🗁 Practical Exercise

Build a `ProductService` that depends on a `ProductRepository` and a `NotificationService`.

Implement these operations:

* Retrieve a product by ID.
* Create a product.
* Update product inventory.
* Notify administrators when inventory falls below a configured threshold.

Write unit tests using Jest mocks.

Your tests should verify:

* The product is returned when it exists.
* An error is thrown when the product does not exist.
* A product is created with the expected data.
* Inventory is updated correctly.
* Insufficient inventory cannot become negative.
* Administrators are notified when inventory falls below the threshold.
* Notifications are not sent when inventory remains above the threshold.
* Repository failures are handled correctly.
* Notification failures are handled according to the application's intended business rules.

# 🗁 Knowledge Check

* What is mocking, and why is it useful in unit testing?
* What is the difference between `jest.fn()` and `jest.spyOn()`?
* How do `mockResolvedValue()` and `mockRejectedValue()` differ?
* How can you mock a database repository?
* Why should external API calls usually be mocked in unit tests?
* What is the difference between `mockClear()`, `mockReset()`, and `mockRestore()`?
* How can NestJS providers be replaced during testing?
* Why should integration tests still use real dependencies?
* What problems can excessive mocking introduce?

# 🗁 Key Takeaways

* Mocking replaces real dependencies with controlled implementations.
* It helps isolate application logic and makes unit tests faster and more predictable.
* Jest provides `jest.fn()`, `jest.mock()`, and `jest.spyOn()` for different mocking scenarios.
* Mock dependencies such as repositories, HTTP clients, payment gateways, and notification services.
* Use fake timers when testing time-dependent behavior.
* NestJS supports dependency replacement through its testing module.
* Clear, reset, or restore mocks appropriately between tests.
* Mocking does not replace integration testing; both are important parts of a backend testing strategy.

# 🗁 Further Reading

* [Jest — Mock Functions](https://jestjs.io/docs/mock-functions)
* [Jest — The Jest Object](https://jestjs.io/docs/jest-object)
* [Jest — Timer Mocks](https://jestjs.io/docs/timer-mocks)
* [Jest — ES6 Class Mocks](https://jestjs.io/docs/es6-class-mocks)
* [NestJS — Testing](https://docs.nestjs.com/fundamentals/testing)
