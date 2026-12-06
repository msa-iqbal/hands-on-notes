# Linked List

A linked list is a linear data structure consisting of nodes connected through references called links or pointers.

Unlike arrays, linked-list elements are not required to occupy contiguous memory locations. Each node stores data and one or more references to other nodes.

Linked lists are commonly used in:

* Dynamic data structures.
* Implementations of stacks and queues.
* Memory management.
* Graph adjacency lists.
* Browser navigation history.
* Undo and redo functionality.
* Cache implementations.

### 🖆 Learning Objectives

By the end of this section, you should be able to:

* Understand linked-list fundamentals.
* Identify the structure of a linked-list node.
* Compare linked lists with arrays.
* Understand singly, doubly, and circular linked lists.
* Implement insertion and deletion operations.
* Reverse a linked list.
* Apply fast and slow pointer techniques.
* Analyze linked-list time and space complexity.
* Solve common linked-list problems using TypeScript.

# 🗁 What Is a Linked List?

A linked list is a collection of nodes where each node contains:

* Data: the value stored in the node.
* Reference: a link to another node.

The first node is called the head.

The final node in a singly linked list points to `null`, indicating the end of the list.

### 🖆 Linked List Structure

```mermaid
flowchart LR
    H["Head"] --> N1["10"]
    N1 --> N2["20"]
    N2 --> N3["30"]
    N3 --> N4["40"]
    N4 --> E["null"]
```

Each node points to the next node.

To access an element, traversal begins at the head and follows references until the target node is reached.

### 🖆 Node Structure

A basic singly linked-list node can be represented as:

```typescript
class ListNode<T> {
  value: T;
  next: ListNode<T> | null;

  constructor(
    value: T,
    next: ListNode<T> | null = null
  ) {
    this.value = value;
    this.next = next;
  }
}
```

Example:

```typescript
const third = new ListNode(30);
const second = new ListNode(20, third);
const first = new ListNode(10, second);

console.log(first.value);
// 10

console.log(first.next?.value);
// 20
```

The nodes are connected through references.

# 🗁 Main Components of a Linked List

### 🖆 Head

The head is a reference to the first node.

It provides the entry point for accessing the entire linked list.

If the list is empty:

```typescript
let head: ListNode<number> | null = null;
```

If the list contains nodes, the head references the first node.

### 🖆 Node

A node stores a value and the reference needed to connect it to another node.

```typescript
const node = new ListNode(100);
```

### 🖆 Next Reference

In a singly linked list, `next` points to the following node.

```typescript
const first = new ListNode(10);
const second = new ListNode(20);

first.next = second;
```

### 🖆 Tail

The tail is the final node in a linked list.

In a singly linked list, its `next` reference is `null`.

Some linked-list implementations maintain a separate tail reference to make insertion at the end more efficient.

### 🖆 Null Reference

`null` represents the absence of a next node in a non-circular singly linked list.

It marks the end of traversal.

# 🗁 How Linked Lists Work

Linked lists operate through references rather than direct index-based access.

### 🖆 Traversal

Traversal means visiting nodes sequentially.

For example:

```mermaid
flowchart LR
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["null"]

    S["Start"] -.-> A
    A -.-> B
    B -.-> C
    C -.-> D
```

A traversal starts at the head and follows each node's `next` reference.

TypeScript implementation:

```typescript
function printList<T>(
  head: ListNode<T> | null
): void {
  let current = head;

  while (current !== null) {
    console.log(current.value);
    current = current.next;
  }
}
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Insertion

Insertion adds a new node to the linked list.

Depending on the insertion position, references must be updated.

For example, inserting `15` between `10` and `20`:

```mermaid
flowchart TD
    A["Before: 10"] --> B["20"]
    B --> C["30"]

    D["After: 10"] --> E["15"]
    E --> F["20"]
    F --> G["30"]
```

### 🖆 Deletion

Deletion removes a node by changing the references that connect the surrounding nodes.

For example, deleting `20`:

```mermaid
flowchart TD
    A["Before: 10"] --> B["20"]
    B --> C["30"]

    D["After: 10"] --> E["30"]
```

The node containing `20` is no longer reachable from the head.

# 🗁 Types of Linked Lists

Linked lists have several structural variations.

### 🖆 Singly Linked List

Each node contains a reference to the next node.

```mermaid
flowchart LR
    H["Head"] --> A["10"]
    A --> B["20"]
    B --> C["30"]
    C --> N["null"]
```

Characteristics:

* Forward traversal only.
* Each node requires one link reference.
* Simple insertion and deletion when the relevant node or its predecessor is known.

### 🖆 Doubly Linked List

Each node contains two references:

* `prev`: reference to the previous node.
* `next`: reference to the next node.

```mermaid
flowchart LR
    N["null"] <--> A["10"]
    A <--> B["20"]
    B <--> C["30"]
    C <--> E["null"]
```

Characteristics:

* Forward and backward traversal.
* Easier deletion when a node reference is already available.
* Additional memory required for the previous reference.

### 🖆 Circular Linked List

The final node points back to the first node instead of pointing to `null`.

```mermaid
flowchart LR
    A["10"] --> B["20"]
    B --> C["30"]
    C --> A
```

Characteristics:

* No `null` termination in the circular chain.
* Traversal must detect when it returns to the starting point.
* Useful for cyclic processing and round-robin scheduling.

### 🖆 Circular Doubly Linked List

Each node has both previous and next references.

The tail connects to the head, and the head connects back to the tail.

```mermaid
flowchart LR
    A["10"] <--> B["20"]
    B <--> C["30"]
    C <--> A
```

This supports circular traversal in both directions.

# 🗁 Linked List vs Array

Arrays and linked lists are both linear data structures, but their memory organization and access characteristics differ.

| Feature | Array | Linked List |
|---|---|---|
| Memory layout | Contiguous logical storage | Nodes connected by references |
| Index access | `O(1)` | `O(n)` |
| Search | `O(n)` | `O(n)` |
| Insert at beginning | `O(n)` for ordinary dynamic-array elements | `O(1)` |
| Delete at beginning | `O(n)` for ordinary dynamic-array elements | `O(1)` |
| Insert after known node | Usually requires shifting | `O(1)` |
| Delete known node | Usually requires shifting | `O(1)` with predecessor, or `O(1)` in a doubly linked list with node references |
| Extra memory | Usually low overhead | References stored in each node |
| Cache locality | Generally good | Generally poorer |

Array operations can have implementation-specific behavior. For example, JavaScript dynamic arrays may use optimized internal representations.

### 🖆 When to Use a Linked List

A linked list is useful when:

* Frequent insertion and deletion occur at known positions.
* Sequential traversal is sufficient.
* Stable node references are useful.
* The data structure needs flexible node relationships.

### 🖆 When to Use an Array

An array is generally preferable when:

* Fast index-based access is required.
* Traversal performance is important.
* Memory overhead should be minimized.
* The application frequently processes elements sequentially.

# 🗁 Linked List Complexity

The following table describes typical singly linked-list operations.

| Operation | Time Complexity |
|---|---:|
| Access by index | `O(n)` |
| Search by value | `O(n)` |
| Insert at beginning | `O(1)` |
| Delete at beginning | `O(1)` |
| Insert at end without tail | `O(n)` |
| Insert at end with tail | `O(1)` |
| Delete at end | `O(n)` |
| Insert after known node | `O(1)` |
| Delete after known predecessor | `O(1)` |
| Traverse | `O(n)` |
| Reverse iteratively | `O(n)` |

A linked list's insertion and deletion operations are constant-time only when the required node or predecessor is already available. Finding that position may still require `O(n)` traversal.

### 🖆 Space Complexity

For `n` nodes:

* Total node storage: `O(n)`.
* Each singly linked node stores one next reference.
* Each doubly linked node stores two references.
* Iterative traversal uses `O(1)` auxiliary space.
* Recursive traversal may use `O(n)` call-stack space.

# 🗁 Advantages of Linked Lists

### 🖆 Dynamic Size

Linked lists can grow or shrink as nodes are inserted or removed.

They do not require a fixed-capacity array.

### 🖆 Efficient Head Operations

Insertion and deletion at the beginning require only reference updates.

Both operations take `O(1)` time.

### 🖆 Flexible Node Relationships

Nodes can be connected and rearranged without shifting an entire sequence of elements.

### 🖆 Useful for Other Data Structures

Linked lists are useful building blocks for:

* Stacks.
* Queues.
* Deques.
* Graph adjacency lists.
* Hash-table chaining.

# 🗁 Disadvantages of Linked Lists

### 🖆 No Direct Index Access

Accessing an element requires sequential traversal.

There is no built-in constant-time indexing.

### 🖆 Additional Memory Overhead

Every node stores one or more references in addition to its actual data.

### 🖆 Poorer Cache Locality

Nodes may be distributed across memory, reducing the benefits of sequential memory access.

### 🖆 More Complex Pointer Management

Insertion, deletion, and reversal require careful reference updates.

Incorrect updates can disconnect nodes or create unintended cycles.

### 🖆 More Difficult Debugging

Incorrect links can produce:

* Lost nodes.
* Infinite traversal loops.
* Unexpected cycles.
* Broken head or tail references.

# 🗁 Real-World Applications

### 🖆 Browser Navigation

A doubly linked structure can represent previous and next navigation entries.

### 🖆 Undo and Redo Systems

A linked structure can connect previous and subsequent application states.

### 🖆 Music and Media Playlists

Circular linked lists can represent playlists that repeat continuously.

### 🖆 Operating System Scheduling

Circular linked lists can support round-robin scheduling structures.

### 🖆 Graph Representation

Adjacency lists can use linked nodes to represent neighboring vertices, although arrays and dynamic collections are also common.

### 🖆 Cache Implementations

Doubly linked lists are often combined with hash maps to implement least recently used (LRU) caches.

# 🗁 Linked List Visual Overview

The following diagram summarizes how a singly linked list is structured and traversed.

```mermaid
flowchart TD
    A["Create head reference"]
    B["Check whether list is empty"]
    C["Start at head"]
    D["Process current node"]
    E["Move to next node"]
    F{"Current node is null?"}
    G["Traversal complete"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -- No --> D
    F -- Yes --> G
```

# 🗁 Key Takeaways

* A linked list is a linear data structure composed of connected nodes.
* Each node stores data and one or more references.
* The head identifies the first node.
* The tail identifies the final node.
* Singly linked lists support forward traversal.
* Doubly linked lists support traversal in both directions.
* Circular linked lists connect their final node back to the beginning.
* Linked lists provide efficient insertion and deletion when the relevant node references are available.
* Index-based access requires sequential traversal.
* Linked lists are useful for implementing stacks, queues, deques, and other data structures.
