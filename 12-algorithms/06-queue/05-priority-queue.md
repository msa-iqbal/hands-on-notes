# Priority Queue

A **Priority Queue** is an abstract data type in which each element is associated with a priority, and elements are removed according to their priority rather than their insertion order.

Unlike a standard queue, which follows First-In, First-Out (FIFO), a priority queue selects the element with the highest or lowest priority.

For example, a hospital emergency department may treat patients according to medical urgency rather than arrival order.

Priority queues are commonly used in:

* CPU and process scheduling.
* Dijkstra's shortest-path algorithm.
* Prim's minimum spanning tree algorithm.
* Event-driven simulation.
* Network packet scheduling.
* Task management systems.
* Operating system resource allocation.
* Huffman coding.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Priority queue fundamentals.
* Min-priority and max-priority queues.
* Priority ordering and tie-breaking.
* Array-based and heap-based implementations.
* Priority queue operations.
* TypeScript implementation.
* Time and space complexity.
* Practical applications.

# 🗁 Priority Queue Fundamentals

A priority queue stores elements with associated priorities.

The element with the most important priority is selected first.

Consider these tasks:

| Task | Priority |
|---|---:|
| Send email | 3 |
| Fix production outage | 1 |
| Generate report | 4 |
| Process payment | 2 |

If a smaller number represents a higher priority, the processing order is:

1. Fix production outage.
2. Process payment.
3. Send email.
4. Generate report.

### 🖆 Priority Queue Structure

```text
Task                         Priority

Fix production outage           1
Process payment                 2
Send email                      3
Generate report                 4
```

The priority queue selects the element with priority `1` first.

The exact ordering convention depends on the implementation.

### 🖆 Priority Queue vs Standard Queue

| Feature | Standard Queue | Priority Queue |
|---|---|---|
| Ordering | FIFO | Priority-based |
| Removal | Oldest element | Highest-priority element |
| Insertion | Usually O(1) | Depends on implementation |
| Selection | Front | Minimum or maximum priority |
| Common Use | Request processing | Scheduling and optimization |

# 🗁 Types of Priority Queue

Priority queues commonly use two ordering strategies.

### 🖆 Min-Priority Queue

A min-priority queue removes the element with the smallest priority value first.

Example:

```text
Inserted:

( A, 4 )
( B, 2 )
( C, 5 )
( D, 1 )

Removal order:

D → B → A → C
```

The smallest priority value has the highest precedence.

Typical applications include:

* Dijkstra's algorithm.
* Prim's algorithm.
* Selecting the minimum cost.
* Event scheduling by earliest timestamp.

### 🖆 Max-Priority Queue

A max-priority queue removes the element with the largest priority value first.

Example:

```text
Inserted:

( A, 4 )
( B, 2 )
( C, 5 )
( D, 1 )

Removal order:

C → A → B → D
```

The largest priority value has the highest precedence.

Typical applications include:

* Highest-score selection.
* Task scheduling.
* Selecting the maximum value.
* Resource allocation.

### 🖆 Comparison

| Feature | Min-Priority Queue | Max-Priority Queue |
|---|---|---|
| First Element | Smallest priority | Largest priority |
| Comparison | Lower value first | Higher value first |
| Typical Use | Minimum-cost selection | Maximum-value selection |
| Heap Structure | Min-heap | Max-heap |

# 🗁 Priority Queue Operations

A priority queue exposes several fundamental operations.

### 🖆 Insert

Adds an element with an associated priority.

```text
Insert(A, 4)
Insert(B, 2)
Insert(C, 1)
```

The queue maintains its priority ordering.

### 🖆 Peek

Returns the highest-priority element without removing it.

For a min-priority queue:

```text
Queue: [(C, 1), (B, 2), (A, 4)]

Peek → C
```

### 🖆 Extract

Removes and returns the highest-priority element.

```text
Queue: [(C, 1), (B, 2), (A, 4)]

Extract → C

Remaining:
[(B, 2), (A, 4)]
```

### 🖆 Is Empty

Checks whether the priority queue contains any elements.

### 🖆 Size

Returns the number of elements currently stored.

### 🖆 Change Priority

Updates the priority of an existing element.

For a heap implementation, changing a priority generally requires restoring the heap property.

The exact complexity depends on how the element is located.

# 🗁 Priority Queue Implementation Strategies

Priority queues can be implemented using different data structures.

### 🖆 Unsorted Array

Elements are inserted without maintaining priority order.

Insertion is fast, but finding the highest-priority element requires scanning the array.

| Operation | Complexity |
|---|---|
| Insert | O(1) |
| Peek | O(n) |
| Extract | O(n) |

### 🖆 Sorted Array

Elements are maintained in priority order.

Insertion may require shifting existing elements, but accessing the highest-priority element is efficient.

| Operation | Complexity |
|---|---|
| Insert | O(n) |
| Peek | O(1) |
| Extract | O(1) |

These complexities assume the highest-priority element is stored at the end or beginning in a way that makes removal constant-time.

### 🖆 Binary Heap

A binary heap is a complete binary tree that satisfies the heap property.

It provides efficient insertion and extraction.

| Operation | Complexity |
|---|---|
| Insert | O(log n) |
| Peek | O(1) |
| Extract | O(log n) |
| Build Heap | O(n) |

A binary heap is one of the most common implementations of a priority queue.

# 🗁 Binary Heap Fundamentals

A binary heap is a complete binary tree in which every parent node satisfies a specific ordering relationship with its children.

There are two primary types.

### 🖆 Min-Heap

Every parent node has a value less than or equal to its children.

```text
             1
           /   \
          3     5
         / \   /
        7   8  9
```

The smallest element is always at the root.

### 🖆 Max-Heap

Every parent node has a value greater than or equal to its children.

```text
             9
           /   \
          7     8
         / \   /
        1   3  5
```

The largest element is always at the root.

### 🖆 Complete Binary Tree

A complete binary tree has the following properties:

* Every level is completely filled except possibly the last.
* The last level is filled from left to right.
* There are no gaps before existing nodes on the last level.

This structure allows a heap to be stored efficiently in an array.

### 🖆 Array Representation

Consider this min-heap:

```text
             1
           /   \
          3     5
         / \   /
        7   8  9
```

Its array representation is:

```text
Index:  0  1  2  3  4  5
Value:  1  3  5  7  8  9
```

For an element at index `i`:

Left child:

\[
left(i) = 2i + 1
\]

Right child:

\[
right(i) = 2i + 2
\]

Parent:

\[
parent(i) = \left\lfloor \frac{i - 1}{2} \right\rfloor
\]

These formulas use zero-based indexing.

# 🗁 Min-Priority Queue Implementation

A min-priority queue can be implemented using a binary min-heap.

The smallest priority value remains at the root.

### 🖆 Heap Insertion

Insertion follows these steps:

1. Add the new element at the end of the array.
2. Compare it with its parent.
3. If its priority is smaller, swap them.
4. Repeat until the heap property is restored.

This process is called **sift up** or **heapify up**.

Example:

Insert `2` into:

```text
             3
           /   \
          5     7
```

Append the new value:

```text
             3
           /   \
          5     7
         /
        2
```

Move `2` upward:

```text
             3
           /   \
          2     7
         /
        5
```

Move it upward again:

```text
             2
           /   \
          3     7
         /
        5
```

### 🖆 Heap Extraction

Extracting the minimum follows these steps:

1. Save the root element.
2. Move the last element to the root.
3. Remove the final array element.
4. Compare the new root with its children.
5. Swap it with the smaller child when necessary.
6. Continue until the heap property is restored.

This process is called **sift down** or **heapify down**.

### 🖆 Complete TypeScript Implementation

The following implementation uses a comparator to determine priority order.

A negative comparator result means the first element has higher precedence.

```typescript
type Comparator<T> = (a: T, b: T) => number;

class PriorityQueue<T> {
  private readonly heap: T[] = [];

  constructor(
    private readonly compare: Comparator<T>
  ) {}

  enqueue(value: T): void {
    this.heap.push(value);
    this.siftUp(this.heap.length - 1);
  }

  peek(): T | undefined {
    return this.heap[0];
  }

  dequeue(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    const result = this.heap[0];
    const last = this.heap.pop()!;

    if (!this.isEmpty()) {
      this.heap[0] = last;
      this.siftDown(0);
    }

    return result;
  }

  isEmpty(): boolean {
    return this.heap.length === 0;
  }

  size(): number {
    return this.heap.length;
  }

  clear(): void {
    this.heap.length = 0;
  }

  private siftUp(index: number): void {
    while (index > 0) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (
        this.compare(
          this.heap[index],
          this.heap[parentIndex]
        ) >= 0
      ) {
        break;
      }

      this.swap(index, parentIndex);
      index = parentIndex;
    }
  }

  private siftDown(index: number): void {
    const length = this.heap.length;

    while (true) {
      const leftIndex = index * 2 + 1;
      const rightIndex = index * 2 + 2;

      let highestPriorityIndex = index;

      if (
        leftIndex < length &&
        this.compare(
          this.heap[leftIndex],
          this.heap[highestPriorityIndex]
        ) < 0
      ) {
        highestPriorityIndex = leftIndex;
      }

      if (
        rightIndex < length &&
        this.compare(
          this.heap[rightIndex],
          this.heap[highestPriorityIndex]
        ) < 0
      ) {
        highestPriorityIndex = rightIndex;
      }

      if (highestPriorityIndex === index) {
        break;
      }

      this.swap(index, highestPriorityIndex);
      index = highestPriorityIndex;
    }
  }

  private swap(a: number, b: number): void {
    [this.heap[a], this.heap[b]] = [
      this.heap[b],
      this.heap[a]
    ];
  }
}
```

### 🖆 Creating a Min-Priority Queue

For numbers, use ascending comparison:

```typescript
const minQueue = new PriorityQueue<number>(
  (a, b) => a - b
);

minQueue.enqueue(30);
minQueue.enqueue(10);
minQueue.enqueue(20);
minQueue.enqueue(5);

console.log(minQueue.peek());
// 5

console.log(minQueue.dequeue());
// 5

console.log(minQueue.dequeue());
// 10

console.log(minQueue.dequeue());
// 20

console.log(minQueue.dequeue());
// 30
```

### 🖆 Creating a Max-Priority Queue

For numbers, reverse the comparison:

```typescript
const maxQueue = new PriorityQueue<number>(
  (a, b) => b - a
);

maxQueue.enqueue(30);
maxQueue.enqueue(10);
maxQueue.enqueue(20);
maxQueue.enqueue(5);

console.log(maxQueue.dequeue());
// 30

console.log(maxQueue.dequeue());
// 20

console.log(maxQueue.dequeue());
// 10

console.log(maxQueue.dequeue());
// 5
```

# 🗁 Priority Queue with Custom Objects

A priority queue can store complex objects rather than primitive values.

Consider a task scheduling system.

Each task contains:

* An identifier.
* A task name.
* A priority value.

### 🖆 Task Definition

```typescript
type Task = {
  id: number;
  name: string;
  priority: number;
};
```

### 🖆 Task Priority Queue

```typescript
const tasks = new PriorityQueue<Task>(
  (a, b) => a.priority - b.priority
);

tasks.enqueue({
  id: 1,
  name: "Generate report",
  priority: 4
});

tasks.enqueue({
  id: 2,
  name: "Fix production issue",
  priority: 1
});

tasks.enqueue({
  id: 3,
  name: "Process payment",
  priority: 2
});

let task: Task | undefined;

while ((task = tasks.dequeue()) !== undefined) {
  console.log(task.name);
}
```

Output:

```text
Fix production issue
Process payment
Generate report
```

### 🖆 Stable Priority Ordering

A normal binary heap does not guarantee FIFO ordering among elements with equal priorities.

If equal-priority elements must preserve insertion order, add a sequence number.

```typescript
type StableItem<T> = {
  value: T;
  priority: number;
  sequence: number;
};

class StablePriorityQueue<T> {
  private readonly queue =
    new PriorityQueue<StableItem<T>>(
      (a, b) =>
        a.priority - b.priority ||
        a.sequence - b.sequence
    );

  private sequence = 0;

  enqueue(value: T, priority: number): void {
    this.queue.enqueue({
      value,
      priority,
      sequence: this.sequence++
    });
  }

  dequeue(): T | undefined {
    return this.queue.dequeue()?.value;
  }

  peek(): T | undefined {
    return this.queue.peek()?.value;
  }

  isEmpty(): boolean {
    return this.queue.isEmpty();
  }

  size(): number {
    return this.queue.size();
  }
}
```

The sequence number provides deterministic FIFO ordering for equal priorities.

# 🗁 Priority Queue Complexity Analysis

Let \(n\) represent the number of elements.

### 🖆 Binary Heap Complexity

| Operation | Time Complexity |
|---|---|
| Enqueue | O(log n) |
| Peek | O(1) |
| Dequeue | O(log n) |
| Is Empty | O(1) |
| Size | O(1) |
| Clear | O(1) |

Space complexity:

\[
O(n)
\]

### 🖆 Why Insertion Is O(log n)

A binary heap is a complete binary tree.

Its height is logarithmic:

\[
h = O(\log n)
\]

During insertion, an element may move from a leaf to the root.

Therefore, the maximum number of comparisons and swaps is proportional to the heap height.

\[
T(n) = O(\log n)
\]

### 🖆 Why Extraction Is O(log n)

After removing the root, the final element moves to the root.

It may need to move down through the tree to restore the heap property.

The maximum number of levels traversed is:

\[
O(\log n)
\]

### 🖆 Why Peek Is O(1)

The highest-priority element is always stored at index `0`.

No traversal is necessary.

Therefore:

\[
T(n) = O(1)
\]

# 🗁 Priority Queue Applications

### 🖆 Dijkstra's Shortest Path Algorithm

Dijkstra's algorithm uses a min-priority queue to select the unvisited vertex with the smallest known tentative distance.

The priority is the current distance from the source vertex.

This allows the algorithm to process promising vertices first.

With an appropriate binary heap implementation, its commonly stated complexity is:

\[
O((V + E)\log V)
\]

For a connected graph, this is often simplified to:

\[
O(E\log V)
\]

where:

* \(V\) is the number of vertices.
* \(E\) is the number of edges.

### 🖆 Prim's Minimum Spanning Tree Algorithm

Prim's algorithm uses a min-priority queue to select the next minimum-weight edge connecting the growing spanning tree to another vertex.

A binary heap implementation commonly achieves:

\[
O(E\log V)
\]

### 🖆 CPU Scheduling

An operating system can use a priority queue to select processes according to scheduling priority.

However, real operating-system schedulers may use more specialized structures and policies, including time slices, fairness, and priority adjustments.

### 🖆 Event-Driven Simulation

A simulation engine can store future events according to their scheduled execution time.

The event with the earliest timestamp is processed first.

A min-priority queue is suitable for this requirement.

### 🖆 Network Packet Scheduling

Routers and network systems can prioritize packets according to service classes, deadlines, or other scheduling policies.

Priority queues can help select which packet should be transmitted next.

# 🗁 Common Priority Queue Mistakes

### 🖆 Confusing Priority with Insertion Order

A priority queue does not automatically follow FIFO.

Equal-priority ordering must be implemented explicitly if stability is required.

### 🖆 Reversing the Comparator

For a min-priority queue, a smaller value must produce a negative comparison result.

For a max-priority queue, the comparison direction must be reversed.

### 🖆 Modifying Priorities Without Reordering

Changing an element's priority while it remains inside a heap can violate the heap property.

The heap must be repaired after a priority change.

### 🖆 Assuming the Entire Heap Is Sorted

A heap guarantees only the parent-child ordering property.

It does not guarantee that its array representation is fully sorted.

### 🖆 Using a Heap for Every Priority Queue Problem

A heap is an effective general-purpose implementation, but another structure may be more suitable when priorities are restricted to a small range or when different operations dominate.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Min-Priority Queue.
* Implement a Max-Priority Queue.
* Insert Elements into a Binary Heap.
* Extract the Minimum Element.
* Extract the Maximum Element.
* Find the Kth Largest Element.
* Find the Kth Smallest Element.

### 🖆 Intermediate

* Merge K Sorted Arrays.
* Merge K Sorted Linked Lists.
* Find the Top K Frequent Elements.
* Find the K Closest Points to the Origin.
* Reorganize a String.
* Schedule Tasks with Priorities.
* Find the Kth Largest Element in a Stream.

### 🖆 Advanced

* Implement a Stable Priority Queue.
* Implement Priority Updates in a Heap.
* Find the Minimum Cost to Connect All Ropes.
* Solve Dijkstra's Shortest Path Problem.
* Implement Prim's Minimum Spanning Tree.
* Find the Smallest Range Covering K Sorted Lists.
* Design a Task Scheduler with Dynamic Priorities.

# 🗁 Summary

A priority queue is an abstract data type that selects elements according to priority rather than insertion order.

Important takeaways:

* Min-priority queues select the smallest priority value.
* Max-priority queues select the largest priority value.
* Binary heaps are common priority queue implementations.
* Enqueue and dequeue take O(log n) time with a binary heap.
* Peek takes O(1) time.
* A comparator determines priority ordering.
* Sequence numbers can preserve FIFO ordering among equal-priority elements.
* Priority queues are fundamental to graph algorithms, scheduling, and optimization problems.

Understanding priority queues provides the foundation for heap-based algorithms and efficient scheduling strategies.
