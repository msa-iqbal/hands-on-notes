# Bubble Sort

Bubble Sort is a simple comparison-based sorting algorithm that repeatedly compares adjacent elements and swaps them when they are in the wrong order.

The algorithm gradually moves larger elements toward the end of the array during ascending sorting. This behavior resembles bubbles rising to the surface, which gives the algorithm its name.

Bubble Sort is easy to understand and implement, making it useful for learning fundamental sorting concepts. However, its quadratic time complexity makes it inefficient for large datasets.

# 🗁 Core Idea

Bubble Sort works by repeatedly examining adjacent pairs of elements.

For ascending order:

* Compare the current element with the next element.
* If the current element is greater, swap them.
* Otherwise, leave them unchanged.
* Continue until the end of the unsorted portion.
* Repeat until the array is sorted.

Consider:

```typescript
const numbers = [5, 3, 8, 2, 1];
```

After the first complete pass:

```typescript
[3, 5, 2, 1, 8]
```

The largest element, `8`, has moved to its final position.

After subsequent passes:

```typescript
[3, 2, 1, 5, 8]
[2, 1, 3, 5, 8]
[1, 2, 3, 5, 8]
```

# 🗁 How Bubble Sort Works

Consider the following array:

```typescript
const values = [5, 3, 8, 2, 1];
```

**First Pass**

Compare adjacent elements from left to right.

| Comparison | Action | Array |
|---|---|---|
| 5 and 3 | Swap | `[3, 5, 8, 2, 1]` |
| 5 and 8 | No swap | `[3, 5, 8, 2, 1]` |
| 8 and 2 | Swap | `[3, 5, 2, 8, 1]` |
| 8 and 1 | Swap | `[3, 5, 2, 1, 8]` |

The largest element is now at the last index.

**Second Pass**

The last element is already in its correct position, so it does not need to be compared again.

| Comparison | Action | Array |
|---|---|---|
| 3 and 5 | No swap | `[3, 5, 2, 1, 8]` |
| 5 and 2 | Swap | `[3, 2, 5, 1, 8]` |
| 5 and 1 | Swap | `[3, 2, 1, 5, 8]` |

**Third Pass**

| Comparison | Action | Array |
|---|---|---|
| 3 and 2 | Swap | `[2, 3, 1, 5, 8]` |
| 3 and 1 | Swap | `[2, 1, 3, 5, 8]` |

**Fourth Pass**

| Comparison | Action | Array |
|---|---|---|
| 2 and 1 | Swap | `[1, 2, 3, 5, 8]` |

The array is now sorted.

# 🗁 Visual Representation

```mermaid
flowchart TD
    A["Start: [5, 3, 8, 2, 1]"] --> B["Pass 1: [3, 5, 2, 1, 8]"]
    B --> C["Pass 2: [3, 2, 1, 5, 8]"]
    C --> D["Pass 3: [2, 1, 3, 5, 8]"]
    D --> E["Pass 4: [1, 2, 3, 5, 8]"]
    E --> F["Sorted Array"]
```

Each pass places the largest remaining element into its final position.

# 🗁 Bubble Sort Algorithm

The algorithm uses two nested loops.

**Outer Loop**

Controls the number of passes.

**Inner Loop**

Compares adjacent elements and swaps them when necessary.

For an array of length \(n\), the outer loop requires at most \(n-1\) passes.

After each pass, one additional element reaches its final position.

# 🗁 TypeScript Implementation

```typescript
function bubbleSort(values: number[]): number[] {
  const arr = [...values];

  const n = arr.length;

  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [
          arr[j + 1],
          arr[j]
        ];
      }
    }
  }

  return arr;
}

const numbers = [5, 3, 8, 2, 1];

console.log(bubbleSort(numbers));
// [1, 2, 3, 5, 8]
```

This implementation returns a sorted copy and leaves the original array unchanged.

# 🗁 Implementation Explanation

**Copying the Input**

```typescript
const arr = [...values];
```

Creates a copy so that the original array is not modified.

**Outer Loop**

```typescript
for (let i = 0; i < n - 1; i++)
```

Controls the number of passes.

The maximum number of passes is \(n-1\).

**Inner Loop**

```typescript
for (let j = 0; j < n - 1 - i; j++)
```

Compares adjacent elements in the unsorted portion.

The expression `n - 1 - i` reduces the number of comparisons after every pass.

**Comparison and Swapping**

```typescript
if (arr[j] > arr[j + 1]) {
  [arr[j], arr[j + 1]] = [
    arr[j + 1],
    arr[j]
  ];
}
```

If the current element is greater than the next element, their positions are exchanged.

# 🗁 Optimized Bubble Sort

The basic implementation continues executing passes even when the array is already sorted.

An optimized version uses a Boolean flag to detect whether any swap occurred during a pass.

If no swaps occur, the array is already sorted, so the algorithm terminates early.

```typescript
function optimizedBubbleSort(
  values: number[]
): number[] {
  const arr = [...values];

  const n = arr.length;

  for (let i = 0; i < n - 1; i++) {
    let swapped = false;

    for (let j = 0; j < n - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [
          arr[j + 1],
          arr[j]
        ];

        swapped = true;
      }
    }

    if (!swapped) {
      break;
    }
  }

  return arr;
}
```

# 🗁 Why the Optimization Works

Consider an already sorted array:

```typescript
const values = [1, 2, 3, 4, 5];
```

During the first pass:

* Every adjacent pair is already in the correct order.
* No swaps occur.
* The `swapped` flag remains `false`.
* The algorithm terminates.

Only \(n-1\) comparisons are required.

This improves the best-case time complexity from \(O(n^2)\) to \(O(n)\).

# 🗁 In-Place Bubble Sort

The previous implementations return a new sorted array.

Bubble Sort can also modify the original array directly.

```typescript
function bubbleSortInPlace(
  values: number[]
): void {
  const n = values.length;

  for (let i = 0; i < n - 1; i++) {
    let swapped = false;

    for (let j = 0; j < n - 1 - i; j++) {
      if (values[j] > values[j + 1]) {
        [values[j], values[j + 1]] = [
          values[j + 1],
          values[j]
        ];

        swapped = true;
      }
    }

    if (!swapped) {
      break;
    }
  }
}

const numbers = [5, 3, 8, 2, 1];

bubbleSortInPlace(numbers);

console.log(numbers);
// [1, 2, 3, 5, 8]
```

This version uses constant auxiliary space:

\[
O(1)
\]

# 🗁 Descending Order

To sort in descending order, reverse the comparison condition.

Ascending:

```typescript
if (arr[j] > arr[j + 1]) {
  // Swap
}
```

Descending:

```typescript
if (arr[j] < arr[j + 1]) {
  // Swap
}
```

Complete implementation:

```typescript
function bubbleSortDescending(
  values: number[]
): number[] {
  const arr = [...values];

  for (let i = 0; i < arr.length - 1; i++) {
    let swapped = false;

    for (let j = 0; j < arr.length - 1 - i; j++) {
      if (arr[j] < arr[j + 1]) {
        [arr[j], arr[j + 1]] = [
          arr[j + 1],
          arr[j]
        ];

        swapped = true;
      }
    }

    if (!swapped) {
      break;
    }
  }

  return arr;
}
```

# 🗁 Generic Bubble Sort

Bubble Sort can work with objects and custom ordering rules by accepting a comparator.

```typescript
function bubbleSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  for (let i = 0; i < arr.length - 1; i++) {
    let swapped = false;

    for (let j = 0; j < arr.length - 1 - i; j++) {
      if (compare(arr[j], arr[j + 1]) > 0) {
        [arr[j], arr[j + 1]] = [
          arr[j + 1],
          arr[j]
        ];

        swapped = true;
      }
    }

    if (!swapped) {
      break;
    }
  }

  return arr;
}
```

Example:

```typescript
type Product = {
  name: string;
  price: number;
};

const products: Product[] = [
  { name: "Keyboard", price: 50 },
  { name: "Mouse", price: 20 },
  { name: "Monitor", price: 200 }
];

const sortedProducts = bubbleSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

The comparator determines the ordering criterion.

Because the implementation swaps only when the comparator returns a positive value, equal-key elements retain their original relative order.

# 🗁 Stability

Bubble Sort is stable when it swaps elements only if the left element is strictly greater than the right element.

Consider:

```typescript
type Item = {
  name: string;
  value: number;
};

const items: Item[] = [
  { name: "A", value: 5 },
  { name: "B", value: 3 },
  { name: "C", value: 5 },
  { name: "D", value: 2 }
];
```

Sorting by value produces:

```typescript
[
  { name: "D", value: 2 },
  { name: "B", value: 3 },
  { name: "A", value: 5 },
  { name: "C", value: 5 }
]
```

The relative order of `A` and `C` is preserved.

Using a comparison condition that also swaps equal elements can make the algorithm unstable.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

**Best Case**

The array is already sorted.

With the optimized implementation, only one pass is required.

\[
O(n)
\]

**Average Case**

The algorithm performs a quadratic number of comparisons and potentially many swaps.

\[
O(n^2)
\]

**Worst Case**

The array is sorted in reverse order.

The algorithm performs approximately:

\[
\frac{n(n-1)}{2}
\]

Comparisons and swaps.

Therefore:

\[
O(n^2)
\]

**Space Complexity**

The in-place implementation uses:

\[
O(1)
\]

Auxiliary space.

The copy-returning implementations require:

\[
O(n)
\]

Additional space for the copied array.

# 🗁 Number of Comparisons

For the standard implementation, the number of comparisons is:

\[
(n-1)+(n-2)+\cdots+1
\]

Using the arithmetic series formula:

\[
\frac{n(n-1)}{2}
\]

For example, with five elements:

\[
\frac{5(5-1)}{2}=10
\]

The algorithm performs ten comparisons in the worst case.

The optimized implementation can perform fewer comparisons when the array becomes sorted before all passes are completed.

# 🗁 Complexity Summary

| Case | Time Complexity | Condition |
|---|---:|---|
| Best | \(O(n)\) | Already sorted, optimized version |
| Average | \(O(n^2)\) | Randomly ordered input |
| Worst | \(O(n^2)\) | Reverse-sorted input |
| Auxiliary space | \(O(1)\) | In-place implementation |
| Stable | Yes | Strict comparison before swapping |

# 🗁 Advantages

* Simple to understand and implement.
* Requires no additional data structures.
* In-place implementation uses constant auxiliary memory.
* Stable when equal elements are not swapped.
* Optimized version detects already sorted input.
* Useful for teaching comparisons, swaps, and sorting passes.

# 🗁 Disadvantages

* Quadratic average and worst-case time complexity.
* Performs many unnecessary comparisons on large datasets.
* Can perform a large number of swaps.
* Usually much slower than Merge Sort, Quick Sort, and Heap Sort.
* Rarely suitable for production sorting of large collections.

# 🗁 When to Use Bubble Sort

Bubble Sort is appropriate mainly for educational purposes and very small datasets.

Potential use cases include:

* Demonstrating basic sorting concepts.
* Understanding adjacent comparisons and swaps.
* Learning time complexity analysis.
* Working with tiny collections where implementation simplicity matters.
* Demonstrating early termination on already sorted input.

For most practical applications, more efficient sorting algorithms are preferable.

# 🗁 Common Mistakes

* Comparing non-adjacent elements instead of adjacent elements.
* Forgetting to reduce the inner loop boundary after each pass.
* Using `>=` instead of `>` when stability is required.
* Forgetting the early-termination flag in the optimized implementation.
* Performing unnecessary passes on an already sorted array.
* Confusing the original array with a returned sorted copy.
* Claiming \(O(1)\) auxiliary space for an implementation that copies the input.
* Assuming Bubble Sort is efficient for large datasets.

# 🗁 Practice Problems

Implement the following variations to strengthen your understanding.

**Fundamentals**

* Sort an array in ascending order.
* Sort an array in descending order.
* Implement Bubble Sort without using built-in sorting.
* Count the total number of comparisons.
* Count the total number of swaps.

**Optimization**

* Implement early termination.
* Detect whether an array is already sorted.
* Track the number of passes required.
* Implement an in-place version.
* Compare optimized and unoptimized implementations.

**Advanced Practice**

* Implement generic Bubble Sort using a comparator.
* Sort objects by multiple properties.
* Preserve the original relative order of equal keys.
* Sort strings by length.
* Sort records by date.

# 🗁 Key Takeaways

* Bubble Sort is a comparison-based sorting algorithm.
* It repeatedly compares adjacent elements and swaps them when necessary.
* Each pass places one additional maximum element into its final position for ascending sorting.
* The standard implementation has \(O(n^2)\) best, average, and worst-case time.
* An optimized implementation achieves \(O(n)\) best-case time through early termination.
* In-place Bubble Sort requires \(O(1)\) auxiliary space.
* Bubble Sort is stable when equal elements are not swapped.
* It is useful for learning sorting fundamentals but inefficient for large datasets.
