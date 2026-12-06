# Doubly Linked List

A **doubly linked list** is a linear data structure in which each node contains data and two references: one to the previous node and another to the next node.

Unlike a singly linked list, a doubly linked list supports traversal in both forward and backward directions.

This structure makes certain operations more efficient, particularly deleting a known node and navigating backward through a sequence.

# 🗁 Structure of a Doubly Linked List

Each node contains three components:

* **Previous (`prev`):** Reference to the preceding node.
* **Data:** The value stored in the node.
* **Next (`next`):** Reference to the following node.

Consider the following doubly linked list:

```text
Head                                              Tail
 |                                                  |
 v                                                  v
null <- [10] <-> [20] <-> [30] <-> [40] -> null
```

The first node has no previous node, so its `prev` reference is `null`.

The final node has no next node, so its `next` reference is `null`.

# 🗁 Node Structure

A generic doubly linked-list node can be implemented using TypeScript.

```typescript
class DoublyNode<T> {
  public prev: DoublyNode<T> | null = null;
  public next: DoublyNode<T> | null = null;

  constructor(public data: T) {}
}

const first = new DoublyNode<number>(10);
const second = new DoublyNode<number>(20);
const third = new DoublyNode<number>(30);

first.next = second;
second.prev = first;

second.next = third;
third.prev = second;
```

The references establish connections in both directions.

For example:

```typescript
console.log(first.next?.data);  // 20
console.log(second.prev?.data); // 10

console.log(second.next?.data); // 30
console.log(third.prev?.data);  // 20
```

# 🗁 Forward and Backward Connections

A doubly linked list maintains two-way connections between adjacent nodes.

For two adjacent nodes, `A` and `B`, the following relationship must hold:

```text
A.next = B
B.prev = A
```

This relationship can be represented with Mermaid:

```mermaid
flowchart LR
    H["Head"] --> A["Node: 10"]
    A --> B["Node: 20"]
    B --> C["Node: 30"]
    C --> T["Tail"]

    A -. "prev = null" .-> H
    B -. "prev" .-> A
    C -. "prev" .-> B
```

The forward and backward references must remain synchronized whenever the list changes.

# 🗁 Head and Tail

A doubly linked list commonly maintains two references:

* `head`: References the first node.
* `tail`: References the last node.

For an empty list:

```typescript
head = null;
tail = null;
```

For a non-empty list:

* `head.prev` must be `null`.
* `tail.next` must be `null`.

When the list contains one node, both references point to the same node.

```text
head
 |
 v
null <- [10] -> null
         ^
         |
        tail
```

Maintaining both references allows efficient insertion and deletion at either end.

# 🗁 Doubly Linked List Implementation

The following implementation provides a generic doubly linked list with basic operations.

```typescript
class DoublyNode<T> {
  public prev: DoublyNode<T> | null = null;
  public next: DoublyNode<T> | null = null;

  constructor(public data: T) {}
}

class DoublyLinkedList<T> {
  private head: DoublyNode<T> | null = null;
  private tail: DoublyNode<T> | null = null;
  private length = 0;

  get size(): number {
    return this.length;
  }

  get isEmpty(): boolean {
    return this.length === 0;
  }

  get first(): T | null {
    return this.head?.data ?? null;
  }

  get last(): T | null {
    return this.tail?.data ?? null;
  }

  prepend(data: T): void {
    const node = new DoublyNode(data);

    if (this.head === null) {
      this.head = node;
      this.tail = node;
    } else {
      node.next = this.head;
      this.head.prev = node;
      this.head = node;
    }

    this.length++;
  }

  append(data: T): void {
    const node = new DoublyNode(data);

    if (this.tail === null) {
      this.head = node;
      this.tail = node;
    } else {
      node.prev = this.tail;
      this.tail.next = node;
      this.tail = node;
    }

    this.length++;
  }

  removeFirst(): T | null {
    if (this.head === null) {
      return null;
    }

    const removed = this.head;

    this.head = removed.next;

    if (this.head === null) {
      this.tail = null;
    } else {
      this.head.prev = null;
    }

    removed.next = null;
    removed.prev = null;

    this.length--;

    return removed.data;
  }

  removeLast(): T | null {
    if (this.tail === null) {
      return null;
    }

    const removed = this.tail;

    this.tail = removed.prev;

    if (this.tail === null) {
      this.head = null;
    } else {
      this.tail.next = null;
    }

    removed.prev = null;
    removed.next = null;

    this.length--;

    return removed.data;
  }

  toArray(): T[] {
    const result: T[] = [];
    let current = this.head;

    while (current !== null) {
      result.push(current.data);
      current = current.next;
    }

    return result;
  }

  toReverseArray(): T[] {
    const result: T[] = [];
    let current = this.tail;

    while (current !== null) {
      result.push(current.data);
      current = current.prev;
    }

    return result;
  }
}

const numbers = new DoublyLinkedList<number>();

numbers.append(10);
numbers.append(20);
numbers.prepend(5);

console.log(numbers.toArray());        // [5, 10, 20]
console.log(numbers.toReverseArray()); // [20, 10, 5]

console.log(numbers.removeFirst()); // 5
console.log(numbers.removeLast());  // 20

console.log(numbers.toArray()); // [10]
```

This implementation maintains the head, tail, and length while supporting traversal in both directions.

# 🗁 Forward Traversal

Forward traversal starts at the head and follows each node's `next` reference.

```typescript
function traverseForward<T>(
  head: DoublyNode<T> | null
): void {
  let current = head;

  while (current !== null) {
    console.log(current.data);
    current = current.next;
  }
}
```

Example:

```text
10 -> 20 -> 30 -> 40
```

Output:

```text
10
20
30
40
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Backward Traversal

Backward traversal starts at the tail and follows each node's `prev` reference.

```typescript
function traverseBackward<T>(
  tail: DoublyNode<T> | null
): void {
  let current = tail;

  while (current !== null) {
    console.log(current.data);
    current = current.prev;
  }
}
```

Example:

```text
40 -> 30 -> 20 -> 10
```

Output:

```text
40
30
20
10
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

Backward traversal is not directly possible in a conventional singly linked list without additional references or another traversal strategy.

# 🗁 Accessing a Node by Index

A doubly linked list can locate a node by traversing from either end.

If the requested index is closer to the head, traversal starts from the head.

If it is closer to the tail, traversal starts from the tail.

This can reduce the number of nodes visited in practice, although the worst-case time complexity remains O(n).

```typescript
function getAt<T>(
  head: DoublyNode<T> | null,
  tail: DoublyNode<T> | null,
  length: number,
  index: number
): DoublyNode<T> | null {
  if (index < 0 || index >= length) {
    return null;
  }

  if (index <= length / 2) {
    let current = head;

    for (let i = 0; i < index; i++) {
      current = current!.next;
    }

    return current;
  }

  let current = tail;

  for (let i = length - 1; i > index; i--) {
    current = current!.prev;
  }

  return current;
}
```

**Complexity:**

* Best case: O(1).
* Worst case: O(n).
* Auxiliary space: O(1).

# 🗁 Insertion at the Beginning

Insertion at the beginning creates a new node and connects it before the current head.

Before:

```text
null <- 10 <-> 20 <-> 30 -> null
```

After inserting `5`:

```text
null <- 5 <-> 10 <-> 20 <-> 30 -> null
```

Implementation:

```typescript
function prepend<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  },
  data: T
): void {
  const node = new DoublyNode(data);

  if (state.head === null) {
    state.head = node;
    state.tail = node;
    return;
  }

  node.next = state.head;
  state.head.prev = node;
  state.head = node;
}
```

The operation updates both the new node's `next` reference and the previous head's `prev` reference.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion at the End

When a tail reference is maintained, insertion at the end takes O(1) time.

Before:

```text
null <- 10 <-> 20 <-> 30 -> null
```

After inserting `40`:

```text
null <- 10 <-> 20 <-> 30 <-> 40 -> null
```

Implementation:

```typescript
function append<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  },
  data: T
): void {
  const node = new DoublyNode(data);

  if (state.tail === null) {
    state.head = node;
    state.tail = node;
    return;
  }

  node.prev = state.tail;
  state.tail.next = node;
  state.tail = node;
}
```

The new node references the previous tail, while the previous tail references the new node.

**Complexity:**

* Time: O(1) with a tail reference.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion Before a Known Node

A doubly linked list can insert a node before an existing node without searching for its predecessor.

This is possible because every node already maintains a `prev` reference.

Suppose the list is:

```text
10 <-> 30 <-> 40
```

Insert `20` before `30`:

```text
10 <-> 20 <-> 30 <-> 40
```

Implementation:

```typescript
function insertBefore<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  },
  target: DoublyNode<T>,
  data: T
): DoublyNode<T> {
  const node = new DoublyNode(data);
  const previous = target.prev;

  node.next = target;
  node.prev = previous;

  target.prev = node;

  if (previous === null) {
    state.head = node;
  } else {
    previous.next = node;
  }

  return node;
}
```

The implementation handles insertion before the head by updating the head reference.

**Complexity:**

* Time: O(1), when the target node is known.
* Auxiliary space: O(1), excluding the new node.

The target must belong to the list. A production implementation should validate list membership when accepting arbitrary external node references.

# 🗁 Insertion After a Known Node

Insertion after a known node updates four possible connections:

* New node's `prev`.
* New node's `next`.
* Target node's `next`.
* Successor node's `prev`, if a successor exists.

```typescript
function insertAfter<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  },
  target: DoublyNode<T>,
  data: T
): DoublyNode<T> {
  const node = new DoublyNode(data);
  const successor = target.next;

  node.prev = target;
  node.next = successor;

  target.next = node;

  if (successor === null) {
    state.tail = node;
  } else {
    successor.prev = node;
  }

  return node;
}
```

**Complexity:**

* Time: O(1), when the target node is known.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Deletion of a Known Node

One of the major advantages of a doubly linked list is that a known node can be removed in O(1) time.

Unlike a singly linked list, the predecessor is directly available through `prev`.

Consider:

```text
10 <-> 20 <-> 30 <-> 40
```

Delete the node containing `30`:

```text
10 <-> 20 <-> 40
```

Implementation:

```typescript
function removeNode<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  },
  target: DoublyNode<T>
): T {
  const previous = target.prev;
  const next = target.next;

  if (previous === null) {
    state.head = next;
  } else {
    previous.next = next;
  }

  if (next === null) {
    state.tail = previous;
  } else {
    next.prev = previous;
  }

  target.prev = null;
  target.next = null;

  return target.data;
}
```

The operation handles:

* Removing the head.
* Removing a middle node.
* Removing the tail.
* Removing the only node.

This function assumes that `target` belongs to the supplied list. A complete class implementation should enforce that condition.

**Complexity:**

* Time: O(1), when the target node reference is already known.
* Auxiliary space: O(1).

Finding the target by value first still requires O(n) time.

# 🗁 Deletion from the Beginning

Removing the first node means moving the head to the next node and clearing its previous reference.

```typescript
function removeFirst<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  }
): T | null {
  if (state.head === null) {
    return null;
  }

  const removed = state.head;

  state.head = removed.next;

  if (state.head === null) {
    state.tail = null;
  } else {
    state.head.prev = null;
  }

  removed.next = null;
  removed.prev = null;

  return removed.data;
}
```

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Deletion from the End

Removing the final node means moving the tail to its previous node and clearing the new tail's `next` reference.

```typescript
function removeLast<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  }
): T | null {
  if (state.tail === null) {
    return null;
  }

  const removed = state.tail;

  state.tail = removed.prev;

  if (state.tail === null) {
    state.head = null;
  } else {
    state.tail.next = null;
  }

  removed.prev = null;
  removed.next = null;

  return removed.data;
}
```

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

This is more efficient than deleting the tail of a singly linked list because the predecessor is directly accessible.

# 🗁 Searching by Value

Searching starts from the head and follows the `next` references until a matching value is found or the list ends.

```typescript
function search<T>(
  head: DoublyNode<T> | null,
  target: T
): DoublyNode<T> | null {
  let current = head;

  while (current !== null) {
    if (current.data === target) {
      return current;
    }

    current = current.next;
  }

  return null;
}
```

**Complexity:**

* Best case: O(1).
* Worst case: O(n).
* Auxiliary space: O(1).

Backward traversal can also be used when the tail is available, but the worst-case complexity remains O(n).

# 🗁 Reversing a Doubly Linked List

Reversing a doubly linked list requires swapping the `prev` and `next` references of every node.

After swapping the references, the original head becomes the tail, and the original tail becomes the head.

Before:

```text
null <- 10 <-> 20 <-> 30 -> null
```

After:

```text
null <- 30 <-> 20 <-> 10 -> null
```

Implementation:

```typescript
function reverse<T>(
  state: {
    head: DoublyNode<T> | null;
    tail: DoublyNode<T> | null;
  }
): void {
  let current = state.head;

  while (current !== null) {
    const originalNext = current.next;

    current.next = current.prev;
    current.prev = originalNext;

    current = originalNext;
  }

  const oldHead = state.head;

  state.head = state.tail;
  state.tail = oldHead;
}
```

The algorithm stores the original `next` reference before swapping connections so that traversal can continue in the original forward direction.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Doubly Linked List Invariants

A valid doubly linked list must maintain consistent connections.

Important invariants include:

* An empty list has `head = null` and `tail = null`.
* A non-empty list has valid head and tail references.
* `head.prev` must be `null`.
* `tail.next` must be `null`.
* If `A.next = B`, then `B.prev = A`.
* If `B.prev = A`, then `A.next = B`.
* The number of nodes reachable from the head must equal the stored length.
* When exactly one node exists, head and tail reference the same node.

These conditions must remain true after every insertion, deletion, and reversal operation.

# 🗁 Singly Linked List vs Doubly Linked List

| Feature | Singly Linked List | Doubly Linked List |
|---|---|---|
| Node references | One | Two |
| Forward traversal | Yes | Yes |
| Backward traversal | No | Yes |
| Memory overhead | Lower | Higher |
| Insert at beginning | O(1) | O(1) |
| Insert at end with tail | O(1) | O(1) |
| Delete beginning | O(1) | O(1) |
| Delete end with tail | O(n) | O(1) |
| Delete known node | Requires predecessor | O(1) |
| Reverse | O(n) | O(n) |

A doubly linked list provides more flexible navigation and deletion, but it requires additional memory and more reference updates.

# 🗁 Advantages of Doubly Linked Lists

* Supports forward and backward traversal.
* Allows O(1) deletion of a known node.
* Allows O(1) insertion before or after a known node.
* Supports efficient insertion and deletion at both ends when head and tail are maintained.
* Useful for navigation and bidirectional iteration.

# 🗁 Disadvantages of Doubly Linked Lists

* Requires additional memory for the `prev` reference.
* Insertion and deletion require more reference updates.
* Incorrect updates can break the bidirectional connections.
* Searching and index-based access still require O(n) time.
* Object references and node allocations can introduce overhead compared with arrays.

# 🗁 Common Use Cases

**Browser navigation**

A doubly linked structure can represent previous and next navigation states.

**Undo and redo systems**

Each state can reference its previous and next state, allowing movement in either direction.

**LRU cache**

A doubly linked list combined with a hash map can support O(1) lookup, removal, and movement of known entries.

**Music playlists**

A playlist can allow users to move to the previous or next track.

**Deque implementation**

A doubly linked list with head and tail references can support efficient insertion and deletion at both ends.

**Bidirectional iterators**

Some data structures use doubly linked nodes to support movement in both directions.

# 🗁 Complexity Summary

Let `n` represent the number of nodes.

| Operation | Time Complexity |
|---|---:|
| Access head | O(1) |
| Access tail | O(1) |
| Forward traversal | O(n) |
| Backward traversal | O(n) |
| Search by value | O(n) |
| Access by index | O(n) |
| Prepend | O(1) |
| Append | O(1) |
| Insert before known node | O(1) |
| Insert after known node | O(1) |
| Remove first | O(1) |
| Remove last | O(1) |
| Remove known node | O(1) |
| Reverse | O(n) |

The O(1) insertion and deletion costs for known nodes assume the node belongs to the list and its reference is already available. Searching for that node may require O(n) time.

# 🗁 Common Mistakes

**Updating only one direction**

Changing `A.next` without updating `B.prev` creates inconsistent connections.

**Forgetting head and tail updates**

Removing the first or last node requires updating the corresponding boundary reference.

**Incorrect handling of a single-node list**

After removing the only node, both head and tail must become `null`.

**Losing references during insertion**

Store the existing successor or predecessor before overwriting references.

**Assuming search is O(1)**

Two-way traversal does not provide direct access by value or index.

**Deleting an unrelated node**

A node reference should be validated before allowing external callers to remove it from a list.

# 🗁 Practice Exercises

* Implement a generic `DoublyNode<T>` class.
* Implement a doubly linked list with head, tail, and length.
* Implement forward traversal.
* Implement backward traversal.
* Implement `prepend()` and `append()`.
* Implement `insertBefore()` and `insertAfter()`.
* Implement `removeFirst()` and `removeLast()`.
* Implement deletion of a known node.
* Implement search by value.
* Implement reversal without creating new nodes.
* Write tests for empty, single-node, and multi-node lists.
* Verify that every forward connection has a matching backward connection.
* Compare the deletion complexity of singly and doubly linked lists.
