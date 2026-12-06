# Tree Fundamentals

Tree fundamentals provide the foundation for understanding hierarchical data structures and tree-based algorithms.

A tree organizes data through nodes and edges, allowing information to be represented in parent-child relationships. Unlike linear data structures, trees can branch into multiple paths, making them suitable for representing hierarchical relationships and solving problems involving structured data.

Understanding tree properties, terminology, representations, and complexity is essential before implementing binary trees, binary search trees, balanced trees, and advanced tree structures.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* The formal definition of a tree.
* Tree nodes, edges, and relationships.
* Rooted and unrooted trees.
* Parent-child relationships.
* Depth, height, level, and degree.
* Tree properties and mathematical relationships.
* Different tree representations.
* Tree construction using TypeScript.
* Tree complexity and practical applications.

# 🗁 Formal Definition of a Tree

A tree is a connected, acyclic graph.

In graph terminology, a tree can be represented as:

\[
T = (V, E)
\]

Where:

* \(V\) is the set of vertices or nodes.
* \(E\) is the set of edges connecting the nodes.

A tree with \(n\) vertices contains exactly:

\[
|E| = |V| - 1
\]

This property is fundamental to tree structures.

For example:

```mermaid
flowchart TD
    A["A"] --- B["B"]
    A --- C["C"]
    B --- D["D"]
    B --- E["E"]
```

The example contains:

* Five nodes.
* Four edges.
* No cycles.
* One connected component.

Therefore, it is a tree.

### 🖆 Why Trees Have No Cycles

A cycle is a path that starts and ends at the same vertex without repeating intermediate vertices.

A tree cannot contain a cycle because every pair of nodes must have exactly one simple path between them.

If a cycle existed, at least two different paths would connect some nodes.

### 🖆 Connected Structure

A graph is connected if every vertex can be reached from every other vertex.

In a tree, every node is reachable from every other node.

When a root is selected, every node is reachable by following child relationships from that root.

# 🗁 Rooted and Unrooted Trees

Trees can be understood as rooted or unrooted structures.

### 🖆 Unrooted Tree

An unrooted tree has no designated root.

Its structure consists only of nodes and edges.

```mermaid
graph TD
    A --- B
    A --- C
    B --- D
    C --- E
```

Unrooted trees are commonly used in graph theory and network modeling.

### 🖆 Rooted Tree

A rooted tree has one designated node called the root.

The root establishes a hierarchy and defines parent-child relationships.

```mermaid
flowchart TD
    A["Root"] --> B["Child"]
    A --> C["Child"]
    B --> D["Leaf"]
    B --> E["Leaf"]
    C --> F["Leaf"]
```

Most programming-oriented tree structures use a rooted representation.

Examples include:

* File system hierarchies.
* Binary search trees.
* DOM trees.
* Organization charts.

# 🗁 Tree Nodes and Relationships

A node represents an individual element in a tree.

A node may store a value and references to other nodes.

### 🖆 Node Structure

A general tree node may contain:

```typescript
interface TreeNode<T> {
  value: T;
  children: TreeNode<T>[];
}
```

For example:

```typescript
const root: TreeNode<string> = {
  value: "Root",
  children: [
    {
      value: "A",
      children: []
    },
    {
      value: "B",
      children: []
    }
  ]
};
```

This structure represents a root with two children.

### 🖆 Parent Relationship

A parent is the node directly above another node.

A node may have multiple children, but in a rooted tree, every non-root node has exactly one parent.

### 🖆 Child Relationship

A child is a node directly connected below its parent.

### 🖆 Sibling Relationship

Two or more nodes are siblings when they share the same parent.

```mermaid
flowchart TD
    A["Parent"] --> B["Child A"]
    A --> C["Child B"]
    A --> D["Child C"]
```

### 🖆 Ancestor Relationship

An ancestor is any node on the path from the root to a given node, excluding that node.

For example:

```mermaid
flowchart TD
    A["A"] --> B["B"]
    B --> C["C"]
    C --> D["D"]
```

For node D:

* A is an ancestor.
* B is an ancestor.
* C is an ancestor.

### 🖆 Descendant Relationship

A descendant is any node below another node.

In the previous example, D is a descendant of A, B, and C.

### 🖆 Subtree Relationship

A subtree consists of a node and all its descendants.

```mermaid
flowchart TD
    A["Root"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
    C --> F["F"]
    C --> G["G"]

    style B fill:#dbeafe,stroke:#2563eb
    style D fill:#dbeafe,stroke:#2563eb
    style E fill:#dbeafe,stroke:#2563eb
```

The highlighted subtree contains B, D, and E.

# 🗁 Tree Measurements

Tree measurements describe the position and structural properties of nodes.

### 🖆 Depth

The depth of a node is the number of edges from the root to that node.

The root has depth zero.

Example:

```mermaid
flowchart TD
    A["A — Depth 0"] --> B["B — Depth 1"]
    A --> C["C — Depth 1"]
    B --> D["D — Depth 2"]
    B --> E["E — Depth 2"]
    D --> F["F — Depth 3"]
```

For node F:

\[
Depth(F) = 3
\]

### 🖆 Level

A common convention defines the level of a node as:

\[
Level(v) = Depth(v) + 1
\]

Under this convention:

* Root is at level 1.
* Its children are at level 2.
* Their children are at level 3.

Some implementations and textbooks use zero-based levels. The convention should always be stated.

### 🖆 Height of a Node

The height of a node is the number of edges on the longest downward path from that node to a leaf.

A leaf has height zero.

```mermaid
flowchart TD
    A["A — Height 3"] --> B["B — Height 2"]
    A --> C["C — Height 1"]
    B --> D["D — Height 1"]
    B --> E["E — Height 0"]
    D --> F["F — Height 0"]
    C --> G["G — Height 0"]
```

The height of A is three because its longest downward path is:

```text
A → B → D → F
```

### 🖆 Height of a Tree

The height of a non-empty rooted tree is the height of its root.

It is also the maximum depth of any node.

\[
Height(T) = \max_{v \in V} Depth(v)
\]

For an empty tree, implementations commonly define height as `-1` when height is measured in edges.

### 🖆 Degree of a Node

The degree of a node is the number of its children in a rooted tree.

Example:

```mermaid
flowchart TD
    A["A — Degree 3"] --> B["B"]
    A --> C["C"]
    A --> D["D"]
    B --> E["E"]
```

* Degree of A = 3.
* Degree of B = 1.
* Degree of C = 0.
* Degree of D = 0.
* Degree of E = 0.

### 🖆 Degree of a Tree

The degree of a rooted tree is the maximum number of children possessed by any node.

For the previous tree, the degree is three.

### 🖆 Width

The width of a tree is commonly defined as the maximum number of nodes at any single depth or level.

For example:

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    A --> D["D"]
    B --> E["E"]
    B --> F["F"]
    C --> G["G"]
```

The maximum number of nodes at one level is three.

Therefore:

\[
Width(T) = 3
\]

# 🗁 Fundamental Tree Properties

Tree structures have several important mathematical properties.

### 🖆 Number of Edges

A tree with `n` nodes has exactly:

\[
E = n - 1
\]

Example:

| Nodes | Edges |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 5 | 4 |
| 10 | 9 |
| 100 | 99 |

### 🖆 Unique Path Property

There is exactly one simple path between any two nodes in a tree.

This property makes tree navigation predictable.

### 🖆 Removing an Edge

Removing any edge from a tree disconnects it into exactly two connected components.

### 🖆 Adding an Edge

Adding an edge between two existing nodes in a tree creates exactly one cycle.

### 🖆 Minimum Number of Edges

A connected graph containing `n` vertices requires at least `n - 1` edges.

A connected graph with exactly `n - 1` edges is a tree.

### 🖆 Maximum Children

A general tree has no fixed maximum number of children per node.

Specific tree types impose additional restrictions.

For example:

* Binary tree: at most two children.
* Ternary tree: at most three children.
* Full binary tree: every node has either zero or two children.

# 🗁 Tree Types by Structure

Different tree types have different structural constraints.

### 🖆 General Tree

A general tree allows any number of children per node.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    A --> D["D"]
    A --> E["E"]
    B --> F["F"]
    B --> G["G"]
```

### 🖆 Binary Tree

A binary tree allows at most two children per node.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    C --> E["E"]
```

### 🖆 Full Binary Tree

A full binary tree is a binary tree in which every node has either:

* Zero children.
* Exactly two children.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
```

### 🖆 Complete Binary Tree

A complete binary tree has every level completely filled except possibly the last level.

The last level is filled from left to right without gaps.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
    C --> F["F"]
```

### 🖆 Perfect Binary Tree

A perfect binary tree has:

* Every internal node with exactly two children.
* Every leaf at the same depth.

For a perfect binary tree of height `h`, measured in edges:

\[
Nodes = 2^{h+1} - 1
\]

The number of leaf nodes is:

\[
Leaves = 2^h
\]

### 🖆 Balanced Binary Tree

A balanced binary tree maintains a height that grows logarithmically with its number of nodes.

The exact balancing condition depends on the tree type.

AVL and red-black trees are examples of self-balancing binary search trees.

### 🖆 Degenerate Tree

A degenerate tree has every internal node with only one child.

```mermaid
flowchart TD
    A["A"] --> B["B"]
    B --> C["C"]
    C --> D["D"]
    D --> E["E"]
```

Its structure resembles a linked list.

For `n` nodes, its height is `n - 1`.

# 🗁 Tree Representation Methods

Trees can be represented using different data structures.

The choice depends on the tree's structure and the operations required.

### 🖆 Linked Node Representation

Each node stores its value and references to its children.

For a binary tree:

```typescript
class BinaryTreeNode<T> {
  value: T;
  left: BinaryTreeNode<T> | null;
  right: BinaryTreeNode<T> | null;

  constructor(
    value: T,
    left: BinaryTreeNode<T> | null = null,
    right: BinaryTreeNode<T> | null = null
  ) {
    this.value = value;
    this.left = left;
    this.right = right;
  }
}
```

Advantages:

* Flexible structure.
* Efficient node insertion and removal when the relevant position is known.
* Suitable for dynamic trees.

Disadvantages:

* Additional memory for references.
* No direct indexed access.
* Pointer or reference management is required.

### 🖆 Array Representation

A complete binary tree can be stored in an array.

For a zero-based array index `i`:

\[
Left(i) = 2i + 1
\]

\[
Right(i) = 2i + 2
\]

\[
Parent(i) = \left\lfloor \frac{i-1}{2} \right\rfloor
\]

Example:

```text
Array:
[10, 20, 30, 40, 50, 60, 70]

Tree:

          10
        /    \
      20      30
     /  \    /  \
    40  50  60  70
```

Advantages:

* Compact representation for complete trees.
* Fast parent and child index calculations.
* No explicit node references.

Disadvantages:

* Can waste space for sparse trees.
* Inserting arbitrary nodes is less convenient.
* Maintaining shape constraints is important.

### 🖆 Parent Reference Representation

Each node can store a reference to its parent.

```typescript
class ParentNode<T> {
  value: T;
  parent: ParentNode<T> | null;
  children: ParentNode<T>[];

  constructor(
    value: T,
    parent: ParentNode<T> | null = null
  ) {
    this.value = value;
    this.parent = parent;
    this.children = [];
  }
}
```

This representation makes upward navigation efficient.

### 🖆 Adjacency List Representation

A tree can also be represented as an adjacency list.

```typescript
const tree = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["D", "E"]],
  ["C", ["F"]],
  ["D", []],
  ["E", []],
  ["F", []]
]);
```

This representation is useful for graph algorithms and tree-processing problems.

# 🗁 Implementing a General Tree in TypeScript

A general tree node can store any number of children.

### 🖆 Define a Generic Node

```typescript
class TreeNode<T> {
  value: T;
  children: TreeNode<T>[];

  constructor(value: T) {
    this.value = value;
    this.children = [];
  }

  addChild(child: TreeNode<T>): void {
    this.children.push(child);
  }

  removeChild(child: TreeNode<T>): boolean {
    const index = this.children.indexOf(child);

    if (index === -1) {
      return false;
    }

    this.children.splice(index, 1);

    return true;
  }
}
```

### 🖆 Construct a Tree

```typescript
const root = new TreeNode("CEO");

const engineering = new TreeNode("Engineering");
const sales = new TreeNode("Sales");

const frontend = new TreeNode("Frontend");
const backend = new TreeNode("Backend");

root.addChild(engineering);
root.addChild(sales);

engineering.addChild(frontend);
engineering.addChild(backend);
```

The resulting hierarchy:

```mermaid
flowchart TD
    A["CEO"] --> B["Engineering"]
    A --> C["Sales"]
    B --> D["Frontend"]
    B --> E["Backend"]
```

### 🖆 Find a Node

A depth-first search can locate a node by its value.

```typescript
function findNode<T>(
  root: TreeNode<T>,
  target: T
): TreeNode<T> | null {
  if (root.value === target) {
    return root;
  }

  for (const child of root.children) {
    const result = findNode(child, target);

    if (result !== null) {
      return result;
    }
  }

  return null;
}

const result = findNode(root, "Backend");

console.log(result?.value);
// Backend
```

Time complexity: O(n).

Auxiliary space: O(h), where `h` is the tree height, due to recursive calls.

### 🖆 Count Tree Nodes

```typescript
function countNodes<T>(
  root: TreeNode<T> | null
): number {
  if (root === null) {
    return 0;
  }

  let count = 1;

  for (const child of root.children) {
    count += countNodes(child);
  }

  return count;
}

console.log(countNodes(root));
// 5
```

Time complexity: O(n).

Auxiliary space: O(h).

### 🖆 Calculate Tree Height

This implementation measures height in edges and defines an empty tree's height as `-1`.

```typescript
function treeHeight<T>(
  root: TreeNode<T> | null
): number {
  if (root === null) {
    return -1;
  }

  let maximumChildHeight = -1;

  for (const child of root.children) {
    maximumChildHeight = Math.max(
      maximumChildHeight,
      treeHeight(child)
    );
  }

  return maximumChildHeight + 1;
}

console.log(treeHeight(root));
// 2
```

Time complexity: O(n).

Auxiliary space: O(h).

# 🗁 Tree Construction and Validation

Tree construction involves connecting nodes while preserving the required tree properties.

### 🖆 Building from Parent Information

Sometimes input describes each node through its parent.

Example:

```text
Node:   A  B  C  D  E
Parent: -1 A  A  B  B
```

The structure is:

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
```

### 🖆 Validating a Tree

For an undirected graph with `n` vertices, a graph is a tree if:

1. It is connected.
2. It contains exactly `n - 1` edges.

Alternatively, a connected graph without cycles is a tree.

For a rooted parent-child representation, validation must also consider whether there is exactly one root, whether every non-root node has one parent, and whether all nodes are reachable from that root.

# 🗁 Tree Complexity Analysis

Let:

* `n` represent the number of nodes.
* `h` represent tree height.
* `w` represent maximum tree width.

### 🖆 Common Operation Complexity

| Operation | Complexity |
|---|---:|
| Access Root | O(1) |
| Traverse All Nodes | O(n) |
| Search Unordered Tree | O(n) |
| Count Nodes | O(n) |
| Calculate Height | O(n) |
| Find Maximum Degree | O(n) |
| Find a Parent by Searching | O(n) |
| Find a Known Child Reference | O(1) |

The complexity of locating a parent depends on whether parent references are maintained.

### 🖆 Space Complexity

| Structure or Operation | Space |
|---|---:|
| Linked Tree Storage | O(n) |
| Array Representation | O(n) |
| Adjacency List | O(n) |
| Recursive DFS | O(h) |
| BFS Queue | O(w) |

A balanced tree generally has O(log n) height, while a degenerate tree may have O(n) height.

# 🗁 Common Mistakes

### 🖆 Confusing Depth and Height

Depth measures distance from the root.

Height measures the longest downward distance to a leaf.

### 🖆 Assuming Every Tree Is Binary

A general tree can have any number of children.

A binary tree specifically allows at most two children per node.

### 🖆 Confusing Full and Complete Binary Trees

A full binary tree requires every node to have either zero or two children.

A complete binary tree requires levels to be filled from top to bottom and the final level from left to right.

These are different structural properties.

### 🖆 Ignoring Empty Trees

An empty tree must be considered when implementing search, traversal, height, and counting algorithms.

### 🖆 Creating Cycles Accidentally

A tree implementation should not connect a node back to one of its ancestors.

Such a connection creates a cycle and invalidates the tree structure.

### 🖆 Ignoring Recursive Stack Limits

A highly unbalanced tree can produce deep recursive calls.

For very large or potentially degenerate trees, iterative traversal may be more appropriate.

# 🗁 Practical Applications

### 🖆 File System Hierarchies

Directories contain files and subdirectories, naturally forming a tree.

### 🖆 HTML DOM

HTML elements are represented as nested nodes.

### 🖆 Abstract Syntax Trees

Compilers represent expressions and statements using hierarchical syntax structures.

### 🖆 Organization Charts

Managers and employees form parent-child relationships.

### 🖆 Database Indexes

Tree-based indexes organize keys to support efficient retrieval.

### 🖆 Decision Trees

Machine learning systems use tree structures to represent decisions and outcomes.

# 🗁 Practice Problems

### 🖆 Beginner

* Create a General Tree.
* Count the Number of Nodes.
* Count Leaf Nodes.
* Find the Root of a Tree.
* Find the Parent of a Node.
* Calculate Tree Height.
* Calculate Node Depth.
* Find the Maximum Degree.

### 🖆 Intermediate

* Find a Node in a General Tree.
* Calculate the Number of Leaf Nodes.
* Find All Ancestors of a Node.
* Find All Descendants of a Node.
* Find the Lowest Common Ancestor.
* Validate a Tree from an Edge List.
* Build a Tree from Parent Information.
* Calculate the Width of a Tree.

### 🖆 Advanced

* Serialize and Deserialize a General Tree.
* Find the Diameter of a Tree.
* Find the Center of an Unweighted Tree.
* Find the Maximum Distance Between Two Nodes.
* Detect Cycles in an Undirected Graph.
* Convert an Adjacency List into a Rooted Tree.
* Find the Minimum Number of Edges to Remove to Create a Forest.

# 🗁 Summary

Tree fundamentals explain how hierarchical data structures are organized and measured.

Important concepts:

* A tree is a connected, acyclic graph.
* A tree with `n` nodes contains exactly `n - 1` edges.
* Rooted trees establish parent-child relationships.
* Every non-root node has exactly one parent.
* Depth measures distance from the root.
* Height measures the longest downward path to a leaf.
* Degree measures the number of children.
* Width measures the maximum number of nodes at a level.
* Trees can be represented using linked nodes, arrays, parent references, and adjacency lists.
* General trees and binary trees have different structural constraints.
* Tree traversal and search commonly require O(n) time.
* Tree height influences recursive stack usage and many tree operation complexities.

A strong understanding of these fundamentals makes it easier to implement and analyze binary trees, binary search trees, balanced trees, tries, and advanced tree-based algorithms.
