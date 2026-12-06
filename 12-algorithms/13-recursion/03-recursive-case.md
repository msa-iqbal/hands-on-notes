# Recursive Case

The **recursive case** is the part of a recursive function that reduces a problem into one or more smaller subproblems and calls the same function to solve them.

A recursive algorithm typically combines two essential components:

* **Base case:** Stops recursion when the problem reaches a directly solvable state.
* **Recursive case:** Makes progress toward the base case by solving a smaller version of the original problem.

The recursive case defines how a problem is broken down. Its design determines whether recursion terminates, whether the result is correct, and how much computational work is required.

# 🗁 Understanding the Recursive Case

Consider calculating the sum of all integers from one to `n`.

The mathematical definition is:

\[
S(n) =
\begin{cases}
0 & n = 0 \\
n + S(n-1) & n > 0
\end{cases}
\]

The base case is \(S(0)=0\).

The recursive case is:

\[
S(n)=n+S(n-1)
\]

The problem becomes smaller because the function calculates the sum up to `n - 1` instead of solving the entire problem again.

```typescript
function sumTo(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + sumTo(n - 1);
}

console.log(sumTo(5)); // 15
```

For `sumTo(5)`, the recursive calls are:

```mermaid
flowchart TD
    A["sumTo(5)"] --> B["5 + sumTo(4)"]
    B --> C["4 + sumTo(3)"]
    C --> D["3 + sumTo(2)"]
    D --> E["2 + sumTo(1)"]
    E --> F["1 + sumTo(0)"]
    F --> G["Base case returns 0"]
```

Each recursive call reduces the argument by one. Once the base case returns, the pending additions are evaluated.

# 🗁 Anatomy of a Recursive Case

A well-designed recursive case has several important properties.

### 🖆 Problem Reduction

The recursive call should solve a smaller or simpler version of the original problem.

For example:

```typescript
function countdown(n: number): void {
  if (n <= 0) {
    return;
  }

  console.log(n);
  countdown(n - 1);
}
```

The input decreases with every call:

\[
n \rightarrow n-1 \rightarrow n-2
\]

This is a clear reduction strategy.

Other reduction strategies include:

* Removing one element from a collection.
* Dividing an interval into smaller intervals.
* Moving from a node to its children.
* Reducing the number of unresolved choices.
* Processing one character at a time.

### 🖆 Recursive Call

The recursive case calls the same function with a reduced problem.

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}
```

The call `factorial(n - 1)` is recursive because it invokes the same function with a smaller argument.

### 🖆 Combining Results

Some recursive algorithms must combine the results returned by smaller subproblems.

In factorial:

\[
n! = n \times (n-1)!
\]

In array summation:

\[
S(i) = A[i] + S(i+1)
\]

In tree traversal:

\[
count(node) = 1 + count(left) + count(right)
\]

The combining operation depends on the problem being solved.

# 🗁 Types of Recursive Cases

### 🖆 Single Recursive Call

A function makes exactly one recursive call in each non-base execution.

```typescript
function sumArray(
  values: number[],
  index = 0
): number {
  if (index >= values.length) {
    return 0;
  }

  return values[index] + sumArray(values, index + 1);
}
```

Each call processes one element and delegates the remaining elements to the next call.

This pattern is useful for:

* Array traversal.
* Linked-list traversal.
* String processing.
* Factorial calculations.
* Linear recursive algorithms.

For an array containing `n` elements, this implementation performs O(n) calls and uses O(n) call stack space.

### 🖆 Multiple Recursive Calls

A function may make more than one recursive call for a single problem.

```typescript
function fibonacci(n: number): number {
  if (n === 0) {
    return 0;
  }

  if (n === 1) {
    return 1;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

The recursive case creates two subproblems:

* Calculate `fibonacci(n - 1)`.
* Calculate `fibonacci(n - 2)`.

The results are combined using addition.

```mermaid
flowchart TD
    A["fib(4)"] --> B["fib(3)"]
    A --> C["fib(2)"]
    B --> D["fib(2)"]
    B --> E["fib(1)"]
    C --> F["fib(1)"]
    C --> G["fib(0)"]
    D --> H["fib(1)"]
    D --> I["fib(0)"]
```

The same subproblems are calculated repeatedly. This creates exponential time complexity in the naive implementation.

Memoization or dynamic programming can avoid repeated calculations.

### 🖆 Divide-and-Conquer Recursive Calls

Divide-and-conquer algorithms divide a problem into smaller independent subproblems, solve them recursively, and combine their results.

Merge Sort is a classic example.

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
      result.push(left[i]);
      i++;
    } else {
      result.push(right[j]);
      j++;
    }
  }

  while (i < left.length) {
    result.push(left[i]);
    i++;
  }

  while (j < right.length) {
    result.push(right[j]);
    j++;
  }

  return result;
}

console.log(mergeSort([8, 3, 5, 1, 9, 2]));
// [1, 2, 3, 5, 8, 9]
```

The recursive case divides the array into two halves.

The base case handles arrays containing zero or one element because they are already sorted.

The `merge` function combines the sorted results.

For this implementation:

| Metric | Complexity |
|---|---|
| Time | O(n log n) |
| Auxiliary space | O(n) |
| Recursion depth | O(log n) |

The array slices and merge output contribute to the auxiliary memory usage.

# 🗁 Recursive Case Patterns

### 🖆 Decreasing Input

The recursive function reduces a numeric argument until it reaches a boundary.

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

console.log(power(2, 4)); // 16
```

The exponent decreases by one during each recursive call.

This direct implementation performs O(exponent) multiplications and uses O(exponent) stack space.

### 🖆 Increasing Index

A recursive function can advance through a collection using an index.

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

The recursive case processes the current element and advances to the next index.

### 🖆 Shrinking a Search Interval

Binary search reduces the interval in which a target can exist.

```typescript
function recursiveBinarySearch(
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
    return recursiveBinarySearch(
      values,
      target,
      left,
      middle - 1
    );
  }

  return recursiveBinarySearch(
    values,
    target,
    middle + 1,
    right
  );
}
```

The recursive case discards approximately half of the remaining search interval.

For a sorted array:

* Time complexity: O(log n).
* Call stack space: O(log n).

### 🖆 Traversing Child Nodes

Tree algorithms recursively process child nodes.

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

The recursive case visits the current node's left and right subtrees.

The order is:

1. Current node.
2. Left subtree.
3. Right subtree.

This is preorder traversal.

The recursive case is determined by the structure of the data rather than a numeric decrement.

# 🗁 Multiple Recursive Calls and Recursion Trees

When a recursive function creates multiple recursive calls, its execution can be represented as a recursion tree.

Consider:

\[
T(n)=2T(n/2)+O(n)
\]

This describes an algorithm that:

* Divides a problem into two subproblems.
* Each subproblem has approximately half the original size.
* Performs O(n) work to combine the results.

The recursion tree for a problem of size eight has three levels of recursive division:

```mermaid
flowchart TD
    A["Problem size 8"] --> B["Problem size 4"]
    A --> C["Problem size 4"]
    B --> D["Problem size 2"]
    B --> E["Problem size 2"]
    C --> F["Problem size 2"]
    C --> G["Problem size 2"]
    D --> H["Problem size 1"]
    D --> I["Problem size 1"]
    E --> J["Problem size 1"]
    E --> K["Problem size 1"]
    F --> L["Problem size 1"]
    F --> M["Problem size 1"]
    G --> N["Problem size 1"]
    G --> O["Problem size 1"]
```

The recursion depth is O(log n), and the total work across each level is O(n).

Therefore:

\[
T(n)=O(n\log n)
\]

Recursion trees are useful for understanding the cost of algorithms with multiple recursive calls.

# 🗁 Returning Results from Recursive Calls

A recursive function can return the result of a recursive call directly or perform additional work before returning.

### 🖆 Direct Return

```typescript
function calculate(n: number): number {
  if (n === 0) {
    return 0;
  }

  return calculate(n - 1);
}
```

The result of the recursive call is returned directly.

### 🖆 Return After Combining

```typescript
function sumTo(n: number): number {
  if (n === 0) {
    return 0;
  }

  const smallerSum = sumTo(n - 1);

  return n + smallerSum;
}
```

The current call waits for the recursive result, combines it with `n`, and returns the result.

### 🖆 Work Before and After Recursion

```typescript
function trace(n: number): void {
  if (n === 0) {
    console.log("Base case");
    return;
  }

  console.log("Before:", n);

  trace(n - 1);

  console.log("After:", n);
}

trace(3);
```

Output:

```text
Before: 3
Before: 2
Before: 1
Base case
After: 1
After: 2
After: 3
```

The statements before the recursive call execute while the call stack grows.

The statements after the recursive call execute while the call stack unwinds.

# 🗁 Correctness of the Recursive Case

A recursive algorithm must produce the correct result for every valid input, not just terminate.

Mathematical induction provides a useful way to reason about recursive correctness.

### 🖆 Base Case

Prove that the function returns the correct result for its simplest input.

For the sum of integers:

\[
S(0)=0
\]

The implementation must return zero for an input of zero.

### 🖆 Inductive Hypothesis

Assume the function correctly solves a smaller problem.

For the sum function, assume:

\[
S(n-1)=1+2+\cdots+(n-1)
\]

### 🖆 Inductive Step

The recursive case calculates:

\[
S(n)=n+S(n-1)
\]

Substituting the inductive hypothesis:

\[
S(n)=n+(1+2+\cdots+(n-1))
\]

Therefore:

\[
S(n)=1+2+\cdots+n
\]

The recursive case is correct if the smaller problem is correct.

### 🖆 Termination Argument

Correctness also requires the recursive process to terminate.

For this sum function, `n` decreases by one until zero.

A non-negative integer input therefore reaches the base case after a finite number of calls.

# 🗁 Common Recursive Case Mistakes

### 🖆 No Problem Reduction

A recursive function may call itself with exactly the same arguments.

```typescript
function broken(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + broken(n);
}
```

The input never approaches zero.

The recursive case must reduce the problem or otherwise guarantee progress.

### 🖆 Incorrect Reduction

A recursive step can reduce the input but still fail to reach the base case.

```typescript
function broken(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + broken(n + 1);
}
```

For a positive starting value, the argument increases indefinitely.

The direction of reduction must match the stopping condition.

### 🖆 Missing Recursive Result

A function may make a recursive call but fail to use its result.

```typescript
function brokenSum(n: number): number {
  if (n === 0) {
    return 0;
  }

  brokenSum(n - 1);

  return n;
}
```

This function returns only the current value instead of the sum.

The recursive result must be incorporated into the calculation.

### 🖆 Incorrect Subproblem

A recursive call may solve the wrong smaller problem.

For example, calculating factorial requires:

\[
n \times factorial(n-1)
\]

Calling `factorial(n - 2)` would skip values and produce incorrect results for the intended factorial definition.

### 🖆 Repeated Subproblem Calculation

Multiple recursive branches can calculate identical subproblems.

Naive Fibonacci is a common example:

```typescript
function fibonacci(n: number): number {
  if (n <= 1) {
    return n;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

The same values are calculated many times.

Memoization can store previously computed results and avoid repeated work.

# 🗁 Recursive Case and Time Complexity

The recursive case determines how many subproblems are created and how their sizes change.

| Pattern | Typical recurrence | Typical time complexity |
|---|---|---|
| One call, reduce by one | \(T(n)=T(n-1)+O(1)\) | O(n) |
| One call, halve input | \(T(n)=T(n/2)+O(1)\) | O(log n) |
| Two calls, reduce by one | \(T(n)=2T(n-1)+O(1)\) | O(2ⁿ) |
| Two calls, halve input | \(T(n)=2T(n/2)+O(n)\) | O(n log n) |
| Divide into two, constant combine | \(T(n)=2T(n/2)+O(1)\) | O(n) |

These are representative recurrence patterns. Actual complexity depends on the amount of work performed in each call, the number and size of subproblems, and the stopping conditions.

The recursion depth also affects stack memory:

* A linear chain of `n` calls typically uses O(n) stack space.
* Repeated halving typically produces O(log n) stack depth.
* Multiple recursive branches do not necessarily mean the same growth in maximum stack depth; depth depends on the longest path through the recursion tree.

# 🗁 Practical Design Checklist

Before implementing a recursive function, verify the following:

* Identify the smallest problem that can be solved directly.
* Define the base-case condition and its return value.
* Identify how the recursive case reduces the problem.
* Ensure every recursive call moves toward a base case.
* Decide whether one or multiple recursive calls are required.
* Determine how recursive results are combined.
* Verify that all valid input paths terminate.
* Analyze repeated work and recursion depth.
* Test boundary inputs and the smallest valid inputs.
* Consider an iterative implementation if recursion depth can become excessive.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Write a recursive function that calculates the sum of an array.
* Implement a recursive countdown.
* Calculate the power of a number using recursive multiplication.
* Count the occurrences of a target value in an array.
* Print the characters of a string in reverse order.

### 🖆 Intermediate Exercises

* Implement recursive binary search.
* Write Merge Sort and identify its recursive case.
* Calculate the height of a binary tree.
* Implement preorder, inorder, and postorder traversal.
* Find the greatest common divisor using the Euclidean algorithm.

### 🖆 Advanced Exercises

* Implement Quick Sort using recursive partitioning.
* Solve the Tower of Hanoi problem.
* Generate all permutations of an array.
* Implement recursive graph traversal.
* Optimize Fibonacci using memoization.
* Analyze the recurrence relation of a divide-and-conquer algorithm.

# 🗁 Key Takeaways

* The recursive case defines how a problem is reduced into smaller subproblems.
* A recursive case can make one or multiple recursive calls.
* Recursive results may be returned directly or combined with additional work.
* Divide-and-conquer algorithms use recursive decomposition and result combination.
* Every recursive path must make progress toward a valid base case.
* The recursive structure determines time complexity, recursion depth, and stack usage.
* Mathematical induction helps establish the correctness of recursive algorithms.
