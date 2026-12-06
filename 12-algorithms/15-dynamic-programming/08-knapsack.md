# Knapsack Problem

The Knapsack Problem is a family of optimization problems in which a collection of items must be selected under a limited capacity or resource constraint.

Each item has an associated weight and value. The objective is to maximize the total value without exceeding the available capacity.

Knapsack problems are fundamental applications of Dynamic Programming because they demonstrate state design, decision-making, recurrence relations, state transitions, and space optimization.

# 🗁 Knapsack Problem Fundamentals

Consider a collection of items:

| Item | Weight | Value |
|---|---:|---:|
| A | 2 | 12 |
| B | 1 | 10 |
| C | 3 | 20 |
| D | 2 | 15 |

Suppose the maximum capacity is `5`.

The objective is to select a subset of items satisfying:

\[
\sum_{i \in S} weight_i \leq W
\]

while maximizing:

\[
\sum_{i \in S} value_i
\]

Here:

* `S` is the set of selected items.
* `weight[i]` is the weight of item `i`.
* `value[i]` is the value of item `i`.
* `W` is the maximum capacity.

For the example, selecting items A, B, and D gives:

\[
Weight = 2 + 1 + 2 = 5
\]

\[
Value = 12 + 10 + 15 = 37
\]

The maximum achievable value is `37`.

# 🗁 Types of Knapsack Problems

The main variations differ in how many times an item may be selected.

| Variation | Item Selection | Common Solution |
|---|---|---|
| 0/1 Knapsack | Each item at most once | Dynamic Programming |
| Unbounded Knapsack | Unlimited copies | Dynamic Programming |
| Bounded Knapsack | Limited copies | Dynamic Programming |
| Fractional Knapsack | Any fraction of an item | Greedy Algorithm |
| Multiple Knapsack | Multiple containers | Advanced DP or optimization |
| Multidimensional Knapsack | Multiple resource constraints | Multidimensional DP |

The distinction between these variations is important because their transitions and iteration directions differ.

# 🗁 0/1 Knapsack Problem

In 0/1 Knapsack, each item has exactly two possible decisions:

* Take the item.
* Skip the item.

An item cannot be selected more than once.

Define:

\[
DP[i][w] =
\text{maximum value using the first } i
\text{ items with capacity } w
\]

For each item, there are two possibilities.

**Skip the current item**

\[
DP[i-1][w]
\]

**Take the current item**

This is possible only when its weight does not exceed the available capacity.

\[
value[i-1] + DP[i-1][w-weight[i-1]]
\]

The recurrence is:

\[
DP[i][w] =
\begin{cases}
DP[i-1][w] & weight[i-1] > w\\
\max(DP[i-1][w], value[i-1]+DP[i-1][w-weight[i-1]]) & \text{otherwise}
\end{cases}
\]

Base cases:

\[
DP[0][w] = 0
\]

\[
DP[i][0] = 0
\]

# 🗁 0/1 Knapsack Implementation

```typescript
function knapsack01(
  weights: number[],
  values: number[],
  capacity: number
): number {
  if (
    weights.length !== values.length ||
    !Number.isInteger(capacity) ||
    capacity < 0
  ) {
    throw new Error("Invalid knapsack input");
  }

  if (
    weights.some(
      weight => !Number.isInteger(weight) || weight <= 0
    ) ||
    values.some(value => !Number.isFinite(value))
  ) {
    throw new Error("Invalid item data");
  }

  const n = weights.length;

  const dp: number[][] = Array.from(
    { length: n + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= n; i++) {
    const weight = weights[i - 1];
    const value = values[i - 1];

    for (let w = 0; w <= capacity; w++) {
      dp[i][w] = dp[i - 1][w];

      if (weight <= w) {
        dp[i][w] = Math.max(
          dp[i][w],
          value + dp[i - 1][w - weight]
        );
      }
    }
  }

  return dp[n][capacity];
}

console.log(
  knapsack01([2, 1, 3, 2], [12, 10, 20, 15], 5)
); // 37
```

**Complexity analysis**

Let:

* `n` be the number of items.
* `W` be the maximum capacity.

Then:

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

This is pseudo-polynomial time because the complexity depends on the numeric value of the capacity, rather than the number of bits needed to represent it.

# 🗁 Understanding the 0/1 Knapsack DP Table

For the example:

```typescript
const weights = [2, 1, 3, 2];
const values = [12, 10, 20, 15];
const capacity = 5;
```

The DP table represents the maximum achievable value after considering each item.

| Items Considered | Capacity 0 | Capacity 1 | Capacity 2 | Capacity 3 | Capacity 4 | Capacity 5 |
|---|---:|---:|---:|---:|---:|---:|
| None | 0 | 0 | 0 | 0 | 0 | 0 |
| A | 0 | 0 | 12 | 12 | 12 | 12 |
| A, B | 0 | 10 | 12 | 22 | 22 | 22 |
| A, B, C | 0 | 10 | 12 | 22 | 30 | 32 |
| A, B, C, D | 0 | 10 | 15 | 25 | 30 | 37 |

The final state is:

\[
DP[4][5] = 37
\]

# 🗁 Reconstructing Selected Items

The maximum value does not identify which items were selected.

To reconstruct the selection, start at `dp[n][capacity]` and compare each state with the previous row.

If:

\[
DP[i][w] \neq DP[i-1][w]
\]

then the current item was selected.

Reduce the remaining capacity by its weight and continue with the previous item.

Implementation:

```typescript
type KnapsackResult = {
  maxValue: number;
  selectedIndices: number[];
  totalWeight: number;
};

function solveKnapsack01(
  weights: number[],
  values: number[],
  capacity: number
): KnapsackResult {
  if (
    weights.length !== values.length ||
    !Number.isInteger(capacity) ||
    capacity < 0
  ) {
    throw new Error("Invalid knapsack input");
  }

  if (
    weights.some(
      weight => !Number.isInteger(weight) || weight <= 0
    ) ||
    values.some(value => !Number.isFinite(value))
  ) {
    throw new Error("Invalid item data");
  }

  const n = weights.length;

  const dp: number[][] = Array.from(
    { length: n + 1 },
    () => new Array<number>(capacity + 1).fill(0)
  );

  for (let i = 1; i <= n; i++) {
    const weight = weights[i - 1];
    const value = values[i - 1];

    for (let w = 0; w <= capacity; w++) {
      dp[i][w] = dp[i - 1][w];

      if (weight <= w) {
        dp[i][w] = Math.max(
          dp[i][w],
          value + dp[i - 1][w - weight]
        );
      }
    }
  }

  const selectedIndices: number[] = [];

  let remainingCapacity = capacity;

  for (let i = n; i > 0; i--) {
    if (
      dp[i][remainingCapacity] !==
      dp[i - 1][remainingCapacity]
    ) {
      selectedIndices.push(i - 1);
      remainingCapacity -= weights[i - 1];
    }
  }

  selectedIndices.reverse();

  const totalWeight = selectedIndices.reduce(
    (sum, index) => sum + weights[index],
    0
  );

  return {
    maxValue: dp[n][capacity],
    selectedIndices,
    totalWeight
  };
}

console.log(
  solveKnapsack01(
    [2, 1, 3, 2],
    [12, 10, 20, 15],
    5
  )
);

// {
//   maxValue: 37,
//   selectedIndices: [0, 1, 3],
//   totalWeight: 5
// }
```

When two choices have equal values, this reconstruction rule may prefer skipping the current item. Other optimal selections may exist.

**Complexity analysis**

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(nW)\).

# 🗁 Space-Optimized 0/1 Knapsack

The two-dimensional table can be compressed into a single array.

The important rule is to iterate capacity in descending order.

```typescript
function knapsack01Optimized(
  weights: number[],
  values: number[],
  capacity: number
): number {
  if (
    weights.length !== values.length ||
    !Number.isInteger(capacity) ||
    capacity < 0
  ) {
    throw new Error("Invalid knapsack input");
  }

  if (
    weights.some(
      weight => !Number.isInteger(weight) || weight <= 0
    ) ||
    values.some(value => !Number.isFinite(value))
  ) {
    throw new Error("Invalid item data");
  }

  const dp: number[] = new Array(capacity + 1).fill(0);

  for (let i = 0; i < weights.length; i++) {
    const weight = weights[i];
    const value = values[i];

    for (let w = capacity; w >= weight; w--) {
      dp[w] = Math.max(
        dp[w],
        value + dp[w - weight]
      );
    }
  }

  return dp[capacity];
}

console.log(
  knapsack01Optimized(
    [2, 1, 3, 2],
    [12, 10, 20, 15],
    5
  )
); // 37
```

Why descending iteration?

When processing an item, the state `dp[w - weight]` must still represent the result before considering that item.

Descending iteration prevents the current item from being reused during the same iteration.

**Complexity analysis**

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(W)\).

# 🗁 Unbounded Knapsack

In Unbounded Knapsack, each item can be selected an unlimited number of times.

The objective remains maximizing total value without exceeding the capacity.

Define:

\[
DP[w] = \text{maximum value achievable with capacity } w
\]

For every item that fits:

\[
DP[w] =
\max(DP[w], value[i] + DP[w-weight[i]])
\]

The implementation processes capacity in ascending order so that the current item can be reused.

```typescript
function unboundedKnapsack(
  weights: number[],
  values: number[],
  capacity: number
): number {
  if (
    weights.length !== values.length ||
    !Number.isInteger(capacity) ||
    capacity < 0
  ) {
    throw new Error("Invalid knapsack input");
  }

  if (
    weights.some(
      weight => !Number.isInteger(weight) || weight <= 0
    ) ||
    values.some(value => !Number.isFinite(value))
  ) {
    throw new Error("Invalid item data");
  }

  const dp: number[] = new Array(capacity + 1).fill(0);

  for (let i = 0; i < weights.length; i++) {
    const weight = weights[i];
    const value = values[i];

    for (let w = weight; w <= capacity; w++) {
      dp[w] = Math.max(
        dp[w],
        value + dp[w - weight]
      );
    }
  }

  return dp[capacity];
}

console.log(
  unboundedKnapsack(
    [2, 3, 4],
    [10, 20, 30],
    7
  )
); // 40
```

The optimal selection is two items of weight `2` and one item of weight `3`.

Total weight:

\[
2 + 2 + 3 = 7
\]

Total value:

\[
10 + 10 + 20 = 40
\]

**Complexity analysis**

* Time complexity: \(O(nW)\).
* Auxiliary space complexity: \(O(W)\).

# 🗁 0/1 vs Unbounded Knapsack

The main difference is the iteration direction.

| Property | 0/1 Knapsack | Unbounded Knapsack |
|---|---|---|
| Item reuse | At most once | Unlimited |
| Capacity iteration | Descending | Ascending |
| Previous state | Previous item layer | Current item layer |
| Space-optimized DP | One-dimensional | One-dimensional |
| Time complexity | \(O(nW)\) | \(O(nW)\) |
| Space complexity | \(O(W)\) | \(O(W)\) |

The transition may look almost identical, but the iteration direction changes which states are available.

# 🗁 Bounded Knapsack

In Bounded Knapsack, each item type has a limited quantity.

For example:

| Item | Weight | Value | Quantity |
|---|---:|---:|---:|
| A | 2 | 10 | 3 |
| B | 3 | 15 | 2 |

An item can be selected zero times or up to its available quantity.

A straightforward approach processes each available copy as an independent 0/1 item.

```typescript
type BoundedItem = {
  weight: number;
  value: number;
  quantity: number;
};

function boundedKnapsack(
  items: BoundedItem[],
  capacity: number
): number {
  if (!Number.isInteger(capacity) || capacity < 0) {
    throw new Error("Capacity must be a non-negative integer");
  }

  if (
    items.some(item =>
      !Number.isInteger(item.weight) ||
      item.weight <= 0 ||
      !Number.isFinite(item.value) ||
      !Number.isInteger(item.quantity) ||
      item.quantity < 0
    )
  ) {
    throw new Error("Invalid bounded item");
  }

  const dp: number[] = new Array(capacity + 1).fill(0);

  for (const item of items) {
    for (let copy = 0; copy < item.quantity; copy++) {
      for (
        let w = capacity;
        w >= item.weight;
        w--
      ) {
        dp[w] = Math.max(
          dp[w],
          item.value + dp[w - item.weight]
        );
      }
    }
  }

  return dp[capacity];
}

console.log(
  boundedKnapsack(
    [
      { weight: 2, value: 10, quantity: 3 },
      { weight: 3, value: 15, quantity: 2 }
    ],
    10
  )
); // 50
```

**Complexity analysis**

Let:

* `W` be the capacity.
* `q[i]` be the quantity of item type `i`.
* `n` be the number of item types.

Then:

* Time complexity: \(O(W \sum q[i])\).
* Auxiliary space complexity: \(O(W)\).

This implementation is simple but may be inefficient when quantities are large.

A more efficient bounded-knapsack approach uses binary decomposition to transform quantities into groups of 0/1 items.

# 🗁 Binary Decomposition Optimization

A quantity can be represented using groups of powers of two.

For example, quantity `13` can be split into groups:

```text
1, 2, 4, 6
```

These groups allow every quantity from zero through thirteen to be represented as a subset.

Each group becomes a virtual 0/1 item:

* Group weight = original weight × group quantity.
* Group value = original value × group quantity.

Implementation:

```typescript
type BoundedItemInput = {
  weight: number;
  value: number;
  quantity: number;
};

function boundedKnapsackOptimized(
  items: BoundedItemInput[],
  capacity: number
): number {
  if (!Number.isInteger(capacity) || capacity < 0) {
    throw new Error("Invalid capacity");
  }

  const dp: number[] = new Array(capacity + 1).fill(0);

  for (const item of items) {
    if (
      !Number.isInteger(item.weight) ||
      item.weight <= 0 ||
      !Number.isFinite(item.value) ||
      !Number.isInteger(item.quantity) ||
      item.quantity < 0
    ) {
      throw new Error("Invalid bounded item");
    }

    let remaining = item.quantity;
    let groupSize = 1;

    while (remaining > 0) {
      const count = Math.min(groupSize, remaining);

      const groupWeight = item.weight * count;
      const groupValue = item.value * count;

      if (groupWeight <= capacity) {
        for (
          let w = capacity;
          w >= groupWeight;
          w--
        ) {
          dp[w] = Math.max(
            dp[w],
            groupValue + dp[w - groupWeight]
          );
        }
      }

      remaining -= count;
      groupSize *= 2;
    }
  }

  return dp[capacity];
}

console.log(
  boundedKnapsackOptimized(
    [
      { weight: 2, value: 10, quantity: 3 },
      { weight: 3, value: 15, quantity: 2 }
    ],
    10
  )
); // 50
```

**Complexity analysis**

Let `Q` be the total number of item copies across all types.

Binary decomposition creates \(O(\log(q[i] + 1))\) groups per item type.

* Time complexity: \(O(W \sum \log(q[i] + 1))\).
* Auxiliary space complexity: \(O(W)\).

The optimization is useful when quantities are large relative to the number of item types.

# 🗁 Fractional Knapsack

Fractional Knapsack allows selecting part of an item.

For example, if an item weighs `10` units, it is possible to select only `4` units of it.

Define the value density:

\[
Ratio_i = \frac{value_i}{weight_i}
\]

The optimal strategy is to select items in descending order of value density.

Unlike 0/1 Knapsack, Fractional Knapsack is solved optimally using a greedy algorithm.

Implementation:

```typescript
type FractionalItem = {
  weight: number;
  value: number;
};

function fractionalKnapsack(
  items: FractionalItem[],
  capacity: number
): number {
  if (!Number.isFinite(capacity) || capacity < 0) {
    throw new Error("Capacity must be non-negative and finite");
  }

  if (
    items.some(item =>
      !Number.isFinite(item.weight) ||
      item.weight <= 0 ||
      !Number.isFinite(item.value) ||
      item.value < 0
    )
  ) {
    throw new Error("Invalid item");
  }

  const sorted = [...items].sort(
    (a, b) =>
      b.value / b.weight - a.value / a.weight
  );

  let remainingCapacity = capacity;
  let totalValue = 0;

  for (const item of sorted) {
    if (remainingCapacity === 0) {
      break;
    }

    const takenWeight = Math.min(
      item.weight,
      remainingCapacity
    );

    const fraction = takenWeight / item.weight;

    totalValue += item.value * fraction;
    remainingCapacity -= takenWeight;
  }

  return totalValue;
}

console.log(
  fractionalKnapsack(
    [
      { weight: 10, value: 60 },
      { weight: 20, value: 100 },
      { weight: 30, value: 120 }
    ],
    50
  )
); // 240
```

**Complexity analysis**

For `n` items:

* Sorting time: \(O(n \log n)\).
* Selection time: \(O(n)\).
* Overall time complexity: \(O(n \log n)\).
* Auxiliary space complexity: \(O(n)\) for the copied array and sorting storage.

The fractional problem has a greedy optimal solution, whereas the 0/1 version generally requires more advanced optimization.

# 🗁 Knapsack Problem Decision Flow

```mermaid
flowchart TD
    A["Knapsack Problem"] --> B{"Can items be divided?"}
    B -->|Yes| C["Fractional Knapsack"]
    C --> D["Greedy by value / weight"]
    B -->|No| E{"Can items be reused?"}
    E -->|No| F["0/1 Knapsack"]
    E -->|Unlimited| G["Unbounded Knapsack"]
    E -->|Limited quantity| H["Bounded Knapsack"]
    F --> I["DP with descending capacity"]
    G --> J["DP with ascending capacity"]
    H --> K["Bounded DP or binary decomposition"]
```

# 🗁 Knapsack Problem Optimization Techniques

Several techniques can improve knapsack implementations.

**One-dimensional DP**

Compress a two-dimensional table into one array when the recurrence permits it.

**Binary decomposition**

Convert bounded item quantities into a collection of 0/1 groups.

**Meet in the middle**

For relatively small item counts and large capacities, divide the items into two halves, enumerate subsets, and combine compatible results.

**Branch and bound**

Use upper bounds to prune branches that cannot improve the current best solution.

**Bitset optimization**

For subset-sum variants with integer weights, bitwise operations can process many reachable sums efficiently.

**Approximation algorithms**

For large instances, approximation schemes can provide solutions close to optimal with controlled resource usage.

# 🗁 Common Mistakes

**Using the wrong iteration direction**

Descending capacity is required for the standard one-dimensional 0/1 formulation. Ascending capacity is used for unbounded selection.

**Treating fractional and 0/1 problems as identical**

Fractional Knapsack has a greedy optimal strategy. The same strategy is not generally optimal for 0/1 Knapsack.

**Forgetting the capacity constraint**

An item can only be selected if its weight fits the remaining capacity.

**Using invalid item weights**

The implementations above require positive integer weights for DP indexing.

**Ignoring negative values**

The provided maximization implementations permit negative item values and allow selecting no items, so an empty selection can be optimal.

**Assuming greedy is always optimal**

Selecting the highest value or value-to-weight ratio first does not generally solve 0/1 Knapsack optimally.

**Ignoring pseudo-polynomial complexity**

An \(O(nW)\) algorithm can become expensive when `W` is very large.

**Losing reconstruction information**

A one-dimensional DP array is sufficient for the optimal value, but recovering selected items requires additional tracking or a full table.

# 🗁 Complexity Comparison

| Variant | Time Complexity | Auxiliary Space |
|---|---|---|
| 0/1 Knapsack, 2D | \(O(nW)\) | \(O(nW)\) |
| 0/1 Knapsack, optimized | \(O(nW)\) | \(O(W)\) |
| Unbounded Knapsack | \(O(nW)\) | \(O(W)\) |
| Bounded Knapsack, direct | \(O(W\sum q[i])\) | \(O(W)\) |
| Bounded Knapsack, binary decomposition | \(O(W\sum \log(q[i]+1))\) | \(O(W)\) |
| Fractional Knapsack | \(O(n\log n)\) | \(O(n)\) |

Here, `n` represents the number of item types, `W` represents capacity, and `q[i]` represents the available quantity of item type `i`.

# 🗁 Key Takeaways

* Knapsack problems optimize value under a capacity constraint.
* 0/1 Knapsack allows each item to be selected at most once.
* Unbounded Knapsack allows unlimited reuse.
* Bounded Knapsack limits the number of copies.
* Fractional Knapsack permits partial item selection and is solved optimally using greedy selection by value density.
* The standard 0/1 DP transition uses descending capacity.
* Unbounded Knapsack uses ascending capacity.
* Binary decomposition improves the direct bounded-knapsack approach.
* Standard DP solutions often run in pseudo-polynomial time.
* Reconstruction requires retaining enough information about selection decisions.

# 🗁 Practice Exercises

1. Implement 0/1 Knapsack using a two-dimensional DP table.
2. Optimize 0/1 Knapsack to use one-dimensional space.
3. Reconstruct the selected items from a 0/1 Knapsack solution.
4. Implement Unbounded Knapsack using ascending capacity iteration.
5. Solve the coin change minimum-count problem.
6. Count the number of ways to make a target amount.
7. Implement Bounded Knapsack using direct item expansion.
8. Optimize Bounded Knapsack using binary decomposition.
9. Implement Fractional Knapsack using a greedy strategy.
10. Construct a counterexample showing why value-density greedy selection is not always optimal for 0/1 Knapsack.
11. Compare DP, greedy, meet-in-the-middle, and branch-and-bound approaches.
12. Analyze how the capacity value affects the practicality of \(O(nW)\) algorithms.

For each exercise, identify the item-selection constraints, define the DP state, derive the transition, justify the iteration direction, and analyze time and auxiliary space complexity.
