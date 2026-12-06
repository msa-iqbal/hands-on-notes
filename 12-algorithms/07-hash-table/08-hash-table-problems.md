# Hash Table Problems

Hash tables are among the most useful data structures for solving algorithmic problems efficiently.

They provide expected constant-time insertion, deletion, and lookup, making them especially valuable when a problem requires:

* Detecting duplicate values.
* Counting occurrences.
* Finding relationships between elements.
* Checking whether values exist.
* Grouping related data.
* Tracking previously processed elements.
* Optimizing nested-loop solutions.

This document covers common hash table problem-solving patterns, practical implementations in TypeScript, complexity analysis, and interview-style challenges.

### 🖆 Learning Objectives

By the end of this document, you should understand how to:

* Recognize problems that benefit from hash tables.
* Use `Map` and `Set` effectively.
* Solve frequency-counting problems.
* Find pairs and complements efficiently.
* Group elements by computed keys.
* Detect duplicates and repeated patterns.
* Apply hash tables to strings and arrays.
* Analyze time and space complexity.
* Avoid common implementation mistakes.

# 🗁 Hash Table Problem-Solving Patterns

Most hash table problems can be categorized into a few recurring patterns.

| Pattern | Primary Data Structure | Typical Application |
|---|---|---|
| Frequency Counting | `Map` | Count occurrences |
| Membership Checking | `Set` | Detect existence |
| Complement Lookup | `Map` or `Set` | Find pairs |
| Grouping | `Map` | Group anagrams |
| Index Tracking | `Map` | Find element positions |
| Duplicate Detection | `Set` | Identify repeated values |
| Prefix Sum Lookup | `Map` | Find subarrays |
| Sliding Window Tracking | `Map` or `Set` | Analyze substrings |

### 🖆 General Problem-Solving Workflow

```mermaid
flowchart TD
    A["Read the Problem"] --> B["Identify Required Information"]
    B --> C{"Need Fast Lookup?"}
    C -->|Yes| D["Choose Map or Set"]
    C -->|No| E["Consider Other Data Structures"]
    D --> F["Define Key and Value"]
    F --> G["Design Lookup Strategy"]
    G --> H["Implement Algorithm"]
    H --> I["Analyze Complexity"]
    I --> J["Test Edge Cases"]
```

### 🖆 Choosing Map or Set

Use a `Set` when you only need to know whether a value exists.

```typescript
const visited = new Set<number>();

visited.add(10);

console.log(visited.has(10));
// true
```

Use a `Map` when you need to associate information with a key.

```typescript
const frequencies = new Map<number, number>();

frequencies.set(10, 3);

console.log(frequencies.get(10));
// 3
```

# 🗁 Frequency Counting Problems

Frequency counting is one of the most common hash table techniques.

A frequency map stores each distinct value as a key and its occurrence count as the associated value.

### 🖆 Count Element Frequencies

**Problem:** Given an array, count how many times each element appears.

Example:

```text
Input:  [1, 2, 2, 3, 1, 2]
Output: {1: 2, 2: 3, 3: 1}
```

Implementation:

```typescript
function countFrequencies(
  numbers: number[]
): Map<number, number> {
  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    frequencies.set(
      number,
      (frequencies.get(number) ?? 0) + 1
    );
  }

  return frequencies;
}

const result = countFrequencies([
  1, 2, 2, 3, 1, 2
]);

console.log([...result]);
// [[1, 2], [2, 3], [3, 1]]
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct elements.

### 🖆 Find the Most Frequent Element

**Problem:** Find the element that appears most frequently.

```typescript
function mostFrequent(
  numbers: number[]
): number | undefined {
  const frequencies = new Map<number, number>();

  let result: number | undefined;
  let maxFrequency = 0;

  for (const number of numbers) {
    const frequency =
      (frequencies.get(number) ?? 0) + 1;

    frequencies.set(number, frequency);

    if (frequency > maxFrequency) {
      maxFrequency = frequency;
      result = number;
    }
  }

  return result;
}

console.log(
  mostFrequent([1, 3, 2, 3, 4, 3, 2])
);
// 3
```

When multiple values have the same maximum frequency, this implementation returns the one that first reaches that frequency.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k).

### 🖆 First Non-Repeating Character

**Problem:** Find the first character that appears exactly once.

```typescript
function firstNonRepeatingCharacter(
  value: string
): string | null {
  const frequencies = new Map<string, number>();

  for (const character of value) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of value) {
    if (frequencies.get(character) === 1) {
      return character;
    }
  }

  return null;
}

console.log(
  firstNonRepeatingCharacter("swiss")
);
// w
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct characters.

This implementation iterates over Unicode code points using `for...of`. It does not treat every user-perceived grapheme cluster as a single character.

### 🖆 Majority Element

**Problem:** Find an element that appears more than half the time.

```typescript
function majorityElement(
  numbers: number[]
): number | null {
  const threshold = Math.floor(
    numbers.length / 2
  );

  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    const frequency =
      (frequencies.get(number) ?? 0) + 1;

    frequencies.set(number, frequency);

    if (frequency > threshold) {
      return number;
    }
  }

  return null;
}

console.log(
  majorityElement([2, 2, 1, 2, 3, 2, 2])
);
// 2
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k).

If the problem guarantees that a majority element exists, the Boyer–Moore Voting Algorithm can solve it in O(n) time and O(1) auxiliary space.

# 🗁 Pair and Complement Problems

Complement lookup is a powerful technique for replacing nested loops with hash table lookups.

Instead of comparing every pair, calculate the value needed to complete a condition and check whether it has already been seen.

### 🖆 Two Sum

**Problem:** Given an array of integers and a target, return the indices of two distinct elements whose sum equals the target.

Example:

```text
Input:
numbers = [2, 7, 11, 15]
target = 9

Output:
[0, 1]
```

Implementation:

```typescript
function twoSum(
  numbers: number[],
  target: number
): [number, number] | null {
  const seen = new Map<number, number>();

  for (let index = 0; index < numbers.length; index++) {
    const number = numbers[index];
    const complement = target - number;

    const previousIndex = seen.get(complement);

    if (previousIndex !== undefined) {
      return [previousIndex, index];
    }

    seen.set(number, index);
  }

  return null;
}

console.log(
  twoSum([2, 7, 11, 15], 9)
);
// [0, 1]
```

**How it works:**

1. Create a map of previously visited numbers and their indices.
2. Calculate the complement required to reach the target.
3. Check whether the complement exists.
4. If it exists, return both indices.
5. Otherwise, store the current number and its index.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 Two Sum with Duplicate Values

The algorithm also handles repeated values correctly.

```typescript
console.log(
  twoSum([3, 3], 6)
);
// [0, 1]
```

The current element is checked before it is inserted, ensuring that the same array position is not used twice.

### 🖆 Find Pair with Given Difference

**Problem:** Determine whether two distinct array elements have an absolute difference equal to a target.

```typescript
function hasPairWithDifference(
  numbers: number[],
  difference: number
): boolean {
  if (difference < 0) {
    return false;
  }

  const values = new Set(numbers);

  for (const number of values) {
    if (values.has(number + difference)) {
      if (difference > 0 || numbers.filter(
        value => value === number
      ).length > 1) {
        return true;
      }
    }
  }

  return false;
}

console.log(
  hasPairWithDifference([1, 5, 3, 4, 2], 2)
);
// true
```

For a more efficient implementation that handles zero difference without repeated array scans:

```typescript
function hasPairWithDifferenceOptimized(
  numbers: number[],
  difference: number
): boolean {
  if (difference < 0) {
    return false;
  }

  const values = new Set(numbers);

  if (difference === 0) {
    return values.size < numbers.length;
  }

  for (const number of values) {
    if (values.has(number + difference)) {
      return true;
    }
  }

  return false;
}
```

**Complexity analysis of the optimized implementation:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 Find Common Elements

**Problem:** Return unique elements that appear in both arrays.

```typescript
function commonElements(
  first: number[],
  second: number[]
): number[] {
  const lookup = new Set(first);
  const result = new Set<number>();

  for (const number of second) {
    if (lookup.has(number)) {
      result.add(number);
    }
  }

  return [...result];
}

console.log(
  commonElements(
    [1, 2, 2, 3, 4],
    [2, 3, 3, 5]
  )
);
// [2, 3]
```

**Complexity analysis:**

* Time: O(n + m) expected.
* Space: O(n + k), where `k` is the number of distinct common elements.

# 🗁 Grouping Problems

A hash map can group values that share a common property.

The computed property becomes the map key, and the associated value stores the group.

### 🖆 Group Anagrams

**Problem:** Group strings that contain the same characters in different orders.

Example:

```text
Input:
["eat", "tea", "tan", "ate", "nat", "bat"]

Output:
[
  ["eat", "tea", "ate"],
  ["tan", "nat"],
  ["bat"]
]
```

A simple solution uses sorted characters as the grouping key.

```typescript
function groupAnagrams(
  words: string[]
): string[][] {
  const groups = new Map<string, string[]>();

  for (const word of words) {
    const key = [...word]
      .sort()
      .join("");

    const group = groups.get(key) ?? [];

    group.push(word);

    groups.set(key, group);
  }

  return [...groups.values()];
}

console.log(
  groupAnagrams([
    "eat",
    "tea",
    "tan",
    "ate",
    "nat",
    "bat"
  ])
);
```

**Complexity analysis:**

Let `n` be the number of words and `k` be the maximum word length.

* Time: O(n × k log k).
* Space: O(n × k) for stored strings and grouping structures, excluding input storage.

### 🖆 Group by Frequency

**Problem:** Group numbers according to their occurrence count.

```typescript
function groupByFrequency(
  numbers: number[]
): Map<number, number[]> {
  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    frequencies.set(
      number,
      (frequencies.get(number) ?? 0) + 1
    );
  }

  const groups = new Map<number, number[]>();

  for (const [number, frequency] of frequencies) {
    const group = groups.get(frequency) ?? [];

    group.push(number);

    groups.set(frequency, group);
  }

  return groups;
}

const grouped = groupByFrequency([
  1, 1, 2, 2, 2, 3, 4, 4
]);

console.log([...grouped]);
// [[2, [1, 4]], [3, [2]], [1, [3]]]
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct input values.

# 🗁 Duplicate Detection Problems

A `Set` is especially effective when the problem only requires knowing whether a value has appeared before.

### 🖆 Contains Duplicate

**Problem:** Determine whether an array contains at least one duplicate.

```typescript
function containsDuplicate(
  numbers: number[]
): boolean {
  const seen = new Set<number>();

  for (const number of numbers) {
    if (seen.has(number)) {
      return true;
    }

    seen.add(number);
  }

  return false;
}

console.log(
  containsDuplicate([1, 2, 3, 1])
);
// true
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 Find All Duplicates

**Problem:** Return every value that appears more than once, without repeating duplicate results.

```typescript
function findDuplicates(
  numbers: number[]
): number[] {
  const seen = new Set<number>();
  const duplicates = new Set<number>();

  for (const number of numbers) {
    if (seen.has(number)) {
      duplicates.add(number);
    } else {
      seen.add(number);
    }
  }

  return [...duplicates];
}

console.log(
  findDuplicates([
    1, 2, 3, 2, 4, 1, 5, 2
  ])
);
// [2, 1]
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 First Repeated Element

**Problem:** Return the first element encountered for the second time.

```typescript
function firstRepeated(
  numbers: number[]
): number | undefined {
  const seen = new Set<number>();

  for (const number of numbers) {
    if (seen.has(number)) {
      return number;
    }

    seen.add(number);
  }

  return undefined;
}

console.log(
  firstRepeated([5, 1, 3, 2, 3, 1])
);
// 3
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

# 🗁 String Problems Using Hash Tables

Hash tables are useful for comparing characters, counting occurrences, and checking string properties.

### 🖆 Valid Anagram

**Problem:** Determine whether two strings contain exactly the same characters with the same frequencies.

```typescript
function isAnagram(
  first: string,
  second: string
): boolean {
  if (first.length !== second.length) {
    return false;
  }

  const frequencies = new Map<string, number>();

  for (const character of first) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of second) {
    const frequency = frequencies.get(character);

    if (frequency === undefined || frequency === 0) {
      return false;
    }

    if (frequency === 1) {
      frequencies.delete(character);
    } else {
      frequencies.set(character, frequency - 1);
    }
  }

  return frequencies.size === 0;
}

console.log(
  isAnagram("listen", "silent")
);
// true
```

This implementation compares Unicode code points and is case-sensitive.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct characters.

### 🖆 Character Frequency Comparison

```typescript
function sameCharacterFrequency(
  first: string,
  second: string
): boolean {
  if (first.length !== second.length) {
    return false;
  }

  const frequencies = new Map<string, number>();

  for (const character of first) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of second) {
    const count = frequencies.get(character);

    if (count === undefined) {
      return false;
    }

    if (count === 1) {
      frequencies.delete(character);
    } else {
      frequencies.set(character, count - 1);
    }
  }

  return frequencies.size === 0;
}
```

This is the same frequency-based principle used in anagram validation.

# 🗁 Prefix Sum and Hash Map Problems

A prefix sum combined with a hash map can solve subarray problems efficiently.

The key idea is to track previously encountered prefix sums and how many times each one has occurred.

### 🖆 Subarray Sum Equals K

**Problem:** Count the number of contiguous subarrays whose sum equals a target value `k`.

Example:

```text
Input:
numbers = [1, 1, 1]
k = 2

Output:
2
```

The matching subarrays are:

```text
[1, 1] at indices 0–1
[1, 1] at indices 1–2
```

Implementation:

```typescript
function subarraySum(
  numbers: number[],
  target: number
): number {
  const prefixCounts = new Map<number, number>();

  prefixCounts.set(0, 1);

  let prefixSum = 0;
  let result = 0;

  for (const number of numbers) {
    prefixSum += number;

    const required = prefixSum - target;

    result += prefixCounts.get(required) ?? 0;

    prefixCounts.set(
      prefixSum,
      (prefixCounts.get(prefixSum) ?? 0) + 1
    );
  }

  return result;
}

console.log(
  subarraySum([1, 1, 1], 2)
);
// 2
```

**Why initialize the map with `0 → 1`?**

It represents the empty prefix before processing the first element.

This allows a subarray beginning at index zero to be counted when its sum equals the target.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 Longest Subarray with Sum K

**Problem:** Find the maximum length of a contiguous subarray whose sum equals `k`.

```typescript
function longestSubarraySum(
  numbers: number[],
  target: number
): number {
  const firstOccurrence = new Map<number, number>();

  firstOccurrence.set(0, -1);

  let prefixSum = 0;
  let longest = 0;

  for (let index = 0; index < numbers.length; index++) {
    prefixSum += numbers[index];

    const required = prefixSum - target;

    const previousIndex =
      firstOccurrence.get(required);

    if (previousIndex !== undefined) {
      longest = Math.max(
        longest,
        index - previousIndex
      );
    }

    if (!firstOccurrence.has(prefixSum)) {
      firstOccurrence.set(prefixSum, index);
    }
  }

  return longest;
}

console.log(
  longestSubarraySum(
    [10, 5, 2, 7, 1, 9],
    15
  )
);
// 4
```

The algorithm stores the earliest index for each prefix sum because an earlier occurrence produces the longest possible subarray.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

# 🗁 Sliding Window and Hash Table Problems

Sliding window algorithms frequently use a hash map or set to track the contents of the current window.

### 🖆 Longest Substring Without Repeating Characters

**Problem:** Find the length of the longest substring without repeating characters.

Example:

```text
Input: "abcabcbb"
Output: 3

Longest substring: "abc"
```

Implementation:

```typescript
function longestUniqueSubstring(
  value: string
): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let longest = 0;

  const characters = [...value];

  for (
    let right = 0;
    right < characters.length;
    right++
  ) {
    const character = characters[right];

    const previousIndex = lastSeen.get(character);

    if (
      previousIndex !== undefined &&
      previousIndex >= left
    ) {
      left = previousIndex + 1;
    }

    lastSeen.set(character, right);

    longest = Math.max(
      longest,
      right - left + 1
    );
  }

  return longest;
}

console.log(
  longestUniqueSubstring("abcabcbb")
);
// 3
```

This implementation uses Unicode code points rather than UTF-16 code units for window positions.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct code points encountered.

### 🖆 Longest Substring with At Most K Distinct Characters

**Problem:** Find the maximum length of a substring containing at most `k` distinct characters.

```typescript
function longestSubstringAtMostKDistinct(
  value: string,
  k: number
): number {
  if (k <= 0) {
    return 0;
  }

  const characters = [...value];
  const frequencies = new Map<string, number>();

  let left = 0;
  let longest = 0;

  for (
    let right = 0;
    right < characters.length;
    right++
  ) {
    const character = characters[right];

    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );

    while (frequencies.size > k) {
      const leftCharacter = characters[left];

      const count = frequencies.get(leftCharacter)!;

      if (count === 1) {
        frequencies.delete(leftCharacter);
      } else {
        frequencies.set(
          leftCharacter,
          count - 1
        );
      }

      left++;
    }

    longest = Math.max(
      longest,
      right - left + 1
    );
  }

  return longest;
}

console.log(
  longestSubstringAtMostKDistinct(
    "eceba",
    2
  )
);
// 3
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(min(n, k + 1)).

# 🗁 Advanced Hash Table Problems

### 🖆 Longest Consecutive Sequence

**Problem:** Find the length of the longest sequence of consecutive integers in an unsorted array.

```typescript
function longestConsecutive(
  numbers: number[]
): number {
  const values = new Set(numbers);

  let longest = 0;

  for (const number of values) {
    if (values.has(number - 1)) {
      continue;
    }

    let current = number;
    let length = 1;

    while (values.has(current + 1)) {
      current++;
      length++;
    }

    longest = Math.max(longest, length);
  }

  return longest;
}

console.log(
  longestConsecutive([
    100, 4, 200, 1, 3, 2
  ])
);
// 4
```

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(n).

### 🖆 Top K Frequent Elements

**Problem:** Return the `k` most frequent elements.

The following solution uses a frequency map and bucket sort.

```typescript
function topKFrequent(
  numbers: number[],
  k: number
): number[] {
  if (k <= 0) {
    return [];
  }

  const frequencies = new Map<number, number>();

  for (const number of numbers) {
    frequencies.set(
      number,
      (frequencies.get(number) ?? 0) + 1
    );
  }

  const buckets: number[][] = Array.from(
    { length: numbers.length + 1 },
    () => []
  );

  for (const [number, frequency] of frequencies) {
    buckets[frequency].push(number);
  }

  const result: number[] = [];

  for (
    let frequency = buckets.length - 1;
    frequency >= 1 && result.length < k;
    frequency--
  ) {
    for (const number of buckets[frequency]) {
      result.push(number);

      if (result.length === k) {
        break;
      }
    }
  }

  return result;
}

console.log(
  topKFrequent(
    [1, 1, 1, 2, 2, 3],
    2
  )
);
// [1, 2]
```

The function assumes `k` does not exceed the number of distinct input values. If `k` is larger, it returns all distinct values.

**Complexity analysis:**

* Time: O(n + k), where `k` is the requested result count, with bucket traversal bounded by the input length.
* Space: O(n).

### 🖆 Isomorphic Strings

**Problem:** Determine whether two strings follow the same one-to-one character mapping.

Example:

```text
Input:
first = "egg"
second = "add"

Output: true
```

Implementation:

```typescript
function isIsomorphic(
  first: string,
  second: string
): boolean {
  const firstCharacters = [...first];
  const secondCharacters = [...second];

  if (
    firstCharacters.length !==
    secondCharacters.length
  ) {
    return false;
  }

  const forward = new Map<string, string>();
  const backward = new Map<string, string>();

  for (
    let index = 0;
    index < firstCharacters.length;
    index++
  ) {
    const a = firstCharacters[index];
    const b = secondCharacters[index];

    if (
      forward.has(a) &&
      forward.get(a) !== b
    ) {
      return false;
    }

    if (
      backward.has(b) &&
      backward.get(b) !== a
    ) {
      return false;
    }

    forward.set(a, b);
    backward.set(b, a);
  }

  return true;
}

console.log(
  isIsomorphic("egg", "add")
);
// true
```

Maintaining both maps ensures that the mapping is one-to-one.

**Complexity analysis:**

* Time: O(n) expected.
* Space: O(k), where `k` is the number of distinct characters.

# 🗁 Complexity Comparison

The following table summarizes the common hash table problem patterns.

| Problem | Expected Time | Auxiliary Space |
|---|---:|---:|
| Frequency Counting | O(n) | O(k) |
| Most Frequent Element | O(n) | O(k) |
| First Non-Repeating Character | O(n) | O(k) |
| Two Sum | O(n) | O(n) |
| Find Common Elements | O(n + m) | O(n + k) |
| Contains Duplicate | O(n) | O(n) |
| Group Anagrams | O(n × k log k) | O(n × k) |
| Subarray Sum Equals K | O(n) | O(n) |
| Longest Subarray with Sum K | O(n) | O(n) |
| Longest Unique Substring | O(n) | O(k) |
| Longest Consecutive Sequence | O(n) | O(n) |
| Top K Frequent Elements | O(n + k) | O(n) |

Here:

* `n` and `m` represent input collection sizes.
* `k` represents a number of distinct values, characters, or requested results depending on the problem.

All expected linear-time estimates rely on suitable hash distribution and expected constant-time map or set operations.

# 🗁 Common Mistakes and Optimization Techniques

### 🖆 Repeatedly Searching Arrays

Inefficient:

```typescript
function hasDuplicatesSlow(
  numbers: number[]
): boolean {
  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] === numbers[j]) {
        return true;
      }
    }
  }

  return false;
}
```

Time complexity: O(n²).

Optimized:

```typescript
function hasDuplicatesFast(
  numbers: number[]
): boolean {
  return new Set(numbers).size !== numbers.length;
}
```

Expected time complexity: O(n).

### 🖆 Overwriting Useful Information

For problems involving longest subarrays, storing the earliest occurrence of a prefix sum is often necessary.

Replacing it with a later occurrence may produce a shorter result.

### 🖆 Incorrectly Handling Zero

A map lookup can return `0`, which is a valid stored value.

Avoid treating zero as equivalent to a missing key.

Prefer:

```typescript
const value = map.get(key);

if (value !== undefined) {
  // Key exists and its stored value is available.
}
```

For maps where `undefined` itself is a valid stored value, use `map.has(key)` to distinguish absence from a stored `undefined`.

### 🖆 Ignoring Input Constraints

Consider:

* Empty arrays.
* Negative numbers.
* Duplicate values.
* Zero.
* Large input sizes.
* Unicode characters.
* Multiple valid answers.
* Whether input order must be preserved.

### 🖆 Choosing the Wrong Data Structure

Use:

* `Map` for key-value relationships.
* `Set` for uniqueness and membership.
* Arrays for ordered indexed collections.
* Heaps for repeated minimum or maximum extraction.
* Sorted arrays when binary search and ordered traversal are required.

# 🗁 Practice Problems

### 🖆 Beginner

* Contains Duplicate.
* Two Sum.
* Valid Anagram.
* First Unique Character in a String.
* Intersection of Two Arrays.
* Majority Element.
* Find All Duplicates.
* Count Element Frequencies.

### 🖆 Intermediate

* Group Anagrams.
* Top K Frequent Elements.
* Longest Consecutive Sequence.
* Subarray Sum Equals K.
* Longest Substring Without Repeating Characters.
* Isomorphic Strings.
* Longest Subarray with Sum K.
* Find All Pairs with a Given Sum.
* Longest Substring with At Most K Distinct Characters.

### 🖆 Advanced

* Minimum Window Substring.
* Subarrays with K Different Integers.
* Count Distinct Elements in Every Window.
* Four Sum II.
* Design a Randomized Set.
* LRU Cache.
* Time-Based Key-Value Store.
* Design a Duplicate Event Detection System.

# 🗁 Summary

Hash tables provide an efficient foundation for solving many array, string, and data-processing problems.

Key takeaways:

* Use `Map` when values need to be associated with keys.
* Use `Set` when uniqueness and membership are the primary concerns.
* Frequency maps solve counting and comparison problems.
* Complement lookup transforms many pair-search problems from O(n²) to O(n) expected time.
* Grouping uses computed keys to organize related values.
* Prefix sums and hash maps efficiently solve subarray problems.
* Sliding windows often combine maps and sets to track window contents.
* Hash table algorithms generally require additional memory.
* Expected O(1) lookup does not guarantee O(1) worst-case performance.
* Always consider input constraints, equality semantics, and edge cases.

Mastering these patterns makes it easier to recognize when a hash table can simplify an algorithm and improve its performance.
