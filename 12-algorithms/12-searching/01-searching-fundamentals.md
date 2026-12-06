# Searching Fundamentals

Searching is the process of locating a specific value, element, or record within a collection of data.

A searching algorithm examines the available data and determines whether a target satisfies a defined search condition.

The result may be:

* The index of a matching element.
* The matching value itself.
* The first or last occurrence of a value.
* A collection of matching records.
* The insertion position for a missing value.
* A Boolean result indicating whether a match exists.

Searching is a fundamental operation in applications such as database systems, search engines, file systems, authentication systems, and information retrieval platforms.

# 🗁 Core Searching Concepts

Consider the following array:

```typescript
const values = [12, 25, 37, 48, 59, 63];

const target = 37;
```

The searching task is to locate `37` within the array.

The expected result depends on the search operation:

```typescript
const exists = values.includes(target);

const index = values.indexOf(target);

console.log(exists); // true
console.log(index);  // 2
```

These built-in operations demonstrate two common search results:

* Existence: whether the target is present.
* Position: where the target occurs.

A custom algorithm may implement either operation or provide more specialized behavior.

# 🗁 Search Space

The search space is the collection of possible candidates that an algorithm must examine.

For an array containing \(n\) elements:

\[
S=\{A[0],A[1],\ldots,A[n-1]\}
\]

Initially, the entire collection may be a candidate.

An algorithm progressively examines or eliminates candidates until it finds a result or determines that no valid candidate exists.

In Binary Search, the search space is an interval of indexes. In Search on Answer, it may be a numerical range of possible solutions.

# 🗁 Target and Search Key

The target is the value or condition being searched for.

For simple numeric searching:

```typescript
const target = 50;
```

For objects, searching often uses a particular property as the search key.

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};

const users: User[] = [
  { id: 1, name: "Amina", email: "amina@example.com" },
  { id: 2, name: "Rahim", email: "rahim@example.com" },
  { id: 3, name: "Karim", email: "karim@example.com" }
];

const targetId = 2;

const user = users.find(
  (item) => item.id === targetId
);

console.log(user);
```

The search key is `id`, not the entire object.

Choosing the correct key is important because it determines how records are compared.

# 🗁 Equality and Comparison

Searching algorithms depend on a comparison rule.

For primitive values, equality may be straightforward:

```typescript
const found = 25 === 25;
```

For objects, equality usually depends on selected properties or a custom comparison function.

```typescript
type Product = {
  id: number;
  name: string;
};

function matchesProduct(
  product: Product,
  targetId: number
): boolean {
  return product.id === targetId;
}
```

A comparison function can also define ordering:

```typescript
function compareNumbers(
  a: number,
  b: number
): number {
  return a - b;
}
```

A negative result means the first value is smaller, a positive result means it is larger, and zero means they are equivalent under this comparison.

For numeric values with extreme magnitudes, explicit relational comparisons avoid relying on subtraction:

```typescript
function compareSafely(
  a: number,
  b: number
): number {
  if (a < b) return -1;
  if (a > b) return 1;

  return 0;
}
```

# 🗁 Search Result Requirements

Before implementing a searching algorithm, define exactly what the result should represent.

Consider an array containing duplicate values:

```typescript
const values = [10, 20, 20, 20, 30, 40];
```

Searching for `20` can mean several different things.

| Search Requirement | Expected Result |
|---|---|
| Find any occurrence | An index containing `20` |
| Find first occurrence | Index `1` |
| Find last occurrence | Index `3` |
| Count occurrences | `3` |
| Check existence | `true` |
| Find insertion position | Index `1` for lower-bound insertion |

These requirements are different problems and may need different implementations.

# 🗁 Data Organization and Search Efficiency

The organization of data has a significant impact on search performance.

**Unsorted Data**

When data has no useful ordering, a general search may need to inspect every element.

Example:

```typescript
const values = [42, 8, 91, 17, 33];
```

Linear Search is suitable because there is no ordering information that can safely eliminate candidates.

**Sorted Data**

When data is sorted, algorithms can use ordering information to reduce the search space.

```typescript
const values = [8, 17, 33, 42, 91];
```

Binary Search can eliminate approximately half of the remaining candidates at each step.

**Indexed Data**

Some data structures maintain indexes or lookup mechanisms that make searching more efficient.

Examples include:

* Hash tables.
* Database indexes.
* Balanced search trees.
* Tries.

# 🗁 Search Algorithm Classification

Searching algorithms can be classified by how they examine candidates.

```mermaid
flowchart TD
    A["Searching Techniques"] --> B["Sequential"]
    A --> C["Divide and Conquer"]
    A --> D["Estimation-Based"]
    A --> E["Predicate-Based"]
    A --> F["Pointer-Based"]
    A --> G["Data-Structure-Based"]

    B --> B1["Linear Search"]
    C --> C1["Binary Search"]
    D --> D1["Interpolation Search"]
    E --> E1["Search on Answer"]
    F --> F1["Two-Pointer Search"]
    G --> G1["Hash Lookup"]
    G --> G2["Tree Search"]
    G --> G3["Trie Search"]
```

# 🗁 Preconditions and Constraints

A precondition is a requirement that must be satisfied before an algorithm can operate correctly.

Different searching algorithms have different preconditions.

| Algorithm | Important Preconditions |
|---|---|
| Linear Search | No ordering requirement |
| Binary Search | Sorted data and efficient random access |
| Interpolation Search | Sorted numeric data; distribution affects performance |
| Search on Answer | Monotonic feasibility predicate |
| Two-Pointer Pair Search | Usually sorted input for the inward-moving strategy |
| Hash Lookup | Consistent hashing and equality semantics |

Ignoring preconditions can produce incorrect results even when the implementation appears logically valid.

# 🗁 Search Space Reduction

Many efficient searching algorithms work by eliminating candidates.

Suppose a sorted array contains:

```typescript
const values = [5, 10, 15, 20, 25, 30, 35, 40];
```

To find `30`, Binary Search can reduce the search space:

```mermaid
flowchart TD
    A["Initial: 5 10 15 20 25 30 35 40"] --> B["Check middle: 20"]
    B --> C["Target 30 is greater"]
    C --> D["Discard lower half"]
    D --> E["Search: 25 30 35 40"]
    E --> F["Check middle: 30"]
    F --> G["Target found"]
```

The algorithm does not need to inspect every element because the sorted order provides information about which candidates can be discarded.

# 🗁 Search Complexity

Searching complexity measures the computational resources required to locate a target.

The most important measures are:

* Time complexity.
* Auxiliary space complexity.
* Number of comparisons.
* Number of data accesses.

For a collection containing \(n\) elements, common searching complexities include:

| Complexity | Interpretation | Example |
|---|---|---|
| \(O(1)\) | Constant-time lookup | Typical hash table lookup |
| \(O(\log n)\) | Logarithmic search | Binary Search |
| \(O(n)\) | Linear search | Linear Search |
| \(O(n\log n)\) | Often sorting followed by additional processing | Sorting plus repeated searching, depending on workload |

A critical distinction is that sorting data before searching has a cost.

For example:

* One Linear Search: \(O(n)\).
* Sorting followed by one Binary Search: typically \(O(n\log n)\) overall.
* Sorting once and performing \(q\) Binary Searches: typically \(O(n\log n+q\log n)\).

The second strategy can become worthwhile when many queries use the same data.

# 🗁 Searching with TypeScript

A reusable linear search function can support different data types through generics.

```typescript
function findIndex<T>(
  values: readonly T[],
  target: T,
  equals: (value: T, target: T) => boolean =
    (value, target) => value === target
): number {
  for (let i = 0; i < values.length; i++) {
    if (equals(values[i], target)) {
      return i;
    }
  }

  return -1;
}
```

Example with primitive values:

```typescript
const numbers = [10, 20, 30, 40];

console.log(findIndex(numbers, 30));

// 2
```

Example with objects:

```typescript
type User = {
  id: number;
  name: string;
};

const users: User[] = [
  { id: 1, name: "Amina" },
  { id: 2, name: "Rahim" },
  { id: 3, name: "Karim" }
];

const index = findIndex(
  users,
  { id: 2, name: "Unknown" },
  (user, target) => user.id === target.id
);

console.log(index);

// 1
```

The equality callback allows the caller to define what constitutes a match.

# 🗁 Choosing a Searching Algorithm

Algorithm selection should consider the data structure, input constraints, and number of queries.

| Situation | Recommended Approach |
|---|---|
| Small unsorted collection | Linear Search |
| Large sorted array | Binary Search |
| Sorted and uniformly distributed numeric data | Interpolation Search |
| Find a pair in a sorted array | Two-Pointer Search |
| Repeated exact-key lookups | Hash Table |
| Ordered dynamic data | Balanced Search Tree |
| Prefix lookup | Trie |
| Find a minimum or maximum feasible value | Search on Answer |
| Explore connected graph vertices | BFS or DFS |

There is no universally optimal searching algorithm. The correct choice depends on the requirements and assumptions of the problem.

# 🗁 Common Edge Cases

A reliable searching implementation should account for:

**Empty Collection**

```typescript
const values: number[] = [];
```

The target cannot be found.

**Single Element**

```typescript
const values = [42];
```

The search should correctly handle both a matching and non-matching target.

**Duplicate Values**

```typescript
const values = [5, 5, 5, 5];
```

Determine whether any, first, or last occurrence is required.

**Target Outside the Range**

```typescript
const values = [10, 20, 30];

const target = 100;
```

The search should return the appropriate not-found result.

**Negative Values**

```typescript
const values = [-20, -10, 0, 10, 20];
```

Comparison logic must work correctly with negative numbers.

**Special Numeric Values**

JavaScript and TypeScript use IEEE 754 numbers. `NaN` is not equal to itself under strict equality, and infinities require deliberate handling in numerical algorithms.

When a searching algorithm assumes finite numeric values, validate that assumption.

# 🗁 Testing Searching Algorithms

A useful test suite should cover ordinary cases and boundary conditions.

```typescript
import assert from "node:assert/strict";

function linearSearch(
  values: readonly number[],
  target: number
): number {
  for (let i = 0; i < values.length; i++) {
    if (values[i] === target) {
      return i;
    }
  }

  return -1;
}

assert.equal(
  linearSearch([10, 20, 30], 20),
  1
);

assert.equal(
  linearSearch([10, 20, 30], 40),
  -1
);

assert.equal(
  linearSearch([], 10),
  -1
);

assert.equal(
  linearSearch([42], 42),
  0
);

assert.equal(
  linearSearch([5, 5, 5], 5),
  0
);

console.log("All searching tests passed.");
```

For algorithms that can return any matching index, tests should verify that the returned index is valid and points to the target rather than assuming a particular duplicate occurrence.

# 🗁 Common Mistakes

* Choosing an algorithm without checking its preconditions.
* Confusing the target value with its index.
* Ignoring duplicate values.
* Assuming all searching algorithms return the first occurrence.
* Forgetting empty collection handling.
* Ignoring the cost of preprocessing.
* Using object reference equality when property-based equality is required.
* Applying Binary Search to linked lists without accounting for inefficient random access.
* Assuming average-case complexity guarantees worst-case performance.
* Failing to test boundary conditions.

# 🗁 Practical Exercises

**Beginner**

* Search for a number in an unsorted array.
* Return a Boolean indicating whether a value exists.
* Find the first matching string.
* Search for an object by its identifier.
* Handle empty and single-element arrays.

**Intermediate**

* Find the first and last occurrences of a duplicate value.
* Count the occurrences of a target.
* Return the insertion position in sorted data.
* Compare Linear Search and Binary Search.
* Implement a generic search function with a custom comparator.

**Advanced**

* Design a search API for reusable application data.
* Choose between sorting and hash-based preprocessing for repeated queries.
* Implement a monotonic predicate search.
* Analyze the impact of data structure selection on lookup complexity.
* Design tests for searching algorithms with duplicate and boundary values.

# 🗁 Key Takeaways

* Searching locates values or records by applying a comparison or predicate.
* The search space represents all possible candidates.
* Search requirements must specify whether any, first, last, or all matches are needed.
* Data organization strongly influences searching efficiency.
* Algorithms have preconditions that must be satisfied for correctness.
* Search complexity should include preprocessing costs when applicable.
* Edge cases and comparison semantics are essential for reliable implementations.
* Selecting a searching algorithm requires balancing performance, data organization, and workload characteristics.
