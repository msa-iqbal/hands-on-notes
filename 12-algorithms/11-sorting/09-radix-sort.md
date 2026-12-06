# Radix Sort

Radix Sort is a **non-comparison-based sorting algorithm** that sorts values by processing individual digits or character positions.

Instead of comparing complete values, Radix Sort distributes elements into groups based on a particular digit, processes those groups, and combines them in an ordered sequence.

It typically uses a stable sorting algorithm, such as Counting Sort, to sort elements by individual digits.

Radix Sort is particularly useful for:

* Integers with a manageable number of digits.
* Fixed-width numeric identifiers.
* Strings with bounded character sets.
* Large collections of values where digit-based processing is efficient.

Its time complexity is commonly expressed as:

\[
O(d(n+b))
\]

Where:

* \(n\) is the number of elements.
* \(d\) is the number of digit positions.
* \(b\) is the digit base or radix.

For decimal numbers, \(b=10\).

# 🗁 Core Concept

Consider the following array:

```typescript
const numbers = [170, 45, 75, 90, 802, 24, 2, 66];
```

Radix Sort processes the digits from the least significant digit to the most significant digit.

The sorting order is determined by three passes:

* Units digit.
* Tens digit.
* Hundreds digit.

The array becomes sorted after processing all required digit positions.

# 🗁 Types of Radix Sort

There are two major approaches.

**Least Significant Digit (LSD) Radix Sort**

Starts with the least significant digit and moves toward the most significant digit.

For decimal integers:

```text
Units → Tens → Hundreds → ...
```

Each pass must use a stable sorting operation so that the ordering established by previous passes is preserved.

LSD Radix Sort is commonly used for fixed-width integers and strings.

**Most Significant Digit (MSD) Radix Sort**

Starts with the most significant digit and recursively or iteratively sorts groups according to subsequent digits.

For decimal integers:

```text
Hundreds → Tens → Units
```

MSD Radix Sort partitions values into buckets based on their leading digit, then processes each bucket independently.

It is useful for variable-length strings and prefix-oriented sorting.

# 🗁 LSD Radix Sort Example

Consider:

```typescript
const numbers = [170, 45, 75, 90, 802, 24, 2, 66];
```

**Pass One: Units Digit**

| Number | Units Digit |
|---:|---:|
| 170 | 0 |
| 45 | 5 |
| 75 | 5 |
| 90 | 0 |
| 802 | 2 |
| 24 | 4 |
| 2 | 2 |
| 66 | 6 |

After stable sorting by units digit:

```typescript
[170, 90, 802, 2, 24, 45, 75, 66]
```

**Pass Two: Tens Digit**

After stable sorting by tens digit:

```typescript
[802, 2, 24, 45, 66, 170, 75, 90]
```

For values with fewer digits, missing positions are treated as zero.

**Pass Three: Hundreds Digit**

After stable sorting by hundreds digit:

```typescript
[2, 24, 45, 66, 75, 90, 170, 802]
```

The array is now sorted in ascending order.

# 🗁 LSD Radix Sort Flow

```mermaid
flowchart TD
    A["Input Values"] --> B["Find Maximum Digit Length"]
    B --> C["Start at Least Significant Digit"]
    C --> D["Distribute Values by Current Digit"]
    D --> E["Stable Sort by Digit"]
    E --> F["Collect Values in Digit Order"]
    F --> G{"More Digit Positions?"}
    G -->|Yes| H["Move to Next Digit"]
    H --> D
    G -->|No| I["Sorted Output"]
```

# 🗁 Understanding Digit Extraction

For a decimal integer, the digit at a particular position can be extracted using division and modulo.

The general formula is:

\[
digit =
\left\lfloor\frac{number}{place}\right\rfloor
\bmod 10
\]

Where:

* `number` is the input value.
* `place` represents the digit position.
* `10` is the decimal base.

Examples:

| Number | Place | Extracted Digit |
|---:|---:|---:|
| 472 | 1 | 2 |
| 472 | 10 | 7 |
| 472 | 100 | 4 |
| 805 | 10 | 0 |
| 805 | 100 | 8 |

TypeScript implementation:

```typescript
function getDigit(
  number: number,
  place: number
): number {
  return Math.floor(number / place) % 10;
}

console.log(getDigit(472, 1));   // 2
console.log(getDigit(472, 10));  // 7
console.log(getDigit(472, 100)); // 4
```

# 🗁 Counting Sort as a Radix Sort Subroutine

LSD Radix Sort requires a stable sorting operation for each digit position.

Counting Sort is a natural choice because each digit belongs to a small, fixed range.

For decimal numbers, the possible digit values are:

\[
0,1,2,3,4,5,6,7,8,9
\]

The counting array therefore contains only ten positions.

For each digit pass:

* Count the occurrences of each digit.
* Calculate cumulative counts.
* Traverse the input from right to left.
* Place each value at its correct output position.
* Decrement the corresponding cumulative count.

The stable placement preserves the ordering established by earlier passes.

# 🗁 LSD Radix Sort Implementation

The following implementation sorts non-negative safe integers in ascending order.

```typescript
function radixSort(values: number[]): number[] {
  if (values.length <= 1) {
    return [...values];
  }

  for (const value of values) {
    if (
      !Number.isSafeInteger(value) ||
      value < 0
    ) {
      throw new Error(
        "Radix Sort requires non-negative safe integers."
      );
    }
  }

  const arr = [...values];

  const max = Math.max(...arr);

  let place = 1;

  while (Math.floor(max / place) > 0) {
    const counts = new Array<number>(10).fill(0);

    const output = new Array<number>(arr.length);

    // Count occurrences of each digit.
    for (const value of arr) {
      const digit = Math.floor(value / place) % 10;

      counts[digit]++;
    }

    // Build cumulative counts.
    for (let i = 1; i < 10; i++) {
      counts[i] += counts[i - 1];
    }

    // Place values in stable order.
    for (let i = arr.length - 1; i >= 0; i--) {
      const value = arr[i];

      const digit = Math.floor(value / place) % 10;

      const position = counts[digit] - 1;

      output[position] = value;

      counts[digit]--;
    }

    // Prepare for the next digit position.
    for (let i = 0; i < arr.length; i++) {
      arr[i] = output[i];
    }

    place *= 10;
  }

  return arr;
}

const numbers = [
  170,
  45,
  75,
  90,
  802,
  24,
  2,
  66
];

console.log(radixSort(numbers));

// [2, 24, 45, 66, 75, 90, 170, 802]
```

# 🗁 Implementation Explanation

**Input Validation**

```typescript
for (const value of values) {
  if (
    !Number.isSafeInteger(value) ||
    value < 0
  ) {
    throw new Error(
      "Radix Sort requires non-negative safe integers."
    );
  }
}
```

This implementation uses decimal digit extraction and therefore accepts non-negative safe integers.

Negative values require a separate handling strategy.

**Finding the Maximum Value**

```typescript
const max = Math.max(...arr);
```

The maximum value determines how many decimal digit positions must be processed.

For example:

```typescript
const max = 802;
```

The algorithm processes:

```text
Units → Tens → Hundreds
```

**Processing Each Digit**

```typescript
let place = 1;

while (Math.floor(max / place) > 0) {
  // Process current digit.
  place *= 10;
}
```

The `place` variable represents the current decimal position.

| Place | Digit Position |
|---:|---|
| 1 | Units |
| 10 | Tens |
| 100 | Hundreds |
| 1000 | Thousands |

**Counting Digit Frequencies**

```typescript
const digit = Math.floor(value / place) % 10;

counts[digit]++;
```

Counts how frequently each digit occurs at the current position.

**Building Cumulative Counts**

```typescript
for (let i = 1; i < 10; i++) {
  counts[i] += counts[i - 1];
}
```

Transforms the frequency array into cumulative positions.

**Stable Output Placement**

```typescript
for (let i = arr.length - 1; i >= 0; i--) {
  const value = arr[i];

  const digit = Math.floor(value / place) % 10;

  const position = counts[digit] - 1;

  output[position] = value;

  counts[digit]--;
}
```

Traversing the input from right to left preserves the relative order of elements with equal current digits.

**Moving to the Next Digit**

```typescript
place *= 10;
```

Moves from units to tens, tens to hundreds, and so on.

# 🗁 Why Stability Is Essential

LSD Radix Sort depends on stable sorting at every digit position.

Consider:

```typescript
const numbers = [21, 11, 22, 12];
```

After sorting by units digit:

```typescript
[21, 11, 22, 12]
```

The relative order of `21` and `11` is preserved because both have units digit `1`.

The relative order of `22` and `12` is also preserved because both have units digit `2`.

Now sort by tens digit using a stable operation:

```typescript
[11, 12, 21, 22]
```

The previous ordering by units digit is preserved within groups having the same tens digit.

If an unstable sorting algorithm were used for the tens-digit pass, it could destroy the ordering established during the units-digit pass.

# 🗁 Handling Different Number Lengths

Consider:

```typescript
const numbers = [5, 25, 105, 2];
```

The numbers have different digit lengths.

LSD Radix Sort handles missing leading positions as zero.

Conceptually:

```text
005
025
105
002
```

After processing all digit positions, the result is:

```typescript
[2, 5, 25, 105]
```

Explicitly padding numbers with zeros is unnecessary when digit extraction uses division and modulo.

For example:

```typescript
Math.floor(5 / 100) % 10;
// 0
```

# 🗁 Handling Negative Integers

The basic implementation rejects negative values.

There are several strategies for supporting them.

**Separate Negative and Non-Negative Values**

* Separate negative and non-negative values.
* Convert negative values to their absolute magnitudes.
* Sort both groups independently using LSD Radix Sort.
* Reverse the sorted negative group.
* Restore negative signs.
* Append the non-negative group.

The negative group must be reversed because larger absolute values represent smaller negative numbers.

Example:

```typescript
function radixSortSigned(
  values: number[]
): number[] {
  for (const value of values) {
    if (!Number.isSafeInteger(value)) {
      throw new Error(
        "Expected safe integer values."
      );
    }
  }

  const negatives = values
    .filter(value => value < 0)
    .map(value => -value);

  const nonNegatives = values.filter(
    value => value >= 0
  );

  const sortedNegatives = radixSort(negatives)
    .reverse()
    .map(value => -value);

  const sortedNonNegatives = radixSort(nonNegatives);

  return [
    ...sortedNegatives,
    ...sortedNonNegatives
  ];
}

console.log(
  radixSortSigned([170, -45, 75, -90, 802, 24, -2, 66])
);

// [-90, -45, -2, 24, 66, 75, 170, 802]
```

This implementation also handles the empty negative or non-negative group because the basic Radix Sort returns an empty array for empty input.

The absolute value of `Number.MIN_SAFE_INTEGER` is still a safe integer, so the transformation remains valid for safe integer inputs.

# 🗁 Radix Sort with Different Bases

Radix Sort is not limited to decimal digits.

The radix determines how many possible digit values exist.

For example:

| Number System | Base |
|---|---:|
| Binary | 2 |
| Octal | 8 |
| Decimal | 10 |
| Hexadecimal | 16 |

For base \(b\), the digit extraction formula becomes:

\[
digit =
\left\lfloor\frac{number}{place}\right\rfloor
\bmod b
\]

The number of possible digit values is:

\[
0 \le digit < b
\]

A larger base reduces the number of passes but increases the number of buckets required for each pass.

# 🗁 MSD Radix Sort

Most Significant Digit Radix Sort starts by examining the leftmost digit.

Unlike LSD Radix Sort, MSD Radix Sort recursively or iteratively processes groups formed by the current digit.

Example:

```text
Input:
329, 457, 657, 839, 436, 720, 355

First digit:
3 → 329
4 → 457, 436
6 → 657
7 → 720
8 → 839

Then process each group using the next digit.
```

MSD Radix Sort is particularly useful for:

* Variable-length strings.
* Lexicographical sorting.
* Prefix-based grouping.
* Large collections of identifiers.

For variable-length strings, the implementation must define how shorter strings compare with longer strings sharing the same prefix.

# 🗁 Sorting Strings with Radix Sort

Radix Sort can sort strings by processing character positions.

For example:

```typescript
const words = [
  "pear",
  "apple",
  "banana",
  "kiwi",
  "grape"
];
```

String Radix Sort requires decisions about:

* Character encoding.
* Alphabet or character set.
* Case sensitivity.
* String length.
* Lexicographical ordering.
* How missing characters are handled.

For fixed-width strings, LSD processing can examine characters from right to left using a stable character-based counting sort.

For variable-length strings, MSD Radix Sort is often a natural choice.

A straightforward TypeScript implementation using character codes can be developed for a defined character set, but a generic Unicode-aware implementation requires additional design decisions because JavaScript strings use UTF-16 code units and Unicode code points are not always equivalent to user-perceived characters.

# 🗁 Complexity Analysis

Let:

* \(n\) represent the number of elements.
* \(d\) represent the maximum number of digit positions.
* \(b\) represent the radix or number of possible digit values.

Each digit pass performs:

* Counting: \(O(n)\)
* Cumulative count construction: \(O(b)\)
* Stable output placement: \(O(n)\)

Therefore, each pass requires:

\[
O(n+b)
\]

The algorithm processes \(d\) digit positions.

Total time complexity:

\[
O(d(n+b))
\]

For decimal Radix Sort, \(b=10\).

When the number of digit positions is bounded, the algorithm can approach linear time with respect to \(n\).

**Auxiliary Space**

The implementation uses:

* A counting array of size \(b\).
* An output array of size \(n\).

Therefore:

\[
O(n+b)
\]

# 🗁 Complexity Summary

| Property | Complexity |
|---|---:|
| Best time | \(O(d(n+b))\) |
| Average time | \(O(d(n+b))\) |
| Worst time | \(O(d(n+b))\) |
| Auxiliary space | \(O(n+b)\) |
| Comparison-based | No |
| Stable | Yes, with stable digit sorting |
| In-place | Standard implementation is not |

The time complexity depends on the number of digit positions and the chosen radix, not only on the number of input elements.

# 🗁 Radix Sort vs Counting Sort

Both algorithms are non-comparison-based, but they solve different sorting problems.

| Characteristic | Counting Sort | Radix Sort |
|---|---|---|
| Main technique | Count complete keys | Process individual digits |
| Key requirement | Bounded integer range | Values with processable digits |
| Typical time | \(O(n+k)\) | \(O(d(n+b))\) |
| Auxiliary space | \(O(n+k)\) | \(O(n+b)\) |
| Stable | Can be stable | Depends on stable digit sorting |
| Common use | Bounded integer values | Large integers and strings |

Counting Sort can be used as a stable subroutine inside Radix Sort.

# 🗁 Radix Sort vs Other Sorting Algorithms

| Algorithm | Average Time | Worst Time | Auxiliary Space |
|---|---:|---:|---:|
| Radix Sort | \(O(d(n+b))\) | \(O(d(n+b))\) | \(O(n+b)\) |
| Counting Sort | \(O(n+k)\) | \(O(n+k)\) | \(O(n+k)\) |
| Merge Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) |
| Quick Sort | \(O(n\log n)\) | \(O(n^2)\) | Typically \(O(\log n)\) |
| Heap Sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) |

These complexities use different parameters and should not be compared without considering the input representation, digit count, radix, and key range.

# 🗁 Advantages

* Does not rely on pairwise comparisons.
* Can achieve near-linear time for bounded digit lengths and radix.
* Performs well on large collections of fixed-width integers.
* Can be stable when each digit pass uses a stable sorting algorithm.
* Can sort strings and identifiers with suitable character processing.
* Counting Sort provides an efficient digit-sorting subroutine.

# 🗁 Disadvantages

* Requires additional memory for output and digit counting.
* Performance depends on the number of digit positions.
* Standard implementations require special handling for negative integers.
* Generic string sorting requires careful character and encoding decisions.
* Large radix values increase per-pass memory requirements.
* Not always faster than comparison-based algorithms for small datasets.

# 🗁 When to Use Radix Sort

Radix Sort is useful when:

* Sorting large collections of fixed-width integers.
* Values have a manageable number of digits.
* Stable sorting is required.
* The digit representation can be processed efficiently.
* Sorting identifiers or strings with a suitable character model.
* Comparison-based sorting is less efficient for the particular key domain.

It is less attractive when values have extremely long representations, the radix is expensive to process, or the input is small enough that a conventional sorting algorithm is simpler and faster.

# 🗁 Common Mistakes

* Confusing LSD Radix Sort with MSD Radix Sort.
* Processing digits in the wrong order for LSD sorting.
* Using an unstable sorting operation for digit passes.
* Forgetting to preserve the ordering established by earlier passes.
* Extracting digits with incorrect division or modulo operations.
* Processing too few digit positions.
* Ignoring zero-valued digits in intermediate positions.
* Rejecting or mishandling negative numbers without defining a strategy.
* Choosing an excessively large radix.
* Assuming Radix Sort always has \(O(n)\) time complexity.
* Ignoring the memory required for each stable digit pass.
* Assuming UTF-16 code units always represent individual user-perceived characters.

# 🗁 Practice Problems

**Fundamentals**

* Implement LSD Radix Sort for non-negative integers.
* Sort integers with different digit lengths.
* Implement digit extraction for a given place.
* Sort values using binary radix.
* Count the number of digit passes.
* Implement stable Counting Sort for individual digits.

**Intermediate**

* Extend Radix Sort to support negative integers.
* Sort fixed-width numeric identifiers.
* Implement Radix Sort using a configurable base.
* Compare decimal and binary radix implementations.
* Sort employee records by an integer identifier.
* Implement MSD Radix Sort for fixed-width strings.

**Advanced**

* Implement lexicographical string sorting.
* Sort variable-length strings using MSD Radix Sort.
* Design a Unicode-aware string sorting strategy.
* Compare Radix Sort with Counting Sort and Merge Sort.
* Analyze the performance of different radix sizes.
* Implement Radix Sort for large datasets and benchmark memory usage.

# 🗁 Key Takeaways

* Radix Sort is a non-comparison-based sorting algorithm.
* It sorts values by processing individual digits or character positions.
* LSD Radix Sort processes digits from least significant to most significant.
* MSD Radix Sort processes digits from most significant to least significant.
* LSD Radix Sort requires stable sorting at every digit position.
* Counting Sort is commonly used as its digit-sorting subroutine.
* Its time complexity is \(O(d(n+b))\).
* Its auxiliary space complexity is \(O(n+b)\).
* It is particularly effective for large collections of values with manageable digit lengths.
