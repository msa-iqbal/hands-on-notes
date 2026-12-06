# Greedy Choice

The greedy-choice property is one of the central concepts behind greedy algorithms. It describes when an algorithm can make a locally optimal decision and still obtain a globally optimal solution.

A greedy algorithm does not explore every possible sequence of decisions. Instead, it selects a candidate according to a defined criterion, commits to that choice, and solves the remaining problem.

The key challenge is proving that the first greedy decision is safe: making it must not eliminate all optimal solutions.

# 🗁 Understanding the Greedy Choice

A greedy choice is a locally optimal decision made at the current stage of an optimization problem.

For example, consider a collection of activities with start and finish times. The objective is to select the maximum number of mutually compatible activities.

A natural greedy strategy is:

* Sort activities by finishing time.
* Select the activity that finishes earliest.
* Remove activities that overlap with the selected activity.
* Repeat with the remaining compatible activities.

The earliest-finishing activity is a safe choice because it leaves as much time as possible for subsequent activities.

### 🖆 Local vs Global Optimality

Local optimality describes the quality of an individual decision.

Global optimality describes the quality of the complete solution.

A locally optimal decision does not automatically guarantee a globally optimal result.

For example, choosing the largest available coin at every step may fail to produce the minimum number of coins for some denomination systems.

Therefore, a greedy strategy needs a mathematical justification rather than intuition alone.

# 🗁 Greedy-Choice Property

A problem satisfies the greedy-choice property if there exists an optimal solution that begins with the greedy choice.

After making that choice, the remaining problem must be solvable optimally to produce a globally optimal solution.

Formally, suppose:

* \(P\) is the original optimization problem.
* \(g\) is the greedy choice.
* \(P_g\) is the remaining problem after selecting \(g\).
* \(OPT(P)\) is an optimal solution value for problem \(P\).

For a maximization problem, the greedy-choice property establishes that:

\[
OPT(P)=w(g)+OPT(P_g)
\]

where \(w(g)\) represents the contribution of the greedy choice.

For a minimization problem, the same structural idea applies, with the objective and feasibility conditions defined appropriately.

The exact recurrence depends on the problem. The important point is that an optimal solution can include the greedy choice.

# 🗁 How to Identify a Greedy Choice

A systematic process helps identify a suitable greedy criterion.

### 🖆 Define the Optimization Objective

Determine what must be maximized or minimized.

Examples:

* Maximize the number of compatible activities.
* Minimize total network connection cost.
* Maximize total value within a capacity.
* Minimize the weighted length of encoded symbols.

### 🖆 Identify Available Candidates

Determine which decisions are currently possible.

For activity selection, candidates are activities that do not overlap the previously selected activities.

For a minimum spanning tree, candidates are edges that connect different components.

### 🖆 Find a Ranking Criterion

Choose a property that can rank candidates.

Examples:

| Problem | Greedy criterion |
|---|---|
| Activity selection | Earliest finishing time |
| Fractional Knapsack | Highest value-to-weight ratio |
| Kruskal's algorithm | Lowest edge weight |
| Prim's algorithm | Lowest connecting edge weight |
| Huffman coding | Lowest frequency |

### 🖆 Test Whether the Choice Is Safe

Ask:

* Can an optimal solution contain this choice?
* Does selecting it preserve feasibility?
* Can the remaining problem still be solved optimally?
* Can an optimal solution be transformed to include this choice without becoming worse?

### 🖆 Prove the Choice

Use an appropriate correctness argument, such as an exchange argument, induction, or a stays-ahead proof.

# 🗁 Exchange Argument

An exchange argument is a common technique for proving that a greedy choice is safe.

The central idea is to take an arbitrary optimal solution and modify it so that it includes the greedy choice without reducing its quality.

### 🖆 General Exchange Argument

Suppose the greedy algorithm selects candidate `g`, while an optimal solution initially selects candidate `x`.

A proof follows these steps:

1. Start with an optimal solution.
2. Identify the decision that differs from the greedy choice.
3. Replace that decision with `g`.
4. Show that the replacement preserves feasibility.
5. Show that the objective value does not become worse.
6. Conclude that an optimal solution containing `g` exists.

This proves that selecting `g` is safe.

### 🖆 Activity Selection Example

Suppose activities are sorted by finishing time.

| Activity | Start | Finish |
|---|---:|---:|
| A | 1 | 3 |
| B | 2 | 5 |
| C | 3 | 4 |
| D | 4 | 7 |
| E | 6 | 8 |

The greedy choice is activity A because it finishes earliest.

Consider an arbitrary optimal schedule whose first activity is B.

We can replace B with A:

* A finishes at time 3.
* B finishes at time 5.
* A finishes no later than B.
* Every activity compatible with B after it remains compatible with A.

The replacement does not reduce the number of activities that can be selected.

Therefore, there is an optimal schedule containing A.

The same reasoning can be applied repeatedly to the remaining compatible activities.

### 🖆 Activity Selection Implementation

```typescript
type Activity = {
  id: string;
  start: number;
  finish: number;
};

function selectActivities(
  activities: Activity[]
): Activity[] {
  const sorted = [...activities].sort(
    (a, b) =>
      a.finish - b.finish ||
      a.start - b.start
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
  { id: "A", start: 1, finish: 3 },
  { id: "B", start: 2, finish: 5 },
  { id: "C", start: 3, finish: 4 },
  { id: "D", start: 4, finish: 7 },
  { id: "E", start: 6, finish: 8 }
];

console.log(selectActivities(activities));
```

The implementation sorts the activities and selects each one whose start time is not earlier than the finish time of the last selected activity.

Complexity:

* Time: O(n log n).
* Auxiliary space: O(n) for the copied sorted array, excluding the returned result.

# 🗁 Stays-Ahead Argument

A stays-ahead argument proves that the greedy solution is at least as good as any competing solution after each corresponding decision.

Instead of replacing individual choices, this method compares the progress made by two solutions.

### 🖆 Activity Selection Example

Let:

* \(G_i\) be the finishing time of the `i`th activity selected by the greedy algorithm.
* \(O_i\) be the finishing time of the `i`th activity in an arbitrary optimal schedule.

The greedy algorithm selects activities in earliest-finishing order.

We can establish:

\[
G_i \leq O_i
\]

for every corresponding selected activity.

This means the greedy algorithm finishes its `i`th activity no later than the competing schedule.

As a result, the greedy schedule leaves at least as much time for subsequent activities.

Therefore, the greedy algorithm cannot select fewer activities than an optimal schedule.

Since an optimal schedule already represents the maximum possible number of activities, the greedy algorithm is optimal.

# 🗁 Mathematical Induction

Mathematical induction can establish greedy correctness when the problem reduces to a smaller instance of the same problem.

### 🖆 Inductive Proof Structure

**Base case**

Show that the greedy algorithm produces an optimal solution for the smallest valid input.

**Inductive hypothesis**

Assume that the greedy algorithm produces an optimal solution for all smaller instances of the relevant problem.

**Inductive step**

Show that the current greedy choice is safe and transforms the original problem into a smaller instance.

By the inductive hypothesis, solving the remaining instance optimally produces an optimal solution for the original problem.

### 🖆 Example: Activity Selection

After selecting the earliest-finishing activity:

* All overlapping activities are excluded.
* The remaining compatible activities start at or after the selected activity's finish time.
* The remaining activities form a smaller activity-selection problem.

The greedy-choice proof establishes that an optimal solution can include the earliest-finishing activity.

The inductive hypothesis establishes that the greedy algorithm optimally solves the remaining instance.

Together, these arguments prove the algorithm's correctness.

# 🗁 Cut Property and Greedy Choices

The cut property is an important greedy principle used in minimum spanning tree algorithms.

Consider a connected, weighted, undirected graph.

A cut divides the graph's vertices into two non-empty sets.

An edge crosses the cut if its endpoints belong to different sets.

A minimum-weight edge crossing a cut is safe: it belongs to some minimum spanning tree.

### 🖆 Visual Example

```mermaid
flowchart LR
    subgraph A["Set A"]
        P["P"]
        Q["Q"]
    end

    subgraph B["Set B"]
        R["R"]
        S["S"]
    end

    P ---|"2"| R
    Q ---|"5"| R
    P ---|"7"| S
    Q ---|"4"| S
```

The edge with weight `2` is the minimum-weight edge crossing this cut.

Selecting it is a safe greedy choice for constructing a minimum spanning tree.

### 🖆 Applications

The cut property supports:

* Kruskal's algorithm.
* Prim's algorithm.

Kruskal's algorithm repeatedly selects the lowest-weight edge that connects different components.

Prim's algorithm repeatedly selects the lowest-weight edge connecting the growing tree to a vertex outside it.

# 🗁 Greedy Choice in Common Algorithms

Different greedy algorithms use different criteria and correctness arguments.

| Algorithm | Greedy choice | Main correctness idea |
|---|---|---|
| Activity Selection | Earliest finishing activity | Exchange argument |
| Fractional Knapsack | Highest value-to-weight ratio | Exchange argument |
| Kruskal's Algorithm | Lowest safe edge | Cut property |
| Prim's Algorithm | Lowest edge crossing the current cut | Cut property |
| Huffman Coding | Two lowest-frequency nodes | Exchange argument and structural induction |
| Dijkstra's Algorithm | Unsettled vertex with smallest tentative distance | Shortest-path invariant |

Dijkstra's greedy choice requires all edge weights to be non-negative. Negative edges invalidate its correctness guarantee.

# 🗁 When a Greedy Choice Is Incorrect

A candidate may appear locally optimal but still lead to a suboptimal solution.

### 🖆 Coin Change Counterexample

Consider:

```typescript
const denominations = [1, 3, 4];
const amount = 6;
```

A greedy strategy that always selects the largest available denomination produces:

```text
4 + 1 + 1 = 6
```

The result uses three coins.

The optimal solution is:

```text
3 + 3 = 6
```

It uses only two coins.

The largest-denomination choice is not safe for this denomination system.

### 🖆 0/1 Knapsack Counterexample

Consider a capacity of `50`.

| Item | Value | Weight | Ratio |
|---|---:|---:|---:|
| A | 60 | 10 | 6 |
| B | 100 | 20 | 5 |
| C | 120 | 30 | 4 |

A ratio-based greedy strategy selects A and B:

\[
60+100=160
\]

However, selecting B and C produces:

\[
100+120=220
\]

The greedy choice is not safe because the problem requires selecting whole items.

In fractional Knapsack, the same ratio-based choice is optimal because partial items can be selected.

# 🗁 Greedy Choice vs Optimal Substructure

These properties are related but not interchangeable.

| Property | Meaning |
|---|---|
| Greedy-choice property | An optimal solution exists that includes the locally optimal choice |
| Optimal substructure | An optimal solution can be constructed from optimal solutions to subproblems |

A problem can have optimal substructure without having the greedy-choice property.

For example, 0/1 Knapsack has optimal substructure, but a simple highest-value or highest-ratio greedy rule does not always produce an optimal solution.

Dynamic programming can solve such problems by evaluating alternative choices across subproblems.

# 🗁 Practical Verification Checklist

Before implementing a greedy algorithm, verify the following:

* [ ] The optimization objective is clearly defined.
* [ ] The available candidates are identified.
* [ ] The greedy criterion is precise.
* [ ] Every selected choice preserves feasibility.
* [ ] An optimal solution can contain the greedy choice.
* [ ] The remaining problem retains optimal substructure.
* [ ] A correctness argument supports the strategy.
* [ ] Counterexamples have been considered.
* [ ] The implementation handles boundary cases.
* [ ] Time and space complexity are established.

# 🗁 Practice Exercises

### 🖆 Beginner

* Explain the greedy-choice property in your own words.
* Distinguish local optimality from global optimality.
* Explain why earliest-finishing-time selection works for activity selection.
* Identify the greedy choice in Fractional Knapsack.
* Give an example where a locally optimal choice fails.

### 🖆 Intermediate

* Prove activity selection using an exchange argument.
* Prove activity selection using a stays-ahead argument.
* Explain the cut property for minimum spanning trees.
* Compare the greedy choices in Kruskal's and Prim's algorithms.
* Explain why ratio-based greedy selection fails for 0/1 Knapsack.

### 🖆 Advanced

* Construct an exchange argument for Fractional Knapsack.
* Prove Huffman coding's greedy choice.
* Explain Dijkstra's shortest-path invariant.
* Identify whether a given optimization problem has the greedy-choice property.
* Design a counterexample to disprove an incorrect greedy strategy.

# 🗁 Key Takeaways

* The greedy-choice property establishes that a locally optimal decision can be part of a globally optimal solution.
* Greedy algorithms commit to decisions instead of exploring every alternative.
* Exchange arguments transform an optimal solution to include the greedy choice.
* Stays-ahead arguments compare the progress of greedy and competing solutions.
* Mathematical induction proves correctness through smaller instances.
* The cut property justifies safe edge selection in minimum spanning tree algorithms.
* Optimal substructure alone does not guarantee that a greedy strategy works.
* A greedy strategy must be proven correct for the specific problem before it is used.
