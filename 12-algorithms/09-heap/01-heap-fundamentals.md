# Heap Fundamentals

A **Heap** is a specialized tree-based data structure that maintains a specific ordering relationship between parent and child nodes.

A conventional binary Heap is a **complete binary tree** that satisfies the Heap Property.

Unlike a Binary Search Tree, a Heap does not maintain a complete sorted order. Instead, it guarantees that the root contains the minimum or maximum element, depending on the Heap type.

Heaps are commonly implemented using arrays because the complete binary tree structure allows parent-child relationships to be calculated directly from array indices.

# 🗁 What Is a Heap?

A Heap is a tree structure with two essential properties:

* **Shape Property:** The tree must be complete.
* **Heap Property:** Every parent node must maintain the required ordering relationship with its children.

Consider this Min-Heap:

```mermaid
flowchart TD
    A["2"] --> B["5"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
    C --> F["15"]
    C --> G["20"]
```

The root contains `2`, the smallest element.

Every parent is less than or equal to its children:

* `2 ≤ 5` and `2 ≤ 8`
* `5 ≤ 10` and `5 ≤ 12`
* `8 ≤ 15` and `8 ≤ 20`

The tree satisfies both the Shape Property and the Heap Property.

# 🗁 Shape Property

The Shape Property requires a binary Heap to be a complete binary tree.

A complete binary tree follows these rules:

* Every level except possibly the last must be completely filled.
* Nodes on the last level must be positioned as far left as possible.
* There must be no empty position before an occupied position on the last level.

Example of a complete binary tree:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
```

The final level contains nodes `4`, `5`, and `6`, filled from left to right.

An incomplete structure:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
    style D fill:#d1fae5,stroke:#059669
    style F fill:#fecaca,stroke:#dc2626
```

This illustration represents a violation when a later position is occupied while an earlier position is empty. In an actual complete binary tree, the missing position must not occur before an occupied position on the final level.

# 🗁 Heap Property

The Heap Property defines the ordering relationship between a parent node and its children.

There are two primary variants.

**Min-Heap Property**

Every parent must be less than or equal to its children.

$$
parent \leq child
$$

Example:

```mermaid
flowchart TD
    A["3"] --> B["7"]
    A --> C["9"]
    B --> D["12"]
    B --> E["15"]
    C --> F["11"]
    C --> G["18"]
```

The minimum element is always at the root.

**Max-Heap Property**

Every parent must be greater than or equal to its children.

$$
parent \geq child
$$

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

The maximum element is always at the root.

# 🗁 Min-Heap vs Max-Heap

| Property | Min-Heap | Max-Heap |
|---|---|---|
| Root element | Minimum | Maximum |
| Parent-child rule | Parent ≤ child | Parent ≥ child |
| Priority | Smaller values first | Larger values first |
| Typical use | Minimum-priority queue | Maximum-priority queue |
| Root extraction | Extract minimum | Extract maximum |

Both variants have the same tree structure and operational complexity.

The primary difference is the comparison rule used during insertion and removal.

# 🗁 Complete Binary Tree vs Full Binary Tree

These concepts are related but have different definitions.

**Complete Binary Tree**

* All levels except possibly the last are full.
* The last level is filled from left to right.
* The number of children per node may be zero, one, or two.

**Full Binary Tree**

* Every node has either zero or exactly two children.
* No node has only one child.

A complete binary tree does not necessarily have to be full.

For example:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
```

This is a complete binary tree, but it is not full because node `2` has only one child.

# 🗁 Array Representation

A binary Heap is usually stored in a zero-based array.

Consider this Min-Heap:

```mermaid
flowchart TD
    A["2 · Index 0"] --> B["5 · Index 1"]
    A --> C["8 · Index 2"]
    B --> D["10 · Index 3"]
    B --> E["12 · Index 4"]
    C --> F["15 · Index 5"]
    C --> G["20 · Index 6"]
```

Its array representation is:

```typescript
const heap: number[] = [
  2,
  5,
  8,
  10,
  12,
  15,
  20
];
```

The array stores elements in level-order traversal.

This representation avoids the need for explicit node objects and pointer references.

# 🗁 Parent Index Calculation

For a node at index `i`, its parent index is:

$$
parent(i) = \left\lfloor \frac{i-1}{2} \right\rfloor
$$

TypeScript implementation:

```typescript
function getParentIndex(index: number): number {
  return Math.floor((index - 1) / 2);
}

console.log(getParentIndex(1)); // 0
console.log(getParentIndex(2)); // 0
console.log(getParentIndex(4)); // 1
console.log(getParentIndex(6)); // 2
```

The root node at index `0` has no parent.

A production implementation should avoid requesting a parent index for the root.

# 🗁 Left Child Index Calculation

For a node at index `i`, its left child index is:

$$
left(i) = 2i + 1
$$

TypeScript implementation:

```typescript
function getLeftChildIndex(index: number): number {
  return 2 * index + 1;
}

console.log(getLeftChildIndex(0)); // 1
console.log(getLeftChildIndex(1)); // 3
console.log(getLeftChildIndex(2)); // 5
```

The calculated index must be checked against the array length before accessing the child.

# 🗁 Right Child Index Calculation

For a node at index `i`, its right child index is:

$$
right(i) = 2i + 2
$$

TypeScript implementation:

```typescript
function getRightChildIndex(index: number): number {
  return 2 * index + 2;
}

console.log(getRightChildIndex(0)); // 2
console.log(getRightChildIndex(1)); // 4
console.log(getRightChildIndex(2)); // 6
```

A right child may not exist even when a left child exists.

# 🗁 Index Calculation Utility

The three formulas can be combined into a utility class.

```typescript
class HeapIndex {
  static parent(index: number): number {
    if (index <= 0) {
      return -1;
    }

    return Math.floor((index - 1) / 2);
  }

  static leftChild(index: number): number {
    return 2 * index + 1;
  }

  static rightChild(index: number): number {
    return 2 * index + 2;
  }
}

console.log(HeapIndex.parent(4));     // 1
console.log(HeapIndex.leftChild(1));  // 3
console.log(HeapIndex.rightChild(1)); // 4
```

Returning `-1` for the root's parent provides a simple indication that no parent exists.

# 🗁 Heap Height

The height of a binary Heap is determined by its number of levels.

For a nonempty Heap containing `n` nodes, its maximum height measured in edges is:

$$
h = \lfloor \log_2(n) \rfloor
$$

The height grows logarithmically as the number of elements increases.

| Number of Nodes | Maximum Height |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 7 | 2 |
| 8 | 3 |
| 15 | 3 |
| 16 | 4 |
| 31 | 4 |
| 32 | 5 |

This property makes Heap insertion and root extraction efficient.

# 🗁 Heap Levels

A binary tree can contain at most \(2^d\) nodes at depth `d`.

For a complete binary tree:

* Level `0` contains at most 1 node.
* Level `1` contains at most 2 nodes.
* Level `2` contains at most 4 nodes.
* Level `3` contains at most 8 nodes.

The maximum number of nodes in a binary tree of height `h` is:

$$
n = 2^{h+1} - 1
$$

The minimum number of nodes in a complete binary tree of height `h` is:

$$
n = 2^h
$$

These relationships explain why the height of a Heap is logarithmic.

# 🗁 Core Heap Operations

A Heap supports several important operations.

| Operation | Purpose | Complexity |
|---|---|---|
| Peek | Access the root element | O(1) |
| Insert | Add an element | O(log n) |
| Extract Root | Remove the root element | O(log n) |
| Sift Up | Restore ordering toward the root | O(log n) |
| Sift Down | Restore ordering toward the leaves | O(log n) |
| Build Heap | Construct a Heap from an array | O(n) |
| Search | Find an arbitrary element | O(n) |

The exact behavior of root extraction depends on the Heap type.

For a Min-Heap, extraction removes the minimum element. For a Max-Heap, it removes the maximum element.

# 🗁 Sift Up Concept

Sift Up restores the Heap Property by moving an element toward the root.

It is commonly used after inserting a new element.

For a Min-Heap:

1. Insert the new element at the end of the array.
2. Calculate its parent index.
3. Compare the element with its parent.
4. Swap them if the child is smaller.
5. Repeat until the Heap Property is satisfied or the element reaches the root.

Example:

```mermaid
flowchart TD
    A["Before: 5"] --> B["Insert 3 as child"]
    B --> C["Compare 3 with 5"]
    C --> D["Swap"]
    D --> E["After: 3 is the parent"]
```

The detailed implementation will be covered in the Heap insertion and implementation documents.

# 🗁 Sift Down Concept

Sift Down restores the Heap Property by moving an element toward the leaves.

It is commonly used after removing the root.

For a Min-Heap:

1. Remove the root element.
2. Move the final array element to the root.
3. Compare it with its existing children.
4. Swap it with the smaller child if necessary.
5. Repeat until the Heap Property is restored.

Example:

```mermaid
flowchart TD
    A["Replacement at root"] --> B["Compare with children"]
    B --> C["Select smaller child"]
    C --> D["Swap if parent is larger"]
    D --> E["Continue downward"]
```

# 🗁 Heap Search

A Heap does not support efficient arbitrary-value searching.

For example, finding a particular value in a Min-Heap may require checking multiple nodes.

```typescript
function contains(
  heap: number[],
  target: number
): boolean {
  for (const value of heap) {
    if (value === target) {
      return true;
    }
  }

  return false;
}

const heap = [2, 5, 8, 10, 12, 15, 20];

console.log(contains(heap, 12)); // true
console.log(contains(heap, 30)); // false
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

The Heap Property can sometimes help prune a search. For example, in a Min-Heap, if a node is greater than the target, none of its descendants can equal that smaller target. However, arbitrary search still has O(n) worst-case complexity.

# 🗁 Heap Complexity Analysis

For a binary Heap containing `n` elements:

| Operation | Time Complexity | Explanation |
|---|---|---|
| Peek | O(1) | Root is stored at index 0 |
| Insert | O(log n) | May move from leaf to root |
| Extract Root | O(log n) | May move from root to leaf |
| Sift Up | O(log n) | Traverses at most the Heap height |
| Sift Down | O(log n) | Traverses at most the Heap height |
| Build Heap | O(n) | Bottom-up construction |
| Search | O(n) | May inspect every element |

The Heap requires O(n) space to store its elements.

# 🗁 Common Heap Mistakes

* Assuming a Heap is a fully sorted array.
* Confusing a complete binary tree with a full binary tree.
* Using one-based index formulas with zero-based arrays.
* Forgetting that the root has no parent.
* Accessing child indices without checking array boundaries.
* Assuming every node has two children.
* Assuming arbitrary search is O(log n).
* Applying Min-Heap comparisons to a Max-Heap.
* Forgetting to restore the Heap Property after modifying the root.

# 🗁 Best Practices

* Use zero-based array indexing consistently.
* Encapsulate parent and child index calculations.
* Validate array boundaries before accessing children.
* Keep Min-Heap and Max-Heap comparison logic consistent.
* Understand the difference between the Shape Property and Heap Property.
* Use Sift Up after insertion.
* Use Sift Down after root replacement.
* Test empty, single-element, and duplicate-element cases.
* Consider the complete binary tree height when analyzing performance.

# 🗁 Summary

Heap Fundamentals establish the structural and ordering rules behind binary Heaps.

The most important concepts are:

* A Heap is a complete binary tree.
* The Heap Property controls parent-child ordering.
* Min-Heaps expose the minimum element at the root.
* Max-Heaps expose the maximum element at the root.
* Binary Heaps are efficiently represented using arrays.
* Parent and child indices can be calculated mathematically.
* Heap height is O(log n).
* Insertion and root extraction require O(log n) time.
* Arbitrary search requires O(n) time in the worst case.

The next document explores **Min-Heap**, including its ordering rules, insertion, extraction, and practical operations.
