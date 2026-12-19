# Idempotency

Idempotency is a property of an operation that allows it to be executed multiple times while producing the same intended final result as executing it once.

It is an important concept in backend engineering, distributed systems, APIs, database transactions, payment processing, and background job processing.

In distributed applications, operations may be repeated because of:

* Network timeouts.
* Client retries.
* Worker crashes.
* Duplicate message delivery.
* Queue redelivery.
* Scheduler failures.
* Concurrent requests.
* Uncertain execution results.

Without idempotency, repeated operations can produce unintended side effects.

For example, a payment request might charge a customer twice if the client retries after a timeout.

Idempotency helps applications safely handle repeated operations and build more reliable systems.

# 🗁 What Is Idempotency?

An operation is idempotent when executing it multiple times has the same intended effect as executing it once.

Consider an operation that sets a user's account status to `active`.

```typescript
async function activateAccount(userId: string) {
  await db.user.update({
    where: { id: userId },
    data: { status: "active" },
  });
}
```

Executing this operation once:

```text
Account Status: inactive
       |
       v
Activate Account
       |
       v
Account Status: active
```

Executing it multiple times:

```text
Activate Account
       |
       v
Account Status: active
       |
       v
Activate Account Again
       |
       v
Account Status: active
```

The final state remains the same.

This is an example of an idempotent state-setting operation.

# 🗁 Idempotency vs Non-Idempotency

Not every operation is idempotent.

Consider two different operations.

**Idempotent Operation**

Set a user's balance to a specific value.

```typescript
await db.account.update({
  where: { id: accountId },
  data: { balance: 1000 },
});
```

Repeating this operation sets the balance to the same value.

**Non-Idempotent Operation**

Increase a user's balance by a specific amount.

```typescript
await db.account.update({
  where: { id: accountId },
  data: {
    balance: {
      increment: 1000,
    },
  },
});
```

Repeating this operation increases the balance each time.

| Operation | Idempotent? | Reason |
| --- | --- | --- |
| Set account status to active | Yes | Repeated execution preserves the same state |
| Set a profile name to a value | Yes | The same value is assigned |
| Read a user record | Yes | No intended state change |
| Increment account balance | No | Each execution changes the balance |
| Append a transaction | No | Each execution creates another record |
| Send an email | Usually no | Each execution may send another email |
| Delete a resource | Often yes | Repeated deletion can preserve the intended final state |
| Create a payment | Usually no | Each execution may create another charge |

The actual behavior depends on the operation's implementation and side effects.

# 🗁 Why Idempotency Matters

Idempotency is particularly important in distributed systems because applications cannot always determine whether a remote operation succeeded.

Consider this scenario:

```text
Client
  |
  v
Send Payment Request
  |
  v
Payment Service
  |
  v
Payment Successfully Processed
  |
  v
Response Lost
  |
  v
Client Receives Timeout
  |
  v
Client Retries Request
```

The client knows that the response was not received, but it does not know whether the payment was processed.

Without idempotency, the retry might create a second payment.

With idempotency, the payment service recognizes that the request represents the same logical operation.

This helps prevent duplicate business effects.

# 🗁 Idempotency in HTTP Methods

HTTP defines different methods with different semantics.

Some HTTP methods are defined as idempotent.

| HTTP Method | Idempotent? | Typical Behavior |
| --- | --- | --- |
| GET | Yes | Retrieve a resource |
| HEAD | Yes | Retrieve response metadata |
| PUT | Yes | Replace a resource representation |
| DELETE | Yes | Remove a resource |
| OPTIONS | Yes | Retrieve communication options |
| TRACE | Yes | Diagnostic operation |
| POST | Not inherently | Process or create a resource |
| PATCH | Not necessarily | Partially modify a resource |

**GET**

Repeated GET requests should not produce additional intended server-side effects.

```http
GET /users/123
```

**PUT**

Repeatedly setting a resource to the same representation should produce the same intended state.

```http
PUT /users/123
Content-Type: application/json

{
  "name": "Alex",
  "status": "active"
}
```

**DELETE**

Repeatedly deleting the same resource should preserve the intended final state.

The server may return different status codes for the first and subsequent requests, but the intended effect remains the same.

**POST**

POST is not inherently idempotent.

```http
POST /payments

{
  "amount": 5000
}
```

Repeated requests may create multiple payments.

**PATCH**

PATCH is not necessarily idempotent.

For example:

```http
PATCH /accounts/123

{
  "balance": {
    "increment": 500
  }
}
```

Applying the same patch repeatedly changes the balance each time.

An application can design an idempotent POST or PATCH operation, but the method itself does not guarantee idempotency.

# 🗁 Idempotency Keys

An idempotency key is a unique identifier assigned to a logical operation.

The client sends the same key when retrying that operation.

The server uses the key to recognize repeated requests and avoid performing the same business operation again.

Example:

```http
POST /api/payments
Content-Type: application/json
Idempotency-Key: payment-order-123

{
  "orderId": "order-123",
  "amount": 5000,
  "currency": "BDT"
}
```

If the client retries the request, it sends the same idempotency key.

```http
POST /api/payments
Content-Type: application/json
Idempotency-Key: payment-order-123

{
  "orderId": "order-123",
  "amount": 5000,
  "currency": "BDT"
}
```

The server recognizes the existing operation and returns the previously stored result instead of creating another payment.

**Important:** A retry of the same logical operation must reuse its original key. A genuinely new operation must receive a new key.

# 🗁 Idempotency Key Lifecycle

A typical idempotency workflow looks like this:

```text
              Client Request
                    |
                    v
              Read Idempotency Key
                    |
                    v
             Key Already Exists?
                    |
             +------+------+
             |             |
             v             v
            Yes            No
             |             |
             v             v
       Check Existing   Reserve Key
          Result            |
             |              v
             |         Execute Operation
             |              |
             |         +----+----+
             |         |         |
             |         v         v
             |      Success    Failure
             |         |         |
             |         v         v
             |      Store      Apply Failure
             |      Result     Policy
             |         |
             +----+----+
                  |
                  v
             Return Response
```

A robust implementation should:

* Validate the idempotency key.
* Associate it with the authenticated client or account.
* Store a request fingerprint.
* Prevent concurrent duplicate execution.
* Persist the operation result.
* Define expiration rules.
* Handle failures consistently.

# 🗁 Idempotency Database Design

A database table can store idempotency records.

Example using PostgreSQL:

```sql
CREATE TABLE idempotency_keys (
    id UUID PRIMARY KEY,
    idempotency_key VARCHAR(255) NOT NULL,
    customer_id UUID NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(30) NOT NULL,
    response_status INTEGER,
    response_body JSONB,
    resource_id UUID,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,

    UNIQUE (customer_id, idempotency_key)
);
```

Possible statuses:

```text
processing
completed
failed
```

**idempotency_key**

Identifies a logical request.

**customer_id**

Scopes the key to an authenticated customer.

**request_hash**

Identifies the request parameters associated with the key.

**status**

Tracks the execution state.

**response_status**

Stores the HTTP response status.

**response_body**

Stores the result returned for subsequent duplicate requests.

**resource_id**

References the resource created by the operation.

**expires_at**

Defines when the idempotency record may be removed.

The unique constraint prevents multiple records with the same key within the same customer scope.

# 🗁 Request Fingerprinting

An idempotency key should be associated with the original request.

Otherwise, a client could accidentally reuse the same key for a different operation.

Example:

First request:

```json
{
  "orderId": "order-123",
  "amount": 5000
}
```

Second request:

```json
{
  "orderId": "order-456",
  "amount": 9000
}
```

Both requests use:

```text
Idempotency-Key: payment-request-123
```

The server should reject the second request because the same key represents a different operation.

A request fingerprint can be generated from canonicalized request data.

Example:

```typescript
import { createHash } from "node:crypto";

function createRequestHash(payload: unknown) {
  const serialized = JSON.stringify(payload);

  return createHash("sha256")
    .update(serialized)
    .digest("hex");
}
```

For production systems, canonicalize the request before hashing.

Ordinary `JSON.stringify()` does not guarantee identical serialization for logically equivalent objects with different property ordering.

The fingerprint should include all business-relevant request fields while excluding irrelevant or volatile metadata.

# 🗁 Implementing Idempotency in Node.js

Consider a payment API that accepts an idempotency key.

The following example illustrates the core database transaction pattern.

```typescript
import { createHash } from "node:crypto";

interface PaymentRequest {
  orderId: string;
  amount: number;
  currency: string;
}

function hashRequest(payload: PaymentRequest) {
  return createHash("sha256")
    .update(JSON.stringify(payload))
    .digest("hex");
}

async function createPayment(
  customerId: string,
  idempotencyKey: string,
  payload: PaymentRequest
) {
  const requestHash = hashRequest(payload);

  return db.transaction(async (tx) => {
    const existing = await tx.idempotencyKey.findUnique({
      where: {
        customerId_idempotencyKey: {
          customerId,
          idempotencyKey,
        },
      },
    });

    if (existing) {
      if (existing.requestHash !== requestHash) {
        throw new Error(
          "Idempotency key reused with different request"
        );
      }

      if (existing.status === "completed") {
        return existing.responseBody;
      }

      if (existing.status === "processing") {
        throw new Error(
          "Operation is already processing"
        );
      }

      throw new Error("Previous operation failed");
    }

    const record = await tx.idempotencyKey.create({
      data: {
        customerId,
        idempotencyKey,
        requestHash,
        status: "processing",
      },
    });

    const payment = await tx.payment.create({
      data: {
        customerId,
        orderId: payload.orderId,
        amount: payload.amount,
        currency: payload.currency,
      },
    });

    const result = {
      paymentId: payment.id,
      status: "created",
    };

    await tx.idempotencyKey.update({
      where: {
        id: record.id,
      },
      data: {
        status: "completed",
        responseBody: result,
        resourceId: payment.id,
      },
    });

    return result;
  });
}
```

This example assumes a transactional database and an ORM schema with the corresponding compound unique key.

It demonstrates atomic idempotency for database-local operations.

External payment providers require additional coordination because a database transaction cannot atomically commit an operation performed by a separate service.

# 🗁 Handling Concurrent Requests

One of the most important idempotency problems occurs when duplicate requests arrive simultaneously.

Example:

```text
Request A                  Request B
    |                          |
    v                          v
Check Key                  Check Key
    |                          |
    v                          v
Key Not Found              Key Not Found
    |                          |
    v                          v
Create Payment             Create Payment
    |                          |
    v                          v
Duplicate Payment          Duplicate Payment
```

A simple check-then-create implementation is not sufficient.

Both requests may check the database before either creates the idempotency record.

**Use a Unique Constraint**

A database-level unique constraint provides a concurrency-safe guarantee that only one record can exist for a given customer and key.

**Use Atomic Reservation**

Reserve the idempotency key before executing the operation.

**Handle Unique Constraint Conflicts**

When another request has already reserved the key, retrieve the existing record and follow its state.

**Use Transactions**

Keep database-local business changes and idempotency result updates in the same transaction whenever possible.

Application-level checks alone cannot reliably prevent concurrent duplicate execution.

# 🗁 Handling Processing States

A request may still be executing when another request with the same key arrives.

The application needs a defined response policy.

Example:

```text
First Request
     |
     v
Reserve Idempotency Key
     |
     v
Processing
     |
     +------------------+
     |                  |
     v                  v
Second Request      Operation
Arrives             Continues
     |                  |
     v                  v
Detect Processing   Complete
     |                  |
     v                  v
Return Conflict    Store Result
or Wait                  |
                         v
                    Future Retry
                    Returns Result
```

Possible policies:

**Return Conflict**

Return an HTTP conflict response when the original request is still processing.

**Wait for Completion**

Wait for the original operation to finish, then return its result.

**Return Accepted**

Return an HTTP 202 response indicating that the operation is still processing.

The correct policy depends on the API's response contract and expected execution time.

# 🗁 Idempotency with External Services

Database transactions cannot automatically guarantee exactly-once effects across external systems.

Consider payment processing:

```text
Application
    |
    v
Payment Provider
    |
    v
Charge Customer
    |
    v
Application Database
```

The payment provider may successfully charge the customer while the application fails before recording the result.

Retrying the operation without coordination could create another charge.

Useful techniques include:

* Send the same idempotency key to the payment provider.
* Persist the payment operation before initiating external processing.
* Store external provider transaction identifiers.
* Reconcile uncertain payment outcomes.
* Use webhooks to receive final operation status.
* Apply state transitions transactionally.

Example:

```typescript
await paymentProvider.createPayment({
  amount: 5000,
  currency: "BDT",
  idempotencyKey: `payment-${orderId}`,
});
```

The provider must explicitly support idempotency for this protection to work.

# 🗁 Idempotency in Background Jobs

Background jobs may execute multiple times because of retries or queue redelivery.

Example:

```text
Queue
  |
  v
Worker Starts
  |
  v
Process Job
  |
  v
Database Updated
  |
  v
Worker Crashes Before Acknowledgment
  |
  v
Queue Redelivers Job
  |
  v
Worker Processes Again
```

The business operation may already have succeeded even though the queue did not receive a successful acknowledgment.

An idempotent worker checks whether the logical operation has already been completed.

Example:

```typescript
async function processOrder(orderId: string) {
  const order = await db.order.findUnique({
    where: { id: orderId },
  });

  if (!order) {
    throw new Error("Order not found");
  }

  if (order.status === "completed") {
    return;
  }

  await db.order.update({
    where: { id: orderId },
    data: {
      status: "completed",
    },
  });
}
```

For concurrent workers, use transactional state transitions or conditional updates rather than relying only on an initial read.

# 🗁 Idempotency in Message Processing

Message queues often provide at-least-once delivery.

This means a consumer may receive the same message more than once.

A consumer can maintain a processed-message table.

Example:

```sql
CREATE TABLE processed_messages (
    message_id VARCHAR(255) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A transaction can record the message and apply the business update together.

Conceptual SQL:

```sql
BEGIN;

INSERT INTO processed_messages (message_id)
VALUES ('message-123')
ON CONFLICT DO NOTHING
RETURNING message_id;

-- Apply the business update only if the insert
-- returned a row.

COMMIT;
```

The consumer must check whether the insert succeeded before applying the business operation.

This ensures that a successfully processed message is not applied again by a later delivery.

For external side effects, additional idempotency and reconciliation mechanisms may still be necessary.

# 🗁 Idempotency and the Transactional Outbox

The transactional outbox pattern helps coordinate database changes with event publishing.

Consider an order service that must:

* Save an order.
* Publish an `OrderCreated` event.

Without coordination, the database update may succeed while event publishing fails.

The outbox pattern stores the event in the same database transaction as the business update.

```text
             Create Order
                  |
                  v
             Database
                  |
          +-------+-------+
          |               |
          v               v
       Save Order     Save Outbox Event
          |               |
          +-------+-------+
                  |
                  v
              Commit
                  |
                  v
           Outbox Publisher
                  |
                  v
              Message Queue
                  |
                  v
               Consumer
```

The publisher may publish the same event more than once if it crashes after publishing but before marking the event as delivered.

Consumers should therefore remain idempotent.

The outbox pattern improves reliable event publication, but it does not eliminate the need for duplicate-message handling.

# 🗁 Idempotency Retention and Expiration

Idempotency records consume storage.

Applications should define how long records remain available.

Example:

```text
Idempotency Key Created
        |
        v
Operation Completed
        |
        v
Store Result
        |
        v
Retention Period
        |
        v
Record Expires
        |
        v
Cleanup
```

Retention depends on:

* Business requirements.
* Client retry behavior.
* External provider policies.
* Financial reconciliation requirements.
* Storage constraints.
* Legal and audit requirements.

Do not expire an idempotency record while a legitimate retry could still arrive and cause a duplicate business operation.

For financial operations, retain durable transaction records independently of short-lived idempotency metadata.

# 🗁 Idempotency vs Exactly-Once Processing

Idempotency is closely related to delivery guarantees, but the concepts are different.

**Idempotency**

Repeated execution produces the same intended business effect.

**At-Least-Once Delivery**

A message or job is delivered one or more times until successfully acknowledged according to the system's delivery rules.

**At-Most-Once Delivery**

A message is delivered zero or one time, but it may be lost.

**Exactly-Once Processing**

An operation's intended effect is applied once within a defined system boundary.

Distributed systems cannot generally guarantee exactly-once execution across arbitrary external services simply by retrying or acknowledging messages.

A common practical design is:

* At-least-once delivery.
* Idempotent consumers.
* Durable operation records.
* Transactional updates.
* Deduplication.
* External reconciliation.

This approach provides effectively-once business effects within carefully defined boundaries.

# 🗁 Common Idempotency Problems

**Duplicate Side Effects**

Repeated execution sends multiple emails or creates multiple payments.

Solution:

Use idempotency keys, processed-operation records, and business-level uniqueness constraints.

**Concurrent Duplicate Requests**

Two requests execute before either stores an idempotency record.

Solution:

Use database uniqueness constraints and atomic reservation.

**Key Reuse with Different Payloads**

A client sends a different request with an existing key.

Solution:

Store and compare request fingerprints.

**Incomplete Processing Records**

A process crashes while an operation is marked as processing.

Solution:

Define recovery policies using leases, timeouts, reconciliation, and safe retries.

**Premature Key Expiration**

A record expires while a legitimate retry can still occur.

Solution:

Choose retention periods based on business requirements and retry windows.

**External Side Effects Without Coordination**

A payment or external API call succeeds while the application fails to save its result.

Solution:

Use provider-supported idempotency, durable operation state, and reconciliation.

**Assuming Every HTTP Method Is Idempotent**

A PATCH operation or application-specific DELETE endpoint may have non-idempotent side effects.

Solution:

Design and document actual operation semantics rather than relying only on HTTP method names.

# 🗁 Best Practices

* Design important business operations to be idempotent.
* Use stable idempotency keys for logical operations.
* Reuse the same key when retrying an operation.
* Generate a new key for a genuinely new operation.
* Scope keys to an authenticated user, customer, or tenant.
* Associate keys with request fingerprints.
* Enforce uniqueness at the database level.
* Handle concurrent duplicate requests atomically.
* Store operation results for subsequent retries.
* Define clear processing, completion, and failure states.
* Use transactions for database-local operations.
* Use provider-supported idempotency for external operations.
* Make queue consumers safe for duplicate message delivery.
* Combine deduplication with transactional updates.
* Define key retention and cleanup policies.
* Monitor duplicate requests and idempotency conflicts.
* Test retries, crashes, and concurrent execution.

# 🗁 Practical Exercise

Build an idempotent order and payment processing system using Node.js, TypeScript, PostgreSQL, Redis, and BullMQ.

**API Requirements**

Create endpoints for:

* Creating orders.
* Processing payments.
* Updating order status.
* Retrieving payment results.
* Retrying uncertain operations.

**Idempotency Requirements**

Implement:

* Idempotency key generation.
* Idempotency key validation.
* Request fingerprinting.
* Unique database constraints.
* Concurrent request handling.
* Stored response results.
* Key expiration.

**Background Processing Requirements**

Implement:

* Idempotent workers.
* Processed-message tracking.
* Duplicate job handling.
* Retry-safe database updates.
* Transactional outbox publishing.

**Payment Requirements**

Simulate a payment provider that supports idempotency.

Handle:

* Successful payment.
* Failed payment.
* Network timeout after successful payment.
* Duplicate payment requests.
* Concurrent payment requests.
* Uncertain payment outcomes.

**Failure Testing**

Simulate:

* Two identical requests arriving simultaneously.
* Reusing a key with a different payload.
* Worker crashes after a database update.
* Duplicate message delivery.
* External API timeout.
* Application restart during processing.
* Idempotency record expiration.

The goal is to ensure that repeated requests, retries, and duplicate message deliveries do not produce unintended duplicate business effects.

# 🗁 Knowledge Check

* What is idempotency?
* What makes an operation idempotent?
* What is the difference between idempotent and non-idempotent operations?
* Why is idempotency important in distributed systems?
* What happens when a payment succeeds but the response is lost?
* What is an idempotency key?
* Why should retries reuse the same idempotency key?
* Why should a new logical operation use a new key?
* What is request fingerprinting?
* Why should an idempotency key be associated with the request payload?
* Why are database unique constraints important?
* How can concurrent duplicate requests be handled?
* What is the purpose of a processing state?
* Why are database transactions important for idempotency?
* How does idempotency protect background jobs?
* Why do message consumers need deduplication?
* What is the transactional outbox pattern?
* How does idempotency differ from exactly-once delivery?
* What is at-least-once delivery?
* Why should idempotency records have a retention policy?
* How can external payment providers support idempotency?
* What is the purpose of reconciliation?
* Why is application-level check-then-create logic insufficient for concurrency safety?

# 🗁 Key Takeaways

* Idempotency allows repeated operations without unintended duplicate effects.
* It is essential for reliable retries and distributed processing.
* HTTP methods such as GET, PUT, and DELETE are defined as idempotent, while POST and PATCH are not inherently idempotent.
* Idempotency keys identify logical operations and help prevent duplicate processing.
* Request fingerprints prevent accidental key reuse with different payloads.
* Database constraints and transactions protect against concurrent duplicate execution.
* Background workers and message consumers should tolerate duplicate delivery.
* External services require their own idempotency or reconciliation mechanisms.
* The transactional outbox improves reliable event publishing but does not remove duplicate-delivery concerns.
* At-least-once delivery combined with idempotent processing is a practical reliability strategy.
* Retention policies must account for legitimate retry windows and business requirements.

# 🗁 Further Reading

* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [Stripe: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
* [AWS: Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
* [Microsoft: Idempotency Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
* [BullMQ Documentation](https://docs.bullmq.io/)
* [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Unique Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
* [Designing Data-Intensive Applications](https://dataintensive.net/)
