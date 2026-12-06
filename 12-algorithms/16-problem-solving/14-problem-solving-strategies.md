# Problem-Solving Strategies

Problem-solving strategies are systematic approaches used to understand, analyze, design, implement, and optimize solutions to computational problems.

Knowing individual algorithms and data structures is important, but solving unfamiliar problems requires more than memorizing implementations. A developer must recognize problem patterns, identify constraints, select appropriate techniques, and justify why a solution works.

This document brings together practical strategies for solving algorithmic problems, from understanding the requirements to evaluating the final implementation.

# 🗁 Understanding the Problem

### 🖆 Read the Problem Carefully

Before writing code, identify exactly what the problem requires.

Extract the following information:

* **Input:** What data is provided?
* **Output:** What must be returned or produced?
* **Constraints:** What are the limits on input size and values?
* **Conditions:** What rules must the solution satisfy?
* **Objective:** What needs to be minimized, maximized, counted, or determined?
* **Edge cases:** Which unusual inputs could affect correctness?

For example:

**Problem:** Given an array of integers, return the indices of two distinct elements whose sum equals a target.

Important requirements:

* The input is an array of integers.
* The output contains two indices.
* The indices must be different.
* The selected values must sum to the target.
* The problem may guarantee that exactly one solution exists, or it may require returning `null` when no solution exists.

These details influence the implementation.

### 🖆 Identify Input Constraints

Input constraints help determine which algorithms are practical.

| Input size | Potentially practical complexity |
|---|---|
| n ≤ 10 | O(n!), depending on the task |
| n ≤ 20 | O(2ⁿ) for suitable problems |
| n ≤ 100 | O(n³) may be practical |
| n ≤ 1,000 | O(n²) may be practical |
| n ≤ 100,000 | O(n log n) or O(n) |
| n ≤ 1,000,000 | Usually O(n) or O(n log n), depending on constants |
| Very large input | Often requires sublinear, streaming, or specialized techniques |

These are rough guidelines, not guarantees. Runtime limits, implementation language, input structure, and operation costs also matter.

### 🖆 Clarify Ambiguous Requirements

Do not silently assume behavior that the problem does not specify.

Questions to resolve include:

* Are duplicate values allowed?
* Can the input be empty?
* Can values be negative?
* Is the input sorted?
* Can the input be modified?
* Is the result required to be unique?
* Should the algorithm return one solution or all solutions?
* Are indices zero-based or one-based?
* Is the input guaranteed to contain a valid answer?

A correct algorithm must satisfy the actual contract, not an imagined version of the problem.

# 🗁 Analyze the Problem

### 🖆 Identify the Problem Category

Many algorithmic problems belong to recognizable categories.

| Problem characteristics | Common techniques |
|---|---|
| Searching for an element | Linear search, binary search |
| Finding pairs or triplets | Hashing, sorting, two pointers |
| Contiguous subarray or substring | Sliding window, prefix sum |
| Repeated range queries | Prefix sum, Fenwick tree, segment tree |
| Hierarchical relationships | Tree traversal, recursion |
| Connectivity | Graph traversal, Union-Find |
| Shortest path | BFS, Dijkstra, Bellman-Ford |
| Optimization with overlapping states | Dynamic programming |
| Locally optimal decisions | Greedy algorithms |
| Enumerating possible choices | Backtracking |
| Repeated minimum or maximum extraction | Heap |
| Ordering dependencies | Topological sorting |
| Subset selection | Bitmasking, backtracking, dynamic programming |

Recognizing a category helps narrow down possible approaches.

### 🖆 Identify the Required Output

The output type often determines the algorithm.

Consider these different requirements:

* Determine whether a solution exists.
* Return one valid solution.
* Return every valid solution.
* Count the number of solutions.
* Find the minimum possible cost.
* Find the maximum possible value.
* Return the shortest path.
* Return the lexicographically smallest result.

For example, finding one subset with a target sum differs from counting all subsets with that sum. Both involve subset-sum reasoning, but their state definitions and transitions are different.

### 🖆 Identify the Constraints That Matter Most

Some constraints are more important than others.

Examples:

* Sorted input may enable binary search.
* Non-negative values may enable certain sliding-window techniques.
* Small input size may permit bitmask dynamic programming.
* A tree structure may eliminate the need for general graph-cycle handling.
* A requirement to return all combinations may impose an exponential output lower bound.
* Streaming input may prevent storing the entire dataset.

The best solution often comes from identifying one or two constraints that eliminate large portions of the search space.

# 🗁 Start With a Simple Solution

### 🖆 Brute Force First

Brute force explores the solution space directly.

It is often the easiest approach to understand and implement.

For example, find whether an array contains a pair whose sum equals a target:

```typescript
function hasPairBruteForce(
  numbers: readonly number[],
  target: number
): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] + numbers[j] === target) {
        return true;
      }
    }
  }

  return false;
}
```

Complexity:

* Time: O(n²).
* Auxiliary space: O(1).

This implementation provides a clear correctness baseline.

### 🖆 Use Brute Force as a Reference

A simple solution can serve as an oracle for testing an optimized implementation.

For small randomly generated inputs:

1. Run the brute-force implementation.
2. Run the optimized implementation.
3. Compare their outputs.
4. Investigate any disagreement.

This technique is called differential testing.

It is particularly useful when an optimized algorithm is difficult to reason about.

### 🖆 Determine Whether Brute Force Is Sufficient

Brute force may be the best choice when:

* Input sizes are small.
* The implementation is simple.
* The runtime is comfortably within limits.
* A more advanced approach would introduce unnecessary complexity.

Do not optimize solely because a more sophisticated algorithm exists.

# 🗁 Select an Appropriate Strategy

### 🖆 Hashing

Hash maps and sets are useful when a problem requires fast membership checks, frequency counting, grouping, or matching.

Example: determine whether an array contains a pair with a target sum.

```typescript
function hasPairWithTarget(
  numbers: readonly number[],
  target: number
): boolean {
  const seen = new Set<number>();

  for (const number of numbers) {
    const required = target - number;

    if (seen.has(required)) {
      return true;
    }

    seen.add(number);
  }

  return false;
}
```

Expected complexity:

* Time: O(n).
* Auxiliary space: O(n).

Use hashing when the problem benefits from remembering previously encountered values.

### 🖆 Two Pointers

Two pointers are useful when processing sorted data, comparing opposite ends of a collection, or maintaining relationships between positions.

Example: find a pair in a sorted array whose sum equals a target.

```typescript
function hasPairInSortedArray(
  numbers: readonly number[],
  target: number
): boolean {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      return true;
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return false;
}
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

The sorted-order property makes it possible to eliminate multiple candidate pairs after each comparison.

### 🖆 Sliding Window

Sliding window is useful for contiguous ranges such as subarrays and substrings.

Example: find the maximum sum of any contiguous subarray of a fixed length.

```typescript
function maximumWindowSum(
  numbers: readonly number[],
  windowSize: number
): number {
  if (
    !Number.isInteger(windowSize) ||
    windowSize <= 0 ||
    windowSize > numbers.length
  ) {
    throw new Error("Invalid window size");
  }

  let windowSum = 0;

  for (let index = 0; index < windowSize; index++) {
    windowSum += numbers[index];
  }

  let maximum = windowSum;

  for (
    let index = windowSize;
    index < numbers.length;
    index++
  ) {
    windowSum += numbers[index];
    windowSum -= numbers[index - windowSize];

    maximum = Math.max(maximum, windowSum);
  }

  return maximum;
}
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

A fixed-size sliding window is appropriate here because each new window differs from the previous one by only one entering and one leaving element.

### 🖆 Prefix Sum

Prefix sums are useful when many queries require sums over contiguous ranges.

For an array \(a\), define:

\[
P[0]=0
\]

\[
P[i+1]=P[i]+a[i]
\]

The sum of an inclusive range from `left` to `right` is:

\[
P[right+1]-P[left]
\]

This converts repeated range calculations into constant-time queries after preprocessing.

### 🖆 Binary Search

Binary search is useful when searching a sorted collection or finding a boundary in a monotonic condition.

Its search space is reduced by approximately half at each iteration.

\[
T(n)=O(\log n)
\]

Typical applications:

* Find a target in a sorted array.
* Find the first occurrence of a value.
* Find the first feasible capacity.
* Find the minimum valid threshold.
* Search over a monotonic answer space.

Always establish the ordering or monotonicity property before applying binary search.

### 🖆 Recursion and Backtracking

Recursion is useful when a problem can be expressed in terms of smaller instances.

Backtracking explores a search space by making choices, exploring their consequences, and undoing those choices when returning.

Common applications:

* Generate permutations.
* Generate subsets.
* Solve Sudoku.
* Find paths through a maze.
* Explore combinations.
* Search for valid arrangements.

Pruning eliminates branches that cannot produce valid solutions.

### 🖆 Greedy Algorithms

Greedy algorithms make locally optimal choices according to a selection rule.

Typical applications include:

* Activity selection.
* Interval scheduling.
* Fractional knapsack.
* Huffman coding.
* Minimum spanning trees.

A greedy solution requires a proof that its local choices lead to a globally optimal result.

Do not assume that a problem can be solved greedily merely because choosing the currently best-looking option seems reasonable.

### 🖆 Dynamic Programming

Dynamic programming is useful when a problem has:

* Overlapping subproblems.
* Optimal substructure.

Typical applications:

* Fibonacci sequences.
* Knapsack problems.
* Longest common subsequence.
* Longest increasing subsequence.
* Coin change.
* Grid path counting.
* Edit distance.

A good DP solution requires a clear state definition, recurrence relation, base cases, and evaluation order.

# 🗁 Recognize Common Problem Patterns

### 🖆 Frequency Counting

When a problem asks about occurrences, duplicates, or character frequencies, consider a frequency map.

```typescript
function frequencyCount(
  values: readonly string[]
): Map<string, number> {
  const frequencies = new Map<string, number>();

  for (const value of values) {
    frequencies.set(
      value,
      (frequencies.get(value) ?? 0) + 1
    );
  }

  return frequencies;
}
```

Complexity:

* Time: O(n) expected.
* Auxiliary space: O(k), where `k` is the number of distinct values.

### 🖆 Fast and Slow Pointers

Use two pointers moving at different speeds to detect cycles or identify middle positions.

Common applications:

* Detect a cycle in a linked list.
* Find the middle node.
* Determine whether a linked list has a cycle.
* Find the cycle's starting node.

### 🖆 Monotonic Stack

A monotonic stack maintains elements in increasing or decreasing order.

Common applications:

* Next greater element.
* Next smaller element.
* Previous greater element.
* Largest rectangle in a histogram.
* Daily temperatures.
* Stock span.

Each element is generally pushed and popped at most once, giving O(n) total processing time.

### 🖆 Monotonic Queue

A monotonic queue maintains candidate values in sorted order while a sliding window moves.

Typical applications:

* Sliding-window maximum.
* Sliding-window minimum.
* Optimization problems involving a moving range.

A carefully maintained deque can solve these problems in O(n) time.

### 🖆 Topological Sorting

When tasks have dependency relationships, model them as a directed graph.

Topological sorting produces an ordering in which every prerequisite appears before the task that depends on it.

Applications include:

* Build systems.
* Package dependency resolution.
* Task scheduling.
* Course prerequisite planning.

A topological ordering exists only for directed acyclic graphs.

### 🖆 Union-Find

Disjoint Set Union is useful for maintaining connected components under union operations.

Applications include:

* Network connectivity.
* Kruskal's minimum spanning tree algorithm.
* Connected-component merging.
* Detecting cycles in undirected graphs.

With path compression and union by rank or size, operations have nearly constant amortized complexity.

# 🗁 Mathematical and Logical Strategies

### 🖆 Mathematical Reduction

Sometimes a problem can be simplified by using a mathematical property rather than simulating every operation.

Examples:

* Use divisibility to eliminate impossible cases.
* Use the greatest common divisor to reason about integer combinations.
* Use modular arithmetic for repeating patterns.
* Use arithmetic series formulas instead of repeated addition.
* Use parity to determine whether a configuration is possible.

Example: calculate the sum of the first `n` positive integers.

Instead of iterating over every number:

\[
S=\frac{n(n+1)}{2}
\]

```typescript
function sumFirstN(n: number): bigint {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer");
  }

  const value = BigInt(n);

  return (value * (value + 1n)) / 2n;
}
```

The formula uses a constant number of BigInt operations. Their bit complexity still depends on the operand size.

### 🖆 Parity Analysis

Parity means whether an integer is even or odd.

Parity can simplify problems involving:

* Alternating operations.
* Pairing elements.
* Toggling states.
* Movement on grids.
* XOR properties.

For example, the XOR of a value with itself is zero:

\[
x\oplus x=0
\]

This property can help find a unique element when every other element occurs exactly twice.

### 🖆 Invariants

An invariant is a property that remains true throughout an algorithm.

Invariants are useful for:

* Proving loop correctness.
* Reasoning about pointer movement.
* Validating graph traversal.
* Understanding sorting algorithms.
* Verifying data structures.

Before implementing an algorithm, identify what must remain true after each iteration.

### 🖆 Contradiction and Impossibility Checks

Some problems can be simplified by detecting impossible inputs early.

Examples:

* An odd number of vertices cannot all have degree two in a simple cycle covering every vertex.
* A target may be unreachable due to divisibility constraints.
* A graph with a cycle cannot have a topological ordering.
* A negative capacity may violate a knapsack problem's input contract.

Early impossibility checks can prevent unnecessary computation.

# 🗁 Optimize the Search Space

### 🖆 Pruning

Pruning removes branches that cannot lead to a valid solution.

Consider a subset-generation problem where values are positive and the current sum already exceeds a maximum allowed target.

Further additions cannot reduce the sum, so that branch can be stopped.

Pruning is valid only when the problem's constraints justify it. For example, this particular sum-based pruning is not valid for arbitrary negative values.

### 🖆 Constraint Propagation

Constraint propagation uses known information to reduce the possible choices in a search problem.

Examples:

* Sudoku candidate elimination.
* Dependency resolution.
* Graph coloring constraints.
* Scheduling restrictions.
* Backtracking with domain reduction.

A smaller search space can significantly improve practical performance.

### 🖆 Meet in the Middle

Meet in the Middle divides a search problem into two smaller parts, solves each part, and combines the results.

For subset-sum problems, splitting `n` elements into two halves can reduce an exponential search from approximately O(2ⁿ) to O(2^(n/2)) time and space, depending on the combination strategy.

This is useful when `n` is too large for direct subset enumeration but still small enough for exponential algorithms on half-sized inputs.

### 🖆 State Compression

State compression represents a large state using a smaller structure.

Examples:

* Bitmasks for subsets.
* Integer encodings for small finite states.
* Rolling arrays in dynamic programming.
* Frequency arrays for bounded value ranges.
* Compact graph representations.

State compression can reduce memory usage and improve performance, but it must preserve all information needed by future computations.

# 🗁 Design and Implement the Solution

### 🖆 Define the Algorithm Before Coding

Write a short plan before implementing.

For example, for finding a pair with a target sum:

1. Create an empty set.
2. Iterate through the array.
3. Calculate the complement of the current value.
4. Check whether the complement already exists.
5. Return success if it exists.
6. Otherwise, store the current value.
7. Return failure if no pair is found.

This plan exposes the algorithm's structure and makes correctness easier to reason about.

### 🖆 Define Function Contracts

A function contract specifies the expected inputs, outputs, and behavior.

Example:

```typescript
/**
 * Returns true if two distinct array positions contain
 * values whose sum equals the target.
 *
 * The input array is not modified.
 */
function hasPairWithTarget(
  numbers: readonly number[],
  target: number
): boolean {
  const seen = new Set<number>();

  for (const number of numbers) {
    if (seen.has(target - number)) {
      return true;
    }

    seen.add(number);
  }

  return false;
}
```

The contract helps distinguish implementation details from required behavior.

### 🖆 Choose Meaningful Variable Names

Names should communicate their roles.

Prefer:

```typescript
let left = 0;
let right = numbers.length - 1;
let windowSum = 0;
let maximumLength = 0;
```

Over:

```typescript
let a = 0;
let b = numbers.length - 1;
let s = 0;
let m = 0;
```

Clear names make complex algorithms easier to review and debug.

### 🖆 Separate Responsibilities

Avoid placing unrelated operations inside one large function.

A problem-solving implementation may benefit from separate functions for:

* Input validation.
* Preprocessing.
* Core algorithm.
* Result reconstruction.
* Output formatting.

This improves testability and makes correctness easier to verify.

# 🗁 Prove Correctness

### 🖆 Preconditions and Postconditions

A precondition describes what must be true before an algorithm runs.

A postcondition describes what must be true when it finishes successfully.

Example:

**Binary search**

Precondition:

* The input array is sorted in ascending order.

Postcondition:

* If the target exists, a valid index is returned.
* Otherwise, `-1` is returned.

Making these conditions explicit helps identify incorrect assumptions.

### 🖆 Loop Invariants

A loop invariant is a property that remains true before and after every iteration.

To prove a loop invariant:

* **Initialization:** Show that it is true before the first iteration.
* **Maintenance:** Show that each iteration preserves it.
* **Termination:** Show that the invariant and stopping condition establish the desired result.

This method is especially useful for binary search, sorting, sliding windows, and pointer-based algorithms.

### 🖆 Mathematical Induction

Mathematical induction is commonly used to prove recursive and iterative algorithms.

It consists of:

* Base case: prove the property for the smallest valid input.
* Inductive hypothesis: assume the property holds for smaller inputs.
* Inductive step: prove it also holds for the next input.

For recursive algorithms, this connects the correctness of a larger problem to the correctness of smaller subproblems.

### 🖆 Exchange Arguments

An exchange argument is often used to prove greedy algorithms.

The proof typically:

1. Starts with an optimal solution.
2. Shows that a choice can be replaced with the greedy choice.
3. Demonstrates that the replacement does not worsen the solution.
4. Repeats the reasoning until an optimal solution agrees with the greedy strategy.

This is a common technique for interval scheduling and other greedy problems.

# 🗁 Test and Validate the Solution

### 🖆 Test Boundary Cases

Always test unusual inputs.

Examples:

* Empty array.
* Single-element array.
* Two-element array.
* All values equal.
* Negative values.
* Zero values.
* Duplicate values.
* Already sorted data.
* Reverse-sorted data.
* Maximum allowed input size.

Boundary testing catches many errors that ordinary examples do not reveal.

### 🖆 Test Representative Cases

Use examples that exercise different algorithmic paths.

For a pair-sum algorithm:

```typescript
const cases = [
  { values: [], target: 5, expected: false },
  { values: [5], target: 10, expected: false },
  { values: [3, 3], target: 6, expected: true },
  { values: [-2, 7, 4], target: 5, expected: true },
  { values: [1, 2, 3], target: 10, expected: false }
];

for (const testCase of cases) {
  const actual = hasPairWithTarget(
    testCase.values,
    testCase.target
  );

  if (actual !== testCase.expected) {
    throw new Error("Test failed");
  }
}
```

These examples test empty inputs, duplicates, negative values, and missing solutions.

### 🖆 Property-Based Testing

Property-based testing checks general properties across many generated inputs.

For example, reversing an array twice should restore the original array.

```typescript
function reverseCopy<T>(
  values: readonly T[]
): T[] {
  return [...values].reverse();
}

function arraysEqual<T>(
  first: readonly T[],
  second: readonly T[]
): boolean {
  return (
    first.length === second.length &&
    first.every((value, index) =>
      Object.is(value, second[index])
    )
  );
}

function testDoubleReverse<T>(
  values: readonly T[]
): boolean {
  const reversed = reverseCopy(values);
  const restored = reverseCopy(reversed);

  return arraysEqual(values, restored);
}
```

A property-based testing framework can generate many inputs automatically and shrink failing examples.

### 🖆 Differential Testing

Differential testing compares two implementations of the same specification.

A simple but slower algorithm can act as the reference implementation.

For small inputs:

* Generate test data.
* Execute both implementations.
* Compare their results.
* Report any mismatch.

This is particularly effective for optimized algorithms such as binary search variants, dynamic programming, and graph algorithms.

# 🗁 Debugging Strategies

### 🖆 Trace Execution Manually

When an algorithm produces an unexpected result, trace its execution.

Record:

* Current index.
* Pointer positions.
* Variable values.
* Data structure contents.
* Loop condition.
* State transitions.

For a sliding window, a trace table might look like this:

| Step | Left | Right | Window sum |
|---|---:|---:|---:|
| Initial | 0 | 2 | 9 |
| Move | 1 | 3 | 12 |
| Move | 2 | 4 | 10 |

A trace table makes incorrect updates easier to identify.

### 🖆 Use Small Counterexamples

Large failing inputs are often difficult to understand.

Reduce the input to the smallest case that still reproduces the problem.

For example:

* A sorting bug may appear with only two elements.
* A duplicate-handling bug may appear with three equal values.
* A pointer-crossing bug may appear with an empty or one-element array.
* A recursion bug may appear at the base case.

Small counterexamples reveal faulty assumptions.

### 🖆 Check Loop Boundaries

Many algorithmic errors are off-by-one errors.

Review:

* `<` versus `<=`.
* Inclusive versus exclusive ranges.
* Array length versus last valid index.
* Empty intervals.
* Pointer crossing.
* Binary-search termination.
* Sliding-window boundaries.

Use consistent interval conventions, especially when combining multiple algorithms.

### 🖆 Check State Transitions

For dynamic programming and graph algorithms, inspect how one state produces another.

Verify:

* Base states.
* Transition conditions.
* Update order.
* Visited-state handling.
* Distance relaxation.
* Duplicate-state prevention.

A single incorrect transition can invalidate an otherwise correct algorithm.

# 🗁 Evaluate the Final Solution

### 🖆 Analyze Time Complexity

Count the dominant operations and determine how their number grows with input size.

Examples:

* One traversal: O(n).
* Two nested traversals: often O(n²).
* Divide the search range in half: O(log n).
* Sorting followed by traversal: O(n log n).
* Each graph vertex and edge processed a constant number of times: O(V + E).

The exact complexity depends on the operations performed inside loops and recursive calls.

### 🖆 Analyze Space Complexity

Identify all additional memory used by the algorithm.

Consider:

* Auxiliary arrays.
* Hash maps and sets.
* Recursion stack.
* Queues and stacks.
* DP tables.
* Temporary copies.
* Output storage.

Distinguish auxiliary space from output space when describing complexity.

### 🖆 Evaluate Practical Performance

An algorithm's asymptotic complexity is only one part of its performance.

Also consider:

* Constant factors.
* Memory allocation.
* Cache locality.
* Runtime behavior.
* Input distribution.
* Worst-case behavior.
* Expected workload.

Measure performance when practical performance matters.

### 🖆 Compare Alternative Approaches

A useful solution comparison considers multiple dimensions.

| Criterion | Questions |
|---|---|
| Correctness | Does it satisfy the complete specification? |
| Time | How many operations does it perform? |
| Space | How much additional memory does it require? |
| Scalability | Does it handle maximum input sizes? |
| Maintainability | Can another developer understand it? |
| Simplicity | Is the implementation unnecessarily complicated? |
| Reliability | Does it handle boundary cases? |

The best solution is the one that satisfies the requirements with an appropriate balance of these characteristics.

# 🗁 A Complete Problem-Solving Workflow

### 🖆 Workflow Overview

The following process provides a repeatable approach for solving algorithmic problems.

```mermaid
flowchart TD
    A["Understand the problem"] --> B["Extract inputs, outputs, and constraints"]
    B --> C["Identify the problem pattern"]
    C --> D["Develop a brute-force solution"]
    D --> E["Analyze time and space complexity"]
    E --> F{"Is the solution efficient enough?"}
    F -->|Yes| G["Implement and validate"]
    F -->|No| H["Select an optimization strategy"]
    H --> I["Design the improved algorithm"]
    I --> J["Prove correctness"]
    J --> G
    G --> K["Test edge cases"]
    K --> L["Benchmark and review"]
    L --> M["Document the solution"]
```

### 🖆 Step-by-Step Process

**Understand**

Read the problem carefully and identify the exact requirements.

**Analyze**

Extract constraints and recognize useful mathematical or algorithmic properties.

**Design**

Start with a straightforward approach and identify possible improvements.

**Implement**

Translate the algorithm into clean, maintainable code.

**Verify**

Use correctness reasoning, examples, and tests to validate the implementation.

**Optimize**

Improve the dominant bottleneck when the baseline is insufficient.

**Evaluate**

Analyze complexity and measure practical performance.

**Document**

Record the algorithm, assumptions, complexity, and important trade-offs.

# 🗁 Practical Problem-Solving Checklist

### 🖆 Before Coding

* [ ] Understand the complete problem statement.
* [ ] Identify input and output requirements.
* [ ] Extract input constraints.
* [ ] Identify special conditions.
* [ ] Consider edge cases.
* [ ] Recognize possible problem patterns.

### 🖆 During Algorithm Design

* [ ] Develop a simple baseline solution.
* [ ] Analyze its complexity.
* [ ] Consider suitable data structures.
* [ ] Look for repeated computation.
* [ ] Consider sorting, hashing, or pointer techniques.
* [ ] Evaluate greedy, recursion, and dynamic programming approaches.
* [ ] Establish correctness invariants.

### 🖆 During Implementation

* [ ] Define clear function contracts.
* [ ] Use meaningful variable names.
* [ ] Handle invalid inputs according to the specification.
* [ ] Avoid unnecessary mutation.
* [ ] Keep responsibilities separated.
* [ ] Use consistent indexing conventions.

### 🖆 After Implementation

* [ ] Test normal cases.
* [ ] Test boundary cases.
* [ ] Test duplicate and negative values where relevant.
* [ ] Verify correctness.
* [ ] Analyze time complexity.
* [ ] Analyze auxiliary space complexity.
* [ ] Benchmark if performance is important.
* [ ] Document assumptions and trade-offs.

# 🗁 Summary

Effective algorithmic problem-solving combines analytical reasoning, pattern recognition, algorithm design, implementation, and validation.

Important strategies include:

* Understanding constraints before coding.
* Starting with a simple solution.
* Recognizing common algorithmic patterns.
* Choosing suitable data structures.
* Reducing unnecessary search and computation.
* Applying mathematical properties and invariants.
* Proving correctness.
* Testing with boundary cases and differential testing.
* Evaluating both theoretical complexity and practical performance.

A consistent problem-solving process is more valuable than memorizing isolated solutions. Once the process becomes familiar, unfamiliar problems become easier to break down into manageable steps.
