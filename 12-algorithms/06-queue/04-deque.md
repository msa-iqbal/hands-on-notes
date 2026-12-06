# Deque

A **Deque (Double-Ended Queue)** is a linear data structure that allows insertion and deletion at both ends.

Unlike a standard queue, which inserts elements at the rear and removes them from the front, a deque supports operations at both the front and rear.

A deque combines capabilities commonly associated with both stacks and queues.

It follows neither strict FIFO nor strict LIFO behavior by default. Its behavior depends on which operations are performed.

Common applications include:

* Sliding window algorithms.
* Palindrome checking.
* Task scheduling.
* Browser history management.
* Undo and redo systems.
* Implementing stacks and queues.
* Cache management.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Deque fundamentals.
* Front and rear operations.
* Input-restricted and output-restricted deques.
* Array-based and linked-list implementations.
* Deque operations in TypeScript.
* Time and space complexity.
* Practical deque applications.

# 🗁 Deque Fundamentals

A deque supports insertion and deletion at both ends.

The name comes from **Double-Ended Queue**.

### 🖆 Deque Structure

```text
              Front                         Rear
                ↓                             ↓
           +------+------+------+------+------+
           |  10  |  20  |  30  |  40  |  50  |
           +------+------+------+------+------+
```

The available operations are:

| Operation | Description |
|---|---|
| `insertFront()` | Insert an element at the front |
| `insertRear()` | Insert an element at the rear |
| `deleteFront()` | Remove an element from the front |
| `deleteRear()` | Remove an element from the rear |
| `getFront()` | Read the front element |
| `getRear()` | Read the rear element |
| `isEmpty()` | Check whether the deque is empty |
| `size()` | Return the number of elements |

### 🖆 Insertion at Both Ends

```mermaid
flowchart TD
    A["Deque"] --> B["Insert at Front"]
    A --> C["Insert at Rear"]
    B --> D["Front Changes"]
    C --> E["Rear Changes"]
```

### 🖆 Deletion at Both Ends

```mermaid
flowchart TD
    A["Deque"] --> B["Delete from Front"]
    A --> C["Delete from Rear"]
    B --> D["Front Advances"]
    C --> E["Rear Moves Backward"]
```

# 🗁 Deque Operations

### 🖆 Insert Front

Insert a new element before the current front element.

Initial deque:

```text
Front → [20] [30] [40] ← Rear
```

Insert `10` at the front:

```text
Front → [10] [20] [30] [40] ← Rear
```

### 🖆 Insert Rear

Insert a new element after the current rear element.

Initial deque:

```text
Front → [10] [20] [30] ← Rear
```

Insert `40` at the rear:

```text
Front → [10] [20] [30] [40] ← Rear
```

### 🖆 Delete Front

Remove the first element.

Initial deque:

```text
Front → [10] [20] [30] [40] ← Rear
```

After deleting from the front:

```text
Front → [20] [30] [40] ← Rear
```

### 🖆 Delete Rear

Remove the last element.

Initial deque:

```text
Front → [10] [20] [30] [40] ← Rear
```

After deleting from the rear:

```text
Front → [10] [20] [30] ← Rear
```

# 🗁 Types of Deque

There are two restricted variants of a deque.

### 🖆 Input-Restricted Deque

An input-restricted deque allows insertion at only one end but deletion at both ends.

For example:

* Insertion: Rear only.
* Deletion: Front or rear.

```mermaid
flowchart LR
    A["Input"] --> B["Rear"]
    B <--> C["Deque"]
    C --> D["Front Deletion"]
    C --> E["Rear Deletion"]
```

This variant restricts where new elements can enter the deque.

### 🖆 Output-Restricted Deque

An output-restricted deque allows deletion at only one end but insertion at both ends.

For example:

* Insertion: Front or rear.
* Deletion: Front only.

```mermaid
flowchart LR
    A["Front Insertion"] --> B["Deque"]
    C["Rear Insertion"] --> B
    B --> D["Front Deletion"]
```

This variant restricts where elements can be removed.

### 🖆 Comparison

| Feature | Input-Restricted | Output-Restricted |
|---|---|---|
| Insert Front | No | Yes |
| Insert Rear | Yes | Yes |
| Delete Front | Yes | Yes |
| Delete Rear | Yes | No |

# 🗁 Deque Implementation Using a Circular Array

A circular array is an efficient way to implement a fixed-capacity deque.

It supports insertion and deletion at both ends without shifting existing elements.

The implementation maintains:

* `items`: Underlying array.
* `front`: Index of the first element.
* `count`: Number of stored elements.
* `capacity`: Maximum number of elements.

The rear index is calculated using:

\[
rear = (front + count - 1) \bmod capacity
\]

When the deque is empty, `count` is zero and the rear index is not meaningful.

### 🖆 Circular Array Indexing

To move one position forward:

\[
next = (index + 1) \bmod capacity
\]

To move one position backward:

\[
previous = (index - 1 + capacity) \bmod capacity
\]

Adding the capacity before modulo ensures the result is non-negative.

### 🖆 Complete TypeScript Implementation

```typescript
type DequeResult<T> =
  | {
      success: true;
      value: T;
    }
  | {
      success: false;
    };

class ArrayDeque<T> {
  private readonly items: Array<T | undefined>;
  private front = 0;
  private count = 0;

  constructor(private readonly capacity: number) {
    if (!Number.isInteger(capacity) || capacity <= 0) {
      throw new Error(
        "Capacity must be a positive integer."
      );
    }

    this.items = new Array<T | undefined>(capacity);
  }

  insertFront(value: T): boolean {
    if (this.isFull()) {
      return false;
    }

    this.front =
      (this.front - 1 + this.capacity) % this.capacity;

    this.items[this.front] = value;
    this.count++;

    return true;
  }

  insertRear(value: T): boolean {
    if (this.isFull()) {
      return false;
    }

    const rear =
      (this.front + this.count) % this.capacity;

    this.items[rear] = value;
    this.count++;

    return true;
  }

  deleteFront(): DequeResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    const value = this.items[this.front] as T;

    this.items[this.front] = undefined;
    this.count--;

    if (this.count === 0) {
      this.front = 0;
    } else {
      this.front =
        (this.front + 1) % this.capacity;
    }

    return {
      success: true,
      value
    };
  }

  deleteRear(): DequeResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    const rear =
      (this.front + this.count - 1) % this.capacity;

    const value = this.items[rear] as T;

    this.items[rear] = undefined;
    this.count--;

    if (this.count === 0) {
      this.front = 0;
    }

    return {
      success: true,
      value
    };
  }

  getFront(): DequeResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items[this.front] as T
    };
  }

  getRear(): DequeResult<T> {
    if (this.isEmpty()) {
      return { success: false };
    }

    const rear =
      (this.front + this.count - 1) % this.capacity;

    return {
      success: true,
      value: this.items[rear] as T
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
    this.count = 0;
  }

  toArray(): T[] {
    const result: T[] = [];

    for (let i = 0; i < this.count; i++) {
      const index =
        (this.front + i) % this.capacity;

      result.push(this.items[index] as T);
    }

    return result;
  }
}
```

### 🖆 Usage Example

```typescript
const deque = new ArrayDeque<number>(5);

deque.insertRear(20);
deque.insertRear(30);
deque.insertFront(10);

console.log(deque.toArray());
// [10, 20, 30]

deque.insertFront(5);
deque.insertRear(40);

console.log(deque.toArray());
// [5, 10, 20, 30, 40]

console.log(deque.getFront());
// { success: true, value: 5 }

console.log(deque.getRear());
// { success: true, value: 40 }

console.log(deque.deleteFront());
// { success: true, value: 5 }

console.log(deque.deleteRear());
// { success: true, value: 40 }

console.log(deque.toArray());
// [10, 20, 30]
```

# 🗁 Deque Implementation Using a Doubly Linked List

A doubly linked list is another suitable implementation for a deque.

Each node stores:

* A value.
* A reference to the previous node.
* A reference to the next node.

The deque maintains references to both its head and tail.

### 🖆 Structure

```text
          Head                                  Tail
           ↓                                     ↓
       +---------+    +---------+    +---------+
null ← |   10    | ↔  |   20    | ↔  |   30    | → null
       +---------+    +---------+    +---------+
```

Both ends can be updated in constant time.

### 🖆 TypeScript Implementation

```typescript
type DequeNode<T> = {
  value: T;
  previous: DequeNode<T> | null;
  next: DequeNode<T> | null;
};

class LinkedDeque<T> {
  private head: DequeNode<T> | null = null;
  private tail: DequeNode<T> | null = null;
  private count = 0;

  insertFront(value: T): void {
    const node: DequeNode<T> = {
      value,
      previous: null,
      next: this.head
    };

    if (this.head) {
      this.head.previous = node;
    } else {
      this.tail = node;
    }

    this.head = node;
    this.count++;
  }

  insertRear(value: T): void {
    const node: DequeNode<T> = {
      value,
      previous: this.tail,
      next: null
    };

    if (this.tail) {
      this.tail.next = node;
    } else {
      this.head = node;
    }

    this.tail = node;
    this.count++;
  }

  deleteFront(): DequeResult<T> {
    if (!this.head) {
      return { success: false };
    }

    const value = this.head.value;

    this.head = this.head.next;

    if (this.head) {
      this.head.previous = null;
    } else {
      this.tail = null;
    }

    this.count--;

    return {
      success: true,
      value
    };
  }

  deleteRear(): DequeResult<T> {
    if (!this.tail) {
      return { success: false };
    }

    const value = this.tail.value;

    this.tail = this.tail.previous;

    if (this.tail) {
      this.tail.next = null;
    } else {
      this.head = null;
    }

    this.count--;

    return {
      success: true,
      value
    };
  }

  getFront(): DequeResult<T> {
    if (!this.head) {
      return { success: false };
    }

    return {
      success: true,
      value: this.head.value
    };
  }

  getRear(): DequeResult<T> {
    if (!this.tail) {
      return { success: false };
    }

    return {
      success: true,
      value: this.tail.value
    };
  }

  isEmpty(): boolean {
    return this.count === 0;
  }

  size(): number {
    return this.count;
  }

  clear(): void {
    this.head = null;
    this.tail = null;
    this.count = 0;
  }

  toArray(): T[] {
    const result: T[] = [];

    let current = this.head;

    while (current) {
      result.push(current.value);
      current = current.next;
    }

    return result;
  }
}
```

### 🖆 Usage Example

```typescript
const deque = new LinkedDeque<string>();

deque.insertRear("B");
deque.insertRear("C");
deque.insertFront("A");

console.log(deque.toArray());
// ["A", "B", "C"]

deque.deleteFront();
deque.deleteRear();

console.log(deque.toArray());
// ["B"]
```

# 🗁 Array vs Doubly Linked List Implementation

| Feature | Circular Array | Doubly Linked List |
|---|---|---|
| Insert Front | O(1) | O(1) |
| Insert Rear | O(1) | O(1) |
| Delete Front | O(1) | O(1) |
| Delete Rear | O(1) | O(1) |
| Peek Front | O(1) | O(1) |
| Peek Rear | O(1) | O(1) |
| Memory Allocation | Fixed capacity | Per-node allocation |
| Capacity | Fixed | Dynamic |
| Memory Overhead | Low | Higher |
| Cache Locality | Generally better | Generally worse |

**Circular array:** Suitable when capacity is known and predictable, and contiguous storage is desirable.

**Doubly linked list:** Suitable when the deque must grow and shrink without a predefined capacity.

# 🗁 Deque Complexity Analysis

Let \(n\) represent the number of elements and \(N\) represent the fixed array capacity.

### 🖆 Circular Array Deque

| Operation | Time Complexity |
|---|---|
| Insert Front | O(1) |
| Insert Rear | O(1) |
| Delete Front | O(1) |
| Delete Rear | O(1) |
| Get Front | O(1) |
| Get Rear | O(1) |
| Is Empty | O(1) |
| Is Full | O(1) |
| Size | O(1) |
| Clear | O(N) |
| Convert to Array | O(n) |

Space complexity:

\[
O(N)
\]

### 🖆 Doubly Linked List Deque

| Operation | Time Complexity |
|---|---|
| Insert Front | O(1) |
| Insert Rear | O(1) |
| Delete Front | O(1) |
| Delete Rear | O(1) |
| Get Front | O(1) |
| Get Rear | O(1) |
| Is Empty | O(1) |
| Size | O(1) |
| Clear | O(1) |

Space complexity:

\[
O(n)
\]

The linked-list implementation uses one node per element, with additional memory for two references per node.

# 🗁 Deque Applications

### 🖆 Sliding Window Algorithms

A deque can maintain candidate maximum or minimum values for a moving window.

It allows outdated elements to be removed from the front and less useful candidates to be removed from the rear.

This technique is useful for calculating sliding window maximum in O(n) time.

### 🖆 Palindrome Checking

A deque can compare characters from both ends.

For example:

```text
Input: racecar

Front → r a c e c a r ← Rear
```

Remove one character from each end and compare them.

If every pair matches, the string is a palindrome.

### 🖆 Stack and Queue Implementation

A deque can implement a stack:

* Push: Insert at one end.
* Pop: Delete from the same end.

It can also implement a queue:

* Enqueue: Insert at the rear.
* Dequeue: Delete from the front.

### 🖆 Task Scheduling

Scheduling systems can insert urgent tasks at the front and normal tasks at the rear.

This provides flexible processing order, although a deque alone does not implement priority scheduling.

### 🖆 Undo and Redo Systems

A deque can maintain a bounded history of operations.

Older entries can be removed from one end while new entries are added at the other.

# 🗁 Common Deque Mistakes

### 🖆 Incorrect Circular Indexing

When moving backward, use:

\[
(index - 1 + capacity) \bmod capacity
\]

Using `(index - 1) % capacity` directly can produce a negative index in languages where the remainder preserves the sign of the dividend.

### 🖆 Incorrect Empty-State Handling

After deleting the final element, ensure that the deque returns to a consistent empty state.

### 🖆 Incorrect Rear Calculation

For a circular-array deque, the rear index is:

\[
(front + count - 1) \bmod capacity
\]

The formula must account for wrap-around.

### 🖆 Forgetting Linked-List Boundary Cases

When deleting the only node, both head and tail must become `null`.

When inserting the first node, both references must point to the new node.

### 🖆 Ignoring Capacity

A fixed-capacity deque must define what happens when insertion is attempted while full.

The implementation above rejects insertion and returns `false`.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Deque Using an Array.
* Implement Insert Front and Insert Rear.
* Implement Delete Front and Delete Rear.
* Implement a Deque Using a Doubly Linked List.
* Reverse a Sequence Using a Deque.
* Check Whether a String Is a Palindrome.

### 🖆 Intermediate

* Implement a Circular Deque.
* Design a Bounded Deque.
* Implement a Stack Using a Deque.
* Implement a Queue Using a Deque.
* Find the Maximum in Every Sliding Window.
* Find the Minimum in Every Sliding Window.

### 🖆 Advanced

* Implement a Monotonic Deque.
* Solve Sliding Window Maximum in O(n).
* Solve Sliding Window Minimum in O(n).
* Implement a Deque with Dynamic Resizing.
* Design a Work-Stealing Deque.
* Build a Bounded Task Scheduler Using a Deque.

# 🗁 Summary

A deque is a double-ended queue that supports insertion and deletion at both ends.

Important takeaways:

* A deque provides more flexibility than a standard queue.
* Both front and rear support insertion and deletion.
* Input-restricted deques limit insertion to one end.
* Output-restricted deques limit deletion to one end.
* Circular arrays provide efficient fixed-capacity implementations.
* Doubly linked lists provide dynamic implementations.
* Standard deque operations can run in O(1) time.
* Deques are especially useful in sliding window algorithms, scheduling, and sequence processing.

A deque is an important foundation for understanding monotonic queues and efficient sliding window algorithms.
