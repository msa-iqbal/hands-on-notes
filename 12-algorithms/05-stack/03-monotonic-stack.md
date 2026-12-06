# Monotonic Stack

A **monotonic stack** is a stack-based data structure that maintains its elements in a specific sorted order.

Unlike a conventional stack, which only follows the Last In, First Out (LIFO) principle, a monotonic stack also enforces an ordering condition between its elements.

It is commonly used to solve problems involving:

* Next greater element.
* Next smaller element.
* Previous greater element.
* Previous smaller element.
* Stock span.
* Largest rectangle in a histogram.
* Trapping rainwater.

Monotonic stacks are particularly useful when a problem requires finding the nearest element that satisfies a comparison condition.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What a monotonic stack is.
* The difference between increasing and decreasing stacks.
* How to maintain monotonic order.
* How to solve next greater and next smaller element problems.
* How to solve previous greater and previous smaller element problems.
* How to analyze monotonic stack complexity.
* How to recognize problems that benefit from this technique.

# 🗁 Understanding Monotonic Order

A monotonic stack maintains elements in either non-decreasing or non-increasing order.

There are two primary types:

* Monotonic increasing stack.
* Monotonic decreasing stack.

### 🖆 Monotonic Increasing Stack

A monotonic increasing stack maintains elements in non-decreasing order from bottom to top.

Example:

```text
Bottom                 Top
  |                     |
  v                     v
+----+----+----+----+
|  2 |  4 |  6 |  9 |
+----+----+----+----+
```

The values satisfy:

\[
2 \leq 4 \leq 6 \leq 9
\]

When a new value is inserted, larger elements at the top are removed until the ordering condition is satisfied.

Example: Insert `5`.

```text
Before:
Bottom             Top
+----+----+----+----+
|  2 |  4 |  6 |  9 |
+----+----+----+----+

Remove 9 and 6.

After:
Bottom       Top
+----+----+----+
|  2 |  4 |  5 |
+----+----+----+
```

### 🖆 Monotonic Decreasing Stack

A monotonic decreasing stack maintains elements in non-increasing order from bottom to top.

Example:

```text
Bottom                 Top
  |                     |
  v                     v
+----+----+----+----+
|  9 |  7 |  5 |  2 |
+----+----+----+----+
```

The values satisfy:

\[
9 \geq 7 \geq 5 \geq 2
\]

When a smaller value is inserted, larger elements at the top are removed until the ordering condition is satisfied.

Example: Insert `6`.

```text
Before:
Bottom             Top
+----+----+----+----+
|  9 |  7 |  5 |  2 |
+----+----+----+----+

Remove 2.

After:
Bottom             Top
+----+----+----+----+
|  9 |  7 |  5 |  6 |
+----+----+----+----+
```

The stack above would not be decreasing because `5 < 6`. Therefore, to insert `6` correctly into a decreasing stack, remove values smaller than `6`, not larger values.

Correct result:

```text
Bottom       Top
+----+----+----+
|  9 |  7 |  6 |
+----+----+----+
```

# 🗁 How a Monotonic Stack Works

A monotonic stack uses three basic operations:

* Inspect the top element.
* Remove elements that violate the ordering condition.
* Insert the current element.

The removal condition depends on the problem being solved.

### 🖆 Maintaining Increasing Order

To maintain non-decreasing order, remove elements that are greater than the current value.

```typescript
while (
  stack.length > 0 &&
  stack[stack.length - 1] > current
) {
  stack.pop();
}

stack.push(current);
```

For example, consider:

```text
Input: [3, 1, 4, 2]
```

Processing each element:

| Current | Removed | Stack |
|---:|---|---|
| 3 | None | [3] |
| 1 | 3 | [1] |
| 4 | None | [1, 4] |
| 2 | 4 | [1, 2] |

Final stack:

```text
Bottom     Top
+----+----+
|  1 |  2 |
+----+----+
```

### 🖆 Maintaining Decreasing Order

To maintain non-increasing order, remove elements that are smaller than the current value.

```typescript
while (
  stack.length > 0 &&
  stack[stack.length - 1] < current
) {
  stack.pop();
}

stack.push(current);
```

For example:

```text
Input: [3, 1, 4, 2]
```

Processing each element:

| Current | Removed | Stack |
|---:|---|---|
| 3 | None | [3] |
| 1 | None | [3, 1] |
| 4 | 1, 3 | [4] |
| 2 | None | [4, 2] |

Final stack:

```text
Bottom     Top
+----+----+
|  4 |  2 |
+----+----+
```

# 🗁 Next Greater Element

The **Next Greater Element (NGE)** problem asks us to find the first element to the right of each element that is strictly greater than it.

If no greater element exists, the answer is `-1`.

Example:

```text
Input:
[4, 5, 2, 10, 8]

Output:
[5, 10, 10, -1, -1]
```

Explanation:

| Element | Next Greater Element |
|---:|---:|
| 4 | 5 |
| 5 | 10 |
| 2 | 10 |
| 10 | -1 |
| 8 | -1 |

### 🖆 Brute Force Approach

For every element, scan the remaining elements until a greater value is found.

```typescript
function nextGreaterBruteForce(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);

  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[j] > numbers[i]) {
        result[i] = numbers[j];
        break;
      }
    }
  }

  return result;
}
```

Complexity:

* Time: O(n²)
* Space: O(n) for the result array.

### 🖆 Optimized Monotonic Stack Approach

Process the array from right to left.

Maintain a decreasing stack of candidate values.

For each element:

* Remove stack elements that are less than or equal to the current value.
* The remaining top element is the next greater element.
* If the stack is empty, the answer is `-1`.
* Push the current value onto the stack.

```typescript
function nextGreaterElement(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = numbers.length - 1; i >= 0; i--) {
    const current = numbers[i];

    while (
      stack.length > 0 &&
      stack[stack.length - 1] <= current
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(current);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  nextGreaterElement([4, 5, 2, 10, 8])
);

// [5, 10, 10, -1, -1]
```

### 🖆 Step-by-Step Execution

Input:

```text
[4, 5, 2, 10, 8]
```

Processing from right to left:

| Current | Stack Before | Removed | Answer | Stack After |
|---:|---|---|---:|---|
| 8 | [] | None | -1 | [8] |
| 10 | [8] | 8 | -1 | [10] |
| 2 | [10] | None | 10 | [10, 2] |
| 5 | [10, 2] | 2 | 10 | [10, 5] |
| 4 | [10, 5] | None | 5 | [10, 5, 4] |

Final result:

```text
[5, 10, 10, -1, -1]
```

### 🖆 Complexity Analysis

Each element is pushed onto the stack once and removed at most once.

* Time: O(n)
* Auxiliary space: O(n)
* Result space: O(n)

# 🗁 Next Smaller Element

The **Next Smaller Element (NSE)** problem asks us to find the first element to the right that is strictly smaller than the current element.

If no smaller element exists, return `-1`.

Example:

```text
Input:
[4, 8, 2, 5, 3]

Output:
[2, 2, -1, 3, -1]
```

### 🖆 Monotonic Stack Approach

Process the array from right to left.

Maintain an increasing stack of candidate values.

For every element:

* Remove elements greater than or equal to the current value.
* The remaining top element is the next smaller element.
* If the stack is empty, use `-1`.
* Push the current element.

```typescript
function nextSmallerElement(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = numbers.length - 1; i >= 0; i--) {
    const current = numbers[i];

    while (
      stack.length > 0 &&
      stack[stack.length - 1] >= current
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(current);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  nextSmallerElement([4, 8, 2, 5, 3])
);

// [2, 2, -1, 3, -1]
```

Complexity:

* Time: O(n)
* Auxiliary space: O(n)
* Result space: O(n)

# 🗁 Previous Greater Element

The **Previous Greater Element (PGE)** problem asks us to find the nearest element to the left that is strictly greater than the current element.

If no greater element exists to the left, return `-1`.

Example:

```text
Input:
[4, 5, 2, 10, 8]

Output:
[-1, -1, 5, -1, 10]
```

### 🖆 Monotonic Stack Approach

Process the array from left to right.

Maintain a decreasing stack of candidate values.

For each element:

* Remove stack elements that are less than or equal to the current value.
* The remaining top element is the previous greater element.
* If the stack is empty, return `-1`.
* Push the current element.

```typescript
function previousGreaterElement(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = 0; i < numbers.length; i++) {
    const current = numbers[i];

    while (
      stack.length > 0 &&
      stack[stack.length - 1] <= current
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(current);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  previousGreaterElement([4, 5, 2, 10, 8])
);

// [-1, -1, 5, -1, 10]
```

Complexity:

* Time: O(n)
* Auxiliary space: O(n)
* Result space: O(n)

# 🗁 Previous Smaller Element

The **Previous Smaller Element (PSE)** problem asks us to find the nearest element to the left that is strictly smaller than the current element.

If no smaller element exists, return `-1`.

Example:

```text
Input:
[4, 8, 2, 5, 3]

Output:
[-1, 4, -1, 2, 2]
```

### 🖆 Monotonic Stack Approach

Process the array from left to right.

Maintain an increasing stack of candidate values.

For each element:

* Remove stack elements greater than or equal to the current value.
* The remaining top element is the previous smaller element.
* If the stack is empty, return `-1`.
* Push the current element.

```typescript
function previousSmallerElement(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = 0; i < numbers.length; i++) {
    const current = numbers[i];

    while (
      stack.length > 0 &&
      stack[stack.length - 1] >= current
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(current);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  previousSmallerElement([4, 8, 2, 5, 3])
);

// [-1, 4, -1, 2, 2]
```

Complexity:

* Time: O(n)
* Auxiliary space: O(n)
* Result space: O(n)

# 🗁 Index-Based Monotonic Stacks

Sometimes storing only values is insufficient.

Many problems require:

* The position of the next greater or smaller element.
* The distance between two elements.
* The width of a range.
* Access to the original array after processing.

In these situations, store array indices instead of values.

### 🖆 Next Greater Element Indices

```typescript
function nextGreaterIndices(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = numbers.length - 1; i >= 0; i--) {
    while (
      stack.length > 0 &&
      numbers[stack[stack.length - 1]] <= numbers[i]
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(i);
  }

  return result;
}
```

Usage:

```typescript
const numbers = [4, 5, 2, 10, 8];

const indices = nextGreaterIndices(numbers);

console.log(indices);
// [1, 3, 3, -1, -1]
```

The returned values are indices, not the actual next greater elements.

To obtain the values:

```typescript
const values = indices.map(index =>
  index === -1 ? -1 : numbers[index]
);

console.log(values);
// [5, 10, 10, -1, -1]
```

### 🖆 Why Store Indices?

Suppose we need the distance to the next greater element.

Instead of storing only the greater value, we need its position.

```typescript
function distanceToNextGreater(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = numbers.length - 1; i >= 0; i--) {
    while (
      stack.length > 0 &&
      numbers[stack[stack.length - 1]] <= numbers[i]
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1] - i;
    }

    stack.push(i);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  distanceToNextGreater([4, 5, 2, 10, 8])
);

// [1, 2, 1, -1, -1]
```

# 🗁 Stock Span Problem

The stock span problem calculates, for each day, the number of consecutive previous days whose stock prices were less than or equal to the current day's price.

The current day is included in the span.

Example:

```text
Prices:
[100, 80, 60, 70, 60, 75, 85]

Spans:
[1,   1,  1,  2,  1,  4,  6]
```

### 🖆 Monotonic Stack Approach

Maintain a decreasing stack of indices.

For every day:

* Remove indices whose prices are less than or equal to the current price.
* If the stack is empty, the span extends to the beginning.
* Otherwise, the previous greater price determines the span boundary.
* Push the current index.

```typescript
function calculateStockSpan(
  prices: number[]
): number[] {
  const spans = new Array<number>(prices.length);
  const stack: number[] = [];

  for (let i = 0; i < prices.length; i++) {
    while (
      stack.length > 0 &&
      prices[stack[stack.length - 1]] <= prices[i]
    ) {
      stack.pop();
    }

    spans[i] =
      stack.length === 0
        ? i + 1
        : i - stack[stack.length - 1];

    stack.push(i);
  }

  return spans;
}
```

Usage:

```typescript
console.log(
  calculateStockSpan([100, 80, 60, 70, 60, 75, 85])
);

// [1, 1, 1, 2, 1, 4, 6]
```

Complexity:

* Time: O(n)
* Auxiliary space: O(n)
* Result space: O(n)

# 🗁 Largest Rectangle in a Histogram

The largest rectangle in a histogram problem asks us to find the maximum rectangular area that can be formed using consecutive histogram bars.

Each bar has a width of one.

Example:

```text
Heights:
[2, 1, 5, 6, 2, 3]
```

The maximum rectangle has height `5`, width `2`, and area:

\[
5 \times 2 = 10
\]

### 🖆 Monotonic Stack Approach

Maintain an increasing stack of bar indices.

When a shorter bar is encountered, previously stored taller bars can no longer extend beyond the current position.

For every popped bar:

* Its height determines the rectangle height.
* The current index determines the right boundary.
* The new stack top determines the left boundary.

The rectangle width is:

\[
\text{width} = i - \text{leftBoundary} - 1
\]

If the stack becomes empty, the left boundary is `-1`.

### 🖆 Implementation

```typescript
function largestRectangleArea(
  heights: number[]
): number {
  const stack: number[] = [];
  let maxArea = 0;

  for (let i = 0; i <= heights.length; i++) {
    const currentHeight =
      i === heights.length ? 0 : heights[i];

    while (
      stack.length > 0 &&
      heights[stack[stack.length - 1]] > currentHeight
    ) {
      const height = heights[stack.pop()!];

      const leftBoundary =
        stack.length === 0
          ? -1
          : stack[stack.length - 1];

      const width = i - leftBoundary - 1;
      const area = height * width;

      maxArea = Math.max(maxArea, area);
    }

    if (i < heights.length) {
      stack.push(i);
    }
  }

  return maxArea;
}
```

Usage:

```typescript
console.log(
  largestRectangleArea([2, 1, 5, 6, 2, 3])
);

// 10
```

The extra iteration at the end uses a height of zero to force the remaining bars to be processed.

Complexity:

* Time: O(n)
* Auxiliary space: O(n)

# 🗁 Common Monotonic Stack Patterns

The following table summarizes the direction, traversal, and removal conditions for common nearest-element problems.

| Problem | Traversal | Removal Condition | Stack Order |
|---|---|---|---|
| Next greater | Right to left | Top `<=` current | Decreasing |
| Next smaller | Right to left | Top `>=` current | Increasing |
| Previous greater | Left to right | Top `<=` current | Decreasing |
| Previous smaller | Left to right | Top `>=` current | Increasing |

These conditions find strictly greater or strictly smaller elements.

For non-strict comparisons, the removal conditions must be adjusted.

### 🖆 Handling Duplicate Values

Consider:

```text
Input:
[2, 2, 3]
```

For the next greater element problem, the next greater value for the first `2` is `3`, not the second `2`.

Therefore, equal values must be removed from the candidate stack:

```typescript
stack[stack.length - 1] <= current
```

For problems involving greater-than-or-equal comparisons, equality must be handled differently.

Always distinguish between:

* Strictly greater: `>`
* Greater than or equal: `>=`
* Strictly smaller: `<`
* Smaller than or equal: `<=`

A small comparison change can produce a different result when duplicate values exist.

# 🗁 Complexity Analysis

A monotonic stack often achieves linear time complexity even though it contains a nested `while` loop.

Consider this pattern:

```typescript
for (const value of numbers) {
  while (
    stack.length > 0 &&
    stack[stack.length - 1] > value
  ) {
    stack.pop();
  }

  stack.push(value);
}
```

At first glance, the nested loop may appear to produce O(n²) complexity.

However, every element:

* Is pushed exactly once.
* Can be popped at most once.

Therefore, the total number of stack operations is bounded by a constant multiple of n.

### 🖆 Amortized Complexity

| Operation | Maximum Total Operations |
|---|---:|
| Push | n |
| Pop | n |
| Top inspection | O(n) |
| Total | O(n) |

Consequently:

\[
T(n) = O(n)
\]

Auxiliary space:

\[
S(n) = O(n)
\]

The result array, when present, also requires O(n) space.

# 🗁 Common Mistakes

### 🖆 Using the Wrong Stack Order

An increasing stack is not interchangeable with a decreasing stack.

Choose the ordering based on whether the problem searches for greater or smaller elements.

### 🖆 Traversing in the Wrong Direction

Next-element problems commonly process from right to left.

Previous-element problems commonly process from left to right.

### 🖆 Ignoring Duplicate Values

Incorrect equality handling can return an equal element when the problem requires a strictly greater or smaller element.

### 🖆 Storing Values Instead of Indices

When distance, position, or width is required, store indices so the original array positions remain available.

### 🖆 Assuming Nested Loops Mean Quadratic Complexity

A nested `while` loop does not automatically imply O(n²).

Use aggregate operation counting to determine the actual complexity.

### 🖆 Forgetting Empty-Stack Conditions

Always check whether the stack contains an element before accessing its top.

### 🖆 Incorrect Histogram Boundaries

When calculating histogram areas, remember that the width is:

\[
i - \text{leftBoundary} - 1
\]

The popped bar itself is excluded from the boundary indices.

# 🗁 Practice Problems

Work through these problems to strengthen your understanding of monotonic stacks.

### 🖆 Beginner

* Next Greater Element.
* Next Smaller Element.
* Previous Greater Element.
* Previous Smaller Element.
* Daily Temperatures.

### 🖆 Intermediate

* Stock Span Problem.
* Online Stock Span.
* Next Greater Element II.
* Sum of Subarray Minimums.
* Sum of Subarray Ranges.

### 🖆 Advanced

* Largest Rectangle in a Histogram.
* Maximal Rectangle.
* Trapping Rainwater.
* Remove K Digits.
* Maximum Width Ramp.

# 🗁 Summary

A monotonic stack maintains a sorted order while processing elements.

Key takeaways:

* An increasing stack maintains non-decreasing values.
* A decreasing stack maintains non-increasing values.
* Next-element problems usually process from right to left.
* Previous-element problems usually process from left to right.
* Indices are useful when position or distance matters.
* Every element is pushed and popped at most once in the standard pattern.
* Most nearest-greater and nearest-smaller problems can be solved in O(n) time.
* Correct comparison operators are essential when duplicate values exist.

Monotonic stacks are an important optimization technique for array problems that involve nearest greater or smaller elements. They provide an efficient alternative to repeated nested searches.
