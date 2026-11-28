# API Idempotency

Idempotency is an important concept in API design, particularly when handling operations that may be repeated because of network failures, client retries, or uncertain request outcomes.

An operation is **idempotent** when performing it multiple times produces the same intended effect on the server as performing it once.

For example, setting a user's email address to the same value multiple times should leave the resource in the same state.

```http
PUT /api/v1/users/user-101
Content-Type: application/json
```

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

Sending this request once or several times should produce the same final user representation, assuming the same request and no intervening changes.

However, creating a payment or placing an order repeatedly may produce multiple transactions.

Idempotency helps prevent unintended duplicate operations and makes APIs safer to retry.

# 🗁 What Is Idempotency?

An operation is idempotent when repeating it does not change the intended result beyond the effect of the first successful execution.

Mathematically:

\[
f(f(x)) = f(x)
\]

For an API, this means repeating an operation with the same relevant input should not repeatedly apply its intended effect.

Consider a user status update:

```http
PUT /api/v1/users/user-101/status
Content-Type: application/json
```

```json
{
  "status": "active"
}
```

Executing this request multiple times should leave the user's status as `active`.

By contrast, consider a payment operation:

```http
POST /api/v1/payments
```

```json
{
  "orderId": "order-101",
  "amount": 100
}
```

If the server processes this request twice, it may create two payment records or charge the customer twice.

That operation needs additional protection against duplicate execution.

# 🗁 Why Idempotency Matters

Distributed systems cannot always determine whether a request succeeded.

For example:

```text
Client                  Server
  |                        |
  |---- Create Payment --->|
  |                        |
  |                   Payment Created
  |                        |
  |<--- Response Lost -----X
  |                        |
  |---- Retry Request ---->|
  |                        |
  |                   Payment Created Again
```

The server successfully processes the original request, but the response never reaches the client.

The client sees a timeout and cannot know whether the payment was created.

Retrying without protection may create a duplicate payment.

Idempotency provides a mechanism to recognize repeated operations and prevent duplicate side effects.

It is particularly important for:

* Payment processing.
* Order creation.
* Subscription creation.
* Account provisioning.
* Resource creation.
* External service integrations.
* Background job execution.
* Message consumption.
* Distributed workflows.

# 🗁 HTTP Method Idempotency

HTTP defines idempotency for certain methods.

| HTTP Method | Idempotent? | Typical behavior |
| --- | --- | --- |
| GET | Yes | Retrieves a resource |
| HEAD | Yes | Retrieves response metadata |
| OPTIONS | Yes | Retrieves communication options |
| PUT | Yes | Creates or replaces a resource at a known target |
| DELETE | Yes | Removes a resource |
| POST | Not guaranteed | Performs resource-specific processing |
| PATCH | Not guaranteed | Applies a partial modification |

The distinction is important.

HTTP idempotency concerns the intended effect of repeated requests on server state. It does not require every response to be identical.

For example, deleting an existing resource may return `204 No Content`, while repeating the same deletion may return `404 Not Found`.

The final intended state remains unchanged because the resource is absent.

Similarly, logging, metrics, and audit records may change even when the operation's intended resource effect is idempotent.

# 🗁 Idempotent GET Requests

GET requests retrieve information without intentionally changing application state.

Example:

```http
GET /api/v1/users/user-101
```

Repeating this request should not create additional users, payments, or other business resources.

```javascript
const response = await fetch(
  "/api/v1/users/user-101"
);

const user = await response.json();
```

GET is defined as both safe and idempotent by HTTP semantics.

However, a server may still update operational metadata such as access logs or monitoring counters.

# 🗁 Idempotent PUT Requests

PUT replaces the state of a resource at a known URI.

Example:

```http
PUT /api/v1/users/user-101
Content-Type: application/json
```

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

Repeated requests with the same representation should leave the resource in the same intended state.

A simplified Express implementation:

```javascript
app.put("/api/users/:id", async (req, res) => {
  const { id } = req.params;

  const updatedUser = await usersRepository.replace(
    id,
    {
      name: req.body.name,
      email: req.body.email,
    }
  );

  res.json(updatedUser);
});
```

The repository should implement replacement semantics rather than creating a new resource on every request.

# 🗁 Idempotent DELETE Requests

DELETE requests remove a resource.

Example:

```http
DELETE /api/v1/users/user-101
```

After the first successful deletion, repeating the operation should not remove additional resources.

Example behavior:

```text
First Request:
Resource exists → Resource deleted

Second Request:
Resource absent → No additional state change
```

The API may return different status codes for the two requests, but the intended final state remains the same.

A deletion operation can also be implemented as a soft delete, where the resource is marked as deleted instead of physically removed.

The operation can still be idempotent if repeated requests do not produce additional unintended effects.

# 🗁 Why POST Needs Special Attention

POST is not inherently idempotent.

Consider:

```http
POST /api/v1/orders
Content-Type: application/json
```

```json
{
  "productId": "product-101",
  "quantity": 2
}
```

Each successful request may create a new order.

If the client retries after a timeout, the server may create another order.

A typical solution is an **idempotency key**.

The client generates a unique key for one logical operation and sends it with the request.

# 🗁 What Is an Idempotency Key?

An idempotency key is a unique identifier that represents a particular logical request.

Example:

```http
POST /api/v1/payments
Idempotency-Key: 6f3d2b90-4a81-4f53-9b72-1d50e8f4c123
Content-Type: application/json
```

Request body:

```json
{
  "orderId": "order-101",
  "amount": 100,
  "currency": "USD"
}
```

If the client retries the same logical operation, it must reuse the same idempotency key.

The server uses the key to recognize the repeated request and avoid repeating its side effects.

A new logical operation should use a new key.

For example:

```text
Logical Payment A
    |
    +---- Request with Key A
    |
    +---- Retry with Key A
    |
    +---- Retry with Key A

Logical Payment B
    |
    +---- Request with Key B
```

Using the same key for two different logical payments can cause the second operation to be incorrectly treated as a retry.

# 🗁 Idempotency Key Lifecycle

An idempotency key generally passes through several states:

```text
        Request Received
               |
               v
        Validate Request
               |
               v
       Check Idempotency Key
               |
       +-------+-------+
       |               |
       v               v
   Key Exists       Key New
       |               |
       v               v
  Return Stored    Process Operation
     Result            |
                       v
                Store Final Result
                       |
                       v
                 Return Response
```

A typical implementation should:

* Validate the key.
* Scope it to the authenticated caller and operation.
* Check whether it already exists.
* Compare the incoming request with the original request.
* Prevent concurrent duplicate execution.
* Store the operation result.
* Return the previous result for legitimate retries.
* Define how long keys remain valid.

# 🗁 Idempotency Key Storage

Idempotency records should generally be stored in persistent shared storage when the API runs across multiple processes or instances.

A database table might look like:

```sql
CREATE TABLE idempotency_keys (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(20) NOT NULL,
    response_status INTEGER,
    response_body JSONB,
    resource_id VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,

    UNIQUE (user_id, idempotency_key)
);
```

Important fields:

| Field | Purpose |
| --- | --- |
| `user_id` | Identifies the caller or ownership scope |
| `idempotency_key` | Identifies the logical request |
| `request_hash` | Detects reuse with different request data |
| `status` | Tracks operation processing state |
| `response_status` | Stores the original HTTP status |
| `response_body` | Stores the original response |
| `resource_id` | References the created or affected resource |
| `created_at` | Records when the key was created |
| `expires_at` | Defines the key retention period |

The unique constraint prevents multiple records for the same key within the same user scope.

The schema is illustrative. A production design should choose suitable key lengths, indexes, database types, retention policies, and storage for response data.

# 🗁 Request Fingerprinting

An idempotency key should not be accepted blindly.

A client could accidentally reuse the same key with a different request body.

First request:

```json
{
  "orderId": "order-101",
  "amount": 100
}
```

Second request:

```json
{
  "orderId": "order-102",
  "amount": 500
}
```

Both requests use the same key.

The server should detect that the request contents differ.

A common approach is to calculate a request fingerprint.

For example:

```javascript
import { createHash } from "node:crypto";

function createRequestHash(payload) {
  const normalized = JSON.stringify(payload);

  return createHash("sha256")
    .update(normalized)
    .digest("hex");
}
```

In production, simple `JSON.stringify()` may be insufficient because equivalent JSON objects can have different property orders.

Use deterministic canonical serialization or a carefully defined normalized representation.

The fingerprint should include all request properties that affect the operation, such as the relevant authenticated scope, resource identifiers, and operation parameters.

If the same key is used with a different fingerprint, the server should reject the request rather than silently reuse the previous result.

# 🗁 Basic Idempotency Middleware

An Express middleware can extract and validate an idempotency key.

```javascript
function requireIdempotencyKey(req, res, next) {
  const key = req.get("Idempotency-Key");

  if (!key) {
    return res.status(400).json({
      error: {
        code: "IDEMPOTENCY_KEY_REQUIRED",
        message: "An Idempotency-Key header is required",
      },
    });
  }

  if (key.length > 255) {
    return res.status(400).json({
      error: {
        code: "INVALID_IDEMPOTENCY_KEY",
        message: "The idempotency key is too long",
      },
    });
  }

  req.idempotencyKey = key;

  next();
}
```

Usage:

```javascript
app.post(
  "/api/payments",
  requireIdempotencyKey,
  createPayment
);
```

This middleware validates the header only.

It does not provide idempotency by itself. The actual protection requires persistent storage, concurrency control, request fingerprinting, and coordinated execution.

# 🗁 Implementing Idempotent Payment Processing

Consider a payment creation operation.

The application should follow a controlled process:

* Authenticate the caller.
* Validate the payment request.
* Scope the idempotency key to the caller.
* Calculate a request fingerprint.
* Atomically claim the key.
* Process the payment.
* Store the resulting status and response.
* Return the stored result for subsequent matching requests.

Conceptual implementation:

```javascript
async function createPayment(req, res, next) {
  const userId = req.user.id;
  const key = req.idempotencyKey;

  const requestHash = createRequestHash({
    orderId: req.body.orderId,
    amount: req.body.amount,
    currency: req.body.currency,
  });

  try {
    const result = await paymentService.createIdempotently({
      userId,
      key,
      requestHash,
      paymentData: req.body,
    });

    return res
      .status(result.statusCode)
      .json(result.body);
  } catch (error) {
    next(error);
  }
}
```

The service owns the idempotency and payment workflow.

Its persistent implementation must ensure that concurrent requests using the same key cannot both execute the payment operation.

# 🗁 Handling Concurrent Duplicate Requests

A common problem occurs when two requests with the same key arrive simultaneously.

```text
Request A                 Request B
   |                         |
   |---- Check Key ----------|
   |                         |
   |---- Key Not Found ------|
   |                         |
   |                    Check Key
   |                         |
   |                    Key Not Found
   |                         |
   v                         v
 Process Payment         Process Payment
   |                         |
   v                         v
 Payment Created          Payment Created
```

Both requests may observe that the key does not exist before either creates its idempotency record.

This is a race condition.

A simple application-level lookup is not sufficient.

Use database-level concurrency controls such as:

* Unique constraints.
* Atomic insert operations.
* Transactions.
* Row locking.
* Conditional updates.
* Advisory locks when appropriate.

For example, the database can atomically claim a key:

```sql
INSERT INTO idempotency_keys (
    user_id,
    idempotency_key,
    request_hash,
    status,
    expires_at
)
VALUES (
    $1,
    $2,
    $3,
    'processing',
    NOW() + INTERVAL '24 hours'
)
ON CONFLICT (user_id, idempotency_key)
DO NOTHING
RETURNING *;
```

If a row is returned, the request successfully claimed the key.

If no row is returned, another request already claimed it or completed it.

The application must then load the existing record, compare the fingerprint, and decide whether to return the stored result, report that processing is in progress, or handle a recoverable state.

# 🗁 Handling In-Progress Requests

An idempotency record may have several states:

```text
processing
    |
    +----> completed
    |
    +----> failed
    |
    +----> recovery-required
```

**Processing**

The operation is currently being executed.

**Completed**

The operation finished successfully and its response can be replayed.

**Failed**

The operation failed according to the application's defined failure policy.

**Recovery-required**

The system cannot determine whether an external side effect completed and requires reconciliation.

If a duplicate request arrives while the original operation is processing, the API can:

* Return a conflict response.
* Return a documented processing response.
* Wait for the original operation within a bounded time.
* Return an operation status resource.

For example:

```http
HTTP/1.1 409 Conflict
Retry-After: 2
Content-Type: application/json
```

```json
{
  "error": {
    "code": "IDEMPOTENCY_REQUEST_IN_PROGRESS",
    "message": "A request with this idempotency key is still being processed"
  }
}
```

The chosen behavior should be consistent and documented.

# 🗁 Database Transactions and Idempotency

When the business operation and idempotency record use the same relational database, they can often be coordinated within one transaction.

Conceptual workflow:

```text
BEGIN TRANSACTION
       |
       v
Claim Idempotency Key
       |
       v
Create Payment Record
       |
       v
Store Response
       |
       v
COMMIT TRANSACTION
```

If the transaction fails, both the payment record and idempotency record changes can be rolled back.

This prevents the database from storing a successful payment result without its corresponding idempotency information.

However, external payment providers, email services, and message brokers cannot automatically participate in the same local database transaction.

Those integrations require additional reliability patterns.

# 🗁 Idempotency with External Services

Consider a payment API that calls an external payment provider.

```text
Client
  |
  v
Backend API
  |
  v
Payment Database
  |
  v
Payment Provider
```

A difficult situation can occur:

* The backend sends a payment request.
* The provider successfully charges the customer.
* The network connection fails before the backend receives the response.
* The backend cannot determine whether the payment succeeded.

Blindly retrying the provider request can create a duplicate charge.

A reliable integration should use the provider's idempotency mechanism when available.

The backend should reuse the same provider idempotency key for retries of the same logical payment operation.

It should also maintain a durable record of the payment workflow and reconcile uncertain outcomes with the provider.

# 🗁 Idempotency and Distributed Transactions

Idempotency is closely related to reliable distributed workflows.

A transaction that spans multiple services may not be atomic.

For example:

```text
Order Service
     |
     v
Payment Service
     |
     v
Inventory Service
     |
     v
Notification Service
```

If one service processes an event twice, it should avoid repeating the same business effect.

Common supporting patterns include:

* Transactional outbox.
* Idempotent consumers.
* Event identifiers.
* Deduplication records.
* Saga orchestration.
* Compensating transactions.
* Retry with exponential backoff.

Idempotency helps make repeated processing safe, but it does not guarantee that an entire distributed workflow is atomic.

# 🗁 Idempotent Message Consumers

Message brokers may deliver the same message more than once.

A consumer should therefore be designed to handle duplicates safely.

Example event:

```json
{
  "eventId": "event-101",
  "type": "order.created",
  "payload": {
    "orderId": "order-101"
  }
}
```

The consumer can maintain a record of processed event identifiers.

Conceptual implementation:

```javascript
async function handleOrderCreated(event) {
  await database.transaction(async (transaction) => {
    const claimed = await transaction.events.insertIfAbsent(
      event.eventId
    );

    if (!claimed) {
      return;
    }

    await transaction.inventory.reserve(
      event.payload.orderId
    );
  });
}
```

The event record and business operation should be committed atomically when both use the same transactional database.

This prevents a crash between recording the event and applying the business operation from causing inconsistent processing.

# 🗁 Idempotency vs Deduplication

These concepts are related but different.

**Idempotency**

Repeated execution of an operation produces the same intended effect.

**Deduplication**

Repeated requests or messages are recognized and prevented from being processed again.

Example:

```text
Request A
   |
   v
Process Operation
   |
   v
Request A Again
   |
   v
Recognize Existing Key
   |
   v
Return Previous Result
```

Deduplication is one technique used to implement idempotent behavior.

However, deduplication alone does not guarantee idempotency.

The business operation must also be designed to prevent repeated side effects.

# 🗁 Idempotency vs Exactly-Once Processing

Exactly-once processing is often misunderstood.

Distributed systems can experience:

* Network failures.
* Process crashes.
* Duplicate delivery.
* Lost acknowledgments.
* Timeouts.
* Partial execution.

A system may execute an operation successfully but fail before confirming completion.

Consequently, many distributed architectures rely on at-least-once delivery combined with idempotent processing.

This means a message may be delivered more than once, but duplicate processing should not repeat the intended business effect.

Idempotency is a practical foundation for reliable distributed processing.

It does not automatically provide exactly-once execution across independent systems.

# 🗁 Idempotency Key Expiration

Idempotency records should not necessarily be stored forever.

A retention period limits storage usage and defines how long duplicate requests can be recognized.

For example:

```text
Key Created: 10:00
Expiration: 10:00 next day
```

After expiration, the system may treat the same key as new unless it maintains a separate permanent business constraint.

Important considerations:

* Choose a retention period appropriate to the operation.
* Keep records long enough for realistic retry windows.
* Document the expiration policy.
* Clean up expired records safely.
* Avoid reusing keys within the retention period.
* Consider the effect of delayed network retries.

For payments and orders, business-level uniqueness constraints may still be necessary after the idempotency record expires.

# 🗁 Business-Level Idempotency

An idempotency key protects a particular logical request.

However, some operations require business-level uniqueness independently of request keys.

For example, an order may only be paid once.

A payment database might enforce a unique relationship:

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id VARCHAR(100) NOT NULL UNIQUE,
    amount NUMERIC(12, 2) NOT NULL,
    status VARCHAR(30) NOT NULL
);
```

The unique constraint prevents multiple payment records for the same order.

This provides an additional layer of protection even if clients accidentally generate different idempotency keys.

Business constraints should be enforced at the appropriate persistence boundary rather than relying exclusively on client behavior.

# 🗁 Idempotency and PATCH

PATCH is not automatically idempotent.

Its behavior depends on the patch document and operation semantics.

Consider a request that sets a field:

```http
PATCH /api/v1/users/user-101
Content-Type: application/merge-patch+json
```

```json
{
  "status": "active"
}
```

Applying this same change repeatedly produces the same intended state.

However, consider a custom operation:

```json
{
  "operation": "increment",
  "field": "balance",
  "amount": 100
}
```

Repeating this operation increases the balance multiple times.

The operation is not idempotent.

When designing PATCH endpoints, understand whether repeated application produces the same intended state.

For operations that are not naturally idempotent, consider an idempotency key or a different resource-oriented design.

# 🗁 Optimistic Concurrency and Idempotency

Idempotency and optimistic concurrency solve different problems.

**Idempotency** protects against repeating the same logical operation.

**Optimistic concurrency** prevents an update from silently overwriting changes made by another client.

HTTP supports conditional requests through entity tags.

Example:

```http
GET /api/v1/documents/doc-101
```

Response:

```http
HTTP/1.1 200 OK
ETag: "version-5"
```

The client updates the resource using:

```http
PUT /api/v1/documents/doc-101
If-Match: "version-5"
Content-Type: application/json
```

If another client has already changed the resource, the entity tag no longer matches.

The server can respond:

```http
HTTP/1.1 412 Precondition Failed
```

Using `If-Match` helps prevent lost updates.

A request can be idempotent while still needing concurrency protection.

# 🗁 Testing Idempotency

Idempotency should be tested under normal conditions and failure scenarios.

Important test cases include:

**Repeated request**

Send the same request several times with the same key.

Verify that only one business operation occurs.

**Different request with the same key**

Reuse the key with a different payload.

Verify that the API rejects the request.

**Concurrent requests**

Send multiple requests simultaneously with the same key.

Verify that only one operation is executed.

**Timeout and retry**

Simulate a lost response after the operation succeeds.

Retry using the same key and verify that the previous result is returned.

**Server crash**

Simulate a process failure during operation execution.

Verify that the system can recover without duplicating the side effect.

**Expired key**

Test behavior after the configured retention period.

**Multiple server instances**

Send duplicate requests to different API instances.

Verify that shared storage and database constraints prevent duplicate processing.

# 🗁 Common Idempotency Mistakes

**Generating a new key for every retry**

A retry must reuse the key associated with the original logical operation.

**Using only in-memory storage**

An in-memory key registry is lost after a restart and is not shared across server instances.

**Checking the key without an atomic claim**

Concurrent requests may both observe an unused key and execute the operation.

**Ignoring request fingerprints**

The same key should not silently represent different operations.

**Assuming HTTP POST is always safe to retry**

POST is not inherently idempotent.

**Deleting idempotency records too early**

A delayed retry may arrive after the original record has disappeared.

**Storing the key without the result**

A retry should have a defined response behavior, not merely discover that a key exists.

**Ignoring external side effects**

A local database transaction cannot automatically roll back a successful payment-provider request.

**Confusing idempotency with exactly-once delivery**

Idempotency reduces duplicate effects but does not eliminate every distributed failure mode.

# 🗁 Practical Exercises

**Exercise: Identify idempotent operations**

Classify GET, PUT, DELETE, POST, and PATCH operations based on their actual intended effects.

**Exercise: Create an idempotent endpoint**

Build a user status update endpoint that safely handles repeated requests.

**Exercise: Implement idempotency keys**

Create a payment endpoint that requires an `Idempotency-Key` header.

**Exercise: Store idempotency records**

Create a database table that stores keys, request fingerprints, processing states, and response information.

**Exercise: Handle duplicate requests**

Send the same request repeatedly and verify that only one payment is created.

**Exercise: Test concurrent requests**

Send simultaneous requests with the same key and implement atomic key claiming.

**Exercise: Handle uncertain outcomes**

Simulate a timeout after an external payment provider successfully processes a payment.

Implement safe reconciliation and retry behavior.

**Exercise: Build an idempotent message consumer**

Process events using unique event identifiers and transactional deduplication.

**Exercise: Combine idempotency with optimistic concurrency**

Use `If-Match` and ETags to prevent concurrent updates from overwriting one another.

# 🗁 Key Takeaways

* Idempotency means repeating an operation produces the same intended effect as performing it once.
* GET, HEAD, OPTIONS, PUT, and DELETE are defined as idempotent HTTP methods.
* POST is not inherently idempotent.
* PATCH may or may not be idempotent depending on its operation semantics.
* Network failures can make clients uncertain about whether a request succeeded.
* Idempotency keys identify individual logical operations.
* Retries of the same operation must reuse the same key.
* Persistent storage and atomic concurrency controls are essential for distributed APIs.
* Request fingerprints prevent accidental reuse of keys with different payloads.
* External side effects require additional reliability and reconciliation mechanisms.
* Idempotent consumers help safely process duplicate messages.
* Idempotency, deduplication, and exactly-once processing are related but distinct concepts.
* Business-level database constraints provide additional protection against duplicate operations.
* Idempotency and optimistic concurrency solve different problems and can be used together.
