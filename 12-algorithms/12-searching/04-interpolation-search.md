# Interpolation Search

Interpolation Search is a searching algorithm that locates a target in a sorted numeric collection by estimating its likely position.

Unlike Binary Search, which always examines the middle element, Interpolation Search uses the values at the current search boundaries to calculate an estimated position.

It works particularly well when numeric values are approximately uniformly distributed.

For example, consider a sorted array containing values distributed at relatively regular intervals:

```typescript
const values = [
  10, 20, 30, 40, 50, 60, 70, 80, 90
];
```

If the target is `80`, Interpolation Search estimates that the target is close to the end of the array instead of initially examining the middle.

# 🗁 How Interpolation Search Works

Interpolation Search estimates the target position using:

* The lower boundary index.
* The upper boundary index.
* The value at the lower boundary.
* The value at the upper boundary.
* The target value.

The estimated position is calculated using:

\[
pos=low+
\left(
\frac{target-A[low]}
{A[high]-A[low]}
\right)
(high-low)
\]

Where:

| Variable | Meaning |
|---|---|
| `low` | First index of the current search interval |
| `high` | Last index of the current search interval |
| `A[low]` | Value at the lower boundary |
| `A[high]` | Value at the upper boundary |
| `target` | Value being searched for |
| `pos` | Estimated target position |

The formula estimates the position proportionally to the target's value within the boundary values.

# 🗁 Interpolation Search Visualization

Consider:

```typescript
const values = [
  10, 20, 30, 40, 50, 60, 70, 80, 90
];

const target = 80;
```

The initial boundaries are:

* `low = 0`
* `high = 8`
* `A[low] = 10`
* `A[high] = 90`

The estimated position is:

\[
pos=0+
\left(
\frac{80-10}{90-10}
\right)(8)
\]

\[
pos=7
\]

The algorithm checks index `7` and finds the target immediately.

```mermaid
flowchart TD
    A["Initialize low and high"] --> B["Check target is within boundary values"]
    B --> C["Calculate estimated position"]
    C --> D["Compare estimated element with target"]
    D --> E{"Target found?"}
    E -->|Yes| F["Return estimated index"]
    E -->|No| G{"Estimated value smaller?"}
    G -->|Yes| H["Move low boundary right"]
    G -->|No| I["Move high boundary left"]
    H --> B
    I --> B
    B --> J["Return -1 when no candidate remains"]
```

# 🗁 Interpolation Search Implementation

The following TypeScript implementation searches a sorted numeric array.

```typescript
function interpolationSearch(
  values: readonly number[],
  target: number
): number {
  let low = 0;
  let high = values.length - 1;

  while (
    low <= high &&
    target >= values[low] &&
    target <= values[high]
  ) {
    if (values[low] === values[high]) {
      return values[low] === target ? low : -1;
    }

    const ratio =
      (target - values[low]) /
      (values[high] - values[low]);

    const position =
      low + Math.floor(ratio * (high - low));

    if (values[position] === target) {
      return position;
    }

    if (values[position] < target) {
      low = position + 1;
    } else {
      high = position - 1;
    }
  }

  return -1;
}

const numbers = [
  10, 20, 30, 40, 50, 60, 70, 80, 90
];

console.log(interpolationSearch(numbers, 80));
// 7

console.log(interpolationSearch(numbers, 35));
// -1
```

The implementation includes several important safeguards:

* It checks that the target is within the current boundary values.
* It handles equal boundary values without dividing by zero.
* It updates the search boundaries after each comparison.
* It returns `-1` when no matching element exists.

# 🗁 Step-by-Step Example

Consider:

```typescript
const values = [
  10, 20, 30, 40, 50, 60, 70, 80, 90
];

const target = 70;
```

Initial values:

\[
low=0,\quad high=8
\]

\[
A[low]=10,\quad A[high]=90
\]

Calculate the estimated position:

\[
pos=0+
\left(
\frac{70-10}{90-10}
\right)(8)
\]

\[
pos=6
\]

The value at index `6` is `70`, so the algorithm returns `6`.

| Step | Low | High | Estimated Position | Value | Result |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 8 | 6 | 70 | Target found |

# 🗁 Example with Multiple Iterations

Consider a sorted array whose values are not perfectly uniform:

```typescript
const values = [
  10, 12, 15, 20, 25, 30, 40, 55, 80
];

const target = 30;
```

The initial estimated position is:

\[
pos=
0+
\left(
\frac{30-10}{80-10}
\right)(8)
\]

\[
pos=\lfloor 2.2857\rfloor=2
\]

The value at index `2` is `15`, which is smaller than the target.

Update:

\[
low=3
\]

The new interval is:

```text
20, 25, 30, 40, 55, 80
```

The next estimated position is calculated using the updated boundaries.

\[
pos=
3+
\left(
\frac{30-20}{80-20}
\right)(8-3)
\]

\[
pos=3
\]

The value at index `3` is `20`, still smaller than the target.

Update:

\[
low=4
\]

The next estimate is:

\[
pos=
4+
\left(
\frac{30-25}{80-25}
\right)(8-4)
\]

\[
pos=4
\]

The value at index `4` is `25`, so the lower boundary advances again.

\[
low=5
\]

Now both boundaries point to index `5`, whose value is `30`. The algorithm finds the target.

# 🗁 Handling Equal Boundary Values

Division by zero occurs if:

\[
A[low]=A[high]
\]

This can happen when the remaining interval contains identical values.

A safe implementation handles this case before applying the interpolation formula:

```typescript
if (values[low] === values[high]) {
  return values[low] === target ? low : -1;
}
```

Because all elements in a sorted interval bounded by equal values must have that same value, the algorithm can safely return the lower index when the target matches.

# 🗁 Preconditions and Input Validation

Interpolation Search assumes:

* The input is sorted in ascending order.
* Values are finite numeric values.
* The array supports efficient indexed access.
* The target comparison follows the same numeric ordering.

A robust implementation can validate finite values and ordering at the API boundary.

```typescript
function validateSortedNumbers(
  values: readonly number[]
): void {
  for (let i = 0; i < values.length; i++) {
    if (!Number.isFinite(values[i])) {
      throw new TypeError(
        "All values must be finite numbers."
      );
    }

    if (
      i > 0 &&
      values[i] < values[i - 1]
    ) {
      throw new Error(
        "Input must be sorted in ascending order."
      );
    }
  }
}
```

Validation requires \(O(n)\) time. It should not be repeated for every query when the collection is already validated and remains unchanged.

# 🗁 Interpolation Search with a Generic Numeric Key

Interpolation Search can be adapted to records containing numeric keys.

```typescript
type Student = {
  id: number;
  name: string;
};

function interpolationSearchBy<T>(
  values: readonly T[],
  target: number,
  getKey: (value: T) => number
): number {
  let low = 0;
  let high = values.length - 1;

  while (
    low <= high &&
    target >= getKey(values[low]) &&
    target <= getKey(values[high])
  ) {
    const lowKey = getKey(values[low]);
    const highKey = getKey(values[high]);

    if (lowKey === highKey) {
      return lowKey === target ? low : -1;
    }

    const position =
      low +
      Math.floor(
        (
          (target - lowKey) /
          (highKey - lowKey)
        ) *
        (high - low)
      );

    const currentKey = getKey(values[position]);

    if (currentKey === target) {
      return position;
    }

    if (currentKey < target) {
      low = position + 1;
    } else {
      high = position - 1;
    }
  }

  return -1;
}
```

Example:

```typescript
const students: Student[] = [
  { id: 100, name: "Amina" },
  { id: 200, name: "Rahim" },
  { id: 300, name: "Karim" },
  { id: 400, name: "Nadia" },
  { id: 500, name: "Hasan" }
];

const index = interpolationSearchBy(
  students,
  400,
  (student) => student.id
);

console.log(index);
// 3
```

The records must be sorted by the extracted numeric key.

# 🗁 Interpolation Search and Duplicate Values

Interpolation Search can find a matching occurrence, but the basic implementation does not guarantee the first or last occurrence.

Consider:

```typescript
const values = [
  10, 20, 20, 20, 30, 40, 50
];
```

Searching for `20` may return any matching position reached by the interpolation calculation.

If the first or last occurrence is required, a boundary-oriented algorithm such as Lower Bound or Upper Bound is usually more appropriate.

# 🗁 Time Complexity Analysis

Interpolation Search performance depends heavily on the distribution of the input values.

Let \(n\) represent the number of elements.

**Best Case**

The first estimated position contains the target.

\[
T(n)=O(1)
\]

**Expected Case**

For sorted data with approximately uniform distribution, the expected time complexity is:

\[
T(n)=O(\log\log n)
\]

This is better than Binary Search's \(O(\log n)\) under the relevant distribution assumptions.

**Worst Case**

When values are distributed unevenly, interpolation estimates can be consistently inaccurate.

In an unfavorable distribution, the algorithm may reduce the search interval by only one element per iteration.

\[
T(n)=O(n)
\]

**Space Complexity**

The iterative implementation uses a constant number of variables.

\[
S(n)=O(1)
\]

# 🗁 Why Distribution Matters

Interpolation Search estimates the target position based on the assumption that numeric values are distributed relatively uniformly.

Consider two arrays.

**Approximately Uniform Distribution**

```typescript
const uniform = [
  10, 20, 30, 40, 50,
  60, 70, 80, 90, 100
];
```

The difference between adjacent values is relatively consistent.

Interpolation estimates are likely to be close to the target position.

**Highly Non-Uniform Distribution**

```typescript
const uneven = [
  1, 2, 3, 4, 5,
  6, 7, 8, 9, 1000000
];
```

A target such as `8` may produce a poor initial estimate because the large final value distorts the interpolation ratio.

The algorithm may require more iterations than Binary Search.

# 🗁 Interpolation Search vs Binary Search

| Characteristic | Interpolation Search | Binary Search |
|---|---|---|
| Input requirement | Sorted numeric data | Sorted data |
| Position selection | Estimated proportionally | Middle element |
| Best time | \(O(1)\) | \(O(1)\) |
| Expected time | \(O(\log\log n)\) under uniform distribution assumptions | \(O(\log n)\) |
| Worst time | \(O(n)\) | \(O(\log n)\) |
| Auxiliary space | \(O(1)\) | \(O(1)\) iterative |
| Distribution sensitivity | High | Low |
| Implementation | More arithmetic and edge cases | Simpler boundary logic |

Binary Search is more predictable. Interpolation Search can be faster when its distribution assumptions are satisfied.

# 🗁 Advantages of Interpolation Search

* Can outperform Binary Search on suitable uniformly distributed data.
* Estimates a likely target position instead of always selecting the midpoint.
* Uses constant auxiliary space in its iterative form.
* Works directly with sorted numeric arrays.
* Can be adapted to records with numeric keys.

# 🗁 Limitations of Interpolation Search

* Requires sorted numeric data.
* Performance depends on data distribution.
* Worst-case time complexity is \(O(n)\).
* Requires careful handling of equal boundary values.
* Can produce poor estimates for highly skewed distributions.
* More complicated than standard Binary Search.
* Does not guarantee the first or last occurrence when duplicates exist.

# 🗁 When to Use Interpolation Search

Interpolation Search is appropriate when:

* Data is sorted in ascending order.
* Values are numeric.
* The distribution is approximately uniform.
* The collection is large enough for improved position estimation to matter.
* Random access is efficient.

Binary Search is generally preferable when:

* Data distribution is unknown.
* Values are highly non-uniform.
* Predictable worst-case performance is important.
* The data is sorted but not necessarily numeric.

# 🗁 Testing Interpolation Search

A useful test suite should cover:

* Target at the first position.
* Target at the last position.
* Target in the middle.
* Target not present.
* Empty array.
* Single-element array.
* All values equal.
* Negative values.
* Highly uneven distributions.
* Values outside the search range.

```typescript
import assert from "node:assert/strict";

function interpolationSearch(
  values: readonly number[],
  target: number
): number {
  let low = 0;
  let high = values.length - 1;

  while (
    low <= high &&
    target >= values[low] &&
    target <= values[high]
  ) {
    if (values[low] === values[high]) {
      return values[low] === target ? low : -1;
    }

    const ratio =
      (target - values[low]) /
      (values[high] - values[low]);

    const position =
      low + Math.floor(ratio * (high - low));

    if (values[position] === target) {
      return position;
    }

    if (values[position] < target) {
      low = position + 1;
    } else {
      high = position - 1;
    }
  }

  return -1;
}

assert.equal(
  interpolationSearch([10, 20, 30, 40, 50], 10),
  0
);

assert.equal(
  interpolationSearch([10, 20, 30, 40, 50], 50),
  4
);

assert.equal(
  interpolationSearch([10, 20, 30, 40, 50], 30),
  2
);

assert.equal(
  interpolationSearch([10, 20, 30, 40, 50], 35),
  -1
);

assert.equal(
  interpolationSearch([], 10),
  -1
);

assert.equal(
  interpolationSearch([42], 42),
  0
);

assert.equal(
  interpolationSearch([42], 10),
  -1
);

assert.equal(
  interpolationSearch([5, 5, 5, 5], 5),
  0
);

assert.equal(
  interpolationSearch([-30, -20, -10, 0, 10], -20),
  1
);

assert.equal(
  interpolationSearch([1, 2, 3, 4, 5, 6, 7, 8, 9, 1000000], 8),
  7
);

console.log("All Interpolation Search tests passed.");
```

# 🗁 Practical Exercises

**Beginner**

* Implement Interpolation Search for ascending numeric arrays.
* Search for the first element.
* Search for the last element.
* Handle empty arrays.
* Handle arrays containing identical values.
* Search for negative numbers.

**Intermediate**

* Implement Interpolation Search using a `while` loop and explicit boundaries.
* Adapt the algorithm to objects with numeric identifiers.
* Compare the number of comparisons against Binary Search.
* Handle duplicate values.
* Validate sorted numeric input.

**Advanced**

* Generate uniformly distributed and highly skewed datasets.
* Benchmark Interpolation Search against Binary Search.
* Analyze the impact of distribution on estimated positions.
* Implement a hybrid strategy that falls back to Binary Search when interpolation estimates become ineffective.
* Investigate interpolation-based searching in large indexed datasets.

# 🗁 Key Takeaways

* Interpolation Search estimates a target's position using boundary values.
* It requires sorted numeric data.
* Its expected complexity can be \(O(\log\log n)\) under approximately uniform distribution assumptions.
* Its worst-case complexity is \(O(n)\).
* The iterative implementation requires \(O(1)\) auxiliary space.
* Equal boundary values must be handled to avoid division by zero.
* It does not guarantee the first or last matching index.
* Binary Search provides more predictable performance when data distribution is unknown.
* Algorithm selection should consider both input distribution and worst-case requirements.
