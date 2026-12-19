# API Versioning

API versioning is the practice of managing changes to an API over time while maintaining a predictable experience for its consumers.

As software systems evolve, APIs need to support new features, improved data structures, security changes, and modifications to existing behavior.

However, changing an API can break applications that depend on its existing contract.

API versioning provides a structured way to introduce changes while controlling their impact on existing consumers.

For example:

```http
/api/v1/products
/api/v2/products
```

Both versions may expose product information, but they can have different request formats, response structures, or behaviors.

# 🗁 What Is API Versioning?

API versioning identifies different iterations of an API contract.

A version represents a particular interface that consumers can rely on.

For example, an API might initially return:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

A later version may introduce a different structure:

```json
{
  "id": 101,
  "productName": "Mechanical Keyboard",
  "pricing": {
    "amount": 85.50,
    "currency": "USD"
  }
}
```

Changing `name` to `productName` and replacing `price` with a nested `pricing` object may break existing consumers.

Versioning allows the provider to introduce the new contract without immediately removing the previous one.

# 🗁 Why API Versioning Is Important

API versioning helps manage the evolution of software interfaces.

Important benefits include:

**Backward compatibility**

Existing consumers can continue using a supported version while newer consumers adopt an updated version.

**Controlled changes**

Breaking changes can be introduced through a new contract rather than silently modifying an existing one.

**Independent development**

Different consumers can migrate according to their own development schedules.

**Predictable integrations**

Consumers know which API contract they are using.

**Safer deployments**

New versions can be tested and released without immediately affecting every integration.

**Long-term maintainability**

A defined versioning strategy makes API evolution easier to manage.

# 🗁 API Evolution and Compatibility

API changes can affect consumers differently.

Understanding compatibility helps determine whether a new version is necessary.

**Backward-compatible changes**

A change is backward-compatible when existing consumers can continue operating without modification under the documented contract.

Examples include:

* Adding a new endpoint.
* Adding an optional request parameter.
* Adding an optional response field.
* Supporting an additional response format.
* Introducing a new independent resource.

However, even apparently additive changes can affect strict clients, generated SDKs, and consumers that reject unknown fields.

**Breaking changes**

A breaking change can cause existing consumers to fail or behave differently.

Examples include:

* Removing an endpoint.
* Renaming an existing field.
* Changing a field's data type.
* Removing a supported HTTP method.
* Making an optional field required.
* Changing authentication requirements.
* Changing the meaning of an existing field.
* Modifying existing business behavior incompatibly.

# 🗁 Semantic Versioning and API Versions

Semantic Versioning is a version-numbering convention commonly expressed as:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
2.4.1
```

The components represent:

* `MAJOR`: Incompatible changes.
* `MINOR`: Backward-compatible functionality.
* `PATCH`: Backward-compatible fixes.

Semantic Versioning is useful for SDKs, API packages, and software releases.

Public HTTP APIs do not necessarily expose all three components in their endpoint paths.

For example, a public API may use:

```http
/api/v1/products
```

while internally releasing compatible improvements without changing the major API version.

The versioning convention should be documented clearly so consumers understand what constitutes a breaking change.

# 🗁 API Versioning Strategies

Several strategies are commonly used to identify API versions.

The most widely used approaches are:

* URI path versioning.
* Query parameter versioning.
* Header versioning.
* Media type versioning.
* Hostname versioning.

Each strategy has different implications for routing, caching, documentation, and consumer integration.

# 🗁 URI Path Versioning

URI path versioning includes the version directly in the API endpoint path.

Example:

```http
GET /api/v1/products
GET /api/v2/products
```

The version is part of the resource's public URL structure.

Example requests:

```http
GET /api/v1/users/25
```

```http
GET /api/v2/users/25
```

**Advantages**

* Easy to understand.
* Visible in URLs.
* Simple to test manually.
* Straightforward routing.
* Easy to document.
* Different versions can be cached independently.

**Disadvantages**

* Duplicates version information across endpoint paths.
* May create multiple public URLs for the same conceptual resource.
* Requires version-aware routing.
* Can encourage maintaining separate endpoint implementations.

**Example Express.js implementation**

```javascript
import express from "express";

const app = express();

app.get("/api/v1/products", (req, res) => {
  res.json({
    version: "v1",
    products: [
      {
        id: 101,
        name: "Mechanical Keyboard"
      }
    ]
  });
});

app.get("/api/v2/products", (req, res) => {
  res.json({
    version: "v2",
    data: [
      {
        id: 101,
        productName: "Mechanical Keyboard"
      }
    ]
  });
});

app.listen(3000);
```

URI path versioning is a practical choice for many public and internal HTTP APIs.

# 🗁 Query Parameter Versioning

Query parameter versioning specifies the API version through a URL query parameter.

Example:

```http
GET /api/products?version=1
GET /api/products?version=2
```

Another convention is:

```http
GET /api/products?api-version=2026-01-01
```

**Advantages**

* Version is explicitly selectable.
* The resource path remains unchanged.
* Can fit existing API gateway conventions.
* Easy to test using ordinary HTTP clients.

**Disadvantages**

* Versioning becomes part of query processing.
* Cache configurations must account for the version parameter.
* Consumers may accidentally omit the version.
* Version-specific routing can become complicated.

**Example Express.js implementation**

```javascript
import express from "express";

const app = express();

app.get("/api/products", (req, res) => {
  const version = req.query.version;

  if (version === "1") {
    return res.json({
      products: [
        {
          id: 101,
          name: "Mechanical Keyboard"
        }
      ]
    });
  }

  if (version === "2") {
    return res.json({
      data: [
        {
          id: 101,
          productName: "Mechanical Keyboard"
        }
      ]
    });
  }

  return res.status(400).json({
    error: "A supported API version is required."
  });
});

app.listen(3000);
```

# 🗁 Header Versioning

Header versioning communicates the requested API version through an HTTP request header.

Example:

```http
GET /api/products HTTP/1.1
Host: api.example.com
API-Version: 2
```

The resource path remains unchanged, while the server uses the header to select the appropriate contract.

**Advantages**

* Keeps URLs independent of version information.
* Separates API version selection from resource identification.
* Supports centralized version selection.
* Can integrate with gateway-based routing.

**Disadvantages**

* The version is less visible when inspecting a URL.
* Consumers must configure custom headers.
* Caching infrastructure must vary responses by the version header.
* Manual testing can be less intuitive.

**Example Express.js implementation**

```javascript
import express from "express";

const app = express();

app.get("/api/products", (req, res) => {
  const version = req.header("API-Version");

  if (version === "1") {
    return res.json({
      products: [
        {
          id: 101,
          name: "Mechanical Keyboard"
        }
      ]
    });
  }

  if (version === "2") {
    return res.json({
      data: [
        {
          id: 101,
          productName: "Mechanical Keyboard"
        }
      ]
    });
  }

  return res.status(400).json({
    error: "Unsupported or missing API version."
  });
});

app.listen(3000);
```

# 🗁 Media Type Versioning

Media type versioning uses HTTP content negotiation to identify the requested API representation.

The client specifies an acceptable media type through the `Accept` header.

Example:

```http
GET /api/products/101 HTTP/1.1
Host: api.example.com
Accept: application/vnd.example.product-v1+json
```

Another version might use:

```http
GET /api/products/101 HTTP/1.1
Host: api.example.com
Accept: application/vnd.example.product-v2+json
```

The media types are vendor-specific representations.

**Advantages**

* Uses HTTP content negotiation.
* Keeps resource URLs stable.
* Makes representation versions explicit.
* Can support different representations of the same resource.

**Disadvantages**

* More complex for consumers.
* Requires custom media type handling.
* Documentation can become more complicated.
* Caching must account for representation selection.

**Example Express.js implementation**

```javascript
import express from "express";

const app = express();

app.get("/api/products/:id", (req, res) => {
  const accept = req.headers.accept ?? "";

  if (accept.includes("application/vnd.example.product-v1+json")) {
    return res.json({
      id: Number(req.params.id),
      name: "Mechanical Keyboard"
    });
  }

  if (accept.includes("application/vnd.example.product-v2+json")) {
    return res.json({
      id: Number(req.params.id),
      productName: "Mechanical Keyboard"
    });
  }

  return res.status(406).json({
    error: "Unsupported representation."
  });
});

app.listen(3000);
```

This is a simplified demonstration. Production implementations should parse media types and quality values correctly rather than relying on substring matching.

# 🗁 Hostname Versioning

Hostname versioning identifies versions through different hostnames.

Example:

```text
https://v1.api.example.com/products
https://v2.api.example.com/products
```

Each hostname can route requests to a different API version.

**Advantages**

* Separates versions at the infrastructure level.
* Supports independent routing and deployments.
* Allows different configurations for each version.
* Can simplify isolation between major API generations.

**Disadvantages**

* Requires additional DNS and infrastructure configuration.
* Creates multiple hostnames to manage.
* Can complicate certificate and domain management.
* May increase operational overhead.

Hostname versioning is useful when API versions require substantial infrastructure or deployment separation.

# 🗁 Comparison of Versioning Strategies

| Strategy | Version Location | Main Advantage | Main Trade-off |
|---|---|---|---|
| URI path | URL path | Simple and visible | Versioned URLs |
| Query parameter | URL query | Flexible selection | Cache and parameter handling |
| Header | HTTP header | Stable resource URLs | Less visible to consumers |
| Media type | Accept header | Representation negotiation | More complex content negotiation |
| Hostname | Domain name | Infrastructure isolation | Additional infrastructure |

No strategy is universally correct.

Choose one based on API consumers, infrastructure, caching requirements, tooling, and operational complexity.

# 🗁 Choosing a Versioning Strategy

Before choosing a strategy, evaluate:

**Consumer environment**

Consider whether consumers are browser applications, mobile clients, backend services, or external integrations.

**Infrastructure**

Check whether API gateways, proxies, load balancers, and routing systems support the chosen approach.

**Caching**

Ensure that caches distinguish responses belonging to different versions.

For example, when using header-based versioning, the response may require an appropriate `Vary` header:

```http
Vary: API-Version
```

For media type versioning:

```http
Vary: Accept
```

**Documentation**

The version-selection mechanism should be easy for consumers to understand.

**Operational complexity**

Avoid introducing multiple versioning mechanisms without a clear need.

**Long-term maintenance**

Consider how many versions the organization can realistically support.

# 🗁 Backward Compatibility

Backward compatibility allows existing consumers to continue using an API after changes are introduced.

It is usually preferable to evolve an existing version through compatible changes rather than create a new version for every modification.

Common compatibility practices include:

* Adding optional fields.
* Adding new endpoints.
* Preserving existing field names.
* Preserving existing data types.
* Maintaining existing operation semantics.
* Avoiding changes to authentication behavior without a migration plan.
* Documenting new behavior clearly.

For example, adding an optional field is generally less disruptive than renaming an existing field.

Original response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard"
}
```

Compatible extension:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "available": true
}
```

However, consumers that validate responses against strict schemas may still need updates.

Compatibility should be evaluated from the perspective of actual consumers, not only the provider's implementation.

# 🗁 Breaking Changes

A breaking change alters an API contract in a way that can disrupt existing consumers.

Examples include:

**Removing fields**

Before:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

After:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard"
}
```

Consumers that depend on `price` may fail.

**Changing data types**

Before:

```json
{
  "id": 101
}
```

After:

```json
{
  "id": "101"
}
```

A client expecting an integer may encounter a type error.

**Renaming fields**

Before:

```json
{
  "name": "Mechanical Keyboard"
}
```

After:

```json
{
  "productName": "Mechanical Keyboard"
}
```

**Changing operation behavior**

An endpoint that previously returns a complete resource might begin returning only a summary.

**Changing authorization requirements**

An operation that previously allowed a certain role may begin requiring a different permission.

Such changes should be treated as contract changes and managed deliberately.

# 🗁 Versioning Request and Response Schemas

Different API versions may require different request and response schemas.

Consider a product representation.

Version 1:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

Version 2:

```json
{
  "id": 101,
  "product": {
    "name": "Mechanical Keyboard"
  },
  "pricing": {
    "amount": 85.50,
    "currency": "USD"
  }
}
```

The internal domain model does not necessarily need to change.

A provider can use version-specific representation layers to translate between a shared internal model and different external contracts.

```mermaid
flowchart TD
    C1["Version 1 Consumer"] --> R["API Router"]
    C2["Version 2 Consumer"] --> R

    R --> V1["Version 1 Handler"]
    R --> V2["Version 2 Handler"]

    V1 --> M["Shared Domain Model"]
    V2 --> M

    M --> S["Business Services"]
    S --> D[("Database")]
```

This approach reduces unnecessary duplication while preserving distinct API contracts.

# 🗁 API Version Routing

Version routing determines which implementation handles a request.

For URI versioning:

```text
/api/v1/products → Version 1 handler
/api/v2/products → Version 2 handler
```

For header versioning:

```text
API-Version: 1 → Version 1 handler
API-Version: 2 → Version 2 handler
```

A centralized routing layer can handle:

* Version detection.
* Supported-version validation.
* Version-specific middleware.
* Handler selection.
* Deprecated-version restrictions.
* Version-specific response serialization.

Version selection should occur consistently before the request reaches version-specific business behavior.

# 🗁 Shared Business Logic Across Versions

Different API versions often perform the same business operations but expose different contracts.

Duplicating all business logic for each version can create maintenance problems.

A better architecture separates:

* API routing.
* Version-specific request handling.
* Request and response mapping.
* Shared business services.
* Domain models.
* Data access.

Example:

```javascript
class ProductService {
  async findById(id) {
    return {
      id,
      name: "Mechanical Keyboard",
      price: 85.50,
      currency: "USD"
    };
  }
}

function toProductV1(product) {
  return {
    id: product.id,
    name: product.name,
    price: product.price
  };
}

function toProductV2(product) {
  return {
    id: product.id,
    product: {
      name: product.name
    },
    pricing: {
      amount: product.price,
      currency: product.currency
    }
  };
}
```

Both versions use the same domain service while presenting different response contracts.

This architecture is useful when versions differ primarily in their external representations.

However, substantially different business semantics may require separate application-level behavior.

# 🗁 API Deprecation

Deprecation is the formal process of announcing that an API version or operation is no longer recommended for new use and may be removed in the future.

Deprecation does not necessarily mean immediate removal.

A typical lifecycle includes:

1. Announce the deprecation.
2. Publish the replacement version.
3. Explain migration requirements.
4. Notify affected consumers.
5. Monitor remaining usage.
6. Establish a retirement date.
7. Remove the deprecated version according to policy.

Example response headers:

```http
Deprecation: @1798761600
Sunset: Tue, 30 Jun 2027 23:59:59 GMT
Link: <https://developer.example.com/migrations/v1-to-v2>; rel="deprecation"
```

The `Deprecation` and `Sunset` headers have different purposes:

* `Deprecation` communicates that the resource is deprecated.
* `Sunset` communicates when it is expected to become unavailable.

The date in the `Deprecation` header is represented as an HTTP date value in this example format.

Deprecation information should also be communicated through documentation and developer notifications.

# 🗁 API Sunset Policy

A sunset policy defines how and when an API version is retired.

A clear policy should specify:

* Supported versions.
* Deprecation announcement period.
* Minimum migration time.
* Planned retirement date.
* Consumer notification channels.
* Migration documentation.
* Exceptional support arrangements.

Example policy:

| Stage | Description |
|---|---|
| Active | Version receives normal support |
| Deprecated | Consumers are encouraged to migrate |
| Sunset announced | Retirement date is published |
| Retired | Version is no longer available |

The actual support period depends on the API's audience and business requirements.

Public APIs may require longer migration periods than internal APIs.

# 🗁 API Version Migration

Migration is the process of moving consumers from an older API version to a newer one.

A structured migration process reduces integration failures.

**Step 1: Identify the current version**

Determine which API version the application currently uses.

**Step 2: Review the new contract**

Understand the new request formats, response structures, authentication rules, and behavior.

**Step 3: Identify breaking changes**

Compare the old and new specifications.

**Step 4: Update the consumer**

Modify endpoint URLs, headers, schemas, and application logic as required.

**Step 5: Test the integration**

Run unit, integration, and contract tests against the new version.

**Step 6: Deploy gradually**

Use staging environments, canary deployments, or controlled releases where appropriate.

**Step 7: Monitor production**

Observe error rates, request volume, and unexpected behavior.

**Step 8: Retire the old version**

Stop using the previous version after migration is complete and the retirement policy permits it.

```mermaid
flowchart TD
    A["Existing Consumer Uses v1"] --> B["Review v2 Contract"]
    B --> C["Identify Breaking Changes"]
    C --> D["Update Consumer"]
    D --> E["Test Against v2"]
    E --> F{"Tests Successful?"}
    F -->|"No"| D
    F -->|"Yes"| G["Deploy v2 Integration"]
    G --> H["Monitor Production"]
    H --> I["Stop Using v1"]
```

# 🗁 Supporting Multiple API Versions

Supporting multiple API versions is often necessary during migration periods.

For example:

```text
API v1 → Legacy mobile application
API v2 → Current web application
API v3 → New integrations
```

Each version may have different consumers and migration requirements.

However, every additional version introduces operational and maintenance costs.

These include:

* More routing configurations.
* More documentation.
* More test coverage.
* More schema definitions.
* More security maintenance.
* More monitoring requirements.
* More complex deployments.

An organization should establish a clear policy for the maximum number of simultaneously supported versions.

# 🗁 Versioning with API Gateways

API gateways can manage version routing centrally.

A gateway can:

* Inspect the request path.
* Read version headers.
* Route requests to version-specific services.
* Apply authentication policies.
* Enforce rate limits.
* Collect version-specific metrics.
* Support gradual migration.

Example:

```mermaid
flowchart TD
    C["API Consumer"] --> G["API Gateway"]
    G --> V{"Requested Version"}
    V -->|"v1"| A["Legacy API Service"]
    V -->|"v2"| B["Current API Service"]
    V -->|"v3"| D["New API Service"]

    A --> DB[("Shared or Versioned Data Layer")]
    B --> DB
    D --> DB
```

The gateway should not become the only place where API contract compatibility is enforced.

The underlying services and automated tests should also maintain version correctness.

# 🗁 Database Changes and API Versioning

API versioning and database schema versioning are related but separate concerns.

An API version describes the external interface.

A database migration changes the internal data model.

For example:

```text
API v1 → Legacy response representation
API v2 → New response representation

Database schema → Shared internal model
```

A database schema change does not automatically require a new API version.

Similarly, introducing a new API version does not always require a database migration.

A well-designed architecture separates external contracts from internal persistence structures.

# 🗁 API Versioning and Mobile Applications

Mobile applications introduce special versioning challenges.

Unlike web applications, mobile clients may remain installed for long periods without being updated.

Different users may run different application versions simultaneously.

For example:

```text
Mobile App 1.0 → API v1
Mobile App 2.0 → API v1
Mobile App 3.0 → API v2
```

API providers should consider:

* Long-lived client versions.
* Forced-update requirements.
* Minimum supported application versions.
* Backward-compatible response changes.
* Authentication changes.
* Deprecation notification mechanisms.

Mobile applications often require longer API support periods than applications that can be updated centrally.

# 🗁 Versioning and API Documentation

Each supported API version should have clear documentation.

Documentation should explain:

* Version identifier.
* Base URL or version-selection mechanism.
* Supported operations.
* Request and response schemas.
* Authentication requirements.
* Known differences from previous versions.
* Deprecated operations.
* Migration instructions.
* Retirement schedule.

Example documentation structure:

```text
API Documentation
├── Version 1
│   ├── Overview
│   ├── Endpoints
│   ├── Schemas
│   └── Deprecation Notice
│
├── Version 2
│   ├── Overview
│   ├── Endpoints
│   ├── Schemas
│   └── Migration Guide
│
└── Version 3
    ├── Overview
    ├── Endpoints
    └── Schemas
```

Consumers should be able to identify the version they are using and understand its support status.

# 🗁 Versioning and Automated Testing

Automated tests help prevent accidental breaking changes.

Important testing approaches include:

**Contract testing**

Verifies that requests and responses match the published API contract.

**Compatibility testing**

Checks whether existing consumers continue to work with the API.

**Regression testing**

Ensures that changes do not break previously supported behavior.

**Version-specific testing**

Validates each supported API version independently.

**Migration testing**

Verifies that consumers can transition successfully to the new version.

A versioned API should have automated tests covering every supported contract.

# 🗁 Common API Versioning Mistakes

| Mistake | Consequence |
|---|---|
| Creating a new version for every small change | Unnecessary maintenance overhead |
| Making breaking changes without announcing them | Consumer failures |
| Supporting old versions indefinitely | Increasing technical debt |
| Removing versions without migration guidance | Integration disruption |
| Inconsistent version selection | Unpredictable routing |
| Sharing version-specific schemas incorrectly | Contract violations |
| Duplicating all business logic | Maintenance complexity |
| Ignoring cache variation | Incorrect cached responses |
| Poor deprecation communication | Consumers remain on outdated versions |
| No version-specific tests | Undetected regressions |
| Confusing API and database versions | Unnecessary coupling |

# 🗁 API Versioning Best Practices

Follow these principles:

* Establish a documented versioning policy.
* Choose a versioning strategy that fits the API's consumers.
* Avoid unnecessary breaking changes.
* Prefer backward-compatible improvements when practical.
* Introduce a new major version when the contract genuinely requires it.
* Keep version-specific request and response schemas explicit.
* Reuse shared business logic when behavior is consistent.
* Maintain automated contract and compatibility tests.
* Document changes between versions.
* Communicate deprecation well in advance.
* Provide migration guides and examples.
* Define clear retirement policies.
* Monitor usage of deprecated versions.
* Consider mobile and third-party consumer update cycles.
* Avoid maintaining more versions than the organization can support.

# 🗁 Practical Exercises

**Exercise: Choose a Versioning Strategy**

A company is developing a public REST API for external developers.

Evaluate URI path, query parameter, header, and media type versioning.

Choose one approach and explain the trade-offs.

**Exercise: Identify Breaking Changes**

Consider the following original response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

Evaluate these changes:

1. Adding an optional `available` field.
2. Renaming `name` to `productName`.
3. Changing `price` from a number to a string.
4. Adding a new product search endpoint.
5. Removing the `price` field.

Classify each change based on its compatibility impact.

**Exercise: Implement URI Versioning**

Create two Express.js routes:

```http
GET /api/v1/users/25
GET /api/v2/users/25
```

Return different response structures while sharing the same underlying service.

**Exercise: Design a Deprecation Policy**

Create a retirement plan for an API version that has 500 active consumers.

Include:

* Announcement schedule.
* Migration documentation.
* Consumer notification.
* Sunset date.
* Monitoring strategy.

**Exercise: Build a Migration Plan**

Migrate a frontend application from API v1 to API v2.

Identify:

* Contract differences.
* Required code changes.
* Test cases.
* Deployment strategy.
* Rollback strategy.

# 🗁 API Versioning Review Checklist

**Versioning strategy**

* [ ] A versioning strategy has been selected.
* [ ] Version identifiers are consistent.
* [ ] Version selection is documented.
* [ ] Routing behavior is predictable.

**Compatibility**

* [ ] Breaking changes are identified.
* [ ] Compatible changes are evaluated carefully.
* [ ] Existing consumers are considered.
* [ ] Version-specific contracts are maintained.

**Migration and deprecation**

* [ ] Migration documentation is available.
* [ ] Consumers receive deprecation notifications.
* [ ] Retirement dates are communicated.
* [ ] Deprecated-version usage is monitored.

**Testing and maintenance**

* [ ] Contract tests exist for supported versions.
* [ ] Regression tests cover existing behavior.
* [ ] Version-specific routing is tested.
* [ ] Shared business logic is separated from version-specific representations.
* [ ] The organization can maintain every supported version.

# 🗁 Summary

API versioning manages the evolution of API contracts while controlling the impact of changes on consumers.

Important concepts include:

* API evolution and compatibility.
* Breaking and backward-compatible changes.
* Semantic versioning.
* URI path versioning.
* Query parameter versioning.
* Header versioning.
* Media type versioning.
* Hostname versioning.
* Version routing and schema management.
* Shared business logic.
* Deprecation and sunset policies.
* Consumer migration.
* API gateway integration.
* Automated compatibility testing.

A good versioning strategy balances innovation with stability. It allows APIs to evolve without unnecessarily disrupting the applications and services that depend on them.
