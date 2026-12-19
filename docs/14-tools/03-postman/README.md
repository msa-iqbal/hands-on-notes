# Postman

Postman is an API development and testing platform used to design, send, inspect, test, document, and automate HTTP API requests.

It is widely used by backend developers, frontend developers, QA engineers, and API architects to validate API behavior throughout the software development lifecycle.

Postman provides tools for working with REST APIs, GraphQL APIs, HTTP requests, authentication, environments, collections, automated tests, and API documentation.

# 🗁 What Is Postman?

Postman provides a graphical interface for interacting with APIs without requiring a custom application or writing a complete HTTP client.

Developers can construct requests, configure headers and authentication, submit request bodies, and inspect server responses.

Typical workflow:

```mermaid
flowchart TD
    A["Create API Request"] --> B["Configure Method and URL"]
    B --> C["Configure Headers and Authentication"]
    C --> D["Add Request Parameters or Body"]
    D --> E["Send Request"]
    E --> F["Receive HTTP Response"]
    F --> G["Inspect Status, Headers, and Body"]
    G --> H["Write Tests and Validate Behavior"]
```

# 🗁 Why Use Postman?

Postman simplifies API development and testing.

Common benefits include:

* Testing APIs without building a frontend.
* Inspecting HTTP requests and responses.
* Managing API endpoints in collections.
* Reusing values through variables.
* Configuring authentication methods.
* Testing response status codes and payloads.
* Automating API test workflows.
* Generating API documentation.
* Mocking API endpoints.
* Running requests through command-line automation.

# 🗁 Common Use Cases

| Use Case | Description |
|---|---|
| API Development | Test endpoints while implementing backend services |
| API Testing | Validate request and response behavior |
| Debugging | Inspect HTTP status codes, headers, and response bodies |
| Authentication Testing | Test tokens, API keys, and authorization flows |
| Integration Testing | Verify communication between services |
| Documentation | Describe endpoints and provide examples |
| Automation | Execute collections and test suites automatically |
| Mock Servers | Simulate API responses before backend implementation |

# 🗁 Postman and HTTP APIs

Postman works with HTTP-based communication.

An HTTP request contains several important components:

```text
HTTP Request
├── Method
├── URL
├── Headers
├── Query Parameters
├── Path Parameters
└── Request Body
```

The server returns an HTTP response:

```text
HTTP Response
├── Status Code
├── Response Headers
└── Response Body
```

Example request:

```http
GET /api/users/10 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 10,
  "name": "John Doe",
  "email": "john@example.com"
}
```

# 🗁 Supported HTTP Methods

Postman supports standard HTTP methods.

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover communication options supported by a resource |

Example REST API operations:

```http
GET    /api/users
GET    /api/users/10
POST   /api/users
PUT    /api/users/10
PATCH  /api/users/10
DELETE /api/users/10
```

# 🗁 Postman Architecture and Components

Postman organizes API development around reusable components.

```mermaid
flowchart TD
    A["Postman Workspace"] --> B["Collections"]
    A --> C["Environments"]
    A --> D["APIs"]
    B --> E["Folders"]
    E --> F["Requests"]
    F --> G["Scripts and Tests"]
    F --> H["Authentication"]
    F --> I["Headers and Body"]
    F --> J["Response"]
    C --> K["Variables"]
    D --> L["API Documentation"]
    D --> M["Mock Servers"]
```

Important components:

* Workspace: Organizes API development work.
* Collection: Groups related API requests.
* Folder: Organizes requests within a collection.
* Request: Defines an individual API operation.
* Environment: Stores configuration for different execution contexts.
* Variable: Stores reusable values.
* Script: Executes JavaScript before or after requests.
* Test: Validates API responses.
* Mock Server: Simulates API behavior.
* Documentation: Describes API endpoints and usage.

# 🗁 Postman Workspace

A workspace is a collaborative environment for organizing API development.

Workspaces help separate projects, teams, and development activities.

Common workspace types include:

| Workspace | Purpose |
|---|---|
| Personal Workspace | Individual API development |
| Team Workspace | Shared API development |
| Organization Workspace | Organize work across an organization |
| Public Workspace | Share publicly accessible API resources |

The available workspace types and collaboration features depend on the Postman plan and account configuration.

# 🗁 Postman Collections

A collection is a group of related API requests.

For example, an application may expose the following API resources:

```text
E-Commerce API
├── Authentication
│   ├── Register
│   ├── Login
│   └── Refresh Token
├── Users
│   ├── Get Users
│   ├── Get User
│   ├── Create User
│   ├── Update User
│   └── Delete User
├── Products
│   ├── Get Products
│   ├── Create Product
│   └── Update Product
└── Orders
    ├── Get Orders
    ├── Create Order
    └── Cancel Order
```

Collections make it easier to maintain, share, and execute related requests.

# 🗁 Postman Environments

Environments store configuration values for different deployment stages.

Typical environments:

| Environment | Base URL |
|---|---|
| Development | `http://localhost:3000` |
| Testing | `https://test-api.example.com` |
| Staging | `https://staging-api.example.com` |
| Production | `https://api.example.com` |

A request can use a variable instead of a hardcoded URL:

```text
{{baseUrl}}/api/users
```

Changing the active environment allows the same request to target a different server.

# 🗁 Postman Variables

Variables store reusable values.

Examples:

```text
baseUrl
accessToken
userId
apiVersion
```

Reference a variable using double curly braces:

```text
{{baseUrl}}/api/users/{{userId}}
```

Variables reduce duplication and simplify environment-specific configuration.

# 🗁 Authentication Support

Postman provides authentication configuration for common API security mechanisms.

| Authentication Type | Description |
|---|---|
| No Auth | Send requests without configured authentication |
| API Key | Send an API key through a header or query parameter |
| Bearer Token | Send a bearer access token |
| Basic Auth | Send a username and password using HTTP Basic authentication |
| Digest Auth | Use HTTP Digest authentication |
| OAuth 1.0 | Configure OAuth 1.0 authentication |
| OAuth 2.0 | Obtain and use OAuth 2.0 access tokens |
| AWS Signature | Sign requests using AWS authentication |
| Hawk | Use Hawk HTTP authentication |
| NTLM | Configure Windows-based NTLM authentication |

The authentication mechanism must match the API's security requirements.

# 🗁 Pre-request Scripts

Pre-request scripts execute before a request is sent.

They can be used to:

* Generate dynamic values.
* Set variables.
* Calculate timestamps.
* Prepare authentication data.
* Configure request behavior.

Example:

```javascript
const timestamp = Date.now();

pm.variables.set("requestTimestamp", timestamp);
```

# 🗁 Post-response Scripts and Tests

Post-response scripts execute after the server returns a response.

They can validate:

* HTTP status codes.
* Response time.
* JSON properties.
* Response headers.
* Business rules.
* API error handling.

Example:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

# 🗁 Postman Mock Servers

Mock servers simulate API endpoints without requiring a fully implemented backend.

They are useful when frontend and backend development happen in parallel.

Example:

```text
Frontend Application
       |
       v
Postman Mock Server
       |
       v
Simulated JSON Response
```

A mock endpoint can return:

```json
{
  "id": 101,
  "name": "Example Product",
  "price": 49.99
}
```

Mock responses help developers test frontend behavior before the real API is available.

# 🗁 Postman API Documentation

Postman can generate documentation from API collections.

Documentation commonly includes:

* Request methods and URLs.
* Parameters.
* Headers.
* Authentication requirements.
* Example request bodies.
* Example responses.
* Response status codes.

Well-maintained documentation helps frontend developers, backend developers, and external API consumers understand how to use an API.

# 🗁 Postman Automation

Postman supports automated execution of collections.

Common automation capabilities include:

* Collection Runner.
* Postman CLI.
* Scheduled collection runs.
* CI/CD integration.
* Automated response validation.
* Test reporting.

A typical automation workflow:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI/CD Pipeline Starts"]
    B --> C["Deploy or Start API"]
    C --> D["Execute Postman Collection"]
    D --> E["Run API Tests"]
    E --> F{"Tests Passed?"}
    F -->|"Yes"| G["Continue Pipeline"]
    F -->|"No"| H["Report Failure"]
```

# 🗁 Postman Desktop and Web Applications

Postman offers desktop and web-based application experiences.

| Application | Description |
|---|---|
| Desktop App | Installed application for API development |
| Web App | Browser-based Postman interface |
| Postman CLI | Command-line collection execution |
| Postman API | Programmatic access to supported Postman resources |

Some capabilities require additional configuration, such as a desktop agent for particular network access scenarios.

# 🗁 Postman vs cURL

Both Postman and cURL can send HTTP requests, but they serve different workflows.

| Feature | Postman | cURL |
|---|---|---|
| Interface | Graphical and command-line workflows | Command-line |
| Request Configuration | Visual editor | Command arguments |
| Collections | Built-in collection management | External scripts and files |
| Environments | Built-in environment management | Shell variables and configuration |
| Automated Testing | JavaScript-based tests and collection runs | Shell scripts and external testing tools |
| Documentation | Integrated API documentation | External documentation |
| CI/CD | Postman CLI and integrations | Native shell-based automation |
| Debugging | Visual request and response inspection | Terminal output and verbose mode |

Use Postman for structured API development and collaborative testing. Use cURL for lightweight command-line requests, scripting, and terminal-based workflows.

# 🗁 Postman Project Workflow

A practical API development workflow:

1. Create a workspace for the project.
2. Create a collection for the API.
3. Configure an environment and base URL.
4. Add requests for each API endpoint.
5. Configure authentication.
6. Define reusable variables.
7. Execute requests and inspect responses.
8. Add automated tests.
9. Organize requests into folders.
10. Document the API.
11. Run collections during development and CI/CD.
12. Maintain the collection as the API evolves.

# 🗁 Learning Roadmap

```mermaid
flowchart TD
    A["Postman Fundamentals"] --> B["HTTP Requests"]
    B --> C["Collections"]
    C --> D["Environments"]
    D --> E["Variables"]
    E --> F["Authentication"]
    F --> G["Automated Tests"]
    G --> H["Pre-request and Post-response Scripts"]
    H --> I["Mock Servers"]
    I --> J["CLI and Automation"]
```

# 🗁 Best Practices

* Organize requests into meaningful collections and folders.
* Use environment variables for deployment-specific configuration.
* Avoid hardcoding access tokens and sensitive credentials.
* Use appropriate authentication mechanisms.
* Validate both successful and unsuccessful API responses.
* Include meaningful test names and assertions.
* Keep request examples synchronized with actual API behavior.
* Use mock servers when backend implementation is incomplete.
* Execute API tests as part of CI/CD workflows.
* Document request parameters and response schemas.
* Keep collections maintainable and reusable.
* Avoid storing production secrets in shared collections.

# 🗁 Practice Exercises

1. Create a Postman workspace.
2. Create a collection named `Learning API`.
3. Add a GET request to `https://jsonplaceholder.typicode.com/users`.
4. Send the request and inspect the response.
5. Add a POST request with a JSON request body.
6. Configure a custom request header.
7. Create a development environment.
8. Define a `baseUrl` variable.
9. Replace a hardcoded URL with `{{baseUrl}}`.
10. Configure bearer token authentication using a test token.
11. Write a test for the HTTP status code.
12. Validate a property in the JSON response.
13. Organize requests into folders.
14. Execute the collection using Collection Runner.
15. Explore mock servers and API documentation.

# 🗁 Further Reading

* [Postman Official Documentation](https://learning.postman.com/docs/introduction/overview/)
* [Postman API Platform](https://www.postman.com/)
* [Postman Learning Center](https://learning.postman.com/)
* [Postman API Documentation](https://learning.postman.com/docs/publishing-your-api/documenting-your-api/)
* [Postman CLI Documentation](https://learning.postman.com/docs/postman-cli/postman-cli-overview/)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
