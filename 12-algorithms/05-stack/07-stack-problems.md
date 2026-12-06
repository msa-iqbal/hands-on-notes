# Stack Problems

Stack problems are common in data structures, algorithm interviews, and real-world software development.

They test the ability to manage ordered operations, maintain state, process nested structures, and solve problems using Last-In, First-Out (LIFO) behavior.

This document covers practical stack problems, their solutions in TypeScript, and their time and space complexity.

### 🖆 Learning Objectives

By the end of this document, you should understand how to:

* Recognize problems that can be solved using stacks.
* Validate balanced parentheses.
* Evaluate postfix expressions.
* Implement a minimum stack.
* Find the next greater element.
* Solve daily temperature problems.
* Simplify file-system paths.
* Calculate stock spans.
* Solve histogram problems.
* Analyze stack-based algorithms.

# 🗁 Valid Parentheses

Given a string containing the characters `(`, `)`, `{`, `}`, `[` and `]`, determine whether the brackets are balanced.

A string is valid when:

* Every opening bracket has a matching closing bracket.
* Brackets are closed in the correct order.
* Every closing bracket matches the most recent unmatched opening bracket.

### 🖆 Examples

```text
Input: "()"
Output: true

Input: "()[]{}"
Output: true

Input: "(]"
Output: false

Input: "([{}])"
Output: true

Input: "((("
Output: false
```

### 🖆 TypeScript Solution

```typescript
function isValidParentheses(input: string): boolean {
  const stack: string[] = [];

  const matching: Record<string, string> = {
    ")": "(",
    "]": "[",
    "}": "{"
  };

  for (const character of input) {
    if (
      character === "(" ||
      character === "[" ||
      character === "{"
    ) {
      stack.push(character);
      continue;
    }

    const expectedOpening = matching[character];

    if (expectedOpening !== undefined) {
      if (stack.pop() !== expectedOpening) {
        return false;
      }
    }
  }

  return stack.length === 0;
}
```

Usage:

```typescript
console.log(isValidParentheses("({[]})"));
// true

console.log(isValidParentheses("([)]"));
// false
```

### 🖆 Complexity Analysis

Let \(n\) be the length of the input string.

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Each character is processed once, and opening brackets may be stored in the stack.

# 🗁 Min Stack

A Min Stack is a stack that supports retrieving the minimum element in constant time.

It provides four operations:

* `push(value)`: Insert an element.
* `pop()`: Remove the top element.
* `top()`: Return the top element.
* `getMin()`: Return the minimum element.

All operations should run in O(1) time.

### 🖆 TypeScript Solution

Maintain two stacks:

* The main stack stores all values.
* The minimum stack stores the minimum value at each relevant point.

```typescript
class MinStack {
  private values: number[] = [];
  private minimums: number[] = [];

  push(value: number): void {
    this.values.push(value);

    const currentMinimum = this.minimums.at(-1);

    if (
      currentMinimum === undefined ||
      value <= currentMinimum
    ) {
      this.minimums.push(value);
    }
  }

  pop(): number | undefined {
    const value = this.values.pop();

    if (value === undefined) {
      return undefined;
    }

    if (value === this.minimums.at(-1)) {
      this.minimums.pop();
    }

    return value;
  }

  top(): number | undefined {
    return this.values.at(-1);
  }

  getMin(): number | undefined {
    return this.minimums.at(-1);
  }
}
```

Usage:

```typescript
const stack = new MinStack();

stack.push(5);
stack.push(3);
stack.push(7);
stack.push(2);

console.log(stack.getMin());
// 2

stack.pop();

console.log(stack.getMin());
// 3
```

The minimum stack uses `<=` rather than `<` when inserting a minimum. This correctly handles duplicate minimum values.

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Top | O(1) |
| Get minimum | O(1) |

Auxiliary space complexity: O(n).

# 🗁 Next Greater Element

Given an array of integers, find the next greater element for every element.

The next greater element is the first element to the right that is strictly greater than the current element.

If no greater element exists, return `-1`.

### 🖆 Example

```text
Input:
[4, 5, 2, 10, 8]

Output:
[5, 10, 10, -1, -1]
```

Explanation:

* The next greater element of `4` is `5`.
* The next greater element of `5` is `10`.
* The next greater element of `2` is `10`.
* No element is greater than `10`.
* No element is greater than `8`.

### 🖆 Brute Force Solution

```typescript
function nextGreaterBruteForce(
  numbers: number[]
): number[] {
  const result: number[] = [];

  for (let i = 0; i < numbers.length; i++) {
    let nextGreater = -1;

    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[j] > numbers[i]) {
        nextGreater = numbers[j];
        break;
      }
    }

    result.push(nextGreater);
  }

  return result;
}
```

Time complexity: O(n²).

### 🖆 Monotonic Stack Solution

A monotonic decreasing stack maintains candidate elements in decreasing order.

Process the array from right to left:

1. Remove elements that are less than or equal to the current element.
2. The remaining top element is the next greater element.
3. Push the current element onto the stack.

```typescript
function nextGreaterElements(
  numbers: number[]
): number[] {
  const result = new Array<number>(numbers.length).fill(-1);
  const stack: number[] = [];

  for (let i = numbers.length - 1; i >= 0; i--) {
    while (
      stack.length > 0 &&
      stack[stack.length - 1] <= numbers[i]
    ) {
      stack.pop();
    }

    if (stack.length > 0) {
      result[i] = stack[stack.length - 1];
    }

    stack.push(numbers[i]);
  }

  return result;
}
```

Usage:

```typescript
console.log(
  nextGreaterElements([4, 5, 2, 10, 8])
);

// [5, 10, 10, -1, -1]
```

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Every element is pushed once and popped at most once.

# 🗁 Daily Temperatures

Given an array representing daily temperatures, return an array where each position contains the number of days until a warmer temperature.

If no warmer day exists, return `0`.

### 🖆 Example

```text
Input:
[73, 74, 75, 71, 69, 72, 76, 73]

Output:
[1, 1, 4, 2, 1, 1, 0, 0]
```

Explanation:

* After `73`, a warmer temperature occurs after one day.
* After `75`, a warmer temperature occurs after four days.
* The final temperature has no warmer future day.

### 🖆 TypeScript Solution

```typescript
function dailyTemperatures(
  temperatures: number[]
): number[] {
  const result = new Array<number>(
    temperatures.length
  ).fill(0);

  const stack: number[] = [];

  for (let i = 0; i < temperatures.length; i++) {
    while (
      stack.length > 0 &&
      temperatures[i] > temperatures[stack[stack.length - 1]]
    ) {
      const previousIndex = stack.pop()!;

      result[previousIndex] = i - previousIndex;
    }

    stack.push(i);
  }

  return result;
}
```

The stack stores indices rather than temperatures because the algorithm needs to calculate the distance between days.

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Each index enters and leaves the stack at most once.

# 🗁 Evaluate Reverse Polish Notation

Reverse Polish Notation (RPN), also called postfix notation, places operators after their operands.

For example:

```text
Infix:
(2 + 3) * 4

Postfix:
2 3 + 4 *
```

Evaluate the expression using a stack.

### 🖆 Evaluation Rules

* Push numeric operands onto the stack.
* When an operator appears, pop the required operands.
* Apply the operator in the correct order.
* Push the result back onto the stack.
* At the end, exactly one value should remain.

### 🖆 TypeScript Solution

```typescript
function evaluatePostfix(tokens: string[]): number {
  const stack: number[] = [];

  const operators = new Set(["+", "-", "*", "/"]);

  for (const token of tokens) {
    if (!operators.has(token)) {
      const value = Number(token);

      if (!Number.isFinite(value)) {
        throw new Error(`Invalid operand: ${token}`);
      }

      stack.push(value);
      continue;
    }

    if (stack.length < 2) {
      throw new Error("Invalid postfix expression.");
    }

    const right = stack.pop()!;
    const left = stack.pop()!;

    let result: number;

    switch (token) {
      case "+":
        result = left + right;
        break;

      case "-":
        result = left - right;
        break;

      case "*":
        result = left * right;
        break;

      case "/":
        if (right === 0) {
          throw new Error("Division by zero.");
        }

        result = Math.trunc(left / right);
        break;

      default:
        throw new Error(`Unsupported operator: ${token}`);
    }

    if (!Number.isFinite(result)) {
      throw new Error("Expression produced a non-finite result.");
    }

    stack.push(result);
  }

  if (stack.length !== 1) {
    throw new Error("Invalid postfix expression.");
  }

  return stack[0];
}
```

Usage:

```typescript
console.log(
  evaluatePostfix(["2", "3", "+", "4", "*"])
);

// 20

console.log(
  evaluatePostfix(["10", "3", "-"])
);

// 7
```

This implementation uses integer division truncated toward zero, which is a common convention in Reverse Polish Notation interview problems.

### 🖆 Complexity Analysis

Let \(n\) be the number of tokens.

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

# 🗁 Simplify Unix File Path

Given an absolute Unix-style file path, simplify it into its canonical form.

Rules:

* A single period `.` represents the current directory.
* Two periods `..` represent the parent directory.
* Multiple consecutive slashes are treated as one slash.
* Directory names are preserved.
* Moving above the root directory has no effect.

### 🖆 Examples

```text
Input:
/home/

Output:
/home
```

```text
Input:
/home//user/../documents

Output:
/home/documents
```

```text
Input:
/a/./b/../../c/

Output:
/c
```

### 🖆 TypeScript Solution

```typescript
function simplifyPath(path: string): string {
  if (!path.startsWith("/")) {
    throw new Error("Path must be absolute.");
  }

  const stack: string[] = [];
  const segments = path.split("/");

  for (const segment of segments) {
    if (segment === "" || segment === ".") {
      continue;
    }

    if (segment === "..") {
      stack.pop();
      continue;
    }

    stack.push(segment);
  }

  return "/" + stack.join("/");
}
```

Usage:

```typescript
console.log(
  simplifyPath("/home//user/../documents/")
);

// /home/documents

console.log(
  simplifyPath("/a/./b/../../c/")
);

// /c
```

### 🖆 Complexity Analysis

Let \(n\) be the length of the input path.

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

# 🗁 Stock Span Problem

The stock span problem calculates how many consecutive previous days have prices less than or equal to the current day's price.

The current day is included in the span.

### 🖆 Example

```text
Input:
[100, 80, 60, 70, 60, 75, 85]

Output:
[1, 1, 1, 2, 1, 4, 6]
```

For the price `75`, the previous consecutive prices `60`, `70`, and `60` are less than or equal to `75`. Including the current day, the span is `4`.

### 🖆 TypeScript Solution

```typescript
function calculateStockSpan(
  prices: number[]
): number[] {
  const spans = new Array<number>(prices.length).fill(0);

  // Store indices of previous greater prices.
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

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

The stack maintains indices of previous strictly greater prices.

# 🗁 Largest Rectangle in Histogram

Given an array representing histogram bar heights, calculate the largest rectangular area.

Each bar has a width of one unit.

### 🖆 Example

```text
Input:
[2, 1, 5, 6, 2, 3]

Output:
10
```

The largest rectangle uses the bars with heights `5` and `6`.

Its area is:

\[
5 \times 2 = 10
\]

### 🖆 Algorithm

A monotonic increasing stack stores indices of bars with increasing heights.

When a shorter bar is encountered:

1. Pop the previous taller bar.
2. Treat the current index as the right boundary.
3. Determine the left boundary from the new stack top.
4. Calculate the rectangle's width.
5. Calculate its area.
6. Update the maximum area.

A final zero-height sentinel ensures that all remaining bars are processed.

### 🖆 TypeScript Solution

```typescript
function largestRectangleArea(
  heights: number[]
): number {
  const stack: number[] = [];
  let maximumArea = 0;

  for (let i = 0; i <= heights.length; i++) {
    const currentHeight = i === heights.length
      ? 0
      : heights[i];

    while (
      stack.length > 0 &&
      heights[stack[stack.length - 1]] > currentHeight
    ) {
      const height = heights[stack.pop()!]!;

      const leftBoundary = stack.length > 0
        ? stack[stack.length - 1]
        : -1;

      const width = i - leftBoundary - 1;

      maximumArea = Math.max(
        maximumArea,
        height * width
      );
    }

    stack.push(i);
  }

  return maximumArea;
}
```

Usage:

```typescript
console.log(
  largestRectangleArea([2, 1, 5, 6, 2, 3])
);

// 10
```

The sentinel index is pushed after processing the final iteration, but it is never dereferenced because the loop terminates immediately.

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Each histogram index is pushed once and popped at most once.

# 🗁 Remove Adjacent Duplicates

Given a string, repeatedly remove adjacent duplicate characters until no adjacent duplicates remain.

### 🖆 Examples

```text
Input:
"abbaca"

Output:
"ca"
```

Explanation:

```text
abbaca
aaca
ca
```

### 🖆 TypeScript Solution

```typescript
function removeAdjacentDuplicates(input: string): string {
  const stack: string[] = [];

  for (const character of input) {
    if (stack[stack.length - 1] === character) {
      stack.pop();
    } else {
      stack.push(character);
    }
  }

  return stack.join("");
}
```

Usage:

```typescript
console.log(
  removeAdjacentDuplicates("abbaca")
);

// ca
```

### 🖆 Complexity Analysis

Let \(n\) be the number of characters.

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

# 🗁 Asteroid Collision

Given an array of asteroids moving in a line, determine which asteroids remain after all collisions.

Rules:

* Positive values move to the right.
* Negative values move to the left.
* Asteroids moving in the same direction never collide.
* When two asteroids collide, the smaller one is destroyed.
* If both have equal absolute size, both are destroyed.

### 🖆 Example

```text
Input:
[5, 10, -5]

Output:
[5, 10]
```

The asteroid `-5` collides with `10` and is destroyed.

Another example:

```text
Input:
[8, -8]

Output:
[]
```

Both asteroids are destroyed.

### 🖆 TypeScript Solution

```typescript
function asteroidCollision(
  asteroids: number[]
): number[] {
  const stack: number[] = [];

  for (const asteroid of asteroids) {
    let destroyed = false;

    while (
      stack.length > 0 &&
      stack[stack.length - 1] > 0 &&
      asteroid < 0
    ) {
      const previous = stack[stack.length - 1];

      if (previous < -asteroid) {
        stack.pop();
        continue;
      }

      if (previous === -asteroid) {
        stack.pop();
      }

      destroyed = true;
      break;
    }

    if (!destroyed) {
      stack.push(asteroid);
    }
  }

  return stack;
}
```

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Each asteroid is pushed once and can be removed at most once.

# 🗁 Trapping Rain Water

Given an array representing elevation heights, calculate how much rainwater can be trapped between the bars.

### 🖆 Example

```text
Input:
[4, 2, 0, 3, 2, 5]

Output:
9
```

A stack-based solution can calculate water trapped when a right boundary is discovered.

### 🖆 TypeScript Solution

```typescript
function trapRainWater(heights: number[]): number {
  const stack: number[] = [];
  let totalWater = 0;

  for (let i = 0; i < heights.length; i++) {
    while (
      stack.length > 0 &&
      heights[i] > heights[stack[stack.length - 1]]
    ) {
      const bottom = stack.pop()!;

      if (stack.length === 0) {
        break;
      }

      const left = stack[stack.length - 1];

      const width = i - left - 1;

      const boundedHeight =
        Math.min(heights[left], heights[i]) -
        heights[bottom];

      totalWater += width * boundedHeight;
    }

    stack.push(i);
  }

  return totalWater;
}
```

### 🖆 Complexity Analysis

* Time complexity: O(n).
* Auxiliary space complexity: O(n).

Each index is pushed and popped at most once.

# 🗁 Choosing the Right Stack Pattern

Different stack problems use different patterns.

| Problem | Stack Pattern |
|---|---|
| Balanced parentheses | Basic stack |
| Min Stack | Auxiliary stack |
| Next greater element | Monotonic decreasing stack |
| Daily temperatures | Monotonic decreasing stack of indices |
| Postfix evaluation | Operand stack |
| Simplify path | Directory stack |
| Stock span | Monotonic decreasing stack of indices |
| Largest histogram rectangle | Monotonic increasing stack of indices |
| Remove adjacent duplicates | Character stack |
| Asteroid collision | Simulation stack |
| Trapping rain water | Monotonic decreasing stack |

# 🗁 Stack Problem-Solving Strategy

When approaching a stack problem, consider the following questions:

### 🖆 Identify the Processing Order

Ask whether the most recently encountered element must be processed first.

If so, a stack may be suitable.

### 🖆 Identify Matching or Reversal Requirements

Stacks are particularly useful when the problem involves:

* Matching opening and closing symbols.
* Reversing recent operations.
* Evaluating nested expressions.
* Undoing previous decisions.

### 🖆 Look for Next Greater or Smaller Elements

If a problem asks for the nearest greater or smaller element, consider a monotonic stack.

### 🖆 Store Indices When Distances Matter

Store indices instead of values when the algorithm needs:

* Position differences.
* Width calculations.
* Distances between elements.
* Previous or next element locations.

### 🖆 Analyze Push and Pop Operations

A common optimization is proving that every element enters and leaves the stack at most once.

This often establishes an O(n) time complexity even when a nested loop is present.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Stack Using an Array.
* Implement a Stack Using Linked Lists.
* Valid Parentheses.
* Min Stack.
* Remove Adjacent Duplicates.
* Evaluate Reverse Polish Notation.

### 🖆 Intermediate

* Next Greater Element I.
* Next Greater Element II.
* Daily Temperatures.
* Stock Span.
* Simplify Path.
* Asteroid Collision.
* Decode String.

### 🖆 Advanced

* Largest Rectangle in Histogram.
* Maximal Rectangle.
* Trapping Rain Water.
* Basic Calculator.
* Sum of Subarray Minimums.
* Remove K Digits.
* Online Stock Span.

# 🗁 Summary

Stacks are useful for problems involving nested structures, reverse processing, and recent-state management.

Important patterns include:

* Basic stack operations for matching and expression evaluation.
* Auxiliary stacks for maintaining additional information.
* Monotonic stacks for nearest greater or smaller elements.
* Index-based stacks for distance and range calculations.
* Simulation stacks for collision and state-processing problems.

A strong understanding of these patterns makes it easier to recognize stack-based solutions and optimize problems that would otherwise require repeated scanning.
