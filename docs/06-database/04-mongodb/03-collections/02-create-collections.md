# Creating Collections in MongoDB

MongoDB provides several ways to create collections, depending on the application's requirements.

Collections can be created automatically when data is inserted or explicitly using `db.createCollection()`.

Explicit creation is useful when a collection requires specific configuration, such as schema validation, capped storage, collation, or time-series options.

This document covers collection creation methods, supported options, validation configuration, and practical collection management.

# 🗁 Creating a Collection with `db.createCollection()`

The `db.createCollection()` method explicitly creates a collection in the current database.

Syntax:

```javascript
db.createCollection(name, options);
```

Parameters:

| Parameter | Description |
| --- | --- |
| `name` | Name of the collection |
| `options` | Optional collection configuration document |

Create a collection:

```javascript
db.createCollection("users");
```

Create additional collections:

```javascript
db.createCollection("products");

db.createCollection("orders");

db.createCollection("payments");
```

Verify the collections:

```javascript
show collections
```

# 🗁 Creating a Collection Implicitly

MongoDB can automatically create a collection when an operation first writes to a collection that does not exist.

Example:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com"
});
```

If `users` does not exist, MongoDB creates it during the insertion operation.

You can also create a collection implicitly using an update with `upsert: true`:

```javascript
db.products.updateOne(
  {
    sku: "KB-001"
  },
  {
    $set: {
      name: "Keyboard",
      price: 1500
    }
  },
  {
    upsert: true
  }
);
```

If the collection does not exist, MongoDB creates it as part of the write operation.

Implicit creation is convenient when no special collection configuration is required.

# 🗁 Creating a Collection with Options

The second argument of `db.createCollection()` accepts configuration options.

General structure:

```javascript
db.createCollection("collectionName", {
  optionName: optionValue
});
```

Common collection options include:

| Option | Purpose |
| --- | --- |
| `capped` | Creates a capped collection |
| `size` | Specifies the maximum allocated size for a capped collection |
| `max` | Specifies the maximum number of documents in a capped collection |
| `validator` | Defines document validation rules |
| `validationLevel` | Controls when validation is applied |
| `validationAction` | Determines how validation failures are handled |
| `collation` | Defines language-specific string comparison rules |
| `timeseries` | Configures a time-series collection |
| `expireAfterSeconds` | Configures automatic expiration for supported time-series collections |
| `storageEngine` | Specifies collection-level storage engine options where supported |

Available options depend on the collection type and MongoDB server version.

# 🗁 Creating a Capped Collection

A capped collection is a fixed-size collection that preserves insertion order.

When the allocated space is exhausted, MongoDB reuses space by removing older documents as new documents are inserted.

Create a capped collection:

```javascript
db.createCollection("logs", {
  capped: true,
  size: 1048576
});
```

The `size` value is specified in bytes.

The example creates a collection with an allocated size of approximately 1 MiB.

Specify a maximum document count:

```javascript
db.createCollection("events", {
  capped: true,
  size: 10485760,
  max: 10000
});
```

This collection is limited by both its allocated size and maximum document count.

Inspect the collection:

```javascript
db.getCollectionInfos({
  name: "events"
});
```

Capped collections are useful for:

* Bounded logging.
* Recent event records.
* Temporary event history.
* Workloads requiring insertion-order preservation.

Important characteristics:

* Documents are returned in insertion order when using natural order.
* Existing documents cannot be removed individually using ordinary deletion operations.
* Updates cannot increase document size.
* Old documents are automatically removed as space is reused.
* Capped collections do not provide precise time-based expiration.

Use a regular collection with a TTL index when expiration must be based on a document's date field.

# 🗁 Creating a Collection with Schema Validation

MongoDB supports JSON Schema-based validation through `$jsonSchema`.

Validation allows a collection to enforce a consistent document structure.

Example:

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "email",
        "age"
      ],
      properties: {
        name: {
          bsonType: "string",
          description: "User name is required"
        },
        email: {
          bsonType: "string",
          description: "Email must be a string"
        },
        age: {
          bsonType: "int",
          minimum: 18
        },
        isActive: {
          bsonType: "bool"
        }
      }
    }
  }
});
```

The collection requires:

* `name` as a string.
* `email` as a string.
* `age` as a 32-bit integer of at least 18.
* `isActive`, when supplied, as a Boolean.

Insert a valid document:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: NumberInt(25),
  isActive: true
});
```

Attempt an invalid insertion:

```javascript
db.users.insertOne({
  name: "Bob",
  email: "bob@example.com",
  age: NumberInt(15)
});
```

The second insertion fails validation because the age is below the minimum.

# 🗁 Required Fields and Optional Fields

The `required` property defines which fields must exist in a document.

Example:

```javascript
{
  $jsonSchema: {
    bsonType: "object",
    required: [
      "name",
      "email"
    ],
    properties: {
      name: {
        bsonType: "string"
      },
      email: {
        bsonType: "string"
      },
      phone: {
        bsonType: "string"
      }
    }
  }
}
```

In this example:

* `name` is required.
* `email` is required.
* `phone` is optional.

Optional fields can still be validated when present.

# 🗁 Validating Nested Documents

MongoDB schema validation can also validate embedded documents and arrays.

Example:

```javascript
db.createCollection("employees", {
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
        },
        skills: {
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
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  skills: [
    "JavaScript",
    "TypeScript",
    "MongoDB"
  ]
}
```

The validator checks both the outer document and its nested structures.

# 🗁 Validation Levels

MongoDB provides `validationLevel` to control how validation applies to insert and update operations.

| Level | Description |
| --- | --- |
| `strict` | Applies validation to all inserts and updates |
| `moderate` | Applies validation to inserts and updates of documents that already satisfy validation |

**Strict validation**

```javascript
db.createCollection("strict_users", {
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
  validationLevel: "strict"
});
```

This is the default validation level.

**Moderate validation**

```javascript
db.createCollection("moderate_users", {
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
  validationLevel: "moderate"
});
```

Moderate validation is useful when introducing validation rules to an existing collection containing older documents that do not satisfy the new rules.

# 🗁 Validation Actions

The `validationAction` option determines what MongoDB does when a document fails validation.

| Action | Behavior |
| --- | --- |
| `error` | Rejects the write operation |
| `warn` | Allows the write and logs a validation warning |

**Error mode**

```javascript
db.createCollection("products", {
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
  validationAction: "error"
});
```

**Warning mode**

```javascript
db.createCollection("products_legacy", {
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

Warning mode allows invalid documents to be written while recording validation warnings.

It can be useful during gradual schema migration.

The default validation action is `error`.

# 🗁 Creating a Collection with Collation

Collation defines language-specific string comparison and sorting behavior.

Example:

```javascript
db.createCollection("case_insensitive_users", {
  collation: {
    locale: "en",
    strength: 2
  }
});
```

With this collation, string comparisons generally ignore letter-case differences.

Insert documents:

```javascript
db.case_insensitive_users.insertMany([
  {
    name: "Alice"
  },
  {
    name: "ALICE"
  },
  {
    name: "alice"
  }
]);
```

Query:

```javascript
db.case_insensitive_users.find({
  name: "alice"
});
```

The collection's default collation applies to operations that do not specify another collation.

A collection can also use a different collation for a particular query when needed.

# 🗁 Creating a Time-Series Collection

MongoDB supports specialized time-series collections for storing measurements and events associated with time.

They are useful for:

* Monitoring systems.
* IoT devices.
* Sensor measurements.
* Application metrics.
* Financial time-series data.

Create a time-series collection:

```javascript
db.createCollection("sensor_readings", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "minutes"
  }
});
```

The options have the following meanings:

| Option | Description |
| --- | --- |
| `timeField` | Field containing the measurement timestamp |
| `metaField` | Optional field containing metadata about the measurement |
| `granularity` | Describes the approximate interval between measurements |

Insert a measurement:

```javascript
db.sensor_readings.insertOne({
  timestamp: new Date(),
  metadata: {
    sensorId: "sensor-001",
    location: "Dhaka"
  },
  temperature: 28.5,
  humidity: 65
});
```

Insert multiple measurements:

```javascript
db.sensor_readings.insertMany([
  {
    timestamp: ISODate("2026-11-24T08:00:00Z"),
    metadata: {
      sensorId: "sensor-001"
    },
    temperature: 28.5
  },
  {
    timestamp: ISODate("2026-11-24T08:01:00Z"),
    metadata: {
      sensorId: "sensor-001"
    },
    temperature: 28.7
  }
]);
```

Query measurements:

```javascript
db.sensor_readings.find({
  "metadata.sensorId": "sensor-001",
  timestamp: {
    $gte: ISODate("2026-11-24T08:00:00Z"),
    $lt: ISODate("2026-11-24T09:00:00Z")
  }
});
```

MongoDB stores time-series measurements using an optimized internal representation.

Time-series collections have specialized indexing, update, and deletion behavior. They should be designed around the expected time ranges and metadata access patterns.

# 🗁 Configuring Time-Series Expiration

Time-series collections support automatic expiration through `expireAfterSeconds`.

Example:

```javascript
db.createCollection("temporary_metrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "minutes"
  },
  expireAfterSeconds: 86400
});
```

The configured expiration period is 86,400 seconds, or 24 hours.

MongoDB automatically removes expired time-series data according to its expiration mechanism.

Expiration is not an exact real-time deletion guarantee. Cleanup occurs asynchronously.

# 🗁 Creating a Collection with an Explicit Storage Engine

MongoDB supports collection-level storage engine options through the `storageEngine` option where the selected storage engine exposes configurable collection settings.

Example structure:

```javascript
db.createCollection("application_data", {
  storageEngine: {
    wiredTiger: {
      configString: "block_compressor=zstd"
    }
  }
});
```

Storage engine options are specialized and depend on the server version and storage engine configuration.

For most application development, the default WiredTiger configuration is sufficient.

Avoid changing low-level storage settings without understanding their operational consequences.

# 🗁 Creating Collections Programmatically

Applications can create collections through MongoDB drivers.

Example using the official Node.js driver:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017"
);

async function main() {
  try {
    await client.connect();

    const db = client.db("ecommerce");

    await db.createCollection("users");

    console.log("Collection created");
  } finally {
    await client.close();
  }
}

main().catch(console.error);
```

Create a collection with validation:

```javascript
await db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "price"],
      properties: {
        name: {
          bsonType: "string"
        },
        price: {
          bsonType: ["double", "decimal", "int", "long"],
          minimum: 0
        }
      }
    }
  }
});
```

The driver exposes MongoDB collection creation through the database object's `createCollection()` method.

# 🗁 Handling Existing Collections

Calling `createCollection()` for a name that already exists normally results in an error.

You can inspect the collection before creating it.

```javascript
const collectionInfo = db.getCollectionInfos({
  name: "users"
});

if (collectionInfo.length === 0) {
  db.createCollection("users");
}
```

This avoids attempting to create a collection that already exists.

For application code, handle concurrent creation attempts and existing-namespace errors appropriately. Checking first does not eliminate race conditions between separate application processes.

# 🗁 Creating Collections with `create` Command

MongoDB also supports collection creation through the database command interface.

Example:

```javascript
db.runCommand({
  create: "users"
});
```

Create a capped collection:

```javascript
db.runCommand({
  create: "logs",
  capped: true,
  size: 1048576
});
```

The `db.createCollection()` method is generally more convenient for normal MongoDB Shell usage.

The command interface is useful when working with lower-level database commands.

# 🗁 Choosing the Right Collection Type

| Requirement | Suitable Collection |
| --- | --- |
| General application records | Regular collection |
| Bounded insertion-ordered logs | Capped collection |
| Sensor and measurement data | Time-series collection |
| Read-only query representation | View |

Choose a collection type based on the workload rather than using specialized collections unnecessarily.

# 🗁 Practical Example: Complete Database Setup

Create a database:

```javascript
use ecommerce
```

Create a users collection with validation:

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "email"
      ],
      properties: {
        name: {
          bsonType: "string"
        },
        email: {
          bsonType: "string"
        },
        age: {
          bsonType: "int",
          minimum: 18
        }
      }
    }
  }
});
```

Create a products collection:

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: [
        "name",
        "price"
      ],
      properties: {
        name: {
          bsonType: "string"
        },
        price: {
          bsonType: ["int", "long", "double", "decimal"],
          minimum: 0
        }
      }
    }
  }
});
```

Create a capped logs collection:

```javascript
db.createCollection("logs", {
  capped: true,
  size: 5242880,
  max: 10000
});
```

Create a time-series collection:

```javascript
db.createCollection("system_metrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "server",
    granularity: "seconds"
  }
});
```

Inspect the collections:

```javascript
show collections
```

Inspect collection configuration:

```javascript
db.getCollectionInfos();
```

Insert valid user data:

```javascript
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: NumberInt(25)
});
```

The database now contains collections configured for different application workloads.

# 🗁 Common Collection Creation Mistakes

**Creating collections unnecessarily**

MongoDB can create ordinary collections automatically when data is first inserted. Explicit creation is most useful when configuration is required.

**Using the wrong collection type**

A capped collection is not a general replacement for a regular collection. Its deletion and update behavior is specialized.

**Overly restrictive validation**

Validation rules should reflect actual application requirements and should be introduced carefully when existing data is involved.

**Ignoring BSON types**

Validation should use appropriate BSON types, particularly when applications use explicit integer and decimal representations.

**Using time-series collections for unrelated data**

Time-series collections are designed for timestamp-oriented measurements and should not be used as a default collection type.

**Ignoring expiration behavior**

Time-series expiration and TTL cleanup are asynchronous. Applications should not depend on deletion occurring at an exact second.

**Assuming a collection creation check is race-free**

Concurrent application processes can attempt to create the same collection. Handle existing-collection errors appropriately.

# 🗁 Practical Exercises

**Exercise: Create Regular Collections**

Create a database named `school`.

Create these collections:

* `students`
* `teachers`
* `courses`
* `enrollments`

Inspect the resulting collection list.

**Exercise: Create a Validated Collection**

Create an `employees` collection with these rules:

* `name` must be a string.
* `email` must be a string.
* `salary` must be a numeric BSON type.
* `age` must be an integer of at least 18.

Insert valid and invalid documents.

Observe the validation behavior.

**Exercise: Experiment with Validation Levels**

Create one collection using `strict` validation and another using `moderate` validation.

Test insert and update operations with documents that do not satisfy the validator.

Compare the results.

**Exercise: Create a Capped Collection**

Create a capped collection with a small maximum size.

Insert enough documents to exceed its capacity.

Observe how older documents are removed as new documents are inserted.

**Exercise: Create a Time-Series Collection**

Create a collection for server metrics.

Insert measurements containing:

* Timestamp.
* Server identifier.
* CPU usage.
* Memory usage.

Query measurements for a specific server and time range.

**Exercise: Create a Collection with Collation**

Create a collection using case-insensitive collation.

Insert strings with different letter casing.

Compare query results with and without an explicit collation.

**Exercise: Create Collections Using Node.js**

Use the MongoDB Node.js driver to:

* Connect to MongoDB.
* Create a database handle.
* Create a collection.
* Apply validation rules.
* Handle an existing collection error.
* Close the connection.

# 🗁 Knowledge Check

* What is the purpose of `db.createCollection()`?
* What is the difference between explicit and implicit collection creation?
* Which option creates a capped collection?
* What does the `size` option represent?
* What is the purpose of the `max` option?
* How does MongoDB schema validation work?
* What is the difference between `strict` and `moderate` validation?
* What is the difference between `error` and `warn` validation actions?
* How does collection collation affect string comparisons?
* What are `timeField` and `metaField` in a time-series collection?
* What is the purpose of `expireAfterSeconds`?
* How can a Node.js application create a collection?
* What happens when an application attempts to create an existing collection?

# 🗁 Key Takeaways

* MongoDB supports both explicit and implicit collection creation.
* `db.createCollection()` allows collections to be configured before application data is inserted.
* Collection options support validation, collation, capped storage, and time-series workloads.
* JSON Schema validation helps enforce consistent document structures.
* Validation levels and actions control how MongoDB handles invalid documents.
* Capped collections provide bounded insertion-ordered storage.
* Time-series collections are optimized for timestamp-oriented measurements.
* MongoDB drivers expose collection creation through database APIs.
* Collection configuration should reflect application access patterns and operational requirements.

# 🗁 Further Reading

* `db.createCollection()`: <https://www.mongodb.com/docs/manual/reference/method/db.createCollection/>
* Create Collections: <https://www.mongodb.com/docs/manual/core/databases-and-collections/>
* JSON Schema Validation: <https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/>
* Validation Levels: <https://www.mongodb.com/docs/manual/core/schema-validation/specify-validation-level/>
* Validation Actions: <https://www.mongodb.com/docs/manual/core/schema-validation/handle-invalid-documents/>
* Capped Collections: <https://www.mongodb.com/docs/manual/core/capped-collections/>
* Time-Series Collections: <https://www.mongodb.com/docs/manual/core/timeseries-collections/>
* Collation: <https://www.mongodb.com/docs/manual/reference/collation/>
* Node.js Driver Collection Management: <https://www.mongodb.com/docs/drivers/node/current/databases-collections/>
