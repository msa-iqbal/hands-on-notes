# End-to-End (E2E) Testing

End-to-End (E2E) testing verifies that an application works correctly across its complete workflow, from the initial user interaction to the final expected outcome.

Unlike unit testing, which focuses on individual units, or integration testing, which focuses on interactions between components, E2E testing evaluates the application as a complete system.

In backend development, E2E tests commonly verify complete HTTP workflows involving routing, middleware, authentication, business logic, databases, caches, message queues, and external dependencies.

# 🗁 What Is E2E Testing?

E2E testing simulates realistic application usage and verifies that all required components work together.

Consider an e-commerce order workflow:

* A customer authenticates.
* The customer browses products.
* The customer adds products to a cart.
* The customer submits an order.
* The backend validates inventory.
* The payment process is initiated.
* The order is persisted.
* The customer receives an order confirmation.

An E2E test verifies that this complete workflow produces the expected result.

<text color="secondary">Example E2E workflow</text>

```text
Client
  |
  v
Authentication
  |
  v
Product API
  |
  v
Shopping Cart
  |
  v
Order API
  |
  v
Business Logic
  |
  +------> Inventory Service
  |
  +------> Payment Service
  |
  v
Database
  |
  v
Order Confirmation
```

The test does not simply verify that individual functions work. It verifies that the entire workflow behaves correctly.

# 🗁 Why E2E Testing Matters

An application can pass all unit and integration tests while still failing during real usage.

For example:

* Authentication middleware may be incorrectly registered.
* An API route may not be connected to its controller.
* A database migration may be missing.
* A frontend request may use an incorrect API endpoint.
* A transaction may fail during a multi-step workflow.
* A background worker may not process a submitted job.
* An environment variable may be missing during deployment.

E2E testing helps identify these system-level problems.

# 🗁 E2E Testing vs Unit Testing vs Integration Testing

| Aspect | Unit Testing | Integration Testing | E2E Testing |
| --- | --- | --- | --- |
| Scope | Individual units | Connected components | Complete workflows |
| Main focus | Logic correctness | Component interactions | System behavior |
| Dependencies | Usually isolated | Real or controlled | Realistic system environment |
| Execution speed | Very fast | Moderate | Usually slower |
| Setup complexity | Low | Moderate | High |
| Failure diagnosis | Usually straightforward | Moderate | Can be difficult |
| Typical example | Calculate order total | Service with database | Complete checkout |

These testing levels complement each other.

A balanced testing strategy uses many fast unit tests, a focused set of integration tests, and a smaller collection of high-value E2E tests.

# 🗁 Types of E2E Testing

**API-Level E2E Testing**

Tests complete application workflows through public API endpoints.

Example:

```text
Register User
     |
     v
Login
     |
     v
Create Order
     |
     v
Retrieve Order
     |
     v
Verify Order Status
```

API-level E2E testing is especially useful for backend systems because it exercises the application through its actual HTTP interface without requiring a browser.

**UI-Level E2E Testing**

Tests workflows through a browser interface.

Example:

```text
Open Website
     |
     v
Login
     |
     v
Browse Products
     |
     v
Add to Cart
     |
     v
Complete Checkout
     |
     v
Verify Confirmation
```

This approach verifies the interaction between frontend and backend components.

**Cross-Service E2E Testing**

Tests workflows that involve multiple independently deployed services.

For example:

```text
Order Service
     |
     v
Message Broker
     |
     v
Payment Service
     |
     v
Inventory Service
     |
     v
Notification Service
```

This is particularly important in distributed architectures and microservices.

# 🗁 E2E Testing Tools

Common tools include:

| Tool | Primary Purpose |
| --- | --- |
| Playwright | Browser and API E2E testing |
| Cypress | Browser-based E2E testing |
| Selenium | Browser automation |
| Supertest | HTTP endpoint testing |
| Jest | Test execution and assertions |
| Vitest | JavaScript and TypeScript testing |
| k6 | Load and performance testing |
| Postman | API workflows and automated collections |

For TypeScript backend applications, Playwright is a strong option because it supports both browser automation and direct API requests.

Supertest is also useful for testing complete HTTP workflows against a Node.js application.

# 🗁 API-Level E2E Testing with Supertest

API-level E2E tests send requests through the application's actual HTTP interface.

Consider an Express application that exposes user registration and authentication endpoints.

Example application:

```typescript
import express from "express";

const app = express();

app.use(express.json());

const users: Array<{
  id: number;
  name: string;
  email: string;
}> = [];

app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      message: "Name and email are required",
    });
  }

  const user = {
    id: users.length + 1,
    name,
    email,
  };

  users.push(user);

  return res.status(201).json(user);
});

app.get("/api/users/:id", (req, res) => {
  const user = users.find(
    (item) => item.id === Number(req.params.id),
  );

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  return res.status(200).json(user);
});

export default app;
```

Create an E2E test:

```typescript
import request from "supertest";
import app from "./app";

describe("User registration workflow", () => {
  beforeEach(() => {
    // Reset application test data.
    users.length = 0;
  });

  it("should register and retrieve a user", async () => {
    const registration = await request(app)
      .post("/api/users")
      .send({
        name: "Alice",
        email: "alice@example.com",
      })
      .expect(201);

    const userId = registration.body.id;

    const response = await request(app)
      .get(`/api/users/${userId}`)
      .expect(200);

    expect(response.body).toMatchObject({
      id: userId,
      name: "Alice",
      email: "alice@example.com",
    });
  });
});
```

This example demonstrates a multi-request workflow.

In a real application, E2E tests should exercise the application's configured middleware, routes, business logic, and persistence layer. The test-data reset should use the application's test database or another controlled state-management mechanism.

# 🗁 E2E Testing with Playwright

Playwright supports browser automation and API testing.

Install Playwright:

```bash
npm install -D @playwright/test
```

Initialize the configuration:

```bash
npx playwright install
```

Create a basic Playwright configuration:

```typescript
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests/e2e",
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "retain-on-failure",
  },
  webServer: {
    command: "npm run start:test",
    url: "http://localhost:3000/health",
    reuseExistingServer: !process.env.CI,
  },
});
```

The `start:test` script should start the application using the E2E test configuration.

Create an API E2E test:

```typescript
import { test, expect } from "@playwright/test";

test("should complete a user registration workflow", async ({
  request,
}) => {
  const registration = await request.post("/api/users", {
    data: {
      name: "Alice",
      email: "alice@example.com",
      password: "StrongPassword123",
    },
  });

  expect(registration.status()).toBe(201);

  const user = await registration.json();

  expect(user.name).toBe("Alice");
  expect(user.email).toBe("alice@example.com");

  const retrieval = await request.get(
    `/api/users/${user.id}`,
  );

  expect(retrieval.status()).toBe(200);

  const retrievedUser = await retrieval.json();

  expect(retrievedUser.id).toBe(user.id);
});
```

This test uses Playwright's API request context to exercise multiple endpoints in sequence.

For a complete application, use the real registration and retrieval workflows with a dedicated test database.

# 🗁 Browser-Based E2E Testing

Browser-based E2E tests verify the interaction between the frontend and backend.

Example login workflow:

```typescript
import { test, expect } from "@playwright/test";

test("should log in successfully", async ({ page }) => {
  await page.goto("/login");

  await page.getByLabel("Email").fill(
    "alice@example.com",
  );

  await page.getByLabel("Password").fill(
    "StrongPassword123",
  );

  await page.getByRole("button", {
    name: "Login",
  }).click();

  await expect(page).toHaveURL(/dashboard/);

  await expect(
    page.getByText("Welcome, Alice"),
  ).toBeVisible();
});
```

This verifies that:

* The login page loads.
* Form fields accept user input.
* The frontend sends the authentication request.
* The backend authenticates the user.
* The application handles the response.
* The user reaches the dashboard.

Browser-based E2E testing is valuable for workflows where frontend and backend behavior must be verified together.

# 🗁 Testing Authentication Workflows

Authentication is a critical E2E testing target.

A complete authentication workflow may include:

```text
Register Account
      |
      v
Verify Account
      |
      v
Login
      |
      v
Receive Access Token
      |
      v
Access Protected Resource
      |
      v
Refresh Token
      |
      v
Logout
```

Important test scenarios:

* Successful registration.
* Duplicate account registration.
* Successful login.
* Invalid credentials.
* Missing authentication token.
* Expired access token.
* Successful token refresh.
* Invalid refresh token.
* Logout and token invalidation where supported.
* Access to protected resources after logout.

Tests should verify actual authentication behavior rather than merely checking that an endpoint returns a successful response.

# 🗁 Testing Business Workflows

E2E testing is particularly useful for business workflows that span multiple operations.

**E-commerce Checkout**

```text
Login
  |
  v
Browse Products
  |
  v
Add to Cart
  |
  v
Apply Coupon
  |
  v
Create Order
  |
  v
Process Payment
  |
  v
Confirm Order
```

**Subscription Management**

```text
Register
   |
   v
Choose Plan
   |
   v
Create Subscription
   |
   v
Process Payment
   |
   v
Activate Subscription
   |
   v
Verify Subscription Status
```

**File Upload Workflow**

```text
Authenticate
     |
     v
Upload File
     |
     v
Validate File
     |
     v
Store Object
     |
     v
Persist Metadata
     |
     v
Retrieve File
     |
     v
Verify Content
```

Each workflow should be tested from the initial operation through its final expected state.

# 🗁 Testing Asynchronous Workflows

Some backend operations do not complete immediately.

Examples include:

* Sending emails.
* Processing uploaded files.
* Generating reports.
* Processing payments.
* Publishing events.
* Running background jobs.

An E2E test should verify the eventual expected result without relying on arbitrary fixed delays.

For example, after submitting an order, a background worker may update its status.

A polling strategy can wait until the expected condition is satisfied.

```typescript
async function waitForOrderStatus(
  getStatus: () => Promise<string>,
  expectedStatus: string,
  timeoutMs = 10000,
): Promise<void> {
  const deadline = Date.now() + timeoutMs;

  while (Date.now() < deadline) {
    const status = await getStatus();

    if (status === expectedStatus) {
      return;
    }

    await new Promise((resolve) =>
      setTimeout(resolve, 200),
    );
  }

  throw new Error(
    `Order did not reach status: ${expectedStatus}`,
  );
}
```

Usage:

```typescript
await waitForOrderStatus(
  () => getOrderStatus(orderId),
  "completed",
);
```

In production test suites, use bounded polling, meaningful failure messages, and a suitable timeout. Avoid arbitrary sleeps when the test can observe the actual application state.

# 🗁 Testing External Services

E2E workflows may depend on third-party services such as:

* Payment gateways.
* Email providers.
* SMS services.
* Cloud storage.
* Identity providers.

Testing directly against production services can introduce unpredictable behavior.

Recommended approaches:

**Sandbox Environments**

Use provider-supported test accounts and environments.

**Service Emulators**

Use local infrastructure that reproduces the external service's behavior.

**Controlled Test Doubles**

Replace external dependencies when the objective is to verify the application's workflow rather than the provider itself.

**Dedicated Test Accounts**

Use isolated accounts and data designed specifically for automated testing.

A useful E2E strategy verifies the application's complete behavior while keeping external side effects controlled.

# 🗁 E2E Test Environment Management

E2E tests should run in an environment that resembles production without using production resources.

Typical environment:

```text
E2E Test Runner
      |
      v
Application Server
      |
      +------> Test Database
      |
      +------> Test Redis
      |
      +------> Test Message Broker
      |
      +------> External Service Sandbox
      |
      v
Test Results
```

Important environment practices:

* Use a dedicated test configuration.
* Use isolated databases and credentials.
* Apply database migrations before testing.
* Seed predictable test data.
* Control third-party integrations.
* Avoid shared mutable state.
* Reset application state between independent workflows.
* Capture logs and traces when tests fail.
* Shut down servers and infrastructure after execution.

# 🗁 Test Data and State Management

E2E tests often depend on multiple records and application states.

Poor test-data management can cause flaky tests and inconsistent results.

Recommended approaches include:

**Database Seeding**

Create predictable initial records before running tests.

**Test Fixtures**

Store reusable data structures for common scenarios.

**Test Factories**

Generate unique records for each test.

**API-Based Setup**

Use dedicated setup endpoints or application services to prepare test state.

**Cleanup**

Delete temporary records after each test or test suite.

Avoid depending on records created by unrelated tests.

For parallel test execution, use isolated database schemas, separate databases, or unique test namespaces where appropriate.

# 🗁 E2E Test Organization

A clean project structure separates E2E tests from unit and integration tests.

Example:

```text
project/
├── src/
│   ├── modules/
│   ├── services/
│   └── app.ts
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│       ├── auth.e2e-spec.ts
│       ├── users.e2e-spec.ts
│       ├── orders.e2e-spec.ts
│       └── payments.e2e-spec.ts
│
├── test/
│   ├── fixtures/
│   ├── factories/
│   └── setup/
│
├── playwright.config.ts
└── package.json
```

Organize E2E tests around meaningful user journeys or business workflows.

# 🗁 E2E Testing in NestJS

NestJS provides testing utilities that can be combined with Supertest to verify application-level HTTP workflows.

Example:

```typescript
import { Test } from "@nestjs/testing";
import { INestApplication } from "@nestjs/common";
import request from "supertest";
import { AppModule } from "../src/app.module";

describe("Users E2E", () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();

    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it("should return users", async () => {
    await request(app.getHttpServer())
      .get("/users")
      .expect(200);
  });
});
```

This example initializes the application module and sends an HTTP request through the NestJS application.

A production-ready E2E setup should also configure test-specific database connections, migrations, fixtures, and cleanup.

# 🗁 E2E Testing in CI/CD

E2E tests should be executed automatically in the deployment pipeline.

A typical workflow:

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
Integration Tests
    |
    v
Build Application
    |
    v
Start Test Environment
    |
    v
Run E2E Tests
    |
    v
Collect Reports
    |
    v
Deployment Decision
```

CI/CD best practices:

* Run critical E2E workflows on every relevant change.
* Use a dedicated test environment.
* Keep test data isolated.
* Capture screenshots, traces, and logs when applicable.
* Retry only when appropriate.
* Investigate flaky tests instead of hiding failures.
* Keep the most important workflows fast enough for frequent execution.

For large applications, additional E2E suites may run against staging environments before production deployment.

# 🗁 Handling Flaky E2E Tests

A flaky test sometimes passes and sometimes fails without a relevant code change.

Common causes include:

* Race conditions.
* Timing assumptions.
* Shared test data.
* Unstable external services.
* Inconsistent environment configuration.
* Uncontrolled asynchronous operations.
* Parallel test interference.

Ways to reduce flakiness:

* Wait for observable application conditions.
* Use isolated test data.
* Avoid fixed delays when possible.
* Control external dependencies.
* Ensure reliable cleanup.
* Use stable selectors in browser tests.
* Keep workflows focused.
* Capture diagnostic information on failure.

Retries can help identify intermittent failures, but they should not replace fixing the underlying problem.

# 🗁 E2E Testing Best Practices

**Test critical business journeys**

Prioritize workflows that are essential to the application.

**Keep the suite focused**

Do not duplicate every unit and integration test at the E2E level.

**Use realistic environments**

Exercise the actual application configuration and important infrastructure.

**Control external side effects**

Avoid sending real emails, charging real payment methods, or modifying production resources.

**Make tests independent**

Each workflow should prepare the state it needs.

**Use observable assertions**

Verify actual outcomes rather than implementation details.

**Test failure scenarios**

Include invalid input, permission failures, dependency outages, and interrupted workflows.

**Collect diagnostics**

Logs, traces, screenshots, and response details make failures easier to investigate.

**Run tests automatically**

Integrate critical E2E tests into CI/CD.

# 🗁 Common E2E Testing Mistakes

* Testing every small function through E2E tests.
* Building an unnecessarily large and slow test suite.
* Using production databases and services.
* Depending on execution order.
* Sharing mutable test data.
* Relying on fixed sleeps for asynchronous operations.
* Ignoring cleanup and resource management.
* Retrying failures without investigating root causes.
* Testing only successful workflows.
* Failing to capture useful debugging information.
* Treating browser testing as the only form of E2E testing.

# 🗁 Practical Exercises

* Create an API-level E2E test for user registration.
* Test a complete authentication workflow.
* Verify protected endpoints using real application middleware.
* Build an order creation and retrieval workflow.
* Test payment processing through a sandbox environment.
* Test a file upload and retrieval workflow.
* Verify asynchronous background job completion.
* Build browser-based E2E tests using Playwright.
* Configure a NestJS E2E test environment.
* Add E2E tests to a CI/CD pipeline.
* Introduce parallel test execution and verify data isolation.
* Investigate and eliminate a deliberately flaky test.

# 🗁 Key Takeaways

* E2E testing verifies complete application workflows.
* It tests the system from an external entry point to the expected final outcome.
* API-level and browser-level E2E tests serve different purposes.
* Playwright, Supertest, and Cypress are useful E2E testing tools.
* Realistic test environments improve confidence in application behavior.
* Asynchronous workflows require condition-based waiting.
* Test data must be predictable and isolated.
* Critical business workflows deserve priority.
* E2E tests complement unit and integration tests rather than replacing them.
* Reliable E2E testing helps prevent system-level failures in production.

# 🗁 Further Reading

* [Playwright Documentation](https://playwright.dev/docs/intro)
* [Playwright API Testing](https://playwright.dev/docs/api-testing)
* [Cypress Documentation](https://docs.cypress.io/)
* [Selenium Documentation](https://www.selenium.dev/documentation/)
* [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
* [Supertest Documentation](https://github.com/ladjs/supertest)
* [Martin Fowler — Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
