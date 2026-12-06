# Merge Sort

Merge Sort is a comparison-based sorting algorithm that uses the **Divide and Conquer** technique.

It divides an array into smaller subarrays, recursively sorts those subarrays, and then merges them into a single sorted array.

Unlike Bubble Sort, Selection Sort, and Insertion Sort, Merge Sort maintains an efficient \(O(n \log n)\) time complexity in its best, average, and worst cases.

Merge Sort is particularly useful for sorting large datasets when predictable performance and stability are important.

# 🗁 Divide and Conquer

Divide and Conquer is an algorithm design technique that solves a problem by breaking it into smaller subproblems.

It consists of three fundamental steps:

* **Divide:** Break the original problem into smaller subproblems.
* **Conquer:** Solve the smaller subproblems recursively.
* **Combine:** Combine the solutions to produce the final result.

Merge Sort applies these steps to sorting.

# 🗁 Core Idea

Consider the following array:

```typescript
const numbers = [38, 27, 43, 3, 9, 82, 10];
```

Merge Sort repeatedly divides the array into smaller portions until each portion contains one element.

A single-element array is already sorted.

The algorithm then merges these individual elements into progressively larger sorted arrays.

```mermaid
flowchart TD
    A["38, 27, 43, 3, 9, 82, 10"]
    A --> B["38, 27, 43, 3"]
    A --> C["9, 82, 10"]

    B --> D["38, 27"]
    B --> E["43, 3"]

    C --> F["9, 82"]
    C --> G["10"]

    D --> H["38"]
    D --> I["27"]

    E --> J["43"]
    E --> K["3"]

    F --> L["9"]
    F --> M["82"]

    H --> N["27, 38"]
    I --> N

    J --> O["3, 43"]
    K --> O

    L --> P["9, 82"]
    M --> P

    G --> Q["10"]

    N --> R["3, 27, 38, 43"]
    O --> R

    P --> S["9, 10, 82"]
    Q --> S

    R --> T["3, 9, 10, 27, 38, 43, 82"]
    S --> T
```

The final result is a fully sorted array.

# 🗁 How Merge Sort Works

Merge Sort operates in two major phases.

**Division Phase**

The array is divided into two approximately equal halves.

Each half is divided again until every subarray contains one element.

**Merging Phase**

Adjacent sorted subarrays are merged into larger sorted subarrays.

During merging, the algorithm compares the first available element from each subarray and selects the smaller one.

This process continues until all elements are merged.

# 🗁 Division Example

Consider:

```typescript
const values = [8, 4, 6, 2];
```

First division:

```text
[8, 4]    [6, 2]
```

Second division:

```text
[8] [4]    [6] [2]
```

Every subarray now contains one element.

These individual elements are considered sorted.

# 🗁 Merging Example

Merge the individual subarrays:

```text
[8] + [4] → [4, 8]
```

```text
[6] + [2] → [2, 6]
```

Merge the resulting sorted subarrays:

```text
[4, 8] + [2, 6]
```

Compare their elements:

| Left | Right | Selected |
|---:|---:|---:|
| 4 | 2 | 2 |
| 4 | 6 | 4 |
| 8 | 6 | 6 |
| 8 | Empty | 8 |

Final result:

```typescript
[2, 4, 6, 8]
```

# 🗁 Merge Sort Algorithm

The algorithm uses two main operations:

**Merge Sort**

* Receives an array or a range of an array.
* Checks whether the range contains zero or one element.
* Divides the range into two halves.
* Recursively sorts both halves.
* Merges the sorted halves.

**Merge**

* Receives two sorted portions.
* Compares their current elements.
* Copies the smaller element into the result.
* Continues until one portion is exhausted.
* Copies the remaining elements from the other portion.

# 🗁 TypeScript Implementation

The following implementation uses recursive division and a separate merge operation.

```typescript
function mergeSort(values: number[]): number[] {
  if (values.length <= 1) {
    return [...values];
  }

  const middle = Math.floor(values.length / 2);

  const left = mergeSort(
    values.slice(0, middle)
  );

  const right = mergeSort(
    values.slice(middle)
  );

  return merge(left, right);
}

function merge(
  left: number[],
  right: number[]
): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i]);
      i++;
    } else {
      result.push(right[j]);
      j++;
    }
  }

  while (i < left.length) {
    result.push(left[i]);
    i++;
  }

  while (j < right.length) {
    result.push(right[j]);
    j++;
  }

  return result;
}

const numbers = [38, 27, 43, 3, 9, 82, 10];

console.log(mergeSort(numbers));
// [3, 9, 10, 27, 38, 43, 82]
```

This implementation returns a new sorted array and does not modify the original input.

# 🗁 Implementation Explanation

**Base Case**

```typescript
if (values.length <= 1) {
  return [...values];
}
```

A subarray containing zero or one element is already sorted.

The recursive division stops when this condition is reached.

**Finding the Middle**

```typescript
const middle = Math.floor(values.length / 2);
```

Calculates the midpoint used to divide the array.

**Dividing the Array**

```typescript
const left = mergeSort(
  values.slice(0, middle)
);

const right = mergeSort(
  values.slice(middle)
);
```

Recursively sorts the left and right portions.

**Merging the Results**

```typescript
return merge(left, right);
```

Combines the two sorted portions into one sorted array.

**Comparing Elements**

```typescript
if (left[i] <= right[j]) {
  result.push(left[i]);
  i++;
} else {
  result.push(right[j]);
  j++;
}
```

Selects the smaller available element.

Using `<=` ensures that equal elements from the left portion are selected first, which is important for stability.

**Copying Remaining Elements**

```typescript
while (i < left.length) {
  result.push(left[i]);
  i++;
}
```

Copies any remaining elements from the left portion.

```typescript
while (j < right.length) {
  result.push(right[j]);
  j++;
}
```

Copies any remaining elements from the right portion.

Only one of these remaining-element loops normally processes additional elements after the main comparison loop.

# 🗁 Understanding the Recursion Tree

For an array containing eight elements, Merge Sort creates a balanced recursion tree.

```mermaid
flowchart TD
    A["8 elements"] --> B["4 elements"]
    A --> C["4 elements"]

    B --> D["2 elements"]
    B --> E["2 elements"]

    C --> F["2 elements"]
    C --> G["2 elements"]

    D --> H["1 element"]
    D --> I["1 element"]

    E --> J["1 element"]
    E --> K["1 element"]

    F --> L["1 element"]
    F --> M["1 element"]

    G --> N["1 element"]
    G --> O["1 element"]
```

Each level divides the problem approximately in half.

The number of levels is logarithmic:

\[
\log_2 n
\]

For eight elements:

\[
\log_2 8 = 3
\]

Therefore, the division phase has three levels before reaching individual elements.

# 🗁 Merge Operation in Detail

The merge operation is the fundamental component responsible for maintaining sorted order.

Consider two already sorted arrays:

```typescript
const left = [2, 5, 8];
const right = [1, 3, 7];
```

Initialize two pointers:

```typescript
let i = 0;
let j = 0;
```

The pointers track the next unprocessed element in each array.

| Step | Left Value | Right Value | Selected | Result |
|---|---:|---:|---:|---|
| 1 | 2 | 1 | 1 | `[1]` |
| 2 | 2 | 3 | 2 | `[1, 2]` |
| 3 | 5 | 3 | 3 | `[1, 2, 3]` |
| 4 | 5 | 7 | 5 | `[1, 2, 3, 5]` |
| 5 | 8 | 7 | 7 | `[1, 2, 3, 5, 7]` |
| 6 | 8 | Empty | 8 | `[1, 2, 3, 5, 7, 8]` |

The final merged array is:

```typescript
[1, 2, 3, 5, 7, 8]
```

# 🗁 Iterative Merge Sort

Merge Sort can also be implemented without recursive function calls.

Bottom-up Merge Sort starts with subarrays of size one and repeatedly merges adjacent portions.

The subarray size doubles after each pass:

```text
1 → 2 → 4 → 8 → 16 → ...
```

This approach eliminates recursion overhead and makes the algorithm iterative.

```typescript
function iterativeMergeSort(
  values: number[]
): number[] {
  const n = values.length;

  const source = [...values];
  const target = new Array<number>(n);

  for (let width = 1; width < n; width *= 2) {
    for (let left = 0; left < n; left += width * 2) {
      const middle = Math.min(
        left + width,
        n
      );

      const right = Math.min(
        left + width * 2,
        n
      );

      let i = left;
      let j = middle;
      let k = left;

      while (i < middle && j < right) {
        if (source[i] <= source[j]) {
          target[k++] = source[i++];
        } else {
          target[k++] = source[j++];
        }
      }

      while (i < middle) {
        target[k++] = source[i++];
      }

      while (j < right) {
        target[k++] = source[j++];
      }
    }

    source.splice(0, n, ...target);
  }

  return source;
}
```

The algorithm has \(O(n \log n)\) time complexity and \(O(n)\) auxiliary space.

For production use with large arrays, avoid copying an entire array through a spread operation such as `source.splice(0, n, ...target)`, because spreading a very large array into function arguments can exceed runtime argument limits.

A production implementation can instead swap source and target buffer references after each complete merging pass.

# 🗁 Efficient Iterative Implementation

The following version uses two reusable buffers and swaps their references after each pass.

```typescript
function bottomUpMergeSort(
  values: number[]
): number[] {
  const n = values.length;

  let source = [...values];
  let target = new Array<number>(n);

  for (let width = 1; width < n; width *= 2) {
    for (let left = 0; left < n; left += width * 2) {
      const middle = Math.min(
        left + width,
        n
      );

      const right = Math.min(
        left + width * 2,
        n
      );

      let i = left;
      let j = middle;
      let k = left;

      while (i < middle && j < right) {
        if (source[i] <= source[j]) {
          target[k++] = source[i++];
        } else {
          target[k++] = source[j++];
        }
      }

      while (i < middle) {
        target[k++] = source[i++];
      }

      while (j < right) {
        target[k++] = source[j++];
      }
    }

    [source, target] = [target, source];
  }

  return source;
}
```

The two arrays act as alternating source and destination buffers.

After each pass, the sorted runs are larger, and the buffers exchange their roles.

This implementation avoids recursive calls and repeated array allocation during merging.

# 🗁 In-Place Merge Sort

Traditional Merge Sort requires additional memory to merge sorted portions efficiently.

An in-place Merge Sort attempts to perform merging without allocating a separate array proportional to the input size.

However, achieving a practical, efficient in-place merge is considerably more complicated than standard Merge Sort.

Some in-place merging techniques use:

* Element rotation.
* Block rearrangement.
* Internal buffers.
* Specialized merging strategies.

A simple implementation that repeatedly shifts elements can achieve low auxiliary memory but may increase the overall time complexity beyond \(O(n \log n)\).

For most applications, the standard buffered implementation is preferable because it provides predictable \(O(n \log n)\) performance.

# 🗁 Generic Merge Sort

Merge Sort can sort any data type when a comparator is provided.

The comparator follows the conventional ordering contract:

* Negative value: The first element comes before the second.
* Positive value: The first element comes after the second.
* Zero: Both elements are equivalent for the sorting criterion.

```typescript
function mergeSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  if (values.length <= 1) {
    return [...values];
  }

  const middle = Math.floor(values.length / 2);

  const left = mergeSortBy(
    values.slice(0, middle),
    compare
  );

  const right = mergeSortBy(
    values.slice(middle),
    compare
  );

  const result: T[] = [];

  let i = 0;
  let j = 0;

  while (i < left.length && j < right.length) {
    if (compare(left[i], right[j]) <= 0) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  while (i < left.length) {
    result.push(left[i++]);
  }

  while (j < right.length) {
    result.push(right[j++]);
  }

  return result;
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

const sortedProducts = mergeSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

This implementation maintains stability by selecting the left element whenever the comparator considers two elements equal.

# 🗁 Stability

Merge Sort is a stable sorting algorithm when implemented correctly.

Stability means that elements with equal sorting keys preserve their original relative order.

Consider:

```typescript
type Student = {
  name: string;
  score: number;
};

const students: Student[] = [
  { name: "Alice", score: 90 },
  { name: "Bob", score: 75 },
  { name: "Charlie", score: 90 },
  { name: "David", score: 80 }
];
```

Sorting by score produces:

```typescript
[
  { name: "Bob", score: 75 },
  { name: "David", score: 80 },
  { name: "Alice", score: 90 },
  { name: "Charlie", score: 90 }
]
```

Alice and Charlie have equal scores.

Their original relative order remains unchanged.

The key implementation detail is:

```typescript
if (compare(left[i], right[j]) <= 0) {
  result.push(left[i++]);
}
```

Choosing from the left portion first when elements are equal preserves stability.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

Merge Sort repeatedly divides the array into approximately equal halves.

The recurrence relation is:

\[
T(n)=2T\left(\frac{n}{2}\right)+O(n)
\]

Where:

* \(2T(n/2)\) represents sorting two halves.
* \(O(n)\) represents merging the two sorted halves.

Using the Master Theorem:

\[
T(n)=O(n\log n)
\]

**Best Case**

Even if the input is already sorted, the standard implementation still divides and merges the array.

\[
O(n\log n)
\]

**Average Case**

The algorithm performs logarithmic levels of division and linear work per level.

\[
O(n\log n)
\]

**Worst Case**

The same division and merging structure is maintained regardless of the input order.

\[
O(n\log n)
\]

**Auxiliary Space**

The standard array-based implementation requires additional buffers proportional to the input size.

\[
O(n)
\]

Recursive implementations also use \(O(\log n)\) call-stack space for a balanced recursion tree. The auxiliary array allocation dominates the total additional space.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n\log n)\) | Division and merging still occur |
| Average | \(O(n\log n)\) | Linear merging at each level |
| Worst | \(O(n\log n)\) | Predictable recursive structure |
| Auxiliary array space | \(O(n)\) | Temporary merge buffers |
| Recursive stack | \(O(\log n)\) | Balanced recursion depth |
| Stable | Yes | With correct tie handling |

# 🗁 Advantages

* Predictable \(O(n\log n)\) time complexity.
* Stable sorting when implemented correctly.
* Performs consistently regardless of input order.
* Suitable for large datasets.
* Works effectively with linked lists.
* Supports external sorting when data does not fit into memory.
* Divide and Conquer structure makes the algorithm conceptually clear.
* Naturally supports parallel execution of independent subproblems.

# 🗁 Disadvantages

* Requires additional memory for array-based merging.
* Recursive implementations use call-stack space.
* Can have higher constant overhead than simpler algorithms for small arrays.
* Standard implementations are not naturally in-place.
* May involve significant memory allocation if implemented with repeated slicing and temporary arrays.

# 🗁 Merge Sort for Linked Lists

Merge Sort is particularly suitable for linked lists.

Unlike arrays, linked lists do not require elements to be shifted when merging.

The algorithm can divide a linked list using slow and fast pointers, recursively sort each half, and merge the sorted lists by rearranging node references.

This allows linked-list Merge Sort to achieve:

* Time complexity: \(O(n\log n)\).
* Auxiliary space: \(O(\log n)\) for recursive calls.
* Additional node allocation: \(O(1)\), excluding the recursion stack.

An iterative linked-list implementation can eliminate recursive call-stack usage.

# 🗁 External Merge Sort

External Merge Sort is designed for datasets that are too large to fit into main memory.

It divides a large dataset into smaller chunks, sorts each chunk independently, and writes the sorted chunks to external storage.

These sorted chunks are then merged to produce the final sorted output.

Typical steps:

* Read a manageable portion of the dataset into memory.
* Sort the portion.
* Write the sorted portion to disk as a sorted run.
* Repeat until all data has been processed.
* Merge the sorted runs, often using a multiway merge.
* Write the final sorted result.

```mermaid
flowchart TD
    A["Large Dataset on Disk"] --> B["Read Memory-Sized Chunks"]
    B --> C["Sort Each Chunk"]
    C --> D["Write Sorted Runs to Disk"]
    D --> E["Multiway Merge"]
    E --> F["Final Sorted Dataset"]
```

External Merge Sort is widely useful in database systems, data processing pipelines, and large-scale file sorting.

# 🗁 When to Use Merge Sort

Merge Sort is a strong choice when:

* Predictable \(O(n\log n)\) performance is required.
* Stable sorting is important.
* Sorting large collections.
* Working with linked lists.
* Processing datasets larger than available memory.
* Implementing external sorting.
* Parallelizing independent sorting operations.

For small arrays, Insertion Sort may be faster because of its lower overhead.

# 🗁 Common Mistakes

* Forgetting the base case and causing infinite recursion.
* Dividing the array incorrectly.
* Merging arrays that are not already sorted.
* Forgetting to copy remaining elements after one side is exhausted.
* Incrementing the wrong pointer during merging.
* Using the wrong comparison condition when stability is required.
* Confusing total space complexity with recursion stack space.
* Assuming standard array-based Merge Sort is in-place.
* Repeatedly allocating unnecessary temporary arrays.
* Assuming an \(O(n\log n)\) comparison count means \(O(\log n)\) total time.

# 🗁 Practice Problems

**Fundamentals**

* Implement recursive Merge Sort.
* Implement the merge operation independently.
* Sort an array containing duplicate values.
* Sort an array of negative and positive numbers.
* Trace the division and merging phases manually.

**Optimization**

* Implement bottom-up Merge Sort.
* Use reusable temporary buffers.
* Implement generic comparator-based Merge Sort.
* Avoid unnecessary allocations.
* Compare recursive and iterative implementations.

**Advanced Practice**

* Implement stable sorting of objects.
* Sort a linked list using Merge Sort.
* Implement external Merge Sort conceptually.
* Count inversions in an array using a modified merge operation.
* Find the number of smaller elements after each element.
* Implement parallel Merge Sort.
* Benchmark Merge Sort against Quick Sort and Heap Sort.

# 🗁 Key Takeaways

* Merge Sort is a Divide and Conquer sorting algorithm.
* It repeatedly divides an array into smaller portions and merges sorted portions.
* Its best, average, and worst-case time complexities are all \(O(n\log n)\).
* Standard array-based Merge Sort requires \(O(n)\) auxiliary space.
* It is stable when equal elements are merged in their original relative order.
* Bottom-up Merge Sort avoids recursive function calls.
* Merge Sort is particularly suitable for linked lists and external sorting.
* It provides predictable performance for large datasets.
