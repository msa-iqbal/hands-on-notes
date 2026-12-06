# Segment Tree

A **Segment Tree** is a tree-based data structure used to efficiently perform range queries and updates on an array.

It divides an array into smaller segments and stores information about each segment in a tree structure.

Instead of processing every element in a requested range, a Segment Tree combines precomputed information from relevant segments.

Segment Trees are commonly used for:

* Range sum queries.
* Range minimum and maximum queries.
* Range greatest common divisor queries.
* Range frequency and counting problems.
* Point updates.
* Range updates with lazy propagation.
* Competitive programming and algorithmic problem solving.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What a Segment Tree is.
* How it represents array intervals.
* How to build a Segment Tree.
* How to perform range queries.
* How to update individual elements.
* How lazy propagation works.
* How to implement a Segment Tree in TypeScript.
* How to analyze its time and space complexity.

# 🗁 Segment Tree Fundamentals

A Segment Tree represents an array as a hierarchy of intervals.

Consider the following array:

```typescript
const values = [2, 4, 6, 8, 10, 12, 14, 16];
```

The entire array represents the root interval:

```text
[0, 7]
```

The root is divided into two smaller intervals:

```text
[0, 3] and [4, 7]
```

Each interval is divided further until individual elements are represented by leaf nodes.

```mermaid
flowchart TD
    A["[0, 7]"] --> B["[0, 3]"]
    A --> C["[4, 7]"]
    B --> D["[0, 1]"]
    B --> E["[2, 3]"]
    C --> F["[4, 5]"]
    C --> G["[6, 7]"]
    D --> H["[0, 0]"]
    D --> I["[1, 1]"]
    E --> J["[2, 2]"]
    E --> K["[3, 3]"]
    F --> L["[4, 4]"]
    F --> M["[5, 5]"]
    G --> N["[6, 6]"]
    G --> O["[7, 7]"]
```

Each node represents an interval and stores an aggregate value calculated from that interval.

For a sum Segment Tree, the root stores the sum of the entire array.

# 🗁 How Segment Trees Work

A Segment Tree uses three fundamental operations:

1. Build: construct the tree from an input array.
2. Query: calculate an aggregate over a requested interval.
3. Update: modify an element and update affected ancestors.

The tree is usually implemented using an array rather than explicit node objects.

This representation provides efficient memory access and avoids allocating a separate object for every node.

# 🗁 Segment Tree for Range Sum

Consider:

```typescript
const values = [2, 4, 6, 8];
```

The corresponding sum tree stores:

```mermaid
flowchart TD
    A["[0, 3] = 20"] --> B["[0, 1] = 6"]
    A --> C["[2, 3] = 14"]
    B --> D["[0, 0] = 2"]
    B --> E["[1, 1] = 4"]
    C --> F["[2, 2] = 6"]
    C --> G["[3, 3] = 8"]
```

Each parent contains the sum of its children.

For example:

\[
20 = 6 + 14
\]

A range query can combine the values of fully covered nodes instead of visiting every element.

# 🗁 Segment Tree Indexing

A common array-based representation uses zero-based indexing.

For a node at index `i`:

* Left child: `2 * i + 1`
* Right child: `2 * i + 2`
* Parent: `Math.floor((i - 1) / 2)`

The root is stored at index `0`.

For an input array of length `n`, allocating approximately `4 * n` positions is a convenient and safe implementation strategy for a conventional recursive Segment Tree.

```typescript
const tree = new Array<number>(4 * n).fill(0);
```

Unused positions may remain in the allocated array.

# 🗁 Building a Segment Tree

Building the tree requires recursively dividing the current interval.

For each node:

1. If the interval contains one element, store that element.
2. Otherwise, calculate the midpoint.
3. Build the left child.
4. Build the right child.
5. Combine the child values.

For a sum tree:

\[
tree[node] = tree[left] + tree[right]
\]

TypeScript implementation:

```typescript
class SegmentTree {
  private tree: number[];
  private readonly n: number;

  constructor(private readonly values: number[]) {
    this.n = values.length;
    this.tree = new Array<number>(
      Math.max(1, 4 * this.n)
    ).fill(0);

    if (this.n > 0) {
      this.build(0, 0, this.n - 1);
    }
  }

  private build(
    node: number,
    start: number,
    end: number
  ): void {
    if (start === end) {
      this.tree[node] = this.values[start];
      return;
    }

    const mid = Math.floor((start + end) / 2);

    this.build(node * 2 + 1, start, mid);
    this.build(node * 2 + 2, mid + 1, end);

    this.tree[node] =
      this.tree[node * 2 + 1] +
      this.tree[node * 2 + 2];
  }
}
```

**Complexity:**

* Time: O(n).
* Space: O(n).

Every element contributes to one leaf, and the tree contains O(n) nodes.

# 🗁 Range Sum Query

A range sum query calculates the sum of elements between two indices.

For example:

```typescript
const values = [2, 4, 6, 8, 10, 12];
```

Query:

```text
Range: [1, 4]
```

Expected result:

\[
4 + 6 + 8 + 10 = 28
\]

A Segment Tree handles three possible situations for each visited node.

**No Overlap**

The node interval does not intersect the requested range.

Return the identity value `0` for sum queries.

**Complete Overlap**

The node interval is entirely inside the requested range.

Return the stored aggregate without exploring its children.

**Partial Overlap**

The node interval intersects the requested range partially.

Recursively query both children and combine their results.

```mermaid
flowchart TD
    A["Check node interval"] --> B{"No overlap?"}
    B -->|Yes| C["Return 0"]
    B -->|No| D{"Fully covered?"}
    D -->|Yes| E["Return stored sum"]
    D -->|No| F["Query both children"]
    F --> G["Combine child results"]
```

TypeScript implementation:

```typescript
query(
  left: number,
  right: number
): number {
  if (
    this.n === 0 ||
    left < 0 ||
    right >= this.n ||
    left > right
  ) {
    throw new RangeError("Invalid query range");
  }

  return this.queryRange(
    0,
    0,
    this.n - 1,
    left,
    right
  );
}

private queryRange(
  node: number,
  start: number,
  end: number,
  left: number,
  right: number
): number {
  if (right < start || end < left) {
    return 0;
  }

  if (left <= start && end <= right) {
    return this.tree[node];
  }

  const mid = Math.floor((start + end) / 2);

  const leftSum = this.queryRange(
    node * 2 + 1,
    start,
    mid,
    left,
    right
  );

  const rightSum = this.queryRange(
    node * 2 + 2,
    mid + 1,
    end,
    left,
    right
  );

  return leftSum + rightSum;
}
```

**Complexity:**

* Time: O(log n) for a standard range query.
* Auxiliary space: O(log n) recursive depth.

A query may visit multiple nodes, but the number of relevant boundary and fully covered nodes is bounded by O(log n) for a balanced Segment Tree.

# 🗁 Point Update

A point update changes one array element.

For example:

```typescript
const values = [2, 4, 6, 8];
```

Update:

```text
Index: 2
New value: 10
```

The array becomes:

```text
[2, 4, 10, 8]
```

Only the leaf representing index `2` and its ancestors need to be recalculated.

```mermaid
flowchart TD
    A["Root interval"] --> B["Left subtree"]
    A --> C["Right subtree"]
    C --> D["Updated leaf"]
    D --> E["Update leaf value"]
    E --> F["Recalculate ancestors"]
```

Implementation:

```typescript
update(index: number, value: number): void {
  if (index < 0 || index >= this.n) {
    throw new RangeError("Invalid update index");
  }

  this.values[index] = value;

  this.updatePoint(
    0,
    0,
    this.n - 1,
    index,
    value
  );
}

private updatePoint(
  node: number,
  start: number,
  end: number,
  index: number,
  value: number
): void {
  if (start === end) {
    this.tree[node] = value;
    return;
  }

  const mid = Math.floor((start + end) / 2);

  if (index <= mid) {
    this.updatePoint(
      node * 2 + 1,
      start,
      mid,
      index,
      value
    );
  } else {
    this.updatePoint(
      node * 2 + 2,
      mid + 1,
      end,
      index,
      value
    );
  }

  this.tree[node] =
    this.tree[node * 2 + 1] +
    this.tree[node * 2 + 2];
}
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(log n) recursive depth.

Only one root-to-leaf path is modified.

# 🗁 Complete Range Sum Segment Tree

The following implementation combines construction, range queries, and point updates.

```typescript
class SegmentTree {
  private tree: number[];
  private readonly n: number;

  constructor(private readonly values: number[]) {
    this.n = values.length;

    this.tree = new Array<number>(
      Math.max(1, 4 * this.n)
    ).fill(0);

    if (this.n > 0) {
      this.build(0, 0, this.n - 1);
    }
  }

  private build(
    node: number,
    start: number,
    end: number
  ): void {
    if (start === end) {
      this.tree[node] = this.values[start];
      return;
    }

    const mid = Math.floor((start + end) / 2);

    this.build(node * 2 + 1, start, mid);
    this.build(node * 2 + 2, mid + 1, end);

    this.pull(node);
  }

  private pull(node: number): void {
    this.tree[node] =
      this.tree[node * 2 + 1] +
      this.tree[node * 2 + 2];
  }

  query(left: number, right: number): number {
    this.validateRange(left, right);

    return this.queryRange(
      0,
      0,
      this.n - 1,
      left,
      right
    );
  }

  private queryRange(
    node: number,
    start: number,
    end: number,
    left: number,
    right: number
  ): number {
    if (right < start || end < left) {
      return 0;
    }

    if (left <= start && end <= right) {
      return this.tree[node];
    }

    const mid = Math.floor((start + end) / 2);

    const leftSum = this.queryRange(
      node * 2 + 1,
      start,
      mid,
      left,
      right
    );

    const rightSum = this.queryRange(
      node * 2 + 2,
      mid + 1,
      end,
      left,
      right
    );

    return leftSum + rightSum;
  }

  update(index: number, value: number): void {
    if (index < 0 || index >= this.n) {
      throw new RangeError("Invalid update index");
    }

    this.values[index] = value;

    this.updatePoint(
      0,
      0,
      this.n - 1,
      index,
      value
    );
  }

  private updatePoint(
    node: number,
    start: number,
    end: number,
    index: number,
    value: number
  ): void {
    if (start === end) {
      this.tree[node] = value;
      return;
    }

    const mid = Math.floor((start + end) / 2);

    if (index <= mid) {
      this.updatePoint(
        node * 2 + 1,
        start,
        mid,
        index,
        value
      );
    } else {
      this.updatePoint(
        node * 2 + 2,
        mid + 1,
        end,
        index,
        value
      );
    }

    this.pull(node);
  }

  private validateRange(
    left: number,
    right: number
  ): void {
    if (
      this.n === 0 ||
      left < 0 ||
      right >= this.n ||
      left > right
    ) {
      throw new RangeError("Invalid query range");
    }
  }
}
```

Usage:

```typescript
const values = [2, 4, 6, 8, 10, 12];

const segmentTree = new SegmentTree(values);

console.log(segmentTree.query(1, 4));
// 28

segmentTree.update(2, 20);

console.log(segmentTree.query(1, 4));
// 42
```

The original array is updated together with the tree so that both representations remain consistent.

# 🗁 Lazy Propagation

A normal Segment Tree efficiently supports point updates.

However, updating every element in a large range individually can take O(n) time.

**Lazy Propagation** optimizes range updates by postponing the actual propagation of changes to child nodes.

Instead of immediately updating every affected element, the tree stores a pending update at a node.

That pending update is applied to its children only when a later operation needs to access them.

Consider this operation:

```text
Add 5 to every element in range [1, 6].
```

A naive implementation may visit all six affected elements.

With lazy propagation, a fully covered segment can be updated directly using its length.

For range sum:

\[
sum' = sum + (value \times segmentLength)
\]

The update is also recorded in a lazy array.

```mermaid
flowchart TD
    A["Range update request"] --> B{"Node fully covered?"}
    B -->|Yes| C["Update node aggregate"]
    C --> D["Record lazy update"]
    B -->|No| E["Push pending updates"]
    E --> F["Update relevant children"]
    F --> G["Recalculate parent"]
```

# 🗁 Lazy Value Propagation

A lazy array stores pending updates for individual tree nodes.

For range addition:

```typescript
const lazy: number[] = [];
```

A nonzero value indicates that an addition still needs to be applied to the node's children.

Before descending into a node, pending updates are pushed downward.

```typescript
private push(
  node: number,
  start: number,
  end: number
): void {
  const pending = this.lazy[node];

  if (pending === 0 || start === end) {
    return;
  }

  const leftChild = node * 2 + 1;
  const rightChild = node * 2 + 2;

  const mid = Math.floor((start + end) / 2);

  this.tree[leftChild] +=
    pending * (mid - start + 1);

  this.tree[rightChild] +=
    pending * (end - mid);

  this.lazy[leftChild] += pending;
  this.lazy[rightChild] += pending;

  this.lazy[node] = 0;
}
```

The left child represents `mid - start + 1` elements.

The right child represents `end - mid` elements.

# 🗁 Range Update with Lazy Propagation

A range update has three cases:

* No overlap: return without changing anything.
* Complete overlap: update the node and store a pending operation.
* Partial overlap: propagate pending updates, recursively update children, and recalculate the parent.

```typescript
private updateRange(
  node: number,
  start: number,
  end: number,
  left: number,
  right: number,
  value: number
): void {
  if (right < start || end < left) {
    return;
  }

  if (left <= start && end <= right) {
    this.tree[node] +=
      value * (end - start + 1);

    this.lazy[node] += value;

    return;
  }

  this.push(node, start, end);

  const mid = Math.floor((start + end) / 2);

  this.updateRange(
    node * 2 + 1,
    start,
    mid,
    left,
    right,
    value
  );

  this.updateRange(
    node * 2 + 2,
    mid + 1,
    end,
    left,
    right,
    value
  );

  this.pull(node);
}
```

The update is recorded at fully covered nodes rather than immediately visiting every leaf.

# 🗁 Range Query with Lazy Propagation

A query must apply pending updates before exploring child nodes.

```typescript
private queryRange(
  node: number,
  start: number,
  end: number,
  left: number,
  right: number
): number {
  if (right < start || end < left) {
    return 0;
  }

  if (left <= start && end <= right) {
    return this.tree[node];
  }

  this.push(node, start, end);

  const mid = Math.floor((start + end) / 2);

  const leftSum = this.queryRange(
    node * 2 + 1,
    start,
    mid,
    left,
    right
  );

  const rightSum = this.queryRange(
    node * 2 + 2,
    mid + 1,
    end,
    left,
    right
  );

  return leftSum + rightSum;
}
```

The pending update must be pushed before reading partially covered children.

**Complexity:**

| Operation | Time Complexity |
|---|---|
| Build | O(n) |
| Range sum query | O(log n) |
| Point update | O(log n) |
| Range addition update | O(log n) |

The tree and lazy arrays require O(n) space.

# 🗁 Segment Tree for Other Operations

Segment Trees are not limited to sums.

The same structure can store different aggregate values.

**Range Minimum**

Store the smallest value in each segment.

The identity value for an empty query result is positive infinity.

```typescript
const combine = (a: number, b: number): number =>
  Math.min(a, b);

const identity = Number.POSITIVE_INFINITY;
```

**Range Maximum**

Store the largest value in each segment.

```typescript
const combine = (a: number, b: number): number =>
  Math.max(a, b);

const identity = Number.NEGATIVE_INFINITY;
```

**Range Greatest Common Divisor**

Store the GCD of each segment.

```typescript
function gcd(a: number, b: number): number {
  while (b !== 0) {
    [a, b] = [b, a % b];
  }

  return Math.abs(a);
}
```

**Range Product**

Store the product of each segment.

The identity value is `1`.

The aggregate operation must be associative so that segment results can be combined correctly.

# 🗁 Generic Segment Tree Design

A Segment Tree can be generalized by separating the aggregation operation from the tree structure.

A generic design should define:

* The value type.
* The combine operation.
* The identity element.

For example:

```typescript
type Combine<T> = (left: T, right: T) => T;

class GenericSegmentTree<T> {
  private tree: T[];
  private readonly n: number;

  constructor(
    private readonly values: T[],
    private readonly combine: Combine<T>,
    private readonly identity: T
  ) {
    this.n = values.length;

    this.tree = new Array<T>(
      Math.max(1, 4 * this.n)
    ).fill(identity);

    if (this.n > 0) {
      this.build(0, 0, this.n - 1);
    }
  }

  private build(
    node: number,
    start: number,
    end: number
  ): void {
    if (start === end) {
      this.tree[node] = this.values[start];
      return;
    }

    const mid = Math.floor((start + end) / 2);

    this.build(node * 2 + 1, start, mid);
    this.build(node * 2 + 2, mid + 1, end);

    this.tree[node] = this.combine(
      this.tree[node * 2 + 1],
      this.tree[node * 2 + 2]
    );
  }

  query(left: number, right: number): T {
    if (
      this.n === 0 ||
      left < 0 ||
      right >= this.n ||
      left > right
    ) {
      throw new RangeError("Invalid query range");
    }

    return this.queryRange(
      0,
      0,
      this.n - 1,
      left,
      right
    );
  }

  private queryRange(
    node: number,
    start: number,
    end: number,
    left: number,
    right: number
  ): T {
    if (right < start || end < left) {
      return this.identity;
    }

    if (left <= start && end <= right) {
      return this.tree[node];
    }

    const mid = Math.floor((start + end) / 2);

    const leftResult = this.queryRange(
      node * 2 + 1,
      start,
      mid,
      left,
      right
    );

    const rightResult = this.queryRange(
      node * 2 + 2,
      mid + 1,
      end,
      left,
      right
    );

    return this.combine(leftResult, rightResult);
  }
}
```

Example using minimum:

```typescript
const minimumTree = new GenericSegmentTree(
  [8, 3, 6, 2, 9, 4],
  Math.min,
  Number.POSITIVE_INFINITY
);

console.log(minimumTree.query(1, 4));
// 2
```

This generic implementation demonstrates aggregation, but it does not include updates or lazy propagation.

# 🗁 Segment Tree vs Prefix Sum

Both Prefix Sum arrays and Segment Trees support range sum queries, but their update characteristics differ.

| Feature | Prefix Sum | Segment Tree |
|---|---|---|
| Build | O(n) | O(n) |
| Range sum query | O(1) | O(log n) |
| Point update | O(n) | O(log n) |
| Range update | Depends on technique | O(log n) with lazy propagation |
| Memory | O(n) | O(n) |
| Implementation | Simpler | More complex |

Use Prefix Sums when the array rarely changes and range sum queries dominate.

Use Segment Trees when updates and range queries both need to be efficient.

# 🗁 Segment Tree vs Fenwick Tree

A Fenwick Tree, also called a Binary Indexed Tree, is another data structure for maintaining cumulative information.

| Feature | Segment Tree | Fenwick Tree |
|---|---|---|
| Point update | O(log n) | O(log n) |
| Prefix sum | O(log n) | O(log n) |
| Range sum | O(log n) | O(log n) |
| Range minimum | Supported with suitable design | Not generally supported by the standard structure |
| Lazy range updates | Supported | More specialized techniques required |
| Implementation | More complex | Usually simpler |
| Memory | O(n) | O(n) |

A Fenwick Tree is often preferable for straightforward prefix and range-sum operations.

A Segment Tree is more flexible for different associative aggregate operations and complex update patterns.

# 🗁 Common Mistakes

* Using an incorrect midpoint calculation.
* Confusing inclusive and exclusive interval boundaries.
* Allocating too little space for the tree.
* Forgetting to recalculate ancestors after an update.
* Returning the wrong identity value for a query operation.
* Failing to handle empty arrays.
* Updating a leaf without updating its ancestors.
* Applying lazy updates without accounting for segment length.
* Forgetting to push pending updates before partial queries.
* Using a non-associative operation as a segment aggregate.
* Mixing point assignment with range addition without clearly defining update semantics.

# 🗁 Best Practices

* Use inclusive intervals consistently throughout the implementation.
* Validate query ranges and update indices.
* Allocate approximately `4 * n` positions for a recursive array-based implementation.
* Use helper methods such as `pull()` and `push()` to reduce duplicated logic.
* Choose the correct identity element for the aggregation operation.
* Use lazy propagation only when range updates justify the added complexity.
* Prefer iterative implementations when reducing recursion overhead is important.
* Test single-element arrays, full-range queries, boundary updates, and negative values.
* Use `number` carefully when exact integer arithmetic exceeds JavaScript's safe integer range.

# 🗁 Summary

A Segment Tree is a powerful data structure for maintaining aggregate information over array intervals.

Its core operations are:

* Build: O(n).
* Range query: O(log n).
* Point update: O(log n).
* Range update with lazy propagation: O(log n) for supported update operations.

It supports many aggregate operations, including sum, minimum, maximum, and greatest common divisor.

The next document explores **Fenwick Trees**, also known as Binary Indexed Trees, which provide a compact and efficient approach to cumulative frequency and prefix-sum queries.
