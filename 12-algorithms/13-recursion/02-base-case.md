# Base Case in Recursion

A **base case** is the condition that stops a recursive function from calling itself. When the base case is reached, the function returns a result directly instead of making another recursive call.

Every terminating recursive function needs a reachable stopping condition. Without an appropriate base case, recursion continues until the runtime exhausts its call stack or encounters another resource limit.

Understanding base cases is essential for writing recursive algorithms that terminate correctly, avoid unnecessary calls, and handle boundary conditions reliably.

# 🗁 Why Base Cases Are Necessary

A recursive function repeatedly solves smaller or simpler versions of the same problem.

Eventually, it must reach a problem that can be solved without further recursion. That simplest problem is handled by the base case.

Consider calculating a factorial:

\[
n! = n \times (n-1)!
\]

The recursive definition eventually reaches:

\[
0! = 1
\]

The base case is therefore `n === 0`.

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

The recursive calls progress toward zero:

```mermaid
flowchart TD
    A["factorial(5)"] --> B["factorial(4)"]
    B --> C["factorial(3)"]
    C --> D["factorial(2)"]
    D --> E["factorial(1)"]
    E --> F["factorial(0)"]
    F --> G["Base case: return 1"]
```

Once the base case returns, the pending calls finish their calculations.

# 🗁 Anatomy of a Base Case

A recursive function generally contains three logical parts:

* **Base-case condition:** Determines whether the simplest problem has been reached.
* **Base-case result:** Returns the answer without another recursive call.
* **Recursive step:** Reduces the problem and calls the function again.

```typescript
function sumTo(n: number): number {
  // Base-case condition
  if (n === 0) {
    // Base-case result
    return 0;
  }

  // Recursive step
  return n + sumTo(n - 1);
}
```

For `sumTo(4)`:

\[
4 + 3 + 2 + 1 + 0 = 10
\]

The base case returns zero, allowing every pending call to calculate its result.

# 🗁 Types of Base Cases

### 🖆 Zero-Based Base Case

A zero-based base case stops recursion when a numeric value reaches zero.

```typescript
function countDown(n: number): void {
  if (n === 0) {
    console.log("Finished");
    return;
  }

  console.log(n);
  countDown(n - 1);
}

countDown(3);

// 3
// 2
// 1
// Finished
```

This pattern is common in countdowns, factorial calculations, and problems involving decreasing numeric values.

### 🖆 One-Based Base Case

Some recursive definitions naturally stop at one rather than zero.

```typescript
function factorialOneBased(n: number): number {
  if (n === 1) {
    return 1;
  }

  return n * factorialOneBased(n - 1);
}

console.log(factorialOneBased(5)); // 120
```

This implementation assumes `n` is a positive integer. It does not handle zero or negative values correctly.

A more complete factorial implementation should define the zero case and validate its input.

### 🖆 Empty-Input Base Case

Recursive algorithms that process arrays, strings, or collections often stop when no elements remain.

```typescript
function sumArray(values: number[], index = 0): number {
  if (index >= values.length) {
    return 0;
  }

  return values[index] + sumArray(values, index + 1);
}

console.log(sumArray([10, 20, 30])); // 60
console.log(sumArray([])); // 0
```

The condition `index >= values.length` handles both an empty array and the point at which traversal reaches the end.

### 🖆 Single-Element Base Case

Some algorithms can solve a problem directly when only one element remains.

```typescript
function findMaximum(values: number[], index = 0): number {
  if (values.length === 0) {
    throw new Error("Array must not be empty");
  }

  if (index === values.length - 1) {
    return values[index];
  }

  const remainingMaximum = findMaximum(values, index + 1);

  return Math.max(values[index], remainingMaximum);
}

console.log(findMaximum([4, 9, 2, 7])); // 9
```

The final element becomes the initial maximum. Each pending call compares its own element with the maximum returned by the remaining recursive calls.

### 🖆 Structural Base Case

Recursive algorithms involving trees and nested structures often stop when a reference or child node does not exist.

```typescript
type TreeNode = {
  value: number;
  left: TreeNode | null;
  right: TreeNode | null;
};

function sumTree(node: TreeNode | null): number {
  if (node === null) {
    return 0;
  }

  return (
    node.value +
    sumTree(node.left) +
    sumTree(node.right)
  );
}
```

The `null` node is the base case. It represents an empty subtree.

This pattern is fundamental to tree traversal, tree height calculation, and recursive search.

# 🗁 Designing Correct Base Cases

A base case should be designed together with the recursive step. The stopping condition must match the way the problem is reduced.

### 🖆 Identify the Simplest Valid Problem

Ask which smallest version of the problem can be solved directly.

Examples:

| Problem | Typical base case |
|---|---|
| Factorial | `n === 0` |
| Sum of an array | `index >= length` |
| Linked-list traversal | `node === null` |
| Tree traversal | `node === null` |
| Binary search | Search interval is empty |
| Fibonacci | `n === 0` or `n === 1` |
| String processing | Index reaches string length |

The base case is not necessarily an empty input. It is the simplest state for which the result is already known.

### 🖆 Ensure the Recursive Step Moves Toward the Base Case

Every recursive call should make measurable progress toward a stopping condition.

For example:

```typescript
function printNumbers(n: number): void {
  if (n <= 0) {
    return;
  }

  console.log(n);
  printNumbers(n - 1);
}
```

The value of `n` decreases by one in every call, so positive integer inputs eventually reach the base case.

A recursive function that repeatedly calls itself with the same state does not make progress:

```typescript
function invalidRecursion(n: number): void {
  if (n === 0) {
    return;
  }

  invalidRecursion(n);
}
```

For any nonzero input, the function repeats the same call indefinitely.

### 🖆 Cover All Valid Boundary Conditions

A base case must account for every valid input that can terminate the recursive process.

Consider Fibonacci numbers:

\[
F(n) =
\begin{cases}
0 & n = 0 \\
1 & n = 1 \\
F(n-1) + F(n-2) & n > 1
\end{cases}
\]

Both zero and one are base cases.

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

console.log(fibonacci(6)); // 8
```

Handling only one of these base cases would leave some valid recursive paths without a stopping condition.

# 🗁 Multiple Base Cases

A recursive function can have more than one base case.

This is common when a problem has multiple simplest states.

### 🖆 Fibonacci Example

```typescript
function fibonacci(n: number): number {
  if (n < 0 || !Number.isInteger(n)) {
    throw new Error("Invalid input");
  }

  if (n === 0) {
    return 0;
  }

  if (n === 1) {
    return 1;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

The function stops when `n` reaches either zero or one.

### 🖆 Recursive Binary Search

Binary search stops when the search interval becomes empty or the target is found.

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

  const middle = Math.floor((left + right) / 2);

  if (values[middle] === target) {
    return middle;
  }

  if (target < values[middle]) {
    return binarySearch(values, target, left, middle - 1);
  }

  return binarySearch(values, target, middle + 1, right);
}

console.log(binarySearch([2, 4, 6, 8, 10], 8)); // 3
console.log(binarySearch([2, 4, 6, 8, 10], 7)); // -1
```

There are two terminal outcomes:

* `left > right`: The target does not exist in the current interval.
* The middle element equals the target: The search succeeds.

The array must be sorted for binary search to work correctly.

# 🗁 Base Cases in Common Data Structures

### 🖆 Linked Lists

A linked-list traversal typically stops when the current node is `null`.

```typescript
type ListNode = {
  value: number;
  next: ListNode | null;
};

function printList(node: ListNode | null): void {
  if (node === null) {
    return;
  }

  console.log(node.value);
  printList(node.next);
}
```

### 🖆 Binary Trees

Tree algorithms commonly use `null` as the base case.

```typescript
function countNodes(node: TreeNode | null): number {
  if (node === null) {
    return 0;
  }

  return (
    1 +
    countNodes(node.left) +
    countNodes(node.right)
  );
}
```

### 🖆 Nested Arrays

A recursive function processing nested arrays may stop when it encounters a primitive value rather than another array.

```typescript
type NestedNumber = number | NestedNumber[];

function flatten(values: NestedNumber[]): number[] {
  const result: number[] = [];

  function visit(items: NestedNumber[]): void {
    for (const item of items) {
      if (Array.isArray(item)) {
        visit(item);
      } else {
        result.push(item);
      }
    }
  }

  visit(values);

  return result;
}

console.log(flatten([1, [2, [3, 4]], 5]));
// [1, 2, 3, 4, 5]
```

Here, the recursive condition is based on the structure of each element. Primitive numbers require no further recursive processing.

# 🗁 Common Base Case Mistakes

### 🖆 Missing Base Case

Without a stopping condition, recursive calls can continue indefinitely.

```typescript
function broken(n: number): number {
  return n + broken(n - 1);
}
```

The function never returns a result for ordinary finite inputs because it never reaches a terminating condition.

### 🖆 Incorrect Base Case Condition

A condition that does not match the recursive progression may never be reached.

```typescript
function brokenCountDown(n: number): void {
  if (n === 10) {
    return;
  }

  brokenCountDown(n - 1);
}
```

Starting from zero moves away from ten. The recursion does not terminate through the intended base case.

### 🖆 Incorrect Base Case Result

A function can terminate but still return an incorrect answer.

```typescript
function sumTo(n: number): number {
  if (n === 0) {
    return 1; // Incorrect
  }

  return n + sumTo(n - 1);
}
```

The base case should return zero because zero contributes nothing to a sum.

### 🖆 Incorrect Boundary Comparison

Using `index === length` may be insufficient if the recursive step can move beyond the boundary.

```typescript
function process(
  values: number[],
  index: number
): void {
  if (index >= values.length) {
    return;
  }

  console.log(values[index]);
  process(values, index + 1);
}
```

The `>=` condition safely handles an index at or beyond the array boundary.

### 🖆 Unhandled Invalid Inputs

A base case does not automatically validate input.

```typescript
function factorial(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("Factorial requires a non-negative integer");
  }

  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}
```

Input validation and recursion termination are separate responsibilities. Validate the input domain before starting recursive computation when invalid values are not meaningful.

# 🗁 Base Case and Correctness

A useful way to reason about recursive correctness is mathematical induction.

### 🖆 Base-Case Correctness

First, prove that the function returns the correct result for its simplest input.

For factorial:

\[
0! = 1
\]

The implementation returns one when `n` is zero, so the base case is correct.

### 🖆 Recursive-Case Correctness

Next, assume the recursive function correctly solves a smaller input.

For factorial, assume:

\[
factorial(n-1) = (n-1)!
\]

The recursive implementation calculates:

\[
n \times factorial(n-1)
\]

Therefore:

\[
n \times (n-1)! = n!
\]

The recursive step produces the correct result if the smaller problem is correct.

### 🖆 Termination

Finally, prove that repeated recursive calls eventually reach the base case.

For factorial, the argument decreases by one on each call:

\[
n,\ n-1,\ n-2,\ \ldots,\ 1,\ 0
\]

For a non-negative integer input, this sequence reaches zero after a finite number of calls.

Together, these arguments establish correctness and termination for the factorial implementation.

# 🗁 Base Case Performance Considerations

The base case influences the number of recursive calls, but the overall complexity also depends on the recursive branching factor and work performed in each call.

For a simple factorial implementation:

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}
```

| Metric | Complexity |
|---|---|
| Number of recursive calls | O(n) |
| Total time | O(n) |
| Call stack space | O(n) |
| Base-case execution | O(1) |

For recursive Fibonacci, there are two recursive branches for most calls. Its simple implementation has exponential time complexity even though its base cases are constant-time.

The existence of a correct base case does not guarantee an efficient algorithm.

# 🗁 Practical Guidelines

* Define the base case before implementing the recursive step.
* Make sure every valid recursive path can reach a base case.
* Ensure every recursive call makes measurable progress.
* Use the simplest valid state as the stopping condition.
* Handle multiple terminal states when the problem requires them.
* Keep input validation separate from normal termination logic.
* Check empty collections, single-element collections, and boundary indices.
* Return the correct identity value for the operation, such as zero for addition and one for multiplication.
* Consider call stack depth when recursion may process large inputs.
* Test both base cases and values immediately adjacent to them.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Write a recursive function that prints numbers from `n` down to one.
* Calculate the sum of integers from zero to `n`.
* Calculate factorial using a zero-based base case.
* Count the elements in an array recursively.
* Reverse a string using recursion and an appropriate stopping condition.

### 🖆 Intermediate Exercises

* Implement recursive binary search with an empty-interval base case.
* Find the maximum value in an array recursively.
* Calculate Fibonacci numbers using two base cases.
* Count the nodes in a binary tree.
* Determine whether a string is a palindrome recursively.

### 🖆 Advanced Exercises

* Implement recursive depth-first search for a graph.
* Flatten an arbitrarily nested array.
* Calculate the height of a binary tree.
* Generate all subsets of a given array.
* Solve the Tower of Hanoi problem and identify its base case.

# 🗁 Key Takeaways

* A base case is the stopping condition of a recursive function.
* It returns a result without making another recursive call.
* Recursive functions can have one or multiple base cases.
* The base case must match the recursive step's progression.
* A correct base case is necessary for termination, but input validation may still be required.
* Mathematical induction provides a useful framework for proving recursive correctness.
* Base cases influence algorithm behavior, but overall performance depends on the entire recursive structure.
