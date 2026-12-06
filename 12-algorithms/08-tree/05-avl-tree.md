# AVL Tree

An **AVL Tree** is a self-balancing Binary Search Tree (BST) in which the heights of the left and right subtrees of every node differ by at most one.

It maintains the BST ordering invariant while automatically adjusting its structure after insertion and deletion.

AVL trees were introduced by Georgy Adelson-Velsky and Evgenii Landis in 1962. The name AVL comes from their initials.

The main purpose of an AVL tree is to prevent a BST from becoming excessively skewed, ensuring that search, insertion, and deletion remain O(log n).

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What an AVL tree is and why balancing is necessary.
* The AVL balance factor.
* How AVL rotations work.
* The four imbalance cases.
* How insertion and deletion maintain balance.
* How to implement an AVL tree in TypeScript.
* The complexity and practical applications of AVL trees.

# 🗁 Why AVL Trees Are Necessary

A regular BST can become unbalanced when values are inserted in an unfavorable order.

For example, inserting these values:

```typescript
const values = [10, 20, 30, 40, 50];
```

Can produce:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

This structure behaves like a linked list.

Searching for the last value may require visiting every node, resulting in O(n) time.

An AVL tree automatically restructures itself to maintain a balanced height.

A balanced version could look like:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["40"]
    B --> D["10"]
    C --> E["50"]
```

The height remains logarithmic relative to the number of nodes.

# 🗁 AVL Tree Properties

An AVL tree satisfies two important conditions:

**BST ordering property**

* Values in the left subtree are smaller than the current node.
* Values in the right subtree are greater than the current node.
* Both subtrees must independently satisfy the BST property.

**AVL balance property**

For every node, the height difference between its left and right subtrees must be at most one.

Formally:

\[
|H(left) - H(right)| \leq 1
\]

This condition must hold for every node, not only the root.

# 🗁 Height of an AVL Tree

Height measures the number of edges along the longest downward path from a node to a leaf.

This document uses the following convention:

* Empty subtree: height `-1`.
* Leaf node: height `0`.

The height of a node is:

\[
H(node) = 1 + \max(H(left), H(right))
\]

This convention makes leaf nodes have height zero and simplifies balance-factor calculations.

# 🗁 Balance Factor

The **balance factor (BF)** measures the difference between the heights of a node's left and right subtrees.

\[
BF(node) = H(left) - H(right)
\]

The valid balance factors for an AVL node are:

\[
BF \in \{-1, 0, 1\}
\]

Interpretation:

| Balance Factor | Meaning |
|---|---|
| `0` | Left and right subtrees have equal height |
| `1` | Left subtree is one level taller |
| `-1` | Right subtree is one level taller |
| `2` | Left-heavy imbalance |
| `-2` | Right-heavy imbalance |

A node with balance factor `2` or `-2` must be rebalanced.

Example:

```mermaid
flowchart TD
    A["30 | BF = 1"] --> B["20 | H = 0"]
    A --> C["40 | H = -1"]
```

The left subtree has height `0`, while the right subtree is empty and has height `-1`.

Therefore:

\[
BF(30) = 0 - (-1) = 1
\]

The node is balanced.

# 🗁 AVL Node Structure

An AVL node stores:

* Its value.
* A reference to its left child.
* A reference to its right child.
* Its current height.

Storing height allows the tree to calculate balance factors efficiently without repeatedly calculating subtree heights.

TypeScript implementation:

```typescript
class AVLNode<T> {
  height = 0;

  left: AVLNode<T> | null = null;
  right: AVLNode<T> | null = null;

  constructor(public value: T) {}
}
```

The initial height is `0` because a newly created node is a leaf.

# 🗁 Height Helper Function

The height helper returns `-1` for an empty subtree.

```typescript
function height<T>(
  node: AVLNode<T> | null
): number {
  return node?.height ?? -1;
}
```

# 🗁 Updating Node Height

After modifying a subtree, the node's height must be recalculated.

```typescript
function updateHeight<T>(
  node: AVLNode<T>
): void {
  node.height =
    1 + Math.max(
      height(node.left),
      height(node.right)
    );
}
```

The calculation uses the heights stored in the child nodes.

Time complexity: O(1).

# 🗁 Calculating Balance Factor

```typescript
function getBalanceFactor<T>(
  node: AVLNode<T> | null
): number {
  if (node === null) {
    return 0;
  }

  return height(node.left) - height(node.right);
}
```

A positive balance factor indicates a left-heavy node.

A negative balance factor indicates a right-heavy node.

# 🗁 AVL Rotations

A rotation is a local restructuring operation that restores balance while preserving BST ordering.

AVL trees use four fundamental imbalance cases:

* Left-Left (LL).
* Right-Right (RR).
* Left-Right (LR).
* Right-Left (RL).

LL and RR require a single rotation.

LR and RL require a double rotation.

# 🗁 Right Rotation

A right rotation is used to correct a left-left imbalance.

Before rotation:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["40"]
    B --> D["10"]
```

The operation promotes the left child and moves the former root into the promoted node's right subtree.

After rotation:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
    C --> D["40"]
```

TypeScript implementation:

```typescript
function rotateRight<T>(
  y: AVLNode<T>
): AVLNode<T> {
  const x = y.left!;

  const transferredSubtree = x.right;

  x.right = y;
  y.left = transferredSubtree;

  updateHeight(y);
  updateHeight(x);

  return x;
}
```

The returned node becomes the new root of the rotated subtree.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Left Rotation

A left rotation corrects a right-right imbalance.

Before rotation:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
    C --> D["40"]
```

After rotation:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    A --> C["40"]
    B --> D["10"]
```

TypeScript implementation:

```typescript
function rotateLeft<T>(
  x: AVLNode<T>
): AVLNode<T> {
  const y = x.right!;

  const transferredSubtree = y.left;

  y.left = x;
  x.right = transferredSubtree;

  updateHeight(x);
  updateHeight(y);

  return y;
}
```

The original root becomes the left child of the promoted right child.

**Complexity:**

* Time: O(1).
* Auxiliary space: O(1).

# 🗁 Left-Left Case

An LL imbalance occurs when a node becomes left-heavy because insertion happened in the left subtree of its left child.

Example insertion:

```typescript
const values = [30, 20, 10];
```

Before rebalancing:

```mermaid
flowchart TD
    A["30"] --> B["20"]
    B --> C["10"]
```

The balance factor of node `30` becomes `2`.

Solution: Perform a single right rotation.

After rebalancing:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
```

# 🗁 Right-Right Case

An RR imbalance occurs when insertion happens in the right subtree of a node's right child.

Example:

```typescript
const values = [10, 20, 30];
```

Before rebalancing:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
```

The balance factor of node `10` becomes `-2`.

Solution: Perform a single left rotation.

After rebalancing:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
```

# 🗁 Left-Right Case

An LR imbalance occurs when insertion happens in the right subtree of a node's left child.

Example:

```typescript
const values = [30, 10, 20];
```

Before rebalancing:

```mermaid
flowchart TD
    A["30"] --> B["10"]
    B --> C["20"]
```

A single rotation is insufficient.

Solution:

1. Perform a left rotation on the left child.
2. Perform a right rotation on the original root.

After rebalancing:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
```

# 🗁 Right-Left Case

An RL imbalance occurs when insertion happens in the left subtree of a node's right child.

Example:

```typescript
const values = [10, 30, 20];
```

Before rebalancing:

```mermaid
flowchart TD
    A["10"] --> B["30"]
    B --> C["20"]
```

Solution:

1. Perform a right rotation on the right child.
2. Perform a left rotation on the original root.

After rebalancing:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
```

# 🗁 Rotation Summary

| Imbalance | Insertion Location | Required Operation |
|---|---|---|
| LL | Left subtree of left child | Right rotation |
| RR | Right subtree of right child | Left rotation |
| LR | Right subtree of left child | Left rotation, then right rotation |
| RL | Left subtree of right child | Right rotation, then left rotation |

The direction of the imbalance determines which rotation is needed.

# 🗁 Rebalancing a Node

The rebalancing function checks the balance factor and selects the appropriate rotation.

```typescript
function rebalance<T>(
  node: AVLNode<T>
): AVLNode<T> {
  updateHeight(node);

  const balance = getBalanceFactor(node);

  // Left-heavy subtree.
  if (balance > 1) {
    if (getBalanceFactor(node.left) < 0) {
      node.left = rotateLeft(node.left!);
    }

    return rotateRight(node);
  }

  // Right-heavy subtree.
  if (balance < -1) {
    if (getBalanceFactor(node.right) > 0) {
      node.right = rotateRight(node.right!);
    }

    return rotateLeft(node);
  }

  return node;
}
```

This function handles all four imbalance cases.

For an LL or RR imbalance, one rotation is performed.

For an LR or RL imbalance, two rotations are performed.

# 🗁 Insertion in an AVL Tree

AVL insertion follows the same search path as ordinary BST insertion.

However, after inserting a new node, every ancestor on the recursive return path must have its height updated and balance checked.

The algorithm:

1. Find the correct BST insertion position.
2. Insert the new node.
3. Return to the parent.
4. Update the parent's height.
5. Calculate its balance factor.
6. Apply the appropriate rotation if necessary.
7. Continue until the root is reached.

Implementation:

```typescript
type Comparator<T> = (a: T, b: T) => number;

function insertAVL<T>(
  root: AVLNode<T> | null,
  value: T,
  compare: Comparator<T>
): AVLNode<T> {
  // Standard BST insertion.
  if (root === null) {
    return new AVLNode(value);
  }

  const comparison = compare(value, root.value);

  if (comparison < 0) {
    root.left = insertAVL(
      root.left,
      value,
      compare
    );
  } else if (comparison > 0) {
    root.right = insertAVL(
      root.right,
      value,
      compare
    );
  } else {
    // Duplicate keys are ignored.
    return root;
  }

  // Restore AVL balance while returning upward.
  return rebalance(root);
}
```

Example:

```typescript
const compareNumbers = (a: number, b: number) => a - b;

let root: AVLNode<number> | null = null;

for (const value of [30, 20, 10]) {
  root = insertAVL(root, value, compareNumbers);
}
```

The resulting tree:

```mermaid
flowchart TD
    A["20"] --> B["10"]
    A --> C["30"]
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(log n) for recursive calls.
* Each individual rotation: O(1).

AVL insertion may perform rotations at multiple points while unwinding the recursive calls, but each rotation itself takes constant time.

# 🗁 Searching in an AVL Tree

Searching uses the same algorithm as searching in an ordinary BST.

Because AVL trees maintain logarithmic height, searching takes O(log n) time in the worst case.

```typescript
function searchAVL<T>(
  root: AVLNode<T> | null,
  target: T,
  compare: Comparator<T>
): AVLNode<T> | null {
  let current = root;

  while (current !== null) {
    const comparison = compare(target, current.value);

    if (comparison === 0) {
      return current;
    }

    if (comparison < 0) {
      current = current.left;
    } else {
      current = current.right;
    }
  }

  return null;
}
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(1).

Unlike insertion and deletion, searching does not modify the tree or require rotations.

# 🗁 Finding the Minimum Node

The minimum value in an AVL tree is located at the leftmost node.

```typescript
function findMinimumAVL<T>(
  root: AVLNode<T> | null
): AVLNode<T> | null {
  if (root === null) {
    return null;
  }

  let current = root;

  while (current.left !== null) {
    current = current.left;
  }

  return current;
}
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(1).

# 🗁 Deletion in an AVL Tree

AVL deletion combines ordinary BST deletion with height updates and rebalancing.

The three standard BST deletion cases still apply:

* Deleting a leaf node.
* Deleting a node with one child.
* Deleting a node with two children.

After removing a node, the heights and balance factors of affected ancestors must be recalculated.

Unlike insertion, deletion can require rebalancing at multiple ancestors along the path to the root.

# 🗁 Recursive AVL Deletion Implementation

```typescript
function deleteAVL<T>(
  root: AVLNode<T> | null,
  value: T,
  compare: Comparator<T>
): AVLNode<T> | null {
  if (root === null) {
    return null;
  }

  const comparison = compare(value, root.value);

  if (comparison < 0) {
    root.left = deleteAVL(
      root.left,
      value,
      compare
    );
  } else if (comparison > 0) {
    root.right = deleteAVL(
      root.right,
      value,
      compare
    );
  } else {
    // Node has no left child.
    if (root.left === null) {
      return root.right;
    }

    // Node has no right child.
    if (root.right === null) {
      return root.left;
    }

    // Node has two children.
    const successor = findMinimumAVL(root.right)!;

    root.value = successor.value;

    root.right = deleteAVL(
      root.right,
      successor.value,
      compare
    );
  }

  return rebalance(root);
}
```

Example:

```typescript
root = deleteAVL(root, 20, compareNumbers);
```

The function:

1. Searches for the target.
2. Performs the appropriate BST deletion.
3. Recalculates the height of affected nodes.
4. Restores balance using rotations.
5. Returns the potentially new root.

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(log n).

# 🗁 AVL Deletion Rotation Cases

Deletion uses the same four rotation patterns, but its child balance factors require careful interpretation.

For a left-heavy node with balance factor `2`:

* If the left child's balance factor is `0` or positive, perform a right rotation.
* If the left child's balance factor is negative, perform a left rotation on the left child followed by a right rotation.

For a right-heavy node with balance factor `-2`:

* If the right child's balance factor is `0` or negative, perform a left rotation.
* If the right child's balance factor is positive, perform a right rotation on the right child followed by a left rotation.

The equality cases matter during deletion because the heavy child may have balance factor zero.

The `rebalance` implementation provided earlier handles these cases correctly.

# 🗁 Complete AVL Tree Class

The following class combines the main AVL operations into one reusable TypeScript implementation.

```typescript
type Comparator<T> = (a: T, b: T) => number;

class AVLNode<T> {
  height = 0;

  left: AVLNode<T> | null = null;
  right: AVLNode<T> | null = null;

  constructor(public value: T) {}
}

class AVLTree<T> {
  private root: AVLNode<T> | null = null;

  constructor(
    private readonly compare: Comparator<T>
  ) {}

  private height(node: AVLNode<T> | null): number {
    return node?.height ?? -1;
  }

  private updateHeight(node: AVLNode<T>): void {
    node.height =
      1 + Math.max(
        this.height(node.left),
        this.height(node.right)
      );
  }

  private balanceFactor(node: AVLNode<T>): number {
    return (
      this.height(node.left) -
      this.height(node.right)
    );
  }

  private rotateRight(y: AVLNode<T>): AVLNode<T> {
    const x = y.left!;
    const middle = x.right;

    x.right = y;
    y.left = middle;

    this.updateHeight(y);
    this.updateHeight(x);

    return x;
  }

  private rotateLeft(x: AVLNode<T>): AVLNode<T> {
    const y = x.right!;
    const middle = y.left;

    y.left = x;
    x.right = middle;

    this.updateHeight(x);
    this.updateHeight(y);

    return y;
  }

  private rebalance(node: AVLNode<T>): AVLNode<T> {
    this.updateHeight(node);

    const balance = this.balanceFactor(node);

    if (balance > 1) {
      if (this.balanceFactor(node.left!) < 0) {
        node.left = this.rotateLeft(node.left!);
      }

      return this.rotateRight(node);
    }

    if (balance < -1) {
      if (this.balanceFactor(node.right!) > 0) {
        node.right = this.rotateRight(node.right!);
      }

      return this.rotateLeft(node);
    }

    return node;
  }

  insert(value: T): void {
    this.root = this.insertNode(this.root, value);
  }

  private insertNode(
    node: AVLNode<T> | null,
    value: T
  ): AVLNode<T> {
    if (node === null) {
      return new AVLNode(value);
    }

    const comparison = this.compare(value, node.value);

    if (comparison < 0) {
      node.left = this.insertNode(node.left, value);
    } else if (comparison > 0) {
      node.right = this.insertNode(node.right, value);
    } else {
      return node;
    }

    return this.rebalance(node);
  }

  search(value: T): boolean {
    let current = this.root;

    while (current !== null) {
      const comparison = this.compare(value, current.value);

      if (comparison === 0) {
        return true;
      }

      current =
        comparison < 0
          ? current.left
          : current.right;
    }

    return false;
  }

  delete(value: T): void {
    this.root = this.deleteNode(this.root, value);
  }

  private deleteNode(
    node: AVLNode<T> | null,
    value: T
  ): AVLNode<T> | null {
    if (node === null) {
      return null;
    }

    const comparison = this.compare(value, node.value);

    if (comparison < 0) {
      node.left = this.deleteNode(node.left, value);
    } else if (comparison > 0) {
      node.right = this.deleteNode(node.right, value);
    } else {
      if (node.left === null) {
        return node.right;
      }

      if (node.right === null) {
        return node.left;
      }

      let successor = node.right;

      while (successor.left !== null) {
        successor = successor.left;
      }

      node.value = successor.value;

      node.right = this.deleteNode(
        node.right,
        successor.value
      );
    }

    return this.rebalance(node);
  }

  inorder(): T[] {
    const result: T[] = [];

    const traverse = (node: AVLNode<T> | null): void => {
      if (node === null) {
        return;
      }

      traverse(node.left);
      result.push(node.value);
      traverse(node.right);
    };

    traverse(this.root);

    return result;
  }

  getHeight(): number {
    return this.height(this.root);
  }
}
```

Usage:

```typescript
const tree = new AVLTree<number>(
  (a, b) => a - b
);

tree.insert(30);
tree.insert(20);
tree.insert(10);
tree.insert(40);
tree.insert(50);

console.log(tree.search(30)); // true
console.log(tree.search(99)); // false

console.log(tree.inorder());
// [10, 20, 30, 40, 50]

tree.delete(20);

console.log(tree.inorder());
// [10, 30, 40, 50]

console.log(tree.getHeight());
```

The class rejects duplicate keys and maintains the AVL balance property after insertion and deletion.

# 🗁 AVL Tree Complexity Analysis

Let `n` represent the number of nodes.

| Operation | Time Complexity | Auxiliary Space |
|---|---|---|
| Search | O(log n) | O(1) |
| Insert | O(log n) | O(log n) |
| Delete | O(log n) | O(log n) |
| Find minimum | O(log n) | O(1) |
| Find maximum | O(log n) | O(1) |
| Rotation | O(1) | O(1) |
| Inorder traversal | O(n) | O(log n) |

AVL trees maintain logarithmic height, so their search, insertion, and deletion operations have O(log n) worst-case time complexity.

Recursive insertion and deletion use O(log n) call-stack space.

# 🗁 AVL Tree vs Ordinary BST

| Feature | Ordinary BST | AVL Tree |
|---|---|---|
| Ordering invariant | Yes | Yes |
| Self-balancing | No | Yes |
| Height guarantee | Not necessarily logarithmic | O(log n) |
| Search worst case | O(n) | O(log n) |
| Insertion worst case | O(n) | O(log n) |
| Deletion worst case | O(n) | O(log n) |
| Rotation operations | Not required | Required |
| Implementation complexity | Lower | Higher |

# 🗁 AVL Tree vs Red-Black Tree

AVL trees and red-black trees are both self-balancing binary search trees, but they maintain different balancing rules.

| Feature | AVL Tree | Red-Black Tree |
|---|---|---|
| Balance strategy | Strict height balance | Color-based invariants |
| Height | Tightly bounded | Logarithmically bounded |
| Searching | Often fewer comparisons | May require a taller path |
| Insertion | Rebalancing rotations | Recoloring and rotations |
| Deletion | Rebalancing may propagate upward | Recoloring and rotations |
| Typical use | Search-intensive workloads | Mixed insertion, deletion, and search workloads |

AVL trees are more strictly balanced. Red-black trees allow more flexibility in their structure.

The better choice depends on the workload and implementation requirements.

# 🗁 AVL Tree Applications

**In-Memory Ordered Collections**

Maintain dynamically changing values in sorted order.

**Search-Intensive Applications**

AVL trees are useful when lookup performance is especially important.

**Symbol Tables**

Store ordered keys and associated data.

**Range Searching**

Locate values within a range using the BST ordering invariant.

**Memory-Based Indexes**

Maintain frequently accessed records in a balanced ordered structure.

# 🗁 Common Mistakes

* Forgetting to update node heights after a rotation.
* Updating rotation heights in the wrong order.
* Applying only one rotation to an LR or RL imbalance.
* Checking the balance factor only at the root.
* Rebalancing before updating child references.
* Confusing the balance factor sign convention.
* Forgetting that deletion may require rebalancing multiple ancestors.
* Treating a newly created leaf as height `-1` when using the convention in this document.
* Ignoring the balance-factor-zero cases during deletion.
* Forgetting to assign the returned subtree root after rotation.

# 🗁 Best Practices

* Use a consistent height convention throughout the implementation.
* Store subtree heights in nodes to avoid repeated height calculations.
* Centralize rotation and rebalancing logic.
* Update the lower node's height before the promoted node's height during rotations.
* Return the new subtree root after every rotation.
* Test all four rotation cases independently.
* Test deletion of leaf nodes, one-child nodes, two-child nodes, and the root.
* Verify the BST ordering and AVL balance invariants after modifications.
* Define duplicate-key behavior explicitly.
* Use a comparator to support reusable generic implementations.

# 🗁 Summary

An AVL tree is a self-balancing binary search tree that maintains a balance factor of `-1`, `0`, or `1` at every node.

Its key mechanisms include:

* Storing and updating node heights.
* Calculating balance factors.
* Performing left and right rotations.
* Handling LL, RR, LR, and RL imbalance cases.
* Rebalancing after insertion and deletion.

AVL trees guarantee O(log n) worst-case time complexity for searching, insertion, and deletion.

They are particularly useful when maintaining a tightly balanced ordered structure is important.

The next document explores **Red-Black Trees**, another self-balancing BST that uses node colors and structural rules to maintain logarithmic height.
