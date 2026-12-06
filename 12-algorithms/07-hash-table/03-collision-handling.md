# Collision Handling

A **Hash Collision** occurs when two or more different keys produce the same hash value or map to the same bucket index in a hash table.

Collisions are unavoidable in practical hash tables because the number of possible keys is generally much larger than the number of available buckets.

A hash table must therefore implement a collision-handling strategy to store and retrieve entries correctly.

The two most common approaches are:

* **Separate Chaining:** Store multiple entries in the same bucket using a collection.
* **Open Addressing:** Store entries directly within the table and search for another available slot when a collision occurs.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What hash collisions are.
* Why collisions occur.
* The difference between hash-value and bucket-index collisions.
* How collisions affect performance.
* Common collision-handling strategies.
* Load factor and collision probability.
* Collision handling in practical hash tables.
* Security implications of excessive collisions.

# 🗁 What Is a Hash Collision?

A collision occurs when different keys map to the same bucket.

Suppose a hash table has five buckets and uses this hash function:

$$
index = key \bmod 5
$$

Consider the following keys:

```text
Key 10 → 10 % 5 = 0
Key 15 → 15 % 5 = 0
Key 20 → 20 % 5 = 0
Key 25 → 25 % 5 = 0
```

All four keys map to bucket index `0`.

This is a collision.

### 🖆 Collision Visualization

```mermaid
flowchart TD
    A["Key: 10"] --> H["Hash Function"]
    B["Key: 15"] --> H
    C["Key: 20"] --> H
    D["Key: 25"] --> H
    H --> I["Bucket Index: 0"]
    I --> T["Hash Table Bucket 0"]
```

### 🖆 Hash Value Collision vs Bucket Collision

These concepts are related but not identical.

**Hash value collision:**

Two different keys produce exactly the same hash value.

```text
hash("cat") = 312
hash("act") = 312
```

**Bucket collision:**

Two different hash values map to the same bucket index because the table has limited capacity.

```text
Hash Value A: 312
Hash Value B: 412

Capacity: 100

312 % 100 = 12
412 % 100 = 12
```

Both keys map to bucket index `12`.

A bucket collision can happen even when the original hash values are different.

# 🗁 Why Collisions Occur

Collisions occur because hash functions map a large input space into a limited output space.

For example:

```text
Possible Keys:  Unlimited or extremely large
Hash Values:    0 to 999
Bucket Count:   100
```

Many different keys must share the available hash values or buckets.

### 🖆 Pigeonhole Principle

The pigeonhole principle states that if more items are placed into fewer containers, at least one container must contain more than one item.

Applied to hash tables:

* Keys represent items.
* Buckets represent containers.
* When the number of keys exceeds the number of buckets, at least one bucket must contain multiple keys.

Therefore, collisions cannot be completely eliminated by ordinary finite hash table indexing.

### 🖆 Poor Hash Function Distribution

A weak hash function can create unnecessary collisions.

Example:

```typescript
function weakHash(key: string): number {
  return key.length;
}
```

Consider:

```text
"cat"   → 3
"dog"   → 3
"sun"   → 3
"tree"  → 4
"book"  → 4
```

Different strings with equal lengths produce the same hash value.

This hash function ignores most information contained in the keys.

### 🖆 Limited Table Capacity

Even a reasonable hash function can produce bucket collisions when the table has a small capacity.

Example:

```text
Hash Values:
12, 22, 32, 42, 52

Capacity:
10

Bucket Index:
2, 2, 2, 2, 2
```

The keys have different hash values, but all map to the same bucket.

# 🗁 Collision Handling Techniques

Hash tables use different strategies to manage collisions.

### 🖆 Separate Chaining

Separate chaining stores multiple entries in the same bucket.

Each bucket contains a collection of entries, commonly implemented as a linked list or another suitable structure.

Example:

```text
Bucket 0 → [10] → [15] → [20] → null
Bucket 1 → [11] → null
Bucket 2 → [12] → [17] → null
Bucket 3 → null
Bucket 4 → [14] → null
```

When a new key maps to an occupied bucket, the entry is added to that bucket's collection.

**Advantages:**

* Simple collision handling.
* Multiple entries can occupy the same bucket.
* Deletion is relatively straightforward.
* The number of stored entries can exceed the bucket count.

**Disadvantages:**

* Requires additional memory for collection nodes or references.
* Poor distribution can create long chains.
* Cache locality may be worse than array-based storage.

Separate chaining is covered in detail in the upcoming `04-chaining.md` document.

### 🖆 Open Addressing

Open addressing stores all entries directly within the hash table's underlying array.

When a collision occurs, the algorithm searches for another available slot according to a probing strategy.

Common probing methods include:

* Linear probing.
* Quadratic probing.
* Double hashing.

Example:

```text
Initial Position: 2

Bucket 2 → Occupied
Bucket 3 → Occupied
Bucket 4 → Empty

Insert into Bucket 4
```

**Advantages:**

* Does not require separate linked-list nodes.
* Can provide good cache locality.
* Uses a contiguous table structure.

**Disadvantages:**

* Performance can degrade as the table becomes full.
* Deletion requires special handling.
* Resizing and rehashing can be expensive.

Open addressing is covered in detail in `05-open-addressing.md`.

### 🖆 Comparison

| Feature | Separate Chaining | Open Addressing |
|---|---|---|
| Storage | Bucket collections | Table slots |
| Collision handling | Store multiple entries in one bucket | Probe for another slot |
| Extra node memory | Usually required | Not required |
| Load factor | Can exceed 1 | Must remain below 1 |
| Deletion | Relatively straightforward | Requires special handling |
| Cache locality | Often lower | Often higher |
| Full table behavior | Can continue inserting with available memory | Must resize before all slots are occupied |

# 🗁 Collision Handling Workflow

A hash table first calculates a bucket index and then determines how to handle an occupied bucket.

### 🖆 General Insertion Workflow

```mermaid
flowchart TD
    A["Receive Key and Value"] --> B["Calculate Hash"]
    B --> C["Calculate Bucket Index"]
    C --> D{"Bucket Available?"}
    D -->|Yes| E["Insert Entry"]
    D -->|No| F["Collision Detected"]
    F --> G{"Collision Strategy"}
    G -->|Chaining| H["Add to Bucket Collection"]
    G -->|Open Addressing| I["Probe for Another Slot"]
    H --> J["Insertion Complete"]
    I --> J
    E --> J
```

### 🖆 Lookup Workflow

A lookup operation must identify the correct key, not merely the bucket.

For separate chaining:

1. Calculate the bucket index.
2. Access the bucket collection.
3. Examine entries in that collection.
4. Compare the stored keys with the requested key.
5. Return the associated value when a matching key is found.

For open addressing:

1. Calculate the initial bucket index.
2. Examine the corresponding slot.
3. Compare the stored key.
4. Follow the probing sequence if necessary.
5. Stop when the key is found or an appropriate termination condition is reached.

A matching hash value alone does not prove that two keys are equal.

# 🗁 Load Factor

The **Load Factor** measures how full a hash table is relative to its capacity.

It is calculated using:

$$
\alpha = \frac{n}{m}
$$

Where:

* \(n\) is the number of stored entries.
* \(m\) is the number of available buckets or slots.
* \(\alpha\) is the load factor.

Example:

```text
Stored Entries:  75
Table Capacity:  100

Load Factor = 75 / 100
            = 0.75
            = 75%
```

### 🖆 Load Factor in Separate Chaining

In separate chaining, the load factor can exceed `1`.

Example:

```text
Entries:  150
Buckets:  100

Load Factor = 1.5
```

This means the table stores an average of 1.5 entries per bucket.

A higher load factor generally increases the expected number of entries examined in bucket collections.

### 🖆 Load Factor in Open Addressing

Open addressing requires at least one empty slot for ordinary unsuccessful-search termination and insertion.

Therefore:

$$
0 \leq \alpha < 1
$$

As the load factor approaches `1`, finding an empty slot generally becomes more expensive.

Implementations commonly resize before the table becomes completely full.

# 🗁 Collision Probability

The probability of collisions increases as more keys are inserted into a fixed-size hash space.

This behavior can be explained using the birthday paradox.

### 🖆 Birthday Paradox

The birthday paradox demonstrates that collisions become surprisingly likely even when the number of possible outputs is relatively large.

For a uniformly distributed hash function with \(m\) possible bucket indices and \(n\) independently hashed keys, the approximate probability of at least one bucket collision is:

$$
P(\text{collision}) \approx
1 - e^{-\frac{n(n-1)}{2m}}
$$

This approximation is useful when \(n\) is relatively small compared with \(m\).

For example, when inserting approximately 50 keys into 365 possible buckets, the probability of at least one collision is already substantial.

The exact probability depends on the independence and uniformity assumptions.

### 🖆 Expected Collisions

If \(n\) keys are independently and uniformly distributed among \(m\) buckets, the expected number of colliding pairs is:

$$
E[\text{colliding pairs}] =
\frac{n(n-1)}{2m}
$$

This measures the expected number of key pairs that share a bucket, not necessarily the number of occupied buckets containing collisions.

# 🗁 Collision Handling Performance

Collision handling directly influences hash table performance.

### 🖆 Separate Chaining Complexity

Assuming uniform distribution and a suitable hash function:

| Operation | Expected Complexity | Worst Case |
|---|---:|---:|
| Insert | O(1) | O(n) |
| Search | O(1 + α) | O(n) |
| Delete | O(1 + α) | O(n) |

Here, \(\alpha\) is the load factor.

The expected complexity of search is commonly expressed as O(1) when the load factor is maintained at a bounded constant.

### 🖆 Open Addressing Complexity

Under suitable hashing assumptions and a controlled load factor:

| Operation | Expected Complexity | Worst Case |
|---|---:|---:|
| Insert | O(1) | O(n) |
| Search | O(1) | O(n) |
| Delete | O(1) | O(n) |

As the table becomes more occupied, the expected number of probes increases.

The actual performance depends on the probing strategy and key distribution.

### 🖆 Factors Affecting Performance

Important factors include:

* Hash function quality.
* Number of stored entries.
* Table capacity.
* Load factor.
* Collision-handling strategy.
* Key comparison cost.
* Memory layout.
* Frequency of insertions and deletions.

# 🗁 Collision Handling in TypeScript

The following example demonstrates the basic concept of separate chaining using arrays.

```typescript
type Entry<K, V> = {
  key: K;
  value: V;
};

class ChainedHashTable<K, V> {
  private buckets: Entry<K, V>[][];
  private readonly capacity: number;

  constructor(capacity = 10) {
    if (!Number.isSafeInteger(capacity) || capacity <= 0) {
      throw new Error("Capacity must be a positive safe integer");
    }

    this.capacity = capacity;
    this.buckets = Array.from(
      { length: capacity },
      () => []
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

  set(key: string, value: V): void {
    const index = this.hash(key);
    const bucket = this.buckets[index];

    for (const entry of bucket) {
      if (entry.key === key) {
        entry.value = value;
        return;
      }
    }

    bucket.push({ key, value });
  }

  get(key: string): V | undefined {
    const index = this.hash(key);
    const bucket = this.buckets[index];

    for (const entry of bucket) {
      if (entry.key === key) {
        return entry.value;
      }
    }

    return undefined;
  }

  has(key: string): boolean {
    const index = this.hash(key);
    const bucket = this.buckets[index];

    return bucket.some(entry => entry.key === key);
  }

  delete(key: string): boolean {
    const index = this.hash(key);
    const bucket = this.buckets[index];

    const entryIndex = bucket.findIndex(
      entry => entry.key === key
    );

    if (entryIndex === -1) {
      return false;
    }

    bucket.splice(entryIndex, 1);
    return true;
  }
}
```

Usage:

```typescript
const table = new ChainedHashTable<number>(5);

table.set("apple", 100);
table.set("banana", 200);
table.set("orange", 300);

console.log(table.get("apple"));
// 100

console.log(table.has("banana"));
// true

console.log(table.delete("orange"));
// true

console.log(table.get("orange"));
// undefined
```

The example demonstrates collision handling through bucket collections.

Its hash function is intentionally simple and is suitable for learning rather than security-sensitive or production use.

The implementation also uses string keys and strict equality. A general-purpose implementation supporting arbitrary key types needs an explicit hashing and equality strategy.

# 🗁 Security Considerations

Collision handling is also important for application security.

An attacker may intentionally provide keys that map to the same bucket.

This can cause excessive collision chains or probing sequences.

### 🖆 Hash Flooding

Hash flooding is an attack in which an attacker supplies many keys that produce collisions.

For a hash table using separate chaining:

```text
Bucket 0:
  Key A
  Key B
  Key C
  Key D
  Key E
  ...
```

If many entries accumulate in one bucket, lookup performance can degrade from expected constant time to linear time.

### 🖆 Defensive Techniques

Common defensive measures include:

* Use well-designed hash functions.
* Use randomized or keyed hashing when appropriate.
* Monitor load factor.
* Resize tables when necessary.
* Limit untrusted input sizes.
* Avoid predictable hashing strategies in exposed services.
* Use established runtime and library implementations.

SipHash is an example of a keyed hash function designed to help protect hash tables against collision-based denial-of-service attacks.

# 🗁 Practice Problems

### 🖆 Beginner

* Identify Hash Collisions.
* Calculate Bucket Indexes for Multiple Keys.
* Explain Why Collisions Are Unavoidable.
* Compare Hash Value Collisions and Bucket Collisions.
* Calculate Load Factor.
* Implement a Simple Collision Detector.

### 🖆 Intermediate

* Implement Separate Chaining.
* Implement a Hash Table with Linear Probing.
* Measure Collision Frequency.
* Compare Collision Handling Strategies.
* Simulate Different Load Factors.
* Analyze Hash Table Performance.

### 🖆 Advanced

* Implement a Hash Distribution Analyzer.
* Simulate Birthday-Paradox Collision Probability.
* Investigate Hash Flooding.
* Design a Collision-Resistant Hashing Strategy for Untrusted Inputs.
* Benchmark Separate Chaining Against Open Addressing.
* Analyze Collision Behavior Under Different Key Distributions.

# 🗁 Summary

Collision handling is a fundamental part of hash table design.

Important takeaways:

* A collision occurs when different keys map to the same bucket.
* Hash value collisions and bucket collisions are different.
* Collisions are unavoidable when mapping large input spaces into finite output spaces.
* Separate chaining stores multiple entries in bucket collections.
* Open addressing searches for alternative available slots.
* Load factor measures table occupancy.
* Poor distribution and high load factors can degrade performance.
* Hash table operations can degrade to O(n) in the worst case.
* Hash flooding can exploit predictable or weak hashing strategies.

Understanding collision handling provides the foundation for studying separate chaining and its implementation in detail.
