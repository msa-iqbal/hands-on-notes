# Longest Increasing Subsequence

The Longest Increasing Subsequence (LIS) problem finds the longest strictly increasing subsequence within a given sequence of numbers.

A subsequence preserves the original relative order of elements, but its elements do not need to be adjacent.

LIS is a fundamental Dynamic Programming problem with applications in sequence analysis, scheduling, data processing, computational biology, and optimization.

# 🗁 What Is an Increasing Subsequence?

An increasing subsequence is a sequence of elements in which every element is greater than the preceding element.

Consider:

```typescript
const numbers = [10, 9, 2, 5, 3, 7, 101, 18];
```

One longest increasing subsequence is:

```text
[2, 3, 7, 18]
```

Its length is:

\[
LIS = 4
\]

Another valid increasing subsequence is:

```text
[2, 5, 7, 18]
```

Both have the same maximum length.

A subsequence does not need to be contiguous.

For example:

```text
Original:     3  4  2  8  10
Subsequence:  3     8  10
```

# 🗁 Strictly Increasing vs Non-Decreasing

There are two common variants.

**Strictly increasing**

Every next element must be greater than the previous element.

\[
a_i < a_j
\]

For example:

```text
[1, 2, 3, 5]
```

**Non-decreasing**

Every next element must be greater than or equal to the previous element.

\[
a_i \leq a_j
\]

For example:

```text
[1, 2, 2, 3, 5]
```

The standard LIS problem uses strictly increasing order.

# 🗁 Problem Definition

Given an array:

\[
A = [a_0, a_1, \ldots, a_{n-1}]
\]

Find the maximum length of a subsequence:

\[
a_{i_1} < a_{i_2} < \cdots < a_{i_k}
\]

subject to:

\[
i_1 < i_2 < \cdots < i_k
\]

The objective is:

\[
\max k
\]

An empty array has an LIS length of zero.

# 🗁 Dynamic Programming State

Define:

\[
DP[i] =
\text{length of the longest strictly increasing subsequence
ending exactly at index } i
\]

Each state represents an increasing subsequence that must include `A[i]` as its final element.

This distinction is important: `dp[i]` is not necessarily the LIS length of the entire prefix ending at `i`.

# 🗁 Base Case

Every individual element forms an increasing subsequence of length one.

Therefore:

\[
DP[i] = 1
\]

for every valid index.

# 🗁 Recurrence Relation

For each index `i`, examine all earlier indices `j`:

\[
0 \leq j < i
\]

If:

\[
A[j] < A[i]
\]

then the subsequence ending at `j` can be extended by `A[i]`.

The transition is:

\[
DP[i] = \max(DP[i], DP[j] + 1)
\]

The complete recurrence is:

\[
DP[i] =
1 + \max_{\substack{0 \leq j < i\\A[j] < A[i]}} DP[j]
\]

If no previous element is smaller, the result remains one.

The final answer is:

\[
LIS = \max_{0 \leq i < n} DP[i]
\]

# 🗁 Dynamic Programming Visualization

```mermaid
flowchart TD
    A["Initialize every dp[i] = 1"] --> B["Select current index i"]
    B --> C["Examine previous indices j"]
    C --> D{"Is A[j] < A[i]?"}
    D -->|Yes| E["dp[i] = max(dp[i], dp[j] + 1)"]
    D -->|No| F["Keep current dp[i]"]
    E --> G{"More previous indices?"}
    F --> G
    G -->|Yes| C
    G -->|No| H{"More current indices?"}
    H -->|Yes| B
    H -->|No| I["Return maximum dp value"]
```

# 🗁 LIS Using Quadratic Dynamic Programming

The straightforward solution examines every earlier element for each current element.

Implementation:

```typescript
function longestIncreasingSubsequence(
  numbers: number[]
): number {
  const n = numbers.length;

  if (n === 0) {
    return 0;
  }

  const dp: number[] = new Array(n).fill(1);

  let best = 1;

  for (let i = 1; i < n; i++) {
    for (let j = 0; j < i; j++) {
      if (numbers[j] < numbers[i]) {
        dp[i] = Math.max(
          dp[i],
          dp[j] + 1
        );
      }
    }

    best = Math.max(best, dp[i]);
  }

  return best;
}

console.log(
  longestIncreasingSubsequence([10, 9, 2, 5, 3, 7, 101, 18])
); // 4

console.log(
  longestIncreasingSubsequence([7, 7, 7, 7])
); // 1

console.log(
  longestIncreasingSubsequence([])
); // 0
```

**Complexity analysis**

For an array of length `n`:

* Time complexity: \(O(n^2)\).
* Auxiliary space complexity: \(O(n)\).

The outer loop processes each element, while the inner loop examines all earlier elements.

# 🗁 Building the DP Array

Consider:

```typescript
const numbers = [10, 9, 2, 5, 3, 7, 101, 18];
```

The DP values are:

| Index | Value | LIS Ending at Index |
|---:|---:|---:|
| 0 | 10 | 1 |
| 1 | 9 | 1 |
| 2 | 2 | 1 |
| 3 | 5 | 2 |
| 4 | 3 | 2 |
| 5 | 7 | 3 |
| 6 | 101 | 4 |
| 7 | 18 | 4 |

Therefore:

```text
DP = [1, 1, 1, 2, 2, 3, 4, 4]
```

The maximum value is:

\[
\max(DP) = 4
\]

# 🗁 Reconstructing the Longest Increasing Subsequence

Sometimes the problem requires the actual subsequence rather than only its length.

To reconstruct it, maintain a predecessor array.

Define:

```typescript
const previousIndex: number[] = new Array(n).fill(-1);
```

Whenever a better subsequence is found for index `i`, record the index `j` from which it was extended.

```typescript
type LISResult = {
  length: number;
  sequence: number[];
  indices: number[];
};

function getLongestIncreasingSubsequence(
  numbers: number[]
): LISResult {
  const n = numbers.length;

  if (n === 0) {
    return {
      length: 0,
      sequence: [],
      indices: []
    };
  }

  const dp: number[] = new Array(n).fill(1);
  const previousIndex: number[] = new Array(n).fill(-1);

  let bestLength = 1;
  let bestEndIndex = 0;

  for (let i = 1; i < n; i++) {
    for (let j = 0; j < i; j++) {
      if (
        numbers[j] < numbers[i] &&
        dp[j] + 1 > dp[i]
      ) {
        dp[i] = dp[j] + 1;
        previousIndex[i] = j;
      }
    }

    if (dp[i] > bestLength) {
      bestLength = dp[i];
      bestEndIndex = i;
    }
  }

  const indices: number[] = [];

  let current = bestEndIndex;

  while (current !== -1) {
    indices.push(current);
    current = previousIndex[current];
  }

  indices.reverse();

  const sequence = indices.map(
    index => numbers[index]
  );

  return {
    length: bestLength,
    sequence,
    indices
  };
}

console.log(
  getLongestIncreasingSubsequence(
    [10, 9, 2, 5, 3, 7, 101, 18]
  )
);

// One valid result:
// {
//   length: 4,
//   sequence: [2, 5, 7, 101],
//   indices: [2, 3, 5, 6]
// }
```

Another valid answer may be returned depending on tie-breaking.

**Complexity analysis**

* Time complexity: \(O(n^2)\).
* Auxiliary space complexity: \(O(n)\).

The predecessor array makes it possible to reconstruct one optimal subsequence.

# 🗁 Optimized LIS Using Binary Search

The quadratic solution can be improved to:

\[
O(n \log n)
\]

using binary search.

Maintain an array called `tails`.

The meaning of `tails[length - 1]` is:

> The smallest possible ending value of an increasing subsequence of the specified length found among the elements processed so far.

For each element:

* Find the first position in `tails` whose value is greater than or equal to the current element.
* Replace that value with the current element.
* If no such position exists, append the current element.

The length of `tails` is the LIS length.

# 🗁 Understanding the Tails Array

Consider:

```text
Input: [10, 9, 2, 5, 3, 7, 101, 18]
```

The processing sequence is:

| Current Value | Tails After Processing |
|---:|---|
| 10 | [10] |
| 9 | [9] |
| 2 | [2] |
| 5 | [2, 5] |
| 3 | [2, 3] |
| 7 | [2, 3, 7] |
| 101 | [2, 3, 7, 101] |
| 18 | [2, 3, 7, 18] |

The final tails array is:

```text
[2, 3, 7, 18]
```

Its length is four.

Important: `tails` is not necessarily an actual subsequence of the input. It stores optimal ending values for different subsequence lengths.

# 🗁 Binary Search Implementation

For strictly increasing LIS, use lower-bound binary search.

Lower bound returns the first position where:

\[
tails[position] \geq currentValue
\]

Implementation:

```typescript
function lowerBound(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const middle = left + Math.floor((right - left) / 2);

    if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}

function longestIncreasingSubsequenceOptimized(
  numbers: number[]
): number {
  const tails: number[] = [];

  for (const value of numbers) {
    const position = lowerBound(tails, value);

    if (position === tails.length) {
      tails.push(value);
    } else {
      tails[position] = value;
    }
  }

  return tails.length;
}

console.log(
  longestIncreasingSubsequenceOptimized(
    [10, 9, 2, 5, 3, 7, 101, 18]
  )
); // 4

console.log(
  longestIncreasingSubsequenceOptimized([7, 7, 7, 7])
); // 1
```

**Complexity analysis**

For `n` elements:

* Each element requires one binary search: \(O(\log n)\).
* All elements require \(O(n \log n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Why Binary Search Works

The `tails` array is maintained in strictly increasing order.

For every subsequence length, a smaller ending value is at least as useful as a larger ending value because it provides more opportunities to extend the subsequence.

When a new value arrives, replacing the first ending value that is greater than or equal to it preserves the best possible ending value for that length.

Appending is possible only when the new value extends every existing length.

This maintains the invariant:

\[
tails[0] < tails[1] < \cdots < tails[k-1]
\]

Therefore, binary search can locate the correct replacement position.

# 🗁 Reconstructing LIS in O(n log n)

The optimized length algorithm can also reconstruct one actual LIS.

Maintain:

* `tails`: minimum ending values for each subsequence length.
* `tailIndices`: original indices corresponding to those ending values.
* `previousIndex`: predecessor index for each input element.

When an element is placed at a position in `tails`, its predecessor is the index stored at the previous position.

Implementation:

```typescript
type OptimizedLISResult = {
  length: number;
  sequence: number[];
  indices: number[];
};

function getLongestIncreasingSubsequenceOptimized(
  numbers: number[]
): OptimizedLISResult {
  const n = numbers.length;

  if (n === 0) {
    return {
      length: 0,
      sequence: [],
      indices: []
    };
  }

  const tails: number[] = [];
  const tailIndices: number[] = [];
  const previousIndex: number[] = new Array(n).fill(-1);

  for (let i = 0; i < n; i++) {
    const value = numbers[i];

    const position = lowerBound(tails, value);

    if (position > 0) {
      previousIndex[i] = tailIndices[position - 1];
    }

    tails[position] = value;
    tailIndices[position] = i;
  }

  const indices: number[] = [];

  let current = tailIndices[tails.length - 1];

  while (current !== undefined && current !== -1) {
    indices.push(current);
    current = previousIndex[current];
  }

  indices.reverse();

  return {
    length: indices.length,
    sequence: indices.map(index => numbers[index]),
    indices
  };
}

console.log(
  getLongestIncreasingSubsequenceOptimized(
    [10, 9, 2, 5, 3, 7, 101, 18]
  )
);

// One valid result:
// {
//   length: 4,
//   sequence: [2, 3, 7, 18],
//   indices: [2, 4, 5, 7]
// }
```

**Complexity analysis**

* Time complexity: \(O(n \log n)\).
* Auxiliary space complexity: \(O(n)\).

The returned indices are strictly increasing, and the corresponding values form a strictly increasing subsequence.

# 🗁 Longest Non-Decreasing Subsequence

The non-decreasing variant permits equal adjacent values.

The condition changes from:

\[
A[j] < A[i]
\]

to:

\[
A[j] \leq A[i]
\]

In the binary-search approach, use upper bound instead of lower bound.

Upper bound finds the first position where:

\[
tails[position] > currentValue
\]

Implementation:

```typescript
function upperBound(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length;

  while (left < right) {
    const middle = left + Math.floor((right - left) / 2);

    if (numbers[middle] <= target) {
      left = middle + 1;
    } else {
      right = middle;
    }
  }

  return left;
}

function longestNonDecreasingSubsequence(
  numbers: number[]
): number {
  const tails: number[] = [];

  for (const value of numbers) {
    const position = upperBound(tails, value);

    if (position === tails.length) {
      tails.push(value);
    } else {
      tails[position] = value;
    }
  }

  return tails.length;
}

console.log(
  longestNonDecreasingSubsequence([2, 2, 2, 2])
); // 4

console.log(
  longestNonDecreasingSubsequence([1, 3, 2, 4, 4])
); // 5
```

**Complexity analysis**

* Time complexity: \(O(n \log n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 LIS Using Coordinate Compression and Fenwick Tree

Another approach uses coordinate compression and a Fenwick Tree (Binary Indexed Tree).

This is useful when the problem requires additional operations, such as finding the number of increasing subsequences or processing values in a structured range.

The idea is:

* Sort and deduplicate the values.
* Convert each value into a compressed rank.
* Query the maximum LIS length among all smaller ranks.
* Update the current rank with the new best length.

For strictly increasing LIS:

\[
DP[i] = 1 + \max_{value < A[i]} DP[value]
\]

A Fenwick Tree supports prefix maximum queries and updates in \(O(\log n)\).

Implementation:

```typescript
class FenwickMax {
  private readonly tree: number[];

  constructor(size: number) {
    this.tree = new Array(size + 1).fill(0);
  }

  update(index: number, value: number): void {
    while (index < this.tree.length) {
      this.tree[index] = Math.max(
        this.tree[index],
        value
      );

      index += index & -index;
    }
  }

  query(index: number): number {
    let result = 0;

    while (index > 0) {
      result = Math.max(result, this.tree[index]);
      index -= index & -index;
    }

    return result;
  }
}

function longestIncreasingSubsequenceFenwick(
  numbers: number[]
): number {
  if (numbers.length === 0) {
    return 0;
  }

  const sorted = [...new Set(numbers)].sort(
    (a, b) => a - b
  );

  const ranks = new Map<number, number>();

  sorted.forEach((value, index) => {
    ranks.set(value, index + 1);
  });

  const fenwick = new FenwickMax(sorted.length);

  let best = 0;

  for (const value of numbers) {
    const rank = ranks.get(value)!;

    const current = fenwick.query(rank - 1) + 1;

    fenwick.update(rank, current);

    best = Math.max(best, current);
  }

  return best;
}

console.log(
  longestIncreasingSubsequenceFenwick(
    [10, 9, 2, 5, 3, 7, 101, 18]
  )
); // 4
```

**Complexity analysis**

Let `n` be the number of elements and `k` the number of distinct values.

* Coordinate compression: \(O(n \log n)\).
* Fenwick Tree processing: \(O(n \log k)\).
* Overall time complexity: \(O(n \log n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Comparison of LIS Approaches

| Approach | Time Complexity | Auxiliary Space | Reconstructs LIS |
|---|---|---|---|
| Quadratic DP | \(O(n^2)\) | \(O(n)\) | Yes, with predecessor tracking |
| Binary Search | \(O(n \log n)\) | \(O(n)\) | Not with the basic length-only version |
| Binary Search with Tracking | \(O(n \log n)\) | \(O(n)\) | Yes |
| Fenwick Tree | \(O(n \log n)\) | \(O(n)\) | Possible with additional tracking |

# 🗁 Applications of LIS

**Sequence analysis**

Finding the longest ordered pattern in numerical or symbolic data.

**Version control**

Identifying ordered elements that remain consistent between versions.

**Scheduling**

Finding the largest compatible sequence under ordering constraints.

**Data processing**

Detecting monotonic patterns in time series and event sequences.

**Computational biology**

Comparing ordered biological sequences.

**Permutation analysis**

Measuring how close a permutation is to being sorted.

# 🗁 Common Mistakes

**Using the wrong comparison operator**

Strictly increasing LIS requires `<`, not `<=`.

**Confusing subsequence with subarray**

A subsequence can skip elements. A subarray must be contiguous.

**Incorrect DP state**

`dp[i]` represents the longest increasing subsequence ending exactly at index `i`.

**Assuming the tails array is the actual answer**

The final `tails` array gives the correct LIS length but may not represent a valid subsequence of the original input.

**Using upper bound for strict LIS**

Strict LIS requires lower bound. Non-decreasing LIS requires upper bound.

**Incorrect predecessor tracking**

The predecessor must refer to an earlier input index representing a valid shorter subsequence.

**Forgetting empty input**

An empty sequence has an LIS length of zero.

**Assuming there is only one optimal subsequence**

Different valid subsequences may share the same maximum length.

# 🗁 Key Takeaways

* LIS finds the longest strictly increasing subsequence.
* The standard DP state represents the LIS ending exactly at each index.
* Quadratic DP uses the recurrence based on all earlier smaller elements.
* The quadratic solution takes \(O(n^2)\) time.
* Binary search improves the solution to \(O(n \log n)\).
* The `tails` array stores minimum ending values for each subsequence length.
* Lower bound is used for strictly increasing subsequences.
* Upper bound is used for non-decreasing subsequences.
* Predecessor tracking allows reconstruction of an actual LIS.
* Coordinate compression and Fenwick Trees provide another \(O(n \log n)\) approach.

# 🗁 Practice Exercises

1. Implement LIS using quadratic Dynamic Programming.
2. Reconstruct an actual LIS using predecessor indices.
3. Implement LIS using binary search and lower bound.
4. Reconstruct an LIS in \(O(n \log n)\).
5. Implement the longest non-decreasing subsequence.
6. Compare lower bound and upper bound using duplicate values.
7. Solve LIS using coordinate compression and a Fenwick Tree.
8. Find the number of elements that can be removed to make an array strictly increasing.
9. Find the minimum number of deletions required to make a sequence non-decreasing.
10. Analyze LIS for sorted, reverse-sorted, and duplicate-heavy arrays.
11. Explain why the `tails` array does not always represent a valid input subsequence.
12. Compare the time and space complexity of all LIS approaches.

For each exercise, define the state or invariant, derive the transition, explain how reconstruction works where applicable, and analyze time and auxiliary space complexity.
