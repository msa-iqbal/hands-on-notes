# MongoDB Capped Collections

A capped collection is a special type of MongoDB collection with a fixed maximum storage size.

Unlike regular collections, capped collections automatically remove older documents when their allocated storage space is exhausted and new documents need space.

Capped collections preserve insertion order and are useful for workloads that require a bounded amount of recent data.

Typical use cases include:

* Application logs.
* Recent system events.
* Monitoring records.
* Temporary event history.
* Streaming-style data retention.

# 🗁 What Is a Capped Collection?

A capped collection is a fixed-size collection that maintains documents in insertion order.

When MongoDB reaches the collection's configured size limit, it reuses the allocated storage by removing older documents.

Example:

```text
Capped Collection: logs
Maximum Size: 1 MB

Initially:
+--------+
| Log 1  |
| Log 2  |
| Log 3  |
+--------+

After inserting more documents:
+--------+
| Log 4  |
| Log 5  |
| Log 6  |
+--------+
```

Older documents are automatically removed as newer documents are inserted and storage is reused.

Unlike a regular collection, a capped collection does not grow indefinitely.

# 🗁 Capped Collection Characteristics

Important characteristics include:

* Fixed maximum allocated size.
* Optional maximum document count.
* Automatic removal of older documents when space is reused.
* Preservation of insertion order.
* Efficient sequential insertion.
* Natural-order retrieval.
* Restricted document update behavior.
* No individual document deletion through ordinary deletion operations.

Capped collections are specialized storage structures. Their behavior differs from regular MongoDB collections.

# 🗁 Creating a Capped Collection

Use `db.createCollection()` with the `capped` option.

Syntax:

```javascript
db.createCollection("collectionName", {
  capped: true,
  size: maximumSize
});
```

Example:

```javascript
db.createCollection("logs", {
  capped: true,
  size: 1048576
});
```

The `size` value is measured in bytes.

The example creates a capped collection with an allocated size of approximately 1 MiB.

Verify the collection:

```javascript
db.getCollectionInfos({
  name: "logs"
});
```

The collection information should indicate that it is capped.

# 🗁 Specifying Maximum Document Count

The `max` option specifies the maximum number of documents a capped collection can contain.

Example:

```javascript
db.createCollection("events", {
  capped: true,
  size: 10485760,
  max: 10000
});
```

This collection has two limits:

* Maximum allocated size: 10 MiB.
* Maximum document count: 10,000.

MongoDB removes older documents when either configured limit requires storage or document-count reuse.

The `size` option is required when creating a capped collection. The `max` option is optional.

# 🗁 Understanding Capped Collection Size

The `size` option represents the maximum allocated storage size for the collection, measured in bytes.

Common conversions:

| Size | Bytes |
| --- | ---: |
| 1 KiB | 1,024 |
| 1 MiB | 1,048,576 |
| 5 MiB | 5,242,880 |
| 10 MiB | 10,485,760 |
| 100 MiB | 104,857,600 |

Example:

```javascript
db.createCollection("application_logs", {
  capped: true,
  size: 52428800
});
```

This creates a capped collection with an allocated size of approximately 50 MiB.

MongoDB may allocate a minimum amount of space for capped collections, so the actual allocation can be larger than a very small requested size.

# 🗁 Inserting Documents

Documents can be inserted using normal insertion methods.

Insert one document:

```javascript
db.logs.insertOne({
  level: "INFO",
  message: "Application started",
  createdAt: new Date()
});
```

Insert multiple documents:

```javascript
db.logs.insertMany([
  {
    level: "INFO",
    message: "User logged in",
    createdAt: new Date()
  },
  {
    level: "WARNING",
    message: "High memory usage",
    createdAt: new Date()
  },
  {
    level: "ERROR",
    message: "Database connection failed",
    createdAt: new Date()
  }
]);
```

MongoDB maintains insertion order within the capped collection.

# 🗁 Natural Order and Insertion Order

Capped collections preserve document insertion order.

MongoDB provides `$natural` sorting to access documents in their natural storage order.

Retrieve documents in natural order:

```javascript
db.logs.find().sort({
  $natural: 1
});
```

Retrieve documents in reverse natural order:

```javascript
db.logs.find().sort({
  $natural: -1
});
```

For capped collections:

* `$natural: 1` returns documents in insertion order.
* `$natural: -1` returns documents in reverse insertion order.

Reverse natural order is particularly useful for retrieving recent records first.

Example:

```javascript
db.logs.find()
  .sort({
    $natural: -1
  })
  .limit(10);
```

This retrieves the latest ten documents according to insertion order.

Natural ordering is a storage-order mechanism, not a replacement for explicit sorting by a business timestamp when chronological ordering must be guaranteed.

# 🗁 Automatic Document Removal

When a capped collection reaches its configured capacity, MongoDB reuses storage occupied by older documents.

Example:

```text
Collection: logs
Maximum Documents: 3

Insert:
Log 1
Log 2
Log 3

Collection:
+-------+
| Log 1 |
| Log 2 |
| Log 3 |
+-------+

Insert Log 4:

Collection:
+-------+
| Log 2 |
| Log 3 |
| Log 4 |
+-------+

Insert Log 5:

Collection:
+-------+
| Log 3 |
| Log 4 |
| Log 5 |
+-------+
```

The example illustrates document-count-based retention.

In practice, removal can occur because of either the maximum document count or storage capacity.

The collection does not remove documents based on their timestamp.

# 🗁 Updating Documents

Capped collections support document updates with restrictions.

An update must not increase the size of an existing document.

Example:

```javascript
db.logs.updateOne(
  {
    message: "Application started"
  },
  {
    $set: {
      level: "DEBUG"
    }
  }
);
```

This update can succeed if it does not increase the document's size.

An update that increases document size is not allowed.

For example, adding a large new field may fail:

```javascript
db.logs.updateOne(
  {
    level: "INFO"
  },
  {
    $set: {
      additionalDetails: "A large amount of additional text..."
    }
  }
);
```

Capped collections are optimized for insertion-oriented workloads rather than frequent document restructuring.

# 🗁 Deleting Documents

Capped collections do not support ordinary individual document deletion.

This operation is not supported:

```javascript
db.logs.deleteOne({
  level: "ERROR"
});
```

Similarly, deleting all documents through ordinary `deleteMany()` is not supported for capped collections.

To remove all documents while preserving the capped collection's configuration, use `deleteMany` with the `justOne` behavior avoided? Instead, use the dedicated collection-clearing operation:

```javascript
db.runCommand({
  emptycapped: "logs"
});
```

The `emptycapped` command removes all documents from the capped collection while retaining the collection itself.

The collection must be emptyable under the command's operational requirements, and appropriate privileges are necessary.

Alternatively, drop the collection and recreate it:

```javascript
db.logs.drop();

db.createCollection("logs", {
  capped: true,
  size: 1048576
});
```

Dropping and recreating a collection removes its previous configuration and indexes, so use this approach only when that behavior is intended.

# 🗁 Inspecting Capped Collection Information

Use `isCapped()` to determine whether a collection is capped.

```javascript
db.logs.isCapped();
```

A capped collection returns:

```javascript
true
```

A regular collection returns:

```javascript
false
```

Inspect collection statistics:

```javascript
db.logs.stats();
```

Inspect collection metadata:

```javascript
db.getCollectionInfos({
  name: "logs"
});
```

These methods help verify collection configuration and monitor storage usage.

# 🗁 Converting a Regular Collection into a Capped Collection

MongoDB supports converting an existing regular collection into a capped collection using the `convertToCapped` command.

Syntax:

```javascript
db.runCommand({
  convertToCapped: "collectionName",
  size: maximumSize
});
```

Example:

```javascript
db.runCommand({
  convertToCapped: "application_logs",
  size: 10485760
});
```

This converts `application_logs` into a capped collection with an allocated size of approximately 10 MiB.

The conversion is an administrative operation and requires appropriate privileges.

The resulting collection has capped collection behavior and limitations.

# 🗁 Creating Indexes on Capped Collections

Capped collections can have indexes.

Example:

```javascript
db.logs.createIndex({
  level: 1
});
```

Create a compound index:

```javascript
db.logs.createIndex({
  level: 1,
  createdAt: -1
});
```

Inspect indexes:

```javascript
db.logs.getIndexes();
```

Indexes can improve query performance, but they consume storage and require maintenance during writes.

For queries that retrieve recent documents in insertion order, `$natural` sorting does not require a conventional index on the document fields.

# 🗁 Tailable Cursors

One important feature of capped collections is support for tailable cursors.

A tailable cursor behaves similarly to a continuously monitored data stream.

Unlike a normal cursor that reaches the end of available results and closes, a tailable cursor can remain open and wait for new documents to be inserted.

Tailable cursors are useful for:

* Monitoring application logs.
* Watching event records.
* Processing newly inserted documents.
* Building lightweight polling-style consumers.

MongoDB supports tailable cursors on capped collections.

# 🗁 Tailable Cursor vs Normal Cursor

| Feature | Normal Cursor | Tailable Cursor |
| --- | --- | --- |
| Reads existing documents | Yes | Yes |
| Can wait for new documents | No | Yes |
| Automatically closes at the end | Yes | No, while maintained |
| Requires capped collection | No | Yes |
| Typical use | Queries and reports | Event monitoring |

Tailable cursors are not equivalent to MongoDB change streams.

Change streams provide a more advanced mechanism for observing database changes and support replica sets and sharded clusters.

# 🗁 Creating a Tailable Cursor in MongoDB Shell

The MongoDB Shell supports cursor operations, but long-running tailable cursor workflows are generally easier to implement through a MongoDB driver.

Example using the Node.js driver:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017"
);

async function main() {
  try {
    await client.connect();

    const db = client.db("monitoring");
    const logs = db.collection("logs");

    const cursor = logs.find(
      {},
      {
        tailable: true,
        awaitData: true
      }
    );

    while (await cursor.hasNext()) {
      const document = await cursor.next();

      if (document) {
        console.log(document);
      }
    }
  } finally {
    await client.close();
  }
}

main().catch(console.error);
```

Important options:

* `tailable: true` creates a tailable cursor.
* `awaitData: true` allows the server to wait briefly for new data before returning an empty batch.

Production applications should implement cursor lifecycle management, reconnection handling, cancellation, and graceful shutdown.

# 🗁 Capped Collections vs TTL Indexes

Capped collections and TTL indexes both support automatic document removal, but their retention mechanisms are different.

| Feature | Capped Collection | TTL Index |
| --- | --- | --- |
| Retention mechanism | Storage capacity and document count | Document expiration time |
| Removal basis | Oldest records when space is reused | Indexed date field |
| Fixed storage allocation | Yes | No |
| Individual deletion | Not supported through ordinary deletion | Supported |
| Document updates | Cannot increase document size | General update behavior |
| Typical use | Bounded recent history | Expiring sessions and temporary records |

Example TTL index:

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

A document becomes eligible for expiration when its `expiresAt` value has passed.

MongoDB's TTL background process removes expired documents asynchronously.

Use capped collections when the retention requirement is based on bounded storage or document count.

Use TTL indexes when retention is based on time.

# 🗁 Capped Collections vs Time-Series Collections

Capped collections and time-series collections solve different storage problems.

| Feature | Capped Collection | Time-Series Collection |
| --- | --- | --- |
| Primary purpose | Bounded insertion-oriented storage | Time-based measurements |
| Fixed allocated size | Yes | No |
| Time-oriented organization | Not required | Yes |
| Automatic size-based reuse | Yes | No |
| Time-based expiration | Not built in | Supported through expiration options |
| Common use | Logs and recent events | Metrics and sensor data |

A time-series collection is usually a better choice for structured measurements collected over time.

# 🗁 Practical Example: Application Logging

Create a monitoring database:

```javascript
use monitoring
```

Create a capped collection:

```javascript
db.createCollection("application_logs", {
  capped: true,
  size: 10485760,
  max: 50000
});
```

Insert application logs:

```javascript
db.application_logs.insertMany([
  {
    level: "INFO",
    service: "authentication",
    message: "User logged in",
    createdAt: new Date()
  },
  {
    level: "WARNING",
    service: "api",
    message: "High request latency",
    createdAt: new Date()
  },
  {
    level: "ERROR",
    service: "database",
    message: "Connection timeout",
    createdAt: new Date()
  }
]);
```

Retrieve the latest logs:

```javascript
db.application_logs.find()
  .sort({
    $natural: -1
  })
  .limit(20);
```

Filter by log level:

```javascript
db.application_logs.find({
  level: "ERROR"
});
```

Create an index:

```javascript
db.application_logs.createIndex({
  level: 1
});
```

Inspect collection information:

```javascript
db.application_logs.isCapped();

db.application_logs.stats();

db.application_logs.getIndexes();
```

This configuration provides a bounded storage area for recent application logs.

# 🗁 Performance Considerations

Capped collections can be efficient for sequential insertion workloads.

However, consider the following:

**Keep document sizes predictable**

Large or frequently changing documents are not ideal because updates cannot increase document size.

**Choose an appropriate capacity**

A collection that is too small may remove useful records too quickly.

A collection that is too large may consume unnecessary storage.

**Avoid excessive indexes**

Indexes increase storage requirements and write overhead.

Create indexes based on actual query patterns.

**Use natural ordering appropriately**

Use `$natural` when insertion order is the desired ordering.

Use an explicit timestamp sort when business chronology matters.

**Choose the right retention mechanism**

Use capped collections for bounded storage retention, TTL indexes for time-based expiration, and time-series collections for measurement workloads.

**Plan for data loss by design**

Older documents are automatically discarded when storage is reused. Do not use capped collections as the only permanent storage location for important records.

# 🗁 Common Mistakes

**Expecting capped collections to grow indefinitely**

Their allocated storage is fixed.

**Trying to delete individual documents**

Ordinary deletion operations are not supported.

**Increasing document size during updates**

Updates that increase document size are not allowed.

**Using capped collections for time-based retention**

Capped collections remove records based on storage and document-count limits, not expiration timestamps.

**Assuming reverse natural order means chronological order**

Insertion order and event timestamps are not necessarily identical.

**Ignoring collection indexes**

Capped collections support indexes, but unnecessary indexes can increase write overhead.

**Using capped collections for permanent application records**

Older documents are eventually overwritten. Permanent records should use an appropriate regular collection or archival strategy.

# 🗁 Practical Exercises

**Exercise: Create a Capped Collection**

Create a database named `monitoring`.

Create a capped collection named `system_logs` with:

* Maximum size of 5 MiB.
* Maximum document count of 5,000.

Verify that the collection is capped.

**Exercise: Insert Log Documents**

Insert at least 20 documents containing:

* Log level.
* Application name.
* Message.
* Timestamp.

Retrieve all documents.

**Exercise: Explore Natural Ordering**

Retrieve the documents using:

```javascript
db.system_logs.find().sort({
  $natural: 1
});
```

Then retrieve them in reverse natural order.

Compare the results.

**Exercise: Test Capacity Limits**

Create a small capped collection with a maximum document count.

Insert more documents than the configured limit.

Observe which documents remain.

**Exercise: Test Update Restrictions**

Update a field without increasing the document size.

Then attempt an update that adds a large field.

Compare the results.

**Exercise: Test Collection Clearing**

Use the `emptycapped` command.

Verify that the collection still exists but contains no documents.

**Exercise: Compare Capped and TTL Collections**

Create:

* A capped collection for recent application logs.
* A regular collection with a TTL index for temporary sessions.

Compare their retention behavior.

# 🗁 Knowledge Check

* What is a capped collection?
* Why does MongoDB use fixed-size storage for capped collections?
* What does the `size` option represent?
* What is the purpose of the `max` option?
* How does MongoDB remove older documents?
* Can individual documents be deleted from a capped collection?
* Can an update increase a capped document's size?
* What does `$natural: 1` do?
* What does `$natural: -1` do?
* What is a tailable cursor?
* Why must a tailable cursor use a capped collection?
* How does a capped collection differ from a TTL index?
* When should a time-series collection be preferred?
* How can an existing collection be converted into a capped collection?
* How can a capped collection be emptied without dropping it?

# 🗁 Key Takeaways

* Capped collections have a fixed maximum allocated size.
* MongoDB reuses storage by removing older documents when capacity is exhausted.
* The `size` option is required, while `max` optionally limits document count.
* Capped collections preserve insertion order.
* `$natural` sorting provides access to natural storage order.
* Individual document deletion is not supported through ordinary deletion operations.
* Updates cannot increase the size of existing capped documents.
* Tailable cursors allow applications to monitor newly inserted documents.
* Capped collections are different from TTL-based expiration and time-series storage.
* They are useful for bounded logs and recent event history.

# 🗁 Further Reading

* Capped Collections: <https://www.mongodb.com/docs/manual/core/capped-collections/>
* Create Capped Collections: <https://www.mongodb.com/docs/manual/core/capped-collections/create-capped-collection/>
* Query Capped Collections: <https://www.mongodb.com/docs/manual/core/capped-collections/query-capped-collection/>
* Tailable Cursors: <https://www.mongodb.com/docs/manual/core/tailable-cursors/>
* `convertToCapped`: <https://www.mongodb.com/docs/manual/reference/command/convertToCapped/>
* `emptycapped`: <https://www.mongodb.com/docs/manual/reference/command/emptycapped/>
* TTL Indexes: <https://www.mongodb.com/docs/manual/core/index-ttl/>
* Time-Series Collections: <https://www.mongodb.com/docs/manual/core/timeseries-collections/>
