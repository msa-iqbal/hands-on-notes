# Heap Sort

**Heap Sort** is a comparison-based sorting algorithm that uses a Binary Heap to arrange elements in ascending or descending order.

It works by transforming an unsorted array into a Max-Heap or Min-Heap, then repeatedly extracting the root element and placing it in its correct sorted position.

Heap Sort is an in-place sorting algorithm with a worst-case time complexity of \(O(n \log n)\).

# 🗁 What Is Heap Sort?

Heap Sort uses the Heap data structure to sort elements efficiently.

For ascending order, it typically uses a Max-Heap:

* The largest element is stored at the root.
* The root is exchanged with the last element in the unsorted portion.
* The Heap size is reduced.
* The Heap Property is restored.
* The process repeats until the array is sorted.

For descending order, a Min-Heap can be used in the same way.

# 🗁 Heap Sort Workflow

Heap Sort consists of two major phases:

**Heap Construction**

Convert the unsorted array into a Max-Heap.

**Repeated Extraction**

Move the largest element to the end of the array and restore the Heap Property for the remaining elements.

```mermaid
flowchart TD
    A["Unsorted Array"] --> B["Build Max-Heap"]
    B --> C["Swap Root with Last Unsorted Element"]
    C --> D["Reduce Heap Size"]
    D --> E["Sift Down Root"]
    E --> F{"More than one element?"}
    F -->|Yes| C
    F -->|No| G["Sorted Array"]
```

# 🗁 Example

Consider the following array:

```text
[4, 10, 3, 5, 1]
```

First, construct a Max-Heap:

```text
        10
       /  \
      5    3
     / \
    4   1
```

Its array representation is:

```text
[10, 5, 3, 4, 1]
```

The root contains the largest element.

Exchange the root with the final element:

```text
[1, 5, 3, 4, 10]
```

The element `10` is now in its final sorted position.

Restore the Max-Heap in the remaining unsorted portion:

```text
        5
       / \
      4   3
     /
    1
```

Continue extracting the maximum:

```text
[4, 1, 3, 5, 10]
[3, 1, 4, 5, 10]
[1, 3, 4, 5, 10]
```

The final sorted array is:

```text
[1, 3, 4, 5, 10]
```

# 🗁 Array Representation of a Heap

Heap Sort operates directly on an array rather than requiring a separate tree structure.

For a zero-indexed array, the relationships are:

For a node at index \(i\):

**Left Child**

\[
2i + 1
\]

**Right Child**

\[
2i + 2
\]

**Parent**

\[
\left\lfloor \frac{i-1}{2} \right\rfloor
\]

These index relationships allow Heap Sort to manipulate a binary tree without allocating separate node objects.

# 🗁 Building a Max-Heap

The first phase is constructing a Max-Heap from the unsorted array.

A Max-Heap requires every parent node to be greater than or equal to its children.

The most efficient conventional construction method is bottom-up heapification.

Start from the last non-leaf node:

\[
\left\lfloor \frac{n}{2} \right\rfloor - 1
\]

Then apply Sift Down to each node, moving backward toward the root.

Leaf nodes do not need heapification because they already satisfy the Heap Property.

# 🗁 Sift Down Operation

Sift Down restores the Max-Heap Property for a node by moving it downward when one of its children is larger.

The procedure:

1. Identify the current node.
2. Find its left and right children.
3. Select the largest among the current node and its existing children.
4. If the current node is already largest, stop.
5. Otherwise, swap it with the largest child.
6. Continue from the child's previous position.

This operation takes \(O(\log n)\) time because a binary Heap has logarithmic height.

# 🗁 Heap Sort Algorithm

The complete ascending Heap Sort algorithm:

```text
HEAP-SORT(array):
    n = length(array)

    BUILD-MAX-HEAP(array)

    for end = n - 1 down to 1:
        swap array[0] and array[end]

        heapSize = end

        SIFT-DOWN(array, 0, heapSize)
```

The `end` index separates the sorted suffix from the remaining Heap.

After each extraction, the sorted portion grows by one element.

# 🗁 TypeScript Implementation

The following implementation sorts a numeric array in ascending order.

```typescript
function heapSort(array: number[]): number[] {
  const result = [...array];

  const siftDown = (
    heapSize: number,
    startIndex: number
  ): void => {
    let index = startIndex;

    while (true) {
      const left = 2 * index + 1;
      const right = 2 * index + 2;

      let largest = index;

      if (
        left < heapSize &&
        result[left] > result[largest]
      ) {
        largest = left;
      }

      if (
        right < heapSize &&
        result[right] > result[largest]
      ) {
        largest = right;
      }

      if (largest === index) {
        break;
      }

      [result[index], result[largest]] = [
        result[largest],
        result[index]
      ];

      index = largest;
    }
  };

  const n = result.length;

  // Build a Max-Heap.
  for (
    let index = Math.floor(n / 2) - 1;
    index >= 0;
    index--
  ) {
    siftDown(n, index);
  }

  // Extract the maximum element repeatedly.
  for (let end = n - 1; end > 0; end--) {
    [result[0], result[end]] = [
      result[end],
      result[0]
    ];

    siftDown(end, 0);
  }

  return result;
}
```

The implementation returns a new sorted array and leaves the original input unchanged.

# 🗁 Using Heap Sort

```typescript
const numbers = [4, 10, 3, 5, 1];

const sorted = heapSort(numbers);

console.log(sorted);
// [1, 3, 4, 5, 10]

console.log(numbers);
// [4, 10, 3, 5, 1]
```

The algorithm also handles:

**Empty Array**

```typescript
heapSort([]);
// []
```

**Single Element**

```typescript
heapSort([42]);
// [42]
```

**Duplicate Values**

```typescript
heapSort([5, 2, 5, 1, 2]);
// [1, 2, 2, 5, 5]
```

**Already Sorted Array**

```typescript
heapSort([1, 2, 3, 4, 5]);
// [1, 2, 3, 4, 5]
```

**Reverse Sorted Array**

```typescript
heapSort([5, 4, 3, 2, 1]);
// [1, 2, 3, 4, 5]
```

# 🗁 In-Place Heap Sort

The previous implementation copies the input array:

```typescript
const result = [...array];
```

This preserves the original input but requires \(O(n)\) additional space.

A conventional in-place Heap Sort operates directly on the original array.

The main difference is that it does not create a copy.

```typescript
function heapSortInPlace(array: number[]): void {
  const n = array.length;

  const siftDown = (
    heapSize: number,
    startIndex: number
  ): void => {
    let index = startIndex;

    while (true) {
      const left = 2 * index + 1;
      const right = 2 * index + 2;

      let largest = index;

      if (
        left < heapSize &&
        array[left] > array[largest]
      ) {
        largest = left;
      }

      if (
        right < heapSize &&
        array[right] > array[largest]
      ) {
        largest = right;
      }

      if (largest === index) {
        return;
      }

      [array[index], array[largest]] = [
        array[largest],
        array[index]
      ];

      index = largest;
    }
  };

  // Build a Max-Heap.
  for (
    let index = Math.floor(n / 2) - 1;
    index >= 0;
    index--
  ) {
    siftDown(n, index);
  }

  // Move maximum elements into their final positions.
  for (let end = n - 1; end > 0; end--) {
    [array[0], array[end]] = [
      array[end],
      array[0]
    ];

    siftDown(end, 0);
  }
}
```

Usage:

```typescript
const values = [9, 4, 7, 1, 3, 6];

heapSortInPlace(values);

console.log(values);
// [1, 3, 4, 6, 7, 9]
```

The in-place implementation uses \(O(1)\) auxiliary space because it performs sorting through swaps and iterative Sift Down operations.

# 🗁 Why Build Heap Takes O(n)

A common misconception is that building a Heap takes \(O(n \log n)\) because each Sift Down operation can take \(O(\log n)\).

However, bottom-up Heap construction takes \(O(n)\).

The reason is that most nodes are near the leaves and require very little movement.

* Approximately half of all nodes are leaves and require no Sift Down.
* Approximately one-quarter of nodes are one level above the leaves.
* Approximately one-eighth are two levels above the leaves.
* Only a small number of nodes are near the root.

The total work can be bounded by:

\[
T(n) =
O\left(
n\sum_{h=0}^{\lfloor\log n\rfloor}
\frac{h}{2^{h+1}}
\right)
\]

The infinite series converges to a constant:

\[
\sum_{h=0}^{\infty}\frac{h}{2^{h+1}} = 1
\]

Therefore:

\[
T(n) = O(n)
\]

This is why bottom-up Heap construction is linear rather than \(O(n \log n)\).

# 🗁 Heap Sort Time Complexity

Heap Sort has two major phases.

**Heap Construction**

\[
O(n)
\]

**Repeated Extraction**

There are \(n-1\) extraction steps, each requiring at most \(O(\log n)\).

\[
O(n\log n)
\]

Combined:

\[
O(n) + O(n\log n)
\]

Therefore:

\[
\boxed{O(n\log n)}
\]

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

Heap Sort maintains this asymptotic time complexity regardless of the initial ordering of the elements.

# 🗁 Heap Sort Space Complexity

The conventional in-place algorithm uses:

\[
O(1)
\]

Auxiliary space.

It does not require an additional array or recursive call stack when implemented iteratively.

The copying implementation requires \(O(n)\) additional space for its result array.

| Implementation | Auxiliary Space |
|---|---|
| In-place iterative Heap Sort | O(1) |
| Copy-based Heap Sort | O(n) |
| Recursive Sift Down | O(log n) stack in the worst case |

# 🗁 Heap Sort Properties

| Property | Heap Sort |
|---|---|
| Algorithm Type | Comparison-based |
| Data Structure | Binary Heap |
| Time Complexity | O(n log n) |
| Auxiliary Space | O(1) in-place |
| Stable | No |
| In-place | Yes |
| Adaptive | No |
| Recursive Requirement | No |

# 🗁 Is Heap Sort Stable?

Heap Sort is generally not stable.

A stable sorting algorithm preserves the relative order of elements with equal sorting keys.

Heap Sort may exchange elements across distant positions, changing the relative order of equal elements.

For example, consider:

```text
[
  { name: "A", score: 5 },
  { name: "B", score: 5 },
  { name: "C", score: 3 }
]
```

A Heap Sort implementation that compares only `score` does not guarantee that A remains before B.

Stability can be introduced by using original indices as secondary comparison keys, but this adds metadata and changes the implementation requirements.

# 🗁 Heap Sort vs Other Sorting Algorithms

| Algorithm | Best | Average | Worst | Stable | In-Place |
|---|---:|---:|---:|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | Yes | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | No | Yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | Yes | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Yes | Usually No |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | No | Usually Yes |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | No | Yes |

Heap Sort offers a worst-case \(O(n \log n)\) guarantee while requiring constant auxiliary space in its conventional iterative in-place form.

# 🗁 Advantages of Heap Sort

* Guaranteed \(O(n \log n)\) worst-case time complexity.
* In-place sorting is possible.
* Requires only \(O(1)\) auxiliary space in its iterative form.
* Does not degrade to \(O(n^2)\) like conventional Quick Sort can.
* Does not require a separate auxiliary array like conventional Merge Sort.
* Works independently of the initial arrangement of elements.

# 🗁 Disadvantages of Heap Sort

* It is not stable by default.
* It is not adaptive to already sorted input.
* Its memory access pattern is less cache-friendly than some alternative sorting algorithms.
* It can perform more comparisons and swaps than practical implementations of Quick Sort.
* Its implementation is more complex than elementary sorting algorithms.

# 🗁 Common Heap Sort Mistakes

* Starting Heap construction from the wrong index.
* Using a Min-Heap when ascending order requires a Max-Heap in the standard extraction approach.
* Forgetting to reduce the Heap size after each extraction.
* Allowing Sift Down to access elements in the sorted suffix.
* Selecting the wrong child during Sift Down.
* Confusing the Heap size with the array length.
* Assuming bottom-up Heap construction takes \(O(n \log n)\).
* Claiming Heap Sort is stable.
* Claiming a copy-based implementation uses \(O(1)\) auxiliary space.
* Forgetting to handle empty and single-element arrays.

# 🗁 When to Use Heap Sort

Heap Sort is appropriate when:

* A guaranteed \(O(n \log n)\) worst-case sorting time is required.
* Auxiliary memory must remain constant.
* Stability is not required.
* Predictable asymptotic performance is more important than optimizing typical cache behavior.

It may not be the best choice when:

* Stable ordering is required.
* The input is often nearly sorted and an adaptive algorithm is preferable.
* Practical runtime and cache efficiency favor a highly optimized sorting implementation.

# 🗁 Summary

Heap Sort is a comparison-based sorting algorithm that uses a Binary Heap to organize elements.

Its main steps are:

1. Build a Max-Heap.
2. Exchange the root with the last unsorted element.
3. Reduce the Heap size.
4. Restore the Max-Heap Property.
5. Repeat until the array is sorted.

Important characteristics:

* Heap construction takes \(O(n)\).
* Each extraction takes \(O(\log n)\).
* Best, average, and worst-case time complexity are \(O(n \log n)\).
* Iterative in-place Heap Sort requires \(O(1)\) auxiliary space.
* Heap Sort is not stable by default.
* It provides predictable worst-case performance.

Heap Sort demonstrates how a Heap can be used not only for priority-based processing but also for efficient sorting.
