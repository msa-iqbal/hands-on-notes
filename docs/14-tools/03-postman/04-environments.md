# Postman Environments

A Postman environment is a collection of variables that stores configuration values for a particular execution context.

Environments allow developers to execute the same API requests against different systems without manually changing URLs, credentials, or configuration values.

For example, an application may have separate environments for:

* Local development.
* Development server.
* Testing.
* Staging.
* Production.

Instead of maintaining separate collections for every deployment environment, developers can use one collection with environment-specific variables.

# 🗁 Why Environments Are Important

Consider an application deployed in three environments.

| Environment | Base URL |
|---|---|
| Development | `http://localhost:3000/api` |
| Staging | `https://staging.example.com/api` |
| Production | `https://api.example.com/api` |

Without environments, developers might manually modify request URLs whenever they switch systems.

This introduces several problems:

* Incorrect requests sent to production.
* Inconsistent endpoint configuration.
* Repeated manual modifications.
* Increased maintenance effort.
* Greater risk of exposing sensitive information.

Postman environments solve this problem by separating configuration from request definitions.

# 🗁 Understanding Environment Structure

An environment contains variables represented by key-value pairs.

Example:

```json
{
  "id": "development",
  "name": "Development",
  "values": [
    {
      "key": "base_url",
      "value": "http://localhost:3000/api",
      "enabled": true
    },
    {
      "key": "api_version",
      "value": "v1",
      "enabled": true
    },
    {
      "key": "timeout",
      "value": "5000",
      "enabled": true
    }
  ]
}
```

The exported environment structure can contain additional metadata depending on the Postman format version.

# 🗁 Creating an Environment

To create an environment:

1. Open Postman.
2. Locate the Environments section.
3. Create a new environment.
4. Enter a descriptive name.
5. Add the required variables.
6. Provide initial and current values where applicable.
7. Save the environment.

Example:

```text
Environment: Development

Variable       Initial Value
---------------------------------------------
base_url       http://localhost:3000/api
api_version    v1
timeout        5000
```

Use names that clearly describe the environment's purpose.

# 🗁 Creating Multiple Environments

A typical backend project might use the following environments.

### 🖆 Local Environment

Used for development on a local machine.

```text
Name: Local

base_url = http://localhost:3000/api
api_version = v1
```

### 🖆 Development Environment

Used for a shared development server.

```text
Name: Development

base_url = https://dev.example.com/api
api_version = v1
```

### 🖆 Staging Environment

Used for pre-production testing.

```text
Name: Staging

base_url = https://staging.example.com/api
api_version = v1
```

### 🖆 Production Environment

Used for production API operations.

```text
Name: Production

base_url = https://api.example.com/api
api_version = v1
```

Keep production credentials and sensitive configuration separate from development resources.

# 🗁 Selecting an Active Environment

Postman allows you to select an environment for request execution.

The selected environment provides values for matching variable references.

For example, if a request contains:

```text
{{base_url}}/users
```

Selecting the Development environment resolves it to:

```text
https://dev.example.com/api/users
```

Selecting Production resolves it to:

```text
https://api.example.com/api/users
```

The request itself remains unchanged.

Always verify the active environment before sending requests, especially when working with production APIs.

# 🗁 Using Environment Variables in Requests

Variables are referenced using double curly braces.

Syntax:

```text
{{variable_name}}
```

Example:

```text
{{base_url}}/users
```

Other examples:

```text
{{base_url}}/products
{{base_url}}/orders
{{base_url}}/users/42
```

Variables can be used in different parts of a request:

* URL.
* Query parameters.
* Headers.
* Request body.
* Authorization configuration.
* Scripts.

Example request:

```http
GET {{base_url}}/users/42
Accept: application/json
Authorization: Bearer {{access_token}}
```

Example JSON body:

```json
{
  "name": "{{user_name}}",
  "email": "{{user_email}}"
}
```

# 🗁 Initial Values and Current Values

Postman environments support two value columns:

* Initial value: The value intended for sharing and synchronization with collaborators.
* Current value: The local runtime value used during request execution.

These values support different workflows.

Example:

| Variable | Initial Value | Current Value |
|---|---|---|
| base_url | `https://dev.example.com/api` | `http://localhost:3000/api` |
| access_token | Empty | Local development token |
| api_version | `v1` | `v1` |

A developer can maintain a local current value without changing the shared initial configuration.

The exact synchronization behavior depends on the current Postman application and collaboration settings.

For sensitive credentials, use an appropriate secret-management mechanism rather than relying on ordinary shared values.

# 🗁 Environment Variables for Authentication

Authentication credentials often differ between environments.

Example:

| Environment | Token Variable |
|---|---|
| Development | Development access token |
| Staging | Staging access token |
| Production | Production access token |

Configure a request:

```http
Authorization: Bearer {{access_token}}
```

When the active environment changes, the request uses the corresponding token value.

Never copy production credentials into a development environment unnecessarily.

# 🗁 Environment-Specific Headers

Some APIs require different headers depending on the target environment.

Example:

```text
Development:
X-Environment = development

Staging:
X-Environment = staging

Production:
X-Environment = production
```

Configure a request header:

```http
X-Environment: {{environment_name}}
```

This approach is useful for APIs that use custom environment identifiers.

Do not add custom headers unless the API requires them.

# 🗁 Environment Variables in Scripts

Postman scripts can read and modify environment variables through the Postman scripting API.

Read a variable:

```javascript
const baseUrl = pm.environment.get("base_url");

console.log("Base URL:", baseUrl);
```

Set a variable:

```javascript
pm.environment.set("api_version", "v2");
```

Remove a variable:

```javascript
pm.environment.unset("temporary_value");
```

Check whether a variable exists:

```javascript
const token = pm.environment.get("access_token");

if (!token) {
    console.log("Access token is not configured.");
}
```

Environment changes made by scripts can affect subsequent requests in the execution context.

# 🗁 Dynamic Environment Configuration

You can use variables to configure request behavior dynamically.

Example:

```javascript
const requestId = pm.variables.replaceIn("{{$guid}}");

pm.environment.set("request_id", requestId);
```

Then use the variable in a request header:

```http
X-Request-ID: {{request_id}}
```

Dynamic values are useful for:

* Request identifiers.
* Test data.
* Temporary authentication values.
* Correlation IDs.
* Timestamp-based scenarios.

# 🗁 Environment Variables and Other Variable Scopes

Postman supports multiple variable scopes.

Important scopes include:

* Global.
* Collection.
* Environment.
* Data.
* Local.

Environment variables are specifically associated with an environment.

A request can use variables from different scopes, and the effective value depends on Postman's variable resolution precedence.

The dedicated variables document explains scopes, precedence, and resolution in detail.

# 🗁 Switching Between Environments

A common workflow uses the same collection against multiple environments.

```mermaid
flowchart TD
    A[Postman Collection] --> B{Select Environment}
    B --> C[Local]
    B --> D[Development]
    B --> E[Staging]
    B --> F[Production]
    C --> G[Resolve Variables]
    D --> G
    E --> G
    F --> G
    G --> H[Execute API Request]
```

The request definition remains the same while environment variables determine the target configuration.

# 🗁 Environment Configuration Architecture

A maintainable project separates API request definitions from deployment configuration.

```text
Postman Project
├── Collections
│   └── Backend API
│       ├── Authentication
│       ├── Users
│       ├── Products
│       └── Orders
├── Environments
│   ├── Local
│   ├── Development
│   ├── Staging
│   └── Production
└── Documentation
    └── API Usage
```

This architecture reduces duplication and makes API testing easier across deployment stages.

# 🗁 Managing Environment Changes

Environment configuration should be maintained carefully.

When modifying variables:

1. Identify which requests use the variable.
2. Confirm the intended environment.
3. Update the appropriate value.
4. Save the configuration.
5. Test a representative request.
6. Verify that other environments remain unaffected.

For shared environments, coordinate changes with team members.

# 🗁 Exporting Environments

Postman allows environment configurations to be exported.

A typical workflow:

1. Open the Environments section.
2. Select the environment.
3. Open its management menu.
4. Choose Export.
5. Save the environment JSON file.

Example filename:

```text
development.postman_environment.json
```

Exported files may contain sensitive values. Inspect them before committing or sharing.

# 🗁 Importing Environments

To import an environment:

1. Open Postman.
2. Select Import.
3. Choose the exported environment JSON file.
4. Review the imported configuration.
5. Complete the import.
6. Select the environment when needed.

Imported environment configurations may require local credentials or other machine-specific values to be supplied again.

# 🗁 Environment Security

Environment configuration frequently contains sensitive information.

Examples include:

* API tokens.
* Database credentials.
* Client secrets.
* Session identifiers.
* Private service URLs.
* Authentication configuration.

Follow these practices:

* Do not commit real credentials to Git.
* Avoid sharing production tokens.
* Use approved secret-management capabilities for sensitive values.
* Restrict workspace access.
* Rotate exposed credentials.
* Keep development and production credentials separate.
* Review exported files before sharing.
* Use least-privilege credentials.
* Avoid printing secrets in Postman Console output.

Environment variables are configuration mechanisms, not automatically secure secret storage.

# 🗁 Common Environment Problems

### 🖆 Variable Not Resolved

Example:

```text
{{base_url}}/users
```

Possible causes:

* No environment selected.
* Variable does not exist.
* Variable is disabled.
* Variable name is misspelled.
* Variable has no usable value.

Verify the variable name and active environment.

### 🖆 Incorrect Environment Selected

A request might unexpectedly target staging instead of development.

Check the active environment before execution.

### 🖆 Incorrect Base URL

A base URL may contain an unexpected path prefix or missing API version.

Verify the complete resolved URL.

### 🖆 Stale Authentication Token

A stored token may have expired.

Refresh the token or authenticate again.

### 🖆 Initial and Current Value Mismatch

A collaborator may see a different shared value from the local runtime value.

Inspect both values and understand which one is being used.

### 🖆 Missing Imported Environment

An imported collection may reference variables that are not available locally.

Import or recreate the required environment and configure its values.

### 🖆 Sensitive Values Accidentally Shared

Exported environments can expose credentials.

Remove sensitive values and rotate credentials if they have already been disclosed.

# 🗁 Recommended Environment Strategy

For a backend application, maintain a predictable environment structure.

| Environment | Purpose | Typical Configuration |
|---|---|---|
| Local | Developer workstation | Localhost URL |
| Development | Shared development | Development server |
| Testing | Automated testing | Test server |
| Staging | Release verification | Staging server |
| Production | Live application | Production server |

Use consistent variable names across all environments.

Example:

```text
base_url
api_version
access_token
client_id
request_timeout
environment_name
```

This allows the same collection to work across multiple deployment targets.

# 🗁 Best Practices

* Create separate environments for distinct deployment stages.
* Use consistent variable names.
* Keep environment-specific URLs outside request definitions.
* Verify the selected environment before sending requests.
* Separate credentials between environments.
* Use current values for local configuration where appropriate.
* Avoid committing secrets to version control.
* Document required variables.
* Validate environment configuration before automated runs.
* Review imported and exported environment files.
* Keep production configuration access restricted.

# 🗁 Practical Exercises

**Exercise 1: Create Development and Production Environments**

Create two environments:

```text
Development
base_url = https://jsonplaceholder.typicode.com
environment_name = development
```

```text
Production
base_url = https://api.example.com
environment_name = production
```

Use placeholder production values rather than sending requests to an actual production service.

**Exercise 2: Create a Variable-Based Request**

Configure:

```http
GET {{base_url}}/users/1
```

Select the Development environment and send the request.

**Exercise 3: Switch Environments**

Switch between Development and Production.

Inspect the resolved request URL.

**Exercise 4: Add Authentication Variables**

Create an environment variable:

```text
access_token = YOUR_ACCESS_TOKEN
```

Configure:

```http
Authorization: Bearer {{access_token}}
```

Use a test credential only.

**Exercise 5: Use Variables in Scripts**

Add a pre-request script:

```javascript
pm.environment.set("request_started", new Date().toISOString());

console.log("Request preparation completed.");
```

Inspect the environment variable after execution.

**Exercise 6: Export and Import**

Export an environment, import it again, and verify that the expected configuration is preserved.

Before sharing the exported file, remove sensitive values.

# 🗁 Further Reading

* [Postman Documentation — Manage Environments](https://learning.postman.com/docs/sending-requests/variables/managing-environments/)
* [Postman Documentation — Variables](https://learning.postman.com/docs/sending-requests/variables/variables/)
* [Postman Documentation — Using Variables](https://learning.postman.com/docs/sending-requests/variables/variables-intro/)
* [Postman Learning Center](https://learning.postman.com/docs/)
