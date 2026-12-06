# Backtracking

Backtracking is an algorithmic problem-solving technique that explores possible solutions by making a sequence of decisions and abandoning a path as soon as it becomes clear that the path cannot produce a valid solution.

It is commonly used for problems involving:

* Generating permutations and combinations.
* Finding subsets of a collection.
* Solving Sudoku and other constraint puzzles.
* Finding paths through grids and mazes.
* Graph coloring.
* N-Queens.
* Word search.
* Constraint satisfaction.
* Exploring decision trees.

Backtracking is closely related to recursion and Depth-First Search (DFS). It usually explores one candidate path completely before returning to explore another.

The central idea is:

1. Choose a possible decision.
2. Apply the decision.
3. Check whether the partial solution remains valid.
4. Continue exploring if it is valid.
5. Undo the decision when returning.
6. Try another possibility.

### 🖆 Backtracking vs Brute Force

Brute force explores possible candidates and checks whether they satisfy the problem requirements.

Backtracking improves this process by stopping exploration early when a partial candidate cannot lead to a valid solution.

| Characteristic | Brute Force | Backtracking |
|---|---|---|
| Search strategy | Enumerates candidates | Explores decision paths |
| Invalid partial paths | May continue generating them | Prunes them early |
| State management | Depends on implementation | Usually maintains mutable or immutable state |
| Search space | May explore every candidate | Avoids provably invalid branches |
| Worst-case complexity | Often exponential | Often exponential |
| Typical applications | Exhaustive search | Constraint-based search |

Backtracking does not guarantee polynomial complexity. Its effectiveness depends on how much of the search tree can be pruned.

### 🖆 Backtracking Search Tree

A search tree represents the decisions made while constructing a solution.

For example, consider generating all subsets of:

```typescript
const numbers = [1, 2, 3];
```

At each position, there are two choices:

* Include the current element.
* Exclude the current element.

```mermaid
flowchart TD
    A["[]"] --> B["[1]"]
    A --> C["[]"]
    B --> D["[1, 2]"]
    B --> E["[1]"]
    C --> F["[2]"]
    C --> G["[]"]
    D --> H["[1, 2, 3]"]
    D --> I["[1, 2]"]
    E --> J["[1, 3]"]
    E --> K["[1]"]
    F --> L["[2, 3]"]
    F --> M["[2]"]
    G --> N["[3]"]
    G --> O["[]"]
```

Each root-to-leaf path represents one possible subset.

The search tree contains \(2^n\) leaves for a collection of `n` elements.

# 🗁 Backtracking Fundamentals

### 🖆 The Decision Process

A backtracking algorithm generally follows a reusable structure:

```typescript
function backtrack(state: unknown): void {
  if (isComplete(state)) {
    recordSolution(state);
    return;
  }

  for (const choice of getChoices(state)) {
    if (!isValid(choice, state)) {
      continue;
    }

    applyChoice(choice, state);

    backtrack(state);

    undoChoice(choice, state);
  }
}
```

This is a conceptual template rather than a directly executable implementation because its helper functions depend on the problem.

The important operations are:

| Operation | Purpose |
|---|---|
| State | Represents the current partial solution |
| Choices | Lists possible next decisions |
| Constraint check | Rejects invalid decisions |
| Apply | Adds a decision to the state |
| Recurse | Explores the next decision level |
| Undo | Restores the previous state |
| Record | Saves a completed solution |

### 🖆 Base Case

The base case determines when the current partial solution is complete.

For example, when generating permutations of `n` elements, a complete permutation contains exactly `n` elements.

```typescript
if (path.length === numbers.length) {
  results.push([...path]);
  return;
}
```

The copied array is important because the algorithm will continue modifying the original `path`.

### 🖆 Choice Exploration

A choice represents one possible decision at the current stage.

For a permutation problem, choices are the elements that have not already been used.

For a maze problem, choices are valid neighboring cells.

For a Sudoku problem, choices are the digits allowed in the current cell.

### 🖆 Constraint Checking

Constraint checking determines whether a decision can be safely included in the current partial solution.

For example, in N-Queens, a queen cannot share a column or diagonal with an existing queen.

Rejecting invalid choices before recursion reduces unnecessary exploration.

### 🖆 State Restoration

When using mutable state, every applied decision must be undone after its recursive exploration finishes.

This operation is commonly called backtracking.

```typescript
path.push(choice);

backtrack();

path.pop();
```

The `pop()` operation restores the path to its previous state.

Failure to restore mutable state can cause different search branches to interfere with one another.

### 🖆 Backtracking Execution Flow

```mermaid
flowchart TD
    A["Start with initial state"] --> B{"Solution complete?"}
    B -->|Yes| C["Record solution"]
    B -->|No| D["Generate possible choices"]
    D --> E{"More choices?"}
    E -->|No| F["Return to previous state"]
    E -->|Yes| G["Select a choice"]
    G --> H{"Choice valid?"}
    H -->|No| E
    H -->|Yes| I["Apply choice"]
    I --> J["Explore recursively"]
    J --> K["Undo choice"]
    K --> E
    C --> F
```

# 🗁 Backtracking vs Recursion and DFS

### 🖆 Backtracking and Recursion

Recursion is a programming technique in which a function calls itself.

Backtracking is a problem-solving strategy that frequently uses recursion to explore possible decisions.

Not every recursive algorithm is backtracking.

For example, calculating factorial recursively does not involve exploring alternative decisions.

### 🖆 Backtracking and Depth-First Search

Depth-First Search explores one branch of a graph or tree before moving to another branch.

Backtracking often uses DFS to explore a decision tree.

However, backtracking adds problem-specific operations:

* Decision generation.
* Constraint validation.
* State modification.
* State restoration.
* Solution collection.

### 🖆 Important Differences

| Concept | Main responsibility |
|---|---|
| Recursion | Repeated function execution |
| DFS | Deep exploration of graph or tree branches |
| Backtracking | Exploring and pruning candidate solutions |
| Brute force | Exhaustive candidate evaluation |

# 🗁 Generating Subsets

### 🖆 Subset Fundamentals

A subset is any collection of elements selected from an original set.

For:

```typescript
const numbers = [1, 2, 3];
```

The complete subset collection is:

```typescript
[
  [],
  [1],
  [2],
  [3],
  [1, 2],
  [1, 3],
  [2, 3],
  [1, 2, 3]
]
```

A collection containing `n` distinct elements has:

\[
2^n
\]

possible subsets.

### 🖆 Include-or-Exclude Approach

At every position, choose whether to include the current element.

```typescript
function generateSubsets(
  numbers: number[]
): number[][] {
  const results: number[][] = [];
  const path: number[] = [];

  function backtrack(index: number): void {
    if (index === numbers.length) {
      results.push([...path]);
      return;
    }

    // Exclude the current element.
    backtrack(index + 1);

    // Include the current element.
    path.push(numbers[index]);

    backtrack(index + 1);

    // Restore the previous state.
    path.pop();
  }

  backtrack(0);

  return results;
}

console.log(generateSubsets([1, 2, 3]));
```

Complexity:

* Time: O(n × 2ⁿ), including copying each completed subset.
* Auxiliary space: O(n) for the recursion stack and current path, excluding returned results.
* Output space: O(n × 2ⁿ).

### 🖆 Iterative Subset Generation

Subsets can also be generated iteratively.

For every existing subset, create a new subset containing the next element.

```typescript
function generateSubsetsIterative(
  numbers: number[]
): number[][] {
  const results: number[][] = [[]];

  for (const number of numbers) {
    const currentCount = results.length;

    for (let index = 0; index < currentCount; index++) {
      results.push([...results[index], number]);
    }
  }

  return results;
}

console.log(generateSubsetsIterative([1, 2, 3]));
```

Complexity:

* Time: O(n × 2ⁿ).
* Output space: O(n × 2ⁿ).

This approach demonstrates that the same combinatorial search can be implemented without recursion.

# 🗁 Generating Combinations

### 🖆 Combination Fundamentals

A combination selects a specified number of elements without considering their order.

For example, selecting two elements from:

```typescript
const numbers = [1, 2, 3, 4];
```

Produces:

```typescript
[
  [1, 2],
  [1, 3],
  [1, 4],
  [2, 3],
  [2, 4],
  [3, 4]
]
```

The number of combinations is:

\[
C(n,k) = \frac{n!}{k!(n-k)!}
\]

### 🖆 Combination Generation

The starting index prevents selecting the same position multiple times and avoids generating different orderings of the same combination.

```typescript
function generateCombinations(
  numbers: number[],
  k: number
): number[][] {
  if (!Number.isInteger(k) || k < 0) {
    throw new Error("k must be a non-negative integer");
  }

  const results: number[][] = [];
  const path: number[] = [];

  function backtrack(start: number): void {
    if (path.length === k) {
      results.push([...path]);
      return;
    }

    const remaining = k - path.length;
    const lastStart = numbers.length - remaining;

    for (
      let index = start;
      index <= lastStart;
      index++
    ) {
      path.push(numbers[index]);

      backtrack(index + 1);

      path.pop();
    }
  }

  if (k <= numbers.length) {
    backtrack(0);
  }

  return results;
}

console.log(generateCombinations([1, 2, 3, 4], 2));
```

Complexity:

* Time: O(k × C(n,k)) for generating and copying all combinations.
* Auxiliary space: O(k), excluding returned results.
* Output space: O(k × C(n,k)).

### 🖆 Pruning Combinations

The implementation calculates the last valid starting index:

```typescript
const remaining = k - path.length;
const lastStart = numbers.length - remaining;
```

This avoids choosing a starting position when too few elements remain to complete the combination.

Such pruning reduces unnecessary recursive calls.

# 🗁 Generating Permutations

### 🖆 Permutation Fundamentals

A permutation is an arrangement of elements where order matters.

For:

```typescript
const numbers = [1, 2, 3];
```

The permutations are:

```typescript
[
  [1, 2, 3],
  [1, 3, 2],
  [2, 1, 3],
  [2, 3, 1],
  [3, 1, 2],
  [3, 2, 1]
]
```

For `n` distinct elements, the number of permutations is:

\[
n!
\]

### 🖆 Permutation With Used Array

A Boolean array tracks which elements have already been selected.

```typescript
function generatePermutations(
  numbers: number[]
): number[][] {
  const results: number[][] = [];
  const path: number[] = [];
  const used = new Array<boolean>(numbers.length).fill(false);

  function backtrack(): void {
    if (path.length === numbers.length) {
      results.push([...path]);
      return;
    }

    for (let index = 0; index < numbers.length; index++) {
      if (used[index]) {
        continue;
      }

      used[index] = true;
      path.push(numbers[index]);

      backtrack();

      path.pop();
      used[index] = false;
    }
  }

  backtrack();

  return results;
}

console.log(generatePermutations([1, 2, 3]));
```

Complexity:

* Time: O(n × n!) when copying each completed permutation.
* Auxiliary space: O(n) for the current path, used array, and recursion stack.
* Output space: O(n × n!).

### 🖆 Permutations With Duplicate Values

If input elements contain duplicates, ordinary permutation generation may produce duplicate results.

For example:

```typescript
[1, 1, 2]
```

Sorting the input and skipping equivalent unused choices at the same decision depth prevents duplicate permutations.

```typescript
function uniquePermutations(
  numbers: number[]
): number[][] {
  const sorted = [...numbers].sort((a, b) => a - b);

  const results: number[][] = [];
  const path: number[] = [];
  const used = new Array<boolean>(sorted.length).fill(false);

  function backtrack(): void {
    if (path.length === sorted.length) {
      results.push([...path]);
      return;
    }

    for (let index = 0; index < sorted.length; index++) {
      if (used[index]) {
        continue;
      }

      if (
        index > 0 &&
        sorted[index] === sorted[index - 1] &&
        !used[index - 1]
      ) {
        continue;
      }

      used[index] = true;
      path.push(sorted[index]);

      backtrack();

      path.pop();
      used[index] = false;
    }
  }

  backtrack();

  return results;
}

console.log(uniquePermutations([1, 1, 2]));
```

The condition:

```typescript
!used[index - 1]
```

ensures that equal elements are selected in a consistent order at the current decision depth.

Complexity:

* Sorting: O(n log n).
* Search and output: O(n × U), where `U` is the number of unique permutations.
* Auxiliary space: O(n), excluding output.

# 🗁 Constraint-Based Backtracking

### 🖆 Constraint Satisfaction Problems

A constraint satisfaction problem consists of:

* Variables that need values.
* Domains containing possible values.
* Constraints that restrict valid combinations.

Backtracking assigns values to variables and rejects assignments that violate constraints.

Examples include:

* Sudoku.
* N-Queens.
* Graph coloring.
* Crossword puzzles.
* Scheduling.
* Resource allocation.

The main optimization is to detect invalid partial assignments before exploring their descendants.

### 🖆 N-Queens Problem

The N-Queens problem places `n` queens on an `n × n` chessboard so that no two queens attack one another.

A queen attacks another queen when they share:

* The same row.
* The same column.
* The same diagonal.

A convenient representation stores one column position per row.

```typescript
function solveNQueens(n: number): number[][] {
  if (!Number.isInteger(n) || n < 1) {
    throw new Error("n must be a positive integer");
  }

  const results: number[][] = [];
  const positions: number[] = [];

  const usedColumns = new Set<number>();
  const usedDescendingDiagonals = new Set<number>();
  const usedAscendingDiagonals = new Set<number>();

  function backtrack(row: number): void {
    if (row === n) {
      results.push([...positions]);
      return;
    }

    for (let column = 0; column < n; column++) {
      const descending = row - column;
      const ascending = row + column;

      if (
        usedColumns.has(column) ||
        usedDescendingDiagonals.has(descending) ||
        usedAscendingDiagonals.has(ascending)
      ) {
        continue;
      }

      positions.push(column);
      usedColumns.add(column);
      usedDescendingDiagonals.add(descending);
      usedAscendingDiagonals.add(ascending);

      backtrack(row + 1);

      positions.pop();
      usedColumns.delete(column);
      usedDescendingDiagonals.delete(descending);
      usedAscendingDiagonals.delete(ascending);
    }
  }

  backtrack(0);

  return results;
}

console.log(solveNQueens(4));
// [
//   [1, 3, 0, 2],
//   [2, 0, 3, 1]
// ]
```

The diagonal identifiers work because:

* Cells on the same descending diagonal have equal `row - column`.
* Cells on the same ascending diagonal have equal `row + column`.

Complexity:

* Worst-case time: O(n!), as there are at most `n!` ways to assign distinct columns across rows, with additional constraint checks.
* Auxiliary space: O(n), excluding returned solutions.
* Output space depends on the number of valid arrangements.

The pruning sets allow constant-time average constraint checks.

### 🖆 Sudoku Solver

Sudoku uses a 9 × 9 grid.

Each row, column, and 3 × 3 box must contain digits from `1` through `9` without repetition.

A backtracking solver can:

1. Find an empty cell.
2. Try digits from `1` to `9`.
3. Check row, column, and box constraints.
4. Place a valid digit.
5. Recursively solve the remaining cells.
6. Remove the digit if the branch fails.

```typescript
type SudokuBoard = number[][];

function solveSudoku(board: SudokuBoard): boolean {
  if (
    board.length !== 9 ||
    board.some((row) => row.length !== 9) ||
    board.some((row) =>
      row.some(
        (value) =>
          !Number.isInteger(value) ||
          value < 0 ||
          value > 9
      )
    )
  ) {
    throw new Error("Invalid Sudoku board");
  }

  function isValid(
    row: number,
    column: number,
    value: number
  ): boolean {
    for (let index = 0; index < 9; index++) {
      if (
        board[row][index] === value ||
        board[index][column] === value
      ) {
        return false;
      }
    }

    const boxRow = Math.floor(row / 3) * 3;
    const boxColumn = Math.floor(column / 3) * 3;

    for (let r = boxRow; r < boxRow + 3; r++) {
      for (
        let c = boxColumn;
        c < boxColumn + 3;
        c++
      ) {
        if (board[r][c] === value) {
          return false;
        }
      }
    }

    return true;
  }

  function backtrack(): boolean {
    let emptyRow = -1;
    let emptyColumn = -1;

    for (let row = 0; row < 9; row++) {
      for (let column = 0; column < 9; column++) {
        if (board[row][column] === 0) {
          emptyRow = row;
          emptyColumn = column;
          break;
        }
      }

      if (emptyRow !== -1) {
        break;
      }
    }

    if (emptyRow === -1) {
      return true;
    }

    for (let value = 1; value <= 9; value++) {
      if (!isValid(emptyRow, emptyColumn, value)) {
        continue;
      }

      board[emptyRow][emptyColumn] = value;

      if (backtrack()) {
        return true;
      }

      board[emptyRow][emptyColumn] = 0;
    }

    return false;
  }

  return backtrack();
}

const board: SudokuBoard = [
  [5, 3, 0, 0, 7, 0, 0, 0, 0],
  [6, 0, 0, 1, 9, 5, 0, 0, 0],
  [0, 9, 8, 0, 0, 0, 0, 6, 0],
  [8, 0, 0, 0, 6, 0, 0, 0, 3],
  [4, 0, 0, 8, 0, 3, 0, 0, 1],
  [7, 0, 0, 0, 2, 0, 0, 0, 6],
  [0, 6, 0, 0, 0, 0, 2, 8, 0],
  [0, 0, 0, 4, 1, 9, 0, 0, 5],
  [0, 0, 0, 0, 8, 0, 0, 7, 9]
];

console.log(solveSudoku(board));
```

The solver modifies the provided board in place.

The implementation assumes that the initial nonzero values do not violate Sudoku constraints. It searches for a solution but does not independently validate all initial clues before starting.

For a standard 9 × 9 Sudoku, the search space is finite but can be very large in difficult cases.

An optimization is to select the empty cell with the fewest legal candidate digits. This is called the Minimum Remaining Values heuristic.

# 🗁 Grid and Maze Backtracking

### 🖆 Maze Path Finding

A maze can be represented as a two-dimensional grid.

For example:

* `0` represents an open cell.
* `1` represents a blocked cell.

The algorithm searches for a path from the starting cell to the destination.

```typescript
type Position = {
  row: number;
  column: number;
};

function findMazePath(
  maze: number[][],
  start: Position,
  destination: Position
): Position[] | null {
  const rows = maze.length;
  const columns = maze[0]?.length ?? 0;

  if (
    rows === 0 ||
    columns === 0 ||
    maze.some((row) => row.length !== columns)
  ) {
    throw new Error("Maze must be a non-empty rectangular grid");
  }

  function isOpen(row: number, column: number): boolean {
    return (
      row >= 0 &&
      row < rows &&
      column >= 0 &&
      column < columns &&
      maze[row][column] === 0
    );
  }

  if (
    !isOpen(start.row, start.column) ||
    !isOpen(destination.row, destination.column)
  ) {
    return null;
  }

  const visited = Array.from(
    { length: rows },
    () => new Array<boolean>(columns).fill(false)
  );

  const path: Position[] = [];

  const directions = [
    [0, 1],
    [1, 0],
    [0, -1],
    [-1, 0]
  ];

  function backtrack(
    row: number,
    column: number
  ): boolean {
    if (!isOpen(row, column) || visited[row][column]) {
      return false;
    }

    visited[row][column] = true;
    path.push({ row, column });

    if (
      row === destination.row &&
      column === destination.column
    ) {
      return true;
    }

    for (const [rowOffset, columnOffset] of directions) {
      if (
        backtrack(
          row + rowOffset,
          column + columnOffset
        )
      ) {
        return true;
      }
    }

    path.pop();
    return false;
  }

  return backtrack(start.row, start.column)
    ? path
    : null;
}

const maze = [
  [0, 0, 1, 0],
  [1, 0, 1, 0],
  [0, 0, 0, 0],
  [0, 1, 1, 0]
];

console.log(
  findMazePath(
    maze,
    { row: 0, column: 0 },
    { row: 3, column: 3 }
  )
);
```

The `visited` matrix prevents cycles.

The algorithm returns one valid path if one exists. It does not enumerate every possible path.

Complexity:

* Time: O(R × C) for this implementation because each cell is visited at most once.
* Auxiliary space: O(R × C) for the visited matrix, with additional path storage and recursion depth.
* Maximum recursion depth: O(R × C).

Although this implementation uses backtracking-style path construction, the visited set ensures each cell is explored at most once. It therefore behaves like DFS for reachability and one-path discovery.

For very large grids, an iterative DFS or BFS avoids recursion call-stack limitations.

### 🖆 Word Search

Word Search determines whether a word can be formed by adjacent cells in a character grid.

A cell cannot be reused within the same word path.

```typescript
function wordExists(
  board: string[][],
  word: string
): boolean {
  if (word.length === 0) {
    return true;
  }

  const rows = board.length;
  const columns = board[0]?.length ?? 0;

  if (
    rows === 0 ||
    columns === 0 ||
    board.some((row) => row.length !== columns)
  ) {
    return false;
  }

  if (word.length > rows * columns) {
    return false;
  }

  const visited = Array.from(
    { length: rows },
    () => new Array<boolean>(columns).fill(false)
  );

  const directions = [
    [0, 1],
    [1, 0],
    [0, -1],
    [-1, 0]
  ];

  function backtrack(
    row: number,
    column: number,
    index: number
  ): boolean {
    if (
      row < 0 ||
      row >= rows ||
      column < 0 ||
      column >= columns ||
      visited[row][column] ||
      board[row][column] !== word[index]
    ) {
      return false;
    }

    if (index === word.length - 1) {
      return true;
    }

    visited[row][column] = true;

    for (const [rowOffset, columnOffset] of directions) {
      if (
        backtrack(
          row + rowOffset,
          column + columnOffset,
          index + 1
        )
      ) {
        visited[row][column] = false;
        return true;
      }
    }

    visited[row][column] = false;

    return false;
  }

  for (let row = 0; row < rows; row++) {
    for (let column = 0; column < columns; column++) {
      if (backtrack(row, column, 0)) {
        return true;
      }
    }
  }

  return false;
}

const board = [
  ["A", "B", "C", "E"],
  ["S", "F", "C", "S"],
  ["A", "D", "E", "E"]
];

console.log(wordExists(board, "ABCCED"));
// true
```

The visited cell is restored when a recursive branch finishes, including when a successful path is found.

Complexity:

* Time: O(R × C × 4 × 3^(L-1)) as a loose upper bound, where `L` is the word length.
* Auxiliary space: O(R × C + L), including the visited matrix and recursion stack.

The first move can start from any cell. After the first move, there are at most three new directions because the previous cell cannot be revisited.

# 🗁 Graph Backtracking

### 🖆 Simple Path Enumeration

A simple path is a path that does not visit the same vertex more than once.

Backtracking can enumerate all simple paths between two vertices in a graph.

```typescript
function allSimplePaths(
  graph: Map<string, string[]>,
  source: string,
  destination: string
): string[][] {
  const results: string[][] = [];
  const path: string[] = [];
  const visited = new Set<string>();

  function backtrack(vertex: string): void {
    visited.add(vertex);
    path.push(vertex);

    if (vertex === destination) {
      results.push([...path]);
    } else {
      for (const neighbor of graph.get(vertex) ?? []) {
        if (!visited.has(neighbor)) {
          backtrack(neighbor);
        }
      }
    }

    path.pop();
    visited.delete(vertex);
  }

  if (
    !graph.has(source) ||
    !graph.has(destination)
  ) {
    return results;
  }

  backtrack(source);

  return results;
}

const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "C", "D"]],
  ["C", ["A", "B", "D"]],
  ["D", ["B", "C"]]
]);

console.log(allSimplePaths(graph, "A", "D"));
```

The visited set is removed from during backtracking because a vertex may be visited again on a different candidate path.

This differs from ordinary graph reachability DFS, where a vertex is usually marked visited permanently.

Complexity:

* Time: Exponential in the worst case because a graph may contain exponentially many simple paths.
* Auxiliary space: O(V) for the current path, visited set, and recursion stack.
* Output space: Proportional to the total size of all returned paths.

### 🖆 Graph Coloring

Graph coloring assigns colors to vertices so that adjacent vertices never share the same color.

A backtracking implementation tries each available color and checks whether neighboring vertices already use it.

```typescript
function colorGraph(
  graph: Map<number, number[]>,
  colorCount: number
): Map<number, number> | null {
  if (
    !Number.isInteger(colorCount) ||
    colorCount < 0
  ) {
    throw new Error("Invalid color count");
  }

  const vertices = [...graph.keys()];
  const colors = new Map<number, number>();

  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      if (!graph.has(neighbor)) {
        throw new Error("Graph contains an unknown neighbor");
      }
    }
  }

  function isSafe(
    vertex: number,
    color: number
  ): boolean {
    for (const neighbor of graph.get(vertex) ?? []) {
      if (colors.get(neighbor) === color) {
        return false;
      }
    }

    return true;
  }

  function backtrack(index: number): boolean {
    if (index === vertices.length) {
      return true;
    }

    const vertex = vertices[index];

    for (let color = 1; color <= colorCount; color++) {
      if (!isSafe(vertex, color)) {
        continue;
      }

      colors.set(vertex, color);

      if (backtrack(index + 1)) {
        return true;
      }

      colors.delete(vertex);
    }

    return false;
  }

  return backtrack(0) ? colors : null;
}

const graph = new Map<number, number[]>([
  [0, [1, 2]],
  [1, [0, 2]],
  [2, [0, 1, 3]],
  [3, [2]]
]);

console.log(colorGraph(graph, 3));
```

The implementation assumes an undirected graph represented by symmetric adjacency lists.

Complexity:

* Worst-case time: O(V × C^V + E), where `V` is the number of vertices, `E` is the number of edges, and `C` is the number of colors.
* Auxiliary space: O(V), excluding the input graph.

The implementation returns one valid coloring, not every possible coloring.

# 🗁 Backtracking Optimizations

### 🖆 Pruning

Pruning removes a branch when it cannot lead to a valid solution.

For example, when generating combinations, if the number of remaining elements is insufficient to reach the required combination size, the algorithm should stop exploring that branch.

Pruning can dramatically reduce the search tree.

### 🖆 Constraint Propagation

Constraint propagation uses known information to reduce the available choices before exploring them.

For Sudoku:

* A digit already present in a row is removed from that cell's candidate set.
* A digit already present in a column is removed.
* A digit already present in the corresponding box is removed.

This can reduce the number of recursive branches.

### 🖆 Variable Ordering

Choosing the most constrained variable first can reduce the search space.

The Minimum Remaining Values heuristic chooses the variable with the fewest legal values.

For Sudoku, this means selecting the empty cell with the fewest candidate digits.

### 🖆 Choice Ordering

Choices can be explored in a promising order.

For example:

* Try highly constrained candidates first.
* Prefer values that preserve future possibilities.
* Order graph vertices by degree when appropriate.

Choice ordering may find a solution sooner, but it does not necessarily reduce the worst-case search complexity.

### 🖆 Symmetry Breaking

Some problems contain symmetric solutions that are equivalent under reflection or rotation.

Symmetry-breaking constraints prevent exploring equivalent branches repeatedly.

For example, in some N-Queens implementations, considering only a subset of first-row positions can reduce redundant work, provided the remaining symmetric solutions are handled correctly.

### 🖆 Bitmask Optimization

Bitmasks can represent sets of available choices efficiently.

For a problem with a small fixed number of options, a bitmask can replace a Set or Boolean array.

Example:

```typescript
function hasBit(mask: number, position: number): boolean {
  return (mask & (1 << position)) !== 0;
}

function addBit(mask: number, position: number): number {
  return mask | (1 << position);
}

function removeBit(mask: number, position: number): number {
  return mask & ~(1 << position);
}

let mask = 0;

mask = addBit(mask, 2);
mask = addBit(mask, 4);

console.log(hasBit(mask, 2));
// true

mask = removeBit(mask, 2);

console.log(hasBit(mask, 2));
// false
```

JavaScript bitwise operators use signed 32-bit integer conversions. For larger bit positions, use `bigint` or another representation.

# 🗁 Backtracking Complexity Analysis

### 🖆 Search Tree Complexity

Backtracking complexity depends on:

* Number of decision levels.
* Number of choices at each level.
* Cost of validating each choice.
* Cost of copying or recording solutions.
* Amount of pruning.

A rough upper bound for a search tree with branching factor `b` and depth `d` is:

\[
O(b^d)
\]

This is a general upper-bound model, not an exact complexity formula for every backtracking algorithm.

### 🖆 Common Complexity Examples

| Problem | Number of candidates | Typical time complexity |
|---|---:|---:|
| Generate subsets | \(2^n\) | O(n × 2ⁿ) including output |
| Generate combinations | \(C(n,k)\) | O(k × C(n,k)) including output |
| Generate permutations | \(n!\) | O(n × n!) including output |
| N-Queens | At most \(n!\) column assignments | O(n!) upper bound |
| Sudoku | Up to 9 choices per empty cell | O(9^m) loose upper bound |
| Word Search | Grid paths of bounded length | Exponential in word length |
| Graph coloring | \(C^V\) assignments | O(V × C^V + E) |

Here:

* `n` is the number of input elements.
* `k` is the requested combination size.
* `m` is the number of initially empty Sudoku cells.
* `C` is the number of available colors.
* `V` is the number of graph vertices.

These are worst-case bounds or useful upper-bound models. Actual runtime may be substantially lower because of pruning and problem constraints.

### 🖆 Auxiliary Space vs Output Space

Backtracking algorithms often maintain:

* Current partial solution.
* Recursion stack.
* Visited-state information.
* Constraint-tracking structures.

These contribute to auxiliary space.

When an algorithm stores every generated solution, the output can require much more memory than the active search state.

Always distinguish between auxiliary space and output space when analyzing enumeration problems.

# 🗁 Common Backtracking Mistakes

### 🖆 Forgetting to Undo State

Incorrect:

```typescript
path.push(choice);
backtrack();
// Missing path.pop()
```

Correct:

```typescript
path.push(choice);

backtrack();

path.pop();
```

Without restoration, subsequent branches inherit incorrect state.

### 🖆 Storing Mutable References

Incorrect:

```typescript
results.push(path);
```

This stores a reference to the same mutable array.

Correct:

```typescript
results.push([...path]);
```

The copy preserves the solution as it existed when it was recorded.

### 🖆 Incorrect Base Case

The base case must represent a complete solution or a terminal search state.

An incorrect base case can cause incomplete results, missing solutions, or unnecessary recursion.

### 🖆 Missing Constraint Checks

Every choice must satisfy the problem's constraints before deeper exploration.

Missing checks can produce invalid solutions and increase search time.

### 🖆 Incorrect Visited-State Restoration

Some algorithms permanently mark visited nodes, while others restore visited state after exploring a branch.

The correct behavior depends on the problem.

For ordinary graph reachability, permanent marking is generally appropriate.

For enumerating simple paths, visited state must be restored when returning from a branch.

### 🖆 Ignoring Duplicate Choices

When input contains duplicates, a permutation or combination algorithm may generate equivalent results more than once.

Sorting and applying duplicate-skipping rules can prevent this.

### 🖆 Excessive Recursion Depth

Large search spaces may exceed the JavaScript call-stack limit.

Possible alternatives include:

* Iterative DFS.
* Explicit stack-based search.
* More aggressive pruning.
* State compression.
* Dynamic Programming when subproblems overlap.

# 🗁 Practical Backtracking Checklist

### 🖆 Before Implementation

* [ ] Identify the decision variables.
* [ ] Define the state representation.
* [ ] Determine the possible choices at each step.
* [ ] Define the base case.
* [ ] Identify constraints.
* [ ] Determine when a branch can be pruned.
* [ ] Decide whether all solutions or only one solution is required.

### 🖆 During Implementation

* [ ] Apply each choice before recursion.
* [ ] Preserve the current state correctly.
* [ ] Undo every mutable state change.
* [ ] Copy completed solutions before storing them.
* [ ] Avoid exploring invalid branches.
* [ ] Handle duplicate choices when required.
* [ ] Ensure recursive calls make progress.

### 🖆 After Implementation

* [ ] Test the smallest valid input.
* [ ] Test inputs with no solution.
* [ ] Test inputs with multiple solutions.
* [ ] Verify that returned solutions satisfy all constraints.
* [ ] Check duplicate handling.
* [ ] Analyze search-tree size.
* [ ] Measure recursion depth and memory usage.
* [ ] Consider iterative alternatives for deep searches.

# 🗁 Summary

Backtracking explores a search space by making decisions, validating partial solutions, and undoing decisions when a branch cannot produce a valid result.

Its most important components are:

* State representation.
* Choice generation.
* Constraint validation.
* Base cases.
* Recursive exploration.
* State restoration.
* Pruning.

Backtracking is especially effective for combinatorial and constraint-satisfaction problems, including subsets, combinations, permutations, N-Queens, Sudoku, maze solving, and graph coloring.

Its worst-case complexity is often exponential, but carefully designed pruning, constraint propagation, variable ordering, and symmetry breaking can make practical implementations significantly more efficient.
