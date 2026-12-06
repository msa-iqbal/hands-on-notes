# Heap Problems

Heap-based problems are common in algorithmic problem-solving because Heaps provide efficient access to the minimum or maximum element.

A Heap is particularly useful when a problem repeatedly requires selecting the smallest, largest, earliest, or highest-priority element from a changing collection.

This document explores common Heap problem patterns, their solutions, TypeScript implementations, and complexity analysis.

# 🗁 Why Practice Heap Problems?

Heaps are useful when a problem involves:

* Repeatedly finding the minimum or maximum element.
* Processing elements according to priority.
* Maintaining the top K elements.
* Finding the Kth largest or smallest element.
* Merging multiple sorted collections.
* Scheduling tasks or events.
* Maintaining a running median.
* Efficiently selecting the next candidate in a greedy algorithm.

Recognizing these patterns helps determine when a Heap is more appropriate than sorting or repeatedly scanning an array.

# 🗁 Heap Problem-Solving Patterns

| Pattern | Typical Data Structure | Common Complexity |
|---|---|---|
| Find minimum or maximum | Min-Heap / Max-Heap | O(1) peek |
| Top K largest | Min-Heap of size K | O(n log k) |
| Top K smallest | Max-Heap of size K | O(n log k) |
| Kth largest | Min-Heap of size K | O(n log k) |
| Kth smallest | Max-Heap of size K | O(n log k) |
| Merge K sorted arrays | Min-Heap | O(N log k) |
| Running median | Two Heaps | O(log n) insertion |
| Task scheduling | Priority Queue | O(log n) insertion |
| Smallest range across K lists | Min-Heap | O(N log k) |

Here:

* \(n\) represents the total number of input elements.
* \(k\) represents the number of selected elements or sorted collections.
* \(N\) represents the total number of elements across all collections.

# 🗁 Problem: Find the Kth Largest Element

**Problem**

Given an unsorted array of numbers and an integer `k`, return the Kth largest element.

Example:

```typescript
const numbers = [3, 2, 1, 5, 6, 4];
const k = 2;
```

Output:

```text
5
```

The sorted array in descending order is:

```text
[6, 5, 4, 3, 2, 1]
```

The second largest element is `5`.

**Approach: Min-Heap of Size K**

Maintain a Min-Heap containing at most K elements.

1. Insert each number into the Heap.
2. If the Heap contains more than K elements, remove its minimum.
3. After processing all elements, the Heap contains the K largest values.
4. Its root is the Kth largest element.

```typescript
function findKthLargest(
  numbers: number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k < 1 ||
    k > numbers.length
  ) {
    throw new RangeError("Invalid value of k.");
  }

  const heap = new BinaryHeap<number>(
    (a, b) => a - b
  );

  for (const number of numbers) {
    heap.insert(number);

    if (heap.size > k) {
      heap.extract();
    }
  }

  return heap.peek()!;
}
```

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Time | O(n log k) |
| Auxiliary Space | O(k) |

This approach is efficient when K is significantly smaller than the input size.

# 🗁 Problem: Find the Kth Smallest Element

**Problem**

Given an unsorted array and an integer `k`, find the Kth smallest element.

Example:

```typescript
const numbers = [7, 10, 4, 3, 20, 15];
const k = 3;
```

Output:

```text
7
```

**Approach: Max-Heap of Size K**

Maintain a Max-Heap containing the K smallest elements.

1. Insert each number.
2. If the Heap size exceeds K, remove its maximum.
3. The root contains the Kth smallest element.

```typescript
function findKthSmallest(
  numbers: number[],
  k: number
): number {
  if (
    !Number.isInteger(k) ||
    k < 1 ||
    k > numbers.length
  ) {
    throw new RangeError("Invalid value of k.");
  }

  const heap = new BinaryHeap<number>(
    (a, b) => b - a
  );

  for (const number of numbers) {
    heap.insert(number);

    if (heap.size > k) {
      heap.extract();
    }
  }

  return heap.peek()!;
}
```

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Time | O(n log k) |
| Auxiliary Space | O(k) |

# 🗁 Problem: Find the Top K Frequent Elements

**Problem**

Given an array of integers, return the K most frequently occurring elements.

Example:

```typescript
const numbers = [
  1, 1, 1, 2, 2, 3
];

const k = 2;
```

Output:

```text
[1, 2]
```

The frequencies are:

```text
1 → 3 occurrences
2 → 2 occurrences
3 → 1 occurrence
```

**Approach**

Use a Hash Map to count frequencies and a Min-Heap to maintain the K most frequent elements.

The Heap stores elements ordered by frequency.

```typescript
interface FrequencyItem {
  value: number;
  frequency: number;
}

function topKFrequent(
  numbers: number[],
  k: number
): number[] {
  if (
    !Number.isInteger(k) ||
    k < 0 ||
    k > new Set(numbers).size
  ) {
    throw new RangeError("Invalid value of k.");
  }

  if (k === 0) {
    return [];
  }

  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    frequencies.set(
      number,
      (frequencies.get(number) ?? 0) + 1
    );
  }

  const heap = new BinaryHeap<FrequencyItem>(
    (a, b) => {
      if (a.frequency !== b.frequency) {
        return a.frequency - b.frequency;
      }

      return a.value - b.value;
    }
  );

  for (const [value, frequency] of frequencies) {
    heap.insert({ value, frequency });

    if (heap.size > k) {
      heap.extract();
    }
  }

  const result: number[] = [];

  while (!heap.isEmpty()) {
    result.push(heap.extract()!.value);
  }

  return result.reverse();
}
```

For equal frequencies, this implementation uses the numeric value as a deterministic secondary ordering rule.

**Complexity Analysis**

Let \(m\) be the number of distinct elements.

| Operation | Complexity |
|---|---|
| Build frequency map | O(n) |
| Heap processing | O(m log k) |
| Extract K results | O(k log k) |
| Total Time | O(n + m log k) |
| Auxiliary Space | O(m + k) |

# 🗁 Problem: Merge K Sorted Arrays

**Problem**

Given K sorted arrays, merge them into one sorted array.

Example:

```typescript
const arrays = [
  [1, 4, 7],
  [2, 5, 8],
  [3, 6, 9]
];
```

Output:

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**Approach: Min-Heap**

Instead of comparing every element against all other elements, maintain a Min-Heap containing the smallest unprocessed element from each non-empty array.

Each Heap entry stores:

* The current value.
* The source array index.
* The position within that array.

```typescript
interface HeapEntry {
  value: number;
  arrayIndex: number;
  elementIndex: number;
}

function mergeKSortedArrays(
  arrays: number[][]
): number[] {
  const heap = new BinaryHeap<HeapEntry>(
    (a, b) => {
      if (a.value !== b.value) {
        return a.value - b.value;
      }

      if (a.arrayIndex !== b.arrayIndex) {
        return a.arrayIndex - b.arrayIndex;
      }

      return a.elementIndex - b.elementIndex;
    }
  );

  for (
    let arrayIndex = 0;
    arrayIndex < arrays.length;
    arrayIndex++
  ) {
    if (arrays[arrayIndex].length > 0) {
      heap.insert({
        value: arrays[arrayIndex][0],
        arrayIndex,
        elementIndex: 0
      });
    }
  }

  const result: number[] = [];

  while (!heap.isEmpty()) {
    const current = heap.extract()!;

    result.push(current.value);

    const nextIndex = current.elementIndex + 1;

    const sourceArray = arrays[current.arrayIndex];

    if (nextIndex < sourceArray.length) {
      heap.insert({
        value: sourceArray[nextIndex],
        arrayIndex: current.arrayIndex,
        elementIndex: nextIndex
      });
    }
  }

  return result;
}
```

**How It Works**

```mermaid
flowchart TD
    A["K Sorted Arrays"] --> B["Insert First Element of Each Non-empty Array"]
    B --> C["Min-Heap"]
    C --> D["Extract Minimum"]
    D --> E["Append to Result"]
    E --> F["Insert Next Element from Same Array"]
    F --> G{"Heap Empty?"}
    G -->|No| D
    G -->|Yes| H["Merged Sorted Array"]
```

**Complexity Analysis**

Let:

* \(k\) be the number of arrays.
* \(N\) be the total number of elements.

The Heap contains at most K elements.

| Metric | Complexity |
|---|---|
| Time | O(N log k) |
| Heap Space | O(k) |
| Result Space | O(N) |

The time complexity assumes \(k \geq 2\); a single sorted array can be returned directly.

# 🗁 Problem: Find the Median from a Data Stream

**Problem**

Design a data structure that accepts numbers one at a time and returns the median of all numbers received so far.

Example:

```text
Add 5 → Median: 5
Add 2 → Median: 3.5
Add 8 → Median: 5
Add 10 → Median: 6.5
```

**Approach: Two Heaps**

Use two Heaps:

* A Max-Heap stores the smaller half of the numbers.
* A Min-Heap stores the larger half of the numbers.

Maintain these conditions:

1. Every element in the smaller half is less than or equal to every element in the larger half.
2. The size difference between the Heaps is at most one.
3. If the number of elements is odd, the larger Heap contains one additional element.

The median can then be obtained from the roots.

```mermaid
flowchart TD
    A["Incoming Number"] --> B["Compare with Smaller Half"]
    B --> C["Insert into Appropriate Heap"]
    C --> D["Rebalance Heaps"]
    D --> E["Smaller Half: Max-Heap"]
    D --> F["Larger Half: Min-Heap"]
    E --> G["Read Root Values"]
    F --> G
    G --> H["Calculate Median"]
```

**TypeScript Implementation**

```typescript
class MedianFinder {
  private readonly lower = new BinaryHeap<number>(
    (a, b) => b - a
  );

  private readonly upper = new BinaryHeap<number>(
    (a, b) => a - b
  );

  addNumber(number: number): void {
    if (!Number.isFinite(number)) {
      throw new Error("Number must be finite.");
    }

    if (
      this.lower.isEmpty() ||
      number <= this.lower.peek()!
    ) {
      this.lower.insert(number);
    } else {
      this.upper.insert(number);
    }

    // Keep the larger half equal in size
    // or one element larger.
    if (this.lower.size > this.upper.size) {
      this.upper.insert(this.lower.extract()!);
    } else if (
      this.upper.size > this.lower.size + 1
    ) {
      this.lower.insert(this.upper.extract()!);
    }
  }

  findMedian(): number {
    if (this.upper.isEmpty()) {
      throw new Error("No numbers available.");
    }

    if (this.upper.size > this.lower.size) {
      return this.upper.peek()!;
    }

    return (
      this.lower.peek()! +
      this.upper.peek()!
    ) / 2;
  }
}
```

**Usage**

```typescript
const finder = new MedianFinder();

finder.addNumber(5);
console.log(finder.findMedian()); // 5

finder.addNumber(2);
console.log(finder.findMedian()); // 3.5

finder.addNumber(8);
console.log(finder.findMedian()); // 5

finder.addNumber(10);
console.log(finder.findMedian()); // 6.5
```

**Complexity Analysis**

| Operation | Complexity |
|---|---|
| Insert Number | O(log n) |
| Find Median | O(1) |
| Auxiliary Space | O(n) |

Two Heaps are particularly effective when median queries occur frequently between insertions.

# 🗁 Problem: Find the K Closest Points to the Origin

**Problem**

Given a list of points on a two-dimensional plane, return the K points closest to the origin \((0,0)\).

The Euclidean distance is:

\[
d = \sqrt{x^2+y^2}
\]

For comparison, the square root is unnecessary because it does not change the ordering.

Use squared distance:

\[
d^2 = x^2+y^2
\]

Example:

```typescript
const points = [
  [1, 3],
  [-2, 2],
  [5, 8],
  [0, 1]
];

const k = 2;
```

Output:

```text
[[0, 1], [-2, 2]]
```

**Approach: Max-Heap of Size K**

Maintain a Max-Heap containing the K closest points.

The root represents the farthest point among the selected K points.

If a closer point arrives, remove the current farthest point.

```typescript
type Point = [number, number];

function kClosest(
  points: Point[],
  k: number
): Point[] {
  if (
    !Number.isInteger(k) ||
    k < 0 ||
    k > points.length
  ) {
    throw new RangeError("Invalid value of k.");
  }

  const heap = new BinaryHeap<{
    point: Point;
    distance: number;
    index: number;
  }>(
    (a, b) => {
      if (a.distance !== b.distance) {
        return b.distance - a.distance;
      }

      return b.index - a.index;
    }
  );

  for (let index = 0; index < points.length; index++) {
    const point = points[index];

    const distance =
      point[0] ** 2 + point[1] ** 2;

    heap.insert({
      point,
      distance,
      index
    });

    if (heap.size > k) {
      heap.extract();
    }
  }

  const result: Point[] = [];

  while (!heap.isEmpty()) {
    result.push(heap.extract()!.point);
  }

  return result;
}
```

The returned points are not guaranteed to be sorted by distance.

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Time | O(n log k) |
| Auxiliary Space | O(k) |

# 🗁 Problem: Find the Smallest Range Covering K Sorted Lists

**Problem**

Given K sorted lists, find the smallest numerical range that contains at least one element from every list.

Example:

```typescript
const lists = [
  [4, 10, 15, 24, 26],
  [0, 9, 12, 20],
  [5, 18, 22, 30]
];
```

Output:

```text
[20, 24]
```

The range contains:

* `24` from the first list.
* `20` from the second list.
* `22` from the third list.

**Approach: Min-Heap**

Maintain one current element from each list.

Also maintain the maximum among the current elements.

At every iteration:

1. Extract the smallest current element.
2. Calculate the range between the smallest and current maximum.
3. Update the best range if the new range is smaller.
4. Advance the pointer in the list that supplied the smallest element.
5. Insert its next element into the Heap.
6. Update the current maximum.
7. Stop when one list is exhausted.

```typescript
interface RangeEntry {
  value: number;
  listIndex: number;
  elementIndex: number;
}

function smallestRange(
  lists: number[][]
): [number, number] {
  if (
    lists.length === 0 ||
    lists.some(list => list.length === 0)
  ) {
    throw new Error(
      "Every list must contain at least one element."
    );
  }

  const heap = new BinaryHeap<RangeEntry>(
    (a, b) => a.value - b.value
  );

  let currentMax = -Infinity;

  for (
    let listIndex = 0;
    listIndex < lists.length;
    listIndex++
  ) {
    const value = lists[listIndex][0];

    heap.insert({
      value,
      listIndex,
      elementIndex: 0
    });

    currentMax = Math.max(currentMax, value);
  }

  let bestStart = heap.peek()!.value;
  let bestEnd = currentMax;

  while (heap.size === lists.length) {
    const current = heap.extract()!;

    const currentMin = current.value;

    if (
      currentMax - currentMin <
      bestEnd - bestStart
    ) {
      bestStart = currentMin;
      bestEnd = currentMax;
    }

    const nextIndex = current.elementIndex + 1;

    const source = lists[current.listIndex];

    if (nextIndex >= source.length) {
      break;
    }

    const nextValue = source[nextIndex];

    heap.insert({
      value: nextValue,
      listIndex: current.listIndex,
      elementIndex: nextIndex
    });

    currentMax = Math.max(currentMax, nextValue);
  }

  return [bestStart, bestEnd];
}
```

**Complexity Analysis**

Let N be the total number of elements and K the number of lists.

| Metric | Complexity |
|---|---|
| Time | O(N log K) |
| Auxiliary Space | O(K) |

The algorithm processes each element at most once.

# 🗁 Problem: Task Scheduling with Priorities

**Problem**

Given tasks with different priorities, process the most important task first.

Example:

```typescript
interface Task {
  name: string;
  priority: number;
}

const tasks: Task[] = [
  { name: "Send Email", priority: 3 },
  { name: "Fix Server", priority: 1 },
  { name: "Generate Report", priority: 5 },
  { name: "Restart Database", priority: 2 }
];
```

**Approach**

Use a Min-Priority Queue when smaller values represent higher priority.

```typescript
function processTasks(tasks: Task[]): Task[] {
  const queue = new BinaryHeap<Task>(
    (a, b) => a.priority - b.priority
  );

  for (const task of tasks) {
    queue.insert(task);
  }

  const processed: Task[] = [];

  while (!queue.isEmpty()) {
    processed.push(queue.extract()!);
  }

  return processed;
}
```

Expected processing order:

```text
Fix Server
Restart Database
Send Email
Generate Report
```

**Complexity Analysis**

| Metric | Complexity |
|---|---|
| Build Heap | O(n) using bottom-up construction |
| Extract All Elements | O(n log n) |
| Total Time | O(n log n) |
| Auxiliary Space | O(n) |

This example demonstrates a common scheduling use case. A production scheduler may additionally need stable ordering, task cancellation, priority updates, and concurrency control.

# 🗁 Problem: Last Stone Weight

**Problem**

You are given an array of stone weights.

Repeatedly select the two heaviest stones:

* If both weights are equal, destroy both.
* If the weights differ, destroy the smaller stone and replace the larger one with their difference.
* If only one stone remains, return its weight.
* If no stones remain, return zero.

Example:

```typescript
const stones = [2, 7, 4, 1, 8, 1];
```

Output:

```text
1
```

**Approach: Max-Heap**

Use a Max-Heap to retrieve the two heaviest stones efficiently.

```typescript
function lastStoneWeight(
  stones: number[]
): number {
  const heap = new BinaryHeap<number>(
    (a, b) => b - a
  );

  for (const stone of stones) {
    if (!Number.isFinite(stone) || stone < 0) {
      throw new RangeError(
        "Stone weights must be non-negative finite numbers."
      );
    }

    heap.insert(stone);
  }

  while (heap.size > 1) {
    const first = heap.extract()!;
    const second = heap.extract()!;

    if (first !== second) {
      heap.insert(first - second);
    }
  }

  return heap.peek() ?? 0;
}
```

**Complexity Analysis**

Let N be the number of stones.

| Metric | Complexity |
|---|---|
| Time | O(n log n) |
| Auxiliary Space | O(n) |

There are at most \(n-1\) rounds, and each round performs a constant number of Heap operations.

# 🗁 Problem: Reorganize String

**Problem**

Given a string, rearrange its characters so that no two adjacent characters are identical.

Return an empty string if no valid arrangement exists.

Example:

```text
Input:  "aab"
Output: "aba"
```

Another example:

```text
Input:  "aaab"
Output: ""
```

**Approach: Max-Heap**

Use a Max-Heap to prioritize the character with the highest remaining frequency.

At each step:

1. Extract the most frequent available character.
2. Append it to the result.
3. Reinsert the previously selected character if it still has remaining occurrences.
4. Hold the newly selected character out of the Heap until the next iteration.

This prevents the same character from being selected consecutively.

```typescript
interface CharacterFrequency {
  character: string;
  frequency: number;
}

function reorganizeString(
  input: string
): string {
  const frequencies = new Map<string, number>();

  for (const character of input) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  const heap = new BinaryHeap<CharacterFrequency>(
    (a, b) => {
      if (a.frequency !== b.frequency) {
        return b.frequency - a.frequency;
      }

      return a.character.localeCompare(b.character);
    }
  );

  for (const [character, frequency] of frequencies) {
    heap.insert({ character, frequency });
  }

  let previous: CharacterFrequency | undefined;
  let result = "";

  while (!heap.isEmpty()) {
    const current = heap.extract()!;

    result += current.character;
    current.frequency--;

    if (previous && previous.frequency > 0) {
      heap.insert(previous);
    }

    previous = current.frequency > 0
      ? current
      : undefined;
  }

  return result.length === input.length
    ? result
    : "";
}
```

This implementation iterates over Unicode code points rather than UTF-16 code units. It does not perform grapheme-cluster segmentation, so visually combined characters may require additional handling.

**Complexity Analysis**

Let:

* \(n\) be the number of characters.
* \(m\) be the number of distinct characters.

| Metric | Complexity |
|---|---|
| Frequency Counting | O(n) |
| Heap Construction | O(m) |
| Heap Processing | O(n log m) |
| Total Time | O(n log m) |
| Auxiliary Space | O(m) |

The output string requires additional \(O(n)\) storage.

# 🗁 Choosing the Correct Heap

The direction of the Heap depends on what the algorithm needs to remove efficiently.

| Problem | Heap Type | Root Represents |
|---|---|---|
| Kth Largest | Min-Heap | Kth largest candidate |
| Kth Smallest | Max-Heap | Kth smallest candidate |
| Top K Frequent | Min-Heap | Least frequent selected item |
| K Closest Points | Max-Heap | Farthest selected point |
| Merge K Sorted Arrays | Min-Heap | Smallest current element |
| Running Median | Two Heaps | Boundary values |
| Last Stone Weight | Max-Heap | Heaviest stone |
| Reorganize String | Max-Heap | Most frequent available character |

The key is to identify which element should be removed when the Heap exceeds its required size or when the next processing step occurs.

# 🗁 Common Heap Problem-Solving Mistakes

* Using the wrong Heap type for the required ordering.
* Maintaining all elements when only K elements are needed.
* Forgetting to remove the least useful candidate when maintaining a bounded Heap.
* Comparing objects using the wrong property.
* Failing to handle duplicate values.
* Forgetting empty-input and invalid-K cases.
* Assuming Heap extraction returns a fully sorted sequence.
* Using a Heap when a linear-time counting or selection approach is more suitable.
* Forgetting that a two-Heap median algorithm must rebalance after every insertion.
* Ignoring tie-breaking requirements.
* Mutating values used by a comparator while they remain inside the Heap.

# 🗁 Heap Problem-Solving Strategy

Use the following workflow when evaluating a problem:

```mermaid
flowchart TD
    A["Read the Problem"] --> B{"Repeated Min or Max Selection?"}
    B -->|No| C["Consider Other Data Structures"]
    B -->|Yes| D{"Need Only Top K Elements?"}
    D -->|Yes| E["Use a Bounded Heap"]
    D -->|No| F{"Need Both Lower and Upper Halves?"}
    F -->|Yes| G["Use Two Heaps"]
    F -->|No| H{"Merging Sorted Collections?"}
    H -->|Yes| I["Use a Min-Heap"]
    H -->|No| J["Use a Priority Queue"]
    E --> K["Analyze Complexity"]
    G --> K
    I --> K
    J --> K
    C --> K
```

Before implementing a solution, identify:

* Which element must be selected next?
* Does the problem require a Min-Heap or Max-Heap?
* Can the Heap be limited to K elements?
* Are duplicate values possible?
* Does the problem require stable ordering?
* Are priorities static or can they change?
* What are the expected time and space constraints?

# 🗁 Further Practice Problems

The following problems provide additional practice with Heap patterns.

| Problem | Main Concept | Difficulty |
|---|---|---|
| Kth Largest Element in an Array | Bounded Min-Heap | Medium |
| Kth Smallest Element in an Array | Bounded Max-Heap | Medium |
| Top K Frequent Elements | Hash Map + Heap | Medium |
| Merge K Sorted Lists | Min-Heap | Hard |
| Find Median from Data Stream | Two Heaps | Hard |
| K Closest Points to Origin | Bounded Max-Heap | Medium |
| Smallest Range Covering Elements from K Lists | Min-Heap | Hard |
| Last Stone Weight | Max-Heap | Easy |
| Reorganize String | Max-Heap | Medium |
| Task Scheduler | Greedy + Heap | Medium |
| IPO | Two Heaps / Greedy | Hard |
| Find K Pairs with Smallest Sums | Min-Heap | Medium |
| Meeting Rooms III | Multiple Heaps | Hard |
| Minimum Cost to Connect Sticks | Min-Heap | Medium |

# 🗁 Summary

Heap problems frequently involve repeated minimum or maximum selection.

Important patterns include:

* Bounded Heaps for Kth largest, Kth smallest, and top K problems.
* Min-Heaps for merging sorted collections.
* Two Heaps for maintaining a running median.
* Max-Heaps for selecting the largest candidates.
* Priority Queues for scheduling and greedy algorithms.

The most important problem-solving skill is recognizing when a Heap can replace repeated sorting or linear scanning.

A Heap is especially effective when the collection changes over time and the algorithm repeatedly needs access to its minimum or maximum element.
