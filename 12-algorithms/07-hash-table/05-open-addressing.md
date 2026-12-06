# Open Addressing

**Open Addressing** is a collision-handling technique in which all key-value entries are stored directly inside the hash table's underlying array.

When a collision occurs, the hash table searches for another available slot using a probing strategy.

Unlike separate chaining, open addressing does not maintain separate linked lists or collections for individual buckets.

Common open-addressing techniques include:

* Linear Probing.
* Quadratic Probing.
* Double Hashing.

Open addressing is widely used in hash table implementations because it provides compact storage and can offer good cache locality.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What open addressing is.
* How probing resolves collisions.
* Linear probing.
* Quadratic probing.
* Double hashing.
* Searching and deletion.
* Clustering problems.
* Load factor requirements.
* Resizing and rehashing.
* Open-addressing implementation in TypeScript.
* Time and space complexity.

# 🗁 What Is Open Addressing?

Open addressing stores every entry directly in the hash table array.

When two keys map to the same index, the hash table searches for another available position.

Consider a table with seven slots.

```text
Capacity: 7

Index:  0    1    2    3    4    5    6
       [ ]  [ ]  [ ]  [ ]  [ ]  [ ]  [ ]
```

Suppose the hash function is:

\[
h(key) = key \bmod 7
\]

Insert the following keys:

```text
10 % 7 = 3
17 % 7 = 3
24 % 7 = 3
```

All three keys initially map to index `3`.

With linear probing, the table searches subsequent slots.

```text
Index:  0    1    2    3    4    5    6
       [ ]  [ ]  [ ]  [10] [17] [24] [ ]
```

The entries occupy different positions despite having the same initial hash index.

### 🖆 Open Addressing Structure

```mermaid
flowchart TD
    A["Insert Key"] --> B["Calculate Initial Index"]
    B --> C{"Slot Available?"}
    C -->|Yes| D["Store Entry"]
    C -->|No| E["Apply Probing Strategy"]
    E --> F["Calculate Next Index"]
    F --> C
    D --> G["Insertion Complete"]
```

# 🗁 Probing

**Probing** is the process of searching for an available table slot when the initial bucket is occupied.

A probing strategy determines the order in which alternative slots are examined.

A valid probing sequence must be designed so that insertion and lookup follow compatible rules.

### 🖆 Linear Probing

Linear probing checks consecutive positions until it finds an available slot.

The formula is:

\[
h_i(key) = (h(key) + i) \bmod m
\]

Where:

* \(h(key)\) is the initial hash index.
* \(i\) is the probe number, starting from zero.
* \(m\) is the table capacity.

Example:

```text
Initial Index: 3

Probe 0 → Index 3
Probe 1 → Index 4
Probe 2 → Index 5
Probe 3 → Index 6
Probe 4 → Index 0
```

If index `3` is occupied, the algorithm checks index `4`, then `5`, and so on.

#### Linear Probing Example

```text
Capacity: 7

Insert 10:
10 % 7 = 3

Insert 17:
17 % 7 = 3
3 occupied → 4 available

Insert 24:
24 % 7 = 3
3 occupied → 4 occupied → 5 available
```

Final table:

```text
Index:  0    1    2    3    4    5    6
       [ ]  [ ]  [ ]  [10] [17] [24] [ ]
```

#### Linear Probing Visualization

```mermaid
flowchart TD
    A["Initial Index: 3"] --> B{"Index 3 Available?"}
    B -->|Yes| C["Insert at 3"]
    B -->|No| D["Check Index 4"]
    D --> E{"Index 4 Available?"}
    E -->|Yes| F["Insert at 4"]
    E -->|No| G["Check Next Index"]
    G --> H["Continue Until Empty Slot"]
```

#### Advantages

* Simple implementation.
* Efficient memory usage.
* Good cache locality.
* No additional linked-list nodes.

#### Disadvantages

* Causes primary clustering.
* Performance degrades as the table fills.
* Deletion requires special handling.

### 🖆 Quadratic Probing

Quadratic probing uses a quadratic function to calculate alternative positions.

A common formula is:

\[
h_i(key) = (h(key) + c_1i + c_2i^2) \bmod m
\]

Where:

* \(h(key)\) is the initial index.
* \(i\) is the probe number.
* \(c_1\) and \(c_2\) are constants.
* \(m\) is the table capacity.

A simplified version is:

\[
h_i(key) = (h(key) + i^2) \bmod m
\]

Example:

```text
Initial Index: 3

Probe 0 → (3 + 0²) % 7 = 3
Probe 1 → (3 + 1²) % 7 = 4
Probe 2 → (3 + 2²) % 7 = 0
Probe 3 → (3 + 3²) % 7 = 5
```

The sequence is:

```text
3 → 4 → 0 → 5 → ...
```

Unlike linear probing, the positions are not consecutive.

#### Quadratic Probing Visualization

```mermaid
flowchart TD
    A["Initial Index"] --> B["Calculate Quadratic Offset"]
    B --> C["Check Candidate Slot"]
    C --> D{"Slot Available?"}
    D -->|Yes| E["Insert Entry"]
    D -->|No| F["Increase Probe Number"]
    F --> B
```

#### Advantages

* Reduces primary clustering.
* Spreads probes across the table.
* Can improve performance compared with linear probing for some workloads.

#### Disadvantages

* May cause secondary clustering.
* Does not necessarily visit every table slot.
* Requires careful selection of table capacity and constants.
* May fail to find an empty slot even when one exists.

Quadratic probing must use a probing configuration that provides the required coverage for the chosen table capacity and load factor.

### 🖆 Double Hashing

Double hashing uses two hash functions to calculate the probing sequence.

The formula is:

\[
h_i(key) =
(h_1(key) + i \times h_2(key)) \bmod m
\]

Where:

* \(h_1(key)\) calculates the initial index.
* \(h_2(key)\) calculates the step size.
* \(i\) is the probe number.
* \(m\) is the table capacity.

Example:

```text
Capacity: 7

h1(key) = key % 7
h2(key) = 1 + (key % 5)
```

For key `10`:

```text
h1(10) = 3
h2(10) = 1

Probe 0 → (3 + 0 × 1) % 7 = 3
Probe 1 → (3 + 1 × 1) % 7 = 4
Probe 2 → (3 + 2 × 1) % 7 = 5
```

For another key, the step size may be different.

#### Double Hashing Visualization

```mermaid
flowchart TD
    A["Input Key"] --> B["First Hash Function"]
    A --> C["Second Hash Function"]
    B --> D["Initial Index"]
    C --> E["Probe Step Size"]
    D --> F["Calculate Probe Position"]
    E --> F
    F --> G{"Slot Available?"}
    G -->|Yes| H["Insert Entry"]
    G -->|No| I["Increase Probe Number"]
    I --> F
```

#### Advantages

* Reduces primary clustering.
* Reduces secondary clustering compared with simpler probing methods.
* Can provide good distribution when both hash functions are suitable.

#### Disadvantages

* Requires two hash calculations.
* More complex than linear probing.
* The step size must be relatively prime to the table capacity to guarantee that every slot can be visited.

For a prime table capacity, a nonzero step smaller than the capacity is relatively prime to it.

# 🗁 Comparison of Probing Techniques

| Feature | Linear Probing | Quadratic Probing | Double Hashing |
|---|---|---|---|
| Probe sequence | Consecutive positions | Quadratic offsets | Hash-derived step |
| Primary clustering | Yes | Reduced | Reduced |
| Secondary clustering | Yes | Yes | Greatly reduced |
| Implementation | Simple | Moderate | More complex |
| Cache locality | Usually good | Less predictable | Less predictable |
| Coverage | Full with linear probing | Depends on parameters | Depends on step size and capacity |

### 🖆 Primary Clustering

Primary clustering occurs when consecutive occupied slots form large groups.

Linear probing can create these groups because new collisions tend to extend existing clusters.

```text
Index:  0    1    2    3    4    5    6    7
       [ ]  [A]  [B]  [C]  [D]  [E]  [ ]  [ ]
```

A new key mapping to any position inside this cluster may need to probe through several occupied slots.

### 🖆 Secondary Clustering

Secondary clustering occurs when keys with the same initial hash index follow the same probing sequence.

Quadratic probing can reduce primary clustering, but keys with the same initial index still follow identical probe positions.

Double hashing reduces this problem by allowing different keys to have different step sizes.

# 🗁 Searching in Open Addressing

Searching must follow the same probing sequence used during insertion.

The algorithm examines slots until:

* The requested key is found.
* An empty slot proves that the key is not present.
* The complete probing sequence has been exhausted.

Example:

```text
Index:  0    1    2    3    4    5    6
       [ ]  [ ]  [ ]  [10] [17] [24] [ ]

Search Key: 24

Check index 3 → 10
Check index 4 → 17
Check index 5 → 24

Result: Found
```

### 🖆 Search Workflow

```mermaid
flowchart TD
    A["Search Key"] --> B["Calculate Initial Index"]
    B --> C["Inspect Current Slot"]
    C --> D{"Key Matches?"}
    D -->|Yes| E["Return Value"]
    D -->|No| F{"Slot Is Never Used?"}
    F -->|Yes| G["Return Not Found"]
    F -->|No| H["Calculate Next Probe"]
    H --> C
```

A search must not stop at a deleted slot because a key may have been inserted farther along the same probing sequence.

# 🗁 Deletion in Open Addressing

Deletion is more complicated than in separate chaining.

Suppose the table contains:

```text
Index:  0    1    2    3    4    5
       [ ]  [ ]  [ ]  [10] [17] [24]
```

All three keys were inserted using linear probing.

If key `17` is removed by simply marking index `4` as empty, searching for key `24` may stop at index `4` and incorrectly report that the key does not exist.

This happens because `24` was inserted after probing through index `4`.

### 🖆 Tombstones

A **Tombstone** is a special marker indicating that an entry was deleted but the slot must remain part of the probing sequence.

The table distinguishes three slot states:

| State | Meaning |
|---|---|
| Empty | Slot has never been occupied |
| Occupied | Slot contains an entry |
| Deleted | Slot previously contained an entry |

Example:

```text
Before Deletion:

Index:  3    4    5
       [10] [17] [24]

After Deletion:

Index:  3    4       5
       [10] [DELETED] [24]
```

A search continues through a deleted slot.

An insertion may reuse a tombstone, but it must first ensure that an equal key does not already exist later in the probe sequence.

### 🖆 Tombstone Workflow

```mermaid
flowchart TD
    A["Search or Insert"] --> B["Inspect Slot"]
    B --> C{"Slot State?"}
    C -->|Occupied| D["Compare Key"]
    C -->|Deleted| E["Continue Probing or Remember Slot"]
    C -->|Empty| F["Stop Search or Insert"]
    D --> G{"Key Matches?"}
    G -->|Yes| H["Return or Update"]
    G -->|No| B
    E --> B
```

# 🗁 Load Factor in Open Addressing

The load factor measures the proportion of occupied slots.

\[
\alpha = \frac{n}{m}
\]

Where:

* \(n\) is the number of occupied entries.
* \(m\) is the table capacity.

Open addressing requires:

\[
0 \leq \alpha < 1
\]

A table cannot accept a new entry when every slot is occupied.

### 🖆 Effect of Load Factor

As the table becomes more occupied, finding an empty slot generally requires more probes.

| Load Factor | Occupancy |
|---:|---|
| 0.25 | 25% |
| 0.50 | 50% |
| 0.70 | 70% |
| 0.80 | 80% |
| 0.90 | 90% |

A practical implementation usually resizes before reaching a very high load factor.

Tombstones also matter: a table can have relatively few live entries but still require many probes because deleted slots interrupt probing sequences.

# 🗁 Resizing and Rehashing

When the load factor exceeds a configured threshold, an open-addressing hash table generally allocates a larger array.

All existing entries must then be inserted again using the new capacity.

This process is called rehashing.

### 🖆 Resizing Process

```mermaid
flowchart TD
    A["Insert Entry"] --> B["Calculate Load Factor"]
    B --> C{"Threshold Exceeded?"}
    C -->|No| D["Finish"]
    C -->|Yes| E["Create Larger Table"]
    E --> F["Reinsert Existing Entries"]
    F --> G["Recalculate Hash Positions"]
    G --> H["Replace Old Table"]
    H --> D
```

Rehashing is O(n) expected for n entries under suitable hashing assumptions.

Geometric resizing, such as doubling capacity, helps achieve amortized efficient insertion.

# 🗁 TypeScript Implementation

The following implementation demonstrates a hash map using linear probing.

It supports:

* String keys.
* Generic values.
* Insertion and updating.
* Searching.
* Membership checks.
* Deletion with tombstones.
* Automatic resizing.
* Reusing deleted slots.

### 🖆 Define the Slot Structure

```typescript
type HashEntry<V> = {
  key: string;
  value: V;
};

type Slot<V> =
  | HashEntry<V>
  | null
  | undefined;
```

The slot states are:

* `null`: Never occupied.
* `undefined`: Deleted.
* `HashEntry`: Currently occupied.

### 🖆 Implement Linear Probing

```typescript
class LinearProbingHashMap<V> {
  private table: Slot<V>[];
  private count = 0;
  private deletedCount = 0;

  constructor(
    private capacity = 8,
    private readonly maxLoadFactor = 0.7
  ) {
    if (!Number.isSafeInteger(capacity) || capacity <= 0) {
      throw new Error("Capacity must be a positive safe integer");
    }

    if (
      !Number.isFinite(maxLoadFactor) ||
      maxLoadFactor <= 0 ||
      maxLoadFactor >= 1
    ) {
      throw new Error("Load factor must be between 0 and 1");
    }

    this.table = Array.from(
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
    const oldTable = this.table;

    this.capacity *= 2;
    this.table = Array.from(
      { length: this.capacity },
      () => null
    );

    this.count = 0;
    this.deletedCount = 0;

    for (const entry of oldTable) {
      if (entry !== null && entry !== undefined) {
        this.set(entry.key, entry.value);
      }
    }
  }

  set(key: string, value: V): void {
    if (
      (this.count + this.deletedCount + 1) /
        this.capacity >
      this.maxLoadFactor
    ) {
      this.resize();
    }

    const initialIndex = this.hash(key);
    let firstDeletedIndex = -1;

    for (let i = 0; i < this.capacity; i++) {
      const index = (initialIndex + i) % this.capacity;
      const entry = this.table[index];

      if (entry === null) {
        const targetIndex =
          firstDeletedIndex !== -1
            ? firstDeletedIndex
            : index;

        this.table[targetIndex] = { key, value };

        if (firstDeletedIndex !== -1) {
          this.deletedCount--;
        }

        this.count++;
        return;
      }

      if (entry === undefined) {
        if (firstDeletedIndex === -1) {
          firstDeletedIndex = index;
        }

        continue;
      }

      if (entry.key === key) {
        entry.value = value;
        return;
      }
    }

    if (firstDeletedIndex !== -1) {
      this.table[firstDeletedIndex] = { key, value };
      this.deletedCount--;
      this.count++;
      return;
    }

    this.resize();
    this.set(key, value);
  }

  get(key: string): V | undefined {
    const initialIndex = this.hash(key);

    for (let i = 0; i < this.capacity; i++) {
      const index = (initialIndex + i) % this.capacity;
      const entry = this.table[index];

      if (entry === null) {
        return undefined;
      }

      if (entry === undefined) {
        continue;
      }

      if (entry.key === key) {
        return entry.value;
      }
    }

    return undefined;
  }

  has(key: string): boolean {
    const initialIndex = this.hash(key);

    for (let i = 0; i < this.capacity; i++) {
      const index = (initialIndex + i) % this.capacity;
      const entry = this.table[index];

      if (entry === null) {
        return false;
      }

      if (entry === undefined) {
        continue;
      }

      if (entry.key === key) {
        return true;
      }
    }

    return false;
  }

  delete(key: string): boolean {
    const initialIndex = this.hash(key);

    for (let i = 0; i < this.capacity; i++) {
      const index = (initialIndex + i) % this.capacity;
      const entry = this.table[index];

      if (entry === null) {
        return false;
      }

      if (entry === undefined) {
        continue;
      }

      if (entry.key === key) {
        this.table[index] = undefined;
        this.count--;
        this.deletedCount++;
        return true;
      }
    }

    return false;
  }

  get size(): number {
    return this.count;
  }

  get loadFactor(): number {
    return this.count / this.capacity;
  }

  get tombstoneCount(): number {
    return this.deletedCount;
  }

  get bucketCount(): number {
    return this.capacity;
  }
}
```

### 🖆 Usage Example

```typescript
const users = new LinearProbingHashMap<string>();

users.set("user-1", "Alice");
users.set("user-2", "Bob");
users.set("user-3", "Charlie");

console.log(users.get("user-1"));
// Alice

console.log(users.has("user-2"));
// true

users.delete("user-2");

console.log(users.has("user-2"));
// false

console.log(users.get("user-3"));
// Charlie
```

The example demonstrates tombstone-based deletion and linear probing.

The implementation uses a simple educational hash function. A production implementation should use an appropriate hash function and may need additional tombstone cleanup or compaction policies.

# 🗁 Complexity Analysis

Let:

* \(n\) = number of stored entries.
* \(m\) = table capacity.
* \(\alpha = n/m\) = load factor.
* \(k\) = key length.

### 🖆 Expected Complexity

Under suitable hashing assumptions and a controlled load factor:

| Operation | Expected Complexity |
|---|---:|
| Hash a string | O(k) |
| Insert | O(k + 1) |
| Search | O(k + 1) |
| Delete | O(k + 1) |
| Rehash | O(n + total key size) |

For fixed-size keys, insertion, searching, and deletion are commonly described as expected O(1).

### 🖆 Worst-Case Complexity

| Operation | Worst-Case Complexity |
|---|---:|
| Insert | O(k + n) |
| Search | O(k + n) |
| Delete | O(k + n) |
| Rehash | O(n + total key size) |

Poor hash distribution, clustering, or excessive tombstones can increase probe counts.

### 🖆 Space Complexity

| Component | Space Complexity |
|---|---:|
| Hash table array | O(m) |
| Stored entries | O(n) |
| Tombstone markers | O(m) maximum |
| Total | O(m) |

The table stores entries directly in its array, avoiding separate linked-list nodes.

# 🗁 Advantages and Disadvantages

### 🖆 Advantages

* Stores entries directly in the table.
* Avoids separate linked-list allocations.
* Provides good cache locality in many workloads.
* Uses a compact array-based structure.
* Supports efficient operations at controlled load factors.

### 🖆 Disadvantages

* Performance deteriorates as the table fills.
* Deletion requires tombstones or another careful strategy.
* Clustering can increase probe lengths.
* Resizing requires rehashing all entries.
* Open addressing requires at least one available slot for ordinary insertion.

# 🗁 Practical Applications

Open addressing is useful in systems that benefit from compact, array-based hash table storage.

Common application areas include:

* Runtime hash map implementations.
* In-memory caches.
* Compiler symbol tables.
* Embedded systems.
* High-performance lookup structures.
* Memory-sensitive applications.

Actual language runtime implementations vary, and JavaScript does not expose the internal probing strategy used by `Map` or `Set`.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement Linear Probing.
* Insert Multiple Colliding Keys.
* Search for a Key Using Probing.
* Delete an Entry Using Tombstones.
* Calculate the Load Factor.
* Detect a Full Hash Table.

### 🖆 Intermediate

* Implement Quadratic Probing.
* Implement Double Hashing.
* Compare Probing Sequences.
* Implement Automatic Resizing.
* Reuse Deleted Slots.
* Measure Average Probe Count.

### 🖆 Advanced

* Implement a Generic Open-Addressing Hash Map.
* Compare Linear Probing and Double Hashing.
* Analyze Primary and Secondary Clustering.
* Implement Tombstone Cleanup.
* Benchmark Different Load Factors.
* Design a Probing Strategy for a Specific Workload.

# 🗁 Summary

Open addressing is a collision-handling technique that stores all entries directly in a hash table array.

Important takeaways:

* Collisions are resolved by probing for another available slot.
* Linear probing checks consecutive positions.
* Quadratic probing uses quadratic offsets.
* Double hashing uses a second hash function to determine the probe step.
* Linear probing can cause primary clustering.
* Quadratic probing can cause secondary clustering.
* Double hashing can reduce both clustering problems.
* Deletion requires careful handling, commonly through tombstones.
* Open addressing requires a load factor below one.
* Expected operations can be O(1) with suitable hashing and controlled occupancy.
* Worst-case operations can degrade to O(n).

Understanding open addressing completes the foundational study of the two major collision-handling strategies: separate chaining and open addressing.
