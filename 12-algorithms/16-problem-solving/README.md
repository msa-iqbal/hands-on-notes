# Problem Solving

Problem Solving is the process of analyzing a problem, designing an algorithm, implementing a solution, and verifying its correctness and efficiency.

In software engineering and competitive programming, strong problem-solving skills are essential for translating requirements into reliable algorithms.

Understanding data structures and algorithms is only part of the process. The ability to recognize patterns, establish constraints, select appropriate techniques, and reason about edge cases is equally important.

This section focuses on practical algorithmic problem-solving techniques and strategies.

# 🗁 What Is Algorithmic Problem Solving?

Algorithmic problem solving involves transforming a problem statement into a sequence of precise computational steps.

A typical process includes:

1. Understand the problem.
2. Identify inputs and expected outputs.
3. Determine constraints and assumptions.
4. Analyze possible approaches.
5. Select suitable data structures and algorithms.
6. Establish correctness.
7. Implement the solution.
8. Test normal and edge cases.
9. Analyze time and space complexity.
10. Optimize when necessary.

```mermaid
flowchart TD
    A["Problem Statement"] --> B["Understand Requirements"]
    B --> C["Identify Inputs and Outputs"]
    C --> D["Analyze Constraints"]
    D --> E["Explore Possible Approaches"]
    E --> F["Select Algorithm and Data Structures"]
    F --> G["Design Algorithm"]
    G --> H["Implement Solution"]
    H --> I["Test and Verify"]
    I --> J{"Correct and Efficient?"}
    J -->|No| K["Debug or Optimize"]
    K --> G
    J -->|Yes| L["Final Solution"]
```

# 🗁 Why Problem-Solving Skills Matter

Problem-solving skills help developers:

* Convert complex requirements into manageable tasks.
* Select appropriate data structures.
* Design efficient algorithms.
* Reduce unnecessary computation.
* Identify logical errors.
* Handle unusual inputs and boundary conditions.
* Evaluate performance under realistic constraints.
* Build maintainable and scalable software.

A developer who understands algorithmic problem solving can make better technical decisions beyond programming challenges.

# 🗁 Core Problem-Solving Techniques

This section covers several important techniques.

| Technique | Primary Purpose |
|---|---|
| Problem Analysis | Understand requirements and constraints |
| Brute Force | Establish a straightforward correct solution |
| Two Pointers | Process sequences using coordinated indices |
| Sliding Window | Efficiently process contiguous ranges |
| Prefix Sum | Answer range-sum queries efficiently |
| Binary Search | Search ordered spaces or monotonic conditions |
| Backtracking | Explore choices and undo decisions |
| Divide and Conquer | Break problems into independent subproblems |
| Bit Manipulation | Solve problems using binary representations |
| Invariants | Establish properties that remain true |
| Edge Case Analysis | Verify behavior at boundaries |
| Optimization | Improve time and space efficiency |

# 🗁 Brute Force and Optimization

Brute force is often a useful starting point because it provides a direct way to understand the problem.

For example, finding whether an array contains a duplicate can be solved by comparing every pair of elements.

```typescript
function containsDuplicateBruteForce(
  numbers: number[]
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

This approach takes:

\[
O(n^2)
\]

A hash set improves the expected time complexity:

```typescript
function containsDuplicate(
  numbers: number[]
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

Expected complexity:

* Time: \(O(n)\).
* Auxiliary space: \(O(n)\).

The important lesson is that optimization should preserve correctness while reducing computational cost.

# 🗁 Choosing the Right Algorithm

Algorithm selection depends on:

* Input size.
* Input characteristics.
* Required output.
* Time constraints.
* Memory constraints.
* Whether the data is sorted.
* Whether repeated queries are involved.
* Whether an exact or approximate answer is required.

For example:

| Problem Characteristic | Potential Technique |
|---|---|
| Small input with complex conditions | Brute force |
| Sorted array | Binary search or two pointers |
| Contiguous subarray | Sliding window or prefix sum |
| Repeated range queries | Prefix sum or advanced range structures |
| All possible arrangements | Backtracking |
| Independent subproblems | Divide and conquer |
| Optimal decisions with overlapping subproblems | Dynamic Programming |
| Locally optimal choices with a valid proof | Greedy |
| Fast membership checks | Hash set |
| Minimum number of unweighted graph edges | Breadth-First Search |

No single technique solves every problem. Understanding the problem structure is more important than memorizing algorithm names.

# 🗁 Correctness and Complexity

A good solution must satisfy two requirements.

**Correctness**

The algorithm must produce the expected result for every valid input.

**Efficiency**

The algorithm should use acceptable computational resources under the given constraints.

Correctness can be reasoned about using:

* Preconditions and postconditions.
* Loop invariants.
* Inductive proofs.
* Mathematical reasoning.
* Test cases.

Efficiency is evaluated using:

* Time complexity.
* Auxiliary space complexity.
* Input constraints.
* Worst-case behavior.
* Practical implementation costs.

# 🗁 Practical Problem-Solving Workflow

```mermaid
flowchart TD
    A["Read Carefully"] --> B["Restate the Problem"]
    B --> C["Identify Constraints"]
    C --> D["Work Through Examples"]
    D --> E["Design a Brute-Force Approach"]
    E --> F["Analyze Complexity"]
    F --> G["Identify Bottlenecks"]
    G --> H["Choose an Optimization"]
    H --> I["Prove Correctness"]
    I --> J["Implement"]
    J --> K["Test Edge Cases"]
    K --> L["Review Complexity"]
    L --> M["Document the Solution"]
```

# 🗁 How to Practice Problem Solving

A structured practice routine is more effective than randomly attempting difficult problems.

Recommended progression:

**Beginner**

* Array traversal.
* String manipulation.
* Basic searching.
* Basic sorting.
* Hash maps and sets.
* Simple recursion.

**Intermediate**

* Two pointers.
* Sliding window.
* Prefix sums.
* Binary search.
* Linked lists.
* Stack and queue patterns.
* Tree and graph traversal.

**Advanced**

* Backtracking.
* Greedy algorithms.
* Dynamic Programming.
* Graph optimization.
* Bit manipulation.
* Advanced data structures.
* Complex problem decomposition.

For each problem, write down the brute-force approach before attempting optimization. This makes the improvement measurable and helps identify the underlying algorithmic pattern.

# 🗁 Section Structure

This section follows the problem-solving techniques in the following order:

```text
16-problem-solving/
├── README.md
├── 01-problem-solving-fundamentals.md
├── 02-problem-analysis.md
├── 03-brute-force.md
├── 04-two-pointers.md
├── 05-sliding-window.md
├── 06-prefix-sum.md
├── 07-binary-search.md
├── 08-backtracking.md
├── 09-divide-and-conquer.md
├── 10-bit-manipulation.md
├── 11-invariants.md
├── 12-edge-cases.md
├── 13-optimization.md
└── 14-problem-solving-strategies.md
```

# 🗁 Key Takeaways

* Problem solving begins with understanding the requirements.
* Constraints strongly influence algorithm selection.
* Brute force provides a useful correctness baseline.
* Data structures and algorithmic patterns help reduce complexity.
* Correctness must be established before optimization.
* Edge cases are part of the problem, not optional extras.
* Time and space complexity help evaluate solutions.
* Consistent practice develops pattern recognition and algorithmic reasoning.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Analyze unfamiliar algorithmic problems.
* Translate problem statements into precise requirements.
* Identify relevant data structures and algorithmic patterns.
* Develop brute-force and optimized solutions.
* Apply common problem-solving techniques.
* Prove algorithm correctness using invariants and logical reasoning.
* Recognize edge cases and boundary conditions.
* Evaluate and improve algorithmic performance.
