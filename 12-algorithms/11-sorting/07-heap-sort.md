# Heap Sort

Heap Sort is a comparison-based sorting algorithm that uses a **Binary Heap** data structure to arrange elements in a specific order.

It works by transforming an array into a heap, repeatedly extracting the maximum or minimum element, and placing it into its final sorted position.

For ascending sorting, Heap Sort typically uses a Max-Heap:

* The largest element is stored at the root.
* The root is exchanged with the last element in the unsorted portion.
* The heap size is reduced.
* The heap property is restored.
* The process repeats until the array is sorted.

Heap Sort provides guaranteed \(O(n\log n)\) time complexity in its best, average, and worst cases.

It also performs sorting in place, requiring \(O(1)\) auxiliary space when implemented iteratively.

# 🗁 Understanding Binary Heap

A Binary Heap is a complete binary tree that satisfies a heap-order property.

There are two common types:

**Max-Heap**

Every parent node is greater than or equal to its children.

The largest element is at the root.

**Min-Heap**

Every parent node is smaller than or equal to its children.

The smallest element is at the root.

Heap Sort for ascending order generally uses a Max-Heap.

# 🗁 Array Representation of a Heap

A Binary Heap is commonly represented using an array rather than explicit tree nodes.

For an element at index \(i\), its child and parent indexes are:

**Left Child**

\[
2i+1
\]

**Right Child**

\[
2i+2
\]

**Parent**

\[
\left\lfloor\frac{i-1}{2}\right\rfloor
\]

Example:

```typescript
const values = [50, 30, 40, 10, 20, 35, 25];
```

Tree representation:

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["40"]
    B --> D["10"]
    B --> E["20"]
    C --> F["35"]
    C --> G["25"]
```

The array represents the same tree in level-order traversal.

# 🗁 Core Idea

Consider:

```typescript
const numbers = [4, 10, 3, 5, 1];
```

First, construct a Max-Heap.

```text
       10
      /  \
     5    3
    / \
   4   1
```

Its array representation is:

```typescript
[10, 5, 3, 4, 1]
```

The largest element, `10`, is at the root.

Swap the root with the final element:

```typescript
[1, 5, 3, 4, 10]
```

The element `10` is now in its final sorted position.

Restore the Max-Heap property in the remaining unsorted portion:

```typescript
[5, 4, 3, 1, 10]
```

Repeat the process until all elements are sorted:

```typescript
[1, 3, 4, 5, 10]
```

# 🗁 How Heap Sort Works

Heap Sort consists of two major phases.

**Build Max-Heap**

Transform the input array into a Max-Heap.

The maximum element moves to the root.

**Extract Maximum Repeatedly**

* Swap the root with the final element of the heap.
* Reduce the heap size by one.
* Restore the Max-Heap property using sift-down.
* Repeat until the heap contains one element.

The sorted portion grows from right to left.

# 🗁 Visual Representation

```mermaid
flowchart TD
    A["Input Array"] --> B["Build Max-Heap"]
    B --> C["Largest Element at Root"]
    C --> D["Swap Root with Last Heap Element"]
    D --> E["Reduce Heap Size"]
    E --> F["Restore Max-Heap Property"]
    F --> G{"Heap Size Greater Than 1?"}
    G -->|Yes| C
    G -->|No| H["Sorted Array"]
```

# 🗁 Heap Sort Algorithm

The algorithm uses three fundamental operations:

* Build a Max-Heap.
* Extract the maximum element.
* Restore the heap property using sift-down.

The array is divided into two logical regions:

* **Heap region:** Elements that still need sorting.
* **Sorted region:** Elements already placed in their final positions.

Initially, the entire array belongs to the heap region.

# 🗁 TypeScript Implementation

```typescript
function heapSort(values: number[]): number[] {
  const arr = [...values];

  const n = arr.length;

  function siftDown(
    root: number,
    heapSize: number
  ): void {
    while (true) {
      let largest = root;

      const left = 2 * root + 1;
      const right = 2 * root + 2;

      if (
        left < heapSize &&
        arr[left] > arr[largest]
      ) {
        largest = left;
      }

      if (
        right < heapSize &&
        arr[right] > arr[largest]
      ) {
        largest = right;
      }

      if (largest === root) {
        return;
      }

      [arr[root], arr[largest]] = [
        arr[largest],
        arr[root]
      ];

      root = largest;
    }
  }

  // Build Max-Heap.
  for (
    let i = Math.floor(n / 2) - 1;
    i >= 0;
    i--
  ) {
    siftDown(i, n);
  }

  // Extract maximum elements.
  for (let end = n - 1; end > 0; end--) {
    [arr[0], arr[end]] = [
      arr[end],
      arr[0]
    ];

    siftDown(0, end);
  }

  return arr;
}

const numbers = [4, 10, 3, 5, 1];

console.log(heapSort(numbers));
// [1, 3, 4, 5, 10]
```

This implementation returns a sorted copy and preserves the original array.

# 🗁 Implementation Explanation

**Copying the Input**

```typescript
const arr = [...values];
```

Creates a separate array for sorting.

**Calculating the Array Length**

```typescript
const n = arr.length;
```

Stores the number of elements.

**Sift-Down Operation**

```typescript
function siftDown(
  root: number,
  heapSize: number
): void
```

Restores the Max-Heap property for the subtree rooted at the specified index.

The `heapSize` parameter defines the active heap region.

Elements beyond that boundary belong to the sorted portion and must not be modified.

**Finding the Children**

```typescript
const left = 2 * root + 1;
const right = 2 * root + 2;
```

Calculates the child indexes of the current node.

**Finding the Largest Element**

```typescript
let largest = root;
```

Initially assumes the current node is the largest.

The algorithm compares its value with both children.

**Restoring the Heap Property**

```typescript
if (largest === root) {
  return;
}
```

If neither child is greater than the root, the heap property is satisfied.

Otherwise, the root is exchanged with the largest child, and the process continues downward.

**Building the Max-Heap**

```typescript
for (
  let i = Math.floor(n / 2) - 1;
  i >= 0;
  i--
) {
  siftDown(i, n);
}
```

Starts from the last non-leaf node and processes nodes in reverse level order.

Leaf nodes already satisfy the heap property.

**Extracting Maximum Elements**

```typescript
for (let end = n - 1; end > 0; end--) {
  [arr[0], arr[end]] = [
    arr[end],
    arr[0]
  ];

  siftDown(0, end);
}
```

Moves the maximum element to its final position and restores the heap property in the remaining unsorted portion.

# 🗁 Building a Max-Heap

Building a Max-Heap is the first major step in Heap Sort.

A common mistake is inserting elements one at a time into an initially empty heap.

That approach takes \(O(n\log n)\) time.

However, Heap Sort can construct a heap more efficiently using bottom-up heap construction.

**Bottom-Up Construction**

* Start at the last non-leaf node.
* Apply sift-down.
* Move toward the root.
* Continue until the root is processed.

The last non-leaf node is:

\[
\left\lfloor\frac{n}{2}\right\rfloor-1
\]

Why?

For an array of length \(n\), every index greater than this value represents a leaf node.

Leaf nodes do not require heapification.

# 🗁 Why Bottom-Up Heap Construction Is O(n)

Although a single sift-down operation can take \(O(\log n)\), building the entire heap takes only \(O(n)\).

The reason is that most nodes are close to the leaves and require very little movement.

For a complete binary tree:

* Approximately half the nodes are leaves.
* Approximately one-quarter are one level above leaves.
* Approximately one-eighth are two levels above leaves.

The total work is bounded by:

\[
O\left(
n\sum_{h=0}^{\infty}\frac{h}{2^h}
\right)
\]

Since the series converges:

\[
\sum_{h=0}^{\infty}\frac{h}{2^h}=2
\]

Therefore:

\[
O(n)
\]

This makes bottom-up construction more efficient than inserting all elements individually.

# 🗁 Sift-Down Operation

Sift-down moves an element downward until the heap property is restored.

For a Max-Heap:

* Compare the current node with its children.
* Find the largest among them.
* If a child is larger, swap the current node with that child.
* Continue from the child's position.
* Stop when the current node is greater than or equal to both children.

Example:

```text
Before:

       2
      / \
     9   7
    /
   4
```

Swap `2` with `9`:

```text
       9
      / \
     2   7
    /
   4
```

Continue downward and swap `2` with `4`:

```text
       9
      / \
     4   7
    /
   2
```

The Max-Heap property is restored.

# 🗁 Sift-Up vs Sift-Down

Both operations maintain heap order, but they solve different problems.

| Operation | Direction | Typical Usage |
|---|---|---|
| Sift-Up | Bottom to top | Inserting a new element |
| Sift-Down | Top to bottom | Extracting root or building a heap |

Heap Sort primarily uses sift-down.

# 🗁 In-Place Heap Sort

The previous implementation creates a copy of the input array.

An in-place version modifies the original array directly.

```typescript
function heapSortInPlace(
  arr: number[]
): void {
  const n = arr.length;

  function siftDown(
    root: number,
    heapSize: number
  ): void {
    while (true) {
      let largest = root;

      const left = 2 * root + 1;
      const right = 2 * root + 2;

      if (
        left < heapSize &&
        arr[left] > arr[largest]
      ) {
        largest = left;
      }

      if (
        right < heapSize &&
        arr[right] > arr[largest]
      ) {
        largest = right;
      }

      if (largest === root) {
        break;
      }

      [arr[root], arr[largest]] = [
        arr[largest],
        arr[root]
      ];

      root = largest;
    }
  }

  for (
    let i = Math.floor(n / 2) - 1;
    i >= 0;
    i--
  ) {
    siftDown(i, n);
  }

  for (let end = n - 1; end > 0; end--) {
    [arr[0], arr[end]] = [
      arr[end],
      arr[0]
    ];

    siftDown(0, end);
  }
}

const numbers = [4, 10, 3, 5, 1];

heapSortInPlace(numbers);

console.log(numbers);
// [1, 3, 4, 5, 10]
```

This implementation uses constant auxiliary space:

\[
O(1)
\]

It does not allocate another array proportional to the input size and uses iterative sift-down rather than recursion.

# 🗁 Descending Order

For descending order, use a Min-Heap instead of a Max-Heap.

A Min-Heap places the smallest element at the root.

Repeatedly moving the minimum element to the end produces descending order.

Alternatively, a Max-Heap implementation can be adapted to place extracted maximum elements at the beginning by changing the extraction arrangement.

Using a Min-Heap with the standard root-to-end extraction pattern is straightforward.

```typescript
function heapSortDescending(
  values: number[]
): number[] {
  const arr = [...values];

  const n = arr.length;

  function siftDown(
    root: number,
    heapSize: number
  ): void {
    while (true) {
      let smallest = root;

      const left = 2 * root + 1;
      const right = 2 * root + 2;

      if (
        left < heapSize &&
        arr[left] < arr[smallest]
      ) {
        smallest = left;
      }

      if (
        right < heapSize &&
        arr[right] < arr[smallest]
      ) {
        smallest = right;
      }

      if (smallest === root) {
        return;
      }

      [arr[root], arr[smallest]] = [
        arr[smallest],
        arr[root]
      ];

      root = smallest;
    }
  }

  for (
    let i = Math.floor(n / 2) - 1;
    i >= 0;
    i--
  ) {
    siftDown(i, n);
  }

  for (let end = n - 1; end > 0; end--) {
    [arr[0], arr[end]] = [
      arr[end],
      arr[0]
    ];

    siftDown(0, end);
  }

  return arr;
}

console.log(
  heapSortDescending([4, 10, 3, 5, 1])
);

// [10, 5, 4, 3, 1]
```

# 🗁 Generic Heap Sort

Heap Sort can support custom data types through a comparator.

The comparator follows the conventional ordering contract:

* Negative value: The first element comes before the second.
* Positive value: The first element comes after the second.
* Zero: Both elements are equivalent for the sorting criterion.

The following implementation sorts in ascending order.

```typescript
function heapSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  const n = arr.length;

  function siftDown(
    root: number,
    heapSize: number
  ): void {
    while (true) {
      let largest = root;

      const left = 2 * root + 1;
      const right = 2 * root + 2;

      if (
        left < heapSize &&
        compare(arr[left], arr[largest]) > 0
      ) {
        largest = left;
      }

      if (
        right < heapSize &&
        compare(arr[right], arr[largest]) > 0
      ) {
        largest = right;
      }

      if (largest === root) {
        return;
      }

      [arr[root], arr[largest]] = [
        arr[largest],
        arr[root]
      ];

      root = largest;
    }
  }

  // Build Max-Heap.
  for (
    let i = Math.floor(n / 2) - 1;
    i >= 0;
    i--
  ) {
    siftDown(i, n);
  }

  // Extract maximum elements.
  for (let end = n - 1; end > 0; end--) {
    [arr[0], arr[end]] = [
      arr[end],
      arr[0]
    ];

    siftDown(0, end);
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

const sortedProducts = heapSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

The comparator determines which product should appear first.

# 🗁 Stability

Standard Heap Sort is **not stable**.

A sorting algorithm is stable when elements with equal sorting keys preserve their original relative order.

Heap Sort repeatedly exchanges the root with the last element of the active heap.

These exchanges can change the relative positions of elements that have equal keys.

For example:

```typescript
type Item = {
  name: string;
  value: number;
};

const items: Item[] = [
  { name: "A", value: 4 },
  { name: "B", value: 2 },
  { name: "C", value: 4 }
];
```

When sorting by value, Heap Sort does not guarantee that `A` remains before `C`.

A stable sorting variant can use additional original-position information or a different algorithmic strategy, but standard in-place Heap Sort is unstable.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

Heap Sort has two main phases.

**Building the Heap**

Bottom-up heap construction requires:

\[
O(n)
\]

**Extracting Elements**

There are \(n-1\) extraction operations.

Each extraction restores the heap property using sift-down.

A sift-down operation takes:

\[
O(\log n)
\]

Therefore, extraction requires:

\[
O(n\log n)
\]

**Total Time Complexity**

\[
O(n)+O(n\log n)
\]

Therefore:

\[
O(n\log n)
\]

**Best Case**

The algorithm still builds a heap and performs extraction operations.

\[
O(n\log n)
\]

**Average Case**

\[
O(n\log n)
\]

**Worst Case**

\[
O(n\log n)
\]

**Auxiliary Space**

The iterative in-place implementation uses a fixed number of variables.

\[
O(1)
\]

A recursive sift-down implementation can require \(O(\log n)\) call-stack space.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n\log n)\) | Heap construction and extraction |
| Average | \(O(n\log n)\) | Repeated heap restoration |
| Worst | \(O(n\log n)\) | Guaranteed upper bound |
| Auxiliary space | \(O(1)\) | Iterative in-place version |
| Stable | No | Standard implementation |

# 🗁 Heap Sort vs Other Sorting Algorithms

| Characteristic | Heap Sort | Merge Sort | Quick Sort |
|---|---|---|---|
| Best time | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) |
| Average time | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) |
| Worst time | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) |
| Auxiliary space | \(O(1)\) | \(O(n)\) | Typically \(O(\log n)\) |
| Stable | No | Yes | No |
| In-place | Yes | No, standard version | Yes, partitioning |
| Main technique | Heap | Divide and Conquer | Divide and Conquer |

Heap Sort provides guaranteed \(O(n\log n)\) performance with constant auxiliary space, making it useful when memory usage and worst-case guarantees matter.

# 🗁 Advantages

* Guaranteed \(O(n\log n)\) time complexity.
* In-place implementation requires \(O(1)\) auxiliary space.
* Does not require additional arrays proportional to the input size.
* Performs consistently across different input arrangements.
* Uses the well-understood Binary Heap data structure.
* Suitable when worst-case performance guarantees are important.

# 🗁 Disadvantages

* Standard Heap Sort is unstable.
* Often has poorer cache locality than array-based algorithms such as Quick Sort.
* Requires heap construction and repeated sift-down operations.
* Can have larger constant overhead than simpler algorithms for small inputs.
* Does not benefit substantially from already sorted input.

# 🗁 When to Use Heap Sort

Heap Sort is appropriate when:

* Guaranteed \(O(n\log n)\) time is required.
* Auxiliary memory must remain constant.
* In-place sorting is important.
* Worst-case performance matters.
* Stability is not required.

Merge Sort is generally preferable when stability is required.

Quick Sort is often preferred when average-case performance and practical cache behavior are more important.

# 🗁 Common Mistakes

* Building a Min-Heap when ascending sorting requires a Max-Heap.
* Starting heap construction from the wrong index.
* Using incorrect child-index calculations.
* Forgetting to reduce the active heap size after extraction.
* Allowing sift-down to access the sorted portion.
* Swapping with the wrong child.
* Forgetting to continue sift-down after a swap.
* Assuming heap construction by bottom-up heapification takes \(O(n\log n)\).
* Claiming Heap Sort is stable.
* Claiming recursive sift-down uses \(O(1)\) total auxiliary space.
* Confusing the heap region with the sorted region.

# 🗁 Practice Problems

**Fundamentals**

* Implement Heap Sort in ascending order.
* Implement Heap Sort in descending order.
* Build a Max-Heap from an unsorted array.
* Build a Min-Heap from an unsorted array.
* Implement sift-down independently.
* Count the number of heap extraction operations.

**Optimization**

* Implement an in-place Heap Sort.
* Implement iterative sift-down.
* Implement generic comparator-based Heap Sort.
* Compare bottom-up heap construction with repeated insertion.
* Measure comparisons and swaps.

**Advanced Practice**

* Implement Heap Sort for objects.
* Sort records by multiple properties.
* Compare Heap Sort with Merge Sort and Quick Sort.
* Implement a stable sorting strategy using original indexes.
* Find the kth-largest element using a heap.
* Find the kth-smallest element using a heap.
* Analyze Heap Sort's cache behavior.

# 🗁 Key Takeaways

* Heap Sort is a comparison-based sorting algorithm built around a Binary Heap.
* Ascending sorting typically uses a Max-Heap.
* Bottom-up heap construction takes \(O(n)\) time.
* Repeated extraction takes \(O(n\log n)\) time.
* Best, average, and worst-case time complexity are all \(O(n\log n)\).
* Iterative in-place Heap Sort uses \(O(1)\) auxiliary space.
* Standard Heap Sort is unstable.
* Heap Sort is useful when guaranteed performance and low memory usage are important.
