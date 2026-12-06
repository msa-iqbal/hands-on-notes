# Counting Sort

Counting Sort is a **non-comparison-based sorting algorithm** that sorts elements by counting how many times each distinct value appears.

Unlike comparison-based algorithms such as Quick Sort, Merge Sort, and Heap Sort, Counting Sort does not compare elements against one another to determine their order.

Instead, it uses an auxiliary counting array to record the frequency of each value and reconstructs the sorted output.

Counting Sort is particularly efficient when:

* The input consists of integers.
* The range of possible values is relatively small.
* The number of elements is large compared with the value range.

Its typical time complexity is:

\[
O(n+k)
\]

Where:

* \(n\) is the number of input elements.
* \(k\) is the size of the value range.

# 🗁 Core Concept

Consider the following array:

```typescript
const numbers = [4, 2, 2, 8, 3, 3, 1];
```

The distinct values and their frequencies are:

| Value | Frequency |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 1 |
| 5 | 0 |
| 6 | 0 |
| 7 | 0 |
| 8 | 1 |

Using these frequencies, reconstruct the sorted array:

```typescript
[1, 2, 2, 3, 3, 4, 8]
```

The algorithm does not need to compare `1` with `2`, or `2` with `3`.

It only needs to count occurrences and place values in their correct positions.

# 🗁 How Counting Sort Works

Counting Sort generally follows these steps:

* Find the minimum and maximum values.
* Calculate the range of possible values.
* Create a counting array initialized with zeros.
* Count the frequency of each input value.
* Reconstruct the sorted output using the frequencies.

The counting array stores the number of occurrences of each value.

# 🗁 Visual Representation

Input:

```typescript
[4, 2, 2, 8, 3, 3, 1]
```

Frequency counting:

```text
Value:       1  2  3  4  5  6  7  8
Frequency:   1  2  2  1  0  0  0  1
```

Reconstruction:

```text
1 → 1
2 → 2, 2
3 → 3, 3
4 → 4
8 → 8
```

Final result:

```typescript
[1, 2, 2, 3, 3, 4, 8]
```

# 🗁 Algorithm Flow

```mermaid
flowchart TD
    A["Input Array"] --> B["Find Minimum and Maximum"]
    B --> C["Calculate Value Range"]
    C --> D["Initialize Counting Array"]
    D --> E["Count Each Value"]
    E --> F["Traverse Counting Array"]
    F --> G["Reconstruct Sorted Output"]
    G --> H["Sorted Array"]
```

# 🗁 Basic Counting Sort Implementation

The simplest version uses a counting array and reconstructs the original array directly.

```typescript
function countingSort(values: number[]): number[] {
  if (values.length <= 1) {
    return [...values];
  }

  const min = Math.min(...values);
  const max = Math.max(...values);

  const range = max - min + 1;

  const counts = new Array<number>(range).fill(0);

  // Count occurrences.
  for (const value of values) {
    counts[value - min]++;
  }

  // Reconstruct the sorted array.
  const result: number[] = [];

  for (let i = 0; i < range; i++) {
    const value = i + min;

    for (let count = 0; count < counts[i]; count++) {
      result.push(value);
    }
  }

  return result;
}

const numbers = [4, 2, 2, 8, 3, 3, 1];

console.log(countingSort(numbers));
// [1, 2, 2, 3, 3, 4, 8]
```

This implementation supports negative integers because the counting-array index is calculated relative to the minimum value.

# 🗁 Handling Negative Numbers

A counting array normally uses non-negative indexes.

For example, this expression is invalid when `value` is negative:

```typescript
counts[-3]++;
```

To support negative values, shift each value by the minimum input value.

The index formula is:

\[
index = value-min
\]

Example:

```typescript
const numbers = [-3, -1, -3, 2, 0];
```

Minimum:

\[
min=-3
\]

Maximum:

\[
max=2
\]

Range:

\[
k=2-(-3)+1=6
\]

The mapping becomes:

| Original Value | Counting Index |
|---:|---:|
| -3 | 0 |
| -2 | 1 |
| -1 | 2 |
| 0 | 3 |
| 1 | 4 |
| 2 | 5 |

The resulting sorted array is:

```typescript
[-3, -3, -1, 0, 2]
```

# 🗁 Frequency Array vs Cumulative Count Array

Counting Sort has two commonly discussed implementations.

**Frequency-Based Counting Sort**

The frequency array stores how many times each value occurs.

For example:

```text
Values:      1  2  3  4
Frequency:   2  3  1  2
```

The sorted output is reconstructed by writing each value the corresponding number of times.

This approach is straightforward and can sort integer values efficiently.

**Cumulative Counting Sort**

The cumulative count array stores how many input elements are less than or equal to each value.

For example:

```text
Values:       1  2  3  4
Frequency:    2  3  1  2
Cumulative:   2  5  6  8
```

The cumulative counts identify the final positions of values in the output array.

This version is used to implement stable Counting Sort.

# 🗁 Stable Counting Sort

A stable sorting algorithm preserves the original relative order of elements with equal sorting keys.

The frequency-based reconstruction implementation does not preserve the identity or relative order of equal-key records because it reconstructs values rather than moving original records.

To implement stable Counting Sort:

* Count the frequency of each key.
* Convert frequencies into cumulative counts.
* Traverse the input array from right to left.
* Place each element at its calculated output position.
* Decrease the corresponding cumulative count.

# 🗁 Stable Counting Sort Implementation

The following implementation sorts integers and preserves the original order of equal values.

```typescript
function stableCountingSort(
  values: number[]
): number[] {
  if (values.length <= 1) {
    return [...values];
  }

  const min = Math.min(...values);
  const max = Math.max(...values);

  const range = max - min + 1;

  const counts = new Array<number>(range).fill(0);

  // Count frequencies.
  for (const value of values) {
    counts[value - min]++;
  }

  // Convert frequencies into cumulative counts.
  for (let i = 1; i < range; i++) {
    counts[i] += counts[i - 1];
  }

  const output = new Array<number>(values.length);

  // Traverse backward to preserve stability.
  for (let i = values.length - 1; i >= 0; i--) {
    const value = values[i];
    const index = value - min;

    const position = counts[index] - 1;

    output[position] = value;

    counts[index]--;
  }

  return output;
}

const numbers = [4, 2, 2, 8, 3, 3, 1];

console.log(stableCountingSort(numbers));
// [1, 2, 2, 3, 3, 4, 8]
```

# 🗁 Understanding Cumulative Counts

Consider:

```typescript
const numbers = [4, 2, 2, 8, 3, 3, 1];
```

Frequency array:

```text
Value:       1  2  3  4  5  6  7  8
Frequency:   1  2  2  1  0  0  0  1
```

Cumulative count array:

```text
Value:       1  2  3  4  5  6  7  8
Cumulative:  1  3  5  6  6  6  6  7
```

The cumulative count for a value indicates the number of elements that are less than or equal to that value.

For example:

* The cumulative count of `2` is `3`.
* Therefore, the last occurrence of `2` belongs at output index `2`.
* The cumulative count of `3` is `5`.
* Therefore, the last occurrence of `3` belongs at output index `4`.

After placing an element, decrement its cumulative count to identify the preceding available position.

# 🗁 Stable Sorting Records by a Key

Counting Sort can sort records when their keys are integers within a manageable range.

For example, consider employees with numeric department codes:

```typescript
type Employee = {
  name: string;
  departmentId: number;
};

const employees: Employee[] = [
  { name: "Alice", departmentId: 3 },
  { name: "Bob", departmentId: 1 },
  { name: "Charlie", departmentId: 3 },
  { name: "David", departmentId: 2 },
  { name: "Eva", departmentId: 1 }
];
```

A stable implementation can sort employees by `departmentId` while preserving their original order within each department.

```typescript
function stableCountingSortBy<T>(
  values: readonly T[],
  getKey: (value: T) => number
): T[] {
  if (values.length <= 1) {
    return [...values];
  }

  const keys = values.map(getKey);

  if (!keys.every(Number.isSafeInteger)) {
    throw new Error("Counting Sort requires safe integer keys.");
  }

  const min = Math.min(...keys);
  const max = Math.max(...keys);

  const range = max - min + 1;

  if (!Number.isSafeInteger(range)) {
    throw new Error("Key range is too large.");
  }

  const counts = new Array<number>(range).fill(0);

  // Count key frequencies.
  for (const key of keys) {
    counts[key - min]++;
  }

  // Build cumulative counts.
  for (let i = 1; i < range; i++) {
    counts[i] += counts[i - 1];
  }

  const output = new Array<T>(values.length);

  // Place records from right to left.
  for (let i = values.length - 1; i >= 0; i--) {
    const item = values[i];
    const index = keys[i] - min;

    const position = counts[index] - 1;

    output[position] = item;

    counts[index]--;
  }

  return output;
}

const sortedEmployees = stableCountingSortBy(
  employees,
  employee => employee.departmentId
);

console.log(sortedEmployees);
```

Expected ordering:

```text
Bob       → Department 1
Eva       → Department 1
David     → Department 2
Alice     → Department 3
Charlie   → Department 3
```

Bob remains before Eva, and Alice remains before Charlie.

# 🗁 Counting Sort with Large Value Ranges

Counting Sort is efficient when the value range is small relative to the number of elements.

However, consider:

```typescript
const numbers = [1, 1000000000];
```

The algorithm would need a counting array with approximately one billion entries.

This is extremely inefficient for only two input elements.

The complexity depends on both input size and value range:

\[
O(n+k)
\]

A large \(k\) can make Counting Sort impractical even when \(n\) is small.

In such situations, comparison-based sorting algorithms are generally more appropriate.

# 🗁 Complexity Analysis

Let:

* \(n\) represent the number of input elements.
* \(k\) represent the integer value range, calculated as \(max-min+1\).

**Frequency Counting**

Every input element is processed once.

\[
O(n)
\]

**Counting Array Initialization**

The counting array contains \(k\) positions.

\[
O(k)
\]

**Cumulative Count Construction**

The cumulative-count implementation traverses the counting array once.

\[
O(k)
\]

**Output Reconstruction**

The frequency-based implementation writes every element once.

\[
O(n+k)
\]

The stable implementation also traverses the input and output arrays once.

**Total Time Complexity**

For either implementation:

\[
O(n+k)
\]

**Auxiliary Space**

The frequency-based version uses a counting array of size \(k\) and an output array of size \(n\).

\[
O(n+k)
\]

If the frequency-based version reconstructs directly into the input array, its additional space can be reduced to:

\[
O(k)
\]

# 🗁 Complexity Summary

| Operation | Time Complexity |
|---|---:|
| Find minimum and maximum | \(O(n)\) |
| Initialize counting array | \(O(k)\) |
| Count frequencies | \(O(n)\) |
| Build cumulative counts | \(O(k)\) |
| Reconstruct output | \(O(n+k)\) |
| Total | \(O(n+k)\) |

| Property | Counting Sort |
|---|---|
| Best time | \(O(n+k)\) |
| Average time | \(O(n+k)\) |
| Worst time | \(O(n+k)\) |
| Auxiliary space | \(O(n+k)\) |
| Comparison-based | No |
| Stable | Yes, with cumulative counts and reverse traversal |
| In-place | Standard implementations are not |
| Suitable input | Integers or records with bounded integer keys |

# 🗁 Counting Sort vs Comparison-Based Sorting

| Algorithm | Average Time | Worst Time | Auxiliary Space |
|---|---:|---:|---:|
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) |
| Quick Sort | \(O(n\log n)\) | \(O(n^2)\) | Typically \(O(\log n)\) |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) |

Counting Sort can outperform comparison-based sorting when \(k\) is sufficiently small relative to \(n\).

It does not contradict the comparison-sorting lower bound of \(\Omega(n\log n)\), because it uses information about the integer key domain rather than relying exclusively on pairwise comparisons.

# 🗁 Advantages

* Can achieve linear time when the value range is proportional to input size.
* Does not require element-to-element comparisons.
* Supports negative integers through offset indexing.
* Can be stable.
* Useful as a subroutine in Radix Sort.
* Works well for bounded integer keys.
* Can sort records by an integer key while preserving equal-key order.

# 🗁 Disadvantages

* Requires additional memory for the counting array.
* Performance depends heavily on the value range.
* Inefficient for sparse data with very large ranges.
* Standard implementations are not in-place.
* Does not directly support arbitrary floating-point values.
* Requires a discrete, countable key domain.

# 🗁 When to Use Counting Sort

Counting Sort is useful when:

* Input values are integers.
* The minimum and maximum values define a manageable range.
* The number of elements is large compared with the range.
* Stable sorting is required and sufficient memory is available.
* Sorting records by bounded integer keys is necessary.
* A linear-time sorting subroutine is needed for Radix Sort.

Avoid it when the key range is extremely large or the input consists of arbitrary values without a suitable integer key.

# 🗁 Common Mistakes

* Forgetting to account for negative values.
* Calculating the range as `max - min` instead of `max - min + 1`.
* Using the original value directly as a counting-array index when negative values are possible.
* Confusing frequency counts with cumulative counts.
* Assuming every Counting Sort implementation is stable.
* Traversing the input from left to right in the standard cumulative-count placement algorithm, which can break stability.
* Allocating an excessively large counting array.
* Ignoring the memory required for the output array.
* Claiming Counting Sort always runs in \(O(n)\) time without considering \(k\).
* Using floating-point keys without a well-defined integer mapping.

# 🗁 Practice Problems

**Fundamentals**

* Implement frequency-based Counting Sort.
* Implement stable Counting Sort.
* Sort an array containing negative integers.
* Count the frequency of each integer.
* Reconstruct a sorted array from a frequency table.
* Calculate cumulative frequencies.

**Intermediate**

* Sort employee records by department ID.
* Sort student records by bounded examination scores.
* Sort integers within a fixed range.
* Implement Counting Sort without using `Math.min` or `Math.max`.
* Modify Counting Sort to write directly into the input array.
* Compare stable and unstable implementations.

**Advanced**

* Use Counting Sort as a Radix Sort subroutine.
* Sort records by multiple integer keys using stable passes.
* Analyze memory consumption for sparse and dense ranges.
* Compare Counting Sort with Merge Sort for different values of \(n\) and \(k\).
* Design a strategy for handling extremely large integer ranges.

# 🗁 Key Takeaways

* Counting Sort is a non-comparison-based sorting algorithm.
* It sorts by counting the frequency of each integer value.
* Its time complexity is \(O(n+k)\).
* Its space complexity is generally \(O(n+k)\).
* Negative integers can be supported through offset indexing.
* Cumulative counts allow stable placement of elements.
* Stable Counting Sort is an important building block of Radix Sort.
* Its effectiveness depends on the size of the key range.
