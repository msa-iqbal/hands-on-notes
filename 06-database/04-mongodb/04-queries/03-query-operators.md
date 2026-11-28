# MongoDB Query Operators

MongoDB query operators allow developers to construct powerful filters for retrieving documents from collections.

Instead of relying only on exact field matching, query operators support comparisons, logical conditions, array matching, data-type checks, regular expressions, and specialized searches.

Query operators are commonly used to:

* Compare field values.
* Match multiple possible values.
* Combine logical conditions.
* Check field existence and BSON types.
* Filter arrays and embedded documents.
* Perform pattern-based searches.
* Evaluate expressions.
* Execute geospatial queries.

Understanding query operators is essential for building flexible MongoDB queries and implementing efficient application-level data retrieval.

# 🗁 Understanding Query Operators

MongoDB query operators generally use the `$` prefix.

Basic syntax:

```javascript
db.collection.find({
  field: {
    $operator: value
  }
});
```

Example:

```javascript
db.users.find({
  age: {
    $gt: 25
  }
});
```

The `$gt` operator matches documents where `age` is greater than `25`.

MongoDB provides several categories of query operators.

# 🗁 Query Operator Categories

| Category | Purpose |
| --- | --- |
| Comparison | Compare field values. |
| Logical | Combine or negate conditions. |
| Element | Check field existence and BSON types. |
| Evaluation | Evaluate expressions and patterns. |
| Array | Match array values and elements. |
| Geospatial | Search geographic data. |
| Bitwise | Match numeric bit patterns. |

Each category addresses a different type of query requirement.

# 🗁 Comparison Operators

Comparison operators compare field values against specified values.

Common comparison operators:

| Operator | Description |
| --- | --- |
| `$eq` | Equal to |
| `$ne` | Not equal to |
| `$gt` | Greater than |
| `$gte` | Greater than or equal to |
| `$lt` | Less than |
| `$lte` | Less than or equal to |
| `$in` | Matches any specified value |
| `$nin` | Matches none of the specified values |

**$eq — Equal**

Matches documents where a field equals a specified value.

```javascript
db.users.find({
  age: {
    $eq: 25
  }
});
```

Equivalent shorthand:

```javascript
db.users.find({
  age: 25
});
```

**$ne — Not Equal**

Matches documents where a field does not equal the specified value.

```javascript
db.users.find({
  status: {
    $ne: "inactive"
  }
});
```

This also matches documents where `status` is missing.

**$gt — Greater Than**

```javascript
db.users.find({
  age: {
    $gt: 25
  }
});
```

Finds users older than 25.

**$gte — Greater Than or Equal**

```javascript
db.users.find({
  age: {
    $gte: 25
  }
});
```

Finds users aged 25 or older.

**$lt — Less Than**

```javascript
db.users.find({
  age: {
    $lt: 30
  }
});
```

Finds users younger than 30.

**$lte — Less Than or Equal**

```javascript
db.users.find({
  age: {
    $lte: 30
  }
});
```

Finds users aged 30 or younger.

**$in — Matches Any Value**

```javascript
db.users.find({
  city: {
    $in: [
      "Dhaka",
      "Sylhet",
      "Chittagong"
    ]
  }
});
```

Matches users whose city equals any specified value.

For array-valued fields, `$in` can also match when at least one array element equals a specified value.

**$nin — Matches None of the Values**

```javascript
db.users.find({
  city: {
    $nin: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

Matches users whose city is not any of the specified values.

It also matches documents where the field is missing.

# 🗁 Logical Operators

Logical operators combine multiple query conditions.

Available logical operators:

| Operator | Description |
| --- | --- |
| `$and` | All conditions must match. |
| `$or` | At least one condition must match. |
| `$nor` | None of the conditions may match. |
| `$not` | Negates an operator expression. |

**$and**

```javascript
db.users.find({
  $and: [
    {
      age: {
        $gte: 18
      }
    },
    {
      active: true
    }
  ]
});
```

Finds users who are at least 18 years old and active.

MongoDB also supports implicit AND conditions:

```javascript
db.users.find({
  age: {
    $gte: 18
  },
  active: true
});
```

**$or**

```javascript
db.users.find({
  $or: [
    {
      city: "Dhaka"
    },
    {
      city: "Sylhet"
    }
  ]
});
```

Matches users from either city.

**$nor**

```javascript
db.users.find({
  $nor: [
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

Matches documents that satisfy neither condition.

**$not**

```javascript
db.users.find({
  age: {
    $not: {
      $gt: 30
    }
  }
});
```

Matches documents where `age` does not satisfy the greater-than condition.

It can also match documents where the field is missing.

For a simple numeric upper bound, `$lte` is generally clearer.

# 🗁 Element Operators

Element operators inspect whether a field exists or has a particular BSON type.

Available operators:

| Operator | Description |
| --- | --- |
| `$exists` | Checks whether a field exists. |
| `$type` | Matches a field based on BSON type. |

**$exists**

Find documents containing an email field:

```javascript
db.users.find({
  email: {
    $exists: true
  }
});
```

Find documents without an email field:

```javascript
db.users.find({
  email: {
    $exists: false
  }
});
```

Remember that `$exists: true` also matches fields containing `null`.

**$type**

Find documents where `age` is stored as an integer:

```javascript
db.users.find({
  age: {
    $type: "int"
  }
});
```

Find documents where `createdAt` is a BSON Date:

```javascript
db.users.find({
  createdAt: {
    $type: "date"
  }
});
```

Common BSON type names:

| BSON Type | Operator Value |
| --- | --- |
| Double | `"double"` |
| String | `"string"` |
| Object | `"object"` |
| Array | `"array"` |
| Binary Data | `"binData"` |
| ObjectId | `"objectId"` |
| Boolean | `"bool"` |
| Date | `"date"` |
| Null | `"null"` |
| 32-bit Integer | `"int"` |
| 64-bit Integer | `"long"` |
| Decimal128 | `"decimal"` |

You can specify multiple accepted types:

```javascript
db.users.find({
  age: {
    $type: [
      "int",
      "long",
      "double",
      "decimal"
    ]
  }
});
```

For array-valued fields, `$type` can match an array containing an element of the requested type. Use `$type: "array"` when you specifically want to match the field itself as an array.

# 🗁 Evaluation Operators

Evaluation operators perform more advanced matching operations.

Common evaluation operators:

| Operator | Description |
| --- | --- |
| `$expr` | Uses aggregation expressions inside a query. |
| `$jsonSchema` | Matches documents against a JSON Schema. |
| `$mod` | Matches numeric values using a modulo operation. |
| `$regex` | Matches strings using regular expressions. |
| `$text` | Performs text search using a text index. |
| `$where` | Uses JavaScript expressions for document matching. |

**$expr**

The `$expr` operator allows aggregation expressions inside a query filter.

Example:

```javascript
db.products.find({
  $expr: {
    $gt: [
      "$price",
      "$discount"
    ]
  }
});
```

This matches products whose `price` field is greater than their `discount` field.

Another example:

```javascript
db.employees.find({
  $expr: {
    $gte: [
      "$salary",
      "$minimumSalary"
    ]
  }
});
```

`$expr` is useful when comparing multiple fields within the same document.

**$jsonSchema**

Matches documents that satisfy a specified JSON Schema.

Example:

```javascript
db.users.find({
  $jsonSchema: {
    bsonType: "object",
    required: [
      "name",
      "email"
    ],
    properties: {
      name: {
        bsonType: "string"
      },
      email: {
        bsonType: "string"
      }
    }
  }
});
```

This finds documents containing the required fields with the specified BSON types.

Unlike collection-level schema validation, `$jsonSchema` in a query only filters documents; it does not enforce future writes.

**$mod**

Matches numeric values based on a modulo operation.

Syntax:

```javascript
{
  field: {
    $mod: [
      divisor,
      remainder
    ]
  }
}
```

Example:

```javascript
db.users.find({
  age: {
    $mod: [
      2,
      0
    ]
  }
});
```

Finds users whose age is divisible by 2.

**$regex**

Matches string values using regular expressions.

Find names beginning with `A`:

```javascript
db.users.find({
  name: {
    $regex: "^A"
  }
});
```

Case-insensitive search:

```javascript
db.users.find({
  name: {
    $regex: "^a",
    $options: "i"
  }
});
```

**$text**

Performs text search against fields covered by a text index.

Create a text index:

```javascript
db.articles.createIndex({
  title: "text",
  content: "text"
});
```

Search for a word:

```javascript
db.articles.find({
  $text: {
    $search: "mongodb"
  }
});
```

MongoDB text search supports word and phrase matching, with behavior determined by the text index configuration.

**$where**

The `$where` operator allows JavaScript expressions to determine whether a document matches.

Example:

```javascript
db.users.find({
  $where: function () {
    return this.age > 25;
  }
});
```

This matches users whose age is greater than 25.

`$where` has significant performance and execution limitations. Prefer standard query operators or `$expr` whenever possible.

# 🗁 Array Operators

Array operators support queries against array-valued fields.

Common array operators:

| Operator | Description |
| --- | --- |
| `$all` | Requires an array to contain all specified elements. |
| `$elemMatch` | Matches an array containing an element satisfying specified conditions. |
| `$size` | Matches arrays with an exact number of elements. |

**$all**

Find products containing both `electronics` and `portable`:

```javascript
db.products.find({
  tags: {
    $all: [
      "electronics",
      "portable"
    ]
  }
});
```

The array can contain additional elements and the order does not matter.

**$elemMatch**

Find orders containing an item with quantity greater than 2 and price greater than 100:

```javascript
db.orders.find({
  items: {
    $elemMatch: {
      quantity: {
        $gt: 2
      },
      price: {
        $gt: 100
      }
    }
  }
});
```

Both conditions must match the same array element.

**$size**

Find products with exactly three tags:

```javascript
db.products.find({
  tags: {
    $size: 3
  }
});
```

The `$size` query operator supports exact array-length matching. It does not support a range directly.

For minimum or maximum array lengths, consider other query patterns or aggregation expressions.

# 🗁 Geospatial Operators

Geospatial operators support location-based queries.

Common operators:

| Operator | Description |
| --- | --- |
| `$geoWithin` | Finds geometries entirely within a specified geometry. |
| `$geoIntersects` | Finds geometries that intersect a specified geometry. |
| `$near` | Finds locations near a specified point. |
| `$nearSphere` | Finds locations near a point using spherical geometry. |

**$geoWithin**

Find locations within a specified circular area:

```javascript
db.places.find({
  location: {
    $geoWithin: {
      $centerSphere: [
        [
          90.4125,
          23.8103
        ],
        0.01
      ]
    }
  }
});
```

The center coordinates are longitude and latitude.

The radius for `$centerSphere` is expressed in radians.

**$geoIntersects**

Find geometries that intersect a specified GeoJSON geometry:

```javascript
db.places.find({
  location: {
    $geoIntersects: {
      $geometry: {
        type: "Point",
        coordinates: [
          90.4125,
          23.8103
        ]
      }
    }
  }
});
```

**$near**

Find nearby locations:

```javascript
db.places.find({
  location: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [
          90.4125,
          23.8103
        ]
      },
      $maxDistance: 5000
    }
  }
});
```

For GeoJSON coordinates with a `2dsphere` index, distance values are expressed in meters.

# 🗁 Bitwise Operators

Bitwise query operators match numeric values based on their binary representation.

Available operators:

| Operator | Description |
| --- | --- |
| `$bitsAllClear` | All specified bit positions must be clear. |
| `$bitsAllSet` | All specified bit positions must be set. |
| `$bitsAnyClear` | At least one specified bit position must be clear. |
| `$bitsAnySet` | At least one specified bit position must be set. |

Consider a permissions field:

```javascript
db.permissions.insertMany([
  {
    user: "Alice",
    flags: 5
  },
  {
    user: "Bob",
    flags: 3
  },
  {
    user: "Charlie",
    flags: 8
  }
]);
```

The binary representation of `5` is:

```text
00000101
```

Find documents where bits 0 and 2 are both set:

```javascript
db.permissions.find({
  flags: {
    $bitsAllSet: [
      0,
      2
    ]
  }
});
```

Find documents where at least one of bits 0 or 2 is set:

```javascript
db.permissions.find({
  flags: {
    $bitsAnySet: [
      0,
      2
    ]
  }
});
```

Bitwise operators are useful for compact permission flags and feature configurations.

# 🗁 Combining Different Operator Categories

MongoDB allows multiple operator categories in the same query.

Example:

Find active users who:

* Are at least 18 years old.
* Live in Dhaka or Sylhet.
* Have a salary greater than 40,000.

```javascript
db.users.find({
  active: true,
  age: {
    $gte: 18
  },
  salary: {
    $gt: 40000
  },
  city: {
    $in: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

This combines equality, comparison, and membership operators.

Another example:

Find active products that:

* Cost less than 1,000.
* Have available stock.
* Contain the `electronics` tag.

```javascript
db.products.find({
  active: true,
  price: {
    $lt: 1000
  },
  stock: {
    $gt: 0
  },
  tags: {
    $in: [
      "electronics"
    ]
  }
});
```

Complex filters can combine comparison, logical, array, and evaluation operators as needed.

# 🗁 Aggregation Expressions Inside Query Filters

The `$expr` operator allows aggregation expressions to be evaluated as part of a query filter.

Consider an `orders` collection:

```javascript
db.orders.insertMany([
  {
    product: "Laptop",
    quantity: 2,
    price: 1200,
    discount: 100
  },
  {
    product: "Phone",
    quantity: 1,
    price: 800,
    discount: 50
  },
  {
    product: "Keyboard",
    quantity: 5,
    price: 80,
    discount: 20
  }
]);
```

Find documents where price is greater than discount:

```javascript
db.orders.find({
  $expr: {
    $gt: [
      "$price",
      "$discount"
    ]
  }
});
```

Calculate a total and compare it with a threshold:

```javascript
db.orders.find({
  $expr: {
    $gt: [
      {
        $multiply: [
          "$quantity",
          "$price"
        ]
      },
      1000
    ]
  }
});
```

This retrieves orders whose calculated quantity multiplied by price exceeds 1,000.

The `$` prefix inside aggregation expressions references document fields.

# 🗁 Query Operators vs Update Operators

MongoDB provides both query operators and update operators.

They serve different purposes.

| Query Operators | Update Operators |
| --- | --- |
| Determine which documents match. | Modify matching documents. |
| Used in query filters. | Used in update expressions. |
| Examples: `$gt`, `$in`, `$or`. | Examples: `$set`, `$inc`, `$unset`. |
| Primarily used with `find()`. | Used with `updateOne()` and `updateMany()`. |

Example query operator:

```javascript
db.users.find({
  age: {
    $gt: 25
  }
});
```

Example update operator:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $inc: {
      age: 1
    }
  }
);
```

The first query selects documents.

The second operation selects a document and modifies it.

# 🗁 Query Operator Performance

Query operators can have different performance characteristics depending on the collection, indexes, data distribution, and query shape.

Consider these practices:

**Use indexes for frequent filters**

```javascript
db.users.createIndex({
  email: 1
});
```

This can improve queries that filter by email.

**Avoid unnecessary JavaScript evaluation**

Prefer standard operators and `$expr` over `$where`.

**Use selective conditions**

A filter that matches a small portion of a collection may reduce the amount of data that must be processed.

**Be careful with regular expressions**

Anchored prefix expressions can use suitable indexes in supported cases, while unanchored expressions may require extensive scanning.

**Use `$elemMatch` correctly**

It expresses same-element conditions for arrays and can also help MongoDB use multikey indexes efficiently.

**Inspect query execution**

```javascript
db.users.find({
  age: {
    $gt: 25
  }
}).explain("executionStats");
```

Review the winning plan and the number of documents and index keys examined.

# 🗁 Practical Example: User Search API

Consider a backend endpoint that retrieves users based on query parameters.

Example input:

```javascript
{
  city: "Dhaka",
  minAge: 18,
  maxAge: 35,
  active: true
}
```

Build the MongoDB filter dynamically:

```javascript
const filter = {
  city: "Dhaka",
  active: true,
  age: {
    $gte: 18,
    $lte: 35
  }
};

const users = await db
  .collection("users")
  .find(filter)
  .sort({
    age: 1
  })
  .limit(20)
  .toArray();
```

A more flexible filter:

```javascript
const filter = {
  active: true,
  age: {
    $gte: 18,
    $lte: 35
  },
  city: {
    $in: [
      "Dhaka",
      "Sylhet"
    ]
  }
};

const users = await db
  .collection("users")
  .find(filter)
  .sort({
    age: 1
  })
  .limit(20)
  .toArray();
```

In a real API, validate and normalize incoming parameters before constructing filters. Avoid allowing untrusted clients to submit arbitrary MongoDB query objects directly.

# 🗁 Common Mistakes

**Confusing query operators with update operators**

`$gt` filters documents, while `$inc` modifies document values.

**Using `$in` when all values are required**

`$in` requires at least one matching value. Use `$all` when an array must contain every specified value.

**Assuming `$nin` excludes missing fields**

`$nin` also matches documents where the queried field does not exist.

**Using `$not` without understanding missing fields**

Negated conditions can match documents where the field is missing.

**Using `$size` for range matching**

`$size` supports exact array lengths, not minimum or maximum ranges.

**Using `$where` unnecessarily**

JavaScript-based filtering is usually less efficient than standard query operators.

**Confusing `$expr` with `$jsonSchema`**

`$expr` evaluates aggregation expressions. `$jsonSchema` checks document structure and field types.

**Assuming `$elemMatch` is interchangeable with dot notation**

Dot notation can allow separate array elements to satisfy separate conditions. `$elemMatch` ensures same-element matching.

**Ignoring index compatibility**

Some operators and query expressions cannot use indexes efficiently. Always evaluate important production queries with `explain()`.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.employees.insertMany([
  {
    name: "Alice",
    age: 25,
    salary: 60000,
    department: "Engineering",
    active: true,
    skills: [
      "JavaScript",
      "Node.js",
      "MongoDB"
    ]
  },
  {
    name: "Bob",
    age: 30,
    salary: 45000,
    department: "Marketing",
    active: true,
    skills: [
      "SEO",
      "Analytics"
    ]
  },
  {
    name: "Charlie",
    age: 22,
    salary: 35000,
    department: "Engineering",
    active: false,
    skills: [
      "Python",
      "MongoDB"
    ]
  },
  {
    name: "David",
    age: 35,
    salary: 80000,
    department: "Finance",
    active: true,
    skills: [
      "Accounting",
      "Excel"
    ]
  }
]);
```

**Exercise: Comparison Operators**

* Find employees older than 25.
* Find employees earning at least 50,000.
* Find employees whose ages are between 22 and 30.
* Find employees whose salaries are not 45,000.

**Exercise: Logical Operators**

* Find active Engineering employees.
* Find employees in Engineering or Finance.
* Find employees who are neither active nor in Marketing.
* Find employees older than 25 with salaries below 80,000.

**Exercise: Element Operators**

* Find employees with an email field.
* Find employees without an email field.
* Find employees whose age is stored as an integer.

**Exercise: Evaluation Operators**

* Find employees whose salary is greater than their bonus.
* Find employees whose age is divisible by 2.
* Find employees whose names begin with `A`.
* Find documents matching a specified JSON Schema.

**Exercise: Array Operators**

* Find employees with the MongoDB skill.
* Find employees with both JavaScript and Node.js.
* Find employees with exactly three skills.
* Find employees with an array element matching multiple conditions.

**Exercise: Geospatial Operators**

Create a `locations` collection.

Insert several GeoJSON points.

Create a `2dsphere` index and find locations within a specified distance.

**Exercise: Bitwise Operators**

Create a `permissions` collection containing numeric permission flags.

Use `$bitsAllSet` and `$bitsAnySet` to find matching documents.

**Exercise: Complex Query**

Find employees who:

* Are active.
* Are older than 20.
* Work in Engineering or Finance.
* Earn more than 40,000.
* Have the MongoDB skill.

Write a single MongoDB query that satisfies all requirements.

# 🗁 Knowledge Check

* What is a MongoDB query operator?
* What does the `$` prefix represent?
* What is the difference between `$eq` and `$ne`?
* How do `$gt`, `$gte`, `$lt`, and `$lte` differ?
* What is the difference between `$in` and `$nin`?
* What do `$and`, `$or`, `$nor`, and `$not` do?
* What is the purpose of `$exists`?
* How does `$type` identify BSON types?
* What does `$expr` allow you to do?
* What is the purpose of `$jsonSchema` in a query?
* What does `$mod` evaluate?
* How does `$regex` work?
* What is the purpose of `$text`?
* What is the difference between `$all` and `$elemMatch`?
* What does `$size` match?
* What are geospatial query operators?
* What is the difference between `$bitsAllSet` and `$bitsAnySet`?
* How do query operators differ from update operators?
* Why should `$where` generally be avoided?
* How can `explain()` help evaluate query performance?

# 🗁 Key Takeaways

* MongoDB query operators provide advanced document filtering.
* Comparison operators evaluate field values.
* Logical operators combine multiple conditions.
* Element operators inspect field existence and BSON types.
* Evaluation operators support expressions, schemas, and pattern matching.
* Array operators support matching elements and array contents.
* Geospatial operators support location-based queries.
* Bitwise operators support compact flag-based filtering.
* `$expr` enables comparisons and calculations involving document fields.
* Query operators are different from update operators.
* Indexes and execution plans are important for query performance.

# 🗁 Further Reading

* Query and Projection Operators: <https://www.mongodb.com/docs/manual/reference/operator/query/>
* Comparison Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-comparison/>
* Logical Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-logical/>
* Element Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-element/>
* Evaluation Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-evaluation/>
* Array Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-array/>
* Geospatial Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-geospatial/>
* Bitwise Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-bitwise/>
* `$expr`: <https://www.mongodb.com/docs/manual/reference/operator/query/expr/>
* `$jsonSchema`: <https://www.mongodb.com/docs/manual/reference/operator/query/jsonSchema/>
* Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
