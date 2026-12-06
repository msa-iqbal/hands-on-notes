# Singly Linked List

A **singly linked list** is a linear data structure in which each node stores a value and a reference to the next node.

Each node connects to at most one following node, creating a forward-only sequence that begins at the head and ends when a node's `next` reference becomes `null`.

Singly linked lists support efficient insertion and deletion at the beginning. They can also support efficient insertion at the end when a tail reference is maintained.

# 🗁 Structure of a Singly Linked List

A singly linked list consists of nodes with two components:

* **Data:** The value stored in the node.
* **Next:** A reference to the next node or `null`.

Consider the following list:

```text
Head
 |
 v
+------+-------+    +------+-------+    +------+------+
|  10  |   o------->|  20  |   o------->|  30  | null |
+------+-------+    +------+-------+    +------+------+
                                          ^
                                          |
                                         Tail
```

The logical sequence is:

```text
10 -> 20 -> 30 -> null
```

The first node is accessible through `head`, while the final node is accessible through `tail`.

The final node's `next` reference is always `null` in a conventional non-circular singly linked list.

# 🗁 Node Implementation

A generic node class allows a singly linked list to store values of different types.

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}

const first = new ListNode<number>(10);
const second = new ListNode<number>(20);
const third = new ListNode<number>(30);

first.next = second;
second.next = third;

console.log(first.data);        // 10
console.log(first.next?.data);  // 20
console.log(second.next?.data); // 30
console.log(third.next);        // null
```

The `next` property uses `ListNode<T> | null` because a node can either reference another node of the same type or terminate the list.

# 🗁 Singly Linked List Class

A complete singly linked list implementation typically maintains:

* `head`: Reference to the first node.
* `tail`: Reference to the final node.
* `length`: Number of nodes.

The following implementation provides common operations.

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}

class SinglyLinkedList<T> {
  private head: ListNode<T> | null = null;
  private tail: ListNode<T> | null = null;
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
    const node = new ListNode(data);

    node.next = this.head;
    this.head = node;

    if (this.tail === null) {
      this.tail = node;
    }

    this.length++;
  }

  append(data: T): void {
    const node = new ListNode(data);

    if (this.tail === null) {
      this.head = node;
      this.tail = node;
    } else {
      this.tail.next = node;
      this.tail = node;
    }

    this.length++;
  }

  getAt(index: number): T | null {
    if (index < 0 || index >= this.length) {
      return null;
    }

    let current = this.head;

    for (let i = 0; i < index; i++) {
      current = current!.next;
    }

    return current!.data;
  }

  contains(data: T): boolean {
    let current = this.head;

    while (current !== null) {
      if (current.data === data) {
        return true;
      }

      current = current.next;
    }

    return false;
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
}

const numbers = new SinglyLinkedList<number>();

numbers.append(10);
numbers.append(20);
numbers.prepend(5);

console.log(numbers.toArray()); // [5, 10, 20]
console.log(numbers.getAt(1));  // 10
console.log(numbers.contains(20)); // true
```

The implementation uses TypeScript generics so that the list preserves the type of its elements.

# 🗁 Traversing a Singly Linked List

Traversal means visiting every node from the head to the end of the list.

The traversal process follows each node's `next` reference until it reaches `null`.

```typescript
function traverse<T>(
  head: ListNode<T> | null
): void {
  let current = head;

  while (current !== null) {
    console.log(current.data);
    current = current.next;
  }
}
```

Example:

```typescript
const first = new ListNode<number>(10);
const second = new ListNode<number>(20);
const third = new ListNode<number>(30);

first.next = second;
second.next = third;

traverse(first);
```

Output:

```text
10
20
30
```

Traversal visualization:

```mermaid
flowchart TD
    A["Start: current = head"] --> B{"current is null?"}
    B -->|Yes| C["Stop"]
    B -->|No| D["Process current.data"]
    D --> E["current = current.next"]
    E --> B
```

**Complexity:**

* Time: O(n), because every node may be visited.
* Auxiliary space: O(1), because only a constant number of references are used.

# 🗁 Accessing a Node by Index

Unlike arrays, singly linked lists do not support direct access by index.

To access a node at a specific position, traversal must begin at the head.

Example:

```typescript
function getAt<T>(
  head: ListNode<T> | null,
  index: number
): ListNode<T> | null {
  if (index < 0) {
    return null;
  }

  let current = head;
  let position = 0;

  while (current !== null) {
    if (position === index) {
      return current;
    }

    current = current.next;
    position++;
  }

  return null;
}
```

Usage:

```typescript
const node = getAt(first, 1);

console.log(node?.data); // 20
```

**Complexity:**

* Best case: O(1), when accessing the first node.
* Worst case: O(n), when accessing the last node or an invalid position beyond the list.
* Auxiliary space: O(1).

# 🗁 Searching for a Value

Searching checks whether a node contains a particular value.

Because nodes are connected sequentially, a search generally starts at the head.

```typescript
function search<T>(
  head: ListNode<T> | null,
  target: T
): ListNode<T> | null {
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

Example:

```typescript
const result = search(first, 20);

console.log(result?.data); // 20
```

**Complexity:**

* Best case: O(1), when the target is the first node.
* Worst case: O(n), when the target is at the end or absent.
* Auxiliary space: O(1).

# 🗁 Insertion at the Beginning

Insertion at the beginning creates a new node and connects it to the existing head.

The new node becomes the head.

Before:

```text
Head
 |
 v
10 -> 20 -> 30 -> null
```

After inserting `5`:

```text
Head
 |
 v
5 -> 10 -> 20 -> 30 -> null
```

Implementation:

```typescript
function prepend<T>(
  head: ListNode<T> | null,
  data: T
): ListNode<T> {
  const node = new ListNode(data);

  node.next = head;

  return node;
}
```

Usage:

```typescript
let head: ListNode<number> | null =
  new ListNode(10);

head = prepend(head, 5);
```

If a linked list also maintains a tail reference, the tail must be updated when inserting into an empty list.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1), excluding the newly allocated node.

# 🗁 Insertion at the End

Insertion at the end adds a new node after the current final node.

When a tail reference is maintained, the operation takes O(1) time.

Before:

```text
10 -> 20 -> 30 -> null
```

After inserting `40`:

```text
10 -> 20 -> 30 -> 40 -> null
```

Implementation using head and tail references:

```typescript
function append<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
  },
  data: T
): void {
  const node = new ListNode(data);

  if (state.tail === null) {
    state.head = node;
    state.tail = node;
    return;
  }

  state.tail.next = node;
  state.tail = node;
}
```

Usage:

```typescript
const state = {
  head: new ListNode(10),
  tail: null as ListNode<number> | null
};

state.tail = state.head;

append(state, 20);
append(state, 30);
```

When no tail reference is maintained, insertion at the end requires traversal and takes O(n) time.

**Complexity:**

* With a tail reference: O(1).
* Without a tail reference: O(n).
* Auxiliary space: O(1), excluding the newly allocated node.

# 🗁 Insertion After a Known Node

When a reference to the target node is already available, insertion after that node takes O(1) time.

Suppose the list is:

```text
10 -> 20 -> 30 -> null
```

Insert `25` after the node containing `20`.

The reference updates are:

1. Make the new node point to the target node's original successor.
2. Make the target node point to the new node.

Implementation:

```typescript
function insertAfter<T>(
  target: ListNode<T>,
  data: T
): ListNode<T> {
  const node = new ListNode(data);

  node.next = target.next;
  target.next = node;

  return node;
}
```

Usage:

```typescript
const second = first.next!;

insertAfter(second, 25);
```

Result:

```text
10 -> 20 -> 25 -> 30 -> null
```

If the linked list maintains a tail reference, inserting after the current tail must also update the tail.

**Complexity:**

* Time: O(1), when the target node reference is already known.
* Auxiliary space: O(1), excluding the newly allocated node.

Finding the target node by value first may require O(n) time.

# 🗁 Deletion from the Beginning

Deleting the first node means moving the head reference to the second node.

Before:

```text
Head
 |
 v
10 -> 20 -> 30 -> null
```

After deleting `10`:

```text
Head
 |
 v
20 -> 30 -> null
```

Implementation:

```typescript
function removeFirst<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  if (head === null) {
    return null;
  }

  return head.next;
}
```

When maintaining both head and tail, deleting the only node must also set the tail to `null`.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Deletion from the End

Deleting the final node of a singly linked list requires finding its predecessor.

The predecessor is the node immediately before the tail.

Before:

```text
10 -> 20 -> 30 -> null
```

After deleting `30`:

```text
10 -> 20 -> null
```

Implementation:

```typescript
function removeLast<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
  }
): void {
  if (state.head === null) {
    return;
  }

  if (state.head === state.tail) {
    state.head = null;
    state.tail = null;
    return;
  }

  let current = state.head;

  while (current.next !== state.tail) {
    current = current.next!;
  }

  current.next = null;
  state.tail = current;
}
```

The operation handles three cases:

* Empty list: Nothing to remove.
* Single-node list: Both head and tail become `null`.
* Multiple-node list: Find the predecessor, disconnect the old tail, and update the tail reference.

**Complexity:**

* Time: O(n), because the predecessor must be located.
* Auxiliary space: O(1).

Maintaining a tail reference does not make deletion of the tail O(1) in a singly linked list because there is no backward reference to its predecessor.

# 🗁 Deletion After a Known Node

When the predecessor node is already known, its successor can be removed in O(1) time.

Before:

```text
10 -> 20 -> 30 -> 40 -> null
```

Delete the node after `20`:

```text
10 -> 20 -> 40 -> null
```

Implementation:

```typescript
function removeAfter<T>(
  predecessor: ListNode<T>
): T | null {
  const target = predecessor.next;

  if (target === null) {
    return null;
  }

  predecessor.next = target.next;

  target.next = null;

  return target.data;
}
```

If the removed node was the tail, a list maintaining a tail reference must update its tail to the predecessor.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Deletion by Value

Deletion by value searches for the first node containing the requested value and removes it.

The predecessor must be tracked because a singly linked node does not contain a reference to its previous node.

Implementation:

```typescript
function removeValue<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
  },
  target: T
): boolean {
  let current = state.head;
  let previous: ListNode<T> | null = null;

  while (current !== null) {
    if (current.data === target) {
      if (previous === null) {
        state.head = current.next;
      } else {
        previous.next = current.next;
      }

      if (current === state.tail) {
        state.tail = previous;
      }

      current.next = null;

      return true;
    }

    previous = current;
    current = current.next;
  }

  return false;
}
```

The implementation handles deletion of:

* The head node.
* A middle node.
* The tail node.
* The only node.

It returns `true` when a matching node is removed and `false` when the value is not found.

**Complexity:**

* Best case: O(1), when the first node matches.
* Worst case: O(n).
* Auxiliary space: O(1).

# 🗁 Insertion and Deletion Reference Updates

The most important part of singly linked-list operations is maintaining the correct connections.

Insertion after a node:

```mermaid
flowchart TD
    A["Before insertion"] --> B["Target points to successor"]
    B --> C["Create new node"]
    C --> D["New node points to successor"]
    D --> E["Target points to new node"]
    E --> F["Insertion complete"]
```

Deletion after a node:

```mermaid
flowchart TD
    A["Before deletion"] --> B["Find predecessor"]
    B --> C["Identify target node"]
    C --> D["Predecessor points to target.next"]
    D --> E["Disconnect target"]
    E --> F["Deletion complete"]
```

These operations do not require shifting elements. They modify references instead.

# 🗁 Reversing a Singly Linked List

Reversing a singly linked list changes the direction of every connection.

For example:

Before:

```text
10 -> 20 -> 30 -> null
```

After:

```text
30 -> 20 -> 10 -> null
```

The standard iterative reversal algorithm uses three references:

* `previous`: The node that should follow the current node after reversal.
* `current`: The node currently being processed.
* `next`: Temporarily stores the original successor.

```typescript
function reverse<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  let previous: ListNode<T> | null = null;
  let current = head;

  while (current !== null) {
    const next = current.next;

    current.next = previous;
    previous = current;
    current = next;
  }

  return previous;
}
```

The original head becomes the tail, and the original tail becomes the new head.

If the list maintains both head and tail references, they must be updated after reversal.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Detecting a Cycle

A normal singly linked list terminates when traversal reaches `null`.

However, an incorrect reference assignment or an intentionally circular structure can create a cycle.

A cycle occurs when following `next` references eventually returns to a previously visited node.

Example:

```text
10 -> 20 -> 30
      ^     |
      |_____|
```

Floyd's cycle detection algorithm uses two references:

* Slow pointer: Moves one node at a time.
* Fast pointer: Moves two nodes at a time.

```typescript
function hasCycle<T>(
  head: ListNode<T> | null
): boolean {
  let slow = head;
  let fast = head;

  while (
    fast !== null &&
    fast.next !== null
  ) {
    slow = slow!.next;
    fast = fast.next.next;

    if (slow === fast) {
      return true;
    }
  }

  return false;
}
```

If the pointers meet, a cycle exists. If the fast pointer reaches `null`, the list is acyclic.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Singly Linked List Complexity Summary

Let `n` represent the number of nodes.

| Operation | Time Complexity |
|---|---:|
| Access head | O(1) |
| Access tail with tail reference | O(1) |
| Access by index | O(n) |
| Search by value | O(n) |
| Traversal | O(n) |
| Prepend | O(1) |
| Append with tail reference | O(1) |
| Append without tail reference | O(n) |
| Insert after known node | O(1) |
| Remove first | O(1) |
| Remove last | O(n) |
| Remove after known predecessor | O(1) |
| Remove by value | O(n) |
| Reverse | O(n) |
| Detect cycle | O(n) |

The auxiliary space for the iterative traversal, search, insertion, deletion, reversal, and cycle-detection algorithms shown above is O(1), excluding newly allocated nodes and returned output collections.

# 🗁 Edge Cases

A robust singly linked list implementation must handle the following situations:

**Empty list**

```text
head = null
tail = null
length = 0
```

Operations must not attempt to access properties of a nonexistent node.

**Single-node list**

```text
head
 |
 v
10 -> null
 ^
 |
tail
```

The head and tail reference the same node.

Deleting this node must set both references to `null`.

**Insertion into an empty list**

The inserted node becomes both the head and tail.

**Deletion of the head**

The head must move to the next node.

**Deletion of the tail**

The predecessor must become the new tail, and its `next` reference must become `null`.

**Invalid index**

Negative indexes and indexes greater than or equal to the list length should be rejected or return a clearly defined result.

**Duplicate values**

A value-based deletion method must define whether it removes the first matching node or all matching nodes.

# 🗁 Best Practices

* Use generic node types to preserve type safety.
* Maintain a tail reference when frequent end insertion is required.
* Track the list length if constant-time size access is important.
* Handle empty and single-node lists explicitly.
* Update head and tail references together when necessary.
* Preserve the original successor before changing a node's `next` reference.
* Disconnect removed nodes when appropriate to avoid retaining unnecessary references.
* Avoid assuming that a tail reference makes tail deletion O(1).
* Keep operations responsible for maintaining all list invariants.

# 🗁 Key Takeaways

* A singly linked list stores nodes connected through forward references.
* Every node contains data and a `next` reference.
* The head identifies the first node.
* The tail identifies the last node when maintained.
* Traversal and index-based access require O(n) time.
* Insertion at the beginning takes O(1) time.
* Insertion at the end takes O(1) time with a maintained tail reference.
* Deleting the final node requires O(n) time.
* Insertion after a known node and deletion after a known predecessor take O(1) time.
* Correct reference updates are essential for maintaining the list structure.

# 🗁 Practice Exercises

* Implement a generic singly linked list in TypeScript.
* Implement `prepend()` and `append()`.
* Implement `getAt(index)` with invalid-index handling.
* Implement `search(value)` and return the matching node.
* Implement `removeFirst()` and `removeLast()`.
* Implement `insertAfter(node, value)`.
* Implement `removeAfter(node)`.
* Implement `removeValue(value)` that removes only the first matching node.
* Implement an iterative list reversal.
* Implement cycle detection using slow and fast pointers.
* Write tests for empty, single-node, and multi-node lists.
* Analyze the time and auxiliary-space complexity of every operation.
