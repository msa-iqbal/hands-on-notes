# Queue

A queue is a linear data structure that follows the **First-In, First-Out (FIFO)** principle.

The first element inserted into a queue is the first element removed.

Queues are commonly used when tasks or requests must be processed in the order they arrive.

Real-world examples include:

* Customers waiting in a service line.
* Print jobs waiting for a printer.
* Requests waiting for a server.
* Messages waiting to be processed.
* Processes waiting for CPU scheduling.
* Tasks waiting in background job systems.

### 🖆 Learning Objectives

By completing this section, you will understand:

* Queue fundamentals and FIFO behavior.
* Queue operations and their complexity.
* Array-based and linked-list implementations.
* Circular queues and their memory efficiency.
* Deques and their bidirectional operations.
* Priority queues and priority-based processing.
* Monotonic queues for optimized range queries.
* Practical queue algorithms and problem-solving patterns.

# 🗁 Queue Fundamentals

A queue maintains elements in insertion order.

Two ends are involved:

* **Front:** The position from which elements are removed.
* **Rear:** The position where new elements are inserted.

### 🖆 FIFO Principle

FIFO means the first element added is the first element removed.

Consider this sequence:

```text
Enqueue: A
Enqueue: B
Enqueue: C
```

The queue becomes:

```text
Front                     Rear
  ↓                         ↓
+-----+-----+-----+
|  A  |  B  |  C  |
+-----+-----+-----+
```

After one dequeue operation:

```text
Front               Rear
  ↓                   ↓
+-----+-----+
|  B  |  C  |
+-----+-----+
```

Element `A` is removed first because it entered the queue first.

### 🖆 Queue Visualization

```mermaid
flowchart LR
    A["Enqueue"] --> B["Rear"]
    B --> C["A"]
    C --> D["B"]
    D --> E["C"]
    E --> F["Front"]
    F --> G["Dequeue"]
```

### 🖆 Basic Queue Operations

| Operation | Description |
|---|---|
| Enqueue | Insert an element at the rear |
| Dequeue | Remove an element from the front |
| Peek / Front | Read the front element without removing it |
| Rear | Read the last element |
| isEmpty | Check whether the queue is empty |
| Size | Return the number of elements |
| Clear | Remove all elements |

### 🖆 Queue Operation Complexity

For an efficient queue implementation:

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |

These complexities depend on the implementation. For example, removing the first element with JavaScript's `Array.shift()` generally requires O(n) time.

# 🗁 Queue Applications

Queues are fundamental in many software systems.

### 🖆 Operating Systems

Operating systems use queues for:

* Process scheduling.
* CPU task management.
* I/O request scheduling.
* Device management.

### 🖆 Web Servers

A server can place incoming jobs into a queue when processing capacity is limited.

For example:

```text
Incoming Requests
       |
       v
+------------------+
| Request Queue    |
+------------------+
       |
       v
+------------------+
| Worker Processes |
+------------------+
```

This helps separate request submission from request execution.

### 🖆 Message Processing

Message brokers use queues to distribute work between producers and consumers.

Examples include:

* Background email delivery.
* Payment processing.
* Event processing.
* Notification systems.
* Asynchronous job execution.

### 🖆 Graph Algorithms

Breadth-First Search (BFS) uses a queue to explore graph vertices level by level.

This makes queues particularly important in graph traversal and shortest-path problems for unweighted graphs.

# 🗁 Queue Section Roadmap

The following documents cover queue concepts in the exact learning sequence:

| Document | Topic |
|---|---|
| `01-queue-fundamentals.md` | Queue concepts and FIFO behavior |
| `02-queue-implementation.md` | Array and linked-list implementations |
| `03-circular-queue.md` | Circular buffer implementation |
| `04-deque.md` | Double-ended queue |
| `05-priority-queue.md` | Priority-based processing |
| `06-monotonic-queue.md` | Efficient range and window problems |
| `07-queue-problems.md` | Practical queue algorithms |

# 🗁 Prerequisites

Before studying queues, it is helpful to understand:

* Arrays and dynamic arrays.
* Linked lists.
* Basic stack operations.
* TypeScript classes and interfaces.
* Time and space complexity.
* Basic algorithm analysis.

# 🗁 Summary

A queue is a linear data structure that follows the FIFO principle.

Its primary operations are enqueue, dequeue, and peek.

Queues are essential in scheduling, asynchronous processing, message handling, graph traversal, and many other areas of software engineering.

Understanding queue fundamentals provides the foundation for studying circular queues, deques, priority queues, and monotonic queues.
