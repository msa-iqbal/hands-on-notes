# Anagrams

An anagram is a word or sequence formed by rearranging the characters of another word or sequence while preserving the same character frequencies.

Anagram problems are common in string algorithms, text processing, data validation, and coding interviews.

For example:

```text
listen → silent
```

Both strings contain exactly the same characters with identical frequencies, but their character order differs.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand anagram fundamentals.
* Determine whether two strings are anagrams.
* Use character frequency counting.
* Solve anagram problems using sorting.
* Implement efficient hash-map-based solutions.
* Group multiple anagrams.
* Find anagrams inside another string.
* Understand Unicode and normalization considerations.
* Analyze time and space complexity.

# 🗁 Understanding Anagrams

Two strings are anagrams if they contain the same characters with the same frequencies.

### 🖆 Basic Example

Consider:

```text
String A: LISTEN
String B: SILENT
```

Character frequencies:

| Character | String A | String B |
|---|---:|---:|
| L | 1 | 1 |
| I | 1 | 1 |
| S | 1 | 1 |
| T | 1 | 1 |
| E | 1 | 1 |
| N | 1 | 1 |

Both strings have identical character frequencies.

Therefore, they are anagrams.

### 🖆 Non-Anagram Example

```text
String A: HELLO
String B: WORLD
```

The character frequencies differ, so the strings are not anagrams.

### 🖆 Important Properties

Two strings must satisfy all these conditions to be anagrams:

* They must contain the same number of elements.
* They must contain the same character values.
* Each character must appear the same number of times.
* Character order does not matter.

For example:

```text
aabbcc
abcabc
```

These are anagrams because both contain:

```text
a: 2
b: 2
c: 2
```

# 🗁 Anagram Checking With Sorting

One straightforward approach is to sort both strings and compare the resulting sequences.

If two strings are anagrams, their sorted representations will be identical.

### 🖆 Algorithm Concept

```text
Input A: listen
Input B: silent

Sort A: eilnst
Sort B: eilnst

Comparison: Equal
Result: Anagram
```

### 🖆 TypeScript Implementation

```typescript
function areAnagrams(
  first: string,
  second: string
): boolean {
  if (first.length !== second.length) {
    return false;
  }

  const sortedFirst = [...first].sort().join("");
  const sortedSecond = [...second].sort().join("");

  return sortedFirst === sortedSecond;
}

console.log(areAnagrams("listen", "silent"));
// true

console.log(areAnagrams("hello", "world"));
// false
```

This implementation compares Unicode code points and performs case-sensitive comparison.

### 🖆 Complexity Analysis

Let `n` represent the number of Unicode code points in each input string.

| Operation | Complexity |
|---|---:|
| Convert to arrays | `O(n)` |
| Sort first string | `O(n log n)` |
| Sort second string | `O(n log n)` |
| Compare sorted strings | `O(n)` |
| Total time | `O(n log n)` |
| Auxiliary space | `O(n)` |

Sorting provides a simple and readable solution, but it is not the most efficient approach for large inputs.

# 🗁 Anagram Checking With Character Frequency

A more efficient approach counts how many times each character appears.

If both strings have identical character frequencies, they are anagrams.

### 🖆 Algorithm Concept

For:

```text
String A: aabbc
String B: bacab
```

Frequency table:

| Character | String A | String B |
|---|---:|---:|
| a | 2 | 2 |
| b | 2 | 2 |
| c | 1 | 1 |

The frequency tables match.

### 🖆 Using a Map

A JavaScript `Map` can store character frequencies.

```typescript
function areAnagramsWithMap(
  first: string,
  second: string
): boolean {
  const firstCharacters = [...first];
  const secondCharacters = [...second];

  if (firstCharacters.length !== secondCharacters.length) {
    return false;
  }

  const frequencies = new Map<string, number>();

  for (const character of firstCharacters) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of secondCharacters) {
    const count = frequencies.get(character);

    if (count === undefined || count === 0) {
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

console.log(areAnagramsWithMap("listen", "silent"));
// true

console.log(areAnagramsWithMap("hello", "world"));
// false
```

The first traversal increments character counts.

The second traversal decrements those counts.

If a character is missing or its remaining count is zero, the strings cannot be anagrams.

### 🖆 Complexity Analysis

Let `n` be the number of code points in each string.

| Measurement | Complexity |
|---|---:|
| Time | `O(n)` average |
| Auxiliary space | `O(k)` |

Here, `k` represents the number of distinct characters.

Map operations have average constant-time behavior under typical JavaScript implementations.

# 🗁 Anagram Checking With a Fixed Frequency Array

If the problem guarantees a limited character set, an array can replace a map.

For lowercase English letters (`a-z`), only 26 frequency positions are required.

### 🖆 Character Index Mapping

Each lowercase English letter maps to an array position:

```text
a → 0
b → 1
c → 2
...
z → 25
```

The mapping is calculated using:

```typescript
const index = character.charCodeAt(0) - 97;
```

### 🖆 TypeScript Implementation

```typescript
function areLowercaseEnglishAnagrams(
  first: string,
  second: string
): boolean {
  if (first.length !== second.length) {
    return false;
  }

  const frequencies = new Array<number>(26).fill(0);

  for (let index = 0; index < first.length; index++) {
    const firstIndex = first.charCodeAt(index) - 97;
    const secondIndex = second.charCodeAt(index) - 97;

    if (
      firstIndex < 0 || firstIndex >= 26 ||
      secondIndex < 0 || secondIndex >= 26
    ) {
      throw new Error("Only lowercase English letters are supported.");
    }

    frequencies[firstIndex]++;
    frequencies[secondIndex]--;
  }

  return frequencies.every(count => count === 0);
}

console.log(
  areLowercaseEnglishAnagrams("listen", "silent")
);
// true
```

This implementation validates the alphabet assumption and compares both strings in one traversal.

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n + 26)` |
| Auxiliary space | `O(26)` |

Since the alphabet size is fixed:

* Time simplifies to `O(n)`.
* Auxiliary space simplifies to `O(1)`.

This approach is efficient when the input alphabet is strictly limited to lowercase English letters.

# 🗁 Case-Insensitive Anagrams

Basic anagram algorithms are case-sensitive.

For example:

```text
Listen
silent
```

These strings are not identical under case-sensitive comparison.

To ignore casing, convert both strings to a common case before comparing their character frequencies.

### 🖆 TypeScript Implementation

```typescript
function areCaseInsensitiveAnagrams(
  first: string,
  second: string
): boolean {
  return areAnagramsWithMap(
    first.toLowerCase(),
    second.toLowerCase()
  );
}

console.log(
  areCaseInsensitiveAnagrams("Listen", "SILENT")
);
// true
```

This uses general lowercase conversion. Locale-specific casing rules may require locale-aware processing.

# 🗁 Anagrams With Spaces and Punctuation

Some anagram problems ignore spaces and punctuation.

For example:

```text
Conversation
Voices rant on
```

After removing spaces and converting to lowercase:

```text
conversation
voicesranton
```

The strings contain the same characters with identical frequencies.

### 🖆 Normalization Approach

```typescript
function normalizeAnagramText(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^a-z0-9]/g, "");
}

function areSentenceAnagrams(
  first: string,
  second: string
): boolean {
  return areAnagramsWithMap(
    normalizeAnagramText(first),
    normalizeAnagramText(second)
  );
}

console.log(
  areSentenceAnagrams(
    "Conversation",
    "Voices rant on"
  )
);
// true
```

This example uses ASCII letters and digits as the accepted character set.

For multilingual text, use Unicode-aware normalization and character classification.

# 🗁 Grouping Anagrams

Grouping anagrams means placing strings with identical character frequencies into the same group.

Consider:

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

The strings within each group are anagrams of one another.

### 🖆 Using Sorted Strings as Keys

A sorted version of each string can serve as a grouping key.

```typescript
function groupAnagrams(words: string[]): string[][] {
  const groups = new Map<string, string[]>();

  for (const word of words) {
    const key = [...word].sort().join("");

    const group = groups.get(key) ?? [];

    group.push(word);

    groups.set(key, group);
  }

  return [...groups.values()];
}

console.log(
  groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
);
```

### 🖆 Complexity Analysis

Let:

* `n` = number of words.
* `m` = maximum length of a word.

| Measurement | Complexity |
|---|---:|
| Sorting each word | `O(m log m)` |
| Processing all words | `O(n × m log m)` |
| Auxiliary space | `O(nm)` for keys and grouped references |

The exact space requirement depends on the number of distinct groups and the storage of key strings.

### 🖆 Grouping With Character Frequency Keys

For lowercase English letters, a frequency signature can replace sorting.

```typescript
function groupLowercaseAnagrams(
  words: string[]
): string[][] {
  const groups = new Map<string, string[]>();

  for (const word of words) {
    const frequencies = new Array<number>(26).fill(0);

    for (const character of word) {
      const index = character.charCodeAt(0) - 97;

      if (index < 0 || index >= 26) {
        throw new Error(
          "Only lowercase English letters are supported."
        );
      }

      frequencies[index]++;
    }

    const key = frequencies.join("#");

    const group = groups.get(key) ?? [];

    group.push(word);

    groups.set(key, group);
  }

  return [...groups.values()];
}
```

### 🖆 Complexity Analysis

Let `n` be the number of words and `m` the maximum word length.

| Measurement | Complexity |
|---|---:|
| Frequency counting | `O(nm)` |
| Signature construction | `O(26n)` |
| Total time | `O(nm)` |
| Auxiliary space | `O(nm)` for stored keys and groups |

The fixed alphabet size makes the signature construction constant work per word, apart from its frequency-array representation.

# 🗁 Finding Anagrams in a String

Another common problem asks for every starting index where an anagram of a pattern occurs inside a larger string.

Example:

```text
Text:    cbaebabacd
Pattern: abc

Matches:
Index 0 → cba
Index 6 → bac

Output: [0, 6]
```

A sliding-window technique can solve this efficiently.

### 🖆 Sliding Window Concept

The window size is equal to the pattern length.

For every window:

1. Maintain its character frequencies.
2. Compare them with the pattern frequencies.
3. Move the window forward by removing one character and adding another.
4. Record the starting index whenever the frequencies match.

### 🖆 TypeScript Implementation

The following implementation assumes lowercase English letters.

```typescript
function findAnagramIndices(
  text: string,
  pattern: string
): number[] {
  const result: number[] = [];

  const n = text.length;
  const m = pattern.length;

  if (m === 0 || m > n) {
    return result;
  }

  const patternCount = new Array<number>(26).fill(0);
  const windowCount = new Array<number>(26).fill(0);

  function getIndex(character: string): number {
    const index = character.charCodeAt(0) - 97;

    if (index < 0 || index >= 26) {
      throw new Error(
        "Only lowercase English letters are supported."
      );
    }

    return index;
  }

  for (let index = 0; index < m; index++) {
    patternCount[getIndex(pattern[index])]++;
    windowCount[getIndex(text[index])]++;
  }

  function sameFrequencies(): boolean {
    for (let index = 0; index < 26; index++) {
      if (patternCount[index] !== windowCount[index]) {
        return false;
      }
    }

    return true;
  }

  if (sameFrequencies()) {
    result.push(0);
  }

  for (let index = m; index < n; index++) {
    const outgoingIndex = getIndex(text[index - m]);
    const incomingIndex = getIndex(text[index]);

    windowCount[outgoingIndex]--;
    windowCount[incomingIndex]++;

    if (sameFrequencies()) {
      result.push(index - m + 1);
    }
  }

  return result;
}

console.log(
  findAnagramIndices("cbaebabacd", "abc")
);
// [0, 6]
```

### 🖆 Complexity Analysis

Let:

* `n` = text length.
* `m` = pattern length.
* `k` = alphabet size.

| Operation | Complexity |
|---|---:|
| Initial frequency construction | `O(m)` |
| Sliding window updates | `O(n)` |
| Frequency comparisons | `O(nk)` |
| Total time | `O(nk)` |
| Auxiliary space | `O(k)` excluding result storage |

For a fixed alphabet of 26 lowercase English letters, this simplifies to:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

# 🗁 Unicode Considerations

Anagram algorithms must define what counts as a character.

JavaScript strings use UTF-16 code units, while user-perceived characters can contain multiple Unicode code points.

### 🖆 Code-Point-Based Comparison

Use `Array.from()` or spread syntax when the algorithm should operate on Unicode code points.

```typescript
function areUnicodeAnagrams(
  first: string,
  second: string
): boolean {
  return areAnagramsWithMap(first, second);
}
```

The earlier `areAnagramsWithMap()` implementation already converts both strings into arrays of code points.

### 🖆 Canonical Unicode Equivalence

Visually identical strings can have different Unicode representations.

For example:

```typescript
const first = "\u00E9";
const second = "e\u0301";

console.log(first === second);
// false
```

Normalize both inputs before comparing:

```typescript
function areNormalizedAnagrams(
  first: string,
  second: string
): boolean {
  return areAnagramsWithMap(
    first.normalize("NFC"),
    second.normalize("NFC")
  );
}

console.log(
  areNormalizedAnagrams("\u00E9", "e\u0301")
);
// true
```

### 🖆 Grapheme-Based Anagrams

If the problem defines characters as user-perceived grapheme clusters, segment both strings consistently.

```typescript
function getGraphemes(text: string): string[] {
  const segmenter = new Intl.Segmenter(
    undefined,
    { granularity: "grapheme" }
  );

  return Array.from(
    segmenter.segment(text),
    item => item.segment
  );
}

function areGraphemeAnagrams(
  first: string,
  second: string
): boolean {
  const firstCharacters = getGraphemes(first);
  const secondCharacters = getGraphemes(second);

  if (firstCharacters.length !== secondCharacters.length) {
    return false;
  }

  const frequencies = new Map<string, number>();

  for (const character of firstCharacters) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of secondCharacters) {
    const count = frequencies.get(character);

    if (count === undefined || count === 0) {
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

This approach compares grapheme clusters, which is useful when the application treats each visible character as one element.

# 🗁 Anagram Algorithm Comparison

| Approach | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Sorting | `O(n log n)` | `O(n)` |
| Frequency map | `O(n)` average | `O(k)` |
| Fixed frequency array | `O(n)` | `O(1)` for fixed alphabet |
| Grouping with sorting | `O(w × m log m)` | `O(wm)` |
| Grouping with frequency keys | `O(wm)` for fixed alphabet | `O(wm)` |
| Sliding-window anagram search | `O(n)` for fixed alphabet | `O(1)` for fixed alphabet |

Where:

* `n` = input string length.
* `k` = number of distinct characters.
* `w` = number of words.
* `m` = maximum word length.

### 🖆 Choosing an Approach

| Requirement | Recommended Approach |
|---|---|
| Simple anagram validation | Sorting |
| Efficient general Unicode code-point comparison | Frequency map |
| Lowercase English letters only | Fixed frequency array |
| Group words into anagrams | Hash map with frequency signatures |
| Find anagram occurrences in text | Sliding window |
| Compare visible characters | Grapheme segmentation |

# 🗁 Common Mistakes

### 🖆 Comparing Only Character Sets

These strings contain the same unique characters:

```text
aabb
abbb
```

However, they are not anagrams because their frequencies differ.

Always compare character counts, not only the set of unique characters.

### 🖆 Forgetting String Length

Different-length strings cannot be anagrams under ordinary one-to-one character comparison.

Check lengths before performing more expensive work.

### 🖆 Ignoring Case Sensitivity

`Listen` and `silent` are not anagrams under case-sensitive comparison.

Define whether case differences should be ignored.

### 🖆 Assuming a Fixed Alphabet Without Validation

A 26-element array only works for the explicitly supported lowercase English alphabet.

Other characters can produce invalid array indexes or incorrect results.

### 🖆 Using UTF-16 Length for Code-Point Algorithms

A supplementary Unicode character occupies two UTF-16 code units but one Unicode code point.

Convert both strings into the same representation before comparing lengths or frequencies.

### 🖆 Forgetting Unicode Normalization

Canonically equivalent text can have different underlying code-point sequences.

Normalize both inputs when canonical equivalence is part of the problem definition.

# 🗁 Practical Exercises

### 🖆 Exercise: Valid Anagram

Write a function that checks whether two strings are anagrams using a frequency map.

Expected examples:

```typescript
areAnagramsWithMap("anagram", "nagaram");
// true

areAnagramsWithMap("rat", "car");
// false
```

### 🖆 Exercise: Group Anagrams

Group words that contain identical character frequencies.

Expected example:

```typescript
groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"]);

// [
//   ["eat", "tea", "ate"],
//   ["tan", "nat"],
//   ["bat"]
// ]
```

### 🖆 Exercise: Find All Anagram Indices

Find every starting position where a pattern's anagram appears in a text.

Expected example:

```typescript
findAnagramIndices("cbaebabacd", "abc");
// [0, 6]
```

### 🖆 Exercise: First Unique Character

Find the index of the first character that appears exactly once.

Expected example:

```typescript
firstUniqueCharacter("leetcode");
// 0

firstUniqueCharacter("loveleetcode");
// 2
```

### 🖆 Exercise: Check Case-Insensitive Anagrams

Implement an anagram checker that ignores uppercase and lowercase differences.

Expected example:

```typescript
areCaseInsensitiveAnagrams("Listen", "Silent");
// true
```

### 🖆 Exercise: Unicode Anagrams

Implement an anagram checker that:

* Normalizes both strings using NFC.
* Compares Unicode code points.
* Preserves character frequency.
* Does not assume an ASCII-only alphabet.

# 🗁 Key Takeaways

* Anagrams contain identical characters with identical frequencies, regardless of order.
* Sorting provides a straightforward `O(n log n)` solution.
* Frequency maps provide an average `O(n)` solution.
* Fixed-size frequency arrays are efficient when the alphabet is known and limited.
* Hash maps can group multiple anagrams using canonical frequency signatures.
* Sliding windows efficiently locate anagrams inside larger strings.
* Case sensitivity, punctuation, and whitespace rules must be defined explicitly.
* Unicode-aware anagram algorithms must account for code points, normalization, and potentially grapheme clusters.
