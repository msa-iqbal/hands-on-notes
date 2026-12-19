# Integration Testing

Integration testing verifies that multiple software components work correctly when combined.

While unit testing focuses on individual units in isolation, integration testing examines the interactions and communication between components.

A component may work perfectly in isolation but fail when connected to another component because of:

* Incorrect data exchange.
* Incompatible interfaces.
* Database query errors.
* Serialization and deserialization problems.
* Authentication or authorization failures.
* Incorrect configuration.
* Transaction management issues.
* Unexpected dependency behavior.

Integration testing helps identify these problems before they reach production.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain integration testing and its purpose.
* Distinguish unit testing from integration testing.
* Identify integration boundaries.
* Understand different integration testing strategies.
* Test interactions between application components.
* Test database integrations.
* Test REST API integrations.
* Manage test environments and test data.
* Handle asynchronous integration workflows.
* Design reliable integration test suites.

# 🗁 What Is Integration Testing?

Integration testing evaluates whether two or more components communicate and cooperate correctly.

Consider a typical backend application:

* An HTTP controller receives a request.
* A service implements business logic.
* A repository accesses the database.
* The database stores and retrieves information.

Each component might pass its unit tests independently. Integration testing verifies that the components work together.

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Controller"]
    B --> C["Service"]
    C --> D["Repository"]
    D --> E[("Database")]
    E --> D
    D --> C
    C --> B
    B --> F["HTTP Response"]
```

For example, an integration test might verify that creating a user through an API correctly:

* Validates the request.
* Executes the service logic.
* Persists the user in the database.
* Returns the expected HTTP response.
* Makes the stored user available for subsequent retrieval.

# 🗁 Integration Testing vs. Unit Testing

| Aspect | Unit Testing | Integration Testing |
|---|---|---|
| Scope | Individual units | Multiple connected components |
| Dependencies | Usually isolated | Some real dependencies |
| Execution speed | Very fast | Generally slower |
| Main objective | Verify individual behavior | Verify component interactions |
| External systems | Usually replaced or controlled | Often real or test instances |
| Failure diagnosis | Usually straightforward | May involve several components |
| Environment | Minimal | Requires additional configuration |

Example:

**Unit test**

Tests whether `calculateTotal()` returns the correct amount.

**Integration test**

Tests whether an order service retrieves product prices from a repository, calculates the order total, and persists the completed order correctly.

Both testing levels are necessary because they detect different categories of defects.

# 🗁 What Should Be Tested?

Integration tests should focus on boundaries where components communicate.

Common integration boundaries include:

**Application layers**

* Controller to service.
* Service to repository.
* Repository to database.
* Middleware to controller.

**External services**

* Payment gateways.
* Email providers.
* Authentication services.
* Cloud storage.
* Third-party APIs.

**Infrastructure**

* Message brokers.
* Caches.
* Search engines.
* File storage.
* Background job systems.

**Data exchange**

* Request and response formats.
* JSON serialization.
* Database mappings.
* Date and time conversions.
* Enum and type conversions.

Not every internal function needs an integration test. Prioritize boundaries where incorrect communication can produce meaningful failures.

# 🗁 Integration Testing Strategies

Different strategies determine how components are combined and tested.

# 🗁 Big Bang Integration Testing

All components are integrated before testing begins.

```mermaid
flowchart TD
    A["Component A"] --> D["Combined Application"]
    B["Component B"] --> D
    C["Component C"] --> D
    E["Component D"] --> D
    D --> F["Integration Tests"]
```

Advantages:

* Simple to organize in small applications.
* Requires less incremental integration planning.

Disadvantages:

* Defects can be difficult to isolate.
* Integration problems may appear late.
* Many components must be debugged together.

This strategy is generally unsuitable for large systems with complex dependencies.

# 🗁 Top-Down Integration Testing

Testing begins with higher-level components and progressively integrates lower-level components.

Missing lower-level dependencies can be represented using stubs.

```mermaid
flowchart TD
    A["Application Controller"]
    B["Business Service"]
    C["Repository Stub"]
    D["Database Stub"]

    A --> B
    B --> C
    C --> D
```

Advantages:

* High-level application workflows can be tested early.
* Architectural and orchestration problems become visible.

Disadvantages:

* Lower-level components may initially be represented by simplified implementations.
* Detailed infrastructure behavior is tested later.

# 🗁 Bottom-Up Integration Testing

Testing begins with lower-level components and progressively integrates higher-level components.

Drivers may be used to invoke components that do not yet have their actual callers.

```mermaid
flowchart BT
    A["Database"]
    B["Repository"]
    C["Service"]
    D["Controller"]
    E["Test Driver"]

    A --> B
    B --> C
    C --> D
    E --> D
```

Advantages:

* Infrastructure and foundational components can be validated early.
* Database and repository defects can be identified before higher-level integration.

Disadvantages:

* Complete application workflows may not be available initially.
* Temporary drivers may be required.

# 🗁 Incremental Integration Testing

Components are integrated progressively, and each new connection is tested.

```mermaid
flowchart TD
    A["Integrate Component A"] --> B["Test A"]
    B --> C["Integrate Component B"]
    C --> D["Test A + B"]
    D --> E["Integrate Component C"]
    E --> F["Test A + B + C"]
    F --> G["Continue Integration"]
```

Advantages:

* Defects are easier to isolate.
* Integration problems are discovered earlier.
* Testing can follow the development sequence.

Incremental integration is commonly preferred in modern software projects.

# 🗁 Testing Application Layers

A layered application often separates responsibilities into controllers, services, repositories, and databases.

An integration test can verify the interaction between these layers.

Consider this application structure:

```text
src/
├── controllers/
│   └── user.controller.js
├── services/
│   └── user.service.js
├── repositories/
│   └── user.repository.js
└── database/
    └── connection.js

test/
└── integration/
    └── user.integration.test.js
```

Repository implementation:

```javascript
export class UserRepository {
  constructor(database) {
    this.database = database;
  }

  async create(user) {
    return this.database.user.create({
      data: user
    });
  }

  async findByEmail(email) {
    return this.database.user.findUnique({
      where: { email }
    });
  }
}
```

Service implementation:

```javascript
export class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  async register(user) {
    const existingUser =
      await this.userRepository.findByEmail(user.email);

    if (existingUser) {
      throw new Error("Email already registered");
    }

    return this.userRepository.create(user);
  }
}
```

An integration test should use a real repository and an appropriate test database to verify that the service and repository cooperate correctly.

# 🗁 Database Integration Testing

Database integration testing verifies that application code communicates correctly with a database.

Important scenarios include:

* Creating records.
* Retrieving records.
* Updating records.
* Deleting records.
* Query filtering.
* Sorting and pagination.
* Unique constraints.
* Foreign key constraints.
* Transactions.
* Rollbacks.
* Null values.
* Data type conversions.
* Database migrations.

A repository might contain valid-looking SQL but still fail because of incorrect column names, constraints, or database-specific behavior.

# 🗁 Using a Test Database

A dedicated test database provides a controlled environment for integration tests.

A typical workflow is:

```mermaid
flowchart TD
    A["Start Test Suite"] --> B["Connect to Test Database"]
    B --> C["Apply Migrations"]
    C --> D["Prepare Test Data"]
    D --> E["Execute Integration Tests"]
    E --> F["Verify Database Results"]
    F --> G["Clean Up Test Data"]
    G --> H["Close Database Connection"]
```

Recommended practices:

* Never run destructive integration tests against production databases.
* Use a dedicated database or isolated database instance.
* Apply the same migrations used by the application.
* Keep test data predictable.
* Clean up records created during tests.
* Close database connections after execution.
* Use transactions when they provide reliable isolation.
* Ensure tests do not interfere with each other.

# 🗁 Example: Testing a Database Repository

Consider a repository that creates and retrieves users.

```javascript
export class UserRepository {
  constructor(database) {
    this.database = database;
  }

  async create(user) {
    return this.database.user.create({
      data: user
    });
  }

  async findByEmail(email) {
    return this.database.user.findUnique({
      where: { email }
    });
  }
}
```

An integration test using Node.js and a database client might look like this:

```javascript
import { test, before, after } from "node:test";
import assert from "node:assert/strict";

import { PrismaClient } from "@prisma/client";
import { UserRepository } from "../../src/repositories/user.repository.js";

const database = new PrismaClient();
const repository = new UserRepository(database);

before(async () => {
  await database.$connect();
});

after(async () => {
  await database.user.deleteMany({
    where: {
      email: {
        in: ["integration@example.com"]
      }
    }
  });

  await database.$disconnect();
});

test("creates and retrieves a user", async () => {
  const created = await repository.create({
    email: "integration@example.com",
    name: "Integration User"
  });

  const retrieved = await repository.findByEmail(
    "integration@example.com"
  );

  assert.equal(created.email, "integration@example.com");
  assert.equal(retrieved.name, "Integration User");
});
```

This example assumes that the Prisma schema contains the corresponding user model and that a dedicated test database is configured.

For larger test suites, use isolated records or database cleanup strategies that prevent concurrent tests from modifying the same data.

# 🗁 Testing REST API Integrations

API integration testing verifies the behavior of an HTTP application through its public endpoints.

It can validate:

* HTTP methods.
* URL paths.
* Request headers.
* Authentication.
* Request validation.
* Response status codes.
* Response bodies.
* Content types.
* Error responses.
* Database persistence.

Consider a user registration endpoint:

```text
POST /api/users
```

Request:

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

Expected response:

```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

The exact ID depends on the test database and should not be hardcoded unless the test controls it.

# 🗁 Example: Testing an Express API

Consider a simple Express application:

```javascript
import express from "express";

export function createApp(userService) {
  const app = express();

  app.use(express.json());

  app.post("/api/users", async (req, res, next) => {
    try {
      const user = await userService.register(req.body);

      res.status(201).json(user);
    } catch (error) {
      next(error);
    }
  });

  return app;
}
```

An integration test can start the application on an ephemeral local port and send an HTTP request.

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";

import { createServer } from "node:http";
import { createApp } from "../../src/app.js";

test("registers a user through the HTTP endpoint", async () => {
  const userService = {
    async register(user) {
      return {
        id: 1,
        ...user
      };
    }
  };

  const server = createServer(createApp(userService));

  await new Promise((resolve) => {
    server.listen(0, "127.0.0.1", resolve);
  });

  try {
    const address = server.address();
    const response = await fetch(
      `http://127.0.0.1:${address.port}/api/users`,
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          name: "Alice",
          email: "alice@example.com"
        })
      }
    );

    const body = await response.json();

    assert.equal(response.status, 201);
    assert.equal(body.name, "Alice");
    assert.equal(body.email, "alice@example.com");
  } finally {
    await new Promise((resolve, reject) => {
      server.close((error) => {
        if (error) reject(error);
        else resolve();
      });
    });
  }
});
```

This test exercises the HTTP server, Express middleware, routing, request parsing, and response serialization. The service is controlled rather than connected to a real database, so this is an HTTP-layer integration test rather than a complete database-backed workflow test.

# 🗁 Testing External API Integrations

Applications frequently depend on third-party APIs.

Examples include:

* Payment processing.
* Email delivery.
* SMS providers.
* Identity providers.
* Shipping services.
* Cloud storage.

Testing against a real external provider can be expensive, slow, rate-limited, or unpredictable.

A practical strategy is to separate two types of testing:

**Controlled integration tests**

Use a local fake server or controlled HTTP responses to verify request construction, response parsing, and error handling.

**Provider verification tests**

Use a provider's sandbox environment to validate actual compatibility with the external service.

Example:

```javascript
export async function fetchProduct(apiClient, productId) {
  const response = await apiClient.get(
    `/products/${productId}`
  );

  if (!response.ok) {
    throw new Error("Unable to fetch product");
  }

  return response.json();
}
```

A controlled test server can verify that the application sends the correct request and handles different HTTP responses.

# 🗁 Contract Testing

Contract testing verifies that two connected systems agree on their communication contract.

A contract defines expectations such as:

* Endpoint paths.
* HTTP methods.
* Request fields.
* Response fields.
* Data types.
* Status codes.
* Error formats.
* Required headers.

For example, a consumer may expect:

```json
{
  "id": 10,
  "name": "Alice"
}
```

If the provider changes `id` from a number to an object, the consumer may break even though both systems work independently.

Contract tests help detect incompatible changes without requiring every consumer and provider to run together in a complete environment.

Tools such as Pact support consumer-driven contract testing.

# 🗁 Message Queue Integration Testing

Distributed applications often communicate asynchronously through message brokers.

Examples include:

* RabbitMQ.
* Apache Kafka.
* Amazon SQS.
* Redis Streams.

Integration testing should verify:

* Correct message publication.
* Message serialization.
* Routing and topic selection.
* Consumer processing.
* Acknowledgement behavior.
* Retry behavior.
* Dead-letter handling.
* Duplicate-message handling.
* Idempotency.

A typical asynchronous workflow:

```mermaid
sequenceDiagram
    participant API
    participant Broker as Message Broker
    participant Worker
    participant DB as Database

    API->>Broker: Publish OrderCreated
    Broker-->>API: Acknowledgement
    Broker->>Worker: Deliver Message
    Worker->>DB: Save Order
    DB-->>Worker: Success
    Worker-->>Broker: Acknowledge Message
```

A robust test should verify the observable result of message processing rather than relying only on the fact that a message was published.

Because message processing is asynchronous, tests should use controlled completion conditions rather than arbitrary sleep intervals.

# 🗁 Testing Caches and External Storage

Caches and storage services introduce additional integration boundaries.

Cache integration tests may verify:

* Cache insertion.
* Cache retrieval.
* Cache expiration.
* Cache invalidation.
* Cache misses.
* Serialization.
* Fallback to the primary data source.

Storage integration tests may verify:

* File upload.
* File retrieval.
* Object metadata.
* Access permissions.
* Deletion.
* Error handling.
* File content integrity.

For reliable tests, use isolated test instances or compatible local implementations when appropriate.

# 🗁 Test Doubles in Integration Testing

Test doubles replace or simulate dependencies during testing.

Common types include:

| Type | Purpose |
|---|---|
| Dummy | Passed into code but not actively used |
| Stub | Provides predefined responses |
| Fake | Provides a simplified working implementation |
| Spy | Records information about interactions |
| Mock | Verifies expected interactions |

Integration testing generally uses more real components than unit testing, but test doubles can still be useful for dependencies outside the integration boundary.

For example, an API-to-database integration test may use a real database while replacing an external payment provider with a controlled fake.

The next testing documents explain these techniques in detail.

# 🗁 Managing Test Data

Test data strongly influences integration test reliability.

Good test data should be:

* Predictable.
* Relevant to the tested scenario.
* Isolated between tests.
* Easy to create and remove.
* Free from production-sensitive information.
* Consistent with database constraints.

Common strategies include:

**Seed data**

Insert known records before running tests.

**Factories**

Create test objects using reusable factory functions.

**Fixtures**

Load predefined data representing specific scenarios.

**Transactions**

Run tests inside transactions and roll back changes when the architecture and database support the approach reliably.

**Dedicated schemas or databases**

Provide stronger isolation between test executions.

Avoid relying on data left behind by previous test runs.

# 🗁 Test Environment Management

Integration tests require more infrastructure than unit tests.

A test environment may include:

```mermaid
flowchart TD
    A["Integration Test Runner"]
    B["Application"]
    C[("Test Database")]
    D["Mock HTTP Server"]
    E["Message Broker"]
    F["Cache Service"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
```

Common environment-management approaches include:

* Docker Compose.
* Testcontainers.
* Dedicated CI services.
* In-memory databases where behavior is sufficiently compatible.
* Local service emulators.

The test environment should resemble production in the areas that matter to the integration being verified.

For example, using SQLite to test an application deployed on PostgreSQL may miss PostgreSQL-specific SQL behavior, data types, constraints, or transaction semantics.

# 🗁 Parallel Integration Testing

Parallel execution can reduce the total duration of a test suite.

However, integration tests can conflict when they share:

* Database records.
* Database schemas.
* Ports.
* Temporary files.
* Queue names.
* Cache keys.
* External service accounts.

Strategies for safe parallel execution include:

* Generate unique test identifiers.
* Use isolated databases or schemas.
* Allocate separate temporary resources.
* Avoid global mutable fixtures.
* Ensure cleanup is scoped to the test.
* Control concurrency when resources cannot be isolated.

Parallelism should improve execution time without sacrificing determinism.

# 🗁 Common Integration Testing Problems

**Environment mismatch**

Tests pass locally but fail in production because infrastructure or configuration differs.

**Shared database state**

Multiple tests modify the same records and interfere with one another.

**Uncontrolled external dependencies**

Tests depend on third-party services that are unavailable or unpredictable.

**Insufficient cleanup**

Temporary records and resources remain after test execution.

**Overuse of mocks**

Tests replace the very integration they are supposed to verify.

**Flaky asynchronous tests**

Tests rely on arbitrary waiting periods instead of observable completion conditions.

**Incompatible test databases**

A simplified database engine behaves differently from the production database.

**Poor failure diagnostics**

Tests provide insufficient information to identify which boundary failed.

# 🗁 Integration Testing Workflow

A practical integration testing workflow:

```mermaid
flowchart TD
    A["Identify Integration Boundaries"] --> B["Select Real and Controlled Dependencies"]
    B --> C["Prepare Test Environment"]
    C --> D["Apply Migrations and Seed Data"]
    D --> E["Execute Integration Scenario"]
    E --> F["Verify Interactions and Results"]
    F --> G{"Test Passed?"}
    G -->|No| H["Inspect Logs and Component Boundaries"]
    H --> I["Correct Defect or Test Setup"]
    I --> E
    G -->|Yes| J["Clean Up Test Resources"]
    J --> K["Run Complete Test Suite"]
    K --> L["Integrate into CI Pipeline"]
```

# 🗁 Continuous Integration

Integration tests should run automatically in the software delivery pipeline.

A typical CI workflow:

```mermaid
flowchart TD
    A["Developer Pushes Changes"] --> B["Install Dependencies"]
    B --> C["Run Static Checks"]
    C --> D["Run Unit Tests"]
    D --> E["Start Test Services"]
    E --> F["Run Integration Tests"]
    F --> G["Generate Test Reports"]
    G --> H{"All Checks Passed?"}
    H -->|Yes| I["Continue Build Pipeline"]
    H -->|No| J["Fail Pipeline and Report Errors"]
```

Integration tests can run:

* On every pull request.
* On every commit to important branches.
* Before deployment.
* On a scheduled basis for expensive environments.

Keep the test suite focused enough to provide useful feedback within an acceptable development cycle.

# 🗁 Practical Exercise

Build an integration test suite for a simple user management API.

Requirements:

* Create a user.
* Retrieve a user by ID.
* Update a user's name.
* Reject duplicate email addresses.
* Reject invalid input.
* Delete a user.
* Verify that deleted users cannot be retrieved.
* Persist data in a dedicated test database.

Suggested test scenarios:

| Scenario | Expected Result |
|---|---|
| Create a valid user | HTTP 201 |
| Retrieve an existing user | HTTP 200 |
| Retrieve an unknown user | HTTP 404 |
| Update an existing user | HTTP 200 |
| Register a duplicate email | HTTP 409 |
| Submit invalid user data | HTTP 400 |
| Delete an existing user | HTTP 204 |
| Retrieve a deleted user | HTTP 404 |

Additional tasks:

* Run the tests against the same database engine used in production.
* Add a cleanup strategy.
* Execute the suite in CI.
* Run tests concurrently and investigate any shared-state problems.

# 🗁 Integration Testing Checklist

* [ ] Identify important component boundaries.
* [ ] Verify communication between connected components.
* [ ] Use a dedicated test environment.
* [ ] Use the appropriate database engine.
* [ ] Apply production-equivalent migrations.
* [ ] Test successful and unsuccessful scenarios.
* [ ] Verify request and response formats.
* [ ] Verify persistence and retrieval.
* [ ] Test transactions and constraints where relevant.
* [ ] Control external dependencies.
* [ ] Use predictable test data.
* [ ] Prevent tests from sharing mutable state.
* [ ] Clean up temporary resources.
* [ ] Verify asynchronous processing.
* [ ] Integrate tests into CI.
* [ ] Review failures and flaky behavior.

# 🗁 Knowledge Check

**What is the main purpose of integration testing?**

To verify that connected components communicate and work together correctly.

**How is integration testing different from unit testing?**

Unit testing verifies individual units in isolation, while integration testing verifies interactions between multiple components.

**What is incremental integration testing?**

A strategy in which components are progressively integrated and tested as the system develops.

**Why should integration tests use a dedicated database?**

To prevent test execution from modifying production data and to provide predictable, isolated test conditions.

**What is contract testing?**

Testing whether communicating systems agree on their expected interfaces, request formats, and response formats.

**Why are arbitrary sleep intervals problematic in asynchronous tests?**

They make tests slow and unreliable because elapsed time does not guarantee that the required operation has completed.

**Should integration tests mock every dependency?**

No. They should use real components for the integration boundary being verified and controlled dependencies where external behavior is unnecessary or unpredictable.

# 🗁 Key Takeaways

* Integration testing verifies interactions between connected software components.
* It complements unit testing by detecting communication and compatibility defects.
* Big bang, top-down, bottom-up, and incremental are common integration strategies.
* Database integration tests verify persistence, constraints, queries, and transactions.
* API integration tests verify HTTP behavior and application workflows.
* Contract testing protects communication compatibility between independently developed systems.
* Message queues, caches, and external services introduce important integration boundaries.
* Dedicated environments and predictable test data improve reliability.
* Cleanup and isolation are essential for repeatable integration tests.
* Integration tests should be automated as part of the CI pipeline.
