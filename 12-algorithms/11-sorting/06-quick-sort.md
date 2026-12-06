# Quick Sort

Quick Sort is a comparison-based sorting algorithm that uses the **Divide and Conquer** technique.

It works by selecting an element called a *pivot* and rearranging the other elements around it:

* Elements smaller than the pivot are placed before it.
* Elements greater than the pivot are placed after it.
* The pivot reaches its final sorted position.
* The process is recursively applied to the left and right partitions.

Quick Sort is widely used because of its excellent average-case performance and relatively low auxiliary memory requirements.

Its average time complexity is \(O(n\log n)\), although its worst-case time complexity is \(O(n^2)\).

# 🗁 Core Idea

Consider the following array:

```typescript
const numbers = [8, 3, 1, 7, 0, 10, 2];
```

Select `7` as the pivot.

Partition the array so that:

* Values smaller than `7` appear before it.
* Values greater than `7` appear after it.

One possible partition result is:

```typescript
[3, 1, 0, 2, 7, 8, 10]
```

The pivot `7` is now in its final sorted position.

Next, Quick Sort processes the left and right partitions independently.

```text
[3, 1, 0, 2] | 7 | [8, 10]
```

After recursively sorting both partitions:

```typescript
[0, 1, 2, 3, 7, 8, 10]
```

The entire array is sorted.

# 🗁 Divide and Conquer

Quick Sort applies three fundamental Divide and Conquer operations.

**Divide**

Choose a pivot and partition the array around it.

**Conquer**

Recursively sort the elements before and after the pivot.

**Combine**

Unlike Merge Sort, Quick Sort does not require a separate merging phase. Once the partitions are sorted, their arrangement already produces the final sorted array.

# 🗁 How Quick Sort Works

Consider:

```typescript
const values = [8, 3, 1, 7, 0, 10, 2];
```

Choose the last element, `2`, as the pivot.

Partition the array:

```text
[1, 0] | 2 | [8, 3, 7, 10]
```

The pivot is now correctly positioned.

Recursively sort the left partition:

```text
[1, 0] → [0, 1]
```

Recursively sort the right partition:

```text
[8, 3, 7, 10] → [3, 7, 8, 10]
```

The final array becomes:

```typescript
[0, 1, 2, 3, 7, 8, 10]
```

# 🗁 Visual Representation

```mermaid
flowchart TD
    A["Input Array"] --> B["Choose Pivot"]
    B --> C["Partition Array"]
    C --> D["Left Partition"]
    C --> E["Pivot in Final Position"]
    C --> F["Right Partition"]
    D --> G["Recursively Sort Left"]
    F --> H["Recursively Sort Right"]
    G --> I["Sorted Array"]
    E --> I
    H --> I
```

# 🗁 Pivot Selection

The pivot determines how the array is divided.

Different pivot-selection strategies can produce different partition sizes and affect performance.

Common strategies include:

**First Element**

Select the first element as the pivot.

```typescript
const pivot = arr[low];
```

**Last Element**

Select the last element as the pivot.

```typescript
const pivot = arr[high];
```

**Middle Element**

Select the middle element as the pivot.

```typescript
const pivot = arr[Math.floor((low + high) / 2)];
```

**Random Element**

Select a random element from the current partition.

```typescript
const randomIndex =
  low + Math.floor(Math.random() * (high - low + 1));
```

**Median of Three**

Choose the median value among the first, middle, and last elements.

Median-of-three selection often reduces the likelihood of highly unbalanced partitions on common input patterns, but it does not guarantee balanced partitions.

# 🗁 Partitioning

Partitioning is the most important operation in Quick Sort.

Its purpose is to rearrange elements around the pivot.

Two widely used partitioning schemes are:

* Lomuto Partition Scheme.
* Hoare Partition Scheme.

They use different pointer strategies and have different partition-function contracts.

# 🗁 Lomuto Partition Scheme

Lomuto partitioning commonly selects the last element as the pivot.

It maintains a boundary separating elements that are smaller than or equal to the pivot from the remaining elements.

The algorithm uses:

* `pivot`: The selected pivot value.
* `i`: The boundary of the smaller-element region.
* `j`: The scanning index.

**Partitioning Example**

```typescript
const values = [8, 3, 1, 7, 0, 10, 2];
```

Pivot:

```text
2
```

Initially:

```text
i = -1
j = 0
```

As the algorithm scans the array, values smaller than or equal to the pivot are moved toward the beginning.

After partitioning:

```typescript
[1, 0, 2, 7, 3, 10, 8]
```

The pivot is at index `2`.

Every element before index `2` is less than or equal to the pivot, and every element after it is greater than the pivot.

# 🗁 Lomuto Partition Implementation

```typescript
function lomutoPartition(
  arr: number[],
  low: number,
  high: number
): number {
  const pivot = arr[high];

  let i = low - 1;

  for (let j = low; j < high; j++) {
    if (arr[j] <= pivot) {
      i++;

      [arr[i], arr[j]] = [
        arr[j],
        arr[i]
      ];
    }
  }

  [arr[i + 1], arr[high]] = [
    arr[high],
    arr[i + 1]
  ];

  return i + 1;
}
```

The returned index represents the pivot's final position.

**Important:** After partitioning, the left and right partitions exclude the pivot index.

# 🗁 Quick Sort Using Lomuto Partition

```typescript
function quickSort(values: number[]): number[] {
  const arr = [...values];

  function sort(
    low: number,
    high: number
  ): void {
    if (low >= high) {
      return;
    }

    const pivotIndex = lomutoPartition(
      arr,
      low,
      high
    );

    sort(low, pivotIndex - 1);
    sort(pivotIndex + 1, high);
  }

  sort(0, arr.length - 1);

  return arr;
}

const numbers = [8, 3, 1, 7, 0, 10, 2];

console.log(quickSort(numbers));
// [0, 1, 2, 3, 7, 8, 10]
```

This implementation sorts a copied array and leaves the original input unchanged.

# 🗁 Implementation Explanation

**Copying the Input**

```typescript
const arr = [...values];
```

Creates a separate array so the original input is preserved.

**Recursive Function**

```typescript
function sort(
  low: number,
  high: number
): void
```

Sorts the portion of the array between the specified inclusive indexes.

**Base Case**

```typescript
if (low >= high) {
  return;
}
```

A partition containing zero or one element is already sorted.

**Partitioning**

```typescript
const pivotIndex = lomutoPartition(
  arr,
  low,
  high
);
```

Places the pivot into its final sorted position.

**Recursive Calls**

```typescript
sort(low, pivotIndex - 1);
sort(pivotIndex + 1, high);
```

Sorts the elements on both sides of the pivot without including the pivot itself.

# 🗁 In-Place Quick Sort

Quick Sort can modify the original array directly.

```typescript
function quickSortInPlace(
  arr: number[],
  low = 0,
  high = arr.length - 1
): void {
  if (low >= high) {
    return;
  }

  const pivotIndex = lomutoPartition(
    arr,
    low,
    high
  );

  quickSortInPlace(
    arr,
    low,
    pivotIndex - 1
  );

  quickSortInPlace(
    arr,
    pivotIndex + 1,
    high
  );
}

const numbers = [8, 3, 1, 7, 0, 10, 2];

quickSortInPlace(numbers);

console.log(numbers);
// [0, 1, 2, 3, 7, 8, 10]
```

This implementation does not allocate another array proportional to the input size.

However, recursive calls still consume call-stack memory.

# 🗁 Hoare Partition Scheme

Hoare partitioning is another widely used partitioning strategy.

It commonly selects the first element as the pivot and uses two pointers:

* A left pointer moves from the beginning toward the right.
* A right pointer moves from the end toward the left.

The pointers stop when they find elements on the wrong sides of the pivot.

Those elements are exchanged.

The process continues until the pointers cross.

Unlike Lomuto partitioning, Hoare partitioning does not necessarily place the pivot into its final sorted position during the partition operation.

Its return value represents a partition boundary, not the final pivot index.

# 🗁 Hoare Partition Implementation

```typescript
function hoarePartition(
  arr: number[],
  low: number,
  high: number
): number {
  const pivot = arr[
    Math.floor((low + high) / 2)
  ];

  let left = low - 1;
  let right = high + 1;

  while (true) {
    do {
      left++;
    } while (arr[left] < pivot);

    do {
      right--;
    } while (arr[right] > pivot);

    if (left >= right) {
      return right;
    }

    [arr[left], arr[right]] = [
      arr[right],
      arr[left]
    ];
  }
}
```

The implementation selects the middle element's value as the pivot.

The returned boundary divides the array into two partitions.

# 🗁 Quick Sort Using Hoare Partition

```typescript
function quickSortHoare(
  values: number[]
): number[] {
  const arr = [...values];

  function sort(
    low: number,
    high: number
  ): void {
    if (low >= high) {
      return;
    }

    const boundary = hoarePartition(
      arr,
      low,
      high
    );

    sort(low, boundary);
    sort(boundary + 1, high);
  }

  sort(0, arr.length - 1);

  return arr;
}

const numbers = [8, 3, 1, 7, 0, 10, 2];

console.log(quickSortHoare(numbers));
// [0, 1, 2, 3, 7, 8, 10]
```

Notice the recursive ranges:

```typescript
sort(low, boundary);
sort(boundary + 1, high);
```

These ranges differ from Lomuto partitioning because Hoare's returned boundary is not necessarily the pivot's final position.

Using the wrong recursive ranges can cause infinite recursion or incorrect results.

# 🗁 Lomuto vs Hoare Partitioning

| Characteristic | Lomuto | Hoare |
|---|---|---|
| Typical pivot | Last element | Middle or first element |
| Main strategy | Boundary and scan pointer | Two scanning pointers |
| Partition return value | Final pivot index | Partition boundary |
| Pivot placed in final position | Yes | Not necessarily |
| Recursive ranges | Exclude pivot index | Split around boundary |
| Swapping behavior | Often more swaps | Often fewer swaps |
| Implementation | Simpler | Requires careful pointer handling |

Both partitioning schemes are correct when their corresponding recursive logic is used.

# 🗁 Randomized Quick Sort

A fixed pivot strategy can perform poorly on certain input arrangements.

For example, choosing the last element as the pivot on an already sorted array can repeatedly produce extremely unbalanced partitions.

Randomized Quick Sort selects a random pivot from the current partition.

The selected pivot is moved to the final position before applying Lomuto partitioning.

```typescript
function randomizedPartition(
  arr: number[],
  low: number,
  high: number
): number {
  const randomIndex =
    low + Math.floor(
      Math.random() * (high - low + 1)
    );

  [arr[randomIndex], arr[high]] = [
    arr[high],
    arr[randomIndex]
  ];

  return lomutoPartition(
    arr,
    low,
    high
  );
}

function randomizedQuickSort(
  values: number[]
): number[] {
  const arr = [...values];

  function sort(
    low: number,
    high: number
  ): void {
    if (low >= high) {
      return;
    }

    const pivotIndex = randomizedPartition(
      arr,
      low,
      high
    );

    sort(low, pivotIndex - 1);
    sort(pivotIndex + 1, high);
  }

  sort(0, arr.length - 1);

  return arr;
}
```

Randomized pivot selection makes consistently poor partitions less likely for ordinary fixed input arrangements.

It does not eliminate the theoretical \(O(n^2)\) worst case.

# 🗁 Three-Way Partitioning

Standard two-way partitioning can perform unnecessary work when an array contains many duplicate values.

Three-way partitioning divides the array into three regions:

* Values smaller than the pivot.
* Values equal to the pivot.
* Values greater than the pivot.

This approach is commonly known as the Dutch National Flag partitioning technique.

Consider:

```typescript
const values = [4, 2, 4, 1, 4, 3, 4, 5];
```

Choose `4` as the pivot.

After partitioning:

```text
[2, 1, 3] | [4, 4, 4, 4] | [5]
```

All elements equal to the pivot are already in their final sorted region.

Only the smaller and greater regions need further sorting.

# 🗁 Three-Way Quick Sort Implementation

```typescript
function threeWayQuickSort(
  values: number[]
): number[] {
  const arr = [...values];

  function sort(
    low: number,
    high: number
  ): void {
    if (low >= high) {
      return;
    }

    const pivot = arr[
      Math.floor((low + high) / 2)
    ];

    let less = low;
    let current = low;
    let greater = high;

    while (current <= greater) {
      if (arr[current] < pivot) {
        [arr[less], arr[current]] = [
          arr[current],
          arr[less]
        ];

        less++;
        current++;
      } else if (arr[current] > pivot) {
        [arr[current], arr[greater]] = [
          arr[greater],
          arr[current]
        ];

        greater--;
      } else {
        current++;
      }
    }

    sort(low, less - 1);
    sort(greater + 1, high);
  }

  sort(0, arr.length - 1);

  return arr;
}

console.log(
  threeWayQuickSort([4, 2, 4, 1, 4, 3, 4, 5])
);

// [1, 2, 3, 4, 4, 4, 4, 5]
```

The three pointers maintain the following invariant:

| Region | Meaning |
|---|---|
| `low` to `less - 1` | Values smaller than pivot |
| `less` to `current - 1` | Values equal to pivot |
| `current` to `greater` | Unprocessed values |
| `greater + 1` to `high` | Values greater than pivot |

When an element greater than the pivot is exchanged with `arr[greater]`, `current` does not advance because the incoming element has not yet been examined.

This detail is essential for correctness.

# 🗁 Generic Quick Sort

Quick Sort can support different data types by using a comparator.

The following implementation uses Lomuto partitioning.

```typescript
function quickSortBy<T>(
  values: readonly T[],
  compare: (a: T, b: T) => number
): T[] {
  const arr = [...values];

  function partition(
    low: number,
    high: number
  ): number {
    const pivot = arr[high];

    let i = low - 1;

    for (let j = low; j < high; j++) {
      if (compare(arr[j], pivot) <= 0) {
        i++;

        [arr[i], arr[j]] = [
          arr[j],
          arr[i]
        ];
      }
    }

    [arr[i + 1], arr[high]] = [
      arr[high],
      arr[i + 1]
    ];

    return i + 1;
  }

  function sort(
    low: number,
    high: number
  ): void {
    if (low >= high) {
      return;
    }

    const pivotIndex = partition(
      low,
      high
    );

    sort(low, pivotIndex - 1);
    sort(pivotIndex + 1, high);
  }

  sort(0, arr.length - 1);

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

const sortedProducts = quickSortBy(
  products,
  (a, b) => a.price - b.price
);

console.log(sortedProducts);
```

This implementation is not stable because partitioning can change the relative order of equal elements.

# 🗁 Tail Recursion and Stack Optimization

Quick Sort's recursive implementation can consume significant call-stack memory when partitions become unbalanced.

One optimization is to recursively process the smaller partition and iterate over the larger partition.

This limits recursion depth to \(O(\log n)\) for the smaller-partition strategy, even when the partition sizes are highly unbalanced.

```typescript
function quickSortOptimized(
  values: number[]
): number[] {
  const arr = [...values];

  function sort(
    initialLow: number,
    initialHigh: number
  ): void {
    let low = initialLow;
    let high = initialHigh;

    while (low < high) {
      const pivotIndex = lomutoPartition(
        arr,
        low,
        high
      );

      const leftSize = pivotIndex - low;
      const rightSize = high - pivotIndex;

      if (leftSize < rightSize) {
        sort(low, pivotIndex - 1);

        low = pivotIndex + 1;
      } else {
        sort(pivotIndex + 1, high);

        high = pivotIndex - 1;
      }
    }
  }

  sort(0, arr.length - 1);

  return arr;
}
```

This technique reduces recursion depth, but it does not improve the worst-case \(O(n^2)\) time complexity.

JavaScript and TypeScript runtimes do not generally guarantee tail-call optimization, so explicitly controlling recursion is useful.

# 🗁 Stability

Standard Quick Sort is generally **unstable**.

A sorting algorithm is stable when elements with equal sorting keys preserve their original relative order.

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

Partitioning can move elements around one another even when their sorting keys are equal.

Therefore, the relative order of `A` and `C` is not guaranteed.

Stable Quick Sort variants are possible, but they usually require additional memory or more complex partitioning.

# 🗁 Complexity Analysis

Let \(n\) represent the number of elements.

Quick Sort's performance depends heavily on the balance of its partitions.

**Best Case**

Each partition divides the array into approximately equal halves.

The recurrence is:

\[
T(n)=2T\left(\frac{n}{2}\right)+O(n)
\]

Therefore:

\[
O(n\log n)
\]

**Average Case**

With reasonably balanced partitions over the execution, the expected time complexity is:

\[
O(n\log n)
\]

Randomized pivot selection helps achieve this expected behavior across arbitrary fixed input arrangements.

**Worst Case**

Each partition produces one empty portion and one portion containing the remaining elements.

The recurrence becomes:

\[
T(n)=T(n-1)+O(n)
\]

Expanding:

\[
T(n)=O(n+(n-1)+\cdots+1)
\]

Therefore:

\[
O(n^2)
\]

This can happen with poor pivot selection, such as choosing the last element for an already sorted array.

**Auxiliary Space**

Quick Sort performs partitioning in place, but recursive calls require stack memory.

| Case | Recursion Stack |
|---|---:|
| Balanced partitions | \(O(\log n)\) |
| Highly unbalanced partitions | \(O(n)\) |

The iterative smaller-partition optimization reduces the recursion stack to \(O(\log n)\), although the worst-case execution time remains quadratic.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n\log n)\) | Balanced partitions |
| Average | \(O(n\log n)\) | Expected balanced partitioning |
| Worst | \(O(n^2)\) | Highly unbalanced partitions |
| Auxiliary space, average | \(O(\log n)\) | Recursive stack |
| Auxiliary space, worst | \(O(n)\) | Standard recursive implementation |
| Stable | No | Standard partitioning changes relative order |

# 🗁 Quick Sort vs Merge Sort

Both algorithms use Divide and Conquer, but their strategies differ.

| Characteristic | Quick Sort | Merge Sort |
|---|---|---|
| Main operation | Partitioning | Merging |
| Best-case time | \(O(n\log n)\) | \(O(n\log n)\) |
| Average time | \(O(n\log n)\) | \(O(n\log n)\) |
| Worst-case time | \(O(n^2)\) | \(O(n\log n)\) |
| Array auxiliary space | Typically lower | \(O(n)\) |
| Stable | No, standard version | Yes |
| In-place partitioning | Yes | No, standard version |
| Performance predictability | Depends on pivot selection | Predictable |

Quick Sort is often preferred for in-memory array sorting when average-case performance and memory efficiency are important.

Merge Sort is preferable when stable sorting and guaranteed \(O(n\log n)\) worst-case performance are required.

# 🗁 Advantages

* Excellent average-case performance.
* In-place partitioning reduces auxiliary array allocation.
* Often performs efficiently on arrays.
* Supports randomized pivot selection.
* Three-way partitioning handles duplicate-heavy data effectively.
* Can be implemented iteratively to control recursion depth.
* Works with custom comparators and different data types.

# 🗁 Disadvantages

* Worst-case time complexity is \(O(n^2)\).
* Standard Quick Sort is unstable.
* Poor pivot selection can produce unbalanced partitions.
* Recursive implementations can consume substantial stack memory.
* Correct partitioning requires careful pointer management.
* Performance can degrade on duplicate-heavy inputs without suitable partitioning.

# 🗁 When to Use Quick Sort

Quick Sort is useful when:

* Sorting large in-memory arrays.
* Average-case performance is important.
* Additional array allocation should be minimized.
* Stable sorting is not required.
* Efficient partitioning is available.
* Randomized or three-way partitioning can improve robustness.

For applications requiring predictable worst-case performance, consider Merge Sort or Heap Sort.

# 🗁 Common Mistakes

* Choosing a pivot incorrectly.
* Returning the wrong partition index.
* Confusing Lomuto's pivot index with Hoare's partition boundary.
* Using Lomuto recursive ranges with Hoare partitioning.
* Including the pivot in recursive ranges when it is already in its final position.
* Forgetting the base case.
* Failing to advance pointers during partitioning.
* Advancing the current pointer incorrectly in three-way partitioning.
* Assuming randomized Quick Sort guarantees \(O(n\log n)\) worst-case time.
* Claiming standard Quick Sort is stable.
* Ignoring recursion stack complexity.
* Assuming in-place partitioning means constant total auxiliary space.

# 🗁 Practice Problems

**Fundamentals**

* Implement Quick Sort using Lomuto partitioning.
* Implement Quick Sort using Hoare partitioning.
* Sort an array in ascending order.
* Sort an array in descending order.
* Trace the partitioning process manually.
* Count the number of comparisons.

**Optimization**

* Implement randomized Quick Sort.
* Implement median-of-three pivot selection.
* Implement three-way partitioning.
* Optimize recursion by processing the smaller partition recursively.
* Compare the number of swaps between partitioning schemes.

**Advanced Practice**

* Implement generic comparator-based Quick Sort.
* Sort objects by multiple properties.
* Handle arrays containing many duplicate values.
* Implement iterative Quick Sort using an explicit stack.
* Compare Quick Sort with Merge Sort and Heap Sort.
* Benchmark different pivot-selection strategies.
* Analyze best, average, and worst-case partition behavior.

# 🗁 Key Takeaways

* Quick Sort is a Divide and Conquer sorting algorithm.
* It selects a pivot and partitions the array around it.
* It recursively sorts the resulting partitions.
* Its average and best-case time complexity is \(O(n\log n)\).
* Its worst-case time complexity is \(O(n^2)\).
* Lomuto and Hoare are two common partitioning schemes with different contracts.
* Randomized pivots and three-way partitioning improve practical robustness.
* Standard Quick Sort is unstable.
* In-place partitioning reduces memory usage, but recursive stack space must still be considered.
* Quick Sort is widely useful for efficient in-memory sorting.
