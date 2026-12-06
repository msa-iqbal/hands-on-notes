# Sorting Fundamentals

Sorting is a fundamental algorithmic operation that arranges elements in a collection according to a defined ordering rule.

A sorting algorithm transforms an unordered or partially ordered collection into an ordered sequence.

For example:

```typescript
const numbers = [9, 3, 7, 1, 5];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [1, 3, 5, 7, 9]
```

Sorting is not limited to numerical values. It can be applied to strings, objects, dates, records, and other data types whenever a meaningful ordering relation can be defined.

# 🗁 Ordering Relationships

A sorting algorithm needs a rule for determining which element should come before another.

**Ascending Order**

Elements are arranged from smallest to largest.

\[
a_1 \leq a_2 \leq \cdots \leq a_n
\]

Example:

```typescript
[2, 4, 6, 8, 10]
```

**Descending Order**

Elements are arranged from largest to smallest.

\[
a_1 \geq a_2 \geq \cdots \geq a_n
\]

Example:

```typescript
[10, 8, 6, 4, 2]
```

**Custom Ordering**

Elements can be sorted according to application-specific properties.

```typescript
type Employee = {
  name: string;
  salary: number;
};

const employees: Employee[] = [
  { name: "Alice", salary: 50000 },
  { name: "Bob", salary: 70000 },
  { name: "Charlie", salary: 60000 }
];

employees.sort((a, b) => a.salary - b.salary);
```

The comparator defines salary as the sorting key.

# 🗁 Sorting Terminology

Understanding common terminology makes it easier to analyze sorting algorithms.

| Term | Meaning |
|---|---|
| Key | Value or property used to determine ordering |
| Comparator | Function that defines relative ordering |
| Stable sort | Preserves relative order of equal-key elements |
| In-place sort | Uses limited auxiliary memory |
| Adaptive sort | Benefits from existing order |
| Pass | A complete or partial iteration through data |
| Pivot | Element used to partition data in Quick Sort |
| Partition | Dividing elements according to a condition |
| Run | A consecutive sequence of already ordered elements |
| Auxiliary space | Additional memory used by an algorithm |

# 🗁 Comparison-Based Sorting

Comparison-based algorithms determine element order through comparisons.

For example, given:

```typescript
const values = [7, 2, 5];
```

An algorithm may compare:

```typescript
7 > 2
```

The result indicates that `2` should appear before `7` in ascending order.

Common comparison-based algorithms include:

* Bubble Sort.
* Selection Sort.
* Insertion Sort.
* Merge Sort.
* Quick Sort.
* Heap Sort.

These algorithms differ in how they select, compare, move, and arrange elements.

# 🗁 Comparison Function

A comparator defines the ordering between two values.

In TypeScript, a numeric comparator commonly returns:

* A negative number when the first value should come before the second.
* A positive number when the first value should come after the second.
* Zero when both values are equivalent for sorting purposes.

Example:

```typescript
function compareNumbers(
  a: number,
  b: number
): number {
  if (a < b) return -1;
  if (a > b) return 1;

  return 0;
}

const numbers = [8, 3, 6, 1, 5];

numbers.sort(compareNumbers);

console.log(numbers);
// [1, 3, 5, 6, 8]
```

Descending order:

```typescript
function compareDescending(
  a: number,
  b: number
): number {
  if (a > b) return -1;
  if (a < b) return 1;

  return 0;
}
```

Using explicit comparisons avoids potential arithmetic overflow in languages with fixed-width integer types.

# 🗁 Comparator Requirements

A reliable comparator should define a consistent ordering.

For ordinary ascending sorting, it should satisfy these principles:

**Reflexivity of Equality**

An element compares equal to itself.

\[
compare(a,a)=0
\]

**Antisymmetry of Sign**

If `a` comes before `b`, then `b` must come after `a`.

\[
sign(compare(a,b))=-sign(compare(b,a))
\]

**Transitivity**

If `a` comes before `b`, and `b` comes before `c`, then `a` must come before `c`.

\[
a < b \land b < c \Rightarrow a < c
\]

These properties prevent inconsistent ordering behavior.

Comparators should also handle special values such as `NaN` explicitly when they may appear in numeric data.

# 🗁 Stability

A sorting algorithm is stable when elements with equal sorting keys retain their original relative order.

Consider these records:

```typescript
type Student = {
  name: string;
  score: number;
};

const students: Student[] = [
  { name: "Alice", score: 85 },
  { name: "Bob", score: 90 },
  { name: "Charlie", score: 85 },
  { name: "David", score: 90 }
];
```

Sort by score in ascending order.

A stable result is:

```typescript
[
  { name: "Alice", score: 85 },
  { name: "Charlie", score: 85 },
  { name: "Bob", score: 90 },
  { name: "David", score: 90 }
]
```

Alice remains before Charlie, and Bob remains before David.

A conceptual illustration:

```mermaid
flowchart TD
    A["Original Records"] --> B["Alice: 85"]
    A --> C["Bob: 90"]
    A --> D["Charlie: 85"]
    A --> E["David: 90"]
    B --> F["Stable Sort by Score"]
    D --> F
    C --> F
    E --> F
    F --> G["Alice: 85"]
    F --> H["Charlie: 85"]
    F --> I["Bob: 90"]
    F --> J["David: 90"]
```

**Stable Algorithms**

* Bubble Sort.
* Insertion Sort.
* Merge Sort.
* Counting Sort when implemented with stable placement.
* Radix Sort when each digit-sorting pass is stable.

**Usually Unstable Algorithms**

* Selection Sort.
* Quick Sort.
* Heap Sort.

Stability is important when sorting records by multiple criteria or preserving an earlier ordering.

# 🗁 Multi-Level Sorting

Stable sorting allows multiple sorting operations to be composed.

Suppose employees should be sorted by:

1. Department alphabetically.
2. Salary descending within each department.

One approach is to perform stable sorting in reverse priority order:

```typescript
type EmployeeRecord = {
  name: string;
  department: string;
  salary: number;
};

const records: EmployeeRecord[] = [
  { name: "Alice", department: "Engineering", salary: 70000 },
  { name: "Bob", department: "Sales", salary: 60000 },
  { name: "Charlie", department: "Engineering", salary: 80000 },
  { name: "David", department: "Sales", salary: 75000 }
];

records.sort((a, b) => b.salary - a.salary);

records.sort((a, b) =>
  a.department.localeCompare(b.department)
);
```

Because the second sort is stable, the salary ordering within each department is preserved.

Alternatively, use one composite comparator:

```typescript
records.sort((a, b) => {
  const departmentOrder =
    a.department.localeCompare(b.department);

  if (departmentOrder !== 0) {
    return departmentOrder;
  }

  return b.salary - a.salary;
});
```

A composite comparator makes the ordering requirements explicit and does not depend on performing multiple sorting passes.

# 🗁 In-Place Sorting

An in-place sorting algorithm rearranges elements within the original collection while using a limited amount of additional memory.

For example, Selection Sort repeatedly swaps elements in the original array.

```typescript
function selectionSort(
  values: number[]
): void {
  for (let i = 0; i < values.length - 1; i++) {
    let minIndex = i;

    for (let j = i + 1; j < values.length; j++) {
      if (values[j] < values[minIndex]) {
        minIndex = j;
      }
    }

    if (minIndex !== i) {
      [values[i], values[minIndex]] =
        [values[minIndex], values[i]];
    }
  }
}
```

This implementation modifies the original array and uses:

\[
O(1)
\]

Auxiliary space.

In-place does not necessarily mean zero additional memory. Some algorithms use a small amount of temporary storage or recursion-stack space.

# 🗁 Out-of-Place Sorting

An out-of-place sorting algorithm uses additional memory to construct the sorted result.

Merge Sort is a common example.

```typescript
function mergeSort(
  values: number[]
): number[] {
  if (values.length <= 1) {
    return values;
  }

  const middle = Math.floor(values.length / 2);

  const left = mergeSort(values.slice(0, middle));
  const right = mergeSort(values.slice(middle));

  return merge(left, right);
}

function merge(
  left: number[],
  right: number[]
): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  while (i < left.length) {
    result.push(left[i++]);
  }

  while (j < right.length) {
    result.push(right[j++]);
  }

  return result;
}
```

The algorithm creates additional arrays during splitting and merging.

Its typical auxiliary space complexity is:

\[
O(n)
\]

# 🗁 Adaptiveness

An adaptive sorting algorithm takes advantage of existing order in the input.

Consider two arrays:

```typescript
const nearlySorted = [1, 2, 3, 5, 4, 6, 7];

const randomOrder = [7, 2, 5, 1, 6, 3, 4];
```

Insertion Sort performs efficiently on the nearly sorted array because most elements require very few movements.

Its best-case time complexity is:

\[
O(n)
\]

Its worst-case time complexity is:

\[
O(n^2)
\]

Some advanced sorting implementations detect existing ordered runs and adapt their behavior accordingly.

# 🗁 Time Complexity

Time complexity describes how an algorithm's execution cost grows as input size increases.

For sorting, input size is usually represented by \(n\), the number of elements.

Common complexity classes include:

**Constant Time**

\[
O(1)
\]

Not a typical complete sorting complexity for arbitrary input.

**Linear Time**

\[
O(n)
\]

Possible for specialized non-comparison sorting algorithms under suitable constraints.

**Linearithmic Time**

\[
O(n\log n)
\]

Common for efficient general-purpose comparison sorting algorithms.

**Quadratic Time**

\[
O(n^2)
\]

Common for simple algorithms such as Bubble Sort, Selection Sort, and Insertion Sort.

# 🗁 Space Complexity

Space complexity describes the additional memory required by a sorting algorithm.

Examples:

| Algorithm | Typical Auxiliary Space |
|---|---:|
| Bubble Sort | \(O(1)\) |
| Selection Sort | \(O(1)\) |
| Insertion Sort | \(O(1)\) |
| Merge Sort | \(O(n)\) |
| Quick Sort | \(O(\log n)\) average recursion stack |
| Heap Sort | \(O(1)\) |

Actual space usage depends on the implementation.

For example, recursive Quick Sort can require \(O(n)\) stack space in its worst case when partitions are highly unbalanced.

# 🗁 Lower Bound of Comparison Sorting

A comparison-based sorting algorithm must distinguish among possible permutations of the input.

For \(n\) distinct elements, there are:

\[
n!
\]

Possible permutations.

A comparison can provide information about the relative order of two elements. In the comparison decision-tree model, correctly identifying every permutation requires a tree with at least \(n!\) leaves.

The minimum worst-case number of comparisons is therefore bounded by:

\[
\lceil \log_2(n!) \rceil
\]

Using Stirling's approximation:

\[
\log_2(n!) = \Theta(n\log n)
\]

Therefore, general comparison-based sorting has a worst-case lower bound of:

\[
\Omega(n\log n)
\]

This explains why Merge Sort and Heap Sort achieve asymptotically optimal worst-case comparison complexity.

Non-comparison sorting algorithms can achieve better bounds by exploiting additional information about the input.

# 🗁 Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Auxiliary Space | Stable |
|---|---:|---:|---:|---:|---|
| Bubble Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Selection Sort | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | No |
| Insertion Sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) | Yes |
| Quick Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) | Depends on implementation | Usually no |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) | No |

The table describes common implementations. Specific optimizations can change best-case behavior or auxiliary memory usage.

# 🗁 JavaScript and TypeScript Sorting Behavior

The built-in `Array.prototype.sort()` method sorts array elements in place.

Without a comparator, values are converted to strings and compared according to UTF-16 code units.

```typescript
const values = [2, 10, 1, 20];

values.sort();

console.log(values);
// [1, 10, 2, 20]
```

This is not numerical ordering.

Use a comparator:

```typescript
values.sort((a, b) => a - b);

console.log(values);
// [1, 2, 10, 20]
```

Modern ECMAScript requires stable array sorting.

However, the language specification does not require a particular sorting algorithm or a universal time complexity for the built-in method.

For non-mutating sorting, use:

```typescript
const original = [5, 1, 8, 3];

const sorted = original.toSorted((a, b) => a - b);
```

# 🗁 Practical Considerations

When selecting or implementing a sorting algorithm, consider:

**Input Size**

Simple algorithms may be appropriate for very small arrays, while larger datasets generally benefit from more efficient algorithms.

**Data Distribution**

Counting Sort and Bucket Sort can perform well when the input values satisfy their distribution or range assumptions.

**Stability Requirements**

Stable sorting is useful when equal-key records must preserve their original relative order.

**Memory Constraints**

In-place algorithms are useful when auxiliary memory must be minimized.

**Worst-Case Guarantees**

Systems requiring predictable performance may prefer algorithms with guaranteed \(O(n\log n)\) worst-case complexity.

**Implementation Complexity**

Built-in sorting methods are usually preferable in production applications unless custom algorithmic behavior is required.

# 🗁 Common Mistakes

* Assuming all sorting algorithms are stable.
* Treating in-place sorting as equivalent to zero memory usage.
* Ignoring the comparator's consistency requirements.
* Forgetting that JavaScript's default sort uses string-based ordering.
* Assuming every sorting algorithm has \(O(n\log n)\) worst-case complexity.
* Ignoring recursion-stack memory.
* Confusing the input's existing order with guaranteed adaptive behavior.
* Assuming non-comparison sorting works efficiently for arbitrary values.
* Using subtraction-based comparators when fixed-width integer overflow is possible in another language.

# 🗁 Key Takeaways

* Sorting arranges elements according to a defined ordering relation.
* Comparators determine the relative order of elements.
* Stability preserves the relative order of equal-key elements.
* In-place algorithms use limited auxiliary memory.
* Adaptive algorithms benefit from existing input order.
* Comparison-based sorting has an \(\Omega(n\log n)\) worst-case lower bound for general sorting.
* Merge Sort and Heap Sort guarantee \(O(n\log n)\) worst-case time.
* Quick Sort has \(O(n\log n)\) average time but \(O(n^2)\) worst-case time.
* JavaScript and TypeScript provide built-in sorting through `Array.prototype.sort()`.
* Understanding stability, memory requirements, input characteristics, and complexity is essential when choosing a sorting algorithm.
