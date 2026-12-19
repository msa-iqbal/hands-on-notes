# MongoDB Projection

Projection in MongoDB controls which fields are returned when querying documents.

By default, `find()` returns every field in each matching document. Projection allows you to retrieve only the fields required by your application.

Projection is useful for:

* Reducing unnecessary data transfer.
* Improving application response efficiency.
* Hiding fields that should not be exposed in API responses.
* Simplifying returned documents.
* Retrieving specific nested fields.
* Controlling which fields are included in query results.

# 🗁 Understanding Projection

Projection is specified as the second argument of the `find()` method.

Syntax:

```javascript
db.collection.find(
  filter,
  projection
);
```

Where:

* `filter` determines which documents match.
* `projection` determines which fields are returned.

Consider the following collection:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    email: "alice@example.com",
    age: 25,
    city: "Dhaka",
    password: "secret123"
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    city: "Sylhet",
    password: "secret456"
  }
]);
```

Without projection:

```javascript
db.users.find({
  age: {
    $gte: 25
  }
});
```

MongoDB returns all fields from matching documents, including `password`.

With projection:

```javascript
db.users.find(
  {
    age: {
      $gte: 25
    }
  },
  {
    name: 1,
    email: 1
  }
);
```

Result:

```javascript
[
  {
    _id: ObjectId("..."),
    name: "Alice",
    email: "alice@example.com"
  },
  {
    _id: ObjectId("..."),
    name: "Bob",
    email: "bob@example.com"
  }
]
```

Only the selected fields are returned, along with `_id` by default.

# 🗁 Inclusion Projection

Inclusion projection specifies which fields should appear in the result.

Use `1` to include a field.

Example:

```javascript
db.users.find(
  {},
  {
    name: 1,
    email: 1
  }
);
```

This returns:

* `name`
* `email`
* `_id` by default

Other fields are excluded.

You can explicitly include `_id`:

```javascript
db.users.find(
  {},
  {
    _id: 1,
    name: 1,
    email: 1
  }
);
```

This is useful when an application needs only a small subset of document fields.

# 🗁 Exclusion Projection

Exclusion projection specifies which fields should be removed from the returned documents.

Use `0` to exclude a field.

Example:

```javascript
db.users.find(
  {},
  {
    password: 0,
    internalNotes: 0
  }
);
```

MongoDB returns all other fields except `password` and `internalNotes`.

You can also exclude only `_id` from an inclusion projection:

```javascript
db.users.find(
  {},
  {
    name: 1,
    email: 1,
    _id: 0
  }
);
```

Result:

```javascript
[
  {
    name: "Alice",
    email: "alice@example.com"
  },
  {
    name: "Bob",
    email: "bob@example.com"
  }
]
```

# 🗁 Inclusion vs Exclusion

| Feature | Inclusion | Exclusion |
| --- | --- | --- |
| Purpose | Select specific fields | Remove specific fields |
| Value | `1` | `0` |
| Default behavior | Other fields excluded | Other fields included |
| `_id` behavior | Included by default | Included unless excluded |
| Typical use | API response selection | Removing unwanted fields |

**Important rule:** You generally cannot mix inclusion and exclusion in the same projection.

Invalid example:

```javascript
db.users.find(
  {},
  {
    name: 1,
    email: 1,
    password: 0
  }
);
```

This mixes inclusion and exclusion and is invalid.

The exception is `_id`, which can be excluded in an inclusion projection.

Valid example:

```javascript
db.users.find(
  {},
  {
    name: 1,
    email: 1,
    _id: 0
  }
);
```

# 🗁 Excluding the `_id` Field

MongoDB automatically includes `_id` in query results unless explicitly excluded.

Example:

```javascript
db.users.find(
  {},
  {
    name: 1,
    age: 1,
    _id: 0
  }
);
```

Result:

```javascript
[
  {
    name: "Alice",
    age: 25
  },
  {
    name: "Bob",
    age: 30
  }
]
```

This is particularly useful when returning documents through an API that does not require MongoDB's internal identifier.

# 🗁 Projection with Nested Documents

MongoDB supports projection of nested document fields using dot notation.

Consider:

```javascript
db.users.insertOne({
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
    postalCode: "1207"
  }
});
```

Retrieve only the city:

```javascript
db.users.find(
  {},
  {
    name: 1,
    "address.city": 1
  }
);
```

Result:

```javascript
[
  {
    _id: ObjectId("..."),
    name: "Alice",
    address: {
      city: "Dhaka"
    }
  }
]
```

Retrieve multiple nested fields:

```javascript
db.users.find(
  {},
  {
    "address.city": 1,
    "address.country": 1
  }
);
```

Exclude a nested field:

```javascript
db.users.find(
  {},
  {
    "address.postalCode": 0
  }
);
```

Nested projection allows applications to retrieve only the required parts of embedded documents.

# 🗁 Projection with Arrays

MongoDB provides specialized projection operators for array fields.

Common array projection operators include:

| Operator | Purpose |
| --- | --- |
| `$` | Returns the first array element matching the query condition. |
| `$elemMatch` | Returns the first array element satisfying specified conditions. |
| `$slice` | Returns a specified portion of an array. |

**Positional `$` Projection**

The positional `$` projection operator returns the first array element that matches the array query condition.

Consider:

```javascript
db.students.insertOne({
  name: "Alice",
  scores: [
    {
      subject: "Math",
      score: 75
    },
    {
      subject: "Science",
      score: 90
    },
    {
      subject: "English",
      score: 85
    }
  ]
});
```

Find the student with a matching score and return the corresponding array element:

```javascript
db.students.find(
  {
    "scores.subject": "Science"
  },
  {
    name: 1,
    "scores.$": 1
  }
);
```

The result contains the first matching `scores` element.

Important characteristics:

* The positional operator returns only the first matching element.
* It requires the relevant array to participate in the query condition.
* It has restrictions when multiple array fields or complex array conditions are involved.
* It is intended for a matching array element, not general array slicing.

**$elemMatch Projection**

The `$elemMatch` projection operator returns the first array element satisfying the specified conditions.

Example:

```javascript
db.students.find(
  {},
  {
    name: 1,
    scores: {
      $elemMatch: {
        score: {
          $gte: 85
        }
      }
    }
  }
);
```

This returns the first `scores` element whose score is at least 85.

Unlike the query operator `$elemMatch`, which determines whether a document matches, the projection operator `$elemMatch` controls which array element is returned.

**$slice Projection**

The `$slice` projection operator returns a specific portion of an array.

Return the first two elements:

```javascript
db.students.find(
  {},
  {
    name: 1,
    scores: {
      $slice: 2
    }
  }
);
```

Return the last two elements:

```javascript
db.students.find(
  {},
  {
    scores: {
      $slice: -2
    }
  }
);
```

Skip the first two elements and return the next three:

```javascript
db.students.find(
  {},
  {
    scores: {
      $slice: [
        2,
        3
      ]
    }
  }
);
```

The syntax is:

```javascript
{
  arrayField: {
    $slice: [
      skip,
      limit
    ]
  }
}
```

# 🗁 Projection with findOne()

Projection also works with `findOne()`.

Syntax:

```javascript
db.collection.findOne(
  filter,
  projection
);
```

Example:

```javascript
db.users.findOne(
  {
    email: "alice@example.com"
  },
  {
    name: 1,
    email: 1,
    _id: 0
  }
);
```

This returns one matching document containing only the selected fields.

# 🗁 Projection with sort() and limit()

Projection can be combined with sorting and limiting.

Example:

```javascript
db.users.find(
  {
    active: true
  },
  {
    name: 1,
    age: 1,
    _id: 0
  }
)
.sort({
  age: -1
})
.limit(5);
```

This retrieves the five oldest active users while returning only their names and ages.

MongoDB applies the filter, sort, and limit to determine the result documents, while projection controls the fields returned.

# 🗁 Projection in Aggregation Pipelines

The aggregation framework provides `$project` for controlling document fields.

Example:

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      email: 1,
      age: 1,
      _id: 0
    }
  }
]);
```

Unlike `find()` projection, aggregation's `$project` can also:

* Rename fields.
* Create computed fields.
* Include expressions.
* Restructure document output.
* Exclude fields.

Example of creating a computed field:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      discountedPrice: {
        $multiply: [
          "$price",
          0.9
        ]
      }
    }
  }
]);
```

This calculates a discounted price equal to 90% of the original price.

Example of renaming a field:

```javascript
db.users.aggregate([
  {
    $project: {
      username: "$name",
      contactEmail: "$email",
      _id: 0
    }
  }
]);
```

The output contains `username` and `contactEmail` instead of the original field names.

**Important distinction:** In aggregation `$project`, a value of `0` excludes a field, while a value of `1` or an expression includes or computes a field. Exclusion generally cannot be mixed with other projection specifications, except for `_id`.

# 🗁 Projection in MongoDB Node.js Driver

Projection is frequently used in backend applications to control database response fields.

Example:

```javascript
const users = await db
  .collection("users")
  .find(
    {
      active: true
    },
    {
      projection: {
        name: 1,
        email: 1,
        _id: 0
      }
    }
  )
  .toArray();
```

The Node.js driver accepts projection through the `projection` option.

Example with `findOne()`:

```javascript
const user = await db
  .collection("users")
  .findOne(
    {
      email: "alice@example.com"
    },
    {
      projection: {
        name: 1,
        email: 1,
        _id: 0
      }
    }
  );
```

This is useful when implementing REST APIs, authentication systems, dashboards, and data retrieval services.

# 🗁 Projection and Security

Projection can help prevent sensitive fields from being returned to clients.

For example:

```javascript
const user = await db
  .collection("users")
  .findOne(
    {
      _id: userId
    },
    {
      projection: {
        passwordHash: 0,
        resetToken: 0,
        internalNotes: 0
      }
    }
  );
```

However, explicit inclusion projection is generally a safer approach for public API responses:

```javascript
const user = await db
  .collection("users")
  .findOne(
    {
      _id: userId
    },
    {
      projection: {
        name: 1,
        email: 1,
        avatar: 1,
        _id: 0
      }
    }
  );
```

This ensures that newly added database fields are not automatically exposed by the query.

Projection is not a replacement for authorization or access control. Applications should still enforce permissions before retrieving or returning sensitive data.

# 🗁 Projection Performance

Projection can improve query efficiency by reducing the amount of data returned to the application.

Important considerations:

* Retrieve only the fields required by the application.
* Avoid transferring large embedded documents when they are unnecessary.
* Use indexes that support frequently executed queries.
* Understand covered queries.
* Evaluate query plans when performance matters.

**Covered Queries**

A covered query is a query that can be satisfied entirely using an index without examining the actual collection documents.

For example:

```javascript
db.users.createIndex({
  email: 1,
  name: 1
});
```

Query:

```javascript
db.users.find(
  {
    email: "alice@example.com"
  },
  {
    email: 1,
    name: 1,
    _id: 0
  }
).explain("executionStats");
```

The index contains the fields needed for both filtering and projection.

MongoDB may satisfy this query using only the index, depending on the query plan and index compatibility.

A covered query generally avoids a collection document fetch.

Important requirements:

* All queried fields must be available in the index.
* All projected fields must be available in the index.
* The query must satisfy MongoDB's covered-query requirements.
* Multikey indexes and certain query operators introduce additional restrictions.

Inspect the execution plan and look for an `IXSCAN` without a `FETCH` stage in applicable execution plans.

# 🗁 Common Mistakes

**Forgetting that `_id` is included by default**

```javascript
db.users.find(
  {},
  {
    name: 1
  }
);
```

The result includes `_id` unless explicitly excluded.

**Mixing inclusion and exclusion**

Do not mix `1` and `0` in an ordinary projection, except for `_id`.

**Confusing query `$elemMatch` with projection `$elemMatch`**

The query operator determines whether a document matches. The projection operator determines which array element is returned.

**Assuming projection filters documents**

Projection controls returned fields, not which documents match. Use the query filter to select documents.

**Exposing sensitive fields through exclusion-only projection**

Exclusion projection can expose newly introduced fields. Inclusion projection provides more predictable API responses.

**Using `$slice` when element conditions are required**

`$slice` returns array positions, not elements matching a condition. Use `$elemMatch` or positional projection for condition-based element selection.

**Assuming projection automatically creates a covered query**

A query requires a suitable index containing all necessary fields. Projection alone does not guarantee index-only execution.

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
    passwordHash: "hash001",
    address: {
      city: "Dhaka",
      country: "Bangladesh",
      postalCode: "1207"
    },
    skills: [
      "JavaScript",
      "Node.js",
      "MongoDB"
    ]
  },
  {
    name: "Bob",
    email: "bob@example.com",
    age: 30,
    salary: 45000,
    department: "Marketing",
    passwordHash: "hash002",
    address: {
      city: "Sylhet",
      country: "Bangladesh",
      postalCode: "3100"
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
    passwordHash: "hash003",
    address: {
      city: "Dhaka",
      country: "Bangladesh",
      postalCode: "1205"
    },
    skills: [
      "Python",
      "MongoDB"
    ]
  }
]);
```

**Exercise: Basic Projection**

* Return only employee names.
* Return employee names and emails.
* Return names, ages, and departments without `_id`.
* Exclude `passwordHash` from returned documents.

**Exercise: Nested Projection**

* Return employee names and cities.
* Return only the country from each address.
* Exclude postal codes from address documents.

**Exercise: Array Projection**

* Return only the first skill for each employee.
* Return the first two skills.
* Return the last skill.
* Return the first skill matching a specified condition using `$elemMatch`.

**Exercise: Combined Queries**

* Find Engineering employees and return only their names and ages.
* Find employees older than 24 and return their names and salaries.
* Find employees in Dhaka and return their names and email addresses.
* Sort employees by salary and return only the three highest-paid employees.

**Exercise: Aggregation Projection**

* Rename `name` to `employeeName`.
* Calculate an annual salary from a monthly salary field.
* Return only name, department, and calculated annual salary.
* Exclude `_id` from the final output.

**Exercise: Backend API**

Implement a Node.js function that retrieves a user by email.

Requirements:

* Accept an email parameter.
* Return only name, email, and avatar.
* Never return password hashes or reset tokens.
* Return `null` when no matching user exists.

# 🗁 Knowledge Check

* What is projection in MongoDB?
* What is the purpose of the second argument in `find()`?
* What does `1` mean in an inclusion projection?
* What does `0` mean in an exclusion projection?
* Why is `_id` returned by default?
* Can inclusion and exclusion be mixed?
* How do you project nested document fields?
* What is positional `$` projection?
* What is the difference between query `$elemMatch` and projection `$elemMatch`?
* What does `$slice` do?
* How does projection work with `findOne()`?
* What is the difference between `find()` projection and aggregation `$project`?
* How do you specify projection in the MongoDB Node.js driver?
* What is a covered query?
* Why is inclusion projection useful for API security?

# 🗁 Key Takeaways

* Projection determines which document fields MongoDB returns.
* Inclusion projection uses `1` to select fields.
* Exclusion projection uses `0` to remove fields.
* `_id` is included by default unless explicitly excluded.
* Inclusion and exclusion generally cannot be mixed, except for `_id`.
* Dot notation supports nested document projection.
* `$`, `$elemMatch`, and `$slice` provide specialized array projection.
* Aggregation `$project` supports computed fields and document restructuring.
* Node.js applications can specify projection through the `projection` option.
* Explicit inclusion projections provide predictable API response structures.
* Suitable indexes can enable covered queries and avoid document fetches.

# 🗁 Further Reading

* Project Fields from Query Results: <https://www.mongodb.com/docs/manual/tutorial/project-fields-from-query-results/>
* Projection Operators: <https://www.mongodb.com/docs/manual/reference/operator/projection/>
* `$project` Aggregation Stage: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/project/>
* `$elemMatch` Projection: <https://www.mongodb.com/docs/manual/reference/operator/projection/elemMatch/>
* `$slice` Projection: <https://www.mongodb.com/docs/manual/reference/operator/projection/slice/>
* Covered Queries: <https://www.mongodb.com/docs/manual/core/query-optimization/#covered-query>
* Node.js Driver Projection: <https://www.mongodb.com/docs/drivers/node/current/crud/query/project/>
