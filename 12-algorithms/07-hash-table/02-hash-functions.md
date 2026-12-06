# Hash Functions

A **Hash Function** is an algorithm that converts an input key into a numerical value called a hash value or hash code.

Hash functions are essential to hash tables because they determine where entries are stored and how they are retrieved.

A good hash function distributes keys across the available buckets as evenly as possible, reducing collisions and maintaining efficient operations.

Hash functions are also used in cryptography, data integrity verification, digital signatures, and content identification. However, hash table hash functions and cryptographic hash functions have different requirements.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What hash functions are.
* How hash functions transform keys.
* The properties of a good hash function.
* Deterministic hashing and distribution.
* Common hash function techniques.
* String hashing.
* Hashing numeric and composite keys.
* Hash functions versus cryptographic hash functions.
* Hash function performance and complexity.
* Practical hash function implementation in TypeScript.

# 🗁 What Is a Hash Function?

A hash function maps an input of arbitrary or supported size to a fixed-size numerical output.

Conceptually:

\[
h(key) = hashValue
\]

For a hash table with a fixed capacity, the hash value is converted into a valid bucket index.

\[
index = h(key) \bmod capacity
\]

For example:

```text
Key:       42
Hash:      42
Capacity:  10

Index = 42 % 10
      = 2
```

The key maps to bucket index `2`.

### 🖆 Hash Function Workflow

```mermaid
flowchart TD
    A["Input Key"] --> B["Hash Function"]
    B --> C["Hash Value"]
    C --> D["Index Calculation"]
    D --> E["Bucket Index"]
    E --> F["Hash Table Storage"]
```

### 🖆 Hash Value vs Bucket Index

These terms describe different stages of the hashing process.

| Concept | Description |
|---|---|
| Input Key | Original key supplied to the hash function |
| Hash Value | Numerical output produced by the hash function |
| Table Capacity | Number of buckets or slots |
| Bucket Index | Valid storage position calculated from the hash value |

For example:

```text
Input Key:       "developer"
Hash Value:      928374
Table Capacity:  100

Bucket Index:    928374 % 100
                 74
```

The hash value is `928374`, while the bucket index is `74`.

# 🗁 Properties of a Good Hash Function

A hash function used by a hash table should have several important properties.

### 🖆 Deterministic

A hash function must produce the same result whenever it receives the same key under the same hashing configuration.

\[
h(key) = h(key)
\]

For example:

```text
hash("apple") = 12345
hash("apple") = 12345
```

If the same key produces different hashes during insertion and lookup, the hash table may not find its stored entry.

Determinism is essential for reliable retrieval.

### 🖆 Uniform Distribution

A good hash function should distribute keys relatively evenly across available buckets.

Poor distribution causes many keys to accumulate in a small number of buckets.

Consider a table with ten buckets.

Poor distribution:

```text
Bucket 0:  8 entries
Bucket 1:  0 entries
Bucket 2:  0 entries
Bucket 3:  0 entries
Bucket 4:  0 entries
Bucket 5:  0 entries
Bucket 6:  0 entries
Bucket 7:  0 entries
Bucket 8:  0 entries
Bucket 9:  0 entries
```

Better distribution:

```text
Bucket 0:  1 entry
Bucket 1:  1 entry
Bucket 2:  1 entry
Bucket 3:  1 entry
Bucket 4:  1 entry
Bucket 5:  1 entry
Bucket 6:  1 entry
Bucket 7:  1 entry
Bucket 8:  0 entries
Bucket 9:  1 entry
```

Better distribution generally reduces collision frequency.

### 🖆 Efficient Computation

A hash function should be inexpensive to calculate.

Hash tables commonly perform hashing during:

* Insertion.
* Lookup.
* Deletion.
* Updating.
* Membership checks.

An unnecessarily expensive hash function can reduce the performance benefit of using a hash table.

### 🖆 Consistent Key Handling

The hash function must follow the key's equality semantics.

If two keys are considered equal by the hash table, they must produce the same hash value.

Formally:

\[
a = b \Rightarrow h(a) = h(b)
\]

The reverse is not required:

\[
h(a) = h(b) \not\Rightarrow a = b
\]

Different keys can have identical hash values. This is a collision.

### 🖆 Good Collision Resistance

A hash function should avoid unnecessarily concentrating keys into the same bucket.

For ordinary hash tables, this means distributing expected application keys effectively.

It does not necessarily mean providing cryptographic collision resistance.

# 🗁 Common Hash Function Techniques

Different hash functions use different mathematical techniques to transform keys into numerical values.

### 🖆 Division Method

The division method calculates a hash using the remainder operator.

\[
h(key) = key \bmod capacity
\]

Example:

```text
Key:       37
Capacity:  10

Hash = 37 % 10
     = 7
```

TypeScript implementation:

```typescript
function divisionHash(
  key: number,
  capacity: number
): number {
  if (!Number.isSafeInteger(key)) {
    throw new Error("Key must be a safe integer");
  }

  if (!Number.isSafeInteger(capacity) || capacity <= 0) {
    throw new Error("Capacity must be a positive safe integer");
  }

  return ((key % capacity) + capacity) % capacity;
}

console.log(divisionHash(37, 10));
// 7

console.log(divisionHash(-7, 10));
// 3
```

The normalization handles negative keys correctly.

**Advantages:**

* Simple implementation.
* Fast computation.
* Suitable for basic numeric keys.

**Limitations:**

* Poor capacity choices can produce uneven distributions.
* Certain key patterns can create many collisions.
* Not suitable as a universal hashing strategy.

### 🖆 Multiplication Method

The multiplication method multiplies the key by a constant fractional value.

A common mathematical form is:

\[
h(k) = \lfloor m \times (kA \bmod 1) \rfloor
\]

Where:

* \(k\) is the key.
* \(m\) is the table capacity.
* \(A\) is a constant between zero and one.
* \(\lfloor x \rfloor\) means rounding down.
* \(kA \bmod 1\) represents the fractional part of the product.

Example:

```typescript
function multiplicationHash(
  key: number,
  capacity: number
): number {
  if (!Number.isSafeInteger(key)) {
    throw new Error("Key must be a safe integer");
  }

  if (!Number.isSafeInteger(capacity) || capacity <= 0) {
    throw new Error("Capacity must be positive");
  }

  const A = (Math.sqrt(5) - 1) / 2;

  const product = key * A;
  const fractionalPart = product - Math.floor(product);

  return Math.floor(capacity * fractionalPart);
}

console.log(multiplicationHash(42, 10));
```

The golden-ratio-related constant shown here is a common illustrative choice.

**Advantages:**

* Can distribute keys effectively for suitable inputs.
* Does not rely exclusively on a carefully selected prime table capacity.

**Limitations:**

* Floating-point arithmetic can introduce precision concerns.
* The quality depends on the constant and key distribution.
* Not automatically superior to other hashing methods.

### 🖆 Mid-Square Method

The mid-square method squares the key and extracts selected middle digits or bits.

Example:

```text
Key:       24
Square:    24 × 24 = 576
Middle:    7
```

The extracted middle portion can be used as the hash value.

Conceptual implementation:

```text
Key
 ↓
Square the Key
 ↓
Extract Middle Digits
 ↓
Hash Value
```

**Advantages:**

* Simple mathematical idea.
* Can mix information from different parts of a numeric key.

**Limitations:**

* Choosing the appropriate middle digits is important.
* Numeric overflow must be handled in real implementations.
* Not universally effective for all key distributions.

### 🖆 Folding Method

The folding method divides a large key into smaller sections and combines those sections.

Example:

```text
Key: 123456789

Sections:
123
456
789

Sum:
123 + 456 + 789 = 1368
```

The result can then be reduced to a valid table index.

```text
Hash = 1368 % 100
     = 68
```

**Advantages:**

* Useful for long numeric identifiers.
* Easy to understand and implement.

**Limitations:**

* Different keys may produce the same sum.
* Simple folding may lose information about digit positions.

# 🗁 String Hashing

Strings require a method for converting characters into a numerical hash value.

A string consists of characters represented internally using character codes or encoded data.

A simple approach is to combine character codes.

### 🖆 Character Code Hashing

JavaScript provides `charCodeAt()` to retrieve a UTF-16 code unit at a specified string position.

Example:

```typescript
const text = "cat";

for (let i = 0; i < text.length; i++) {
  console.log(text.charCodeAt(i));
}
```

Conceptual output:

```text
c → 99
a → 97
t → 116
```

A simple hash function can add these values:

\[
h(s) = \sum_{i=0}^{n-1} code(s_i)
\]

TypeScript implementation:

```typescript
function additiveStringHash(key: string): number {
  let hash = 0;

  for (let i = 0; i < key.length; i++) {
    hash += key.charCodeAt(i);
  }

  return hash;
}

console.log(additiveStringHash("cat"));
// 312
```

However, this function has a major weakness:

```text
"cat" = 99 + 97 + 116 = 312
"act" = 97 + 99 + 116 = 312
```

Different strings can produce the same hash.

The function ignores character order.

### 🖆 Polynomial Rolling Hash

A polynomial rolling hash combines character codes using a multiplier.

A common mathematical representation is:

\[
h(s) = \sum_{i=0}^{n-1} s_i \times p^{n-1-i}
\]

Where:

* \(s_i\) represents a character code.
* \(p\) is a chosen multiplier.
* \(n\) is the string length.

A practical implementation uses iterative multiplication:

\[
h_{i+1} = (h_i \times p + code(s_i)) \bmod M
\]

Where \(M\) is a chosen modulus.

TypeScript implementation:

```typescript
function polynomialHash(
  key: string,
  modulus = 1_000_000_007
): number {
  if (
    !Number.isSafeInteger(modulus) ||
    modulus <= 0
  ) {
    throw new Error("Modulus must be a positive safe integer");
  }

  const base = 31;
  let hash = 0;

  for (let i = 0; i < key.length; i++) {
    hash = (
      hash * base + key.charCodeAt(i)
    ) % modulus;
  }

  return hash;
}

console.log(polynomialHash("cat"));
console.log(polynomialHash("act"));
```

This function considers character order and generally provides better distribution than simple character addition.

However, collisions are still possible.

For production implementations, numeric precision and overflow behavior must be considered carefully. JavaScript's `number` type uses IEEE 754 floating-point arithmetic, so arithmetic involving sufficiently large intermediate integers can lose exactness.

### 🖆 FNV-1a Hashing

FNV-1a is a non-cryptographic hash function family commonly used for fast hashing.

Its general process is:

1. Start with an initial offset basis.
2. XOR the current hash with the next input byte.
3. Multiply by a fixed prime.
4. Repeat for every byte.

A 32-bit implementation can use JavaScript bitwise operations.

```typescript
function fnv1a32(key: string): number {
  let hash = 0x811c9dc5;

  for (let i = 0; i < key.length; i++) {
    const code = key.charCodeAt(i);

    hash ^= code & 0xff;
    hash = Math.imul(hash, 0x01000193);

    hash ^= code >>> 8;
    hash = Math.imul(hash, 0x01000193);
  }

  return hash >>> 0;
}

console.log(fnv1a32("hello"));
```

This implementation processes both bytes of each UTF-16 code unit in a consistent order. It is an illustrative UTF-16-based variant, not a byte-for-byte implementation of the standard FNV-1a over UTF-8 input.

FNV-1a is not cryptographically secure and should not be used for password hashing or security-sensitive integrity verification.

# 🗁 Hashing Different Key Types

A hash function must understand how to process the supported key type.

Different types require different hashing strategies.

### 🖆 Numeric Keys

Numeric keys can be hashed using arithmetic operations.

```typescript
function hashNumber(
  key: number,
  capacity: number
): number {
  if (!Number.isSafeInteger(key)) {
    throw new Error("Key must be a safe integer");
  }

  if (!Number.isSafeInteger(capacity) || capacity <= 0) {
    throw new Error("Invalid capacity");
  }

  return ((key % capacity) + capacity) % capacity;
}
```

### 🖆 String Keys

String keys can be processed character by character.

```typescript
function hashString(
  key: string,
  capacity: number
): number {
  if (!Number.isSafeInteger(capacity) || capacity <= 0) {
    throw new Error("Invalid capacity");
  }

  let hash = 0;

  for (let i = 0; i < key.length; i++) {
    hash = (
      hash * 31 + key.charCodeAt(i)
    ) % capacity;
  }

  return hash;
}
```

### 🖆 Composite Keys

A composite key contains multiple values.

For example:

```typescript
type UserKey = {
  tenantId: number;
  userId: number;
};
```

A hash function can combine the fields:

```typescript
function hashUserKey(
  key: UserKey,
  capacity: number
): number {
  if (!Number.isSafeInteger(capacity) || capacity <= 0) {
    throw new Error("Invalid capacity");
  }

  let hash = 17;

  hash = (hash * 31 + key.tenantId) % capacity;
  hash = (hash * 31 + key.userId) % capacity;

  return hash;
}
```

The equality comparison must also compare both fields.

A custom hash function alone is not enough to implement a correct hash map for composite keys.

### 🖆 Object Keys in JavaScript

JavaScript `Map` supports objects as keys.

```typescript
const cache = new Map<object, string>();

const key = {
  id: 1,
  type: "user"
};

cache.set(key, "Cached User");

console.log(cache.get(key));
// Cached User
```

Object keys use reference identity.

A separately created object with identical properties is not considered the same key.

```typescript
const anotherKey = {
  id: 1,
  type: "user"
};

console.log(cache.get(anotherKey));
// undefined
```

If structural equality is required, a custom key normalization or equality strategy is necessary.

# 🗁 Hash Functions vs Cryptographic Hash Functions

Not all hash functions are designed for the same purpose.

Hash table hashing prioritizes efficient computation and useful distribution.

Cryptographic hashing prioritizes security properties.

### 🖆 Comparison

| Property | Hash Table Hash Function | Cryptographic Hash Function |
|---|---|---|
| Main Purpose | Efficient data lookup | Security and integrity |
| Speed | Usually very fast | Often more computationally intensive |
| Output | Implementation-dependent | Fixed-size digest |
| Collision Handling | Expected by design | Collisions should be computationally infeasible to find |
| Security | Not necessarily secure | Designed to resist attacks |
| Examples | FNV-1a, MurmurHash | SHA-256, SHA-3 |

### 🖆 Cryptographic Hash Example

The Web Crypto API provides SHA-256 hashing in supported secure contexts.

```typescript
async function sha256(
  input: string
): Promise<string> {
  const data = new TextEncoder().encode(input);

  const digest = await crypto.subtle.digest(
    "SHA-256",
    data
  );

  return Array.from(new Uint8Array(digest))
    .map(byte => byte.toString(16).padStart(2, "0"))
    .join("");
}

const result = await sha256("hello");

console.log(result);
```

SHA-256 produces a 256-bit digest.

For password storage, use a dedicated password-hashing algorithm such as Argon2id, scrypt, or appropriately configured bcrypt rather than a fast general-purpose hash.

# 🗁 Hash Function Quality and Distribution

The quality of a hash function directly affects hash table performance.

A hash function with poor distribution can produce many collisions, even when the table has sufficient capacity.

### 🖆 Poor Distribution

Consider a hash function that always returns zero:

```typescript
function poorHash(): number {
  return 0;
}
```

Every key maps to the same bucket.

```text
Bucket 0: key1, key2, key3, key4, key5
Bucket 1: Empty
Bucket 2: Empty
Bucket 3: Empty
```

With separate chaining, searching for an entry may require traversing the entire bucket.

The lookup complexity can degrade to O(n).

### 🖆 Better Distribution

A better hash function spreads keys across available buckets.

```text
Bucket 0: key3
Bucket 1: key1
Bucket 2: key5
Bucket 3: key2
Bucket 4: key4
```

This reduces the average number of entries that must be examined.

### 🖆 Distribution Is Not Uniqueness

A hash function does not need to produce a unique result for every key.

For a finite hash output space, collisions are unavoidable when the input space is larger.

The objective is to distribute keys effectively and ensure collisions are handled correctly.

# 🗁 Hash Function Complexity Analysis

Let \(k\) represent the size of the key and \(n\) represent the number of entries in a hash table.

### 🖆 Hash Calculation Complexity

For a string hash function that processes every character:

| Operation | Time Complexity |
|---|---|
| Hash an integer | O(1) |
| Hash a string | O(k) |
| Hash a composite key with a fixed number of fields | O(1), assuming constant-size fields |
| Hash an object by serializing its contents | Depends on serialized size |

The actual cost depends on the key representation and hashing algorithm.

### 🖆 Space Complexity

An iterative hash function that maintains only a fixed number of variables generally uses:

\[
O(1)
\]

Auxiliary space.

If the algorithm creates an encoded copy or serialized representation of the key, additional memory may be required.

### 🖆 Hashing and Overall Hash Table Complexity

For a key requiring O(k) time to hash, a hash table lookup is not necessarily O(1) in terms of the key's total size.

A more precise expected lookup complexity can be expressed as:

\[
O(k + 1)
\]

assuming expected constant-time bucket access and key comparison after hashing.

For fixed-size keys, this is commonly simplified to O(1).

# 🗁 Best Practices

### 🖆 Choose a Suitable Hash Function

Select a hash function that matches the key type and expected input distribution.

### 🖆 Keep Hashing Deterministic

The same key must produce the same hash value throughout the lifetime of the hash table.

### 🖆 Maintain Equality Consistency

If two keys are equal according to the collection's equality rules, their hashes must also be equal.

### 🖆 Avoid Weak Hashing for Structured Inputs

Simple addition or modulo operations may distribute patterned keys poorly.

### 🖆 Consider Key Size

Hashing a long string requires processing its contents, so hashing time increases with input length.

### 🖆 Do Not Confuse Speed with Security

A fast hash function is not automatically suitable for security-sensitive applications.

### 🖆 Use Built-in Collections When Appropriate

Prefer `Map` and `Set` for ordinary TypeScript applications unless custom hashing or specialized behavior is required.

# 🗁 Practice Problems

### 🖆 Beginner

* Implement a Division Hash Function.
* Implement a String Hash Function.
* Calculate Hash Values for Numeric Keys.
* Convert Hash Values into Bucket Indexes.
* Compare Two Hash Functions.
* Detect Collisions in a Small Hash Table.

### 🖆 Intermediate

* Implement Polynomial Rolling Hash.
* Implement FNV-1a Hashing.
* Hash Composite Keys.
* Measure Bucket Distribution.
* Compare Division and Multiplication Methods.
* Analyze Hash Function Collision Frequency.

### 🖆 Advanced

* Design a Hash Function for Structured Keys.
* Implement a Configurable Hash Function.
* Build a Hash Distribution Analyzer.
* Compare Non-Cryptographic Hash Functions.
* Investigate Hash Flooding Attacks.
* Design a Stable Hashing Strategy for Distributed Data.

# 🗁 Summary

A hash function converts a key into a numerical value that helps a hash table determine where to store or find an entry.

Important takeaways:

* A hash function maps keys to numerical hash values.
* A bucket index is calculated from the hash value and table capacity.
* Determinism ensures consistent hashing.
* Uniform distribution helps reduce collisions.
* Division, multiplication, mid-square, and folding are common introductory techniques.
* String hashing can use character codes and polynomial accumulation.
* Composite keys require consistent hashing and equality rules.
* Hash table hash functions are different from cryptographic hash functions.
* Hashing a variable-length key generally requires time proportional to its size.
* A good hash function improves performance but cannot eliminate every collision.

Understanding hash functions provides the foundation for studying collision handling, separate chaining, and open addressing.
