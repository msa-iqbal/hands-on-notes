# Dynamic Programming

Dynamic Programming (DP) is an algorithmic technique used to solve problems by breaking them into smaller overlapping subproblems and storing their results so they do not need to be calculated repeatedly.

It is especially useful for optimization, counting, and decision problems where a solution can be constructed from solutions to smaller instances of the same problem.

Dynamic programming combines two important properties:

* **Overlapping subproblems:** The same smaller problems appear multiple times during computation.
* **Optimal substructure:** An optimal solution can be constructed from optimal solutions to appropriate smaller subproblems.

There are two primary implementation approaches:

* **Memoization:** Top-down recursion with caching.
* **Tabulation:** Bottom-up computation using a table.

Dynamic programming is used in problems such as Fibonacci numbers, knapsack, longest common subsequence, shortest paths, and many scheduling and sequence problems.

# 🗁 Learning Objectives

By the end of this section, you should be able to:

* Understand dynamic programming and its purpose.
* Identify overlapping subproblems and optimal substructure.
* Design states and recurrence relations.
* Implement memoization and tabulation.
* Analyze time and space complexity.
* Optimize DP memory usage.
* Solve one-dimensional and two-dimensional DP problems.
* Recognize when dynamic programming is more appropriate than greedy algorithms or brute force.

# 🗁 Dynamic Programming Fundamentals

Dynamic programming avoids repeatedly solving the same subproblem.

Consider the Fibonacci sequence:

\[
F(n) = F(n-1) + F(n-2)
\]

With base cases:

\[
F(0) = 0
\]

\[
F(1) = 1
\]

A straightforward recursive implementation calculates the same Fibonacci values many times.

For example, calculating `F(5)` requires `F(3)` through multiple recursive paths.

Dynamic programming stores previously calculated results and reuses them.

# 🗁 Core Dynamic Programming Concepts

Dynamic programming problems commonly involve these concepts:

| Concept | Meaning |
|---|---|
| State | Represents a subproblem |
| Transition | Defines how one state depends on other states |
| Base case | Provides directly known answers |
| Recurrence relation | Mathematical expression describing transitions |
| Memoization | Stores results of recursive states |
| Tabulation | Computes states iteratively |
| State space | Collection of all possible states |
| State transition order | Determines the order in which states are evaluated |
| Reconstruction | Recovers an actual solution from computed states |

A well-designed state representation is often the most important part of solving a DP problem.

# 🗁 Dynamic Programming Workflow

A practical process for designing a dynamic programming solution is:

1. Define the problem precisely.
2. Identify the smaller subproblems.
3. Define the DP state.
4. Establish the recurrence relation.
5. Identify the base cases.
6. Determine a valid computation order.
7. Implement memoization or tabulation.
8. Analyze time and space complexity.
9. Optimize memory when possible.
10. Reconstruct the solution if the problem requires more than an optimal value.

# 🗁 Dynamic Programming Categories

Dynamic programming can be organized into several common patterns.

| Category | Description | Example |
|---|---|---|
| One-dimensional DP | State depends on a small number of previous states | Climbing stairs |
| Two-dimensional DP | State depends on two indices or dimensions | Longest common subsequence |
| Knapsack DP | Optimize value under resource constraints | 0/1 knapsack |
| Sequence DP | Optimize or analyze subsequences | Longest increasing subsequence |
| String DP | Solve problems involving string positions | Edit distance |
| Interval DP | Combine solutions over ranges | Matrix chain multiplication |
| Tree DP | Compute solutions over tree substructures | Tree independent set |
| Bitmask DP | Represent subsets using bit masks | Traveling salesperson |
| Digit DP | Count numbers satisfying digit constraints | Counting bounded integers |
| Graph DP | Compute values over graph states | DAG shortest paths |

# 🗁 Greedy Algorithms vs. Dynamic Programming

Greedy algorithms and dynamic programming both solve optimization problems, but they use different decision strategies.

A greedy algorithm makes a locally optimal choice and commits to it.

Dynamic programming evaluates multiple possible transitions and stores their results.

| Property | Greedy | Dynamic Programming |
|---|---|---|
| Decision strategy | Local optimum | Evaluate state transitions |
| Previous choices | Usually not reconsidered | Alternatives are compared through states |
| State storage | Often unnecessary | Usually required |
| Optimality condition | Greedy-choice property | Optimal substructure |
| Typical examples | Fractional knapsack, Huffman coding | 0/1 knapsack, edit distance |

Dynamic programming is often appropriate when a greedy choice cannot be proven optimal but the problem still has overlapping subproblems and optimal substructure.

# 🗁 Recursion and Dynamic Programming

Many dynamic programming solutions begin with a recursive definition.

Consider:

\[
F(n) = F(n-1) + F(n-2)
\]

A recursive implementation directly follows this recurrence.

However, without caching, the same subproblems are evaluated repeatedly.

Dynamic programming improves this approach by storing the result of each state.

The two main implementation methods are:

**Top-down approach**

* Start from the original problem.
* Recursively solve smaller problems.
* Store completed results.
* Return cached results when a state is requested again.

**Bottom-up approach**

* Start with the smallest known subproblems.
* Calculate larger states iteratively.
* Ensure dependencies are already computed.
* Return the final state.

# 🗁 TypeScript as the Implementation Language

The examples throughout this section use TypeScript.

Dynamic programming implementations will use:

* Arrays for one-dimensional states.
* Nested arrays for two-dimensional states.
* Maps when states are keyed by non-numeric values.
* Sets and bit masks for subset-based states.
* Recursive functions for memoization.
* Loops for tabulation.

TypeScript types help make state representations and function contracts explicit.

# 🗁 Complexity Analysis

Dynamic programming complexity is usually determined by two factors:

\[
Time =
NumberOfStates \times WorkPerState
\]

For example, if there are \(n\) states and each state requires constant work:

\[
O(n) \times O(1) = O(n)
\]

If a problem has \(n \times m\) states with constant work per state:

\[
O(nm)
\]

Space complexity commonly includes:

* The DP table or memoization cache.
* Recursive call-stack space, when applicable.
* Additional data structures.
* Output or reconstruction information.

It is important to distinguish total space from auxiliary space when discussing memory optimization.

# 🗁 Section Roadmap

This section covers dynamic programming in the following order:

| Order | Topic | File |
|---:|---|---|
| 1 | Dynamic Programming Fundamentals | `01-dp-fundamentals.md` |
| 2 | Overlapping Subproblems | `02-overlapping-subproblems.md` |
| 3 | Optimal Substructure | `03-optimal-substructure.md` |
| 4 | Memoization | `04-memoization.md` |
| 5 | Tabulation | `05-tabulation.md` |
| 6 | One-Dimensional DP | `06-one-dimensional-dp.md` |
| 7 | Two-Dimensional DP | `07-two-dimensional-dp.md` |
| 8 | Knapsack | `08-knapsack.md` |
| 9 | Longest Common Subsequence | `09-longest-common-subsequence.md` |
| 10 | Longest Increasing Subsequence | `10-longest-increasing-subsequence.md` |
| 11 | Coin Change | `11-coin-change.md` |
| 12 | Dynamic Programming Problems | `12-dynamic-programming-problems.md` |

# 🗁 Prerequisites

A good understanding of the following topics will make dynamic programming easier:

* Variables, arrays, loops, and functions.
* Recursion and the call stack.
* Basic mathematical reasoning.
* Time and space complexity.
* Big O notation.
* Greedy algorithms.
* Basic data structures.

The earlier complexity and recursion sections provide the foundation for analyzing dynamic programming solutions.

# 🗁 Practical Applications

Dynamic programming is used in many areas of software engineering and computer science.

**Text processing**

String similarity, edit distance, spell checking, and sequence alignment.

**Resource optimization**

Budget allocation, inventory planning, and knapsack-style optimization.

**Scheduling**

Selecting combinations of jobs or activities to maximize profit or minimize cost.

**Artificial intelligence**

Planning, optimization, and state-based decision problems.

**Bioinformatics**

DNA sequence alignment and comparison.

**Computer networks**

Shortest paths, routing, and optimization over structured states.

**Operations research**

Production planning, resource allocation, and decision optimization.

# 🗁 Key Takeaways

* Dynamic programming solves problems by reusing results of smaller subproblems.
* Overlapping subproblems prevent unnecessary repeated computation.
* Optimal substructure allows larger solutions to be built from smaller solutions.
* A DP state represents a specific subproblem.
* A recurrence relation defines how states depend on one another.
* Memoization uses top-down recursion and caching.
* Tabulation uses bottom-up iteration.
* DP complexity depends on the number of states and the work performed per state.
* State design is central to developing efficient dynamic programming solutions.

# 🗁 Recommended Learning Sequence

Follow the section in its original order.

Start by understanding the two defining properties of dynamic programming, then learn memoization and tabulation before moving into common one-dimensional, two-dimensional, and optimization problems.

For each problem, practice deriving the recurrence relation before writing TypeScript code. This develops the reasoning skills needed to solve unfamiliar DP problems independently.
