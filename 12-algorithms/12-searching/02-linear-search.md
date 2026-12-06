# Linear Search

Linear Search is a simple searching algorithm that examines elements sequentially until it finds the target or reaches the end of the collection.

It is also known as Sequential Search because elements are checked one after another in their original order.

Linear Search does not require sorted data. It works with arrays, lists, and other iterable collections.

Consider the following array:

```typescript
const numbers = [15, 28, 42, 56, 73];
const target = 42;
```

Linear Search starts at the first element and compares each value with the target.

```mermaid
flowchart TD
    A["Start at index 0"] --> B["Compare current element with target"]
    B --> C{"Match found?"}
    C -->|Yes| D["Return current index"]
    C -->|No| E{"More elements?"}
    E -->|Yes| F["Move to next element"]
    F --> B
    E -->|No| G["Return -1"]
```

# 🗁 How Linear Search Works

The algorithm follows a straightforward process:

1. Start at the first element.
2. Compare the current element with the target.
3. If they match, return the current index.
4. Otherwise, move to the next element.
5. Repeat until a match is found or the collection ends.
6. Return a not-found result if no match exists.

Example:

```typescript
const numbers = [15, 28, 42, 56, 73];
const target = 42;
```

| Step | Index | Current Value | Comparison | Result |
|---:|---:|---:|---|---|
| 1 | 0 | 15 | 15 === 42 | No match |
| 2 | 1 | 28 | 28 === 42 | No match |
| 3 | 2 | 42 | 42 === 42 | Match found |

The algorithm returns index `2` and stops without examining the remaining elements.

# 🗁 Basic Linear Search Implementation

The following TypeScript implementation searches for a numeric target.

```typescript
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

const numbers = [15, 28, 42, 56, 73];

console.log(linearSearch(numbers, 42));
// 2

console.log(linearSearch(numbers, 100));
// -1
```

The function returns:

* The index of the first matching element.
* `-1` when the target does not exist.

Using `readonly number[]` allows the function to accept arrays that should not be modified.

# 🗁 Linear Search Using While Loop

Linear Search can also be implemented with a `while` loop.

```typescript
function linearSearchWhile(
  values: readonly number[],
  target: number
): number {
  let index = 0;

  while (index < values.length) {
    if (values[index] === target) {
      return index;
    }

    index++;
  }

  return -1;
}
```

Both implementations have the same asymptotic complexity.

The `for` loop is often convenient for array traversal, while the `while` loop makes the index progression explicit.

# 🗁 Searching for a Boolean Result

Sometimes the requirement is only to determine whether a target exists.

In that case, returning a Boolean is more appropriate than returning an index.

```typescript
function containsValue(
  values: readonly number[],
  target: number
): boolean {
  for (const value of values) {
    if (value === target) {
      return true;
    }
  }

  return false;
}

console.log(
  containsValue([10, 20, 30], 20)
);
// true

console.log(
  containsValue([10, 20, 30], 50)
);
// false
```

The function stops immediately after finding a match.

# 🗁 Finding the First Occurrence

A standard Linear Search returns the first occurrence because it examines elements from left to right and stops at the first match.

```typescript
function findFirstOccurrence(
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

console.log(
  findFirstOccurrence([5, 8, 5, 12, 5], 5)
);
// 0
```

This behavior is useful when duplicate values are present and the earliest matching position is required.

# 🗁 Finding the Last Occurrence

To find the last occurrence, traverse the collection from right to left.

```typescript
function findLastOccurrence(
  values: readonly number[],
  target: number
): number {
  for (let i = values.length - 1; i >= 0; i--) {
    if (values[i] === target) {
      return i;
    }
  }

  return -1;
}

console.log(
  findLastOccurrence([5, 8, 5, 12, 5], 5)
);
// 4
```

This implementation also has \(O(n)\) worst-case time complexity.

# 🗁 Counting Occurrences

Instead of stopping after the first match, Linear Search can examine every element and count matching values.

```typescript
function countOccurrences(
  values: readonly number[],
  target: number
): number {
  let count = 0;

  for (const value of values) {
    if (value === target) {
      count++;
    }
  }

  return count;
}

console.log(
  countOccurrences([5, 8, 5, 12, 5], 5)
);
// 3
```

Unlike a search that returns immediately, counting occurrences always examines the entire collection.

# 🗁 Returning All Matching Indexes

A variation of Linear Search can collect every index containing the target.

```typescript
function findAllOccurrences(
  values: readonly number[],
  target: number
): number[] {
  const indexes: number[] = [];

  for (let i = 0; i < values.length; i++) {
    if (values[i] === target) {
      indexes.push(i);
    }
  }

  return indexes;
}

console.log(
  findAllOccurrences([5, 8, 5, 12, 5], 5)
);
// [0, 2, 4]
```

If there are \(k\) matching elements, the returned array requires \(O(k)\) additional space.

The traversal itself still takes \(O(n)\) time.

# 🗁 Generic Linear Search

TypeScript generics allow Linear Search to work with different data types.

```typescript
function linearSearchGeneric<T>(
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

Example with strings:

```typescript
const names = [
  "Amina",
  "Rahim",
  "Karim",
  "Nadia"
];

console.log(
  linearSearchGeneric(names, "Karim")
);
// 2
```

Example with custom object comparison:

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

const index = linearSearchGeneric(
  users,
  { id: 2, name: "Unknown" },
  (user, target) => user.id === target.id
);

console.log(index);
// 1
```

Objects are compared using the supplied equality function rather than reference identity.

# 🗁 Linear Search with a Predicate

A predicate-based search looks for the first element satisfying a condition.

This is more flexible than searching for a specific value.

```typescript
function findFirst<T>(
  values: readonly T[],
  predicate: (value: T, index: number) => boolean
): T | undefined {
  for (let i = 0; i < values.length; i++) {
    if (predicate(values[i], i)) {
      return values[i];
    }
  }

  return undefined;
}
```

Example:

```typescript
const numbers = [3, 7, 12, 18, 25];

const result = findFirst(
  numbers,
  (value) => value > 10
);

console.log(result);
// 12
```

This pattern is useful for searching records, filtering application data, and implementing custom conditions.

# 🗁 Linear Search on Objects

Consider a collection of products.

```typescript
type Product = {
  id: number;
  name: string;
  price: number;
};

const products: Product[] = [
  { id: 101, name: "Keyboard", price: 1200 },
  { id: 102, name: "Mouse", price: 600 },
  { id: 103, name: "Monitor", price: 15000 }
];
```

Search by product ID:

```typescript
function findProductById(
  products: readonly Product[],
  id: number
): Product | undefined {
  for (const product of products) {
    if (product.id === id) {
      return product;
    }
  }

  return undefined;
}

const product = findProductById(products, 102);

console.log(product);
// { id: 102, name: "Mouse", price: 600 }
```

The algorithm returns the matching product rather than its index.

This approach is useful for small in-memory collections and simple application-level lookups.

# 🗁 Linear Search on a Linked List

Linear Search also works with linked lists.

Unlike arrays, linked lists do not provide direct access to an arbitrary index. Elements must be visited through their links.

```typescript
type ListNode<T> = {
  value: T;
  next: ListNode<T> | null;
};

function searchLinkedList<T>(
  head: ListNode<T> | null,
  target: T
): ListNode<T> | null {
  let current = head;

  while (current !== null) {
    if (current.value === target) {
      return current;
    }

    current = current.next;
  }

  return null;
}
```

The algorithm follows each node until it finds the target or reaches the end.

Complexity:

* Time: \(O(n)\)
* Auxiliary space: \(O(1)\)

Returning the node itself can be more useful than returning an index because linked-list nodes are accessed through references.

# 🗁 Linear Search Complexity Analysis

Let \(n\) represent the number of elements.

**Best Case**

The target is at the first position.

Only one comparison is required.

$$
T(n)=O(1)
$$

**Worst Case**

The target is at the last position or does not exist.

All \(n\) elements must be examined.

$$
T(n)=O(n)
$$

**Average Case**

Assuming the target is present and equally likely to occur at any position, the expected number of comparisons is:

$$
\frac{1+2+\cdots+n}{n}
=

\frac{n+1}{2}
$$

Therefore:

$$
T(n)=O(n)
$$

If the target may be absent with probability \(p\), and its position is uniformly distributed when present, the expected comparison count is:

$$
E[C]=(1-p)\frac{n+1}{2}+pn
$$

For a fixed nonzero probability of absence, this remains \(O(n)\).

**Space Complexity**

The basic iterative implementation uses a constant number of variables.

$$
S(n)=O(1)
$$

For an implementation that collects all matching indexes, auxiliary space becomes \(O(k)\), where \(k\) is the number of matches.

# 🗁 Complexity Summary

| Operation | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Find any/first occurrence | Best \(O(1)\), worst \(O(n)\) | \(O(1)\) |
| Find last occurrence | Best \(O(1)\), worst \(O(n)\) | \(O(1)\) |
| Check existence | Best \(O(1)\), worst \(O(n)\) | \(O(1)\) |
| Count occurrences | \(O(n)\) | \(O(1)\) |
| Find all indexes | \(O(n)\) | \(O(k)\) |
| Predicate-based first match | Best \(O(1)\), worst \(O(n)\) | \(O(1)\) |

# 🗁 Linear Search vs Binary Search

| Characteristic | Linear Search | Binary Search |
|---|---|---|
| Data requirement | Sorted or unsorted | Sorted |
| Search strategy | Sequential comparison | Repeated interval reduction |
| Best time | \(O(1)\) | \(O(1)\) |
| Average time | \(O(n)\) | \(O(\log n)\) |
| Worst time | \(O(n)\) | \(O(\log n)\) |
| Iterative space | \(O(1)\) | \(O(1)\) |
| Random access required | No | Yes, for efficient array implementation |
| Implementation | Simple | Requires careful boundary handling |

Binary Search is generally more efficient for large sorted arrays, but Linear Search remains useful when data is unsorted, small, or sequentially accessible.

# 🗁 Advantages of Linear Search

* Simple to understand and implement.
* Works with sorted and unsorted collections.
* Does not require preprocessing.
* Works with arrays, linked lists, and iterable data.
* Supports custom comparison and predicate functions.
* Requires constant auxiliary space in its basic iterative form.
* Can stop early when a match is found.

# 🗁 Limitations of Linear Search

* Worst-case execution time grows linearly with collection size.
* Large collections may require many comparisons.
* Repeated searches can become expensive.
* It cannot exploit sorted ordering to eliminate candidates.
* It is less efficient than specialized lookup structures for frequent searches.

# 🗁 When to Use Linear Search

Linear Search is appropriate when:

* The collection is small.
* The data is unsorted.
* Sorting would cost more than searching.
* Only one or a few searches are required.
* The collection is a linked list.
* The search condition is custom or predicate-based.
* The implementation should remain simple.

For large collections with frequent exact-key lookups, consider using a hash table or an appropriate indexed data structure.

# 🗁 Common Implementation Mistakes

**Incorrect Loop Boundary**

Incorrect:

```typescript
for (let i = 0; i <= values.length; i++) {
  // May access beyond the final valid index.
}
```

Correct:

```typescript
for (let i = 0; i < values.length; i++) {
  // Visits valid indexes only.
}
```

**Forgetting the Not-Found Result**

A search function should define what happens when no match exists.

For an index-based API, `-1` is a common convention.

**Returning Too Early**

A function intended to count or collect all matches must not return immediately after finding the first one.

**Using Incorrect Object Equality**

Two objects with identical properties are not necessarily equal by reference.

Use a comparison function when searching by object properties.

**Ignoring Duplicate Requirements**

Finding any occurrence, the first occurrence, and the last occurrence are different search requirements.

# 🗁 Testing Linear Search

A useful test suite should include:

* Target at the beginning.
* Target in the middle.
* Target at the end.
* Target absent.
* Empty array.
* Single-element array.
* Duplicate values.
* Negative numbers.
* Object-based comparisons.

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
  linearSearch([10, 20, 30, 40], 10),
  0
);

assert.equal(
  linearSearch([10, 20, 30, 40], 30),
  2
);

assert.equal(
  linearSearch([10, 20, 30, 40], 40),
  3
);

assert.equal(
  linearSearch([10, 20, 30, 40], 50),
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

assert.equal(
  linearSearch([-10, -5, 0, 5], -5),
  1
);

console.log("All Linear Search tests passed.");
```

# 🗁 Key Takeaways

* Linear Search examines elements sequentially.
* It works with sorted and unsorted data.
* The basic implementation returns the first matching index.
* It can be adapted to find the last occurrence, count matches, or collect all matching indexes.
* Generic and predicate-based implementations support reusable searching logic.
* Its best-case time complexity is \(O(1)\), while average and worst-case complexity are \(O(n)\) under common assumptions.
* The basic iterative implementation requires \(O(1)\) auxiliary space.
* It is especially useful for small collections, unsorted data, and sequential data structures.
