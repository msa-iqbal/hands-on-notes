# MongoDB Aggregation Basics

Aggregation is a MongoDB feature used to process documents, perform calculations, transform data, and generate summarized results.

It allows applications to perform complex data-processing operations directly inside the database.

With aggregation, you can:

* Filter documents.
* Select and reshape fields.
* Group documents.
* Calculate totals and averages.
* Sort and limit results.
* Join related collections.
* Transform arrays and nested documents.
* Build analytical reports.
* Perform multi-stage data-processing operations.

MongoDB aggregation is primarily implemented through the **aggregation pipeline**.

# 🗁 What Is Aggregation?

Consider an `orders` collection:

```javascript
db.orders.insertMany([
  {
    customer: "Alice",
    product: "Laptop",
    category: "Electronics",
    amount: 1200,
    status: "completed"
  },
  {
    customer: "Bob",
    product: "Phone",
    category: "Electronics",
    amount: 800,
    status: "completed"
  },
  {
    customer: "Alice",
    product: "Keyboard",
    category: "Accessories",
    amount: 100,
    status: "pending"
  },
  {
    customer: "Charlie",
    product: "Monitor",
    category: "Electronics",
    amount: 400,
    status: "completed"
  }
]);
```

Suppose you want to calculate the total revenue from completed orders.

A normal `find()` query can retrieve matching documents:

```javascript
db.orders.find({
  status: "completed"
});
```

However, calculating totals requires additional processing.

Aggregation can perform filtering and calculation together:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: null,
      totalRevenue: {
        $sum: "$amount"
      }
    }
  }
]);
```

Example result:

```javascript
[
  {
    _id: null,
    totalRevenue: 2400
  }
]
```

MongoDB processes the matching documents and returns a calculated result.

# 🗁 Aggregation Pipeline

An aggregation pipeline is a sequence of processing stages.

Each stage receives documents from the previous stage, processes them, and passes the resulting documents to the next stage.

The general structure is:

```javascript
db.collection.aggregate([
  {
    stageName: {
      // Stage configuration
    }
  },
  {
    anotherStage: {
      // Stage configuration
    }
  }
]);
```

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: "$amount"
      }
    }
  },
  {
    $sort: {
      totalSales: -1
    }
  }
]);
```

The pipeline performs these operations:

* `$match` filters completed orders.
* `$group` groups orders by category.
* `$sort` sorts categories by total sales in descending order.

Each stage transforms the stream of documents passed through the pipeline.

# 🗁 Aggregation vs find()

Both `find()` and `aggregate()` retrieve information from MongoDB, but they serve different purposes.

| Feature | find() | aggregate() |
| --- | --- | --- |
| Filtering | Yes | Yes |
| Projection | Yes | Yes |
| Sorting | Yes | Yes |
| Pagination | Yes | Yes |
| Grouping | No direct grouping stage | Yes |
| Calculations | Limited | Extensive |
| Joining collections | No | Yes, using `$lookup` |
| Array transformation | Limited | Extensive |
| Multi-stage processing | No | Yes |

Use `find()` for straightforward document retrieval.

Use `aggregate()` when you need multiple processing operations, calculations, grouping, or data transformation.

# 🗁 Common Aggregation Stages

MongoDB provides many aggregation stages.

The following are among the most commonly used:

| Stage | Purpose |
| --- | --- |
| `$match` | Filters documents |
| `$project` | Selects or transforms fields |
| `$set` | Adds or updates fields |
| `$addFields` | Adds computed fields |
| `$unset` | Removes fields |
| `$group` | Groups documents and calculates values |
| `$sort` | Sorts documents |
| `$limit` | Limits the number of documents |
| `$skip` | Skips documents |
| `$count` | Counts documents |
| `$unwind` | Deconstructs array fields |
| `$lookup` | Joins another collection |
| `$replaceRoot` | Replaces the document root |
| `$replaceWith` | Replaces the document |
| `$facet` | Runs multiple sub-pipelines |
| `$bucket` | Groups documents into ranges |
| `$sample` | Selects random documents |
| `$unionWith` | Combines results from another collection |
| `$merge` | Writes aggregation results into a collection |
| `$out` | Writes aggregation results to a collection |

Different stages serve different purposes and have their own syntax and restrictions.

# 🗁 Understanding $match

`$match` filters documents based on query conditions.

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  }
]);
```

This returns only completed orders.

You can use comparison operators:

```javascript
db.orders.aggregate([
  {
    $match: {
      amount: {
        $gte: 500
      }
    }
  }
]);
```

You can combine multiple conditions:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed",
      amount: {
        $gte: 500
      }
    }
  }
]);
```

`$match` uses MongoDB query-filter syntax.

# 🗁 Understanding $project

`$project` controls the fields included in the output documents.

Example:

```javascript
db.orders.aggregate([
  {
    $project: {
      _id: 0,
      customer: 1,
      product: 1,
      amount: 1
    }
  }
]);
```

The output contains only the selected fields.

You can also create computed fields:

```javascript
db.orders.aggregate([
  {
    $project: {
      _id: 0,
      customer: 1,
      amount: 1,
      tax: {
        $multiply: [
          "$amount",
          0.10
        ]
      }
    }
  }
]);
```

The `tax` field is calculated from the original `amount` field.

# 🗁 Understanding $group

`$group` combines documents according to a grouping expression.

It is commonly used for:

* Total sales.
* Revenue by category.
* Orders per customer.
* Average product prices.
* Maximum and minimum values.
* Statistical summaries.

Example:

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: "$amount"
      }
    }
  }
]);
```

The `_id` field identifies the grouping key.

In this example, documents are grouped by category.

To group all documents together:

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: null,
      totalOrders: {
        $sum: 1
      }
    }
  }
]);
```

This produces one result containing the total number of documents.

# 🗁 Aggregation Accumulators

Accumulators calculate values while processing grouped documents.

Common accumulators include:

| Accumulator | Purpose |
| --- | --- |
| `$sum` | Calculates a sum |
| `$avg` | Calculates an average |
| `$min` | Returns the minimum value |
| `$max` | Returns the maximum value |
| `$first` | Returns the first value in a group |
| `$last` | Returns the last value in a group |
| `$push` | Collects values into an array |
| `$addToSet` | Collects unique values into an array |
| `$count` | Counts documents in a group |

Example:

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: "$amount"
      },
      averageSales: {
        $avg: "$amount"
      },
      highestSale: {
        $max: "$amount"
      },
      lowestSale: {
        $min: "$amount"
      },
      orderCount: {
        $sum: 1
      }
    }
  }
]);
```

Accumulators are especially useful for analytical queries and reporting.

# 🗁 Understanding $sort

`$sort` orders documents according to one or more fields.

Ascending:

```javascript
db.orders.aggregate([
  {
    $sort: {
      amount: 1
    }
  }
]);
```

Descending:

```javascript
db.orders.aggregate([
  {
    $sort: {
      amount: -1
    }
  }
]);
```

Multiple fields:

```javascript
db.orders.aggregate([
  {
    $sort: {
      category: 1,
      amount: -1
    }
  }
]);
```

MongoDB sorts by `category` first and then by `amount` within each category.

For deterministic ordering, include a unique tie-breaker when multiple documents may have identical sort values.

# 🗁 Understanding $limit and $skip

`$limit` restricts the number of documents passed to the next stage.

```javascript
db.orders.aggregate([
  {
    $limit: 5
  }
]);
```

`$skip` skips a specified number of documents.

```javascript
db.orders.aggregate([
  {
    $skip: 10
  }
]);
```

They can be combined for pagination:

```javascript
const page = 2;
const pageSize = 10;

db.orders.aggregate([
  {
    $sort: {
      _id: 1
    }
  },
  {
    $skip: (page - 1) * pageSize
  },
  {
    $limit: pageSize
  }
]);
```

For large offsets, range-based pagination may be more efficient than repeatedly skipping large numbers of documents.

# 🗁 Understanding $unwind

`$unwind` deconstructs an array field and creates a separate output document for each array element.

Consider:

```javascript
{
  customer: "Alice",
  products: [
    "Laptop",
    "Mouse",
    "Keyboard"
  ]
}
```

Pipeline:

```javascript
db.orders.aggregate([
  {
    $unwind: "$products"
  }
]);
```

The output contains separate documents:

```javascript
[
  {
    customer: "Alice",
    products: "Laptop"
  },
  {
    customer: "Alice",
    products: "Mouse"
  },
  {
    customer: "Alice",
    products: "Keyboard"
  }
]
```

This is useful when processing array elements individually.

# 🗁 Understanding $lookup

`$lookup` performs a left outer join with another collection in the same database.

Suppose you have a `customers` collection:

```javascript
db.customers.insertMany([
  {
    _id: 1,
    name: "Alice"
  },
  {
    _id: 2,
    name: "Bob"
  }
]);
```

And an `orders` collection:

```javascript
db.orders.insertMany([
  {
    customerId: 1,
    amount: 1200
  },
  {
    customerId: 2,
    amount: 800
  }
]);
```

Join the collections:

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerDetails"
    }
  }
]);
```

MongoDB adds a `customerDetails` array containing matching customer documents.

`$lookup` is useful when related data is stored in separate collections.

# 🗁 Understanding $count

`$count` counts the documents passing through a pipeline stage.

Example:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $count: "completedOrders"
  }
]);
```

Example result:

```javascript
[
  {
    completedOrders: 3
  }
]
```

If no documents reach `$count`, the pipeline returns an empty result rather than a document containing zero.

# 🗁 Aggregation Expressions

Aggregation expressions perform calculations and transformations inside pipeline stages.

Expressions commonly reference document fields using the `$fieldName` syntax.

Example:

```javascript
{
  $multiply: [
    "$price",
    "$quantity"
  ]
}
```

This multiplies the `price` and `quantity` fields.

Common expression operators include:

| Operator | Purpose |
| --- | --- |
| `$add` | Addition |
| `$subtract` | Subtraction |
| `$multiply` | Multiplication |
| `$divide` | Division |
| `$mod` | Modulo |
| `$concat` | String concatenation |
| `$toUpper` | Converts text to uppercase |
| `$toLower` | Converts text to lowercase |
| `$ifNull` | Provides a fallback for null or missing values |
| `$cond` | Conditional expression |
| `$switch` | Multiple conditional branches |
| `$size` | Returns array length |
| `$arrayElemAt` | Retrieves an array element |

Example:

```javascript
db.orders.aggregate([
  {
    $project: {
      customer: 1,
      amount: 1,
      discountedAmount: {
        $multiply: [
          "$amount",
          0.90
        ]
      }
    }
  }
]);
```

This calculates a discounted amount using a 10% discount.

# 🗁 Aggregation Pipeline Execution

An aggregation pipeline processes documents through sequential stages.

Consider:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      },
      orderCount: {
        $sum: 1
      }
    }
  },
  {
    $sort: {
      totalSpent: -1
    }
  },
  {
    $limit: 10
  }
]);
```

Conceptually:

```text
Orders Collection
       |
       v
     $match
  Filter completed orders
       |
       v
     $group
  Calculate customer totals
       |
       v
     $sort
  Highest spending first
       |
       v
     $limit
  Keep top 10 customers
       |
       v
   Final Results
```

The output of each stage becomes the input of the next stage.

This makes aggregation pipelines modular and composable.

# 🗁 Running Aggregation in mongosh

The `aggregate()` method returns a cursor.

Example:

```javascript
const results = db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  }
]);

results.forEach(document => {
  printjson(document);
});
```

You can convert a small result set into an array:

```javascript
const results = db.orders.aggregate([
  {
    $group: {
      _id: "$category",
      totalSales: {
        $sum: "$amount"
      }
    }
  }
]).toArray();

printjson(results);
```

Be careful with `toArray()` when a pipeline may return a large result set because it materializes the results in client memory.

# 🗁 Aggregation Options

The `aggregate()` method accepts an optional options object.

Example:

```javascript
db.orders.aggregate(
  [
    {
      $match: {
        status: "completed"
      }
    }
  ],
  {
    allowDiskUse: true
  }
);
```

Common options include:

| Option | Purpose |
| --- | --- |
| `allowDiskUse` | Allows eligible stages to spill temporary data to disk |
| `maxTimeMS` | Sets a maximum execution time |
| `collation` | Defines language-specific string comparison rules |
| `hint` | Specifies an index for supported initial collection access |
| `comment` | Adds a comment to the operation |

Example with multiple options:

```javascript
db.orders.aggregate(
  [
    {
      $match: {
        status: "completed"
      }
    },
    {
      $sort: {
        amount: -1
      }
    }
  ],
  {
    allowDiskUse: true,
    maxTimeMS: 5000,
    comment: "Completed order analysis"
  }
);
```

Not every stage or execution strategy uses every option in the same way.

# 🗁 Aggregation Limitations

MongoDB aggregation has operational limits that are important when designing large pipelines.

**Memory Usage**

Some blocking stages, such as `$group` and `$sort`, require substantial memory.

Eligible stages may spill temporary data to disk when disk use is permitted.

**BSON Document Size**

Each resulting BSON document must respect MongoDB's maximum BSON document size of 16 MiB.

This applies to documents returned by the pipeline and documents written by output stages.

**Pipeline Stage Limit**

MongoDB imposes a maximum of 1000 stages in an aggregation pipeline.

**Execution Time**

Long-running aggregation operations can consume significant database resources.

Use `maxTimeMS` when an execution-time limit is appropriate.

**Disk Usage**

Allowing disk use can prevent some memory-limit failures, but it introduces additional disk I/O and resource consumption.

# 🗁 Aggregation Best Practices

* Filter documents early with `$match` whenever possible.
* Use indexes to support the initial collection access.
* Use `$project` when reshaping or reducing fields is useful.
* Avoid unnecessarily large intermediate documents.
* Place `$limit` early when it preserves the intended query semantics.
* Avoid unnecessary `$unwind` operations on large arrays.
* Design `$lookup` operations carefully and index the foreign join field where appropriate.
* Inspect expensive pipelines with `explain()`.
* Use representative datasets when evaluating performance.
* Avoid returning unnecessarily large result sets.
* Consider whether the data model can reduce expensive aggregation work.

The aggregation optimizer may automatically reorder or combine certain stages. Therefore, optimization should focus on actual execution behavior rather than assuming that every stage must remain in its written order.

# 🗁 Practical Exercises

Create a sample `sales` collection:

```javascript
db.sales.insertMany([
  {
    customer: "Alice",
    category: "Electronics",
    product: "Laptop",
    amount: 1200,
    quantity: 1,
    status: "completed"
  },
  {
    customer: "Bob",
    category: "Electronics",
    product: "Phone",
    amount: 800,
    quantity: 1,
    status: "completed"
  },
  {
    customer: "Alice",
    category: "Accessories",
    product: "Keyboard",
    amount: 100,
    quantity: 2,
    status: "pending"
  },
  {
    customer: "Charlie",
    category: "Electronics",
    product: "Monitor",
    amount: 400,
    quantity: 2,
    status: "completed"
  },
  {
    customer: "Bob",
    category: "Accessories",
    product: "Mouse",
    amount: 50,
    quantity: 3,
    status: "completed"
  }
]);
```

**Exercise: Filtering**

* Find only completed sales using `$match`.
* Find sales with an amount greater than or equal to 500.
* Combine status and amount conditions.

**Exercise: Projection**

* Return only customer, product, and amount.
* Exclude `_id`.
* Calculate a 10% discount using `$multiply`.

**Exercise: Grouping**

* Calculate total revenue.
* Calculate total sales per customer.
* Calculate average sale amount per category.
* Count completed orders.

**Exercise: Sorting and Pagination**

* Sort sales by amount in descending order.
* Return the top three sales.
* Implement pagination using `$skip` and `$limit`.

**Exercise: Array Processing**

Create documents containing a `products` array.

* Use `$unwind` to separate array elements.
* Group the results by product.
* Count how often each product appears.

**Exercise: Joining Collections**

Create a `customers` collection.

* Connect sales to customers using `$lookup`.
* Return customer information with each sale.
* Experiment with unmatched customer references.

**Exercise: Combined Pipeline**

Build a pipeline that:

* Filters completed sales.
* Groups sales by customer.
* Calculates total spending and order count.
* Sorts customers by total spending.
* Returns the top three customers.

# 🗁 Knowledge Check

* What is MongoDB aggregation?
* What is an aggregation pipeline?
* How does data flow between pipeline stages?
* What is the purpose of `$match`?
* How is `$project` different from query projection?
* What does `$group` do?
* What is the role of `_id` inside `$group`?
* What are aggregation accumulators?
* What is the difference between `$sum` and `$avg`?
* What does `$unwind` do?
* How does `$lookup` work?
* What is the purpose of `$count`?
* What are aggregation expressions?
* What does `$meta` have to do with aggregation?
* What does `allowDiskUse` control?
* What is the maximum BSON document size?
* Why should filtering generally happen early?
* How do indexes affect aggregation performance?
* When should you use `find()` instead of `aggregate()`?

# 🗁 Key Takeaways

* Aggregation processes and transforms documents inside MongoDB.
* Aggregation pipelines consist of sequential processing stages.
* Each stage receives the output of the previous stage.
* `$match` filters documents.
* `$project` selects and transforms fields.
* `$group` performs grouping and calculations.
* Accumulators calculate totals, averages, minimums, and maximums.
* `$sort`, `$skip`, and `$limit` support ordering and pagination.
* `$unwind` processes individual array elements.
* `$lookup` joins related collections.
* Aggregation expressions support calculations and conditional transformations.
* `aggregate()` returns a cursor.
* Pipeline design and index selection influence performance.
* `explain()` helps investigate aggregation execution plans.

# 🗁 Further Reading

* Aggregation: <https://www.mongodb.com/docs/manual/aggregation/>
* Aggregation Pipeline: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline/>
* Aggregation Stages: <https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/>
* Aggregation Expressions: <https://www.mongodb.com/docs/manual/meta/aggregation-quick-reference/>
* Aggregation Accumulators: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/#accumulators>
* Aggregation Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
* Aggregate Method: <https://www.mongodb.com/docs/manual/reference/method/db.collection.aggregate/>
