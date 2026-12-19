# Arrays

Arrays are fundamental data structures used to store and manage collections of elements in a sequential arrangement.

They provide indexed access to elements, efficient iteration, and a foundation for many algorithms and more advanced data structures.

Arrays are widely used in software development, including data processing, searching, sorting, caching, mathematical computation, and application state management.

This section explores array fundamentals, memory organization, traversal, insertion, deletion, common array techniques, and practical problem-solving patterns using TypeScript.

# 🗁 What Is an Array?

An array is a data structure that stores an ordered collection of elements.

Each element occupies a position identified by an index.

In TypeScript, arrays are commonly created using square brackets:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

const names: string[] = ["Alice", "Bob", "Charlie"];

const scores: Array<number> = [85, 90, 95];
```

Array indexing starts at zero.

For example:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

console.log(numbers[0]); // 10
console.log(numbers[2]); // 30
console.log(numbers[4]); // 50
```

The first element has index `0`, and the last element has index `n - 1`.

# 🗁 Why Arrays Are Important

Arrays are among the most frequently used data structures because they provide:

* Ordered storage of elements.
* Direct access through indexes.
* Efficient sequential traversal.
* Convenient collection manipulation.
* A foundation for sorting and searching algorithms.
* A building block for stacks, queues, heaps, and other structures.
* Compatibility with many programming-language APIs.

Understanding arrays is essential before studying more advanced data structures and algorithms.

# 🗁 Array Structure

An array logically organizes elements in a sequence.

```mermaid
flowchart LR
    A["Array"] --> B["Index 0"]
    A --> C["Index 1"]
    A --> D["Index 2"]
    A --> E["Index 3"]
    A --> F["Index 4"]
    B --> G["10"]
    C --> H["20"]
    D --> I["30"]
    E --> J["40"]
    F --> K["50"]
```

A more compact representation:

```text
Index:    0    1    2    3    4
        +----+----+----+----+----+
Array:  | 10 | 20 | 30 | 40 | 50 |
        +----+----+----+----+----+
```

The index identifies the position of an element, while the stored value represents the data at that position.

# 🗁 Arrays in TypeScript

TypeScript supports several ways to declare arrays.

**Array type syntax**

```typescript
const numbers: number[] = [1, 2, 3, 4, 5];
```

**Generic array syntax**

```typescript
const numbers: Array<number> = [1, 2, 3, 4, 5];
```

Both declarations describe arrays containing numbers.

**Mixed-type arrays**

```typescript
const values: (string | number)[] = [
  "Alice",
  25,
  "Bob",
  30
];
```

**Read-only arrays**

```typescript
const coordinates: readonly number[] = [10, 20, 30];
```

A read-only array prevents modification through that reference.

```typescript
// TypeScript error:
coordinates.push(40);
```

The `readonly` modifier provides compile-time protection. It does not automatically freeze the underlying JavaScript array at runtime.

# 🗁 Array Length

The `length` property returns the number of elements in an array.

```typescript
const numbers: number[] = [10, 20, 30, 40];

console.log(numbers.length); // 4
```

The last valid index of a nonempty array is:

$$
\text{lastIndex} = n - 1
$$

Where \(n\) represents the array length.

An empty array has a length of zero and no valid element indexes.

```typescript
const items: number[] = [];

console.log(items.length); // 0
```

# 🗁 Common Array Operations

Arrays support several fundamental operations.

| Operation | TypeScript example | Typical complexity |
|---|---|---|
| Access by index | `items[2]` | \(O(1)\) |
| Update by index | `items[2] = 50` | \(O(1)\) |
| Traverse | `for...of` | \(O(n)\) |
| Search by value | `items.indexOf(20)` | \(O(n)\) |
| Append | `items.push(60)` | Amortized \(O(1)\) |
| Remove last | `items.pop()` | \(O(1)\) |
| Insert at beginning | `items.unshift(5)` | \(O(n)\) |
| Remove first | `items.shift()` | \(O(n)\) |
| Copy using `slice()` | `items.slice()` | \(O(n)\) |

These are typical complexity characteristics for ordinary dense arrays. Specific runtime behavior can vary.

# 🗁 Array Memory Organization

In a conventional array model, elements occupy consecutive memory locations.

This organization makes indexed access efficient because the location of an element can be calculated directly.

For an array with a base address \(B\), element size \(S\), and index \(i\), the conceptual address is:

$$
\text{Address}(i) = B + (i \times S)
$$

This is a simplified model commonly used to explain array indexing.

JavaScript arrays are more complex than fixed-size arrays in lower-level languages. They are dynamic objects, and JavaScript engines may use different internal representations depending on array contents and runtime optimizations.

# 🗁 Static and Dynamic Arrays

Arrays can be classified according to how their storage capacity is managed.

**Static arrays**

* Have a fixed capacity.
* Cannot grow beyond their allocated storage without creating a new structure.
* Common in lower-level programming environments.

**Dynamic arrays**

* Can grow or shrink as elements are added or removed.
* May allocate additional capacity internally.
* Often use resizing strategies to reduce repeated allocation costs.

JavaScript and TypeScript arrays behave as dynamic arrays from the developer's perspective.

The next topic explores static and dynamic arrays in greater detail.

# 🗁 Array Traversal

Traversal means visiting array elements systematically.

A basic `for` loop:

```typescript
const numbers: number[] = [10, 20, 30, 40];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
```

A `for...of` loop:

```typescript
for (const number of numbers) {
  console.log(number);
}
```

Using `forEach()`:

```typescript
numbers.forEach((number, index) => {
  console.log(index, number);
});
```

Each complete traversal requires linear time:

$$
T(n) \in \Theta(n)
$$

# 🗁 Array Manipulation

Arrays support insertion, deletion, and updating operations.

```typescript
const numbers: number[] = [10, 20, 30];

// Append an element
numbers.push(40);

// Update an element
numbers[1] = 25;

// Remove the last element
numbers.pop();

console.log(numbers); // [10, 25, 30]
```

Some operations require shifting elements to maintain their order.

For example, inserting an element at the beginning may require moving existing elements to new positions.

# 🗁 Common Array Algorithms

Arrays are frequently used to implement fundamental algorithms.

**Finding the maximum value**

```typescript
function findMaximum(items: number[]): number {
  if (items.length === 0) {
    throw new Error("Array must not be empty");
  }

  let maximum = items[0];

  for (const item of items) {
    if (item > maximum) {
      maximum = item;
    }
  }

  return maximum;
}
```

Time complexity:

$$
T(n) \in \Theta(n)
$$

Auxiliary space complexity:

$$
S(n) \in \Theta(1)
$$

**Reversing an array in place**

```typescript
function reverseArray(items: number[]): void {
  let left = 0;
  let right = items.length - 1;

  while (left < right) {
    [items[left], items[right]] = [
      items[right],
      items[left]
    ];

    left++;
    right--;
  }
}
```

Time complexity:

$$
T(n) \in \Theta(n)
$$

Auxiliary space complexity:

$$
S(n) \in \Theta(1)
$$

**Finding an element**

```typescript
function containsValue(
  items: number[],
  target: number
): boolean {
  for (const item of items) {
    if (item === target) {
      return true;
    }
  }

  return false;
}
```

Worst-case time complexity:

$$
T(n) \in \Theta(n)
$$

# 🗁 Common Array Techniques

Several problem-solving techniques are particularly useful for array-based problems.

**Two pointers**

Uses two indexes to examine or manipulate different positions in an array.

Typical applications:

* Finding pairs in sorted arrays.
* Reversing arrays.
* Removing duplicates.
* Partitioning elements.

**Sliding window**

Maintains a moving range of elements to avoid repeatedly processing overlapping portions of an array.

Typical applications:

* Maximum sum of a fixed-size subarray.
* Longest substring or subarray satisfying a condition.
* Counting elements within a range.

**Prefix sum**

Precomputes cumulative sums to answer range-sum queries efficiently.

Typical applications:

* Range-sum calculations.
* Subarray-sum problems.
* Cumulative frequency analysis.

These techniques are covered in dedicated files later in this section.

# 🗁 Common Array Problems

Important array problems include:

* Find the minimum and maximum values.
* Reverse an array.
* Find duplicate elements.
* Remove duplicates from a sorted array.
* Find the missing number.
* Move zeroes to the end.
* Rotate an array.
* Find a pair with a target sum.
* Find the maximum subarray sum.
* Merge two sorted arrays.
* Find the majority element.
* Calculate prefix sums.

These problems develop the skills needed to understand array manipulation and algorithmic patterns.

# 🗁 Array Complexity Summary

| Operation | Typical time complexity |
|---|---|
| Access by index | \(O(1)\) |
| Update by index | \(O(1)\) |
| Traverse all elements | \(O(n)\) |
| Linear search | \(O(n)\) |
| Append | Amortized \(O(1)\) |
| Remove last element | \(O(1)\) |
| Insert at beginning | \(O(n)\) |
| Delete from beginning | \(O(n)\) |
| Copy entire array | \(O(n)\) |

The exact cost of an operation depends on its position, the array implementation, and whether additional allocation or resizing is required.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain array structure and indexing.
* Understand static and dynamic array concepts.
* Traverse arrays using different techniques.
* Insert, delete, and update elements.
* Analyze the time and space complexity of array operations.
* Apply two-pointer techniques.
* Solve problems using sliding windows.
* Calculate prefix sums.
* Implement common array algorithms in TypeScript.
* Recognize when arrays are appropriate for a particular problem.

# 🗁 Section Roadmap

The Arrays section follows this learning sequence:

```mermaid
flowchart TD
    A["Arrays"] --> B["Array Fundamentals"]
    B --> C["Static and Dynamic Arrays"]
    C --> D["Array Traversal"]
    D --> E["Insertion and Deletion"]
    E --> F["Two Pointers"]
    F --> G["Sliding Window"]
    G --> H["Prefix Sum"]
    H --> I["Array Problems"]
```

# 🗁 Key Takeaways

* Arrays store ordered collections of elements.
* Array indexing typically starts at zero.
* Direct indexed access is generally constant time.
* Traversing an entire array requires linear time.
* Insertion and deletion near the beginning or middle can require shifting elements.
* Dynamic arrays can resize their internal storage.
* Arrays are foundational to searching, sorting, and many algorithmic techniques.
* Two pointers, sliding windows, and prefix sums are important array problem-solving patterns.
