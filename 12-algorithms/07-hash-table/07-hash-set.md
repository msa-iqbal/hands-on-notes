# Hash Set

A **Hash Set** is a data structure that stores a collection of unique values and uses hashing to support efficient insertion, deletion, and membership checking.

Unlike a hash map, which stores key-value pairs, a hash set stores values directly. Each value acts as its own key.

Hash sets are particularly useful when an application needs to track which elements exist without maintaining associated values.

Common use cases include duplicate detection, uniqueness validation, membership testing, and mathematical set operations.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What a hash set is.
* How uniqueness is enforced.
* How hash sets work internally.
* Hash set operations.
* Hash set versus hash map.
* JavaScript `Set`.
* Value equality and object identity.
* Set operations and algorithms.
* Hash set implementation in TypeScript.
* Complexity analysis and practical applications.

# 🗁 What Is a Hash Set?

A hash set stores unique values.

For example:

```typescript
const numbers = new Set<number>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(20);

console.log(numbers);
// Set(3) { 10, 20, 30 }
```

The value `20` is inserted twice, but the set stores it only once.

A hash set does not maintain duplicate entries.

### 🖆 Hash Set Structure

```mermaid
flowchart TD
    A["Hash Set"] --> B["Value: 10"]
    A --> C["Value: 20"]
    A --> D["Value: 30"]
    A --> E["Unique Values Only"]
```

### 🖆 Key Characteristics

* Stores unique elements.
* Does not associate separate values with keys.
* Supports efficient membership checking.
* Uses hashing in typical implementations.
* Handles collisions internally.
* May resize as elements are added.
* Does not provide direct positional indexing.

# 🗁 How a Hash Set Works

A hash set commonly uses a hash table internally.

When a value is added, the implementation calculates a hash and determines a candidate bucket or slot.

It then checks whether an equal value already exists.

* If the value exists, the set remains unchanged.
* If the value does not exist, the implementation inserts it.

### 🖆 Insertion Workflow

```mermaid
flowchart TD
    A["Receive Value"] --> B["Calculate Hash"]
    B --> C["Find Candidate Bucket or Slot"]
    C --> D{"Equal Value Exists?"}
    D -->|Yes| E["Do Not Insert Duplicate"]
    D -->|No| F["Insert Value"]
    E --> G["Complete"]
    F --> G
```

### 🖆 Example

Suppose a set receives the following values:

```text
10, 20, 30, 20, 40, 10
```

The resulting set is:

```text
10, 20, 30, 40
```

Only unique values are retained.

A hash collision does not mean two values are equal. The implementation must still compare candidate values according to its equality rules.

# 🗁 Hash Set Operations

A hash set provides several fundamental operations.

### 🖆 Add

The `add()` operation inserts a value if it does not already exist.

```typescript
const users = new Set<string>();

users.add("Alice");
users.add("Bob");
users.add("Charlie");

users.add("Alice");

console.log(users.size);
// 3
```

In JavaScript, `add()` returns the set itself, allowing method chaining.

```typescript
const languages = new Set<string>();

languages
  .add("TypeScript")
  .add("JavaScript")
  .add("Python");
```

### 🖆 Has

The `has()` operation checks whether a value exists.

```typescript
const numbers = new Set([10, 20, 30]);

console.log(numbers.has(20));
// true

console.log(numbers.has(50));
// false
```

This is generally more efficient than searching an array with `includes()` when many membership checks are required.

### 🖆 Delete

The `delete()` operation removes a value.

```typescript
const colors = new Set([
  "red",
  "green",
  "blue"
]);

colors.delete("green");

console.log(colors.has("green"));
// false
```

The method returns `true` if the value existed and was removed.

### 🖆 Size

The `size` property returns the number of unique elements.

```typescript
const tags = new Set([
  "frontend",
  "backend",
  "database"
]);

console.log(tags.size);
// 3
```

### 🖆 Clear

The `clear()` operation removes every element.

```typescript
const items = new Set([1, 2, 3]);

items.clear();

console.log(items.size);
// 0
```

### 🖆 Iteration

JavaScript `Set` preserves insertion order during iteration.

**Using `for...of`:**

```typescript
const fruits = new Set([
  "apple",
  "banana",
  "orange"
]);

for (const fruit of fruits) {
  console.log(fruit);
}
```

**Using `forEach()`:**

```typescript
fruits.forEach((fruit) => {
  console.log(fruit);
});
```

**Using `values()`:**

```typescript
for (const value of fruits.values()) {
  console.log(value);
}
```

**Using `keys()`:**

```typescript
for (const value of fruits.keys()) {
  console.log(value);
}
```

For JavaScript `Set`, `keys()` and `values()` return iterators over the same values.

**Converting to an array:**

```typescript
const fruitArray = [...fruits];

console.log(fruitArray);
// ["apple", "banana", "orange"]
```

# 🗁 Hash Set vs Hash Map

Hash sets and hash maps are closely related data structures.

A hash set stores unique values, while a hash map stores unique keys associated with values.

| Feature | Hash Set | Hash Map |
|---|---|---|
| Stored Data | Unique values | Key-value pairs |
| Uniqueness | Values | Keys |
| Lookup | By value | By key |
| Duplicate Handling | Duplicate values ignored | Existing key updated |
| Primary Use | Membership checking | Key-value retrieval |
| Typical Implementation | Hash table | Hash table |

### 🖆 Example

Hash set:

```typescript
const roles = new Set<string>();

roles.add("admin");
roles.add("editor");
roles.add("viewer");
```

Hash map:

```typescript
const permissions = new Map<string, string[]>();

permissions.set("admin", [
  "read",
  "write",
  "delete"
]);

permissions.set("editor", [
  "read",
  "write"
]);
```

Use a hash set when only existence and uniqueness matter.

Use a hash map when each key must be associated with additional information.

# 🗁 JavaScript Set

JavaScript provides a built-in `Set` collection for storing unique values.

It supports arbitrary JavaScript values, including primitives, objects, functions, and symbols.

### 🖆 Creating a Set

```typescript
const numbers = new Set<number>();

const names = new Set<string>([
  "Alice",
  "Bob",
  "Charlie"
]);
```

A set can be initialized from any iterable.

```typescript
const values = new Set([1, 2, 3, 3, 2, 1]);

console.log([...values]);
// [1, 2, 3]
```

### 🖆 Value Equality

JavaScript `Set` uses **SameValueZero** equality semantics.

Important consequences:

* `NaN` is considered equal to `NaN`.
* Positive zero and negative zero are treated as the same value.
* Objects are compared by reference identity.
* Functions are compared by reference identity.
* Primitive values are compared according to their value and type.

Example:

```typescript
const values = new Set<number>();

values.add(NaN);
values.add(NaN);

console.log(values.size);
// 1
```

Zero comparison:

```typescript
const numbers = new Set<number>();

numbers.add(0);
numbers.add(-0);

console.log(numbers.size);
// 1
```

Object identity:

```typescript
const first = { id: 1 };
const second = { id: 1 };

const users = new Set<object>();

users.add(first);
users.add(second);

console.log(users.size);
// 2

console.log(users.has(first));
// true

console.log(users.has({ id: 1 }));
// false
```

Although the objects have identical properties, they are different references.

### 🖆 Removing Duplicate Values

One of the most common uses of `Set` is removing duplicate primitive values.

```typescript
function removeDuplicates<T>(
  values: T[]
): T[] {
  return [...new Set(values)];
}

console.log(
  removeDuplicates([1, 2, 2, 3, 3, 4])
);

// [1, 2, 3, 4]
```

This function removes duplicates according to JavaScript `Set` equality semantics.

It does not remove structurally identical objects.

### 🖆 Checking Multiple Values

```typescript
const allowedRoles = new Set([
  "admin",
  "editor",
  "viewer"
]);

function hasAccess(role: string): boolean {
  return allowedRoles.has(role);
}

console.log(hasAccess("admin"));
// true

console.log(hasAccess("guest"));
// false
```

This is useful for authorization checks, validation, and filtering.

# 🗁 Set Operations

Mathematical set operations are useful for comparing and combining collections.

The fundamental operations include:

* Union.
* Intersection.
* Difference.
* Symmetric Difference.
* Subset.
* Superset.

### 🖆 Union

The union combines all unique elements from two sets.

\[
A \cup B
\]

Example:

```text
A = {1, 2, 3}
B = {3, 4, 5}

A ∪ B = {1, 2, 3, 4, 5}
```

TypeScript implementation:

```typescript
function union<T>(
  first: Set<T>,
  second: Set<T>
): Set<T> {
  return new Set([
    ...first,
    ...second
  ]);
}

const a = new Set([1, 2, 3]);
const b = new Set([3, 4, 5]);

console.log([...union(a, b)]);
// [1, 2, 3, 4, 5]
```

Time complexity: O(n + m) expected.

Space complexity: O(n + m).

### 🖆 Intersection

The intersection returns elements present in both sets.

\[
A \cap B
\]

Example:

```text
A = {1, 2, 3}
B = {3, 4, 5}

A ∩ B = {3}
```

TypeScript implementation:

```typescript
function intersection<T>(
  first: Set<T>,
  second: Set<T>
): Set<T> {
  const result = new Set<T>();

  const [smaller, larger] =
    first.size <= second.size
      ? [first, second]
      : [second, first];

  for (const value of smaller) {
    if (larger.has(value)) {
      result.add(value);
    }
  }

  return result;
}
```

Time complexity: O(min(n, m)) expected membership checks, assuming constant-time set operations.

Space complexity: O(min(n, m)) in the worst case.

### 🖆 Difference

The difference returns elements that exist in the first set but not in the second.

\[
A - B
\]

Example:

```text
A = {1, 2, 3}
B = {3, 4, 5}

A - B = {1, 2}
```

TypeScript implementation:

```typescript
function difference<T>(
  first: Set<T>,
  second: Set<T>
): Set<T> {
  const result = new Set<T>();

  for (const value of first) {
    if (!second.has(value)) {
      result.add(value);
    }
  }

  return result;
}
```

Time complexity: O(n) expected.

Space complexity: O(n).

### 🖆 Symmetric Difference

The symmetric difference returns elements that exist in exactly one of the two sets.

\[
A \triangle B
\]

Example:

```text
A = {1, 2, 3}
B = {3, 4, 5}

A △ B = {1, 2, 4, 5}
```

TypeScript implementation:

```typescript
function symmetricDifference<T>(
  first: Set<T>,
  second: Set<T>
): Set<T> {
  const result = new Set<T>();

  for (const value of first) {
    if (!second.has(value)) {
      result.add(value);
    }
  }

  for (const value of second) {
    if (!first.has(value)) {
      result.add(value);
    }
  }

  return result;
}
```

Time complexity: O(n + m) expected.

Space complexity: O(n + m).

### 🖆 Subset

A set A is a subset of B if every element in A also exists in B.

\[
A \subseteq B
\]

Example:

```text
A = {1, 2}
B = {1, 2, 3, 4}

A ⊆ B = true
```

TypeScript implementation:

```typescript
function isSubset<T>(
  first: Set<T>,
  second: Set<T>
): boolean {
  for (const value of first) {
    if (!second.has(value)) {
      return false;
    }
  }

  return true;
}
```

Time complexity: O(n) expected.

Space complexity: O(1) auxiliary space.

### 🖆 Superset

A set A is a superset of B if A contains every element of B.

\[
A \supseteq B
\]

Example:

```text
A = {1, 2, 3, 4}
B = {1, 2}

A ⊇ B = true
```

TypeScript implementation:

```typescript
function isSuperset<T>(
  first: Set<T>,
  second: Set<T>
): boolean {
  return isSubset(second, first);
}
```

Time complexity: O(m) expected.

Space complexity: O(1) auxiliary space.

### 🖆 Set Operations Visualization

```mermaid
flowchart TD
    A["Set A"] --> C["Set Operations"]
    B["Set B"] --> C
    C --> D["Union"]
    C --> E["Intersection"]
    C --> F["Difference"]
    C --> G["Symmetric Difference"]
    C --> H["Subset and Superset"]
```

# 🗁 Implementing a Hash Set from Scratch

A hash set can be implemented using a hash table.

The following implementation uses separate chaining with linked lists.

It supports:

* Generic values.
* Unique element storage.
* Insertion.
* Membership checking.
* Deletion.
* Automatic resizing.
* Size inspection.

### 🖆 Define the Node

```typescript
class SetNode<T> {
  constructor(
    public value: T,
    public next: SetNode<T> | null = null
  ) {}
}
```

### 🖆 Implement the Hash Set

```typescript
class CustomHashSet {
  private buckets: Array<SetNode<unknown> | null>;
  private count = 0;

  constructor(
    private capacity = 8,
    private readonly maxLoadFactor = 0.75
  ) {
    if (!Number.isSafeInteger(capacity) || capacity <= 0) {
      throw new Error("Capacity must be a positive safe integer");
    }

    if (
      !Number.isFinite(maxLoadFactor) ||
      maxLoadFactor <= 0
    ) {
      throw new Error("Load factor threshold must be positive");
    }

    this.buckets = Array.from(
      { length: capacity },
      () => null
    );
  }

  private hash(value: unknown): number {
    let input: string;

    if (typeof value === "string") {
      input = `string:${value}`;
    } else if (typeof value === "number") {
      input = `number:${value}`;
    } else if (typeof value === "boolean") {
      input = `boolean:${value}`;
    } else if (typeof value === "bigint") {
      input = `bigint:${value.toString()}`;
    } else if (typeof value === "symbol") {
      input = `symbol:${String(value.description)}`;
    } else if (value === null) {
      input = "null";
    } else {
      throw new Error(
        "This educational implementation supports primitive values only"
      );
    }

    let hash = 0;

    for (let i = 0; i < input.length; i++) {
      hash = (
        hash * 31 + input.charCodeAt(i)
      ) % this.capacity;
    }

    return hash;
  }

  private equals(
    first: unknown,
    second: unknown
  ): boolean {
    return first === second ||
      (
        typeof first === "number" &&
        typeof second === "number" &&
        Number.isNaN(first) &&
        Number.isNaN(second)
      );
  }

  private resize(): void {
    const oldBuckets = this.buckets;

    this.capacity *= 2;

    this.buckets = Array.from(
      { length: this.capacity },
      () => null
    );

    for (const head of oldBuckets) {
      let current = head;

      while (current !== null) {
        const index = this.hash(current.value);

        this.buckets[index] = new SetNode(
          current.value,
          this.buckets[index]
        );

        current = current.next;
      }
    }
  }

  add<T>(value: T): boolean {
    const index = this.hash(value);

    let current = this.buckets[index];

    while (current !== null) {
      if (this.equals(current.value, value)) {
        return false;
      }

      current = current.next;
    }

    this.buckets[index] = new SetNode(
      value,
      this.buckets[index]
    );

    this.count++;

    if (this.loadFactor > this.maxLoadFactor) {
      this.resize();
    }

    return true;
  }

  has(value: unknown): boolean {
    const index = this.hash(value);

    let current = this.buckets[index];

    while (current !== null) {
      if (this.equals(current.value, value)) {
        return true;
      }

      current = current.next;
    }

    return false;
  }

  delete(value: unknown): boolean {
    const index = this.hash(value);

    let current = this.buckets[index];
    let previous: SetNode<unknown> | null = null;

    while (current !== null) {
      if (this.equals(current.value, value)) {
        if (previous === null) {
          this.buckets[index] = current.next;
        } else {
          previous.next = current.next;
        }

        this.count--;
        return true;
      }

      previous = current;
      current = current.next;
    }

    return false;
  }

  get size(): number {
    return this.count;
  }

  get loadFactor(): number {
    return this.count / this.capacity;
  }

  clear(): void {
    this.buckets = Array.from(
      { length: this.capacity },
      () => null
    );

    this.count = 0;
  }
}
```

This educational implementation intentionally supports primitive values only. Its simplified hash function and equality logic are not a complete implementation of JavaScript `Set` semantics for every possible value.

### 🖆 Using the Custom Hash Set

```typescript
const numbers = new CustomHashSet();

numbers.add(10);
numbers.add(20);
numbers.add(30);

console.log(numbers.add(20));
// false

console.log(numbers.has(20));
// true

console.log(numbers.size);
// 3

numbers.delete(20);

console.log(numbers.has(20));
// false
```

# 🗁 Common Hash Set Patterns

Hash sets are useful in many algorithmic problems because they provide efficient membership checking.

### 🖆 Remove Duplicates

```typescript
function uniqueValues<T>(
  values: T[]
): T[] {
  return [...new Set(values)];
}

console.log(
  uniqueValues([1, 2, 2, 3, 4, 4, 5])
);

// [1, 2, 3, 4, 5]
```

Expected time complexity: O(n).

Space complexity: O(n).

### 🖆 Detect Duplicates

```typescript
function containsDuplicate(
  values: number[]
): boolean {
  const seen = new Set<number>();

  for (const value of values) {
    if (seen.has(value)) {
      return true;
    }

    seen.add(value);
  }

  return false;
}

console.log(
  containsDuplicate([1, 2, 3, 1])
);
// true
```

Expected time complexity: O(n).

Space complexity: O(n).

### 🖆 Find Common Elements

```typescript
function findCommonElements<T>(
  first: T[],
  second: T[]
): T[] {
  const lookup = new Set(first);
  const result = new Set<T>();

  for (const value of second) {
    if (lookup.has(value)) {
      result.add(value);
    }
  }

  return [...result];
}

console.log(
  findCommonElements(
    [1, 2, 3, 4],
    [3, 4, 5, 6]
  )
);

// [3, 4]
```

Expected time complexity: O(n + m).

Space complexity: O(n + k), where `k` is the number of distinct common values.

### 🖆 Longest Consecutive Sequence

The problem asks for the length of the longest sequence of consecutive integers in an unsorted array.

A hash set makes it possible to check whether neighboring values exist efficiently.

```typescript
function longestConsecutive(
  numbers: number[]
): number {
  const values = new Set(numbers);

  let longest = 0;

  for (const value of values) {
    if (values.has(value - 1)) {
      continue;
    }

    let current = value;
    let length = 1;

    while (values.has(current + 1)) {
      current++;
      length++;
    }

    longest = Math.max(longest, length);
  }

  return longest;
}

console.log(
  longestConsecutive([
    100,
    4,
    200,
    1,
    3,
    2
  ])
);

// 4
```

The longest consecutive sequence is:

```text
1 → 2 → 3 → 4
```

Expected time complexity: O(n).

Space complexity: O(n).

Each consecutive sequence is expanded only from its smallest value.

For this implementation, inputs should be integers within a range where neighboring arithmetic remains safe.

### 🖆 Find Missing Number

Given an array containing distinct numbers from `0` through `n`, find the missing number.

```typescript
function missingNumber(
  numbers: number[]
): number {
  const values = new Set(numbers);

  for (let i = 0; i <= numbers.length; i++) {
    if (!values.has(i)) {
      return i;
    }
  }

  return -1;
}

console.log(
  missingNumber([3, 0, 1])
);
// 2
```

Expected time complexity: O(n).

Space complexity: O(n).

# 🗁 Complexity Analysis

Let:

* \(n\) = number of stored elements.
* \(m\) = number of buckets.
* \(\alpha = n/m\) = load factor.

### 🖆 Operation Complexity

| Operation | Expected Complexity | Worst Case |
|---|---:|---:|
| Add | O(1) | O(n) |
| Has | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Clear | O(m) | O(m) |
| Iterate | O(n) | O(n) |
| Union | O(n + m) | Depends on underlying operations |
| Intersection | O(min(n, m)) | O(n × m) with naive linear membership checks |
| Difference | O(n) | O(n × m) with naive linear membership checks |

These estimates assume suitable hashing for expected constant-time membership operations.

### 🖆 Space Complexity

| Component | Complexity |
|---|---:|
| Bucket array | O(m) |
| Stored elements | O(n) |
| Total storage | O(m + n) |

### 🖆 Amortized Complexity

A hash set may resize when its load factor exceeds a configured threshold.

Resizing requires redistributing existing elements, which takes O(n) expected time.

With geometric capacity growth, insertion is amortized O(1) under suitable hashing assumptions.

# 🗁 Hash Set vs Array

Both arrays and sets can store collections of values, but they have different characteristics.

| Feature | Array | Set |
|---|---|---|
| Duplicate Values | Allowed | Not retained |
| Membership Check | O(n) | Expected O(1) |
| Indexed Access | O(1) | Not supported |
| Insertion | Depends on position | Expected O(1) |
| Deletion | Often O(n) | Expected O(1) |
| Iteration Order | Index order | Insertion order in JavaScript |

Use arrays when order, positional access, or duplicate values are important.

Use sets when uniqueness and membership checking are the primary requirements.

# 🗁 Practical Applications

### 🖆 Duplicate Prevention

Prevent duplicate identifiers, tags, or submitted values.

### 🖆 Authorization Checks

Maintain a collection of allowed permissions or roles.

### 🖆 Data Validation

Verify whether a value belongs to an approved collection.

### 🖆 Caching and Tracking

Track previously processed identifiers to avoid repeated work.

### 🖆 Graph Algorithms

Track visited vertices during breadth-first search and depth-first search.

### 🖆 Database Processing

Find unique values and compare records across collections.

### 🖆 Event Processing

Track processed event IDs to prevent duplicate processing.

# 🗁 Common Mistakes

### 🖆 Assuming Objects Are Compared by Content

Two objects with identical properties are separate values in a JavaScript `Set` unless they are the same reference.

### 🖆 Using an Array for Repeated Membership Checks

Repeated `includes()` calls may produce O(n²) total work in nested or repeated lookup patterns.

A set can reduce expected lookup costs.

### 🖆 Assuming Set Elements Are Sorted

JavaScript `Set` preserves insertion order, not numerical or alphabetical order.

Sort values explicitly when sorted output is required.

### 🖆 Confusing Hash Collisions with Duplicate Values

Different values may produce the same hash.

A correct hash set resolves collisions and still distinguishes unequal values.

### 🖆 Ignoring Equality Semantics

The hashing strategy and equality comparison must be consistent.

Equal values must be assigned compatible hashes.

# 🗁 Practice Problems

### 🖆 Beginner

* Remove Duplicates from an Array.
* Check Whether an Array Contains Duplicates.
* Find the Missing Number.
* Find Common Elements Between Two Arrays.
* Find Unique Elements.
* Check Whether Two Arrays Have the Same Elements.

### 🖆 Intermediate

* Longest Consecutive Sequence.
* Intersection of Multiple Arrays.
* Find the First Repeated Element.
* Find the First Non-Repeating Element.
* Determine Whether Two Arrays Are Disjoint.
* Check Whether One Set Is a Subset of Another.

### 🖆 Advanced

* Implement a Generic Hash Set.
* Implement Set Union and Intersection.
* Implement Symmetric Difference.
* Design a Duplicate Event Detection System.
* Solve Graph Problems Using a Visited Set.
* Build a Unique Identifier Registry.
* Compare Hash Set and Sorted Array Performance.

# 🗁 Summary

A hash set is a hash-based data structure that stores unique values and supports efficient membership operations.

Important takeaways:

* A hash set stores values without separate associated values.
* Duplicate values are not retained.
* Hashing determines candidate storage positions.
* Collisions must be handled correctly.
* Separate chaining and open addressing are common implementation strategies.
* JavaScript provides the built-in `Set` collection.
* JavaScript `Set` uses SameValueZero equality.
* Objects are compared by reference identity.
* Set operations include union, intersection, difference, and symmetric difference.
* Expected insertion, deletion, and membership checking are O(1) under suitable hashing assumptions.
* Worst-case operations can degrade to O(n).
* Hash sets are useful for uniqueness, duplicate detection, lookup, and graph traversal.

Hash sets and hash maps are fundamental tools for designing efficient algorithms and solving common data-processing problems.
