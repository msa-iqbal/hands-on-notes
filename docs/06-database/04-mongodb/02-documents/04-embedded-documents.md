# Embedded Documents in MongoDB

Embedded documents are documents stored inside other documents as field values. They allow MongoDB to represent related data in a hierarchical structure.

Unlike relational databases, where related information is commonly stored in separate tables and connected through foreign keys, MongoDB can store related information together in a single document.

Embedding is one of the most important MongoDB data modeling techniques because it directly influences query performance, update operations, document growth, and data consistency.

# 🗁 What Are Embedded Documents?

An embedded document is a nested BSON document stored inside another BSON document.

Example:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Alice",
  email: "alice@example.com",
  address: {
    street: "123 Main Road",
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

In this example:

* The outer document represents a user.
* The `address` field contains an embedded document.
* The embedded document contains `street`, `city`, and `country` fields.

The complete user record is stored as one MongoDB document.

# 🗁 Embedded Documents vs Relational Tables

Consider a relational database with two tables:

**users**

| id | name | email |
|---|---|---|
| 1 | Alice | <alice@example.com> |

**addresses**

| id | user_id | city | country |
|---|---|---|---|
| 10 | 1 | Dhaka | Bangladesh |

The relationship is established through `user_id`.

In MongoDB, the same information can be represented using an embedded document:

```javascript
{
  _id: 1,
  name: "Alice",
  email: "alice@example.com",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

The related information is stored together, so retrieving the user and address does not require a separate collection lookup.

# 🗁 Creating Documents with Embedded Documents

You can insert a document containing nested documents using `insertOne()`.

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  profile: {
    firstName: "Alice",
    lastName: "Smith",
    age: 25
  },
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
});
```

The `profile` and `address` fields are embedded documents.

Insert multiple documents:

```javascript
db.users.insertMany([
  {
    name: "Bob",
    address: {
      city: "Chattogram",
      country: "Bangladesh"
    }
  },
  {
    name: "Charlie",
    address: {
      city: "Sylhet",
      country: "Bangladesh"
    }
  }
]);
```

# 🗁 Accessing Embedded Fields

MongoDB uses dot notation to access nested fields.

Syntax:

```javascript
"parentField.childField"
```

Example document:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

**Find users by city**

```javascript
db.users.find({
  "address.city": "Dhaka"
});
```

**Find users by country**

```javascript
db.users.find({
  "address.country": "Bangladesh"
});
```

**Find users by multiple embedded fields**

```javascript
db.users.find({
  "address.city": "Dhaka",
  "address.country": "Bangladesh"
});
```

Both conditions must match the same document.

**Project specific embedded fields**

```javascript
db.users.find(
  {},
  {
    name: 1,
    "address.city": 1,
    _id: 0
  }
);
```

Projection allows applications to retrieve only the required fields.

# 🗁 Updating Embedded Documents

MongoDB supports updating individual nested fields using dot notation.

**Update one embedded field**

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "address.city": "Gazipur"
    }
  }
);
```

Only the `city` field is modified.

**Update multiple embedded fields**

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "address.city": "Gazipur",
      "address.country": "Bangladesh"
    }
  }
);
```

**Replace the entire embedded document**

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      address: {
        city: "Dhaka",
        country: "Bangladesh"
      }
    }
  }
);
```

This replaces the previous value of the `address` field. Any existing nested fields not included in the replacement document are removed.

Use dot notation when you only want to change specific nested fields.

# 🗁 Removing Embedded Fields

Use `$unset` with dot notation to remove an individual embedded field.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $unset: {
      "address.street": ""
    }
  }
);
```

The `street` field is removed while the other address fields remain.

Remove the entire embedded document:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $unset: {
      address: ""
    }
  }
);
```

# 🗁 Arrays of Embedded Documents

MongoDB also supports arrays containing embedded documents.

Example:

```javascript
{
  _id: 1,
  name: "Alice",
  addresses: [
    {
      type: "home",
      city: "Dhaka",
      country: "Bangladesh"
    },
    {
      type: "office",
      city: "Gazipur",
      country: "Bangladesh"
    }
  ]
}
```

The `addresses` field contains an array of embedded documents.

This is useful when an entity has multiple related records that are commonly accessed together.

**Find users with an address in Dhaka**

```javascript
db.users.find({
  "addresses.city": "Dhaka"
});
```

**Find users with a home address in Dhaka**

```javascript
db.users.find({
  addresses: {
    $elemMatch: {
      type: "home",
      city: "Dhaka"
    }
  }
});
```

`$elemMatch` ensures that both conditions match the same array element.

Without `$elemMatch`, separate dot-notation conditions can match different elements of the same array.

**Find users with multiple address types**

```javascript
db.users.find({
  "addresses.type": {
    $in: ["home", "office"]
  }
});
```

# 🗁 Updating an Embedded Document Inside an Array

MongoDB provides positional operators for updating elements inside arrays.

**Update the first matching array element**

```javascript
db.users.updateOne(
  {
    _id: 1,
    "addresses.type": "home"
  },
  {
    $set: {
      "addresses.$.city": "Gazipur"
    }
  }
);
```

The positional `$` operator updates the first array element matched by the query.

**Update all matching array elements**

```javascript
db.users.updateMany(
  {
    "addresses.country": "Bangladesh"
  },
  {
    $set: {
      "addresses.$[address].country": "BD"
    }
  },
  {
    arrayFilters: [
      {
        "address.country": "Bangladesh"
      }
    ]
  }
);
```

The filtered positional operator `$[address]` updates every array element matching its corresponding `arrayFilters` condition.

**Update every array element**

```javascript
db.users.updateOne(
  {
    _id: 1
  },
  {
    $set: {
      "addresses.$[].country": "Bangladesh"
    }
  }
);
```

The `$[]` operator applies the update to all elements in the specified array.

# 🗁 Embedding Related Data

Embedding is particularly useful when related information is:

* Frequently accessed together.
* Owned by a parent entity.
* Relatively small.
* Bounded in size.
* Updated together.
* Not independently queried or managed very often.

Consider an e-commerce order:

```javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  customerId: ObjectId("65b123456789abcdef123456"),
  orderNumber: "ORD-1001",
  orderDate: new Date(),
  items: [
    {
      productId: ObjectId("65c123456789abcdef123456"),
      name: "Keyboard",
      quantity: 1,
      unitPrice: 1500
    },
    {
      productId: ObjectId("65d123456789abcdef123456"),
      name: "Mouse",
      quantity: 2,
      unitPrice: 750
    }
  ],
  shippingAddress: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  status: "pending"
}
```

This model embeds:

* Order items.
* Product name and price snapshots.
* Shipping address.

An order can be retrieved with its items and shipping information using one document read.

Notice that `productId` still refers to the original product document. Embedding selected product details does not prevent the application from maintaining references to other collections.

# 🗁 Benefits of Embedded Documents

**Fewer database operations**

Related information can be retrieved through a single document query.

**Efficient reads**

Applications do not need to combine multiple collection results for common access patterns.

**Atomic updates**

MongoDB guarantees atomicity for writes to a single document, including updates to embedded fields and arrays.

For example, updating an order's status and one of its embedded item values within the same document can be performed atomically in one update operation.

**Natural hierarchical structure**

Nested documents represent real-world relationships in a straightforward way.

**Simpler application queries**

Applications can often retrieve complete related data without performing additional lookups.

# 🗁 Limitations of Embedded Documents

Embedding is not appropriate for every relationship.

**Document growth**

Embedded arrays and nested documents increase the size of their parent document.

MongoDB limits BSON documents to 16 MiB.

**Unbounded arrays**

An array that continuously grows can create oversized documents and expensive updates.

For example, storing every activity event for a user in one document is usually a poor design.

**Data duplication**

Embedding the same information in many documents can create duplicated data.

If duplicated information changes, multiple documents may need updates.

**Independent access**

If related data needs to be queried, updated, or managed independently, embedding may not be the best choice.

**Write contention**

Frequently updated fields within the same document can create contention when many operations target that document.

# 🗁 Embedding vs Referencing

MongoDB supports two primary ways to represent relationships:

* Embedding: store related data inside the parent document.
* Referencing: store an identifier that points to another document.

Consider a user and their profile.

**Embedded model**

```javascript
{
  _id: 1,
  name: "Alice",
  profile: {
    bio: "Software Engineer",
    location: "Dhaka"
  }
}
```

**Referenced model**

User document:

```javascript
{
  _id: 1,
  name: "Alice",
  profileId: 101
}
```

Profile document:

```javascript
{
  _id: 101,
  bio: "Software Engineer",
  location: "Dhaka"
}
```

The embedded model stores both pieces of information together.

The referenced model stores them separately and connects them through an identifier.

| Consideration | Embedding | Referencing |
| --- | --- | --- |
| Data location | Same document | Separate documents |
| Common reads | Often simpler | May require additional queries |
| Single-document atomicity | Supported | Does not cover both documents automatically |
| Data duplication | Possible | Usually less duplication |
| Independent updates | Less independent | More independent |
| Unbounded relationships | Usually unsuitable | Often preferable |
| Document growth | Increases parent size | Keeps documents separate |

Neither approach is universally better. Choose based on how the application reads, writes, and manages the data.

# 🗁 When to Embed and When to Reference

**Prefer embedding when:**

* Related data is usually retrieved with its parent.
* The relationship is one-to-one or a bounded one-to-few relationship.
* The embedded data belongs to the parent.
* The data is updated together.
* The embedded structure has predictable growth.

Example:

```javascript
{
  name: "Alice",
  preferences: {
    theme: "dark",
    language: "en"
  }
}
```

**Prefer referencing when:**

* Related data is large or unbounded.
* Related records are frequently accessed independently.
* The relationship is many-to-many.
* Multiple parent documents share the same data.
* The related data changes independently.
* Embedding would create excessive document growth.

Example:

User document:

```javascript
{
  _id: 1,
  name: "Alice"
}
```

Order documents:

```javascript
{
  _id: 101,
  userId: 1,
  total: 2500
}
```

```javascript
{
  _id: 102,
  userId: 1,
  total: 4200
}
```

A user can have many orders without storing every order inside one user document.

# 🗁 Querying Referenced Data

Referenced documents can be retrieved using separate queries or MongoDB's `$lookup` aggregation stage.

**Retrieve a user**

```javascript
db.users.findOne({
  _id: 1
});
```

**Retrieve the user's orders**

```javascript
db.orders.find({
  userId: 1
});
```

**Combine users and orders using `$lookup`**

```javascript
db.users.aggregate([
  {
    $match: {
      _id: 1
    }
  },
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

The `$lookup` stage performs a left outer join between collections.

Referencing does not require `$lookup` in every application. Separate queries may be more appropriate depending on the access pattern.

# 🗁 Single-Document Atomicity

MongoDB guarantees that a write operation affecting a single document is atomic.

This includes changes to:

* Top-level fields.
* Embedded documents.
* Embedded arrays.

Example:

```javascript
db.orders.updateOne(
  {
    _id: 101
  },
  {
    $set: {
      status: "confirmed",
      "shippingAddress.city": "Dhaka"
    }
  }
);
```

Both field changes are applied atomically to the same document.

Other operations do not observe a partially applied version of this single-document update.

However, a write affecting multiple documents is not automatically atomic as a whole. Multi-document transactions are available when operations need transactional guarantees across multiple documents.

This is one reason document modeling matters: keeping data that must change together in one document can simplify consistency requirements.

# 🗁 Practical Example: E-Commerce Order

Consider a simple e-commerce application.

An order contains:

* Customer information.
* Products.
* Quantities.
* Prices.
* Shipping address.
* Payment status.

A practical order document might look like this:

```javascript
{
  _id: ObjectId(),
  orderNumber: "ORD-1001",

  customer: {
    customerId: ObjectId(),
    name: "Alice",
    email: "alice@example.com"
  },

  items: [
    {
      productId: ObjectId(),
      name: "Keyboard",
      quantity: 1,
      unitPrice: 1500
    },
    {
      productId: ObjectId(),
      name: "Mouse",
      quantity: 2,
      unitPrice: 750
    }
  ],

  shippingAddress: {
    street: "123 Main Road",
    city: "Dhaka",
    country: "Bangladesh"
  },

  payment: {
    method: "card",
    status: "paid"
  },

  orderStatus: "confirmed",
  createdAt: new Date()
}
```

This model uses a combination of embedding and referencing:

* Customer details are embedded as a snapshot.
* Product identifiers reference product records.
* Product names and prices are embedded as order-time snapshots.
* Order items are embedded because they belong to the order.
* Shipping and payment details are embedded because they are closely associated with the order.

Storing product names and prices in an order preserves historical order information even if the original product changes later.

# 🗁 Practical Exercises

**Exercise: Create a User with Embedded Documents**

Create a `users` collection.

Insert a user containing:

* Name.
* Email.
* Profile information.
* Address information.
* Preferences.

**Exercise: Query Embedded Fields**

Write queries to:

* Find users by city.
* Find users by country.
* Find users by preferred theme.
* Project only the user's name and city.

**Exercise: Update Embedded Documents**

Perform the following operations:

* Change a user's city.
* Update the user's preferred theme.
* Add a field to the profile.
* Remove an individual address field.
* Replace the entire preferences document.

**Exercise: Work with Arrays of Embedded Documents**

Create a user with multiple addresses.

Write queries to:

* Find users with a home address in Dhaka.
* Find users with an office address in Gazipur.
* Update the first matching address.
* Update all matching addresses using `arrayFilters`.

**Exercise: Design an Order Document**

Design an order document containing:

* Customer information.
* Multiple products.
* Shipping address.
* Payment information.
* Order status.

Identify which fields should be embedded and which should reference other collections.

**Exercise: Compare Embedding and Referencing**

Design two versions of a user-and-orders model:

* One using embedded orders.
* One using referenced orders.

Compare their document sizes, query patterns, and update requirements.

# 🗁 Knowledge Check

* What is an embedded document?
* How does MongoDB represent nested documents?
* What is dot notation?
* How can you update a nested field without replacing its parent document?
* What is the difference between `$`, `$[]`, and `$[identifier]`?
* Why is `$elemMatch` useful when querying arrays of embedded documents?
* What are the benefits of embedding?
* What problems can unbounded arrays create?
* When should related data be referenced instead of embedded?
* How does embedding support single-document atomicity?
* Does embedding guarantee atomicity across multiple documents?
* Why might an order contain product information even when products are stored separately?

# 🗁 Key Takeaways

* Embedded documents store nested BSON documents inside parent documents.
* Dot notation is used to query, project, update, and remove nested fields.
* Arrays can contain multiple embedded documents.
* `$elemMatch` ensures multiple conditions match the same array element.
* Positional update operators support targeted array modifications.
* Embedding improves common read patterns and enables single-document atomic updates.
* Excessive document growth and unbounded arrays are important design concerns.
* Referencing is preferable for many independently managed or unbounded relationships.
* MongoDB schema design often combines embedding and referencing.

# 🗁 Further Reading

* Embedded Data Models: <https://www.mongodb.com/docs/manual/data-modeling/embedding/>
* Referenced Data Models: <https://www.mongodb.com/docs/manual/data-modeling/referencing/>
* Dot Notation: <https://www.mongodb.com/docs/manual/core/document/>
* `$elemMatch`: <https://www.mongodb.com/docs/manual/reference/operator/query/elemMatch/>
* Positional `$` Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional/>
* Filtered Positional Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional-filtered/>
* `$lookup`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/>
* Atomicity and Transactions: <https://www.mongodb.com/docs/manual/core/write-operations-atomicity/>
