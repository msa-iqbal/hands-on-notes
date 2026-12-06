# Brute Force

Brute force is a problem-solving technique that systematically explores possible solutions until it finds a valid answer or determines the required result.

It is often the most straightforward approach because it follows the problem statement directly without relying on advanced optimization techniques.

Brute force is useful for:

* Establishing a correct baseline solution.
* Understanding the problem's search space.
* Solving problems with small input sizes.
* Verifying optimized algorithms.
* Discovering patterns that lead to better algorithms.

The primary disadvantage is that brute-force solutions can require substantial time or memory as the input grows.

### 🖆 What Is Brute Force?

Brute force solves a problem by considering all relevant possibilities or directly applying the simplest available procedure.

For example, suppose an array contains integers and we need to find two elements whose sum equals a target.

A brute-force approach checks every possible pair.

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

console.log(twoSumBruteForce([2, 7, 11, 15], 9));
// [0, 1]
```

The algorithm checks each possible pair until it finds a match.

### 🖆 Core Characteristics

Brute-force algorithms commonly have these characteristics:

* Simple implementation.
* Direct translation of problem requirements.
* Exhaustive exploration when all possibilities are relevant.
* Little or no preprocessing.
* Potentially high time complexity.
* Often useful as a correctness reference.

Not every brute-force algorithm explores every possible combination. Some simply use straightforward iteration or nested loops.

# 🗁 How Brute Force Works

### 🖆 General Process

A typical brute-force solution follows these steps:

1. Understand the required output.
2. Identify the possible candidates or operations.
3. Enumerate the candidates systematically.
4. Evaluate each candidate against the problem conditions.
5. Return the required result.

### 🖆 General Workflow

```mermaid
flowchart TD
    A["Understand the problem"] --> B["Identify the search space"]
    B --> C["Generate a candidate"]
    C --> D["Check candidate"]
    D --> E{"Valid solution?"}
    E -->|Yes| F["Return or record result"]
    E -->|No| G{"More candidates?"}
    F --> H["Finish"]
    G -->|Yes| C
    G -->|No| I["Return failure or final result"]
```

### 🖆 Candidate Evaluation

A candidate is a possible solution that must be checked against the problem's constraints.

For example, in a two-sum problem, a candidate is a pair of distinct array indices.

For a password search problem, a candidate is a possible character sequence.

For a subset-sum problem, a candidate is a subset of the input values.

The structure of the candidate determines how the search is implemented.

# 🗁 Common Brute-Force Patterns

### 🖆 Linear Search

Linear search checks each element until the target is found.

```typescript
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

Complexity:

* Time: O(n)
* Auxiliary space: O(1)

This is a brute-force search because it directly examines elements without using additional indexing or ordering information.

### 🖆 Nested Loops

Nested loops are useful when a problem requires examining pairs or groups of elements.

```typescript
function findAllPairs(
  numbers: number[],
  target: number
): Array<[number, number]> {
  const result: Array<[number, number]> = [];

  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] + numbers[j] === target) {
        result.push([i, j]);
      }
    }
  }

  return result;
}
```

Complexity:

* Time: O(n²)
* Auxiliary space: O(1), excluding the output.
* Output space: O(n²) in the worst case.

The outer loop selects the first index, while the inner loop checks every subsequent index.

### 🖆 Generate All Subsets

An array with `n` elements has \(2^n\) possible subsets.

A brute-force approach can generate every subset using bitmasks.

```typescript
function generateSubsets<T>(items: T[]): T[][] {
  const result: T[][] = [];
  const totalMasks = 2 ** items.length;

  for (let mask = 0; mask < totalMasks; mask++) {
    const subset: T[] = [];

    for (let i = 0; i < items.length; i++) {
      if ((mask & (1 << i)) !== 0) {
        subset.push(items[i]);
      }
    }

    result.push(subset);
  }

  return result;
}

console.log(generateSubsets([1, 2, 3]));
```

This implementation uses JavaScript bitwise operators, which operate on 32-bit integer representations. For larger input sizes, use recursive generation or a `bigint` bitmask instead.

Complexity:

* Time: O(n × 2ⁿ), including construction of each subset.
* Auxiliary space: O(n) for the current subset.
* Output space: O(n × 2ⁿ).

### 🖆 Generate All Permutations

A permutation represents an arrangement of elements in a particular order.

For `n` distinct elements, there are \(n!\) possible permutations.

```typescript
function generatePermutations<T>(items: T[]): T[][] {
  const result: T[][] = [];
  const current: T[] = [];
  const used = new Array<boolean>(items.length).fill(false);

  function backtrack(): void {
    if (current.length === items.length) {
      result.push([...current]);
      return;
    }

    for (let i = 0; i < items.length; i++) {
      if (used[i]) {
        continue;
      }

      used[i] = true;
      current.push(items[i]);

      backtrack();

      current.pop();
      used[i] = false;
    }
  }

  backtrack();

  return result;
}
```

Complexity:

* Time: O(n × n!), including copying each completed permutation.
* Auxiliary space: O(n), excluding output storage.
* Output space: O(n × n!).

This implementation generates permutations by exploring every possible ordering.

# 🗁 Brute-Force Problem Examples

### 🖆 Find the Maximum Element

Find the largest number in an array without sorting it.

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

console.log(findMaximum([12, 45, 7, 89, 23]));
// 89
```

Complexity:

* Time: O(n)
* Auxiliary space: O(1)

### 🖆 Check Whether an Array Contains Duplicates

Compare every pair of elements to determine whether duplicate values exist.

```typescript
function containsDuplicate(numbers: number[]): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] === numbers[j]) {
        return true;
      }
    }
  }

  return false;
}

console.log(containsDuplicate([1, 2, 3, 4]));
// false

console.log(containsDuplicate([1, 2, 3, 2]));
// true
```

Complexity:

* Time: O(n²) worst case.
* Auxiliary space: O(1).

A hash set can improve expected time complexity to O(n), using O(n) additional space.

### 🖆 Find a Pair With the Smallest Difference

Examine every pair and maintain the smallest absolute difference.

```typescript
function smallestPairDifference(
  numbers: number[]
): number {
  if (numbers.length < 2) {
    throw new Error("At least two elements are required");
  }

  let minimumDifference = Infinity;

  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      const difference = Math.abs(numbers[i] - numbers[j]);

      if (difference < minimumDifference) {
        minimumDifference = difference;
      }
    }
  }

  return minimumDifference;
}

console.log(smallestPairDifference([8, 1, 5, 12, 3]));
// 2
```

Complexity:

* Time: O(n²)
* Auxiliary space: O(1)

Sorting the array first allows an O(n log n) solution because the minimum difference must occur between adjacent elements in sorted order.

### 🖆 Find a Subset With a Target Sum

Check every possible subset to determine whether any subset sums to the target.

```typescript
function hasSubsetSum(
  numbers: number[],
  target: number
): boolean {
  const totalMasks = 2 ** numbers.length;

  for (let mask = 0; mask < totalMasks; mask++) {
    let sum = 0;

    for (let i = 0; i < numbers.length; i++) {
      if ((mask & (1 << i)) !== 0) {
        sum += numbers[i];
      }
    }

    if (sum === target) {
      return true;
    }
  }

  return false;
}

console.log(hasSubsetSum([3, 4, 5, 2], 9));
// true
```

This implementation assumes an input small enough for the bitwise mask representation.

Complexity:

* Time: O(n × 2ⁿ)
* Auxiliary space: O(1)

Dynamic programming can solve many subset-sum instances more efficiently when the target is a manageable non-negative integer.

# 🗁 Brute Force Complexity Analysis

### 🖆 Common Complexity Classes

The complexity depends on the number of candidates and the work performed for each candidate.

| Pattern | Typical time complexity |
|---|---:|
| Single traversal | O(n) |
| Two nested loops | O(n²) |
| Three nested loops | O(n³) |
| All subsets | O(2ⁿ) candidates |
| All permutations | O(n!) candidates |

These are typical patterns, not universal rules. The actual complexity must be derived from the algorithm's loops, recursive calls, candidate sizes, and output construction.

### 🖆 Input Growth

Consider an algorithm that checks all pairs.

For an input of size `n`, the number of pairs is:

\[
\frac{n(n-1)}{2}
\]

This produces quadratic time complexity.

For subset generation, the number of candidates is:

\[
2^n
\]

For permutation generation, the number of candidates is:

\[
n!
\]

Exponential and factorial growth make exhaustive search impractical even for relatively small inputs.

### 🖆 Time Complexity Comparison

| Input size | O(n) | O(n²) | O(2ⁿ) |
|---:|---:|---:|---:|
| 10 | 10 | 100 | 1,024 |
| 20 | 20 | 400 | 1,048,576 |
| 30 | 30 | 900 | 1,073,741,824 |

The table illustrates why exhaustive algorithms require careful input-size analysis.

# 🗁 Advantages and Disadvantages

### 🖆 Advantages

* Easy to understand and implement.
* Usually requires fewer assumptions about input structure.
* Provides a straightforward correctness baseline.
* Useful for small search spaces.
* Helps validate optimized algorithms through testing.
* Can guarantee finding a solution when all valid candidates are examined.

### 🖆 Disadvantages

* Can have high time complexity.
* May perform repeated calculations.
* Often does not exploit ordering or structural properties.
* Can become impractical as input size increases.
* May require large memory when all candidates are stored.

### 🖆 When to Use Brute Force

Brute force is appropriate when:

* Input size is small.
* The search space is manageable.
* A simple implementation is preferred.
* No efficient solution is known yet.
* Correctness is more important than performance for the current use case.
* The algorithm serves as a reference implementation for testing.

It is less suitable when the input is large and the search space grows exponentially or factorially.

# 🗁 Improving Brute-Force Solutions

Brute force is often the first step toward an optimized algorithm.

The key is to identify repeated work or unused information.

### 🖆 Replace Repeated Searches With Hashing

A nested-loop pair search takes O(n²) time.

A hash map can reduce the expected time to O(n).

```typescript
function twoSumOptimized(
  numbers: number[],
  target: number
): [number, number] | null {
  const seen = new Map<number, number>();

  for (let i = 0; i < numbers.length; i++) {
    const complement = target - numbers[i];
    const previousIndex = seen.get(complement);

    if (previousIndex !== undefined) {
      return [previousIndex, i];
    }

    seen.set(numbers[i], i);
  }

  return null;
}
```

Complexity:

* Expected time: O(n).
* Auxiliary space: O(n).

### 🖆 Use Sorting and Two Pointers

Some pair-search problems can be improved by sorting the input and using two pointers.

```typescript
function hasPairWithSum(
  numbers: number[],
  target: number
): boolean {
  const sorted = [...numbers].sort((a, b) => a - b);

  let left = 0;
  let right = sorted.length - 1;

  while (left < right) {
    const sum = sorted[left] + sorted[right];

    if (sum === target) {
      return true;
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return false;
}
```

Complexity:

* Sorting: O(n log n).
* Two-pointer traversal: O(n).
* Total time: O(n log n).
* Auxiliary space: depends on the sorting implementation and copied array.

### 🖆 Use Dynamic Programming

When brute force repeatedly solves the same subproblems, memoization or tabulation may avoid redundant computation.

For example, naive recursive Fibonacci has exponential time complexity because it recalculates previously computed values.

Memoization reduces the number of distinct Fibonacci states to O(n), producing O(n) time and O(n) space.

### 🖆 Use Pruning

Pruning eliminates candidates that cannot lead to valid solutions.

For example, in subset-sum search with non-negative numbers, if the current sum already exceeds the target, exploring additional elements cannot produce that target.

Pruning is only valid when the problem's constraints justify it. With negative numbers, a partial sum greater than the target may later decrease.

# 🗁 Brute Force and Other Techniques

### 🖆 Brute Force vs Backtracking

Brute force explores candidates systematically.

Backtracking builds candidates incrementally and abandons a partial candidate as soon as it violates a constraint.

Backtracking is therefore a structured search technique that can reduce unnecessary exploration.

### 🖆 Brute Force vs Greedy

Brute force evaluates many possible solutions to find an acceptable or optimal result.

Greedy algorithms make locally optimal decisions at each step.

A greedy solution is generally faster, but it requires proof that its local decisions lead to a globally optimal solution.

### 🖆 Brute Force vs Dynamic Programming

Brute force may repeatedly evaluate the same subproblems.

Dynamic programming stores and reuses results when the problem has overlapping subproblems and optimal substructure.

Dynamic programming can transform an exponential recursive solution into a polynomial-time solution for suitable problems.

# 🗁 Practical Guidelines

### 🖆 Analyze Constraints First

Before implementing brute force, inspect:

* Maximum input size.
* Required execution time.
* Memory limitations.
* Whether all solutions or only one solution are needed.
* Whether duplicate candidates matter.
* Whether the input has useful properties such as sorting or bounded values.

### 🖆 Establish a Correct Baseline

For difficult problems, begin with a simple implementation.

Then:

1. Verify it against normal cases.
2. Test boundary conditions.
3. Analyze its time and space complexity.
4. Identify repeated work.
5. Apply an appropriate optimization.
6. Compare the optimized implementation against the baseline.

### 🖆 Test Edge Cases

Important test cases include:

* Empty input.
* Single-element input.
* Duplicate values.
* Negative numbers.
* Zero values.
* Already sorted input.
* Reverse-sorted input.
* No valid solution.
* Multiple valid solutions.
* Minimum and maximum allowed input sizes.

# 🗁 Summary

Brute force is a fundamental problem-solving technique that examines possible candidates or applies direct operations to obtain a solution.

Its main strength is simplicity, making it useful for learning, small inputs, and correctness verification.

Its main limitation is performance, particularly when the number of candidates grows quadratically, exponentially, or factorially.

A strong problem-solving workflow often begins with brute force, establishes correctness, and then improves performance using hashing, sorting, two pointers, pruning, greedy algorithms, or dynamic programming.
