# MongoDB Read Preference

Read preference determines how MongoDB clients select replica set members for read operations.

In a MongoDB replica set, the primary normally handles writes, while secondaries maintain replicated copies of the data. Depending on application requirements, clients can direct read operations to the primary, secondaries, or a combination of eligible members.

Read preference is useful for:

* Distributing read workloads across replica set members.
* Supporting read-heavy applications.
* Directing reporting queries to secondary members.
* Controlling whether reads can use potentially stale data.
* Configuring regional and geographically distributed applications.

Read preference affects where reads are executed. It does not change how writes are routed.

# 🗁 How Read Preference Works

Consider a replica set with one primary and two secondary members.

```text
                  Application
                       |
                       v
                 MongoDB Driver
                       |
             Read Preference Setting
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Primary     Secondary A  Secondary B
          |            ^            ^
          +------------+------------+
                 Replication
```

The MongoDB driver uses the configured read preference to select an eligible member for a read operation.

The selected member must satisfy the read preference and any applicable selection settings.

Important points:

* The primary is the default read target.
* Secondary reads can return data that has not yet been replicated from the primary.
* Read preference is configured at the client, database, collection, or individual operation level, depending on the driver.
* Read preference does not guarantee that a secondary has the latest data.

# 🗁 Read Preference Modes

MongoDB supports five read preference modes:

* `primary`
* `primaryPreferred`
* `secondary`
* `secondaryPreferred`
* `nearest`

Each mode defines which replica set members are eligible for reads.

# 🗁 Primary

The `primary` mode sends read operations only to the current primary.

```javascript
db.users.find({
  active: true
}).readPref("primary");
```

Characteristics:

* Reads are directed to the primary.
* Provides the strongest default read-your-writes behavior when using an appropriate consistency configuration.
* Does not distribute reads across secondaries.
* Reads become unavailable if there is no primary.

Use cases:

* Financial operations.
* User profile updates followed by immediate reads.
* Workflows that require reading from the current primary.
* Applications that prioritize consistency over read distribution.

`primary` is the default read preference.

# 🗁 Primary Preferred

The `primaryPreferred` mode prefers the primary but allows secondary reads when no suitable primary is available.

```javascript
db.users.find({
  active: true
}).readPref("primaryPreferred");
```

Characteristics:

* Uses the primary when available.
* Falls back to eligible secondaries when the primary is unavailable.
* Secondary reads may return stale data.
* Supports read availability during certain primary outages.

Use cases:

* Applications that normally prefer primary reads but can tolerate stale data during failover.
* Read-heavy services that need a fallback.
* Applications where temporary read continuity is more important than always reading from the primary.

# 🗁 Secondary

The `secondary` mode sends reads only to eligible secondary members.

```javascript
db.users.find({
  active: true
}).readPref("secondary");
```

Characteristics:

* Reads are directed to secondaries.
* The primary is not used.
* Reads can return stale data because replication is asynchronous.
* Reads fail if no eligible secondary is available.

Use cases:

* Reporting and analytics.
* Background processing.
* Read-heavy workloads that can tolerate replication lag.
* Queries that should not compete with primary application traffic.

Secondary reads are not automatically faster. Network distance, query complexity, indexes, hardware, and replication load all influence performance.

# 🗁 Secondary Preferred

The `secondaryPreferred` mode prefers secondary members but falls back to the primary when no suitable secondary is available.

```javascript
db.users.find({
  active: true
}).readPref("secondaryPreferred");
```

Characteristics:

* Uses eligible secondaries when available.
* Falls back to the primary when no suitable secondary is available.
* Secondary reads may return stale data.
* Can help applications continue reading when secondary members are unavailable.

Use cases:

* Reporting systems.
* Read-heavy applications.
* Background jobs.
* Workloads that prefer offloading reads but can use the primary as a fallback.

# 🗁 Nearest

The `nearest` mode selects an eligible member based primarily on network latency.

Both primary and secondary members can be selected.

```javascript
db.users.find({
  active: true
}).readPref("nearest");
```

Characteristics:

* Considers eligible primary and secondary members.
* Selects members within the configured latency window.
* Can distribute reads across geographically distributed members.
* Does not guarantee that the selected member has the newest data.

Use cases:

* Globally distributed applications.
* Applications with users in multiple regions.
* Workloads where lower network latency is important.
* Read operations that can tolerate replica lag.

Nearest does not mean MongoDB always chooses the single member with the lowest measured latency. It considers eligible members within the latency window and selects among them.

# 🗁 Comparing Read Preference Modes

| Mode | Primary | Secondary | Fallback behavior |
| --- | --- | --- | --- |
| `primary` | Yes | No | No secondary fallback |
| `primaryPreferred` | Preferred | Yes | Secondary if primary unavailable |
| `secondary` | No | Yes | No primary fallback |
| `secondaryPreferred` | Fallback | Preferred | Primary if no suitable secondary |
| `nearest` | Yes | Yes | Selects an eligible low-latency member |

# 🗁 Configuring Read Preference in mongosh

You can configure read preference when querying a collection.

Read from the primary:

```javascript
db.users.find().readPref("primary");
```

Read from secondaries:

```javascript
db.users.find().readPref("secondary");
```

Read from the nearest eligible member:

```javascript
db.users.find().readPref("nearest");
```

Inspect the connection's current read preference:

```javascript
db.getMongo().getReadPrefMode();
```

The exact methods available can depend on the MongoDB shell and driver version.

# 🗁 Configuring Read Preference in Node.js

The MongoDB Node.js driver supports read preference configuration through client, database, collection, and operation options.

### 🖆 Configure at Client Level

```javascript
import { MongoClient, ReadPreference } from "mongodb";

const client = new MongoClient(
  "mongodb://localhost:27017/?replicaSet=rs0",
  {
    readPreference: ReadPreference.SECONDARY
  }
);

await client.connect();

const db = client.db("app");

const users = await db
  .collection("users")
  .find({ active: true })
  .toArray();

console.log(users);

await client.close();
```

All applicable reads using this client inherit the configured preference unless overridden.

### 🖆 Configure at Database Level

```javascript
const db = client.db("app", {
  readPreference: "secondaryPreferred"
});

const users = await db
  .collection("users")
  .find()
  .toArray();
```

This configures the default read preference for operations using that database object.

### 🖆 Configure at Collection Level

```javascript
const usersCollection = db.collection("users", {
  readPreference: "secondary"
});

const users = await usersCollection
  .find({ active: true })
  .toArray();
```

### 🖆 Configure at Operation Level

```javascript
const users = await db
  .collection("users")
  .find(
    { active: true },
    {
      readPreference: "secondary"
    }
  )
  .toArray();
```

Operation-level configuration is useful when different queries have different consistency and latency requirements.

# 🗁 Read Preference and Read Preference Tags

Read preference tags allow applications to prefer specific replica set members based on configured member tags.

Tags can represent:

* Geographic region.
* Data center.
* Hardware class.
* Workload purpose.
* Infrastructure environment.

Example member configuration:

```javascript
{
  _id: 1,
  host: "mongo1.example.com:27017",
  tags: {
    region: "asia",
    workload: "application"
  }
}
```

Another member:

```javascript
{
  _id: 2,
  host: "mongo2.example.com:27017",
  tags: {
    region: "europe",
    workload: "reporting"
  }
}
```

Configure tags through replica set member configuration.

Example:

```javascript
cfg = rs.conf();

cfg.members[1].tags = {
  region: "asia",
  workload: "reporting"
};

rs.reconfig(cfg);
```

Use a tag set with a read preference:

```javascript
db.users.find().readPref(
  "secondary",
  [
    {
      region: "asia",
      workload: "reporting"
    }
  ]
);
```

MongoDB selects eligible secondary members matching the tag set.

### 🖆 Tag Matching Behavior

Tag matching is performed using tag sets in order.

For example:

```javascript
[
  { region: "asia" },
  { region: "europe" }
]
```

MongoDB first tries to find eligible members matching the first tag set. If none are suitable, it considers the next tag set.

Important considerations:

* Tag matching uses exact configured tag values.
* A member must match all key-value pairs within a tag set.
* Tag sets are evaluated in order.
* Tags do not automatically create geographic awareness; they only describe configured member attributes.
* Tag sets are useful with secondary-oriented read preferences and `nearest`.

# 🗁 Local Threshold and Latency Window

MongoDB uses a latency window to select among eligible replica set members.

The `localThresholdMS` setting controls how much additional network latency is tolerated when selecting members.

Example connection string:

```text
mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0&readPreference=nearest&localThresholdMS=20
```

With a local threshold of 20 milliseconds, MongoDB considers eligible members whose measured network latency is within the threshold of the fastest eligible member.

Important points:

* The default local threshold is generally 15 milliseconds.
* The threshold affects server selection, not query execution time.
* It does not guarantee selection of the absolute fastest server.
* Increasing the threshold can allow more geographically distant members to be selected.
* The appropriate value depends on network topology and application requirements.

# 🗁 Read Preference and Replication Lag

MongoDB replication is asynchronous.

A secondary may not have applied every operation that has already been written to the primary.

Consider:

```text
Primary:
  User balance = 500

Secondary:
  User balance = 400
```

The primary has already processed an update, but the secondary has not applied it yet.

A read from the primary returns:

```json
{
  "balance": 500
}
```

A read from the secondary may return:

```json
{
  "balance": 400
}
```

This behavior is called replication lag.

Monitor replication information:

```javascript
rs.printSecondaryReplicationInfo();
```

You can also inspect member operation times:

```javascript
rs.status();
```

Secondary reads should be used only when the application can tolerate the possibility of stale data.

# 🗁 Read Preference and Read Concern

Read preference and read concern solve different problems.

**Read preference** determines which replica set member receives a read.

**Read concern** determines the consistency and isolation properties of the data returned by that read.

For example:

```javascript
db.users.find().readPref("secondary");
```

This selects a secondary.

A read concern can also be configured:

```javascript
db.users.find().readConcern("majority");
```

This requests data that has been acknowledged by a majority of replica set members.

Combining the two:

```javascript
db.users.find()
  .readPref("secondary")
  .readConcern("majority");
```

This requests majority-committed data from an eligible secondary.

However, majority read concern does not guarantee that a secondary has applied the latest majority-committed writes at the moment the query runs.

For applications requiring stronger consistency across operations, consider causal consistency and sessions.

# 🗁 Read Preference and Causal Consistency

Causal consistency allows related operations to observe a causally consistent ordering.

For example:

* A user updates a profile.
* The application reads the updated profile.
* The application expects the read to reflect the earlier write.

A causally consistent session can help preserve this relationship when configured with suitable read and write concerns.

Example using the Node.js driver:

```javascript
const session = client.startSession({
  causalConsistency: true
});

try {
  await db.collection("users").updateOne(
    { _id: userId },
    {
      $set: {
        name: "Updated Name"
      }
    },
    {
      session,
      writeConcern: {
        w: "majority"
      }
    }
  );

  const user = await db.collection("users").findOne(
    { _id: userId },
    {
      session,
      readPreference: "secondary",
      readConcern: {
        level: "majority"
      }
    }
  );

  console.log(user);
} finally {
  await session.endSession();
}
```

The session carries causal information between operations. With the appropriate concerns, MongoDB can ensure the read observes causally prior operations.

Causal consistency is not the same as global linearizability. It provides guarantees within the causal history of a session.

# 🗁 Choosing the Right Read Preference

The best read preference depends on the application's consistency requirements and workload.

| Application workload | Suggested mode |
| --- | --- |
| Financial transactions | `primary` |
| User profile read after update | `primary` or causal session |
| Reporting and analytics | `secondary` |
| Background processing | `secondaryPreferred` |
| Regional low-latency reads | `nearest` |
| Primary-first with fallback | `primaryPreferred` |

These are starting points, not universal rules. Actual behavior should be tested against application consistency requirements and topology.

# 🗁 Best Practices

* Keep `primary` as the default unless secondary reads provide a clear benefit.
* Use secondary reads only when stale data is acceptable.
* Measure replication lag before moving significant workloads to secondaries.
* Use tags to target appropriate geographic regions or workload-specific members.
* Use `nearest` when network latency is an important selection criterion.
* Understand the difference between read preference and read concern.
* Use causal sessions when operations need causal consistency.
* Monitor member availability and server-selection failures.
* Test read behavior during elections and failovers.
* Avoid assuming secondary reads automatically improve application performance.

# 🗁 Common Mistakes

**Assuming secondary reads are always current**

Secondaries replicate asynchronously and can lag behind the primary.

**Confusing read preference with read concern**

Read preference selects a member. Read concern controls the consistency properties of returned data.

**Using `nearest` as a strict fastest-server guarantee**

MongoDB selects among eligible members within its latency window.

**Assuming read preference controls writes**

Writes are routed according to write-routing rules, normally to the primary in a replica set.

**Assuming `majority` read concern means the secondary is fully caught up**

Majority read concern guarantees majority-committed visibility, not that every recent majority-committed operation has already been applied by the selected secondary.

# 🗁 Hands-on Practice

Use a MongoDB replica set with one primary and at least two secondaries.

* Connect to the replica set using mongosh.
* Execute a query using `primary`.
* Execute a query using `secondary`.
* Compare the behavior of `primaryPreferred` and `secondaryPreferred`.
* Configure `nearest` and inspect member selection.
* Insert a document on the primary.
* Read the document from a secondary and observe possible replication delay.
* Configure a secondary member with region tags.
* Use a tag set to select a specific secondary.
* Compare read behavior using `localThresholdMS`.
* Test read preference and read concern together.
* Use a causally consistent session in a Node.js application.

# 🗁 Knowledge Check

* What is MongoDB read preference?
* What is the default read preference?
* What is the difference between `primaryPreferred` and `secondaryPreferred`?
* Why can secondary reads return stale data?
* How does `nearest` select a replica set member?
* What is the purpose of read preference tags?
* What does `localThresholdMS` control?
* What is the difference between read preference and read concern?
* Does majority read concern guarantee that a secondary has applied every recent write?
* How can causal consistency help an application?

# 🗁 Key Takeaways

* Read preference controls which replica set members serve read operations.
* MongoDB provides five read preference modes.
* Primary reads are the default and are appropriate for consistency-sensitive workloads.
* Secondary reads can distribute workloads but may return stale data.
* Tag sets allow applications to target members with specific attributes.
* `localThresholdMS` influences latency-based member selection.
* Read preference and read concern control different aspects of read behavior.
* Causal consistency helps preserve ordering across related operations.

# 🗁 Further Reading

* [MongoDB Read Preference](https://www.mongodb.com/docs/manual/core/read-preference/)
* [Read Preference Modes](https://www.mongodb.com/docs/manual/core/read-preference-modes/)
* [Read Preference Tags](https://www.mongodb.com/docs/manual/core/read-preference-tags/)
* [MongoDB Read Concern](https://www.mongodb.com/docs/manual/reference/read-concern/)
* [Causal Consistency](https://www.mongodb.com/docs/manual/core/causal-consistency-read-write-concerns/)
* [Node.js Driver Read Preference](https://www.mongodb.com/docs/drivers/node/current/crud/configure/)
