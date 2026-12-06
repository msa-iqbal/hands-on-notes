# Searching Problems

Searching problems are a fundamental category of algorithmic challenges that require locating, identifying, or determining the existence of specific elements, values, or conditions within a data structure.

Searching is not limited to finding an exact value. It also includes:

* Finding the first or last occurrence of an element.
* Finding insertion positions.
* Locating minimum or maximum values.
* Searching rotated or partially ordered arrays.
* Finding boundaries that satisfy a condition.
* Searching multidimensional data.
* Finding elements that satisfy multiple constraints.

The appropriate searching algorithm depends on the structure of the input, its ordering, the required result, and the expected complexity.

This document brings together common searching problems and demonstrates how to select and implement suitable algorithms using TypeScript.

# 🗁 Searching Problem Classification

Searching problems can be classified according to their input structure and requirements.

| Problem Category | Common Technique |
|---|---|
| Unsorted collection | Linear Search |
| Sorted collection | Binary Search |
| Repeated values | Lower Bound and Upper Bound |
| Rotated sorted array | Modified Binary Search |
| Monotonic condition | Binary Search on Answer |
| Sorted pair relationships | Two Pointers |
| Matrix with sorted rows and columns | Staircase Search |
| Repeated membership queries | Hash Set or Hash Map |
| Search in hierarchical data | Tree Traversal or BST Search |
| Search in connected structures | BFS or DFS |

Selecting the correct technique is often more important than optimizing its implementation.

# 🗁 Problem: Find an Element

**Problem**

Given an array and a target value, determine whether the target exists.

For an unsorted array, use Linear Search.

```typescript id="x6g3jr"
function contains(
  numbers: readonly number[],
  target: number
): boolean {
  for (const number of numbers) {
    if (number === target) {
      return true;
    }
  }

  return false;
}

console.log(
  contains([12, 5, 8, 21, 3], 8)
);

// true
```

**Complexity Analysis**

Let \(n\) be the array length.

* Best case: \(O(1)\).
* Average case: \(O(n)\).
* Worst case: \(O(n)\).
* Auxiliary space: \(O(1)\).

For sorted arrays, Binary Search can reduce the worst-case time complexity to \(O(\log n)\).

# 🗁 Problem: Find the First Occurrence

**Problem**

Given a sorted array containing duplicate values, find the first index of a target.

Example:

```typescript id="bqf6sl"
const numbers = [1, 2, 2, 2, 3, 4, 5];
const target = 2;
```

Expected result:

```text id="1q27sm"
1
```

Implementation:

```typescript id="jq9f7d"
function firstOccurrence(
  numbers: readonly number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;
  let answer = -1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      answer = middle;
      right = middle - 1;
    } else if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return answer;
}

console.log(
  firstOccurrence([1, 2, 2, 2, 3, 4, 5], 2)
);

// 1
```

When a match is found, the algorithm continues searching the left half.

**Complexity Analysis**

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Find the Last Occurrence

**Problem**

Find the last index of a target in a sorted array containing duplicates.

Implementation:

```typescript id="l2gxbr"
function lastOccurrence(
  numbers: readonly number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;
  let answer = -1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      answer = middle;
      left = middle + 1;
    } else if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return answer;
}

console.log(
  lastOccurrence([1, 2, 2, 2, 3, 4, 5], 2)
);

// 3
```

When a match is found, the algorithm continues searching the right half.

**Complexity Analysis**

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Count Occurrences

**Problem**

Count how many times a target appears in a sorted array.

The first occurrence and last occurrence determine the number of matching elements.

\[
count=last-first+1
\]

Implementation:

```typescript id="3l5k3j"
function countOccurrences(
  numbers: readonly number[],
  target: number
): number {
  const first = firstOccurrence(
    numbers,
    target
  );

  if (first === -1) {
    return 0;
  }

  const last = lastOccurrence(
    numbers,
    target
  );

  return last - first + 1;
}

console.log(
  countOccurrences(
    [1, 2, 2, 2, 3, 4, 5],
    2
  )
);

// 3
```

**Complexity Analysis**

Two Binary Search operations are performed.

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Search Insert Position

**Problem**

Given a sorted array of distinct integers and a target, return the index where the target exists or where it should be inserted to maintain sorted order.

Example:

```typescript id="uf9f8g"
const numbers = [1, 3, 5, 6];

console.log(searchInsert(numbers, 5));
// 2

console.log(searchInsert(numbers, 2));
// 1

console.log(searchInsert(numbers, 7));
// 4
```

Implementation:

```typescript id="t5xw3e"
function searchInsert(
  numbers: readonly number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}
```

This implementation finds the lower bound: the first index whose value is greater than or equal to the target.

**Complexity Analysis**

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Find a Peak Element

**Problem**

A peak element is an element that is strictly greater than its neighboring elements.

For boundary elements, only the existing neighbor is considered.

Given an array where adjacent elements are different, find any peak index.

Example:

```typescript id="8z9lcs"
const numbers = [1, 3, 5, 4, 2];
```

Expected result:

```text id="h0rj71"
2
```

The value `5` is a peak.

Implementation:

```typescript id="eqx8g2"
function findPeakElement(
  numbers: readonly number[]
): number {
  if (numbers.length === 0) {
    return -1;
  }

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (
      numbers[middle] <
      numbers[middle + 1]
    ) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}

console.log(
  findPeakElement([1, 3, 5, 4, 2])
);

// 2
```

If the middle element is smaller than its right neighbor, a peak must exist on the right side. Otherwise, a peak exists at the middle or somewhere on its left side.

**Complexity Analysis**

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Search in a Rotated Sorted Array

**Problem**

A sorted array has been rotated at an unknown pivot.

Find the index of a target value.

Example:

```typescript id="r9b3g8"
const numbers = [4, 5, 6, 7, 0, 1, 2];

console.log(
  searchRotated(numbers, 0)
);

// 4
```

Implementation for distinct values:

```typescript id="d6v8tk"
function searchRotated(
  numbers: readonly number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      return middle;
    }

    if (
      numbers[left] <= numbers[middle]
    ) {
      if (
        numbers[left] <= target &&
        target < numbers[middle]
      ) {
        right = middle - 1;
      } else {
        left = middle + 1;
      }
    } else {
      if (
        numbers[middle] < target &&
        target <= numbers[right]
      ) {
        left = middle + 1;
      } else {
        right = middle - 1;
      }
    }
  }

  return -1;
}
```

At least one half of the current interval is sorted.

The algorithm determines which sorted half can contain the target and discards the other half.

**Complexity Analysis**

* Time complexity: \(O(\log n)\) for distinct values.
* Auxiliary space: \(O(1)\).

With duplicate values, determining the sorted half can become ambiguous. A duplicate-aware variant may need to shrink both boundaries in ambiguous cases, resulting in \(O(n)\) worst-case time.

# 🗁 Problem: Find the Minimum in a Rotated Sorted Array

**Problem**

Find the smallest element in a rotated sorted array containing distinct values.

Example:

```typescript id="kz6n28"
const numbers = [4, 5, 6, 7, 0, 1, 2];
```

Expected result:

```text id="x5y6mk"
0
```

Implementation:

```typescript id="s9zq4n"
function findMinimumRotated(
  numbers: readonly number[]
): number {
  if (numbers.length === 0) {
    throw new RangeError(
      "Array must not be empty."
    );
  }

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] > numbers[right]) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return numbers[left];
}

console.log(
  findMinimumRotated([4, 5, 6, 7, 0, 1, 2])
);

// 0
```

If the middle value is greater than the rightmost value, the minimum must be to the right of the middle.

Otherwise, the minimum is at the middle or to its left.

**Complexity Analysis**

* Time complexity: \(O(\log n)\) for distinct values.
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Search in a Two-Dimensional Matrix

**Problem**

Given a matrix where:

* Each row is sorted in ascending order.
* The first element of each row is greater than the last element of the previous row.

Search for a target value.

Example:

```typescript id="u2gq7p"
const matrix = [
  [1, 3, 5, 7],
  [10, 11, 16, 20],
  [23, 30, 34, 60]
];
```

The matrix can be treated as one sorted virtual array.

For a matrix with `rows` rows and `columns` columns, convert a virtual index into matrix coordinates:

\[
row=\left\lfloor\frac{index}{columns}\right\rfloor
\]

\[
column=index\bmod columns
\]

Implementation:

```typescript id="a5h8wv"
function searchMatrix(
  matrix: readonly (readonly number[])[],
  target: number
): boolean {
  const rows = matrix.length;

  if (rows === 0) {
    return false;
  }

  const columns = matrix[0].length;

  if (columns === 0) {
    return false;
  }

  if (
    matrix.some(
      (row) => row.length !== columns
    )
  ) {
    throw new RangeError(
      "Matrix must be rectangular."
    );
  }

  let left = 0;
  let right = rows * columns - 1;

  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    const row = Math.floor(
      middle / columns
    );

    const column = middle % columns;

    const value = matrix[row][column];

    if (value === target) {
      return true;
    }

    if (value < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return false;
}

console.log(
  searchMatrix(matrix, 16)
);

// true
```

**Complexity Analysis**

Let \(m\) be the number of rows and \(n\) the number of columns.

* Time complexity: \(O(\log(mn))\).
* Auxiliary space: \(O(1)\).

The matrix must satisfy the global sorted-order condition, not merely have individually sorted rows.

# 🗁 Problem: Search in a Row-and-Column Sorted Matrix

**Problem**

Given a matrix where every row and every column is sorted in ascending order, find a target value.

Unlike the previous problem, the matrix does not need to be globally sorted when flattened.

A useful strategy is staircase search.

Start at the top-right corner:

* If the current value equals the target, return its position.
* If it is greater than the target, move left.
* If it is smaller than the target, move down.

Implementation:

```typescript id="zq2a7c"
function searchSortedMatrix(
  matrix: readonly (readonly number[])[],
  target: number
): [number, number] | null {
  const rows = matrix.length;

  if (rows === 0) {
    return null;
  }

  const columns = matrix[0].length;

  if (columns === 0) {
    return null;
  }

  if (
    matrix.some(
      (row) => row.length !== columns
    )
  ) {
    throw new RangeError(
      "Matrix must be rectangular."
    );
  }

  let row = 0;
  let column = columns - 1;

  while (
    row < rows &&
    column >= 0
  ) {
    const value = matrix[row][column];

    if (value === target) {
      return [row, column];
    }

    if (value > target) {
      column--;
    } else {
      row++;
    }
  }

  return null;
}

const grid = [
  [1, 4, 7, 11],
  [2, 5, 8, 12],
  [3, 6, 9, 16],
  [10, 13, 14, 17]
];

console.log(
  searchSortedMatrix(grid, 14)
);

// [3, 2]
```

**Complexity Analysis**

* Time complexity: \(O(m+n)\).
* Auxiliary space: \(O(1)\).

Each step eliminates one row or one column from consideration.

# 🗁 Problem: Find the Kth Smallest Element

**Problem**

Given an unsorted array and an integer `k`, find the kth smallest element.

A sorting-based solution is straightforward:

```typescript id="x2v8ja"
function kthSmallestBySorting(
  numbers: readonly number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k < 1 ||
    k > numbers.length
  ) {
    throw new RangeError(
      "k must be between 1 and the array length."
    );
  }

  const sorted = [...numbers].sort(
    (a, b) => a - b
  );

  return sorted[k - 1];
}
```

For large arrays, Quickselect can find the kth smallest element without fully sorting the array.

Quickselect uses partitioning and repeatedly narrows the search to the relevant side.

```typescript id="4j0g8r"
function kthSmallest(
  input: readonly number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k < 1 ||
    k > input.length
  ) {
    throw new RangeError(
      "k must be between 1 and the array length."
    );
  }

  if (
    input.some(
      (value) => !Number.isFinite(value)
    )
  ) {
    throw new RangeError(
      "All values must be finite numbers."
    );
  }

  const numbers = [...input];
  const targetIndex = k - 1;

  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const pivot = numbers[
      left + Math.floor((right - left) / 2)
    ];

    let lower = left;
    let current = left;
    let upper = right;

    while (current <= upper) {
      if (numbers[current] < pivot) {
        [numbers[lower], numbers[current]] = [
          numbers[current],
          numbers[lower]
        ];

        lower++;
        current++;
      } else if (numbers[current] > pivot) {
        [numbers[current], numbers[upper]] = [
          numbers[upper],
          numbers[current]
        ];

        upper--;
      } else {
        current++;
      }
    }

    if (targetIndex < lower) {
      right = lower - 1;
    } else if (targetIndex > upper) {
      left = upper + 1;
    } else {
      return pivot;
    }
  }

  throw new Error(
    "Unable to find the requested element."
  );
}

console.log(
  kthSmallest([7, 10, 4, 3, 20, 15], 3)
);

// 7
```

This implementation uses three-way partitioning, which handles duplicate values efficiently.

**Complexity Analysis**

For Quickselect:

* Expected time complexity: \(O(n)\).
* Worst-case time complexity: \(O(n^2)\).
* Auxiliary space: \(O(n)\) for the copied array.

The partitioning itself uses \(O(1)\) additional space.

# 🗁 Problem: Find the Missing Number

**Problem**

An array contains distinct integers from the range `0` through `n`, with exactly one number missing.

Find the missing number.

Example:

```typescript id="x3j9kq"
const numbers = [3, 0, 1];
```

Expected result:

```text id="g2l1cf"
2
```

A mathematical approach uses the expected sum:

\[
sum=\frac{n(n+1)}{2}
\]

The difference between the expected sum and actual sum is the missing value.

```typescript id="w3k8yp"
function missingNumber(
  numbers: readonly number[]
): number {
  const n = numbers.length;

  const expected = (n * (n + 1)) / 2;

  const actual = numbers.reduce(
    (sum, value) => sum + value,
    0
  );

  return expected - actual;
}

console.log(
  missingNumber([3, 0, 1])
);

// 2
```

For inputs large enough to exceed JavaScript's safe integer range, use a different representation or a carefully designed XOR-based approach with the required integer constraints.

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Find the Duplicate Number

**Problem**

An array contains `n + 1` integers, where each integer is between `1` and `n`, inclusive.

At least one value is duplicated.

Find a duplicate without modifying the array and using constant auxiliary space.

This problem can be transformed into cycle detection.

Treat each array value as the next index to visit.

The resulting sequence must contain a cycle because there are more elements than possible values.

Floyd's fast and slow pointer algorithm can identify the duplicate.

```typescript id="d9v6xz"
function findDuplicate(
  numbers: readonly number[]
): number {
  if (numbers.length < 2) {
    throw new RangeError(
      "The array must contain at least two values."
    );
  }

  const n = numbers.length - 1;

  if (
    numbers.some(
      (value) =>
        !Number.isInteger(value) ||
        value < 1 ||
        value > n
    )
  ) {
    throw new RangeError(
      "Every value must be an integer from 1 through n."
    );
  }

  let slow = numbers[0];
  let fast = numbers[0];

  do {
    slow = numbers[slow];
    fast = numbers[numbers[fast]];
  } while (slow !== fast);

  slow = numbers[0];

  while (slow !== fast) {
    slow = numbers[slow];
    fast = numbers[fast];
  }

  return slow;
}

console.log(
  findDuplicate([1, 3, 4, 2, 2])
);

// 2
```

**Complexity Analysis**

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

The input constraints are essential to this approach.

# 🗁 Problem: Find the Smallest Divisor

**Problem**

Given a positive integer array and a threshold, find the smallest positive divisor such that the sum of all rounded-up divisions does not exceed the threshold.

For a candidate divisor \(d\):

\[
sum(d)=
\sum_{i=1}^{n}
\left\lceil\frac{numbers[i]}{d}\right\rceil
\]

The candidate is feasible when:

\[
sum(d)\le threshold
\]

Implementation:

```typescript id="j1v8qd"
function smallestDivisor(
  numbers: readonly number[],
  threshold: number
): number {
  if (numbers.length === 0) {
    return 0;
  }

  if (
    numbers.some(
      (value) =>
        !Number.isSafeInteger(value) ||
        value <= 0
    )
  ) {
    throw new RangeError(
      "Values must be positive safe integers."
    );
  }

  if (
    !Number.isSafeInteger(threshold) ||
    threshold < numbers.length
  ) {
    throw new RangeError(
      "Threshold must be at least the number of elements."
    );
  }

  let low = 1;
  let high = Math.max(...numbers);

  while (low < high) {
    const middle =
      low + Math.floor((high - low) / 2);

    let sum = 0;

    for (const value of numbers) {
      sum += Math.ceil(value / middle);

      if (sum > threshold) {
        break;
      }
    }

    if (sum <= threshold) {
      high = middle;
    } else {
      low = middle + 1;
    }
  }

  return low;
}

console.log(
  smallestDivisor([1, 2, 5, 9], 6)
);

// 5
```

**Complexity Analysis**

Let \(n\) be the array length and \(M\) the maximum element.

* Feasibility check: \(O(n)\).
* Binary Search: \(O(\log M)\).
* Total time: \(O(n\log M)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Find the Minimum in a Bitonic Array

**Problem**

A bitonic array first increases and then decreases.

Find its maximum element, which is the peak.

Example:

```typescript id="k9c7pw"
const numbers = [1, 3, 8, 12, 9, 5, 2];
```

Expected result:

```text id="a2d9ve"
12
```

Implementation:

```typescript id="u3j8pw"
function findBitonicPeak(
  numbers: readonly number[]
): number {
  if (numbers.length === 0) {
    throw new RangeError(
      "Array must not be empty."
    );
  }

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (
      numbers[middle] <
      numbers[middle + 1]
    ) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return numbers[left];
}

console.log(
  findBitonicPeak([1, 3, 8, 12, 9, 5, 2])
);

// 12
```

This implementation assumes a strictly increasing section followed by a strictly decreasing section, with no adjacent equal values.

**Complexity Analysis**

* Time complexity: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Search in a Bitonic Array

**Problem**

Find a target in a bitonic array.

A bitonic array contains two ordered regions:

* An ascending region.
* A descending region.

First find the peak index.

Then perform Binary Search on the ascending region and a descending-order Binary Search on the other region.

Implementation:

```typescript id="b2j6yk"
function ascendingBinarySearch(
  numbers: readonly number[],
  target: number,
  left: number,
  right: number
): number {
  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      return middle;
    }

    if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

function descendingBinarySearch(
  numbers: readonly number[],
  target: number,
  left: number,
  right: number
): number {
  while (left <= right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      return middle;
    }

    if (numbers[middle] > target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

function searchBitonicArray(
  numbers: readonly number[],
  target: number
): number {
  if (numbers.length === 0) {
    return -1;
  }

  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (
      numbers[middle] <
      numbers[middle + 1]
    ) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  const peak = left;

  const ascendingResult =
    ascendingBinarySearch(
      numbers,
      target,
      0,
      peak
    );

  if (ascendingResult !== -1) {
    return ascendingResult;
  }

  return descendingBinarySearch(
    numbers,
    target,
    peak + 1,
    numbers.length - 1
  );
}

console.log(
  searchBitonicArray(
    [1, 3, 8, 12, 9, 5, 2],
    5
  )
);

// 5
```

**Complexity Analysis**

* Peak search: \(O(\log n)\).
* Ascending search: \(O(\log n)\).
* Descending search: \(O(\log n)\).
* Total time: \(O(\log n)\).
* Auxiliary space: \(O(1)\).

The implementation assumes a bitonic array with a single peak and strictly monotonic sides.

# 🗁 Choosing the Right Searching Algorithm

Use the input characteristics to guide algorithm selection.

| Input or Requirement | Recommended Approach |
|---|---|
| Unsorted data, one lookup | Linear Search |
| Sorted data, one lookup | Binary Search |
| Sorted data, repeated lookups | Binary Search |
| Sorted data, duplicate boundaries | Lower Bound / Upper Bound |
| Sorted array, target pair | Two Pointers |
| Rotated sorted array | Modified Binary Search |
| Monotonic feasibility | Search on Answer |
| Globally sorted matrix | Flattened Binary Search |
| Row-and-column sorted matrix | Staircase Search |
| Unsorted kth smallest element | Quickselect |
| Repeated membership checks | Hash Set |
| Linked-list cycle | Fast and Slow Pointers |
| Tree search | BST Search or Tree Traversal |
| Graph search | BFS or DFS |

# 🗁 Testing Searching Algorithms

Searching algorithms should be tested against normal cases and boundary conditions.

A useful test matrix includes:

| Test Case | Example |
|---|---|
| Empty input | `[]` |
| Single element | `[5]` |
| Target at beginning | `[1, 2, 3]`, target `1` |
| Target at end | `[1, 2, 3]`, target `3` |
| Target absent | `[1, 2, 3]`, target `4` |
| Duplicate values | `[1, 2, 2, 3]` |
| All values identical | `[4, 4, 4, 4]` |
| Negative values | `[-8, -3, 0, 5]` |
| Large input | Large sorted sequence |
| Invalid constraints | Out-of-range index or invalid dimensions |

For randomized testing, compare optimized implementations against a simple reference implementation.

For example, compare Binary Search results with Linear Search on randomly generated sorted arrays.

# 🗁 Searching Algorithm Design Checklist

Before implementing a searching solution, answer these questions:

* Is the input sorted?
* Is the ordering global or partial?
* Can duplicate values exist?
* Is the input modified during the operation?
* Is the target an exact value or a boundary?
* Can the answer be represented as an ordered numerical range?
* Is there a monotonic condition?
* Can the search space be reduced safely?
* What are the empty-input and invalid-input behaviors?
* What time and auxiliary-space complexity are required?

# 🗁 Practical Exercises

**Beginner**

* Implement Linear Search.
* Implement Iterative Binary Search.
* Find the first occurrence of a target.
* Find the last occurrence of a target.
* Count the occurrences of a target.
* Find the insertion position of a target.

**Intermediate**

* Search in a rotated sorted array.
* Find the minimum in a rotated array.
* Find a peak element.
* Search in a two-dimensional matrix.
* Search in a row-and-column sorted matrix.
* Find the kth smallest element.
* Find the missing number.
* Find the duplicate number.

**Advanced**

* Find the smallest divisor under a threshold.
* Search in a bitonic array.
* Find the median of two sorted arrays.
* Find the kth element of two sorted arrays.
* Find the minimum feasible production time.
* Find the maximum minimum distance between placements.
* Design a searching algorithm for a custom monotonic predicate.

# 🗁 Key Takeaways

* Searching problems include exact lookup, boundary detection, optimization, and structural traversal.
* Linear Search works without ordering but requires \(O(n)\) worst-case time.
* Binary Search uses sorted or monotonic structure to achieve \(O(\log n)\) time.
* Lower Bound and Upper Bound solve duplicate and insertion-position problems.
* Modified Binary Search handles rotated, bitonic, and other specially ordered arrays.
* Two Pointers efficiently solve many pair and partition problems.
* Search on Answer applies Binary Search to a monotonic feasibility condition.
* Matrix searching requires understanding the exact ordering guarantees.
* Quickselect finds order statistics without fully sorting an array.
* Correct algorithm selection depends on input constraints, required output, and complexity requirements.
