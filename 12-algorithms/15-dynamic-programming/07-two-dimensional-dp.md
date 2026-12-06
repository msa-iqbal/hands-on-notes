# Two-Dimensional Dynamic Programming

Two-Dimensional Dynamic Programming (2D DP) is a dynamic programming technique in which each state is represented using two indices.

A state commonly represents a combination of two positions, two sequences, a row and column in a grid, or an item index and a remaining resource capacity.

The DP table stores solutions to smaller subproblems, allowing larger problems to be solved by combining previously calculated results.

# 🗁 What Is Two-Dimensional DP?

In one-dimensional DP, a state is commonly represented as:

\[
DP[i]
\]

In two-dimensional DP, a state uses two indices:

\[
DP[i][j]
\]

The meaning of each dimension depends on the problem.

For example:

* `i` may represent a position in the first string.
* `j` may represent a position in the second string.
* `DP[i][j]` may represent the longest common subsequence length for two prefixes.

Another example is grid path counting, where `i` and `j` represent row and column coordinates.

# 🗁 General Structure of Two-Dimensional DP

A typical 2D DP algorithm follows these steps:

* Define what `dp[i][j]` represents.
* Identify the base cases.
* Determine the possible transitions.
* Initialize the DP table.
* Select a valid evaluation order.
* Return the state representing the final answer.

A generic TypeScript structure:

```typescript
function solve(rows: number, columns: number): number {
  const dp: number[][] = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  // Initialize base cases.

  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < columns; j++) {
      // Calculate dp[i][j] using valid previous states.
    }
  }

  return dp[rows - 1][columns - 1];
}
```

The initialization and transition logic must match the problem's state definition.

# 🗁 Example: Unique Paths in a Grid

Suppose a robot starts at the top-left corner of an `m × n` grid and must reach the bottom-right corner.

The robot can move only:

* Right.
* Down.

Calculate the number of distinct paths.

Define:

\[
DP[i][j] = \text{number of ways to reach cell } (i,j)
\]

A cell can be reached from:

* The cell above: `dp[i - 1][j]`.
* The cell to the left: `dp[i][j - 1]`.

Therefore:

\[
DP[i][j] = DP[i-1][j] + DP[i][j-1]
\]

The first row and first column each contain only one possible path.

\[
DP[0][j] = 1
\]

\[
DP[i][0] = 1
\]

Implementation:

```typescript
function uniquePaths(m: number, n: number): bigint {
  if (
    !Number.isInteger(m) ||
    !Number.isInteger(n) ||
    m <= 0 ||
    n <= 0
  ) {
    throw new Error("Grid dimensions must be positive integers");
  }

  const dp: bigint[][] = Array.from(
    { length: m },
    () => new Array<bigint>(n).fill(0n)
  );

  for (let i = 0; i < m; i++) {
    dp[i][0] = 1n;
  }

  for (let j = 0; j < n; j++) {
    dp[0][j] = 1n;
  }

  for (let i = 1; i < m; i++) {
    for (let j = 1; j < n; j++) {
      dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
    }
  }

  return dp[m - 1][n - 1];
}

console.log(uniquePaths(3, 7)); // 28n
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

The algorithm calculates each grid cell exactly once.

# 🗁 Visualizing the DP Table

For a grid with three rows and four columns:

```text
1  1  1  1
1  2  3  4
1  3  6  10
```

Each cell is calculated by adding the value above it and the value to its left.

```mermaid
flowchart TD
    A["dp[i-1][j]"] --> C["dp[i][j]"]
    B["dp[i][j-1]"] --> C
    C --> D["Number of paths"]
```

# 🗁 Example: Unique Paths with Obstacles

Now suppose some cells contain obstacles that the robot cannot enter.

Represent an obstacle using `1` and an available cell using `0`.

The transition becomes:

\[
DP[i][j] =
\begin{cases}
0 & \text{if the cell is blocked}\\
DP[i-1][j] + DP[i][j-1] & \text{otherwise}
\end{cases}
\]

The starting cell must also be checked.

Implementation:

```typescript
function uniquePathsWithObstacles(
  grid: number[][]
): bigint {
  if (grid.length === 0 || grid[0].length === 0) {
    return 0n;
  }

  const rows = grid.length;
  const columns = grid[0].length;

  if (grid.some(row => row.length !== columns)) {
    throw new Error("Grid must be rectangular");
  }

  if (grid.some(row => row.some(
    cell => cell !== 0 && cell !== 1
  ))) {
    throw new Error("Grid cells must be 0 or 1");
  }

  if (grid[0][0] === 1) {
    return 0n;
  }

  const dp: bigint[][] = Array.from(
    { length: rows },
    () => new Array<bigint>(columns).fill(0n)
  );

  dp[0][0] = 1n;

  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < columns; j++) {
      if (grid[i][j] === 1) {
        dp[i][j] = 0n;
        continue;
      }

      if (i > 0) {
        dp[i][j] += dp[i - 1][j];
      }

      if (j > 0) {
        dp[i][j] += dp[i][j - 1];
      }
    }
  }

  return dp[rows - 1][columns - 1];
}

const obstacleGrid = [
  [0, 0, 0],
  [0, 1, 0],
  [0, 0, 0]
];

console.log(uniquePathsWithObstacles(obstacleGrid)); // 2n
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

# 🗁 Example: Minimum Path Sum

Given a grid of non-negative numbers, find a path from the top-left corner to the bottom-right corner with the minimum total cost.

Only right and down movements are allowed.

Define:

\[
DP[i][j] = \text{minimum path sum to reach cell } (i,j)
\]

For the starting cell:

\[
DP[0][0] = grid[0][0]
\]

For the first row:

\[
DP[0][j] = DP[0][j-1] + grid[0][j]
\]

For the first column:

\[
DP[i][0] = DP[i-1][0] + grid[i][0]
\]

For other cells:

\[
DP[i][j] =
grid[i][j] +
\min(DP[i-1][j], DP[i][j-1])
\]

Implementation:

```typescript
function minPathSum(grid: number[][]): number {
  if (grid.length === 0 || grid[0].length === 0) {
    throw new Error("Grid must not be empty");
  }

  const rows = grid.length;
  const columns = grid[0].length;

  if (
    grid.some(row => row.length !== columns) ||
    grid.some(row => row.some(
      value => !Number.isFinite(value) || value < 0
    ))
  ) {
    throw new Error("Grid must be rectangular with non-negative finite values");
  }

  const dp: number[][] = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  dp[0][0] = grid[0][0];

  for (let i = 1; i < rows; i++) {
    dp[i][0] = dp[i - 1][0] + grid[i][0];
  }

  for (let j = 1; j < columns; j++) {
    dp[0][j] = dp[0][j - 1] + grid[0][j];
  }

  for (let i = 1; i < rows; i++) {
    for (let j = 1; j < columns; j++) {
      dp[i][j] =
        grid[i][j] +
        Math.min(dp[i - 1][j], dp[i][j - 1]);
    }
  }

  return dp[rows - 1][columns - 1];
}

console.log(
  minPathSum([
    [1, 3, 1],
    [1, 5, 1],
    [4, 2, 1]
  ])
); // 7
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

# 🗁 Example: Longest Common Subsequence

The Longest Common Subsequence (LCS) problem finds the maximum length of a sequence that appears in two strings in the same relative order.

Characters do not need to be adjacent.

For example:

```text
First string:  ABCDE
Second string: ACE

Longest common subsequence: ACE
Length: 3
```

Define:

\[
DP[i][j] =
\text{LCS length of the first } i
\text{ characters and first } j \text{ characters}
\]

If the current characters match:

\[
DP[i][j] = DP[i-1][j-1] + 1
\]

Otherwise:

\[
DP[i][j] =
\max(DP[i-1][j], DP[i][j-1])
\]

Base cases:

\[
DP[0][j] = 0
\]

\[
DP[i][0] = 0
\]

Implementation:

```typescript
function longestCommonSubsequence(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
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

  return dp[m][n];
}

console.log(
  longestCommonSubsequence("ABCDE", "ACE")
); // 3
```

**Complexity analysis**

Let `m` and `n` be the lengths of the two strings.

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

This problem is a classic example of DP where each state represents two prefixes.

# 🗁 Reconstructing the Longest Common Subsequence

The DP table stores the length of the LCS. It can also be used to recover one actual subsequence.

Start at `dp[m][n]` and move backward:

* If characters match, include the character and move diagonally.
* Otherwise, move toward the neighboring state with the larger value.
* Continue until one index reaches zero.

Implementation:

```typescript
function getLongestCommonSubsequence(
  first: string,
  second: string
): string {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      dp[i][j] =
        first[i - 1] === second[j - 1]
          ? dp[i - 1][j - 1] + 1
          : Math.max(dp[i - 1][j], dp[i][j - 1]);
    }
  }

  const result: string[] = [];

  let i = m;
  let j = n;

  while (i > 0 && j > 0) {
    if (first[i - 1] === second[j - 1]) {
      result.push(first[i - 1]);
      i--;
      j--;
    } else if (dp[i - 1][j] >= dp[i][j - 1]) {
      i--;
    } else {
      j--;
    }
  }

  return result.reverse().join("");
}

console.log(
  getLongestCommonSubsequence("ABCBDAB", "BDCABA")
); // One valid LCS: BCBA
```

Multiple valid longest common subsequences may exist. The tie-breaking rule determines which one is returned.

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\), including the DP table.

# 🗁 Example: Edit Distance

Edit Distance, also known as Levenshtein Distance, measures the minimum number of single-character operations required to transform one string into another.

The allowed operations are:

* Insert a character.
* Delete a character.
* Replace a character.

Define:

\[
DP[i][j] =
\text{minimum operations to transform the first } i
\text{ characters into the first } j \text{ characters}
\]

Base cases:

\[
DP[i][0] = i
\]

\[
DP[0][j] = j
\]

If the current characters match:

\[
DP[i][j] = DP[i-1][j-1]
\]

Otherwise:

\[
DP[i][j] =
1 + \min
\begin{cases}
DP[i-1][j] & \text{delete}\\
DP[i][j-1] & \text{insert}\\
DP[i-1][j-1] & \text{replace}
\end{cases}
\]

Implementation:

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

console.log(editDistance("kitten", "sitting")); // 3
```

**Complexity analysis**

Let `m` and `n` be the string lengths.

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

# 🗁 Example: 0/1 Knapsack Using Two Dimensions

The 0/1 Knapsack problem involves selecting items with weights and values while respecting a maximum capacity.

Each item can be selected at most once.

Define:

\[
DP[i][w] =
\text{maximum value using the first } i
\text{ items with capacity } w
\]

For each item, choose between:

**Skip the item**

\[
DP[i-1][w]
\]

**Take the item**

\[
value[i-1] + DP[i-1][w-weight[i-1]]
\]

The take transition is valid only when the item fits.

Therefore:

\[
DP[i][w] =
\max
\begin{cases}
DP[i-1][w]\\
value[i-1] + DP[i-1][w-weight[i-1]]
\end{cases}
\]

Base cases:

\[
DP[0][w] = 0
\]

\[
DP[i][0] = 0
\]

Implementation:

```typescript
function knapsack01(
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

  const n = weights.length;

  const dp: number[][] = Array.from(
    { length: n + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= n; i++) {
    const weight = weights[i - 1];
    const value = values[i - 1];

    for (let w = 0; w <= capacity; w++) {
      dp[i][w] = dp[i - 1][w];

      if (weight <= w) {
        dp[i][w] = Math.max(
          dp[i][w],
          value + dp[i - 1][w - weight]
        );
      }
    }
  }

  return dp[n][capacity];
}

console.log(
  knapsack01([2, 1, 3, 2], [12, 10, 20, 15], 5)
); // 37
```

**Complexity analysis**

Let `n` be the number of items and `W` be the capacity.

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

This is pseudo-polynomial time because the complexity depends on the numeric capacity, not just the number of bits needed to represent it.

# 🗁 Example: Longest Common Substring

A common substring must consist of consecutive characters in both strings.

This differs from a subsequence, where characters can be separated by other characters.

Define:

\[
DP[i][j] =
\text{length of the common substring ending at }
first[i-1], second[j-1]
\]

If the characters match:

\[
DP[i][j] = DP[i-1][j-1] + 1
\]

Otherwise:

\[
DP[i][j] = 0
\]

Track the maximum value encountered.

Implementation:

```typescript
function longestCommonSubstring(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  let best = 0;

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
        best = Math.max(best, dp[i][j]);
      }
    }
  }

  return best;
}

console.log(
  longestCommonSubstring("ABABC", "BABCA")
); // 4
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

Unlike LCS, a mismatch resets the current state to zero because a common substring must be contiguous.

# 🗁 Space Optimization in Two-Dimensional DP

Some 2D DP algorithms depend only on the previous row and the current row.

In these cases, the entire table may not be necessary.

For example, the LCS recurrence uses:

* The previous row at the same column.
* The current row at the previous column.
* The previous row at the previous column.

Two arrays can therefore replace the complete matrix.

```typescript
function longestCommonSubsequenceOptimized(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  let previous = new Array<number>(n + 1).fill(0);

  for (let i = 1; i <= m; i++) {
    const current = new Array<number>(n + 1).fill(0);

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

    previous = current;
  }

  return previous[n];
}

console.log(
  longestCommonSubsequenceOptimized("ABCDE", "ACE")
); // 3
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(n)\).

The second string determines the row width. If minimizing memory is important, place the shorter string on the column dimension.

Space optimization may make reconstruction harder because previous states are discarded.

# 🗁 DP Table Evaluation Order

The evaluation order must guarantee that every dependency has already been calculated.

For grid paths, the state depends on the cell above and the cell to the left. Processing rows from top to bottom and columns from left to right satisfies these dependencies.

For LCS, the state depends on:

* The diagonal cell.
* The cell above.
* The cell to the left.

A row-major traversal also satisfies these dependencies.

```mermaid
flowchart TD
    A["Initialize base cases"] --> B["Select a valid evaluation order"]
    B --> C["Read dependency states"]
    C --> D["Calculate current state"]
    D --> E{"More states?"}
    E -->|Yes| C
    E -->|No| F["Return final state"]
```

The dependency graph of a DP problem must be acyclic for a straightforward topological evaluation order to exist.

# 🗁 Common Two-Dimensional DP Patterns

| Pattern | State Meaning | Example |
|---|---|---|
| Grid traversal | Number of ways to reach a cell | Unique Paths |
| Grid optimization | Minimum cost to reach a cell | Minimum Path Sum |
| Sequence comparison | Best result for two prefixes | LCS |
| String transformation | Minimum operations between prefixes | Edit Distance |
| Resource allocation | Best value for item prefix and capacity | 0/1 Knapsack |
| Contiguous matching | Matching length ending at two positions | Longest Common Substring |

# 🗁 Common Mistakes

**Unclear state definition**

Specify exactly what each dimension represents.

**Incorrect dimensions**

If states represent prefixes of strings with lengths `m` and `n`, the table generally requires `(m + 1) × (n + 1)` entries to include empty prefixes.

**Incorrect initialization**

First rows and columns frequently represent important base cases.

**Invalid transition boundaries**

Never access a previous row or column without verifying that its index is valid.

**Wrong evaluation order**

A state must not be calculated before its dependencies.

**Confusing substring and subsequence**

Substrings require contiguous characters. Subsequences preserve relative order but allow gaps.

**Incorrect space optimization**

Do not discard a row if later transitions still require it.

**Numeric overflow or precision loss**

Large path counts and combinatorial results may exceed JavaScript's safe integer range. Use `bigint` when exact integer results are required.

**Ignoring reconstruction requirements**

If the actual path, subsequence, or selected items are required, preserve enough information to recover the solution.

# 🗁 Complexity Analysis

For a typical two-dimensional DP table with `m` rows and `n` columns:

\[
NumberOfStates = O(mn)
\]

If each state requires constant work:

\[
Time = O(mn)
\]

The full table requires:

\[
Space = O(mn)
\]

If only the previous row and current row are needed:

\[
Space = O(n)
\]

If a problem requires arbitrary access to previously calculated states, reducing memory may not be possible without changing the algorithm.

# 🗁 One-Dimensional vs Two-Dimensional DP

| Property | One-Dimensional DP | Two-Dimensional DP |
|---|---|---|
| State representation | `dp[i]` | `dp[i][j]` |
| Number of dimensions | One | Two |
| Typical problems | Sequence and step problems | Grid and two-sequence problems |
| Common recurrence | Previous indices | Previous rows, columns, or diagonals |
| Typical space | \(O(n)\) | \(O(mn)\) |
| Optimization | Fixed number of variables | Rolling arrays |

The number of dimensions is determined by the information required to define a subproblem, not simply by the input's physical shape.

# 🗁 Key Takeaways

* Two-dimensional DP represents a state using two indices.
* Each dimension must have a clearly defined meaning.
* Common applications include grid paths, sequence comparison, string transformation, and knapsack.
* Base cases often occupy the first row and first column.
* Every transition must use valid, previously computed states.
* Evaluation order must respect state dependencies.
* Rolling arrays can reduce memory when only a limited number of previous rows are required.
* Reconstruction requires retaining enough information about earlier decisions.
* Complexity usually depends on the number of DP states and the work performed per state.

# 🗁 Practice Exercises

1. Implement unique paths in an `m × n` grid.
2. Count paths when obstacles are present.
3. Calculate the minimum path sum in a grid.
4. Reconstruct one minimum-cost grid path.
5. Find the longest common subsequence of two strings.
6. Reconstruct an actual longest common subsequence.
7. Implement edit distance between two strings.
8. Find the longest common substring.
9. Implement 0/1 knapsack using a two-dimensional DP table.
10. Reconstruct the selected items from a knapsack solution.
11. Optimize LCS space using rolling arrays.
12. Explain the difference between substring, subsequence, and subarray.
13. Analyze the dependencies of a 2D DP recurrence and determine a valid evaluation order.

For each exercise, define the state, write the recurrence, establish base cases, explain the evaluation order, and analyze time and auxiliary space complexity.
