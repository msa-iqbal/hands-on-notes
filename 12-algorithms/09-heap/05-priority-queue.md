# Priority Queue

A **Priority Queue** is an abstract data type in which each element is associated with a priority, and elements are processed according to their priority rather than simply following their insertion order.

Unlike a standard FIFO Queue, a Priority Queue does not necessarily process the earliest inserted element first.

Instead, the element with the highest priority is selected for removal.

A binary Heap is one of the most common data structures used to implement a Priority Queue because it supports efficient insertion and priority-based extraction.

# 🗁 What Is a Priority Queue?

A Priority Queue stores elements together with their priorities.

Each element has:

* A value or payload.
* A priority that determines its processing order.

For example, consider a task management system:

| Task | Priority |
|---|---:|
| Generate Report | 3 |
| Fix Production Bug | 1 |
| Update Documentation | 5 |
| Restart Server | 2 |

Assuming a smaller number represents a higher priority, the processing order is:

1. Fix Production Bug
2. Restart Server
3. Generate Report
4. Update Documentation

The elements are processed according to priority, not insertion order.

# 🗁 Priority Queue vs Normal Queue

A normal Queue follows the First-In, First-Out (FIFO) principle.

A Priority Queue selects elements according to their priority.

| Feature | Normal Queue | Priority Queue |
|---|---|---|
| Processing order | Insertion order | Priority order |
| Main principle | FIFO | Priority-based |
| Insertion | Usually O(1) | O(log n) with a binary Heap |
| Front or highest-priority access | O(1) | O(1) with a binary Heap |
| Removal | O(1) | O(log n) with a binary Heap |
| Typical use | Request buffering | Task scheduling |

# 🗁 Types of Priority Queues

Priority Queues are commonly classified by how priority is interpreted.

**Min-Priority Queue**

The element with the smallest priority value is processed first.

Example:

```text
Priority 1 → Highest priority
Priority 2
Priority 3
Priority 4 → Lowest priority
```

This behavior can be implemented using a Min-Heap.

**Max-Priority Queue**

The element with the largest priority value is processed first.

Example:

```text
Priority 100 → Highest priority
Priority 75
Priority 50
Priority 25 → Lowest priority
```

This behavior can be implemented using a Max-Heap.

The terms Min-Priority and Max-Priority describe the ordering convention. The application determines which convention is appropriate.

# 🗁 Priority Queue Architecture

A Heap-based Priority Queue uses a binary Heap internally.

The root always contains the next element to process.

For a Min-Priority Queue:

```mermaid
flowchart TD
    A["Priority Queue API"] --> B["Binary Min-Heap"]
    B --> C["Root: Priority 1"]
    B --> D["Other Elements"]
    C --> E["Next Element to Process"]
```

For a Max-Priority Queue, the root contains the element with the largest priority.

The Priority Queue provides an application-friendly interface while the Heap handles the internal ordering.

# 🗁 Priority Queue Operations

A typical Priority Queue supports these operations:

| Operation | Description | Heap Complexity |
|---|---|---|
| Insert / Enqueue | Add an element with a priority | O(log n) |
| Peek | View the highest-priority element | O(1) |
| Extract / Dequeue | Remove and return the highest-priority element | O(log n) |
| Size | Return the number of elements | O(1) |
| Is Empty | Check whether the queue is empty | O(1) |
| Build | Construct from an existing collection | O(n) |

Some implementations also support:

* Updating an element's priority.
* Removing an arbitrary element.
* Checking whether a particular element exists.
* Clearing all elements.

These additional operations require suitable implementation strategies.

# 🗁 Priority Queue Using a Binary Heap

A binary Heap is a natural implementation choice because it maintains the highest-priority element at the root.

For a Min-Priority Queue, use a Min-Heap.

For a Max-Priority Queue, use a Max-Heap.

The insertion process:

1. Add the new element at the end.
2. Compare its priority with its parent.
3. Move it upward when it has higher priority.
4. Continue until the Heap Property is restored.

The extraction process:

1. Save the root element.
2. Remove the final element.
3. Move the final element to the root.
4. Restore the Heap Property using Sift Down.
5. Return the saved element.

# 🗁 Priority Queue Element Type

A Priority Queue can store arbitrary values together with their priorities.

Define a generic queue element:

```typescript
interface PriorityItem<T> {
  value: T;
  priority: number;
}
```

For example:

```typescript
const task: PriorityItem<string> = {
  value: "Fix Production Bug",
  priority: 1
};
```

The `value` contains the application data, while `priority` determines processing order.

# 🗁 Min-Priority Queue Implementation

The following implementation uses the generic `BinaryHeap<T>` developed in the previous document.

Smaller numeric priorities are processed first.

```typescript
interface PriorityItem<T> {
  value: T;
  priority: number;
}

class PriorityQueue<T> {
  private readonly heap: BinaryHeap<PriorityItem<T>>;

  constructor() {
    this.heap = new BinaryHeap<PriorityItem<T>>(
      (a, b) => a.priority - b.priority
    );
  }

  get size(): number {
    return this.heap.size;
  }

  isEmpty(): boolean {
    return this.heap.isEmpty();
  }

  enqueue(value: T, priority: number): void {
    if (!Number.isFinite(priority)) {
      throw new Error("Priority must be a finite number.");
    }

    this.heap.insert({
      value,
      priority
    });
  }

  peek(): PriorityItem<T> | undefined {
    const item = this.heap.peek();

    return item ? { ...item } : undefined;
  }

  dequeue(): PriorityItem<T> | undefined {
    const item = this.heap.extract();

    return item ? { ...item } : undefined;
  }
}
```

The comparator uses numeric priority:

```typescript
(a, b) => a.priority - b.priority
```

A smaller priority value receives higher processing priority.

# 🗁 Using the Priority Queue

Consider a task scheduling application.

```typescript
interface Task {
  id: number;
  name: string;
}

const queue = new PriorityQueue<Task>();

queue.enqueue(
  { id: 1, name: "Generate Report" },
  3
);

queue.enqueue(
  { id: 2, name: "Fix Production Bug" },
  1
);

queue.enqueue(
  { id: 3, name: "Update Documentation" },
  5
);

queue.enqueue(
  { id: 4, name: "Restart Server" },
  2
);

console.log(queue.peek());
```

The result is:

```typescript
{
  value: {
    id: 2,
    name: "Fix Production Bug"
  },
  priority: 1
}
```

Extracting all elements:

```typescript
while (!queue.isEmpty()) {
  const item = queue.dequeue();

  console.log(item);
}
```

Processing order:

```text
Fix Production Bug       Priority 1
Restart Server           Priority 2
Generate Report          Priority 3
Update Documentation     Priority 5
```

# 🗁 Max-Priority Queue Implementation

Some applications assign larger numbers to more important tasks.

For example:

```text
100 → Critical
75  → High
50  → Medium
25  → Low
```

In this case, a Max-Heap is appropriate.

A Max-Priority Queue can reuse the same generic `BinaryHeap<T>` implementation with a reversed comparator.

```typescript
interface PriorityItem<T> {
  value: T;
  priority: number;
}

class MaxPriorityQueue<T> {
  private readonly heap: BinaryHeap<PriorityItem<T>>;

  constructor() {
    this.heap = new BinaryHeap<PriorityItem<T>>(
      (a, b) => b.priority - a.priority
    );
  }

  get size(): number {
    return this.heap.size;
  }

  isEmpty(): boolean {
    return this.heap.isEmpty();
  }

  enqueue(value: T, priority: number): void {
    if (!Number.isFinite(priority)) {
      throw new Error("Priority must be a finite number.");
    }

    this.heap.insert({
      value,
      priority
    });
  }

  peek(): PriorityItem<T> | undefined {
    const item = this.heap.peek();

    return item ? { ...item } : undefined;
  }

  dequeue(): PriorityItem<T> | undefined {
    const item = this.heap.extract();

    return item ? { ...item } : undefined;
  }
}
```

The comparator reverses the ordering:

```typescript
(a, b) => b.priority - a.priority
```

A larger numeric priority is therefore processed first.

# 🗁 Stable Priority Queue

A conventional Heap does not guarantee FIFO ordering for elements with equal priorities.

For example, consider:

```text
Task A → Priority 5
Task B → Priority 5
Task C → Priority 5
```

A basic Heap may return these tasks in an order different from their insertion order.

A **Stable Priority Queue** preserves insertion order when priorities are equal.

This can be achieved by assigning every inserted element a monotonically increasing sequence number.

```typescript
interface StablePriorityItem<T> {
  value: T;
  priority: number;
  sequence: number;
}

class StablePriorityQueue<T> {
  private readonly heap: BinaryHeap<StablePriorityItem<T>>;
  private nextSequence = 0;

  constructor() {
    this.heap = new BinaryHeap<StablePriorityItem<T>>(
      (a, b) => {
        if (a.priority !== b.priority) {
          return a.priority - b.priority;
        }

        return a.sequence - b.sequence;
      }
    );
  }

  get size(): number {
    return this.heap.size;
  }

  enqueue(value: T, priority: number): void {
    if (!Number.isFinite(priority)) {
      throw new Error("Priority must be a finite number.");
    }

    this.heap.insert({
      value,
      priority,
      sequence: this.nextSequence++
    });
  }

  dequeue(): StablePriorityItem<T> | undefined {
    return this.heap.extract();
  }

  peek(): StablePriorityItem<T> | undefined {
    return this.heap.peek();
  }
}
```

When priorities are equal, the lower sequence number is selected first.

Example:

```typescript
const stableQueue = new StablePriorityQueue<string>();

stableQueue.enqueue("Task A", 5);
stableQueue.enqueue("Task B", 5);
stableQueue.enqueue("Task C", 5);

console.log(stableQueue.dequeue()?.value); // Task A
console.log(stableQueue.dequeue()?.value); // Task B
console.log(stableQueue.dequeue()?.value); // Task C
```

This makes the queue stable for equal priorities.

# 🗁 Updating Priority

Priority updates are common in scheduling systems.

For example, a task may become more important after a deadline approaches.

A simple approach is:

1. Locate the element.
2. Update its priority.
3. Restore the Heap Property.

A basic implementation can remove the old element and insert the updated one.

However, searching by value takes O(n), so the complete operation is O(n).

For efficient updates, an indexed Priority Queue can maintain a mapping between element identifiers and Heap indices.

This allows the queue to locate an element more efficiently.

An indexed Heap must update its index mapping whenever two Heap elements are swapped.

# 🗁 Priority Queue vs Heap

A Heap and a Priority Queue are related but are not the same concept.

**Priority Queue**

An abstract data type that defines behavior:

* Insert an element.
* Access the highest-priority element.
* Remove the highest-priority element.

**Heap**

A concrete data structure that can implement that behavior efficiently.

Other possible Priority Queue implementations include:

* Unsorted arrays.
* Sorted arrays.
* Linked lists.
* Balanced search trees.
* Binary Heaps.
* Fibonacci Heaps.

The implementation determines the performance characteristics.

# 🗁 Priority Queue Implementation Comparison

| Implementation | Insert | Peek Highest Priority | Extract Highest Priority |
|---|---:|---:|---:|
| Unsorted Array | O(1) | O(n) | O(n) |
| Sorted Array | O(n) | O(1) | O(1) |
| Unsorted Linked List | O(1) | O(n) | O(n) |
| Sorted Linked List | O(n) | O(1) | O(1) |
| Binary Heap | O(log n) | O(1) | O(log n) |
| Balanced BST | O(log n) | O(log n) | O(log n) |

These complexities assume conventional implementations and, for balanced trees, logarithmic height.

A binary Heap offers a practical balance between insertion and extraction performance.

# 🗁 Priority Queue Applications

**Task Scheduling**

Operating systems and application schedulers can use priorities to determine which task should execute next.

**Network Packet Scheduling**

Routers can prioritize network packets according to traffic classes or service policies.

**Event-Driven Simulation**

A Priority Queue can store events ordered by their scheduled execution time.

**Dijkstra's Algorithm**

A Min-Priority Queue efficiently selects the vertex with the smallest tentative distance.

**Prim's Algorithm**

A Priority Queue helps select the next minimum-weight edge candidate.

**Job Processing Systems**

Background workers can process urgent jobs before lower-priority jobs.

**Resource Management**

Applications can prioritize requests based on urgency, cost, or importance.

# 🗁 Event Scheduling Example

Consider a simulation in which events must execute according to their scheduled time.

A Min-Priority Queue can store events using their execution timestamps.

```typescript
interface ScheduledEvent {
  name: string;
  executeAt: number;
}

const events = new PriorityQueue<ScheduledEvent>();

events.enqueue(
  {
    name: "Send Notification",
    executeAt: 3000
  },
  3000
);

events.enqueue(
  {
    name: "Process Payment",
    executeAt: 1000
  },
  1000
);

events.enqueue(
  {
    name: "Generate Report",
    executeAt: 5000
  },
  5000
);

while (!events.isEmpty()) {
  const event = events.dequeue();

  console.log(event?.value.name);
}
```

Expected processing order:

```text
Process Payment
Send Notification
Generate Report
```

The priority represents the event's scheduled execution time.

# 🗁 Priority Queue Complexity Analysis

For a binary Heap-based Priority Queue:

| Operation | Time Complexity |
|---|---|
| Enqueue | O(log n) |
| Peek | O(1) |
| Dequeue | O(log n) |
| Size | O(1) |
| Is Empty | O(1) |
| Build from Collection | O(n) |
| Search by Value | O(n) |
| Remove Arbitrary Element | O(n) |

Space Complexity:

\[
O(n)
\]

The queue stores all inserted elements in its internal Heap.

# 🗁 Common Priority Queue Mistakes

* Assuming a Priority Queue follows FIFO ordering.
* Confusing priority values with insertion order.
* Reversing Min-Heap and Max-Heap comparator logic.
* Assuming equal-priority elements are automatically processed in insertion order.
* Forgetting to validate priority values.
* Mutating an element's priority without restoring the Heap Property.
* Using a Heap when arbitrary searching is the primary operation.
* Assuming a standard Priority Queue supports efficient arbitrary priority updates.
* Failing to define what happens when priorities are equal.

# 🗁 Best Practices

* Define a clear priority convention.
* Use a Min-Heap for smaller-value-first processing.
* Use a Max-Heap for larger-value-first processing.
* Encapsulate the Heap behind a Priority Queue interface.
* Validate priority values.
* Use sequence numbers when stable ordering is required.
* Use indexed Heaps when frequent priority updates are necessary.
* Keep comparator logic deterministic.
* Test empty queues and duplicate priorities.
* Document whether equal-priority elements preserve insertion order.

# 🗁 Summary

A Priority Queue is an abstract data type that processes elements according to priority rather than insertion order.

A binary Heap is a common and efficient implementation.

Key characteristics:

* Min-Priority Queues process smaller priority values first.
* Max-Priority Queues process larger priority values first.
* Enqueue takes O(log n).
* Peek takes O(1).
* Dequeue takes O(log n).
* Stable ordering can be implemented using sequence numbers.
* Efficient priority updates can use indexed Heaps.
* Priority Queues are widely used in scheduling, networking, simulations, and graph algorithms.

The next document explores **Heap Sort**, including its algorithm, implementation, correctness, and complexity analysis.
