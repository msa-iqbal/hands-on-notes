# Circular Queue

A circular queue is a linear data structure that connects the last position of its underlying storage to the first position.

It follows the **First-In, First-Out (FIFO)** principle while using a fixed-size array as a circular buffer.

Unlike a basic array queue, a circular queue reuses previously occupied positions after elements are removed.

Circular queues are useful when memory capacity is fixed and predictable.

Common applications include:

* Network packet buffers.
* Keyboard input buffers.
* Streaming data systems.
* CPU scheduling.
* Producer-consumer systems.
* Embedded systems.
* Real-time data processing.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Circular queue fundamentals.
* How circular indexing works.
* Front and rear pointer management.
* How to detect full and empty states.
* How to implement a circular queue in TypeScript.
* How to analyze circular queue complexity.
* How circular buffers are used in practical systems.

# 🗁 Circular Queue Fundamentals

A traditional array queue can waste storage positions when elements are removed from the front.

Consider an array with five positions:

```text id="cj0p5v"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: | 10 | 20 | 30 | 40 | 50 |
       +----+----+----+----+----+
         ↑                   ↑
        Front                Rear
```

After removing three elements:

```text id="f4dj4v"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: |    |    |    | 40 | 50 |
       +----+----+----+----+----+
                         ↑    ↑
                       Front Rear
```

Positions `0`, `1`, and `2` are available, but a simple implementation that only moves rear forward cannot reuse them.

A circular queue solves this problem by wrapping the rear position back to index zero.

### 🖆 Circular Structure

```text id="1p0ctk"
             +------+
             |  10  |
             +------+
                ↓
             +------+
        +--->|  20  |---+
        |    +------+   |
        |               |
        |               ↓
    +------+         +------+
    |  50  |         |  30  |
    +------+         +------+
        ↑               |
        |               ↓
        +------------+------+
                     |  40  |
                     +------+
```

The final position logically connects back to the first position.

The actual implementation still uses a normal array. Circular behavior is achieved through index calculations.

# 🗁 Circular Indexing

Circular queues use modulo arithmetic to wrap indices around the array.

The modulo operator returns the remainder after division.

For an array of capacity \(N\), the next circular index is:

\[
\text{nextIndex} = (\text{currentIndex} + 1) \bmod N
\]

For example, with capacity five:

| Current Index | Calculation | Next Index |
|---:|---|---:|
| 0 | (0 + 1) % 5 | 1 |
| 1 | (1 + 1) % 5 | 2 |
| 2 | (2 + 1) % 5 | 3 |
| 3 | (3 + 1) % 5 | 4 |
| 4 | (4 + 1) % 5 | 0 |

When the index reaches the last position, it returns to zero.

### 🖆 Circular Index Visualization

```mermaid id="s6k5od"
flowchart LR
    A["Index 0"] --> B["Index 1"]
    B --> C["Index 2"]
    C --> D["Index 3"]
    D --> E["Index 4"]
    E --> A
```

### 🖆 Example

For an array of capacity four:

```typescript
const capacity = 4;

const nextIndex = (3 + 1) % capacity;

console.log(nextIndex);
// 0
```

The next index after position `3` is position `0`.

# 🗁 Circular Queue Structure

A circular queue typically maintains three important properties:

* `front`: Index of the first element.
* `rear`: Index of the last element.
* `count`: Number of elements currently stored.

The count makes it easy to distinguish between full and empty states.

### 🖆 Queue State

```text id="b12w3s"
Capacity: 5
Count: 3

Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: | 40 | 50 | 30 |    |    |
       +----+----+----+----+----+
         ↑         ↑
        Rear      Front
```

The queue may occupy positions across the end and beginning of the array.

### 🖆 Empty Condition

A circular queue is empty when:

\[
\text{count} = 0
\]

### 🖆 Full Condition

A circular queue is full when:

\[
\text{count} = \text{capacity}
\]

Using an explicit count avoids ambiguity between empty and full states.

# 🗁 Enqueue Operation

Enqueue inserts an element at the rear of the circular queue.

### 🖆 Enqueue Algorithm

1. Check whether the queue is full.
2. Calculate the next rear position.
3. Store the new element.
4. Update the rear index.
5. Increase the element count.

The rear position is calculated using:

\[
\text{rear} = (\text{rear} + 1) \bmod N
\]

### 🖆 Enqueue Example

Assume a circular queue has capacity five.

Initial state:

```text id="8j5n5f"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: |    |    |    |    |    |
       +----+----+----+----+----+

Front = -1
Rear  = -1
Count = 0
```

Insert `10`, `20`, and `30`:

```text id="g9k6sk"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: | 10 | 20 | 30 |    |    |
       +----+----+----+----+----+
         ↑         ↑
        Front      Rear

Count = 3
```

### 🖆 Enqueue Pseudocode

```text id="ftk3dp"
ENQUEUE(value):

    IF count == capacity:
        RETURN FAILURE

    rear = (rear + 1) MOD capacity

    array[rear] = value

    count = count + 1

    IF count == 1:
        front = rear

    RETURN SUCCESS
```

# 🗁 Dequeue Operation

Dequeue removes the front element.

### 🖆 Dequeue Algorithm

1. Check whether the queue is empty.
2. Read the element at the front.
3. Advance the front index.
4. Decrease the element count.
5. Return the removed value.

The front position is calculated using:

\[
\text{front} = (\text{front} + 1) \bmod N
\]

If the removed element was the final element, the queue becomes empty.

### 🖆 Dequeue Example

Before removal:

```text id="1d0n1q"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: | 10 | 20 | 30 | 40 |    |
       +----+----+----+----+----+
         ↑              ↑
        Front           Rear
```

After removing `10`:

```text id="mh6svf"
Index:   0    1    2    3    4
       +----+----+----+----+----+
Value: |    | 20 | 30 | 40 |    |
       +----+----+----+----+----+
              ↑         ↑
             Front      Rear
```

The front advances from index `0` to index `1`.

### 🖆 Dequeue Pseudocode

```text id="xvbb56"
DEQUEUE():

    IF count == 0:
        RETURN FAILURE

    value = array[front]

    array[front] = EMPTY

    count = count - 1

    IF count == 0:
        front = -1
        rear = -1
    ELSE:
        front = (front + 1) MOD capacity

    RETURN value
```

# 🗁 Circular Queue Implementation in TypeScript

The following implementation uses:

* A fixed-size array.
* A front index.
* A rear index.
* An element count.
* Modulo arithmetic for circular movement.

### 🖆 Complete Implementation

```typescript
type QueueResult<T> =
  | {
      success: true;
      value: T;
    }
  | {
      success: false;
    };

class CircularQueue<T> {
  private readonly items: Array<T | undefined>;
  private front = 0;
  private rear = -1;
  private count = 0;

  constructor(private readonly capacity: number) {
    if (!Number.isInteger(capacity) || capacity <= 0) {
      throw new Error(
        "Capacity must be a positive integer."
      );
    }

    this.items = new Array<T | undefined>(capacity);
  }

  enqueue(value: T): boolean {
    if (this.isFull()) {
      return false;
    }

    this.rear = (this.rear + 1) % this.capacity;

    this.items[this.rear] = value;

    this.count++;

    return true;
  }

  dequeue(): QueueResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    const value = this.items[this.front] as T;

    this.items[this.front] = undefined;

    this.count--;

    if (this.count === 0) {
      this.front = 0;
      this.rear = -1;
    } else {
      this.front = (this.front + 1) % this.capacity;
    }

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
      value: this.items[this.front] as T
    };
  }

  isEmpty(): boolean {
    return this.count === 0;
  }

  isFull(): boolean {
    return this.count === this.capacity;
  }

  size(): number {
    return this.count;
  }

  getCapacity(): number {
    return this.capacity;
  }

  clear(): void {
    this.items.fill(undefined);

    this.front = 0;
    this.rear = -1;
    this.count = 0;
  }

  toArray(): T[] {
    const result: T[] = [];

    for (let i = 0; i < this.count; i++) {
      const index = (this.front + i) % this.capacity;

      result.push(this.items[index] as T);
    }

    return result;
  }
}
```

### 🖆 Usage Example

```typescript
const queue = new CircularQueue<number>(5);

queue.enqueue(10);
queue.enqueue(20);
queue.enqueue(30);

console.log(queue.toArray());
// [10, 20, 30]

console.log(queue.dequeue());
// { success: true, value: 10 }

queue.enqueue(40);
queue.enqueue(50);
queue.enqueue(60);

console.log(queue.toArray());
// [20, 30, 40, 50, 60]

console.log(queue.isFull());
// true
```

The queue reuses index `0` after the rear reaches the final array position.

# 🗁 Circular Queue State Transitions

Consider a circular queue with capacity four.

### 🖆 Initial State

```text
Index:   0    1    2    3
       +----+----+----+----+
Value: |    |    |    |    |
       +----+----+----+----+

Front = 0
Rear  = -1
Count = 0
```

### 🖆 After Three Enqueues

```text
Enqueue: 10, 20, 30

Index:   0    1    2    3
       +----+----+----+----+
Value: | 10 | 20 | 30 |    |
       +----+----+----+----+
         ↑         ↑
        Front      Rear

Count = 3
```

### 🖆 After Two Dequeues

```text
Dequeue: 10, 20

Index:   0    1    2    3
       +----+----+----+----+
Value: |    |    | 30 |    |
       +----+----+----+----+
                   ↑
              Front/Rear

Count = 1
```

### 🖆 After Two More Enqueues

```text
Enqueue: 40, 50

Index:   0    1    2    3
       +----+----+----+----+
Value: | 50 |    | 30 | 40 |
       +----+----+----+----+
         ↑         ↑
        Rear      Front

Count = 3
```

The logical queue order is:

```text
30 → 40 → 50
```

Although the elements are not stored in their logical order from index zero, the front and modulo arithmetic maintain FIFO behavior.

# 🗁 Circular Queue Complexity

Let \(N\) represent the queue capacity.

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| isFull | O(1) |
| Size | O(1) |
| Clear | O(N) |
| toArray | O(n) |

Space complexity:

\[
O(N)
\]

The queue allocates storage for its full capacity during construction.

Unlike a dynamically growing queue, its storage size remains fixed.

# 🗁 Circular Queue Variants

Circular queues can use different strategies to distinguish full and empty states.

### 🖆 Count-Based Circular Queue

The implementation above uses an explicit element count.

Conditions:

\[
\text{Empty} \iff count = 0
\]

\[
\text{Full} \iff count = capacity
\]

Advantages:

* Uses every array position.
* Full and empty states are unambiguous.
* Simple size calculation.

Disadvantages:

* Requires maintaining an additional count variable.

### 🖆 Reserved-Slot Circular Queue

Another approach reserves one array position permanently.

The queue is empty when:

\[
front = rear
\]

It is full when:

\[
(rear + 1) \bmod N = front
\]

Because one position is always unused, the maximum number of stored elements is:

\[
N - 1
\]

Advantages:

* Does not require an explicit count.
* Full and empty conditions are distinguishable through indices.

Disadvantages:

* One storage position is unavailable for data.

# 🗁 Circular Queue Applications

### 🖆 Network Buffers

Network devices receive packets continuously.

A circular buffer can store incoming packets until they are processed.

```mermaid
flowchart LR
    A["Incoming Packets"] --> B["Circular Buffer"]
    B --> C["Packet Processor"]
    C --> D["Network Output"]
```

### 🖆 Producer-Consumer Systems

A producer generates data while a consumer processes it.

The circular buffer temporarily stores produced items.

```mermaid
flowchart LR
    A["Producer"] --> B["Circular Buffer"]
    B --> C["Consumer"]
```

A bounded circular buffer can prevent producers from using unlimited memory.

A complete concurrent implementation must also coordinate access between producers and consumers using suitable synchronization primitives.

### 🖆 Audio and Video Streaming

Streaming applications use buffers to temporarily hold incoming media data.

Circular buffers help manage continuous streams without repeatedly allocating new storage.

### 🖆 CPU Scheduling

Some scheduling algorithms use circular queues to distribute CPU time among processes.

For example, Round Robin scheduling repeatedly cycles through ready processes.

### 🖆 Embedded Systems

Embedded systems frequently operate with limited memory.

Fixed-capacity circular buffers provide predictable memory usage and efficient operations.

# 🗁 Common Circular Queue Mistakes

### 🖆 Incorrect Modulo Calculation

The rear index must wrap around using:

\[
(rear + 1) \bmod capacity
\]

Without modulo arithmetic, the index can exceed the array boundary.

### 🖆 Confusing Full and Empty States

If front and rear alone are used without a reserved slot or explicit count, full and empty states can become ambiguous.

Choose one consistent strategy.

### 🖆 Forgetting to Reset Indices

After removing the final element, reset the queue to a consistent empty state.

### 🖆 Incorrect Front Advancement

The front index must advance circularly, not simply increment without checking the capacity.

### 🖆 Not Clearing Removed References

For queues containing objects, retaining references in unused array positions can prevent garbage collection.

Clear removed positions when appropriate.

### 🖆 Using a Fixed Capacity Without a Policy

A fixed-size queue must define what happens when it becomes full.

Possible policies include:

* Reject the new element.
* Overwrite the oldest element.
* Block the producer until space becomes available.
* Signal the caller to retry.

The appropriate behavior depends on the application.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Circular Queue.
* Implement Enqueue and Dequeue.
* Detect Full and Empty Conditions.
* Reuse Freed Array Positions.
* Implement a Circular Queue Using an Array.

### 🖆 Intermediate

* Design Circular Queue.
* Implement a Ring Buffer.
* Implement a Fixed-Size Queue.
* Simulate Round Robin Scheduling.
* Build a Producer-Consumer Buffer.

### 🖆 Advanced

* Implement a Thread-Safe Bounded Buffer.
* Implement a Lock-Free Single-Producer Single-Consumer Ring Buffer.
* Design a Network Packet Buffer.
* Implement a Streaming Data Buffer.
* Build a Circular Buffer with Dynamic Resizing.

# 🗁 Summary

A circular queue is a FIFO data structure that uses circular indexing to reuse array positions.

Important takeaways:

* Circular queues connect the final storage position to the first.
* Modulo arithmetic controls circular movement.
* Front identifies the next element to remove.
* Rear identifies the latest inserted element.
* An explicit count or reserved-slot strategy distinguishes full and empty states.
* Enqueue and dequeue operations run in O(1) time.
* Fixed capacity provides predictable memory usage.
* Circular queues are useful in networking, streaming, scheduling, and embedded systems.

Circular queues are an important foundation for understanding ring buffers, deques, and efficient bounded-buffer systems.
