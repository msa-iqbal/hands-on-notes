# MongoDB Collection Options

MongoDB collections support several configuration options that control how documents are stored, validated, organized, and managed.

A collection can be created with default settings or customized to meet application requirements.

Collection options are useful for:

* Enforcing document structure.
* Validating inserted and updated documents.
* Defining string comparison behavior.
* Configuring time-series storage.
* Managing document expiration.
* Enabling specialized collection behavior.
* Controlling certain storage-engine settings.

Understanding collection options helps developers design predictable and maintainable MongoDB databases.

# 🗁 Understanding Collection Options

MongoDB provides the `db.createCollection()` method to create a collection with specific configuration options.

Basic syntax:

```javascript
db.createCollection("collectionName", {
  optionName: optionValue
});
```

Example:

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: {
          bsonType: "string"
        },
        email: {
          bsonType: "string"
        }
      }
    }
  }
});
```

This creates a collection with schema validation.

The options object can contain multiple configuration properties.

# 🗁 Viewing Collection Options

Use `db.getCollectionInfos()` to inspect collection metadata and configuration.

```javascript
db.getCollectionInfos({
  name: "users"
});
```

Example result:

```javascript
[
  {
    name: "users",
    type: "collection",
    options: {
      validator: {
        $jsonSchema: {
          bsonType: "object",
          required: ["name", "email"]
        }
      }
    },
    info: {
      readOnly: false
    }
  }
]
```

The returned metadata may include:

* Collection name.
* Collection type.
* Collection options.
* Validation rules.
* Collection-specific information.
* Additional metadata depending on collection type and MongoDB version.

You can also use:

```javascript
db.users.stats();
```

This provides collection statistics, including storage and index information.

# 🗁 Document Validation

MongoDB is flexible about document structure by default.

Documents in the same collection can contain different fields and data types.

However, applications often need consistent document structures.

MongoDB supports schema validation through the `validator` option.

Example:

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "price",
        "stock"
      ],
      properties: {
        name: {
          bsonType: "string"
        },
        price: {
          bsonType: "decimal",
          minimum: 0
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

This validator requires:

* `name` to be a string.
* `price` to be a decimal greater than or equal to zero.
* `stock` to be a 32-bit integer greater than or equal to zero.

The validator also requires all three fields to exist.

For this example, use explicit BSON types when inserting data:

```javascript
db.products.insertOne({
  name: "Mechanical Keyboard",
  price: NumberDecimal("89.99"),
  stock: NumberInt(25)
});
```

An invalid document is rejected under the default validation action.

# 🗁 Required Fields

The `required` property specifies fields that must exist in a document.

Example:

```javascript
db.createCollection("customers", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "firstName",
        "lastName",
        "email"
      ]
    }
  }
});
```

The following document is valid:

```javascript
{
  firstName: "John",
  lastName: "Smith",
  email: "john@example.com"
}
```

The following document is invalid because `email` is missing:

```javascript
{
  firstName: "John",
  lastName: "Smith"
}
```

The `required` property checks field presence, not whether a field contains a non-empty value.

Additional constraints are needed when values must satisfy specific conditions.

# 🗁 Field Properties and BSON Types

The `properties` object defines validation rules for individual fields.

Example:

```javascript
db.createCollection("employees", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      properties: {
        name: {
          bsonType: "string"
        },
        age: {
          bsonType: "int",
          minimum: 18
        },
        salary: {
          bsonType: [
            "int",
            "long",
            "double",
            "decimal"
          ],
          minimum: 0
        },
        isActive: {
          bsonType: "bool"
        },
        joinedAt: {
          bsonType: "date"
        }
      }
    }
  }
});
```

Common BSON types include:

| BSON Type | Description |
| --- | --- |
| `string` | Text |
| `int` | 32-bit integer |
| `long` | 64-bit integer |
| `double` | Floating-point number |
| `decimal` | Decimal128 number |
| `bool` | Boolean |
| `date` | Date and time |
| `objectId` | ObjectId |
| `object` | Embedded document |
| `array` | Array |
| `null` | Null value |
| `binData` | Binary data |

A field can accept multiple BSON types by providing an array of allowed types.

# 🗁 Nested Document Validation

MongoDB supports validation of embedded documents.

Example:

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "address"
      ],
      properties: {
        name: {
          bsonType: "string"
        },
        address: {
          bsonType: "object",
          required: [
            "city",
            "country"
          ],
          properties: {
            city: {
              bsonType: "string"
            },
            country: {
              bsonType: "string"
            }
          }
        }
      }
    }
  }
});
```

Valid document:

```javascript
{
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

The embedded `address` document must contain both required fields.

# 🗁 Array Validation

MongoDB supports array validation through the `items` property.

Example:

```javascript
db.createCollection("courses", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "tags"],
      properties: {
        title: {
          bsonType: "string"
        },
        tags: {
          bsonType: "array",
          items: {
            bsonType: "string"
          }
        }
      }
    }
  }
});
```

Valid document:

```javascript
{
  title: "MongoDB Fundamentals",
  tags: [
    "database",
    "mongodb",
    "backend"
  ]
}
```

Invalid document:

```javascript
{
  title: "MongoDB Fundamentals",
  tags: [
    "database",
    123,
    "backend"
  ]
}
```

The second document contains a numeric array element, which violates the string-only requirement.

# 🗁 Validation Level

MongoDB provides the `validationLevel` option to control which writes are checked against validation rules.

Available values:

| Level | Behavior |
| --- | --- |
| `strict` | Validates all inserts and updates. |
| `moderate` | Validates inserts and updates of documents that already satisfy validation rules. |

The default is `strict`.

Example:

```javascript
db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["orderNumber"],
      properties: {
        orderNumber: {
          bsonType: "string"
        }
      }
    }
  },
  validationLevel: "moderate"
});
```

Understanding `moderate`:

* New documents are validated.
* Existing valid documents must remain valid after updates.
* Existing invalid documents can be updated without being rejected solely because they still fail validation.

This option is useful when introducing validation rules into an existing collection that contains older documents.

# 🗁 Validation Action

The `validationAction` option determines what MongoDB does when a document fails validation.

Available values:

| Action | Behavior |
| --- | --- |
| `error` | Rejects invalid writes. |
| `warn` | Allows invalid writes and records a warning. |

The default is `error`.

Example:

```javascript
db.createCollection("inventory", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name"],
      properties: {
        name: {
          bsonType: "string"
        }
      }
    }
  },
  validationAction: "warn"
});
```

With `warn`, MongoDB permits writes that fail validation and logs a warning.

This is useful when introducing validation gradually or identifying existing data-quality problems.

It does not enforce data integrity because invalid documents are still accepted.

# 🗁 Updating Validation Rules

MongoDB supports modifying collection validation settings through the `collMod` command.

Example:

```javascript
db.runCommand({
  collMod: "products",
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "price",
        "stock"
      ],
      properties: {
        name: {
          bsonType: "string"
        },
        price: {
          bsonType: "decimal",
          minimum: 0
        },
        stock: {
          bsonType: "int",
          minimum: 0
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

This updates the collection's validation configuration.

Existing documents are not automatically rewritten or repaired when validation rules change.

The new rules apply to subsequent inserts and updates according to the configured validation level.

# 🗁 Disabling Document Validation for an Operation

MongoDB allows authorized operations to bypass document validation.

Example:

```javascript
db.products.insertOne(
  {
    name: "Legacy Product",
    price: "unknown"
  },
  {
    bypassDocumentValidation: true
  }
);
```

This operation bypasses the collection's validation rules.

Bypassing validation requires appropriate privileges and should be reserved for controlled administrative or migration operations.

It does not change the collection's validation configuration.

# 🗁 Collation

Collation defines language-specific string comparison behavior.

It controls how MongoDB compares and sorts strings, including:

* Case sensitivity.
* Accent sensitivity.
* Language-specific character ordering.
* Certain punctuation and whitespace comparison rules.

Without a collation, MongoDB generally uses binary string comparison.

Example:

```javascript
db.createCollection("users", {
  collation: {
    locale: "en",
    strength: 2
  }
});
```

This collection uses English collation with comparison strength 2.

For many locales, strength 2 ignores case differences while distinguishing accent differences.

Example documents:

```javascript
db.users.insertMany([
  { name: "Alice" },
  { name: "alice" },
  { name: "Álice" }
]);
```

Query using collation:

```javascript
db.users.find({
  name: "ALICE"
}).collation({
  locale: "en",
  strength: 2
});
```

The comparison follows the configured collation rules.

# 🗁 Collation Strength

The `strength` option controls comparison sensitivity.

| Strength | Comparison Behavior |
| --- | --- |
| `1` | Primary-level comparison; generally ignores case and accent differences. |
| `2` | Secondary-level comparison; generally distinguishes accents but ignores case. |
| `3` | Tertiary-level comparison; generally distinguishes case and accents. |
| `4` | Adds additional comparison distinctions. |
| `5` | Identical-level comparison, including certain otherwise ignored differences. |

Exact behavior depends on the selected locale and its collation rules.

Example:

```javascript
db.createCollection("products", {
  collation: {
    locale: "en",
    strength: 1
  }
});
```

This uses a comparison that generally treats case and accent variations as equivalent.

# 🗁 Default Collation and Query Collation

A collection can define a default collation.

Example:

```javascript
db.createCollection("customers", {
  collation: {
    locale: "en",
    strength: 2
  }
});
```

Operations inherit the collection's default collation unless an operation specifies another collation.

An operation can also override the default:

```javascript
db.customers.find({
  name: "ALICE"
}).collation({
  locale: "en",
  strength: 3
});
```

Indexes can also use collation.

A query's collation must be compatible with an index's collation for that index to support collation-sensitive string comparisons.

# 🗁 Time-Series Collection Options

MongoDB provides time-series collections for storing measurements and events associated with time.

They are optimized for workloads such as:

* Application metrics.
* Sensor readings.
* IoT measurements.
* Monitoring data.
* Financial time-series records.

A time-series collection requires a `timeField`.

Example:

```javascript
db.createCollection("sensor_readings", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata"
  }
});
```

The configuration defines:

* `timeField`: The field containing the measurement timestamp.
* `metaField`: An optional field containing metadata used to group related measurements.

Example document:

```javascript
{
  timestamp: new Date(),
  metadata: {
    sensorId: "sensor-001",
    location: "Dhaka"
  },
  temperature: 28.5,
  humidity: 65
}
```

The timestamp and metadata fields help MongoDB organize and manage time-series measurements.

# 🗁 Time-Series Granularity

MongoDB provides time-series bucket configuration to control how measurements are grouped internally.

The modern options include:

* `bucketMaxSpanSeconds`
* `bucketRoundingSeconds`

Example:

```javascript
db.createCollection("server_metrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "server",
    bucketMaxSpanSeconds: 3600,
    bucketRoundingSeconds: 3600
  }
});
```

This configures a maximum bucket time span of one hour and matching bucket rounding intervals.

Older configurations used the `granularity` option with values such as `seconds`, `minutes`, and `hours`.

For new designs, use the bucket span and rounding options when supported by the target MongoDB version.

# 🗁 Time-Series Document Expiration

Time-series collections support automatic expiration through `expireAfterSeconds`.

Example:

```javascript
db.createCollection("sensor_readings", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata"
  },
  expireAfterSeconds: 2592000
});
```

This configures a retention period of approximately 30 days.

MongoDB removes expired time-series data asynchronously.

The expiration mechanism is based on the time-series collection's measurement timestamps and bucket management.

Time-series expiration is not an exact real-time deletion schedule.

# 🗁 Capped Collection Options

Capped collections use fixed-size storage and preserve insertion order.

Example:

```javascript
db.createCollection("logs", {
  capped: true,
  size: 10485760,
  max: 50000
});
```

Important options:

| Option | Description |
| --- | --- |
| `capped` | Enables capped collection behavior. |
| `size` | Specifies maximum allocated storage size in bytes. |
| `max` | Specifies an optional maximum document count. |

Capped collection behavior is covered in detail in the previous document.

# 🗁 Clustered Index Options

A clustered collection stores documents physically organized according to a clustered index.

MongoDB supports clustered indexes for collections using an appropriate clustered index definition.

Example:

```javascript
db.createCollection("events", {
  clusteredIndex: {
    key: {
      _id: 1
    },
    unique: true
  }
});
```

A clustered index determines the physical organization of collection records using the specified key.

Important characteristics:

* The clustered index is defined when creating the collection.
* Its key determines the collection's physical record ordering.
* The clustered index is unique.
* It can improve storage efficiency and query performance for suitable access patterns.
* It changes how the collection's primary index is organized.

Clustered indexes are a specialized design choice. Evaluate workload requirements and MongoDB version support before using them.

# 🗁 Change Stream Pre- and Post-Images

MongoDB change streams allow applications to observe changes to documents.

Collection configuration can enable pre- and post-images for change stream events.

Example:

```javascript
db.createCollection("accounts", {
  changeStreamPreAndPostImages: {
    enabled: true
  }
});
```

When enabled, MongoDB can retain document images associated with updates and replacements.

A change stream can request these images:

```javascript
db.accounts.watch(
  [],
  {
    fullDocument: "required",
    fullDocumentBeforeChange: "required"
  }
);
```

Depending on the operation and requested image type, MongoDB provides the corresponding document image when available.

Important considerations:

* Pre-images represent document state before a change.
* Post-images represent document state after a change.
* Image retention consumes storage.
* Retention and availability depend on deployment configuration and MongoDB version.
* Change stream images are not a permanent audit-log replacement.

# 🗁 Storage Engine Options

MongoDB uses a storage engine to manage how data is persisted and accessed.

WiredTiger is the standard storage engine for modern MongoDB deployments.

The `storageEngine` collection option can provide storage-engine-specific configuration.

Example:

```javascript
db.createCollection("special_collection", {
  storageEngine: {
    wiredTiger: {
      configString: "block_compressor=zstd"
    }
  }
});
```

This is an advanced configuration example.

Storage-engine-specific settings should be selected only after understanding their effects on storage, compression, and workload performance.

They are not general-purpose collection options.

# 🗁 Collection Options That Can Be Modified

Not every collection option can be changed after creation.

MongoDB uses the `collMod` command to modify supported collection settings.

Commonly modifiable settings include:

| Setting | Modification |
| --- | --- |
| `validator` | Update validation rules. |
| `validationLevel` | Change validation behavior. |
| `validationAction` | Change invalid-write behavior. |
| `index` | Modify supported index properties. |
| `expireAfterSeconds` | Modify supported TTL or time-series expiration settings. |
| `changeStreamPreAndPostImages` | Enable or disable image capture. |

Example:

```javascript
db.runCommand({
  collMod: "products",
  validationAction: "warn"
});
```

This changes the collection's validation action to `warn`.

Another example:

```javascript
db.runCommand({
  collMod: "sensor_readings",
  expireAfterSeconds: 604800
});
```

This changes the configured time-series expiration period to seven days.

The exact set of modifiable options depends on collection type and MongoDB version.

# 🗁 Creation-Time Options vs Modifiable Options

Some options are intended to be specified when creating a collection.

| Option | Typical Configuration |
| --- | --- |
| `capped` | Creation time |
| `size` | Creation time |
| `max` | Creation time |
| `timeseries` | Creation time |
| `clusteredIndex` | Creation time |
| `validator` | Creation time or `collMod` |
| `validationLevel` | Creation time or `collMod` |
| `validationAction` | Creation time or `collMod` |
| `collation` | Primarily creation time |
| `changeStreamPreAndPostImages` | Creation time or `collMod` |
| `expireAfterSeconds` | Creation time or supported `collMod` operations |

When an option cannot be changed directly, the required migration may involve creating a replacement collection and moving documents.

Always verify the supported behavior for the target MongoDB version before planning a schema migration.

# 🗁 Complete Practical Example

Create an `ecommerce` database:

```javascript
use ecommerce
```

Create a `products` collection with validation and collation:

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "price",
        "stock",
        "category"
      ],
      properties: {
        name: {
          bsonType: "string",
          minLength: 2
        },
        price: {
          bsonType: "decimal",
          minimum: 0
        },
        stock: {
          bsonType: "int",
          minimum: 0
        },
        category: {
          bsonType: "string"
        },
        tags: {
          bsonType: "array",
          items: {
            bsonType: "string"
          }
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error",
  collation: {
    locale: "en",
    strength: 2
  }
});
```

Insert a valid product:

```javascript
db.products.insertOne({
  name: "Mechanical Keyboard",
  price: NumberDecimal("89.99"),
  stock: NumberInt(25),
  category: "Accessories",
  tags: [
    "keyboard",
    "mechanical",
    "computer"
  ]
});
```

Attempt to insert an invalid product:

```javascript
db.products.insertOne({
  name: "Mouse",
  price: "19.99",
  stock: NumberInt(10),
  category: "Accessories"
});
```

The insertion fails because `price` is a string rather than a BSON decimal.

Change the validation action:

```javascript
db.runCommand({
  collMod: "products",
  validationAction: "warn"
});
```

Now MongoDB permits invalid writes but logs validation warnings.

Inspect the collection configuration:

```javascript
db.getCollectionInfos({
  name: "products"
});
```

This example demonstrates how collection options can enforce document consistency and define comparison behavior.

# 🗁 Common Mistakes

**Assuming MongoDB validates every document by default**

MongoDB does not enforce a specific schema unless validation is configured.

**Confusing validation level with validation action**

`validationLevel` determines which writes are checked.

`validationAction` determines whether invalid writes are rejected or permitted with a warning.

**Using JavaScript numbers without considering BSON types**

JavaScript numeric values may be represented using different BSON numeric types depending on how they are constructed.

Use `NumberInt()`, `NumberLong()`, and `NumberDecimal()` when a specific numeric BSON type is required.

**Assuming collation is only about case sensitivity**

Collation also controls accent sensitivity and locale-specific comparison behavior.

**Assuming validation rules repair existing documents**

Changing a validator does not automatically update existing records.

**Assuming time-series expiration happens immediately**

Expiration is handled asynchronously.

**Treating all collection options as mutable**

Some options are creation-time configuration and cannot be changed directly afterward.

**Using `warn` as a permanent integrity mechanism**

Warnings do not reject invalid documents.

Use `error` when invalid writes must be prevented.

# 🗁 Practical Exercises

**Exercise: Create a Validated Collection**

Create a `students` collection with:

* Required `name`.
* Required `email`.
* Required `age`.
* `name` as a string.
* `email` as a string.
* `age` as an integer greater than or equal to 16.

Insert valid and invalid documents.

**Exercise: Test Validation Levels**

Create a collection with `validationLevel: "strict"`.

Insert a document that violates validation.

Then create a collection with `validationLevel: "moderate"` and explore how updates to existing invalid documents behave.

**Exercise: Test Validation Actions**

Configure one collection with `validationAction: "error"`.

Configure another with `validationAction: "warn"`.

Compare the behavior of invalid inserts.

**Exercise: Configure Collation**

Create a collection using English collation with strength 2.

Insert values with different capitalization.

Compare query results with and without an explicitly specified collation.

**Exercise: Create a Time-Series Collection**

Create a collection named `temperature_readings`.

Use:

* `timestamp` as the time field.
* `sensor` as the metadata field.
* An expiration period of 30 days.

Insert sample sensor measurements.

**Exercise: Modify Collection Options**

Create a collection with document validation.

Use `collMod` to change its validation action from `error` to `warn`.

Inspect the updated configuration.

**Exercise: Inspect Collection Metadata**

Use:

```javascript
db.getCollectionInfos();
```

And:

```javascript
db.getCollectionInfos({
  name: "students"
});
```

Identify the collection options and validation configuration.

# 🗁 Knowledge Check

* What are MongoDB collection options?
* What does the `validator` option do?
* What is the purpose of `$jsonSchema`?
* How does `required` work?
* What is the difference between `validationLevel` and `validationAction`?
* What happens when `validationAction` is set to `warn`?
* What does `validationLevel: "moderate"` mean?
* How can nested documents be validated?
* How can array elements be restricted to a specific BSON type?
* What is collation?
* What is the difference between collation strengths 1, 2, and 3?
* What is a time-series collection?
* What is the purpose of `timeField`?
* What does `expireAfterSeconds` configure?
* What is a clustered index?
* What are change stream pre- and post-images?
* What is the purpose of `collMod`?
* Which collection options generally require creation-time configuration?

# 🗁 Key Takeaways

* MongoDB collection options customize collection behavior.
* `validator` and `$jsonSchema` help enforce document structure and data types.
* `validationLevel` determines which writes are checked.
* `validationAction` determines whether invalid writes are rejected or permitted with warnings.
* `collation` controls locale-aware string comparison and sorting.
* Time-series collections are optimized for timestamp-based measurements.
* Capped collections provide fixed-size, insertion-oriented storage.
* Clustered indexes organize collection records according to a clustered key.
* Change stream pre- and post-images expose document states around changes.
* `collMod` modifies supported collection settings.
* Collection options differ in whether they can be changed after creation.

# 🗁 Further Reading

* Create a Collection: <https://www.mongodb.com/docs/manual/reference/method/db.createCollection/>
* Collection Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/>
* JSON Schema Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/>
* Validation Actions: <https://www.mongodb.com/docs/manual/core/schema-validation/handle-invalid-documents/>
* Collation: <https://www.mongodb.com/docs/manual/reference/collation/>
* Time-Series Collections: <https://www.mongodb.com/docs/manual/core/timeseries-collections/>
* Clustered Collections: <https://www.mongodb.com/docs/manual/core/clustered-collections/>
* Change Stream Pre- and Post-Images: <https://www.mongodb.com/docs/manual/changeStreams/#change-streams-with-document-pre--and-post-images>
* `collMod` Command: <https://www.mongodb.com/docs/manual/reference/command/collMod/>
