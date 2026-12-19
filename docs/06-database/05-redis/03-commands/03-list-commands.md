# Redis List Commands

Redis Lists are ordered collections of Strings. They allow applications to insert, retrieve, remove, and manipulate elements from either end of a list.

Redis Lists are particularly useful for:

* Task queues.
* Background job processing.
* Activity feeds.
* Message buffering.
* Recent activity tracking.
* Task scheduling workflows.
* Event processing.

A Redis List supports insertion and removal from both the left and right ends, making it suitable for queue and stack implementations.

# 🗁 Understanding Redis Lists

A Redis List is an ordered collection of String elements.

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"
```

Conceptually, the List looks like this:

```text
LEFT                                      RIGHT
  |                                         |
  v                                         v
+--------+--------+--------+
| task:1 | task:2 | task:3 |
+--------+--------+--------+
```

Redis Lists preserve insertion order.

Unlike Sets, Lists allow duplicate values.

For example:

```redis
RPUSH colors "red" "green" "red"
```

The List contains three elements, including the duplicate `"red"`.

Redis Lists are implemented using an optimized internal data structure called a quicklist, which combines linked-list and compact-list techniques.

# 🗁 LPUSH

`LPUSH` inserts one or more elements at the beginning (left side) of a List.

Syntax:

```redis
LPUSH key element [element ...]
```

Example:

```redis
LPUSH tasks "task:1"
```

Insert multiple elements:

```redis
LPUSH tasks "task:2" "task:3"
```

Important: When multiple elements are supplied, Redis inserts them one by one from left to right, so the last supplied element becomes the new first element.

Resulting List:

```text
LEFT                              RIGHT
  |                                 |
  v                                 v
+--------+--------+--------+
| task:3 | task:2 | task:1 |
+--------+--------+--------+
```

`LPUSH` creates the List automatically if the key does not exist.

# 🗁 RPUSH

`RPUSH` inserts one or more elements at the end (right side) of a List.

Syntax:

```redis
RPUSH key element [element ...]
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"
```

Result:

```text
LEFT                              RIGHT
  |                                 |
  v                                 v
+--------+--------+--------+
| task:1 | task:2 | task:3 |
+--------+--------+--------+
```

`RPUSH` is commonly used to implement FIFO queues.

# 🗁 LPUSH vs RPUSH

| Command | Insertion position | Common use |
| --- | --- | --- |
| `LPUSH` | Beginning | Stack operations and reverse insertion |
| `RPUSH` | End | Queue production and chronological insertion |

Example:

```redis
LPUSH tasks "A"
RPUSH tasks "B"
LPUSH tasks "C"
```

Result:

```text
LEFT                         RIGHT
  |                            |
  v                            v
+---+---+---+
| C | A | B |
+---+---+---+
```

Both commands return the new List length.

# 🗁 LPOP

`LPOP` removes and returns the first element from a List.

Syntax:

```redis
LPOP key [count]
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"

LPOP tasks
```

Result:

```text
"task:1"
```

Remaining List:

```text
task:2
task:3
```

Remove multiple elements:

```redis
LPOP tasks 2
```

This removes and returns up to two elements from the left.

If the List does not exist or is empty, Redis returns a null result or an empty result for a count-based request.

# 🗁 RPOP

`RPOP` removes and returns the last element from a List.

Syntax:

```redis
RPOP key [count]
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"

RPOP tasks
```

Result:

```text
"task:3"
```

Remove multiple elements:

```redis
RPOP tasks 2
```

This removes up to two elements from the right.

# 🗁 LPOP vs RPOP

| Command | Removes from | Typical application |
| --- | --- | --- |
| `LPOP` | Beginning | FIFO queue consumer |
| `RPOP` | End | Stack or right-side consumer |

A queue can be implemented by inserting at one end and removing from the opposite end.

For example:

```redis
RPUSH queue "job:1" "job:2" "job:3"

LPOP queue
```

The oldest element is removed first.

# 🗁 LLEN

`LLEN` returns the number of elements in a List.

Syntax:

```redis
LLEN key
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"

LLEN tasks
```

Result:

```text
3
```

If the key does not exist, Redis returns `0`.

This command is useful for monitoring queue size and checking the number of pending tasks.

# 🗁 LRANGE

`LRANGE` retrieves a range of elements from a List.

Syntax:

```redis
LRANGE key start stop
```

Indexes are zero-based.

Example:

```redis
RPUSH colors "red" "green" "blue" "yellow"

LRANGE colors 0 -1
```

Result:

```text
1) "red"
2) "green"
3) "blue"
4) "yellow"
```

Retrieve the first two elements:

```redis
LRANGE colors 0 1
```

Retrieve the last two elements:

```redis
LRANGE colors -2 -1
```

Retrieve a single element:

```redis
LRANGE colors 1 1
```

Important:

* `0` represents the first element.
* `-1` represents the last element.
* `-2` represents the second-to-last element.
* The ending index is inclusive.
* Out-of-range indexes are handled without producing an error.

# 🗁 LINDEX

`LINDEX` retrieves an element at a specific List index.

Syntax:

```redis
LINDEX key index
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"

LINDEX tasks 0
```

Result:

```text
"task:1"
```

Retrieve the last element:

```redis
LINDEX tasks -1
```

Result:

```text
"task:3"
```

If the index is outside the List's range, Redis returns null.

Accessing elements near the ends is generally more efficient than accessing elements deep in a large List.

# 🗁 LSET

`LSET` replaces the value at a specified index.

Syntax:

```redis
LSET key index element
```

Example:

```redis
RPUSH tasks "task:1" "task:2" "task:3"

LSET tasks 1 "task:updated"
```

Retrieve the List:

```redis
LRANGE tasks 0 -1
```

Result:

```text
1) "task:1"
2) "task:updated"
3) "task:3"
```

Negative indexes can also be used:

```redis
LSET tasks -1 "task:final"
```

If the key does not exist or the index is out of range, Redis returns an error.

# 🗁 LINSERT

`LINSERT` inserts an element before or after a specified pivot element.

Syntax:

```redis
LINSERT key BEFORE | AFTER pivot element
```

Example:

```redis
RPUSH tasks "task:1" "task:3"

LINSERT tasks BEFORE "task:3" "task:2"
```

Result:

```text
task:1
task:2
task:3
```

Insert after a pivot:

```redis
LINSERT tasks AFTER "task:3" "task:4"
```

Important return values:

* Positive integer: New List length.
* `0`: The key does not exist.
* `-1`: The pivot element was not found.

If the pivot occurs multiple times, Redis inserts relative to the first matching occurrence.

# 🗁 LREM

`LREM` removes matching elements from a List.

Syntax:

```redis
LREM key count element
```

The `count` argument controls the removal direction and number of matching elements.

| Count | Behavior |
| --- | --- |
| Positive | Remove up to count matches from left to right |
| Negative | Remove up to absolute count matches from right to left |
| `0` | Remove all matching elements |

Example:

```redis
RPUSH colors "red" "blue" "red" "green" "red"
```

Remove the first matching element:

```redis
LREM colors 1 "red"
```

Remove the last two matching elements:

```redis
LREM colors -2 "red"
```

Remove every matching element:

```redis
LREM colors 0 "red"
```

The command returns the number of elements removed.

# 🗁 LTRIM

`LTRIM` keeps only a specified range of elements and removes everything outside that range.

Syntax:

```redis
LTRIM key start stop
```

Example:

```redis
RPUSH recent:activities "login" "view" "search" "purchase" "logout"

LTRIM recent:activities 0 2
```

Remaining List:

```text
login
view
search
```

This is useful for maintaining a bounded activity history.

For example, keep only the 10 most recent activities:

```redis
LPUSH recent:activities "new-activity"

LTRIM recent:activities 0 9
```

This pattern inserts the newest item at the left and retains the first ten elements.

# 🗁 LMOVE

`LMOVE` atomically removes an element from one end of a source List and inserts it at one end of a destination List.

Syntax:

```redis
LMOVE source destination LEFT | RIGHT LEFT | RIGHT
```

The first direction specifies where to remove an element from the source.

The second direction specifies where to insert it in the destination.

Example:

```redis
RPUSH pending "job:1" "job:2" "job:3"

LMOVE pending processing LEFT RIGHT
```

The command:

* Removes `job:1` from the left of `pending`.
* Inserts `job:1` at the right of `processing`.
* Returns the moved element.

Inspect both Lists:

```redis
LRANGE pending 0 -1

LRANGE processing 0 -1
```

This is useful for moving work between queue states.

The move itself is atomic, but this pattern alone does not provide automatic recovery if a worker crashes after receiving the job.

# 🗁 RPOPLPUSH

`RPOPLPUSH` removes the last element from one List and pushes it to the beginning of another List.

Syntax:

```redis
RPOPLPUSH source destination
```

Example:

```redis
RPUSH pending "job:1" "job:2"

RPOPLPUSH pending processing
```

The last element is moved to the left side of the destination.

This command is deprecated in favor of `LMOVE`.

Equivalent modern command:

```redis
LMOVE pending processing RIGHT LEFT
```

# 🗁 BLPOP

`BLPOP` removes and returns the first element from the first non-empty List among the supplied keys.

If every List is empty, the client blocks until an element becomes available or the timeout is reached.

Syntax:

```redis
BLPOP key [key ...] timeout
```

Example:

```redis
BLPOP task:queue 10
```

Behavior:

* If an element is available, Redis removes and returns it.
* If the List is empty, the client waits.
* If the timeout expires, Redis returns null.

A timeout of `0` means wait indefinitely.

Example with multiple queues:

```redis
BLPOP high:priority:queue normal:queue 10
```

Redis checks the supplied keys in their given order and pops from the first non-empty key.

When multiple clients are blocked on the same key, Redis serves them in the order they began blocking.

# 🗁 BRPOP

`BRPOP` is the blocking counterpart of `RPOP`.

Syntax:

```redis
BRPOP key [key ...] timeout
```

Example:

```redis
BRPOP task:queue 10
```

It removes and returns the rightmost element.

Like `BLPOP`, a timeout of `0` means wait indefinitely.

# 🗁 BLPOP vs BRPOP

| Command | Removal side | Blocking behavior |
| --- | --- | --- |
| `BLPOP` | Left | Waits for an available element |
| `BRPOP` | Right | Waits for an available element |

Blocking operations are useful when workers should wait for tasks instead of repeatedly polling Redis.

# 🗁 BLMOVE

`BLMOVE` is the blocking counterpart of `LMOVE`.

It waits until an element is available in the source List and then atomically moves it to the destination.

Syntax:

```redis
BLMOVE source destination LEFT | RIGHT LEFT | RIGHT timeout
```

Example:

```redis
BLMOVE pending processing LEFT RIGHT 10
```

This command waits up to ten seconds for an element to become available.

It is useful for queue workers that need to move tasks into a processing List.

# 🗁 LPOS

`LPOS` finds the position of an element in a List.

Syntax:

```redis
LPOS key element [RANK rank] [COUNT count] [MAXLEN len]
```

Example:

```redis
RPUSH colors "red" "green" "blue" "green"

LPOS colors "green"
```

Result:

```text
1
```

Retrieve all matching positions:

```redis
LPOS colors "green" COUNT 0
```

Result:

```text
1) 1
2) 3
```

Find the second occurrence:

```redis
LPOS colors "green" RANK 2
```

This command is useful when an application needs to locate an element without retrieving the entire List.

# 🗁 LMPOP

`LMPOP` removes and returns one or more elements from the first non-empty List among several keys.

Syntax:

```redis
LMPOP numkeys key [key ...] LEFT | RIGHT [COUNT count]
```

Example:

```redis
RPUSH queue:high "job:1" "job:2"

RPUSH queue:normal "job:3"

LMPOP 2 queue:high queue:normal LEFT COUNT 2
```

Redis checks the supplied Lists in order and removes up to two elements from the left of the first non-empty List.

The response identifies the selected key and the removed elements.

# 🗁 BLMPOP

`BLMPOP` is the blocking version of `LMPOP`.

Syntax:

```redis
BLMPOP timeout numkeys key [key ...] LEFT | RIGHT [COUNT count]
```

Example:

```redis
BLMPOP 10 2 queue:high queue:normal LEFT COUNT 2
```

If all supplied Lists are empty, the command waits for an element to become available or until the timeout expires.

This is useful for batch-oriented queue consumers.

# 🗁 Redis List Command Summary

| Command | Purpose |
| --- | --- |
| `LPUSH` | Insert elements at the beginning |
| `RPUSH` | Insert elements at the end |
| `LPOP` | Remove elements from the beginning |
| `RPOP` | Remove elements from the end |
| `LLEN` | Get List length |
| `LRANGE` | Retrieve a range of elements |
| `LINDEX` | Retrieve an element by index |
| `LSET` | Update an element by index |
| `LINSERT` | Insert before or after a pivot |
| `LREM` | Remove matching elements |
| `LTRIM` | Keep only a specified range |
| `LMOVE` | Atomically move an element between Lists |
| `RPOPLPUSH` | Legacy List move command |
| `BLPOP` | Blocking removal from the left |
| `BRPOP` | Blocking removal from the right |
| `BLMOVE` | Blocking atomic move between Lists |
| `LPOS` | Find an element's position |
| `LMPOP` | Remove elements from the first non-empty List |
| `BLMPOP` | Blocking multi-element removal |

# 🗁 FIFO Queue Implementation

A FIFO (First In, First Out) queue processes elements in the order they arrive.

Redis Lists can implement a FIFO queue by inserting at the right and removing from the left.

Producer:

```redis
RPUSH queue:orders "order:1001"

RPUSH queue:orders "order:1002"

RPUSH queue:orders "order:1003"
```

Consumer:

```redis
LPOP queue:orders
```

Processing order:

```text
order:1001
order:1002
order:1003
```

For a worker that should wait for incoming jobs:

```redis
BLPOP queue:orders 0
```

This avoids continuous polling.

# 🗁 LIFO Stack Implementation

A LIFO (Last In, First Out) stack processes the most recently inserted element first.

Redis Lists can implement a stack by inserting and removing elements from the same end.

Push elements:

```redis
LPUSH stack:tasks "task:1"

LPUSH stack:tasks "task:2"

LPUSH stack:tasks "task:3"
```

Pop an element:

```redis
LPOP stack:tasks
```

Processing order:

```text
task:3
task:2
task:1
```

This is useful for stack-like workflows, temporary processing buffers, and undo-history structures.

# 🗁 Practical Example: Background Job Queue

A simple background job system can use two Lists:

```text
jobs:pending
jobs:processing
```

Add jobs:

```redis
RPUSH jobs:pending "email:1001"

RPUSH jobs:pending "email:1002"

RPUSH jobs:pending "email:1003"
```

Move a job into processing:

```redis
LMOVE jobs:pending jobs:processing LEFT RIGHT
```

Inspect pending jobs:

```redis
LRANGE jobs:pending 0 -1
```

Inspect processing jobs:

```redis
LRANGE jobs:processing 0 -1
```

After successful processing, remove the job from the processing List:

```redis
LREM jobs:processing 1 "email:1001"
```

**Important:** This simple pattern is not a complete reliable job queue. If a worker crashes after moving a job into `jobs:processing`, the job can remain there indefinitely. Production systems need recovery, visibility timeouts, retry handling, and acknowledgment coordination. Redis Streams consumer groups are often a better fit when persistent message processing and pending-entry tracking are required.

# 🗁 Practical Example: Recent Activity Tracking

Maintain a user's most recent activities.

Insert a new activity:

```redis
LPUSH user:1001:activities "logged-in"

LPUSH user:1001:activities "viewed-product"

LPUSH user:1001:activities "added-to-cart"
```

Keep only the ten most recent activities:

```redis
LTRIM user:1001:activities 0 9
```

Retrieve recent activities:

```redis
LRANGE user:1001:activities 0 -1
```

Set an expiration:

```redis
EXPIRE user:1001:activities 86400
```

This keeps activity history bounded and automatically expires the entire List after one day.

# 🗁 Practical Example: Node.js Integration

Install the Redis client:

```bash
npm install redis
```

Connect to Redis:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

Insert elements:

```javascript
await redis.rPush("tasks", [
  "task:1",
  "task:2",
  "task:3",
]);
```

Retrieve all elements:

```javascript
const tasks = await redis.lRange("tasks", 0, -1);

console.log(tasks);
```

Insert at the beginning:

```javascript
await redis.lPush("tasks", "task:0");
```

Remove from the beginning:

```javascript
const task = await redis.lPop("tasks");

console.log(task);
```

Get the List length:

```javascript
const length = await redis.lLen("tasks");

console.log(length);
```

Move an element between Lists:

```javascript
const movedTask = await redis.lMove(
  "jobs:pending",
  "jobs:processing",
  "LEFT",
  "RIGHT"
);

console.log(movedTask);
```

Consume a task using a blocking operation:

```javascript
const result = await redis.blPop("queue:orders", 0);

if (result) {
  console.log("Processing:", result.element);
}
```

The blocking operation should generally run on a dedicated Redis connection so it does not prevent unrelated application commands from using that connection.

Close the connection:

```javascript
await redis.close();
```

# 🗁 Performance and Best Practices

* Use `LPUSH` and `RPUSH` for efficient insertion at either end.
* Use `LPOP` and `RPOP` for efficient removal at either end.
* Use `LLEN` to inspect List size.
* Use `LRANGE` with a limited range instead of retrieving unnecessarily large Lists.
* Use `LTRIM` to maintain bounded histories.
* Use blocking commands when workers should wait for new elements.
* Use `LMOVE` when an element must be transferred atomically between Lists.
* Avoid repeatedly using `LINDEX` on deep positions in very large Lists.
* Remember that List indexes are zero-based and the ending index of `LRANGE` is inclusive.
* Consider Redis Streams for reliable event processing and consumer-group workflows.
* Define retry, acknowledgment, and recovery policies before using Lists as production job queues.

# 🗁 Common Mistakes

**Confusing LPUSH and RPUSH**

`LPUSH` inserts at the beginning, while `RPUSH` inserts at the end.

**Assuming duplicate values are removed**

Redis Lists allow duplicates. Use Sets when uniqueness is required.

**Using the wrong queue direction**

For FIFO behavior, insert at one end and remove from the opposite end.

**Assuming LPOP always returns a value**

If the List is empty or missing, `LPOP` returns null.

**Forgetting LRANGE's inclusive ending index**

`LRANGE tasks 0 2` retrieves up to three elements, not two.

**Using LTRIM with the wrong indexes**

`LTRIM` permanently removes elements outside the specified range. Verify the indexes before running it.

**Assuming LMOVE guarantees reliable job processing**

`LMOVE` atomically transfers an element, but it does not provide acknowledgment tracking or automatic recovery.

**Blocking the main application connection**

Blocking commands such as `BLPOP` can occupy a connection while waiting. Use a dedicated connection for blocking consumers.

# 🗁 Hands-on Exercises

**Basic List operations**

* Create a List named `tasks`.
* Insert elements using `LPUSH`.
* Insert elements using `RPUSH`.
* Retrieve all elements using `LRANGE`.
* Retrieve an individual element using `LINDEX`.
* Check the List length using `LLEN`.
* Replace an element using `LSET`.

**Removal operations**

* Remove an element using `LPOP`.
* Remove an element using `RPOP`.
* Remove duplicate values using `LREM`.
* Keep only the first three elements using `LTRIM`.
* Find an element's position using `LPOS`.

**Queue implementation**

* Create a FIFO queue named `orders`.
* Insert five orders.
* Consume orders using `LPOP`.
* Repeat using `BLPOP`.
* Test blocking behavior with two Redis clients.

**Stack implementation**

* Create a stack named `history`.
* Push five elements using `LPUSH`.
* Pop elements using `LPOP`.
* Verify LIFO ordering.

**Background job workflow**

* Create `jobs:pending` and `jobs:processing`.
* Add several jobs to the pending List.
* Move jobs using `LMOVE`.
* Remove completed jobs using `LREM`.
* Simulate a worker interruption.
* Design a recovery process for jobs left in the processing List.

# 🗁 Knowledge Check

* What is a Redis List?
* Does a Redis List allow duplicate elements?
* What is the difference between `LPUSH` and `RPUSH`?
* What is the difference between `LPOP` and `RPOP`?
* How can a Redis List implement a FIFO queue?
* How can a Redis List implement a LIFO stack?
* What does `LLEN` return?
* How does `LRANGE` handle negative indexes?
* What is the difference between `LSET` and `LINSERT`?
* How does the `count` argument of `LREM` affect removal?
* What is the purpose of `LTRIM`?
* How does `LMOVE` differ from `RPOPLPUSH`?
* What makes `BLPOP` a blocking command?
* Why might a background job system need more than a simple List?
* When should you consider Redis Streams instead of Lists?

# 🗁 Key Takeaways

* Redis Lists are ordered collections of String elements.
* Lists allow duplicate elements.
* `LPUSH` and `RPUSH` insert elements at opposite ends.
* `LPOP` and `RPOP` remove elements from opposite ends.
* `LRANGE` retrieves a range of elements.
* `LLEN` returns the number of elements.
* `LSET`, `LINSERT`, and `LREM` modify List contents.
* `LTRIM` keeps a specified range and removes the rest.
* `LMOVE` transfers elements atomically between Lists.
* Blocking commands support worker-based processing.
* Redis Lists can implement FIFO queues, LIFO stacks, and bounded activity histories.
* Redis Streams are often more suitable when reliable message processing and acknowledgment tracking are required.

# 🗁 Further Reading

* [Redis Lists](https://redis.io/docs/latest/develop/data-types/lists/)
* [Redis LPUSH](https://redis.io/docs/latest/commands/lpush/)
* [Redis RPUSH](https://redis.io/docs/latest/commands/rpush/)
* [Redis LPOP](https://redis.io/docs/latest/commands/lpop/)
* [Redis RPOP](https://redis.io/docs/latest/commands/rpop/)
* [Redis LRANGE](https://redis.io/docs/latest/commands/lrange/)
* [Redis LTRIM](https://redis.io/docs/latest/commands/ltrim/)
* [Redis LMOVE](https://redis.io/docs/latest/commands/lmove/)
* [Redis BLPOP](https://redis.io/docs/latest/commands/blpop/)
* [Redis BLMOVE](https://redis.io/docs/latest/commands/blmove/)
* [Redis LPOS](https://redis.io/docs/latest/commands/lpos/)
* [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
