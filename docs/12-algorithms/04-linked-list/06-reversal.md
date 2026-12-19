# Linked List Reversal

Linked list reversal is the process of changing the direction of node connections so that the last node becomes the first node and the original first node becomes the last node.

Unlike reversing an array, linked list reversal does not require moving elements between memory positions. It modifies the references connecting the nodes.

Reversal is a fundamental linked-list operation and an important technique for solving problems involving pointers, traversal, recursion, and in-place algorithms.

# 🗁 Understanding Linked List Reversal

Consider the following singly linked list:

```text
Before:

Head
 |
 v
10 -> 20 -> 30 -> 40 -> null
```

After reversal:

```text
Head
 |
 v
40 -> 30 -> 20 -> 10 -> null
```

The reversal process changes each node's `next` reference.

The original head becomes the new tail, and the original tail becomes the new head.

# 🗁 Reference Direction

In a singly linked list, each node points to its successor.

Before reversal:

```mermaid
flowchart LR
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["null"]
```

After reversal:

```mermaid
flowchart RL
    D["40"] --> C["30"]
    C --> B["20"]
    B --> A["10"]
    A --> E["null"]
```

The nodes remain the same objects. Only their connections change.

# 🗁 Iterative Reversal

The iterative approach reverses a singly linked list using three references:

* `previous`: The previously processed node.
* `current`: The node currently being processed.
* `next`: The next unprocessed node.

The algorithm processes each node once.

# 🗁 Iterative Reversal Algorithm

The steps are:

1. Initialize `previous` to `null`.
2. Set `current` to the head.
3. Save the current node's successor in `next`.
4. Reverse the current node's `next` reference.
5. Move `previous` forward to `current`.
6. Move `current` forward to `next`.
7. Repeat until `current` becomes `null`.
8. Return `previous` as the new head.

# 🗁 TypeScript Implementation

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}

function reverseList<T>(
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

# 🗁 Understanding the Iterative Process

Suppose the original list is:

```text
10 -> 20 -> 30 -> null
```

Initially:

```text
previous = null
current  = 10
next     = null
```

**First iteration**

Save the successor and reverse the first connection:

```text
previous = null
current  = 10
next     = 20
```

After changing `current.next`:

```text
10 -> null

20 -> 30 -> null
```

Move the references:

```text
previous = 10
current  = 20
```

**Second iteration**

Save the successor:

```text
next = 30
```

Reverse the connection:

```text
20 -> 10 -> null

30 -> null
```

Move the references:

```text
previous = 20
current  = 30
```

**Third iteration**

Save the successor:

```text
next = null
```

Reverse the connection:

```text
30 -> 20 -> 10 -> null
```

Move the references:

```text
previous = 30
current  = null
```

The loop terminates, and `previous` points to the new head.

# 🗁 Iterative Reversal Flowchart

```mermaid
flowchart TD
    A["Start with head"] --> B["previous = null"]
    B --> C["current = head"]
    C --> D{"current is null?"}
    D -->|Yes| E["Return previous"]
    D -->|No| F["next = current.next"]
    F --> G["current.next = previous"]
    G --> H["previous = current"]
    H --> I["current = next"]
    I --> D
```

# 🗁 Complexity Analysis

Let `n` represent the number of nodes.

**Time complexity: O(n)**

Every node is visited exactly once.

**Auxiliary space complexity: O(1)**

The algorithm uses a fixed number of references regardless of the list size.

The reversal is performed in place without allocating additional nodes.

# 🗁 Recursive Reversal

Recursive reversal uses the call stack to reverse the linked list.

Instead of manually traversing and changing every reference in a loop, the algorithm recursively reaches the final node and then reverses the connections while returning from recursive calls.

The key idea is:

* Recursively reverse the remaining list.
* Connect the current node's successor back to the current node.
* Disconnect the current node from its original successor.
* Return the new head.

# 🗁 Recursive Reversal Algorithm

For a singly linked list:

```text
10 -> 20 -> 30 -> null
```

The recursive calls move toward the final node:

```text
reverse(10)
  reverse(20)
    reverse(30)
```

When the recursion reaches the last node, it starts reversing connections during stack unwinding.

The result becomes:

```text
30 -> 20 -> 10 -> null
```

# 🗁 TypeScript Implementation

```typescript
function reverseRecursive<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  if (head === null || head.next === null) {
    return head;
  }

  const newHead = reverseRecursive(head.next);

  head.next.next = head;
  head.next = null;

  return newHead;
}
```

# 🗁 Understanding the Recursive Implementation

Consider:

```text
10 -> 20 -> 30 -> null
```

The recursive calls continue until node `30` is reached.

The base case returns node `30` as the new head.

During unwinding:

**At node 20**

```typescript
head.next.next = head;
```

This changes:

```text
20 -> 30
```

into:

```text
30 -> 20
```

Then:

```typescript
head.next = null;
```

Disconnects the original forward reference.

**At node 10**

The same operations change the remaining connection:

```text
30 -> 20 -> 10 -> null
```

The new head is returned through every recursive call.

# 🗁 Recursive Reversal Flowchart

```mermaid
flowchart TD
    A["reverse(head)"] --> B{"head is null or head.next is null?"}
    B -->|Yes| C["Return head"]
    B -->|No| D["newHead = reverse(head.next)"]
    D --> E["head.next.next = head"]
    E --> F["head.next = null"]
    F --> G["Return newHead"]
```

# 🗁 Recursive Complexity Analysis

Let `n` represent the number of nodes.

**Time complexity: O(n)**

Each node participates in one recursive call and a constant amount of reference manipulation.

**Auxiliary space complexity: O(n)**

Each recursive call consumes call-stack space. The recursion depth is proportional to the number of nodes.

Unlike iterative reversal, recursive reversal can encounter a call-stack limit for sufficiently large lists.

# 🗁 Reversing a Doubly Linked List

A doubly linked list contains two references per node:

* `next`: Points to the successor.
* `prev`: Points to the predecessor.

Reversing a doubly linked list requires swapping these references for every node.

Before:

```text
null <- 10 <-> 20 <-> 30 -> null
```

After:

```text
null <- 30 <-> 20 <-> 10 -> null
```

# 🗁 TypeScript Implementation

```typescript
class DoublyNode<T> {
  public prev: DoublyNode<T> | null = null;
  public next: DoublyNode<T> | null = null;

  constructor(public data: T) {}
}

function reverseDoubly<T>(
  head: DoublyNode<T> | null
): DoublyNode<T> | null {
  let current = head;
  let newHead: DoublyNode<T> | null = null;

  while (current !== null) {
    const originalNext = current.next;

    current.next = current.prev;
    current.prev = originalNext;

    newHead = current;
    current = originalNext;
  }

  return newHead;
}
```

The algorithm preserves the original successor before swapping references so that traversal can continue in the original direction.

If the list also maintains a tail reference, the caller must update its head and tail after reversal.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Reversing a Linked List with Head and Tail References

A list implementation may maintain both `head` and `tail`.

After reversal:

* The old head becomes the new tail.
* The old tail becomes the new head.

Example:

```typescript
interface LinkedListState<T> {
  head: ListNode<T> | null;
  tail: ListNode<T> | null;
  length: number;
}

function reverseLinkedList<T>(
  state: LinkedListState<T>
): void {
  let previous: ListNode<T> | null = null;
  let current = state.head;

  state.tail = state.head;

  while (current !== null) {
    const next = current.next;

    current.next = previous;

    previous = current;
    current = next;
  }

  state.head = previous;
}
```

The list length does not change because reversal only modifies node connections.

For an empty list, both head and tail remain `null`.

For a single-node list, head and tail continue to reference the same node.

# 🗁 Reversing a Sublist

Sometimes only a portion of a linked list needs to be reversed.

For example, reverse the nodes from position `2` through position `4`:

```text
Before:

10 -> 20 -> 30 -> 40 -> 50 -> null

After:

10 -> 40 -> 30 -> 20 -> 50 -> null
```

The following implementation uses one-based positions and modifies the original list in place.

```typescript
function reverseBetween<T>(
  head: ListNode<T> | null,
  left: number,
  right: number
): ListNode<T> | null {
  if (
    head === null ||
    left < 1 ||
    right < left
  ) {
    return head;
  }

  const dummy = new ListNode<T>(
    undefined as T
  );

  dummy.next = head;

  let before = dummy;

  for (let i = 1; i < left; i++) {
    if (before.next === null) {
      return head;
    }

    before = before.next;
  }

  let current = before.next;

  if (current === null) {
    return head;
  }

  for (let i = 0; i < right - left; i++) {
    const moving = current.next;

    if (moving === null) {
      return head;
    }

    current.next = moving.next;
    moving.next = before.next;
    before.next = moving;
  }

  return dummy.next;
}
```

The dummy node simplifies handling the case where the sublist begins at the original head.

The algorithm repeatedly moves the node immediately after `current` to the beginning of the selected sublist.

**Complexity:**

* Time: O(n), including traversal to the selected positions.
* Auxiliary space: O(1).

# 🗁 Reversal Invariants

An invariant is a condition that remains true during an algorithm's execution.

For iterative reversal, important invariants include:

* `previous` points to the already reversed portion.
* `current` points to the first unprocessed node.
* The unprocessed portion retains its original forward connections.
* No unprocessed nodes are lost because the successor is saved before changing a reference.

The conceptual structure is:

```text
Reversed portion       Unprocessed portion

null <- 10 <- 20       30 -> 40 -> null
             ^         ^
          previous   current
```

Maintaining these conditions ensures that every node is processed exactly once.

# 🗁 Common Mistakes

**Overwriting the successor before saving it**

Incorrect:

```typescript
current.next = previous;
current = current.next;
```

After changing `current.next`, the original successor is lost.

Correct:

```typescript
const next = current.next;

current.next = previous;
current = next;
```

**Returning the original head**

After reversal, the original head becomes the tail.

The new head is the original final node, represented by `previous`.

**Forgetting to update the tail**

A list maintaining a tail reference must update it after reversal.

**Forgetting to terminate the old head**

The original head must eventually point to `null` in a linear singly linked list.

**Incorrect recursive pointer updates**

The recursive approach must disconnect the original forward reference after reversing the connection.

**Ignoring empty and single-node lists**

Both cases should work without special external handling.

**Using recursion for extremely large lists without considering stack depth**

The recursive approach requires O(n) call-stack space. Iterative reversal is generally more suitable for very large lists.

# 🗁 Iterative vs Recursive Reversal

| Property | Iterative | Recursive |
|---|---|---|
| Time complexity | O(n) | O(n) |
| Auxiliary space | O(1) | O(n) |
| Uses call stack | No recursion | Yes |
| In-place | Yes | Yes |
| Large-list suitability | Generally better | Limited by stack depth |
| Implementation style | Loop-based | Function calls |

Both approaches reverse the same sequence of node connections, but their memory usage differs.

# 🗁 Applications of Linked List Reversal

Linked list reversal is useful in several algorithmic problems:

* Reversing a sequence without allocating another list.
* Checking whether a linked list is a palindrome.
* Reversing nodes in groups of a specified size.
* Reversing a selected range of nodes.
* Implementing certain undo and navigation operations.
* Solving problems involving symmetric traversal.
* Understanding pointer manipulation and reference invariants.

# 🗁 Testing Linked List Reversal

A reversal implementation should be tested against different list sizes and structures.

```typescript
function createList<T>(
  values: T[]
): ListNode<T> | null {
  let head: ListNode<T> | null = null;
  let tail: ListNode<T> | null = null;

  for (const value of values) {
    const node = new ListNode(value);

    if (head === null) {
      head = node;
      tail = node;
    } else {
      tail!.next = node;
      tail = node;
    }
  }

  return head;
}

function toArray<T>(
  head: ListNode<T> | null
): T[] {
  const result: T[] = [];
  let current = head;

  while (current !== null) {
    result.push(current.data);
    current = current.next;
  }

  return result;
}

const original = createList([10, 20, 30, 40]);

const reversed = reverseList(original);

console.log(toArray(reversed));
// [40, 30, 20, 10]
```

Important test cases:

| Input | Expected Reversed Output |
|---|---|
| `[]` | `[]` |
| `[10]` | `[10]` |
| `[10, 20]` | `[20, 10]` |
| `[10, 20, 30]` | `[30, 20, 10]` |
| `[10, 20, 30, 40]` | `[40, 30, 20, 10]` |

Also verify that:

* The number of nodes remains unchanged.
* No node is lost.
* No unintended cycle is introduced.
* The new tail points to `null`.
* The head and tail references are correct.

# 🗁 Key Takeaways

* Linked list reversal changes node connections rather than moving elements.
* Iterative reversal uses `previous`, `current`, and `next`.
* Iterative reversal takes O(n) time and O(1) auxiliary space.
* Recursive reversal takes O(n) time and O(n) auxiliary space.
* Doubly linked-list reversal swaps each node's `prev` and `next` references.
* Sublist reversal modifies only the selected range.
* Saving the original successor before changing a reference is essential.
* Head and tail references must be updated consistently.
* Invariants help prove that the algorithm does not lose nodes or create unintended connections.

# 🗁 Practice Exercises

* Reverse a singly linked list iteratively.
* Reverse a singly linked list recursively.
* Reverse a doubly linked list.
* Reverse a linked list using a head and tail reference.
* Reverse a linked list between two positions.
* Reverse a linked list in groups of `k` nodes.
* Reverse the first `k` nodes of a linked list.
* Reverse a linked list without modifying node data.
* Compare iterative and recursive implementations using large inputs.
* Write tests that verify node count, head, tail, and reference integrity.
