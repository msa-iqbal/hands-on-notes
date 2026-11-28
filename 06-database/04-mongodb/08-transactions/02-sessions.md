# MongoDB Sessions

MongoDB sessions provide a context for grouping database operations and managing their execution.

A session allows MongoDB to associate operations with a logical sequence of work. Sessions are particularly important for transactions, retryable writes, and consistent database interactions.

MongoDB uses logical sessions to track operations between clients and the database server.

Understanding sessions is essential for working with transactions and building reliable MongoDB applications.

# 🗁 What Is a MongoDB Session?

A MongoDB session is a logical context that groups related database operations.

It allows the database driver and server to coordinate operations that belong to the same client workflow.

A session can be used for:

* Multi-document transactions.
* Retryable writes.
* Causally consistent operations.
* Maintaining operation context.
* Coordinating related database reads and writes.

Example:

```javascript
const session = db.getMongo().startSession();
```

This creates a session in `mongosh`.

The session can then be used to execute database operations:

```javascript
const sessionDb = session.getDatabase("shop");

sessionDb.products.find({
  category: "electronics"
});
```

Finally, end the session:

```javascript
session.endSession();
```

# 🗁 Why Sessions Exist

Some database operations require more context than an individual request provides.

Consider an order-processing workflow:

* Create an order.
* Reduce product inventory.
* Create a payment record.
* Update the customer's order history.

These operations may need to participate in one transaction.

A session provides the context that connects these operations.

Without passing the same session to every participating operation, those operations will not automatically belong to the same transaction.

Sessions also support retryable writes and causal consistency, which help applications handle distributed database behavior.

# 🗁 Logical Sessions

MongoDB uses logical sessions to identify and track client operations.

A logical session has a unique identifier called `lsid`.

The session identifier allows MongoDB to associate operations with a particular session.

Conceptually:

```javascript
{
  lsid: {
    id: UUID("...")
  }
}
```

The actual session metadata is managed by MongoDB drivers and the server.

Applications generally do not need to construct or manage session identifiers manually.

# 🗁 Starting a Session

The exact API depends on the MongoDB environment.

**Using mongosh**

```javascript
const session = db.getMongo().startSession();
```

Select a database through the session:

```javascript
const sessionDb = session.getDatabase("shop");
```

Execute an operation:

```javascript
sessionDb.products.find({
  category: "electronics"
});
```

End the session:

```javascript
session.endSession();
```

**Using the Node.js Driver**

```javascript
const session = client.startSession();
```

The session belongs to the MongoDB client.

It can be passed to operations performed through collections associated with that client.

```javascript
const products = db.collection("products");

const result = await products.find(
  {
    category: "electronics"
  },
  {
    session
  }
).toArray();
```

# 🗁 Executing Operations with a Session

A session must be explicitly passed to an operation when that operation should participate in the session.

Example:

```javascript
const session = client.startSession();

try {
  const result = await db.collection("products").findOne(
    {
      sku: "LAPTOP-001"
    },
    {
      session
    }
  );

  console.log(result);
} finally {
  await session.endSession();
}
```

The `session` option associates the operation with the session.

Operations that do not receive the session are not automatically included in it.

This is especially important when executing transaction operations.

# 🗁 Session Lifecycle

A typical session lifecycle includes:

* Create a MongoDB client connection.
* Start a session.
* Execute operations using the session.
* Optionally start a transaction.
* Commit or abort the transaction.
* End the session.

Conceptual lifecycle:

```text
MongoDB Client
      |
      v
Start Session
      |
      v
Execute Operations
      |
      v
Transaction Required?
      |
   +--+--+
   |     |
  Yes    No
   |     |
   v     |
Start    |
Transaction
   |
   v
Execute Transaction Operations
   |
   v
Commit or Abort
   |
   +-----+
         |
         v
     End Session
```

A session should be ended when the application has finished using it.

# 🗁 Sessions and Transactions

Transactions run within sessions.

A session provides the context needed to associate multiple operations with one transaction.

Example:

```javascript
const session = client.startSession();

try {
  session.startTransaction();

  await db.collection("accounts").updateOne(
    {
      _id: "account-A"
    },
    {
      $inc: {
        balance: -100
      }
    },
    {
      session
    }
  );

  await db.collection("accounts").updateOne(
    {
      _id: "account-B"
    },
    {
      $inc: {
        balance: 100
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

Both updates use the same session.

Therefore, they participate in the same transaction.

If the transaction is aborted, neither update is committed.

# 🗁 Session Methods

Common session methods in the MongoDB Node.js driver include:

| Method | Purpose |
| --- | --- |
| `startSession()` | Creates a session through the MongoDB client |
| `startTransaction()` | Starts a transaction within a session |
| `commitTransaction()` | Commits the active transaction |
| `abortTransaction()` | Aborts the active transaction |
| `withTransaction()` | Executes a transaction callback with transaction management and retry handling |
| `endSession()` | Ends the session |

Example:

```javascript
const session = client.startSession();

session.startTransaction();

// Execute operations using the session.

await session.commitTransaction();

await session.endSession();
```

In production code, use `try`, `catch`, and `finally` to ensure that failures are handled and sessions are cleaned up.

# 🗁 Session Options

Sessions support options that control their behavior.

Example:

```javascript
const session = client.startSession({
  causalConsistency: true,
  defaultTransactionOptions: {
    readConcern: {
      level: "snapshot"
    },
    writeConcern: {
      w: "majority"
    },
    readPreference: "primary"
  }
});
```

Important options include:

| Option | Purpose |
| --- | --- |
| `causalConsistency` | Enables causal consistency for eligible session operations |
| `defaultTransactionOptions` | Defines default transaction settings for the session |
| `snapshot` | Configures snapshot session behavior where supported |

The exact options available depend on the driver and MongoDB version.

# 🗁 Causal Consistency

Causal consistency ensures that operations within a session respect certain causal relationships.

For example:

* A client inserts a document.
* The same client reads the document afterward.
* The read should reflect the preceding write according to the session's causal guarantees.

Causal consistency uses logical ordering information to preserve relationships between operations.

MongoDB sessions can provide causal consistency when the required conditions are met.

These include:

* Operations use the same session.
* The session has causal consistency enabled.
* The deployment and operation concerns support the required guarantees.
* Operations are executed in the required order.

Example:

```javascript
const session = client.startSession({
  causalConsistency: true
});

try {
  await db.collection("orders").insertOne(
    {
      _id: "order-100",
      status: "created"
    },
    {
      session
    }
  );

  const order = await db.collection("orders").findOne(
    {
      _id: "order-100"
    },
    {
      session
    }
  );

  console.log(order);
} finally {
  await session.endSession();
}
```

For the strongest causal consistency guarantees, MongoDB documents the use of majority read concern and majority write concern.

Causal consistency does not mean that every read automatically sees the latest write made by every client. Its guarantees apply to causally related operations.

# 🗁 Causal Consistency vs Snapshot Isolation

These concepts are related but serve different purposes.

| Feature | Causal Consistency | Snapshot Isolation |
| --- | --- | --- |
| Main purpose | Preserve causal ordering | Provide a consistent transaction snapshot |
| Typical scope | Session operations | Transaction |
| Main concern | Read-your-writes and causal ordering | Consistent view of data |
| Requires transaction | No | Used by transactions |
| Common use | Related reads and writes | Multi-document transactional workflows |

Causal consistency is useful when an application needs predictable ordering across related operations.

Snapshot isolation is useful when multiple operations must work against a consistent database snapshot.

# 🗁 Retryable Writes and Sessions

Retryable writes allow supported write operations to be retried safely after certain network or server errors.

MongoDB drivers use logical sessions and transaction numbers to identify retryable writes.

For example:

```javascript
await db.collection("products").updateOne(
  {
    sku: "LAPTOP-001"
  },
  {
    $inc: {
      stock: 1
    }
  }
);
```

When retryable writes are enabled and the operation is supported, the driver can retry the same logical write without applying it twice.

Important considerations:

* Retryable writes are enabled by default in modern drivers when supported by the deployment.
* They require a supported replica set or sharded cluster.
* They apply only to supported operations.
* A retry is not the same as issuing a new independent application request.
* Retryable writes do not replace application-level idempotency.

MongoDB uses session and transaction metadata to recognize retry attempts.

# 🗁 Sessions and Retryable Reads

MongoDB drivers also support retryable reads for eligible read operations.

If a supported read operation encounters certain network or server errors, the driver may retry it once.

Retryable reads and retryable writes are different mechanisms.

| Feature | Retryable Reads | Retryable Writes |
| --- | --- | --- |
| Purpose | Retry eligible read operations | Retry eligible write operations |
| Data modification | No | Yes |
| Session support | Uses logical sessions internally | Uses logical sessions internally |
| Retry behavior | Driver-managed | Driver-managed |
| Application idempotency | Usually not required for read-only operations | Still important for broader application workflows |

Not every read or write command is retryable.

The driver documentation defines the supported operations and retry conditions.

# 🗁 Session Consistency Example

Consider a user profile application.

A client updates a user's profile:

```javascript
await users.updateOne(
  {
    _id: "user-001"
  },
  {
    $set: {
      displayName: "Alex"
    }
  },
  {
    session
  }
);
```

The same session reads the updated profile:

```javascript
const user = await users.findOne(
  {
    _id: "user-001"
  },
  {
    session
  }
);
```

The session establishes a causal relationship between the write and the subsequent read.

This is useful when the application needs read-your-writes behavior.

# 🗁 Session Management in Node.js

A production application should manage sessions carefully.

Example:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017/?replicaSet=rs0"
);

async function updateUserProfile() {
  await client.connect();

  const db = client.db("application");

  const users = db.collection("users");

  const session = client.startSession({
    causalConsistency: true
  });

  try {
    await users.updateOne(
      {
        _id: "user-001"
      },
      {
        $set: {
          displayName: "Alex"
        }
      },
      {
        session
      }
    );

    const user = await users.findOne(
      {
        _id: "user-001"
      },
      {
        session
      }
    );

    console.log(user);
  } catch (error) {
    console.error("Database operation failed:", error);
  } finally {
    await session.endSession();
    await client.close();
  }
}

updateUserProfile();
```

This example demonstrates:

* Creating a client connection.
* Starting a session.
* Enabling causal consistency.
* Executing related operations.
* Passing the session explicitly.
* Cleaning up the session.

In a long-running application, the MongoDB client is usually shared across requests rather than created and closed for every operation.

Sessions should be created and ended according to the lifetime of the logical workflow.

# 🗁 Session Best Practices

**Always End Sessions**

Call `endSession()` when the application finishes using a session.

**Use One Session Per Logical Workflow**

Avoid sharing one active session concurrently across unrelated application workflows.

**Pass Sessions Explicitly**

Every operation that must participate in a transaction or session consistency relationship should receive the same session.

**Keep Transaction Sessions Short-Lived**

Long-running transactions can increase resource pressure and conflict probability.

**Avoid Concurrent Operations Within One Transaction**

Execute transaction operations sequentially unless the driver explicitly documents support for the intended concurrency pattern. Parallel operations on one transaction session are generally unsupported.

**Use Driver Transaction Helpers**

Prefer `withTransaction()` when appropriate because it handles important transaction lifecycle and retry behavior.

**Do Not Confuse Sessions with Connections**

A logical session represents operation context. It is not the same thing as a dedicated TCP connection.

**Avoid Unnecessary Session Creation**

Ordinary operations can often rely on driver-managed implicit sessions.

**Understand Retry Semantics**

Retryable writes and transaction retries are different mechanisms. Design application workflows accordingly.

# 🗁 Common Mistakes

**Forgetting to Pass the Session**

Incorrect:

```javascript
await users.updateOne(
  {
    _id: "user-001"
  },
  {
    $set: {
      active: false
    }
  }
);
```

Correct when the operation must participate in the transaction:

```javascript
await users.updateOne(
  {
    _id: "user-001"
  },
  {
    $set: {
      active: false
    }
  },
  {
    session
  }
);
```

**Forgetting to End the Session**

Not ending sessions can leave resources associated with unnecessary logical session state.

**Assuming a Session Is a Transaction**

A session can exist without an active transaction.

Transactions are started explicitly within a session.

**Sharing a Session Across Concurrent Workflows**

A session should not be treated as a general-purpose shared application context for unrelated requests.

**Confusing Retryable Writes with Transaction Retries**

Retryable writes retry eligible individual write operations. Transaction retry logic operates on transaction execution and commit behavior.

**Assuming Causal Consistency Means Global Consistency**

Causal consistency preserves ordering relationships within a session. It does not provide a globally serializable view of all concurrent clients.

# 🗁 Practical Exercises

**Exercise: Create a Session**

* Connect to MongoDB using `mongosh`.
* Start a session.
* Select a database through the session.
* Execute a query.
* End the session.

**Exercise: Session-Based Read**

* Create a `users` collection.
* Start a session.
* Query a user through that session.
* Compare the result with a query executed without explicitly passing the session.

**Exercise: Causal Consistency**

* Create a session with causal consistency enabled.
* Insert a document.
* Read the document using the same session.
* Observe the read-your-writes behavior.

**Exercise: Session and Transaction**

* Start a session.
* Start a transaction.
* Update two documents.
* Commit the transaction.
* Verify both updates.

**Exercise: Transaction Rollback**

* Start a session and transaction.
* Perform a valid update.
* Trigger an application error.
* Abort the transaction.
* Verify that the update was not committed.

**Exercise: Node.js Session Management**

* Connect using the MongoDB Node.js driver.
* Create a session.
* Execute multiple operations with the session.
* Handle errors.
* End the session in a `finally` block.

**Exercise: Retryable Writes**

* Enable retryable writes in the MongoDB connection configuration.
* Perform supported write operations.
* Study how drivers identify and retry eligible operations.
* Compare retryable writes with application-level retries.

# 🗁 Knowledge Check

* What is a MongoDB session?
* What is the purpose of a logical session?
* What is an `lsid`?
* How do you start a session in `mongosh`?
* How do you start a session using the Node.js driver?
* Why must the same session be passed to transaction operations?
* Can a session exist without a transaction?
* What does `endSession()` do?
* What is causal consistency?
* What is read-your-writes consistency?
* How does causal consistency differ from snapshot isolation?
* What are retryable writes?
* What are retryable reads?
* How do retryable writes differ from transaction retries?
* Is a logical session the same as a network connection?
* Why should sessions not be shared across unrelated concurrent workflows?
* Why should transaction operations generally be sequential?
* What are the benefits of using `withTransaction()`?
* Why should applications understand retry behavior?

# 🗁 Key Takeaways

* MongoDB sessions provide a logical context for related database operations.
* Logical sessions are identified using session identifiers such as `lsid`.
* Sessions are required for multi-document transactions.
* Sessions can support causal consistency and retryable operations.
* Operations must explicitly receive the session when they need to participate in it.
* A session does not automatically imply an active transaction.
* Causal consistency preserves causal ordering between related operations.
* Snapshot isolation provides a consistent transaction snapshot.
* Retryable reads and retryable writes are separate mechanisms.
* A logical session is not a dedicated network connection.
* Sessions should be managed according to application workflow lifetimes.
* Always end sessions when they are no longer needed.

# 🗁 Further Reading

* MongoDB Sessions: <https://www.mongodb.com/docs/manual/reference/method/Session/>
* Client Sessions: <https://www.mongodb.com/docs/manual/reference/server-sessions/>
* Causal Consistency: <https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/#causal-consistency>
* Retryable Writes: <https://www.mongodb.com/docs/manual/core/retryable-writes/>
* Retryable Reads: <https://www.mongodb.com/docs/manual/core/retryable-reads/>
* Node.js Driver Sessions: <https://www.mongodb.com/docs/drivers/node/current/fundamentals/transactions/>
