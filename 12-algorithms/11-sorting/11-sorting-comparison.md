# Sorting Comparison

Sorting is a fundamental operation in computer science that arranges data according to a defined ordering rule.

Different sorting algorithms use different strategies to organize elements. Some rely on comparisons, while others use properties of the input values, such as digit positions, frequency counts, or value distributions.

Choosing an appropriate sorting algorithm requires understanding:

* Time complexity.
* Space complexity.
* Stability.
* In-place behavior.
* Adaptiveness.
* Input characteristics.
* Memory usage.
* Practical performance.

This document compares the major sorting algorithms and explains how to select an appropriate algorithm for different problem requirements.

# 🗁 Classification of Sorting Algorithms

Sorting algorithms can be classified according to their underlying techniques.

**Comparison-Based Sorting**

These algorithms determine element order by comparing pairs of elements.

Examples:

* Bubble Sort
* Selection Sort
* Insertion Sort
* Merge Sort
* Quick Sort
* Heap Sort

**Non-Comparison-Based Sorting**

These algorithms use information about the values or their representation instead of relying exclusively on pairwise comparisons.

Examples:

* Counting Sort
* Radix Sort
* Bucket Sort

# 🗁 Sorting Algorithm Classification Diagram

```mermaid
flowchart TD
    A["Sorting Algorithms"] --> B["Comparison-Based"]
    A --> C["Non-Comparison-Based"]

    B --> D["Bubble Sort"]
    B --> E["Selection Sort"]
    B --> F["Insertion Sort"]
    B --> G["Merge Sort"]
    B --> H["Quick Sort"]
    B --> I["Heap Sort"]

    C --> J["Counting Sort"]
    C --> K["Radix Sort"]
    C --> L["Bucket Sort"]
```

# 🗁 Comparison-Based Sorting Algorithms

Comparison-based algorithms use an ordering relation to determine which element should appear first.

For example:

```typescript
const a = 10;
const b = 5;

if (a > b) {
  console.log("a is greater");
}
```

The sorting algorithm repeatedly performs comparisons and rearranges elements until the required order is achieved.

# 🗁 Comparison-Based Sorting Complexity

| Algorithm | Best | Average | Worst |
|---|---:|---:|---:|
| Bubble Sort (optimized) | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) |
| Selection Sort | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) |
| Insertion Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) |
| Quick Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) |

The best-case complexity of Bubble Sort assumes an optimized implementation that stops when a complete pass performs no swaps.

# 🗁 Non-Comparison-Based Sorting Algorithms

Non-comparison-based algorithms exploit additional properties of the input.

For example:

* Counting Sort uses frequencies of integer keys.
* Radix Sort processes individual digits or character positions.
* Bucket Sort distributes values into groups and sorts each group.

These algorithms can achieve better asymptotic performance than comparison-based algorithms under suitable input constraints.

# 🗁 Non-Comparison-Based Sorting Complexity

| Algorithm | Typical Time Complexity | Auxiliary Space |
|---|---:|---:|
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) |
| Radix Sort | \(O(d(n+b))\) | \(O(n+b)\) |
| Bucket Sort | Expected \(O(n+k)\) under suitable distributions | \(O(n+k)\) |

Where:

* \(n\) is the number of elements.
* \(k\) is the counting range or number of buckets, depending on the algorithm.
* \(d\) is the number of digit positions.
* \(b\) is the radix.

These complexities depend on the input representation and distribution assumptions.

# 🗁 Complete Sorting Algorithm Comparison

The following table summarizes the primary properties of the algorithms covered in this section.

| Algorithm | Best Time | Average Time | Worst Time | Auxiliary Space | Stable |
|---|---:|---:|---:|---:|---|
| Bubble Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Selection Sort | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | No |
| Insertion Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) | Yes |
| Quick Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) | Typically \(O(\log n)\) | No |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) | No |
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) | Can be |
| Radix Sort | \(O(d(n+b))\) | \(O(d(n+b))\) | \(O(d(n+b))\) | \(O(n+b)\) | Can be |
| Bucket Sort | \(O(n+k)\) under favorable distributions | Expected \(O(n+k)\) under suitable assumptions | \(O(n^2+k)\) with Insertion Sort | \(O(n+k)\) | Can be |

Space complexities describe typical implementations, not every possible optimized variant.

# 🗁 Stability Comparison

Stability describes whether equal-key elements preserve their original relative order.

Consider:

```typescript
type Student = {
  name: string;
  score: number;
};

const students: Student[] = [
  { name: "Alice", score: 85 },
  { name: "Bob", score: 90 },
  { name: "Charlie", score: 85 }
];
```

When sorting by score, a stable algorithm preserves Alice before Charlie because both have the same score and Alice appeared first.

**Stable Algorithms**

* Bubble Sort
* Insertion Sort
* Merge Sort
* Counting Sort with cumulative counts and stable placement
* Radix Sort with stable digit sorting
* Bucket Sort when distribution and internal sorting preserve stability

**Normally Unstable Algorithms**

* Selection Sort
* Quick Sort
* Heap Sort

Stability is important when sorting records by multiple keys.

# 🗁 In-Place Sorting Comparison

An in-place sorting algorithm uses constant or very limited additional memory relative to the input size.

| Algorithm | In-Place | Explanation |
|---|---|---|
| Bubble Sort | Yes | Swaps elements directly |
| Selection Sort | Yes | Uses direct swaps |
| Insertion Sort | Yes | Shifts elements within the array |
| Merge Sort | No, standard array implementation | Requires auxiliary arrays |
| Quick Sort | Yes, partitioning implementation | Usually uses logarithmic recursion stack |
| Heap Sort | Yes | Uses the input array as a heap |
| Counting Sort | No, standard implementation | Requires counting and usually output arrays |
| Radix Sort | No, standard implementation | Requires auxiliary output storage |
| Bucket Sort | No, standard implementation | Requires separate buckets |

Quick Sort is commonly described as in-place because it partitions the original array without allocating another array proportional to its size. However, recursive implementations still require call-stack memory.

# 🗁 Adaptive Sorting Algorithms

An adaptive sorting algorithm can take advantage of existing order in the input.

For example, Insertion Sort performs efficiently when an array is already sorted or nearly sorted.

| Algorithm | Adaptive Behavior |
|---|---|
| Bubble Sort (optimized) | Detects an already sorted array |
| Insertion Sort | Efficient for nearly sorted arrays |
| Selection Sort | Not meaningfully adaptive |
| Merge Sort | Standard implementation generally processes all levels |
| Quick Sort | Depends on partition strategy and input |
| Heap Sort | Does not significantly benefit from existing order |

Adaptiveness matters when the input frequently contains partially sorted data.

# 🗁 Comparison Sorting Lower Bound

For general comparison-based sorting, the worst-case number of comparisons has a lower bound of:

\[
\Omega(n\log n)
\]

This bound can be understood using a decision tree.

For \(n\) distinct elements, there are:

\[
n!
\]

Possible input permutations.

A comparison decision tree must distinguish among all these permutations.

A binary decision tree with height \(h\) can have at most:

\[
2^h
\]

Leaves.

Therefore:

\[
2^h\ge n!
\]

Taking logarithms:

\[
h\ge\log_2(n!)
\]

Using the asymptotic approximation:

\[
\log(n!)=\Theta(n\log n)
\]

The lower bound becomes:

\[
\Omega(n\log n)
\]

This explains why general comparison-based sorting algorithms cannot guarantee better than \(O(n\log n)\) worst-case time.

Non-comparison-based algorithms avoid this lower bound by using additional assumptions about their input values.

# 🗁 Practical Performance Considerations

Asymptotic complexity is important, but it does not fully determine real-world performance.

Two algorithms with the same Big-O complexity can have noticeably different execution times.

Important factors include:

**Constant Factors**

An algorithm with fewer operations per element can be faster even when both algorithms have the same asymptotic complexity.

**Cache Locality**

Algorithms that access nearby memory locations efficiently can benefit from CPU cache behavior.

Array-based sorting algorithms often have better cache locality than pointer-heavy data structures.

**Memory Allocation**

Creating temporary arrays, objects, or buckets can introduce allocation and garbage-collection overhead.

**Branch Prediction**

Conditional comparisons and unpredictable branches can affect processor execution efficiency.

**Input Distribution**

The arrangement and distribution of values can significantly influence algorithms such as Quick Sort and Bucket Sort.

**Data Size**

An algorithm with a theoretically better complexity may still be slower for small datasets because of initialization and implementation overhead.

# 🗁 Choosing the Right Sorting Algorithm

The best algorithm depends on the constraints of the problem.

| Requirement | Suitable Algorithm |
|---|---|
| Small datasets | Insertion Sort |
| Nearly sorted data | Insertion Sort |
| Guaranteed \(O(n\log n)\) worst case | Merge Sort or Heap Sort |
| Stable sorting | Merge Sort |
| Constant auxiliary memory | Heap Sort |
| Fast general-purpose array sorting | Quick Sort variants |
| Bounded integer range | Counting Sort |
| Fixed-width integer keys | Radix Sort |
| Uniformly distributed numeric values | Bucket Sort |
| Minimal implementation complexity for small data | Insertion Sort |

These are general recommendations. Runtime implementations may use hybrid algorithms that combine multiple sorting techniques.

# 🗁 Decision Flowchart

```mermaid
flowchart TD
    A["Choose a Sorting Algorithm"] --> B{"Are keys bounded integers?"}

    B -->|Yes| C{"Is the range manageable?"}
    C -->|Yes| D["Counting Sort"]
    C -->|No| E{"Can digits be processed efficiently?"}
    E -->|Yes| F["Radix Sort"]
    E -->|No| G["Comparison-Based Sort"]

    B -->|No| H{"Are values uniformly distributed?"}
    H -->|Yes| I["Bucket Sort"]
    H -->|No| J{"Is input small or nearly sorted?"}

    J -->|Yes| K["Insertion Sort"]
    J -->|No| L{"Is stability required?"}

    L -->|Yes| M["Merge Sort"]
    L -->|No| N{"Is constant extra memory required?"}

    N -->|Yes| O["Heap Sort"]
    N -->|No| P["Quick Sort or Hybrid Sort"]
```

# 🗁 Sorting in JavaScript and TypeScript

JavaScript provides a built-in sorting method:

```typescript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [10, 20, 30, 40]
```

The numeric comparator is necessary because the default sorting behavior converts elements to strings and compares their UTF-16 code-unit sequences.

For example:

```typescript
const numbers = [1, 10, 2, 20];

console.log(numbers.sort());

// [1, 10, 2, 20]
```

Numeric ascending order requires:

```typescript
numbers.sort((a, b) => a - b);
```

Modern ECMAScript specifies stable sorting for `Array.prototype.sort()`.

However, the specific internal sorting algorithm is implementation-dependent. Developers should not assume that every JavaScript runtime uses Quick Sort, Merge Sort, or a particular hybrid algorithm.

# 🗁 Non-Mutating Sorting

The `sort()` method modifies the original array.

When the original data must remain unchanged, use `toSorted()` in environments that support it.

```typescript
const original = [40, 10, 30, 20];

const sorted = original.toSorted(
  (a, b) => a - b
);

console.log(sorted);
// [10, 20, 30, 40]

console.log(original);
// [40, 10, 30, 20]
```

For older environments, create a copy before sorting:

```typescript
const sorted = [...original].sort(
  (a, b) => a - b
);
```

# 🗁 Sorting Objects

Objects can be sorted using a comparator based on one or more properties.

Example:

```typescript
type Employee = {
  id: number;
  name: string;
  salary: number;
};

const employees: Employee[] = [
  { id: 1, name: "Alice", salary: 50000 },
  { id: 2, name: "Bob", salary: 70000 },
  { id: 3, name: "Charlie", salary: 60000 }
];

const sortedEmployees = employees.toSorted(
  (a, b) => a.salary - b.salary
);

console.log(sortedEmployees);
```

For descending order:

```typescript
const sortedEmployees = employees.toSorted(
  (a, b) => b.salary - a.salary
);
```

For multiple sorting criteria:

```typescript
const sortedEmployees = employees.toSorted(
  (a, b) => {
    const salaryDifference =
      b.salary - a.salary;

    if (salaryDifference !== 0) {
      return salaryDifference;
    }

    return a.name.localeCompare(b.name);
  }
);
```

This sorts employees by:

* Salary in descending order.
* Name in ascending order when salaries are equal.

# 🗁 Sorting Custom Data Types

A reusable comparator can define the ordering of custom objects.

```typescript
type Product = {
  name: string;
  price: number;
  rating: number;
};

const products: Product[] = [
  {
    name: "Keyboard",
    price: 50,
    rating: 4.5
  },
  {
    name: "Mouse",
    price: 20,
    rating: 4.8
  },
  {
    name: "Monitor",
    price: 200,
    rating: 4.7
  }
];

function compareProducts(
  a: Product,
  b: Product
): number {
  return a.price - b.price;
}

const sortedProducts = products.toSorted(
  compareProducts
);
```

A comparator should define a consistent ordering.

For reliable sorting, it should satisfy the expected ordering properties, including consistency and transitivity.

# 🗁 Common Sorting Pitfalls

* Assuming all sorting algorithms have the same time complexity.
* Ignoring the worst-case complexity of Quick Sort.
* Assuming Heap Sort is stable.
* Assuming Merge Sort is always in-place.
* Ignoring the memory requirements of non-comparison-based algorithms.
* Choosing Counting Sort for an extremely large key range.
* Assuming Bucket Sort always has linear time complexity.
* Forgetting that standard JavaScript `sort()` mutates the array.
* Forgetting to provide a numeric comparator for number arrays.
* Assuming the runtime uses a specific internal sorting algorithm.
* Ignoring the effect of input distribution.
* Choosing an algorithm based only on Big-O notation without benchmarking realistic workloads.

# 🗁 Benchmarking Sorting Algorithms

Benchmarking helps compare practical performance under realistic conditions.

A useful benchmark should:

* Use identical input data.
* Test multiple input sizes.
* Include random, sorted, reverse-sorted, and duplicate-heavy datasets.
* Avoid measuring input generation as part of sorting time.
* Avoid allowing one algorithm to modify the input used by another.
* Run multiple iterations.
* Compare median execution times.
* Record memory consumption where relevant.

Example benchmark structure:

```typescript
type SortFunction = (
  values: number[]
) => number[];

function benchmarkSort(
  name: string,
  sort: SortFunction,
  input: number[],
  iterations = 10
): void {
  const durations: number[] = [];

  for (let i = 0; i < iterations; i++) {
    const values = [...input];

    const start = performance.now();

    sort(values);

    const end = performance.now();

    durations.push(end - start);
  }

  durations.sort((a, b) => a - b);

  const median = durations[
    Math.floor(durations.length / 2)
  ];

  console.log(`${name}: ${median.toFixed(3)} ms`);
}
```

This structure assumes the supplied sorting function returns the sorted result or otherwise performs the sorting operation. If an implementation sorts in place and returns `void`, adapt it to the common `SortFunction` interface before benchmarking.

For meaningful comparisons, use the same input distribution and validate that each algorithm produces the correct result.

# 🗁 Sorting Algorithm Selection Checklist

Before choosing an algorithm, evaluate:

* [ ] Is the input small or large?
* [ ] Is the input already partially sorted?
* [ ] Is stable sorting required?
* [ ] Is constant auxiliary memory required?
* [ ] Are the values bounded integers?
* [ ] Is the key range manageable?
* [ ] Are values uniformly distributed?
* [ ] Is worst-case performance important?
* [ ] Is the input composed of primitive values or records?
* [ ] Does the runtime already provide an optimized sorting implementation?
* [ ] Has the algorithm been benchmarked against realistic data?

# 🗁 Practice Problems

**Fundamentals**

* Compare Bubble Sort and Insertion Sort.
* Explain why Selection Sort performs the same number of comparisons in every case.
* Explain why Merge Sort guarantees \(O(n\log n)\) time.
* Explain why Quick Sort can degrade to \(O(n^2)\).
* Explain why Heap Sort is not stable.
* Identify the difference between comparison and non-comparison sorting.

**Intermediate**

* Select an algorithm for a nearly sorted dataset.
* Select an algorithm for a bounded integer range.
* Compare stable and unstable sorting with object records.
* Implement a benchmark for several sorting algorithms.
* Compare in-place and out-of-place sorting.
* Analyze sorting algorithms under different input distributions.

**Advanced**

* Prove the comparison-sorting lower bound using a decision tree.
* Compare hybrid sorting strategies.
* Investigate cache locality in different sorting algorithms.
* Benchmark Quick Sort, Merge Sort, and Heap Sort.
* Evaluate memory allocation overhead.
* Design a sorting strategy for a large production dataset.
* Compare algorithmic complexity with actual runtime performance.

# 🗁 Key Takeaways

* Sorting algorithms use different strategies and have different trade-offs.
* Comparison-based sorting has an \(\Omega(n\log n)\) worst-case lower bound for general inputs.
* Non-comparison-based sorting can outperform this bound under suitable input constraints.
* Stability matters when equal-key records must preserve their original order.
* In-place sorting reduces additional memory requirements.
* Adaptive algorithms can exploit existing order.
* Input distribution can significantly influence performance.
* Big-O complexity does not fully predict practical execution time.
* The correct sorting algorithm depends on input size, key representation, memory constraints, stability requirements, and performance goals.
* JavaScript provides stable built-in sorting, but its internal algorithm is implementation-dependent.
