# Prefix Sum

**Prefix sum** is a technique used to calculate cumulative sums of elements in an array. It allows range-sum queries to be answered efficiently after an initial preprocessing step.

Instead of repeatedly adding every element inside a requested range, prefix sum stores cumulative information that can be reused.

For an array, this technique can reduce the time complexity of a range-sum query from `O(n)` to `O(1)` after `O(n)` preprocessing.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand prefix sums and cumulative calculations.
* Build prefix sum arrays in TypeScript.
* Calculate sums of arbitrary ranges efficiently.
* Use prefix sums for subarray problems.
* Understand prefix sums with hash maps.
* Apply prefix sums to two-dimensional arrays.
* Analyze the time and space complexity of prefix sum algorithms.

# 🗁 Prefix Sum Fundamentals

A prefix sum represents the cumulative sum of elements from the beginning of an array up to a particular position.

Consider this array:

```typescript
const numbers = [2, 4, 1, 5, 3];
```

Its prefix sums are:

```text
Original:     [2, 4, 1, 5, 3]
Prefix Sum:   [2, 6, 7, 12, 15]
```

Each prefix sum contains the sum of all preceding elements, including the current element.

Mathematically:

\[
P[i] = \sum_{j=0}^{i} A[j]
\]

Where:

* \(A\) is the original array.
* \(P\) is the prefix sum array.
* \(i\) is the current index.

### 🖆 Why Prefix Sum Is Useful

Suppose you need to calculate the sum between indexes `1` and `3`.

Without prefix sums:

```typescript
const numbers = [2, 4, 1, 5, 3];

const rangeSum =
  numbers[1] +
  numbers[2] +
  numbers[3];

console.log(rangeSum); // 10
```

With prefix sums:

```text
Prefix: [2, 6, 7, 12, 15]

Sum from index 1 to 3:
12 - 2 = 10
```

The range sum can be calculated using two prefix values rather than iterating through the entire range.

# 🗁 Building a Prefix Sum Array

There are two common prefix sum representations:

* Inclusive prefix sum.
* Prefix sum with a leading zero.

The leading-zero representation is particularly convenient for range queries.

### 🖆 Inclusive Prefix Sum

An inclusive prefix sum stores cumulative sums at the same indexes as the original array.

Example:

```typescript
function buildPrefixSum(
  numbers: number[]
): number[] {
  const prefix: number[] = [];

  let sum = 0;

  for (const number of numbers) {
    sum += number;
    prefix.push(sum);
  }

  return prefix;
}

const numbers = [2, 4, 1, 5, 3];

console.log(buildPrefixSum(numbers));
// [2, 6, 7, 12, 15]
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the returned prefix array.

### 🖆 Prefix Sum With a Leading Zero

A leading-zero prefix array has one additional element.

For an array of length `n`, the prefix array has length `n + 1`.

Example:

```text
Original: [2, 4, 1, 5, 3]

Prefix:   [0, 2, 6, 7, 12, 15]
```

The definition is:

\[
P[0] = 0
\]

\[
P[i+1] = P[i] + A[i]
\]

Implementation:

```typescript
function buildPrefixSum(
  numbers: number[]
): number[] {
  const prefix = new Array<number>(
    numbers.length + 1
  ).fill(0);

  for (let i = 0; i < numbers.length; i++) {
    prefix[i + 1] = prefix[i] + numbers[i];
  }

  return prefix;
}

const numbers = [2, 4, 1, 5, 3];

console.log(buildPrefixSum(numbers));
// [0, 2, 6, 7, 12, 15]
```

The leading zero represents the sum of an empty prefix.

It also makes range calculations easier because every range uses the same formula.

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)`.

# 🗁 Range Sum Queries

A range sum query calculates the sum of elements between two indexes.

With a leading-zero prefix array, the sum from index `left` through index `right`, inclusive, is:

\[
\text{RangeSum}(left,right) = P[right+1] - P[left]
\]

The formula subtracts the sum before the requested range from the cumulative sum through its ending position.

### 🖆 Example

Original array:

```text
Index:       0  1  2  3  4
Array:      [2, 4, 1, 5, 3]

Prefix:     [0, 2, 6, 7, 12, 15]
Prefix index: 0  1  2  3  4  5
```

Calculate the sum from index `1` to index `3`.

\[
P[4] - P[1] = 12 - 2 = 10
\]

The requested range is:

```text
[4, 1, 5] = 10
```

### 🖆 Implementing Range Sum Queries

```typescript
class RangeSumQuery {
  private readonly prefix: number[];

  constructor(numbers: number[]) {
    this.prefix = new Array<number>(
      numbers.length + 1
    ).fill(0);

    for (let i = 0; i < numbers.length; i++) {
      this.prefix[i + 1] =
        this.prefix[i] + numbers[i];
    }
  }

  sumRange(left: number, right: number): number {
    if (
      !Number.isInteger(left) ||
      !Number.isInteger(right) ||
      left < 0 ||
      right < left ||
      right >= this.prefix.length - 1
    ) {
      throw new Error("Invalid range");
    }

    return (
      this.prefix[right + 1] -
      this.prefix[left]
    );
  }
}

const query = new RangeSumQuery([
  2, 4, 1, 5, 3
]);

console.log(query.sumRange(1, 3)); // 10
console.log(query.sumRange(0, 4)); // 15
console.log(query.sumRange(2, 4)); // 9
```

Complexity:

| Operation | Complexity |
|---|---:|
| Construction | `O(n)` |
| Range sum query | `O(1)` |
| Prefix storage | `O(n)` |

This approach is useful when an array is static and many range-sum queries must be answered.

### 🖆 Range Query Visualization

```mermaid
flowchart TD
    A["Original Array"] --> B["Build Prefix Sum"]
    B --> C["Receive left and right indexes"]
    C --> D["Read prefix[right + 1]"]
    C --> E["Read prefix[left]"]
    D --> F["Subtract prefix values"]
    E --> F
    F --> G["Return Range Sum"]
```

# 🗁 Prefix Sum for Subarray Problems

Prefix sums are useful beyond ordinary range queries.

They can transform certain subarray problems into mathematical relationships between cumulative values.

### 🖆 Subarray Sum Equals K

**Problem:** Given an integer array and a target `k`, count the number of contiguous subarrays whose sum equals `k`.

Example:

```typescript
const numbers = [1, 1, 1];
const k = 2;

// Output: 2
// Matching subarrays:
// [1, 1] at indexes 0-1
// [1, 1] at indexes 1-2
```

The mathematical relationship is:

\[
P[j] - P[i] = k
\]

Rearranging:

\[
P[i] = P[j] - k
\]

Therefore, for every current prefix sum, count how many earlier prefix sums equal `currentSum - k`.

A hash map stores the frequencies of previously encountered prefix sums.

Implementation:

```typescript
function subarraySum(
  numbers: number[],
  k: number
): number {
  const frequency = new Map<number, number>();

  frequency.set(0, 1);

  let prefixSum = 0;
  let count = 0;

  for (const number of numbers) {
    prefixSum += number;

    const requiredPrefix = prefixSum - k;

    count += frequency.get(requiredPrefix) ?? 0;

    frequency.set(
      prefixSum,
      (frequency.get(prefixSum) ?? 0) + 1
    );
  }

  return count;
}

console.log(subarraySum([1, 1, 1], 2));
// 2

console.log(subarraySum([1, 2, 3], 3));
// 2

console.log(subarraySum([1, -1, 0], 0));
// 3
```

**Why initialize the map with `0 → 1`?**

It represents the empty prefix before the first element.

Without it, subarrays beginning at index `0` would not be counted correctly.

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(n)`.

This technique supports negative, zero, and positive values because it does not depend on a monotonic sum condition.

### 🖆 Longest Subarray With Sum K

**Problem:** Find the maximum length of a contiguous subarray whose sum equals `k`.

Example:

```typescript
const numbers = [10, 5, 2, 7, 1, 9];
const k = 15;

// Output: 4
// Subarray: [5, 2, 7, 1]
```

For every prefix sum, we need the earliest index where:

\[
P[i] = currentSum - k
\]

Using the earliest occurrence produces the longest possible range ending at the current index.

Implementation:

```typescript
function longestSubarraySumK(
  numbers: number[],
  k: number
): number {
  const firstIndex = new Map<number, number>();

  firstIndex.set(0, -1);

  let prefixSum = 0;
  let maximumLength = 0;

  for (let i = 0; i < numbers.length; i++) {
    prefixSum += numbers[i];

    const requiredPrefix = prefixSum - k;

    const previousIndex = firstIndex.get(
      requiredPrefix
    );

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
  longestSubarraySumK(
    [10, 5, 2, 7, 1, 9],
    15
  )
); // 4
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(n)`.

This implementation works with negative numbers because it uses prefix-sum relationships rather than sliding-window shrinking.

### 🖆 Count Subarrays With Sum Divisible by K

**Problem:** Count the number of contiguous subarrays whose sum is divisible by `k`.

A sum is divisible by `k` when its remainder is zero.

For two prefix sums:

\[
(P[j] - P[i]) \bmod k = 0
\]

This means both prefix sums have the same remainder modulo `k`.

Implementation:

```typescript
function subarraysDivByK(
  numbers: number[],
  k: number
): number {
  if (!Number.isInteger(k) || k <= 0) {
    throw new Error("k must be a positive integer");
  }

  const frequency = new Map<number, number>();

  frequency.set(0, 1);

  let prefixSum = 0;
  let count = 0;

  for (const number of numbers) {
    prefixSum += number;

    const remainder =
      ((prefixSum % k) + k) % k;

    count += frequency.get(remainder) ?? 0;

    frequency.set(
      remainder,
      (frequency.get(remainder) ?? 0) + 1
    );
  }

  return count;
}

console.log(
  subarraysDivByK([4, 5, 0, -2, -3, 1], 5)
); // 7
```

The double modulo normalization ensures that negative prefix sums produce a nonnegative remainder.

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(min(n, k))`.

# 🗁 Two-Dimensional Prefix Sum

Prefix sums can also be applied to matrices.

A two-dimensional prefix sum allows the sum of any rectangular region to be calculated in constant time after preprocessing.

Consider this matrix:

```text
1  2  3
4  5  6
7  8  9
```

The two-dimensional prefix sum at position `(r, c)` represents the sum of all elements inside the rectangle from the top-left corner `(0, 0)` to `(r, c)`.

### 🖆 Building a Two-Dimensional Prefix Sum

The recurrence is:

\[
P[r+1][c+1] =
A[r][c] +
P[r][c+1] +
P[r+1][c] -
P[r][c]
\]

The subtraction removes the overlapping region counted twice.

Implementation:

```typescript
function build2DPrefixSum(
  matrix: number[][]
): number[][] {
  const rows = matrix.length;
  const columns = matrix[0]?.length ?? 0;

  if (
    matrix.some(row => row.length !== columns)
  ) {
    throw new Error("Matrix must be rectangular");
  }

  const prefix = Array.from(
    { length: rows + 1 },
    () => new Array<number>(columns + 1).fill(0)
  );

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < columns; c++) {
      prefix[r + 1][c + 1] =
        matrix[r][c] +
        prefix[r][c + 1] +
        prefix[r + 1][c] -
        prefix[r][c];
    }
  }

  return prefix;
}
```

Complexity:

* Time: `O(rows × columns)`.
* Auxiliary space: `O(rows × columns)`.

### 🖆 Querying a Rectangular Region

To calculate the sum of a rectangle with inclusive boundaries `(r1, c1)` and `(r2, c2)`:

\[
\begin{aligned}
\text{Sum} ={}&
P[r2+1][c2+1] \\
&- P[r1][c2+1] \\
&- P[r2+1][c1] \\
&+ P[r1][c1]
\end{aligned}
\]

The final addition restores the top-left overlapping region that was subtracted twice.

Implementation:

```typescript
class MatrixRangeSum {
  private readonly prefix: number[][];
  private readonly rows: number;
  private readonly columns: number;

  constructor(matrix: number[][]) {
    this.rows = matrix.length;
    this.columns = matrix[0]?.length ?? 0;

    this.prefix = build2DPrefixSum(matrix);
  }

  sumRegion(
    r1: number,
    c1: number,
    r2: number,
    c2: number
  ): number {
    if (
      ![r1, c1, r2, c2].every(Number.isInteger) ||
      r1 < 0 ||
      c1 < 0 ||
      r2 < r1 ||
      c2 < c1 ||
      r2 >= this.rows ||
      c2 >= this.columns
    ) {
      throw new Error("Invalid matrix range");
    }

    return (
      this.prefix[r2 + 1][c2 + 1] -
      this.prefix[r1][c2 + 1] -
      this.prefix[r2 + 1][c1] +
      this.prefix[r1][c1]
    );
  }
}

const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

const matrixQuery = new MatrixRangeSum(matrix);

console.log(
  matrixQuery.sumRegion(0, 0, 1, 1)
); // 12

console.log(
  matrixQuery.sumRegion(1, 1, 2, 2)
); // 28

console.log(
  matrixQuery.sumRegion(0, 0, 2, 2)
); // 45
```

Complexity:

| Operation | Complexity |
|---|---:|
| Construction | `O(rows × columns)` |
| Rectangle query | `O(1)` |
| Prefix storage | `O(rows × columns)` |

# 🗁 Prefix Sum Variations

Prefix sums can be adapted to different kinds of cumulative information.

### 🖆 Prefix Product

A prefix product stores cumulative multiplication rather than addition.

For an array:

```text
Original: [2, 3, 4]
Product:  [2, 6, 24]
```

The same idea can be used for range products when division is valid and zero values are handled separately.

### 🖆 Prefix XOR

Prefix XOR stores cumulative bitwise XOR values.

The XOR of a range can be calculated using:

\[
XOR(left,right) = P[right+1] \oplus P[left]
\]

This works because:

\[
x \oplus x = 0
\]

Example:

```typescript
function buildPrefixXor(
  numbers: number[]
): number[] {
  const prefix = new Array<number>(
    numbers.length + 1
  ).fill(0);

  for (let i = 0; i < numbers.length; i++) {
    prefix[i + 1] =
      prefix[i] ^ numbers[i];
  }

  return prefix;
}

function rangeXor(
  prefix: number[],
  left: number,
  right: number
): number {
  return prefix[right + 1] ^ prefix[left];
}

const numbers = [1, 2, 3, 4];
const prefix = buildPrefixXor(numbers);

console.log(rangeXor(prefix, 1, 3));
// 2 ^ 3 ^ 4 = 5
```

### 🖆 Difference Array

A difference array is closely related to prefix sums.

It supports efficient range updates.

Instead of modifying every element in a range, record changes at the range boundaries and reconstruct the final array using cumulative sums.

For an inclusive range update `[left, right]` by `value`:

```typescript
difference[left] += value;
difference[right + 1] -= value;
```

The final values are reconstructed by taking the prefix sum of the difference array.

Example:

```typescript
function applyRangeUpdates(
  length: number,
  updates: Array<{
    left: number;
    right: number;
    value: number;
  }>
): number[] {
  const difference = new Array<number>(
    length + 1
  ).fill(0);

  for (const update of updates) {
    const { left, right, value } = update;

    if (
      !Number.isInteger(left) ||
      !Number.isInteger(right) ||
      left < 0 ||
      right < left ||
      right >= length
    ) {
      throw new Error("Invalid update range");
    }

    difference[left] += value;
    difference[right + 1] -= value;
  }

  const result: number[] = [];
  let current = 0;

  for (let i = 0; i < length; i++) {
    current += difference[i];
    result.push(current);
  }

  return result;
}

console.log(
  applyRangeUpdates(5, [
    { left: 1, right: 3, value: 2 },
    { left: 2, right: 4, value: 3 }
  ])
);

// [0, 2, 5, 5, 3]
```

Complexity:

* Processing `q` updates: `O(q)`.
* Reconstructing the array: `O(n)`.
* Total time: `O(n + q)`.
* Auxiliary space: `O(n)`.

# 🗁 Prefix Sum vs Sliding Window

Both techniques are commonly used for contiguous subarray problems, but their strengths differ.

| Characteristic | Prefix Sum | Sliding Window |
|---|---|---|
| Main idea | Store cumulative values | Maintain a moving range |
| Range sum query | `O(1)` after preprocessing | Depends on maintained state |
| Static range queries | Excellent | Usually less suitable |
| Negative numbers | Supported by sum-based prefix methods | Depends on the window condition |
| Multiple arbitrary range queries | Excellent | Usually unsuitable |
| Typical auxiliary space | `O(n)` | Often `O(1)` |
| Hash map combinations | Common | Common for frequency constraints |

Use prefix sums when cumulative relationships or repeated range queries are important.

Use sliding windows when a contiguous range can be maintained efficiently by adding and removing elements.

Some problems benefit from combining both techniques.

# 🗁 Common Prefix Sum Mistakes

### 🖆 Incorrect Index Calculation

For a leading-zero prefix array, the range formula is:

```typescript
prefix[right + 1] - prefix[left]
```

Using `prefix[right]` excludes the final element.

### 🖆 Forgetting the Initial Zero Prefix

For subarray-sum counting, initialize:

```typescript
frequency.set(0, 1);
```

This accounts for subarrays that start at index `0`.

### 🖆 Overwriting Earlier Prefix Positions

For longest-subarray problems, retain the first occurrence of each prefix sum.

A later occurrence would produce a shorter candidate range.

### 🖆 Incorrect Negative Modulo Handling

JavaScript's remainder operator can return negative values.

Normalize the result when working with negative prefix sums:

```typescript
const remainder =
  ((prefixSum % k) + k) % k;
```

### 🖆 Using Prefix Sums With Frequently Changing Arrays

A standard prefix sum array assumes the original array does not change after preprocessing.

If individual values are frequently updated, the prefix array becomes stale.

For dynamic updates and range queries, consider:

* Fenwick trees.
* Segment trees.

# 🗁 Practice Problems

Solve these problems using TypeScript. For each problem, identify the prefix representation, mathematical relationship, and complexity.

### 🖆 Beginner

* Build an inclusive prefix sum array.
* Build a prefix sum array with a leading zero.
* Calculate the sum of an arbitrary range.
* Answer multiple range-sum queries.
* Build a prefix XOR array.
* Implement a two-dimensional prefix sum.

### 🖆 Intermediate

* Count subarrays whose sum equals `k`.
* Find the longest subarray whose sum equals `k`.
* Count subarrays whose sum is divisible by `k`.
* Find the pivot index of an array.
* Find the equilibrium index of an array.
* Apply multiple range updates using a difference array.

### 🖆 Advanced

* Find the number of subarrays with equal numbers of zeroes and ones.
* Find the number of subarrays with a given XOR.
* Find the number of submatrices whose sum equals `k`.
* Find the maximum-size subarray with equal counts of two values.
* Solve range-sum queries with frequent updates using a Fenwick tree.

# 🗁 Key Takeaways

* Prefix sum stores cumulative information about an array.
* A leading-zero prefix array simplifies range calculations.
* Inclusive range sums can be calculated using `prefix[right + 1] - prefix[left]`.
* Prefix sums combined with hash maps solve many subarray counting problems in expected `O(n)` time.
* Two-dimensional prefix sums support constant-time rectangular sum queries after preprocessing.
* Prefix XOR and difference arrays extend the same cumulative technique to other operations.
* Standard prefix sums are best suited to static data; dynamic updates may require Fenwick or segment trees.
