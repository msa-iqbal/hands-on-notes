# Hash Table Fundamentals

A **Hash Table** is a data structure that stores and retrieves information using key-value pairs.

It uses a hash function to transform a key into an array index, allowing the associated value to be located efficiently.

Hash tables are fundamental to modern software development because they support fast data lookup, insertion, deletion, and duplicate detection.

In TypeScript and JavaScript, commonly used hash-based structures include:

* `Map`
* `Set`
* Plain objects for string and symbol property keys.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Hash table architecture.
* Keys, values, buckets, and slots.
* How hashing works.
* Hash table insertion, lookup, and deletion.
* Hash collisions.
* Load factor.
* Resizing and rehashing.
* Average-case and worst-case complexity.
* Practical hash table usage in TypeScript.

# 🗁 Hash Table Architecture

A hash table generally consists of three main components:

* **Key:** Identifies the stored data.
* **Hash Function:** Converts a key into a hash value or bucket index.
* **Storage Array:** Holds the associated values or entries.

### 🖆 Basic Architecture

```mermaid
flowchart TD
    A["Input Key"] --> B["Hash Function"]
    B --> C["Hash Value"]
    C --> D["Bucket Index"]
    D --> E["Storage Array"]
    E --> F["Key-Value Entry"]
```

For example, consider these entries:

```text
"name"  → "Alex"
"age"   → 25
"city"  → "London"
```

A hash function calculates a bucket index for each key.

```text
Key          Bucket Index

"name"       3
"age"        1
"city"       5
```

The storage array might look like this:

```text
Index       Entry
----------------------------
0           Empty
1           ("age", 25)
2           Empty
3           ("name", "Alex")
4           Empty
5           ("city", "London")
```

The actual index depends on the hash function and table capacity.

# 🗁 Hash Table Components

### 🖆 Key

A key uniquely identifies an entry within a hash map.

Examples:

```typescript
const user = new Map<string, string>();

user.set("name", "Alex");
user.set("email", "alex@example.com");
user.set("role", "Developer");
```

The keys are:

* `"name"`
* `"email"`
* `"role"`

A map can contain only one entry for a particular key. Setting an existing key replaces its previous value.

### 🖆 Value

A value represents the information associated with a key.

Values can be:

* Strings.
* Numbers.
* Booleans.
* Objects.
* Arrays.
* Functions.
* Other data structures.

```typescript
const users = new Map<number, {
  name: string;
  email: string;
}>();

users.set(1, {
  name: "Alex",
  email: "alex@example.com"
});
```

### 🖆 Hash Function

A hash function transforms a key into a numerical hash value.

A simplified hash table can convert this hash value into a valid array index using modulo:

\[
index = hash(key) \bmod capacity
\]

For example:

```text
Hash Value:  37
Capacity:    10

Index = 37 % 10

Index = 7
```

The key maps to bucket index `7`.

### 🖆 Bucket

A bucket is a storage location in a hash table.

Depending on the collision-resolution strategy, a bucket may contain:

* One entry.
* A linked list of entries.
* Another collection of entries.

### 🖆 Slot

In open addressing, a slot is an individual position in the underlying array.

Each slot generally stores one entry or represents an empty or deleted state.

# 🗁 How Hashing Works

Hashing is the process of converting a key into a hash value using a hash function.

A hash table then uses that value to determine where the associated entry belongs.

### 🖆 Hashing Workflow

```mermaid
flowchart TD
    A["Receive Key"] --> B["Calculate Hash"]
    B --> C["Normalize Hash"]
    C --> D["Calculate Bucket Index"]
    D --> E{"Bucket Available?"}
    E -->|Yes| F["Store Entry"]
    E -->|No| G["Resolve Collision"]
    G --> F
```

### 🖆 Simple Numeric Hash Function

For integer keys, a simple hash function can use modulo:

\[
hash(key) = key \bmod capacity
\]

Example:

```text
Capacity = 10

Key  = 25
Hash = 25 % 10
     = 5
```

The key maps to index `5`.

### 🖆 Simple String Hash Function

A string can be converted into a number using its character codes.

For example, JavaScript provides `charCodeAt()`.

```typescript
function simpleStringHash(
  key: string,
  capacity: number
): number {
  let hash = 0;

  for (let i = 0; i < key.length; i++) {
    hash += key.charCodeAt(i);
  }

  return hash % capacity;
}

console.log(simpleStringHash("cat", 10));
```

This function is useful for demonstrating the concept, but it is not a high-quality general-purpose hash function.

Different strings can easily produce the same result.

# 🗁 Hash Table Insertion

Insertion stores a new key-value pair in the hash table.

### 🖆 Insertion Steps

1. Receive a key and value.
2. Calculate the key's hash.
3. Convert the hash into a bucket index.
4. Inspect the target bucket.
5. Insert the entry or resolve a collision.
6. Update the number of stored entries.

### 🖆 Insertion Example

Assume a table has capacity `10`.

The following keys are inserted:

```text
12
25
37
```

Using:

\[
index = key \bmod 10
\]

The calculated indexes are:

```text
12 % 10 = 2
25 % 10 = 5
37 % 10 = 7
```

The resulting storage is:

```text
Index       Value
-----------------
0           Empty
1           Empty
2           12
3           Empty
4           Empty
5           25
6           Empty
7           37
8           Empty
9           Empty
```

Each key is stored at its calculated position.

# 🗁 Hash Table Lookup

Lookup retrieves a value using its key.

### 🖆 Lookup Steps

1. Receive the requested key.
2. Calculate its hash.
3. Determine the bucket index.
4. Search the bucket if necessary.
5. Compare stored keys with the requested key.
6. Return the matching value or indicate that the key does not exist.

### 🖆 Lookup Example

Suppose the table contains:

```text
Index       Value
-----------------
2           12
5           25
7           37
```

Searching for key `25`:

```text
25 % 10 = 5
```

The table checks index `5` and finds the requested entry.

Average-case lookup is O(1) when hashing distributes entries effectively and collision handling remains efficient.

# 🗁 Hash Table Deletion

Deletion removes an existing key-value pair.

The implementation depends on the collision-resolution technique.

### 🖆 Deletion with Separate Chaining

With separate chaining, entries in a bucket are stored in a collection, commonly a linked list.

Deletion removes the matching entry from that collection.

### 🖆 Deletion with Open Addressing

With open addressing, simply marking a deleted slot as empty can break future searches.

A special deleted marker, commonly called a **tombstone**, is used instead.

A tombstone indicates that an entry was deleted but that a search must continue through the probing sequence.

# 🗁 Hash Collisions

A **Hash Collision** occurs when two different keys map to the same bucket index.

For example:

\[
hash(12) = 12 \bmod 10 = 2
\]

\[
hash(22) = 22 \bmod 10 = 2
\]

Both keys map to index `2`.

This is a collision.

### 🖆 Collision Example

```text
Key 12 → Index 2
Key 22 → Index 2
Key 32 → Index 2
```

```text
Index       Entries
-------------------------
0           Empty
1           Empty
2           12, 22, 32
3           Empty
4           Empty
```

A hash table must handle collisions correctly to preserve every entry.

### 🖆 Collision Resolution Techniques

Two major strategies are commonly used:

**Separate Chaining**

Each bucket stores multiple entries, usually in a linked list or another collection.

**Open Addressing**

All entries are stored directly in the table array. When a collision occurs, the algorithm searches for another available slot.

```mermaid
flowchart TD
    A["Hash Collision"] --> B["Collision Resolution"]
    B --> C["Separate Chaining"]
    B --> D["Open Addressing"]
    C --> E["Bucket Collection"]
    D --> F["Probe for Another Slot"]
```

These techniques are covered in detail in later documents.

# 🗁 Load Factor

The **Load Factor** measures how full a hash table is.

It is calculated by dividing the number of stored entries by the table capacity.

\[
\alpha = \frac{n}{m}
\]

Where:

* \(n\) = Number of stored entries.
* \(m\) = Number of available buckets or slots.
* \(\alpha\) = Load factor.

### 🖆 Load Factor Example

Suppose:

```text
Number of Entries = 7
Table Capacity    = 10
```

Then:

\[
\alpha = \frac{7}{10} = 0.7
\]

The load factor is `0.7`, or `70%`.

### 🖆 Why Load Factor Matters

A high load factor generally increases collision pressure.

For open addressing, performance can deteriorate significantly as the table approaches full capacity.

For separate chaining, a high load factor means more entries may accumulate in each bucket.

A hash table can resize its storage when the load factor crosses a configured threshold.

The exact threshold depends on the implementation and collision strategy.

# 🗁 Resizing and Rehashing

A hash table may need to increase its capacity as more entries are inserted.

**Resizing** allocates a larger storage array.

**Rehashing** recalculates bucket positions for the stored entries using the new capacity.

Rehashing is necessary because changing the capacity can change the index produced by the modulo operation.

### 🖆 Resizing Example

Initial capacity:

```text
Capacity = 4
```

Suppose the keys are:

```text
5, 9, 13
```

Using modulo `4`:

```text
5 % 4  = 1
9 % 4  = 1
13 % 4 = 1
```

All three keys map to index `1`.

Now increase the capacity to `8`.

Recalculate:

```text
5 % 8  = 5
9 % 8  = 1
13 % 8 = 5
```

The entries must be redistributed using the new capacity.

### 🖆 Resizing Workflow

```mermaid
flowchart TD
    A["Insert New Entry"] --> B["Calculate Load Factor"]
    B --> C{"Threshold Exceeded?"}
    C -->|No| D["Continue"]
    C -->|Yes| E["Allocate Larger Table"]
    E --> F["Rehash Existing Entries"]
    F --> G["Replace Old Storage"]
    G --> D
```

### 🖆 Amortized Insertion Complexity

A resize operation may require O(n) time because every existing entry must be moved.

However, when the table grows geometrically, such as doubling its capacity, insertion remains O(1) amortized under typical assumptions.

An individual insertion that triggers resizing can still take O(n).

# 🗁 Hash Table Complexity Analysis

Let:

* \(n\) represent the number of stored entries.
* \(m\) represent the table capacity.

### 🖆 Average-Case Complexity

With a suitable hash function and effective collision handling:

| Operation | Average Time Complexity |
|---|---|
| Insert | O(1) |
| Lookup | O(1) |
| Delete | O(1) |
| Update | O(1) |
| Contains Key | O(1) |

These are expected or average-case bounds, not guarantees for every possible input.

### 🖆 Worst-Case Complexity

If many keys collide into the same bucket, operations may require examining many entries.

| Operation | Worst-Case Time Complexity |
|---|---|
| Insert | O(n) |
| Lookup | O(n) |
| Delete | O(n) |
| Update | O(n) |
| Contains Key | O(n) |

### 🖆 Space Complexity

The hash table requires storage for its buckets or slots and its entries.

Typical space complexity:

\[
O(n + m)
\]

For implementations where capacity grows proportionally to the number of entries, this is commonly expressed as:

\[
O(n)
\]

# 🗁 Hash Tables in TypeScript

JavaScript and TypeScript provide built-in hash-based collections.

The two most important are `Map` and `Set`.

### 🖆 Map

A `Map` stores key-value pairs.

```typescript
const user = new Map<string, string>();

user.set("name", "Alex");
user.set("role", "Developer");

console.log(user.get("name"));
// Alex

console.log(user.has("role"));
// true

user.delete("role");

console.log(user.size);
// 1
```

### 🖆 Set

A `Set` stores unique values.

```typescript
const numbers = new Set<number>();

numbers.add(10);
numbers.add(20);
numbers.add(10);

console.log(numbers);
// Set(2) { 10, 20 }

console.log(numbers.has(20));
// true
```

Adding an existing value does not create a duplicate.

### 🖆 Map vs Set

| Feature | Map | Set |
|---|---|---|
| Stores | Key-value pairs | Unique values |
| Duplicate Keys | Not allowed | Not applicable |
| Duplicate Values | Allowed | Not allowed |
| Lookup | By key | By value |
| Main Use | Mapping | Uniqueness |

### 🖆 Object vs Map

JavaScript objects can also be used as dictionaries, but `Map` is generally more suitable for dynamic key-value collections.

| Feature | Object | Map |
|---|---|---|
| Keys | Strings and symbols | Any value |
| Size Property | No built-in size | `size` |
| Iteration | Property enumeration | Direct iteration |
| Key Insertion Order | Defined property-order rules | Insertion order |
| Prototype | Usually inherits from a prototype | No object prototype |
| Frequent Add/Delete | Less specialized | Designed for dynamic collections |

Remember that JavaScript's `Map` uses object identity for object keys.

Two separately created objects with identical properties are different keys.

```typescript
const map = new Map<object, string>();

const first = { id: 1 };
const second = { id: 1 };

map.set(first, "First");

console.log(map.get(second));
// undefined
```

# 🗁 Practical Applications

### 🖆 Frequency Counting

A hash map can count how many times each element appears.

```typescript
function countFrequency<T>(
  values: T[]
): Map<T, number> {
  const frequency = new Map<T, number>();

  for (const value of values) {
    frequency.set(
      value,
      (frequency.get(value) ?? 0) + 1
    );
  }

  return frequency;
}

console.log(
  countFrequency([1, 2, 2, 3, 3, 3])
);

// Map {
//   1 => 1,
//   2 => 2,
//   3 => 3
// }
```

Time complexity:

\[
O(n)
\]

Expected auxiliary space complexity:

\[
O(u)
\]

Where \(u\) is the number of distinct values.

### 🖆 Duplicate Detection

A hash set can detect duplicate values efficiently.

```typescript
function hasDuplicates<T>(
  values: T[]
): boolean {
  const seen = new Set<T>();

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

Expected time complexity:

\[
O(n)
\]

Auxiliary space complexity:

\[
O(n)
\]

### 🖆 Caching

A hash map can associate a cache key with a previously calculated result.

```typescript
const cache = new Map<string, number>();

function expensiveCalculation(input: string): number {
  const cached = cache.get(input);

  if (cached !== undefined) {
    return cached;
  }

  const result = input.length * 100;

  cache.set(input, result);

  return result;
}

console.log(expensiveCalculation("hello"));
// 500

console.log(expensiveCalculation("hello"));
// 500
```

This example illustrates lookup and reuse. A production cache may also require expiration, eviction, and memory limits.

# 🗁 Common Hash Table Mistakes

### 🖆 Assuming Hashes Are Unique

Different keys can produce the same hash value.

A correct hash table must resolve collisions.

### 🖆 Confusing Hash Values with Bucket Indexes

A hash value and a bucket index are not necessarily the same.

A hash table may normalize or reduce a hash value to fit its current capacity.

### 🖆 Ignoring Load Factor

As a table becomes crowded, collisions can become more frequent.

Resizing helps maintain efficient performance.

### 🖆 Deleting Open-Addressing Entries Incorrectly

Marking a deleted slot as empty may interrupt a probing sequence.

A tombstone or another correct deletion strategy is necessary.

### 🖆 Assuming Hash Tables Are Always O(1)

O(1) is an average-case or expected complexity under suitable assumptions.

Worst-case operations can be O(n).

### 🖆 Using Objects When Key Semantics Matter

Objects convert most property keys into strings or symbols.

Use `Map` when keys must retain their original types or object identity.

# 🗁 Practice Problems

### 🖆 Beginner

* Create a Hash Map.
* Insert and Retrieve Key-Value Pairs.
* Count Element Frequencies.
* Detect Duplicate Values.
* Find the First Repeated Element.
* Find the First Non-Repeated Element.
* Count Character Frequencies.

### 🖆 Intermediate

* Two Sum.
* Group Anagrams.
* Intersection of Two Arrays.
* Union of Two Arrays.
* Longest Consecutive Sequence.
* Top K Frequent Elements.
* Subarray Sum Equals K.

### 🖆 Advanced

* Design a Hash Map.
* Design a Hash Set.
* Implement a Custom Hash Function.
* Implement Separate Chaining.
* Implement Open Addressing.
* Design an LRU Cache.
* Find the Longest Substring Without Repeating Characters.

# 🗁 Summary

A hash table stores key-value pairs and uses a hash function to determine where entries belong.

Important takeaways:

* Keys identify stored entries.
* Values contain associated information.
* Hash functions convert keys into hash values.
* Buckets or slots hold entries.
* Collisions occur when different keys map to the same location.
* Separate chaining and open addressing resolve collisions.
* Load factor measures how full a table is.
* Resizing and rehashing help maintain performance.
* Hash tables provide average-case O(1) operations under suitable conditions.
* TypeScript provides `Map` and `Set` for common hash-based operations.

Understanding these fundamentals prepares you to study hash functions, collision handling, and custom hash table implementations.
