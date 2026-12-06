# Red-Black Tree

A **Red-Black Tree** is a self-balancing Binary Search Tree (BST) that maintains approximately balanced height using a set of color-based properties.

Every node is assigned one of two colors:

* Red.
* Black.

The tree preserves its balance by enforcing rules involving node colors, rotations, and recoloring operations.

Unlike AVL trees, which maintain strict height balance, red-black trees allow a more flexible structure. This flexibility makes them effective for workloads involving frequent searching, insertion, and deletion.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What a red-black tree is.
* Why red-black trees use node colors.
* The five red-black tree properties.
* How rotations preserve BST ordering.
* How insertion and deletion maintain red-black properties.
* How red-black trees compare with AVL trees.
* Their complexity and practical applications.

# 🗁 Why Red-Black Trees Are Necessary

A regular BST can become skewed when values are inserted in sorted order.

For example:

```mermaid id="f5m5du"
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

This structure has a height of O(n), causing searching, insertion, and deletion to degrade to O(n).

A red-black tree prevents excessive imbalance by enforcing color-based structural constraints.

A balanced representation of the same values could be:

```mermaid id="f7ct7n"
flowchart TD
    A["30 · Black"] --> B["20 · Red"]
    A --> C["40 · Red"]
    B --> D["10 · Black"]
    C --> E["50 · Black"]
```

The actual colors depend on the operations and balancing algorithm. The important requirement is that every red-black property remains satisfied.

# 🗁 Red-Black Tree Properties

A valid red-black tree follows five fundamental properties.

**Root Property**

The root node must always be black.

**Leaf Property**

Every missing child is represented by a black NIL sentinel leaf.

A NIL node is a conceptual external leaf, not an ordinary data-bearing node.

**Red Property**

A red node cannot have a red parent or a red child.

Therefore, two consecutive red nodes are prohibited.

**Black-Height Property**

Every path from a node to its descendant NIL leaves must contain the same number of black nodes.

The black-height convention generally counts black nodes below the current node, excluding the current node itself.

**BST Property**

The tree must maintain the standard binary search tree ordering invariant.

These properties collectively prevent the tree from becoming excessively skewed.

# 🗁 Understanding NIL Leaves

Red-black trees conceptually treat every missing child as a black NIL leaf.

For example:

```mermaid id="ry8lvy"
flowchart TD
    A["20 · Black"] --> B["10 · Red"]
    A --> C["30 · Black"]
    B --> D["NIL · Black"]
    B --> E["NIL · Black"]
    C --> F["NIL · Black"]
    C --> G["NIL · Black"]
```

Each ordinary node has two child references, even when a child contains no actual value.

This representation simplifies the implementation of deletion and balancing algorithms.

Some implementations use one shared NIL sentinel node instead of creating a separate object for every missing child.

# 🗁 Red-Black Tree Terminology

| Term | Description |
|---|---|
| Red node | A node assigned the red color |
| Black node | A node assigned the black color |
| NIL node | A conceptual black leaf representing a missing child |
| Parent | The node directly above another node |
| Grandparent | The parent of a node's parent |
| Uncle | The sibling of a node's parent |
| Sibling | Another child of the same parent |
| Rotation | A local restructuring operation |
| Recoloring | Changing a node's color to restore invariants |
| Black height | The number of black nodes along a path to a NIL leaf |

# 🗁 Red-Black Tree Height

Red-black properties guarantee that the longest root-to-leaf path cannot be more than twice the length of the shortest such path.

For a red-black tree containing `n` internal nodes:

$$
h \leq 2\log_2(n+1)
$$

Therefore:

$$
h = O(\log n)
$$

This logarithmic height guarantees efficient searching, insertion, and deletion.

# 🗁 Red-Black Tree Node Structure

A typical node stores:

* Its value.
* Its color.
* A reference to its parent.
* A reference to its left child.
* A reference to its right child.

TypeScript representation:

```typescript id="z82f7m"
enum Color {
  Red,
  Black
}

class RedBlackNode<T> {
  color: Color = Color.Red;

  parent: RedBlackNode<T> | null = null;
  left: RedBlackNode<T> | null = null;
  right: RedBlackNode<T> | null = null;

  constructor(public value: T) {}
}
```

A newly inserted node is initially red in the conventional insertion algorithm.

Its color may change during the balancing process.

# 🗁 Rotations in Red-Black Trees

Rotations restructure a subtree without violating BST ordering.

Red-black trees use the same fundamental rotations as AVL trees:

* Left rotation.
* Right rotation.

Unlike AVL trees, red-black trees do not store heights or calculate balance factors for every node.

Instead, they use rotations and recoloring to restore their color invariants.

# 🗁 Left Rotation

A left rotation promotes the right child of a node.

Before:

```mermaid id="0ofmnh"
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
    C --> D["40"]
```

After:

```mermaid id="xg1y8k"
flowchart TD
    A["30"] --> B["20"]
    A --> C["40"]
    B --> D["10"]
```

The promoted node becomes the new root of the rotated subtree.

# 🗁 Right Rotation

A right rotation promotes the left child.

Before:

```mermaid id="qqx2iz"
flowchart TD
    A["30"] --> B["20"]
    A --> C["40"]
    B --> D["10"]
```

After:

```mermaid id="a4gdq2"
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
    C --> D["40"]
```

# 🗁 Rotation Implementation

The following implementation uses nullable child references. It is a structural rotation helper, not a complete red-black tree implementation.

```typescript id="jqz8vs"
class RedBlackTree<T> {
  root: RedBlackNode<T> | null = null;

  rotateLeft(x: RedBlackNode<T>): void {
    const y = x.right;

    if (y === null) {
      throw new Error("Left rotation requires a right child.");
    }

    x.right = y.left;

    if (y.left !== null) {
      y.left.parent = x;
    }

    y.parent = x.parent;

    if (x.parent === null) {
      this.root = y;
    } else if (x === x.parent.left) {
      x.parent.left = y;
    } else {
      x.parent.right = y;
    }

    y.left = x;
    x.parent = y;
  }

  rotateRight(y: RedBlackNode<T>): void {
    const x = y.left;

    if (x === null) {
      throw new Error("Right rotation requires a left child.");
    }

    y.left = x.right;

    if (x.right !== null) {
      x.right.parent = y;
    }

    x.parent = y.parent;

    if (y.parent === null) {
      this.root = x;
    } else if (y === y.parent.left) {
      y.parent.left = x;
    } else {
      y.parent.right = x;
    }

    x.right = y;
    y.parent = x;
  }
}
```

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

A rotation changes a constant number of references.

# 🗁 Insertion in a Red-Black Tree

Insertion begins with the ordinary BST insertion procedure.

The new node is colored red.

Why red?

Inserting a red node does not immediately increase the black height of paths through the tree. This makes it easier to preserve the black-height property.

However, insertion can violate the rule prohibiting consecutive red nodes.

The balancing procedure fixes violations through recoloring and rotations.

# 🗁 Insertion Overview

The general process is:

1. Insert the new value using BST ordering.
2. Color the new node red.
3. Check whether its parent is red.
4. Identify the grandparent and uncle.
5. Apply recoloring or rotations according to the configuration.
6. Ensure the root is black.

The new node is initially a leaf with black NIL children.

# 🗁 Insertion Case: Parent Is Black

If the new node's parent is black, inserting a red node does not violate the red-parent rule.

No rotation or recoloring is required.

```mermaid id="v60chm"
flowchart TD
    A["20 · Black"] --> B["10 · Red"]
    A --> C["30 · Black"]
```

The red-black properties remain valid.

# 🗁 Insertion Case: Parent and Uncle Are Red

Suppose the new node's parent and uncle are both red.

The grandparent must be black because consecutive red nodes are prohibited in a valid tree.

Solution:

* Recolor the parent black.
* Recolor the uncle black.
* Recolor the grandparent red.
* Continue checking from the grandparent.

Before:

```mermaid id="2zfd7u"
flowchart TD
    A["40 · Black"] --> B["20 · Red"]
    A --> C["60 · Red"]
    B --> D["10 · Red"]
```

After recoloring:

```mermaid id="2t6n4y"
flowchart TD
    A["40 · Red"] --> B["20 · Black"]
    A --> C["60 · Black"]
    B --> D["10 · Red"]
```

If the grandparent becomes the root, it must be recolored black.

This case propagates a possible violation upward.

# 🗁 Insertion Case: Parent Is Red and Uncle Is Black

When the parent is red and the uncle is black, rotations are required.

There are four structural configurations:

* Left-Left.
* Right-Right.
* Left-Right.
* Right-Left.

The first two require a single rotation. The other two require a double rotation.

# 🗁 Left-Left Insertion Case

The new node is inserted into the left subtree of its parent, and the parent is the left child of the grandparent.

Before:

```mermaid id="w7p6ef"
flowchart TD
    A["30 · Black"] --> B["20 · Red"]
    A --> C["40 · Black"]
    B --> D["10 · Red"]
```

Solution:

1. Recolor the parent black.
2. Recolor the grandparent red.
3. Perform a right rotation on the grandparent.

After:

```mermaid id="9x7jz2"
flowchart TD
    A["20 · Black"] --> B["10 · Red"]
    A --> C["30 · Red"]
    C --> D["40 · Black"]
```

# 🗁 Right-Right Insertion Case

The new node is inserted into the right subtree of its parent, and the parent is the right child of the grandparent.

Solution:

1. Recolor the parent black.
2. Recolor the grandparent red.
3. Perform a left rotation on the grandparent.

# 🗁 Left-Right Insertion Case

The new node is inserted into the right subtree of its parent, while the parent is the left child of the grandparent.

Solution:

1. Perform a left rotation on the parent.
2. Reclassify the configuration as Left-Left.
3. Recolor the relevant nodes.
4. Perform a right rotation on the grandparent.

# 🗁 Right-Left Insertion Case

The new node is inserted into the left subtree of its parent, while the parent is the right child of the grandparent.

Solution:

1. Perform a right rotation on the parent.
2. Reclassify the configuration as Right-Right.
3. Recolor the relevant nodes.
4. Perform a left rotation on the grandparent.

# 🗁 Insertion Case Summary

| Situation | Action |
|---|---|
| Parent is black | No correction required |
| Parent and uncle are red | Recolor parent, uncle, and grandparent |
| LL configuration | Recolor and right rotate |
| RR configuration | Recolor and left rotate |
| LR configuration | Left rotate parent, then right rotate grandparent |
| RL configuration | Right rotate parent, then left rotate grandparent |

The balancing algorithm continues until no red-red violation remains.

# 🗁 Insertion Fix-Up Implementation

The following is a complete insertion fix-up routine for a red-black tree using a shared black NIL sentinel.

```typescript id="2wtdjv"
enum Color {
  Red,
  Black
}

class RBNode<T> {
  color: Color = Color.Red;

  parent!: RBNode<T>;
  left!: RBNode<T>;
  right!: RBNode<T>;

  constructor(public value: T) {}
}

class RedBlackTree<T> {
  readonly NIL: RBNode<T>;
  root: RBNode<T>;

  constructor(
    private readonly compare: (a: T, b: T) => number
  ) {
    this.NIL = new RBNode<T>(null as T);
    this.NIL.color = Color.Black;
    this.NIL.left = this.NIL;
    this.NIL.right = this.NIL;
    this.NIL.parent = this.NIL;

    this.root = this.NIL;
  }

  private leftRotate(x: RBNode<T>): void {
    const y = x.right;

    x.right = y.left;

    if (y.left !== this.NIL) {
      y.left.parent = x;
    }

    y.parent = x.parent;

    if (x.parent === this.NIL) {
      this.root = y;
    } else if (x === x.parent.left) {
      x.parent.left = y;
    } else {
      x.parent.right = y;
    }

    y.left = x;
    x.parent = y;
  }

  private rightRotate(y: RBNode<T>): void {
    const x = y.left;

    y.left = x.right;

    if (x.right !== this.NIL) {
      x.right.parent = y;
    }

    x.parent = y.parent;

    if (y.parent === this.NIL) {
      this.root = x;
    } else if (y === y.parent.right) {
      y.parent.right = x;
    } else {
      y.parent.left = x;
    }

    x.right = y;
    y.parent = x;
  }

  insert(value: T): void {
    const node = new RBNode(value);

    node.left = this.NIL;
    node.right = this.NIL;
    node.parent = this.NIL;

    let parent = this.NIL;
    let current = this.root;

    while (current !== this.NIL) {
      parent = current;

      const comparison = this.compare(
        value,
        current.value
      );

      if (comparison === 0) {
        return;
      }

      current =
        comparison < 0
          ? current.left
          : current.right;
    }

    node.parent = parent;

    if (parent === this.NIL) {
      this.root = node;
    } else if (
      this.compare(value, parent.value) < 0
    ) {
      parent.left = node;
    } else {
      parent.right = node;
    }

    this.insertFixup(node);
  }

  private insertFixup(node: RBNode<T>): void {
    while (node.parent.color === Color.Red) {
      if (node.parent === node.parent.parent.left) {
        const uncle = node.parent.parent.right;

        if (uncle.color === Color.Red) {
          node.parent.color = Color.Black;
          uncle.color = Color.Black;
          node.parent.parent.color = Color.Red;

          node = node.parent.parent;
        } else {
          if (node === node.parent.right) {
            node = node.parent;
            this.leftRotate(node);
          }

          node.parent.color = Color.Black;
          node.parent.parent.color = Color.Red;

          this.rightRotate(node.parent.parent);
        }
      } else {
        const uncle = node.parent.parent.left;

        if (uncle.color === Color.Red) {
          node.parent.color = Color.Black;
          uncle.color = Color.Black;
          node.parent.parent.color = Color.Red;

          node = node.parent.parent;
        } else {
          if (node === node.parent.left) {
            node = node.parent;
            this.rightRotate(node);
          }

          node.parent.color = Color.Black;
          node.parent.parent.color = Color.Red;

          this.leftRotate(node.parent.parent);
        }
      }
    }

    this.root.color = Color.Black;
  }
}
```

The implementation:

* Uses one shared NIL sentinel.
* Treats NIL as black.
* Rejects duplicate keys.
* Inserts new nodes as red.
* Maintains parent and child references.
* Uses rotations and recoloring to restore invariants.
* Always ensures the root is black.

**Complexity:**

* BST insertion: O(log n).
* Insertion fix-up: O(log n) worst case because recoloring may propagate upward.
* Each rotation: O(1).
* Total insertion: O(log n).

# 🗁 Deletion in a Red-Black Tree

Deletion is more complicated than insertion because removing a black node can violate the black-height property.

The standard deletion algorithm begins with BST deletion.

However, it must also track the color of the node physically removed from its original position.

If the removed node was black, the resulting subtree may have one fewer black node along its paths.

This situation is commonly described as a **double-black condition**.

Double black is a conceptual state used to explain deletion repair. It is not an additional node color stored in the tree.

# 🗁 Deletion Cases

The repair process depends on the color of the replacement node and the sibling's children.

The major cases are:

**Case One: Sibling Is Red**

Recolor the sibling black and the parent red, then rotate around the parent.

This transforms the structure into a configuration with a black sibling.

**Case Two: Sibling Is Black and Both Sibling Children Are Black**

Recolor the sibling red and move the double-black condition upward to the parent.

**Case Three: Sibling Is Black, Near Child Is Red, Far Child Is Black**

Rotate around the sibling after recoloring to transform the configuration into Case Four.

**Case Four: Sibling Is Black and Far Child Is Red**

Recolor the sibling using the parent's original color, recolor the parent black, recolor the far child black, and rotate around the parent.

The process is mirrored when the double-black node is on the right side instead of the left.

# 🗁 Deletion Fix-Up Implementation

The following implementation extends the sentinel-based `RedBlackTree` class above. It can be added inside that class.

```typescript id="b07grf"
delete(value: T): void {
  let target = this.root;

  while (target !== this.NIL) {
    const comparison = this.compare(value, target.value);

    if (comparison === 0) {
      break;
    }

    target =
      comparison < 0
        ? target.left
        : target.right;
  }

  if (target === this.NIL) {
    return;
  }

  this.deleteNode(target);
}

private transplant(
  oldNode: RBNode<T>,
  newNode: RBNode<T>
): void {
  if (oldNode.parent === this.NIL) {
    this.root = newNode;
  } else if (oldNode === oldNode.parent.left) {
    oldNode.parent.left = newNode;
  } else {
    oldNode.parent.right = newNode;
  }

  newNode.parent = oldNode.parent;
}

private minimum(node: RBNode<T>): RBNode<T> {
  while (node.left !== this.NIL) {
    node = node.left;
  }

  return node;
}

private deleteNode(target: RBNode<T>): void {
  let removed = target;
  let removedOriginalColor = removed.color;
  let replacement: RBNode<T>;

  if (target.left === this.NIL) {
    replacement = target.right;
    this.transplant(target, target.right);
  } else if (target.right === this.NIL) {
    replacement = target.left;
    this.transplant(target, target.left);
  } else {
    removed = this.minimum(target.right);
    removedOriginalColor = removed.color;
    replacement = removed.right;

    if (removed.parent === target) {
      replacement.parent = removed;
    } else {
      this.transplant(removed, removed.right);

      removed.right = target.right;
      removed.right.parent = removed;
    }

    this.transplant(target, removed);

    removed.left = target.left;
    removed.left.parent = removed;
    removed.color = target.color;
  }

  if (removedOriginalColor === Color.Black) {
    this.deleteFixup(replacement);
  }
}

private deleteFixup(node: RBNode<T>): void {
  while (
    node !== this.root &&
    node.color === Color.Black
  ) {
    if (node === node.parent.left) {
      let sibling = node.parent.right;

      // Case 1: Red sibling.
      if (sibling.color === Color.Red) {
        sibling.color = Color.Black;
        node.parent.color = Color.Red;

        this.leftRotate(node.parent);

        sibling = node.parent.right;
      }

      // Case 2: Black sibling with black children.
      if (
        sibling.left.color === Color.Black &&
        sibling.right.color === Color.Black
      ) {
        sibling.color = Color.Red;
        node = node.parent;
      } else {
        // Case 3: Far child is black.
        if (sibling.right.color === Color.Black) {
          sibling.left.color = Color.Black;
          sibling.color = Color.Red;

          this.rightRotate(sibling);

          sibling = node.parent.right;
        }

        // Case 4: Far child is red.
        sibling.color = node.parent.color;
        node.parent.color = Color.Black;
        sibling.right.color = Color.Black;

        this.leftRotate(node.parent);

        node = this.root;
      }
    } else {
      let sibling = node.parent.left;

      // Case 1: Red sibling.
      if (sibling.color === Color.Red) {
        sibling.color = Color.Black;
        node.parent.color = Color.Red;

        this.rightRotate(node.parent);

        sibling = node.parent.left;
      }

      // Case 2: Black sibling with black children.
      if (
        sibling.right.color === Color.Black &&
        sibling.left.color === Color.Black
      ) {
        sibling.color = Color.Red;
        node = node.parent;
      } else {
        // Case 3: Far child is black.
        if (sibling.left.color === Color.Black) {
          sibling.right.color = Color.Black;
          sibling.color = Color.Red;

          this.leftRotate(sibling);

          sibling = node.parent.left;
        }

        // Case 4: Far child is red.
        sibling.color = node.parent.color;
        node.parent.color = Color.Black;
        sibling.left.color = Color.Black;

        this.rightRotate(node.parent);

        node = this.root;
      }
    }
  }

  node.color = Color.Black;
  this.root.color = Color.Black;
}
```

The deletion algorithm uses:

* Transplantation to replace nodes.
* The inorder successor when deleting a node with two children.
* The original color of the physically removed node.
* Fix-up logic when a black node is removed.
* Symmetric cases for left and right configurations.

The shared NIL sentinel's parent reference is temporarily updated during deletion so the fix-up algorithm can navigate from a missing child to its parent.

# 🗁 Red-Black Tree Complexity

Let `n` represent the number of internal nodes.

| Operation | Time Complexity | Explanation |
|---|---|---|
| Search | O(log n) | Height is logarithmically bounded |
| Insert | O(log n) | BST insertion and fix-up |
| Delete | O(log n) | BST deletion and fix-up |
| Find minimum | O(log n) | Follow left children |
| Find maximum | O(log n) | Follow right children |
| Left rotation | O(1) | Constant number of reference updates |
| Right rotation | O(1) | Constant number of reference updates |
| Inorder traversal | O(n) | Visits every node |

Red-black trees guarantee logarithmic worst-case performance for their fundamental ordered operations.

# 🗁 Red-Black Tree vs AVL Tree

Both structures are self-balancing BSTs, but their balancing strategies differ.

| Feature | AVL Tree | Red-Black Tree |
|---|---|---|
| Balancing mechanism | Height balance | Color properties |
| Stored metadata | Node height | Node color |
| Strictness | More strictly balanced | Less strictly balanced |
| Maximum height | Approximately 1.44 log₂(n) | At most 2 log₂(n + 1) |
| Search | Often shorter paths | Paths may be slightly longer |
| Insertion | May require rotations | May use recoloring and rotations |
| Deletion | Rebalancing may continue upward | Recoloring and rotations |
| Implementation | Height management | Color and sentinel management |

AVL trees generally maintain tighter height balance.

Red-black trees permit more flexibility, which can make them attractive for mixed workloads involving frequent updates.

# 🗁 Red-Black Tree Applications

**Programming Language Libraries**

Ordered maps and sets are commonly implemented using balanced tree structures.

For example, Java's `TreeMap` and `TreeSet` use red-black trees.

**Operating Systems**

Balanced tree structures can be used to maintain ordered scheduling, memory, and resource-management information.

**Database and Storage Systems**

Red-black trees can be useful for in-memory ordered indexes, although disk-oriented indexes commonly use B-trees or B+ trees.

**Event Management**

Maintain events according to timestamps or other ordered keys.

**Compiler and Runtime Systems**

Use balanced search structures for symbol tables and other ordered collections.

# 🗁 Common Mistakes

* Forgetting that every NIL leaf is conceptually black.
* Allowing a red node to have a red child.
* Forgetting to recolor the root black.
* Confusing a conceptual double-black state with an actual third color.
* Ignoring the original color of the physically removed node.
* Updating child references without updating parent references.
* Performing rotations without updating the root when necessary.
* Treating insertion and deletion fix-up as identical operations.
* Forgetting the symmetric cases for left and right configurations.
* Using ordinary BST insertion without red-black fix-up.

# 🗁 Best Practices

* Use a consistent NIL sentinel strategy.
* Keep rotations in reusable helper methods.
* Maintain parent references correctly.
* Separate BST insertion and deletion from balancing logic.
* Keep insertion and deletion fix-up algorithms independently testable.
* Verify all five red-black properties after every mutation during development.
* Test sorted insertion sequences and alternating insertion/deletion operations.
* Test deletion of red nodes, black nodes, roots, and nodes with two children.
* Define duplicate-key behavior explicitly.
* Use established library implementations when a custom tree is not required.

# 🗁 Summary

A red-black tree is a self-balancing binary search tree that uses node colors to maintain logarithmic height.

Its five defining properties ensure:

* A black root.
* Black NIL leaves.
* No consecutive red nodes.
* Equal black height along all root-to-NIL paths.
* Valid BST ordering.

Its balancing mechanisms include:

* Recoloring.
* Left rotations.
* Right rotations.
* Insertion fix-up.
* Deletion fix-up.

Search, insertion, and deletion all have O(log n) worst-case time complexity.

Red-black trees are especially useful for ordered collections that require predictable performance under frequent updates.

The next document explores **Tries**, a tree-based data structure designed for efficient string and prefix operations.
