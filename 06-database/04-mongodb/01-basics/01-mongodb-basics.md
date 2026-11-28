# MongoDB Basics

MongoDB is a document-oriented database that stores information as BSON documents inside collections.

Understanding MongoDB fundamentals is essential before working with queries, indexes, aggregation pipelines, transactions, and database administration.

This document covers the core concepts, terminology, architecture, and basic operations needed to start working with MongoDB.

# 🗁 MongoDB Server

The MongoDB server is the database engine responsible for storing, retrieving, and managing documents.

The primary server process is called `mongod`.

Its responsibilities include:

* Managing database files.
* Processing database operations.
* Managing collections and indexes.
* Handling client connections.
* Enforcing authentication and authorization.
* Managing transactions.
* Coordinating replication.
* Managing storage and memory.

Start MongoDB on a system where it is installed and configured:

```bash
mongod
```

In production environments, MongoDB is generally managed through an operating-system service or a deployment management system.

Check whether the server is running:

```bash
pgrep -a mongod
```

On Linux systems using systemd:

```bash
sudo systemctl status mongod
```

Start the service:

```bash
sudo systemctl start mongod
```

Stop the service:

```bash
sudo systemctl stop mongod
```

Restart the service:

```bash
sudo systemctl restart mongod
```

The service name and management commands can vary depending on the installation method.

# 🗁 MongoDB Shell

MongoDB Shell, commonly called `mongosh`, is an interactive command-line interface for connecting to MongoDB servers.

It allows developers and administrators to execute database operations and inspect server information.

Connect to a local MongoDB server:

```bash
mongosh
```

Connect using an explicit connection string:

```bash
mongosh "mongodb://localhost:27017"
```

Connect to a particular database:

```bash
mongosh "mongodb://localhost:27017/company"
```

After connecting, you can execute MongoDB commands.

```javascript
show dbs
```

Display the current database:

```javascript
db
```

Switch to another database:

```javascript
use company
```

List collections:

```javascript
show collections
```

Exit the shell:

```javascript
exit
```

`mongosh` is a client application. It is separate from the `mongod` database server.

# 🗁 MongoDB Connection String

A MongoDB connection string specifies how a client connects to a MongoDB deployment.

A basic connection string:

```text
mongodb://localhost:27017
```

Structure:

```text
mongodb://[username:password@]host[:port]/[database][?options]
```

Example with authentication:

```text
mongodb://app_user:password@localhost:27017/company?authSource=admin
```

Important components:

| Component | Purpose |
| --- | --- |
| `mongodb://` | Standard MongoDB connection scheme |
| `username` | Authentication username |
| `password` | Authentication password |
| `localhost` | Server hostname |
| `27017` | Default MongoDB port |
| `company` | Database associated with the connection |
| `authSource` | Database where credentials are authenticated |

For MongoDB deployments using TLS, additional connection options may be required.

For replica sets, a connection string can specify multiple hosts and the replica set name.

Example:

```text
mongodb://mongo1:27017,mongo2:27017,mongo3:27017/company?replicaSet=rs0
```

Connection strings containing credentials should be managed securely and should not be committed to source control.

# 🗁 MongoDB Default Port

MongoDB uses TCP port `27017` by default for ordinary `mongod` connections.

Common MongoDB-related ports include:

| Port | Purpose |
| --- | --- |
| `27017` | Default `mongod` port |
| `27018` | Common default for a `mongod` configured as a shard server |
| `27019` | Common default for a `mongod` configured as a config server |
| `27017` | Common default for `mongos` when not otherwise configured |

These are conventional defaults, not mandatory port assignments.

Check the active listener:

```bash
ss -lntp | grep 27017
```

Check connectivity:

```bash
mongosh --host localhost --port 27017
```

# 🗁 Database Selection

MongoDB databases contain collections.

Use the `use` command to switch the current database:

```javascript
use company
```

This changes the current database context in `mongosh`.

It does not necessarily create the database immediately.

A database is generally created when data is first stored in it or when an operation creates a collection.

Check the current database:

```javascript
db
```

List available databases:

```javascript
show dbs
```

An empty database may not appear in the database list.

# 🗁 Collection Basics

A collection stores MongoDB documents.

Create a collection:

```javascript
db.createCollection("users")
```

List collections:

```javascript
show collections
```

Insert a document:

```javascript
db.users.insertOne({
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 28
})
```

MongoDB can create a collection automatically when an insertion targets a collection that does not yet exist.

Example:

```javascript
db.products.insertOne({
  name: "Mechanical Keyboard",
  price: 2500
})
```

The `products` collection is created if necessary.

# 🗁 Insert Documents

MongoDB provides several insertion methods.

**Insert one document**

```javascript
db.users.insertOne({
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 28
})
```

**Insert multiple documents**

```javascript
db.users.insertMany([
  {
    name: "Ahmed",
    email: "ahmed@example.com",
    age: 30
  },
  {
    name: "Karim",
    email: "karim@example.com",
    age: 25
  }
])
```

MongoDB generates an `_id` value for each document if one is not supplied.

The result includes information about the inserted documents.

# 🗁 Read Documents

Use `find()` to retrieve documents from a collection.

Retrieve all documents:

```javascript
db.users.find()
```

Retrieve documents matching a filter:

```javascript
db.users.find({
  age: 28
})
```

Retrieve a single matching document:

```javascript
db.users.findOne({
  email: "muhammad@example.com"
})
```

Format shell output for readability:

```javascript
db.users.find().pretty()
```

In modern `mongosh`, documents are displayed in a readable format by default; `pretty()` remains available for formatting.

# 🗁 Update Documents

Use update operations to modify existing documents.

Update one document:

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
)
```

Update multiple documents:

```javascript
db.users.updateMany(
  {
    age: {
      $lt: 18
    }
  },
  {
    $set: {
      category: "minor"
    }
  }
)
```

The `$set` operator updates specified fields without replacing the entire document.

Other update operators include:

* `$inc`
* `$unset`
* `$push`
* `$pull`
* `$rename`
* `$addToSet`

These operators are covered in the updates section.

# 🗁 Delete Documents

MongoDB provides document deletion methods.

Delete one matching document:

```javascript
db.users.deleteOne({
  email: "muhammad@example.com"
})
```

Delete all documents matching a condition:

```javascript
db.users.deleteMany({
  age: {
    $lt: 18
  }
})
```

Delete every document in a collection:

```javascript
db.users.deleteMany({})
```

The last operation removes all documents but leaves the collection and its indexes in place.

Drop an entire collection:

```javascript
db.users.drop()
```

Dropping a collection removes its documents, indexes, and collection definition.

# 🗁 Document Structure

MongoDB documents consist of field-value pairs.

Example:

```javascript
{
  _id: ObjectId(),
  name: "Muhammad",
  age: 28,
  email: "muhammad@example.com",
  isActive: true,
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

The document contains several BSON data types.

| Field | Data Type |
| --- | --- |
| `_id` | ObjectId |
| `name` | String |
| `age` | Integer |
| `email` | String |
| `isActive` | Boolean |
| `skills` | Array |
| `address` | Embedded document |

Field names are strings, and field values can contain supported BSON types.

# 🗁 ObjectId

ObjectId is a commonly used BSON identifier type in MongoDB.

Example:

```javascript
const id = new ObjectId();

id
```

An ObjectId is a 12-byte value containing:

* A 4-byte timestamp component.
* A 5-byte random component.
* A 3-byte incrementing counter.

Inspect an ObjectId timestamp:

```javascript
id.getTimestamp()
```

ObjectIds are designed to be highly likely to be unique across independently generated identifiers.

They are not guaranteed to be strictly sequential or globally ordered by transaction commit time.

MongoDB automatically generates ObjectIds for `_id` when no identifier is supplied.

# 🗁 Flexible Schema and Validation

MongoDB allows documents in the same collection to have different structures.

Example:

```javascript
{
  name: "Muhammad",
  age: 28
}
```

Another document:

```javascript
{
  name: "Ahmed",
  email: "ahmed@example.com",
  skills: ["Node.js", "MongoDB"]
}
```

Although flexible schemas are supported, applications often require consistent data structures.

MongoDB supports schema validation using JSON Schema rules.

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
})
```

This collection requires `name` and `email` to be strings.

If `age` is supplied as an integer, it must be at least 18.

Schema validation helps maintain data quality without requiring every document to have identical fields.

# 🗁 MongoDB CRUD Operations

CRUD represents the four fundamental database operations.

| Operation | Meaning | MongoDB Methods |
| --- | --- | --- |
| Create | Insert documents | `insertOne()`, `insertMany()` |
| Read | Retrieve documents | `find()`, `findOne()` |
| Update | Modify documents | `updateOne()`, `updateMany()` |
| Delete | Remove documents | `deleteOne()`, `deleteMany()` |

Example complete workflow:

```javascript
// Create
db.users.insertOne({
  name: "Muhammad",
  age: 28,
  email: "muhammad@example.com"
})

// Read
db.users.find({
  name: "Muhammad"
})

// Update
db.users.updateOne(
  {
    name: "Muhammad"
  },
  {
    $set: {
      age: 29
    }
  }
)

// Delete
db.users.deleteOne({
  name: "Muhammad"
})
```

CRUD operations form the foundation of almost every MongoDB application.

# 🗁 MongoDB Server Information

MongoDB provides commands and methods for inspecting server information.

Display server status:

```javascript
db.serverStatus()
```

Display database statistics:

```javascript
db.stats()
```

Display collection statistics:

```javascript
db.users.stats()
```

List databases:

```javascript
show dbs
```

Display collections:

```javascript
show collections
```

Display the current database:

```javascript
db
```

These commands are useful for learning, administration, and troubleshooting.

Some server status operations require appropriate privileges.

# 🗁 MongoDB Database Naming

Good database and collection names improve readability and maintainability.

Recommended practices:

* Use descriptive names.
* Keep naming conventions consistent.
* Prefer meaningful collection names.
* Avoid unnecessary abbreviations.
* Use consistent casing.
* Avoid reserved names and problematic characters.
* Choose names that clearly communicate the stored data.

Example:

```text
company
├── users
├── employees
├── departments
├── projects
└── audit_logs
```

Avoid unclear names such as:

```text
db1
data
temp2
collection_a
```

MongoDB naming rules and restrictions should be considered when designing database and collection names.

# 🗁 Common MongoDB Mistakes

**Confusing `mongod` and `mongosh`**

* `mongod` is the database server.
* `mongosh` is the interactive client.

**Assuming `use` immediately creates a database**

Switching databases does not necessarily create a database on disk.

**Ignoring schema consistency**

Flexible schemas do not eliminate the need for validation and consistent application data structures.

**Embedding unbounded arrays**

Large arrays can cause document growth problems and eventually encounter the BSON document size limit.

**Creating too many indexes**

Every additional index consumes storage and increases write-maintenance costs.

**Using the default port without considering network exposure**

MongoDB should be configured with appropriate network access and authentication controls.

**Storing credentials directly in source code**

Connection credentials should be managed through secure configuration and secret-management mechanisms.

# 🗁 Practical Exercises

**Exercise: Connect to MongoDB**

* Start the MongoDB server.
* Open `mongosh`.
* Connect using a connection string.
* Display the current database.
* List available databases.

**Exercise: Create a Database**

* Switch to a database named `company`.
* Create a collection named `employees`.
* Insert several employee documents.
* Verify that the database appears in `show dbs`.

**Exercise: Perform CRUD Operations**

* Insert one employee.
* Insert multiple employees.
* Retrieve all employees.
* Retrieve one employee by email.
* Update an employee's department.
* Delete an employee.

**Exercise: Explore BSON Types**

Create documents containing:

* Strings.
* Integers.
* Decimal values.
* Booleans.
* Dates.
* Arrays.
* Embedded documents.
* ObjectIds.

Inspect the stored documents.

**Exercise: Apply Schema Validation**

* Create a collection with JSON Schema validation.
* Require a name and email.
* Set a minimum age.
* Insert a valid document.
* Attempt to insert an invalid document.
* Observe MongoDB's validation response.

**Exercise: Inspect Server Information**

* Run `db.serverStatus()`.
* Run `db.stats()`.
* Run `db.employees.stats()`.
* Identify the differences between database and collection statistics.

# 🗁 Knowledge Check

* What is the purpose of `mongod`?
* What is `mongosh`?
* What is the difference between a MongoDB server and a client?
* What is a MongoDB connection string?
* What is the default MongoDB port?
* How do you switch databases in `mongosh`?
* Does `use` immediately create a database?
* What is a collection?
* What is a document?
* What is the purpose of `_id`?
* What is ObjectId?
* How do you insert one document?
* How do you insert multiple documents?
* What is the difference between `find()` and `findOne()`?
* What is the difference between `updateOne()` and `updateMany()`?
* What is the difference between deleting documents and dropping a collection?
* What is schema validation?
* What is the purpose of `$jsonSchema`?
* How do you inspect database statistics?
* What does CRUD represent?

# 🗁 Key Takeaways

* `mongod` is the MongoDB database server process.
* `mongosh` is the interactive MongoDB shell.
* MongoDB commonly listens on TCP port `27017`.
* Connection strings define server addresses, authentication, and connection options.
* Databases contain collections, and collections contain BSON documents.
* The `_id` field uniquely identifies documents within a collection.
* MongoDB supports flexible document structures and schema validation.
* CRUD operations provide the basic data-management interface.
* MongoDB supports server, database, and collection inspection commands.
* Consistent naming and schema design improve application maintainability.

# 🗁 Further Reading

* [MongoDB Manual](https://www.mongodb.com/docs/manual/)
* [MongoDB Shell](https://www.mongodb.com/docs/mongodb-shell/)
* [MongoDB Connection Strings](https://www.mongodb.com/docs/manual/reference/connection-string/)
* [MongoDB BSON Types](https://www.mongodb.com/docs/manual/reference/bson-types/)
* [MongoDB CRUD Operations](https://www.mongodb.com/docs/manual/crud/)
* [MongoDB Schema Validation](https://www.mongodb.com/docs/manual/core/schema-validation/)
* [MongoDB Server Status](https://www.mongodb.com/docs/manual/reference/command/serverStatus/)
