# MongoDB Aggregation Pipeline

An **aggregation pipeline** is a sequence of processing stages that transforms documents into a desired result.

Each stage performs a specific operation, such as filtering, grouping, sorting, calculating, or reshaping documents.

MongoDB passes the output of one stage to the next stage until the pipeline finishes.

Aggregation pipelines are useful for:

* Generating reports.
* Calculating business metrics.
* Summarizing large datasets.
* Transforming documents.
* Joining collections.
* Processing arrays.
* Building analytical queries.
* Preparing data for application APIs.

# 🗁 Aggregation Pipeline Structure

The general syntax is:

```javascript
db.collection.aggregate([
  {
    $stageName: {
      // Stage configuration
    }
  },
  {
    $anotherStage: {
      // Stage configuration
    }
  }
]);
```

A pipeline contains an array of stages.

Each stage is represented by a document containing an aggregation stage operator.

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
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  },
  {
    $sort: {
      totalSpent: -1
    }
  }
]);
```

This pipeline:

* Filters completed orders.
* Groups orders by customer.
* Calculates each customer's total spending.
* Sorts customers by total spending in descending order.

# 🗁 How Pipeline Processing Works

Consider this pipeline:

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $project: {
      customer: 1,
      amount: 1
    }
  },
  {
    $sort: {
      amount: -1
    }
  },
  {
    $limit: 5
  }
]);
```

Conceptually, the processing flow is:

```text
       Orders Collection
               |
               v
            $match
      Filter completed orders
               |
               v
           $project
       Select required fields
               |
               v
            $sort
        Highest amount first
               |
               v
            $limit
          Keep 5 results
               |
               v
          Final Output
```

Each stage receives the documents produced by the previous stage.

The pipeline does not need to return the original documents. Stages can change their structure, create new fields, group multiple documents into one, or expand arrays into multiple documents.

# 🗁 Understanding Pipeline Input and Output

A pipeline starts with documents from a collection unless it uses a source stage such as `$documents`.

Consider the following collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "Electronics",
    price: 1200,
    stock: 10
  },
  {
    name: "Keyboard",
    category: "Accessories",
    price: 100,
    stock: 50
  },
  {
    name: "Monitor",
    category: "Electronics",
    price: 400,
    stock: 15
  }
]);
```

First stage:

```javascript
{
  $match: {
    category: "Electronics"
  }
}
```

Output:

```javascript
[
  {
    name: "Laptop",
    category: "Electronics",
    price: 1200,
    stock: 10
  },
  {
    name: "Monitor",
    category: "Electronics",
    price: 400,
    stock: 15
  }
]
```

Second stage:

```javascript
{
  $project: {
    name: 1,
    price: 1,
    _id: 0
  }
}
```

Output:

```javascript
[
  {
    name: "Laptop",
    price: 1200
  },
  {
    name: "Monitor",
    price: 400
  }
]
```

The second stage receives the output of the first stage, not the original collection documents.

# 🗁 Stage Ordering

The order of stages can change the result of a pipeline.

Consider:

```javascript
db.products.aggregate([
  {
    $limit: 5
  },
  {
    $match: {
      category: "Electronics"
    }
  }
]);
```

This selects the first five documents and then filters those documents.

It does not find the first five electronic products.

To retrieve five electronic products, use:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics"
    }
  },
  {
    $limit: 5
  }
]);
```

The order matters because each stage operates on the current pipeline result.

Some stages can be reordered by MongoDB's aggregation optimizer when doing so preserves the query's semantics.

# 🗁 Filtering with $match

`$match` selects documents that satisfy specified query conditions.

Example:

```javascript
db.products.aggregate([
  {
    $match: {
      price: {
        $gte: 100
      }
    }
  }
]);
```

You can combine conditions:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics",
      price: {
        $gte: 300
      },
      stock: {
        $gt: 0
      }
    }
  }
]);
```

Logical operators are also supported:

```javascript
db.products.aggregate([
  {
    $match: {
      $or: [
        {
          category: "Electronics"
        },
        {
          price: {
            $gte: 1000
          }
        }
      ]
    }
  }
]);
```

`$match` uses MongoDB query-filter syntax.

Placing selective filters early can reduce the number of documents processed by subsequent stages.

# 🗁 Transforming Documents with $project

`$project` controls the structure of documents passed to the next stage.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      _id: 0,
      name: 1,
      price: 1
    }
  }
]);
```

You can calculate new fields:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      stock: 1,
      inventoryValue: {
        $multiply: [
          "$price",
          "$stock"
        ]
      }
    }
  }
]);
```

You can also rename fields:

```javascript
db.products.aggregate([
  {
    $project: {
      _id: 0,
      productName: "$name",
      productPrice: "$price"
    }
  }
]);
```

The resulting documents contain the new field names.

# 🗁 Adding Fields with $set

`$set` adds new fields or updates existing fields without removing unspecified fields.

Example:

```javascript
db.products.aggregate([
  {
    $set: {
      inventoryValue: {
        $multiply: [
          "$price",
          "$stock"
        ]
      }
    }
  }
]);
```

The original fields remain available, and `inventoryValue` is added.

You can also update an existing field:

```javascript
db.products.aggregate([
  {
    $set: {
      price: {
        $multiply: [
          "$price",
          1.10
        ]
      }
    }
  }
]);
```

This transforms the pipeline output. It does not modify the original collection unless you use an output stage such as `$merge` or `$out`.

`$addFields` is an alias for `$set`.

# 🗁 Removing Fields with $unset

`$unset` removes specified fields from pipeline documents.

Example:

```javascript
db.products.aggregate([
  {
    $unset: [
      "stock",
      "category"
    ]
  }
]);
```

You can also remove a single field:

```javascript
db.products.aggregate([
  {
    $unset: "stock"
  }
]);
```

This is useful when preparing documents for reports or API responses.

`$unset` changes pipeline output, not the stored collection documents.

# 🗁 Grouping with $group

`$group` combines documents based on a grouping expression.

Example:

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      productCount: {
        $sum: 1
      },
      averagePrice: {
        $avg: "$price"
      }
    }
  }
]);
```

This groups products by category and calculates:

* Number of products.
* Average product price.

To group all documents together:

```javascript
db.products.aggregate([
  {
    $group: {
      _id: null,
      totalProducts: {
        $sum: 1
      },
      totalStock: {
        $sum: "$stock"
      }
    }
  }
]);
```

The `_id` field identifies the group. It is not necessarily the original document's `_id`.

# 🗁 Sorting with $sort

`$sort` orders documents by one or more fields.

Ascending:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: 1
    }
  }
]);
```

Descending:

```javascript
db.products.aggregate([
  {
    $sort: {
      price: -1
    }
  }
]);
```

Multiple fields:

```javascript
db.products.aggregate([
  {
    $sort: {
      category: 1,
      price: -1
    }
  }
]);
```

For deterministic ordering when sort values can be equal, include a unique tie-breaker:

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

# 🗁 Limiting and Skipping Results

`$limit` restricts the number of documents passing through the pipeline.

```javascript
db.products.aggregate([
  {
    $limit: 5
  }
]);
```

`$skip` skips a specified number of documents.

```javascript
db.products.aggregate([
  {
    $skip: 10
  }
]);
```

Pagination example:

```javascript
const page = 2;
const pageSize = 10;

db.products.aggregate([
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

The sort stage provides a deterministic order before pagination.

For large offsets, range-based pagination is often more efficient than large `$skip` values.

# 🗁 Processing Arrays with $unwind

`$unwind` deconstructs an array field and creates a separate document for each element.

Example document:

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

Output:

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

You can preserve documents with empty, null, or missing arrays:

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

You can also capture the array position:

```javascript
db.orders.aggregate([
  {
    $unwind: {
      path: "$products",
      includeArrayIndex: "productPosition"
    }
  }
]);
```

This adds a `productPosition` field to each resulting document.

# 🗁 Joining Collections with $lookup

`$lookup` performs a left outer join with another collection in the same database.

Example:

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

MongoDB adds an array named `customerDetails` containing matching customer documents.

You can process the joined array using `$unwind`:

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerDetails"
    }
  },
  {
    $unwind: "$customerDetails"
  },
  {
    $project: {
      customerName: "$customerDetails.name",
      amount: 1
    }
  }
]);
```

Because `$unwind` does not preserve empty arrays by default, orders without a matching customer are excluded from the resulting pipeline.

# 🗁 Conditional Processing

Aggregation expressions support conditional logic.

Use `$cond` for a simple condition:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      priceCategory: {
        $cond: {
          if: {
            $gte: [
              "$price",
              500
            ]
          },
          then: "Expensive",
          else: "Affordable"
        }
      }
    }
  }
]);
```

Use `$switch` for multiple conditions:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      priceCategory: {
        $switch: {
          branches: [
            {
              case: {
                $lt: [
                  "$price",
                  100
                ]
              },
              then: "Budget"
            },
            {
              case: {
                $lt: [
                  "$price",
                  500
                ]
              },
              then: "Standard"
            }
          ],
          default: "Premium"
        }
      }
    }
  }
]);
```

Conditional expressions are useful for classification, reporting, and data transformation.

# 🗁 Multiple Pipelines with $facet

`$facet` runs multiple independent sub-pipelines on the same input documents.

Example:

```javascript
db.products.aggregate([
  {
    $facet: {
      priceStatistics: [
        {
          $group: {
            _id: null,
            averagePrice: {
              $avg: "$price"
            },
            maximumPrice: {
              $max: "$price"
            }
          }
        }
      ],
      categoryStatistics: [
        {
          $group: {
            _id: "$category",
            count: {
              $sum: 1
            }
          }
        }
      ],
      expensiveProducts: [
        {
          $match: {
            price: {
              $gte: 500
            }
          }
        },
        {
          $sort: {
            price: -1
          }
        },
        {
          $limit: 5
        }
      ]
    }
  }
]);
```

The result contains separate arrays for each sub-pipeline:

```javascript
[
  {
    priceStatistics: [],
    categoryStatistics: [],
    expensiveProducts: []
  }
]
```

Each sub-pipeline processes the documents supplied to `$facet` independently.

This is useful for generating dashboard data, category summaries, and pagination metadata in one aggregation operation.

`$facet` has memory and document-size constraints. It should not be assumed to be faster than separate queries in every situation.

# 🗁 Writing Results with $merge

`$merge` writes pipeline results into a target collection.

Example:

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  },
  {
    $merge: {
      into: "customer_statistics",
      on: "_id",
      whenMatched: "replace",
      whenNotMatched: "insert"
    }
  }
]);
```

The pipeline calculates spending totals and writes the results into `customer_statistics`.

Common `whenMatched` behaviors include:

* `replace`: Replace the existing matching document.
* `keepExisting`: Preserve the existing document.
* `merge`: Merge the incoming fields into the existing document.
* `fail`: Stop when a matching document exists.
* A custom update pipeline: Apply an update pipeline to the matching document.

Common `whenNotMatched` behaviors include:

* `insert`: Insert the incoming document.
* `discard`: Do not insert it.
* `fail`: Stop when no matching document exists.

`$merge` is useful for maintaining materialized summaries and reporting collections.

# 🗁 Writing Results with $out

`$out` writes the final aggregation results to a collection.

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
      _id: "$customer",
      totalSpent: {
        $sum: "$amount"
      }
    }
  },
  {
    $out: "completed_order_summary"
  }
]);
```

MongoDB writes the resulting documents into `completed_order_summary`.

Unlike `$merge`, `$out` replaces the target collection's contents when the operation completes successfully.

Important characteristics:

* `$out` must be the final pipeline stage.
* It cannot write to a different database.
* It cannot be used inside a transaction.
* It has restrictions when used with sharded collections.

Use `$out` when you want to replace a generated collection with fresh aggregation results.

# 🗁 Aggregation Pipeline Variables

MongoDB provides system variables and user-defined variables for aggregation expressions.

Common system variables include:

| Variable | Purpose |
| --- | --- |
| `$$ROOT` | References the current root document |
| `$$CURRENT` | References the current document or expression context |
| `$$REMOVE` | Removes a field in supported expressions |
| `$$NOW` | Returns the current datetime |
| `$$CLUSTER_TIME` | Returns the current cluster timestamp where available |
| `$$DESCEND` | Used by specific traversal expressions |
| `$$PRUNE` | Used by specific traversal expressions |
| `$$KEEP` | Used by specific traversal expressions |

Example using `$$ROOT`:

```javascript
db.products.aggregate([
  {
    $project: {
      originalDocument: "$$ROOT"
    }
  }
]);
```

This places the entire current document inside `originalDocument`.

Example using `$$NOW`:

```javascript
db.products.aggregate([
  {
    $set: {
      reportGeneratedAt: "$$NOW"
    }
  }
]);
```

The timestamp is generated when the aggregation operation runs.

# 🗁 Defining Variables with $let

`$let` defines variables that can be reused inside an expression.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      finalPrice: {
        $let: {
          vars: {
            discount: 0.10
          },
          in: {
            $multiply: [
              "$price",
              {
                $subtract: [
                  1,
                  "$$discount"
                ]
              }
            ]
          }
        }
      }
    }
  }
]);
```

The `discount` variable is referenced using the `$$` prefix.

`$let` helps organize complex expressions and avoid repeating calculations.

# 🗁 Pipeline Optimization

MongoDB includes an aggregation pipeline optimizer.

It analyzes pipeline stages and may transform their execution while preserving the intended results.

Common optimizations include:

**$match Optimization**

MongoDB may move independent `$match` filters before stages that do not affect the fields used by those filters.

**$project Optimization**

MongoDB can determine which fields are required by later stages and reduce unnecessary field processing.

**$sort and $limit Optimization**

When possible, MongoDB can combine `$sort` and `$limit` behavior to reduce the number of documents retained during sorting.

**$skip and $limit Optimization**

MongoDB can adjust certain limit and skip operations when doing so preserves pipeline semantics.

**Index Usage**

A suitable index can support an initial `$match` or `$sort` operation when the pipeline and query conditions permit it.

The optimizer's transformations depend on the pipeline structure and MongoDB version.

# 🗁 Explaining an Aggregation Pipeline

Use `explain()` to inspect how MongoDB executes an aggregation pipeline.

Example:

```javascript
db.orders.explain("executionStats").aggregate([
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
      }
    }
  },
  {
    $sort: {
      totalSpent: -1
    }
  }
]);
```

Important information includes:

* Query planner information.
* Winning execution plan.
* Collection scan or index scan stages.
* Documents examined.
* Execution statistics.
* Aggregation pipeline details.

A collection scan is not necessarily a problem for every aggregation. For example, a report that must process nearly every document may reasonably require scanning the collection.

The goal is to understand whether the execution strategy is appropriate for the workload.

# 🗁 Aggregation Pipeline Restrictions

MongoDB aggregation pipelines have important restrictions.

**Maximum Pipeline Stages**

A pipeline can contain up to 1000 stages.

**Maximum BSON Document Size**

Each resulting BSON document must not exceed 16 MiB.

**Memory Limits**

Some stages require substantial memory. Eligible stages can spill temporary data to disk when disk use is allowed.

**Output Stages**

`$merge` and `$out` must appear at the end of a pipeline.

**Special Stage Placement**

Certain stages have placement restrictions. For example, `$geoNear` and `$search` generally have to appear at or near the beginning of a pipeline, subject to their documented rules.

**Transaction Restrictions**

Some stages, including `$out`, cannot be used inside transactions.

Always check stage-specific restrictions when designing complex pipelines.

# 🗁 Practical Exercises

Create a sample collection:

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

**Exercise: Build a Basic Pipeline**

* Filter completed sales.
* Project customer, product, and amount.
* Sort by amount in descending order.
* Return the top three results.

**Exercise: Grouping and Calculations**

* Group sales by customer.
* Calculate total spending.
* Calculate average order amount.
* Count the number of orders.
* Sort customers by total spending.

**Exercise: Field Transformation**

* Calculate the total line value using `amount` and `quantity`.
* Add a field named `salesCategory`.
* Classify records into low, medium, and high sales categories.
* Remove fields that are not required in the final output.

**Exercise: Array Processing**

Create a collection containing orders with multiple products.

* Use `$unwind` to separate products.
* Calculate the total quantity sold per product.
* Sort products by quantity sold.

**Exercise: Multiple Sub-Pipelines**

Use `$facet` to generate:

* Total sales statistics.
* Sales grouped by category.
* The five highest-value orders.

**Exercise: Save Aggregation Results**

* Group sales by customer.
* Calculate total spending.
* Write results into a `customer_statistics` collection using `$merge`.
* Modify source documents and run the pipeline again.
* Compare the resulting statistics.

**Exercise: Pipeline Optimization**

* Run a pipeline using `explain("executionStats")`.
* Add a suitable index.
* Compare the execution plans.
* Investigate documents examined and execution stages.

# 🗁 Knowledge Check

* What is an aggregation pipeline?
* How does MongoDB pass documents between pipeline stages?
* Why does stage ordering matter?
* What is the purpose of `$match`?
* How does `$project` transform documents?
* What is the difference between `$set` and `$unset`?
* What does `$group` do?
* How does `$unwind` process arrays?
* What is the purpose of `$lookup`?
* What does `$facet` do?
* How does `$merge` differ from `$out`?
* What are system variables?
* How do you define variables using `$let`?
* What is aggregation pipeline optimization?
* How can indexes improve aggregation performance?
* How do you inspect an aggregation execution plan?
* What are the restrictions on `$merge` and `$out`?
* Why should large aggregation results be handled carefully?

# 🗁 Key Takeaways

* An aggregation pipeline is a sequence of document-processing stages.
* Each stage receives the output of the previous stage.
* Stage order determines how documents are processed.
* `$match`, `$project`, `$set`, `$group`, and `$sort` are fundamental stages.
* `$unwind` expands array elements into separate documents.
* `$lookup` joins related collections.
* `$facet` runs multiple sub-pipelines against the same input.
* `$merge` and `$out` write pipeline results into collections.
* System variables and `$let` support more advanced expressions.
* MongoDB optimizes aggregation pipelines automatically where possible.
* `explain()` helps investigate execution behavior.
* Pipeline design must consider memory, document size, stage restrictions, and workload.

# 🗁 Further Reading

* Aggregation Pipeline: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline/>
* Pipeline Stages: <https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/>
* Aggregation Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
* `$match`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/match/>
* `$project`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/project/>
* `$group`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/>
* `$lookup`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/>
* `$facet`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/facet/>
* `$merge`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/merge/>
* `$out`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/out/>
* Aggregation Variables: <https://www.mongodb.com/docs/manual/reference/aggregation-variables/>
* Explain: <https://www.mongodb.com/docs/manual/reference/method/db.collection.explain/>
