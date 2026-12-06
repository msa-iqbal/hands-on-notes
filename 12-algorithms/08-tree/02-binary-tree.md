# Binary Tree

A **binary tree** is a hierarchical data structure in which each node has at most two children, commonly called the **left child** and **right child**.

Binary trees are fundamental to many computer science concepts, including binary search trees, heaps, expression trees, decision trees, and hierarchical data processing.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What a binary tree is and how its nodes are connected.
* The structure and properties of binary trees.
* Different types of binary trees.
* How to represent binary trees using arrays and linked nodes.
* How to construct and modify binary trees.
* The time and space complexity of common operations.
* Where binary trees are used in real-world applications.

# 🗁 Binary Tree Fundamentals

A binary tree consists of nodes connected through parent-child relationships.

Each node can have:

* No children.
* Only a left child.
* Only a right child.
* Both left and right children.

A binary tree does not require its nodes to follow any particular ordering rule.

For example:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
    C --> F["60"]
```

In this example:

* `10` is the root node.
* `20` and `30` are children of `10`.
* `10` is the parent of `20` and `30`.
* `40`, `50`, and `60` are leaf nodes.
* `20` and `30` are siblings.

# 🗁 Binary Tree vs Binary Search Tree

A binary tree and a binary search tree (BST) are related but different concepts.

| Feature | Binary Tree | Binary Search Tree |
|---|---|---|
| Children per node | At most two | At most two |
| Ordering rule | No required ordering | Ordered by key values |
| Searching | Generally O(n) | O(h) |
| Insertion | Depends on the construction strategy | Follows ordering rules |
| Main purpose | General hierarchical structure | Efficient ordered searching |

A binary tree only defines the maximum number of children per node. A binary search tree additionally imposes an ordering rule.

For a conventional BST with unique keys:

* Values in the left subtree are smaller than the node's value.
* Values in the right subtree are greater than the node's value.

# 🗁 Binary Tree Node Structure

A node stores three important pieces of information:

* **Value:** The data stored in the node.
* **Left reference:** A reference to the left child.
* **Right reference:** A reference to the right child.

A generic TypeScript implementation:

```typescript
class BinaryTreeNode<T> {
  value: T;
  left: BinaryTreeNode<T> | null;
  right: BinaryTreeNode<T> | null;

  constructor(value: T) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}
```

Creating a few nodes:

```typescript
const root = new BinaryTreeNode<number>(10);

root.left = new BinaryTreeNode<number>(20);
root.right = new BinaryTreeNode<number>(30);

root.left.left = new BinaryTreeNode<number>(40);
root.left.right = new BinaryTreeNode<number>(50);
```

The resulting structure:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
```

Each node maintains independent references to its children. A missing child is represented by `null`.

# 🗁 Important Binary Tree Terminology

| Term | Description |
|---|---|
| Root | The topmost node |
| Parent | A node that has one or more children |
| Child | A node directly connected below another node |
| Sibling | Nodes that share the same parent |
| Leaf | A node with no children |
| Internal node | A node with at least one child |
| Edge | A connection between two nodes |
| Subtree | A node and all its descendants |
| Ancestor | Any node on the path from the root to a given node |
| Descendant | Any node contained within a node's subtree |
| Depth | Number of edges from the root to a node |
| Height | Number of edges on the longest downward path from a node to a leaf |
| Level | Commonly defined as depth plus one |

For consistency, this document measures height in edges:

* An empty tree has height `-1`.
* A leaf node has height `0`.
* A tree with one edge from root to leaf has height `1`.

# 🗁 Types of Binary Trees

Binary trees can be classified according to their structural properties.

# 🗁 Full Binary Tree

A **full binary tree** is a binary tree in which every node has either zero or exactly two children.

A node cannot have only one child.

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
    C --> F["60"]
    C --> G["70"]
```

A full binary tree with:

* \(n_0\) leaf nodes.
* \(n_2\) nodes having two children.

Always satisfies:

\[
n_0 = n_2 + 1
\]

This property is useful when analyzing the structure of full binary trees.

# 🗁 Complete Binary Tree

A **complete binary tree** has all levels completely filled except possibly the last level.

The last level must be filled from left to right without gaps.

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
    C --> F["60"]
```

The following structure is not complete because the last level contains a gap before a later node:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    C --> E["50"]
```

Complete binary trees are particularly important in heap implementations.

# 🗁 Perfect Binary Tree

A **perfect binary tree** is a binary tree in which:

* Every internal node has exactly two children.
* All leaf nodes exist at the same depth.

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
    C --> F["60"]
    C --> G["70"]
```

For a perfect binary tree with height \(h\), measured in edges:

Total number of nodes:

\[
N = 2^{h+1} - 1
\]

Number of leaf nodes:

\[
L = 2^h
\]

Number of internal nodes:

\[
I = 2^h - 1
\]

For example, a perfect binary tree with height `2` contains:

* 7 total nodes.
* 4 leaf nodes.
* 3 internal nodes.

# 🗁 Balanced Binary Tree

A **balanced binary tree** maintains a controlled difference between the heights of its left and right subtrees.

The exact balance condition depends on the tree implementation.

For example, AVL trees require the height difference between the left and right subtrees of every node to be at most one.

A balanced tree generally maintains a height of:

\[
O(\log n)
\]

This helps prevent operations from degrading into linear-time behavior in data structures that rely on tree height.

```mermaid
flowchart TD
    A["40"] --> B["20"]
    A --> C["60"]
    B --> D["10"]
    B --> E["30"]
    C --> F["50"]
    C --> G["70"]
```

# 🗁 Skewed Binary Tree

A **skewed binary tree** is a binary tree in which every internal node has only one child.

There are two common forms.

**Left-skewed binary tree:**

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

**Right-skewed binary tree:**

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

In a skewed tree containing \(n\) nodes, the height can reach:

\[
h = n - 1
\]

This can cause operations that depend on tree height to degrade to O(n).

# 🗁 Important Binary Tree Properties

Assuming the root is at depth zero:

**Maximum nodes at a given depth:**

\[
N_d = 2^d
\]

**Maximum nodes in a binary tree of height h:**

\[
N_{\max} = 2^{h+1} - 1
\]

**Minimum nodes required for a binary tree of height h:**

\[
N_{\min} = h + 1
\]

This minimum occurs in a completely skewed tree.

**Maximum height for a binary tree containing n nodes:**

\[
h_{\max} = n - 1
\]

**Minimum possible height for n nodes:**

\[
h_{\min} = \lceil \log_2(n+1) \rceil - 1
\]

These properties help determine the structural limits of binary trees.

# 🗁 Binary Tree Representation

Binary trees can be represented using different storage strategies.

The two common approaches are:

* Array representation.
* Linked-node representation.

# 🗁 Array Representation

An array can store the nodes of a complete binary tree using predictable index relationships.

For a zero-based array:

| Relationship | Index formula |
|---|---|
| Current node | `i` |
| Left child | `2 * i + 1` |
| Right child | `2 * i + 2` |
| Parent | `Math.floor((i - 1) / 2)` |

The parent formula applies when `i > 0`.

Example:

```typescript
const tree = [10, 20, 30, 40, 50, 60, 70];
```

Its structure:

```mermaid
flowchart TD
    A["Index 0: 10"] --> B["Index 1: 20"]
    A --> C["Index 2: 30"]
    B --> D["Index 3: 40"]
    B --> E["Index 4: 50"]
    C --> F["Index 5: 60"]
    C --> G["Index 6: 70"]
```

A helper function can calculate child indices:

```typescript
function getLeftChildIndex(index: number): number {
  return 2 * index + 1;
}

function getRightChildIndex(index: number): number {
  return 2 * index + 2;
}

function getParentIndex(index: number): number {
  if (index <= 0) {
    throw new Error("The root has no parent.");
  }

  return Math.floor((index - 1) / 2);
}

console.log(getLeftChildIndex(0));  // 1
console.log(getRightChildIndex(0)); // 2
console.log(getParentIndex(4));     // 1
```

**Advantages:**

* Simple index-based access.
* No explicit child references.
* Efficient memory layout for complete trees.
* Useful for heaps.

**Disadvantages:**

* Can waste memory when the tree is sparse.
* Inserting arbitrary nodes is less convenient.
* Maintaining a non-complete tree requires a representation for missing positions.

# 🗁 Linked-Node Representation

Linked representation stores each node as an object with references to its left and right children.

```typescript
class BinaryTreeNode<T> {
  constructor(
    public value: T,
    public left: BinaryTreeNode<T> | null = null,
    public right: BinaryTreeNode<T> | null = null
  ) {}
}
```

Building a tree:

```typescript
const root = new BinaryTreeNode(10);

root.left = new BinaryTreeNode(20);
root.right = new BinaryTreeNode(30);

root.left.left = new BinaryTreeNode(40);
root.left.right = new BinaryTreeNode(50);
```

**Advantages:**

* Supports arbitrary tree shapes.
* Missing children require only `null` references.
* Convenient for dynamic insertion and deletion.
* Naturally models hierarchical relationships.

**Disadvantages:**

* Each node requires object and reference storage.
* Nodes are not necessarily stored contiguously.
* Accessing a node requires following references.

# 🗁 Constructing a Binary Tree

A binary tree can be constructed manually by connecting nodes.

```typescript
class BinaryTree<T> {
  root: BinaryTreeNode<T> | null = null;
}

const tree = new BinaryTree<number>();

tree.root = new BinaryTreeNode(10);

tree.root.left = new BinaryTreeNode(20);
tree.root.right = new BinaryTreeNode(30);

tree.root.left.left = new BinaryTreeNode(40);
tree.root.left.right = new BinaryTreeNode(50);
```

This approach gives direct control over the structure.

For larger trees, construction is commonly performed from structured input, such as an array, a serialized representation, or application-specific data.

# 🗁 Constructing a Complete Binary Tree from an Array

For a level-order array representation, each element's children can be found using the index formulas.

```typescript
function buildCompleteBinaryTree<T>(
  values: T[]
): BinaryTreeNode<T> | null {
  if (values.length === 0) {
    return null;
  }

  const nodes = values.map(
    value => new BinaryTreeNode(value)
  );

  for (let i = 0; i < nodes.length; i++) {
    const leftIndex = 2 * i + 1;
    const rightIndex = 2 * i + 2;

    if (leftIndex < nodes.length) {
      nodes[i].left = nodes[leftIndex];
    }

    if (rightIndex < nodes.length) {
      nodes[i].right = nodes[rightIndex];
    }
  }

  return nodes[0];
}

const root = buildCompleteBinaryTree([
  10, 20, 30, 40, 50, 60, 70
]);
```

This implementation assumes that the array represents a complete tree without missing positions.

**Complexity:**

* Time: O(n), because every node is initialized and connected once.
* Space: O(n), because a node object is created for every array element.

# 🗁 Searching in a Binary Tree

Unlike a binary search tree, an ordinary binary tree has no ordering guarantee.

Therefore, searching for an arbitrary value may require examining every node.

A recursive search implementation:

```typescript
function contains<T>(
  root: BinaryTreeNode<T> | null,
  target: T
): boolean {
  if (root === null) {
    return false;
  }

  if (root.value === target) {
    return true;
  }

  return (
    contains(root.left, target) ||
    contains(root.right, target)
  );
}
```

Example:

```typescript
const treeRoot = new BinaryTreeNode(10);

treeRoot.left = new BinaryTreeNode(20);
treeRoot.right = new BinaryTreeNode(30);

treeRoot.left.left = new BinaryTreeNode(40);

console.log(contains(treeRoot, 40)); // true
console.log(contains(treeRoot, 99)); // false
```

**Complexity:**

* Best case: O(1), when the root contains the target.
* Worst case: O(n), when the target is absent or found last.
* Auxiliary space: O(h), due to recursive calls, where h is the tree height.

# 🗁 Insertion in a Binary Tree

Insertion depends on the required tree structure.

For a complete binary tree, a common strategy is to insert a new node at the first available position in level order.

The following implementation uses a queue to find that position:

```typescript
function insertComplete<T>(
  root: BinaryTreeNode<T> | null,
  value: T
): BinaryTreeNode<T> {
  const newNode = new BinaryTreeNode(value);

  if (root === null) {
    return newNode;
  }

  const queue: BinaryTreeNode<T>[] = [root];
  let front = 0;

  while (front < queue.length) {
    const current = queue[front++];

    if (current.left === null) {
      current.left = newNode;
      return root;
    }

    queue.push(current.left);

    if (current.right === null) {
      current.right = newNode;
      return root;
    }

    queue.push(current.right);
  }

  return root;
}
```

Example:

```typescript
let root = new BinaryTreeNode(10);

root = insertComplete(root, 20);
root = insertComplete(root, 30);
root = insertComplete(root, 40);
root = insertComplete(root, 50);
```

The resulting structure is:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
```

**Complexity:**

* Time: O(n) in the worst case when locating the first available position.
* Auxiliary space: O(n) for the queue.

If the insertion position is already known, attaching a new node requires O(1) pointer operations.

# 🗁 Deletion in a Binary Tree

Deletion in an ordinary binary tree does not follow the same ordering rules as BST deletion.

One common strategy for deleting a value while preserving a complete-tree shape is:

1. Find the target node.
2. Find the deepest and rightmost node.
3. Replace the target's value with the deepest node's value.
4. Remove the deepest and rightmost node.

This approach is commonly used with complete binary trees represented through level-order storage.

The exact deletion strategy depends on the application's structural requirements. It should not be confused with BST deletion, which preserves a search-ordering invariant.

# 🗁 Binary Tree Height Calculation

Height is the number of edges along the longest downward path from a node to a leaf.

Using the convention that an empty tree has height `-1`:

```typescript
function getHeight<T>(
  root: BinaryTreeNode<T> | null
): number {
  if (root === null) {
    return -1;
  }

  const leftHeight = getHeight(root.left);
  const rightHeight = getHeight(root.right);

  return 1 + Math.max(leftHeight, rightHeight);
}
```

Example:

```typescript
const root = new BinaryTreeNode(10);

root.left = new BinaryTreeNode(20);
root.right = new BinaryTreeNode(30);

root.left.left = new BinaryTreeNode(40);

console.log(getHeight(root)); // 2
```

**Complexity:**

* Time: O(n), because every node is visited once.
* Auxiliary space: O(h), because of the recursive call stack.

# 🗁 Common Binary Tree Operations and Complexity

Let:

* `n` represent the number of nodes.
* `h` represent the height of the tree.

| Operation | Time Complexity | Explanation |
|---|---|---|
| Access root | O(1) | Root reference is directly available |
| Access known child | O(1) | Follow a stored reference |
| Search by value | O(n) | No ordering guarantee |
| Calculate height | O(n) | Every node may need to be examined |
| Count nodes | O(n) | Every node must be counted |
| Insert at known position | O(1) | Update a child reference |
| Insert at first available position | O(n) | May require a level-order search |
| Delete by value | O(n) | Locating the target may require searching |

The recursive space complexity of operations that traverse the tree is generally O(h).

For a balanced tree, height is O(log n). For a skewed tree, height can be O(n).

# 🗁 Binary Tree Applications

Binary trees are used in many areas of software engineering and computer science.

**Expression Trees**

Represent arithmetic and logical expressions as hierarchical structures.

For example, the expression `(a + b) * c` can be represented as:

```mermaid
flowchart TD
    A["*"] --> B["+"]
    A --> C["c"]
    B --> D["a"]
    B --> E["b"]
```

**Decision Trees**

Represent decisions and possible outcomes.

```mermaid
flowchart TD
    A{"Is user authenticated?"}
    A -->|Yes| B{"Has permission?"}
    A -->|No| C["Request login"]
    B -->|Yes| D["Allow access"]
    B -->|No| E["Access denied"]
```

**Binary Search Trees**

Support ordered data storage and searching by maintaining a key-ordering invariant.

**Heaps**

Use complete binary tree structures to implement priority queues efficiently.

**Syntax Trees**

Compilers and interpreters use tree structures to represent expressions and program constructs.

**Hierarchical Data**

Binary trees can model structures where each entity has at most two subordinate relationships.

# 🗁 Common Mistakes

* Assuming every binary tree is a binary search tree.
* Assuming every binary tree is balanced.
* Confusing full, complete, and perfect binary trees.
* Using O(log n) as the search complexity for an arbitrary binary tree.
* Forgetting that a node may have only one child.
* Using array indexing formulas without accounting for zero-based indexing.
* Ignoring recursive call-stack space.
* Mixing height measured in edges with height measured in nodes.

# 🗁 Best Practices

* Use linked nodes when the tree structure changes dynamically.
* Use arrays for complete binary trees when index-based storage is beneficial.
* Define the height convention consistently.
* Choose an appropriate tree structure based on the application's requirements.
* Avoid assuming that a binary tree provides ordered searching.
* Consider recursion depth when working with potentially skewed trees.
* Use balanced tree structures when predictable height is important.

# 🗁 Summary

A binary tree is a hierarchical structure in which each node has at most two children.

Its main characteristics include:

* A root node and parent-child relationships.
* Left and right child references.
* Different structural forms, including full, complete, perfect, balanced, and skewed trees.
* Array-based and linked-node representations.
* General searching with O(n) worst-case time complexity.
* Height-dependent performance for many operations.

Binary trees provide the foundation for more specialized structures, including binary search trees, AVL trees, heaps, and other advanced tree-based algorithms.

The next document explores how to visit and process binary tree nodes systematically using different traversal techniques.
