# Circular Linked List

A **circular linked list** is a linked data structure in which the final node connects back to an earlier node instead of referencing `null`.

In a conventional circular linked list, the final node points back to the head, creating a continuous cycle.

Unlike ordinary linked lists, circular linked lists do not have a natural `null` termination point. Traversal must therefore use a different stopping condition to avoid infinite loops.

Circular linked lists can be singly linked or doubly linked.

# 🗁 What Is a Circular Linked List?

In a conventional singly linked list:

```text
10 -> 20 -> 30 -> null
```

The final node references `null`.

In a circular singly linked list:

```text
10 -> 20 -> 30
^           |
|___________|
```

The final node references the first node.

This creates a circular sequence:

```mermaid
flowchart LR
    A["Node: 10"] --> B["Node: 20"]
    B --> C["Node: 30"]
    C --> A
```

Every node can be reached by repeatedly following the `next` reference.

# 🗁 Types of Circular Linked Lists

Circular linked lists are commonly divided into two types.

**Circular Singly Linked List**

Each node contains data and a reference to the next node.

The final node points back to the head.

```text
Head
 |
 v
10 -> 20 -> 30
^           |
|___________|
```

**Circular Doubly Linked List**

Each node contains data, a previous reference, and a next reference.

The final node points to the head, while the head's previous reference points to the tail.

```text
       +-----------------------+
       |                       |
       v                       |
10 <-> 20 <-> 30 <-> 40
^                       |
|_______________________|
```

Both structures support circular traversal, but the doubly linked version also supports backward traversal.

# 🗁 Circular Singly Linked List Node

A circular singly linked list uses the same node structure as a normal singly linked list.

```typescript
class CircularNode<T> {
  public next: CircularNode<T> | null = null;

  constructor(public data: T) {}
}
```

The difference is in how nodes are connected.

Example:

```typescript
const first = new CircularNode<number>(10);
const second = new CircularNode<number>(20);
const third = new CircularNode<number>(30);

first.next = second;
second.next = third;
third.next = first;
```

The final assignment creates the circular connection.

```mermaid
flowchart LR
    H["Head"] --> A["10"]
    A --> B["20"]
    B --> C["30"]
    C --> A
```

# 🗁 Circular Singly Linked List Fundamentals

A circular singly linked list commonly maintains:

* `head`: Reference to the first node.
* `tail`: Reference to the final node.
* `length`: Number of nodes.

Its most important structural invariant is:

```typescript
tail.next === head
```

For an empty list:

```typescript
head = null;
tail = null;
length = 0;
```

For a single-node list:

```text
     +------+
     |      |
     v      |
    [10] ---+
```

The head and tail reference the same node, and that node references itself.

```typescript
head === tail;
tail.next === head;
```

Unlike a conventional singly linked list, the tail's `next` reference is not `null`.

# 🗁 Basic Circular Singly Linked List Implementation

The following TypeScript implementation maintains a circular singly linked list with head, tail, and length.

```typescript
class CircularNode<T> {
  public next: CircularNode<T> | null = null;

  constructor(public data: T) {}
}

class CircularLinkedList<T> {
  private head: CircularNode<T> | null = null;
  private tail: CircularNode<T> | null = null;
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
    const node = new CircularNode(data);

    if (this.head === null) {
      this.head = node;
      this.tail = node;
      node.next = node;
    } else {
      node.next = this.head;
      this.head = node;
      this.tail!.next = node;
    }

    this.length++;
  }

  append(data: T): void {
    const node = new CircularNode(data);

    if (this.tail === null) {
      this.head = node;
      this.tail = node;
      node.next = node;
    } else {
      node.next = this.head;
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

    if (this.head === this.tail) {
      this.head = null;
      this.tail = null;
    } else {
      this.head = removed.next;
      this.tail!.next = this.head;
    }

    removed.next = null;
    this.length--;

    return removed.data;
  }

  removeLast(): T | null {
    if (this.tail === null) {
      return null;
    }

    const removed = this.tail;

    if (this.head === this.tail) {
      this.head = null;
      this.tail = null;
    } else {
      let current = this.head!;

      while (current.next !== this.tail) {
        current = current.next!;
      }

      this.tail = current;
      this.tail.next = this.head;
    }

    removed.next = null;
    this.length--;

    return removed.data;
  }

  toArray(): T[] {
    const result: T[] = [];
    let current = this.head;

    for (let i = 0; i < this.length; i++) {
      if (current === null) {
        break;
      }

      result.push(current.data);
      current = current.next;
    }

    return result;
  }
}

const numbers = new CircularLinkedList<number>();

numbers.append(10);
numbers.append(20);
numbers.append(30);
numbers.prepend(5);

console.log(numbers.toArray()); // [5, 10, 20, 30]

console.log(numbers.removeFirst()); // 5
console.log(numbers.removeLast());  // 30

console.log(numbers.toArray()); // [10, 20]
```

The implementation uses the stored length to control traversal and avoid infinite loops.

# 🗁 Traversing a Circular Linked List

A normal linked list traversal usually stops when the current node becomes `null`.

A circular linked list does not naturally reach `null`, because the final node points back to the head.

Therefore, traversal must stop when it returns to the starting node.

A common approach uses a `do...while` loop.

```typescript
function traverseCircular<T>(
  head: CircularNode<T> | null
): void {
  if (head === null) {
    return;
  }

  let current = head;

  do {
    console.log(current.data);
    current = current.next!;
  } while (current !== head);
}
```

Example:

```typescript
const first = new CircularNode<number>(10);
const second = new CircularNode<number>(20);
const third = new CircularNode<number>(30);

first.next = second;
second.next = third;
third.next = first;

traverseCircular(first);
```

Output:

```text
10
20
30
```

Traversal flow:

```mermaid
flowchart TD
    A["Start at head"] --> B["Process current node"]
    B --> C["Move to current.next"]
    C --> D{"Back at head?"}
    D -->|No| B
    D -->|Yes| E["Stop"]
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Insertion at the Beginning

Insertion at the beginning creates a new node before the current head.

The new node becomes the head, and the tail must point to the new head.

Before:

```text
10 -> 20 -> 30
^           |
|___________|
```

After inserting `5`:

```text
5 -> 10 -> 20 -> 30
^                 |
|_________________|
```

Implementation:

```typescript
function prependCircular<T>(
  state: {
    head: CircularNode<T> | null;
    tail: CircularNode<T> | null;
  },
  data: T
): void {
  const node = new CircularNode(data);

  if (state.head === null) {
    state.head = node;
    state.tail = node;
    node.next = node;
    return;
  }

  node.next = state.head;
  state.head = node;
  state.tail!.next = node;
}
```

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion at the End

Insertion at the end creates a new node after the current tail.

The new node must point to the head, and the previous tail must point to the new node.

Before:

```text
10 -> 20 -> 30
^           |
|___________|
```

After inserting `40`:

```text
10 -> 20 -> 30 -> 40
^                 |
|_________________|
```

Implementation:

```typescript
function appendCircular<T>(
  state: {
    head: CircularNode<T> | null;
    tail: CircularNode<T> | null;
  },
  data: T
): void {
  const node = new CircularNode(data);

  if (state.tail === null) {
    state.head = node;
    state.tail = node;
    node.next = node;
    return;
  }

  node.next = state.head;
  state.tail.next = node;
  state.tail = node;
}
```

**Complexity:**

* Time: O(1), with a tail reference.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Insertion After a Known Node

Insertion after a known node follows the same basic reference updates as a singly linked list.

```typescript
function insertAfterCircular<T>(
  state: {
    head: CircularNode<T> | null;
    tail: CircularNode<T> | null;
  },
  target: CircularNode<T>,
  data: T
): CircularNode<T> {
  const node = new CircularNode(data);

  node.next = target.next;
  target.next = node;

  if (target === state.tail) {
    state.tail = node;
  }

  return node;
}
```

If the target is the current tail, the new node becomes the tail.

Its `next` reference already points to the head.

**Complexity:**

* Time: O(1), when the target reference is available.
* Auxiliary space: O(1), excluding the new node.

# 🗁 Deletion from the Beginning

Deleting the head requires moving the head to the next node.

The tail must then point to the new head.

Before:

```text
10 -> 20 -> 30
^           |
|___________|
```

After deleting `10`:

```text
20 -> 30
^     |
|_____|
```

Implementation:

```typescript
function removeFirstCircular<T>(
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

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Deletion from the End

Deleting the tail requires locating its predecessor.

After finding the predecessor:

1. Make the predecessor the new tail.
2. Connect the new tail to the head.
3. Disconnect the removed node.

```typescript
function removeLastCircular<T>(
  state: {
    head: CircularNode<T> | null;
    tail: CircularNode<T> | null;
  }
): T | null {
  if (state.head === null || state.tail === null) {
    return null;
  }

  const removed = state.tail;

  if (state.head === state.tail) {
    state.head = null;
    state.tail = null;
  } else {
    let current = state.head;

    while (current.next !== state.tail) {
      current = current.next!;
    }

    state.tail = current;
    state.tail.next = state.head;
  }

  removed.next = null;

  return removed.data;
}
```

**Complexity:**

* Time: O(n), because the predecessor must be located.
* Auxiliary space: O(1).

Maintaining a tail reference does not eliminate the need to find its predecessor in a singly linked structure.

# 🗁 Searching in a Circular Linked List

Searching follows the circular chain until either:

* The target value is found.
* Traversal returns to the starting node.

```typescript
function searchCircular<T>(
  head: CircularNode<T> | null,
  target: T
): CircularNode<T> | null {
  if (head === null) {
    return null;
  }

  let current = head;

  do {
    if (current.data === target) {
      return current;
    }

    current = current.next!;
  } while (current !== head);

  return null;
}
```

**Complexity:**

* Best case: O(1).
* Worst case: O(n).
* Auxiliary space: O(1).

# 🗁 Circular Doubly Linked List

A circular doubly linked list combines two-way traversal with circular connections.

Each node contains:

* `prev`: Reference to the previous node.
* `data`: Stored value.
* `next`: Reference to the next node.

Its boundary connections are:

```typescript
tail.next === head;
head.prev === tail;
```

Example:

```text
       +--------------------------------+
       |                                |
       v                                |
10 <-> 20 <-> 30 <-> 40
^                                |
|________________________________|
```

For a single-node circular doubly linked list:

```typescript
node.next === node;
node.prev === node;
```

# 🗁 Circular Doubly Linked List Node

```typescript
class CircularDoublyNode<T> {
  public prev: CircularDoublyNode<T> | null = null;
  public next: CircularDoublyNode<T> | null = null;

  constructor(public data: T) {}
}
```

A node can be connected in both directions:

```typescript
const first = new CircularDoublyNode<number>(10);
const second = new CircularDoublyNode<number>(20);

first.next = second;
second.prev = first;

second.next = first;
first.prev = second;
```

The two nodes now form a circular doubly linked list.

# 🗁 Circular Doubly Linked List Implementation

The following implementation demonstrates insertion and deletion at both ends.

```typescript
class CircularDoublyNode<T> {
  public prev: CircularDoublyNode<T> | null = null;
  public next: CircularDoublyNode<T> | null = null;

  constructor(public data: T) {}
}

class CircularDoublyLinkedList<T> {
  private head: CircularDoublyNode<T> | null = null;
  private tail: CircularDoublyNode<T> | null = null;
  private length = 0;

  get size(): number {
    return this.length;
  }

  append(data: T): void {
    const node = new CircularDoublyNode(data);

    if (this.head === null) {
      node.next = node;
      node.prev = node;

      this.head = node;
      this.tail = node;
    } else {
      node.prev = this.tail;
      node.next = this.head;

      this.tail!.next = node;
      this.head.prev = node;

      this.tail = node;
    }

    this.length++;
  }

  prepend(data: T): void {
    const node = new CircularDoublyNode(data);

    if (this.head === null) {
      node.next = node;
      node.prev = node;

      this.head = node;
      this.tail = node;
    } else {
      node.next = this.head;
      node.prev = this.tail;

      this.head.prev = node;
      this.tail!.next = node;

      this.head = node;
    }

    this.length++;
  }

  removeFirst(): T | null {
    if (this.head === null) {
      return null;
    }

    const removed = this.head;

    if (this.head === this.tail) {
      this.head = null;
      this.tail = null;
    } else {
      this.head = removed.next;
      this.head!.prev = this.tail;
      this.tail!.next = this.head;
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

    if (this.head === this.tail) {
      this.head = null;
      this.tail = null;
    } else {
      this.tail = removed.prev;
      this.tail!.next = this.head;
      this.head!.prev = this.tail;
    }

    removed.next = null;
    removed.prev = null;

    this.length--;

    return removed.data;
  }

  toArray(): T[] {
    const result: T[] = [];
    let current = this.head;

    for (let i = 0; i < this.length; i++) {
      if (current === null) {
        break;
      }

      result.push(current.data);
      current = current.next;
    }

    return result;
  }
}

const tasks = new CircularDoublyLinkedList<string>();

tasks.append("Task A");
tasks.append("Task B");
tasks.prepend("Task Start");

console.log(tasks.toArray());
// ["Task Start", "Task A", "Task B"]

tasks.removeFirst();
tasks.removeLast();

console.log(tasks.toArray());
// ["Task A"]
```

This implementation maintains circular connections in both directions.

# 🗁 Circular List Traversal Considerations

Circular linked lists require careful traversal logic.

A loop that stops only when `current === null` will not terminate in a valid circular list.

For example, this implementation is incorrect:

```typescript
function incorrectTraversal<T>(
  head: CircularNode<T> | null
): void {
  let current = head;

  while (current !== null) {
    console.log(current.data);
    current = current.next;
  }
}
```

In a circular list, `current` eventually returns to the head instead of becoming `null`.

Use a starting-node comparison or a known node count.

**Starting-node comparison:**

```typescript
function traverse<T>(
  head: CircularNode<T> | null
): void {
  if (head === null) {
    return;
  }

  let current = head;

  do {
    console.log(current.data);
    current = current.next!;
  } while (current !== head);
}
```

**Known node count:**

```typescript
function traverseWithLength<T>(
  head: CircularNode<T> | null,
  length: number
): void {
  let current = head;

  for (let i = 0; i < length; i++) {
    if (current === null) {
      return;
    }

    console.log(current.data);
    current = current.next;
  }
}
```

The starting-node approach is appropriate when the structure is guaranteed to be a single circular cycle. A known node count provides a bounded traversal when the length invariant is reliable.

# 🗁 Circular Linked List Invariants

A circular singly linked list must preserve these conditions:

* An empty list has `head = null` and `tail = null`.
* A non-empty list has valid head and tail references.
* The tail's `next` reference points to the head.
* Every node is reachable from the head.
* The number of distinct reachable nodes equals the stored length.
* A single-node list points to itself.

A circular doubly linked list additionally requires:

* The head's `prev` reference points to the tail.
* Every forward connection has a matching backward connection.
* Every backward connection has a matching forward connection.

These invariants must remain true after every insertion and deletion.

# 🗁 Circular Linked List Complexity

Let `n` represent the number of nodes.

| Operation | Circular Singly | Circular Doubly |
|---|---:|---:|
| Access head | O(1) | O(1) |
| Access tail | O(1) with tail | O(1) with tail |
| Forward traversal | O(n) | O(n) |
| Backward traversal | Not supported | O(n) |
| Search | O(n) | O(n) |
| Prepend | O(1) | O(1) |
| Append with tail | O(1) | O(1) |
| Remove first | O(1) | O(1) |
| Remove last | O(n) | O(1) |
| Insert after known node | O(1) | O(1) |
| Remove known node | Requires predecessor | O(1) |

The O(1) removal of a known node in a circular doubly linked list assumes its reference is already available and it belongs to the list.

# 🗁 Advantages of Circular Linked Lists

* Supports continuous cyclic traversal.
* No natural end-of-list condition is required.
* Efficient insertion at the beginning and end when appropriate references are maintained.
* Useful for round-robin processing.
* Circular doubly linked lists support traversal in both directions.
* Can represent repeating sequences naturally.

# 🗁 Disadvantages of Circular Linked Lists

* Traversal requires a deliberate stopping condition.
* Incorrect conditions can create infinite loops.
* Reference updates are more complicated than in ordinary linked lists.
* Debugging cycles and broken connections can be difficult.
* Singly circular linked lists still require traversal to locate a predecessor.
* Circular structures are not always suitable when a sequence needs a natural beginning and end.

# 🗁 Common Use Cases

**Round-robin scheduling**

A scheduler can move from one process to the next and return to the first process after reaching the final one.

**Multiplayer turn management**

Players can be represented in a circular sequence so that turns repeat continuously.

**Circular playlists**

A music player can move from the last track back to the first track.

**Operating system scheduling**

Circular linked lists can represent processes in a round-robin scheduling queue.

**Repeating task execution**

Applications can cycle through a collection of tasks without manually restarting traversal at the head.

**Circular buffers**

Circular buffers use similar cyclic indexing concepts, although they are commonly implemented using arrays rather than linked lists.

# 🗁 Common Mistakes

**Using null as the stopping condition**

A valid circular list does not naturally terminate at `null`.

**Forgetting the tail-to-head connection**

After insertion or deletion, `tail.next` must still reference `head`.

**Incorrect single-node handling**

When removing the only node, both head and tail must become `null`.

**Failing to update the head connection**

Inserting or deleting the head requires updating the tail's `next` reference.

**Ignoring duplicate traversal**

A traversal loop may process the same node repeatedly if its stopping condition is incorrect.

**Breaking circular doubly linked connections**

Both `next` and `prev` references must be updated consistently.

# 🗁 Key Takeaways

* A circular linked list connects its final node back to its head.
* Circular lists can be singly or doubly linked.
* A circular singly linked list maintains `tail.next === head`.
* A circular doubly linked list also maintains `head.prev === tail`.
* Circular traversal requires a stopping condition other than `null`.
* Insertion at either end can take O(1) time with appropriate references.
* Removing the tail of a circular singly linked list takes O(n) time.
* Removing the tail of a circular doubly linked list takes O(1) time.
* Circular linked lists are useful for repeating sequences and round-robin processing.

# 🗁 Practice Exercises

* Implement a generic circular singly linked list in TypeScript.
* Implement a circular doubly linked list.
* Implement forward traversal without an infinite loop.
* Implement insertion at the beginning and end.
* Implement deletion from the beginning and end.
* Implement search by value.
* Write a function that counts the nodes in a circular linked list.
* Implement a round-robin task scheduler using a circular linked list.
* Test empty, single-node, and multi-node lists.
* Verify that the tail always points to the head.
* For a circular doubly linked list, verify that the head points backward to the tail.
* Compare circular singly and circular doubly linked lists in terms of memory and operation complexity.
