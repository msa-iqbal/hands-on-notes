# MongoDB Delete Documents

Deleting documents is the process of permanently removing records from a MongoDB collection.

MongoDB provides several methods for deleting documents:

* `deleteOne()` — deletes one matching document.
* `deleteMany()` — deletes all matching documents.
* `findOneAndDelete()` — finds and deletes one matching document while returning the deleted document.

Document deletion is commonly used for:

* Removing user accounts.
* Deleting products from catalogs.
* Removing completed or expired records.
* Cleaning up temporary data.
* Managing application records.
* Implementing data-retention policies.

# 🗁 Understanding Delete Operations

MongoDB delete operations use a filter to identify the documents that should be removed.

Basic syntax:

```javascript
db.collection.deleteOne(
  filter,
  options
);
```

Example:

```javascript
db.users.deleteOne({
  name: "Alice"
});
```

This removes one document matching the specified condition.

Unlike update operations, delete operations do not require an update expression.

# 🗁 Preparing Sample Data

Create a sample collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    city: "Dhaka",
    active: true
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    city: "Sylhet",
    active: true
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22,
    city: "Dhaka",
    active: false
  },
  {
    name: "David",
    email: "david@example.com",
    age: 28,
    city: "Chittagong",
    active: false
  }
]);
```

Inspect the collection:

```javascript
db.users.find();
```

The following examples use this collection.

# 🗁 deleteOne()

The `deleteOne()` method deletes the first document matching the specified filter.

Syntax:

```javascript
db.collection.deleteOne(
  filter,
  options
);
```

Example:

```javascript
db.users.deleteOne({
  name: "Alice"
});
```

This deletes one document whose `name` is `"Alice"`.

Example result:

```javascript
{
  acknowledged: true,
  deletedCount: 1
}
```

The `deletedCount` property indicates how many documents were deleted.

If no document matches the filter:

```javascript
{
  acknowledged: true,
  deletedCount: 0
}
```

**Important Characteristics**

* Deletes at most one matching document.
* Does not delete every matching document.
* Returns a deletion count rather than the deleted document.
* If multiple documents match, do not assume which one is selected unless selection is explicitly controlled.

For predictable selection, use a unique filter or `findOneAndDelete()` with a sort option where supported.

# 🗁 deleteMany()

The `deleteMany()` method deletes every document matching the specified filter.

Syntax:

```javascript
db.collection.deleteMany(
  filter,
  options
);
```

Example:

```javascript
db.users.deleteMany({
  active: false
});
```

This deletes all inactive users.

Example result:

```javascript
{
  acknowledged: true,
  deletedCount: 2
}
```

Delete documents matching multiple conditions:

```javascript
db.users.deleteMany({
  city: "Dhaka",
  age: {
    $lt: 25
  }
});
```

MongoDB applies an implicit logical AND between different fields in the filter.

Delete documents using `$in`:

```javascript
db.users.deleteMany({
  city: {
    $in: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

Delete documents older than a specific date:

```javascript
db.logs.deleteMany({
  createdAt: {
    $lt: new Date("2025-01-01")
  }
});
```

**Important Characteristics**

* Deletes all documents matching the filter.
* Returns the number of deleted documents.
* Does not provide atomicity across the entire set of deleted documents.
* Other operations can observe the individual document deletions.

# 🗁 Deleting All Documents

An empty filter `{}` matches every document in a collection.

Example:

```javascript
db.users.deleteMany({});
```

This removes all documents from the `users` collection.

However, the collection itself remains.

After deletion:

```javascript
db.users.find();
```

The query returns no documents.

The collection's indexes and collection configuration remain intact.

**Important:** An empty filter is not a harmless default. Always verify the intended deletion scope before executing it.

# 🗁 findOneAndDelete()

The `findOneAndDelete()` method finds and deletes one matching document, then returns the deleted document by default.

Syntax:

```javascript
db.collection.findOneAndDelete(
  filter,
  options
);
```

Example:

```javascript
const deletedUser = db.users.findOneAndDelete({
  name: "Alice"
});

printjson(deletedUser);
```

The returned document contains the data that was deleted.

This is useful when an application needs the deleted record for:

* Audit logging.
* Event publishing.
* Returning information to a client.
* Recording deletion history.
* Triggering related application workflows.

**Sorting Before Deletion**

When multiple documents match, sorting can determine which document is deleted.

```javascript
db.orders.findOneAndDelete(
  {
    status: "completed"
  },
  {
    sort: {
      createdAt: 1,
      _id: 1
    }
  }
);
```

This selects the oldest matching completed order, using `_id` as a tie-breaker.

`findOneAndDelete()` performs the selection and deletion atomically at the single-document level.

# 🗁 Deleting Documents with Query Filters

MongoDB supports query operators in delete filters.

**Comparison Operators**

Delete users younger than 18:

```javascript
db.users.deleteMany({
  age: {
    $lt: 18
  }
});
```

Delete users with age greater than or equal to 60:

```javascript
db.users.deleteMany({
  age: {
    $gte: 60
  }
});
```

**Logical Operators**

Delete users who are inactive or younger than 18:

```javascript
db.users.deleteMany({
  $or: [
    {
      active: false
    },
    {
      age: {
        $lt: 18
      }
    }
  ]
});
```

**Existence Operators**

Delete documents without an email field:

```javascript
db.users.deleteMany({
  email: {
    $exists: false
  }
});
```

**Array Operators**

Delete products containing a discontinued category:

```javascript
db.products.deleteMany({
  categories: "discontinued"
});
```

Delete documents containing an array element matching multiple conditions:

```javascript
db.orders.deleteMany({
  items: {
    $elemMatch: {
      status: "cancelled",
      quantity: {
        $gt: 0
      }
    }
  }
});
```

# 🗁 Deleting Nested Documents

MongoDB supports dot notation for matching nested fields.

Consider:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

Delete users whose address city is Dhaka:

```javascript
db.users.deleteMany({
  "address.city": "Dhaka"
});
```

Dot notation allows filters to inspect nested fields without requiring an exact embedded-document match.

# 🗁 Delete Operations with Node.js Driver

The MongoDB Node.js driver provides methods corresponding to the MongoDB shell operations.

**deleteOne()**

```javascript
const result = await db
  .collection("users")
  .deleteOne({
    email: "alice@example.com"
  });

console.log(result.deletedCount);
```

**deleteMany()**

```javascript
const result = await db
  .collection("users")
  .deleteMany({
    active: false
  });

console.log(result.deletedCount);
```

**findOneAndDelete()**

```javascript
const deletedUser = await db
  .collection("users")
  .findOneAndDelete(
    {
      email: "alice@example.com"
    }
  );

console.log(deletedUser);
```

The returned value is the deleted document or `null` when no document matches. Exact driver behavior and return conventions should be checked against the installed driver version.

# 🗁 Building a Delete API Endpoint

Consider an Express endpoint that deletes a user by MongoDB ObjectId.

```javascript
app.delete("/users/:id", async (req, res) => {
  try {
    const { ObjectId } = require("mongodb");

    if (!ObjectId.isValid(req.params.id)) {
      return res.status(400).json({
        message: "Invalid user ID"
      });
    }

    const result = await db
      .collection("users")
      .deleteOne({
        _id: new ObjectId(req.params.id)
      });

    if (result.deletedCount === 0) {
      return res.status(404).json({
        message: "User not found"
      });
    }

    return res.status(200).json({
      message: "User deleted successfully"
    });
  } catch (error) {
    return res.status(500).json({
      message: "Unable to delete user"
    });
  }
});
```

This endpoint demonstrates:

* Validating the document identifier.
* Converting the identifier into an ObjectId.
* Deleting the intended document.
* Checking `deletedCount`.
* Returning an appropriate HTTP response.

For a production application, also consider authorization, audit logging, and whether the business requirements call for soft deletion instead of permanent deletion.

# 🗁 Hard Delete vs Soft Delete

There are two common approaches to removing records from an application.

**Hard Delete**

Hard deletion permanently removes the document from the collection.

```javascript
db.users.deleteOne({
  _id: ObjectId("...")
});
```

Characteristics:

* The document is physically removed from the collection's logical data.
* Normal queries cannot retrieve the deleted document.
* Recovery requires an appropriate backup, retained history, or another recovery mechanism.
* Associated application references may need cleanup or special handling.

**Soft Delete**

Soft deletion marks a document as deleted without removing it.

Example:

```javascript
db.users.updateOne(
  {
    _id: ObjectId("...")
  },
  {
    $set: {
      deleted: true,
      deletedAt: new Date()
    }
  }
);
```

Normal queries can exclude deleted records:

```javascript
db.users.find({
  deleted: {
    $ne: true
  }
});
```

Restore a soft-deleted document:

```javascript
db.users.updateOne(
  {
    _id: ObjectId("...")
  },
  {
    $set: {
      deleted: false
    },
    $unset: {
      deletedAt: ""
    }
  }
);
```

**Comparison**

| Feature | Hard Delete | Soft Delete |
| --- | --- | --- |
| Removes document | Yes | No |
| Easily reversible | No | Yes |
| Retains record history | No | Yes, if retained |
| Requires query filtering | No | Usually |
| Storage usage | Reduced over time | Retained until cleanup |
| Typical use | Permanent removal | Recoverable deletion |

Soft deletion is useful for user accounts, orders, business records, and applications requiring an audit trail.

However, soft deletion is an application-level convention. MongoDB does not automatically exclude soft-deleted documents from queries.

# 🗁 Deleting Documents and Indexes

When a document is deleted, MongoDB also removes its corresponding entries from the collection's indexes.

For example, if a collection has indexes on `email` and `username`, deleting a document removes the associated index entries.

Inspect collection indexes:

```javascript
db.users.getIndexes();
```

A deleted document's indexed values no longer participate in index searches.

**Unique Index Consideration**

Consider a unique email index:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    unique: true
  }
);
```

After deleting a user, another document can use the same email value, provided no other document violates the unique constraint.

For soft deletion, the original document still exists. Its unique indexed values therefore remain reserved unless the index design explicitly accounts for deleted records.

One possible approach is a partial unique index:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    unique: true,
    partialFilterExpression: {
      deleted: {
        $ne: true
      }
    }
  }
);
```

This enforces email uniqueness among documents matching the partial filter.

# 🗁 Delete Options

Delete methods support options that influence how an operation is executed.

| Option | Description |
| --- | --- |
| `collation` | Defines language-specific string comparison behavior. |
| `hint` | Specifies an index to use where supported. |
| `writeConcern` | Controls the requested write acknowledgment level. |
| `comment` | Adds a comment for monitoring and diagnostics. |

Example:

```javascript
db.users.deleteMany(
  {
    status: "expired"
  },
  {
    writeConcern: {
      w: "majority"
    },
    comment: "Remove expired user records"
  }
);
```

Options vary by method and MongoDB version.

# 🗁 Atomicity and Transactions

MongoDB delete operations are atomic at the single-document level.

A single document is either deleted or not deleted as a result of the operation.

However, `deleteMany()` does not guarantee that all matching documents are deleted as one atomic operation.

If an application needs to delete multiple related documents as one atomic unit, use a transaction.

Example:

```javascript
const session = client.startSession();

try {
  await session.withTransaction(async () => {
    await db.collection("orders").deleteMany(
      {
        userId: "user-123"
      },
      {
        session
      }
    );

    await db.collection("notifications").deleteMany(
      {
        userId: "user-123"
      },
      {
        session
      }
    );

    await db.collection("users").deleteOne(
      {
        _id: "user-123"
      },
      {
        session
      }
    );
  });
} finally {
  await session.endSession();
}
```

This example demonstrates transactional deletion across multiple collections.

The example uses a string identifier for illustration; production code must use the actual BSON type and identifier format defined by the application.

Transactions require an appropriate MongoDB deployment configuration, such as a replica set or sharded cluster.

# 🗁 Deletion Performance

Deleting large numbers of documents can affect database performance.

Consider these practices:

**Use Indexes for Delete Filters**

If a delete filter frequently targets a field, an appropriate index can reduce the number of documents MongoDB needs to examine.

Example:

```javascript
db.logs.createIndex({
  status: 1
});
```

Delete matching documents:

```javascript
db.logs.deleteMany({
  status: "expired"
});
```

**Inspect the Query Plan**

Use `explain()` to inspect how MongoDB executes a delete operation.

```javascript
db.users.explain("executionStats").deleteMany({
  active: false
});
```

Inspect relevant information such as:

* Index selection.
* Documents examined.
* Keys examined.
* Execution stages.
* Query efficiency.

**Delete Large Datasets in Batches**

For very large collections, deleting everything in one operation can create substantial load.

A controlled batch process can reduce the size of individual operations.

Example:

```javascript
const batchSize = 1000;

while (true) {
  const ids = db.logs
    .find({
      status: "expired"
    })
    .sort({
      _id: 1
    })
    .limit(batchSize)
    .project({
      _id: 1
    })
    .toArray()
    .map(document => document._id);

  if (ids.length === 0) {
    break;
  }

  db.logs.deleteMany({
    _id: {
      $in: ids
    }
  });
}
```

This mongosh example selects a bounded batch of identifiers and deletes those documents.

For a production cleanup process, consider concurrent writes, batch delays, retry behavior, and whether the deletion criteria can change while the job runs.

**Consider TTL Indexes for Expiring Data**

MongoDB provides TTL indexes for automatically removing documents after a configured period.

Example:

```javascript
db.sessions.createIndex(
  {
    expiresAt: 1
  },
  {
    expireAfterSeconds: 0
  }
);
```

Documents with an `expiresAt` date become eligible for automatic deletion when that date passes.

TTL deletion is performed asynchronously by a background process. It is not an exact-time scheduling mechanism.

# 🗁 Common Delete Mistakes

**Using an Empty Filter Accidentally**

```javascript
db.users.deleteMany({});
```

This deletes every document in the collection.

**Using deleteOne() When All Matches Must Be Removed**

`deleteOne()` deletes only one matching document. Use `deleteMany()` when all matching documents must be removed.

**Assuming deleteMany() Is Atomic**

The operation does not make the entire group of deletions atomic. Use a transaction when multiple document changes must succeed or fail together.

**Confusing Document Deletion with Collection Deletion**

```javascript
db.users.deleteMany({});
```

Removes documents but preserves the collection.

```javascript
db.users.drop();
```

Removes the collection itself, including its indexes.

**Ignoring deletedCount**

A successful operation can delete zero documents if the filter matches nothing.

Check the result:

```javascript
const result = db.users.deleteOne({
  email: "alice@example.com"
});

if (result.deletedCount === 0) {
  print("No matching document was deleted");
}
```

**Expecting Soft-Deleted Documents to Disappear Automatically**

Soft deletion only changes application data. Every relevant query must account for the deletion flag unless the application uses another consistent filtering mechanism.

**Assuming TTL Deletion Happens Immediately**

TTL expiration is asynchronous. Applications must not rely on the background deletion process to enforce exact expiration times.

# 🗁 Delete Best Practices

* Use `deleteOne()` for one matching document.
* Use `deleteMany()` for all matching documents.
* Use `findOneAndDelete()` when the deleted document is needed.
* Verify delete filters before executing broad operations.
* Use indexes for frequently executed delete filters.
* Check `deletedCount` after deletion.
* Use transactions when multiple document deletions must be atomic together.
* Consider soft deletion when records need to be recoverable.
* Use TTL indexes for suitable time-based expiration.
* Design unique indexes carefully when using soft deletion.
* Batch large cleanup jobs when appropriate.
* Maintain backups and recovery procedures for important data.
* Apply authorization checks before deleting application records.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.employees.insertMany([
  {
    name: "Alice",
    department: "Engineering",
    age: 25,
    active: true,
    status: "active"
  },
  {
    name: "Bob",
    department: "Marketing",
    age: 30,
    active: true,
    status: "active"
  },
  {
    name: "Charlie",
    department: "Engineering",
    age: 22,
    active: false,
    status: "inactive"
  },
  {
    name: "David",
    department: "Sales",
    age: 28,
    active: false,
    status: "inactive"
  }
]);
```

**Exercise: Basic Deletion**

* Delete Alice using `deleteOne()`.
* Delete all inactive employees using `deleteMany()`.
* Inspect `deletedCount`.
* Delete all documents without removing the collection.

**Exercise: Filtered Deletion**

* Delete employees younger than 25.
* Delete employees belonging to Marketing or Sales.
* Delete employees whose status is inactive.
* Delete documents missing a required field.

**Exercise: findOneAndDelete()**

* Delete one employee and inspect the returned document.
* Delete the oldest matching employee using `sort`.
* Compare `findOneAndDelete()` with `deleteOne()`.

**Exercise: Soft Deletion**

* Add a `deleted` field to employee documents.
* Implement soft deletion.
* Exclude deleted employees from normal queries.
* Restore a previously deleted employee.
* Create a partial unique index for active email addresses.

**Exercise: TTL Index**

* Create a collection for temporary sessions.
* Add an `expiresAt` field.
* Create a TTL index.
* Observe how expiration works.
* Explain why TTL deletion is asynchronous.

**Exercise: Backend API**

Build a user deletion endpoint that:

* Accepts a user ID.
* Validates the identifier.
* Checks authorization.
* Deletes the intended document.
* Returns 404 when no document matches.
* Records an audit event.
* Handles database errors.

# 🗁 Knowledge Check

* What is a MongoDB delete operation?
* What is the difference between `deleteOne()` and `deleteMany()`?
* What does `deletedCount` represent?
* What happens when an empty filter is used with `deleteMany()`?
* Does deleting all documents remove the collection?
* What does `findOneAndDelete()` return?
* How can sorting determine which document gets deleted?
* Can delete filters use query operators?
* How do you delete documents using nested fields?
* What is the difference between hard deletion and soft deletion?
* How does soft deletion affect unique indexes?
* What happens to index entries when a document is deleted?
* Are delete operations atomic?
* Why is `deleteMany()` not atomic across all matching documents?
* When should transactions be used for deletion?
* How can indexes improve deletion performance?
* What is a TTL index?
* Why is TTL deletion asynchronous?
* How can large deletion jobs be processed in batches?
* What is the difference between `deleteMany({})` and `drop()`?

# 🗁 Key Takeaways

* MongoDB supports `deleteOne()`, `deleteMany()`, and `findOneAndDelete()`.
* `deleteOne()` removes at most one matching document.
* `deleteMany()` removes every matching document.
* `findOneAndDelete()` returns the deleted document.
* Delete filters support MongoDB query operators.
* An empty filter matches every document.
* Deleting documents does not remove the collection.
* Hard deletion removes documents, while soft deletion marks them as deleted.
* Deleting a document also removes its corresponding index entries.
* Single-document deletion is atomic.
* Multi-document deletion is not atomic as a whole.
* Transactions support atomic deletion across multiple documents.
* TTL indexes automate time-based expiration.
* Proper filtering, indexing, auditing, and backups are essential for reliable deletion.

# 🗁 Further Reading

* Delete Documents: <https://www.mongodb.com/docs/manual/tutorial/remove-documents/>
* `deleteOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.deleteOne/>
* `deleteMany()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.deleteMany/>
* `findOneAndDelete()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndDelete/>
* Delete Command: <https://www.mongodb.com/docs/manual/reference/command/delete/>
* TTL Indexes: <https://www.mongodb.com/docs/manual/core/index-ttl/>
* Transactions: <https://www.mongodb.com/docs/manual/core/transactions/>
* Node.js Driver Delete Documents: <https://www.mongodb.com/docs/drivers/node/current/crud/delete/>
