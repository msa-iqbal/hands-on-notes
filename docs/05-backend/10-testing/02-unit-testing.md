# Unit Testing

Unit testing is a software testing technique that verifies the behavior of individual units of an application in isolation.

A unit is typically the smallest independently testable part of a program, such as a function, method, class, or module.

In backend development, unit tests are commonly used to verify business logic, validation rules, calculations, data transformations, and error-handling behavior without depending on real databases, network services, or other external infrastructure.

# 🗁 What Is Unit Testing?

Unit testing focuses on verifying one unit of code at a time.

For example, consider a function that calculates the total price of an order:

```typescript
function calculateTotal(
  price: number,
  quantity: number,
): number {
  return price * quantity;
}
```

A unit test verifies that the function produces the expected result for different inputs.

```typescript
describe("calculateTotal", () => {
  it("should calculate the total price", () => {
    expect(calculateTotal(100, 3)).toBe(300);
  });

  it("should return zero when quantity is zero", () => {
    expect(calculateTotal(100, 0)).toBe(0);
  });
});
```

The function is tested independently without requiring a database, HTTP server, or external service.

# 🗁 Characteristics of Good Unit Tests

A good unit test should have the following characteristics:

**Isolated**

The test should focus on one unit and control its dependencies.

**Fast**

Unit tests should execute quickly so developers can run them frequently.

**Deterministic**

The same test should produce the same result under the same conditions.

**Independent**

A test should not depend on another test executing first.

**Repeatable**

A test should produce consistent results across local development and CI environments.

**Readable**

Test names, setup, inputs, and assertions should make the expected behavior clear.

**Maintainable**

Tests should verify meaningful behavior without depending unnecessarily on implementation details.

# 🗁 Arrange, Act, Assert Pattern

Arrange, Act, Assert (AAA) is a common structure for writing unit tests.

It separates a test into three logical sections.

* **Arrange:** Prepare inputs, dependencies, and initial conditions.
* **Act:** Execute the unit being tested.
* **Assert:** Verify the expected result.

Example:

```typescript
describe("calculateDiscount", () => {
  it("should calculate a 10 percent discount", () => {
    // Arrange
    const price = 200;
    const discount = 10;

    // Act
    const result = calculateDiscount(price, discount);

    // Assert
    expect(result).toBe(180);
  });
});
```

This structure makes tests easier to understand and maintain.

# 🗁 Unit Testing Frameworks

Popular frameworks for Node.js and TypeScript include:

| Framework | Description |
| --- | --- |
| Jest | Full-featured JavaScript testing framework |
| Vitest | Modern testing framework with fast execution |
| Node.js Test Runner | Built-in testing functionality |
| Mocha | Flexible JavaScript test framework |
| Jasmine | Testing framework with built-in assertions and spies |

Jest and Vitest are common choices for TypeScript backend projects.

# 🗁 Jest Fundamentals

Jest provides test discovery, execution, assertions, mocking, and lifecycle hooks.

Install Jest with TypeScript support:

```bash
npm install -D jest ts-jest @types/jest
```

Initialize Jest configuration:

```bash
npx ts-jest config:init
```

A basic configuration may look like this:

```typescript
import type { Config } from "jest";

const config: Config = {
  preset: "ts-jest",
  testEnvironment: "node",
  testMatch: [
    "**/*.spec.ts",
    "**/*.test.ts",
  ],
  clearMocks: true,
  coverageDirectory: "coverage",
};

export default config;
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

Run the tests:

```bash
npm test
```

Run tests in watch mode:

```bash
npm run test:watch
```

Generate coverage reports:

```bash
npm run test:coverage
```

# 🗁 Writing Test Suites

Jest uses `describe()` to organize related tests and `it()` or `test()` to define individual test cases.

Example source file:

```typescript
// calculator.ts

export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}

export function multiply(a: number, b: number): number {
  return a * b;
}
```

Corresponding test file:

```typescript
// calculator.spec.ts

import {
  add,
  subtract,
  multiply,
} from "./calculator";

describe("Calculator", () => {
  describe("add", () => {
    it("should add two numbers", () => {
      expect(add(10, 5)).toBe(15);
    });
  });

  describe("subtract", () => {
    it("should subtract two numbers", () => {
      expect(subtract(10, 5)).toBe(5);
    });
  });

  describe("multiply", () => {
    it("should multiply two numbers", () => {
      expect(multiply(10, 5)).toBe(50);
    });
  });
});
```

This organization groups tests by functionality and makes failures easier to locate.

# 🗁 Assertions and Matchers

Assertions verify whether the actual result matches the expected behavior.

Jest provides many built-in matchers.

**Equality**

```typescript
expect(result).toBe(10);
expect(result).toEqual({ name: "Alice" });
```

`toBe()` checks identity using `Object.is()`, while `toEqual()` recursively compares object properties.

**Truthiness**

```typescript
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();
```

**Numeric comparisons**

```typescript
expect(price).toBeGreaterThan(100);
expect(price).toBeGreaterThanOrEqual(100);
expect(price).toBeLessThan(500);
expect(price).toBeLessThanOrEqual(500);
```

**Arrays and collections**

```typescript
expect(users).toContain("Alice");
expect(users).toHaveLength(3);
expect(users).toContainEqual({
  id: 1,
  name: "Alice",
});
```

**Strings**

```typescript
expect(message).toMatch(/success/i);
expect(message).toContain("completed");
```

**Exceptions**

```typescript
expect(() => {
  throw new Error("Invalid input");
}).toThrow("Invalid input");
```

**Partial object matching**

```typescript
expect(user).toMatchObject({
  name: "Alice",
});
```

Choose matchers that express the behavior being verified rather than making assertions unnecessarily complicated.

# 🗁 Testing Functions

Functions are among the easiest units to test because they usually receive inputs and return outputs.

Consider a function that calculates tax:

```typescript
export function calculateTax(
  amount: number,
  taxRate: number,
): number {
  if (amount < 0 || taxRate < 0) {
    throw new Error("Values cannot be negative");
  }

  return amount * (taxRate / 100);
}
```

Tests:

```typescript
describe("calculateTax", () => {
  it("should calculate tax correctly", () => {
    expect(calculateTax(1000, 15)).toBe(150);
  });

  it("should return zero for a zero tax rate", () => {
    expect(calculateTax(1000, 0)).toBe(0);
  });

  it("should reject a negative amount", () => {
    expect(() => calculateTax(-100, 15))
      .toThrow("Values cannot be negative");
  });

  it("should reject a negative tax rate", () => {
    expect(() => calculateTax(100, -5))
      .toThrow("Values cannot be negative");
  });
});
```

This example covers successful calculations, boundary behavior, and invalid input.

# 🗁 Testing Asynchronous Functions

Backend applications frequently use asynchronous functions for database operations, HTTP requests, file processing, and message handling.

Jest supports asynchronous tests through promises and `async`/`await`.

Example:

```typescript
async function getUserName(
  userId: string,
): Promise<string> {
  const response = await fetch(
    `https://example.com/users/${userId}`,
  );

  if (!response.ok) {
    throw new Error("User not found");
  }

  const user = await response.json() as {
    name: string;
  };

  return user.name;
}
```

Testing a successful result:

```typescript
it("should return the user name", async () => {
  const result = await getUserName("123");

  expect(result).toBe("Alice");
});
```

Testing a rejected promise:

```typescript
it("should reject when the user is unavailable", async () => {
  await expect(
    getUserName("missing"),
  ).rejects.toThrow("User not found");
});
```

In an isolated unit test, the network dependency should be controlled rather than making a real HTTP request. Mocking is covered in more detail in the dedicated mocking documentation.

Always return or await asynchronous operations so that the test runner can correctly track their completion.

# 🗁 Testing Classes

Classes can be tested by creating instances and verifying their public behavior.

Example:

```typescript
export class BankAccount {
  private balance = 0;

  deposit(amount: number): void {
    if (amount <= 0) {
      throw new Error("Deposit must be positive");
    }

    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0 || amount > this.balance) {
      throw new Error("Invalid withdrawal");
    }

    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

Tests:

```typescript
describe("BankAccount", () => {
  let account: BankAccount;

  beforeEach(() => {
    account = new BankAccount();
  });

  it("should start with zero balance", () => {
    expect(account.getBalance()).toBe(0);
  });

  it("should increase balance after deposit", () => {
    account.deposit(500);

    expect(account.getBalance()).toBe(500);
  });

  it("should decrease balance after withdrawal", () => {
    account.deposit(500);
    account.withdraw(200);

    expect(account.getBalance()).toBe(300);
  });

  it("should reject withdrawal exceeding balance", () => {
    expect(() => account.withdraw(100))
      .toThrow("Invalid withdrawal");
  });
});
```

The tests verify the public behavior without accessing the private balance property directly.

# 🗁 Setup and Teardown Hooks

Testing frameworks provide lifecycle hooks for preparing and cleaning up test environments.

Jest provides:

| Hook | Purpose |
| --- | --- |
| `beforeAll()` | Run setup once before a test suite |
| `afterAll()` | Run cleanup once after a test suite |
| `beforeEach()` | Run setup before every test |
| `afterEach()` | Run cleanup after every test |

Example:

```typescript
describe("UserService", () => {
  let service: UserService;

  beforeAll(async () => {
    // Initialize shared test resources
  });

  beforeEach(() => {
    service = new UserService();
  });

  afterEach(() => {
    // Reset test-specific state
  });

  afterAll(async () => {
    // Release shared test resources
  });

  it("should create a user", () => {
    // Test implementation
  });
});
```

Use lifecycle hooks carefully. Shared mutable state can make tests dependent on execution order.

# 🗁 Parameterized Testing

Parameterized testing allows the same test logic to run with multiple input values.

Jest provides `test.each()` and `it.each()`.

Example:

```typescript
describe("isEven", () => {
  it.each([
    [2, true],
    [4, true],
    [7, false],
    [10, true],
    [13, false],
  ])("should return %s -> %s", (value, expected) => {
    expect(isEven(value as number))
      .toBe(expected);
  });
});
```

This technique is useful for:

* Validation rules.
* Mathematical functions.
* Status transitions.
* Permission checks.
* Input normalization.
* Boundary conditions.

Parameterized tests reduce duplication while keeping individual scenarios explicit.

# 🗁 Testing Error Handling

Error handling is an important part of backend business logic.

Tests should verify that invalid operations produce the expected errors.

Example:

```typescript
export function divide(
  numerator: number,
  denominator: number,
): number {
  if (denominator === 0) {
    throw new Error("Division by zero");
  }

  return numerator / denominator;
}
```

Tests:

```typescript
describe("divide", () => {
  it("should divide two numbers", () => {
    expect(divide(20, 5)).toBe(4);
  });

  it("should reject division by zero", () => {
    expect(() => divide(20, 0))
      .toThrow("Division by zero");
  });
});
```

Verify meaningful error properties, such as error type, code, or message, when these are part of the unit's public contract.

# 🗁 Unit Testing Business Logic

Business logic is one of the most valuable areas for unit testing because it represents the rules that make an application behave correctly.

Consider an order service that calculates a discount:

```typescript
interface Order {
  subtotal: number;
  customerType: "regular" | "premium";
}

export function calculateOrderTotal(
  order: Order,
): number {
  const discount =
    order.customerType === "premium" ? 0.1 : 0;

  return order.subtotal * (1 - discount);
}
```

Tests:

```typescript
describe("calculateOrderTotal", () => {
  it("should not discount regular customers", () => {
    expect(
      calculateOrderTotal({
        subtotal: 1000,
        customerType: "regular",
      }),
    ).toBe(1000);
  });

  it("should apply a premium discount", () => {
    expect(
      calculateOrderTotal({
        subtotal: 1000,
        customerType: "premium",
      }),
    ).toBe(900);
  });
});
```

Business-rule tests are especially useful when requirements change frequently.

# 🗁 Testing Pure Functions vs Functions With Side Effects

A pure function produces the same output for the same input and does not modify external state.

Example:

```typescript
function formatName(
  firstName: string,
  lastName: string,
): string {
  return `${firstName} ${lastName}`;
}
```

Pure functions are easy to test because their behavior depends only on their inputs.

Functions with side effects interact with external state or resources.

Examples include:

* Writing to a database.
* Sending an email.
* Publishing a message.
* Modifying files.
* Making HTTP requests.
* Updating shared application state.

These functions require additional control over their dependencies.

A useful architectural practice is to keep business rules in independently testable units and isolate infrastructure operations behind interfaces or adapters.

# 🗁 Unit Testing in NestJS

NestJS provides a testing package with utilities for creating isolated testing modules.

Install the testing package if it is not already included:

```bash
npm install -D @nestjs/testing
```

Consider a simple service:

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class UsersService {
  findUserName(id: string): string {
    return `User ${id}`;
  }
}
```

A basic unit test:

```typescript
import { Test } from "@nestjs/testing";
import { UsersService } from "./users.service";

describe("UsersService", () => {
  let service: UsersService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [UsersService],
    }).compile();

    service = module.get<UsersService>(UsersService);
  });

  it("should return a user name", () => {
    expect(service.findUserName("123"))
      .toBe("User 123");
  });
});
```

The testing module provides dependency injection and configuration similar to a NestJS application module without starting a complete HTTP server.

# 🗁 Unit Testing Best Practices

**Test public behavior**

Prefer verifying the observable behavior of a unit instead of accessing private implementation details.

**Keep tests focused**

A test should verify one logical behavior or scenario.

**Use descriptive names**

Test names should communicate the condition and expected outcome.

**Avoid unnecessary mocking**

Mock only dependencies that need to be isolated or controlled.

**Test edge cases**

Include empty values, missing values, invalid input, maximum values, minimum values, and exceptional conditions.

**Avoid test interdependence**

Each test should prepare its own required state.

**Keep assertions meaningful**

Assertions should detect actual behavioral defects.

**Avoid excessive setup**

Complex setup often indicates that a unit has too many responsibilities or is difficult to isolate.

**Refactor duplicated test logic**

Use factories, helpers, and parameterized tests when they improve readability.

# 🗁 Common Unit Testing Mistakes

* Testing private methods directly without a strong reason.
* Writing tests that merely repeat the implementation.
* Making real HTTP requests in isolated unit tests.
* Forgetting to await asynchronous operations.
* Sharing mutable state across test cases.
* Testing only successful scenarios.
* Using vague test names.
* Writing assertions that do not verify meaningful outcomes.
* Mocking every dependency and losing confidence in real interactions.
* Treating coverage percentages as the only measure of test quality.

# 🗁 Practical Exercises

* Configure Jest or Vitest in a TypeScript project.
* Write unit tests for arithmetic and validation functions.
* Test a class with private state through its public methods.
* Test asynchronous functions and rejected promises.
* Create parameterized tests for input validation.
* Test business rules for an order or payment service.
* Use lifecycle hooks to initialize test objects.
* Write tests for invalid operations and boundary conditions.
* Create a basic NestJS testing module.
* Generate a coverage report and identify untested branches.

# 🗁 Key Takeaways

* Unit testing verifies individual units of application behavior.
* Good unit tests are isolated, fast, deterministic, and maintainable.
* Arrange, Act, Assert provides a clear test structure.
* Jest and Vitest provide powerful tools for testing JavaScript and TypeScript applications.
* Assertions verify expected outcomes.
* Asynchronous tests must correctly await promises.
* Lifecycle hooks help manage setup and cleanup.
* Parameterized testing reduces repetitive test code.
* Business logic is particularly valuable to test independently.
* Meaningful assertions matter more than simply achieving high coverage.

# 🗁 Further Reading

* [Jest Documentation](https://jestjs.io/docs/getting-started)
* [Jest Expect API](https://jestjs.io/docs/expect)
* [Jest Setup and Teardown](https://jestjs.io/docs/setup-teardown)
* [Vitest Documentation](https://vitest.dev/guide/)
* [Node.js Test Runner](https://nodejs.org/api/test.html)
* [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
* [Martin Fowler — Unit Test](https://martinfowler.com/bliki/UnitTest.html)
