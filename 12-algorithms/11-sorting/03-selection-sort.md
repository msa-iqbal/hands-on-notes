# Selection Sort

Selection Sort is a comparison-based sorting algorithm that repeatedly selects the smallest element from the unsorted portion of an array and places it at the beginning of that portion.

The algorithm divides an array into two logical sections:

* **Sorted portion:** Elements already placed in their correct positions.
* **Unsorted portion:** Elements that still need to be sorted.

Initially, the sorted portion is empty. During each iteration, Selection Sort finds the minimum element in the unsorted portion and swaps it with the first element of that portion.

After each iteration, the sorted portion grows by one element.

Selection Sort is easy to implement and performs relatively few swaps, but its quadratic time complexity makes it inefficient for large datasets.

# 🗁 Core Idea

Consider the following array:

```typescript
const numbers = [64, 25, 12, 22, 11];
```

The algorithm finds the smallest element in the entire array, which is `11`, and swaps it with the first element, `64`.

```typescript
[11, 25, 12, 22, 64]
```

The first element is now sorted.

Next, it searches the remaining unsorted portion:

```typescript
[11 | 25, 12, 22, 64]
```

The smallest remaining element is `12`. It swaps `12` with `25`.

```typescript
[11, 12, 25, 22, 64]
```

This process continues until every element is in its correct position.

# 🗁 How Selection Sort Works

Selection Sort repeatedly performs three operations:

* Assume the first element of the unsorted portion is the minimum.
* Search the remaining unsorted elements for a smaller value.
* Swap the minimum element with the first element of the unsorted portion.

Consider:

```typescript
const values = [64, 25, 12, 22, 11];
```

**First Pass**

Find the minimum element:

```text
64, 25, 12, 22, 11
             ^
          Minimum: 11
```

Swap `11` with `64`:

```typescript
[11, 25, 12, 22, 64]
```

**Second Pass**

Search the remaining portion:

```text
11 | 25, 12, 22, 64
             ^
          Minimum: 12
```

Swap `12` with `25`:

```typescript
[11, 12, 25, 22, 64]
```

**Third Pass**

Search the remaining portion:

```text
11, 12 | 25, 22, 64
                ^
             Minimum: 22
```

Swap `22` with `25`:

```typescript
[11, 12, 22, 25, 64]
```

**Fourth Pass**

The remaining portion contains only `25` and `64`.

The minimum is already at the beginning, so no swap is necessary.

```typescript
[11, 12, 22, 25, 64]
```

The array is sorted.

# 🗁 Visual Representation

```mermaid
flowchart TD
    A["Start: [64, 25, 12, 22, 11]"] --> B["Find minimum in unsorted portion"]
    B --> C["Swap minimum with first unsorted element"]
    C --> D["Expand sorted portion"]
    D --> E{"More than one unsorted element?"}
    E -->|Yes| B
    E -->|No| F["Array Sorted"]
```

# 🗁 Selection Sort Algorithm

Selection Sort uses two nested loops.

**Outer Loop**

Determines the first index of the unsorted portion.

**Inner Loop**

Searches for the smallest element in the remaining unsorted portion.

**Swap**

Exchanges the first unsorted element with the minimum element found during the search.

For an array of length \(n\), the outer loop performs \(n-1\) iterations.

# 🗁 TypeScript Implementation

```typescript
function selectionSort(values: number[]): number[] {
  const arr = [...values];

  const n = arr.length;

  for (let i = 0; i < n - 1; i++) {
    let minIndex = i;

    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[minIndex]) {
        minIndex = j;
      }
    }

    if (minIndex !== i) {
      [arr[i], arr[minIndex]] = [
        arr[minIndex],
        arr[i]
      ];
    }
  }

  return arr;
}

const numbers = [64, 25, 12, 22, 11];

console.log(selectionSort(numbers));
// [11, 12, 22, 25, 64]
```

This implementation returns a sorted copy without modifying the original array.

# 🗁 Implementation Explanation

**Copying the Input**

```typescript
const arr = [...values];
```

Creates a separate array for sorting.

**Outer Loop**

```typescript
for (let i = 0; i < n - 1; i++)
```

The variable `i` identifies the first index of the unsorted portion.

All elements before index `i` are already sorted.

**Assuming the Minimum**

```typescript
let minIndex = i;
```

Initially, the first element of the unsorted portion is considered the minimum.

**Searching for the Minimum**

```typescript
for (let j = i + 1; j < n; j++) {
  if (arr[j] < arr[minIndex]) {
    minIndex = j;
  }
}
```

The inner loop examines every remaining element and updates `minIndex` whenever it finds a smaller value.

**Swapping**

```typescript
if (minIndex !== i) {
  [arr[i], arr[minIndex]] = [
    arr[minIndex],
    arr[i]
  ];
}
```

Moves the minimum element to the beginning of the unsorted portion.

The condition avoids unnecessary self-swaps.

# 🗁 In-Place Selection Sort

Selection Sort can modify the original array directly without creating a copy.

```typescript
function selectionSortInPlace(
  values: number[]
): void {
  const n = values.length;

  for (let i = 0; i < n - 1; i++) {
    let minIndex = i;

    for (let j = i + 1; j < n; j++) {
      if (values[j] < values[minIndex]) {
        minIndex = j;
      }
    }

    if (minIndex !== i) {
      [values[i], values[minIndex]] = [
        values[minIndex],
        values[i]
      ];
    }
  }
}

const numbers = [64, 25, 12, 22, 11];

selectionSortInPlace(numbers);

console.log(numbers);
// [11, 12, 22, 25, 64]
```

The implementation uses constant auxiliary space:

\[
O(1)
\]

# 🗁 Descending Order

To sort in descending order, select the maximum element instead of the minimum element.

Change the comparison:

Ascending:

```typescript
if (arr[j] < arr[maxIndex]) {
  maxIndex = j;
}
```

Descending:

```typescript
if (arr[j] > arr[maxIndex]) {
  maxIndex = j;
}
```

Complete implementation:

```typescript
function selectionSortDescending(
  values: number[]
): number[] {
  const arr = [...values];

  for (let i = 0; i < arr.length - 1; i++) {
    let maxIndex = i;

    for (let j = i + 1; j < arr.length; j++) {
      if (arr[j] > arr[maxIndex]) {
        maxIndex = j;
      }
    }

    if (maxIndex !== i) {
      [arr[i], arr[maxIndex]] = [
        arr[maxIndex],
        arr[i]
      ];
    }
  }

  return arr;
}

console.log(
  selectionSortDescending([64, 25, 12, 22, 11])
);

// [64, 25, 22, 12, 11]
```

# 🗁 Generic Selection Sort

Selection Sort can support different data types by accepting a comparator function.

The comparator follows the conventional JavaScript and TypeScript sorting contract:

* Negative value: The first argument should come before the second.
* Positive value: The first argument should come after the second.
* Zero: Both values are equivalent for the sorting criterion.

```typescript
function selectionSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  for (let i = 0; i < arr.length - 1; i++) {
    let minIndex = i;

    for (let j = i + 1; j < arr.length; j++) {
      if (compare(arr[j], arr[minIndex]) < 0) {
        minIndex = j;
      }
    }

    if (minIndex !== i) {
      [arr[i], arr[minIndex]] = [
        arr[minIndex],
        arr[i]
      ];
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

const sortedProducts = selectionSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

The same algorithm can sort strings, objects, dates, and other values as long as an appropriate comparator is provided.

# 🗁 Stability

The standard Selection Sort algorithm is generally **not stable**.

A sorting algorithm is stable when elements with equal sorting keys preserve their original relative order.

Consider:

```typescript
type Item = {
  name: string;
  value: number;
};

const items: Item[] = [
  { name: "A", value: 4 },
  { name: "B", value: 4 },
  { name: "C", value: 3 }
];
```

Initially:

```text
A(4), B(4), C(3)
```

Selection Sort finds `C(3)` as the minimum and swaps it with `A(4)`:

```text
C(3), B(4), A(4)
```

The original order of the equal-key elements `A` and `B` has changed.

Therefore, the standard swapping implementation is unstable.

# 🗁 Stable Selection Sort

A stable variation can be implemented by removing the minimum element and shifting the intervening elements one position to the right instead of swapping.

```typescript
function stableSelectionSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  for (let i = 0; i < arr.length - 1; i++) {
    let minIndex = i;

    for (let j = i + 1; j < arr.length; j++) {
      if (compare(arr[j], arr[minIndex]) < 0) {
        minIndex = j;
      }
    }

    if (minIndex !== i) {
      const minimum = arr[minIndex];

      for (let j = minIndex; j > i; j--) {
        arr[j] = arr[j - 1];
      }

      arr[i] = minimum;
    }
  }

  return arr;
}
```

This preserves the relative order of elements with equal keys.

However, shifting elements introduces additional assignments. The worst-case time complexity remains \(O(n^2)\), and the implementation is still in-place with \(O(1)\) auxiliary space.

# 🗁 Number of Comparisons

For an array containing \(n\) elements, Selection Sort performs:

\[
(n-1)+(n-2)+\cdots+1
\]

comparisons.

Using the arithmetic series formula:

\[
\frac{n(n-1)}{2}
\]

For an array of five elements:

\[
\frac{5(5-1)}{2}=10
\]

Therefore, Selection Sort performs ten comparisons regardless of the initial ordering of five elements.

# 🗁 Number of Swaps

The standard implementation performs at most one swap per outer-loop iteration.

For an array of \(n\) elements:

\[
\text{Maximum swaps}=n-1
\]

The actual number can be smaller because a swap is skipped when the minimum element is already at the correct position.

This is an important difference between Selection Sort and Bubble Sort:

* Selection Sort performs \(O(n^2)\) comparisons but at most \(O(n)\) swaps.
* Bubble Sort can perform \(O(n^2)\) comparisons and \(O(n^2)\) swaps.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

**Best Case**

Even when the array is already sorted, Selection Sort searches the remaining unsorted portion during every pass.

\[
O(n^2)
\]

**Average Case**

The algorithm performs a quadratic number of comparisons.

\[
O(n^2)
\]

**Worst Case**

The algorithm performs the same number of comparisons even when the array is in reverse order.

\[
O(n^2)
\]

**Auxiliary Space**

The in-place implementation uses a fixed number of variables.

\[
O(1)
\]

The copy-returning implementation requires \(O(n)\) additional space for its copied array.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n^2)\) | Still searches the remaining elements |
| Average | \(O(n^2)\) | Quadratic comparisons |
| Worst | \(O(n^2)\) | Quadratic comparisons |
| Auxiliary space | \(O(1)\) | In-place implementation |
| Maximum swaps | \(n-1\) | At most one swap per pass |
| Stable | No | Standard swapping implementation |

# 🗁 Selection Sort vs Bubble Sort

Both algorithms use comparisons and swaps, but they organize their sorting operations differently.

| Characteristic | Selection Sort | Bubble Sort |
|---|---|---|
| Main operation | Select minimum | Compare adjacent elements |
| Best-case time | \(O(n^2)\) | \(O(n)\), optimized |
| Average time | \(O(n^2)\) | \(O(n^2)\) |
| Worst-case time | \(O(n^2)\) | \(O(n^2)\) |
| Maximum swaps | \(n-1\) | \(O(n^2)\) |
| In-place | Yes | Yes |
| Stable | No, standard version | Yes, standard version |
| Early termination | Not naturally useful | Yes |

Selection Sort is particularly useful when minimizing the number of writes or swaps matters more than minimizing comparisons.

# 🗁 Advantages

* Simple implementation and straightforward logic.
* Performs at most \(n-1\) swaps.
* In-place implementation requires constant auxiliary memory.
* Does not require additional data structures.
* Performs predictably regardless of initial input order.
* Useful when write operations are expensive and swaps are limited.

# 🗁 Disadvantages

* Always performs quadratic comparisons.
* Does not benefit significantly from already sorted input.
* Standard implementation is unstable.
* Inefficient for large datasets.
* Usually slower than more advanced sorting algorithms.

# 🗁 When to Use Selection Sort

Selection Sort can be useful in situations such as:

* Sorting very small collections.
* Learning comparison-based sorting.
* Demonstrating minimum-element selection.
* Minimizing the number of swaps.
* Working with environments where write operations are relatively expensive.

For general-purpose sorting, algorithms such as Merge Sort, Quick Sort, and Heap Sort are usually more appropriate.

# 🗁 Common Mistakes

* Initializing `minIndex` incorrectly.
* Searching from index `i` instead of `i + 1` unnecessarily.
* Swapping before the complete minimum search finishes.
* Forgetting to update `minIndex` when a smaller element is found.
* Using the wrong comparison operator for descending order.
* Assuming Selection Sort has \(O(n)\) best-case time.
* Claiming that the standard swapping implementation is stable.
* Claiming \(O(1)\) auxiliary space when the implementation creates a copied array.
* Confusing the number of comparisons with the number of swaps.

# 🗁 Practice Problems

**Fundamentals**

* Sort an array in ascending order.
* Sort an array in descending order.
* Implement Selection Sort without built-in sorting methods.
* Find the minimum element in each unsorted portion.
* Count the number of comparisons.
* Count the number of swaps.

**Optimization**

* Skip unnecessary self-swaps.
* Implement an in-place version.
* Implement a generic comparator-based version.
* Sort an array of objects by price.
* Sort strings alphabetically.

**Advanced Practice**

* Implement stable Selection Sort.
* Sort records by multiple properties.
* Track the number of assignments and swaps.
* Compare Selection Sort with Bubble Sort.
* Analyze the algorithm on sorted, reverse-sorted, and random inputs.

# 🗁 Key Takeaways

* Selection Sort repeatedly finds the minimum element from the unsorted portion.
* It places the selected minimum at the beginning of the unsorted portion.
* Its best, average, and worst-case time complexity are all \(O(n^2)\).
* The in-place implementation uses \(O(1)\) auxiliary space.
* It performs at most \(n-1\) swaps.
* Standard Selection Sort is unstable.
* A stable variation can be implemented using element shifting.
* Selection Sort is useful for understanding sorting fundamentals and minimizing swaps, but it is not suitable for large datasets.
