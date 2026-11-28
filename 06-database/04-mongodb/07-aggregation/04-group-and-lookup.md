# MongoDB $group and $lookup

`$group` and `$lookup` are important aggregation pipeline stages used to analyze and combine MongoDB documents.

* `$group` groups documents by a specified key and calculates aggregated values.
* `$lookup` performs a left outer join with another collection.

Together, they support reporting, analytics, relationship queries, and data aggregation across collections.

# 🗁 Understanding $group

The `$group` stage groups documents that share the same grouping key.

It produces one output document for each distinct group.

Syntax:

```javascript
{
  $group: {
    _id: <grouping-expression>,
    fieldName: {
      <accumulator>: <expression>
    }
  }
}
```

Important properties:

* `_id` defines the grouping key.
* Accumulators calculate values from documents in each group.
* Every output document represents one group.
* `$group` does not guarantee output ordering.

Consider the following collection:

```javascript
db.sales.insertMany([
  {
    product: "Laptop",
    category: "Electronics",
    quantity: 2,
    price: 1200,
    region: "Dhaka"
  },
  {
    product: "Mouse",
    category: "Accessories",
    quantity: 5,
    price: 50,
    region: "Dhaka"
  },
  {
    product: "Keyboard",
    category: "Accessories",
    quantity: 3,
    price: 100,
    region: "Gazipur"
  },
  {
    product: "Monitor",
    category: "Electronics",
    quantity: 2,
    price: 400,
    region: "Dhaka"
  },
  {
    product: "Laptop",
    category: "Electronics",
    quantity: 1,
    price: 1200,
    region: "Gazipur"
  }
]);
```

# 🗁 Grouping All Documents

Use `_id: null` to place all input documents into one group.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: null,
      totalSales: {
        $sum: 1
      }
    }
  }
]);
```

The result contains one document:

```javascript
{
  _id: null,
  totalSales: 5
}
```

Here, `$sum: 1` counts the number of input documents.

# 🗁 Grouping by a Single Field

Group sales by category:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalOrders: {
        $sum: 1
      }
    }
  }
]);
```

Possible result:

```javascript
[
  {
    _id: "Electronics",
    totalOrders: 3
  },
  {
    _id: "Accessories",
    totalOrders: 2
  }
]
```

The `_id` field contains the distinct category value.

# 🗁 Grouping by Multiple Fields

You can group documents using multiple fields by constructing an embedded document as the grouping key.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: {
        category: "$category",
        region: "$region"
      },
      totalOrders: {
        $sum: 1
      }
    }
  }
]);
```

Possible result:

```javascript
[
  {
    _id: {
      category: "Electronics",
      region: "Dhaka"
    },
    totalOrders: 2
  },
  {
    _id: {
      category: "Accessories",
      region: "Dhaka"
    },
    totalOrders: 1
  },
  {
    _id: {
      category: "Accessories",
      region: "Gazipur"
    },
    totalOrders: 1
  },
  {
    _id: {
      category: "Electronics",
      region: "Gazipur"
    },
    totalOrders: 1
  }
]
```

The combination of category and region identifies each group.

# 🗁 Understanding Accumulators

Accumulators calculate values from documents belonging to a group.

Common accumulators include:

| Accumulator | Purpose |
| --- | --- |
| `$sum` | Calculates a sum |
| `$avg` | Calculates an average |
| `$min` | Finds the minimum value |
| `$max` | Finds the maximum value |
| `$first` | Returns the first value in the group input order |
| `$last` | Returns the last value in the group input order |
| `$push` | Collects values into an array |
| `$addToSet` | Collects unique values into an array |
| `$count` | Counts documents in a group |

# 🗁 Using $sum

Calculate total quantity sold:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalQuantity: {
        $sum: "$quantity"
      }
    }
  }
]);
```

You can also calculate total revenue:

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
  }
]);
```

`$sum` can accumulate calculated expressions, not just existing fields.

# 🗁 Using $avg

Calculate average product price by category:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      averagePrice: {
        $avg: "$price"
      }
    }
  }
]);
```

Calculate average quantity per sale:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$region",
      averageQuantity: {
        $avg: "$quantity"
      }
    }
  }
]);
```

`$avg` ignores non-numeric values and missing fields.

If a group contains no numeric values, its average is `null`.

# 🗁 Using $min and $max

Find the lowest and highest product prices in each category:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      minimumPrice: {
        $min: "$price"
      },
      maximumPrice: {
        $max: "$price"
      }
    }
  }
]);
```

These accumulators are useful for identifying price ranges, salary ranges, and other minimum or maximum values.

# 🗁 Using $first and $last

`$first` and `$last` return values from the first and last documents in the group input order.

For predictable results, sort documents before grouping.

Example:

```javascript
db.sales.aggregate([
  {
    $sort: {
      price: 1
    }
  },
  {
    $group: {
      _id: "$category",
      cheapestProduct: {
        $first: "$product"
      },
      mostExpensiveProduct: {
        $last: "$product"
      }
    }
  }
]);
```

The sorting stage establishes the order used by the accumulators.

Without a defined order, first and last values are not deterministic.

# 🗁 Using $push

`$push` collects values from all documents in a group into an array.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      products: {
        $push: "$product"
      }
    }
  }
]);
```

Possible result:

```javascript
[
  {
    _id: "Electronics",
    products: [
      "Laptop",
      "Monitor",
      "Laptop"
    ]
  },
  {
    _id: "Accessories",
    products: [
      "Mouse",
      "Keyboard"
    ]
  }
]
```

Duplicate values are preserved.

To collect complete product information:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      products: {
        $push: {
          name: "$product",
          price: "$price",
          quantity: "$quantity"
        }
      }
    }
  }
]);
```

# 🗁 Using $addToSet

`$addToSet` collects unique values into an array.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      products: {
        $addToSet: "$product"
      }
    }
  }
]);
```

Unlike `$push`, repeated product names appear only once.

The order of values in the resulting array is not guaranteed.

For embedded documents, uniqueness is based on document equality, including field order.

# 🗁 Using $count Accumulator

The `$count` accumulator counts documents in each group.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalOrders: {
        $count: {}
      }
    }
  }
]);
```

This is equivalent to counting each document with `$sum: 1`:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalOrders: {
        $sum: 1
      }
    }
  }
]);
```

The `$count` accumulator is available in modern MongoDB versions.

# 🗁 Combining Multiple Accumulators

A single `$group` stage can calculate multiple aggregate values.

Example:

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$category",
      totalOrders: {
        $sum: 1
      },
      totalQuantity: {
        $sum: "$quantity"
      },
      totalRevenue: {
        $sum: {
          $multiply: [
            "$quantity",
            "$price"
          ]
        }
      },
      averagePrice: {
        $avg: "$price"
      },
      minimumPrice: {
        $min: "$price"
      },
      maximumPrice: {
        $max: "$price"
      }
    }
  }
]);
```

This produces a category-level summary.

# 🗁 Combining $match, $group, and $sort

Aggregation stages can be combined to build reporting queries.

Example:

```javascript
db.sales.aggregate([
  {
    $match: {
      region: "Dhaka"
    }
  },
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
      totalRevenue: -1
    }
  }
]);
```

Pipeline execution:

* `$match` selects sales from Dhaka.
* `$group` calculates revenue for each category.
* `$sort` orders categories by revenue, highest first.

# 🗁 Grouping by Date

You can group documents by date components using aggregation expressions.

Consider:

```javascript
db.orders.insertMany([
  {
    orderNumber: "ORD-001",
    amount: 100,
    createdAt: ISODate("2026-01-05T10:00:00Z")
  },
  {
    orderNumber: "ORD-002",
    amount: 200,
    createdAt: ISODate("2026-01-05T15:00:00Z")
  },
  {
    orderNumber: "ORD-003",
    amount: 150,
    createdAt: ISODate("2026-02-10T12:00:00Z")
  }
]);
```

Group orders by year and month:

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: {
        year: {
          $year: "$createdAt"
        },
        month: {
          $month: "$createdAt"
        }
      },
      totalOrders: {
        $sum: 1
      },
      totalAmount: {
        $sum: "$amount"
      }
    }
  },
  {
    $sort: {
      "_id.year": 1,
      "_id.month": 1
    }
  }
]);
```

For applications operating across time zones, use `$dateTrunc` or appropriate date expressions with an explicit timezone.

# 🗁 Understanding $lookup

The `$lookup` stage performs a left outer join between the input collection and another collection.

It matches documents using specified fields and adds matching documents as an array.

Syntax:

```javascript
{
  $lookup: {
    from: "collectionName",
    localField: "localField",
    foreignField: "foreignField",
    as: "outputArray"
  }
}
```

Properties:

* `from` identifies the collection to join.
* `localField` identifies the field in the input document.
* `foreignField` identifies the field in the foreign collection.
* `as` specifies the output array field.

Unlike a traditional SQL join that produces one row per matching pair, `$lookup` initially preserves each input document and places matching documents inside an array.

# 🗁 Basic $lookup Example

Consider two collections.

**users**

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
    _id: 3,
    name: "Charlie"
  }
]);
```

**orders**

```javascript
db.orders.insertMany([
  {
    _id: 101,
    userId: 1,
    product: "Laptop",
    amount: 1200
  },
  {
    _id: 102,
    userId: 1,
    product: "Mouse",
    amount: 50
  },
  {
    _id: 103,
    userId: 2,
    product: "Keyboard",
    amount: 100
  }
]);
```

Join users with their orders:

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "userId",
      as: "orders"
    }
  }
]);
```

Possible result:

```javascript
[
  {
    _id: 1,
    name: "Alice",
    orders: [
      {
        _id: 101,
        userId: 1,
        product: "Laptop",
        amount: 1200
      },
      {
        _id: 102,
        userId: 1,
        product: "Mouse",
        amount: 50
      }
    ]
  },
  {
    _id: 2,
    name: "Bob",
    orders: [
      {
        _id: 103,
        userId: 2,
        product: "Keyboard",
        amount: 100
      }
    ]
  },
  {
    _id: 3,
    name: "Charlie",
    orders: []
  }
]
```

Notice that Charlie is still included even though no matching orders exist.

This behavior is why `$lookup` is described as a left outer join.

# 🗁 Understanding $lookup Output

The `as` field always contains an array of matching documents.

Its behavior includes:

* One matching document produces an array with one element.
* Multiple matching documents produce an array with multiple elements.
* No matching documents produce an empty array.
* The original input document remains in the result.

This array-based output is an important difference between `$lookup` and ordinary SQL joins.

# 🗁 Joining with Multiple Conditions

The pipeline form of `$lookup` allows more advanced join conditions.

Syntax:

```javascript
{
  $lookup: {
    from: "collectionName",
    let: {
      variableName: "$localField"
    },
    pipeline: [
      {
        $match: {
          $expr: {
            $eq: [
              "$foreignField",
              "$$variableName"
            ]
          }
        }
      }
    ],
    as: "result"
  }
}
```

Important details:

* `let` defines variables from the input document.
* Variables are referenced with `$$`.
* `$expr` allows aggregation expressions inside `$match`.
* The foreign pipeline runs against matching foreign documents.

Example:

Find orders belonging to each user where the order amount is at least 100.

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      let: {
        currentUserId: "$_id"
      },
      pipeline: [
        {
          $match: {
            $expr: {
              $and: [
                {
                  $eq: [
                    "$userId",
                    "$$currentUserId"
                  ]
                },
                {
                  $gte: [
                    "$amount",
                    100
                  ]
                }
              ]
            }
          }
        }
      ],
      as: "largeOrders"
    }
  }
]);
```

Each user receives only matching orders with an amount of at least 100.

# 🗁 Using $lookup with Sorting and Limiting

You can sort and limit matching foreign documents inside the lookup pipeline.

Example:

Find each user's most expensive order:

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      let: {
        currentUserId: "$_id"
      },
      pipeline: [
        {
          $match: {
            $expr: {
              $eq: [
                "$userId",
                "$$currentUserId"
              ]
            }
          }
        },
        {
          $sort: {
            amount: -1
          }
        },
        {
          $limit: 1
        }
      ],
      as: "mostExpensiveOrder"
    }
  }
]);
```

The lookup result contains at most one order per user.

A sort with a unique tie-breaker can provide deterministic results when values are equal.

# 🗁 Joining with Projection

You can use `$project` inside the lookup pipeline to return only required foreign fields.

Example:

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      let: {
        currentUserId: "$_id"
      },
      pipeline: [
        {
          $match: {
            $expr: {
              $eq: [
                "$userId",
                "$$currentUserId"
              ]
            }
          }
        },
        {
          $project: {
            _id: 0,
            product: 1,
            amount: 1
          }
        }
      ],
      as: "orders"
    }
  }
]);
```

This reduces unnecessary fields in the joined output.

# 🗁 Using $unwind with $lookup

Because `$lookup` returns an array, you may need `$unwind` to process each matching document separately.

Example:

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "userId",
      as: "orders"
    }
  },
  {
    $unwind: "$orders"
  }
]);
```

Before `$unwind`, one user document may contain multiple orders in an array.

After `$unwind`, each matching order becomes a separate output document.

For example, Alice appears twice because she has two orders.

By default, users with empty arrays are removed.

To preserve users without matching orders:

```javascript
db.users.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "userId",
      as: "orders"
    }
  },
  {
    $unwind: {
      path: "$orders",
      preserveNullAndEmptyArrays: true
    }
  }
]);
```

This preserves users whose lookup array is empty.

# 🗁 Combining $group and $lookup

A common use case is calculating summaries and joining related information.

Example:

Calculate the total spending of each user.

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$userId",
      totalSpent: {
        $sum: "$amount"
      },
      totalOrders: {
        $sum: 1
      }
    }
  },
  {
    $lookup: {
      from: "users",
      localField: "_id",
      foreignField: "_id",
      as: "user"
    }
  },
  {
    $unwind: "$user"
  },
  {
    $project: {
      _id: 0,
      userId: "$_id",
      name: "$user.name",
      totalSpent: 1,
      totalOrders: 1
    }
  }
]);
```

The pipeline:

* Groups orders by user ID.
* Calculates total spending and order count.
* Joins user information.
* Converts the joined user array into an object.
* Returns a simplified report.

# 🗁 Understanding $lookup with Unmatched Documents

A `$lookup` stage retains input documents even when no foreign document matches.

However, a subsequent `$unwind` can change that behavior.

Compare:

**Without preserveNullAndEmptyArrays**

```javascript
{
  $unwind: "$orders"
}
```

Documents with empty `orders` arrays are removed.

**With preserveNullAndEmptyArrays**

```javascript
{
  $unwind: {
    path: "$orders",
    preserveNullAndEmptyArrays: true
  }
}
```

Documents without matching orders remain in the output.

This distinction matters when implementing reports that must include entities with no related records.

# 🗁 $lookup and Data Modeling

MongoDB supports both embedded documents and references between collections.

For example, an order can store user information directly:

```javascript
{
  orderNumber: "ORD-001",
  customer: {
    userId: 1,
    name: "Alice"
  },
  amount: 1200
}
```

Alternatively, it can store a reference:

```javascript
{
  orderNumber: "ORD-001",
  userId: 1,
  amount: 1200
}
```

The referenced version can retrieve user details through `$lookup`.

Choose between embedding and referencing based on:

* Data access patterns.
* Relationship cardinality.
* Document growth.
* Data duplication.
* Update frequency.
* Consistency requirements.

`$lookup` is useful, but frequent joins across large collections may indicate that the data model needs reconsideration.

# 🗁 Indexing and $lookup Performance

Indexes are important for efficient joins.

Consider:

```javascript
db.orders.createIndex({
  userId: 1
});
```

This index can support matching foreign documents by `userId` in a basic equality lookup.

For a lookup pipeline that also filters by amount, a compound index may be useful:

```javascript
db.orders.createIndex({
  userId: 1,
  amount: 1
});
```

The best index depends on the actual query shape and execution plan.

Important considerations:

* Index the foreign join field when appropriate.
* Filter documents early when it reduces unnecessary work.
* Project only the foreign fields required.
* Avoid producing unnecessarily large lookup arrays.
* Consider the cost of unwinding large arrays.
* Use `explain()` to inspect execution behavior.
* Understand the limitations of index use with `$expr` and correlated lookup pipelines.

# 🗁 Common Mistakes

**Using `$first` Without Sorting**

`$first` does not mean the earliest document unless the input order has been defined.

Use `$sort` before grouping when a specific order matters.

**Expecting `$lookup` to Return a Single Object**

The `as` field is an array, even when only one document matches.

Use `$unwind` when you need separate documents or a single joined object.

**Forgetting Empty Lookup Results**

A lookup can return an empty array. Decide whether those input documents should remain in later stages.

**Grouping Too Much Data**

`$group` is a blocking stage and may require substantial memory.

Filter unnecessary documents before grouping when possible.

**Ignoring Join Indexes**

A lookup without a suitable foreign index may perform expensive work.

Inspect the execution plan and index usage.

**Using the Wrong Join Field Types**

MongoDB equality matching is type-sensitive. For example, an ObjectId and a string containing the same hexadecimal characters are different BSON values.

Ensure join fields use compatible types.

# 🗁 Practical Exercises

Use the `sales`, `users`, and `orders` collections created in this document.

**Exercise: Basic Grouping**

* Count all sales documents.
* Group sales by category.
* Group sales by region.
* Group sales by category and region.

**Exercise: Accumulators**

* Calculate total quantity per category.
* Calculate average product price.
* Find the minimum and maximum product price.
* Collect product names using `$push`.
* Collect unique product names using `$addToSet`.
* Count orders per user.

**Exercise: Revenue Reports**

* Calculate total revenue per category.
* Calculate total revenue per region.
* Find the category with the highest revenue.
* Calculate average order value.
* Group monthly revenue by year and month.

**Exercise: Basic Lookup**

* Join users with orders.
* Return users with no orders.
* Join products with their reviews using a product identifier.
* Return only selected fields from joined documents.

**Exercise: Advanced Lookup**

* Find orders above a specified amount for each user.
* Sort each user's orders by amount.
* Return only the most expensive order per user.
* Use `$unwind` to produce one document per order.
* Preserve users with no matching orders.

**Exercise: Combined Aggregation**

Build a pipeline that:

* Groups orders by user.
* Calculates total spending.
* Counts orders.
* Joins user details.
* Returns the user's name, total spending, and order count.
* Sorts users by total spending in descending order.

# 🗁 Knowledge Check

* What is the purpose of `$group`?
* What does `_id` represent inside `$group`?
* How do you group all documents together?
* What is an accumulator?
* What is the difference between `$sum: 1` and `$sum: "$amount"`?
* What is the difference between `$push` and `$addToSet`?
* Why is sorting important when using `$first` and `$last`?
* How can you group documents by multiple fields?
* How do you group documents by year and month?
* What is the purpose of `$lookup`?
* Why is `$lookup` considered a left outer join?
* What does the `as` field contain?
* What happens when no foreign document matches?
* What is the difference between `localField` and `foreignField`?
* What are `let` and `$$variable` used for?
* Why is `$expr` used in a lookup pipeline?
* Why would you use `$unwind` after `$lookup`?
* How can you preserve unmatched documents after `$unwind`?
* Why are indexes important for `$lookup`?
* How can `$group` and `$lookup` be combined for reporting?

# 🗁 Key Takeaways

* `$group` combines documents using a grouping key.
* `_id` defines the grouping key.
* Accumulators calculate values within groups.
* `$sum`, `$avg`, `$min`, `$max`, `$first`, `$last`, `$push`, and `$addToSet` are commonly used accumulators.
* `$group` does not guarantee output ordering.
* `$lookup` performs a left outer join with another collection.
* Lookup results are stored in an array.
* Pipeline-based lookup supports correlated conditions and more advanced filtering.
* `$unwind` converts array elements into separate documents.
* `preserveNullAndEmptyArrays` retains documents without lookup matches.
* Indexes on foreign join fields can improve lookup performance.
* Combining `$group`, `$lookup`, `$unwind`, and `$project` enables powerful reporting pipelines.

# 🗁 Further Reading

* `$group`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/>
* `$lookup`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/>
* `$sum`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/sum/>
* `$avg`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/avg/>
* `$first`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/first/>
* `$last`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/last/>
* `$push`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/push/>
* `$addToSet`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/addToSet/>
* `$unwind`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/unwind/>
* Aggregation Pipeline Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
