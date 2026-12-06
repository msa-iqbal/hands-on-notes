# Fast and Slow Pointers

Fast and slow pointers are a linked-list traversal technique that uses two references moving through a data structure at different speeds.

The technique is also known as the **Floyd's Tortoise and Hare algorithm** when used for cycle detection.

It is especially useful for solving problems involving:

* Detecting cycles in linked lists.
* Finding the middle node.
* Finding the starting point of a cycle.
* Determining whether a linked list has a cycle.
* Finding the Nth node from the end.
* Detecting certain structural patterns without additional memory.

The main advantage is that many problems can be solved in O(n) time and O(1) auxiliary space.

# 🗁 Understanding Fast and Slow Pointers

The technique uses two references:

* **Slow pointer:** Moves one node at a time.
* **Fast pointer:** Moves two nodes at a time.

Both pointers usually start at the head of the linked list.

Example:

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
 ^     ^
slow  fast
```

After one iteration:

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
       ^          ^
      slow       fast
```

After another iteration:

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
              ^                    ^
             slow                 fast
```

Because the fast pointer moves twice as quickly, it can reach the end while the slow pointer is near the middle.

# 🗁 Basic Implementation

```typescript
class ListNode<T> {
  public next: ListNode<T> | null = null;

  constructor(public data: T) {}
}

function traverseWithTwoPointers<T>(
  head: ListNode<T> | null
): void {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow!.next;
    fast = fast.next.next;
  }

  console.log("Slow pointer:", slow?.data);
  console.log("Fast pointer:", fast?.data);
}
```

The loop condition ensures that the fast pointer can safely move two nodes forward.

# 🗁 Finding the Middle Node

Finding the middle node is one of the most common applications of fast and slow pointers.

The algorithm moves:

* Slow pointer by one node.
* Fast pointer by two nodes.

When the fast pointer reaches the end, the slow pointer identifies the middle node.

Example with an odd number of nodes:

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
              ^
             slow
```

Example with an even number of nodes:

```text
10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
                   ^
                  slow
```

This implementation returns the second middle node when the list contains an even number of nodes.

# 🗁 TypeScript Implementation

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

Usage:

```typescript
const middle = findMiddle(head);

console.log(middle?.data);
```

For a list containing:

```text
10 -> 20 -> 30 -> 40 -> 50 -> null
```

The result is:

```text
30
```

For:

```text
10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
```

The result is:

```text
40
```

# 🗁 Finding the First Middle Node

For even-length lists, some problems require the first of the two middle nodes instead of the second.

The loop condition can be adjusted to stop one step earlier.

```typescript
function findFirstMiddle<T>(
  head: ListNode<T> | null
): ListNode<T> | null {
  let slow = head;
  let fast = head;

  while (
    fast?.next !== null &&
    fast?.next?.next !== null
  ) {
    slow = slow!.next;
    fast = fast.next.next;
  }

  return slow;
}
```

For:

```text
10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
```

The returned node contains:

```text
30
```

Choosing the correct middle-node convention is important because different algorithmic problems expect different results.

# 🗁 Cycle Detection

A cycle exists when a node's `next` reference points to a previously visited node instead of eventually reaching `null`.

Example:

```text
10 -> 20 -> 30 -> 40
      ^              |
      |______________|
```

In this structure, traversal never reaches `null`.

A normal traversal loop can therefore run indefinitely.

Fast and slow pointers can detect this cycle without storing visited nodes.

# 🗁 Floyd's Cycle Detection Algorithm

The algorithm works as follows:

1. Initialize slow and fast pointers at the head.
2. Move slow one node forward.
3. Move fast two nodes forward.
4. Compare their references.
5. If both point to the same node, a cycle exists.
6. If fast reaches `null`, no cycle exists.

The important detail is that the comparison must use node identity, not node data.

Two different nodes can contain equal values.

# 🗁 TypeScript Implementation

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

The expression:

```typescript
slow === fast
```

checks whether both references point to the exact same node object.

# 🗁 Cycle Detection Visualization

```mermaid
flowchart TD
    A["Initialize slow and fast at head"] --> B{"fast and fast.next exist?"}
    B -->|No| C["No cycle"]
    B -->|Yes| D["Move slow one step"]
    D --> E["Move fast two steps"]
    E --> F{"slow === fast?"}
    F -->|Yes| G["Cycle detected"]
    F -->|No| B
```

# 🗁 Why Fast and Slow Pointers Detect Cycles

When a linked list contains a cycle, the fast pointer moves through the cycle faster than the slow pointer.

The fast pointer gains one node per iteration relative to the slow pointer.

Eventually, the fast pointer catches up with the slow pointer inside the cycle.

This is similar to two runners moving around a circular track at different speeds.

Even if they start at different positions, the faster runner eventually catches the slower runner when both continue moving around the same circular path.

# 🗁 Finding the Starting Node of a Cycle

After detecting a cycle, Floyd's algorithm can identify the node where the cycle begins.

The procedure is:

1. Detect the collision point using fast and slow pointers.
2. Move one pointer back to the head.
3. Keep the other pointer at the collision point.
4. Move both pointers one node at a time.
5. Their next meeting point is the cycle's starting node.

# 🗁 TypeScript Implementation

```typescript
function findCycleStart<T>(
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

If no cycle exists, the function returns `null`.

If a cycle exists, it returns the exact node where the cycle begins.

# 🗁 Understanding Cycle Start Detection

Consider:

```text
10 -> 20 -> 30 -> 40 -> 50
           ^              |
           |______________|
```

Here:

* `10` is before the cycle.
* `30` is the cycle's starting node.
* `30 -> 40 -> 50 -> 30` forms the cycle.

After the first collision:

```text
head pointer:       10
collision pointer:  A node inside the cycle
```

Moving both pointers one node at a time eventually brings them to node `30`.

# 🗁 Mathematical Explanation

Let:

* `a` be the distance from the head to the cycle entrance.
* `b` be the distance from the cycle entrance to the collision point.
* `c` be the remaining distance from the collision point to the cycle entrance.
* `L = b + c` be the cycle length.

At the collision point, the fast pointer has traveled twice as far as the slow pointer.

Therefore:

\[
2(a+b) = a+b+kL
\]

where `k` is the number of complete additional cycle lengths traveled by the fast pointer.

Simplifying:

\[
a+b = kL
\]

Therefore:

\[
a = kL-b
\]

Since:

\[
L=b+c
\]

we get:

\[
a=(k-1)L+c
\]

This means that the distance from the head to the cycle entrance is equivalent to the distance from the collision point to the cycle entrance, modulo complete cycle lengths.

That is why moving one pointer from the head and another from the collision point at the same speed makes them meet at the cycle entrance.

# 🗁 Finding the Nth Node from the End

Fast and slow pointers can also find the Nth node from the end without calculating the linked-list length first.

The algorithm maintains a gap of `n` nodes between the two pointers.

Steps:

1. Initialize both pointers at the head.
2. Move the fast pointer forward `n` nodes.
3. Move both pointers one node at a time.
4. When fast reaches `null`, slow points to the Nth node from the end.

# 🗁 TypeScript Implementation

```typescript
function findNthFromEnd<T>(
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

Example:

```text
List:

10 -> 20 -> 30 -> 40 -> 50 -> null

n = 2
```

The second node from the end is:

```text
40
```

The algorithm returns the node containing `40`.

If `n` is greater than the list length, the function returns `null`.

# 🗁 Removing the Nth Node from the End

The same two-pointer technique can remove the Nth node from the end in one traversal.

A dummy node simplifies the removal of the head.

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

Example:

```text
Before:

10 -> 20 -> 30 -> 40 -> 50 -> null

Remove the 2nd node from the end:

After:

10 -> 20 -> 30 -> 50 -> null
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(1).

# 🗁 Palindrome Detection Using Fast and Slow Pointers

A palindrome linked list reads the same sequence of values from both directions.

Example:

```text
10 -> 20 -> 30 -> 20 -> 10
```

Fast and slow pointers help locate the middle of the list.

A common O(n)-time and O(1)-auxiliary-space approach is:

1. Find the middle using fast and slow pointers.
2. Reverse the second half.
3. Compare the first half with the reversed second half.
4. Optionally restore the original list.

# 🗁 TypeScript Implementation

```typescript
function reverseSecondHalf<T>(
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

  while (fast.next !== null && fast.next.next !== null) {
    slow = slow.next!;
    fast = fast.next.next;
  }

  let secondHalf = reverseSecondHalf(slow.next);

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

  slow.next = reverseSecondHalf(secondHalf);

  return result;
}
```

The implementation restores the original second half after comparison, including when a mismatch is found.

For applications where node structure must remain unchanged after checking, restoration is an important consideration.

# 🗁 Complexity Analysis

Let `n` represent the number of nodes.

| Operation | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Find middle node | O(n) | O(1) |
| Detect cycle | O(n) | O(1) |
| Find cycle start | O(n) | O(1) |
| Find Nth node from end | O(n) | O(1) |
| Remove Nth node from end | O(n) | O(1) |
| Check palindrome | O(n) | O(1) |

These algorithms use a constant number of references and do not require a collection of visited nodes.

# 🗁 Fast and Slow Pointers vs Hash Set

Cycle detection can also be implemented with a hash set that stores visited node references.

| Property | Fast and Slow Pointers | Hash Set |
|---|---|---|
| Time complexity | O(n) | O(n) expected |
| Auxiliary space | O(1) | O(n) |
| Detects a cycle | Yes | Yes |
| Finds cycle entrance | Yes, with additional steps | Yes |
| Requires extra collection | No | Yes |
| Suitable for memory-constrained algorithms | Yes | Less suitable |

Fast and slow pointers are generally preferable when constant auxiliary space is required.

A hash set can be simpler when the algorithm needs to identify previously visited nodes or collect traversal information.

# 🗁 Common Mistakes

* Comparing node values instead of node references during cycle detection.
* Accessing `fast.next.next` without checking whether `fast` and `fast.next` exist.
* Using the wrong loop condition when finding the first or second middle node.
* Moving the fast pointer by only one node.
* Forgetting that even-length lists have two middle nodes.
* Failing to validate `n` when finding or removing the Nth node from the end.
* Forgetting to restore the second half after palindrome detection when list preservation is required.
* Assuming a linked list is acyclic.
* Accidentally creating an infinite traversal loop when testing a cyclic list.

# 🗁 Best Practices

* Use node-reference equality for cycle detection.
* Check the fast pointer and its successor before advancing it by two nodes.
* Define whether the first or second middle node is expected.
* Validate input positions before modifying the list.
* Use a dummy node when boundary deletion becomes complicated.
* Prefer fast and slow pointers when constant auxiliary space is important.
* Keep cycle detection separate from ordinary traversal.
* Test empty, single-node, odd-length, even-length, and cyclic lists.

# 🗁 Key Takeaways

* Fast and slow pointers move through a linked list at different speeds.
* The slow pointer advances one node per iteration.
* The fast pointer advances two nodes per iteration.
* The technique finds the middle node in O(n) time and O(1) auxiliary space.
* Floyd's algorithm detects cycles using node-reference equality.
* The cycle entrance can be found after the initial collision.
* Maintaining a fixed gap between pointers helps find the Nth node from the end.
* The technique can support palindrome detection and other linked-list algorithms.
* Correct pointer movement and null checks are essential.

# 🗁 Practice Exercises

* Find the middle node of an odd-length linked list.
* Find the first middle node of an even-length linked list.
* Find the second middle node of an even-length linked list.
* Detect whether a linked list contains a cycle.
* Find the starting node of a cycle.
* Calculate the length of a cycle.
* Find the Nth node from the end.
* Remove the Nth node from the end.
* Determine whether a linked list is a palindrome.
* Find the intersection node of two linked lists.
* Compare fast-and-slow-pointer cycle detection with hash-set detection.
* Test all implementations with empty, single-node, and cyclic linked lists.
