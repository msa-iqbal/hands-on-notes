# Linked List Problems

Linked list problems combine node traversal, reference manipulation, insertion, deletion, reversal, and pointer-based techniques to solve practical algorithmic challenges.

Understanding individual linked-list operations is important, but solving problems requires recognizing patterns and selecting an appropriate algorithm.

This document covers common linked-list problems, their TypeScript implementations, algorithmic reasoning, and complexity analysis.

# 🗁 Problem-Solving Patterns

Most linked-list problems can be approached using a small set of recurring techniques.

| Pattern | Purpose |
|---|---|
| Traversal | Visit every node |
| Dummy node | Simplify boundary operations |
| Fast and slow pointers | Find middle nodes and detect cycles |
| Reversal | Change node connection directions |
| Two-pointer gap | Find positions relative to the end |
| Reference comparison | Detect shared nodes |
| Merge | Combine multiple sorted lists |
| Hash set | Track previously visited nodes |

Recognizing these patterns helps reduce unnecessary complexity.

# 🗁 Common TypeScript Node Structure

The following generic node structure is used throughout this document.

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}
```

A helper function creates a linked list from an array.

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
```

Another helper converts a linked list into an array.

```typescript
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
```

# 🗁 Reverse a Linked List

**Problem:** Given the head of a singly linked list, reverse the list and return the new head.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> null

Output:

40 -> 30 -> 20 -> 10 -> null
```

**Approach:** Use three references:

* `previous` stores the reversed portion.
* `current` stores the current node.
* `next` preserves the remaining unprocessed list.

Implementation:

```typescript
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

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Find the Middle of a Linked List

**Problem:** Find the middle node of a singly linked list.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50 -> null

Output:

30
```

**Approach:** Use fast and slow pointers.

```typescript
function findMiddle<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow!.next;
    fast = fast.next.next;
  }

  return slow;
}
```

For an even number of nodes, this implementation returns the second middle node.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Detect a Cycle in a Linked List

**Problem:** Determine whether a linked list contains a cycle.

Example:

```text
10 -> 20 -> 30 -> 40
      ^              |
      |______________|
```

**Approach:** Apply Floyd's cycle detection algorithm.

```typescript
function hasCycle<T>(
  head: ListNode<T> | null
): boolean {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow!.next;
    fast = fast.next.next;

    if (slow === fast) {
      return true;
    }
  }

  return false;
}
```

The algorithm compares node references rather than node values.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Find the Starting Point of a Cycle

**Problem:** Return the node where a cycle begins. Return `null` if no cycle exists.

**Approach:**

1. Detect a collision using fast and slow pointers.
2. Move one pointer to the head.
3. Advance both pointers one node at a time.
4. Return the node where they meet.

```typescript
function detectCycleStart<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow!.next;
    fast = fast.next.next;

    if (slow === fast) {
      let pointer = head;

      while (pointer !== slow) {
        pointer = pointer!.next;
        slow = slow!.next;
      }

      return pointer;
    }
  }

  return null;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Find the Nth Node from the End

**Problem:** Find the Nth node from the end of a linked list.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50 -> null

n = 2

Output:

40
```

**Approach:** Maintain a gap of `n` nodes between two pointers.

```typescript
function nthFromEnd<T>(
  head: ListNode<T> | null,
  n: number
): ListNode<T> | null {
  if (n <= 0) {
    return null;
  }

  let slow = head;
  let fast = head;

  for (let i = 0; i < n; i++) {
    if (fast === null) {
      return null;
    }

    fast = fast.next;
  }

  while (fast !== null) {
    slow = slow!.next;
    fast = fast.next;
  }

  return slow;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Remove the Nth Node from the End

**Problem:** Remove the Nth node from the end of a linked list and return the updated head.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50 -> null

n = 2

Output:

10 -> 20 -> 30 -> 50 -> null
```

**Approach:** Use two pointers with a dummy node.

```typescript
function removeNthFromEnd<T>(
  head: ListNode<T> | null,
  n: number
): ListNode<T> | null {
  if (n <= 0) {
    return head;
  }

  const dummy = new ListNode<T>(
    undefined as T
  );

  dummy.next = head;

  let slow = dummy;
  let fast = dummy;

  for (let i = 0; i < n; i++) {
    if (fast.next === null) {
      return head;
    }

    fast = fast.next;
  }

  while (fast.next !== null) {
    slow = slow.next!;
    fast = fast.next;
  }

  const removed = slow.next!;

  slow.next = removed.next;
  removed.next = null;

  return dummy.next;
}
```

The dummy node makes it possible to remove the original head without a separate deletion branch.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Merge Two Sorted Linked Lists

**Problem:** Merge two sorted singly linked lists into one sorted linked list.

Example:

```text
List A:

10 -> 30 -> 50 -> null

List B:

20 -> 40 -> 60 -> null

Merged:

10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
```

**Approach:** Compare the current nodes of both lists and attach the smaller node to the result.

A dummy node simplifies construction.

```typescript
function mergeSortedLists<T>(
  first: ListNode<T> | null,
  second: ListNode<T> | null,
  compare: (a: T, b: T) => number
): ListNode<T> | null {
  const dummy = new ListNode<T>(
    undefined as T
  );

  let tail = dummy;

  while (first !== null && second !== null) {
    if (compare(first.data, second.data) <= 0) {
      tail.next = first;
      first = first.next;
    } else {
      tail.next = second;
      second = second.next;
    }

    tail = tail.next;
  }

  tail.next = first ?? second;

  return dummy.next;
}
```

Usage:

```typescript
const first = createList([10, 30, 50]);
const second = createList([20, 40, 60]);

const merged = mergeSortedLists(
  first,
  second,
  (a, b) => a - b
);

console.log(toArray(merged));
// [10, 20, 30, 40, 50, 60]
```

This implementation reuses existing nodes rather than allocating replacement nodes.

The input lists should be independent and acyclic.

**Complexity:**

* Time: O(n + m).
* Auxiliary space: O(1).

Here, `n` and `m` are the lengths of the two input lists.

# 🗁 Merge K Sorted Linked Lists

**Problem:** Merge multiple sorted linked lists into one sorted linked list.

Example:

```text
List A: 10 -> 40
List B: 20 -> 50
List C: 30 -> 60

Output:

10 -> 20 -> 30 -> 40 -> 50 -> 60
```

A min-heap is an efficient approach.

The heap stores the current smallest available node from each list.

```typescript
function mergeKSortedLists<T>(
  lists: Array<ListNode<T> | null>,
  compare: (a: T, b: T) => number
): ListNode<T> | null {
  type Entry = {
    node: ListNode<T>;
    listIndex: number;
  };

  const heap: Entry[] = [];

  function push(entry: Entry): void {
    heap.push(entry);

    let index = heap.length - 1;

    while (index > 0) {
      const parent = Math.floor((index - 1) / 2);

      if (
        compare(
          heap[parent].node.data,
          heap[index].node.data
        ) <= 0
      ) {
        break;
      }

      [heap[parent], heap[index]] =
        [heap[index], heap[parent]];

      index = parent;
    }
  }

  function pop(): Entry | undefined {
    if (heap.length === 0) {
      return undefined;
    }

    const result = heap[0];
    const last = heap.pop()!;

    if (heap.length > 0) {
      heap[0] = last;

      let index = 0;

      while (true) {
        const left = index * 2 + 1;
        const right = index * 2 + 2;

        let smallest = index;

        if (
          left < heap.length &&
          compare(
            heap[left].node.data,
            heap[smallest].node.data
          ) < 0
        ) {
          smallest = left;
        }

        if (
          right < heap.length &&
          compare(
            heap[right].node.data,
            heap[smallest].node.data
          ) < 0
        ) {
          smallest = right;
        }

        if (smallest === index) {
          break;
        }

        [heap[index], heap[smallest]] =
          [heap[smallest], heap[index]];

        index = smallest;
      }
    }

    return result;
  }

  lists.forEach((node, listIndex) => {
    if (node !== null) {
      push({ node, listIndex });
    }
  });

  const dummy = new ListNode<T>(
    undefined as T
  );

  let tail = dummy;

  while (heap.length > 0) {
    const entry = pop()!;
    const node = entry.node;

    const next = node.next;

    tail.next = node;
    tail = node;

    const listIndex = entry.listIndex;

    if (next !== null) {
      push({
        node: next,
        listIndex
      });
    }
  }

  tail.next = null;

  return dummy.next;
}
```

**Complexity:**

Let:

* `k` be the number of lists.
* `N` be the total number of nodes.

Each node is inserted into and removed from a heap containing at most `k` entries.

* Time: O(N log k).
* Auxiliary space: O(k).

The heap stores references to nodes, not copies of all node values.

# 🗁 Find the Intersection of Two Linked Lists

**Problem:** Determine whether two singly linked lists share a node.

Intersection means both lists contain a reference to the exact same node object.

Equal values alone do not establish an intersection.

Example:

```text
List A:

10 -> 20 \
         40 -> 50 -> null
List B: 30 /
```

Both lists share the same nodes containing `40` and `50`.

**Approach:** Use two pointers that switch to the opposite list after reaching the end.

```typescript
function getIntersection<T>(
  headA: ListNode<T> | null,
  headB: ListNode<T> | null
): ListNode<T> | null {
  let pointerA = headA;
  let pointerB = headB;

  while (pointerA !== pointerB) {
    pointerA =
      pointerA === null
        ? headB
        : pointerA.next;

    pointerB =
      pointerB === null
        ? headA
        : pointerB.next;
  }

  return pointerA;
}
```

Each pointer traverses both lists, so their total traversal distances become equal.

They either meet at the shared node or both reach `null`.

**Complexity:**

* Time: O(n + m).
* Auxiliary space: O(1).

This implementation assumes both lists are acyclic.

# 🗁 Check Whether a Linked List Is a Palindrome

**Problem:** Determine whether the node values read from the beginning and end are identical.

Example:

```text
Input:

10 -> 20 -> 30 -> 20 -> 10

Output:

true
```

**Approach:**

1. Find the middle node.
2. Reverse the second half.
3. Compare both halves.
4. Restore the second half.

```typescript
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

function isPalindrome<T>(
  head: ListNode<T> | null
): boolean {
  if (head === null || head.next === null) {
    return true;
  }

  let slow = head;
  let fast = head;

  while (
    fast.next !== null &&
    fast.next.next !== null
  ) {
    slow = slow.next!;
    fast = fast.next.next;
  }

  const secondHalf = reverseList(slow.next);

  slow.next = secondHalf;

  let first: ListNode<T> | null = head;
  let second = secondHalf;

  let result = true;

  while (second !== null) {
    if (first!.data !== second.data) {
      result = false;
      break;
    }

    first = first!.next;
    second = second.next;
  }

  slow.next = reverseList(secondHalf);

  return result;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

This implementation uses strict equality for values. For objects or custom data types, a comparison function may be more appropriate.

# 🗁 Remove Duplicates from a Sorted Linked List

**Problem:** Remove repeated values from a sorted linked list while preserving one occurrence of each value.

Example:

```text
Input:

10 -> 10 -> 20 -> 30 -> 30 -> 40

Output:

10 -> 20 -> 30 -> 40
```

Because the list is sorted, duplicate values appear consecutively.

```typescript
function removeSortedDuplicates<T>(
  head: ListNode<T> | null,
  equals: (a: T, b: T) => boolean
): ListNode<T> | null {
  let current = head;

  while (current !== null && current.next !== null) {
    if (equals(current.data, current.next.data)) {
      const duplicate = current.next;

      current.next = duplicate.next;
      duplicate.next = null;
    } else {
      current = current.next;
    }
  }

  return head;
}
```

Usage:

```typescript
const list = createList([10, 10, 20, 30, 30, 40]);

const result = removeSortedDuplicates(
  list,
  (a, b) => a === b
);

console.log(toArray(result));
// [10, 20, 30, 40]
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Remove All Duplicate Values from a Sorted Linked List

**Problem:** Remove every value that appears more than once.

Example:

```text
Input:

10 -> 10 -> 20 -> 30 -> 30 -> 40

Output:

20 -> 40
```

The difference from the previous problem is that repeated values are removed entirely.

```typescript
function removeAllDuplicates<T>(
  head: ListNode<T> | null,
  equals: (a: T, b: T) => boolean
): ListNode<T> | null {
  const dummy = new ListNode<T>(
    undefined as T
  );

  dummy.next = head;

  let previous = dummy;
  let current = head;

  while (current !== null) {
    let duplicated = false;

    while (
      current.next !== null &&
      equals(current.data, current.next.data)
    ) {
      duplicated = true;

      const duplicate = current.next;
      current.next = duplicate.next;
      duplicate.next = null;
    }

    if (duplicated) {
      const removed = current;
      current = current.next;

      previous.next = current;
      removed.next = null;
    } else {
      previous = current;
      current = current.next;
    }
  }

  return dummy.next;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Rotate a Linked List

**Problem:** Rotate a linked list to the right by `k` positions.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50

k = 2

Output:

40 -> 50 -> 10 -> 20 -> 30
```

**Approach:**

1. Find the tail and list length.
2. Connect the tail to the head temporarily.
3. Reduce `k` using modulo the list length.
4. Find the new tail.
5. Break the circular connection.

```typescript
function rotateRight<T>(
  head: ListNode<T> | null,
  k: number
): ListNode<T> | null {
  if (head === null || head.next === null || k <= 0) {
    return head;
  }

  let length = 1;
  let tail = head;

  while (tail.next !== null) {
    tail = tail.next;
    length++;
  }

  const rotation = k % length;

  if (rotation === 0) {
    return head;
  }

  tail.next = head;

  const stepsToNewTail = length - rotation;

  let newTail = head;

  for (let i = 1; i < stepsToNewTail; i++) {
    newTail = newTail.next!;
  }

  const newHead = newTail.next;

  newTail.next = null;

  return newHead;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

The temporary circular connection must always be broken before returning.

# 🗁 Swap Nodes in Pairs

**Problem:** Swap every two adjacent nodes without changing their stored values.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50

Output:

20 -> 10 -> 40 -> 30 -> 50
```

**Approach:** Use a dummy node and modify the connections of each pair.

```typescript
function swapPairs<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  const dummy = new ListNode<T>(
    undefined as T
  );

  dummy.next = head;

  let previous = dummy;

  while (
    previous.next !== null &&
    previous.next.next !== null
  ) {
    const first = previous.next;
    const second = first.next!;

    first.next = second.next;
    second.next = first;
    previous.next = second;

    previous = first;
  }

  return dummy.next;
}
```

An unpaired final node remains in its original position.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Reverse Nodes in Groups of K

**Problem:** Reverse every consecutive group of `k` nodes.

Example:

```text
Input:

10 -> 20 -> 30 -> 40 -> 50 -> 60

k = 3

Output:

30 -> 20 -> 10 -> 60 -> 50 -> 40
```

If the remaining group contains fewer than `k` nodes, this implementation leaves it unchanged.

```typescript
function reverseKGroup<T>(
  head: ListNode<T> | null,
  k: number
): ListNode<T> | null {
  if (head === null || k <= 1) {
    return head;
  }

  const dummy = new ListNode<T>(
    undefined as T
  );

  dummy.next = head;

  let groupPrevious = dummy;

  while (true) {
    let kth: ListNode<T> | null = groupPrevious;

    for (let i = 0; i < k && kth !== null; i++) {
      kth = kth.next;
    }

    if (kth === null) {
      break;
    }

    const groupNext = kth.next;

    let previous = groupNext;
    let current = groupPrevious.next;

    while (current !== groupNext) {
      const next = current!.next;

      current!.next = previous;
      previous = current;
      current = next;
    }

    const oldGroupHead = groupPrevious.next!;

    groupPrevious.next = kth;
    groupPrevious = oldGroupHead;
  }

  return dummy.next;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

Each node is visited and relinked a constant number of times.

# 🗁 Partition a Linked List Around a Value

**Problem:** Rearrange a linked list so that nodes with values less than a pivot appear before nodes with values greater than or equal to the pivot.

Example:

```text
Input:

30 -> 10 -> 40 -> 20 -> 50

pivot = 30

Possible output:

10 -> 20 -> 30 -> 40 -> 50
```

The relative order within each partition can be preserved.

```typescript
function partitionList(
  head: ListNode<number> | null,
  pivot: number
): ListNode<number> | null {
  const beforeDummy = new ListNode(0);
  const afterDummy = new ListNode(0);

  let beforeTail = beforeDummy;
  let afterTail = afterDummy;

  let current = head;

  while (current !== null) {
    const next = current.next;

    current.next = null;

    if (current.data < pivot) {
      beforeTail.next = current;
      beforeTail = current;
    } else {
      afterTail.next = current;
      afterTail = current;
    }

    current = next;
  }

  beforeTail.next = afterDummy.next;

  return beforeDummy.next;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

The implementation reuses existing nodes and preserves their relative order within each partition.

# 🗁 Add Two Numbers Represented by Linked Lists

**Problem:** Each linked list represents a non-negative integer, with digits stored in reverse order.

Example:

```text
First number:

2 -> 4 -> 3

Represents 342.

Second number:

5 -> 6 -> 4

Represents 465.

Result:

7 -> 0 -> 8

Represents 807.
```

**Approach:** Add corresponding digits while maintaining a carry.

```typescript
function addTwoNumbers(
  first: ListNode<number> | null,
  second: ListNode<number> | null
): ListNode<number> | null {
  const dummy = new ListNode(0);

  let tail = dummy;
  let carry = 0;

  while (
    first !== null ||
    second !== null ||
    carry > 0
  ) {
    const a = first?.data ?? 0;
    const b = second?.data ?? 0;

    const sum = a + b + carry;

    carry = Math.floor(sum / 10);

    tail.next = new ListNode(sum % 10);
    tail = tail.next;

    first = first?.next ?? null;
    second = second?.next ?? null;
  }

  return dummy.next;
}
```

**Complexity:**

Let `n` and `m` be the lengths of the input lists.

* Time: O(max(n, m)).
* Auxiliary space: O(max(n, m)) for the result nodes.

The algorithm assumes every input node contains a valid decimal digit.

# 🗁 Sort a Linked List

**Problem:** Sort a singly linked list in ascending order.

Merge sort is particularly suitable for linked lists because it does not require random access to elements.

The algorithm:

1. Finds the middle of the list.
2. Splits the list into two halves.
3. Recursively sorts both halves.
4. Merges the sorted halves.

```typescript
function sortList(
  head: ListNode<number> | null
): ListNode<number> | null {
  if (head === null || head.next === null) {
    return head;
  }

  let slow = head;
  let fast = head;
  let previous: ListNode<number> | null = null;

  while (fast !== null && fast.next !== null) {
    previous = slow;
    slow = slow.next!;
    fast = fast.next.next;
  }

  previous!.next = null;

  const left = sortList(head);
  const right = sortList(slow);

  return mergeSortedLists(
    left,
    right,
    (a, b) => a - b
  );
}
```

**Complexity:**

* Time: O(n log n).
* Auxiliary space: O(log n) for the recursive call stack.

The merge operation reuses existing nodes. The recursive depth is logarithmic because the list is divided approximately in half at every level.

# 🗁 Problem-Solving Decision Guide

The following guide helps identify which technique to use.

```mermaid
flowchart TD
    A["Linked List Problem"] --> B{"What is required?"}

    B -->|Reverse nodes| C["Iterative or recursive reversal"]
    B -->|Find middle| D["Fast and slow pointers"]
    B -->|Detect cycle| E["Floyd's cycle detection"]
    B -->|Find position from end| F["Two pointers with a fixed gap"]
    B -->|Combine sorted lists| G["Merge two sorted lists"]
    B -->|Find shared node| H["Reference-based two pointers"]
    B -->|Remove boundary nodes| I["Dummy node and traversal"]
    B -->|Sort list| J["Merge sort"]
    B -->|Rearrange groups| K["Reference manipulation"]
    B -->|Track visited nodes| L["Hash set"]
```

# 🗁 Complexity Summary

Let:

* `n` be the length of one linked list.
* `m` be the length of another linked list.
* `k` be the number of sorted lists.
* `N` be the total number of nodes across multiple lists.

| Problem | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Reverse linked list | O(n) | O(1) |
| Find middle | O(n) | O(1) |
| Detect cycle | O(n) | O(1) |
| Find cycle start | O(n) | O(1) |
| Find Nth from end | O(n) | O(1) |
| Remove Nth from end | O(n) | O(1) |
| Merge two sorted lists | O(n + m) | O(1) |
| Merge K sorted lists | O(N log k) | O(k) |
| Find intersection | O(n + m) | O(1) |
| Check palindrome | O(n) | O(1) |
| Remove sorted duplicates | O(n) | O(1) |
| Rotate list | O(n) | O(1) |
| Swap pairs | O(n) | O(1) |
| Reverse K groups | O(n) | O(1) |
| Partition list | O(n) | O(1) |
| Add two numbers | O(max(n, m)) | O(max(n, m)) |
| Sort linked list | O(n log n) | O(log n) |

# 🗁 Testing Linked List Algorithms

Linked-list algorithms should be tested against boundary cases, not only ordinary inputs.

Important test categories include:

**Empty list**

```text
null
```

**Single-node list**

```text
10 -> null
```

**Two-node list**

```text
10 -> 20 -> null
```

**Odd-length list**

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
```

**Even-length list**

```text
10 -> 20 -> 30 -> 40 -> null
```

**Duplicate values**

```text
10 -> 10 -> 20 -> 20 -> 30 -> null
```

**Negative values**

```text
-10 -> -5 -> 0 -> 5 -> 10 -> null
```

**Cyclic list**

```text
10 -> 20 -> 30 -> 40
      ^              |
      |______________|
```

**Shared nodes**

Two different list heads that eventually reference the same node objects.

# 🗁 Structural Invariants

An invariant is a property that must remain valid while an algorithm operates.

For a standard singly linked list:

* The final node points to `null`.
* Every reachable node is connected through `next`.
* A non-cyclic list contains no repeated node references during traversal.
* The stored length matches the number of reachable nodes.
* The head references the first node.
* The tail references the final node when a tail reference is maintained.

For a circular linked list:

* The tail points back to the head.
* A non-empty list has no `null` successor along its circular chain.

When modifying node connections, verify these properties to detect lost nodes, incorrect boundaries, and unintended cycles.

# 🗁 Common Problem-Solving Mistakes

* Comparing values instead of references when detecting intersections.
* Forgetting to save the successor before changing a node's connection.
* Failing to update the head when removing or replacing the first node.
* Forgetting to terminate a newly rearranged list.
* Mishandling an even-length list when finding its middle.
* Ignoring invalid values of `n` or `k`.
* Creating an unintended cycle during rotation or reversal.
* Assuming two lists are independent when they share nodes.
* Forgetting to restore modified nodes after a palindrome check.
* Using recursive solutions without considering call-stack space.

# 🗁 Best Practices

* Identify the required output before choosing an algorithm.
* Draw the original and expected linked-list structures.
* Use dummy nodes to simplify boundary operations.
* Use fast and slow pointers for middle-node and cycle problems.
* Use fixed-gap pointers for positions relative to the end.
* Preserve successor references before changing connections.
* Compare node identity when detecting shared nodes.
* Validate empty, single-node, and invalid-input cases.
* Analyze both time and auxiliary space complexity.
* Verify that every original node is preserved when the problem requires in-place modification.

# 🗁 Key Takeaways

* Linked-list problems are primarily about traversal and reference manipulation.
* Fast and slow pointers solve several problems in O(n) time and O(1) auxiliary space.
* Dummy nodes simplify insertion, deletion, merging, and boundary handling.
* Reversal is a reusable technique for palindrome checks and group reversal.
* Merging sorted lists is a foundation for linked-list merge sort.
* Node identity is different from node value equality.
* In-place algorithms can avoid allocating additional node objects.
* Structural invariants help maintain correctness.
* Choosing the right pattern is often more important than writing more code.

# 🗁 Practice Exercises

* Reverse a singly linked list.
* Find the first and second middle nodes.
* Detect a cycle and return its starting node.
* Calculate the length of a cycle.
* Remove the Nth node from the end.
* Merge two sorted linked lists.
* Merge K sorted linked lists using a min-heap.
* Find the intersection of two linked lists.
* Check whether a linked list is a palindrome.
* Remove duplicate values from a sorted list.
* Remove all values that occur more than once.
* Rotate a linked list by `k` positions.
* Swap nodes in pairs without swapping their data.
* Reverse nodes in groups of `k`.
* Partition a list around a pivot.
* Add two numbers represented by linked lists.
* Sort a linked list using merge sort.
* Write unit tests for empty, single-node, cyclic, and shared-node structures.
