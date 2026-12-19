# MongoDB Multi-Document Transactions

MongoDB multi-document transactions allow multiple database operations to execute as one atomic unit.

They ensure that changes across multiple documents and collections are committed together or aborted together.

MongoDB provides atomicity for individual document operations by default. Multi-document transactions extend this guarantee when an application needs to modify multiple documents as part of one logical operation.

This capability is especially useful in applications involving financial records, inventory management, order processing, and other workflows where related data must remain consistent.

# 🗁 Understanding Multi-Document Transactions

Consider an e-commerce application with three collections:

* `orders`
* `inventory`
* `payments`

When a customer places an order, the application might need to:

* Create an order document.
* Reduce the available product inventory.
* Create a payment record.
* Update the customer's purchase information.

These operations affect multiple documents and collections.

Without a transaction, some operations could succeed while others fail.

For example:

```text
Create Order       SUCCESS
Reduce Inventory   SUCCESS
Create Payment     FAILED
```

The database could now contain an order and reduced inventory without a corresponding payment record.

A multi-document transaction makes these changes atomic.

```text
Start Transaction
       |
       v
Create Order
       |
       v
Reduce Inventory
       |
       v
Create Payment
       |
       v
All Operations Successful?
       |
    +--+--+
    |     |
   Yes    No
    |     |
    v     v
 Commit  Abort
    |     |
    v     v
All Changes  No Changes
Committed    Committed
```

# 🗁 Single-Document vs Multi-Document Atomicity

MongoDB guarantees atomicity at the document level.

For example:

```javascript
db.products.updateOne(
  {
    _id: "product-001"
  },
  {
    $set: {
      price: 1200,
      status: "available"
    },
    $inc: {
      stock: -1
    }
  }
);
```

All modifications to the matched document occur atomically.

However, two separate updates are not automatically atomic as a group:

```javascript
db.orders.insertOne({
  _id: "order-001",
  status: "pending"
});

db.inventory.updateOne(
  {
    _id: "product-001"
  },
  {
    $inc: {
      stock: -1
    }
  }
);
```

If the order insertion succeeds but the inventory update fails, the database may contain inconsistent application data.

A transaction allows both operations to commit or abort together.

# 🗁 Transaction Requirements

MongoDB multi-document transactions require a supported deployment.

**Replica Set**

Transactions are supported on replica sets.

A single-node replica set is sufficient for local development and testing.

**Sharded Cluster**

Transactions can span multiple shards in supported sharded cluster deployments.

**Standalone Server**

Standalone MongoDB deployments do not support multi-document transactions.

For local development, configure MongoDB as a replica set.

# 🗁 Transaction Execution Flow

A multi-document transaction generally follows this lifecycle:

* Create a session.
* Start a transaction.
* Execute database operations using the session.
* Verify application-level conditions.
* Commit if all operations succeed.
* Abort if an operation fails.
* End the session.

Each operation must use the same session to participate in the transaction.

Example:

```javascript
const session = client.startSession();

try {
  session.startTransaction();

  await collectionA.insertOne(
    {
      name: "Example"
    },
    {
      session
    }
  );

  await collectionB.updateOne(
    {
      _id: "document-001"
    },
    {
      $set: {
        active: true
      }
    },
    {
      session
    }
  );

  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  await session.endSession();
}
```

# 🗁 Creating a Multi-Collection Transaction

Consider an e-commerce database.

Create the collections:

```javascript
use shop;

db.products.insertMany([
  {
    _id: "product-001",
    name: "Laptop",
    price: 1200,
    stock: 10
  },
  {
    _id: "product-002",
    name: "Mouse",
    price: 30,
    stock: 20
  }
]);
```

Create an empty orders collection:

```javascript
db.createCollection("orders");
```

Create an empty payments collection:

```javascript
db.createCollection("payments");
```

A customer purchases one laptop and two mice.

The application must:

* Create an order.
* Reduce laptop inventory by one.
* Reduce mouse inventory by two.
* Create a payment record.

All operations should succeed together.

# 🗁 Transaction Example in mongosh

Start a session:

```javascript
const session = db.getMongo().startSession();

const shopDb = session.getDatabase("shop");
```

Start a transaction:

```javascript
session.startTransaction({
  readConcern: {
    level: "snapshot"
  },
  writeConcern: {
    w: "majority"
  },
  readPreference: "primary"
});
```

Create an order:

```javascript
shopDb.orders.insertOne(
  {
    _id: "order-001",
    customerId: "customer-001",
    items: [
      {
        productId: "product-001",
        quantity: 1,
        price: 1200
      },
      {
        productId: "product-002",
        quantity: 2,
        price: 30
      }
    ],
    total: 1260,
    status: "confirmed"
  }
);
```

Reduce laptop inventory:

```javascript
const laptopUpdate = shopDb.products.updateOne(
  {
    _id: "product-001",
    stock: {
      $gte: 1
    }
  },
  {
    $inc: {
      stock: -1
    }
  }
);

if (laptopUpdate.matchedCount !== 1) {
  throw new Error("Laptop is unavailable");
}
```

Reduce mouse inventory:

```javascript
const mouseUpdate = shopDb.products.updateOne(
  {
    _id: "product-002",
    stock: {
      $gte: 2
    }
  },
  {
    $inc: {
      stock: -2
    }
  }
);

if (mouseUpdate.matchedCount !== 1) {
  throw new Error("Insufficient mouse inventory");
}
```

Create a payment record:

```javascript
shopDb.payments.insertOne({
  _id: "payment-001",
  orderId: "order-001",
  customerId: "customer-001",
  amount: 1260,
  status: "completed"
});
```

Commit the transaction:

```javascript
session.commitTransaction();
```

End the session:

```javascript
session.endSession();
```

In this example, the order, inventory updates, and payment record belong to one transaction.

If an operation fails, abort the transaction instead of committing partial changes.

# 🗁 Complete Transaction with Error Handling

The previous example demonstrates individual transaction operations.

A complete implementation should include error handling around the entire workflow.

```javascript
const session = db.getMongo().startSession();

const shopDb = session.getDatabase("shop");

try {
  session.startTransaction({
    readConcern: {
      level: "snapshot"
    },
    writeConcern: {
      w: "majority"
    },
    readPreference: "primary"
  });

  shopDb.orders.insertOne(
    {
      _id: "order-002",
      customerId: "customer-002",
      productId: "product-001",
      quantity: 1,
      total: 1200,
      status: "confirmed"
    }
  );

  const inventoryUpdate = shopDb.products.updateOne(
    {
      _id: "product-001",
      stock: {
        $gte: 1
      }
    },
    {
      $inc: {
        stock: -1
      }
    }
  );

  if (inventoryUpdate.matchedCount !== 1) {
    throw new Error("Product unavailable");
  }

  shopDb.payments.insertOne({
    _id: "payment-002",
    orderId: "order-002",
    amount: 1200,
    status: "completed"
  });

  session.commitTransaction();

  print("Order completed successfully");
} catch (error) {
  session.abortTransaction();

  print("Order failed: " + error.message);
} finally {
  session.endSession();
}
```

This example uses synchronous `mongosh` operations. For production applications, use a supported driver transaction API and its retry behavior.

# 🗁 Multi-Document Transactions in Node.js

The MongoDB Node.js driver provides transaction support through `ClientSession`.

The `withTransaction()` method simplifies transaction execution and handles supported retry scenarios.

Example:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017/?replicaSet=rs0"
);

async function createOrder() {
  await client.connect();

  const db = client.db("shop");

  const orders = db.collection("orders");
  const products = db.collection("products");
  const payments = db.collection("payments");

  const session = client.startSession();

  try {
    await session.withTransaction(
      async () => {
        const orderId = "order-003";

        await orders.insertOne(
          {
            _id: orderId,
            customerId: "customer-003",
            productId: "product-001",
            quantity: 1,
            total: 1200,
            status: "confirmed"
          },
          {
            session
          }
        );

        const inventoryUpdate = await products.updateOne(
          {
            _id: "product-001",
            stock: {
              $gte: 1
            }
          },
          {
            $inc: {
              stock: -1
            }
          },
          {
            session
          }
        );

        if (inventoryUpdate.matchedCount !== 1) {
          throw new Error("Product unavailable");
        }

        await payments.insertOne(
          {
            _id: "payment-003",
            orderId,
            customerId: "customer-003",
            amount: 1200,
            status: "completed"
          },
          {
            session
          }
        );
      },
      {
        readConcern: {
          level: "snapshot"
        },
        writeConcern: {
          w: "majority"
        },
        readPreference: "primary"
      }
    );

    console.log("Order completed successfully");
  } catch (error) {
    console.error("Order processing failed:", error);
  } finally {
    await session.endSession();
    await client.close();
  }
}

createOrder();
```

Important implementation details:

* Every participating operation receives the same session.
* The order, inventory update, and payment insertion are atomic as a transaction.
* A failed inventory condition throws an error.
* The transaction callback can be executed more than once during retries.
* External side effects should not be placed inside the retryable callback.
* The session is ended after the transaction workflow.

# 🗁 Conditional Updates Inside Transactions

A transaction does not automatically enforce business rules.

Applications must explicitly check whether operations satisfy their required conditions.

Consider an inventory document:

```javascript
{
  _id: "product-001",
  name: "Laptop",
  stock: 5
}
```

An application wants to purchase three laptops.

Use a conditional update:

```javascript
const result = await products.updateOne(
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
  },
  {
    session
  }
);
```

Check the result:

```javascript
if (result.matchedCount !== 1) {
  throw new Error("Insufficient inventory");
}
```

The conditional filter prevents the inventory from being reduced below the required threshold by this operation.

It also avoids relying solely on a previous application-side read that could become stale.

# 🗁 Transaction Rollback Across Collections

Consider a transaction that modifies three collections:

```text
orders
inventory
payments
```

Suppose the transaction executes:

```text
Insert Order       SUCCESS
Update Inventory   SUCCESS
Insert Payment     FAILED
```

The application aborts the transaction.

The resulting state is:

| Collection | Result |
| --- | --- |
| `orders` | Order insertion rolled back |
| `inventory` | Inventory update rolled back |
| `payments` | No payment inserted |

The database does not retain the successful operations from the aborted transaction.

This is the main advantage of multi-document atomicity.

# 🗁 Cross-Collection and Cross-Database Transactions

MongoDB transactions are not limited to one collection.

A transaction can modify multiple collections in the same database.

Supported deployments also allow transactions involving multiple databases.

Example:

```javascript
await session.withTransaction(async () => {
  await db.collection("orders").insertOne(
    {
      _id: "order-004",
      status: "confirmed"
    },
    {
      session
    }
  );

  await db.collection("inventory").updateOne(
    {
      _id: "product-001"
    },
    {
      $inc: {
        stock: -1
      }
    },
    {
      session
    }
  );

  await analyticsDb.collection("events").insertOne(
    {
      type: "order-created",
      orderId: "order-004"
    },
    {
      session
    }
  );
});
```

All operations use the same session.

The transaction can span databases on a supported deployment, but cross-shard transactions may have additional coordination costs.

A transaction cannot include operations against unrelated MongoDB clients or external database systems.

# 🗁 Transactions Across Shards

MongoDB supports distributed transactions across multiple shards in a sharded cluster.

A transaction may involve documents stored on different shards.

For example:

```text
Sharded Cluster
      |
      +----------------+
      |                |
      v                v
    Shard A          Shard B
      |                |
      v                v
   Orders           Inventory
      |                |
      +-------+--------+
              |
              v
       Distributed
        Transaction
              |
         +----+----+
         |         |
       Commit    Abort
```

Distributed transactions require coordination between participating shards.

This can introduce additional latency and resource overhead compared with transactions involving a single replica set or shard.

For performance-sensitive workloads, design shard keys and document relationships carefully to minimize cross-shard operations where practical.

# 🗁 Transaction Restrictions

Not every MongoDB operation is permitted inside a transaction.

Important restrictions include:

* Transactions cannot be executed on standalone deployments.
* Operations must use the same session.
* Operations against unsupported namespaces or command types may be restricted.
* Certain administrative commands cannot run inside transactions.
* Collection creation and other operations have deployment- and version-specific restrictions.
* Some aggregation stages, such as `$out` and `$merge`, cannot be used inside transactions.
* Transactions cannot include external database operations.
* Transactions are subject to lifetime, memory, and lock-related constraints.

Check the MongoDB documentation for restrictions that apply to the exact server version and deployment topology.

# 🗁 Transaction Performance Considerations

Transactions have additional overhead compared with independent single-document operations.

Important performance considerations include:

**Transaction Duration**

Keep transactions short to reduce resource pressure and the likelihood of conflicts.

**Number of Operations**

Avoid including unnecessary reads and writes.

**Document Size**

Large documents and large write sets can increase transaction resource consumption.

**Cross-Shard Coordination**

Transactions spanning multiple shards require additional coordination.

**Write Conflicts**

Concurrent modifications can cause transactions to abort and retry.

**Replication**

Transaction changes must be replicated according to the configured write concern.

**Indexing**

Ensure that transaction queries use appropriate indexes to avoid unnecessary collection scans.

**Concurrency**

High transaction contention can reduce throughput.

# 🗁 Transaction Error Handling

MongoDB transaction failures require careful handling.

Two important error labels are:

| Error label | Recommended handling |
| --- | --- |
| `TransientTransactionError` | Retry the entire transaction |
| `UnknownTransactionCommitResult` | Retry the commit operation |

These errors represent different situations.

A transient transaction error indicates that the transaction may be safely retried from the beginning.

An unknown commit result means the application does not know whether the commit succeeded.

The transaction may already have committed.

Do not blindly execute the business workflow again when the commit result is uncertain.

The Node.js driver's `withTransaction()` helper handles supported retry scenarios.

# 🗁 Transactions and External Services

A MongoDB transaction cannot make operations in external systems atomic.

Consider an order workflow involving:

* MongoDB.
* A payment gateway.
* An email service.
* A message broker.

If the application charges a payment gateway inside a transaction callback, MongoDB cannot reverse that charge when the transaction aborts.

Transaction callbacks can also execute more than once during retry handling.

This creates a risk of duplicate external actions.

A better architecture separates database transactions from external side effects.

Common patterns include:

* Transactional outbox.
* Saga pattern.
* Idempotency keys.
* Asynchronous event processing.
* Compensating actions.

For example, a transaction can create an order and an outbox event in MongoDB. A separate worker publishes the event to a message broker.

This ensures the database state and the event record are committed together.

# 🗁 Transaction vs Two-Phase Commit

These concepts are related but different.

**MongoDB Multi-Document Transaction**

MongoDB manages atomicity across supported documents, collections, databases, and shards within its transaction system.

**Two-Phase Commit Pattern**

Two-phase commit is a distributed coordination protocol used when multiple independent participants must agree on a commit decision.

It is commonly discussed in distributed systems and database architecture.

MongoDB's internal distributed transaction coordination should not be confused with an application implementing two-phase commit across unrelated services.

# 🗁 Practical Exercises

**Exercise: Basic Multi-Collection Transaction**

Create:

* `orders`
* `products`
* `payments`

Build a transaction that inserts an order, decreases product inventory, and creates a payment record.

Verify that all changes commit together.

**Exercise: Inventory Validation**

* Create a product with a stock quantity of five.
* Attempt to purchase six units.
* Use a conditional update.
* Abort when inventory is insufficient.
* Verify that no order or payment record was created.

**Exercise: Transaction Rollback**

* Start a transaction.
* Insert an order.
* Update inventory.
* Force an application error.
* Abort the transaction.
* Verify that all changes were rolled back.

**Exercise: Cross-Collection Transaction**

Create separate collections for customers, orders, and invoices.

Build a transaction that:

* Updates customer purchase information.
* Creates an order.
* Creates an invoice.
* Commits all changes together.

**Exercise: Node.js Transaction**

* Connect using the MongoDB Node.js driver.
* Start a session.
* Use `withTransaction()`.
* Execute operations across multiple collections.
* Handle application errors.
* End the session.

**Exercise: Concurrent Inventory Updates**

* Create an inventory document with limited stock.
* Run multiple purchase transactions concurrently.
* Observe write conflicts and transaction retries.
* Verify that inventory does not become negative.
* Ensure that unsuccessful purchases do not create committed orders.

**Exercise: Transactional Outbox**

* Create an `orders` collection.
* Create an `outbox` collection.
* Insert an order and its corresponding event in one transaction.
* Build a separate worker that reads pending events.
* Simulate event publishing.
* Mark successfully processed events.

# 🗁 Knowledge Check

* What is a multi-document transaction?
* How does it extend single-document atomicity?
* Why might an order workflow require a transaction?
* Can a transaction modify multiple collections?
* Can a transaction span multiple databases?
* Are transactions supported on standalone MongoDB deployments?
* Why must all transaction operations use the same session?
* What happens when a transaction is aborted?
* Why should conditional updates be used for inventory management?
* What is a distributed transaction?
* How do cross-shard transactions work conceptually?
* Why can cross-shard transactions introduce additional latency?
* Which aggregation stages are restricted inside transactions?
* What is a write conflict?
* How should transient transaction errors be handled?
* How should an unknown commit result be handled?
* Why should external API calls be excluded from transaction callbacks?
* What is the transactional outbox pattern?
* When should an application prefer a single-document update instead of a transaction?

# 🗁 Key Takeaways

* Multi-document transactions provide atomicity across multiple documents.
* Transactions can modify multiple collections and, in supported deployments, multiple databases.
* Transactions require a replica set or sharded cluster.
* Every participating operation must use the same session.
* Conditional updates help enforce application-level business rules.
* Aborting a transaction discards its uncommitted changes.
* MongoDB supports distributed transactions across shards.
* Cross-shard transactions introduce additional coordination costs.
* Transactions have restrictions and resource limits.
* Short transactions generally improve reliability and performance.
* Retry handling must distinguish transient transaction errors from uncertain commit outcomes.
* External side effects require separate distributed-systems patterns.
* Document modeling and single-document atomicity can often eliminate unnecessary transactions.

# 🗁 Further Reading

* MongoDB Transactions: <https://www.mongodb.com/docs/manual/core/transactions/>
* Transactions in Applications: <https://www.mongodb.com/docs/manual/core/transactions-in-applications/>
* Transaction Production Considerations: <https://www.mongodb.com/docs/manual/core/transactions-production-consideration/>
* Distributed Transactions: <https://www.mongodb.com/docs/manual/core/transactions-sharded-clusters/>
* Transaction Retry Behavior: <https://www.mongodb.com/docs/manual/core/transactions-in-applications/#transactions-retry>
* Node.js Driver Transactions: <https://www.mongodb.com/docs/drivers/node/current/crud/transactions/>
