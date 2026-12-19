# Recursion

Recursion is a programming technique in which a function solves a problem by calling itself with smaller or simpler inputs.

A recursive solution breaks a complex problem into smaller instances of the same problem until it reaches a condition that can be solved directly.

Recursion is widely used in:

* Tree and graph traversal.
* Divide and conquer algorithms.
* Backtracking.
* Dynamic programming.
* Mathematical computations.
* Parsing and expression evaluation.
* Nested data processing.

Understanding recursion is essential for designing algorithms that operate on hierarchical structures and problems with naturally repetitive subproblems.

# 🗁 What Is Recursion?

A recursive function is a function that invokes itself, either directly or indirectly.

Consider calculating the factorial of a positive integer.

Factorial is defined as:

$$
n!=n\times(n-1)\times(n-2)\times\cdots\times1
$$

It can also be expressed recursively:

$$
n!=n\times(n-1)!
$$

With the base case:

$$
0!=1
$$

A recursive TypeScript implementation:

```typescript
function factorial(n: number): number {
  if (n < 0 || !Number.isInteger(n)) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(5));
// 120
```

The function continues calling itself with smaller values until it reaches `n === 0`.

# 🗁 Anatomy of a Recursive Function

A recursive function generally contains three conceptual parts.

**Base Case**

The condition that stops further recursive calls.

**Recursive Case**

The part that calls the same function with a smaller or simpler input.

**Progress Toward Termination**

Each recursive call must move toward a base case for the recursion to terminate.

General structure:

```typescript
function recursiveFunction(
  input: number
): number {
  if (baseCondition(input)) {
    return baseResult;
  }

  return recursiveFunction(
    smallerInput(input)
  );
}
```

A recursive function without a reachable base case can continue indefinitely until the runtime exhausts its call stack.

# 🗁 How Recursion Executes

Consider:

```typescript
function countDown(n: number): void {
  if (n === 0) {
    console.log("Done");
    return;
  }

  console.log(n);

  countDown(n - 1);
}

countDown(3);
```

Output:

```text
3
2
1
Done
```

Each function invocation creates a new execution context.

The execution proceeds through nested function calls:

```mermaid
flowchart TD
    A["countDown(3)"] --> B["countDown(2)"]
    B --> C["countDown(1)"]
    C --> D["countDown(0)"]
    D --> E["Base case: Done"]
```

After reaching the base case, each invocation completes and returns to its caller.

# 🗁 Recursion and the Call Stack

The call stack is the runtime structure that tracks active function invocations.

When a function calls another function, the runtime creates a new stack frame containing information such as:

* Function arguments.
* Local variables.
* Return address.
* Execution state.

Recursive calls create multiple stack frames.

For example:

```typescript
function sum(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + sum(n - 1);
}

console.log(sum(4));
// 10
```

The calls are created in this order:

```text
sum(4)
  sum(3)
    sum(2)
      sum(1)
        sum(0)
```

Once `sum(0)` returns, the pending calculations execute:

```text
sum(0) = 0
sum(1) = 1 + 0 = 1
sum(2) = 2 + 1 = 3
sum(3) = 3 + 3 = 6
sum(4) = 4 + 6 = 10
```

The call stack grows during recursive calls and shrinks as calls return.

# 🗁 Recursive Thinking

The most important skill in recursion is learning to trust the smaller recursive problem.

Instead of manually solving every step, define what the function should accomplish for any valid input.

For example:

$$
sum(n)=n+sum(n-1)
$$

The function assumes that `sum(n - 1)` correctly calculates the sum of all integers from `1` through `n - 1`.

It only needs to add `n` to that result.

This is called the recursive assumption.

A useful problem-solving process is:

1. Define the function's responsibility.
2. Identify the smallest input that can be solved directly.
3. Express the original problem using a smaller instance.
4. Ensure every recursive call moves toward the base case.
5. Analyze time and stack-space complexity.

# 🗁 Direct and Indirect Recursion

**Direct Recursion**

A function directly calls itself.

```typescript
function directRecursion(n: number): void {
  if (n <= 0) {
    return;
  }

  directRecursion(n - 1);
}
```

**Indirect Recursion**

Two or more functions call one another in a cycle.

```typescript
function isEven(n: number): boolean {
  if (n === 0) {
    return true;
  }

  return isOdd(n - 1);
}

function isOdd(n: number): boolean {
  if (n === 0) {
    return false;
  }

  return isEven(n - 1);
}

console.log(isEven(4));
// true

console.log(isOdd(5));
// true
```

Indirect recursion is sometimes called mutual recursion.

Both functions must have terminating conditions.

# 🗁 Recursion in Mathematical Problems

Many mathematical relationships have natural recursive definitions.

**Factorial**

$$
n!=
\begin{cases}
1 & n=0\\
n\times(n-1)! & n>0
\end{cases}
$$

**Sum of Natural Numbers**

$$
S(n)=
\begin{cases}
0 & n=0\\
n+S(n-1) & n>0
\end{cases}
$$

**Fibonacci Sequence**

$$
F(n)=
\begin{cases}
0 & n=0\\
1 & n=1\\
F(n-1)+F(n-2) & n>1
\end{cases}
$$

The mathematical definition often provides a direct starting point for a recursive implementation.

# 🗁 Recursive vs Iterative Solutions

Many recursive problems can also be solved using loops.

Recursive factorial:

```typescript
function factorialRecursive(n: number): number {
  if (
    !Number.isInteger(n) ||
    n < 0
  ) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  if (n === 0) {
    return 1;
  }

  return n * factorialRecursive(n - 1);
}
```

Iterative factorial:

```typescript
function factorialIterative(n: number): number {
  if (
    !Number.isInteger(n) ||
    n < 0
  ) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  let result = 1;

  for (let i = 2; i <= n; i++) {
    result *= i;
  }

  return result;
}
```

Comparison:

| Characteristic | Recursion | Iteration |
|---|---|---|
| Control mechanism | Function calls | Loops |
| State management | Call stack | Explicit variables |
| Stack usage | Usually \(O(d)\) | Often \(O(1)\) |
| Code structure | Often concise | Often straightforward |
| Deep execution | Stack overflow risk | Usually avoids recursive stack growth |
| Natural use cases | Trees, divide and conquer | Repetition and sequential processing |

Here, \(d\) represents the maximum recursion depth.

Recursion is not automatically slower or better than iteration. The appropriate choice depends on the problem structure, runtime constraints, and readability.

# 🗁 Recursion in Data Structures

Recursion is especially useful for hierarchical structures.

**Tree Traversal**

A tree node can be processed by recursively visiting its children.

```typescript
type TreeNode<T> = {
  value: T;
  children: TreeNode<T>[];
};

function traverse<T>(
  node: TreeNode<T>
): void {
  console.log(node.value);

  for (const child of node.children) {
    traverse(child);
  }
}
```

**Binary Tree Traversal**

```typescript
type BinaryNode<T> = {
  value: T;
  left: BinaryNode<T> | null;
  right: BinaryNode<T> | null;
};

function preorder<T>(
  node: BinaryNode<T> | null
): void {
  if (node === null) {
    return;
  }

  console.log(node.value);

  preorder(node.left);
  preorder(node.right);
}
```

Both examples demonstrate how recursion naturally follows hierarchical relationships.

# 🗁 Recursion in Algorithm Design

Recursion is a foundation for several important algorithmic techniques.

**Divide and Conquer**

Break a problem into smaller independent subproblems, solve them recursively, and combine their results.

Examples:

* Merge Sort.
* Quick Sort.
* Binary Search.

**Backtracking**

Explore possible choices recursively and reverse decisions when a path cannot produce a valid solution.

Examples:

* N-Queens.
* Sudoku solving.
* Maze solving.
* Permutation generation.

**Dynamic Programming**

Use recursive definitions to identify overlapping subproblems, then optimize repeated calculations through memoization or tabulation.

Examples:

* Fibonacci.
* Knapsack.
* Longest Common Subsequence.

These techniques will be explored in their dedicated sections.

# 🗁 Complexity Analysis

Recursive algorithms require analysis of both execution time and call-stack usage.

Consider:

```typescript
function sum(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + sum(n - 1);
}
```

For an input of size \(n\):

* There are \(n+1\) function invocations.
* Each invocation performs constant additional work.
* The maximum recursion depth is \(n+1\).

Therefore:

$$
T(n)=O(n)
$$

The recursive call stack requires:

$$
S(n)=O(n)
$$

The function performs linear work and consumes linear stack space.

For more complex recursive algorithms, recurrence relations are used to describe execution time.

# 🗁 Common Recursion Mistakes

* Forgetting the base case.
* Defining a base case that cannot be reached.
* Making recursive calls without reducing the problem.
* Incorrectly combining recursive results.
* Assuming recursive calls execute immediately to completion before the next statement.
* Ignoring call-stack memory usage.
* Using naive recursion for problems with overlapping subproblems.
* Passing unnecessary copied data into every recursive call.
* Assuming tail-recursive functions are automatically optimized.
* Using recursion for extremely deep inputs without considering runtime limits.

# 🗁 JavaScript and TypeScript Runtime Considerations

JavaScript engines impose implementation-dependent limits on recursive call depth.

Excessively deep recursion can produce a `RangeError`, commonly reported as maximum call stack size exceeded.

JavaScript does not provide a portable guarantee of proper tail-call optimization across common runtimes.

Consequently:

* Prefer iterative implementations for potentially enormous recursion depths.
* Use memoization when recursive subproblems overlap.
* Avoid unnecessary recursive data copying.
* Consider explicit stacks for deep tree and graph traversal.
* Test algorithms against realistic maximum input sizes.

# 🗁 When to Use Recursion

Recursion is a strong choice when:

* A problem naturally consists of smaller versions of itself.
* The input is hierarchical.
* Divide and conquer is appropriate.
* Backtracking is required.
* A recursive mathematical definition is clear.
* The expected recursion depth is manageable.

Iteration may be preferable when:

* Input size can produce extreme recursion depth.
* Constant auxiliary stack space is important.
* The problem is naturally sequential.
* An iterative implementation is simpler to maintain.

# 🗁 Practical Exercises

**Beginner**

* Print numbers from `1` to `n`.
* Print numbers from `n` to `1`.
* Calculate the sum of natural numbers.
* Calculate factorial.
* Calculate a Fibonacci number.
* Reverse a string recursively.
* Find the maximum element in an array.

**Intermediate**

* Calculate the greatest common divisor recursively.
* Implement recursive Binary Search.
* Check whether a string is a palindrome.
* Calculate the sum of array elements.
* Count occurrences of a target value.
* Traverse a binary tree.
* Calculate the height of a binary tree.

**Advanced**

* Implement Merge Sort recursively.
* Implement Quick Sort recursively.
* Generate all permutations of an array.
* Solve the Tower of Hanoi.
* Solve the N-Queens problem.
* Generate all subsets of a set.
* Implement a recursive maze solver.
* Build a memoized dynamic programming solution.

# 🗁 Key Takeaways

* Recursion solves problems through smaller instances of the same problem.
* A recursive function needs a base case and a recursive case.
* Each recursive call should make progress toward termination.
* Function invocations are tracked using the call stack.
* Recursive algorithms must account for stack-space complexity.
* Recursion is fundamental to tree traversal, divide and conquer, backtracking, and dynamic programming.
* Iteration can be preferable when recursion depth becomes too large.
* A strong recursive solution begins with a clear definition of the function's responsibility.
