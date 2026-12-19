# MongoDB Shard Key

A shard key is a field or combination of fields that MongoDB uses to distribute documents across shards in a sharded cluster.

It determines how MongoDB partitions a collection and routes queries to the appropriate shards.

Shard-key design is one of the most important decisions in MongoDB architecture because it directly affects:

* Data distribution.
* Write distribution.
* Query routing.
* Storage balance.
* Scalability.
* Cluster performance.

A well-designed shard key helps distribute workloads efficiently. A poorly designed shard key can create hotspots, uneven data distribution, and expensive cross-shard queries.

# 🗁 What Is a Shard Key?

A shard key is a field or compound field pattern selected when a collection is sharded.

Consider a `users` collection:

```javascript
{
  _id: ObjectId("..."),
  userId: 1001,
  name: "Alice",
  email: "alice@example.com",
  country: "Bangladesh",
  createdAt: ISODate("2026-01-15T10:00:00Z")
}
```

A possible shard key:

```javascript
{
  userId: 1
}
```

MongoDB uses `userId` to determine the document's position in the collection's shard-key space.

The shard key is not necessarily the document's `_id` field. You can choose another field or a combination of fields according to your application's access patterns.

# 🗁 How a Shard Key Works

MongoDB uses the shard key to partition collection data into chunks and distribute those chunks across shards.

Example:

```text
Shard Key: userId

+----------------------+----------+
| userId Range         | Shard    |
+----------------------+----------+
| 1 - 1000             | Shard A  |
| 1001 - 2000          | Shard B  |
| 2001 - 3000          | Shard C  |
+----------------------+----------+
```

The ranges are illustrative. MongoDB manages actual chunk boundaries and placement.

When a document is inserted, MongoDB evaluates its shard-key value and routes the operation to the shard responsible for that value.

When a query contains shard-key information, `mongos` uses it to identify the relevant shard or shards.

# 🗁 Shard Key Types

MongoDB supports several shard-key patterns.

The primary choices include:

* Ranged shard keys.
* Hashed shard keys.
* Compound ranged shard keys.
* Compound keys containing a hashed field.

# 🗁 Ranged Shard Key

A ranged shard key distributes documents according to the ordered values of the shard key.

Example:

```javascript
{
  userId: 1
}
```

The value `1` specifies ascending key order.

Example distribution:

```text
userId: 1 - 1000
       |
       v
    Shard A

userId: 1001 - 2000
       |
       v
    Shard B

userId: 2001 - 3000
       |
       v
    Shard C
```

### 🖆 Advantages

* Efficient for shard-key equality queries.
* Supports range-based queries.
* Can support useful sort patterns.
* Provides predictable ordering of shard-key ranges.

### 🖆 Disadvantages

* Sequential values can create hotspots.
* Uneven key distribution can create unbalanced chunks.
* Write-heavy workloads may concentrate on a limited part of the shard-key space.

### 🖆 Example Use Case

Consider an orders collection:

```javascript
{
  orderId: 1001,
  customerId: 501,
  total: 250,
  createdAt: new Date()
}
```

A ranged shard key might be:

```javascript
{
  customerId: 1
}
```

This can be useful when the application frequently queries orders by customer ID.

However, if most operations target a small number of customers, the workload may become uneven.

# 🗁 Hashed Shard Key

A hashed shard key uses a hash of the original field value to distribute documents across the shard-key space.

Example:

```javascript
{
  userId: "hashed"
}
```

MongoDB calculates a hash value for the shard-key field and uses that value for distribution.

Conceptually:

```text
Original Value
      |
      v
 Hash Function
      |
      v
 Hashed Value
      |
      v
Shard Distribution
```

### 🖆 Advantages

* Distributes sequential values more evenly across the key space.
* Can reduce hotspots caused by monotonically increasing values.
* Useful for workloads requiring relatively uniform distribution.

### 🖆 Disadvantages

* Range queries on the original field are less efficient.
* Range-based access patterns lose their natural ordering.
* Some queries may require multiple shards.
* Hashing does not guarantee perfectly balanced data or workload.

### 🖆 Example Use Case

Consider a users collection where `userId` increases sequentially:

```javascript
{
  userId: 1001,
  name: "Alice"
}
```

A hashed shard key:

```javascript
{
  userId: "hashed"
}
```

Can distribute sequential user IDs more evenly than a ranged shard key in many workloads.

However, a query such as:

```javascript
db.users.find({
  userId: {
    $gte: 1000,
    $lte: 2000
  }
});
```

cannot use the original numeric ordering as efficiently as a ranged shard key.

# 🗁 Compound Shard Key

A compound shard key consists of multiple fields.

Example:

```javascript
{
  country: 1,
  userId: 1
}
```

MongoDB considers the fields in their specified order when defining the shard-key space.

The field order is important.

For example:

```javascript
{
  country: 1,
  userId: 1
}
```

is different from:

```javascript
{
  userId: 1,
  country: 1
}
```

### 🖆 Advantages

* Combines multiple access patterns.
* Can improve distribution compared with a poorly chosen single field.
* Can provide useful query targeting when applications filter by the leading shard-key fields.
* Allows additional control over shard-key ordering.

### 🖆 Disadvantages

* More complex shard-key design.
* Queries that omit leading fields may target multiple shards.
* Poor field ordering can reduce query efficiency.
* Additional fields do not automatically guarantee better distribution.

### 🖆 Example

Consider an orders collection:

```javascript
{
  country: "BD",
  customerId: 501,
  orderId: 1001,
  total: 500
}
```

A compound shard key:

```javascript
{
  country: 1,
  customerId: 1
}
```

Queries that include both fields can be targeted effectively:

```javascript
db.orders.find({
  country: "BD",
  customerId: 501
});
```

A query filtering only by `customerId` may need to contact multiple shards because the leading `country` field is missing.

# 🗁 Compound Hashed Shard Key

MongoDB also supports compound shard keys that contain a hashed field.

Example:

```javascript
{
  region: 1,
  userId: "hashed"
}
```

This combines a ranged field with a hashed field.

It can be useful when an application needs to preserve a leading range-based partitioning dimension while distributing values of another field through hashing.

Important considerations:

* Only one hashed field is allowed in a shard-key pattern.
* The hashed field cannot be the first field when using this compound pattern.
* Hashed shard-key values have restrictions on supported BSON types and indexing behavior.
* Query routing depends on the fields included in the query.

# 🗁 Shard Key Cardinality

Cardinality describes the number of distinct values a field can contain.

For shard-key design, higher cardinality often provides more opportunities to divide data into smaller ranges.

Consider:

```text
country:
BD, US, UK, IN

userId:
1001, 1002, 1003, 1004, ...
```

The `country` field has relatively low cardinality.

The `userId` field has much higher cardinality.

A low-cardinality shard key may create a limited number of distinct key values and restrict how effectively MongoDB can distribute data.

However, cardinality alone does not determine shard-key quality.

You must also consider frequency distribution, write patterns, and query patterns.

# 🗁 Shard Key Distribution

A good shard key should distribute data and workload appropriately.

Consider two examples.

### 🖆 Poor Distribution

```javascript
{
  status: "active"
}
```

If most documents have the same status, this field has low cardinality and poor distribution potential.

Many documents may share the same shard-key value.

### 🖆 Better Distribution

```javascript
{
  userId: 1001
}
```

A high-cardinality field such as `userId` may provide more useful distribution opportunities.

However, if `userId` is monotonically increasing and the application uses range-based sharding, new writes may concentrate on the upper end of the key space.

A hashed strategy may be more suitable for that particular workload.

# 🗁 Monotonically Increasing Shard Keys

A monotonically increasing shard key continuously moves in one direction.

Examples:

* Auto-incrementing identifiers.
* Sequential timestamps.
* Increasing order numbers.
* Sequential event IDs.

Consider:

```javascript
{
  createdAt: new Date()
}
```

With a ranged shard key:

```javascript
{
  createdAt: 1
}
```

New documents generally have newer timestamps and are inserted into the latest range.

This can create a write hotspot.

```text
Shard A       Shard B       Shard C
Older Data    Older Data    New Data
                               |
                               v
                         Most New Writes
```

### 🖆 Solutions

Depending on application requirements, consider:

* Hashed sharding.
* Compound shard keys.
* A different high-cardinality field.
* A distribution strategy that spreads writes across the key space.

Do not choose a hashed key automatically. Evaluate the impact on range queries and sorting.

# 🗁 Shard Key Selection Criteria

Evaluate shard-key candidates using several important criteria.

### 🖆 Cardinality

Prefer fields with enough distinct values to support useful data distribution.

### 🖆 Frequency Distribution

Avoid fields where most documents share a small number of values.

A field may have high cardinality but still be heavily skewed.

### 🖆 Write Distribution

Consider where new inserts and updates will be routed.

Avoid concentrating most writes on one shard.

### 🖆 Query Patterns

Identify the fields most commonly used in application queries.

A useful shard key should support important query patterns.

### 🖆 Data Growth

Consider how the key behaves as the dataset grows.

A shard key that works well for one million documents may create problems at much larger scale.

### 🖆 Update Frequency

Changing a shard-key value is more complex than updating an ordinary field.

Prefer stable shard-key values when possible.

### 🖆 Uniqueness Requirements

Determine whether the application needs uniqueness across the entire collection.

A shard key's uniqueness properties must be understood separately from the application's business identifier requirements.

# 🗁 Shard Key and Query Targeting

The shard key directly influences how MongoDB routes queries.

### 🖆 Full Shard-Key Query

Consider this shard key:

```javascript
{
  country: 1,
  userId: 1
}
```

A query containing both fields:

```javascript
db.users.find({
  country: "BD",
  userId: 1001
});
```

provides complete shard-key information and can target the relevant shard.

### 🖆 Prefix Shard-Key Query

A query using the leading field:

```javascript
db.users.find({
  country: "BD"
});
```

can target the shards responsible for the relevant country range.

### 🖆 Missing Leading Field

A query using only the second field:

```javascript
db.users.find({
  userId: 1001
});
```

may require a scatter-gather operation because it does not provide the leading `country` field.

The exact targeting behavior depends on the shard-key pattern and query predicates.

# 🗁 Shard Key Index

MongoDB requires an appropriate index that supports the shard-key pattern.

For a new collection, the index can be created before sharding:

```javascript
db.users.createIndex({
  userId: 1
});
```

Then shard the collection:

```javascript
sh.shardCollection(
  "app.users",
  {
    userId: 1
  }
);
```

For a hashed shard key:

```javascript
sh.shardCollection(
  "app.users",
  {
    userId: "hashed"
  }
);
```

MongoDB creates or uses the required index according to the sharding operation and existing collection indexes.

Check indexes:

```javascript
db.users.getIndexes();
```

Important considerations:

* The shard-key index must support the shard-key pattern.
* Existing collection data and indexes can affect the sharding procedure.
* Unique-index restrictions apply to sharded collections.
* A shard-key index should be evaluated for application query patterns as well as sharding requirements.

# 🗁 Unique Shard Keys

A unique index enforces uniqueness for indexed values.

However, unique indexes on sharded collections have important restrictions.

For a ranged sharded collection, a unique index generally must contain the complete shard key as a prefix.

Example shard key:

```javascript
{
  country: 1,
  userId: 1
}
```

A compatible unique index:

```javascript
db.users.createIndex(
  {
    country: 1,
    userId: 1,
    email: 1
  },
  {
    unique: true
  }
);
```

An index on `email` alone generally cannot enforce cluster-wide uniqueness for this sharded collection.

Hashed indexes cannot be unique.

If the application requires global uniqueness for an identifier, design that requirement explicitly rather than assuming a unique index on an arbitrary field will enforce it across all shards.

# 🗁 Changing a Shard Key

Changing a shard key after sharding is a significant architectural operation.

MongoDB supports certain shard-key refinement and resharding operations.

### 🖆 Refine a Shard Key

Refining a shard key adds additional fields to the existing shard-key pattern.

Example:

Original shard key:

```javascript
{
  country: 1
}
```

Refined shard key:

```javascript
{
  country: 1,
  userId: 1
}
```

Refinement can provide more granular partitioning.

The additional fields extend the shard key rather than replacing its existing fields.

### 🖆 Resharding

Resharding redistributes a collection using a different shard-key pattern.

Example:

Original shard key:

```javascript
{
  userId: 1
}
```

New shard key:

```javascript
{
  userId: "hashed"
}
```

Resharding can be useful when the original key no longer meets application workload or distribution requirements.

However, it is an operationally significant process that requires planning for resource consumption, execution time, and application impact.

# 🗁 Analyzing Shard Key Candidates

Before choosing a shard key, analyze actual application behavior.

Consider this hypothetical workload:

| Query pattern | Frequency |
| --- | ---: |
| Find user by `userId` | Very high |
| Find users by `country` | Medium |
| Find user by `email` | High |
| Find users by `createdAt` range | Low |

Possible candidates:

| Candidate | Potential advantage | Potential limitation |
| --- | --- | --- |
| `userId` | High-cardinality lookups | Sequential values may cause hotspots with ranged sharding |
| `email` | Supports common identity lookups | Distribution and write patterns need evaluation |
| `country` | Useful for regional queries | Low cardinality |
| `createdAt` | Supports time-range access | Increasing timestamps can create hotspots |

A strong candidate is not selected by a single rule.

Evaluate the actual frequency and distribution of values, query routing, write concentration, and growth characteristics.

# 🗁 Best Practices

* Analyze application queries before selecting a shard key.
* Prefer sufficiently high-cardinality fields.
* Evaluate value frequency, not just the number of distinct values.
* Avoid low-cardinality shard keys.
* Watch for monotonically increasing ranged keys.
* Consider hashed sharding for workloads with sequential values.
* Use compound keys when they improve distribution and query targeting.
* Keep shard-key values stable.
* Understand unique-index restrictions.
* Test candidate shard keys using realistic workloads.
* Monitor chunk distribution and per-shard utilization.
* Plan refinement or resharding carefully.

# 🗁 Common Mistakes

**Choosing a shard key only because it is unique**

Uniqueness does not guarantee balanced distribution or efficient queries.

**Using a low-cardinality field**

A field with only a few distinct values can limit distribution opportunities.

**Ignoring sequential writes**

Monotonically increasing ranged shard keys can concentrate new writes.

**Selecting a shard key without analyzing queries**

A key that distributes data well may still cause expensive scatter-gather operations for important queries.

**Assuming hashed sharding solves every problem**

Hashed sharding can improve distribution but can make range-based queries less efficient.

**Ignoring unique-index restrictions**

A unique index on a non-shard-key field generally cannot enforce cluster-wide uniqueness across a sharded collection.

**Assuming shard-key changes are simple**

Refinement and resharding require operational planning.

# 🗁 Hands-on Practice

Use a development sharded cluster or MongoDB Atlas environment.

Create a sample collection:

```javascript
db.users.insertMany([
  {
    userId: 1001,
    country: "BD",
    name: "Alice"
  },
  {
    userId: 1002,
    country: "BD",
    name: "Bob"
  },
  {
    userId: 1003,
    country: "US",
    name: "Charlie"
  },
  {
    userId: 1004,
    country: "UK",
    name: "David"
  }
]);
```

Explore these tasks:

* Identify possible shard-key fields.
* Compare `country` and `userId` cardinality.
* Design a ranged shard key using `userId`.
* Design a hashed shard key using `userId`.
* Design a compound shard key using `country` and `userId`.
* Explain how each design affects query targeting.
* Identify potential write hotspots.
* Create an appropriate shard-key index.
* Shard a test collection.
* Inspect the sharded collection using `sh.status()`.
* Compare targeted and scatter-gather queries.
* Evaluate which key is most suitable for the sample workload.

# 🗁 Knowledge Check

* What is a MongoDB shard key?
* How does a shard key determine document distribution?
* What is the difference between ranged and hashed sharding?
* What is a compound shard key?
* What does cardinality mean?
* Why can a monotonically increasing ranged shard key cause a hotspot?
* How does shard-key order affect query targeting?
* What is a shard-key index?
* What restrictions apply to unique indexes on sharded collections?
* What is shard-key refinement?
* What is resharding?
* Why should application query patterns influence shard-key selection?

# 🗁 Key Takeaways

* A shard key determines how MongoDB distributes collection data across shards.
* Shard-key design directly affects scalability and query performance.
* Ranged keys preserve ordering and support range-based access.
* Hashed keys can distribute sequential values more evenly.
* Compound keys combine multiple fields and require careful ordering.
* Cardinality and frequency distribution influence data balance.
* Monotonically increasing ranged keys can create write hotspots.
* Queries containing shard-key information are easier to target.
* Unique-index restrictions must be considered in sharded collections.
* Shard-key refinement and resharding are important long-term design considerations.

# 🗁 Further Reading

* [MongoDB Shard Keys](https://www.mongodb.com/docs/manual/core/sharding-shard-key/)
* [Choosing a Shard Key](https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/)
* [Shard Key Specification](https://www.mongodb.com/docs/manual/reference/method/sh.shardCollection/)
* [Ranged Sharding](https://www.mongodb.com/docs/manual/core/ranged-sharding/)
* [Hashed Sharding](https://www.mongodb.com/docs/manual/core/hashed-sharding/)
* [Unique Indexes in Sharded Collections](https://www.mongodb.com/docs/manual/core/index-unique/#sharded-clusters-and-unique-indexes)
* [Refine a Shard Key](https://www.mongodb.com/docs/manual/core/sharding-refine-a-shard-key/)
* [Resharding](https://www.mongodb.com/docs/manual/core/resharding/)
