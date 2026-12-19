# Min-Heap

A **Min-Heap** is a complete binary tree in which every parent node is less than or equal to its children.

Its most important property is that the smallest element is always stored at the root.

Min-Heaps are widely used in priority queues, task scheduling, shortest-path algorithms, event processing, and problems that require repeatedly retrieving the minimum element.

# 🗁 Min-Heap Definition

A Min-Heap is a binary Heap that satisfies two properties:

* **Shape Property:** The tree must be a complete binary tree.
* **Min-Heap Property:** Every parent node must be less than or equal to its children.

Mathematically:

$$
A[parent(i)] \leq A[i]
$$

for every non-root node at index `i`.

Example:

```mermaid
flowchart TD
    A["2"] --> B["5"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
    C --> F["15"]
    C --> G["20"]
```

The root contains `2`, which is the smallest value.

Every parent is smaller than or equal to its children.

# 🗁 Min-Heap Ordering Rules

For every node:

* Its value must be less than or equal to its left child.
* Its value must be less than or equal to its right child.
* The same rule must hold throughout the tree.
* Duplicate values are allowed.
* The left child does not need to be smaller than the right child.

For example, this is a valid Min-Heap:

```mermaid
flowchart TD
    A["4"] --> B["9"]
    A --> C["6"]
    B --> D["15"]
    B --> E["12"]
    C --> F["11"]
```

The left and right children of the root are not sorted relative to each other. This does not violate the Min-Heap Property.

# 🗁 Min-Heap Array Representation

A Min-Heap is commonly stored in a zero-based array.

Consider:

```typescript
const minHeap: number[] = [
  2,
  5,
  8,
  10,
  12,
  15,
  20
];
```

Its tree representation is:

```mermaid
flowchart TD
    A["2 · Index 0"] --> B["5 · Index 1"]
    A --> C["8 · Index 2"]
    B --> D["10 · Index 3"]
    B --> E["12 · Index 4"]
    C --> F["15 · Index 5"]
    C --> G["20 · Index 6"]
```

The array stores nodes in level-order traversal.

For any node at index `i`:

| Relationship | Formula |
|---|---|
| Parent | `Math.floor((i - 1) / 2)` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |

These formulas allow efficient navigation without explicit tree-node references.

# 🗁 Accessing the Minimum Element

The minimum element is always at index `0`.

Therefore, accessing the minimum element takes constant time.

```typescript
function peekMin(
  heap: number[]
): number | undefined {
  return heap[0];
}

const heap = [2, 5, 8, 10, 12];

console.log(peekMin(heap)); // 2
```

**Time Complexity:** O(1)

**Space Complexity:** O(1)

This operation does not modify the Heap.

# 🗁 Insertion in a Min-Heap

Insertion adds a new value while preserving both the Shape Property and Min-Heap Property.

The process uses an operation called **Sift Up**, also known as Bubble Up or Percolate Up.

Steps:

1. Add the new value at the end of the array.
2. Calculate its parent index.
3. Compare the new value with its parent.
4. If the new value is smaller, swap them.
5. Continue until the parent is smaller than or equal to the current value, or the current node reaches the root.

Example: Insert `3` into the following Min-Heap.

Initial Heap:

```mermaid
flowchart TD
    A["5"] --> B["8"]
    A --> C["10"]
    B --> D["12"]
    B --> E["15"]
```

Append `3` to the final position:

```mermaid
flowchart TD
    A["5"] --> B["8"]
    A --> C["10"]
    B --> D["12"]
    B --> E["15"]
    C --> F["3"]
```

Compare `3` with its parent `10` and swap:

```mermaid
flowchart TD
    A["5"] --> B["8"]
    A --> C["3"]
    B --> D["12"]
    B --> E["15"]
    C --> F["10"]
```

Compare `3` with its new parent `5` and swap:

```mermaid
flowchart TD
    A["3"] --> B["8"]
    A --> C["5"]
    B --> D["12"]
    B --> E["15"]
    C --> F["10"]
```

The Min-Heap Property is restored.

# 🗁 Sift Up Algorithm

The Sift Up algorithm moves an element toward the root until its parent is less than or equal to it.

```typescript
function siftUp(heap: number[]): void {
  let index = heap.length - 1;

  while (index > 0) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (heap[parentIndex] <= heap[index]) {
      break;
    }

    [heap[parentIndex], heap[index]] = [
      heap[index],
      heap[parentIndex]
    ];

    index = parentIndex;
  }
}

const heap = [5, 8, 10, 12, 15];

heap.push(3);
siftUp(heap);

console.log(heap);
// [3, 8, 5, 12, 15, 10]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

The element can move upward by at most the height of the Heap.

# 🗁 Complete Min-Heap Insertion Implementation

The following class encapsulates Min-Heap insertion and minimum-element access.

```typescript
class MinHeap {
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

      if (this.heap[parentIndex] <= this.heap[index]) {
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

const minHeap = new MinHeap();

minHeap.insert(10);
minHeap.insert(5);
minHeap.insert(20);
minHeap.insert(3);
minHeap.insert(8);

console.log(minHeap.peek());    // 3
console.log(minHeap.size);      // 5
console.log(minHeap.toArray()); // [3, 5, 20, 10, 8]
```

Each insertion maintains the Min-Heap Property.

# 🗁 Extracting the Minimum Element

Extraction removes and returns the root element.

Since the root contains the smallest value, this operation removes the minimum element.

The process uses **Sift Down**, also called Heapify Down or Percolate Down.

Steps:

1. Check whether the Heap is empty.
2. Save the root value.
3. Remove the final element from the array.
4. Move that final element to the root, if elements remain.
5. Compare the replacement element with its children.
6. Swap it with the smaller child when necessary.
7. Continue until the Min-Heap Property is restored.
8. Return the original root value.

Example:

Initial Heap:

```mermaid
flowchart TD
    A["2"] --> B["5"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
    C --> F["15"]
```

Remove the root `2` and move the last element `15` to the root:

```mermaid
flowchart TD
    A["15"] --> B["5"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
```

Compare `15` with its children. The smaller child is `5`, so swap:

```mermaid
flowchart TD
    A["5"] --> B["15"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
```

Compare `15` with its children again. The smaller child is `10`, so swap:

```mermaid
flowchart TD
    A["5"] --> B["10"]
    A --> C["8"]
    B --> D["15"]
    B --> E["12"]
```

The Min-Heap Property is restored.

The extracted value is `2`.

# 🗁 Sift Down Algorithm

Sift Down moves an element toward the leaves until its parent-child relationships satisfy the Min-Heap Property.

```typescript
function siftDown(
  heap: number[],
  index: number
): void {
  const size = heap.length;

  while (true) {
    const leftIndex = 2 * index + 1;
    const rightIndex = 2 * index + 2;

    let smallestIndex = index;

    if (
      leftIndex < size &&
      heap[leftIndex] < heap[smallestIndex]
    ) {
      smallestIndex = leftIndex;
    }

    if (
      rightIndex < size &&
      heap[rightIndex] < heap[smallestIndex]
    ) {
      smallestIndex = rightIndex;
    }

    if (smallestIndex === index) {
      break;
    }

    [heap[index], heap[smallestIndex]] = [
      heap[smallestIndex],
      heap[index]
    ];

    index = smallestIndex;
  }
}

const heap = [15, 5, 8, 10, 12];

siftDown(heap, 0);

console.log(heap);
// [5, 10, 8, 15, 12]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

At each step, the algorithm moves down one level of the Heap.

# 🗁 Complete Min-Heap Extraction Implementation

The following method can be added to the previous `MinHeap` class.

```typescript
extractMin(): number | undefined {
  if (this.heap.length === 0) {
    return undefined;
  }

  const minimum = this.heap[0];
  const last = this.heap.pop()!;

  if (this.heap.length > 0) {
    this.heap[0] = last;
    this.siftDown(0);
  }

  return minimum;
}

private siftDown(index: number): void {
  const size = this.heap.length;

  while (true) {
    const leftIndex = 2 * index + 1;
    const rightIndex = 2 * index + 2;

    let smallestIndex = index;

    if (
      leftIndex < size &&
      this.heap[leftIndex] < this.heap[smallestIndex]
    ) {
      smallestIndex = leftIndex;
    }

    if (
      rightIndex < size &&
      this.heap[rightIndex] < this.heap[smallestIndex]
    ) {
      smallestIndex = rightIndex;
    }

    if (smallestIndex === index) {
      break;
    }

    [this.heap[index], this.heap[smallestIndex]] = [
      this.heap[smallestIndex],
      this.heap[index]
    ];

    index = smallestIndex;
  }
}
```

The `extractMin()` method returns `undefined` when the Heap is empty.

The non-null assertion on `pop()` is safe here because the empty case has already returned.

# 🗁 Removing a Specific Element

A standard Min-Heap is optimized for removing the root, not arbitrary elements.

To remove a specific value:

1. Search for the target.
2. Replace it with the last element.
3. Remove the last array position.
4. Restore the Heap Property using Sift Up or Sift Down as appropriate.

Example implementation:

```typescript
function removeValue(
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
    heap[index] < heap[parentIndex]
  ) {
    siftUpFrom(heap, index);
  } else {
    siftDown(heap, index);
  }

  return true;
}

function siftUpFrom(
  heap: number[],
  startIndex: number
): void {
  let index = startIndex;

  while (index > 0) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (heap[parentIndex] <= heap[index]) {
      break;
    }

    [heap[parentIndex], heap[index]] = [
      heap[index],
      heap[parentIndex]
    ];

    index = parentIndex;
  }
}

function siftDown(
  heap: number[],
  index: number
): void {
  const size = heap.length;

  while (true) {
    const left = 2 * index + 1;
    const right = 2 * index + 2;

    let smallest = index;

    if (left < size && heap[left] < heap[smallest]) {
      smallest = left;
    }

    if (right < size && heap[right] < heap[smallest]) {
      smallest = right;
    }

    if (smallest === index) {
      break;
    }

    [heap[index], heap[smallest]] = [
      heap[smallest],
      heap[index]
    ];

    index = smallest;
  }
}

const values = [2, 5, 8, 10, 12, 15];

console.log(removeValue(values, 8)); // true
console.log(values); // [2, 5, 15, 10, 12]
```

**Time Complexity:** O(n) for searching, followed by O(log n) for restoring the Heap Property. Overall: O(n).

# 🗁 Building a Min-Heap

Building a Min-Heap means transforming an arbitrary array into a valid Min-Heap.

There are two common approaches.

**Repeated Insertion**

Insert every element individually and restore the Heap Property after each insertion.

```typescript
function buildMinHeapByInsertion(
  values: number[]
): number[] {
  const heap: number[] = [];

  for (const value of values) {
    heap.push(value);
    siftUpFrom(heap, heap.length - 1);
  }

  return heap;
}

console.log(
  buildMinHeapByInsertion([10, 5, 20, 3, 8])
);
```

Time Complexity:

$$
O(n \log n)
$$

**Bottom-Up Heap Construction**

Start from the last non-leaf node and apply Sift Down to each node, moving toward the root.

The last non-leaf node is:

$$
\left\lfloor \frac{n}{2} \right\rfloor - 1
$$

```typescript
function buildMinHeap(
  values: number[]
): number[] {
  const heap = [...values];

  const lastParent = Math.floor(heap.length / 2) - 1;

  for (let index = lastParent; index >= 0; index--) {
    siftDown(heap, index);
  }

  return heap;
}

console.log(
  buildMinHeap([10, 5, 20, 3, 8])
);
// [3, 5, 20, 10, 8]
```

Time Complexity:

$$
O(n)
$$

Bottom-up construction is generally more efficient for building a Heap from an existing collection.

# 🗁 Min-Heap Invariant

An invariant is a condition that must remain true throughout an algorithm or data structure's operations.

For a Min-Heap, the invariant is:

$$
heap[parent(i)] \leq heap[i]
$$

for every valid non-root index `i`.

After every insertion, extraction, or arbitrary removal, this invariant must be restored.

A useful validation function is:

```typescript
function isMinHeap(
  heap: number[]
): boolean {
  for (let index = 1; index < heap.length; index++) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (heap[parentIndex] > heap[index]) {
      return false;
    }
  }

  return true;
}

console.log(isMinHeap([2, 5, 8, 10, 12])); // true
console.log(isMinHeap([5, 2, 8, 10, 12])); // false
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

This function is useful in unit tests and debugging.

# 🗁 Min-Heap Complexity Analysis

| Operation | Time Complexity | Explanation |
|---|---|---|
| Peek Minimum | O(1) | Minimum is at the root |
| Insert | O(log n) | Sift Up |
| Extract Minimum | O(log n) | Sift Down |
| Sift Up | O(log n) | Moves toward the root |
| Sift Down | O(log n) | Moves toward the leaves |
| Build Heap | O(n) | Bottom-up construction |
| Search | O(n) | May inspect every element |
| Remove Specific Value | O(n) | Search dominates |
| Validate Heap | O(n) | Checks every parent-child relationship |

A Min-Heap containing `n` elements requires O(n) storage.

# 🗁 Common Min-Heap Applications

**Priority Queues**

A Min-Heap efficiently retrieves the element with the smallest priority value.

**Dijkstra's Algorithm**

A Min-Heap helps select the unprocessed vertex with the smallest tentative distance.

**Prim's Algorithm**

A Min-Heap helps select the minimum-weight edge candidate.

**Event Scheduling**

A Min-Heap can store events ordered by their scheduled execution time.

**Top K Smallest Elements**

A Min-Heap can efficiently retrieve the smallest elements from a collection.

**Merging Sorted Lists**

A Min-Heap can track the smallest currently available element from multiple sorted lists.

# 🗁 Common Mistakes

* Forgetting to append an element before Sift Up.
* Comparing a node with only one child during Sift Down.
* Selecting the larger child instead of the smaller child.
* Forgetting to move the final element to the root during extraction.
* Accessing a child without checking whether its index exists.
* Returning the replacement root instead of the original minimum.
* Assuming the entire array is sorted.
* Assuming arbitrary removal is O(log n) without accounting for the search.
* Using repeated insertion when bottom-up construction would be more efficient.

# 🗁 Best Practices

* Keep the Min-Heap comparison rule consistent.
* Store elements in a zero-based array.
* Encapsulate insertion and extraction logic in a class.
* Use Sift Up after insertion.
* Use Sift Down after root replacement.
* Handle empty-Heap operations explicitly.
* Test duplicate and negative values.
* Use bottom-up construction for large initial arrays.
* Validate the Heap invariant during development.
* Separate priority comparison logic from Heap structure when building generic implementations.

# 🗁 Summary

A Min-Heap is a complete binary tree that maintains the smallest element at its root.

Its key characteristics include:

* Every parent is less than or equal to its children.
* The root provides O(1) access to the minimum element.
* Insertion uses Sift Up and takes O(log n).
* Minimum extraction uses Sift Down and takes O(log n).
* Bottom-up construction takes O(n).
* Arbitrary search takes O(n) in the worst case.
* The structure requires O(n) storage.

Min-Heaps are particularly useful when applications repeatedly need the smallest available value.

The next document explores **Max-Heap**, including its ordering rules, insertion, extraction, and implementation differences from a Min-Heap.
