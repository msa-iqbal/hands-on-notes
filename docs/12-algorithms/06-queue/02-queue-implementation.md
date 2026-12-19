# Queue Implementation

A queue can be implemented using different data structures, including arrays, linked lists, and stacks.

The implementation must preserve the First-In, First-Out (FIFO) principle while providing efficient insertion and removal operations.

A well-designed queue should support:

* Enqueue: Insert an element at the rear.
* Dequeue: Remove the front element.
* Peek: Inspect the front element.
* Size: Return the number of stored elements.
* isEmpty: Check whether the queue is empty.
* Clear: Remove all elements.

This document explores practical queue implementations using TypeScript.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How to implement queues using arrays.
* How to optimize array-based dequeue operations.
* How to implement queues using linked lists.
* How to implement queues using two stacks.
* How to handle empty queues.
* How to compare different implementations.
* How to test queue behavior and edge cases.

# 🗁 Queue Interface

A queue interface defines the operations that different implementations must provide.

### 🖆 TypeScript Interface

```typescript
interface Queue<T> {
  enqueue(value: T): void;

  dequeue(): QueueResult<T>;

  peek(): QueueResult<T>;

  isEmpty(): boolean;

  size(): number;

  clear(): void;
}

type QueueResult<T> =
  | {
      success: true;
      value: T;
    }
  | {
      success: false;
    };
```

The `QueueResult` type explicitly distinguishes an empty queue from a queue containing a value such as `undefined`.

This is useful when implementing generic data structures because `undefined` can itself be a valid element.

# 🗁 Array-Based Queue

The simplest queue implementation uses an array.

Elements are inserted at the end and removed from the beginning.

### 🖆 Basic Implementation

```typescript
class BasicArrayQueue<T> {
  private items: T[] = [];

  enqueue(value: T): void {
    this.items.push(value);
  }

  dequeue(): QueueResult<T> {
    if (this.items.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items.shift()!
    };
  }

  peek(): QueueResult<T> {
    if (this.items.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items[0]
    };
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }

  size(): number {
    return this.items.length;
  }

  clear(): void {
    this.items = [];
  }
}
```

### 🖆 Usage

```typescript
const queue = new BasicArrayQueue<number>();

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);

console.log(queue.peek());
// { success: true, value: 10 }

console.log(queue.dequeue());
// { success: true, value: 10 }

console.log(queue.size());
// 2
```

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) amortized |
| Dequeue | O(n) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |
| Clear | O(1) |

The main disadvantage is `shift()`.

Removing the first array element generally requires the remaining elements to be reindexed, making dequeue O(n).

For workloads involving many queue operations, this implementation is inefficient.

# 🗁 Optimized Array Queue

An optimized array queue avoids removing elements from index zero.

Instead, it maintains a moving head index that identifies the next element to remove.

### 🖆 Head Index Concept

Consider this queue:

```text
Array:

Index:   0    1    2    3
       +----+----+----+----+
Value: | 10 | 20 | 30 | 40 |
       +----+----+----+----+
         ↑
        Head
```

After removing two elements:

```text
Array:

Index:   0    1    2    3
       +----+----+----+----+
Value: |    |    | 30 | 40 |
       +----+----+----+----+
                   ↑
                  Head
```

The queue does not move the remaining elements.

The logical queue now contains `[30, 40]`.

### 🖆 TypeScript Implementation

```typescript
class ArrayQueue<T> implements Queue<T> {
  private items: T[] = [];
  private head = 0;

  enqueue(value: T): void {
    this.items.push(value);
  }

  dequeue(): QueueResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    const value = this.items[this.head];

    this.items[this.head] = undefined as T;
    this.head++;

    this.compactIfNeeded();

    return {
      success: true,
      value
    };
  }

  peek(): QueueResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items[this.head]
    };
  }

  isEmpty(): boolean {
    return this.head >= this.items.length;
  }

  size(): number {
    return this.items.length - this.head;
  }

  clear(): void {
    this.items = [];
    this.head = 0;
  }

  private compactIfNeeded(): void {
    if (
      this.head >= 1024 &&
      this.head * 2 >= this.items.length
    ) {
      this.items = this.items.slice(this.head);
      this.head = 0;
    }
  }
}
```

The implementation clears removed array slots to release references to objects that are no longer part of the queue.

The `compactIfNeeded()` method periodically removes unused array prefixes.

Compaction is not performed after every dequeue because copying the remaining elements on every removal would defeat the optimization.

### 🖆 Compaction Example

Before compaction:

```text
Array:
+----+----+----+----+----+----+
|    |    |    | 40 | 50 | 60 |
+----+----+----+----+----+----+
                   ↑
                  Head
```

After compaction:

```text
Array:
+----+----+----+
| 40 | 50 | 60 |
+----+----+----+
  ↑
 Head
```

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) amortized |
| Dequeue | O(1) amortized |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |
| Clear | O(1) |

Compaction occasionally requires O(n) time, but it happens infrequently.

The dequeue operation is therefore O(1) amortized over a sequence of operations.

# 🗁 Linked-List Queue

A linked-list queue stores elements in individual nodes.

Each node contains:

* A value.
* A reference to the next node.

The queue maintains two references:

* `front`: The first node.
* `rear`: The last node.

### 🖆 Node Structure

```typescript
class QueueNode<T> {
  constructor(
    public value: T,
    public next: QueueNode<T> | null = null
  ) {}
}
```

### 🖆 Linked-List Representation

```text
Front                                  Rear
  ↓                                      ↓
+------+-----+    +------+-----+    +------+------+
|  10  |  o------->|  20  |  o------->|  30  | null |
+------+-----+    +------+-----+    +------+------+
```

New nodes are inserted at the rear.

Existing nodes are removed from the front.

### 🖆 TypeScript Implementation

```typescript
class LinkedListQueue<T> implements Queue<T> {
  private front: QueueNode<T> | null = null;
  private rear: QueueNode<T> | null = null;
  private count = 0;

  enqueue(value: T): void {
    const node = new QueueNode(value);

    if (this.rear === null) {
      this.front = node;
      this.rear = node;
    } else {
      this.rear.next = node;
      this.rear = node;
    }

    this.count++;
  }

  dequeue(): QueueResult<T> {
    if (this.front === null) {
      return { success: false };
    }

    const value = this.front.value;

    this.front = this.front.next;
    this.count--;

    if (this.front === null) {
      this.rear = null;
    }

    return {
      success: true,
      value
    };
  }

  peek(): QueueResult<T> {
    if (this.front === null) {
      return { success: false };
    }

    return {
      success: true,
      value: this.front.value
    };
  }

  isEmpty(): boolean {
    return this.count === 0;
  }

  size(): number {
    return this.count;
  }

  clear(): void {
    this.front = null;
    this.rear = null;
    this.count = 0;
  }
}
```

### 🖆 Enqueue Process

When inserting an element:

1. Create a new node.
2. If the queue is empty, assign the node to both front and rear.
3. Otherwise, connect the current rear to the new node.
4. Update rear to the new node.
5. Increase the element count.

```mermaid
flowchart TD
    A["Create New Node"] --> B{"Queue Empty?"}
    B -->|Yes| C["Set Front and Rear to New Node"]
    B -->|No| D["Connect Rear to New Node"]
    D --> E["Update Rear"]
    C --> F["Increase Count"]
    E --> F
```

### 🖆 Dequeue Process

When removing an element:

1. Check whether the queue is empty.
2. Read the front node's value.
3. Move front to the next node.
4. Decrease the element count.
5. If front becomes `null`, set rear to `null` too.

```mermaid
flowchart TD
    A["Dequeue"] --> B{"Front is null?"}
    B -->|Yes| C["Return Empty Result"]
    B -->|No| D["Read Front Value"]
    D --> E["Move Front to Next Node"]
    E --> F["Decrease Count"]
    F --> G{"Front is null?"}
    G -->|Yes| H["Set Rear to null"]
    G -->|No| I["Return Removed Value"]
    H --> I
```

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |
| Clear | O(1) |

The implementation maintains both front and rear references, so neither insertion nor removal requires traversal.

# 🗁 Queue Using Two Stacks

A queue can also be implemented using two stacks.

This approach demonstrates how two LIFO structures can simulate FIFO behavior.

Maintain:

* `inputStack`: Stores newly inserted elements.
* `outputStack`: Supplies elements for removal.

### 🖆 Core Idea

When enqueue is called, push the element onto the input stack.

When dequeue is called:

1. If the output stack contains elements, pop from it.
2. Otherwise, transfer every element from the input stack to the output stack.
3. Pop the top of the output stack.

The transfer reverses the order of elements.

### 🖆 Example

Enqueue:

```text
Enqueue: 10
Enqueue: 20
Enqueue: 30

Input Stack:

Top
 ↓
+----+
| 30 |
+----+
| 20 |
+----+
| 10 |
+----+

Output Stack: Empty
```

Transfer elements:

```text
Input Stack: Empty

Output Stack:

Top
 ↓
+----+
| 10 |
+----+
| 20 |
+----+
| 30 |
+----+
```

The oldest element, `10`, is now at the top of the output stack.

### 🖆 TypeScript Implementation

```typescript
class QueueUsingStacks<T> implements Queue<T> {
  private inputStack: T[] = [];
  private outputStack: T[] = [];

  enqueue(value: T): void {
    this.inputStack.push(value);
  }

  dequeue(): QueueResult<T> {
    this.moveElementsIfNeeded();

    if (this.outputStack.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.outputStack.pop()!
    };
  }

  peek(): QueueResult<T> {
    this.moveElementsIfNeeded();

    if (this.outputStack.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.outputStack[this.outputStack.length - 1]
    };
  }

  isEmpty(): boolean {
    return (
      this.inputStack.length === 0 &&
      this.outputStack.length === 0
    );
  }

  size(): number {
    return (
      this.inputStack.length +
      this.outputStack.length
    );
  }

  clear(): void {
    this.inputStack = [];
    this.outputStack = [];
  }

  private moveElementsIfNeeded(): void {
    if (this.outputStack.length > 0) {
      return;
    }

    while (this.inputStack.length > 0) {
      this.outputStack.push(this.inputStack.pop()!);
    }
  }
}
```

### 🖆 Amortized Complexity

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) amortized |
| Peek | O(1) amortized |
| isEmpty | O(1) |
| Size | O(1) |
| Clear | O(1) |

A single dequeue operation can take O(n) time when elements must be transferred.

However, each element is:

* Pushed onto the input stack once.
* Transferred to the output stack at most once.
* Removed from the output stack once.

Therefore, a sequence of queue operations has O(1) amortized cost per enqueue and dequeue.

# 🗁 Comparing Queue Implementations

Different implementations are suitable for different requirements.

| Feature | Basic Array | Optimized Array | Linked List | Two Stacks |
|---|---|---|---|---|
| Enqueue | O(1) amortized | O(1) amortized | O(1) | O(1) |
| Dequeue | O(n) | O(1) amortized | O(1) | O(1) amortized |
| Peek | O(1) | O(1) | O(1) | O(1) amortized |
| Dynamic capacity | Yes | Yes | Yes | Yes |
| Extra node allocations | No | No | Yes | No |
| Main trade-off | Slow removal | Periodic compaction | Pointer management | Two-stack transfer |

### 🖆 Choosing an Implementation

Use a basic array queue when:

* The queue is small.
* Simplicity is more important than performance.
* Dequeue operations are infrequent.

Use an optimized array queue when:

* You need efficient FIFO processing.
* Contiguous storage is desirable.
* You want to avoid node allocations.

Use a linked-list queue when:

* You need predictable O(1) insertion and removal.
* Dynamic allocation is acceptable.
* You want a straightforward node-based implementation.

Use two stacks when:

* You need to understand stack-to-queue transformation.
* The problem specifically requires implementing a queue using stacks.
* Amortized O(1) operations are sufficient.

# 🗁 Queue Testing

Testing should verify both normal operations and boundary conditions.

### 🖆 Basic Test Cases

```typescript
function assertEqual<T>(
  actual: T,
  expected: T,
  message: string
): void {
  if (!Object.is(actual, expected)) {
    throw new Error(
      `${message}: expected ${String(expected)}, received ${String(actual)}`
    );
  }
}

function testQueue(
  createQueue: () => Queue<number>
): void {
  const queue = createQueue();

  assertEqual(queue.isEmpty(), true, "Initially empty");
  assertEqual(queue.size(), 0, "Initial size");

  assertEqual(
    queue.dequeue().success,
    false,
    "Dequeue empty queue"
  );

  queue.enqueue(10);
  queue.enqueue(20);
  queue.enqueue(30);

  assertEqual(queue.size(), 3, "Size after enqueue");

  const first = queue.peek();

  assertEqual(
    first.success ? first.value : undefined,
    10,
    "Peek front"
  );

  assertEqual(queue.size(), 3, "Peek does not remove");

  const removed = queue.dequeue();

  assertEqual(
    removed.success ? removed.value : undefined,
    10,
    "FIFO removal"
  );

  assertEqual(queue.size(), 2, "Size after dequeue");

  assertEqual(
    queue.dequeue().success
      ? (queue.dequeue() as { success: true; value: number }).value
      : undefined,
    undefined,
    "Subsequent queue operation"
  );
}
```

The final assertion above deliberately demonstrates why tests should avoid calling `dequeue()` more than once inside a single assertion. A clearer complete test is:

```typescript
function testQueueOrder(
  createQueue: () => Queue<number>
): void {
  const queue = createQueue();

  queue.enqueue(10);
  queue.enqueue(20);
  queue.enqueue(30);

  const first = queue.dequeue();
  const second = queue.dequeue();
  const third = queue.dequeue();

  assertEqual(
    first.success ? first.value : undefined,
    10,
    "First removed element"
  );

  assertEqual(
    second.success ? second.value : undefined,
    20,
    "Second removed element"
  );

  assertEqual(
    third.success ? third.value : undefined,
    30,
    "Third removed element"
  );

  assertEqual(
    queue.isEmpty(),
    true,
    "Queue empty after all removals"
  );
}
```

Run the tests against each implementation:

```typescript
testQueueOrder(() => new BasicArrayQueue<number>());

testQueueOrder(() => new ArrayQueue<number>());

testQueueOrder(() => new LinkedListQueue<number>());

testQueueOrder(() => new QueueUsingStacks<number>());
```

### 🖆 Edge Cases

A robust queue implementation should handle:

* Dequeue on an empty queue.
* Peek on an empty queue.
* Inserting one element.
* Removing the only element.
* Removing every element.
* Reusing a queue after it becomes empty.
* Inserting duplicate values.
* Storing `undefined` as a legitimate value.
* Clearing a populated queue.
* Large numbers of enqueue and dequeue operations.

# 🗁 Common Implementation Mistakes

### 🖆 Forgetting to Reset the Rear Pointer

In a linked-list queue, removing the last node must set both front and rear to `null`.

Otherwise, the rear pointer may reference an outdated node.

### 🖆 Incorrect Head Index Management

In an array queue, the head index must advance after every successful dequeue.

The queue size must be calculated using the active portion of the array.

### 🖆 Transferring Two Stacks on Every Dequeue

In a two-stack queue, transfer elements only when the output stack is empty.

Transferring on every dequeue can destroy the expected amortized performance.

### 🖆 Ignoring Memory Retention

An array queue should release references to dequeued objects when practical.

Otherwise, objects that are no longer logically in the queue may remain reachable through unused array slots.

### 🖆 Incorrect Empty-State Handling

When the last element is removed, the implementation must represent the empty state consistently.

For a linked-list queue, both front and rear become `null`.

For an array queue, the logical size becomes zero.

# 🗁 Summary

A queue can be implemented using arrays, linked lists, or two stacks.

Important takeaways:

* A basic array queue is simple but has O(n) dequeue complexity when using `shift()`.
* A moving-head-index array queue provides O(1) amortized enqueue and dequeue.
* A linked-list queue supports O(1) enqueue and dequeue by maintaining front and rear references.
* A two-stack queue simulates FIFO behavior using two LIFO structures.
* Empty queues and boundary conditions must be handled consistently.
* Amortized analysis is important when evaluating implementations that occasionally perform expensive operations.

Choosing the right implementation depends on workload, memory behavior, performance requirements, and application constraints.
