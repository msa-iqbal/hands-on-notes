# Problem-Solving Fundamentals

Problem-solving is the systematic process of understanding a problem, designing a solution, implementing it, and verifying that the solution produces the expected results.

In programming, problem-solving requires more than writing code. It involves logical reasoning, mathematical thinking, algorithm design, data structure selection, complexity analysis, and testing.

A good programmer does not simply translate requirements into code. They identify the underlying problem, evaluate possible approaches, and select a solution that satisfies correctness and performance requirements.

Problem-solving fundamentals help developers:

* Understand unfamiliar programming problems.
* Break complex problems into smaller tasks.
* Identify useful patterns and relationships.
* Choose appropriate algorithms and data structures.
* Design efficient solutions.
* Analyze time and space complexity.
* Handle edge cases and constraints.
* Write maintainable and testable implementations.

# 🗁 What Is Problem-Solving?

### 🖆 Definition

Problem-solving is the process of finding a valid and effective solution to a specific problem.

A programming problem generally provides:

* Input: Information supplied to the program.
* Output: The expected result.
* Constraints: Conditions that restrict valid inputs or solutions.
* Requirements: Rules the solution must satisfy.

The goal is to develop an algorithm that transforms valid input into the required output.

### 🖆 Problem-Solving Example

Consider the following problem:

Given an array of integers, calculate the sum of all elements.

Input:

```typescript
[10, 20, 30, 40]
```

Expected output:

```typescript
100
```

A straightforward solution is:

```typescript
function sumArray(numbers: number[]): number {
  let sum = 0;

  for (const number of numbers) {
    sum += number;
  }

  return sum;
}

console.log(sumArray([10, 20, 30, 40]));
// 100
```

The algorithm:

1. Initializes a variable to store the sum.
2. Traverses every array element.
3. Adds each element to the running total.
4. Returns the final sum.

Complexity:

* Time: O(n), where `n` is the array length.
* Auxiliary space: O(1).

This simple example demonstrates how a problem can be translated into a sequence of precise operations.

# 🗁 The Problem-Solving Process

### 🖆 Understand the Problem

Read the requirements carefully and determine exactly what needs to be solved.

Identify:

* What information is provided?
* What result is required?
* What conditions must be satisfied?
* What input values are allowed?
* Are there special cases?
* Does the problem require one answer or multiple answers?

Never assume that a problem is identical to another problem just because their descriptions look similar.

### 🖆 Analyze the Requirements

Determine the input structure, output format, constraints, and expected behavior.

For example:

```text
Input:
An array of integers.

Output:
The largest integer in the array.

Constraints:
The array contains at least one element.
```

These requirements establish the problem's contract.

### 🖆 Design an Algorithm

An algorithm is a finite sequence of well-defined steps that solves a problem.

For finding the maximum array element:

1. Assume the first element is the maximum.
2. Examine every remaining element.
3. Replace the maximum whenever a larger value is found.
4. Return the maximum.

```typescript
function findMaximum(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array must not be empty");
  }

  let maximum = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > maximum) {
      maximum = numbers[i];
    }
  }

  return maximum;
}
```

### 🖆 Analyze Complexity

Before implementing a solution, estimate how much time and additional memory it requires.

Two important measures are:

* Time complexity: How the number of operations grows with input size.
* Space complexity: How memory usage grows with input size.

For the maximum-element algorithm:

* Time complexity: O(n).
* Auxiliary space complexity: O(1).

Complexity analysis helps determine whether an algorithm is suitable for the expected input size.

### 🖆 Implement the Solution

Translate the algorithm into a programming language.

A good implementation should be:

* Correct.
* Readable.
* Consistent.
* Efficient enough for the constraints.
* Easy to test.
* Easy to maintain.

### 🖆 Test and Verify

Test the implementation using normal inputs, boundary conditions, and unusual cases.

For example:

```typescript
import assert from "node:assert/strict";

assert.equal(findMaximum([4, 9, 2, 12, 6]), 12);
assert.equal(findMaximum([-5, -2, -10]), -2);
assert.equal(findMaximum([7]), 7);
```

Testing verifies that the implementation follows the intended behavior.

### 🖆 Complete Workflow

```mermaid
flowchart TD
    A["Receive problem"] --> B["Understand requirements"]
    B --> C["Analyze input and output"]
    C --> D["Identify constraints"]
    D --> E["Design algorithm"]
    E --> F["Analyze complexity"]
    F --> G["Implement solution"]
    G --> H["Test solution"]
    H --> I{"Correct and efficient?"}
    I -->|No| J["Review and improve"]
    J --> E
    I -->|Yes| K["Finalize solution"]
```

# 🗁 Characteristics of a Good Algorithm

### 🖆 Correctness

An algorithm must produce the expected result for every valid input.

Correctness is the most important property. A fast algorithm that returns incorrect results is not a valid solution.

### 🖆 Finiteness

An algorithm must terminate after a finite number of steps.

An infinite loop or recursion without a reachable base case can violate this requirement.

### 🖆 Definiteness

Every operation must be clearly and unambiguously defined.

For example, an algorithm should specify exactly how values are compared and how ties are handled.

### 🖆 Input

An algorithm may accept zero or more inputs.

The input must satisfy the problem's stated requirements.

### 🖆 Output

An algorithm must produce at least one meaningful result.

The result must follow the required output contract.

### 🖆 Efficiency

An algorithm should use reasonable computational resources.

Efficiency involves both execution time and memory consumption.

### 🖆 Generality

A good algorithm should solve the entire intended class of problems rather than work only for one hardcoded example.

# 🗁 Computational Thinking

Computational thinking is a structured approach to understanding and solving problems using concepts from computer science.

It commonly involves decomposition, pattern recognition, abstraction, and algorithm design.

### 🖆 Decomposition

Decomposition means breaking a complex problem into smaller, manageable parts.

Consider a task that processes student examination results.

It can be divided into:

1. Read student records.
2. Calculate individual totals.
3. Calculate averages.
4. Determine grades.
5. Rank students.
6. Generate a report.

Each part can be implemented and tested independently.

### 🖆 Pattern Recognition

Pattern recognition means identifying similarities between problems or repeated structures.

For example:

* Finding a pair in an array may suggest two pointers or hashing.
* Finding a maximum in a sliding range may suggest a monotonic deque.
* Searching sorted data may suggest binary search.
* Exploring all valid combinations may suggest backtracking.
* Repeated subproblems may suggest dynamic programming.

Recognizing patterns helps reduce the number of possible approaches.

### 🖆 Abstraction

Abstraction means focusing on the essential details while ignoring irrelevant information.

For example, when finding the shortest route between two locations, the problem can be represented as a graph:

* Locations become vertices.
* Connections become edges.
* Distances become edge weights.

The real-world details of roads and buildings can be ignored when they do not affect the calculation.

### 🖆 Algorithm Design

Algorithm design converts the problem into a precise sequence of operations.

The design should explain:

* What data is maintained.
* Which operations are performed.
* How decisions are made.
* When the algorithm terminates.
* What result is returned.

# 🗁 Algorithm Design Principles

### 🖆 Divide the Problem Into Steps

A complex solution should be organized into smaller logical operations.

For example, checking whether a string is a palindrome:

```typescript
function isPalindrome(value: string): boolean {
  let left = 0;
  let right = value.length - 1;

  while (left < right) {
    if (value[left] !== value[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isPalindrome("level"));
// true
```

The algorithm compares characters from opposite ends and moves toward the center.

### 🖆 Choose Appropriate Data Structures

Data structures determine how information is stored and accessed.

| Data structure | Typical use |
|---|---|
| Array | Ordered collections and indexed access |
| Linked list | Sequential collections with node-based insertion |
| Stack | Last-in, first-out processing |
| Queue | First-in, first-out processing |
| Hash map | Key-value lookup |
| Hash set | Uniqueness and membership checks |
| Heap | Priority-based processing |
| Tree | Hierarchical data |
| Graph | Relationships and network structures |

Choosing the right data structure can significantly improve algorithm performance.

### 🖆 Avoid Unnecessary Operations

Repeated calculations and redundant traversals can reduce performance.

For example, a nested-loop duplicate check can be replaced with a hash set.

```typescript
function containsDuplicate(numbers: number[]): boolean {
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

* Time: O(n).
* Auxiliary space: O(n).

### 🖆 Maintain Clear Invariants

An invariant is a condition that remains true throughout an algorithm's execution.

For example, in a maximum-element traversal:

* The variable `maximum` always stores the largest value encountered so far.

In binary search:

* The target, if present, remains within the current search interval.

Invariants help reason about algorithm correctness.

# 🗁 Common Problem-Solving Techniques

### 🖆 Brute Force

Brute force examines possible candidates or uses a straightforward procedure to solve a problem.

It is useful for small inputs and as a baseline for more efficient solutions.

Typical applications:

* Linear search.
* Checking every pair.
* Generating all subsets.
* Generating permutations.

### 🖆 Two Pointers

Two pointers maintain two positions while traversing a data structure.

They are commonly used for:

* Pair-sum problems in sorted arrays.
* Palindrome checking.
* Removing duplicates.
* Reversing arrays.
* Partitioning sequences.

### 🖆 Sliding Window

Sliding window maintains a contiguous range of elements and updates it as the range moves.

It is commonly used for:

* Maximum or minimum subarray sums.
* Longest substring satisfying a condition.
* Fixed-size window calculations.
* Counting elements within a range.

### 🖆 Prefix Sum

Prefix sums store cumulative results to make range-sum queries more efficient.

For an array `numbers`, define:

\[
prefix[i] = \sum_{j=0}^{i-1} numbers[j]
\]

Then a range sum from index `left` through `right` can be calculated using:

\[
sum(left,right) = prefix[right+1] - prefix[left]
\]

This allows O(1) range-sum queries after O(n) preprocessing.

### 🖆 Binary Search

Binary search repeatedly eliminates half of a sorted search interval.

Its time complexity is O(log n).

It is useful for:

* Searching sorted arrays.
* Finding lower and upper bounds.
* Searching monotonic answer spaces.
* Finding transition points.

### 🖆 Recursion

Recursion solves a problem by reducing it into smaller instances of the same problem.

Every recursive solution needs:

* A base case.
* A recursive case.
* Progress toward termination.

Typical applications include tree traversal, divide and conquer, and backtracking.

### 🖆 Backtracking

Backtracking explores possible solutions incrementally and abandons a candidate when it cannot lead to a valid result.

Typical applications include:

* Permutations.
* Combinations.
* Sudoku.
* N-Queens.
* Constraint satisfaction.

### 🖆 Greedy Algorithms

Greedy algorithms make locally optimal decisions at each step.

They are useful when the problem has a structure that supports a greedy-choice property and a correctness proof.

Typical applications include:

* Activity selection.
* Fractional knapsack.
* Huffman coding.
* Minimum spanning trees.

### 🖆 Dynamic Programming

Dynamic programming solves problems by storing and reusing results of overlapping subproblems.

It is useful when the problem has:

* Overlapping subproblems.
* Optimal substructure.

Typical applications include:

* Fibonacci.
* Knapsack.
* Longest common subsequence.
* Coin change.
* Grid path counting.

### 🖆 Divide and Conquer

Divide and conquer divides a problem into smaller independent subproblems, solves them, and combines their results.

Typical applications include:

* Merge sort.
* Quick sort.
* Binary search.
* Divide-and-conquer matrix algorithms.

# 🗁 Correctness and Verification

### 🖆 Understand Algorithm Correctness

An algorithm is correct if it produces the required output for every valid input and terminates according to its specification.

Correctness should be established through reasoning, not only by testing a few examples.

### 🖆 Use Preconditions and Postconditions

A precondition describes what must be true before an algorithm runs.

A postcondition describes what must be true after it finishes.

For example, for an ascending sorting algorithm:

Precondition:

* The input is a collection of comparable values.

Postcondition:

* Every original element appears in the result with the same multiplicity.
* The result is sorted in ascending order.

### 🖆 Use Loop Invariants

A loop invariant is a condition that remains true before and after each iteration.

To prove a loop invariant, use three steps:

* Initialization: Show that the invariant is true before the first iteration.
* Maintenance: Show that if it is true before an iteration, it remains true afterward.
* Termination: Show that the invariant and termination condition imply the required result.

This method is especially useful for proving iterative algorithms.

### 🖆 Use Mathematical Induction

Mathematical induction is useful for proving properties of recursive algorithms and sequences.

It involves:

* Base case: Prove the property for the smallest valid input.
* Inductive hypothesis: Assume the property holds for a smaller input.
* Inductive step: Prove that it holds for the next input.

Induction provides a foundation for reasoning about recursion and recurrence relations.

# 🗁 Complexity and Performance

### 🖆 Time Complexity

Time complexity describes how the number of operations grows as the input size increases.

Common complexity classes:

| Complexity | Name |
|---|---|
| O(1) | Constant |
| O(log n) | Logarithmic |
| O(n) | Linear |
| O(n log n) | Linearithmic |
| O(n²) | Quadratic |
| O(n³) | Cubic |
| O(2ⁿ) | Exponential |
| O(n!) | Factorial |

### 🖆 Space Complexity

Space complexity describes memory requirements as input size grows.

It can include:

* Auxiliary data structures.
* Temporary variables and buffers.
* Recursive call-stack memory.
* Output storage, when included in the chosen analysis.

Always distinguish auxiliary space from total space when discussing algorithm efficiency.

### 🖆 Optimize Only When Necessary

Optimization should be guided by requirements and measured performance.

A practical process is:

1. Implement a correct solution.
2. Measure its performance.
3. Identify the bottleneck.
4. Select an appropriate optimization.
5. Measure again.
6. Verify that correctness is preserved.

Avoid making code complicated without a meaningful performance benefit.

# 🗁 Debugging and Testing Fundamentals

### 🖆 Test Normal Cases

Normal cases represent ordinary valid inputs.

For example:

```typescript
sumArray([1, 2, 3, 4]);
// 10
```

### 🖆 Test Boundary Cases

Boundary cases occur at the limits of the input requirements.

Examples:

```typescript
sumArray([]);
// 0

sumArray([5]);
// 5
```

These examples assume the sum function accepts empty arrays and returns zero.

### 🖆 Test Special Cases

Special cases challenge common assumptions.

Examples include:

* Negative values.
* Duplicate values.
* Very large values.
* Already sorted arrays.
* Reverse-sorted arrays.
* No matching result.
* Multiple matching results.

### 🖆 Use Assertions

Assertions verify that actual results match expected results.

```typescript
import assert from "node:assert/strict";

assert.equal(sumArray([1, 2, 3]), 6);
assert.equal(sumArray([]), 0);
assert.equal(sumArray([-5, 5]), 0);
```

Assertions are useful for automated testing and regression prevention.

# 🗁 Common Problem-Solving Mistakes

### 🖆 Writing Code Too Early

Starting implementation before understanding the requirements can lead to incorrect assumptions and unnecessary rework.

Analyze the problem before selecting an algorithm.

### 🖆 Ignoring Input Constraints

A solution that works for small inputs may fail under large constraints.

Always consider the maximum expected input size.

### 🖆 Choosing the Wrong Data Structure

Using an array for repeated membership checks may be less efficient than using a set.

Choose structures according to the operations required.

### 🖆 Overcomplicating the Solution

A complicated algorithm is not necessarily better.

Prefer a simple solution when it meets correctness and performance requirements.

### 🖆 Ignoring Edge Cases

Testing only ordinary inputs can hide defects.

Include boundary and special cases in the testing process.

### 🖆 Optimizing Without Evidence

Premature optimization can increase complexity and introduce bugs.

Establish correctness first, then optimize measured bottlenecks.

### 🖆 Failing to Prove Correctness

Passing a few test cases does not prove that an algorithm works for every valid input.

Use invariants, mathematical reasoning, and systematic testing.

# 🗁 Developing Problem-Solving Skills

### 🖆 Practice Regularly

Consistent practice improves the ability to recognize patterns and design algorithms.

Practice problems involving:

* Arrays and strings.
* Linked lists.
* Stacks and queues.
* Hash tables.
* Trees and graphs.
* Sorting and searching.
* Recursion and backtracking.
* Greedy algorithms.
* Dynamic programming.

### 🖆 Start With Simple Solutions

Solve a problem using the most straightforward correct approach first.

Then examine whether repeated work, unnecessary memory usage, or inefficient operations can be reduced.

### 🖆 Study Multiple Approaches

Try solving the same problem using different techniques.

For example, duplicate detection can be implemented using:

* Nested loops.
* Sorting.
* Hash sets.

Compare the complexity, memory requirements, and assumptions of each approach.

### 🖆 Explain Your Reasoning

Practice explaining:

* What the problem asks.
* Why a particular algorithm is appropriate.
* How the algorithm works.
* Why it is correct.
* What its complexity is.
* Which edge cases it handles.

Clear explanations help reveal gaps in understanding.

### 🖆 Review Failed Attempts

When an approach fails, identify the underlying reason.

Common causes include:

* Incorrect assumptions.
* Wrong loop boundaries.
* Missing base cases.
* Incorrect state updates.
* Incomplete edge-case handling.
* Excessive complexity.

Treat incorrect solutions as opportunities to improve problem-solving ability.

# 🗁 Practical Problem-Solving Checklist

### 🖆 Before Implementation

* [ ] Understand the problem statement.
* [ ] Identify the exact objective.
* [ ] Determine input and output requirements.
* [ ] Analyze constraints.
* [ ] Identify assumptions.
* [ ] Consider edge cases.
* [ ] Break the problem into smaller parts.
* [ ] Explore possible approaches.
* [ ] Choose appropriate data structures.
* [ ] Estimate time and space complexity.

### 🖆 During Implementation

* [ ] Follow the algorithm design.
* [ ] Use meaningful variable names.
* [ ] Handle boundary conditions.
* [ ] Avoid unnecessary operations.
* [ ] Keep the implementation readable.
* [ ] Maintain correctness invariants.

### 🖆 After Implementation

* [ ] Test normal cases.
* [ ] Test edge cases.
* [ ] Verify expected outputs.
* [ ] Review complexity.
* [ ] Check memory usage.
* [ ] Investigate performance bottlenecks.
* [ ] Refactor only when it improves clarity or maintainability.

# 🗁 Summary

Problem-solving is a fundamental programming skill that combines logical reasoning, computational thinking, algorithm design, and implementation.

An effective problem-solving process begins with understanding the problem and its constraints. It continues through decomposition, pattern recognition, algorithm selection, complexity analysis, implementation, and verification.

Strong problem-solving skills are developed through consistent practice, careful reasoning, and the ability to compare different approaches.

The objective is not simply to write code that works for one example. It is to design a correct, efficient, and maintainable solution that handles the entire range of valid inputs.
