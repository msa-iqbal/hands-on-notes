# REST API Versioning

API versioning is the practice of managing changes to an API over time while maintaining compatibility for existing clients.

As an application evolves, its API requirements change. Developers may need to add new fields, modify response structures, introduce new behavior, or remove outdated functionality.

These changes can affect applications that already depend on the API.

For example, an existing endpoint might return:

```json
{
  "id": 1,
  "name": "Alice"
}
```

A newer version might introduce a different response structure:

```json
{
  "data": {
    "userId": 1,
    "fullName": "Alice"
  }
}
```

Although the newer response may be better designed, existing clients expecting `id` and `name` may stop working.

API versioning provides a controlled way to introduce changes without unexpectedly breaking existing integrations.

# 🗁 Why API Versioning Is Important

An API may be consumed by many different clients:

* Web applications.
* Mobile applications.
* Desktop applications.
* Third-party integrations.
* Internal microservices.
* External business partners.

These clients do not necessarily update at the same time.

Consider a mobile application that has been installed by thousands of users. Even if a new application release is available, many users may continue using the previous version.

If the backend suddenly changes its response format, older application versions may fail.

API versioning helps developers:

* Introduce breaking changes safely.
* Maintain compatibility with older clients.
* Support gradual client migrations.
* Improve API architecture over time.
* Deprecate outdated functionality systematically.
* Coordinate changes between API providers and consumers.

# 🗁 What Is an API Version?

An API version identifies a particular contract or generation of an API.

Common version identifiers include:

```text
v1
v2
v3
```

For example:

```http
GET /api/v1/users
```

And:

```http
GET /api/v2/users
```

Both endpoints may provide access to users, but they can expose different contracts.

An API version generally defines:

* Available endpoints.
* Request formats.
* Response structures.
* Supported operations.
* Validation rules.
* Error formats.
* Behavioral guarantees.

A version should represent a meaningful API contract, not every minor internal implementation change.

# 🗁 Backward-Compatible and Breaking Changes

Understanding compatibility is essential when deciding whether a new API version is necessary.

**Backward-compatible changes**

A change is generally backward-compatible when existing clients can continue working without modification.

Examples include:

* Adding a new optional request parameter.
* Adding a new response field when clients tolerate unknown fields.
* Introducing a new endpoint.
* Adding a new optional response capability.
* Improving internal implementation without changing external behavior.

For example, an API response changes from:

```json
{
  "id": 1,
  "name": "Alice"
}
```

To:

```json
{
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com"
}
```

Clients that ignore unknown response fields can continue working.

However, some clients use strict schemas or generated models that reject unexpected fields. Therefore, compatibility depends partly on the client contract and serialization behavior.

**Breaking changes**

A breaking change requires existing clients to modify their integration.

Examples include:

* Removing an existing field.
* Renaming a response property.
* Changing a field's data type.
* Changing an endpoint's meaning.
* Making an optional parameter required.
* Changing authentication requirements.
* Modifying an error response format.
* Removing an endpoint.
* Changing the meaning of an existing status code.

For example:

Previous response:

```json
{
  "id": 1,
  "name": "Alice"
}
```

New response:

```json
{
  "userId": 1,
  "fullName": "Alice"
}
```

Existing clients expecting `id` and `name` may fail.

A breaking change generally requires a new API version or another explicitly coordinated migration strategy.

# 🗁 API Versioning Strategies

There are several ways to communicate an API version.

Common strategies include:

* URI path versioning.
* Query parameter versioning.
* Custom request header versioning.
* Media type versioning.

Each strategy has different advantages and trade-offs.

# 🗁 URI Path Versioning

URI path versioning places the version directly in the endpoint URL.

Example:

```http
GET /api/v1/users
GET /api/v2/users
```

A resource can expose different versions:

```http
GET /api/v1/products/42
GET /api/v2/products/42
```

**Express implementation**

```javascript
import express from "express";

const app = express();

app.get("/api/v1/users", (req, res) => {
  res.json({
    version: "v1",
    data: [
      {
        id: 1,
        name: "Alice",
      },
    ],
  });
});

app.get("/api/v2/users", (req, res) => {
  res.json({
    version: "v2",
    data: [
      {
        userId: 1,
        fullName: "Alice",
      },
    ],
  });
});

app.listen(3000);
```

Requests:

```http
GET /api/v1/users
```

```http
GET /api/v2/users
```

**Advantages**

* Easy to understand.
* Easy to test in a browser or API client.
* Version is visible in logs and monitoring.
* Simple routing configuration.
* Straightforward documentation.
* Easy to support multiple versions simultaneously.

**Disadvantages**

* Different versions create different URLs for the same logical resource.
* Routing and documentation can become repetitive.
* Clients may need to change URLs when migrating.
* Version-specific routes can encourage duplicated controller logic if architecture is not designed carefully.

URI path versioning is widely used because of its simplicity and visibility.

# 🗁 Query Parameter Versioning

Query parameter versioning places the version in the query string.

Example:

```http
GET /api/users?version=1
GET /api/users?version=2
```

Another convention is:

```http
GET /api/users?api-version=2026-01-01
```

**Express implementation**

```javascript
app.get("/api/users", (req, res) => {
  const version = req.query.version ?? "1";

  if (version === "1") {
    return res.json({
      data: [
        {
          id: 1,
          name: "Alice",
        },
      ],
    });
  }

  if (version === "2") {
    return res.json({
      data: [
        {
          userId: 1,
          fullName: "Alice",
        },
      ],
    });
  }

  return res.status(400).json({
    message: "Unsupported API version",
  });
});
```

**Advantages**

* Keeps the resource path unchanged.
* Easy to introduce in an existing API.
* Version can be supplied through ordinary query parameters.

**Disadvantages**

* The same URL path can represent different contracts.
* Caching systems must account for the version query parameter.
* Version information may be overlooked when constructing requests.
* It can make endpoint documentation less straightforward.

When using this approach, ensure that caches distinguish responses for different version values.

# 🗁 Custom Header Versioning

Header versioning communicates the requested API version through an HTTP request header.

Example:

```http
GET /api/users HTTP/1.1
Host: api.example.com
X-API-Version: 2
```

The resource URL remains unchanged.

**Express implementation**

```javascript
app.get("/api/users", (req, res) => {
  const version =
    req.get("X-API-Version") ?? "1";

  if (version === "1") {
    return res.json({
      data: [
        {
          id: 1,
          name: "Alice",
        },
      ],
    });
  }

  if (version === "2") {
    return res.json({
      data: [
        {
          userId: 1,
          fullName: "Alice",
        },
      ],
    });
  }

  return res.status(400).json({
    message: "Unsupported API version",
  });
});
```

A custom version header is an application-specific convention. The API must document the header name, supported values, and default behavior.

**Advantages**

* Keeps resource URLs clean.
* Separates resource identity from representation selection.
* Allows version information to be handled through middleware.
* Can work well for APIs with centralized version negotiation.

**Disadvantages**

* The version is not visible in the URL.
* Clients must remember to send the header.
* Browser-based testing may require additional configuration.
* Caches must vary responses based on the version header.

If a response depends on `X-API-Version`, an HTTP cache may need:

```http
Vary: X-API-Version
```

This tells compliant caches that the selected representation can differ based on that request header.

# 🗁 Media Type Versioning

Media type versioning uses the HTTP `Accept` header to request a particular representation.

Example:

```http
GET /api/users HTTP/1.1
Host: api.example.com
Accept: application/vnd.example.v2+json
```

The media type identifies the requested representation.

A server may respond with:

```http
Content-Type: application/vnd.example.v2+json
```

**Express implementation**

```javascript
app.get("/api/users", (req, res) => {
  const accept = req.get("Accept") ?? "";

  if (accept.includes("application/vnd.example.v2+json")) {
    return res
      .type("application/vnd.example.v2+json")
      .json({
        data: [
          {
            userId: 1,
            fullName: "Alice",
          },
        ],
      });
  }

  if (
    accept.includes("application/json") ||
    accept.includes("*/*")
  ) {
    return res.json({
      data: [
        {
          id: 1,
          name: "Alice",
        },
      ],
    });
  }

  return res.status(406).json({
    message: "Unsupported media type",
  });
});
```

This is a simplified example. Production content negotiation should parse media types and quality values correctly instead of relying on substring matching.

**Advantages**

* Uses standard HTTP content negotiation.
* Separates resource identity from representation format.
* Can support different representations of the same resource.
* Works with established HTTP media type conventions.

**Disadvantages**

* More complex to implement and document.
* Version information is less visible.
* Clients must construct the correct `Accept` header.
* Caching must account for the selected representation.

# 🗁 Comparing Versioning Strategies

| Strategy | Version location | Main advantage | Main consideration |
| --- | --- | --- | --- |
| URI path | `/api/v1/users` | Simple and visible | Versioned URLs |
| Query parameter | `?version=1` | Easy to introduce | Cache configuration |
| Custom header | `X-API-Version` | Clean resource URL | Header management |
| Media type | `Accept` | HTTP content negotiation | More complex negotiation |

There is no universally correct strategy.

For many conventional REST APIs, URI path versioning is a practical choice because it is explicit, easy to test, and straightforward to document.

The most important requirement is consistency across the API.

# 🗁 Semantic Versioning vs API Versioning

Software libraries often use semantic versioning:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
2.4.1
```

The components generally represent:

* `MAJOR`: incompatible public API changes.
* `MINOR`: backward-compatible functionality.
* `PATCH`: backward-compatible fixes.

HTTP API versioning often uses simpler identifiers:

```text
v1
v2
v3
```

These identifiers usually represent major API contract generations.

An API does not necessarily need to expose every internal release as a new public version.

For example, the following internal releases might all belong to the same public API version:

```text
v1.0
v1.1
v1.2
v1.3
```

The API provider can introduce backward-compatible improvements without creating a new public major version.

Do not confuse an application's internal release number with its externally supported API version.

# 🗁 Versioning in Express with Router Separation

For larger Express applications, separate version-specific routes into different routers.

Project structure:

```text
src/
├── app.js
└── routes/
    ├── v1/
    │   └── users.routes.js
    └── v2/
        └── users.routes.js
```

Version 1 router:

```javascript
// routes/v1/users.routes.js

import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    data: [
      {
        id: 1,
        name: "Alice",
      },
    ],
  });
});

export default router;
```

Version 2 router:

```javascript
// routes/v2/users.routes.js

import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    data: [
      {
        userId: 1,
        fullName: "Alice",
      },
    ],
  });
});

export default router;
```

Register both routers:

```javascript
// app.js

import express from "express";

import usersV1 from "./routes/v1/users.routes.js";
import usersV2 from "./routes/v2/users.routes.js";

const app = express();

app.use("/api/v1/users", usersV1);
app.use("/api/v2/users", usersV2);

app.listen(3000);
```

This structure separates version-specific HTTP behavior.

Shared business logic should generally remain in shared services rather than being duplicated between versions.

# 🗁 Versioning in NestJS

NestJS supports URI, header, media type, and custom versioning strategies.

**URI versioning**

Configure versioning in the application bootstrap:

```typescript
import {
  VersioningType,
} from "@nestjs/common";

const app = await NestFactory.create(AppModule);

app.enableVersioning({
  type: VersioningType.URI,
});

await app.listen(3000);
```

A versioned controller:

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
    return {
      data: [
        {
          id: 1,
          name: "Alice",
        },
      ],
    };
  }

  @Version("2")
  @Get()
  findAllV2() {
    return {
      data: [
        {
          userId: 1,
          fullName: "Alice",
        },
      ],
    };
  }
}
```

Requests:

```http
GET /v1/users
```

```http
GET /v2/users
```

**Header versioning**

```typescript
app.enableVersioning({
  type: VersioningType.HEADER,
  header: "X-API-Version",
});
```

The client sends:

```http
GET /users
X-API-Version: 2
```

**Media type versioning**

```typescript
app.enableVersioning({
  type: VersioningType.MEDIA_TYPE,
  key: "v=",
});
```

The client can send:

```http
Accept: application/json;v=2
```

NestJS also supports custom versioning configurations.

When using versioning, ensure that the version is consistently applied to the intended controllers and routes. Unversioned routes and default-version behavior should be configured deliberately.

# 🗁 Shared Business Logic Across Versions

Different API versions may expose different request and response formats while using the same underlying business logic.

For example:

Version 1 response:

```json
{
  "id": 1,
  "name": "Alice"
}
```

Version 2 response:

```json
{
  "userId": 1,
  "fullName": "Alice"
}
```

Both versions can use the same user service:

```typescript
class UsersService {
  findAll() {
    return [
      {
        id: 1,
        name: "Alice",
      },
    ];
  }
}
```

Each controller can adapt the service result to its own public contract.

```typescript
@Get()
@Version("1")
findAllV1() {
  return this.usersService.findAll();
}

@Get()
@Version("2")
findAllV2() {
  return this.usersService.findAll().map((user) => ({
    userId: user.id,
    fullName: user.name,
  }));
}
```

This separates internal domain models from public API representations.

For larger applications, dedicated response mappers or serializers can make this separation easier to maintain.

# 🗁 API Deprecation

Deprecation is the process of announcing that an API version or feature is scheduled to become obsolete.

Deprecation does not necessarily mean immediate removal.

A typical lifecycle is:

* Introduce a new API version.
* Announce that the old version is deprecated.
* Provide migration documentation.
* Monitor usage of the old version.
* Notify affected consumers.
* Set a planned retirement date.
* Remove the old version after the announced transition period.

For example, an API provider may announce that `v1` will be retired after six months while `v2` becomes the recommended version.

Deprecation should be communicated clearly and early enough for clients to migrate.

# 🗁 Deprecation and Sunset Headers

HTTP provides standardized headers that can communicate deprecation and retirement information.

**Deprecation header**

The `Deprecation` header indicates that a resource or API is deprecated.

Example:

```http
Deprecation: @1798761600
```

The value can communicate the date when deprecation took effect, using the HTTP date-time syntax defined for this header.

**Sunset header**

The `Sunset` header communicates when a resource is expected to become unavailable.

Example:

```http
Sunset: Sun, 31 Jan 2027 23:59:59 GMT
```

These headers can help API consumers discover lifecycle information.

They do not replace proper migration documentation or direct communication with affected clients.

A response can also include a link to migration instructions:

```http
Link: <https://api.example.com/docs/migration/v1-to-v2>; rel="deprecation"
```

Use real, maintained documentation URLs when implementing this pattern.

# 🗁 API Version Migration

A migration is the process of moving a client from an older API version to a newer one.

Consider the following response change.

Version 1:

```json
{
  "id": 42,
  "firstName": "Alice",
  "lastName": "Smith"
}
```

Version 2:

```json
{
  "userId": 42,
  "fullName": "Alice Smith"
}
```

The client migration may involve:

* Updating the endpoint URL or version header.
* Updating response interfaces and DTOs.
* Changing property references.
* Updating validation logic.
* Updating tests.
* Reviewing error handling.
* Verifying authentication and authorization behavior.
* Testing all workflows that depend on the endpoint.

A migration should be treated as an integration change, not merely a URL replacement.

# 🗁 API Versioning and Documentation

Every supported version should have clear documentation.

For example:

```text
API Documentation
├── Version 1
│   ├── Authentication
│   ├── Endpoints
│   ├── Request formats
│   ├── Response formats
│   └── Error responses
│
├── Version 2
│   ├── Authentication
│   ├── Endpoints
│   ├── Request formats
│   ├── Response formats
│   └── Error responses
│
└── Migration Guides
    └── Version 1 to Version 2
```

Documentation should identify:

* Supported versions.
* Default version behavior, if applicable.
* Version selection mechanism.
* Differences between versions.
* Deprecated endpoints and fields.
* Migration instructions.
* Planned retirement dates.
* Compatibility guarantees.

OpenAPI specifications can be maintained separately for each major API version or organized according to the API documentation strategy.

# 🗁 API Versioning and Caching

Versioning can affect HTTP caching behavior.

With URI path versioning:

```http
GET /api/v1/products
```

And:

```http
GET /api/v2/products
```

The different URLs naturally provide distinct cache keys for ordinary HTTP caching.

With header versioning, the URL remains the same:

```http
GET /api/products
X-API-Version: 1
```

```http
GET /api/products
X-API-Version: 2
```

If the response changes according to the version header, the server should communicate that variation:

```http
Vary: X-API-Version
```

With media type versioning, the response may need:

```http
Vary: Accept
```

Correct cache variation prevents one API representation from being incorrectly served to a client requesting another version.

# 🗁 Common API Versioning Mistakes

* Introducing breaking changes without a migration strategy.
* Creating a new version for every small internal change.
* Maintaining multiple versions without monitoring usage.
* Duplicating all business logic between versions.
* Failing to document differences between versions.
* Removing deprecated endpoints without adequate notice.
* Using inconsistent versioning strategies across services.
* Forgetting cache variation when versions are selected through headers.
* Treating internal software release numbers as public API versions.
* Supporting old versions indefinitely without a maintenance policy.
* Changing response fields in ways that unexpectedly break strict clients.

# 🗁 Best Practices

* Define a clear API versioning strategy early.
* Prefer backward-compatible changes whenever possible.
* Introduce new versions for meaningful breaking changes.
* Keep version selection consistent across endpoints.
* Separate public API contracts from internal domain models.
* Share business logic between versions where appropriate.
* Maintain documentation for every supported version.
* Communicate deprecation and retirement dates.
* Monitor usage before removing old versions.
* Provide practical migration guides.
* Configure caching correctly for header- or media-type-based versioning.
* Test old and new versions independently.
* Establish a clear support and maintenance policy.

# 🗁 Practice Exercises

**Exercise: Create two API versions**

Create:

```http
GET /api/v1/users
GET /api/v2/users
```

Return different response structures from each version.

**Exercise: Express router separation**

Create separate routers for `v1` and `v2`.

Share a common service between both routers.

**Exercise: NestJS URI versioning**

Configure URI versioning and implement two versions of the same controller endpoint.

**Exercise: Header versioning**

Implement an endpoint that selects its response based on `X-API-Version`.

Return an appropriate client error for unsupported versions.

**Exercise: Backward compatibility**

Given an existing response, identify which proposed changes are backward-compatible and which are breaking:

* Add an optional field.
* Remove an existing field.
* Rename a property.
* Add a new endpoint.
* Change a field from a string to a number.
* Add an optional query parameter.

Explain your reasoning.

**Exercise: Deprecation strategy**

Create a migration plan for retiring `v1` after introducing `v2`.

Include announcement, migration documentation, monitoring, notification, and retirement stages.

**Exercise: Cache variation**

Implement header versioning and configure the response with the appropriate `Vary` header.

Verify that a cache can distinguish the two representations.

**Exercise: Version migration**

Migrate a sample frontend client from `v1` to `v2`.

Update its API types, response handling, and automated tests.

# 🗁 Key Takeaways

* API versioning manages changes to public API contracts over time.
* It helps maintain compatibility with existing clients.
* Backward-compatible changes generally do not require a new major API version.
* Breaking changes usually require a new version or an explicitly coordinated migration.
* Common strategies include URI path, query parameter, custom header, and media type versioning.
* URI path versioning is simple, visible, and widely used.
* Header and media type versioning require appropriate cache variation.
* Different API versions can share the same business logic while exposing different representations.
* Deprecation should include communication, migration guidance, and a planned retirement process.
* Good API versioning balances compatibility, maintainability, documentation, and long-term support.
