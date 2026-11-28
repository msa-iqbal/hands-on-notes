# MongoDB Update Operators

MongoDB update operators are special operators used to modify document fields without replacing the entire document.

They allow applications to update values, increment counters, remove fields, modify arrays, and perform conditional changes.

Update operators are primarily used with methods such as:

* `updateOne()`
* `updateMany()`
* `findOneAndUpdate()`

Understanding update operators is essential for building efficient MongoDB applications because they allow targeted document modifications directly inside the database.

# 🗁 Understanding Update Operators

An update operation generally accepts a filter and an update document.

Syntax:

```javascript
db.collection.updateOne(
  filter,
  {
    updateOperator: {
      field: value
    }
  }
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

Here:

* `name: "Alice"` identifies the target document.
* `$set` specifies the modification.
* `age: 26` defines the new field value.

MongoDB update operators begin with the `$` prefix.

# 🗁 Categories of Update Operators

MongoDB provides several categories of update operators.

| Category | Purpose |
| --- | --- |
| Field update operators | Modify, remove, or rename fields. |
| Numeric operators | Perform arithmetic operations. |
| Array operators | Modify array elements and contents. |
| Bitwise operators | Perform bitwise numeric operations. |
| Update pipeline stages | Calculate and transform document values. |

# 🗁 Field Update Operators

Field update operators modify document fields.

**$set**

Creates a field or changes its existing value.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      age: 26,
      city: "Dhaka"
    }
  }
);
```

If the specified fields do not exist, MongoDB creates them.

Nested field example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      "address.city": "Dhaka"
    }
  }
);
```

Dot notation updates an individual nested field without replacing the entire embedded document.

**$unset**

Removes one or more fields.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $unset: {
      temporaryField: "",
      oldStatus: ""
    }
  }
);
```

The assigned values do not matter. The specified fields are removed.

**$rename**

Renames an existing field.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $rename: {
      oldEmail: "email"
    }
  }
);
```

The original field name is removed, and its value is stored under the new name.

If the target field already exists, the rename can replace that field's value.

**$currentDate**

Sets a field to the current date or timestamp.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $currentDate: {
      updatedAt: true
    }
  }
);
```

By default, `true` creates a BSON Date value.

To store a BSON timestamp:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $currentDate: {
      lastModifiedTimestamp: {
        $type: "timestamp"
      }
    }
  }
);
```

BSON Date and BSON Timestamp are different data types. Application timestamps generally use BSON Date.

# 🗁 Numeric Update Operators

Numeric update operators perform arithmetic operations on numeric fields.

**$inc**

Increments or decrements a numeric field.

```javascript
db.products.updateOne(
  {
    name: "Laptop"
  },
  {
    $inc: {
      stock: 10
    }
  }
);
```

Decrease stock:

```javascript
db.products.updateOne(
  {
    name: "Laptop"
  },
  {
    $inc: {
      stock: -2
    }
  }
);
```

If the field does not exist, MongoDB creates it with the specified value.

The target field must contain a numeric BSON value or be absent.

**$mul**

Multiplies a numeric field by a specified value.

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

If the field does not exist, MongoDB creates it with a value of zero.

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

This maintains the minimum observed price.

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

This maintains the maximum observed price.

**$bit**

Performs bitwise operations on integer fields.

Supported operations include:

* `and`
* `or`
* `xor`

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $bit: {
      permissions: {
        or: 4
      }
    }
  }
);
```

This sets the bit represented by the integer value `4` without clearing other existing bits.

Another example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $bit: {
      permissions: {
        and: 7
      }
    }
  }
);
```

This retains only the bits enabled in the mask `7`.

`$bit` operates on supported integer BSON values, not arbitrary floating-point numbers.

# 🗁 Array Update Operators

Array update operators modify array fields and their elements.

MongoDB provides operators for appending, removing, selecting, and updating array values.

**$push**

Adds an element to an array.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $push: {
      skills: "MongoDB"
    }
  }
);
```

The value is appended to the end of the array.

Add multiple elements using `$each`:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $push: {
      skills: {
        $each: [
          "Node.js",
          "TypeScript",
          "Express"
        ]
      }
    }
  }
);
```

Additional `$push` modifiers include:

* `$each` — adds multiple elements.
* `$position` — specifies an insertion position.
* `$sort` — sorts the array after insertion.
* `$slice` — limits the resulting array length.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $push: {
      scores: {
        $each: [85, 92, 78],
        $sort: -1,
        $slice: 5
      }
    }
  }
);
```

This adds the scores, sorts them in descending order, and retains at most five elements.

**$addToSet**

Adds a value only if it does not already exist in the array.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $addToSet: {
      skills: "MongoDB"
    }
  }
);
```

Add multiple unique values:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $addToSet: {
      skills: {
        $each: [
          "Node.js",
          "MongoDB",
          "TypeScript"
        ]
      }
    }
  }
);
```

`$addToSet` prevents duplicate values according to MongoDB's equality comparison.

For embedded documents, equality considers the document's exact fields and values, including field order.

It does not guarantee that all existing duplicates in an array are removed.

**$pop**

Removes an element from the beginning or end of an array.

Remove the last element:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $pop: {
      skills: 1
    }
  }
);
```

Remove the first element:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $pop: {
      skills: -1
    }
  }
);
```

**$pull**

Removes all array elements matching a specified condition.

Remove a specific value:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $pull: {
      skills: "JavaScript"
    }
  }
);
```

Remove numbers below 50:

```javascript
db.students.updateMany(
  {},
  {
    $pull: {
      scores: {
        $lt: 50
      }
    }
  }
);
```

Remove embedded documents matching a condition:

```javascript
db.orders.updateOne(
  {
    _id: 1
  },
  {
    $pull: {
      items: {
        status: "cancelled"
      }
    }
  }
);
```

**$pullAll**

Removes all occurrences of the specified values from an array.

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $pullAll: {
      skills: [
        "JavaScript",
        "Python"
      ]
    }
  }
);
```

Unlike `$pull`, `$pullAll` accepts a list of values to remove using equality matching.

# 🗁 Positional Array Update Operators

Positional operators update specific elements inside arrays.

**$ Positional Operator**

The `$` operator updates the first array element matching the query condition.

Example document:

```javascript
{
  name: "Alice",
  scores: [
    {
      subject: "Math",
      score: 80
    },
    {
      subject: "English",
      score: 75
    }
  ]
}
```

Update the matching Math score:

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

The `$` operator represents the matched array position.

Important characteristics:

* Updates the first matching array element.
* Requires the array field to be represented in the query.
* Cannot be used to update multiple matching array elements.
* Has limitations when matching nested arrays and complex array conditions.

**$[] All Positional Operator**

Updates every element in an array.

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

This increases every score in every matched student's `scores` array by five.

**$[identifier] Filtered Positional Operator**

Updates every array element matching a condition specified through `arrayFilters`.

Example:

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

Every score element with a value of at least 50 receives `passed: true`.

**Comparison**

| Operator | Behavior |
| --- | --- |
| `$` | Updates the first matching array element. |
| `$[]` | Updates every array element. |
| `$[identifier]` | Updates every element matching an array filter. |

# 🗁 Array Operator Comparison

| Operator | Purpose | Example |
| --- | --- | --- |
| `$push` | Append elements | Add a skill |
| `$addToSet` | Add unique elements | Add a unique tag |
| `$pop` | Remove first or last element | Remove oldest or newest item |
| `$pull` | Remove matching elements | Remove cancelled items |
| `$pullAll` | Remove specified values | Remove selected skills |
| `$` | Update first matching element | Update one score |
| `$[]` | Update every element | Increase all scores |
| `$[identifier]` | Update filtered elements | Update passing scores |

# 🗁 Combining Multiple Update Operators

MongoDB allows multiple update operators in a single update document.

Example:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      active: true,
      updatedAt: new Date()
    },
    $inc: {
      loginCount: 1
    },
    $addToSet: {
      roles: "member"
    },
    $unset: {
      temporaryToken: ""
    }
  }
);
```

This operation:

* Activates the user.
* Updates the timestamp.
* Increments the login counter.
* Adds a role if it is not already present.
* Removes a temporary token.

MongoDB applies the changes atomically to the individual document.

Avoid specifying conflicting modifications to the same field in one update document.

# 🗁 Update Operators with Upsert

Update operators can be used together with the `upsert` option.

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

`$setOnInsert` applies only when the update creates a new document through upsert.

If a matching document already exists, `$setOnInsert` does not modify it.

This makes it useful for setting creation metadata.

# 🗁 $setOnInsert Operator

The `$setOnInsert` operator assigns values only when an upsert inserts a new document.

Example:

```javascript
db.products.updateOne(
  {
    sku: "LAP-100"
  },
  {
    $set: {
      price: 1200
    },
    $setOnInsert: {
      createdAt: new Date(),
      initialStock: 50
    }
  },
  {
    upsert: true
  }
);
```

When a product with this SKU exists:

* Its price is updated.
* Its original creation timestamp remains unchanged.
* Its initial stock field is not reset.

When no product matches:

* A new document is inserted.
* The price is assigned.
* Creation metadata is initialized.

# 🗁 Update Operators vs Aggregation Pipeline Updates

MongoDB supports two approaches for updating documents.

**Update Operator Document**

Uses update operators such as `$set`, `$inc`, and `$unset`.

```javascript
db.products.updateMany(
  {},
  {
    $inc: {
      stock: 10
    }
  }
);
```

**Aggregation Pipeline Update**

Uses aggregation stages to calculate values based on existing document data.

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

**Comparison**

| Feature | Update Operator Document | Aggregation Pipeline Update |
| --- | --- | --- |
| Structure | Update expression | Array of pipeline stages |
| Main purpose | Direct field modification | Expression-based transformation |
| Arithmetic | `$inc`, `$mul` | `$add`, `$multiply`, etc. |
| Field references | Generally specify literal values | Can reference existing fields |
| Conditional calculations | More limited | Rich expression support |
| Supported stages | Update operators | Restricted aggregation stages |

Aggregation pipeline updates support stages such as `$set`, `$addFields`, `$project`, `$unset`, `$replaceRoot`, and `$replaceWith`.

Choose the simpler approach that satisfies the update requirement.

# 🗁 Update Operators with Node.js Driver

The MongoDB Node.js driver supports update operators through its CRUD methods.

Example:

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
      },
      $inc: {
        loginCount: 1
      },
      $currentDate: {
        updatedAt: true
      }
    }
  );

console.log({
  matched: result.matchedCount,
  modified: result.modifiedCount
});
```

Array update example:

```javascript
const result = await db
  .collection("users")
  .updateOne(
    {
      email: "alice@example.com"
    },
    {
      $addToSet: {
        skills: "MongoDB"
      }
    }
  );

console.log(result.modifiedCount);
```

Upsert example:

```javascript
const result = await db
  .collection("users")
  .updateOne(
    {
      email: "alice@example.com"
    },
    {
      $set: {
        name: "Alice"
      },
      $setOnInsert: {
        createdAt: new Date()
      }
    },
    {
      upsert: true
    }
  );

console.log(result);
```

# 🗁 Common Update Operator Mistakes

**Using $set Instead of $inc for Counters**

This assigns a fixed value:

```javascript
{
  $set: {
    views: 1
  }
}
```

This increments the existing value:

```javascript
{
  $inc: {
    views: 1
  }
}
```

**Confusing $push and $addToSet**

`$push` allows duplicate values.

`$addToSet` avoids adding a value that already exists.

**Assuming $addToSet Removes Existing Duplicates**

`$addToSet` prevents newly added duplicates but does not clean duplicates already present in the array.

**Using the Wrong Positional Operator**

* `$` updates the first matching element.
* `$[]` updates every element.
* `$[identifier]` updates elements matching an array filter.

**Replacing an Embedded Document Accidentally**

Using `$set` on a complete nested object replaces that object.

Use dot notation when individual nested fields must be preserved.

**Using $unset Incorrectly**

`$unset` removes a field. It does not assign `null`.

To preserve the field but clear its value:

```javascript
db.users.updateOne(
  {
    name: "Alice"
  },
  {
    $set: {
      temporaryField: null
    }
  }
);
```

**Using Arithmetic Operators on Incompatible Values**

Operators such as `$inc` and `$mul` require numeric values or fields that do not yet exist.

**Conflicting Updates**

Avoid modifying the same field through incompatible operators in one update expression.

# 🗁 Update Operator Best Practices

* Use `$set` for targeted field changes.
* Use `$inc` for counters and numeric increments.
* Use `$currentDate` for database-generated timestamps.
* Use `$unset` to remove fields.
* Use `$addToSet` when duplicate array values should be avoided.
* Use `$push` when duplicate array values are acceptable.
* Use `$pull` for conditional array element removal.
* Use positional operators for targeted array updates.
* Use `$setOnInsert` for creation-only metadata.
* Use aggregation pipeline updates for expression-based transformations.
* Validate input values before constructing update operations.
* Avoid conflicting modifications to the same field.
* Use transactions when multiple documents require atomic changes.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.students.insertMany([
  {
    name: "Alice",
    age: 22,
    score: 85,
    active: true,
    skills: [
      "JavaScript",
      "Node.js"
    ],
    permissions: 1
  },
  {
    name: "Bob",
    age: 25,
    score: 72,
    active: true,
    skills: [
      "Python",
      "Django"
    ],
    permissions: 3
  },
  {
    name: "Charlie",
    age: 20,
    score: 45,
    active: false,
    skills: [
      "Java",
      "Spring"
    ],
    permissions: 0
  }
]);
```

**Exercise: Field Operators**

* Change Alice's age using `$set`.
* Remove a temporary field using `$unset`.
* Rename a field using `$rename`.
* Update `updatedAt` using `$currentDate`.

**Exercise: Numeric Operators**

* Increase every student's score using `$inc`.
* Multiply a product price using `$mul`.
* Maintain the highest score using `$max`.
* Maintain the lowest score using `$min`.
* Modify permission bits using `$bit`.

**Exercise: Array Operators**

* Add a skill using `$push`.
* Add multiple skills using `$each`.
* Add a unique skill using `$addToSet`.
* Remove the last skill using `$pop`.
* Remove a specific skill using `$pull`.
* Remove multiple skills using `$pullAll`.

**Exercise: Positional Operators**

* Update the first matching array element using `$`.
* Update every array element using `$[]`.
* Update only elements matching an `arrayFilters` condition.
* Compare the results of all three positional operators.

**Exercise: Upsert and Combined Updates**

* Create a document using `upsert`.
* Set creation metadata using `$setOnInsert`.
* Combine `$set`, `$inc`, `$unset`, and `$currentDate`.
* Inspect `matchedCount`, `modifiedCount`, and `upsertedId`.

**Exercise: Aggregation Pipeline Updates**

* Calculate a final score from an existing score.
* Generate a full name using `$concat`.
* Calculate a discounted price using `$multiply`.
* Compare pipeline updates with ordinary update operators.

# 🗁 Knowledge Check

* What are MongoDB update operators?
* What is the purpose of `$set`?
* How does `$unset` differ from assigning `null`?
* What does `$rename` do?
* What is the purpose of `$currentDate`?
* How do `$inc` and `$mul` differ?
* What are `$min` and `$max` used for?
* What does `$bit` do?
* What is the difference between `$push` and `$addToSet`?
* What does `$each` do?
* How does `$pull` differ from `$pullAll`?
* What does `$pop` do?
* What is the positional `$` operator?
* What is the difference between `$`, `$[]`, and `$[identifier]`?
* What is `arrayFilters`?
* What does `$setOnInsert` do?
* Can multiple update operators be combined?
* What is the difference between update operator documents and aggregation pipeline updates?
* How can update operators be used with upsert?
* Why should conflicting field updates be avoided?

# 🗁 Key Takeaways

* Update operators modify document fields without replacing entire documents.
* Field operators include `$set`, `$unset`, `$rename`, and `$currentDate`.
* Numeric operators include `$inc`, `$mul`, `$min`, `$max`, and `$bit`.
* Array operators include `$push`, `$addToSet`, `$pop`, `$pull`, and `$pullAll`.
* Positional operators support targeted array updates.
* `$setOnInsert` applies values only during an upsert insertion.
* Multiple update operators can be combined in one operation.
* Aggregation pipeline updates support more advanced calculations and transformations.
* Single-document update operations are atomic.
* Selecting the correct operator makes database updates more predictable and efficient.

# 🗁 Further Reading

* Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update/>
* Field Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update-field/>
* Numeric Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update/#numeric-update-operators>
* Array Update Operators: <https://www.mongodb.com/docs/manual/reference/operator/update-array/>
* Positional Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional/>
* All Positional Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional-all/>
* Filtered Positional Operator: <https://www.mongodb.com/docs/manual/reference/operator/update/positional-filtered/>
* `$setOnInsert`: <https://www.mongodb.com/docs/manual/reference/operator/update/setOnInsert/>
* Update with Aggregation Pipeline: <https://www.mongodb.com/docs/manual/tutorial/update-documents-with-aggregation-pipeline/>
