# Algorithm Optimization

Algorithm optimization is the process of improving an algorithm's efficiency while preserving its correctness and required behavior.

An optimized algorithm may:

* Execute faster.
* Use less memory.
* Perform fewer operations.
* Reduce unnecessary computation.
* Scale better with larger inputs.
* Improve resource utilization.
* Reduce latency and operational costs.

Optimization is not simply making code shorter or replacing readable expressions with clever ones. The primary objective is to improve measurable performance without introducing incorrect behavior or unnecessary complexity.

A good optimization process starts with a correct implementation, identifies its performance bottlenecks, evaluates alternative approaches, and verifies that the improvement is meaningful.

# 🗁 Understanding Algorithm Optimization

### 🖆 What Is Algorithm Optimization?

Consider an algorithm that checks whether an array contains duplicate values.

A straightforward implementation compares every pair of elements.

```typescript
function hasDuplicateBruteForce(
  numbers: readonly number[]
): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] === numbers[j]) {
        return true;
      }
    }
  }

  return false;
}
```

Its worst-case time complexity is:

\[
O(n^2)
\]

A hash-set implementation can solve the same problem more efficiently on average.

```typescript
function hasDuplicate(
  numbers: readonly number[]
): boolean {
  const seen = new Set<number>();

  for (const number of numbers) {
    if (seen.has(number)) {
      return true;
    }

    seen.add(number);
  }

  return false;
}
```

Its expected time complexity is:

\[
O(n)
\]

The optimized implementation trades additional memory for fewer comparisons.

* Brute force: O(n²) worst-case time, O(1) auxiliary space.
* Hash set: O(n) expected time, O(n) auxiliary space.

This illustrates an important optimization principle: performance improvements often involve trade-offs.

### 🖆 Optimization Objectives

Different applications prioritize different performance characteristics.

| Objective | Meaning |
|---|---|
| Time optimization | Reduce execution time |
| Space optimization | Reduce memory usage |
| I/O optimization | Reduce input/output operations |
| Cache optimization | Improve data locality |
| Network optimization | Reduce communication overhead |
| Scalability | Maintain acceptable performance as input grows |
| Resource optimization | Reduce CPU, memory, or storage consumption |

The correct optimization objective depends on the application's requirements.

### 🖆 Correctness Comes First

An optimized algorithm must preserve the original problem's required behavior.

For example, replacing a stable sorting algorithm with an unstable one may produce sorted keys but change the relative order of equal-key records.

If stability is part of the requirement, the optimization is not valid.

Always preserve:

* Input constraints.
* Output requirements.
* Ordering guarantees.
* Duplicate-handling behavior.
* Error behavior.
* Mutation requirements.
* Numerical accuracy.

# 🗁 Measuring Algorithm Performance

### 🖆 Asymptotic Complexity

Big-O notation describes how an algorithm's resource usage grows as input size increases.

Common time complexities:

| Complexity | Name | Typical example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Array traversal |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Nested pair comparison |
| O(n³) | Cubic | Three nested loops |
| O(2ⁿ) | Exponential | Subset enumeration |
| O(n!) | Factorial | Permutation enumeration |

An algorithm with lower asymptotic complexity generally scales better for sufficiently large inputs, although constants and implementation details also matter.

### 🖆 Time Complexity Versus Actual Runtime

Big-O complexity does not directly tell us how many milliseconds an algorithm takes.

Actual runtime depends on:

* CPU architecture.
* Runtime and compiler optimizations.
* Memory allocation.
* Garbage collection.
* Cache behavior.
* Input distribution.
* Data structure implementation.
* Operating system scheduling.
* Other running processes.

For example, an O(n log n) algorithm can be slower than an O(n²) algorithm for small inputs if the former has substantially higher constant overhead.

### 🖆 Benchmarking

Benchmarking measures the actual performance of an implementation under controlled conditions.

A useful benchmark should:

1. Use representative input data.
2. Include warm-up iterations when using a JIT runtime.
3. Run multiple measurements.
4. Avoid unrelated work inside the measured region.
5. Compare equivalent outputs.
6. Report meaningful statistics.
7. Use the same environment for competing implementations.

Example using Node.js:

```typescript
import { performance } from "node:perf_hooks";

function benchmark(
  name: string,
  operation: () => unknown,
  iterations = 10
): void {
  for (let i = 0; i < 3; i++) {
    operation();
  }

  const measurements: number[] = [];

  for (let i = 0; i < iterations; i++) {
    const start = performance.now();

    operation();

    const end = performance.now();

    measurements.push(end - start);
  }

  measurements.sort((a, b) => a - b);

  const median = measurements[
    Math.floor(measurements.length / 2)
  ];

  console.log(`${name}: ${median.toFixed(3)} ms`);
}
```

This is a simple benchmark helper. Reliable microbenchmarks also need to account for garbage collection, runtime warm-up, dead-code elimination in compiled environments, and measurement noise.

### 🖆 Profiling

Profiling identifies where an application spends its execution time or memory.

Common profiling targets include:

* Frequently executed functions.
* Expensive loops.
* Repeated allocations.
* Memory retention.
* Recursive call overhead.
* Database or network operations.
* Serialization and parsing.

Profiling is useful because the slowest-looking section of source code is not necessarily the actual bottleneck.

# 🗁 Time Complexity Optimization

### 🖆 Replace Quadratic Search With Hashing

Suppose the problem is to determine whether two elements in an array add up to a target.

A brute-force solution checks every pair.

```typescript
function twoSumBruteForce(
  numbers: readonly number[],
  target: number
): [number, number] | null {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] + numbers[j] === target) {
        return [i, j];
      }
    }
  }

  return null;
}
```

Worst-case complexity:

* Time: O(n²).
* Auxiliary space: O(1).

An optimized approach uses a Map.

```typescript
function twoSum(
  numbers: readonly number[],
  target: number
): [number, number] | null {
  const seen = new Map<number, number>();

  for (let index = 0; index < numbers.length; index++) {
    const current = numbers[index];
    const required = target - current;

    const previousIndex = seen.get(required);

    if (previousIndex !== undefined) {
      return [previousIndex, index];
    }

    seen.set(current, index);
  }

  return null;
}
```

Expected complexity:

* Time: O(n).
* Auxiliary space: O(n).

The optimization avoids repeatedly scanning the remaining array.

### 🖆 Replace Linear Search With Binary Search

If data is sorted and supports efficient indexed access, binary search can reduce search complexity.

Linear search:

\[
O(n)
\]

Binary search:

\[
O(\log n)
\]

```typescript
function binarySearch(
  numbers: readonly number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      return middle;
    }

    if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

Binary search is not automatically better for every collection.

It requires sorted data and efficient access to the middle element. On a linked list, accessing the middle is not O(1), so the usual O(log n) comparison complexity does not translate into O(log n) total traversal time.

### 🖆 Replace Repeated Work With Precomputation

Suppose an application repeatedly asks for the sum of different array ranges.

Calculating each range directly may take O(n) time.

A prefix-sum array allows each range sum to be calculated in O(1) after O(n) preprocessing.

```typescript
function buildPrefixSum(
  numbers: readonly number[]
): number[] {
  const prefix = new Array<number>(numbers.length + 1);
  prefix[0] = 0;

  for (let index = 0; index < numbers.length; index++) {
    prefix[index + 1] =
      prefix[index] + numbers[index];
  }

  return prefix;
}

function rangeSum(
  prefix: readonly number[],
  left: number,
  right: number
): number {
  const length = prefix.length - 1;

  if (
    !Number.isInteger(left) ||
    !Number.isInteger(right) ||
    left < 0 ||
    right < left ||
    right >= length
  ) {
    throw new Error("Invalid range");
  }

  return prefix[right + 1] - prefix[left];
}
```

For an array of length `n` and `q` range queries:

* Direct calculation: O(qn) worst-case time.
* Prefix-sum approach: O(n + q) time.
* Additional space: O(n).

This is especially effective when many queries use the same underlying data.

# 🗁 Space Complexity Optimization

### 🖆 In-Place Algorithms

An in-place algorithm modifies existing data rather than allocating a separate structure for the complete result.

Consider reversing an array.

Using an additional array:

```typescript
function reverseWithCopy<T>(
  items: readonly T[]
): T[] {
  return [...items].reverse();
}
```

An in-place implementation:

```typescript
function reverseInPlace<T>(items: T[]): void {
  let left = 0;
  let right = items.length - 1;

  while (left < right) {
    [items[left], items[right]] = [
      items[right],
      items[left]
    ];

    left++;
    right--;
  }
}
```

Complexity:

| Approach | Time | Auxiliary space |
|---|---:|---:|
| Copy and reverse | O(n) | O(n) |
| In-place reversal | O(n) | O(1) |

In-place algorithms may mutate the caller's data, so mutation behavior must be part of the function contract.

### 🖆 Space Optimization in Dynamic Programming

Some dynamic programming algorithms store an entire table even though each state depends only on a limited number of previous states.

For example, Fibonacci can be calculated using an array:

```typescript
function fibonacciTable(n: number): bigint {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return BigInt(n);
  }

  const dp = new Array<bigint>(n + 1).fill(0n);

  dp[1] = 1n;

  for (let index = 2; index <= n; index++) {
    dp[index] = dp[index - 1] + dp[index - 2];
  }

  return dp[n];
}
```

The table uses O(n) auxiliary space.

Only the previous two states are necessary:

```typescript
function fibonacciOptimized(n: number): bigint {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  let previous = 0n;
  let current = 1n;

  for (let index = 0; index < n; index++) {
    [previous, current] = [
      current,
      previous + current
    ];
  }

  return previous;
}
```

The optimized version uses:

* Time: O(n) arithmetic operations.
* Auxiliary space: O(1) BigInt variables.

The BigInt values themselves grow in size as `n` increases, so their arithmetic cost is not constant.

### 🖆 Reduce Temporary Allocations

Repeatedly creating temporary arrays, objects, or strings can increase memory pressure.

For example:

```typescript
function sumWithIntermediateArrays(
  groups: readonly (readonly number[])[]
): number {
  return groups
    .flat()
    .filter((value) => value > 0)
    .reduce((sum, value) => sum + value, 0);
}
```

This creates intermediate arrays.

A single traversal avoids those intermediate collections:

```typescript
function sumPositiveValues(
  groups: readonly (readonly number[])[]
): number {
  let total = 0;

  for (const group of groups) {
    for (const value of group) {
      if (value > 0) {
        total += value;
      }
    }
  }

  return total;
}
```

Both approaches take O(n) time, where `n` is the total number of elements.

The second approach uses O(1) auxiliary space instead of allocating intermediate arrays.

However, the first implementation may be easier to read. Choose based on measured requirements and maintainability.

# 🗁 Data Structure Optimization

### 🖆 Choose the Appropriate Data Structure

A major optimization opportunity is selecting a data structure that matches the required operations.

| Requirement | Suitable data structure |
|---|---|
| Fast indexed access | Array |
| Frequent membership checks | Set |
| Key-value lookup | Map |
| LIFO operations | Stack |
| FIFO operations | Queue |
| Minimum or maximum retrieval | Heap |
| Ordered key lookup | Balanced search tree |
| Prefix-based string lookup | Trie |
| Range queries | Segment tree or Fenwick tree |
| Connectivity queries | Disjoint Set Union |

The best structure depends on the complete workload, not only one operation.

### 🖆 Array Versus Linked List

Arrays provide efficient indexed access:

\[
O(1)
\]

Inserting an element near the beginning usually requires shifting elements:

\[
O(n)
\]

A linked list can insert or delete a node in O(1) time when the relevant node or insertion position is already known.

However:

* Finding a position in a linked list requires O(n) traversal.
* Linked-list nodes require additional pointer storage.
* Array elements generally have better memory locality.
* Array indexing is often faster in practical applications.

A linked list is not automatically more efficient merely because insertion or deletion can be O(1).

### 🖆 Hash Map Versus Sorted Array

A hash map provides expected O(1) lookup and insertion.

A sorted array provides O(log n) binary-search lookup, but inserting an element may require O(n) shifting.

Choose according to the expected operations:

* Frequent key lookup and updates: Map.
* Frequent ordered traversal and range access: sorted array.
* Mostly static data with many searches: sorted array may be effective.
* Need for ordered key navigation: an appropriate balanced tree.

### 🖆 Heap for Repeated Minimum or Maximum Queries

Repeatedly sorting an array to retrieve the smallest value is often unnecessary.

A min-heap provides:

* Build heap: O(n).
* Peek minimum: O(1).
* Insert: O(log n).
* Extract minimum: O(log n).

For workloads involving repeated priority selection, a heap is often more appropriate than repeatedly sorting the entire collection.

# 🗁 Loop Optimization

### 🖆 Eliminate Redundant Computation

Avoid recalculating expressions that do not change during a loop.

Less efficient:

```typescript
function processItems(items: readonly number[]): number {
  let total = 0;

  for (let index = 0; index < items.length; index++) {
    const threshold = items.length * 2;

    if (items[index] < threshold) {
      total += items[index];
    }
  }

  return total;
}
```

More direct:

```typescript
function processItemsOptimized(
  items: readonly number[]
): number {
  let total = 0;
  const threshold = items.length * 2;

  for (let index = 0; index < items.length; index++) {
    if (items[index] < threshold) {
      total += items[index];
    }
  }

  return total;
}
```

Both are O(n), but the second calculates the invariant threshold only once.

### 🖆 Early Termination

Stop processing when the required answer is already known.

```typescript
function containsValue(
  items: readonly number[],
  target: number
): boolean {
  for (const item of items) {
    if (item === target) {
      return true;
    }
  }

  return false;
}
```

The algorithm avoids processing unnecessary elements after finding the target.

Complexity:

* Best case: O(1).
* Worst case: O(n).
* Auxiliary space: O(1).

### 🖆 Avoid Unnecessary Nested Loops

Nested loops can produce quadratic complexity.

Some problems can be transformed using:

* Hash maps.
* Sorting.
* Two pointers.
* Prefix sums.
* Sliding windows.
* Frequency arrays.
* Mathematical properties.

Before writing nested loops, ask whether previously processed information can be reused.

### 🖆 Loop Fusion

Loop fusion combines compatible loops that traverse the same data.

Separate traversals:

```typescript
function calculateStatistics(
  numbers: readonly number[]
): { sum: number; count: number } {
  let sum = 0;

  for (const number of numbers) {
    sum += number;
  }

  let count = 0;

  for (const number of numbers) {
    if (number > 0) {
      count++;
    }
  }

  return { sum, count };
}
```

Combined traversal:

```typescript
function calculateStatisticsOptimized(
  numbers: readonly number[]
): { sum: number; count: number } {
  let sum = 0;
  let count = 0;

  for (const number of numbers) {
    sum += number;

    if (number > 0) {
      count++;
    }
  }

  return { sum, count };
}
```

Both versions are O(n), but the combined version traverses the collection once.

Loop fusion is useful when combining the loops does not make the code significantly harder to understand or prevent useful independent operations.

# 🗁 Algorithmic Optimization Techniques

### 🖆 Memoization

Memoization stores previously computed results so that repeated subproblems do not need to be solved again.

Naive Fibonacci:

```typescript
function fibonacciNaive(n: number): bigint {
  if (n <= 1) {
    return BigInt(n);
  }

  return fibonacciNaive(n - 1) +
    fibonacciNaive(n - 2);
}
```

This performs repeated recursive calculations and has exponential time complexity.

Memoized version:

```typescript
function fibonacciMemoized(n: number): bigint {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const memo = new Map<number, bigint>();

  function solve(value: number): bigint {
    if (value <= 1) {
      return BigInt(value);
    }

    const cached = memo.get(value);

    if (cached !== undefined) {
      return cached;
    }

    const result = solve(value - 1) + solve(value - 2);

    memo.set(value, result);

    return result;
  }

  return solve(n);
}
```

Complexity:

* Time: O(n) recursive states and arithmetic operations.
* Auxiliary space: O(n) for memoization and recursion.

The actual cost of BigInt arithmetic increases with the size of the result.

### 🖆 Tabulation

Tabulation calculates DP states iteratively in a dependency-respecting order.

It can avoid recursion overhead and stack-depth limitations.

For Fibonacci:

```typescript
function fibonacciTabulated(n: number): bigint {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const dp = new Array<bigint>(n + 1).fill(0n);

  if (n >= 1) {
    dp[1] = 1n;
  }

  for (let index = 2; index <= n; index++) {
    dp[index] = dp[index - 1] + dp[index - 2];
  }

  return dp[n];
}
```

Tabulation and memoization solve overlapping subproblems differently.

* Memoization computes states on demand.
* Tabulation computes states in a planned order.

### 🖆 Greedy Optimization

Greedy algorithms make locally optimal choices according to a proven selection rule.

For example, interval scheduling can maximize the number of compatible activities by repeatedly choosing the activity that finishes earliest.

```typescript
type Activity = {
  start: number;
  finish: number;
};

function selectActivities(
  activities: readonly Activity[]
): Activity[] {
  const sorted = [...activities].sort(
    (a, b) => a.finish - b.finish
  );

  const selected: Activity[] = [];
  let lastFinish = Number.NEGATIVE_INFINITY;

  for (const activity of sorted) {
    if (activity.start >= lastFinish) {
      selected.push(activity);
      lastFinish = activity.finish;
    }
  }

  return selected;
}
```

Complexity:

* Sorting: O(n log n).
* Selection: O(n).
* Total time: O(n log n).
* Auxiliary space: O(n) for the copied and sorted collection, excluding output storage.

The greedy choice is valid for the unweighted interval scheduling problem with compatible half-open or endpoint-compatible activity intervals under the stated condition.

Greedy optimization requires a correctness argument. A locally attractive choice does not guarantee a globally optimal solution for arbitrary problems.

### 🖆 Divide and Conquer

Divide and Conquer improves performance by dividing a problem into smaller subproblems, solving them, and combining their results.

Merge Sort is a standard example.

Its recurrence is:

\[
T(n)=2T(n/2)+O(n)
\]

Therefore:

\[
T(n)=O(n\log n)
\]

This improves on simple quadratic sorting algorithms for large inputs.

### 🖆 Bit Manipulation

Bit manipulation can optimize operations involving Boolean states or compact integer representations.

For example, checking whether a positive integer is a power of two:

```typescript
function isPowerOfTwo(value: number): boolean {
  return (
    Number.isSafeInteger(value) &&
    value > 0 &&
    (value & (value - 1)) === 0
  );
}
```

The ordinary Number bitwise operators in JavaScript operate on 32-bit integer representations. For wider integer masks, use BigInt and account for its different operator semantics.

Bit manipulation is most useful when the problem naturally involves bits, flags, subsets, or fixed-width integer operations.

# 🗁 Sorting and Search Optimization

### 🖆 Sort Once, Search Many Times

Suppose a collection requires many searches.

Sorting once costs:

\[
O(n\log n)
\]

Each subsequent binary search costs:

\[
O(\log n)
\]

For `q` searches, the total cost is:

\[
O(n\log n+q\log n)
\]

This can be more efficient than performing `q` linear searches:

\[
O(qn)
\]

The optimization is most useful when the data remains unchanged between queries.

### 🖆 Choose the Right Sorting Algorithm

Different sorting algorithms have different performance characteristics.

| Algorithm | Best | Average | Worst | Stable |
|---|---:|---:|---:|---|
| Bubble Sort | O(n) with early exit | O(n²) | O(n²) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | No, standard version |
| Insertion Sort | O(n) | O(n²) | O(n²) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | No, standard version |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | No |

The best choice depends on:

* Input size.
* Existing order.
* Stability requirements.
* Memory constraints.
* Data distribution.
* Runtime implementation.

For JavaScript applications, built-in `Array.prototype.sort` is usually the practical default for general-purpose array sorting. Modern ECMAScript requires stable sorting, although the engine's internal sorting algorithm is implementation-dependent.

### 🖆 Search on Answer

Some optimization problems can be solved by binary searching a possible answer rather than searching an array directly.

The technique works when a feasibility condition is monotonic.

For example, if a capacity is sufficient to complete a task, every larger capacity may also be sufficient.

The goal is to find the smallest feasible capacity.

This can reduce a search over a large numeric range from linear scanning to logarithmic search, provided the feasibility check is efficient.

# 🗁 Memory and Cache Optimization

### 🖆 Cache Locality

Modern processors use memory caches to reduce the cost of accessing frequently used data.

Sequential array traversal often benefits from spatial locality because nearby elements are stored close together.

Linked-list traversal may involve pointer chasing across memory locations, which can produce less predictable memory access.

This is one reason arrays can outperform linked lists in practical workloads even when both require O(n) traversal.

### 🖆 Data Locality

Algorithms can improve data locality by:

* Traversing arrays sequentially.
* Avoiding unnecessary pointer indirection.
* Processing data in blocks.
* Reusing recently accessed values.
* Reducing scattered allocations.

These optimizations are particularly relevant for large datasets and performance-sensitive systems.

### 🖆 Cache-Friendly Algorithms

Some algorithms divide data into blocks to improve cache utilization.

Matrix multiplication is a common example.

A naive implementation may access matrix elements in an order that causes frequent cache misses.

A blocked implementation processes smaller regions that are more likely to fit in cache.

```typescript
function multiplyMatricesBlocked(
  first: number[][],
  second: number[][],
  blockSize = 32
): number[][] {
  if (
    !Number.isInteger(blockSize) ||
    blockSize <= 0
  ) {
    throw new Error("Block size must be positive");
  }

  const rows = first.length;
  const shared = first[0]?.length ?? 0;
  const secondRows = second.length;
  const columns = second[0]?.length ?? 0;

  if (
    first.some((row) => row.length !== shared) ||
    second.some((row) => row.length !== columns) ||
    shared !== secondRows
  ) {
    throw new Error("Incompatible matrix dimensions");
  }

  const result = Array.from(
    { length: rows },
    () => new Array<number>(columns).fill(0)
  );

  for (let ii = 0; ii < rows; ii += blockSize) {
    for (let kk = 0; kk < shared; kk += blockSize) {
      for (let jj = 0; jj < columns; jj += blockSize) {
        const rowEnd = Math.min(ii + blockSize, rows);
        const sharedEnd = Math.min(kk + blockSize, shared);
        const columnEnd = Math.min(jj + blockSize, columns);

        for (let i = ii; i < rowEnd; i++) {
          for (let k = kk; k < sharedEnd; k++) {
            const value = first[i][k];

            for (let j = jj; j < columnEnd; j++) {
              result[i][j] += value * second[k][j];
            }
          }
        }
      }
    }
  }

  return result;
}
```

Complexity:

* Time: O(r × k × c), where the matrices have dimensions `r × k` and `k × c`.
* Output space: O(r × c).
* Auxiliary space: O(1) beyond the output and loop variables.

Blocking does not improve the asymptotic complexity of ordinary matrix multiplication, but it can improve practical performance by reducing cache misses.

# 🗁 Amortized Optimization

### 🖆 Understanding Amortized Complexity

Amortized analysis evaluates the average cost per operation over a sequence of operations.

It is useful when some operations are expensive but occur infrequently.

A dynamic array is a common example.

Most insertions append an element in O(1) time. When the internal capacity is exhausted, the array may allocate a larger buffer and copy existing elements.

That particular insertion can take O(n) time.

However, with geometric capacity growth, a sequence of `n` append operations has O(n) total resizing and insertion work.

Therefore, the amortized append cost is:

\[
O(1)
\]

### 🖆 Dynamic Array Growth

A simplified dynamic array can double its capacity when full.

```typescript
class DynamicArray<T> {
  private storage: Array<T | undefined>;
  private count = 0;

  constructor(initialCapacity = 4) {
    if (
      !Number.isInteger(initialCapacity) ||
      initialCapacity < 1
    ) {
      throw new Error("Initial capacity must be positive");
    }

    this.storage = new Array<T | undefined>(initialCapacity);
  }

  get length(): number {
    return this.count;
  }

  append(value: T): void {
    if (this.count === this.storage.length) {
      this.resize(this.storage.length * 2);
    }

    this.storage[this.count] = value;
    this.count++;
  }

  get(index: number): T | undefined {
    if (
      !Number.isInteger(index) ||
      index < 0 ||
      index >= this.count
    ) {
      return undefined;
    }

    return this.storage[index];
  }

  private resize(newCapacity: number): void {
    const next = new Array<T | undefined>(newCapacity);

    for (let index = 0; index < this.count; index++) {
      next[index] = this.storage[index];
    }

    this.storage = next;
  }
}
```

Complexity:

* Indexed access: O(1).
* Append: O(1) amortized.
* Append during resizing: O(n).
* Space: O(n) in terms of stored capacity.

This example illustrates geometric growth. Production implementations must also consider maximum array sizes, allocation failures, and the runtime's native array behavior.

# 🗁 Optimization Trade-Offs

### 🖆 Time-Space Trade-Off

An algorithm can use more memory to reduce execution time.

Examples:

* Hash maps instead of repeated linear searches.
* Memoization instead of repeated recursion.
* Prefix sums instead of repeated range calculation.
* Lookup tables instead of repeated computation.

The reverse is also possible: recomputing values can reduce memory usage.

The correct choice depends on the available resources and expected workload.

### 🖆 Preprocessing Versus Query Cost

Some algorithms spend additional time preparing data so that future operations become faster.

Examples:

* Sorting before repeated binary searches.
* Building prefix sums for range queries.
* Constructing indexes for database lookups.
* Building adjacency structures for graph traversal.

Preprocessing is valuable when its cost is amortized over enough subsequent operations.

### 🖆 Readability Versus Micro-Optimization

A low-level implementation may be faster in a specific benchmark but harder to maintain.

Before adopting it, evaluate:

* Is the performance improvement measurable?
* Does the code remain correct?
* Does the change increase complexity?
* Is the optimized path frequently executed?
* Will future developers understand the implementation?

Prefer a clear implementation unless profiling demonstrates a meaningful bottleneck.

### 🖆 Mutation Versus Immutability

In-place operations may reduce memory allocation, but they mutate existing data.

Immutable approaches create new values and can make reasoning easier.

Choose based on:

* Ownership of the input.
* API contract.
* Concurrency requirements.
* Memory pressure.
* Maintainability.
* Functional programming requirements.

# 🗁 A Systematic Optimization Workflow

### 🖆 Establish a Correct Baseline

Start with an implementation that satisfies the problem requirements.

Document:

* Input constraints.
* Output behavior.
* Correctness assumptions.
* Time complexity.
* Space complexity.
* Expected workload.

Do not optimize an implementation whose behavior is not understood.

### 🖆 Measure Performance

Collect baseline measurements.

Useful metrics include:

* Execution time.
* CPU usage.
* Memory consumption.
* Allocation count.
* Garbage collection activity.
* I/O operations.
* Throughput.
* Latency percentiles.

For server applications, measuring only average latency may hide slow requests. Percentiles such as p95 and p99 are often more informative.

### 🖆 Identify the Bottleneck

Use profiling and complexity analysis to determine the dominant cost.

Ask:

* Is the algorithm performing unnecessary comparisons?
* Is it repeatedly calculating the same result?
* Is a data structure inappropriate?
* Is memory allocation excessive?
* Is the system waiting on I/O?
* Is the problem caused by the algorithm or its environment?

Optimize the dominant bottleneck rather than making unrelated changes.

### 🖆 Select an Optimization Strategy

Choose a technique that directly addresses the bottleneck.

Examples:

* O(n²) comparisons to expected O(n) hashing.
* Repeated range sums to prefix sums.
* Recursive recomputation to memoization.
* Linear search to binary search.
* Repeated sorting to heap-based selection.
* Excessive allocation to in-place processing.

### 🖆 Prove Correctness

Verify that the optimized algorithm preserves the required result.

Use:

* Loop invariants.
* Mathematical reasoning.
* Unit tests.
* Property-based tests.
* Differential testing against a trusted implementation.
* Edge-case tests.

Performance improvements are not useful if they introduce subtle correctness errors.

### 🖆 Benchmark Again

Measure the optimized version under the same conditions as the baseline.

Compare:

* Runtime.
* Memory usage.
* Throughput.
* Tail latency.
* Behavior across different input sizes.

A change that improves one workload may degrade another.

### 🖆 Document the Trade-Off

Record:

* What was changed.
* Why it was changed.
* Which bottleneck it addresses.
* The complexity before and after.
* Measured performance results.
* Additional memory requirements.
* Remaining limitations.

This makes future maintenance and performance decisions easier.

# 🗁 Common Optimization Mistakes

### 🖆 Premature Optimization

Premature optimization means making performance changes before understanding the actual requirements or bottlenecks.

It can result in:

* Unnecessary complexity.
* Hard-to-maintain code.
* Incorrect assumptions.
* More difficult debugging.
* Wasted development time.

Establish correctness and measure performance before optimizing.

### 🖆 Optimizing the Wrong Complexity

Replacing an O(n) operation with another O(n) implementation may improve constants but does not change asymptotic growth.

This may still be worthwhile, but the expected benefit should be understood.

### 🖆 Ignoring Input Constraints

An O(n log n) algorithm may be inappropriate if the input size is tiny and a simpler O(n²) solution is sufficient.

An O(2ⁿ) algorithm may be practical for a very small `n` but unusable for larger inputs.

Always evaluate complexity against actual constraints.

### 🖆 Using the Wrong Data Structure

A technically efficient operation can become expensive when performed on an unsuitable data structure.

Examples:

* Repeatedly inserting into the beginning of a large array.
* Searching a linked list by index.
* Sorting an entire collection for each minimum lookup.
* Performing linear membership checks inside nested loops.

Analyze the complete sequence of operations.

### 🖆 Ignoring Memory Costs

An algorithm that reduces runtime by creating a huge cache may exceed available memory.

Always consider both time and space complexity.

### 🖆 Trusting a Single Benchmark

One measurement can be distorted by runtime warm-up, garbage collection, CPU scheduling, and other system activity.

Use repeated measurements and representative workloads.

### 🖆 Sacrificing Correctness

An optimization must preserve the problem's required behavior.

Do not remove validation, ignore duplicate cases, or change ordering guarantees merely to reduce execution time.

# 🗁 Practical Optimization Checklist

### 🖆 Algorithm Analysis

* [ ] Understand the problem constraints.
* [ ] Identify the dominant operation.
* [ ] Analyze time complexity.
* [ ] Analyze auxiliary space complexity.
* [ ] Consider worst-case inputs.
* [ ] Check whether repeated work exists.

### 🖆 Implementation Optimization

* [ ] Choose an appropriate data structure.
* [ ] Eliminate unnecessary nested loops.
* [ ] Reuse previously computed results.
* [ ] Apply preprocessing where beneficial.
* [ ] Avoid unnecessary allocations.
* [ ] Consider in-place operations.
* [ ] Use early termination when valid.
* [ ] Evaluate iterative and recursive approaches.

### 🖆 Validation and Benchmarking

* [ ] Preserve functional behavior.
* [ ] Test edge cases.
* [ ] Use representative datasets.
* [ ] Benchmark before and after.
* [ ] Measure memory usage.
* [ ] Consider worst-case performance.
* [ ] Document trade-offs.
* [ ] Keep the implementation maintainable.

# 🗁 Summary

Algorithm optimization improves execution efficiency while preserving correctness.

Important techniques include:

* Improving time complexity.
* Reducing auxiliary memory.
* Choosing suitable data structures.
* Eliminating redundant calculations.
* Applying memoization and tabulation.
* Using greedy and divide-and-conquer strategies.
* Improving cache locality.
* Applying amortized analysis.
* Benchmarking and profiling real workloads.

The most reliable optimization process is systematic:

1. Establish a correct baseline.
2. Measure performance.
3. Identify the actual bottleneck.
4. Select an appropriate optimization.
5. Prove correctness.
6. Benchmark the improved implementation.
7. Document the resulting trade-offs.

The goal is not to write the most complicated or shortest code. It is to build an algorithm that meets its correctness, performance, memory, and maintainability requirements.
