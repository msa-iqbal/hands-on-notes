# Two-Pointer Search

Two-Pointer Search is an algorithmic technique that uses two indices or references to examine elements of a data structure efficiently.

Instead of repeatedly searching the entire collection, the algorithm moves two pointers according to specific conditions.

The technique is particularly useful for searching pairs, identifying relationships between elements, and reducing nested-loop solutions to linear time.

Two-pointer algorithms commonly operate on:

* Sorted arrays.
* Strings.
* Linked lists.
* Sequences with monotonic properties.
* Collections where elements can be examined from opposite directions.

The central idea is to maintain two positions and move one or both pointers while preserving the conditions required for correctness.

# 🗁 How Two-Pointer Search Works

Two pointers usually begin at different positions.

The most common arrangement for a sorted array is:

* `left`: points to the beginning.
* `right`: points to the end.

The algorithm compares the values at these positions and moves one pointer based on the comparison.

For example, consider finding two numbers whose sum equals a target:

```typescript
const numbers = [1, 2, 4, 6, 8, 9];
const target = 10;
```

Initial pointers:

```text
left                         right
  ↓                             ↓
[ 1,  2,  4,  6,  8,  9 ]
```

Calculate:

\[
sum=numbers[left]+numbers[right]
\]

If the sum is smaller than the target, move `left` forward to increase the sum.

If the sum is greater than the target, move `right` backward to decrease the sum.

If the sum equals the target, the required pair has been found.

# 🗁 Two-Pointer Search Visualization

```mermaid
flowchart TD
    A["Initialize left and right pointers"] --> B{"left < right?"}
    B -->|No| C["No matching pair"]
    B -->|Yes| D["Calculate current sum"]
    D --> E{"Sum equals target?"}
    E -->|Yes| F["Return matching pair"]
    E -->|No| G{"Sum is smaller?"}
    G -->|Yes| H["Move left forward"]
    G -->|No| I["Move right backward"]
    H --> B
    I --> B
```

# 🗁 Opposite-Direction Pointers

Opposite-direction pointers start at different ends of a collection and move toward each other.

This pattern is commonly used for:

* Pair-sum problems.
* Palindrome validation.
* Reversing arrays.
* Finding pairs with a specific difference.
* Partitioning sorted sequences.

The pointers usually move inward until they meet or cross.

```typescript
function hasPairWithSum(
  numbers: readonly number[],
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

console.log(
  hasPairWithSum([1, 2, 4, 6, 8, 9], 10)
);

// true
```

**Important:** This implementation requires the input array to be sorted in ascending order.

If the input is not sorted, sort a copy first or use a different algorithm.

# 🗁 Finding a Pair with a Target Sum

The pair-sum problem asks whether two distinct elements add up to a target value.

For a sorted array:

\[
a[left]+a[right]=target
\]

The pointer movement follows three cases:

| Condition | Action |
|---|---|
| Sum equals target | Return the pair |
| Sum is smaller | Increment `left` |
| Sum is larger | Decrement `right` |

Implementation returning the matching values:

```typescript
function findPairWithSum(
  numbers: readonly number[],
  target: number
): [number, number] | null {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      return [
        numbers[left],
        numbers[right]
      ];
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return null;
}

console.log(
  findPairWithSum([1, 2, 4, 6, 8, 9], 10)
);

// [1, 9]
```

The algorithm returns the first matching pair encountered according to its pointer traversal. It does not necessarily return every possible pair.

**Complexity Analysis**

Let \(n\) be the number of elements.

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

Each pointer moves at most \(n\) times in total.

# 🗁 Finding All Unique Pairs

Sometimes the requirement is to return every unique value pair whose sum equals the target.

Duplicates must be handled carefully to avoid returning the same pair multiple times.

```typescript
function findAllUniquePairs(
  numbers: readonly number[],
  target: number
): Array<[number, number]> {
  const pairs: Array<[number, number]> = [];

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum < target) {
      left++;
      continue;
    }

    if (sum > target) {
      right--;
      continue;
    }

    const leftValue = numbers[left];
    const rightValue = numbers[right];

    pairs.push([leftValue, rightValue]);

    while (
      left < right &&
      numbers[left] === leftValue
    ) {
      left++;
    }

    while (
      left < right &&
      numbers[right] === rightValue
    ) {
      right--;
    }
  }

  return pairs;
}

console.log(
  findAllUniquePairs(
    [1, 1, 2, 2, 3, 4, 4, 5],
    6
  )
);

// [[1, 5], [2, 4]]
```

The result contains unique value pairs rather than every index combination.

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(k)\) for the returned pairs, where \(k\) is the number of unique pairs.

The algorithm assumes the input is sorted.

# 🗁 Same-Direction Pointers

Same-direction pointers move through a collection from left to right.

One pointer often represents the current element being examined, while the other represents a position where a valid element should be placed.

This pattern is useful for:

* Removing duplicates.
* Moving zero values.
* Filtering elements in place.
* Merging or compacting sequences.
* Maintaining a valid window.

Example: remove duplicates from a sorted array.

```typescript
function removeDuplicates(
  numbers: number[]
): number {
  if (numbers.length === 0) {
    return 0;
  }

  let write = 1;

  for (
    let read = 1;
    read < numbers.length;
    read++
  ) {
    if (
      numbers[read] !== numbers[write - 1]
    ) {
      numbers[write] = numbers[read];
      write++;
    }
  }

  return write;
}

const values = [1, 1, 2, 2, 3, 4, 4];

const length = removeDuplicates(values);

console.log(length);
// 4

console.log(values.slice(0, length));
// [1, 2, 3, 4]
```

Here:

* `read` examines every element.
* `write` tracks the next position for a unique element.
* The valid result occupies the first `length` positions.

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

The input array is modified in place.

# 🗁 Fast and Slow Pointers

Fast and slow pointers move at different speeds.

The slow pointer usually advances one step at a time, while the fast pointer advances two steps.

This pattern is useful for:

* Detecting cycles in linked lists.
* Finding the middle node.
* Identifying cycle entry points.
* Determining whether a sequence contains a repeating state.

Example: finding the middle of a linked list.

```typescript
type ListNode = {
  value: number;
  next: ListNode | null;
};

function findMiddle(
  head: ListNode | null
): ListNode | null {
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

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

This is a related pointer technique, but it is not the same as opposite-direction pair search.

# 🗁 Three-Way Pointer Technique

Some problems require three pointers rather than two.

A common example is the Dutch National Flag problem, which partitions an array into three groups.

The three pointers represent:

* `low`: boundary of the first group.
* `current`: element currently being examined.
* `high`: boundary of the last group.

Example: sort an array containing only `0`, `1`, and `2`.

```typescript
function sortColors(
  numbers: number[]
): void {
  let low = 0;
  let current = 0;
  let high = numbers.length - 1;

  while (current <= high) {
    if (numbers[current] === 0) {
      [numbers[low], numbers[current]] = [
        numbers[current],
        numbers[low]
      ];

      low++;
      current++;
    } else if (numbers[current] === 1) {
      current++;
    } else if (numbers[current] === 2) {
      [numbers[current], numbers[high]] = [
        numbers[high],
        numbers[current]
      ];

      high--;
    } else {
      throw new RangeError(
        "Array values must be 0, 1, or 2."
      );
    }
  }
}

const colors = [2, 0, 2, 1, 1, 0];

sortColors(colors);

console.log(colors);
// [0, 0, 1, 1, 2, 2]
```

The current pointer does not advance after swapping with `high`, because the newly swapped element has not yet been examined.

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Two-Pointer Search on Strings

Two pointers can examine a string from opposite directions.

A common application is palindrome validation.

A palindrome reads the same forward and backward.

```typescript
function isPalindrome(
  value: string
): boolean {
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

console.log(isPalindrome("level"));
// true

console.log(isPalindrome("hello"));
// false
```

This implementation compares UTF-16 code units. For Unicode code-point-aware comparison, convert the string using `Array.from(value)` and apply the same pointer logic to the resulting array.

**Complexity Analysis**

For a string containing \(n\) UTF-16 code units:

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\) for the direct string-indexing implementation.

# 🗁 Two Pointers with Binary Search

Two pointers and Binary Search can be combined when a problem has multiple ordered constraints.

For example, a pointer may define a valid range while Binary Search locates a boundary inside that range.

However, the techniques solve different problems:

* Two pointers move according to relationships between elements.
* Binary Search repeatedly halves an ordered search interval.
* A combined solution uses both when each technique contributes to reducing the search space.

Do not introduce Binary Search into a two-pointer problem unless the additional search meaningfully improves the algorithm.

# 🗁 Two-Pointer Search vs Nested Loops

Consider finding two numbers whose sum equals a target.

A straightforward solution checks every possible pair:

```typescript
function hasPairWithSumBruteForce(
  numbers: readonly number[],
  target: number
): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (
      let j = i + 1;
      j < numbers.length;
      j++
    ) {
      if (
        numbers[i] + numbers[j] === target
      ) {
        return true;
      }
    }
  }

  return false;
}
```

Comparison:

| Approach | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Nested loops | \(O(n^2)\) | \(O(1)\) |
| Two pointers on sorted input | \(O(n)\) | \(O(1)\) |
| Hash Set | \(O(n)\) expected | \(O(n)\) |

Two pointers reduce time complexity when the sorted-input condition is available.

If sorting is required first, the overall complexity becomes:

\[
O(n\log n)+O(n)=O(n\log n)
\]

A Hash Set can be preferable when the original order must be preserved or sorting is not acceptable.

# 🗁 Correctness and Pointer Movement

The correctness of a two-pointer algorithm depends on why a pointer can safely move.

For pair-sum search on an ascending array:

If:

\[
numbers[left]+numbers[right]<target
\]

then every element at or before `right` is less than or equal to `numbers[right]`.

Therefore, keeping `left` fixed and moving `right` backward cannot produce a larger sum.

The current `left` value cannot form a valid pair with any remaining right-side candidate, so it can safely be discarded.

Similarly, if:

\[
numbers[left]+numbers[right]>target
\]

then every element at or after `left` is greater than or equal to `numbers[left]`.

Moving `left` forward cannot decrease the sum, so the current `right` value can safely be discarded.

This elimination argument is the basis of the algorithm's correctness.

# 🗁 Common Mistakes

* Applying opposite-direction pointers to an unsorted array without a valid justification.
* Using `left <= right` when the problem requires two distinct elements.
* Moving the wrong pointer after a comparison.
* Forgetting duplicate handling when returning unique pairs.
* Skipping a pointer movement and creating an infinite loop.
* Advancing `current` after swapping with an unexamined element in three-way partitioning.
* Modifying the original array when the caller expects it to remain unchanged.
* Assuming all strings can be safely processed as individual UTF-16 code units.
* Claiming \(O(n)\) total complexity when sorting is also required.

# 🗁 Practical Exercises

**Beginner**

* Reverse an array using two pointers.
* Check whether a string is a palindrome.
* Find a pair with a target sum in a sorted array.
* Remove duplicates from a sorted array.
* Move all zero values to the end.

**Intermediate**

* Return all unique pairs with a target sum.
* Find a pair with a given difference.
* Merge two sorted arrays.
* Find the intersection of two sorted arrays.
* Find the maximum area between vertical lines.
* Sort an array containing three distinct values.

**Advanced**

* Solve the three-sum problem.
* Solve the four-sum problem.
* Find the closest pair to a target sum.
* Find the container with the most water.
* Calculate trapped rainwater using two pointers.
* Combine two pointers with sliding-window constraints.

# 🗁 Key Takeaways

* Two-Pointer Search uses two indices or references to reduce unnecessary comparisons.
* Opposite-direction pointers are commonly used with sorted arrays.
* Same-direction pointers are useful for filtering and in-place modification.
* Fast and slow pointers solve linked-list and cycle-detection problems.
* Three-pointer techniques extend the same elimination and partitioning ideas.
* Two-pointer algorithms can reduce many \(O(n^2)\) solutions to \(O(n)\).
* Correct pointer movement must be justified by the problem's ordering or structural properties.
* Sorting may add \(O(n\log n)\) to the total complexity.
