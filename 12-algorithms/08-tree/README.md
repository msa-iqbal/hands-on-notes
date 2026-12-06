# Trees

A **Tree** is a non-linear hierarchical data structure consisting of nodes connected by edges. It represents relationships in which elements have parent-child relationships rather than being arranged sequentially.

Trees are fundamental to computer science and software engineering. They are used in file systems, databases, compilers, search engines, networking, and application data structures.

Unlike arrays, linked lists, stacks, and queues, trees organize information hierarchically. This organization makes them useful for representing nested data and designing efficient searching and processing algorithms.

### 🖆 Learning Objectives

By completing this section, you will understand:

* Tree data structure fundamentals.
* Nodes, edges, roots, leaves, and subtrees.
* Parent-child relationships.
* Binary trees and their properties.
* Tree traversal algorithms.
* Binary search trees.
* Self-balancing trees such as AVL and red-black trees.
* Tries and prefix-based searching.
* Segment trees and Fenwick trees.
* Tree-based algorithmic problem solving.
* Time and space complexity of tree operations.

# 🗁 What Is a Tree?

A tree is a collection of nodes connected through edges.

A tree has one designated node called the **root**. Every other node has exactly one parent, and there is exactly one path from the root to any node.

A tree is connected and contains no cycles.

### 🖆 Example Tree

Consider the following organizational hierarchy:

```mermaid
flowchart TD
    A["CEO"] --> B["Engineering Manager"]
    A --> C["Sales Manager"]
    B --> D["Frontend Team"]
    B --> E["Backend Team"]
    C --> F["Sales Team"]
    C --> G["Marketing Team"]
```

In this structure:

* CEO is the root.
* Engineering Manager and Sales Manager are children of the CEO.
* Frontend Team and Backend Team are children of Engineering Manager.
* Sales Team and Marketing Team are children of Sales Manager.

### 🖆 Tree Structure

A tree can be represented using the following abstract model:

```mermaid
flowchart TD
    A["Root"] --> B["Child"]
    A --> C["Child"]
    B --> D["Leaf"]
    B --> E["Leaf"]
    C --> F["Leaf"]
```

### 🖆 Tree Characteristics

* A tree contains nodes and edges.
* A non-empty tree has exactly one root.
* Every node except the root has exactly one parent.
* Nodes can have zero or more children, depending on the tree type.
* A tree contains no cycles.
* Every node is reachable from the root.
* A tree with `n` nodes has exactly `n - 1` edges.
* There is exactly one simple path between any two nodes in a tree.

# 🗁 Tree Terminology

Understanding tree terminology is essential before studying tree algorithms and implementations.

### 🖆 Node

A node is an individual element in a tree.

Each node may contain:

* Data or a value.
* A reference to its parent.
* References to its children.
* Additional metadata depending on the tree implementation.

### 🖆 Root

The root is the topmost node of a tree.

It has no parent.

```mermaid
flowchart TD
    A["Root"] --> B["Child"]
    A --> C["Child"]
```

### 🖆 Parent

A parent is a node that directly connects to one or more child nodes.

### 🖆 Child

A child is a node directly connected below another node.

### 🖆 Siblings

Siblings are nodes that share the same parent.

```mermaid
flowchart TD
    A["Parent"] --> B["Sibling A"]
    A --> C["Sibling B"]
    A --> D["Sibling C"]
```

### 🖆 Leaf Node

A leaf node is a node with no children.

Leaf nodes are also called terminal nodes.

### 🖆 Internal Node

An internal node is a node that has at least one child.

The root may also be an internal node if it has children.

### 🖆 Edge

An edge is a connection between two nodes.

For a tree containing `n` nodes:

\[
E = n - 1
\]

Where `E` represents the number of edges.

### 🖆 Path

A path is a sequence of connected nodes.

For example:

```text
A → B → D → H
```

This path contains four nodes and three edges.

### 🖆 Ancestor

An ancestor of a node is any node on the path from the root to that node, excluding the node itself.

### 🖆 Descendant

A descendant is any node reachable below a particular node through its children.

### 🖆 Subtree

A subtree consists of a node and all its descendants.

```mermaid
flowchart TD
    A["Root"] --> B["Node B"]
    A --> C["Node C"]
    B --> D["Node D"]
    B --> E["Node E"]
    C --> F["Node F"]
    C --> G["Node G"]

    style B fill:#dbeafe,stroke:#2563eb
    style D fill:#dbeafe,stroke:#2563eb
    style E fill:#dbeafe,stroke:#2563eb
```

The highlighted nodes form the subtree rooted at Node B.

### 🖆 Depth

The depth of a node is the number of edges from the root to that node.

The root has depth zero.

### 🖆 Height

The height of a node is the number of edges on the longest downward path from that node to a leaf.

A leaf has height zero.

The height of a tree is the height of its root.

### 🖆 Level

A node's level is commonly defined as its depth plus one, making the root level one.

Some textbooks use level zero for the root. Always check the convention being used.

### 🖆 Degree

The degree of a node is the number of its children.

The degree of a tree is the maximum degree of any node in the tree.

# 🗁 Tree Representation

Trees can be represented in different ways depending on their structure and operations.

### 🖆 Linked Node Representation

Each node stores its value and references to its children.

For example, a binary tree node stores at most two child references.

```typescript
class TreeNode<T> {
  value: T;
  left: TreeNode<T> | null;
  right: TreeNode<T> | null;

  constructor(
    value: T,
    left: TreeNode<T> | null = null,
    right: TreeNode<T> | null = null
  ) {
    this.value = value;
    this.left = left;
    this.right = right;
  }
}
```

This representation is flexible because nodes can be connected dynamically.

### 🖆 Array Representation

A complete binary tree can be efficiently represented using an array.

For a zero-based array index `i`:

* Left child: `2i + 1`.
* Right child: `2i + 2`.
* Parent: `floor((i - 1) / 2)` for non-root nodes.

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

Array representation is particularly useful for heaps and complete binary trees.

### 🖆 Parent Array Representation

A tree can also be represented by storing the parent index of every node.

For example:

```text
Node:    0  1  2  3  4  5
Parent: -1  0  0  1  1  2
```

Here, `-1` indicates the root.

This representation is useful for certain graph and disjoint-set problems.

# 🗁 Types of Trees

Trees have different structural properties and applications.

### 🖆 General Tree

A general tree allows a node to have any number of children.

```mermaid
flowchart TD
    A["Root"] --> B["Child A"]
    A --> C["Child B"]
    A --> D["Child C"]
    B --> E["Grandchild A"]
    B --> F["Grandchild B"]
    D --> G["Grandchild C"]
```

Examples:

* File system directories.
* Organizational hierarchies.
* DOM element structures.

### 🖆 Binary Tree

A binary tree allows each node to have at most two children.

The children are identified as:

* Left child.
* Right child.

```mermaid
flowchart TD
    A["10"] --> B["20"]
    A --> C["30"]
    B --> D["40"]
    B --> E["50"]
```

Binary trees are the foundation for several important data structures.

### 🖆 Binary Search Tree

A binary search tree maintains an ordering property.

For a conventional BST with unique keys:

* Values in the left subtree are smaller than the node.
* Values in the right subtree are greater than the node.

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    C --> F["60"]
    C --> G["80"]
```

This structure supports efficient searching when its height remains small.

### 🖆 Balanced Tree

A balanced tree maintains a structural constraint to prevent excessive height.

Examples include:

* AVL Tree.
* Red-Black Tree.

Balanced trees help maintain logarithmic search, insertion, and deletion operations.

### 🖆 Heap

A heap is a complete binary tree that follows a heap-ordering property.

In a min-heap, each parent is less than or equal to its children.

In a max-heap, each parent is greater than or equal to its children.

Heaps are commonly used to implement priority queues.

### 🖆 Trie

A trie is a tree-like structure designed to store strings or sequences of symbols.

It is particularly useful for prefix-based searching and autocomplete systems.

### 🖆 Segment Tree

A segment tree stores information about intervals or segments of an array.

It supports efficient range queries and updates.

### 🖆 Fenwick Tree

A Fenwick Tree, also called a Binary Indexed Tree, efficiently maintains prefix aggregates and supports point updates.

# 🗁 Tree Traversal Overview

Tree traversal means visiting nodes in a particular order.

Common traversal algorithms include:

* Preorder traversal.
* Inorder traversal.
* Postorder traversal.
* Level-order traversal.

### 🖆 Depth-First Search

Depth-First Search (DFS) explores a branch as far as possible before returning to explore another branch.

Common binary tree DFS traversals include:

* Preorder: Root, Left, Right.
* Inorder: Left, Root, Right.
* Postorder: Left, Right, Root.

### 🖆 Breadth-First Search

Breadth-First Search (BFS) visits nodes level by level.

It typically uses a queue.

```mermaid
flowchart TD
    A["Root"] --> B["Left"]
    A --> C["Right"]
    B --> D["Left-Left"]
    B --> E["Left-Right"]
    C --> F["Right-Left"]
    C --> G["Right-Right"]
```

For this tree:

```text
Preorder:
Root → Left → Left-Left → Left-Right → Right → Right-Left → Right-Right

Inorder:
Left-Left → Left → Left-Right → Root → Right-Left → Right → Right-Right

Postorder:
Left-Left → Left-Right → Left → Right-Left → Right-Right → Right → Root

Level-order:
Root → Left → Right → Left-Left → Left-Right → Right-Left → Right-Right
```

Detailed traversal algorithms will be covered in the dedicated tree traversal document.

# 🗁 Tree Complexity Fundamentals

Tree operation complexity depends heavily on the tree's height and structural properties.

Let:

* `n` = number of nodes.
* `h` = height of the tree.

### 🖆 Traversal Complexity

Visiting every node requires O(n) time.

| Operation | Time Complexity |
|---|---:|
| Preorder Traversal | O(n) |
| Inorder Traversal | O(n) |
| Postorder Traversal | O(n) |
| Level-order Traversal | O(n) |
| Find Maximum Value | O(n) |
| Count Nodes | O(n) |
| Calculate Height | O(n) |

### 🖆 Space Complexity

Tree traversal space depends on the algorithm and tree shape.

| Algorithm | Auxiliary Space |
|---|---:|
| Recursive DFS | O(h) |
| Iterative DFS | O(h) |
| BFS | O(w) |

Here, `w` represents the maximum width of the tree.

For a highly unbalanced tree, recursive DFS may require O(n) call-stack space.

For a balanced binary tree, its height is O(log n).

### 🖆 Binary Search Tree Complexity

For an ordinary, potentially unbalanced binary search tree:

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insertion | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |

A balanced BST maintains O(log n) worst-case search, insertion, and deletion.

# 🗁 Applications of Trees

### 🖆 File Systems

Directories and files form a hierarchical tree structure.

```mermaid
flowchart TD
    A["Root Directory"] --> B["home"]
    A --> C["etc"]
    A --> D["var"]
    B --> E["user"]
    E --> F["documents"]
    E --> G["downloads"]
```

### 🖆 Document Object Model

The DOM represents an HTML document as a hierarchy of nodes.

```mermaid
flowchart TD
    A["Document"] --> B["html"]
    B --> C["head"]
    B --> D["body"]
    D --> E["header"]
    D --> F["main"]
    D --> G["footer"]
    F --> H["section"]
    H --> I["article"]
```

### 🖆 Database Indexing

Database systems use tree-based indexing structures to support efficient searches and updates.

Examples include B-trees and B+ trees.

### 🖆 Compilers

Compilers use abstract syntax trees to represent the syntactic structure of source code.

### 🖆 Search and Autocomplete

Tries can efficiently represent prefixes and support autocomplete functionality.

### 🖆 Networking

Routing and hierarchical network structures can be represented using tree-based models.

### 🖆 Artificial Intelligence

Decision trees and game-search trees are used for decision-making and exploring possible states.

# 🗁 Tree Learning Roadmap

The tree curriculum progresses from basic concepts to specialized tree structures and problem-solving techniques.

```mermaid
flowchart TD
    A["Tree Fundamentals"] --> B["Binary Trees"]
    B --> C["Tree Traversal"]
    C --> D["Binary Search Trees"]
    D --> E["AVL Trees"]
    E --> F["Red-Black Trees"]
    F --> G["Tries"]
    G --> H["Segment Trees"]
    H --> I["Fenwick Trees"]
    I --> J["Tree Problems"]
```

# 🗁 Prerequisites

Before studying trees, you should understand:

* Basic programming concepts.
* Variables and functions.
* Classes and objects.
* References and pointers.
* Recursion.
* Arrays and linked lists.
* Stacks and queues.
* Time and space complexity.
* Basic graph terminology.

A solid understanding of recursion, linked lists, and queues makes tree algorithms much easier to understand.

# 🗁 Summary

Trees are hierarchical, non-linear data structures consisting of nodes connected by edges.

Important concepts:

* The root is the topmost node.
* Parent-child relationships define the hierarchy.
* Leaf nodes have no children.
* Depth measures distance from the root.
* Height measures the longest downward path to a leaf.
* A tree with `n` nodes has `n - 1` edges.
* Binary trees allow at most two children per node.
* Binary search trees maintain an ordering property.
* DFS and BFS are fundamental traversal strategies.
* Balanced trees provide predictable logarithmic operation complexity.
* Tries support prefix-based searching.
* Segment trees and Fenwick trees support efficient range-related operations.

Trees are essential for understanding advanced data structures, algorithm design, database indexing, compilers, and hierarchical application architectures.
