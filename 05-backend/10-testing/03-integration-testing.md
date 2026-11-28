# Integration Testing

Integration testing verifies whether multiple software components work together correctly.

While unit testing focuses on individual units in isolation, integration testing focuses on interactions between components, modules, services, and external dependencies.

In backend development, integration testing is particularly important because application behavior often depends on communication between services, databases, queues, caches, authentication systems, and other infrastructure.

# 🗁 What Is Integration Testing?

Integration testing checks whether connected components exchange data and perform operations correctly.

Consider a typical user registration workflow:

* A client sends a registration request.
* A controller receives the request.
* A validation layer checks the input.
* A service applies business rules.
* A repository stores the user.
* A database persists the record.
* The application returns a response.

Unit tests can verify the service's business rules independently. Integration tests verify whether the service, repository, database, and other participating components work together as expected.

<text color="secondary">Example backend integration flow</text>

```text
HTTP Request
     |
     v
Controller
     |
     v
Validation
     |
     v
Service
     |
     v
Repository
     |
     v
Database
     |
     v
HTTP Response
```

# 🗁 Integration Testing vs Unit Testing

| Aspect | Unit Testing | Integration Testing |
| --- | --- | --- |
| Scope | Individual unit | Multiple connected components |
| Dependencies | Usually isolated | Real or controlled dependencies |
| Database | Usually mocked or omitted | Often a real test database |
| Execution speed | Very fast | Usually slower |
| Main objective | Verify individual behavior | Verify component interactions |
| Failure detection | Logic defects | Integration and interaction defects |
| Complexity | Generally low | Generally higher |

Both testing approaches are necessary. Unit tests provide fast feedback about individual behavior, while integration tests establish confidence in how components work together.

# 🗁 Why Integration Testing Matters

Applications can contain individually correct components that fail when connected.

For example:

* A service generates a database query that the repository cannot execute.
* An API sends a field name that the frontend does not expect.
* A transaction does not roll back after an operation fails.
* A cache stores stale data after a database update.
* A message producer publishes an event with an incompatible structure.
* A database constraint rejects data that passed application validation.

Integration testing helps detect these problems before production.

# 🗁 Types of Integration Testing

Integration testing can be organized in several ways.

**Big Bang Integration Testing**

All components are integrated together and tested as one connected system.

Advantages:

* Simple to begin when all components are available.
* Useful for small systems with few dependencies.

Disadvantages:

* Difficult to isolate failures.
* Defects can be difficult to trace.
* Integration problems may appear late.

**Top-Down Integration Testing**

Testing begins with higher-level components and progressively integrates lower-level components.

For example:

```text
API Controller
      |
      v
Service
      |
      v
Repository
      |
      v
Database
```

Lower-level dependencies may initially be replaced with stubs.

**Bottom-Up Integration Testing**

Testing begins with lower-level components and progressively integrates higher-level components.

For example:

```text
Database
    |
    v
Repository
    |
    v
Service
    |
    v
Controller
```

Drivers may be used to simulate higher-level components that have not yet been integrated.

**Incremental Integration Testing**

Components are integrated and tested gradually.

This approach makes failures easier to isolate and is commonly used in modern backend development.

# 🗁 Integration Testing Strategies

Several strategies can be applied depending on the application architecture.

**Component Integration Testing**

Verifies interactions between components inside a single application.

Examples:

* Service and repository.
* Controller and service.
* Cache and data-access layer.

**Database Integration Testing**

Verifies that application code interacts correctly with a real database.

Examples:

* Creating records.
* Updating records.
* Querying related entities.
* Enforcing database constraints.
* Executing transactions.

**API Integration Testing**

Verifies communication between application endpoints and their dependencies.

Examples:

* Authentication and authorization.
* Request validation.
* Response serialization.
* Error handling.
* Database persistence.

**External Service Integration Testing**

Verifies communication with external systems such as payment gateways, email providers, storage services, and identity providers.

**Messaging Integration Testing**

Verifies message production, consumption, acknowledgment, retries, and event processing.

# 🗁 Testing with a Real Database

A real database is often the most reliable way to verify database integration.

Consider a repository that creates and retrieves users.

```typescript
export interface User {
  id: number;
  email: string;
  name: string;
}

export class UserRepository {
  constructor(
    private readonly database: DatabaseClient,
  ) {}

  async create(
    email: string,
    name: string,
  ): Promise<User> {
    return this.database.user.create({
      data: { email, name },
    });
  }

  async findByEmail(
    email: string,
  ): Promise<User | null> {
    return this.database.user.findUnique({
      where: { email },
    });
  }
}
```

An integration test should verify that the repository communicates correctly with the database.

Example using Jest-style test structure and a database client:

```typescript
describe("UserRepository integration", () => {
  let repository: UserRepository;
  let database: DatabaseClient;

  beforeAll(async () => {
    database = await createTestDatabaseClient();
    repository = new UserRepository(database);
  });

  beforeEach(async () => {
    await database.user.deleteMany();
  });

  afterAll(async () => {
    await database.$disconnect();
  });

  it("should create and retrieve a user", async () => {
    await repository.create(
      "alice@example.com",
      "Alice",
    );

    const user = await repository.findByEmail(
      "alice@example.com",
    );

    expect(user).toMatchObject({
      email: "alice@example.com",
      name: "Alice",
    });
  });
});
```

`DatabaseClient` and `createTestDatabaseClient()` represent application-specific database types and setup functions. Replace them with the actual client and test database initialization used by the project.

The important point is that the test executes real database operations instead of mocking the repository's database interactions.

# 🗁 Test Database Management

Integration tests should use a separate test database.

Never allow integration tests to modify production data.

Common approaches include:

**Dedicated Test Database**

Create a separate database specifically for automated tests.

Advantages:

* Easy to understand.
* Supports realistic database behavior.
* Can be reused across test suites.

**Database Transactions**

Wrap each test in a transaction and roll it back after execution.

Advantages:

* Provides efficient cleanup.
* Helps isolate test data.

Considerations:

* The application code must use the same transaction connection.
* Some database operations cannot run inside transactions.
* Transaction behavior differs between database systems.

**Truncation and Cleanup**

Delete test records between test cases.

```typescript
beforeEach(async () => {
  await database.user.deleteMany();
  await database.order.deleteMany();
});
```

For relational databases, respect foreign-key constraints and dependency order when cleaning tables.

**Containerized Databases**

Start a disposable database instance for the test suite.

For example, Testcontainers can provision a PostgreSQL container:

```typescript
import { PostgreSqlContainer } from "@testcontainers/postgresql";

const container = await new PostgreSqlContainer(
  "postgres:16-alpine",
).start();

const connectionString = container.getConnectionUri();
```

The connection string can be used to initialize the application's database client.

Stop the container during cleanup:

```typescript
await container.stop();
```

Containerized databases help create reproducible test environments without depending on a developer's local database installation.

# 🗁 Testing Database Transactions

Transactions are important when multiple database operations must succeed or fail together.

Consider a money transfer:

```typescript
async function transferMoney(
  database: DatabaseClient,
  fromId: number,
  toId: number,
  amount: number,
): Promise<void> {
  await database.$transaction(async (transaction) => {
    await transaction.account.update({
      where: { id: fromId },
      data: {
        balance: { decrement: amount },
      },
    });

    await transaction.account.update({
      where: { id: toId },
      data: {
        balance: { increment: amount },
      },
    });
  });
}
```

An integration test should verify both successful and unsuccessful scenarios.

Successful transfer:

```typescript
it("should transfer money between accounts", async () => {
  await transferMoney(database, 1, 2, 100);

  const sender = await database.account.findUnique({
    where: { id: 1 },
  });

  const receiver = await database.account.findUnique({
    where: { id: 2 },
  });

  expect(sender?.balance).toBe(900);
  expect(receiver?.balance).toBe(600);
});
```

Rollback behavior should also be tested by causing the transaction to fail and verifying that neither account has been partially updated.

The exact implementation depends on the database client and transaction API.

# 🗁 API Integration Testing

API integration tests verify an HTTP endpoint together with its application dependencies.

For Node.js applications, Supertest is commonly used to send HTTP requests to an application.

Install it:

```bash
npm install -D supertest @types/supertest
```

Example Express application:

```typescript
import express from "express";

const app = express();

app.use(express.json());

app.get("/health", (_req, res) => {
  res.status(200).json({
    status: "ok",
  });
});

export default app;
```

Integration test:

```typescript
import request from "supertest";
import app from "./app";

describe("GET /health", () => {
  it("should return application health", async () => {
    const response = await request(app)
      .get("/health")
      .expect(200);

    expect(response.body).toEqual({
      status: "ok",
    });
  });
});
```

This test sends an actual HTTP request through the Express application stack without requiring the test to start a separate network server.

For endpoints connected to a database, use a test database and verify the resulting application behavior.

# 🗁 Testing Authentication and Authorization Integration

Authentication and authorization often involve multiple components:

* Request middleware.
* Token verification.
* User lookup.
* Role or permission checks.
* Protected route execution.

An integration test can verify that these components work together.

Example scenarios:

| Scenario | Expected Result |
| --- | --- |
| Valid access token | Request is authenticated |
| Missing token | `401 Unauthorized` |
| Invalid token | `401 Unauthorized` |
| Expired token | `401 Unauthorized` |
| Valid user without permission | `403 Forbidden` |
| Authorized user | Protected operation succeeds |

Authentication tests should verify actual middleware and authorization behavior rather than testing only isolated token utilities.

# 🗁 Testing External Service Integrations

Backend systems frequently communicate with third-party services.

Examples include:

* Payment gateways.
* Email providers.
* SMS gateways.
* Cloud storage.
* Identity providers.
* External APIs.

A full integration test against a third-party production service is usually undesirable because it may be expensive, slow, unreliable, or destructive.

Common approaches include:

**Local Test Servers**

Use a controlled local HTTP server that behaves like the external dependency.

**Sandbox Environments**

Use a provider's sandbox account or test environment.

**Service Emulators**

Use local emulators that reproduce the behavior of external infrastructure.

**Test Doubles**

Use controlled substitutes when verifying the application's integration boundary is sufficient.

The appropriate approach depends on whether the objective is to verify the application's own integration logic or the actual third-party service behavior.

# 🗁 Testing Message Queue Integration

Message-driven applications depend on producers, brokers, consumers, and message handlers.

Integration tests should verify that messages are published and processed correctly.

Typical scenarios include:

* A producer publishes a message.
* The broker accepts the message.
* A consumer receives the message.
* The handler processes the payload.
* A successful message is acknowledged.
* A failed message follows the retry or dead-letter policy.

For realistic testing, use a dedicated broker instance or a supported containerized environment.

Avoid relying exclusively on mocked message queues when the behavior being tested depends on actual broker configuration or delivery semantics.

# 🗁 Testcontainers for Backend Integration Testing

Testcontainers is a library that provisions disposable infrastructure using containers.

It can be used to test integrations with:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* RabbitMQ.
* Kafka.
* Other container-compatible services.

Example PostgreSQL test setup:

```typescript
import { PostgreSqlContainer } from "@testcontainers/postgresql";

describe("Database integration", () => {
  let container: Awaited<
    ReturnType<PostgreSqlContainer["start"]>
  >;

  beforeAll(async () => {
    container = await new PostgreSqlContainer(
      "postgres:16-alpine",
    ).start();

    process.env.DATABASE_URL =
      container.getConnectionUri();

    // Initialize the application database client
  });

  afterAll(async () => {
    // Disconnect database clients first
    await container.stop();
  });

  it("should connect to PostgreSQL", async () => {
    // Execute a real database query
  });
});
```

This example illustrates the container lifecycle. The application must initialize its database client after the connection string is available.

Testcontainers provides more realistic infrastructure testing than replacing every external dependency with a mock.

# 🗁 Integration Test Environment

A reliable integration test environment should be isolated and reproducible.

Typical components include:

```text
Integration Test Runner
        |
        v
Application Components
        |
        +------> Test Database
        |
        +------> Test Redis
        |
        +------> Test Message Broker
        |
        +------> Mock or Sandbox APIs
```

Recommended environment practices:

* Use separate test credentials.
* Keep production secrets out of test environments.
* Initialize the required infrastructure before tests run.
* Apply database migrations before testing.
* Seed predictable test data.
* Clean up temporary resources.
* Avoid shared mutable data between parallel test suites.
* Use deterministic external-service responses.
* Shut down containers and connections after execution.

# 🗁 Organizing Integration Tests

Keep integration tests distinguishable from unit tests.

Example project structure:

```text
src/
├── modules/
│   └── users/
│       ├── users.controller.ts
│       ├── users.service.ts
│       └── users.repository.ts
│
└── app.ts

test/
├── unit/
│   ├── users.service.spec.ts
│   └── users.repository.spec.ts
│
├── integration/
│   ├── users.integration.spec.ts
│   ├── database.integration.spec.ts
│   └── auth.integration.spec.ts
│
├── fixtures/
│   └── users.fixture.ts
│
└── setup/
    └── test-database.ts
```

A repository may also place tests beside source files. The important point is to maintain a clear distinction between isolated unit tests and tests that require integrated dependencies.

# 🗁 Running Integration Tests in CI/CD

Integration tests should be part of the continuous integration workflow.

A typical pipeline looks like this:

```text
Code Push
    |
    v
Install Dependencies
    |
    v
Static Analysis
    |
    v
Unit Tests
    |
    v
Start Test Infrastructure
    |
    v
Run Database Migrations
    |
    v
Integration Tests
    |
    v
Generate Test Reports
    |
    v
Build Application
```

CI environments may use service containers or Testcontainers to provision dependencies.

Good CI practices include:

* Use predictable infrastructure versions.
* Run migrations against the test database.
* Keep test data isolated.
* Capture logs when tests fail.
* Avoid running destructive tests against shared environments.
* Set reasonable execution timeouts.
* Ensure resources are cleaned up even when tests fail.

# 🗁 Common Integration Testing Mistakes

* Using production databases for testing.
* Testing multiple unrelated behaviors in one test.
* Depending on test execution order.
* Failing to clean up test data.
* Ignoring database migrations.
* Using mocks when actual infrastructure behavior matters.
* Making uncontrolled requests to third-party services.
* Sharing the same test records across parallel workers.
* Forgetting to close database connections or stop containers.
* Treating every integration test as an end-to-end test.

# 🗁 Integration Testing Best Practices

**Test important boundaries**

Focus on interactions between components where integration defects are likely.

**Use realistic dependencies**

Use real databases and brokers when their actual behavior is part of the requirement.

**Keep tests independent**

Each test should create or prepare the data it needs.

**Use disposable infrastructure**

Containers and dedicated test databases help keep environments reproducible.

**Control external systems**

Use sandbox services, local emulators, or test doubles where appropriate.

**Test failure paths**

Verify transaction rollback, connection failures, invalid responses, and message-processing errors.

**Keep execution efficient**

Avoid testing the same behavior repeatedly at multiple levels without a clear reason.

**Automate execution**

Run integration tests consistently in local development and CI pipelines.

# 🗁 Practical Exercises

* Create an integration test for a repository using PostgreSQL.
* Test database insertion, retrieval, update, and deletion.
* Verify that database constraints reject invalid records.
* Test a transaction and confirm rollback behavior.
* Build API integration tests using Supertest.
* Verify authentication and authorization middleware.
* Start a PostgreSQL container using Testcontainers.
* Test a Redis cache together with a database repository.
* Test a message producer and consumer with a real broker.
* Add integration tests to a CI pipeline.
* Run integration tests in parallel and identify possible data-isolation problems.

# 🗁 Key Takeaways

* Integration testing verifies interactions between connected components.
* It detects problems that isolated unit tests cannot identify.
* Database, API, messaging, and external-service integrations are important testing targets.
* Real test infrastructure provides confidence in actual integration behavior.
* Dedicated test databases and disposable containers improve reliability.
* Transactions and data cleanup must be handled carefully.
* Integration tests should be isolated, deterministic, and automated.
* CI pipelines should execute integration tests using controlled infrastructure.

# 🗁 Further Reading

* [Testcontainers Documentation](https://testcontainers.com/)
* [Testcontainers for Node.js](https://node.testcontainers.org/)
* [Jest Documentation](https://jestjs.io/docs/getting-started)
* [Supertest Documentation](https://github.com/ladjs/supertest)
* [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
* [Martin Fowler — Integration Test](https://martinfowler.com/bliki/IntegrationTest.html)
* [Docker Documentation](https://docs.docker.com/)
