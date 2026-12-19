# API Testing

API testing verifies that an application's Application Programming Interfaces (APIs) behave correctly, reliably, and securely.

In backend development, APIs expose application functionality to clients, frontend applications, mobile applications, other backend services, and external integrations.

API testing focuses on verifying how an API accepts requests, processes input, applies business rules, communicates with dependencies, and returns responses.

It helps ensure that API endpoints work according to their documented contracts and expected behavior.

# 🗁 What Is API Testing?

API testing is a form of software testing that evaluates an API directly, typically through HTTP requests or other supported communication protocols.

Unlike UI testing, API testing does not require interacting with buttons, forms, or browser interfaces.

Instead, tests communicate directly with API endpoints and inspect their responses.

For example, consider a user registration endpoint:

```http
POST /api/users
Content-Type: application/json
```

Request body:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "password": "StrongPassword123"
}
```

Expected response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

An API test verifies that the endpoint:

* Accepts valid input.
* Rejects invalid input.
* Creates the user correctly.
* Returns the expected HTTP status.
* Produces the expected response structure.
* Does not expose sensitive information.
* Handles unexpected conditions appropriately.

# 🗁 Why API Testing Matters

APIs are critical boundaries between software components.

An API defect can affect frontend applications, mobile clients, third-party integrations, and other backend services.

API testing helps identify:

* Incorrect HTTP status codes.
* Invalid response structures.
* Missing or incorrect validation.
* Authentication failures.
* Authorization defects.
* Incorrect business logic.
* Database persistence problems.
* Unexpected error responses.
* Breaking changes in API contracts.
* Performance and reliability problems.

# 🗁 Types of API Testing

**Functional Testing**

Verifies that API endpoints perform their intended operations.

Examples:

* Creating a user.
* Retrieving an order.
* Updating a profile.
* Deleting a resource.

**Validation Testing**

Verifies that API requests accept valid input and reject invalid input.

Examples:

* Missing required fields.
* Invalid email addresses.
* Unsupported data types.
* Values outside allowed ranges.

**Authentication Testing**

Verifies that identity and authentication mechanisms work correctly.

Examples:

* Valid access tokens.
* Missing credentials.
* Invalid tokens.
* Expired tokens.

**Authorization Testing**

Verifies that authenticated users can access only the resources and operations they are permitted to use.

Examples:

* Role-based access.
* Resource ownership.
* Permission checks.
* Administrative operations.

**Negative Testing**

Verifies how an API behaves when it receives invalid requests or encounters failures.

Examples:

* Malformed JSON.
* Missing resources.
* Duplicate records.
* Unsupported HTTP methods.

**Performance Testing**

Evaluates API behavior under different workloads.

Examples:

* Response time.
* Throughput.
* Concurrent requests.
* Resource consumption.

**Security Testing**

Identifies vulnerabilities in API authentication, authorization, validation, data exposure, and request handling.

# 🗁 Understanding HTTP Methods in API Testing

HTTP methods define the intended operation of an API request.

| Method | Purpose | Example |
| --- | --- | --- |
| GET | Retrieve a resource | `GET /api/users/101` |
| POST | Create a resource or trigger an operation | `POST /api/users` |
| PUT | Replace a resource | `PUT /api/users/101` |
| PATCH | Partially update a resource | `PATCH /api/users/101` |
| DELETE | Delete a resource | `DELETE /api/users/101` |
| HEAD | Retrieve response headers without a response body | `HEAD /api/users/101` |
| OPTIONS | Discover supported communication options | `OPTIONS /api/users` |

API tests should verify that endpoints use HTTP methods consistently with their intended semantics.

# 🗁 HTTP Status Code Testing

HTTP status codes communicate the result of an API request.

Common status codes include:

| Status | Meaning | Typical Scenario |
| --- | --- | --- |
| 200 | OK | Successful retrieval or operation |
| 201 | Created | Resource successfully created |
| 202 | Accepted | Request accepted for asynchronous processing |
| 204 | No Content | Successful operation without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate or conflicting operation |
| 422 | Unprocessable Content | Request content fails semantic validation |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream service timeout |

The expected status code should be defined by the API contract and applied consistently.

# 🗁 API Testing Tools

Several tools are commonly used to test backend APIs.

| Tool | Purpose |
| --- | --- |
| Postman | Manual API testing and automated collections |
| Insomnia | API request development and testing |
| Bruno | Git-friendly API client |
| cURL | Command-line HTTP requests |
| Supertest | HTTP endpoint testing in Node.js |
| Jest | Test execution and assertions |
| Vitest | Fast JavaScript and TypeScript testing |
| Playwright APIRequest | API testing through Playwright |
| REST Assured | Java-based API testing |
| k6 | API load and performance testing |

The appropriate tool depends on whether the objective is manual exploration, automated regression testing, integration testing, or performance testing.

# 🗁 Manual API Testing with cURL

cURL allows developers to send HTTP requests directly from the command line.

**GET Request**

```bash
curl -X GET http://localhost:3000/api/users
```

**GET Request with Headers**

```bash
curl -X GET http://localhost:3000/api/users/101 \
  -H "Accept: application/json"
```

**POST Request**

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com"
  }'
```

**PUT Request**

```bash
curl -X PUT http://localhost:3000/api/users/101 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice Updated",
    "email": "alice@example.com"
  }'
```

**PATCH Request**

```bash
curl -X PATCH http://localhost:3000/api/users/101 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice Updated"
  }'
```

**DELETE Request**

```bash
curl -X DELETE http://localhost:3000/api/users/101
```

**Authenticated Request**

```bash
curl -X GET http://localhost:3000/api/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

These requests are useful for manually exploring API behavior before writing automated tests.

# 🗁 API Testing with Supertest

Supertest is a Node.js library that allows tests to send HTTP requests to application servers.

It integrates well with Jest and other JavaScript testing frameworks.

Install the dependencies:

```bash
npm install -D jest ts-jest supertest @types/jest @types/supertest
```

Consider the following Express application:

```typescript
import express from "express";

const app = express();

app.use(express.json());

const users = [
  {
    id: 1,
    name: "Alice",
    email: "alice@example.com",
  },
];

app.get("/api/users", (_req, res) => {
  res.status(200).json(users);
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

Create an API test:

```typescript
import request from "supertest";
import app from "./app";

describe("Users API", () => {
  it("should return all users", async () => {
    const response = await request(app)
      .get("/api/users")
      .expect(200);

    expect(response.body).toEqual([
      {
        id: 1,
        name: "Alice",
        email: "alice@example.com",
      },
    ]);
  });

  it("should return a user by ID", async () => {
    const response = await request(app)
      .get("/api/users/1")
      .expect(200);

    expect(response.body).toMatchObject({
      id: 1,
      name: "Alice",
    });
  });

  it("should return 404 for a missing user", async () => {
    const response = await request(app)
      .get("/api/users/999")
      .expect(404);

    expect(response.body).toEqual({
      message: "User not found",
    });
  });
});
```

Supertest sends requests through the application and allows tests to inspect status codes, headers, and response bodies.

This example uses an in-memory array. Tests for a database-backed API should use a dedicated test database when database integration is part of the behavior being verified.

# 🗁 Testing POST Endpoints

POST endpoints commonly create resources or initiate operations.

Consider a user creation endpoint:

```typescript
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
```

Tests:

```typescript
describe("POST /api/users", () => {
  it("should create a user", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "Bob",
        email: "bob@example.com",
      })
      .expect(201);

    expect(response.body).toMatchObject({
      name: "Bob",
      email: "bob@example.com",
    });

    expect(response.body.id).toBeDefined();
  });

  it("should reject missing required fields", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "Bob",
      })
      .expect(400);

    expect(response.body).toEqual({
      message: "Name and email are required",
    });
  });
});
```

A complete test suite should also verify duplicate email handling, invalid email formats, unsupported input types, and persistence when the endpoint uses a database.

# 🗁 Testing PUT and PATCH Endpoints

PUT and PATCH endpoints update resources.

Tests should verify:

* Successful updates.
* Missing resources.
* Invalid values.
* Required fields.
* Partial update behavior.
* Preservation of fields that should not change.

Example:

```typescript
describe("PATCH /api/users/:id", () => {
  it("should update the user's name", async () => {
    const response = await request(app)
      .patch("/api/users/1")
      .send({
        name: "Alice Updated",
      })
      .expect(200);

    expect(response.body.name).toBe("Alice Updated");
    expect(response.body.email)
      .toBe("alice@example.com");
  });

  it("should return 404 for a missing user", async () => {
    await request(app)
      .patch("/api/users/999")
      .send({
        name: "Unknown",
      })
      .expect(404);
  });
});
```

The expected response and update semantics should match the API's documented contract.

# 🗁 Testing DELETE Endpoints

DELETE tests should verify that a resource is removed or that the intended deletion operation is completed.

Example:

```typescript
describe("DELETE /api/users/:id", () => {
  it("should delete an existing user", async () => {
    await request(app)
      .delete("/api/users/1")
      .expect(204);
  });

  it("should return 404 for a missing user", async () => {
    await request(app)
      .delete("/api/users/999")
      .expect(404);
  });
});
```

For a persistent API, verify that the resource is actually absent after deletion.

Also consider soft deletion, dependent records, authorization, and repeated deletion behavior.

# 🗁 Testing Request Validation

Request validation prevents invalid data from reaching business logic.

Important validation scenarios include:

* Required fields.
* Data types.
* String lengths.
* Email formats.
* Numeric boundaries.
* Enumerated values.
* Nested objects.
* Array constraints.
* Unknown properties.
* Invalid identifiers.

Example using a table of test cases:

```typescript
describe("POST /api/users validation", () => {
  it.each([
    [{ email: "alice@example.com" }],
    [{ name: "Alice" }],
    [{ name: "", email: "alice@example.com" }],
    [{ name: "Alice", email: "invalid-email" }],
  ])("should reject invalid input", async (payload) => {
    await request(app)
      .post("/api/users")
      .send(payload)
      .expect(400);
  });
});
```

The exact validation response depends on the application's validation framework and API contract.

# 🗁 Testing Authentication

Protected endpoints should verify that authentication is enforced correctly.

Example test scenarios:

```typescript
describe("GET /api/profile", () => {
  it("should reject requests without a token", async () => {
    await request(app)
      .get("/api/profile")
      .expect(401);
  });

  it("should accept a valid access token", async () => {
    const token = createTestAccessToken({
      userId: 101,
    });

    await request(app)
      .get("/api/profile")
      .set("Authorization", `Bearer ${token}`)
      .expect(200);
  });
});
```

`createTestAccessToken()` represents an application-specific test helper.

For reliable authentication tests, verify token signature validation, expiration, issuer and audience rules where applicable, and user identity resolution.

# 🗁 Testing Authorization

Authentication determines who the requester is. Authorization determines what the requester is allowed to do.

Consider an administrative endpoint:

```http
DELETE /api/users/101
```

Possible test scenarios:

| User | Expected Result |
| --- | --- |
| Unauthenticated requester | 401 |
| Authenticated regular user | 403 |
| Authenticated administrator | Successful deletion |
| Administrator deleting nonexistent user | 404 |

Also test resource-level permissions.

For example, a user should not automatically be allowed to retrieve another user's private profile simply because they are authenticated.

# 🗁 Testing Response Headers

HTTP response headers are part of an API's behavior.

Common headers worth testing include:

* `Content-Type`
* `Cache-Control`
* `Location`
* `ETag`
* `Access-Control-Allow-Origin`
* `Retry-After`
* Security-related headers.

Example:

```typescript
it("should return JSON content", async () => {
  const response = await request(app)
    .get("/api/users")
    .expect(200);

  expect(response.headers["content-type"])
    .toMatch(/application\/json/);
});
```

For resource creation, verify the `Location` header when the API contract specifies it.

# 🗁 Testing Pagination, Filtering, and Sorting

Collection endpoints often support pagination, filtering, and sorting.

Example request:

```http
GET /api/products?page=2&limit=10&sort=price&order=asc
```

Tests should verify:

**Pagination**

* Correct page selection.
* Correct page size.
* Empty pages.
* Invalid page numbers.
* Maximum allowed page size.

**Filtering**

* Matching records are returned.
* Nonmatching records are excluded.
* Invalid filter values are rejected or handled consistently.

**Sorting**

* Ascending order.
* Descending order.
* Multiple sorting criteria, if supported.
* Stable pagination when sorting by non-unique fields.

Example:

```typescript
it("should return products sorted by price", async () => {
  const response = await request(app)
    .get("/api/products?sort=price&order=asc")
    .expect(200);

  const prices = response.body.items.map(
    (product: { price: number }) => product.price,
  );

  expect(prices).toEqual(
    [...prices].sort((a, b) => a - b),
  );
});
```

# 🗁 Testing API Error Responses

An API should return consistent and predictable error responses.

Example error structure:

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "User not found"
}
```

Tests should verify:

* Correct status code.
* Consistent error structure.
* Appropriate error messages.
* No sensitive internal details.
* Correct handling of unexpected exceptions.

Example:

```typescript
it("should return a structured not-found response", async () => {
  const response = await request(app)
    .get("/api/users/999")
    .expect(404);

  expect(response.body).toMatchObject({
    statusCode: 404,
    message: "User not found",
  });
});
```

Do not expose stack traces, database credentials, internal file paths, or other sensitive implementation details in public API error responses.

# 🗁 API Contract Testing

An API contract defines the expected request and response behavior between a provider and its consumers.

It may specify:

* Endpoint paths.
* HTTP methods.
* Request headers.
* Request schemas.
* Response schemas.
* Status codes.
* Authentication requirements.
* Error formats.
* Compatibility expectations.

For example, an OpenAPI specification can describe an API contract.

```yaml
openapi: 3.1.0

info:
  title: User API
  version: 1.0.0

paths:
  /api/users/{id}:
    get:
      summary: Retrieve a user
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: User found
        "404":
          description: User not found
```

Contract testing helps detect incompatible changes between API providers and consumers.

Dedicated consumer-driven contract testing tools, such as Pact, are covered in the contract testing documentation.

# 🗁 API Schema Validation

Schema validation verifies that requests and responses conform to an expected structure.

For example, a user response might follow this schema:

```json
{
  "type": "object",
  "required": ["id", "name", "email"],
  "properties": {
    "id": {
      "type": "integer"
    },
    "name": {
      "type": "string"
    },
    "email": {
      "type": "string",
      "format": "email"
    }
  }
}
```

Schema validation helps identify:

* Missing properties.
* Unexpected data types.
* Invalid formats.
* Incorrect nested structures.
* Incompatible response changes.

Schema validation should reflect the intended API contract, including whether additional properties are allowed.

# 🗁 API Testing with Postman

Postman supports manual and automated API testing.

A typical workflow includes:

* Create a collection.
* Configure request methods and URLs.
* Add headers and authentication.
* Define request bodies.
* Send requests.
* Inspect response status, headers, and body.
* Add assertions.
* Save requests in collections.
* Run collections as automated test suites.

Example Postman test script:

```javascript
pm.test("Status code should be 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Response should contain user data", () => {
  const response = pm.response.json();

  pm.expect(response).to.have.property("id");
  pm.expect(response).to.have.property("email");
});
```

Postman environments can store configuration values such as base URLs and access tokens.

Use separate environments for local development, testing, staging, and production. Avoid storing sensitive credentials directly in exported collections.

# 🗁 API Testing with Playwright

Playwright provides an API request context for sending HTTP requests without browser interaction.

Example:

```typescript
import { test, expect } from "@playwright/test";

test("should retrieve users", async ({ request }) => {
  const response = await request.get(
    "http://localhost:3000/api/users",
  );

  expect(response.status()).toBe(200);

  const users = await response.json();

  expect(Array.isArray(users)).toBe(true);
});
```

Playwright API testing is useful when a project already uses Playwright for browser-based end-to-end testing and wants a unified testing framework.

# 🗁 API Test Data Management

API tests need predictable input data and a controlled application state.

Common strategies include:

**Fixtures**

Store reusable test data in dedicated files.

```typescript
export const userFixture = {
  name: "Alice",
  email: "alice@example.com",
};
```

**Factories**

Generate test objects dynamically.

```typescript
function createUserFixture(
  overrides = {},
) {
  return {
    name: "Test User",
    email: "test@example.com",
    ...overrides,
  };
}
```

**Database Seeding**

Create required database records before running tests.

**Cleanup**

Remove test records after tests complete.

Avoid relying on hardcoded database IDs or shared records that may be modified by other tests.

# 🗁 API Testing Security Checklist

Security testing should cover common API risks.

* Verify authentication on protected endpoints.
* Verify authorization for every sensitive operation.
* Prevent users from accessing other users' private resources.
* Validate and sanitize untrusted input.
* Avoid exposing passwords, tokens, or secrets.
* Restrict accepted request payloads.
* Verify rate limiting where applicable.
* Validate file upload restrictions.
* Prevent mass assignment of protected fields.
* Handle unexpected errors safely.
* Verify CORS configuration where browser access is relevant.
* Use secure transport in deployed environments.

The OWASP API Security Top 10 is a useful reference for identifying common API security risks.

# 🗁 API Testing Best Practices

**Test the API contract**

Verify that requests and responses follow the documented interface.

**Cover positive and negative scenarios**

Test both successful operations and invalid requests.

**Verify authorization at the resource level**

Do not assume authentication alone protects sensitive data.

**Keep tests deterministic**

Use controlled data and predictable dependencies.

**Test actual persistence where needed**

Verify database changes when the endpoint's behavior includes database operations.

**Avoid unnecessary external dependencies**

Use sandboxes, emulators, or controlled test doubles when appropriate.

**Check response consistency**

Maintain predictable status codes, error structures, and data formats.

**Automate regression testing**

Run API tests whenever relevant application code changes.

**Keep test data isolated**

Ensure parallel tests cannot accidentally modify each other's records.

**Use realistic scenarios**

Test workflows that reflect how actual API consumers interact with the application.

# 🗁 Common API Testing Mistakes

* Testing only successful requests.
* Checking status codes without inspecting response bodies.
* Ignoring authentication and authorization.
* Using production data during automated testing.
* Assuming a `200 OK` response means the operation is correct.
* Failing to verify database persistence.
* Ignoring pagination and boundary conditions.
* Testing endpoints without considering API consumers.
* Sharing mutable test data across test cases.
* Hardcoding environment-specific URLs and credentials.
* Exposing sensitive information in test logs.
* Ignoring backward compatibility.

# 🗁 Practical Exercises

* Test GET, POST, PUT, PATCH, and DELETE endpoints.
* Write automated API tests using Supertest and Jest.
* Test request validation and error handling.
* Verify authentication using access tokens.
* Test role-based and resource-level authorization.
* Test pagination, filtering, and sorting.
* Verify response headers and content types.
* Validate API responses against JSON schemas.
* Create a Postman collection with automated assertions.
* Write API tests using Playwright's request context.
* Test database persistence through API requests.
* Add API regression tests to a CI/CD pipeline.

# 🗁 Key Takeaways

* API testing verifies the behavior of application interfaces directly.
* It focuses on requests, responses, status codes, headers, and API contracts.
* Functional, validation, authentication, authorization, security, and performance testing cover different API concerns.
* Supertest, Postman, Playwright, and cURL are useful API testing tools.
* Automated API tests help prevent regressions.
* Authentication and authorization must be tested independently.
* Test data and environments should be isolated.
* API schema and contract validation help maintain compatibility.
* Strong API testing improves reliability for every application consuming the backend.

# 🗁 Further Reading

* [Postman Documentation](https://learning.postman.com/docs/introduction/overview/)
* [Supertest Documentation](https://github.com/ladjs/supertest)
* [Playwright API Testing](https://playwright.dev/docs/api-testing)
* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
* [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
* [Jest Documentation](https://jestjs.io/docs/getting-started)
* [cURL Documentation](https://curl.se/docs/)
