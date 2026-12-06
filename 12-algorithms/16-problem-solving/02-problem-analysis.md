# Problem Analysis

Problem analysis is the process of understanding a programming problem before designing or implementing a solution.

It involves identifying the problem's requirements, inputs, expected outputs, constraints, assumptions, edge cases, and possible solution strategies.

A well-analyzed problem is easier to solve correctly and efficiently.

Problem analysis helps developers:

* Understand exactly what needs to be solved.
* Identify relevant input and output requirements.
* Discover hidden constraints and assumptions.
* Select suitable data structures and algorithms.
* Estimate time and space complexity.
* Identify edge cases before implementation.
* Avoid unnecessary complexity and incorrect solutions.

The quality of an algorithm depends heavily on the quality of the problem analysis that precedes it.

### 🖆 Problem-Solving Workflow

Problem analysis is part of a broader problem-solving process.

```mermaid
flowchart TD
    A["Understand the problem"] --> B["Analyze inputs and outputs"]
    B --> C["Identify constraints"]
    C --> D["Define assumptions and edge cases"]
    D --> E["Choose an approach"]
    E --> F["Design the algorithm"]
    F --> G["Analyze complexity"]
    G --> H["Implement the solution"]
    H --> I["Test and validate"]
    I --> J{"Correct and efficient?"}
    J -->|No| E
    J -->|Yes| K["Finalize solution"]
```

# 🗁 Understand the Problem Statement

### 🖆 Read the Problem Carefully

Read the complete problem statement before writing code.

Pay attention to:

* What the problem asks you to calculate or determine.
* What information is provided.
* What conditions must be satisfied.
* Whether one solution or all solutions are required.
* Whether the result must be optimal.
* Whether the input can contain duplicates or invalid values.
* What should happen when no solution exists.

Do not assume that a problem is asking for something familiar merely because its wording resembles another problem.

Small differences in requirements can lead to completely different algorithms.

### 🖆 Identify the Actual Objective

Convert the problem statement into a precise objective.

For example:

**Problem statement:**

Given an array of integers, find two distinct elements whose sum equals a target value.

**Actual objective:**

Find two distinct indices `i` and `j` such that:

\[
i \neq j
\]

\[
numbers[i] + numbers[j] = target
\]

This mathematical representation makes the requirements explicit.

### 🖆 Separate Requirements From Details

A problem statement may contain background information that does not affect the algorithm.

Separate the essential requirements from contextual details.

For example:

* Essential: Find the maximum value in an array.
* Contextual: The array represents daily temperatures.
* Essential: Return the index of the maximum value.
* Contextual: Each index represents a day.

Understanding this distinction prevents unnecessary implementation complexity.

# 🗁 Identify Inputs and Outputs

### 🖆 Analyze Inputs

Determine:

* Number of input parameters.
* Data types.
* Input size.
* Valid value ranges.
* Whether values can be negative.
* Whether duplicates are allowed.
* Whether the input is sorted.
* Whether the input can be empty.

Example:

```typescript
function findMaximum(numbers: number[]): number {
  // Implementation
}
```

Input analysis:

| Property | Requirement |
|---|---|
| Input type | Array of numbers |
| Minimum length | 1 |
| Maximum length | Depends on constraints |
| Negative values | Allowed |
| Duplicate values | Allowed |
| Ordering | Unspecified |

These details determine which algorithms are valid.

### 🖆 Analyze Outputs

Identify the exact result the function must return.

Possible output types include:

* A single number.
* A boolean.
* An array.
* An index.
* A string.
* A collection of valid solutions.
* A structured object.
* A special value when no solution exists.

For example, two similar problems can require different outputs:

```typescript
// Return whether a target exists.
function containsTarget(
  numbers: number[],
  target: number
): boolean;

// Return the target's index.
function findTargetIndex(
  numbers: number[],
  target: number
): number;

// Return all matching indices.
function findAllTargetIndices(
  numbers: number[],
  target: number
): number[];
```

The algorithm must satisfy the required output contract, not merely calculate related information.

### 🖆 Define the Function Contract

A function contract describes the relationship between inputs, outputs, and behavior.

Example:

```typescript
/**
 * Returns the index of the first occurrence of target.
 *
 * Preconditions:
 * - numbers may be empty.
 *
 * Postconditions:
 * - Returns an index in [0, numbers.length - 1] if found.
 * - Returns -1 if target does not exist.
 */
function linearSearch(
  numbers: number[],
  target: number
): number {
  for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] === target) {
      return i;
    }
  }

  return -1;
}
```

A clear contract reduces ambiguity and makes testing easier.

# 🗁 Identify Constraints

### 🖆 Input Size Constraints

Input size is one of the most important factors in algorithm selection.

Consider a problem with an array of `n` elements.

Different complexity classes behave very differently as `n` increases.

| Complexity | Typical suitability |
|---|---|
| O(1) | Excellent for large inputs |
| O(log n) | Excellent for large inputs |
| O(n) | Usually scalable |
| O(n log n) | Usually scalable |
| O(n²) | Often suitable for smaller inputs |
| O(n³) | Usually suitable only for small inputs |
| O(2ⁿ) | Usually limited to very small inputs |
| O(n!) | Usually limited to extremely small inputs |

These are general guidelines. Actual feasibility also depends on hardware, implementation details, memory limits, and time limits.

### 🖆 Value Constraints

Value constraints describe the possible values of individual inputs.

For example:

```text
1 <= numbers.length <= 100000
-1000000000 <= numbers[i] <= 1000000000
```

These constraints tell us:

* The array is never empty.
* The input can contain up to 100,000 elements.
* Negative values are possible.
* Values can be large.
* The sum of two values may exceed the range of a signed 32-bit integer.

In TypeScript, JavaScript's `number` type represents numbers using IEEE 754 double precision. It can exactly represent integers only within the safe-integer range.

Use `bigint` when exact integer arithmetic exceeds that range.

### 🖆 Time Constraints

Time limits indicate how efficiently the algorithm must execute.

A nested-loop solution with O(n²) complexity may work for a few hundred elements but become impractical for hundreds of thousands of elements.

Consider:

```typescript
function hasDuplicateBruteForce(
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

This algorithm takes O(n²) time in the worst case.

A hash-based alternative has expected O(n) time:

```typescript
function hasDuplicate(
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

The constraints help determine whether the straightforward solution is sufficient.

### 🖆 Space Constraints

Space constraints describe how much additional memory an algorithm can use.

Consider:

* Whether the input may be modified.
* Whether an additional array is allowed.
* Whether recursion depth is limited.
* Whether the solution must operate in place.
* Whether output storage is included in memory requirements.

For example:

```typescript
function reverseInPlace(numbers: number[]): void {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    [numbers[left], numbers[right]] = [
      numbers[right],
      numbers[left]
    ];

    left++;
    right--;
  }
}
```

This implementation uses O(1) auxiliary space because it modifies the input array directly.

# 🗁 Define Assumptions and Preconditions

### 🖆 Identify Missing Information

Some problem statements do not explicitly define every possible input condition.

Look for missing details such as:

* Can the input be empty?
* Can values be negative?
* Are duplicate values possible?
* Is the input sorted?
* Can a valid solution always be assumed?
* Can the same element be selected more than once?
* Are values guaranteed to be integers?
* Can input values exceed JavaScript's safe-integer range?

Do not silently assume a condition that changes the correctness of the algorithm.

### 🖆 Define Preconditions

Preconditions are requirements that must be satisfied before an algorithm executes.

For example, binary search requires sorted input.

```typescript
function binarySearch(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (numbers[middle] === target) {
      return middle;
    }

    if (numbers[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

The algorithm is correct only when `numbers` is sorted in ascending order.

### 🖆 Define Postconditions

Postconditions describe what must be true after an algorithm finishes.

For example, after sorting an array in ascending order:

\[
numbers[i] \leq numbers[i+1]
\]

for every valid adjacent pair of indices.

Postconditions provide a basis for correctness testing.

# 🗁 Break the Problem Into Smaller Parts

### 🖆 Decomposition

Problem decomposition divides a complex problem into smaller, manageable subproblems.

For example, finding the most frequent element can be divided into:

1. Count the frequency of each element.
2. Identify the maximum frequency.
3. Select the element satisfying the required tie-breaking rule.
4. Return the result.

This decomposition leads naturally to a hash map.

```typescript
function mostFrequent(numbers: number[]): number | null {
  if (numbers.length === 0) {
    return null;
  }

  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    frequencies.set(
      number,
      (frequencies.get(number) ?? 0) + 1
    );
  }

  let result = numbers[0];
  let maximumFrequency = 0;

  for (const [number, frequency] of frequencies) {
    if (frequency > maximumFrequency) {
      maximumFrequency = frequency;
      result = number;
    }
  }

  return result;
}
```

When frequencies tie, this implementation returns the first value to reach the maximum frequency during the original input traversal.

Complexity:

* Expected time: O(n).
* Auxiliary space: O(k), where `k` is the number of distinct values.

### 🖆 Identify Repeated Work

Look for operations that are performed multiple times unnecessarily.

Examples include:

* Recalculating the same sum.
* Repeatedly searching for an element.
* Recomputing recursive subproblems.
* Sorting the same data more than once.
* Traversing the same structure repeatedly.

Repeated work often indicates opportunities for optimization through caching, hashing, prefix sums, or dynamic programming.

# 🗁 Explore Possible Approaches

### 🖆 Brute Force

Start by considering the simplest correct approach.

For example, to find a pair with a target sum, examine every possible pair.

```typescript
function twoSumBruteForce(
  numbers: number[],
  target: number
): [number, number] | null {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] + numbers[j] === target) {
        return [i, j];
      }
    }
  }

  return null;
}
```

This solution is straightforward and provides a correctness baseline.

### 🖆 Identify Suitable Data Structures

Different data structures provide different operational advantages.

| Data structure | Useful operations |
|---|---|
| Array | Indexed access and traversal |
| Linked list | Sequential traversal and node insertion |
| Stack | Last-in, first-out operations |
| Queue | First-in, first-out operations |
| Hash map | Expected constant-time key lookup |
| Hash set | Expected constant-time membership checks |
| Heap | Efficient access to highest- or lowest-priority element |
| Tree | Hierarchical organization and ordered operations |
| Graph | Modeling relationships and connections |

Choose a data structure based on the operations the problem requires.

### 🖆 Identify Algorithmic Patterns

Common problem-solving patterns include:

* Two pointers.
* Sliding window.
* Prefix sum.
* Binary search.
* Hashing.
* Sorting.
* Recursion.
* Backtracking.
* Greedy algorithms.
* Dynamic programming.
* Graph traversal.
* Divide and conquer.

Recognizing a pattern helps narrow down possible approaches.

# 🗁 Analyze Edge Cases

### 🖆 What Are Edge Cases?

Edge cases are inputs or situations that occur at the boundaries of the problem's requirements.

They often expose incorrect assumptions or incomplete implementations.

For an array-based problem, important edge cases may include:

* Empty array.
* Single-element array.
* Two-element array.
* All elements identical.
* Negative values.
* Zero values.
* Already sorted values.
* Reverse-sorted values.
* Duplicate values.
* No valid result.

### 🖆 Example: Array Maximum

Consider a function that returns the maximum array element.

Important test cases include:

| Input | Expected result |
|---|---:|
| `[5]` | 5 |
| `[1, 2, 3]` | 3 |
| `[9, 5, 2]` | 9 |
| `[-8, -3, -10]` | -3 |
| `[4, 4, 4]` | 4 |
| `[]` | Error, according to the chosen contract |

Testing only ordinary positive arrays would miss several important cases.

### 🖆 Boundary Conditions

Boundary conditions occur at the limits of valid input or algorithm state.

Examples:

* First and last array indices.
* Minimum and maximum allowed values.
* Empty and full data structures.
* Binary-search interval boundaries.
* Recursion base cases.
* Zero capacity in a knapsack problem.

For array indexing, valid indices satisfy:

\[
0 \leq i < n
\]

An off-by-one error can violate this condition and cause incorrect behavior.

# 🗁 Estimate Time and Space Complexity

### 🖆 Count Operations

Estimate how the number of operations grows with input size.

For a single loop:

```typescript
function sumArray(numbers: number[]): number {
  let sum = 0;

  for (const number of numbers) {
    sum += number;
  }

  return sum;
}
```

The loop executes once per element.

Time complexity: O(n).

### 🖆 Analyze Nested Loops

```typescript
function printAllPairs(numbers: number[]): void {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = 0; j < numbers.length; j++) {
      console.log(numbers[i], numbers[j]);
    }
  }
}
```

Both loops execute `n` times.

Time complexity:

\[
O(n \times n) = O(n^2)
\]

### 🖆 Analyze Auxiliary Space

Consider the memory allocated beyond the input and required output.

```typescript
function createSquares(numbers: number[]): number[] {
  const result: number[] = [];

  for (const number of numbers) {
    result.push(number * number);
  }

  return result;
}
```

The output contains `n` elements.

* Time: O(n).
* Auxiliary working space: O(1), excluding the output.
* Output space: O(n).

Be explicit about whether output storage is included when discussing space complexity.

# 🗁 Validate the Proposed Solution

### 🖆 Manual Dry Run

A dry run means executing an algorithm manually using a small input.

Consider:

```typescript
function findMaximum(numbers: number[]): number {
  let maximum = numbers[0];

  for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > maximum) {
      maximum = numbers[i];
    }
  }

  return maximum;
}
```

Input:

```typescript
[4, 9, 2, 12, 6]
```

Execution trace:

| Iteration | Current value | Maximum |
|---:|---:|---:|
| Initial | 4 | 4 |
| 1 | 9 | 9 |
| 2 | 2 | 9 |
| 3 | 12 | 12 |
| 4 | 6 | 12 |

Final result: `12`.

### 🖆 Use Test Cases

Test the algorithm against:

* Normal cases.
* Boundary cases.
* Invalid inputs, if relevant.
* Large inputs.
* Cases that challenge the algorithm's assumptions.

Automated tests make it easier to verify correctness during optimization.

```typescript
import assert from "node:assert/strict";

assert.equal(findMaximum([4, 9, 2, 12, 6]), 12);
assert.equal(findMaximum([-5, -2, -10]), -2);
assert.equal(findMaximum([7]), 7);
```

The function's contract must define how empty input is handled before testing that case.

# 🗁 Common Problem Analysis Mistakes

### 🖆 Coding Before Understanding

Starting implementation immediately can lead to incorrect assumptions.

Understand the objective, input constraints, and output contract first.

### 🖆 Ignoring Constraints

An O(n²) solution may be logically correct but unusable for a large input.

Always evaluate complexity against the given limits.

### 🖆 Assuming Input Properties

Do not assume an array is sorted, values are unique, or a solution always exists unless the problem guarantees it.

### 🖆 Overlooking Edge Cases

An algorithm that works only for ordinary inputs is not necessarily correct.

Test empty inputs, boundary values, duplicates, and special conditions.

### 🖆 Choosing an Unnecessary Complex Algorithm

The most advanced algorithm is not automatically the best solution.

Prefer the simplest algorithm that satisfies the correctness and performance requirements.

### 🖆 Confusing Output With Intermediate Results

Make sure the implementation returns exactly what the problem requests.

Returning a value, an index, a count, or all matching elements are different requirements.

# 🗁 Practical Problem Analysis Checklist

### 🖆 Before Writing Code

* [ ] Understand the problem statement.
* [ ] Identify the actual objective.
* [ ] Determine all inputs and their types.
* [ ] Define the expected output.
* [ ] Identify input-size constraints.
* [ ] Identify value constraints.
* [ ] Check time and memory limits.
* [ ] Define assumptions and preconditions.
* [ ] Identify important edge cases.
* [ ] Consider suitable data structures.
* [ ] Explore possible algorithmic approaches.
* [ ] Estimate time and space complexity.
* [ ] Validate the approach with a manual example.

### 🖆 During Implementation

* [ ] Follow the defined function contract.
* [ ] Handle boundary conditions.
* [ ] Avoid unnecessary repeated work.
* [ ] Use appropriate data structures.
* [ ] Keep the implementation understandable.
* [ ] Ensure the algorithm satisfies the required complexity.

### 🖆 After Implementation

* [ ] Test normal inputs.
* [ ] Test edge cases.
* [ ] Test large inputs.
* [ ] Verify the output format.
* [ ] Review time complexity.
* [ ] Review auxiliary space complexity.
* [ ] Check whether optimization is necessary.

# 🗁 Summary

Problem analysis is the foundation of effective algorithm design.

Before writing code, identify the objective, inputs, outputs, constraints, assumptions, and edge cases. Break complex problems into smaller parts, explore suitable data structures and algorithmic patterns, and estimate complexity before committing to an implementation.

A disciplined analysis process reduces implementation mistakes, improves algorithm selection, and makes it easier to develop solutions that are both correct and efficient.
