# MongoDB $match and $project

`$match` and `$project` are two fundamental stages in MongoDB aggregation pipelines.

They control which documents continue through a pipeline and which fields appear in the resulting documents.

* `$match` filters documents based on specified conditions.
* `$project` selects, excludes, renames, and computes document fields.

Together, they form the foundation of many aggregation operations.

# 🗁 Understanding $match

The `$match` stage filters documents using MongoDB query predicates.

Syntax:

```javascript
{
  $match: {
    field: value
  }
}
```

Example collection:

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    category: "Electronics",
    price: 1200,
    stock: 10,
    status: "active"
  },
  {
    name: "Keyboard",
    category: "Accessories",
    price: 100,
    stock: 50,
    status: "active"
  },
  {
    name: "Monitor",
    category: "Electronics",
    price: 400,
    stock: 15,
    status: "inactive"
  },
  {
    name: "Mouse",
    category: "Accessories",
    price: 50,
    stock: 100,
    status: "active"
  }
]);
```

Find active products:

```javascript
db.products.aggregate([
  {
    $match: {
      status: "active"
    }
  }
]);
```

Only documents with `status: "active"` continue through the pipeline.

# 🗁 Matching Multiple Conditions

You can specify multiple fields in the same `$match` stage.

MongoDB applies implicit AND logic between the conditions.

Example:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics",
      status: "active"
    }
  }
]);
```

This selects documents satisfying both conditions.

You can also use comparison operators:

```javascript
db.products.aggregate([
  {
    $match: {
      price: {
        $gte: 100,
        $lte: 1000
      }
    }
  }
]);
```

This selects products priced between 100 and 1000, inclusive.

# 🗁 Logical Operators in $match

`$match` supports MongoDB query logical operators.

**$and**

```javascript
db.products.aggregate([
  {
    $match: {
      $and: [
        {
          category: "Electronics"
        },
        {
          price: {
            $gte: 500
          }
        }
      ]
    }
  }
]);
```

Both conditions must be satisfied.

**$or**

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
            $lte: 100
          }
        }
      ]
    }
  }
]);
```

At least one condition must be satisfied.

**$nor**

```javascript
db.products.aggregate([
  {
    $match: {
      $nor: [
        {
          status: "inactive"
        },
        {
          price: {
            $lt: 100
          }
        }
      ]
    }
  }
]);
```

Documents matching none of the specified conditions are selected.

**$not**

```javascript
db.products.aggregate([
  {
    $match: {
      price: {
        $not: {
          $gte: 500
        }
      }
    }
  }
]);
```

`$not` negates a query expression. Its behavior can include documents where the field is missing, so consider field-existence requirements when using it.

# 🗁 Matching Arrays

`$match` supports array query operators.

Consider:

```javascript
{
  name: "Laptop",
  tags: [
    "electronics",
    "computer",
    "portable"
  ]
}
```

Find documents containing a particular array element:

```javascript
db.products.aggregate([
  {
    $match: {
      tags: "electronics"
    }
  }
]);
```

Find documents containing all specified elements:

```javascript
db.products.aggregate([
  {
    $match: {
      tags: {
        $all: [
          "electronics",
          "portable"
        ]
      }
    }
  }
]);
```

Find documents where an array has a particular size:

```javascript
db.products.aggregate([
  {
    $match: {
      tags: {
        $size: 3
      }
    }
  }
]);
```

Match multiple conditions against the same array element using `$elemMatch`:

```javascript
db.products.aggregate([
  {
    $match: {
      reviews: {
        $elemMatch: {
          rating: {
            $gte: 4
          },
          verified: true
        }
      }
    }
  }
]);
```

This ensures both conditions are satisfied by the same array element.

# 🗁 Matching Nested Documents

MongoDB supports dot notation for nested fields.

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

Match documents using a nested field:

```javascript
db.users.aggregate([
  {
    $match: {
      "address.city": "Dhaka"
    }
  }
]);
```

You can combine nested conditions with other fields:

```javascript
db.users.aggregate([
  {
    $match: {
      "address.city": "Dhaka",
      status: "active"
    }
  }
]);
```

Dot notation is generally preferable when you want to match individual nested fields instead of an entire embedded document.

# 🗁 Matching Null and Missing Fields

MongoDB distinguishes between fields containing `null` and fields that do not exist.

Example:

```javascript
db.users.insertMany([
  {
    name: "Alice",
    phone: null
  },
  {
    name: "Bob"
  },
  {
    name: "Charlie",
    phone: "123456789"
  }
]);
```

Match null or missing values:

```javascript
db.users.aggregate([
  {
    $match: {
      phone: null
    }
  }
]);
```

Match only documents where the field exists:

```javascript
db.users.aggregate([
  {
    $match: {
      phone: {
        $exists: true
      }
    }
  }
]);
```

Match only documents where the field is missing:

```javascript
db.users.aggregate([
  {
    $match: {
      phone: {
        $exists: false
      }
    }
  }
]);
```

To match explicitly stored BSON null values:

```javascript
db.users.aggregate([
  {
    $match: {
      phone: {
        $type: 10
      }
    }
  }
]);
```

Understanding these distinctions is important when filtering optional fields.

# 🗁 Matching with $expr

`$expr` allows aggregation expressions inside query conditions.

It is particularly useful when comparing fields within the same document.

Consider:

```javascript
{
  product: "Laptop",
  price: 1200,
  discountPrice: 1000
}
```

Find products where the discounted price is lower than the original price:

```javascript
db.products.aggregate([
  {
    $match: {
      $expr: {
        $lt: [
          "$discountPrice",
          "$price"
        ]
      }
    }
  }
]);
```

Compare two fields:

```javascript
db.employees.aggregate([
  {
    $match: {
      $expr: {
        $gt: [
          "$salary",
          "$departmentBudget"
        ]
      }
    }
  }
]);
```

`$expr` provides access to aggregation expressions inside a query predicate.

# 🗁 Matching with $regex

`$match` supports regular-expression queries.

Find products whose names begin with `Lap`:

```javascript
db.products.aggregate([
  {
    $match: {
      name: {
        $regex: "^Lap",
        $options: "i"
      }
    }
  }
]);
```

Find products containing `phone`:

```javascript
db.products.aggregate([
  {
    $match: {
      name: {
        $regex: "phone",
        $options: "i"
      }
    }
  }
]);
```

Regular expressions are useful for pattern matching, but some patterns cannot efficiently use ordinary indexes.

# 🗁 Understanding $project

The `$project` stage determines which fields are included in the documents passed to the next pipeline stage.

Syntax:

```javascript
{
  $project: {
    fieldName: 1,
    anotherField: 1
  }
}
```

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1
    }
  }
]);
```

MongoDB returns the selected fields.

The `_id` field is included by default unless explicitly excluded.

To remove it:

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

# 🗁 Inclusion Projection

Inclusion projection specifies which fields should appear in the output.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      category: 1,
      price: 1
    }
  }
]);
```

Only the selected fields and the default `_id` field are included.

This is useful when preparing smaller documents for application responses.

# 🗁 Exclusion Projection

Exclusion projection removes selected fields while retaining other fields.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      stock: 0,
      internalCode: 0
    }
  }
]);
```

All other fields remain in the output.

You cannot generally mix inclusion and exclusion specifications in the same `$project` stage.

The `_id` field is the special exception: it can be excluded while other fields are included.

# 🗁 Renaming Fields

You can create new field names by assigning values from existing fields.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      _id: 0,
      productName: "$name",
      productPrice: "$price",
      productCategory: "$category"
    }
  }
]);
```

The resulting document uses the new field names.

The original fields are not automatically retained unless you explicitly include them.

# 🗁 Calculated Fields

`$project` supports aggregation expressions for calculating new fields.

Example:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      tax: {
        $multiply: [
          "$price",
          0.10
        ]
      }
    }
  }
]);
```

This calculates a 10% tax amount.

You can calculate a final price:

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      finalPrice: {
        $multiply: [
          "$price",
          1.10
        ]
      }
    }
  }
]);
```

You can also perform multiple calculations:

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
      },
      tax: {
        $multiply: [
          "$price",
          0.10
        ]
      }
    }
  }
]);
```

# 🗁 String Transformations

Aggregation expressions can transform string values.

**Convert to Uppercase**

```javascript
db.products.aggregate([
  {
    $project: {
      name: {
        $toUpper: "$name"
      }
    }
  }
]);
```

**Convert to Lowercase**

```javascript
db.products.aggregate([
  {
    $project: {
      name: {
        $toLower: "$name"
      }
    }
  }
]);
```

**Concatenate Fields**

```javascript
db.users.aggregate([
  {
    $project: {
      fullName: {
        $concat: [
          "$firstName",
          " ",
          "$lastName"
        ]
      }
    }
  }
]);
```

**Calculate String Length**

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      nameLength: {
        $strLenCP: "$name"
      }
    }
  }
]);
```

`$strLenCP` counts Unicode code points, while `$strLenBytes` counts UTF-8 bytes.

# 🗁 Conditional Fields

You can create fields using conditional expressions.

Example with `$cond`:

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

Example with `$switch`:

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

Conditional expressions are useful for classifications and business rules.

# 🗁 Working with Null Values

`$ifNull` provides a fallback value when a field is null or missing.

Example:

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      phone: {
        $ifNull: [
          "$phone",
          "Not provided"
        ]
      }
    }
  }
]);
```

This creates a consistent output for documents without a phone number.

MongoDB also provides `$coalesce`-style functionality through `$ifNull` with multiple input expressions in supported versions:

```javascript
db.users.aggregate([
  {
    $project: {
      contact: {
        $ifNull: [
          "$phone",
          "$email",
          "No contact information"
        ]
      }
    }
  }
]);
```

MongoDB uses the first non-null, non-missing expression, or the final fallback value.

# 🗁 Projecting Nested Fields

You can include nested fields using dot notation.

Example:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
    postalCode: "1200"
  }
}
```

Select specific nested fields:

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      "address.city": 1,
      "address.country": 1
    }
  }
]);
```

You can also construct a new nested object:

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      location: {
        city: "$address.city",
        country: "$address.country"
      }
    }
  }
]);
```

This produces a new `location` object.

# 🗁 Projecting Array Fields

`$project` supports array expressions.

**Get Array Size**

```javascript
db.orders.aggregate([
  {
    $project: {
      customer: 1,
      productCount: {
        $size: "$products"
      }
    }
  }
]);
```

This returns the number of elements in the `products` array.

The expression expects an array. If the field can be missing, null, or a different type, handle those cases explicitly.

**Get an Array Element**

```javascript
db.orders.aggregate([
  {
    $project: {
      customer: 1,
      firstProduct: {
        $arrayElemAt: [
          "$products",
          0
        ]
      }
    }
  }
]);
```

**Extract a Portion of an Array**

```javascript
db.orders.aggregate([
  {
    $project: {
      customer: 1,
      firstTwoProducts: {
        $slice: [
          "$products",
          2
        ]
      }
    }
  }
]);
```

These operations are useful when preparing array data for APIs and reports.

# 🗁 Conditional Field Removal with $$REMOVE

MongoDB provides the `$$REMOVE` system variable to conditionally exclude fields in supported projection and field-setting expressions.

Example:

```javascript
db.users.aggregate([
  {
    $project: {
      name: 1,
      email: {
        $cond: {
          if: {
            $eq: [
              "$status",
              "active"
            ]
          },
          then: "$email",
          else: "$$REMOVE"
        }
      }
    }
  }
]);
```

The `email` field is included for active users and omitted for other users.

This is useful when building dynamic output documents.

# 🗁 Combining $match and $project

The two stages are frequently used together.

Example:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics",
      status: "active",
      price: {
        $gte: 100
      }
    }
  },
  {
    $project: {
      _id: 0,
      name: 1,
      price: 1,
      category: 1
    }
  }
]);
```

The pipeline:

* Filters active electronics products.
* Selects products priced at least 100.
* Returns only the required fields.

A more advanced example:

```javascript
db.products.aggregate([
  {
    $match: {
      status: "active"
    }
  },
  {
    $project: {
      _id: 0,
      name: 1,
      category: 1,
      price: 1,
      stock: 1,
      inventoryValue: {
        $multiply: [
          "$price",
          "$stock"
        ]
      },
      availability: {
        $cond: {
          if: {
            $gt: [
              "$stock",
              0
            ]
          },
          then: "In Stock",
          else: "Out of Stock"
        }
      }
    }
  }
]);
```

This pipeline filters active products and calculates additional information for each result.

# 🗁 $match vs $project

| Feature | `$match` | `$project` |
| --- | --- | --- |
| Primary purpose | Filter documents | Transform document structure |
| Removes documents | Yes | No, not by itself |
| Selects fields | No | Yes |
| Calculates fields | No | Yes |
| Supports query operators | Yes | Uses aggregation expressions |
| Supports nested fields | Yes | Yes |
| Common use | Reduce input documents | Shape output documents |

Both stages are frequently combined in aggregation pipelines.

# 🗁 $project vs $set

Although both stages can create computed fields, they behave differently.

**$project**

Controls the complete output field structure.

```javascript
db.products.aggregate([
  {
    $project: {
      name: 1,
      discountedPrice: {
        $multiply: [
          "$price",
          0.90
        ]
      }
    }
  }
]);
```

Only the specified fields and `_id` are included by default.

**$set**

Adds or updates fields while preserving other fields.

```javascript
db.products.aggregate([
  {
    $set: {
      discountedPrice: {
        $multiply: [
          "$price",
          0.90
        ]
      }
    }
  }
]);
```

All existing fields remain unless explicitly changed or removed.

Choose `$project` when you need to control the output structure and `$set` when you mainly need to add or update fields.

# 🗁 Index Usage with $match

A `$match` stage at the beginning of a pipeline can use indexes on the collection.

Create an index:

```javascript
db.products.createIndex({
  category: 1,
  status: 1
});
```

Execute:

```javascript
db.products.aggregate([
  {
    $match: {
      category: "Electronics",
      status: "active"
    }
  },
  {
    $project: {
      name: 1,
      price: 1
    }
  }
]);
```

MongoDB may use the compound index to locate matching documents.

You can inspect the execution plan:

```javascript
db.products.explain("executionStats").aggregate([
  {
    $match: {
      category: "Electronics",
      status: "active"
    }
  },
  {
    $project: {
      name: 1,
      price: 1
    }
  }
]);
```

Look for:

* `IXSCAN`.
* `COLLSCAN`.
* `FETCH`.
* `totalKeysExamined`.
* `totalDocsExamined`.
* `nReturned`.

A `$project` stage does not automatically make a query covered. A suitable index must contain the fields needed by the filter and projection, and the query must satisfy covered-query requirements.

# 🗁 $match and $project Best Practices

* Place selective `$match` stages early when possible.
* Use indexes to support initial filtering.
* Avoid computing fields before they are needed.
* Use `$project` to shape documents for later stages or final output.
* Avoid unnecessarily large intermediate documents.
* Use `$elemMatch` when multiple conditions must match the same array element.
* Handle null and missing fields explicitly.
* Use `$ifNull` for fallback values.
* Use `$expr` for field-to-field comparisons.
* Avoid expensive regular expressions on large collections.
* Inspect complex pipelines with `explain()`.
* Do not assume that adding `$project` early always improves performance; MongoDB can perform projection optimization automatically.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.employees.insertMany([
  {
    name: "Alice",
    department: "Engineering",
    salary: 8000,
    status: "active",
    address: {
      city: "Dhaka",
      country: "Bangladesh"
    },
    skills: [
      "JavaScript",
      "Node.js",
      "MongoDB"
    ]
  },
  {
    name: "Bob",
    department: "Marketing",
    salary: 5000,
    status: "active",
    address: {
      city: "Gazipur",
      country: "Bangladesh"
    },
    skills: [
      "SEO",
      "Content Writing"
    ]
  },
  {
    name: "Charlie",
    department: "Engineering",
    salary: 10000,
    status: "inactive",
    address: {
      city: "Dhaka",
      country: "Bangladesh"
    },
    skills: [
      "Python",
      "MongoDB"
    ]
  },
  {
    name: "David",
    department: "Engineering",
    salary: 6500,
    status: "active",
    address: {
      city: "Chattogram",
      country: "Bangladesh"
    },
    skills: [
      "Java",
      "Spring Boot"
    ]
  }
]);
```

**Exercise: Basic Filtering**

* Find active employees using `$match`.
* Find employees with salaries greater than 6000.
* Find Engineering employees earning at least 7000.
* Find employees from Dhaka or Gazipur.

**Exercise: Logical Conditions**

* Use `$and` to combine department and salary conditions.
* Use `$or` to find employees in Engineering or Marketing.
* Use `$nor` to exclude two departments.
* Use `$not` to negate a salary condition.

**Exercise: Nested Fields**

* Find employees from Dhaka.
* Filter employees by both city and country.
* Project only the city from the address object.

**Exercise: Array Matching**

* Find employees with MongoDB as a skill.
* Find employees who have both JavaScript and Node.js.
* Calculate the number of skills for each employee.

**Exercise: Field Projection**

* Return only name and department.
* Exclude `_id`.
* Rename `salary` to `monthlySalary`.
* Construct a new `location` object from address fields.

**Exercise: Calculated Fields**

* Calculate annual salary.
* Calculate a 10% bonus.
* Create a salary classification using `$switch`.
* Generate a full name from first and last name fields in a new dataset.

**Exercise: Conditional Projection**

* Replace missing phone numbers with `Not provided`.
* Remove email from inactive employees using `$$REMOVE`.
* Create an employment category based on status.

**Exercise: Combined Pipeline**

Build a pipeline that:

* Filters active Engineering employees.
* Selects name, salary, and address.
* Calculates annual salary.
* Calculates a 10% bonus.
* Adds a salary classification.
* Returns only the required fields.

# 🗁 Knowledge Check

* What is the purpose of `$match`?
* Which query operators can be used inside `$match`?
* How does `$match` handle multiple conditions?
* What is the difference between `$and` and `$or`?
* How do you match nested document fields?
* What is the difference between null and missing fields?
* When should you use `$elemMatch`?
* What does `$expr` allow you to do?
* What is the purpose of `$project`?
* What is the difference between inclusion and exclusion projection?
* Why is `_id` included by default?
* How do you rename a field?
* How do you calculate a new field?
* What does `$ifNull` do?
* What is the purpose of `$$REMOVE`?
* What is the difference between `$project` and `$set`?
* How can an initial `$match` use an index?
* How do you inspect the performance of a pipeline?

# 🗁 Key Takeaways

* `$match` filters documents using MongoDB query conditions.
* `$project` controls the fields and structure of pipeline output.
* `$match` supports comparison, logical, array, and element query operators.
* Dot notation allows filtering and projection of nested fields.
* `$expr` enables field-to-field comparisons and aggregation expressions in filters.
* `$project` supports field inclusion, exclusion, renaming, and calculations.
* `$cond` and `$switch` provide conditional transformations.
* `$ifNull` handles null or missing values.
* `$$REMOVE` supports conditional field removal.
* `$project` and `$set` serve different document-transformation purposes.
* An initial `$match` can benefit from suitable indexes.
* `explain()` helps verify how a pipeline is executed.

# 🗁 Further Reading

* `$match`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/match/>
* `$project`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/project/>
* Query Predicates: <https://www.mongodb.com/docs/manual/reference/operator/query/>
* Aggregation Expressions: <https://www.mongodb.com/docs/manual/meta/aggregation-quick-reference/>
* `$expr`: <https://www.mongodb.com/docs/manual/reference/operator/query/expr/>
* `$cond`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/cond/>
* `$switch`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/switch/>
* `$ifNull`: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/ifNull/>
* Aggregation Variables: <https://www.mongodb.com/docs/manual/reference/aggregation-variables/>
* Aggregation Optimization: <https://www.mongodb.com/docs/manual/core/aggregation-pipeline-optimization/>
