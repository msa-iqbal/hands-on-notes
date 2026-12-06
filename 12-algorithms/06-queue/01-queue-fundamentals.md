# Queue Fundamentals

A queue is a linear data structure that processes elements in the order they are inserted.

It follows the **First-In, First-Out (FIFO)** principle: the first element added to the queue is the first element removed.

Queues are useful whenever tasks, messages, requests, or other items must be processed in arrival order.

### 🖆 How a Queue Works

A queue has two important positions:

* **Front:** Identifies the next element to be removed.
* **Rear:** Identifies where the next element will be inserted.

Consider inserting three elements:

```text
Enqueue(10)
Enqueue(20)
Enqueue(30)
```

The queue becomes:

```text
Front                 Rear
  ↓                     ↓
+------+------+------+
|  10  |  20  |  30  |
+------+------+------+
```

When `dequeue()` is called, `10` is removed.

```text
Front           Rear
  ↓               ↓
+------+------+------+
|  20  |  30  |      |
+------+------+------+
```

The remaining elements preserve their insertion order.

### 🖆 Queue Operation Sequence

```mermaid
flowchart TD
    A["Empty Queue"] --> B["Enqueue 10"]
    B --> C["Enqueue 20"]
    C --> D["Enqueue 30"]
    D --> E["Dequeue"]
    E --> F["10 Removed"]
    F --> G["Front = 20"]
```

# 🗁 Core Queue Operations

A standard queue provides several fundamental operations.

### 🖆 Enqueue

Enqueue inserts an element at the rear of the queue.

```typescript
const queue: number[] = [];

queue.push(10);
queue.push(20);
queue.push(30);

console.log(queue);
// [10, 20, 30]
```

In a properly designed queue implementation, enqueue takes O(1) time.

### 🖆 Dequeue

Dequeue removes and returns the front element.

```typescript
const queue: number[] = [10, 20, 30];

const removed = queue.shift();

console.log(removed);
// 10

console.log(queue);
// [20, 30]
```

JavaScript's `shift()` is generally O(n) because the remaining array elements may need to be reindexed. An optimized queue should avoid repeatedly removing index zero.

### 🖆 Peek

Peek returns the front element without removing it.

```typescript
const queue: number[] = [10, 20, 30];

console.log(queue[0]);
// 10

console.log(queue);
// [10, 20, 30]
```

Time complexity: O(1).

### 🖆 Rear

Rear returns the last element without removing it.

```typescript
const queue: number[] = [10, 20, 30];

console.log(queue[queue.length - 1]);
// 30
```

Time complexity: O(1).

### 🖆 isEmpty

Checks whether the queue contains any elements.

```typescript
function isEmpty<T>(queue: T[]): boolean {
  return queue.length === 0;
}

console.log(isEmpty([]));
// true
```

Time complexity: O(1).

### 🖆 Size

Returns the number of elements currently stored.

```typescript
function queueSize<T>(queue: T[]): number {
  return queue.length;
}

console.log(queueSize([10, 20, 30]));
// 3
```

Time complexity: O(1).

# 🗁 Queue States

A queue changes its state as elements are inserted and removed.

### 🖆 Empty Queue

An empty queue contains no elements.

```text
Front = null
Rear  = null

+------------------+
|   Empty Queue    |
+------------------+
```

### 🖆 Single-Element Queue

When one element is inserted, both front and rear refer to that element.

```text
Front
  ↓
+------+
|  10  |
+------+
  ↑
Rear
```

### 🖆 Multiple-Element Queue

When multiple elements exist, front and rear refer to different positions.

```text
Front                 Rear
  ↓                     ↓
+------+------+------+
|  10  |  20  |  30  |
+------+------+------+
```

### 🖆 Queue After Dequeue

Removing the front element advances the front position.

```text
Before:

Front                 Rear
  ↓                     ↓
+------+------+------+
|  10  |  20  |  30  |
+------+------+------+

After:

       Front          Rear
         ↓              ↓
+------+------+------+
|      |  20  |  30  |
+------+------+------+
```

The physical representation depends on the implementation. In a linked-list queue, the front pointer moves to the next node. In a circular buffer, the front index advances.

# 🗁 FIFO vs LIFO

Queues and stacks are both linear data structures, but they process elements in different orders.

| Characteristic | Queue | Stack |
|---|---|---|
| Processing principle | FIFO | LIFO |
| Insertion | Rear | Top |
| Removal | Front | Top |
| Primary operations | Enqueue, Dequeue | Push, Pop |
| Typical use | Scheduling | Undo, recursion |
| Processing order | Oldest first | Newest first |

### 🖆 Queue Example

```text
Insert: A, B, C
Remove: A, B, C
```

### 🖆 Stack Example

```text
Insert: A, B, C
Remove: C, B, A
```

# 🗁 Queue Implementation Approaches

A queue can be implemented using several underlying data structures.

### 🖆 Array-Based Queue

An array stores elements in contiguous indexed positions.

Advantages:

* Simple implementation.
* Efficient indexed access.
* Good memory locality.
* Can use a circular buffer to reuse storage.

Disadvantages:

* A naive implementation using `shift()` has O(n) dequeue complexity.
* A fixed-size array requires capacity management.
* Resizing may require copying elements.

### 🖆 Linked-List Queue

A linked list stores elements in individual nodes connected through references.

Advantages:

* Dynamic size.
* O(1) enqueue and dequeue when both front and rear references are maintained.
* No need to shift existing elements.

Disadvantages:

* Additional memory for node references.
* Less cache-friendly than contiguous arrays.
* More implementation complexity.

### 🖆 Circular Queue

A circular queue treats an array as a circular buffer.

When the rear reaches the final index, it can wrap around to the beginning if space is available.

This avoids shifting elements and reuses previously occupied positions.

Circular queues are commonly used in:

* Streaming systems.
* Network buffers.
* Producer-consumer systems.
* Fixed-size task buffers.

# 🗁 Queue Complexity

The expected complexity depends on the implementation.

| Operation | Efficient Array Queue | Linked-List Queue |
|---|---:|---:|
| Enqueue | O(1) amortized | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Rear | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

An efficient array queue generally uses a circular buffer with a moving front index.

A dynamic circular array may occasionally resize, making enqueue O(n) for that particular operation but O(1) amortized over a sequence of operations.

# 🗁 Queue Applications

### 🖆 CPU Scheduling

Operating systems use scheduling queues to manage processes and threads waiting for CPU time.

A simple FIFO scheduler processes tasks in arrival order.

### 🖆 Breadth-First Search

Breadth-First Search uses a queue to visit graph vertices level by level.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
    C --> F["F"]
```

A BFS traversal starting at `A` visits:

```text
A → B → C → D → E → F
```

### 🖆 Request Processing

A backend application may enqueue incoming jobs for workers.

```mermaid
flowchart LR
    A["Client Requests"] --> B["Queue"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    C --> F["Processed Results"]
    D --> F
    E --> F
```

This architecture helps decouple request production from task execution.

### 🖆 Print Scheduling

Print jobs are often processed in the order they arrive.

```text
Print Queue:

Document A
Document B
Document C

Processing:

A → B → C
```

### 🖆 Message Queues

Message queues temporarily store messages until consumers process them.

They are used in distributed systems for asynchronous communication, workload distribution, and service decoupling.

# 🗁 Common Queue Mistakes

### 🖆 Using Array.shift() for Large Queues

Repeatedly calling `shift()` can lead to O(n) removal operations.

For large workloads, use a linked list, circular buffer, or moving-head-index implementation.

### 🖆 Losing the Rear Reference

In a linked-list queue, forgetting to update the rear reference after removing the final node can leave the queue in an inconsistent state.

When the queue becomes empty, both front and rear must become `null`.

### 🖆 Incorrect Empty-Queue Handling

Dequeue and peek operations must define what happens when the queue is empty.

Possible API designs include:

* Return `undefined`.
* Return a success/failure result object.
* Throw an exception.

Choose a consistent policy.

### 🖆 Confusing Queue and Stack Behavior

A queue removes the oldest element first. A stack removes the newest element first.

Using the wrong processing order can produce incorrect algorithm results.

### 🖆 Ignoring Queue Capacity

Fixed-size queues must define how to handle insertion when full.

Possible policies include rejecting new elements, overwriting old elements, or blocking producers.

# 🗁 Practice Exercises

### 🖆 Beginner

* Explain FIFO with a practical example.
* Implement enqueue and dequeue operations.
* Implement peek and isEmpty.
* Reverse a queue using a stack.
* Find the first element without removing it.

### 🖆 Intermediate

* Implement a queue using two stacks.
* Implement a queue using a linked list.
* Generate binary numbers from 1 to N using a queue.
* Reverse the first K elements of a queue.
* Interleave the first and second halves of a queue.

### 🖆 Advanced

* Implement a circular queue.
* Implement a deque.
* Solve Sliding Window Maximum using a monotonic deque.
* Implement a priority queue.
* Solve shortest-path problems using BFS.

# 🗁 Summary

A queue is a FIFO data structure in which elements are inserted at the rear and removed from the front.

Important concepts include:

* FIFO processing.
* Enqueue and dequeue operations.
* Front and rear references.
* Array-based and linked-list implementations.
* Circular buffer design.
* Queue complexity and memory management.
* Queue applications in scheduling, BFS, and asynchronous processing.

A clear understanding of these fundamentals prepares you to implement efficient queues and use them in more advanced algorithms.
