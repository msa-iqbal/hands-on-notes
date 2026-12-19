# MongoDB

MongoDB is a document-oriented NoSQL database designed to store and manage data using flexible, JSON-like documents.

Unlike relational databases, which organize data into tables and rows, MongoDB organizes data into collections and documents.

MongoDB is commonly used in:

* Web applications.
* REST and GraphQL APIs.
* Content management systems.
* E-commerce platforms.
* Real-time applications.
* IoT platforms.
* Event-driven systems.
* Distributed applications.

MongoDB provides flexible document modeling, powerful queries, indexing, aggregation, transactions, replication, and horizontal scaling through sharding.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Basics|MongoDB fundamentals, installation, client tools, configuration, and initial setup|
|02|Documents|Documents, document structure, BSON, embedded documents, and document modeling|
|03|Collections|Collection fundamentals, creating collections, capped collections, and collection options|
|04|Queries|Query fundamentals, filters, operators, projection, sorting, and pagination|
|05|Updates|Insert, update, delete, update operators, and upsert operations|
|06|Indexes|Index fundamentals, single-field, compound, multikey, text indexes, and index performance|
|07|Aggregation|Aggregation fundamentals, pipelines, filtering, projection, grouping, lookup, sorting, and performance|
|08|Transactions|Transactions, sessions, multi-document transactions, and transaction patterns|
|09|Replication|Replication, replica sets, members, arbiters, read preference, failover, and recovery|
|10|Sharding|Sharding fundamentals, shard keys, sharded clusters, chunk management, and performance|
|11|Backup & Recovery|Backup fundamentals, `mongodump`, `mongorestore`, point-in-time recovery, and disaster recovery|

# 🗁 Structure

The notes progress from **MongoDB fundamentals → documents and collections → queries and updates → indexes and aggregation → transactions → replication and sharding → backup and recovery**.

The early topics focus on MongoDB's document model and everyday database operations, while later topics cover performance, distributed systems, high availability, scaling, and recovery.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 What Is MongoDB?

MongoDB is a document database that stores records as BSON documents.

BSON stands for Binary JSON. It is a binary representation of JSON-like data that supports additional data types, such as dates, binary values, and ObjectId.

Example MongoDB document:

```json
{
  "_id": "672a1f9c8d4e5b6a7c8d9e01",
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 28,
  "isActive": true,
  "skills": [
    "JavaScript",
    "TypeScript",
    "Node.js"
  ],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

A document can contain:

* Strings.
* Numbers.
* Booleans.
* Arrays.
* Embedded documents.
* Dates.
* ObjectIds.
* Binary data.
* Null values.

Documents can have different structures within the same collection, although consistent schema design is still important.

# 🗁 MongoDB vs Relational Databases

Relational databases organize data into tables with predefined columns and relationships.

MongoDB organizes data into collections containing BSON documents.

| Concept | Relational Database | MongoDB |
| --- | --- | --- |
| Database structure | Tables | Collections |
| Individual record | Row | Document |
| Column | Column | Field |
| Primary identifier | Primary key | `_id` field |
| Relationship | Foreign key | References or embedded documents |
| Data format | Rows and columns | BSON documents |
| Schema | Usually predefined | Flexible document structure |
| Query language | SQL | MongoDB Query Language |
| Horizontal scaling | Depends on database system | Native sharding support |

Example relational representation:

**users table**

| id | name | email |
| --- | --- | --- |
| 1 | Muhammad | <muhammad@example.com> |
| 2 | Ahmed | <ahmed@example.com> |

MongoDB representation:

```javascript
{
  _id: 1,
  name: "Muhammad",
  email: "muhammad@example.com"
}

{
  _id: 2,
  name: "Ahmed",
  email: "ahmed@example.com"
}
```

MongoDB does not require every document in a collection to have exactly the same fields.

However, applications often benefit from consistent document structures and MongoDB schema validation.

# 🗁 MongoDB Architecture

A basic MongoDB deployment contains the following components:

| Component | Purpose |
| --- | --- |
| `mongod` | Database server process |
| `mongosh` | Interactive MongoDB shell |
| Database | Logical container for collections |
| Collection | Container for documents |
| Document | Individual BSON record |
| Index | Improves query performance |
| Replica set | Maintains replicated database copies |
| Sharded cluster | Distributes data across multiple shards |

Basic architecture:

```text
              Application
                   |
                   v
             MongoDB Driver
                   |
                   v
              MongoDB Server
                mongod
                   |
                   v
                Database
                   |
             +-----+-----+
             |           |
             v           v
         Collection   Collection
             |           |
             v           v
          Documents   Documents
```

Applications normally communicate with MongoDB through a language-specific driver.

For example, Node.js applications can use the official MongoDB Node.js driver or an ODM such as Mongoose.

# 🗁 Database

A database is a logical container for collections.

A MongoDB server can host multiple databases.

Example:

```text
MongoDB Server
│
├── company
│   ├── employees
│   ├── departments
│   └── projects
│
├── ecommerce
│   ├── users
│   ├── products
│   ├── orders
│   └── payments
│
└── blog
    ├── posts
    ├── comments
    └── categories
```

Each database has its own collections and associated database metadata.

MongoDB also provides system databases such as:

| Database | Purpose |
| --- | --- |
| `admin` | Administrative operations and authentication context |
| `local` | Instance-specific data, including replication metadata |
| `config` | Metadata used by sharded clusters |

The `local` and `config` databases have special operational purposes and should not be treated like ordinary application databases.

# 🗁 Collection

A collection is a group of MongoDB documents.

It is conceptually similar to a table in a relational database.

Example:

```javascript
db.createCollection("users");
```

Insert documents:

```javascript
db.users.insertMany([
  {
    name: "Muhammad",
    email: "muhammad@example.com",
    age: 28
  },
  {
    name: "Ahmed",
    email: "ahmed@example.com",
    age: 30
  }
]);
```

Retrieve documents:

```javascript
db.users.find();
```

A collection can contain documents with different fields and nested structures.

MongoDB also supports collection-level validation rules to enforce data requirements.

# 🗁 Document

A document is the fundamental unit of data in MongoDB.

Documents store information as field-value pairs.

Example:

```javascript
{
  _id: ObjectId("672a1f9c8d4e5b6a7c8d9e01"),
  name: "Muhammad",
  age: 28,
  email: "muhammad@example.com",
  skills: [
    "JavaScript",
    "TypeScript",
    "Node.js"
  ],
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

Documents support nested objects and arrays.

This makes it possible to represent related information together.

For example, an order document can contain its shipping address and line items.

```javascript
{
  _id: ObjectId(),
  customerId: ObjectId(),
  status: "pending",
  shippingAddress: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  items: [
    {
      product: "Keyboard",
      quantity: 1,
      price: 2500
    },
    {
      product: "Mouse",
      quantity: 2,
      price: 800
    }
  ]
}
```

MongoDB documents have a maximum BSON document size of 16 MiB.

This limit should influence document modeling decisions, especially when storing arrays that can grow over time.

# 🗁 BSON

BSON is MongoDB's binary document representation.

Although BSON resembles JSON conceptually, it supports additional types and has a different underlying representation.

Common BSON types include:

| BSON Type | Example |
| --- | --- |
| String | `"MongoDB"` |
| Double | `19.99` |
| Int32 | `NumberInt(100)` |
| Int64 | `NumberLong("9000000000")` |
| Decimal128 | `NumberDecimal("19.99")` |
| Boolean | `true` |
| ObjectId | `ObjectId()` |
| Date | `ISODate()` |
| Array | `[1, 2, 3]` |
| Embedded document | `{ name: "Muhammad" }` |
| Null | `null` |
| Binary | Binary data |

BSON allows MongoDB to represent values that standard JSON cannot express directly.

# 🗁 The `_id` Field

Every MongoDB document stored in a collection requires a unique `_id` field.

MongoDB automatically generates an ObjectId when the application does not provide an `_id`.

Example:

```javascript
db.users.insertOne({
  name: "Muhammad",
  email: "muhammad@example.com"
});
```

MongoDB automatically creates an identifier similar to:

```javascript
{
  _id: ObjectId("672a1f9c8d4e5b6a7c8d9e01"),
  name: "Muhammad",
  email: "muhammad@example.com"
}
```

The `_id` field:

* Uniquely identifies a document within its collection.
* Is automatically indexed with a unique index.
* Can contain different supported BSON values.
* Is immutable after document insertion.

ObjectId is a common identifier type, but applications can use other appropriate values.

# 🗁 Flexible Schema

MongoDB uses a flexible document model.

Documents in the same collection can contain different fields.

Example:

```javascript
{
  name: "Muhammad",
  age: 28,
  email: "muhammad@example.com"
}
```

Another document:

```javascript
{
  name: "Ahmed",
  email: "ahmed@example.com",
  skills: ["Python", "Django"],
  isActive: true
}
```

Both documents can exist in the same collection.

This flexibility is useful when:

* Data structures evolve frequently.
* Different records contain different attributes.
* Nested data is naturally represented as documents.
* Applications need to accommodate optional fields.

However, flexible schema does not mean schema design is unnecessary.

Applications should maintain predictable field names, data types, validation rules, and document structures.

# 🗁 MongoDB Query Language

MongoDB Query Language (MQL) is used to interact with MongoDB databases.

It provides operations for:

* Inserting documents.
* Reading documents.
* Updating documents.
* Deleting documents.
* Filtering records.
* Sorting results.
* Aggregating data.
* Managing indexes.

Example:

```javascript
db.users.find({
  age: {
    $gte: 25
  }
});
```

This query retrieves users whose age is greater than or equal to 25.

Update example:

```javascript
db.users.updateOne(
  {
    email: "muhammad@example.com"
  },
  {
    $set: {
      age: 29
    }
  }
);
```

Delete example:

```javascript
db.users.deleteOne({
  email: "muhammad@example.com"
});
```

MQL uses JavaScript-like object syntax in `mongosh`, but it is not simply JavaScript. Its query operators and semantics are defined by MongoDB.

# 🗁 Embedded Documents and References

MongoDB supports two common approaches for representing relationships.

**Embedded documents**

Related data is stored inside the same document.

```javascript
{
  name: "Muhammad",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

Advantages:

* Related information can be retrieved together.
* Reduces the need for additional queries.
* Supports atomic updates within a single document.

**References**

Related data is stored in separate documents, connected through identifiers.

```javascript
// users collection
{
  _id: ObjectId("672a1f9c8d4e5b6a7c8d9e01"),
  name: "Muhammad"
}
```

```javascript
// orders collection
{
  _id: ObjectId(),
  userId: ObjectId("672a1f9c8d4e5b6a7c8d9e01"),
  total: 5000
}
```

Advantages:

* Avoids duplicating large or frequently changing data.
* Supports independently managed entities.
* Useful for many-to-many relationships and unbounded related records.

The choice depends on access patterns, data size, update frequency, and relationship cardinality.

# 🗁 Indexing

Indexes help MongoDB locate documents efficiently without scanning every document in a collection.

Example:

```javascript
db.users.createIndex({
  email: 1
});
```

The value `1` specifies ascending index order.

For descending order:

```javascript
db.users.createIndex({
  createdAt: -1
});
```

MongoDB supports several index types:

* Single-field indexes.
* Compound indexes.
* Multikey indexes.
* Text indexes.
* Geospatial indexes.
* Hashed indexes.
* Wildcard indexes.
* Unique indexes.
* TTL indexes.

Indexes improve suitable read operations but require additional storage and maintenance during writes.

Index design should be based on actual query patterns.

# 🗁 Aggregation Framework

The MongoDB Aggregation Framework processes documents through a sequence of stages called an aggregation pipeline.

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customerId",
      totalOrders: {
        $sum: 1
      },
      totalAmount: {
        $sum: "$total"
      }
    }
  },
  {
    $sort: {
      totalAmount: -1
    }
  }
]);
```

This pipeline:

* Filters completed orders.
* Groups orders by customer.
* Counts orders.
* Calculates total order amounts.
* Sorts customers by total spending.

Common aggregation stages include:

| Stage | Purpose |
| --- | --- |
| `$match` | Filter documents |
| `$project` | Select or transform fields |
| `$group` | Group documents |
| `$sort` | Sort documents |
| `$limit` | Limit results |
| `$skip` | Skip documents |
| `$unwind` | Deconstruct arrays |
| `$lookup` | Perform a join-like operation |
| `$count` | Count documents |

Aggregation pipelines are useful for reporting, analytics, data transformation, and complex queries.

# 🗁 Replication

MongoDB replication maintains multiple copies of data through replica sets.

A replica set typically contains:

* One primary member.
* One or more secondary members.

The primary accepts writes and records operations in its oplog.

Secondary members replicate and apply those operations.

```text
                Application
                     |
                     v
                  Primary
                     |
              +------+------+
              |             |
              v             v
          Secondary     Secondary
```

If the primary becomes unavailable, eligible secondary members can participate in an election to select a new primary.

Replication improves availability and provides redundant copies of data.

# 🗁 Sharding

Sharding distributes data across multiple servers.

MongoDB uses sharding to support horizontal scaling when a single server cannot efficiently handle the complete workload.

A sharded cluster commonly contains:

* Shards.
* Config servers.
* `mongos` query routers.

Architecture:

```text
                 Application
                      |
                      v
                  mongos
                      |
             +--------+--------+
             |        |        |
             v        v        v
           Shard 1  Shard 2  Shard 3
```

Each shard stores a portion of the sharded data.

The shard key determines how documents are distributed.

A suitable shard key is important for balanced distribution and efficient query routing.

# 🗁 Transactions

MongoDB supports atomic operations on individual documents.

It also supports multi-document transactions for operations that require coordinated changes across multiple documents or collections.

Example:

```javascript
const session = db.getMongo().startSession();

session.startTransaction();

try {
  const sessionDb = session.getDatabase("company");

  sessionDb.accounts.updateOne(
    { accountId: "A100" },
    { $inc: { balance: -500 } }
  );

  sessionDb.accounts.updateOne(
    { accountId: "B200" },
    { $inc: { balance: 500 } }
  );

  session.commitTransaction();
} catch (error) {
  session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

This example illustrates a transaction that transfers funds between two accounts.

The operations are committed together or aborted together.

Multi-document transactions introduce additional coordination and performance costs, so document modeling should still aim to use single-document atomicity where practical.

# 🗁 MongoDB Use Cases

MongoDB is useful for applications that benefit from document-oriented data modeling.

| Use Case | Example |
| --- | --- |
| E-commerce | Products, carts, and orders |
| Content management | Articles, categories, and metadata |
| User profiles | Flexible user information |
| IoT | Device events and telemetry |
| Analytics | Aggregation and reporting |
| Real-time applications | Application activity and event data |
| Catalog systems | Product attributes with varying structures |
| Distributed applications | Horizontally scalable data storage |

MongoDB is not automatically the best choice for every application.

Systems with highly relational data, complex joins, and strict relational constraints may be better served by a relational database.

The database should be selected according to the application's data model and operational requirements.

# 🗁 MongoDB Advantages

* Flexible document structure.
* Natural representation of nested data.
* Powerful query and aggregation capabilities.
* Rich indexing support.
* Built-in replica sets.
* Horizontal scaling through sharding.
* Multi-document transaction support.
* Broad driver and ecosystem support.
* Suitable for evolving application data models.

# 🗁 MongoDB Limitations

* Flexible schemas require disciplined application design.
* Document size is limited to 16 MiB.
* Large embedded arrays can become inefficient.
* Indexes consume additional storage.
* Poor shard-key selection can create uneven workloads.
* Distributed transactions can introduce additional overhead.
* Complex relational workloads may be more natural in SQL databases.
* Replication does not replace independent backups.

# 🗁 Practical Exercises

**Exercise: Understand MongoDB Documents**

* Identify the fields in a sample document.
* Create a document containing strings, numbers, arrays, and nested objects.
* Identify the `_id` field.
* Compare the document with an equivalent relational table.

**Exercise: Design a Database Structure**

Design a simple e-commerce database containing:

* Users.
* Products.
* Orders.
* Payments.

Decide which relationships should use embedded documents and which should use references.

**Exercise: Understand Collections**

Create a collection named `users`.

Insert several documents with different fields.

Inspect the collection and compare document structures.

**Exercise: Explore MongoDB Features**

Research how MongoDB implements:

* Indexing.
* Aggregation.
* Replica sets.
* Sharding.
* Transactions.

**Exercise: Compare MongoDB and PostgreSQL**

Create the same basic data model in MongoDB and PostgreSQL.

Compare:

* Data representation.
* Relationships.
* Query syntax.
* Schema enforcement.
* Indexing.
* Transactions.

# 🗁 Knowledge Check

* What is MongoDB?
* What is a document database?
* What is BSON?
* What is the difference between JSON and BSON?
* What is a MongoDB database?
* What is a collection?
* What is a document?
* What is the purpose of the `_id` field?
* What is a flexible schema?
* What is MongoDB Query Language?
* What is the difference between embedded documents and references?
* What is an index?
* What is the Aggregation Framework?
* What is a replica set?
* What is sharding?
* What is a shard key?
* Does MongoDB support multi-document transactions?
* What is the maximum BSON document size?
* When might PostgreSQL be a better choice than MongoDB?

# 🗁 Key Takeaways

* MongoDB is a document-oriented NoSQL database.
* MongoDB stores records as BSON documents.
* Documents are organized into collections.
* Collections are organized within databases.
* Every document requires a unique `_id`.
* MongoDB supports flexible document structures.
* Related data can be embedded or referenced.
* MQL provides powerful document queries.
* Indexes improve suitable query workloads.
* The Aggregation Framework supports complex data processing.
* Replica sets provide redundancy and automatic primary election.
* Sharding distributes data across multiple servers.
* MongoDB supports multi-document transactions.
* Good document modeling is essential for performance and maintainability.

# 🗁 Further Reading

* [MongoDB Official Documentation](https://www.mongodb.com/docs/)
* [MongoDB Introduction](https://www.mongodb.com/docs/manual/introduction/)
* [MongoDB Documents](https://www.mongodb.com/docs/manual/core/document/)
* [BSON Specification](https://bsonspec.org/spec.html)
* [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
* [MongoDB Query Language](https://www.mongodb.com/docs/manual/crud/)
* [MongoDB Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
* [MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
* [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
