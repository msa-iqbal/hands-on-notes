# NestJS End-to-End Testing

End-to-end (E2E) testing verifies an application from the perspective of an external client.

Instead of testing individual methods or selected component interactions, E2E tests execute complete application workflows through its public interfaces.

In NestJS, E2E tests commonly send HTTP requests to a running application instance and verify the responses.

For example, an E2E test for a user management API might:

* Send a request to create a user.
* Verify the HTTP response.
* Retrieve the newly created user.
* Verify the returned data.
* Attempt to retrieve a nonexistent user.
* Verify the expected error response.

This approach helps confirm that controllers, services, middleware, guards, pipes, interceptors, exception filters, and configured infrastructure work together correctly.

# 🗁 Understanding the Purpose of E2E Testing

Consider a typical NestJS request lifecycle:

```text
HTTP Client
    |
    v
Middleware
    |
    v
Guards
    |
    v
Interceptors (Before)
    |
    v
Pipes
    |
    v
Controller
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

An E2E test can exercise this complete workflow.

It verifies more than whether individual methods work. It verifies whether the application behaves correctly when all relevant components interact.

# 🗁 Unit Testing vs Integration Testing vs E2E Testing

These testing approaches operate at different levels.

| Aspect | Unit Testing | Integration Testing | E2E Testing |
| --- | --- | --- | --- |
| Scope | Individual units | Connected components | Complete workflows |
| Dependencies | Mostly mocked | Real or partially mocked | Realistic application environment |
| HTTP server | No | Optional | Usually yes |
| Database | Usually excluded | Often included | Often included |
| Execution speed | Fast | Moderate | Slower |
| Main objective | Verify isolated behavior | Verify component interactions | Verify external application behavior |

A balanced testing strategy uses all three approaches.

# 🗁 Understanding NestJS E2E Testing Tools

NestJS commonly uses the following tools:

| Tool | Responsibility |
| --- | --- |
| Jest | Test runner and assertion framework |
| `@nestjs/testing` | Creates NestJS testing modules |
| Supertest | Sends HTTP requests to the application |
| `INestApplication` | Represents the NestJS application instance |
| `Test.createTestingModule()` | Creates the testing dependency-injection container |

Supertest allows tests to communicate with an HTTP server without manually managing a browser or external HTTP client.

# 🗁 Understanding the Default E2E Test Structure

A NestJS project generated using the CLI commonly includes:

```text
project/
├── src/
│   ├── app.controller.ts
│   ├── app.module.ts
│   └── main.ts
│
├── test/
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
│
├── package.json
└── nest-cli.json
```

The `test/` directory commonly contains E2E test files.

The default E2E test file is:

```text
test/app.e2e-spec.ts
```

# 🗁 Understanding the E2E Testing Workflow

A typical E2E test follows this process:

* Create a testing module.
* Compile the testing module.
* Create a NestJS application instance.
* Apply application configuration.
* Initialize the application.
* Send HTTP requests.
* Verify HTTP responses.
* Close the application.

The application should be initialized before sending requests and closed after the test suite finishes.

# 🗁 Creating a Basic E2E Test

NestJS provides a testing module that can create an application instance.

Example:

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

import {
  INestApplication,
} from '@nestjs/common';

import * as request from 'supertest';

import {
  AppModule,
} from './../src/app.module';

describe('AppController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule =
      await Test.createTestingModule({
        imports: [
          AppModule,
        ],
      }).compile();

    app = moduleFixture.createNestApplication();

    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('/ (GET)', () => {
    return request(app.getHttpServer())
      .get('/')
      .expect(200)
      .expect('Hello World!');
  });
});
```

This test:

* Loads the actual application module.
* Creates a NestJS application instance.
* Initializes the HTTP application.
* Sends a GET request to `/`.
* Verifies the HTTP status and response body.
* Closes the application after testing.

# 🗁 Understanding Supertest

Supertest is an HTTP testing library that makes it easy to send requests and inspect responses.

A basic request:

```typescript
return request(app.getHttpServer())
  .get('/users')
  .expect(200);
```

The `request()` function receives the application's HTTP server.

Common HTTP methods include:

```typescript
request(server).get('/users');

request(server).post('/users');

request(server).put('/users/1');

request(server).patch('/users/1');

request(server).delete('/users/1');
```

Supertest supports request headers, payloads, authentication credentials, and response assertions.

# 🗁 Understanding HTTP Status Assertions

An E2E test should verify that endpoints return the expected HTTP status codes.

Examples:

```typescript
it('should return 200', () => {
  return request(app.getHttpServer())
    .get('/users')
    .expect(200);
});

it('should return 201', () => {
  return request(app.getHttpServer())
    .post('/users')
    .send({
      name: 'Alice',
      email: 'alice@example.com',
    })
    .expect(201);
});

it('should return 404', () => {
  return request(app.getHttpServer())
    .get('/users/999')
    .expect(404);
});
```

The expected status depends on the application's route behavior and HTTP design.

# 🗁 Testing GET Endpoints

GET endpoints retrieve resources.

Example:

```typescript
it('should return all users', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .get('/users')
    .expect(200);

  expect(response.body).toEqual(
    expect.any(Array),
  );
});
```

You can also verify the response structure:

```typescript
expect(response.body).toEqual(
  expect.arrayContaining([
    expect.objectContaining({
      id: expect.any(Number),
      name: expect.any(String),
    }),
  ]),
);
```

Use assertions that match the actual response contract.

# 🗁 Testing POST Endpoints

POST endpoints commonly create resources.

Use `.send()` to provide a request body.

```typescript
it('should create a user', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .post('/users')
    .send({
      name: 'Alice',
      email: 'alice@example.com',
    })
    .expect(201);

  expect(response.body).toMatchObject({
    name: 'Alice',
    email: 'alice@example.com',
  });

  expect(response.body.id).toBeDefined();
});
```

This verifies that the application accepts the request and returns the created resource.

# 🗁 Testing PUT and PATCH Endpoints

PUT and PATCH endpoints update resources.

Example:

```typescript
it('should update a user', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .patch('/users/1')
    .send({
      name: 'Updated Alice',
    })
    .expect(200);

  expect(response.body).toMatchObject({
    id: 1,
    name: 'Updated Alice',
  });
});
```

The test should verify that the intended fields are updated and unrelated fields remain unchanged when that is part of the API contract.

# 🗁 Testing DELETE Endpoints

DELETE endpoints remove resources.

Example:

```typescript
it('should delete a user', () => {
  return request(app.getHttpServer())
    .delete('/users/1')
    .expect(204);
});
```

If the application returns a response body or a different successful status, adjust the assertion accordingly.

A complete workflow can also verify that the resource is no longer available after deletion.

# 🗁 Testing Request Validation

NestJS applications commonly use `ValidationPipe` to validate incoming request data.

An E2E test should verify that invalid requests are rejected through the actual HTTP pipeline.

Example DTO:

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;
}
```

Application configuration:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

Test invalid input:

```typescript
it('should reject invalid user data', () => {
  return request(app.getHttpServer())
    .post('/users')
    .send({
      name: '',
      email: 'invalid-email',
    })
    .expect(400);
});
```

This verifies the actual HTTP validation pipeline rather than testing the DTO independently.

# 🗁 Testing Authentication

Authentication E2E tests verify whether protected endpoints accept valid credentials and reject invalid ones.

A typical authentication workflow:

```text
Client
  |
  v
POST /auth/login
  |
  v
Authentication Service
  |
  v
Access Token
  |
  v
GET /users/profile
  |
  v
Authentication Guard
  |
  v
Protected Resource
```

A test can obtain a token through the login endpoint:

```typescript
it('should access the protected profile', async () => {
  const loginResponse = await request(
    app.getHttpServer(),
  )
    .post('/auth/login')
    .send({
      email: 'alice@example.com',
      password: 'test-password',
    })
    .expect(200);

  const accessToken =
    loginResponse.body.accessToken;

  await request(app.getHttpServer())
    .get('/users/profile')
    .set(
      'Authorization',
      `Bearer ${accessToken}`,
    )
    .expect(200);
});
```

Use dedicated test accounts and controlled credentials.

# 🗁 Testing Authorization

Authorization determines whether an authenticated user has permission to access a resource.

For example, an administrator may access an administrative endpoint while a regular user cannot.

```typescript
it('should reject a regular user', async () => {
  const token = await getUserAccessToken();

  return request(app.getHttpServer())
    .delete('/admin/users/1')
    .set(
      'Authorization',
      `Bearer ${token}`,
    )
    .expect(403);
});
```

The helper `getUserAccessToken()` represents a project-specific function that authenticates a test user and returns a valid access token.

Test different roles and permissions through the actual HTTP interface.

# 🗁 Testing Cookies and Sessions

Applications using cookie-based authentication should verify cookie behavior.

Important scenarios include:

* Successful login sets the expected session cookie.
* Protected endpoints accept a valid session.
* Missing sessions are rejected.
* Invalid or expired sessions are rejected.
* Logout invalidates the session.
* Cookie security attributes are configured correctly.

Example:

```typescript
it('should set a session cookie', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .post('/auth/login')
    .send({
      email: 'alice@example.com',
      password: 'test-password',
    })
    .expect(200);

  expect(response.headers['set-cookie'])
    .toBeDefined();
});
```

Cookie-based authentication tests may require maintaining a session or explicitly forwarding cookies between requests.

# 🗁 Testing Global Pipes, Guards, and Interceptors

Global application components should be configured in the E2E test environment when their behavior is part of the expected application contract.

For example:

```typescript
beforeAll(async () => {
  const moduleFixture = await Test.createTestingModule({
    imports: [
      AppModule,
    ],
  }).compile();

  app = moduleFixture.createNestApplication();

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );

  await app.init();
});
```

Other global components can be registered using the appropriate NestJS application methods.

The goal is to reproduce relevant production application behavior without introducing unnecessary production infrastructure.

# 🗁 Testing Exception Responses

E2E tests should verify the HTTP responses produced by exception handling.

Example:

```typescript
it('should return a structured 404 response', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .get('/users/999')
    .expect(404);

  expect(response.body).toMatchObject({
    statusCode: 404,
    message: expect.any(String),
  });
});
```

The exact response structure depends on the application's exception filters and API error contract.

Also verify that internal stack traces, database details, and secrets are not exposed in production-style responses.

# 🗁 Testing Query Parameters

Query parameters are commonly used for filtering, sorting, and pagination.

Example:

```typescript
it('should filter users by role', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .get('/users')
    .query({
      role: 'admin',
    })
    .expect(200);

  expect(
    response.body.every(
      (user: { role: string }) =>
        user.role === 'admin',
    ),
  ).toBe(true);
});
```

Supertest's `.query()` method builds the query string.

Test valid values, invalid values, missing values, and combinations when relevant.

# 🗁 Testing Request Headers

Use `.set()` to provide request headers.

Example:

```typescript
it('should accept a custom request header', async () => {
  await request(app.getHttpServer())
    .get('/users')
    .set('X-Client-Version', '1.0.0')
    .expect(200);
});
```

This is useful for testing:

* Authorization headers.
* Content types.
* API version headers.
* Custom client metadata.
* Correlation identifiers.

# 🗁 Testing Response Headers

E2E tests can verify response headers.

```typescript
it('should return JSON content', async () => {
  const response = await request(
    app.getHttpServer(),
  )
    .get('/users')
    .expect(200);

  expect(response.headers['content-type'])
    .toContain('application/json');
});
```

Other useful headers to verify include cache directives, security headers, and request correlation identifiers.

# 🗁 Testing Complete User Workflows

A workflow test verifies multiple operations in sequence.

For example, a user management workflow:

```typescript
describe('Users workflow (e2e)', () => {
  let createdUserId: number;

  it('should create a user', async () => {
    const response = await request(
      app.getHttpServer(),
    )
      .post('/users')
      .send({
        name: 'Alice',
        email: 'alice@example.com',
      })
      .expect(201);

    createdUserId = response.body.id;

    expect(createdUserId).toBeDefined();
  });

  it('should retrieve the created user', async () => {
    const response = await request(
      app.getHttpServer(),
    )
      .get(`/users/${createdUserId}`)
      .expect(200);

    expect(response.body).toMatchObject({
      id: createdUserId,
      name: 'Alice',
      email: 'alice@example.com',
    });
  });

  it('should delete the created user', async () => {
    await request(app.getHttpServer())
      .delete(`/users/${createdUserId}`)
      .expect(204);
  });

  it('should no longer find the deleted user', async () => {
    await request(app.getHttpServer())
      .get(`/users/${createdUserId}`)
      .expect(404);
  });
});
```

This example demonstrates a complete resource lifecycle.

In larger test suites, avoid depending on test execution order. Prefer a single workflow test or create and clean up the required resource independently for each test.

# 🗁 Understanding Database Isolation in E2E Tests

E2E tests often interact with a real database.

Use a dedicated test database and ensure that test data cannot affect development or production environments.

Common isolation strategies include:

* Creating a separate database for the test run.
* Applying migrations before testing.
* Creating unique test records.
* Cleaning up records after each test.
* Using transactions where the complete request flow supports them.
* Rebuilding test infrastructure between suites when necessary.

Do not assume that rolling back a transaction in the test process will undo requests executed through a separate database connection.

Choose an isolation strategy that matches the application's database architecture.

# 🗁 Overriding Providers in E2E Tests

Sometimes E2E tests should exercise the complete HTTP pipeline without connecting to certain external systems.

NestJS allows providers to be overridden before compiling the testing module.

Example:

```typescript
const moduleFixture = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
})
  .overrideProvider(EmailService)
  .useValue({
    sendWelcomeEmail: jest.fn().mockResolvedValue(
      undefined,
    ),
  })
  .compile();
```

This preserves the application's module structure while replacing email delivery.

Useful override candidates include:

* Email services.
* Payment gateways.
* Cloud storage clients.
* External API clients.
* Notification services.

Do not override components whose real behavior is the purpose of the test.

# 🗁 Understanding the Application Bootstrap Configuration

A production application may configure global behavior in `main.ts`.

For example:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );

  await app.listen(3000);
}
```

A test that creates an application directly from `TestingModule` does not automatically execute this `bootstrap()` function.

Therefore, reproduce relevant configuration in the E2E setup.

For larger applications, extract reusable configuration into a shared function:

```typescript
export function configureApp(
  app: INestApplication,
) {
  app.setGlobalPrefix('api');

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );
}
```

Production bootstrap:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  configureApp(app);

  await app.listen(3000);
}
```

E2E setup:

```typescript
beforeAll(async () => {
  const moduleFixture = await Test.createTestingModule({
    imports: [
      AppModule,
    ],
  }).compile();

  app = moduleFixture.createNestApplication();

  configureApp(app);

  await app.init();
});
```

Sharing configuration helps keep production and testing behavior consistent.

# 🗁 Understanding Test Timeouts

E2E tests may take longer than unit tests because they initialize application infrastructure and make HTTP requests.

Jest supports test timeout configuration:

```typescript
jest.setTimeout(30000);
```

You can also configure a timeout for a particular test:

```typescript
it(
  'should complete a long-running workflow',
  async () => {
    // Test implementation
  },
  30000,
);
```

Increasing timeouts should not be used to hide slow or hanging application behavior.

Investigate database connections, unresolved promises, background workers, and external service calls when tests consistently take too long.

# 🗁 Running E2E Tests

NestJS projects commonly include a script similar to:

```json
{
  "scripts": {
    "test": "jest",
    "test:e2e": "jest --config ./test/jest-e2e.json"
  }
}
```

Run E2E tests:

```bash
npm run test:e2e
```

Run a specific E2E test file:

```bash
npm run test:e2e -- app.e2e-spec.ts
```

Run tests matching a name:

```bash
npm run test:e2e -- -t "should create a user"
```

The exact command depends on the project's Jest configuration.

# 🗁 Understanding Jest E2E Configuration

A typical Jest E2E configuration might look like:

```json
{
  "moduleFileExtensions": [
    "js",
    "json",
    "ts"
  ],
  "rootDir": "..",
  "testEnvironment": "node",
  "testRegex": ".e2e-spec.ts$",
  "transform": {
    "^.+\\.(t|j)s$": "ts-jest"
  }
}
```

This configuration tells Jest to:

* Recognize JavaScript, JSON, and TypeScript files.
* Use the project root as the test root.
* Execute tests in a Node.js environment.
* Discover files ending in `.e2e-spec.ts`.
* Transform TypeScript files using `ts-jest`.

Existing Nest CLI projects may use a different transformer or configuration format. Keep the test configuration consistent with the installed toolchain.

# 🗁 Understanding E2E Testing in CI/CD

E2E tests are valuable in continuous integration pipelines.

A typical pipeline:

```text
Developer Push
      |
      v
Install Dependencies
      |
      v
Build Application
      |
      v
Run Unit Tests
      |
      v
Start Test Infrastructure
      |
      v
Run Integration Tests
      |
      v
Run E2E Tests
      |
      v
Generate Reports
      |
      v
Deployment Decision
```

A CI environment should provide:

* Test database configuration.
* Required infrastructure services.
* Environment variables.
* Deterministic test data.
* Appropriate test commands.
* Resource cleanup.

Run the same essential test commands locally and in CI to reduce environment-specific failures.

# 🗁 E2E Testing Best Practices

* Test application behavior through public interfaces.
* Focus on important user workflows.
* Use realistic but isolated test infrastructure.
* Keep test data independent.
* Reproduce relevant production application configuration.
* Use a dedicated test database.
* Avoid depending on external production services.
* Override only dependencies outside the test boundary.
* Verify HTTP status codes and response contracts.
* Test authentication and authorization.
* Test validation and error handling.
* Clean up application resources.
* Avoid test execution-order dependencies.
* Keep E2E tests focused and maintainable.
* Run important E2E tests in CI/CD.

# 🗁 Common E2E Testing Mistakes

**Forgetting application initialization**

Requests should not be sent before the NestJS application is initialized.

**Not closing the application**

Unclosed servers and connections can prevent Jest from exiting.

**Using production data**

E2E tests must use isolated test infrastructure.

**Testing too many unrelated workflows in one test**

Large tests become difficult to debug and maintain.

**Relying on external APIs**

Uncontrolled network dependencies can make tests slow and flaky.

**Ignoring bootstrap configuration**

The testing application may behave differently from production if global configuration is missing.

**Depending on test order**

Tests should create and clean up their own required data.

**Overusing E2E tests**

Testing every small business rule through HTTP makes the test suite unnecessarily slow. Use unit and integration tests for lower-level behavior.

# 🗁 Key Takeaways

* E2E testing verifies complete application workflows through public interfaces.
* NestJS E2E tests commonly use Jest, `@nestjs/testing`, and Supertest.
* `Test.createTestingModule()` creates the testing application environment.
* `createNestApplication()` creates an HTTP-capable NestJS application instance.
* `app.init()` initializes the application before requests are sent.
* Supertest sends HTTP requests and verifies responses.
* E2E tests can verify validation, authentication, authorization, and exception handling.
* Relevant production bootstrap configuration should be reproduced in tests.
* Dedicated test infrastructure protects application data.
* Application resources must be closed after testing.
* E2E tests complement unit and integration tests.

# 🗁 Practice Exercises

* Create an E2E test for a basic GET endpoint.
* Test a POST endpoint that creates a resource.
* Verify PUT and PATCH behavior.
* Test a DELETE endpoint.
* Verify request validation.
* Test missing and invalid authentication credentials.
* Test role-based authorization.
* Verify cookie-based session behavior.
* Test response headers.
* Test pagination and filtering.
* Create a complete user registration and retrieval workflow.
* Configure a dedicated E2E test database.
* Override an external email provider.
* Extract reusable application configuration.
* Run E2E tests in a CI pipeline.

The objective is to verify that the application works correctly from an external client's perspective, including its HTTP behavior, request lifecycle, and important business workflows.
