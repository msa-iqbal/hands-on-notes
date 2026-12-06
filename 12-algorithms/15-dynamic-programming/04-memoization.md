# Memoization

Memoization is a top-down dynamic programming technique that improves recursive algorithms by caching the results of previously solved subproblems.

When a function receives an input, it first checks whether the corresponding result has already been calculated. If the result exists in the cache, it returns that result immediately. Otherwise, it calculates the result, stores it, and returns it.

Memoization eliminates redundant recursive computations and is especially effective for problems with overlapping subproblems.

# 🗁 What Is Memoization?

Memoization is based on a simple principle:

**Calculate each distinct subproblem once and reuse its result whenever it appears again.**

Consider the Fibonacci recurrence:

\[
F(n) =
\begin{cases}
0 & n = 0 \\
1 & n = 1 \\
F(n-1) + F(n-2) & n \geq 2
\end{cases}
\]

A basic recursive implementation recalculates the same Fibonacci values repeatedly.

Memoization stores calculated values so subsequent requests can retrieve them without repeating the computation.

# 🗁 How Memoization Works

The general memoization process follows these steps:

1. Receive a request for a subproblem.
2. Check whether its result exists in the cache.
3. Return the cached result if available.
4. Otherwise, check whether the subproblem is a base case.
5. Solve the smaller subproblems recursively.
6. Combine their results.
7. Store the calculated result in the cache.
8. Return the result.

```mermaid
flowchart TD
    A["Receive Subproblem"] --> B{"Result Cached?"}
    B -->|Yes| C["Return Cached Result"]
    B -->|No| D{"Base Case?"}
    D -->|Yes| E["Return Base Result"]
    D -->|No| F["Solve Smaller Subproblems"]
    F --> G["Combine Results"]
    G --> H["Store Result"]
    H --> I["Return Result"]
```

# 🗁 Basic Recursive Implementation

Before introducing memoization, consider the ordinary recursive Fibonacci implementation.

```typescript
function fibonacciRecursive(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return n;
  }

  return (
    fibonacciRecursive(n - 1) +
    fibonacciRecursive(n - 2)
  );
}
```

This implementation is easy to understand but performs repeated calculations.

Its time complexity is exponential:

\[
O(2^n)
\]

A tighter bound is:

\[
\Theta(\varphi^n)
\]

where \(\varphi\) is the golden ratio.

Its auxiliary space complexity is \(O(n)\) because the maximum recursive depth is proportional to `n`.

# 🗁 Fibonacci Using Memoization

A `Map` can store the calculated Fibonacci values.

```typescript
function fibonacciMemoized(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const memo = new Map<number, number>();

  function solve(current: number): number {
    if (current <= 1) {
      return current;
    }

    const cached = memo.get(current);

    if (cached !== undefined) {
      return cached;
    }

    const result =
      solve(current - 1) +
      solve(current - 2);

    memo.set(current, result);

    return result;
  }

  return solve(n);
}

console.log(fibonacciMemoized(10)); // 55
console.log(fibonacciMemoized(20)); // 6765
```

The cache stores results for completed states.

For example, once `solve(5)` has been calculated, every later request for `solve(5)` returns the stored result.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), including the cache and recursion stack.

There are \(n+1\) possible states from `0` through `n`, and each non-base state is calculated only once.

# 🗁 Memoization Cache

A memoization cache is a data structure that associates a subproblem's identity with its computed result.

Common cache implementations include:

| Data Structure | Characteristics | Typical Use |
|---|---|---|
| Array | Fast indexed access | Integer-indexed states |
| Map | Flexible keys and values | General DP states |
| Object | String or symbol property keys | Simple string-keyed states |
| Set | Stores membership information | Tracking visited states |

For example, an array can be used when states are consecutive non-negative integers.

```typescript
function fibonacciWithArrayCache(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const memo: Array<number | undefined> =
    new Array(n + 1);

  function solve(current: number): number {
    if (current <= 1) {
      return current;
    }

    if (memo[current] !== undefined) {
      return memo[current];
    }

    const result =
      solve(current - 1) +
      solve(current - 2);

    memo[current] = result;

    return result;
  }

  return solve(n);
}
```

An array provides constant-time indexed access and is convenient when the state range is known.

# 🗁 Memoization With Multiple Parameters

Some problems require more than one parameter to identify a subproblem.

Consider a function whose result depends on both an array index and a remaining target.

The state is:

\[
DP(i, target)
\]

Both values must be included in the cache key.

```typescript
function subsetSumMemoized(
  numbers: number[],
  target: number
): boolean {
  if (!Number.isInteger(target) || target < 0) {
    throw new Error("Target must be a non-negative integer");
  }

  if (
    numbers.some(
      value => !Number.isInteger(value) || value < 0
    )
  ) {
    throw new Error(
      "All numbers must be non-negative integers"
    );
  }

  const memo = new Map<string, boolean>();

  function solve(index: number, remaining: number): boolean {
    if (remaining === 0) {
      return true;
    }

    if (index === numbers.length || remaining < 0) {
      return false;
    }

    const key = `${index}:${remaining}`;

    const cached = memo.get(key);

    if (cached !== undefined) {
      return cached;
    }

    const exclude = solve(index + 1, remaining);

    const include =
      numbers[index] <= remaining &&
      solve(index + 1, remaining - numbers[index]);

    const result = include || exclude;

    memo.set(key, result);

    return result;
  }

  return solve(0, target);
}

console.log(subsetSumMemoized([3, 4, 5, 2], 9)); // true
console.log(subsetSumMemoized([3, 4, 5, 2], 8)); // true
```

The state is uniquely identified by:

* `index`: the next array position to consider.
* `remaining`: the amount still needed.

Using only `index` as the cache key would be incorrect because the answer can differ depending on the remaining target.

**Complexity analysis**

Let:

* `n` be the number of elements.
* `T` be the target.

There are at most:

\[
(n+1)(T+1)
\]

distinct states.

Therefore:

* Time complexity: \(O(nT)\), assuming constant-time cache operations.
* Auxiliary space complexity: \(O(nT)\), including the cache and recursion stack.

This is pseudo-polynomial complexity because it depends on the numeric target.

# 🗁 Memoization With Two-Dimensional State

Many dynamic programming problems naturally require two-dimensional states.

Consider the 0/1 knapsack problem.

Define:

\[
DP(i, capacity)
\]

This represents the maximum value obtainable using items from index `i` onward with the remaining capacity.

```typescript
type KnapsackItem = {
  weight: number;
  value: number;
};

function knapsackMemoized(
  items: KnapsackItem[],
  capacity: number
): number {
  if (!Number.isInteger(capacity) || capacity < 0) {
    throw new Error("Capacity must be a non-negative integer");
  }

  for (const item of items) {
    if (
      !Number.isInteger(item.weight) ||
      item.weight <= 0 ||
      !Number.isFinite(item.value)
    ) {
      throw new Error("Invalid item");
    }
  }

  const memo = new Map<string, number>();

  function solve(index: number, remaining: number): number {
    if (index === items.length) {
      return 0;
    }

    const key = `${index}:${remaining}`;

    const cached = memo.get(key);

    if (cached !== undefined) {
      return cached;
    }

    const item = items[index];

    const exclude = solve(index + 1, remaining);

    const include =
      item.weight <= remaining
        ? item.value +
          solve(index + 1, remaining - item.weight)
        : Number.NEGATIVE_INFINITY;

    const result = Math.max(include, exclude);

    memo.set(key, result);

    return result;
  }

  return solve(0, capacity);
}

const items: KnapsackItem[] = [
  { weight: 2, value: 12 },
  { weight: 1, value: 10 },
  { weight: 3, value: 20 },
  { weight: 2, value: 15 }
];

console.log(knapsackMemoized(items, 5)); // 37
```

The algorithm explores both possibilities:

* Exclude the current item.
* Include the current item if it fits.

The cache prevents repeated evaluation of the same `(index, remaining)` state.

**Complexity analysis**

Let `n` be the number of items and `W` be the capacity.

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\), including the cache and recursive stack.

# 🗁 Cache Key Design

The cache key must uniquely represent the subproblem.

Suppose a state depends on:

```typescript
type State = {
  index: number;
  remainingCapacity: number;
  previousChoice: number;
};
```

A correct cache key must include all three values.

```typescript
function createCacheKey(
  index: number,
  remainingCapacity: number,
  previousChoice: number
): string {
  return `${index}:${remainingCapacity}:${previousChoice}`;
}
```

If an important state variable is omitted, different subproblems may incorrectly share the same cached result.

For composite states, consider:

* Which variables influence the answer?
* Which variables are constant throughout the algorithm?
* Which variables can be derived from other state variables?
* Can two different states produce the same key?
* Is the key representation unambiguous?

A state variable that is constant for the entire function call usually does not need to appear in every cache key.

# 🗁 Handling Cached Values Correctly

In TypeScript, a cache may contain valid values such as:

* `0`
* `false`
* `""`
* `null`

Do not use truthiness to determine whether a value has been cached.

Incorrect:

```typescript
const cached = memo.get(key);

if (cached) {
  return cached;
}
```

This fails when the cached result is `0` or `false`.

Correct for a `Map<string, number>`:

```typescript
const cached = memo.get(key);

if (cached !== undefined) {
  return cached;
}
```

Alternatively, use `memo.has(key)` when the stored value may itself be `undefined`.

```typescript
if (memo.has(key)) {
  return memo.get(key)!;
}
```

# 🗁 Memoization and Base Cases

Base cases define the smallest subproblems whose answers are known directly.

They should generally be checked before making recursive calls.

For Fibonacci:

```typescript
if (current <= 1) {
  return current;
}
```

For subset sum:

```typescript
if (remaining === 0) {
  return true;
}

if (index === numbers.length) {
  return false;
}
```

Base cases are not necessarily stored in the cache. When their computation is trivial, returning them directly is often sufficient.

However, a base case may be cached when doing so simplifies a particular implementation.

# 🗁 Memoization vs. Tabulation

Memoization and tabulation both reuse subproblem results, but their evaluation strategies differ.

| Property | Memoization | Tabulation |
|---|---|---|
| Approach | Top-down | Bottom-up |
| Execution | Recursive | Iterative |
| Evaluation order | Demand-driven | Explicit |
| Cache | Usually a map or array | Usually a DP table |
| Unneeded states | Often not calculated | May be calculated |
| Recursion stack | Required for recursive implementations | Not required |
| State dependencies | Followed recursively | Followed through loop order |

**Memoization is useful when:**

* Only a subset of possible states may be needed.
* The recurrence is naturally recursive.
* A recursive solution is easier to understand.
* The state space is sparse.

**Tabulation is useful when:**

* Most states are required.
* The evaluation order is straightforward.
* Recursion depth could become problematic.
* Iterative execution is preferable.

# 🗁 Memoization Execution Trace

Consider:

```typescript
fibonacciMemoized(5);
```

The first execution computes the required states recursively.

| State | Action | Cached Result |
|---|---|---:|
| `F(2)` | Calculate | 1 |
| `F(3)` | Calculate | 2 |
| `F(4)` | Calculate | 3 |
| `F(5)` | Calculate | 5 |

When another branch requests `F(3)` or `F(2)`, the stored result is returned instead of recalculating it.

```mermaid
flowchart TD
    A["F(5)"] --> B["F(4)"]
    A --> C["F(3)"]
    B --> D["F(3)"]
    B --> E["F(2)"]
    D --> F["Cache Hit: F(3)"]
    E --> G["Cache Hit: F(2)"]
    C --> H["Cache Hit: F(3)"]
```

The exact cache-hit sequence depends on evaluation order, but each non-base state is calculated at most once.

# 🗁 Advantages of Memoization

**Reduces repeated computation**

Previously solved states are reused instead of recalculated.

**Preserves recursive structure**

The implementation often closely follows the mathematical recurrence.

**Computes only requested states**

Unlike a full tabulation table, memoization can avoid evaluating states that are never reached.

**Supports sparse state spaces**

A `Map` can store only states that are actually visited.

**Simplifies complex transitions**

Recursive calls can make dependencies easier to express.

# 🗁 Limitations of Memoization

**Recursive call-stack usage**

Deep recursion can exceed the JavaScript runtime's call-stack limit.

**Cache memory consumption**

Large state spaces can require substantial memory.

**Cache key overhead**

Composite string keys require additional allocation and hashing work.

**Repeated cache lookups**

Each state introduces lookup and storage overhead.

**Not always suitable for all state spaces**

Some problems are better handled with iterative tabulation or specialized algorithms.

# 🗁 Common Memoization Mistakes

**Incorrect cache keys**

Omitting a variable that affects the result can cause incorrect cache reuse.

**Checking cache values with truthiness**

Valid values such as `0` and `false` may be mistaken for missing results.

**Caching before computation finishes**

A result should only be stored after the state has been completely solved.

**Missing base cases**

Incorrect or incomplete base cases can lead to infinite recursion or invalid results.

**Using memoization without overlapping subproblems**

If no state is repeated, caching may add overhead without improving asymptotic complexity.

**Ignoring recursion depth**

An algorithm may have good time complexity but still fail because its recursion depth is too large.

**Reusing a cache across incompatible inputs**

A cache must be scoped to the problem instance or include every input parameter that affects the result.

# 🗁 Complexity Analysis

A useful formula for memoized algorithms is:

\[
Time =
DistinctStates \times WorkPerState
\]

For example, if there are `n` states and each state performs constant work:

\[
O(n) \times O(1) = O(n)
\]

For a problem with two state dimensions:

\[
O(nm)
\]

If each state examines up to `k` transitions:

\[
O(nmk)
\]

Auxiliary space commonly includes:

\[
Space =
CacheSpace + RecursionStackSpace
\]

The exact complexity depends on the number of reachable states, the cost of cache operations, and the maximum recursion depth.

# 🗁 Key Takeaways

* Memoization is a top-down dynamic programming technique.
* It combines recursion with caching.
* Previously calculated states are reused.
* Every distinct state should be calculated at most once.
* Cache keys must represent all variables that influence a subproblem.
* Use explicit cache-existence checks rather than truthiness.
* Memoization can avoid calculating unreachable states.
* Recursive implementations consume call-stack space.
* Time complexity is determined by the number of distinct states and work per state.
* Tabulation is an alternative when iterative computation is more appropriate.

# 🗁 Practice Exercises

1. Implement Fibonacci using memoization with both `Map` and arrays.
2. Implement staircase counting with a memoization cache.
3. Solve the minimum-cost staircase problem using top-down DP.
4. Implement subset sum using a two-parameter cache key.
5. Implement 0/1 knapsack using memoization.
6. Explain why caching only the array index is insufficient for subset sum.
7. Demonstrate why truthiness checks fail when a cached result is `false`.
8. Compare memoization and tabulation for a problem with a sparse state space.
9. Analyze the number of states and recursion depth in a memoized algorithm.
10. Refactor a recursive algorithm to use memoization without changing its recurrence.

For every exercise, identify the state variables, define a correct cache key, establish base cases, and analyze both time and space complexity.
