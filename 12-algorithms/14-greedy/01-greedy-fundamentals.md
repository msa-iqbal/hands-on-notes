# Greedy Fundamentals

Greedy algorithms solve optimization problems by repeatedly selecting the locally best available option according to a defined strategy.

The central idea is to make a decision that appears optimal at the current stage, commit to that decision, and continue solving the remaining problem.

Unlike dynamic programming, a standard greedy algorithm does not reconsider previously selected choices. Its efficiency comes from reducing the search space through a sequence of carefully justified decisions.

# 🗁 Understanding Greedy Algorithms

A greedy algorithm constructs a solution incrementally.

At each step, it:

* Identifies available candidates.
* Evaluates candidates using a selection criterion.
* Chooses the locally optimal candidate.
* Checks whether the choice is feasible.
* Updates the current solution.
* Repeats until the problem is solved.

### 🖆 General Greedy Process

```mermaid
flowchart TD
    A["Start"] --> B["Initialize solution"]
    B --> C["Generate available candidates"]
    C --> D["Evaluate candidates"]
    D --> E["Choose the best candidate"]
    E --> F{"Is the choice feasible?"}
    F -->|No| G["Discard candidate"]
    F -->|Yes| H["Commit candidate"]
    G --> I{"More candidates?"}
    H --> I
    I -->|Yes| C
    I -->|No| J["Return solution"]
```

The selection criterion depends entirely on the problem. It may involve minimum cost, maximum value, earliest finishing time, shortest distance, or another measurable property.

# 🗁 Characteristics of Greedy Algorithms

### 🖆 Local Optimization

A greedy algorithm optimizes the current decision rather than evaluating every possible combination of decisions.

For example, when scheduling compatible activities, selecting the activity with the earliest finishing time can preserve more opportunities for future activities.

### 🖆 Irrevocable Decisions

Once a candidate is selected, a standard greedy algorithm does not backtrack to replace that choice.

This distinguishes greedy algorithms from backtracking, which explores alternatives and reverses decisions when necessary.

### 🖆 Incremental Construction

The solution is built one decision at a time.

Each selected candidate contributes to the final solution while preserving the required constraints.

### 🖆 Feasibility Preservation

A valid greedy algorithm must ensure that every committed decision keeps the partial solution feasible.

For example, a minimum spanning tree algorithm must not introduce a cycle when selecting an edge.

### 🖆 Optimization Objective

A greedy algorithm generally attempts to minimize or maximize an objective function.

Examples:

* Minimize total connection cost.
* Maximize the number of compatible activities.
* Minimize weighted path distance.
* Minimize the total encoded message length.

# 🗁 Essential Properties

Two important properties help determine whether a greedy approach can produce an optimal solution.

### 🖆 Greedy-Choice Property

The greedy-choice property means that there is an optimal solution containing the locally optimal choice selected by the algorithm.

This is stronger than saying that the choice looks reasonable.

It establishes that making the greedy choice first does not eliminate every globally optimal solution.

For example, consider activity selection. Let `a` be an activity with the earliest finishing time.

An optimal schedule can be transformed into one that starts with `a` by replacing its first activity with `a`. Since `a` finishes no later than the replaced activity, the remaining selected activities remain compatible.

Therefore, selecting the earliest-finishing activity is a safe first decision.

### 🖆 Optimal Substructure

Optimal substructure means that an optimal solution to a problem can be constructed using optimal solutions to its remaining subproblems.

After making a valid greedy decision, the remaining problem must retain the properties needed to construct an optimal solution.

For activity selection, after selecting an activity that finishes at time `f`, the remaining problem is to select the maximum number of activities that start at or after `f`.

The remaining activities form another activity-selection problem.

### 🖆 Feasible Solution

A feasible solution satisfies all constraints imposed by the problem.

Examples:

* Selected activities do not overlap.
* A spanning tree remains connected and acyclic.
* A knapsack's total selected weight does not exceed its capacity.
* A constructed prefix code satisfies the prefix-free property.

### 🖆 Optimal Solution

An optimal solution is a feasible solution with the best possible objective value.

For a minimization problem, it has the lowest cost.

For a maximization problem, it has the highest value.

A greedy algorithm may always produce a feasible solution without necessarily producing an optimal one. These are separate correctness requirements.

# 🗁 Greedy Algorithm Design

A systematic design process helps avoid choosing an incorrect greedy strategy.

### 🖆 Define the Objective Function

First, determine exactly what must be optimized.

For example, in activity selection:

\[
\text{Maximize } |S|
\]

where `S` is a set of mutually compatible activities.

In fractional knapsack:

\[
\text{Maximize } \sum_{i=1}^{n} v_i x_i
\]

subject to:

\[
\sum_{i=1}^{n} w_i x_i \leq W
\]

and:

\[
0 \leq x_i \leq 1
\]

Here:

* \(v_i\) is an item's value.
* \(w_i\) is its weight.
* \(W\) is the capacity.
* \(x_i\) is the selected fraction.

### 🖆 Identify Candidate Choices

Determine which decisions are available at each stage.

For an activity-selection problem, candidates are activities that do not overlap previously selected activities.

For a minimum spanning tree problem, candidates are edges that connect different components.

### 🖆 Define the Greedy Criterion

Choose a measurable rule for ranking candidates.

Examples:

| Problem | Greedy criterion |
|---|---|
| Activity selection | Earliest finishing time |
| Fractional Knapsack | Highest value-to-weight ratio |
| Kruskal's algorithm | Lowest edge weight |
| Prim's algorithm | Lowest edge connecting the tree to an outside vertex |
| Huffman coding | Two lowest frequencies |

The criterion must be justified by the problem's mathematical structure.

### 🖆 Check Feasibility

Before committing to a candidate, ensure that it does not violate constraints.

A candidate may have an excellent score but still be invalid.

### 🖆 Update the State

After selecting a candidate, update the remaining problem.

For example:

* Remove the selected activity and incompatible activities.
* Reduce the remaining knapsack capacity.
* Merge connected components after selecting an edge.
* Combine two frequency nodes when constructing a Huffman tree.

### 🖆 Establish Correctness

Prove that the strategy produces an optimal solution.

Do not rely exclusively on example inputs or empirical testing.

# 🗁 Greedy Algorithm Implementation

Consider a simple problem: selecting the maximum number of non-overlapping activities.

Each activity has a start and finish time.

### 🖆 Activity Data Structure

```typescript
type Activity = {
  id: string;
  start: number;
  finish: number;
};
```

### 🖆 Greedy Implementation

```typescript
function selectActivities(
  activities: Activity[]
): Activity[] {
  const sorted = [...activities].sort(
    (a, b) =>
      a.finish - b.finish ||
      a.start - b.start ||
      a.id.localeCompare(b.id)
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

const activities: Activity[] = [
  { id: "A", start: 1, finish: 4 },
  { id: "B", start: 3, finish: 5 },
  { id: "C", start: 0, finish: 6 },
  { id: "D", start: 5, finish: 7 },
  { id: "E", start: 8, finish: 9 }
];

console.log(selectActivities(activities));
```

The algorithm:

1. Sorts activities by finishing time.
2. Selects the first activity.
3. Selects each subsequent activity that starts after or exactly when the last selected activity finishes.
4. Returns the selected schedule.

Complexity:

* Sorting: O(n log n).
* Selection scan: O(n).
* Total time: O(n log n).
* Auxiliary space: O(n) for the copied and sorted array, excluding the returned selection.

The implementation assumes valid finite start and finish times with `start <= finish`. It treats an activity ending at time `t` as compatible with another beginning at time `t`.

# 🗁 Correctness of Greedy Algorithms

Correctness is the most important part of greedy algorithm design.

A greedy algorithm must establish two things:

* Every committed choice preserves feasibility.
* The final solution is globally optimal.

Several proof techniques are commonly used.

### 🖆 Exchange Argument

An exchange argument demonstrates that an optimal solution can be transformed into one containing the greedy choice without making the solution worse.

General approach:

1. Assume an optimal solution exists.
2. Identify the first decision in that solution.
3. Compare it with the greedy choice.
4. Replace the original decision with the greedy choice.
5. Prove that feasibility and objective value are preserved or improved.
6. Apply the same reasoning to the remaining subproblem.

This technique is commonly used for activity selection and scheduling problems.

### 🖆 Mathematical Induction

Induction proves correctness by showing that:

* The greedy algorithm produces an optimal solution for the smallest valid problem.
* If the algorithm is optimal for smaller instances, its decision and reduction produce an optimal solution for the current instance.

Induction is particularly useful when the greedy algorithm reduces the problem into a smaller instance of the same type.

### 🖆 Stays-Ahead Argument

A stays-ahead proof compares the greedy solution with any competing solution after each decision.

It demonstrates that the greedy solution is never worse according to a suitable progress measure.

For example, in activity selection, the greedy algorithm's selected activities can be shown to finish no later than the corresponding activities in any competing compatible schedule.

This leaves at least as much time for future selections.

### 🖆 Cut Property

The cut property is used in minimum spanning tree algorithms.

For a weighted, connected, undirected graph, consider a cut dividing its vertices into two non-empty sets.

A minimum-weight edge crossing that cut is safe to include in some minimum spanning tree.

This property supports the correctness of Kruskal's and Prim's algorithms.

# 🗁 Greedy vs Other Approaches

### 🖆 Greedy vs Brute Force

Brute force examines all possible candidates or combinations.

Greedy selects one candidate according to a rule and commits to it.

| Comparison | Greedy | Brute force |
|---|---|---|
| Search strategy | Local selection | Enumerates possibilities |
| Backtracking | Usually none | May explore alternatives |
| Runtime | Often efficient | Can be exponential |
| Optimality | Requires proof | Can guarantee optimality when exhaustive |
| Implementation | Often simpler | Depends on search space |

### 🖆 Greedy vs Backtracking

Backtracking explores possible decision paths and reverses choices when a path cannot produce a valid solution.

Greedy commits to a locally optimal choice and does not explore alternative paths.

| Comparison | Greedy | Backtracking |
|---|---|---|
| Decision | Locally optimal | Explores alternatives |
| Undo operations | No | Yes |
| Search space | Usually reduced | Potentially large |
| Optimality | Depends on greedy property | Depends on exhaustive search and pruning |

### 🖆 Greedy vs Dynamic Programming

Dynamic programming solves and stores subproblems, often evaluating multiple alternatives before selecting an optimal result.

Greedy makes a locally optimal decision and solves only the remaining problem.

| Comparison | Greedy | Dynamic Programming |
|---|---|---|
| Decision strategy | Local choice | Compare alternatives |
| Subproblem storage | Usually unnecessary | Commonly required |
| Overlapping subproblems | Not required | Often present |
| Optimality | Requires greedy-choice property | Requires a valid recurrence and optimal substructure |
| Typical memory | Low | Depends on state space |

For example, fractional Knapsack admits an optimal greedy solution, while 0/1 Knapsack generally requires dynamic programming for an exact polynomial-time solution when capacity is represented as a bounded integer.

# 🗁 When Greedy Algorithms Fail

A greedy algorithm can produce a valid but suboptimal solution.

### 🖆 Coin Change Counterexample

Consider coin denominations:

```typescript
const coins = [1, 3, 4];
const amount = 6;
```

A largest-first greedy strategy chooses:

```text
4 + 1 + 1 = 6
```

It uses three coins.

However, the optimal solution is:

```text
3 + 3 = 6
```

It uses two coins.

The greedy choice is locally attractive but does not preserve an optimal solution.

### 🖆 0/1 Knapsack Counterexample

Suppose a knapsack has capacity `50`.

| Item | Value | Weight | Value / Weight |
|---|---:|---:|---:|
| A | 60 | 10 | 6 |
| B | 100 | 20 | 5 |
| C | 120 | 30 | 4 |

A value-to-weight greedy strategy selects A and B:

* Total weight: 30.
* Total value: 160.
* Remaining capacity: 20.

Item C cannot fit.

The optimal 0/1 solution selects B and C:

* Total weight: 50.
* Total value: 220.

The ratio-based greedy strategy fails because items cannot be divided.

For fractional Knapsack, however, selecting by value-to-weight ratio is optimal because items can be taken partially.

# 🗁 Greedy Algorithm Complexity

Greedy algorithms have different complexity characteristics depending on how candidates are organized and selected.

### 🖆 Sorting-Based Algorithms

When candidates are sorted before selection:

\[
T(n)=O(n\log n)+O(n)
\]

Therefore:

\[
T(n)=O(n\log n)
\]

Example: Activity selection.

### 🖆 Priority-Queue-Based Algorithms

When a binary heap is used:

* Insert: O(log n).
* Extract minimum or maximum: O(log n).
* Peek: O(1).
* Building a heap from an array: O(n).

If all `n` candidates are extracted:

\[
T(n)=O(n\log n)
\]

Example: Huffman coding.

### 🖆 Graph-Based Algorithms

Some greedy graph algorithms use additional data structures.

Examples:

* Kruskal's algorithm: O(E log E), primarily due to edge sorting.
* Prim's algorithm with an adjacency list and binary heap: commonly O((V + E) log V).
* Dijkstra's algorithm with a binary heap and adjacency list: commonly O((V + E) log V), assuming non-negative edge weights.

The exact bound depends on graph representation and priority-queue implementation.

# 🗁 Practical Applications

Greedy strategies appear in several engineering and computing domains.

### 🖆 Scheduling Systems

* Selecting compatible meetings.
* Allocating limited time slots.
* Prioritizing jobs.
* Scheduling resources.

### 🖆 Network Design

* Constructing minimum spanning trees.
* Reducing network connection costs.
* Selecting low-cost communication links.

### 🖆 Data Compression

* Building Huffman trees.
* Assigning variable-length prefix codes.
* Reducing average encoded message length.

### 🖆 Pathfinding

* Dijkstra's shortest-path algorithm.
* A* search with an appropriate heuristic and priority ordering.

### 🖆 Resource Allocation

* Fractional Knapsack.
* Selecting resources according to value or cost.
* Some approximation strategies for large optimization problems.

# 🗁 Best Practices

* Define the optimization objective before designing the algorithm.
* Make the greedy criterion explicit.
* Separate candidate selection from feasibility validation.
* Prove that the greedy choice is safe.
* Consider counterexamples before assuming correctness.
* Use sorting when candidates can be ordered once.
* Use priority queues when the best candidate must be selected repeatedly.
* Use disjoint-set union when connectivity and cycle detection are required.
* Account for input constraints and numeric precision.
* Prefer dynamic programming or other exact techniques when greedy correctness cannot be established.

# 🗁 Practice Exercises

### 🖆 Beginner

* Explain the greedy-choice property.
* Explain optimal substructure.
* Implement activity selection.
* Compare earliest-start-time and earliest-finish-time selection.
* Construct a coin-change counterexample.

### 🖆 Intermediate

* Implement fractional Knapsack.
* Implement interval scheduling.
* Implement job sequencing with deadlines.
* Prove the earliest-finish-time activity-selection strategy.
* Analyze the complexity of sorting-based greedy algorithms.

### 🖆 Advanced

* Explain the cut property for minimum spanning trees.
* Compare Kruskal's and Prim's algorithms.
* Implement Huffman coding.
* Prove a greedy strategy using an exchange argument.
* Identify whether a given optimization problem is suitable for greedy or dynamic programming.

# 🗁 Key Takeaways

* Greedy algorithms build solutions through locally optimal decisions.
* Greedy-choice property establishes that a locally optimal choice can be part of a globally optimal solution.
* Optimal substructure allows the remaining problem to be solved optimally.
* Feasibility checks preserve problem constraints.
* Exchange arguments, induction, stays-ahead arguments, and cut properties are useful correctness proofs.
* Greedy algorithms can be efficient, but they do not guarantee optimality for arbitrary problems.
* Sorting, priority queues, and disjoint-set union are common implementation tools.
* Always establish correctness before choosing greedy over dynamic programming or exhaustive search.
