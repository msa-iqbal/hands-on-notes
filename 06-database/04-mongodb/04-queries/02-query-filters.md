# MongoDB Query Filters

MongoDB query filters determine which documents match a query.

A filter is a BSON document containing field conditions and query operators. MongoDB evaluates these conditions against documents and returns only those that satisfy the filter.

Query filters are essential for retrieving specific records efficiently.

They are commonly used to:

* Match exact field values.
* Compare numeric and date values.
* Check whether fields exist.
* Match multiple conditions.
* Combine logical conditions.
* Search nested documents.
* Filter array elements.
* Match values using regular expressions.
* Exclude unwanted documents.

This document focuses on constructing query filters. Individual query operators are covered in greater detail in the next document.

# 🗁 Understanding Query Filters

A query filter is an object passed to MongoDB query methods such as `find()` and `findOne()`.

Syntax:

```javascript
db.collection.find({
  field: value
});
```

Example:

```javascript
db.users.find({
  city: "Dhaka"
});
```

This retrieves documents where the `city` field matches `"Dhaka"`.

Consider the following sample collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    age: 25,
    city: "Dhaka",
    department: "Engineering",
    active: true,
    salary: 60000
  },
  {
    name: "Bob",
    age: 30,
    city: "Chittagong",
    department: "Marketing",
    active: true,
    salary: 45000
  },
  {
    name: "Charlie",
    age: 22,
    city: "Dhaka",
    department: "Engineering",
    active: false,
    salary: 35000
  },
  {
    name: "David",
    age: 35,
    city: "Sylhet",
    department: "Finance",
    active: true,
    salary: 80000
  },
  {
    name: "Emma",
    age: 28,
    city: "Dhaka",
    department: "Marketing",
    active: true,
    salary: 55000
  }
]);
```

The following examples use this collection.

# 🗁 Empty Query Filter

An empty filter matches every document.

```javascript
db.users.find({});
```

This returns all documents in the collection.

The following forms are equivalent:

```javascript
db.users.find();

db.users.find({});
```

Use an empty filter when no conditions are required.

# 🗁 Equality Filters

Equality filters match documents whose field values equal a specified value.

Example:

```javascript
db.users.find({
  city: "Dhaka"
});
```

Find users in the Engineering department:

```javascript
db.users.find({
  department: "Engineering"
});
```

Find active users:

```javascript
db.users.find({
  active: true
});
```

You can also specify equality explicitly using `$eq`.

```javascript
db.users.find({
  age: {
    $eq: 25
  }
});
```

This is equivalent to:

```javascript
db.users.find({
  age: 25
});
```

The shorthand form is preferable for simple equality conditions.

# 🗁 Comparison Filters

Comparison filters match documents based on relationships between field values.

Common comparison operators:

| Operator | Meaning |
| --- | --- |
| `$eq` | Equal to |
| `$ne` | Not equal to |
| `$gt` | Greater than |
| `$gte` | Greater than or equal to |
| `$lt` | Less than |
| `$lte` | Less than or equal to |
| `$in` | Matches any value in an array |
| `$nin` | Matches none of the values in an array |

Find users older than 25:

```javascript
db.users.find({
  age: {
    $gt: 25
  }
});
```

Find users aged 25 or older:

```javascript
db.users.find({
  age: {
    $gte: 25
  }
});
```

Find users younger than 30:

```javascript
db.users.find({
  age: {
    $lt: 30
  }
});
```

Find users aged 30 or younger:

```javascript
db.users.find({
  age: {
    $lte: 30
  }
});
```

Find users who are not 25:

```javascript
db.users.find({
  age: {
    $ne: 25
  }
});
```

Comparison operators are especially useful for filtering numbers, dates, and other comparable BSON values.

# 🗁 Multiple Comparison Conditions

You can specify multiple operators for the same field.

Example:

```javascript
db.users.find({
  age: {
    $gte: 25,
    $lte: 30
  }
});
```

This retrieves users whose ages are between 25 and 30, inclusive.

Find users with salaries between 40,000 and 60,000:

```javascript
db.users.find({
  salary: {
    $gte: 40000,
    $lte: 60000
  }
});
```

Multiple operators on the same field are combined using AND logic.

# 🗁 Membership Filters

The `$in` operator matches documents where a field equals any value in a specified array.

Example:

```javascript
db.users.find({
  city: {
    $in: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

This retrieves users from either Dhaka or Sylhet.

The `$nin` operator matches documents where a field does not equal any specified value.

Example:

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

This retrieves users whose city is neither Dhaka nor Sylhet.

An important detail: `$nin` also matches documents where the field is missing.

If field existence matters, combine the filter with `$exists`.

```javascript
db.users.find({
  city: {
    $exists: true,
    $nin: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

# 🗁 Logical Filters

Logical operators combine multiple query conditions.

Common logical operators:

| Operator | Meaning |
| --- | --- |
| `$and` | All specified conditions must match. |
| `$or` | At least one condition must match. |
| `$nor` | None of the conditions may match. |
| `$not` | Negates a specified operator expression. |

**Implicit AND**

MongoDB automatically combines different field conditions using AND logic.

```javascript
db.users.find({
  city: "Dhaka",
  active: true
});
```

This retrieves users who live in Dhaka and are active.

**Explicit AND**

Use `$and` when conditions need to be represented as separate query expressions.

```javascript
db.users.find({
  $and: [
    {
      age: {
        $gte: 25
      }
    },
    {
      salary: {
        $gte: 50000
      }
    }
  ]
});
```

**OR**

Use `$or` when at least one condition must match.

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

This retrieves users from Dhaka or Sylhet.

**NOR**

Use `$nor` when none of the specified conditions should match.

```javascript
db.users.find({
  $nor: [
    {
      city: "Dhaka"
    },
    {
      active: false
    }
  ]
});
```

This excludes users who live in Dhaka and users who are inactive.

**NOT**

Use `$not` to negate an operator expression.

```javascript
db.users.find({
  age: {
    $not: {
      $gt: 30
    }
  }
});
```

This matches documents where `age` is not greater than 30, including documents where `age` is missing.

For clarity, use `$lte` when the intended condition is simply less than or equal to 30.

# 🗁 Combining Logical Conditions

Logical operators can be nested to construct complex filters.

Example:

Find users who:

* Are active.
* Live in Dhaka or Sylhet.
* Have a salary greater than 40,000.

```javascript
db.users.find({
  active: true,
  salary: {
    $gt: 40000
  },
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

MongoDB evaluates the conditions using implicit AND between the top-level fields and the `$or` expression.

Conceptually:

```text
active = true
       AND
salary > 40000
       AND
(
  city = Dhaka
  OR
  city = Sylhet
)
```

Complex filters should be structured carefully to make their intended logic clear.

# 🗁 Field Existence Filters

The `$exists` operator checks whether a field is present in a document.

Find users with an email field:

```javascript
db.users.find({
  email: {
    $exists: true
  }
});
```

Find users without an email field:

```javascript
db.users.find({
  email: {
    $exists: false
  }
});
```

`$exists: true` also matches documents where the field explicitly contains `null`.

It checks field presence, not whether the field contains a meaningful value.

# 🗁 Null Filters

MongoDB distinguishes between missing fields and fields explicitly assigned `null`.

Consider:

```javascript
db.users.insertMany([
  {
    name: "Frank",
    phone: null
  },
  {
    name: "Grace"
  },
  {
    name: "Henry",
    phone: "01700000000"
  }
]);
```

Find documents where `phone` is null or missing:

```javascript
db.users.find({
  phone: null
});
```

Find documents where `phone` explicitly contains null:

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

Find documents where `phone` is neither null nor missing:

```javascript
db.users.find({
  phone: {
    $exists: true,
    $ne: null
  }
});
```

These filters are useful when working with optional fields.

# 🗁 Type Filters

The `$type` operator matches documents based on the BSON type of a field.

Example:

```javascript
db.users.find({
  age: {
    $type: "int"
  }
});
```

This matches documents whose `age` field has the BSON type `int`.

Other BSON type names include:

| BSON Type | `$type` Value |
| --- | --- |
| String | `"string"` |
| Integer | `"int"` |
| Long | `"long"` |
| Double | `"double"` |
| Decimal | `"decimal"` |
| Boolean | `"bool"` |
| Date | `"date"` |
| ObjectId | `"objectId"` |
| Array | `"array"` |
| Object | `"object"` |
| Null | `"null"` |

Find documents where `salary` is stored as a decimal:

```javascript
db.users.find({
  salary: {
    $type: "decimal"
  }
});
```

You can also provide an array of BSON types.

```javascript
db.users.find({
  age: {
    $type: [
      "int",
      "long",
      "double"
    ]
  }
});
```

For array-valued fields, `$type` has special behavior: it can match an array containing an element of the specified type. Use the `"array"` type when you specifically want to match the field itself as an array.

# 🗁 Regular Expression Filters

Regular expressions allow pattern-based string matching.

Find names beginning with `A`:

```javascript
db.users.find({
  name: {
    $regex: "^A"
  }
});
```

Find names ending with `e`:

```javascript
db.users.find({
  name: {
    $regex: "e$"
  }
});
```

Find names containing `li`:

```javascript
db.users.find({
  name: {
    $regex: "li"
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

Regular expressions are powerful, but poorly designed patterns can cause expensive queries.

Anchored expressions and suitable indexes can help with performance in supported cases.

# 🗁 Array Filters

MongoDB supports filtering documents based on array contents.

Consider:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    tags: [
      "electronics",
      "computer",
      "portable"
    ]
  },
  {
    name: "Phone",
    tags: [
      "electronics",
      "mobile"
    ]
  },
  {
    name: "Chair",
    tags: [
      "furniture",
      "office"
    ]
  }
]);
```

Find products containing `electronics`:

```javascript
db.products.find({
  tags: "electronics"
});
```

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

Find products whose `tags` array contains at least one element matching a condition:

```javascript
db.products.find({
  tags: {
    $elemMatch: {
      $regex: "elec"
    }
  }
});
```

For arrays containing embedded documents, `$elemMatch` is especially important because it ensures that multiple conditions are satisfied by the same array element.

# 🗁 Embedded Document Filters

MongoDB supports filtering fields inside embedded documents using dot notation.

Consider:

```javascript
db.employees.insertOne({
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
});
```

Find employees from Dhaka:

```javascript
db.employees.find({
  "address.city": "Dhaka"
});
```

Find employees from Bangladesh:

```javascript
db.employees.find({
  "address.country": "Bangladesh"
});
```

Nested field conditions can also use comparison operators.

```javascript
db.employees.find({
  "address.city": {
    $in: [
      "Dhaka",
      "Sylhet"
    ]
  }
});
```

Dot notation makes embedded document queries flexible without requiring exact matching of the entire nested object.

# 🗁 Filtering Arrays of Embedded Documents

Consider an `orders` collection:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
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
  },
  {
    orderNumber: "ORD-002",
    items: [
      {
        product: "Keyboard",
        quantity: 1,
        price: 80
      },
      {
        product: "Monitor",
        quantity: 1,
        price: 300
      }
    ]
  }
]);
```

A simple query can match different array elements independently.

```javascript
db.orders.find({
  "items.quantity": {
    $gte: 2
  },
  "items.price": {
    $gt: 100
  }
});
```

This query can match a document where one item satisfies the quantity condition and another item satisfies the price condition.

Use `$elemMatch` when both conditions must match the same array element.

```javascript
db.orders.find({
  items: {
    $elemMatch: {
      quantity: {
        $gte: 2
      },
      price: {
        $gt: 100
      }
    }
  }
});
```

The distinction is important when querying arrays of embedded documents.

# 🗁 Date Filters

MongoDB supports comparison filters against BSON Date values.

Consider:

```javascript
db.events.insertMany([
  {
    name: "Event A",
    createdAt: ISODate("2026-01-10T10:00:00Z")
  },
  {
    name: "Event B",
    createdAt: ISODate("2026-02-15T12:00:00Z")
  },
  {
    name: "Event C",
    createdAt: ISODate("2026-03-20T15:00:00Z")
  }
]);
```

Find events created after February 1, 2026:

```javascript
db.events.find({
  createdAt: {
    $gt: ISODate("2026-02-01T00:00:00Z")
  }
});
```

Find events within February 2026:

```javascript
db.events.find({
  createdAt: {
    $gte: ISODate("2026-02-01T00:00:00Z"),
    $lt: ISODate("2026-03-01T00:00:00Z")
  }
});
```

Using an inclusive lower boundary and exclusive upper boundary is a reliable pattern for date ranges.

MongoDB Date values represent timestamps in UTC with millisecond precision.

# 🗁 Geospatial Filters

MongoDB supports geospatial query filters for location-based applications.

For example, a location can be stored using GeoJSON:

```javascript
db.places.insertOne({
  name: "Office",
  location: {
    type: "Point",
    coordinates: [
      90.4125,
      23.8103
    ]
  }
});
```

GeoJSON coordinates use longitude first and latitude second.

Create a geospatial index:

```javascript
db.places.createIndex({
  location: "2dsphere"
});
```

Find locations within a specified distance:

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

The `$maxDistance` value is measured in meters for GeoJSON queries using a `2dsphere` index.

Geospatial filtering is useful for:

* Nearby restaurants.
* Delivery services.
* Location tracking.
* Mapping applications.
* Geographic search.

# 🗁 Combining Filters with Projection

A query filter determines which documents match.

A projection determines which fields are returned.

Example:

```javascript
db.users.find(
  {
    city: "Dhaka",
    active: true
  },
  {
    name: 1,
    age: 1,
    city: 1,
    _id: 0
  }
);
```

This retrieves active users from Dhaka but returns only their name, age, and city.

The `_id` field is included by default unless explicitly excluded.

Projection is covered in detail in the dedicated projection document.

# 🗁 Practical Example: E-Commerce Search

Create a products collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "electronics",
    price: 1200,
    stock: 10,
    active: true,
    tags: [
      "computer",
      "portable"
    ]
  },
  {
    name: "Phone",
    category: "electronics",
    price: 800,
    stock: 25,
    active: true,
    tags: [
      "mobile",
      "portable"
    ]
  },
  {
    name: "Desk",
    category: "furniture",
    price: 300,
    stock: 5,
    active: true,
    tags: [
      "office",
      "wood"
    ]
  },
  {
    name: "Headphones",
    category: "electronics",
    price: 150,
    stock: 0,
    active: false,
    tags: [
      "audio",
      "wireless"
    ]
  }
]);
```

Find active electronics:

```javascript
db.products.find({
  category: "electronics",
  active: true
});
```

Find products priced between 100 and 1000:

```javascript
db.products.find({
  price: {
    $gte: 100,
    $lte: 1000
  }
});
```

Find products in electronics or furniture:

```javascript
db.products.find({
  category: {
    $in: [
      "electronics",
      "furniture"
    ]
  }
});
```

Find products that have available stock:

```javascript
db.products.find({
  stock: {
    $gt: 0
  }
});
```

Find products with either the `portable` or `wireless` tag:

```javascript
db.products.find({
  tags: {
    $in: [
      "portable",
      "wireless"
    ]
  }
});
```

Find products that contain both `electronics` and `portable` tags:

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

Find products matching multiple business conditions:

```javascript
db.products.find({
  active: true,
  stock: {
    $gt: 0
  },
  price: {
    $lt: 1000
  },
  category: {
    $in: [
      "electronics",
      "furniture"
    ]
  }
});
```

This query combines equality, comparison, and membership filters.

# 🗁 Query Filter Design Principles

When designing filters for production applications, consider the following principles.

**Use specific conditions**

Avoid retrieving an entire collection when only a subset of documents is needed.

**Understand logical grouping**

Use explicit `$and`, `$or`, and `$nor` expressions when they improve readability.

**Handle optional fields correctly**

Distinguish between missing, null, and non-null values.

**Use `$elemMatch` for related array conditions**

Ensure that multiple conditions apply to the same embedded array element when required.

**Use appropriate BSON types**

A string containing a number is not equivalent to a BSON numeric value.

**Prefer bounded queries**

Combine filters with sorting and limits when applications only need a limited result set.

**Consider index support**

Filters used frequently should be evaluated against available indexes.

**Avoid unnecessary regular expressions**

Pattern matching can be expensive, especially with unanchored expressions.

# 🗁 Common Mistakes

**Using OR when AND is intended**

Multiple top-level field conditions are combined with AND logic.

**Confusing `$ne` and `$nin`**

`$ne` compares against one value, while `$nin` compares against multiple values.

Both can also match documents where the queried field is missing.

**Assuming `$exists: true` means a field is non-null**

A field containing `null` still exists.

**Using `$elemMatch` incorrectly**

`$elemMatch` applies multiple conditions to the same array element.

Without it, different elements may satisfy different conditions.

**Confusing embedded document matching with dot notation**

Matching an entire embedded document is stricter than matching individual nested fields.

**Ignoring BSON types**

A numeric string and a numeric BSON value are different values.

**Using inefficient regular expressions**

Unanchored or complex patterns can increase query execution cost.

**Assuming filters guarantee result order**

A filter controls which documents match, not their ordering.

Use `sort()` when a specific order is required.

# 🗁 Practical Exercises

Use the following collection:

```javascript
db.employees.insertMany([
  {
    name: "Alice",
    age: 25,
    department: "Engineering",
    salary: 60000,
    city: "Dhaka",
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
    department: "Marketing",
    salary: 45000,
    city: "Chittagong",
    active: true,
    skills: [
      "SEO",
      "Analytics"
    ]
  },
  {
    name: "Charlie",
    age: 22,
    department: "Engineering",
    salary: 35000,
    city: "Dhaka",
    active: false,
    skills: [
      "Python",
      "MongoDB"
    ]
  },
  {
    name: "David",
    age: 35,
    department: "Finance",
    salary: 80000,
    city: "Sylhet",
    active: true,
    skills: [
      "Accounting",
      "Excel"
    ]
  },
  {
    name: "Emma",
    age: 28,
    department: "Engineering",
    salary: 55000,
    city: "Dhaka",
    active: true,
    skills: [
      "JavaScript",
      "React",
      "Node.js"
    ]
  }
]);
```

**Exercise: Equality Filters**

* Find employees from Dhaka.
* Find Engineering employees.
* Find active employees.

**Exercise: Comparison Filters**

* Find employees older than 25.
* Find employees with salaries greater than 50,000.
* Find employees aged between 22 and 30.
* Find employees earning at least 55,000.

**Exercise: Membership Filters**

* Find employees from Dhaka or Sylhet.
* Find employees outside Dhaka and Sylhet.
* Find employees in Engineering or Finance.

**Exercise: Logical Filters**

* Find active Engineering employees.
* Find employees who live in Dhaka or earn more than 70,000.
* Find employees who are neither active nor from Dhaka.
* Find employees older than 25 with a salary below 80,000.

**Exercise: Array Filters**

* Find employees with the JavaScript skill.
* Find employees with both JavaScript and Node.js.
* Find employees with either MongoDB or React.

**Exercise: Missing and Null Fields**

Insert documents with missing and null email fields.

Write filters to retrieve each group separately.

**Exercise: Nested Document Filters**

Add an embedded address object to employees.

Find employees by `address.city`.

**Exercise: Regular Expressions**

* Find employee names beginning with `A`.
* Find names ending with `a`.
* Find names containing `li`.
* Perform a case-insensitive search.

**Exercise: Complex Query**

Find employees who:

* Are active.
* Work in Engineering or Finance.
* Earn more than 40,000.
* Are older than 24.

Write one MongoDB query that satisfies all conditions.

# 🗁 Knowledge Check

* What is a MongoDB query filter?
* What does an empty query filter match?
* What is the difference between equality and comparison filters?
* What is the difference between `$in` and `$nin`?
* How does MongoDB combine multiple top-level conditions?
* When should `$and` and `$or` be used?
* What does `$nor` do?
* How does `$not` work?
* What is the purpose of `$exists`?
* How can explicit null values be distinguished from missing fields?
* What does `$type` check?
* How can regular expressions be used in query filters?
* What is the difference between `$all` and `$in`?
* When should `$elemMatch` be used?
* How do you filter embedded document fields?
* How are date ranges constructed?
* What is a `2dsphere` index used for?
* What is the difference between a query filter and a projection?

# 🗁 Key Takeaways

* Query filters determine which MongoDB documents match a query.
* Equality filters match exact values.
* Comparison operators support numeric, date, and other value comparisons.
* `$in` and `$nin` provide membership-based filtering.
* Logical operators combine and negate query conditions.
* `$exists` checks field presence.
* MongoDB distinguishes between missing and null fields.
* `$type` checks BSON data types.
* Regular expressions support pattern-based string matching.
* Array filters support `$all` and `$elemMatch`.
* Dot notation allows queries against nested document fields.
* Date and geospatial filters support specialized application requirements.
* Good filter design improves query clarity and performance.

# 🗁 Further Reading

* Query Documents: <https://www.mongodb.com/docs/manual/tutorial/query-documents/>
* Query Selectors: <https://www.mongodb.com/docs/manual/reference/operator/query/>
* Comparison Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-comparison/>
* Logical Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-logical/>
* Element Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-element/>
* Evaluation Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-evaluation/>
* Array Query Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-array/>
* BSON Types: <https://www.mongodb.com/docs/manual/reference/bson-types/>
* Geospatial Queries: <https://www.mongodb.com/docs/manual/geospatial-queries/>
