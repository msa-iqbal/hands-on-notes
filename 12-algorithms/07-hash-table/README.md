# Hash Table

A **Hash Table** is a data structure that stores information using key-value pairs and provides efficient insertion, lookup, and deletion operations.

It uses a hash function to convert a key into an index in an underlying array.

This allows the data structure to locate values without searching through every stored element.

Hash tables are widely used in software development because they provide average-case O(1) lookup, insertion, and deletion under suitable assumptions.

Common applications include:

* Dictionaries and maps.
* Caching systems.
* Database indexing.
* Symbol tables in compilers.
* Counting frequencies.
* Duplicate detection.
* Session management.
* Configuration storage.
* Fast data lookup.

### 🖆 Learning Objectives

By the end of this section, you should understand:

* Hash table fundamentals.
* Keys and values.
* Hash functions.
* Hash collisions.
* Collision resolution techniques.
* Chaining and open addressing.
* Hash maps and hash sets.
* Time and space complexity.
* Practical hash table applications.

# 🗁 Hash Table Structure

A hash table stores data as key-value pairs.

Each key is processed by a hash function to determine where its associated value should be stored.

For example:

```text
Key          Value

"name"       "Alex"
"age"        25
"city"       "London"
"role"       "Developer"
```

The hash function converts each key into an array index.

```mermaid
flowchart TD
    A["Key"] --> B["Hash Function"]
    B --> C["Array Index"]
    C --> D["Store or Retrieve Value"]
```

### 🖆 Example

Suppose a hash function maps the key `"name"` to index `3`.

```text
Index       Value
-------------------------
0           Empty
1           Empty
2           Empty
3           "Alex"
4           Empty
5           Empty
```

When the same key is searched again, the hash function calculates index `3`, allowing the value to be retrieved efficiently.

# 🗁 Hash Table vs Other Data Structures

| Feature | Array | Linked List | Hash Table |
|---|---|---|---|
| Access by Index | O(1) | O(n) | Not index-oriented |
| Search by Value | O(n) | O(n) | O(1) average by key |
| Insert | Depends on position | O(1) at known position | O(1) average |
| Delete | Depends on position | O(1) at known node | O(1) average |
| Ordering | Indexed order | Sequential order | No inherent ordering |
| Storage | Contiguous or dynamic | Node-based | Buckets or slots |

Hash tables are especially effective when data must be accessed by a unique key.

# 🗁 Hash Table Operations

### 🖆 Insert

Adds a key-value pair to the hash table.

If the key already exists, many map implementations replace its associated value.

### 🖆 Search

Uses the key's hash value to locate its associated value.

### 🖆 Update

Changes the value associated with an existing key.

### 🖆 Delete

Removes a key-value pair from the hash table.

### 🖆 Contains Key

Checks whether a key exists.

### 🖆 Get

Returns the value associated with a key.

### 🖆 Size

Returns the number of stored key-value pairs.

# 🗁 Hash Table Advantages and Limitations

### 🖆 Advantages

* Average-case O(1) insertion.
* Average-case O(1) lookup.
* Average-case O(1) deletion.
* Efficient key-based access.
* Useful for frequency counting.
* Supports fast duplicate detection.
* Suitable for implementing caches and dictionaries.

### 🖆 Limitations

* Hash collisions must be handled.
* Performance depends on hash function quality.
* Worst-case operations can take O(n).
* Resizing may require rehashing.
* Additional memory is required for buckets or unused slots.
* Standard hash tables do not guarantee sorted key order.

# 🗁 Hash Table Section Roadmap

This section covers hash tables from fundamental concepts to practical problem-solving.

| Directory | Topics |
|---|---|
| `01-hash-table-fundamentals/` | Hash table structure and basic operations |
| `02-hash-functions/` | Hashing algorithms and hash distribution |
| `03-collision-handling/` | Collision detection and resolution |
| `04-chaining/` | Separate chaining implementation |
| `05-open-addressing/` | Linear probing, quadratic probing, and double hashing |
| `06-hash-map/` | Key-value map implementation and operations |
| `07-hash-set/` | Unique-value storage and set operations |
| `08-hash-table-problems/` | Common algorithmic problems and patterns |

# 🗁 Hash Table Learning Path

```mermaid
flowchart TD
    A["Hash Table Fundamentals"] --> B["Hash Functions"]
    B --> C["Collision Handling"]
    C --> D["Chaining"]
    C --> E["Open Addressing"]
    D --> F["Hash Map"]
    E --> F
    F --> G["Hash Set"]
    G --> H["Hash Table Problems"]
```

# 🗁 Prerequisites

Before studying hash tables, it is helpful to understand:

* Arrays.
* Dynamic arrays.
* Linked lists.
* Basic functions.
* Key-value data structures.
* Time and space complexity.
* Basic mathematical modulo operations.

# 🗁 Summary

A hash table is a key-value data structure that uses a hash function to determine where data should be stored.

Important takeaways:

* A hash function converts keys into array indices.
* Hash tables provide average-case O(1) lookup, insertion, and deletion.
* Different keys can produce the same index.
* These collisions require dedicated resolution techniques.
* Chaining and open addressing are common collision-handling strategies.
* Hash maps store key-value pairs.
* Hash sets store unique values.
* Hash tables are fundamental to efficient lookup and data processing.

Understanding hash tables provides the foundation for dictionaries, sets, caching systems, and many important algorithmic techniques.
