# MongoDB Query Basics

MongoDB queries allow applications to retrieve documents from collections based on specific conditions.

Unlike relational databases, which use SQL statements to retrieve rows, MongoDB uses document-oriented query methods and BSON-compatible query expressions.

The primary method for retrieving documents is `find()`.

MongoDB queries are commonly used to:

* Retrieve all documents from a collection.
* Find documents matching specific conditions.
* Filter documents using comparison operators.
* Combine multiple conditions.
* Retrieve individual documents.
* Limit and sort query results.
* Search nested documents and arrays.

Understanding query fundamentals is essential before learning advanced filters, operators, projections, and aggregation pipelines.

# 🗁 Understanding MongoDB Queries

A MongoDB query specifies which documents should be retrieved from a collection.

Consider a collection named `users`:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    age: 25,
    email: "alice@example.com",
    city: "Dhaka",
    active: true
  },
  {
    name: "Bob",
    age: 30,
    email: "bob@example.com",
    city: "Chittagong",
    active: true
  },
  {
    name: "Charlie",
    age: 22,
    email: "charlie@example.com",
    city: "Dhaka",
    active: false
  },
  {
    name: "David",
    age: 35,
    email: "david@example.com",
    city: "Sylhet",
    active: true
  }
]);
```

Each document represents a user.

MongoDB queries can retrieve documents based on fields such as `name`, `age`, `city`, and `active`.

# 🗁 The find() Method

The `find()` method retrieves documents matching a query condition.

Syntax:

```javascript
db.collection.find(
  query,
  projection
);
```

Parameters:

| Parameter | Description |
| --- | --- |
| `query` | Specifies which documents should match. |
| `projection` | Specifies which fields should be included or excluded. |

Both parameters are optional.

When no query is supplied, MongoDB returns all documents.

Example:

```javascript
db.users.find();
```

This retrieves every document from the `users` collection.

# 🗁 Finding All Documents

Use an empty query document to retrieve all documents explicitly.

```javascript
db.users.find({});
```

The empty query `{}` matches every document.

This is equivalent to:

```javascript
db.users.find();
```

Use this approach when you want to make the absence of filtering explicit.

# 🗁 Finding Documents by Exact Match

You can retrieve documents by matching a field against a specific value.

Example:

```javascript
db.users.find({
  name: "Alice"
});
```

This returns documents whose `name` field matches `"Alice"`.

Find users from Dhaka:

```javascript
db.users.find({
  city: "Dhaka"
});
```

Find active users:

```javascript
db.users.find({
  active: true
});
```

Find users with an age of 30:

```javascript
db.users.find({
  age: 30
});
```

MongoDB uses exact value matching for ordinary equality conditions.

For strings, matching is case-sensitive by default unless an appropriate collation is used.

# 🗁 Finding One Document

The `findOne()` method retrieves a single matching document.

Syntax:

```javascript
db.collection.findOne(
  query,
  projection
);
```

Example:

```javascript
db.users.findOne({
  name: "Alice"
});
```

This returns one matching document or `null` if no document matches.

Find an active user:

```javascript
db.users.findOne({
  active: true
});
```

If multiple documents match, `findOne()` does not guarantee which matching document is selected unless the selection is made deterministic through an appropriate sort.

Example:

```javascript
db.users.findOne(
  {
    active: true
  },
  {
    sort: {
      age: -1
    }
  }
);
```

This retrieves the active user with the highest age.

# 🗁 find() vs findOne()

| Feature | `find()` | `findOne()` |
| --- | --- | --- |
| Returns | Cursor | One document or `null` |
| Multiple matches | Yes | No |
| No matching documents | Empty cursor | `null` |
| Supports projection | Yes | Yes |
| Supports sorting | Yes | Yes |

Use `find()` when multiple results are expected.

Use `findOne()` when a single matching document is sufficient.

# 🗁 Understanding Cursors

The `find()` method returns a cursor rather than immediately returning a JavaScript array containing every matching document.

A cursor provides a mechanism for iterating through query results.

Example:

```javascript
const cursor = db.users.find();

cursor;
```

In `mongosh`, the cursor is automatically displayed with matching documents when evaluated.

You can also iterate manually:

```javascript
const cursor = db.users.find();

while (cursor.hasNext()) {
  printjson(cursor.next());
}
```

Important cursor methods:

| Method | Description |
| --- | --- |
| `hasNext()` | Checks whether another document is available. |
| `next()` | Retrieves the next document. |
| `forEach()` | Executes a callback for each returned document. |
| `toArray()` | Materializes the cursor results into an array. |
| `count()` | Counts documents in the cursor using supported cursor behavior. |

Example using `forEach()`:

```javascript
db.users.find().forEach((user) => {
  print(user.name);
});
```

Example using `toArray()`:

```javascript
const users = db.users.find().toArray();

printjson(users);
```

`toArray()` loads all remaining matching results into memory. Avoid using it indiscriminately for large result sets.

# 🗁 Querying with Multiple Conditions

MongoDB supports matching documents using multiple field conditions.

Example:

```javascript
db.users.find({
  city: "Dhaka",
  active: true
});
```

This retrieves users who:

* Live in Dhaka.
* Have `active` set to `true`.

When multiple field conditions are specified in the same query document, MongoDB combines them using implicit AND logic.

Another example:

```javascript
db.users.find({
  age: 25,
  city: "Dhaka",
  active: true
});
```

All three conditions must match.

# 🗁 Querying Nested Documents

MongoDB supports embedded documents.

Consider:

```javascript
db.users.insertOne({
  name: "Emma",
  age: 28,
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
});
```

Use dot notation to query nested fields.

Find users whose address city is Dhaka:

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

Find users from Bangladesh:

```javascript
db.users.find({
  "address.country": "Bangladesh"
});
```

Dot notation allows queries to access fields inside embedded documents.

# 🗁 Querying an Embedded Document

You can match an entire embedded document.

Example:

```javascript
db.users.find({
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
});
```

This performs an exact embedded-document match.

The embedded document must match the specified structure and values, including field order.

For flexible matching of individual nested fields, dot notation is generally preferable.

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

# 🗁 Querying Array Fields

MongoDB supports queries against array fields.

Consider these documents:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    tags: ["computer", "electronics", "portable"]
  },
  {
    name: "Phone",
    tags: ["electronics", "mobile"]
  },
  {
    name: "Chair",
    tags: ["furniture", "office"]
  }
]);
```

Find products containing the `electronics` tag:

```javascript
db.products.find({
  tags: "electronics"
});
```

MongoDB matches an array when at least one element matches the specified value.

Find products whose `tags` array exactly matches a specified array:

```javascript
db.products.find({
  tags: [
    "electronics",
    "mobile"
  ]
});
```

Exact array matching considers the complete array, including element order.

# 🗁 Querying Documents by ObjectId

MongoDB automatically creates an `_id` field for documents when one is not provided.

The default `_id` value is generally an ObjectId.

Example:

```javascript
db.users.findOne({
  _id: ObjectId("507f1f77bcf86cd799439011")
});
```

Replace the example identifier with an actual ObjectId from your collection.

ObjectId values must be constructed using `ObjectId()` when querying through `mongosh`.

This is different from querying with a string:

```javascript
db.users.findOne({
  _id: "507f1f77bcf86cd799439011"
});
```

The string and ObjectId are different BSON types and do not match each other.

# 🗁 Counting Matching Documents

MongoDB provides `countDocuments()` to count documents matching a query.

Syntax:

```javascript
db.collection.countDocuments(query);
```

Count all users:

```javascript
db.users.countDocuments({});
```

Count active users:

```javascript
db.users.countDocuments({
  active: true
});
```

Count users from Dhaka:

```javascript
db.users.countDocuments({
  city: "Dhaka"
});
```

Unlike retrieving documents, this method returns a numeric count.

For collection-wide estimates, MongoDB also provides `estimatedDocumentCount()`.

```javascript
db.users.estimatedDocumentCount();
```

The estimated count is based on collection metadata rather than evaluating a complete filter against every document.

# 🗁 Limiting Query Results

The `limit()` method restricts the number of documents returned by a cursor.

Syntax:

```javascript
db.collection.find(query).limit(number);
```

Example:

```javascript
db.users.find().limit(2);
```

This returns at most two documents.

Find three active users:

```javascript
db.users.find({
  active: true
}).limit(3);
```

A limit is useful when:

* Displaying a small result set.
* Building pagination.
* Reducing unnecessary result transfer.
* Retrieving a sample of documents.

Without an explicit sort, the selected documents are not guaranteed to follow a particular business ordering.

# 🗁 Sorting Query Results

The `sort()` method defines the order of returned documents.

Syntax:

```javascript
db.collection.find(query).sort({
  field: direction
});
```

Direction values:

| Value | Meaning |
|---|---|
| `1` | Ascending |
| `-1` | Descending |

Find users sorted by age in ascending order:

```javascript
db.users.find().sort({
  age: 1
});
```

Find users sorted by age in descending order:

```javascript
db.users.find().sort({
  age: -1
});
```

Sort by multiple fields:

```javascript
db.users.find().sort({
  city: 1,
  age: -1
});
```

MongoDB sorts by `city` first and then by `age` within matching city values.

# 🗁 Combining Sort and Limit

Sorting and limiting are frequently used together.

Example:

```javascript
db.users.find()
  .sort({
    age: -1
  })
  .limit(3);
```

This retrieves the three users with the highest ages.

Another example:

```javascript
db.products.find({
  category: "electronics"
})
.sort({
  price: 1
})
.limit(5);
```

This retrieves up to five electronics products with the lowest prices.

# 🗁 Basic Query Method Chaining

MongoDB cursor methods can be chained to construct more useful queries.

Example:

```javascript
db.users.find({
  active: true
})
.sort({
  age: -1
})
.limit(5);
```

This query:

* Filters active users.
* Sorts them by descending age.
* Returns at most five documents.

A typical query-processing workflow is:

```text
Collection
    |
    v
Find Matching Documents
    |
    v
Sort Results
    |
    v
Apply Limit
    |
    v
Return Cursor Results
```

MongoDB's query optimizer determines the actual execution plan. The order in which cursor methods are chained should not be interpreted as a guarantee of physical execution order.

# 🗁 Querying Missing and Null Fields

MongoDB distinguishes between a field that is missing and a field that explicitly contains `null`.

Consider:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    phone: null
  },
  {
    name: "Bob"
  },
  {
    name: "Charlie",
    phone: "01700000000"
  }
]);
```

Find documents where `phone` is `null`:

```javascript
db.users.find({
  phone: null
});
```

This matches documents where `phone` is either explicitly `null` or missing.

Find documents where `phone` is explicitly `null`:

```javascript
db.users.find({
  phone: {
    $type: 10
  }
});
```

Find documents where `phone` is missing:

```javascript
db.users.find({
  phone: {
    $exists: false
  }
});
```

Find documents where `phone` exists:

```javascript
db.users.find({
  phone: {
    $exists: true
  }
});
```

These distinctions are important when designing optional fields and handling incomplete data.

# 🗁 Querying Field Existence

The `$exists` operator checks whether a field exists.

Example:

```javascript
db.users.find({
  email: {
    $exists: true
  }
});
```

This retrieves documents containing an `email` field, even if its value is `null`.

To find documents without the field:

```javascript
db.users.find({
  email: {
    $exists: false
  }
});
```

Field existence does not determine whether the value is valid or non-empty.

# 🗁 Querying with Regular Expressions

MongoDB supports regular expression queries for string pattern matching.

Example:

```javascript
db.users.find({
  name: {
    $regex: "^A"
  }
});
```

This retrieves users whose names begin with uppercase `A`.

Find names ending with `e`:

```javascript
db.users.find({
  name: {
    $regex: "e$"
  }
});
```

Use the `i` option for case-insensitive matching:

```javascript
db.users.find({
  name: {
    $regex: "^a",
    $options: "i"
  }
});
```

Regular expressions are useful for pattern-based searches, but complex or unanchored expressions can be expensive.

# 🗁 Query Execution and Explain

MongoDB provides `explain()` to inspect how a query is executed.

Example:

```javascript
db.users.find({
  city: "Dhaka"
}).explain("executionStats");
```

This provides execution details such as:

* Query planner information.
* Winning execution plan.
* Number of documents examined.
* Number of keys examined.
* Number of documents returned.
* Execution time information.

Important execution statistics:

| Field | Meaning |
| --- | --- |
| `nReturned` | Number of returned documents. |
| `totalDocsExamined` | Number of examined documents. |
| `totalKeysExamined` | Number of examined index keys. |
| `executionTimeMillis` | Reported execution duration in milliseconds. |

For example, a query that examines thousands of documents to return only a few results may benefit from an appropriate index.

Query performance and indexing are covered in detail in the MongoDB indexing section.

# 🗁 Practical Example: E-Commerce Queries

Create an `ecommerce` database:

```javascript
use ecommerce
```

Create a `products` collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "electronics",
    price: 1200,
    stock: 10,
    active: true
  },
  {
    name: "Phone",
    category: "electronics",
    price: 800,
    stock: 25,
    active: true
  },
  {
    name: "Desk",
    category: "furniture",
    price: 300,
    stock: 5,
    active: true
  },
  {
    name: "Headphones",
    category: "electronics",
    price: 150,
    stock: 0,
    active: false
  },
  {
    name: "Office Chair",
    category: "furniture",
    price: 250,
    stock: 15,
    active: true
  }
]);
```

Retrieve all products:

```javascript
db.products.find();
```

Find electronics:

```javascript
db.products.find({
  category: "electronics"
});
```

Find active products:

```javascript
db.products.find({
  active: true
});
```

Find products with available stock:

```javascript
db.products.find({
  stock: {
    $gt: 0
  }
});
```

Sort products by price:

```javascript
db.products.find()
  .sort({
    price: 1
  });
```

Retrieve the three most expensive products:

```javascript
db.products.find()
  .sort({
    price: -1
  })
  .limit(3);
```

Count electronics products:

```javascript
db.products.countDocuments({
  category: "electronics"
});
```

Find active electronics products:

```javascript
db.products.find({
  category: "electronics",
  active: true
});
```

This example demonstrates the fundamental query workflow used in typical application development.

# 🗁 Common Mistakes

**Confusing `find()` with `findOne()`**

`find()` returns a cursor that can contain multiple documents.

`findOne()` returns one document or `null`.

**Forgetting BSON type differences**

An ObjectId is not equivalent to its hexadecimal string representation.

**Assuming multiple conditions use OR**

Conditions inside the same query document use implicit AND logic.

**Assuming string comparisons ignore case**

MongoDB string matching is case-sensitive by default unless collation or case-insensitive matching is configured.

**Treating missing and null fields as identical**

A field can be absent or explicitly assigned `null`. These states can produce different query results.

**Using `toArray()` on large result sets**

Materializing all results into memory can cause unnecessary memory consumption.

**Using `findOne()` without deterministic selection**

When several documents match, the selected document is not guaranteed without an appropriate sort.

**Assuming query results have a guaranteed order**

Use `sort()` when a particular ordering is required.

**Ignoring query performance**

Large collections can make inefficient queries expensive. Inspect execution plans and create appropriate indexes.

# 🗁 Practical Exercises

Use the following sample collection:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    age: 20,
    department: "Computer Science",
    city: "Dhaka",
    active: true
  },
  {
    name: "Bob",
    age: 22,
    department: "Electrical Engineering",
    city: "Chittagong",
    active: true
  },
  {
    name: "Charlie",
    age: 19,
    department: "Computer Science",
    city: "Dhaka",
    active: false
  },
  {
    name: "David",
    age: 24,
    department: "Mechanical Engineering",
    city: "Sylhet",
    active: true
  },
  {
    name: "Emma",
    age: 21,
    department: "Computer Science",
    city: "Rajshahi",
    active: true
  }
]);
```

**Exercise: Basic Queries**

* Retrieve all students.
* Retrieve only Alice.
* Find all active students.
* Find students from Dhaka.

**Exercise: Multiple Conditions**

* Find active students from Dhaka.
* Find Computer Science students who are active.
* Find students aged 21 who live in Rajshahi.

**Exercise: Single Document Queries**

* Find one active student.
* Find one student from Sylhet.
* Retrieve one student sorted by age in descending order.

**Exercise: Sorting and Limiting**

* Sort students by age ascending.
* Sort students by age descending.
* Retrieve the three youngest students.
* Retrieve the two oldest active students.

**Exercise: Counting**

* Count all students.
* Count Computer Science students.
* Count active students.
* Count students from Dhaka.

**Exercise: Nested Documents**

Insert a student with an embedded `address` document.

Query students by `address.city`.

**Exercise: Array Queries**

Insert students with a `skills` array.

Find students containing the `JavaScript` skill.

**Exercise: Missing and Null Fields**

Insert documents with a missing `phone` field and an explicitly null `phone` field.

Write separate queries to retrieve each group.

**Exercise: Query Analysis**

Run `explain("executionStats")` on a query.

Identify the number of returned and examined documents.

# 🗁 Knowledge Check

* What is a MongoDB query?
* What does `find()` return?
* What is the difference between `find()` and `findOne()`?
* What is a cursor?
* What does an empty query document `{}` match?
* How are multiple field conditions combined by default?
* How can nested fields be queried?
* How does MongoDB match array elements?
* How do you query a document using an ObjectId?
* What is the difference between `countDocuments()` and `estimatedDocumentCount()`?
* What does `limit()` do?
* What do `sort: 1` and `sort: -1` represent?
* How can multiple cursor methods be chained?
* What is the difference between a missing field and a null field?
* What does `$exists` check?
* How can regular expressions be used in queries?
* What does `explain("executionStats")` provide?
* Why should large cursors not always be converted into arrays?

# 🗁 Key Takeaways

* MongoDB uses document-oriented query expressions to retrieve data.
* `find()` retrieves matching documents through a cursor.
* `findOne()` retrieves one matching document or `null`.
* An empty query document matches every document.
* Multiple field conditions use implicit AND logic.
* Dot notation provides access to nested document fields.
* Array queries can match individual elements.
* ObjectId values and strings are different BSON types.
* `countDocuments()` counts documents matching a filter.
* `sort()` and `limit()` help control result ordering and size.
* MongoDB distinguishes between missing fields and explicit null values.
* `explain()` helps analyze query execution and performance.

# 🗁 Further Reading

* Query Documents: <https://www.mongodb.com/docs/manual/tutorial/query-documents/>
* `find()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.find/>
* `findOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.findOne/>
* Query and Projection Operators: <https://www.mongodb.com/docs/manual/reference/operator/query/>
* Cursor: <https://www.mongodb.com/docs/manual/reference/method/js-cursor/>
* `countDocuments()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.countDocuments/>
* `estimatedDocumentCount()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.estimatedDocumentCount/>
* Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
