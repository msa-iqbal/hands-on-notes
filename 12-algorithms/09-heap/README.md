# Heap

A **Heap** is a specialized tree-based data structure that satisfies a specific ordering property called the **Heap Property**.

A Heap is commonly implemented using an array and is typically represented as a complete binary tree.

Heaps are primarily used when an application needs efficient access to the minimum or maximum element.

Common applications include:

* Priority queues.
* Task scheduling.
* CPU process scheduling.
* Heap Sort.
* Graph algorithms such as Dijkstra's algorithm and Prim's algorithm.
* Finding the smallest or largest K elements.
* Event-driven simulation.
* Median maintenance.

# 🗁 Learning Objectives

By the end of this section, you should understand:

* What a Heap is and how it works.
* The difference between Min-Heaps and Max-Heaps.
* How complete binary trees are represented using arrays.
* How insertion and deletion maintain the Heap Property.
* How to implement heaps in TypeScript.
* How heaps support priority queues.
* How Heap Sort works.
* How to solve common heap-based problems.
* How to analyze heap time and space complexity.

# 🗁 Heap Fundamentals

A Heap is a complete binary tree that follows an ordering rule between parent and child nodes.

There are two primary types:

* **Min-Heap:** Every parent is smaller than or equal to its children.
* **Max-Heap:** Every parent is greater than or equal to its children.

A Min-Heap keeps the smallest element at the root.

A Max-Heap keeps the largest element at the root.

Example Min-Heap:

```mermaid
flowchart TD
    A["2"] --> B["5"]
    A --> C["8"]
    B --> D["10"]
    B --> E["12"]
    C --> F["15"]
    C --> G["20"]
```

Example Max-Heap:

```mermaid
flowchart TD
    A["20"] --> B["15"]
    A --> C["12"]
    B --> D["10"]
    B --> E["8"]
    C --> F["5"]
    C --> G["2"]
```

# 🗁 Heap Properties

A conventional binary Heap has two important properties.

**Shape Property**

A Heap is a complete binary tree.

This means:

* Every level except possibly the last is completely filled.
* Nodes in the last level are filled from left to right.
* There are no gaps before the final occupied node.

**Heap Property**

The parent-child relationship must satisfy the selected ordering rule.

For a Min-Heap:

\[
parent \leq child
\]

For a Max-Heap:

\[
parent \geq child
\]

The Heap Property does not guarantee that the entire tree is sorted.

For example, in a Min-Heap, a left child may be greater than a right child as long as both are greater than or equal to their parent.

# 🗁 Heap Representation

A binary Heap is commonly stored in a zero-based array.

Consider:

```typescript
const heap = [2, 5, 8, 10, 12, 15, 20];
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

For a node at index `i`, the child and parent indices are:

| Relationship | Formula |
|---|---|
| Parent | `Math.floor((i - 1) / 2)` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |

For example, if the current node is at index `1`:

```typescript
const parent = Math.floor((1 - 1) / 2);
// 0

const leftChild = 2 * 1 + 1;
// 3

const rightChild = 2 * 1 + 2;
// 4
```

These formulas allow tree navigation without storing explicit child references.

# 🗁 Complete Binary Tree

A complete binary tree is essential for the standard array-based Heap implementation.

Unlike a general binary tree, a complete binary tree has a predictable structure.

For seven nodes:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
    C --> G["7"]
```

For six nodes:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
```

The final level is filled from left to right.

This property keeps the tree height logarithmic:

\[
h = O(\log n)
\]

# 🗁 Heap Height

For a complete binary tree containing `n` nodes, the height is logarithmic.

The maximum height is:

\[
h = \lfloor \log_2(n) \rfloor
\]

when height is measured in edges for a nonempty Heap.

For example:

| Nodes | Maximum Height |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 1 |
| 4 | 2 |
| 7 | 2 |
| 8 | 3 |
| 15 | 3 |
| 16 | 4 |

This logarithmic height is why insertion and root removal can be performed efficiently.

# 🗁 Heap Operations Overview

The main Heap operations include:

| Operation | Description | Time Complexity |
|---|---|---|
| Peek | Read the root element | O(1) |
| Insert | Add an element | O(log n) |
| Extract | Remove the root | O(log n) |
| Build Heap | Construct a Heap from an array | O(n) |
| Search | Find an arbitrary value | O(n) |
| Heapify | Restore Heap Property | O(log n) |

The exact comparison direction depends on whether the implementation is a Min-Heap or Max-Heap.

# 🗁 Min-Heap and Max-Heap Comparison

| Feature | Min-Heap | Max-Heap |
|---|---|---|
| Root | Minimum element | Maximum element |
| Parent relationship | Parent ≤ children | Parent ≥ children |
| Primary use | Minimum-priority retrieval | Maximum-priority retrieval |
| Extraction | Remove minimum | Remove maximum |
| Common application | Dijkstra's algorithm | Largest K elements |

Both structures use the same general implementation strategy.

Only their comparison rules differ.

# 🗁 Heap vs Binary Search Tree

A Heap and a Binary Search Tree are both tree-based data structures, but they solve different problems.

| Feature | Heap | Binary Search Tree |
|---|---|---|
| Structure | Complete binary tree | No required completeness |
| Ordering | Parent-child relationship | Left-root-right ordering |
| Minimum or maximum | O(1) at the appropriate root | O(h) |
| Search arbitrary value | O(n) | O(h) |
| Insert | O(log n) | O(h) |
| Remove root or extremum | O(log n) | O(h) |
| Sorted traversal | Not directly supported | Inorder traversal |

A Heap is ideal when repeatedly retrieving the highest-priority element.

A BST is more suitable when searching for arbitrary values and maintaining ordered data.

# 🗁 When to Use a Heap

Use a Heap when:

* You repeatedly need the smallest or largest element.
* You need an efficient priority queue.
* You must process tasks according to priority.
* You need to find the top K elements.
* You are implementing Heap Sort.
* You need an efficient next-event selection mechanism.

Avoid choosing a Heap when frequent arbitrary searches or complete sorted traversal are the main requirements.

# 🗁 Heap Implementation Strategy

A standard array-based Heap maintains a dynamic array and uses two primary adjustment operations:

**Sift Up**

Moves a newly inserted element toward the root while the Heap Property is violated.

**Sift Down**

Moves a replacement root toward the leaves until the Heap Property is restored.

These operations form the foundation of insertion, extraction, and heap construction.

# 🗁 TypeScript Implementation Preview

A Min-Heap can be represented using:

```typescript
class MinHeap {
  private heap: number[] = [];

  get size(): number {
    return this.heap.length;
  }

  peek(): number | undefined {
    return this.heap[0];
  }
}
```

The complete implementation will be developed in the upcoming documents.

# 🗁 Common Heap Applications

**Priority Queue**

Processes elements according to their priority rather than insertion order.

**Task Scheduling**

Selects the next task with the highest scheduling priority.

**Dijkstra's Algorithm**

Uses a Min-Heap to efficiently select the vertex with the smallest tentative distance.

**Prim's Algorithm**

Uses a priority queue to select the next minimum-weight edge candidate.

**Top K Elements**

Maintains a Heap to identify the largest or smallest K elements without sorting the entire collection.

**Heap Sort**

Uses Heap operations to sort elements in O(n log n) time.

**Median Maintenance**

Uses two heaps to maintain the lower and upper halves of a dynamic dataset.

# 🗁 Common Mistakes

* Assuming a Heap is completely sorted.
* Confusing Min-Heap and Max-Heap ordering.
* Using incorrect parent or child index formulas.
* Forgetting to restore the Heap Property after insertion.
* Forgetting to restore the Heap Property after extraction.
* Assuming arbitrary search takes O(log n).
* Building a Heap through repeated insertion when linear-time heap construction is available.
* Confusing a complete binary tree with a full or perfect binary tree.
* Using the wrong Heap type for a priority-based algorithm.

# 🗁 Best Practices

* Use array-based storage for conventional binary Heaps.
* Keep parent and child index calculations consistent.
* Separate comparison logic from structural operations when implementing generic Heaps.
* Use `siftUp` after insertion.
* Use `siftDown` after root replacement.
* Prefer bottom-up heap construction for large initial arrays.
* Use a Min-Heap or Max-Heap according to the required priority.
* Validate empty-Heap behavior.
* Test duplicate values and negative values.
* Analyze complexity using the logarithmic height of the complete binary tree.

# 🗁 Summary

A Heap is a complete binary tree that maintains a parent-child ordering property.

Its key characteristics are:

* Min-Heap and Max-Heap variants.
* Complete binary tree structure.
* Efficient array-based representation.
* O(1) root access.
* O(log n) insertion and extraction.
* O(n) bottom-up construction.

Heaps are especially useful for priority queues, scheduling, graph algorithms, top K problems, and Heap Sort.

The next document explores **Heap Fundamentals** in greater depth, including the Heap Property, complete binary tree structure, indexing, and core operations.
