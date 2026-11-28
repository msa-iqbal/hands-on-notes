# MongoDB Document Modeling

Document modeling is the process of designing how application data is organized, stored, and related within MongoDB documents and collections.

Unlike relational database design, which commonly starts with tables, columns, and foreign-key relationships, MongoDB document modeling focuses on how the application accesses and modifies data.

A good document model should support efficient queries, predictable document growth, appropriate data consistency, and maintainable application logic.

# 🗁 What Is Document Modeling?

Document modeling determines:

* Which data belongs together.
* Which fields should be embedded.
* Which relationships should use references.
* How arrays and nested documents should be structured.
* Which fields should be duplicated.
* How documents should grow over time.
* Which indexes support application queries.
* How the schema should evolve as requirements change.

Consider an e-commerce application.

A relational design might separate users, addresses, products, orders, and order items into different tables.

A MongoDB design might embed order items and shipping information inside an order document while referencing the customer and products.

The objective is not to reproduce relational tables inside MongoDB. It is to design documents around application access patterns.

# 🗁 Access Patterns First

The most important principle of MongoDB document modeling is to understand how the application reads and writes data before deciding how documents should be structured.

An access pattern describes how an application interacts with its data.

Common access patterns include:

* Retrieve a user by ID.
* Retrieve all orders belonging to a customer.
* Retrieve an order with its items.
* Find products by category.
* Update a user's preferences.
* Retrieve recent activity events.
* Calculate monthly sales totals.

For example, suppose an application frequently retrieves an order together with its items.

A suitable document structure might be:

```javascript
{
  _id: ObjectId(),
  orderNumber: "ORD-1001",
  customerId: ObjectId(),
  items: [
    {
      productId: ObjectId(),
      name: "Keyboard",
      quantity: 1,
      price: 1500
    },
    {
      productId: ObjectId(),
      name: "Mouse",
      quantity: 2,
      price: 750
    }
  ],
  status: "confirmed",
  createdAt: new Date()
}
```

The order and its items are stored together because they are commonly retrieved as one logical unit.

If the application frequently retrieves individual products independently, products should remain in their own collection.

# 🗁 Identify Entities and Relationships

Before designing documents, identify the main entities and their relationships.

Consider an e-commerce system:

| Entity | Description |
| --- | --- |
| User | Application customer |
| Product | Item available for purchase |
| Order | Customer purchase |
| Order Item | Product included in an order |
| Payment | Payment information |
| Address | Shipping or billing address |
| Category | Product classification |

Next, identify relationship cardinality.

| Relationship | Example |
| --- | --- |
| One-to-one | User and profile |
| One-to-many | Customer and orders |
| Many-to-many | Products and categories |

These relationships influence whether data should be embedded, referenced, or modeled using a combination of both.

# 🗁 Embedding Pattern

Embedding stores related information directly inside a parent document.

Example:

```javascript
{
  _id: 1,
  name: "Alice",
  profile: {
    bio: "Software Engineer",
    location: "Dhaka"
  },
  preferences: {
    theme: "dark",
    language: "en"
  }
}
```

This pattern works well when:

* Related information is accessed with its parent.
* The relationship is one-to-one or one-to-few.
* The embedded data has predictable growth.
* The data belongs to the parent entity.
* Related fields are frequently updated together.

**Advantages**

* Fewer database queries.
* Efficient retrieval of related information.
* Single-document atomic updates.
* Natural representation of hierarchical data.

**Limitations**

* Parent documents can grow.
* Frequently duplicated data can become inconsistent.
* Large embedded arrays can create performance problems.

# 🗁 Referencing Pattern

Referencing stores related documents separately and connects them through identifiers.

Example:

**users collection**

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Alice"
}
```

**orders collection**

```javascript
{
  _id: ObjectId("65b123456789abcdef123456"),
  customerId: ObjectId("65a123456789abcdef123456"),
  total: 4500,
  status: "confirmed"
}
```

This pattern is useful when:

* Related records are accessed independently.
* Relationships are one-to-many or many-to-many.
* Related data grows without a practical bound.
* Multiple documents share the same information.
* Related records require independent updates.

**Advantages**

* Reduces unnecessary duplication.
* Supports independent document management.
* Prevents parent documents from growing indefinitely.
* Makes large relationships easier to manage.

**Limitations**

* Retrieving related data may require additional queries.
* `$lookup` can introduce additional query-processing work.
* Updates across multiple documents are not automatically atomic.

# 🗁 One-to-One Modeling

A one-to-one relationship connects one document to one related document.

For example, a user has one profile.

**Embedded approach**

```javascript
{
  _id: 1,
  name: "Alice",
  profile: {
    bio: "Backend Developer",
    website: "https://example.com"
  }
}
```

This is appropriate when the profile is small and commonly retrieved with the user.

**Referenced approach**

User:

```javascript
{
  _id: 1,
  name: "Alice"
}
```

Profile:

```javascript
{
  _id: 101,
  userId: 1,
  bio: "Backend Developer",
  website: "https://example.com"
}
```

Referencing may be appropriate when profile data is large, independently managed, or subject to different access permissions.

The relationship can be enforced through application logic or appropriate database constraints and indexes.

# 🗁 One-to-Many Modeling

A one-to-many relationship connects one parent to multiple related documents.

For example, one customer can have many orders.

There are several ways to model this relationship.

**Embed the child documents**

```javascript
{
  _id: 1,
  name: "Alice",
  addresses: [
    {
      type: "home",
      city: "Dhaka"
    },
    {
      type: "office",
      city: "Gazipur"
    }
  ]
}
```

This is appropriate when the number of related records is small and bounded.

**Store references on the child documents**

```javascript
{
  _id: 101,
  customerId: 1,
  total: 2500
}
```

```javascript
{
  _id: 102,
  customerId: 1,
  total: 4200
}
```

This is preferable when the number of children can grow significantly.

A useful rule is to embed bounded child data and reference unbounded child data.

# 🗁 Many-to-Many Modeling

A many-to-many relationship connects multiple documents on both sides.

For example:

* One product can belong to multiple categories.
* One category can contain multiple products.

**Store references in arrays**

Product:

```javascript
{
  _id: 1,
  name: "Laptop",
  categoryIds: [10, 20]
}
```

Category:

```javascript
{
  _id: 10,
  name: "Electronics"
}
```

```javascript
{
  _id: 20,
  name: "Computers"
}
```

This works well when the relationship is relatively simple.

**Use a separate relationship collection**

```javascript
{
  _id: 1,
  productId: 1,
  categoryId: 10
}
```

```javascript
{
  _id: 2,
  productId: 1,
  categoryId: 20
}
```

A separate collection is useful when:

* Relationships are numerous.
* Relationship records need additional fields.
* Relationships change independently.
* Both directions need efficient querying.

For example, a product-category relationship may include assignment date, priority, or approval status.

# 🗁 Bounded and Unbounded Arrays

Array growth is an important consideration when designing MongoDB documents.

**Bounded array**

A bounded array has a predictable maximum or practical limit.

Example:

```javascript
{
  _id: 1,
  name: "Alice",
  recentAddresses: [
    {
      city: "Dhaka",
      type: "home"
    },
    {
      city: "Gazipur",
      type: "office"
    }
  ]
}
```

A user is unlikely to need an unlimited number of current addresses.

Embedding is reasonable.

**Unbounded array**

An unbounded array can grow continuously.

Example:

```javascript
{
  _id: 1,
  username: "alice",
  activityHistory: [
    // Potentially millions of activity records
  ]
}
```

This design can eventually cause:

* Large documents.
* Expensive document updates.
* Memory pressure.
* Increased network transfer.
* The 16 MiB BSON document limit to be exceeded.

A better approach is to store activities in a separate collection.

```javascript
{
  _id: ObjectId(),
  userId: 1,
  action: "login",
  createdAt: new Date()
}
```

Each activity becomes an independent document.

# 🗁 Subset Pattern

The Subset Pattern stores frequently accessed information in a parent document while keeping the complete dataset in another collection.

This is useful when an application needs a small portion of a large related dataset most of the time.

Example: A product has thousands of reviews, but the product page usually displays only a few recent reviews.

**Products collection**

```javascript
{
  _id: 1,
  name: "Laptop",
  price: 85000,
  recentReviews: [
    {
      user: "Alice",
      rating: 5,
      comment: "Excellent performance"
    },
    {
      user: "Bob",
      rating: 4,
      comment: "Good value"
    }
  ]
}
```

**Reviews collection**

```javascript
{
  _id: 101,
  productId: 1,
  user: "Alice",
  rating: 5,
  comment: "Excellent performance",
  createdAt: new Date()
}
```

The product document contains a small subset of reviews.

The complete review history remains in the separate collection.

**Benefits**

* Faster retrieval of frequently displayed information.
* Smaller parent documents.
* Avoids retrieving unnecessary records.
* Supports large related datasets.

The application must maintain the subset when reviews are added, modified, or deleted.

# 🗁 Extended Reference Pattern

The Extended Reference Pattern stores a reference to another document together with selected fields from that document.

It reduces the need for additional queries when only a few related fields are required.

Example:

**Products collection**

```javascript
{
  _id: 101,
  name: "Mechanical Keyboard",
  price: 3500,
  categoryId: 10
}
```

**Orders collection**

```javascript
{
  _id: 501,
  customerId: 1,
  product: {
    productId: 101,
    name: "Mechanical Keyboard",
    price: 3500
  },
  quantity: 2
}
```

The order contains:

* The product identifier.
* The product name.
* The product price at the time of purchase.

The product identifier preserves the relationship with the original product.

The duplicated name and price allow the order to preserve historical information.

This is particularly useful when referenced data changes over time.

# 🗁 Bucket Pattern

The Bucket Pattern groups multiple related records into a single document.

It is useful for time-series data, sensor readings, logs, and event collections where records naturally belong to a time window or another grouping criterion.

Instead of creating a separate document for every measurement, multiple measurements can be grouped into one bucket.

Example:

```javascript
{
  _id: ObjectId(),
  sensorId: "sensor-001",
  date: ISODate("2026-11-24T00:00:00Z"),
  count: 3,
  measurements: [
    {
      time: ISODate("2026-11-24T08:00:00Z"),
      temperature: 28.5
    },
    {
      time: ISODate("2026-11-24T08:05:00Z"),
      temperature: 28.7
    },
    {
      time: ISODate("2026-11-24T08:10:00Z"),
      temperature: 28.6
    }
  ]
}
```

The bucket contains multiple measurements for one sensor and time period.

**Benefits**

* Reduces the number of documents.
* Groups related measurements.
* Can improve certain aggregation workloads.
* Reduces repeated metadata.

**Design considerations**

* Define an appropriate time window.
* Limit bucket size.
* Avoid creating oversized documents.
* Consider write frequency and query patterns.
* Maintain indexes that support bucket queries.

MongoDB also provides native time-series collections for time-series workloads. The Bucket Pattern is a broader modeling technique and is not a replacement for evaluating native time-series features.

# 🗁 Computed Pattern

The Computed Pattern stores calculated values in documents instead of recalculating them every time they are requested.

It is useful when:

* Calculations are expensive.
* Reads are much more frequent than writes.
* The calculated value does not need to be perfectly current at every instant.
* The application can maintain the value when source data changes or through scheduled recalculation.

Example: A product document stores its average rating.

```javascript
{
  _id: 101,
  name: "Laptop",
  totalReviews: 250,
  totalRating: 1125,
  averageRating: 4.5
}
```

Instead of calculating the average from every review for every request, the application can use the stored value.

The average is:

\[
\text{Average Rating} =
\frac{\text{Total Rating}}{\text{Total Reviews}}
\]

When a new review is added, the application updates the aggregate values.

```javascript
db.products.updateOne(
  {
    _id: 101
  },
  {
    $inc: {
      totalReviews: 1,
      totalRating: 5
    },
    $set: {
      averageRating: 4.5
    }
  }
);
```

This example assumes the previous average was 4.5 and the new rating was 5. In a real application, calculate the new average from the updated totals or use a carefully designed aggregation/update strategy.

**Trade-off:** Computed values improve read efficiency but introduce consistency and maintenance requirements.

# 🗁 Outlier Pattern

The Outlier Pattern handles documents whose data volume is significantly larger than that of typical documents.

For example, most users may have a few followers, while a small number of popular accounts may have millions.

Storing every follower in one document is unsuitable.

A possible design stores a bounded subset in the main document and moves excess relationships into separate documents.

**Main user document**

```javascript
{
  _id: 1,
  username: "popular_user",
  followerCount: 1000000,
  recentFollowers: [
    101,
    102,
    103
  ],
  hasOverflowFollowers: true
}
```

**Follower relationship documents**

```javascript
{
  _id: 1,
  userId: 1,
  followerIds: [
    104,
    105,
    106
  ]
}
```

The application can retrieve the main document for common requests and query overflow data when necessary.

The exact overflow strategy depends on the relationship size, access patterns, and indexing requirements.

# 🗁 Polymorphic Pattern

The Polymorphic Pattern stores documents with different but related structures in the same collection.

This is useful when multiple document types share common fields but have different additional attributes.

Example: An application manages different types of products.

```javascript
{
  _id: 1,
  type: "physical",
  name: "Keyboard",
  price: 1500,
  weight: 0.8
}
```

```javascript
{
  _id: 2,
  type: "digital",
  name: "E-book",
  price: 500,
  downloadUrl: "https://example.com/download"
}
```

Both documents belong to the same collection but contain different type-specific fields.

A common `type` field helps applications identify document variants.

**Benefits**

* Groups related entities.
* Simplifies queries across related types.
* Avoids creating many small collections.
* Supports flexible document structures.

Use validation rules and application-level type handling to keep each variant consistent.

# 🗁 Schema Validation

MongoDB provides schema validation to enforce rules on documents.

Flexible schemas do not mean that every document should have an uncontrolled structure.

Validation can enforce:

* Required fields.
* Field types.
* Numeric ranges.
* Allowed values.
* Nested document structure.

Example:

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "price"],
      properties: {
        name: {
          bsonType: "string"
        },
        price: {
          bsonType: "decimal",
          minimum: NumberDecimal("0")
        },
        stock: {
          bsonType: "int",
          minimum: 0
        }
      }
    }
  }
});
```

This collection requires `name` and `price` fields and validates their BSON types.

A validation rule is an important part of document modeling because it protects the intended document structure.

# 🗁 Document Growth and the 16 MiB Limit

MongoDB limits each BSON document to 16 MiB.

Document modeling should account for both current document size and future growth.

Consider a document that stores:

* User profile.
* Preferences.
* Thousands of notifications.
* Complete activity history.
* Uploaded files.

This design may eventually exceed the document size limit.

A better structure separates independently growing data.

**users collection**

```javascript
{
  _id: 1,
  name: "Alice",
  preferences: {
    theme: "dark"
  }
}
```

**notifications collection**

```javascript
{
  _id: ObjectId(),
  userId: 1,
  message: "Your order has been shipped",
  createdAt: new Date(),
  read: false
}
```

**activities collection**

```javascript
{
  _id: ObjectId(),
  userId: 1,
  action: "login",
  createdAt: new Date()
}
```

This keeps the user document bounded while notifications and activities grow independently.

# 🗁 Data Duplication and Consistency

MongoDB document modeling sometimes duplicates data intentionally.

For example, an order may store the product name and price even though the product exists in another collection.

The reason is historical consistency.

If the product price changes later, an old order should still reflect the price paid at purchase time.

However, duplication creates maintenance responsibilities.

Consider a user whose name appears in thousands of order documents.

If the user's name changes, the application must decide whether:

* Historical orders should retain the original name.
* All order documents should be updated.
* A separate customer reference should be used for current profile information.

The correct decision depends on business requirements.

**Common strategies**

| Strategy | Description |
| --- | --- |
| Avoid duplication | Store only references |
| Controlled duplication | Duplicate selected fields |
| Historical snapshot | Preserve values at transaction time |
| Propagated updates | Update duplicated values when the source changes |
| Computed data | Store derived values and recalculate when necessary |

Do not duplicate every field automatically. Duplicate data when it improves access patterns or preserves important historical information.

# 🗁 Choosing the Right Modeling Pattern

| Requirement | Suitable Pattern |
| --- | --- |
| Related data accessed together | Embedding |
| Independently managed related data | Referencing |
| Small subset of a large dataset | Subset |
| Reference plus frequently needed fields | Extended Reference |
| Grouping time-based records | Bucket |
| Expensive frequently requested calculations | Computed |
| Unusually large relationships | Outlier |
| Multiple related document structures | Polymorphic |
| Large, unbounded relationships | Referencing |

These patterns can be combined within one application.

For example, an e-commerce application might use:

* Embedding for order items.
* Referencing for customers.
* Extended references for historical product details.
* Computed values for product ratings.
* Subset modeling for recent reviews.

# 🗁 Document Modeling Workflow

A practical modeling process can follow these steps:

**Understand application requirements**

Identify the features and business operations the application must support.

**Identify entities**

List users, products, orders, payments, and other domain entities.

**Identify relationships**

Determine one-to-one, one-to-many, and many-to-many relationships.

**List access patterns**

Identify the most frequent reads, writes, updates, and aggregations.

**Choose embedding or referencing**

Decide which data belongs together and which data should remain independent.

**Evaluate growth**

Identify arrays and nested documents that may grow over time.

**Choose modeling patterns**

Apply subset, bucket, computed, extended reference, outlier, or polymorphic patterns where appropriate.

**Design indexes**

Create indexes based on actual query and sorting requirements.

**Define validation rules**

Enforce required fields and appropriate BSON types.

**Test with realistic data**

Evaluate query performance, document size, write contention, and growth behavior.

**Refine the model**

Adjust the schema as application requirements and access patterns evolve.

# 🗁 Practical Example: E-Commerce Database Design

Consider a small e-commerce application.

It contains:

* Users.
* Products.
* Categories.
* Orders.
* Reviews.
* Payments.

A possible collection structure is:

```text
ecommerce
|
+-- users
|
+-- products
|
+-- categories
|
+-- orders
|
+-- reviews
|
+-- payments
```

**Users collection**

```javascript
{
  _id: ObjectId(),
  name: "Alice",
  email: "alice@example.com",
  preferences: {
    theme: "dark",
    language: "en"
  }
}
```

Preferences are embedded because they are small and commonly accessed with the user.

**Products collection**

```javascript
{
  _id: ObjectId(),
  name: "Mechanical Keyboard",
  price: NumberDecimal("3500.00"),
  categoryIds: [
    ObjectId("65a123456789abcdef123456")
  ],
  averageRating: 4.5,
  totalReviews: 120,
  recentReviews: [
    {
      rating: 5,
      comment: "Excellent keyboard"
    }
  ]
}
```

Products are stored independently because they are queried and managed separately.

Category identifiers represent a many-to-many relationship.

The average rating and recent reviews demonstrate computed and subset patterns.

**Orders collection**

```javascript
{
  _id: ObjectId(),
  customerId: ObjectId(),
  customer: {
    name: "Alice",
    email: "alice@example.com"
  },
  items: [
    {
      productId: ObjectId(),
      name: "Mechanical Keyboard",
      quantity: 1,
      unitPrice: NumberDecimal("3500.00")
    }
  ],
  shippingAddress: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  paymentStatus: "paid",
  orderStatus: "confirmed",
  createdAt: new Date()
}
```

Order items and shipping information are embedded because they belong to the order and are commonly retrieved with it.

The customer identifier preserves the reference to the original user.

The customer and product snapshots preserve relevant historical information.

**Reviews collection**

```javascript
{
  _id: ObjectId(),
  productId: ObjectId(),
  userId: ObjectId(),
  rating: 5,
  comment: "Excellent keyboard",
  createdAt: new Date()
}
```

Reviews are stored separately because a product may accumulate an unbounded number of reviews.

The product document contains only a small subset of recent reviews.

**Payments collection**

```javascript
{
  _id: ObjectId(),
  orderId: ObjectId(),
  amount: NumberDecimal("3500.00"),
  method: "card",
  status: "completed",
  transactionReference: "TXN-10001",
  createdAt: new Date()
}
```

Payments are stored separately because they may have independent lifecycle, audit, and security requirements.

This design demonstrates that a practical MongoDB application can combine multiple modeling strategies instead of relying exclusively on embedding or referencing.

# 🗁 Common Document Modeling Mistakes

**Embedding unlimited data**

Storing unlimited orders, notifications, or activity records inside a single parent document creates growth problems.

**Referencing everything**

Separating every small related object can create unnecessary queries and complicate common read operations.

**Ignoring access patterns**

A document structure that looks logically organized may still perform poorly if it does not support the application's most frequent queries.

**Duplicating data without a consistency strategy**

Duplicated fields need a clear update policy.

**Using large arrays without bounds**

Large arrays can increase document size and make updates more expensive.

**Ignoring indexes**

A well-designed document structure still needs appropriate indexes for important query patterns.

**Overusing `$lookup`**

Frequent collection joins may indicate that commonly accessed related information should be embedded or selectively duplicated.

However, `$lookup` is a legitimate and useful feature. Avoiding it entirely is not a design objective.

**Ignoring schema evolution**

Applications change. Document models should account for new fields, modified relationships, and older document versions.

# 🗁 Practical Exercises

**Exercise: Model a Blog Application**

Design collections for:

* Users.
* Posts.
* Comments.
* Categories.
* Tags.

Decide:

* Whether author information should be embedded or referenced.
* Whether comments should be embedded or stored separately.
* How tags should be represented.
* How to handle posts with thousands of comments.
* How to retrieve the latest comments efficiently.

**Exercise: Model an E-Commerce Application**

Design collections for:

* Customers.
* Products.
* Categories.
* Orders.
* Order items.
* Payments.
* Reviews.

Apply at least these patterns:

* Embedding.
* Referencing.
* Extended Reference.
* Subset.
* Computed.

Explain why each pattern is appropriate.

**Exercise: Model a Monitoring System**

Design a database for collecting server metrics.

Each server produces CPU, memory, and disk measurements every minute.

Determine:

* How measurements should be grouped.
* Whether to use a bucket model.
* How frequently buckets should be closed.
* Which fields should be indexed.
* How to prevent documents from growing excessively.

**Exercise: Model a Social Network**

Design collections for:

* Users.
* Posts.
* Followers.
* Comments.
* Likes.
* Notifications.

Identify unbounded relationships and decide how to store them without creating oversized documents.

**Exercise: Document Growth Analysis**

Create a document containing an array of activity records.

Add more records and inspect the document's BSON size using `$bsonSize`.

Redesign the structure by moving activities into a separate collection.

Compare the two approaches.

# 🗁 Knowledge Check

* What is document modeling?
* Why should access patterns be identified before designing documents?
* What is the difference between embedding and referencing?
* When is embedding preferable?
* Why are unbounded arrays problematic?
* What is the Subset Pattern?
* What is the Extended Reference Pattern?
* What is the Bucket Pattern?
* What is the Computed Pattern?
* What problem does the Outlier Pattern solve?
* When is the Polymorphic Pattern useful?
* Why is controlled data duplication sometimes beneficial?
* How can schema validation improve document consistency?
* What is the maximum BSON document size?
* Why should indexes be designed around actual access patterns?

# 🗁 Key Takeaways

* MongoDB document modeling organizes data around application access patterns.
* Embedding and referencing are the fundamental relationship modeling techniques.
* Bounded arrays are generally easier to manage than unbounded arrays.
* Subset and Extended Reference patterns reduce unnecessary queries.
* Bucket modeling groups related records, particularly time-based data.
* Computed modeling stores frequently requested derived values.
* Outlier modeling handles unusually large relationships.
* Polymorphic modeling supports related document types with different structures.
* Controlled duplication can improve read efficiency and preserve historical information.
* Schema validation, indexing, document size, and schema evolution are essential parts of database design.
* Real-world MongoDB applications often combine multiple document modeling patterns.

# 🗁 Further Reading

* MongoDB Data Modeling: <https://www.mongodb.com/docs/manual/data-modeling/>
* Embedding: <https://www.mongodb.com/docs/manual/data-modeling/embedding/>
* Referencing: <https://www.mongodb.com/docs/manual/data-modeling/referencing/>
* Schema Design Patterns: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/>
* Subset Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/group-data/subset-pattern/>
* Extended Reference Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/reduce-lookup-operations/extended-reference-pattern/>
* Bucket Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/group-data/bucket-pattern/>
* Computed Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/computed-values/computed-schema-pattern/>
* Outlier Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/group-data/outlier-pattern/>
* Polymorphic Pattern: <https://www.mongodb.com/docs/manual/data-modeling/design-patterns/polymorphic-data/>
