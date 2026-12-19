# Postman Variables

Variables in Postman store reusable values that can be referenced throughout requests, collections, environments, and scripts.

Instead of repeatedly writing the same URL, access token, resource identifier, or configuration value, you can define it once and reference it wherever needed.

Postman variables improve:

* Reusability.
* Maintainability.
* Environment configuration.
* Request organization.
* Automation.
* Test data management.
* Collaboration.

For example, instead of writing a complete API URL in every request:

```text
https://api.example.com/v1/users
https://api.example.com/v1/products
https://api.example.com/v1/orders
```

Define a variable:

```text
base_url = https://api.example.com/v1
```

Then reference it:

```text
{{base_url}}/users
{{base_url}}/products
{{base_url}}/orders
```

If the API host changes, you only need to update the variable.

# 🗁 Understanding Variable Syntax

Postman uses double curly braces to reference variables.

Syntax:

```text
{{variable_name}}
```

Examples:

```text
{{base_url}}
{{access_token}}
{{user_id}}
{{api_version}}
{{environment_name}}
```

Variable names should be descriptive and consistent.

A variable can be referenced in:

* Request URLs.
* Query parameters.
* Path parameters.
* Request headers.
* Request bodies.
* Authorization configuration.
* Pre-request scripts.
* Post-response scripts.

# 🗁 Types of Variables

Postman provides several variable scopes.

| Variable Scope | Description |
|---|---|
| Global | Available broadly across the workspace |
| Collection | Associated with a specific collection |
| Environment | Associated with a selected environment |
| Data | Supplied during collection runs |
| Local | Available temporarily during script execution |

Each scope serves a different purpose.

# 🗁 Global Variables

Global variables are available broadly across the workspace.

They are useful for values that need to be shared across multiple collections and environments.

Example:

```text
company_name = Example Technologies
```

Read a global variable:

```javascript
const company = pm.globals.get("company_name");

console.log(company);
```

Set a global variable:

```javascript
pm.globals.set("company_name", "Example Technologies");
```

Remove a global variable:

```javascript
pm.globals.unset("company_name");
```

Avoid using global variables for values that should differ between environments.

# 🗁 Collection Variables

Collection variables belong to a particular collection.

They are useful for configuration shared by requests within that collection.

Example:

```text
api_version = v1
resource_name = users
default_limit = 20
```

Read a collection variable:

```javascript
const version = pm.collectionVariables.get("api_version");

console.log(version);
```

Set a collection variable:

```javascript
pm.collectionVariables.set("api_version", "v2");
```

Remove a collection variable:

```javascript
pm.collectionVariables.unset("api_version");
```

Collection variables are useful when a value belongs to one API collection rather than the entire workspace.

# 🗁 Environment Variables

Environment variables belong to a specific environment.

They are particularly useful for managing deployment-specific configuration.

Example:

```text
Development:
base_url = http://localhost:3000/api

Staging:
base_url = https://staging.example.com/api

Production:
base_url = https://api.example.com/api
```

Read an environment variable:

```javascript
const baseUrl = pm.environment.get("base_url");

console.log(baseUrl);
```

Set an environment variable:

```javascript
pm.environment.set("base_url", "http://localhost:3000/api");
```

Remove an environment variable:

```javascript
pm.environment.unset("base_url");
```

Environment variables allow one collection to work against multiple deployment targets.

# 🗁 Data Variables

Data variables are supplied through external data files during collection execution.

They are useful for data-driven testing.

Supported data formats commonly include:

* JSON.
* CSV.

Example JSON data:

```json
[
  {
    "username": "muhammad",
    "email": "muhammad@example.com"
  },
  {
    "username": "ahmed",
    "email": "ahmed@example.com"
  }
]
```

Example CSV data:

```csv
username,email
muhammad,muhammad@example.com
ahmed,ahmed@example.com
```

Read a data variable:

```javascript
const username = pm.iterationData.get("username");

console.log(username);
```

Reference it in a request body:

```json
{
  "username": "{{username}}",
  "email": "{{email}}"
}
```

Each collection iteration uses the corresponding data record.

# 🗁 Local Variables

Local variables are temporary values available within the current script execution context.

Create a local variable:

```javascript
pm.variables.set("temporary_id", "12345");
```

Read it:

```javascript
const id = pm.variables.get("temporary_id");

console.log(id);
```

Local variables are useful for temporary calculations and request preparation.

They should not be treated as persistent storage.

# 🗁 Variable Scope and Precedence

Postman can resolve variables with the same name from multiple scopes.

The general precedence order, from highest to lowest, is:

1. Local.
2. Data.
3. Environment.
4. Collection.
5. Global.

A narrower scope takes precedence over a broader scope when the same variable name is defined in multiple places.

Example:

```text
Global:
base_url = https://global.example.com

Collection:
base_url = https://collection.example.com

Environment:
base_url = https://dev.example.com
```

When resolving `{{base_url}}` in that environment, the environment value takes precedence over the collection and global values.

A local variable or data variable with the same name can override it within its applicable execution context.

This precedence allows different parts of a collection to override shared configuration when necessary.

# 🗁 Variable Resolution Diagram

```mermaid
flowchart TD
    A[Resolve Variable] --> B{Local Variable Exists?}
    B -->|Yes| C[Use Local Value]
    B -->|No| D{Data Variable Exists?}
    D -->|Yes| E[Use Data Value]
    D -->|No| F{Environment Variable Exists?}
    F -->|Yes| G[Use Environment Value]
    F -->|No| H{Collection Variable Exists?}
    H -->|Yes| I[Use Collection Value]
    H -->|No| J{Global Variable Exists?}
    J -->|Yes| K[Use Global Value]
    J -->|No| L[Variable Not Resolved]
```

# 🗁 Using Variables in Request URLs

Variables make API URLs reusable.

Define:

```text
base_url = https://api.example.com/v1
```

Configure requests:

```http
GET {{base_url}}/users
```

```http
GET {{base_url}}/products
```

```http
GET {{base_url}}/orders
```

You can also use variables in path parameters:

```http
GET {{base_url}}/users/{{user_id}}
```

For example:

```text
user_id = 42
```

The resolved request URL becomes:

```text
https://api.example.com/v1/users/42
```

# 🗁 Using Variables in Query Parameters

Variables can provide dynamic query parameter values.

Example:

```http
GET {{base_url}}/products?category={{category}}&limit={{limit}}
```

Variable configuration:

```text
category = electronics
limit = 10
```

Resolved URL:

```text
https://api.example.com/v1/products?category=electronics&limit=10
```

Using the Params interface is often easier when managing many query parameters.

# 🗁 Using Variables in Headers

Variables can be used in HTTP headers.

Example:

```http
Authorization: Bearer {{access_token}}
X-API-Version: {{api_version}}
X-Request-ID: {{request_id}}
```

This approach is useful for authentication and application-specific request metadata.

# 🗁 Using Variables in Request Bodies

Variables can dynamically populate request body values.

Example:

```json
{
  "name": "{{user_name}}",
  "email": "{{user_email}}",
  "role": "{{user_role}}"
}
```

Variable configuration:

```text
user_name = Muhammad Iqbal
user_email = muhammad@example.com
user_role = developer
```

This is particularly useful when executing the same request with different test data.

# 🗁 Using Variables in Scripts

Postman's scripting API provides methods for reading and writing variables.

### 🖆 Read a Variable

```javascript
const baseUrl = pm.variables.get("base_url");

console.log("Base URL:", baseUrl);
```

`pm.variables.get()` resolves the effective value according to variable scope precedence.

### 🖆 Set a Variable

```javascript
pm.environment.set("user_id", "42");
```

### 🖆 Remove a Variable

```javascript
pm.environment.unset("user_id");
```

### 🖆 Check a Variable

```javascript
const token = pm.environment.get("access_token");

if (!token) {
    console.log("Access token is missing.");
}
```

### 🖆 Set a Collection Variable

```javascript
pm.collectionVariables.set("api_version", "v2");
```

### 🖆 Set a Global Variable

```javascript
pm.globals.set("application_name", "Inventory API");
```

Use the scope-specific API when you need predictable variable storage.

# 🗁 Dynamic Variables

Postman provides built-in dynamic variables for generating values during request execution.

Dynamic variables are referenced using double curly braces.

Examples:

| Dynamic Variable | Purpose |
|---|---|
| `{{$guid}}` | Generates a GUID |
| `{{$randomUUID}}` | Generates a random UUID |
| `{{$timestamp}}` | Generates a Unix timestamp |
| `{{$isoTimestamp}}` | Generates an ISO 8601 timestamp |
| `{{$randomInt}}` | Generates a random integer |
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

Dynamic values are useful for generating test data without manually creating every value.

# 🗁 Managing Variables Through the Interface

To create or modify variables:

1. Open the relevant collection or environment.
2. Locate its variable configuration.
3. Add a variable name.
4. Enter the initial value when applicable.
5. Enter the current value when applicable.
6. Save the configuration.
7. Reference the variable in a request.

Variables can also be created or updated through scripts.

# 🗁 Using Variables Across Requests

Variables can transfer data between related API operations.

Consider a user registration workflow:

```mermaid
sequenceDiagram
    participant P as Postman
    participant API as Backend API

    P->>API: POST /users
    API-->>P: 201 Created with user ID
    P->>P: Save returned user ID
    P->>API: GET /users/{user_id}
    API-->>P: Return user details
```

Example post-response script for the registration request:

```javascript
const response = pm.response.json();

pm.environment.set("user_id", response.id);
```

The next request can reference:

```http
GET {{base_url}}/users/{{user_id}}
```

This allows a collection to execute dependent API operations.

# 🗁 Example: Authentication Token Management

A login request may return an access token.

Example response:

```json
{
  "access_token": "example-access-token",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

A post-response script can store the token:

```javascript
const response = pm.response.json();

pm.environment.set("access_token", response.access_token);
```

Subsequent requests can use:

```http
Authorization: Bearer {{access_token}}
```

For production credentials, use approved secret-management capabilities and avoid exposing tokens through shared values, logs, or exported files.

# 🗁 Example: Data-Driven API Testing

Suppose an API accepts user registration data.

JSON data file:

```json
[
  {
    "name": "Muhammad",
    "email": "muhammad@example.com"
  },
  {
    "name": "Ahmed",
    "email": "ahmed@example.com"
  },
  {
    "name": "Rahim",
    "email": "rahim@example.com"
  }
]
```

Request body:

```json
{
  "name": "{{name}}",
  "email": "{{email}}"
}
```

The collection runner executes the request for each data record.

This makes it possible to test multiple input combinations without duplicating requests.

# 🗁 Variable Debugging

When a variable does not resolve correctly, inspect its scope and effective value.

Example:

```javascript
console.log("Effective base URL:", pm.variables.get("base_url"));
console.log("Environment value:", pm.environment.get("base_url"));
console.log("Collection value:", pm.collectionVariables.get("base_url"));
```

Check the following:

* Is the variable name correct?
* Does the variable exist?
* Is the intended environment selected?
* Is the variable enabled?
* Is the value empty?
* Is another scope overriding it?
* Was the value changed by a script?
* Does the variable belong to the expected collection?

Avoid logging sensitive values such as passwords and access tokens.

# 🗁 Common Variable Mistakes

### 🖆 Incorrect Variable Syntax

Incorrect:

```text
{base_url}/users
```

Correct:

```text
{{base_url}}/users
```

### 🖆 Incorrect Variable Name

A request references:

```text
{{baseURL}}
```

But the configured variable is:

```text
base_url
```

Variable names must match exactly.

### 🖆 Wrong Variable Scope

A variable may exist in the global scope while the developer expects an environment variable.

Use the appropriate scope-specific method.

### 🖆 Unexpected Scope Precedence

A local or data variable may override an environment variable with the same name.

Inspect the effective value using `pm.variables.get()`.

### 🖆 Missing Active Environment

An environment variable may not resolve because no suitable environment is selected.

Select the correct environment.

### 🖆 Empty Variable Value

A variable can exist but contain an empty value.

Check both the variable definition and its current runtime value.

### 🖆 Incorrect Script Execution Order

A variable may be referenced before the script that creates it has executed.

Review the request workflow and script stages.

# 🗁 Variable Naming Conventions

Use consistent, descriptive variable names.

Recommended examples:

```text
base_url
api_version
access_token
refresh_token
user_id
product_id
order_id
request_id
environment_name
```

For larger projects, consider prefixes that describe the purpose:

```text
auth_access_token
auth_refresh_token
api_base_url
test_user_id
test_product_id
```

Avoid unclear names such as:

```text
value1
temp
data
x
abc
```

# 🗁 Security Best Practices

Variables can contain sensitive information, so manage them carefully.

* Do not commit real credentials to source control.
* Avoid placing passwords in shared collection variables.
* Use approved secret-management capabilities for sensitive values.
* Keep production credentials separate from development credentials.
* Restrict access to shared workspaces.
* Rotate exposed tokens.
* Avoid printing secrets in console logs.
* Review exported collection and environment files.
* Do not store unnecessary personal or customer information in test variables.

A variable is not automatically secret simply because it is stored in an environment.

# 🗁 Best Practices

* Use environment variables for deployment-specific configuration.
* Use collection variables for collection-specific settings.
* Use data variables for external test datasets.
* Use local variables for temporary execution values.
* Use global variables sparingly.
* Follow consistent naming conventions.
* Avoid unnecessary duplicate variable definitions.
* Understand variable precedence before debugging.
* Use dynamic variables for generated test data.
* Reuse values returned by previous requests.
* Keep sensitive values out of logs and exported files.
* Document important variables and their expected values.

# 🗁 Practical Exercises

**Exercise 1: Create Basic Variables**

Create these variables:

```text
base_url = https://jsonplaceholder.typicode.com
user_id = 1
```

Send:

```http
GET {{base_url}}/users/{{user_id}}
```

**Exercise 2: Compare Variable Scopes**

Create a variable named `application_name` in global, collection, and environment scopes.

Assign a different value to each scope.

Use:

```javascript
console.log(pm.variables.get("application_name"));
```

Observe which value takes precedence.

**Exercise 3: Generate Dynamic Data**

Create a POST request using:

```json
{
  "id": "{{$guid}}",
  "name": "{{$randomFirstName}}",
  "email": "{{$randomEmail}}"
}
```

Observe the generated values.

**Exercise 4: Store a Response Value**

Use a post-response script to store a returned resource ID:

```javascript
const response = pm.response.json();

pm.environment.set("user_id", response.id);
```

Use the variable in another request.

**Exercise 5: Data-Driven Testing**

Create a JSON file containing multiple user records.

Use the Collection Runner to execute a request with each record.

**Exercise 6: Debug Variable Resolution**

Create the same variable in multiple scopes.

Inspect the effective value and explain why one scope takes precedence over another.

# 🗁 Further Reading

* [Postman Documentation — Variables](https://learning.postman.com/docs/sending-requests/variables/variables/)
* [Postman Documentation — Variable Scopes](https://learning.postman.com/docs/sending-requests/variables/variables/)
* [Postman Documentation — Dynamic Variables](https://learning.postman.com/docs/sending-requests/variables/variables/)
