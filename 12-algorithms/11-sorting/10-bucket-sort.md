# Bucket Sort

Bucket Sort is a **distribution-based sorting algorithm** that distributes elements into multiple groups called buckets, sorts each bucket individually, and combines the buckets to produce the final sorted output.

Instead of directly sorting the entire input collection, Bucket Sort divides the input into smaller groups based on their values.

The general process is:

* Create a collection of empty buckets.
* Distribute input elements into appropriate buckets.
* Sort the elements inside each bucket.
* Concatenate the buckets in their ordered sequence.

Bucket Sort is particularly effective when input values are distributed relatively uniformly across a known range.

Its expected time complexity can approach:

\[
O(n+k)
\]

Where:

* \(n\) is the number of input elements.
* \(k\) is the number of buckets.

However, its worst-case time complexity can reach:

\[
O(n^2)
\]

This happens when most or all elements are placed into a single bucket and that bucket is sorted using an \(O(n^2)\) algorithm.

# 🗁 Core Concept

Consider the following array of decimal values:

```typescript
const numbers = [
  0.42,
  0.32,
  0.23,
  0.52,
  0.25,
  0.47,
  0.51
];
```

Suppose the values are distributed across five buckets representing these intervals:

```text
Bucket 0: [0.0, 0.2)
Bucket 1: [0.2, 0.4)
Bucket 2: [0.4, 0.6)
Bucket 3: [0.6, 0.8)
Bucket 4: [0.8, 1.0]
```

The values are distributed as follows:

```text
Bucket 0: []
Bucket 1: [0.32, 0.23, 0.25]
Bucket 2: [0.42, 0.52, 0.47, 0.51]
Bucket 3: []
Bucket 4: []
```

Sort each bucket individually:

```text
Bucket 1: [0.23, 0.25, 0.32]
Bucket 2: [0.42, 0.47, 0.51, 0.52]
```

Concatenate the buckets:

```typescript
[
  0.23,
  0.25,
  0.32,
  0.42,
  0.47,
  0.51,
  0.52
]
```

The complete input is now sorted.

# 🗁 How Bucket Sort Works

Bucket Sort consists of four main phases.

**Bucket Creation**

Create a fixed number of empty buckets.

The number of buckets depends on the input size, value range, or distribution strategy.

**Distribution**

Calculate the appropriate bucket for each input element and insert it into that bucket.

**Individual Sorting**

Sort the elements inside each bucket.

Insertion Sort is commonly used because it performs well on small or nearly sorted collections.

**Concatenation**

Visit buckets in ascending bucket order and append their sorted elements to the output.

# 🗁 Algorithm Flow

```mermaid
flowchart TD
    A["Input Array"] --> B["Determine Value Range"]
    B --> C["Create Buckets"]
    C --> D["Distribute Elements"]
    D --> E["Sort Each Bucket"]
    E --> F["Concatenate Buckets"]
    F --> G["Sorted Output"]
```

# 🗁 Bucket Distribution

The distribution formula determines which bucket receives an element.

For values normalized to the interval \([0,1]\), a common formula is:

\[
bucketIndex=\lfloor n \times value\rfloor
\]

Where:

* \(n\) is the number of buckets.
* `value` is the normalized input value.
* `bucketIndex` is the selected bucket.

For example, with five buckets:

\[
bucketIndex=\lfloor 5\times0.42\rfloor
\]

\[
bucketIndex=2
\]

Therefore, `0.42` belongs in bucket index `2`.

The value `1` is a special boundary case because its calculated index would equal the number of buckets. It must be assigned to the final bucket.

# 🗁 Basic Bucket Sort Implementation

The following implementation sorts finite numbers within the range \([0,1]\).

```typescript
function bucketSort(values: number[]): number[] {
  const n = values.length;

  if (n <= 1) {
    return [...values];
  }

  for (const value of values) {
    if (
      !Number.isFinite(value) ||
      value < 0 ||
      value > 1
    ) {
      throw new Error(
        "Bucket Sort expects values between 0 and 1."
      );
    }
  }

  const buckets: number[][] = Array.from(
    { length: n },
    () => []
  );

  // Distribute values into buckets.
  for (const value of values) {
    const index = Math.min(
      Math.floor(value * n),
      n - 1
    );

    buckets[index].push(value);
  }

  // Sort individual buckets.
  for (const bucket of buckets) {
    bucket.sort((a, b) => a - b);
  }

  // Concatenate sorted buckets.
  return buckets.flat();
}

const numbers = [
  0.42,
  0.32,
  0.23,
  0.52,
  0.25,
  0.47,
  0.51
];

console.log(bucketSort(numbers));

// [0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

# 🗁 Implementation Explanation

**Creating Buckets**

```typescript
const buckets: number[][] = Array.from(
  { length: n },
  () => []
);
```

Creates `n` independent empty arrays.

Each array represents one bucket.

**Calculating the Bucket Index**

```typescript
const index = Math.min(
  Math.floor(value * n),
  n - 1
);
```

Calculates the bucket index for each value.

The `Math.min` operation ensures that the value `1` is assigned to the final bucket instead of producing an out-of-range index.

**Distributing Elements**

```typescript
buckets[index].push(value);
```

Places each element in its corresponding bucket.

**Sorting Individual Buckets**

```typescript
for (const bucket of buckets) {
  bucket.sort((a, b) => a - b);
}
```

Sorts each bucket independently.

The JavaScript `Array.prototype.sort()` method is used here with a numeric comparator. Its internal algorithm is implementation-dependent, so this implementation's performance depends partly on the JavaScript runtime.

**Combining Buckets**

```typescript
return buckets.flat();
```

Combines all sorted buckets into one sorted array.

# 🗁 Bucket Sort with Arbitrary Numeric Ranges

The basic implementation accepts values only between zero and one.

For arbitrary finite numbers, the input can first be normalized using its minimum and maximum values.

The normalized value is:

\[
normalized=
\frac{value-min}{max-min}
\]

The normalized value belongs to the interval \([0,1]\).

This allows the same bucket-distribution strategy to handle negative values and arbitrary finite numeric ranges.

Example:

```typescript
function bucketSortAnyRange(
  values: number[]
): number[] {
  const n = values.length;

  if (n <= 1) {
    if (!values.every(Number.isFinite)) {
      throw new Error("Values must be finite numbers.");
    }

    return [...values];
  }

  for (const value of values) {
    if (!Number.isFinite(value)) {
      throw new Error("Values must be finite numbers.");
    }
  }

  const min = Math.min(...values);
  const max = Math.max(...values);

  if (min === max) {
    return [...values];
  }

  const buckets: number[][] = Array.from(
    { length: n },
    () => []
  );

  // Normalize and distribute.
  for (const value of values) {
    const normalized =
      (value - min) / (max - min);

    const index = Math.min(
      Math.floor(normalized * n),
      n - 1
    );

    buckets[index].push(value);
  }

  // Sort individual buckets.
  for (const bucket of buckets) {
    bucket.sort((a, b) => a - b);
  }

  return buckets.flat();
}

const numbers = [
  -15,
  8,
  -3,
  22,
  0,
  11,
  -8
];

console.log(bucketSortAnyRange(numbers));

// [-15, -8, -3, 0, 8, 11, 22]
```

This approach handles negative numbers and arbitrary finite ranges.

For extremely large floating-point values, subtraction in `max - min` can overflow to infinity. A production implementation that must support the entire finite JavaScript number domain should use a more carefully scaled distribution strategy or a comparison-based fallback.

# 🗁 Bucket Sort Using Insertion Sort

Insertion Sort is a natural choice for sorting individual buckets because buckets are often small.

It also performs efficiently when the values inside a bucket are already nearly sorted.

```typescript
function insertionSort(
  values: number[]
): void {
  for (let i = 1; i < values.length; i++) {
    const current = values[i];

    let j = i - 1;

    while (
      j >= 0 &&
      values[j] > current
    ) {
      values[j + 1] = values[j];

      j--;
    }

    values[j + 1] = current;
  }
}
```

The insertion operation preserves the relative order of equal values because it shifts only elements strictly greater than the current value.

Its time complexity is:

* Best: \(O(m)\)
* Average: \(O(m^2)\)
* Worst: \(O(m^2)\)

Where \(m\) is the number of elements in an individual bucket.

# 🗁 Complete Bucket Sort with Insertion Sort

This version combines bucket distribution with a custom Insertion Sort implementation.

```typescript
function bucketSortWithInsertion(
  values: number[]
): number[] {
  const n = values.length;

  if (n <= 1) {
    if (!values.every(Number.isFinite)) {
      throw new Error("Values must be finite numbers.");
    }

    return [...values];
  }

  if (!values.every(Number.isFinite)) {
    throw new Error("Values must be finite numbers.");
  }

  const min = Math.min(...values);
  const max = Math.max(...values);

  if (min === max) {
    return [...values];
  }

  const buckets: number[][] = Array.from(
    { length: n },
    () => []
  );

  // Distribute values.
  for (const value of values) {
    const normalized =
      (value - min) / (max - min);

    const index = Math.min(
      Math.floor(normalized * n),
      n - 1
    );

    buckets[index].push(value);
  }

  // Sort each bucket using Insertion Sort.
  for (const bucket of buckets) {
    for (let i = 1; i < bucket.length; i++) {
      const current = bucket[i];

      let j = i - 1;

      while (
        j >= 0 &&
        bucket[j] > current
      ) {
        bucket[j + 1] = bucket[j];

        j--;
      }

      bucket[j + 1] = current;
    }
  }

  // Combine sorted buckets.
  const result: number[] = [];

  for (const bucket of buckets) {
    result.push(...bucket);
  }

  return result;
}

const numbers = [
  0.42,
  0.32,
  0.23,
  0.52,
  0.25,
  0.47,
  0.51
];

console.log(
  bucketSortWithInsertion(numbers)
);

// [0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
```

# 🗁 Why Distribution Matters

Bucket Sort performs well when elements are distributed across buckets reasonably evenly.

Consider two distributions.

**Uniform Distribution**

```text
Bucket 0: [2]
Bucket 1: [4, 5]
Bucket 2: [7]
Bucket 3: [9, 10]
```

The buckets are relatively balanced.

Each individual sorting operation handles only a small number of elements.

**Highly Skewed Distribution**

```text
Bucket 0: []
Bucket 1: []
Bucket 2: [2, 4, 5, 7, 9, 10]
Bucket 3: []
```

Most elements are concentrated in one bucket.

The algorithm effectively depends on sorting a single large collection.

If that bucket uses Insertion Sort, the total sorting cost becomes quadratic.

# 🗁 Choosing the Number of Buckets

The number of buckets affects both memory usage and sorting performance.

A common choice is:

\[
k=n
\]

Where \(k\) is the number of buckets.

However, this is not a universal rule.

The number of buckets can depend on:

* Input size.
* Expected value distribution.
* Available memory.
* Cost of sorting individual buckets.
* Distribution of input values.

More buckets can reduce the average number of elements per bucket, but they also increase initialization and memory overhead.

Fewer buckets reduce bucket-management overhead but may produce larger groups.

# 🗁 Complexity Analysis

Let:

* \(n\) represent the number of input elements.
* \(k\) represent the number of buckets.
* \(m_i\) represent the number of elements in bucket \(i\).

The total work consists of:

**Bucket Initialization**

Creating \(k\) buckets:

\[
O(k)
\]

**Distribution**

Every input element is assigned to a bucket:

\[
O(n)
\]

**Individual Sorting**

The cost depends on the sorting algorithm and bucket sizes.

If Insertion Sort is used:

\[
O\left(\sum_{i=1}^{k}m_i^2\right)
\]

**Concatenation**

Combining all bucket contents:

\[
O(n+k)
\]

Therefore, the general complexity with Insertion Sort is:

\[
O\left(
n+k+\sum_{i=1}^{k}m_i^2
\right)
\]

# 🗁 Best-Case Complexity

If elements are distributed evenly and bucket sizes remain small, the total sorting work is approximately linear.

For example, when \(k=n\) and most buckets contain at most a constant number of elements:

\[
O(n+k)=O(n)
\]

Therefore, the best-case complexity can be:

\[
O(n)
\]

# 🗁 Average-Case Complexity

Under suitable distribution assumptions, the expected total cost can be linear or close to linear.

For uniformly distributed values across \(n\) buckets, the expected number of elements per bucket is approximately one.

With Insertion Sort, the expected total work is:

\[
O(n)
\]

This is the reason Bucket Sort is often described as having expected linear time under uniform-distribution assumptions.

# 🗁 Worst-Case Complexity

If all elements are placed in one bucket, Insertion Sort must process all \(n\) elements in that bucket.

Its worst-case cost becomes:

\[
O(n^2)
\]

Therefore, Bucket Sort does not guarantee linear time for arbitrary input distributions.

# 🗁 Space Complexity

Bucket Sort requires additional memory for:

* Bucket references.
* Stored elements inside buckets.
* The combined output when a separate result is returned.

The overall auxiliary space complexity is:

\[
O(n+k)
\]

The implementation that creates `n` buckets and returns a separate flattened output uses additional memory proportional to the input size and number of buckets.

# 🗁 Complexity Summary

| Case | Time Complexity | Explanation |
|---|---:|---|
| Best | \(O(n+k)\) | Small, balanced buckets |
| Average | Expected \(O(n+k)\) under suitable distributions | Balanced expected bucket sizes |
| Worst | \(O(n^2+k)\) | One bucket contains most elements and uses Insertion Sort |
| Auxiliary space | \(O(n+k)\) | Buckets and output |

The average-case guarantee depends on the probability distribution of the input and the chosen bucket strategy.

# 🗁 Bucket Sort vs Other Sorting Algorithms

| Algorithm | Average Time | Worst Time | Auxiliary Space |
|---|---:|---:|---:|
| Bucket Sort | Expected \(O(n)\) under suitable assumptions | \(O(n^2)\) with Insertion Sort | \(O(n+k)\) |
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) |
| Radix Sort | \(O(d(n+b))\) | \(O(d(n+b))\) | \(O(n+b)\) |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) |
| Quick Sort | \(O(n\log n)\) | \(O(n^2)\) | Typically \(O(\log n)\) |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) |

# 🗁 Stability

Bucket Sort can be stable, but stability depends on two implementation details:

* Elements must be distributed without changing the relative order of equal keys within their bucket.
* The sorting algorithm used inside each bucket must be stable.

Insertion Sort is stable when implemented using a strict greater-than comparison:

```typescript
while (
  j >= 0 &&
  bucket[j] > current
) {
  bucket[j + 1] = bucket[j];

  j--;
}
```

Equal elements are not shifted past one another.

However, the earlier numeric implementations do not explicitly track record identity. A generic record-based implementation should preserve original order within equal-key groups to guarantee stability.

# 🗁 Bucket Sort for Objects

Bucket Sort can sort objects using a numeric key.

For example, consider products with prices between zero and one hundred.

```typescript
type Product = {
  name: string;
  price: number;
};

const products: Product[] = [
  { name: "Keyboard", price: 45 },
  { name: "Mouse", price: 20 },
  { name: "Monitor", price: 90 },
  { name: "Headphones", price: 45 },
  { name: "Webcam", price: 60 }
];
```

A stable bucket-based implementation can distribute products by normalized price and use stable Insertion Sort inside each bucket.

```typescript
function bucketSortBy<T>(
  values: readonly T[],
  getKey: (value: T) => number,
  bucketCount = Math.max(1, values.length)
): T[] {
  if (
    !Number.isSafeInteger(bucketCount) ||
    bucketCount <= 0
  ) {
    throw new Error(
      "Bucket count must be a positive safe integer."
    );
  }

  const keys = values.map(getKey);

  if (!keys.every(Number.isFinite)) {
    throw new Error("Sorting keys must be finite numbers.");
  }

  if (values.length <= 1) {
    return [...values];
  }

  const min = Math.min(...keys);
  const max = Math.max(...keys);

  if (min === max) {
    return [...values];
  }

  const buckets: Array<Array<{ item: T; key: number }>> =
    Array.from(
      { length: bucketCount },
      () => []
    );

  // Distribute records.
  for (let i = 0; i < values.length; i++) {
    const normalized =
      (keys[i] - min) / (max - min);

    const index = Math.min(
      Math.floor(normalized * bucketCount),
      bucketCount - 1
    );

    buckets[index].push({
      item: values[i],
      key: keys[i]
    });
  }

  // Stable Insertion Sort within each bucket.
  for (const bucket of buckets) {
    for (let i = 1; i < bucket.length; i++) {
      const current = bucket[i];

      let j = i - 1;

      while (
        j >= 0 &&
        bucket[j].key > current.key
      ) {
        bucket[j + 1] = bucket[j];

        j--;
      }

      bucket[j + 1] = current;
    }
  }

  return buckets.flatMap(
    bucket => bucket.map(entry => entry.item)
  );
}

const sortedProducts = bucketSortBy(
  products,
  product => product.price
);

console.log(sortedProducts);
```

Products with equal prices preserve their original relative order because:

* Distribution traverses the input from left to right.
* Elements with equal keys receive the same normalized bucket position.
* Insertion Sort shifts only elements with strictly greater keys.

# 🗁 Advantages

* Can achieve expected linear time under suitable distribution assumptions.
* Distributes sorting work across smaller collections.
* Works well for uniformly distributed numeric values.
* Can be stable with an appropriate bucket-sorting implementation.
* Supports arbitrary finite numeric ranges through normalization.
* Allows different sorting algorithms to be used within individual buckets.
* Useful when input distribution is known or predictable.

# 🗁 Disadvantages

* Performance depends heavily on input distribution.
* Poor distributions can produce large, unbalanced buckets.
* Worst-case time can reach \(O(n^2)\) with Insertion Sort.
* Requires additional memory for buckets.
* Choosing the correct number of buckets can be difficult.
* Bucket management introduces overhead.
* Not always suitable for arbitrary datasets with unknown distributions.

# 🗁 When to Use Bucket Sort

Bucket Sort is appropriate when:

* Input values are relatively uniformly distributed.
* The numeric range is known or can be normalized.
* A large collection can be divided into balanced groups.
* Additional memory is available.
* Individual buckets are expected to remain small.
* The distribution characteristics of the input are predictable.

Avoid relying on Bucket Sort for inputs with highly skewed or unpredictable distributions unless the bucket strategy accounts for those characteristics.

# 🗁 Common Mistakes

* Using an incorrect bucket-index formula.
* Forgetting to handle the upper boundary of the normalized range.
* Creating too few or excessively many buckets.
* Assuming all distributions produce balanced buckets.
* Ignoring the complexity of sorting individual buckets.
* Assuming Bucket Sort always runs in linear time.
* Using an unstable internal sorting algorithm when stability is required.
* Forgetting to concatenate buckets in the correct order.
* Failing to handle empty buckets.
* Ignoring negative values when designing the normalization strategy.
* Using arithmetic that can overflow or lose precision for extreme numeric ranges.

# 🗁 Practice Problems

**Fundamentals**

* Implement Bucket Sort for values between zero and one.
* Distribute elements into a fixed number of buckets.
* Sort each bucket using Insertion Sort.
* Concatenate buckets into a sorted array.
* Handle empty buckets.
* Sort an array containing duplicate values.

**Intermediate**

* Implement Bucket Sort for negative and positive numbers.
* Implement Bucket Sort with a configurable bucket count.
* Sort product records by price.
* Sort student records by examination score.
* Preserve the original order of equal-key records.
* Compare different bucket-distribution strategies.

**Advanced**

* Analyze expected bucket sizes under uniform distribution.
* Implement adaptive bucket sizing.
* Benchmark Bucket Sort against Quick Sort and Merge Sort.
* Investigate performance under highly skewed distributions.
* Implement bucket-based sorting for fixed-width decimal values.
* Design a stable generic Bucket Sort for custom numeric keys.

# 🗁 Key Takeaways

* Bucket Sort is a distribution-based sorting algorithm.
* It distributes values into buckets and sorts each bucket individually.
* It performs well when elements are distributed relatively uniformly.
* Its expected complexity can approach \(O(n+k)\) under suitable assumptions.
* Its worst-case complexity can reach \(O(n^2)\) when using Insertion Sort and buckets become highly unbalanced.
* Its auxiliary space complexity is \(O(n+k)\).
* Stability depends on distribution order and the sorting algorithm used inside each bucket.
* Choosing an appropriate bucket count and distribution strategy is essential for performance.
