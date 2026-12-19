# Postman Collections

A Postman collection is an organized group of API requests that belong to a particular application, service, or workflow.

Collections provide a structured way to manage API development and testing. Instead of creating individual requests repeatedly, developers can save related requests, organize them into folders, configure shared settings, and execute them together.

Collections are useful for:

* Organizing API endpoints.
* Reusing request configurations.
* Sharing API requests with development teams.
* Applying common authentication settings.
* Running automated API tests.
* Maintaining API documentation.
* Exporting and importing API resources.
* Integrating API tests into CI/CD pipelines.

For example, an e-commerce backend might have collections for authentication, users, products, orders, and payments.

# 🗁 Understanding Collection Structure

A collection supports a hierarchical organization of requests and folders.

Example:

```text
E-Commerce API
├── Authentication
│   ├── Register User
│   ├── Login
│   ├── Refresh Token
│   └── Logout
├── Users
│   ├── Get All Users
│   ├── Get User By ID
│   ├── Create User
│   ├── Update User
│   └── Delete User
├── Products
│   ├── Get Products
│   ├── Get Product By ID
│   ├── Create Product
│   └── Update Product
└── Orders
    ├── Create Order
    ├── Get Orders
    ├── Get Order By ID
    └── Cancel Order
```

The hierarchy helps developers locate requests and understand the API's resource organization.

# 🗁 Creating a Collection

To create a collection:

1. Open Postman.
2. Select the Collections section.
3. Choose the option to create a collection.
4. Enter a meaningful collection name.
5. Add a description.
6. Configure collection-level settings when required.
7. Save the collection.

Example collection name:

```text
Inventory Management API
```

A useful description might be:

```text
API requests for managing inventory,
products, stock movements, and suppliers.
```

# 🗁 Adding Requests to a Collection

Requests can be created directly inside a collection or saved into an existing collection.

To add a request:

1. Open the collection.
2. Create a new request.
3. Enter a descriptive request name.
4. Configure the HTTP method.
5. Enter the endpoint URL.
6. Configure headers, parameters, authentication, and body.
7. Save the request.

Example:

```text
Products
├── Get All Products
├── Get Product By ID
├── Create Product
├── Update Product
└── Delete Product
```

Use descriptive names that explain the operation rather than generic names such as `Request 1` or `Test API`.

# 🗁 Organizing Requests with Folders

Folders divide large collections into logical groups.

A folder can represent:

* An API resource.
* A business domain.
* An authentication workflow.
* A version of an API.
* A functional test scenario.

Example:

```text
CRM API
├── Authentication
├── Customers
├── Leads
├── Contacts
├── Opportunities
└── Reports
```

For larger applications, organizing by business domain generally makes collections easier to maintain.

# 🗁 Collection-Level Configuration

Collections can define settings inherited by their requests.

Common configuration areas include:

* Authentication.
* Variables.
* Scripts.
* Request authorization behavior.
* Documentation and descriptions.

Collection-level configuration reduces duplication.

For example, if every endpoint requires the same Bearer token, configure authentication at the collection level and let individual requests inherit it.

A request can override inherited settings when a different authentication method is required.

# 🗁 Collection-Level Authentication

Authentication can be configured once for an entire collection.

Example:

```text
Authorization Type: Bearer Token
Token: {{access_token}}
```

Requests inside the collection can inherit this configuration.

Advantages:

* Centralized authentication management.
* Reduced repeated configuration.
* Consistent authorization behavior.
* Easier token replacement.

A public endpoint or login request may need to override inherited authentication.

# 🗁 Collection Variables

Collection variables store values associated with a specific collection.

Example:

| Variable | Initial Value |
|---|---|
| api_version | v1 |
| resource_name | users |
| default_limit | 20 |

A request can reference these values:

```text
https://api.example.com/{{api_version}}/{{resource_name}}
```

Collection variables are useful when a value belongs to one collection rather than an entire environment or workspace.

Variable precedence and scope are explained in the dedicated variables document.

# 🗁 Collection Scripts

Collections can contain scripts that execute as part of request processing.

Two important script stages are:

* Pre-request scripts: Execute before a request is sent.
* Post-response scripts: Execute after a response is received.

Example pre-request script:

```javascript
console.log("Executing collection request");
```

Example post-response script:

```javascript
pm.test("Response status is successful", function () {
    pm.expect(pm.response.code).to.be.within(200, 299);
});
```

Collection-level scripts are useful for shared setup and validation logic.

For example:

* Generate request identifiers.
* Prepare common authentication data.
* Validate standard response headers.
* Apply common assertions.
* Record diagnostic information.

Avoid placing endpoint-specific behavior into collection-level scripts when it would make the collection difficult to understand.

# 🗁 Collection Inheritance

Postman supports inherited configuration from higher-level collection and folder settings.

A typical hierarchy is:

```mermaid
flowchart TD
    A[Collection Configuration] --> B[Folder Configuration]
    B --> C[Request Configuration]
    A --> C
```

For authentication, a request can inherit settings from its parent or override them.

This allows common configuration to be centralized while preserving request-specific flexibility.

When troubleshooting an unexpected setting, inspect the inheritance chain rather than checking only the request itself.

# 🗁 Saving and Managing Changes

Save changes after modifying important collection resources.

Changes can include:

* Request URL updates.
* Method changes.
* Header modifications.
* Body modifications.
* Authentication changes.
* Script updates.
* Folder organization.
* Collection descriptions.

For collaborative workspaces, review changes carefully before sharing them with teammates.

Use descriptive names and documentation to make collection maintenance easier.

# 🗁 Running a Collection

The Collection Runner executes requests in a collection or selected folder.

It is useful for:

* Running a group of API requests.
* Executing automated tests.
* Repeating test scenarios.
* Using data files for test input.
* Validating multiple endpoints.
* Checking API behavior after changes.

A typical collection execution workflow:

1. Open the collection.
2. Choose the collection runner option.
3. Select the requests to execute.
4. Configure the environment.
5. Set iteration or data-file options when needed.
6. Start the run.
7. Review the execution results.

A collection can also contain scripts that prepare later requests based on earlier responses.

# 🗁 Request Execution Order

Requests generally execute according to their configured collection or folder order during a collection run.

A workflow might look like:

```mermaid
flowchart TD
    A[Start Collection Run] --> B[Register User]
    B --> C[Authenticate User]
    C --> D[Retrieve Access Token]
    D --> E[Create Product]
    E --> F[Retrieve Product]
    F --> G[Update Product]
    G --> H[Delete Product]
    H --> I[Complete Run]
```

The sequence can be important when one request depends on a resource created by another request.

For example, a product retrieval request may require the product ID returned by a previous creation request.

# 🗁 Using Collection Runner Data

Collection Runner can use external data files to execute requests with different input values.

Common data formats include:

* JSON.
* CSV.

Example JSON data:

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

Example CSV data:

```csv
name,email
Muhammad,muhammad@example.com
Ahmed,ahmed@example.com
Rahim,rahim@example.com
```

Requests can reference data variables:

```json
{
  "name": "{{name}}",
  "email": "{{email}}"
}
```

Each iteration uses the corresponding data record.

# 🗁 Collection Documentation

Collections can document API requests and workflows.

Useful documentation includes:

* Collection purpose.
* Authentication requirements.
* Base URL configuration.
* Required headers.
* Request parameters.
* Request body examples.
* Expected response structures.
* Error response examples.
* Workflow dependencies.

Example description:

```text
Endpoint: Create Product

Method: POST

Purpose:
Creates a new product in the inventory.

Authentication:
Bearer Token

Required Fields:
- name
- price
- quantity

Expected Success Status:
201 Created
```

Good documentation helps developers understand how to use an API without repeatedly consulting implementation code.

# 🗁 Sharing Collections

Postman supports sharing collections through collaborative workspaces and other sharing mechanisms.

Common approaches include:

* Sharing within a team workspace.
* Sharing with workspace members.
* Exporting a collection.
* Sharing documentation or published API resources.
* Using source-control workflows for versioned collection files.

Available collaboration and access controls depend on workspace configuration and subscription capabilities.

Before sharing, inspect requests, scripts, environment references, and example data for sensitive information.

# 🗁 Exporting Collections

Exporting a collection creates a portable collection file.

Collection exports commonly use JSON.

A typical workflow:

1. Locate the collection.
2. Open its collection menu.
3. Select Export.
4. Choose the supported collection format.
5. Save the exported JSON file.

Example filename:

```text
inventory-api.postman_collection.json
```

Exported collections can be stored in a project repository when they contain no secrets or sensitive data.

# 🗁 Importing Collections

Importing allows developers to load previously exported collections.

To import:

1. Open Postman.
2. Select Import.
3. Choose a collection file.
4. Review the imported resource.
5. Confirm the import.

Imported collections can then be organized, modified, and executed.

Environment files may need to be imported or configured separately.

# 🗁 Version Control for Collections

Postman collections can be incorporated into a software development workflow.

A repository might contain:

```text
api-tests/
├── collections/
│   ├── authentication.postman_collection.json
│   ├── users.postman_collection.json
│   └── products.postman_collection.json
├── environments/
│   └── development.postman_environment.json
└── README.md
```

Version control helps teams:

* Review API test changes.
* Track request modifications.
* Restore previous collection versions.
* Share API test definitions.
* Integrate collections into automated pipelines.

Do not commit real environment secrets, access tokens, passwords, or production credentials.

# 🗁 Collection Organization Strategies

### 🖆 Organize by API Resource

```text
REST API
├── Users
├── Products
├── Orders
└── Payments
```

This approach is suitable for most REST APIs.

### 🖆 Organize by Business Domain

```text
Enterprise Platform
├── Identity Management
├── Inventory
├── Finance
├── Logistics
└── Reporting
```

This approach works well for large enterprise systems.

### 🖆 Organize by Test Scenario

```text
API Test Suite
├── Authentication Tests
├── User Registration Tests
├── Product Management Tests
├── Order Processing Tests
└── Authorization Tests
```

This approach is useful for QA and automated testing.

Choose a structure that matches the project's architecture and team workflow.

# 🗁 Common Collection Mistakes

### 🖆 Creating One Large Collection

Putting every request into one unstructured collection makes maintenance difficult.

Use folders and logical boundaries.

### 🖆 Duplicating Common Configuration

Repeated authentication headers and base URLs increase maintenance effort.

Use inherited configuration and variables.

### 🖆 Using Generic Request Names

Names such as `Request 1` and `Request 2` make collections difficult to understand.

Use descriptive names that explain the operation.

### 🖆 Forgetting to Save Changes

Unsaved modifications can be lost or omitted from shared resources.

Save important changes and verify their persistence.

### 🖆 Hardcoding Environment URLs

Hardcoded development URLs make requests difficult to reuse across environments.

Use environment variables for environment-specific values.

### 🖆 Sharing Secrets

Exported collections and environment files can expose sensitive data.

Review all exported content before committing or sharing it.

### 🖆 Overusing Collection-Level Scripts

Too much shared script logic can make individual requests difficult to understand.

Keep common behavior at collection level and endpoint-specific behavior close to the relevant request.

# 🗁 Recommended Collection Design

For a maintainable backend project, consider the following structure:

```text
E-Commerce API
├── Authentication
│   ├── Register
│   ├── Login
│   ├── Refresh Token
│   └── Logout
├── Users
│   ├── List Users
│   ├── Get User
│   ├── Create User
│   ├── Update User
│   └── Delete User
├── Products
│   ├── List Products
│   ├── Get Product
│   ├── Create Product
│   ├── Update Product
│   └── Delete Product
├── Orders
│   ├── Create Order
│   ├── List Orders
│   ├── Get Order
│   └── Cancel Order
└── Payments
    ├── Create Payment
    ├── Get Payment
    └── Refund Payment
```

Use a consistent naming convention across collections and requests.

# 🗁 Best Practices

* Create collections around meaningful API boundaries.
* Organize requests into resource-oriented folders.
* Use descriptive collection and request names.
* Centralize common authentication configuration.
* Reuse collection and environment variables appropriately.
* Keep shared scripts focused and maintainable.
* Save important requests.
* Document complex workflows.
* Use collection runs for repeatable validation.
* Store sanitized collection exports in version control.
* Review access permissions before sharing.
* Keep sensitive credentials outside exported artifacts.

# 🗁 Practical Exercises

**Exercise 1: Create a Collection**

Create a collection named:

```text
JSONPlaceholder API
```

Add folders:

```text
JSONPlaceholder API
├── Users
├── Posts
└── Comments
```

**Exercise 2: Add Requests**

Create these requests:

```text
Users
├── Get All Users
└── Get User By ID

Posts
├── Get All Posts
├── Get Post By ID
└── Create Post

Comments
├── Get All Comments
└── Get Comments By Post
```

Use the JSONPlaceholder API endpoints.

**Exercise 3: Configure Collection Authentication**

Configure a Bearer Token authentication setting using a placeholder variable:

```text
{{access_token}}
```

Inspect how requests inherit the collection configuration.

**Exercise 4: Add a Collection Script**

Add a post-response script that verifies successful HTTP responses:

```javascript
pm.test("Successful HTTP response", function () {
    pm.expect(pm.response.code).to.be.within(200, 299);
});
```

**Exercise 5: Export and Import**

Export the collection as a JSON file.

Import the exported file into Postman and verify that the folders and requests are preserved.

**Exercise 6: Execute a Collection**

Run the collection and inspect the execution results.

Identify failed requests and investigate their causes.

# 🗁 Further Reading

* [Postman Documentation — Collections](https://learning.postman.com/docs/collections/collections-overview/)
* [Postman Documentation — Collection Runner](https://learning.postman.com/docs/collections/running-collections/intro-to-collection-runs/)
* [Postman Documentation — Sharing Collections](https://learning.postman.com/docs/collaborating-in-postman/sharing/)
* [Postman Documentation — Import and Export](https://learning.postman.com/docs/getting-started/importing-and-exporting/)
* [Postman Learning Center](https://learning.postman.com/docs/)
