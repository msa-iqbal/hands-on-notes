# Bit Manipulation

Bit Manipulation is a problem-solving technique that operates directly on the binary representation of integers.

Computers represent integer values using bits, where each bit is either `0` or `1`.

Bitwise operations allow algorithms to inspect, set, clear, toggle, shift, and combine individual bits efficiently.

Bit Manipulation is useful for:

* Checking whether a number is even or odd.
* Testing whether a particular bit is set.
* Setting and clearing flags.
* Finding unique elements using XOR.
* Representing sets with bitmasks.
* Counting set bits.
* Generating subsets.
* Optimizing state representation.
* Working with permissions and feature flags.
* Implementing low-level algorithms and data structures.

Bitwise operations are generally constant-time operations for fixed-width machine integers, although actual performance depends on the language, runtime, and hardware.

# 🗁 Binary Number Representation

### 🖆 Understanding Bits

A bit is the smallest unit of binary information.

It has two possible values:

* `0`: Off or false.
* `1`: On or true.

A binary number uses powers of two to represent its value.

For example:

```text
Binary:  1101

Position: 3  2  1  0
Bit:      1  1  0  1
Weight:   8  4  2  1
```

The decimal value is:

\[
(1\times8)+(1\times4)+(0\times2)+(1\times1)=13
\]

Therefore:

\[
1101_2=13_{10}
\]

### 🖆 Binary Place Values

Each bit position represents a power of two.

| Position | Decimal value |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |
| 7 | 128 |

The rightmost bit is the least significant bit (LSB).

The leftmost bit is the most significant bit (MSB) within the chosen representation.

### 🖆 Converting Decimal to Binary

Repeatedly divide a positive integer by two and record the remainders.

For example, converting `13`:

```text
13 / 2 = 6 remainder 1
 6 / 2 = 3 remainder 0
 3 / 2 = 1 remainder 1
 1 / 2 = 0 remainder 1
```

Read the remainders from bottom to top:

```text
1101
```

### 🖆 Binary Representation in TypeScript

JavaScript provides `toString(2)` for displaying a number in binary.

```typescript
console.log((13).toString(2));
// "1101"

console.log((8).toString(2));
// "1000"

console.log((255).toString(2));
// "11111111"
```

To display a fixed number of bits:

```typescript
function toBinary(
  value: number,
  width: number
): string {
  if (
    !Number.isInteger(width) ||
    width < 1 ||
    width > 32 ||
    !Number.isInteger(value) ||
    value < 0 ||
    value > 0xffffffff
  ) {
    throw new Error("Invalid input");
  }

  return (value >>> 0)
    .toString(2)
    .padStart(width, "0");
}

console.log(toBinary(13, 8));
// "00001101"
```

The function accepts unsigned 32-bit integer values. Values wider than 32 bits require a different representation, such as `bigint`.

# 🗁 Bitwise Operators

### 🖆 Bitwise AND

The AND operator is represented by:

```typescript
&
```

A bit is set in the result only when both corresponding input bits are `1`.

| A | B | A AND B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Example:

```text
  1101
& 1011
------
  1001
```

TypeScript:

```typescript
const result = 13 & 11;

console.log(result);
// 9
```

AND is useful for:

* Checking individual bits.
* Extracting selected bits.
* Testing whether two bitmasks share a flag.

### 🖆 Bitwise OR

The OR operator is represented by:

```typescript
|
```

A bit is set in the result when at least one corresponding input bit is `1`.

| A | B | A OR B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Example:

```text
  1101
| 1011
------
  1111
```

TypeScript:

```typescript
const result = 13 | 11;

console.log(result);
// 15
```

OR is commonly used to set bits without changing other bits.

### 🖆 Bitwise XOR

The XOR operator is represented by:

```typescript
^
```

A bit is set in the result when the corresponding input bits are different.

| A | B | A XOR B |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Example:

```text
  1101
^ 1011
------
  0110
```

TypeScript:

```typescript
const result = 13 ^ 11;

console.log(result);
// 6
```

Important XOR properties:

\[
a\oplus0=a
\]

\[
a\oplus a=0
\]

\[
a\oplus b=b\oplus a
\]

\[
(a\oplus b)\oplus c=a\oplus(b\oplus c)
\]

These properties make XOR useful for finding unique elements and combining binary states.

### 🖆 Bitwise NOT

The NOT operator is represented by:

```typescript
~
```

It flips every bit in the 32-bit signed integer representation used by JavaScript bitwise operators.

```text
Input:   00000000 00000000 00000000 00001101
Output:  11111111 11111111 11111111 11110010
```

Example:

```typescript
console.log(~13);
// -14
```

The reason is the JavaScript bitwise identity:

\[
\sim x=-(x+1)
\]

Bitwise NOT can produce negative values because JavaScript's ordinary bitwise operators use signed 32-bit integer representations.

### 🖆 Left Shift

The left-shift operator is:

```typescript
<<
```

It shifts bits toward the left and fills the newly opened lower positions with zeros.

Example:

```text
00001101 << 1

00011010
```

TypeScript:

```typescript
console.log(13 << 1);
// 26
```

For non-overflowing positive integers, shifting left by one position is equivalent to multiplying by two.

In general:

\[
x\ll n
\]

corresponds to multiplication by \(2^n\) within the relevant fixed-width representation.

### 🖆 Signed Right Shift

The signed right-shift operator is:

```typescript
>>
```

It shifts bits toward the right while preserving the sign bit.

Example:

```typescript
console.log(26 >> 1);
// 13
```

For signed 32-bit integers, this operation behaves like division by powers of two rounded toward negative infinity.

### 🖆 Unsigned Right Shift

The unsigned right-shift operator is:

```typescript
>>>
```

It shifts bits to the right and fills the newly opened positions with zeros.

Example:

```typescript
console.log(-1 >>> 1);
// 2147483647
```

Unlike signed right shift, unsigned right shift interprets the 32-bit result as an unsigned integer.

### 🖆 Operator Summary

| Operator | Name | Main purpose |
|---|---|---|
| `&` | AND | Keep selected bits |
| `\|` | OR | Set bits |
| `^` | XOR | Toggle differing bits |
| `~` | NOT | Flip all bits |
| `<<` | Left Shift | Shift toward higher positions |
| `>>` | Signed Right Shift | Shift while preserving sign |
| `>>>` | Unsigned Right Shift | Shift with zero-fill |

# 🗁 JavaScript and TypeScript Bitwise Semantics

### 🖆 32-Bit Integer Conversion

JavaScript `number` values use IEEE 754 double-precision floating-point representation.

However, ordinary JavaScript bitwise operators convert their operands to 32-bit integers.

This means:

* `&`, `|`, `^`, `~`, `<<`, `>>`, and `>>>` operate on 32-bit representations.
* Signed operations interpret the result as a signed 32-bit integer.
* Unsigned right shift produces an unsigned 32-bit result.
* High bits may be discarded during conversion.

For example:

```typescript
const value = 2 ** 31;

console.log(value);
// 2147483648

console.log(value | 0);
// -2147483648
```

The value `2 ** 31` is positive as a JavaScript number, but its signed 32-bit representation has the sign bit set.

### 🖆 Shift Count Behavior

For ordinary Number-based bitwise shifts, JavaScript uses only the lowest five bits of the shift count.

Consequently, shift counts are effectively reduced modulo 32.

```typescript
console.log(1 << 1);
// 2

console.log(1 << 32);
// 1
```

This behavior is important when implementing bitmasks.

### 🖆 BigInt Bitwise Operations

JavaScript also supports bitwise operations on `bigint`.

Unlike Number-based bitwise operations, BigInt operations are not restricted to 32 bits.

```typescript
const first = 1n << 40n;
const second = 1n << 41n;

console.log(first | second);
// 3298534883328n

console.log((first | second).toString(2));
```

Important differences:

* BigInt and Number values cannot be mixed in bitwise expressions.
* BigInt shifts require BigInt shift counts.
* BigInt has no unsigned right-shift operator.
* BigInt supports arbitrary-width integer values within available memory and runtime limits.

For algorithms involving more than 32 bit positions, BigInt is often a convenient option.

# 🗁 Basic Bit Manipulation Techniques

### 🖆 Check Whether a Number Is Even or Odd

The least significant bit determines whether an integer is even or odd.

* Even numbers end in binary `0`.
* Odd numbers end in binary `1`.

Use AND with `1`:

```typescript
function isOdd(value: number): boolean {
  return (value & 1) === 1;
}

function isEven(value: number): boolean {
  return (value & 1) === 0;
}

console.log(isOdd(7));
// true

console.log(isEven(12));
// true
```

This implementation uses JavaScript's 32-bit conversion. For arbitrary safe integers, the remainder operator is more general:

```typescript
function isOddInteger(value: number): boolean {
  return Math.abs(value % 2) === 1;
}
```

### 🖆 Check Whether a Bit Is Set

To check whether bit position `position` is set:

\[
n\ \&\ (1\ll position)
\]

```typescript
function isBitSet(
  value: number,
  position: number
): boolean {
  if (
    !Number.isInteger(position) ||
    position < 0 ||
    position > 30
  ) {
    throw new Error("Position must be between 0 and 30");
  }

  return (value & (1 << position)) !== 0;
}

console.log(isBitSet(13, 0));
// true

console.log(isBitSet(13, 1));
// false

console.log(isBitSet(13, 2));
// true
```

The function restricts positions to `0` through `30` to avoid the signed high-bit complication.

### 🖆 Set a Bit

Setting a bit means changing it to `1` without modifying other bits.

Use OR:

\[
n\ |\ (1\ll position)
\]

```typescript
function setBit(
  value: number,
  position: number
): number {
  if (
    !Number.isInteger(position) ||
    position < 0 ||
    position > 30
  ) {
    throw new Error("Invalid bit position");
  }

  return value | (1 << position);
}

console.log(setBit(8, 1));
// 10
```

Binary:

```text
Original: 1000
Mask:     0010
Result:   1010
```

### 🖆 Clear a Bit

Clearing a bit means changing it to `0`.

Use AND with the inverted mask:

\[
n\ \&\ \sim(1\ll position)
\]

```typescript
function clearBit(
  value: number,
  position: number
): number {
  if (
    !Number.isInteger(position) ||
    position < 0 ||
    position > 30
  ) {
    throw new Error("Invalid bit position");
  }

  return value & ~(1 << position);
}

console.log(clearBit(13, 2));
// 9
```

Binary:

```text
Original: 1101
Mask:     0100
Inverted: 1011
Result:   1001
```

### 🖆 Toggle a Bit

Toggling changes:

* `0` to `1`.
* `1` to `0`.

Use XOR:

\[
n\oplus(1\ll position)
\]

```typescript
function toggleBit(
  value: number,
  position: number
): number {
  if (
    !Number.isInteger(position) ||
    position < 0 ||
    position > 30
  ) {
    throw new Error("Invalid bit position");
  }

  return value ^ (1 << position);
}

console.log(toggleBit(13, 0));
// 12
```

### 🖆 Update a Bit

To update a bit to a specific Boolean value:

1. Clear the target bit.
2. Set it only when the requested value is true.

```typescript
function updateBit(
  value: number,
  position: number,
  enabled: boolean
): number {
  if (
    !Number.isInteger(position) ||
    position < 0 ||
    position > 30
  ) {
    throw new Error("Invalid bit position");
  }

  const mask = 1 << position;

  return enabled
    ? value | mask
    : value & ~mask;
}

console.log(updateBit(8, 1, true));
// 10

console.log(updateBit(10, 1, false));
// 8
```

### 🖆 Extract the Lowest Set Bit

The expression:

\[
n\ \&\ (-n)
\]

isolates the lowest set bit of a positive integer in two's-complement arithmetic.

```typescript
function lowestSetBit(value: number): number {
  return value & -value;
}

console.log(lowestSetBit(12));
// 4
```

Binary:

```text
12:       1100
-12:      0100  (relevant low bits)
AND:      0100
```

This is particularly useful in Fenwick Trees.

For JavaScript's 32-bit operators, this technique is limited to the corresponding signed 32-bit representation. BigInt can be used for wider integer values.

### 🖆 Remove the Lowest Set Bit

The expression:

\[
n\ \&\ (n-1)
\]

clears the lowest set bit.

```typescript
function removeLowestSetBit(value: number): number {
  return value & (value - 1);
}

console.log(removeLowestSetBit(12));
// 8
```

Binary:

```text
Original: 1100
Result:   1000
```

This operation is central to efficient set-bit counting.

# 🗁 Counting Set Bits

### 🖆 What Is a Set Bit?

A set bit is a bit whose value is `1`.

For example:

```text
Binary:  101101

Set bits: 4
```

The number of set bits is also called the population count or Hamming weight.

### 🖆 Naive Counting

Check every bit position.

```typescript
function countSetBits(value: number): number {
  let count = 0;

  for (let position = 0; position < 32; position++) {
    if ((value & (1 << position)) !== 0) {
      count++;
    }
  }

  return count;
}

console.log(countSetBits(13));
// 3
```

Complexity:

* Time: O(32), effectively O(1) for fixed-width integers.
* Auxiliary space: O(1).

This implementation treats the input as a 32-bit integer.

### 🖆 Brian Kernighan's Algorithm

Brian Kernighan's algorithm repeatedly removes the lowest set bit.

Each iteration eliminates one set bit.

```typescript
function countSetBitsFast(value: number): number {
  let number = value >>> 0;
  let count = 0;

  while (number !== 0) {
    number &= number - 1;
    count++;
  }

  return count;
}

console.log(countSetBitsFast(13));
// 3
```

Complexity:

* Time: O(k), where `k` is the number of set bits.
* Auxiliary space: O(1).

This implementation counts the set bits of the unsigned 32-bit representation.

### 🖆 Counting Set Bits With BigInt

For integers wider than 32 bits:

```typescript
function countBigIntSetBits(value: bigint): number {
  if (value < 0n) {
    throw new Error("Expected a non-negative integer");
  }

  let count = 0;

  while (value !== 0n) {
    value &= value - 1n;
    count++;
  }

  return count;
}

console.log(countBigIntSetBits(13n));
// 3
```

The running time depends on the number of set bits and the cost of BigInt operations.

# 🗁 Power of Two

### 🖆 Checking Power of Two

A positive power of two has exactly one set bit.

Examples:

```text
1  = 0001
2  = 0010
4  = 0100
8  = 1000
16 = 10000
```

For a positive integer `n`, the expression:

\[
n\ \&\ (n-1)
\]

is zero if and only if `n` has exactly one set bit.

```typescript
function isPowerOfTwo(value: number): boolean {
  return (
    Number.isSafeInteger(value) &&
    value > 0 &&
    (value & (value - 1)) === 0
  );
}

console.log(isPowerOfTwo(16));
// true

console.log(isPowerOfTwo(18));
// false
```

The 32-bit operation is sufficient for positive safe integers because a power of two greater than `2 ** 30` is not a safe integer in this representation test. For unrestricted safe integers, use BigInt.

```typescript
function isPowerOfTwoBigInt(value: bigint): boolean {
  return value > 0n && (value & (value - 1n)) === 0n;
}
```

### 🖆 Next Power of Two

The next power of two is the smallest power of two greater than or equal to a positive integer.

```typescript
function nextPowerOfTwo(value: number): number {
  if (
    !Number.isSafeInteger(value) ||
    value < 1 ||
    value > 2 ** 30
  ) {
    throw new Error("Value must be between 1 and 2^30");
  }

  let result = 1;

  while (result < value) {
    result *= 2;
  }

  return result;
}

console.log(nextPowerOfTwo(13));
// 16

console.log(nextPowerOfTwo(16));
// 16
```

Complexity:

* Time: O(log n).
* Auxiliary space: O(1).

# 🗁 XOR Problem-Solving Patterns

### 🖆 Find the Single Number

Suppose every element appears exactly twice except one element.

XOR can find the unique element because equal values cancel each other.

\[
a\oplus a=0
\]

\[
a\oplus0=a
\]

```typescript
function singleNumber(numbers: number[]): number {
  let result = 0;

  for (const number of numbers) {
    result ^= number;
  }

  return result;
}

console.log(singleNumber([4, 1, 2, 1, 2]));
// 4
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

The input values are converted to signed 32-bit integers by the XOR operator. Use BigInt if arbitrary-width integer values are required.

### 🖆 Find Two Unique Numbers

Suppose every number appears twice except two numbers that appear once.

XOR all elements together.

The result is:

\[
x\oplus y
\]

Because the two unique values are different, at least one bit differs between them.

Use one differing bit to divide the input into two groups.

```typescript
function twoUniqueNumbers(
  numbers: number[]
): [number, number] {
  let combinedXor = 0;

  for (const number of numbers) {
    combinedXor ^= number;
  }

  if (combinedXor === 0) {
    throw new Error("Two distinct unique values are required");
  }

  const distinguishingBit =
    combinedXor & -combinedXor;

  let first = 0;
  let second = 0;

  for (const number of numbers) {
    if ((number & distinguishingBit) !== 0) {
      first ^= number;
    } else {
      second ^= number;
    }
  }

  return [first, second];
}

console.log(
  twoUniqueNumbers([1, 2, 1, 3, 2, 5])
);
// [3, 5]
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

The algorithm assumes all other values appear exactly twice and the two unique values are distinct.

### 🖆 Find the Missing Number

Suppose an array contains distinct numbers from `0` through `n`, with one missing value.

XOR all expected numbers and all actual numbers.

Matching values cancel each other.

```typescript
function missingNumber(numbers: number[]): number {
  let result = numbers.length;

  for (let index = 0; index < numbers.length; index++) {
    result ^= index;
    result ^= numbers[index];
  }

  return result;
}

console.log(missingNumber([3, 0, 1]));
// 2
```

Complexity:

* Time: O(n).
* Auxiliary space: O(1).

This implementation assumes the input contains unique integers from the expected range with exactly one missing value.

# 🗁 Bitmasking

### 🖆 Bitmask Fundamentals

A bitmask is an integer whose individual bits represent Boolean states.

Instead of storing several Boolean values separately, one integer can represent multiple flags.

For example:

```text
Bitmask:  00000101

Bit 0:    Enabled
Bit 1:    Disabled
Bit 2:    Enabled
Bit 3:    Disabled
```

A bitmask can represent:

* Permissions.
* Feature flags.
* Visited states.
* Selected options.
* Subsets.
* Small sets of available resources.

### 🖆 Representing a Set With a Bitmask

Suppose the universe contains four elements:

```typescript
const elements = ["A", "B", "C", "D"];
```

Assign one bit to each element.

```text
A -> Bit 0
B -> Bit 1
C -> Bit 2
D -> Bit 3
```

The mask:

```text
0101
```

represents the set:

```text
{A, C}
```

### 🖆 Add an Element

```typescript
function addElement(mask: number, position: number): number {
  return mask | (1 << position);
}

let mask = 0;

mask = addElement(mask, 0);
mask = addElement(mask, 2);

console.log(mask.toString(2));
// "101"
```

### 🖆 Remove an Element

```typescript
function removeElement(
  mask: number,
  position: number
): number {
  return mask & ~(1 << position);
}
```

### 🖆 Check Set Membership

```typescript
function containsElement(
  mask: number,
  position: number
): boolean {
  return (mask & (1 << position)) !== 0;
}
```

### 🖆 Set Union, Intersection, and Difference

Two bitmasks can represent sets.

| Set operation | Bitwise operation |
|---|---|
| Union | `a \| b` |
| Intersection | `a & b` |
| Symmetric difference | `a ^ b` |
| Complement | `~a` |

For difference, use:

```typescript
const difference = a & ~b;
```

The complement should be restricted to the intended universe when using fixed-width masks.

### 🖆 Set Operations Example

```typescript
const first = 0b0101;
const second = 0b0110;

console.log((first | second).toString(2));
// "111"

console.log((first & second).toString(2));
// "100"

console.log((first ^ second).toString(2));
// "11"
```

# 🗁 Generating Subsets With Bitmasks

### 🖆 Subset Representation

For a collection containing `n` elements, each subset can be represented by an `n`-bit integer.

If bit `i` is set, the subset includes element `i`.

If bit `i` is clear, the subset excludes element `i`.

The complete range of masks is:

\[
0\leq mask<2^n
\]

Therefore, every possible subset can be generated by iterating over all masks.

### 🖆 Subset Generation Implementation

```typescript
function generateSubsetsWithBitmask<T>(
  items: T[]
): T[][] {
  if (items.length > 30) {
    throw new Error("This implementation supports at most 30 items");
  }

  const results: T[][] = [];
  const totalMasks = 2 ** items.length;

  for (let mask = 0; mask < totalMasks; mask++) {
    const subset: T[] = [];

    for (let index = 0; index < items.length; index++) {
      if ((mask & (1 << index)) !== 0) {
        subset.push(items[index]);
      }
    }

    results.push(subset);
  }

  return results;
}

console.log(generateSubsetsWithBitmask([1, 2, 3]));
```

Complexity:

* Time: O(n × 2ⁿ).
* Auxiliary space: O(n) for the current subset.
* Output space: O(n × 2ⁿ).

For larger collections, use BigInt masks or a recursive subset-generation approach.

# 🗁 Bitmask Dynamic Programming

### 🖆 State Representation

Bitmask Dynamic Programming combines bitmasks with Dynamic Programming.

A bitmask represents which elements or states have already been selected.

A DP state may be represented as:

\[
dp[mask]
\]

where `mask` identifies a subset of selected elements.

For example, in assignment problems:

* Each person must receive one task.
* Each task can be assigned only once.
* The mask represents which tasks have already been assigned.

### 🖆 Counting Assignment Possibilities

Suppose there are `n` people and `n` tasks.

Each person must receive exactly one task, and every task must be assigned exactly once.

The DP state records the tasks already assigned.

```typescript
function countAssignments(n: number): bigint {
  if (
    !Number.isInteger(n) ||
    n < 0 ||
    n > 20
  ) {
    throw new Error("n must be between 0 and 20");
  }

  const totalMasks = 1 << n;
  const dp = new Array<bigint>(totalMasks).fill(0n);

  dp[0] = 1n;

  for (let mask = 0; mask < totalMasks; mask++) {
    const assigned = countSetBitsFast(mask);

    if (assigned >= n) {
      continue;
    }

    for (let task = 0; task < n; task++) {
      const taskBit = 1 << task;

      if ((mask & taskBit) !== 0) {
        continue;
      }

      const nextMask = mask | taskBit;

      dp[nextMask] += dp[mask];
    }
  }

  return dp[totalMasks - 1];
}

console.log(countAssignments(3));
// 6n
```

The number of valid assignments is:

\[
n!
\]

Complexity:

* Time: O(n × 2ⁿ).
* Auxiliary space: O(2ⁿ).

This example counts assignments where every person can receive every task. More restrictive assignment problems add compatibility checks before transitioning to the next mask.

# 🗁 Enumerating Submasks

### 🖆 Submask Fundamentals

A submask of a bitmask is any mask whose set bits are also set in the original mask.

For example:

```text
Mask:       1101

Submasks:
          0000
          0001
          0100
          0101
          1000
          1001
          1100
          1101
```

Submask enumeration is common in advanced bitmask DP.

### 🖆 Submask Enumeration

The standard technique is:

```typescript
function enumerateSubmasks(mask: number): number[] {
  const results: number[] = [];

  let submask = mask;

  while (true) {
    results.push(submask);

    if (submask === 0) {
      break;
    }

    submask = (submask - 1) & mask;
  }

  return results;
}

console.log(
  enumerateSubmasks(0b1101).map(
    (value) => value.toString(2)
  )
);
```

The expression:

```typescript
(submask - 1) & mask
```

moves to the next smaller submask.

Complexity:

* Time: O(2ᵏ), where `k` is the number of set bits.
* Auxiliary space: O(2ᵏ) for the returned list.

If submasks are processed immediately instead of collected, auxiliary space can be O(1).

# 🗁 Bit Manipulation Applications

### 🖆 Permission Flags

Permissions can be represented using individual bits.

```typescript
const READ = 1 << 0;
const WRITE = 1 << 1;
const DELETE = 1 << 2;
const ADMIN = 1 << 3;

let permissions = READ | WRITE;

function hasPermission(
  current: number,
  permission: number
): boolean {
  return (current & permission) === permission;
}

function grantPermission(
  current: number,
  permission: number
): number {
  return current | permission;
}

function revokePermission(
  current: number,
  permission: number
): number {
  return current & ~permission;
}

console.log(hasPermission(permissions, READ));
// true

permissions = grantPermission(permissions, DELETE);

console.log(hasPermission(permissions, DELETE));
// true

permissions = revokePermission(permissions, WRITE);

console.log(hasPermission(permissions, WRITE));
// false
```

This pattern is useful in systems where several independent Boolean flags must be stored together.

### 🖆 Feature Flags

An application may enable or disable features through a bitmask.

```typescript
const FEATURES = {
  DARK_MODE: 1 << 0,
  NOTIFICATIONS: 1 << 1,
  ANALYTICS: 1 << 2,
  BETA_ACCESS: 1 << 3
} as const;

let enabledFeatures =
  FEATURES.DARK_MODE |
  FEATURES.NOTIFICATIONS;

const isAnalyticsEnabled =
  (enabledFeatures & FEATURES.ANALYTICS) !== 0;

console.log(isAnalyticsEnabled);
// false
```

### 🖆 Network Masks and Low-Level Systems

Bitwise operations are frequently used in:

* IP address and subnet calculations.
* Binary protocol parsing.
* Hardware register manipulation.
* Memory alignment.
* Compression algorithms.
* Cryptographic primitives.
* File format parsing.

These applications often depend on exact integer widths and signedness, so language-specific bitwise semantics must be understood carefully.

# 🗁 Common Bit Manipulation Patterns

### 🖆 Clear the Lowest Set Bit

```typescript
value & (value - 1)
```

Useful for:

* Counting set bits.
* Removing selected flags.
* Iterating over set bits.

### 🖆 Isolate the Lowest Set Bit

```typescript
value & -value
```

Useful for:

* Fenwick Tree operations.
* Finding a distinguishing bit.
* Working with sparse bitmasks.

### 🖆 Check Whether Exactly One Bit Is Set

```typescript
value > 0 && (value & (value - 1)) === 0
```

Useful for checking powers of two.

### 🖆 Check Whether Two Numbers Have Opposite Sign Bits

For 32-bit signed integers:

```typescript
function haveDifferentSignBits(
  first: number,
  second: number
): boolean {
  return ((first ^ second) < 0);
}
```

This checks the sign bits of their 32-bit representations, not arbitrary JavaScript Number signs.

### 🖆 Swap Two Integers Using XOR

```typescript
function xorSwap(
  first: number,
  second: number
): [number, number] {
  first ^= second;
  second ^= first;
  first ^= second;

  return [first, second];
}

console.log(xorSwap(5, 9));
// [9, 5]
```

This technique demonstrates XOR properties, but it is generally not recommended in production code.

Destructuring assignment is clearer:

```typescript
[first, second] = [second, first];
```

### 🖆 Check Whether Two Numbers Have Exactly One Different Bit

The XOR of two numbers contains a set bit wherever the inputs differ.

Therefore, exactly one differing bit exists when the XOR result is a power of two.

```typescript
function differByOneBit(
  first: number,
  second: number
): boolean {
  const difference = (first ^ second) >>> 0;

  return (
    difference !== 0 &&
    (difference & (difference - 1)) === 0
  );
}

console.log(differByOneBit(5, 7));
// true
```

# 🗁 Bit Manipulation Complexity

### 🖆 Time Complexity

For fixed-width integer operations, bitwise operations are generally treated as O(1).

| Operation | Typical complexity |
|---|---:|
| AND | O(1) |
| OR | O(1) |
| XOR | O(1) |
| NOT | O(1) |
| Shift | O(1) |
| Set a bit | O(1) |
| Clear a bit | O(1) |
| Toggle a bit | O(1) |
| Check a bit | O(1) |
| Count set bits with Kernighan's algorithm | O(k) |

Here, `k` is the number of set bits.

For BigInt, the cost depends on the number of bits and the underlying implementation.

### 🖆 Space Complexity

Individual bitwise operations generally use O(1) additional space for fixed-width integers.

Bitmask algorithms may use more memory when storing:

* Arrays indexed by masks.
* DP states.
* Collections of subsets.
* Visited-state information.

For a bitmask DP with `n` elements, the state array commonly requires:

\[
O(2^n)
\]

space.

# 🗁 Common Bit Manipulation Mistakes

### 🖆 Ignoring Signed 32-Bit Conversion

JavaScript Number-based bitwise operations do not preserve arbitrary-width integer values.

Values are converted to 32-bit integers.

Use BigInt for wider bit representations.

### 🖆 Confusing AND and OR

AND preserves bits that are set in both operands.

OR sets bits that are present in either operand.

Using the wrong operator can corrupt bitmask state.

### 🖆 Incorrect Bit Position

Bit positions start at zero.

```text
Bit:       8 4 2 1
Position:  3 2 1 0
```

Always verify the intended position before applying a mask.

### 🖆 Incorrect Operator Precedence

Bitwise operators have different precedence levels.

Use parentheses to make expressions explicit.

```typescript
const isSet = (value & (1 << position)) !== 0;
```

This is clearer and safer than relying on implicit precedence.

### 🖆 Mixing Number and BigInt

This is invalid:

```typescript
const result = 1n | 1;
```

Both operands must use the same numeric type.

Correct:

```typescript
const result = 1n | 1n;
```

### 🖆 Using Bitwise Operations for Arbitrary Integers

A JavaScript Number may safely represent integers larger than the signed 32-bit range, but ordinary bitwise operators cannot preserve all those bits.

Use BigInt when exact wide-integer bit manipulation is required.

### 🖆 Forgetting the Universe Size

The expression:

```typescript
~mask
```

flips every bit in the underlying representation.

When representing a finite set, restrict the result to the intended number of bits.

For a universe of `n` elements:

```typescript
const fullMask = (1 << n) - 1;
const complement = (~mask) & fullMask;
```

This Number-based approach requires a suitably small `n`. For larger universes, use BigInt.

# 🗁 Practical Problem-Solving Checklist

### 🖆 Before Implementation

* [ ] Identify whether the problem involves binary representation.
* [ ] Determine the required integer width.
* [ ] Choose Number or BigInt.
* [ ] Identify the relevant bit positions.
* [ ] Determine whether signed or unsigned behavior matters.
* [ ] Check whether the input can contain negative values.
* [ ] Identify whether the problem can be represented using a bitmask.

### 🖆 During Implementation

* [ ] Use the correct bitwise operator.
* [ ] Start bit positions at zero.
* [ ] Use parentheses around masks and comparisons.
* [ ] Avoid mixing Number and BigInt.
* [ ] Preserve unrelated bits when updating flags.
* [ ] Validate shift positions and integer ranges.

### 🖆 After Implementation

* [ ] Test zero.
* [ ] Test one.
* [ ] Test powers of two.
* [ ] Test values with multiple set bits.
* [ ] Test negative values when supported.
* [ ] Test the highest supported bit position.
* [ ] Verify signed and unsigned behavior.
* [ ] Analyze the number of bits and state-space size.

# 🗁 Summary

Bit Manipulation operates directly on binary representations using AND, OR, XOR, NOT, and shift operations.

Important techniques include:

* Setting, clearing, toggling, and checking bits.
* Counting set bits.
* Detecting powers of two.
* Finding unique elements using XOR.
* Representing sets using bitmasks.
* Generating subsets.
* Enumerating submasks.
* Implementing Bitmask Dynamic Programming.

Bit Manipulation is especially useful when an algorithm needs compact state representation or efficient operations on collections of Boolean flags.

In JavaScript and TypeScript, understanding the difference between 32-bit Number-based bitwise operations and arbitrary-width BigInt operations is essential for writing correct implementations.
