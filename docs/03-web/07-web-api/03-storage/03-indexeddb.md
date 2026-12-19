# IndexedDB

IndexedDB is a browser API for storing structured data in a client-side database. It provides asynchronous, transactional storage for applications that need to manage more data than Web Storage can reasonably handle.

Unlike `localStorage` and `sessionStorage`, IndexedDB can store structured JavaScript values, including objects, arrays, dates, and binary data such as `Blob` and `File`.

It is commonly used for:

* Offline-first applications.
* Caching structured application data.
* Storing user-generated content.
* Managing large collections of records.
* Saving application state across browser sessions.
* Supporting Progressive Web Apps (PWAs).

# 🗁 IndexedDB Architecture

IndexedDB organizes data using databases, object stores, records, indexes, and transactions.

| Concept | Description |
| --- | --- |
| Database | A container for related object stores. |
| Object Store | A collection of records, similar to a database table. |
| Record | An individual stored JavaScript value. |
| Key | A unique identifier used to retrieve records. |
| Key Path | A property used as a record's key. |
| Index | A secondary lookup structure for querying records by a property. |
| Transaction | A group of database operations executed within a defined scope. |
| Cursor | A mechanism for iterating through matching records. |

An IndexedDB database can contain multiple object stores.

For example, an application might use:

```text
ApplicationDatabase
├── users
├── products
├── orders
└── settings
```

Each object store contains records.

# 🗁 Accessing IndexedDB

The browser exposes IndexedDB through the `indexedDB` property.

```javascript
const database = window.indexedDB;
```

You can check whether the API is available:

```javascript
if ("indexedDB" in window) {
  console.log("IndexedDB is supported.");
} else {
  console.log("IndexedDB is not supported.");
}
```

IndexedDB is asynchronous. Database operations generally return request objects rather than immediately returning their results.

# 🗁 Opening a Database

Use `indexedDB.open()` to open an existing database or create a new one.

```javascript
const request = indexedDB.open("ApplicationDB", 1);
```

The second argument represents the database version.

If the database does not exist, the browser creates it. The `upgradeneeded` event is triggered so you can define its initial schema.

```javascript
const request = indexedDB.open("ApplicationDB", 1);

request.addEventListener("upgradeneeded", (event) => {
  const database = event.target.result;

  database.createObjectStore("users", {
    keyPath: "id",
    autoIncrement: true,
  });
});

request.addEventListener("success", (event) => {
  const database = event.target.result;

  console.log("Database opened:", database.name);
});

request.addEventListener("error", (event) => {
  console.error("Database error:", event.target.error);
});
```

Important database request events:

| Event | Purpose |
| --- | --- |
| `upgradeneeded` | Creates or modifies the database schema. |
| `success` | Indicates that the database connection opened successfully. |
| `error` | Indicates that opening the database failed. |
| `blocked` | Indicates that another connection prevents a requested version upgrade or deletion. |

# 🗁 Database Versioning

IndexedDB uses integer versions to manage schema changes.

When you open a database with a higher version, the browser triggers `upgradeneeded`.

```javascript
const request = indexedDB.open("ApplicationDB", 2);

request.addEventListener("upgradeneeded", (event) => {
  const database = event.target.result;

  if (!database.objectStoreNames.contains("products")) {
    database.createObjectStore("products", {
      keyPath: "id",
      autoIncrement: true,
    });
  }
});
```

Use version upgrades to:

* Create new object stores.
* Delete existing object stores.
* Create or remove indexes.
* Modify the database schema.

Schema changes must happen inside a version-change transaction, typically within the `upgradeneeded` event.

Do not attempt to create object stores during ordinary read-write transactions.

# 🗁 Object Stores

An object store is similar to a table in a relational database, but it stores JavaScript values rather than relational rows.

Create an object store using `createObjectStore()`.

```javascript
const request = indexedDB.open("ApplicationDB", 1);

request.addEventListener("upgradeneeded", (event) => {
  const database = event.target.result;

  const users = database.createObjectStore("users", {
    keyPath: "id",
  });
});
```

You can configure an object store with different key strategies.

**Using a key path**

```javascript
database.createObjectStore("users", {
  keyPath: "id",
});
```

Records provide their own keys through the specified property.

```javascript
{
  id: 101,
  name: "John",
  email: "john@example.com"
}
```

**Using auto-increment**

```javascript
database.createObjectStore("users", {
  keyPath: "id",
  autoIncrement: true,
});
```

IndexedDB automatically generates numeric keys when records do not provide one.

**Using external keys**

```javascript
database.createObjectStore("users");
```

Without a key path, you provide the key separately when inserting records.

```javascript
const transaction = database.transaction("users", "readwrite");
const store = transaction.objectStore("users");

store.add(
  {
    name: "John",
    email: "john@example.com",
  },
  101
);
```

# 🗁 Transactions

Every database operation happens inside a transaction.

A transaction defines:

* Which object stores can be accessed.
* Whether operations can read or modify records.
* The lifetime of a group of operations.
* Whether the operations are committed or aborted.

Create a transaction using `database.transaction()`.

```javascript
const transaction = database.transaction(
  ["users"],
  "readwrite"
);

const store = transaction.objectStore("users");
```

IndexedDB supports these transaction modes:

| Mode | Purpose |
| --- | --- |
| `readonly` | Reads records without modifying them. |
| `readwrite` | Reads, inserts, updates, and deletes records. |
| `versionchange` | Performs database schema changes during upgrades. |

Example of a read-only transaction:

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");
```

Example of a read-write transaction:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");
```

Transactions provide atomicity: their operations are committed together or rolled back if the transaction aborts.

# 🗁 Adding Records

Use `add()` to insert a new record.

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

const request = store.add({
  id: 101,
  name: "John",
  email: "john@example.com",
});

request.addEventListener("success", () => {
  console.log("Record added.");
});

request.addEventListener("error", () => {
  console.error("Unable to add record.");
});
```

The `add()` method fails if the specified key already exists.

# 🗁 Updating Records

Use `put()` to insert or update a record.

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.put({
  id: 101,
  name: "John Smith",
  email: "john@example.com",
});
```

If the key already exists, the record is replaced. If it does not exist, a new record is inserted.

The difference between `add()` and `put()`:

| Method | Behavior |
| --- | --- |
| `add()` | Inserts a new record and fails if the key exists. |
| `put()` | Inserts a new record or replaces an existing record. |

# 🗁 Reading Records

Use `get()` to retrieve a record by its key.

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const request = store.get(101);

request.addEventListener("success", () => {
  console.log(request.result);
});
```

If no matching record exists, the result is `undefined`.

Use `getAll()` to retrieve multiple records.

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const request = store.getAll();

request.addEventListener("success", () => {
  console.log(request.result);
});
```

You can also retrieve keys without retrieving complete records:

```javascript
const request = store.getAllKeys();

request.addEventListener("success", () => {
  console.log(request.result);
});
```

Use `count()` to count records.

```javascript
const request = store.count();

request.addEventListener("success", () => {
  console.log("Total users:", request.result);
});
```

For large datasets, avoid retrieving every record unnecessarily. Use indexes, key ranges, or cursors to retrieve only the data you need.

# 🗁 Deleting Records

Use `delete()` to remove a record by its key.

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.delete(101);
```

Use `clear()` to remove every record from an object store.

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.clear();
```

`clear()` removes records but does not delete the object store itself.

# 🗁 Request Events and Transaction Events

IndexedDB distinguishes between an individual request completing and a transaction committing.

A request's `success` event means that its individual operation succeeded. It does not necessarily mean the transaction has committed.

Use transaction events to determine the final transaction outcome.

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

store.add({
  id: 102,
  name: "Alice",
  email: "alice@example.com",
});

transaction.addEventListener("complete", () => {
  console.log("Transaction committed successfully.");
});

transaction.addEventListener("error", (event) => {
  console.error("Transaction error:", event.target.error);
});

transaction.addEventListener("abort", () => {
  console.error("Transaction was aborted.");
});
```

Important events:

| Event | Meaning |
| --- | --- |
| Request `success` | An individual operation succeeded. |
| Request `error` | An individual operation failed. |
| Transaction `complete` | All transaction operations committed. |
| Transaction `error` | An error occurred during the transaction. |
| Transaction `abort` | The transaction was rolled back. |

An operation error can cause its transaction to abort unless the error is handled and the transaction is allowed to continue.

You can explicitly abort a transaction:

```javascript
transaction.abort();
```

# 🗁 Creating Indexes

An index allows records to be queried using properties other than their primary keys.

For example, a `users` object store may use `id` as its primary key while also supporting lookups by email.

Create an index during a database upgrade:

```javascript
const request = indexedDB.open("ApplicationDB", 2);

request.addEventListener("upgradeneeded", (event) => {
  const database = event.target.result;

  const users = event.target.transaction.objectStore("users");

  users.createIndex("email", "email", {
    unique: true,
  });
});
```

Index configuration:

| Option | Description |
| --- | --- |
| `unique: true` | Prevents duplicate indexed values. |
| `unique: false` | Allows duplicate indexed values. |
| `multiEntry: true` | Creates index entries for each item in an array-valued property. |

For example, a product record might contain:

```javascript
{
  id: 1,
  name: "Laptop",
  category: "Electronics",
  tags: ["computer", "portable", "hardware"]
}
```

An index on `tags` with `multiEntry: true` makes individual array values searchable through that index.

# 🗁 Querying Through Indexes

Access an index through `objectStore.index()`.

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const emailIndex = store.index("email");

const request = emailIndex.get("john@example.com");

request.addEventListener("success", () => {
  console.log(request.result);
});
```

Use `getAll()` to retrieve all records matching an indexed value:

```javascript
const request = emailIndex.getAll("john@example.com");
```

If the indexed property is not unique, multiple records can match the same value.

# 🗁 Key Ranges

`IDBKeyRange` allows you to define ranges of keys when retrieving records.

Common methods include:

| Method | Purpose |
| --- | --- |
| `only(value)` | Matches exactly one key value. |
| `lowerBound(value)` | Matches keys greater than or equal to a value. |
| `upperBound(value)` | Matches keys less than or equal to a value. |
| `bound(lower, upper)` | Matches keys within a range. |

Example:

```javascript
const transaction = database.transaction(
  "products",
  "readonly"
);

const store = transaction.objectStore("products");

const range = IDBKeyRange.bound(100, 500);

const request = store.getAll(range);

request.addEventListener("success", () => {
  console.log(request.result);
});
```

You can exclude boundary values when creating ranges:

```javascript
const range = IDBKeyRange.bound(
  100,
  500,
  true,
  true
);
```

The two Boolean arguments exclude the lower and upper boundaries, respectively.

# 🗁 Using Cursors

Cursors allow you to iterate through records without loading the entire object store into memory.

```javascript
const transaction = database.transaction(
  "users",
  "readonly"
);

const store = transaction.objectStore("users");

const request = store.openCursor();

request.addEventListener("success", (event) => {
  const cursor = event.target.result;

  if (cursor) {
    console.log(cursor.key, cursor.value);

    cursor.continue();
  } else {
    console.log("Finished reading records.");
  }
});
```

A cursor provides access to:

* `cursor.key`: The current record's key.
* `cursor.value`: The current record's value.
* `cursor.continue()`: Moves to the next matching record.
* `cursor.advance(count)`: Moves forward by a specified number of records.
* `cursor.delete()`: Deletes the current record.
* `cursor.update(value)`: Updates the current record.

Cursors are useful for:

* Processing large datasets.
* Iterating over key ranges.
* Filtering records.
* Updating or deleting matching records.

# 🗁 Storing Structured Data

IndexedDB uses the structured clone algorithm to store and retrieve supported JavaScript values.

Examples include:

```javascript
const user = {
  id: 101,
  name: "John",
  age: 30,
  active: true,
  createdAt: new Date(),
  preferences: {
    theme: "dark",
    notifications: true,
  },
  tags: ["developer", "designer"],
};
```

IndexedDB supports many structured data types, including:

* Strings and numbers.
* Booleans and `null`.
* Arrays and plain objects.
* `Date` objects.
* `Blob` and `File`.
* `ArrayBuffer` and typed arrays.
* Other structured-cloneable values.

Functions and DOM nodes cannot be stored through structured cloning. Some other JavaScript values also have cloning restrictions.

IndexedDB is therefore more flexible than Web Storage, which stores string values only.

# 🗁 Using Promises and Async/Await

The native IndexedDB API uses event-based requests. You can wrap requests in Promises to make application code easier to read.

A basic request wrapper:

```javascript
function requestToPromise(request) {
  return new Promise((resolve, reject) => {
    request.addEventListener("success", () => {
      resolve(request.result);
    });

    request.addEventListener("error", () => {
      reject(request.error);
    });
  });
}
```

You can also wrap transaction completion:

```javascript
function transactionToPromise(transaction) {
  return new Promise((resolve, reject) => {
    transaction.addEventListener("complete", resolve);

    transaction.addEventListener("abort", () => {
      reject(transaction.error ?? new Error("Transaction aborted"));
    });

    transaction.addEventListener("error", () => {
      reject(transaction.error ?? new Error("Transaction failed"));
    });
  });
}
```

Example usage:

```javascript
async function getUser(database, id) {
  const transaction = database.transaction(
    "users",
    "readonly"
  );

  const store = transaction.objectStore("users");

  const request = store.get(id);

  const result = await requestToPromise(request);

  await transactionToPromise(transaction);

  return result;
}
```

**Important transaction lifecycle consideration**

IndexedDB transactions are designed to be short-lived. A transaction may become inactive and commit automatically when it has no pending database requests and the current event loop work finishes.

Avoid performing unrelated asynchronous work between database requests inside the same transaction.

Problematic pattern:

```javascript
const transaction = database.transaction(
  "users",
  "readwrite"
);

const store = transaction.objectStore("users");

const user = await requestToPromise(store.get(101));

// An unrelated asynchronous operation may allow
// the transaction to become inactive.

await fetch("/api/something");

store.put({
  ...user,
  active: false,
});
```

The final database operation may fail because the transaction is no longer active.

Prefer completing unrelated asynchronous work before opening the transaction:

```javascript
async function updateUser(database, id) {
  const response = await fetch("/api/user-status");
  const status = await response.json();

  const transaction = database.transaction(
    "users",
    "readwrite"
  );

  const store = transaction.objectStore("users");

  const request = store.get(id);

  request.addEventListener("success", () => {
    const user = request.result;

    if (!user) return;

    store.put({
      ...user,
      active: status.active,
    });
  });

  await transactionToPromise(transaction);
}
```

For more complex applications, a dedicated IndexedDB wrapper library can simplify request handling and transaction management.

# 🗁 A Practical IndexedDB Example

The following example creates a task database and supports inserting, retrieving, updating, and deleting tasks.

**Database setup**

```javascript
function openTaskDatabase() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open("TaskDatabase", 1);

    request.addEventListener("upgradeneeded", (event) => {
      const database = event.target.result;

      if (!database.objectStoreNames.contains("tasks")) {
        const store = database.createObjectStore("tasks", {
          keyPath: "id",
          autoIncrement: true,
        });

        store.createIndex("completed", "completed");
      }
    });

    request.addEventListener("success", () => {
      resolve(request.result);
    });

    request.addEventListener("error", () => {
      reject(request.error);
    });

    request.addEventListener("blocked", () => {
      console.error("Database upgrade is blocked.");
    });
  });
}
```

**Insert a task**

```javascript
async function addTask(database, title) {
  const transaction = database.transaction(
    "tasks",
    "readwrite"
  );

  const store = transaction.objectStore("tasks");

  store.add({
    title,
    completed: false,
    createdAt: new Date(),
  });

  await transactionToPromise(transaction);
}
```

**Retrieve all tasks**

```javascript
async function getTasks(database) {
  const transaction = database.transaction(
    "tasks",
    "readonly"
  );

  const store = transaction.objectStore("tasks");

  const tasks = await requestToPromise(store.getAll());

  await transactionToPromise(transaction);

  return tasks;
}
```

**Update a task**

```javascript
async function updateTask(database, id, title) {
  const transaction = database.transaction(
    "tasks",
    "readwrite"
  );

  const store = transaction.objectStore("tasks");

  const request = store.get(id);

  request.addEventListener("success", () => {
    const task = request.result;

    if (!task) return;

    store.put({
      ...task,
      title,
    });
  });

  await transactionToPromise(transaction);
}
```

**Delete a task**

```javascript
async function deleteTask(database, id) {
  const transaction = database.transaction(
    "tasks",
    "readwrite"
  );

  const store = transaction.objectStore("tasks");

  store.delete(id);

  await transactionToPromise(transaction);
}
```

**Using the database**

```javascript
async function main() {
  const database = await openTaskDatabase();

  await addTask(database, "Learn IndexedDB");
  await addTask(database, "Build an offline application");

  const tasks = await getTasks(database);

  console.log(tasks);

  await updateTask(database, 1, "Master IndexedDB");

  await deleteTask(database, 2);

  database.close();
}

main().catch(console.error);
```

# 🗁 Closing Database Connections

Close a database connection when it is no longer needed.

```javascript
database.close();
```

Closing a connection prevents it from accepting new transactions, but existing transactions can finish.

This is particularly important during database upgrades.

If another browser context opens the same database with a higher version, existing connections may prevent the upgrade from proceeding.

Listen for the `versionchange` event:

```javascript
database.addEventListener("versionchange", () => {
  console.log("Database version changed.");

  database.close();
});
```

This allows other tabs or browser contexts to upgrade the database.

You can also listen for a blocked upgrade request:

```javascript
request.addEventListener("blocked", () => {
  console.log("Close other database connections to continue.");
});
```

# 🗁 Deleting a Database

Use `indexedDB.deleteDatabase()` to delete an entire database.

```javascript
const request = indexedDB.deleteDatabase("ApplicationDB");

request.addEventListener("success", () => {
  console.log("Database deleted.");
});

request.addEventListener("error", () => {
  console.error("Database deletion failed.");
});

request.addEventListener("blocked", () => {
  console.error("Database deletion is blocked by another connection.");
});
```

Close existing connections before deleting a database to avoid blocked operations.

# 🗁 Storage Quotas and Persistence

IndexedDB storage is subject to browser-specific storage quotas and eviction policies.

The browser manages available storage based on factors such as:

* Available device storage.
* Browser implementation.
* Origin storage usage.
* Storage pressure.
* Whether storage is persistent.

Use the Storage Manager API to inspect storage usage:

```javascript
async function inspectStorage() {
  const estimate = await navigator.storage.estimate();

  console.log("Usage:", estimate.usage);
  console.log("Quota:", estimate.quota);
}
```

Request persistent storage when an application has a legitimate need to reduce the risk of automatic eviction:

```javascript
async function requestPersistentStorage() {
  const isPersistent = await navigator.storage.persist();

  console.log("Persistent storage granted:", isPersistent);
}
```

A browser may grant or deny the request according to its own policies.

Persistent storage does not prevent users from manually clearing site data.

# 🗁 Inspecting IndexedDB in DevTools

Modern browser developer tools allow you to inspect IndexedDB databases.

In Chromium-based browsers:

* Open Developer Tools.
* Navigate to the Application panel.
* Expand Storage.
* Select IndexedDB.
* Choose the database and object store.
* Inspect records and indexes.

You can use this interface to:

* Inspect stored records.
* Verify database schemas.
* Check object store contents.
* Debug unexpected data.
* Clear stored data during development.

# 🗁 IndexedDB vs Web Storage

| Feature | IndexedDB | Local Storage | Session Storage |
| --- | --- | --- | --- |
| Storage model | Structured database | Key-value | Key-value |
| Data format | Structured-cloneable values | Strings | Strings |
| API behavior | Asynchronous | Synchronous | Synchronous |
| Data capacity | Generally larger | Smaller | Smaller |
| Indexes | Supported | Not supported | Not supported |
| Transactions | Supported | Not supported | Not supported |
| Object stores | Supported | Not supported | Not supported |
| Typical use | Structured application data | Small persistent settings | Tab-scoped temporary data |

Use IndexedDB when an application needs structured storage, larger datasets, indexes, or transactional operations.

Use Web Storage when a small amount of simple string-based data is sufficient.

# 🗁 Security Considerations

IndexedDB is scoped to the browser origin.

An origin consists of the scheme, hostname, and port.

For example:

```text
https://example.com
https://app.example.com
http://example.com
```

These are different origins and have separate storage areas.

Important security considerations:

* Do not store passwords, authentication secrets, or sensitive credentials in IndexedDB.
* Treat stored records as untrusted input.
* Validate data before using it in application logic.
* Avoid inserting stored values into HTML without appropriate sanitization.
* Protect the application against Cross-Site Scripting (XSS).
* Remember that scripts executing within the same origin can generally access that origin's IndexedDB data.
* Users can clear site storage through browser settings.

IndexedDB is client-side storage, not a secure replacement for server-side databases or access-controlled backend systems.

# 🗁 Best Practices

* Use meaningful database and object store names.
* Define stable key paths for records.
* Create indexes for frequently queried properties.
* Use transactions for related database operations.
* Prefer `add()` when duplicate keys should be rejected.
* Prefer `put()` when records should be inserted or replaced.
* Avoid retrieving unnecessarily large datasets with `getAll()`.
* Use cursors or key ranges for large collections.
* Handle request errors and transaction failures.
* Close connections when appropriate, especially during upgrades.
* Use database versioning to manage schema changes.
* Avoid unrelated asynchronous work inside active transactions.
* Inspect storage usage and handle quota errors.
* Treat all client-side data as potentially modifiable.

# 🗁 Summary

IndexedDB is an asynchronous, transactional, structured database API built into modern browsers.

Its major capabilities include:

* Creating and managing client-side databases.
* Storing structured JavaScript values.
* Performing CRUD operations.
* Querying records through indexes and key ranges.
* Iterating through records with cursors.
* Managing schema changes through version upgrades.
* Supporting offline-first and data-intensive applications.

Understanding IndexedDB provides a foundation for building browser applications that need reliable local data storage and offline capabilities.
