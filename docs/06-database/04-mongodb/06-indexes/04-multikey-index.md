# MongoDB Multikey Index

A **multikey index** is a MongoDB index that indexes values stored in array fields.

Unlike a regular index that indexes a single scalar value per document for a field, a multikey index can create index entries for individual elements of an array.

Multikey indexes allow MongoDB to efficiently query documents containing arrays.

They are particularly useful for applications that store:

* Product tags and categories.
* User roles and permissions.
* Skills and interests.
* Comments and embedded records.
* Multiple phone numbers.
* Product attributes.
* Geographic coordinates.

Understanding multikey indexes is essential when designing MongoDB collections that contain arrays.

# 🗁 Understanding Multikey Indexes

Consider a `products` collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    tags: ["electronics", "computer", "portable"]
  },
  {
    name: "Smartphone",
    tags: ["electronics", "mobile"]
  },
  {
    name: "Keyboard",
    tags: ["accessories", "computer"]
  },
  {
    name: "Mouse",
    tags: ["accessories", "computer", "wireless"]
  }
]);
```

Suppose the application frequently searches products by tag:

```javascript
db.products.find({
  tags: "electronics"
});
```

Without an appropriate index, MongoDB may scan the collection to locate matching documents.

Create an index:

```javascript
db.products.createIndex({
  tags: 1
});
```

Because `tags` is an array, MongoDB automatically creates a multikey index.

Conceptually, the index contains entries for individual array values:

```text
Multikey Index: tags_1

accessories
  ├── Keyboard
  └── Mouse

computer
  ├── Laptop
  ├── Keyboard
  └── Mouse

electronics
  ├── Laptop
  └── Smartphone

mobile
  └── Smartphone

portable
  └── Laptop

wireless
  └── Mouse
```

MongoDB maintains references from these index entries to the corresponding documents.

A document containing multiple array elements can therefore have multiple index entries.

# 🗁 How Multikey Indexes Work

When MongoDB creates an index on an array field, it indexes the array's individual elements rather than treating the entire array as one ordinary scalar value.

Example document:

```javascript
{
  name: "Laptop",
  tags: [
    "electronics",
    "computer",
    "portable"
  ]
}
```

Index:

```javascript
db.products.createIndex({
  tags: 1
});
```

Conceptually, MongoDB creates index entries for:

```text
electronics
computer
portable
```

This allows queries to find documents containing particular array values.

Example:

```javascript
db.products.find({
  tags: "computer"
});
```

The query matches documents whose `tags` array contains `"computer"`.

MongoDB automatically detects when an indexed field contains an array and marks the index as multikey.

You do not need to specify a separate `multikey: true` option.

# 🗁 Creating a Multikey Index

Use `createIndex()` on an array field.

Syntax:

```javascript
db.collection.createIndex({
  arrayField: 1
});
```

Example:

```javascript
db.products.createIndex({
  tags: 1
});
```

Create a descending multikey index:

```javascript
db.products.createIndex({
  tags: -1
});
```

The direction controls the ordering of indexed values.

Inspect the index:

```javascript
db.products.getIndexes();
```

After documents containing array values have been indexed, the index information can include:

```javascript
{
  key: {
    tags: 1
  },
  name: "tags_1",
  multikey: true,
  multikeyPaths: {
    tags: [0]
  }
}
```

The exact output depends on the MongoDB version and index metadata.

# 🗁 Querying Array Elements

Multikey indexes support common array query operations.

**Equality Query**

Find products containing a particular tag:

```javascript
db.products.find({
  tags: "electronics"
});
```

**Multiple Possible Values with $in**

```javascript
db.products.find({
  tags: {
    $in: ["electronics", "wireless"]
  }
});
```

This matches documents containing at least one of the specified values.

**Matching All Values with $all**

```javascript
db.products.find({
  tags: {
    $all: ["electronics", "computer"]
  }
});
```

This matches documents containing both values, regardless of their order.

**Array Size**

```javascript
db.products.find({
  tags: {
    $size: 3
  }
});
```

This finds documents whose `tags` arrays contain exactly three elements.

Although MongoDB can use multikey indexes for certain array queries, `$size` itself cannot use an index to satisfy the array-length condition.

# 🗁 Querying Embedded Documents in Arrays

MongoDB also supports arrays containing embedded documents.

Consider:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    skills: [
      {
        name: "JavaScript",
        level: "advanced"
      },
      {
        name: "Python",
        level: "intermediate"
      }
    ]
  },
  {
    name: "Bob",
    skills: [
      {
        name: "JavaScript",
        level: "beginner"
      },
      {
        name: "PHP",
        level: "advanced"
      }
    ]
  }
]);
```

Create an index on a nested array field:

```javascript
db.students.createIndex({
  "skills.name": 1
});
```

Query a skill:

```javascript
db.students.find({
  "skills.name": "JavaScript"
});
```

MongoDB can use the multikey index to locate students whose `skills` array contains a matching embedded document.

You can also create an index on another nested field:

```javascript
db.students.createIndex({
  "skills.level": 1
});
```

# 🗁 Using $elemMatch with Multikey Indexes

When multiple conditions must match the same array element, use `$elemMatch`.

Consider:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    skills: [
      {
        name: "JavaScript",
        level: "advanced"
      },
      {
        name: "Python",
        level: "beginner"
      }
    ]
  },
  {
    name: "Bob",
    skills: [
      {
        name: "JavaScript",
        level: "beginner"
      }
    ]
  }
]);
```

Suppose the requirement is to find students who have an advanced JavaScript skill.

An incorrect approach is:

```javascript
db.students.find({
  "skills.name": "JavaScript",
  "skills.level": "advanced"
});
```

This query can match different elements of the same array.

For example, it may match Alice because one element has `name: "JavaScript"` while another has `level: "advanced"`.

The correct query is:

```javascript
db.students.find({
  skills: {
    $elemMatch: {
      name: "JavaScript",
      level: "advanced"
    }
  }
});
```

`$elemMatch` ensures that both conditions apply to the same array element.

This distinction is important for both query correctness and multikey index optimization.

# 🗁 Compound Multikey Indexes

A compound index can contain an array field and a scalar field.

Example:

```javascript
db.products.createIndex({
  category: 1,
  tags: 1
});
```

Consider:

```javascript
{
  name: "Laptop",
  category: "Electronics",
  tags: ["computer", "portable"]
}
```

The index contains:

* The scalar `category` value.
* The individual values from the `tags` array.

MongoDB can use this compound multikey index for queries involving both fields.

Example:

```javascript
db.products.find({
  category: "Electronics",
  tags: "computer"
});
```

This can reduce the amount of data MongoDB needs to examine.

# 🗁 Compound Multikey Index Restrictions

MongoDB has an important restriction for compound multikey indexes.

**A compound multikey index cannot index more than one array-valued field in the same document.**

Consider:

```javascript
{
  name: "Laptop",
  tags: ["computer", "portable"],
  categories: ["electronics", "devices"]
}
```

Attempting to create:

```javascript
db.products.createIndex({
  tags: 1,
  categories: 1
});
```

can fail because both indexed fields contain arrays in the same document.

However, a compound index may contain multiple fields that are arrays in different documents, provided no individual document has arrays in more than one indexed field.

For example:

```javascript
{
  name: "Laptop",
  tags: ["computer", "portable"],
  category: "Electronics"
}
```

```javascript
{
  name: "Monitor",
  tags: "display",
  category: ["Electronics", "Accessories"]
}
```

The two fields can have array values in different documents without violating this particular restriction.

The restriction applies at the document level.

# 🗁 Unique Multikey Indexes

MongoDB supports unique multikey indexes.

Example:

```javascript
db.products.createIndex(
  {
    tags: 1
  },
  {
    unique: true
  }
);
```

A unique multikey index enforces uniqueness of indexed values across different documents.

However, duplicate array values within the same document do not necessarily cause a uniqueness violation.

For example:

```javascript
{
  name: "Laptop",
  tags: ["computer", "computer"]
}
```

The repeated value is represented as one relevant index key for that document.

But another document containing `"computer"` can violate the unique constraint.

Unique multikey indexes should be designed carefully because their behavior differs from enforcing uniqueness among array elements within one document.

# 🗁 Multikey Index and Sorting

Multikey indexes can support certain sorting operations, but array indexing introduces additional restrictions.

For example:

```javascript
db.products.createIndex({
  tags: 1
});
```

A query might request:

```javascript
db.products.find({
  tags: {
    $gte: "computer"
  }
}).sort({
  tags: 1
});
```

MongoDB may need a separate sort stage depending on the query bounds and index structure.

For multikey indexes, MongoDB generally requires all sort fields to have unbounded index bounds and no sort field to share a path prefix with a bounded multikey index field in order to avoid an in-memory sort.

This means that an index supporting array filtering does not automatically support every sort involving that array field.

Use `explain()` to verify whether a separate `SORT` stage is required.

# 🗁 Multikey Index and Index Bounds

Index bounds describe the ranges of index keys MongoDB examines during query execution.

Consider:

```javascript
db.products.find({
  tags: {
    $gte: "computer",
    $lte: "portable"
  }
});
```

MongoDB can use index bounds to restrict the values examined.

For queries involving multiple conditions on the same array field, the relationship between the predicates matters.

For example:

```javascript
db.students.find({
  scores: {
    $elemMatch: {
      $gte: 70,
      $lte: 90
    }
  }
});
```

`$elemMatch` guarantees that one array element satisfies both conditions.

Without `$elemMatch`, the lower and upper bounds may apply to different array elements.

This distinction affects how MongoDB can combine index bounds.

# 🗁 Multikey Index Metadata

MongoDB tracks whether an index is multikey and which indexed paths contain arrays.

Inspect index metadata:

```javascript
db.products.getIndexes();
```

For additional information, inspect collection statistics:

```javascript
db.products.stats();
```

The index specification may include:

* `key`
* `name`
* `unique`
* `multikey`
* `multikeyPaths`

`multikeyPaths` identifies the indexed field paths that contain array values.

This metadata helps MongoDB manage index behavior and query planning.

# 🗁 Analyzing Multikey Indexes with explain()

Use `explain("executionStats")` to analyze queries using multikey indexes.

Example:

```javascript
db.products.find({
  tags: "electronics"
}).explain("executionStats");
```

Look for:

```text
IXSCAN
```

The execution plan may also contain a `FETCH` stage because MongoDB needs to retrieve matching documents.

Important statistics include:

| Property | Description |
| --- | --- |
| `nReturned` | Number of returned documents. |
| `totalKeysExamined` | Number of index entries examined. |
| `totalDocsExamined` | Number of documents examined. |
| `winningPlan` | Selected execution plan. |
| `isMultiKey` | Indicates whether the selected index is multikey, when reported in the plan. |
| `multiKeyPaths` | Identifies paths that make the index multikey, when reported. |

Compare query performance before and after index creation.

An index scan does not guarantee that every query will be faster. Examine the number of keys and documents examined relative to the results returned.

# 🗁 Multikey Index Limitations

Important limitations include:

* A compound multikey index cannot index two array-valued fields in the same document.
* Array indexes can contain multiple index entries for one document.
* Multikey indexes can increase storage requirements.
* Array updates can require additional index maintenance.
* Some sorting operations require an additional sort stage.
* `$size` cannot use a multikey index to directly satisfy the array-length condition.
* Covered queries involving array fields have additional restrictions.
* Unique multikey indexes enforce uniqueness across documents, not uniqueness among elements within one document.

Understanding these restrictions helps prevent index design errors.

# 🗁 Multikey Index Best Practices

**Index Frequently Queried Arrays**

Create indexes on array fields that are regularly used in filtering operations.

**Avoid Unnecessarily Large Arrays**

Large arrays can generate many index entries and increase index storage and write costs.

**Use $elemMatch for Same-Element Conditions**

Use `$elemMatch` when multiple predicates must match one embedded array element.

**Understand Compound Index Restrictions**

Avoid compound multikey designs that contain multiple array-valued fields in the same document.

**Use Appropriate Field Paths**

For embedded documents, index the specific nested field frequently queried.

**Analyze Sorting Behavior**

Do not assume that an index used for filtering will also eliminate sorting.

**Measure Index Performance**

Use `explain("executionStats")` with representative data.

**Review Array Modeling**

If arrays grow without a practical limit, reconsider the document model. Referencing related documents or using a separate collection may be more appropriate.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "Electronics",
    tags: ["computer", "portable", "wireless"],
    features: [
      {
        name: "RAM",
        value: "16GB"
      },
      {
        name: "Storage",
        value: "512GB"
      }
    ]
  },
  {
    name: "Smartphone",
    category: "Electronics",
    tags: ["mobile", "wireless"],
    features: [
      {
        name: "RAM",
        value: "8GB"
      },
      {
        name: "Storage",
        value: "256GB"
      }
    ]
  },
  {
    name: "Keyboard",
    category: "Accessories",
    tags: ["computer", "wired"],
    features: [
      {
        name: "Connection",
        value: "USB"
      }
    ]
  }
]);
```

**Exercise: Create a Multikey Index**

* Create an index on `tags`.
* Inspect the index using `getIndexes()`.
* Identify the multikey metadata.
* Query products containing `"computer"`.

**Exercise: Array Query Operators**

Execute queries using:

* Direct array-element equality.
* `$in`.
* `$all`.
* `$size`.

Inspect which operations can benefit from the multikey index.

**Exercise: Embedded Array Indexing**

Create an index on:

```javascript
{
  "features.name": 1
}
```

Find products containing a feature named `"RAM"`.

**Exercise: Same-Element Matching**

Create documents with multiple embedded skill objects.

Find documents where the same skill has:

* `name: "JavaScript"`
* `level: "advanced"`

Compare a query using dot notation with a query using `$elemMatch`.

**Exercise: Compound Multikey Index**

Create:

```javascript
db.products.createIndex({
  category: 1,
  tags: 1
});
```

Query products using both fields.

Inspect the execution plan.

**Exercise: Compound Multikey Restriction**

Create documents containing two array fields.

Attempt to create a compound index on both array fields.

Observe the error and explain why MongoDB rejects the index.

**Exercise: Unique Multikey Index**

Create a separate collection.

Create a unique index on an array field.

Test repeated values within one document and duplicate values across different documents.

Explain the difference.

**Exercise: Query Performance**

* Run an array query without an index.
* Inspect the execution plan.
* Create a multikey index.
* Run the same query again.
* Compare keys examined and documents examined.

# 🗁 Knowledge Check

* What is a multikey index?
* How does MongoDB create a multikey index?
* Does a developer need to explicitly enable multikey indexing?
* How are array elements represented in a multikey index?
* Can a multikey index support equality queries?
* What is the purpose of `$elemMatch`?
* Why can dot-notation predicates match different array elements?
* Can a compound index contain an array field and a scalar field?
* What restriction applies when two indexed fields contain arrays?
* How do unique multikey indexes enforce uniqueness?
* Can duplicate array values exist within one document under a unique multikey index?
* Why can multikey indexes consume additional storage?
* Can multikey indexes always eliminate sorting?
* What does `multikeyPaths` describe?
* Why is `$size` not directly supported by multikey index bounds?
* How can you analyze a multikey index using `explain()`?

# 🗁 Key Takeaways

* Multikey indexes support efficient queries on array fields.
* MongoDB automatically creates multikey indexes when indexed fields contain arrays.
* Each distinct array value can produce an index entry associated with its document.
* Multikey indexes support queries involving array elements and embedded documents.
* `$elemMatch` ensures multiple conditions match the same array element.
* Compound multikey indexes cannot index multiple array-valued fields in the same document.
* Unique multikey indexes enforce uniqueness across documents, not among elements within one document.
* Sorting and covered queries have additional multikey restrictions.
* Large arrays increase index storage and maintenance costs.
* `explain("executionStats")` helps evaluate multikey index performance.

# 🗁 Further Reading

* Multikey Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/>
* Multikey Index Bounds: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/multikey-index-bounds/>
* Compound Multikey Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/#compound-multikey-indexes>
* `$elemMatch`: <https://www.mongodb.com/docs/manual/reference/operator/query/elemMatch/>
* Array Query Operators: <https://www.mongodb.com/docs/manual/reference/operator/query-array/>
* Unique Indexes: <https://www.mongodb.com/docs/manual/core/index-unique/>
* Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
