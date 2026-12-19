# IndexedDB

IndexedDB is a browser-based database API that allows web applications to store large amounts of structured data persistently on a user's device.

Unlike Local Storage and Session Storage, which store simple string key-value pairs, IndexedDB supports structured JavaScript data, indexes, transactions, and asynchronous database operations.

IndexedDB is commonly used for:

* Offline-first applications.
* Progressive Web Applications (PWAs).
* Large client-side datasets.
* Cached application data.
* Document and record storage.
* Application synchronization.
* Local data management.
* Browser-based productivity tools.

# 🗁 How IndexedDB Works

IndexedDB stores data in databases associated with a website origin.

A database contains object stores, which organize records.

An object store can contain JavaScript values such as:

* Strings.
* Numbers.
* Objects.
* Arrays.
* Dates.
* Binary data such as `Blob` and `ArrayBuffer`.

IndexedDB uses transactions to manage database operations.

Its API is asynchronous, so database operations do not block the main JavaScript thread while waiting for completion.

# 🗁 IndexedDB Architecture

IndexedDB uses several important concepts.

| Component | Description |
| --- | --- |
| Database | Container for related object stores |
| Object Store | Collection of structured records |
| Record | Individual stored value |
| Key | Identifier used to retrieve a record |
| Key Path | Property used as a record's key |
| Index | Enables efficient lookup using a property |
| Transaction | Groups database operations |
| Request | Represents an individual database operation |
| Cursor | Iterates through records |

Conceptual structure:

```text
MyDatabase
│
├── users
│   ├── Record: { id: 1, name: "Alice" }
│   └── Record: { id: 2, name: "Bob" }
│
├── products
│   ├── Record: { id: 101, name: "Laptop" }
│   └── Record: { id: 102, name: "Keyboard" }
│
└── orders
    ├── Record: { id: 1001, userId: 1 }
    └── Record: { id: 1002, userId: 2 }
```

# 🗁 Opening a Database

Use `indexedDB.open()` to open an existing database or create a new one.

Syntax:

```javascript
const request = indexedDB.open(databaseName, version);
```

Example:

```javascript
const request = indexedDB.open("MyDatabase", 1);

request.onsuccess = (event) => {
  const database = event.target.result;

  console.log("Database opened:", database);
};

request.onerror = (event) => {
  console.error("Database error:", event.target.error);
};
```

If the database does not exist, the browser creates it.

If the requested version is greater than the existing version, the `upgradeneeded` event is triggered.

# 🗁 Creating Object Stores

Object stores are created or modified inside the `upgradeneeded` event.

Example:

```javascript
const request = indexedDB.open("MyDatabase", 1);

request.onupgradeneeded = (event) => {
  const database = event.target.result;

  database.createObjectStore("users", {
    keyPath: "id"
  });
};

request.onsuccess = (event) => {
  console.log("Database ready:", event.target.result);
};
```

The `keyPath` option identifies the property used as the primary key.

For this example, each user record must contain an `id` property.

Example record:

```javascript
{
  id: 1,
  name: "Alice",
  email: "alice@example.com"
}
```

An object store can also use automatically generated keys:

```javascript
database.createObjectStore("products", {
  autoIncrement: true
});
```

# 🗁 Database Versioning

IndexedDB uses version numbers to manage database schema changes.

When a database is opened with a higher version number, the `upgradeneeded` event allows developers to modify its structure.

Example:

```javascript
const request = indexedDB.open("MyDatabase", 2);

request.onupgradeneeded = (event) => {
  const database = event.target.result;

  if (!database.objectStoreNames.contains("products")) {
    database.createObjectStore("products", {
      keyPath: "id"
    });
  }
};
```

Database version changes should be managed carefully.

The `upgradeneeded` event runs during a version-change transaction.

Existing object stores and indexes can be modified or removed during this transaction.

# 🗁 Adding Records

Use `add()` to insert a new record into an object store.

Example:

```javascript
const request = indexedDB.open("MyDatabase", 1);

request.onsuccess = (event) => {
  const database = event.target.result;

  const transaction = database.transaction(
    "users",
    "readwrite"
  );

  const store = transaction.objectStore("users");

  store.add({
    id: 1,
    name: "Alice",
    email: "alice@example.com"
  });

  transaction.oncomplete = () => {
    console.log("User added successfully");
  };

  transaction.onerror = () => {
    console.error("Transaction failed");
  };
};
```

If the key already exists in an object store that uses explicit keys or a key path, `add()` fails with a constraint error.

# 🗁 Updating Records

Use `put()` to insert or update a record.

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.put({
  id: 1,
  name: "Alice Smith",
  email: "alice@example.com"
});
```

Unlike `add()`, `put()` replaces an existing record with the same key or inserts it if the key does not exist.

# 🗁 Reading Records

Use `get()` to retrieve a record by its key.

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const request = store.get(1);

request.onsuccess = () => {
  console.log("User:", request.result);
};
```

If the key does not exist, the result is `undefined`.

# 🗁 Deleting Records

Use `delete()` to remove a record by its key.

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.delete(1);
```

The operation deletes the record whose primary key matches the supplied value.

# 🗁 Clearing Object Stores

Use `clear()` to remove all records from an object store without deleting the object store itself.

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.clear();
```

This operation does not remove the database schema or indexes.

# 🗁 Transactions

A transaction is a mechanism for grouping IndexedDB operations.

Transactions provide atomicity: either the transaction completes successfully, or its changes are rolled back.

Common transaction modes include:

| Mode | Purpose |
| --- | --- |
| `readonly` | Reads existing data |
| `readwrite` | Reads and modifies data |
| `versionchange` | Changes database schema |

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.add({
  id: 2,
  name: "Bob"
});

store.put({
  id: 1,
  name: "Alice Updated"
});

transaction.oncomplete = () => {
  console.log("All operations completed");
};

transaction.onerror = () => {
  console.error("Transaction failed");
};

transaction.onabort = () => {
  console.error("Transaction aborted");
};
```

A transaction should be kept short.

Do not perform unrelated asynchronous operations, such as network requests, while expecting an IndexedDB transaction to remain active. Transactions can become inactive when no database work is pending and control returns to the event loop.

# 🗁 Indexes

Indexes allow developers to retrieve records efficiently using properties other than the primary key.

For example, users may need to be searched by email rather than ID.

Create an index during a database upgrade:

```javascript
const request = indexedDB.open("MyDatabase", 2);

request.onupgradeneeded = (event) => {
  const database = event.target.result;

  const store = database.createObjectStore("users", {
    keyPath: "id"
  });

  store.createIndex("email", "email", {
    unique: true
  });
};
```

The `unique` option prevents multiple records from having the same indexed value.

Retrieve a user by email:

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const emailIndex = store.index("email");

const request = emailIndex.get("alice@example.com");

request.onsuccess = () => {
  console.log(request.result);
};
```

Indexes improve lookup capabilities but require additional storage and maintenance.

# 🗁 Cursors

Cursors allow developers to iterate through records in an object store or index.

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const request = store.openCursor();

request.onsuccess = (event) => {
  const cursor = event.target.result;

  if (cursor) {
    console.log(cursor.value);

    cursor.continue();
  } else {
    console.log("Finished reading records");
  }
};
```

Cursors are useful when processing multiple records without retrieving the entire dataset at once.

# 🗁 Key Ranges

IndexedDB provides `IDBKeyRange` for selecting records within a range of keys.

Common methods include:

| Method | Purpose |
| --- | --- |
| `only(value)` | Matches one exact key |
| `lowerBound(value)` | Matches keys greater than or equal to a lower bound |
| `upperBound(value)` | Matches keys less than or equal to an upper bound |
| `bound(lower, upper)` | Matches keys within a range |

Example:

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const range = IDBKeyRange.bound(1, 10);

const request = store.openCursor(range);

request.onsuccess = (event) => {
  const cursor = event.target.result;

  if (cursor) {
    console.log(cursor.value);

    cursor.continue();
  }
};
```

Key ranges are useful for pagination-like access patterns and filtering records by indexed keys.

# 🗁 Deleting a Database

Use `indexedDB.deleteDatabase()` to remove an entire database.

Example:

```javascript
const request = indexedDB.deleteDatabase("MyDatabase");

request.onsuccess = () => {
  console.log("Database deleted");
};

request.onerror = () => {
  console.error("Database deletion failed");
};

request.onblocked = () => {
  console.warn("Database deletion is blocked");
};
```

Deletion may be blocked while other browser contexts still hold connections to the database.

# 🗁 Closing Database Connections

Use `close()` to close an active database connection.

Example:

```javascript
database.close();
```

Closing connections is important when an application no longer needs the database.

It is especially important during schema upgrades because open connections can block version changes.

Handle version-change notifications:

```javascript
request.onsuccess = (event) => {
  const database = event.target.result;

  database.onversionchange = () => {
    database.close();

    console.log("Database connection closed for upgrade");
  };
};
```

# 🗁 Handling Database Errors

IndexedDB operations can fail for several reasons.

Common errors include:

| Error | Possible Cause |
| --- | --- |
| `ConstraintError` | Duplicate key or unique-index violation |
| `DataError` | Invalid key or data |
| `QuotaExceededError` | Storage quota exceeded |
| `VersionError` | Requested database version is lower than the existing version |
| `AbortError` | Transaction was aborted |
| `NotFoundError` | Requested object store or index does not exist |

Example:

```javascript
const request = store.add({
  id: 1,
  name: "Alice"
});

request.onerror = (event) => {
  console.error(
    "Request failed:",
    event.target.error
  );
};
```

A transaction-level error should also be handled because a failed request may cause the transaction to abort.

# 🗁 IndexedDB and Promises

The native IndexedDB API is event-based.

Developers can wrap individual requests in Promises to make application code easier to organize.

Example:

```javascript
function requestToPromise(request) {
  return new Promise((resolve, reject) => {
    request.onsuccess = () => resolve(request.result);

    request.onerror = () => reject(request.error);
  });
}
```

Usage:

```javascript
async function getUser(database, id) {
  const transaction = database.transaction(
    "users",
    "readonly"
  );

  const store = transaction.objectStore("users");

  return requestToPromise(store.get(id));
}
```

This helper wraps an individual request. It does not replace transaction completion handling.

For larger applications, a dedicated IndexedDB wrapper library can simplify transaction management and provide a Promise-based interface.

# 🗁 IndexedDB Storage Capacity

IndexedDB supports substantially larger datasets than Local Storage and Session Storage.

However, storage capacity is controlled by browser-specific quota policies.

The available space may depend on:

* Browser implementation.
* Available disk space.
* Storage usage by the origin.
* Browser storage policies.
* Device storage conditions.

Inspect storage estimates:

```javascript
navigator.storage.estimate().then((estimate) => {
  console.log("Usage:", estimate.usage);

  console.log("Quota:", estimate.quota);
});
```

Request persistent storage where supported:

```javascript
async function requestPersistentStorage() {
  const granted = await navigator.storage.persist();

  console.log("Persistent storage granted:", granted);
}
```

Persistent storage can reduce the likelihood of automatic eviction, but users and browser policies can still remove data.

# 🗁 IndexedDB and Offline Applications

IndexedDB is especially useful for offline-first applications.

A typical offline workflow:

* Fetch data from a server.
* Store the response data in IndexedDB.
* Read previously stored data when the network is unavailable.
* Update local records while offline.
* Synchronize changes when connectivity returns.

A Service Worker can complement IndexedDB by managing network requests and cached resources.

For example:

```text
Application
    │
    ├── Fetch data from API
    │
    ├── Save structured data in IndexedDB
    │
    ├── Read local data when offline
    │
    └── Synchronize pending changes when online
```

IndexedDB provides structured storage, while Service Workers can provide request interception and offline network behavior.

# 🗁 Practical Example: Complete Database Workflow

The following example creates a database and provides basic user-record operations.

```javascript
function openDatabase() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open("UserDatabase", 1);

    request.onupgradeneeded = (event) => {
      const database = event.target.result;

      database.createObjectStore("users", {
        keyPath: "id",
        autoIncrement: true
      });
    };

    request.onsuccess = () => {
      resolve(request.result);
    };

    request.onerror = () => {
      reject(request.error);
    };
  });
}

async function addUser(database, user) {
  const transaction = database.transaction(
    "users",
    "readwrite"
  );

  const store = transaction.objectStore("users");

  const request = store.add(user);

  return new Promise((resolve, reject) => {
    request.onsuccess = () => {
      resolve(request.result);
    };

    request.onerror = () => {
      reject(request.error);
    };
  });
}

async function getAllUsers(database) {
  const transaction = database.transaction(
    "users",
    "readonly"
  );

  const store = transaction.objectStore("users");

  const request = store.getAll();

  return new Promise((resolve, reject) => {
    request.onsuccess = () => {
      resolve(request.result);
    };

    request.onerror = () => {
      reject(request.error);
    };
  });
}

async function main() {
  const database = await openDatabase();

  await addUser(database, {
    name: "Alice",
    email: "alice@example.com"
  });

  const users = await getAllUsers(database);

  console.log(users);

  database.close();
}

main().catch(console.error);
```

This example demonstrates database initialization, object store creation, record insertion, and record retrieval.

# 🗁 Debugging IndexedDB

Browser Developer Tools provides a visual interface for inspecting IndexedDB databases.

In Chrome:

* Open Developer Tools.
* Select the Application panel.
* Expand Storage.
* Select IndexedDB.
* Choose the database.
* Inspect its object stores.
* View stored records.
* Inspect indexes.
* Add or modify records where supported.
* Delete individual records or databases.

The Console can also be used to inspect database operations and errors.

# 🗁 Best Practices

* Use IndexedDB for structured client-side data.
* Design object stores around application data requirements.
* Choose appropriate primary keys.
* Create indexes for frequently queried properties.
* Use transactions for related database operations.
* Keep transactions short.
* Handle request and transaction errors.
* Close connections when they are no longer needed.
* Handle `versionchange` events.
* Plan database schema upgrades carefully.
* Avoid loading unnecessarily large datasets into memory.
* Handle storage quota and eviction scenarios.
* Validate data before using it in security-sensitive operations.

# 🗁 Key Takeaways

* IndexedDB is a persistent browser database API.
* It stores structured JavaScript data.
* Databases contain object stores.
* Object stores contain records identified by keys.
* Indexes support efficient lookups using additional properties.
* Transactions group database operations and provide atomicity.
* The native API is asynchronous and event-based.
* Cursors and key ranges support efficient record traversal.
* IndexedDB is useful for offline-first applications and large client-side datasets.
* Storage quotas and browser eviction policies still apply.
