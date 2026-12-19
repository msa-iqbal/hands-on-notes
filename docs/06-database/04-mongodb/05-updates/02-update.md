# MongoDB Update Documents

Updating documents is the process of modifying existing records in a MongoDB collection.

MongoDB provides several methods for updating documents:

* `updateOne()` — updates a single matching document.
* `updateMany()` — updates all matching documents.
* `replaceOne()` — replaces an entire document.
* `findOneAndUpdate()` — updates a document and returns a document according to the requested return behavior.

Update operations are essential for implementing application features such as:

* Editing user profiles.
* Updating product prices.
* Changing account statuses.
* Modifying order information.
* Updating inventory.
* Managing application settings.

# 🗁 Understanding Update Operations

MongoDB update methods generally accept:

* A filter that identifies the target documents.
* An update expression that specifies the changes.
* Optional settings that control update behavior.

Basic syntax:

```javascript
db.collection.updateOne(
  filter,
  update,
  options
);
```

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      age: 26
    }
  }
);
```

This operation finds one matching user and changes the `age` field to `26`.

# 🗁 Preparing Sample Data

Create a sample collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    city: "Dhaka",
    active: true,
    salary: 60000
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    city: "Sylhet",
    active: true,
    salary: 45000
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22,
    city: "Dhaka",
    active: false,
    salary: 35000
  }
]);
```

Inspect the documents:

```javascript
db.users.find();
```

The following examples use this collection.

# 🗁 updateOne()

The `updateOne()` method updates the first document matching the specified filter.

Syntax:

```javascript
db.collection.updateOne(
  filter,
  update,
  options
);
```

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      age: 26
    }
  }
);
```

Alice's age is changed to `26`.

Example result:

```javascript
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0,
  upsertedId: null
}
```

Important result properties:

| Property | Description |
| --- | --- |
| `acknowledged` | Indicates whether the write was acknowledged. |
| `matchedCount` | Number of documents matching the filter. |
| `modifiedCount` | Number of documents actually modified. |
| `upsertedCount` | Number of documents inserted through upsert. |
| `upsertedId` | Identifier of the inserted document, when applicable. |

`updateOne()` modifies at most one matching document.

When multiple documents match, do not assume which one is selected unless the operation explicitly defines an appropriate selection strategy.

For deterministic selection, use a unique filter or `findOneAndUpdate()` with a sort option where supported.

# 🗁 updateMany()

The `updateMany()` method updates every document matching the specified filter.

Syntax:

```javascript
db.collection.updateMany(
  filter,
  update,
  options
);
```

Example:

```javascript
db.users.updateMany(
  {
    city: "Dhaka"
  },
  {
    $set: {
      country: "Bangladesh"
    }
  }
);
```

This updates every user whose city is Dhaka.

Another example:

```javascript
db.users.updateMany(
  {
    active: true
  },
  {
    $set: {
      verified: true
    }
  }
);
```

Every active user receives a `verified` field with the value `true`.

Important characteristics:

* All matching documents are updated.
* Documents are modified individually.
* The operation is not atomic across the entire set of documents.
* Other operations can observe the individual document updates.
* If an error occurs, some matching documents may already have been updated.

# 🗁 Understanding $set

The `$set` update operator creates a field or changes its existing value.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      age: 27,
      city: "Chittagong"
    }
  }
);
```

This updates `age` and `city`.

If a field does not exist, `$set` creates it.

You can also update nested document fields using dot notation:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "address.city": "Dhaka",
      "address.country": "Bangladesh"
    }
  }
);
```

Dot notation modifies specific nested fields without replacing the entire embedded document.

# 🗁 Understanding $unset

The `$unset` operator removes a field from a document.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $unset: {
      temporaryField: ""
    }
  }
);
```

The `temporaryField` field is removed.

The value assigned to `$unset` does not determine the removed value. An empty string, `1`, or another value can be used.

Remove multiple fields:

```javascript
db.users.updateMany(
  {
    active: false
  },
  {
    $unset: {
      temporaryField: "",
      oldStatus: ""
    }
  }
);
```

# 🗁 Understanding $inc

The `$inc` operator increases or decreases a numeric field by a specified amount.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $inc: {
      age: 1
    }
  }
);
```

This increases Alice's age by one.

Decrease a value:

```javascript
db.users.updateOne(
  {
    name: "Bob"
  },
  {
    $inc: {
      salary: -5000
    }
  }
);
```

Increase multiple fields:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $inc: {
      age: 1,
      salary: 5000
    }
  }
);
```

`$inc` is useful for counters, inventory quantities, scores, and account-related numeric values.

If the target field does not exist, `$inc` creates it with the specified value.

The field must contain a numeric BSON value or be absent.

# 🗁 Understanding $mul

The `$mul` operator multiplies a numeric field by a specified value.

Example:

```javascript
db.products.updateOne(
  {
    name: "Laptop"
  },
  {
    $mul: {
      price: 1.10
    }
  }
);
```

This increases the price by 10%.

If the field does not exist, `$mul` creates it with a value of zero.

# 🗁 Understanding $rename

The `$rename` operator changes a field name.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $rename: {
      city: "location"
    }
  }
);
```

The `city` field is renamed to `location`.

Rename multiple fields:

```javascript
db.users.updateMany(
  {},
  {
    $rename: {
      oldEmail: "email",
      oldPhone: "phone"
    }
  }
);
```

Important characteristics:

* The old field name is removed.
* The field value is preserved under the new name.
* If the source field does not exist, no new field is created.
* Renaming a nested field requires appropriate dot notation.

# 🗁 Understanding $min and $max

These operators compare an existing numeric or BSON value with a specified value.

**$min**

Updates a field only when the specified value is less than its current value.

```javascript
db.products.updateOne(
  {
    name: "Laptop"
  },
  {
    $min: {
      lowestPrice: 1000
    }
  }
);
```

If `lowestPrice` is greater than `1000`, it becomes `1000`.

**$max**

Updates a field only when the specified value is greater than its current value.

```javascript
db.products.updateOne(
  {
    name: "Laptop"
  },
  {
    $max: {
      highestPrice: 1500
    }
  }
);
```

If `highestPrice` is less than `1500`, it becomes `1500`.

Both operators can also create the field when it does not exist.

# 🗁 Updating Nested Documents

MongoDB supports updates to embedded document fields.

Consider:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
    postalCode: "1207"
  }
}
```

Update only the city:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "address.city": "Chittagong"
    }
  }
);
```

The other address fields remain unchanged.

**Important: Avoid Replacing the Entire Embedded Document Accidentally**

Consider:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      address: {
        city: "Chittagong"
      }
    }
  }
);
```

This replaces the entire `address` value with a new embedded document.

The previous `country` and `postalCode` fields are removed.

Use dot notation when you intend to update only individual nested fields.

# 🗁 Updating Array Fields

MongoDB supports several ways to update array values.

**Replacing an Entire Array**

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      skills: [
        "JavaScript",
        "Node.js",
        "MongoDB"
      ]
    }
  }
);
```

This replaces the existing `skills` array.

**Updating an Array Element by Position**

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "skills.0": "TypeScript"
    }
  }
);
```

Array indexes begin at zero.

This changes the first array element.

**Updating an Array Element Using the Positional Operator**

```javascript
db.students.updateOne(
  {
    name: "Alice",
    "scores.subject": "Math"
  },
  {
    $set: {
      "scores.$.score": 95
    }
  }
);
```

The positional `$` operator updates the first array element matching the array condition in the query.

**Updating All Array Elements**

```javascript
db.students.updateMany(
  {},
  {
    $inc: {
      "scores.$[].score": 5
    }
  }
);
```

The `$[]` operator applies the update to every element in the specified array.

**Updating Array Elements Matching a Condition**

```javascript
db.students.updateMany(
  {},
  {
    $set: {
      "scores.$[item].passed": true
    }
  },
  {
    arrayFilters: [
      {
        "item.score": {
          $gte: 50
        }
      }
    ]
  }
);
```

The filtered positional operator `$[item]` updates all array elements matching the corresponding `arrayFilters` condition.

# 🗁 replaceOne()

The `replaceOne()` method replaces an entire matching document with a new document.

Syntax:

```javascript
db.collection.replaceOne(
  filter,
  replacement,
  options
);
```

Example:

```javascript
db.users.replaceOne(
  {
    name: "Alice"
  },
  {
    name: "Alice",
    email: "alice@example.com",
    age: 26,
    active: true
  }
);
```

The existing document is replaced with the supplied document.

Important characteristics:

* Existing fields not included in the replacement are removed.
* The replacement must be a document, not an update-operator expression.
* The existing `_id` is preserved when omitted from the replacement.
* A replacement cannot change the existing `_id`.
* `replaceOne()` modifies at most one matching document.

**updateOne() vs replaceOne()**

| Feature | updateOne() | replaceOne() |
| --- | --- | --- |
| Purpose | Modify selected fields | Replace entire document |
| Update operators | Supported | Not supported |
| Existing unspecified fields | Preserved | Removed |
| Number of documents | At most one | At most one |

# 🗁 findOneAndUpdate()

The `findOneAndUpdate()` method finds one matching document, updates it, and returns a document according to the requested return behavior.

Syntax:

```javascript
db.collection.findOneAndUpdate(
  filter,
  update,
  options
);
```

Example:

```javascript
db.users.findOneAndUpdate(
  {
    name: "Alice"
  },
  {
    $set: {
      active: false
    }
  },
  {
    returnDocument: "after"
  }
);
```

`returnDocument: "after"` requests the document after the update.

To return the original document:

```javascript
db.users.findOneAndUpdate(
  {
    name: "Alice"
  },
  {
    $set: {
      active: true
    }
  },
  {
    returnDocument: "before"
  }
);
```

The default return behavior is the document before the update.

**Sorting Before Updating**

When multiple documents match, sorting can determine which document is updated.

```javascript
db.orders.findOneAndUpdate(
  {
    status: "pending"
  },
  {
    $set: {
      status: "processing"
    }
  },
  {
    sort: {
      createdAt: 1,
      _id: 1
    },
    returnDocument: "after"
  }
);
```

This selects the oldest matching pending order, using `_id` as a tie-breaker.

`findOneAndUpdate()` is useful for atomic document-level operations such as claiming jobs or changing order states.

# 🗁 Upsert Option

Upsert means update or insert.

When `upsert: true` is enabled:

* MongoDB updates a matching document if one exists.
* MongoDB inserts a new document if no document matches.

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
    }
  },
  {
    upsert: true
  }
);
```

If the user exists, the matching document is updated.

Otherwise, MongoDB inserts a new document.

The inserted document is constructed using applicable equality filter fields and the update expression.

Example result when an insertion occurs:

```javascript
{
  acknowledged: true,
  matchedCount: 0,
  modifiedCount: 0,
  upsertedCount: 1,
  upsertedId: ObjectId("...")
}
```

Upsert is useful for synchronizing records and implementing create-or-update behavior.

For business-critical uniqueness, use a suitable unique index to prevent duplicate records during concurrent upsert operations.

# 🗁 Update with Aggregation Pipelines

MongoDB supports aggregation pipelines in update operations.

This allows updates to calculate new values using expressions.

Example:

```javascript
db.products.updateMany(
  {},
  [
    {
      $set: {
        discountedPrice: {
          $multiply: [
            "$price",
            0.9
          ]
        }
      }
    }
  ]
);
```

This calculates a discounted price for every product.

Another example:

```javascript
db.users.updateMany(
  {},
  [
    {
      $set: {
        fullName: {
          $concat: [
            "$firstName",
            " ",
            "$lastName"
          ]
        }
      }
    }
  ]
);
```

This generates a `fullName` field from `firstName` and `lastName`.

Aggregation pipeline updates support stages such as:

* `$set` or `$addFields`.
* `$project` or `$unset`.
* `$replaceRoot` or `$replaceWith`.

Unlike ordinary update documents, pipeline updates use an array of aggregation stages.

# 🗁 Update Options

Update methods support several options.

| Option | Description |
| --- | --- |
| `upsert` | Inserts a document if no document matches. |
| `arrayFilters` | Specifies which array elements should be updated. |
| `collation` | Defines language-specific string comparison rules. |
| `writeConcern` | Controls the requested write acknowledgment level. |
| `bypassDocumentValidation` | Allows permitted writes to bypass collection validation. |
| `hint` | Specifies an index to use for the operation where supported. |
| `comment` | Adds a comment for monitoring and diagnostics. |

Example:

```javascript
db.users.updateOne(
  {
    email: "alice@example.com"
  },
  {
    $set: {
      active: true
    }
  },
  {
    upsert: true,
    writeConcern: {
      w: "majority"
    },
    comment: "Activate user account"
  }
);
```

The supported options vary by update method and MongoDB version.

# 🗁 Update Operations with Node.js Driver

The MongoDB Node.js driver provides corresponding methods for updating documents.

**updateOne()**

```javascript
const result = await db
  .collection("users")
  .updateOne(
    {
      email: "alice@example.com"
    },
    {
      $set: {
        active: true
      }
    }
  );

console.log(result.modifiedCount);
```

**updateMany()**

```javascript
const result = await db
  .collection("users")
  .updateMany(
    {
      active: false
    },
    {
      $set: {
        status: "inactive"
      }
    }
  );

console.log(result.matchedCount);
console.log(result.modifiedCount);
```

**replaceOne()**

```javascript
const result = await db
  .collection("users")
  .replaceOne(
    {
      email: "alice@example.com"
    },
    {
      name: "Alice",
      email: "alice@example.com",
      active: true
    }
  );

console.log(result.modifiedCount);
```

**findOneAndUpdate()**

```javascript
const result = await db
  .collection("users")
  .findOneAndUpdate(
    {
      email: "alice@example.com"
    },
    {
      $set: {
        active: false
      }
    },
    {
      returnDocument: "after"
    }
  );

console.log(result);
```

The returned value is the document according to the configured return behavior. Driver result conventions can differ across major driver versions, so use the documentation matching the installed driver version.

# 🗁 Building an Update API Endpoint

Consider an endpoint that updates a user's profile.

Example using Express and the MongoDB Node.js driver:

```javascript
app.patch("/users/:id", async (req, res) => {
  try {
    const { ObjectId } = require("mongodb");

    if (!ObjectId.isValid(req.params.id)) {
      return res.status(400).json({
        message: "Invalid user ID"
      });
    }

    const {
      name,
      email,
      age
    } = req.body;

    const updates = {};

    if (name !== undefined) {
      updates.name = name;
    }

    if (email !== undefined) {
      updates.email = email;
    }

    if (age !== undefined) {
      if (!Number.isInteger(age)) {
        return res.status(400).json({
          message: "Age must be an integer"
        });
      }

      updates.age = age;
    }

    if (Object.keys(updates).length === 0) {
      return res.status(400).json({
        message: "No valid fields provided"
      });
    }

    const result = await db
      .collection("users")
      .updateOne(
        {
          _id: new ObjectId(req.params.id)
        },
        {
          $set: {
            ...updates,
            updatedAt: new Date()
          }
        }
      );

    if (result.matchedCount === 0) {
      return res.status(404).json({
        message: "User not found"
      });
    }

    return res.status(200).json({
      message: "User updated successfully"
    });
  } catch (error) {
    if (error.code === 11000) {
      return res.status(409).json({
        message: "A user with this unique value already exists"
      });
    }

    return res.status(500).json({
      message: "Unable to update user"
    });
  }
});
```

This example demonstrates:

* Validating the document identifier.
* Allowing only approved update fields.
* Validating field values.
* Using `$set` to modify selected fields.
* Automatically updating `updatedAt`.
* Detecting when no document matches.
* Handling duplicate-key errors.

The endpoint uses an allowlist of updateable fields instead of passing the request body directly to MongoDB.

# 🗁 Atomicity of Update Operations

MongoDB guarantees atomicity at the single-document level.

An update operation that modifies multiple fields within one document is atomic.

Example:

```javascript
db.accounts.updateOne(
  {
    _id: 1
  },
  {
    $inc: {
      balance: -100
    },
    $set: {
      updatedAt: new Date()
    }
  }
);
```

The changes to `balance` and `updatedAt` are applied atomically to that document.

However, `updateMany()` does not provide atomicity across all matching documents.

If an application needs multiple document updates to succeed or fail together, use a multi-document transaction.

# 🗁 Common Update Mistakes

**Using updateOne() When Multiple Documents Must Change**

`updateOne()` modifies at most one matching document. Use `updateMany()` when all matching documents must be updated.

**Replacing an Embedded Document Accidentally**

Using `$set` on an entire nested object replaces that embedded document. Use dot notation for individual nested fields.

**Using Replacement Documents with Update Operators**

`replaceOne()` accepts a replacement document, not an update expression containing `$set` or `$inc`.

**Forgetting the Update Operator**

This is not a valid ordinary update expression:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    age: 26
  }
);
```

Use:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      age: 26
    }
  }
);
```

**Updating Every Document Accidentally**

An empty filter matches every document.

```javascript
db.users.updateMany(
  {},
  {
    $set: {
      active: false
    }
  }
);
```

This changes every document in the collection.

**Using Client Input Directly**

Passing an unvalidated request body into an update operation can expose unintended fields or allow clients to manipulate update behavior.

**Ignoring matchedCount**

A successful database command does not necessarily mean a document matched the filter.

Check `matchedCount` when the application needs to know whether a target document exists.

**Confusing matchedCount and modifiedCount**

A document can match a filter without changing.

For example, setting an existing field to its current value may produce:

```javascript
{
  matchedCount: 1,
  modifiedCount: 0
}
```

# 🗁 Update Best Practices

* Use `updateOne()` for a single matching document.
* Use `updateMany()` when every matching document must change.
* Use `replaceOne()` only when replacing the entire document is intentional.
* Prefer `$set` for partial updates.
* Use dot notation to modify nested fields safely.
* Use `$inc` for numeric counters instead of reading and rewriting values.
* Use array filters for targeted array updates.
* Use upsert when create-or-update behavior is required.
* Add unique indexes for important uniqueness requirements.
* Validate and allowlist fields in application requests.
* Check `matchedCount`, `modifiedCount`, and `upsertedCount`.
* Use transactions when multiple documents require atomic changes.
* Evaluate update performance using appropriate indexes and query plans.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.employees.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    salary: 60000,
    department: "Engineering",
    active: true,
    address: {
      city: "Dhaka",
      country: "Bangladesh"
    },
    skills: [
      "JavaScript",
      "Node.js"
    ]
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    salary: 45000,
    department: "Marketing",
    active: true,
    address: {
      city: "Sylhet",
      country: "Bangladesh"
    },
    skills: [
      "SEO",
      "Analytics"
    ]
  },
  {
    name: "Charlie",
    email: "charlie@example.com",
    age: 22,
    salary: 35000,
    department: "Engineering",
    active: false,
    address: {
      city: "Dhaka",
      country: "Bangladesh"
    },
    skills: [
      "Python",
      "MongoDB"
    ]
  }
]);
```

**Exercise: Basic Updates**

* Change Alice's age to 26.
* Increase Bob's salary by 5,000.
* Deactivate all employees in Marketing.
* Add a `verified` field to all active employees.

**Exercise: Update Operators**

* Increase every employee's salary by 10%.
* Remove the `verified` field from inactive employees.
* Rename a field from `department` to `team`.
* Maintain minimum and maximum salary fields using `$min` and `$max`.

**Exercise: Nested Updates**

* Change Alice's city without removing her country.
* Add a postal code to Alice's address.
* Replace an entire address document.
* Compare the results of dot notation and embedded-document replacement.

**Exercise: Array Updates**

* Replace an employee's entire skills array.
* Change the first skill using an array index.
* Update a matching skill using the positional `$` operator.
* Increase every score in an array using `$[]`.
* Update only matching array elements using `arrayFilters`.

**Exercise: Replacement and Upsert**

* Replace one employee document.
* Observe which fields disappear.
* Update an existing employee with `upsert: true`.
* Upsert a document that does not exist.
* Inspect the returned upsert information.

**Exercise: Aggregation Pipeline Updates**

* Calculate a bonus from an employee's salary.
* Generate a full name from first and last names.
* Update multiple documents using an aggregation pipeline.

**Exercise: Backend API**

Build a profile update endpoint that:

* Accepts a user ID.
* Validates the ID.
* Allows only name, email, and age updates.
* Updates `updatedAt`.
* Returns a 404 response when no document matches.
* Handles duplicate email errors.

# 🗁 Knowledge Check

* What is a MongoDB update operation?
* What is the difference between `updateOne()` and `updateMany()`?
* What does `$set` do?
* What does `$unset` do?
* How does `$inc` work?
* What is the purpose of `$mul`?
* How do `$min` and `$max` differ?
* What does `$rename` do?
* How do you update nested document fields?
* What happens when you replace an embedded document using `$set`?
* What is the positional `$` operator?
* What is the difference between `$`, `$[]`, and `$[identifier]`?
* What is `arrayFilters`?
* How does `replaceOne()` differ from `updateOne()`?
* What does `findOneAndUpdate()` return?
* What is an upsert?
* How can aggregation pipelines be used in update operations?
* What does `matchedCount` represent?
* What is the difference between `matchedCount` and `modifiedCount`?
* Are update operations atomic?
* Why is `updateMany()` not atomic across all matching documents?
* When should a multi-document transaction be used?

# 🗁 Key Takeaways

* MongoDB provides multiple methods for modifying documents.
* `updateOne()` modifies at most one matching document.
* `updateMany()` modifies all matching documents.
* `replaceOne()` replaces an entire document.
* `$set` changes or creates fields.
* `$unset` removes fields.
* `$inc` and `$mul` perform numeric modifications.
* `$rename`, `$min`, and `$max` support additional field operations.
* Dot notation allows safe updates to nested fields.
* Positional operators support targeted array updates.
* `findOneAndUpdate()` combines document selection and modification.
* Upsert supports create-or-update behavior.
* Aggregation pipelines support expression-based updates.
* Single-document updates are atomic.
* Transactions are required when multiple document changes must be atomic together.

# 🗁 Further Reading

* Update Documents: <https://www.mongodb.com/docs/manual/tutorial/update-documents/>
* `updateOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.updateOne/>
* `updateMany()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.updateMany/>
* `replaceOne()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.replaceOne/>
* `findOneAndUpdate()`: <https://www.mongodb.com/docs/manual/reference/method/db.collection.findOneAndUpdate/>
* Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update/>
* Array Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update-array/>
* Filtered Positional Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional-filtered/>
* Update with Aggregation Pipeline: <https://www.mongodb.com/docs/manual/tutorial/update-documents-with-aggregation-pipeline/>
* Node.js Driver Update Documents: <https://www.mongodb.com/docs/drivers/node/current/crud/update/>
