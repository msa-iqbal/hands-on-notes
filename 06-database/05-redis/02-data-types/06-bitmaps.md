# Redis Bitmaps

A **Redis Bitmap** is a data structure that provides efficient bit-level operations on a Redis String.

Instead of storing individual Boolean values as separate Redis keys, a Bitmap allows an application to represent many Boolean states using individual bits within a single string.

Each bit can have one of two values:

* `0` — False, disabled, inactive, or absent.
* `1` — True, enabled, active, or present.

Redis Bitmaps are particularly useful for tracking user activity, feature flags, daily attendance, login history, and other Boolean datasets.

# 🗁 Understanding Bits and Bitmaps

A bit is the smallest unit of information in computing. It can contain either `0` or `1`.

A Redis Bitmap organizes these bits using byte offsets.

One byte contains eight bits:

```text
Byte 0
┌────┬────┬────┬────┬────┬────┬────┬────┐
│  0 │  1 │  2 │  3 │  4 │  5 │  6 │  7 │
└────┴────┴────┴────┴────┴────┴────┴────┘
```

Redis uses zero-based bit offsets.

For example:

```text
Offset:  0  1  2  3  4  5  6  7
Value:   1  0  1  1  0  0  1  0
```

This represents eight Boolean values stored in one byte.

A Bitmap is not an independent Redis data type at the storage level. It is a collection of bit-oriented operations performed on a Redis String.

# 🗁 SETBIT

`SETBIT` sets the bit at a specified offset to either `0` or `1`.

Syntax:

```redis
SETBIT key offset value
```

Parameters:

* `key`: Redis String key containing the bitmap.
* `offset`: Zero-based bit position.
* `value`: Bit value, either `0` or `1`.

Example:

```redis
SETBIT attendance:2026-11-24 0 1
SETBIT attendance:2026-11-24 1 0
SETBIT attendance:2026-11-24 2 1
SETBIT attendance:2026-11-24 3 1
SETBIT attendance:2026-11-24 4 0
SETBIT attendance:2026-11-24 5 1
SETBIT attendance:2026-11-24 6 0
SETBIT attendance:2026-11-24 7 1
```

The resulting bitmap is:

```text
Offset:  0  1  2  3  4  5  6  7
Value:   1  0  1  1  0  1  0  1
```

`SETBIT` returns the previous value of the bit.

For example:

```redis
SETBIT attendance:2026-11-24 0 1
```

If the previous value was `0`, the command returns `0`. If it was already `1`, the command returns `1`.

If the key does not exist, Redis creates the String and initializes the unspecified bits to zero.

# 🗁 GETBIT

`GETBIT` retrieves the value of a bit at a specified offset.

Syntax:

```redis
GETBIT key offset
```

Example:

```redis
GETBIT attendance:2026-11-24 0
```

Result:

```text
1
```

Another example:

```redis
GETBIT attendance:2026-11-24 1
```

Result:

```text
0
```

If the requested offset is outside the current String, Redis returns `0`.

# 🗁 BITCOUNT

`BITCOUNT` counts the number of bits set to `1`.

Syntax:

```redis
BITCOUNT key [start end [BYTE | BIT]]
```

Example:

```redis
SETBIT attendance:2026-11-24 0 1
SETBIT attendance:2026-11-24 1 0
SETBIT attendance:2026-11-24 2 1
SETBIT attendance:2026-11-24 3 1
SETBIT attendance:2026-11-24 4 0
SETBIT attendance:2026-11-24 5 1
SETBIT attendance:2026-11-24 6 0
SETBIT attendance:2026-11-24 7 1
```

Count active bits:

```redis
BITCOUNT attendance:2026-11-24
```

Result:

```text
5
```

The bitmap contains five bits set to `1`.

You can also count a range.

By default, `start` and `end` represent byte indexes:

```redis
BITCOUNT attendance:2026-11-24 0 0
```

This counts all set bits in the first byte.

For bit-based ranges, specify `BIT`:

```redis
BITCOUNT attendance:2026-11-24 0 3 BIT
```

This counts set bits at offsets `0` through `3`.

# 🗁 BITPOS

`BITPOS` finds the first occurrence of a specified bit value.

Syntax:

```redis
BITPOS key bit [start [end [BYTE | BIT]]]
```

Parameters:

* `key`: Bitmap key.
* `bit`: Value to search for (`0` or `1`).
* `start`: Optional starting position.
* `end`: Optional ending position.
* `BYTE` or `BIT`: Range interpretation.

Example:

```redis
SETBIT activity 0 0
SETBIT activity 1 1
SETBIT activity 2 0
SETBIT activity 3 1
```

Find the first set bit:

```redis
BITPOS activity 1
```

Result:

```text
1
```

Find the first unset bit:

```redis
BITPOS activity 0
```

Result:

```text
0
```

Search from offset 2:

```redis
BITPOS activity 1 2 3 BIT
```

Result:

```text
3
```

If a `0` is searched for beyond the existing String's data, Redis can return the first implicit zero bit at the end of the String, subject to the command's range rules. If a `1` is not found, Redis returns `-1`.

# 🗁 BITOP

`BITOP` performs bitwise operations on one or more Redis Strings and stores the result in a destination key.

Syntax:

```redis
BITOP operation destination key [key ...]
```

Supported operations:

| Operation | Description |
| --- | --- |
| `AND` | Bitwise AND |
| `OR` | Bitwise OR |
| `XOR` | Bitwise exclusive OR |
| `NOT` | Bitwise NOT |

### 🖆 AND

A bit is `1` only when both corresponding bits are `1`.

```text
A:  1 0 1 1
B:  1 1 0 1
------------
    1 0 0 1
```

Example:

```redis
SETBIT users:active 0 1
SETBIT users:active 1 0
SETBIT users:active 2 1

SETBIT users:premium 0 1
SETBIT users:premium 1 1
SETBIT users:premium 2 0

BITOP AND users:active-premium users:active users:premium
```

The resulting bitmap contains users who are both active and premium.

### 🖆 OR

A bit is `1` when at least one corresponding bit is `1`.

```text
A:  1 0 1 1
B:  1 1 0 1
------------
    1 1 1 1
```

Example:

```redis
BITOP OR users:active-or-premium users:active users:premium
```

### 🖆 XOR

A bit is `1` when the corresponding bits are different.

```text
A:  1 0 1 1
B:  1 1 0 1
------------
    0 1 1 0
```

Example:

```redis
BITOP XOR users:different-status users:active users:premium
```

### 🖆 NOT

`NOT` inverts every bit in one source String.

```text
A:     1 0 1 1
NOT A: 0 1 0 0
```

Example:

```redis
BITOP NOT users:inactive users:active
```

`NOT` accepts exactly one source key.

Important: `BITOP` operates on the entire source Strings, not just the bits explicitly set by your application. Its output length is based on the longest input String for `AND`, `OR`, and `XOR`, and on the single input String for `NOT`.

# 🗁 BITFIELD

`BITFIELD` provides operations for reading and modifying integer values stored in specific bit ranges within a Redis String.

It supports:

* `GET`: Read an integer.
* `SET`: Write an integer.
* `INCRBY`: Increment or decrement an integer.
* `OVERFLOW`: Configure behavior when an integer exceeds its representable range.

Syntax:

```redis
BITFIELD key [GET type offset] [SET type offset value] [INCRBY type offset increment] [OVERFLOW behavior]
```

The integer type specifies both width and signedness.

Examples:

```text
u8   Unsigned 8-bit integer
i8   Signed 8-bit integer
u16  Unsigned 16-bit integer
i16  Signed 16-bit integer
u32  Unsigned 32-bit integer
i32  Signed 32-bit integer
```

### 🖆 GET

Read an unsigned 8-bit integer at bit offset 0:

```redis
BITFIELD device:1001 GET u8 0
```

### 🖆 SET

Store the value `25` as an unsigned 8-bit integer:

```redis
BITFIELD device:1001 SET u8 0 25
```

### 🖆 INCRBY

Increment the stored value:

```redis
BITFIELD device:1001 INCRBY u8 0 5
```

Result:

```text
30
```

### 🖆 Overflow Handling

An unsigned 8-bit integer can represent values from `0` through `255`.

If an increment exceeds that range, Redis uses the default wrapping behavior.

You can change the behavior:

**WRAP**

Wrap around the representable range.

```redis
BITFIELD counter OVERFLOW WRAP INCRBY u8 0 10
```

**SAT**

Clamp the result to the minimum or maximum representable value.

```redis
BITFIELD counter OVERFLOW SAT INCRBY u8 0 10
```

**FAIL**

Do not perform an operation that would overflow. Redis returns a null result for that operation.

```redis
BITFIELD counter OVERFLOW FAIL INCRBY u8 0 10
```

`BITFIELD` is useful for compact binary records, counters, and low-level state representation.

# 🗁 Redis Bitmap Use Cases

### 🖆 User Daily Activity Tracking

A common use case is recording whether users visited an application on a particular day.

Each user receives a bit offset, and each day has a separate bitmap key.

For example:

```redis
SETBIT activity:2026-11-24 1001 1
SETBIT activity:2026-11-24 1002 1
SETBIT activity:2026-11-24 1003 0
```

Here, the offset represents the user ID.

Check whether a user visited:

```redis
GETBIT activity:2026-11-24 1001
```

Count active users:

```redis
BITCOUNT activity:2026-11-24
```

This approach can efficiently represent daily activity for large user populations when IDs map to a reasonably dense offset space.

### 🖆 Feature Flags

A Bitmap can represent whether specific users have access to a feature.

```redis
SETBIT feature:dark-mode 1001 1
SETBIT feature:dark-mode 1002 0
SETBIT feature:dark-mode 1003 1
```

Check whether a user has the feature enabled:

```redis
GETBIT feature:dark-mode 1001
```

This is useful when feature membership is represented as a compact Boolean state.

### 🖆 Attendance Tracking

Each bit can represent one student's attendance status for a particular class session.

```redis
SETBIT attendance:class-101:session-01 1 1
SETBIT attendance:class-101:session-01 2 1
SETBIT attendance:class-101:session-01 3 0
SETBIT attendance:class-101:session-01 4 1
```

Count students present:

```redis
BITCOUNT attendance:class-101:session-01
```

The bit offset identifies the student.

### 🖆 Login History

A bitmap can represent a user's activity across a fixed number of days.

For example, offset `0` represents today, offset `1` represents yesterday, and so on.

```redis
SETBIT user:1001:login-history 0 1
SETBIT user:1001:login-history 1 1
SETBIT user:1001:login-history 2 0
SETBIT user:1001:login-history 3 1
```

Count the active days represented in the bitmap:

```redis
BITCOUNT user:1001:login-history
```

This can help build compact activity summaries and streak calculations.

# 🗁 Bitmap Storage Considerations

Redis Bitmaps use Redis Strings internally.

Each bit offset requires storage up to the byte containing that offset.

For example:

```redis
SETBIT example 0 1
```

requires one byte.

But:

```redis
SETBIT example 1000000 1
```

requires storage through the byte containing offset `1,000,000`, even if all intermediate bits are zero.

The required number of bytes is:

\[
\text{Bytes} = \left\lfloor \frac{\text{Maximum offset}}{8} \right\rfloor + 1
\]

For offset `1,000,000`:

\[
\text{Bytes} = 125001
\]

This is an important design consideration.

A Bitmap is most efficient when identifiers are reasonably dense. If user IDs are sparse or extremely large, mapping them to compact offsets may save substantial memory.

Redis Strings have a maximum size of 512 MB, so the highest usable bitmap offset is constrained by that limit.

# 🗁 Bitmap vs Set vs HyperLogLog

These structures solve different problems.

| Feature | Bitmap | Set | HyperLogLog |
| --- | --- | --- | --- |
| Stores | Individual bits | Unique members | Probabilistic summaries |
| Exact membership | Yes, with offset mapping | Yes | No |
| Exact counting | Yes, with `BITCOUNT` | Yes, with `SCARD` | No |
| Memory efficiency | Excellent for dense Boolean states | Depends on member representation | Very compact |
| Original members recoverable | No | Yes | No |
| Typical use | Activity flags | Unique membership | Unique visitor estimation |

Choose a Bitmap when you need compact Boolean states and can map entities to bit offsets.

Choose a Set when you need to retain actual member identifiers.

Choose HyperLogLog when approximate distinct counting is sufficient and memory efficiency is important.

# 🗁 Performance and Best Practices

* Use Bitmaps for large collections of Boolean values.
* Prefer dense, compact offsets instead of sparse, extremely large identifiers.
* Use `BITCOUNT` to count active bits without retrieving the entire bitmap.
* Use `BITOP` to combine bitmap states efficiently.
* Use `BITFIELD` when storing compact integer values in bit ranges.
* Group related states into meaningful keys, such as one bitmap per day or feature.
* Consider key expiration for temporary activity data.
* Avoid frequent operations on enormous bitmaps when only a small portion is relevant.
* Remember that `SETBIT` can allocate a large String when given a high offset.
* Use Sets or Hashes when you need to store or retrieve actual entity identifiers and properties.

# 🗁 Common Mistakes

**Confusing bit offsets with byte offsets**

`SETBIT` and `GETBIT` use bit offsets. `BITCOUNT` uses byte ranges by default unless `BIT` is specified.

**Using large, sparse identifiers directly**

A user ID of several billion used as a bit offset could require hundreds of megabytes for a single bitmap.

**Assuming a Bitmap stores user IDs**

A Bitmap stores bit positions, not the original identifiers. Your application must maintain the mapping.

**Assuming Bitmap counts are probabilistic**

`BITCOUNT` returns an exact count of set bits. HyperLogLog is the approximate counting structure.

**Forgetting that Bitmaps are Strings**

Ordinary String operations and key-level expiration also apply to bitmap keys. Be careful not to overwrite a bitmap accidentally with commands such as `SET`.

**Treating a Bitmap as an event log**

A bit records a Boolean state, not a history of every event. Repeatedly setting the same bit to `1` does not preserve how many times an event occurred.

# 🗁 Hands-on Exercises

**Basic bitmap operations**

* Create a bitmap named `students:attendance`.
* Mark offsets `0`, `2`, `4`, and `6` as present.
* Retrieve the values at offsets `0` through `7`.
* Count the total present students.
* Find the first absent student.
* Change offset `2` from `1` to `0`.
* Count attendance again.

**Bitwise operations**

* Create two bitmaps named `users:active` and `users:premium`.
* Set different bits in both.
* Use `BITOP AND` to identify users who belong to both groups.
* Use `BITOP OR` to identify users belonging to either group.
* Use `BITOP XOR` to identify users belonging to exactly one group.
* Use `BITOP NOT` to invert a bitmap.

**Bitfield operations**

* Store an unsigned 8-bit counter.
* Read the counter.
* Increment it.
* Test `WRAP`, `SAT`, and `FAIL` overflow behavior.
* Compare the results.

**Application development**

Build a daily activity tracker.

Requirements:

* Assign compact offsets to users.
* Record daily activity.
* Check whether a user was active on a given day.
* Count daily active users.
* Compare two days using `BITOP`.
* Expire old daily activity keys according to a retention policy.

# 🗁 Knowledge Check

* What is a Redis Bitmap?
* Is a Bitmap an independent Redis storage type?
* How many bits are contained in one byte?
* What is the difference between `SETBIT` and `GETBIT`?
* What does `BITCOUNT` return?
* How does `BITPOS` work?
* What are the four operations supported by `BITOP`?
* What is the purpose of `BITFIELD`?
* Why can sparse, large offsets waste memory?
* When should you choose a Bitmap instead of a Set?
* Is `BITCOUNT` an exact or approximate operation?

# 🗁 Key Takeaways

* Redis Bitmaps provide efficient bit-level operations over Redis Strings.
* Each bit represents a Boolean state.
* `SETBIT` updates a bit, and `GETBIT` reads it.
* `BITCOUNT` counts bits set to `1`.
* `BITPOS` locates a specified bit value.
* `BITOP` combines bitmaps using logical operations.
* `BITFIELD` reads and updates compact integer values.
* Bitmaps are useful for attendance, activity tracking, feature flags, and login history.
* Dense offset mappings are important for memory efficiency.
* A Bitmap stores positions, not the original entity identifiers.

# 🗁 Further Reading

* [Redis Bitmaps](https://redis.io/docs/latest/develop/data-types/bitmaps/)
* [Redis SETBIT](https://redis.io/docs/latest/commands/setbit/)
* [Redis GETBIT](https://redis.io/docs/latest/commands/getbit/)
* [Redis BITCOUNT](https://redis.io/docs/latest/commands/bitcount/)
* [Redis BITPOS](https://redis.io/docs/latest/commands/bitpos/)
* [Redis BITOP](https://redis.io/docs/latest/commands/bitop/)
* [Redis BITFIELD](https://redis.io/docs/latest/commands/bitfield/)
