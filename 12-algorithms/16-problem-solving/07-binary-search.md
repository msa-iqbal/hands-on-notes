# Binary Search

Binary Search is an efficient searching algorithm that repeatedly divides a sorted search space into smaller halves.

Instead of checking every element sequentially, Binary Search examines the middle element and determines which half may contain the target.

If the middle element matches the target, the search is complete. Otherwise, the algorithm discards the half that cannot contain the target and continues searching the remaining half.

Binary Search is useful for:

* Finding an element in a sorted array.
* Finding the first or last occurrence of a value.
* Finding insertion positions.
* Searching rotated sorted arrays.
* Finding minimum or maximum feasible answers.
* Searching monotonic conditions.
* Optimizing problems with ordered search spaces.

For a sorted array of `n` elements:

* Linear Search: O(n).
* Binary Search: O(log n).

Binary Search is especially valuable when the input is large and the search space has a reliable ordering property.

# 🗁 Understanding Binary Search

### 🖆 Basic Concept

Consider a sorted array:

```typescript
const numbers = [3, 7, 11, 15, 19, 23, 27, 31, 35];
```

Suppose we need to find `23`.

Instead of starting from the first element, inspect the middle element.

```text
Index:   0   1   2   3   4   5   6   7   8
Value:   3   7  11  15  19  23  27  31  35
                          ^
                       Middle
```

The middle value is `19`.

Since `23 > 19`, every element to the left of `19` can be discarded.

Search the remaining portion:

```text
Index:                       5   6   7   8
Value:                      23  27  31  35
                            ^
                         Middle
```

The target is found.

### 🖆 Binary Search Process

Binary Search maintains a search interval using two boundaries:

* `left`: First candidate index.
* `right`: Last candidate index.

For each iteration:

1. Calculate the middle index.
2. Compare the middle value with the target.
3. Return the middle index if they match.
4. Move `left` forward if the middle value is smaller.
5. Move `right` backward if the middle value is larger.
6. Continue until the search interval becomes empty.

```mermaid
flowchart TD
    A["Initialize left and right"] --> B{"left <= right?"}
    B -->|No| C["Target not found"]
    B -->|Yes| D["Calculate middle"]
    D --> E{"numbers[mid] == target?"}
    E -->|Yes| F["Return mid"]
    E -->|No| G{"numbers[mid] < target?"}
    G -->|Yes| H["left = mid + 1"]
    G -->|No| I["right = mid - 1"]
    H --> B
    I --> B
```

# 🗁 Binary Search Fundamentals

### 🖆 Search Space

The search space is the collection of possible positions or values that may satisfy the search condition.

In a sorted array, the search space is an index interval.

For example:

```typescript
const numbers = [5, 10, 15, 20, 25, 30, 35];
```

To find `25`, the initial search space is:

```text
left = 0
right = 6
```

After inspecting the middle element, the algorithm eliminates the half that cannot contain the target.

The search space becomes progressively smaller.

### 🖆 Middle Index Calculation

The traditional middle index is:

\[
mid = \frac{left + right}{2}
\]

In TypeScript:

```typescript
const mid = Math.floor((left + right) / 2);
```

A safer expression avoids potential overflow in languages with fixed-width integer arithmetic:

```typescript
const mid = left + Math.floor((right - left) / 2);
```

The second expression is generally preferable.

### 🖆 Binary Search Invariant

An invariant is a condition that must remain true throughout the algorithm.

For a standard inclusive Binary Search:

* Every possible occurrence of the target remains inside `[left, right]`.
* Elements outside the interval have been eliminated.
* The interval boundaries remain valid indices while `left <= right`.

The algorithm terminates when either:

* A matching element is found.
* The interval becomes empty.

### 🖆 Why Sorted Data Matters

Binary Search relies on an ordering property.

For ascending sorted data:

* Values before the middle are less than or equal to the middle value.
* Values after the middle are greater than or equal to the middle value.

This ordering allows the algorithm to eliminate half of the search space after each comparison.

Without sorted data or another suitable monotonic property, ordinary Binary Search is not generally correct.

# 🗁 Standard Binary Search

### 🖆 Iterative Implementation

The iterative implementation uses a loop and two boundaries.

```typescript
function binarySearch(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] === target) {
      return mid;
    }

    if (numbers[mid] < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return -1;
}

console.log(binarySearch([3, 7, 11, 15, 19, 23, 27], 23));
// 5

console.log(binarySearch([3, 7, 11, 15, 19, 23, 27], 18));
// -1
```

Complexity:

* Best-case time: O(1).
* Worst-case time: O(log n).
* Auxiliary space: O(1).

The iterative approach is generally preferred because it avoids recursive call-stack overhead.

### 🖆 Recursive Implementation

Binary Search can also be implemented recursively.

Each recursive call searches a smaller interval.

```typescript
function binarySearchRecursive(
  numbers: number[],
  target: number,
  left = 0,
  right = numbers.length - 1
): number {
  if (left > right) {
    return -1;
  }

  const mid = left + Math.floor((right - left) / 2);

  if (numbers[mid] === target) {
    return mid;
  }

  if (numbers[mid] < target) {
    return binarySearchRecursive(
      numbers,
      target,
      mid + 1,
      right
    );
  }

  return binarySearchRecursive(
    numbers,
    target,
    left,
    mid - 1
  );
}

console.log(
  binarySearchRecursive([2, 5, 8, 12, 16, 23, 38], 16)
);
// 4
```

Complexity:

* Best-case time: O(1).
* Worst-case time: O(log n).
* Auxiliary space: O(log n) due to recursive calls.

### 🖆 Iterative vs Recursive Binary Search

| Characteristic | Iterative | Recursive |
|---|---|---|
| Implementation | Loop | Function calls |
| Time complexity | O(log n) | O(log n) |
| Auxiliary space | O(1) | O(log n) |
| Call-stack usage | Constant | Logarithmic |
| Practical preference | Usually preferred | Useful for recursion practice |

# 🗁 Binary Search Boundary Techniques

### 🖆 Inclusive Search Interval

The standard implementation uses:

```typescript
let left = 0;
let right = numbers.length - 1;
```

The interval includes both boundaries:

\[
[left,right]
\]

Its loop condition is:

```typescript
while (left <= right)
```

When the middle element is too small:

```typescript
left = mid + 1;
```

When the middle element is too large:

```typescript
right = mid - 1;
```

The interval becomes empty when:

\[
left > right
\]

### 🖆 Half-Open Search Interval

Another common implementation uses:

\[
[left,right)
\]

The left boundary is included, while the right boundary is excluded.

```typescript
function binarySearchHalfOpen(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] === target) {
      return mid;
    }

    if (numbers[mid] < target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return -1;
}
```

The half-open convention is especially useful for lower-bound and upper-bound operations.

### 🖆 Choosing an Interval Convention

| Convention | Initial right | Loop condition | Search interval |
|---|---:|---|---|
| Inclusive | `n - 1` | `left <= right` | `[left, right]` |
| Half-open | `n` | `left < right` | `[left, right)` |

Both conventions are correct when their boundary updates are consistent.

Avoid mixing inclusive and half-open rules within the same implementation.

# 🗁 Lower Bound and Upper Bound

### 🖆 Lower Bound

Lower Bound finds the first index where the array value is greater than or equal to the target.

Formally:

\[
lowerBound(x) = \min\{i \mid numbers[i] \geq x\}
\]

If no such index exists, it returns `numbers.length`.

```typescript
function lowerBound(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] < target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return left;
}

console.log(lowerBound([1, 3, 3, 5, 7], 3));
// 1

console.log(lowerBound([1, 3, 3, 5, 7], 4));
// 3

console.log(lowerBound([1, 3, 3, 5, 7], 9));
// 5
```

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

### 🖆 Upper Bound

Upper Bound finds the first index where the array value is strictly greater than the target.

Formally:

\[
upperBound(x) = \min\{i \mid numbers[i] > x\}
\]

If no such index exists, it returns `numbers.length`.

```typescript
function upperBound(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] <= target) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return left;
}

console.log(upperBound([1, 3, 3, 5, 7], 3));
// 3

console.log(upperBound([1, 3, 3, 5, 7], 4));
// 3
```

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

### 🖆 First and Last Occurrence

Lower Bound and Upper Bound can identify the complete range of occurrences of a value.

```typescript
function firstAndLastOccurrence(
  numbers: number[],
  target: number
): [number, number] {
  const first = lowerBound(numbers, target);

  if (
    first === numbers.length ||
    numbers[first] !== target
  ) {
    return [-1, -1];
  }

  const last = upperBound(numbers, target) - 1;

  return [first, last];
}

console.log(
  firstAndLastOccurrence([1, 2, 2, 2, 3, 4, 5], 2)
);
// [1, 3]
```

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

### 🖆 Count Occurrences

The number of occurrences of a target in a sorted array can be calculated using:

\[
count = upperBound(target) - lowerBound(target)
\]

```typescript
function countOccurrences(
  numbers: number[],
  target: number
): number {
  return (
    upperBound(numbers, target) -
    lowerBound(numbers, target)
  );
}

console.log(countOccurrences([1, 2, 2, 2, 3, 4], 2));
// 3
```

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

# 🗁 Binary Search on Answer

### 🖆 Searching a Feasible Answer

Binary Search is not limited to searching array indices.

It can also search an ordered range of possible answers.

Suppose a problem asks for the smallest integer satisfying a condition.

If the condition changes monotonically from false to true, Binary Search can locate the first true value.

For example:

```text
Candidate:  1  2  3  4  5  6  7  8  9
Valid:      F  F  F  F  T  T  T  T  T
```

The answer is `5`.

This pattern is commonly called Binary Search on Answer.

### 🖆 First True Implementation

```typescript
function firstTrue(
  low: number,
  high: number,
  predicate: (value: number) => boolean
): number {
  while (low < high) {
    const mid = low + Math.floor((high - low) / 2);

    if (predicate(mid)) {
      high = mid;
    } else {
      low = mid + 1;
    }
  }

  return predicate(low) ? low : -1;
}

const answer = firstTrue(
  1,
  100,
  (value) => value >= 37
);

console.log(answer);
// 37
```

The implementation assumes the predicate is monotonic over the integer search interval.

Complexity:

* Time: O(log(high - low + 1)) predicate evaluations.
* Auxiliary space: O(1), excluding the predicate's own state.

### 🖆 Minimum Feasible Capacity

Suppose a collection of positive package weights must be transported in a fixed number of days.

The packages must remain in their original order.

Find the minimum ship capacity that allows all packages to be transported within `days`.

```typescript
function minimumShipCapacity(
  weights: number[],
  days: number
): number {
  if (
    !Number.isInteger(days) ||
    days <= 0 ||
    weights.length === 0 ||
    weights.some(
      (weight) =>
        !Number.isSafeInteger(weight) || weight <= 0
    )
  ) {
    throw new Error("Invalid input");
  }

  if (days > weights.length) {
    return Math.max(...weights);
  }

  let low = Math.max(...weights);
  let high = weights.reduce(
    (total, weight) => total + weight,
    0
  );

  if (!Number.isSafeInteger(high)) {
    throw new Error("Total weight exceeds safe integer range");
  }

  function canShip(capacity: number): boolean {
    let requiredDays = 1;
    let currentLoad = 0;

    for (const weight of weights) {
      if (currentLoad + weight > capacity) {
        requiredDays++;
        currentLoad = 0;
      }

      currentLoad += weight;
    }

    return requiredDays <= days;
  }

  while (low < high) {
    const mid = low + Math.floor((high - low) / 2);

    if (canShip(mid)) {
      high = mid;
    } else {
      low = mid + 1;
    }
  }

  return low;
}

console.log(
  minimumShipCapacity([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5)
);
// 15
```

Complexity:

* Feasibility check: O(n).
* Binary Search iterations: O(log S), where `S` is the numeric search-range width.
* Total time: O(n log S).
* Auxiliary space: O(1).

### 🖆 Maximum Feasible Answer

Some problems ask for the maximum value that satisfies a condition.

The monotonic pattern is reversed:

```text
Candidate:  1  2  3  4  5  6  7  8  9
Valid:      T  T  T  T  T  F  F  F  F
```

The answer is `5`.

For this pattern, the Binary Search must preserve the rightmost valid candidate rather than the first valid candidate.

The boundary-update rules must match the required answer.

# 🗁 Binary Search in Special Structures

### 🖆 Search in a Rotated Sorted Array

A sorted array can be rotated while preserving the relative order of its two sorted portions.

Example:

```typescript
const numbers = [13, 18, 25, 2, 8, 10];
```

The original sorted array might have been:

```typescript
[2, 8, 10, 13, 18, 25]
```

At least one half of the current search interval is sorted when all values are distinct.

```typescript
function searchRotatedArray(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] === target) {
      return mid;
    }

    if (numbers[left] <= numbers[mid]) {
      if (
        numbers[left] <= target &&
        target < numbers[mid]
      ) {
        right = mid - 1;
      } else {
        left = mid + 1;
      }
    } else {
      if (
        numbers[mid] < target &&
        target <= numbers[right]
      ) {
        left = mid + 1;
      } else {
        right = mid - 1;
      }
    }
  }

  return -1;
}

console.log(
  searchRotatedArray([13, 18, 25, 2, 8, 10], 8)
);
// 4
```

Complexity:

* Time: O(log n) when elements are distinct.
* Auxiliary space: O(1).

With duplicates, determining which half is sorted can become ambiguous. A common duplicate-aware implementation may require O(n) worst-case time.

### 🖆 Find the Minimum in a Rotated Sorted Array

Find the minimum element in a rotated sorted array containing distinct values.

```typescript
function findMinimumRotated(
  numbers: number[]
): number {
  if (numbers.length === 0) {
    throw new Error("Array must not be empty");
  }

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const mid = left + Math.floor((right - left) / 2);

    if (numbers[mid] > numbers[right]) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }

  return numbers[left];
}

console.log(findMinimumRotated([13, 18, 25, 2, 8, 10]));
// 2
```

Complexity:

* Time: O(log n) for distinct values.
* Auxiliary space: O(1).

### 🖆 Search in a Two-Dimensional Matrix

If a matrix is sorted in row-major order, meaning:

* Every row is sorted.
* The first element of each row is greater than the last element of the previous row.

The matrix can be treated as one sorted virtual array.

```typescript
function searchSortedMatrix(
  matrix: number[][],
  target: number
): boolean {
  const rows = matrix.length;
  const columns = matrix[0]?.length ?? 0;

  if (rows === 0 || columns === 0) {
    return false;
  }

  if (matrix.some((row) => row.length !== columns)) {
    throw new Error("Matrix must be rectangular");
  }

  let left = 0;
  let right = rows * columns - 1;

  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);

    const row = Math.floor(mid / columns);
    const column = mid % columns;

    const value = matrix[row][column];

    if (value === target) {
      return true;
    }

    if (value < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return false;
}

const matrix = [
  [1, 3, 5, 7],
  [10, 11, 16, 20],
  [23, 30, 34, 60]
];

console.log(searchSortedMatrix(matrix, 16));
// true
```

Complexity:

* Time: O(log(rows × columns)).
* Auxiliary space: O(1).

This approach requires the entire matrix to follow the row-major ordering condition. Merely having individually sorted rows is not sufficient.

# 🗁 Binary Search With Custom Comparators

### 🖆 Searching Objects

Binary Search can operate on arrays of objects when the array is sorted according to a consistent comparison function.

```typescript
type User = {
  id: number;
  name: string;
};

function binarySearchBy<T>(
  items: T[],
  target: T,
  compare: (a: T, b: T) => number
): number {
  let left = 0;
  let right = items.length - 1;

  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);

    const comparison = compare(items[mid], target);

    if (comparison === 0) {
      return mid;
    }

    if (comparison < 0) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return -1;
}

const users: User[] = [
  { id: 10, name: "Amin" },
  { id: 20, name: "Karim" },
  { id: 30, name: "Rahim" }
];

const target: User = {
  id: 20,
  name: "Karim"
};

const index = binarySearchBy(
  users,
  target,
  (a, b) => a.id - b.id
);

console.log(index);
// 1
```

Complexity:

* Time: O(log n) comparisons.
* Auxiliary space: O(1).

The comparator must define an ordering consistent with the array's sorting order.

### 🖆 Binary Search on Derived Values

Sometimes the array does not directly contain the values being searched.

A problem may provide a function that maps an index to a value.

For example, finding the first index where a calculated score reaches a threshold can be solved with Binary Search if the score is monotonic.

The important requirement is not the physical arrangement of data, but the ability to reliably eliminate half of the remaining search space.

# 🗁 Binary Search Complexity

### 🖆 Time Complexity

Each iteration reduces the remaining search interval approximately by half.

The recurrence is:

\[
T(n) = T(n/2) + O(1)
\]

Therefore:

\[
T(n) = O(\log n)
\]

| Case | Time complexity |
|---|---:|
| Best case | O(1) |
| Average case | O(log n) |
| Worst case | O(log n) |

### 🖆 Space Complexity

| Implementation | Auxiliary space |
|---|---:|
| Iterative | O(1) |
| Recursive | O(log n) |

The recursive implementation requires additional call-stack space.

### 🖆 Number of Iterations

For an initial search space containing `n` candidates, the maximum number of halving steps is proportional to:

\[
\lceil \log_2(n+1) \rceil
\]

The exact number depends on the interval convention and termination conditions.

### 🖆 Binary Search vs Linear Search

| Characteristic | Linear Search | Binary Search |
|---|---|---|
| Data requirement | No sorting required | Ordered search space |
| Worst-case time | O(n) | O(log n) |
| Auxiliary space | O(1) | O(1) iterative |
| Random access | Not required | Important for array implementation |
| Suitable for linked lists | Yes | Usually inefficient |
| Suitable for repeated sorted searches | Less efficient | Highly efficient |

Binary Search is not automatically faster for every workload. Sorting an unsorted collection has a cost, and maintaining sorted data during frequent insertions may also be expensive.

# 🗁 Common Binary Search Mistakes

### 🖆 Incorrect Loop Condition

For an inclusive interval, use:

```typescript
while (left <= right)
```

For a half-open interval, use:

```typescript
while (left < right)
```

The loop condition must match the interval convention.

### 🖆 Incorrect Boundary Updates

For an inclusive search interval:

```typescript
left = mid + 1;
right = mid - 1;
```

For a half-open lower-bound search:

```typescript
left = mid + 1;
right = mid;
```

Using the wrong update can skip candidates or cause an infinite loop.

### 🖆 Incorrect Middle Calculation

Prefer:

```typescript
const mid = left + Math.floor((right - left) / 2);
```

This avoids potential overflow in fixed-width integer environments.

### 🖆 Ignoring Duplicate Values

Standard Binary Search may return any matching occurrence when duplicates exist.

Use Lower Bound and Upper Bound when the first occurrence, last occurrence, or occurrence count is required.

### 🖆 Applying Binary Search to Unordered Data

An ordinary Binary Search requires sorted data or an equivalent monotonic property.

Applying it to an arbitrary unsorted array can produce incorrect results.

### 🖆 Incorrect Feasibility Predicate

Binary Search on Answer depends on a monotonic predicate.

Before implementing it, verify that:

* Once a candidate becomes feasible, all larger candidates remain feasible for a first-true search.
* Or once a candidate becomes infeasible, all larger candidates remain infeasible for a last-true search.

Without this property, discarding half the search space is not justified.

### 🖆 Infinite Loops

An infinite loop can occur when the interval does not shrink.

For example, with an inclusive interval, assigning:

```typescript
left = mid;
```

may fail to make progress when `left === mid`.

Use the correct boundary update for the chosen interval convention.

# 🗁 Practical Problem-Solving Checklist

### 🖆 Before Implementation

* [ ] Determine whether the search space is sorted or monotonic.
* [ ] Identify whether an index or a value is being searched.
* [ ] Decide between inclusive and half-open intervals.
* [ ] Determine how duplicates should be handled.
* [ ] Define the required result when no answer exists.
* [ ] Check whether the input is empty.
* [ ] For Binary Search on Answer, prove the feasibility predicate is monotonic.

### 🖆 During Implementation

* [ ] Initialize boundaries correctly.
* [ ] Calculate the middle index safely.
* [ ] Compare values consistently.
* [ ] Update boundaries so the search interval always shrinks.
* [ ] Maintain the search invariant.
* [ ] Avoid mixing interval conventions.

### 🖆 After Implementation

* [ ] Test a single-element array.
* [ ] Test an empty array.
* [ ] Test the first and last elements.
* [ ] Test a missing target.
* [ ] Test duplicate values.
* [ ] Test targets outside the array's value range.
* [ ] Test boundary conditions in answer-space searches.
* [ ] Verify time and auxiliary space complexity.

# 🗁 Summary

Binary Search is a powerful technique for reducing an ordered search space by approximately half in every iteration.

Its standard implementation searches sorted arrays in O(log n) time using either iterative or recursive logic.

Important extensions include Lower Bound, Upper Bound, duplicate handling, rotated arrays, custom comparators, matrix searching, and Binary Search on Answer.

The most important skills are maintaining correct boundaries, preserving search invariants, identifying monotonic properties, and ensuring that each iteration makes progress.
