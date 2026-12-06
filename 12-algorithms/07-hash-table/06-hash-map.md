# Hash Map

A **Hash Map** is a data structure that stores information as key-value pairs and uses a hash function to efficiently insert, retrieve, update, and delete values based on their keys.

Each key identifies an associated value.

Hash maps are commonly implemented using hash tables, which calculate a bucket index from a key's hash value.

They are widely used in software development for caching, indexing, configuration management, frequency counting, and fast data retrieval.

In TypeScript and JavaScript, the built-in `Map` object provides a standard hash-map-style key-value collection.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What a hash map is.
* How key-value storage works.
* Hash maps versus hash tables.
* Hash map operations.
* Key equality and uniqueness.
* Collision handling.
* Load factor and resizing.
* Hash map implementation in TypeScript.
* Built-in JavaScript `Map`.
* Performance characteristics.
* Practical applications and common patterns.

# 🗁 What Is a Hash Map?

A hash map stores data using pairs of keys and values.

For example, a user profile can be represented as:

```typescript
const users = new Map<string, string>();

users.set("user-1", "Alice");
users.set("user-2", "Bob");
users.set("user-3", "Charlie");
```

Conceptually, the data looks like this:

```text
Key       Value
-------------------
user-1    Alice
user-2    Bob
user-3    Charlie
```

A key is used to locate its associated value.

Unlike an array, which is typically accessed using numeric indexes, a hash map allows values to be retrieved using application-specific keys.

### 🖆 Hash Map Structure

```mermaid
flowchart TD
    A["Hash Map"] --> B["Key: user-1"]
    A --> C["Key: user-2"]
    A --> D["Key: user-3"]
    B --> E["Value: Alice"]
    C --> F["Value: Bob"]
    D --> G["Value: Charlie"]
```

# 🗁 How a Hash Map Works

A hash map typically relies on a hash table to determine where an entry should be stored.

The process involves:

1. Receiving a key and value.
2. Calculating the key's hash value.
3. Mapping the hash value to a bucket index.
4. Handling collisions when necessary.
5. Storing or retrieving the associated value.

### 🖆 Hash Map Workflow

```mermaid
flowchart TD
    A["Key and Value"] --> B["Hash Function"]
    B --> C["Hash Value"]
    C --> D["Calculate Bucket Index"]
    D --> E["Find Bucket"]
    E --> F["Handle Collision if Needed"]
    F --> G["Store or Retrieve Entry"]
```

### 🖆 Example

Suppose a hash map stores employee information.

```typescript
const employees = new Map<number, string>();

employees.set(101, "John");
employees.set(102, "Sarah");
employees.set(103, "David");

console.log(employees.get(102));
// Sarah
```

The key `102` identifies the value `"Sarah"`.

The application does not need to search every employee entry to retrieve this value. A suitable hash table implementation can locate it efficiently.

# 🗁 Hash Map vs Hash Table

The terms hash map and hash table are sometimes used interchangeably, but they can have different meanings depending on the programming language or implementation.

A hash table is the underlying data structure that uses hashing to organize entries.

A hash map is an associative collection that exposes key-value mapping operations and is commonly implemented using a hash table.

| Feature | Hash Table | Hash Map |
|---|---|---|
| Primary Concept | Hash-based storage structure | Key-value collection |
| Data Organization | Buckets or slots | Key-value pairs |
| Hash Function | Core mechanism | Commonly relies on one |
| Collision Handling | Required | Provided by implementation |
| Interface | Implementation-dependent | Map-like operations |
| Typical Usage | Underlying storage | Application-level key-value access |

In many programming languages, the distinction is mostly terminology rather than a fundamental difference in implementation.

# 🗁 Hash Map Operations

A hash map commonly supports the following operations.

### 🖆 Insertion

Insertion adds a key-value pair.

If the key already exists, most map implementations update its associated value rather than creating a duplicate key.

```typescript
const products = new Map<string, number>();

products.set("laptop", 1200);
products.set("keyboard", 80);

console.log(products);
// Map(2) { "laptop" => 1200, "keyboard" => 80 }
```

### 🖆 Retrieval

Retrieval returns the value associated with a key.

```typescript
const price = products.get("laptop");

console.log(price);
// 1200
```

If the key does not exist, `get()` returns `undefined`.

```typescript
console.log(products.get("monitor"));
// undefined
```

### 🖆 Updating

Updating changes the value associated with an existing key.

```typescript
products.set("laptop", 1500);

console.log(products.get("laptop"));
// 1500
```

Calling `set()` with an existing key replaces its previous value.

### 🖆 Deletion

Deletion removes a key-value pair.

```typescript
products.delete("keyboard");

console.log(products.has("keyboard"));
// false
```

The `delete()` method returns `true` when the key existed and was removed.

### 🖆 Membership Checking

The `has()` method checks whether a key exists.

```typescript
console.log(products.has("laptop"));
// true

console.log(products.has("keyboard"));
// false
```

This is useful when the stored value might itself be `undefined`.

```typescript
const settings = new Map<string, string | undefined>();

settings.set("theme", undefined);

console.log(settings.get("theme"));
// undefined

console.log(settings.has("theme"));
// true
```

The `get()` result alone cannot distinguish a missing key from a key explicitly associated with `undefined`.

### 🖆 Size

The `size` property returns the number of key-value pairs.

```typescript
const scores = new Map<string, number>();

scores.set("Alice", 90);
scores.set("Bob", 85);

console.log(scores.size);
// 2
```

### 🖆 Clearing

The `clear()` method removes all entries.

```typescript
scores.clear();

console.log(scores.size);
// 0
```

# 🗁 JavaScript Map

JavaScript provides a built-in `Map` collection for storing key-value pairs.

Unlike ordinary objects, a `Map` allows keys of any JavaScript value type.

### 🖆 Creating a Map

```typescript
const map = new Map<string, number>();
```

A map can also be initialized with entries:

```typescript
const userAges = new Map<string, number>([
  ["Alice", 25],
  ["Bob", 30],
  ["Charlie", 28]
]);
```

### 🖆 Different Key Types

JavaScript `Map` supports strings, numbers, objects, functions, symbols, and other values as keys.

```typescript
const map = new Map<unknown, string>();

const objectKey = { id: 1 };
const functionKey = () => "example";

map.set("name", "Alice");
map.set(100, "Numeric Key");
map.set(objectKey, "Object Key");
map.set(functionKey, "Function Key");

console.log(map.get("name"));
// Alice

console.log(map.get(100));
// Numeric Key

console.log(map.get(objectKey));
// Object Key
```

### 🖆 Key Equality

JavaScript `Map` uses **SameValueZero** equality semantics.

Important consequences:

* `NaN` is considered equal to `NaN`.
* Positive zero and negative zero are treated as the same key.
* Objects are compared by reference identity.
* Functions are compared by reference identity.
* Strings and numbers are different key types.

Example:

```typescript
const map = new Map<unknown, string>();

map.set(NaN, "Not a Number");

console.log(map.get(NaN));
// Not a Number

map.set(0, "Zero");

console.log(map.get(-0));
// Zero
```

Object identity:

```typescript
const first = { id: 1 };
const second = { id: 1 };

const users = new Map<object, string>();

users.set(first, "Alice");

console.log(users.get(first));
// Alice

console.log(users.get(second));
// undefined
```

Although both objects have identical properties, they are different object references.

### 🖆 Iterating Through a Map

A `Map` preserves insertion order during iteration.

**Using `for...of`:**

```typescript
const users = new Map<string, string>([
  ["u1", "Alice"],
  ["u2", "Bob"],
  ["u3", "Charlie"]
]);

for (const [key, value] of users) {
  console.log(key, value);
}
```

**Using `forEach()`:**

```typescript
users.forEach((value, key) => {
  console.log(key, value);
});
```

**Using `keys()`:**

```typescript
for (const key of users.keys()) {
  console.log(key);
}
```

**Using `values()`:**

```typescript
for (const value of users.values()) {
  console.log(value);
}
```

**Using `entries()`:**

```typescript
for (const [key, value] of users.entries()) {
  console.log(key, value);
}
```

# 🗁 Hash Map vs JavaScript Object

JavaScript objects can also store key-value data, but they have different behavior and use cases.

### 🖆 Comparison

| Feature | Map | Object |
|---|---|---|
| Keys | Any value | Strings and symbols |
| Insertion Order | Preserved | Defined property-order rules |
| Size | `size` property | Requires counting |
| Iteration | Directly iterable | Requires methods such as `Object.entries()` |
| Prototype | No inherited object properties by default | Normally has a prototype |
| Key Equality | SameValueZero | Property-key conversion |
| Frequent Addition and Deletion | Designed for dynamic key-value collections | Supports property mutation |

### 🖆 Example Using an Object

```typescript
const user = {
  name: "Alice",
  age: 25,
  role: "Developer"
};

console.log(user.name);
// Alice

user.age = 26;

delete user.role;

console.log(user);
```

### 🖆 Example Using a Map

```typescript
const user = new Map<string, unknown>();

user.set("name", "Alice");
user.set("age", 25);
user.set("role", "Developer");

console.log(user.get("name"));
// Alice

user.set("age", 26);

user.delete("role");

console.log(user);
```

Use `Map` when keys need to be arbitrary values or when the application needs a dedicated iterable key-value collection.

Use objects when representing records with known properties, such as user profiles or API response structures.

# 🗁 Implementing a Hash Map from Scratch

Understanding the internal behavior of a hash map is useful for learning data structures and algorithm design.

The following implementation uses:

* An array of buckets.
* Separate chaining.
* String keys.
* Generic values.
* A hash function.
* Collision handling.
* Automatic resizing.

### 🖆 Define the Entry Node

```typescript
class MapNode<V> {
  constructor(
    public key: string,
    public value: V,
    public next: MapNode<V> | null = null
  ) {}
}
```

Each node stores one key-value pair and a reference to the next node.

### 🖆 Implement the Hash Map

```typescript
class CustomHashMap<V> {
  private buckets: Array<MapNode<V> | null>;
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

  private hash(key: string): number {
    let hash = 0;

    for (let i = 0; i < key.length; i++) {
      hash = (
        hash * 31 + key.charCodeAt(i)
      ) % this.capacity;
    }

    return hash;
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
        const index = this.hash(current.key);

        const node = new MapNode(
          current.key,
          current.value,
          this.buckets[index]
        );

        this.buckets[index] = node;
        current = current.next;
      }
    }
  }

  set(key: string, value: V): void {
    const index = this.hash(key);

    let current = this.buckets[index];

    while (current !== null) {
      if (current.key === key) {
        current.value = value;
        return;
      }

      current = current.next;
    }

    this.buckets[index] = new MapNode(
      key,
      value,
      this.buckets[index]
    );

    this.count++;

    if (this.loadFactor > this.maxLoadFactor) {
      this.resize();
    }
  }

  get(key: string): V | undefined {
    const index = this.hash(key);

    let current = this.buckets[index];

    while (current !== null) {
      if (current.key === key) {
        return current.value;
      }

      current = current.next;
    }

    return undefined;
  }

  has(key: string): boolean {
    const index = this.hash(key);

    let current = this.buckets[index];

    while (current !== null) {
      if (current.key === key) {
        return true;
      }

      current = current.next;
    }

    return false;
  }

  delete(key: string): boolean {
    const index = this.hash(key);

    let current = this.buckets[index];
    let previous: MapNode<V> | null = null;

    while (current !== null) {
      if (current.key === key) {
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

### 🖆 Using the Custom Hash Map

```typescript
const products = new CustomHashMap<number>();

products.set("laptop", 1200);
products.set("keyboard", 80);
products.set("mouse", 40);

console.log(products.get("laptop"));
// 1200

console.log(products.has("keyboard"));
// true

products.set("laptop", 1500);

console.log(products.get("laptop"));
// 1500

products.delete("mouse");

console.log(products.has("mouse"));
// false

console.log(products.size);
// 2
```

This implementation demonstrates the fundamentals of a hash map.

It uses a simple educational hash function and is not designed for adversarial inputs or production security-sensitive workloads.

# 🗁 Common Hash Map Patterns

Hash maps are particularly useful for problems involving fast lookup, counting, grouping, and duplicate detection.

### 🖆 Frequency Counting

Frequency counting tracks how many times each item occurs.

Example:

```typescript
function countFrequencies(
  values: string[]
): Map<string, number> {
  const frequencies = new Map<string, number>();

  for (const value of values) {
    const count = frequencies.get(value) ?? 0;

    frequencies.set(value, count + 1);
  }

  return frequencies;
}

const result = countFrequencies([
  "apple",
  "banana",
  "apple",
  "orange",
  "banana",
  "apple"
]);

console.log([...result]);
```

Output:

```text
[
  ["apple", 3],
  ["banana", 2],
  ["orange", 1]
]
```

Time complexity: O(n) expected, assuming efficient map operations.

Space complexity: O(k), where `k` is the number of distinct values.

### 🖆 Duplicate Detection

A hash map can track previously encountered values.

```typescript
function hasDuplicates(values: number[]): boolean {
  const seen = new Set<number>();

  for (const value of values) {
    if (seen.has(value)) {
      return true;
    }

    seen.add(value);
  }

  return false;
}

console.log(hasDuplicates([1, 2, 3, 2]));
// true
```

This example uses a `Set`, which is the natural collection for membership checking.

Expected time complexity: O(n).

Space complexity: O(n).

### 🖆 Two Sum

The Two Sum problem asks whether two array elements add up to a target value and commonly returns their indexes.

A hash map stores previously encountered values and their indexes.

```typescript
function twoSum(
  numbers: number[],
  target: number
): [number, number] | null {
  const indexes = new Map<number, number>();

  for (let i = 0; i < numbers.length; i++) {
    const complement = target - numbers[i];

    const previousIndex = indexes.get(complement);

    if (previousIndex !== undefined) {
      return [previousIndex, i];
    }

    indexes.set(numbers[i], i);
  }

  return null;
}

console.log(twoSum([2, 7, 11, 15], 9));
// [0, 1]
```

Expected time complexity: O(n).

Space complexity: O(n).

The map stores each previously visited number and its index.

### 🖆 Grouping Values

A hash map can group values based on a shared key.

Example:

```typescript
function groupByDepartment(
  employees: Array<{
    name: string;
    department: string;
  }>
): Map<string, string[]> {
  const groups = new Map<string, string[]>();

  for (const employee of employees) {
    const department = employee.department;

    const members = groups.get(department) ?? [];

    members.push(employee.name);

    groups.set(department, members);
  }

  return groups;
}

const employees = [
  { name: "Alice", department: "Engineering" },
  { name: "Bob", department: "Design" },
  { name: "Charlie", department: "Engineering" }
];

console.log([...groupByDepartment(employees)]);
```

Expected time complexity: O(n), assuming constant-time map operations and bounded key-processing costs.

Space complexity: O(n) for the grouped output.

# 🗁 Hash Map Complexity Analysis

Let:

* \(n\) = number of stored entries.
* \(k\) = key length.
* \(m\) = number of buckets.

### 🖆 Operation Complexity

| Operation | Expected Complexity | Worst Case |
|---|---:|---:|
| Insert | O(1) | O(n) |
| Retrieve | O(1) | O(n) |
| Update | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Membership Check | O(1) | O(n) |
| Clear | O(m) | O(m) |
| Iterate | O(n) | O(n) |

For variable-length string keys, hashing adds O(k) time to an operation.

A more precise expected lookup cost is O(k + 1), assuming expected constant-time bucket access and key comparison.

### 🖆 Space Complexity

| Component | Complexity |
|---|---:|
| Bucket array | O(m) |
| Stored entries | O(n) |
| Total storage | O(m + n) |

The exact memory overhead depends on the collision-handling strategy and implementation.

### 🖆 Amortized Complexity

Hash maps often resize when the load factor exceeds a threshold.

Resizing requires redistributing existing entries, which takes O(n) expected time.

However, when the capacity grows geometrically, insertion remains amortized O(1) for fixed-size keys under suitable hashing assumptions.

# 🗁 Practical Applications

Hash maps are used throughout software systems.

### 🖆 Caching

Store computed results using identifiers as keys.

```typescript
const cache = new Map<string, unknown>();

cache.set("user:101", {
  id: 101,
  name: "Alice"
});
```

### 🖆 Configuration Management

Store configuration values by name.

```typescript
const config = new Map<string, string>([
  ["environment", "production"],
  ["region", "asia"],
  ["language", "en"]
]);
```

### 🖆 Database Lookup

Use identifiers to retrieve records efficiently.

```typescript
const usersById = new Map<number, string>([
  [101, "Alice"],
  [102, "Bob"],
  [103, "Charlie"]
]);
```

### 🖆 In-Memory Indexing

Maintain indexes that associate identifiers with related data.

### 🖆 Frequency Analysis

Count occurrences of words, events, requests, and other values.

### 🖆 Memoization

Cache previously calculated function results to avoid repeated computations.

# 🗁 Common Mistakes

### 🖆 Using Objects as Structural Keys

Two objects with identical properties are different keys in a JavaScript `Map` unless they refer to the same object.

Use a stable primitive identifier or implement an explicit key-normalization strategy when structural equality is required.

### 🖆 Confusing Missing Values with Undefined

A `get()` call returning `undefined` does not necessarily mean the key is missing.

Use `has()` when existence must be checked independently of the stored value.

### 🖆 Assuming Every Operation Is Always O(1)

Hash map operations are expected O(1) under suitable assumptions, not guaranteed O(1) in every case.

Hash collisions and poor distribution can degrade performance.

### 🖆 Using a Map When an Object Is More Appropriate

Objects are generally better for fixed-shape records, while `Map` is designed for dynamic key-value collections.

### 🖆 Ignoring Key Equality

Hashing and equality must be consistent. Equal keys must have equal hashes.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Hash Map.
* Insert and Retrieve Key-Value Pairs.
* Update an Existing Key.
* Delete a Key.
* Count Frequencies.
* Detect Duplicate Values.
* Find the Most Frequent Element.

### 🖆 Intermediate

* Solve Two Sum.
* Group Anagrams.
* Find the First Non-Repeating Character.
* Find Common Elements Between Arrays.
* Group Objects by Property.
* Implement a Simple Cache.
* Find the Longest Consecutive Sequence.

### 🖆 Advanced

* Implement a Generic Hash Map.
* Implement Automatic Resizing.
* Design a Memoization Utility.
* Build an LRU Cache Using Map and Doubly Linked List.
* Implement a Frequency-Based Cache.
* Analyze Hash Map Performance Under Heavy Collisions.

# 🗁 Summary

A hash map is a key-value data structure that uses hashing to support efficient data access.

Important takeaways:

* A hash map stores key-value pairs.
* Keys identify associated values.
* Hash functions determine storage positions.
* Collisions must be handled correctly.
* Common operations include insertion, retrieval, updating, deletion, and membership checking.
* Separate chaining and open addressing are common implementation strategies.
* JavaScript provides the built-in `Map` collection.
* JavaScript `Map` supports arbitrary key types and uses SameValueZero equality.
* Expected operation complexity is O(1) under suitable hashing and load-factor assumptions.
* Worst-case operations can degrade to O(n).
* Hash maps are useful for caching, indexing, grouping, counting, and fast lookup.

A solid understanding of hash maps makes it easier to understand sets, frequency-based algorithms, caching strategies, and many common interview problems.
