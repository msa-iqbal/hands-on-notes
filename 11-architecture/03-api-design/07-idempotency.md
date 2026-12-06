# Idempotency

Idempotency is a fundamental concept in API design and distributed systems. It ensures that repeating the same operation does not produce additional unintended effects.

It is particularly important when building reliable APIs that handle payments, orders, account updates, and other operations where duplicate execution can cause data inconsistencies or financial problems.

# 🗁 What Is Idempotency?

An operation is idempotent when performing it multiple times has the same intended effect on the system state as performing it once.

In mathematical terms, an operation \(f\) is idempotent when:

$$
f(f(x)) = f(x)
$$

For example, setting a user's account status to `active` is idempotent. Repeating the operation does not change the final state after the first successful execution.

```http
PUT /users/42/status
Content-Type: application/json

{
  "status": "active"
}
```

Sending this request multiple times produces the same intended account state.

However, idempotency does not necessarily mean that every request returns the same HTTP response. The first request might return `200 OK`, while a subsequent request could return a different status or message.

The important property is that the intended effect on the resource remains unchanged.

# 🗁 Why Idempotency Matters

Distributed systems cannot assume that a request is executed exactly once.

Consider this scenario:

1. A client sends a payment request.
2. The server processes the payment successfully.
3. The response is lost because of a network interruption.
4. The client assumes the request failed.
5. The client retries the request.
6. The server processes the payment again.

Without idempotency protection, the customer might be charged twice.

Common situations that require idempotency include:

* Network interruptions and request timeouts.
* Automatic HTTP retries.
* Users submitting forms multiple times.
* Mobile applications reconnecting after offline periods.
* Payment processing and order creation.
* Message broker redelivery.
* Background job retries.
* Distributed service communication.

Idempotency makes retry-based systems safer and more predictable.

# 🗁 Idempotency vs Safe Operations

Idempotency and safety are different HTTP concepts.

An HTTP method is safe when it is intended to retrieve information without changing server state.

An HTTP method is idempotent when repeating the same request has the same intended effect as performing it once.

| HTTP method | Safe | Idempotent | Typical purpose |
|---|---|---|---|
| GET | Yes | Yes | Retrieve a resource |
| HEAD | Yes | Yes | Retrieve resource metadata |
| OPTIONS | Yes | Yes | Discover communication options |
| PUT | No | Yes | Create or replace resource state |
| DELETE | No | Yes | Delete a resource |
| POST | No | Usually no | Create or execute an operation |
| PATCH | No | Not guaranteed | Partially modify a resource |

A safe method is also idempotent, but an idempotent method does not have to be safe.

For example:

```http
DELETE /users/42
```

The first request may delete the user and return `204 No Content`.

A repeated request may return `404 Not Found` because the user no longer exists.

The response differs, but the intended resource state remains unchanged: the user is absent.

# 🗁 Idempotent and Non-Idempotent Operations

Understanding the difference between operation types is essential when designing APIs.

**Non-idempotent operations**

These operations can produce additional effects when repeated.

Incrementing a counter:

```sql
UPDATE products
SET view_count = view_count + 1
WHERE id = 42;
```

Executing this statement repeatedly increases the counter every time.

Creating an order:

```sql
INSERT INTO orders (user_id, total)
VALUES (42, 1500);
```

Repeated execution can create multiple orders.

Charging a payment:

```text
Charge customer account by 1000
```

Repeated execution can charge the customer multiple times.

**Idempotent operations**

These operations establish a desired state rather than applying an additional change.

Setting an account status:

```sql
UPDATE users
SET status = 'active'
WHERE id = 42;
```

Replacing a resource:

```http
PUT /users/42
Content-Type: application/json

{
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

Deleting an existing resource:

```sql
DELETE FROM users
WHERE id = 42;
```

Repeating these operations does not produce additional intended state changes.

# 🗁 HTTP Method Idempotency

HTTP method semantics provide a useful foundation for API idempotency.

**GET**

GET retrieves information and should not cause application-level state changes.

```http
GET /products/42
```

Repeated requests should retrieve the resource without creating additional business effects.

A GET request might still update operational metadata such as access logs or metrics. Those incidental effects do not change its intended safe semantics.

**PUT**

PUT replaces the target resource representation or establishes the desired state.

```http
PUT /users/42
Content-Type: application/json

{
  "name": "Rahim",
  "email": "rahim@example.com"
}
```

Repeating this request establishes the same resource representation, assuming the request and relevant conditions remain the same.

**DELETE**

DELETE requests that a resource be removed.

```http
DELETE /users/42
```

After the first successful deletion, repeating the request should not create another deletion effect.

**POST**

POST usually performs an operation that can create additional effects.

```http
POST /orders
Content-Type: application/json

{
  "product_id": 42,
  "quantity": 2
}
```

Each request might create a separate order.

POST can be made effectively idempotent by implementing an idempotency-key mechanism.

**PATCH**

PATCH applies partial modifications.

```http
PATCH /accounts/42
Content-Type: application/json

{
  "balance": 5000
}
```

Setting a balance to a fixed value can be idempotent.

However, an increment operation is not:

```json
{
  "operation": "increment",
  "amount": 100
}
```

PATCH idempotency depends on the semantics of the particular patch operation.

# 🗁 Idempotency Keys

An idempotency key is a unique identifier supplied by a client to identify one logical operation.

The server uses the key to recognize duplicate requests and avoid executing the same operation repeatedly.

A typical request looks like this:

```http
POST /payments
Content-Type: application/json
Idempotency-Key: 7f4c2a9e-1d5b-4a6c-9e8f-123456789abc

{
  "customer_id": 42,
  "amount": 1500,
  "currency": "BDT"
}
```

If the client retries the request with the same key, the server should return the previously recorded result instead of creating another payment.

# 🗁 Generating Idempotency Keys

Keys should be unique, unpredictable identifiers generated by the client or by a trusted API gateway.

UUIDs are a common choice.

JavaScript example:

```javascript
import { randomUUID } from "node:crypto";

const idempotencyKey = randomUUID();

console.log(idempotencyKey);
```

A key should identify one logical operation, not every individual HTTP attempt.

For example:

```text
Logical payment operation:
  Request attempt 1 → Key A
  Request attempt 2 → Key A
  Request attempt 3 → Key A
```

If the user intentionally starts another payment, it should use a different key.

A new key for every retry defeats the purpose of idempotency.

# 🗁 Idempotency Key Scope

An idempotency key should not be treated as globally unique without considering its context.

A robust implementation scopes keys using relevant attributes:

* Authenticated user or tenant.
* API operation or endpoint.
* HTTP method.
* Idempotency key.

For example:

```text
tenant_id + operation + idempotency_key
```

This prevents unrelated users or operations from accidentally sharing the same idempotency record.

# 🗁 Same Key with Different Payloads

A key must represent one logical request.

Consider the following request:

```http
POST /payments
Idempotency-Key: payment-123

{
  "amount": 1000,
  "currency": "BDT"
}
```

A subsequent request uses the same key but changes the amount:

```http
POST /payments
Idempotency-Key: payment-123

{
  "amount": 5000,
  "currency": "BDT"
}
```

The server should reject this request because the key is already associated with a different operation payload.

A common response is:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "error": "idempotency_key_conflict",
  "message": "This idempotency key was already used with a different request."
}
```

The server should calculate a request fingerprint or hash to detect this situation.

# 🗁 Idempotency Key Retention

Idempotency records are generally retained for a defined period.

For example:

```text
Payment API:
  Key retention: 24 hours

Order API:
  Key retention: 48 hours
```

These are illustrative values, not universal requirements.

Retention depends on:

* Client retry behavior.
* Business requirements.
* Payment provider policies.
* Operational recovery requirements.
* Storage capacity.
* Risk of delayed duplicate requests.

After a key expires, the server may no longer recognize a delayed retry.

For high-value operations, business-level uniqueness constraints may be necessary even when idempotency records expire.

# 🗁 Idempotency Storage Design

A backend needs persistent storage to remember processed requests.

A possible relational database table is:

```sql
CREATE TABLE idempotency_records (
    id BIGSERIAL PRIMARY KEY,

    tenant_id BIGINT NOT NULL,
    operation VARCHAR(150) NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,

    request_hash VARCHAR(64) NOT NULL,

    status VARCHAR(30) NOT NULL,

    response_status INTEGER,
    response_body JSONB,

    resource_id BIGINT,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT unique_idempotency_operation
        UNIQUE (tenant_id, operation, idempotency_key)
);
```

Important fields:

| Field | Purpose |
|---|---|
| `tenant_id` | Identifies the authenticated tenant |
| `operation` | Identifies the logical API operation |
| `idempotency_key` | Identifies the request |
| `request_hash` | Detects payload changes |
| `status` | Tracks processing state |
| `response_status` | Stores the original HTTP status |
| `response_body` | Stores the original response |
| `resource_id` | References the created business resource |
| `created_at` | Records when processing started |
| `expires_at` | Defines the retention deadline |

Possible processing states include:

```text
IN_PROGRESS
COMPLETED
FAILED
```

The exact states and retry behavior should be defined according to the API's transaction model.

# 🗁 Request Fingerprinting

A request fingerprint identifies the meaningful contents of a request.

It can be generated by hashing a canonical representation of:

* HTTP method.
* Operation or endpoint.
* Relevant path parameters.
* Query parameters that affect behavior.
* Request body.
* Other operation-defining attributes.

Example:

```javascript
import { createHash } from "node:crypto";

function createRequestHash(payload) {
  const canonicalPayload = JSON.stringify(payload);

  return createHash("sha256")
    .update(canonicalPayload)
    .digest("hex");
}
```

This simple example assumes that property ordering and serialization are consistent.

Production systems should canonicalize JSON before hashing so semantically identical payloads produce the same fingerprint.

Do not include transient values such as request timestamps or tracing identifiers unless they are part of the operation's actual meaning.

# 🗁 Idempotent Request Processing Flow

A reliable implementation must coordinate request processing and idempotency record storage.

The general workflow is:

1. Authenticate the client.
2. Validate the request.
3. Read the idempotency key.
4. Compute the request fingerprint.
5. Atomically reserve the key.
6. Check whether an existing record is available.
7. Reject reuse with a different fingerprint.
8. Return the stored result if processing is complete.
9. Coordinate concurrent requests if processing is in progress.
10. Execute the business operation.
11. Persist the result.
12. Return the response.

```mermaid
flowchart TD
    A[Receive API Request] --> B[Authenticate Client]
    B --> C[Validate Request]
    C --> D[Read Idempotency Key]
    D --> E[Calculate Request Fingerprint]
    E --> F[Atomically Reserve Key]
    F --> G{Existing Record?}

    G -->|No| H[Execute Business Operation]
    G -->|Yes| I{Fingerprint Matches?}

    I -->|No| J[Return 409 Conflict]
    I -->|Yes| K{Processing Complete?}

    K -->|Yes| L[Return Stored Response]
    K -->|No| M[Wait or Return In-Progress Response]

    H --> N[Persist Result]
    N --> O[Mark Record Completed]
    O --> P[Return Response]
```

# 🗁 Atomic Key Reservation

Concurrent requests introduce a critical problem.

Suppose two requests with the same idempotency key arrive at almost the same time.

Both requests might check the database before either has inserted a record.

Without atomic reservation, both may execute the business operation.

A database uniqueness constraint is one of the most important protections.

For example:

```sql
INSERT INTO idempotency_records (
    tenant_id,
    operation,
    idempotency_key,
    request_hash,
    status,
    expires_at
)
VALUES (
    42,
    'create-payment',
    'payment-123',
    'request-hash-value',
    'IN_PROGRESS',
    NOW() + INTERVAL '24 hours'
)
ON CONFLICT (
    tenant_id,
    operation,
    idempotency_key
)
DO NOTHING
RETURNING id;
```

Only the request that successfully reserves the key should proceed as the initial processor.

Other requests must inspect the existing record and apply the appropriate duplicate-request behavior.

Application-level checks alone are insufficient because concurrent requests can pass the same check simultaneously.

# 🗁 Handling In-Progress Requests

A duplicate request may arrive while the original operation is still running.

The server needs a defined policy.

Common approaches include:

**Wait for completion**

The duplicate request waits until the original request finishes and then receives its stored result.

**Return an in-progress response**

The server returns an appropriate response indicating that the operation is still being processed.

For example:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
Retry-After: 2

{
  "error": "request_in_progress",
  "message": "The original operation is still processing."
}
```

Some APIs use `202 Accepted` when the operation is asynchronous.

The response status should match the API's documented contract.

**Return an operation reference**

The server returns an operation identifier that the client can use to check processing status.

```json
{
  "operation_id": "op_123456",
  "status": "processing"
}
```

# 🗁 Transactional Idempotency

For operations contained entirely within one relational database, the business operation and idempotency result should ideally be committed in the same transaction.

Conceptually:

```sql
BEGIN;

INSERT INTO idempotency_records (
    tenant_id,
    operation,
    idempotency_key,
    request_hash,
    status,
    expires_at
)
VALUES (
    42,
    'create-order',
    'order-123',
    'request-hash',
    'IN_PROGRESS',
    NOW() + INTERVAL '24 hours'
);

INSERT INTO orders (
    user_id,
    total,
    status
)
VALUES (
    42,
    1500,
    'pending'
);

UPDATE idempotency_records
SET
    status = 'COMPLETED',
    response_status = 201,
    response_body = '{"order_id": 1001}'
WHERE
    tenant_id = 42
    AND operation = 'create-order'
    AND idempotency_key = 'order-123';

COMMIT;
```

This is a conceptual example. A real implementation must also handle duplicate-key conflicts and transaction rollback.

If the transaction fails, both the business operation and its completion record should roll back together.

This avoids a state where the order is committed but the idempotency result is missing, or the result is marked complete without the order being committed.

For long-running operations, a single database transaction may not be appropriate. A durable state machine, lease, and recovery process may be needed instead.

# 🗁 External Side Effects and the Exactly-Once Problem

Database transactions cannot automatically include external systems such as:

* Payment gateways.
* Email providers.
* SMS services.
* Third-party APIs.
* Message brokers.
* External inventory services.

Consider this sequence:

1. The application calls a payment provider.
2. The provider successfully charges the customer.
3. The application crashes before saving the result.
4. The client retries the request.
5. The application cannot determine whether the original payment succeeded.

This is an ambiguous outcome.

A local database transaction cannot guarantee exactly-once execution of an external side effect.

Use additional coordination mechanisms:

* Provider-supported idempotency keys.
* Stable business operation identifiers.
* Transactional outbox patterns.
* Consumer inbox or deduplication records.
* Reconciliation jobs.
* Durable operation states.

The goal is to make repeated attempts converge on one logical business outcome.

# 🗁 Node.js and Express Implementation

The following example illustrates a basic idempotency middleware using a persistent repository interface.

The repository is intentionally abstract: its `reserve`, `get`, and `complete` methods must use database transactions and atomic uniqueness constraints. An in-memory map is not suitable for production because it does not survive restarts or coordinate multiple application instances.

```javascript
import express from "express";
import { createHash } from "node:crypto";

const app = express();

app.use(express.json());

function hashRequest(payload) {
  return createHash("sha256")
    .update(JSON.stringify(payload))
    .digest("hex");
}

function idempotencyMiddleware(repository) {
  return async (req, res, next) => {
    const key = req.get("Idempotency-Key");

    if (!key) {
      return res.status(400).json({
        error: "idempotency_key_required"
      });
    }

    const tenantId = req.user.id;
    const operation = `${req.method}:${req.baseUrl}${req.path}`;
    const requestHash = hashRequest(req.body ?? {});

    try {
      const reservation = await repository.reserve({
        tenantId,
        operation,
        key,
        requestHash
      });

      if (reservation.type === "conflict") {
        return res.status(409).json({
          error: "idempotency_key_conflict"
        });
      }

      if (reservation.type === "completed") {
        return res
          .status(reservation.response.status)
          .json(reservation.response.body);
      }

      if (reservation.type === "in_progress") {
        return res.status(409).json({
          error: "request_in_progress"
        });
      }

      req.idempotency = {
        tenantId,
        operation,
        key,
        requestHash
      };

      req.completeIdempotency = async (status, body) => {
        await repository.complete({
          ...req.idempotency,
          status,
          body
        });
      };

      next();
    } catch (error) {
      next(error);
    }
  };
}
```

An endpoint can use the middleware:

```javascript
app.post(
  "/orders",
  authenticateUser,
  idempotencyMiddleware(idempotencyRepository),
  async (req, res, next) => {
    try {
      const order = await createOrder(req.user.id, req.body);

      const responseBody = {
        order_id: order.id,
        status: order.status
      };

      await req.completeIdempotency(201, responseBody);

      return res.status(201).json(responseBody);
    } catch (error) {
      next(error);
    }
  }
);
```

This is an architectural illustration, not a complete production implementation. The business operation and completion record should be coordinated transactionally where possible.

In particular, if `createOrder()` commits successfully but `completeIdempotency()` fails, a retry could create another order. A production design should place both operations in one database transaction or use a durable operation record and recovery strategy.

# 🗁 Payment API Idempotency

Payment operations are among the most important use cases for idempotency.

Consider a payment request:

```http
POST /payments
Content-Type: application/json
Idempotency-Key: payment-2026-001

{
  "customer_id": 42,
  "amount": 2500,
  "currency": "BDT"
}
```

The application should associate the key with one logical payment operation.

If the client times out and retries, the server should return the original payment result rather than initiating another charge.

A payment lifecycle might look like:

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Payment API
    participant DB as Database
    participant P as Payment Provider

    C->>API: POST /payments + Idempotency-Key
    API->>DB: Reserve idempotency key
    DB-->>API: Reservation successful
    API->>P: Charge with stable provider key
    P-->>API: Payment successful
    API->>DB: Store payment result
    API-->>C: 201 Created

    Note over C,API: Client loses response and retries

    C->>API: Retry with same key
    API->>DB: Find completed operation
    DB-->>API: Existing payment result
    API-->>C: Return original result
```

The application should also use the payment provider's own idempotency mechanism when available.

An internal idempotency key and a provider transaction ID serve different purposes:

| Identifier | Purpose |
|---|---|
| Internal idempotency key | Identifies the client's logical API operation |
| Provider idempotency key | Prevents duplicate processing at the payment provider |
| Provider transaction ID | Identifies the resulting provider-side transaction |
| Internal payment ID | Identifies the application's payment record |

A stable provider idempotency key should be reused when retrying an ambiguous provider request.

If the provider does not offer idempotency support, the application needs a carefully designed reconciliation process and must avoid blindly repeating an uncertain charge.

# 🗁 Idempotency in Message Processing

Message brokers often provide at-least-once delivery.

This means a consumer may receive the same message more than once.

For example:

```json
{
  "message_id": "msg-1001",
  "event": "order.created",
  "order_id": 42
}
```

The consumer should track processed message identifiers.

A simple table:

```sql
CREATE TABLE processed_messages (
    consumer_name VARCHAR(100) NOT NULL,
    message_id VARCHAR(255) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY (consumer_name, message_id)
);
```

The consumer can use the message identifier as a deduplication key.

Conceptual processing:

```sql
BEGIN;

INSERT INTO processed_messages (
    consumer_name,
    message_id
)
VALUES (
    'inventory-consumer',
    'msg-1001'
)
ON CONFLICT DO NOTHING
RETURNING message_id;
```

If the insert succeeds, the consumer performs its business operation in the same transaction.

If the insert does not return a row, the message has already been processed and its business effect should not be repeated.

```sql
COMMIT;
```

The inbox pattern applies this idea to reliable message consumption by recording incoming messages and processing them with durable deduplication.

The deduplication record and business changes should share a transaction whenever they use the same database.

# 🗁 Idempotency and the Transactional Outbox

The transactional outbox pattern helps coordinate database changes with message publication.

For example, creating an order and publishing an `order.created` event should not be two unrelated operations.

A transaction can save both:

```sql
BEGIN;

INSERT INTO orders (
    user_id,
    total,
    status
)
VALUES (
    42,
    1500,
    'pending'
);

INSERT INTO outbox_events (
    event_type,
    aggregate_id,
    payload
)
VALUES (
    'order.created',
    42,
    '{"user_id": 42, "total": 1500}'
);

COMMIT;
```

A background publisher sends pending outbox events to the message broker.

Because publication itself may be retried, consumers should still be idempotent.

The outbox pattern prevents losing an event between committing a database change and publishing its corresponding message. It does not make every external side effect exactly once.

# 🗁 Retry Strategies

Retries are useful when failures are temporary, but repeated requests can create problems if operations are not idempotent.

A common retry strategy is exponential backoff with jitter.

For example:

```text
Attempt 1: 1 second
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
```

Jitter introduces randomness to avoid many clients retrying simultaneously.

A conceptual formula:

$$
delay_n = \min(maxDelay,\ baseDelay \times 2^n) + jitter
$$

JavaScript example:

```javascript
function calculateRetryDelay(attempt) {
  const baseDelay = 1000;
  const maxDelay = 30000;

  const exponentialDelay = Math.min(
    maxDelay,
    baseDelay * 2 ** attempt
  );

  const jitter = Math.random() * 1000;

  return exponentialDelay + jitter;
}
```

Retry only when the failure is potentially temporary and the operation can safely be repeated.

A retry policy should define:

* Maximum attempts.
* Maximum total retry duration.
* Exponential backoff.
* Jitter.
* Retryable status codes and errors.
* Request timeout.
* Cancellation behavior.
* Idempotency requirements.

A client timeout does not prove that the server failed to execute the operation. The server may have committed the operation while its response was lost.

For a protected POST operation, retry with the original idempotency key.

# 🗁 Idempotency vs Rate Limiting

These mechanisms solve different problems.

| Concept | Purpose |
|---|---|
| Idempotency | Prevent duplicate effects from repeated logical operations |
| Rate limiting | Restrict the frequency or volume of requests |
| Deduplication | Identify and ignore repeated messages or events |
| Retry policy | Decide when and how to repeat failed requests |

A client can send many distinct idempotent requests and still exceed a rate limit.

Likewise, a single non-idempotent operation can be retried many times unless it is protected by an appropriate mechanism.

# 🗁 Testing Idempotency

Idempotency must be tested under normal, failure, and concurrent execution conditions.

Important test cases include:

**Same key and same payload**

* Send a request.
* Send it again with the same key and payload.
* Confirm that only one business operation is created.
* Confirm that the expected original result is returned.

**Same key and different payload**

* Send a request using a key.
* Reuse the key with a modified payload.
* Confirm that the API returns a conflict.

**Concurrent duplicate requests**

* Send multiple requests simultaneously with the same key.
* Confirm that only one request executes the business operation.
* Confirm that all other requests follow the documented in-progress or replay behavior.

**Timeout after successful commit**

* Allow the server to complete the operation.
* Simulate a lost response.
* Retry with the same key.
* Confirm that no duplicate operation is created.

**Different users**

* Submit the same key under two different authenticated tenants.
* Confirm that records are scoped correctly and cannot expose another tenant's response.

**Different operations**

* Reuse a key across different operation scopes.
* Confirm that unrelated operations are not incorrectly treated as duplicates.

**Expiration**

* Allow the retention period to expire.
* Verify the documented behavior for a later request.
* Confirm that business-level duplicate protection still works where required.

**Crash recovery**

* Simulate a process crash during execution.
* Confirm that incomplete operations can be safely recovered or reconciled.

# 🗁 Security Considerations

Idempotency records can contain sensitive operational information and must be protected.

Important practices:

* Scope keys to authenticated users or tenants.
* Validate authorization before replaying a stored response.
* Do not use API secrets, passwords, or access tokens as idempotency keys.
* Avoid embedding personal or payment information in keys.
* Use sufficiently unique identifiers.
* Validate request fingerprints.
* Restrict access to stored responses.
* Define safe retention and deletion policies.
* Protect against key guessing and cross-tenant replay.
* Avoid exposing internal database or payment details in conflict responses.

A matching idempotency key should never bypass normal authentication or authorization.

# 🗁 Common Anti-Patterns

**Generating a new key for every retry**

This creates separate logical operations and defeats deduplication.

**Using an in-memory map as the only storage**

An application restart or another application instance can lose the record.

**Checking before inserting without atomicity**

Concurrent requests can both pass the check and execute.

**Ignoring request payload differences**

Reusing a key with a different operation can produce unexpected results.

**Storing completion before the business operation commits**

This can mark an operation complete even though the intended business effect never happened.

**Executing external side effects without stable provider identifiers**

A retry after an ambiguous outcome may repeat the external operation.

**Treating every failure as permanently completed**

Some failures are transient. The system needs explicit policies for retryable failures, permanent failures, and uncertain outcomes.

**Assuming idempotency guarantees exactly-once delivery**

Idempotency controls repeated effects within a defined scope. It does not guarantee that networks, message brokers, or external providers execute a request exactly once.

# 🗁 Best Practices

* Use idempotency keys for operations that may create duplicate business effects.
* Keep one key for all retries of the same logical operation.
* Generate keys using strong unique identifiers.
* Scope keys by tenant and operation.
* Calculate a stable request fingerprint.
* Enforce uniqueness in persistent storage.
* Coordinate concurrent requests atomically.
* Store the original operation result.
* Define behavior for in-progress requests.
* Use database transactions for local business changes and idempotency records.
* Reuse provider-supported idempotency keys for external operations.
* Implement outbox and inbox patterns where message delivery is involved.
* Define key retention and recovery policies.
* Test ambiguous outcomes and concurrent execution.
* Document retry behavior for API consumers.
* Use business-level uniqueness constraints as additional protection for critical operations.

# 🗁 Implementation Checklist

* [ ] Identify operations that can create duplicate business effects.
* [ ] Define the logical operation scope.
* [ ] Specify the idempotency-key request header.
* [ ] Define key-generation requirements.
* [ ] Create persistent idempotency storage.
* [ ] Add a database uniqueness constraint.
* [ ] Implement canonical request fingerprinting.
* [ ] Handle duplicate keys with matching payloads.
* [ ] Reject duplicate keys with different payloads.
* [ ] Handle concurrent in-progress requests.
* [ ] Persist operation results safely.
* [ ] Coordinate database changes transactionally.
* [ ] Handle external side effects and ambiguous outcomes.
* [ ] Define retention and expiration policies.
* [ ] Implement safe retry behavior.
* [ ] Add automated concurrency and failure tests.
* [ ] Document the API's idempotency contract.

# 🗁 Summary

Idempotency ensures that repeating a logical operation does not create additional unintended effects.

HTTP methods such as GET, PUT, and DELETE have defined idempotency semantics, while POST operations commonly require explicit protection.

Idempotency keys allow clients to retry operations safely by associating repeated requests with one logical operation. Reliable implementations require persistent records, atomic reservation, request fingerprinting, transaction coordination, and clear handling of concurrent requests.

For distributed systems, idempotency works alongside retries, message deduplication, transactional outbox and inbox patterns, and external provider coordination.

The central principle is simple: **a repeated attempt to perform one logical operation should not accidentally create another business effect.**
