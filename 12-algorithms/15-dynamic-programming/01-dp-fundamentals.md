# Dynamic Programming Fundamentals

Dynamic Programming (DP) is an algorithm design technique that solves complex problems by dividing them into smaller subproblems, solving each subproblem once, and reusing its result whenever needed.

It is particularly useful when a problem contains **overlapping subproblems** and **optimal substructure**.

Instead of repeatedly exploring the same possibilities through brute-force recursion, dynamic programming stores intermediate results to reduce computation.

# 🗁 What Is Dynamic Programming?

Consider the Fibonacci sequence:

$$
F(n) =
\begin{cases}
0 & n = 0 \\
1 & n = 1 \\
F(n-1) + F(n-2) & n \geq 2
\end{cases}
$$

A direct recursive implementation follows this mathematical definition:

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

This implementation is mathematically correct, but inefficient for larger inputs because it repeatedly calculates the same Fibonacci values.

For example, calculating `fibonacciRecursive(5)` produces overlapping calls:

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
    E --> J["F(1)"]
    E --> K["F(0)"]
    F --> L["F(1)"]
    F --> M["F(0)"]
    H --> N["F(1)"]
    H --> O["F(0)"]
```

Notice that `F(3)` and `F(2)` are calculated multiple times.

Dynamic programming avoids this repeated work by storing previously computed values.

# 🗁 The Two Defining Properties

A problem is a strong candidate for dynamic programming when it has two important properties.

**Overlapping subproblems**

The same smaller problem appears repeatedly while solving the original problem.

For example:

\[
F(5) = F(4) + F(3)
\]

Both `F(4)` and `F(3)` eventually require calculations involving `F(2)` and `F(1)`.

**Optimal substructure**

An optimal solution to a problem can be constructed from optimal solutions to its smaller subproblems.

For example, suppose the minimum cost to reach position `n` depends on the minimum costs of reaching positions `n - 1` and `n - 2`.

The recurrence may be:

\[
DP[n] = cost[n] +
\min(DP[n-1], DP[n-2])
\]

The optimal result for the current position depends on optimal results for previous positions.

These properties are related but distinct. Overlapping subproblems explain why caching is useful; optimal substructure explains why smaller solutions can be combined to obtain a larger solution.

# 🗁 Dynamic Programming vs. Brute Force

Brute-force recursion explores possible solutions without necessarily storing previously calculated results.

Dynamic programming reuses results for equivalent states.

Consider the number of ways to climb a staircase when each move can climb either one or two steps.

The recurrence is:

\[
ways(n) = ways(n-1) + ways(n-2)
\]

Base cases:

\[
ways(0) = 1
\]

\[
ways(1) = 1
\]

The recursive implementation is:

```typescript
function countWaysRecursive(steps: number): number {
  if (!Number.isInteger(steps) || steps < 0) {
    throw new Error("steps must be a non-negative integer");
  }

  if (steps <= 1) {
    return 1;
  }

  return (
    countWaysRecursive(steps - 1) +
    countWaysRecursive(steps - 2)
  );
}
```

The number of recursive calls grows exponentially.

Dynamic programming reduces the repeated computation by calculating each state once.

# 🗁 The Five Main Steps of DP Design

A systematic approach makes dynamic programming problems easier to solve.

**Define the state**

Determine what information uniquely identifies a subproblem.

For the staircase problem:

\[
DP[i] = \text{number of ways to reach step } i
\]

**Define the transition**

Determine how the current state depends on previous states.

\[
DP[i] = DP[i-1] + DP[i-2]
\]

**Define the base cases**

Identify states whose answers are already known.

\[
DP[0] = 1
\]

\[
DP[1] = 1
\]

**Choose a computation strategy**

Use either:

* Memoization: solve recursively and cache results.
* Tabulation: solve iteratively from smaller states to larger states.

**Determine the final answer**

Identify which state represents the original problem.

For the staircase problem:

\[
Answer = DP[n]
\]

# 🗁 State Representation

A DP state describes a smaller version of the original problem.

The state design depends on the information required to solve that subproblem.

Common state representations include:

| State Type | Example | Meaning |
|---|---|---|
| One-dimensional | `dp[i]` | Answer for position `i` |
| Two-dimensional | `dp[i][j]` | Answer using two indices |
| Three-dimensional | `dp[i][j][k]` | Answer with three independent state variables |
| Bitmask | `dp[mask]` | Answer for a selected subset |
| Interval | `dp[left][right]` | Answer for a range |
| Tree-based | `dp[node][state]` | Answer for a tree node under a particular condition |

A good state should contain enough information to calculate future transitions without retaining unnecessary details about the entire history.

# 🗁 Recurrence Relations

A recurrence relation expresses a state in terms of smaller states.

For example, the Fibonacci recurrence is:

\[
DP[n] = DP[n-1] + DP[n-2]
\]

The minimum-cost staircase recurrence is:

\[
DP[n] = cost[n] +
\min(DP[n-1], DP[n-2])
\]

A recurrence generally needs three elements:

* Base cases.
* Transition rules.
* A valid evaluation order.

An incorrect recurrence produces an incorrect algorithm even if its implementation is technically sound.

# 🗁 Memoization Example

Memoization is a top-down dynamic programming technique.

It starts by solving the original problem recursively. Once a state is calculated, its result is stored in a cache.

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

Each Fibonacci state is calculated once.

**Complexity analysis**

* Time complexity: \(O(n)\), because there are `n + 1` distinct states and each requires constant work.
* Auxiliary space complexity: \(O(n)\), for the memoization cache and recursive call stack.

This implementation uses JavaScript numbers, so exact integer results are limited to the safe integer range. For larger Fibonacci values, use `bigint`.

# 🗁 Tabulation Example

Tabulation is a bottom-up dynamic programming technique.

It calculates smaller states first and uses them to calculate larger states.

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

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\), for the DP array.

Unlike memoization, this implementation does not use recursive calls.

# 🗁 Space Optimization

Some DP problems only require a limited number of previous states.

In the Fibonacci example, calculating the next value requires only the previous two values.

Therefore, the entire DP array is unnecessary.

```typescript
function fibonacciOptimized(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n <= 1) {
    return n;
  }

  let previous = 0;
  let current = 1;

  for (let i = 2; i <= n; i++) {
    const next = previous + current;

    previous = current;
    current = next;
  }

  return current;
}

console.log(fibonacciOptimized(10)); // 55
```

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

This optimization is possible because the recurrence depends only on two previous states.

Space optimization is not always possible. Some problems require access to a larger portion of the DP table or need the table to reconstruct an actual solution.

# 🗁 Visualizing the Dynamic Programming Process

The following diagram shows the general workflow:

```mermaid
flowchart TD
    A["Define Original Problem"] --> B["Identify Smaller Subproblems"]
    B --> C["Check Overlapping Subproblems"]
    C --> D["Check Optimal Substructure"]
    D --> E["Define DP State"]
    E --> F["Write Recurrence Relation"]
    F --> G["Identify Base Cases"]
    G --> H{"Choose Approach"}
    H --> I["Memoization"]
    H --> J["Tabulation"]
    I --> K["Calculate Final Answer"]
    J --> K
    K --> L["Analyze Complexity"]
    L --> M["Optimize Space if Possible"]
```

# 🗁 Common Dynamic Programming Patterns

Many DP problems can be classified into recognizable patterns.

**Counting problems**

Calculate the number of ways to achieve a particular result.

Examples:

* Climbing stairs.
* Coin change combinations.
* Counting paths through a grid.

**Optimization problems**

Find the minimum or maximum achievable value.

Examples:

* Minimum-cost climbing stairs.
* 0/1 knapsack.
* Minimum number of coins.

**Decision problems**

Determine whether a particular result is possible.

Examples:

* Subset sum.
* Partition equal subset sum.
* Word break.

**Sequence problems**

Analyze relationships between elements or subsequences.

Examples:

* Longest common subsequence.
* Longest increasing subsequence.
* Edit distance.

Recognizing these patterns helps identify useful state definitions and recurrence relations.

# 🗁 When Dynamic Programming Is Not Appropriate

Dynamic programming is not automatically the best solution for every problem.

It may be unnecessary or inefficient when:

* Subproblems do not overlap.
* A simpler greedy algorithm has a provably optimal solution.
* A direct mathematical formula solves the problem more efficiently.
* The state space is too large to store or evaluate.
* The problem does not have a useful decomposition into smaller states.

For example, finding the maximum element in an unsorted array requires a straightforward linear scan. A DP table would introduce unnecessary complexity.

# 🗁 Common Mistakes

**Incorrect state definition**

A state that omits important information may combine subproblems incorrectly.

**Missing base cases**

Without correct base cases, recursive implementations may fail to terminate or produce incorrect results.

**Incorrect transition**

A recurrence that overlooks a valid choice or includes an invalid choice produces incorrect answers.

**Incorrect evaluation order**

Tabulation must calculate dependencies before the states that use them.

**Unnecessary state storage**

Storing every historical value can waste memory when only a few previous states are required.

**Confusing memoization with tabulation**

Memoization is generally top-down and recursive; tabulation is generally bottom-up and iterative.

**Ignoring numeric limits**

TypeScript's `number` type cannot represent every arbitrarily large integer exactly. Use `bigint` when exact large integer arithmetic is required.

# 🗁 Key Takeaways

* Dynamic programming avoids repeated calculations by storing subproblem results.
* Overlapping subproblems and optimal substructure are its two defining properties.
* A DP state represents a smaller problem.
* A recurrence relation describes the relationship between states.
* Base cases provide known starting values.
* Memoization uses recursion and caching.
* Tabulation uses iterative computation.
* Space optimization reduces storage when only a limited number of previous states are required.
* Complexity depends on the number of states and the work performed per state.
* Correct state design is fundamental to solving DP problems.

# 🗁 Practice Exercises

1. Implement Fibonacci using recursion, memoization, and tabulation.
2. Count the number of ways to climb `n` stairs when one or two steps are allowed.
3. Calculate the minimum cost to reach the top of a staircase.
4. Determine whether an integer can be represented as a sum of selected elements from an array.
5. Find the minimum number of operations needed to reduce an integer to one using specified operations.
6. Compare the time and space complexity of memoization and tabulation.
7. Optimize a one-dimensional DP implementation to use constant auxiliary space when possible.

For each exercise, identify the state, recurrence relation, base cases, and final answer before writing the TypeScript implementation.
