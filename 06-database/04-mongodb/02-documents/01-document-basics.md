# MongoDB Document Basics

MongoDB is a document-oriented NoSQL database that stores data as documents rather than traditional relational rows.

A document is a structured data record containing field-value pairs. Fields can store strings, numbers, booleans, arrays, nested documents, dates, and other BSON data types.

Documents are the fundamental units of data in MongoDB.

Understanding documents is essential before learning collections, queries, updates, indexing, and aggregation.

# 🗁 What Is a Document?

A MongoDB document is a collection of field-value pairs represented using BSON.

Example:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "John Doe",
  age: 28,
  email: "john@example.com",
  isActive: true
}
```

This document represents a user with the following information:

* `_id`: Unique document identifier.
* `name`: User's name.
* `age`: User's age.
* `email`: User's email address.
* `isActive`: Account status.

Unlike a relational database row, a MongoDB document can contain nested objects and arrays.

# 🗁 Document Structure

A MongoDB document consists of fields and their corresponding values.

General structure:

```javascript
{
  field1: value1,
  field2: value2,
  field3: value3
}
```

Example:

```javascript
{
  name: "Alice",
  age: 25,
  city: "Dhaka"
}
```

Here:

| Field | Value | Data Type |
| --- | --- | --- |
| `name` | `"Alice"` | String |
| `age` | `25` | Number |
| `city` | `"Dhaka"` | String |

Field names are strings, and values can use different BSON data types.

# 🗁 Document Fields

Fields are named attributes that describe an entity.

For example, a product document may contain:

```javascript
{
  name: "Laptop",
  brand: "Lenovo",
  price: 85000,
  inStock: true
}
```

A document can contain many fields depending on the application's requirements.

**Field naming conventions**

MongoDB field names:

* Are strings.
* Are case-sensitive.
* Can contain letters, numbers, and many special characters.
* Cannot contain the null character.
* Should use consistent naming conventions.

These are different fields:

```javascript
{
  name: "Alice",
  Name: "Bob"
}
```

`name` and `Name` are separate field names because MongoDB field names are case-sensitive.

For application development, consistent camelCase or snake_case naming makes schemas easier to maintain.

# 🗁 Document Values

MongoDB supports multiple BSON data types.

Common examples:

**String**

```javascript
{
  name: "Alice"
}
```

**Integer**

```javascript
{
  age: NumberInt(25)
}
```

**Long**

```javascript
{
  views: NumberLong("9000000000")
}
```

**Double**

```javascript
{
  price: 99.99
}
```

**Decimal128**

```javascript
{
  amount: NumberDecimal("1250.50")
}
```

**Boolean**

```javascript
{
  isActive: true
}
```

**Null**

```javascript
{
  middleName: null
}
```

**Date**

```javascript
{
  createdAt: ISODate("2026-01-15T10:30:00Z")
}
```

**ObjectId**

```javascript
{
  _id: ObjectId()
}
```

**Array**

```javascript
{
  skills: ["JavaScript", "Node.js", "MongoDB"]
}
```

**Embedded document**

```javascript
{
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

MongoDB's BSON type system provides more types than ordinary JSON.

# 🗁 The `_id` Field

Every MongoDB document stored in a collection must have a unique `_id` field.

MongoDB automatically generates an ObjectId when a document is inserted without an `_id`.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

MongoDB automatically adds an identifier:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Alice",
  email: "alice@example.com"
}
```

**Important characteristics**

* `_id` is the primary identifier of a document.
* It must be unique within its collection.
* MongoDB automatically creates a unique index on `_id`.
* Its value can use different BSON types.
* ObjectId is the default automatically generated identifier.

**Using a custom `_id`**

You can provide your own identifier:

```javascript
db.users.insertOne({
  _id: "USER-1001",
  name: "Alice",
  email: "alice@example.com"
});
```

You can also use a numeric identifier:

```javascript
db.products.insertOne({
  _id: 1001,
  name: "Laptop"
});
```

The application is responsible for ensuring that custom identifiers are unique.

# 🗁 Understanding ObjectId

ObjectId is a 12-byte BSON identifier commonly used as MongoDB's default document ID.

Its binary structure contains:

| Component | Size | Description |
| --- | ---: | --- |
| Timestamp | 4 bytes | Creation time in seconds |
| Random value | 5 bytes | Process-independent random component |
| Counter | 3 bytes | Incrementing counter |

The timestamp portion represents the time at which the ObjectId was generated.

**Generate an ObjectId**

```javascript
const id = new ObjectId();

id;
```

**Check its timestamp**

```javascript
id.getTimestamp();
```

**Convert it to a hexadecimal string**

```javascript
id.toString();
```

Example output:

```text
65a123456789abcdef123456
```

ObjectIds are designed to be highly likely to be unique across distributed systems.

They are not strictly sequential, and their timestamp component should not be treated as a replacement for an explicit business timestamp such as `createdAt`.

# 🗁 Creating Documents

MongoDB provides insert operations for creating documents.

**Insert one document**

```javascript
db.users.insertOne({
  name: "John",
  age: 28,
  email: "john@example.com"
});
```

**Insert multiple documents**

```javascript
db.users.insertMany([
  {
    name: "Alice",
    age: 25,
    email: "alice@example.com"
  },
  {
    name: "Bob",
    age: 30,
    email: "bob@example.com"
  },
  {
    name: "Charlie",
    age: 22,
    email: "charlie@example.com"
  }
]);
```

**Inspect inserted documents**

```javascript
db.users.find();
```

MongoDB returns an insertion result containing information about the inserted document identifiers.

# 🗁 Reading Documents

MongoDB provides the `find()` and `findOne()` methods for retrieving documents.

**Retrieve all documents**

```javascript
db.users.find();
```

**Retrieve one document**

```javascript
db.users.findOne();
```

**Find documents using a filter**

```javascript
db.users.find({
  age: 25
});
```

**Find a document by `_id`**

```javascript
db.users.findOne({
  _id: ObjectId("65a123456789abcdef123456")
});
```

**Find documents using comparison operators**

```javascript
db.users.find({
  age: {
    $gte: 18
  }
});
```

This retrieves documents where the age is greater than or equal to 18.

# 🗁 Updating Documents

MongoDB supports updating existing document fields.

**Update one document**

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      age: 26
    }
  }
);
```

**Update multiple documents**

```javascript
db.users.updateMany(
  {
    isActive: false
  },
  {
    $set: {
      status: "inactive"
    }
  }
);
```

**Replace a complete document**

```javascript
db.users.replaceOne(
  {
    email: "alice@example.com"
  },
  {
    name: "Alice Smith",
    email: "alice@example.com",
    age: 27
  }
);
```

Replacement operations replace the existing document's contents, except for its immutable `_id` field when retained.

Use update operators such as `$set` when changing selected fields rather than replacing the entire document.

# 🗁 Deleting Documents

MongoDB provides methods for deleting documents.

**Delete one document**

```javascript
db.users.deleteOne({
  email: "alice@example.com"
});
```

**Delete multiple documents**

```javascript
db.users.deleteMany({
  isActive: false
});
```

**Delete all documents in a collection**

```javascript
db.users.deleteMany({});
```

The last operation removes all documents but keeps the collection itself.

# 🗁 Embedded Documents

MongoDB documents can contain other documents as field values.

This is called an embedded document or nested document.

Example:

```javascript
{
  name: "Alice",
  email: "alice@example.com",
  address: {
    street: "Road 10",
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

The `address` field contains another document.

**Query an embedded field**

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

MongoDB uses dot notation to access nested fields.

**Update an embedded field**

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      "address.city": "Chattogram"
    }
  }
);
```

Embedded documents are useful for storing related information together.

# 🗁 Arrays in Documents

A document can contain arrays of values.

Example:

```javascript
{
  name: "John",
  skills: [
    "JavaScript",
    "Node.js",
    "MongoDB"
  ]
}
```

Arrays can also contain embedded documents.

```javascript
{
  name: "Alice",
  addresses: [
    {
      city: "Dhaka",
      country: "Bangladesh"
    },
    {
      city: "London",
      country: "United Kingdom"
    }
  ]
}
```

**Query an array element**

```javascript
db.users.find({
  skills: "MongoDB"
});
```

This matches documents whose `skills` array contains `"MongoDB"`.

**Query an embedded document inside an array**

```javascript
db.users.find({
  "addresses.city": "Dhaka"
});
```

MongoDB supports powerful array and embedded-document queries.

# 🗁 Flexible Document Structure

MongoDB collections do not require every document to have exactly the same fields by default.

For example, these documents can exist in the same collection:

```javascript
{
  name: "Alice",
  age: 25,
  email: "alice@example.com"
}
```

```javascript
{
  name: "Bob",
  age: 30,
  phone: "+8801000000000"
}
```

The documents have different fields, but both belong to the same collection.

This flexibility is useful when application data evolves or when different records have different optional attributes.

However, flexible structure does not mean that schema design is unnecessary.

Applications should maintain consistency through validation, application-level rules, and appropriate data modeling.

# 🗁 Document Size Limit

MongoDB has a maximum BSON document size of 16 MiB.

This limit applies to the encoded BSON document, not merely the size of its JSON representation.

Large binary files and other large objects should generally be stored using an appropriate storage solution, such as GridFS, object storage, or a dedicated file service.

A document should contain data that logically belongs together rather than becoming an unlimited container for unrelated information.

# 🗁 Document Atomicity

MongoDB guarantees atomicity at the single-document level.

This means that an update to one document is atomic: other operations do not observe a partially applied document update.

Example:

```javascript
db.accounts.updateOne(
  {
    _id: 1001
  },
  {
    $inc: {
      balance: -500
    }
  }
);
```

The update to the document is atomic.

If an operation must modify multiple documents as one indivisible unit, a multi-document transaction may be required.

MongoDB also supports atomic operations on multiple fields within a single document.

# 🗁 Document Design Considerations

Good document design is important for application performance and maintainability.

Consider these principles:

* Group related data when it is commonly accessed together.
* Use embedded documents for suitable one-to-one and one-to-few relationships.
* Use references when related data is large, shared, or independently managed.
* Avoid unbounded arrays that can grow indefinitely.
* Keep frequently updated data and independently managed data in appropriate structures.
* Use consistent field names and data types.
* Include meaningful timestamps such as `createdAt` and `updatedAt` when needed.
* Consider the 16 MiB BSON document size limit.
* Apply schema validation where appropriate.

Document modeling decisions should reflect actual query patterns and application requirements.

# 🗁 Practical Example: User Document

Consider a user management application.

A user document might look like this:

```javascript
{
  _id: ObjectId(),
  name: "Muhammad",
  email: "muhammad@example.com",
  passwordHash: "hashed-password",
  age: 28,
  isActive: true,

  profile: {
    bio: "Software Engineer",
    website: "https://example.com"
  },

  skills: [
    "JavaScript",
    "TypeScript",
    "Node.js",
    "MongoDB"
  ],

  address: {
    city: "Dhaka",
    country: "Bangladesh"
  },

  createdAt: new Date(),
  updatedAt: new Date()
}
```

This document demonstrates:

* ObjectId identifiers.
* String and numeric fields.
* Boolean values.
* Embedded documents.
* Arrays.
* Date values.

In a real application, password credentials should be stored as securely generated password hashes, never as plaintext passwords.

# 🗁 Practical Exercises

**Exercise: Create a User Document**

Create a `users` collection and insert a document containing:

* Name.
* Email.
* Age.
* Active status.
* Skills array.
* Address embedded document.
* Creation date.

**Exercise: Create Multiple Documents**

Insert at least five user documents with different values.

Include optional fields in some documents to explore flexible document structure.

**Exercise: Query Documents**

* Retrieve all users.
* Find users by email.
* Find users older than 25.
* Find users with a particular skill.
* Find users living in Dhaka.

**Exercise: Update Documents**

* Change a user's email.
* Update an embedded address field.
* Add a skill to an array.
* Change the active status of multiple users.

**Exercise: Delete Documents**

* Delete one user by email.
* Delete inactive users.
* Verify that the collection still exists.

**Exercise: Explore ObjectId**

* Generate a new ObjectId.
* Convert it to a string.
* Inspect its timestamp.
* Insert a document with a custom `_id`.

# 🗁 Knowledge Check

* What is a MongoDB document?
* What is the difference between a document and a relational database row?
* What is BSON?
* What is the purpose of the `_id` field?
* How large is a standard MongoDB document allowed to be?
* What information does an ObjectId contain?
* Can documents in the same collection have different fields?
* What is an embedded document?
* How do you query a nested field?
* What is the difference between `insertOne()` and `insertMany()`?
* What does single-document atomicity mean?
* When should you consider references instead of embedded documents?

# 🗁 Key Takeaways

* Documents are the fundamental data records in MongoDB.
* Documents contain field-value pairs represented using BSON.
* Every collection document requires a unique `_id` field.
* ObjectId is MongoDB's default automatically generated identifier.
* Documents can contain nested documents and arrays.
* MongoDB supports CRUD operations on documents.
* Collections provide flexible document structures by default.
* MongoDB guarantees single-document atomicity.
* The maximum BSON document size is 16 MiB.
* Effective document design should consider application access patterns, relationships, and data growth.

# 🗁 Further Reading

* MongoDB Documents: <https://www.mongodb.com/docs/manual/core/document/>
* BSON Types: <https://www.mongodb.com/docs/manual/reference/bson-types/>
* ObjectId: <https://www.mongodb.com/docs/manual/reference/method/ObjectId/>
* Insert Documents: <https://www.mongodb.com/docs/manual/tutorial/insert-documents/>
* Query Documents: <https://www.mongodb.com/docs/manual/tutorial/query-documents/>
* Update Documents: <https://www.mongodb.com/docs/manual/tutorial/update-documents/>
* Delete Documents: <https://www.mongodb.com/docs/manual/tutorial/remove-documents/>
* Document Size Limit: <https://www.mongodb.com/docs/manual/reference/limits/>
