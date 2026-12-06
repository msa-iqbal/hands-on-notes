# Linked List Fundamentals

A **linked list** is a linear data structure in which elements are stored in individual objects called **nodes**. Each node contains data and one or more references that connect it to other nodes.

Unlike arrays, linked-list nodes do not need to occupy consecutive memory locations. Their logical order is determined by their references rather than their physical memory positions.

Linked lists are useful when an application requires flexible insertion and deletion operations, especially when the location of the affected node is already known.

# 🗁 What Is a Linked List?

A linked list consists of nodes connected through references.

Each node in a singly linked list contains:

* **Data:** The value stored in the node.
* **Next:** A reference to the next node in the sequence.

The first node is called the **head**. The final node is called the **tail**, and its `next` reference is `null`.

For example:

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

A linked list can grow or shrink dynamically by creating or removing nodes and updating their references.

# 🗁 Node Structure

A node is the fundamental building block of a linked list.

A generic TypeScript node can be represented as follows:

```typescript
class ListNode<T> {
  public data: T;
  public next: ListNode<T> | null;

  constructor(
    data: T,
    next: ListNode<T> | null = null
  ) {
    this.data = data;
    this.next = next;
  }
}

const first = new ListNode<number>(10);
const second = new ListNode<number>(20);
const third = new ListNode<number>(30);

first.next = second;
second.next = third;

console.log(first.data);       // 10
console.log(first.next?.data); // 20
console.log(second.next?.data); // 30
console.log(third.next);       // null
```

The generic type parameter `T` allows nodes to store different data types while preserving type safety.

For example:

```typescript
const numberNode = new ListNode<number>(100);
const stringNode = new ListNode<string>("Algorithms");
const objectNode = new ListNode<{ id: number }>({
  id: 1
});
```

# 🗁 Memory Representation

Arrays and linked lists organize their elements differently.

An array generally stores its elements in a contiguous memory region. A linked list stores nodes as separate objects that are connected through references.

Conceptually, a linked list might look like this:

```text
Logical order:

Head
 |
 v
[10 | next] -----> [20 | next] -----> [30 | null]


Conceptual memory locations:

Address A: [10 | reference to B]
Address B: [20 | reference to C]
Address C: [30 | null]
```

The nodes can be located at different memory addresses while maintaining their logical sequence.

In JavaScript and TypeScript:

* Objects are managed by the JavaScript runtime.
* Variables and object properties hold references to objects.
* Developers do not directly manipulate raw memory addresses.
* Memory allocation and reclamation are managed by the runtime and its garbage collector.

Therefore, linked-list references are object references, not manually managed pointers.

# 🗁 How Nodes Are Connected

Each node maintains a reference to the next node.

The relationship between nodes can be represented with Mermaid:

```mermaid
flowchart LR
    H["Head"] --> A["Node: 10"]
    A --> B["Node: 20"]
    B --> C["Node: 30"]
    C --> N["null"]
    T["Tail"] -.-> C
```

To connect two nodes, assign one node's `next` property to the other node.

```typescript
const first = new ListNode<number>(10);
const second = new ListNode<number>(20);

first.next = second;
```

The connection can also be removed by assigning `null`:

```typescript
first.next = null;
```

After this operation, `first` no longer references `second`.

If no other references point to `second`, the runtime can eventually reclaim its memory through garbage collection.

# 🗁 Head and Tail

Two important references are commonly maintained by a linked list.

**Head**

The head references the first node.

It is the entry point for accessing the entire linked list.

If the list is empty:

```typescript
head = null;
```

**Tail**

The tail references the final node.

Maintaining a tail reference allows insertion at the end in constant time.

For an empty list, both references are `null`.

For a non-empty singly linked list, the tail's `next` reference must be `null`.

Example:

```typescript
const first = new ListNode<number>(10);
const second = new ListNode<number>(20);
const third = new ListNode<number>(30);

first.next = second;
second.next = third;

const head: ListNode<number> = first;
const tail: ListNode<number> = third;

console.log(head.data); // 10
console.log(tail.data); // 30
```

# 🗁 Traversal

Traversal means visiting nodes sequentially, starting from the head and following each node's `next` reference.

Unlike arrays, linked lists do not support direct index-based access in constant time.

To access a node at a particular position, traversal is required.

Example:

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

The traversal process follows this sequence:

```mermaid
flowchart TD
    A["Start at head"] --> B{"Is current node null?"}
    B -->|Yes| C["Finish traversal"]
    B -->|No| D["Process current node"]
    D --> E["Move to current.next"]
    E --> B
```

The traversal operation takes O(n) time because every node may need to be visited.

# 🗁 Types of Linked Lists

Linked lists have several variations based on how their nodes are connected.

**Singly Linked List**

Each node references only the next node.

```text
10 -> 20 -> 30 -> null
```

Traversal is possible only in the forward direction.

**Doubly Linked List**

Each node references both the previous and next nodes.

```text
null <- 10 <-> 20 <-> 30 -> null
```

Traversal is possible in both directions.

**Circular Linked List**

The final node references an earlier node, usually the head, instead of referencing `null`.

```text
10 -> 20 -> 30
^           |
|___________|
```

Circular linked lists can be singly or doubly linked.

# 🗁 Linked List vs Array

Arrays and linked lists are both linear data structures, but their memory organization and operation costs differ.

| Operation | Array | Singly Linked List |
|---|---:|---:|
| Access by index | O(1) | O(n) |
| Search by value | O(n) | O(n) |
| Insert at beginning | O(n) | O(1) |
| Delete at beginning | O(n) | O(1) |
| Insert at end | Amortized O(1) for dynamic arrays | O(1) with tail |
| Delete at end | O(1) | O(n) |
| Insert after known node | O(n) | O(1) |
| Delete after known predecessor | O(n) | O(1) |

Array insertion and deletion can require shifting elements.

Linked-list insertion and deletion can avoid shifting elements by updating references.

However, linked lists require traversal to locate a node by index or value.

The linked-list operation costs assume that the required node or predecessor reference is already available where specified. Finding that reference may require O(n) traversal.

# 🗁 Time and Space Complexity

Let `n` represent the number of nodes in a linked list.

| Operation | Time Complexity | Explanation |
|---|---:|---|
| Access head | O(1) | Head reference is directly available |
| Access tail | O(1) | When a tail reference is maintained |
| Access by index | O(n) | Requires traversal |
| Search by value | O(n) | May inspect every node |
| Traverse | O(n) | Visits every node |
| Insert at beginning | O(1) | Updates head |
| Insert at end | O(1) | When a tail reference is maintained |
| Delete beginning | O(1) | Moves head to the next node |
| Delete end | O(n) | Must find the predecessor in a singly linked list |
| Insert after known node | O(1) | Updates references |
| Delete after known predecessor | O(1) | Updates predecessor's reference |

**Space complexity:**

A linked list containing `n` nodes requires O(n) space.

Each node stores its data and at least one reference to another node. Additional memory is required for the node objects and their runtime representation.

# 🗁 Basic Linked List Implementation

The following implementation provides a minimal singly linked list with head and tail references.

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}

class LinkedList<T> {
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

const numbers = new LinkedList<number>();

numbers.append(10);
numbers.append(20);
numbers.prepend(5);

console.log(numbers.toArray()); // [5, 10, 20]
console.log(numbers.size);      // 3
console.log(numbers.first);     // 5
console.log(numbers.last);      // 20
```

This implementation maintains three important pieces of state:

* `head`: References the first node.
* `tail`: References the final node.
* `length`: Tracks the number of nodes.

The `append` and `prepend` operations both run in O(1) time.

# 🗁 Linked List Invariants

An invariant is a condition that must remain true whenever a data structure operation finishes.

Maintaining invariants prevents structural corruption and makes linked-list operations predictable.

For a conventional singly linked list with head, tail, and length:

* If the list is empty, `head` and `tail` must both be `null`.
* If the list is non-empty, both `head` and `tail` must reference valid nodes.
* The tail's `next` reference must always be `null`.
* The number of reachable nodes from `head` must equal `length`.
* If the list contains exactly one node, `head` and `tail` must reference the same node.
* Every node must be reachable from the head by following `next` references.

The relationship between these invariants can be visualized as follows:

```mermaid
flowchart TD
    A["Linked List State"] --> B{"length = 0?"}
    B -->|Yes| C["head = null and tail = null"]
    B -->|No| D["head and tail reference valid nodes"]
    D --> E["tail.next = null"]
    E --> F["Reachable node count = length"]
    F --> G{"length = 1?"}
    G -->|Yes| H["head and tail reference same node"]
    G -->|No| I["Head and tail reference different nodes"]
```

Every insertion and deletion operation must preserve these conditions.

# 🗁 Advantages of Linked Lists

* **Dynamic size:** Nodes can be added or removed without resizing a contiguous array.
* **Efficient insertion:** Insertion at the beginning takes O(1) time.
* **Efficient deletion:** Deletion can take O(1) time when the required node or predecessor reference is already known.
* **Flexible structure:** Nodes can be reorganized by changing references rather than shifting an entire sequence of elements.
* **Useful for other data structures:** Linked lists can serve as the underlying implementation of stacks, queues, and other structures.

# 🗁 Disadvantages of Linked Lists

* **No constant-time indexing:** Accessing a node by position requires traversal.
* **Additional memory overhead:** Every node stores one or more references in addition to its data.
* **Poor cache locality:** Nodes may be distributed across memory, making sequential traversal less cache-friendly than array traversal.
* **More complex implementation:** Incorrect reference updates can disconnect nodes or corrupt the structure.
* **Limited backward traversal:** Singly linked lists cannot move backward without additional information.

# 🗁 Common Use Cases

Linked lists are useful when their operation characteristics match the requirements of an application.

Common examples include:

* **Stack implementation:** Push and pop operations can be performed at the head.
* **Queue implementation:** Enqueue at the tail and dequeue at the head can both take O(1) time when head and tail are maintained.
* **Browser navigation:** A doubly linked structure can represent previous and next navigation states.
* **Undo and redo systems:** Doubly linked structures can connect adjacent states.
* **LRU cache:** A hash map combined with a doubly linked list supports O(1) lookup, removal, and reordering when node references are available.
* **Round-robin scheduling:** Circular linked lists can represent repeating sequences of tasks.

# 🗁 Common Mistakes

**Losing the remaining list**

Overwriting a node's `next` reference before preserving the existing connection can disconnect the remaining nodes.

**Forgetting to update the tail**

Appending or removing nodes without maintaining the tail reference can leave the list in an inconsistent state.

**Ignoring the empty-list case**

Insertion and deletion operations must handle situations where the head and tail are `null`.

**Assuming deletion is always O(1)**

Deleting the tail of a singly linked list requires finding its predecessor, which takes O(n) time.

**Confusing node references with indexes**

A reference to a node identifies that particular node. An index identifies a position that must generally be reached through traversal.

**Creating accidental cycles**

Incorrect reference assignments can cause a node to point to itself or another earlier node, resulting in an unintended cycle and potentially infinite traversal.

# 🗁 Key Takeaways

* A linked list is a linear data structure made of connected nodes.
* Each node stores data and references to other nodes.
* The head identifies the first node, while the tail identifies the last node.
* Singly linked-list nodes reference only the next node.
* Linked lists do not require contiguous memory allocation.
* Access by index and searching require O(n) time.
* Insertion at the head takes O(1) time.
* Insertion at the tail takes O(1) time when a tail reference is maintained.
* Deleting the tail of a singly linked list takes O(n) time.
* Correct reference management and invariant preservation are essential.

# 🗁 Practice Exercises

* Create a generic `ListNode<T>` class in TypeScript.
* Connect three nodes manually and traverse them.
* Implement a singly linked list with `head`, `tail`, and `length`.
* Implement `prepend()` and `append()` operations.
* Draw the reference changes required to insert a node between two existing nodes.
* Explain why accessing the fifth node requires traversal.
* Explain why deleting the tail of a singly linked list takes O(n) time.
* Identify the invariants that must hold for an empty, single-node, and multi-node list.
