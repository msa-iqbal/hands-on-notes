# Postman Tests

Postman Tests allow developers to validate API responses automatically using JavaScript assertions. They help verify HTTP status codes, response bodies, headers, response times, data structures, and business rules.

Postman executes test scripts after receiving an API response. These tests can be used during manual API development, collection execution, regression testing, and automated CI/CD pipelines.

# 🗁 Why API Testing Matters

An API may return a successful HTTP response while still producing incorrect data.

For example, an endpoint might return `200 OK` but contain:

* Missing required properties.
* Incorrect data types.
* Unexpected values.
* Invalid business logic.
* Broken relationships between resources.
* Excessive response times.

Automated tests help detect these problems consistently.

Common API testing objectives include:

* Validate HTTP status codes.
* Verify response headers.
* Validate JSON response structures.
* Check required fields.
* Test data types and values.
* Validate business rules.
* Measure response time.
* Verify authentication and authorization.
* Detect regressions after API changes.

# 🗁 Postman Test Execution Lifecycle

Postman supports scripts at different stages of request execution.

The main script locations are:

* **Pre-request Script:** Executes before the request is sent.
* **Post-response Script:** Executes after the server returns a response and is commonly used for assertions and response validation.

The Post-response Script is the primary location for writing API tests.

```mermaid
flowchart TD
    A["Start Request"] --> B["Execute Pre-request Scripts"]
    B --> C["Resolve Variables and Authentication"]
    C --> D["Send HTTP Request"]
    D --> E["Receive HTTP Response"]
    E --> F["Execute Post-response Scripts"]
    F --> G["Run Assertions"]
    G --> H["Record Test Results"]
```

# 🗁 Writing Your First Test

Open a request and select the **Scripts** tab, then choose **Post-response**.

Example:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

The `pm.test()` function defines a test with a descriptive name.

The assertion checks whether the response status code is exactly `200`.

If the assertion succeeds, Postman records the test as passed. If it fails, Postman records the test as failed.

# 🗁 Understanding pm.test()

The `pm.test()` function is used to define an individual test case.

Syntax:

```javascript
pm.test("Test description", function () {
    // Assertions
});
```

Example:

```javascript
pm.test("Response contains valid data", function () {
    pm.expect(pm.response.code).to.equal(200);
});
```

A request can contain multiple independent tests:

```javascript
pm.test("Status is successful", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has a JSON content type", function () {
    pm.response.to.be.json;
});

pm.test("Response time is acceptable", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

Each test produces a separate result.

# 🗁 Understanding pm.expect()

Postman provides the `pm.expect()` assertion interface, based on Chai-style assertions.

It supports comparisons, type checks, property validation, and other assertions.

Examples:

```javascript
pm.test("Value is correct", function () {
    pm.expect(10).to.equal(10);
});

pm.test("Value is greater than expected", function () {
    pm.expect(20).to.be.greaterThan(10);
});

pm.test("Array contains a value", function () {
    pm.expect(["admin", "user"]).to.include("admin");
});

pm.test("Object has a property", function () {
    pm.expect({
        id: 1,
        name: "John"
    }).to.have.property("id");
});
```

# 🗁 Testing HTTP Status Codes

HTTP status code validation is one of the most common API tests.

Example:

```javascript
pm.test("Returns HTTP 200", function () {
    pm.response.to.have.status(200);
});
```

Other examples:

```javascript
pm.test("Returns HTTP 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Returns HTTP 204", function () {
    pm.response.to.have.status(204);
});

pm.test("Returns HTTP 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Returns HTTP 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Returns HTTP 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Returns HTTP 404", function () {
    pm.response.to.have.status(404);
});
```

Choose the expected status code according to the endpoint contract rather than assuming every successful request returns `200`.

# 🗁 Testing Successful and Failed Responses

You can validate whether an API returns the expected category of response.

Example:

```javascript
pm.test("Request completed successfully", function () {
    pm.expect(pm.response.code).to.be.within(200, 299);
});
```

For an expected validation error:

```javascript
pm.test("Invalid input is rejected", function () {
    pm.expect(pm.response.code).to.be.oneOf([400, 422]);
});
```

The exact expected status depends on the API's documented error-handling convention.

# 🗁 Testing Response Headers

Response headers contain metadata about the server response.

Common headers include:

* `Content-Type`
* `Cache-Control`
* `Content-Length`
* `ETag`
* `Location`
* `Set-Cookie`

Example:

```javascript
pm.test("Content-Type is JSON", function () {
    pm.expect(pm.response.headers.get("Content-Type"))
        .to.include("application/json");
});
```

Check a specific header:

```javascript
pm.test("Cache-Control header exists", function () {
    pm.expect(pm.response.headers.has("Cache-Control"))
        .to.be.true;
});
```

Validate a header value:

```javascript
pm.test("Cache-Control prevents caching", function () {
    pm.expect(pm.response.headers.get("Cache-Control"))
        .to.include("no-store");
});
```

Header names are case-insensitive according to HTTP semantics.

# 🗁 Testing JSON Response Bodies

Use `pm.response.json()` to parse a JSON response body.

Example API response:

```json
{
    "id": 101,
    "name": "John Doe",
    "email": "john@example.com",
    "active": true
}
```

Test the response:

```javascript
const response = pm.response.json();

pm.test("Response contains a valid user", function () {
    pm.expect(response.id).to.equal(101);
    pm.expect(response.name).to.equal("John Doe");
    pm.expect(response.email).to.equal("john@example.com");
    pm.expect(response.active).to.be.true;
});
```

Parse the response once and reuse the resulting object across related tests when appropriate.

# 🗁 Testing Required Properties

An API contract may require specific properties to be present.

Example:

```javascript
const response = pm.response.json();

pm.test("Required user properties exist", function () {
    pm.expect(response).to.have.property("id");
    pm.expect(response).to.have.property("name");
    pm.expect(response).to.have.property("email");
});
```

You can also validate multiple properties together:

```javascript
pm.test("User contains all required fields", function () {
    pm.expect(response).to.have.all.keys(
        "id",
        "name",
        "email",
        "active"
    );
});
```

Use `to.have.all.keys()` only when additional properties are not allowed by the API contract. Otherwise, check the required properties individually.

# 🗁 Testing Data Types

Validating data types helps detect API contract violations.

Example:

```javascript
const response = pm.response.json();

pm.test("User fields have correct types", function () {
    pm.expect(response.id).to.be.a("number");
    pm.expect(response.name).to.be.a("string");
    pm.expect(response.email).to.be.a("string");
    pm.expect(response.active).to.be.a("boolean");
});
```

Validate arrays:

```javascript
pm.test("Users response is an array", function () {
    const response = pm.response.json();

    pm.expect(response).to.be.an("array");
});
```

Validate nested objects:

```javascript
pm.test("Address has valid structure", function () {
    const response = pm.response.json();

    pm.expect(response.address).to.be.an("object");
    pm.expect(response.address.city).to.be.a("string");
    pm.expect(response.address.country).to.be.a("string");
});
```

# 🗁 Testing Array Responses

Many APIs return collections of resources.

Example:

```json
{
    "users": [
        {
            "id": 1,
            "name": "Alice"
        },
        {
            "id": 2,
            "name": "Bob"
        }
    ]
}
```

Test the array:

```javascript
const response = pm.response.json();

pm.test("Users array is not empty", function () {
    pm.expect(response.users).to.be.an("array")
        .that.is.not.empty;
});

pm.test("Every user has an ID", function () {
    response.users.forEach(function (user) {
        pm.expect(user).to.have.property("id");
        pm.expect(user.id).to.be.a("number");
    });
});
```

Validate array length:

```javascript
pm.test("Returns at least two users", function () {
    pm.expect(response.users.length).to.be.at.least(2);
});
```

# 🗁 Testing Nested JSON Objects

Complex APIs often return nested structures.

Example:

```json
{
    "id": 1001,
    "profile": {
        "name": "Alice",
        "contact": {
            "email": "alice@example.com"
        }
    }
}
```

Test nested properties:

```javascript
const response = pm.response.json();

pm.test("Nested profile data is valid", function () {
    pm.expect(response.profile.name).to.equal("Alice");

    pm.expect(response.profile.contact.email)
        .to.equal("alice@example.com");
});
```

For optional nested properties, check existence before accessing deeper values.

```javascript
pm.test("Profile contact exists when returned", function () {
    pm.expect(response.profile).to.be.an("object");

    if (response.profile.contact) {
        pm.expect(response.profile.contact)
            .to.have.property("email");
    }
});
```

# 🗁 Testing Response Values

Assertions can validate specific business values.

Example:

```javascript
const response = pm.response.json();

pm.test("User account is active", function () {
    pm.expect(response.status).to.equal("active");
});

pm.test("Account balance is non-negative", function () {
    pm.expect(response.balance).to.be.at.least(0);
});

pm.test("Email address has the expected value", function () {
    pm.expect(response.email).to.match(
        /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    );
});
```

Regular expressions should reflect the actual validation requirements. A simple email pattern does not implement full email-address validation.

# 🗁 Testing Response Time

Response-time tests help identify slow API endpoints.

Example:

```javascript
pm.test("Response time is below one second", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

Validate a different threshold:

```javascript
pm.test("Response time is acceptable", function () {
    pm.expect(pm.response.responseTime).to.be.below(3000);
});
```

Response time can vary because of network conditions, server load, and test environment characteristics.

Use performance-testing tools and controlled load tests for meaningful performance benchmarks. A Postman response-time assertion is a basic regression check, not a substitute for load testing.

# 🗁 Testing Content Type

Validate that the server returns the expected representation format.

Example:

```javascript
pm.test("Response content type is JSON", function () {
    pm.response.to.be.json;
});
```

Alternatively:

```javascript
pm.test("Content-Type contains application/json", function () {
    pm.expect(
        pm.response.headers.get("Content-Type")
    ).to.include("application/json");
});
```

This is particularly useful when an endpoint accidentally returns an HTML error page instead of a JSON response.

# 🗁 Testing Error Responses

APIs should return predictable error structures.

Example error response:

```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Email address is required"
    }
}
```

Test the error response:

```javascript
const response = pm.response.json();

pm.test("Validation error has the expected structure", function () {
    pm.response.to.have.status(400);

    pm.expect(response.error).to.be.an("object");
    pm.expect(response.error.code).to.equal("VALIDATION_ERROR");
    pm.expect(response.error.message).to.be.a("string");
});
```

Also test that invalid requests do not expose stack traces, database errors, passwords, or other internal implementation details.

# 🗁 Testing Authentication and Authorization

Authentication tests should verify both successful access and expected denial.

Example:

```javascript
pm.test("Authenticated request succeeds", function () {
    pm.expect(pm.response.code).to.equal(200);
});
```

For an unauthenticated request:

```javascript
pm.test("Unauthenticated request is rejected", function () {
    pm.expect(pm.response.code).to.equal(401);
});
```

For an authenticated user without sufficient permissions:

```javascript
pm.test("Unauthorized operation is forbidden", function () {
    pm.expect(pm.response.code).to.equal(403);
});
```

The expected behavior depends on the API's security contract.

# 🗁 Testing Pagination

Paginated APIs commonly return metadata about the current page and total results.

Example:

```json
{
    "data": [
        {
            "id": 1,
            "name": "Alice"
        }
    ],
    "pagination": {
        "page": 1,
        "limit": 10,
        "total": 25
    }
}
```

Test pagination metadata:

```javascript
const response = pm.response.json();

pm.test("Pagination metadata is valid", function () {
    pm.expect(response.pagination.page).to.equal(1);
    pm.expect(response.pagination.limit).to.equal(10);
    pm.expect(response.pagination.total).to.be.at.least(0);
});

pm.test("Data is an array", function () {
    pm.expect(response.data).to.be.an("array");
});
```

# 🗁 Testing CRUD Operations

CRUD operations represent Create, Read, Update, and Delete.

A typical REST API maps these operations to HTTP methods:

| Operation | HTTP Method | Typical Success Status |
|---|---|---|
| Create | POST | 201 Created |
| Read | GET | 200 OK |
| Update | PUT | 200 OK or 204 No Content |
| Partial Update | PATCH | 200 OK or 204 No Content |
| Delete | DELETE | 200 OK, 202 Accepted, or 204 No Content |

Create operation test:

```javascript
pm.test("Resource was created", function () {
    pm.response.to.have.status(201);

    const response = pm.response.json();

    pm.expect(response.id).to.exist;
});
```

Read operation test:

```javascript
pm.test("Resource was retrieved", function () {
    pm.response.to.have.status(200);
});
```

Update operation test:

```javascript
pm.test("Resource was updated", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});
```

Delete operation test:

```javascript
pm.test("Resource was deleted", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 202, 204]);
});
```

For a `204 No Content` response, do not attempt to parse a JSON body unless the API actually returns one.

# 🗁 Reusing Test Data Across Requests

Tests can extract values from one response and store them for subsequent requests.

For example, after creating a user:

```javascript
const response = pm.response.json();

pm.test("User was created", function () {
    pm.response.to.have.status(201);
    pm.expect(response.id).to.exist;
});

if (response.id !== undefined && response.id !== null) {
    pm.collectionVariables.set("user_id", response.id);
}
```

The next request can use:

```http
GET {{base_url}}/users/{{user_id}}
```

This enables request chaining without manually copying identifiers.

Use collection variables for data shared within a collection run. Use environment variables when the value belongs to the selected environment.

# 🗁 Testing Data Consistency

A response may be structurally valid but inconsistent with previous operations.

For example, after creating a user, a subsequent GET request should return the same identifier and expected attributes.

Example:

```javascript
const response = pm.response.json();

pm.test("Retrieved user ID matches created user ID", function () {
    pm.expect(String(response.id)).to.equal(
        String(pm.collectionVariables.get("user_id"))
    );
});
```

This pattern is useful for testing resource lifecycle workflows.

# 🗁 Testing JSON Schema

JSON Schema validation helps verify the structure and data types of API responses.

Example schema:

```javascript
const schema = {
    type: "object",
    required: ["id", "name", "email"],
    properties: {
        id: {
            type: "integer"
        },
        name: {
            type: "string"
        },
        email: {
            type: "string"
        },
        active: {
            type: "boolean"
        }
    }
};
```

Validate the response:

```javascript
const response = pm.response.json();

pm.test("Response matches the user schema", function () {
    pm.response.to.have.jsonSchema(schema);
});
```

Schema validation is useful for detecting accidental API contract changes.

For advanced APIs, maintain reusable schemas and consider additional checks for formats, ranges, enumerations, and nested objects.

# 🗁 Organizing Tests

A well-organized collection should use meaningful test names and separate different validation concerns.

Example:

```text
User API
├── Create User
│   ├── Status Code Tests
│   ├── Response Structure Tests
│   └── Business Rule Tests
├── Get User
│   ├── Status Code Tests
│   └── Data Validation Tests
├── Update User
│   ├── Update Success Tests
│   └── Updated Data Tests
└── Delete User
    ├── Delete Success Tests
    └── Resource Removal Tests
```

You can also organize reusable tests at collection or folder level.

Keep tests independent where possible. A failure in one assertion should not prevent unrelated assertions from providing useful results.

# 🗁 Running Tests in Postman

Postman supports several ways to execute API tests.

**Individual Request**

1. Open the request.
2. Confirm the selected environment.
3. Send the request.
4. Open the response's Test Results section.
5. Inspect passed and failed tests.

**Collection Runner**

1. Open the collection.
2. Select Run.
3. Choose the required environment.
4. Configure iterations and other run settings.
5. Start the collection run.
6. Review the execution summary.

**Command-Line Execution**

Postman collections can also be executed using Postman's command-line tooling, Newman, or supported CI integrations.

Example using Newman:

```bash
newman run collection.json \
  -e environment.json
```

Install Newman:

```bash
npm install -g newman
```

Use sanitized collection and environment files. Do not place production credentials in source-controlled JSON files.

# 🗁 Test Results and Reports

Postman reports test results for executed requests.

Important metrics include:

* Total requests.
* Passed tests.
* Failed tests.
* Skipped tests.
* Response time.
* Request execution errors.

A useful testing report should make failures easy to identify and reproduce.

For automated pipelines, use an appropriate reporter and preserve the exit status so failed tests can fail the pipeline.

# 🗁 Common Testing Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Testing only status codes | Incorrect response data may pass | Validate response structure and values |
| Using hardcoded IDs | Tests become environment-dependent | Extract identifiers dynamically |
| Ignoring error responses | Invalid requests may behave incorrectly | Test expected error contracts |
| Parsing empty responses | JSON parsing can fail | Check the expected response body |
| Using overly strict timing checks | Network variation creates flaky tests | Use realistic thresholds |
| Sharing tests with real secrets | Credentials may leak | Use secret management |
| Depending on previous manual requests | Tests become difficult to reproduce | Build self-contained collection workflows |
| Testing only happy paths | Security and validation defects remain hidden | Include negative and boundary cases |

# 🗁 API Testing Best Practices

* Write descriptive test names.
* Validate status codes and response bodies.
* Test positive and negative scenarios.
* Check required properties and data types.
* Validate important business rules.
* Use environment and collection variables appropriately.
* Extract dynamic resource identifiers.
* Avoid hardcoded credentials and production data.
* Keep test data isolated between environments.
* Test authentication and authorization separately.
* Include boundary-value and invalid-input tests.
* Avoid fragile assertions tied to incidental response details.
* Use JSON Schema for stable response contracts.
* Keep automated test execution reproducible.
* Run regression tests after API changes.
* Treat test failures as actionable diagnostic information.

# 🗁 Practical Exercises

**Exercise: Basic Response Validation**

1. Create a GET request to a test API.
2. Validate the HTTP status code.
3. Check the Content-Type header.
4. Validate the response time.
5. Confirm that the response is valid JSON.

**Exercise: JSON Structure Validation**

1. Create a request that returns a user object.
2. Parse the response using `pm.response.json()`.
3. Validate required properties.
4. Check each property's data type.
5. Validate nested objects.

**Exercise: Negative Testing**

1. Send a request without required parameters.
2. Validate the expected error status.
3. Check the error response structure.
4. Confirm that sensitive information is not exposed.

**Exercise: CRUD Workflow Testing**

1. Create a resource.
2. Extract its identifier.
3. Retrieve the resource.
4. Update the resource.
5. Verify the updated values.
6. Delete the resource.
7. Verify that it is no longer available.

**Exercise: Collection Regression Testing**

1. Organize multiple requests into a collection.
2. Add tests to every request.
3. Configure an environment.
4. Run the collection.
5. Inspect failed assertions.
6. Correct the underlying issues.
7. Repeat the collection run.

# 🗁 Key Takeaways

* Postman tests validate API behavior using JavaScript assertions.
* Post-response scripts are the primary place for response validation.
* `pm.test()` defines test cases.
* `pm.expect()` performs assertions.
* `pm.response.json()` parses JSON response bodies.
* Tests can validate status codes, headers, response structures, values, and timing.
* Collection variables support data sharing between requests.
* JSON Schema validation helps enforce API contracts.
* Collection Runner and command-line tools support repeatable regression testing.
* Good API testing includes positive, negative, boundary, and security scenarios.

# 🗁 Further Reading

* [Postman Documentation — Test Scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-scripts/)
* [Postman Documentation — Writing Scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/overview/)
* [Postman Documentation — Test Examples](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-examples/)
* [Postman Documentation — Collection Runner](https://learning.postman.com/docs/collections/running-collections/intro-to-collection-runs/)
* [Chai Assertion Library](https://www.chaijs.com/)
* [JSON Schema Documentation](https://json-schema.org/)
