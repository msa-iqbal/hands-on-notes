# Monotonic Queue

A **Monotonic Queue** is a queue-like data structure that maintains its elements in a monotonically increasing or decreasing order.

It is particularly useful for efficiently finding the minimum or maximum element in a sliding window.

Unlike a standard queue, a monotonic queue removes elements from both ends according to their values and their relevance to the current window.

Its primary advantage is that it can solve certain sliding-window minimum and maximum problems in **O(n) time**, where \(n\) is the number of input elements.

Common applications include:

* Sliding window maximum.
* Sliding window minimum.
* Range-based optimization.
* Real-time data stream processing.
* Time-series analysis.
* Dynamic programming optimization.
* Monitoring minimum and maximum values.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Monotonic queue fundamentals.
* Increasing and decreasing monotonic queues.
* Front and rear operations.
* Maintaining monotonic order.
* Sliding window maximum and minimum.
* TypeScript implementations.
* Time and space complexity.
* Practical applications.

# 🗁 Monotonic Queue Fundamentals

A monotonic queue maintains elements in a consistent order.

There are two main types:

* Monotonically increasing queue.
* Monotonically decreasing queue.

### 🖆 Monotonically Increasing Queue

A monotonically increasing queue maintains values in non-decreasing order from front to rear.

Example:

```text
Front → [2] [4] [6] [8] ← Rear
```

Each element is greater than or equal to the previous element.

When a new value arrives, larger values at the rear may be removed.

For example, inserting `5` into:

```text
Front → [2] [4] [6] [8] ← Rear
```

Remove `8` and `6`, then insert `5`:

```text
Front → [2] [4] [5] ← Rear
```

The queue remains monotonically increasing.

This structure is useful for finding minimum values in sliding windows.

### 🖆 Monotonically Decreasing Queue

A monotonically decreasing queue maintains values in non-increasing order from front to rear.

Example:

```text
Front → [9] [7] [5] [3] ← Rear
```

Each element is less than or equal to the previous element.

When a new value arrives, smaller values at the rear may be removed.

For example, inserting `6` into:

```text
Front → [9] [7] [5] [3] ← Rear
```

Remove `3` and `5`, then insert `6`:

```text
Front → [9] [7] [6] ← Rear
```

The queue remains monotonically decreasing.

This structure is useful for finding maximum values in sliding windows.

### 🖆 Increasing vs Decreasing Queue

| Feature | Increasing Queue | Decreasing Queue |
|---|---|---|
| Ordering | Non-decreasing | Non-increasing |
| Front Element | Minimum candidate | Maximum candidate |
| Remove from Rear | Larger values | Smaller values |
| Main Application | Sliding minimum | Sliding maximum |

# 🗁 Monotonic Queue Operations

A monotonic queue uses standard deque operations with additional rules for maintaining its ordering.

### 🖆 Insert

When inserting a new element:

1. Inspect the rear element.
2. Remove elements that violate the required monotonic order.
3. Insert the new element at the rear.

For a decreasing queue, remove smaller values from the rear.

For an increasing queue, remove larger values from the rear.

### 🖆 Remove Front

Remove the front element when it is no longer relevant to the current sliding window.

For sliding-window algorithms, this usually happens when its index falls outside the current window.

### 🖆 Peek Front

The front element represents the current minimum or maximum candidate.

### 🖆 Peek Rear

The rear element is useful when deciding which elements should be removed before insertion.

### 🖆 Monotonic Queue Workflow

```mermaid
flowchart TD
    A["Receive New Element"] --> B["Inspect Rear"]
    B --> C{"Does Rear Violate Order?"}
    C -->|Yes| D["Remove Rear"]
    D --> B
    C -->|No| E["Insert New Element"]
    E --> F["Remove Expired Front Elements"]
    F --> G["Read Front Candidate"]
```

# 🗁 Sliding Window Maximum

The sliding window maximum problem asks us to find the maximum value in every contiguous subarray of size \(k\).

Consider:

```text
Array:  [1, 3, -1, -3, 5, 3, 6, 7]
Window: 3
```

The windows and their maximum values are:

| Window | Maximum |
|---|---:|
| [1, 3, -1] | 3 |
| [3, -1, -3] | 3 |
| [-1, -3, 5] | 5 |
| [-3, 5, 3] | 5 |
| [5, 3, 6] | 6 |
| [3, 6, 7] | 7 |

Result:

```text
[3, 3, 5, 5, 6, 7]
```

A brute-force solution examines every element in each window.

Its time complexity is:

\[
O(nk)
\]

A monotonic decreasing deque reduces this to:

\[
O(n)
\]

### 🖆 Why a Decreasing Queue Works

For maximum queries, maintain candidate elements in decreasing order.

Suppose the current window contains:

```text
[1, 3, -1]
```

The deque contains candidate indices:

```text
Front → [3, -1] ← Rear
```

The value `1` is removed because `3` is larger and appears later.

The value `3` remains the maximum candidate.

When a new larger value arrives, smaller values at the rear are removed because they cannot become the maximum while the newer, larger value remains in the window.

### 🖆 Index-Based Queue

Store indices instead of values.

This is important because indices allow the algorithm to determine whether an element has expired from the current window.

For an array index `i` and window size `k`, the current window starts at:

\[
windowStart = i - k + 1
\]

An index is expired when:

\[
index < windowStart
\]

### 🖆 TypeScript Implementation

```typescript
function slidingWindowMaximum(
  nums: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > nums.length
  ) {
    throw new Error("Invalid window size.");
  }

  const deque: number[] = [];
  const result: number[] = [];

  let front = 0;

  for (let i = 0; i < nums.length; i++) {
    const windowStart = i - k + 1;

    // Remove indices outside the current window.
    if (
      front < deque.length &&
      deque[front] < windowStart
    ) {
      front++;
    }

    // Remove values smaller than or equal to
    // the current value.
    while (
      front < deque.length &&
      nums[deque[deque.length - 1]] <= nums[i]
    ) {
      deque.pop();
    }

    deque.push(i);

    // Record the maximum once the window is complete.
    if (i >= k - 1) {
      result.push(nums[deque[front]]);
    }

    // Compact the deque occasionally to avoid
    // unnecessary retained array storage.
    if (front > 1024 && front * 2 > deque.length) {
      deque.splice(0, front);
      front = 0;
    }
  }

  return result;
}
```

### 🖆 Usage Example

```typescript
const numbers = [
  1, 3, -1, -3, 5, 3, 6, 7
];

console.log(
  slidingWindowMaximum(numbers, 3)
);

// [3, 3, 5, 5, 6, 7]
```

### 🖆 Sliding Window Maximum Visualization

```mermaid
flowchart TD
    A["Array: 1, 3, -1, -3, 5, 3, 6, 7"] --> B["Window Size: 3"]
    B --> C["Maintain Decreasing Deque"]
    C --> D["Remove Expired Indices"]
    D --> E["Remove Smaller Rear Values"]
    E --> F["Front Represents Maximum"]
    F --> G["Append Maximum to Result"]
    G --> H{"More Elements?"}
    H -->|Yes| D
    H -->|No| I["Return Result"]
```

# 🗁 Sliding Window Minimum

The sliding window minimum problem asks us to find the smallest value in every contiguous window of size \(k\).

Consider:

```text
Array:  [1, 3, -1, -3, 5, 3, 6, 7]
Window: 3
```

The minimum values are:

| Window | Minimum |
|---|---:|
| [1, 3, -1] | -1 |
| [3, -1, -3] | -3 |
| [-1, -3, 5] | -3 |
| [-3, 5, 3] | -3 |
| [5, 3, 6] | 3 |
| [3, 6, 7] | 3 |

Result:

```text
[-1, -3, -3, -3, 3, 3]
```

### 🖆 Increasing Deque Strategy

For minimum queries, maintain candidate indices in increasing order of their corresponding values.

When a new element arrives:

1. Remove expired indices from the front.
2. Remove larger or equal values from the rear.
3. Insert the current index.
4. Read the minimum from the front.

The front always represents the smallest candidate in the current window.

### 🖆 TypeScript Implementation

```typescript
function slidingWindowMinimum(
  nums: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > nums.length
  ) {
    throw new Error("Invalid window size.");
  }

  const deque: number[] = [];
  const result: number[] = [];

  let front = 0;

  for (let i = 0; i < nums.length; i++) {
    const windowStart = i - k + 1;

    // Remove expired indices.
    if (
      front < deque.length &&
      deque[front] < windowStart
    ) {
      front++;
    }

    // Remove larger or equal values.
    while (
      front < deque.length &&
      nums[deque[deque.length - 1]] >= nums[i]
    ) {
      deque.pop();
    }

    deque.push(i);

    // Record the minimum for a complete window.
    if (i >= k - 1) {
      result.push(nums[deque[front]]);
    }

    // Compact the deque when necessary.
    if (front > 1024 && front * 2 > deque.length) {
      deque.splice(0, front);
      front = 0;
    }
  }

  return result;
}
```

### 🖆 Usage Example

```typescript
const numbers = [
  1, 3, -1, -3, 5, 3, 6, 7
];

console.log(
  slidingWindowMinimum(numbers, 3)
);

// [-1, -3, -3, -3, 3, 3]
```

# 🗁 Building a Reusable Monotonic Deque

The sliding-window implementations above use index arrays with a front pointer.

A reusable monotonic deque can encapsulate the ordering rules and expose a small API.

The following implementation supports both increasing and decreasing modes.

### 🖆 TypeScript Implementation

```typescript
type MonotonicOrder =
  | "increasing"
  | "decreasing";

class MonotonicDeque<T> {
  private readonly items: T[] = [];
  private front = 0;

  constructor(
    private readonly compare: (a: T, b: T) => number,
    private readonly order: MonotonicOrder
  ) {}

  push(value: T): void {
    while (this.size() > 0) {
      const rear = this.items[this.items.length - 1];

      const shouldRemove =
        this.order === "increasing"
          ? this.compare(rear, value) >= 0
          : this.compare(rear, value) <= 0;

      if (!shouldRemove) {
        break;
      }

      this.items.pop();
    }

    this.items.push(value);
  }

  popFront(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    const value = this.items[this.front];
    this.front++;

    if (this.front > 1024 && this.front * 2 > this.items.length) {
      this.items.splice(0, this.front);
      this.front = 0;
    }

    return value;
  }

  popBack(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    return this.items.pop();
  }

  peekFront(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    return this.items[this.front];
  }

  peekBack(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.front >= this.items.length;
  }

  size(): number {
    return this.items.length - this.front;
  }

  clear(): void {
    this.items.length = 0;
    this.front = 0;
  }
}
```

### 🖆 Using an Increasing Monotonic Deque

```typescript
const increasing = new MonotonicDeque<number>(
  (a, b) => a - b,
  "increasing"
);

increasing.push(8);
increasing.push(5);
increasing.push(6);
increasing.push(3);

console.log(increasing.peekFront());
// 3

console.log(increasing.peekBack());
// 3
```

The remaining values are:

```text
Front → [3] ← Rear
```

### 🖆 Using a Decreasing Monotonic Deque

```typescript
const decreasing = new MonotonicDeque<number>(
  (a, b) => a - b,
  "decreasing"
);

decreasing.push(3);
decreasing.push(8);
decreasing.push(6);
decreasing.push(9);

console.log(decreasing.peekFront());
// 9

console.log(decreasing.peekBack());
// 9
```

The remaining values are:

```text
Front → [9] ← Rear
```

# 🗁 Amortized Complexity Analysis

A monotonic queue may appear to perform multiple operations for every incoming element.

However, its overall complexity is linear.

### 🖆 Why Each Element Is Processed Once

Consider a monotonic decreasing queue.

Each element can:

* Be inserted at most once.
* Be removed from the front at most once.
* Be removed from the rear at most once.

An element removed from the rear will never be processed again.

An element removed from the front has expired and will never return.

Therefore, although an individual insertion may remove several elements, the total number of removals across the entire algorithm is bounded by the number of inserted elements.

For \(n\) input elements:

\[
\text{Total Operations} = O(n)
\]

Thus:

\[
\text{Amortized Time} = O(1)
\]

per element, and:

\[
\text{Total Time} = O(n)
\]

### 🖆 Sliding Window Complexity

| Operation | Complexity |
|---|---|
| Insert Element | O(1) amortized |
| Remove Expired Elements | O(1) amortized |
| Remove Dominated Elements | O(1) amortized |
| Read Minimum or Maximum | O(1) |
| Process Entire Array | O(n) |

Space complexity:

\[
O(k)
\]

where \(k\) is the sliding window size.

The deque stores at most \(k\) candidate indices.

# 🗁 Monotonic Queue vs Monotonic Stack

Both structures maintain monotonic ordering, but they solve different types of problems.

| Feature | Monotonic Queue | Monotonic Stack |
|---|---|---|
| Structure | Double-ended queue | Stack |
| Removal | Both ends | Top only |
| Typical Problem | Sliding window minimum/maximum | Next greater/smaller element |
| Expiration Handling | Explicitly removes old indices | Usually not required |
| Access | Front and rear | Top |
| Common Complexity | O(n) | O(n) |

A monotonic queue is particularly suitable when elements enter and leave a moving window.

A monotonic stack is useful when finding relationships between elements based on their relative positions.

# 🗁 Common Monotonic Queue Mistakes

### 🖆 Storing Values Instead of Indices

Storing only values makes it difficult to determine whether an element has expired from the current window.

Index-based implementations solve this problem.

### 🖆 Removing Elements from the Wrong End

Expired elements must be removed from the front.

Elements that violate monotonic ordering must be removed from the rear.

### 🖆 Maintaining the Wrong Order

For sliding-window maximum, use a decreasing deque.

For sliding-window minimum, use an increasing deque.

### 🖆 Incorrect Expiration Condition

For a window ending at index `i` with size `k`, the valid starting index is:

\[
i - k + 1
\]

An index expires when:

\[
index < i - k + 1
\]

### 🖆 Forgetting Duplicate Values

Using `<=` for maximum or `>=` for minimum removes older equal-valued candidates.

This is valid when only the resulting minimum or maximum value is required.

If the problem requires preserving the earliest occurrence or returning its index, choose comparison conditions carefully.

### 🖆 Assuming Every Element Remains in the Queue

A monotonic queue stores only useful candidates, not necessarily every element in the current window.

Dominated elements are removed because they cannot become the answer before a newer, better candidate expires.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement an Increasing Monotonic Queue.
* Implement a Decreasing Monotonic Queue.
* Find the Maximum of Every Sliding Window.
* Find the Minimum of Every Sliding Window.
* Find the Maximum of Every Window of Size K.
* Find the Minimum of Every Window of Size K.

### 🖆 Intermediate

* Sliding Window Maximum.
* Sliding Window Minimum.
* First Negative Number in Every Window.
* Maximum of Minimum for Every Window Size.
* Shortest Subarray with Sum at Least K.
* Continuous Subarrays.
* Constrained Subsequence Sum.

### 🖆 Advanced

* Shortest Subarray with Sum at Least K Using a Monotonic Deque.
* Maximum Value of Equation.
* Jump Game VI.
* Constrained Subsequence Sum.
* Longest Continuous Subarray with Absolute Difference Less Than or Equal to Limit.
* Sliding Window Maximum with Index Tracking.
* Optimize Dynamic Programming Transitions Using a Monotonic Queue.

# 🗁 Summary

A monotonic queue maintains elements in increasing or decreasing order to efficiently answer minimum and maximum queries.

Important takeaways:

* An increasing monotonic queue maintains non-decreasing values.
* A decreasing monotonic queue maintains non-increasing values.
* The front contains the current minimum or maximum candidate.
* The rear removes elements dominated by newer values.
* Index-based queues support efficient expiration handling.
* Sliding-window maximum and minimum can be solved in O(n) time.
* Each element enters and leaves the deque at most once.
* Monotonic queues are powerful tools for sliding-window and dynamic programming optimization.

Understanding monotonic queues prepares you for more advanced sliding-window problems and efficient algorithm design.
