# BSON (Binary JSON)

BSON stands for **Binary JSON**. It is the binary-encoded data serialization format used by MongoDB to store and exchange documents.

MongoDB documents resemble JSON objects, but MongoDB uses BSON internally because it supports additional data types, stores type information, and provides efficient traversal and encoding.

Understanding BSON is important for working with MongoDB data types, application drivers, serialization, document storage, and database performance.

# 🗁 What Is BSON?

BSON is a binary representation of JSON-like documents.

A regular JSON document:

```json
{
  "name": "Alice",
  "age": 25,
  "isActive": true
}
```

A MongoDB document uses BSON internally to represent its fields and values.

BSON supports the familiar JSON data types along with additional types such as:

* ObjectId.
* Date.
* Binary data.
* Decimal128.
* 32-bit and 64-bit integers.
* Regular expressions.
* Timestamps.
* MinKey and MaxKey.

BSON is designed for efficient serialization, deserialization, and traversal of structured data.

# 🗁 Why MongoDB Uses BSON

JSON is widely used for data exchange, but it has limitations as a database storage format.

For example, standard JSON does not define dedicated types for:

* ObjectId.
* Date.
* Binary data.
* Decimal128.
* 64-bit integers.
* Regular expressions.

BSON addresses these limitations by providing a typed binary representation.

**Main benefits of BSON**

* Supports additional data types beyond standard JSON.
* Stores type information for document fields.
* Supports efficient encoding and decoding.
* Represents nested documents and arrays.
* Supports binary data.
* Provides a consistent format across MongoDB drivers and server operations.

# 🗁 JSON vs BSON

| Feature | JSON | BSON |
| --- | --- | --- |
| Format | Text-based | Binary-encoded |
| Human readability | Easily readable | Not directly readable |
| Strings | Supported | Supported |
| Numbers | General numeric syntax | Multiple numeric types |
| Boolean | Supported | Supported |
| Null | Supported | Supported |
| Arrays | Supported | Supported |
| Nested objects | Supported | Supported |
| ObjectId | No native type | Supported |
| Date | No native date type | Supported |
| Binary data | Requires encoding such as Base64 | Native binary type |
| Decimal128 | No native type | Supported |
| Field type information | Inferred from text representation | Encoded in BSON |
| Primary purpose | Data interchange | MongoDB document representation |

JSON is convenient for human-readable data exchange.

BSON is designed for MongoDB's document storage and communication requirements.

# 🗁 BSON Document Structure

A BSON document is a binary structure containing a length prefix, elements, and a terminating null byte.

Conceptually:

```text
+----------------------+-------------------------+--------------+
| Document Length      | Elements                | Null Byte    |
+----------------------+-------------------------+--------------+
```

Each element contains:

```text
+-------------+----------------+----------------+
| BSON Type   | Field Name     | Field Value    |
+-------------+----------------+----------------+
```

The BSON type identifies how the corresponding value is encoded.

For example:

```javascript
{
  name: "Alice",
  age: 25,
  isActive: true
}
```

Each field is encoded with its BSON type and value.

The document also contains information about its total encoded length.

# 🗁 BSON Data Types

MongoDB supports many BSON data types.

The most commonly used types are described below.

# 🗁 String

The String type stores textual data.

Example:

```javascript
{
  name: "Alice",
  email: "alice@example.com"
}
```

Strings are useful for:

* Names.
* Email addresses.
* Descriptions.
* Categories.
* Text labels.

# 🗁 Double

The Double type stores IEEE 754 double-precision floating-point numbers.

Example:

```javascript
{
  temperature: 36.5,
  rating: 4.75
}
```

In MongoDB Shell, ordinary JavaScript decimal number literals are generally represented as BSON doubles.

Floating-point numbers can introduce precision limitations, so they are not always appropriate for financial calculations.

# 🗁 Int32

The Int32 type stores signed 32-bit integers.

Example:

```javascript
{
  age: NumberInt(25),
  quantity: NumberInt(100)
}
```

Its numeric range is:

\[
-2^{31} \text{ to } 2^{31}-1
\]

Use Int32 when the value fits within this range and an explicit 32-bit integer representation is useful.

# 🗁 Int64

The Int64 type stores signed 64-bit integers.

Example:

```javascript
{
  views: NumberLong("9000000000")
}
```

Its numeric range is:

\[
-2^{63} \text{ to } 2^{63}-1
\]

Int64 is useful for large integer values such as counters and identifiers.

When working with 64-bit integers in JavaScript, be aware of JavaScript's safe integer precision limit. MongoDB drivers provide BSON-specific representations for values that exceed it.

# 🗁 Decimal128

Decimal128 stores decimal numbers using the IEEE 754 decimal floating-point format.

Example:

```javascript
{
  price: NumberDecimal("1250.50"),
  tax: NumberDecimal("187.58")
}
```

Decimal128 is useful for:

* Financial amounts.
* Currency calculations.
* Tax calculations.
* Decimal measurements requiring predictable decimal representation.

Unlike binary floating-point, Decimal128 can represent many decimal fractions exactly within its supported precision and range.

For monetary values, choose a suitable decimal representation and define application-level rounding rules.

# 🗁 Boolean

The Boolean type stores either `true` or `false`.

Example:

```javascript
{
  isActive: true,
  isVerified: false
}
```

Boolean values are useful for:

* Account status.
* Feature flags.
* Verification states.
* Availability indicators.

# 🗁 ObjectId

ObjectId is a BSON type commonly used as MongoDB's default document identifier.

Example:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456")
}
```

ObjectId is 12 bytes long and contains:

* A 4-byte timestamp.
* A 5-byte random value.
* A 3-byte counter.

Generate an ObjectId:

```javascript
const id = new ObjectId();

id;
```

Retrieve its timestamp:

```javascript
id.getTimestamp();
```

Convert it to a hexadecimal string:

```javascript
id.toString();
```

ObjectId provides a compact identifier that is highly likely to be unique across distributed systems.

# 🗁 Date

The Date type stores a signed 64-bit integer representing milliseconds since the Unix epoch.

Example:

```javascript
{
  createdAt: new Date(),
  updatedAt: ISODate("2026-01-15T10:30:00Z")
}
```

MongoDB dates represent instants in time using UTC-based epoch milliseconds.

They do not preserve the original timezone name supplied by an application.

**Create a date**

```javascript
const createdAt = new Date();
```

**Query by date**

```javascript
db.orders.find({
  createdAt: {
    $gte: ISODate("2026-01-01T00:00:00Z")
  }
});
```

Date values are useful for:

* Creation timestamps.
* Update timestamps.
* Expiration times.
* Event records.
* Scheduling.

# 🗁 Null

The Null type represents an explicitly empty or absent value.

Example:

```javascript
{
  middleName: null
}
```

MongoDB distinguishes a field containing `null` from a field that does not exist.

**Find explicitly null fields**

```javascript
db.users.find({
  middleName: {
    $type: "null"
  }
});
```

# 🗁 Array

The Array type stores an ordered sequence of values.

Example:

```javascript
{
  skills: [
    "JavaScript",
    "TypeScript",
    "MongoDB"
  ]
}
```

Arrays can contain primitive values or embedded documents.

Example:

```javascript
{
  scores: [85, 90, 78],
  addresses: [
    {
      city: "Dhaka"
    },
    {
      city: "Chattogram"
    }
  ]
}
```

# 🗁 Embedded Document

An embedded document stores another document as a field value.

Example:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

Embedded documents support hierarchical data modeling.

# 🗁 Binary Data

The Binary BSON type stores arbitrary binary data.

It is useful for representing:

* File fragments.
* Binary identifiers.
* Encoded data.
* Cryptographic material.

Example:

```javascript
{
  fileData: BinData(0, "SGVsbG8=")
}
```

The example represents binary data using Base64 in MongoDB Shell syntax.

For large files, GridFS or external object storage is generally more suitable than embedding the entire file in an ordinary document.

# 🗁 Regular Expression

The Regular Expression type stores regular expression patterns.

Example:

```javascript
{
  pattern: /^mongodb/i
}
```

Regular expressions can also be used in queries:

```javascript
db.users.find({
  name: /^alice/i
});
```

This matches names beginning with `alice`, without case sensitivity.

# 🗁 Timestamp

MongoDB's BSON Timestamp type is a special internal timestamp representation primarily used by MongoDB for internal operations, including replication-related mechanisms.

It is not the same as the BSON Date type.

Example:

```javascript
{
  operationTimestamp: Timestamp(10, 1)
}
```

A BSON Timestamp contains:

* A 32-bit timestamp value.
* A 32-bit ordinal value.

For normal application dates and times, use the BSON Date type instead of BSON Timestamp.

# 🗁 MinKey and MaxKey

MinKey and MaxKey are special BSON types used for comparison and ordering.

**MinKey**

Represents a value lower than all other BSON values in BSON comparison order.

```javascript
{
  boundary: MinKey()
}
```

**MaxKey**

Represents a value higher than all other BSON values in BSON comparison order.

```javascript
{
  boundary: MaxKey()
}
```

They can be useful in specialized indexing, range queries, and internal database operations.

# 🗁 BSON Type Reference

| BSON Type | Shell Representation | Description |
| --- | --- | --- |
| Double | `25.5` | Floating-point number |
| String | `"Alice"` | Text |
| Object | `{ city: "Dhaka" }` | Embedded document |
| Array | `[1, 2, 3]` | Ordered values |
| Binary | `BinData()` | Binary data |
| Undefined | Deprecated | Legacy undefined value |
| ObjectId | `ObjectId()` | Unique identifier |
| Boolean | `true` | Logical value |
| Date | `new Date()` | Date and time |
| Null | `null` | Null value |
| Regex | `/pattern/i` | Regular expression |
| DBPointer | Deprecated | Legacy database reference |
| JavaScript | `Code()` | JavaScript code value |
| Symbol | Deprecated | Legacy symbol value |
| Int32 | `NumberInt(25)` | 32-bit integer |
| Timestamp | `Timestamp()` | Internal timestamp |
| Int64 | `NumberLong()` | 64-bit integer |
| Decimal128 | `NumberDecimal()` | Decimal floating-point |
| MinKey | `MinKey()` | Lowest BSON comparison value |
| MaxKey | `MaxKey()` | Highest BSON comparison value |

Some legacy BSON types are deprecated and should generally be avoided in new application designs.

# 🗁 Inspecting BSON Types

MongoDB provides the `$type` aggregation expression and query operator for inspecting BSON data types.

**Inspect a field's type**

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      age: 1,
      ageType: {
        $type: "$age"
      }
    }
  }
]);
```

Example result:

```javascript
{
  name: "Alice",
  age: 25,
  ageType: "int"
}
```

**Find documents where a field has a particular BSON type**

```javascript
db.users.find({
  age: {
    $type: "int"
  }
});
```

**Find documents where a field is a string**

```javascript
db.users.find({
  email: {
    $type: "string"
  }
});
```

The `$type` query operator can also accept numeric BSON type identifiers, although string aliases are usually easier to understand.

# 🗁 BSON Serialization and Deserialization

Serialization converts application data into a format suitable for storage or transmission.

Deserialization converts serialized data back into application-level values.

MongoDB drivers handle BSON serialization and deserialization automatically.

Conceptual workflow:

```text
Application Object
       |
       v
BSON Serialization
       |
       v
MongoDB Driver
       |
       v
MongoDB Server
       |
       v
BSON Document
       |
       v
BSON Deserialization
       |
       v
Application Object
```

**Example using Node.js**

Install the official MongoDB driver:

```bash
npm install mongodb
```

Create a document:

```javascript
const user = {
  name: "Alice",
  age: 25,
  createdAt: new Date()
};
```

Insert it:

```javascript
const result = await db.collection("users").insertOne(user);

console.log(result.insertedId);
```

Retrieve it:

```javascript
const savedUser = await db.collection("users").findOne({
  _id: result.insertedId
});

console.log(savedUser);
```

The driver automatically handles the BSON conversion required for communication with MongoDB.

# 🗁 BSON in Node.js Applications

The MongoDB Node.js driver uses BSON types to preserve database values.

For example, JavaScript numbers are not automatically equivalent to every BSON numeric type.

**Using ObjectId**

```javascript
import { ObjectId } from "mongodb";

const userId = new ObjectId();

console.log(userId);
```

**Using Decimal128**

```javascript
import { Decimal128 } from "mongodb";

const price = Decimal128.fromString("1250.50");
```

**Using Long**

```javascript
import { Long } from "mongodb";

const views = Long.fromString("9000000000");
```

**Using BSON types in a document**

```javascript
import {
  ObjectId,
  Decimal128,
  Long
} from "mongodb";

const product = {
  _id: new ObjectId(),
  name: "Laptop",
  price: Decimal128.fromString("85000.00"),
  views: Long.fromString("9000000000"),
  createdAt: new Date()
};
```

Using explicit BSON types is useful when the application needs to preserve numeric precision or values beyond JavaScript's safe integer range.

# 🗁 Extended JSON

Extended JSON is a JSON-based representation that preserves BSON-specific types.

It is useful when exporting, importing, debugging, or exchanging MongoDB data with other systems.

**Ordinary JSON**

```json
{
  "name": "Alice",
  "age": 25
}
```

**Extended JSON**

```json
{
  "name": "Alice",
  "age": {
    "$numberInt": "25"
  },
  "_id": {
    "$oid": "65a123456789abcdef123456"
  },
  "createdAt": {
    "$date": "2026-01-15T10:30:00.000Z"
  }
}
```

Extended JSON has two common modes:

| Mode | Description |
| --- | --- |
| Canonical Extended JSON | Preserves BSON type information explicitly |
| Relaxed Extended JSON | Uses more readable JSON representations when possible |

**Canonical Extended JSON example**

```json
{
  "price": {
    "$numberDecimal": "1250.50"
  },
  "views": {
    "$numberLong": "9000000000"
  }
}
```

Canonical Extended JSON is particularly useful when exact BSON type preservation matters.

# 🗁 BSON Size and Performance

BSON is a binary format, but it is not guaranteed to be smaller than JSON in every situation.

BSON includes type information and document length metadata, which can introduce additional bytes.

Its design provides other benefits, including efficient type-aware decoding and document traversal.

Performance depends on:

* Document structure.
* Field names.
* Data types.
* Document size.
* Index design.
* Query patterns.
* Network transfer.
* Serialization and deserialization costs.

A good MongoDB schema should prioritize efficient data access and appropriate BSON types rather than assuming BSON is always smaller or faster than JSON.

# 🗁 BSON Document Size Limit

MongoDB imposes a maximum BSON document size of 16 MiB.

This includes:

* Document structure.
* Field names.
* Type information.
* Encoded field values.
* Nested documents and arrays.

A document exceeding the limit cannot be stored as a normal MongoDB document.

**Check a document's BSON size**

MongoDB provides the `$bsonSize` aggregation expression.

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      documentSize: {
        $bsonSize: "$$ROOT"
      }
    }
  }
]);
```

The result reports the encoded BSON size in bytes.

This is useful for identifying documents that are approaching MongoDB's size limit.

# 🗁 BSON Best Practices

* Use BSON types that accurately represent application data.
* Use ObjectId or another appropriate unique identifier.
* Use Date for application timestamps.
* Use Decimal128 for decimal values requiring precise representation.
* Use Int32 and Int64 when their explicit numeric representations are appropriate.
* Avoid deprecated BSON types in new applications.
* Use Extended JSON when BSON type preservation is required during JSON-based data exchange.
* Monitor document size for large or frequently growing documents.
* Avoid treating BSON Timestamp as an ordinary application date.
* Understand JavaScript number precision when working with large integers.
* Use MongoDB drivers for reliable BSON serialization and deserialization.

# 🗁 Practical Exercises

**Exercise: Explore BSON Data Types**

Create a collection named `bson_practice`.

Insert a document containing:

* String.
* Int32.
* Int64.
* Double.
* Decimal128.
* Boolean.
* ObjectId.
* Date.
* Array.
* Embedded document.

**Exercise: Inspect BSON Types**

Use `$type` to inspect:

* The `age` field.
* The `price` field.
* The `createdAt` field.
* The `_id` field.

Compare the returned BSON type names.

**Exercise: Work with ObjectId**

* Generate an ObjectId.
* Retrieve its timestamp.
* Convert it to a hexadecimal string.
* Use it as a document identifier.

**Exercise: Work with Decimal128**

* Create decimal values using `NumberDecimal()`.
* Insert them into a collection.
* Retrieve and inspect the stored values.
* Compare Decimal128 with ordinary JavaScript floating-point numbers.

**Exercise: Inspect BSON Size**

* Insert a document containing several fields.
* Calculate its BSON size using `$bsonSize`.
* Add an array containing more values.
* Calculate the size again.
* Observe how the document size changes.

**Exercise: Explore Extended JSON**

* Export documents using canonical Extended JSON.
* Inspect ObjectId, Date, and Decimal128 representations.
* Compare canonical and relaxed Extended JSON representations.

# 🗁 Knowledge Check

* What does BSON stand for?
* Why does MongoDB use BSON instead of storing documents as ordinary JSON?
* What is the difference between JSON and BSON?
* Which BSON type is used for MongoDB's default document identifier?
* What is the difference between BSON Date and BSON Timestamp?
* When should Decimal128 be used?
* What is the difference between Int32 and Int64?
* What is Extended JSON?
* What is the maximum BSON document size?
* How can you inspect a field's BSON type?
* How do MongoDB drivers serialize application objects?
* Does BSON always produce smaller documents than JSON?

# 🗁 Key Takeaways

* BSON is MongoDB's binary-encoded document representation.
* BSON extends JSON with additional data types.
* MongoDB supports types such as ObjectId, Date, Decimal128, Binary, and Int64.
* BSON preserves type information during serialization.
* MongoDB drivers handle BSON serialization and deserialization.
* Extended JSON provides a JSON-compatible representation of BSON-specific values.
* MongoDB documents have a maximum BSON size of 16 MiB.
* Choosing appropriate BSON types improves data consistency and application correctness.

# 🗁 Further Reading

* BSON Specification: <https://bsonspec.org/>
* BSON Types: <https://www.mongodb.com/docs/manual/reference/bson-types/>
* BSON Specification in MongoDB: <https://www.mongodb.com/docs/manual/reference/bson/>
* Extended JSON: <https://www.mongodb.com/docs/manual/reference/mongodb-extended-json/>
* BSON JavaScript Library: <https://www.mongodb.com/docs/drivers/node/current/data-formats/bson/>
* `$type`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/type/>
* `$bsonSize`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/bsonSize/>
