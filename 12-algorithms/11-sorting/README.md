# Sorting

Sorting is the process of arranging elements in a specific order based on one or more comparison criteria.

The most common sorting orders are:

* **Ascending:** Elements are arranged from smallest to largest.
* **Descending:** Elements are arranged from largest to smallest.

For example, consider the following unsorted array:

```typescript
const numbers = [8, 3, 5, 1, 9, 2];
```

After sorting in ascending order:

```typescript
[1, 2, 3, 5, 8, 9]
```

After sorting in descending order:

```typescript
[9, 8, 5, 3, 2, 1]
```

Sorting is a fundamental operation in computer science because it makes searching, grouping, comparison, and data processing more efficient.

# 🗁 Why Sorting Matters

Sorting is used in many software applications and algorithmic problems.

Common use cases include:

* Ordering products by price or popularity.
* Sorting users by registration date.
* Ranking search results.
* Organizing database query results.
* Scheduling tasks by priority.
* Finding duplicate elements.
* Implementing efficient searching algorithms.
* Calculating medians and percentiles.
* Processing large datasets.
* Preparing data for greedy algorithms.

For example, binary search requires sorted data to eliminate half of the remaining search space at each step.

# 🗁 How Sorting Works

Sorting algorithms use different strategies to arrange elements.

Some algorithms repeatedly compare adjacent elements, while others divide the input into smaller sections and combine sorted results.

Consider this array:

```typescript
const numbers = [5, 2, 8, 1];
```

The sorting process produces:

```mermaid
flowchart TD
    A["[5, 2, 8, 1]"] --> B["[2, 5, 8, 1]"]
    B --> C["[2, 5, 1, 8]"]
    C --> D["[2, 1, 5, 8]"]
    D --> E["[1, 2, 5, 8]"]
```

The exact intermediate steps depend on the sorting algorithm.

# 🗁 Classification of Sorting Algorithms

Sorting algorithms can be classified according to their internal behavior and implementation strategy.

**Comparison-Based Sorting**

These algorithms determine element order by comparing pairs of elements.

Examples:

* Bubble Sort.
* Selection Sort.
* Insertion Sort.
* Merge Sort.
* Quick Sort.
* Heap Sort.

For general comparison-based sorting, the worst-case lower bound is:

\[
\Omega(n\log n)
\]

This lower bound applies to algorithms that rely exclusively on comparisons and must correctly sort arbitrary distinct keys.

**Non-Comparison Sorting**

These algorithms use properties of the input values instead of relying exclusively on pairwise comparisons.

Examples:

* Counting Sort.
* Radix Sort.
* Bucket Sort.

Under suitable input constraints, they can achieve linear or near-linear complexity.

# 🗁 Important Sorting Properties

Sorting algorithms are evaluated using several important characteristics.

**Time Complexity**

Measures how the number of operations grows as input size increases.

Common complexity classes include:

* \(O(n^2)\)
* \(O(n\log n)\)
* \(O(n+k)\)

**Space Complexity**

Measures the additional memory required by the algorithm.

An in-place sorting algorithm uses constant or very small auxiliary storage, depending on the implementation.

**Stability**

A stable sorting algorithm preserves the relative order of elements with equal sorting keys.

Consider:

```typescript
type Student = {
  name: string;
  grade: number;
};

const students: Student[] = [
  { name: "Alice", grade: 85 },
  { name: "Bob", grade: 90 },
  { name: "Charlie", grade: 85 }
];
```

When sorting by grade in ascending order, a stable algorithm preserves Alice before Charlie because they originally appeared in that order.

**In-Place Sorting**

An in-place algorithm rearranges elements within the original collection while using limited additional memory.

**Adaptiveness**

An adaptive sorting algorithm benefits from existing order in the input.

For example, insertion sort performs efficiently when the input is already or nearly sorted.

**Comparison-Based vs. Non-Comparison-Based**

Comparison-based algorithms depend on ordering comparisons, while non-comparison algorithms exploit constraints such as bounded integer ranges or digit representations.

# 🗁 Sorting Complexity Overview

The following table summarizes the commonly taught sorting algorithms.

| Algorithm | Best | Average | Worst | Stable |
|---|---:|---:|---:|---|
| Bubble Sort | \(O(n)\)* | \(O(n^2)\) | \(O(n^2)\) | Yes |
| Selection Sort | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) | Usually no |
| Insertion Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | Yes |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | Yes |
| Quick Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) | Usually no |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | No |
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) | Can be |
| Radix Sort | \(O(d(n+b))\) | \(O(d(n+b))\) | \(O(d(n+b))\) | Yes, with stable digit sorting |
| Bucket Sort | \(O(n+k)\)* | Depends on distribution | \(O(n^2)\)* | Depends on implementation |

\* Best-case and distribution-dependent complexities assume appropriate implementations and input conditions.

Where:

* \(n\) = Number of elements.
* \(k\) = Range or number of buckets, depending on the algorithm.
* \(d\) = Number of processed digits.
* \(b\) = Radix or digit base.

# 🗁 Sorting Algorithms by Strategy

Different algorithms use different problem-solving approaches.

**Exchange-Based Sorting**

Repeatedly exchanges elements that are in the wrong order.

Example:

* Bubble Sort.

**Selection-Based Sorting**

Repeatedly selects the minimum or maximum remaining element and places it in its correct position.

Example:

* Selection Sort.

**Insertion-Based Sorting**

Builds a sorted portion by inserting each new element into its correct position.

Example:

* Insertion Sort.

**Divide and Conquer**

Divides the input into smaller problems, solves them, and combines the results.

Examples:

* Merge Sort.
* Quick Sort.

**Heap-Based Sorting**

Uses a heap to repeatedly extract the maximum or minimum element.

Example:

* Heap Sort.

**Distribution-Based Sorting**

Distributes elements into groups based on their values or digits.

Examples:

* Counting Sort.
* Radix Sort.
* Bucket Sort.

# 🗁 Sorting Algorithm Selection

The best sorting algorithm depends on input size, data distribution, memory constraints, and required properties.

| Requirement | Suitable Algorithm |
|---|---|
| Very small datasets | Insertion Sort |
| Nearly sorted data | Insertion Sort |
| Guaranteed \(O(n\log n)\) time with stable ordering | Merge Sort |
| Fast average performance with low auxiliary memory | Quick Sort |
| Guaranteed \(O(n\log n)\) time and in-place sorting | Heap Sort |
| Small bounded integer range | Counting Sort |
| Fixed-width integer or string keys | Radix Sort |
| Uniformly distributed values in a suitable range | Bucket Sort |

These are general guidelines rather than universal rules. Production sorting implementations often combine multiple algorithms to improve performance across different input patterns.

# 🗁 Built-in Sorting in TypeScript

JavaScript and TypeScript provide the `Array.prototype.sort()` method.

For numeric values, always provide a comparator when numerical ordering is required.

```typescript
const numbers = [40, 5, 100, 25, 10];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [5, 10, 25, 40, 100]
```

The comparator determines the relative ordering:

* Negative result: `a` comes before `b`.
* Positive result: `b` comes before `a`.
* Zero: Both values are equivalent for the comparison.

Descending order:

```typescript
numbers.sort((a, b) => b - a);
```

Sorting objects:

```typescript
type Product = {
  name: string;
  price: number;
};

const products: Product[] = [
  { name: "Keyboard", price: 50 },
  { name: "Mouse", price: 20 },
  { name: "Monitor", price: 200 }
];

products.sort((a, b) => a.price - b.price);
```

For string comparisons, use `localeCompare()` when locale-aware ordering is appropriate.

```typescript
const names = ["Charlie", "Alice", "Bob"];

names.sort((a, b) => a.localeCompare(b));
```

**Important:** `sort()` mutates the original array.

To create a sorted copy without modifying the original:

```typescript
const original = [8, 3, 5, 1];

const sorted = [...original].sort((a, b) => a - b);
```

Alternatively, modern JavaScript supports `toSorted()`:

```typescript
const sortedCopy = original.toSorted((a, b) => a - b);
```

# 🗁 Sorting Workflow

A systematic process helps when selecting or implementing a sorting algorithm.

```mermaid
flowchart TD
    A["Analyze Input Data"] --> B["Identify Data Type"]
    B --> C["Determine Ordering Criteria"]
    C --> D["Evaluate Input Size"]
    D --> E["Check Memory Constraints"]
    E --> F["Determine Stability Requirements"]
    F --> G["Select Sorting Algorithm"]
    G --> H["Implement or Use Built-in Sort"]
    H --> I["Verify Correctness"]
    I --> J["Analyze Time and Space Complexity"]
```

# 🗁 Common Sorting Problems

Sorting is frequently used as a foundation for other algorithmic problems.

Examples include:

**Array Ordering**

* Sort an array in ascending order.
* Sort an array in descending order.
* Sort an array of objects by multiple fields.
* Sort strings alphabetically.

**Duplicates and Frequency**

* Find duplicate elements.
* Find the most frequent element.
* Group elements by value.
* Remove duplicates from sorted arrays.

**Searching and Selection**

* Find the Kth largest element.
* Find the Kth smallest element.
* Find the median of two sorted arrays.
* Find a pair with a given sum.

**Intervals and Scheduling**

* Merge overlapping intervals.
* Find minimum meeting rooms.
* Schedule activities.
* Find non-overlapping intervals.

**Greedy Algorithms**

* Assign jobs by priority.
* Minimize waiting time.
* Select maximum compatible activities.
* Construct minimum-cost connections.

# 🗁 Common Mistakes

* Forgetting to provide a numeric comparator to `sort()`.
* Assuming `sort()` returns a new array.
* Confusing stability with in-place behavior.
* Ignoring the worst-case complexity.
* Choosing an algorithm without considering input distribution.
* Assuming all \(O(n\log n)\) algorithms require the same amount of memory.
* Using Counting Sort without considering the value range.
* Using Bucket Sort without considering the distribution of values.
* Forgetting to test empty arrays and arrays containing duplicate values.
* Implementing unstable behavior when relative ordering of equal keys matters.

# 🗁 Learning Roadmap

The sorting section explores each algorithm individually.

| File | Topic |
|---|---|
| `01-sorting-fundamentals.md` | Sorting concepts and properties |
| `02-bubble-sort.md` | Adjacent comparisons and exchanges |
| `03-selection-sort.md` | Minimum and maximum selection |
| `04-insertion-sort.md` | Building a sorted portion |
| `05-merge-sort.md` | Divide and conquer with merging |
| `06-quick-sort.md` | Partitioning and pivot selection |
| `07-heap-sort.md` | Heap-based sorting |
| `08-counting-sort.md` | Frequency-based sorting |
| `09-radix-sort.md` | Digit-by-digit sorting |
| `10-bucket-sort.md` | Distribution-based sorting |
| `11-sorting-comparison.md` | Algorithm comparison and selection |

# 🗁 Key Takeaways

* Sorting arranges data according to a defined ordering criterion.
* Sorting is essential for searching, grouping, ranking, and optimization.
* Algorithms differ in time complexity, space complexity, stability, and adaptiveness.
* Comparison-based sorting has an \(\Omega(n\log n)\) worst-case lower bound for general sorting.
* Merge Sort and Heap Sort guarantee \(O(n\log n)\) time.
* Quick Sort provides \(O(n\log n)\) average time but can degrade to \(O(n^2)\).
* Insertion Sort performs well on small or nearly sorted datasets.
* Counting, Radix, and Bucket Sort exploit specific input properties.
* TypeScript supports built-in sorting through `Array.prototype.sort()`.
* Choosing the correct sorting algorithm requires understanding the data and application constraints.
