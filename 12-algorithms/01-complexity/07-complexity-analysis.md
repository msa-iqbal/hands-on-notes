# Complexity Analysis

Complexity analysis is the systematic process of evaluating how an algorithm's resource requirements grow as its input size increases.

It helps developers understand algorithm efficiency, predict scalability, compare alternative solutions, and identify performance bottlenecks before implementing systems at scale.

The two primary resources analyzed are:

* **Time complexity:** How the number of computational operations grows with input size.
* **Space complexity:** How the memory requirements grow with input size.

Complexity analysis uses mathematical models and asymptotic notation to describe algorithm behavior independently of specific hardware or programming-language implementations.

# 🗁 Why Complexity Analysis Matters

Two algorithms can solve the same problem but behave very differently as input size increases.

Consider two approaches for finding whether an array contains duplicate values.

**Approach A: Compare every pair**

```typescript
function hasDuplicatesBruteForce(items: number[]): boolean {
  for (let i = 0; i < items.length; i++) {
    for (let j = i + 1; j < items.length; j++) {
      if (items[i] === items[j]) {
        return true;
      }
    }
  }

  return false;
}
```

The algorithm compares pairs of elements.

Its worst-case time complexity is:

$$
O(n^2)
$$

**Approach B: Use a Set**

```typescript
function hasDuplicatesUsingSet(items: number[]): boolean {
  const seen = new Set<number>();

  for (const item of items) {
    if (seen.has(item)) {
      return true;
    }

    seen.add(item);
  }

  return false;
}
```

The algorithm uses a hash-based set to track previously encountered values.

Its expected time complexity is:

$$
O(n)
$$

Its auxiliary space complexity is:

$$
O(n)
$$

The second approach generally scales better for large inputs, but it requires additional memory.

Complexity analysis makes this time-space trade-off explicit.

# 🗁 Understanding Input Size

Input size represents the amount of data an algorithm processes.

Its definition depends on the problem.

| Problem | Input size |
|---|---|
| Array processing | Number of elements |
| String processing | Number of characters |
| Matrix processing | Number of rows and columns |
| Graph traversal | Vertices and edges |
| Tree traversal | Number of nodes |
| Sorting | Number of elements |
| Searching | Number of searchable elements |

For an array:

$$
n = \text{number of elements}
$$

For a graph:

$$
V = \text{number of vertices}
$$

$$
E = \text{number of edges}
$$

For a matrix with \(r\) rows and \(c\) columns, the total number of elements is:

$$
n = r \times c
$$

Using the correct input-size variables is essential for accurate analysis.

# 🗁 Time Complexity Analysis

Time complexity describes how the number of operations grows with input size.

It does not directly measure execution time in seconds.

Consider:

```typescript
function sumArray(items: number[]): number {
  let total = 0;

  for (const item of items) {
    total += item;
  }

  return total;
}
```

The loop processes each element once.

An approximate operation-count function is:

$$
T(n) = an + b
$$

where \(a\) and \(b\) represent constant operation costs.

The dominant growth term is linear.

Therefore:

$$
T(n) \in \Theta(n)
$$

# 🗁 Space Complexity Analysis

Space complexity describes how memory requirements grow with input size.

Consider:

```typescript
function createDoubledArray(items: number[]): number[] {
  const result: number[] = [];

  for (const item of items) {
    result.push(item * 2);
  }

  return result;
}
```

The function creates an additional array containing \(n\) elements.

Its auxiliary space complexity is:

$$
S(n) \in \Theta(n)
$$

Now consider an implementation that only maintains a running total:

```typescript
function calculateSum(items: number[]): number {
  let total = 0;

  for (const item of items) {
    total += item;
  }

  return total;
}
```

It uses a fixed number of additional variables.

Its auxiliary space complexity is:

$$
S(n) \in \Theta(1)
$$

The input array itself is not counted as auxiliary memory.

# 🗁 Identifying Basic Operations

A useful starting point for complexity analysis is identifying the operations that contribute to resource consumption.

Common operations include:

* Variable initialization and assignment.
* Arithmetic calculations.
* Comparisons.
* Array indexing.
* Function calls.
* Loop iterations.
* Memory allocation.
* Data structure operations.
* Recursive calls.

Consider:

```typescript
function calculate(items: number[]): number {
  let total = 0;

  for (let i = 0; i < items.length; i++) {
    total += items[i];
  }

  return total;
}
```

A simplified operation analysis might be:

| Operation | Approximate frequency |
|---|---:|
| Initialize `total` | 1 |
| Initialize loop index | 1 |
| Check loop condition | \(n+1\) |
| Access array element | \(n\) |
| Add to total | \(n\) |
| Increment index | \(n\) |
| Return result | 1 |

The total operation count is proportional to \(n\).

Therefore:

$$
T(n) \in \Theta(n)
$$

The exact operation count depends on the cost model, but the asymptotic growth remains linear.

# 🗁 Analyzing Sequential Statements

When operations execute sequentially, their costs are added.

```typescript
function processSequentially(items: number[]): void {
  for (const item of items) {
    console.log(item);
  }

  for (const item of items) {
    console.log(item * 2);
  }
}
```

The first loop performs \(n\) iterations.

The second loop also performs \(n\) iterations.

Therefore:

$$
T(n) = n + n
$$

$$
T(n) = 2n
$$

After removing the constant multiplier:

$$
T(n) \in \Theta(n)
$$

Sequential linear operations do not produce quadratic complexity.

# 🗁 Analyzing Nested Loops

Nested loops often increase time complexity because an inner operation executes repeatedly for every outer iteration.

```typescript
function printAllPairs(items: number[]): void {
  for (let i = 0; i < items.length; i++) {
    for (let j = 0; j < items.length; j++) {
      console.log(items[i], items[j]);
    }
  }
}
```

The outer loop executes \(n\) times.

For each outer iteration, the inner loop also executes \(n\) times.

Total operations:

$$
T(n) = n \times n
$$

Therefore:

$$
T(n) \in \Theta(n^2)
$$

However, not every nested loop has quadratic complexity. The actual loop bounds must be examined.

# 🗁 Analyzing Triangular Nested Loops

Consider:

```typescript
function printUniquePairs(items: number[]): void {
  for (let i = 0; i < items.length; i++) {
    for (let j = i + 1; j < items.length; j++) {
      console.log(items[i], items[j]);
    }
  }
}
```

The inner loop executes a decreasing number of times.

The total iterations are:

$$
T(n) = (n-1) + (n-2) + \cdots + 1
$$

Using the arithmetic-series formula:

$$
T(n) = \frac{n(n-1)}{2}
$$

After simplifying:

$$
T(n) \in \Theta(n^2)
$$

This is a common pattern in pairwise comparison algorithms.

# 🗁 Analyzing Logarithmic Loops

A loop has logarithmic complexity when its controlling value changes by a constant factor on each iteration.

```typescript
function countHalvings(n: number): number {
  let count = 0;

  while (n > 1) {
    n = Math.floor(n / 2);
    count++;
  }

  return count;
}
```

The input is approximately halved during every iteration.

After \(k\) iterations:

$$
\frac{n}{2^k} \leq 1
$$

Rearranging:

$$
2^k \geq n
$$

Therefore:

$$
k \geq \log_2(n)
$$

The number of iterations grows logarithmically.

$$
T(n) \in \Theta(\log n)
$$

# 🗁 Analyzing Multiple Input Variables

Some algorithms process multiple independent inputs.

```typescript
function printCombinations(
  first: number[],
  second: number[]
): void {
  for (const a of first) {
    for (const b of second) {
      console.log(a, b);
    }
  }
}
```

Let:

* \(n\) be the size of the first array.
* \(m\) be the size of the second array.

The outer loop executes \(n\) times.

The inner loop executes \(m\) times per outer iteration.

Therefore:

$$
T(n,m) \in \Theta(nm)
$$

Do not automatically replace \(n\) and \(m\) with a single variable. Their relationship must be established first.

# 🗁 Analyzing Conditional Statements

Conditional statements can execute different amounts of work depending on the input.

```typescript
function processValue(value: number): void {
  if (value > 0) {
    for (let i = 0; i < 100; i++) {
      console.log(i);
    }
  } else {
    for (let i = 0; i < 1000; i++) {
      console.log(i);
    }
  }
}
```

Both branches execute a fixed number of iterations.

Therefore, the time complexity is:

$$
T(n) \in \Theta(1)
$$

Here, the number of loop iterations does not depend on an input-size variable.

Now consider:

```typescript
function processArray(items: number[]): void {
  if (items.length > 0) {
    for (const item of items) {
      console.log(item);
    }
  }
}
```

The loop processes every element when the array is nonempty.

Its worst-case complexity is:

$$
T_{\text{worst}}(n) \in \Theta(n)
$$

When analyzing conditionals, consider the costs of each branch and identify the execution case being measured.

# 🗁 Analyzing Recursive Algorithms

Recursive algorithms call themselves to solve smaller instances of a problem.

Their complexity depends on:

* The number of recursive calls.
* The size of each recursive subproblem.
* The work performed outside recursive calls.
* The depth of the recursion.

Consider a recursive function that calculates a sum:

```typescript
function recursiveSum(
  items: number[],
  index: number = 0
): number {
  if (index >= items.length) {
    return 0;
  }

  return items[index] + recursiveSum(items, index + 1);
}
```

Each recursive call processes one additional element.

The recurrence relation is:

$$
T(n) = T(n-1) + \Theta(1)
$$

Expanding the recurrence:

$$
T(n) = T(n-2) + 2\Theta(1)
$$

Eventually:

$$
T(n) = \Theta(n)
$$

The function also creates \(n+1\) stack frames in the full execution.

Therefore, its auxiliary space complexity is:

$$
S(n) \in \Theta(n)
$$

# 🗁 Recurrence Relations

A recurrence relation describes the running time of a recursive algorithm in terms of smaller input sizes.

For example, merge sort divides its input into two halves and performs linear merging work.

$$
T(n) = 2T(n/2) + \Theta(n)
$$

Another example is binary search, which reduces the problem size by half and performs constant additional work.

$$
T(n) = T(n/2) + \Theta(1)
$$

Its time complexity is:

$$
T(n) \in \Theta(\log n)
$$

Recurrence relations can be solved using methods such as:

* Substitution method.
* Recursion tree method.
* Master theorem.

These techniques are useful for analyzing divide-and-conquer and other recursive algorithms.

# 🗁 Analyzing Time and Space Together

An algorithm should not be evaluated using time complexity alone.

Consider two duplicate-detection approaches.

| Property | Brute force | Hash-based approach |
|---|---|---|
| Time complexity | \(O(n^2)\) | Expected \(O(n)\) |
| Auxiliary space | \(O(1)\) | \(O(n)\) |
| Additional data structure | None | `Set` |
| Main trade-off | More computation | More memory |

The hash-based approach generally improves expected execution time by using additional memory.

This demonstrates the importance of evaluating multiple resource dimensions.

# 🗁 Asymptotic Analysis

Asymptotic analysis describes algorithm growth as input size approaches infinity.

It helps developers compare algorithms without depending on exact hardware performance.

The primary notations are:

| Notation | Meaning |
|---|---|
| \(O(g(n))\) | Asymptotic upper bound |
| \(\Omega(g(n))\) | Asymptotic lower bound |
| \(\Theta(g(n))\) | Asymptotically tight bound |

For example, if an algorithm has:

$$
T(n) = 5n^2 + 3n + 10
$$

Its tight asymptotic complexity is:

$$
T(n) \in \Theta(n^2)
$$

The quadratic term dominates as input size increases.

# 🗁 Amortized Complexity

Some operations are usually inexpensive but occasionally require significantly more work.

Amortized analysis evaluates the average cost per operation over a sequence of operations, without requiring a probability distribution.

A dynamic array is a common example.

When capacity is available, appending an element generally takes constant time.

When capacity is exhausted, the array may allocate a larger backing storage area and copy existing elements.

A single append can therefore take linear time.

However, across a sequence of \(n\) appends, geometric capacity growth allows the total copying work to remain linear.

Consequently, append has:

$$
O(1)
$$

amortized time per operation.

This is different from average-case analysis, which uses an expected cost under a probability model.

# 🗁 Practical Benchmarking Versus Complexity Analysis

Complexity analysis and benchmarking are complementary techniques.

| Complexity analysis | Benchmarking |
|---|---|
| Mathematical evaluation | Empirical measurement |
| Focuses on growth rates | Measures actual execution |
| Independent of specific hardware | Depends on hardware and environment |
| Uses input-size models | Uses real or representative workloads |
| Predicts scalability | Observes practical performance |

For example, an \(O(n \log n)\) algorithm may outperform an \(O(n)\) algorithm for small inputs because of constant factors and implementation overhead.

Complexity analysis explains asymptotic behavior, while benchmarking reveals practical performance in a particular environment.

# 🗁 Common Analysis Mistakes

**Counting every statement as one operation**

Not all operations have the same computational cost. Some operations depend on the data structure, runtime, or problem model.

**Assuming every nested loop is quadratic**

The actual loop bounds determine the operation count.

**Ignoring recursion stack usage**

Recursive calls consume additional memory.

**Ignoring multiple input dimensions**

An algorithm processing two independent arrays may have complexity \(O(nm)\), not necessarily \(O(n^2)\).

**Confusing expected and amortized complexity**

Expected complexity depends on a probability model. Amortized complexity analyzes the cost of a sequence of operations.

**Assuming Big O describes exact execution time**

Big O describes an asymptotic upper bound, not elapsed time in seconds.

**Ignoring hidden allocations**

Operations such as TypeScript array `slice()` create shallow copies and may require additional memory proportional to the copied elements.

# 🗁 A Complete Complexity Analysis Workflow

The following workflow can be used when evaluating a new algorithm.

```mermaid id="4e50tm"
flowchart TD
    A["Understand the algorithm"] --> B["Identify input dimensions"]
    B --> C["Identify basic operations"]
    C --> D["Analyze loops and conditionals"]
    D --> E["Analyze recursive calls"]
    E --> F["Derive time complexity"]
    F --> G["Analyze auxiliary memory"]
    G --> H["Determine execution cases"]
    H --> I["Apply asymptotic notation"]
    I --> J["Validate assumptions with benchmarks"]
```

A practical step-by-step approach:

1. Understand the algorithm's purpose and execution flow.
2. Define the input-size variables.
3. Identify the dominant operations.
4. Count loop iterations and conditional branch costs.
5. Analyze recursive calls and recurrence relations.
6. Determine best, average, and worst-case behavior when relevant.
7. Calculate auxiliary memory requirements.
8. Simplify the resulting functions.
9. Express the bounds using Big O, Big Omega, or Big Theta.
10. Benchmark the implementation when practical performance matters.

# 🗁 Practical Example: Analyzing an Algorithm

Consider an algorithm that finds the maximum value in an array.

```typescript
function findMaximum(items: number[]): number {
  if (items.length === 0) {
    throw new Error("Array must not be empty");
  }

  let maximum = items[0];

  for (let i = 1; i < items.length; i++) {
    if (items[i] > maximum) {
      maximum = items[i];
    }
  }

  return maximum;
}
```

**Input size**

Let:

$$
n = \text{number of array elements}
$$

**Basic operation**

The dominant operation is the comparison:

```typescript
items[i] > maximum
```

**Operation count**

The loop compares each element after the first element.

Therefore, it performs:

$$
n-1
$$

comparisons for a nonempty array.

**Time complexity**

For \(n \geq 1\):

$$
T(n) = \Theta(n)
$$

**Auxiliary space complexity**

The algorithm uses a fixed number of additional variables.

$$
S(n) = \Theta(1)
$$

**Execution cases**

For every nonempty array, the algorithm examines all elements, regardless of their values.

Therefore:

$$
T_{\text{best}}(n)
=
T_{\text{average}}(n)
=
T_{\text{worst}}(n)
=
\Theta(n)
$$

This is a useful example of an algorithm whose time complexity does not vary across input arrangements of the same size.

# 🗁 Key Takeaways

* Complexity analysis evaluates how algorithm resource requirements grow with input size.
* Time and space complexity are the primary resource measurements.
* Input size must be defined according to the problem.
* Sequential operations are added, while nested operations must be analyzed using their actual iteration counts.
* Recursive algorithms require recurrence and call-stack analysis.
* Best, average, and worst cases describe different execution scenarios.
* Expected and amortized complexity are different analytical concepts.
* Asymptotic analysis and benchmarking complement each other.
* A good complexity analysis accounts for both computation and memory.
