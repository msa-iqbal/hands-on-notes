# Fractional Knapsack

The Fractional Knapsack Problem is a classic greedy optimization problem in which items have weights and values, and the objective is to maximize the total value placed into a knapsack with a fixed capacity.

Unlike the 0/1 Knapsack Problem, fractional knapsack allows an item to be divided. You can take an entire item or any fraction of it.

This flexibility makes a greedy strategy optimal: always select the available item with the highest value per unit of weight.

Fractional knapsack is an important example of how a locally optimal choice can produce a globally optimal solution when the problem has the appropriate mathematical properties.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the fractional knapsack problem.
* Calculate value-to-weight ratios.
* Apply a greedy selection strategy.
* Implement fractional knapsack in TypeScript.
* Prove why the greedy strategy is optimal.
* Analyze time and space complexity.
* Distinguish fractional knapsack from 0/1 knapsack.
* Recognize practical applications and common implementation mistakes.

# 🗁 Problem Definition

Suppose a knapsack has a maximum capacity \(W\).

You are given \(n\) items. Each item has:

* A weight \(w_i\).
* A value \(v_i\).

You may select any fraction of an item.

The objective is to maximize the total value without exceeding the knapsack capacity.

The mathematical formulation is:

\[
\text{Maximize } \sum_{i=1}^{n} x_i v_i
\]

Subject to:

\[
\sum_{i=1}^{n} x_i w_i \leq W
\]

And:

\[
0 \leq x_i \leq 1
\]

Here, \(x_i\) represents the fraction of item \(i\) selected.

* \(x_i = 0\): Do not select the item.
* \(x_i = 1\): Select the entire item.
* \(0 < x_i < 1\): Select only a fraction.

# 🗁 Example

Consider a knapsack with capacity 50 units.

Available items:

| Item | Weight | Value |
|---|---:|---:|
| A | 10 | 60 |
| B | 20 | 100 |
| C | 30 | 120 |

Calculate the value per unit of weight:

\[
ratio_i = \frac{v_i}{w_i}
\]

| Item | Weight | Value | Value per Unit |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

The greedy algorithm selects items in descending order of value-to-weight ratio.

Selection:

1. Take all of A: weight 10, value 60.
2. Take all of B: weight 20, value 100.
3. The remaining capacity is 20.
4. Take \(20/30\) of C: value \(120 \times 20/30 = 80\).

The final result is:

\[
TotalWeight = 10 + 20 + 20 = 50
\]

\[
TotalValue = 60 + 100 + 80 = 240
\]

<badge color="success">Maximum value: 240</badge>

# 🗁 Greedy Strategy

The greedy strategy is based on the value-to-weight ratio.

For each item:

\[
ratio_i = \frac{v_i}{w_i}
\]

The algorithm follows these steps:

1. Calculate the ratio of every item.
2. Sort items by descending ratio.
3. Start with an empty knapsack.
4. Select the next highest-ratio item.
5. If the entire item fits, take it completely.
6. Otherwise, take only the fraction that fits.
7. Stop when the knapsack is full or no items remain.

# 🗁 Algorithm Flow

```mermaid
flowchart TD
    A([Start]) --> B[Receive items and capacity]
    B --> C[Validate inputs]
    C --> D[Calculate value-to-weight ratios]
    D --> E[Sort by descending ratio]
    E --> F[Initialize remaining capacity]
    F --> G{More items and capacity?}
    G -- No --> K[Return total value and selections]
    G -- Yes --> H[Calculate available weight]
    H --> I[Take full item or available fraction]
    I --> J[Update remaining capacity and value]
    J --> G
    K --> L([End])
```

# 🗁 TypeScript Data Model

Define an item using its identifier, weight, and value.

```typescript
type Item = {
  id: string;
  weight: number;
  value: number;
};
```

A result should contain the selected fractions and the total value.

```typescript
type SelectedItem = {
  id: string;
  originalWeight: number;
  originalValue: number;
  fraction: number;
  selectedWeight: number;
  selectedValue: number;
};

type KnapsackResult = {
  totalWeight: number;
  totalValue: number;
  remainingCapacity: number;
  selectedItems: SelectedItem[];
};
```

The `fraction` property represents the proportion of an item selected.

# 🗁 Fractional Knapsack Implementation

```typescript
type Item = {
  id: string;
  weight: number;
  value: number;
};

type SelectedItem = {
  id: string;
  originalWeight: number;
  originalValue: number;
  fraction: number;
  selectedWeight: number;
  selectedValue: number;
};

type KnapsackResult = {
  totalWeight: number;
  totalValue: number;
  remainingCapacity: number;
  selectedItems: SelectedItem[];
};

function fractionalKnapsack(
  items: Item[],
  capacity: number,
): KnapsackResult {
  if (!Number.isFinite(capacity) || capacity < 0) {
    throw new Error(
      "Capacity must be a finite non-negative number.",
    );
  }

  for (const item of items) {
    if (
      !Number.isFinite(item.weight) ||
      !Number.isFinite(item.value) ||
      item.weight <= 0 ||
      item.value < 0
    ) {
      throw new Error(
        `Invalid item: ${item.id}`,
      );
    }
  }

  const sorted = [...items].sort((a, b) => {
    const ratioA = a.value / a.weight;
    const ratioB = b.value / b.weight;

    return ratioB - ratioA;
  });

  let remainingCapacity = capacity;
  let totalWeight = 0;
  let totalValue = 0;

  const selectedItems: SelectedItem[] = [];

  for (const item of sorted) {
    if (remainingCapacity <= 0) {
      break;
    }

    const selectedWeight = Math.min(
      item.weight,
      remainingCapacity,
    );

    const fraction = selectedWeight / item.weight;
    const selectedValue = item.value * fraction;

    selectedItems.push({
      id: item.id,
      originalWeight: item.weight,
      originalValue: item.value,
      fraction,
      selectedWeight,
      selectedValue,
    });

    totalWeight += selectedWeight;
    totalValue += selectedValue;

    remainingCapacity -= selectedWeight;
  }

  return {
    totalWeight,
    totalValue,
    remainingCapacity,
    selectedItems,
  };
}
```

# 🗁 Example Usage

```typescript
const items: Item[] = [
  { id: "A", weight: 10, value: 60 },
  { id: "B", weight: 20, value: 100 },
  { id: "C", weight: 30, value: 120 },
];

const result = fractionalKnapsack(items, 50);

console.log("Total weight:", result.totalWeight);
console.log("Total value:", result.totalValue);
console.log(
  "Remaining capacity:",
  result.remainingCapacity,
);

console.log("Selected items:");

for (const item of result.selectedItems) {
  console.log({
    id: item.id,
    fraction: item.fraction,
    selectedWeight: item.selectedWeight,
    selectedValue: item.selectedValue,
  });
}
```

Expected result:

```text
Total weight: 50
Total value: 240
Remaining capacity: 0

Selected items:
{
  id: "A",
  fraction: 1,
  selectedWeight: 10,
  selectedValue: 60
}
{
  id: "B",
  fraction: 1,
  selectedWeight: 20,
  selectedValue: 100
}
{
  id: "C",
  fraction: 0.6666666666666666,
  selectedWeight: 20,
  selectedValue: 80
}
```

The original input array remains unchanged because the implementation sorts a copy.

# 🗁 Greedy Correctness Proof

The greedy algorithm selects items in descending order of value density.

The value density of an item is:

\[
d_i = \frac{v_i}{w_i}
\]

To understand why this strategy is optimal, consider an optimal solution that does not select items in descending value-density order.

Suppose it selects some weight from a lower-density item before fully using an available higher-density item.

Let:

* \(d_h\) be the density of the higher-value-density item.
* \(d_l\) be the density of the lower-value-density item.
* \(\delta\) be an amount of weight transferred from the lower-density item to the higher-density item.

Because the higher-density item is not yet fully selected, this exchange is feasible.

The value gained is:

\[
\delta d_h
\]

The value lost is:

\[
\delta d_l
\]

The net change is:

\[
\delta(d_h-d_l)
\]

Since:

\[
d_h \geq d_l
\]

It follows that:

\[
\delta(d_h-d_l) \geq 0
\]

The exchange never decreases the total value.

By repeatedly exchanging lower-density selections for higher-density selections, an optimal solution can be transformed into the greedy solution without reducing its value.

Therefore, selecting items by descending value-to-weight ratio is optimal for fractional knapsack.

# 🗁 Why Divisibility Matters

Fractional knapsack works because items can be divided.

Suppose:

| Item | Weight | Value | Ratio |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

With a capacity of 30, fractional knapsack selects:

* All of A: value 60.
* All of B: value 100.

Total value:

\[
60 + 100 = 160
\]

For the 0/1 version, the best feasible selection is also A and B in this example.

However, consider another example:

| Item | Weight | Value | Ratio |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

With a capacity of 40:

**Fractional knapsack:**

* Select A completely.
* Select B completely.
* Select \(10/30\) of C.

Total value:

\[
60 + 100 + 40 = 200
\]

**0/1 knapsack:**

* Select A and C.
* Total weight: 40.
* Total value: 180.

The fractional solution achieves a higher value because it can use the remaining capacity by selecting part of C.

# 🗁 Fractional vs. 0/1 Knapsack

| Property | Fractional Knapsack | 0/1 Knapsack |
|---|---|---|
| Item selection | Any fraction | Entire item or none |
| Decision variable | \(0 \leq x_i \leq 1\) | \(x_i \in \{0,1\}\) |
| Standard strategy | Greedy | Dynamic programming or other exact methods |
| Greedy by value density | Optimal | Not always optimal |
| Typical DP complexity | Not required | \(O(nW)\) for integer capacity |
| Problem type | Continuous optimization | Discrete optimization |

The distinction is fundamental: a greedy strategy that is optimal for fractional knapsack cannot automatically be applied to 0/1 knapsack.

# 🗁 Complexity Analysis

Let \(n\) represent the number of items.

| Operation | Complexity |
|---|---|
| Validate items | \(O(n)\) |
| Calculate value densities during sorting | \(O(n\log n)\) |
| Sort items | \(O(n\log n)\) |
| Process items | \(O(n)\) |
| Total time | \(O(n\log n)\) |
| Auxiliary space | \(O(n)\) |
| Output space | \(O(n)\) |

The sorting operation dominates the running time.

If the items are already sorted by descending value density, the selection phase takes \(O(n)\) time.

# 🗁 Edge Cases

A robust implementation should account for several cases.

**Zero capacity**

No items can be selected.

```typescript
fractionalKnapsack(items, 0);
```

The total value and total weight are both zero.

**Empty item list**

```typescript
fractionalKnapsack([], 50);
```

The result contains no selected items.

**Capacity greater than total weight**

All items are selected, and some capacity remains unused.

**Zero-value items**

An item with zero value is valid, but selecting it does not increase the objective. The implementation may include it if capacity remains.

**Invalid weights**

An item must have a positive finite weight. Zero or negative weights are rejected.

**Negative values**

Negative-value items are rejected because selecting them cannot improve a maximum-value solution under the ordinary fractional knapsack model.

**Duplicate value densities**

Items with equal value density can be selected in either order without changing the optimal total value.

**Floating-point precision**

JavaScript and TypeScript use IEEE 754 floating-point numbers. Decimal arithmetic may introduce small rounding errors. Applications involving money should use integer minor units, such as cents, or an appropriate decimal arithmetic library.

# 🗁 Common Mistakes

**Sorting by value instead of value density**

A high-value item may also be very heavy. The relevant quantity is value per unit of weight.

**Sorting in ascending order**

The greedy algorithm must process the highest value density first.

**Applying fractional greedy to 0/1 knapsack**

The greedy proof depends on divisibility. It does not establish optimality for indivisible items.

**Forgetting the final fraction**

When the next complete item does not fit, take the fraction that fills the remaining capacity.

**Modifying the original array**

Sorting the caller's array directly may introduce unexpected side effects. Sort a copy when input preservation matters.

**Accepting invalid weights**

Division by zero or negative weights makes the value-density calculation invalid for this model.

**Assuming the knapsack must always be full**

If all remaining items have zero value or the available total weight is smaller than capacity, the knapsack may remain partially empty.

# 🗁 Practical Applications

Fractional knapsack models situations in which resources can be divided continuously.

**Raw material allocation**

A production facility may allocate limited raw material among products according to value generated per unit of material.

**Cargo loading**

Some cargo, such as grain, liquids, or bulk materials, can be loaded in partial quantities.

**Budget allocation**

A simplified resource-allocation model can distribute a limited budget across divisible activities according to expected return per unit cost.

**Bandwidth allocation**

A system may allocate divisible bandwidth to workloads according to their utility per unit of bandwidth.

**Investment allocation models**

A simplified continuous allocation model can distribute capital among opportunities with different returns per unit of investment, subject to additional assumptions and constraints.

# 🗁 Practice Exercises

**Beginner**

* Implement value-density calculation.
* Sort items by descending value density.
* Calculate the total value when all items fit.
* Handle a knapsack with zero capacity.

**Intermediate**

* Return the exact fraction selected for each item.
* Support a stable tie-breaking policy for equal value densities.
* Add a function that calculates the unused capacity.
* Write tests for empty input, zero-value items, and insufficient total weight.

**Advanced**

* Compare fractional and 0/1 knapsack results for the same input.
* Implement the 0/1 knapsack dynamic programming solution.
* Prove the greedy exchange argument formally.
* Explore fractional knapsack with additional constraints.
* Investigate the linear programming formulation and its relationship to greedy selection.

# 🗁 Key Takeaways

* Fractional knapsack allows items to be divided.
* Its objective is to maximize total value within a fixed capacity.
* Value density is calculated as value divided by weight.
* Items should be processed in descending value-density order.
* The final selected item may be partially included.
* The greedy strategy is optimal because exchanging lower-density selections for higher-density selections never decreases value.
* Sorting dominates the running time, resulting in \(O(n\log n)\) complexity.
* The same greedy strategy is not generally optimal for 0/1 knapsack.
* Divisibility is the property that makes the fractional greedy solution optimal.
