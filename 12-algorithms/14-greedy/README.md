# Greedy Algorithms

Greedy algorithms are algorithmic techniques that construct solutions by making a locally optimal choice at each step.

Instead of exploring every possible solution, a greedy algorithm selects the best available option according to a defined criterion and continues until it reaches a complete solution.

Greedy algorithms are often efficient and relatively simple to implement. However, a locally optimal decision does not always produce a globally optimal solution. Their correctness depends on specific mathematical properties of the problem.

# 🗁 What Is a Greedy Algorithm?

A greedy algorithm repeatedly makes a choice that appears best at the current stage without reconsidering previous decisions.

The general process is:

1. Identify the available choices.
2. Evaluate each choice using a greedy criterion.
3. Select the locally optimal choice.
4. Update the problem state.
5. Repeat until the solution is complete.

### 🖆 General Greedy Workflow

```mermaid
flowchart TD
    A["Start"] --> B["Initialize problem state"]
    B --> C["Identify available choices"]
    C --> D["Evaluate choices"]
    D --> E["Select locally optimal choice"]
    E --> F["Update problem state"]
    F --> G{"Solution complete?"}
    G -->|No| C
    G -->|Yes| H["Return solution"]
```

### 🖆 Example: Selecting the Earliest-Finishing Activity

Suppose several activities have start and finish times. You want to select the maximum number of mutually compatible activities.

A greedy strategy is to select the activity that finishes earliest among the remaining compatible activities.

Example:

| Activity | Start | Finish |
|---|---:|---:|
| A | 1 | 4 |
| B | 3 | 5 |
| C | 0 | 6 |
| D | 5 | 7 |
| E | 8 | 9 |

Selecting A first leaves room for D and E.

The selected activities are:

* A: 1–4
* D: 5–7
* E: 8–9

The greedy choice makes room for as many future activities as possible.

# 🗁 Core Properties of Greedy Algorithms

Not every optimization problem can be solved correctly with a greedy strategy. Two important properties help establish when greedy algorithms are applicable.

### 🖆 Greedy-Choice Property

A problem has the greedy-choice property when a globally optimal solution can be constructed by making a locally optimal choice first.

This means there is an optimal solution that includes the greedy choice.

For example, in activity selection, there exists an optimal schedule that includes the activity with the earliest finishing time.

### 🖆 Optimal Substructure

A problem has optimal substructure when an optimal solution contains optimal solutions to its remaining subproblems.

After making a valid greedy choice, the remaining problem must retain the structure needed to construct an optimal solution.

### 🖆 Feasibility

Every selected choice must preserve the problem's constraints.

For example:

* A selected activity must not overlap previously selected activities.
* A selected edge in a minimum spanning tree must not create a cycle.
* A selected item must respect the capacity constraints of the optimization problem.

### 🖆 Greedy Strategy and Proof

A greedy strategy should not be considered correct merely because it works for a few examples.

Its correctness needs a proof, commonly using:

* Exchange arguments.
* Mathematical induction.
* Cut properties.
* Stays-ahead arguments.
* Structural properties of the problem.

# 🗁 Greedy Algorithm Categories

### 🖆 Selection-Based Greedy

Select the next candidate according to an ordering criterion.

Examples:

* Activity selection.
* Interval scheduling.
* Job sequencing.

### 🖆 Optimization-Based Greedy

Choose a locally optimal option to minimize or maximize an objective.

Examples:

* Fractional Knapsack.
* Huffman coding.
* Some scheduling problems.

### 🖆 Graph-Based Greedy

Build or optimize graph structures by selecting edges or vertices according to a defined priority.

Examples:

* Kruskal's algorithm.
* Prim's algorithm.
* Dijkstra's algorithm for non-negative edge weights.

### 🖆 Priority-Based Greedy

Use a priority queue to repeatedly select the candidate with the highest or lowest priority.

Examples:

* Huffman coding.
* Prim's algorithm.
* Dijkstra's algorithm.

# 🗁 Greedy vs Other Algorithmic Techniques

| Technique | Main approach | Typical use |
|---|---|---|
| Greedy | Make the best local choice | Activity selection |
| Brute force | Enumerate possible solutions | Small search spaces |
| Backtracking | Explore choices and undo decisions | N-Queens |
| Dynamic programming | Reuse solutions to overlapping subproblems | 0/1 Knapsack |
| Divide and conquer | Split and combine subproblems | Merge Sort |

### 🖆 Greedy vs Dynamic Programming

Greedy algorithms commit to a locally optimal choice without exploring all alternatives.

Dynamic programming evaluates multiple subproblem possibilities and stores their results to avoid repeated computation.

For example:

* Fractional Knapsack can be solved optimally using a greedy strategy based on value per unit weight.
* 0/1 Knapsack generally requires dynamic programming or another exact optimization technique because an item cannot be partially selected.

# 🗁 Greedy Algorithm Template

A general greedy implementation can follow this structure:

```typescript
type Candidate = {
  id: string;
  cost: number;
};

function greedySelection(
  candidates: Candidate[]
): Candidate[] {
  const sorted = [...candidates].sort(
    (a, b) => a.cost - b.cost
  );

  const selected: Candidate[] = [];

  for (const candidate of sorted) {
    if (isFeasible(candidate, selected)) {
      selected.push(candidate);
    }
  }

  return selected;
}

function isFeasible(
  candidate: Candidate,
  selected: Candidate[]
): boolean {
  // Replace with problem-specific constraints.
  return !selected.some(item => item.id === candidate.id);
}
```

This is a structural template rather than a universally correct optimization algorithm. The sorting criterion and feasibility function must be derived from the problem's requirements and correctness proof.

# 🗁 Greedy Algorithm Complexity

Greedy algorithms commonly involve:

* Sorting candidates.
* Repeatedly selecting the best candidate.
* Checking whether a candidate is feasible.
* Updating the current solution.

Typical complexity patterns include:

| Operation | Complexity |
|---|---:|
| Sorting candidates | O(n log n) |
| Scanning candidates | O(n) |
| Selecting from a binary heap | O(log n) per extraction |
| Extracting all elements from a heap | O(n log n) |
| Simple feasibility check | Depends on the problem |

A greedy algorithm's total complexity depends on its data structures and feasibility checks, not simply on the fact that it is greedy.

# 🗁 Applications of Greedy Algorithms

Greedy techniques are useful in many areas of computer science.

### 🖆 Scheduling

* Activity selection.
* Interval scheduling.
* Job sequencing.
* CPU scheduling strategies.

### 🖆 Graph Algorithms

* Minimum spanning trees.
* Shortest paths with non-negative edge weights.
* Network construction.

### 🖆 Data Compression

* Huffman coding.
* Prefix-code construction.

### 🖆 Resource Allocation

* Fractional Knapsack.
* Some bandwidth allocation problems.
* Some load distribution strategies.

### 🖆 Optimization

* Coin change for suitable denomination systems.
* Interval covering.
* Certain approximation algorithms.

# 🗁 Limitations of Greedy Algorithms

Greedy algorithms are not universally optimal.

Important limitations include:

* A locally optimal choice may prevent a globally optimal solution.
* A greedy strategy may depend on specific input properties.
* Some problems require dynamic programming or exhaustive search.
* Correctness proofs can be more difficult than implementation.
* Sorting and repeated feasibility checks may dominate runtime.
* A greedy algorithm that works for one input distribution may fail on another.

For example, a greedy coin-change strategy that always selects the largest available denomination is not optimal for every coin system.

With denominations `[1, 3, 4]` and a target of `6`:

* Greedy selects `4 + 1 + 1`, using three coins.
* An optimal solution selects `3 + 3`, using two coins.

# 🗁 Learning Path

The greedy algorithms section builds knowledge progressively:

```mermaid
flowchart TD
    A["Greedy Fundamentals"] --> B["Greedy Choice"]
    B --> C["Activity Selection"]
    C --> D["Interval Scheduling"]
    D --> E["Fractional Knapsack"]
    E --> F["Huffman Coding"]
    F --> G["Greedy Problems"]
```

| File | Topic |
|---|---|
| `01-greedy-fundamentals.md` | Greedy concepts and properties |
| `02-greedy-choice.md` | Choosing and proving greedy decisions |
| `03-activity-selection.md` | Maximum compatible activities |
| `04-interval-scheduling.md` | Scheduling and interval optimization |
| `05-fractional-knapsack.md` | Value-to-weight greedy optimization |
| `06-huffman-coding.md` | Greedy construction of prefix codes |
| `07-greedy-problems.md` | Common problem patterns and practice |

# 🗁 Key Takeaways

* Greedy algorithms make locally optimal decisions.
* A locally optimal choice is not automatically globally optimal.
* Greedy-choice property and optimal substructure are important for correctness.
* Feasibility checks preserve problem constraints.
* Exchange arguments and stays-ahead proofs are common correctness techniques.
* Greedy algorithms are often efficient, but their applicability must be established mathematically.
* Sorting and priority queues are common tools for implementing greedy strategies.
