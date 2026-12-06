# Postman Scripts

Postman Scripts allow developers to automate request preparation, manipulate variables, generate dynamic data, validate responses, and control API testing workflows using JavaScript.

Scripts make API collections more flexible and reusable by reducing manual operations and enabling request automation.

Postman supports two primary script execution stages:

* **Pre-request Scripts:** Execute before sending an HTTP request.
* **Post-response Scripts:** Execute after receiving an HTTP response.

This guide covers Postman scripting fundamentals, the Postman Sandbox, variables, request manipulation, authentication workflows, dynamic data, script execution order, reusable logic, and automation patterns.

# 🗁 Why Postman Scripts Matter

Without scripts, API testing often requires manually copying values, generating tokens, preparing timestamps, and checking responses.

Scripts automate these operations.

Common use cases include:

* Generating dynamic request data.
* Creating timestamps and unique identifiers.
* Retrieving and storing authentication tokens.
* Setting request variables.
* Validating API responses.
* Extracting resource identifiers.
* Chaining requests.
* Reusing common utility functions.
* Automating test workflows.
* Implementing conditional execution.

# 🗁 Postman Scripting Architecture

Postman executes JavaScript inside its scripting environment, commonly referred to as the Postman Sandbox.

The sandbox provides APIs for accessing request information, responses, variables, assertions, and other supported functionality.

```mermaid
flowchart TD
    A["Postman Collection"] --> B["Collection Pre-request Script"]
    B --> C["Folder Pre-request Script"]
    C --> D["Request Pre-request Script"]
    D --> E["Resolve Request Configuration"]
    E --> F["Send HTTP Request"]
    F --> G["Receive Response"]
    G --> H["Collection Post-response Script"]
    H --> I["Folder Post-response Script"]
    I --> J["Request Post-response Script"]
    J --> K["Complete Request Execution"]
```

The exact script execution behavior depends on the collection structure and execution context. Scripts at higher levels can run in addition to scripts defined at lower levels.

# 🗁 Pre-request Scripts

Pre-request Scripts execute before Postman sends an HTTP request.

They are useful when request data must be generated or prepared dynamically.

Typical use cases:

* Generate timestamps.
* Create unique identifiers.
* Set environment variables.
* Calculate request signatures.
* Generate authentication data.
* Prepare request parameters.
* Configure dynamic headers.

Example:

```javascript
const timestamp = new Date().toISOString();

pm.environment.set("request_timestamp", timestamp);
```

Use the variable in a request:

```http
POST {{base_url}}/events
Content-Type: application/json
```

Request body:

```json
{
    "event": "user.created",
    "timestamp": "{{request_timestamp}}"
}
```

# 🗁 Post-response Scripts

Post-response Scripts execute after Postman receives a response.

They are commonly used for:

* Validating HTTP status codes.
* Checking response headers.
* Testing response structures.
* Extracting identifiers.
* Storing access tokens.
* Updating variables.
* Preparing data for subsequent requests.

Example:

```javascript
const response = pm.response.json();

pm.test("Request succeeds", function () {
    pm.response.to.have.status(200);
});

if (response.id !== undefined) {
    pm.collectionVariables.set("resource_id", response.id);
}
```

# 🗁 Accessing the Postman API

Postman exposes the `pm` object to provide access to scripting functionality.

Common interfaces include:

| API | Purpose |
|---|---|
| `pm.request` | Current request information |
| `pm.response` | Current response information |
| `pm.environment` | Environment variables |
| `pm.collectionVariables` | Collection variables |
| `pm.globals` | Global variables |
| `pm.variables` | Variable access across scopes |
| `pm.iterationData` | Data associated with the current iteration |
| `pm.info` | Execution information |
| `pm.test()` | Define test cases |
| `pm.expect()` | Perform assertions |
| `pm.sendRequest()` | Send additional HTTP requests |
| `pm.execution` | Access execution control APIs |

The available methods and properties depend on the Postman Sandbox API version.

# 🗁 Accessing Request Information

The `pm.request` object provides information about the request currently being executed.

Example:

```javascript
console.log(pm.request.method);
console.log(pm.request.url.toString());
```

Inspect request headers:

```javascript
pm.request.headers.each(function (header) {
    console.log(header.key);
});
```

Inspect the request body mode:

```javascript
console.log(pm.request.body?.mode);
```

Avoid logging sensitive header values, request bodies containing passwords, or authentication tokens.

# 🗁 Accessing Response Information

The `pm.response` object provides details about the received response.

Common properties include:

| Property | Description |
|---|---|
| `pm.response.code` | HTTP status code |
| `pm.response.status` | Status text |
| `pm.response.responseTime` | Response time in milliseconds |
| `pm.response.headers` | Response headers |
| `pm.response.text()` | Response body as text |
| `pm.response.json()` | Parsed JSON response body |

Example:

```javascript
console.log(pm.response.code);
console.log(pm.response.status);
console.log(pm.response.responseTime);
```

Parse JSON:

```javascript
const response = pm.response.json();

console.log(response);
```

Only parse the body as JSON when the endpoint is expected to return valid JSON.

# 🗁 Working with Variables in Scripts

Postman scripts can read and update variables at different scopes.

Common methods include:

```javascript
pm.environment.set("token", "example-token");

const token = pm.environment.get("token");

pm.environment.unset("token");
```

Collection variables:

```javascript
pm.collectionVariables.set("user_id", 101);

const userId = pm.collectionVariables.get("user_id");

pm.collectionVariables.unset("user_id");
```

Global variables:

```javascript
pm.globals.set("application_name", "API Testing");

const applicationName = pm.globals.get("application_name");

pm.globals.unset("application_name");
```

Iteration data:

```javascript
const email = pm.iterationData.get("email");

console.log(email);
```

Use the variable scope that matches the intended lifetime and sharing requirements.

# 🗁 Using pm.variables

The `pm.variables` API provides convenient access to resolved variables.

Example:

```javascript
const baseUrl = pm.variables.get("base_url");

console.log(baseUrl);
```

This is useful when a script should retrieve the effective value without explicitly selecting a particular scope.

To inspect the resolved value of a variable, use:

```javascript
const accessToken = pm.variables.get("access_token");
```

When multiple scopes contain the same variable name, Postman's variable precedence determines the resolved value.

# 🗁 Generating Unique Identifiers

Unique identifiers are useful when creating test resources.

Generate a UUID:

```javascript
const requestId = pm.variables.replaceIn("{{$guid}}");

pm.collectionVariables.set("request_id", requestId);
```

Use it in a request header:

```http
X-Request-ID: {{request_id}}
```

Another approach uses JavaScript:

```javascript
const requestId = crypto.randomUUID();

pm.environment.set("request_id", requestId);
```

The availability of JavaScript APIs depends on the Postman Sandbox runtime.

# 🗁 Generating Timestamps

Generate an ISO 8601 timestamp:

```javascript
const timestamp = new Date().toISOString();

pm.environment.set("timestamp", timestamp);
```

Generate a Unix timestamp in seconds:

```javascript
const unixTimestamp = Math.floor(Date.now() / 1000);

pm.environment.set("unix_timestamp", unixTimestamp);
```

Generate a timestamp in milliseconds:

```javascript
const timestampMs = Date.now();

pm.environment.set("timestamp_ms", timestampMs);
```

These values can be used in APIs that require timestamps, expiration values, or event metadata.

# 🗁 Generating Random Test Data

Scripts can generate test values dynamically.

Random integer:

```javascript
const randomNumber = Math.floor(Math.random() * 1000) + 1;

pm.environment.set("random_number", randomNumber);
```

Random email:

```javascript
const randomEmail =
    `user-${pm.variables.replaceIn("{{$guid}}")}@example.com`;

pm.environment.set("random_email", randomEmail);
```

Random boolean:

```javascript
const isActive = Math.random() >= 0.5;

pm.environment.set("is_active", isActive);
```

Use controlled datasets when test results must be reproducible. Randomized test data should be recorded when troubleshooting failures.

# 🗁 Dynamic Variables

Postman provides built-in dynamic variables for generating values without manually writing JavaScript.

Examples include:

| Dynamic Variable | Purpose |
|---|---|
| `{{$guid}}` | Generates a GUID |
| `{{$timestamp}}` | Generates a Unix timestamp |
| `{{$randomInt}}` | Generates a random integer |
| `{{$randomUUID}}` | Generates a random UUID |
| `{{$randomEmail}}` | Generates a random email address |
| `{{$randomFirstName}}` | Generates a random first name |
| `{{$randomLastName}}` | Generates a random last name |
| `{{$randomUserName}}` | Generates a random username |

Example request body:

```json
{
    "id": "{{$guid}}",
    "name": "{{$randomFirstName}}",
    "email": "{{$randomEmail}}"
}
```

Dynamic variable availability may vary with the Postman version and supported variable library.

# 🗁 Modifying Request Headers

Pre-request scripts can add or update request headers.

Example:

```javascript
pm.request.headers.upsert({
    key: "X-Request-ID",
    value: pm.variables.replaceIn("{{$guid}}")
});
```

Add a custom header:

```javascript
pm.request.headers.add({
    key: "X-Application",
    value: "Postman"
});
```

Remove a header:

```javascript
pm.request.headers.remove("X-Debug");
```

Use `upsert()` when a header should exist exactly once with the specified value.

# 🗁 Modifying URL Parameters

You can modify request query parameters using the request URL interface.

Example:

```javascript
pm.request.url.query.upsert({
    key: "timestamp",
    value: new Date().toISOString()
});
```

Remove a parameter:

```javascript
pm.request.url.query.remove("debug");
```

Query parameters may be recorded in logs and monitoring systems. Never place sensitive credentials in query parameters unless an API explicitly requires it.

# 🗁 Working with Request Bodies

Scripts can inspect request body configuration, but the body mode and structure determine how the data is represented.

For a raw JSON body:

```javascript
const requestBody = pm.request.body;

if (requestBody && requestBody.mode === "raw") {
    console.log("Raw request body configured");
}
```

For dynamically generated request bodies, a practical approach is to use variable placeholders.

Example:

```json
{
    "name": "{{random_name}}",
    "email": "{{random_email}}",
    "created_at": "{{timestamp}}"
}
```

Prepare these values in a pre-request script:

```javascript
pm.environment.set("random_name", "Test User");
pm.environment.set("random_email", "test@example.com");
pm.environment.set("timestamp", new Date().toISOString());
```

# 🗁 Sending Additional Requests with pm.sendRequest()

The `pm.sendRequest()` function allows a script to send an additional HTTP request.

It is useful for:

* Retrieving an access token.
* Fetching prerequisite data.
* Calling a setup endpoint.
* Performing auxiliary validation.
* Creating dependent test resources.

Example:

```javascript
pm.sendRequest({
    url: "https://api.example.com/health",
    method: "GET"
}, function (error, response) {
    if (error) {
        console.error("Health check failed");
        return;
    }

    console.log("Health status:", response.code);
});
```

Use additional requests carefully because they introduce network dependencies and can increase execution time.

# 🗁 Retrieving an Access Token Before a Request

A pre-request script can retrieve a token from an authentication endpoint.

Example:

```javascript
pm.sendRequest({
    url: pm.environment.get("auth_url"),
    method: "POST",
    header: {
        "Content-Type": "application/json"
    },
    body: {
        mode: "raw",
        raw: JSON.stringify({
            client_id: pm.environment.get("client_id"),
            client_secret: pm.environment.get("client_secret")
        })
    }
}, function (error, response) {
    if (error) {
        throw new Error("Unable to retrieve access token");
    }

    if (response.code !== 200) {
        throw new Error("Authentication request failed");
    }

    const tokenResponse = response.json();

    if (!tokenResponse.access_token) {
        throw new Error("Access token missing");
    }

    pm.environment.set(
        "access_token",
        tokenResponse.access_token
    );
});
```

Configure the target request to use:

```http
Authorization: Bearer {{access_token}}
```

This example illustrates a simplified token endpoint. Adapt the payload, status handling, and authentication method to the actual authorization server.

For OAuth 2.0, Postman's built-in OAuth 2.0 authorization configuration is generally preferable to implementing the complete authorization flow manually.

# 🗁 Request Chaining

Request chaining uses data from one API response in another request.

Example workflow:

```mermaid
flowchart TD
    A["Create User"] --> B["Extract User ID"]
    B --> C["Store User ID"]
    C --> D["Get User"]
    D --> E["Update User"]
    E --> F["Verify Updated User"]
    F --> G["Delete User"]
```

After the create request:

```javascript
const response = pm.response.json();

if (response.id !== undefined) {
    pm.collectionVariables.set("user_id", response.id);
}
```

The next request uses:

```http
GET {{base_url}}/users/{{user_id}}
```

After updating the user, verify the result:

```javascript
const response = pm.response.json();

pm.test("User name was updated", function () {
    pm.expect(response.name).to.equal("Updated User");
});
```

# 🗁 Conditional Request Execution

Postman provides execution control methods that can influence which request runs next during collection execution.

For example, `pm.execution.setNextRequest()` can direct collection execution to another request.

Example:

```javascript
if (pm.response.code === 200) {
    pm.execution.setNextRequest("Get User");
} else {
    pm.execution.setNextRequest(null);
}
```

Setting the next request to `null` stops the current collection execution flow.

The target request name or identifier must match an actual request in the collection.

This execution control is intended for collection runs and does not provide ordinary branching behavior when simply sending an individual request.

# 🗁 Skipping Tests Conditionally

Postman allows tests to be skipped when a particular condition is not met.

Example:

```javascript
if (pm.response.code === 200) {
    pm.test("Response contains user data", function () {
        const response = pm.response.json();

        pm.expect(response).to.have.property("id");
    });
}
```

For explicit skipped tests, use the supported `pm.test.skip()` interface where available.

Conditional execution is useful when an endpoint can return different valid response structures.

Avoid skipping tests simply to hide unexpected failures.

# 🗁 Reusable Utility Functions

Reusable functions reduce duplicate code across scripts.

Example:

```javascript
function assertSuccessfulResponse() {
    pm.test("Response is successful", function () {
        pm.expect(pm.response.code).to.be.within(200, 299);
    });
}

function assertJsonResponse() {
    pm.test("Response is JSON", function () {
        pm.response.to.be.json;
    });
}

assertSuccessfulResponse();
assertJsonResponse();
```

For logic shared across many requests, consider using collection-level scripts or carefully structured reusable packages.

Keep utility functions small and focused.

# 🗁 Collection-Level Scripts

Collection-level scripts execute for requests within the collection.

They are useful for shared behavior, such as:

* Setting common request metadata.
* Running shared response assertions.
* Initializing variables.
* Applying common authentication preparation.
* Recording execution information.

Example collection-level Pre-request Script:

```javascript
pm.request.headers.upsert({
    key: "X-Client",
    value: "Postman-Collection"
});
```

Example collection-level Post-response Script:

```javascript
pm.test("API responds successfully", function () {
    pm.expect(pm.response.code).to.be.within(200, 299);
});
```

Use collection-level scripts for truly shared logic. Avoid placing endpoint-specific assertions at the collection level.

# 🗁 Folder-Level Scripts

Folder-level scripts apply to requests contained in a folder.

They are useful when several requests share a specific behavior.

Example folder structure:

```text
API Collection
├── Public Endpoints
├── User Endpoints
│   ├── Get Profile
│   ├── Update Profile
│   └── Delete Profile
└── Admin Endpoints
    ├── Get Dashboard
    └── Manage Users
```

A folder-level script can apply shared authentication preparation or validation to all requests in the User Endpoints folder.

This reduces duplication while keeping unrelated requests independent.

# 🗁 Handling Script Errors

Script errors can occur because of:

* Undefined variables.
* Invalid JSON parsing.
* Missing response properties.
* Network failures.
* Incorrect method names.
* Unsupported runtime APIs.
* Incorrect callback handling.

Use defensive checks:

```javascript
const response = pm.response.json();

if (!response || typeof response !== "object") {
    throw new Error("Invalid response structure");
}

if (!response.id) {
    throw new Error("Response does not contain an ID");
}
```

For optional fields:

```javascript
if (response.profile?.email) {
    console.log("Profile email exists");
}
```

Avoid logging sensitive information while debugging scripts.

# 🗁 Debugging Postman Scripts

Useful debugging techniques include:

**Postman Console**

Open the Postman Console to inspect script logs, request activity, and debugging information.

Example:

```javascript
console.log("Request method:", pm.request.method);
console.log("Response status:", pm.response.code);
console.log("Response time:", pm.response.responseTime);
```

**Assertions**

Use assertions to make failures explicit:

```javascript
pm.test("User ID exists", function () {
    const response = pm.response.json();

    pm.expect(response.id).to.exist;
});
```

**Error Handling**

Use controlled error messages:

```javascript
try {
    const response = pm.response.json();

    pm.test("Response contains ID", function () {
        pm.expect(response.id).to.exist;
    });
} catch (error) {
    console.error("Unable to process response");
    throw error;
}
```

Do not output passwords, tokens, API keys, or other confidential values to logs.

# 🗁 Script Execution Order

Postman supports scripts at collection, folder, and request levels.

The general execution sequence is:

```mermaid
flowchart TD
    A["Collection Pre-request"] --> B["Folder Pre-request"]
    B --> C["Request Pre-request"]
    C --> D["Send Request"]
    D --> E["Receive Response"]
    E --> F["Collection Post-response"]
    F --> G["Folder Post-response"]
    G --> H["Request Post-response"]
    H --> I["Finish"]
```

Understanding this order helps diagnose problems involving variables, headers, authentication, and assertions.

A request-level script can prepare data specifically for that request, while collection-level scripts provide shared behavior.

# 🗁 Script Security Best Practices

Scripts can access sensitive request and environment data, so they should be treated as executable code.

Follow these practices:

* Never hardcode production credentials.
* Use Postman Vault or an approved secret manager for sensitive values.
* Avoid printing authentication tokens.
* Validate external responses before using their values.
* Do not execute untrusted scripts.
* Avoid unnecessary external requests.
* Keep scripts small and maintainable.
* Handle missing values and unexpected response structures.
* Use separate credentials for different environments.
* Review collection-level and folder-level scripts before sharing collections.
* Avoid disabling security validation to make a test pass.
* Do not send secrets to external services without authorization.

# 🗁 Practical Exercises

**Exercise: Generate Dynamic Request Data**

1. Create a POST request.
2. Add a Pre-request Script.
3. Generate a UUID.
4. Generate an ISO timestamp.
5. Store both values in environment variables.
6. Use the variables in the request body.

**Exercise: Extract and Reuse Resource IDs**

1. Create a resource using a POST request.
2. Extract the returned resource ID.
3. Store the ID in a collection variable.
4. Create a GET request using that variable.
5. Verify that the retrieved resource matches the created resource.

**Exercise: Retrieve an Access Token**

1. Configure a test authentication endpoint.
2. Use `pm.sendRequest()` to request a token.
3. Validate the token response.
4. Store the access token.
5. Use it in a protected API request.

**Exercise: Build Shared Validation Logic**

1. Create a collection with multiple requests.
2. Add a collection-level Post-response Script.
3. Validate successful HTTP responses.
4. Add request-specific assertions.
5. Run the collection.
6. Review the individual test results.

**Exercise: Implement Conditional Execution**

1. Create two requests in a collection.
2. Add a response condition to the first request.
3. Use `pm.execution.setNextRequest()` to select the next request.
4. Test the successful branch.
5. Test the failure branch.
6. Verify that collection execution stops when expected.

# 🗁 Key Takeaways

* Postman Scripts automate API request preparation and response validation.
* Pre-request Scripts execute before an HTTP request is sent.
* Post-response Scripts execute after the response is received.
* The `pm` object exposes Postman scripting functionality.
* Scripts can access variables, request data, response data, and execution information.
* Dynamic variables simplify test-data generation.
* `pm.sendRequest()` supports additional HTTP requests from scripts.
* Request chaining allows data to flow between API operations.
* Collection-level and folder-level scripts support reusable behavior.
* `pm.execution.setNextRequest()` controls collection execution flow.
* Secure script design is essential because scripts may handle sensitive credentials and API data.

# 🗁 Further Reading

* [Postman Documentation — Writing Scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/overview/)
* [Postman Documentation — Pre-request Scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/pre-request-scripts/)
* [Postman Documentation — Post-response Scripts](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-test-expect/)
* [Postman Documentation — Sandbox API Reference](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm/)
* [Postman Documentation — Collection Runner](https://learning.postman.com/docs/collections/running-collections/intro-to-collection-runs/)
