# Binary Search Tree

A **Binary Search Tree (BST)** is a binary tree that maintains an ordering relationship between the values stored in its nodes.

This ordering allows searching, insertion, and deletion to be performed efficiently when the tree remains reasonably balanced.

For a BST with unique keys:

* Every value in a node's left subtree is smaller than the node's value.
* Every value in a node's right subtree is greater than the node's value.
* Both left and right subtrees must independently satisfy the BST property.

A BST is a specialized binary tree. Every BST is a binary tree, but not every binary tree is a BST.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* The BST ordering invariant.
* How BST nodes and structures work.
* How to search for values.
* How to insert and delete nodes.
* How to find minimum and maximum values.
* How to find predecessors and successors.
* How to validate a BST.
* How tree height affects operation complexity.
* The limitations of an unbalanced BST.

# 🗁 Binary Search Tree Structure

Consider the following BST:

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    C --> F["60"]
    C --> G["80"]
```

The root value is `50`.

Its left subtree contains values smaller than `50`, while its right subtree contains values greater than `50`.

The same rule applies recursively to every node.

For example:

* `30` is smaller than `50`.
* `70` is greater than `50`.
* `20` is smaller than `30`.
* `40` is greater than `30`.
* `60` is smaller than `70`.
* `80` is greater than `70`.

# 🗁 BST Ordering Invariant

The BST property applies to entire subtrees, not just immediate children.

Consider this structure:

```text
        50
       /  \
      30   70
        \
         60
```

Although `60` is greater than `30`, it is located in the left subtree of `50`.

Therefore, this is not a valid BST because every value in the left subtree of `50` must be smaller than `50`.

A valid structure would be:

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    C --> E["60"]
```

# 🗁 BST Node Implementation

A BST node stores a value and references to its left and right children.

```typescript
class BSTNode<T> {
  constructor(
    public value: T,
    public left: BSTNode<T> | null = null,
    public right: BSTNode<T> | null = null
  ) {}
}
```

For numeric keys, the BST can use ordinary numeric comparison.

A generic comparator allows the tree to support other ordered types.

```typescript
type Comparator<T> = (a: T, b: T) => number;
```

The comparator contract is:

* Negative result: `a` is smaller than `b`.
* Zero result: `a` and `b` are equivalent keys.
* Positive result: `a` is greater than `b`.

# 🗁 BST Implementation

The following implementation uses unique keys. Duplicate values are not inserted.

```typescript
class BinarySearchTree<T> {
  root: BSTNode<T> | null = null;

  constructor(
    private compare: Comparator<T>
  ) {}

  private createNode(value: T): BSTNode<T> {
    return new BSTNode(value);
  }
}
```

This class will be extended with searching, insertion, deletion, and other operations.

# 🗁 Searching in a BST

Searching uses the ordering invariant to eliminate half of the remaining search space at each decision.

For a target value:

1. Start at the root.
2. If the target equals the current node, return the node.
3. If the target is smaller, move to the left child.
4. If the target is greater, move to the right child.
5. If the current node becomes `null`, the value does not exist.

```mermaid
flowchart TD
    A["Start at root"] --> B{"Current node exists?"}
    B -->|No| C["Not found"]
    B -->|Yes| D{"Target equals current value?"}
    D -->|Yes| E["Found"]
    D -->|No| F{"Target is smaller?"}
    F -->|Yes| G["Move left"]
    F -->|No| H["Move right"]
    G --> B
    H --> B
```

# 🗁 Recursive Search Implementation

```typescript
function searchBST<T>(
  root: BSTNode<T> | null,
  target: T,
  compare: Comparator<T>
): BSTNode<T> | null {
  if (root === null) {
    return null;
  }

  const comparison = compare(target, root.value);

  if (comparison === 0) {
    return root;
  }

  if (comparison < 0) {
    return searchBST(root.left, target, compare);
  }

  return searchBST(root.right, target, compare);
}
```

Example:

```typescript
const compareNumbers = (a: number, b: number) => a - b;

const root = new BSTNode(50);

root.left = new BSTNode(30);
root.right = new BSTNode(70);

root.left.left = new BSTNode(20);
root.left.right = new BSTNode(40);

root.right.left = new BSTNode(60);
root.right.right = new BSTNode(80);

console.log(
  searchBST(root, 60, compareNumbers)?.value
); // 60

console.log(
  searchBST(root, 90, compareNumbers)
); // null
```

**Complexity:**

* Average time: O(log n) for a reasonably balanced BST.
* Worst-case time: O(n) for a skewed BST.
* Auxiliary space: O(h) because of recursive calls.

# 🗁 Iterative Search Implementation

An iterative implementation avoids recursive call-stack usage.

```typescript
function searchBSTIterative<T>(
  root: BSTNode<T> | null,
  target: T,
  compare: Comparator<T>
): BSTNode<T> | null {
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

* Average time: O(log n).
* Worst-case time: O(n).
* Auxiliary space: O(1).

# 🗁 Insertion in a BST

Insertion places a new value in the correct position while preserving the BST invariant.

The algorithm:

1. If the tree is empty, create the root.
2. Compare the new value with the current node.
3. Move left if the new value is smaller.
4. Move right if the new value is greater.
5. Insert at the first available `null` child.
6. Ignore the value if duplicate keys are not allowed.

Example: Insert `65` into the following tree.

```text
        50
       /  \
      30   70
          /
         60
```

The search path is:

```text
50 → 70 → 60 → right
```

The resulting tree:

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    C --> D["60"]
    D --> E["65"]
```

# 🗁 Recursive Insertion Implementation

```typescript
function insertBST<T>(
  root: BSTNode<T> | null,
  value: T,
  compare: Comparator<T>
): BSTNode<T> {
  if (root === null) {
    return new BSTNode(value);
  }

  const comparison = compare(value, root.value);

  if (comparison < 0) {
    root.left = insertBST(root.left, value, compare);
  } else if (comparison > 0) {
    root.right = insertBST(root.right, value, compare);
  }

  return root;
}
```

Example:

```typescript
let root: BSTNode<number> | null = null;

root = insertBST(root, 50, compareNumbers);
root = insertBST(root, 30, compareNumbers);
root = insertBST(root, 70, compareNumbers);
root = insertBST(root, 20, compareNumbers);
root = insertBST(root, 40, compareNumbers);
root = insertBST(root, 60, compareNumbers);
root = insertBST(root, 80, compareNumbers);
```

The root must be updated because insertion into an empty tree creates a new root.

**Complexity:**

* Average time: O(log n).
* Worst-case time: O(n).
* Auxiliary space: O(h) for recursive calls.

# 🗁 Iterative Insertion Implementation

```typescript
function insertBSTIterative<T>(
  root: BSTNode<T> | null,
  value: T,
  compare: Comparator<T>
): BSTNode<T> {
  const newNode = new BSTNode(value);

  if (root === null) {
    return newNode;
  }

  let current = root;

  while (true) {
    const comparison = compare(value, current.value);

    if (comparison === 0) {
      return root;
    }

    if (comparison < 0) {
      if (current.left === null) {
        current.left = newNode;
        return root;
      }

      current = current.left;
    } else {
      if (current.right === null) {
        current.right = newNode;
        return root;
      }

      current = current.right;
    }
  }
}
```

**Complexity:**

* Average time: O(log n).
* Worst-case time: O(n).
* Auxiliary space: O(1).

# 🗁 Finding the Minimum Value

In a BST, the minimum value is located at the leftmost node.

To find it:

1. Start at the root.
2. Keep moving to the left child.
3. Stop when the current node has no left child.

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    D --> F["Minimum: 20"]
```

Implementation:

```typescript
function findMinimum<T>(
  root: BSTNode<T> | null
): BSTNode<T> | null {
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

* Time: O(h).
* Auxiliary space: O(1).

# 🗁 Finding the Maximum Value

The maximum value is located at the rightmost node.

```typescript
function findMaximum<T>(
  root: BSTNode<T> | null
): BSTNode<T> | null {
  if (root === null) {
    return null;
  }

  let current = root;

  while (current.right !== null) {
    current = current.right;
  }

  return current;
}
```

**Complexity:**

* Time: O(h).
* Auxiliary space: O(1).

# 🗁 Deletion in a BST

Deletion is more complex than searching and insertion because removing a node must preserve the BST invariant.

There are three main cases.

# 🗁 Case One: Deleting a Leaf Node

A leaf node has no children.

To delete it, simply remove the reference from its parent.

Before:

```text
        50
       /  \
      30   70
     /
    20
```

Delete `20`.

After:

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
```

No other nodes need to be moved.

# 🗁 Case Two: Deleting a Node with One Child

If a node has only one child, connect its parent directly to that child.

Before:

```text
        50
       /
      30
        \
         40
```

Delete `30`.

After:

```mermaid
flowchart TD
    A["50"] --> B["40"]
```

The child takes the deleted node's position.

# 🗁 Case Three: Deleting a Node with Two Children

When a node has two children, it can be replaced with either:

* Its inorder successor: the smallest value in its right subtree.
* Its inorder predecessor: the largest value in its left subtree.

The successor approach is commonly used.

Example: Delete `50`.

Before:

```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80
```

The inorder successor of `50` is `60`.

Replace `50` with `60`, then remove the original `60` node from the right subtree.

After:

```mermaid
flowchart TD
    A["60"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    C --> F["80"]
```

The BST ordering invariant remains valid.

# 🗁 Recursive Deletion Implementation

```typescript
function deleteBST<T>(
  root: BSTNode<T> | null,
  value: T,
  compare: Comparator<T>
): BSTNode<T> | null {
  if (root === null) {
    return null;
  }

  const comparison = compare(value, root.value);

  if (comparison < 0) {
    root.left = deleteBST(root.left, value, compare);
    return root;
  }

  if (comparison > 0) {
    root.right = deleteBST(root.right, value, compare);
    return root;
  }

  // Case 1: No children.
  if (root.left === null && root.right === null) {
    return null;
  }

  // Case 2: Only right child.
  if (root.left === null) {
    return root.right;
  }

  // Case 2: Only left child.
  if (root.right === null) {
    return root.left;
  }

  // Case 3: Two children.
  const successor = findMinimum(root.right)!;

  root.value = successor.value;

  root.right = deleteBST(
    root.right,
    successor.value,
    compare
  );

  return root;
}
```

Example:

```typescript
root = deleteBST(root, 50, compareNumbers);
```

**Complexity:**

* Average time: O(log n).
* Worst-case time: O(n).
* Auxiliary space: O(h).

Finding and deleting the successor is part of the same operation and remains bounded by the tree height.

# 🗁 Inorder Predecessor

The **inorder predecessor** of a node is the largest value smaller than that node.

For a node with a left subtree, its predecessor is the rightmost node in that left subtree.

```typescript
function findPredecessor<T>(
  node: BSTNode<T>
): BSTNode<T> | null {
  let current = node.left;

  if (current === null) {
    return null;
  }

  while (current.right !== null) {
    current = current.right;
  }

  return current;
}
```

# 🗁 Inorder Successor

The **inorder successor** of a node is the smallest value greater than that node.

For a node with a right subtree, its successor is the leftmost node in that right subtree.

```typescript
function findSuccessor<T>(
  node: BSTNode<T>
): BSTNode<T> | null {
  let current = node.right;

  if (current === null) {
    return null;
  }

  while (current.left !== null) {
    current = current.left;
  }

  return current;
}
```

These helper functions find the predecessor or successor within the respective subtree. Finding a predecessor or successor when the relevant subtree is absent requires considering the node's ancestors.

# 🗁 Validating a Binary Search Tree

A common mistake is checking only whether each node's immediate left child is smaller and its immediate right child is greater.

That is insufficient because the BST property applies to entire subtrees.

A correct validation algorithm tracks an allowed minimum and maximum range for each node.

For unique keys:

* A node must be greater than its lower bound.
* A node must be smaller than its upper bound.
* The left subtree receives the current node's value as its upper bound.
* The right subtree receives the current node's value as its lower bound.

Implementation:

```typescript
function isValidBST<T>(
  root: BSTNode<T> | null,
  compare: Comparator<T>
): boolean {
  function validate(
    node: BSTNode<T> | null,
    lower: T | null,
    upper: T | null
  ): boolean {
    if (node === null) {
      return true;
    }

    if (lower !== null && compare(node.value, lower) <= 0) {
      return false;
    }

    if (upper !== null && compare(node.value, upper) >= 0) {
      return false;
    }

    return (
      validate(node.left, lower, node.value) &&
      validate(node.right, node.value, upper)
    );
  }

  return validate(root, null, null);
}
```

Example:

```typescript
const validRoot = new BSTNode(50);

validRoot.left = new BSTNode(30);
validRoot.right = new BSTNode(70);

validRoot.left.left = new BSTNode(20);
validRoot.left.right = new BSTNode(40);

console.log(isValidBST(validRoot, compareNumbers));
// true
```

**Complexity:**

* Time: O(n), because every node is examined.
* Auxiliary space: O(h), due to recursive calls.

This implementation uses `null` to represent an unbounded range. It assumes that `null` is not a valid stored key.

# 🗁 BST Traversal

Binary search trees support the same traversal techniques as ordinary binary trees.

The most important is inorder traversal because it visits keys in ascending order under the conventional BST ordering invariant.

Example:

```typescript
function inorderBST<T>(
  root: BSTNode<T> | null,
  result: T[] = []
): T[] {
  if (root === null) {
    return result;
  }

  inorderBST(root.left, result);
  result.push(root.value);
  inorderBST(root.right, result);

  return result;
}
```

For this BST:

```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80
```

The output is:

```text
[20, 30, 40, 50, 60, 70, 80]
```

# 🗁 BST Height and Performance

The efficiency of a BST depends heavily on its height.

For a balanced BST:

\[
h = O(\log n)
\]

For a completely skewed BST:

\[
h = O(n)
\]

Consider inserting sorted values:

```typescript
const values = [10, 20, 30, 40, 50];
```

A basic BST may become:

```mermaid
flowchart TD
    A["10"] --> B["20"]
    B --> C["30"]
    C --> D["40"]
    D --> E["50"]
```

Each new value is inserted to the right of the previous node.

The structure behaves like a linked list rather than a balanced tree.

This is why self-balancing trees such as AVL trees and red-black trees are important.

# 🗁 BST Operation Complexity

Let:

* `n` represent the number of nodes.
* `h` represent the height of the tree.

| Operation | Average Time | Worst-case Time |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Find minimum | O(log n) | O(n) |
| Find maximum | O(log n) | O(n) |
| Find successor in right subtree | O(log n) | O(n) |
| Validate BST | O(n) | O(n) |
| Inorder traversal | O(n) | O(n) |

The average-time entries assume a reasonably balanced tree. They are not guarantees for every insertion sequence.

# 🗁 Handling Duplicate Values

A BST implementation must define how duplicate keys are handled.

Common policies include:

* Reject duplicates.
* Store a frequency counter in each node.
* Always place duplicates on the left.
* Always place duplicates on the right.

The chosen policy must be consistent across insertion, searching, deletion, and validation.

The implementations in this document reject duplicate keys.

For applications where duplicate records are required, a frequency counter or a separate collection of values per key is often preferable.

# 🗁 BST Applications

Binary search trees are useful when data must be stored in an ordered structure.

Common applications include:

**Ordered Data Storage**

Maintain values in sorted order while supporting dynamic insertion and deletion.

**Range Queries**

Find values within a particular range by using the BST ordering invariant.

**Autocomplete and Search Systems**

A BST can support ordered key lookup, although specialized structures such as tries are often more suitable for prefix searching.

**Symbol Tables**

Store keys and associated values for efficient lookup.

**Database and In-Memory Indexing**

Tree-based structures support ordered access and range retrieval. Production database indexes commonly use B-trees or B+ trees rather than ordinary BSTs.

**Scheduling and Resource Management**

Maintain ordered events, timestamps, or priority-related keys.

# 🗁 Common Mistakes

* Treating a binary tree as a BST without checking its ordering invariant.
* Checking only immediate child values when validating a BST.
* Forgetting to update the root after insertion or deletion.
* Mishandling deletion when a node has two children.
* Ignoring duplicate-key policy.
* Assuming every BST operation takes O(log n).
* Building a highly skewed tree by inserting already sorted values.
* Confusing a node's inorder successor with its immediate right child.

# 🗁 Best Practices

* Define a consistent comparison strategy.
* Choose and document a duplicate-key policy.
* Preserve the BST invariant after every modification.
* Test deletion for leaf, one-child, two-child, and root-node cases.
* Test empty trees and single-node trees.
* Use iterative implementations when avoiding recursion is important.
* Consider self-balancing trees when predictable performance is required.
* Use a B-tree or B+ tree when disk-oriented database indexing is the actual requirement.

# 🗁 Summary

A Binary Search Tree is an ordered binary tree that organizes values according to a comparison rule.

Its defining invariant is:

* Smaller values belong in the left subtree.
* Greater values belong in the right subtree.
* Both subtrees must independently satisfy the same rule.

Core operations include:

* Searching.
* Insertion.
* Deletion.
* Finding minimum and maximum values.
* Finding predecessors and successors.
* Validating the BST invariant.

A reasonably balanced BST supports search, insertion, and deletion in O(log n) time. However, an unbalanced BST can degrade to O(n).

The next document explores **AVL Trees**, a self-balancing binary search tree that maintains strict height balance through rotations.
