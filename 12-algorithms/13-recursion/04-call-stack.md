# Call Stack in Recursion

The **call stack** is a runtime data structure that tracks active function calls. It stores information required to execute functions, preserve their local state, and return control to the correct execution point.

Recursion relies on the call stack because every recursive function call creates a new active invocation. Each invocation maintains its own parameters, local variables, and return position.

Understanding the call stack helps explain:

* How recursive functions execute.
* Why statements after recursive calls execute later.
* How recursive results return to previous calls.
* Why deeply recursive functions can cause stack overflow.
* How recursion depth affects memory usage.
* Why some recursive algorithms can be converted into iterative solutions.

# 🗁 What Is a Call Stack?

A call stack is a Last In, First Out (LIFO) structure.

The most recently called function is the first function to finish.

When a function calls another function:

1. The current function's execution is paused.
2. A new stack frame is created for the called function.
3. The new function executes.
4. When it returns, its stack frame is removed.
5. Execution resumes in the previous function.

This process is repeated for nested and recursive function calls.

```mermaid
flowchart TD
    A["Function A starts"] --> B["A calls Function B"]
    B --> C["B calls Function C"]
    C --> D["C completes and returns"]
    D --> E["B resumes and completes"]
    E --> F["A resumes and completes"]
```

# 🗁 Stack Frames

A **stack frame** is the runtime record associated with an active function invocation.

A frame generally contains information such as:

* Function parameters.
* Local variables.
* Return address or continuation information.
* Temporary execution state.
* Other runtime bookkeeping information.

The exact frame layout depends on the programming language, runtime, compiler, and execution environment.

Consider this function:

```typescript
function calculate(a: number, b: number): number {
  const result = a + b;

  return result;
}

console.log(calculate(10, 20));
```

When `calculate(10, 20)` executes, its invocation needs to preserve:

| Frame information | Example |
|---|---|
| Function | `calculate` |
| Parameter `a` | `10` |
| Parameter `b` | `20` |
| Local variable `result` | `30` |
| Return destination | The statement after the call |

After the function returns, its active invocation is removed from the call stack.

# 🗁 How the Call Stack Works in Recursion

Consider a recursive countdown:

```typescript
function countdown(n: number): void {
  if (n === 0) {
    console.log("Finished");
    return;
  }

  console.log(n);
  countdown(n - 1);
}

countdown(3);
```

The function calls itself with progressively smaller arguments.

Each call creates a separate invocation:

```mermaid
flowchart TD
    A["countdown(3)"] --> B["countdown(2)"]
    B --> C["countdown(1)"]
    C --> D["countdown(0)"]
    D --> E["Base case returns"]
```

The call stack grows as new invocations are created.

### 🖆 Stack Growth

When `countdown(3)` begins:

```text
Top
┌────────────────────┐
│ countdown(3)       │
└────────────────────┘
Bottom
```

After `countdown(3)` calls `countdown(2)`:

```text
Top
┌────────────────────┐
│ countdown(2)       │
├────────────────────┤
│ countdown(3)       │
└────────────────────┘
Bottom
```

After `countdown(2)` calls `countdown(1)`:

```text
Top
┌────────────────────┐
│ countdown(1)       │
├────────────────────┤
│ countdown(2)       │
├────────────────────┤
│ countdown(3)       │
└────────────────────┘
Bottom
```

After `countdown(1)` calls `countdown(0)`:

```text
Top
┌────────────────────┐
│ countdown(0)       │
├────────────────────┤
│ countdown(1)       │
├────────────────────┤
│ countdown(2)       │
├────────────────────┤
│ countdown(3)       │
└────────────────────┘
Bottom
```

The base case executes and returns. Its frame is removed, exposing the previous invocation.

### 🖆 Stack Unwinding

**Stack unwinding** is the process of returning from completed function calls and removing their frames.

For the countdown example, the order is:

```text
countdown(0) returns
countdown(1) returns
countdown(2) returns
countdown(3) returns
```

The most recently created frame is removed first.

```mermaid
flowchart TD
    A["countdown(3)"] --> B["countdown(2)"]
    B --> C["countdown(1)"]
    C --> D["countdown(0)"]
    D --> E["Return from countdown(0)"]
    E --> F["Return from countdown(1)"]
    F --> G["Return from countdown(2)"]
    G --> H["Return from countdown(3)"]
```

# 🗁 Execution Before and After Recursive Calls

Statements before and after a recursive call execute at different stages.

Consider:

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

### 🖆 Before the Recursive Call

The statements before the recursive call execute immediately.

```typescript
console.log("Before:", n);

trace(n - 1);
```

The function prints the current value and then pauses when it invokes the next recursive call.

### 🖆 After the Recursive Call

The statements after the recursive call cannot execute until that recursive invocation returns.

```typescript
trace(n - 1);

console.log("After:", n);
```

Each previous invocation resumes when the deeper call completes.

This behavior is useful for understanding:

* Recursive tree traversal.
* Postorder processing.
* Recursive expression evaluation.
* Backtracking.
* Divide-and-conquer algorithms.

# 🗁 Call Stack and Return Values

The call stack preserves the execution state needed to calculate and return values.

Consider factorial:

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

console.log(factorial(4)); // 24
```

The function does not know the final result immediately. Each invocation waits for the result of the next call.

### 🖆 Recursive Calls

The expression expands as follows:

\[
factorial(4)=4\times factorial(3)
\]

\[
factorial(3)=3\times factorial(2)
\]

\[
factorial(2)=2\times factorial(1)
\]

\[
factorial(1)=1\times factorial(0)
\]

\[
factorial(0)=1
\]

### 🖆 Returning Results

Once the base case returns one, the pending calculations complete:

\[
factorial(0)=1
\]

\[
factorial(1)=1\times1=1
\]

\[
factorial(2)=2\times1=2
\]

\[
factorial(3)=3\times2=6
\]

\[
factorial(4)=4\times6=24
\]

The call stack allows each invocation to retain its own value of `n` while waiting for the recursive result.

```mermaid
flowchart TD
    A["factorial(4) waits"] --> B["factorial(3) waits"]
    B --> C["factorial(2) waits"]
    C --> D["factorial(1) waits"]
    D --> E["factorial(0) returns 1"]
    E --> F["factorial(1) returns 1"]
    F --> G["factorial(2) returns 2"]
    G --> H["factorial(3) returns 6"]
    H --> I["factorial(4) returns 24"]
```

# 🗁 Call Stack and Recursion Depth

**Recursion depth** is the maximum number of simultaneously active recursive invocations along an execution path.

For example:

```typescript
function countDown(n: number): void {
  if (n <= 0) {
    return;
  }

  countDown(n - 1);
}

countDown(100);
```

For a positive integer `n`, the function creates approximately `n + 1` active invocations, including the base-case call.

Therefore:

\[
D(n)=O(n)
\]

The maximum call stack usage grows linearly with the input.

### 🖆 Linear Recursion Depth

A recursive function that decreases its argument by one usually has linear recursion depth.

```typescript
function linearRecursion(n: number): number {
  if (n <= 1) {
    return 1;
  }

  return n * linearRecursion(n - 1);
}
```

For input `n`, the maximum depth is O(n).

### 🖆 Logarithmic Recursion Depth

A recursive function that repeatedly halves its input usually has logarithmic recursion depth.

```typescript
function divideUntilOne(n: number): number {
  if (n <= 1) {
    return 1;
  }

  return divideUntilOne(Math.floor(n / 2));
}
```

The input decreases approximately as:

\[
n,\frac{n}{2},\frac{n}{4},\frac{n}{8},\ldots,1
\]

The number of recursive levels is O(log n).

### 🖆 Multiple Recursive Branches

Multiple recursive calls can create many total invocations without requiring all of them to remain active simultaneously.

Consider naive Fibonacci:

```typescript
function fibonacci(n: number): number {
  if (n <= 1) {
    return n;
  }

  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

The recursion tree contains exponentially many calls, but the maximum active depth follows the longest branch, which is O(n).

This distinction is important:

* Total recursive calls determine much of the time complexity.
* Maximum simultaneously active calls determine recursion stack depth.

# 🗁 Stack Overflow

A **stack overflow** occurs when a program exceeds the available call stack capacity.

Deep or unbounded recursion can cause this error.

```typescript
function infiniteRecursion(): void {
  infiniteRecursion();
}

infiniteRecursion();
```

The function never reaches a base case. Each recursive call creates another active invocation.

In JavaScript and TypeScript runtimes, this commonly results in a `RangeError` with a message such as `Maximum call stack size exceeded`.

### 🖆 Common Causes

* Missing base cases.
* Incorrect recursive conditions.
* Recursive calls that do not reduce the problem.
* Extremely deep recursion.
* Input sizes larger than the runtime's practical stack capacity.
* Cyclic structures without visited-state tracking.

### 🖆 Preventing Stack Overflow

Use the following strategies:

* Ensure every recursive path reaches a base case.
* Reduce the problem in every recursive call.
* Avoid unnecessarily deep recursive algorithms.
* Convert deep recursion to iteration when appropriate.
* Use an explicit stack for depth-first traversal when call stack limits are a concern.
* Track visited nodes when traversing potentially cyclic graphs.

Increasing the runtime's stack size is not a general solution. It may only delay the problem and can increase memory consumption.

# 🗁 Recursion Versus Iteration

Recursion uses function calls and the runtime call stack.

Iteration uses loops and generally stores its state in variables rather than creating a new function invocation for every step.

Both approaches can solve many of the same problems.

### 🖆 Recursive Factorial

```typescript
function recursiveFactorial(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n === 0) {
    return 1;
  }

  return n * recursiveFactorial(n - 1);
}
```

### 🖆 Iterative Factorial

```typescript
function iterativeFactorial(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  let result = 1;

  for (let i = 2; i <= n; i++) {
    result *= i;
  }

  return result;
}
```

### 🖆 Complexity Comparison

| Metric | Recursive | Iterative |
|---|---:|---:|
| Time | O(n) | O(n) |
| Auxiliary space | O(n) | O(1) |
| Function calls | O(n) | O(1) additional calls |
| State management | Call stack | Loop variables |

The iterative implementation avoids linear call stack growth.

For JavaScript and TypeScript, ordinary recursive calls are not guaranteed to receive tail-call optimization in typical execution environments. Therefore, recursive depth should be considered explicitly.

# 🗁 Simulating the Call Stack with an Explicit Stack

A recursive algorithm can often be converted into an iterative algorithm by managing an explicit stack.

Consider recursive depth-first search:

```typescript
function recursiveDFS(
  graph: Map<string, string[]>,
  start: string,
  visited = new Set<string>()
): void {
  if (visited.has(start)) {
    return;
  }

  visited.add(start);

  for (const neighbor of graph.get(start) ?? []) {
    recursiveDFS(graph, neighbor, visited);
  }
}
```

An iterative implementation uses an array as a stack:

```typescript
function iterativeDFS(
  graph: Map<string, string[]>,
  start: string
): string[] {
  const visited = new Set<string>();
  const stack = [start];
  const result: string[] = [];

  while (stack.length > 0) {
    const vertex = stack.pop()!;

    if (visited.has(vertex)) {
      continue;
    }

    visited.add(vertex);
    result.push(vertex);

    const neighbors = graph.get(vertex) ?? [];

    for (let i = neighbors.length - 1; i >= 0; i--) {
      if (!visited.has(neighbors[i])) {
        stack.push(neighbors[i]);
      }
    }
  }

  return result;
}
```

The iterative version manages traversal state explicitly rather than relying on nested function calls.

The reverse neighbor insertion preserves a traversal order similar to the recursive implementation for the same adjacency-list order, assuming the same visited behavior.

Both approaches have O(V + E) time complexity for a graph with V vertices and E edges when adjacency lists are used.

The iterative implementation can still require O(V) auxiliary memory for its stack and visited set, but it avoids consuming the language runtime's call stack for each graph level.

# 🗁 Call Stack in Different Recursive Algorithms

### 🖆 Recursive Array Processing

Each invocation stores the current index and other local state.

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

For an array of `n` elements:

* Time complexity: O(n).
* Recursion depth: O(n).
* Call stack space: O(n).

### 🖆 Recursive Tree Traversal

Each invocation processes one node and may call itself for child nodes.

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

The recursion depth is O(h), where `h` is the height of the tree.

For a balanced tree, this is O(log n). For a completely skewed tree, it can be O(n).

### 🖆 Recursive Divide and Conquer

Merge Sort creates two recursive branches but has logarithmic maximum recursion depth.

For an input of size `n`:

* Time complexity: O(n log n).
* Recursion depth: O(log n).
* Additional memory: O(n) for the implementation's temporary arrays.

The call stack stores only the active path through the recursion tree, not every invocation simultaneously.

# 🗁 JavaScript and TypeScript Runtime Considerations

TypeScript compiles to JavaScript. Recursive function calls therefore follow the behavior of the JavaScript runtime executing the compiled code.

Important considerations include:

* The runtime has a finite call stack.
* The exact maximum depth is implementation-dependent.
* The maximum depth can vary with function structure and runtime environment.
* Tail-call optimization is not generally available as a reliable stack-safety strategy.
* An iterative implementation may be more suitable for very deep traversals.
* An explicit stack provides more direct control over traversal state.

Do not assume a fixed maximum recursion depth across browsers, Node.js versions, or execution environments.

# 🗁 Practical Guidelines

* Understand that every active function invocation requires execution state.
* Identify which recursive calls remain active while deeper calls execute.
* Distinguish recursion depth from total recursive calls.
* Analyze maximum stack depth separately from time complexity.
* Use iteration for simple linear processing when stack growth is unnecessary.
* Consider explicit stacks for potentially deep graph or tree traversal.
* Use visited sets when recursive graph traversal may encounter cycles.
* Avoid relying on tail-call optimization for JavaScript or TypeScript stack safety.
* Test recursive algorithms with large and boundary-sized inputs.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Trace the call stack of a recursive factorial function.
* Write a recursive countdown and record the stack growth and unwinding order.
* Predict the output of a function containing statements before and after a recursive call.
* Identify the maximum recursion depth of a function that halves its input.
* Convert recursive factorial into an iterative implementation.

### 🖆 Intermediate Exercises

* Trace the recursive calls of Fibonacci for input five.
* Draw the recursion tree for Merge Sort with eight elements.
* Implement iterative depth-first search using an explicit stack.
* Calculate the recursion depth of a balanced and a skewed binary tree.
* Convert recursive array summation into iteration.

### 🖆 Advanced Exercises

* Implement iterative postorder traversal using an explicit stack.
* Convert recursive backtracking into an iterative state machine.
* Compare recursive and iterative graph traversal on deep graphs.
* Analyze stack depth independently from total execution time.
* Design a recursive algorithm and prove that its maximum call stack depth is bounded.

# 🗁 Key Takeaways

* The call stack tracks active function invocations.
* Each recursive call creates a new invocation with its own execution state.
* Recursive execution grows the stack until a base case is reached.
* Stack unwinding removes completed frames in Last In, First Out order.
* Statements after a recursive call execute when the deeper call returns.
* Recursion depth determines the maximum number of simultaneously active calls.
* Total recursive calls and maximum recursion depth are different complexity measures.
* Excessive recursion can cause stack overflow.
* Iteration and explicit stacks can replace recursion when deeper call chains are unsafe.
