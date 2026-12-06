# Max-Heap

A **Max-Heap** is a complete binary tree in which every parent node is greater than or equal to its children.

Its most important property is that the largest element is always stored at the root.

Max-Heaps are commonly used in priority queues, task scheduling, finding the largest K elements, Heap Sort, and applications that repeatedly need access to the maximum value.

# 🗁 Max-Heap Definition

A Max-Heap satisfies two essential properties:

* **Shape Property:** The tree must be a complete binary tree.
* **Max-Heap Property:** Every parent node must be greater than or equal to its children.

Mathematically:

$$
A[parent(i)] \geq A[i]
$$

for every non-root node at index `i`.

Example:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["25"]
    B --> D["10"]
    B --> E["15"]
    C --> F["12"]
    C --> G["8"]
```

The root contains `30`, which is the largest element.

Every parent is greater than or equal to its children.

# 🗁 Max-Heap Ordering Rules

For every node:

* Its value must be greater than or equal to its left child.
* Its value must be greater than or equal to its right child.
* The same rule must hold throughout the tree.
* Duplicate values are allowed.
* The left child does not need to be greater than the right child.

For example, this is a valid Max-Heap:

```mermaid
flowchart TD
    A["40"] --> B["25"]
    A --> C["30"]
    B --> D["12"]
    B --> E["18"]
    C --> F["22"]
```

The left and right children of the root are not required to be sorted relative to each other.

The only requirement is that each parent is greater than or equal to its children.

# 🗁 Max-Heap Array Representation

A Max-Heap is commonly stored in a zero-based array.

Consider:

```typescript
const maxHeap: number[] = [
  30,
  20,
  25,
  10,
  15,
  12,
  8
];
```

Its tree representation is:

```mermaid
flowchart TD
    A["30 · Index 0"] --> B["20 · Index 1"]
    A --> C["25 · Index 2"]
    B --> D["10 · Index 3"]
    B --> E["15 · Index 4"]
    C --> F["12 · Index 5"]
    C --> G["8 · Index 6"]
```

The array stores nodes in level-order traversal.

For any node at index `i`:

| Relationship | Formula |
|---|---|
| Parent | `Math.floor((i - 1) / 2)` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |

These formulas are identical to those used by a Min-Heap.

Only the comparison rules change.

# 🗁 Accessing the Maximum Element

The maximum element is always at index `0`.

Therefore, accessing it takes constant time.

```typescript
function peekMax(
  heap: number[]
): number | undefined {
  return heap[0];
}

const heap = [30, 20, 25, 10, 15];

console.log(peekMax(heap)); // 30
```

**Time Complexity:** O(1)

**Space Complexity:** O(1)

This operation does not modify the Heap.

# 🗁 Insertion in a Max-Heap

Insertion adds a new value while preserving the Shape Property and Max-Heap Property.

The process uses **Sift Up**, also called Bubble Up or Percolate Up.

Steps:

1. Add the new value at the end of the array.
2. Calculate its parent index.
3. Compare the new value with its parent.
4. If the new value is greater, swap them.
5. Continue until the parent is greater than or equal to the current value, or the current node reaches the root.

Example: Insert `35` into the following Max-Heap.

Initial Heap:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["25"]
    B --> D["10"]
    B --> E["15"]
```

Append `35` to the final position:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["25"]
    B --> D["10"]
    B --> E["15"]
    C --> F["35"]
```

Compare `35` with its parent `25` and swap:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["35"]
    B --> D["10"]
    B --> E["15"]
    C --> F["25"]
```

Compare `35` with its new parent `30` and swap:

```mermaid
flowchart TD
    A["35"] --> B["20"]
    A --> C["30"]
    B --> D["10"]
    B --> E["15"]
    C --> F["25"]
```

The Max-Heap Property is restored.

# 🗁 Sift Up Algorithm

Sift Up moves an element toward the root while it is greater than its parent.

```typescript
function siftUpMax(
  heap: number[],
  startIndex: number
): void {
  let index = startIndex;

  while (index > 0) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (heap[parentIndex] >= heap[index]) {
      break;
    }

    [heap[parentIndex], heap[index]] = [
      heap[index],
      heap[parentIndex]
    ];

    index = parentIndex;
  }
}

const heap = [30, 20, 25, 10, 15];

heap.push(35);
siftUpMax(heap, heap.length - 1);

console.log(heap);
// [35, 20, 30, 10, 15, 25]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

The element can move upward by at most the height of the Heap.

# 🗁 Complete Max-Heap Insertion Implementation

The following class encapsulates Max-Heap insertion and maximum-element access.

```typescript
class MaxHeap {
  private heap: number[] = [];

  get size(): number {
    return this.heap.length;
  }

  isEmpty(): boolean {
    return this.heap.length === 0;
  }

  peek(): number | undefined {
    return this.heap[0];
  }

  insert(value: number): void {
    this.heap.push(value);
    this.siftUp(this.heap.length - 1);
  }

  private siftUp(index: number): void {
    while (index > 0) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (this.heap[parentIndex] >= this.heap[index]) {
        break;
      }

      [this.heap[parentIndex], this.heap[index]] = [
        this.heap[index],
        this.heap[parentIndex]
      ];

      index = parentIndex;
    }
  }

  toArray(): number[] {
    return [...this.heap];
  }
}

const maxHeap = new MaxHeap();

maxHeap.insert(10);
maxHeap.insert(30);
maxHeap.insert(20);
maxHeap.insert(35);
maxHeap.insert(15);

console.log(maxHeap.peek());    // 35
console.log(maxHeap.size);      // 5
console.log(maxHeap.toArray()); // [35, 30, 20, 10, 15]
```

Each insertion maintains the Max-Heap Property.

# 🗁 Extracting the Maximum Element

Extraction removes and returns the root element.

Since the root contains the largest value, this operation removes the maximum element.

The process uses **Sift Down**, also called Heapify Down or Percolate Down.

Steps:

1. Check whether the Heap is empty.
2. Save the root value.
3. Remove the final element from the array.
4. Move that final element to the root, if elements remain.
5. Compare the replacement element with its children.
6. Swap it with the larger child when necessary.
7. Continue until the Max-Heap Property is restored.
8. Return the original root value.

Example:

Initial Heap:

```mermaid
flowchart TD
    A["40"] --> B["30"]
    A --> C["35"]
    B --> D["10"]
    B --> E["20"]
    C --> F["25"]
```

Remove the root `40` and move the last element `25` to the root:

```mermaid
flowchart TD
    A["25"] --> B["30"]
    A --> C["35"]
    B --> D["10"]
    B --> E["20"]
```

Compare `25` with its children. The larger child is `35`, so swap:

```mermaid
flowchart TD
    A["35"] --> B["30"]
    A --> C["25"]
    B --> D["10"]
    B --> E["20"]
```

The Max-Heap Property is restored.

The extracted value is `40`.

# 🗁 Sift Down Algorithm

Sift Down moves an element toward the leaves until the Max-Heap Property is satisfied.

```typescript
function siftDownMax(
  heap: number[],
  startIndex: number
): void {
  const size = heap.length;
  let index = startIndex;

  while (true) {
    const leftIndex = 2 * index + 1;
    const rightIndex = 2 * index + 2;

    let largestIndex = index;

    if (
      leftIndex < size &&
      heap[leftIndex] > heap[largestIndex]
    ) {
      largestIndex = leftIndex;
    }

    if (
      rightIndex < size &&
      heap[rightIndex] > heap[largestIndex]
    ) {
      largestIndex = rightIndex;
    }

    if (largestIndex === index) {
      break;
    }

    [heap[index], heap[largestIndex]] = [
      heap[largestIndex],
      heap[index]
    ];

    index = largestIndex;
  }
}

const heap = [25, 30, 35, 10, 20];

siftDownMax(heap, 0);

console.log(heap);
// [35, 30, 25, 10, 20]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

At each step, the algorithm moves down one level.

# 🗁 Complete Max-Heap Extraction Implementation

The following methods can be added to the previous `MaxHeap` class.

```typescript
extractMax(): number | undefined {
  if (this.heap.length === 0) {
    return undefined;
  }

  const maximum = this.heap[0];
  const last = this.heap.pop()!;

  if (this.heap.length > 0) {
    this.heap[0] = last;
    this.siftDown(0);
  }

  return maximum;
}

private siftDown(index: number): void {
  const size = this.heap.length;

  while (true) {
    const leftIndex = 2 * index + 1;
    const rightIndex = 2 * index + 2;

    let largestIndex = index;

    if (
      leftIndex < size &&
      this.heap[leftIndex] > this.heap[largestIndex]
    ) {
      largestIndex = leftIndex;
    }

    if (
      rightIndex < size &&
      this.heap[rightIndex] > this.heap[largestIndex]
    ) {
      largestIndex = rightIndex;
    }

    if (largestIndex === index) {
      break;
    }

    [this.heap[index], this.heap[largestIndex]] = [
      this.heap[largestIndex],
      this.heap[index]
    ];

    index = largestIndex;
  }
}
```

The `extractMax()` method returns `undefined` when the Heap is empty.

The non-null assertion on `pop()` is safe because the empty case has already returned.

# 🗁 Removing a Specific Element

A Max-Heap is optimized for removing the root, not arbitrary elements.

To remove a specific value:

1. Search for the target.
2. Replace it with the final element.
3. Remove the final array position.
4. Restore the Max-Heap Property using Sift Up or Sift Down.

```typescript
function removeMaxHeapValue(
  heap: number[],
  target: number
): boolean {
  const index = heap.indexOf(target);

  if (index === -1) {
    return false;
  }

  const last = heap.pop()!;

  if (index === heap.length) {
    return true;
  }

  heap[index] = last;

  const parentIndex = Math.floor((index - 1) / 2);

  if (
    index > 0 &&
    heap[index] > heap[parentIndex]
  ) {
    siftUpMax(heap, index);
  } else {
    siftDownMax(heap, index);
  }

  return true;
}

const values = [40, 30, 35, 10, 20, 25];

console.log(removeMaxHeapValue(values, 30)); // true
console.log(values); // [40, 25, 35, 10, 20]
```

**Time Complexity:** O(n) for searching, followed by O(log n) for restoring the Heap Property. Overall: O(n).

When duplicate values exist, this implementation removes the first matching occurrence.

# 🗁 Building a Max-Heap

Building a Max-Heap transforms an arbitrary array into a valid Max-Heap.

Two common approaches are available.

**Repeated Insertion**

Insert each element individually and restore the Heap Property after every insertion.

```typescript
function buildMaxHeapByInsertion(
  values: number[]
): number[] {
  const heap: number[] = [];

  for (const value of values) {
    heap.push(value);
    siftUpMax(heap, heap.length - 1);
  }

  return heap;
}

console.log(
  buildMaxHeapByInsertion([10, 30, 20, 35, 15])
);
```

Time Complexity:

$$
O(n \log n)
$$

**Bottom-Up Heap Construction**

Start at the last non-leaf node and apply Sift Down to every node, moving toward the root.

The last non-leaf node is:

$$
\left\lfloor \frac{n}{2} \right\rfloor - 1
$$

```typescript
function buildMaxHeap(
  values: number[]
): number[] {
  const heap = [...values];

  const lastParent = Math.floor(heap.length / 2) - 1;

  for (let index = lastParent; index >= 0; index--) {
    siftDownMax(heap, index);
  }

  return heap;
}

console.log(
  buildMaxHeap([10, 30, 20, 35, 15])
);
// [35, 30, 20, 10, 15]
```

Time Complexity:

$$
O(n)
$$

Bottom-up construction is generally more efficient for large initial collections.

# 🗁 Max-Heap Invariant

An invariant is a condition that must remain true throughout a data structure's operations.

For a Max-Heap:

$$
heap[parent(i)] \geq heap[i]
$$

for every valid non-root index `i`.

A validation function can check whether an array satisfies this property.

```typescript
function isMaxHeap(
  heap: number[]
): boolean {
  for (let index = 1; index < heap.length; index++) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (heap[parentIndex] < heap[index]) {
      return false;
    }
  }

  return true;
}

console.log(isMaxHeap([40, 30, 35, 10, 20])); // true
console.log(isMaxHeap([30, 40, 35, 10, 20])); // false
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

This function is useful in unit tests and debugging.

# 🗁 Min-Heap vs Max-Heap Implementation

The main implementation difference is the comparison direction.

| Operation | Min-Heap | Max-Heap |
|---|---|---|
| Sift Up | Child < Parent | Child > Parent |
| Sift Down | Select smaller child | Select larger child |
| Peek | Minimum | Maximum |
| Extract | Minimum root | Maximum root |
| Heap invariant | Parent ≤ Children | Parent ≥ Children |

The array representation, index calculations, and overall algorithm structure remain the same.

# 🗁 Max-Heap Complexity Analysis

| Operation | Time Complexity | Explanation |
|---|---|---|
| Peek Maximum | O(1) | Maximum is at the root |
| Insert | O(log n) | Sift Up |
| Extract Maximum | O(log n) | Sift Down |
| Sift Up | O(log n) | Moves toward the root |
| Sift Down | O(log n) | Moves toward the leaves |
| Build Heap | O(n) | Bottom-up construction |
| Search | O(n) | May inspect every element |
| Remove Specific Value | O(n) | Search dominates |
| Validate Heap | O(n) | Checks parent-child relationships |

A Max-Heap containing `n` elements requires O(n) storage.

# 🗁 Common Max-Heap Applications

**Priority Queues**

A Max-Heap efficiently retrieves the element with the highest priority when larger values represent higher priority.

**Top K Largest Elements**

A Max-Heap can repeatedly extract the largest values from a collection.

**Heap Sort**

A Max-Heap can be used to sort an array in ascending order by repeatedly moving the maximum element to the end.

**Task Scheduling**

A Max-Heap can select the task with the highest priority score.

**Leaderboard Systems**

A Max-Heap can help retrieve the highest-scoring entries.

**Resource Allocation**

A Max-Heap can prioritize resources based on a numeric priority value.

# 🗁 Common Mistakes

* Applying Min-Heap comparisons to a Max-Heap.
* Selecting the smaller child during Sift Down.
* Forgetting to compare both children when they exist.
* Moving the wrong value to the root during extraction.
* Accessing children without validating their indices.
* Assuming the entire array is sorted.
* Assuming arbitrary search takes O(log n).
* Forgetting to restore the Max-Heap Property after insertion or extraction.
* Ignoring duplicate values when implementing arbitrary removal.

# 🗁 Best Practices

* Keep the Max-Heap comparison rule consistent.
* Use zero-based array indexing.
* Encapsulate Heap operations in a class.
* Use Sift Up after insertion.
* Use Sift Down after root replacement.
* Handle empty-Heap operations explicitly.
* Test duplicate, negative, and single-element cases.
* Prefer bottom-up construction for large arrays.
* Validate the Heap invariant during development.
* Choose a Max-Heap when the largest available element must be retrieved efficiently.

# 🗁 Summary

A Max-Heap is a complete binary tree that maintains the largest element at its root.

Its key characteristics include:

* Every parent is greater than or equal to its children.
* The root provides O(1) access to the maximum element.
* Insertion uses Sift Up and takes O(log n).
* Maximum extraction uses Sift Down and takes O(log n).
* Bottom-up construction takes O(n).
* Arbitrary search takes O(n) in the worst case.
* The structure requires O(n) storage.

A Max-Heap is particularly useful when applications repeatedly need the largest available value.

The next document explores **Heap Implementation**, bringing the core Heap operations together into reusable TypeScript implementations.
