# Binary Search

Binary Search is an efficient searching algorithm that finds a target value in a sorted collection by repeatedly dividing the search interval into two halves.

Instead of examining every element sequentially, Binary Search uses the ordering of the data to eliminate half of the remaining candidates after each comparison.

For an array containing \(n\) elements, Binary Search requires at most approximately:

\[
\lceil \log_2(n+1) \rceil
\]

comparisons for the standard iterative search under the usual worst-case model.

For example, searching a sorted array containing one million elements requires only about 20 interval reductions.

Binary Search is widely used in:

* Searching sorted arrays.
* Finding insertion positions.
* Finding the first or last occurrence of a value.
* Searching rotated sorted arrays.
* Finding boundaries in monotonic data.
* Solving optimization problems through Search on Answer.

# 🗁 Prerequisites

Binary Search requires a collection with a valid ordering.

For the standard array implementation:

* Elements must be sorted according to the comparison rule.
* The search interval must be represented correctly.
* The algorithm must eliminate only elements that cannot contain the target.
* Random access should be efficient.

Example of sorted data:

```typescript
const numbers = [
  5, 10, 15, 20, 25, 30, 35, 40, 45
];
```

Binary Search is not generally correct on an unsorted array because comparisons cannot safely eliminate half of the candidates.

# 🗁 How Binary Search Works

Binary Search maintains two boundaries:

* `left`: the first index in the current search interval.
* `right`: the last index in the current search interval.

The algorithm calculates the middle index:

\[
mid=left+\left\lfloor\frac{right-left}{2}\right\rfloor
\]

It then compares the middle element with the target.

There are three possible outcomes:

**Target Found**

If the middle element equals the target, return its index.

**Target Is Greater**

If the middle element is smaller than the target, search the right half.

\[
left=mid+1
\]

**Target Is Smaller**

If the middle element is greater than the target, search the left half.

\[
right=mid-1
\]

The process continues until the target is found or the search interval becomes empty.

# 🗁 Binary Search Visualization

Consider:

```typescript
const values = [
  5, 10, 15, 20, 25, 30, 35, 40, 45
];

const target = 35;
```

The search proceeds as follows:

```mermaid
flowchart TD
    A["Search interval: indexes 0–8"] --> B["Middle index 4, value 25"]
    B --> C{"Compare 35 with 25"}
    C -->|Greater| D["Discard indexes 0–4"]
    D --> E["Search interval: indexes 5–8"]
    E --> F["Middle index 6, value 35"]
    F --> G{"Target equals middle?"}
    G -->|Yes| H["Return index 6"]
```

The algorithm finds the target without checking every element.

# 🗁 Iterative Binary Search

The iterative implementation uses a loop and two boundary indexes.

```typescript
function binarySearch(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] === target) {
      return middle;
    }

    if (values[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

const numbers = [5, 10, 15, 20, 25, 30, 35];

console.log(binarySearch(numbers, 25));
// 4

console.log(binarySearch(numbers, 100));
// -1
```

**Complexity:**

* Best time: \(O(1)\).
* Average time: \(O(\log n)\).
* Worst time: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

The iterative version is generally preferred when constant auxiliary space is desirable.

# 🗁 Binary Search Step-by-Step Example

Consider:

```typescript
const values = [
  5, 10, 15, 20, 25, 30, 35, 40, 45
];

const target = 35;
```

| Step | Left | Right | Middle | Middle Value | Action |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 8 | 4 | 25 | Search right |
| 2 | 5 | 8 | 6 | 35 | Target found |

The algorithm performs two comparisons with middle elements.

# 🗁 Recursive Binary Search

Binary Search can also be implemented recursively.

Each recursive call receives a smaller search interval.

```typescript
function recursiveBinarySearch(
  values: readonly number[],
  target: number,
  left = 0,
  right = values.length - 1
): number {
  if (left > right) {
    return -1;
  }

  const middle =
    left + Math.floor((right - left) / 2);

  if (values[middle] === target) {
    return middle;
  }

  if (values[middle] < target) {
    return recursiveBinarySearch(
      values,
      target,
      middle + 1,
      right
    );
  }

  return recursiveBinarySearch(
    values,
    target,
    left,
    middle - 1
  );
}

console.log(
  recursiveBinarySearch(
    [5, 10, 15, 20, 25, 30, 35],
    30
  )
);

// 5
```

**Complexity:**

* Time: \(O(\log n)\).
* Auxiliary space: \(O(\log n)\) due to recursive call-stack frames.

The recursive implementation is expressive, but the iterative implementation avoids recursion overhead and potential call-stack limitations.

# 🗁 Binary Search with Half-Open Intervals

Another common implementation uses a half-open interval:

\[
[left,right)
\]

The left boundary is included, while the right boundary is excluded.

This means the search interval contains indexes satisfying:

\[
left\le i<right
\]

The initial interval is:

```typescript
let left = 0;
let right = values.length;
```

The loop continues while:

```typescript
left < right
```

Implementation:

```typescript
function binarySearchHalfOpen(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] < target) {
      left = middle + 1;
    } else if (values[middle] > target) {
      right = middle;
    } else {
      return middle;
    }
  }

  return -1;
}
```

This implementation follows a different interval convention from the closed-interval version.

The important requirement is consistency: boundary updates and loop conditions must match the chosen interval definition.

# 🗁 Lower Bound

Lower Bound finds the first index where an element is greater than or equal to the target.

Formally, it finds the smallest index \(i\) satisfying:

\[
A[i]\ge target
\]

If no such element exists, it returns the array length.

Implementation:

```typescript
function lowerBound(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] < target) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}

const numbers = [10, 20, 20, 20, 30, 40];

console.log(lowerBound(numbers, 20));
// 1

console.log(lowerBound(numbers, 25));
// 4

console.log(lowerBound(numbers, 50));
// 6
```

Lower Bound is useful for:

* Finding the first occurrence of a value.
* Determining insertion positions.
* Counting elements smaller than a target.
* Finding the first element satisfying an ordered condition.

# 🗁 Upper Bound

Upper Bound finds the first index where an element is strictly greater than the target.

Formally, it finds the smallest index \(i\) satisfying:

\[
A[i]>target
\]

If no such element exists, it returns the array length.

```typescript
function upperBound(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] <= target) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}

const numbers = [10, 20, 20, 20, 30, 40];

console.log(upperBound(numbers, 20));
// 4

console.log(upperBound(numbers, 25));
// 4

console.log(upperBound(numbers, 50));
// 6
```

Lower Bound and Upper Bound provide a convenient way to locate duplicate ranges.

# 🗁 First and Last Occurrence

A standard Binary Search can return any matching occurrence when duplicates exist.

To find the first occurrence, use Lower Bound and verify that the returned element equals the target.

```typescript
function firstOccurrence(
  values: readonly number[],
  target: number
): number {
  const index = lowerBound(values, target);

  if (
    index < values.length &&
    values[index] === target
  ) {
    return index;
  }

  return -1;
}
```

To find the last occurrence, use Upper Bound and subtract one.

```typescript
function lastOccurrence(
  values: readonly number[],
  target: number
): number {
  const index = upperBound(values, target) - 1;

  if (
    index >= 0 &&
    values[index] === target
  ) {
    return index;
  }

  return -1;
}
```

Example:

```typescript
const values = [10, 20, 20, 20, 30, 40];

console.log(firstOccurrence(values, 20));
// 1

console.log(lastOccurrence(values, 20));
// 3
```

Both operations run in \(O(\log n)\) time.

# 🗁 Counting Duplicate Values

Once Lower Bound and Upper Bound are available, the number of occurrences can be calculated by subtracting their positions.

\[
count=upperBound(target)-lowerBound(target)
\]

Implementation:

```typescript
function countOccurrences(
  values: readonly number[],
  target: number
): number {
  return (
    upperBound(values, target) -
    lowerBound(values, target)
  );
}

console.log(
  countOccurrences(
    [10, 20, 20, 20, 30, 40],
    20
  )
);

// 3
```

This method requires \(O(\log n)\) time and \(O(1)\) auxiliary space.

# 🗁 Insertion Position

Binary Search can determine where a new value should be inserted while preserving sorted order.

Using Lower Bound:

```typescript
function searchInsertPosition(
  values: readonly number[],
  target: number
): number {
  return lowerBound(values, target);
}

console.log(
  searchInsertPosition([10, 20, 30, 40], 25)
);

// 2
```

The returned position is the first index at which the target can be inserted without violating sorted order.

The algorithm only calculates the position. It does not modify the array.

# 🗁 Binary Search with Custom Comparison

Binary Search can work with objects when a consistent ordering rule is provided.

```typescript
type Product = {
  id: number;
  name: string;
};

function binarySearchBy<T, K>(
  values: readonly T[],
  target: K,
  getKey: (value: T) => K,
  compare: (a: K, b: K) => number
): number {
  let left = 0;
  let right = values.length - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    const result = compare(
      getKey(values[middle]),
      target
    );

    if (result === 0) {
      return middle;
    }

    if (result < 0) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

Example:

```typescript
const products: Product[] = [
  { id: 101, name: "Keyboard" },
  { id: 102, name: "Mouse" },
  { id: 103, name: "Monitor" },
  { id: 104, name: "Webcam" }
];

const index = binarySearchBy(
  products,
  103,
  (product) => product.id,
  (a, b) => a - b
);

console.log(index);
// 2
```

The products must already be sorted by `id` using the same ordering rule.

# 🗁 Binary Search on Descending Arrays

Binary Search can also search data sorted in descending order.

The comparison logic must be adjusted to match the ordering.

```typescript
function binarySearchDescending(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] === target) {
      return middle;
    }

    if (values[middle] > target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

console.log(
  binarySearchDescending(
    [90, 80, 70, 60, 50, 40],
    60
  )
);

// 3
```

The ordering assumption is part of the algorithm's contract.

# 🗁 Binary Search on Rotated Sorted Arrays

A rotated sorted array is created by moving some elements from the beginning of a sorted array to its end.

Example:

```typescript
const values = [40, 50, 60, 70, 10, 20, 30];
```

At least one half of the current search interval remains sorted when all values are distinct.

The algorithm identifies the sorted half and determines whether the target belongs to that interval.

```typescript
function searchRotated(
  values: readonly number[],
  target: number
): number {
  let left = 0;
  let right = values.length - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle] === target) {
      return middle;
    }

    if (values[left] <= values[middle]) {
      if (
        values[left] <= target &&
        target < values[middle]
      ) {
        right = middle - 1;
      } else {
        left = middle + 1;
      }
    } else {
      if (
        values[middle] < target &&
        target <= values[right]
      ) {
        left = middle + 1;
      } else {
        right = middle - 1;
      }
    }
  }

  return -1;
}

console.log(
  searchRotated(
    [40, 50, 60, 70, 10, 20, 30],
    20
  )
);

// 5
```

For distinct values:

* Time: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

With duplicates, determining which half is sorted can become ambiguous. Additional boundary shrinking may be required, and worst-case complexity can degrade to \(O(n)\).

# 🗁 Binary Search on a Monotonic Predicate

Binary Search can locate the boundary where a Boolean condition changes monotonically.

For example:

```typescript
const values = [
  false,
  false,
  false,
  true,
  true,
  true
];
```

The objective is to find the first `true`.

```typescript
function firstTrue(
  values: readonly boolean[]
): number {
  let left = 0;
  let right = values.length;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (values[middle]) {
      right = middle;
    } else {
      left = middle + 1;
    }
  }

  return left;
}

console.log(
  firstTrue([
    false,
    false,
    false,
    true,
    true,
    true
  ])
);

// 3
```

This pattern is the foundation of Search on Answer.

The essential requirement is monotonicity: once the predicate becomes true, it must remain true for all subsequent positions.

# 🗁 Binary Search Loop Invariants

A loop invariant is a property that remains true throughout each iteration.

For the standard closed-interval implementation, the target, if present, remains within the active interval:

\[
left\le targetIndex\le right
\]

The algorithm maintains this condition by discarding only elements proven to be smaller or larger than the target.

The correctness argument follows three steps:

**Initialization**

Initially, the interval covers the entire array, so every possible matching index is included.

**Maintenance**

Each comparison removes only a region that cannot contain the target because the array is sorted.

**Termination**

The loop ends when the target is found or when:

\[
left>right
\]

At that point, no candidate positions remain.

This invariant-based reasoning is useful for avoiding boundary errors.

# 🗁 Midpoint Calculation

A common midpoint expression is:

```typescript
const middle = Math.floor((left + right) / 2);
```

In languages with fixed-width signed integers, `left + right` may overflow.

A safer expression is:

```typescript
const middle =
  left + Math.floor((right - left) / 2);
```

This avoids the intermediate sum of both boundaries.

JavaScript uses floating-point numbers rather than fixed-width integer indexes, but the safer expression is still a clear and portable convention.

# 🗁 Common Binary Search Errors

**Incorrect Loop Condition**

For a closed interval, use:

```typescript
while (left <= right)
```

Using `left < right` can skip the final remaining candidate.

**Incorrect Boundary Updates**

After checking the middle:

```typescript
left = middle + 1;
```

or:

```typescript
right = middle - 1;
```

Failing to exclude the checked middle element can cause an infinite loop.

**Mixing Interval Conventions**

Closed intervals use:

\[
[left,right]
\]

Half-open intervals use:

\[
[left,right)
\]

Their initialization, loop conditions, and boundary updates are different. Mixing them leads to off-by-one errors.

**Searching Unsorted Data**

Binary Search requires a valid ordering. Applying it to unsorted data can return incorrect results.

**Ignoring Duplicates**

A basic Binary Search does not guarantee the first or last matching index.

Use Lower Bound and Upper Bound when duplicate positioning matters.

**Using Inconsistent Comparators**

For custom objects, sorting and searching must use the same ordering rule.

# 🗁 Binary Search Complexity Analysis

Each iteration approximately halves the remaining search interval.

The recurrence is:

\[
T(n)=T(n/2)+O(1)
\]

Solving the recurrence gives:

\[
T(n)=O(\log n)
\]

**Best Case**

The target is the middle element of the initial interval.

\[
T(n)=O(1)
\]

**Average Case**

The number of interval reductions grows logarithmically.

\[
T(n)=O(\log n)
\]

**Worst Case**

The algorithm continues until the search interval becomes empty.

\[
T(n)=O(\log n)
\]

**Space Complexity**

| Implementation | Auxiliary Space |
|---|---:|
| Iterative Binary Search | \(O(1)\) |
| Recursive Binary Search | \(O(\log n)\) |
| Lower Bound | \(O(1)\) |
| Upper Bound | \(O(1)\) |

# 🗁 Binary Search Performance Summary

| Operation | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Standard iterative search | \(O(\log n)\) | \(O(1)\) |
| Recursive search | \(O(\log n)\) | \(O(\log n)\) |
| Lower Bound | \(O(\log n)\) | \(O(1)\) |
| Upper Bound | \(O(\log n)\) | \(O(1)\) |
| First occurrence | \(O(\log n)\) | \(O(1)\) |
| Last occurrence | \(O(\log n)\) | \(O(1)\) |
| Count occurrences | \(O(\log n)\) | \(O(1)\) |
| Rotated array with distinct values | \(O(\log n)\) | \(O(1)\) |

# 🗁 When to Use Binary Search

Binary Search is appropriate when:

* Data is sorted.
* The collection supports efficient random access.
* The search space has a monotonic ordering or predicate.
* Many queries are performed against the same sorted data.
* Boundary or insertion-position calculations are required.
* A problem can be transformed into searching over a monotonic answer space.

It is less suitable for linked lists with no indexing support because reaching the middle node requires traversal.

# 🗁 Practical Exercises

**Beginner**

* Implement iterative Binary Search.
* Implement recursive Binary Search.
* Search for a target in an empty array.
* Find the first occurrence of a duplicate value.
* Find the last occurrence of a duplicate value.
* Find the insertion position of a target.

**Intermediate**

* Implement Lower Bound.
* Implement Upper Bound.
* Count occurrences of a target.
* Find the first element greater than a target.
* Find the first element greater than or equal to a target.
* Search in a descending sorted array.
* Search in a rotated sorted array.

**Advanced**

* Find the minimum element in a rotated sorted array.
* Find a peak element.
* Search in a two-dimensional sorted matrix.
* Find the median of two sorted arrays.
* Implement a generic Binary Search with a comparator.
* Find the first true value in a monotonic Boolean predicate.
* Solve a minimum-capacity problem using Binary Search on Answer.

# 🗁 Key Takeaways

* Binary Search repeatedly halves a sorted search interval.
* It has \(O(\log n)\) average and worst-case time complexity.
* The iterative implementation requires \(O(1)\) auxiliary space.
* Recursive Binary Search requires \(O(\log n)\) call-stack space.
* Lower Bound finds the first element greater than or equal to a target.
* Upper Bound finds the first element strictly greater than a target.
* Duplicate handling requires explicitly defined search behavior.
* Binary Search can operate on monotonic predicates and solution spaces.
* Correct interval conventions and boundary updates are essential for correctness.
