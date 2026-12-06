# Queue Problems

Queue problems are algorithmic challenges that use FIFO processing, double-ended operations, or priority-based ordering to solve practical computational problems.

Queues are especially useful when processing elements in arrival order, exploring graph levels, simulating systems, or maintaining a moving window.

Understanding common queue problems helps develop skills in:

* Breadth-first search.
* Graph traversal.
* Tree traversal.
* Sliding window algorithms.
* Scheduling and simulation.
* Shortest-path algorithms.
* Stream processing.
* Monotonic queue optimization.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Recognize when a queue is appropriate.
* Solve fundamental queue problems.
* Implement queue-based algorithms in TypeScript.
* Apply BFS to graphs and trees.
* Solve sliding-window problems.
* Understand circular queue and priority queue applications.
* Analyze time and space complexity.
* Identify common queue problem-solving patterns.

# 🗁 Queue Problem-Solving Fundamentals

Before solving queue problems, identify the processing order and the operations required.

### 🖆 Identify the Queue Pattern

| Problem Requirement | Suitable Structure |
|---|---|
| Process in arrival order | Standard Queue |
| Insert and remove at both ends | Deque |
| Find minimum or maximum in a window | Monotonic Deque |
| Process by priority | Priority Queue |
| Explore nodes level by level | Queue with BFS |
| Maintain bounded storage | Circular Queue |

### 🖆 General Problem-Solving Workflow

```mermaid id="p3v0ht"
flowchart TD
    A["Understand the Problem"] --> B["Identify Processing Order"]
    B --> C{"Which Queue Structure?"}
    C -->|FIFO| D["Standard Queue"]
    C -->|Both Ends| E["Deque"]
    C -->|Priority| F["Priority Queue"]
    C -->|Window Minimum/Maximum| G["Monotonic Deque"]
    D --> H["Design Algorithm"]
    E --> H
    F --> H
    G --> H
    H --> I["Implement in TypeScript"]
    I --> J["Test Edge Cases"]
    J --> K["Analyze Complexity"]
```

# 🗁 Reverse a Queue

Reversing a queue means changing the order of its elements so that the first element becomes the last.

For example:

```text id="9e2d8f"
Original Queue:

Front → [10] [20] [30] [40] ← Rear

Reversed Queue:

Front → [40] [30] [20] [10] ← Rear
```

### 🖆 Approach Using a Stack

A stack follows Last-In, First-Out (LIFO), which naturally reverses the order of elements.

Algorithm:

1. Remove every element from the queue.
2. Push each removed element onto a stack.
3. Pop each stack element.
4. Insert the popped element into the queue.

### 🖆 TypeScript Implementation

```typescript
function reverseQueue<T>(queue: T[]): T[] {
  const stack: T[] = [];

  while (queue.length > 0) {
    stack.push(queue.shift()!);
  }

  while (stack.length > 0) {
    queue.push(stack.pop()!);
  }

  return queue;
}

const queue = [10, 20, 30, 40];

console.log(reverseQueue(queue));
// [40, 30, 20, 10]
```

This example uses an array as a simplified queue. Removing from the front of a JavaScript array requires shifting elements, so it is not an efficient queue implementation for large inputs.

### 🖆 Complexity Analysis

Let \(n\) be the number of elements.

* Time complexity: O(n) for stack operations, excluding the cost of array shifting in this simplified implementation.
* Auxiliary space complexity: O(n).

For an efficient implementation, use a queue with O(1) dequeue operations.

# 🗁 Reverse the First K Elements of a Queue

Given a queue and an integer \(k\), reverse only its first \(k\) elements while preserving the relative order of the remaining elements.

Example:

```text id="h5y9tw"
Input Queue:

Front → [10] [20] [30] [40] [50] ← Rear

k = 3

Output Queue:

Front → [30] [20] [10] [40] [50] ← Rear
```

### 🖆 Approach Using a Stack

1. Remove the first \(k\) elements.
2. Push them onto a stack.
3. Pop the stack and enqueue each element.
4. Move the remaining original elements behind the reversed section.

### 🖆 TypeScript Implementation

```typescript
function reverseFirstK<T>(
  values: T[],
  k: number
): T[] {
  if (
    !Number.isInteger(k) ||
    k < 0 ||
    k > values.length
  ) {
    throw new Error("Invalid k value.");
  }

  const queue = [...values];
  const stack: T[] = [];

  for (let i = 0; i < k; i++) {
    stack.push(queue.shift()!);
  }

  while (stack.length > 0) {
    queue.push(stack.pop()!);
  }

  const remaining = queue.length - (values.length - k);

  for (let i = 0; i < remaining; i++) {
    queue.push(queue.shift()!);
  }

  return queue;
}

console.log(
  reverseFirstK([10, 20, 30, 40, 50], 3)
);

// [30, 20, 10, 40, 50]
```

### 🖆 Complexity Analysis

* Time complexity: O(n) with a queue that supports O(1) dequeue.
* Auxiliary space complexity: O(k) for the stack, excluding the returned queue.

# 🗁 Generate Binary Numbers from 1 to N

Given a positive integer \(n\), generate the binary representation of every number from `1` to `n`.

Example:

```text id="0m0f8c"
Input: 5

Output:
1
10
11
100
101
```

### 🖆 Queue-Based Approach

Start with the binary string `"1"`.

For each generated binary number:

1. Remove the front string.
2. Add it to the result.
3. Append `"0"` to generate its left child.
4. Append `"1"` to generate its right child.
5. Insert both generated strings into the queue.

### 🖆 TypeScript Implementation

```typescript
function generateBinaryNumbers(n: number): string[] {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer.");
  }

  if (n === 0) {
    return [];
  }

  const queue: string[] = ["1"];
  const result: string[] = [];

  let front = 0;

  while (result.length < n) {
    const current = queue[front++];

    result.push(current);

    queue.push(current + "0");
    queue.push(current + "1");
  }

  return result;
}

console.log(generateBinaryNumbers(5));
// ["1", "10", "11", "100", "101"]
```

### 🖆 Complexity Analysis

Let \(n\) be the number of generated binary strings.

* Time complexity: O(n log n) in terms of total output characters.
* Auxiliary space complexity: O(n log n) for the generated strings.

The number of queue operations is O(n), but each generated string can contain O(log n) characters.

# 🗁 First Non-Repeating Character in a Stream

Given a stream of characters, find the first non-repeating character after each new character arrives.

Example:

```text id="c19x6b"
Input:
a a b c

Output:
a # b b
```

Explanation:

| Incoming Character | Non-Repeating Characters | Result |
|---|---|---|
| a | a | a |
| a | None | # |
| b | b | b |
| c | b, c | b |

### 🖆 Queue-Based Approach

Maintain:

* A queue of candidate characters.
* A frequency map of characters.

For each incoming character:

1. Increase its frequency.
2. Add it to the queue.
3. Remove characters from the front while their frequency is greater than one.
4. The front is the first non-repeating character.
5. If the queue is empty, return `#`.

### 🖆 TypeScript Implementation

```typescript
function firstNonRepeating(
  stream: string
): string[] {
  const frequency = new Map<string, number>();
  const queue: string[] = [];
  const result: string[] = [];

  let front = 0;

  for (const character of stream) {
    frequency.set(
      character,
      (frequency.get(character) ?? 0) + 1
    );

    queue.push(character);

    while (
      front < queue.length &&
      (frequency.get(queue[front]) ?? 0) > 1
    ) {
      front++;
    }

    result.push(
      front < queue.length
        ? queue[front]
        : "#"
    );

    if (front > 1024 && front * 2 > queue.length) {
      queue.splice(0, front);
      front = 0;
    }
  }

  return result;
}

console.log(firstNonRepeating("aabc"));
// ["a", "#", "b", "b"]
```

### 🖆 Complexity Analysis

Let \(n\) be the number of characters.

* Time complexity: O(n) expected.
* Auxiliary space complexity: O(n).

Each character is inserted once and removed from the candidate queue at most once.

# 🗁 Implement a Stack Using Queues

A stack follows LIFO, while a queue follows FIFO.

The challenge is to implement stack operations using queue operations.

Required operations:

* `push()`
* `pop()`
* `top()`
* `isEmpty()`

### 🖆 Approach Using Two Queues

Maintain two queues:

* `primary`: Stores the current stack elements.
* `secondary`: Temporarily stores elements during removal.

For `push()`:

1. Insert the new element into the secondary queue.
2. Move all primary elements into the secondary queue.
3. Swap the queues.

For `pop()`:

* Remove the front element from the primary queue.

This makes push O(n) and pop O(1).

### 🖆 TypeScript Implementation

```typescript
class StackUsingQueues<T> {
  private primary: T[] = [];
  private secondary: T[] = [];

  push(value: T): void {
    this.secondary.push(value);

    while (this.primary.length > 0) {
      this.secondary.push(this.primary.shift()!);
    }

    [this.primary, this.secondary] = [
      this.secondary,
      this.primary
    ];
  }

  pop(): T | undefined {
    return this.primary.shift();
  }

  top(): T | undefined {
    return this.primary[0];
  }

  isEmpty(): boolean {
    return this.primary.length === 0;
  }

  size(): number {
    return this.primary.length;
  }
}
```

The array-based example demonstrates the ordering strategy. For production use, replace front-removing arrays with an O(1) queue implementation.

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Push | O(n) |
| Pop | O(1) |
| Top | O(1) |
| Is Empty | O(1) |

Auxiliary space complexity:

\[
O(n)
\]

# 🗁 Implement a Queue Using Stacks

A queue follows FIFO, while a stack follows LIFO.

The challenge is to implement queue operations using stacks.

Required operations:

* `enqueue()`
* `dequeue()`
* `peek()`
* `isEmpty()`

### 🖆 Approach Using Two Stacks

Maintain:

* `inputStack`: Receives new elements.
* `outputStack`: Supplies elements for removal.

For enqueue:

* Push the new element onto the input stack.

For dequeue:

1. If the output stack is empty, transfer all elements from the input stack.
2. Pop the output stack.

The transfer reverses the insertion order, allowing FIFO behavior.

### 🖆 TypeScript Implementation

```typescript
class QueueUsingStacks<T> {
  private inputStack: T[] = [];
  private outputStack: T[] = [];

  enqueue(value: T): void {
    this.inputStack.push(value);
  }

  dequeue(): T | undefined {
    this.moveIfNeeded();

    return this.outputStack.pop();
  }

  peek(): T | undefined {
    this.moveIfNeeded();

    return this.outputStack[
      this.outputStack.length - 1
    ];
  }

  isEmpty(): boolean {
    return (
      this.inputStack.length === 0 &&
      this.outputStack.length === 0
    );
  }

  size(): number {
    return (
      this.inputStack.length +
      this.outputStack.length
    );
  }

  private moveIfNeeded(): void {
    if (this.outputStack.length > 0) {
      return;
    }

    while (this.inputStack.length > 0) {
      this.outputStack.push(
        this.inputStack.pop()!
      );
    }
  }
}
```

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) amortized |
| Peek | O(1) amortized |
| Is Empty | O(1) |
| Size | O(1) |

A single dequeue may take O(n) when transferring elements, but each element is transferred at most once.

# 🗁 Sliding Window Maximum

Given an integer array and a window size \(k\), find the maximum element in every contiguous window.

Example:

```text id="p9z5jq"
Input:
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3

Output:
[3, 3, 5, 5, 6, 7]
```

### 🖆 Monotonic Deque Approach

Maintain indices in a decreasing deque.

For each index:

1. Remove indices outside the current window.
2. Remove indices whose values are less than or equal to the current value.
3. Insert the current index.
4. Once the first complete window is formed, read the maximum from the front.

### 🖆 TypeScript Implementation

```typescript
function maxSlidingWindow(
  nums: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > nums.length
  ) {
    throw new Error("Invalid window size.");
  }

  const deque: number[] = [];
  const result: number[] = [];

  let front = 0;

  for (let i = 0; i < nums.length; i++) {
    const start = i - k + 1;

    while (
      front < deque.length &&
      deque[front] < start
    ) {
      front++;
    }

    while (
      front < deque.length &&
      nums[deque[deque.length - 1]] <= nums[i]
    ) {
      deque.pop();
    }

    deque.push(i);

    if (i >= k - 1) {
      result.push(nums[deque[front]]);
    }

    if (front > 1024 && front * 2 > deque.length) {
      deque.splice(0, front);
      front = 0;
    }
  }

  return result;
}
```

### 🖆 Complexity Analysis

* Time complexity: O(n) amortized.
* Auxiliary space complexity: O(k).

# 🗁 Sliding Window Minimum

Given an array and a window size \(k\), find the minimum element in each contiguous window.

Example:

```text id="x4b2rz"
Input:
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3

Output:
[-1, -3, -3, -3, 3, 3]
```

### 🖆 Monotonic Deque Approach

Maintain indices in an increasing deque.

For each index:

1. Remove expired indices from the front.
2. Remove indices with values greater than or equal to the current value.
3. Insert the current index.
4. Read the minimum from the front when the window is complete.

### 🖆 TypeScript Implementation

```typescript
function minSlidingWindow(
  nums: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k <= 0 ||
    k > nums.length
  ) {
    throw new Error("Invalid window size.");
  }

  const deque: number[] = [];
  const result: number[] = [];

  let front = 0;

  for (let i = 0; i < nums.length; i++) {
    const start = i - k + 1;

    while (
      front < deque.length &&
      deque[front] < start
    ) {
      front++;
    }

    while (
      front < deque.length &&
      nums[deque[deque.length - 1]] >= nums[i]
    ) {
      deque.pop();
    }

    deque.push(i);

    if (i >= k - 1) {
      result.push(nums[deque[front]]);
    }

    if (front > 1024 && front * 2 > deque.length) {
      deque.splice(0, front);
      front = 0;
    }
  }

  return result;
}
```

### 🖆 Complexity Analysis

* Time complexity: O(n) amortized.
* Auxiliary space complexity: O(k).

# 🗁 Number of Recent Calls

Design a data structure that records incoming requests and returns the number of requests received within the last 3000 milliseconds.

Each request arrives with a timestamp.

Example:

```text id="b4bdpz"
ping(1)    → 1
ping(100)  → 2
ping(3001) → 3
ping(3002) → 3
```

A request is counted when its timestamp is within the inclusive interval:

\[
[t - 3000,\ t]
\]

where \(t\) is the current timestamp.

### 🖆 Queue-Based Approach

Maintain timestamps in increasing order.

For each new request:

1. Add its timestamp to the queue.
2. Remove timestamps smaller than `currentTime - 3000`.
3. Return the number of remaining timestamps.

### 🖆 TypeScript Implementation

```typescript
class RecentCounter {
  private readonly requests: number[] = [];
  private front = 0;

  ping(timestamp: number): number {
    this.requests.push(timestamp);

    const lowerBound = timestamp - 3000;

    while (
      this.front < this.requests.length &&
      this.requests[this.front] < lowerBound
    ) {
      this.front++;
    }

    if (
      this.front > 1024 &&
      this.front * 2 > this.requests.length
    ) {
      this.requests.splice(0, this.front);
      this.front = 0;
    }

    return this.requests.length - this.front;
  }
}

const counter = new RecentCounter();

console.log(counter.ping(1));    // 1
console.log(counter.ping(100));  // 2
console.log(counter.ping(3001)); // 3
console.log(counter.ping(3002)); // 3
```

### 🖆 Complexity Analysis

Assuming timestamps arrive in non-decreasing order:

* Time complexity: O(1) amortized per request.
* Auxiliary space complexity: O(r), where \(r\) is the number of requests in the active time window, plus temporary storage before compaction.

# 🗁 Rotting Oranges

Given a grid containing:

* `0`: Empty cell.
* `1`: Fresh orange.
* `2`: Rotten orange.

Every minute, rotten oranges infect adjacent fresh oranges in the four cardinal directions.

Find the minimum number of minutes required to rot every fresh orange.

Return `-1` if some fresh oranges can never become rotten.

Example:

```text id="kq76tt"
Input:

[
  [2, 1, 1],
  [1, 1, 0],
  [0, 1, 1]
]

Output:
4
```

### 🖆 Multi-Source BFS Approach

All initially rotten oranges must be processed simultaneously.

Algorithm:

1. Find every rotten orange and add its coordinates to a queue.
2. Count all fresh oranges.
3. Process the queue level by level.
4. For every rotten orange, inspect its four neighboring cells.
5. Convert each fresh neighboring orange into a rotten orange.
6. Decrease the fresh count and add the newly rotten cell to the queue.
7. Increase elapsed time after processing a complete BFS level.
8. Return elapsed time if no fresh oranges remain; otherwise return `-1`.

### 🖆 TypeScript Implementation

```typescript
function orangesRotting(grid: number[][]): number {
  const rows = grid.length;

  if (rows === 0) {
    return 0;
  }

  const columns = grid[0].length;

  const directions = [
    [-1, 0],
    [1, 0],
    [0, -1],
    [0, 1]
  ];

  const queue: Array<[number, number]> = [];

  let front = 0;
  let fresh = 0;

  for (let row = 0; row < rows; row++) {
    for (let column = 0; column < columns; column++) {
      if (grid[row][column] === 2) {
        queue.push([row, column]);
      } else if (grid[row][column] === 1) {
        fresh++;
      }
    }
  }

  if (fresh === 0) {
    return 0;
  }

  let minutes = 0;

  while (front < queue.length) {
    const levelSize = queue.length - front;
    let rottedThisMinute = false;

    for (let i = 0; i < levelSize; i++) {
      const [row, column] = queue[front++];

      for (const [dr, dc] of directions) {
        const nextRow = row + dr;
        const nextColumn = column + dc;

        const isInside =
          nextRow >= 0 &&
          nextRow < rows &&
          nextColumn >= 0 &&
          nextColumn < columns;

        if (
          !isInside ||
          grid[nextRow][nextColumn] !== 1
        ) {
          continue;
        }

        grid[nextRow][nextColumn] = 2;
        fresh--;

        queue.push([nextRow, nextColumn]);
        rottedThisMinute = true;
      }
    }

    if (rottedThisMinute) {
      minutes++;
    }
  }

  return fresh === 0 ? minutes : -1;
}
```

### 🖆 Complexity Analysis

Let \(R\) be the number of rows and \(C\) the number of columns.

* Time complexity: O(R × C).
* Auxiliary space complexity: O(R × C).

Every cell is examined a constant number of times.

# 🗁 Binary Tree Level Order Traversal

Given the root of a binary tree, return its node values grouped by level from left to right.

Example:

```text id="4zj1na"
             3
           /   \
          9     20
               /  \
              15   7
```

Output:

```text id="kr6v5e"
[
  [3],
  [9, 20],
  [15, 7]
]
```

### 🖆 BFS Approach

A queue is ideal for level-order traversal.

Algorithm:

1. Insert the root node into the queue.
2. Record the number of nodes currently in the queue.
3. Process exactly that many nodes.
4. Add each node's value to the current level.
5. Insert its left and right children.
6. Repeat until the queue is empty.

### 🖆 TypeScript Implementation

```typescript
type TreeNode<T> = {
  value: T;
  left: TreeNode<T> | null;
  right: TreeNode<T> | null;
};

function levelOrder<T>(
  root: TreeNode<T> | null
): T[][] {
  if (!root) {
    return [];
  }

  const queue: TreeNode<T>[] = [root];
  const result: T[][] = [];

  let front = 0;

  while (front < queue.length) {
    const levelSize = queue.length - front;
    const level: T[] = [];

    for (let i = 0; i < levelSize; i++) {
      const node = queue[front++];

      level.push(node.value);

      if (node.left) {
        queue.push(node.left);
      }

      if (node.right) {
        queue.push(node.right);
      }
    }

    result.push(level);
  }

  return result;
}
```

### 🖆 Complexity Analysis

Let \(n\) be the number of tree nodes.

* Time complexity: O(n).
* Auxiliary space complexity: O(w), where \(w\) is the maximum width of the tree.

The returned result itself requires O(n) space.

# 🗁 Graph Breadth-First Search

Breadth-First Search (BFS) explores a graph level by level.

It starts from a source vertex and visits its immediate neighbors before exploring vertices farther away.

A queue controls the traversal order.

### 🖆 BFS Algorithm

1. Mark the starting vertex as visited.
2. Insert it into the queue.
3. Remove the front vertex.
4. Process its unvisited neighbors.
5. Mark each neighbor as visited before inserting it.
6. Continue until the queue becomes empty.

Marking a vertex as visited when it is enqueued prevents duplicate queue entries.

### 🖆 TypeScript Implementation

```typescript
function breadthFirstSearch(
  graph: Map<number, number[]>,
  start: number
): number[] {
  const visited = new Set<number>();
  const queue: number[] = [start];
  const result: number[] = [];

  let front = 0;

  visited.add(start);

  while (front < queue.length) {
    const current = queue[front++];

    result.push(current);

    for (const neighbor of graph.get(current) ?? []) {
      if (visited.has(neighbor)) {
        continue;
      }

      visited.add(neighbor);
      queue.push(neighbor);
    }
  }

  return result;
}
```

### 🖆 Usage Example

```typescript
const graph = new Map<number, number[]>([
  [0, [1, 2]],
  [1, [0, 3, 4]],
  [2, [0, 5]],
  [3, [1]],
  [4, [1, 5]],
  [5, [2, 4]]
]);

console.log(breadthFirstSearch(graph, 0));
// [0, 1, 2, 3, 4, 5]
```

### 🖆 Complexity Analysis

For an adjacency-list graph:

* Time complexity: O(V + E).
* Auxiliary space complexity: O(V).

Where:

* \(V\) is the number of vertices.
* \(E\) is the number of edges.

# 🗁 Shortest Path in an Unweighted Graph

In an unweighted graph, every edge has the same cost.

BFS can find the shortest path in terms of the number of edges.

Example:

```mermaid id="r4pjca"
flowchart LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- E((E))
    D --- F((F))
    E --- F
```

A shortest path from `A` to `F` is:

```text id="i5wnxk"
A → B → D → F
```

The path contains three edges.

### 🖆 BFS with Distance Tracking

Maintain a distance map.

When a vertex is discovered for the first time, its shortest distance is:

\[
distance[neighbor] = distance[current] + 1
\]

### 🖆 TypeScript Implementation

```typescript
function shortestPathUnweighted(
  graph: Map<number, number[]>,
  start: number,
  target: number
): number[] | null {
  const queue: number[] = [start];
  const visited = new Set<number>([start]);

  const parent = new Map<number, number>();

  let front = 0;

  while (front < queue.length) {
    const current = queue[front++];

    if (current === target) {
      const path = [target];
      let node = target;

      while (node !== start) {
        node = parent.get(node)!;
        path.push(node);
      }

      return path.reverse();
    }

    for (const neighbor of graph.get(current) ?? []) {
      if (visited.has(neighbor)) {
        continue;
      }

      visited.add(neighbor);
      parent.set(neighbor, current);
      queue.push(neighbor);
    }
  }

  return null;
}
```

### 🖆 Complexity Analysis

* Time complexity: O(V + E).
* Auxiliary space complexity: O(V).

# 🗁 Queue Problem Complexity Summary

| Problem | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Reverse Queue | O(n) with efficient queue | O(n) |
| Reverse First K Elements | O(n) | O(k) |
| Generate Binary Numbers | O(n log n) | O(n log n) |
| First Non-Repeating Character | O(n) expected | O(n) |
| Stack Using Two Queues | O(n) push, O(1) pop | O(n) |
| Queue Using Two Stacks | O(1) amortized per operation | O(n) |
| Sliding Window Maximum | O(n) | O(k) |
| Sliding Window Minimum | O(n) | O(k) |
| Number of Recent Calls | O(1) amortized per call | O(r) |
| Rotting Oranges | O(R × C) | O(R × C) |
| Binary Tree Level Order | O(n) | O(w) |
| Graph BFS | O(V + E) | O(V) |
| Unweighted Shortest Path | O(V + E) | O(V) |

The complexities assume efficient queue operations. Using `Array.shift()` for every dequeue can introduce additional element-shifting costs.

# 🗁 Common Queue Problem-Solving Mistakes

### 🖆 Using Array Shift for Large Queues

JavaScript and TypeScript arrays do not provide a guaranteed O(1) front-removal operation.

Repeatedly calling `shift()` can make an otherwise linear algorithm quadratic.

Use a head pointer, circular buffer, or dedicated queue implementation.

### 🖆 Marking BFS Nodes as Visited Too Late

Mark nodes as visited when they are inserted into the queue.

Otherwise, the same node may be inserted multiple times through different neighbors.

### 🖆 Incorrect BFS Level Processing

When processing tree levels or graph layers, capture the queue size at the beginning of each level.

Newly enqueued nodes belong to the next level.

### 🖆 Forgetting Empty Inputs

Consider:

* Empty arrays.
* Empty queues.
* Missing tree roots.
* Empty graphs.
* Invalid window sizes.

### 🖆 Incorrect Window Expiration

For a window of size \(k\) ending at index \(i\), the valid range is:

\[
[i-k+1,\ i]
\]

Indices smaller than \(i-k+1\) must be removed.

### 🖆 Confusing Priority Queues with FIFO Queues

A priority queue does not necessarily process elements in insertion order.

Use a standard queue when arrival order matters.

# 🗁 Testing and Edge Cases

Queue-based algorithms should be tested with different input conditions.

### 🖆 General Queue Tests

* Empty queue.
* Single-element queue.
* Multiple elements.
* Repeated insertion and deletion.
* Alternating front and rear operations.
* Queue overflow.
* Queue underflow.
* Circular wrap-around.

### 🖆 Sliding Window Tests

* Window size equal to one.
* Window size equal to array length.
* All values equal.
* Strictly increasing values.
* Strictly decreasing values.
* Negative values.
* Duplicate maximum or minimum values.
* Invalid window sizes.

### 🖆 BFS Tests

* Single vertex.
* Disconnected graph.
* Cyclic graph.
* Multiple shortest paths.
* Unreachable target.
* Tree with one node.
* Tree with only left children.
* Tree with only right children.

# 🗁 Practice Roadmap

### 🖆 Beginner

* Reverse a Queue.
* Generate Binary Numbers.
* First Non-Repeating Character in a Stream.
* Implement a Stack Using Queues.
* Implement a Queue Using Stacks.
* Number of Recent Calls.
* Binary Tree Level Order Traversal.

### 🖆 Intermediate

* Reverse the First K Elements of a Queue.
* Sliding Window Maximum.
* Sliding Window Minimum.
* Rotting Oranges.
* Shortest Path in an Unweighted Graph.
* Walls and Gates.
* Open the Lock.
* Number of Islands Using BFS.

### 🖆 Advanced

* Sliding Window Maximum with a Monotonic Deque.
* Shortest Subarray with Sum at Least K.
* Minimum Cost to Connect Points.
* Network Delay Time.
* Find the Shortest Path in a Binary Matrix.
* Word Ladder.
* Minimum Operations to Convert One State into Another.
* 0-1 BFS for Graphs with Zero and One Edge Weights.

# 🗁 Summary

Queue problems demonstrate how FIFO processing and double-ended operations can solve a wide range of algorithmic challenges.

Important takeaways:

* Standard queues are useful for FIFO processing.
* Stacks can reverse queue elements.
* Two stacks can implement a queue.
* Two queues can implement a stack.
* Monotonic deques efficiently solve sliding-window minimum and maximum problems.
* BFS uses queues to explore graphs and trees level by level.
* BFS finds shortest paths in unweighted graphs.
* Multi-source BFS handles problems with multiple starting points.
* Efficient queue implementations avoid repeated array shifting.
* Complexity analysis must include the actual cost of queue operations.

Queues are a fundamental tool in algorithm design, especially for graph traversal, scheduling, simulation, and sliding-window optimization.
