# Search on Answer

Search on Answer is an algorithmic problem-solving technique that applies Binary Search to a range of possible answers rather than directly searching for a target element in an array.

It is useful when a problem asks for the smallest, largest, minimum, or maximum value that satisfies a particular condition.

The central idea is to identify a **monotonic feasibility condition**: once a candidate answer becomes valid, all candidates in one direction must also remain valid.

Instead of testing every possible answer, Binary Search efficiently narrows the search space.

Search on Answer is also known as:

* Binary Search on Answer.
* Binary Search on the Solution Space.
* Binary Search on Feasibility.
* Parametric Search, in broader algorithmic contexts.

# 🗁 When to Use Search on Answer

Look for problems with requirements such as:

* Find the minimum capacity required to complete a task.
* Find the minimum time needed to finish a workload.
* Find the maximum minimum distance between selected locations.
* Find the smallest speed that satisfies a deadline.
* Find the largest minimum allocation among groups.
* Find the minimum number of resources required.

These problems may not provide a sorted array of answers. Instead, their possible answers form an ordered numerical range.

The key question is:

**Can we efficiently determine whether a candidate answer is feasible?**

If the answer is yes, and feasibility changes monotonically, Binary Search may be applicable.

# 🗁 Search Space

The search space is the range of all possible candidate answers.

Suppose a machine needs a processing capacity between `1` and `100` units per hour.

The possible answers are:

\[
S=\{1,2,3,\ldots,100\}
\]

Testing each candidate individually would require up to 100 checks.

Binary Search can reduce this range logarithmically if feasibility is monotonic.

For a search range:

\[
low\le answer\le high
\]

the midpoint is:

\[
mid=low+\left\lfloor\frac{high-low}{2}\right\rfloor
\]

The algorithm tests whether `mid` is feasible and eliminates the appropriate half.

# 🗁 Feasibility Function

A feasibility function determines whether a candidate answer satisfies the problem constraints.

It is commonly represented as:

\[
feasible(x)\in\{true,false\}
\]

For example:

```typescript
function isFeasible(
  capacity: number
): boolean {
  return capacity >= 50;
}
```

A real problem may require calculations involving arrays, scheduling, allocation, or resource constraints.

The feasibility function should be correct and efficient because Binary Search may invoke it many times.

# 🗁 Monotonicity

Monotonicity is the most important requirement for Search on Answer.

A Boolean predicate is monotonic if its result changes at most once when candidates are examined in increasing order.

There are two common patterns.

**False to True**

A candidate becomes feasible once it reaches a minimum threshold.

```text
Candidate:  1  2  3  4  5  6  7  8  9  10
Feasible:   F  F  F  F  T  T  T  T  T  T
```

The objective is to find the first `true`.

This is useful for minimum-value problems.

**True to False**

A candidate remains feasible until it exceeds a maximum threshold.

```text
Candidate:  1  2  3  4  5  6  7  8  9  10
Feasible:   T  T  T  T  T  F  F  F  F  F
```

The objective is to find the last `true`.

This is useful for maximum-value problems.

# 🗁 Monotonicity Visualization

```mermaid
flowchart TD
    A["Define candidate answer range"] --> B["Choose midpoint"]
    B --> C["Evaluate feasibility(mid)"]
    C --> D{"Feasible?"}
    D -->|Yes| E["Record candidate if needed"]
    D -->|No| F["Discard infeasible region"]
    E --> G["Narrow search toward boundary"]
    F --> G
    G --> H{"Search interval remains?"}
    H -->|Yes| B
    H -->|No| I["Return optimal boundary"]
```

# 🗁 First Feasible Answer

When feasibility changes from `false` to `true`, the objective is to find the smallest feasible candidate.

The search interval is half-open:

\[
[left,right)
\]

Implementation:

```typescript
function firstFeasible(
  low: number,
  high: number,
  feasible: (value: number) => boolean
): number {
  let left = low;
  let right = high;

  while (left < right) {
    const middle =
      left + Math.floor((right - left) / 2);

    if (feasible(middle)) {
      right = middle;
    } else {
      left = middle + 1;
    }
  }

  return left;
}
```

The implementation assumes:

* `low` is a valid lower search boundary.
* `high` is an exclusive upper boundary.
* A feasible answer exists within the represented range, including `low` through `high - 1`.
* The predicate changes monotonically from false to true.

If no feasible answer exists, the function returns `high`. The caller must decide whether that represents a valid sentinel or an impossible problem.

Example:

```typescript
const answer = firstFeasible(
  1,
  101,
  (capacity) => capacity >= 50
);

console.log(answer);
// 50
```

# 🗁 Last Feasible Answer

When feasibility changes from `true` to `false`, the objective is to find the largest feasible candidate.

```typescript
function lastFeasible(
  low: number,
  high: number,
  feasible: (value: number) => boolean
): number {
  let left = low;
  let right = high;

  while (left < right) {
    const middle =
      left + Math.floor((right - left + 1) / 2);

    if (feasible(middle)) {
      left = middle;
    } else {
      right = middle - 1;
    }
  }

  return left;
}
```

The upper midpoint is intentional. It prevents the algorithm from repeatedly selecting the lower boundary when only two candidates remain.

The implementation assumes a feasible answer exists in the inclusive interval.

Example:

```typescript
const answer = lastFeasible(
  1,
  100,
  (value) => value <= 50
);

console.log(answer);
// 50
```

# 🗁 Problem: Minimum Shipping Capacity

A shipping company must transport packages in their original order within a given number of days.

Each package has a weight, and the ship has a maximum carrying capacity per day.

The objective is to find the minimum ship capacity required to deliver all packages within the deadline.

Example:

```typescript
const weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const days = 5;
```

The ship must carry packages in order.

A candidate capacity is feasible if all packages can be delivered within the available days.

**Determine the Search Space**

The minimum possible capacity is the heaviest package:

\[
low=\max(weights)
\]

The maximum possible capacity is the sum of all package weights:

\[
high=\sum weights
\]

Therefore:

\[
10\le capacity\le55
\]

**Implement the Feasibility Function**

```typescript
function canShipWithinDays(
  weights: readonly number[],
  capacity: number,
  maxDays: number
): boolean {
  let daysUsed = 1;
  let currentLoad = 0;

  for (const weight of weights) {
    if (weight > capacity) {
      return false;
    }

    if (currentLoad + weight > capacity) {
      daysUsed++;
      currentLoad = weight;
    } else {
      currentLoad += weight;
    }

    if (daysUsed > maxDays) {
      return false;
    }
  }

  return true;
}
```

**Implement Search on Answer**

```typescript
function minimumShipCapacity(
  weights: readonly number[],
  days: number
): number {
  if (weights.length === 0) {
    return 0;
  }

  if (
    !Number.isInteger(days) ||
    days < 1 ||
    days > weights.length
  ) {
    throw new RangeError(
      "Days must be between 1 and the number of packages."
    );
  }

  if (
    weights.some(
      (weight) =>
        !Number.isSafeInteger(weight) ||
        weight <= 0
    )
  ) {
    throw new RangeError(
      "Package weights must be positive safe integers."
    );
  }

  let low = Math.max(...weights);
  let high = weights.reduce(
    (sum, weight) => sum + weight,
    0
  );

  if (!Number.isSafeInteger(high)) {
    throw new RangeError(
      "Total package weight exceeds safe integer range."
    );
  }

  while (low < high) {
    const middle =
      low + Math.floor((high - low) / 2);

    if (
      canShipWithinDays(weights, middle, days)
    ) {
      high = middle;
    } else {
      low = middle + 1;
    }
  }

  return low;
}

console.log(
  minimumShipCapacity(
    [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    5
  )
);

// 15
```

The minimum feasible capacity is `15`.

**Complexity Analysis**

Let:

* \(n\) be the number of packages.
* \(W\) be the sum of all package weights.
* \(M\) be the heaviest package.

The feasibility function takes \(O(n)\) time.

The search range contains at most \(W-M+1\) integer candidates.

Therefore:

\[
T(n)=O(n\log(W-M+1))
\]

Auxiliary space:

\[
S(n)=O(1)
\]

The implementation uses an iterative search and does not allocate additional data structures proportional to the input size.

# 🗁 Problem: Minimum Eating Speed

A worker must process several piles of items before a deadline.

The worker processes each pile at a constant integer speed and can work on only one pile at a time.

The objective is to find the minimum speed that completes all piles within the available hours.

For a pile containing \(p\) items and speed \(k\), required hours are:

\[
hours=\left\lceil\frac{p}{k}\right\rceil
\]

The total hours are:

\[
H(k)=\sum_{i=1}^{n}
\left\lceil\frac{p_i}{k}\right\rceil
\]

The candidate speed is feasible if:

\[
H(k)\le h
\]

Implementation:

```typescript
function canFinishPiles(
  piles: readonly number[],
  speed: number,
  maxHours: number
): boolean {
  let hours = 0;

  for (const pile of piles) {
    hours += Math.ceil(pile / speed);

    if (hours > maxHours) {
      return false;
    }
  }

  return true;
}

function minimumEatingSpeed(
  piles: readonly number[],
  hours: number
): number {
  if (piles.length === 0) {
    return 0;
  }

  if (
    piles.some(
      (pile) =>
        !Number.isSafeInteger(pile) ||
        pile <= 0
    )
  ) {
    throw new RangeError(
      "Pile sizes must be positive safe integers."
    );
  }

  if (
    !Number.isInteger(hours) ||
    hours < piles.length
  ) {
    throw new RangeError(
      "Available hours must be at least the number of piles."
    );
  }

  let low = 1;
  let high = Math.max(...piles);

  while (low < high) {
    const middle =
      low + Math.floor((high - low) / 2);

    if (
      canFinishPiles(piles, middle, hours)
    ) {
      high = middle;
    } else {
      low = middle + 1;
    }
  }

  return low;
}

console.log(
  minimumEatingSpeed([3, 6, 7, 11], 8)
);

// 4
```

The minimum feasible speed is `4`.

**Complexity Analysis**

Let:

* \(n\) be the number of piles.
* \(P\) be the maximum pile size.

Each feasibility check takes \(O(n)\) time.

The search range contains \(P\) possible speeds.

\[
T(n)=O(n\log P)
\]

Auxiliary space:

\[
S(n)=O(1)
\]

# 🗁 Problem: Allocate Books

A collection of books must be divided among students.

Each student receives a contiguous sequence of books, and every book must be allocated exactly once.

The objective is to minimize the maximum number of pages assigned to any student.

Example:

```typescript
const pages = [12, 34, 67, 90];

const students = 2;
```

A candidate maximum page count is feasible if the books can be divided into at most the allowed number of contiguous groups.

The feasibility function greedily assigns as many consecutive books as possible without exceeding the candidate limit.

```typescript
function canAllocateBooks(
  pages: readonly number[],
  students: number,
  limit: number
): boolean {
  let studentsUsed = 1;
  let currentPages = 0;

  for (const pageCount of pages) {
    if (pageCount > limit) {
      return false;
    }

    if (currentPages + pageCount > limit) {
      studentsUsed++;
      currentPages = pageCount;
    } else {
      currentPages += pageCount;
    }

    if (studentsUsed > students) {
      return false;
    }
  }

  return true;
}
```

Search implementation:

```typescript
function allocateBooks(
  pages: readonly number[],
  students: number
): number {
  if (pages.length === 0) {
    return students === 0 ? 0 : -1;
  }

  if (
    !Number.isInteger(students) ||
    students < 1 ||
    students > pages.length
  ) {
    return -1;
  }

  if (
    pages.some(
      (pageCount) =>
        !Number.isSafeInteger(pageCount) ||
        pageCount <= 0
    )
  ) {
    throw new RangeError(
      "Page counts must be positive safe integers."
    );
  }

  let low = Math.max(...pages);
  let high = pages.reduce(
    (sum, pageCount) => sum + pageCount,
    0
  );

  if (!Number.isSafeInteger(high)) {
    throw new RangeError(
      "Total page count exceeds safe integer range."
    );
  }

  while (low < high) {
    const middle =
      low + Math.floor((high - low) / 2);

    if (
      canAllocateBooks(
        pages,
        students,
        middle
      )
    ) {
      high = middle;
    } else {
      low = middle + 1;
    }
  }

  return low;
}

console.log(
  allocateBooks([12, 34, 67, 90], 2)
);

// 113
```

The answer is `113`, because the optimal contiguous allocation is:

```text
Student 1: 12 + 34 + 67 = 113
Student 2: 90           = 90
```

This implementation solves the standard positive-page-count problem where the number of students cannot exceed the number of books.

**Complexity Analysis**

Let \(n\) be the number of books and \(S\) be the sum of page counts.

* Feasibility check: \(O(n)\).
* Binary Search iterations: \(O(\log S)\).
* Total time: \(O(n\log S)\).
* Auxiliary space: \(O(1)\).

# 🗁 Problem: Aggressive Placement

Suppose several locations are arranged along a straight line.

A number of items must be placed at selected locations while maximizing the minimum distance between any two placements.

The objective is to find the maximum feasible minimum distance.

Example:

```typescript
const positions = [1, 2, 4, 8, 9];

const itemCount = 3;
```

For a candidate minimum distance `d`, determine whether all items can be placed while maintaining at least `d` distance between consecutive selected locations.

A greedy feasibility check works as follows:

1. Sort the positions.
2. Place the first item at the first available position.
3. Place each subsequent item at the earliest position at least `d` units away from the previous placement.
4. Check whether enough items can be placed.

```typescript
function canPlaceItems(
  positions: readonly number[],
  itemCount: number,
  minDistance: number
): boolean {
  let placed = 1;
  let lastPosition = positions[0];

  for (let i = 1; i < positions.length; i++) {
    if (
      positions[i] - lastPosition >= minDistance
    ) {
      placed++;
      lastPosition = positions[i];

      if (placed >= itemCount) {
        return true;
      }
    }
  }

  return placed >= itemCount;
}
```

Search implementation:

```typescript
function maximumMinimumDistance(
  input: readonly number[],
  itemCount: number
): number {
  if (
    !Number.isInteger(itemCount) ||
    itemCount < 1 ||
    itemCount > input.length
  ) {
    throw new RangeError(
      "Item count must be between 1 and the number of positions."
    );
  }

  if (
    input.some(
      (position) => !Number.isFinite(position)
    )
  ) {
    throw new RangeError(
      "Positions must be finite numbers."
    );
  }

  const positions = [...input].sort(
    (a, b) => a - b
  );

  if (itemCount === 1) {
    return 0;
  }

  let low = 0;
  let high =
    positions[positions.length - 1] -
    positions[0];

  while (low < high) {
    const middle =
      low + Math.ceil((high - low) / 2);

    if (
      canPlaceItems(
        positions,
        itemCount,
        middle
      )
    ) {
      low = middle;
    } else {
      high = middle - 1;
    }
  }

  return low;
}

console.log(
  maximumMinimumDistance([1, 2, 4, 8, 9], 3)
);

// 3
```

The maximum minimum distance is `3`.

One optimal placement is:

```text
Position 1
Position 4
Position 8
```

The distances are `3` and `4`, so the minimum distance is `3`.

**Complexity Analysis**

Let:

* \(n\) be the number of positions.
* \(R\) be the difference between the maximum and minimum positions.

Sorting requires:

\[
O(n\log n)
\]

Each feasibility check requires:

\[
O(n)
\]

The binary search requires:

\[
O(\log(R+1))
\]

Therefore:

\[
T(n)=O(n\log n+n\log(R+1))
\]

The sorted copy requires \(O(n)\) auxiliary space.

# 🗁 Recognizing Search on Answer Problems

A problem may be suitable for Search on Answer when several characteristics appear together.

**Optimization Objective**

The problem asks for a minimum or maximum value.

**Ordered Candidate Space**

Possible answers can be arranged numerically.

**Efficient Feasibility Check**

A candidate answer can be validated without solving the original optimization problem completely.

**Monotonic Feasibility**

Increasing or decreasing the candidate consistently changes feasibility in one direction.

For example, if a shipping capacity is sufficient, any larger capacity is also sufficient.

# 🗁 Designing a Feasibility Function

A good feasibility function should be:

* Correct for every candidate in the search range.
* Monotonic under the problem's constraints.
* Efficient enough to call repeatedly.
* Independent of mutable state left by previous calls.
* Careful about integer and numerical boundaries.

A typical structure is:

```typescript
function feasible(
  candidate: number
): boolean {
  // Evaluate whether the candidate satisfies
  // all required constraints.

  return true;
}
```

The function should answer the decision problem, not attempt to calculate the optimal answer itself.

# 🗁 Search Range Construction

Selecting the correct lower and upper boundaries is essential.

A range that is too narrow may exclude the correct answer.

A range that is unnecessarily large increases the number of iterations.

Common techniques include:

| Problem Objective | Lower Boundary | Upper Boundary |
|---|---|---|
| Minimum capacity | Largest individual item | Sum of all items |
| Minimum processing speed | Minimum possible speed | Maximum workload |
| Minimum time | Zero or minimum task duration | A valid completion-time upper bound |
| Maximum minimum distance | Zero | Maximum coordinate difference |
| Minimum maximum allocation | Largest individual allocation | Total allocation |

The bounds must be derived from the problem's constraints.

# 🗁 Boundary and Sentinel Handling

Search on Answer implementations often use one of two approaches.

**Inclusive Search Range**

Both boundaries are valid candidates:

\[
low\le answer\le high
\]

This is appropriate when a feasible answer is guaranteed to exist within the range.

**Half-Open Search Range**

The lower boundary is included and the upper boundary is excluded:

\[
low\le answer<high
\]

The upper boundary can act as a sentinel when no feasible answer exists below it.

For example, finding the first feasible integer can use an exclusive upper bound.

The choice of interval convention must remain consistent throughout the implementation.

# 🗁 Integer and Numerical Precision

Search on Answer often operates on integer candidates, such as:

* Capacity.
* Number of resources.
* Processing speed.
* Time units.
* Distances measured in integer coordinates.

For integer search, use:

```typescript
const middle =
  low + Math.floor((high - low) / 2);
```

For maximizing a feasible integer answer, an upper midpoint can be used:

```typescript
const middle =
  low + Math.ceil((high - low) / 2);
```

For floating-point answers, a fixed number of iterations or an explicit tolerance may be more appropriate.

Floating-point comparisons require care because decimal values cannot always be represented exactly in binary floating-point arithmetic.

# 🗁 Search on Answer Complexity

Let:

* \(R\) be the number of candidate values in the search range.
* \(F(n)\) be the time complexity of one feasibility check.

Binary Search performs \(O(\log R)\) feasibility checks.

Therefore:

\[
T(n)=O(F(n)\log R)
\]

If feasibility requires a linear traversal:

\[
F(n)=O(n)
\]

Then:

\[
T(n)=O(n\log R)
\]

The total auxiliary space depends on the feasibility implementation and any preprocessing.

# 🗁 Common Mistakes

* Applying Binary Search without proving monotonicity.
* Defining incorrect lower or upper bounds.
* Searching for a minimum when the problem requires a maximum.
* Using the wrong midpoint rounding direction.
* Updating boundaries incorrectly.
* Forgetting impossible cases.
* Assuming a feasible solution exists without checking.
* Using an inefficient feasibility function.
* Sorting input unnecessarily or modifying caller-owned data.
* Ignoring integer overflow or JavaScript safe-integer limits.
* Failing to test boundary candidates.

# 🗁 Testing Search on Answer

A useful test suite should cover:

* Smallest valid candidate.
* Largest valid candidate.
* All candidates feasible.
* No candidate feasible.
* Exactly one feasible candidate.
* Multiple possible optimal candidates.
* Empty input where permitted.
* Invalid constraints.
* Duplicate values.
* Large input sizes.

For optimization problems, test the feasibility function independently from the Binary Search implementation.

This separates two different sources of errors:

* Incorrect feasibility logic.
* Incorrect search-boundary logic.

# 🗁 Practical Exercises

**Beginner**

* Find the minimum integer greater than a threshold.
* Find the first feasible capacity.
* Find the last feasible resource allocation.
* Find the minimum processing speed.
* Find the minimum number of days required for a workload.

**Intermediate**

* Minimum ship capacity within a deadline.
* Minimum eating speed.
* Allocate books among students.
* Split an array to minimize the largest partition sum.
* Find the maximum minimum distance between placements.
* Find the minimum time required for machines to complete production.

**Advanced**

* Minimize the maximum workload across workers.
* Maximize the minimum score among selected groups.
* Find the smallest divisor satisfying a threshold.
* Find the minimum time to complete parallel tasks.
* Solve a floating-point optimization problem using tolerance-based Binary Search.
* Design a hybrid feasibility strategy for a large search space.

# 🗁 Key Takeaways

* Search on Answer applies Binary Search to a solution space.
* The core requirement is a monotonic feasibility predicate.
* Minimum-value problems commonly use a false-to-true predicate.
* Maximum-value problems commonly use a true-to-false predicate.
* The feasibility function must be correct and efficient.
* Search boundaries must contain the optimal answer.
* The overall time complexity is generally \(O(F(n)\log R)\).
* This technique is especially useful for scheduling, allocation, capacity, speed, and distance optimization problems.
