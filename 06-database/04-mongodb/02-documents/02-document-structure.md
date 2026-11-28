# MongoDB Document Structure

MongoDB documents are flexible, hierarchical data structures composed of field-value pairs.

A document can contain primitive values, nested documents, arrays, and combinations of different BSON data types.

Understanding document structure is essential for designing efficient data models, writing queries, updating nested fields, and managing relationships between data.

This guide explores MongoDB document organization, field structures, nested data, arrays, field paths, and practical document design.

# 🗁 Basic Document Structure

A MongoDB document consists of fields and their corresponding values.

General structure:

```javascript
{
  fieldName1: value1,
  fieldName2: value2,
  fieldName3: value3
}
```

Example:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Alice",
  age: 25,
  email: "alice@example.com",
  isActive: true
}
```

The document contains:

* `_id`: Unique document identifier.
* `name`: String value.
* `age`: Numeric value.
* `email`: String value.
* `isActive`: Boolean value.

A document is similar to a JSON object, but MongoDB stores documents internally using BSON.

# 🗁 Field Names and Values

Each document field has a name and a value.

```javascript
{
  name: "John",
  age: 30,
  city: "Dhaka"
}
```

Here:

| Field Name | Value |
| --- | --- |
| `name` | `"John"` |
| `age` | `30` |
| `city` | `"Dhaka"` |

Field names must be strings.

Field names are case-sensitive:

```javascript
{
  name: "Alice",
  Name: "Bob",
  NAME: "Charlie"
}
```

These are three distinct fields.

**Field naming recommendations**

* Use descriptive field names.
* Maintain consistent naming conventions.
* Prefer predictable field structures.
* Avoid unnecessary abbreviations.
* Use camelCase or snake_case consistently.
* Avoid field names containing periods or starting with `$` because these characters have special significance in MongoDB operations and may be restricted in certain contexts.

# 🗁 Supported Value Structures

MongoDB documents can contain several kinds of values.

**Primitive values**

```javascript
{
  name: "Alice",
  age: 25,
  salary: 50000,
  isActive: true
}
```

**Null values**

```javascript
{
  name: "Alice",
  middleName: null
}
```

**Arrays**

```javascript
{
  skills: [
    "JavaScript",
    "Node.js",
    "MongoDB"
  ]
}
```

**Embedded documents**

```javascript
{
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

**Mixed structures**

```javascript
{
  name: "Alice",
  age: 25,
  skills: [
    "JavaScript",
    "MongoDB"
  ],
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  isActive: true
}
```

MongoDB allows different BSON data types to coexist within a document.

# 🗁 Embedded Document Structure

An embedded document is a document stored as the value of another document's field.

It is also called a nested document.

Example:

```javascript
{
  name: "Alice",
  email: "alice@example.com",
  address: {
    street: "Road 10",
    city: "Dhaka",
    postalCode: "1205",
    country: "Bangladesh"
  }
}
```

The `address` field contains another document.

**Access nested fields using dot notation**

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

**Access a nested field in an expression**

```javascript
db.users.find({
  "address.country": "Bangladesh"
});
```

**Update a nested field**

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

**Project selected nested fields**

```javascript
db.users.find(
  {},
  {
    name: 1,
    "address.city": 1,
    _id: 0
  }
);
```

Dot notation allows MongoDB to access fields inside nested documents without retrieving or replacing the entire parent document.

# 🗁 Nested Documents Within Nested Documents

MongoDB supports multiple levels of nesting.

Example:

```javascript
{
  name: "Alice",

  profile: {
    personal: {
      firstName: "Alice",
      lastName: "Smith"
    },

    contact: {
      email: "alice@example.com",
      phone: "+8801000000000"
    }
  }
}
```

To access a deeply nested field:

```javascript
db.users.find({
  "profile.contact.email": "alice@example.com"
});
```

To update it:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "profile.contact.phone": "+8802000000000"
    }
  }
);
```

Deep nesting is supported, but excessive nesting can make queries, updates, and application code more complicated.

Design nesting according to actual application access patterns.

# 🗁 Array Structure

An array stores multiple values in a single document field.

Example:

```javascript
{
  name: "John",
  skills: [
    "JavaScript",
    "TypeScript",
    "Node.js",
    "MongoDB"
  ]
}
```

MongoDB supports arrays containing:

* Strings.
* Numbers.
* Booleans.
* Dates.
* ObjectIds.
* Embedded documents.
* Other supported BSON values.

**Array of numbers**

```javascript
{
  scores: [85, 90, 78, 95]
}
```

**Array of strings**

```javascript
{
  tags: [
    "backend",
    "database",
    "mongodb"
  ]
}
```

**Array of embedded documents**

```javascript
{
  orders: [
    {
      orderId: 1001,
      amount: 2500
    },
    {
      orderId: 1002,
      amount: 3500
    }
  ]
}
```

# 🗁 Querying Arrays

MongoDB provides array query operators and dot notation.

**Find documents containing a particular value**

```javascript
db.users.find({
  skills: "MongoDB"
});
```

**Find documents containing all specified values**

```javascript
db.users.find({
  skills: {
    $all: ["JavaScript", "MongoDB"]
  }
});
```

**Find documents with at least one matching element**

```javascript
db.users.find({
  scores: {
    $gte: 90
  }
});
```

This matches documents where at least one array element satisfies the condition.

**Find documents with an array of a particular size**

```javascript
db.users.find({
  skills: {
    $size: 4
  }
});
```

**Find embedded documents using `$elemMatch`**

```javascript
db.users.find({
  orders: {
    $elemMatch: {
      amount: {
        $gte: 3000
      }
    }
  }
});
```

`$elemMatch` ensures that the specified conditions are satisfied by the same array element.

# 🗁 Array Indexing

MongoDB uses zero-based indexing to access array elements through dot notation.

Example document:

```javascript
{
  name: "Alice",
  skills: [
    "JavaScript",
    "TypeScript",
    "MongoDB"
  ]
}
```

Access the first array element:

```javascript
db.users.find({
  "skills.0": "JavaScript"
});
```

Access the second array element:

```javascript
db.users.find({
  "skills.1": "TypeScript"
});
```

The index `0` represents the first element.

# 🗁 Arrays of Embedded Documents

Arrays can contain multiple structured documents.

Example:

```javascript
{
  name: "Alice",

  addresses: [
    {
      type: "home",
      city: "Dhaka",
      country: "Bangladesh"
    },
    {
      type: "office",
      city: "Chattogram",
      country: "Bangladesh"
    }
  ]
}
```

**Query an embedded array field**

```javascript
db.users.find({
  "addresses.city": "Dhaka"
});
```

**Find an address matching multiple conditions**

```javascript
db.users.find({
  addresses: {
    $elemMatch: {
      type: "home",
      city: "Dhaka"
    }
  }
});
```

**Update a matching embedded array element**

```javascript
db.users.updateOne(
  {
    name: "Alice",
    "addresses.type": "home"
  },
  {
    $set: {
      "addresses.$.city": "Sylhet"
    }
  }
);
```

The positional `$` operator updates the first matching array element associated with the query.

# 🗁 Missing Fields vs Null Values

MongoDB distinguishes between a field that does not exist and a field whose value is `null`.

Consider these documents:

```javascript
{
  name: "Alice",
  middleName: null
}
```

```javascript
{
  name: "Bob"
}
```

In the first document, `middleName` exists and contains `null`.

In the second document, `middleName` does not exist.

**Find documents where the field is null or missing**

```javascript
db.users.find({
  middleName: null
});
```

**Find documents where the field explicitly exists and is null**

```javascript
db.users.find({
  middleName: {
    $type: "null"
  }
});
```

**Find documents where the field does not exist**

```javascript
db.users.find({
  middleName: {
    $exists: false
  }
});
```

**Find documents where the field exists**

```javascript
db.users.find({
  middleName: {
    $exists: true
  }
});
```

This distinction matters when designing optional fields, validation rules, and application logic.

# 🗁 Document Structure and Data Types

MongoDB documents use BSON data types.

Some common BSON types include:

| BSON Type | Example | Description |
| --- | --- | --- |
| String | `"Alice"` | Text |
| Double | `25.5` | Floating-point number |
| Int32 | `NumberInt(25)` | 32-bit integer |
| Int64 | `NumberLong("9000000000")` | 64-bit integer |
| Decimal128 | `NumberDecimal("99.99")` | Decimal precision |
| Boolean | `true` | Logical value |
| ObjectId | `ObjectId()` | Unique identifier |
| Date | `new Date()` | Date and time |
| Array | `[1, 2, 3]` | Ordered collection |
| Object | `{ city: "Dhaka" }` | Embedded document |
| Null | `null` | Null value |
| Binary | `BinData()` | Binary data |

**Inspect the BSON type of a field**

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      ageType: {
        $type: "$age"
      }
    }
  }
]);
```

This aggregation returns the BSON type of the `age` field.

# 🗁 Document Structure and JSON

MongoDB documents resemble JSON objects, but BSON provides additional data types and binary encoding.

JSON example:

```json
{
  "name": "Alice",
  "age": 25,
  "isActive": true
}
```

MongoDB BSON-oriented representation:

```javascript
{
  name: "Alice",
  age: NumberInt(25),
  isActive: true,
  createdAt: new Date()
}
```

Important differences:

* BSON supports types such as ObjectId, Date, Decimal128, and binary data.
* BSON is a binary-encoded representation.
* BSON includes type information for document fields.
* BSON supports efficient traversal and serialization for MongoDB operations.

The MongoDB shell accepts JavaScript object syntax, while JSON requires quoted property names and does not support JavaScript expressions such as `new Date()`.

# 🗁 Document Size and Nesting Limits

MongoDB imposes structural limits to prevent documents from becoming excessively large or deeply nested.

Important limits include:

| Limit | Value |
| --- | ---: |
| Maximum BSON document size | 16 MiB |
| Maximum BSON nesting depth | 100 levels |

The BSON document size includes the encoded structure and field names, not just the values.

These limits influence data modeling decisions.

For example, an application that stores an unlimited number of activity records inside a single document can eventually exceed the document size limit.

Instead, independently growing records should often be stored in separate documents or collections.

# 🗁 Document Structure and Schema Validation

MongoDB collections are flexible by default, but document structures can be validated.

MongoDB supports JSON Schema-based validation through `$jsonSchema`.

Example:

```javascript
db.createCollection("users", {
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
          bsonType: "string",
          description: "Name must be a string"
        },

        email: {
          bsonType: "string",
          description: "Email must be a string"
        },

        age: {
          bsonType: "int",
          minimum: 18,
          description: "Age must be an integer of at least 18"
        }
      }
    }
  }
});
```

This validator requires `name`, `email`, and `age`, and checks their BSON types and the minimum age.

Insert a valid document:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: NumberInt(25)
});
```

An invalid document that violates the validation rules is rejected under the default error action.

Schema validation helps maintain data consistency even when different applications write to the same collection.

# 🗁 Document Design Patterns

Document structure should reflect how an application reads and writes its data.

**Embedded structure**

Use embedded documents when related data is commonly accessed together.

```javascript
{
  orderId: 1001,
  customer: {
    name: "Alice",
    email: "alice@example.com"
  },
  total: 2500
}
```

**Array structure**

Use arrays for bounded groups of related values.

```javascript
{
  productName: "Laptop",
  tags: [
    "electronics",
    "computer",
    "portable"
  ]
}
```

**Reference structure**

Use references when related data is independently managed or shared across multiple documents.

```javascript
{
  orderId: 1001,
  customerId: ObjectId("65a123456789abcdef123456"),
  total: 2500
}
```

**Avoid unbounded arrays**

An unbounded array grows continuously and may eventually create performance and document-size problems.

Instead of keeping every event inside one user document, store events in a separate collection:

```javascript
{
  _id: ObjectId(),
  userId: ObjectId("65a123456789abcdef123456"),
  event: "login",
  createdAt: new Date()
}
```

The right structure depends on relationship cardinality, data growth, and query patterns.

# 🗁 Practical Example: E-Commerce Order Document

An e-commerce order document can combine primitive fields, embedded documents, and arrays.

```javascript
{
  _id: ObjectId(),

  orderNumber: "ORD-1001",

  customer: {
    name: "Alice",
    email: "alice@example.com"
  },

  items: [
    {
      productId: ObjectId(),
      name: "Laptop",
      quantity: 1,
      unitPrice: 85000
    },
    {
      productId: ObjectId(),
      name: "Mouse",
      quantity: 2,
      unitPrice: 1200
    }
  ],

  shippingAddress: {
    street: "Road 10",
    city: "Dhaka",
    country: "Bangladesh"
  },

  payment: {
    method: "card",
    status: "paid"
  },

  totalAmount: 87400,

  status: "processing",

  createdAt: new Date(),
  updatedAt: new Date()
}
```

This structure demonstrates:

* Unique document identifiers.
* Primitive field values.
* Embedded customer information.
* Arrays of embedded product documents.
* Nested shipping and payment information.
* Date fields.

The order stores a snapshot of customer and product information that can be useful for historical records even when the original customer or product data changes.

# 🗁 Practical Exercises

**Exercise: Create Nested Documents**

Create a `users` collection containing:

* Name.
* Email.
* Profile information.
* Nested address.
* Contact information.

Insert at least three documents.

**Exercise: Create Arrays**

Add a `skills` array to each user.

Include different skills for different users.

**Exercise: Query Nested Fields**

* Find users in Dhaka.
* Find users with a particular email address.
* Find users whose profile contains a specific value.
* Retrieve only nested address fields.

**Exercise: Query Embedded Arrays**

Create an `orders` array containing multiple embedded documents.

* Find users with an order above a particular amount.
* Find users with an order matching multiple conditions using `$elemMatch`.
* Update one matching embedded order.

**Exercise: Handle Missing and Null Fields**

Insert documents with:

* A missing field.
* A field explicitly set to `null`.
* A field containing a regular value.

Use `$exists` and `$type` to distinguish them.

**Exercise: Apply Schema Validation**

Create a collection with a JSON Schema validator.

* Require a name and email.
* Require an integer age.
* Set a minimum age.
* Test valid and invalid documents.

# 🗁 Knowledge Check

* What are the basic components of a MongoDB document?
* What is an embedded document?
* How does dot notation access nested fields?
* What is the difference between an array and an embedded document?
* Why is `$elemMatch` useful?
* What does zero-based array indexing mean?
* What is the difference between a missing field and a null field?
* What is the maximum BSON document size?
* How does BSON differ from JSON?
* Why should unbounded arrays be avoided?
* What is the purpose of MongoDB schema validation?
* When should an application use references instead of embedded documents?

# 🗁 Key Takeaways

* MongoDB documents contain field-value pairs.
* Fields can store primitive values, arrays, and embedded documents.
* Dot notation accesses nested fields and array elements.
* `$elemMatch` matches multiple conditions against the same embedded array element.
* MongoDB distinguishes missing fields from fields containing `null`.
* BSON supports additional types beyond standard JSON.
* Documents have a 16 MiB size limit and a maximum nesting depth of 100 levels.
* Schema validation helps maintain consistent document structures.
* Effective document design depends on relationships, access patterns, and expected data growth.

# 🗁 Further Reading

* MongoDB Documents: <https://www.mongodb.com/docs/manual/core/document/>
* Embedded Documents: <https://www.mongodb.com/docs/manual/data-modeling/embedding/>
* Dot Notation: <https://www.mongodb.com/docs/manual/core/document/>
* Array Queries: <https://www.mongodb.com/docs/manual/tutorial/query-arrays/>
* `$elemMatch`: <https://www.mongodb.com/docs/manual/reference/operator/query/elemMatch/>
* BSON Types: <https://www.mongodb.com/docs/manual/reference/bson-types/>
* JSON Schema Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/>
* MongoDB Limits: <https://www.mongodb.com/docs/manual/reference/limits/>
