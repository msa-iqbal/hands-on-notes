# API Versioning

API versioning is the practice of managing changes to an API over time while maintaining compatibility with existing clients.

As applications evolve, API requirements change. Developers may need to:

* Add new features.
* Modify resource representations.
* Rename fields.
* Remove deprecated functionality.
* Change validation rules.
* Introduce new authentication mechanisms.
* Improve API behavior.
* Replace outdated endpoints.

These changes can affect applications that already depend on the API.

For example, an existing API may return:

```json
{
  "id": "user-101",
  "name": "Alice"
}
```

A new version may introduce separate first and last names:

```json
{
  "id": "user-101",
  "firstName": "Alice",
  "lastName": "Johnson"
}
```

If an existing client expects the `name` property, removing it can break that client.

API versioning provides a controlled way to introduce breaking changes without unexpectedly disrupting existing consumers.

# 🗁 Why API Versioning Matters

Consider an API used by several applications:

```text
             API Server
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Web App  Mobile   Third-Party
                App       Client
```

Different clients may update at different speeds.

A web application can be updated immediately, while a mobile application may remain installed on users' devices for months.

Changing an API without considering these clients can cause compatibility problems.

Versioning helps maintain separate API contracts during transitions.

Important benefits include:

* Backward compatibility.
* Controlled breaking changes.
* Independent client migration.
* Predictable API evolution.
* Safer deployments.
* Clear documentation.
* Better integration management.

# 🗁 What Is an API Contract?

An API contract defines how clients and servers communicate.

It describes:

* Available endpoints.
* HTTP methods.
* Request parameters.
* Request body structures.
* Response representations.
* HTTP status codes.
* Authentication requirements.
* Error formats.
* Behavioral expectations.

For example:

```http
GET /api/v1/users/101
```

Contract:

```text
Method: GET
Endpoint: /api/v1/users/{id}

Response:
{
  "id": "user-101",
  "name": "Alice"
}

Success Status: 200
Not Found Status: 404
```

A breaking change modifies the contract in a way that can cause existing clients to stop working correctly.

Versioning should be based primarily on contract compatibility, not simply on internal implementation changes.

# 🗁 Breaking and Non-Breaking Changes

Understanding the difference between breaking and non-breaking changes is essential.

**Non-breaking changes**

These changes generally preserve compatibility with existing clients:

* Adding a new optional response field.
* Adding a new endpoint.
* Adding an optional query parameter.
* Adding a new resource.
* Adding an optional request field when the server handles its absence.
* Improving internal implementation without changing observable behavior.

Example:

Previous response:

```json
{
  "id": "product-101",
  "name": "Keyboard"
}
```

Updated response:

```json
{
  "id": "product-101",
  "name": "Keyboard",
  "available": true
}
```

An existing client that ignores unknown fields can continue working.

However, clients that validate exact response schemas or deserialize strictly may still be affected. Compatibility must be evaluated against actual consumer behavior.

**Breaking changes**

These changes can cause existing clients to fail:

* Removing a response field.
* Renaming a response field.
* Changing a field's data type.
* Changing endpoint paths.
* Changing HTTP method semantics.
* Removing an endpoint.
* Making an optional request field required.
* Changing authentication requirements incompatibly.
* Altering established business behavior.
* Changing error semantics in a way clients depend on.

Example:

Previous response:

```json
{
  "id": "product-101",
  "price": 85.5
}
```

Breaking response:

```json
{
  "id": "product-101",
  "price": {
    "amount": 85.5,
    "currency": "USD"
  }
}
```

The `price` field has changed from a number to an object.

Existing clients expecting a number may fail.

# 🗁 API Versioning Strategies

There are several ways to identify API versions.

Common approaches include:

* URI path versioning.
* Query parameter versioning.
* Custom request header versioning.
* Media type versioning.

Each approach has different trade-offs.

# 🗁 URI Path Versioning

URI path versioning places the version directly in the endpoint URL.

Example:

```http
GET /api/v1/users
GET /api/v2/users
```

A more complete API might look like:

```text
/api/v1/users
/api/v1/products
/api/v1/orders

/api/v2/users
/api/v2/products
/api/v2/orders
```

This is one of the most common approaches in public REST APIs.

**Advantages**

* Easy to understand.
* Visible in browser URLs and logs.
* Simple to document.
* Easy to test with HTTP clients.
* Straightforward routing.
* Different versions can coexist.

**Disadvantages**

* Version identifiers become part of resource URLs.
* Multiple versions may duplicate routing and implementation logic.
* Clients must update URLs when migrating.

**Example with Express**

```javascript
import express from "express";

const app = express();

const v1Router = express.Router();
const v2Router = express.Router();

v1Router.get("/users/:id", (req, res) => {
  res.json({
    id: req.params.id,
    name: "Alice",
  });
});

v2Router.get("/users/:id", (req, res) => {
  res.json({
    id: req.params.id,
    firstName: "Alice",
    lastName: "Johnson",
  });
});

app.use("/api/v1", v1Router);
app.use("/api/v2", v2Router);

app.listen(3000);
```

The application exposes two versions with different response representations.

# 🗁 Query Parameter Versioning

Query parameter versioning identifies the API version through a URL query parameter.

Example:

```http
GET /api/users?version=1
GET /api/users?version=2
```

Another possible convention is:

```http
GET /api/users?v=1
```

**Advantages**

* Keeps the resource path unchanged.
* Easy to add to existing APIs.
* Simple to test.
* Can be useful in systems that already use query-based API selection.

**Disadvantages**

* Version selection can become mixed with ordinary filtering parameters.
* Routing and caching configuration may require additional care.
* Version information is less obvious than in the path.

If the query parameter changes the representation, caches must distinguish responses based on the relevant query parameter.

# 🗁 Header Versioning

Header versioning identifies the API version through a custom request header.

Example:

```http
GET /api/users
API-Version: 2
```

The server reads the header and selects the appropriate API contract.

Another possible convention is:

```http
GET /api/users
X-API-Version: 2
```

**Advantages**

* Keeps resource URLs clean.
* Separates version selection from resource identification.
* Supports version negotiation through request metadata.

**Disadvantages**

* The version is not visible in the URL.
* Browser-based testing and debugging may require additional configuration.
* Caching must account for the version header.
* API documentation must explain the required header.

When a response varies according to a request header, HTTP caching may need an appropriate `Vary` header.

For example:

```http
Vary: API-Version
```

# 🗁 Media Type Versioning

Media type versioning uses the HTTP `Accept` header to select a representation.

Example:

```http
GET /api/users
Accept: application/vnd.example.v2+json
```

The server responds using the requested media type:

```http
HTTP/1.1 200 OK
Content-Type: application/vnd.example.v2+json
```

The media type identifies the representation expected by the client.

**Advantages**

* Uses standard HTTP content negotiation.
* Keeps URLs independent of representation versions.
* Allows different representations of the same resource.
* Separates resource identity from representation format.

**Disadvantages**

* More complex for many API consumers.
* Requires careful content negotiation.
* Less immediately understandable to developers unfamiliar with custom media types.
* Caching must account for the selected representation.

Media type versioning can be useful when an API places significant emphasis on representation negotiation.

# 🗁 Comparing Versioning Strategies

| Strategy | Example | Main advantage | Main trade-off |
| --- | --- | --- | --- |
| URI path | `/api/v2/users` | Simple and visible | Version appears in URL |
| Query parameter | `/api/users?v=2` | Easy to add | Version mixes with query parameters |
| Custom header | `API-Version: 2` | Clean resource URLs | Less visible during debugging |
| Media type | `Accept: application/vnd.example.v2+json` | HTTP content negotiation | More complex client implementation |

There is no universally correct strategy.

For many conventional REST APIs, URI path versioning is a practical default because it is easy to understand, implement, and document.

The most important requirement is consistency.

# 🗁 Major, Minor, and Patch Versions

Some APIs use semantic-style version numbers.

Example:

```text
v1.0.0
v1.1.0
v1.1.1
v2.0.0
```

These numbers generally follow:

```text
MAJOR.MINOR.PATCH
```

**Major version**

Introduces incompatible changes.

```text
v1 → v2
```

Examples:

* Removing fields.
* Changing response structures.
* Removing endpoints.
* Altering incompatible behavior.

**Minor version**

Introduces backward-compatible functionality.

```text
v1.0 → v1.1
```

Examples:

* Adding optional fields.
* Adding endpoints.
* Introducing optional query parameters.

**Patch version**

Introduces compatible corrections.

```text
v1.1.0 → v1.1.1
```

Examples:

* Fixing implementation bugs without changing the published contract.
* Correcting internal processing problems.
* Improving performance without changing observable behavior.

Not every API needs semantic version numbers in its public URLs.

Many APIs expose only major versions:

```http
/api/v1/users
/api/v2/users
```

Minor and patch changes can be managed within the same major API contract.

# 🗁 Backward Compatibility

Backward compatibility means newer server implementations continue supporting clients built against an earlier compatible contract.

For example, a server can add an optional field:

```json
{
  "id": "user-101",
  "name": "Alice",
  "email": "alice@example.com",
  "phone": null
}
```

An older client that uses only `id` and `name` should continue working.

Good compatibility practices include:

* Add optional fields instead of removing existing fields.
* Avoid changing existing field types.
* Preserve established endpoint behavior.
* Keep default values predictable.
* Avoid introducing new required request properties.
* Maintain existing error semantics.
* Document changes clearly.
* Test against existing clients.

Backward compatibility is not guaranteed merely because an API version number remains unchanged. It must be maintained through contract discipline and testing.

# 🗁 Forward Compatibility

Forward compatibility describes how clients handle newer API responses or features they may not fully understand.

For example, a response may include additional fields:

```json
{
  "id": "user-101",
  "name": "Alice",
  "email": "alice@example.com",
  "membership": "premium"
}
```

A tolerant client should generally ignore fields it does not use.

Example:

```javascript
const user = {
  id: response.id,
  name: response.name,
};
```

This client does not need to understand the `membership` field.

However, forward compatibility depends on the API contract and client implementation. Strict schema validation can intentionally reject unknown properties.

# 🗁 Versioning Request and Response Schemas

An API version can define separate request and response schemas.

Consider a user resource.

Version 1:

```json
{
  "id": "user-101",
  "name": "Alice Johnson"
}
```

Version 2:

```json
{
  "id": "user-101",
  "firstName": "Alice",
  "lastName": "Johnson"
}
```

The server can maintain separate representations while sharing internal business logic.

A useful architecture is:

```text
              HTTP Request
                   |
                   v
             Version Router
                   |
          +--------+--------+
          |                 |
          v                 v
        API v1            API v2
          |                 |
          v                 v
      v1 Mapper         v2 Mapper
          |                 |
          +--------+--------+
                   |
                   v
             Domain Service
                   |
                   v
                Database
```

The version-specific layer translates between the external API contract and the application's internal domain model.

This avoids unnecessarily duplicating business logic.

# 🗁 Version-Specific Express Structure

A project can organize API versions into separate modules.

Example:

```text
src/
├── app.js
├── routes/
│   ├── v1/
│   │   ├── index.js
│   │   └── users.routes.js
│   └── v2/
│       ├── index.js
│       └── users.routes.js
├── services/
│   └── users.service.js
└── mappers/
    ├── user-v1.mapper.js
    └── user-v2.mapper.js
```

Version 1 router:

```javascript
import { Router } from "express";
import { getUser } from "../../services/users.service.js";

const router = Router();

router.get("/:id", async (req, res) => {
  const user = await getUser(req.params.id);

  res.json({
    id: user.id,
    name: `${user.firstName} ${user.lastName}`,
  });
});

export default router;
```

Version 2 router:

```javascript
import { Router } from "express";
import { getUser } from "../../services/users.service.js";

const router = Router();

router.get("/:id", async (req, res) => {
  const user = await getUser(req.params.id);

  res.json({
    id: user.id,
    firstName: user.firstName,
    lastName: user.lastName,
  });
});

export default router;
```

Application registration:

```javascript
import express from "express";

import v1Router from "./routes/v1/index.js";
import v2Router from "./routes/v2/index.js";

const app = express();

app.use("/api/v1/users", v1Router);
app.use("/api/v2/users", v2Router);

export default app;
```

Both versions reuse the same service.

In larger applications, keep version-specific validation, mapping, and serialization separate when their contracts differ.

# 🗁 API Versioning in NestJS

NestJS supports URI-based versioning.

Enable versioning in the application bootstrap:

```typescript
import { NestFactory } from "@nestjs/core";
import { VersioningType } from "@nestjs/common";

import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableVersioning({
    type: VersioningType.URI,
  });

  await app.listen(3000);
}

bootstrap();
```

A controller can define its API version:

```typescript
import {
  Controller,
  Get,
  Version,
} from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Version("1")
  @Get()
  findAllV1() {
    return [
      {
        id: "user-101",
        name: "Alice Johnson",
      },
    ];
  }

  @Version("2")
  @Get()
  findAllV2() {
    return [
      {
        id: "user-101",
        firstName: "Alice",
        lastName: "Johnson",
      },
    ];
  }
}
```

With URI versioning, the endpoints are:

```http
GET /v1/users
GET /v2/users
```

NestJS also supports other versioning strategies, including header, media type, and custom versioning.

The application's global prefix and routing configuration determine the complete endpoint structure.

# 🗁 Deprecating API Versions

Deprecation means an API feature or version is still available but is scheduled for removal or replacement.

For example:

```text
API v1: Deprecated
API v2: Current
```

Deprecation gives clients time to migrate.

A responsible deprecation process should include:

* Announcing the deprecated version.
* Explaining why it is being replaced.
* Publishing migration instructions.
* Providing a replacement version.
* Communicating important dates.
* Monitoring usage of the old version.
* Offering support during migration.

An API may communicate deprecation through response headers.

Example:

```http
HTTP/1.1 200 OK
Deprecation: @1798761600
Sunset: Sun, 31 Jan 2027 00:00:00 GMT
Link: <https://api.example.com/docs/migrations/v1-to-v2>; rel="deprecation"
```

The `Deprecation` header uses a Structured Field date value. The `Sunset` header communicates when the resource is expected to become unavailable.

The dates and migration links should reflect the provider's actual policy.

A deprecated API should not be removed without following the announced lifecycle and contractual obligations.

# 🗁 API Version Lifecycle

A typical API version lifecycle looks like:

```text
Development
    |
    v
Released
    |
    v
Supported
    |
    v
Deprecated
    |
    v
Sunset
    |
    v
Retired
```

**Development**

The version is being designed and implemented.

**Released**

The version becomes available to API consumers.

**Supported**

The provider maintains the version and fixes relevant defects.

**Deprecated**

The provider recommends migrating to a newer version.

**Sunset**

The announced retirement date has arrived and the API is scheduled to stop serving requests.

**Retired**

The version is no longer available.

The exact lifecycle and terminology should be documented by the API provider.

# 🗁 Migration Between API Versions

A migration plan helps clients move from an older version to a newer one.

Suppose an application currently uses:

```http
GET /api/v1/users
```

The new version exposes:

```http
GET /api/v2/users
```

Version 1 returns:

```json
{
  "id": "user-101",
  "name": "Alice Johnson"
}
```

Version 2 returns:

```json
{
  "id": "user-101",
  "firstName": "Alice",
  "lastName": "Johnson"
}
```

The client must update its data handling.

Old client code:

```javascript
function displayUser(user) {
  console.log(user.name);
}
```

Updated client code:

```javascript
function displayUser(user) {
  console.log(`${user.firstName} ${user.lastName}`);
}
```

A migration guide should explain:

* Which endpoints changed.
* Which fields were renamed or removed.
* How request structures changed.
* How response structures changed.
* Whether authentication behavior changed.
* Which status codes or error formats changed.
* How to test the migration.
* When the previous version will be retired.

# 🗁 Versioning and Database Changes

API versioning and database schema versioning are different concerns.

An API version defines an external contract.

A database migration changes the internal data model.

For example:

```text
API v1
   |
   v
API Adapter
   |
   v
Domain Service
   |
   v
Database Schema
```

The API can expose different representations while using the same underlying database schema.

A database migration does not automatically require a new API version.

Likewise, a new API version does not necessarily require a database migration.

When both changes are necessary, coordinate them carefully.

A common approach is an expand-and-contract migration:

**Expand**

* Add the new database field.
* Keep the old field temporarily.
* Update the application to support both.

**Migrate**

* Copy or transform existing data.
* Update application reads and writes.
* Verify consistency.

**Contract**

* Remove the old field after all dependencies have migrated.

This approach reduces the risk of breaking older application instances during deployment.

# 🗁 Versioning and Caching

Different API versions can produce different representations of the same resource.

Caches must distinguish between those representations.

For URI versioning:

```http
GET /api/v1/users/101
GET /api/v2/users/101
```

The URLs are different, so ordinary URL-based cache keys distinguish them.

For header versioning:

```http
GET /api/users/101
API-Version: 1
```

```http
GET /api/users/101
API-Version: 2
```

The URLs are identical, but the representations differ.

The response should include:

```http
Vary: API-Version
```

This tells compliant HTTP caches that the response varies according to the request header.

The same principle applies to media type versioning through the `Accept` header.

# 🗁 Versioning and API Documentation

Each supported API version should have clear documentation.

For example:

```text
API Documentation
    |
    +---- Version 1
    |       |
    |       +---- Endpoints
    |       +---- Request Schemas
    |       +---- Response Schemas
    |       +---- Error Codes
    |
    +---- Version 2
            |
            +---- Endpoints
            +---- Request Schemas
            +---- Response Schemas
            +---- Error Codes
```

Documentation should identify:

* Current supported versions.
* Deprecated versions.
* Version selection strategy.
* Version-specific endpoints.
* Request and response differences.
* Migration instructions.
* Authentication requirements.
* Error handling conventions.
* Retirement schedules.

OpenAPI documents can be maintained separately for major API versions.

For example:

```text
openapi-v1.yaml
openapi-v2.yaml
```

This makes it easier for consumers to generate clients and understand contract differences.

# 🗁 API Versioning Best Practices

* Choose a versioning strategy that matches API requirements.
* Keep versioning conventions consistent.
* Version public contracts rather than internal implementation details.
* Avoid introducing breaking changes without a migration plan.
* Prefer backward-compatible additions when possible.
* Keep business logic shared between versions where appropriate.
* Isolate version-specific request and response transformations.
* Document every supported version.
* Communicate deprecation and retirement dates.
* Monitor traffic to deprecated versions.
* Test compatibility with existing clients.
* Consider caching behavior when version selection uses headers.
* Avoid maintaining unnecessary versions indefinitely.
* Use automated API contract tests to detect accidental breaking changes.

# 🗁 Common API Versioning Mistakes

**Creating a new version for every change**

Adding an optional response field usually does not require a new major API version.

**Breaking old clients unexpectedly**

Removing fields or changing response structures without a migration period can disrupt existing integrations.

**Duplicating all business logic**

Different API versions do not necessarily require completely separate application implementations.

**Maintaining deprecated versions indefinitely**

Supporting old versions has operational and maintenance costs. Define a reasonable retirement process.

**Changing behavior without updating documentation**

A versioned API still needs accurate documentation and explicit compatibility expectations.

**Ignoring mobile clients**

Mobile applications may continue using older API versions long after a web application has migrated.

**Using version numbers without clear semantics**

Document what each version represents and which changes require a new version.

**Assuming database migrations require API version changes**

Internal database evolution and external API compatibility are separate concerns.

# 🗁 Practical Exercises

**Exercise: Design an API versioning strategy**

Choose between URI, query parameter, header, and media type versioning for a new REST API. Explain the trade-offs.

**Exercise: Identify breaking changes**

Given an API response, identify which modifications are backward-compatible and which require a new major version.

**Exercise: Implement URI versioning**

Create `/api/v1/users` and `/api/v2/users` endpoints using Express.

**Exercise: Implement versioning in NestJS**

Enable URI versioning and create separate controller handlers for two API versions.

**Exercise: Create a migration guide**

Design a migration from a response containing `name` to one containing `firstName` and `lastName`.

**Exercise: Implement API deprecation**

Add deprecation and sunset information to an older API version and document its replacement.

**Exercise: Test API compatibility**

Create contract tests that verify existing response fields and types remain compatible.

**Exercise: Design a database migration**

Use an expand-and-contract strategy to rename a database field while keeping existing API clients operational.

# 🗁 Key Takeaways

* API versioning manages contract changes without unexpectedly breaking existing clients.
* API contracts describe endpoints, methods, schemas, status codes, and expected behavior.
* Breaking changes can require a new major API version.
* Non-breaking changes generally preserve existing client compatibility.
* URI path, query parameter, header, and media type versioning are common strategies.
* URI path versioning is a practical choice for many REST APIs.
* Semantic versioning distinguishes major, minor, and patch changes.
* Backward compatibility requires careful contract design and testing.
* Version-specific adapters can share internal business logic.
* Deprecation gives clients time to migrate.
* API versioning and database schema versioning are separate concerns.
* Caching must account for version-selection headers when representations vary.
* Clear documentation and migration plans are essential for long-term API maintenance.
