# Dynamic Programming Problems

Dynamic Programming (DP) is an algorithmic technique for solving problems by dividing them into overlapping subproblems and storing their results to avoid repeated computation.

It is especially useful for optimization, counting, and decision problems where smaller subproblems contribute to larger solutions.

This document consolidates important Dynamic Programming problem patterns, explains how to recognize them, and demonstrates practical TypeScript implementations.

# 🗁 Dynamic Programming Problem-Solving Workflow

A reliable approach to solving DP problems consists of several steps:

1. Identify the problem's objective.
2. Determine whether subproblems overlap.
3. Identify the state variables.
4. Define what each DP state represents.
5. Establish base cases.
6. Derive the transition or recurrence.
7. Choose memoization or tabulation.
8. Determine the correct evaluation order.
9. Optimize memory when possible.
10. Reconstruct the solution if required.

```mermaid
flowchart TD
    A["Read the problem"] --> B["Identify states and subproblems"]
    B --> C{"Do subproblems overlap?"}
    C -->|No| D["Consider another algorithmic approach"]
    C -->|Yes| E{"Is there optimal substructure?"}
    E -->|No| D
    E -->|Yes| F["Define DP state"]
    F --> G["Define base cases"]
    G --> H["Derive recurrence"]
    H --> I{"Choose implementation"}
    I -->|Top-down| J["Memoization"]
    I -->|Bottom-up| K["Tabulation"]
    J --> L["Analyze complexity"]
    K --> L
    L --> M["Optimize and reconstruct"]
```

# 🗁 Recognizing DP Problems

Certain problem statements frequently indicate a Dynamic Programming solution.

| Problem Statement | Potential DP Objective |
|---|---|
| Find the minimum cost | Optimization |
| Find the maximum profit | Optimization |
| Count the number of ways | Counting |
| Determine whether a target is possible | Decision |
| Find the longest subsequence | Optimization |
| Find the shortest sequence of operations | Optimization |
| Partition an array into valid groups | Optimization or decision |
| Select items under a capacity constraint | Optimization |
| Compare two sequences | Sequence DP |

These patterns are clues, not proof that DP is the correct approach.

Always examine the problem's constraints, recurrence structure, and possible alternatives.

# 🗁 State Design

State design is one of the most important parts of Dynamic Programming.

A state should contain enough information to describe a subproblem independently of the decisions that produced it.

For example, in the Fibonacci sequence:

\[
DP[i] = F(i)
\]

Only the index is needed because the answer depends entirely on the requested position.

In 0/1 Knapsack:

\[
DP[i][w]
\]

The state needs two dimensions:

* `i`: number of items considered.
* `w`: available capacity.

In Longest Common Subsequence:

\[
DP[i][j]
\]

The state needs the prefix lengths of two sequences.

A useful rule is:

> Define the state in a sentence before writing its recurrence.

If the sentence is unclear, the state probably needs refinement.

# 🗁 One-Dimensional DP

One-dimensional DP uses a single index or parameter to represent a subproblem.

Common examples include:

* Fibonacci numbers.
* Climbing stairs.
* Minimum cost climbing stairs.
* House Robber.
* Maximum subarray sum.
* Minimum coin change.
* Longest Increasing Subsequence.

# 🗁 Fibonacci Sequence

The Fibonacci sequence is defined as:

\[
F(0)=0
\]

\[
F(1)=1
\]

\[
F(n)=F(n-1)+F(n-2)
\]

A naive recursive implementation repeatedly solves the same subproblems.

Memoization avoids this repetition.

```typescript
function fibonacciMemoized(n: number): number {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer.");
  }

  const memo = new Map<number, number>();

  function solve(index: number): number {
    if (index <= 1) {
      return index;
    }

    const cached = memo.get(index);

    if (cached !== undefined) {
      return cached;
    }

    const result =
      solve(index - 1) + solve(index - 2);

    memo.set(index, result);

    return result;
  }

  return solve(n);
}

console.log(fibonacciMemoized(10)); // 55
```

**Complexity analysis**

* Time complexity: \(O(n)\) state evaluations.
* Auxiliary space complexity: \(O(n)\) for the memoization map and recursion stack.

For exact large Fibonacci values, use `bigint` because JavaScript `number` cannot represent every integer exactly beyond `Number.MAX_SAFE_INTEGER`.

# 🗁 Climbing Stairs

Suppose a person can climb either one or two steps at a time.

Find the number of distinct ways to reach step `n`.

The state is:

\[
DP[i] = \text{number of ways to reach step } i
\]

The recurrence is:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

Base cases:

\[
DP[0]=1,\quad DP[1]=1
\]

```typescript
function climbStairs(n: number): number {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer.");
  }

  let previousTwo = 1;
  let previousOne = 1;

  for (let step = 2; step <= n; step++) {
    const current = previousOne + previousTwo;

    previousTwo = previousOne;
    previousOne = current;
  }

  return previousOne;
}

console.log(climbStairs(5)); // 8
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

# 🗁 House Robber

A thief wants to maximize the amount of money collected from houses arranged in a line.

Adjacent houses cannot both be robbed.

Define:

\[
DP[i] = \text{maximum amount obtainable from the first } i \text{ houses}
\]

For each house, there are two choices:

* Skip it and retain the previous maximum.
* Rob it and add its value to the maximum from two positions earlier.

The recurrence is:

\[
DP[i] =
\max(DP[i-1], DP[i-2]+A[i-1])
\]

```typescript
function robHouses(values: number[]): number {
  let previousTwo = 0;
  let previousOne = 0;

  for (const value of values) {
    const current = Math.max(
      previousOne,
      previousTwo + value
    );

    previousTwo = previousOne;
    previousOne = current;
  }

  return previousOne;
}

console.log(robHouses([2, 7, 9, 3, 1])); // 12
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

This implementation assumes non-negative house values and permits robbing no houses.

# 🗁 Maximum Subarray Sum

The Maximum Subarray problem finds the largest sum among all non-empty contiguous subarrays.

Kadane's algorithm uses a DP-style recurrence:

\[
DP[i] = \max(A[i], DP[i-1]+A[i])
\]

The decision is whether to extend the previous subarray or start a new one.

```typescript
function maximumSubarraySum(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("The input array must not be empty.");
  }

  let currentSum = numbers[0];
  let bestSum = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    currentSum = Math.max(
      numbers[i],
      currentSum + numbers[i]
    );

    bestSum = Math.max(bestSum, currentSum);
  }

  return bestSum;
}

console.log(
  maximumSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])
); // 6
```

The maximum subarray is:

```text
[4, -1, 2, 1]
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

# 🗁 Two-Dimensional DP

Two-dimensional DP uses two state variables, often representing positions in two sequences, rows and columns in a grid, or item count and capacity.

Common examples include:

* Grid path counting.
* Minimum path sum.
* Longest Common Subsequence.
* Edit Distance.
* 0/1 Knapsack.

# 🗁 Unique Paths in a Grid

A robot starts at the top-left cell of an `m × n` grid and can move only right or down.

Find the number of paths to the bottom-right cell.

Define:

\[
DP[i][j] =
\text{number of paths reaching cell } (i,j)
\]

The recurrence is:

\[
DP[i][j] = DP[i-1][j] + DP[i][j-1]
\]

The first row and first column contain only one possible path.

```typescript
function uniquePaths(m: number, n: number): number {
  if (
    !Number.isSafeInteger(m) ||
    !Number.isSafeInteger(n) ||
    m <= 0 ||
    n <= 0
  ) {
    throw new Error("Grid dimensions must be positive safe integers.");
  }

  const dp: number[][] = Array.from(
    { length: m },
    () => new Array<number>(n).fill(1)
  );

  for (let row = 1; row < m; row++) {
    for (let column = 1; column < n; column++) {
      dp[row][column] =
        dp[row - 1][column] +
        dp[row][column - 1];
    }
  }

  return dp[m - 1][n - 1];
}

console.log(uniquePaths(3, 7)); // 28
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

The table can be reduced to one row, giving \(O(n)\) auxiliary space.

# 🗁 Longest Common Subsequence

Given two sequences, find the longest subsequence that appears in both while preserving relative order.

Define:

\[
DP[i][j] =
\text{LCS length of the first } i
\text{ and first } j \text{ elements}
\]

The recurrence is:

\[
DP[i][j] =
\begin{cases}
DP[i-1][j-1]+1 & \text{if } A[i-1]=B[j-1] \\
\max(DP[i-1][j],DP[i][j-1]) & \text{otherwise}
\end{cases}
\]

```typescript
function longestCommonSubsequence(
  first: string,
  second: string
): number {
  const rows = first.length + 1;
  const columns = second.length + 1;

  const dp: number[][] = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  for (let i = 1; i < rows; i++) {
    for (let j = 1; j < columns; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(
          dp[i - 1][j],
          dp[i][j - 1]
        );
      }
    }
  }

  return dp[rows - 1][columns - 1];
}

console.log(
  longestCommonSubsequence("abcde", "ace")
); // 3
```

**Complexity analysis**

For sequence lengths `m` and `n`:

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

This implementation uses JavaScript UTF-16 code-unit indexing. For Unicode code-point or grapheme-aware comparisons, convert the inputs into the appropriate sequence representation first.

# 🗁 Edit Distance

Edit Distance measures the minimum number of operations required to transform one string into another.

The standard Levenshtein distance allows:

* Insertion.
* Deletion.
* Substitution.

Define:

\[
DP[i][j] =
\text{minimum operations to transform the first } i
\text{ characters into the first } j \text{ characters}
\]

The recurrence is:

\[
DP[i][j] =
\begin{cases}
DP[i-1][j-1] & \text{if characters match} \\
1+\min(DP[i-1][j],DP[i][j-1],DP[i-1][j-1])
& \text{otherwise}
\end{cases}
\]

```typescript
function editDistance(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 0; i <= m; i++) {
    dp[i][0] = i;
  }

  for (let j = 0; j <= n; j++) {
    dp[0][j] = j;
  }

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1];
      } else {
        dp[i][j] = 1 + Math.min(
          dp[i - 1][j],
          dp[i][j - 1],
          dp[i - 1][j - 1]
        );
      }
    }
  }

  return dp[m][n];
}

console.log(editDistance("horse", "ros")); // 3
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

# 🗁 Knapsack DP

The 0/1 Knapsack problem asks for the maximum value obtainable by selecting items under a weight capacity.

Each item can be selected at most once.

Define:

\[
DP[i][w] =
\text{maximum value using the first } i
\text{ items with capacity } w
\]

For an item with weight `weight[i - 1]` and value `value[i - 1]`:

\[
DP[i][w] =
\begin{cases}
DP[i-1][w] & weight[i-1] > w \\
\max(DP[i-1][w],
value[i-1]+DP[i-1][w-weight[i-1]])
& \text{otherwise}
\end{cases}
\]

```typescript
function knapsack01(
  weights: number[],
  values: number[],
  capacity: number
): number {
  if (weights.length !== values.length) {
    throw new Error("Weights and values must have equal lengths.");
  }

  if (!Number.isSafeInteger(capacity) || capacity < 0) {
    throw new Error("Capacity must be a non-negative safe integer.");
  }

  if (
    weights.some(
      weight => !Number.isSafeInteger(weight) || weight <= 0
    )
  ) {
    throw new Error("Weights must be positive safe integers.");
  }

  if (
    values.some(
      value => !Number.isFinite(value)
    )
  ) {
    throw new Error("Values must be finite numbers.");
  }

  const dp: number[][] = Array.from(
    { length: weights.length + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= weights.length; i++) {
    const weight = weights[i - 1];
    const value = values[i - 1];

    for (let currentCapacity = 0;
      currentCapacity <= capacity;
      currentCapacity++
    ) {
      dp[i][currentCapacity] =
        dp[i - 1][currentCapacity];

      if (weight <= currentCapacity) {
        dp[i][currentCapacity] = Math.max(
          dp[i][currentCapacity],
          value + dp[i - 1][currentCapacity - weight]
        );
      }
    }
  }

  return dp[weights.length][capacity];
}

console.log(
  knapsack01([2, 3, 4, 5], [3, 4, 5, 6], 5)
); // 7
```

**Complexity analysis**

Let `n` be the number of items and `W` the capacity.

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

This is pseudo-polynomial because it depends on the numerical capacity.

# 🗁 Subset Sum

Subset Sum asks whether a subset of given integers can produce a target sum.

Each array element can be selected at most once.

Define:

\[
DP[i][s] =
\text{whether a subset of the first } i
\text{ elements can produce sum } s
\]

For non-negative integers, the transition is:

\[
DP[i][s] =
DP[i-1][s]
\lor
DP[i-1][s-A[i-1]]
\]

The second term is considered only when the current value does not exceed the target.

```typescript
function subsetSum(
  numbers: number[],
  target: number
): boolean {
  if (
    !Number.isSafeInteger(target) ||
    target < 0
  ) {
    throw new Error("Target must be a non-negative safe integer.");
  }

  if (
    numbers.some(
      value => !Number.isSafeInteger(value) || value < 0
    )
  ) {
    throw new Error("Numbers must be non-negative safe integers.");
  }

  const dp: boolean[] = new Array(target + 1).fill(false);

  dp[0] = true;

  for (const value of numbers) {
    for (let sum = target; sum >= value; sum--) {
      dp[sum] = dp[sum] || dp[sum - value];
    }
  }

  return dp[target];
}

console.log(subsetSum([3, 34, 4, 12, 5, 2], 9)); // true
console.log(subsetSum([3, 34, 4, 12, 5, 2], 30)); // false
```

**Complexity analysis**

Let `n` be the number of elements and `T` the target.

* Time complexity: \(O(nT)\).
* Auxiliary space complexity: \(O(T)\).

The descending iteration ensures each element is used at most once.

# 🗁 Longest Increasing Subsequence

The Longest Increasing Subsequence problem finds the longest strictly increasing subsequence while preserving original element order.

A quadratic DP state is:

\[
DP[i] =
\text{length of the longest increasing subsequence ending at } i
\]

The recurrence is:

\[
DP[i] =
1 + \max_{\substack{j < i\\A[j] < A[i]}}DP[j]
\]

The quadratic implementation takes \(O(n^2)\) time.

A binary-search approach improves this to \(O(n\log n)\).

```typescript
function lisLength(numbers: number[]): number {
  const tails: number[] = [];

  for (const value of numbers) {
    let left = 0;
    let right = tails.length;

    while (left < right) {
      const middle = left + Math.floor((right - left) / 2);

      if (tails[middle] < value) {
        left = middle + 1;
      } else {
        right = middle;
      }
    }

    if (left === tails.length) {
      tails.push(value);
    } else {
      tails[left] = value;
    }
  }

  return tails.length;
}

console.log(lisLength([10, 9, 2, 5, 3, 7, 101, 18])); // 4
```

**Complexity analysis**

* Time complexity: \(O(n\log n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Interval DP

Interval DP solves problems where the state represents a contiguous interval of a sequence.

A typical state is:

\[
DP[l][r] =
\text{optimal answer for the interval } [l,r]
\]

The algorithm often evaluates shorter intervals before longer intervals.

Common examples include:

* Matrix Chain Multiplication.
* Burst Balloons.
* Optimal Binary Search Tree.
* Some palindrome partitioning problems.

# 🗁 Matrix Chain Multiplication

Given a sequence of matrices, determine the minimum number of scalar multiplications required to multiply them.

Suppose matrix dimensions are:

\[
A_1: p_0 \times p_1
\]

\[
A_2: p_1 \times p_2
\]

and so on.

Matrix multiplication is associative, so different parenthesizations can have different computational costs.

Define:

\[
DP[i][j] =
\text{minimum multiplication cost for matrices } i \text{ through } j
\]

The recurrence is:

\[
DP[i][j] =
\min_{i \leq k < j}
\left(
DP[i][k] +
DP[k+1][j] +
p_{i-1}p_kp_j
\right)
\]

Base case:

\[
DP[i][i] = 0
\]

```typescript
function matrixChainMultiplication(
  dimensions: number[]
): number {
  if (
    dimensions.length < 2 ||
    dimensions.some(
      value => !Number.isSafeInteger(value) || value <= 0
    )
  ) {
    throw new Error("Dimensions must contain at least two positive safe integers.");
  }

  const matrixCount = dimensions.length - 1;

  const dp: number[][] = Array.from(
    { length: matrixCount },
    () => new Array<number>(matrixCount).fill(0)
  );

  for (let length = 2; length <= matrixCount; length++) {
    for (
      let left = 0;
      left <= matrixCount - length;
      left++
    ) {
      const right = left + length - 1;

      dp[left][right] = Number.POSITIVE_INFINITY;

      for (let split = left; split < right; split++) {
        const cost =
          dp[left][split] +
          dp[split + 1][right] +
          dimensions[left] *
            dimensions[split + 1] *
            dimensions[right + 1];

        dp[left][right] = Math.min(
          dp[left][right],
          cost
        );
      }
    }
  }

  return dp[0][matrixCount - 1];
}

console.log(
  matrixChainMultiplication([10, 30, 5, 60])
); // 4500
```

**Complexity analysis**

Let `n` be the number of matrices.

* Time complexity: \(O(n^3)\).
* Auxiliary space complexity: \(O(n^2)\).

# 🗁 Partition DP

Partition DP divides an array or string into smaller valid segments.

A common state is:

\[
DP[i] =
\text{minimum cost to partition the first } i
\text{ elements}
\]

For every possible final segment beginning at `j`, evaluate:

\[
DP[i] =
\min_{0 \leq j < i}
(DP[j] + Cost(j,i))
\]

The exact recurrence depends on the segment validity rules and cost function.

# 🗁 Word Break

Given a string and a dictionary of valid words, determine whether the string can be segmented into dictionary words.

Define:

\[
DP[i] =
\text{whether the first } i
\text{ characters can be segmented}
\]

Base case:

\[
DP[0] = true
\]

Transition:

\[
DP[i] =
\bigvee_{0 \leq j < i}
(DP[j] \land DictionaryContains(s[j:i]))
\]

```typescript
function wordBreak(
  text: string,
  dictionary: string[]
): boolean {
  const words = new Set(dictionary);

  const dp: boolean[] = new Array(text.length + 1).fill(false);

  dp[0] = true;

  for (let end = 1; end <= text.length; end++) {
    for (let start = 0; start < end; start++) {
      if (
        dp[start] &&
        words.has(text.slice(start, end))
      ) {
        dp[end] = true;
        break;
      }
    }
  }

  return dp[text.length];
}

console.log(
  wordBreak("leetcode", ["leet", "code"])
); // true

console.log(
  wordBreak("catsandog", ["cats", "dog", "sand", "and", "cat"])
); // false
```

**Complexity analysis**

Let `n` be the string length.

* There are \(O(n^2)\) candidate substrings.
* Each substring lookup and creation has a cost dependent on its length and runtime implementation.
* A conservative bound for this implementation is \(O(n^3)\) character-processing work.
* Auxiliary space complexity: \(O(n + D)\), excluding the dictionary's internal string storage, where `D` is the number of dictionary entries.

A Trie can improve repeated prefix searches and is useful when the dictionary is large.

# 🗁 State Transition Patterns

Many DP problems can be classified by their transition structure.

| Pattern | Typical State | Example |
|---|---|---|
| Take or skip | Index and remaining capacity | Knapsack |
| Extend previous state | Position | LIS |
| Move through a grid | Row and column | Unique Paths |
| Compare two sequences | Two indices | LCS |
| Choose a split point | Left and right boundaries | Matrix Chain |
| Partition a prefix | Prefix length | Word Break |
| Count ways | Target or position | Coin Change |
| Minimum or maximum cost | Position and resources | Scheduling DP |
| Bitmask state | Position and selected set | Assignment problems |

Recognizing a familiar transition pattern can significantly reduce the time needed to design a solution.

# 🗁 Memoization vs Tabulation

Both techniques solve overlapping subproblems by storing results.

| Property | Memoization | Tabulation |
|---|---|---|
| Strategy | Top-down | Bottom-up |
| Execution | Recursive | Usually iterative |
| Evaluation | On demand | Explicit order |
| Recursion stack | Usually required | Usually not required |
| Unused states | Can remain uncomputed | Often computed |
| State dependencies | Resolved through recursion | Must be ordered explicitly |

**Memoization example**

```typescript
function factorialMemoized(n: number): bigint {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer.");
  }

  const memo = new Map<number, bigint>([
    [0, 1n],
    [1, 1n]
  ]);

  function solve(value: number): bigint {
    const cached = memo.get(value);

    if (cached !== undefined) {
      return cached;
    }

    const result = BigInt(value) * solve(value - 1);

    memo.set(value, result);

    return result;
  }

  return solve(n);
}
```

**Tabulation example**

```typescript
function factorialTabulated(n: number): bigint {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer.");
  }

  let result = 1n;

  for (let value = 2; value <= n; value++) {
    result *= BigInt(value);
  }

  return result;
}
```

Both versions calculate the same mathematical result.

The tabulated implementation avoids recursive calls and stores only the running result.

# 🗁 Space Optimization

Some DP algorithms store more information than necessary.

If a state depends only on a small number of earlier states, older states can be discarded.

For example:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

Only two previous values are required.

This changes space complexity from:

\[
O(n)
\]

to:

\[
O(1)
\]

However, space optimization can make reconstruction harder because the complete history is no longer available.

# 🗁 Rolling Array Optimization

Two-dimensional DP sometimes depends only on the previous row and the current row.

Instead of storing an entire table, maintain two rows.

For example, the LCS length can be calculated using rolling arrays:

```typescript
function lcsWithRollingArrays(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  let previous = new Array<number>(n + 1).fill(0);
  let current = new Array<number>(n + 1).fill(0);

  for (let i = 1; i <= m; i++) {
    current[0] = 0;

    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        current[j] = previous[j - 1] + 1;
      } else {
        current[j] = Math.max(
          previous[j],
          current[j - 1]
        );
      }
    }

    [previous, current] = [current, previous];
  }

  return previous[n];
}

console.log(
  lcsWithRollingArrays("abcde", "ace")
); // 3
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(n)\).

The second sequence determines the row width.

# 🗁 Reconstructing DP Solutions

Many problems ask for the actual decisions, not only the optimal value.

Examples include:

* Which items were selected in Knapsack?
* Which characters form an LCS?
* Which coins form the target amount?
* Which intervals were scheduled?
* Which operations transform one string into another?

Common reconstruction techniques include:

**Parent pointers**

Store the previous state used to obtain the current state.

**Decision arrays**

Record whether the algorithm selected, skipped, inserted, deleted, or replaced an element.

**Backtracking through a DP table**

Start from the final state and follow transitions that preserve the optimal value.

**Divide-and-conquer reconstruction**

Use smaller subproblems to reconstruct solutions while controlling memory usage.

A reconstruction implementation must preserve enough information to identify an optimal path through the state space.

# 🗁 DP Complexity Analysis

DP complexity is usually determined by:

\[
\text{Total Time} =
\text{Number of States}
\times
\text{Work Per State}
\]

For example:

| Problem | States | Work Per State | Time |
|---|---:|---:|---:|
| Fibonacci | \(O(n)\) | \(O(1)\) | \(O(n)\) |
| Climbing Stairs | \(O(n)\) | \(O(1)\) | \(O(n)\) |
| House Robber | \(O(n)\) | \(O(1)\) | \(O(n)\) |
| LCS | \(O(mn)\) | \(O(1)\) | \(O(mn)\) |
| Edit Distance | \(O(mn)\) | \(O(1)\) | \(O(mn)\) |
| 0/1 Knapsack | \(O(nW)\) | \(O(1)\) | \(O(nW)\) |
| Matrix Chain | \(O(n^2)\) | \(O(n)\) | \(O(n^3)\) |
| LIS with Binary Search | \(O(n)\) | \(O(\log n)\) | \(O(n\log n)\) |

Always account for the cost of operations inside each transition.

For example, string slicing, copying arrays, or constructing complex state keys can add work beyond the apparent number of DP states.

# 🗁 Common Dynamic Programming Mistakes

**Defining an unclear state**

Every state should have a precise meaning.

**Incorrect base cases**

A wrong initial value can invalidate every later transition.

**Incorrect iteration direction**

Unbounded and 0/1 Knapsack use different iteration strategies in one-dimensional implementations.

**Using the wrong recurrence**

Transitions must reflect all valid decisions without introducing invalid ones.

**Counting duplicate solutions**

The state and iteration order must match whether the problem counts combinations or ordered sequences.

**Ignoring unreachable states**

Optimization problems often need infinity or another explicit unreachable marker.

**Overusing memory**

A full table may be unnecessary when only a few previous states are required.

**Optimizing before correctness**

First establish a correct recurrence, then optimize storage and execution.

**Assuming every optimization problem needs DP**

Greedy algorithms, graph algorithms, divide and conquer, and mathematical techniques may be more appropriate.

**Ignoring integer precision**

Large counts and combinatorial results may exceed JavaScript's safe integer range.

**Forgetting reconstruction requirements**

If the problem asks for the actual solution, storing only the optimal value is insufficient.

# 🗁 Practical DP Problem-Solving Checklist

Before implementing a solution, answer these questions:

* What is the objective: minimize, maximize, count, or decide?
* What does each state represent?
* What information is required to identify a subproblem?
* What are the base cases?
* Which previous states contribute to the current state?
* Are there any impossible or unreachable states?
* Does the transition permit repeated selection?
* Does iteration order affect duplicate counting?
* Can the state space be reduced?
* Does the problem require reconstructing a solution?
* What is the total number of states?
* How much work does each state require?
* Are numerical results safe within JavaScript `number` precision?

# 🗁 Dynamic Programming Learning Roadmap

```mermaid
flowchart TD
    A["DP Fundamentals"] --> B["Memoization and Tabulation"]
    B --> C["One-Dimensional DP"]
    C --> D["Two-Dimensional DP"]
    D --> E["Knapsack and Subset Sum"]
    E --> F["Sequence DP"]
    F --> G["Interval DP"]
    G --> H["Partition DP"]
    H --> I["State Compression"]
    I --> J["Advanced DP Patterns"]
```

A practical learning sequence is:

1. Start with Fibonacci and climbing stairs.
2. Practice House Robber and maximum subarray.
3. Solve grid path and obstacle problems.
4. Study LCS and Edit Distance.
5. Practice 0/1 Knapsack and Subset Sum.
6. Study LIS and sequence optimization.
7. Learn interval and partition DP.
8. Practice solution reconstruction.
9. Optimize memory using rolling arrays.
10. Explore advanced state representations and optimizations.

# 🗁 Key Takeaways

* Dynamic Programming stores solutions to overlapping subproblems.
* State design is the foundation of a correct DP solution.
* Every recurrence requires well-defined base cases.
* Memoization uses top-down recursion with caching.
* Tabulation evaluates states in a valid bottom-up order.
* One-dimensional DP often represents positions, amounts, or capacities.
* Two-dimensional DP commonly represents pairs of indices or resources.
* Interval DP solves problems over contiguous ranges.
* Partition DP considers different ways to divide a sequence.
* Space optimization can reduce memory without changing the recurrence.
* Reconstruction requires additional information about optimal decisions.
* DP complexity depends on the number of states and the work performed per state.
* Not every optimization problem is a Dynamic Programming problem.

# 🗁 Practice Exercises

**Fundamental problems**

1. Implement Fibonacci using memoization and tabulation.
2. Solve Climbing Stairs with one-dimensional DP.
3. Solve Minimum Cost Climbing Stairs.
4. Implement House Robber.
5. Implement Maximum Subarray Sum.

**Grid and sequence problems**

1. Count Unique Paths in a grid.
2. Count paths when obstacles are present.
3. Implement Minimum Path Sum.
4. Solve Longest Common Subsequence.
5. Implement Edit Distance.
6. Reconstruct an actual LCS.

**Knapsack and subset problems**

 1. Solve 0/1 Knapsack.
 2. Implement Subset Sum.
 3. Solve Partition Equal Subset Sum.
 4. Count Coin Change combinations.
 5. Find the minimum number of coins required for a target.

**Advanced DP problems**

 1. Implement Longest Increasing Subsequence.
 2. Solve Word Break.
 3. Implement Matrix Chain Multiplication.
 4. Solve Burst Balloons.
 5. Implement Longest Palindromic Subsequence.
 6. Solve Rod Cutting.
 7. Implement Minimum Path Sum with rolling arrays.
 8. Reconstruct the selected items in a Knapsack solution.

For each exercise, write the state definition, base cases, recurrence, implementation, complexity analysis, and reconstruction strategy when applicable.
