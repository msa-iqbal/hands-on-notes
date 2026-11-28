# MongoDB Transaction Patterns

MongoDB transaction patterns describe practical ways to design, organize, and execute transactional operations in an application.

Transactions provide atomicity across multiple documents, but using them effectively requires careful application architecture.

A good transaction design balances data consistency, performance, concurrency, and operational complexity.

MongoDB applications commonly combine transactions with document modeling, conditional updates, idempotency, retry handling, and distributed-systems patterns.

# 🗁 Why Transaction Patterns Matter

A transaction guarantees that participating database operations commit or abort together.

However, a transaction alone does not solve every application consistency problem.

Consider an order-processing workflow:

```text
Customer Places Order
        |
        v
Validate Inventory
        |
        v
Create Order
        |
        v
Process Payment
        |
        v
Send Confirmation
        |
        v
Update Order Status
```

This workflow involves several operations, some inside MongoDB and others in external services.

A MongoDB transaction can coordinate database changes, but it cannot automatically roll back a payment gateway request or an email already sent.

Transaction patterns help determine:

* Which operations belong in a transaction.
* How to enforce business invariants.
* How to handle failures.
* How to retry safely.
* How to coordinate external services.
* How to reduce transaction overhead.

# 🗁 Single-Document Atomicity Pattern

The simplest transaction pattern is to design documents so that related updates can happen atomically within one document.

MongoDB guarantees atomicity for individual document writes.

Consider an order document:

```javascript
{
  _id: "order-001",
  customerId: "customer-001",
  status: "pending",
  items: [
    {
      productId: "product-001",
      quantity: 2,
      price: 500
    }
  ],
  total: 1000,
  paymentStatus: "unpaid"
}
```

Suppose the application needs to mark the order as paid.

Instead of modifying multiple documents, update the order:

```javascript
db.orders.updateOne(
  {
    _id: "order-001",
    status: "pending"
  },
  {
    $set: {
      status: "confirmed",
      paymentStatus: "paid"
    }
  }
);
```

Both fields are updated atomically.

This pattern is useful when related information can reasonably be embedded in one document.

**Advantages:**

* Lower operational overhead.
* Simple implementation.
* Atomic updates without explicit transactions.
* Reduced coordination between documents.

**Limitations:**

* Documents must remain within MongoDB's BSON document size limit.
* Large or frequently changing embedded arrays can become expensive.
* Shared information may be duplicated.
* Some relationships naturally require separate documents.

# 🗁 Embed Related Data Pattern

Embedding is a data-modeling technique that stores related information inside the same document.

Consider a shopping order with embedded line items:

```javascript
{
  _id: "order-002",
  customerId: "customer-002",
  items: [
    {
      productId: "product-001",
      name: "Laptop",
      quantity: 1,
      price: 1200
    },
    {
      productId: "product-002",
      name: "Mouse",
      quantity: 2,
      price: 30
    }
  ],
  total: 1260,
  status: "pending"
}
```

The order and its line items are stored together.

Updating the order and its embedded items can be performed through one atomic document operation.

Example:

```javascript
db.orders.updateOne(
  {
    _id: "order-002"
  },
  {
    $set: {
      status: "confirmed"
    },
    $push: {
      items: {
        productId: "product-003",
        name: "Keyboard",
        quantity: 1,
        price: 50
      }
    }
  }
);
```

Embedding is particularly useful for data that:

* Belongs to one parent document.
* Is usually read together.
* Has a manageable size.
* Does not require independent lifecycle management.

Embedding does not eliminate the need for transactions when the same business operation must also modify separate inventory or payment documents.

# 🗁 Conditional Update Pattern

Conditional updates combine validation and modification into one atomic operation.

This prevents an application from relying exclusively on a previous read that might become outdated.

Consider inventory:

```javascript
{
  _id: "product-001",
  name: "Laptop",
  stock: 10
}
```

An application wants to sell three laptops.

Use a conditional update:

```javascript
const result = db.products.updateOne(
  {
    _id: "product-001",
    stock: {
      $gte: 3
    }
  },
  {
    $inc: {
      stock: -3
    }
  }
);
```

Check the result:

```javascript
if (result.matchedCount !== 1) {
  throw new Error("Insufficient inventory");
}
```

The filter ensures that the update only matches when sufficient stock is available.

The stock check and decrement happen as one atomic document operation.

This pattern is useful for:

* Inventory reservations.
* Account balance checks.
* Seat reservations.
* Limited-capacity registrations.
* Counter updates.
* State transitions.

# 🗁 State Transition Pattern

A state transition changes a document from one valid application state to another.

For example, an order may move through these states:

```text
pending
   |
   v
confirmed
   |
   v
shipped
   |
   v
delivered
```

Not every transition should be permitted.

An order should not move from `delivered` back to `pending` through an ordinary shipping update.

Use the current state in the update filter:

```javascript
const result = db.orders.updateOne(
  {
    _id: "order-003",
    status: "confirmed"
  },
  {
    $set: {
      status: "shipped",
      shippedAt: new Date()
    }
  }
);
```

Only a confirmed order can be changed to shipped by this operation.

Check whether the transition occurred:

```javascript
if (result.matchedCount !== 1) {
  throw new Error("Invalid order state transition");
}
```

This pattern protects state transitions from conflicting concurrent updates.

# 🗁 Optimistic Concurrency Pattern

Optimistic concurrency assumes conflicts are relatively uncommon.

The application reads a document and later updates it only if its version has not changed.

Consider:

```javascript
{
  _id: "document-001",
  title: "MongoDB Notes",
  version: 3
}
```

The application reads version `3`.

When saving changes, it includes that version in the update filter:

```javascript
const result = db.documents.updateOne(
  {
    _id: "document-001",
    version: 3
  },
  {
    $set: {
      title: "Advanced MongoDB Notes"
    },
    $inc: {
      version: 1
    }
  }
);
```

If another process has already modified the document and increased its version, the filter will not match.

The application can detect the conflict:

```javascript
if (result.matchedCount !== 1) {
  throw new Error("Document was modified by another operation");
}
```

This prevents a stale update from silently overwriting a newer version.

**Common use cases:**

* Editing user profiles.
* Updating configuration documents.
* Managing product information.
* Collaborative applications.
* Workflow state management.

For a single-document update, this pattern can provide concurrency protection without a multi-document transaction.

# 🗁 Multi-Document Transaction Pattern

Use a multi-document transaction when several documents must change together.

Consider a money transfer between two accounts.

```javascript
{
  _id: "account-A",
  balance: 1000
}
```

```javascript
{
  _id: "account-B",
  balance: 500
}
```

The application must debit one account and credit another.

Node.js example:

```javascript
async function transferMoney(
  client,
  fromAccount,
  toAccount,
  amount
) {
  if (amount <= 0) {
    throw new Error("Transfer amount must be positive");
  }

  const db = client.db("bank");

  const accounts = db.collection("accounts");

  const session = client.startSession();

  try {
    await session.withTransaction(async () => {
      const debit = await accounts.updateOne(
        {
          _id: fromAccount,
          balance: {
            $gte: amount
          }
        },
        {
          $inc: {
            balance: -amount
          }
        },
        {
          session
        }
      );

      if (debit.matchedCount !== 1) {
        throw new Error("Insufficient funds or account not found");
      }

      const credit = await accounts.updateOne(
        {
          _id: toAccount
        },
        {
          $inc: {
            balance: amount
          }
        },
        {
          session
        }
      );

      if (credit.matchedCount !== 1) {
        throw new Error("Recipient account not found");
      }
    });

    return {
      success: true
    };
  } finally {
    await session.endSession();
  }
}
```

Both account updates commit together.

If either operation fails, the transaction is aborted.

This pattern is appropriate when a business invariant spans multiple documents.

For example:

\[
\text{Total money before transfer}
=

\text{Total money after transfer}
\]

The application must also consider transaction retries, duplicate transfer requests, and idempotency.

# 🗁 Idempotency Pattern

Idempotency means that repeating the same logical request does not produce additional unintended effects.

This is particularly important for financial operations and transaction retries.

Consider a client that sends a payment request.

The server processes the request, but the network connection fails before the client receives the response.

The client cannot know whether the payment succeeded.

If the client sends the request again without protection, the application might create a duplicate payment.

An idempotency key identifies the logical request.

Example request:

```javascript
{
  idempotencyKey: "transfer-request-001",
  fromAccount: "account-A",
  toAccount: "account-B",
  amount: 200
}
```

A unique index prevents duplicate request records:

```javascript
db.transfers.createIndex(
  {
    idempotencyKey: 1
  },
  {
    unique: true
  }
);
```

The transaction can create the transfer record and modify the accounts together.

Node.js example:

```javascript
async function createTransfer(
  client,
  request
) {
  const db = client.db("bank");

  const transfers = db.collection("transfers");
  const accounts = db.collection("accounts");

  const session = client.startSession();

  try {
    return await session.withTransaction(async () => {
      const existing = await transfers.findOne(
        {
          idempotencyKey: request.idempotencyKey
        },
        {
          session
        }
      );

      if (existing) {
        return existing;
      }

      const debit = await accounts.updateOne(
        {
          _id: request.fromAccount,
          balance: {
            $gte: request.amount
          }
        },
        {
          $inc: {
            balance: -request.amount
          }
        },
        {
          session
        }
      );

      if (debit.matchedCount !== 1) {
        throw new Error("Insufficient funds");
      }

      const credit = await accounts.updateOne(
        {
          _id: request.toAccount
        },
        {
          $inc: {
            balance: request.amount
          }
        },
        {
          session
        }
      );

      if (credit.matchedCount !== 1) {
        throw new Error("Recipient account not found");
      }

      const transfer = {
        idempotencyKey: request.idempotencyKey,
        fromAccount: request.fromAccount,
        toAccount: request.toAccount,
        amount: request.amount,
        status: "completed",
        createdAt: new Date()
      };

      await transfers.insertOne(
        transfer,
        {
          session
        }
      );

      return transfer;
    });
  } finally {
    await session.endSession();
  }
}
```

The unique index is essential because concurrent requests can both initially observe that no transfer record exists.

One request may encounter a duplicate-key error when inserting the idempotency record.

Production code should handle that outcome and retrieve the existing result where appropriate.

Also validate that a reused idempotency key has the same request parameters. Do not return an unrelated previous result merely because the key matches.

# 🗁 Transactional Outbox Pattern

The transactional outbox pattern coordinates database changes with asynchronous event publishing.

A common problem occurs when an application updates MongoDB and then publishes an event to a message broker.

Consider:

```text
Create Order in MongoDB
          |
          v
Publish Order Event
          |
          v
Message Broker
```

Two failure scenarios are possible:

* The order is committed, but event publishing fails.
* The event is published, but the database transaction fails.

This can cause inconsistent system state.

The transactional outbox pattern solves the database-side consistency problem by storing the event in MongoDB within the same transaction as the business update.

Example collections:

`orders`:

```javascript
{
  _id: "order-005",
  customerId: "customer-005",
  status: "confirmed",
  total: 1500
}
```

`outbox`:

```javascript
{
  _id: "event-005",
  type: "order.created",
  aggregateId: "order-005",
  payload: {
    orderId: "order-005",
    total: 1500
  },
  status: "pending",
  createdAt: new Date()
}
```

Create both documents in one transaction:

```javascript
await session.withTransaction(async () => {
  await db.collection("orders").insertOne(
    {
      _id: "order-005",
      customerId: "customer-005",
      status: "confirmed",
      total: 1500
    },
    {
      session
    }
  );

  await db.collection("outbox").insertOne(
    {
      _id: "event-005",
      type: "order.created",
      aggregateId: "order-005",
      payload: {
        orderId: "order-005",
        total: 1500
      },
      status: "pending",
      createdAt: new Date()
    },
    {
      session
    }
  );
});
```

A separate worker reads pending events:

```javascript
const events = await db.collection("outbox")
  .find({
    status: "pending"
  })
  .sort({
    createdAt: 1
  })
  .limit(100)
  .toArray();
```

The worker publishes each event to the message broker.

After successful publishing, it marks the event as processed:

```javascript
await db.collection("outbox").updateOne(
  {
    _id: "event-005",
    status: "pending"
  },
  {
    $set: {
      status: "published",
      publishedAt: new Date()
    }
  }
);
```

In production, multiple workers need safe event claiming or leasing, retry handling, and recovery of abandoned work.

The worker may publish an event more than once if it crashes after publishing but before recording success.

Therefore, consumers should be idempotent.

**Advantages:**

* Business data and event records commit together.
* Failed event publishing can be retried.
* External publishing is separated from database transactions.
* The architecture supports asynchronous processing.

**Limitations:**

* Events may be delivered more than once.
* A background worker is required.
* Event ordering and duplicate handling need explicit design.
* The outbox requires cleanup and monitoring.

# 🗁 Saga Pattern

The saga pattern manages long-running business workflows across multiple independent services.

A saga consists of a sequence of local transactions.

Each step commits independently.

If a later step fails, the application executes compensating actions to reverse or mitigate previous business effects.

Consider an order workflow:

```text
Create Order
     |
     v
Reserve Inventory
     |
     v
Charge Payment
     |
     v
Arrange Shipping
     |
     v
Complete Order
```

If payment fails after inventory reservation, the application may release the reserved inventory.

This release is a compensating action.

Example:

| Forward operation | Compensating action |
| --- | --- |
| Create order | Cancel order |
| Reserve inventory | Release inventory |
| Charge payment | Refund payment |
| Arrange shipment | Cancel shipment |

A saga is not one large ACID transaction.

Each service controls its own local transaction.

The compensating action is a new business operation, not a database rollback.

**Choreography**

Services communicate through events.

Each service reacts to events and publishes subsequent events.

**Orchestration**

A central coordinator decides which operation should execute next.

Sagas are useful for distributed workflows involving services that cannot participate in one MongoDB transaction.

# 🗁 Reservation Pattern

The reservation pattern temporarily holds a resource before confirming a business operation.

This is useful for:

* Product inventory.
* Hotel rooms.
* Airline seats.
* Event tickets.
* Appointment slots.

Consider inventory:

```javascript
{
  _id: "product-001",
  availableStock: 10,
  reservedStock: 0
}
```

A customer requests three units.

Use a conditional update:

```javascript
db.products.updateOne(
  {
    _id: "product-001",
    availableStock: {
      $gte: 3
    }
  },
  {
    $inc: {
      availableStock: -3,
      reservedStock: 3
    }
  }
);
```

Create a reservation record:

```javascript
{
  _id: "reservation-001",
  productId: "product-001",
  quantity: 3,
  status: "reserved",
  expiresAt: new Date(
    Date.now() + 15 * 60 * 1000
  )
}
```

When the customer completes payment, confirm the reservation.

If payment fails or the reservation expires, release the reserved stock.

The inventory update and reservation record should be committed together in a transaction when they are stored in separate documents and must remain consistent.

A background worker can identify expired reservations and release them.

# 🗁 Lease and Lock Pattern

A lease is a temporary ownership claim on a resource.

It is useful for coordinating background workers and distributed application processes.

Example lock document:

```javascript
{
  _id: "job-001",
  owner: "worker-01",
  expiresAt: new Date("2026-11-24T10:30:00Z")
}
```

A worker can attempt to acquire a lease using an atomic conditional update.

```javascript
const now = new Date();

const lease = await db.collection("locks").findOneAndUpdate(
  {
    _id: "job-001",
    $or: [
      {
        expiresAt: {
          $lte: now
        }
      },
      {
        expiresAt: {
          $exists: false
        }
      }
    ]
  },
  {
    $set: {
      owner: "worker-01",
      expiresAt: new Date(
        now.getTime() + 30000
      )
    }
  },
  {
    returnDocument: "after"
  }
);
```

A successful result indicates that the worker acquired the lease.

In production, lease designs should also include:

* Unique ownership tokens.
* Lease renewal.
* Expiration handling.
* Clock and timing considerations.
* Fencing tokens to prevent stale owners from performing writes.
* Recovery when a worker crashes.

A lease is not automatically a complete distributed locking system.

# 🗁 Compare-and-Set Pattern

Compare-and-set updates a document only when its current value matches an expected value.

This is useful for preventing lost updates and coordinating state transitions.

Example:

```javascript
const result = await db.collection("jobs").updateOne(
  {
    _id: "job-001",
    status: "pending"
  },
  {
    $set: {
      status: "processing",
      workerId: "worker-01"
    }
  }
);
```

Only one competing worker can successfully change the job from `pending` to `processing` through this operation.

Check the result:

```javascript
if (result.matchedCount !== 1) {
  console.log("Job is no longer available");
}
```

This pattern uses single-document atomicity and often avoids the need for a multi-document transaction.

# 🗁 Bulk Operations vs Transactions

Bulk operations group multiple write requests into one database command.

Example:

```javascript
await db.collection("products").bulkWrite([
  {
    updateOne: {
      filter: {
        _id: "product-001"
      },
      update: {
        $inc: {
          stock: -1
        }
      }
    }
  },
  {
    updateOne: {
      filter: {
        _id: "product-002"
      },
      update: {
        $inc: {
          stock: -2
        }
      }
    }
  }
]);
```

Bulk operations can reduce network round trips and improve write efficiency.

However, a bulk write is not automatically atomic as a group.

| Feature | Bulk Write | Transaction |
| --- | --- | --- |
| Groups operations | Yes | Yes |
| Reduces round trips | Often | Depends on execution |
| Atomic across documents | No, not by default | Yes |
| Supports rollback as a group | No | Yes |
| Typical purpose | Efficient batch writes | Cross-document consistency |

Bulk writes can also be executed inside transactions when supported.

# 🗁 Choosing the Right Pattern

Different consistency requirements call for different patterns.

| Requirement | Recommended pattern |
| --- | --- |
| Update related fields in one document | Single-document atomicity |
| Store parent and child data together | Embedded documents |
| Prevent negative inventory | Conditional update |
| Enforce valid workflow transitions | State transition |
| Detect stale updates | Optimistic concurrency |
| Update multiple documents atomically | Multi-document transaction |
| Prevent duplicate requests | Idempotency |
| Publish events reliably | Transactional outbox |
| Coordinate multiple independent services | Saga |
| Temporarily hold inventory or seats | Reservation |
| Coordinate worker ownership | Lease |
| Claim a job once | Compare-and-set |
| Perform efficient independent writes | Bulk operations |

The correct choice depends on the business invariant, data model, and failure behavior.

# 🗁 Transaction Design Best Practices

**Prefer Single-Document Atomicity**

Use document modeling and atomic update operators whenever they satisfy the consistency requirements.

**Keep Transactions Short**

Long-running transactions consume resources and increase conflict probability.

**Use Conditional Filters**

Validate business conditions as part of the write operation.

**Create Appropriate Indexes**

Ensure transactional queries and uniqueness checks use suitable indexes.

**Use Idempotency for Retriable Workflows**

Protect against duplicate application requests.

**Avoid External Side Effects Inside Transactions**

Do not send emails, publish messages, or charge external payment services inside retryable transaction callbacks.

**Handle Unknown Commit Results**

A network failure during commit does not necessarily mean the transaction failed.

**Design for Concurrency**

Use conditional updates, version fields, unique indexes, and appropriate transaction boundaries.

**Monitor Transaction Performance**

Track transaction duration, aborts, write conflicts, and resource consumption.

**Use Outbox and Saga Patterns When Necessary**

Do not attempt to extend a MongoDB transaction across unrelated services.

# 🗁 Common Transaction Design Mistakes

**Using Transactions for Every Operation**

Single-document updates are usually simpler and more efficient.

**Checking Conditions Before the Transaction Only**

Application-side checks can become stale before the write occurs.

Use conditional update filters to enforce important conditions.

**Assuming Bulk Writes Are Atomic**

Bulk operations do not provide group-level atomicity by default.

**Ignoring Duplicate Requests**

Network retries and client resubmissions can create duplicate business operations.

**Sending External Requests in Retryable Callbacks**

Transaction callbacks can execute more than once.

External actions may therefore be duplicated.

**Ignoring Unknown Commit Results**

The application may incorrectly repeat a business operation that already committed.

**Using Transactions Instead of Proper Data Modeling**

Poorly modeled documents can create unnecessary cross-document dependencies.

**Ignoring Compensation Logic**

Distributed workflows need explicit recovery and compensation strategies.

# 🗁 Practical Exercises

**Exercise: Single-Document Order Update**

* Create an order document with embedded line items.
* Update its status and payment status atomically.
* Verify that both fields change together.

**Exercise: Conditional Inventory Update**

* Create an inventory document.
* Attempt to purchase a specified quantity.
* Reject the update when stock is insufficient.
* Test concurrent purchase requests.

**Exercise: Optimistic Concurrency**

* Add a `version` field to a document.
* Read its current version.
* Update only when the expected version matches.
* Simulate two clients modifying the same document.
* Detect the stale update.

**Exercise: Idempotent Transfer**

* Create a transfers collection.
* Add a unique idempotency key index.
* Implement a money transfer transaction.
* Submit the same request more than once.
* Ensure the transfer is not applied twice.

**Exercise: Transactional Outbox**

* Create an order and outbox event in one transaction.
* Build a background worker.
* Publish pending events.
* Handle duplicate event delivery.
* Mark events as processed.

**Exercise: Saga Workflow**

Build an order-processing workflow involving:

* Order creation.
* Inventory reservation.
* Payment processing.
* Shipping arrangement.

Implement compensating actions for failed steps.

**Exercise: Reservation System**

* Reserve product inventory.
* Store an expiration timestamp.
* Confirm successful reservations.
* Release expired reservations.
* Prevent two customers from reserving unavailable stock.

**Exercise: Worker Lease**

* Create a jobs collection.
* Implement atomic lease acquisition.
* Add lease expiration.
* Implement lease renewal.
* Simulate a worker crash.
* Recover expired jobs.

# 🗁 Knowledge Check

* What is a transaction pattern?
* Why should single-document atomicity be preferred when practical?
* How does embedding related data reduce transaction requirements?
* What is a conditional update?
* How can a conditional update prevent overselling?
* What is a state transition pattern?
* What is optimistic concurrency?
* How does version-based concurrency control work?
* What is idempotency?
* Why are idempotency keys useful in payment workflows?
* How can a unique index protect idempotency records?
* What is the transactional outbox pattern?
* Why are outbox events stored in the same transaction as business data?
* Why can an outbox event be delivered more than once?
* What is the saga pattern?
* What is a compensating action?
* How does a reservation pattern work?
* What is a lease?
* How does compare-and-set differ from a multi-document transaction?
* Why are bulk writes not automatically atomic as a group?
* When should an application use a multi-document transaction?
* Why should external side effects be kept outside retryable transaction callbacks?

# 🗁 Key Takeaways

* Transaction patterns help maintain application consistency without unnecessary complexity.
* Single-document atomicity is often the most efficient consistency mechanism.
* Embedding related data can reduce the need for multi-document transactions.
* Conditional updates enforce business rules during writes.
* State transitions prevent invalid workflow changes.
* Optimistic concurrency detects stale updates.
* Multi-document transactions protect invariants spanning multiple documents.
* Idempotency prevents duplicate business effects.
* The transactional outbox coordinates database commits with asynchronous event publishing.
* Sagas coordinate long-running workflows across independent services.
* Reservations manage temporary resource allocation.
* Leases coordinate distributed workers.
* Compare-and-set operations can prevent conflicting state changes.
* Bulk writes improve write efficiency but do not automatically provide group-level atomicity.
* Good transaction design considers failures, retries, concurrency, and performance.

# 🗁 Further Reading

* MongoDB Transactions: <https://www.mongodb.com/docs/manual/core/transactions/>
* MongoDB Data Modeling: <https://www.mongodb.com/docs/manual/data-modeling/>
* Atomicity and Transactions: <https://www.mongodb.com/docs/manual/core/write-operations-atomicity/>
* Retryable Writes: <https://www.mongodb.com/docs/manual/core/retryable-writes/>
* Node.js Driver Transactions: <https://www.mongodb.com/docs/drivers/node/current/crud/transactions/>
* Transaction Production Considerations: <https://www.mongodb.com/docs/manual/core/transactions-production-consideration/>
* Transactional Outbox Pattern: <https://microservices.io/patterns/data/transactional-outbox.html>
* Saga Pattern: <https://microservices.io/patterns/data/saga.html>
