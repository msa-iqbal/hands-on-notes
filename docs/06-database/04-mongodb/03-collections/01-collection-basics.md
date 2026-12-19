# MongoDB Collection Basics

A collection is a group of MongoDB documents stored together within a database.

Collections are conceptually similar to tables in relational databases, but they do not require every document to have exactly the same structure.

MongoDB collections provide a logical organization for application data and support document storage, querying, indexing, validation, and database operations.

# 🗁 What Is a Collection?

A MongoDB collection stores related BSON documents.

For example, an e-commerce database might contain:

```text
ecommerce
|
+-- users
|
+-- products
|
+-- orders
|
+-- categories
|
+-- payments
```

Each collection represents a logical group of application data.

Example documents inside the `users` collection:

```javascript
{
  _id: ObjectId(),
  name: "Alice",
  email: "alice@example.com",
  age: 25
}
```

```javascript
{
  _id: ObjectId(),
  name: "Bob",
  email: "bob@example.com",
  age: 30
}
```

Both documents belong to the same collection.

# 🗁 Database, Collection, and Document

MongoDB organizes data using three primary levels.

```text
MongoDB Server
    |
    +-- Database: ecommerce
            |
            +-- Collection: users
            |       |
            |       +-- Document
            |       +-- Document
            |       +-- Document
            |
            +-- Collection: products
            |       |
            |       +-- Document
            |       +-- Document
            |
            +-- Collection: orders
                    |
                    +-- Document
                    +-- Document
```

| Concept | Description | Relational Equivalent |
| --- | --- | --- |
| Database | Logical container for collections | Database |
| Collection | Group of documents | Table |
| Document | Individual BSON record | Row |
| Field | Key-value pair | Column |
| Embedded document | Nested BSON document | No direct equivalent |

The comparison is conceptual. MongoDB collections and relational tables have different data modeling and storage characteristics.

# 🗁 Collection Characteristics

MongoDB collections have several important characteristics.

**Flexible document structure**

Documents in the same collection can contain different fields.

Example:

```javascript
{
  name: "Alice",
  age: 25
}
```

```javascript
{
  name: "Bob",
  email: "bob@example.com",
  department: "Engineering"
}
```

Both documents can exist in the same collection.

**Document-based storage**

Collections store BSON documents rather than relational rows.

**Automatic identifier**

MongoDB automatically generates an `_id` field when a document is inserted without one.

**Index support**

Collections can have indexes to improve query performance.

**Schema validation**

Collections can enforce document validation rules.

**Collection-level configuration**

Collections support options such as capped storage, validation settings, and collation.

# 🗁 Working with the MongoDB Shell

Open MongoDB Shell:

```bash
mongosh
```

Display available databases:

```javascript
show dbs
```

Select a database:

```javascript
use ecommerce
```

Display the current database:

```javascript
db
```

Display collections in the current database:

```javascript
show collections
```

These commands help navigate databases and collections during development and administration.

# 🗁 Creating a Collection

MongoDB supports implicit and explicit collection creation.

**Implicit creation**

MongoDB automatically creates a collection when a document is first inserted into a collection that does not yet exist.

```javascript
use ecommerce

db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

If the `users` collection does not exist, MongoDB creates it as part of the insertion operation.

**Explicit creation**

Use `db.createCollection()` to create a collection manually.

```javascript
db.createCollection("users");
```

The method can also accept collection options.

```javascript
db.createCollection("logs", {
  capped: true,
  size: 1048576
});
```

This creates a capped collection with a maximum allocated size of approximately 1 MiB.

# 🗁 Viewing Collection Information

MongoDB provides methods for inspecting collections.

**List collection names**

```javascript
show collections
```

**List collection information**

```javascript
db.getCollectionInfos();
```

**Inspect a specific collection**

```javascript
db.getCollectionInfos({
  name: "users"
});
```

**Get a collection handle**

```javascript
const users = db.getCollection("users");
```

The returned collection handle can be used to perform database operations.

# 🗁 Collection Handles

MongoDB Shell provides collection handles through the `db` object.

You can access a collection using property notation:

```javascript
db.users
```

Or use the `getCollection()` method:

```javascript
db.getCollection("users")
```

Both approaches refer to the same collection.

The method form is particularly useful when collection names contain special characters or are stored in variables.

Example:

```javascript
const collectionName = "users";

const collection = db.getCollection(collectionName);

collection.find();
```

# 🗁 Inserting Documents into Collections

Use `insertOne()` to insert a single document.

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: 25
});
```

Use `insertMany()` to insert multiple documents.

```javascript
db.users.insertMany([
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 28
  }
]);
```

MongoDB automatically generates `_id` values when they are not supplied.

# 🗁 Retrieving Documents from Collections

Use `find()` to retrieve matching documents.

```javascript
db.users.find();
```

Find users by name:

```javascript
db.users.find({
  name: "Alice"
});
```

Retrieve a single matching document:

```javascript
db.users.findOne({
  email: "alice@example.com"
});
```

Count matching documents:

```javascript
db.users.countDocuments({
  age: {
    $gte: 25
  }
});
```

# 🗁 Collection Statistics

MongoDB provides collection statistics through `stats()`.

```javascript
db.users.stats();
```

This returns information such as:

* Namespace.
* Document count.
* Average document size.
* Total data size.
* Storage size.
* Index count.
* Total index size.

**Example: Inspect selected statistics**

```javascript
const stats = db.users.stats();

print("Documents:", stats.count);
print("Data size:", stats.size);
print("Storage size:", stats.storageSize);
print("Index size:", stats.totalIndexSize);
```

Collection statistics are useful for understanding storage consumption and monitoring collection growth.

# 🗁 Collection Names

Collection names follow MongoDB naming restrictions.

Important considerations:

* Collection names are generally case-sensitive.
* They cannot contain the null character.
* Names cannot be empty.
* Names beginning with `system.` are reserved for internal MongoDB use.
* Some collection names are restricted in particular contexts, including names containing `$`.
* Collection names should be descriptive and consistent.

Examples of suitable names:

```text
users
products
orders
order_items
payments
audit_logs
```

Avoid inconsistent naming such as:

```text
User
users_data
tblProducts
productCollection
```

Choose a naming convention and apply it consistently throughout the application.

# 🗁 Collection Naming Conventions

A practical naming convention improves maintainability.

Recommended practices:

* Use descriptive names.
* Prefer plural nouns for collections.
* Use lowercase names.
* Use a consistent separator such as underscores when needed.
* Avoid unnecessary abbreviations.
* Avoid names that conflict with reserved MongoDB namespaces.

Example:

```text
ecommerce
|
+-- users
+-- products
+-- categories
+-- orders
+-- order_items
+-- payments
+-- audit_logs
```

Plural naming is a convention, not a MongoDB requirement.

# 🗁 Collection Validation

MongoDB supports schema validation at the collection level.

Validation helps enforce consistent document structures even though MongoDB uses a flexible schema.

Example:

```javascript
db.createCollection("employees", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: {
          bsonType: "string"
        },
        email: {
          bsonType: "string"
        },
        age: {
          bsonType: "int",
          minimum: 18
        }
      }
    }
  }
});
```

This collection requires `name` and `email` fields.

The optional `age` field must be an integer of at least 18 when supplied.

Validation can also be configured on an existing collection using `collMod`.

# 🗁 Collection Collation

Collation defines language-specific rules for string comparison and sorting.

It can control:

* Case sensitivity.
* Accent sensitivity.
* Language-specific ordering.
* Numeric string comparison.

Example:

```javascript
db.createCollection("users", {
  collation: {
    locale: "en",
    strength: 2
  }
});
```

With this collation, comparisons generally ignore differences in letter case while remaining sensitive to accent differences.

You can also specify collation for individual operations.

```javascript
db.users.find({
  name: "alice"
}).collation({
  locale: "en",
  strength: 2
});
```

Collation behavior depends on the selected locale and strength.

# 🗁 Collection-Level Indexes

Indexes are created on collections to improve query performance.

Example:

```javascript
db.users.createIndex({
  email: 1
});
```

This creates an ascending index on the `email` field.

Create a compound index:

```javascript
db.orders.createIndex({
  customerId: 1,
  createdAt: -1
});
```

The index supports query patterns involving `customerId` and sorting by `createdAt` in descending order.

Inspect indexes:

```javascript
db.users.getIndexes();
```

Remove an index:

```javascript
db.users.dropIndex("email_1");
```

Indexes improve certain read operations but consume storage and introduce additional write-maintenance costs.

# 🗁 Renaming a Collection

Use `renameCollection()` to change a collection's name.

```javascript
db.users.renameCollection("customers");
```

After renaming, the collection is accessible as:

```javascript
db.customers.find();
```

The method belongs to the database object.

Renaming a collection requires appropriate privileges and may be subject to restrictions, including behavior involving views, time-series collections, and cross-database operations.

# 🗁 Dropping a Collection

Use `drop()` to remove a collection and its associated indexes.

```javascript
db.users.drop();
```

The method returns a Boolean indicating whether the collection was successfully dropped.

Dropping a collection is different from deleting individual documents.

**Delete documents**

```javascript
db.users.deleteMany({});
```

This removes all documents while keeping the collection itself.

**Drop the collection**

```javascript
db.users.drop();
```

This removes the collection and its indexes.

# 🗁 Collections vs Capped Collections

A regular collection grows as documents are inserted, subject to storage and document constraints.

A capped collection has a fixed maximum size and preserves insertion order.

| Feature | Regular Collection | Capped Collection |
| --- | --- | --- |
| Storage size | Grows as needed | Fixed maximum allocation |
| Document insertion | Supported | Supported |
| Automatic old-document removal | No | Yes, when space is reused |
| Natural insertion order | Not guaranteed as a query result | Preserved |
| Document updates | General update behavior | Cannot increase document size |
| Typical use | General application data | Bounded logs and event streams |

Capped collections are useful for workloads that need a bounded amount of recent data.

They are not appropriate for every logging or event-processing workload. Their retention behavior is based on collection size rather than a precise time-to-live policy.

# 🗁 Collections vs Views

A collection stores documents.

A view is a read-only query definition that presents data from one or more source collections.

Create a view:

```javascript
db.createView(
  "active_users",
  "users",
  [
    {
      $match: {
        isActive: true
      }
    },
    {
      $project: {
        name: 1,
        email: 1
      }
    }
  ]
);
```

Query the view:

```javascript
db.active_users.find();
```

The view does not store a separate copy of the result documents. MongoDB executes its underlying aggregation pipeline when the view is queried.

Views are useful for:

* Simplifying frequently used queries.
* Exposing selected fields.
* Providing filtered data access.
* Creating reusable aggregation definitions.

# 🗁 Practical Example: Create an E-Commerce Database

Create a database:

```javascript
use ecommerce
```

Create collections:

```javascript
db.createCollection("users");

db.createCollection("products");

db.createCollection("categories");

db.createCollection("orders");

db.createCollection("payments");
```

Insert users:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    isActive: true
  },
  {
    name: "Bob",
    email: "bob@example.com",
    isActive: true
  }
]);
```

Insert products:

```javascript
db.products.insertMany([
  {
    name: "Keyboard",
    price: 1500,
    stock: 20
  },
  {
    name: "Mouse",
    price: 750,
    stock: 50
  }
]);
```

Inspect the database:

```javascript
show collections
```

Retrieve collection statistics:

```javascript
db.users.stats();

db.products.stats();
```

Inspect the created collections:

```javascript
db.getCollectionInfos();
```

This exercise demonstrates how collections organize an application's documents.

# 🗁 Common Collection Management Mistakes

**Creating unnecessary collections**

Not every nested object requires a separate collection. Choose collections based on access patterns and entity relationships.

**Using inconsistent names**

Inconsistent naming makes queries and application code harder to maintain.

**Ignoring schema validation**

Flexible schemas can lead to inconsistent data when applications do not enforce appropriate rules.

**Creating indexes without a query strategy**

Unnecessary indexes increase storage requirements and write overhead.

**Using regular collections for every workload**

Some specialized workloads benefit from capped or time-series collections.

**Dropping collections instead of deleting documents**

Dropping a collection also removes its indexes and collection configuration.

**Assuming collection order is guaranteed**

Regular collection query results do not guarantee a particular order unless a sort is specified.

# 🗁 Practical Exercises

**Exercise: Create a Database**

Create a database named `school`.

Create the following collections:

* `students`
* `teachers`
* `courses`
* `enrollments`

**Exercise: Insert and Retrieve Documents**

Insert at least three documents into each collection.

Retrieve:

* All students.
* Students from a particular city.
* Courses belonging to a particular teacher.
* A single teacher by email.

**Exercise: Inspect Collections**

Use:

* `show collections`
* `db.getCollectionInfos()`
* `db.getCollection("students")`
* `db.students.stats()`

Compare the output of each command.

**Exercise: Apply Collection Validation**

Create a `students` collection with validation rules.

Require:

* `name` as a string.
* `email` as a string.
* `age` as an integer.
* `age` to be at least 5.

Attempt to insert both valid and invalid documents.

Observe the validation behavior.

**Exercise: Work with Indexes**

Create an index on the students' email field.

Inspect the indexes and remove the index.

**Exercise: Rename and Drop Collections**

Rename `teachers` to `instructors`.

Delete all documents from `courses` without dropping the collection.

Finally, drop a separate test collection and inspect the result.

# 🗁 Knowledge Check

* What is a MongoDB collection?
* How is a collection different from a document?
* What is the relational database equivalent of a collection?
* Does every document in a collection require the same fields?
* What is the difference between implicit and explicit collection creation?
* How can you list collections in the current database?
* What does `db.getCollectionInfos()` return?
* What is the purpose of collection validation?
* What is collation?
* Why are indexes created on collections?
* What happens when a collection is dropped?
* What is the difference between a regular and capped collection?
* What is a MongoDB view?
* Why should collection names follow consistent conventions?
* Are query results from regular collections automatically sorted?

# 🗁 Key Takeaways

* A MongoDB collection is a logical group of BSON documents.
* Collections are conceptually similar to relational tables but support flexible document structures.
* Collections can be created explicitly or automatically through document insertion.
* MongoDB Shell provides commands for inspecting and managing collections.
* Collection options include validation, collation, and capped storage.
* Indexes improve supported query operations but introduce storage and write overhead.
* Dropping a collection removes its documents and associated indexes.
* Views provide read-only access to data through an aggregation pipeline.
* Consistent naming and schema validation improve database maintainability.

# 🗁 Further Reading

* MongoDB Collections: <https://www.mongodb.com/docs/manual/core/databases-and-collections/>
* `db.createCollection()`: <https://www.mongodb.com/docs/manual/reference/method/db.createCollection/>
* `db.getCollectionInfos()`: <https://www.mongodb.com/docs/manual/reference/method/db.getCollectionInfos/>
* `db.collection.stats()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.stats/>
* Collection Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/>
* Collation: <https://www.mongodb.com/docs/manual/reference/collation/>
* Capped Collections: <https://www.mongodb.com/docs/manual/core/capped-collections/>
* MongoDB Views: <https://www.mongodb.com/docs/manual/core/views/>
* Collection Indexes: <https://www.mongodb.com/docs/manual/indexes/>
