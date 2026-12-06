# Interval Scheduling

Interval scheduling is the problem of selecting, assigning, or optimizing activities that occupy time intervals. It appears in meeting-room allocation, CPU scheduling, job processing, resource management, event planning, and reservation systems.

An interval is defined by a start time and an end time. Depending on the problem, the objective may be to select the maximum number of non-overlapping intervals, allocate the minimum number of resources, or maximize the total value of selected intervals.

These variations look similar but require different algorithms. Some have greedy solutions, while others require dynamic programming.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Represent and compare time intervals.
* Define interval overlap and compatibility precisely.
* Distinguish interval scheduling from interval partitioning.
* Select the appropriate greedy strategy for unweighted interval scheduling.
* Allocate the minimum number of resources using a priority queue.
* Recognize why weighted interval scheduling requires dynamic programming.
* Analyze the correctness and complexity of interval algorithms.

# 🗁 Interval Representation

An interval represents a period between two points in time.

A common representation is:

```typescript
type Interval = {
  start: number;
  end: number;
};
```

For example:

```typescript
const intervals: Interval[] = [
  { start: 1, end: 4 },
  { start: 3, end: 5 },
  { start: 5, end: 7 },
  { start: 8, end: 10 },
];
```

Intervals can represent:

* Meetings.
* Reservations.
* Jobs with execution times.
* Events.
* Network maintenance windows.
* Resource allocation periods.

The meaning of an interval depends on its endpoint convention.

# 🗁 Closed and Half-Open Intervals

Two common interval conventions are:

**Closed interval:** Both endpoints are included.

\[
[a,b]
\]

For example, `[2, 5]` includes both 2 and 5. Two closed intervals that share an endpoint overlap.

**Half-open interval:** The start is included, but the end is excluded.

\[
[a,b)
\]

For example, `[2, 5)` includes 2 but excludes 5. An interval ending at 5 can be followed immediately by another interval starting at 5.

Most scheduling examples in this document use half-open intervals.

Two half-open intervals overlap when:

\[
a.start < b.end
\quad \text{and} \quad
b.start < a.end
\]

They are compatible when:

\[
a.end \leq b.start
\quad \text{or} \quad
b.end \leq a.start
\]

The endpoint convention must remain consistent throughout an implementation. Mixing closed and half-open rules can produce incorrect scheduling results.

# 🗁 Interval Scheduling vs. Interval Partitioning

These are two different optimization problems.

**Interval scheduling** asks:

> What is the maximum number of mutually compatible intervals that can be selected?

There is usually one shared resource, and the objective is to choose as many non-overlapping activities as possible.

**Interval partitioning** asks:

> What is the minimum number of resources required to accommodate every interval?

Every interval must be assigned to a resource, and overlapping intervals cannot use the same resource.

| Property | Interval Scheduling | Interval Partitioning |
|---|---|---|
| Objective | Maximize selected intervals | Minimize required resources |
| Intervals | Some may be rejected | All must be assigned |
| Typical strategy | Earliest finish time | Earliest start time with a min-heap |
| Result | Maximum compatible subset | Minimum resource allocation |

Weighted interval scheduling is another variation. It assigns a value or profit to each interval and asks for a compatible subset with maximum total value.

# 🗁 Interval Scheduling: Maximum Number of Activities

The unweighted interval scheduling problem seeks the largest possible subset of mutually compatible intervals.

Suppose the available intervals are:

```text
A: [1, 4)
B: [2, 5)
C: [4, 6)
D: [6, 8)
E: [5, 9)
```

One optimal selection is:

```text
A: [1, 4)
C: [4, 6)
D: [6, 8)
```

The selected intervals do not overlap, and no larger compatible subset exists.

The greedy strategy is to sort intervals by ascending finishing time and repeatedly select the earliest-finishing compatible interval.

The detailed activity-selection algorithm is covered in `03-activity-selection.md`. The same strategy is the foundation of unweighted interval scheduling.

# 🗁 Why Earliest Finish Time Works

Selecting the interval that finishes earliest leaves as much remaining time as possible for future intervals.

Consider two compatible candidate choices:

```text
A: [1, 4)
B: [1, 7)
```

If both start at the same time, selecting A preserves more room for subsequent intervals.

The greedy choice can be justified using an exchange argument:

* Let an optimal solution begin with interval `O`.
* Let `G` be an interval that finishes earliest among all available intervals.
* Since G finishes no later than O, replacing O with G cannot make any later interval in the optimal solution incompatible.
* Therefore, there is an optimal solution that begins with G.
* After selecting G, the remaining problem consists of intervals starting at or after `G.end`.

Repeatedly applying this reasoning produces an optimal schedule.

# 🗁 Interval Partitioning: Minimum Number of Resources

Interval partitioning requires assigning every interval to a resource so that no resource receives overlapping intervals.

Examples include:

* Assigning meetings to conference rooms.
* Allocating CPU execution slots.
* Scheduling classrooms.
* Assigning workers to concurrent shifts.
* Allocating machines to jobs.

The key observation is that the minimum number of resources equals the maximum number of intervals overlapping at any point in time.

This maximum overlap is called the **depth** of the interval set.

For example:

```text
A: [1, 5)
B: [2, 6)
C: [3, 7)
D: [6, 8)
E: [7, 9)
```

At time 3, A, B, and C overlap. Therefore, at least three resources are necessary.

A valid allocation is:

```text
Resource 1: A [1, 5), D [6, 8)
Resource 2: B [2, 6), E [7, 9)
Resource 3: C [3, 7)
```

Three resources are sufficient, so the minimum resource count is three.

# 🗁 Greedy Strategy for Interval Partitioning

The algorithm uses two main operations:

* Sort intervals by ascending start time.
* Maintain a min-heap ordered by the ending time of each resource's most recently assigned interval.

For each interval:

* If the resource with the earliest ending time is available, reuse it.
* Otherwise, allocate a new resource.
* Insert the interval's ending time into the heap.

For half-open intervals, a resource is available when:

\[
resource.end \leq interval.start
\]

The heap always exposes the resource that becomes available first.

# 🗁 Interval Partitioning Implementation

The following implementation assigns every interval to a resource and returns the resource allocation.

```typescript
type Interval = {
  id: string;
  start: number;
  end: number;
};

type ResourceAssignment = {
  resourceId: number;
  intervals: Interval[];
};

type ResourceEnd = {
  resourceId: number;
  end: number;
};

class MinHeap<T> {
  private items: T[] = [];

  constructor(
    private readonly compare: (a: T, b: T) => number,
  ) {}

  get size(): number {
    return this.items.length;
  }

  peek(): T | undefined {
    return this.items[0];
  }

  insert(value: T): void {
    this.items.push(value);
    this.siftUp(this.items.length - 1);
  }

  extract(): T | undefined {
    if (this.items.length === 0) {
      return undefined;
    }

    const root = this.items[0];
    const last = this.items.pop()!;

    if (this.items.length > 0) {
      this.items[0] = last;
      this.siftDown(0);
    }

    return root;
  }

  private siftUp(index: number): void {
    while (index > 0) {
      const parent = Math.floor((index - 1) / 2);

      if (
        this.compare(
          this.items[index],
          this.items[parent],
        ) >= 0
      ) {
        break;
      }

      [
        this.items[index],
        this.items[parent],
      ] = [
        this.items[parent],
        this.items[index],
      ];

      index = parent;
    }
  }

  private siftDown(index: number): void {
    const length = this.items.length;

    while (true) {
      const left = index * 2 + 1;
      const right = index * 2 + 2;
      let smallest = index;

      if (
        left < length &&
        this.compare(
          this.items[left],
          this.items[smallest],
        ) < 0
      ) {
        smallest = left;
      }

      if (
        right < length &&
        this.compare(
          this.items[right],
          this.items[smallest],
        ) < 0
      ) {
        smallest = right;
      }

      if (smallest === index) {
        break;
      }

      [
        this.items[index],
        this.items[smallest],
      ] = [
        this.items[smallest],
        this.items[index],
      ];

      index = smallest;
    }
  }
}

function partitionIntervals(
  intervals: Interval[],
): ResourceAssignment[] {
  for (const interval of intervals) {
    if (
      !Number.isFinite(interval.start) ||
      !Number.isFinite(interval.end) ||
      interval.start >= interval.end
    ) {
      throw new Error(
        `Invalid interval: ${interval.id}`,
      );
    }
  }

  const sorted = [...intervals].sort(
    (a, b) =>
      a.start - b.start ||
      a.end - b.end ||
      a.id.localeCompare(b.id),
  );

  const activeResources = new MinHeap<ResourceEnd>(
    (a, b) =>
      a.end - b.end ||
      a.resourceId - b.resourceId,
  );

  const assignments: ResourceAssignment[] = [];

  for (const interval of sorted) {
    const earliest = activeResources.peek();

    let resourceId: number;

    if (
      earliest !== undefined &&
      earliest.end <= interval.start
    ) {
      const available = activeResources.extract()!;
      resourceId = available.resourceId;
    } else {
      resourceId = assignments.length;

      assignments.push({
        resourceId,
        intervals: [],
      });
    }

    assignments[resourceId].intervals.push(interval);

    activeResources.insert({
      resourceId,
      end: interval.end,
    });
  }

  return assignments;
}
```

Example usage:

```typescript
const meetings: Interval[] = [
  { id: "A", start: 1, end: 5 },
  { id: "B", start: 2, end: 6 },
  { id: "C", start: 3, end: 7 },
  { id: "D", start: 6, end: 8 },
  { id: "E", start: 7, end: 9 },
];

const resources = partitionIntervals(meetings);

for (const resource of resources) {
  console.log(
    `Resource ${resource.resourceId}:`,
    resource.intervals.map((item) => item.id),
  );
}

console.log("Minimum resources:", resources.length);
```

The allocation uses three resources.

The implementation also handles an empty interval list by returning an empty assignment list.

# 🗁 Interval Partitioning Complexity

Let:

* \(n\) be the number of intervals.
* \(d\) be the maximum number of simultaneously overlapping intervals.

| Operation | Complexity |
|---|---|
| Validate intervals | \(O(n)\) |
| Sort intervals | \(O(n\log n)\) |
| Heap insertion | \(O(\log d)\) |
| Heap extraction | \(O(\log d)\) |
| Process all intervals | \(O(n\log d)\) |
| Total time | \(O(n\log n)\) |
| Output space | \(O(n)\) |
| Auxiliary heap space | \(O(d)\) |

The heap contains one entry for each resource's most recently assigned interval. Its maximum size is bounded by the number of resources.

# 🗁 Why Interval Partitioning Is Optimal

The algorithm allocates a new resource only when every existing resource is occupied.

Suppose the algorithm is processing an interval that starts at time \(t\). If every existing resource has an interval ending after \(t\), all those resources are occupied at \(t\).

The new interval also starts at \(t\), so it overlaps every currently active interval under the half-open convention.

Consequently, the number of simultaneously overlapping intervals is at least the number of resources currently allocated plus one.

No valid solution can use fewer resources than this overlap count.

Since the algorithm creates a new resource only when the current overlap requires one, it never uses more resources than necessary.

Therefore, the algorithm produces an optimal partition.

# 🗁 Weighted Interval Scheduling

Weighted interval scheduling assigns a value or profit to every interval.

The objective is to choose a set of non-overlapping intervals that maximizes the sum of their values.

Consider:

| Interval | Start | End | Weight |
|---|---:|---:|---:|
| A | 1 | 4 | 50 |
| B | 3 | 5 | 100 |
| C | 4 | 7 | 60 |
| D | 6 | 9 | 80 |

A greedy algorithm that always chooses the earliest finishing interval may select A and C, producing a total weight of 110.

However, selecting B and D produces a total weight of 180.

Therefore, the earliest-finish-time strategy does not necessarily maximize total weight.

Weighted interval scheduling requires dynamic programming.

# 🗁 Predecessor Calculation

First, sort intervals by ascending finishing time.

For each interval \(i\), define \(p(i)\) as the index of the last interval that finishes no later than the start of interval \(i\).

If no compatible predecessor exists:

\[
p(i) = -1
\]

The predecessor can be found using binary search over the sorted finishing times.

# 🗁 Dynamic Programming Recurrence

Let \(OPT(i)\) represent the maximum total weight obtainable using the first \(i\) intervals in finish-time order.

There are two choices for the current interval:

* Exclude it and retain the previous optimum: \(OPT(i-1)\).
* Include it and add its weight to the optimum of its compatible predecessors: \(w_i + OPT(p(i))\).

Using one-based DP indexing:

\[
OPT(i) =
\max\left(
OPT(i-1),
w_i + OPT(p(i))
\right)
\]

The base case is:

\[
OPT(0) = 0
\]

When no predecessor exists, the include option uses the base value \(OPT(0)\).

# 🗁 Weighted Interval Scheduling Implementation

```typescript
type WeightedInterval = {
  id: string;
  start: number;
  end: number;
  weight: number;
};

type WeightedScheduleResult = {
  maximumWeight: number;
  selected: WeightedInterval[];
};

function weightedIntervalScheduling(
  intervals: WeightedInterval[],
): WeightedScheduleResult {
  for (const interval of intervals) {
    if (
      !Number.isFinite(interval.start) ||
      !Number.isFinite(interval.end) ||
      interval.start >= interval.end ||
      !Number.isFinite(interval.weight)
    ) {
      throw new Error(
        `Invalid interval: ${interval.id}`,
      );
    }
  }

  const sorted = [...intervals].sort(
    (a, b) =>
      a.end - b.end ||
      a.start - b.start ||
      a.id.localeCompare(b.id),
  );

  const n = sorted.length;

  // p[i] is the zero-based index of the
  // last compatible interval, or -1.
  const predecessor = new Array<number>(n).fill(-1);

  // Find the rightmost interval whose end <= target start.
  function findPredecessor(
    index: number,
  ): number {
    const target = sorted[index].start;

    let left = 0;
    let right = index - 1;
    let answer = -1;

    while (left <= right) {
      const mid = Math.floor(
        left + (right - left) / 2,
      );

      if (sorted[mid].end <= target) {
        answer = mid;
        left = mid + 1;
      } else {
        right = mid - 1;
      }
    }

    return answer;
  }

  for (let i = 0; i < n; i++) {
    predecessor[i] = findPredecessor(i);
  }

  // dp[i] stores the best weight using
  // the first i sorted intervals.
  const dp = new Array<number>(n + 1).fill(0);

  for (let i = 1; i <= n; i++) {
    const interval = sorted[i - 1];

    const include =
      interval.weight +
      dp[predecessor[i - 1] + 1];

    const exclude = dp[i - 1];

    dp[i] = Math.max(include, exclude);
  }

  // Reconstruct the selected intervals.
  const selected: WeightedInterval[] = [];

  let i = n;

  while (i > 0) {
    const interval = sorted[i - 1];

    const include =
      interval.weight +
      dp[predecessor[i - 1] + 1];

    const exclude = dp[i - 1];

    if (include > exclude) {
      selected.push(interval);
      i = predecessor[i - 1] + 1;
    } else {
      i--;
    }
  }

  selected.reverse();

  return {
    maximumWeight: dp[n],
    selected,
  };
}
```

Example usage:

```typescript
const jobs: WeightedInterval[] = [
  { id: "A", start: 1, end: 4, weight: 50 },
  { id: "B", start: 3, end: 5, weight: 100 },
  { id: "C", start: 4, end: 7, weight: 60 },
  { id: "D", start: 6, end: 9, weight: 80 },
];

const result = weightedIntervalScheduling(jobs);

console.log("Maximum weight:", result.maximumWeight);
console.log(
  "Selected intervals:",
  result.selected.map((item) => item.id),
);
```

The optimal result is:

```text
Maximum weight: 180
Selected intervals: [B, D]
```

The reconstruction chooses the exclusion branch when both choices have equal value. This is a valid tie-breaking policy; another policy could return a different optimal schedule.

# 🗁 Weighted Interval Scheduling Complexity

Let \(n\) be the number of intervals.

| Operation | Complexity |
|---|---|
| Sorting | \(O(n\log n)\) |
| Predecessor calculation | \(O(n\log n)\) |
| Dynamic programming | \(O(n)\) |
| Solution reconstruction | \(O(n)\) |
| Total time | \(O(n\log n)\) |
| Auxiliary space | \(O(n)\) |

The binary search for each predecessor takes \(O(\log n)\), and it is performed for all \(n\) intervals.

# 🗁 Comparing Interval Algorithms

| Problem | Objective | Main Strategy | Time Complexity |
|---|---|---|---|
| Activity selection | Maximize compatible activities | Earliest finish time | \(O(n\log n)\) |
| Interval scheduling | Maximize compatible unweighted intervals | Earliest finish time | \(O(n\log n)\) |
| Interval partitioning | Minimize resources | Start-time sorting + min-heap | \(O(n\log n)\) |
| Weighted interval scheduling | Maximize total weight | Dynamic programming + binary search | \(O(n\log n)\) |

The time complexities assume comparison-based sorting is required.

# 🗁 Common Mistakes

**Using the wrong greedy objective**

Choosing the earliest starting interval does not generally maximize the number of compatible intervals. For unweighted interval scheduling, the standard greedy choice is the earliest finishing interval.

**Confusing selection with partitioning**

Interval scheduling can reject intervals. Interval partitioning must assign every interval.

**Ignoring endpoint conventions**

For half-open intervals, an interval ending at time 5 is compatible with one starting at time 5. Use `end <= start` consistently.

**Using a simple greedy strategy for weighted intervals**

An interval with a high weight may be worth selecting even when it finishes later. Weighted interval scheduling requires considering both inclusion and exclusion choices.

**Sorting by the wrong property**

Different variations require different ordering:

* Activity selection: ascending finish time.
* Interval partitioning: ascending start time.
* Weighted interval scheduling: ascending finish time.

**Mutating the caller's input**

Sorting the original array directly changes its order. Use a copied array when the function should preserve caller-owned data.

**Allocating resources without checking availability**

A new resource is unnecessary if an existing resource has already become available. A min-heap makes the earliest available resource efficient to identify.

# 🗁 Practical Applications

Interval algorithms are useful in many software systems.

**Meeting-room allocation**

Assign meetings to the minimum number of rooms while ensuring that overlapping meetings never share a room.

**Job scheduling**

Choose compatible jobs to maximize the number of completed tasks or total profit.

**Reservation systems**

Prevent conflicting reservations while maximizing utilization.

**CPU and machine scheduling**

Allocate processing resources to tasks with execution intervals.

**Cloud resource management**

Assign workloads to available compute resources while respecting resource occupancy periods.

**Event planning**

Select the maximum number of compatible events or allocate venues to all scheduled events.

# 🗁 Key Takeaways

* Intervals represent periods with start and end boundaries.
* Endpoint conventions determine whether adjacent intervals overlap.
* Unweighted interval scheduling maximizes the number of compatible intervals.
* The earliest-finish-time greedy strategy produces an optimal unweighted schedule.
* Interval partitioning assigns every interval to the minimum number of resources.
* The minimum number of resources equals the maximum interval overlap.
* A min-heap efficiently tracks the earliest-ending active resource.
* Weighted interval scheduling maximizes total value using dynamic programming.
* Binary search efficiently calculates compatible predecessors in weighted scheduling.
* Choosing the correct algorithm depends on the optimization objective.

# 🗁 Practice Exercises

**Beginner**

* Implement an interval-overlap checker for half-open intervals.
* Implement interval compatibility checking.
* Sort intervals by start time and by finish time.
* Count the number of intervals that overlap a given time point.

**Intermediate**

* Implement maximum-cardinality interval scheduling.
* Return the selected intervals rather than only their count.
* Implement interval partitioning and return the minimum resource count.
* Modify the partitioning implementation to return a mapping from interval IDs to resource IDs.

**Advanced**

* Implement weighted interval scheduling with solution reconstruction.
* Return all optimal schedules when multiple schedules have equal maximum weight.
* Compare the greedy and dynamic programming solutions on randomly generated inputs.
* Implement a sweep-line algorithm to calculate maximum interval overlap.
* Extend weighted interval scheduling to handle additional constraints, such as mandatory intervals or resource limits.

# 🗁 Further Learning

After understanding interval scheduling, study:

* Exchange arguments and greedy correctness proofs.
* Priority queues and heap-based resource allocation.
* Binary search for predecessor and successor queries.
* Dynamic programming and optimal substructure.
* Sweep-line algorithms for geometric and temporal problems.
