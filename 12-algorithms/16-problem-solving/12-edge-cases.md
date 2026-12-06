# Edge Cases

An edge case is an input or execution condition that occurs at the boundary of an algorithm's expected operating range.

Edge cases are important because an algorithm that works for typical inputs may still fail when it encounters:

* Empty collections.
* Single-element collections.
* Minimum or maximum values.
* Duplicate elements.
* Negative numbers.
* Zero values.
* Missing or invalid data.
* Extremely large inputs.
* Boundary indices.
* Unexpected input ordering.

Handling edge cases is an essential part of algorithm design, implementation, testing, and correctness analysis.

A reliable algorithm should define its input constraints, handle valid boundary conditions, and reject invalid inputs when appropriate.

# 🗁 Understanding Edge Cases

### 🖆 What Is an Edge Case?

An edge case is a scenario near the boundary of an input domain or execution condition that requires special consideration.

Consider a function that returns the first element of an array.

```typescript
function firstElement<T>(items: T[]): T {
  return items[0];
}
```

This works when the array contains at least one element.

However, an empty array produces `undefined`, even though the declared return type says `T`.

A more accurate implementation is:

```typescript
function firstElement<T>(
  items: readonly T[]
): T | undefined {
  return items[0];
}
```

The implementation now represents the empty-array case in its return type.

### 🖆 Edge Cases Versus Normal Cases

| Normal case | Edge case |
|---|---|
| Array with several elements | Empty array |
| Array with multiple distinct values | One-element array |
| Positive number | Zero or negative number |
| Valid middle index | First or last index |
| Balanced tree | Empty or highly unbalanced tree |
| Typical string | Empty string or one character |
| Moderate input size | Maximum supported input size |
| Unique values | All values duplicated |

The exact edge cases depend on the problem's input domain and requirements.

### 🖆 Why Edge Cases Matter

Edge cases reveal problems that ordinary examples often miss.

They help detect:

* Off-by-one errors.
* Incorrect loop termination.
* Invalid assumptions.
* Arithmetic overflow.
* Incorrect empty-state handling.
* Duplicate-value bugs.
* Incorrect pointer movement.
* Stack overflow from deep recursion.
* Unexpected runtime behavior.

A useful algorithmic solution considers edge cases before implementation rather than treating them as an afterthought.

# 🗁 Input Boundary Cases

### 🖆 Empty Input

Empty input is one of the most common edge cases.

Examples:

```typescript
const numbers: number[] = [];
const text = "";
const items: string[] = [];
```

Consider calculating an array sum:

```typescript
function sum(numbers: readonly number[]): number {
  let total = 0;

  for (const number of numbers) {
    total += number;
  }

  return total;
}

console.log(sum([]));
// 0
```

The empty array has a sum of zero because zero is the additive identity.

However, not every operation has a natural result for empty input.

For example:

```typescript
function maximum(
  numbers: readonly number[]
): number {
  if (numbers.length === 0) {
    throw new Error("Cannot find maximum of an empty array");
  }

  let result = numbers[0];

  for (let index = 1; index < numbers.length; index++) {
    result = Math.max(result, numbers[index]);
  }

  return result;
}
```

The correct behavior depends on the function's contract.

Possible approaches include:

* Return a neutral value when mathematically appropriate.
* Return `undefined` when no result exists.
* Return `null` when explicitly part of the API contract.
* Throw an error when empty input violates the precondition.

### 🖆 Single-Element Input

A one-element collection often exposes incorrect initialization or loop boundaries.

Example:

```typescript
function reverseArray<T>(
  items: readonly T[]
): T[] {
  const result: T[] = [];

  for (let index = items.length - 1; index >= 0; index--) {
    result.push(items[index]);
  }

  return result;
}

console.log(reverseArray([42]));
// [42]
```

For a single-element array:

* The first and last index are both zero.
* Reversal should not change the value.
* No unnecessary index access should occur.

### 🖆 Duplicate Values

Duplicates can break algorithms that incorrectly assume every element is unique.

Example:

```typescript
function containsDuplicate(
  numbers: readonly number[]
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

console.log(containsDuplicate([1, 2, 2]));
// true
```

Test cases should include:

```typescript
containsDuplicate([]);
containsDuplicate([1]);
containsDuplicate([1, 1]);
containsDuplicate([1, 2, 3]);
containsDuplicate([1, 2, 1]);
```

### 🖆 All Values Identical

An array containing identical values is different from an array containing only one value.

Examples:

```typescript
[5, 5, 5, 5]
["a", "a", "a"]
[true, true, true]
```

These inputs are useful for testing:

* Sorting.
* Binary search.
* Frequency counting.
* Partitioning.
* Hash-based algorithms.
* Sliding windows.

For example, a quicksort implementation should handle many equal values without unnecessary recursive degradation when a three-way partition is appropriate.

### 🖆 Already Sorted and Reverse-Sorted Input

Sorting and searching algorithms should be tested with different input orders.

```typescript
const ascending = [1, 2, 3, 4, 5];
const descending = [5, 4, 3, 2, 1];
const mixed = [3, 1, 5, 2, 4];
```

These inputs can reveal:

* Worst-case partitioning.
* Incorrect sortedness assumptions.
* Unnecessary work.
* Incorrect boundary updates.
* Stability issues.

# 🗁 Numeric Edge Cases

### 🖆 Zero

Zero is a special value in many algorithms.

Examples:

* Empty sum.
* Zero-length window.
* Zero capacity.
* Zero distance.
* Zero denominator.
* Zero-valued array elements.
* Zero as a valid graph edge weight.

Consider division:

```typescript
function safeDivide(
  numerator: number,
  denominator: number
): number {
  if (denominator === 0) {
    throw new Error("Division by zero");
  }

  return numerator / denominator;
}
```

Zero must not be treated as equivalent to missing data.

### 🖆 Negative Numbers

Algorithms designed for positive values may fail when negative numbers are allowed.

For example, this sliding-window strategy is commonly used to find a contiguous subarray with a target sum:

* Expand the window when the sum is too small.
* Shrink the window when the sum is too large.

This reasoning is not generally valid when negative numbers are present because adding an element may decrease the sum.

For arbitrary positive and negative integers, a prefix-sum and hash-map approach works:

```typescript
function hasSubarrayWithSum(
  numbers: readonly number[],
  target: number
): boolean {
  const seen = new Set<number>([0]);

  let prefixSum = 0;

  for (const number of numbers) {
    prefixSum += number;

    if (seen.has(prefixSum - target)) {
      return true;
    }

    seen.add(prefixSum);
  }

  return false;
}
```

Complexity:

* Time: O(n) expected.
* Auxiliary space: O(n).

The function returns whether a non-empty contiguous subarray has the target sum.

### 🖆 Integer Boundaries

JavaScript's `number` type represents integers exactly only within the safe integer range.

```typescript
console.log(Number.MAX_SAFE_INTEGER);
// 9007199254740991

console.log(Number.MIN_SAFE_INTEGER);
// -9007199254740991
```

Values outside this range may not be represented exactly.

```typescript
console.log(9007199254740992 === 9007199254740993);
// true
```

For exact large integer arithmetic, use `bigint`.

```typescript
const largeValue = 9007199254740993n;

console.log(largeValue + 1n);
// 9007199254740994n
```

Do not mix Number and BigInt in arithmetic operations.

### 🖆 Floating-Point Precision

Floating-point arithmetic can produce unexpected rounding results.

```typescript
console.log(0.1 + 0.2);
// 0.30000000000000004
```

Avoid direct equality checks for arbitrary floating-point calculations.

A common comparison strategy uses a tolerance:

```typescript
function approximatelyEqual(
  first: number,
  second: number,
  epsilon = 1e-10
): boolean {
  return Math.abs(first - second) <= epsilon;
}
```

For values with different magnitudes, a combined absolute and relative tolerance may be more appropriate:

```typescript
function approximatelyEqualRelative(
  first: number,
  second: number,
  absoluteTolerance = 1e-12,
  relativeTolerance = 1e-9
): boolean {
  const difference = Math.abs(first - second);

  return difference <= Math.max(
    absoluteTolerance,
    relativeTolerance *
      Math.max(Math.abs(first), Math.abs(second))
  );
}
```

The tolerance must match the numerical requirements of the problem.

### 🖆 Division and Remainder

Division can introduce special cases:

* Zero denominator.
* Negative operands.
* Non-integer results.
* Rounding.
* Very large results.

JavaScript's remainder operator uses the sign of the dividend.

```typescript
console.log(7 % 3);
// 1

console.log(-7 % 3);
// -1
```

If a non-negative mathematical modulo is required:

```typescript
function modulo(
  value: number,
  divisor: number
): number {
  if (divisor <= 0) {
    throw new Error("Divisor must be positive");
  }

  return ((value % divisor) + divisor) % divisor;
}

console.log(modulo(-7, 3));
// 2
```

# 🗁 Index and Boundary Cases

### 🖆 First and Last Index

Array indices begin at zero.

For an array of length `n`:

\[
firstIndex=0
\]

\[
lastIndex=n-1
\]

The valid index range is:

\[
0\leq index<n
\]

An empty array has no valid index.

### 🖆 Off-by-One Errors

An off-by-one error occurs when a loop or boundary condition includes one extra position or excludes a required position.

Incorrect:

```typescript
for (let index = 0; index <= numbers.length; index++) {
  console.log(numbers[index]);
}
```

The final iteration accesses `numbers[numbers.length]`, which is outside the valid index range.

Correct:

```typescript
for (let index = 0; index < numbers.length; index++) {
  console.log(numbers[index]);
}
```

### 🖆 Inclusive and Exclusive Boundaries

Algorithm implementations commonly use two interval conventions.

Inclusive interval:

\[
[left,right]
\]

The interval includes both endpoints.

Half-open interval:

\[
[left,right)
\]

The interval includes `left` but excludes `right`.

Half-open intervals are particularly useful because their length is:

\[
right-left
\]

For example:

```typescript
const items = [10, 20, 30, 40, 50];

const left = 1;
const right = 4;

console.log(items.slice(left, right));
// [20, 30, 40]
```

The selected interval is `[1, 4)`.

Always document which interval convention an algorithm uses.

### 🖆 Empty Intervals

A half-open interval is empty when:

\[
left=right
\]

An inclusive interval is empty when:

\[
left>right
\]

These conditions appear frequently in:

* Binary search.
* Merge sort.
* Segment trees.
* Range queries.
* Sliding windows.
* String slicing.

### 🖆 Pointer Crossing

Two-pointer algorithms must handle the point where pointers meet or cross.

For example:

```typescript
function isPalindrome(text: string): boolean {
  let left = 0;
  let right = text.length - 1;

  while (left < right) {
    if (text[left] !== text[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}
```

The condition `left < right` prevents unnecessary comparison after the pointers meet.

For an empty or single-character string, the function correctly returns `true`.

This implementation compares UTF-16 code units and performs no case or punctuation normalization.

# 🗁 String Edge Cases

### 🖆 Empty Strings

An empty string has length zero.

```typescript
const text = "";

console.log(text.length);
// 0
```

String algorithms should explicitly define what happens with empty input.

Examples:

* An empty string is a palindrome under the usual definition.
* Searching for an empty pattern often returns index zero.
* The longest substring of an empty string has length zero.

### 🖆 Single-Character Strings

A one-character string is often a boundary condition for:

* Palindrome checking.
* String reversal.
* Substring extraction.
* Character counting.
* Pattern matching.

### 🖆 Unicode Characters

JavaScript string indexing uses UTF-16 code units.

A visible character may consist of:

* One UTF-16 code unit.
* A surrogate pair.
* Multiple Unicode code points.
* A base character combined with variation selectors or combining marks.

For example:

```typescript
const text = "😀";

console.log(text.length);
// 2

console.log(Array.from(text).length);
// 1
```

`Array.from` iterates Unicode code points, but it does not combine every multi-code-point grapheme into one user-perceived character.

For grapheme-aware processing:

```typescript
const segmenter = new Intl.Segmenter(
  "en",
  { granularity: "grapheme" }
);

const graphemes = Array.from(
  segmenter.segment("e\u0301"),
  (part) => part.segment
);

console.log(graphemes.length);
// 1
```

Choose the correct unit of text based on the problem:

* UTF-16 code units.
* Unicode code points.
* Grapheme clusters.

### 🖆 Case Sensitivity and Whitespace

String comparison may be affected by:

* Uppercase and lowercase letters.
* Leading and trailing whitespace.
* Repeated whitespace.
* Punctuation.
* Unicode normalization.

For example:

```typescript
console.log("Hello" === "hello");
// false

console.log("hello" === "hello ");
// false
```

Normalization should be applied only when the problem requires it.

# 🗁 Collection and Data Structure Edge Cases

### 🖆 Empty Stack and Queue

A stack or queue may be empty when a removal operation is requested.

The implementation must define whether it:

* Returns `undefined`.
* Returns a sentinel value.
* Throws an error.

The choice should be consistent with the data structure's API.

### 🖆 Duplicate Heap Values

A heap may contain duplicate priorities or values.

For a min-heap, the heap property permits equal parent and child values:

\[
parent\leq child
\]

Do not use strict comparisons when the heap invariant allows equality.

### 🖆 Hash Collisions

Different keys may produce the same hash value.

A correct hash table must resolve collisions rather than assuming every key has a unique hash.

Test cases should include:

* Several keys with the same hash.
* Repeated insertion of the same key.
* Removal of missing keys.
* Lookup after deletion.
* Resizing and rehashing.

### 🖆 Empty Trees

Tree algorithms should define behavior for a missing root.

Examples:

* Height of an empty tree may be defined as `-1` or `0`, depending on the convention.
* Traversal of an empty tree produces no values.
* Searching an empty tree returns no match.
* Counting nodes in an empty tree returns zero.

The height convention must be documented.

### 🖆 Skewed Trees

A binary tree can become completely unbalanced.

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

Recursive operations on a deeply skewed tree may use O(n) call-stack space.

For sufficiently deep trees, recursion may exceed the runtime's call-stack limit.

An iterative traversal using an explicit stack or queue can avoid relying on the JavaScript call stack.

# 🗁 Graph Edge Cases

### 🖆 Empty Graph

An empty graph contains no vertices and no edges.

Graph algorithms should define behavior for an absent starting vertex.

For example, a BFS implementation may return an empty result or reject a start vertex that does not exist.

### 🖆 Disconnected Graph

A graph may contain multiple connected components.

A traversal starting from one vertex will not automatically visit vertices in other components.

To visit every component, iterate over all vertices and start a traversal for each unvisited vertex.

### 🖆 Self-Loops

A self-loop is an edge from a vertex to itself.

```text
A -> A
```

Graph algorithms should determine whether self-loops are allowed and how they affect:

* Degree counts.
* Cycle detection.
* Shortest paths.
* Topological sorting.
* Connectivity.

### 🖆 Parallel Edges

A graph may contain multiple edges connecting the same pair of vertices.

For multigraphs, algorithms must account for duplicate edges.

For simple graphs, duplicate insertion should usually be prevented.

### 🖆 Negative Edge Weights

Dijkstra's algorithm requires non-negative edge weights.

A negative edge can invalidate its greedy finalization rule.

When negative weights are allowed, consider algorithms such as Bellman-Ford, subject to the problem's requirements and negative-cycle behavior.

### 🖆 Cycles

Graph algorithms must account for cycles.

Examples:

* DFS cycle detection.
* Topological sorting.
* Shortest-path algorithms.
* Connected component analysis.

A recursive DFS that does not track visited vertices can repeatedly traverse a cycle.

# 🗁 Recursion and Backtracking Edge Cases

### 🖆 Base Cases

A recursive function must have a valid stopping condition.

Incorrect:

```typescript
function countdown(value: number): void {
  console.log(value);
  countdown(value - 1);
}
```

This function never reaches a base case.

Correct:

```typescript
function countdown(value: number): void {
  if (value <= 0) {
    return;
  }

  console.log(value);
  countdown(value - 1);
}
```

### 🖆 Deep Recursion

Even a logically correct recursive algorithm can fail if its recursion depth exceeds the runtime's call-stack capacity.

Examples include:

* Deep tree traversal.
* Large recursive DFS.
* Recursive factorial.
* Backtracking over large state spaces.

Consider an iterative alternative when recursion depth can grow substantially.

### 🖆 Empty Recursive Input

Recursive algorithms should define their behavior for empty input.

For example, generating subsets of an empty collection should produce one subset: the empty subset.

```typescript
function subsets<T>(items: readonly T[]): T[][] {
  const results: T[][] = [];

  function backtrack(
    index: number,
    current: T[]
  ): void {
    if (index === items.length) {
      results.push([...current]);
      return;
    }

    backtrack(index + 1, current);

    current.push(items[index]);
    backtrack(index + 1, current);
    current.pop();
  }

  backtrack(0, []);

  return results;
}

console.log(subsets([]));
// [[]]
```

### 🖆 Backtracking State Restoration

Backtracking algorithms often modify shared state.

Every modification must be undone before exploring another branch.

The invariant is that the current state represents exactly the choices made along the current recursion path.

A missing restoration step can cause one branch to contaminate another.

# 🗁 Complexity-Related Edge Cases

### 🖆 Maximum Input Size

An algorithm may be correct for small inputs but impractical for large ones.

Consider:

\[
O(n^2)
\]

For `n = 10,000`, the algorithm may perform roughly 100 million pairwise operations.

Always evaluate complexity against the expected input constraints.

### 🖆 Memory Limits

An algorithm may require more memory than the environment can provide.

Examples:

* Generating all subsets.
* Storing a full DP table.
* Building large adjacency matrices.
* Recursively exploring deep search trees.
* Copying large arrays repeatedly.

Consider whether the problem permits:

* In-place operations.
* Rolling arrays.
* Iterative traversal.
* Sparse representations.
* Streaming processing.

### 🖆 Integer Overflow and Underflow

JavaScript Number arithmetic does not behave like fixed-width signed integer arithmetic in languages such as C or Java.

However, exact integer precision is limited to the safe integer range.

For example, summing many large integers can produce an inexact result even when no explicit overflow occurs.

Use `bigint` when exact integer arithmetic exceeds the safe range.

For fixed-width typed arrays, also understand the conversion and wrapping behavior of the specific array type.

### 🖆 Exponential State Spaces

Some algorithms have exponential complexity.

Examples:

* Generating all subsets: O(2ⁿ) outputs.
* Permutations: O(n!) outputs.
* Bitmask DP: commonly O(n × 2ⁿ).

The maximum supported input size must be chosen according to the time and memory constraints.

# 🗁 Edge Case Testing

### 🖆 Build a Test Matrix

A test matrix groups cases according to the property being tested.

For an array algorithm:

| Category | Example |
|---|---|
| Empty | `[]` |
| Single element | `[5]` |
| Two elements | `[1, 2]` |
| Already sorted | `[1, 2, 3, 4]` |
| Reverse sorted | `[4, 3, 2, 1]` |
| All duplicates | `[2, 2, 2]` |
| Negative values | `[-5, -2, -8]` |
| Mixed values | `[-2, 0, 5, -1]` |
| Large values | Values near supported limits |

Not every case applies to every algorithm. Select cases based on the input contract.

### 🖆 Unit Testing With Vitest

A test suite should include ordinary cases and boundary cases.

```typescript
import { describe, expect, it } from "vitest";

function binarySearch(
  numbers: readonly number[],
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

describe("binarySearch", () => {
  it("finds an element in the middle", () => {
    expect(binarySearch([1, 3, 5, 7, 9], 5)).toBe(2);
  });

  it("finds the first element", () => {
    expect(binarySearch([1, 3, 5], 1)).toBe(0);
  });

  it("finds the last element", () => {
    expect(binarySearch([1, 3, 5], 5)).toBe(2);
  });

  it("handles an empty array", () => {
    expect(binarySearch([], 5)).toBe(-1);
  });

  it("handles a single-element array", () => {
    expect(binarySearch([5], 5)).toBe(0);
  });

  it("returns -1 when the target is missing", () => {
    expect(binarySearch([1, 3, 5], 4)).toBe(-1);
  });

  it("handles duplicate values", () => {
    expect(binarySearch([1, 2, 2, 2, 3], 2)).toBeGreaterThanOrEqual(1);
  });
});
```

For duplicate values, this binary search may return any matching index. The test should not require the first occurrence unless the algorithm explicitly implements that behavior.

### 🖆 Boundary Value Analysis

Boundary Value Analysis focuses on values at and around important limits.

For a function accepting an integer from `1` through `100`, useful tests include:

```text
0
1
2
99
100
101
```

These values test:

* Just below the minimum.
* Minimum.
* Just above the minimum.
* Just below the maximum.
* Maximum.
* Just above the maximum.

Boundary testing is especially useful for validating ranges, capacities, indices, and numerical constraints.

### 🖆 Equivalence Partitioning

Equivalence Partitioning divides input values into groups expected to behave similarly.

For a positive integer validator:

* Valid positive integers.
* Zero.
* Negative integers.
* Fractional numbers.
* Non-finite numbers.
* Non-numeric values.

Testing representative values from each group can reduce redundant test cases while preserving meaningful coverage.

### 🖆 Property-Based Testing

Property-based testing checks general properties over many generated inputs instead of relying only on manually selected examples.

For a sorting algorithm, useful properties include:

1. Output length equals input length.
2. Output is sorted.
3. Output contains exactly the same elements as the input.

Example using Vitest and fast-check:

```typescript
import { describe, expect, it } from "vitest";
import fc from "fast-check";

function sortNumbers(numbers: readonly number[]): number[] {
  return [...numbers].sort((a, b) => a - b);
}

describe("sortNumbers properties", () => {
  it("produces a sorted permutation", () => {
    fc.assert(
      fc.property(
        fc.array(fc.integer()),
        (input) => {
          const output = sortNumbers(input);

          expect(output).toHaveLength(input.length);

          for (let index = 1; index < output.length; index++) {
            expect(output[index - 1]).toBeLessThanOrEqual(
              output[index]
            );
          }

          expect([...output].sort((a, b) => a - b)).toEqual(
            [...input].sort((a, b) => a - b)
          );
        }
      )
    );
  });
});
```

Property-based testing is particularly valuable when the number of possible inputs is too large to enumerate manually.

# 🗁 Edge Cases in Algorithm Design

### 🖆 Define the Input Contract

Before implementing an algorithm, document:

* Allowed input types.
* Minimum and maximum sizes.
* Whether duplicates are allowed.
* Whether negative values are allowed.
* Whether input is sorted.
* Whether values may be missing.
* Whether mutation is allowed.
* What should happen when input is invalid.

A clear contract makes edge-case behavior explicit.

### 🖆 Choose a Consistent Error Strategy

An algorithm should not handle similar invalid inputs inconsistently.

Possible strategies include:

* Returning a defined sentinel value.
* Returning a discriminated result type.
* Throwing a descriptive exception.
* Using a precondition that callers must satisfy.

For example:

```typescript
type SearchResult =
  | { found: true; index: number }
  | { found: false };

function findValue(
  numbers: readonly number[],
  target: number
): SearchResult {
  const index = numbers.indexOf(target);

  if (index === -1) {
    return { found: false };
  }

  return {
    found: true,
    index
  };
}
```

This avoids confusing a missing result with a valid numeric index.

### 🖆 Avoid Unnecessary Special Cases

Not every edge case requires a separate branch.

A well-designed algorithm may naturally handle several boundary conditions.

For example, a loop over an empty array may perform zero iterations and correctly return an initialized result.

Prefer simple logic when it remains correct and clear.

However, do not remove validation merely to reduce the number of branches.

### 🖆 Make Boundary Assumptions Explicit

If an algorithm depends on a property such as sorted input or positive weights, document it.

An algorithm should not silently rely on assumptions that callers cannot see.

# 🗁 Practical Edge Case Checklist

### 🖆 Input Validation

* [ ] Empty input.
* [ ] Single-element input.
* [ ] Minimum valid input.
* [ ] Maximum valid input.
* [ ] Invalid input.
* [ ] Duplicate values.
* [ ] Missing values.
* [ ] Negative values.
* [ ] Zero values.
* [ ] Extremely large values.

### 🖆 Algorithm Boundaries

* [ ] First index.
* [ ] Last index.
* [ ] Empty interval.
* [ ] Single-element interval.
* [ ] Pointer equality.
* [ ] Pointer crossing.
* [ ] Loop executes zero times.
* [ ] Loop executes exactly once.
* [ ] Recursive base case.
* [ ] Maximum recursion depth.

### 🖆 Data Structure Boundaries

* [ ] Empty stack or queue.
* [ ] One-element stack or queue.
* [ ] Duplicate heap values.
* [ ] Hash collisions.
* [ ] Empty tree.
* [ ] Skewed tree.
* [ ] Disconnected graph.
* [ ] Self-loop.
* [ ] Parallel edges.
* [ ] Missing graph vertex.

### 🖆 Numerical and Performance Boundaries

* [ ] Integer precision limits.
* [ ] Floating-point precision.
* [ ] Division by zero.
* [ ] Negative modulo behavior.
* [ ] Arithmetic overflow risks.
* [ ] Maximum expected input size.
* [ ] Memory consumption.
* [ ] Exponential growth.
* [ ] Time complexity under worst-case input.

# 🗁 Summary

Edge cases are boundary conditions that can expose errors in otherwise correct-looking algorithms.

Important categories include:

* Empty and single-element inputs.
* Duplicates and repeated values.
* Negative numbers and zero.
* Numeric precision limits.
* Index and interval boundaries.
* Empty data structures.
* Disconnected graphs and cycles.
* Recursive base cases and deep recursion.
* Maximum input sizes and memory limits.

A disciplined edge-case strategy begins with a clear input contract, identifies boundary conditions, selects appropriate error behavior, and validates the implementation with unit tests, boundary tests, and property-based testing.

Handling edge cases systematically improves algorithm correctness, robustness, and maintainability.
