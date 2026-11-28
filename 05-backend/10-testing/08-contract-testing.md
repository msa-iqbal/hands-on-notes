# Contract Testing

Contract testing is a software testing technique that verifies whether two or more services communicate according to an agreed interface or contract.

In backend development, applications frequently communicate with external services, internal microservices, third-party APIs, and message brokers.

Each service must follow an agreed structure when exchanging data. If one service changes its API without considering its consumers, other services may break.

Contract testing helps detect these compatibility problems before they reach production.

# 🗁 What Is Contract Testing?

A contract defines the expectations between a service provider and a service consumer.

A contract typically specifies:

* Available API endpoints.
* HTTP methods.
* Request parameters.
* Request headers.
* Request body structure.
* Response status codes.
* Response body structure.
* Data types and required fields.
* Error response formats.
* Authentication requirements.

For example, suppose an application exposes this endpoint:

```http
GET /api/users/123
```

The consumer expects the following response:

```json
{
  "id": 123,
  "name": "John",
  "email": "john@example.com"
}
```

The contract defines that:

* The endpoint accepts `GET`.
* The response contains `id`, `name`, and `email`.
* `id` is a number.
* `name` is a string.
* `email` is a string.
* The response uses HTTP status `200` when the user exists.

If the provider changes `id` from a number to a string, or removes the `email` field, consumers may break.

Contract testing detects these incompatibilities.

# 🗁 Consumer and Provider

Contract testing involves two important roles.

**Consumer**

The consumer is the application or service that requests data from another service.

Examples:

* A frontend application calling a backend API.
* An order service calling a payment service.
* A mobile application consuming a user API.
* A reporting service consuming an analytics API.

**Provider**

The provider is the application or service that exposes data or functionality to consumers.

Examples:

* A user service exposing user information.
* A payment service processing payments.
* An inventory service exposing product availability.
* An authentication service issuing access tokens.

Example architecture:

```text
          Consumer
              |
              | HTTP Request
              v
          Provider
              |
              | HTTP Response
              v
          Consumer
```

Both sides must agree on the communication contract.

# 🗁 Why Contract Testing Matters

Consider a microservices application with several independently developed services.

```text
                API Gateway
                     |
          +----------+----------+
          |          |          |
          v          v          v
       User       Order      Payment
       Service    Service    Service
```

The order service depends on the user service to retrieve customer information.

Suppose the user service changes its response:

**Previous response**

```json
{
  "id": 10,
  "name": "John"
}
```

**New response**

```json
{
  "userId": 10,
  "fullName": "John"
}
```

The user service may still work correctly from its own perspective. However, the order service expects `id` and `name`.

The change breaks the consumer.

Contract testing helps identify this problem before deployment.

Important benefits include:

* Detecting breaking API changes.
* Verifying service compatibility.
* Reducing integration failures.
* Supporting independent service deployment.
* Improving communication between teams.
* Detecting request and response mismatches.
* Reducing dependence on full end-to-end test environments.

# 🗁 Types of Contract Testing

Contract testing commonly includes several approaches.

**Consumer-Driven Contract Testing**

The consumer defines the expectations it has about the provider.

The provider then verifies that it satisfies those expectations.

For example:

* The order service expects the user service to return a user ID.
* The order service defines that expectation in a contract.
* The user service verifies that its API satisfies the contract.

This approach is especially useful in microservices architectures where providers may have multiple consumers.

**Provider-Driven Contract Testing**

The provider defines the API contract and publishes it for consumers.

Consumers can validate their implementations against the provider's published specification.

OpenAPI specifications are commonly used for this approach.

**Bi-Directional Contract Testing**

The consumer and provider independently produce contract information.

A contract-testing system compares both sides to determine whether their expectations and capabilities are compatible.

This approach can be useful when teams develop services independently and share contract information through a central platform.

# 🗁 Contract Testing vs Other Testing Types

Contract testing focuses on compatibility between systems rather than verifying every internal implementation detail.

| Testing type | Main purpose |
| --- | --- |
| Unit testing | Verify individual functions or components |
| Integration testing | Verify that components work together |
| API testing | Verify API behavior and responses |
| Contract testing | Verify compatibility between consumers and providers |
| End-to-end testing | Verify complete application workflows |

Example:

An order service calls a payment service.

* Unit testing verifies the order calculation logic.
* Integration testing verifies the order service's database interaction.
* API testing verifies the payment endpoint's behavior.
* Contract testing verifies that the payment service satisfies the order service's expected request and response structure.
* End-to-end testing verifies that a customer can complete a purchase.

These testing approaches complement one another.

# 🗁 API Contracts with OpenAPI

OpenAPI is a specification for describing HTTP APIs.

It allows providers to document endpoints, parameters, request bodies, responses, and schemas in a machine-readable format.

Example OpenAPI specification:

```yaml
openapi: 3.0.3

info:
  title: User API
  version: 1.0.0

paths:
  /users/{id}:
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
          description: User retrieved successfully
          content:
            application/json:
              schema:
                type: object
                required:
                  - id
                  - name
                  - email
                properties:
                  id:
                    type: integer
                  name:
                    type: string
                  email:
                    type: string
                    format: email

        "404":
          description: User not found
```

This specification describes the expected interface of the user API.

It can be used for:

* API documentation.
* Client generation.
* Schema validation.
* Request and response validation.
* API compatibility checks.
* Contract-related testing.

OpenAPI describes the API contract, but merely writing an OpenAPI document does not automatically guarantee that the running provider implements it correctly. Validation and testing are still necessary.

# 🗁 Consumer-Driven Contract Testing Workflow

A typical consumer-driven contract testing workflow includes these steps:

**Consumer defines expectations**

The consumer identifies the provider interactions it depends on.

For example, the order service needs a user lookup endpoint.

**Consumer generates a contract**

A contract is created describing the request and expected response.

**Contract is published**

The contract is stored in a shared location or contract broker.

**Provider verifies the contract**

The provider executes verification against its implementation.

**Verification results are published**

The provider reports whether it satisfies the contract.

**Deployment pipeline checks compatibility**

The deployment process can use verification results to determine whether a service version is safe to release.

Workflow:

```text
Consumer Tests
      |
      v
Generate Contract
      |
      v
Publish Contract
      |
      v
Provider Verification
      |
      v
Publish Verification Results
      |
      v
Deployment Compatibility Check
```

# 🗁 Pact

Pact is a popular consumer-driven contract testing framework.

It supports multiple programming languages and allows consumers and providers to verify their communication contracts independently.

Pact introduces several important concepts:

* Consumer tests.
* Provider verification.
* Pact contracts.
* Pact Broker.
* Verification results.
* Compatibility checks.

A Pact contract describes the interactions expected by a consumer.

# 🗁 Installing Pact for JavaScript

For a Node.js project using Jest:

```bash
npm install --save-dev @pact-foundation/pact
```

Pact provides APIs for creating consumer tests and provider verification.

The exact configuration depends on the Pact version and the testing environment.

# 🗁 Creating a Consumer Contract Test

Suppose an order service needs user information from a user service.

The consumer expects:

```http
GET /users/123
```

Expected response:

```json
{
  "id": 123,
  "name": "John",
  "email": "john@example.com"
}
```

A simplified Pact consumer test using the JavaScript API:

```typescript
import { PactV3, MatchersV3 } from "@pact-foundation/pact";

const { like } = MatchersV3;

describe("User API contract", () => {
  const provider = new PactV3({
    consumer: "OrderService",
    provider: "UserService",
    dir: "pacts",
  });

  it("should retrieve a user", async () => {
    provider
      .given("a user with ID 123 exists")
      .uponReceiving("a request to retrieve user 123")
      .withRequest({
        method: "GET",
        path: "/users/123",
      })
      .willRespondWith({
        status: 200,
        headers: {
          "Content-Type": "application/json",
        },
        body: {
          id: like(123),
          name: like("John"),
          email: like("john@example.com"),
        },
      });

    await provider.executeTest(async (mockServer) => {
      const response = await fetch(
        `${mockServer.url}/users/123`,
      );

      const user = await response.json();

      expect(response.status).toBe(200);
      expect(user.id).toBe(123);
      expect(user.name).toBe("John");
      expect(user.email).toBe("john@example.com");
    });
  });
});
```

The test:

* Defines the consumer and provider.
* Describes the provider state.
* Defines the expected HTTP request.
* Defines the expected response.
* Starts a mock provider server.
* Executes the consumer request.
* Generates a Pact contract.

The example focuses on the contract interaction. In a production test, call the actual consumer API client rather than making a raw `fetch()` request so that the contract verifies the code the application really uses.

# 🗁 Understanding Pact Matchers

Pact matchers define flexible expectations for response values.

For example:

```typescript
import { MatchersV3 } from "@pact-foundation/pact";

const { like, eachLike, regex } = MatchersV3;
```

Common matchers include:

| Matcher | Purpose |
| --- | --- |
| `like()` | Match a value by type and example |
| `eachLike()` | Match an array containing elements of a specified shape |
| `regex()` | Match a string against a regular expression |
| `integer()` | Match an integer |
| `decimal()` | Match a decimal number |
| `boolean()` | Match a boolean |

Example:

```typescript
body: {
  id: MatchersV3.integer(123),
  name: MatchersV3.like("John"),
  active: MatchersV3.boolean(true),
  email: MatchersV3.regex(
    "john@example.com",
    "^[^@]+@[^@]+\\.[^@]+$",
  ),
}
```

Matchers allow contracts to verify structural expectations without requiring every response to contain exactly the same example values.

Use matchers carefully. An overly broad matcher may allow an incompatible response to pass verification.

# 🗁 Provider Verification

After the consumer generates a contract, the provider must verify that its actual implementation satisfies the contract.

Provider verification checks whether the provider:

* Accepts the expected request.
* Returns the expected status code.
* Returns the required response fields.
* Uses compatible data types.
* Satisfies the consumer's expectations.

A simplified Pact provider verification example:

```typescript
import { Verifier } from "@pact-foundation/pact";

describe("User API provider verification", () => {
  it("should satisfy consumer contracts", async () => {
    await new Verifier({
      provider: "UserService",
      providerBaseUrl: "http://localhost:3000",
      pactUrls: ["./pacts/OrderService-UserService.json"],
      stateHandlers: {
        "a user with ID 123 exists": async () => {
          // Prepare provider test data.
        },
      },
    }).verifyProvider();
  });
});
```

The provider application must be running and configured with appropriate test data.

The state handler prepares the conditions required by the contract before the interaction is verified.

# 🗁 Pact Broker

Pact Broker is a platform for storing and sharing Pact contracts and provider verification results.

It helps teams coordinate contract testing across independently developed services.

A typical architecture:

```text
       Order Service
            |
            | Publishes Consumer Contract
            v
       Pact Broker
            |
            | Provides Contract
            v
       User Service
            |
            | Publishes Verification Result
            v
       Pact Broker
```

Pact Broker supports workflows such as:

* Publishing contracts.
* Sharing contracts between teams.
* Storing provider verification results.
* Tracking contract compatibility.
* Checking deployment safety.
* Managing versioned service contracts.

It is particularly useful when many services and teams share API dependencies.

# 🗁 Contract Testing in CI/CD

Contract testing should be integrated into the continuous integration and deployment pipeline.

A typical workflow:

```text
Developer Pushes Code
          |
          v
       Unit Tests
          |
          v
   Consumer Contract Tests
          |
          v
    Publish Contracts
          |
          v
   Provider Verification
          |
          v
  Compatibility Validation
          |
          v
       Deployment
```

The pipeline can reject a change when a provider no longer satisfies the contracts required by its consumers.

For independently deployed services, contract compatibility should be checked against the versions that will actually be deployed.

# 🗁 Breaking and Non-Breaking API Changes

Contract testing helps identify changes that may break consumers.

**Potentially breaking changes:**

* Removing an endpoint.
* Renaming a response field.
* Changing a field's data type.
* Removing a required request parameter.
* Changing an HTTP method.
* Changing authentication requirements.
* Changing response structure.
* Changing error response formats that consumers depend on.

**Usually backward-compatible changes:**

* Adding an optional response field.
* Adding a new independent endpoint.
* Adding an optional request parameter.
* Adding support for additional valid input values.

Compatibility depends on the contract and consumer behavior. For example, an additional response field can still break a consumer that rejects unknown properties.

# 🗁 Contract Testing for Event-Driven Systems

Contract testing is not limited to HTTP APIs.

It can also verify communication through message brokers and event-driven systems.

Consider an order service publishing an event:

```json
{
  "event": "order.created",
  "data": {
    "orderId": 1001,
    "customerId": 2001,
    "total": 150
  }
}
```

An inventory service consumes this event.

The contract should define:

* Event name.
* Event schema.
* Required fields.
* Field types.
* Message metadata.
* Versioning rules.
* Compatibility expectations.

If the order service changes `orderId` to `order_id`, the inventory service may stop processing events correctly.

Schema registries and schema validation tools can help manage message contracts.

Examples include:

* Apache Avro.
* Protocol Buffers.
* JSON Schema.
* Confluent Schema Registry.

These technologies provide schema management and compatibility capabilities. They complement contract testing but are not identical to consumer-driven contract testing.

# 🗁 Contract Versioning

Contracts evolve as applications change.

Versioning helps teams manage these changes without unexpectedly breaking consumers.

Common strategies include:

**Backward-compatible evolution**

Add optional fields or new functionality while preserving existing behavior.

**API versioning**

Maintain separate API versions when incompatible changes are necessary.

Example:

```text
/api/v1/users
/api/v2/users
```

**Consumer migration**

Update consumers to support the new contract before removing the old contract.

**Deprecation**

Announce planned changes and provide consumers time to migrate.

Good contract versioning reduces coordination problems between independently deployed services.

# 🗁 Best Practices

* Define clear contracts between consumers and providers.
* Test the actual consumer client rather than only testing a mock response.
* Keep contracts focused on the interactions consumers genuinely need.
* Verify contracts against real provider implementations.
* Use realistic test data and provider states.
* Include negative and error-response scenarios where consumers depend on them.
* Automate contract verification in CI/CD.
* Publish versioned contracts to a shared location.
* Use compatibility checks before deploying independently versioned services.
* Avoid unnecessarily strict expectations that prevent safe provider evolution.
* Document breaking changes and migration paths.
* Combine contract tests with integration and end-to-end tests.

# 🗁 Common Mistakes

**Testing only the contract file**

A valid specification does not prove that the running service follows it. Provider verification is necessary.

**Mocking the consumer's own API client**

If the actual client is replaced with a mock, the test may never verify how the consumer communicates with the provider.

**Ignoring error responses**

Consumers depend on error handling as well as successful responses.

**Creating contracts for every implementation detail**

Contracts should describe externally observable behavior, not internal database structures or private implementation details.

**Skipping provider verification**

A consumer-generated contract is only an expectation until the provider verifies it.

**Deploying without compatibility checks**

A service can pass its own unit tests and still break another service through an incompatible API change.

# 🗁 Practical Exercise

Build two small backend services:

* `UserService`
* `OrderService`

The order service should retrieve user information from the user service.

Implement these requirements:

* Create a user endpoint.
* Define an OpenAPI specification for the endpoint.
* Implement an HTTP client in the order service.
* Define a consumer-driven contract using Pact.
* Verify the contract against the actual user service.
* Add a test for a missing user.
* Add a test for an invalid response structure.
* Publish the generated contract to a Pact Broker if available.
* Integrate contract verification into CI.

Then intentionally introduce these changes:

* Rename `id` to `userId`.
* Remove the `email` field.
* Change the `id` data type.
* Change the missing-user response.

Run the contract verification after each change and observe which changes cause compatibility failures.

# 🗁 Knowledge Check

* What is contract testing?
* What are consumer and provider roles?
* How does consumer-driven contract testing work?
* What is the difference between contract testing and integration testing?
* What is OpenAPI used for?
* What is Pact?
* What is the purpose of a Pact Broker?
* What are provider states?
* How can contract testing help prevent breaking API changes?
* How can contract testing be integrated into CI/CD?
* How can message schemas be used in event-driven contract validation?

# 🗁 Key Takeaways

* Contract testing verifies compatibility between communicating services.
* Consumers define the expectations they have about providers.
* Providers verify that their implementations satisfy those expectations.
* OpenAPI describes HTTP API contracts.
* Pact supports consumer-driven contract testing.
* Pact Broker helps teams share contracts and verification results.
* Contract testing is useful for REST APIs, microservices, and event-driven systems.
* Automated compatibility checks reduce integration failures during deployment.
* Contract testing complements unit, integration, API, and end-to-end testing.

# 🗁 Further Reading

* [Pact Documentation](https://docs.pact.io/)
* [Pact JavaScript Documentation](https://docs.pact.io/implementation_guides/javascript/docs/overview)
* [Pact Broker](https://docs.pact.io/pact_broker)
* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
* [Martin Fowler — Consumer-Driven Contracts](https://martinfowler.com/articles/consumerDrivenContracts.html)
* [JSON Schema](https://json-schema.org/)
