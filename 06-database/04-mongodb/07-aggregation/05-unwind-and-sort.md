# MongoDB $unwind and $sort

`$unwind` and `$sort` are essential aggregation pipeline stages for transforming and organizing MongoDB documents.

* `$unwind` deconstructs an array field and creates a separate output document for each array element.
* `$sort` orders documents according to one or more specified fields.

These stages are frequently combined with `$match`, `$project`, `$group`, and `$lookup` to build reporting pipelines, process nested data, and prepare application responses.

# 🗁 Understanding $unwind

The `$unwind` stage deconstructs an array field from an input document.

It produces one output document for each element in that array.

Syntax:

```javascript
{
  $unwind: "$arrayField"
}
```

Consider the following collection:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: [
      "Laptop",
      "Mouse",
      "Keyboard"
    ]
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: [
      "Monitor",
      "Mouse"
    ]
  }
]);
```

Before `$unwind`, each order contains an array of products.

Execute:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  }
]);
```

Possible result:

```javascript
[
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Laptop"
  },
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Mouse"
  },
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Keyboard"
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: "Monitor"
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: "Mouse"
  }
]
```

Each array element becomes a separate document.

The other fields are preserved in every generated document.

# 🗁 Understanding $unwind Options

MongoDB supports an object syntax that provides additional control over array processing.

Syntax:

```javascript
{
  $unwind: {
    path: "$arrayField",
    includeArrayIndex: "indexField",
    preserveNullAndEmptyArrays: false
  }
}
```

Options:

| Option | Purpose |
| --- | --- |
| `path` | Specifies the array field |
| `includeArrayIndex` | Adds the original array index to each output document |
| `preserveNullAndEmptyArrays` | Controls whether null, missing, and empty arrays are preserved |

# 🗁 Using includeArrayIndex

`includeArrayIndex` adds the original array position to each output document.

Example:

```javascript
db.orders.aggregate([
  {
    $unwind: {
      path: "$products",
      includeArrayIndex: "productIndex"
    }
  }
]);
```

Possible result:

```javascript
[
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Laptop",
    productIndex: 0
  },
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Mouse",
    productIndex: 1
  },
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: "Keyboard",
    productIndex: 2
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: "Monitor",
    productIndex: 0
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: "Mouse",
    productIndex: 1
  }
]
```

The index starts at zero.

This is useful when array element order has business meaning, such as product positions in an order or steps in a workflow.

# 🗁 Preserving Null and Empty Arrays

By default, `$unwind` drops documents when the target field is:

* Missing.
* `null`.
* An empty array.

Use `preserveNullAndEmptyArrays: true` to retain those documents.

Example:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-003",
    customer: "Charlie",
    products: []
  },
  {
    orderNumber: "ORD-004",
    customer: "David",
    products: null
  },
  {
    orderNumber: "ORD-005",
    customer: "Emma"
  }
]);
```

Execute:

```javascript
db.orders.aggregate([
  {
    $unwind: {
      path: "$products",
      preserveNullAndEmptyArrays: true
    }
  }
]);
```

Documents with missing, null, or empty arrays remain in the result.

For an empty or missing array, the `products` field is omitted from the resulting document. For an explicitly null field, it remains null.

This option is particularly useful when you must retain parent documents even when they have no associated array elements.

# 🗁 Unwinding Non-Array Values

MongoDB also supports certain non-array values with `$unwind`.

If the target field contains a non-null, non-missing value that is not an array, MongoDB treats it as a single-element array.

Example:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    tags: [
      "electronics",
      "computer"
    ]
  },
  {
    name: "Mouse",
    tags: "accessory"
  }
]);
```

Execute:

```javascript
db.products.aggregate([
  {
    $unwind: "$tags"
  }
]);
```

The laptop produces two output documents, while the mouse produces one.

A null or missing value is handled according to `preserveNullAndEmptyArrays`.

# 🗁 Unwinding Embedded Documents

Arrays frequently contain embedded documents rather than simple values.

Example:

```javascript
db.orders.insertOne({
  orderNumber: "ORD-100",
  customer: "Alice",
  products: [
    {
      name: "Laptop",
      quantity: 1,
      price: 1200
    },
    {
      name: "Mouse",
      quantity: 2,
      price: 50
    }
  ]
});
```

Unwind the products array:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  }
]);
```

Each output document contains one embedded product object.

You can access its fields using dot notation:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $project: {
      _id: 0,
      orderNumber: 1,
      customer: 1,
      productName: "$products.name",
      quantity: "$products.quantity",
      price: "$products.price"
    }
  }
]);
```

This produces a flat structure suitable for reports and API responses.

# 🗁 Unwinding Nested Arrays

MongoDB supports nested arrays inside embedded documents.

Example:

```javascript
db.students.insertOne({
  name: "Alice",
  courses: [
    {
      title: "Database Systems",
      skills: [
        "SQL",
        "MongoDB"
      ]
    },
    {
      title: "Web Development",
      skills: [
        "JavaScript",
        "Node.js"
      ]
    }
  ]
});
```

You can unwind the outer array:

```javascript
db.students.aggregate([
  {
    $unwind: "$courses"
  }
]);
```

Then unwind the nested array:

```javascript
db.students.aggregate([
  {
    $unwind: "$courses"
  },
  {
    $unwind: "$courses.skills"
  }
]);
```

The second pipeline produces one document for each skill within each course.

This is useful for analyzing nested data, but every additional unwind can increase the number of intermediate documents.

# 🗁 Combining $unwind and $group

A common use case is calculating statistics from array elements.

Consider:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    products: [
      {
        name: "Laptop",
        quantity: 1,
        price: 1200
      },
      {
        name: "Mouse",
        quantity: 2,
        price: 50
      }
    ]
  },
  {
    orderNumber: "ORD-002",
    products: [
      {
        name: "Laptop",
        quantity: 2,
        price: 1200
      },
      {
        name: "Keyboard",
        quantity: 1,
        price: 100
      }
    ]
  }
]);
```

Calculate the total quantity sold for each product:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $group: {
      _id: "$products.name",
      totalQuantity: {
        $sum: "$products.quantity"
      }
    }
  }
]);
```

Possible result:

```javascript
[
  {
    _id: "Laptop",
    totalQuantity: 3
  },
  {
    _id: "Mouse",
    totalQuantity: 2
  },
  {
    _id: "Keyboard",
    totalQuantity: 1
  }
]
```

The pipeline:

* Expands each product array.
* Groups individual product records by name.
* Calculates total quantity for each product.

# 🗁 Understanding $sort

The `$sort` stage orders documents by one or more fields.

Syntax:

```javascript
{
  $sort: {
    fieldName: 1
  }
}
```

Sort directions:

| Value | Direction |
|---|---|
| `1` | Ascending |
| `-1` | Descending |

Ascending order places lower values before higher values.

Descending order places higher values before lower values.

Example collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    price: 1200,
    stock: 10
  },
  {
    name: "Mouse",
    price: 50,
    stock: 100
  },
  {
    name: "Keyboard",
    price: 100,
    stock: 50
  },
  {
    name: "Monitor",
    price: 400,
    stock: 15
  }
]);
```

Sort by price in ascending order:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: 1
    }
  }
]);
```

Sort by price in descending order:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1
    }
  }
]);
```

# 🗁 Sorting by Multiple Fields

You can sort by multiple fields in a single `$sort` stage.

MongoDB applies the sort fields in the order they are specified.

Example:

```javascript
db.employees.aggregate([
  {
    $sort: {
      department: 1,
      salary: -1
    }
  }
]);
```

This sorts employees:

* By department alphabetically.
* By salary from highest to lowest within each department.

The first sort field has the highest precedence.

# 🗁 Sorting Nested Fields

Use dot notation to sort by fields inside embedded documents.

Example:

```javascript
db.users.aggregate([
  {
    $sort: {
      "address.city": 1
    }
  }
]);
```

Sort by a nested numeric field:

```javascript
db.orders.aggregate([
  {
    $sort: {
      "payment.amount": -1
    }
  }
]);
```

Nested field sorting works with ordinary BSON values supported by MongoDB's sort ordering.

# 🗁 Sorting Array Fields

When sorting by an array field, MongoDB uses a representative array element as the sort key.

For ascending order, MongoDB uses the lowest array element.

For descending order, MongoDB uses the highest array element.

Example:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    scores: [
      80,
      95,
      70
    ]
  },
  {
    name: "Bob",
    scores: [
      60,
      85,
      90
    ]
  }
]);
```

Sort by scores in ascending order:

```javascript
db.students.aggregate([
  {
    $sort: {
      scores: 1
    }
  }
]);
```

MongoDB uses each array's lowest value as its ascending sort key.

This behavior is different from sorting individual array elements. If you need to sort or filter individual elements, use array expressions or unwind the array first.

# 🗁 Sorting with $unwind

`$sort` becomes particularly useful after `$unwind`.

Example:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $sort: {
      "products.price": -1
    }
  }
]);
```

The pipeline:

* Expands product arrays.
* Sorts individual product records by price.
* Places the most expensive products first.

You can also sort by multiple fields:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $sort: {
      "products.name": 1,
      "products.price": -1
    }
  }
]);
```

This sorts product names alphabetically and prices in descending order within each name.

# 🗁 Deterministic Sorting

When multiple documents have identical sort values, their relative order is not guaranteed.

For consistent results, include a unique tie-breaker.

Example:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1,
      _id: 1
    }
  }
]);
```

The `_id` field provides a unique secondary sort key.

Deterministic sorting is especially important for pagination and repeatable reports.

# 🗁 Combining $sort with $limit

You can use `$limit` after `$sort` to retrieve a fixed number of documents.

Example:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1,
      _id: 1
    }
  },
  {
    $limit: 3
  }
]);
```

This returns the three most expensive products.

A common reporting pattern is sorting and limiting results to identify top-performing records.

# 🗁 Combining $sort, $skip, and $limit

These stages can implement offset-based pagination.

Example:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1,
      _id: 1
    }
  },
  {
    $skip: 10
  },
  {
    $limit: 5
  }
]);
```

This skips the first ten sorted documents and returns the next five.

For large datasets, cursor-based pagination can be more efficient than repeatedly skipping large numbers of documents.

# 🗁 Sorting Grouped Results

`$group` does not guarantee the order of its output.

Use `$sort` after grouping when you need ordered aggregate results.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalRevenue: {
        $sum: {
          $multiply: [
            "$quantity",
            "$price"
          ]
        }
      }
    }
  },
  {
    $sort: {
      totalRevenue: -1,
      _id: 1
    }
  }
]);
```

This returns categories ordered by revenue, highest first.

The category name provides a deterministic tie-breaker.

# 🗁 Sorting with Collation

Collation controls language-specific string comparison behavior.

It can affect sorting, filtering, and string comparisons.

Example:

```javascript
db.users.aggregate(
  [
    {
      $sort: {
        name: 1
      }
    }
  ],
  {
    collation: {
      locale: "en",
      strength: 2
    }
  }
);
```

With this collation, comparisons are generally case-insensitive while still distinguishing accents.

The exact behavior depends on the selected locale and collation strength.

A compatible collation is also required for an index to support the relevant string operation.

# 🗁 Sorting with $sortArray

`$sortArray` sorts array elements inside an individual document.

Unlike `$sort`, which orders documents, `$sortArray` orders elements within an array.

Example:

```javascript
db.students.insertOne({
  name: "Alice",
  scores: [
    80,
    95,
    70,
    85
  ]
});
```

Sort the scores in ascending order:

```javascript
db.students.aggregate([
  {
    $project: {
      name: 1,
      sortedScores: {
        $sortArray: {
          input: "$scores",
          sortBy: 1
        }
      }
    }
  }
]);
```

Sort the scores in descending order:

```javascript
db.students.aggregate([
  {
    $project: {
      name: 1,
      sortedScores: {
        $sortArray: {
          input: "$scores",
          sortBy: -1
        }
      }
    }
  }
]);
```

You can also sort arrays of embedded documents:

```javascript
db.students.aggregate([
  {
    $project: {
      name: 1,
      sortedCourses: {
        $sortArray: {
          input: "$courses",
          sortBy: {
            score: -1
          }
        }
      }
    }
  }
]);
```

`$sortArray` sorts elements within each document without producing additional pipeline documents.

# 🗁 $sort vs $sortArray

| Feature | `$sort` | `$sortArray` |
| --- | --- | --- |
| Primary purpose | Sort pipeline documents | Sort elements within an array |
| Pipeline stage | Yes | No, aggregation expression |
| Typical location | Inside aggregation pipeline | Inside `$project`, `$set`, or another expression |
| Changes document order | Yes | No |
| Changes array element order | No | Yes |

Choose the operator according to whether you need to sort documents or array elements.

# 🗁 Sorting Performance

Sorting can be an expensive operation, particularly when processing large datasets.

Important considerations:

* An appropriate index can support sorting.
* A sort without index support may require an in-memory or disk-backed sort.
* A `$sort` stage can consume substantial memory.
* `$sort` and `$limit` may be optimized together.
* A preceding `$unwind` can increase the number of documents that must be sorted.
* Sorting after `$group` generally operates on grouped output rather than the original collection.
* A compound index may support multiple sort fields when its key pattern and directions are compatible with the requested sort.

Example index:

```javascript
db.products.createIndex({
  category: 1,
  price: -1
});
```

A matching pipeline might be:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics"
    }
  },
  {
    $sort: {
      price: -1
    }
  }
]);
```

Inspect the execution plan:

```javascript
db.products.explain("executionStats").aggregate([
  {
    $match: {
      category: "Electronics"
    }
  },
  {
    $sort: {
      price: -1
    }
  }
]);
```

Look for:

* `IXSCAN`.
* `COLLSCAN`.
* `SORT`.
* `totalKeysExamined`.
* `totalDocsExamined`.
* `nReturned`.

An explicit sort stage does not necessarily mean MongoDB must perform an in-memory sort. A suitable index may provide the requested order.

# 🗁 allowDiskUse for Large Sorts

Aggregation operations may need additional memory when processing large datasets.

You can enable disk usage for eligible aggregation stages:

```javascript
db.products.aggregate(
  [
    {
      $sort: {
        price: -1
      }
    }
  ],
  {
    allowDiskUse: true
  }
);
```

This allows eligible stages to spill temporary data to disk when necessary, subject to server configuration and stage-specific behavior.

Disk spilling can prevent certain memory-limit failures, but it may increase execution time and disk I/O.

It is not a replacement for suitable indexes or efficient pipeline design.

# 🗁 Combining $unwind, $match, $group, and $sort

These stages are frequently combined to analyze individual array elements.

Consider:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    customer: "Alice",
    products: [
      {
        name: "Laptop",
        category: "Electronics",
        quantity: 1,
        price: 1200
      },
      {
        name: "Mouse",
        category: "Accessories",
        quantity: 2,
        price: 50
      }
    ]
  },
  {
    orderNumber: "ORD-002",
    customer: "Bob",
    products: [
      {
        name: "Laptop",
        category: "Electronics",
        quantity: 2,
        price: 1200
      },
      {
        name: "Keyboard",
        category: "Accessories",
        quantity: 1,
        price: 100
      }
    ]
  },
  {
    orderNumber: "ORD-003",
    customer: "Charlie",
    products: [
      {
        name: "Monitor",
        category: "Electronics",
        quantity: 1,
        price: 400
      }
    ]
  }
]);
```

Calculate revenue per product and sort by highest revenue:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  },
  {
    $match: {
      "products.category": "Electronics"
    }
  },
  {
    $group: {
      _id: "$products.name",
      totalQuantity: {
        $sum: "$products.quantity"
      },
      totalRevenue: {
        $sum: {
          $multiply: [
            "$products.quantity",
            "$products.price"
          ]
        }
      }
    }
  },
  {
    $sort: {
      totalRevenue: -1,
      _id: 1
    }
  },
  {
    $project: {
      _id: 0,
      product: "$_id",
      totalQuantity: 1,
      totalRevenue: 1
    }
  }
]);
```

The pipeline:

* Expands product arrays.
* Filters electronics products.
* Groups records by product name.
* Calculates total quantity and revenue.
* Sorts products by revenue.
* Produces a clean output structure.

# 🗁 Common Mistakes

**Forgetting That $unwind Multiplies Documents**

A document containing five array elements produces five documents.

This can significantly increase pipeline processing.

**Expecting $unwind to Preserve Empty Arrays**

By default, empty arrays, null values, and missing fields do not produce output documents.

Use `preserveNullAndEmptyArrays` when necessary.

**Using $sort Without a Unique Tie-Breaker**

Documents with identical sort keys have no guaranteed relative order.

Add a unique field when deterministic ordering matters.

**Confusing $sort and $sortArray**

`$sort` orders pipeline documents.

`$sortArray` orders elements inside an array.

**Sorting Before Unnecessarily Expanding Arrays**

A sort performed before `$unwind` orders parent documents, not individual array elements.

Place stages according to the intended result.

**Assuming $group Preserves Order**

Grouping does not guarantee the order of output documents.

Add `$sort` after `$group` when ordering is required.

**Ignoring Sort Memory Usage**

Large sorts can require substantial memory or disk spilling.

Use suitable indexes and inspect execution plans.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    department: "Engineering",
    scores: [
      85,
      92,
      78
    ],
    courses: [
      {
        title: "Database",
        score: 90
      },
      {
        title: "JavaScript",
        score: 85
      }
    ]
  },
  {
    name: "Bob",
    department: "Marketing",
    scores: [
      75,
      88
    ],
    courses: [
      {
        title: "Marketing",
        score: 88
      },
      {
        title: "Analytics",
        score: 82
      }
    ]
  },
  {
    name: "Charlie",
    department: "Engineering",
    scores: [
      95,
      89,
      93
    ],
    courses: [
      {
        title: "Database",
        score: 96
      },
      {
        title: "Python",
        score: 91
      }
    ]
  }
]);
```

**Exercise: Basic Unwind**

* Unwind the `scores` array.
* Unwind the `courses` array.
* Return one document per course.
* Include the original array index.
* Preserve documents with empty arrays.

**Exercise: Nested Arrays**

* Unwind an array containing embedded documents.
* Access individual fields using dot notation.
* Process nested arrays through multiple unwind stages.
* Compare the number of documents before and after unwinding.

**Exercise: Array Aggregation**

* Calculate the average score per student.
* Calculate the highest score per student.
* Group course records by course title.
* Count how many students take each course.

**Exercise: Sorting**

* Sort students by name.
* Sort students by department and name.
* Sort students by their highest score.
* Sort course records by score in descending order.
* Add `_id` as a tie-breaker.

**Exercise: Array Sorting**

* Sort scores inside each student document using `$sortArray`.
* Sort courses by score.
* Compare `$sortArray` with `$unwind` followed by `$sort`.

**Exercise: Combined Pipeline**

Build a pipeline that:

* Unwinds the courses array.
* Filters courses with scores greater than or equal to 85.
* Groups results by course title.
* Calculates average score and number of students.
* Sorts courses by average score.
* Projects a clean report.

# 🗁 Knowledge Check

* What does `$unwind` do?
* How does `$unwind` change the number of documents?
* What is the purpose of `includeArrayIndex`?
* What does `preserveNullAndEmptyArrays` control?
* How does MongoDB handle a non-array value in `$unwind`?
* How can you unwind nested arrays?
* Why is `$unwind` frequently combined with `$group`?
* What does `$sort` do?
* What is the difference between ascending and descending order?
* How does MongoDB sort by multiple fields?
* Why is a unique tie-breaker important?
* How does MongoDB sort array fields?
* What is the purpose of `$sortArray`?
* What is the difference between `$sort` and `$sortArray`?
* Why should grouped results be explicitly sorted?
* How can indexes improve sorting performance?
* What does `allowDiskUse` do?
* Why can sorting after `$unwind` be expensive?
* How would you build a product revenue report from an array of embedded products?

# 🗁 Key Takeaways

* `$unwind` converts array elements into individual pipeline documents.
* Each array element generates a separate output document.
* `includeArrayIndex` records the original array position.
* `preserveNullAndEmptyArrays` retains documents with missing, null, or empty array values.
* `$unwind` also supports non-null scalar values.
* Nested arrays can be processed using multiple unwind stages.
* `$sort` orders pipeline documents.
* `1` means ascending and `-1` means descending.
* Multiple sort fields are evaluated in their specified order.
* A unique tie-breaker provides deterministic ordering.
* `$sortArray` sorts elements inside an array.
* `$sort` and `$sortArray` solve different sorting problems.
* `$group` does not guarantee output order.
* Suitable indexes can improve sorting performance.
* `allowDiskUse` supports eligible operations that need to spill temporary data to disk.
* Combining `$unwind`, `$match`, `$group`, and `$sort` enables detailed array-based analytics.

# 🗁 Further Reading

* `$unwind`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/unwind/>
* `$sort`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/sort/>
* `$sortArray`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/sortArray/>
* `$group`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/>
* `$project`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/project/>
* Aggregation Pipeline Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
* Aggregation Pipeline Limits: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-limits/>
