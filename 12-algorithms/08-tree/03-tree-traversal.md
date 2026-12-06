# Tree Traversal

Tree traversal is the process of visiting every node in a tree data structure in a specific order.

Traversal algorithms are essential for searching, displaying, modifying, analyzing, and processing tree-based data.

For binary trees, the most common traversal techniques are:

* Preorder traversal.
* Inorder traversal.
* Postorder traversal.
* Level-order traversal.

The first three are depth-first search (DFS) techniques. Level-order traversal is a breadth-first search (BFS) technique.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What tree traversal means.
* The difference between DFS and BFS.
* How preorder, inorder, and postorder traversal work.
* How to implement recursive and iterative traversals.
* How level-order traversal works using a queue.
* How to calculate traversal complexity.
* When to choose each traversal technique.

# 🗁 Example Binary Tree

The following binary tree will be used throughout this document:

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
    C --> F["F"]
    C --> G["G"]
```

Its structure is:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Every traversal visits all seven nodes, but the visiting order differs.

# 🗁 Tree Traversal Categories

Tree traversal algorithms are generally divided into two categories.

**Depth-First Search (DFS)**

DFS explores one branch as deeply as possible before moving to another branch.

Common DFS orders:

* Preorder.
* Inorder.
* Postorder.

**Breadth-First Search (BFS)**

BFS visits nodes level by level, starting from the root.

The most common binary-tree BFS technique is level-order traversal.

```mermaid
flowchart TD
    A["Tree Traversal"]
    A --> B["Depth-First Search"]
    A --> C["Breadth-First Search"]
    B --> D["Preorder"]
    B --> E["Inorder"]
    B --> F["Postorder"]
    C --> G["Level Order"]
```

# 🗁 Preorder Traversal

Preorder traversal visits nodes in this order:

1. Visit the current node.
2. Traverse the left subtree.
3. Traverse the right subtree.

The pattern is:

\[
Root \rightarrow Left \rightarrow Right
\]

For the example tree:

```mermaid
flowchart TD
    A["A"] --> B["B"]
    A --> C["C"]
    B --> D["D"]
    B --> E["E"]
    C --> F["F"]
    C --> G["G"]

    linkStyle default stroke-width:2px
```

Preorder output:

```text
A → B → D → E → C → F → G
```

# 🗁 Recursive Preorder Implementation

```typescript
class BinaryTreeNode<T> {
  constructor(
    public value: T,
    public left: BinaryTreeNode<T> | null = null,
    public right: BinaryTreeNode<T> | null = null
  ) {}
}

function preorder<T>(
  root: BinaryTreeNode<T> | null,
  result: T[] = []
): T[] {
  if (root === null) {
    return result;
  }

  result.push(root.value);

  preorder(root.left, result);
  preorder(root.right, result);

  return result;
}
```

Example:

```typescript
const root = new BinaryTreeNode("A");

root.left = new BinaryTreeNode("B");
root.right = new BinaryTreeNode("C");

root.left.left = new BinaryTreeNode("D");
root.left.right = new BinaryTreeNode("E");

root.right.left = new BinaryTreeNode("F");
root.right.right = new BinaryTreeNode("G");

console.log(preorder(root));

// ["A", "B", "D", "E", "C", "F", "G"]
```

**Complexity:**

* Time: O(n), because every node is visited once.
* Auxiliary space: O(h) for the recursive call stack.
* Output space: O(n), when storing the traversal result.

# 🗁 Iterative Preorder Implementation

Preorder can also be implemented using an explicit stack.

The stack follows the Last In, First Out (LIFO) principle.

To process the left subtree first, push the right child before the left child.

```typescript
function preorderIterative<T>(
  root: BinaryTreeNode<T> | null
): T[] {
  if (root === null) {
    return [];
  }

  const result: T[] = [];
  const stack: BinaryTreeNode<T>[] = [root];

  while (stack.length > 0) {
    const current = stack.pop()!;

    result.push(current.value);

    if (current.right !== null) {
      stack.push(current.right);
    }

    if (current.left !== null) {
      stack.push(current.left);
    }
  }

  return result;
}
```

The right child is pushed first because the left child must be processed first.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h) for a balanced tree in the typical traversal bound, but O(n) in the worst case for a skewed tree or a tree with a wide pending stack.
* Output space: O(n).

# 🗁 Inorder Traversal

Inorder traversal visits nodes in this order:

1. Traverse the left subtree.
2. Visit the current node.
3. Traverse the right subtree.

The pattern is:

\[
Left \rightarrow Root \rightarrow Right
\]

For the example tree:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Inorder output:

```text
D → B → E → A → F → C → G
```

In a binary search tree, inorder traversal visits values in ascending order when the BST uses the conventional ordering invariant and unique keys.

An ordinary binary tree does not guarantee sorted output.

# 🗁 Recursive Inorder Implementation

```typescript
function inorder<T>(
  root: BinaryTreeNode<T> | null,
  result: T[] = []
): T[] {
  if (root === null) {
    return result;
  }

  inorder(root.left, result);

  result.push(root.value);

  inorder(root.right, result);

  return result;
}
```

Example:

```typescript
console.log(inorder(root));

// ["D", "B", "E", "A", "F", "C", "G"]
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).
* Output space: O(n), when storing the result.

# 🗁 Iterative Inorder Implementation

Iterative inorder traversal uses a stack to simulate recursive calls.

The algorithm:

1. Keep moving left and pushing nodes onto the stack.
2. When there is no left child, pop and visit a node.
3. Move to its right child.
4. Repeat until both the current node and stack are empty.

```typescript
function inorderIterative<T>(
  root: BinaryTreeNode<T> | null
): T[] {
  const result: T[] = [];
  const stack: BinaryTreeNode<T>[] = [];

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

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h) for a balanced tree, O(n) in the worst case.
* Output space: O(n).

# 🗁 Postorder Traversal

Postorder traversal visits nodes in this order:

1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the current node.

The pattern is:

\[
Left \rightarrow Right \rightarrow Root
\]

For the example tree:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Postorder output:

```text
D → E → B → F → G → C → A
```

Postorder is useful when child nodes must be processed before their parent.

Examples include:

* Deleting a tree.
* Calculating directory sizes.
* Evaluating expression trees.
* Computing subtree properties.

# 🗁 Recursive Postorder Implementation

```typescript
function postorder<T>(
  root: BinaryTreeNode<T> | null,
  result: T[] = []
): T[] {
  if (root === null) {
    return result;
  }

  postorder(root.left, result);
  postorder(root.right, result);

  result.push(root.value);

  return result;
}
```

Example:

```typescript
console.log(postorder(root));

// ["D", "E", "B", "F", "G", "C", "A"]
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(h).
* Output space: O(n), when storing the result.

# 🗁 Iterative Postorder Implementation

Postorder is slightly more complicated to implement iteratively because the parent must be processed after both children.

One approach uses two stacks:

```typescript
function postorderIterative<T>(
  root: BinaryTreeNode<T> | null
): T[] {
  if (root === null) {
    return [];
  }

  const firstStack: BinaryTreeNode<T>[] = [root];
  const secondStack: BinaryTreeNode<T>[] = [];

  while (firstStack.length > 0) {
    const current = firstStack.pop()!;

    secondStack.push(current);

    if (current.left !== null) {
      firstStack.push(current.left);
    }

    if (current.right !== null) {
      firstStack.push(current.right);
    }
  }

  const result: T[] = [];

  while (secondStack.length > 0) {
    result.push(secondStack.pop()!.value);
  }

  return result;
}
```

**Complexity:**

* Time: O(n).
* Auxiliary space: O(n) for the two stacks.
* Output space: O(n).

# 🗁 Level-Order Traversal

Level-order traversal visits nodes one level at a time, from left to right.

It uses Breadth-First Search (BFS).

For the example tree:

```text
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

Level-order output:

```text
A → B → C → D → E → F → G
```

The algorithm uses a queue because a queue follows the First In, First Out (FIFO) principle.

# 🗁 Level-Order Algorithm

The process is:

1. Add the root node to the queue.
2. Remove the front node.
3. Visit that node.
4. Add its left child if it exists.
5. Add its right child if it exists.
6. Repeat until the queue is empty.

```mermaid
flowchart TD
    A["Start"] --> B{"Root exists?"}
    B -->|No| C["Return empty result"]
    B -->|Yes| D["Enqueue root"]
    D --> E{"Queue empty?"}
    E -->|No| F["Dequeue front node"]
    F --> G["Visit node"]
    G --> H{"Left child exists?"}
    H -->|Yes| I["Enqueue left child"]
    H -->|No| J{"Right child exists?"}
    I --> J
    J -->|Yes| K["Enqueue right child"]
    J -->|No| E
    K --> E
    E -->|Yes| L["Finish"]
```

# 🗁 Level-Order Implementation

```typescript
function levelOrder<T>(
  root: BinaryTreeNode<T> | null
): T[] {
  if (root === null) {
    return [];
  }

  const result: T[] = [];
  const queue: BinaryTreeNode<T>[] = [root];

  let front = 0;

  while (front < queue.length) {
    const current = queue[front++];

    result.push(current.value);

    if (current.left !== null) {
      queue.push(current.left);
    }

    if (current.right !== null) {
      queue.push(current.right);
    }
  }

  return result;
}
```

Example:

```typescript
console.log(levelOrder(root));

// ["A", "B", "C", "D", "E", "F", "G"]
```

The implementation uses an index instead of repeatedly calling `shift()`. This avoids the element-shifting cost that can occur with array-based queues.

**Complexity:**

* Time: O(n), because every node is enqueued and dequeued once.
* Auxiliary space: O(w), where w is the maximum number of nodes at any level.
* Output space: O(n).

For a binary tree, the maximum width can be O(n).

# 🗁 Level-Order Traversal by Level

Sometimes applications need the result separated into individual levels instead of a single flat array.

For example:

```text
[
  ["A"],
  ["B", "C"],
  ["D", "E", "F", "G"]
]
```

Implementation:

```typescript
function levelOrderByLevel<T>(
  root: BinaryTreeNode<T> | null
): T[][] {
  if (root === null) {
    return [];
  }

  const result: T[][] = [];
  const queue: BinaryTreeNode<T>[] = [root];

  let front = 0;

  while (front < queue.length) {
    const levelSize = queue.length - front;
    const currentLevel: T[] = [];

    for (let i = 0; i < levelSize; i++) {
      const current = queue[front++];

      currentLevel.push(current.value);

      if (current.left !== null) {
        queue.push(current.left);
      }

      if (current.right !== null) {
        queue.push(current.right);
      }
    }

    result.push(currentLevel);
  }

  return result;
}
```

Example:

```typescript
console.log(levelOrderByLevel(root));

// [
//   ["A"],
//   ["B", "C"],
//   ["D", "E", "F", "G"]
// ]
```

The key is capturing `levelSize` before processing the current level. This prevents newly added children from being included in the same level.

**Complexity:**

* Time: O(n).
* Auxiliary space: O(w).
* Output space: O(n).

# 🗁 DFS vs BFS Comparison

| Feature | DFS | BFS |
|---|---|---|
| Exploration | Deep before wide | Level by level |
| Common structure | Stack or recursion | Queue |
| Binary tree methods | Preorder, inorder, postorder | Level order |
| Time complexity | O(n) | O(n) |
| Auxiliary space | O(h) recursively | O(w) |
| Useful for | Subtree processing | Level-based processing |

DFS and BFS both visit every reachable node once.

Their main difference is the order in which nodes are explored and the data structures used to manage pending work.

# 🗁 Traversal Complexity Summary

Let:

* `n` be the number of nodes.
* `h` be the height of the tree.
* `w` be the maximum width of the tree.

| Traversal | Time | Auxiliary Space |
|---|---|---|
| Recursive preorder | O(n) | O(h) |
| Iterative preorder | O(n) | O(n) worst case |
| Recursive inorder | O(n) | O(h) |
| Iterative inorder | O(n) | O(n) worst case |
| Recursive postorder | O(n) | O(h) |
| Iterative postorder with two stacks | O(n) | O(n) |
| Level order | O(n) | O(w) |

When the result is stored in an array, add O(n) output space.

# 🗁 When to Use Each Traversal

**Use preorder when:**

* You need to process a parent before its children.
* You want to serialize a tree with an appropriate null-marker format.
* You need to copy a tree structure.
* You are processing hierarchical configuration data.

**Use inorder when:**

* You are working with a binary search tree.
* You need values in sorted order from a conventional BST.
* You need to process left-subtree data before the current node and right-subtree data afterward.

**Use postorder when:**

* You need to process children before their parent.
* You are deleting a tree.
* You are evaluating expression trees.
* You need to calculate subtree results.

**Use level order when:**

* You need to process nodes level by level.
* You are implementing breadth-first search.
* You need to find the minimum depth of a tree.
* You need to display a tree by levels.
* You are processing nodes in increasing depth order.

# 🗁 Common Mistakes

* Confusing preorder, inorder, and postorder.
* Forgetting to check for `null` nodes.
* Pushing the left child before the right child in iterative preorder when using a LIFO stack.
* Using a stack when level-order traversal requires a queue.
* Assuming inorder traversal always produces sorted values.
* Processing newly enqueued children in the same level when implementing level-by-level traversal.
* Using `Array.shift()` repeatedly without considering its potential element-shifting cost.
* Ignoring recursion depth for highly skewed trees.

# 🗁 Best Practices

* Choose traversal based on the required processing order.
* Use recursion for concise DFS implementations when tree height is manageable.
* Use explicit stacks when you need iterative DFS.
* Use queues for level-order traversal.
* Avoid unnecessary traversal-result allocations when values can be processed directly.
* Keep traversal logic separate from application-specific processing.
* Test empty trees, single-node trees, balanced trees, and skewed trees.

# 🗁 Summary

Tree traversal provides systematic ways to visit every node in a tree.

The four fundamental binary-tree traversal techniques are:

| Technique | Visiting Order |
|---|---|
| Preorder | Root → Left → Right |
| Inorder | Left → Root → Right |
| Postorder | Left → Right → Root |
| Level order | Level by level, left to right |

DFS uses recursion or a stack, while BFS uses a queue.

All four standard traversal techniques require O(n) time because every node must be visited.

The next document covers **Binary Search Trees (BSTs)**, which introduce an ordering invariant that enables more efficient searching, insertion, and deletion.
