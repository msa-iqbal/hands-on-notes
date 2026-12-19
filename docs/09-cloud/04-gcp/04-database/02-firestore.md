# Google Cloud Firestore

Google Cloud Firestore is a fully managed, serverless NoSQL document database designed for application development.

It stores data as documents organized into collections rather than traditional relational tables and rows.

Firestore provides automatic scaling, real-time data synchronization, offline support through client SDKs, and integration with Google Cloud services.

It is commonly used for web applications, mobile applications, real-time collaboration systems, user profiles, messaging platforms, and applications requiring flexible data models.

Firestore is part of Google Cloud's application development ecosystem and supports native integration with Firebase.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Firestore.
* Explain document-oriented database architecture.
* Understand collections, documents, and fields.
* Compare Firestore with relational databases.
* Understand Native mode and Datastore mode.
* Create Firestore databases and documents.
* Perform CRUD operations.
* Query and filter documents.
* Understand indexes and query limitations.
* Implement security rules and IAM controls.
* Understand transactions and batched writes.
* Use Firestore from Node.js applications.
* Apply data modeling and performance best practices.

# 🗁 What Is Firestore?

Firestore is a NoSQL document database that stores application data in structured documents.

A document contains fields and values. Documents are grouped into collections.

Unlike relational databases, Firestore does not require a fixed table schema. Documents within a collection can contain different fields, although applications should maintain consistent data structures where appropriate.

Example document:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "age": 28,
  "active": true,
  "skills": [
    "JavaScript",
    "Node.js",
    "PostgreSQL"
  ]
}
```

Firestore is designed for applications that need flexible document storage, managed infrastructure, and scalable access patterns.

# 🗁 Firestore Architecture

Firestore organizes data through collections and documents.

```mermaid
flowchart TD
    A["Firestore Database"]
    A --> B["users Collection"]
    A --> C["products Collection"]
    B --> D["Document: user-001"]
    B --> E["Document: user-002"]
    C --> F["Document: product-001"]
    D --> G["Fields"]
    G --> H["name"]
    G --> I["email"]
    G --> J["createdAt"]
```

A document can also contain subcollections, allowing hierarchical data organization.

```text
Firestore Database
│
└── users
    │
    ├── user-001
    │   ├── name: Alice
    │   ├── email: alice@example.com
    │   │
    │   └── orders
    │       ├── order-001
    │       └── order-002
    │
    └── user-002
        ├── name: Bob
        └── email: bob@example.com
```

# 🗁 Firestore Data Model

Firestore uses three primary concepts:

* Database
* Collection
* Document

**Database**

A database is the container for collections and documents.

**Collection**

A collection groups related documents.

**Document**

A document stores fields and their corresponding values.

Example:

```text
Database: ecommerce
│
├── users
│   ├── user-001
│   └── user-002
│
├── products
│   ├── product-001
│   └── product-002
│
└── orders
    ├── order-001
    └── order-002
```

Documents have unique identifiers within their collection.

# 🗁 Document Fields and Data Types

Firestore supports multiple data types.

| Data Type | Example |
|---|---|
| String | `"Alice"` |
| Boolean | `true` |
| Integer | `25` |
| Floating-point | `99.95` |
| Null | `null` |
| Array | `["JavaScript", "Node.js"]` |
| Map | `{"city": "Dhaka"}` |
| Timestamp | Firestore timestamp |
| Geographic point | GeoPoint |
| Reference | Document reference |
| Bytes | Binary data |

Example document:

```json
{
  "name": "Alice",
  "age": 28,
  "salary": 4500.75,
  "active": true,
  "phone": null,
  "skills": [
    "JavaScript",
    "Node.js",
    "React"
  ],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

Firestore supports nested maps and arrays, making it suitable for representing hierarchical application data.

# 🗁 Firestore Modes

Firestore provides two database modes.

**Native mode**

Native mode provides Firestore's document database capabilities, including real-time listeners, client SDKs, security rules, and offline support.

**Datastore mode**

Datastore mode provides Datastore-compatible behavior for applications using the Google Cloud Datastore data model and APIs.

The selected mode affects API compatibility and available capabilities.

For new application development that needs Firestore features, Native mode is generally the appropriate choice.

# 🗁 Firestore vs Relational Databases

Firestore and relational databases have different data models and query approaches.

| Feature | Firestore | Relational Database |
|---|---|---|
| Data model | Documents and collections | Tables and rows |
| Schema | Flexible | Structured schema |
| Relationships | References and nested data | Foreign keys and joins |
| Query language | SDK and API queries | SQL |
| Joins | No traditional SQL joins | Supported |
| Scaling | Managed distributed architecture | Depends on database architecture |
| Transactions | Supported | Supported |
| Typical use | Flexible application data | Structured relational workloads |

Firestore is not a direct replacement for every relational database.

Applications requiring complex joins, extensive relational constraints, or advanced SQL queries may be better suited to Cloud SQL or another relational database service.

# 🗁 Firestore Native Mode vs Datastore Mode

| Feature | Native Mode | Datastore Mode |
|---|---|---|
| Main data model | Firestore documents | Datastore entities |
| Client SDKs | Firestore SDKs | Datastore APIs and clients |
| Real-time listeners | Supported | Not the same Native mode listener model |
| Security rules | Supported for client access | Uses IAM and service access controls |
| Firebase integration | Native integration | Limited compared with Native mode |
| Compatibility | Firestore APIs | Datastore-compatible APIs |

Choose the mode based on application requirements and existing application compatibility.

# 🗁 Creating a Firestore Database

Firestore databases can be created through Google Cloud Console, Google Cloud CLI, APIs, and infrastructure-as-code tools.

Enable the Firestore API:

```bash
gcloud services enable firestore.googleapis.com
```

Create a Firestore Native mode database:

```bash
gcloud firestore databases create \
  --database="(default)" \
  --location=asia-south1 \
  --type=firestore-native
```

The database location is an important architectural decision.

Consider:

* Application users' geographic distribution.
* Application server location.
* Data residency requirements.
* Latency requirements.
* Regional availability.
* Multi-region durability requirements.

Firestore database locations cannot simply be changed after database creation. Choose the location carefully.

List databases:

```bash
gcloud firestore databases list
```

Inspect a database:

```bash
gcloud firestore databases describe \
  --database="(default)"
```

# 🗁 Understanding Firestore Locations

Firestore supports regional and multi-region locations.

**Regional locations**

A regional database stores data within a selected geographic region.

It can be appropriate when application infrastructure and users are concentrated in a particular region.

**Multi-region locations**

Multi-region configurations distribute data across multiple geographic regions to provide higher availability and durability.

The choice affects latency, availability characteristics, and pricing.

The exact locations available depend on Google Cloud service support.

# 🗁 Creating Collections and Documents

Firestore collections and documents are commonly created through application SDKs or the Firestore REST API.

A collection is created implicitly when its first document is written.

Using the Firebase Web SDK:

```bash
npm install firebase
```

Initialize Firestore:

```javascript
import { initializeApp } from "firebase/app";
import {
  getFirestore,
  collection,
  addDoc
} from "firebase/firestore";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

async function createUser() {
  const userRef = await addDoc(collection(db, "users"), {
    name: "Alice",
    email: "alice@example.com",
    active: true,
    createdAt: new Date()
  });

  console.log("Created document:", userRef.id);
}

createUser();
```

This example uses the Firebase client SDK. Production applications must configure appropriate Firebase Authentication and Firestore Security Rules.

# 🗁 Document Identifiers

Firestore documents can use automatically generated IDs or application-defined IDs.

**Automatically generated IDs**

Firestore SDKs can generate document IDs automatically.

Example:

```javascript
const userRef = await addDoc(collection(db, "users"), {
  name: "Alice"
});
```

**Custom document IDs**

Applications can assign meaningful identifiers.

```javascript
import {
  doc,
  setDoc
} from "firebase/firestore";

await setDoc(doc(db, "users", "user-001"), {
  name: "Alice",
  email: "alice@example.com"
});
```

Custom IDs are useful when the application already has a stable identifier.

Avoid sequential or predictable IDs when they create concentrated write patterns or expose sensitive information.

# 🗁 Reading Documents

Read a document using its reference:

```javascript
import {
  doc,
  getDoc
} from "firebase/firestore";

async function getUser() {
  const userRef = doc(db, "users", "user-001");

  const snapshot = await getDoc(userRef);

  if (snapshot.exists()) {
    console.log(snapshot.data());
  } else {
    console.log("User not found");
  }
}
```

The `exists()` check determines whether the requested document exists.

# 🗁 Reading Collections

Read all documents in a collection:

```javascript
import {
  collection,
  getDocs
} from "firebase/firestore";

async function getUsers() {
  const snapshot = await getDocs(
    collection(db, "users")
  );

  snapshot.forEach((document) => {
    console.log({
      id: document.id,
      ...document.data()
    });
  });
}
```

Avoid downloading an entire large collection when only a subset of documents is needed.

Use filtering, ordering, and pagination for production applications.

# 🗁 Updating Documents

Firestore provides `updateDoc()` for updating selected fields.

```javascript
import {
  doc,
  updateDoc
} from "firebase/firestore";

async function updateUser() {
  const userRef = doc(db, "users", "user-001");

  await updateDoc(userRef, {
    name: "Alice Smith",
    active: false
  });
}
```

Updating selected fields does not replace the entire document.

A nested field can be updated using dot notation:

```javascript
await updateDoc(userRef, {
  "address.city": "Chattogram"
});
```

The document must exist when using `updateDoc()`.

# 🗁 Replacing Documents

`setDoc()` writes a document and can create it if it does not exist.

```javascript
import {
  doc,
  setDoc
} from "firebase/firestore";

await setDoc(
  doc(db, "users", "user-001"),
  {
    name: "Alice",
    email: "alice@example.com",
    active: true
  }
);
```

By default, `setDoc()` replaces the document contents.

To merge specified fields instead:

```javascript
await setDoc(
  doc(db, "users", "user-001"),
  {
    active: false
  },
  {
    merge: true
  }
);
```

# 🗁 Deleting Documents

Delete a document using `deleteDoc()`:

```javascript
import {
  doc,
  deleteDoc
} from "firebase/firestore";

async function deleteUser() {
  await deleteDoc(
    doc(db, "users", "user-001")
  );
}
```

Deleting a document does not automatically delete its subcollections.

Applications should implement an explicit cleanup strategy for nested data when necessary.

# 🗁 Querying Documents

Firestore supports queries using filters, ordering, and limits.

Example:

```javascript
import {
  collection,
  query,
  where,
  getDocs
} from "firebase/firestore";

async function getActiveUsers() {
  const usersQuery = query(
    collection(db, "users"),
    where("active", "==", true)
  );

  const snapshot = await getDocs(usersQuery);

  snapshot.forEach((document) => {
    console.log(document.data());
  });
}
```

Firestore supports common query operators:

| Operator | Purpose |
|---|---|
| `==` | Equality |
| `!=` | Inequality |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |
| `in` | Matches one of several values |
| `not-in` | Excludes specified values |
| `array-contains` | Matches an array element |
| `array-contains-any` | Matches any specified array element |

Supported query combinations and restrictions depend on Firestore's indexing and query rules.

# 🗁 Combining Query Filters

Multiple filters can be combined.

Example:

```javascript
const usersQuery = query(
  collection(db, "users"),
  where("active", "==", true),
  where("age", ">=", 18)
);

const snapshot = await getDocs(usersQuery);
```

Firestore supports compound queries, but some combinations require composite indexes.

When a required index is missing, Firestore typically provides an error containing a link to create it.

# 🗁 Ordering Query Results

Use `orderBy()` to sort query results.

```javascript
import {
  collection,
  query,
  orderBy,
  getDocs
} from "firebase/firestore";

const usersQuery = query(
  collection(db, "users"),
  orderBy("createdAt", "desc")
);

const snapshot = await getDocs(usersQuery);
```

Supported ordering directions include:

* `asc`
* `desc`

Documents missing the ordered field are not included in the query results.

# 🗁 Limiting Query Results

Use `limit()` to restrict the number of returned documents.

```javascript
import {
  collection,
  query,
  orderBy,
  limit,
  getDocs
} from "firebase/firestore";

const usersQuery = query(
  collection(db, "users"),
  orderBy("createdAt", "desc"),
  limit(10)
);

const snapshot = await getDocs(usersQuery);
```

This approach is useful for listing recent users, products, notifications, or other records.

# 🗁 Pagination

Firestore supports cursor-based pagination.

Instead of loading every document, an application retrieves a limited batch and uses the last document as a cursor.

```javascript
import {
  collection,
  query,
  orderBy,
  limit,
  startAfter,
  getDocs
} from "firebase/firestore";

const usersRef = collection(db, "users");

async function getFirstPage() {
  const firstQuery = query(
    usersRef,
    orderBy("createdAt", "desc"),
    limit(10)
  );

  return await getDocs(firstQuery);
}

async function getNextPage(lastDocument) {
  const nextQuery = query(
    usersRef,
    orderBy("createdAt", "desc"),
    startAfter(lastDocument),
    limit(10)
  );

  return await getDocs(nextQuery);
}
```

Cursor-based pagination is generally preferable to repeatedly retrieving and discarding earlier records.

# 🗁 Firestore Indexes

Firestore uses indexes to execute queries efficiently.

Indexes support filtering and sorting operations.

There are two important index categories:

**Single-field indexes**

Firestore automatically maintains many single-field indexes by default, subject to index configuration.

**Composite indexes**

Composite indexes support queries that combine multiple fields or query operations requiring a specific index structure.

Example:

```javascript
const ordersQuery = query(
  collection(db, "orders"),
  where("status", "==", "completed"),
  orderBy("createdAt", "desc")
);
```

This query may require a composite index.

Indexes can be managed through:

* Firebase Console.
* Google Cloud Console.
* Firestore index configuration files.
* Firebase CLI.

# 🗁 Firestore Index Configuration

A Firestore index configuration can be maintained as code.

Example `firestore.indexes.json`:

```json
{
  "indexes": [
    {
      "collectionGroup": "orders",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "status",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "createdAt",
          "order": "DESCENDING"
        }
      ]
    }
  ],
  "fieldOverrides": []
}
```

Deploy indexes using Firebase CLI:

```bash
firebase deploy --only firestore:indexes
```

Index configuration should be version-controlled with application source code.

# 🗁 Real-Time Data Updates

Firestore supports real-time listeners.

A listener receives updates when the observed document or query results change.

Example:

```javascript
import {
  collection,
  query,
  where,
  onSnapshot
} from "firebase/firestore";

const activeUsersQuery = query(
  collection(db, "users"),
  where("active", "==", true)
);

const unsubscribe = onSnapshot(
  activeUsersQuery,
  (snapshot) => {
    snapshot.forEach((document) => {
      console.log(document.data());
    });
  },
  (error) => {
    console.error(error);
  }
);
```

Stop listening when the listener is no longer needed:

```javascript
unsubscribe();
```

Real-time listeners are useful for:

* Chat applications.
* Collaboration systems.
* Live dashboards.
* Notification interfaces.
* Shared application state.

# 🗁 Offline Support

Firestore client SDKs support offline data access in supported environments.

This allows applications to work with cached data when a network connection is unavailable.

Depending on the SDK and configuration, local changes can be synchronized with the server when connectivity returns.

Offline support is useful for:

* Mobile applications.
* Field data collection.
* Applications with intermittent connectivity.
* Collaborative interfaces.

Offline persistence configuration differs between platforms.

# 🗁 Transactions

Firestore transactions allow multiple document reads and writes to be performed atomically.

A transaction is useful when an operation depends on the current value of a document.

Example:

```javascript
import {
  doc,
  runTransaction
} from "firebase/firestore";

async function transferBalance(
  sourceId,
  destinationId,
  amount
) {
  const sourceRef = doc(db, "accounts", sourceId);
  const destinationRef = doc(
    db,
    "accounts",
    destinationId
  );

  await runTransaction(db, async (transaction) => {
    const sourceSnapshot =
      await transaction.get(sourceRef);

    const destinationSnapshot =
      await transaction.get(destinationRef);

    if (
      !sourceSnapshot.exists() ||
      !destinationSnapshot.exists()
    ) {
      throw new Error("Account not found");
    }

    const sourceBalance =
      sourceSnapshot.data().balance;

    const destinationBalance =
      destinationSnapshot.data().balance;

    if (sourceBalance < amount) {
      throw new Error("Insufficient balance");
    }

    transaction.update(sourceRef, {
      balance: sourceBalance - amount
    });

    transaction.update(destinationRef, {
      balance: destinationBalance + amount
    });
  });
}
```

Transactions can be retried when concurrent changes cause conflicts.

Transaction callbacks should therefore avoid external side effects such as sending emails or charging payment providers.

# 🗁 Batched Writes

Batched writes allow multiple write operations to be committed atomically.

Unlike transactions, a batched write does not require reading documents before writing.

Example:

```javascript
import {
  writeBatch,
  doc
} from "firebase/firestore";

async function createUsers() {
  const batch = writeBatch(db);

  batch.set(
    doc(db, "users", "user-001"),
    {
      name: "Alice",
      active: true
    }
  );

  batch.set(
    doc(db, "users", "user-002"),
    {
      name: "Bob",
      active: true
    }
  );

  batch.update(
    doc(db, "users", "user-003"),
    {
      active: false
    }
  );

  await batch.commit();
}
```

Batched writes are useful for grouping related database changes.

The maximum number of writes and other request limits must be respected.

# 🗁 Subcollections

Subcollections allow documents to contain additional collections.

They are useful for hierarchical data.

Example:

```text
users
└── user-001
    ├── name: Alice
    │
    ├── orders
    │   ├── order-001
    │   └── order-002
    │
    └── notifications
        ├── notification-001
        └── notification-002
```

Create a document in a subcollection:

```javascript
import {
  collection,
  addDoc
} from "firebase/firestore";

const ordersRef = collection(
  db,
  "users",
  "user-001",
  "orders"
);

await addDoc(ordersRef, {
  total: 150,
  status: "completed"
});
```

Subcollections are useful when child records can grow independently of their parent document.

# 🗁 Data Modeling Strategies

Firestore data modeling should be designed around application access patterns.

Unlike relational database design, Firestore often uses denormalization to reduce the number of reads required by common queries.

Three common approaches are:

**Embedding**

Store related information inside the same document.

```json
{
  "name": "Alice",
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

Embedding is useful for small related data that is usually retrieved together.

**Referencing**

Store document identifiers or references to related documents.

```json
{
  "orderId": "order-001",
  "userId": "user-001",
  "total": 150
}
```

Referencing is useful when related data is large, independently managed, or frequently updated.

**Denormalization**

Duplicate selected fields to optimize read operations.

```json
{
  "orderId": "order-001",
  "userId": "user-001",
  "customerName": "Alice",
  "total": 150
}
```

Denormalization can reduce additional reads, but duplicated data must be kept consistent.

# 🗁 Firestore Security Rules

Firestore Security Rules control access to documents for requests made through supported client SDKs.

Rules can evaluate authentication identity, document paths, request data, and other conditions.

Example:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {
      allow read, update, delete:
        if request.auth != null
        && request.auth.uid == userId;

      allow create:
        if request.auth != null
        && request.auth.uid == userId;
    }
  }
}
```

This rule allows authenticated users to access their own user documents.

It does not automatically define permissions for every other collection.

Security Rules should be tested before deployment.

# 🗁 Understanding IAM and Security Rules

Firestore uses different access-control mechanisms depending on how an application connects.

**Firestore Security Rules**

Security Rules control access for supported client SDK requests.

**Google Cloud IAM**

IAM controls access to Google Cloud resources and is especially important for administrative operations and server-side access.

Server client libraries commonly authenticate through Application Default Credentials and use IAM permissions.

Server libraries do not rely on Firestore Security Rules in the same way client SDKs do.

Therefore, backend applications must implement their own authorization checks.

# 🗁 Firebase Authentication Integration

Firestore commonly integrates with Firebase Authentication.

Authentication identifies the user, while Firestore Security Rules determine which documents the user can access.

```mermaid
flowchart TD
    A["Client Application"]
    A --> B["Firebase Authentication"]
    B --> C["Authenticated User"]
    C --> D["Firestore Security Rules"]
    D --> E["Firestore Database"]
```

Example rule:

```javascript
match /orders/{orderId} {
  allow read:
    if request.auth != null
    && resource.data.userId == request.auth.uid;
}
```

This rule allows an authenticated user to read orders whose `userId` matches their authentication UID.

Additional validation should be implemented for creating and updating documents.

# 🗁 Firestore with Node.js Backend

Node.js backend services can use the Firebase Admin SDK to communicate with Firestore.

Install the package:

```bash
npm install firebase-admin
```

Initialize the Admin SDK:

```javascript
const admin = require("firebase-admin");

admin.initializeApp({
  credential: admin.credential.applicationDefault()
});

const db = admin.firestore();
```

Create a document:

```javascript
async function createUser() {
  const userRef = await db.collection("users").add({
    name: "Alice",
    email: "alice@example.com",
    active: true,
    createdAt: admin.firestore.FieldValue.serverTimestamp()
  });

  return userRef.id;
}
```

Read documents:

```javascript
async function getUsers() {
  const snapshot = await db
    .collection("users")
    .where("active", "==", true)
    .get();

  return snapshot.docs.map((document) => ({
    id: document.id,
    ...document.data()
  }));
}
```

Update a document:

```javascript
async function updateUser(userId) {
  await db.collection("users")
    .doc(userId)
    .update({
      active: false
    });
}
```

Delete a document:

```javascript
async function deleteUser(userId) {
  await db.collection("users")
    .doc(userId)
    .delete();
}
```

The Admin SDK runs with server-side credentials and privileged IAM permissions. It bypasses Firestore Security Rules, so backend authorization must be enforced by application code.

# 🗁 Firestore and REST API

Firestore provides a REST API for applications that need HTTP-based access.

The REST API supports operations such as:

* Getting documents.
* Creating documents.
* Updating documents.
* Deleting documents.
* Running queries.
* Committing transactions.

REST requests require appropriate authentication and authorization.

A simplified document retrieval request:

```bash
curl \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  "https://firestore.googleapis.com/v1/projects/PROJECT_ID/databases/(default)/documents/users/user-001"
```

Replace `PROJECT_ID` and `ACCESS_TOKEN` with valid values.

For most application development, official client libraries or server SDKs provide a more convenient interface.

# 🗁 Performance and Scalability

Firestore is designed to scale without requiring users to manage database servers.

However, application data modeling and access patterns strongly affect performance and cost.

Important considerations include:

* Document size.
* Read frequency.
* Write frequency.
* Query selectivity.
* Index configuration.
* Listener count.
* Data distribution.
* Network latency.
* Contention on frequently updated documents.

Firestore has document, request, transaction, and index limits. Review current service quotas and limits when designing production workloads.

# 🗁 Hotspots and Contention

A hotspot occurs when a disproportionate amount of traffic targets a particular document or a narrow range of keys.

For example, repeatedly updating one shared counter document can create contention.

Potential consequences include:

* Increased latency.
* Transaction retries.
* Reduced write throughput.
* Unpredictable application performance.

Possible improvements include:

* Distributing write operations.
* Using sharded counters.
* Avoiding sequential document IDs where they create concentrated traffic.
* Reducing unnecessary updates.
* Designing access patterns around expected traffic.

# 🗁 Firestore Sharded Counters

A sharded counter distributes updates across multiple documents.

Instead of updating one counter document, the application updates one of several counter shards.

```mermaid
flowchart TD
    A["Counter Updates"]
    A --> B["Shard 1"]
    A --> C["Shard 2"]
    A --> D["Shard 3"]
    A --> E["Shard 4"]
    B --> F["Aggregate Total"]
    C --> F
    D --> F
    E --> F
```

The total value is calculated by summing the shard values.

This reduces contention on a single document.

# 🗁 Firestore Cost Model

Firestore pricing generally depends on several usage dimensions.

Important cost factors include:

* Document reads.
* Document writes.
* Document deletes.
* Stored data.
* Network usage.
* Index storage.
* Backup and recovery features where applicable.

Real-time listeners can generate additional reads as query results change.

Cost optimization practices include:

* Retrieving only required documents.
* Using pagination.
* Avoiding unnecessary listeners.
* Optimizing query patterns.
* Reviewing index requirements.
* Removing unused data.
* Monitoring database usage.

Always evaluate the pricing model for the selected database edition and location.

# 🗁 Firestore vs Cloud SQL

| Feature | Firestore | Cloud SQL |
|---|---|---|
| Database type | NoSQL document database | Relational database |
| Data model | Collections and documents | Tables and rows |
| Schema | Flexible | Structured |
| Query interface | SDK and API queries | SQL |
| Relationships | References and denormalization | Foreign keys and joins |
| Real-time listeners | Supported through client SDKs | Not native in the same manner |
| Server management | Fully managed | Fully managed |
| Best suited for | Flexible application data | Relational business data |

Choose Firestore when application access patterns fit a document model.

Choose Cloud SQL when relational consistency, SQL queries, and relational data relationships are central to the application.

# 🗁 Firestore Best Practices

**Design around access patterns**

Plan collections and documents based on the queries the application needs to execute.

**Keep documents appropriately sized**

Avoid storing large, frequently changing datasets in one document.

**Use subcollections for growing child data**

Avoid embedding unbounded lists in parent documents.

**Use pagination**

Retrieve records in manageable batches.

**Create necessary indexes**

Maintain required composite indexes as part of deployment configuration.

**Apply least-privilege security**

Restrict client access through Security Rules and backend access through IAM.

**Validate incoming data**

Use Security Rules and backend validation to prevent malformed or unauthorized writes.

**Avoid unnecessary real-time listeners**

Create listeners only for data that needs live updates.

**Handle offline synchronization**

Design the application to handle stale cached data and synchronization conflicts.

**Avoid hot documents**

Distribute high-frequency writes across appropriate documents.

**Use transactions for dependent updates**

Use atomic transactions when a write depends on current document values.

**Monitor read and write usage**

Track database operations and associated costs.

**Protect server credentials**

Use service accounts and Application Default Credentials rather than embedding service-account keys in application code.

**Test Security Rules**

Use the Firebase Emulator Suite and automated tests to validate authorization behavior.

**Plan database locations carefully**

Choose a location based on application architecture, latency, and data residency requirements.

# 🗁 Practical Lab: Build a Firestore User Database

In this lab, you will create a Firestore database and use Node.js with the Firebase Admin SDK to perform CRUD operations.

**Requirements**

* Google Cloud project.
* Firestore API enabled.
* Node.js installed.
* Google Cloud CLI installed.
* Appropriate Firestore IAM permissions.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Firestore API**

```bash
gcloud services enable firestore.googleapis.com
```

**Step 3: Create a Firestore Native mode database**

```bash
gcloud firestore databases create \
  --database="(default)" \
  --location=asia-south1 \
  --type=firestore-native
```

If the default database already exists, inspect its configuration instead of creating another one.

**Step 4: Create a project directory**

```bash
mkdir firestore-lab

cd firestore-lab
```

**Step 5: Initialize Node.js**

```bash
npm init -y
```

**Step 6: Install Firebase Admin SDK**

```bash
npm install firebase-admin
```

**Step 7: Configure Application Default Credentials**

```bash
gcloud auth application-default login
```

For a local development environment, this provides Application Default Credentials for supported client libraries.

**Step 8: Create `index.js`**

```javascript
const admin = require("firebase-admin");

admin.initializeApp({
  credential: admin.credential.applicationDefault()
});

const db = admin.firestore();

async function main() {
  const usersRef = db.collection("users");

  const user = {
    name: "Alice",
    email: "alice@example.com",
    active: true,
    createdAt: admin.firestore.FieldValue.serverTimestamp()
  };

  // Create
  const documentRef = await usersRef.add(user);

  console.log("Created:", documentRef.id);

  // Read
  const document = await documentRef.get();

  console.log("User:", document.data());

  // Update
  await documentRef.update({
    active: false
  });

  console.log("User updated");

  // Query
  const snapshot = await usersRef
    .where("active", "==", false)
    .get();

  snapshot.forEach((doc) => {
    console.log(doc.id, doc.data());
  });

  // Delete
  await documentRef.delete();

  console.log("User deleted");
}

main().catch(console.error);
```

**Step 9: Execute the application**

```bash
node index.js
```

**Step 10: Verify the result**

Open Firestore in Google Cloud Console and inspect the `users` collection.

The application should have created a document, retrieved it, updated it, queried it, and deleted it.

**Expected Result**

You should have:

* Created a Firestore Native mode database.
* Configured Node.js.
* Authenticated using Application Default Credentials.
* Created a document.
* Retrieved a document.
* Updated a document.
* Queried a collection.
* Deleted a document.

# 🗁 Troubleshooting Common Firestore Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Database creation fails | Database already exists or location is invalid | Inspect existing database and supported locations |
| Permission denied | Missing IAM permissions | Review the authenticated identity and IAM roles |
| Client request denied | Security Rules reject the request | Review authentication and deployed rules |
| Missing index error | Query requires a composite index | Create the suggested index |
| Document not found | Incorrect collection or document ID | Verify the document path |
| Query returns no results | Filter or field type mismatch | Inspect stored field values and query conditions |
| Application cannot authenticate | Invalid credentials or ADC configuration | Reconfigure Application Default Credentials |
| Unexpected read costs | Excessive reads or listeners | Optimize queries and listener lifecycle |
| Slow query | Poor query design or index configuration | Review query and index requirements |
| High write contention | Frequent writes to the same document | Distribute writes or use sharded counters |
| Offline data appears stale | Cached data has not synchronized | Check connectivity and synchronization state |
| Subcollection data remains | Parent document deletion does not cascade | Implement explicit recursive cleanup |
| Backend accesses unexpected data | Admin SDK bypasses Security Rules | Enforce authorization in backend code |

# 🗁 Knowledge Check

1. What is Google Cloud Firestore?
2. What is the difference between a collection and a document?
3. Which data types does Firestore support?
4. What is the difference between Native mode and Datastore mode?
5. How does Firestore differ from a relational database?
6. How do you create a Firestore Native mode database?
7. What is the difference between `addDoc()` and `setDoc()`?
8. How do you retrieve a document?
9. How do you filter documents using `where()`?
10. What is the purpose of `orderBy()` and `limit()`?
11. What is cursor-based pagination?
12. Why does Firestore use indexes?
13. What is a composite index?
14. What are real-time listeners?
15. How does offline persistence work?
16. What is the difference between a transaction and a batched write?
17. Why are subcollections useful?
18. What is denormalization?
19. How do Firestore Security Rules work?
20. What is the difference between IAM and Firestore Security Rules?
21. Why does the Firebase Admin SDK require backend authorization checks?
22. What causes document hotspots?
23. What is a sharded counter?
24. How can Firestore costs be optimized?
25. When should an application use Cloud SQL instead of Firestore?

# 🗁 Official Documentation

* [Firestore Documentation](https://cloud.google.com/firestore/docs)
* [Firestore Data Model](https://firebase.google.com/docs/firestore/data-model)
* [Create and Manage Databases](https://cloud.google.com/firestore/docs/manage-databases)
* [Add and Manage Data](https://firebase.google.com/docs/firestore/manage-data/add-data)
* [Read Data](https://firebase.google.com/docs/firestore/query-data/get-data)
* [Query Data](https://firebase.google.com/docs/firestore/query-data/queries)
* [Order and Limit Data](https://firebase.google.com/docs/firestore/query-data/order-limit-data)
* [Index Management](https://firebase.google.com/docs/firestore/query-data/indexing)
* [Transactions and Batched Writes](https://firebase.google.com/docs/firestore/manage-data/transactions)
* [Real-Time Updates](https://firebase.google.com/docs/firestore/query-data/listen)
* [Offline Data](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
* [Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
* [Firestore with Node.js](https://firebase.google.com/docs/firestore/quickstart)
* [Firestore Pricing](https://cloud.google.com/firestore/pricing)
