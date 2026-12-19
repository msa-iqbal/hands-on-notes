# Redis Stream Commands

Redis Streams provides a collection of commands for creating, appending, reading, inspecting, trimming, and managing stream entries.

These commands allow applications to build event-driven systems, asynchronous processing pipelines, and message-processing architectures.

The most important Redis Stream commands include:

| Command | Purpose |
| --- | --- |
| `XADD` | Append an entry to a stream |
| `XRANGE` | Read entries within an ID range |
| `XREVRANGE` | Read entries in reverse order |
| `XREAD` | Read entries from one or more streams |
| `XLEN` | Return the number of stream entries |
| `XDEL` | Delete specific stream entries |
| `XTRIM` | Remove older entries according to a retention policy |
| `XINFO` | Inspect stream and consumer metadata |
| `XGROUP` | Manage consumer groups |
| `XREADGROUP` | Read entries through a consumer group |
| `XACK` | Acknowledge processed entries |
| `XPENDING` | Inspect pending entries |
| `XCLAIM` | Assign pending entries to another consumer |
| `XAUTOCLAIM` | Automatically claim eligible pending entries |
| `XSETID` | Set stream metadata related to the last generated ID |

This document focuses on the commands used to manage stream entries and inspect stream data. Consumer-group commands are introduced here and covered in detail in subsequent documents.

# 🗁 XADD — Append Stream Entries

`XADD` appends a new entry to a stream.

Syntax:

```redis
XADD key [NOMKSTREAM] [KEEPREF | DELREF | ACKED]
     [MAXLEN [~] threshold | MINID [~] id]
     id field value [field value ...]
```

The commonly used form is:

```redis
XADD stream-key * field value [field value ...]
```

Example:

```redis
XADD orders:stream * orderId 1001 status created total 250.75
```

Redis automatically generates an entry ID.

Add another entry:

```redis
XADD orders:stream * orderId 1002 status processing total 500
```

Each entry can contain multiple field-value pairs.

### 🖆 Use a Custom Entry ID

You can provide an explicit ID:

```redis
XADD orders:stream 1000-0 orderId 1001 status created
```

The new ID must be greater than the stream's previous top ID.

Redis normally generates IDs using `*`, so manual IDs are mainly useful for specialized ingestion workflows.

### 🖆 Prevent Automatic Stream Creation

Use `NOMKSTREAM` when the stream must already exist:

```redis
XADD orders:stream NOMKSTREAM * orderId 1003 status created
```

If the stream does not exist, Redis does not create it and returns a null result.

### 🖆 Limit Stream Length During Insertion

Use `MAXLEN` to trim older entries while appending:

```redis
XADD orders:stream MAXLEN 1000 * orderId 1004 status created
```

Use approximate trimming for better efficiency in many workloads:

```redis
XADD orders:stream MAXLEN ~ 1000 * orderId 1005 status created
```

The `~` option allows Redis to retain slightly more than the specified threshold.

### 🖆 Trim by Minimum ID

Use `MINID` to remove entries with IDs older than a specified boundary:

```redis
XADD orders:stream MINID ~ 1763971200000-0 * orderId 1006 status created
```

This retains entries at or above the chosen minimum ID, subject to approximate trimming.

### 🖆 Keep the Stream From Being Created

A useful application pattern is to ensure that producers only append to an explicitly provisioned stream:

```redis
XADD events:stream NOMKSTREAM * type user.registered userId 501
```

This helps enforce stream lifecycle management at the application level.

# 🗁 XRANGE — Read Entries in an ID Range

`XRANGE` retrieves stream entries between two IDs in ascending order.

Syntax:

```redis
XRANGE key start end [COUNT count]
```

Read every entry:

```redis
XRANGE orders:stream - +
```

Here:

* `-` represents the minimum ID boundary.
* `+` represents the maximum ID boundary.

### 🖆 Read a Limited Number of Entries

```redis
XRANGE orders:stream - + COUNT 5
```

Returns up to five matching entries.

### 🖆 Read Entries After a Specific ID

Use an opening parenthesis to make the lower bound exclusive:

```redis
XRANGE orders:stream (1000-0 +
```

This returns entries with IDs greater than `1000-0`.

### 🖆 Read Entries Within a Specific Range

```redis
XRANGE orders:stream 1000-0 2000-0
```

Both boundaries are inclusive unless explicitly made exclusive.

`XRANGE` is useful for inspecting event history and retrieving specific portions of a stream.

# 🗁 XREVRANGE — Read Entries in Reverse Order

`XREVRANGE` retrieves entries in descending ID order.

Syntax:

```redis
XREVRANGE key end start [COUNT count]
```

Notice that the command accepts the end boundary before the start boundary.

Read all entries in reverse order:

```redis
XREVRANGE orders:stream + -
```

Read the five newest entries:

```redis
XREVRANGE orders:stream + - COUNT 5
```

This is useful when an application needs the most recent events first.

# 🗁 XREAD — Read Entries From Streams

`XREAD` retrieves entries from one or more streams.

Syntax:

```redis
XREAD [COUNT count] [BLOCK milliseconds]
     STREAMS key [key ...] id [id ...]
```

Example:

```redis
XREAD STREAMS orders:stream 0
```

This reads entries with IDs greater than `0`.

### 🖆 Read From Multiple Streams

```redis
XREAD STREAMS orders:stream payments:stream 0 0
```

Each stream has a corresponding starting ID.

The number of stream keys must match the number of IDs.

### 🖆 Limit the Number of Entries

```redis
XREAD COUNT 10 STREAMS orders:stream 0
```

Returns up to ten entries across the requested streams.

### 🖆 Blocking Reads

Use `BLOCK` to wait for new entries:

```redis
XREAD BLOCK 5000 STREAMS orders:stream $
```

Redis waits up to five seconds for new entries.

The `$` ID means the current end of the stream when the command begins waiting.

It is intended for waiting for future entries, not retrieving existing history.

### 🖆 Non-Blocking vs Blocking Reads

| Feature | Non-blocking | Blocking |
| --- | --- | --- |
| Behavior | Returns immediately | Waits for new entries |
| Empty stream | Returns null | Waits until timeout or new data |
| Resource usage | Can encourage repeated polling | Efficiently waits for data |
| Typical use | Historical reads | Live event consumption |

A common application pattern is to read existing entries from a known ID and then continue using blocking reads from the last observed ID.

# 🗁 XLEN — Count Stream Entries

`XLEN` returns the number of entries currently stored in a stream.

Syntax:

```redis
XLEN key
```

Example:

```redis
XLEN orders:stream
```

Possible response:

```text
(integer) 25
```

This indicates that the stream currently contains 25 entries.

If the stream does not exist, Redis returns:

```text
(integer) 0
```

Use `XLEN` to inspect stream size and monitor retention behavior.

# 🗁 XDEL — Delete Specific Entries

`XDEL` removes specific entries using their IDs.

Syntax:

```redis
XDEL key id [id ...]
```

Example:

```redis
XDEL orders:stream 1763971200000-0
```

Delete multiple entries:

```redis
XDEL orders:stream 1763971200001-0 1763971200002-0
```

Redis returns the number of entries successfully deleted.

Important considerations:

* Deletion does not necessarily reclaim all underlying stream memory immediately.
* Stream entry deletion can interact with consumer-group pending-entry references.
* Redis supports different reference-handling options in modern versions.
* Deleting an entry does not mean that every consumer has processed it.

For most retention requirements, `XTRIM` is more suitable than manually deleting individual entries.

# 🗁 XTRIM — Control Stream Retention

`XTRIM` removes entries according to a retention boundary.

It helps prevent streams from growing indefinitely.

Syntax:

```redis
XTRIM key MAXLEN [~] count
```

Or:

```redis
XTRIM key MINID [~] id
```

### 🖆 Trim by Maximum Length

Keep approximately the newest 1000 entries:

```redis
XTRIM orders:stream MAXLEN ~ 1000
```

Use exact trimming:

```redis
XTRIM orders:stream MAXLEN 1000
```

Exact trimming may require more work than approximate trimming.

### 🖆 Trim by Minimum ID

```redis
XTRIM orders:stream MINID ~ 1763971200000-0
```

This removes entries older than the specified ID boundary.

### 🖆 Understanding Reference Handling

Modern Redis versions support reference-handling options for stream trimming and deletion.

| Option | Behavior |
| --- | --- |
| `KEEPREF` | Retains references in consumer-group pending-entry lists |
| `DELREF` | Removes references from pending-entry lists |
| `ACKED` | Trims only entries acknowledged by all consumer groups |

`KEEPREF` is the default behavior when no reference-handling option is specified in versions supporting these options.

The `ACKED` option is useful when consumer-group processing progress matters, but it does not automatically define a complete retention policy.

Check command availability and behavior against the deployed Redis version.

# 🗁 XINFO — Inspect Stream Metadata

`XINFO` provides information about streams and consumer groups.

Important subcommands:

* `XINFO STREAM`
* `XINFO GROUPS`
* `XINFO CONSUMERS`

### 🖆 XINFO STREAM

Inspect a stream:

```redis
XINFO STREAM orders:stream
```

Useful information includes:

* Length.
* Number of consumer groups.
* First entry.
* Last entry.
* Last generated ID.
* Recorded stream metadata.

Use it to understand the current state of a stream.

### 🖆 XINFO GROUPS

Inspect consumer groups:

```redis
XINFO GROUPS orders:stream
```

This displays information such as:

* Group name.
* Number of consumers.
* Number of pending entries.
* Last delivered ID.
* Entries read and lag information when available.

### 🖆 XINFO CONSUMERS

Inspect consumers belonging to a group:

```redis
XINFO CONSUMERS orders:stream order-workers
```

This provides information such as:

* Consumer name.
* Pending-entry count.
* Idle time.
* Inactive time where supported.

Consumer-group commands and metadata are explored in the consumer groups document.

# 🗁 XSETID — Set Stream Metadata

`XSETID` sets the stream's last-generated ID metadata.

Syntax:

```redis
XSETID key last-id [ENTRIESADDED entries-added] [MAXDELETEDID max-deleted-id]
```

Example:

```redis
XSETID orders:stream 2000-0
```

This updates the stream's last-generated ID metadata.

It does not insert a new stream entry.

Advanced options can also update additional stream metadata on supported Redis versions.

Use this command carefully, especially when manually importing or reconstructing stream data.

# 🗁 Stream Command Reference

| Command | Main purpose |
| --- | --- |
| `XADD` | Append entries |
| `XRANGE` | Read ascending ID range |
| `XREVRANGE` | Read descending ID range |
| `XREAD` | Read from one or more streams |
| `XLEN` | Count entries |
| `XDEL` | Delete specific entries |
| `XTRIM` | Trim entries by retention policy |
| `XINFO STREAM` | Inspect stream metadata |
| `XINFO GROUPS` | Inspect consumer groups |
| `XINFO CONSUMERS` | Inspect consumers |
| `XSETID` | Change last-generated ID metadata |

# 🗁 Practical Lab: Complete Stream Workflow

### 🖆 Create a Stream

Add three order events:

```redis
XADD orders:stream * orderId 1001 status created
XADD orders:stream * orderId 1002 status created
XADD orders:stream * orderId 1003 status processing
```

### 🖆 Inspect the Stream

```redis
XLEN orders:stream
XINFO STREAM orders:stream
XRANGE orders:stream - +
```

### 🖆 Retrieve Recent Events

```redis
XREVRANGE orders:stream + - COUNT 2
```

### 🖆 Append More Entries

```redis
XADD orders:stream * orderId 1004 status shipped
XADD orders:stream * orderId 1005 status cancelled
```

### 🖆 Read New Entries

First inspect the IDs:

```redis
XRANGE orders:stream - +
```

Then read entries after a known ID:

```redis
XREAD STREAMS orders:stream 0
```

Replace `0` with a real ID when you want to continue from a particular position.

### 🖆 Trim the Stream

Keep approximately the newest three entries:

```redis
XTRIM orders:stream MAXLEN ~ 3
```

Check the result:

```redis
XLEN orders:stream
XRANGE orders:stream - +
```

Remember that approximate trimming may retain more than the requested threshold.

# 🗁 Node.js Stream Commands

The official Redis Node.js client supports stream operations.

Install:

```bash
npm install redis
```

### 🖆 Add a Stream Entry

```javascript
import { createClient } from "redis";

const redis = createClient();

redis.on("error", console.error);

await redis.connect();

const id = await redis.xAdd(
  "orders:stream",
  "*",
  {
    orderId: "1001",
    status: "created",
    total: "250.75",
  },
);

console.log("Entry ID:", id);

await redis.close();
```

### 🖆 Read Stream Entries

```javascript
const entries = await redis.xRange(
  "orders:stream",
  "-",
  "+",
);

console.log(entries);
```

### 🖆 Read Recent Entries

```javascript
const entries = await redis.xRevRange(
  "orders:stream",
  "+",
  "-",
  {
    COUNT: 5,
  },
);

console.log(entries);
```

### 🖆 Inspect Stream Length

```javascript
const length = await redis.xLen("orders:stream");

console.log("Stream length:", length);
```

### 🖆 Trim the Stream

```javascript
const removed = await redis.xTrim(
  "orders:stream",
  "MAXLEN",
  1000,
  true,
);

console.log("Entries removed:", removed);
```

Client method signatures can vary across node-redis versions. Consult the installed package's documentation when adapting examples.

# 🗁 Common Mistakes

### 🖆 Confusing `XRANGE` and `XREVRANGE`

`XRANGE` uses ascending order.

`XREVRANGE` uses descending order and accepts the end boundary before the start boundary.

### 🖆 Misusing the `$` ID

`$` means the current end position when used with commands such as `XREAD`.

It is not a permanent bookmark.

For continuous processing, store and reuse the last successfully handled ID or use consumer groups.

### 🖆 Assuming `MAXLEN` Is Always Exact

Approximate trimming uses `~` and may retain more entries than the threshold.

Use exact trimming when the precise length requirement justifies its additional cost.

### 🖆 Trimming Before Consumers Finish

Removing entries that consumers still need can affect recovery and pending-entry management.

Design retention around consumer progress.

### 🖆 Treating Stream IDs as Business IDs

A stream ID identifies an entry, not an order, user, payment, or other business entity.

Store business identifiers in entry fields.

# 🗁 Hands-on Practice

### 🖆 Exercise: Stream Management

Create a stream called `payments:stream`.

Add ten payment events containing:

* `paymentId`
* `orderId`
* `amount`
* `status`

Practice reading, counting, inspecting, and trimming entries.

### 🖆 Exercise: Range Queries

Use `XRANGE` to retrieve:

* All entries.
* The first five entries.
* Entries after a specific ID.
* Entries within an ID range.

Use `XREVRANGE` to retrieve the newest five entries.

### 🖆 Exercise: Blocking Reads

Open two Redis CLI terminals.

In the first terminal:

```redis
XREAD BLOCK 10000 STREAMS payments:stream $
```

In the second terminal:

```redis
XADD payments:stream * paymentId 501 status completed amount 250
```

Observe how the blocking reader receives the new entry.

### 🖆 Exercise: Retention Management

Create a stream with at least twenty entries.

Compare:

```redis
XTRIM payments:stream MAXLEN 10
```

With:

```redis
XTRIM payments:stream MAXLEN ~ 10
```

Observe the difference between exact and approximate trimming.

# 🗁 Knowledge Check

* What is the purpose of `XADD`?
* Why is `*` used when generating stream IDs?
* What does `NOMKSTREAM` do?
* How does `XRANGE` differ from `XREVRANGE`?
* What does `COUNT` control?
* What is the purpose of `XREAD`?
* What does the `$` ID mean in a blocking read?
* What does `XLEN` return?
* How does `XDEL` differ from `XTRIM`?
* What is the difference between exact and approximate trimming?
* What does `XINFO STREAM` provide?
* What is the purpose of `XSETID`?
* Why should stream retention consider consumer progress?
* Why should applications store business identifiers separately from stream IDs?

# 🗁 Key Takeaways

* `XADD` appends entries to Redis Streams.
* Stream IDs establish entry identity and ordering.
* `XRANGE` reads entries in ascending order.
* `XREVRANGE` reads entries in descending order.
* `XREAD` supports reading from multiple streams and blocking for new entries.
* `XLEN` reports the current number of entries.
* `XDEL` removes specific entries.
* `XTRIM` manages stream retention.
* `XINFO` exposes stream and consumer metadata.
* `XSETID` changes stream ID metadata without inserting an entry.
* Retention policies should account for consumers that may still need older entries.

# 🗁 Further Reading

* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)
* [Redis XADD](https://redis.io/docs/latest/commands/xadd/)
* [Redis XRANGE](https://redis.io/docs/latest/commands/xrange/)
* [Redis XREVRANGE](https://redis.io/docs/latest/commands/xrevrange/)
* [Redis XREAD](https://redis.io/docs/latest/commands/xread/)
* [Redis XTRIM](https://redis.io/docs/latest/commands/xtrim/)
* [Redis XDEL](https://redis.io/docs/latest/commands/xdel/)
* [Redis XINFO](https://redis.io/docs/latest/commands/xinfo/)
* [Redis XSETID](https://redis.io/docs/latest/commands/xsetid/)
