# Greedy Problems

Greedy algorithms solve optimization problems by repeatedly making locally optimal choices. Instead of exploring every possible combination, they select the most promising available option and continue until a solution is constructed.

The challenge is determining whether a local choice can lead to a globally optimal solution.

Greedy algorithms are particularly useful when a problem has the greedy-choice property and optimal substructure. Common examples include activity selection, fractional knapsack, Huffman coding, minimum spanning trees, and shortest-path algorithms under appropriate constraints.

This document brings together important greedy problem patterns, their implementations, correctness arguments, and complexity analysis.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Recognize common greedy problem patterns.
* Identify candidate greedy choices.
* Apply sorting, priority queues, and other greedy techniques.
* Understand when greedy algorithms are optimal.
* Implement common greedy problems in TypeScript.
* Analyze correctness using exchange arguments and other proof techniques.
* Recognize situations where greedy algorithms fail.
* Choose between greedy algorithms and alternative approaches.

# 🗁 Greedy Problem-Solving Framework

A typical greedy problem-solving process follows these steps:

1. Identify the optimization objective.
2. Determine the available choices at each step.
3. Define a locally optimal selection rule.
4. Check whether the selection preserves feasibility.
5. Determine whether the remaining problem has the same structure.
6. Prove that the greedy choice can belong to an optimal solution.
7. Implement the algorithm and analyze its complexity.

A greedy algorithm should not be considered correct merely because its choices appear reasonable.

The correctness argument must establish that the local decisions lead to a globally optimal result.

# 🗁 Common Greedy Patterns

| Pattern | Greedy Decision | Typical Problems |
|---|---|---|
| Earliest completion | Choose the interval that finishes first | Activity selection |
| Highest value density | Choose the greatest value per unit weight | Fractional knapsack |
| Lowest frequency | Combine the two least-frequent nodes | Huffman coding |
| Minimum edge weight | Add the cheapest safe edge | Kruskal's algorithm |
| Minimum available distance | Expand the closest unvisited vertex | Dijkstra's algorithm |
| Largest immediate gain | Select the most beneficial available action | Scheduling and resource allocation |
| Sort and scan | Process candidates in a carefully chosen order | Minimum platforms and interval problems |
| Priority-based selection | Repeatedly extract the best candidate | Job scheduling and merging |

# 🗁 Minimum Number of Coins

The coin change problem asks for the minimum number of coins required to represent a target amount.

A common greedy strategy repeatedly chooses the largest coin denomination that does not exceed the remaining amount.

This strategy works for some denomination systems, but it does not work for every possible coin system.

Consider:

```text
Denominations: [1, 5, 10, 25]
Amount: 63
```

Greedy selection:

* Take 25, remaining 38.
* Take 25, remaining 13.
* Take 10, remaining 3.
* Take three 1-value coins.

Total:

\[
2 + 1 + 3 = 6
\]

For this denomination system, the greedy solution is optimal.

However, the general algorithm must not assume that every denomination system has this property.

# 🗁 Greedy Coin Change Implementation

```typescript
function greedyCoinChange(
  denominations: number[],
  amount: number,
): {
  count: number;
  coins: number[];
} {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error(
      "Amount must be a non-negative safe integer.",
    );
  }

  for (const coin of denominations) {
    if (
      !Number.isSafeInteger(coin) ||
      coin <= 0
    ) {
      throw new Error(
        "Coin denominations must be positive safe integers.",
      );
    }
  }

  const sorted = [...new Set(denominations)]
    .sort((a, b) => b - a);

  let remaining = amount;
  const selectedCoins: number[] = [];

  for (const coin of sorted) {
    while (remaining >= coin) {
      selectedCoins.push(coin);
      remaining -= coin;
    }
  }

  if (remaining !== 0) {
    throw new Error(
      "The amount cannot be represented using these denominations.",
    );
  }

  return {
    count: selectedCoins.length,
    coins: selectedCoins,
  };
}
```

Example:

```typescript
const result = greedyCoinChange(
  [1, 5, 10, 25],
  63,
);

console.log(result);
```

Expected result:

```text
{
  count: 6,
  coins: [25, 25, 10, 1, 1, 1]
}
```

# 🗁 Why Greedy Coin Change Can Fail

Consider:

```text
Denominations: [1, 3, 4]
Amount: 6
```

Greedy selection:

* Take 4.
* Take 1.
* Take 1.

Total: 3 coins.

Optimal selection:

* Take 3.
* Take 3.

Total: 2 coins.

The greedy algorithm returns a feasible solution but not an optimal one.

For arbitrary denominations, dynamic programming can solve the minimum coin change problem.

This is an important lesson: a locally largest choice is not necessarily globally optimal.

# 🗁 Job Sequencing with Deadlines

Job sequencing with deadlines is an optimization problem in which each job has:

* A deadline.
* A profit.
* A processing time of one unit.

Only one job can be processed in each time slot, and a job earns its profit only when completed by its deadline.

The objective is to maximize total profit.

A common greedy strategy is:

1. Sort jobs by descending profit.
2. Consider each job in that order.
3. Assign it to the latest available time slot no later than its deadline.
4. Skip the job if no valid slot exists.

Scheduling a job as late as possible preserves earlier slots for jobs with tighter deadlines.

# 🗁 Job Sequencing Implementation

```typescript
type Job = {
  id: string;
  deadline: number;
  profit: number;
};

type JobScheduleResult = {
  jobs: (Job | null)[];
  totalProfit: number;
};

function jobSequencing(
  jobs: Job[],
): JobScheduleResult {
  for (const job of jobs) {
    if (
      !Number.isSafeInteger(job.deadline) ||
      job.deadline < 0 ||
      !Number.isFinite(job.profit)
    ) {
      throw new Error(
        `Invalid job: ${job.id}`,
      );
    }
  }

  const sorted = [...jobs]
    .filter((job) => job.deadline > 0 && job.profit > 0)
    .sort(
      (a, b) =>
        b.profit - a.profit ||
        a.deadline - b.deadline ||
        a.id.localeCompare(b.id),
    );

  const maxDeadline = sorted.reduce(
    (maximum, job) =>
      Math.max(maximum, job.deadline),
    0,
  );

  const slots: (Job | null)[] =
    new Array(maxDeadline).fill(null);

  let totalProfit = 0;

  for (const job of sorted) {
    const latestSlot = Math.min(
      job.deadline,
      maxDeadline,
    ) - 1;

    for (
      let slot = latestSlot;
      slot >= 0;
      slot--
    ) {
      if (slots[slot] === null) {
        slots[slot] = job;
        totalProfit += job.profit;
        break;
      }
    }
  }

  return {
    jobs: slots,
    totalProfit,
  };
}
```

Example:

```typescript
const jobs: Job[] = [
  { id: "A", deadline: 2, profit: 100 },
  { id: "B", deadline: 1, profit: 19 },
  { id: "C", deadline: 2, profit: 27 },
  { id: "D", deadline: 1, profit: 25 },
  { id: "E", deadline: 3, profit: 15 },
];

const result = jobSequencing(jobs);

console.log(
  result.jobs.map((job) => job?.id ?? "Empty"),
);

console.log("Total profit:", result.totalProfit);
```

One optimal schedule is:

```text
Slot 1: C
Slot 2: A
Slot 3: E

Total profit: 142
```

The implementation uses a simple backward scan to find an available slot.

# 🗁 Job Sequencing Complexity

Let \(n\) be the number of jobs and \(D\) the maximum deadline.

| Operation | Complexity |
|---|---|
| Sorting | \(O(n\log n)\) |
| Slot allocation | \(O(nD)\) |
| Total time | \(O(n\log n+nD)\) |
| Space | \(O(D+n)\) |

For large deadlines, the backward scan can be optimized with a Disjoint Set Union structure that tracks the latest available slot. This reduces slot lookup to nearly constant amortized time after initialization, though the implementation must account for the maximum relevant deadline.

# 🗁 Minimum Number of Platforms

The minimum-platform problem asks for the smallest number of railway platforms needed to accommodate all trains without overlapping occupancy periods.

Each train has an arrival and departure time.

For half-open intervals, a platform becomes available when a train departs at or before the next train's arrival.

The objective is equivalent to finding the maximum number of simultaneously overlapping intervals.

A sweep-line algorithm processes arrival and departure events in chronological order.

# 🗁 Sweep-Line Implementation

```typescript
type Train = {
  arrival: number;
  departure: number;
};

type PlatformResult = {
  minimumPlatforms: number;
  maximumOverlap: number;
};

function minimumPlatforms(
  trains: Train[],
): PlatformResult {
  const arrivals: number[] = [];
  const departures: number[] = [];

  for (const train of trains) {
    if (
      !Number.isFinite(train.arrival) ||
      !Number.isFinite(train.departure) ||
      train.arrival >= train.departure
    ) {
      throw new Error("Invalid train interval.");
    }

    arrivals.push(train.arrival);
    departures.push(train.departure);
  }

  arrivals.sort((a, b) => a - b);
  departures.sort((a, b) => a - b);

  let arrivalIndex = 0;
  let departureIndex = 0;

  let active = 0;
  let maximum = 0;

  while (arrivalIndex < arrivals.length) {
    if (
      departureIndex >= departures.length ||
      arrivals[arrivalIndex] < departures[departureIndex]
    ) {
      active++;
      maximum = Math.max(maximum, active);
      arrivalIndex++;
    } else {
      active--;
      departureIndex++;
    }
  }

  return {
    minimumPlatforms: maximum,
    maximumOverlap: maximum,
  };
}
```

Example:

```typescript
const trains: Train[] = [
  { arrival: 1, departure: 5 },
  { arrival: 2, departure: 6 },
  { arrival: 4, departure: 7 },
  { arrival: 6, departure: 8 },
];

console.log(minimumPlatforms(trains));
```

The result is:

```text
{
  minimumPlatforms: 3,
  maximumOverlap: 3
}
```

The comparison uses `arrival < departure` for half-open intervals. If a train departs exactly when another arrives, the platform can be reused.

# 🗁 Minimum Platforms Complexity

Let \(n\) be the number of trains.

* Sorting arrivals: \(O(n\log n)\).
* Sorting departures: \(O(n\log n)\).
* Sweep-line traversal: \(O(n)\).
* Auxiliary space: \(O(n)\).

Total time:

\[
O(n\log n)
\]

# 🗁 Gas Station Circuit

The gas station problem asks whether a vehicle can complete a circular route.

Each station provides some amount of fuel, and traveling from one station to the next consumes fuel.

Given two arrays:

* `gas[i]`: fuel available at station \(i\).
* `cost[i]`: fuel needed to reach the next station.

The objective is to find a starting station that allows the vehicle to complete the circuit.

Assume fuel consumption is non-negative and the vehicle's tank has no capacity limit.

A greedy algorithm works because if a journey starting at station \(s\) fails at station \(j\), no station between \(s\) and \(j\) can be a valid starting point.

# 🗁 Gas Station Implementation

```typescript
function gasStationStart(
  gas: number[],
  cost: number[],
): number {
  if (gas.length !== cost.length) {
    throw new Error(
      "Gas and cost arrays must have equal lengths.",
    );
  }

  let totalBalance = 0;
  let currentBalance = 0;
  let start = 0;

  for (let i = 0; i < gas.length; i++) {
    if (
      !Number.isFinite(gas[i]) ||
      !Number.isFinite(cost[i]) ||
      gas[i] < 0 ||
      cost[i] < 0
    ) {
      throw new Error(
        "Gas and cost values must be finite and non-negative.",
      );
    }

    const difference = gas[i] - cost[i];

    totalBalance += difference;
    currentBalance += difference;

    if (currentBalance < 0) {
      start = i + 1;
      currentBalance = 0;
    }
  }

  return totalBalance >= 0 && gas.length > 0
    ? start % gas.length
    : -1;
}
```

Example:

```typescript
const gas = [1, 2, 3, 4, 5];
const cost = [3, 4, 5, 1, 2];

console.log(gasStationStart(gas, cost));
```

Expected result:

```text
3
```

Starting at station 3 allows the vehicle to complete the circular route.

# 🗁 Gas Station Correctness

First, the total fuel supplied must be at least the total fuel required:

\[
\sum gas[i] \geq \sum cost[i]
\]

Otherwise, no starting station can complete the circuit.

Now suppose a journey starting at station \(s\) fails at station \(j\).

The cumulative fuel balance from \(s\) through \(j\) is negative.

For any intermediate station \(k\), where \(s < k \leq j\), starting at \(k\) cannot solve the problem. The cumulative balance from \(k\) through \(j\) is at most the balance from \(s\) through \(j\), because the balance before reaching \(k\) was non-negative.

Therefore, every station between \(s\) and \(j\) can be eliminated as a candidate starting point.

The algorithm moves the candidate start beyond \(j\), producing a linear-time solution.

# 🗁 Gas Station Complexity

For \(n\) stations:

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Assign Cookies

The assign-cookies problem involves matching children with cookies.

Each child has a minimum satisfaction requirement, and each cookie has a size.

A child is satisfied if the assigned cookie's size is at least the child's requirement.

Each child and cookie can be used at most once.

The objective is to maximize the number of satisfied children.

The greedy strategy is to sort both arrays and assign the smallest available cookie that satisfies the least-demanding unsatisfied child.

# 🗁 Assign Cookies Implementation

```typescript
function assignCookies(
  greed: number[],
  cookies: number[],
): number {
  const children = [...greed].sort((a, b) => a - b);
  const availableCookies = [...cookies].sort(
    (a, b) => a - b,
  );

  if (
    children.some(
      (value) => !Number.isFinite(value) || value < 0,
    ) ||
    availableCookies.some(
      (value) => !Number.isFinite(value) || value < 0,
    )
  ) {
    throw new Error(
      "Greed and cookie sizes must be finite and non-negative.",
    );
  }

  let childIndex = 0;
  let cookieIndex = 0;

  while (
    childIndex < children.length &&
    cookieIndex < availableCookies.length
  ) {
    if (
      availableCookies[cookieIndex] >=
      children[childIndex]
    ) {
      childIndex++;
    }

    cookieIndex++;
  }

  return childIndex;
}
```

Example:

```typescript
const greed = [1, 2, 3];
const cookies = [1, 1];

console.log(assignCookies(greed, cookies));
```

Expected result:

```text
1
```

Only one child can be satisfied.

# 🗁 Assign Cookies Complexity

Let \(n\) be the number of children and \(m\) the number of cookies.

* Sorting children: \(O(n\log n)\).
* Sorting cookies: \(O(m\log m)\).
* Two-pointer traversal: \(O(n+m)\).
* Auxiliary space: \(O(n+m)\) for the copied arrays and sorting.

Total time:

\[
O(n\log n + m\log m)
\]

# 🗁 Jump Game

The Jump Game problem asks whether the last index of an array can be reached from the first index.

Each array element represents the maximum distance that can be jumped forward from that position.

For example:

```text
[2, 3, 1, 1, 4]
```

Starting at index 0, the last index is reachable.

A greedy solution tracks the farthest index that can be reached.

For each index:

* If the current index exceeds the farthest reachable index, the destination cannot be reached.
* Otherwise, update the farthest reachable position.

# 🗁 Jump Game Implementation

```typescript
function canReachEnd(
  jumps: number[],
): boolean {
  if (
    jumps.some(
      (value) =>
        !Number.isSafeInteger(value) || value < 0,
    )
  ) {
    throw new Error(
      "Jump lengths must be non-negative safe integers.",
    );
  }

  if (jumps.length === 0) {
    return false;
  }

  let farthest = 0;

  for (let i = 0; i < jumps.length; i++) {
    if (i > farthest) {
      return false;
    }

    farthest = Math.max(
      farthest,
      i + jumps[i],
    );

    if (farthest >= jumps.length - 1) {
      return true;
    }
  }

  return true;
}
```

Example:

```typescript
console.log(
  canReachEnd([2, 3, 1, 1, 4]),
);

console.log(
  canReachEnd([3, 2, 1, 0, 4]),
);
```

Expected result:

```text
true
false
```

# 🗁 Jump Game Complexity

For an array of length \(n\):

* Time complexity: \(O(n)\).
* Auxiliary space: \(O(1)\).

# 🗁 Jump Game II

A related problem asks for the minimum number of jumps required to reach the final index.

Each jump can move forward by at most the value at the current index.

The greedy solution expands the current reachable range and counts a new jump whenever the current range is exhausted.

# 🗁 Minimum Jumps Implementation

```typescript
function minimumJumps(
  jumps: number[],
): number {
  if (
    jumps.some(
      (value) =>
        !Number.isSafeInteger(value) || value < 0,
    )
  ) {
    throw new Error(
      "Jump lengths must be non-negative safe integers.",
    );
  }

  if (jumps.length === 0) {
    return -1;
  }

  if (jumps.length === 1) {
    return 0;
  }

  let currentEnd = 0;
  let farthest = 0;
  let jumpCount = 0;

  for (let i = 0; i < jumps.length - 1; i++) {
    if (i > farthest) {
      return -1;
    }

    farthest = Math.max(
      farthest,
      i + jumps[i],
    );

    if (i === currentEnd) {
      if (farthest === currentEnd) {
        return -1;
      }

      jumpCount++;
      currentEnd = farthest;

      if (currentEnd >= jumps.length - 1) {
        return jumpCount;
      }
    }
  }

  return -1;
}
```

Example:

```typescript
console.log(
  minimumJumps([2, 3, 1, 1, 4]),
);
```

Expected result:

```text
2
```

The algorithm expands each jump's reachable range and uses the maximum extension available within that range.

Time complexity is \(O(n)\), and auxiliary space is \(O(1)\).

# 🗁 Merge Intervals

Merging intervals is a common greedy sorting problem.

Given a collection of intervals, combine all overlapping intervals into a set of non-overlapping intervals.

For half-open intervals, two intervals overlap when the next interval starts strictly before the current merged interval ends.

The greedy strategy is:

1. Sort intervals by ascending start time.
2. Initialize the current merged interval.
3. Compare each next interval with the current interval.
4. Extend the current interval when they overlap.
5. Otherwise, save the current interval and start a new one.

# 🗁 Merge Intervals Implementation

```typescript
type TimeInterval = {
  start: number;
  end: number;
};

function mergeIntervals(
  intervals: TimeInterval[],
): TimeInterval[] {
  for (const interval of intervals) {
    if (
      !Number.isFinite(interval.start) ||
      !Number.isFinite(interval.end) ||
      interval.start >= interval.end
    ) {
      throw new Error("Invalid interval.");
    }
  }

  const sorted = [...intervals].sort(
    (a, b) =>
      a.start - b.start ||
      a.end - b.end,
  );

  const merged: TimeInterval[] = [];

  for (const interval of sorted) {
    const last = merged[merged.length - 1];

    if (
      last !== undefined &&
      interval.start < last.end
    ) {
      last.end = Math.max(last.end, interval.end);
    } else {
      merged.push({
        start: interval.start,
        end: interval.end,
      });
    }
  }

  return merged;
}
```

Example:

```typescript
const intervals: TimeInterval[] = [
  { start: 1, end: 3 },
  { start: 2, end: 6 },
  { start: 8, end: 10 },
  { start: 9, end: 12 },
];

console.log(mergeIntervals(intervals));
```

Expected result:

```text
[
  { start: 1, end: 6 },
  { start: 8, end: 12 }
]
```

For half-open intervals, adjacent intervals such as `[1, 3)` and `[3, 5)` are not overlapping and remain separate.

The algorithm takes \(O(n\log n)\) time for sorting and \(O(n)\) space for the output.

# 🗁 Minimum Cost to Connect Ropes

Given several ropes, connect them into one rope.

Connecting two ropes costs the sum of their lengths. The objective is to minimize the total connection cost.

The greedy strategy is to repeatedly connect the two shortest ropes.

A min-heap efficiently retrieves the two shortest available ropes.

This problem has the same structural idea as Huffman Coding.

# 🗁 Connect Ropes Implementation

```typescript
class NumberMinHeap {
  private values: number[] = [];

  get size(): number {
    return this.values.length;
  }

  insert(value: number): void {
    this.values.push(value);

    let index = this.values.length - 1;

    while (index > 0) {
      const parent = Math.floor((index - 1) / 2);

      if (this.values[parent] <= this.values[index]) {
        break;
      }

      [
        this.values[parent],
        this.values[index],
      ] = [
        this.values[index],
        this.values[parent],
      ];

      index = parent;
    }
  }

  extract(): number | undefined {
    if (this.values.length === 0) {
      return undefined;
    }

    const minimum = this.values[0];
    const last = this.values.pop()!;

    if (this.values.length > 0) {
      this.values[0] = last;

      let index = 0;

      while (true) {
        const left = index * 2 + 1;
        const right = index * 2 + 2;

        let smallest = index;

        if (
          left < this.values.length &&
          this.values[left] < this.values[smallest]
        ) {
          smallest = left;
        }

        if (
          right < this.values.length &&
          this.values[right] < this.values[smallest]
        ) {
          smallest = right;
        }

        if (smallest === index) {
          break;
        }

        [
          this.values[index],
          this.values[smallest],
        ] = [
          this.values[smallest],
          this.values[index],
        ];

        index = smallest;
      }
    }

    return minimum;
  }
}

function minimumRopeConnectionCost(
  ropes: number[],
): number {
  if (
    ropes.some(
      (length) =>
        !Number.isFinite(length) || length < 0,
    )
  ) {
    throw new Error(
      "Rope lengths must be finite and non-negative.",
    );
  }

  const heap = new NumberMinHeap();

  for (const length of ropes) {
    heap.insert(length);
  }

  let totalCost = 0;

  while (heap.size > 1) {
    const first = heap.extract()!;
    const second = heap.extract()!;

    const combined = first + second;

    if (!Number.isFinite(combined)) {
      throw new Error(
        "Combined rope length exceeds the supported numeric range.",
      );
    }

    totalCost += combined;

    if (!Number.isFinite(totalCost)) {
      throw new Error(
        "Total connection cost exceeds the supported numeric range.",
      );
    }

    heap.insert(combined);
  }

  return totalCost;
}
```

Example:

```typescript
console.log(
  minimumRopeConnectionCost([4, 3, 2, 6]),
);
```

Expected result:

```text
29
```

The connection sequence is:

```text
2 + 3 = 5
4 + 5 = 9
6 + 9 = 15

Total cost = 5 + 9 + 15 = 29
```

For \(n\) ropes, the algorithm takes \(O(n\log n)\) time and \(O(n)\) auxiliary space.

# 🗁 Greedy Algorithms That Require Special Conditions

Not every algorithm that repeatedly chooses a locally attractive option is optimal.

Several well-known algorithms are greedy but require specific mathematical conditions.

| Algorithm | Greedy Choice | Important Condition |
|---|---|---|
| Dijkstra | Minimum tentative distance | Non-negative edge weights |
| Kruskal | Minimum safe edge | Minimum spanning tree cut property |
| Prim | Minimum edge connecting the tree to an outside vertex | Minimum spanning tree cut property |
| Huffman | Two minimum frequencies | Optimal prefix-code structure |
| Fractional knapsack | Highest value density | Items are divisible |
| Activity selection | Earliest finish time | Unweighted compatible intervals |

These conditions are part of the correctness argument, not optional implementation details.

# 🗁 When Greedy Algorithms Fail

Consider a problem where the objective is to maximize total value under a weight constraint, but items cannot be divided.

A greedy approach may select the item with the highest value-to-weight ratio and prevent a better combination of smaller items.

Similarly, selecting the largest available coin can produce a non-optimal minimum-coin solution for arbitrary denominations.

A failed greedy approach can often be replaced by:

* Dynamic programming.
* Backtracking.
* Branch and bound.
* Graph search.
* Exhaustive search for small inputs.
* Approximation algorithms when exact optimization is too expensive.

The correct alternative depends on the problem's structure and constraints.

# 🗁 Greedy vs. Dynamic Programming

| Property | Greedy | Dynamic Programming |
|---|---|---|
| Decision process | Makes a local choice | Evaluates multiple states |
| Earlier decisions | Usually not reconsidered | Represented through state transitions |
| Optimality requirement | Greedy-choice property | Optimal substructure |
| Typical memory | Often low | Often stores a table or memoized states |
| Common examples | Huffman, Kruskal, activity selection | 0/1 knapsack, weighted interval scheduling |
| Implementation | Often sorting or priority queues | Recurrence and state management |

Both approaches can exploit optimal substructure.

The main distinction is that a greedy algorithm commits to a particular choice, while dynamic programming compares alternatives systematically.

# 🗁 How to Recognize a Greedy Problem

Look for these characteristics:

**A clear local selection rule**

There is a natural way to rank available choices, such as earliest finish time, minimum cost, or maximum value density.

**Feasibility is preserved**

Selecting a candidate does not invalidate the problem's constraints.

**The remaining problem is smaller**

After making a choice, the remaining input can be solved using the same reasoning.

**An exchange argument is possible**

An optimal solution can be transformed to include the greedy choice without making the result worse.

**A stays-ahead argument is possible**

After every step, the greedy solution performs at least as well as a competing solution under a suitable measure.

These are useful indicators, but a proof is still necessary.

# 🗁 Greedy Problem Complexity Patterns

Greedy algorithms often combine sorting, scanning, and priority queues.

| Technique | Typical Time Complexity |
|---|---|
| Single traversal | \(O(n)\) |
| Sorting and traversal | \(O(n\log n)\) |
| Heap insertion or extraction | \(O(\log n)\) |
| Processing all elements with a heap | \(O(n\log n)\) |
| Two-pointer traversal after sorting | \(O(n)\) after sorting |
| Sweep-line after sorting events | \(O(n)\) after sorting |
| Disjoint Set Union operations | Nearly \(O(1)\) amortized per operation |

The final complexity should account for every operation, including sorting, heap initialization, output construction, and any additional data structures.

# 🗁 Common Mistakes

**Assuming every optimization problem is greedy**

An optimization objective does not imply that a greedy solution exists.

**Choosing a rule without proving it**

A plausible local choice may fail on a carefully constructed input.

**Ignoring problem constraints**

Dijkstra's algorithm, for example, is not correct with negative-weight edges.

**Using the wrong sorting order**

Earliest finish time, highest profit, and lowest weight are different strategies for different problems.

**Forgetting edge cases**

Empty inputs, duplicate values, zero values, impossible solutions, and boundary conditions can change the result.

**Ignoring input mutation**

Sorting an input array directly may modify data owned by the caller.

**Confusing a feasible solution with an optimal solution**

An algorithm may produce a valid answer without achieving the best possible objective value.

**Incorrect complexity analysis**

Sorting can dominate an otherwise linear algorithm. Heap operations also need to be included.

# 🗁 Practice Exercises

**Beginner**

* Implement activity selection.
* Implement fractional knapsack.
* Implement assign cookies.
* Implement Jump Game.
* Implement interval merging.
* Calculate the minimum number of railway platforms.

**Intermediate**

* Implement job sequencing with deadlines.
* Implement minimum rope connection cost.
* Implement the gas station circuit problem.
* Implement minimum jumps to reach the last index.
* Implement interval partitioning with a priority queue.
* Compare greedy coin change with dynamic programming.

**Advanced**

* Prove the correctness of job sequencing with deadlines.
* Optimize job-slot allocation using Disjoint Set Union.
* Implement a greedy approximation for set cover.
* Compare greedy and exact solutions on generated test cases.
* Identify counterexamples for incorrect greedy strategies.
* Design an exchange argument for a new scheduling problem.

# 🗁 Key Takeaways

* Greedy algorithms make locally optimal choices to construct a solution.
* Greedy correctness depends on mathematical properties, not intuition.
* Sorting, heaps, two pointers, and sweep-line techniques are common implementation tools.
* Fractional knapsack and Huffman Coding are classic greedy algorithms.
* Job sequencing and interval problems use different greedy ordering strategies.
* Some problems, such as arbitrary coin change and 0/1 knapsack, cannot be solved optimally using a simple greedy rule.
* Exchange arguments and stays-ahead proofs help establish correctness.
* Always analyze feasibility, edge cases, and total complexity before accepting a greedy solution.
