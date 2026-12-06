# Undo and Backtracking

Undo and backtracking are important applications of stack-based data structures.

Both techniques involve maintaining previous states or decisions so that an application can reverse operations or explore alternative solutions.

**Undo** reverses previously performed operations.

**Backtracking** explores possible solutions by making decisions, checking constraints, and reversing decisions when necessary.

Stacks are useful for both because the most recent operation or decision is generally the first one that must be reversed.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How undo operations work.
* How stacks maintain operation history.
* How to implement undo and redo functionality.
* How to manage application state changes.
* How backtracking explores possible solutions.
* How recursion and stacks support backtracking.
* How to solve common backtracking problems.
* How to analyze time and space complexity.

# 🗁 Undo Operations

Undo functionality allows users to reverse previously performed actions.

It is commonly found in:

* Text editors.
* Drawing applications.
* Design software.
* Spreadsheet applications.
* Code editors.
* Database transaction interfaces.
* Content management systems.

For example, when a user types text into an editor, the application can save the previous state or record the operation.

When the user requests undo, the application reverses the latest operation.

### 🖆 Undo Using a Stack

An undo stack stores previous states or reversible actions.

Consider these operations:

```text
Type "Hello"
Type " World"
Delete "World"
```

The history can be represented as:

```text
Bottom                    Top
+-----------------------------+
| Type "Hello"                |
| Type " World"               |
| Delete "World"              |
+-----------------------------+
```

When the user selects undo, the latest operation is reversed first.

### 🖆 Basic Undo Flow

```mermaid
flowchart TD
    A["User performs an action"] --> B["Save action or previous state"]
    B --> C["Push onto undo stack"]
    C --> D{"Undo requested?"}
    D -->|No| A
    D -->|Yes| E["Pop latest history entry"]
    E --> F["Reverse the operation"]
    F --> G["Update application state"]
    G --> D
```

# 🗁 State-Based Undo

One simple undo implementation stores snapshots of application state.

Before changing the state, the application saves the current state.

When undo is requested, the previous snapshot is restored.

### 🖆 TypeScript Implementation

```typescript
class StateHistory<T> {
  private undoStack: T[] = [];
  private currentState: T;

  constructor(initialState: T) {
    this.currentState = structuredClone(initialState);
  }

  getState(): T {
    return structuredClone(this.currentState);
  }

  update(nextState: T): void {
    this.undoStack.push(
      structuredClone(this.currentState)
    );

    this.currentState = structuredClone(nextState);
  }

  undo(): boolean {
    const previousState = this.undoStack.pop();

    if (previousState === undefined) {
      return false;
    }

    this.currentState = previousState;
    return true;
  }

  canUndo(): boolean {
    return this.undoStack.length > 0;
  }

  clearHistory(): void {
    this.undoStack = [];
  }
}
```

Usage:

```typescript
const history = new StateHistory({
  text: ""
});

history.update({
  text: "Hello"
});

history.update({
  text: "Hello World"
});

console.log(history.getState());
// { text: "Hello World" }

history.undo();

console.log(history.getState());
// { text: "Hello" }

history.undo();

console.log(history.getState());
// { text: "" }
```

### 🖆 State Snapshot Characteristics

| Operation | Time Complexity |
|---|---|
| Save snapshot | O(s) |
| Undo | O(s) |
| Read state | O(s) |
| Check undo availability | O(1) |

Here, \(s\) represents the size of the state being cloned.

Snapshot-based history is easy to implement but can consume significant memory when application states are large.

# 🗁 Operation-Based Undo

Instead of saving complete state snapshots, an application can store operations that describe what changed.

For example:

```text
Insert "Hello"
Insert " World"
Delete "World"
```

Each operation has a corresponding inverse operation.

| Original Operation | Inverse Operation |
|---|---|
| Insert text | Delete inserted text |
| Delete text | Restore deleted text |
| Add item | Remove item |
| Remove item | Restore item |
| Increase value | Decrease value |

This approach is useful when application states are large but individual changes are relatively small.

### 🖆 Defining Reversible Actions

```typescript
interface ReversibleAction {
  execute(): void;
  undo(): void;
}
```

Each action implements its own execution and reversal logic.

### 🖆 Text Insertion Action

```typescript
class TextEditor {
  private content = "";

  getText(): string {
    return this.content;
  }

  insert(index: number, text: string): void {
    if (index < 0 || index > this.content.length) {
      throw new Error("Invalid insertion position.");
    }

    this.content =
      this.content.slice(0, index) +
      text +
      this.content.slice(index);
  }

  delete(index: number, length: number): string {
    if (
      index < 0 ||
      length < 0 ||
      index + length > this.content.length
    ) {
      throw new Error("Invalid deletion range.");
    }

    const deletedText = this.content.slice(
      index,
      index + length
    );

    this.content =
      this.content.slice(0, index) +
      this.content.slice(index + length);

    return deletedText;
  }
}

class InsertTextAction implements ReversibleAction {
  constructor(
    private editor: TextEditor,
    private index: number,
    private text: string
  ) {}

  execute(): void {
    this.editor.insert(this.index, this.text);
  }

  undo(): void {
    this.editor.delete(this.index, this.text.length);
  }
}
```

### 🖆 Undo Manager

An undo manager maintains a stack of reversible actions.

```typescript
class UndoManager {
  private undoStack: ReversibleAction[] = [];

  execute(action: ReversibleAction): void {
    action.execute();
    this.undoStack.push(action);
  }

  undo(): boolean {
    const action = this.undoStack.pop();

    if (!action) {
      return false;
    }

    action.undo();
    return true;
  }

  canUndo(): boolean {
    return this.undoStack.length > 0;
  }
}
```

Usage:

```typescript
const editor = new TextEditor();
const undoManager = new UndoManager();

undoManager.execute(
  new InsertTextAction(editor, 0, "Hello")
);

undoManager.execute(
  new InsertTextAction(editor, 5, " World")
);

console.log(editor.getText());
// Hello World

undoManager.undo();

console.log(editor.getText());
// Hello

undoManager.undo();

console.log(editor.getText());
// ""
```

This design separates action execution from history management.

# 🗁 Redo Operations

Undo reverses an action, while redo reapplies an action that was previously undone.

A complete undo/redo system generally maintains two stacks:

* Undo stack.
* Redo stack.

### 🖆 How Undo and Redo Work

Suppose an application performs three actions:

```text
A → B → C
```

The undo stack contains:

```text
Bottom       Top
+---------------+
| A             |
| B             |
| C             |
+---------------+
```

After undoing `C`, the action is moved to the redo stack.

```text
Undo Stack:       Redo Stack:

+-------+         +-------+
| A     |         | C     |
| B     |         +-------+
+-------+
```

When redo is requested, `C` is executed again and moved back to the undo stack.

### 🖆 Undo and Redo Flow

```mermaid
flowchart TD
    A["Perform action"] --> B["Execute action"]
    B --> C["Push to undo stack"]
    C --> D["Clear redo stack"]
    D --> E{"User operation?"}
    E -->|Undo| F["Pop undo stack"]
    F --> G["Reverse action"]
    G --> H["Push to redo stack"]
    E -->|Redo| I["Pop redo stack"]
    I --> J["Execute action"]
    J --> K["Push to undo stack"]
    E -->|New action| A
```

A new action after undo normally clears the redo history because the previous future is no longer valid.

### 🖆 Complete Undo/Redo Implementation

```typescript
interface ReversibleAction {
  execute(): void;
  undo(): void;
}

class HistoryManager {
  private undoStack: ReversibleAction[] = [];
  private redoStack: ReversibleAction[] = [];

  execute(action: ReversibleAction): void {
    action.execute();

    this.undoStack.push(action);
    this.redoStack = [];
  }

  undo(): boolean {
    const action = this.undoStack.pop();

    if (!action) {
      return false;
    }

    action.undo();
    this.redoStack.push(action);

    return true;
  }

  redo(): boolean {
    const action = this.redoStack.pop();

    if (!action) {
      return false;
    }

    action.execute();
    this.undoStack.push(action);

    return true;
  }

  canUndo(): boolean {
    return this.undoStack.length > 0;
  }

  canRedo(): boolean {
    return this.redoStack.length > 0;
  }

  clear(): void {
    this.undoStack = [];
    this.redoStack = [];
  }
}
```

Usage:

```typescript
const editor = new TextEditor();
const history = new HistoryManager();

history.execute(
  new InsertTextAction(editor, 0, "Hello")
);

history.execute(
  new InsertTextAction(editor, 5, " World")
);

console.log(editor.getText());
// Hello World

history.undo();

console.log(editor.getText());
// Hello

history.redo();

console.log(editor.getText());
// Hello World
```

### 🖆 Important Undo/Redo Rules

* Undo must reverse the latest executed action.
* Redo must reapply the latest undone action.
* A new action normally clears the redo stack.
* Undo and redo must preserve the original action order.
* Actions should contain enough information to reverse themselves.
* Failed actions should not be added to history.
* Reversal logic must account for changes in the underlying state.

# 🗁 Backtracking

Backtracking is an algorithmic technique that explores possible solutions by constructing candidates incrementally.

When a candidate violates a constraint or cannot lead to a valid solution, the algorithm reverses its most recent decision and tries another possibility.

Backtracking is commonly used for:

* Maze solving.
* Sudoku solving.
* N-Queens.
* Permutations.
* Combinations.
* Subset generation.
* Pathfinding.
* Constraint satisfaction problems.

### 🖆 Basic Backtracking Process

A typical backtracking algorithm follows these steps:

* Choose a possible decision.
* Apply the decision.
* Check whether the current state is valid.
* Continue exploring if the state is promising.
* Reverse the decision.
* Try another possibility.

### 🖆 Backtracking Flow

```mermaid
flowchart TD
    A["Start"] --> B["Choose a candidate"]
    B --> C["Apply candidate"]
    C --> D{"Valid state?"}
    D -->|No| E["Undo candidate"]
    D -->|Yes| F{"Solution complete?"}
    F -->|Yes| G["Record solution"]
    F -->|No| H["Explore next decision"]
    H --> E
    E --> I{"More candidates?"}
    I -->|Yes| B
    I -->|No| J["Return"]
    G --> E
```

# 🗁 Recursion and Backtracking

Backtracking is frequently implemented using recursion.

Each recursive call represents a decision point.

The runtime call stack stores the previous execution contexts.

When a recursive call returns, execution resumes at the previous decision point.

### 🖆 Recursive Structure

```typescript
function backtrack(state: unknown): void {
  if (isSolution(state)) {
    recordSolution(state);
    return;
  }

  for (const candidate of getCandidates(state)) {
    if (!isValid(candidate, state)) {
      continue;
    }

    applyCandidate(candidate, state);

    backtrack(state);

    undoCandidate(candidate, state);
  }
}
```

This is a conceptual template. The helper functions must be implemented according to the problem's state representation and constraints.

### 🖆 Call Stack Behavior

Consider a recursive decision sequence:

```text
Choose A
  Choose B
    Choose C
    Return
  Undo B
  Choose D
  Return
Undo A
```

The call stack naturally stores the sequence of recursive decisions.

However, recursion is not the only way to implement backtracking. An explicit stack can simulate the same execution process.

# 🗁 Generate All Subsets

Subset generation is a classic backtracking problem.

Given an array, generate every possible subset.

Example:

```text
Input:
[1, 2, 3]

Output:
[
  [],
  [1],
  [1, 2],
  [1, 2, 3],
  [1, 3],
  [2],
  [2, 3],
  [3]
]
```

Each element creates two possibilities:

* Include the element.
* Exclude the element.

### 🖆 TypeScript Implementation

```typescript
function generateSubsets<T>(items: T[]): T[][] {
  const result: T[][] = [];
  const current: T[] = [];

  function backtrack(index: number): void {
    if (index === items.length) {
      result.push([...current]);
      return;
    }

    // Include the current element.
    current.push(items[index]);
    backtrack(index + 1);

    // Undo the inclusion.
    current.pop();

    // Exclude the current element.
    backtrack(index + 1);
  }

  backtrack(0);

  return result;
}
```

Usage:

```typescript
console.log(generateSubsets([1, 2, 3]));
```

### 🖆 Decision Tree

```mermaid
flowchart TD
    A["Start: []"] --> B["Include 1"]
    A --> C["Exclude 1"]
    B --> D["Include 2"]
    B --> E["Exclude 2"]
    C --> F["Include 2"]
    C --> G["Exclude 2"]
    D --> H["Include or exclude 3"]
    E --> I["Include or exclude 3"]
    F --> J["Include or exclude 3"]
    G --> K["Include or exclude 3"]
```

### 🖆 Complexity Analysis

For an array containing \(n\) elements:

Every element has two choices.

Therefore, the total number of subsets is:

\[
2^n
\]

Time complexity:

\[
O(n \times 2^n)
\]

The additional factor of \(n\) accounts for copying each completed subset.

Auxiliary recursion space:

\[
O(n)
\]

Output space:

\[
O(n \times 2^n)
\]

# 🗁 Generate Permutations

A permutation is an arrangement of elements in a specific order.

Given:

```text
[1, 2, 3]
```

The permutations are:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

The number of permutations of \(n\) distinct elements is:

\[
n!
\]

### 🖆 TypeScript Implementation

```typescript
function generatePermutations<T>(items: T[]): T[][] {
  const result: T[][] = [];
  const current: T[] = [];
  const used = new Array<boolean>(items.length).fill(false);

  function backtrack(): void {
    if (current.length === items.length) {
      result.push([...current]);
      return;
    }

    for (let i = 0; i < items.length; i++) {
      if (used[i]) {
        continue;
      }

      used[i] = true;
      current.push(items[i]);

      backtrack();

      current.pop();
      used[i] = false;
    }
  }

  backtrack();

  return result;
}
```

Usage:

```typescript
console.log(generatePermutations([1, 2, 3]));
```

### 🖆 Complexity Analysis

For \(n\) distinct elements:

* Number of permutations: \(n!\)
* Time complexity: O(n × n!)
* Auxiliary space: O(n), excluding output.
* Output space: O(n × n!).

The algorithm explores every possible ordering.

# 🗁 Maze Solving

Maze solving is another common backtracking application.

A maze can be represented as a two-dimensional grid:

* `0` represents an open cell.
* `1` represents a blocked cell.
* The algorithm starts at the top-left cell.
* The goal is the bottom-right cell.

The algorithm explores possible directions and reverses a move when it reaches a blocked or already visited cell.

### 🖆 Example Maze

```text
S 0 1 0
1 0 1 0
0 0 0 0
1 1 1 G
```

Where:

* `S` is the starting position.
* `G` is the destination.
* `0` is an open cell.
* `1` is a blocked cell.

### 🖆 TypeScript Implementation

```typescript
type Position = {
  row: number;
  column: number;
};

function solveMaze(maze: number[][]): Position[] | null {
  const rows = maze.length;

  if (rows === 0 || maze[0].length === 0) {
    return null;
  }

  const columns = maze[0].length;

  if (!maze.every(row => row.length === columns)) {
    throw new Error("Maze must be rectangular.");
  }

  const visited = Array.from(
    { length: rows },
    () => new Array<boolean>(columns).fill(false)
  );

  const path: Position[] = [];

  const directions = [
    [1, 0],
    [0, 1],
    [-1, 0],
    [0, -1]
  ];

  function backtrack(row: number, column: number): boolean {
    if (
      row < 0 ||
      column < 0 ||
      row >= rows ||
      column >= columns ||
      maze[row][column] === 1 ||
      visited[row][column]
    ) {
      return false;
    }

    visited[row][column] = true;

    path.push({ row, column });

    if (row === rows - 1 && column === columns - 1) {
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

  return backtrack(0, 0) ? path : null;
}
```

The visited matrix prevents cycles. The path is modified as the algorithm explores and backtracks.

### 🖆 Complexity Analysis

Let \(R\) be the number of rows and \(C\) the number of columns.

* Time complexity: O(R × C), because each cell is visited at most once.
* Auxiliary space: O(R × C) for the visited matrix, path, and recursion stack in the worst case.

This implementation finds one valid path, not necessarily the shortest path. Breadth-first search is generally more appropriate for finding a shortest path in an unweighted maze.

# 🗁 Explicit Stack-Based Backtracking

Recursion uses the runtime call stack automatically.

An iterative backtracking algorithm uses an explicit stack to store decision states.

This is useful when:

* Recursive depth may become very large.
* The runtime has limited call-stack capacity.
* The algorithm needs direct control over traversal state.
* Execution must be paused and resumed.

### 🖆 Iterative Subset Generation

```typescript
function generateSubsetsIterative<T>(items: T[]): T[][] {
  type State = {
    index: number;
    subset: T[];
  };

  const result: T[][] = [];

  const stack: State[] = [
    {
      index: 0,
      subset: []
    }
  ];

  while (stack.length > 0) {
    const state = stack.pop()!;

    if (state.index === items.length) {
      result.push(state.subset);
      continue;
    }

    const value = items[state.index];

    // Exclude the current element.
    stack.push({
      index: state.index + 1,
      subset: [...state.subset]
    });

    // Include the current element.
    stack.push({
      index: state.index + 1,
      subset: [...state.subset, value]
    });
  }

  return result;
}
```

This implementation stores independent subset copies in its stack states.

It avoids recursive calls but can use substantial memory because each state contains a copied subset.

# 🗁 Undo vs Backtracking

Undo and backtracking both reverse previous changes, but their purposes differ.

| Characteristic | Undo | Backtracking |
|---|---|---|
| Primary purpose | Reverse user actions | Explore possible solutions |
| Main use | Interactive applications | Algorithmic search |
| State management | Action history or snapshots | Current search state |
| Reversal | Undo operation | Restore previous decision state |
| Forward operation | Redo | Try another candidate |
| Common examples | Text editor, drawing tool | Sudoku, maze, permutations |

Undo is generally driven by user interaction.

Backtracking is generally driven by an algorithm's search process.

# 🗁 Memory and Performance Considerations

### 🖆 Snapshot vs Operation History

| Strategy | Advantages | Disadvantages |
|---|---|---|
| State snapshots | Simple restoration | Potentially high memory usage |
| Operation history | Stores only changes | Requires reliable inverse operations |
| Persistent data structures | Efficient structural sharing | More complex implementation |

### 🖆 History Limits

An application should consider limiting the number of stored undo operations.

For example:

```typescript
class LimitedHistory<T> {
  private history: T[] = [];

  constructor(private readonly maxEntries: number) {
    if (!Number.isInteger(maxEntries) || maxEntries < 1) {
      throw new Error("Maximum entries must be positive.");
    }
  }

  push(value: T): void {
    this.history.push(value);

    if (this.history.length > this.maxEntries) {
      this.history.shift();
    }
  }

  pop(): T | undefined {
    return this.history.pop();
  }

  size(): number {
    return this.history.length;
  }
}
```

This example removes the oldest entry when the configured limit is exceeded.

The `shift()` operation takes O(n) time for a typical JavaScript array because remaining elements must be repositioned. A deque or circular buffer is more appropriate when frequent eviction is required.

### 🖆 Grouping Actions

Some applications combine multiple low-level operations into one logical action.

For example, typing a complete word may be treated as one undo operation rather than undoing every individual character.

Grouping improves the user experience and reduces history complexity.

### 🖆 State Consistency

Undo and redo operations must preserve valid application state.

For example, if an action deletes a database record, its inverse must preserve enough information to restore the record correctly.

For operations involving external systems, reversing an action may not always be possible. Such systems often use compensating transactions instead of literal rollback.

# 🗁 Common Mistakes

### 🖆 Forgetting to Reverse the State

Backtracking must restore the state after exploring a candidate.

Without proper reversal, later branches may inherit incorrect data.

### 🖆 Storing Mutable References

Saving references to mutable objects does not create independent snapshots.

Use immutable data structures or appropriate deep-copy strategies.

### 🖆 Incorrect Redo Behavior

A new action after undo should normally clear the redo stack.

Otherwise, redo may restore a state inconsistent with the current history.

### 🖆 Recording Failed Actions

An action should not be added to the undo stack if its execution fails.

### 🖆 Ignoring Recursion Depth

Deep recursive searches may exceed the runtime call-stack limit.

Consider iterative implementations for large search spaces or potentially deep recursion.

### 🖆 Copying Too Much State

Repeatedly copying large objects during backtracking can significantly increase memory allocation and runtime.

Prefer in-place changes with careful restoration when appropriate.

### 🖆 Incorrect Base Cases

Every recursive backtracking algorithm needs a correct termination condition.

Missing or incorrect base cases can cause infinite recursion or incomplete results.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Text Editor with Undo.
* Implement Undo and Redo.
* Generate All Subsets.
* Generate All Permutations.
* Reverse a String Using Backtracking.

### 🖆 Intermediate

* Combination Sum.
* Generate Parentheses.
* Word Search.
* Rat in a Maze.
* Subsets with Duplicate Elements.
* Letter Combinations of a Phone Number.

### 🖆 Advanced

* N-Queens.
* Sudoku Solver.
* Hamiltonian Path.
* Graph Coloring.
* Crossword Puzzle Solver.
* Constraint Satisfaction Problems.

# 🗁 Summary

Undo and backtracking use stacks or stack-like execution histories to reverse previous operations and decisions.

Key takeaways:

* Undo reverses the most recent user action.
* Redo reapplies an action that was previously undone.
* Two stacks commonly manage undo and redo history.
* State snapshots provide simple restoration but can consume significant memory.
* Operation-based history stores reversible actions.
* Backtracking explores possible solutions by making and reversing decisions.
* Recursion naturally uses the runtime call stack.
* Explicit stacks can implement iterative backtracking.
* Correct state restoration is essential for reliable backtracking.
* Time and space complexity depend on the number of candidate states and the cost of processing each state.

Undo and backtracking demonstrate how stack behavior supports both interactive software features and advanced algorithmic problem solving.
