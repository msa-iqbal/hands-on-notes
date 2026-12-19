# Heap Implementation

Implementing a Heap requires maintaining two fundamental properties:

* **Shape Property:** The Heap must remain a complete binary tree.
* **Heap Property:** Every parent must maintain the correct ordering relationship with its children.

A binary Heap is typically implemented using a dynamic array rather than explicit tree nodes.

This approach makes insertion, extraction, and Heap construction efficient while keeping the implementation relatively simple.

In this document, we will implement reusable Min-Heap and Max-Heap functionality using TypeScript.

# 🗁 Implementation Architecture

A conventional binary Heap requires the following components:

| Component | Responsibility |
|---|---|
| Internal array | Stores Heap elements |
| Comparator | Determines element priority |
| Parent index | Calculates a node's parent |
| Left child index | Calculates the left child |
| Right child index | Calculates the right child |
| Sift Up | Restores ordering toward the root |
| Sift Down | Restores ordering toward the leaves |
| Insert | Adds a new element |
| Peek | Returns the root element |
| Extract | Removes and returns the root |
| Build Heap | Converts an array into a valid Heap |

# 🗁 Zero-Based Array Indexing

A binary Heap uses zero-based indexing.

For an element at index `i`:

$$
parent(i) = \left\lfloor \frac{i-1}{2} \right\rfloor
$$

$$
left(i) = 2i+1
$$

$$
right(i) = 2i+2
$$

These formulas are used throughout the implementation.

```typescript
class HeapIndex {
  static parent(index: number): number {
    return Math.floor((index - 1) / 2);
  }

  static left(index: number): number {
    return 2 * index + 1;
  }

  static right(index: number): number {
    return 2 * index + 2;
  }
}

console.log(HeapIndex.parent(4)); // 1
console.log(HeapIndex.left(1));   // 3
console.log(HeapIndex.right(1));  // 4
```

# 🗁 Comparator Function

A comparator determines the priority relationship between two elements.

A common comparator convention is:

* Negative result: The first element has higher priority.
* Positive result: The second element has higher priority.
* Zero: Both elements have equivalent priority.

For numeric values, a Min-Heap comparator can be defined as:

```typescript
const minComparator = (
  a: number,
  b: number
): number => {
  if (a < b) return -1;
  if (a > b) return 1;
  return 0;
};
```

A Max-Heap comparator reverses the comparison:

```typescript
const maxComparator = (
  a: number,
  b: number
): number => {
  if (a > b) return -1;
  if (a < b) return 1;
  return 0;
};
```

The comparator allows one Heap implementation to support different ordering strategies.

# 🗁 Sift Up Implementation

Sift Up restores the Heap Property after inserting a new element.

The algorithm:

1. Starts at the newly inserted element.
2. Calculates its parent index.
3. Compares the element with its parent.
4. Swaps them if the child has higher priority.
5. Continues until the ordering is valid or the root is reached.

```typescript
function siftUp(
  heap: number[],
  startIndex: number,
  compare: (a: number, b: number) => number
): void {
  let index = startIndex;

  while (index > 0) {
    const parentIndex = Math.floor((index - 1) / 2);

    if (compare(heap[index], heap[parentIndex]) >= 0) {
      break;
    }

    [heap[index], heap[parentIndex]] = [
      heap[parentIndex],
      heap[index]
    ];

    index = parentIndex;
  }
}

const heap = [10, 15, 20];

heap.push(5);

siftUp(heap, heap.length - 1, minComparator);

console.log(heap); // [5, 10, 20, 15]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

The element can move upward by at most the Heap height.

# 🗁 Sift Down Implementation

Sift Down restores the Heap Property after replacing or modifying an element.

The algorithm:

1. Starts at the replacement element.
2. Calculates its left and right child indices.
3. Finds the child with the highest priority.
4. Compares that child with the current element.
5. Swaps them if the child has higher priority.
6. Continues until the ordering is valid or the element reaches a leaf.

```typescript
function siftDown(
  heap: number[],
  startIndex: number,
  compare: (a: number, b: number) => number
): void {
  let index = startIndex;
  const size = heap.length;

  while (true) {
    const leftIndex = 2 * index + 1;
    const rightIndex = 2 * index + 2;

    let priorityIndex = index;

    if (
      leftIndex < size &&
      compare(heap[leftIndex], heap[priorityIndex]) < 0
    ) {
      priorityIndex = leftIndex;
    }

    if (
      rightIndex < size &&
      compare(heap[rightIndex], heap[priorityIndex]) < 0
    ) {
      priorityIndex = rightIndex;
    }

    if (priorityIndex === index) {
      break;
    }

    [heap[index], heap[priorityIndex]] = [
      heap[priorityIndex],
      heap[index]
    ];

    index = priorityIndex;
  }
}

const heap = [20, 10, 15, 30, 25];

siftDown(heap, 0, minComparator);

console.log(heap); // [10, 20, 15, 30, 25]
```

**Time Complexity:** O(log n)

**Auxiliary Space Complexity:** O(1)

The algorithm moves downward by at most the Heap height.

# 🗁 Generic Binary Heap

A generic Binary Heap can support different data types and ordering strategies through a comparator.

Instead of implementing Min-Heap and Max-Heap separately, we can create a reusable `BinaryHeap<T>` class.

The comparator determines which element should appear at the root.

The implementation below supports:

* Min-Heap and Max-Heap behavior.
* Generic TypeScript values.
* Insertion.
* Root access.
* Root extraction.
* Bottom-up Heap construction.
* Arbitrary element removal.
* Heap validation.
* Array inspection.

```typescript
type Comparator<T> = (
  a: T,
  b: T
) => number;

class BinaryHeap<T> {
  private heap: T[];

  constructor(
    private readonly compare: Comparator<T>,
    values: T[] = []
  ) {
    this.heap = [...values];
    this.buildHeap();
  }

  get size(): number {
    return this.heap.length;
  }

  isEmpty(): boolean {
    return this.heap.length === 0;
  }

  peek(): T | undefined {
    return this.heap[0];
  }

  insert(value: T): void {
    this.heap.push(value);
    this.siftUp(this.heap.length - 1);
  }

  extract(): T | undefined {
    if (this.heap.length === 0) {
      return undefined;
    }

    const root = this.heap[0];
    const last = this.heap.pop()!;

    if (this.heap.length > 0) {
      this.heap[0] = last;
      this.siftDown(0);
    }

    return root;
  }

  remove(value: T): boolean {
    const index = this.heap.findIndex(
      item => this.compare(item, value) === 0
    );

    if (index === -1) {
      return false;
    }

    const last = this.heap.pop()!;

    if (index === this.heap.length) {
      return true;
    }

    this.heap[index] = last;

    const parentIndex = Math.floor((index - 1) / 2);

    if (
      index > 0 &&
      this.compare(
        this.heap[index],
        this.heap[parentIndex]
      ) < 0
    ) {
      this.siftUp(index);
    } else {
      this.siftDown(index);
    }

    return true;
  }

  toArray(): T[] {
    return [...this.heap];
  }

  isValid(): boolean {
    for (let index = 1; index < this.heap.length; index++) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (
        this.compare(
          this.heap[index],
          this.heap[parentIndex]
        ) < 0
      ) {
        return false;
      }
    }

    return true;
  }

  private buildHeap(): void {
    const lastParent = Math.floor(this.heap.length / 2) - 1;

    for (let index = lastParent; index >= 0; index--) {
      this.siftDown(index);
    }
  }

  private siftUp(startIndex: number): void {
    let index = startIndex;

    while (index > 0) {
      const parentIndex = Math.floor((index - 1) / 2);

      if (
        this.compare(
          this.heap[index],
          this.heap[parentIndex]
        ) >= 0
      ) {
        break;
      }

      [this.heap[index], this.heap[parentIndex]] = [
        this.heap[parentIndex],
        this.heap[index]
      ];

      index = parentIndex;
    }
  }

  private siftDown(startIndex: number): void {
    let index = startIndex;
    const size = this.heap.length;

    while (true) {
      const leftIndex = 2 * index + 1;
      const rightIndex = 2 * index + 2;

      let priorityIndex = index;

      if (
        leftIndex < size &&
        this.compare(
          this.heap[leftIndex],
          this.heap[priorityIndex]
        ) < 0
      ) {
        priorityIndex = leftIndex;
      }

      if (
        rightIndex < size &&
        this.compare(
          this.heap[rightIndex],
          this.heap[priorityIndex]
        ) < 0
      ) {
        priorityIndex = rightIndex;
      }

      if (priorityIndex === index) {
        break;
      }

      [this.heap[index], this.heap[priorityIndex]] = [
        this.heap[priorityIndex],
        this.heap[index]
      ];

      index = priorityIndex;
    }
  }
}
```

The implementation maintains the Heap Property through its private Sift Up and Sift Down methods.

The `remove()` method removes the first element considered equivalent by the comparator. Therefore, comparator equality should represent the intended removal identity.

The comparator should also define a consistent ordering. For example, it should be deterministic and transitive.

# 🗁 Creating a Min-Heap

A Min-Heap uses a comparator that gives smaller values higher priority.

```typescript
const minHeap = new BinaryHeap<number>(
  (a, b) => a - b
);

minHeap.insert(20);
minHeap.insert(10);
minHeap.insert(30);
minHeap.insert(5);
minHeap.insert(15);

console.log(minHeap.peek());    // 5
console.log(minHeap.size);      // 5
console.log(minHeap.isValid()); // true
console.log(minHeap.toArray()); // Heap array representation
```

Extracting elements returns them in ascending priority order:

```typescript
const sortedValues: number[] = [];

while (!minHeap.isEmpty()) {
  sortedValues.push(minHeap.extract()!);
}

console.log(sortedValues);
// [5, 10, 15, 20, 30]
```

The extraction loop repeatedly removes the minimum element.

# 🗁 Creating a Max-Heap

A Max-Heap uses a comparator that gives larger values higher priority.

```typescript
const maxHeap = new BinaryHeap<number>(
  (a, b) => b - a
);

maxHeap.insert(20);
maxHeap.insert(10);
maxHeap.insert(30);
maxHeap.insert(5);
maxHeap.insert(15);

console.log(maxHeap.peek());    // 30
console.log(maxHeap.size);      // 5
console.log(maxHeap.isValid()); // true
```

Extracting elements returns them in descending priority order:

```typescript
const descendingValues: number[] = [];

while (!maxHeap.isEmpty()) {
  descendingValues.push(maxHeap.extract()!);
}

console.log(descendingValues);
// [30, 20, 15, 10, 5]
```

The same Heap implementation supports both ordering strategies.

For numeric comparators, subtraction is convenient for ordinary finite values. Explicit comparisons are preferable when working with values where subtraction may produce an unsuitable result, such as certain custom numeric domains.

# 🗁 Generic Heap with Objects

Heaps are not restricted to primitive values.

A comparator can prioritize objects using one of their properties.

Consider a task scheduling system:

```typescript
interface Task {
  id: number;
  name: string;
  priority: number;
}
```

Create a Min-Heap that processes the task with the smallest numeric priority first:

```typescript
const taskHeap = new BinaryHeap<Task>(
  (a, b) => a.priority - b.priority
);

taskHeap.insert({
  id: 1,
  name: "Generate Report",
  priority: 3
});

taskHeap.insert({
  id: 2,
  name: "Fix Production Bug",
  priority: 1
});

taskHeap.insert({
  id: 3,
  name: "Update Documentation",
  priority: 5
});

console.log(taskHeap.extract());
```

The extracted task is:

```typescript
{
  id: 2,
  name: "Fix Production Bug",
  priority: 1
}
```

The Heap uses the `priority` property to determine ordering.

# 🗁 Custom Object Comparators

A comparator can implement more complex ordering rules.

For example, tasks can be prioritized by:

1. Higher priority score.
2. Earlier creation time when priority scores are equal.

```typescript
interface ScheduledTask {
  id: number;
  priority: number;
  createdAt: number;
}

const scheduledTasks = new BinaryHeap<ScheduledTask>(
  (a, b) => {
    if (a.priority !== b.priority) {
      return b.priority - a.priority;
    }

    return a.createdAt - b.createdAt;
  }
);

scheduledTasks.insert({
  id: 1,
  priority: 5,
  createdAt: 300
});

scheduledTasks.insert({
  id: 2,
  priority: 10,
  createdAt: 200
});

scheduledTasks.insert({
  id: 3,
  priority: 10,
  createdAt: 100
});

console.log(scheduledTasks.extract());
// { id: 3, priority: 10, createdAt: 100 }
```

This is a Max-Heap by priority, with earlier timestamps breaking ties.

The comparator defines the priority policy without changing the Heap implementation.

# 🗁 Building a Heap from an Existing Array

A Heap can be constructed directly from an existing collection.

The generic implementation uses bottom-up Heap construction.

```typescript
const values = [40, 10, 30, 5, 20, 15];

const heap = new BinaryHeap<number>(
  (a, b) => a - b,
  values
);

console.log(heap.peek());    // 5
console.log(heap.isValid()); // true
console.log(heap.size);      // 6
```

The original array remains unchanged because the constructor creates a copy.

Bottom-up construction starts from the last non-leaf node and applies Sift Down until reaching the root.

**Time Complexity:** O(n)

**Auxiliary Space Complexity:** O(n) for the copied array.

# 🗁 Heap Operation Complexity

For a binary Heap containing `n` elements:

| Operation | Time Complexity | Explanation |
|---|---|---|
| Peek | O(1) | Root is at index 0 |
| Insert | O(log n) | Sift Up |
| Extract | O(log n) | Sift Down |
| Remove by value | O(n) | Linear search plus Heap repair |
| Build Heap | O(n) | Bottom-up construction |
| Validate Heap | O(n) | Checks parent-child relationships |
| Convert to array | O(n) | Creates a shallow copy |
| Check size | O(1) | Reads array length |
| Check empty | O(1) | Reads array length |

The Heap requires O(n) storage for its elements.

# 🗁 Heap Implementation Complexity

The implementation uses an array and performs operations according to the Heap height.

Since a complete binary tree has logarithmic height:

$$
h = O(\log n)
$$

Sift Up and Sift Down each perform at most one movement per level.

Therefore:

$$
T_{\text{insert}}(n) = O(\log n)
$$

$$
T_{\text{extract}}(n) = O(\log n)
$$

Bottom-up Heap construction is linear because most nodes are near the leaves and require little or no movement.

$$
T_{\text{build}}(n) = O(n)
$$

# 🗁 Testing Heap Operations

Heap implementations should be tested against important edge cases.

```typescript
function testMinHeap(): void {
  const heap = new BinaryHeap<number>(
    (a, b) => a - b
  );

  console.assert(heap.isEmpty());
  console.assert(heap.peek() === undefined);
  console.assert(heap.extract() === undefined);

  heap.insert(10);
  heap.insert(5);
  heap.insert(20);
  heap.insert(3);

  console.assert(heap.peek() === 3);
  console.assert(heap.size === 4);
  console.assert(heap.isValid());

  console.assert(heap.extract() === 3);
  console.assert(heap.extract() === 5);

  console.assert(heap.remove(20));
  console.assert(!heap.remove(100));

  console.assert(heap.isValid());
  console.assert(heap.extract() === 10);
  console.assert(heap.isEmpty());
}

testMinHeap();
```

Important test cases include:

* Empty Heap.
* Single-element Heap.
* Multiple insertions.
* Duplicate values.
* Negative values.
* Repeated extraction.
* Removing an existing value.
* Removing a nonexistent value.
* Building from an unsorted array.
* Maintaining the Heap Property after every operation.

# 🗁 Common Implementation Mistakes

* Using an incorrect parent or child index formula.
* Forgetting to copy the input array when mutation is not intended.
* Selecting the wrong child during Sift Down.
* Forgetting to handle an empty Heap.
* Returning the replacement element instead of the original root.
* Applying inconsistent comparator logic.
* Forgetting to restore the Heap Property after arbitrary removal.
* Assuming the Heap array is sorted.
* Using repeated insertion when bottom-up construction is more efficient.
* Treating comparator equality as object identity without defining the intended semantics.

# 🗁 Best Practices

* Encapsulate Heap internals inside a class.
* Use a comparator to support different priority rules.
* Keep the underlying array private.
* Return shallow copies when exposing the internal array.
* Validate empty-Heap behavior.
* Use bottom-up construction for existing collections.
* Keep Sift Up and Sift Down as separate internal methods.
* Use deterministic comparators.
* Test duplicate values and edge cases.
* Document whether comparator equality means priority equivalence or removal identity.

# 🗁 Summary

A reusable Heap implementation can be built using a dynamic array, index calculations, a comparator, Sift Up, and Sift Down.

The generic `BinaryHeap<T>` implementation supports:

* Min-Heap behavior.
* Max-Heap behavior.
* Generic object prioritization.
* Insertion and extraction.
* Arbitrary element removal.
* Bottom-up Heap construction.
* Heap invariant validation.

The most important implementation complexities are:

| Operation | Complexity |
|---|---|
| Peek | O(1) |
| Insert | O(log n) |
| Extract | O(log n) |
| Build Heap | O(n) |
| Remove by value | O(n) |
| Search | O(n) |

The next document explores **Priority Queue**, including priority-based processing, implementation using a Heap, and practical scheduling applications.
