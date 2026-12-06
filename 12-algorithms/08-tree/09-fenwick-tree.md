# Fenwick Tree

A **Fenwick Tree**, also known as a **Binary Indexed Tree (BIT)**, is a data structure that efficiently maintains cumulative information over an array.

It is particularly useful for calculating prefix sums and processing point updates.

A Fenwick Tree achieves:

* O(log n) point updates.
* O(log n) prefix sum queries.
* O(log n) range sum queries.
* O(n) space complexity.

Compared with a Segment Tree, a Fenwick Tree usually requires less memory and has a simpler implementation for cumulative operations.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What a Fenwick Tree is.
* How binary indexing works.
* How the least significant set bit determines covered ranges.
* How to build a Fenwick Tree.
* How to calculate prefix and range sums.
* How to perform point updates.
* How to find elements using cumulative frequencies.
* How to implement a Fenwick Tree in TypeScript.
* How Fenwick Trees compare with Segment Trees.

# 🗁 Fenwick Tree Fundamentals

A Fenwick Tree stores partial sums of an array rather than storing every possible prefix sum.

Consider this array:

```typescript
const values = [3, 2, -1, 6, 5, 4, -3, 3];
```

A conventional prefix sum array stores:

\[
prefix[i] = \sum_{j=0}^{i} values[j]
\]

A Fenwick Tree stores selected cumulative ranges determined by the binary representation of each index.

These overlapping ranges allow prefix sums to be calculated by combining only O(log n) stored values.

# 🗁 One-Based Indexing

The traditional Fenwick Tree implementation uses one-based indexing.

If the original array has `n` elements, the internal tree has `n + 1` positions.

```text
Original array:

Index:  0  1  2  3  4  5  6  7
Value:  3  2 -1  6  5  4 -3  3

Fenwick Tree:

Index:  1  2  3  4  5  6  7  8
```

The original index `i` maps to Fenwick index `i + 1`.

The zero index is intentionally unused.

This convention simplifies the binary-indexing operations.

# 🗁 Binary Representation

Fenwick Trees use the binary representation of an index to determine which interval that position represents.

For example:

| Index | Binary |
|---|---|
| 1 | `0001` |
| 2 | `0010` |
| 3 | `0011` |
| 4 | `0100` |
| 5 | `0101` |
| 6 | `0110` |
| 7 | `0111` |
| 8 | `1000` |

The number of trailing zeroes and the lowest set bit determine the interval represented by a position.

# 🗁 Least Significant Set Bit

The **Least Significant Set Bit (LSB)** is the rightmost bit equal to `1` in a binary number.

For a positive integer `i`, it can be calculated using:

\[
LSB(i) = i \ \&\ (-i)
\]

In TypeScript:

```typescript
function lowBit(index: number): number {
  return index & -index;
}
```

Examples:

| Index | Binary | LSB | Covered Length |
|---|---|---|---|
| 1 | `0001` | 1 | 1 |
| 2 | `0010` | 2 | 2 |
| 3 | `0011` | 1 | 1 |
| 4 | `0100` | 4 | 4 |
| 5 | `0101` | 1 | 1 |
| 6 | `0110` | 2 | 2 |
| 7 | `0111` | 1 | 1 |
| 8 | `1000` | 8 | 8 |

A Fenwick Tree node at index `i` stores the sum of:

\[
[i - LSB(i) + 1,\ i]
\]

These intervals use one-based array indexing.

For example:

* Node `1` stores element `1`.
* Node `2` stores elements `1` through `2`.
* Node `3` stores element `3`.
* Node `4` stores elements `1` through `4`.
* Node `6` stores elements `5` through `6`.
* Node `8` stores elements `1` through `8`.

# 🗁 Fenwick Tree Structure

For an eight-element array, the stored intervals are:

```mermaid
flowchart TD
    A["BIT[8]: [1, 8]"]
    B["BIT[4]: [1, 4]"]
    C["BIT[6]: [5, 6]"]
    D["BIT[2]: [1, 2]"]
    E["BIT[3]: [3, 3]"]
    F["BIT[5]: [5, 5]"]
    G["BIT[7]: [7, 7]"]
    H["BIT[1]: [1, 1]"]
    I["BIT[2] contributes to BIT[4]"]
    A --> B
    A --> C
    B --> D
    B --> E
    D --> H
    C --> F
    C --> G
```

The diagram illustrates interval relationships rather than a conventional parent-child tree.

A Fenwick Tree is commonly represented using a flat array.

# 🗁 Prefix Sum Query

A prefix sum query calculates the sum of elements from the beginning of the array through a specified index.

For example:

```typescript
const values = [3, 2, -1, 6, 5, 4, -3, 3];
```

The prefix sum through original index `5` is:

\[
3 + 2 - 1 + 6 + 5 + 4 = 19
\]

The Fenwick Tree calculates this by repeatedly removing the least significant set bit from the current internal index.

The traversal is:

```mermaid
flowchart TD
    A["Start at index 6"] --> B["Add BIT[6]"]
    B --> C["Move to 6 - lowBit(6) = 4"]
    C --> D["Add BIT[4]"]
    D --> E["Move to 4 - lowBit(4) = 0"]
    E --> F["Return accumulated sum"]
```

The algorithm:

1. Start at the one-based index.
2. Add the current Fenwick node's value.
3. Subtract its least significant set bit.
4. Repeat until the index becomes zero.

TypeScript implementation:

```typescript
prefixSum(index: number): number {
  if (index < 0 || index >= this.n) {
    throw new RangeError("Invalid prefix index");
  }

  let position = index + 1;
  let result = 0;

  while (position > 0) {
    result += this.tree[position];
    position -= position & -position;
  }

  return result;
}
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(1).

Each iteration removes at least one set bit, so the number of iterations is logarithmic.

# 🗁 Point Update

A point update changes an element by adding a difference to its current value.

Suppose the original array contains:

```text
[3, 2, -1, 6, 5, 4, -3, 3]
```

Update original index `2` from `-1` to `4`.

The difference is:

\[
difference = 4 - (-1) = 5
\]

The Fenwick Tree updates every node whose represented interval includes that element.

The next affected internal index is calculated by adding the least significant set bit:

\[
i = i + LSB(i)
\]

The algorithm:

1. Convert the original index to one-based indexing.
2. Calculate the difference.
3. Add the difference to the current Fenwick node.
4. Move to the next affected node.
5. Continue until the index exceeds the array length.

TypeScript implementation:

```typescript
update(index: number, newValue: number): void {
  if (index < 0 || index >= this.n) {
    throw new RangeError("Invalid update index");
  }

  const difference = newValue - this.values[index];

  this.values[index] = newValue;

  let position = index + 1;

  while (position <= this.n) {
    this.tree[position] += difference;

    position += position & -position;
  }
}
```

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(1).

# 🗁 Building a Fenwick Tree

A Fenwick Tree can be built by inserting every array element using the point-update operation.

This approach takes O(n log n) time.

However, a linear-time construction is also possible.

The linear construction works by:

1. Copying each array value into its corresponding one-based tree position.
2. Propagating each node's accumulated value to its immediate Fenwick parent.

For an internal index `i`, its parent is:

\[
parent(i) = i + LSB(i)
\]

If the parent is within the tree, add the current node's value to it.

TypeScript implementation:

```typescript
private build(): void {
  for (let i = 1; i <= this.n; i++) {
    const parent = i + (i & -i);

    if (parent <= this.n) {
      this.tree[parent] += this.tree[i];
    }
  }
}
```

This construction takes O(n) time because every internal index is processed once.

# 🗁 Complete Fenwick Tree Implementation

The following implementation supports:

* Construction in O(n).
* Prefix sum queries.
* Range sum queries.
* Point assignment updates.
* Access to the current array values.

```typescript
class FenwickTree {
  private readonly tree: number[];
  private readonly values: number[];
  private readonly n: number;

  constructor(input: number[]) {
    this.values = [...input];
    this.n = input.length;

    this.tree = new Array<number>(
      this.n + 1
    ).fill(0);

    for (let i = 1; i <= this.n; i++) {
      this.tree[i] = this.values[i - 1];
    }

    this.build();
  }

  private build(): void {
    for (let i = 1; i <= this.n; i++) {
      const parent = i + (i & -i);

      if (parent <= this.n) {
        this.tree[parent] += this.tree[i];
      }
    }
  }

  prefixSum(index: number): number {
    if (index < 0 || index >= this.n) {
      throw new RangeError("Invalid prefix index");
    }

    let position = index + 1;
    let result = 0;

    while (position > 0) {
      result += this.tree[position];

      position -= position & -position;
    }

    return result;
  }

  rangeSum(left: number, right: number): number {
    this.validateRange(left, right);

    const rightSum = this.prefixSum(right);

    const leftSum =
      left === 0 ? 0 : this.prefixSum(left - 1);

    return rightSum - leftSum;
  }

  update(index: number, newValue: number): void {
    if (index < 0 || index >= this.n) {
      throw new RangeError("Invalid update index");
    }

    const difference = newValue - this.values[index];

    this.values[index] = newValue;

    let position = index + 1;

    while (position <= this.n) {
      this.tree[position] += difference;

      position += position & -position;
    }
  }

  private validateRange(
    left: number,
    right: number
  ): void {
    if (
      this.n === 0 ||
      left < 0 ||
      right >= this.n ||
      left > right
    ) {
      throw new RangeError("Invalid query range");
    }
  }

  get size(): number {
    return this.n;
  }
}
```

Usage:

```typescript
const values = [3, 2, -1, 6, 5, 4, -3, 3];

const bit = new FenwickTree(values);

console.log(bit.prefixSum(5));
// 19

console.log(bit.rangeSum(2, 5));
// 14

bit.update(2, 4);

console.log(bit.rangeSum(2, 5));
// 19

console.log(bit.prefixSum(5));
// 24
```

The `rangeSum(left, right)` method uses inclusive boundaries.

It calculates:

\[
rangeSum(l,r) = prefixSum(r) - prefixSum(l-1)
\]

For `l = 0`, the left prefix is treated as zero.

# 🗁 Range Sum Queries

A range sum query can be calculated using two prefix sums.

For an inclusive interval `[left, right]`:

\[
S(left,right) = P(right) - P(left-1)
\]

Where `P(i)` represents the prefix sum through index `i`.

Example:

```typescript
const values = [2, 4, 6, 8, 10];

const bit = new FenwickTree(values);

console.log(bit.rangeSum(1, 3));
// 18
```

Calculation:

\[
4 + 6 + 8 = 18
\]

Both prefix queries take O(log n), so the total query complexity remains O(log n).

# 🗁 Range Updates and Point Queries

A Fenwick Tree can also support range addition updates and point queries.

Instead of storing the original array directly, maintain a difference array.

For an array:

```text
[2, 4, 6, 8, 10]
```

The corresponding difference array is:

```text
[2, 2, 2, 2, 2]
```

To add `value` to every element in an inclusive range `[left, right]`:

* Add `value` at `left`.
* Subtract `value` at `right + 1`, if that position exists.

A prefix sum of the difference array reconstructs the updated value at an index.

This allows:

* Range addition: O(log n).
* Point query: O(log n).

For example, adding `5` to `[1, 3]`:

```text
Original:
[2, 4, 6, 8, 10]

After update:
[2, 9, 11, 13, 10]
```

# 🗁 Range Updates and Range Sum Queries

Two Fenwick Trees can support both range addition updates and range sum queries.

Maintain two structures:

* `B1`: stores the first difference-related contribution.
* `B2`: stores the weighted difference contribution.

For a difference array `D`, the prefix sum through index `x` is:

\[
P(x) = (x+1)\sum_{i=0}^{x}D(i)
-\sum_{i=0}^{x}iD(i)
\]

The first Fenwick Tree maintains the cumulative sum of `D(i)`.

The second maintains the cumulative sum of `i * D(i)`.

Therefore:

\[
P(x) = (x+1)B1(x) - B2(x)
\]

A range sum is then:

\[
S(l,r) = P(r) - P(l-1)
\]

This technique supports range addition and range sum queries in O(log n).

# 🗁 Finding an Index by Cumulative Frequency

A Fenwick Tree can be used to find the smallest index whose prefix sum reaches or exceeds a target.

This is useful when the stored values represent nonnegative frequencies.

For example:

```text
Frequency:
[2, 1, 3, 2, 4]

Prefix:
[2, 3, 6, 8, 12]
```

For target `5`, the first prefix sum greater than or equal to `5` occurs at original index `2`.

The result is found using binary lifting over Fenwick Tree indices.

This operation requires nonnegative frequencies so that prefix sums are monotonic.

A typical implementation examines powers of two from largest to smallest and skips tree ranges whose accumulated sum remains below the target.

**Complexity:**

* Time: O(log n).
* Auxiliary space: O(1).

# 🗁 Fenwick Tree Complexity Analysis

Let `n` represent the number of elements.

| Operation | Time Complexity | Auxiliary Space |
|---|---|---|
| Construction using updates | O(n log n) | O(n) |
| Linear construction | O(n) | O(n) |
| Point update | O(log n) | O(1) |
| Prefix sum | O(log n) | O(1) |
| Range sum | O(log n) | O(1) |
| Range addition | O(log n) | O(1) |
| Point query with range updates | O(log n) | O(1) |
| Index search by frequency | O(log n) | O(1) |

The Fenwick Tree itself requires O(n) memory.

# 🗁 Fenwick Tree vs Prefix Sum

| Feature | Prefix Sum | Fenwick Tree |
|---|---|---|
| Construction | O(n) | O(n) |
| Prefix sum query | O(1) | O(log n) |
| Range sum query | O(1) | O(log n) |
| Point update | O(n) | O(log n) |
| Memory | O(n) | O(n) |
| Implementation | Simple | Moderate |

A Prefix Sum array is preferable when the input does not change.

A Fenwick Tree is preferable when point updates and cumulative queries must both be efficient.

# 🗁 Fenwick Tree vs Segment Tree

| Feature | Fenwick Tree | Segment Tree |
|---|---|---|
| Memory | O(n) | O(n) |
| Point update | O(log n) | O(log n) |
| Prefix sum | O(log n) | O(log n) |
| Range sum | O(log n) | O(log n) |
| Range minimum | Limited support | Flexible support |
| Range updates | Specialized techniques | Lazy propagation |
| Implementation | Usually simpler | More flexible |
| General aggregation | More restricted | Supports associative operations |

Fenwick Trees are especially suitable for cumulative sums and frequency tables.

Segment Trees are more appropriate when the application requires different range aggregates or more complex update operations.

# 🗁 Common Mistakes

* Forgetting that the traditional Fenwick Tree uses one-based indexing.
* Using `index` instead of `index + 1` when accessing the internal tree.
* Subtracting the least significant set bit during an update instead of adding it.
* Adding the least significant set bit during a prefix query instead of subtracting it.
* Forgetting that the internal tree has `n + 1` positions.
* Using an invalid index in a query or update.
* Confusing point assignment with point addition.
* Incorrectly calculating the difference during a point assignment.
* Using frequency-based binary lifting with negative values.
* Forgetting that JavaScript bitwise operators use signed 32-bit integer coercion.

# 🗁 JavaScript Bitwise Limitations

JavaScript and TypeScript bitwise operators operate on 32-bit integer representations.

The expression:

```typescript
index & -index
```

is convenient for ordinary Fenwick Tree implementations, but it is not suitable for arbitrary large indices beyond the signed 32-bit range.

For typical arrays, this is not an issue because practical array sizes are substantially smaller.

For specialized large-index applications, use a different indexing strategy based on safe integer arithmetic and carefully designed low-bit calculations.

# 🗁 Best Practices

* Use one-based indexing internally.
* Keep the public API zero-based when working with normal TypeScript arrays.
* Use a linear-time build when initializing from an existing array.
* Separate point assignment from point addition.
* Validate indices and query ranges.
* Use Fenwick Trees for cumulative sums and frequency counting.
* Use two Fenwick Trees when range addition and range sum queries are required.
* Ensure frequency values are nonnegative when using cumulative-frequency index search.
* Consider Segment Trees when more flexible range operations are required.

# 🗁 Summary

A Fenwick Tree is a compact data structure for maintaining cumulative information over an array.

Its efficiency comes from the least significant set bit, which determines the interval represented by each internal position.

Important operations include:

* Construction: O(n) with linear building.
* Point update: O(log n).
* Prefix sum: O(log n).
* Range sum: O(log n).
* Frequency-based index search: O(log n).

Fenwick Trees are especially useful for cumulative frequency tables, inversion counting, dynamic prefix sums, and range-sum problems.

The next document explores **Tree Problems**, bringing together tree fundamentals, traversal, search trees, balanced trees, Tries, Segment Trees, and Fenwick Trees through practical algorithmic problems.
