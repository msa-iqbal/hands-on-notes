# MongoDB Upsert Operations

Upsert is a MongoDB write operation that combines updating and inserting documents.

The word *upsert* comes from combining:

* **Update** — modify an existing document.
* **Insert** — create a new document when no matching document exists.

When an upsert operation runs:

* If a document matches the filter, MongoDB updates the matching document.
* If no document matches the filter, MongoDB creates a new document.

Upsert is useful for implementing create-or-update workflows without requiring separate read and write operations.

Common use cases include:

* Synchronizing external records.
* Creating or updating user profiles.
* Maintaining product information.
* Importing data from external systems.
* Updating application configuration.
* Processing webhook events.
* Maintaining statistics and counters.

# 🗁 Understanding Upsert

MongoDB supports upsert through the `upsert` option in update and replacement methods.

Example:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      name: "Alice",
      age: 26,
      active: true
    }
  },
  {
    upsert: true
  }
);
```

The operation searches for a document with the specified email.

**When a matching document exists:**

MongoDB updates its fields.

**When no matching document exists:**

MongoDB inserts a new document using the applicable equality filter fields and update expression.

# 🗁 Upsert Syntax

The general syntax is:

```javascript
db.collection.updateOne(
  filter,
  update,
  {
    upsert: true
  }
);
```

Upsert is supported by:

* `updateOne()`
* `updateMany()`
* `replaceOne()`
* `findOneAndUpdate()`
* `findOneAndReplace()`

The exact behavior and returned result depend on the selected method.

# 🗁 Preparing Sample Data

Create a sample collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    active: true
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    active: true
  }
]);
```

Inspect the collection:

```javascript
db.users.find();
```

The following examples use this collection.

# 🗁 Upsert with updateOne()

The `updateOne()` method updates one matching document or inserts a new document when no match exists.

Example:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      age: 26,
      active: false
    }
  },
  {
    upsert: true
  }
);
```

Alice already exists, so MongoDB updates her document.

Now execute an upsert for a new user:

```javascript
db.users.updateOne(
  {
    email: "charlie@example.com"
  },
  {
    $set: {
      name: "Charlie",
      age: 22,
      active: true
    }
  },
  {
    upsert: true
  }
);
```

No document matches Charlie's email, so MongoDB inserts a new document.

Inspect the collection:

```javascript
db.users.find();
```

The collection now contains Alice, Bob, and Charlie.

# 🗁 Understanding Upsert Results

MongoDB returns information about the write operation.

When an existing document is updated:

```javascript
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0,
  upsertedId: null
}
```

When a new document is inserted:

```javascript
{
  acknowledged: true,
  matchedCount: 0,
  modifiedCount: 0,
  upsertedCount: 1,
  upsertedId: ObjectId("...")
}
```

Important result properties:

| Property | Description |
| --- | --- |
| `acknowledged` | Indicates whether the write was acknowledged. |
| `matchedCount` | Number of documents matching the filter. |
| `modifiedCount` | Number of documents actually modified. |
| `upsertedCount` | Number of documents inserted through upsert. |
| `upsertedId` | Identifier assigned to the inserted document. |

An upsert that inserts a document does not increase `matchedCount` or `modifiedCount`. Instead, `upsertedCount` and `upsertedId` indicate the insertion.

# 🗁 How MongoDB Builds an Upserted Document

When an upsert does not find a matching document, MongoDB constructs a new document using:

* Applicable equality conditions from the filter.
* The update operators or replacement document.

Example:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com",
    accountType: "premium"
  },
  {
    $set: {
      name: "Alice",
      active: true
    }
  },
  {
    upsert: true
  }
);
```

If no document matches, the inserted document contains the applicable equality filter fields and the `$set` values.

Conceptually:

```javascript
{
  _id: ObjectId("..."),
  email: "alice@example.com",
  accountType: "premium",
  name: "Alice",
  active: true
}
```

MongoDB automatically generates `_id` if it is not supplied.

**Important:** Do not assume arbitrary query conditions become inserted fields.

For example:

```javascript
{
  age: {
    $gte: 18
  }
}
```

This is a range condition, not an equality assignment.

MongoDB does not use that condition as an `age` field value in the inserted document.

# 🗁 Using $set with Upsert

`$set` creates or modifies fields.

Example:

```javascript
db.products.updateOne(
  {
    sku: "LAP-100"
  },
  {
    $set: {
      name: "Laptop",
      price: 1200,
      stock: 25
    }
  },
  {
    upsert: true
  }
);
```

If the product exists, its specified fields are updated.

Otherwise, a new product document is inserted.

This is useful for maintaining product information from an external inventory system.

# 🗁 Understanding $setOnInsert

The `$setOnInsert` operator assigns values only when an upsert creates a new document.

Syntax:

```javascript
{
  $setOnInsert: {
    field: value
  }
}
```

Example:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      name: "Alice",
      active: true
    },
    $setOnInsert: {
      createdAt: new Date()
    }
  },
  {
    upsert: true
  }
);
```

When a matching user exists:

* `name` is updated.
* `active` is updated.
* `createdAt` remains unchanged.

When no matching user exists:

* A new user is inserted.
* `name` and `active` are assigned.
* `createdAt` is initialized.

This operator is especially useful for creation metadata.

**$set vs $setOnInsert**

| Operator | Existing Document | Newly Inserted Document |
| --- | --- | --- |
| `$set` | Applies | Applies |
| `$setOnInsert` | Does nothing | Applies |

# 🗁 Upsert with $inc

The `$inc` operator can be combined with upsert to maintain counters.

Example:

```javascript
db.pageViews.updateOne(
  {
    page: "/products"
  },
  {
    $inc: {
      views: 1
    }
  },
  {
    upsert: true
  }
);
```

If the page record exists, its view count increases by one.

If it does not exist, MongoDB creates a document with `views: 1`.

Conceptually:

```javascript
{
  _id: ObjectId("..."),
  page: "/products",
  views: 1
}
```

This pattern is useful for counters, statistics, and event aggregation.

# 🗁 Upsert with updateMany()

The `updateMany()` method can also use upsert.

Example:

```javascript
db.products.updateMany(
  {
    category: "electronics",
    status: "featured"
  },
  {
    $set: {
      promotionActive: true
    }
  },
  {
    upsert: true
  }
);
```

If matching documents exist, all matching documents are updated.

If no document matches, MongoDB inserts one document.

**Important:** `updateMany()` with upsert does not insert one document for every possible matching condition. It performs one insertion when the filter matches no documents.

# 🗁 Upsert with replaceOne()

The `replaceOne()` method can replace an existing document or insert a new document when no match exists.

Example:

```javascript
db.users.replaceOne(
  {
    email: "alice@example.com"
  },
  {
    name: "Alice",
    email: "alice@example.com",
    age: 26,
    active: true
  },
  {
    upsert: true
  }
);
```

When a matching document exists, the entire document is replaced.

When no document matches, the replacement document is inserted.

Fields not included in the replacement are removed from an existing document.

# 🗁 Upsert with findOneAndUpdate()

The `findOneAndUpdate()` method supports upsert and can return the inserted or updated document.

Example:

```javascript
db.users.findOneAndUpdate(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      name: "Alice",
      active: true
    },
    $setOnInsert: {
      createdAt: new Date()
    }
  },
  {
    upsert: true,
    returnDocument: "after"
  }
);
```

`returnDocument: "after"` requests the document after the operation.

This includes the newly inserted document when an upsert occurs.

The default return behavior is the document before the update.

# 🗁 Upsert with findOneAndReplace()

The `findOneAndReplace()` method combines replacement and upsert.

Example:

```javascript
db.users.findOneAndReplace(
  {
    email: "alice@example.com"
  },
  {
    name: "Alice",
    email: "alice@example.com",
    active: true
  },
  {
    upsert: true,
    returnDocument: "after"
  }
);
```

This replaces one matching document or inserts the replacement when no document matches.

# 🗁 Upsert and Unique Indexes

Unique indexes are important when implementing reliable upsert operations.

Consider an application where every user must have a unique email address.

Create a unique index:

```javascript
db.users.createIndex(
  {
    email: 1
  },
  {
    unique: true
  }
);
```

Now perform an upsert:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      name: "Alice",
      active: true
    }
  },
  {
    upsert: true
  }
);
```

The unique index ensures that two documents cannot have the same indexed email value.

**Why Unique Indexes Matter**

Imagine two application requests arrive simultaneously:

* Request A searches for `alice@example.com`.
* Request B searches for `alice@example.com`.
* Neither request initially finds a matching document.
* Both attempt to insert a new document.

Without a unique index, duplicate records may be created.

With a unique index, only one document can successfully claim the unique email value. The other operation may encounter a duplicate-key error.

Depending on the operation and concurrent changes, applications may need to handle error code `11000` and retry or retrieve the existing document.

A unique index is therefore an important part of enforcing business-level uniqueness.

# 🗁 Upsert and Concurrency

Upsert operations can participate in concurrent application requests.

MongoDB guarantees atomicity at the single-document level, but an upsert should not be treated as a replacement for a unique constraint.

Example:

```javascript
db.accounts.updateOne(
  {
    accountNumber: "ACC-1001"
  },
  {
    $set: {
      status: "active"
    }
  },
  {
    upsert: true
  }
);
```

If multiple requests attempt to create the same account simultaneously, a unique index on `accountNumber` protects the uniqueness requirement.

Example:

```javascript
db.accounts.createIndex(
  {
    accountNumber: 1
  },
  {
    unique: true
  }
);
```

**Important Considerations**

* Use unique indexes for fields that must be unique.
* Handle duplicate-key errors.
* Avoid assuming an upsert always succeeds without conflicts.
* Design retry behavior carefully.
* Make repeated requests safe when implementing synchronization workflows.

# 🗁 Upsert and Compound Unique Indexes

A compound unique index enforces uniqueness across a combination of fields.

Example:

```javascript
db.userProfiles.createIndex(
  {
    tenantId: 1,
    email: 1
  },
  {
    unique: true
  }
);
```

This allows the same email address to exist in different tenants while preventing duplicates within one tenant.

Upsert example:

```javascript
db.userProfiles.updateOne(
  {
    tenantId: "tenant-100",
    email: "alice@example.com"
  },
  {
    $set: {
      name: "Alice",
      active: true
    }
  },
  {
    upsert: true
  }
);
```

This pattern is useful in multi-tenant applications.

# 🗁 Upsert in Data Synchronization

Upsert is commonly used to synchronize data from external systems.

Consider an external service providing product information:

```javascript
const externalProducts = [
  {
    sku: "LAP-100",
    name: "Laptop",
    price: 1200
  },
  {
    sku: "MOB-200",
    name: "Smartphone",
    price: 800
  }
];
```

Each product can be synchronized using an upsert:

```javascript
externalProducts.forEach(product => {
  db.products.updateOne(
    {
      sku: product.sku
    },
    {
      $set: {
        name: product.name,
        price: product.price,
        syncedAt: new Date()
      },
      $setOnInsert: {
        createdAt: new Date()
      }
    },
    {
      upsert: true
    }
  );
});
```

This operation:

* Finds a product using its SKU.
* Updates existing product information.
* Inserts missing products.
* Preserves original creation metadata.
* Records the latest synchronization time.

For larger datasets, consider `bulkWrite()` to execute many upsert operations efficiently.

# 🗁 Bulk Upsert Operations

MongoDB supports upsert operations through bulk writes.

Example:

```javascript
db.products.bulkWrite(
  [
    {
      updateOne: {
        filter: {
          sku: "LAP-100"
        },
        update: {
          $set: {
            name: "Laptop",
            price: 1200
          },
          $setOnInsert: {
            createdAt: new Date()
          }
        },
        upsert: true
      }
    },
    {
      updateOne: {
        filter: {
          sku: "MOB-200"
        },
        update: {
          $set: {
            name: "Smartphone",
            price: 800
          },
          $setOnInsert: {
            createdAt: new Date()
          }
        },
        upsert: true
      }
    }
  ]
);
```

Bulk operations reduce the overhead of issuing many individual database commands.

Important characteristics:

* Multiple write operations can be submitted together.
* Individual update operations can have their own upsert settings.
* Ordered bulk writes stop processing after an error.
* Unordered bulk writes continue attempting remaining operations.
* Bulk writes are not automatically atomic as a group.

Use transactions when the entire group must succeed or fail together.

# 🗁 Upsert with Node.js Driver

The MongoDB Node.js driver supports upsert through its CRUD methods.

**Basic Upsert**

```javascript
const result = await db
  .collection("users")
  .updateOne(
    {
      email: "alice@example.com"
    },
    {
      $set: {
        name: "Alice",
        active: true
      }
    },
    {
      upsert: true
    }
  );

console.log({
  matchedCount: result.matchedCount,
  modifiedCount: result.modifiedCount,
  upsertedCount: result.upsertedCount,
  upsertedId: result.upsertedId
});
```

**Upsert with Creation Metadata**

```javascript
const result = await db
  .collection("users")
  .updateOne(
    {
      email: "alice@example.com"
    },
    {
      $set: {
        name: "Alice",
        active: true,
        updatedAt: new Date()
      },
      $setOnInsert: {
        createdAt: new Date()
      }
    },
    {
      upsert: true
    }
  );
```

**Upsert with Duplicate-Key Handling**

```javascript
try {
  const result = await db
    .collection("users")
    .updateOne(
      {
        email: "alice@example.com"
      },
      {
        $set: {
          name: "Alice",
          active: true
        }
      },
      {
        upsert: true
      }
    );

  console.log(result);
} catch (error) {
  if (error.code === 11000) {
    console.error("Duplicate key detected");
  } else {
    throw error;
  }
}
```

For a production synchronization workflow, duplicate-key handling may need a controlled retry or a follow-up read, depending on the application's consistency requirements.

# 🗁 Common Upsert Mistakes

**Forgetting upsert: true**

Without the option, MongoDB updates matching documents but does not insert a document when no match exists.

**Using a Non-Unique Filter for Business Identity**

If a filter does not uniquely identify a record, `updateOne()` may update an unintended matching document.

Use a unique identifier or an appropriate unique compound index.

**Assuming All Filter Conditions Become Inserted Fields**

Only applicable equality conditions contribute to constructing an upserted document.

Range and other query expressions are not automatically copied as document values.

**Resetting Creation Metadata**

Using `$set` for `createdAt` overwrites the original timestamp on every update.

Use `$setOnInsert` for fields that should be initialized only when inserting.

**Ignoring Duplicate-Key Errors**

Concurrent upsert requests can encounter duplicate-key errors when a unique index is involved.

Applications should handle these errors according to their retry and synchronization strategy.

**Confusing updateMany() with Multiple Insertions**

An `updateMany()` upsert inserts one document if nothing matches. It does not create a separate document for every possible match.

**Using replaceOne() When Partial Updates Are Intended**

`replaceOne()` replaces the entire document. Use `updateOne()` with update operators when existing fields should be preserved.

**Assuming Bulk Upserts Are Atomic**

A bulk operation can partially succeed. Use transactions when group-level atomicity is required.

# 🗁 Upsert Best Practices

* Use upsert for create-or-update workflows.
* Use stable identifiers in upsert filters.
* Create unique indexes for business-level uniqueness.
* Use `$set` for values that should be updated on every operation.
* Use `$setOnInsert` for creation-only metadata.
* Check `upsertedCount` and `upsertedId`.
* Handle duplicate-key errors.
* Use compound unique indexes for multi-tenant identity.
* Use `bulkWrite()` for large synchronization workloads.
* Design retry behavior for concurrent requests.
* Prefer partial updates over replacement when existing fields must be preserved.
* Use transactions when multiple writes must be atomic together.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.products.insertMany([
  {
    sku: "LAP-100",
    name: "Laptop",
    price: 1000,
    stock: 10
  },
  {
    sku: "MOB-200",
    name: "Smartphone",
    price: 700,
    stock: 20
  }
]);
```

**Exercise: Basic Upsert**

* Update the price of `LAP-100` using upsert.
* Upsert a new product with SKU `TAB-300`.
* Inspect the collection.
* Compare the results when `upsert` is enabled and disabled.

**Exercise: Creation Metadata**

* Add a `createdAt` field using `$setOnInsert`.
* Add an `updatedAt` field using `$set`.
* Execute the same upsert multiple times.
* Verify that `createdAt` remains unchanged.

**Exercise: Numeric Upsert**

* Create a page-view counter using `$inc`.
* Execute the upsert repeatedly.
* Verify that the counter increases.
* Inspect the initial inserted document.

**Exercise: Unique Indexes**

* Create a unique index on `sku`.
* Perform an upsert using an existing SKU.
* Attempt concurrent insert-like upserts.
* Investigate duplicate-key errors.
* Explain how the unique index protects data integrity.

**Exercise: Compound Unique Indexes**

* Create a collection for multi-tenant user profiles.
* Create a unique index on `tenantId` and `email`.
* Upsert the same email in two different tenants.
* Attempt to insert a duplicate email within one tenant.

**Exercise: Bulk Upsert**

* Prepare an array of external product records.
* Convert each record into a bulk update operation.
* Enable upsert for every operation.
* Execute the bulk write.
* Inspect the result counts.

**Exercise: Backend Synchronization API**

Build an endpoint that:

* Receives product information from an external service.
* Validates each product SKU.
* Uses upsert to synchronize records.
* Preserves `createdAt`.
* Updates `updatedAt`.
* Enforces unique SKUs.
* Handles duplicate-key errors.
* Returns synchronization results.

# 🗁 Knowledge Check

* What does upsert mean?
* What happens when an upsert finds a matching document?
* What happens when no document matches?
* Which MongoDB methods support upsert?
* What is the purpose of `upsert: true`?
* How does MongoDB construct an inserted upsert document?
* Which filter conditions can contribute to the inserted document?
* What does `$setOnInsert` do?
* What is the difference between `$set` and `$setOnInsert`?
* How can `$inc` be used with upsert?
* Can `updateMany()` insert multiple documents through one upsert operation?
* How does `replaceOne()` behave when upsert is enabled?
* How can `findOneAndUpdate()` return the inserted document?
* Why are unique indexes important for concurrent upserts?
* What is a duplicate-key error?
* How can compound unique indexes support multi-tenant applications?
* How can upsert simplify data synchronization?
* What is the purpose of bulk upsert operations?
* Are bulk writes atomic as a group?
* When should transactions be used?

# 🗁 Key Takeaways

* Upsert combines update and insert behavior.
* `upsert: true` inserts a document when no document matches.
* Existing documents are updated according to the selected update expression.
* New documents are constructed from applicable equality filter conditions and update instructions.
* `$set` updates values on both existing and newly inserted documents.
* `$setOnInsert` initializes values only for newly inserted documents.
* `upsertedCount` and `upsertedId` identify successful upsert insertions.
* Unique indexes protect business-level uniqueness during concurrent operations.
* Bulk writes support efficient synchronization of multiple records.
* Upsert is especially useful for external data synchronization and create-or-update application workflows.

# 🗁 Further Reading

* Update Documents: <https://www.mongodb.com/docs/manual/tutorial/update-documents/>
* `updateOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.updateOne/>
* `updateMany()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.updateMany/>
* `replaceOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.replaceOne/>
* `findOneAndUpdate()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndUpdate/>
* `$setOnInsert`: <https://www.mongodb.com/docs/manual/reference/operator/update/setOnInsert/>
* Unique Indexes: <https://www.mongodb.com/docs/manual/core/index-unique/>
* Bulk Write Operations: <https://www.mongodb.com/docs/manual/core/bulk-write-operations/>
* Node.js Driver Update Documents: <https://www.mongodb.com/docs/drivers/node/current/crud/update/>
