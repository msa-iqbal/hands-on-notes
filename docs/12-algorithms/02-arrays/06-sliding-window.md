# Sliding Window

The **sliding window** technique is an algorithmic pattern for processing contiguous portions of a sequence, such as arrays, strings, or other ordered collections.

Instead of repeatedly calculating information for overlapping ranges, sliding window maintains a window and updates its state as elements enter and leave it.

This often reduces an inefficient nested-loop solution to a linear-time algorithm.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the sliding window technique and its purpose.
* Distinguish fixed-size and variable-size windows.
* Maintain window state efficiently.
* Implement common sliding window algorithms in TypeScript.
* Recognize when sliding window is appropriate.
* Analyze the time and space complexity of sliding window solutions.

# 🗁 Sliding Window Fundamentals

A **window** is a contiguous range of elements within a sequence.

For an array, a window can be represented using two indexes:

* `left`: the starting index.
* `right`: the ending index.

Both boundaries determine which elements currently belong to the window.

Consider this array:

```typescript
const numbers = [2, 1, 5, 1, 3, 2];
```

A window covering indexes `1` through `3` contains:

```text
[2, 1, 5, 1, 3, 2]
    └─────┘
```

The window contains `[1, 5, 1]`.

Sliding the window means moving one or both boundaries while maintaining the information needed by the algorithm.

### 🖆 Why Sliding Window Is Useful

Suppose you need to calculate the sum of every contiguous subarray of size `3`.

A straightforward solution calculates each sum independently:

```typescript
function maxSumBruteForce(
  numbers: number[],
  k: number
): number {
  let maximum = -Infinity;

  for (let i = 0; i <= numbers.length - k; i++) {
    let sum = 0;

    for (let j = i; j < i + k; j++) {
      sum += numbers[j];
    }

    maximum = Math.max(maximum, sum);
  }

  return maximum;
}
```

The algorithm performs approximately `n × k` operations.

Its time complexity is:

* Time: `O(n × k)`.
* Auxiliary space: `O(1)`.

Sliding window avoids recalculating elements shared between consecutive windows.

For example:

```text
Array:  [2, 1, 5, 1, 3, 2]

Window 1: [2, 1, 5] = 8
Window 2:    [1, 5, 1] = 7
Window 3:       [5, 1, 3] = 9
Window 4:          [1, 3, 2] = 6
```

When moving from one window to the next:

1. Remove the element leaving the left boundary.
2. Add the element entering the right boundary.
3. Update the result.

This allows each element to enter and leave the window at most once.

# 🗁 Types of Sliding Windows

There are two primary sliding window patterns:

* Fixed-size sliding window.
* Variable-size sliding window.

### 🖆 Fixed-Size Sliding Window

A fixed-size window always contains exactly `k` elements.

Its boundaries move together while preserving the window size.

For an array of length `n`, the number of possible windows is:

```text
n - k + 1
```

Example:

```text
Array: [1, 2, 3, 4, 5, 6]
Size:  3

[1, 2, 3]
    [2, 3, 4]
        [3, 4, 5]
            [4, 5, 6]
```

Typical applications include:

* Maximum or minimum sum of a fixed-size subarray.
* Average of every window of size `k`.
* Counting occurrences within a fixed-size range.
* Detecting anagrams using character frequencies.

### 🖆 Variable-Size Sliding Window

A variable-size window expands and shrinks depending on a condition.

The right boundary usually expands the window, while the left boundary removes elements when the current window must be adjusted.

Example:

```text
Array: [2, 3, 1, 2, 4, 3]
Target: 7

Expand:
[2]
[2, 3]
[2, 3, 1]
[2, 3, 1, 2]

Shrink:
[3, 1, 2, 4]
[1, 2, 4]
[2, 4, 3]
```

Typical applications include:

* Longest substring without repeating characters.
* Smallest subarray meeting a target sum.
* Longest subarray containing at most `k` distinct values.
* Finding the longest valid contiguous range.

# 🗁 Fixed-Size Sliding Window

The fixed-size pattern is useful when the problem specifies a contiguous range containing exactly `k` elements.

### 🖆 Maximum Sum Subarray of Size K

**Problem:** Given an array of numbers and an integer `k`, find the maximum sum among all contiguous subarrays of size `k`.

Example:

```typescript
const numbers = [2, 1, 5, 1, 3, 2];
const k = 3;

// Maximum sum: 9
// Subarray: [5, 1, 3]
```

Implementation:

```typescript
function maxSumSubarray(
  numbers: number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > numbers.length
  ) {
    throw new Error("Invalid window size");
  }

  let windowSum = 0;

  for (let i = 0; i < k; i++) {
    windowSum += numbers[i];
  }

  let maximumSum = windowSum;

  for (let right = k; right < numbers.length; right++) {
    windowSum -= numbers[right - k];
    windowSum += numbers[right];

    maximumSum = Math.max(
      maximumSum,
      windowSum
    );
  }

  return maximumSum;
}

console.log(
  maxSumSubarray([2, 1, 5, 1, 3, 2], 3)
); // 9
```

**How it works:**

1. Calculate the sum of the first `k` elements.
2. Store that sum as the initial maximum.
3. Remove the element leaving the window.
4. Add the new element entering the window.
5. Update the maximum sum.
6. Continue until every valid window has been processed.

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Fixed-Size Window Visualization

```mermaid
flowchart TD
    A["Validate k"] --> B["Calculate first window sum"]
    B --> C["Initialize maximum sum"]
    C --> D{"More elements?"}
    D -->|Yes| E["Subtract outgoing element"]
    E --> F["Add incoming element"]
    F --> G["Update maximum sum"]
    G --> D
    D -->|No| H["Return maximum sum"]
```

### 🖆 Average of Every Window of Size K

**Problem:** Calculate the average of each contiguous subarray containing exactly `k` elements.

Example:

```typescript
const numbers = [1, 3, 2, 6, -1, 4, 1, 8, 2];
const k = 5;

// Output:
// [2.2, 2.8, 2.4, 3.6, 2.8]
```

Implementation:

```typescript
function findWindowAverages(
  numbers: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > numbers.length
  ) {
    throw new Error("Invalid window size");
  }

  const averages: number[] = [];

  let windowSum = 0;

  for (let right = 0; right < numbers.length; right++) {
    windowSum += numbers[right];

    if (right >= k - 1) {
      averages.push(windowSum / k);

      windowSum -= numbers[right - k + 1];
    }
  }

  return averages;
}

console.log(
  findWindowAverages(
    [1, 3, 2, 6, -1, 4, 1, 8, 2],
    5
  )
);
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)` excluding the output array.
* Output space: `O(n - k + 1)`.

# 🗁 Variable-Size Sliding Window

Variable-size windows are useful when the problem defines a condition that determines whether a window is valid.

The general approach is:

1. Expand the window by moving `right`.
2. Add the new element to the window state.
3. Check the window condition.
4. Shrink the window by moving `left` when required.
5. Update the answer using the valid window.

### 🖆 General Variable-Size Template

```typescript
function slidingWindowTemplate(
  numbers: number[]
): number {
  let left = 0;
  let result = 0;

  for (
    let right = 0;
    right < numbers.length;
    right++
  ) {
    // Include numbers[right] in the window.

    while (/* window must be adjusted */ false) {
      // Remove numbers[left] from the window.
      left++;
    }

    // Update the result using the current window.
  }

  return result;
}
```

The template is conceptual. The actual condition and window state depend on the problem.

### 🖆 Longest Substring Without Repeating Characters

**Problem:** Given a string, find the length of its longest substring without repeating characters.

Example:

```typescript
const input = "abcabcbb";

// Output: 3
// Longest substrings include:
// "abc", "bca", "cab"
```

Implementation:

```typescript
function lengthOfLongestSubstring(
  input: string
): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < input.length; right++) {
    const character = input[right];
    const previousIndex = lastSeen.get(character);

    if (
      previousIndex !== undefined &&
      previousIndex >= left
    ) {
      left = previousIndex + 1;
    }

    lastSeen.set(character, right);

    maximumLength = Math.max(
      maximumLength,
      right - left + 1
    );
  }

  return maximumLength;
}

console.log(
  lengthOfLongestSubstring("abcabcbb")
); // 3

console.log(
  lengthOfLongestSubstring("bbbbb")
); // 1

console.log(
  lengthOfLongestSubstring("pwwkew")
); // 3
```

**How it works:**

* `left` represents the start of the current valid window.
* `right` represents the current character.
* `lastSeen` stores the most recent index of each character.
* If a repeated character occurs inside the current window, move `left` past its previous occurrence.
* Update the maximum window length.

The condition `previousIndex >= left` prevents an occurrence outside the current window from incorrectly moving the left boundary.

Complexity:

* Time: `O(n)` expected, assuming efficient map operations.
* Auxiliary space: `O(min(n, Σ))`, where `Σ` is the character set size.

**String indexing note:** TypeScript string indexing operates on UTF-16 code units. This implementation is appropriate for ASCII and other inputs where individual UTF-16 code units represent the intended characters. For full Unicode code-point handling, use code-point iteration and adjust index tracking accordingly.

### 🖆 Smallest Subarray With Sum Greater Than or Equal to Target

**Problem:** Given an array of positive integers and a target, find the minimum length of a contiguous subarray whose sum is greater than or equal to the target.

Example:

```typescript
const numbers = [2, 3, 1, 2, 4, 3];
const target = 7;

// Output: 2
// Smallest valid subarray: [4, 3]
```

Implementation:

```typescript
function minSubarrayLength(
  target: number,
  numbers: number[]
): number {
  if (target <= 0) {
    throw new Error("Target must be positive");
  }

  let left = 0;
  let windowSum = 0;
  let minimumLength = Infinity;

  for (
    let right = 0;
    right < numbers.length;
    right++
  ) {
    if (numbers[right] <= 0) {
      throw new Error(
        "This algorithm requires positive numbers"
      );
    }

    windowSum += numbers[right];

    while (windowSum >= target) {
      minimumLength = Math.min(
        minimumLength,
        right - left + 1
      );

      windowSum -= numbers[left];
      left++;
    }
  }

  return minimumLength === Infinity
    ? 0
    : minimumLength;
}

console.log(
  minSubarrayLength(7, [2, 3, 1, 2, 4, 3])
); // 2

console.log(
  minSubarrayLength(15, [1, 2, 3, 4, 5])
); // 5
```

**How it works:**

1. Expand the window by adding the next positive number.
2. When the sum reaches the target, record the current length.
3. Remove elements from the left while the sum remains at least the target.
4. Continue expanding until the array ends.

The positive-number requirement matters because removing an element from the left must never increase the window sum. Negative values break this monotonic behavior, so this standard shrinking strategy is not generally correct for arrays containing negative numbers.

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Variable-Size Window Visualization

```mermaid
flowchart TD
    A["Initialize left and window state"] --> B["Expand right boundary"]
    B --> C["Add incoming element"]
    C --> D{"Window satisfies condition?"}
    D -->|Yes| E["Update result"]
    E --> F["Remove outgoing element"]
    F --> D
    D -->|No| G{"More elements?"}
    G -->|Yes| B
    G -->|No| H["Return result"]
```

# 🗁 Sliding Window With Frequency Maps

Some problems require tracking how often values or characters appear inside the current window.

A frequency map stores the count of each value.

This is particularly useful for:

* Counting distinct values.
* Finding anagrams.
* Finding permutations of a pattern.
* Longest substrings with character constraints.

### 🖆 Longest Subarray With At Most K Distinct Values

**Problem:** Find the maximum length of a contiguous subarray containing at most `k` distinct values.

Example:

```typescript
const numbers = [1, 2, 1, 2, 3];
const k = 2;

// Output: 4
// Longest valid subarray: [1, 2, 1, 2]
```

Implementation:

```typescript
function longestSubarrayAtMostKDistinct(
  numbers: number[],
  k: number
): number {
  if (k <= 0) {
    return 0;
  }

  const frequency = new Map<number, number>();

  let left = 0;
  let maximumLength = 0;

  for (
    let right = 0;
    right < numbers.length;
    right++
  ) {
    const value = numbers[right];

    frequency.set(
      value,
      (frequency.get(value) ?? 0) + 1
    );

    while (frequency.size > k) {
      const outgoing = numbers[left];
      const count = frequency.get(outgoing)!;

      if (count === 1) {
        frequency.delete(outgoing);
      } else {
        frequency.set(outgoing, count - 1);
      }

      left++;
    }

    maximumLength = Math.max(
      maximumLength,
      right - left + 1
    );
  }

  return maximumLength;
}

console.log(
  longestSubarrayAtMostKDistinct(
    [1, 2, 1, 2, 3],
    2
  )
); // 4
```

Complexity:

* Time: `O(n)` expected.
* Auxiliary space: `O(min(n, k))`.

Each element enters the window once and leaves at most once.

### 🖆 Minimum Window Containing a Pattern

**Problem:** Given two strings, find the smallest substring of the first string containing every character of the second string, including duplicate character requirements.

Example:

```typescript
const input = "ADOBECODEBANC";
const pattern = "ABC";

// Output: "BANC"
```

Implementation:

```typescript
function minWindow(
  input: string,
  pattern: string
): string {
  if (pattern.length === 0 || input.length === 0) {
    return "";
  }

  const required = new Map<string, number>();

  for (const character of pattern) {
    required.set(
      character,
      (required.get(character) ?? 0) + 1
    );
  }

  const window = new Map<string, number>();

  let left = 0;
  let formed = 0;

  const requiredKinds = required.size;

  let bestStart = 0;
  let bestLength = Infinity;

  for (let right = 0; right < input.length; right++) {
    const character = input[right];

    window.set(
      character,
      (window.get(character) ?? 0) + 1
    );

    if (
      required.has(character) &&
      window.get(character) === required.get(character)
    ) {
      formed++;
    }

    while (formed === requiredKinds) {
      const currentLength = right - left + 1;

      if (currentLength < bestLength) {
        bestLength = currentLength;
        bestStart = left;
      }

      const outgoing = input[left];
      const outgoingCount = window.get(outgoing)!;

      window.set(outgoing, outgoingCount - 1);

      if (
        required.has(outgoing) &&
        window.get(outgoing)! < required.get(outgoing)!
      ) {
        formed--;
      }

      left++;
    }
  }

  return bestLength === Infinity
    ? ""
    : input.slice(
        bestStart,
        bestStart + bestLength
      );
}

console.log(
  minWindow("ADOBECODEBANC", "ABC")
); // "BANC"
```

**Important details:**

* `required` stores the frequency requirements for the pattern.
* `window` stores character frequencies in the current substring.
* `formed` counts how many distinct required characters currently satisfy their required frequencies.
* A window is valid when `formed === requiredKinds`.
* Once valid, the algorithm attempts to shrink it to find a smaller valid substring.

Complexity:

* Time: `O(n + m)` expected, where `n` is the input length and `m` is the pattern length.
* Auxiliary space: `O(Σ)`, where `Σ` is the number of distinct characters tracked.

This implementation uses UTF-16 code-unit indexing for substring boundaries. For arbitrary Unicode code points, use a code-point-aware representation and index mapping.

# 🗁 When Sliding Window Works

Sliding window is especially effective when a problem involves contiguous ranges and the window state can be updated incrementally.

### 🖆 Suitable Problem Characteristics

Look for these signals:

* The problem asks about a subarray or substring.
* The elements must be contiguous.
* The window can expand or shrink without losing the ability to maintain its state.
* A new element can be added efficiently.
* An outgoing element can be removed efficiently.
* The validity condition supports a predictable boundary movement strategy.

Examples:

| Problem | Window Type |
|---|---|
| Maximum sum of `k` elements | Fixed |
| Average of every `k` elements | Fixed |
| Longest substring without repetition | Variable |
| Minimum subarray with target sum | Variable |
| Longest range with at most `k` distinct values | Variable |
| Minimum window containing a pattern | Variable |

### 🖆 When Sliding Window Is Not Appropriate

Sliding window is not a universal replacement for nested loops.

It may not work efficiently when:

* The problem requires non-contiguous subsequences.
* The window state cannot be updated efficiently.
* The validity condition does not support monotonic expansion or shrinking.
* Moving a boundary can invalidate the assumptions used by the algorithm.

For example, the standard minimum-subarray-sum algorithm cannot safely shrink based on the sum condition when arbitrary negative numbers are allowed.

Consider:

```typescript
const numbers = [3, -5, 8];
const target = 7;
```

The negative value can decrease the sum when included, so the usual positive-number shrinking logic does not apply.

Alternative techniques may include:

* Prefix sums.
* Monotonic queues.
* Binary search on prefix sums, when applicable.
* Specialized shortest-subarray algorithms.

# 🗁 Sliding Window Complexity Analysis

Sliding window algorithms often achieve linear time because each boundary moves in only one direction.

### 🖆 Time Complexity

For a typical variable-size sliding window:

```typescript
let left = 0;

for (let right = 0; right < numbers.length; right++) {
  // Expand the window.

  while (/* shrink condition */ false) {
    left++;
  }
}
```

Although the code contains a nested loop, it does not necessarily have `O(n²)` complexity.

The right pointer moves forward at most `n` times.

The left pointer also moves forward at most `n` times.

Therefore, the total number of pointer movements is bounded by a constant multiple of `n`.

Time complexity:

* Right-pointer operations: `O(n)`.
* Left-pointer operations: `O(n)`.
* Total: `O(n)`.

### 🖆 Space Complexity

Space usage depends on what the algorithm stores.

| Window State | Auxiliary Space |
|---|---:|
| Running sum | `O(1)` |
| Running maximum | `O(1)` |
| Frequency map | `O(k)` or `O(Σ)` |
| Set of current elements | `O(k)` |
| Output array | Depends on output size |

The output array is generally excluded from auxiliary space complexity.

# 🗁 Common Sliding Window Mistakes

### 🖆 Recalculating the Entire Window

Inefficient approach:

```typescript
for (let left = 0; left <= numbers.length - k; left++) {
  let sum = 0;

  for (let i = left; i < left + k; i++) {
    sum += numbers[i];
  }
}
```

This repeatedly processes overlapping elements.

Better approach:

* Calculate the first window once.
* Remove the outgoing element.
* Add the incoming element.

### 🖆 Incorrect Window Boundaries

For a window from `left` to `right`, inclusive, the length is:

```typescript
const windowLength = right - left + 1;
```

Forgetting `+ 1` produces an off-by-one error.

### 🖆 Forgetting to Remove Outgoing Elements

When shrinking a window, update every part of its state.

For a frequency map, this means decrementing counts and deleting keys when their count reaches zero.

Otherwise, the map may describe elements that are no longer inside the window.

### 🖆 Shrinking Without a Validity Argument

Do not shrink a window merely because the current result looks large or small.

The shrinking condition must be justified by the problem's mathematical properties.

For example, positive numbers make sum-based shrinking predictable because removing a number cannot increase the sum.

### 🖆 Confusing Subarrays With Subsequences

A sliding window represents a contiguous range.

For example:

```text
Array: [1, 2, 3, 4, 5]

Contiguous subarray:
[2, 3, 4]

Non-contiguous subsequence:
[1, 3, 5]
```

A standard sliding window cannot arbitrarily skip elements while preserving its contiguous-range invariant.

# 🗁 Practice Problems

Use TypeScript to solve these problems. For each solution, identify the window boundaries, maintained state, validity condition, and complexity.

### 🖆 Beginner

* Find the maximum sum of a subarray of size `k`.
* Calculate the average of every window of size `k`.
* Find the minimum value in every fixed-size window.
* Count how many windows of size `k` have a sum greater than a given threshold.
* Find the first negative number in every window of size `k`.

### 🖆 Intermediate

* Find the longest substring without repeating characters.
* Find the smallest subarray with sum greater than or equal to a target, assuming positive integers.
* Find the longest subarray containing at most `k` distinct values.
* Find the maximum number of vowels in a substring of length `k`.
* Find the minimum window containing all characters of another string.

### 🖆 Advanced

* Find all starting indexes of anagrams of a pattern.
* Find the longest substring containing at most two distinct characters.
* Find the longest subarray with at most `k` zeroes after replacing zeroes with ones.
* Find the shortest subarray with sum at least a target when negative numbers are allowed.
* Find the maximum value in every sliding window using a monotonic deque.

# 🗁 Key Takeaways

* Sliding window processes contiguous ranges efficiently.
* Fixed-size windows always contain exactly `k` elements.
* Variable-size windows expand and shrink according to a condition.
* Running sums and frequency maps are common ways to maintain window state.
* Each boundary generally moves forward at most `n` times, allowing `O(n)` solutions.
* The window's validity condition must be mathematically justified.
* Standard sum-based shrinking relies on suitable input constraints, commonly positive numbers.
* Sliding window is a useful technique for array and string problems involving contiguous ranges.
