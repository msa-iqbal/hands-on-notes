# Tabulation

Tabulation is a bottom-up dynamic programming technique that solves smaller subproblems first and uses their results to calculate larger subproblems.

It stores intermediate results in a table, usually an array or multidimensional array, and evaluates states in an order that guarantees their dependencies have already been calculated.

Unlike memoization, which starts with the original problem and recursively solves required states, tabulation generally starts with base cases and works toward the final answer using iteration.

# 🗁 What Is Tabulation?

Tabulation is the process of constructing a dynamic programming table by calculating states in a predefined order.

Consider the Fibonacci recurrence:

\[
F(n) = F(n-1) + F(n-2)
\]

With base cases:

\[
F(0) = 0
\]

\[
F(1) = 1
\]

To calculate `F(5)`, first calculate the smaller states:

| State | Calculation | Result |
|---|---|---:|
| `F(0)` | Base case | 0 |
| `F(1)` | Base case | 1 |
| `F(2)` | `F(1) + F(0)` | 1 |
| `F(3)` | `F(2) + F(1)` | 2 |
| `F(4)` | `F(3) + F(2)` | 3 |
| `F(5)` | `F(4) + F(3)` | 5 |

Each state is calculated after the states it depends on.

# 🗁 How Tabulation Works

A typical tabulation algorithm follows these steps:

1. Define the DP state.
2. Identify the base cases.
3. Allocate the DP table.
4. Initialize the base-case entries.
5. Determine the correct iteration order.
6. Calculate each state using previously computed states.
7. Return the state representing the original problem.

```mermaid id="6hd7om"
flowchart TD
    A["Define DP State"] --> B["Identify Base Cases"]
    B --> C["Allocate DP Table"]
    C --> D["Initialize Base Cases"]
    D --> E["Determine Evaluation Order"]
    E --> F["Iterate Through States"]
    F --> G["Calculate Transitions"]
    G --> H{"More States?"}
    H -->|Yes| F
    H -->|No| I["Return Final State"]
```

# 🗁 Fibonacci Using Tabulation

The following implementation calculates Fibonacci numbers iteratively.

```typescript
function fibonacciTabulated(n: number): number {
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

console.log(fibonacciTabulated(10)); // 55
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

There are `n + 1` states, and each state requires constant work.

# 🗁 Understanding the DP Table

The DP array stores the result associated with each state.

For Fibonacci:

```typescript
const dp = [0, 1, 1, 2, 3, 5];
```

Each index represents a state:

| Index | Meaning | Value |
|---:|---|---:|
| 0 | `F(0)` | 0 |
| 1 | `F(1)` | 1 |
| 2 | `F(2)` | 1 |
| 3 | `F(3)` | 2 |
| 4 | `F(4)` | 3 |
| 5 | `F(5)` | 5 |

The table allows an algorithm to retrieve previous results directly instead of recalculating them.

# 🗁 Iteration Order and Dependencies

The iteration order is critical to tabulation.

A state must be calculated only after all states required by its transition are available.

For example:

\[
DP[i] = DP[i-1] + DP[i-2]
\]

This recurrence requires calculating indices in ascending order.

```typescript
for (let i = 2; i <= n; i++) {
  dp[i] = dp[i - 1] + dp[i - 2];
}
```

If the algorithm tries to calculate `dp[i]` before `dp[i - 1]` and `dp[i - 2]`, the result may be incorrect.

For multidimensional problems, the correct order may involve:

* Increasing row and column indices.
* Decreasing capacity.
* Increasing interval length.
* Processing nodes in topological order.

The dependency structure determines the evaluation order.

# 🗁 One-Dimensional Tabulation

One-dimensional DP uses a single array to represent a sequence of states.

Consider counting the number of ways to climb a staircase when one or two steps can be taken at a time.

Define:

\[
DP[i] = \text{number of ways to reach step } i
\]

The recurrence is:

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
function countWaysTabulated(n: number): number {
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

console.log(countWaysTabulated(5)); // 8
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Two-Dimensional Tabulation

Some problems require two state variables.

For example, the 0/1 knapsack problem uses:

\[
DP[i][w]
\]

This represents the maximum value obtainable using the first `i` items with capacity `w`.

For each item, the algorithm considers:

* Excluding the item.
* Including the item if its weight fits.

The recurrence is:

\[
DP[i][w] =
\max
\begin{cases}
DP[i-1][w] \\
value_i + DP[i-1][w-weight_i]
\end{cases}
\]

When the item does not fit:

\[
DP[i][w] = DP[i-1][w]
\]

Implementation:

```typescript
type Item = {
  weight: number;
  value: number;
};

function knapsackTabulated(
  items: Item[],
  capacity: number
): number {
  if (!Number.isInteger(capacity) || capacity < 0) {
    throw new Error("Capacity must be a non-negative integer");
  }

  for (const item of items) {
    if (
      !Number.isInteger(item.weight) ||
      item.weight <= 0 ||
      !Number.isFinite(item.value)
    ) {
      throw new Error("Invalid item");
    }
  }

  const n = items.length;

  const dp: number[][] = Array.from(
    { length: n + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= n; i++) {
    const item = items[i - 1];

    for (let w = 0; w <= capacity; w++) {
      const exclude = dp[i - 1][w];

      const include =
        item.weight <= w
          ? item.value + dp[i - 1][w - item.weight]
          : Number.NEGATIVE_INFINITY;

      dp[i][w] = Math.max(include, exclude);
    }
  }

  return dp[n][capacity];
}

const items: Item[] = [
  { weight: 2, value: 12 },
  { weight: 1, value: 10 },
  { weight: 3, value: 20 },
  { weight: 2, value: 15 }
];

console.log(knapsackTabulated(items, 5)); // 37
```

**Complexity analysis**

Let `n` be the number of items and `W` be the capacity.

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

This implementation uses a full table to make the state transitions explicit.

# 🗁 Tabulation With Three Dimensions

Some problems require three-dimensional states.

For example, a state might depend on:

* An item index.
* Remaining capacity.
* A previous decision.

A conceptual representation is:

```typescript
const dp: number[][][] = Array.from(
  { length: n + 1 },
  () =>
    Array.from(
      { length: capacity + 1 },
      () => new Array<number>(3).fill(0)
    )
);
```

A three-dimensional DP table is appropriate only when all three dimensions are required to distinguish subproblems.

If one dimension can be derived from another or eliminated without losing information, the state representation may be simplified.

# 🗁 Tabulation for Grid Problems

Grid problems are common examples of two-dimensional dynamic programming.

Suppose movement is allowed only right or down, and the objective is to count paths from the top-left cell to the bottom-right cell.

Define:

\[
DP[r][c] = \text{number of paths to cell } (r,c)
\]

The recurrence is:

\[
DP[r][c] = DP[r-1][c] + DP[r][c-1]
\]

The first row and first column have one path each when no obstacles exist.

```typescript
function countGridPaths(
  rows: number,
  columns: number
): number {
  if (
    !Number.isInteger(rows) ||
    !Number.isInteger(columns) ||
    rows <= 0 ||
    columns <= 0
  ) {
    throw new Error("Dimensions must be positive integers");
  }

  const dp: number[][] = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  for (let row = 0; row < rows; row++) {
    dp[row][0] = 1;
  }

  for (let column = 0; column < columns; column++) {
    dp[0][column] = 1;
  }

  for (let row = 1; row < rows; row++) {
    for (let column = 1; column < columns; column++) {
      dp[row][column] =
        dp[row - 1][column] +
        dp[row][column - 1];
    }
  }

  return dp[rows - 1][columns - 1];
}

console.log(countGridPaths(3, 3)); // 6
```

**Complexity analysis**

* Time complexity: \(O(rows \times columns)\).
* Auxiliary space complexity: \(O(rows \times columns)\).

For larger grids, the number of paths can exceed the exact integer range of JavaScript's `number` type. Use `bigint` when exact integer results are required.

# 🗁 Tabulation With Obstacles

The same grid recurrence can handle blocked cells.

Suppose `true` indicates an obstacle and `false` indicates an open cell.

```typescript
function countGridPathsWithObstacles(
  blocked: boolean[][]
): number {
  const rows = blocked.length;

  if (rows === 0) {
    return 0;
  }

  const columns = blocked[0].length;

  if (
    columns === 0 ||
    blocked.some(row => row.length !== columns)
  ) {
    throw new Error("Grid must be non-empty and rectangular");
  }

  const dp: number[][] = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  if (blocked[0][0]) {
    return 0;
  }

  dp[0][0] = 1;

  for (let row = 0; row < rows; row++) {
    for (let column = 0; column < columns; column++) {
      if (blocked[row][column]) {
        dp[row][column] = 0;
        continue;
      }

      if (row > 0) {
        dp[row][column] += dp[row - 1][column];
      }

      if (column > 0) {
        dp[row][column] += dp[row][column - 1];
      }
    }
  }

  return dp[rows - 1][columns - 1];
}

const blocked = [
  [false, false, false],
  [false, true, false],
  [false, false, false]
];

console.log(countGridPathsWithObstacles(blocked)); // 2
```

The obstacle cells have zero paths, so no path can pass through them.

**Complexity analysis**

* Time complexity: \(O(rows \times columns)\).
* Auxiliary space complexity: \(O(rows \times columns)\).

# 🗁 Evaluation Order for Different DP Patterns

Different DP patterns require different evaluation orders.

| Pattern | Typical Evaluation Order |
|---|---|
| Fibonacci | Increasing index |
| Staircase | Increasing step |
| Knapsack | Increasing item index |
| Grid paths | Increasing row and column |
| Longest common subsequence | Increasing prefix lengths |
| Interval DP | Increasing interval length |
| Tree DP | Children before parent |
| DAG DP | Topological order |

The recurrence determines which states must be available before calculating a particular state.

For example, interval DP often requires smaller intervals to be solved before larger intervals.

# 🗁 Space Optimization

A full DP table is not always necessary.

If each state depends only on a small number of previous states, the table can sometimes be replaced with a few variables.

For Fibonacci:

```typescript
function fibonacciSpaceOptimized(n: number): number {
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
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

For a two-dimensional problem such as grid paths, a full table can sometimes be reduced to one row.

```typescript
function countGridPathsOptimized(
  rows: number,
  columns: number
): number {
  if (
    !Number.isInteger(rows) ||
    !Number.isInteger(columns) ||
    rows <= 0 ||
    columns <= 0
  ) {
    throw new Error("Dimensions must be positive integers");
  }

  const dp = new Array<number>(columns).fill(1);

  for (let row = 1; row < rows; row++) {
    for (let column = 1; column < columns; column++) {
      dp[column] += dp[column - 1];
    }
  }

  return dp[columns - 1];
}
```

The one-dimensional array represents the current row.

Before updating `dp[column]`:

* `dp[column]` represents the previous row's value.
* `dp[column - 1]` represents the current row's value immediately to the left.

**Complexity analysis**

* Time complexity: \(O(rows \times columns)\).
* Auxiliary space complexity: \(O(columns)\).

Space optimization depends on the dependency structure. It should preserve the correct values required by future transitions.

# 🗁 Recovering an Actual Solution

Sometimes a problem requires more than the optimal value.

For example, a knapsack problem may ask which items should be selected, not only the maximum achievable value.

A full DP table can be used to reconstruct the selected items by tracing decisions backward.

The general process is:

1. Start from the final state.
2. Compare the current state with the state produced by excluding the current choice.
3. Determine whether the current choice was selected.
4. Move to the corresponding predecessor state.
5. Continue until reaching a base state.

```mermaid id="v0ph8v"
flowchart TD
    A["Start at Final DP State"] --> B["Inspect Current State"]
    B --> C{"Was Current Choice Selected?"}
    C -->|Yes| D["Record Choice"]
    C -->|No| E["Skip Choice"]
    D --> F["Move to Previous State"]
    E --> F
    F --> G{"Base State Reached?"}
    G -->|No| B
    G -->|Yes| H["Return Reconstructed Solution"]
```

Some problems require storing explicit predecessor information because the optimal transition may not be uniquely identifiable from the final value alone.

# 🗁 Memoization vs. Tabulation

| Property | Memoization | Tabulation |
|---|---|---|
| Strategy | Top-down | Bottom-up |
| Computation | Recursive | Iterative |
| Starting point | Original problem | Base cases |
| Evaluation | Demand-driven | Planned order |
| Stack usage | Recursive call stack | Usually none |
| State coverage | Only reached states | Usually all table states |
| Memory | Cache plus stack | DP table |
| Debugging | Recursive call flow | Table progression |

Neither approach is universally better.

Choose the approach that produces the clearest, most efficient implementation for the problem's dependency structure.

# 🗁 Common Mistakes

**Incorrect initialization**

Base states must represent the problem correctly. A wrong base value affects every dependent state.

**Incorrect loop boundaries**

Starting too early or stopping too late can cause invalid array access or missing states.

**Wrong iteration direction**

Some recurrences require ascending iteration, while others require descending iteration. This is especially important in knapsack variants.

**Using uninitialized dependencies**

Every state referenced by a transition must have been initialized or calculated already.

**Overwriting required previous values**

Space optimization can introduce errors when an updated value is needed in its original form.

**Allocating unnecessarily large tables**

The DP table should match the actual state space.

**Ignoring numeric overflow**

Large counting problems may exceed JavaScript's safe integer range.

**Losing reconstruction information**

A compressed table may preserve the optimal value but not enough information to recover the selected solution.

# 🗁 Complexity Analysis

A common DP complexity formula is:

\[
Time =
NumberOfStates \times WorkPerState
\]

For a one-dimensional table:

\[
O(n)
\]

For a two-dimensional table:

\[
O(nm)
\]

For a three-dimensional table:

\[
O(nmk)
\]

The auxiliary space complexity is generally proportional to the number of stored states.

Space optimization can reduce memory when only a subset of previous states is required.

# 🗁 Key Takeaways

* Tabulation is a bottom-up dynamic programming technique.
* It uses iteration rather than recursive evaluation.
* Base cases are initialized before dependent states.
* The recurrence determines the correct evaluation order.
* One-dimensional and multidimensional DP tables represent different state structures.
* Each state is normally calculated once.
* Space optimization can reduce memory requirements.
* Reconstructing an actual solution may require predecessor information.
* Complexity depends on the number of states and the work per state.
* Correct initialization, boundaries, and iteration direction are essential.

# 🗁 Practice Exercises

1. Implement Fibonacci using bottom-up tabulation.
2. Count staircase paths using a one-dimensional DP array.
3. Solve the minimum-cost staircase problem using tabulation.
4. Implement 0/1 knapsack with a two-dimensional table.
5. Count paths in a grid using tabulation.
6. Modify the grid-path problem to support blocked cells.
7. Optimize a two-dimensional grid DP solution to use one-dimensional space.
8. Reconstruct the selected items from a completed knapsack table.
9. Explain why interval DP usually processes shorter intervals before longer intervals.
10. Compare memoization and tabulation for a problem where only a small subset of possible states is reachable.

For every exercise, define the state, initialize the base cases, establish the transition, justify the iteration order, and analyze time and auxiliary space complexity.
