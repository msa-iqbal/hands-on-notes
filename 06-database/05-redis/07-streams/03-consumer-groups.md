# Redis Stream Consumer Groups

Redis Stream Consumer Groups provide a mechanism for distributing stream entries among multiple consumers.

They allow multiple workers to process messages from the same stream without every worker independently receiving every new message.

Consumer groups are useful for building:

* Background job processing systems.
* Distributed worker architectures.
* Order-processing pipelines.
* Event-driven applications.
* Notification delivery systems.
* Asynchronous task processing.
* Data ingestion pipelines.

Consumer groups introduce message ownership, pending-entry tracking, acknowledgments, and recovery mechanisms.

# 🗁 Understanding Consumer Groups

A consumer group is a logical group of consumers that share responsibility for processing entries from a Redis Stream.

Consider an application with an `orders:stream` stream and an `order-workers` consumer group.

```text
                  Redis Stream
                 orders:stream
                       |
                       v
                Consumer Group
                order-workers
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Worker A  Worker B  Worker C
```

Redis distributes new entries among consumers in the group.

Each new entry is normally delivered to one consumer in that group, rather than broadcast to every consumer.

This makes consumer groups suitable for parallel message processing.

# 🗁 Consumer Groups vs Independent Consumers

Redis Streams supports two important reading models.

### 🖆 Independent Consumers

Consumers use `XREAD` independently.

```redis
XREAD STREAMS orders:stream 0
```

Each independent consumer can read the same stream entries.

This is useful when multiple applications need their own view of the event history.

For example:

```text
                 orders:stream
                       |
             +---------+---------+
             |                   |
             v                   v
       Analytics Service   Audit Service
             |                   |
             v                   v
       Reads Events        Reads Events
```

Both services can process the same entries independently.

### 🖆 Consumer Group Consumers

Consumers use `XREADGROUP` through a shared group.

```text
                 orders:stream
                       |
                       v
                Consumer Group
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Worker A  Worker B  Worker C
```

Each new entry is assigned to one consumer in the group.

Use this model when several workers should share a processing workload.

# 🗁 Understanding Consumer Group Components

A consumer group has several important components.

| Component | Purpose |
| --- | --- |
| Stream | Stores the messages |
| Consumer group | Coordinates message delivery |
| Consumer | Represents a worker within the group |
| Last-delivered ID | Tracks the group's delivery position |
| Pending Entries List | Tracks delivered but unacknowledged entries |
| Acknowledgment | Marks successfully processed entries |

Example architecture:

```text
                  orders:stream
                       |
                       v
                order-workers
                       |
          +------------+------------+
          |            |            |
          v            v            v
       worker-1     worker-2     worker-3
          |            |            |
          v            v            v
       Pending      Pending      Pending
       Entries      Entries      Entries
```

The Pending Entries List, commonly called the PEL, is central to reliable processing.

It tracks entries delivered to consumers but not yet acknowledged.

# 🗁 XGROUP — Manage Consumer Groups

`XGROUP` manages consumer groups associated with a stream.

Important subcommands include:

| Subcommand | Purpose |
| --- | --- |
| `CREATE` | Create a consumer group |
| `DESTROY` | Delete a consumer group |
| `CREATECONSUMER` | Create a consumer explicitly |
| `DELCONSUMER` | Remove a consumer |
| `SETID` | Change the group's last-delivered ID |
| `HELP` | Display command help |

### 🖆 Create a Consumer Group

Syntax:

```redis
XGROUP CREATE stream group id [MKSTREAM] [ENTRIESREAD entries-read]
```

Example:

```redis
XGROUP CREATE orders:stream order-workers 0
```

This creates the `order-workers` group starting from the beginning of the stream.

The ID `0` means the group can read existing entries from the beginning.

### 🖆 Create a Stream Automatically

If the stream does not exist, use `MKSTREAM`:

```redis
XGROUP CREATE orders:stream order-workers 0 MKSTREAM
```

Redis creates the stream and consumer group.

The stream will initially be empty.

### 🖆 Start From the Current End

Use `$`:

```redis
XGROUP CREATE orders:stream live-workers $ MKSTREAM
```

The group starts at the current end of the stream.

It receives entries added after the group is created, rather than historical entries.

### 🖆 Destroy a Consumer Group

```redis
XGROUP DESTROY orders:stream order-workers
```

This deletes the group and its associated group state.

It does not delete the stream itself.

### 🖆 Inspect Consumer Groups

```redis
XINFO GROUPS orders:stream
```

This displays information about existing groups.

### 🖆 Create a Consumer Explicitly

```redis
XGROUP CREATECONSUMER orders:stream order-workers worker-1
```

This explicitly creates a consumer within the group.

In many workflows, Redis creates the consumer automatically when it first reads entries under that consumer name.

### 🖆 Delete a Consumer

```redis
XGROUP DELCONSUMER orders:stream order-workers worker-1
```

This removes the consumer from the group.

Before deleting a consumer, inspect its pending entries and decide how they should be recovered or handled.

Deleting a consumer does not automatically complete its unfinished work.

# 🗁 XREADGROUP — Read Entries Through a Consumer Group

`XREADGROUP` reads stream entries as a member of a consumer group.

Syntax:

```redis
XREADGROUP GROUP group consumer
    [COUNT count]
    [BLOCK milliseconds]
    [NOACK]
    STREAMS key [key ...] id [id ...]
```

Example:

```redis
XREADGROUP GROUP order-workers worker-1
    STREAMS orders:stream >
```

The `>` ID means Redis should deliver entries that have not previously been delivered to another consumer in this group.

### 🖆 Read Multiple Entries

```redis
XREADGROUP GROUP order-workers worker-1
    COUNT 5
    STREAMS orders:stream >
```

This requests up to five new entries.

### 🖆 Blocking Consumer Reads

```redis
XREADGROUP GROUP order-workers worker-1
    BLOCK 5000
    STREAMS orders:stream >
```

The consumer waits for new entries for up to five seconds.

Blocking reads are useful for background workers that should remain idle until new work arrives.

### 🖆 Read Pending Entries

Use a specific ID instead of `>`:

```redis
XREADGROUP GROUP order-workers worker-1
    STREAMS orders:stream 0
```

This reads pending entries previously delivered to the same consumer, starting after the supplied ID.

It does not read another consumer's pending entries.

To recover another consumer's pending entries, use commands such as `XCLAIM` or `XAUTOCLAIM`.

### 🖆 Understanding NOACK

`NOACK` tells Redis not to add newly delivered entries to the Pending Entries List.

Example:

```redis
XREADGROUP GROUP order-workers worker-1
    NOACK
    STREAMS orders:stream >
```

This avoids acknowledgment tracking, but removes an important recovery mechanism.

For work that must be reliably processed, normal acknowledgment tracking is generally preferable.

# 🗁 Understanding Message Distribution

Consider a stream containing five entries:

```text
orders:stream

ID       orderId
----------------
1000-0   1001
1001-0   1002
1002-0   1003
1003-0   1004
1004-0   1005
```

Three consumers belong to the same group:

* `worker-1`
* `worker-2`
* `worker-3`

As workers request new entries, Redis assigns entries to them.

One possible distribution:

```text
             Consumer Group
              order-workers
                    |
          +---------+---------+
          |         |         |
          v         v         v
       worker-1  worker-2  worker-3
          |         |         |
          v         v         v
        1000-0    1001-0    1002-0
        1003-0    1004-0
```

The exact distribution depends on consumer read timing and requested batch sizes.

Redis does not guarantee equal distribution or completion order.

# 🗁 XACK — Acknowledge Processed Entries

When a consumer successfully processes an entry, it should acknowledge that entry.

`XACK` removes acknowledged entries from the group's Pending Entries List.

Syntax:

```redis
XACK key group id [id ...]
```

Example:

```redis
XACK orders:stream order-workers 1000-0
```

Acknowledge multiple entries:

```redis
XACK orders:stream order-workers 1001-0 1002-0
```

Redis returns the number of entries successfully acknowledged.

### 🖆 Typical Processing Workflow

```text
            Read Entry
                |
                v
          Process Message
                |
                v
        Processing Successful?
             /       \
           Yes        No
            |          |
            v          v
          XACK      Keep Pending
```

The acknowledgment should normally happen after successful processing.

If a worker acknowledges an entry before completing the actual work, a failure can cause that work to be lost from the group's pending-entry tracking.

# 🗁 Understanding the Pending Entries List

The Pending Entries List tracks entries that have been delivered but not acknowledged.

For example:

```text
Stream Entry: 1000-0
Consumer: worker-1
Status: Pending
```

If `worker-1` receives the entry but crashes before acknowledging it, the entry remains pending.

This information allows another consumer to recover unfinished work.

### 🖆 Inspect Pending Entries

Use `XPENDING`.

Syntax:

```redis
XPENDING key group
```

Example:

```redis
XPENDING orders:stream order-workers
```

This provides a summary containing information such as:

* Number of pending entries.
* Smallest pending ID.
* Largest pending ID.
* Number of pending entries assigned to each consumer.

### 🖆 Inspect Individual Pending Entries

```redis
XPENDING orders:stream order-workers - + 10
```

This returns up to ten pending entries.

The detailed output includes:

* Entry ID.
* Assigned consumer.
* Idle time.
* Delivery count.

This information is useful for monitoring workers and detecting messages that may need recovery.

# 🗁 XCLAIM — Transfer Pending Entries

`XCLAIM` transfers ownership of pending entries from one consumer to another.

This is useful when a consumer fails or becomes unresponsive.

Syntax:

```redis
XCLAIM key group consumer min-idle-time id [id ...]
```

Example:

```redis
XCLAIM orders:stream order-workers worker-2
    60000 1000-0
```

This attempts to transfer entry `1000-0` to `worker-2`, provided its idle time satisfies the specified minimum.

### 🖆 Claim Multiple Entries

```redis
XCLAIM orders:stream order-workers worker-2
    60000 1000-0 1001-0
```

Redis returns the entries successfully claimed.

### 🖆 When to Use XCLAIM

Use `XCLAIM` when:

* You already know the pending entry IDs.
* You have identified a consumer that is no longer processing work.
* You want to transfer specific entries to another consumer.
* You are implementing a custom recovery mechanism.

The minimum idle time helps prevent reclaiming entries that are still actively being processed.

# 🗁 XAUTOCLAIM — Automatically Recover Pending Entries

`XAUTOCLAIM` scans a consumer group's pending entries and claims entries that have remained idle for a specified period.

Syntax:

```redis
XAUTOCLAIM key group consumer min-idle-time start
    [COUNT count]
    [JUSTID]
```

Example:

```redis
XAUTOCLAIM orders:stream order-workers worker-2
    60000 0-0 COUNT 10
```

This attempts to claim up to ten eligible pending entries for `worker-2`.

### 🖆 Understanding Its Parameters

| Parameter | Purpose |
| --- | --- |
| `key` | Stream name |
| `group` | Consumer group name |
| `consumer` | Consumer receiving claimed entries |
| `min-idle-time` | Minimum idle duration in milliseconds |
| `start` | Starting ID for the scan |
| `COUNT` | Maximum number of entries to return in the scan |
| `JUSTID` | Return IDs rather than complete entry data |

### 🖆 Understanding the Cursor

`XAUTOCLAIM` returns a next-start ID.

Use that ID in the next call to continue scanning.

When the returned cursor reaches `0-0`, the scan has reached the end of the pending-entry iteration.

For a continuous recovery process, repeat the scan as appropriate.

### 🖆 Redis Version Consideration

`XAUTOCLAIM` was introduced in Redis 6.2.

Its response structure and behavior should be checked against the deployed Redis version.

# 🗁 Consumer Group Metadata

Use `XINFO GROUPS` to inspect group information:

```redis
XINFO GROUPS orders:stream
```

Use `XINFO CONSUMERS` to inspect consumers:

```redis
XINFO CONSUMERS orders:stream order-workers
```

These commands help answer operational questions:

* How many consumers are active?
* How many entries are pending?
* Which consumers own pending entries?
* How far has a group progressed?
* Are consumers becoming idle?
* Is processing falling behind?

Monitoring pending entries and consumer activity is important for production systems.

# 🗁 Complete Consumer Group Workflow

The following lab demonstrates a basic processing lifecycle.

### 🖆 Create a Stream

```redis
XADD orders:stream * orderId 1001 status created
XADD orders:stream * orderId 1002 status created
XADD orders:stream * orderId 1003 status created
```

### 🖆 Create a Consumer Group

```redis
XGROUP CREATE orders:stream order-workers 0
```

The group starts from the beginning of the stream.

### 🖆 Read Entries as a Consumer

```redis
XREADGROUP GROUP order-workers worker-1
    COUNT 2
    STREAMS orders:stream >
```

The consumer receives up to two entries.

### 🖆 Inspect Pending Entries

```redis
XPENDING orders:stream order-workers
```

The delivered entries should appear as pending until acknowledged.

### 🖆 Acknowledge Processed Entries

Use the actual IDs returned by the read:

```redis
XACK orders:stream order-workers 1000-0 1001-0
```

### 🖆 Read the Remaining Entry

```redis
XREADGROUP GROUP order-workers worker-2
    STREAMS orders:stream >
```

The next consumer can receive the remaining new entry.

### 🖆 Inspect Group Progress

```redis
XINFO GROUPS orders:stream
```

### 🖆 Inspect Consumer Activity

```redis
XINFO CONSUMERS orders:stream order-workers
```

This workflow demonstrates how Redis tracks message delivery and processing progress.

# 🗁 Designing Reliable Consumer Workers

A consumer group provides useful processing coordination, but the application must still handle failures correctly.

### 🖆 Process Before Acknowledging

A worker should acknowledge an entry after its business operation succeeds.

```text
Read
  |
  v
Validate
  |
  v
Process
  |
  v
Persist Result
  |
  v
Acknowledge
```

### 🖆 Use Idempotent Processing

A message may be delivered again after a failure or recovery operation.

The business operation should be safe to repeat.

For example, use an order ID or event ID as an idempotency key.

### 🖆 Set a Reasonable Claim Threshold

The minimum idle time used by `XCLAIM` or `XAUTOCLAIM` should account for normal processing duration.

A threshold that is too short can cause another worker to claim an entry that is still being processed.

### 🖆 Monitor Pending Entries

A growing pending-entry count may indicate:

* Slow processing.
* Failed workers.
* Missing acknowledgments.
* Insufficient consumer capacity.
* Poison messages.

### 🖆 Separate Consumer Identity

Each worker should use a stable and unique consumer name within its group.

For example:

```text
order-worker:instance-01
order-worker:instance-02
order-worker:instance-03
```

This makes monitoring and recovery easier.

# 🗁 Node.js Consumer Group Example

The official Redis Node.js client supports consumer-group operations.

Install the package:

```bash
npm install redis
```

The following example creates a group, reads messages, processes them, and acknowledges successful processing.

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", console.error);

await redis.connect();

const STREAM = "orders:stream";
const GROUP = "order-workers";
const CONSUMER = `worker-${process.pid}`;

try {
  await redis.xGroupCreate(
    STREAM,
    GROUP,
    "0",
    { MKSTREAM: true },
  );
} catch (error) {
  if (!error.message.includes("BUSYGROUP")) {
    throw error;
  }
}

async function processOrder(entry) {
  const orderId = entry.message.orderId;
  const status = entry.message.status;

  console.log("Processing order:", orderId, status);

  // Perform the business operation here.
  // Make the operation idempotent.
}

async function consume() {
  while (true) {
    const results = await redis.xReadGroup(
      GROUP,
      CONSUMER,
      [
        {
          key: STREAM,
          id: ">",
        },
      ],
      {
        COUNT: 10,
        BLOCK: 5000,
      },
    );

    if (!results) {
      continue;
    }

    for (const stream of results) {
      for (const entry of stream.messages) {
        try {
          await processOrder(entry);

          await redis.xAck(
            STREAM,
            GROUP,
            entry.id,
          );
        } catch (error) {
          console.error(
            "Processing failed:",
            entry.id,
            error,
          );

          // Leave the entry pending for recovery.
        }
      }
    }
  }
}

await consume();
```

This is a basic worker implementation.

A production worker should also implement graceful shutdown, connection recovery, pending-entry recovery, bounded concurrency, and appropriate retry and dead-letter handling.

# 🗁 Important Consumer Group Considerations

### 🖆 Consumer Groups Are Not Broadcast Groups

Within one group, new entries are distributed among consumers.

If multiple independent services must each receive every event, create separate consumer groups.

For example:

```text
                  orders:stream
                       |
             +---------+---------+
             |                   |
             v                   v
        notification-group   analytics-group
             |                   |
          Workers             Workers
```

Each group maintains its own processing position.

### 🖆 Acknowledgment Is Not Business-Level Exactly-Once Processing

`XACK` removes an entry from the pending list.

It does not guarantee that an external database transaction, payment, or API request happened exactly once.

Use idempotency and appropriate transaction or coordination strategies.

### 🖆 Pending Entries Need Recovery

A consumer can crash after receiving an entry.

Without recovery, the entry can remain pending indefinitely.

Use `XPENDING`, `XCLAIM`, or `XAUTOCLAIM` to inspect and recover abandoned work.

### 🖆 Consumer Removal Requires Care

Removing a consumer with pending entries can leave those entries requiring reassignment.

Inspect pending entries before removing consumers.

### 🖆 Stream Retention Must Consider Consumer Progress

Trimming old stream entries can affect pending processing and recovery.

Choose retention policies based on application requirements and consumer-group state.

# 🗁 Hands-on Practice

### 🖆 Exercise: Build an Order Worker Group

Create:

* `orders:stream`
* `order-workers`
* `worker-1`
* `worker-2`
* `worker-3`

Add at least ten order events.

Distribute them among the workers and observe the pending-entry list.

### 🖆 Exercise: Test Acknowledgments

Read entries using `XREADGROUP`.

Acknowledge only some entries.

Inspect the remaining pending entries with `XPENDING`.

### 🖆 Exercise: Simulate a Worker Failure

Read entries using `worker-1` but do not acknowledge them.

Use `XPENDING` to identify the pending entries.

Then use `XCLAIM` to transfer an eligible entry to `worker-2`.

Verify that the new consumer owns the entry.

### 🖆 Exercise: Automatic Recovery

Create pending entries and use `XAUTOCLAIM` to recover entries that exceed a chosen idle threshold.

Observe the returned cursor and continue scanning.

### 🖆 Exercise: Multiple Consumer Groups

Create two independent groups:

* `notification-group`
* `analytics-group`

Verify that both groups can independently process the same stream entries.

### 🖆 Exercise: Build a Reliable Worker

Implement a Node.js worker with:

* Unique consumer identity.
* Message validation.
* Idempotent processing.
* Successful processing acknowledgment.
* Pending-entry inspection.
* Failed-message recovery.
* Graceful shutdown.

# 🗁 Knowledge Check

* What is a Redis consumer group?
* How does a consumer group differ from an independent `XREAD` consumer?
* What is the purpose of `XGROUP CREATE`?
* What is the difference between starting a group at `0` and `$`?
* What does `XREADGROUP` do?
* What does the `>` ID represent?
* What is the Pending Entries List?
* Why should messages be acknowledged after successful processing?
* What does `XACK` do?
* What information does `XPENDING` provide?
* How does `XCLAIM` transfer message ownership?
* How does `XAUTOCLAIM` help recover pending messages?
* Why should consumer names be unique?
* Why are idempotent operations important?
* How can multiple consumer groups independently process the same stream?

# 🗁 Key Takeaways

* Consumer groups coordinate multiple consumers reading the same stream.
* `XGROUP CREATE` creates a group.
* `XREADGROUP` reads entries through a group.
* `>` requests new entries not previously delivered to another consumer in that group.
* `XACK` acknowledges successfully processed entries.
* The Pending Entries List tracks delivered but unacknowledged entries.
* `XPENDING` inspects pending entries.
* `XCLAIM` transfers ownership of specific pending entries.
* `XAUTOCLAIM` scans and recovers eligible pending entries.
* `XINFO` provides group and consumer metadata.
* Separate consumer groups allow independent applications to process the same events.
* Reliable processing requires idempotency, acknowledgments, recovery, and appropriate retention policies.

# 🗁 Further Reading

* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis XGROUP](https://redis.io/docs/latest/commands/xgroup/)
* [Redis XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/)
* [Redis XACK](https://redis.io/docs/latest/commands/xack/)
* [Redis XPENDING](https://redis.io/docs/latest/commands/xpending/)
* [Redis XCLAIM](https://redis.io/docs/latest/commands/xclaim/)
* [Redis XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/)
* [Redis XINFO](https://redis.io/docs/latest/commands/xinfo/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
