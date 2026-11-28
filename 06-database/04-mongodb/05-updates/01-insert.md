# MongoDB Insert Documents

Inserting documents is the process of adding new records to a MongoDB collection.

MongoDB stores data as BSON documents, which are structurally similar to JSON objects but support additional data types.

MongoDB provides several methods for inserting documents:

* `insertOne()` — inserts a single document.
* `insertMany()` — inserts multiple documents.
* `bulkWrite()` — executes multiple write operations in one request.

These operations are fundamental to application development because they allow applications to create users, products, orders, transactions, and other records.

# 🗁 Understanding Document Insertion

A MongoDB document consists of key-value pairs.

Example:

```javascript
{
  name: "Alice",
  email: "alice@example.com",
  age: 25,
  active: true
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
* Other BSON-supported types.

Documents are inserted into collections.

Basic syntax:

```javascript
db.collection.insertOne(document);
```

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: 25,
  active: true
});
```

MongoDB inserts the document into the `users` collection.

# 🗁 Understanding the _id Field

Every MongoDB document requires a unique `_id` field.

If you do not provide `_id`, MongoDB automatically generates an ObjectId.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

A stored document looks like:

```javascript
{
  _id: ObjectId("..."),
  name: "Alice",
  email: "alice@example.com"
}
```

The `_id` field:

* Uniquely identifies a document within its collection.
* Has a unique index by default.
* Cannot be changed after insertion.
* Can contain different BSON types.
* Is automatically generated as an ObjectId when omitted.

You can also provide a custom `_id`.

```javascript
db.users.insertOne({
  _id: "USER-001",
  name: "Alice",
  email: "alice@example.com"
});
```

Custom identifiers can be useful when integrating MongoDB with external systems or implementing application-specific identifier schemes.

# 🗁 insertOne()

The `insertOne()` method inserts one document into a collection.

Syntax:

```javascript
db.collection.insertOne(
  document,
  options
);
```

Example:

```javascript
db.products.insertOne({
  name: "Mechanical Keyboard",
  price: 85,
  category: "Electronics",
  stock: 20
});
```

Example result:

```javascript
{
  acknowledged: true,
  insertedId: ObjectId("...")
}
```

Important result properties:

| Property | Description |
| --- | --- |
| `acknowledged` | Indicates whether the write was acknowledged. |
| `insertedId` | Identifier of the inserted document. |

The `insertedId` can be used to retrieve the newly inserted document.

```javascript
const result = db.products.insertOne({
  name: "Wireless Mouse",
  price: 25
});

db.products.findOne({
  _id: result.insertedId
});
```

# 🗁 insertMany()

The `insertMany()` method inserts multiple documents into a collection.

Syntax:

```javascript
db.collection.insertMany(
  documents,
  options
);
```

Example:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    price: 1200,
    category: "Electronics",
    stock: 10
  },
  {
    name: "Keyboard",
    price: 85,
    category: "Electronics",
    stock: 20
  },
  {
    name: "Office Chair",
    price: 150,
    category: "Furniture",
    stock: 15
  }
]);
```

Example result:

```javascript
{
  acknowledged: true,
  insertedIds: {
    "0": ObjectId("..."),
    "1": ObjectId("..."),
    "2": ObjectId("...")
  }
}
```

MongoDB generates an ObjectId for each document that does not already contain `_id`.

The returned `insertedIds` object maps the original input array indexes to their corresponding identifiers.

# 🗁 Ordered and Unordered Inserts

MongoDB supports ordered and unordered insertion through the `ordered` option of `insertMany()`.

**Ordered Inserts**

By default, `ordered` is `true`.

```javascript
db.users.insertMany([
  {
    _id: 1,
    name: "Alice"
  },
  {
    _id: 2,
    name: "Bob"
  },
  {
    _id: 1,
    name: "Charlie"
  },
  {
    _id: 3,
    name: "David"
  }
]);
```

The third document causes a duplicate `_id` error.

With ordered insertion:

* MongoDB processes documents in input order.
* Processing stops after the first write error.
* Documents inserted before the error remain inserted.
* Documents after the error are not processed.

**Unordered Inserts**

Set `ordered` to `false` to allow MongoDB to continue processing other documents after an individual write error.

```javascript
db.users.insertMany(
  [
    {
      _id: 1,
      name: "Alice"
    },
    {
      _id: 2,
      name: "Bob"
    },
    {
      _id: 1,
      name: "Charlie"
    },
    {
      _id: 3,
      name: "David"
    }
  ],
  {
    ordered: false
  }
);
```

MongoDB attempts the remaining insert operations even when one operation fails.

The duplicate `_id` still causes an error, but other valid documents can be inserted.

| Feature | Ordered | Unordered |
| --- | --- | --- |
| Default | Yes | No |
| Processing order | Input order | Not guaranteed |
| Stops after write error | Yes | No |
| Suitable for | Order-dependent writes | Independent bulk inserts |

Unordered insertion can improve throughput in suitable workloads, but it does not guarantee atomicity.

# 🗁 Inserting Nested Documents

MongoDB supports embedded documents.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  address: {
    street: "Road 12",
    city: "Dhaka",
    country: "Bangladesh"
  }
});
```

The `address` field contains another document.

Nested documents can represent structured information such as:

* Addresses.
* Contact details.
* Product specifications.
* Customer profiles.
* Configuration settings.

# 🗁 Inserting Arrays

Documents can contain arrays of values or embedded documents.

**Array of Primitive Values**

```javascript
db.users.insertOne({
  name: "Alice",
  skills: [
    "JavaScript",
    "Node.js",
    "MongoDB"
  ]
});
```

**Array of Embedded Documents**

```javascript
db.orders.insertOne({
  orderNumber: "ORD-1001",
  items: [
    {
      product: "Laptop",
      quantity: 1,
      price: 1200
    },
    {
      product: "Mouse",
      quantity: 2,
      price: 25
    }
  ]
});
```

Arrays are useful for storing related values within a single document.

# 🗁 Inserting BSON Data Types

MongoDB supports BSON data types beyond ordinary JSON values.

**ObjectId**

```javascript
db.users.insertOne({
  _id: ObjectId(),
  name: "Alice"
});
```

**Date**

```javascript
db.events.insertOne({
  title: "Conference",
  eventDate: ISODate("2026-12-15T09:00:00Z")
});
```

**Decimal128**

```javascript
db.products.insertOne({
  name: "Premium Product",
  price: NumberDecimal("199.99")
});
```

**Int32**

```javascript
db.products.insertOne({
  name: "Basic Product",
  stock: NumberInt(100)
});
```

**Int64**

```javascript
db.transactions.insertOne({
  reference: "TXN-001",
  amountInCents: NumberLong("9000000000")
});
```

Using appropriate BSON types helps preserve data semantics and avoid unintended type conversions.

# 🗁 Inserting Documents with Date Values

MongoDB stores dates using the BSON Date type.

Example:

```javascript
db.orders.insertOne({
  customer: "Alice",
  orderDate: new Date()
});
```

This stores the current date and time.

You can also specify a particular date:

```javascript
db.orders.insertOne({
  customer: "Bob",
  orderDate: ISODate("2026-11-24T10:30:00Z")
});
```

BSON Date values represent milliseconds since the Unix epoch and are stored as UTC timestamps.

When designing applications, consistently handle timezone conversion at the application boundary.

# 🗁 Insert Options

Insertion methods support options that influence write behavior.

Common options include:

| Option | Description |
| --- | --- |
| `ordered` | Controls ordered or unordered processing in `insertMany()`. |
| `writeConcern` | Controls the requested level of write acknowledgment and durability. |
| `bypassDocumentValidation` | Allows a write to bypass collection-level schema validation when permitted. |
| `comment` | Associates a comment with the operation for monitoring and diagnostics. |

Example:

```javascript
db.users.insertOne(
  {
    name: "Alice",
    email: "alice@example.com"
  },
  {
    writeConcern: {
      w: "majority"
    },
    comment: "Create user record"
  }
);
```

The `majority` write concern requests acknowledgment after the write has been applied to a majority of voting members.

Write concern behavior depends on the deployment configuration.

# 🗁 Schema Validation During Insertion

MongoDB is flexible about document structure, but collections can enforce schema validation rules.

Example:

```javascript
db.createCollection("employees", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "email",
        "age"
      ],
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
  },
  validationAction: "error"
});
```

Valid insertion:

```javascript
db.employees.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: NumberInt(25)
});
```

Invalid insertion:

```javascript
db.employees.insertOne({
  name: "Bob",
  email: "bob@example.com",
  age: "twenty"
});
```

The second insertion is rejected because `age` must be an integer.

Schema validation helps maintain consistent document structures even though MongoDB does not require a predefined relational schema.

# 🗁 Bulk Write Operations

The `bulkWrite()` method executes multiple write operations through one method call.

It supports:

* `insertOne`
* `updateOne`
* `updateMany`
* `replaceOne`
* `deleteOne`
* `deleteMany`

Example:

```javascript
db.products.bulkWrite([
  {
    insertOne: {
      document: {
        name: "Laptop",
        price: 1200
      }
    }
  },
  {
    insertOne: {
      document: {
        name: "Mouse",
        price: 25
      }
    }
  }
]);
```

Bulk operations are useful when an application needs to perform several write operations efficiently.

They can also combine different operation types:

```javascript
db.products.bulkWrite([
  {
    insertOne: {
      document: {
        name: "Keyboard",
        price: 85
      }
    }
  },
  {
    updateOne: {
      filter: {
        name: "Laptop"
      },
      update: {
        $set: {
          price: 1150
        }
      }
    }
  },
  {
    deleteOne: {
      filter: {
        name: "Old Mouse"
      }
    }
  }
]);
```

Bulk writes can use ordered or unordered execution:

```javascript
db.products.bulkWrite(
  [
    {
      insertOne: {
        document: {
          name: "Monitor",
          price: 300
        }
      }
    },
    {
      insertOne: {
        document: {
          name: "Webcam",
          price: 70
        }
      }
    }
  ],
  {
    ordered: false
  }
);
```

Bulk writes are not automatically atomic across all operations. Use transactions when multiple operations must succeed or fail together.

# 🗁 Inserting Documents with the Node.js Driver

Backend applications commonly insert documents using the official MongoDB Node.js driver.

**Insert One**

```javascript
const result = await db
  .collection("users")
  .insertOne({
    name: "Alice",
    email: "alice@example.com",
    active: true
  });

console.log(result.insertedId);
```

**Insert Many**

```javascript
const result = await db
  .collection("products")
  .insertMany([
    {
      name: "Laptop",
      price: 1200
    },
    {
      name: "Keyboard",
      price: 85
    }
  ]);

console.log(result.insertedIds);
```

**Insert with a Custom Identifier**

```javascript
import { ObjectId } from "mongodb";

const result = await db
  .collection("users")
  .insertOne({
    _id: new ObjectId(),
    name: "Alice",
    email: "alice@example.com"
  });
```

The driver also accepts ordinary JavaScript objects and handles BSON serialization.

# 🗁 Building a Create API Endpoint

Consider a REST API endpoint that creates a user.

Example using Express and the MongoDB Node.js driver:

```javascript
app.post("/users", async (req, res) => {
  try {
    const {
      name,
      email,
      age
    } = req.body;

    if (!name || !email || !Number.isInteger(age)) {
      return res.status(400).json({
        message: "Invalid user data"
      });
    }

    const result = await db
      .collection("users")
      .insertOne({
        name,
        email,
        age,
        createdAt: new Date()
      });

    return res.status(201).json({
      message: "User created successfully",
      userId: result.insertedId
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({
        message: "A user with this unique value already exists"
      });
    }

    return res.status(500).json({
      message: "Unable to create user"
    });
  }
});
```

This example demonstrates:

* Receiving data from an HTTP request.
* Validating input.
* Inserting a document.
* Generating a creation timestamp.
* Returning the inserted identifier.
* Handling duplicate-key errors.

A production implementation should also validate email formats, normalize input, enforce authorization, and use appropriate database constraints.

# 🗁 Handling Duplicate Key Errors

MongoDB enforces uniqueness for the `_id` field and for fields covered by unique indexes.

Example:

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

Attempting to insert two users with the same email causes a duplicate-key error.

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});

db.users.insertOne({
  name: "Bob",
  email: "alice@example.com"
});
```

The second operation fails because the email already exists.

Duplicate-key errors commonly use error code `11000`.

In application code, handle this error and return an appropriate response instead of treating every database error as an internal server failure.

# 🗁 Write Concern and Acknowledgment

Write concern specifies the level of acknowledgment requested from MongoDB for a write operation.

Example:

```javascript
db.users.insertOne(
  {
    name: "Alice"
  },
  {
    writeConcern: {
      w: "majority"
    }
  }
);
```

Important write concern settings:

| Setting | Meaning |
| --- | --- |
| `w: 0` | Requests no acknowledgment. |
| `w: 1` | Requests acknowledgment from the primary. |
| `w: "majority"` | Requests acknowledgment from a majority of voting members. |
| `j: true` | Requests acknowledgment that the write has been written to the journal, subject to deployment and storage configuration. |
| `wtimeout` | Sets a time limit for satisfying the requested write concern. |

Example:

```javascript
db.users.insertOne(
  {
    name: "Alice"
  },
  {
    writeConcern: {
      w: "majority",
      wtimeout: 5000
    }
  }
);
```

A write concern timeout does not necessarily mean the write was rolled back. The write may have been applied even though the requested acknowledgment was not received in time.

# 🗁 Common Insertion Errors

**Duplicate `_id`**

Two documents cannot share the same `_id` value in a collection.

**Duplicate Unique Index Value**

A unique index prevents duplicate indexed values according to its configured behavior.

**Schema Validation Failure**

A document may be rejected if it violates collection validation rules.

**Invalid BSON Values**

Unsupported or incorrectly constructed values can cause serialization or validation errors.

**Document Size Limit**

MongoDB documents have a maximum BSON document size of 16 MiB.

**Write Concern Error**

A write may be applied without satisfying the requested acknowledgment level.

**Network or Connection Failure**

The client may lose connectivity during a write. In some cases, the client may not know whether the operation succeeded.

Applications should design retry behavior carefully, particularly for operations that might otherwise create duplicate records.

# 🗁 Insertion Best Practices

* Validate incoming data before inserting it.
* Use appropriate BSON data types.
* Allow MongoDB to generate ObjectIds unless a custom identifier is required.
* Create unique indexes for fields that must be unique.
* Use `insertMany()` for suitable multi-document insertion workloads.
* Use unordered insertion when documents can be processed independently.
* Use `bulkWrite()` for mixed or grouped write operations.
* Choose write concern according to durability and availability requirements.
* Keep document sizes within MongoDB's limits.
* Avoid inserting untrusted request objects directly.
* Use schema validation for important data constraints.
* Handle duplicate-key and validation errors explicitly.
* Use transactions when multiple writes require atomicity.

# 🗁 Practical Exercises

Create a collection:

```javascript
db.createCollection("students");
```

**Exercise: insertOne()**

* Insert a student with name, email, age, and department.
* Insert another student with a custom `_id`.
* Insert a student with an embedded address document.
* Insert a student with a BSON Date field.

**Exercise: insertMany()**

* Insert five students in one operation.
* Include arrays of skills.
* Include embedded academic records.
* Inspect the returned `insertedIds`.

**Exercise: Ordered and Unordered Inserts**

* Attempt to insert duplicate `_id` values using the default ordered behavior.
* Observe which documents are inserted.
* Repeat using `ordered: false`.
* Compare the results.

**Exercise: BSON Data Types**

Insert documents containing:

* ObjectId.
* Date.
* Int32.
* Int64.
* Decimal128.
* Arrays.
* Embedded documents.

Inspect the stored BSON types using `$type`.

**Exercise: Schema Validation**

* Create a collection with a JSON Schema validator.
* Require `name`, `email`, and `age`.
* Require `name` and `email` to be strings.
* Require `age` to be an integer greater than or equal to 18.
* Attempt valid and invalid insertions.

**Exercise: Bulk Write**

* Insert three products.
* Update an existing product.
* Delete an obsolete product.
* Execute the operations using `bulkWrite()`.

**Exercise: Backend API**

Build a Node.js endpoint that:

* Accepts a user registration request.
* Validates name, email, and age.
* Inserts a user document.
* Generates `createdAt`.
* Returns the inserted `_id`.
* Handles duplicate email errors.

# 🗁 Knowledge Check

* What is a MongoDB document?
* What does `insertOne()` do?
* What does `insertMany()` do?
* What is the purpose of `_id`?
* How does MongoDB generate ObjectIds?
* What does `insertedId` represent?
* What does `insertedIds` contain?
* What is the difference between ordered and unordered insertion?
* What happens when an ordered insert encounters an error?
* Can an unordered insert continue after a duplicate-key error?
* How do you insert nested documents?
* How do you insert arrays of embedded documents?
* How do you insert BSON Date and Decimal128 values?
* What is collection schema validation?
* What is `bulkWrite()`?
* Is a bulk write automatically atomic?
* What does write concern control?
* What does `w: "majority"` mean?
* What does MongoDB error code `11000` indicate?
* What is the maximum BSON document size?

# 🗁 Key Takeaways

* MongoDB stores records as BSON documents.
* `insertOne()` inserts a single document.
* `insertMany()` inserts multiple documents.
* MongoDB generates `_id` automatically when it is omitted.
* Ordered insertion stops after a write error.
* Unordered insertion continues attempting remaining operations.
* Documents can contain nested objects and arrays.
* BSON supports specialized data types such as ObjectId, Date, and Decimal128.
* Schema validation can enforce document structure.
* `bulkWrite()` combines multiple write operations.
* Write concern controls the requested acknowledgment level.
* Unique indexes prevent duplicate values.
* Input validation and explicit error handling are essential for reliable applications.

# 🗁 Further Reading

* Insert Documents: <https://www.mongodb.com/docs/manual/tutorial/insert-documents/>
* `insertOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.insertOne/>
* `insertMany()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.insertMany/>
* `bulkWrite()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.bulkWrite/>
* BSON Types: <https://www.mongodb.com/docs/manual/reference/bson-types/>
* Schema Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/>
* Write Concern: <https://www.mongodb.com/docs/manual/reference/write-concern/>
* Unique Indexes: <https://www.mongodb.com/docs/manual/core/index-unique/>
* Node.js Driver Insert Documents: <https://www.mongodb.com/docs/drivers/node/current/crud/insert/>
