# Linked List Insertion and Deletion

Insertion and deletion are fundamental linked-list operations. They modify the structure by creating or removing nodes and updating references between existing nodes.

Unlike arrays, linked lists generally do not require shifting elements when inserting or deleting nodes. Instead, they change the connections between nodes.

The efficiency of these operations depends on the linked-list type and whether the required node references are already available.

# 🗁 Understanding Insertion

**Insertion** is the operation of adding a new node to a linked list.

A new node can be inserted:

* At the beginning.
* At the end.
* At a specific index.
* Before an existing node.
* After an existing node.

The operation involves creating a node and updating the necessary references without breaking the existing sequence.

# 🗁 Understanding Deletion

**Deletion** is the operation of removing an existing node from a linked list.

A node can be deleted:

* From the beginning.
* From the end.
* At a specific index.
* By value.
* Using a known node reference.

Deletion generally involves reconnecting the neighboring nodes so that the remaining list stays valid.

# 🗁 Insertion in a Singly Linked List

A singly linked-list node contains:

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}
```

Each node has a reference to its successor but not its predecessor.

This means insertion is straightforward when the position or predecessor node is already known.

# 🗁 Insertion at the Beginning

Insertion at the beginning makes the new node the head.

Before:

```text
Head
 |
 v
10 -> 20 -> 30 -> null
```

Insert `5`:

```text
Head
 |
 v
5 -> 10 -> 20 -> 30 -> null
```

Implementation:

```typescript
function insertAtBeginning<T>(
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

head = insertAtBeginning(head, 5);
```

The operation performs two steps:

1. Create a new node.
2. Connect its `next` reference to the previous head.

The returned node becomes the new head.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1), excluding the newly allocated node.

# 🗁 Insertion at the End

Insertion at the end adds a new node after the current tail.

If only the head reference is available, traversal is required to locate the final node.

```typescript
function insertAtEnd<T>(
  head: ListNode<T> | null,
  data: T
): ListNode<T> {
  const node = new ListNode(data);

  if (head === null) {
    return node;
  }

  let current = head;

  while (current.next !== null) {
    current = current.next;
  }

  current.next = node;

  return head;
}
```

Example:

```text
Before:

10 -> 20 -> 30 -> null

After:

10 -> 20 -> 30 -> 40 -> null
```

**Complexity:**

* Time: O(n) without a tail reference.
* Auxiliary space: O(1), excluding the new node.

When a tail reference is maintained, insertion at the end takes O(1) time.

```typescript
function appendWithTail<T>(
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

# 🗁 Insertion at a Specific Index

Insertion at an index places a new node at a specified zero-based position.

For example, inserting `25` at index `2`:

```text
Before:

10 -> 20 -> 30 -> 40 -> null

After:

10 -> 20 -> 25 -> 30 -> 40 -> null
```

The operation requires finding the node immediately before the insertion position.

```typescript
function insertAt<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
    length: number;
  },
  index: number,
  data: T
): boolean {
  if (index < 0 || index > state.length) {
    return false;
  }

  const node = new ListNode(data);

  if (index === 0) {
    node.next = state.head;
    state.head = node;

    if (state.tail === null) {
      state.tail = node;
    }

    state.length++;
    return true;
  }

  let previous = state.head!;

  for (let i = 0; i < index - 1; i++) {
    previous = previous.next!;
  }

  node.next = previous.next;
  previous.next = node;

  if (node.next === null) {
    state.tail = node;
  }

  state.length++;

  return true;
}
```

The implementation supports insertion at:

* Index `0`: Beginning.
* An index between existing nodes: Middle.
* Index `length`: End.

An index greater than `length` or less than zero is rejected.

**Complexity:**

* Best case: O(1), at the beginning.
* Worst case: O(n).
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion After a Known Node

When the target node is already known, insertion after it requires only reference updates.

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

The sequence of updates is important:

1. Preserve the target's original successor in the new node.
2. Connect the target to the new node.

This prevents losing the remaining list.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1), excluding the new node.

If the target is the tail, a list maintaining a tail reference must update its tail to the new node.

# 🗁 Insertion in a Doubly Linked List

A doubly linked-list node contains both `prev` and `next` references.

```typescript
class DoublyNode<T> {
  public prev: DoublyNode<T> | null = null;
  public next: DoublyNode<T> | null = null;

  constructor(public data: T) {}
}
```

Insertion requires maintaining both directions of the connection.

For two adjacent nodes, the following relationship must hold:

```text
A.next = B
B.prev = A
```

# 🗁 Insertion Before a Known Node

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
  target: DoublyNode<T>,
  data: T
): DoublyNode<T> {
  const node = new DoublyNode(data);
  const previous = target.prev;

  node.next = target;
  node.prev = previous;

  target.prev = node;

  if (previous !== null) {
    previous.next = node;
  }

  return node;
}
```

If the target is the head, the caller must update the list's head reference to the newly created node.

**Complexity:**

* Time: O(1), when the target reference is known.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion After a Known Node

Insertion after a known node updates the target, successor, and new node.

```typescript
function insertAfterDoubly<T>(
  target: DoublyNode<T>,
  data: T
): DoublyNode<T> {
  const node = new DoublyNode(data);
  const successor = target.next;

  node.prev = target;
  node.next = successor;

  target.next = node;

  if (successor !== null) {
    successor.prev = node;
  }

  return node;
}
```

If the target is the tail, the list's tail reference must be updated.

**Complexity:**

* Time: O(1), when the target reference is known.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Deletion from the Beginning

Deleting the first node removes the current head and moves the head to the next node.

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
function deleteBeginning<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
    length: number;
  }
): T | null {
  if (state.head === null) {
    return null;
  }

  const removed = state.head;

  state.head = removed.next;

  if (state.head === null) {
    state.tail = null;
  }

  removed.next = null;
  state.length--;

  return removed.data;
}
```

The implementation also handles deletion of the only node.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Deletion from the End

Deleting the final node of a singly linked list requires finding its predecessor.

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
function deleteEnd<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
    length: number;
  }
): T | null {
  if (state.head === null) {
    return null;
  }

  const removed = state.tail!;

  if (state.head === state.tail) {
    state.head = null;
    state.tail = null;
  } else {
    let current = state.head;

    while (current.next !== state.tail) {
      current = current.next!;
    }

    current.next = null;
    state.tail = current;
  }

  removed.next = null;
  state.length--;

  return removed.data;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

Even with a tail reference, the predecessor must be found because a singly linked list cannot move backward.

# 🗁 Deletion at a Specific Index

Deletion at an index removes the node occupying a zero-based position.

For example, deleting index `2`:

```text
Before:

10 -> 20 -> 30 -> 40 -> null

After:

10 -> 20 -> 40 -> null
```

Implementation:

```typescript
function deleteAt<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
    length: number;
  },
  index: number
): T | null {
  if (index < 0 || index >= state.length) {
    return null;
  }

  if (index === 0) {
    const removed = state.head!;

    state.head = removed.next;

    if (state.head === null) {
      state.tail = null;
    }

    removed.next = null;
    state.length--;

    return removed.data;
  }

  let previous = state.head!;

  for (let i = 0; i < index - 1; i++) {
    previous = previous.next!;
  }

  const removed = previous.next!;

  previous.next = removed.next;

  if (removed === state.tail) {
    state.tail = previous;
  }

  removed.next = null;
  state.length--;

  return removed.data;
}
```

This implementation handles deletion from the beginning, middle, and end.

**Complexity:**

* Best case: O(1), when deleting index `0`.
* Worst case: O(n).
* Auxiliary space: O(1).

# 🗁 Deletion by Value

Deletion by value searches for the first node containing a specified value.

The algorithm tracks:

* `current`: The node being examined.
* `previous`: The node immediately before the current node.

```typescript
function deleteByValue<T>(
  state: {
    head: ListNode<T> | null;
    tail: ListNode<T> | null;
    length: number;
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
      state.length--;

      return true;
    }

    previous = current;
    current = current.next;
  }

  return false;
}
```

The method removes only the first matching node.

If duplicate values exist, subsequent matching nodes remain in the list.

**Complexity:**

* Best case: O(1).
* Worst case: O(n).
* Auxiliary space: O(1).

# 🗁 Deletion Using a Known Node Reference

A singly linked list normally needs the predecessor to remove a node safely.

Given a reference to the node itself, there is a special technique for deleting a non-tail node:

1. Copy the successor's data into the current node.
2. Skip the successor.
3. Disconnect the successor.

```typescript
function deleteKnownNonTail<T>(
  node: ListNode<T>
): boolean {
  if (node.next === null) {
    return false;
  }

  const successor = node.next;

  node.data = successor.data;
  node.next = successor.next;

  successor.next = null;

  return true;
}
```

This does not physically remove the exact node object passed to the function. Instead, it replaces that node's value with its successor's value and removes the successor node.

It is not suitable when:

* The target is the tail.
* Node identity must remain unchanged.
* External code depends on the successor node's identity.
* The operation must preserve strict node identity semantics.

The technique is useful for understanding why ordinary singly linked-list deletion needs a predecessor.

# 🗁 Deletion in a Doubly Linked List

A doubly linked list can delete a known node directly because each node contains a reference to its predecessor and successor.

Consider:

```text
10 <-> 20 <-> 30 <-> 40
```

Delete `30`:

```text
10 <-> 20 <-> 40
```

Implementation:

```typescript
function deleteKnownNode<T>(
  node: DoublyNode<T>
): T {
  const previous = node.prev;
  const next = node.next;

  if (previous !== null) {
    previous.next = next;
  }

  if (next !== null) {
    next.prev = previous;
  }

  node.prev = null;
  node.next = null;

  return node.data;
}
```

A complete list implementation must also update its head and tail when deleting a boundary node.

**Complexity:**

* Time: O(1), when the node is known.
* Auxiliary space: O(1).

# 🗁 Deletion in a Circular Linked List

A circular singly linked list requires special handling because the tail must always point to the head.

Consider:

```text
10 -> 20 -> 30
^           |
|___________|
```

After deleting the head:

```text
20 -> 30
^     |
|_____|
```

Implementation:

```typescript
function deleteCircularHead<T>(
  state: {
    head: CircularNode<T> | null;
    tail: CircularNode<T> | null;
  }
): T | null {
  if (state.head === null) {
    return null;
  }

  const removed = state.head;

  if (state.head === state.tail) {
    state.head = null;
    state.tail = null;
  } else {
    state.head = removed.next;
    state.tail!.next = state.head;
  }

  removed.next = null;

  return removed.data;
}
```

The operation must preserve:

```typescript
state.tail.next === state.head;
```

For an empty list, both references must be `null`.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Reference Update Patterns

Insertion and deletion are fundamentally reference-management operations.

For singly linked lists, inserting between two nodes:

```text
Before:

A -> B

After:

A -> New -> B
```

Reference updates:

```typescript
newNode.next = current.next;
current.next = newNode;
```

For deletion:

```text
Before:

A -> B -> C

After:

A -> C
```

Reference update:

```typescript
A.next = B.next;
```

These changes can be represented as:

```mermaid
flowchart TD
    A["Identify target position"] --> B{"Insertion or deletion?"}

    B -->|Insertion| C["Create new node"]
    C --> D["Connect new node to successor"]
    D --> E["Connect predecessor to new node"]

    B -->|Deletion| F["Identify node to remove"]
    F --> G["Connect predecessor to successor"]
    G --> H["Disconnect removed node"]

    E --> I["Validate list invariants"]
    H --> I
```

# 🗁 Head and Tail Maintenance

A linked list that maintains head and tail references must update both whenever its boundary nodes change.

| Operation | Head Update | Tail Update |
|---|---|---|
| Insert into empty list | New node | New node |
| Insert at beginning | New node | Unchanged |
| Insert at end | Unchanged | New node |
| Delete beginning | Next node | `null` if list becomes empty |
| Delete end | Unchanged | Predecessor |
| Delete only node | `null` | `null` |

Failing to update either reference can make future operations incorrect.

# 🗁 Edge Cases

Insertion and deletion algorithms must handle several important conditions.

**Empty list**

* Deleting a node should return a defined failure result or empty result.
* Insertion creates the first node.
* Both head and tail must reference the new node.

**Single-node list**

* Deleting the node must set head and tail to `null`.
* Inserting before or after it must preserve correct connections.

**Insertion at index zero**

The new node becomes the head.

**Insertion at index equal to length**

The new node becomes the tail.

**Invalid insertion index**

An index below zero or greater than length must be rejected.

**Invalid deletion index**

An index below zero or greater than or equal to length must be rejected.

**Duplicate values**

A value-based deletion method must define whether it removes the first occurrence or all occurrences.

**Removing the tail**

The tail must be updated to the predecessor in a singly linked list.

# 🗁 Complexity Comparison

Let `n` represent the number of nodes.

| Operation | Singly Linked | Doubly Linked |
|---|---:|---:|
| Insert at beginning | O(1) | O(1) |
| Insert at end with tail | O(1) | O(1) |
| Insert at end without tail | O(n) | O(n) |
| Insert after known node | O(1) | O(1) |
| Insert before known node | O(n) without predecessor | O(1) |
| Delete beginning | O(1) | O(1) |
| Delete end with tail | O(n) | O(1) |
| Delete known node | Requires predecessor | O(1) |
| Insert at index | O(n) | O(n) |
| Delete at index | O(n) | O(n) |
| Delete by value | O(n) | O(n) |

The O(1) operations assume that the required node references are already available and that head or tail references are maintained where necessary.

# 🗁 Best Practices

* Preserve existing references before overwriting them.
* Update head and tail consistently.
* Handle empty and single-node lists explicitly.
* Validate indexes before modifying the list.
* Maintain the stored length after every successful operation.
* Define whether value-based deletion removes one or all matching nodes.
* Disconnect removed nodes when appropriate.
* Keep circular-list connections valid after boundary changes.
* Test every operation against structural invariants.
* Distinguish between locating a node and modifying a known node.

# 🗁 Key Takeaways

* Insertion adds a node by updating references.
* Deletion removes a node by reconnecting neighboring nodes.
* Inserting at the beginning of a linked list takes O(1) time.
* Appending takes O(1) time when a tail reference is maintained.
* Inserting after a known singly linked-list node takes O(1) time.
* Deleting the tail of a singly linked list takes O(n) time.
* A doubly linked list can delete a known node in O(1) time.
* Index-based insertion and deletion generally require O(n) traversal.
* Correct head, tail, length, and node connections are essential.

# 🗁 Practice Exercises

* Implement insertion at the beginning of a singly linked list.
* Implement insertion at the end with and without a tail reference.
* Implement insertion at a specified index.
* Implement insertion before and after a known node in a doubly linked list.
* Implement deletion from the beginning and end.
* Implement deletion at a specified index.
* Implement deletion by value.
* Implement deletion of a known node in a doubly linked list.
* Handle empty and single-node lists.
* Write unit tests for invalid indexes and duplicate values.
* Verify that the head, tail, and length remain correct after every operation.
* Compare the reference updates required by singly and doubly linked lists.
