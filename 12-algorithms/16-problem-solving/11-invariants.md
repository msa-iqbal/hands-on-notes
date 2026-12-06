# Invariants

An invariant is a property or condition that remains true throughout the execution of an algorithm or during a sequence of state changes.

In algorithm design, invariants help establish correctness. They provide a way to reason about what must remain true before, during, and after each operation.

An invariant is particularly useful when an algorithm modifies data incrementally. Instead of trying to understand every possible execution path, we identify a property that must always hold and prove that each operation preserves it.

Common examples include:

* A sorted prefix remains sorted during insertion sort.
* The search target, if present, remains inside the binary search interval.
* The sum of processed elements equals a maintained running total.
* A stack contains only elements that satisfy a particular ordering property.
* A graph traversal never marks a vertex as unvisited after discovering it.
* A sliding window always satisfies a specified constraint.

Invariants are essential for proving algorithm correctness, debugging complex loops, and designing reliable data structures.

# 🗁 Understanding Invariants

### 🖆 What Is an Invariant?

An invariant is a statement about the state of an algorithm that remains true whenever a particular execution condition is reached.

Consider an algorithm that calculates the sum of an array.

```typescript
function sumArray(numbers: number[]): number {
  let sum = 0;

  for (let index = 0; index < numbers.length; index++) {
    sum += numbers[index];
  }

  return sum;
}
```

A useful loop invariant is:

> Before each iteration, `sum` equals the sum of all elements processed so far.

More formally, before the iteration at index \(i\):

\[
sum=\sum_{j=0}^{i-1}numbers[j]
\]

When the loop finishes, every element has been processed, so:

\[
sum=\sum_{j=0}^{n-1}numbers[j]
\]

The invariant connects the intermediate state of the algorithm to the intended result.

### 🖆 Invariants and Correctness

An algorithm is correct when it produces the required result for every input satisfying its preconditions.

An invariant contributes to a correctness proof by establishing that:

1. The required property is true before execution begins.
2. Every operation preserves the property.
3. The property, together with the termination condition, implies the desired result.

This is commonly known as the initialization, maintenance, and termination structure of an invariant proof.

### 🖆 Invariant Versus Precondition and Postcondition

These concepts describe different parts of program correctness.

| Concept | Meaning |
|---|---|
| Precondition | What must be true before execution |
| Invariant | What must remain true during execution |
| Postcondition | What must be true after successful execution |

For example, consider binary search.

* Precondition: The input array is sorted.
* Invariant: If the target exists, it remains inside the current search interval.
* Postcondition: The algorithm returns a valid target index or `-1` when the target is absent.

A precondition establishes the environment in which an algorithm is valid. An invariant describes a property preserved during execution. A postcondition describes the required final result.

# 🗁 Loop Invariants

### 🖆 Definition

A loop invariant is a condition that remains true at a defined point in every iteration of a loop.

It is one of the most common forms of invariant used in algorithm analysis.

A loop invariant must be stated precisely. It should identify:

* The program variables involved.
* The relationship between those variables.
* The point in the loop where the property is expected to hold.
* The relationship between the current state and the original input.

### 🖆 Initialization

Initialization proves that the invariant is true before the first loop iteration.

For a loop beginning at index `0`, the invariant must hold before processing the first element.

For example:

```typescript
let sum = 0;
```

Before processing any elements, the sum of the processed prefix is zero.

Therefore:

\[
sum=0=\sum_{j=0}^{-1}numbers[j]
\]

The empty prefix has a sum of zero.

### 🖆 Maintenance

Maintenance proves that if the invariant is true before an iteration, executing that iteration preserves it for the next iteration.

For the array-sum example:

```typescript
sum += numbers[index];
```

Before iteration `index`, assume:

\[
sum=\sum_{j=0}^{index-1}numbers[j]
\]

After adding the current element:

\[
sum=\sum_{j=0}^{index}numbers[j]
\]

The invariant therefore holds before the next iteration.

### 🖆 Termination

Termination connects the invariant to the loop's exit condition.

When the loop finishes, `index` equals the array length.

The invariant becomes:

\[
sum=\sum_{j=0}^{n-1}numbers[j]
\]

This is exactly the required result.

### 🖆 Invariant Proof Structure

```mermaid
flowchart TD
    A["Initialize algorithm state"] --> B["Initialization: invariant is true"]
    B --> C["Execute loop iteration"]
    C --> D["Maintenance: invariant remains true"]
    D --> E{"Loop continues?"}
    E -->|Yes| C
    E -->|No| F["Termination condition"]
    F --> G["Invariant implies required result"]
```

# 🗁 Invariant Examples

### 🖆 Array Traversal: Running Sum

Consider calculating the sum of an array.

```typescript
function sumArray(numbers: number[]): number {
  let sum = 0;

  for (let index = 0; index < numbers.length; index++) {
    sum += numbers[index];
  }

  return sum;
}
```

Invariant:

\[
sum=\sum_{j=0}^{index-1}numbers[j]
\]

Proof:

* Initialization: Before the first iteration, both sides equal zero.
* Maintenance: Adding `numbers[index]` extends the processed prefix by one element.
* Termination: When `index === numbers.length`, the sum contains every array element.

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Finding the Maximum Element

Consider finding the largest value in a non-empty array.

```typescript
function findMaximum(numbers: number[]): number {
  if (numbers.length === 0) {
    throw new Error("Array must not be empty");
  }

  let maximum = numbers[0];

  for (let index = 1; index < numbers.length; index++) {
    if (numbers[index] > maximum) {
      maximum = numbers[index];
    }
  }

  return maximum;
}
```

Invariant:

> Before each iteration, `maximum` is the largest element in the processed prefix.

Formally:

\[
maximum=\max(numbers[0\ldots index-1])
\]

Maintenance:

* If the current element is larger, update `maximum`.
* Otherwise, the existing maximum remains valid.

At termination, the processed prefix contains the entire array.

Therefore, `maximum` is the maximum element of the input.

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Binary Search Invariant

Binary search repeatedly reduces a sorted search interval.

```typescript
function binarySearch(
  numbers: number[],
  target: number
): number {
  let left = 0;
  let right = numbers.length - 1;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);
    const value = numbers[middle];

    if (value === target) {
      return middle;
    }

    if (value < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

Invariant:

> If the target exists in the array, at least one occurrence remains inside the inclusive interval `[left, right]`.

Maintenance:

* If `numbers[middle]` equals the target, the algorithm returns a valid index.
* If the middle value is smaller than the target, sorted order proves that no index at or before `middle` can contain it.
* If the middle value is larger, sorted order proves that no index at or after `middle` can contain it.

Each update preserves the possibility that the target exists inside the remaining interval.

Termination:

When `left > right`, the interval is empty. Since the invariant says any existing target must be inside the interval, the target cannot exist.

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

### 🖆 Insertion Sort Invariant

Insertion sort maintains a sorted prefix while inserting each new element into its correct position.

```typescript
function insertionSort(numbers: number[]): number[] {
  const result = [...numbers];

  for (let index = 1; index < result.length; index++) {
    const current = result[index];
    let position = index - 1;

    while (
      position >= 0 &&
      result[position] > current
    ) {
      result[position + 1] = result[position];
      position--;
    }

    result[position + 1] = current;
  }

  return result;
}
```

Invariant:

> Before each outer-loop iteration, the prefix `result[0...index-1]` is sorted and contains exactly the elements originally present in that prefix.

Maintenance:

1. Store the current element.
2. Shift larger elements one position to the right.
3. Insert the stored element into the resulting gap.

The prefix becomes sorted and contains the same elements as before the iteration, plus the newly processed element.

Termination:

When the outer loop finishes, the sorted prefix contains the entire array.

Complexity:

* Best-case time: O(n).
* Average-case time: O(n²).
* Worst-case time: O(n²).
* Auxiliary space: O(n) for the copied array.

The sorting operation itself uses O(1) auxiliary space beyond the output copy.

# 🗁 Data Structure Invariants

### 🖆 Stack Invariant

A stack follows Last-In, First-Out (LIFO) ordering.

Its invariant can be stated as:

> Every element removed by `pop` is the most recently inserted element that has not already been removed.

Consider a stack implemented using an array:

```typescript
class Stack<T> {
  private items: T[] = [];

  push(value: T): void {
    this.items.push(value);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  get size(): number {
    return this.items.length;
  }
}
```

The underlying array order represents insertion order from bottom to top.

The last array element is always the top of the stack.

The invariant is preserved because:

* `push` adds an element at the top.
* `pop` removes the top element.
* `peek` reads the top without changing the structure.

### 🖆 Queue Invariant

A queue follows First-In, First-Out (FIFO) ordering.

Its invariant is:

> Elements are removed in the same order in which they were inserted.

For a queue implemented using an array and two indices:

```typescript
class Queue<T> {
  private items: T[] = [];
  private head = 0;

  enqueue(value: T): void {
    this.items.push(value);
  }

  dequeue(): T | undefined {
    if (this.head >= this.items.length) {
      return undefined;
    }

    const value = this.items[this.head];
    this.head++;

    if (this.head === this.items.length) {
      this.items = [];
      this.head = 0;
    }

    return value;
  }

  get size(): number {
    return this.items.length - this.head;
  }
}
```

The invariant is maintained because `head` always identifies the earliest element that has not been removed.

This implementation has amortized O(1) enqueue and dequeue operations, excluding the occasional array reset, which is also O(1).

### 🖆 Binary Search Tree Invariant

A Binary Search Tree (BST) maintains an ordering property.

For every node:

* Values in the left subtree are smaller than the node's value.
* Values in the right subtree are larger than the node's value.

This version assumes unique keys.

```mermaid
flowchart TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    C --> F["60"]
    C --> G["80"]
```

The invariant makes efficient search possible because each comparison eliminates one subtree.

A BST insertion must preserve this ordering property.

If insertion places a value in the wrong subtree, the data structure no longer satisfies its invariant.

For a balanced BST:

* Search: O(log n).
* Insertion: O(log n).
* Deletion: O(log n).

For an unbalanced BST, these operations can degrade to O(n).

### 🖆 Heap Invariant

A binary heap maintains the heap-order property.

For a min-heap:

> Every parent node has a value less than or equal to the values of its children.

For a max-heap:

> Every parent node has a value greater than or equal to the values of its children.

Example min-heap:

```mermaid
flowchart TD
    A["5"] --> B["10"]
    A --> C["8"]
    B --> D["20"]
    B --> E["15"]
    C --> F["12"]
```

Insertion and extraction must preserve the heap invariant through upward or downward adjustments.

A binary heap provides:

* Peek: O(1).
* Insert: O(log n).
* Extract minimum or maximum: O(log n).

### 🖆 Disjoint Set Union Invariant

A Disjoint Set Union (DSU) maintains a partition of elements into disjoint components.

Its invariant is:

> Every element belongs to exactly one component, and all elements in the same component share the same representative.

Operations such as `find` and `union` must preserve this partition structure.

With path compression and union by rank or size, operations have nearly constant amortized complexity:

\[
O(\alpha(n))
\]

where \(\alpha(n)\) is the inverse Ackermann function.

# 🗁 Algorithm-Specific Invariants

### 🖆 Two Pointers Invariant

Two-pointer algorithms maintain a relationship between two indices.

For example, consider checking whether a sorted array contains two values whose sum equals a target.

```typescript
function hasPairWithSum(
  numbers: number[],
  target: number
): boolean {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      return true;
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return false;
}
```

Invariant:

> If a valid pair exists, at least one valid pair remains within the current interval.

Maintenance:

* If the current sum is too small, the left value cannot form the target with any value at or before the current right pointer.
* If the current sum is too large, the right value cannot form the target with any value at or after the current left pointer.

The sorted-order precondition is essential for this proof.

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

### 🖆 Sliding Window Invariant

Sliding window algorithms maintain a contiguous interval that satisfies a particular condition.

Consider finding the length of the longest substring without repeated characters.

```typescript
function longestUniqueSubstring(text: string): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < text.length; right++) {
    const character = text[right];
    const previousIndex = lastSeen.get(character);

    if (
      previousIndex !== undefined &&
      previousIndex >= left
    ) {
      left = previousIndex + 1;
    }

    lastSeen.set(character, right);

    maximumLength = Math.max(
      maximumLength,
      right - left + 1
    );
  }

  return maximumLength;
}
```

Invariant:

> The current window `[left, right]` contains no repeated characters.

Maintenance:

* If the new character has appeared inside the current window, move `left` beyond its previous occurrence.
* Update its most recent position.
* The resulting window contains unique characters.

The maximum length is updated only after the invariant has been restored.

Complexity:

* Time: O(n) expected.
* Auxiliary space: O(min(n, alphabet size)) for the character-position map.

This implementation iterates over UTF-16 code units. For Unicode code-point or grapheme-cluster semantics, the input representation must be adjusted.

### 🖆 Prefix Sum Invariant

A prefix sum stores cumulative totals.

For an array `numbers`, define:

\[
prefix[i]=\sum_{j=0}^{i-1}numbers[j]
\]

The invariant is:

> At each index `i`, `prefix[i]` equals the sum of all elements before `i`.

```typescript
function buildPrefixSum(numbers: number[]): number[] {
  const prefix = new Array<number>(numbers.length + 1);
  prefix[0] = 0;

  for (let index = 0; index < numbers.length; index++) {
    prefix[index + 1] =
      prefix[index] + numbers[index];
  }

  return prefix;
}
```

The invariant allows any inclusive range sum to be calculated:

\[
sum(left,right)=prefix[right+1]-prefix[left]
\]

The range must satisfy:

\[
0\leq left\leq right<n
\]

Complexity:

* Prefix construction: O(n).
* Range sum: O(1).
* Auxiliary space: O(n).

### 🖆 Graph Traversal Invariant

Graph traversal algorithms maintain information about discovered and processed vertices.

For breadth-first search (BFS), a useful invariant is:

> Every vertex already discovered has been enqueued, processed, or is currently represented in the traversal state, and its recorded distance is the shortest distance from the source in an unweighted graph.

```typescript
function bfsDistances(
  graph: Map<string, string[]>,
  start: string
): Map<string, number> {
  const distances = new Map<string, number>();
  const queue: string[] = [start];

  distances.set(start, 0);

  let head = 0;

  while (head < queue.length) {
    const vertex = queue[head++];

    for (const neighbor of graph.get(vertex) ?? []) {
      if (distances.has(neighbor)) {
        continue;
      }

      distances.set(
        neighbor,
        distances.get(vertex)! + 1
      );

      queue.push(neighbor);
    }
  }

  return distances;
}
```

The invariant is preserved because BFS processes vertices in nondecreasing distance order.

When a vertex is first discovered, its distance is therefore the shortest possible unweighted distance from the source.

Complexity:

* Time: O(V + E).
* Auxiliary space: O(V).

This assumes an adjacency-list graph and a finite graph with a consistent vertex representation.

# 🗁 Invariants in Mathematical Proofs

### 🖆 Mathematical Induction

Loop invariant proofs closely resemble mathematical induction.

Both use:

* A base case.
* An inductive step.
* A conclusion for all relevant iterations.

The relationship can be expressed as:

| Loop invariant proof | Mathematical induction |
|---|---|
| Initialization | Base case |
| Maintenance | Inductive step |
| Holds for every iteration | Holds for every natural number in the domain |

This connection explains why induction is a natural method for proving the correctness of iterative algorithms.

### 🖆 Correctness by Induction: Factorial

Consider calculating factorial iteratively.

```typescript
function factorial(n: number): bigint {
  if (!Number.isSafeInteger(n) || n < 0) {
    throw new Error("n must be a non-negative safe integer");
  }

  let result = 1n;

  for (let index = 1; index <= n; index++) {
    result *= BigInt(index);
  }

  return result;
}
```

Invariant:

> At the beginning of iteration `index`, `result` equals \((index-1)!\).

Initialization:

Before the first iteration:

\[
result=1=0!
\]

Maintenance:

Assume:

\[
result=(index-1)!
\]

The loop multiplies by `index`:

\[
result=(index-1)!\times index
\]

Therefore:

\[
result=index!
\]

Termination:

After the final iteration:

\[
result=n!
\]

The algorithm is correct for every supported non-negative input.

Complexity:

* Time: O(n) multiplications.
* Auxiliary space: O(1), excluding the representation cost of the growing BigInt result.

### 🖆 Loop Invariants and Hoare Logic

Hoare logic expresses program correctness using triples:

\[
\{P\}\ C\ \{Q\}
\]

Where:

* \(P\) is the precondition.
* \(C\) is the program statement.
* \(Q\) is the postcondition.

For a loop, an invariant \(I\) must satisfy:

\[
P\Rightarrow I
\]

\[
\{I\land condition\}\ body\ \{I\}
\]

At termination:

\[
I\land\neg condition\Rightarrow Q
\]

This formal structure provides a rigorous way to reason about loops and program state.

# 🗁 Designing Useful Invariants

### 🖆 Start With the Desired Result

Begin by identifying what the algorithm must produce.

Then ask:

* What information must be maintained to produce that result?
* What relationship should hold between the current state and the original input?
* What can be guaranteed after each iteration?

For example, to find the maximum value, the current maximum should represent the largest element processed so far.

### 🖆 Define the Exact Checkpoint

An invariant must specify when it holds.

Possible checkpoints include:

* Before every loop iteration.
* After every loop iteration.
* At the beginning of a recursive call.
* Before and after a data structure operation.
* At every node visited during traversal.

For binary search, an invariant commonly holds before each loop iteration.

For insertion sort, the sorted-prefix invariant is stated before each outer-loop iteration.

Changing the checkpoint changes the mathematical statement, so be precise.

### 🖆 Identify the State Variables

List the variables that represent the algorithm's state.

Examples:

| Algorithm | State variables |
|---|---|
| Binary search | `left`, `right`, `middle` |
| Sliding window | `left`, `right`, frequency map |
| Prefix sum | `index`, `prefix` |
| BFS | queue, visited set, distance map |
| Insertion sort | `index`, `position`, sorted prefix |
| Two pointers | `left`, `right` |

Describe how these variables relate to the original input.

### 🖆 Prove Every State Transition

For every operation, ask:

1. What was true before the operation?
2. What changes?
3. Why does the invariant remain true afterward?
4. Does the operation preserve all required constraints?

This is especially important when an algorithm updates multiple variables.

### 🖆 Connect the Invariant to Termination

An invariant alone does not prove that an algorithm is correct.

The termination condition must combine with the invariant to establish the required result.

For example, a binary search interval can remain valid forever if the pointers are never updated correctly.

A complete proof must establish both:

* Partial correctness: the algorithm produces the correct result if it terminates.
* Termination: the algorithm eventually finishes.

Together, these establish total correctness.

# 🗁 Common Invariant Mistakes

### 🖆 Writing a Vague Invariant

Weak statement:

> The array is partially sorted.

Better statement:

> Before iteration `i`, the prefix `array[0...i-1]` is sorted and contains exactly the elements originally present in that prefix.

A precise invariant should be testable and mathematically meaningful.

### 🖆 Proving Only Initialization

Showing that an invariant is true initially is insufficient.

It must also remain true after every iteration.

Always establish the maintenance step.

### 🖆 Ignoring the Exit Condition

A valid invariant does not automatically imply the desired output.

The termination condition must be combined with the invariant.

For example, a binary search interval being valid does not prove that a target was found. The empty-interval condition is what proves that an unsuccessful search can return `-1`.

### 🖆 Changing the Invariant Midway

An invariant must remain consistent throughout the proof.

Do not use one definition during initialization and a different definition during maintenance.

If the algorithm requires a different property at different checkpoints, state those properties explicitly.

### 🖆 Forgetting Preconditions

Many invariants depend on assumptions about the input.

Examples:

* Binary search requires sorted input.
* Two-pointer pair-sum search requires sorted input.
* A maximum-element algorithm requires a non-empty array if initialized from its first element.
* A fixed-size bitmask DP requires a supported number of elements.

Without these preconditions, a proof may be invalid.

### 🖆 Confusing an Invariant With a Desired Outcome

An invariant describes what remains true during execution.

The final result is usually established by combining the invariant with the termination condition.

For example:

* Invariant: The processed prefix is sorted.
* Termination: The entire array has been processed.
* Conclusion: The entire array is sorted.

# 🗁 Practical Invariant Checklist

### 🖆 Before Writing the Algorithm

* [ ] Identify the required result.
* [ ] Identify the algorithm's state variables.
* [ ] Define a property that should remain true.
* [ ] Specify the exact point where the property holds.
* [ ] Identify the required input preconditions.

### 🖆 During Correctness Analysis

* [ ] Prove initialization.
* [ ] Prove maintenance.
* [ ] Verify every state transition.
* [ ] Check boundary conditions.
* [ ] Prove that termination implies the desired result.
* [ ] Establish that the algorithm terminates.

### 🖆 During Debugging

* [ ] Check the invariant before the first iteration.
* [ ] Check it after every state update.
* [ ] Inspect pointer movement and index boundaries.
* [ ] Verify that no operation silently violates the invariant.
* [ ] Test empty, single-element, and boundary inputs where applicable.

# 🗁 Summary

An invariant is a property that remains true throughout a sequence of algorithmic operations.

Loop invariants are commonly proven using three steps:

* Initialization: establish that the invariant is initially true.
* Maintenance: prove that every iteration preserves it.
* Termination: combine the invariant with the exit condition to establish the desired result.

Invariants are useful for:

* Proving algorithm correctness.
* Understanding loops and recursive state.
* Maintaining data structure properties.
* Designing search and traversal algorithms.
* Detecting logic errors.
* Establishing formal program correctness.

A well-designed invariant makes an algorithm easier to reason about because it turns an evolving execution state into a precise property that can be checked and proven.
