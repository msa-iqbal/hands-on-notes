# Recursion Problems

Recursion is a fundamental algorithmic technique used to solve problems by reducing them into smaller instances of the same problem.

Many algorithmic problems can be expressed naturally through recursion, including mathematical calculations, array processing, string manipulation, tree traversal, graph search, divide-and-conquer, and combinatorial generation.

This document brings together common recursion problems and their TypeScript implementations, emphasizing problem decomposition, base cases, recursive relationships, and complexity analysis.

# 🗁 Mathematical Recursion Problems

### 🖆 Factorial

The factorial of a non-negative integer is the product of all positive integers up to that number.

\[
n! =
\begin{cases}
1 & n=0 \\
n \times (n-1)! & n>0
\end{cases}
\]

Implementation:

```typescript
function factorial(n: number): number {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer");
  }

  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

JavaScript numbers cannot represent arbitrarily large factorials precisely. Use `bigint` when exact large integer results are required.

```typescript
function factorialBigInt(n: number): bigint {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer");
  }

  if (n === 0) {
    return 1n;
  }

  return BigInt(n) * factorialBigInt(n - 1);
}

console.log(factorialBigInt(20)); // 2432902008176640000n
```

### 🖆 Fibonacci Sequence

The Fibonacci sequence is defined as:

\[
F(n) =
\begin{cases}
0 & n=0 \\
1 & n=1 \\
F(n-1)+F(n-2) & n>1
\end{cases}
\]

Implementation:

```typescript
function fibonacci(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n === 0) {
    return 0;
  }

  if (n === 1) {
    return 1;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}

console.log(fibonacci(7)); // 13
```

Complexity:

* Time: O(2ⁿ) as a simple upper bound.
* Call stack space: O(n).

The implementation recalculates overlapping subproblems. Memoization or dynamic programming can reduce the time complexity to O(n).

### 🖆 Sum of Natural Numbers

Calculate the sum of integers from one through `n`.

\[
S(n)=
\begin{cases}
0 & n=0 \\
n+S(n-1) & n>0
\end{cases}
\]

```typescript
function sumNaturalNumbers(n: number): number {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer");
  }

  if (n === 0) {
    return 0;
  }

  return n + sumNaturalNumbers(n - 1);
}

console.log(sumNaturalNumbers(5)); // 15
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Power of a Number

Calculate \(base^{exponent}\) using recursive multiplication.

```typescript
function power(base: number, exponent: number): number {
  if (!Number.isInteger(exponent) || exponent < 0) {
    throw new Error("Exponent must be a non-negative integer");
  }

  if (exponent === 0) {
    return 1;
  }

  return base * power(base, exponent - 1);
}

console.log(power(2, 5)); // 32
```

Complexity:

* Time: O(exponent).
* Call stack space: O(exponent).

A more efficient approach uses exponentiation by squaring, which reduces the number of recursive calls to O(log exponent).

### 🖆 Greatest Common Divisor

The Euclidean algorithm calculates the greatest common divisor using:

\[
gcd(a,b)=gcd(b,a\bmod b)
\]

```typescript
function gcd(a: number, b: number): number {
  if (!Number.isSafeInteger(a) || !Number.isSafeInteger(b)) {
    throw new Error("Inputs must be safe integers");
  }

  a = Math.abs(a);
  b = Math.abs(b);

  if (b === 0) {
    return a;
  }

  return gcd(b, a % b);
}

console.log(gcd(48, 18)); // 6
```

Complexity:

* Time: O(log(min(a, b))) for positive inputs.
* Call stack space: O(log(min(a, b))).

# 🗁 Array Recursion Problems

### 🖆 Sum of Array Elements

Calculate the sum of an array recursively.

```typescript
function arraySum(
  values: number[],
  index = 0
): number {
  if (index >= values.length) {
    return 0;
  }

  return values[index] + arraySum(values, index + 1);
}

console.log(arraySum([10, 20, 30, 40])); // 100
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Find Maximum Element

Find the largest element in an array.

```typescript
function findMaximum(
  values: number[],
  index = 0
): number {
  if (values.length === 0) {
    throw new Error("Array must not be empty");
  }

  if (index === values.length - 1) {
    return values[index];
  }

  const maximumOfRest = findMaximum(values, index + 1);

  return Math.max(values[index], maximumOfRest);
}

console.log(findMaximum([4, 9, 2, 15, 7])); // 15
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Reverse an Array

Reverse an array using recursive index swapping.

```typescript
function reverseArray(
  values: number[],
  left = 0,
  right = values.length - 1
): void {
  if (left >= right) {
    return;
  }

  [values[left], values[right]] = [
    values[right],
    values[left]
  ];

  reverseArray(values, left + 1, right - 1);
}

const numbers = [1, 2, 3, 4, 5];

reverseArray(numbers);

console.log(numbers); // [5, 4, 3, 2, 1]
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

The algorithm modifies the original array.

### 🖆 Count Array Occurrences

Count how many times a target value appears.

```typescript
function countOccurrences(
  values: number[],
  target: number,
  index = 0
): number {
  if (index >= values.length) {
    return 0;
  }

  const currentMatch = values[index] === target ? 1 : 0;

  return currentMatch + countOccurrences(
    values,
    target,
    index + 1
  );
}

console.log(countOccurrences([2, 5, 2, 7, 2], 2)); // 3
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Check Whether an Array Is Sorted

Determine whether an array is sorted in non-decreasing order.

```typescript
function isSorted(
  values: number[],
  index = 1
): boolean {
  if (index >= values.length) {
    return true;
  }

  if (values[index - 1] > values[index]) {
    return false;
  }

  return isSorted(values, index + 1);
}

console.log(isSorted([1, 2, 2, 4, 7])); // true
console.log(isSorted([1, 4, 3, 7])); // false
```

Complexity:

* Time: O(n) worst case.
* Call stack space: O(n).

# 🗁 String Recursion Problems

### 🖆 Reverse a String

Build a reversed string by processing characters from the end toward the beginning.

```typescript
function reverseString(
  value: string,
  index = value.length - 1
): string {
  if (index < 0) {
    return "";
  }

  return value[index] + reverseString(value, index - 1);
}

console.log(reverseString("hello")); // "olleh"
```

Complexity:

* Time: O(n²) in typical JavaScript implementations because repeated string concatenation may copy accumulated content.
* Call stack space: O(n).

### 🖆 Palindrome Check

A palindrome reads the same forward and backward.

```typescript
function isPalindrome(
  value: string,
  left = 0,
  right = value.length - 1
): boolean {
  if (left >= right) {
    return true;
  }

  if (value[left] !== value[right]) {
    return false;
  }

  return isPalindrome(value, left + 1, right - 1);
}

console.log(isPalindrome("racecar")); // true
console.log(isPalindrome("hello")); // false
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

This implementation compares exact characters and does not normalize case, spaces, or punctuation.

### 🖆 Count Vowels

Count vowels in a string recursively.

```typescript
function countVowels(
  value: string,
  index = 0
): number {
  if (index >= value.length) {
    return 0;
  }

  const character = value[index].toLowerCase();

  const isVowel = "aeiou".includes(character) ? 1 : 0;

  return isVowel + countVowels(value, index + 1);
}

console.log(countVowels("Programming")); // 3
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Remove a Character

Remove all occurrences of a specific character.

```typescript
function removeCharacter(
  value: string,
  target: string,
  index = 0
): string {
  if (index >= value.length) {
    return "";
  }

  const current = value[index] === target
    ? ""
    : value[index];

  return current + removeCharacter(value, target, index + 1);
}

console.log(removeCharacter("banana", "a")); // "bnn"
```

Complexity:

* Time: O(n²) in typical implementations because intermediate strings are repeatedly created.
* Call stack space: O(n).

# 🗁 Binary Search and Divide-and-Conquer Problems

### 🖆 Recursive Binary Search

Search for a target in a sorted array.

```typescript
function binarySearch(
  values: number[],
  target: number,
  left = 0,
  right = values.length - 1
): number {
  if (left > right) {
    return -1;
  }

  const middle = left + Math.floor((right - left) / 2);

  if (values[middle] === target) {
    return middle;
  }

  if (target < values[middle]) {
    return binarySearch(
      values,
      target,
      left,
      middle - 1
    );
  }

  return binarySearch(
    values,
    target,
    middle + 1,
    right
  );
}

console.log(binarySearch([2, 4, 6, 8, 10], 8)); // 3
```

Complexity:

* Time: O(log n).
* Call stack space: O(log n).

The input must be sorted.

### 🖆 Exponentiation by Squaring

Calculate a power using repeated squaring.

\[
x^n =
\begin{cases}
1 & n=0 \\
(x^{n/2})^2 & n \text{ is even} \\
x(x^{\lfloor n/2 \rfloor})^2 & n \text{ is odd}
\end{cases}
\]

```typescript
function fastPower(base: number, exponent: number): number {
  if (!Number.isSafeInteger(exponent) || exponent < 0) {
    throw new Error("Exponent must be a non-negative safe integer");
  }

  if (exponent === 0) {
    return 1;
  }

  const half = fastPower(base, Math.floor(exponent / 2));
  const squared = half * half;

  return exponent % 2 === 0
    ? squared
    : base * squared;
}

console.log(fastPower(2, 10)); // 1024
```

Complexity:

* Time: O(log n).
* Call stack space: O(log n).

### 🖆 Merge Sort

Merge Sort divides an array into smaller arrays, recursively sorts them, and merges the sorted results.

```typescript
function mergeSort(values: number[]): number[] {
  if (values.length <= 1) {
    return values;
  }

  const middle = Math.floor(values.length / 2);

  const left = mergeSort(values.slice(0, middle));
  const right = mergeSort(values.slice(middle));

  return merge(left, right);
}

function merge(left: number[], right: number[]): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  while (i < left.length) {
    result.push(left[i++]);
  }

  while (j < right.length) {
    result.push(right[j++]);
  }

  return result;
}

console.log(mergeSort([8, 3, 5, 1, 9, 2]));
// [1, 2, 3, 5, 8, 9]
```

Complexity:

* Time: O(n log n).
* Auxiliary space: O(n).
* Recursion depth: O(log n).

# 🗁 Linked List Recursion Problems

### 🖆 Linked List Traversal

Visit every node in a singly linked list.

```typescript
type ListNode = {
  value: number;
  next: ListNode | null;
};

function traverseList(node: ListNode | null): void {
  if (node === null) {
    return;
  }

  console.log(node.value);

  traverseList(node.next);
}
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Linked List Length

Count the nodes recursively.

```typescript
function linkedListLength(node: ListNode | null): number {
  if (node === null) {
    return 0;
  }

  return 1 + linkedListLength(node.next);
}
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

### 🖆 Reverse a Linked List

Reverse a singly linked list recursively.

```typescript
function reverseLinkedList(
  node: ListNode | null
): ListNode | null {
  if (node === null || node.next === null) {
    return node;
  }

  const newHead = reverseLinkedList(node.next);

  node.next.next = node;
  node.next = null;

  return newHead;
}
```

Complexity:

* Time: O(n).
* Call stack space: O(n).

The original head becomes the tail, and the recursive calls reverse the links while unwinding.

# 🗁 Tree Recursion Problems

### 🖆 Binary Tree Traversal

Preorder traversal processes the current node before its children.

```typescript
type TreeNode = {
  value: number;
  left: TreeNode | null;
  right: TreeNode | null;
};

function preorder(node: TreeNode | null): number[] {
  if (node === null) {
    return [];
  }

  return [
    node.value,
    ...preorder(node.left),
    ...preorder(node.right)
  ];
}
```

Inorder traversal processes the left subtree, current node, and right subtree.

```typescript
function inorder(node: TreeNode | null): number[] {
  if (node === null) {
    return [];
  }

  return [
    ...inorder(node.left),
    node.value,
    ...inorder(node.right)
  ];
}
```

Postorder traversal processes the children before the current node.

```typescript
function postorder(node: TreeNode | null): number[] {
  if (node === null) {
    return [];
  }

  return [
    ...postorder(node.left),
    ...postorder(node.right),
    node.value
  ];
}
```

Complexity for each traversal:

* Time: O(n).
* Recursion stack space: O(h), where `h` is the tree height.

These array-returning examples also allocate intermediate arrays. For production traversal, a callback or visitor-based implementation can avoid repeated array concatenation.

### 🖆 Binary Tree Height

Calculate the maximum number of nodes along a root-to-leaf path.

```typescript
function treeHeight(node: TreeNode | null): number {
  if (node === null) {
    return 0;
  }

  return 1 + Math.max(
    treeHeight(node.left),
    treeHeight(node.right)
  );
}
```

Complexity:

* Time: O(n).
* Call stack space: O(h).

### 🖆 Count Tree Nodes

```typescript
function countTreeNodes(node: TreeNode | null): number {
  if (node === null) {
    return 0;
  }

  return 1 +
    countTreeNodes(node.left) +
    countTreeNodes(node.right);
}
```

Complexity:

* Time: O(n).
* Call stack space: O(h).

# 🗁 Graph Recursion Problems

### 🖆 Recursive Depth-First Search

Depth-First Search explores a graph by visiting a vertex and recursively exploring its unvisited neighbors.

```typescript
function recursiveDFS(
  graph: Map<string, string[]>,
  start: string,
  visited = new Set<string>(),
  result: string[] = []
): string[] {
  if (visited.has(start)) {
    return result;
  }

  visited.add(start);
  result.push(start);

  for (const neighbor of graph.get(start) ?? []) {
    recursiveDFS(graph, neighbor, visited, result);
  }

  return result;
}

const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D"]],
  ["C", ["A", "E"]],
  ["D", ["B"]],
  ["E", ["C"]]
]);

console.log(recursiveDFS(graph, "A"));
```

Complexity:

* Time: O(V + E) for adjacency-list representation.
* Auxiliary space: O(V), including the visited set and recursion stack.

For very deep graphs, use iterative DFS with an explicit stack to avoid call stack exhaustion.

# 🗁 Backtracking Problems

### 🖆 Generate All Subsets

Generate every possible subset of an array.

```typescript
function generateSubsets(values: number[]): number[][] {
  const result: number[][] = [];
  const path: number[] = [];

  function backtrack(index: number): void {
    if (index === values.length) {
      result.push([...path]);
      return;
    }

    path.push(values[index]);
    backtrack(index + 1);

    path.pop();
    backtrack(index + 1);
  }

  backtrack(0);

  return result;
}

console.log(generateSubsets([1, 2, 3]));
```

Complexity:

* Time: O(n × 2ⁿ), including output copying.
* Auxiliary space: O(n), excluding results.
* Number of subsets: 2ⁿ.

### 🖆 Generate Permutations

Generate all possible arrangements of distinct elements.

```typescript
function generatePermutations(values: number[]): number[][] {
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

console.log(generatePermutations([1, 2, 3]));
```

Complexity:

* Time: O(n × n!).
* Auxiliary space: O(n), excluding results.
* Number of permutations: n!.

### 🖆 Generate Valid Parentheses

Generate all valid combinations of `n` pairs of parentheses.

A valid sequence must never contain more closing parentheses than opening parentheses at any prefix.

```typescript
function generateParentheses(n: number): string[] {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const result: string[] = [];

  function backtrack(
    current: string,
    open: number,
    close: number
  ): void {
    if (current.length === 2 * n) {
      result.push(current);
      return;
    }

    if (open < n) {
      backtrack(current + "(", open + 1, close);
    }

    if (close < open) {
      backtrack(current + ")", open, close + 1);
    }
  }

  backtrack("", 0, 0);

  return result;
}

console.log(generateParentheses(3));
// ["((()))", "(()())", "(())()", "()(())", "()()()"]
```

The algorithm prunes invalid prefixes by only adding a closing parenthesis when `close < open`.

The number of valid combinations is the Catalan number:

\[
C_n=\frac{1}{n+1}\binom{2n}{n}
\]

The output itself contains O(n × Cₙ) characters.

### 🖆 Word Search in a Grid

Determine whether a word can be formed by adjacent cells in a character grid.

A cell cannot be reused within one path.

```typescript
function wordExists(
  board: string[][],
  word: string
): boolean {
  if (word.length === 0) {
    return true;
  }

  const rows = board.length;

  if (rows === 0) {
    return false;
  }

  const cols = board[0].length;

  if (
    cols === 0 ||
    board.some(row => row.length !== cols)
  ) {
    return false;
  }

  const visited = Array.from(
    { length: rows },
    () => new Array<boolean>(cols).fill(false)
  );

  const directions = [
    [0, 1],
    [1, 0],
    [0, -1],
    [-1, 0]
  ] as const;

  function backtrack(
    row: number,
    col: number,
    index: number
  ): boolean {
    if (
      row < 0 ||
      row >= rows ||
      col < 0 ||
      col >= cols ||
      visited[row][col] ||
      board[row][col] !== word[index]
    ) {
      return false;
    }

    if (index === word.length - 1) {
      return true;
    }

    visited[row][col] = true;

    for (const [dr, dc] of directions) {
      if (backtrack(row + dr, col + dc, index + 1)) {
        visited[row][col] = false;
        return true;
      }
    }

    visited[row][col] = false;
    return false;
  }

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (backtrack(row, col, 0)) {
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

console.log(wordExists(board, "ABCCED")); // true
console.log(wordExists(board, "ABCB")); // false
```

Let `R` and `C` be the grid dimensions and `L` the word length.

* Time: O(R × C × 4 × 3^(L-1)) as a conservative search bound for this four-directional implementation.
* Auxiliary space: O(R × C) for the visited matrix, plus O(L) recursion depth.

The search can be much faster in practice because character mismatches and visited-cell constraints prune branches.

# 🗁 Recursion Problem Patterns

Many recursion problems can be classified by the way their subproblems are constructed.

| Pattern | Description | Typical examples |
|---|---|---|
| Linear recursion | One smaller recursive call | Factorial, array sum |
| Multiple recursion | Several recursive calls | Fibonacci |
| Divide and conquer | Split and combine | Merge Sort |
| Tree recursion | Process child nodes | Tree traversal |
| Backtracking | Explore and undo choices | Permutations, N-Queens |
| Tail recursion | Recursive call is the final operation | GCD with Euclidean algorithm |

Recognizing the pattern makes it easier to choose an implementation strategy.

# 🗁 Recursion Complexity Summary

The following table summarizes common recursion problems.

| Problem | Time | Auxiliary space |
|---|---:|---:|
| Factorial | O(n) | O(n) |
| Naive Fibonacci | O(2ⁿ) upper bound | O(n) |
| Sum of array | O(n) | O(n) |
| Find maximum | O(n) | O(n) |
| Reverse array | O(n) | O(n) |
| Palindrome check | O(n) | O(n) |
| Recursive binary search | O(log n) | O(log n) |
| Exponentiation by squaring | O(log n) | O(log n) |
| Merge Sort | O(n log n) | O(n) |
| Linked-list traversal | O(n) | O(n) |
| Tree traversal | O(n) | O(h) |
| Recursive DFS | O(V + E) | O(V) |
| Generate subsets | O(n × 2ⁿ) | O(n), excluding output |
| Generate permutations | O(n × n!) | O(n), excluding output |

These are typical bounds for the implementations shown. Output storage, intermediate allocations, and runtime behavior can affect actual memory consumption.

# 🗁 Problem-Solving Strategy for Recursion

When approaching a new recursion problem, use the following process.

### 🖆 Understand the Problem

Identify:

* What input is provided?
* What output is expected?
* What constraints must be satisfied?
* Can the problem be reduced into smaller instances?

### 🖆 Define the Recursive State

Determine what information each invocation needs.

Examples:

* Current index.
* Current node.
* Remaining target.
* Current path.
* Current search boundaries.
* Accumulated result.

Avoid passing unnecessary state.

### 🖆 Identify the Base Case

Find the smallest state that can be solved directly.

Examples:

* Index reaches array length.
* Current node is `null`.
* Search interval becomes empty.
* Remaining count becomes zero.
* A complete candidate has been constructed.

### 🖆 Define the Recursive Relationship

Express how the current problem depends on smaller problems.

For example:

\[
S(n)=n+S(n-1)
\]

Or:

\[
T(n)=2T(n/2)+O(n)
\]

### 🖆 Combine Results or Update State

Determine how recursive results produce the final answer.

Depending on the problem, this may involve:

* Addition.
* Multiplication.
* Minimum or maximum.
* Concatenation.
* Merging sorted results.
* Recording a complete solution.
* Updating an accumulator.

### 🖆 Verify Termination

Ensure that every recursive call moves toward a base case.

For backtracking, every branch must also restore the state correctly.

### 🖆 Analyze Complexity

Evaluate:

* Number of recursive calls.
* Work performed per call.
* Number and size of subproblems.
* Maximum recursion depth.
* Additional memory allocations.
* Output size.

### 🖆 Test Boundary Cases

Always test:

* Empty input.
* Single-element input.
* Smallest valid input.
* Invalid input.
* Duplicate values.
* Already sorted or reversed data where relevant.
* Deep recursion.
* Large inputs.

# 🗁 Common Recursion Mistakes

* Missing base cases.
* Incorrect base-case return values.
* Recursive calls that do not make progress.
* Incorrect recursive relationships.
* Forgetting to return recursive results.
* Recalculating overlapping subproblems unnecessarily.
* Failing to restore mutable state in backtracking.
* Storing references instead of copies when collecting solutions.
* Ignoring stack depth.
* Underestimating output space for combinatorial algorithms.
* Assuming a recursive implementation is automatically more efficient than iteration.

# 🗁 Practice Exercises

### 🖆 Beginner

* Calculate factorial recursively.
* Generate the first `n` Fibonacci numbers.
* Find the sum of an array.
* Find the minimum and maximum values of an array.
* Reverse a string.
* Check whether a string is a palindrome.
* Count vowels in a string.
* Calculate the power of a number.

### 🖆 Intermediate

* Implement recursive binary search.
* Implement Merge Sort.
* Reverse a linked list recursively.
* Calculate binary tree height.
* Count leaf nodes in a binary tree.
* Implement recursive DFS.
* Generate all subsets of an array.
* Generate all combinations of size `k`.
* Generate valid parentheses.

### 🖆 Advanced

* Solve N-Queens.
* Implement a Sudoku solver.
* Solve the Tower of Hanoi problem.
* Find all paths between two graph vertices.
* Implement Word Search.
* Generate unique permutations when duplicate elements exist.
* Solve a target-sum combination problem.
* Compare recursive, memoized, and iterative Fibonacci implementations.

# 🗁 Key Takeaways

* Recursion solves problems by reducing them into smaller instances.
* Every recursive function needs a valid termination strategy.
* The recursive relationship defines how subproblems contribute to the final result.
* Different recursion patterns support different algorithmic strategies.
* Backtracking explores candidate solutions and restores state.
* Divide-and-conquer algorithms recursively split and combine problems.
* Recursion depth determines call stack requirements.
* Memoization and dynamic programming reduce repeated computation.
* Iteration or explicit stacks are useful alternatives when recursion depth becomes excessive.
