# Separate Chaining

**Separate Chaining** is a collision-handling technique used in hash tables. It allows multiple key-value entries to share the same bucket by storing them in a separate collection associated with that bucket.

When two or more keys produce the same bucket index, their entries are stored together rather than searching for another empty position in the hash table.

Separate chaining is commonly implemented using linked lists, although arrays, dynamic arrays, balanced trees, and other collections can also be used.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What separate chaining is.
* How separate chaining handles collisions.
* How buckets and chains work.
* Insertion, searching, and deletion operations.
* Linked-list-based and array-based chaining.
* Load factor and performance analysis.
* Resizing and rehashing.
* Practical TypeScript implementation.
* Advantages and limitations of separate chaining.

# 🗁 What Is Separate Chaining?

Separate chaining stores a collection of entries at each hash table bucket.

Each bucket maintains its own independent collection, called a chain.

For example, consider a hash table with five buckets:

```text
Bucket 0 → [10] → [15] → [20] → null
Bucket 1 → [11] → null
Bucket 2 → [12] → [17] → null
Bucket 3 → Empty
Bucket 4 → [14] → null
```

Keys `10`, `15`, and `20` share bucket `0`.

Instead of overwriting an existing entry, the hash table stores all three entries in the same chain.

### 🖆 Separate Chaining Structure

```mermaid
flowchart TD
    A["Hash Table"] --> B["Bucket 0"]
    A --> C["Bucket 1"]
    A --> D["Bucket 2"]
    A --> E["Bucket 3"]

    B --> F["Entry 10"]
    F --> G["Entry 15"]
    G --> H["Entry 20"]

    C --> I["Entry 11"]

    D --> J["Entry 12"]
    J --> K["Entry 17"]

    E --> L["Empty"]
```

Each bucket acts as the starting point of its own collection.

# 🗁 How Separate Chaining Works

The process begins by calculating the hash value and mapping it to a bucket index.

The hash table then accesses the collection stored at that index.

### 🖆 Insertion

Insertion adds a new key-value entry to the corresponding bucket.

Steps:

1. Receive the key and value.
2. Calculate the key's hash value.
3. Calculate the bucket index.
4. Access the corresponding bucket.
5. Search for an existing equal key.
6. Update its value if it already exists.
7. Otherwise, insert a new entry into the chain.

Example:

```text
Capacity: 5

Hash Index = key % 5

Insert 10:
10 % 5 = 0

Bucket 0 → [10]

Insert 15:
15 % 5 = 0

Bucket 0 → [10] → [15]

Insert 20:
20 % 5 = 0

Bucket 0 → [10] → [15] → [20]
```

### 🖆 Insertion Workflow

```mermaid
flowchart TD
    A["Receive Key and Value"] --> B["Calculate Hash"]
    B --> C["Calculate Bucket Index"]
    C --> D["Access Bucket"]
    D --> E{"Key Already Exists?"}
    E -->|Yes| F["Update Existing Value"]
    E -->|No| G["Insert New Entry"]
    F --> H["Complete"]
    G --> H
```

Updating an existing key is important because a map normally maintains one value per key.

### 🖆 Searching

Searching retrieves the value associated with a key.

Steps:

1. Calculate the key's hash.
2. Determine the bucket index.
3. Access the corresponding chain.
4. Compare each stored key with the requested key.
5. Return the associated value when a match is found.
6. Return an unsuccessful result if no matching key exists.

Example:

```text
Bucket 0 → [10] → [15] → [20]

Search Key: 15

Check 10 → Not Equal
Check 15 → Match Found

Result: Associated Value
```

Searching only examines the relevant bucket rather than the entire hash table, assuming the hash function distributes keys effectively.

### 🖆 Searching Workflow

```mermaid
flowchart TD
    A["Search for Key"] --> B["Calculate Hash"]
    B --> C["Find Bucket Index"]
    C --> D["Access Chain"]
    D --> E{"More Entries?"}
    E -->|Yes| F["Compare Current Key"]
    F --> G{"Key Matches?"}
    G -->|Yes| H["Return Value"]
    G -->|No| E
    E -->|No| I["Return Not Found"]
```

### 🖆 Deletion

Deletion removes an entry from the chain without affecting unrelated entries.

Steps:

1. Calculate the hash value.
2. Determine the bucket index.
3. Access the chain.
4. Find the matching key.
5. Remove the corresponding entry.
6. Return whether the deletion succeeded.

Example:

```text
Before:

Bucket 0 → [10] → [15] → [20]

Delete Key: 15

After:

Bucket 0 → [10] → [20]
```

Only the requested entry is removed.

### 🖆 Deletion Workflow

```mermaid
flowchart TD
    A["Delete Key"] --> B["Calculate Bucket Index"]
    B --> C["Access Chain"]
    C --> D["Search for Key"]
    D --> E{"Key Found?"}
    E -->|Yes| F["Remove Entry"]
    E -->|No| G["Return False"]
    F --> H["Return True"]
```

# 🗁 Chaining Data Structures

Separate chaining requires a collection for each bucket.

The choice of collection affects memory usage, implementation complexity, and performance.

### 🖆 Linked List Chaining

Each bucket contains a linked list of entries.

```mermaid
flowchart TD
    A["Bucket Array"] --> B["Bucket 0"]
    A --> C["Bucket 1"]
    A --> D["Bucket 2"]

    B --> E["Node A"]
    E --> F["Node B"]
    F --> G["Node C"]

    C --> H["Node D"]

    D --> I["Node E"]
    I --> J["Node F"]
```

Each node contains:

* A key.
* A value.
* A reference to the next node.

**Advantages:**

* Dynamic chain length.
* Straightforward insertion and deletion.
* No need to shift other entries when deleting a node.

**Disadvantages:**

* Additional memory for node references.
* Poorer cache locality than contiguous arrays.
* Traversal requires following node references.

### 🖆 Array-Based Chaining

Each bucket contains an array of entries.

Example:

```text
Bucket 0 → [Entry A, Entry B, Entry C]
Bucket 1 → [Entry D]
Bucket 2 → []
Bucket 3 → [Entry E, Entry F]
```

**Advantages:**

* Simple implementation.
* Contiguous memory within each bucket.
* Good cache locality for small chains.

**Disadvantages:**

* Dynamic array resizing may be necessary.
* Removing entries may require shifting elements.
* Large chains increase linear search cost.

### 🖆 Comparison

| Feature | Linked List | Array |
|---|---|---|
| Insertion | O(1) at head | Amortized O(1) at end |
| Search | O(n) | O(n) |
| Deletion after locating entry | O(1) with previous reference | O(n) due to shifting |
| Memory overhead | Node references | Array capacity overhead |
| Cache locality | Usually lower | Usually higher |
| Resizing | Not required for chain growth | May be required |

The actual insertion cost depends on whether the implementation checks for an existing key before inserting.

# 🗁 Load Factor in Separate Chaining

Load factor measures the average number of entries per bucket.

\[
\alpha = \frac{n}{m}
\]

Where:

* \(n\) = number of stored entries.
* \(m\) = number of buckets.
* \(\alpha\) = load factor.

Example:

```text
Entries:  120
Buckets:  60

Load Factor = 120 / 60
            = 2
```

The average chain length is two entries per bucket.

Unlike open addressing, separate chaining can support load factors greater than one.

### 🖆 Load Factor and Search Cost

Under uniform hashing, the expected number of entries in a bucket is approximately the load factor.

A higher load factor generally means longer chains and more comparisons.

For example:

| Entries | Buckets | Load Factor |
|---:|---:|---:|
| 25 | 100 | 0.25 |
| 50 | 100 | 0.50 |
| 100 | 100 | 1.00 |
| 150 | 100 | 1.50 |
| 200 | 100 | 2.00 |

Maintaining a reasonable load factor helps keep operations efficient.

# 🗁 Resizing and Rehashing

A hash table may resize when the number of stored entries becomes too large relative to its bucket capacity.

Resizing increases the number of buckets and redistributes existing entries.

This redistribution is called **Rehashing**.

### 🖆 Why Rehashing Is Necessary

Suppose the table initially has five buckets.

```text
Capacity: 5

Bucket 0 → [10] → [15]
Bucket 1 → [11]
Bucket 2 → [12]
Bucket 3 → Empty
Bucket 4 → [14]
```

The capacity is increased to ten.

The bucket index must now be calculated using the new capacity:

\[
index = hash(key) \bmod 10
\]

Existing entries may therefore move to different buckets.

### 🖆 Rehashing Workflow

```mermaid
flowchart TD
    A["Current Hash Table"] --> B["Check Load Factor"]
    B --> C{"Resize Required?"}
    C -->|No| D["Continue Operations"]
    C -->|Yes| E["Allocate Larger Bucket Array"]
    E --> F["Iterate Existing Entries"]
    F --> G["Recalculate Bucket Indexes"]
    G --> H["Insert Entries into New Buckets"]
    H --> I["Replace Old Table"]
```

Rehashing takes O(n) expected time when redistributing n entries, assuming efficient hashing and insertion.

Individual resizing operations can be expensive, but geometric capacity growth allows insertion to achieve amortized efficient performance.

# 🗁 TypeScript Implementation

The following implementation uses separate chaining with linked lists.

It supports:

* Generic values.
* String keys.
* Insertion and updating.
* Searching.
* Membership checks.
* Deletion.
* Automatic resizing.
* Load factor inspection.

### 🖆 Define the Node

Each node stores one key-value pair and a reference to the next node.

```typescript
class HashNode<V> {
  constructor(
    public key: string,
    public value: V,
    public next: HashNode<V> | null = null
  ) {}
}
```

### 🖆 Implement the Hash Table

```typescript
class ChainedHashMap<V> {
  private buckets: Array<HashNode<V> | null>;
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

  private getIndex(key: string): number {
    return this.hash(key);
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
        const index = this.getIndex(current.key);

        const newNode = new HashNode(
          current.key,
          current.value,
          this.buckets[index]
        );

        this.buckets[index] = newNode;
        current = current.next;
      }
    }
  }

  set(key: string, value: V): void {
    const index = this.getIndex(key);

    let current = this.buckets[index];

    while (current !== null) {
      if (current.key === key) {
        current.value = value;
        return;
      }

      current = current.next;
    }

    const node = new HashNode(
      key,
      value,
      this.buckets[index]
    );

    this.buckets[index] = node;
    this.count++;

    if (this.loadFactor > this.maxLoadFactor) {
      this.resize();
    }
  }

  get(key: string): V | undefined {
    const index = this.getIndex(key);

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
    const index = this.getIndex(key);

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
    const index = this.getIndex(key);

    let current = this.buckets[index];
    let previous: HashNode<V> | null = null;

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

  get bucketCount(): number {
    return this.capacity;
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

### 🖆 Using the Hash Table

```typescript
const users = new ChainedHashMap<string>();

users.set("user-1", "Alice");
users.set("user-2", "Bob");
users.set("user-3", "Charlie");

console.log(users.get("user-1"));
// Alice

console.log(users.has("user-2"));
// true

console.log(users.size);
// 3

console.log(users.loadFactor);
// 0.375

users.set("user-1", "Updated Alice");

console.log(users.get("user-1"));
// Updated Alice

users.delete("user-2");

console.log(users.has("user-2"));
// false
```

This implementation uses a simple educational hash function. It is not intended for adversarial inputs or production security-sensitive use.

# 🗁 Complexity Analysis

Let:

* \(n\) = number of stored entries.
* \(m\) = number of buckets.
* \(\alpha = n/m\) = load factor.
* \(k\) = length of a string key.

Assuming a suitable hash function and approximately uniform distribution:

### 🖆 Time Complexity

| Operation | Expected Complexity | Worst Case |
|---|---:|---:|
| Hash a string key | O(k) | O(k) |
| Insert | O(k + 1) | O(k + n) |
| Search | O(k + 1) | O(k + n) |
| Delete | O(k + 1) | O(k + n) |
| Resize and rehash | O(n + total key size) | Depends on hashing and key comparisons |

For fixed-size keys, hashing time is commonly treated as O(1).

When the load factor is bounded by a constant, insertion, searching, and deletion have expected O(1) complexity after hashing.

### 🖆 Space Complexity

| Component | Space Complexity |
|---|---:|
| Bucket array | O(m) |
| Stored entries | O(n) |
| Total storage | O(m + n) |
| Iterative search auxiliary space | O(1) |

Each linked-list node requires additional memory for its references.

# 🗁 Advantages and Disadvantages

### 🖆 Advantages

* Simple collision-handling strategy.
* Supports multiple entries in the same bucket.
* Load factor can exceed one.
* Deletion is straightforward.
* Can grow dynamically without requiring an empty slot in the bucket array.
* Works with different bucket collection implementations.

### 🖆 Disadvantages

* Additional memory is required for collection nodes or references.
* Long chains degrade lookup performance.
* Linked-list traversal can have poor cache locality.
* Rehashing requires redistributing existing entries.
* Poor hash distribution can cause worst-case linear operations.

# 🗁 Practical Applications

Separate chaining is useful in systems where efficient key-based retrieval and straightforward deletion are important.

Common applications include:

* Symbol tables in compilers.
* In-memory caches.
* Database indexing structures.
* Key-value storage.
* Configuration lookup systems.
* Runtime data structures.
* Application-level lookup tables.

The exact implementation used by a language runtime or library may differ from a textbook separate-chaining implementation.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Hash Table Using Linked Lists.
* Insert Multiple Keys into the Same Bucket.
* Search for an Entry in a Chain.
* Delete the First Node in a Chain.
* Delete the Last Node in a Chain.
* Calculate the Load Factor.

### 🖆 Intermediate

* Implement Automatic Resizing.
* Rehash Existing Entries.
* Implement an Array-Based Chaining Structure.
* Track Chain Lengths.
* Find the Longest Chain.
* Measure Average Chain Length.

### 🖆 Advanced

* Implement a Generic Separate-Chaining Hash Map.
* Compare Linked-List and Array-Based Chaining.
* Implement Bucket Treeification.
* Analyze Collision Distribution.
* Benchmark Lookup Performance at Different Load Factors.
* Design a Hash Table for Adversarial Input.

# 🗁 Summary

Separate chaining is a collision-handling technique that stores multiple entries in a collection associated with each hash table bucket.

Important takeaways:

* Each bucket maintains an independent chain.
* Colliding keys are stored together instead of overwriting one another.
* Linked lists and arrays are common bucket implementations.
* Insertion, searching, and deletion operate on the relevant chain.
* The load factor can exceed one.
* Resizing and rehashing redistribute existing entries.
* Expected operation complexity is O(1) when hashing and distribution are suitable and the load factor remains bounded.
* Worst-case lookup, insertion, and deletion can degrade to O(n).
* Separate chaining trades additional memory for flexible collision handling.

Understanding separate chaining provides a foundation for studying open addressing, where entries are stored directly in the hash table rather than in separate bucket collections.
