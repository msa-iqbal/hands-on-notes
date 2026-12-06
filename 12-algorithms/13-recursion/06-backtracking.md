# Backtracking

**Backtracking** is an algorithmic problem-solving technique that explores possible solutions by making a sequence of choices, checking whether those choices can lead to a valid solution, and undoing choices when a path cannot produce a useful result.

It is commonly implemented using recursion because recursive calls naturally represent decisions and exploration paths.

Backtracking is particularly useful for problems involving:

* Generating permutations and combinations.
* Solving Sudoku and other constraint puzzles.
* Finding paths through mazes.
* N-Queens and other placement problems.
* Subset generation.
* Constraint satisfaction.
* Searching through decision trees.

The central idea is simple:

1. Make a choice.
2. Explore the consequences.
3. Undo the choice.
4. Try another possibility.

# 🗁 Understanding Backtracking

Suppose we want to generate all possible arrangements of three distinct numbers:

```text
[1, 2, 3]
```

We can select one number at a time and recursively construct a partial arrangement.

For example:

```text
[1]
[1, 2]
[1, 2, 3]
```

After completing `[1, 2, 3]`, we undo the last choice and explore another possibility:

```text
[1, 3]
[1, 3, 2]
```

We continue until every valid arrangement has been generated.

```mermaid
flowchart TD
    A["Start: []"] --> B["Choose 1"]
    A --> C["Choose 2"]
    A --> D["Choose 3"]
    B --> E["Choose 2"]
    B --> F["Choose 3"]
    E --> G["[1, 2, 3]"]
    F --> H["[1, 3, 2]"]
    C --> I["Choose 1"]
    C --> J["Choose 3"]
    I --> K["[2, 1, 3]"]
    J --> L["[2, 3, 1]"]
    D --> M["Choose 1"]
    D --> N["Choose 2"]
    M --> O["[3, 1, 2]"]
    N --> P["[3, 2, 1]"]
```

Each path represents one sequence of decisions.

# 🗁 The Backtracking Algorithm Pattern

A typical backtracking algorithm contains four important operations:

* **Choose:** Select a candidate decision.
* **Explore:** Recursively investigate the state resulting from that decision.
* **Undo:** Restore the previous state.
* **Prune:** Skip a candidate when it cannot lead to a valid solution.

A general recursive structure looks like this:

```typescript
function backtrack(state: State): void {
  if (isComplete(state)) {
    recordSolution(state);
    return;
  }

  for (const candidate of getCandidates(state)) {
    if (!isValid(state, candidate)) {
      continue;
    }

    applyChoice(state, candidate);

    backtrack(state);

    undoChoice(state, candidate);
  }
}
```

The `State` type and helper functions depend on the problem.

The important feature is that the algorithm restores the state after exploring each candidate.

# 🗁 Choose, Explore, Undo

The choose-explore-undo pattern is the foundation of backtracking.

### 🖆 Choose

Select a candidate and modify the current state.

For example, add a number to a partial permutation.

```typescript
path.push(candidate);
```

### 🖆 Explore

Recursively continue constructing a solution.

```typescript
backtrack();
```

### 🖆 Undo

Remove the previously selected candidate to restore the state.

```typescript
path.pop();
```

The complete pattern is:

```typescript
path.push(candidate);

backtrack();

path.pop();
```

The undo operation is essential when multiple branches share the same mutable state.

# 🗁 Backtracking with Permutations

A permutation is an arrangement of elements in which order matters.

For an array containing three distinct elements:

```text
[1, 2, 3]
```

The possible permutations are:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

### 🖆 TypeScript Implementation

```typescript
function permutations(values: number[]): number[][] {
  const result: number[][] = [];
  const path: number[] = [];
  const used = new Array<boolean>(values.length).fill(false);

  function backtrack(): void {
    if (path.length === values.length) {
      result.push([...path]);
      return;
    }

    for (let i = 0; i < values.length; i++) {
      if (used[i]) {
        continue;
      }

      used[i] = true;
      path.push(values[i]);

      backtrack();

      path.pop();
      used[i] = false;
    }
  }

  backtrack();

  return result;
}

console.log(permutations([1, 2, 3]));
```

### 🖆 How It Works

The algorithm maintains:

* `path`: The current partial permutation.
* `used`: Tracks which input positions have already been selected.
* `result`: Stores completed permutations.

When the path contains all input elements, a copy is added to the result.

After exploring a candidate, the algorithm removes it and marks its position as unused.

Copying the path is important because the algorithm continues modifying the original array.

### 🖆 Complexity Analysis

For `n` distinct elements:

* Number of permutations: \(n!\).
* Time complexity: O(n × n!).
* Auxiliary space excluding results: O(n).
* Output space: O(n × n!).

The O(n) work per permutation accounts for copying each completed path. The search tree also contains partial permutations, but the total number of nodes is O(n!).

# 🗁 Backtracking with Combinations

A combination selects elements without considering their order.

For example, choosing two elements from:

```text
[1, 2, 3]
```

Produces:

```text
[1, 2]
[1, 3]
[2, 3]
```

Unlike permutations, `[1, 2]` and `[2, 1]` represent the same combination.

### 🖆 TypeScript Implementation

```typescript
function combinations(
  values: number[],
  k: number
): number[][] {
  if (!Number.isInteger(k) || k < 0 || k > values.length) {
    return [];
  }

  const result: number[][] = [];
  const path: number[] = [];

  function backtrack(start: number): void {
    if (path.length === k) {
      result.push([...path]);
      return;
    }

    const remaining = k - path.length;
    const lastStart = values.length - remaining;

    for (let i = start; i <= lastStart; i++) {
      path.push(values[i]);

      backtrack(i + 1);

      path.pop();
    }
  }

  backtrack(0);

  return result;
}

console.log(combinations([1, 2, 3, 4], 2));
// [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
```

### 🖆 Why the Start Index Matters

The recursive call uses:

```typescript
backtrack(i + 1);
```

This ensures that subsequent selections come from positions after the current selection.

It prevents duplicate combinations and ensures that each combination is generated in increasing index order.

### 🖆 Complexity Analysis

For choosing `k` elements from `n` elements:

\[
\binom{n}{k}=\frac{n!}{k!(n-k)!}
\]

The algorithm produces:

\[
O\left(k\binom{n}{k}\right)
\]

time when copying each completed combination.

The auxiliary recursion and path space is O(k), excluding the output.

# 🗁 Backtracking with Subsets

A subset contains any selection of elements, including the empty subset and the complete set.

For:

```text
[1, 2, 3]
```

The subsets are:

```text
[]
[1]
[2]
[3]
[1, 2]
[1, 3]
[2, 3]
[1, 2, 3]
```

Every element creates two possibilities:

* Include the element.
* Exclude the element.

### 🖆 TypeScript Implementation

```typescript
function subsets(values: number[]): number[][] {
  const result: number[][] = [];
  const path: number[] = [];

  function backtrack(index: number): void {
    if (index === values.length) {
      result.push([...path]);
      return;
    }

    // Include the current element.
    path.push(values[index]);
    backtrack(index + 1);

    // Undo the inclusion.
    path.pop();

    // Exclude the current element.
    backtrack(index + 1);
  }

  backtrack(0);

  return result;
}

console.log(subsets([1, 2, 3]));
```

### 🖆 Decision Tree

```mermaid
flowchart TD
    A["Index 0"] --> B["Include 1"]
    A --> C["Exclude 1"]
    B --> D["Include 2"]
    B --> E["Exclude 2"]
    C --> F["Include 2"]
    C --> G["Exclude 2"]
    D --> H["Include 3 / Exclude 3"]
    E --> I["Include 3 / Exclude 3"]
    F --> J["Include 3 / Exclude 3"]
    G --> K["Include 3 / Exclude 3"]
```

Each level makes a binary decision.

### 🖆 Complexity Analysis

For `n` elements:

* Number of subsets: \(2^n\).
* Time complexity including output copying: O(n × 2ⁿ).
* Auxiliary recursion and path space: O(n).
* Output space: O(n × 2ⁿ).

# 🗁 Backtracking with Constraint Checking

Some problems require finding solutions that satisfy multiple constraints.

Instead of generating every possible result and validating it afterward, backtracking checks constraints during construction.

This allows invalid branches to be abandoned early.

### 🖆 Validity Checking

Consider a problem that constructs a sequence without repeating elements.

```typescript
function canChoose(
  path: number[],
  candidate: number
): boolean {
  return !path.includes(candidate);
}
```

The candidate is accepted only if it has not already been selected.

For larger inputs, a `Set` can provide more efficient membership checking.

```typescript
const used = new Set<number>();

if (!used.has(candidate)) {
  used.add(candidate);
}
```

The validity condition depends on the problem's constraints.

# 🗁 Backtracking with the N-Queens Problem

The N-Queens problem asks us to place `N` queens on an `N × N` chessboard so that no two queens attack each other.

A queen can attack along:

* The same row.
* The same column.
* Either diagonal.

A common approach places exactly one queen in each row.

Because each row receives one queen, row conflicts are automatically avoided. The algorithm only needs to check columns and diagonals.

### 🖆 TypeScript Implementation

```typescript
function solveNQueens(n: number): string[][] {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const result: string[][] = [];

  const board = Array.from(
    { length: n },
    () => new Array<string>(n).fill(".")
  );

  const columns = new Set<number>();
  const descendingDiagonals = new Set<number>();
  const ascendingDiagonals = new Set<number>();

  function backtrack(row: number): void {
    if (row === n) {
      result.push(board.map(line => line.join("")));
      return;
    }

    for (let col = 0; col < n; col++) {
      const descending = row - col;
      const ascending = row + col;

      if (
        columns.has(col) ||
        descendingDiagonals.has(descending) ||
        ascendingDiagonals.has(ascending)
      ) {
        continue;
      }

      board[row][col] = "Q";

      columns.add(col);
      descendingDiagonals.add(descending);
      ascendingDiagonals.add(ascending);

      backtrack(row + 1);

      board[row][col] = ".";

      columns.delete(col);
      descendingDiagonals.delete(descending);
      ascendingDiagonals.delete(ascending);
    }
  }

  backtrack(0);

  return result;
}

console.log(solveNQueens(4));
```

One possible solution is:

```text
.Q..
...Q
Q...
..Q.
```

### 🖆 Diagonal Identification

For a cell at row `r` and column `c`:

* The descending diagonal is identified by `r - c`.
* The ascending diagonal is identified by `r + c`.

Two positions share a diagonal when their corresponding diagonal identifiers match.

The sets allow the algorithm to check whether a queen can be placed without scanning the entire board.

### 🖆 Complexity Analysis

The search considers possible column placements across rows.

A simple upper bound on the search work is O(N!), because each row chooses from a progressively smaller set of columns.

The diagonal constraints prune invalid branches.

The actual number of explored states depends on the constraints and input size.

The board and tracking sets require O(N²) space for the board and O(N) additional tracking space. The recursion depth is O(N). Storing all solutions can require substantially more memory.

# 🗁 Backtracking with Maze Problems

A maze can be represented as a two-dimensional grid.

For example:

* `0` represents an open cell.
* `1` represents a blocked cell.

The objective is to find a path from a starting cell to a destination.

### 🖆 TypeScript Implementation

```typescript
type Position = {
  row: number;
  col: number;
};

function findMazePath(
  maze: number[][]
): Position[] | null {
  const rows = maze.length;

  if (rows === 0) {
    return null;
  }

  const cols = maze[0].length;

  if (
    cols === 0 ||
    maze.some(row => row.length !== cols)
  ) {
    return null;
  }

  const visited = Array.from(
    { length: rows },
    () => new Array<boolean>(cols).fill(false)
  );

  const path: Position[] = [];

  const directions = [
    [0, 1],
    [1, 0],
    [0, -1],
    [-1, 0]
  ] as const;

  function backtrack(row: number, col: number): boolean {
    if (
      row < 0 ||
      row >= rows ||
      col < 0 ||
      col >= cols ||
      maze[row][col] === 1 ||
      visited[row][col]
    ) {
      return false;
    }

    visited[row][col] = true;
    path.push({ row, col });

    if (row === rows - 1 && col === cols - 1) {
      return true;
    }

    for (const [rowOffset, colOffset] of directions) {
      if (
        backtrack(
          row + rowOffset,
          col + colOffset
        )
      ) {
        return true;
      }
    }

    path.pop();
    return false;
  }

  return backtrack(0, 0) ? path : null;
}

const maze = [
  [0, 0, 1, 0],
  [1, 0, 1, 0],
  [0, 0, 0, 0],
  [1, 1, 1, 0]
];

console.log(findMazePath(maze));
```

### 🖆 Why Visited Cells Matter

Without a visited structure, the algorithm could repeatedly move between neighboring cells.

For example:

```text
A → B → A → B → ...
```

Marking cells as visited prevents revisiting them.

In this implementation, a visited cell remains marked after a failed branch. This is valid because the algorithm searches for one path in a static grid where revisiting a cell cannot create a new simple path to the destination.

The implementation returns the first path it finds rather than all possible paths.

### 🖆 Complexity Analysis

For a grid containing `R × C` cells:

* Time complexity: O(R × C) because each cell is visited at most once.
* Visited matrix space: O(R × C).
* Path storage: O(R × C).
* Maximum recursion depth: O(R × C).

The recursive implementation can exceed the runtime's call stack capacity for very large grids. An iterative DFS using an explicit stack is a suitable alternative.

# 🗁 Backtracking and Pruning

**Pruning** means rejecting a partial solution before exploring all of its descendants.

It improves efficiency by avoiding branches that cannot produce valid solutions.

### 🖆 Constraint-Based Pruning

In N-Queens, a candidate position is rejected if its column or diagonal is already occupied.

```typescript
if (
  columns.has(col) ||
  descendingDiagonals.has(row - col) ||
  ascendingDiagonals.has(row + col)
) {
  continue;
}
```

The algorithm does not explore the recursive branch for an invalid placement.

### 🖆 Bound-Based Pruning

Consider generating combinations whose elements must not exceed a target sum.

If all values are positive and the current sum is already greater than the target, adding more values cannot make the sum valid.

```typescript
function findTargetCombinations(
  values: number[],
  target: number
): number[][] {
  if (values.some(value => value <= 0)) {
    throw new Error("All values must be positive");
  }

  const result: number[][] = [];
  const path: number[] = [];

  function backtrack(
    start: number,
    currentSum: number
  ): void {
    if (currentSum === target) {
      result.push([...path]);
      return;
    }

    if (currentSum > target) {
      return;
    }

    for (let i = start; i < values.length; i++) {
      const nextSum = currentSum + values[i];

      if (nextSum > target) {
        continue;
      }

      path.push(values[i]);

      backtrack(i + 1, nextSum);

      path.pop();
    }
  }

  backtrack(0, 0);

  return result;
}

console.log(findTargetCombinations([2, 3, 5, 7], 10));
```

This example assumes positive values and selects each input position at most once.

Sorting the input first can make the pruning more effective because, once a candidate exceeds the target, every subsequent candidate will also exceed it.

### 🖆 Pruning Requirements

A pruning condition must be logically safe.

It should reject a branch only when that branch cannot produce a valid solution.

Incorrect pruning can eliminate valid answers and make an algorithm incomplete.

# 🗁 Backtracking Versus Brute Force

Backtracking and brute force both explore possible candidates, but they differ in how they manage the search.

| Characteristic | Brute force | Backtracking |
|---|---|---|
| Candidate exploration | Often generates complete candidates | Builds candidates incrementally |
| Constraint checking | May happen after generation | Can happen during construction |
| Invalid branches | Often fully generated | Rejected early when possible |
| Search space | May explore many unnecessary states | Can reduce exploration through pruning |
| Implementation | Often straightforward | Requires state management and undo operations |

Backtracking is still a form of systematic search. It does not guarantee polynomial-time execution.

Many backtracking problems have exponential or factorial worst-case complexity.

# 🗁 Backtracking Versus Dynamic Programming

Backtracking and dynamic programming solve different structural problems, although they can sometimes be combined.

| Characteristic | Backtracking | Dynamic programming |
|---|---|---|
| Main strategy | Explore choices | Reuse subproblem results |
| State | Current partial solution | Subproblem state |
| Repeated work | May occur | Avoided through memoization or tabulation |
| Main optimization | Pruning | Reuse of computed results |
| Typical applications | Permutations, puzzles, constraints | Knapsack, sequence optimization, path counting |

Backtracking is especially appropriate when the objective is to enumerate or search possible solutions.

Dynamic programming is especially appropriate when overlapping subproblems and optimal substructure allow previous results to be reused.

Some problems benefit from both techniques, such as constraint searches with memoized states.

# 🗁 Common Backtracking Mistakes

### 🖆 Forgetting to Undo a Choice

```typescript
path.push(candidate);
backtrack();
// Missing path.pop()
```

The state remains modified when another branch begins.

This can cause incorrect results and duplicated elements.

### 🖆 Storing Mutable State Directly

```typescript
result.push(path);
```

The result stores a reference to the same array that the algorithm continues modifying.

Use a copy:

```typescript
result.push([...path]);
```

### 🖆 Incorrect State Restoration

Every state modification must have a corresponding restoration operation.

If an algorithm marks a column as occupied, it must release that column after exploring the branch.

### 🖆 Incorrect Candidate Boundaries

A loop may skip valid candidates or generate duplicate results if its starting index and stopping condition are incorrect.

For combinations, using the next index ensures that previously selected positions are not selected again.

### 🖆 Missing Constraint Validation

A recursive algorithm may reach a complete state that violates the problem's rules.

Check constraints during candidate selection or validate the completed state before accepting it.

### 🖆 Unsafe Pruning

A branch should not be rejected based on assumptions that are not guaranteed by the problem.

For example, pruning based on an increasing sum is safe only when remaining choices cannot decrease that sum.

### 🖆 Ignoring Recursion Depth

Backtracking can create deep recursive call chains.

For large search spaces, consider iterative search with an explicit stack or another algorithmic strategy.

# 🗁 Backtracking Design Checklist

Before implementing a backtracking algorithm, identify:

* What constitutes a complete solution?
* What choices are available at each state?
* Which constraints make a candidate invalid?
* How is the current state represented?
* What state changes when a candidate is selected?
* How will the state be restored?
* Which branches can be safely pruned?
* Should the algorithm find one solution or all solutions?
* Can duplicate solutions occur?
* What are the worst-case time and space complexities?

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Generate all subsets of an array.
* Generate all permutations of distinct numbers.
* Generate combinations of size `k`.
* Find all possible binary strings of length `n`.
* Generate all valid parentheses combinations for `n` pairs.

### 🖆 Intermediate Exercises

* Solve the N-Queens problem.
* Find a path through a maze.
* Generate combinations that sum to a target.
* Search for a word in a character grid.
* Generate all unique permutations when input elements contain duplicates.

### 🖆 Advanced Exercises

* Implement a Sudoku solver.
* Solve the Knight's Tour problem.
* Generate all Hamiltonian paths in a graph.
* Solve a constraint-satisfaction problem using backtracking.
* Implement branch-and-bound for an optimization problem.
* Compare an unpruned search with a constraint-pruned implementation.

# 🗁 Key Takeaways

* Backtracking explores possible solutions through a sequence of decisions.
* It uses recursion to explore each decision path.
* The choose-explore-undo pattern maintains the correct search state.
* Constraint checking rejects invalid candidates.
* Pruning avoids exploring branches that cannot produce valid solutions.
* Backtracking is commonly used for permutations, combinations, subsets, puzzles, and pathfinding.
* Worst-case complexity is frequently exponential or factorial.
* Correct state restoration and safe pruning are essential for correctness.
* For very deep searches, an explicit stack can replace recursive calls.
