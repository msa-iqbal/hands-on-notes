# One-Dimensional Dynamic Programming

One-Dimensional Dynamic Programming (1D DP) is a dynamic programming pattern in which each state is represented using a single index.

A state commonly represents the answer to a subproblem involving a position, step, item index, or prefix of a sequence.

The current state is calculated using one or more previously computed states.

One-dimensional DP is particularly useful for sequence problems, staircase problems, array optimization, counting combinations, and resource allocation.

# 🗁 What Is One-Dimensional DP?

In one-dimensional DP, a single array stores the results of subproblems.

A typical state is:

\[
DP[i] = \text{answer to the subproblem at index } i
\]

For example, consider the Fibonacci recurrence:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

The state depends on the two preceding states.

The DP array stores all calculated results:

```typescript
const dp: number[] = [0, 1, 1, 2, 3, 5, 8];
```

Each index represents a Fibonacci state.

# 🗁 General Structure of One-Dimensional DP

A typical one-dimensional DP solution follows this structure:

```typescript
function solve(n: number): number {
  if (n < 0) {
    throw new Error("Input must be non-negative");
  }

  const dp: number[] = new Array(n + 1).fill(0);

  // Initialize base cases.
  dp[0] = 1;

  // Calculate dependent states.
  for (let i = 1; i <= n; i++) {
    dp[i] = calculateState(dp, i);
  }

  return dp[n];
}
```

The exact recurrence and initialization depend on the problem.

The most important design decisions are:

* What does `dp[i]` represent?
* Which previous states are required?
* What are the base cases?
* In what order should states be calculated?
* Which state represents the final answer?

# 🗁 Example: Fibonacci Numbers

Fibonacci is the simplest example of one-dimensional DP.

The recurrence is:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

Base cases:

\[
DP[0] = 0
\]

\[
DP[1] = 1
\]

Implementation:

```typescript
function fibonacci(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return n;
  }

  const dp: number[] = new Array(n + 1).fill(0);

  dp[0] = 0;
  dp[1] = 1;

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}

console.log(fibonacci(10)); // 55
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

Only the previous two values are required, so this problem can be optimized to \(O(1)\) auxiliary space.

# 🗁 Example: Climbing Stairs

Suppose a staircase contains `n` steps. A person can climb either one or two steps at a time.

Calculate the number of distinct ways to reach the top.

Define:

\[
DP[i] = \text{number of ways to reach step } i
\]

The final move can come from either:

* Step `i - 1`, using one step.
* Step `i - 2`, using two steps.

Therefore:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

Base cases:

\[
DP[0] = 1
\]

\[
DP[1] = 1
\]

Implementation:

```typescript
function climbStairs(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const dp: number[] = new Array(n + 1).fill(0);

  dp[0] = 1;

  if (n >= 1) {
    dp[1] = 1;
  }

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}

console.log(climbStairs(5)); // 8
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

The recurrence is identical to Fibonacci, but the base cases and interpretation of the state are different.

# 🗁 Example: Minimum Cost Climbing Stairs

Suppose each staircase position has an associated cost.

You can start at position `0` or `1`, and each move can advance one or two positions.

The destination is the position immediately beyond the last array element.

Define:

\[
DP[i] = \text{minimum cost to reach position } i
\]

For positions inside the array:

\[
DP[i] =
cost[i] + \min(DP[i-1], DP[i-2])
\]

Initialize:

\[
DP[0] = cost[0]
\]

\[
DP[1] = cost[1]
\]

The destination can be reached from either of the last two positions.

Implementation:

```typescript
function minCostClimbingStairs(cost: number[]): number {
  if (cost.some(value => !Number.isFinite(value))) {
    throw new Error("All costs must be finite numbers");
  }

  const n = cost.length;

  if (n <= 1) {
    return 0;
  }

  const dp: number[] = new Array(n + 1).fill(0);

  dp[0] = cost[0];
  dp[1] = cost[1];

  for (let i = 2; i < n; i++) {
    dp[i] =
      cost[i] +
      Math.min(dp[i - 1], dp[i - 2]);
  }

  dp[n] = Math.min(dp[n - 1], dp[n - 2]);

  return dp[n];
}

console.log(minCostClimbingStairs([10, 15, 20])); // 15
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Space-Optimized Fibonacci

If a state depends only on a fixed number of previous states, the full DP array may be unnecessary.

For Fibonacci, only two previous values are required.

```typescript
function fibonacciOptimized(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return n;
  }

  let previous = 0;
  let current = 1;

  for (let i = 2; i <= n; i++) {
    const next = previous + current;

    previous = current;
    current = next;
  }

  return current;
}

console.log(fibonacciOptimized(10)); // 55
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

The optimization replaces the DP array with two variables.

# 🗁 Example: Maximum Sum of Non-Adjacent Elements

Given an array of integers, find the maximum sum of elements such that no two selected elements are adjacent.

For example:

```typescript
const numbers = [2, 7, 9, 3, 1];
```

The optimal selection is:

\[
2 + 9 + 1 = 12
\]

Define:

\[
DP[i] = \text{maximum sum using the first } i \text{ elements}
\]

For each element, there are two choices:

**Skip the current element**

\[
DP[i-1]
\]

**Take the current element**

\[
numbers[i-1] + DP[i-2]
\]

Therefore:

\[
DP[i] =
\max(DP[i-1], numbers[i-1] + DP[i-2])
\]

Base cases:

\[
DP[0] = 0
\]

\[
DP[1] = \max(0, numbers[0])
\]

Implementation:

```typescript
function maxNonAdjacentSum(numbers: number[]): number {
  const n = numbers.length;

  if (n === 0) {
    return 0;
  }

  const dp: number[] = new Array(n + 1).fill(0);

  dp[0] = 0;
  dp[1] = Math.max(0, numbers[0]);

  for (let i = 2; i <= n; i++) {
    const skip = dp[i - 1];
    const take = numbers[i - 1] + dp[i - 2];

    dp[i] = Math.max(skip, take);
  }

  return dp[n];
}

console.log(maxNonAdjacentSum([2, 7, 9, 3, 1])); // 12
console.log(maxNonAdjacentSum([-5, -2, -8])); // 0
```

This implementation allows selecting no elements, which is useful when all values are negative.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Space Optimization for Non-Adjacent Elements

The recurrence only needs the previous two states.

Therefore, the DP array can be replaced with two variables.

```typescript
function maxNonAdjacentSumOptimized(
  numbers: number[]
): number {
  let previousTwo = 0;
  let previousOne = 0;

  for (const value of numbers) {
    const current = Math.max(
      previousOne,
      value + previousTwo
    );

    previousTwo = previousOne;
    previousOne = current;
  }

  return previousOne;
}

console.log(
  maxNonAdjacentSumOptimized([2, 7, 9, 3, 1])
); // 12
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

# 🗁 Example: House Robber

The House Robber problem is a variation of the maximum sum of non-adjacent elements.

Each house contains a certain amount of money. Robbing two adjacent houses triggers an alarm.

The objective is to maximize the total amount without robbing adjacent houses.

Define:

\[
DP[i] = \text{maximum money obtainable from the first } i \text{ houses}
\]

The recurrence is:

\[
DP[i] =
\max(DP[i-1], money[i-1] + DP[i-2])
\]

Implementation:

```typescript
function robHouses(money: number[]): number {
  let twoBack = 0;
  let oneBack = 0;

  for (const amount of money) {
    if (!Number.isFinite(amount) || amount < 0) {
      throw new Error("Amounts must be finite and non-negative");
    }

    const current = Math.max(
      oneBack,
      amount + twoBack
    );

    twoBack = oneBack;
    oneBack = current;
  }

  return oneBack;
}

console.log(robHouses([2, 7, 9, 3, 1])); // 12
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

# 🗁 Example: Maximum Subarray Sum

The maximum subarray problem asks for the largest sum of a non-empty contiguous subarray.

This problem can be solved using Kadane's algorithm, which is a space-optimized one-dimensional DP technique.

Define:

\[
DP[i] = \text{maximum subarray sum ending exactly at index } i
\]

At each position, either:

* Start a new subarray at the current element.
* Extend the previous subarray.

The recurrence is:

\[
DP[i] =
\max(numbers[i], DP[i-1] + numbers[i])
\]

Implementation:

```typescript
function maxSubarraySum(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array must not be empty");
  }

  let current = numbers[0];
  let best = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    current = Math.max(
      numbers[i],
      current + numbers[i]
    );

    best = Math.max(best, current);
  }

  return best;
}

console.log(
  maxSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])
); // 6
```

The maximum subarray is:

```text
[4, -1, 2, 1]
```

Its sum is:

\[
4 - 1 + 2 + 1 = 6
\]

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

The algorithm maintains the current optimal state and the best answer found so far.

# 🗁 Example: Minimum Number of Coins

Given coin denominations and a target amount, find the minimum number of coins required to make that amount.

Assume an unlimited supply of each denomination.

Define:

\[
DP[x] = \text{minimum coins needed to make amount } x
\]

For every coin denomination `coin`:

\[
DP[x] = \min(DP[x], 1 + DP[x-coin])
\]

The base case is:

\[
DP[0] = 0
\]

Amounts that cannot be formed retain an unreachable sentinel value.

Implementation:

```typescript
function minCoins(
  coins: number[],
  amount: number
): number {
  if (!Number.isInteger(amount) || amount < 0) {
    throw new Error("Amount must be a non-negative integer");
  }

  if (
    coins.some(
      coin => !Number.isInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin values must be positive integers");
  }

  const dp: number[] = new Array(amount + 1).fill(
    Number.POSITIVE_INFINITY
  );

  dp[0] = 0;

  for (let current = 1; current <= amount; current++) {
    for (const coin of coins) {
      if (coin <= current) {
        dp[current] = Math.min(
          dp[current],
          dp[current - coin] + 1
        );
      }
    }
  }

  return Number.isFinite(dp[amount])
    ? dp[amount]
    : -1;
}

console.log(minCoins([1, 2, 5], 11)); // 3
console.log(minCoins([2], 3)); // -1
```

**Complexity analysis**

Let:

* `A` be the target amount.
* `k` be the number of denominations.

Then:

* Time complexity: \(O(Ak)\).
* Auxiliary space complexity: \(O(A)\).

The state depends on one numeric amount, making this a one-dimensional DP problem.

# 🗁 Example: Number of Ways to Make Change

This problem asks how many combinations of coins can produce a target amount.

Unlike the minimum-coins problem, the objective is to count combinations rather than minimize the number of coins.

Assume an unlimited supply of each denomination and that coin order does not matter.

Define:

\[
DP[x] = \text{number of combinations that make amount } x
\]

Initialize:

\[
DP[0] = 1
\]

For each coin, update amounts in ascending order:

\[
DP[x] = DP[x] + DP[x-coin]
\]

Implementation:

```typescript
function countCoinCombinations(
  coins: number[],
  amount: number
): bigint {
  if (!Number.isInteger(amount) || amount < 0) {
    throw new Error("Amount must be a non-negative integer");
  }

  if (
    coins.some(
      coin => !Number.isInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin values must be positive integers");
  }

  const dp: bigint[] = new Array(amount + 1).fill(0n);

  dp[0] = 1n;

  for (const coin of coins) {
    for (let current = coin; current <= amount; current++) {
      dp[current] += dp[current - coin];
    }
  }

  return dp[amount];
}

console.log(countCoinCombinations([1, 2, 5], 5)); // 4n
```

The four combinations are:

```text
5
2 + 2 + 1
2 + 1 + 1 + 1
1 + 1 + 1 + 1 + 1
```

**Complexity analysis**

Let `A` be the target amount and `k` the number of denominations.

* Time complexity: \(O(Ak)\).
* Auxiliary space complexity: \(O(A)\).

The ascending amount iteration allows the current coin to be used multiple times.

# 🗁 Understanding Iteration Direction

Iteration direction can change the meaning of a one-dimensional DP algorithm.

Consider the 0/1 knapsack problem.

Each item can be selected at most once.

When compressing the two-dimensional DP table into one dimension, capacities must be processed in descending order.

```typescript
function knapsack01Optimized(
  weights: number[],
  values: number[],
  capacity: number
): number {
  if (
    weights.length !== values.length ||
    !Number.isInteger(capacity) ||
    capacity < 0
  ) {
    throw new Error("Invalid knapsack input");
  }

  if (
    weights.some(
      weight => !Number.isInteger(weight) || weight <= 0
    ) ||
    values.some(value => !Number.isFinite(value))
  ) {
    throw new Error("Invalid item data");
  }

  const dp: number[] = new Array(capacity + 1).fill(0);

  for (let i = 0; i < weights.length; i++) {
    for (
      let current = capacity;
      current >= weights[i];
      current--
    ) {
      dp[current] = Math.max(
        dp[current],
        values[i] + dp[current - weights[i]]
      );
    }
  }

  return dp[capacity];
}

console.log(
  knapsack01Optimized([2, 1, 3, 2], [12, 10, 20, 15], 5)
); // 37
```

Descending iteration ensures that an item cannot be used more than once during its own update.

By contrast, ascending iteration is used for unlimited coin combinations because the current coin can be reused.

| Problem | Iteration Direction | Reason |
|---|---|---|
| 0/1 knapsack | Descending capacity | Prevent reuse of the current item |
| Unbounded knapsack | Ascending capacity | Allow repeated use of an item |
| Coin change combinations | Ascending amount per coin | Allow unlimited use without counting different orders separately |
| Fibonacci | Ascending index | Previous states must be available |
| Maximum subarray | Left to right | Current state depends on the previous position |

# 🗁 Recovering Selected Elements

Sometimes the maximum value is not enough. The problem may require identifying which elements were selected.

For maximum sum of non-adjacent elements, a full DP array can be used to reconstruct the selected indices.

```typescript
function maxNonAdjacentElements(
  numbers: number[]
): { sum: number; indices: number[] } {
  const n = numbers.length;

  const dp: number[] = new Array(n + 1).fill(0);

  for (let i = 1; i <= n; i++) {
    const skip = dp[i - 1];
    const take = numbers[i - 1] + (dp[i - 2] ?? 0);

    dp[i] = Math.max(skip, take);
  }

  const indices: number[] = [];

  let i = n;

  while (i > 0) {
    const skip = dp[i - 1];
    const take = numbers[i - 1] + (dp[i - 2] ?? 0);

    if (take > skip) {
      indices.push(i - 1);
      i -= 2;
    } else {
      i--;
    }
  }

  indices.reverse();

  return {
    sum: dp[n],
    indices
  };
}

console.log(maxNonAdjacentElements([2, 7, 9, 3, 1]));
// { sum: 12, indices: [0, 2, 4] }
```

When both choices have equal values, this implementation prefers skipping the current element. Other tie-breaking rules are possible.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), for the DP table and selected indices.

# 🗁 Common One-Dimensional DP Patterns

| Pattern | State Meaning | Example |
|---|---|---|
| Counting | Number of ways to reach a state | Climbing stairs |
| Minimization | Minimum cost or operations | Minimum coins |
| Maximization | Maximum achievable value | House robber |
| Prefix optimization | Best result for the first `i` elements | Maximum non-adjacent sum |
| Ending-at-index | Best sequence ending at a specific position | Maximum subarray |
| Resource allocation | Best value for a remaining capacity | Knapsack |
| Combinatorial counting | Number of valid combinations | Coin change |

Recognizing the state pattern can make recurrence design easier.

# 🗁 Common Mistakes

**Incorrect state meaning**

Clearly distinguish between an answer for the first `i` elements and an answer ending exactly at index `i`.

**Wrong base cases**

Counting, minimization, and maximization problems often require different base-case values.

**Incorrect transition**

Consider every valid way to reach the current state.

**Wrong iteration direction**

Ascending and descending loops can produce different algorithms, particularly in knapsack and coin change.

**Unnecessary full arrays**

If only a fixed number of previous states are required, consider constant-space optimization.

**Incorrect empty-input behavior**

Define whether an empty input should return zero, an error, or another value according to the problem's requirements.

**Numeric precision issues**

Counting problems and large sequence values may exceed JavaScript's safe integer range. Use `bigint` when exact results are required.

**Losing reconstruction information**

Space optimization may remove historical states needed to recover the actual solution.

# 🗁 Complexity Analysis

For a typical one-dimensional DP algorithm:

\[
Time = NumberOfStates \times WorkPerState
\]

If there are `n` states and each requires constant work:

\[
O(n)
\]

If every state examines `k` possible transitions:

\[
O(nk)
\]

Space complexity commonly depends on the number of stored states:

\[
O(n)
\]

If only a fixed number of previous states is needed, auxiliary space may be reduced to:

\[
O(1)
\]

# 🗁 Key Takeaways

* One-dimensional DP represents each state using one index.
* A DP array stores results of smaller subproblems.
* Each state is calculated using previously computed states.
* Common patterns include counting, minimization, maximization, and sequence optimization.
* State definitions and base cases determine correctness.
* Iteration direction is important in problems involving reusable and non-reusable choices.
* Space optimization is possible when only a limited number of previous states are needed.
* Reconstructing selected elements may require retaining the full DP table.
* Time complexity depends on the number of states and transitions per state.

# 🗁 Practice Exercises

1. Implement Fibonacci using a one-dimensional DP array.
2. Solve climbing stairs when moves of one, two, or three steps are allowed.
3. Calculate minimum cost climbing stairs.
4. Find the maximum sum of non-adjacent elements.
5. Solve the House Robber problem using constant auxiliary space.
6. Implement Kadane's algorithm and explain its DP recurrence.
7. Solve minimum coin change using one-dimensional tabulation.
8. Count coin combinations using ascending amount iteration.
9. Implement 0/1 knapsack with descending capacity iteration.
10. Compare 0/1 and unbounded knapsack iteration directions.
11. Reconstruct the selected elements from a one-dimensional DP table.
12. Identify when a DP array can be replaced with a fixed number of variables.

For each exercise, define the meaning of `dp[i]`, write the recurrence relation, identify base cases, justify the iteration direction, and analyze time and auxiliary space complexity.
