# Searching

Searching is a fundamental operation in computer science that involves locating a specific element, value, or record within a collection of data.

A searching algorithm determines whether a target exists and, when possible, returns its position or associated information.

Searching is used extensively in:

* Database queries.
* Search engines.
* File systems.
* Web applications.
* Authentication systems.
* Data structures.
* Information retrieval.
* Graph traversal.
* Recommendation systems.

The efficiency of a searching algorithm depends on factors such as:

* Collection size.
* Data organization.
* Whether the data is sorted.
* Data structure.
* Search frequency.
* Memory constraints.
* Number of queries.

# 🗁 Learning Objectives

After completing this section, you should understand:

* Fundamental searching concepts.
* Linear Search and Binary Search.
* Interpolation Search.
* Search on Answer.
* Two-Pointer Search.
* Searching in different data structures.
* Time and space complexity analysis.
* How to select an appropriate searching strategy.
* Common searching problems and optimization techniques.

# 🗁 Searching Fundamentals

Searching involves comparing a target value against elements in a collection.

Consider:

```typescript
const numbers = [10, 20, 30, 40, 50];

const target = 30;
```

The objective is to determine whether `30` exists and, if it does, identify its index.

A search operation can produce several outcomes:

* Target found.
* Target not found.
* Multiple matching elements found.
* First or last matching position found.
* Insertion position identified.

The expected result depends on the searching problem.

# 🗁 Searching Terminology

| Term | Description |
|---|---|
| Search Space | Collection of possible candidates |
| Target | Value being searched for |
| Key | Attribute used to identify a record |
| Index | Position of an element in an array |
| Match | Element satisfying the search condition |
| Search Result | Position, value, or associated record |
| Sorted Data | Data arranged according to an ordering rule |
| Search Interval | Current range of possible candidates |
| Predicate | Boolean condition used to evaluate candidates |

# 🗁 Searching Algorithm Categories

Searching algorithms can be classified according to their techniques.

**Sequential Searching**

Examines elements one by one until a match is found or the collection is exhausted.

Example:

* Linear Search.

**Interval-Based Searching**

Repeatedly reduces the search interval using information about the ordering of elements.

Examples:

* Binary Search.
* Interpolation Search.

**Boundary and Predicate Searching**

Searches for the first or last position satisfying a particular condition.

Examples:

* Lower Bound.
* Upper Bound.
* Binary Search on Answer.

**Pointer-Based Searching**

Uses multiple indexes or pointers to examine relationships between elements.

Examples:

* Two-Pointer Search.
* Pair Sum in a Sorted Array.

**Structure-Based Searching**

Uses properties of specialized data structures.

Examples:

* Hash Table Lookup.
* Binary Search Tree Lookup.
* Trie Search.
* Graph Search.

# 🗁 Searching Algorithm Overview

```mermaid
flowchart TD
    A["Searching Algorithms"] --> B["Sequential Search"]
    A --> C["Interval-Based Search"]
    A --> D["Predicate and Boundary Search"]
    A --> E["Pointer-Based Search"]
    A --> F["Structure-Based Search"]

    B --> G["Linear Search"]
    C --> H["Binary Search"]
    C --> I["Interpolation Search"]
    D --> J["Search on Answer"]
    E --> K["Two-Pointer Search"]
    F --> L["Hash Table Lookup"]
    F --> M["Tree and Graph Search"]
    F --> N["Trie Search"]
```

# 🗁 Searching and Data Organization

The structure and organization of data influence which searching algorithm is appropriate.

| Data Organization | Suitable Searching Technique |
|---|---|
| Unsorted array | Linear Search |
| Sorted array | Binary Search |
| Uniformly distributed sorted array | Interpolation Search |
| Sorted array with pair relationships | Two-Pointer Search |
| Hash table | Hash-based lookup |
| Binary Search Tree | Tree traversal |
| Trie | Prefix-based traversal |
| Graph | BFS or DFS |

A searching algorithm should be selected according to the properties of the data rather than simply choosing the algorithm with the lowest theoretical complexity.

# 🗁 Searching Complexity Overview

| Algorithm | Best Time | Average Time | Worst Time | Auxiliary Space |
|---|---:|---:|---:|---:|
| Linear Search | \(O(1)\) | \(O(n)\) | \(O(n)\) | \(O(1)\) |
| Binary Search | \(O(1)\) | \(O(\log n)\) | \(O(\log n)\) | \(O(1)\) iterative |
| Interpolation Search | \(O(1)\) | Expected \(O(\log\log n)\) under uniform distribution | \(O(n)\) | \(O(1)\) |
| Two-Pointer Search | Often \(O(n)\) | Problem-dependent | \(O(n)\) | Usually \(O(1)\) |
| Search on Answer | Problem-dependent | Problem-dependent | Problem-dependent | Problem-dependent |

These complexities describe common implementations and assumptions. Searching performance can change significantly depending on data structure and input characteristics.

# 🗁 Linear Search

Linear Search examines elements sequentially until it finds the target or reaches the end of the collection.

It works with both sorted and unsorted data.

```typescript
function linearSearch(
  values: number[],
  target: number
): number {
  for (let i = 0; i < values.length; i++) {
    if (values[i] === target) {
      return i;
    }
  }

  return -1;
}

console.log(
  linearSearch([10, 20, 30, 40, 50], 30)
);

// 2
```

Complexity:

* Best: \(O(1)\)
* Average: \(O(n)\)
* Worst: \(O(n)\)
* Auxiliary space: \(O(1)\)

Linear Search is useful for small or unsorted collections.

# 🗁 Binary Search

Binary Search repeatedly divides a sorted search interval into two halves.

At each iteration, it compares the target with the middle element.

Depending on the comparison, it discards one half of the search interval.

```typescript
function binarySearch(
  values: number[],
  target: number
): number {
  let left = 0;
  let right = values.length - 1;

  while (left <= right) {
    const middle = left + Math.floor(
      (right - left) / 2
    );

    if (values[middle] === target) {
      return middle;
    }

    if (values[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}

console.log(
  binarySearch([10, 20, 30, 40, 50], 40)
);

// 3
```

Complexity:

* Best: \(O(1)\)
* Average: \(O(\log n)\)
* Worst: \(O(\log n)\)
* Auxiliary space: \(O(1)\) for the iterative implementation.

Binary Search requires sorted data and efficient random access to the middle element. Arrays are a natural fit.

# 🗁 Interpolation Search

Interpolation Search estimates the target position using the values at the lower and upper boundaries.

Unlike Binary Search, which always checks the middle, Interpolation Search estimates where the target is likely to occur.

Its position formula is:

\[
pos=low+
\left(
\frac{target-A[low]}
{A[high]-A[low]}
\right)
(high-low)
\]

It is most effective on sorted, approximately uniformly distributed numeric data.

Complexity:

* Best: \(O(1)\)
* Expected: \(O(\log\log n)\) under uniform distribution assumptions.
* Worst: \(O(n)\)
* Auxiliary space: \(O(1)\).

# 🗁 Search on Answer

Search on Answer is a problem-solving technique that applies Binary Search to a range of possible answers instead of directly searching an array.

It is useful when:

* The answer belongs to a monotonic search space.
* A candidate answer can be validated using a predicate.
* Smaller or larger candidate values consistently change feasibility in one direction.

For example, if a minimum capacity is required to complete a shipping task within a given number of days, feasibility can be checked for a candidate capacity.

The search finds the smallest capacity that satisfies the condition.

# 🗁 Two-Pointer Searching

Two-Pointer Search uses two indexes to examine elements from different positions.

For a sorted array, one pointer can start at the beginning and another at the end.

Example: find two numbers whose sum equals a target.

```typescript
function twoSumSorted(
  values: number[],
  target: number
): [number, number] | null {
  let left = 0;
  let right = values.length - 1;

  while (left < right) {
    const sum = values[left] + values[right];

    if (sum === target) {
      return [left, right];
    }

    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return null;
}

console.log(
  twoSumSorted([1, 2, 4, 6, 8, 9], 10)
);

// [1, 4]
```

Complexity:

* Time: \(O(n)\)
* Auxiliary space: \(O(1)\).

This approach requires sorted input for the particular pair-sum strategy shown.

# 🗁 Searching in Different Data Structures

Searching is not limited to arrays.

**Hash Tables**

Hash tables provide average-case \(O(1)\) lookup under suitable hashing and collision conditions.

**Binary Search Trees**

A balanced Binary Search Tree supports lookup in \(O(\log n)\) time.

An unbalanced tree can degrade to \(O(n)\).

**Tries**

Tries support prefix-based searching, with complexity related to the length of the search key.

**Graphs**

Breadth-First Search and Depth-First Search explore graph vertices and edges.

Their adjacency-list traversal complexity is:

\[
O(V+E)
\]

Where:

* \(V\) is the number of vertices.
* \(E\) is the number of edges.

# 🗁 Searching Best Practices

* Confirm whether the data is sorted before using Binary Search.
* Define the expected result when multiple elements match.
* Handle empty collections.
* Handle targets smaller than the minimum and larger than the maximum.
* Use safe midpoint calculations.
* Avoid unnecessary sorting when only a single search is required.
* Consider preprocessing when many queries will be performed.
* Use appropriate data structures for repeated lookup.
* Validate input assumptions.
* Analyze both time and space complexity.

# 🗁 Common Searching Mistakes

* Applying Binary Search to unsorted data.
* Updating the wrong search boundary.
* Using incorrect loop termination conditions.
* Causing infinite loops by failing to advance pointers.
* Ignoring duplicate values.
* Returning an arbitrary matching index when the first occurrence is required.
* Forgetting empty-array handling.
* Using Interpolation Search without considering data distribution.
* Applying Search on Answer without a monotonic predicate.
* Ignoring the cost of sorting or preprocessing.

# 🗁 Practice Problems

**Fundamentals**

* Implement Linear Search.
* Implement iterative Binary Search.
* Implement recursive Binary Search.
* Find the first occurrence of a target.
* Find the last occurrence of a target.
* Count occurrences of a target in a sorted array.
* Search in an empty array.

**Intermediate**

* Implement Interpolation Search.
* Find the insertion position of a target.
* Search in a rotated sorted array.
* Find a peak element.
* Find a pair with a target sum.
* Find the first element greater than or equal to a target.
* Find the smallest feasible answer using Binary Search.

**Advanced**

* Search in a two-dimensional sorted matrix.
* Find the median of two sorted arrays.
* Find the minimum capacity required for a scheduling problem.
* Search in an unbounded or conceptually infinite sorted array.
* Implement Binary Search over a custom monotonic predicate.
* Compare searching strategies across different data structures.

# 🗁 Section Roadmap

The Searching section follows this exact sequence:

| Order | File | Topic |
|---:|---|---|
| 1 | `README.md` | Searching overview |
| 2 | `01-searching-fundamentals.md` | Core searching concepts |
| 3 | `02-linear-search.md` | Sequential searching |
| 4 | `03-binary-search.md` | Divide-and-conquer searching |
| 5 | `04-interpolation-search.md` | Position estimation |
| 6 | `05-search-on-answer.md` | Binary Search on a solution space |
| 7 | `06-two-pointer-search.md` | Pointer-based searching |
| 8 | `07-searching-problems.md` | Practical searching problems |

# 🗁 Key Takeaways

* Searching locates values or records within a collection.
* Linear Search works with sorted and unsorted data.
* Binary Search efficiently searches sorted random-access collections.
* Interpolation Search estimates positions and benefits from uniform distributions.
* Search on Answer applies Binary Search to monotonic solution spaces.
* Two-Pointer Search efficiently solves many problems involving sorted arrays.
* Hash tables, trees, tries, and graphs provide specialized searching capabilities.
* Choosing the right algorithm depends on data organization, input constraints, and query requirements.
