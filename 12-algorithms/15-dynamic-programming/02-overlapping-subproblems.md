# Overlapping Subproblems

Overlapping subproblems are one of the two defining properties of dynamic programming. They occur when solving a problem requires solving the same smaller subproblems multiple times.

Instead of recalculating identical results, dynamic programming stores previously computed answers and reuses them.

This reduces redundant computation and can transform an inefficient recursive algorithm into an efficient solution.

# 🗁 What Are Overlapping Subproblems?

A problem has overlapping subproblems when its recursive decomposition repeatedly produces identical smaller problems.

Consider the Fibonacci recurrence:

\[
F(n) = F(n-1) + F(n-2)
\]

To calculate `F(5)`, the algorithm calculates `F(4)` and `F(3)`. However, calculating `F(4)` also requires `F(3)`.

Therefore, `F(3)` is evaluated more than once.

```mermaid
flowchart TD
    A["F(5)"] --> B["F(4)"]
    A --> C["F(3)"]
    B --> D["F(3)"]
    B --> E["F(2)"]
    C --> F["F(2)"]
    C --> G["F(1)"]
    D --> H["F(2)"]
    D --> I["F(1)"]
```

The repeated nodes represent overlapping subproblems:

* `F(3)` appears more than once.
* `F(2)` appears multiple times.
* `F(1)` appears multiple times.

Each repeated state produces the same result, so recalculating it is unnecessary.

# 🗁 Recursive Decomposition

A recursive algorithm breaks a problem into smaller instances of itself.

For example:

\[
F(5) = F(4) + F(3)
\]

Expanding the recursive calls:

\[
F(4) = F(3) + F(2)
\]

\[
F(3) = F(2) + F(1)
\]

The same subproblems appear through different recursive paths.

This creates a recursion tree in which multiple nodes represent identical states.

The important distinction is that identical states represent identical subproblems, even when they are reached through different branches.

# 🗁 Fibonacci Without Caching

The following implementation directly follows the recursive definition:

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

For every non-base state, the function makes two recursive calls.

The same Fibonacci values are recalculated repeatedly.

**Complexity analysis**

* Time complexity: \(O(2^n)\) as a simple upper bound; the tighter growth is \(\Theta(\varphi^n)\), where \(\varphi\) is the golden ratio.
* Auxiliary space complexity: \(O(n)\), due to the maximum recursion depth.

The exponential time complexity makes this implementation impractical for sufficiently large inputs.

# 🗁 Identifying Repeated Subproblems

A useful technique is to draw the recursion tree and inspect whether the same state appears in multiple branches.

For Fibonacci:

```mermaid
flowchart TD
    A["F(5)"] --> B["F(4)"]
    A --> C["F(3)"]
    B --> D["F(3)"]
    B --> E["F(2)"]
    D --> F["F(2)"]
    D --> G["F(1)"]
    C --> H["F(2)"]
    C --> I["F(1)"]
    E --> J["F(1)"]
    E --> K["F(0)"]
```

A state can be identified by its input value.

For example:

* `F(4)` is one distinct state.
* Every occurrence of `F(3)` represents the same state.
* Every occurrence of `F(2)` represents the same state.

The number of recursive calls can be much larger than the number of distinct states.

That difference is the opportunity dynamic programming exploits.

# 🗁 Memoization: Reusing Previous Results

Memoization stores the result of each completed subproblem.

Before calculating a state, the algorithm checks whether its result already exists in the cache.

If the result exists, it returns the cached value. Otherwise, it calculates the result, stores it, and returns it.

```typescript
function fibonacciMemoized(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const memo = new Map<number, number>();

  function solve(current: number): number {
    const cached = memo.get(current);

    if (cached !== undefined) {
      return cached;
    }

    if (current <= 1) {
      return current;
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
```

Each non-base Fibonacci state is calculated once.

The cache prevents repeated evaluation of previously solved states.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), including the cache and recursion stack.

The number of distinct states is linear in `n`, and each state performs constant work apart from its recursive dependencies.

# 🗁 Memoization Execution Flow

```mermaid
flowchart TD
    A["Request State"] --> B{"Already Cached?"}
    B -->|Yes| C["Return Cached Result"]
    B -->|No| D{"Is Base Case?"}
    D -->|Yes| E["Return Base Result"]
    D -->|No| F["Solve Smaller States"]
    F --> G["Combine Results"]
    G --> H["Store Result in Cache"]
    H --> I["Return Result"]
```

The cache changes the behavior of recursive computation.

Instead of recalculating a state every time it is requested, the algorithm evaluates it once and reuses its result.

# 🗁 Tabulation: Computing Each State Once

Tabulation avoids recursive calls by calculating states iteratively.

For Fibonacci, the smallest states are calculated first:

\[
DP[0] = 0
\]

\[
DP[1] = 1
\]

Then each subsequent state is computed using the previous two states.

```typescript
function fibonacciTabulated(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return n;
  }

  const dp: number[] = new Array(n + 1).fill(0);

  dp[0] = 0;
  dp[1] = 1;

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}

console.log(fibonacciTabulated(10)); // 55
```

Every state is calculated exactly once.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), for the DP array.

Tabulation is particularly useful when the dependency order is straightforward and recursion is unnecessary.

# 🗁 State Count and Complexity

A useful way to analyze a DP algorithm is:

\[
Time = NumberOfStates \times WorkPerState
\]

Suppose a problem has `n + 1` distinct states and each state requires constant work.

Then:

\[
O(n) \times O(1) = O(n)
\]

For a two-dimensional problem with `n × m` states:

\[
O(nm)
\]

If each state examines up to `k` possible transitions:

\[
O(nmk)
\]

This analysis explains why dynamic programming can be efficient even when the original recursive implementation has an exponential number of calls.

The state count alone does not determine complexity. The work performed by each state must also be considered.

# 🗁 Example: Counting Staircase Paths

Suppose a staircase has `n` steps. A person can climb either one or two steps at a time.

Determine the number of distinct ways to reach the top.

Define:

\[
DP[n] = \text{number of ways to reach step } n
\]

To reach step `n`, the final move must come from either:

* Step `n - 1`, using one step.
* Step `n - 2`, using two steps.

Therefore:

\[
DP[n] = DP[n-1] + DP[n-2]
\]

Base cases:

\[
DP[0] = 1
\]

\[
DP[1] = 1
\]

The implementation using memoization is:

```typescript
function countStaircaseWays(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  const memo = new Map<number, number>();

  function solve(step: number): number {
    if (step <= 1) {
      return 1;
    }

    const cached = memo.get(step);

    if (cached !== undefined) {
      return cached;
    }

    const result =
      solve(step - 1) +
      solve(step - 2);

    memo.set(step, result);

    return result;
  }

  return solve(n);
}

console.log(countStaircaseWays(5)); // 8
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

The same smaller staircase problems occur through multiple recursive paths. Memoization ensures each distinct step count is solved once.

# 🗁 Example: Minimum Cost to Reach the Top

Consider an array where `cost[i]` represents the cost of stepping on position `i`.

A person can move one or two positions at a time and may start at position `0` or position `1`.

The goal is to reach the position immediately beyond the last array element with minimum total cost.

Define:

\[
DP[i] = \text{minimum cost to reach position } i
\]

For positions within the array:

\[
DP[i] =
cost[i] + \min(DP[i-1], DP[i-2])
\]

The final position is beyond the array, so its cost is zero.

```typescript
function minCostClimbingStairs(cost: number[]): number {
  if (cost.some(value => !Number.isFinite(value))) {
    throw new Error("All costs must be finite numbers");
  }

  const n = cost.length;

  if (n <= 1) {
    return 0;
  }

  const memo = new Map<number, number>();

  function solve(position: number): number {
    if (position >= n) {
      return 0;
    }

    const cached = memo.get(position);

    if (cached !== undefined) {
      return cached;
    }

    const result =
      cost[position] +
      Math.min(
        solve(position + 1),
        solve(position + 2)
      );

    memo.set(position, result);

    return result;
  }

  return Math.min(solve(0), solve(1));
}

console.log(minCostClimbingStairs([10, 15, 20])); // 15
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), including memoization and recursion depth.

The same positions are reached through different paths. Caching prevents those positions from being solved repeatedly.

# 🗁 Overlapping Subproblems vs. Independent Subproblems

Not every recursive algorithm contains overlapping subproblems.

Consider merge sort.

Merge sort divides an array into smaller, disjoint ranges, sorts them, and merges the results.

Its recursive subproblems are generally independent: the left half and right half represent different ranges.

```mermaid
flowchart TD
    A["Array"] --> B["Left Half"]
    A --> C["Right Half"]
    B --> D["Sort Left Half"]
    C --> E["Sort Right Half"]
    D --> F["Merge"]
    E --> F
    F --> G["Sorted Array"]
```

Merge sort benefits from divide and conquer rather than memoization.

Its time complexity is \(O(n \log n)\), and caching the sorted result of each range is generally unnecessary because those ranges are not repeatedly requested.

The distinction is important:

* Overlapping subproblems suggest that caching can eliminate repeated work.
* Independent subproblems can often be solved separately without caching.

# 🗁 Overlapping Subproblems and Optimal Substructure

Overlapping subproblems and optimal substructure are separate properties.

A problem may contain overlapping subproblems without having the optimal substructure required by a particular optimization formulation.

Likewise, a problem may have optimal substructure without significant overlap between its subproblems.

For example:

* Fibonacci has overlapping subproblems and a recurrence that combines smaller results.
* Merge sort has a divide-and-conquer structure with independent subproblems.
* Shortest-path problems can have optimal substructure, and certain formulations also exhibit overlapping subproblems.

Both properties are important when identifying suitable dynamic programming formulations.

# 🗁 Common Mistakes

**Caching incomplete results**

A state should only be marked as computed after its result has been fully calculated.

**Using an ambiguous cache lookup**

A valid result may be `0`, `false`, or another falsy value. Avoid checking cache existence using truthiness alone.

Use an explicit check such as:

```typescript
const cached = memo.get(state);

if (cached !== undefined) {
  return cached;
}
```

For a cache where `undefined` itself is a valid stored result, use `memo.has(state)`.

**Choosing an incomplete state key**

If two subproblems have different answers but share the same cache key, the algorithm may return an incorrect result.

Include every variable that affects the subproblem's answer in the state representation.

**Assuming every recursive algorithm needs memoization**

Caching independent subproblems may add overhead without reducing meaningful repeated computation.

**Ignoring memory complexity**

Memoization uses memory for cached states and may also consume recursion-stack space.

# 🗁 Key Takeaways

* Overlapping subproblems occur when identical smaller problems appear multiple times.
* Recursive trees help reveal repeated states.
* Memoization stores results of solved states.
* Tabulation calculates states iteratively.
* A DP algorithm's complexity depends on the number of distinct states and the work per state.
* State keys must uniquely represent the information needed to solve a subproblem.
* Independent subproblems do not necessarily benefit from caching.
* Overlapping subproblems are one defining property of dynamic programming, but optimal substructure is also important.

# 🗁 Practice Exercises

1. Draw the recursion tree for `fibonacciRecursive(6)` and identify repeated states.
2. Implement Fibonacci using a `Map` for memoization.
3. Implement staircase counting using both memoization and tabulation.
4. Solve minimum-cost staircase climbing using memoization.
5. Identify the number of distinct states in a two-dimensional grid path problem.
6. Explain why merge sort does not normally require memoization.
7. Design a cache key for a problem whose state depends on both an array index and a remaining target.
8. Analyze the number of states and work per state in a given DP recurrence.

For every exercise, identify repeated subproblems before selecting a dynamic programming approach.
