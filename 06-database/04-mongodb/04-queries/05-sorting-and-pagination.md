# MongoDB Sorting and Pagination

Sorting and pagination are essential techniques for retrieving organized and manageable result sets from MongoDB collections.

Sorting determines the order in which documents are returned. Pagination divides a large result set into smaller portions, allowing applications to retrieve records incrementally.

These techniques are commonly used in:

* Product listings.
* User management dashboards.
* Blog and news feeds.
* E-commerce applications.
* Search results.
* Administrative panels.
* REST APIs and backend services.

MongoDB provides several cursor methods for controlling query results:

| Method | Purpose |
| --- | --- |
| `sort()` | Orders documents by specified fields. |
| `skip()` | Skips a specified number of documents. |
| `limit()` | Restricts the maximum number of documents returned. |
| `countDocuments()` | Counts documents matching a filter. |
| `estimatedDocumentCount()` | Estimates the total collection document count. |

# 🗁 Understanding Sorting

Sorting arranges documents according to one or more fields.

MongoDB uses the `sort()` cursor method.

Syntax:

```javascript
db.collection.find(filter).sort({
  field: direction
});
```

Sorting directions:

| Value | Direction |
|---|---|
| `1` | Ascending |
| `-1` | Descending |

**Ascending Sort**

```javascript
db.users.find().sort({
  age: 1
});
```

Documents are sorted from the smallest age to the largest age.

Example:

```javascript
[
  { name: "Alice", age: 22 },
  { name: "Bob", age: 25 },
  { name: "Charlie", age: 30 }
]
```

**Descending Sort**

```javascript
db.users.find().sort({
  age: -1
});
```

Documents are sorted from the largest age to the smallest age.

Example:

```javascript
[
  { name: "Charlie", age: 30 },
  { name: "Bob", age: 25 },
  { name: "Alice", age: 22 }
]
```

# 🗁 Sorting by Multiple Fields

MongoDB supports sorting by multiple fields.

Syntax:

```javascript
db.collection.find().sort({
  field1: direction,
  field2: direction
});
```

MongoDB applies sort fields in the order specified.

Example:

```javascript
db.users.find().sort({
  department: 1,
  age: -1
});
```

This sorts:

* Department in ascending order.
* Age in descending order within each department.

Another example:

```javascript
db.products.find().sort({
  category: 1,
  price: 1,
  rating: -1
});
```

The sorting priority is:

* Category ascending.
* Price ascending within each category.
* Rating descending when category and price are equal.

# 🗁 Sorting by Dates

Date sorting is commonly used for recent records, transactions, articles, and activity feeds.

Consider:

```javascript
db.posts.insertMany([
  {
    title: "MongoDB Basics",
    createdAt: ISODate("2026-01-10T10:00:00Z")
  },
  {
    title: "MongoDB Indexes",
    createdAt: ISODate("2026-02-15T10:00:00Z")
  },
  {
    title: "MongoDB Aggregation",
    createdAt: ISODate("2026-03-20T10:00:00Z")
  }
]);
```

Newest posts first:

```javascript
db.posts.find().sort({
  createdAt: -1
});
```

Oldest posts first:

```javascript
db.posts.find().sort({
  createdAt: 1
});
```

For activity feeds and news applications, descending date sorting is a common pattern.

# 🗁 Sorting by Nested Fields

MongoDB supports sorting nested document fields using dot notation.

Example:

```javascript
db.users.find().sort({
  "address.city": 1
});
```

This sorts documents by the city field inside the embedded `address` document.

Another example:

```javascript
db.orders.find().sort({
  "customer.name": 1,
  total: -1
});
```

This sorts orders by customer name and then by total in descending order.

# 🗁 Sorting and Missing or Null Fields

MongoDB sorts documents according to BSON comparison order.

For ascending sorts, missing and null values appear before most other BSON values. For descending sorts, they appear after most other BSON values.

For a field containing mixed BSON types, MongoDB uses BSON comparison order rather than interpreting all values as the same type.

Example:

```javascript
db.users.find().sort({
  age: 1
});
```

If some documents have a missing `age` field, others have `null`, and others have numeric values, their ordering follows MongoDB's BSON comparison rules.

For predictable application behavior:

* Use consistent BSON types for sortable fields.
* Populate fields that must participate in sorting.
* Define appropriate schema validation.
* Use explicit fallback values when the application requires them.

# 🗁 Understanding limit()

The `limit()` method restricts the maximum number of documents returned by a query.

Syntax:

```javascript
db.collection.find(filter).limit(number);
```

Example:

```javascript
db.users.find().limit(5);
```

Returns at most five documents.

Another example:

```javascript
db.products.find({
  active: true
}).limit(10);
```

Returns at most ten active products.

A limit does not guarantee that exactly that number of documents will be returned. If fewer documents match the filter, MongoDB returns only the available matches.

A limit of `0` means no limit.

# 🗁 Understanding skip()

The `skip()` method ignores a specified number of documents before returning results.

Syntax:

```javascript
db.collection.find(filter).skip(number);
```

Example:

```javascript
db.users.find().skip(5);
```

Skips the first five documents and returns the remaining documents.

Another example:

```javascript
db.users.find().skip(10).limit(5);
```

Skips ten documents and returns at most five documents after them.

`skip()` is commonly used for page-based pagination.

# 🗁 Combining sort(), skip(), and limit()

These methods can be combined to implement predictable result ordering and pagination.

Example:

```javascript
db.users.find({
  active: true
})
.sort({
  createdAt: -1
})
.skip(10)
.limit(5);
```

This query:

* Finds active users.
* Sorts them by creation date, newest first.
* Skips the first ten results.
* Returns at most five documents.

The resulting documents represent the next page of records.

# 🗁 Understanding Pagination

Pagination divides a large collection of query results into smaller pages.

Consider a collection containing 100 users.

If an application displays 10 users per page, the pagination structure is:

| Page | Skipped Documents | Returned Documents |
| --- | ---: | --- |
| 1 | 0 | 1–10 |
| 2 | 10 | 11–20 |
| 3 | 20 | 21–30 |
| 4 | 30 | 31–40 |
| 5 | 40 | 41–50 |

The general formula is:

```javascript
skip = (page - 1) * limit;
```

Where:

* `page` is the requested page number.
* `limit` is the number of documents per page.
* `skip` is the number of documents to ignore.

Example:

```javascript
const page = 3;
const limit = 10;

const skip = (page - 1) * limit;

const users = await db
  .collection("users")
  .find()
  .sort({
    createdAt: -1
  })
  .skip(skip)
  .limit(limit)
  .toArray();
```

For page 3:

```javascript
skip = (3 - 1) * 10;
// 20
```

MongoDB skips 20 documents and returns the next 10.

# 🗁 Building a Pagination Response

Backend applications commonly return pagination metadata alongside the requested documents.

Example using the MongoDB Node.js driver:

```javascript
const page = 2;
const limit = 10;

const skip = (page - 1) * limit;

const filter = {
  active: true
};

const [users, total] = await Promise.all([
  db.collection("users")
    .find(filter)
    .sort({
      createdAt: -1,
      _id: -1
    })
    .skip(skip)
    .limit(limit)
    .toArray(),

  db.collection("users")
    .countDocuments(filter)
]);

const totalPages = Math.ceil(total / limit);

const response = {
  data: users,
  pagination: {
    page,
    limit,
    total,
    totalPages,
    hasNextPage: page < totalPages,
    hasPreviousPage: page > 1
  }
};
```

Example response structure:

```json
{
  "data": [
    {
      "name": "Alice",
      "active": true
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 10,
    "total": 45,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPreviousPage": true
  }
}
```

The actual `data` array contains up to ten documents. The response above illustrates the structure rather than a complete result set.

# 🗁 Counting Documents for Pagination

Pagination often requires the total number of matching documents.

MongoDB provides two commonly used counting methods.

**countDocuments()**

Counts documents matching a specified filter.

```javascript
db.users.countDocuments({
  active: true
});
```

This returns the exact count of matching documents.

It can also count all documents:

```javascript
db.users.countDocuments({});
```

**estimatedDocumentCount()**

Returns an estimated total document count based on collection metadata.

```javascript
db.users.estimatedDocumentCount();
```

Important differences:

| Feature | countDocuments() | estimatedDocumentCount() |
| --- | --- | --- |
| Input | Optional filter | No filter |
| Result | Exact matching count | Estimated collection count |
| Filtering | Supported | Not supported |
| Typical use | Filtered pagination | Approximate collection statistics |

For filtered pagination, use `countDocuments()`.

# 🗁 Deterministic Sorting

Sorting by a non-unique field can produce ambiguous ordering when multiple documents have the same value.

Consider:

```javascript
db.users.find().sort({
  createdAt: -1
});
```

If several users have identical `createdAt` values, their relative order is not guaranteed.

This can create inconsistent pagination results.

A common solution is to add a unique tie-breaker:

```javascript
db.users.find().sort({
  createdAt: -1,
  _id: -1
});
```

The `_id` field provides a unique secondary ordering.

This produces deterministic ordering for a fixed dataset and makes pagination more reliable.

However, deterministic sorting alone does not prevent records from shifting between pages when documents are inserted or deleted during pagination.

# 🗁 Offset-Based Pagination

Offset-based pagination uses `skip()` and `limit()`.

Example:

```javascript
db.products.find({
  active: true
})
.sort({
  _id: 1
})
.skip(100)
.limit(20);
```

This skips 100 documents and returns the next 20.

**Advantages**

* Simple implementation.
* Easy to understand.
* Supports direct navigation to page numbers.
* Works well for small and moderately sized result sets.

**Disadvantages**

* Large skip values can become expensive.
* MongoDB must advance through skipped results.
* Concurrent inserts and deletions can shift page boundaries.
* Deep pagination may have poor performance.

For example:

```javascript
db.products.find()
  .sort({
    _id: 1
  })
  .skip(100000)
  .limit(20);
```

This can require substantial work because MongoDB must advance through the preceding results.

Offset pagination is often suitable for administrative interfaces and datasets where page numbers are important.

# 🗁 Cursor-Based Pagination

Cursor-based pagination uses a value from the previous result set to identify where the next page should begin.

Instead of skipping a large number of documents, the next query uses a range condition.

This is often more efficient for large collections.

Consider documents sorted by `_id`:

```javascript
db.users.find()
  .sort({
    _id: 1
  })
  .limit(5);
```

Suppose the last returned document has:

```javascript
{
  _id: ObjectId("65f000000000000000000005"),
  name: "Alice"
}
```

Use its `_id` as the cursor for the next page:

```javascript
db.users.find({
  _id: {
    $gt: ObjectId("65f000000000000000000005")
  }
})
.sort({
  _id: 1
})
.limit(5);
```

This retrieves documents after the previous page's last `_id`.

For descending order:

```javascript
db.users.find({
  _id: {
    $lt: lastId
  }
})
.sort({
  _id: -1
})
.limit(5);
```

Cursor-based pagination is particularly useful for:

* Large collections.
* Infinite scrolling.
* Activity feeds.
* Continuously growing datasets.
* APIs that retrieve the next or previous set of records.

# 🗁 Cursor Pagination with Multiple Sort Fields

When sorting by multiple fields, the cursor must represent the complete sort position.

Consider:

```javascript
.sort({
  createdAt: -1,
  _id: -1
})
```

The next-page query must account for both fields.

If the last document from the previous page has `lastCreatedAt` and `lastId`, use:

```javascript
db.posts.find({
  $or: [
    {
      createdAt: {
        $lt: lastCreatedAt
      }
    },
    {
      createdAt: lastCreatedAt,
      _id: {
        $lt: lastId
      }
    }
  ]
})
.sort({
  createdAt: -1,
  _id: -1
})
.limit(10);
```

This retrieves documents that come after the last returned document in the descending sort order.

The compound cursor condition is important because multiple documents can share the same timestamp.

# 🗁 Indexes for Sorting and Pagination

Indexes can significantly improve sorting and pagination performance.

Consider a query:

```javascript
db.users.find({
  active: true
})
.sort({
  createdAt: -1,
  _id: -1
})
.limit(10);
```

A suitable compound index is:

```javascript
db.users.createIndex({
  active: 1,
  createdAt: -1,
  _id: -1
});
```

The index begins with the equality-filter field and continues with the sort fields.

This structure can support filtering and sorting efficiently.

MongoDB can also use an index in the reverse direction when the requested sort is the complete reverse of the index ordering.

For example, an index on:

```javascript
{
  createdAt: -1,
  _id: -1
}
```

can support sorting by:

```javascript
{
  createdAt: 1,
  _id: 1
}
```

Compound index field order matters. Mixed sort directions may require a matching index pattern.

Inspect the query execution plan:

```javascript
db.users.find({
  active: true
})
.sort({
  createdAt: -1,
  _id: -1
})
.limit(10)
.explain("executionStats");
```

Look for:

* `IXSCAN`: index scan.
* `SORT`: an explicit in-memory sort stage.
* `FETCH`: document retrieval.
* `nReturned`: number of returned documents.
* `totalKeysExamined`: number of index keys examined.
* `totalDocsExamined`: number of documents examined.

An index-supported sort can avoid a separate blocking sort stage.

# 🗁 Sorting and Pagination with Aggregation

MongoDB aggregation pipelines provide `$sort`, `$skip`, and `$limit` stages.

Example:

```javascript
db.products.aggregate([
  {
    $match: {
      active: true
    }
  },
  {
    $sort: {
      price: 1,
      _id: 1
    }
  },
  {
    $skip: 20
  },
  {
    $limit: 10
  },
  {
    $project: {
      name: 1,
      price: 1,
      _id: 0
    }
  }
]);
```

The pipeline:

* Filters active products.
* Sorts by price and `_id`.
* Skips the first 20 results.
* Limits the output to 10 documents.
* Returns only the required fields.

For pagination pipelines, place `$match` early and use an appropriate index for filtering and sorting whenever possible.

# 🗁 $facet for Paginated Results and Total Count

The `$facet` stage allows multiple aggregation pipelines to process the same input documents.

It can return paginated data and total count in one aggregation operation.

Example:

```javascript
db.products.aggregate([
  {
    $match: {
      active: true
    }
  },
  {
    $facet: {
      data: [
        {
          $sort: {
            createdAt: -1,
            _id: -1
          }
        },
        {
          $skip: 20
        },
        {
          $limit: 10
        },
        {
          $project: {
            name: 1,
            price: 1,
            _id: 0
          }
        }
      ],
      metadata: [
        {
          $count: "total"
        }
      ]
    }
  }
]);
```

Example output structure:

```javascript
[
  {
    data: [
      {
        name: "Laptop",
        price: 1200
      }
    ],
    metadata: [
      {
        total: 45
      }
    ]
  }
]
```

If no documents match the initial filter, `metadata` is an empty array because `$count` produces no document for empty input.

`$facet` is useful when an API needs both paginated results and a count from the same aggregation input.

However, `$facet` has memory and document-size limitations. It should not automatically be considered faster than separate queries. Evaluate it against the application's workload.

# 🗁 Practical Example: Product Listing API

Consider a product listing endpoint with the following requirements:

* Filter active products.
* Support category filtering.
* Sort by price.
* Support page-based pagination.
* Return only selected product fields.
* Include total matching records.

Node.js example:

```javascript
async function getProducts({
  category,
  page = 1,
  limit = 10
}) {
  const filter = {
    active: true
  };

  if (category) {
    filter.category = category;
  }

  const skip = (page - 1) * limit;

  const [products, total] = await Promise.all([
    db.collection("products")
      .find(filter, {
        projection: {
          name: 1,
          price: 1,
          category: 1,
          _id: 1
        }
      })
      .sort({
        price: 1,
        _id: 1
      })
      .skip(skip)
      .limit(limit)
      .toArray(),

    db.collection("products")
      .countDocuments(filter)
  ]);

  return {
    data: products,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
      hasNextPage: skip + products.length < total,
      hasPreviousPage: page > 1
    }
  };
}
```

In production, validate pagination parameters before querying:

```javascript
const page = Math.max(1, Number(request.query.page) || 1);

const limit = Math.min(
  100,
  Math.max(1, Number(request.query.limit) || 10)
);
```

Also reject invalid numeric values and enforce application-specific limits.

# 🗁 Best Practices

* Always use deterministic sorting for paginated results.
* Add a unique tie-breaker such as `_id` when sorting by non-unique fields.
* Create suitable indexes for frequently used filter and sort combinations.
* Use `limit()` to prevent unnecessarily large result sets.
* Prefer cursor-based pagination for deep pagination and large collections.
* Use offset pagination when direct page-number navigation is required.
* Avoid excessively large `skip()` values.
* Validate page and limit parameters.
* Set a reasonable maximum page size.
* Return useful pagination metadata when the application needs it.
* Consider the consistency implications of concurrent writes.
* Use `explain("executionStats")` to inspect important queries.

# 🗁 Common Mistakes

**Using skip() without sort()**

Without an explicit sort, document ordering is not guaranteed. Pagination may return inconsistent results.

**Sorting by a non-unique field**

Documents with identical sort values have no guaranteed relative order. Add a unique tie-breaker.

**Using large skip values**

Deep offset pagination can become expensive. Consider range-based cursor pagination.

**Confusing limit() with page size**

`limit()` controls the maximum number of returned documents. It does not automatically calculate the correct page offset.

**Forgetting the pagination formula**

Incorrect:

```javascript
const skip = page * limit;
```

Correct:

```javascript
const skip = (page - 1) * limit;
```

**Using estimatedDocumentCount() for filtered results**

It does not accept a filter. Use `countDocuments()` when counting matching documents.

**Assuming cursor pagination prevents every consistency issue**

Cursor pagination avoids large offsets but concurrent updates to sort fields can still affect traversal. Prefer stable, immutable sort keys where possible.

**Creating indexes without considering sort direction**

Compound indexes must be compatible with the query's sort pattern. Review index field order and direction.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "Electronics",
    price: 1200,
    active: true,
    createdAt: ISODate("2026-01-10T10:00:00Z")
  },
  {
    name: "Mouse",
    category: "Electronics",
    price: 25,
    active: true,
    createdAt: ISODate("2026-02-10T10:00:00Z")
  },
  {
    name: "Keyboard",
    category: "Electronics",
    price: 80,
    active: true,
    createdAt: ISODate("2026-03-10T10:00:00Z")
  },
  {
    name: "Desk",
    category: "Furniture",
    price: 300,
    active: false,
    createdAt: ISODate("2026-04-10T10:00:00Z")
  },
  {
    name: "Chair",
    category: "Furniture",
    price: 150,
    active: true,
    createdAt: ISODate("2026-05-10T10:00:00Z")
  }
]);
```

**Exercise: Basic Sorting**

* Sort products by price in ascending order.
* Sort products by price in descending order.
* Sort products by creation date, newest first.
* Sort products by category and then price.

**Exercise: Limit and Skip**

* Retrieve the first three products.
* Skip the first two products.
* Skip two products and return the next two.
* Retrieve the five most expensive products.

**Exercise: Offset Pagination**

* Implement pagination with five products per page.
* Retrieve page one.
* Retrieve page two.
* Calculate the total number of pages.
* Return `hasNextPage` and `hasPreviousPage`.

**Exercise: Cursor Pagination**

* Sort products by `_id` ascending.
* Retrieve the first three products.
* Use the final `_id` as a cursor.
* Retrieve the next three products.
* Repeat the exercise using descending order.

**Exercise: Index Optimization**

* Create an index for active products sorted by price.
* Execute the query with `explain("executionStats")`.
* Compare query execution before and after creating the index.
* Identify whether MongoDB performs an explicit sort.

**Exercise: Backend API**

Build a product listing endpoint that:

* Accepts `page`, `limit`, `category`, and `sortBy`.
* Filters active products.
* Supports ascending and descending sorting.
* Returns paginated results.
* Includes total count and pagination metadata.
* Uses projection to return only required fields.

# 🗁 Knowledge Check

* What is sorting in MongoDB?
* What do `1` and `-1` represent in `sort()`?
* How does sorting by multiple fields work?
* How do missing and null values participate in sorting?
* What does `limit()` do?
* What does `skip()` do?
* What is the pagination formula?
* How do you calculate the total number of pages?
* What is the difference between `countDocuments()` and `estimatedDocumentCount()`?
* Why is deterministic sorting important?
* Why should `_id` be used as a tie-breaker?
* What is offset-based pagination?
* What are the limitations of large skip values?
* What is cursor-based pagination?
* How does range-based pagination work?
* Why must cursor pagination account for every sort field?
* How can compound indexes improve sorting?
* What is the purpose of `$facet` in pagination?
* How can `explain()` help optimize pagination queries?

# 🗁 Key Takeaways

* `sort()` controls document ordering.
* `1` means ascending and `-1` means descending.
* Multiple fields can be used to define sorting priority.
* `limit()` restricts the maximum number of returned documents.
* `skip()` ignores a specified number of documents.
* Offset pagination uses `(page - 1) * limit`.
* `countDocuments()` provides an exact count for a filter.
* Deterministic sorting requires a unique tie-breaker.
* Offset pagination is simple but can become expensive for deep pages.
* Cursor pagination uses range conditions instead of large offsets.
* Compound indexes can improve filtering and sorting.
* `$facet` can combine paginated results and metadata in an aggregation pipeline.
* Query execution plans help identify sorting and pagination bottlenecks.

# 🗁 Further Reading

* Cursor Methods: <https://www.mongodb.com/docs/manual/reference/method/js-cursor/>
* `sort()`: <https://www.mongodb.com/docs/manual/reference/method/cursor.sort/>
* `skip()`: <https://www.mongodb.com/docs/manual/reference/method/cursor.skip/>
* `limit()`: <https://www.mongodb.com/docs/manual/reference/method/cursor.limit/>
* `countDocuments()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.countDocuments/>
* `estimatedDocumentCount()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.estimatedDocumentCount/>
* Compound Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/>
* Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
* `$facet`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/facet/>
* Node.js Driver: <https://www.mongodb.com/docs/drivers/node/current/>
