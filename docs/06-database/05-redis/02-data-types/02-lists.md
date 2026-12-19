# Redis Lists

Redis Lists are ordered collections of strings that support efficient insertion and removal of elements from both ends.

They are commonly used to implement queues, stacks, task processing systems, activity feeds, message buffers, and other sequential data structures.

Unlike Redis Strings, which store a single value per key, Redis Lists store multiple values under one key while preserving their order.

This document covers Redis List fundamentals, insertion and removal commands, indexing, list manipulation, blocking operations, queue and stack implementations, and practical application patterns.

# 🗁 What Are Redis Lists?

A Redis List is an ordered collection of string elements.

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-3"
```

The list now contains:

```text
1) "task-1"
2) "task-2"
3) "task-3"
```

Redis Lists preserve insertion order and allow elements to be added or removed from either end.

Important characteristics:

| Characteristic | Description |
| --- | --- |
| Data structure | Ordered sequence of strings |
| Ordering | Preserves element order |
| Duplicates | Allowed |
| Insertion | Supports both left and right insertion |
| Removal | Supports both left and right removal |
| Indexing | Zero-based, with negative indexes supported |
| Maximum length | Up to \(2^{32}-1\) elements per list |
| Element size | Each string element can be up to 512 MB |
| Atomicity | Individual commands execute atomically |
| Expiration | Lists support key-level TTL |

Redis internally uses a compact representation based on quicklists, which combine linked-list organization with packed elements to balance memory efficiency and access performance.

# 🗁 LPUSH Command

`LPUSH` inserts one or more elements at the beginning (left side) of a list.

Syntax:

```redis
LPUSH key element [element ...]
```

Example:

```redis
LPUSH tasks "task-1"
```

Add more elements:

```redis
LPUSH tasks "task-2" "task-3"
```

Redis inserts multiple supplied elements from left to right in command argument order, placing each new element at the head.

The resulting list is:

```text
1) "task-3"
2) "task-2"
3) "task-1"
```

Inspect the list:

```redis
LRANGE tasks 0 -1
```

`LPUSH` creates the list automatically if the key does not exist.

# 🗁 RPUSH Command

`RPUSH` inserts one or more elements at the end (right side) of a list.

Syntax:

```redis
RPUSH key element [element ...]
```

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-3"
```

Result:

```text
1) "task-1"
2) "task-2"
3) "task-3"
```

This is useful when implementing FIFO queues because new tasks can be added at the tail and consumed from the head.

`RPUSH` also creates the list if it does not exist.

# 🗁 LPUSHX Command

`LPUSHX` inserts elements at the beginning only when the list already exists.

Syntax:

```redis
LPUSHX key element [element ...]
```

Example:

```redis
LPUSHX existing:tasks "urgent-task"
```

If the list exists, the elements are inserted.

If the key does not exist, Redis does not create a list.

This command is useful when an application must modify an existing list without creating a new one.

# 🗁 RPUSHX Command

`RPUSHX` inserts elements at the end only when the list already exists.

Syntax:

```redis
RPUSHX key element [element ...]
```

Example:

```redis
RPUSHX existing:tasks "new-task"
```

If the key does not exist, the command does nothing.

# 🗁 LPOP Command

`LPOP` removes and returns the first element from a list.

Syntax:

```redis
LPOP key
```

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-3"

LPOP tasks
```

Output:

```text
"task-1"
```

Remaining list:

```redis
LRANGE tasks 0 -1
```

Output:

```text
1) "task-2"
2) "task-3"
```

Remove multiple elements:

```redis
LPOP tasks 2
```

This removes and returns up to two elements from the beginning.

If the list becomes empty, Redis removes the key.

# 🗁 RPOP Command

`RPOP` removes and returns the last element from a list.

Syntax:

```redis
RPOP key
```

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-3"

RPOP tasks
```

Output:

```text
"task-3"
```

Remove multiple elements:

```redis
RPOP tasks 2
```

This removes and returns up to two elements from the end.

`LPOP` and `RPOP` are the fundamental operations for consuming elements from either side of a Redis List.

# 🗁 LRANGE Command

`LRANGE` retrieves a range of elements without removing them.

Syntax:

```redis
LRANGE key start stop
```

Example:

```redis
RPUSH products "Laptop" "Keyboard" "Mouse" "Monitor"

LRANGE products 0 -1
```

Output:

```text
1) "Laptop"
2) "Keyboard"
3) "Mouse"
4) "Monitor"
```

Retrieve the first two elements:

```redis
LRANGE products 0 1
```

Retrieve the last two elements:

```redis
LRANGE products -2 -1
```

Important details:

* Indexing starts at `0`.
* Negative indexes count backward from the end.
* The stop index is inclusive.
* `-1` represents the last element.
* Out-of-range indexes are handled without an error.

`LRANGE` is useful for displaying list contents, retrieving queue snapshots, and implementing basic pagination.

Its execution cost depends on the elements traversed and returned. Retrieving an entire large list can be expensive.

# 🗁 LLEN Command

`LLEN` returns the number of elements in a list.

Syntax:

```redis
LLEN key
```

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-3"

LLEN tasks
```

Output:

```text
(integer) 3
```

If the key does not exist:

```redis
LLEN missing:tasks
```

Output:

```text
(integer) 0
```

`LLEN` is useful for checking queue sizes and monitoring list workloads.

# 🗁 LINDEX Command

`LINDEX` retrieves an element using its index.

Syntax:

```redis
LINDEX key index
```

Example:

```redis
RPUSH languages "JavaScript" "Python" "PHP" "Go"

LINDEX languages 0
```

Output:

```text
"JavaScript"
```

Retrieve the last element:

```redis
LINDEX languages -1
```

Output:

```text
"Go"
```

Retrieve the third element:

```redis
LINDEX languages 2
```

Output:

```text
"PHP"
```

Redis Lists are optimized for operations at their ends. Accessing elements near the middle requires traversing the list and is generally less efficient than accessing elements near either end.

# 🗁 LSET Command

`LSET` replaces an existing element at a specified index.

Syntax:

```redis
LSET key index element
```

Example:

```redis
RPUSH languages "JavaScript" "Python" "PHP"

LSET languages 1 "TypeScript"
```

Inspect the result:

```redis
LRANGE languages 0 -1
```

Output:

```text
1) "JavaScript"
2) "TypeScript"
3) "PHP"
```

Negative indexes are supported.

Example:

```redis
LSET languages -1 "Go"
```

If the index is outside the valid range, Redis returns an error.

# 🗁 LINSERT Command

`LINSERT` inserts an element before or after an existing element.

Syntax:

```redis
LINSERT key BEFORE|AFTER pivot element
```

Example:

```redis
RPUSH tasks "task-1" "task-3"

LINSERT tasks BEFORE "task-3" "task-2"
```

Result:

```redis
LRANGE tasks 0 -1
```

Output:

```text
1) "task-1"
2) "task-2"
3) "task-3"
```

Insert after an existing element:

```redis
LINSERT tasks AFTER "task-3" "task-4"
```

Important behavior:

* Redis searches for the first matching pivot from the head.
* If the pivot does not exist, the command returns `-1`.
* If the list does not exist, the command returns `0`.
* The operation modifies the list atomically.

`LINSERT` is useful when an application needs to insert an element relative to an existing item.

# 🗁 LREM Command

`LREM` removes elements matching a specified value.

Syntax:

```redis
LREM key count element
```

The `count` argument controls the removal direction and quantity.

| Count | Behavior |
| --- | --- |
| Positive | Remove up to that many matches from the head |
| Negative | Remove up to that many matches from the tail |
| Zero | Remove all matching elements |

Example:

```redis
RPUSH tasks "task-1" "task-2" "task-1" "task-3"
```

Remove the first matching element:

```redis
LREM tasks 1 "task-1"
```

Remove up to two matching elements from the tail:

```redis
LREM tasks -2 "task-1"
```

Remove every matching element:

```redis
LREM tasks 0 "task-1"
```

This is useful for removing duplicate values or deleting specific entries from a list.

# 🗁 LTRIM Command

`LTRIM` keeps only a specified range of elements and removes everything outside that range.

Syntax:

```redis
LTRIM key start stop
```

Example:

```redis
RPUSH activity "event-1" "event-2" "event-3" "event-4" "event-5"

LTRIM activity 0 2
```

Remaining elements:

```text
1) "event-1"
2) "event-2"
3) "event-3"
```

A common use case is maintaining a list containing only the latest events.

Example:

```redis
LPUSH recent:activity "event-100"
LTRIM recent:activity 0 99
```

This keeps at most the first 100 elements.

Because `LTRIM` modifies the list, elements outside the selected range are permanently removed.

# 🗁 RPOPLPUSH Command

`RPOPLPUSH` removes the last element from a source list and inserts it at the beginning of a destination list.

Syntax:

```redis
RPOPLPUSH source destination
```

Example:

```redis
RPUSH pending "task-1" "task-2" "task-3"

RPOPLPUSH pending processing
```

The command:

* Removes `task-3` from `pending`.
* Inserts `task-3` at the beginning of `processing`.
* Returns the moved element.

Inspect both lists:

```redis
LRANGE pending 0 -1

LRANGE processing 0 -1
```

This command performs the move atomically.

It has been superseded by the more flexible `LMOVE` command and is deprecated in modern Redis documentation.

# 🗁 LMOVE Command

`LMOVE` atomically moves an element from one end of a source list to one end of a destination list.

Syntax:

```redis
LMOVE source destination LEFT|RIGHT LEFT|RIGHT
```

The first direction specifies where the element is removed from the source.

The second direction specifies where it is inserted into the destination.

Example:

```redis
RPUSH pending "task-1" "task-2" "task-3"

LMOVE pending processing RIGHT LEFT
```

This removes the rightmost element from `pending` and inserts it at the left side of `processing`.

The result is:

```text
pending:
1) "task-1"
2) "task-2"

processing:
1) "task-3"
```

Other combinations are possible:

| Command | Behavior |
| --- | --- |
| `LEFT LEFT` | Move source head to destination head |
| `LEFT RIGHT` | Move source head to destination tail |
| `RIGHT LEFT` | Move source tail to destination head |
| `RIGHT RIGHT` | Move source tail to destination tail |

`LMOVE` is useful for implementing atomic movement between processing queues.

# 🗁 Blocking List Commands

Normal list removal commands return immediately.

If the list is empty, they return a null result rather than waiting for an element.

Redis provides blocking commands for queue-processing workflows.

A blocking command waits until an element becomes available or the specified timeout expires.

**BLPOP**

Blocks until an element can be removed from the left side of one of the specified lists.

Syntax:

```redis
BLPOP key [key ...] timeout
```

Example:

```redis
BLPOP tasks 30
```

Redis waits for up to 30 seconds.

If an element becomes available, Redis removes and returns it.

Example response:

```text
1) "tasks"
2) "task-1"
```

If multiple keys are supplied, Redis checks them in the specified order when selecting an available element.

**BRPOP**

Blocks until an element can be removed from the right side of a list.

Example:

```redis
BRPOP tasks 30
```

**BLMOVE**

Blocks until an element can be moved from a source list to a destination list.

Syntax:

```redis
BLMOVE source destination LEFT|RIGHT LEFT|RIGHT timeout
```

Example:

```redis
BLMOVE pending processing RIGHT LEFT 30
```

This waits for an element in `pending`, then moves it atomically into `processing`.

**LMOVE versus BLMOVE**

| Command | Behavior |
| --- | --- |
| `LMOVE` | Returns immediately |
| `BLMOVE` | Waits when the source list is empty |
| `RPOPLPUSH` | Legacy atomic move command |
| `BLPOP` | Blocking removal from the left |
| `BRPOP` | Blocking removal from the right |

Blocking commands are especially useful when worker processes should wait for tasks instead of continuously polling Redis.

# 🗁 LMPOP and BLMPOP Commands

Redis also provides commands for removing multiple elements from lists.

**LMPOP**

Removes and returns elements from the first non-empty list among the specified keys.

Syntax:

```redis
LMPOP numkeys key [key ...] LEFT|RIGHT [COUNT count]
```

Example:

```redis
RPUSH queue:1 "task-1" "task-2"
RPUSH queue:2 "task-3" "task-4"

LMPOP 2 queue:1 queue:2 LEFT COUNT 2
```

Redis checks the supplied keys in order and removes up to two elements from the left side of the first non-empty list.

**BLMPOP**

Provides blocking behavior for the same general operation.

Syntax:

```redis
BLMPOP timeout numkeys key [key ...] LEFT|RIGHT [COUNT count]
```

Example:

```redis
BLMPOP 30 2 queue:1 queue:2 LEFT COUNT 2
```

This waits for an available list element or until the timeout expires.

These commands are useful when a worker needs to consume multiple elements in one operation.

# 🗁 Redis Lists as Queues

A queue follows the FIFO (First In, First Out) principle.

The first element inserted is the first element removed.

Redis Lists can implement queues by inserting at the right and removing from the left.

**Producer**

```redis
RPUSH jobs "job-1"
RPUSH jobs "job-2"
RPUSH jobs "job-3"
```

**Consumer**

```redis
LPOP jobs
```

The first returned element is:

```text
"job-1"
```

For a worker that should wait for incoming jobs:

```redis
BLPOP jobs 0
```

A timeout of `0` means wait indefinitely.

A producer can add a job while the consumer is blocked:

```redis
RPUSH jobs "job-4"
```

The waiting consumer receives the new job.

This is a simple queue pattern.

However, a normal `BLPOP` removes the job immediately. If the worker crashes after removal but before completing the task, the job can be lost.

For workflows requiring reliable delivery and acknowledgment, consider Redis Streams with consumer groups.

# 🗁 Redis Lists as Stacks

A stack follows the LIFO (Last In, First Out) principle.

The most recently inserted element is the first element removed.

Redis Lists can implement stacks by inserting and removing elements from the same end.

**Push elements**

```redis
LPUSH stack "item-1"
LPUSH stack "item-2"
LPUSH stack "item-3"
```

**Pop an element**

```redis
LPOP stack
```

Output:

```text
"item-3"
```

The most recently inserted element is removed first.

This is useful for:

* Undo history.
* Temporary processing stacks.
* Navigation history.
* Reversible workflows.

# 🗁 Queue and Stack Comparison

| Operation | Queue | Stack |
| --- | --- | --- |
| Principle | FIFO | LIFO |
| Insert | `RPUSH` | `LPUSH` |
| Remove | `LPOP` | `LPOP` |
| Alternative removal | `RPOP` with insertion at left | `RPOP` with insertion at right |
| Common use | Task processing | Undo history |

The choice of insertion and removal ends determines the behavior.

# 🗁 List Expiration

Redis Lists support key-level expiration.

Example:

```redis
RPUSH temporary:tasks "task-1" "task-2"

EXPIRE temporary:tasks 300
```

The entire list expires after five minutes.

Inspect the remaining lifetime:

```redis
TTL temporary:tasks
```

Set expiration while creating the list:

```redis
RPUSH temporary:tasks "task-3"

EXPIRE temporary:tasks 300
```

Expiration applies to the list key, not individual elements.

If an operation modifies an existing list, its TTL is generally preserved. Replacing the entire key through commands such as `SET` has different expiration behavior.

# 🗁 Redis Lists Performance Considerations

Redis Lists are optimized for operations at both ends.

Typical complexity:

| Command | Time Complexity |
| --- | --- |
| `LPUSH` | O(1) per inserted element |
| `RPUSH` | O(1) per inserted element |
| `LPOP` | O(1) per removed element |
| `RPOP` | O(1) per removed element |
| `LLEN` | O(1) |
| `LINDEX` | O(N) |
| `LRANGE` | O(S + N), where S is the distance to the start and N is the number of returned elements |
| `LSET` | O(N) |
| `LINSERT` | O(N) |
| `LREM` | O(N + M), where M is the number of elements removed |
| `LTRIM` | O(N), where N is the number of elements removed |

Performance recommendations:

* Prefer `LPUSH` and `RPUSH` for insertion.
* Prefer `LPOP` and `RPOP` for removal.
* Avoid repeatedly accessing middle elements with `LINDEX`.
* Limit `LRANGE` results instead of retrieving extremely large lists.
* Use `LTRIM` to maintain bounded activity lists.
* Use blocking commands to avoid unnecessary polling.
* Consider Redis Streams when message acknowledgment and consumer-group processing are required.

# 🗁 Redis Lists vs Redis Streams

Lists and Streams can both support task-processing and messaging workflows, but their capabilities differ.

| Feature | Redis Lists | Redis Streams |
| --- | --- | --- |
| Ordering | Yes | Yes |
| Append elements | Yes | Yes |
| Remove elements | Yes | Yes |
| Blocking consumption | Yes | Yes |
| Consumer groups | No built-in consumer groups | Yes |
| Message acknowledgment | No built-in acknowledgment | Yes, through `XACK` |
| Pending message tracking | No | Yes |
| Message IDs | No automatic message IDs | Yes |
| Historical message access | Limited to current list contents | Built-in stream history |
| Typical use | Simple queues and stacks | Messaging and event processing |

Choose Lists for simple sequential data structures.

Choose Streams when consumer groups, pending messages, acknowledgment, and message history are important.

# 🗁 Practical Exercise

Open `redis-cli` and complete the following exercises.

**Create a task list**

```redis
RPUSH tasks "task-1" "task-2" "task-3" "task-4"
```

**Display all tasks**

```redis
LRANGE tasks 0 -1
```

**Check the number of tasks**

```redis
LLEN tasks
```

**Add an urgent task**

```redis
LPUSH tasks "urgent-task"
```

**Retrieve the first task**

```redis
LPOP tasks
```

**Retrieve the last task**

```redis
RPOP tasks
```

**Retrieve the first three remaining tasks**

```redis
LRANGE tasks 0 2
```

**Replace an element**

```redis
LSET tasks 0 "updated-task"
```

**Insert an element before another**

```redis
LINSERT tasks BEFORE "task-3" "task-2.5"
```

**Remove a specific task**

```redis
LREM tasks 1 "task-2"
```

**Keep only the first three elements**

```redis
LTRIM tasks 0 2
```

**Move a task between lists**

```redis
RPUSH pending "job-1" "job-2"

LMOVE pending processing RIGHT LEFT
```

Inspect both lists:

```redis
LRANGE pending 0 -1

LRANGE processing 0 -1
```

**Test blocking consumption**

Open two terminal sessions.

In the first terminal:

```redis
BLPOP queue 30
```

In the second terminal:

```redis
RPUSH queue "new-job"
```

Observe how the waiting consumer receives the new job.

# 🗁 Mini Project: Redis Task Queue

Build a simple task queue using Redis Lists and Node.js.

**Requirements**

* Add tasks to a queue.
* Consume tasks in FIFO order.
* Wait for tasks when the queue is empty.
* Store completed tasks separately.
* Display pending and completed tasks.

**Install the Redis client**

```bash
npm install redis
```

**Create `task-queue.js`**

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();

const PENDING_QUEUE = "tasks:pending";
const COMPLETED_QUEUE = "tasks:completed";

async function addTask(task) {
  await redis.rPush(
    PENDING_QUEUE,
    JSON.stringify(task)
  );

  console.log("Task added:", task.id);
}

async function processTasks() {
  console.log("Worker started. Waiting for tasks...");

  while (true) {
    const result = await redis.blPop(
      PENDING_QUEUE,
      0
    );

    if (!result) {
      continue;
    }

    const task = JSON.parse(result.element);

    console.log("Processing:", task.id);

    try {
      // Simulate task processing.
      console.log("Completed:", task.name);

      await redis.rPush(
        COMPLETED_QUEUE,
        JSON.stringify({
          ...task,
          status: "completed",
        })
      );
    } catch (error) {
      console.error("Task failed:", error);
    }
  }
}

async function showQueues() {
  const pending = await redis.lRange(
    PENDING_QUEUE,
    0,
    -1
  );

  const completed = await redis.lRange(
    COMPLETED_QUEUE,
    0,
    -1
  );

  console.log("Pending:", pending);
  console.log("Completed:", completed);
}

async function main() {
  await addTask({
    id: 1,
    name: "Send welcome email",
  });

  await addTask({
    id: 2,
    name: "Generate invoice",
  });

  await showQueues();

  await processTasks();
}

await main();
```

Run the application:

```bash
node task-queue.js
```

The worker waits for tasks and processes them in FIFO order.

This example demonstrates basic queue mechanics, not a production-grade reliable job system. Because `BLPOP` removes a task before processing, a worker crash can result in lost work. The completed-task operation is also separate from the removal operation.

For stronger processing guarantees, consider an atomic move into a processing list, recovery of abandoned processing tasks, or Redis Streams with consumer groups and acknowledgments.

# 🗁 Knowledge Check

* What is a Redis List?
* How does a Redis List preserve element order?
* What is the difference between `LPUSH` and `RPUSH`?
* What is the difference between `LPUSH` and `LPUSHX`?
* What do `LPOP` and `RPOP` return?
* What does `LRANGE` do?
* Why is the stop index inclusive in `LRANGE`?
* What does `LLEN` return?
* How does `LINDEX` access list elements?
* What does `LSET` do?
* How does `LINSERT` find its pivot?
* What is the difference between positive, negative, and zero counts in `LREM`?
* What does `LTRIM` do?
* How does `LMOVE` differ from `RPOPLPUSH`?
* What is the purpose of `BLPOP`?
* What is the difference between blocking and non-blocking list commands?
* How can Redis Lists implement a FIFO queue?
* How can Redis Lists implement a LIFO stack?
* Why can a task disappear when a worker crashes after `BLPOP`?
* When should Redis Streams be preferred over Lists?

# 🗁 Key Takeaways

* Redis Lists are ordered collections of strings.
* Lists support insertion and removal from both ends.
* `LPUSH` and `RPUSH` insert elements.
* `LPOP` and `RPOP` remove elements.
* `LRANGE`, `LLEN`, and `LINDEX` retrieve list information.
* `LSET`, `LINSERT`, `LREM`, and `LTRIM` modify list contents.
* `LMOVE` atomically transfers elements between lists.
* Blocking commands allow consumers to wait for new elements.
* Lists can implement FIFO queues and LIFO stacks.
* Simple list-based queues do not provide built-in message acknowledgment.
* Redis Streams are better suited to workflows requiring consumer groups and reliable message-processing features.

# 🗁 Further Reading

* [Redis Lists](https://redis.io/docs/latest/develop/data-types/lists/)
* [LPUSH Command](https://redis.io/docs/latest/commands/lpush/)
* [RPUSH Command](https://redis.io/docs/latest/commands/rpush/)
* [LPOP Command](https://redis.io/docs/latest/commands/lpop/)
* [RPOP Command](https://redis.io/docs/latest/commands/rpop/)
* [LRANGE Command](https://redis.io/docs/latest/commands/lrange/)
* [LREM Command](https://redis.io/docs/latest/commands/lrem/)
* [LTRIM Command](https://redis.io/docs/latest/commands/ltrim/)
* [LMOVE Command](https://redis.io/docs/latest/commands/lmove/)
* [BLPOP Command](https://redis.io/docs/latest/commands/blpop/)
* [BLMOVE Command](https://redis.io/docs/latest/commands/blmove/)
* [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
