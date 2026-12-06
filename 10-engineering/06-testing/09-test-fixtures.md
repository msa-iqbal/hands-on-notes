# Test Fixtures

A **test fixture** is the collection of data, objects, dependencies, and environmental conditions required to execute a test.

Fixtures establish a known starting state so that tests can run consistently and independently.

For example, a test for an e-commerce application might require:

* A registered user.
* A product with a known price.
* An inventory record.
* An existing shopping cart.
* A configured payment dependency.

Instead of recreating this setup manually in every test, developers use fixtures to prepare reusable test environments.

# 🗁 Why Test Fixtures Matter

Test fixtures improve the consistency and maintainability of test suites.

**Consistent test environments**

Every test starts with predictable data and conditions.

**Reduced duplication**

Common setup logic can be shared across multiple tests.

**Improved readability**

Tests can focus on the behavior being verified rather than lengthy setup procedures.

**Test isolation**

Fixtures can establish independent data for each test.

**Simplified cleanup**

Teardown operations can remove temporary data and release resources after execution.

# 🗁 Components of a Test Fixture

A fixture commonly includes four components.

| Component | Responsibility |
|---|---|
| Setup | Creates the required initial state |
| Test data | Supplies input values and records |
| Dependencies | Provides required services or test doubles |
| Teardown | Restores or releases resources |

Example lifecycle:

```mermaid
flowchart TD
    A[Test Starts] --> B[Setup Fixture]
    B --> C[Create Test Data]
    C --> D[Configure Dependencies]
    D --> E[Execute Test]
    E --> F[Verify Assertions]
    F --> G[Teardown Fixture]
    G --> H[Test Completes]
```

Not every fixture needs all four components. Simple tests may only require a small object or predefined value.

# 🗁 Basic Fixture Example

Consider a user service:

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function createUserFixture(): User {
  return {
    id: "user-1",
    name: "Alex",
    email: "alex@example.com",
  };
}
```

A test can use the fixture:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

test("user fixture contains expected data", () => {
  const user = createUserFixture();

  assert.equal(user.id, "user-1");
  assert.equal(user.name, "Alex");
  assert.equal(user.email, "alex@example.com");
});
```

The fixture provides a consistent user object without repeating its construction in every test.

# 🗁 Fixture Factories

A fixture factory is a function that creates test data or objects.

Factories are useful when multiple tests need similar objects with different values.

Example:

```typescript
interface Product {
  id: string;
  name: string;
  price: number;
  stock: number;
}

function createProductFixture(
  overrides: Partial<Product> = {}
): Product {
  return {
    id: "product-1",
    name: "Mechanical Keyboard",
    price: 2500,
    stock: 10,
    ...overrides,
  };
}
```

Create the default fixture:

```typescript
const product = createProductFixture();
```

Create a customized fixture:

```typescript
const expensiveProduct = createProductFixture({
  price: 10000,
});
```

Create an out-of-stock product:

```typescript
const unavailableProduct = createProductFixture({
  stock: 0,
});
```

Fixture factories reduce duplication while allowing individual tests to control relevant data.

# 🗁 Setup and Teardown

Setup prepares the environment before a test or group of tests executes.

Teardown releases resources or restores the environment afterward.

Common setup operations include:

* Creating temporary records.
* Initializing test doubles.
* Preparing database connections.
* Creating temporary directories.
* Configuring environment variables.

Common teardown operations include:

* Removing temporary records.
* Closing database connections.
* Deleting temporary files.
* Restoring modified environment variables.
* Releasing network resources.

# 🗁 Setup and Teardown with Node.js

Node.js's built-in test runner provides lifecycle hooks.

Example:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

let users: User[];

test.beforeEach(() => {
  users = [
    {
      id: "user-1",
      name: "Alex",
      email: "alex@example.com",
    },
  ];
});

test.afterEach(() => {
  users = [];
});

test("fixture contains one user", () => {
  assert.equal(users.length, 1);
  assert.equal(users[0].name, "Alex");
});

test("fixture is recreated for another test", () => {
  assert.equal(users.length, 1);
});
```

`beforeEach` prepares state before each test, while `afterEach` performs cleanup after each test.

The exact lifecycle and concurrency behavior should be considered when choosing shared variables or resources.

# 🗁 Test Fixtures with Jest

Jest provides lifecycle functions for organizing fixtures.

Common functions include:

| Function | Purpose |
|---|---|
| `beforeAll()` | Runs once before tests in a scope |
| `beforeEach()` | Runs before each test |
| `afterEach()` | Runs after each test |
| `afterAll()` | Runs once after tests in a scope |

Example:

```typescript
describe("UserService", () => {
  let user: User;

  beforeEach(() => {
    user = createUserFixture();
  });

  afterEach(() => {
    user = null as unknown as User;
  });

  test("returns the user name", () => {
    expect(user.name).toBe("Alex");
  });
});
```

Use `beforeAll` and `afterAll` for expensive shared resources when sharing is safe. Prefer per-test setup for mutable state that must remain isolated.

# 🗁 Test Fixtures with Vitest

Vitest provides lifecycle hooks similar to Jest.

Example:

```typescript
import {
  beforeEach,
  afterEach,
  describe,
  expect,
  it,
} from "vitest";

describe("ProductService", () => {
  let product: Product;

  beforeEach(() => {
    product = createProductFixture();
  });

  afterEach(() => {
    product = undefined as unknown as Product;
  });

  it("has the default product name", () => {
    expect(product.name).toBe("Mechanical Keyboard");
  });
});
```

Vitest also supports fixture-oriented testing through its testing APIs and extensions. Choose the simplest setup approach that fits the project.

# 🗁 Shared Fixtures vs Isolated Fixtures

Fixtures can be shared across tests or created independently.

**Shared fixture**

A resource is created once and reused by multiple tests.

Advantages:

* Less setup overhead.
* Useful for expensive resources.
* Convenient for immutable reference data.

Disadvantages:

* Mutable state can leak between tests.
* Tests may become order-dependent.
* Parallel execution can introduce conflicts.

**Isolated fixture**

A fresh fixture is created for each test.

Advantages:

* Better test independence.
* Predictable initial state.
* Easier debugging.
* Safer parallel execution.

Disadvantages:

* May require more setup time.
* Expensive resources may need additional management.

For mutable data, isolated fixtures are generally preferable.

# 🗁 Database Fixtures

Database fixtures provide known records for tests that require a database.

Example:

```typescript
const users = [
  {
    id: "user-1",
    name: "Alex",
    email: "alex@example.com",
  },
  {
    id: "user-2",
    name: "Sam",
    email: "sam@example.com",
  },
];

async function seedDatabase(db: Database): Promise<void> {
  await db.user.createMany({
    data: users,
  });
}
```

A test can prepare its database:

```typescript
test("retrieves a seeded user", async () => {
  await seedDatabase(database);

  const user = await database.user.findUnique({
    where: {
      id: "user-1",
    },
  });

  assert.equal(user?.name, "Alex");
});
```

The example uses a Prisma-style database API for illustration.

Common database fixture strategies include:

* Seeding known records.
* Using transactions and rolling them back.
* Creating temporary databases.
* Resetting tables between tests.
* Applying migrations before integration tests.

Database fixtures should preserve referential integrity and avoid conflicts between concurrent tests.

# 🗁 API Fixtures

API fixtures provide predictable request and response data.

Example request fixture:

```typescript
const createUserRequest = {
  name: "Alex",
  email: "alex@example.com",
};
```

Example response fixture:

```typescript
const createUserResponse = {
  id: "user-1",
  name: "Alex",
  email: "alex@example.com",
  createdAt: "2026-01-01T00:00:00.000Z",
};
```

These fixtures are useful for testing:

* Request validation.
* Response serialization.
* API contracts.
* Error responses.
* Pagination.
* Authentication and authorization scenarios.

Keep request and response fixtures aligned with the actual API contract.

# 🗁 File System Fixtures

Some tests require files or directory structures.

A file-system fixture can create temporary resources before a test.

Example:

```typescript
import {
  mkdtemp,
  writeFile,
  rm,
} from "node:fs/promises";

import { tmpdir } from "node:os";
import { join } from "node:path";

test("reads a temporary configuration file", async () => {
  const directory = await mkdtemp(
    join(tmpdir(), "test-config-")
  );

  try {
    const filePath = join(directory, "config.json");

    await writeFile(
      filePath,
      JSON.stringify({
        environment: "test",
      })
    );

    // Execute the application code that reads filePath.
  } finally {
    await rm(directory, {
      recursive: true,
      force: true,
    });
  }
});
```

The `finally` block ensures cleanup is attempted even if the test operation fails.

# 🗁 Fixture Organization

A project should organize fixtures so that they remain discoverable and maintainable.

Example structure:

```text
tests/
├── fixtures/
│   ├── users.ts
│   ├── products.ts
│   ├── orders.ts
│   ├── api-responses.ts
│   └── database.ts
├── unit/
│   ├── user.service.test.ts
│   └── product.service.test.ts
└── integration/
    └── order.repository.test.ts
```

Possible organization strategies:

**Centralized fixtures**

Keep reusable fixtures in a shared directory.

**Feature-based fixtures**

Place fixtures close to the tests that use them.

**Factory-based fixtures**

Create reusable factory functions that generate customized test data.

Choose an organization that matches the project's size and architecture.

# 🗁 Fixture Dependencies

Fixtures can depend on other fixtures.

For example, an order fixture may require a user and products.

```mermaid
flowchart TD
    A[Order Fixture] --> B[User Fixture]
    A --> C[Product Fixture]
    A --> D[Address Fixture]
    B --> E[User Data]
    C --> F[Product Data]
    D --> G[Address Data]
```

Example:

```typescript
interface Order {
  id: string;
  user: User;
  products: Product[];
  total: number;
}

function createOrderFixture(): Order {
  const user = createUserFixture();

  const product = createProductFixture();

  return {
    id: "order-1",
    user,
    products: [product],
    total: product.price,
  };
}
```

Avoid deeply nested fixture dependencies. Excessive coupling makes individual fixtures difficult to understand and customize.

# 🗁 Parameterized Fixtures

Parameterized fixtures allow tests to generate different data based on input.

Example:

```typescript
function createUserFixture(
  id: string,
  name: string,
  email: string
): User {
  return {
    id,
    name,
    email,
  };
}

const admin = createUserFixture(
  "user-1",
  "Alex",
  "alex@example.com"
);

const customer = createUserFixture(
  "user-2",
  "Sam",
  "sam@example.com"
);
```

Parameterization is useful when tests need multiple related records or specific boundary values.

# 🗁 Fixture Cleanup and Resource Management

Poor cleanup can cause test failures and resource leaks.

Examples include:

* Database records remaining between test runs.
* Temporary files accumulating.
* Open connections preventing process termination.
* Environment variables affecting unrelated tests.
* Running background tasks continuing after tests finish.

A reliable cleanup strategy should:

* Use `try/finally` for resources that require explicit release.
* Close database connections.
* Remove temporary files and directories.
* Restore modified global state.
* Avoid deleting resources owned by another test.
* Ensure asynchronous cleanup is awaited.

Cleanup should be reliable even when assertions fail.

# 🗁 Best Practices

* Use fixtures to establish predictable initial conditions.
* Prefer fixture factories for reusable object creation.
* Keep individual fixtures small and focused.
* Create fresh mutable fixtures for independent tests.
* Share immutable data when appropriate.
* Keep setup and teardown responsibilities clear.
* Use realistic data that reflects application contracts.
* Avoid excessive fixture dependencies.
* Clean up temporary resources reliably.
* Keep fixture organization consistent.
* Avoid hiding important test behavior inside complicated setup logic.

# 🗁 Common Mistakes

**Using shared mutable fixtures**

Changes in one test can affect another test.

**Creating overly complicated fixtures**

Large fixture factories with many hidden behaviors make tests difficult to understand.

**Ignoring teardown**

Resources remain open or test data contaminates later runs.

**Using unrealistic fixture data**

Tests may pass with data that production systems would reject.

**Making fixtures too generic**

A single universal fixture can become difficult to customize and maintain.

**Coupling tests to execution order**

Tests should not depend on another test preparing their required data.

**Hiding important setup logic**

Readers should be able to understand the starting conditions of a test without navigating many unrelated helper functions.

# 🗁 Practical Exercise

Create fixtures for a small e-commerce application.

Required fixtures:

* User fixture.
* Product fixture.
* Address fixture.
* Order fixture.
* Database fixture.

Requirements:

* Create reusable factory functions.
* Support optional property overrides.
* Create independent records for separate tests.
* Seed a test database with known records.
* Clean up database records after execution.
* Add tests for valid orders, missing users, and unavailable products.

Suggested project structure:

```text
tests/
├── fixtures/
│   ├── user.fixture.ts
│   ├── product.fixture.ts
│   ├── address.fixture.ts
│   ├── order.fixture.ts
│   └── database.fixture.ts
├── unit/
│   └── order.service.test.ts
└── integration/
    └── order.repository.test.ts
```

# 🗁 Knowledge Check

**What is a test fixture?**

A collection of data, objects, dependencies, and conditions required to execute a test.

**What is the purpose of setup?**

To prepare the initial state required by a test.

**What is the purpose of teardown?**

To clean up resources and restore the environment after testing.

**What is a fixture factory?**

A reusable function that creates test data or objects.

**When should fixtures be isolated?**

When tests use mutable state or need independent starting conditions.

**Why are database fixtures useful?**

They provide predictable records for testing database-dependent behavior.

**Why is cleanup important?**

It prevents resource leaks, state contamination, and unreliable test execution.

# 🗁 Key Takeaways

* Test fixtures establish predictable testing conditions.
* Setup prepares test state, while teardown cleans it up.
* Fixture factories reduce repetitive object construction.
* Shared fixtures are useful for immutable data and expensive resources.
* Isolated fixtures improve test independence.
* Database, API, and file-system fixtures support realistic testing scenarios.
* Fixture dependencies should remain simple and understandable.
* Reliable cleanup is essential for stable test suites.
