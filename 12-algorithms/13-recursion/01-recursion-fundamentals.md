# Recursion Fundamentals

Recursion is a fundamental algorithm design technique in which a function solves a problem by reducing it to smaller instances of the same problem.

A recursive algorithm does not necessarily repeat the same operation on identical data. Instead, each recursive call processes a smaller input, a shorter sequence, a smaller range, or a simpler state.

Understanding recursion fundamentals requires learning how to:

* Define a recursive function.
* Identify base and recursive cases.
* Reduce a problem correctly.
* Understand recursive execution.
* Trace function calls and return values.
* Analyze time and space complexity.
* Recognize when recursion is appropriate.

# 🗁 Recursive Function

A recursive function is a function that calls itself directly or indirectly.

Example:

```typescript
function printNumbers(n: number): void {
  if (n === 0) {
    return;
  }

  console.log(n);

  printNumbers(n - 1);
}

printNumbers(5);
```

Output:

```text
5
4
3
2
1
```

Each invocation receives a smaller value until the function reaches its stopping condition.

# 🗁 Recursive Problem Structure

A recursive problem generally contains two parts.

**Base Case**

The simplest possible input whose result can be determined directly without another recursive call.

**Recursive Case**

The part that reduces the current problem and calls the function again.

A general recursive definition is:

\[
f(n)=
\begin{cases}
baseResult & \text{if } baseCondition(n)\\
combine(n,f(smallerInput)) & \text{otherwise}
\end{cases}
$$

The exact structure depends on the problem.

For example, factorial is defined as:

\[
factorial(n)=
\begin{cases}
1 & n=0\\
n\times factorial(n-1) & n>0
\end{cases}
$$

# 🗁 Base Case

The base case terminates recursive calls.

Without a reachable base case, a recursive function may continue calling itself until the runtime exhausts its call stack.

Example:

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}
```

For `factorial(0)`, the function immediately returns `1`.

For positive integers, the function continues reducing the input.

A robust implementation should also validate its input:

```typescript
function factorialSafe(n: number): number {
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

  return n * factorialSafe(n - 1);
}
```

Input validation and base-case handling serve different purposes:

* Validation rejects unsupported inputs.
* The base case terminates valid recursive execution.

# 🗁 Recursive Case

The recursive case describes how to solve the current problem using a smaller instance.

Consider calculating the sum of natural numbers:

\[
S(n)=1+2+\cdots+n
$$

The recursive relationship is:

\[
S(n)=n+S(n-1)
$$

The base case is:

\[
S(0)=0
$$

Implementation:

```typescript
function sumNaturalNumbers(n: number): number {
  if (
    !Number.isInteger(n) ||
    n < 0
  ) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  if (n === 0) {
    return 0;
  }

  return n + sumNaturalNumbers(n - 1);
}

console.log(sumNaturalNumbers(5));
// 15
```

The recursive case performs two operations:

1. Reduce the problem from `n` to `n - 1`.
2. Add the current value to the result of the smaller problem.

# 🗁 Progress Toward Termination

Every recursive call must make progress toward a reachable base case.

For decreasing integer recursion:

\[
n\rightarrow n-1\rightarrow n-2\rightarrow\cdots\rightarrow0
$$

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

The argument decreases on every recursive call.

A problematic implementation:

```typescript
function infiniteRecursion(n: number): void {
  console.log(n);

  infiniteRecursion(n);
}
```

The input never changes, and there is no base case.

Another problematic implementation:

```typescript
function incorrectRecursion(n: number): void {
  if (n === 0) {
    return;
  }

  incorrectRecursion(n + 1);
}
```

For a positive starting value, the input moves away from the base case.

A correct recursive design must establish a decreasing measure or another argument that guarantees termination.

# 🗁 Recursive Execution Flow

Consider the following function:

```typescript
function calculateSum(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + calculateSum(n - 1);
}

console.log(calculateSum(4));
```

Execution proceeds through nested calls.

```mermaid
flowchart TD
    A["calculateSum(4)"] --> B["calculateSum(3)"]
    B --> C["calculateSum(2)"]
    C --> D["calculateSum(1)"]
    D --> E["calculateSum(0)"]
    E --> F["Return 0"]
    F --> G["Return 1 + 0 = 1"]
    G --> H["Return 2 + 1 = 3"]
    H --> I["Return 3 + 3 = 6"]
    I --> J["Return 4 + 6 = 10"]
```

The function first reaches the base case, then evaluates pending expressions while returning through the call stack.

# 🗁 Call Stack Fundamentals

The call stack tracks active function invocations.

Each invocation has its own execution context, including:

* Parameters.
* Local variables.
* Return location.
* Current execution state.

For recursive execution, multiple invocations of the same function can exist simultaneously.

Example:

```typescript
function trace(n: number): void {
  if (n === 0) {
    return;
  }

  trace(n - 1);
}
```

Calling `trace(3)` produces this conceptual stack:

```text
Bottom of stack

trace(3)
trace(2)
trace(1)
trace(0)

Top of stack
```

When `trace(0)` returns, its stack frame is removed. Execution then resumes inside `trace(1)`, followed by `trace(2)` and `trace(3)`.

This process is called stack unwinding.

# 🗁 Recursive Call Tree

A recursive call tree represents the branching structure of recursive function invocations.

Consider Fibonacci:

\[
F(n)=F(n-1)+F(n-2)
$$

With:

\[
F(0)=0,\qquad F(1)=1
$$

For `fibonacci(4)`, the call structure is:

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

Notice that `fib(2)` is calculated more than once.

This repeated work is a characteristic of naive recursive Fibonacci and motivates memoization and dynamic programming.

# 🗁 Types of Recursive Calls

Recursive calls can be organized according to how many recursive invocations occur within a function.

**Single Recursion**

A function makes one recursive call.

```typescript
function singleRecursion(n: number): number {
  if (n <= 0) {
    return 0;
  }

  return n + singleRecursion(n - 1);
}
```

**Multiple Recursion**

A function makes multiple recursive calls.

```typescript
function fibonacci(n: number): number {
  if (n < 0 || !Number.isInteger(n)) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  if (n <= 1) {
    return n;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

**Nested Recursion**

A recursive call can appear as an argument to another recursive call.

```typescript
function nestedRecursion(n: number): number {
  if (n > 100) {
    return n - 10;
  }

  return nestedRecursion(
    nestedRecursion(n + 11)
  );
}
```

Nested recursion is less common in everyday application code but appears in theoretical examples and specialized algorithms.

# 🗁 Recursion with Multiple Parameters

A recursive function can use multiple parameters to represent its current state.

Example: calculate the sum of an array using an index.

```typescript
function arraySum(
  numbers: readonly number[],
  index: number = 0
): number {
  if (index >= numbers.length) {
    return 0;
  }

  return (
    numbers[index] +
    arraySum(numbers, index + 1)
  );
}

console.log(arraySum([2, 4, 6, 8]));
// 20
```

Here:

* `numbers` stores the input collection.
* `index` identifies the current element.
* The recursive call advances to the next position.

This approach avoids creating a new array at every recursive step.

# 🗁 Recursion with Return Values

Recursive functions can return values that are combined as calls unwind.

Example:

```typescript
function power(
  base: number,
  exponent: number
): number {
  if (
    !Number.isInteger(exponent) ||
    exponent < 0
  ) {
    throw new RangeError(
      "Exponent must be a non-negative integer."
    );
  }

  if (exponent === 0) {
    return 1;
  }

  return base * power(base, exponent - 1);
}

console.log(power(2, 4));
// 16
```

The recursive result is multiplied by the current base during stack unwinding.

Not every recursive function needs to return a value. Some perform operations such as printing, modifying a structure, or collecting results in a shared accumulator.

# 🗁 Recursion with Accumulators

An accumulator carries intermediate results between recursive calls.

Example:

```typescript
function factorialWithAccumulator(
  n: number,
  accumulator: number = 1
): number {
  if (
    !Number.isInteger(n) ||
    n < 0
  ) {
    throw new RangeError(
      "Input must be a non-negative integer."
    );
  }

  if (n === 0) {
    return accumulator;
  }

  return factorialWithAccumulator(
    n - 1,
    accumulator * n
  );
}

console.log(
  factorialWithAccumulator(5)
);

// 120
```

The accumulator stores the multiplication result instead of leaving multiplication operations pending during stack unwinding.

This is a tail-recursive structure, although JavaScript runtimes do not generally guarantee tail-call optimization.

# 🗁 Recursion and Input Reduction

A useful way to design recursion is to identify how the input becomes smaller.

Common reduction strategies include:

| Reduction Strategy | Example |
|---|---|
| Decrease by one | Factorial |
| Increase an index | Array traversal |
| Divide by two | Binary Search |
| Reduce a range | Merge Sort |
| Remove one node | Linked-list traversal |
| Reduce a tree | Tree traversal |
| Reduce remaining choices | Backtracking |

The reduction strategy should match the mathematical or structural properties of the problem.

# 🗁 Recursion and Correctness

A recursive algorithm can be reasoned about using mathematical induction.

The general reasoning process has three parts.

**Base Case**

Show that the algorithm produces the correct result for the smallest supported input.

**Inductive Hypothesis**

Assume that the recursive function correctly solves a smaller valid input.

**Inductive Step**

Show that using the smaller result produces the correct result for the current input.

For factorial:

\[
factorial(0)=1
$$

Assume:

\[
factorial(n-1)=(n-1)!
$$

Then:

\[
factorial(n)=n\times factorial(n-1)
$$

Therefore:

\[
factorial(n)=n\times(n-1)!=n!
$$

This reasoning helps establish both the correctness of the base case and the recursive relationship.

# 🗁 Time Complexity Fundamentals

Recursive algorithms often require recurrence relations to describe their running time.

For factorial:

\[
T(n)=T(n-1)+O(1)
$$

Expanding the recurrence:

\[
T(n)=O(1)+O(1)+\cdots+O(1)
$$

There are approximately \(n\) recursive levels.

Therefore:

\[
T(n)=O(n)
$$

For recursive Binary Search:

\[
T(n)=T(n/2)+O(1)
$$

The problem size is halved on each recursive call.

Therefore:

\[
T(n)=O(\log n)
$$

For naive Fibonacci:

\[
T(n)=T(n-1)+T(n-2)+O(1)
$$

The number of calls grows exponentially:

\[
T(n)=O(2^n)
$$

The exact growth is bounded more tightly by the Fibonacci sequence, but \(O(2^n)\) is a valid upper bound.

# 🗁 Space Complexity Fundamentals

Recursive algorithms consume stack space for active function invocations.

If the maximum recursion depth is \(d\), the call stack generally requires:

\[
S(n)=O(d)
$$

Examples:

| Algorithm | Maximum Recursion Depth | Stack Space |
|---|---:|---:|
| Factorial | \(n\) | \(O(n)\) |
| Recursive Binary Search | \(\log n\) | \(O(\log n)\) |
| Recursive array traversal | \(n\) | \(O(n)\) |
| Balanced tree traversal | \(\log n\) | \(O(\log n)\) |
| Skewed tree traversal | \(n\) | \(O(n)\) |
| Naive Fibonacci | \(n\) | \(O(n)\) |

For recursive algorithms, distinguish between:

* Total number of recursive calls.
* Maximum number of simultaneously active calls.

These measurements are different. Naive Fibonacci makes exponentially many calls but has only linear maximum recursion depth.

# 🗁 Recursion vs Iteration

Recursion and iteration are alternative control-flow strategies.

Recursive implementation:

```typescript
function sumRecursive(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + sumRecursive(n - 1);
}
```

Iterative implementation:

```typescript
function sumIterative(n: number): number {
  let result = 0;

  for (let i = 1; i <= n; i++) {
    result += i;
  }

  return result;
}
```

Comparison:

| Characteristic | Recursion | Iteration |
|---|---|---|
| Repetition | Function calls | Loops |
| State | Call stack and parameters | Variables and data structures |
| Termination | Base case | Loop condition |
| Deep execution | Can exhaust call stack | Usually avoids recursive stack growth |
| Hierarchical problems | Often natural | May require explicit stacks or queues |
| Memory overhead | Depends on call depth | Often lower |

# 🗁 When Recursion Is Appropriate

Recursion is especially useful when:

* A problem has a natural recursive definition.
* A tree or hierarchical structure must be traversed.
* A problem can be divided into smaller instances.
* Backtracking is required.
* The recursion depth is manageable.
* A recursive implementation is clearer than an iterative alternative.

Consider iteration or an explicit stack when:

* Input depth can be extremely large.
* Runtime stack limits are restrictive.
* The algorithm is naturally sequential.
* A loop is simpler and easier to maintain.

# 🗁 Practical Exercises

**Beginner**

* Print numbers from `1` to `n`.
* Print numbers from `n` to `1`.
* Calculate factorial.
* Calculate the sum of natural numbers.
* Calculate a Fibonacci number.
* Find the maximum value in an array.
* Reverse a string recursively.

**Intermediate**

* Calculate the greatest common divisor.
* Implement recursive Binary Search.
* Check whether a string is a palindrome.
* Calculate the sum of an array.
* Count occurrences of a value.
* Find the height of a binary tree.
* Traverse a nested object structure.

**Advanced**

* Implement recursive Merge Sort.
* Implement recursive Quick Sort.
* Generate all permutations.
* Generate all subsets.
* Solve the Tower of Hanoi.
* Solve the N-Queens problem.
* Implement a recursive maze solver.
* Compare naive Fibonacci with memoized Fibonacci.

# 🗁 Key Takeaways

* Recursion solves a problem through smaller instances of the same problem.
* A recursive function needs a base case and a recursive case.
* Each recursive call must make progress toward termination.
* The call stack stores active recursive function invocations.
* Recursive execution includes both the call phase and stack-unwinding phase.
* Multiple recursive calls can create branching call trees.
* Accumulators can carry intermediate results between recursive calls.
* Mathematical induction provides a useful framework for proving recursive correctness.
* Time complexity depends on the number and cost of recursive calls.
* Stack-space complexity depends on maximum recursion depth.
