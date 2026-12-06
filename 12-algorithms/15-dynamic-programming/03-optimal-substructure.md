# Optimal Substructure

Optimal substructure is one of the two defining properties of dynamic programming. It means that an optimal solution to a problem can be constructed using optimal solutions to its smaller subproblems.

This property allows an algorithm to solve smaller instances first and combine their results to obtain an optimal solution to the original problem.

Optimal substructure is especially important in optimization problems involving minimum cost, maximum profit, shortest paths, and resource allocation.

# 🗁 What Is Optimal Substructure?

A problem has optimal substructure when an optimal solution contains optimal solutions to appropriately defined subproblems.

Consider finding the shortest path from vertex `A` to vertex `D`.

Suppose the shortest path is:

```text
A → B → C → D
```

If this is truly the shortest path from `A` to `D`, then the portion:

```text
B → C → D
```

must also be a shortest path from `B` to `D`, assuming the same graph and path constraints.

Otherwise, if a shorter path existed from `B` to `D`, replacing that portion would produce a shorter path from `A` to `D`, contradicting the assumption that the original path was optimal.

This is an example of optimal substructure.

# 🗁 The Mathematical Principle

Suppose a problem has an optimal solution \(S\), constructed from smaller subproblems:

\[
S = Combine(S_1, S_2, \ldots, S_k)
\]

If the problem has optimal substructure, the relevant smaller solutions \(S_1, S_2, \ldots, S_k\) can be chosen optimally for their respective subproblems.

For a minimization problem:

\[
OptimalCost(n) =
\min_{c \in Choices(n)}
\left(
Cost(c) + OptimalCost(Subproblem(c))
\right)
\]

For a maximization problem:

\[
OptimalValue(n) =
\max_{c \in Choices(n)}
\left(
Value(c) + OptimalValue(Subproblem(c))
\right)
\]

These expressions describe a common DP structure:

* Enumerate valid choices.
* Evaluate the corresponding smaller states.
* Combine the transition cost or value with each subproblem result.
* Select the minimum or maximum.

The exact recurrence depends on the problem's constraints and state definition.

# 🗁 Shortest Path Example

Consider a weighted directed graph:

```mermaid
flowchart LR
    A["A"] -->|"2"| B["B"]
    A -->|"5"| C["C"]
    B -->|"1"| C
    B -->|"4"| D["D"]
    C -->|"2"| D
```

There are multiple paths from `A` to `D`.

| Path | Total Cost |
|---|---:|
| A → B → D | 6 |
| A → C → D | 7 |
| A → B → C → D | 5 |

The shortest path is:

```text
A → B → C → D
```

Its total cost is:

\[
2 + 1 + 2 = 5
\]

The subpath from `B` to `D` is:

```text
B → C → D
```

Its cost is:

\[
1 + 2 = 3
\]

This is also the shortest path from `B` to `D`.

The optimal solution contains an optimal solution to its subproblem.

# 🗁 Shortest Path Recurrence

For a directed graph with non-negative edge weights, define:

\[
dist(v) = \text{shortest distance from source } s \text{ to } v
\]

A shortest-path relaxation considers an edge from `u` to `v`:

\[
dist(v) =
\min(dist(v), dist(u) + weight(u,v))
\]

This recurrence-like update uses a known shortest distance to extend a path.

For graphs without negative cycles, shortest paths can be computed using algorithms such as Bellman-Ford. Dijkstra's algorithm is appropriate when all edge weights are non-negative.

The recurrence alone does not determine the correct algorithm; the graph's properties and dependency structure matter.

# 🗁 Minimum Cost Problems

Optimal substructure frequently appears in problems that ask for the minimum cost of reaching a state.

Consider a staircase where each position has a cost. A person can move one or two steps at a time.

Define:

\[
DP[i] = \text{minimum cost to reach position } i
\]

The person can reach position `i` from either `i - 1` or `i - 2`.

Therefore:

\[
DP[i] =
cost[i] +
\min(DP[i-1], DP[i-2])
\]

The minimum-cost solution for position `i` is constructed from the minimum-cost solutions for its predecessor positions.

```typescript
function minCostToReachPosition(cost: number[]): number {
  if (cost.some(value => !Number.isFinite(value))) {
    throw new Error("All costs must be finite numbers");
  }

  const n = cost.length;

  if (n === 0) {
    return 0;
  }

  const dp: number[] = new Array(n).fill(0);

  dp[0] = cost[0];

  if (n > 1) {
    dp[1] = cost[1];
  }

  for (let i = 2; i < n; i++) {
    dp[i] =
      cost[i] +
      Math.min(dp[i - 1], dp[i - 2]);
  }

  return Math.min(dp[n - 1], dp[n - 2] ?? Infinity);
}

console.log(minCostToReachPosition([10, 15, 20])); // 15
```

This implementation calculates the minimum cost to reach the final position by stepping on it, or the position immediately before it. For a conventional staircase where the destination is beyond the last cost element, the final transition should instead be modeled explicitly.

**Complexity analysis**

* Time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(n)\).

# 🗁 Maximum Value Problems

Optimal substructure also appears in maximization problems.

Consider the 0/1 knapsack problem.

Each item has:

* A weight.
* A value.

The objective is to maximize total value without exceeding the capacity.

Define:

\[
DP[i][w] =
\text{maximum value using the first } i
\text{ items with capacity } w
\]

For an item with weight \(weight_i\) and value \(value_i\), there are two choices.

**Exclude the item**

\[
DP[i-1][w]
\]

**Include the item**

\[
value_i + DP[i-1][w-weight_i]
\]

The transition becomes:

\[
DP[i][w] =
\max
\begin{cases}
DP[i-1][w] \\
value_i + DP[i-1][w-weight_i]
\end{cases}
\]

The inclusion choice is only valid when:

\[
weight_i \leq w
\]

This works because an optimal solution either includes the current item or excludes it. In either case, the remaining problem must also be solved optimally.

# 🗁 Optimal Substructure in 0/1 Knapsack

```typescript
type Item = {
  weight: number;
  value: number;
};

function knapsack(
  items: Item[],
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

  const dp: number[][] = Array.from(
    { length: items.length + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= items.length; i++) {
    const item = items[i - 1];

    for (let w = 0; w <= capacity; w++) {
      const exclude = dp[i - 1][w];

      const include =
        item.weight <= w
          ? item.value + dp[i - 1][w - item.weight]
          : Number.NEGATIVE_INFINITY;

      dp[i][w] = Math.max(exclude, include);
    }
  }

  return dp[items.length][capacity];
}

const items: Item[] = [
  { weight: 2, value: 12 },
  { weight: 1, value: 10 },
  { weight: 3, value: 20 },
  { weight: 2, value: 15 }
];

console.log(knapsack(items, 5)); // 37
```

**Complexity analysis**

Let:

* `n` be the number of items.
* `W` be the capacity.

Then:

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

This is pseudo-polynomial time because the complexity depends on the numeric capacity, not only on the number of bits required to represent it.

# 🗁 Optimal Substructure Does Not Guarantee Greedy Correctness

An important distinction is that optimal substructure does not automatically mean a greedy algorithm will work.

Dynamic programming may need to compare several choices before identifying the optimal result.

Consider 0/1 knapsack:

| Item | Weight | Value | Value per Weight |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

Capacity:

\[
W = 50
\]

Choosing items by the highest value-to-weight ratio selects A and B:

\[
60 + 100 = 160
\]

However, choosing B and C gives:

\[
100 + 120 = 220
\]

The ratio-based greedy choice is not optimal for this 0/1 knapsack instance.

Dynamic programming evaluates both inclusion and exclusion possibilities.

By contrast, the fractional knapsack problem allows taking part of an item. Sorting by value-to-weight ratio is optimal for that problem.

The key distinction is the structure of the available choices, not simply the presence of optimal substructure.

# 🗁 Optimal Substructure vs. Overlapping Subproblems

These properties are related but describe different characteristics.

| Property | What It Explains | Main Question |
|---|---|---|
| Optimal substructure | How smaller optimal solutions combine into a larger optimal solution | Can an optimal solution be built from optimal subproblem solutions? |
| Overlapping subproblems | Why caching can eliminate repeated computation | Are the same subproblems solved multiple times? |

A problem suitable for dynamic programming generally benefits from both properties.

A problem may have optimal substructure without substantial overlap. Merge sort, for example, combines independently sorted partitions.

# 🗁 Proving Optimal Substructure

A common way to establish optimal substructure is to use an optimality argument.

A practical proof structure is:

1. Assume an optimal solution to the original problem exists.
2. Identify the smaller subproblems contained in that solution.
3. Assume one of those subproblem solutions is not optimal.
4. Replace it with a better solution to that subproblem.
5. Show that this replacement improves the original solution.
6. Derive a contradiction with the assumption that the original solution was optimal.

This is often called a replacement or contradiction argument.

For shortest paths, replacing a non-shortest subpath with a shorter one would improve the complete path. Therefore, every subpath of a shortest path must itself be shortest between its endpoints.

# 🗁 Conditions and Limitations

When defining optimal substructure, pay attention to the problem's constraints.

**State completeness**

A state must contain all information needed to determine future decisions.

For example, a shortest-path state may need both the current vertex and additional constraints such as the number of edges already used.

**Feasible transitions**

Only transitions that satisfy the original problem's constraints should be considered.

**Correct subproblem boundaries**

The smaller problem must represent the same optimization objective under the appropriate reduced constraints.

**Negative cycles and unbounded objectives**

Some optimization problems do not have a finite optimal solution. For example, a shortest-path problem with a reachable negative cycle may have no finite minimum path cost.

**Reconstruction requirements**

If the problem asks for the actual selected items or path, storing only the optimal value may not be sufficient. Additional decisions or predecessor information may be needed.

# 🗁 Common Mistakes

**Assuming every smaller solution is automatically optimal**

A recurrence must explicitly choose the best feasible combination of smaller solutions.

**Confusing optimal substructure with greedy choice**

Optimal substructure supports DP decomposition. Greedy algorithms require additional justification for making an irreversible local choice.

**Ignoring state information**

A subproblem may need additional constraints or context to preserve correctness.

**Using an invalid recurrence**

A recurrence that excludes valid choices or includes impossible transitions cannot guarantee an optimal result.

**Proving only the example**

A few successful examples do not establish optimal substructure. A proof must explain why the property holds for all valid instances.

# 🗁 Key Takeaways

* Optimal substructure means an optimal solution can be constructed from optimal solutions to smaller subproblems.
* Shortest paths and knapsack are common examples.
* A recurrence expresses how smaller optimal results contribute to a larger solution.
* Both minimization and maximization problems can have optimal substructure.
* Optimal substructure alone does not guarantee that a greedy algorithm is correct.
* Overlapping subproblems explain the benefit of caching, while optimal substructure explains how solutions can be combined.
* Correct state design and valid transitions are essential.
* Replacement and contradiction arguments are useful techniques for proving optimal substructure.

# 🗁 Practice Exercises

1. Explain why every subpath of a shortest path must also be a shortest path between its endpoints.
2. Derive the recurrence relation for the 0/1 knapsack problem.
3. Explain why value-to-weight ratio does not guarantee an optimal solution for 0/1 knapsack.
4. Identify the optimal substructure in the minimum-cost staircase problem.
5. Compare optimal substructure with overlapping subproblems using Fibonacci and merge sort.
6. Prove that an optimal solution to a minimum-cost path problem contains optimal subpaths under the same constraints.
7. Design a state for a shortest-path problem where paths may contain at most `k` edges.
8. Explain why an optimization problem with a reachable negative cycle may not have a finite shortest-path answer.

For each problem, identify the smaller optimization problems and explain why their optimal solutions are sufficient to construct an optimal solution to the original problem.
