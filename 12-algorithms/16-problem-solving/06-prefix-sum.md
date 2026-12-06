# Prefix Sum

Prefix Sum is an algorithmic technique that stores cumulative sums of elements in an array to make range-sum calculations more efficient.

Instead of calculating the sum of a range from the beginning every time, prefix sums allow the result to be obtained using a subtraction of two previously calculated cumulative sums.

Prefix Sum is useful for:

* Calculating range sums efficiently.
* Answering multiple range-sum queries.
* Finding subarrays with a target sum.
* Solving cumulative frequency problems.
* Processing two-dimensional matrix regions.
* Optimizing repeated calculations.
* Supporting other techniques such as hashing and binary search.

A prefix sum can transform repeated range-sum calculations from O(n) per query into O(1) per query after O(n) preprocessing.

# 🗁 Understanding Prefix Sum

### 🖆 What Is a Prefix Sum?

A prefix sum represents the cumulative sum of elements from the beginning of an array up to a particular position.

Consider the following array:

```typescript
const numbers = [2, 4, 1, 5, 3];
```

Its cumulative sums are:

| Index | Value | Prefix sum |
|---:|---:|---:|
| 0 | 2 | 2 |
| 1 | 4 | 6 |
| 2 | 1 | 7 |
| 3 | 5 | 12 |
| 4 | 3 | 15 |

The prefix sum array is:

```typescript
const prefix = [2, 6, 7, 12, 15];
```

Each prefix value contains the sum of all elements up to that index.

### 🖆 Prefix Sum Formula

For an input array `numbers`, define:

\[
prefix[i] = \sum_{j=0}^{i} numbers[j]
\]

The recurrence relation is:

\[
prefix[i] = prefix[i-1] + numbers[i]
\]

The initial value is:

\[
prefix[0] = numbers[0]
\]

This definition uses an inclusive prefix array.

### 🖆 Half-Open Prefix Sum

A commonly preferred implementation uses an additional initial zero.

For an array of length `n`, the prefix array has length `n + 1`.

\[
prefix[0] = 0
\]

\[
prefix[i+1] = prefix[i] + numbers[i]
\]

Example:

```typescript
const numbers = [2, 4, 1, 5, 3];
const prefix = [0, 2, 6, 7, 12, 15];
```

This convention makes range queries simpler because it avoids special handling when the range starts at index zero.

# 🗁 Building a Prefix Sum Array

### 🖆 Basic Implementation

```typescript
function buildPrefixSum(numbers: number[]): number[] {
  const prefix = new Array<number>(numbers.length + 1);

  prefix[0] = 0;

  for (let i = 0; i < numbers.length; i++) {
    prefix[i + 1] = prefix[i] + numbers[i];
  }

  return prefix;
}

console.log(buildPrefixSum([2, 4, 1, 5, 3]));
// [0, 2, 6, 7, 12, 15]
```

Complexity:

* Time: O(n).
* Auxiliary space: O(n).

### 🖆 Understanding the Construction

For each element:

1. Read the previous cumulative sum.
2. Add the current array element.
3. Store the result in the next prefix position.

```mermaid
flowchart TD
    A["Initialize prefix[0] = 0"] --> B["Read numbers[i]"]
    B --> C["Calculate prefix[i + 1]"]
    C --> D["prefix[i + 1] = prefix[i] + numbers[i]"]
    D --> E{"More elements?"}
    E -->|Yes| B
    E -->|No| F["Return prefix array"]
```

The resulting prefix array contains all cumulative sums needed for subsequent queries.

# 🗁 Range Sum Queries

### 🖆 Sum of a Range

Suppose we need the sum of elements from index `left` through index `right`, inclusive.

Using a half-open prefix array:

\[
sum(left,right) = prefix[right+1] - prefix[left]
\]

Why does this work?

* `prefix[right + 1]` contains the sum from index `0` through `right`.
* `prefix[left]` contains the sum from index `0` through `left - 1`.
* Subtracting removes the elements before the requested range.

### 🖆 Range Sum Implementation

```typescript
function rangeSum(
  prefix: number[],
  left: number,
  right: number
): number {
  const n = prefix.length - 1;

  if (
    !Number.isInteger(left) ||
    !Number.isInteger(right) ||
    left < 0 ||
    right < left ||
    right >= n
  ) {
    throw new Error("Invalid range");
  }

  return prefix[right + 1] - prefix[left];
}

const numbers = [2, 4, 1, 5, 3];
const prefix = buildPrefixSum(numbers);

console.log(rangeSum(prefix, 1, 3));
// 10
```

The requested range is:

```typescript
[4, 1, 5]
```

Its sum is `10`.

Complexity:

* Preprocessing: O(n).
* Each range query: O(1).
* Auxiliary space: O(n).

### 🖆 Multiple Range Queries

Prefix sums become particularly useful when many queries must be answered for the same array.

```typescript
function answerRangeQueries(
  numbers: number[],
  queries: Array<[number, number]>
): number[] {
  const prefix = buildPrefixSum(numbers);

  return queries.map(([left, right]) =>
    rangeSum(prefix, left, right)
  );
}

const numbers = [3, 2, 7, 5, 1, 4];

const queries: Array<[number, number]> = [
  [0, 2],
  [1, 4],
  [2, 5]
];

console.log(answerRangeQueries(numbers, queries));
// [12, 15, 17]
```

Complexity:

* Prefix construction: O(n).
* Query processing: O(q), where `q` is the number of queries.
* Total time: O(n + q).
* Auxiliary space: O(n), excluding the returned results.

Without prefix sums, answering every query independently could require O(n × q) time in the worst case.

# 🗁 Prefix Sum Patterns

### 🖆 Prefix Sum With Hash Map

A hash map can store how many times a particular prefix sum has appeared.

This is useful when a problem asks for the number of subarrays whose sum equals a target.

### 🖆 Count Subarrays With Sum K

Given an integer array and a target `k`, count the number of contiguous subarrays whose sum equals `k`.

The key relationship is:

\[
currentPrefix - previousPrefix = k
\]

Therefore:

\[
previousPrefix = currentPrefix - k
\]

We can count how many previous prefix sums equal `currentPrefix - k`.

```typescript
function countSubarraysWithSum(
  numbers: number[],
  k: number
): number {
  const frequencies = new Map<number, number>();

  frequencies.set(0, 1);

  let prefixSum = 0;
  let count = 0;

  for (const number of numbers) {
    prefixSum += number;

    const required = prefixSum - k;

    count += frequencies.get(required) ?? 0;

    frequencies.set(
      prefixSum,
      (frequencies.get(prefixSum) ?? 0) + 1
    );
  }

  return count;
}

console.log(countSubarraysWithSum([1, 1, 1], 2));
// 2
```

The two matching subarrays are:

```typescript
[1, 1]
[1, 1]
```

This technique also works with negative numbers because it does not depend on the monotonic behavior of a running sum.

Complexity:

* Expected time: O(n).
* Auxiliary space: O(n).

### 🖆 Longest Subarray With Sum K

Find the maximum length of a contiguous subarray whose sum equals `k`.

Store the earliest index at which each prefix sum appears.

```typescript
function longestSubarrayWithSum(
  numbers: number[],
  k: number
): number {
  const firstIndex = new Map<number, number>();

  firstIndex.set(0, -1);

  let prefixSum = 0;
  let maximumLength = 0;

  for (let i = 0; i < numbers.length; i++) {
    prefixSum += numbers[i];

    const required = prefixSum - k;
    const previousIndex = firstIndex.get(required);

    if (previousIndex !== undefined) {
      maximumLength = Math.max(
        maximumLength,
        i - previousIndex
      );
    }

    if (!firstIndex.has(prefixSum)) {
      firstIndex.set(prefixSum, i);
    }
  }

  return maximumLength;
}

console.log(
  longestSubarrayWithSum([1, -1, 5, -2, 3], 3)
);
// 4
```

The longest matching subarray is:

```typescript
[1, -1, 5, -2]
```

Complexity:

* Expected time: O(n).
* Auxiliary space: O(n).

Keeping the earliest occurrence is important because it maximizes the length of a matching range.

### 🖆 Check Whether a Subarray Has Sum Zero

A non-empty subarray has sum zero if two prefix sums at different positions are equal.

```typescript
function hasZeroSumSubarray(numbers: number[]): boolean {
  const seen = new Set<number>();

  let prefixSum = 0;

  seen.add(0);

  for (const number of numbers) {
    prefixSum += number;

    if (seen.has(prefixSum)) {
      return true;
    }

    seen.add(prefixSum);
  }

  return false;
}

console.log(hasZeroSumSubarray([4, 2, -3, 1, 6]));
// true
```

Complexity:

* Expected time: O(n).
* Auxiliary space: O(n).

# 🗁 Prefix Sum With Different Operations

### 🖆 Prefix Product

Prefix-style accumulation can also be applied to multiplication.

However, multiplication requires special consideration for zeros and division.

For example, prefix and suffix products can solve the product-of-array-except-self problem without division.

```typescript
function productExceptSelf(numbers: number[]): number[] {
  const n = numbers.length;
  const result = new Array<number>(n).fill(1);

  let prefixProduct = 1;

  for (let i = 0; i < n; i++) {
    result[i] = prefixProduct;
    prefixProduct *= numbers[i];
  }

  let suffixProduct = 1;

  for (let i = n - 1; i >= 0; i--) {
    result[i] *= suffixProduct;
    suffixProduct *= numbers[i];
  }

  return result;
}

console.log(productExceptSelf([1, 2, 3, 4]));
// [24, 12, 8, 6]
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1), excluding the output array.

### 🖆 Prefix XOR

Prefix XOR supports efficient range-XOR queries.

Define:

\[
prefixXor[0] = 0
\]

\[
prefixXor[i+1] = prefixXor[i] \oplus numbers[i]
\]

The XOR of an inclusive range is:

\[
rangeXor(left,right) =
prefixXor[right+1] \oplus prefixXor[left]
\]

This works because:

\[
a \oplus a = 0
\]

and:

\[
a \oplus 0 = a
\]

Implementation:

```typescript
function buildPrefixXor(numbers: number[]): number[] {
  const prefix = new Array<number>(numbers.length + 1);

  prefix[0] = 0;

  for (let i = 0; i < numbers.length; i++) {
    prefix[i + 1] = prefix[i] ^ numbers[i];
  }

  return prefix;
}

function rangeXor(
  prefix: number[],
  left: number,
  right: number
): number {
  const n = prefix.length - 1;

  if (
    !Number.isInteger(left) ||
    !Number.isInteger(right) ||
    left < 0 ||
    right < left ||
    right >= n
  ) {
    throw new Error("Invalid range");
  }

  return prefix[right + 1] ^ prefix[left];
}

const numbers = [5, 2, 7, 3];
const prefix = buildPrefixXor(numbers);

console.log(rangeXor(prefix, 1, 3));
// 6
```

JavaScript bitwise XOR operates on 32-bit integer representations. Use an appropriate representation if the input requires wider integer precision.

Complexity:

* Construction: O(n).
* Each query: O(1).
* Auxiliary space: O(n).

# 🗁 Two-Dimensional Prefix Sum

### 🖆 Understanding Matrix Prefix Sums

A two-dimensional prefix sum stores cumulative sums over rectangular regions of a matrix.

It allows the sum of any rectangular submatrix to be calculated in O(1) time after O(rows × columns) preprocessing.

Consider:

```typescript
const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];
```

The two-dimensional prefix matrix uses an additional zero row and zero column.

Its recurrence is:

\[
prefix[i+1][j+1] =
matrix[i][j]

* prefix[i][j+1]
* prefix[i+1][j]

* prefix[i][j]
\]

The last subtraction removes the overlapping upper-left region, which was counted twice.

### 🖆 Build a Two-Dimensional Prefix Sum

```typescript
function build2DPrefixSum(
  matrix: number[][]
): number[][] {
  const rows = matrix.length;
  const columns = matrix[0]?.length ?? 0;

  if (
    matrix.some((row) => row.length !== columns)
  ) {
    throw new Error("Matrix must be rectangular");
  }

  const prefix = Array.from(
    { length: rows + 1 },
    () => new Array<number>(columns + 1).fill(0)
  );

  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < columns; j++) {
      prefix[i + 1][j + 1] =
        matrix[i][j] +
        prefix[i][j + 1] +
        prefix[i + 1][j] -
        prefix[i][j];
    }
  }

  return prefix;
}
```

Complexity:

* Time: O(rows × columns).
* Auxiliary space: O(rows × columns).

### 🖆 Query a Rectangular Region

Given inclusive coordinates:

* `top`
* `left`
* `bottom`
* `right`

The rectangle sum is:

\[
\begin{aligned}
sum ={}&
prefix[bottom+1][right+1]\\
&- prefix[top][right+1]\\
&- prefix[bottom+1][left]\\
&+ prefix[top][left]
\end{aligned}
\]

The addition restores the overlapping region that was subtracted twice.

```typescript
function rectangleSum(
  prefix: number[][],
  top: number,
  left: number,
  bottom: number,
  right: number
): number {
  const rows = prefix.length - 1;
  const columns = prefix[0]?.length - 1 ?? 0;

  if (
    !Number.isInteger(top) ||
    !Number.isInteger(left) ||
    !Number.isInteger(bottom) ||
    !Number.isInteger(right) ||
    top < 0 ||
    left < 0 ||
    bottom < top ||
    right < left ||
    bottom >= rows ||
    right >= columns
  ) {
    throw new Error("Invalid rectangle");
  }

  return (
    prefix[bottom + 1][right + 1] -
    prefix[top][right + 1] -
    prefix[bottom + 1][left] +
    prefix[top][left]
  );
}

const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

const prefix = build2DPrefixSum(matrix);

console.log(rectangleSum(prefix, 0, 0, 1, 1));
// 12
```

The selected rectangle is:

```typescript
[
  [1, 2],
  [4, 5]
]
```

Complexity:

* Preprocessing: O(rows × columns).
* Each query: O(1).
* Auxiliary space: O(rows × columns).

# 🗁 Prefix Sum and Other Algorithms

### 🖆 Prefix Sum vs Sliding Window

Both techniques process contiguous ranges, but they solve different types of problems.

| Characteristic | Prefix Sum | Sliding Window |
|---|---|---|
| Main idea | Store cumulative results | Maintain a moving range |
| Range sum query | O(1) after preprocessing | Usually maintains one active range |
| Multiple arbitrary queries | Very suitable | Usually less suitable |
| Negative values | Supported for sums | Some sum-based patterns fail |
| Preprocessing | Usually O(n) | Often unnecessary |
| Additional memory | Usually O(n) | Often O(1) or state-dependent |

Use prefix sums when many arbitrary range queries are required.

Use sliding windows when a contiguous range moves through the input and its state can be updated efficiently.

### 🖆 Prefix Sum vs Difference Array

Prefix sums answer queries using cumulative information.

Difference arrays are useful for efficiently applying multiple range updates.

For example, suppose we need to add a value `x` to every element between indices `left` and `right`, inclusive.

Instead of updating every element, maintain a difference array:

```typescript
function rangeAdd(
  difference: number[],
  left: number,
  right: number,
  value: number
): void {
  difference[left] += value;

  if (right + 1 < difference.length) {
    difference[right + 1] -= value;
  }
}
```

After applying all updates, calculate the prefix sum of the difference array to obtain the final values.

### 🖆 Prefix Sum With Binary Search

If all array elements are non-negative, prefix sums are non-decreasing.

This property can support binary search for the smallest prefix position satisfying a target condition.

However, if negative elements exist, prefix sums are not necessarily sorted, so ordinary binary search is not generally valid.

# 🗁 Common Prefix Sum Mistakes

### 🖆 Incorrect Indexing

The most common mistake is mixing inclusive prefix arrays with half-open prefix arrays.

For the half-open convention:

```typescript
prefix[0] = 0;
prefix[i + 1] = prefix[i] + numbers[i];
```

The sum from `left` through `right`, inclusive, is:

```typescript
prefix[right + 1] - prefix[left]
```

### 🖆 Forgetting the Initial Zero

The initial zero makes ranges starting at index zero work naturally.

Without it, special cases are required.

### 🖆 Using the Wrong Range Boundaries

A range query must satisfy:

\[
0 \leq left \leq right < n
\]

Always validate the range when the function contract requires it.

### 🖆 Incorrect Two-Dimensional Inclusion-Exclusion

For matrix queries, the upper-left overlap must be added back after subtracting the top and left regions.

Forgetting this addition produces an incorrect result.

### 🖆 Integer Overflow and Precision

Prefix sums may become larger than individual array values.

JavaScript `number` supports exact integer arithmetic only through `Number.MAX_SAFE_INTEGER`.

If exact sums can exceed that limit, use `bigint` and ensure all values and calculations use the same numeric type.

### 🖆 Rebuilding Prefix Sums Unnecessarily

If the original array does not change, build the prefix array once and reuse it for all queries.

Rebuilding it for every query eliminates much of the performance benefit.

# 🗁 Practical Prefix Sum Checklist

### 🖆 Before Implementation

* [ ] Determine whether the problem involves cumulative operations.
* [ ] Identify whether range queries are required.
* [ ] Choose an inclusive or half-open prefix convention.
* [ ] Identify the required operation: sum, XOR, product, or another associative operation.
* [ ] Check whether negative values are allowed.
* [ ] Determine the number of queries.
* [ ] Check numeric range and precision requirements.

### 🖆 During Implementation

* [ ] Initialize the prefix array correctly.
* [ ] Build cumulative values in the correct order.
* [ ] Use consistent index boundaries.
* [ ] Validate range queries.
* [ ] Reuse preprocessing results.
* [ ] Handle empty inputs according to the contract.

### 🖆 After Implementation

* [ ] Test a range starting at index zero.
* [ ] Test a range ending at the final index.
* [ ] Test a single-element range.
* [ ] Test the entire array.
* [ ] Test negative values where supported.
* [ ] Test multiple queries.
* [ ] Verify the time and space complexity.

# 🗁 Summary

Prefix Sum is a fundamental technique for efficiently processing cumulative information and range queries.

A half-open prefix array begins with zero and stores cumulative results, allowing an inclusive range sum to be calculated using:

\[
sum(left,right) = prefix[right+1] - prefix[left]
\]

Prefix sums are especially valuable when many range queries must be answered against an unchanged array.

The technique can be extended to frequency counting, target-sum subarrays, XOR queries, and two-dimensional matrix regions.

Understanding prefix construction, range boundaries, hash-map combinations, and numeric constraints makes prefix sums a powerful tool in algorithmic problem-solving.
