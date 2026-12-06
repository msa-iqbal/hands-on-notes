# Array Problems

Array problems are a fundamental part of algorithmic problem-solving. They develop the ability to analyze sequences, manipulate indexes, maintain state, and choose efficient algorithms.

This section brings together common array problem-solving techniques, including traversal, searching, sorting, hashing, two pointers, sliding windows, prefix sums, and in-place modifications.

The objective is not simply to memorize solutions. It is to understand how to recognize patterns, select appropriate data structures, and derive efficient implementations.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Solve common array problems using TypeScript.
* Recognize frequently occurring array problem patterns.
* Choose between brute-force and optimized solutions.
* Apply hashing, two pointers, sliding windows, and prefix sums.
* Handle duplicates, negative values, empty arrays, and boundary conditions.
* Analyze time and space complexity.
* Develop a repeatable approach to solving unfamiliar array problems.

# 🗁 Array Problem-Solving Approach

Before implementing a solution, understand the problem and its constraints.

### 🖆 Problem Analysis

Use the following process:

1. Identify the input and expected output.
2. Determine whether the array is sorted.
3. Identify whether duplicate values are allowed.
4. Determine whether negative numbers or zeroes are possible.
5. Check whether the original array can be modified.
6. Identify whether the problem involves contiguous ranges.
7. Consider the expected input size.
8. Select an appropriate algorithmic pattern.
9. Analyze time and space complexity.
10. Test edge cases.

### 🖆 General Problem-Solving Workflow

```mermaid
flowchart TD
    A["Understand the Problem"] --> B["Identify Constraints"]
    B --> C["Recognize Array Pattern"]
    C --> D["Develop Brute-Force Solution"]
    D --> E["Analyze Complexity"]
    E --> F["Find Optimization"]
    F --> G["Implement in TypeScript"]
    G --> H["Test Edge Cases"]
    H --> I["Verify Complexity"]
```

### 🖆 Common Array Patterns

| Pattern | Typical Use Case |
|---|---|
| Traversal | Inspecting or processing elements |
| Two pointers | Pair problems and in-place transformations |
| Sliding window | Contiguous subarrays and substrings |
| Prefix sum | Range sums and subarray relationships |
| Hash map | Frequency counting and fast lookup |
| Binary search | Searching sorted data |
| Sorting | Ordering values before processing |
| Monotonic stack | Next greater or smaller element |
| Greedy | Locally optimal decisions |
| Dynamic programming | Problems with overlapping subproblems |

# 🗁 Basic Array Problems

### 🖆 Find the Largest Element

**Problem:** Find the largest element in an array.

Example:

```typescript
const numbers = [4, 9, 2, 15, 7];

// Output: 15
```

Implementation:

```typescript
function findLargest(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array cannot be empty");
  }

  let largest = numbers[0];

  for (const number of numbers) {
    if (number > largest) {
      largest = number;
    }
  }

  return largest;
}

console.log(findLargest([4, 9, 2, 15, 7]));
// 15
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Find the Smallest Element

**Problem:** Find the smallest element in an array.

```typescript
function findSmallest(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array cannot be empty");
  }

  let smallest = numbers[0];

  for (const number of numbers) {
    if (number < smallest) {
      smallest = number;
    }
  }

  return smallest;
}

console.log(findSmallest([4, 9, 2, 15, 7]));
// 2
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Find the Second Largest Distinct Element

**Problem:** Find the second-largest distinct value without sorting the array.

Example:

```typescript
const numbers = [10, 5, 10, 8, 7];

// Output: 8
```

Implementation:

```typescript
function secondLargest(
  numbers: number[]
): number | null {
  let largest = -Infinity;
  let second = -Infinity;

  for (const number of numbers) {
    if (number > largest) {
      second = largest;
      largest = number;
    } else if (
      number < largest &&
      number > second
    ) {
      second = number;
    }
  }

  return second === -Infinity
    ? null
    : second;
}

console.log(secondLargest([10, 5, 10, 8, 7]));
// 8

console.log(secondLargest([5, 5, 5]));
// null
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

The algorithm ignores duplicates of the largest value.

### 🖆 Calculate the Sum of Array Elements

**Problem:** Calculate the sum of all elements.

```typescript
function arraySum(numbers: number[]): number {
  let sum = 0;

  for (const number of numbers) {
    sum += number;
  }

  return sum;
}

console.log(arraySum([1, 2, 3, 4, 5]));
// 15
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Calculate the Average

**Problem:** Calculate the arithmetic mean of an array.

```typescript
function arrayAverage(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array cannot be empty");
  }

  return arraySum(numbers) / numbers.length;
}

console.log(arrayAverage([10, 20, 30]));
// 20
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

# 🗁 Searching Problems

### 🖆 Find an Element Using Linear Search

**Problem:** Find the index of a target element.

```typescript
function linearSearch(
  numbers: number[],
  target: number
): number {
  for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] === target) {
      return i;
    }
  }

  return -1;
}

console.log(linearSearch([4, 8, 2, 9], 2));
// 2
```

Complexity:

* Best-case time: `O(1)`.
* Worst-case time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Find the First and Last Occurrence

**Problem:** Given a sorted array, find the first and last indexes of a target.

Example:

```typescript
const numbers = [1, 2, 2, 2, 3, 4];
const target = 2;

// Output: [1, 3]
```

Implementation:

```typescript
function searchRange(
  numbers: number[],
  target: number
): [number, number] {
  function findBoundary(
    findFirst: boolean
  ): number {
    let left = 0;
    let right = numbers.length - 1;
    let answer = -1;

    while (left <= right) {
      const middle =
        left + Math.floor((right - left) / 2);

      if (numbers[middle] === target) {
        answer = middle;

        if (findFirst) {
          right = middle - 1;
        } else {
          left = middle + 1;
        }
      } else if (numbers[middle] < target) {
        left = middle + 1;
      } else {
        right = middle - 1;
      }
    }

    return answer;
  }

  return [
    findBoundary(true),
    findBoundary(false)
  ];
}

console.log(
  searchRange([1, 2, 2, 2, 3, 4], 2)
);
// [1, 3]
```

Complexity:

* Time: `O(log n)`.
* Auxiliary space: `O(1)`.

### 🖆 Find a Missing Number

**Problem:** An array contains distinct integers from `0` through `n`, with exactly one missing number. Find the missing value.

Example:

```typescript
const numbers = [3, 0, 1];

// Output: 2
```

Implementation using the arithmetic sum:

```typescript
function missingNumber(numbers: number[]): number {
  const n = numbers.length;

  const expectedSum = (n * (n + 1)) / 2;

  let actualSum = 0;

  for (const number of numbers) {
    actualSum += number;
  }

  return expectedSum - actualSum;
}

console.log(missingNumber([3, 0, 1]));
// 2
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

For very large integers, JavaScript number precision may become relevant. A BigInt implementation can avoid integer precision loss when inputs and calculations exceed the safe integer range.

# 🗁 Frequency and Hashing Problems

Hash maps and sets are useful when an array problem involves counting, membership checks, or identifying repeated values.

### 🖆 Find Duplicate Elements

**Problem:** Return the distinct values that appear more than once.

```typescript
function findDuplicates(
  numbers: number[]
): number[] {
  const seen = new Set<number>();
  const duplicates = new Set<number>();

  for (const number of numbers) {
    if (seen.has(number)) {
      duplicates.add(number);
    } else {
      seen.add(number);
    }
  }

  return [...duplicates];
}

console.log(
  findDuplicates([1, 2, 3, 2, 4, 1, 5])
);
// [2, 1]
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(n)`.

The output order follows the first repeated occurrence of each duplicated value.

### 🖆 Find the First Non-Repeating Element

**Problem:** Find the first element whose frequency is exactly one.

```typescript
function firstNonRepeating(
  numbers: number[]
): number | null {
  const frequency = new Map<number, number>();

  for (const number of numbers) {
    frequency.set(
      number,
      (frequency.get(number) ?? 0) + 1
    );
  }

  for (const number of numbers) {
    if (frequency.get(number) === 1) {
      return number;
    }
  }

  return null;
}

console.log(
  firstNonRepeating([4, 5, 1, 2, 1, 4])
);
// 5
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(n)`.

### 🖆 Find the Majority Element

**Problem:** Find an element that appears more than `n / 2` times.

The Boyer–Moore Voting Algorithm finds a candidate in linear time and constant auxiliary space.

```typescript
function majorityElement(
  numbers: number[]
): number | null {
  if (numbers.length === 0) {
    return null;
  }

  let candidate = 0;
  let count = 0;

  for (const number of numbers) {
    if (count === 0) {
      candidate = number;
    }

    count += number === candidate ? 1 : -1;
  }

  let occurrences = 0;

  for (const number of numbers) {
    if (number === candidate) {
      occurrences++;
    }
  }

  return occurrences > numbers.length / 2
    ? candidate
    : null;
}

console.log(
  majorityElement([2, 2, 1, 1, 2, 2, 2])
);
// 2

console.log(
  majorityElement([1, 2, 3, 4])
);
// null
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

The second traversal is necessary when the problem does not guarantee that a majority element exists.

# 🗁 Two-Pointer Problems

Two pointers are particularly useful for sorted arrays, pair relationships, and in-place modifications.

### 🖆 Two Sum in a Sorted Array

**Problem:** Find two elements in a sorted array whose sum equals a target.

Example:

```typescript
const numbers = [1, 2, 4, 6, 8, 9];
const target = 10;

// Output: [1, 5]
// The elements are 2 and 8.
```

Implementation:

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

console.log(
  twoSumSorted([1, 2, 4, 6, 8, 9], 10)
);
// [1, 4]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Move Zeroes to the End

**Problem:** Move all zeroes to the end while preserving the relative order of nonzero elements.

```typescript
function moveZeroes(numbers: number[]): void {
  let writeIndex = 0;

  for (let readIndex = 0; readIndex < numbers.length; readIndex++) {
    if (numbers[readIndex] !== 0) {
      [
        numbers[writeIndex],
        numbers[readIndex]
      ] = [
        numbers[readIndex],
        numbers[writeIndex]
      ];

      writeIndex++;
    }
  }
}

const values = [0, 1, 0, 3, 12];

moveZeroes(values);

console.log(values);
// [1, 3, 12, 0, 0]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

The function modifies the original array.

### 🖆 Remove Duplicates From a Sorted Array

**Problem:** Remove duplicates in place from a sorted array and return the number of unique elements.

```typescript
function removeDuplicates(
  numbers: number[]
): number {
  if (numbers.length === 0) {
    return 0;
  }

  let writeIndex = 1;

  for (let readIndex = 1; readIndex < numbers.length; readIndex++) {
    if (
      numbers[readIndex] !==
      numbers[writeIndex - 1]
    ) {
      numbers[writeIndex] = numbers[readIndex];
      writeIndex++;
    }
  }

  return writeIndex;
}

const values = [1, 1, 2, 2, 3, 4, 4];

const length = removeDuplicates(values);

console.log(length); // 4
console.log(values.slice(0, length));
// [1, 2, 3, 4]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

Only the first `length` elements are part of the deduplicated result. The remaining array positions are not required to contain any particular values.

# 🗁 Sliding Window Problems

Sliding windows are effective when the problem involves contiguous subarrays or substrings.

### 🖆 Maximum Sum of a Subarray of Size K

**Problem:** Find the maximum sum among all contiguous subarrays of exactly `k` elements.

```typescript
function maxSumOfSizeK(
  numbers: number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > numbers.length
  ) {
    throw new Error("Invalid window size");
  }

  let windowSum = 0;

  for (let i = 0; i < k; i++) {
    windowSum += numbers[i];
  }

  let maximum = windowSum;

  for (let right = k; right < numbers.length; right++) {
    windowSum +=
      numbers[right] - numbers[right - k];

    maximum = Math.max(maximum, windowSum);
  }

  return maximum;
}

console.log(
  maxSumOfSizeK([2, 1, 5, 1, 3, 2], 3)
);
// 9
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Longest Subarray With At Most K Distinct Values

**Problem:** Find the maximum length of a contiguous subarray containing no more than `k` distinct values.

```typescript
function longestAtMostKDistinct(
  numbers: number[],
  k: number
): number {
  if (k <= 0) {
    return 0;
  }

  const frequency = new Map<number, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < numbers.length; right++) {
    const value = numbers[right];

    frequency.set(
      value,
      (frequency.get(value) ?? 0) + 1
    );

    while (frequency.size > k) {
      const outgoing = numbers[left];
      const count = frequency.get(outgoing)!;

      if (count === 1) {
        frequency.delete(outgoing);
      } else {
        frequency.set(outgoing, count - 1);
      }

      left++;
    }

    maximumLength = Math.max(
      maximumLength,
      right - left + 1
    );
  }

  return maximumLength;
}

console.log(
  longestAtMostKDistinct([1, 2, 1, 2, 3], 2)
);
// 4
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(min(n, k))`.

# 🗁 Prefix Sum Problems

Prefix sums are useful for range calculations and subarray relationships.

### 🖆 Find the Pivot Index

**Problem:** Find an index where the sum of all elements to its left equals the sum of all elements to its right.

Example:

```typescript
const numbers = [1, 7, 3, 6, 5, 6];

// Output: 3
```

Implementation:

```typescript
function pivotIndex(numbers: number[]): number {
  const totalSum = numbers.reduce(
    (sum, number) => sum + number,
    0
  );

  let leftSum = 0;

  for (let i = 0; i < numbers.length; i++) {
    const rightSum =
      totalSum - leftSum - numbers[i];

    if (leftSum === rightSum) {
      return i;
    }

    leftSum += numbers[i];
  }

  return -1;
}

console.log(
  pivotIndex([1, 7, 3, 6, 5, 6])
);
// 3
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Count Subarrays With Sum K

**Problem:** Count all contiguous subarrays whose sum equals `k`.

```typescript
function countSubarraysWithSum(
  numbers: number[],
  k: number
): number {
  const frequency = new Map<number, number>();

  frequency.set(0, 1);

  let prefixSum = 0;
  let count = 0;

  for (const number of numbers) {
    prefixSum += number;

    count +=
      frequency.get(prefixSum - k) ?? 0;

    frequency.set(
      prefixSum,
      (frequency.get(prefixSum) ?? 0) + 1
    );
  }

  return count;
}

console.log(
  countSubarraysWithSum([1, 1, 1], 2)
);
// 2
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(n)`.

# 🗁 Sorting-Based Array Problems

Sorting can simplify problems involving ordering, duplicates, intervals, and pair comparisons.

### 🖆 Merge Two Sorted Arrays

**Problem:** Merge two sorted arrays into one sorted array.

```typescript
function mergeSortedArrays(
  first: number[],
  second: number[]
): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (
    i < first.length &&
    j < second.length
  ) {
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

console.log(
  mergeSortedArrays(
    [1, 3, 5],
    [2, 4, 6]
  )
);
// [1, 2, 3, 4, 5, 6]
```

Complexity:

* Time: `O(n + m)`.
* Auxiliary space: `O(n + m)` for the result.

### 🖆 Find the Intersection of Two Arrays

**Problem:** Return the distinct values present in both arrays.

```typescript
function intersection(
  first: number[],
  second: number[]
): number[] {
  const values = new Set(first);
  const result = new Set<number>();

  for (const number of second) {
    if (values.has(number)) {
      result.add(number);
    }
  }

  return [...result];
}

console.log(
  intersection([1, 2, 2, 3], [2, 2, 4, 3])
);
// [2, 3]
```

Complexity:

* Time: `O(n + m)` expected.
* Auxiliary space: `O(n + m)` including the result.

### 🖆 Merge Overlapping Intervals

**Problem:** Merge all overlapping intervals.

Example:

```typescript
const intervals = [
  [1, 3],
  [2, 6],
  [8, 10],
  [15, 18]
];

// Output:
// [[1, 6], [8, 10], [15, 18]]
```

Implementation:

```typescript
type Interval = [number, number];

function mergeIntervals(
  intervals: Interval[]
): Interval[] {
  if (intervals.length === 0) {
    return [];
  }

  const sorted = intervals
    .map(([start, end]) => [start, end] as Interval)
    .sort((a, b) => a[0] - b[0]);

  const merged: Interval[] = [
    [...sorted[0]] as Interval
  ];

  for (let i = 1; i < sorted.length; i++) {
    const current = sorted[i];
    const previous = merged[merged.length - 1];

    if (current[0] <= previous[1]) {
      previous[1] = Math.max(
        previous[1],
        current[1]
      );
    } else {
      merged.push([...current] as Interval);
    }
  }

  return merged;
}

console.log(
  mergeIntervals([
    [1, 3],
    [2, 6],
    [8, 10],
    [15, 18]
  ])
);
// [[1, 6], [8, 10], [15, 18]]
```

Complexity:

* Time: `O(n log n)` due to sorting.
* Auxiliary space: `O(n)` for the copied and merged intervals.

This implementation treats intervals that touch at an endpoint as overlapping.

# 🗁 Advanced Array Problems

### 🖆 Product of Array Except Self

**Problem:** Return an array where each position contains the product of every other element, without using division.

Example:

```typescript
const numbers = [1, 2, 3, 4];

// Output: [24, 12, 8, 6]
```

Implementation:

```typescript
function productExceptSelf(
  numbers: number[]
): number[] {
  const result = new Array<number>(
    numbers.length
  ).fill(1);

  let prefixProduct = 1;

  for (let i = 0; i < numbers.length; i++) {
    result[i] = prefixProduct;
    prefixProduct *= numbers[i];
  }

  let suffixProduct = 1;

  for (let i = numbers.length - 1; i >= 0; i--) {
    result[i] *= suffixProduct;
    suffixProduct *= numbers[i];
  }

  return result;
}

console.log(
  productExceptSelf([1, 2, 3, 4])
);
// [24, 12, 8, 6]
```

The first pass stores products of elements to the left. The second pass multiplies each position by the product of elements to the right.

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)` excluding the output array.

### 🖆 Maximum Subarray Sum

**Problem:** Find the maximum sum of a non-empty contiguous subarray.

This problem can be solved using Kadane's algorithm.

```typescript
function maximumSubarraySum(
  numbers: number[]
): number {
  if (numbers.length === 0) {
    throw new Error("Array cannot be empty");
  }

  let currentSum = numbers[0];
  let maximumSum = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    currentSum = Math.max(
      numbers[i],
      currentSum + numbers[i]
    );

    maximumSum = Math.max(
      maximumSum,
      currentSum
    );
  }

  return maximumSum;
}

console.log(
  maximumSubarraySum(
    [-2, 1, -3, 4, -1, 2, 1, -5, 4]
  )
);
// 6
```

The maximum subarray is:

```text
[4, -1, 2, 1]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Trapping Rain Water

**Problem:** Given an array representing elevation heights, calculate how much water can be trapped after rainfall.

Example:

```typescript
const heights = [
  0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1
];

// Output: 6
```

A two-pointer solution tracks the maximum height encountered from each side.

```typescript
function trapRainWater(
  heights: number[]
): number {
  let left = 0;
  let right = heights.length - 1;

  let leftMaximum = 0;
  let rightMaximum = 0;

  let water = 0;

  while (left < right) {
    if (heights[left] <= heights[right]) {
      leftMaximum = Math.max(
        leftMaximum,
        heights[left]
      );

      water += leftMaximum - heights[left];
      left++;
    } else {
      rightMaximum = Math.max(
        rightMaximum,
        heights[right]
      );

      water += rightMaximum - heights[right];
      right--;
    }
  }

  return water;
}

console.log(
  trapRainWater([
    0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1
  ])
);
// 6
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

The solution assumes nonnegative elevation heights.

### 🖆 Rotate Array to the Right

**Problem:** Rotate an array to the right by `k` positions in place.

Example:

```typescript
const numbers = [1, 2, 3, 4, 5, 6, 7];

// Rotate by 3:
// [5, 6, 7, 1, 2, 3, 4]
```

Implementation:

```typescript
function rotateArray(
  numbers: number[],
  k: number
): void {
  const n = numbers.length;

  if (n === 0) {
    return;
  }

  const rotations = ((k % n) + n) % n;

  function reverse(
    left: number,
    right: number
  ): void {
    while (left < right) {
      [
        numbers[left],
        numbers[right]
      ] = [
        numbers[right],
        numbers[left]
      ];

      left++;
      right--;
    }
  }

  reverse(0, n - 1);
  reverse(0, rotations - 1);
  reverse(rotations, n - 1);
}

const values = [1, 2, 3, 4, 5, 6, 7];

rotateArray(values, 3);

console.log(values);
// [5, 6, 7, 1, 2, 3, 4]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

The modulo normalization also supports negative rotation counts.

# 🗁 Array Problem Complexity Reference

The following table summarizes the main techniques and representative problems.

| Problem or Technique | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Find largest element | `O(n)` | `O(1)` |
| Find second-largest distinct | `O(n)` | `O(1)` |
| Linear search | `O(n)` | `O(1)` |
| Binary search | `O(log n)` | `O(1)` |
| Find duplicates using sets | `O(n)` expected | `O(n)` |
| Majority element | `O(n)` | `O(1)` |
| Two sum in sorted array | `O(n)` | `O(1)` |
| Maximum fixed-size window sum | `O(n)` | `O(1)` |
| Count subarrays with sum K | `O(n)` expected | `O(n)` |
| Merge sorted arrays | `O(n + m)` | `O(n + m)` |
| Merge intervals | `O(n log n)` | `O(n)` |
| Product except self | `O(n)` | `O(1)` excluding output |
| Maximum subarray sum | `O(n)` | `O(1)` |
| Trapping rain water | `O(n)` | `O(1)` |
| Rotate array | `O(n)` | `O(1)` |

Expected hash-map and hash-set complexities assume normal hash distribution and efficient operations.

# 🗁 Common Array Problem Mistakes

### 🖆 Off-by-One Errors

Array indexes start at zero.

For an array of length `n`, the valid indexes are:

```typescript
0 through n - 1
```

For an inclusive range, its length is:

```typescript
const length = right - left + 1;
```

### 🖆 Incorrect Initialization

For maximum or minimum calculations, initializing the result to zero can fail when every element is negative or positive, respectively.

Prefer initializing from the first element when the array must be non-empty.

### 🖆 Modifying the Original Array Unexpectedly

Some algorithms operate in place.

Others create a copy.

For example:

```typescript
const copy = numbers.slice();
```

The `slice()` method creates a shallow copy. For arrays of primitive numbers, this is sufficient to create an independent array of values.

### 🖆 Ignoring Empty Arrays

Always consider what should happen when the input array is empty.

Possible approaches include:

* Return `null`.
* Return `-1`.
* Return an empty array.
* Return zero when mathematically appropriate.
* Throw an error when an answer cannot be defined.

The correct behavior depends on the problem specification.

### 🖆 Using the Wrong Pattern

A common source of inefficient solutions is selecting an unsuitable algorithm.

Examples:

* Using nested loops for a problem that supports hashing.
* Recalculating overlapping sums instead of using sliding windows.
* Sorting an array when an `O(n)` approach exists.
* Using sliding-window shrinking when negative values invalidate its assumptions.
* Applying binary search to unsorted data without a valid search invariant.

# 🗁 Array Problem Practice Roadmap

Use this progression to strengthen array problem-solving skills.

### 🖆 Beginner Level

* Find the largest and smallest element.
* Find the second-largest distinct element.
* Reverse an array.
* Calculate the sum and average.
* Search for an element.
* Count even and odd values.
* Find duplicates.
* Remove duplicates from a sorted array.
* Move zeroes to the end.
* Find a missing number.

### 🖆 Intermediate Level

* Two Sum.
* Three Sum.
* Maximum subarray sum.
* Maximum sum of a fixed-size subarray.
* Product of array except self.
* Rotate an array.
* Merge two sorted arrays.
* Merge overlapping intervals.
* Find the majority element.
* Find the pivot index.
* Count subarrays with sum K.
* Find the longest substring without repeating characters.

### 🖆 Advanced Level

* Trapping Rain Water.
* Sliding Window Maximum.
* First Missing Positive.
* Median of Two Sorted Arrays.
* Count Inversions.
* Largest Rectangle in Histogram.
* Subarray Sum Divisible by K.
* Maximum Product Subarray.
* Count Smaller Numbers After Self.
* Maximum Sum Circular Subarray.

# 🗁 Key Takeaways

* Array problems often combine multiple algorithmic patterns.
* Two pointers are effective for sorted arrays and in-place transformations.
* Sliding windows optimize many contiguous-range problems.
* Prefix sums simplify cumulative and range-based calculations.
* Hash maps and sets provide efficient expected-time lookup and frequency counting.
* Sorting can simplify ordering, interval, and duplicate-related problems.
* Always consider input constraints, edge cases, mutation requirements, and complexity.
* Understanding the underlying pattern is more valuable than memorizing individual solutions.
