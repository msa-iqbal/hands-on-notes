# MongoDB Transaction Basics

MongoDB transactions allow multiple database operations to execute as a single logical unit of work.

A transaction groups operations so that they either commit together or are rolled back together.

Transactions are particularly useful when an application needs to maintain consistency across multiple documents or collections.

MongoDB supports atomic single-document operations by default. Multi-document transactions extend atomicity to operations involving multiple documents and collections.

# 🗁 Understanding Database Transactions

A transaction is a sequence of database operations treated as one logical operation.

Consider a banking application where money must be transferred between two accounts.

Account balances:

```javascript
{
  _id: "account-A",
  owner: "Alice",
  balance: 1000
}

{
  _id: "account-B",
  owner: "Bob",
  balance: 500
}
```

Alice transfers 200 to Bob.

The application must perform two operations:

* Subtract 200 from Alice's account.
* Add 200 to Bob's account.

Expected balances:

```javascript
{
  _id: "account-A",
  owner: "Alice",
  balance: 800
}

{
  _id: "account-B",
  owner: "Bob",
  balance: 700
}
```

Both operations must succeed together.

If the debit succeeds but the credit fails, the database must not leave the accounts in an inconsistent state.

A transaction provides this guarantee.

# 🗁 Why Transactions Are Important

Without a transaction, independent operations can produce inconsistent application data.

Consider:

```javascript
db.accounts.updateOne(
  {
    _id: "account-A"
  },
  {
    $inc: {
      balance: -200
    }
  }
);

db.accounts.updateOne(
  {
    _id: "account-B"
  },
  {
    $inc: {
      balance: 200
    }
  }
);
```

These are two independent database operations.

If the first operation succeeds and the second fails, the money is deducted from Alice's account without being credited to Bob's account.

A transaction groups both operations into one atomic unit.

# 🗁 ACID Properties

Database transactions are commonly described using four ACID properties.

| Property | Meaning |
| --- | --- |
| Atomicity | All operations commit together or are rolled back |
| Consistency | Transactions preserve database rules and invariants |
| Isolation | Concurrent transactions follow defined isolation guarantees |
| Durability | Committed changes survive failures according to write concern and deployment guarantees |

**Atomicity**

A transaction is all-or-nothing.

If an operation fails and the transaction is aborted, its changes are not committed.

**Consistency**

A transaction should preserve application and database invariants.

For example, a bank account should not have a negative balance if the application prohibits overdrafts.

Transactions do not automatically create business rules. The application and database constraints must enforce them.

**Isolation**

Concurrent transactions must not observe inconsistent intermediate transaction states.

MongoDB provides transaction isolation through its transaction and storage architecture.

**Durability**

Once a transaction is committed, its changes are persisted according to the configured write concern.

For important transactional operations, `w: "majority"` is commonly used.

# 🗁 Single-Document Atomicity

MongoDB guarantees atomicity for write operations on a single document.

This applies even when the operation modifies multiple fields.

Example:

```javascript
db.accounts.updateOne(
  {
    _id: "account-A",
    balance: {
      $gte: 200
    }
  },
  {
    $inc: {
      balance: -200,
      transactionCount: 1
    }
  }
);
```

The balance deduction and transaction counter update happen atomically within the same document.

If the filter does not match, no document is modified.

The balance condition also prevents the update from deducting more money than the available balance.

For many application workflows, designing documents around atomic single-document updates can eliminate the need for multi-document transactions.

# 🗁 Multi-Document Transactions

Multi-document transactions allow multiple operations to execute atomically across multiple documents.

MongoDB supports transactions across:

* Multiple documents in one collection.
* Multiple collections in one database.
* Multiple databases within a supported deployment.
* Sharded collections in supported deployments.

A transaction can include operations such as:

* `insertOne()`
* `updateOne()`
* `updateMany()`
* `deleteOne()`
* `deleteMany()`
* `replaceOne()`
* `findOne()`
* `find()`
* Aggregation operations subject to transaction restrictions.

Not every database command or aggregation stage is supported inside a transaction.

# 🗁 Transaction Requirements

Multi-document transactions require a supported MongoDB deployment.

**Replica Set**

Transactions are supported on replica sets.

A single-node replica set can be useful for local development and testing.

**Sharded Cluster**

Transactions are supported across sharded clusters in supported configurations.

**Standalone Server**

A standalone `mongod` deployment does not support multi-document transactions.

For local transaction development, configure MongoDB as a replica set rather than running it as a standalone server.

# 🗁 Transaction Lifecycle

A transaction generally follows this sequence:

* Start a session.
* Start a transaction.
* Execute database operations using the session.
* Commit the transaction if all operations succeed.
* Abort the transaction if an operation fails.
* End the session.

Conceptual workflow:

```text
Start Session
     |
     v
Start Transaction
     |
     v
Execute Operations
     |
     v
All Operations Successful?
     |
   +---+
   |   |
  Yes  No
   |   |
   v   v
Commit Abort
   |   |
   +---+
     |
     v
End Session
```

The transaction remains active until it is committed, aborted, or otherwise terminated by the server.

# 🗁 Basic Transaction Example in mongosh

MongoDB provides sessions through the database shell.

Start a session:

```javascript
const session = db.getMongo().startSession();
```

Select the database using the session:

```javascript
const sessionDb = session.getDatabase("bank");
```

Start a transaction:

```javascript
session.startTransaction();
```

Execute operations:

```javascript
sessionDb.accounts.updateOne(
  {
    _id: "account-A",
    balance: {
      $gte: 200
    }
  },
  {
    $inc: {
      balance: -200
    }
  }
);

sessionDb.accounts.updateOne(
  {
    _id: "account-B"
  },
  {
    $inc: {
      balance: 200
    }
  }
);
```

Commit the transaction:

```javascript
session.commitTransaction();
```

End the session:

```javascript
session.endSession();
```

All operations participating in the transaction must use the session.

If an operation fails, abort the transaction:

```javascript
session.abortTransaction();
```

Aborting discards the transaction's uncommitted changes.

# 🗁 Complete Transaction Example

The following example includes error handling.

```javascript
const session = db.getMongo().startSession();

const bankDb = session.getDatabase("bank");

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

  const debit = bankDb.accounts.updateOne(
    {
      _id: "account-A",
      balance: {
        $gte: 200
      }
    },
    {
      $inc: {
        balance: -200
      }
    }
  );

  if (debit.matchedCount !== 1) {
    throw new Error("Insufficient funds or account not found");
  }

  const credit = bankDb.accounts.updateOne(
    {
      _id: "account-B"
    },
    {
      $inc: {
        balance: 200
      }
    }
  );

  if (credit.matchedCount !== 1) {
    throw new Error("Recipient account not found");
  }

  session.commitTransaction();

  print("Transfer completed successfully");
} catch (error) {
  session.abortTransaction();

  print("Transfer failed: " + error.message);
} finally {
  session.endSession();
}
```

Important details:

* Both operations use the same session.
* The transaction uses snapshot read concern.
* Majority write concern is specified for the commit.
* The debit operation checks the available balance.
* The application verifies that both accounts exist.
* An error causes the transaction to abort.
* The session is ended in the `finally` block.

This example demonstrates transaction structure. Production applications should also implement retry handling for transient transaction errors and uncertain commit outcomes.

# 🗁 Transaction Options

MongoDB supports several transaction options.

```javascript
session.startTransaction({
  readConcern: {
    level: "snapshot"
  },
  writeConcern: {
    w: "majority"
  },
  readPreference: "primary",
  maxCommitTimeMS: 5000
});
```

| Option | Purpose |
| --- | --- |
| `readConcern` | Controls the consistency guarantees of reads |
| `writeConcern` | Controls acknowledgment and durability requirements |
| `readPreference` | Determines where transaction operations read |
| `maxCommitTimeMS` | Limits the time allowed for the commit operation |

Important considerations:

* Transactions use the primary for their operations.
* Snapshot read concern provides a consistent transaction snapshot.
* Majority write concern is commonly used for durable transaction commits.
* Transaction options can also be configured at the client or session level, subject to driver behavior.

# 🗁 Read Concern and Write Concern

Read concern and write concern control different aspects of database consistency.

**Read Concern**

Read concern determines the consistency guarantees for data returned by read operations.

Example:

```javascript
session.startTransaction({
  readConcern: {
    level: "snapshot"
  }
});
```

`"snapshot"` provides a consistent snapshot of data for the transaction.

**Write Concern**

Write concern determines how much acknowledgment is required for writes.

Example:

```javascript
session.startTransaction({
  writeConcern: {
    w: "majority"
  }
});
```

`"majority"` requires acknowledgment from a majority of voting members according to the replica set's write concern rules.

For transactions, write concern is applied at commit time. Do not specify independent write concern settings on individual operations inside the transaction.

# 🗁 Transaction Isolation

MongoDB transactions provide snapshot isolation.

A transaction reads from a consistent snapshot of data rather than seeing arbitrary intermediate changes from concurrent transactions.

Example:

Transaction A begins and reads an account balance.

Transaction B updates and commits the balance.

Transaction A continues reading from its transaction snapshot.

Its reads do not automatically switch to the latest committed state.

Snapshot isolation helps provide consistent reads, but it is not identical to serializable isolation.

Concurrent transactions can still encounter write conflicts, and application-level invariants may require additional design.

Transaction isolation levels and concurrency behavior are covered in the dedicated transaction topics later in this curriculum.

# 🗁 Write Conflicts

A write conflict occurs when concurrent operations attempt incompatible modifications to the same document.

Example:

Transaction A:

```javascript
sessionA.accounts.updateOne(
  {
    _id: "account-A"
  },
  {
    $inc: {
      balance: -100
    }
  }
);
```

Transaction B:

```javascript
sessionB.accounts.updateOne(
  {
    _id: "account-A"
  },
  {
    $inc: {
      balance: -200
    }
  }
);
```

If both transactions attempt conflicting writes, MongoDB may abort one transaction.

The application must be prepared to retry transactions when MongoDB reports a transient transaction error.

A transaction should not be assumed to succeed simply because it started successfully.

# 🗁 Transaction Errors

Two important transaction error labels are:

| Error label | Meaning |
| --- | --- |
| `TransientTransactionError` | A transaction encountered a transient error and may need to be retried |
| `UnknownTransactionCommitResult` | The commit result is uncertain and the commit may need to be retried |

These labels require different handling.

**TransientTransactionError**

The transaction should generally be retried from the beginning.

The application must execute the transaction's operations again within a new transaction attempt.

**UnknownTransactionCommitResult**

The application should retry the commit rather than blindly execute the entire transaction again.

The original commit may already have succeeded even though its result was not received.

The MongoDB drivers provide convenient transaction APIs that implement important parts of this retry behavior.

# 🗁 Transaction Limitations

Transactions provide strong consistency guarantees, but they introduce additional costs.

Important limitations and considerations include:

* Transactions consume server resources.
* Long-running transactions can increase storage-engine pressure.
* Transactions can encounter write conflicts.
* Transactions may be aborted when resource or execution limits are reached.
* Large transactions can increase replication and storage pressure.
* Transactions have restrictions on supported commands and aggregation stages.
* Transactions cannot make external API calls atomic with database changes.
* Transaction operations must use the same session.
* Transactions require supported replica set or sharded cluster deployments.

MongoDB also imposes transaction lifetime and resource limits. The default transaction lifetime is commonly 60 seconds, controlled by `transactionLifetimeLimitSeconds`, although deployment configuration and version can affect operational behavior.

Keep transactions short and focused.

# 🗁 Transaction vs Single-Document Atomicity

| Feature | Single-Document Operation | Multi-Document Transaction |
| --- | --- | --- |
| Atomicity scope | One document | Multiple documents |
| Multiple fields | Supported | Supported |
| Multiple documents | Not atomic as a group | Atomic as a transaction |
| Multiple collections | No | Yes, subject to deployment support |
| Resource overhead | Generally lower | Generally higher |
| Typical use | Embedded data updates | Cross-document consistency |

Prefer single-document atomic operations whenever the data model allows them.

Use transactions when multiple independent documents must change together.

# 🗁 When to Use Transactions

Transactions are appropriate when multiple database changes represent one indivisible business operation.

Examples include:

**Bank Transfers**

Debit one account and credit another.

**Order Processing**

Create an order, reserve inventory, and record payment information when these database changes must commit together.

**Inventory Management**

Update multiple inventory records as one logical operation.

**Financial Records**

Create related ledger entries that must remain consistent.

**Multi-Collection Workflows**

Update related documents in different collections while maintaining database-level atomicity.

However, not every multi-step business workflow requires a transaction.

For example, workflows involving external payment gateways, email delivery, or message brokers often require patterns such as the transactional outbox or saga rather than relying exclusively on a MongoDB transaction.

# 🗁 When to Avoid Transactions

Avoid transactions when a simpler data model or atomic document operation can provide the required consistency.

Examples:

* Updating several fields in one document.
* Adding an item to an embedded array.
* Incrementing a counter in one document.
* Updating an embedded order status.
* Reading independent documents that do not require a shared snapshot.

Excessive transaction usage can reduce throughput and complicate application logic.

# 🗁 Node.js Driver Transaction Example

The MongoDB Node.js driver supports transactions through `ClientSession`.

Example:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017/?replicaSet=rs0"
);

async function transferMoney() {
  await client.connect();

  const session = client.startSession();

  const db = client.db("bank");

  const accounts = db.collection("accounts");

  try {
    await session.withTransaction(
      async () => {
        const debit = await accounts.updateOne(
          {
            _id: "account-A",
            balance: {
              $gte: 200
            }
          },
          {
            $inc: {
              balance: -200
            }
          },
          {
            session
          }
        );

        if (debit.matchedCount !== 1) {
          throw new Error(
            "Insufficient funds or account not found"
          );
        }

        const credit = await accounts.updateOne(
          {
            _id: "account-B"
          },
          {
            $inc: {
              balance: 200
            }
          },
          {
            session
          }
        );

        if (credit.matchedCount !== 1) {
          throw new Error(
            "Recipient account not found"
          );
        }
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

    console.log("Transfer completed successfully");
  } catch (error) {
    console.error("Transfer failed:", error);
  } finally {
    await session.endSession();
    await client.close();
  }
}

transferMoney();
```

`withTransaction()` manages transaction execution and handles supported retry scenarios.

The callback may execute more than once when the driver retries a transaction.

Therefore:

* Avoid sending emails inside the callback.
* Avoid charging an external payment gateway inside the callback.
* Avoid performing non-idempotent external actions inside the callback.
* Keep database operations inside the transaction.
* Use separate mechanisms for coordinating external side effects.

# 🗁 Transaction Design Best Practices

**Keep Transactions Short**

Long transactions hold resources and increase the possibility of conflicts.

**Use Conditional Updates**

Apply business rules directly in update filters where possible.

Example:

```javascript
{
  _id: "account-A",
  balance: {
    $gte: 200
  }
}
```

This prevents invalid updates based on stale application-side checks.

**Prefer Document Modeling**

Embedding related data can reduce the need for multi-document transactions.

**Use Appropriate Write Concern**

Select durability guarantees according to business requirements.

**Handle Retryable Errors**

Implement transaction retry handling through supported driver APIs.

**Avoid External Side Effects**

A database transaction cannot roll back an email, payment request, or message already sent to another system.

**Avoid Unnecessary Operations**

Read and modify only the documents required by the transaction.

**Monitor Transaction Duration**

Investigate long-running transactions and frequent transaction aborts.

**Design for Idempotency**

Use transaction identifiers or other application-level safeguards when operations may be retried.

# 🗁 Practical Exercises

Create a banking database:

```javascript
use bank;

db.accounts.insertMany([
  {
    _id: "account-A",
    owner: "Alice",
    balance: 1000
  },
  {
    _id: "account-B",
    owner: "Bob",
    balance: 500
  },
  {
    _id: "account-C",
    owner: "Charlie",
    balance: 300
  }
]);
```

**Exercise: Basic Transaction**

* Start a session.
* Start a transaction.
* Deduct money from Alice's account.
* Add money to Bob's account.
* Commit the transaction.
* Verify both account balances.

**Exercise: Transaction Rollback**

* Start a transaction.
* Update Alice's account.
* Execute an operation that causes an application error.
* Abort the transaction.
* Verify that the original balance remains unchanged.

**Exercise: Conditional Debit**

* Attempt to withdraw more money than an account contains.
* Use a balance condition in the update filter.
* Detect whether the update matched a document.
* Abort the transaction when the debit cannot be performed.

**Exercise: Multi-Collection Transaction**

Create two collections:

```javascript
db.orders.insertOne({
  _id: "order-001",
  customer: "Alice",
  status: "pending"
});

db.inventory.insertOne({
  _id: "product-001",
  name: "Laptop",
  stock: 10
});
```

Build a transaction that:

* Creates an order.
* Decreases inventory.
* Updates the order status.
* Commits all changes together.
* Aborts if inventory is insufficient.

**Exercise: Node.js Transactions**

* Connect using the MongoDB Node.js driver.
* Create a session.
* Use `withTransaction()`.
* Implement a transfer between accounts.
* Handle application errors.
* Ensure the session is closed.

**Exercise: Transaction Failure Handling**

* Simulate a write conflict using concurrent transactions.
* Identify transaction error labels.
* Distinguish transient transaction errors from uncertain commit results.
* Implement appropriate retry behavior.

# 🗁 Knowledge Check

* What is a database transaction?
* What does atomicity mean?
* What are the four ACID properties?
* Why are single-document operations atomic in MongoDB?
* What is a multi-document transaction?
* Which MongoDB deployments support transactions?
* Why does a standalone MongoDB server not support multi-document transactions?
* What is the purpose of a session?
* What happens when a transaction is committed?
* What happens when a transaction is aborted?
* What is snapshot isolation?
* What causes a write conflict?
* What is the difference between `TransientTransactionError` and `UnknownTransactionCommitResult`?
* Why should transactions remain short?
* What is the purpose of `readConcern`?
* What is the purpose of `writeConcern`?
* Why should external API calls not be placed inside transaction retry callbacks?
* When should you prefer single-document atomicity?
* When is a multi-document transaction necessary?
* How does `withTransaction()` simplify transaction handling?

# 🗁 Key Takeaways

* MongoDB supports atomic single-document operations by default.
* Multi-document transactions provide atomicity across multiple documents and collections.
* Transactions follow the ACID principles.
* Transactions require a supported replica set or sharded cluster deployment.
* Sessions provide the context for transaction operations.
* All participating operations must use the same session.
* Transactions are committed or aborted as one logical unit.
* MongoDB transactions provide snapshot isolation.
* Write conflicts can cause transactions to abort.
* Transaction error labels determine appropriate retry behavior.
* Read concern and write concern control different consistency and durability guarantees.
* Transactions introduce additional resource and performance costs.
* Single-document atomicity should be preferred whenever practical.
* External side effects require separate coordination mechanisms.
* Short, focused, well-designed transactions improve reliability and performance.

# 🗁 Further Reading

* MongoDB Transactions: <https://www.mongodb.com/docs/manual/core/transactions/>
* Transactions and Sessions: <https://www.mongodb.com/docs/manual/core/transactions-in-applications/>
* Transaction Production Considerations: <https://www.mongodb.com/docs/manual/core/transactions-production-consideration/>
* Transaction Retry Behavior: <https://www.mongodb.com/docs/manual/core/transactions-in-applications/#transactions-retry>
* Read Concern: <https://www.mongodb.com/docs/manual/reference/read-concern/>
* Write Concern: <https://www.mongodb.com/docs/manual/reference/write-concern/>
* Node.js Driver Transactions: <https://www.mongodb.com/docs/drivers/node/current/crud/transactions/>
