# Tree Problems

Tree problems are a fundamental part of data structures and algorithms. They involve organizing, traversing, searching, modifying, and analyzing hierarchical data.

Trees appear in many areas of software engineering, including:

* File systems.
* Database indexes.
* Document Object Model (DOM).
* Abstract Syntax Trees (ASTs).
* Network routing.
* Search engines.
* Hierarchical permissions.
* Range-query systems.

Solving tree problems requires understanding recursion, traversal strategies, subtree relationships, tree properties, and complexity analysis.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Recognize common tree problem patterns.
* Implement standard binary tree algorithms.
* Solve traversal and search problems.
* Calculate tree height and diameter.
* Validate Binary Search Trees.
* Find ancestors and paths.
* Solve Lowest Common Ancestor problems.
* Perform tree construction and serialization.
* Recognize balanced-tree and range-query problems.
* Analyze time and space complexity.

# 🗁 Tree Problem Classification

Tree problems can be grouped into several categories.

| Category | Common Problems |
|---|---|
| Traversal | Preorder, inorder, postorder, level order |
| Tree properties | Height, depth, size, diameter |
| Binary Search Trees | Search, insertion, validation |
| Path problems | Root-to-leaf paths, path sum |
| Ancestor problems | Lowest Common Ancestor |
| Construction | Build from traversal arrays |
| Structural comparison | Identical trees, symmetry |
| Tree modification | Inversion, pruning, deletion |
| Advanced structures | Trie, Segment Tree, Fenwick Tree |

# 🗁 Binary Tree Node Structure

Most binary tree problems use a node containing:

* A value.
* A left child reference.
* A right child reference.

TypeScript implementation:

```typescript
class TreeNode {
  constructor(
    public value: number,
    public left: TreeNode | null = null,
    public right: TreeNode | null = null
  ) {}
}
```

Example tree:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
    C --> G["7"]
```

# 🗁 Tree Traversal Problems

Traversal problems require visiting tree nodes in a particular order.

The primary traversal strategies are:

* Preorder: Root, Left, Right.
* Inorder: Left, Root, Right.
* Postorder: Left, Right, Root.
* Level Order: Visit nodes level by level.

Consider this tree:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    B --> E["5"]
    C --> F["6"]
    C --> G["7"]
```

Expected traversal results:

| Traversal | Result |
|---|---|
| Preorder | 1, 2, 4, 5, 3, 6, 7 |
| Inorder | 4, 2, 5, 1, 6, 3, 7 |
| Postorder | 4, 5, 2, 6, 7, 3, 1 |
| Level Order | 1, 2, 3, 4, 5, 6, 7 |

# 🗁 Preorder Traversal

Preorder visits the root before its children.

Algorithm:

1. Visit the current node.
2. Traverse the left subtree.
3. Traverse the right subtree.

```typescript
function preorder(root: TreeNode | null): number[] {
  if (root === null) {
    return [];
  }

  return [
    root.value,
    ...preorder(root.left),
    ...preorder(root.right)
  ];
}
```

An iterative implementation uses a stack:

```typescript
function preorderIterative(
  root: TreeNode | null
): number[] {
  if (root === null) {
    return [];
  }

  const result: number[] = [];
  const stack: TreeNode[] = [root];

  while (stack.length > 0) {
    const node = stack.pop()!;

    result.push(node.value);

    if (node.right !== null) {
      stack.push(node.right);
    }

    if (node.left !== null) {
      stack.push(node.left);
    }
  }

  return result;
}
```

The right child is pushed first so that the left child is processed first.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h) for recursive traversal, where `h` is the tree height.
* Iterative traversal: O(n) worst-case stack space.

# 🗁 Inorder Traversal

Inorder visits the left subtree, root, and right subtree.

```typescript
function inorder(root: TreeNode | null): number[] {
  if (root === null) {
    return [];
  }

  return [
    ...inorder(root.left),
    root.value,
    ...inorder(root.right)
  ];
}
```

An iterative implementation:

```typescript
function inorderIterative(
  root: TreeNode | null
): number[] {
  const result: number[] = [];
  const stack: TreeNode[] = [];

  let current = root;

  while (current !== null || stack.length > 0) {
    while (current !== null) {
      stack.push(current);
      current = current.left;
    }

    current = stack.pop()!;

    result.push(current.value);

    current = current.right;
  }

  return result;
}
```

Inorder traversal of a Binary Search Tree produces values in ascending order when its ordering invariant is valid.

# 🗁 Postorder Traversal

Postorder visits both children before the current node.

```typescript
function postorder(root: TreeNode | null): number[] {
  if (root === null) {
    return [];
  }

  return [
    ...postorder(root.left),
    ...postorder(root.right),
    root.value
  ];
}
```

Postorder is particularly useful when a parent depends on information calculated from its children.

Examples include:

* Calculating subtree sizes.
* Calculating tree height.
* Deleting a tree.
* Evaluating expression trees.

# 🗁 Level Order Traversal

Level Order Traversal uses Breadth-First Search (BFS).

It visits all nodes at one depth before moving to the next depth.

```typescript
function levelOrder(
  root: TreeNode | null
): number[][] {
  if (root === null) {
    return [];
  }

  const result: number[][] = [];
  const queue: TreeNode[] = [root];
  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;
    const level: number[] = [];

    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++]!;

      level.push(node.value);

      if (node.left !== null) {
        queue.push(node.left);
      }

      if (node.right !== null) {
        queue.push(node.right);
      }
    }

    result.push(level);
  }

  return result;
}
```

Using a moving queue index avoids repeatedly removing the first array element.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(w), where `w` is the maximum number of nodes at any level.

# 🗁 Maximum Depth of a Binary Tree

The maximum depth is the number of nodes along the longest path from the root to a leaf.

For an empty tree, the depth is zero.

```typescript
function maxDepth(root: TreeNode | null): number {
  if (root === null) {
    return 0;
  }

  const leftDepth = maxDepth(root.left);
  const rightDepth = maxDepth(root.right);

  return 1 + Math.max(leftDepth, rightDepth);
}
```

Example:

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["3"]
    B --> D["4"]
    D --> E["5"]
```

The maximum depth is `4`.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Minimum Depth of a Binary Tree

The minimum depth is the number of nodes along the shortest path from the root to a leaf.

A leaf is a node with no children.

A common mistake is to calculate the minimum of the left and right subtree depths without considering missing children.

For example, if a node has only a left child, its minimum depth must continue through that child rather than treating the missing right subtree as depth zero.

```typescript
function minDepth(root: TreeNode | null): number {
  if (root === null) {
    return 0;
  }

  if (root.left === null) {
    return 1 + minDepth(root.right);
  }

  if (root.right === null) {
    return 1 + minDepth(root.left);
  }

  return 1 + Math.min(
    minDepth(root.left),
    minDepth(root.right)
  );
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Count Tree Nodes

Counting nodes requires visiting every node exactly once.

```typescript
function countNodes(root: TreeNode | null): number {
  if (root === null) {
    return 0;
  }

  return (
    1 +
    countNodes(root.left) +
    countNodes(root.right)
  );
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

For a general binary tree, every node may need to be visited.

Specialized complete binary tree algorithms can count nodes faster under their structural assumptions.

# 🗁 Sum of Tree Nodes

The sum of all node values can be calculated using postorder recursion.

```typescript
function sumTree(root: TreeNode | null): number {
  if (root === null) {
    return 0;
  }

  return (
    root.value +
    sumTree(root.left) +
    sumTree(root.right)
  );
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Diameter of a Binary Tree

The diameter is the number of edges on the longest path between any two nodes.

The path does not necessarily pass through the root.

For each node, the longest path passing through that node is:

\[
diameterThroughNode = leftHeight + rightHeight
\]

Calculate the height of each subtree while maintaining the maximum diameter.

```typescript
function diameterOfBinaryTree(
  root: TreeNode | null
): number {
  let diameter = 0;

  function height(node: TreeNode | null): number {
    if (node === null) {
      return 0;
    }

    const leftHeight = height(node.left);
    const rightHeight = height(node.right);

    diameter = Math.max(
      diameter,
      leftHeight + rightHeight
    );

    return 1 + Math.max(
      leftHeight,
      rightHeight
    );
  }

  height(root);

  return diameter;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

This implementation measures diameter in edges. If a problem defines diameter in nodes, add one to the longest path's edge count when the tree is nonempty.

# 🗁 Check Whether Two Trees Are Identical

Two binary trees are identical when:

* Their structures are the same.
* Corresponding node values are equal.

```typescript
function isSameTree(
  first: TreeNode | null,
  second: TreeNode | null
): boolean {
  if (first === null && second === null) {
    return true;
  }

  if (first === null || second === null) {
    return false;
  }

  return (
    first.value === second.value &&
    isSameTree(first.left, second.left) &&
    isSameTree(first.right, second.right)
  );
}
```

**Complexity:**

* Time: O(n), where `n` is the number of nodes examined.
* Auxiliary space: O(h) for recursion.

# 🗁 Check Whether a Tree Is Symmetric

A symmetric tree is a mirror image of itself around its root.

The left subtree must mirror the right subtree.

```mermaid
flowchart TD
    A["1"] --> B["2"]
    A --> C["2"]
    B --> D["3"]
    B --> E["4"]
    C --> F["4"]
    C --> G["3"]
```

Implementation:

```typescript
function isSymmetric(root: TreeNode | null): boolean {
  if (root === null) {
    return true;
  }

  function isMirror(
    left: TreeNode | null,
    right: TreeNode | null
  ): boolean {
    if (left === null && right === null) {
      return true;
    }

    if (left === null || right === null) {
      return false;
    }

    return (
      left.value === right.value &&
      isMirror(left.left, right.right) &&
      isMirror(left.right, right.left)
    );
  }

  return isMirror(root.left, root.right);
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Invert a Binary Tree

Inverting a binary tree swaps the left and right children of every node.

```typescript
function invertTree(
  root: TreeNode | null
): TreeNode | null {
  if (root === null) {
    return null;
  }

  [root.left, root.right] = [
    root.right,
    root.left
  ];

  invertTree(root.left);
  invertTree(root.right);

  return root;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Check Whether a Tree Is Height-Balanced

A binary tree is height-balanced when the heights of the left and right subtrees of every node differ by at most one.

The condition is:

\[
|height(left)-height(right)| \leq 1
\]

A straightforward solution recalculates heights repeatedly and can take O(n²) time.

A more efficient solution calculates height and balance status in a single postorder traversal.

```typescript
function isBalanced(root: TreeNode | null): boolean {
  function height(node: TreeNode | null): number {
    if (node === null) {
      return 0;
    }

    const leftHeight = height(node.left);

    if (leftHeight === -1) {
      return -1;
    }

    const rightHeight = height(node.right);

    if (rightHeight === -1) {
      return -1;
    }

    if (Math.abs(leftHeight - rightHeight) > 1) {
      return -1;
    }

    return 1 + Math.max(
      leftHeight,
      rightHeight
    );
  }

  return height(root) !== -1;
}
```

The value `-1` indicates that an unbalanced subtree has been found.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Validate a Binary Search Tree

A Binary Search Tree (BST) must maintain its ordering invariant throughout the entire structure.

For a strict BST:

* Every value in the left subtree is smaller than the node.
* Every value in the right subtree is greater than the node.

Checking only immediate child values is insufficient.

For example, a node in the left subtree must remain smaller than every ancestor's applicable upper bound.

Use lower and upper bounds:

```typescript
function isValidBST(root: TreeNode | null): boolean {
  function validate(
    node: TreeNode | null,
    lower: number,
    upper: number
  ): boolean {
    if (node === null) {
      return true;
    }

    if (
      node.value <= lower ||
      node.value >= upper
    ) {
      return false;
    }

    return (
      validate(node.left, lower, node.value) &&
      validate(node.right, node.value, upper)
    );
  }

  return validate(
    root,
    Number.NEGATIVE_INFINITY,
    Number.POSITIVE_INFINITY
  );
}
```

This implementation assumes strict ordering and rejects duplicate values.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

For domains where valid values may include positive or negative infinity, use nullable bounds rather than infinity sentinels.

# 🗁 Search in a Binary Search Tree

A BST search uses the ordering invariant to eliminate half of the remaining search space at each step in a balanced tree.

```typescript
function searchBST(
  root: TreeNode | null,
  target: number
): TreeNode | null {
  let current = root;

  while (current !== null) {
    if (target === current.value) {
      return current;
    }

    if (target < current.value) {
      current = current.left;
    } else {
      current = current.right;
    }
  }

  return null;
}
```

**Complexity:**

* Time: O(h).
* Auxiliary space: O(1).

For a balanced BST, search takes O(log n).

For a completely skewed BST, it can take O(n).

# 🗁 Lowest Common Ancestor

The **Lowest Common Ancestor (LCA)** of two nodes is their deepest shared ancestor.

Consider:

```mermaid
flowchart TD
    A["3"] --> B["5"]
    A --> C["1"]
    B --> D["6"]
    B --> E["2"]
    E --> F["7"]
    E --> G["4"]
    C --> H["0"]
    C --> I["8"]
```

The LCA of nodes `5` and `1` is `3`.

For a general binary tree, use recursive search:

```typescript
function lowestCommonAncestor(
  root: TreeNode | null,
  first: TreeNode,
  second: TreeNode
): TreeNode | null {
  if (
    root === null ||
    root === first ||
    root === second
  ) {
    return root;
  }

  const left = lowestCommonAncestor(
    root.left,
    first,
    second
  );

  const right = lowestCommonAncestor(
    root.right,
    first,
    second
  );

  if (left !== null && right !== null) {
    return root;
  }

  return left ?? right;
}
```

This implementation assumes both target nodes exist in the tree.

If the problem does not guarantee their existence, a separate validation step is required to ensure both nodes were found.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Lowest Common Ancestor in a BST

A BST allows a simpler LCA algorithm because of its ordering invariant.

If both targets are smaller than the current node, move left.

If both are greater, move right.

Otherwise, the current node is the split point and therefore the LCA.

```typescript
function lowestCommonAncestorBST(
  root: TreeNode | null,
  first: TreeNode,
  second: TreeNode
): TreeNode | null {
  let current = root;

  while (current !== null) {
    if (
      first.value < current.value &&
      second.value < current.value
    ) {
      current = current.left;
    } else if (
      first.value > current.value &&
      second.value > current.value
    ) {
      current = current.right;
    } else {
      return current;
    }
  }

  return null;
}
```

This version assumes both target nodes exist and that BST values are unique.

**Complexity:**

* Time: O(h).
* Auxiliary space: O(1).

# 🗁 Root-to-Leaf Paths

A root-to-leaf path contains the sequence of nodes from the root to a leaf.

A leaf is a node with no children.

The following algorithm collects every root-to-leaf path.

```typescript
function binaryTreePaths(
  root: TreeNode | null
): string[] {
  const result: string[] = [];

  function traverse(
    node: TreeNode | null,
    path: number[]
  ): void {
    if (node === null) {
      return;
    }

    const currentPath = [...path, node.value];

    if (
      node.left === null &&
      node.right === null
    ) {
      result.push(currentPath.join("->"));
      return;
    }

    traverse(node.left, currentPath);
    traverse(node.right, currentPath);
  }

  traverse(root, []);

  return result;
}
```

Example output:

```text
[
  "1->2->4",
  "1->2->5",
  "1->3->6",
  "1->3->7"
]
```

**Complexity:**

* Time: O(n + total output length).
* Auxiliary space: O(h), excluding returned results.

# 🗁 Path Sum

A path sum problem checks whether a root-to-leaf path has a specified sum.

```typescript
function hasPathSum(
  root: TreeNode | null,
  targetSum: number
): boolean {
  if (root === null) {
    return false;
  }

  const remaining = targetSum - root.value;

  if (
    root.left === null &&
    root.right === null
  ) {
    return remaining === 0;
  }

  return (
    hasPathSum(root.left, remaining) ||
    hasPathSum(root.right, remaining)
  );
}
```

The algorithm subtracts each visited node value from the remaining target.

It checks the remaining sum only when a leaf is reached.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

# 🗁 Maximum Path Sum

The maximum path sum problem finds the largest sum of values along any nonempty path in a binary tree.

A path may start and end at any nodes, but it cannot branch.

For each node:

1. Calculate the maximum contribution from the left subtree.
2. Calculate the maximum contribution from the right subtree.
3. Ignore negative contributions because they reduce the sum.
4. Update the global maximum using the path through the current node.
5. Return the best single-branch contribution to the parent.

```typescript
function maxPathSum(root: TreeNode | null): number {
  if (root === null) {
    throw new Error("Tree must not be empty");
  }

  let maximum = Number.NEGATIVE_INFINITY;

  function gain(node: TreeNode | null): number {
    if (node === null) {
      return 0;
    }

    const leftGain = Math.max(0, gain(node.left));
    const rightGain = Math.max(0, gain(node.right));

    const throughNode =
      node.value + leftGain + rightGain;

    maximum = Math.max(maximum, throughNode);

    return node.value + Math.max(
      leftGain,
      rightGain
    );
  }

  gain(root);

  return maximum;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).

The initial maximum is negative infinity so that trees containing only negative values are handled correctly.

# 🗁 Left View of a Binary Tree

The left view contains the first visible node at each level when looking at the tree from the left side.

Level Order Traversal makes this straightforward.

```typescript
function leftView(root: TreeNode | null): number[] {
  if (root === null) {
    return [];
  }

  const result: number[] = [];
  const queue: TreeNode[] = [root];
  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;

    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++]!;

      if (i === 0) {
        result.push(node.value);
      }

      if (node.left !== null) {
        queue.push(node.left);
      }

      if (node.right !== null) {
        queue.push(node.right);
      }
    }
  }

  return result;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(w).

# 🗁 Right View of a Binary Tree

The right view contains the last visible node at each level.

```typescript
function rightView(root: TreeNode | null): number[] {
  if (root === null) {
    return [];
  }

  const result: number[] = [];
  const queue: TreeNode[] = [root];
  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;

    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++]!;

      if (i === levelSize - 1) {
        result.push(node.value);
      }

      if (node.left !== null) {
        queue.push(node.left);
      }

      if (node.right !== null) {
        queue.push(node.right);
      }
    }
  }

  return result;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(w).

# 🗁 Construct a Binary Tree from Traversals

A binary tree can be reconstructed from suitable traversal sequences.

A common problem provides:

* Preorder traversal.
* Inorder traversal.

Preorder identifies the root first.

Inorder identifies which nodes belong to the left and right subtrees.

For unique node values:

1. The first preorder value is the root.
2. Find the root in the inorder sequence.
3. Values before the root belong to the left subtree.
4. Values after the root belong to the right subtree.
5. Recursively construct both subtrees.

```typescript
function buildTree(
  preorder: number[],
  inorder: number[]
): TreeNode | null {
  if (preorder.length !== inorder.length) {
    throw new Error("Traversal lengths must match");
  }

  const positions = new Map<number, number>();

  for (let i = 0; i < inorder.length; i++) {
    if (positions.has(inorder[i])) {
      throw new Error("Values must be unique");
    }

    positions.set(inorder[i], i);
  }

  let preorderIndex = 0;

  function build(
    left: number,
    right: number
  ): TreeNode | null {
    if (left > right) {
      return null;
    }

    if (preorderIndex >= preorder.length) {
      throw new Error("Invalid traversal sequences");
    }

    const value = preorder[preorderIndex++];
    const rootPosition = positions.get(value);

    if (
      rootPosition === undefined ||
      rootPosition < left ||
      rootPosition > right
    ) {
      throw new Error("Inconsistent traversal sequences");
    }

    const root = new TreeNode(value);

    root.left = build(left, rootPosition - 1);
    root.right = build(rootPosition + 1, right);

    return root;
  }

  const root = build(0, inorder.length - 1);

  if (preorderIndex !== preorder.length) {
    throw new Error("Invalid traversal sequences");
  }

  return root;
}
```

This implementation uses a map for constant-time average position lookup.

**Complexity:**

* Time: O(n) expected.
* Auxiliary space: O(n) for the position map and recursive call stack.

Unique values are required for unambiguous reconstruction using these two traversals.

# 🗁 Serialize a Binary Tree

Serialization converts a tree into a format that can be stored or transmitted.

Deserialization reconstructs the tree from that representation.

A preorder traversal with explicit null markers preserves both node values and tree structure.

```typescript
function serialize(root: TreeNode | null): string {
  const result: string[] = [];

  function traverse(node: TreeNode | null): void {
    if (node === null) {
      result.push("#");
      return;
    }

    result.push(String(node.value));

    traverse(node.left);
    traverse(node.right);
  }

  traverse(root);

  return result.join(",");
}
```

Example:

```text
1,2,4,#,#,5,#,#,3,#,#
```

The `#` marker represents an absent child.

# 🗁 Deserialize a Binary Tree

Deserialization reads the serialized preorder sequence and reconstructs each node.

```typescript
function deserialize(data: string): TreeNode | null {
  const tokens = data === "" ? [] : data.split(",");

  if (tokens.length === 0) {
    throw new Error("Invalid serialized tree");
  }

  let index = 0;

  function build(): TreeNode | null {
    if (index >= tokens.length) {
      throw new Error("Incomplete serialized tree");
    }

    const token = tokens[index++];

    if (token === "#") {
      return null;
    }

    const value = Number(token);

    if (!Number.isFinite(value)) {
      throw new Error("Invalid node value");
    }

    const node = new TreeNode(value);

    node.left = build();
    node.right = build();

    return node;
  }

  const root = build();

  if (index !== tokens.length) {
    throw new Error("Unexpected serialized data");
  }

  return root;
}
```

**Complexity:**

* Serialization time: O(n).
* Deserialization time: O(n).
* Auxiliary space: O(n), including the serialized representation and recursive processing.

For production systems, use an unambiguous encoding appropriate to the value domain and validate untrusted input.

# 🗁 Subtree Detection

A subtree is a tree formed by a node and all its descendants.

To determine whether one tree is a subtree of another:

1. Traverse the larger tree.
2. Whenever a node value matches the candidate root value, compare the complete structures.
3. Return true if an identical subtree is found.

```typescript
function isSubtree(
  root: TreeNode | null,
  candidate: TreeNode | null
): boolean {
  if (candidate === null) {
    return true;
  }

  if (root === null) {
    return false;
  }

  if (isSameTree(root, candidate)) {
    return true;
  }

  return (
    isSubtree(root.left, candidate) ||
    isSubtree(root.right, candidate)
  );
}
```

**Complexity:**

* Time: O(n × m) worst case, where `n` and `m` are the sizes of the two trees.
* Auxiliary space: O(h₁ + h₂) for nested recursive calls in the worst case.

For larger inputs, serialization with structural markers and an appropriate linear-time pattern-matching algorithm can improve performance.

# 🗁 Balanced Tree Problems

Balanced trees maintain structural properties that prevent excessive height.

Important examples include:

**AVL Tree**

Maintains a balance factor of -1, 0, or 1 at each node.

**Red-Black Tree**

Maintains coloring and black-height invariants to guarantee logarithmic height.

**B-Tree**

Uses multiple keys per node and is designed for efficient storage systems and disk-based indexing.

Common problems include:

* Insertion while maintaining balance.
* Deletion and rebalancing.
* Calculating balance factors.
* Performing rotations.
* Verifying structural invariants.

# 🗁 Trie Problems

Trie-based problems focus on strings and prefixes.

Common examples include:

* Implementing a prefix dictionary.
* Finding all words with a given prefix.
* Building autocomplete suggestions.
* Finding the longest common prefix.
* Searching words with wildcard characters.
* Finding words in a character grid.
* Counting words sharing a prefix.

A Trie can reduce repeated string comparisons by sharing common prefixes.

# 🗁 Segment Tree Problems

Segment Trees solve dynamic range-query problems.

Typical examples include:

* Range sum queries.
* Range minimum queries.
* Range maximum queries.
* Point assignment updates.
* Range addition updates.
* Range minimum with updates.
* Lazy propagation.
* Finding the first position satisfying a condition.

The key problem-solving step is identifying an associative operation that can combine the results of adjacent segments.

# 🗁 Fenwick Tree Problems

Fenwick Trees are especially useful for cumulative-frequency problems.

Common applications include:

* Dynamic prefix sums.
* Range sum queries.
* Counting inversions.
* Frequency tables.
* Coordinate-compressed order statistics.
* Counting smaller elements to the right.
* Range addition with difference arrays.

For example, inversion counting uses a Fenwick Tree to track how many previously processed values are smaller or greater than the current value.

# 🗁 Common Tree Problem Patterns

Recognizing a problem pattern often makes it easier to choose an algorithm.

| Problem Clue | Likely Technique |
|---|---|
| Visit every node | DFS or BFS |
| Process children before parent | Postorder DFS |
| Process nodes level by level | BFS |
| Find longest root-to-leaf path | Depth calculation |
| Compare left and right subtree heights | Balanced-tree check |
| Find ordered values | BST traversal |
| Find a shared ancestor | LCA |
| Find paths matching a sum | DFS with accumulated state |
| Find common string prefixes | Trie |
| Dynamic range aggregation | Segment Tree |
| Dynamic cumulative sums | Fenwick Tree |

# 🗁 Tree Problem-Solving Strategy

Use a consistent process when approaching tree problems.

**Understand the Structure**

Determine whether the problem involves:

* A general tree.
* A binary tree.
* A Binary Search Tree.
* A balanced tree.
* A Trie.
* A range-query tree.

**Identify the Required Information**

Determine what each node needs to calculate or return.

Examples:

* Height.
* Subtree sum.
* Maximum path contribution.
* Balance status.
* Search result.
* Ancestor information.

**Choose Traversal Order**

Select the traversal that matches the dependencies.

* Preorder when processing the parent before children.
* Inorder when BST ordering is important.
* Postorder when the parent depends on child results.
* Level order when processing by depth.

**Define Base Cases**

Most recursive tree algorithms require a clear empty-node case.

For example:

```typescript
if (node === null) {
  return 0;
}
```

**Analyze Complexity**

Consider:

* Number of visited nodes.
* Height of the tree.
* Auxiliary data structures.
* Recursive stack depth.
* Additional output size.

# 🗁 Edge Cases

Always test tree algorithms against structural edge cases.

| Case | Example | Purpose |
|---|---|---|
| Empty tree | `null` | Verify base cases |
| Single node | One root | Verify leaf behavior |
| Left-skewed tree | Every node has a left child | Test recursion depth |
| Right-skewed tree | Every node has a right child | Test recursion depth |
| Complete tree | All levels filled except possibly the last | Test balanced structure |
| Duplicate values | Repeated node values | Verify ordering rules |
| Negative values | Negative node values | Test sums and maximum paths |
| Missing target | Search for absent value | Verify failure behavior |
| One-child node | Only one child exists | Test depth calculations |

# 🗁 Common Mistakes

* Forgetting the null-node base case.
* Confusing tree depth with tree height.
* Assuming a tree is balanced.
* Treating every binary tree as a BST.
* Checking only immediate children when validating a BST.
* Returning an incorrect value from recursive functions.
* Using preorder when child results are required first.
* Forgetting that a longest path may not pass through the root.
* Counting diameter in nodes when the problem expects edges.
* Ignoring empty trees and single-node trees.
* Using repeated array slicing in recursive construction algorithms.
* Assuming both LCA targets exist without validating them.
* Using recursive traversal on extremely deep trees without considering stack limits.

# 🗁 Best Practices

* Identify the exact tree type before choosing an algorithm.
* Define recursive base cases explicitly.
* Use postorder traversal for bottom-up calculations.
* Use BFS for level-based problems.
* Use iterative traversal when recursion depth may become unsafe.
* Use a map to avoid repeated linear searches during tree construction.
* Keep tree invariants explicit.
* Distinguish edge counts from node counts.
* Validate assumptions about duplicate values.
* Test skewed trees and empty inputs.
* Avoid unnecessary array copying in recursive implementations.
* Analyze both time and auxiliary space complexity.

# 🗁 Practice Problems

Use the following problems to reinforce tree algorithm patterns.

**Beginner**

* Maximum Depth of Binary Tree.
* Minimum Depth of Binary Tree.
* Invert Binary Tree.
* Same Tree.
* Symmetric Tree.
* Binary Tree Inorder Traversal.
* Binary Tree Level Order Traversal.
* Count Complete Tree Nodes.

**Intermediate**

* Diameter of Binary Tree.
* Balanced Binary Tree.
* Validate Binary Search Tree.
* Lowest Common Ancestor of a Binary Tree.
* Binary Tree Right Side View.
* Path Sum.
* Construct Binary Tree from Preorder and Inorder Traversal.
* Serialize and Deserialize Binary Tree.

**Advanced**

* Binary Tree Maximum Path Sum.
* Recover Binary Search Tree.
* All Nodes Distance K in Binary Tree.
* Maximum Width of Binary Tree.
* Vertical Order Traversal.
* Word Search II using a Trie.
* Range Sum Query with a Segment Tree.
* Count of Smaller Numbers After Self using a Fenwick Tree.

# 🗁 Summary

Tree problems involve hierarchical structures and commonly rely on DFS, BFS, recursion, and tree-specific invariants.

Important techniques include:

* Preorder, inorder, postorder, and level-order traversal.
* Height and diameter calculation.
* BST validation and searching.
* Lowest Common Ancestor.
* Root-to-leaf path analysis.
* Tree construction and serialization.
* Balanced-tree operations.
* Trie-based prefix searching.
* Segment Tree range queries.
* Fenwick Tree cumulative operations.

The most important skill is recognizing what information each node must calculate and selecting the traversal order that makes that calculation efficient.

With the completion of this section, the curriculum moves to **Heap**, a tree-based data structure designed for efficient access to minimum or maximum elements.
