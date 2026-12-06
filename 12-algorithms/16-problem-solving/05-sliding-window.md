# Sliding Window

Sliding Window is an algorithmic technique used to solve problems involving contiguous sequences of elements, such as subarrays and substrings.

Instead of repeatedly processing every possible range, the technique maintains a window over a portion of the input and updates its state as the window moves.

A window is generally defined by two boundaries:

* `left`: The beginning of the current window.
* `right`: The end of the current window.

The window expands, contracts, or moves depending on the problem's requirements.

Sliding Window is particularly useful for:

* Finding maximum or minimum sums of fixed-size subarrays.
* Finding the longest substring satisfying a condition.
* Finding the shortest subarray meeting a target.
* Counting qualifying contiguous subarrays.
* Tracking frequencies inside a moving range.
* Processing streams of sequential data.

The technique can often reduce a straightforward O(n²) solution to O(n) time.

# 🗁 Understanding the Sliding Window Technique

### 🖆 What Is a Window?

A window is a contiguous range of elements within an array or string.

Consider:

```typescript
const numbers = [2, 1, 5, 1, 3, 2];
```

A window of size three contains three consecutive elements.

Possible windows:

```text
[2, 1, 5]  1, 3, 2
 2, [1, 5, 1]  3, 2
 2, 1, [5, 1, 3]  2
 2, 1, 5, [1, 3, 2]
```

Each window is processed as the boundaries move across the input.

### 🖆 How the Window Moves

When a window moves one position to the right:

1. Remove the element leaving the window.
2. Add the new element entering the window.
3. Update the information maintained by the window.
4. Evaluate the current window.

```mermaid
flowchart TD
    A["Initialize window"] --> B["Calculate initial state"]
    B --> C["Move right boundary"]
    C --> D["Add entering element"]
    D --> E["Remove leaving element if necessary"]
    E --> F["Update window state"]
    F --> G["Evaluate current window"]
    G --> H{"More elements?"}
    H -->|Yes| C
    H -->|No| I["Return result"]
```

### 🖆 Why Sliding Window Is Efficient

Consider finding the maximum sum of any three consecutive elements.

A brute-force approach calculates each window's sum independently.

```typescript
function maxSumBruteForce(
  numbers: number[],
  k: number
): number {
  if (k <= 0 || k > numbers.length) {
    throw new Error("Invalid window size");
  }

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

Time complexity: O(n × k).

A sliding window avoids recalculating the entire sum.

```typescript
function maxSumSlidingWindow(
  numbers: number[],
  k: number
): number {
  if (k <= 0 || k > numbers.length) {
    throw new Error("Invalid window size");
  }

  let windowSum = 0;

  for (let i = 0; i < k; i++) {
    windowSum += numbers[i];
  }

  let maximum = windowSum;

  for (let right = k; right < numbers.length; right++) {
    windowSum += numbers[right];
    windowSum -= numbers[right - k];

    maximum = Math.max(maximum, windowSum);
  }

  return maximum;
}

console.log(maxSumSlidingWindow([2, 1, 5, 1, 3, 2], 3));
// 9
```

Time complexity: O(n).

Auxiliary space: O(1).

The important improvement is that each element enters and leaves the window at most once.

# 🗁 Types of Sliding Window

### 🖆 Fixed-Size Sliding Window

A fixed-size window always contains exactly `k` elements.

The window moves forward one position at a time.

Common applications:

* Maximum sum of `k` consecutive elements.
* Minimum sum of `k` consecutive elements.
* Average of every window.
* Counting elements satisfying a condition in each window.
* Finding anagrams of a fixed-length pattern.

The window size remains constant throughout processing.

### 🖆 Variable-Size Sliding Window

A variable-size window expands and contracts depending on a condition.

Typical behavior:

* Expand the window by moving `right`.
* Update the window state.
* Contract the window by moving `left` when necessary.
* Record valid windows or update the answer.

Common applications:

* Longest substring without repeated characters.
* Smallest subarray with a required sum.
* Longest substring containing at most `k` distinct characters.
* Minimum window substring.

### 🖆 Fixed-Size vs Variable-Size

| Characteristic | Fixed-size | Variable-size |
|---|---|---|
| Window length | Constant | Changes |
| Expansion | Usually one element per step | Controlled by right pointer |
| Contraction | Usually removes one element | Controlled by a condition |
| Main use | Exact-length ranges | Constraint-based ranges |
| Common complexity | O(n) | Often O(n) |

Both approaches rely on maintaining information about a contiguous range.

# 🗁 Fixed-Size Sliding Window

### 🖆 Maximum Sum of a Subarray of Size K

Given an array of integers and a positive integer `k`, find the maximum sum of any contiguous subarray of length `k`.

Example:

```typescript
const numbers = [2, 1, 5, 1, 3, 2];
const k = 3;
```

Possible windows:

| Window | Sum |
|---|---:|
| `[2, 1, 5]` | 8 |
| `[1, 5, 1]` | 7 |
| `[5, 1, 3]` | 9 |
| `[1, 3, 2]` | 6 |

Maximum sum: `9`.

Implementation:

```typescript
function maximumSubarraySum(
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
    windowSum += numbers[right];
    windowSum -= numbers[right - k];

    maximumSum = Math.max(maximumSum, windowSum);
  }

  return maximumSum;
}
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Minimum Average of a Subarray of Size K

Find the minimum average among all contiguous subarrays of size `k`.

Since every window has the same length, minimizing its average is equivalent to minimizing its sum.

```typescript
function minimumSubarrayAverage(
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

  let minimumSum = windowSum;

  for (let right = k; right < numbers.length; right++) {
    windowSum += numbers[right];
    windowSum -= numbers[right - k];

    minimumSum = Math.min(minimumSum, windowSum);
  }

  return minimumSum / k;
}

console.log(minimumSubarrayAverage([4, 2, 1, 7, 8, 1, 2, 8, 1], 3));
// 3.3333333333333335
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Count Even Numbers in Every Window

Given an array and a window size `k`, calculate the number of even elements in each window.

```typescript
function countEvenInWindows(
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

  let evenCount = 0;
  const result: number[] = [];

  for (let i = 0; i < k; i++) {
    if (numbers[i] % 2 === 0) {
      evenCount++;
    }
  }

  result.push(evenCount);

  for (let right = k; right < numbers.length; right++) {
    const outgoing = numbers[right - k];
    const incoming = numbers[right];

    if (outgoing % 2 === 0) {
      evenCount--;
    }

    if (incoming % 2 === 0) {
      evenCount++;
    }

    result.push(evenCount);
  }

  return result;
}

console.log(countEvenInWindows([2, 1, 4, 6, 3, 8], 3));
// [2, 2, 2, 2]
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1), excluding the output.
* Output space: O(n - k + 1).

# 🗁 Variable-Size Sliding Window

### 🖆 General Pattern

A variable-size sliding window maintains a range whose length changes according to a condition.

A common structure is:

```typescript
function variableWindow(numbers: number[]): number {
  let left = 0;
  let result = 0;

  for (let right = 0; right < numbers.length; right++) {
    // Include numbers[right] in the window.

    while (/* window is invalid */ false) {
      // Remove numbers[left] from the window.
      left++;
    }

    // Evaluate the valid window.
    result = Math.max(result, right - left + 1);
  }

  return result;
}
```

The placeholder condition must be replaced with a problem-specific validity check.

For this pattern to achieve O(n), the left pointer should move forward only. Each pointer should traverse the input at most once.

### 🖆 Longest Subarray With Sum At Most K

Given an array of non-negative integers, find the length of the longest contiguous subarray whose sum is at most `k`.

The non-negative input constraint is important because expanding the window cannot decrease its sum.

```typescript
function longestSubarrayWithSumAtMostK(
  numbers: number[],
  k: number
): number {
  if (k < 0) {
    return 0;
  }

  if (numbers.some((number) => number < 0)) {
    throw new Error("All numbers must be non-negative");
  }

  let left = 0;
  let windowSum = 0;
  let maximumLength = 0;

  for (let right = 0; right < numbers.length; right++) {
    windowSum += numbers[right];

    while (windowSum > k) {
      windowSum -= numbers[left];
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
  longestSubarrayWithSumAtMostK([2, 1, 3, 2, 4, 1], 5)
);
// 3
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Smallest Subarray With Sum At Least K

Given an array of positive integers, find the minimum length of a contiguous subarray whose sum is at least `k`.

Return `0` if no such subarray exists.

```typescript
function minimumSubarrayLength(
  numbers: number[],
  k: number
): number {
  if (k <= 0) {
    throw new Error("Target must be positive");
  }

  if (numbers.some((number) => number <= 0)) {
    throw new Error("All numbers must be positive");
  }

  let left = 0;
  let windowSum = 0;
  let minimumLength = Infinity;

  for (let right = 0; right < numbers.length; right++) {
    windowSum += numbers[right];

    while (windowSum >= k) {
      minimumLength = Math.min(
        minimumLength,
        right - left + 1
      );

      windowSum -= numbers[left];
      left++;
    }
  }

  return minimumLength === Infinity ? 0 : minimumLength;
}

console.log(minimumSubarrayLength([2, 3, 1, 2, 4, 3], 7));
// 2
```

The shortest valid window is `[4, 3]`.

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

The positivity constraint matters. With negative values, extending a window can decrease its sum, so the usual shrinking strategy is not generally correct.

### 🖆 Longest Substring Without Repeating Characters

Find the length of the longest substring containing no repeated characters.

```typescript
function longestUniqueSubstring(
  value: string
): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < value.length; right++) {
    const character = value[right];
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

console.log(longestUniqueSubstring("abcabcbb"));
// 3
```

The longest valid substring has length `3`, such as `"abc"`.

Complexity:

* Time: O(n) expected.
* Auxiliary space: O(min(n, character-set size)).

This implementation operates on UTF-16 code units because JavaScript string indexing uses UTF-16. For Unicode code-point-aware processing, convert the string to an array using `Array.from()` and use those array indices consistently.

### 🖆 Longest Substring With At Most K Distinct Characters

Find the length of the longest substring containing no more than `k` distinct characters.

```typescript
function longestSubstringAtMostKDistinct(
  value: string,
  k: number
): number {
  if (k <= 0) {
    return 0;
  }

  const frequencies = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < value.length; right++) {
    const character = value[right];

    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );

    while (frequencies.size > k) {
      const outgoing = value[left];
      const count = frequencies.get(outgoing)!;

      if (count === 1) {
        frequencies.delete(outgoing);
      } else {
        frequencies.set(outgoing, count - 1);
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
  longestSubstringAtMostKDistinct("eceba", 2)
);
// 3
```

The longest valid substring is `"ece"`.

Complexity:

* Time: O(n) expected.
* Auxiliary space: O(min(n, character-set size)).

# 🗁 Frequency-Based Sliding Window

### 🖆 Character Frequency Tracking

Some string problems require comparing character frequencies inside a moving window.

A frequency map can maintain the number of occurrences of each character.

This is useful for:

* Finding anagrams.
* Checking whether a permutation exists.
* Finding minimum covering substrings.
* Counting substrings with specific character requirements.

### 🖆 Find All Anagrams in a String

Given strings `value` and `pattern`, find all starting indices where a substring of `value` is an anagram of `pattern`.

```typescript
function findAnagramIndices(
  value: string,
  pattern: string
): number[] {
  const n = value.length;
  const m = pattern.length;

  if (m === 0 || m > n) {
    return [];
  }

  const required = new Map<string, number>();
  const window = new Map<string, number>();

  for (const character of pattern) {
    required.set(
      character,
      (required.get(character) ?? 0) + 1
    );
  }

  const result: number[] = [];

  for (let right = 0; right < n; right++) {
    const incoming = value[right];

    window.set(
      incoming,
      (window.get(incoming) ?? 0) + 1
    );

    if (right >= m) {
      const outgoing = value[right - m];
      const count = window.get(outgoing)!;

      if (count === 1) {
        window.delete(outgoing);
      } else {
        window.set(outgoing, count - 1);
      }
    }

    if (right >= m - 1 && mapsEqual(required, window)) {
      result.push(right - m + 1);
    }
  }

  return result;
}

function mapsEqual<K>(
  first: Map<K, number>,
  second: Map<K, number>
): boolean {
  if (first.size !== second.size) {
    return false;
  }

  for (const [key, count] of first) {
    if (second.get(key) !== count) {
      return false;
    }
  }

  return true;
}

console.log(findAnagramIndices("cbaebabacd", "abc"));
// [0, 6]
```

Complexity:

* Time: O(n × d), where `d` is the number of distinct characters compared per window.
* Auxiliary space: O(d), excluding the output.

For a bounded alphabet, such as lowercase English letters, fixed-size frequency arrays can reduce the comparison cost to O(1), making the overall time O(n).

# 🗁 Advanced Sliding Window Patterns

### 🖆 Minimum Window Substring

Find the shortest substring of `value` that contains every character in `pattern`, including the required multiplicities.

```typescript
function minimumWindowSubstring(
  value: string,
  pattern: string
): string {
  if (pattern.length === 0 || pattern.length > value.length) {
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

  let formed = 0;
  const requiredKinds = required.size;

  let left = 0;
  let minimumLength = Infinity;
  let minimumStart = 0;

  for (let right = 0; right < value.length; right++) {
    const incoming = value[right];

    window.set(
      incoming,
      (window.get(incoming) ?? 0) + 1
    );

    if (
      required.has(incoming) &&
      window.get(incoming) === required.get(incoming)
    ) {
      formed++;
    }

    while (formed === requiredKinds) {
      const currentLength = right - left + 1;

      if (currentLength < minimumLength) {
        minimumLength = currentLength;
        minimumStart = left;
      }

      const outgoing = value[left];
      const outgoingCount = window.get(outgoing)!;

      if (
        required.has(outgoing) &&
        outgoingCount === required.get(outgoing)
      ) {
        formed--;
      }

      if (outgoingCount === 1) {
        window.delete(outgoing);
      } else {
        window.set(outgoing, outgoingCount - 1);
      }

      left++;
    }
  }

  if (minimumLength === Infinity) {
    return "";
  }

  return value.slice(
    minimumStart,
    minimumStart + minimumLength
  );
}

console.log(
  minimumWindowSubstring("ADOBECODEBANC", "ABC")
);
// "BANC"
```

Complexity:

* Time: O(n + m) expected, where `n` is the source length and `m` is the pattern length.
* Auxiliary space: O(u), where `u` is the number of distinct characters maintained.

The algorithm expands until all required character frequencies are satisfied, then contracts to find the shortest valid window.

### 🖆 Sliding Window Maximum

Find the maximum value in every window of size `k`.

A monotonic deque can solve this efficiently.

The deque stores indices in decreasing order of their corresponding values.

```typescript
function slidingWindowMaximum(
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

  const deque: number[] = [];
  const result: number[] = [];

  let head = 0;

  for (let right = 0; right < numbers.length; right++) {
    const windowStart = right - k + 1;

    // Remove indices outside the current window.
    while (
      head < deque.length &&
      deque[head] < windowStart
    ) {
      head++;
    }

    // Remove values smaller than or equal to the incoming value.
    while (
      deque.length > head &&
      numbers[deque[deque.length - 1]] <= numbers[right]
    ) {
      deque.pop();
    }

    deque.push(right);

    if (right >= k - 1) {
      result.push(numbers[deque[head]]);
    }

    // Compact the deque occasionally to avoid retaining
    // an unnecessarily large consumed prefix.
    if (head > 1024 && head * 2 > deque.length) {
      deque.splice(0, head);
      head = 0;
    }
  }

  return result;
}

console.log(
  slidingWindowMaximum([1, 3, -1, -3, 5, 3, 6, 7], 3)
);
// [3, 3, 5, 5, 6, 7]
```

Complexity:

* Time: O(n) amortized.
* Auxiliary space: O(k).

Each index enters the deque once and leaves it at most once.

### 🖆 Sliding Window With a Monotonic Deque

A monotonic deque maintains elements in increasing or decreasing order.

For a decreasing deque:

* The front contains the maximum candidate.
* Smaller elements are removed from the back.
* Expired indices are removed from the front.

For an increasing deque:

* The front contains the minimum candidate.
* Larger elements are removed from the back.
* Expired indices are removed from the front.

This structure is particularly useful when a problem requires the maximum or minimum value inside every moving range.

# 🗁 Sliding Window Correctness

### 🖆 Window Invariants

An invariant describes a condition that must remain true throughout the algorithm.

For a fixed-size window:

* The current window contains exactly `k` elements after initialization.
* The maintained sum equals the sum of those elements.

For a variable-size window:

* The boundaries describe the current contiguous range.
* The stored frequency counts match the elements inside that range.
* After contraction, the required validity condition is restored when the algorithm depends on a valid window.

### 🖆 Why the Two-Pointer Approach Is Linear

In a typical variable-size sliding window:

* The right pointer moves from left to right once.
* The left pointer only moves forward.
* Each element enters the window once.
* Each element leaves the window at most once.

Therefore, the total number of pointer movements is bounded by approximately `2n`.

The overall time complexity is O(n), assuming each state update takes O(1) expected time.

### 🖆 When Sliding Window Is Not Appropriate

Sliding Window is not universally applicable to every contiguous-range problem.

Be careful when:

* Negative values invalidate monotonic sum behavior.
* The window condition cannot be updated efficiently.
* The problem asks about non-contiguous subsequences.
* A range query requires arbitrary endpoints.
* The required state cannot be maintained incrementally.

For example, finding the shortest subarray with sum at least `k` using a simple expanding-and-shrinking window is not generally correct when negative values are allowed.

Alternative techniques may include:

* Prefix sums.
* Monotonic queues over prefix sums.
* Binary search.
* Segment trees.
* Fenwick trees.
* Dynamic programming.

# 🗁 Sliding Window Complexity

### 🖆 Fixed-Size Window

For an array containing `n` elements and a window size `k`:

| Operation | Complexity |
|---|---:|
| Initialize window | O(k) |
| Process remaining elements | O(n - k) |
| Total time | O(n) |
| Auxiliary space | Usually O(1) |

### 🖆 Variable-Size Window

For a standard two-pointer implementation:

| Operation | Complexity |
|---|---:|
| Right pointer traversal | O(n) |
| Left pointer traversal | O(n) |
| Total time | O(n) |
| Auxiliary space | Depends on maintained state |

If a hash map stores character frequencies, auxiliary space depends on the number of distinct characters.

### 🖆 Complexity Considerations

The O(n) sliding-window bound assumes that updating the window state is constant-time or amortized constant-time.

If each update requires scanning the entire window, the algorithm may become O(nk) or worse.

A good sliding-window implementation maintains only the information necessary to evaluate the current range.

# 🗁 Common Sliding Window Mistakes

### 🖆 Incorrect Window Boundaries

For a fixed-size window, the number of valid starting positions is:

\[
n-k+1
\]

The final valid window must not be skipped.

### 🖆 Removing the Wrong Element

When the right pointer enters a new position, the outgoing element in a fixed-size window is:

```typescript
const outgoing = numbers[right - k];
```

Using an incorrect index changes the maintained window state.

### 🖆 Forgetting to Update Window State

Every element entering or leaving the window must update the relevant state.

This may include:

* Running sums.
* Frequency maps.
* Counts.
* Distinct-element totals.
* Monotonic deque contents.

### 🖆 Incorrect Shrinking Condition

The window should shrink according to the problem's exact validity condition.

Using `if` when repeated contraction is necessary can leave an invalid window.

A `while` loop is commonly required:

```typescript
while (windowIsInvalid) {
  // Remove the leftmost element.
  left++;
}
```

### 🖆 Assuming Negative Numbers Are Supported

Some sum-based sliding-window solutions rely on non-negative or positive values.

Negative numbers can invalidate the monotonic behavior needed by those algorithms.

Always check the input constraints before applying a pattern.

### 🖆 Confusing Subarrays With Subsequences

A subarray or substring must be contiguous.

A subsequence may skip elements while preserving their relative order.

Sliding Window is primarily designed for contiguous ranges.

# 🗁 Practical Problem-Solving Checklist

### 🖆 Before Implementation

* [ ] Determine whether the problem involves contiguous ranges.
* [ ] Identify whether the window size is fixed or variable.
* [ ] Define the window boundaries.
* [ ] Determine what information must be maintained.
* [ ] Check whether negative values are allowed.
* [ ] Identify the condition for expanding or shrinking.
* [ ] Define the required output.
* [ ] Consider edge cases.

### 🖆 During Implementation

* [ ] Initialize the window correctly.
* [ ] Update state when an element enters.
* [ ] Update state when an element leaves.
* [ ] Maintain the required window invariant.
* [ ] Avoid unnecessary repeated calculations.
* [ ] Handle empty and invalid inputs according to the contract.

### 🖆 After Implementation

* [ ] Test a window of size one.
* [ ] Test a window equal to the input length.
* [ ] Test repeated values.
* [ ] Test negative values where permitted.
* [ ] Test cases with no valid window.
* [ ] Verify pointer boundaries.
* [ ] Analyze time and auxiliary space complexity.

# 🗁 Summary

Sliding Window is an efficient technique for processing contiguous ranges in arrays and strings.

Its two primary forms are fixed-size and variable-size windows.

Fixed-size windows maintain a constant number of elements, while variable-size windows expand and contract according to problem-specific conditions.

The technique avoids repeatedly recalculating information by maintaining a state that can be updated as the window moves.

Important applications include maximum subarray sums, minimum covering substrings, anagram detection, longest unique substrings, and sliding-window maximum problems.

Understanding window boundaries, state updates, invariants, and input constraints is essential for designing correct and efficient solutions.
