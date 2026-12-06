# Insertion Sort

Insertion Sort is a comparison-based sorting algorithm that builds a sorted portion of an array one element at a time.

It works similarly to arranging playing cards in your hand: each new card is inserted into its correct position among the cards that are already sorted.

The algorithm divides the array into two logical portions:

* **Sorted portion:** Elements that have already been arranged in the correct order.
* **Unsorted portion:** Elements that have not yet been processed.

Initially, the first element is considered sorted. The algorithm takes the next element, compares it with elements in the sorted portion, shifts larger elements to the right, and inserts the selected element into its correct position.

Insertion Sort is particularly efficient for small datasets and nearly sorted arrays.

# 🗁 Core Idea

Consider the following array:

```typescript
const numbers = [5, 3, 8, 4, 2];
```

Initially, the first element is considered sorted:

```text
[5] | [3, 8, 4, 2]
```

Take `3` and insert it before `5`:

```text
[3, 5] | [8, 4, 2]
```

Take `8`. It is already greater than `5`, so it remains in its position:

```text
[3, 5, 8] | [4, 2]
```

Take `4` and insert it between `3` and `5`:

```text
[3, 4, 5, 8] | [2]
```

Finally, insert `2` at the beginning:

```text
[2, 3, 4, 5, 8]
```

The array is now sorted.

# 🗁 How Insertion Sort Works

Insertion Sort follows these operations:

* Start with the second element.
* Store the current element as the `key`.
* Compare the key with elements to its left.
* Shift every element greater than the key one position to the right.
* Insert the key into the position where the shifting stops.
* Repeat until all elements have been processed.

Consider:

```typescript
const values = [5, 3, 8, 4, 2];
```

**First Pass**

The key is `3`.

```text
[5] | 3, 8, 4, 2
```

Since `5` is greater than `3`, shift `5` to the right and insert `3`.

```text
[3, 5] | 8, 4, 2
```

**Second Pass**

The key is `8`.

```text
[3, 5] | 8, 4, 2
```

Since `5` is smaller than `8`, no shifting is required.

```text
[3, 5, 8] | 4, 2
```

**Third Pass**

The key is `4`.

```text
[3, 5, 8] | 4, 2
```

Shift `8` and `5` one position to the right.

```text
[3, 4, 5, 8] | 2
```

**Fourth Pass**

The key is `2`.

Shift `8`, `5`, `4`, and `3` to the right, then insert `2`.

```text
[2, 3, 4, 5, 8]
```

# 🗁 Visual Representation

```mermaid
flowchart TD
    A["Start with input array"] --> B["Consider first element sorted"]
    B --> C["Select next element as key"]
    C --> D["Compare key with sorted elements"]
    D --> E{"Previous element greater than key?"}
    E -->|Yes| F["Shift previous element right"]
    F --> D
    E -->|No| G["Insert key at current position"]
    G --> H{"More elements?"}
    H -->|Yes| C
    H -->|No| I["Sorted array"]
```

# 🗁 Insertion Sort Algorithm

Insertion Sort primarily uses two variables:

* `i`: Identifies the current element being inserted.
* `key`: Stores the value being inserted into the sorted portion.

An inner loop moves backward through the sorted portion to find the correct insertion position.

The outer loop processes each element starting from index `1`.

# 🗁 TypeScript Implementation

```typescript
function insertionSort(values: number[]): number[] {
  const arr = [...values];

  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];

    let j = i - 1;

    while (j >= 0 && arr[j] > key) {
      arr[j + 1] = arr[j];

      j--;
    }

    arr[j + 1] = key;
  }

  return arr;
}

const numbers = [5, 3, 8, 4, 2];

console.log(insertionSort(numbers));
// [2, 3, 4, 5, 8]
```

This implementation returns a sorted copy and preserves the original array.

# 🗁 Implementation Explanation

**Copying the Input**

```typescript
const arr = [...values];
```

Creates a copy of the input array.

**Outer Loop**

```typescript
for (let i = 1; i < arr.length; i++)
```

Starts from the second element because the first element alone is already sorted.

**Selecting the Key**

```typescript
const key = arr[i];
```

Stores the current element that needs to be inserted into the sorted portion.

**Initializing the Previous Index**

```typescript
let j = i - 1;
```

Starts comparing from the element immediately before the key.

**Shifting Larger Elements**

```typescript
while (j >= 0 && arr[j] > key) {
  arr[j + 1] = arr[j];

  j--;
}
```

Moves elements greater than the key one position to the right.

The loop stops when:

* The beginning of the array is reached, or
* An element smaller than or equal to the key is found.

**Inserting the Key**

```typescript
arr[j + 1] = key;
```

Places the key immediately after the last element that is smaller than or equal to it.

# 🗁 Why Shifting Is Necessary

Insertion Sort does not directly swap the key with every preceding element.

Instead, it shifts larger elements to create an empty position for the key.

For example:

```text
Before insertion:

[2, 5, 8, 4]

Key = 4
```

Shift `8`:

```text
[2, 5, 8, 8]
```

Shift `5`:

```text
[2, 5, 5, 8]
```

Insert `4`:

```text
[2, 4, 5, 8]
```

Shifting is generally more efficient than repeatedly swapping adjacent elements because it reduces the number of assignments.

# 🗁 In-Place Insertion Sort

The previous implementation creates a copy of the input array.

An in-place implementation modifies the original array directly.

```typescript
function insertionSortInPlace(
  values: number[]
): void {
  for (let i = 1; i < values.length; i++) {
    const key = values[i];

    let j = i - 1;

    while (j >= 0 && values[j] > key) {
      values[j + 1] = values[j];

      j--;
    }

    values[j + 1] = key;
  }
}

const numbers = [5, 3, 8, 4, 2];

insertionSortInPlace(numbers);

console.log(numbers);
// [2, 3, 4, 5, 8]
```

The in-place implementation requires constant auxiliary space:

\[
O(1)
\]

# 🗁 Descending Order

To sort in descending order, reverse the comparison condition.

Ascending:

```typescript
while (j >= 0 && arr[j] > key)
```

Descending:

```typescript
while (j >= 0 && arr[j] < key)
```

Complete implementation:

```typescript
function insertionSortDescending(
  values: number[]
): number[] {
  const arr = [...values];

  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];

    let j = i - 1;

    while (j >= 0 && arr[j] < key) {
      arr[j + 1] = arr[j];

      j--;
    }

    arr[j + 1] = key;
  }

  return arr;
}

console.log(
  insertionSortDescending([5, 3, 8, 4, 2])
);

// [8, 5, 4, 3, 2]
```

# 🗁 Generic Insertion Sort

Insertion Sort can support different data types through a comparator function.

The comparator follows the conventional sorting contract:

* Negative value: The first element should come before the second.
* Positive value: The first element should come after the second.
* Zero: Both elements are equivalent for the sorting criterion.

```typescript
function insertionSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];

    let j = i - 1;

    while (
      j >= 0 &&
      compare(arr[j], key) > 0
    ) {
      arr[j + 1] = arr[j];

      j--;
    }

    arr[j + 1] = key;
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
  { name: "Monitor", price: 200 },
  { name: "Headphones", price: 80 }
];

const sortedProducts = insertionSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

The comparator determines the ordering criteria without changing the sorting algorithm.

# 🗁 Stability

Insertion Sort is stable when it shifts elements only if they are strictly greater than the key.

Consider:

```typescript
type Item = {
  name: string;
  value: number;
};

const items: Item[] = [
  { name: "A", value: 4 },
  { name: "B", value: 2 },
  { name: "C", value: 4 },
  { name: "D", value: 1 }
];
```

Sorting by `value` produces:

```typescript
[
  { name: "D", value: 1 },
  { name: "B", value: 2 },
  { name: "A", value: 4 },
  { name: "C", value: 4 }
]
```

The relative order of `A` and `C` remains unchanged.

The important comparison is:

```typescript
arr[j] > key
```

If the comparison were changed to:

```typescript
arr[j] >= key
```

equal elements could be shifted past one another, violating stability.

The same rule applies to the generic comparator implementation: shift only when `compare(arr[j], key) > 0`.

# 🗁 Adaptive Behavior

Insertion Sort is an adaptive sorting algorithm.

An adaptive algorithm performs less work when its input is already or nearly sorted.

For example:

```typescript
const values = [1, 2, 3, 5, 4, 6, 7];
```

Only a small number of elements need to be shifted to complete the sorting process.

For an already sorted array:

```typescript
const values = [1, 2, 3, 4, 5];
```

Every key is already in the correct position. The inner loop performs no shifts.

This makes Insertion Sort particularly useful for nearly sorted data.

# 🗁 Binary Insertion Sort

The standard implementation searches for the insertion position using a linear scan.

Binary Insertion Sort uses binary search to locate the correct insertion position.

This reduces the number of comparisons required to find the position, but elements still need to be shifted.

```typescript
function binaryInsertionSort(
  values: number[]
): number[] {
  const arr = [...values];

  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];

    let left = 0;
    let right = i;

    while (left < right) {
      const mid = Math.floor(
        left + (right - left) / 2
      );

      if (arr[mid] <= key) {
        left = mid + 1;
      } else {
        right = mid;
      }
    }

    for (let j = i; j > left; j--) {
      arr[j] = arr[j - 1];
    }

    arr[left] = key;
  }

  return arr;
}
```

The condition `arr[mid] <= key` ensures that the insertion position is after existing equal elements, preserving stability.

**Complexity:**

* Binary search comparisons: \(O(n \log n)\) overall.
* Element shifting: \(O(n^2)\) in the worst case.
* Total worst-case time: \(O(n^2)\).
* Auxiliary space: \(O(n)\) for the copied array, or \(O(1)\) for an in-place variation.

Binary Insertion Sort reduces comparisons but does not eliminate the cost of shifting elements.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

**Best Case**

The array is already sorted.

Each element requires one comparison and no shifting.

\[
O(n)
\]

**Average Case**

Elements are generally distributed across different insertion positions, resulting in a quadratic number of comparisons and shifts.

\[
O(n^2)
\]

**Worst Case**

The array is sorted in reverse order.

Every new element must be inserted at the beginning of the sorted portion.

The number of shifts is:

\[
(n-1)+(n-2)+\cdots+1
\]

Therefore:

\[
O(n^2)
\]

**Auxiliary Space**

The in-place implementation uses a fixed number of variables.

\[
O(1)
\]

The copy-returning implementation requires \(O(n)\) additional space.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n)\) | Already sorted input |
| Average | \(O(n^2)\) | Multiple shifts per insertion |
| Worst | \(O(n^2)\) | Reverse-sorted input |
| Auxiliary space | \(O(1)\) | In-place implementation |
| Stable | Yes | Equal elements retain their order |
| Adaptive | Yes | Efficient for nearly sorted data |

# 🗁 Insertion Sort vs Bubble Sort vs Selection Sort

These three algorithms are elementary comparison-based sorting algorithms, but they behave differently.

| Characteristic | Bubble Sort | Selection Sort | Insertion Sort |
|---|---|---|---|
| Main operation | Adjacent swaps | Select minimum | Insert into sorted portion |
| Best-case time | \(O(n)\), optimized | \(O(n^2)\) | \(O(n)\) |
| Average time | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) |
| Worst-case time | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) |
| Stable | Yes | No, standard version | Yes |
| Adaptive | Yes, optimized | No | Yes |
| In-place | Yes | Yes | Yes |
| Efficient for nearly sorted data | Yes | No | Yes |

Insertion Sort is generally preferable among these three when the input is small or nearly sorted.

# 🗁 Advantages

* Simple to understand and implement.
* Efficient for small datasets.
* Performs well on nearly sorted arrays.
* Stable when implemented with strict comparison.
* Adaptive to the initial ordering of elements.
* In-place implementation requires constant auxiliary memory.
* Can process elements incrementally as new values arrive.
* Useful as a component of hybrid sorting algorithms.

# 🗁 Disadvantages

* Average-case time complexity is \(O(n^2)\).
* Worst-case time complexity is \(O(n^2)\).
* Requires many shifts for reverse-sorted or heavily disordered input.
* Inefficient for large random datasets.
* Binary insertion reduces comparisons but still requires potentially quadratic shifting.

# 🗁 When to Use Insertion Sort

Insertion Sort is useful in several practical situations:

* Sorting small arrays.
* Sorting nearly sorted collections.
* Maintaining a small sorted list as new elements arrive.
* Sorting data incrementally.
* Implementing hybrid sorting algorithms.
* Working with small partitions in more advanced sorting techniques.

For large datasets, more efficient algorithms are generally preferred.

# 🗁 Insertion Sort in Hybrid Algorithms

Insertion Sort is often used inside hybrid sorting algorithms.

For example, Timsort combines techniques related to Merge Sort and Insertion Sort. It detects naturally ordered runs and uses binary insertion techniques to extend short runs.

Some implementations of Quick Sort and other advanced algorithms also switch to Insertion Sort for small partitions because its low overhead can outperform more complex algorithms on tiny collections.

This demonstrates an important algorithm engineering principle:

**An algorithm with worse asymptotic complexity can perform better on sufficiently small inputs because of lower constant overhead.**

# 🗁 Common Mistakes

* Starting the outer loop at index `0` instead of index `1`.
* Forgetting to store the current element in `key`.
* Overwriting the key before inserting it.
* Moving elements in the wrong direction.
* Forgetting to decrement `j` after shifting.
* Inserting the key at `j` instead of `j + 1`.
* Using `>=` instead of `>` when stability is required.
* Claiming \(O(n)\) time for every input.
* Confusing binary insertion search complexity with total sorting complexity.
* Claiming \(O(1)\) auxiliary space for an implementation that copies the input.

# 🗁 Practice Problems

**Fundamentals**

* Sort an array in ascending order.
* Sort an array in descending order.
* Implement Insertion Sort without built-in sorting.
* Sort an array containing duplicate values.
* Count the number of comparisons.
* Count the number of shifts.

**Optimization**

* Implement an in-place version.
* Implement generic comparator-based sorting.
* Implement Binary Insertion Sort.
* Detect whether the input is already sorted.
* Compare the number of shifts for sorted and reverse-sorted inputs.

**Advanced Practice**

* Sort objects by multiple properties.
* Maintain a sorted list while inserting new elements.
* Implement stable sorting for records with duplicate keys.
* Compare standard and binary Insertion Sort.
* Use Insertion Sort to sort small subarrays.
* Benchmark Insertion Sort against other sorting algorithms on small datasets.

# 🗁 Key Takeaways

* Insertion Sort builds a sorted portion one element at a time.
* It stores the current element as a key and shifts larger elements to the right.
* Its best-case time complexity is \(O(n)\).
* Its average and worst-case time complexities are \(O(n^2)\).
* The in-place implementation uses \(O(1)\) auxiliary space.
* It is stable when equal elements are not shifted past one another.
* It is adaptive and performs particularly well on nearly sorted arrays.
* Binary Insertion Sort reduces comparisons but does not eliminate quadratic shifting.
* Insertion Sort is widely useful for small collections and as a component of hybrid sorting algorithms.
