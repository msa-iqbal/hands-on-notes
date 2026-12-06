# Two Pointers

The two-pointer technique is an algorithmic pattern that uses two indices or references to traverse a data structure while maintaining a relationship between their positions.

Instead of examining every possible pair independently, two pointers move according to specific conditions. This often reduces nested-loop solutions from \(O(n^2)\) to \(O(n)\).

The technique is especially useful for:

* Searching for pairs in sorted arrays.
* Finding elements with a target sum.
* Removing duplicates from sorted arrays.
* Reversing arrays and strings.
* Detecting palindromes.
* Merging sorted sequences.
* Partitioning arrays.
* Finding ranges that satisfy particular conditions.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the two-pointer technique.
* Recognize problems suitable for two pointers.
* Implement opposite-direction and same-direction pointers.
* Apply fast and slow pointers.
* Solve pair-searching and array-manipulation problems.
* Understand pointer movement and termination conditions.
* Analyze correctness and complexity.
* Recognize situations where two pointers are not appropriate.

# 🗁 Two-Pointer Fundamentals

Two pointers are two variables that represent positions in an array, string, linked list, or another sequential structure.

The pointers can move independently or according to a shared condition.

### 🖆 Basic Structure

```typescript
let left = 0;
let right = numbers.length - 1;

while (left < right) {
  // Process the elements at both positions.

  left++;
  right--;
}
```

The exact movement depends on the problem.

For example:

* Move `left` forward when its current value is too small.
* Move `right` backward when its current value is too large.
* Move both pointers when reversing an array.
* Move one pointer when searching for a target pair.

### 🖆 Why Two Pointers Work

A brute-force pair search examines every possible pair.

```typescript
function hasPairBruteForce(
  numbers: number[],
  target: number
): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] + numbers[j] === target) {
        return true;
      }
    }
  }

  return false;
}
```

Time complexity:

\[
O(n^2)
\]

If the array is sorted, two pointers can eliminate impossible pairs without checking every combination.

```typescript
function hasPairWithSum(
  numbers: number[],
  target: number
): boolean {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      return true;
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return false;
}
```

Time complexity:

\[
O(n)
\]

Auxiliary space:

\[
O(1)
\]

The improvement is possible because sorting establishes an ordering relationship between the elements.

# 🗁 Types of Two-Pointer Techniques

Two-pointer problems commonly use different pointer arrangements.

### 🖆 Opposite-Direction Pointers

Both pointers start at opposite ends and move toward each other.

```mermaid id="a0h2zm"
flowchart LR
    A["Index 0"] --- B["Index 1"]
    B --- C["Index 2"]
    C --- D["Index 3"]
    D --- E["Index 4"]
    A:::left
    E:::right
    classDef left fill:#2563eb,color:#fff
    classDef right fill:#16a34a,color:#fff
```

Typical applications:

* Pair sum in sorted arrays.
* Palindrome checking.
* Reversing an array.
* Container with most water.
* Partitioning sorted or unsorted sequences.

### 🖆 Same-Direction Pointers

Both pointers move from left to right, often at different speeds or for different purposes.

```mermaid id="w0xg72"
flowchart LR
    A["0"] --- B["1"] --- C["2"] --- D["3"] --- E["4"] --- F["5"]
    A -->|Slow pointer| C
    A -->|Fast pointer| D
```

Typical applications:

* Removing duplicates.
* In-place filtering.
* Merging sorted sequences.
* Detecting cycles in linked lists.
* Finding the middle of a linked list.

### 🖆 Fast and Slow Pointers

One pointer advances more quickly than the other.

For example:

* Slow pointer advances one step.
* Fast pointer advances two steps.

This pattern is especially useful for linked lists and cycle detection.

# 🗁 Opposite-Direction Two Pointers

Opposite-direction pointers are useful when elements at both ends provide information that allows the search space to shrink.

### 🖆 Pair Sum in a Sorted Array

Given a sorted array, find two distinct indices whose values sum to a target.

```typescript
function twoSumSorted(
  numbers: number[],
  target: number
): [number, number] | null {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      return [left, right];
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return null;
}
```

Example:

```typescript
twoSumSorted([1, 2, 4, 6, 8, 9], 10);

// [1, 5]
```

The selected values are `2` and `8`.

**Why pointer movement works:**

* If the sum is too small, moving `right` left would make the sum even smaller or equal because the array is sorted. Therefore, move `left` right.
* If the sum is too large, moving `left` right would make the sum even larger or equal. Therefore, move `right` left.

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The input must be sorted in ascending order.

### 🖆 Reverse an Array

Swap elements from opposite ends until the pointers meet.

```typescript
function reverseArray<T>(items: T[]): void {
  let left = 0;
  let right = items.length - 1;

  while (left < right) {
    [items[left], items[right]] = [
      items[right],
      items[left]
    ];

    left++;
    right--;
  }
}
```

Example:

```typescript
const values = [1, 2, 3, 4, 5];

reverseArray(values);

console.log(values);

// [5, 4, 3, 2, 1]
```

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The function modifies the original array.

### 🖆 Check Whether a String Is a Palindrome

Compare characters from opposite ends and move inward.

```typescript
function isPalindrome(value: string): boolean {
  let left = 0;
  let right = value.length - 1;

  while (left < right) {
    if (value[left] !== value[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}
```

Example:

```typescript
isPalindrome("level");

// true

isPalindrome("hello");

// false
```

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

This implementation compares UTF-16 code units and is appropriate for ASCII or compatible text. For full Unicode grapheme-aware comparison, normalize and segment the string into grapheme clusters before applying the pointer technique.

### 🖆 Container With Most Water

Given an array of non-negative heights, find two positions that form a container holding the maximum possible amount of water.

The area is:

\[
Area = \min(h_l,h_r)(r-l)
\]

Implementation:

```typescript
function maxArea(heights: number[]): number {
  let left = 0;
  let right = heights.length - 1;
  let maximumArea = 0;

  while (left < right) {
    const width = right - left;

    const height = Math.min(
      heights[left],
      heights[right]
    );

    maximumArea = Math.max(
      maximumArea,
      width * height
    );

    if (heights[left] < heights[right]) {
      left++;
    } else {
      right--;
    }
  }

  return maximumArea;
}
```

Example:

```typescript
maxArea([1, 8, 6, 2, 5, 4, 8, 3, 7]);

// 49
```

The maximum area is formed by heights `8` and `7`, separated by a width of `7`.

**Why move the shorter side?**

The current area is limited by the shorter height. Moving the taller side inward reduces width without increasing the limiting height beyond the shorter side. Moving the shorter side is the only movement that could produce a larger area.

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Same-Direction Two Pointers

Same-direction pointers often maintain a processed region and an unprocessed region.

### 🖆 Remove Duplicates from a Sorted Array

Given a sorted array, remove duplicates in place and return the number of unique elements.

The first pointer identifies the position of the last unique value. The second pointer scans the remaining elements.

```typescript
function removeDuplicates(numbers: number[]): number {
  if (numbers.length === 0) {
    return 0;
  }

  let write = 1;

  for (let read = 1; read < numbers.length; read++) {
    if (numbers[read] !== numbers[write - 1]) {
      numbers[write] = numbers[read];
      write++;
    }
  }

  return write;
}
```

Example:

```typescript
const numbers = [1, 1, 2, 2, 3, 4, 4];

const length = removeDuplicates(numbers);

console.log(length);

// 4

console.log(numbers.slice(0, length));

// [1, 2, 3, 4]
```

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The array is modified in place. Elements after the returned logical length should not be considered part of the result.

### 🖆 Remove a Specific Value

Given an array and a target value, remove every occurrence of that value in place.

```typescript
function removeElement(
  numbers: number[],
  target: number
): number {
  let write = 0;

  for (let read = 0; read < numbers.length; read++) {
    if (numbers[read] !== target) {
      numbers[write] = numbers[read];
      write++;
    }
  }

  return write;
}
```

Example:

```typescript
const values = [3, 2, 2, 3, 4, 2];

const length = removeElement(values, 2);

console.log(values.slice(0, length));

// [3, 3, 4]
```

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The relative order of the retained elements is preserved.

### 🖆 Merge Two Sorted Arrays

Given two sorted arrays, merge them into one sorted array.

```typescript
function mergeSortedArrays(
  first: number[],
  second: number[]
): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (i < first.length && j < second.length) {
    if (first[i] <= second[j]) {
      result.push(first[i]);
      i++;
    } else {
      result.push(second[j]);
      j++;
    }
  }

  while (i < first.length) {
    result.push(first[i]);
    i++;
  }

  while (j < second.length) {
    result.push(second[j]);
    j++;
  }

  return result;
}
```

Example:

```typescript
mergeSortedArrays(
  [1, 4, 7, 9],
  [2, 3, 8, 10]
);

// [1, 2, 3, 4, 7, 8, 9, 10]
```

Complexity:

* Time: \(O(n+m)\).
* Auxiliary space: \(O(n+m)\) for the returned array.

This is the merging operation used by merge sort.

# 🗁 Three-Pointer Techniques

Some problems use three pointers to track three different positions or sequences.

### 🖆 Three-Sum

Given an array of integers, find all unique triplets whose sum is zero.

A brute-force solution checks every combination of three elements in \(O(n^3)\) time.

Sorting the array allows a more efficient approach.

```typescript
function threeSum(numbers: number[]): number[][] {
  const sorted = [...numbers].sort((a, b) => a - b);
  const results: number[][] = [];

  for (let i = 0; i < sorted.length - 2; i++) {
    if (i > 0 && sorted[i] === sorted[i - 1]) {
      continue;
    }

    let left = i + 1;
    let right = sorted.length - 1;

    while (left < right) {
      const sum =
        sorted[i] + sorted[left] + sorted[right];

      if (sum < 0) {
        left++;
      } else if (sum > 0) {
        right--;
      } else {
        results.push([
          sorted[i],
          sorted[left],
          sorted[right]
        ]);

        left++;
        right--;

        while (
          left < right &&
          sorted[left] === sorted[left - 1]
        ) {
          left++;
        }

        while (
          left < right &&
          sorted[right] === sorted[right + 1]
        ) {
          right--;
        }
      }
    }
  }

  return results;
}
```

Example:

```typescript
threeSum([-1, 0, 1, 2, -1, -4]);

// [
//   [-1, -1, 2],
//   [-1, 0, 1]
// ]
```

Complexity:

* Sorting: \(O(n \log n)\).
* Search: \(O(n^2)\).
* Total time: \(O(n^2)\).
* Auxiliary space: \(O(n)\) for the copied array, excluding output and implementation-dependent sorting workspace.

The algorithm skips duplicate values to avoid returning the same triplet more than once.

### 🖆 Partition an Array

Partitioning rearranges elements so that values satisfying a condition appear before or after other values.

Example: move all zeroes to the end while preserving the relative order of non-zero elements.

```typescript
function moveZeroes(numbers: number[]): void {
  let write = 0;

  for (let read = 0; read < numbers.length; read++) {
    if (numbers[read] !== 0) {
      numbers[write] = numbers[read];
      write++;
    }
  }

  while (write < numbers.length) {
    numbers[write] = 0;
    write++;
  }
}
```

Example:

```typescript
const values = [0, 1, 0, 3, 12];

moveZeroes(values);

console.log(values);

// [1, 3, 12, 0, 0]
```

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The read pointer scans the array, while the write pointer tracks where the next non-zero element belongs.

# 🗁 Fast and Slow Pointers

Fast and slow pointers are a specialized two-pointer pattern in which pointers move at different speeds.

They are especially useful in linked-list problems.

### 🖆 Find the Middle of a Linked List

A slow pointer moves one node at a time, while a fast pointer moves two nodes at a time.

When the fast pointer reaches the end, the slow pointer is at the middle.

```typescript
type ListNode<T> = {
  value: T;
  next: ListNode<T> | null;
};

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

For an even-length list, this implementation returns the second middle node.

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

### 🖆 Detect a Cycle in a Linked List

Floyd's cycle detection algorithm uses two pointers moving at different speeds.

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

If a cycle exists, the fast pointer eventually catches the slow pointer.

If no cycle exists, the fast pointer reaches `null`.

Complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(1)\).

The comparison uses node references rather than node values. Two different nodes may contain identical values.

# 🗁 Pointer Movement and Correctness

The two-pointer technique works because pointer movement eliminates portions of the search space without losing a possible answer.

### 🖆 Pointer Invariants

An invariant is a condition that remains true throughout algorithm execution.

For sorted two-sum:

> At each iteration, if a valid pair exists, at least one valid pair remains within the range from `left` to `right`.

When the current sum is smaller than the target, every pair using the current left element and a right-side element has a sum no greater than the current sum. Therefore, the current left element can be discarded.

When the current sum is larger than the target, every pair using the current right element and a left-side element has a sum no smaller than the current sum. Therefore, the current right element can be discarded.

This establishes that pointer movement preserves the possibility of finding a valid pair.

### 🖆 Termination Condition

A common condition is:

```typescript
while (left < right) {
  // Process current pair.
}
```

The condition ensures that the pointers refer to distinct positions.

For algorithms that allow a single remaining element, a different condition may be appropriate:

```typescript
while (left <= right) {
  // Process current position.
}
```

The correct termination condition depends on the problem's requirements.

### 🖆 Pointer Movement Table

For a sorted pair-sum search:

```typescript
const numbers = [1, 2, 4, 6, 8, 9];
const target = 10;
```

| Step | Left value | Right value | Sum | Action |
|---:|---:|---:|---:|---|
| 1 | 1 | 9 | 10 | Found |

The algorithm terminates immediately.

For a target of `11`:

| Step | Left value | Right value | Sum | Action |
|---:|---:|---:|---:|---|
| 1 | 1 | 9 | 10 | Move left |
| 2 | 2 | 9 | 11 | Found |

Trace tables make it easier to verify pointer updates and identify off-by-one errors.

# 🗁 Two Pointers vs Sliding Window

Two pointers and sliding window are closely related, but they are not identical.

### 🖆 Two Pointers

The pointers represent positions that move according to the problem's conditions.

They may move toward each other or in the same direction.

Examples:

* Sorted pair sum.
* Palindrome checking.
* Removing duplicates.
* Linked-list cycle detection.

### 🖆 Sliding Window

Sliding window maintains a contiguous range defined by two boundaries.

The algorithm expands or shrinks that range while maintaining useful information about its contents.

Examples:

* Maximum sum of a fixed-size subarray.
* Longest substring without repeated characters.
* Smallest subarray meeting a target.

A sliding window is generally implemented with two pointers, but its defining feature is the maintained contiguous window and its associated state.

# 🗁 When Two Pointers Are Not Appropriate

Two pointers are powerful, but their correctness depends on the structure of the problem.

### 🖆 Unsorted Pair-Sum Search

The opposite-direction pair-sum algorithm assumes sorted input.

For example:

```typescript
const numbers = [8, 1, 6, 3];
```

Moving pointers based on the sum is not valid because increasing an index does not guarantee that the corresponding value increases.

Possible alternatives:

* Sort a copy and use two pointers.
* Use a hash map.
* Use brute-force pair enumeration.

### 🖆 Non-Monotonic Conditions

Pointer movement requires a justified rule for discarding candidates.

If moving a pointer can unpredictably increase or decrease the relevant quantity, the technique may not preserve correctness.

### 🖆 When Every Pair Is Required

If the problem asks for every valid pair of indices in an unsorted array, a single two-pointer traversal may not enumerate all solutions.

The required output must be considered before selecting the technique.

# 🗁 Common Two-Pointer Mistakes

### 🖆 Using Two Pointers on Unsorted Data

Sorted pair-sum logic does not work on arbitrary unsorted input.

**Improvement:** Verify the ordering requirement or sort a copy first.

### 🖆 Incorrect Pointer Movement

Moving the wrong pointer can discard a valid answer.

**Improvement:** Explain why the current pointer can be safely eliminated.

### 🖆 Off-by-One Errors

Incorrect conditions such as `left <= right` instead of `left < right` may allow an element to be paired with itself.

**Improvement:** Define whether the algorithm requires distinct indices.

### 🖆 Forgetting Duplicate Handling

Three-sum and unique-pair problems can return repeated results.

**Improvement:** Skip repeated values after sorting and carefully define result uniqueness.

### 🖆 Accidentally Modifying Input

Sorting or in-place compaction can change the original array.

**Improvement:** Determine whether mutation is allowed and copy the input when necessary.

### 🖆 Incorrect Fast-Pointer Conditions

Accessing `fast.next.next` without checking that `fast` and `fast.next` exist can cause runtime errors.

**Improvement:** Check both references before advancing the fast pointer.

# 🗁 Key Takeaways

* Two pointers use two positions to reduce unnecessary comparisons.
* Opposite-direction pointers are useful for sorted arrays, palindrome checks, and reversal.
* Same-direction pointers are useful for filtering, merging, and in-place updates.
* Fast and slow pointers are particularly effective for linked-list problems.
* Three-pointer patterns can solve problems such as three-sum.
* Sorting often establishes the ordering needed for efficient pointer movement.
* Correct pointer movement requires a valid invariant or proof.
* Two-pointer algorithms frequently achieve \(O(n)\) time and \(O(1)\) auxiliary space.
* Sliding window is a related technique that maintains a contiguous range.
* Two pointers should not be used when their movement rules cannot be justified.

# 🗁 Practice Exercises

### 🖆 Exercise: Two Sum in a Sorted Array

Given a sorted array and a target, return the indices of two distinct elements whose sum equals the target.

Example:

```typescript
const numbers = [1, 2, 4, 6, 8, 9];
const target = 10;

// Expected output: [1, 4]
```

Requirements:

* Use opposite-direction pointers.
* Return `null` when no valid pair exists.
* Analyze time and auxiliary space complexity.

### 🖆 Exercise: Reverse a String

Reverse a string using two pointers.

Example:

```typescript
const value = "algorithm";

// Expected output: "mhtirogla"
```

Requirements:

* Use an array of characters or another mutable representation.
* Avoid repeatedly constructing reversed substrings.
* Analyze the additional memory required.

### 🖆 Exercise: Remove Duplicates

Given a sorted integer array, remove duplicates in place.

Example:

```typescript
const numbers = [1, 1, 2, 2, 3, 3, 4];

// Expected logical result: [1, 2, 3, 4]
```

Requirements:

* Use read and write pointers.
* Preserve the order of unique elements.
* Return the logical length.

### 🖆 Exercise: Three Sum

Given an integer array, return every unique triplet whose sum is zero.

Example:

```typescript
const numbers = [-1, 0, 1, 2, -1, -4];

// Expected output:
// [
//   [-1, -1, 2],
//   [-1, 0, 1]
// ]
```

Requirements:

* Sort the input or a copy.
* Use one fixed pointer and two moving pointers.
* Avoid duplicate triplets.
* Analyze overall complexity.

### 🖆 Exercise: Linked-List Cycle Detection

Given the head of a linked list, determine whether it contains a cycle.

Requirements:

* Implement Floyd's cycle detection algorithm.
* Use fast and slow pointers.
* Compare node references rather than values.
* Explain why the pointers eventually meet when a cycle exists.
* Analyze time and auxiliary space complexity.
