# Backward Compatibility

Backward compatibility is the ability of a newer software version to continue working correctly with existing consumers, integrations, clients, data, and systems that depend on an earlier version.

It is a fundamental software engineering principle for systems that evolve while remaining available to users and dependent applications.

When software is backward-compatible, existing consumers can generally continue using the newer version without requiring immediate changes.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* Backward compatibility and how it differs from forward compatibility.
* API, ABI, behavioral, protocol, and data compatibility.
* Breaking and non-breaking changes.
* API and database evolution strategies.
* Zero-downtime database migrations.
* Compatibility during rolling deployments.
* Compatibility testing and versioning policies.

# 🗁 Understanding Compatibility

### 🖆 What Is Backward Compatibility?

Backward compatibility means a newer version of a system preserves the contracts required by consumers of an older version.

Consider an API that originally returns:

```json
{
  "id": 101,
  "name": "Alice"
}
```

A newer version adds an optional `email` field:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

Existing clients that only read `id` and `name` can continue working.

However, clients using strict response validation may reject the additional field. Therefore, adding a field is usually compatible, but it is not universally guaranteed to be compatible.

### 🖆 Why Backward Compatibility Matters

Backward compatibility helps organizations:

* Release software without forcing every consumer to upgrade immediately.
* Maintain integrations with external systems.
* Support older mobile and desktop clients.
* Deploy services independently.
* Reduce migration costs.
* Avoid unnecessary downtime.
* Maintain stable public APIs.
* Support gradual infrastructure upgrades.

### 🖆 Compatibility Example

Imagine an application with three independent consumers:

```mermaid
flowchart TD
    A["New API Version"] --> B["Web Application"]
    A --> C["Mobile Application"]
    A --> D["Third-Party Integration"]

    B --> E["Existing API Contract"]
    C --> E
    D --> E
```

A compatible API upgrade preserves the contract expected by all supported consumers.

# 🗁 Types of Compatibility

### 🖆 Backward Compatibility

A newer version supports consumers designed for an older version.

Example:

* Library version 2.0 introduces additional functionality.
* Existing applications compiled against version 1.x continue working with version 2.0.

### 🖆 Forward Compatibility

An older version can tolerate or process data and interactions introduced by a newer version.

Example:

An older message consumer ignores unknown JSON properties:

```json
{
  "id": 101,
  "name": "Alice",
  "membership": "premium"
}
```

If the consumer does not understand `membership` but safely ignores it, it can process the message.

### 🖆 Source Compatibility

Source compatibility means existing source code can still compile against a newer library or API.

Example:

```typescript
// Existing application code
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

Changing the function signature to require another argument can break source compatibility:

```typescript
function greet(
  name: string,
  language: string
): string {
  return `Hello, ${name}`;
}
```

Existing calls now fail compilation.

A compatible alternative provides a default:

```typescript
function greet(
  name: string,
  language: string = "en"
): string {
  return `Hello, ${name}`;
}
```

### 🖆 Binary Compatibility

Binary compatibility means previously compiled applications can continue running against a newer binary library without recompilation.

It is particularly important in:

* Native libraries.
* Operating system libraries.
* C and C++ applications.
* Shared libraries.
* Runtime environments.

Changing exported symbols, memory layouts, or calling conventions can break binary compatibility.

### 🖆 Wire and Protocol Compatibility

Wire compatibility concerns communication between systems using a shared protocol or serialized message format.

Examples include:

* HTTP APIs.
* REST and GraphQL.
* gRPC.
* WebSocket messages.
* Kafka events.
* Protocol Buffers.
* JSON messages.

Both producers and consumers must interpret the exchanged data consistently.

### 🖆 Behavioral Compatibility

Behavioral compatibility means the system preserves the externally observable behavior expected by existing consumers.

Consider:

```typescript
function calculateDiscount(price: number): number {
  return price * 0.10;
}
```

Changing the discount from 10% to 15% does not change the function signature, but it changes its behavior.

This can break consumers that depend on the previous calculation.

### 🖆 Data and Schema Compatibility

Data compatibility means newer software can correctly work with data created by older versions.

Examples:

* Database tables and columns.
* JSON documents.
* Configuration files.
* Serialized objects.
* Imported and exported files.

Changing a database column from `INTEGER` to an incompatible representation can break existing application versions.

# 🗁 Public Contracts and Compatibility Boundaries

### 🖆 Public API Contracts

A public API is a contract exposed to other applications or developers.

Its contract can include:

* Function names and signatures.
* HTTP endpoints.
* Request and response schemas.
* Authentication requirements.
* Error formats.
* Default values.
* Ordering guarantees.
* Rate limits.
* Documented behavior.

For example:

```http
GET /api/users/101
```

Response:

```json
{
  "id": 101,
  "name": "Alice"
}
```

Changing the endpoint, response type, or authentication requirements can affect existing consumers.

### 🖆 Application Binary Interface (ABI)

An ABI defines how compiled components interact at the binary level.

It may specify:

* Calling conventions.
* Symbol names.
* Register usage.
* Data structure layouts.
* Memory alignment.
* Parameter passing.
* Return value conventions.

An ABI-breaking change can prevent an existing compiled application from loading or correctly interacting with a newer library.

### 🖆 Semantic Versioning and Compatibility

Semantic Versioning communicates the nature of changes through version numbers.

```text
MAJOR.MINOR.PATCH
```

| Version change | Typical compatibility expectation |
|---|---|
| PATCH | Bug fixes without intended contract changes |
| MINOR | Backward-compatible functionality |
| MAJOR | Breaking changes may be introduced |

Example:

```text
1.4.2 → 1.4.3  Patch release
1.4.2 → 1.5.0  Minor release
1.4.2 → 2.0.0  Major release
```

A major version is conventionally used for breaking changes to a public API. However, a major version increase does not automatically make a database migration, deployment, or integration upgrade safe.

# 🗁 Compatibility Dimensions

### 🖆 API Compatibility

API changes can affect consumers in several ways.

| Change | Typical impact |
|---|---|
| Add optional response field | Usually compatible |
| Add optional request field | Usually compatible |
| Remove response field | Breaking |
| Rename response field | Breaking |
| Change field type | Potentially breaking |
| Make optional input required | Breaking |
| Change endpoint path | Breaking |
| Change authentication requirements | Breaking |
| Change error response structure | Potentially breaking |
| Change default behavior | Potentially breaking |

Example of a safe additive response:

```typescript
interface UserResponse {
  id: number;
  name: string;
  email?: string;
}
```

Existing consumers can continue using the original properties.

### 🖆 Enum Compatibility

Enum additions require special attention.

Suppose an API originally returns:

```typescript
type OrderStatus =
  | "pending"
  | "completed";
```

A new version introduces:

```typescript
type OrderStatus =
  | "pending"
  | "completed"
  | "cancelled";
```

A consumer with exhaustive handling may fail:

```typescript
function getLabel(status: OrderStatus): string {
  switch (status) {
    case "pending":
      return "Pending";

    case "completed":
      return "Completed";
  }

  const exhaustiveCheck: never = status;
  return exhaustiveCheck;
}
```

Adding an enum value can break consumers that assume the set is closed.

A more tolerant implementation handles unknown values:

```typescript
function getLabel(status: string): string {
  switch (status) {
    case "pending":
      return "Pending";

    case "completed":
      return "Completed";

    case "cancelled":
      return "Cancelled";

    default:
      return "Unknown status";
  }
}
```

### 🖆 Configuration Compatibility

Configuration is also a public contract.

Examples:

```env
DATABASE_URL=postgresql://localhost/app
LOG_LEVEL=info
PORT=3000
```

Potentially breaking configuration changes include:

* Renaming environment variables.
* Removing configuration options.
* Changing default values.
* Changing accepted formats.
* Making optional settings mandatory.

A compatibility-friendly approach can temporarily support both names:

```typescript
const databaseUrl =
  process.env.DATABASE_URL ??
  process.env.DB_CONNECTION_STRING;

if (!databaseUrl) {
  throw new Error("Database URL is required");
}
```

The old variable can be deprecated before removal.

### 🖆 CLI Compatibility

Command-line tools have their own compatibility contracts.

Existing command:

```bash
app deploy --environment production
```

Changing `--environment` to `--env` without retaining the original flag can break automation scripts.

A safer transition supports both:

```bash
app deploy --environment production
app deploy --env production
```

The old flag can produce a deprecation notice before removal.

### 🖆 Database Compatibility

Database compatibility matters when application versions access the same database.

Consider:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

A newer application wants to store a display name separately.

Instead of immediately renaming or removing `name`, introduce a new column:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

Older application instances can continue using `name` while newer instances gradually adopt `display_name`.

### 🖆 File Format Compatibility

File formats also have compatibility requirements.

Examples:

* JSON configuration files.
* CSV exports.
* XML documents.
* Binary files.
* Application backups.
* Document formats.

A new application version should consider whether it can still read files created by older versions.

# 🗁 Breaking and Non-Breaking Changes

### 🖆 Non-Breaking Changes

Commonly compatible changes include:

* Adding optional response properties.
* Adding new independent API endpoints.
* Adding optional configuration settings.
* Adding new functionality without changing existing behavior.
* Supporting additional input formats.
* Adding optional CLI arguments.

These changes still require testing against real consumers.

### 🖆 Breaking Changes

Common breaking changes include:

* Removing public methods.
* Renaming public fields.
* Changing required parameters.
* Changing return types.
* Changing authentication behavior.
* Removing endpoints.
* Changing documented business rules.
* Making validation stricter.
* Changing error formats.
* Changing database structures without a transition.
* Changing default values in ways that affect consumers.

### 🖆 Hidden Breaking Changes

Some changes appear harmless but can still break integrations.

**Changed ordering**

An API previously returned users ordered by creation date. A new implementation returns them in arbitrary order.

Consumers depending on the previous ordering may break.

**Stricter validation**

An API previously accepted:

```json
{
  "name": "Alice",
  "age": "25"
}
```

A new version rejects string values for `age`.

This may break existing clients even if the intended schema uses a number.

**Changed error behavior**

An API previously returned:

```json
{
  "error": "USER_NOT_FOUND"
}
```

A new version returns:

```json
{
  "message": "No user exists"
}
```

Consumers checking the old error code may stop working.

# 🗁 API Evolution Strategies

### 🖆 Additive API Evolution

Prefer extending existing contracts instead of changing them abruptly.

Original response:

```typescript
interface User {
  id: number;
  name: string;
}
```

Extended response:

```typescript
interface User {
  id: number;
  name: string;
  email?: string;
  createdAt?: string;
}
```

The new properties are optional, preserving the original required fields.

### 🖆 Deprecation Strategy

Deprecation communicates that a feature remains available but is scheduled for eventual removal.

A practical process:

1. Identify the feature that will be removed.
2. Document its replacement.
3. Announce the deprecation.
4. Add warnings or response headers.
5. Monitor usage.
6. Provide a migration guide.
7. Remove the feature after the support period.

Example:

```http
Deprecation: true
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
Link: <https://api.example.com/migrations/v2>; rel="deprecation"
```

Deprecation headers should be used according to the applicable HTTP conventions and documented policy.

### 🖆 API Versioning

Versioning provides a controlled way to introduce incompatible API contracts.

**URL versioning**

```http
GET /api/v1/users
GET /api/v2/users
```

**Header versioning**

```http
GET /api/users
Accept: application/vnd.example.v2+json
```

**Query parameter versioning**

```http
GET /api/users?version=2
```

Versioning should have a clear support policy and migration path.

### 🖆 Adapter Pattern

An adapter can preserve an old interface while internally using a newer implementation.

```typescript
interface LegacyUser {
  userId: number;
  fullName: string;
}

interface ModernUser {
  id: number;
  firstName: string;
  lastName: string;
}

function adaptUser(user: ModernUser): LegacyUser {
  return {
    userId: user.id,
    fullName: `${user.firstName} ${user.lastName}`,
  };
}
```

Existing consumers continue receiving the old structure while the internal system evolves.

### 🖆 Anti-Corruption Layer

An anti-corruption layer isolates an application from an external system's data model or behavior.

It is useful when:

* Integrating with legacy services.
* Replacing external vendors.
* Migrating between APIs.
* Supporting multiple versions of an external contract.

```mermaid
flowchart LR
    A["Application"] --> B["Anti-Corruption Layer"]
    B --> C["Legacy API"]
    B --> D["New API"]
```

The application interacts with a stable internal interface rather than depending directly on changing external contracts.

# 🗁 Database Compatibility and Zero-Downtime Migrations

### 🖆 The Expand-and-Contract Pattern

Expand-and-contract is a database migration strategy that allows old and new application versions to coexist during deployment.

It avoids immediately removing database structures that older application instances still require.

Consider an existing column:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

The new design separates first and last names.

### 🖆 Migration Phases

**Phase 1: Expand the schema**

Add new columns without removing the existing one.

```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(100);

ALTER TABLE users
ADD COLUMN last_name VARCHAR(100);
```

At this stage, old code still uses `name`.

**Phase 2: Deploy compatible application code**

The application understands both the old and new schema.

```typescript
interface UserRecord {
  id: number;
  name: string;
  first_name: string | null;
  last_name: string | null;
}

function getFullName(user: UserRecord): string {
  if (user.first_name && user.last_name) {
    return `${user.first_name} ${user.last_name}`;
  }

  return user.name;
}
```

**Phase 3: Backfill existing data**

Populate the new columns from existing records.

The following example is illustrative; production backfills should use an explicit, reliable name-splitting policy because names do not always follow a simple first-name/last-name format.

```sql
UPDATE users
SET first_name = split_part(name, ' ', 1),
    last_name = NULLIF(
        substring(name FROM position(' ' IN name) + 1),
        ''
    )
WHERE first_name IS NULL;
```

**Phase 4: Switch application reads**

Once the new columns are populated and validated, new code can read from them.

**Phase 5: Stop writing the old column**

After all supported application instances and consumers use the new structure, stop writing to `name`.

**Phase 6: Contract the schema**

Remove the old column in a later deployment after verifying that no supported consumer depends on it.

```sql
ALTER TABLE users
DROP COLUMN name;
```

### 🖆 Migration Flow

```mermaid
flowchart TD
    A["Existing Schema"] --> B["Expand: Add New Columns"]
    B --> C["Deploy Compatible Application"]
    C --> D["Backfill Existing Data"]
    D --> E["Switch Reads to New Columns"]
    E --> F["Stop Writing Old Column"]
    F --> G["Verify Old Consumers Are Gone"]
    G --> H["Contract: Remove Old Column"]
```

### 🖆 Dual Reads and Dual Writes

During a transition, applications may temporarily read from or write to both old and new structures.

**Dual read**

```typescript
function getDisplayName(user: {
  name?: string | null;
  displayName?: string | null;
}): string {
  return user.displayName ?? user.name ?? "Unknown";
}
```

**Dual write**

```typescript
async function updateDisplayName(
  userId: number,
  displayName: string
): Promise<void> {
  await database.user.update({
    where: { id: userId },
    data: {
      name: displayName,
      displayName,
    },
  });
}
```

Dual writes introduce consistency risks if one write succeeds and the other fails. Use transactions where supported, or implement reliable synchronization, reconciliation, and retry mechanisms.

### 🖆 Deployment Sequencing

A safe migration must account for application versions running simultaneously.

For example:

```mermaid
flowchart TD
    A["Old Application + Old Schema"] --> B["Expand Database Schema"]
    B --> C["Old Application + Expanded Schema"]
    C --> D["Deploy New Compatible Application"]
    D --> E["Old and New Instances Coexist"]
    E --> F["Backfill and Validate"]
    F --> G["Remove Old Application Instances"]
    G --> H["Deploy Contract Migration"]
```

Never assume that all application instances update at exactly the same time.

### 🖆 Database Migration Considerations

* Avoid destructive changes during the initial deployment.
* Check whether new columns require safe defaults.
* Backfill large tables in manageable batches.
* Consider locks and table-rewrite behavior.
* Validate data before switching reads.
* Monitor migration progress.
* Ensure migrations are recoverable.
* Keep old application versions compatible with the expanded schema.
* Remove old schema elements only after dependencies are eliminated.

# 🗁 Compatibility in Distributed Systems

### 🖆 Rolling Deployments

A rolling deployment replaces application instances gradually.

During the deployment, different versions may operate simultaneously.

```mermaid
flowchart TD
    A["Load Balancer"] --> B["Application v1"]
    A --> C["Application v2"]
    B --> D["Shared Database"]
    C --> D
```

The system must remain compatible across:

* Database schemas.
* Cache structures.
* Message formats.
* Shared configuration.
* Internal service APIs.
* Authentication and authorization.

### 🖆 Event and Message Compatibility

Distributed systems often have producers and consumers running different versions.

Example event:

```json
{
  "eventId": "evt-101",
  "type": "user.created",
  "data": {
    "id": 101,
    "name": "Alice"
  }
}
```

A newer producer might add an optional field:

```json
{
  "eventId": "evt-101",
  "type": "user.created",
  "data": {
    "id": 101,
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

Older consumers should tolerate unknown fields when the message contract permits it.

### 🖆 Event Compatibility Best Practices

* Prefer additive schema changes.
* Avoid removing fields immediately.
* Use optional fields for new data.
* Preserve existing field meanings.
* Define how unknown fields are handled.
* Consider enum evolution carefully.
* Use schema registries where appropriate.
* Monitor producer and consumer versions.
* Keep event processing idempotent.

### 🖆 Schema Registry

A schema registry stores and validates message schemas used by distributed systems.

It can enforce compatibility policies such as:

* Backward.
* Forward.
* Full.
* Transitive compatibility variants.

The exact behavior depends on the registry and its configuration.

A schema registry can detect incompatible schema changes before producers publish messages using them.

# 🗁 Compatibility Testing

### 🖆 Why Compatibility Testing Matters

A new version can pass its own unit tests while still breaking existing consumers.

Compatibility testing verifies that the new version works with supported older clients, data, and integrations.

### 🖆 Consumer-Driven Contract Testing

Consumers define the expectations they have of a provider.

The provider verifies that it satisfies those expectations.

```mermaid
flowchart TD
    A["Consumer Defines Contract"] --> B["Contract Repository"]
    B --> C["Provider Verification"]
    C --> D{"Contract Satisfied?"}
    D -->|Yes| E["Compatible Release"]
    D -->|No| F["Fix or Plan Breaking Change"]
```

This approach is especially useful for microservices.

### 🖆 Compatibility Matrix

A compatibility matrix records which combinations of versions are supported.

| Consumer | Provider v1 | Provider v2 | Provider v3 |
|---|---|---|---|
| Client v1 | Supported | Supported | Unsupported |
| Client v2 | Unsupported | Supported | Supported |
| Client v3 | Unsupported | Unsupported | Supported |

The actual matrix depends on the system's published support policy.

### 🖆 Golden Tests

Golden tests compare output against previously approved results.

They are useful for detecting unexpected changes in:

* Serialized responses.
* Error messages.
* Generated files.
* API payloads.
* Export formats.

Example:

```typescript
import { describe, expect, it } from "vitest";

describe("user response compatibility", () => {
  it("preserves existing response fields", () => {
    const response = {
      id: 101,
      name: "Alice",
      email: "alice@example.com",
    };

    expect(response).toMatchObject({
      id: 101,
      name: "Alice",
    });
  });
});
```

### 🖆 Old Client Testing

Run supported older clients against the new provider version.

Test:

* Existing API requests.
* Authentication flows.
* Response parsing.
* Error handling.
* File imports.
* Database interactions.
* Event consumption.

### 🖆 Migration Testing

Migration tests verify that:

1. Old schema data migrates correctly.
2. New application code can access migrated data.
3. Old application code remains functional during expansion.
4. Backfilled values are correct.
5. Contract migrations run only after dependencies are removed.

### 🖆 Staged Rollouts and Canary Releases

Deploy new versions to a limited portion of traffic before full rollout.

Monitor:

* Error rates.
* Failed requests.
* Client-specific failures.
* Database errors.
* Message processing failures.
* Latency.
* Rollback indicators.

Compatibility problems can be detected before the new version reaches every consumer.

# 🗁 Compatibility Policies and Governance

### 🖆 Define a Support Policy

A compatibility policy should explain:

* Which API versions are supported.
* How long older versions remain available.
* How breaking changes are announced.
* How much migration time consumers receive.
* Which platforms and runtimes are supported.
* Which data formats remain readable.
* How security fixes are delivered.

### 🖆 Deprecation and Sunset Policy

A practical lifecycle:

```mermaid
flowchart TD
    A["Feature Available"] --> B["Deprecation Announced"]
    B --> C["Migration Documentation Published"]
    C --> D["Usage Monitored"]
    D --> E["Support Period"]
    E --> F["Sunset Announced"]
    F --> G["Feature Removed"]
```

The timeline should be appropriate for the product and its consumers.

### 🖆 Migration Guides

A migration guide should include:

* Previous behavior.
* New behavior.
* Breaking changes.
* Replacement APIs.
* Code examples.
* Database migration instructions.
* Configuration changes.
* Required deployment order.
* Rollback considerations.
* Removal deadlines.

### 🖆 Feature Flags

Feature flags allow functionality to be enabled gradually.

```typescript
interface FeatureFlags {
  useNewUserSchema: boolean;
}

function getUserName(
  user: {
    name: string;
    displayName?: string;
  },
  flags: FeatureFlags
): string {
  if (flags.useNewUserSchema && user.displayName) {
    return user.displayName;
  }

  return user.name;
}
```

Feature flags can reduce deployment risk, but they should have clear ownership and removal plans.

# 🗁 Practical TypeScript Example

### 🖆 Evolving an API Response Safely

Original contract:

```typescript
interface UserV1 {
  id: number;
  name: string;
}
```

New contract:

```typescript
interface UserV2 {
  id: number;
  name: string;
  email?: string;
  createdAt?: string;
}
```

A compatibility adapter can expose the original structure:

```typescript
interface UserV1 {
  id: number;
  name: string;
}

interface UserV2 {
  id: number;
  name: string;
  email?: string;
  createdAt?: string;
}

function toUserV1(user: UserV2): UserV1 {
  return {
    id: user.id,
    name: user.name,
  };
}
```

This allows a newer internal model to serve an older external contract.

### 🖆 Supporting Multiple Configuration Versions

```typescript
interface AppConfig {
  databaseUrl?: string;
  dbConnectionString?: string;
}

function resolveDatabaseUrl(config: AppConfig): string {
  const url =
    config.databaseUrl ??
    config.dbConnectionString;

  if (!url) {
    throw new Error("Database connection URL is missing");
  }

  return url;
}
```

The new property is preferred, but the old property remains supported during migration.

### 🖆 Compatibility-Aware Release Process

```mermaid
flowchart TD
    A["Implement Change"] --> B["Identify Existing Contracts"]
    B --> C["Classify Compatibility Impact"]
    C --> D["Run Contract and Regression Tests"]
    D --> E{"Breaking Change?"}
    E -->|No| F["Release Compatible Version"]
    E -->|Yes| G["Plan Versioning and Migration"]
    G --> H["Announce Deprecation or New Version"]
    H --> I["Stage Deployment"]
    I --> J["Monitor Consumers"]
    J --> K["Remove Old Contract After Support Period"]
```

# 🗁 Common Backward Compatibility Mistakes

### 🖆 Removing Fields Too Early

Removing an API field immediately can break older clients.

**Better approach:** Deprecate the field, monitor usage, and remove it after the announced support period.

### 🖆 Assuming Additive Changes Are Always Safe

Adding fields or enum values can break strict validators and exhaustive consumers.

**Better approach:** Test against actual supported clients and schemas.

### 🖆 Changing Business Logic Without Considering Consumers

A function can retain the same signature while changing its meaning.

**Better approach:** Treat documented behavior as part of the compatibility contract.

### 🖆 Performing Destructive Database Migrations Too Early

Removing a column while old application instances still use it can cause production failures.

**Better approach:** Use expand-and-contract migrations with deliberate deployment sequencing.

### 🖆 Ignoring Configuration Compatibility

Renaming environment variables can break deployment pipelines and automation.

**Better approach:** Support old and new configuration names during a transition.

### 🖆 Testing Only the New Application

New application tests do not prove that old clients still work.

**Better approach:** Maintain contract tests, compatibility matrices, and old-client integration tests.

### 🖆 Treating a Major Version as a Migration Strategy

A major version communicates a compatibility boundary but does not coordinate application deployments, database migrations, or consumer upgrades.

**Better approach:** Combine versioning with migration guides, support windows, staged rollouts, and compatibility testing.

# 🗁 Backward Compatibility Best Practices

### 🖆 Design Stable Contracts

* Keep public interfaces small and predictable.
* Avoid unnecessary breaking changes.
* Document expected behavior.
* Preserve field meanings.
* Define error contracts.
* Make defaults explicit.

### 🖆 Evolve Incrementally

* Prefer additive changes.
* Introduce optional fields before required ones.
* Deprecate before removing.
* Provide adapters for older interfaces.
* Separate internal implementation from public contracts.

### 🖆 Deploy Safely

* Design for mixed-version deployments.
* Use expand-and-contract database migrations.
* Avoid destructive schema changes during initial rollout.
* Support old and new message formats where necessary.
* Use staged deployments and rollback strategies.

### 🖆 Verify Compatibility Continuously

* Run consumer-driven contract tests.
* Test supported older clients.
* Validate event schemas.
* Test database migrations.
* Monitor deprecated API usage.
* Maintain a documented support matrix.

# 🗁 Exercises

### 🖆 Exercise: Identify Breaking Changes

An API originally exposes:

```json
{
  "id": 101,
  "name": "Alice",
  "status": "active"
}
```

A new version introduces these changes:

1. Adds an optional `email` field.
2. Removes the `name` field.
3. Adds a new `suspended` status.
4. Changes `id` from a number to a string.
5. Adds a new optional endpoint.

Classify each change as generally compatible, potentially breaking, or breaking. Explain which consumer assumptions influence the classification.

### 🖆 Exercise: Design a Database Migration

An existing table contains:

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);
```

The new application requires:

```text
name
description
```

Design an expand-and-contract migration that supports old and new application instances during deployment.

Include:

* SQL migration steps.
* Backfill strategy.
* Read transition.
* Write transition.
* Validation.
* Final schema cleanup.

### 🖆 Exercise: API Deprecation

An API endpoint is scheduled for removal:

```http
GET /api/v1/orders
```

Design a migration plan to introduce:

```http
GET /api/v2/orders
```

Your plan should include:

* Deprecation announcement.
* Migration documentation.
* Monitoring.
* Support period.
* Sunset date.
* Removal process.

### 🖆 Exercise: Event Compatibility

An event producer introduces a new required field:

```json
{
  "eventId": "evt-101",
  "userId": 101,
  "accountType": "business"
}
```

Explain why old consumers might fail and redesign the transition so that multiple consumer versions can operate safely.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is backward compatibility?
2. How does backward compatibility differ from forward compatibility?
3. What is the difference between source and binary compatibility?
4. Why can adding an enum value break existing clients?
5. Why can changing a default value be a breaking change?
6. What is the expand-and-contract migration pattern?
7. Why are rolling deployments relevant to database compatibility?
8. What is consumer-driven contract testing?
9. Why should deprecated APIs remain available for a defined period?
10. Why does a major semantic version increase not guarantee a safe deployment?

### 🖆 Answers

1. It allows newer software versions to continue supporting consumers of older versions.
2. Backward compatibility supports old consumers; forward compatibility allows older consumers to tolerate newer data or behavior.
3. Source compatibility concerns recompiling existing source code; binary compatibility concerns running existing compiled programs.
4. Consumers may use exhaustive handling and reject previously unknown values.
5. Consumers may depend on the original default behavior.
6. It expands the schema, migrates application behavior and data, then removes obsolete structures after dependencies disappear.
7. Old and new application instances can run simultaneously and may share the same database.
8. Consumers publish expected contracts that providers verify.
9. Consumers need time to migrate and deploy changes safely.
10. Version numbers communicate compatibility expectations but do not orchestrate migrations, deployments, or consumer upgrades.

# 🗁 Key Takeaways

* Backward compatibility preserves existing consumer contracts.
* Compatibility includes source, binary, behavioral, API, protocol, and data dimensions.
* Additive changes are often compatible, but consumer assumptions matter.
* Public API behavior is part of the contract, not just function signatures.
* Deprecation should precede removal.
* Expand-and-contract supports safe database evolution.
* Rolling deployments require cross-version compatibility.
* Contract testing verifies compatibility with real consumers.
* Versioning, migration guides, and support policies work together.
* Compatibility should be designed and tested continuously.
