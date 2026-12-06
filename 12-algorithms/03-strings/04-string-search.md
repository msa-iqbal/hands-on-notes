# String Search

String search is the process of finding a character, substring, or pattern within a larger string.

It is a fundamental operation in text processing, information retrieval, search engines, editors, compilers, and data validation.

String searching ranges from simple character lookup to advanced pattern-matching algorithms designed to process large texts efficiently.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand string-searching fundamentals.
* Search for characters and substrings.
* Use built-in JavaScript string-search methods.
* Implement naive pattern matching.
* Understand the Knuth-Morris-Pratt algorithm.
* Understand the Rabin-Karp algorithm.
* Compare string-searching algorithms.
* Analyze time and space complexity.
* Choose an appropriate search strategy.

# 🗁 String Search Fundamentals

A string-searching problem generally contains two inputs:

* **Text:** The larger string in which the search occurs.
* **Pattern:** The sequence of characters being searched for.

For example:

```text
Text:    ALGORITHMS ARE INTERESTING
Pattern: INTERESTING
```

The objective is to determine whether the pattern exists in the text and, depending on the problem, return its position or all matching positions.

### 🖆 Search Terminology

| Term | Description |
|---|---|
| Text | The input string being searched |
| Pattern | The sequence being searched for |
| Match | An occurrence of the pattern |
| Index | The position of a match |
| Prefix | A starting portion of a string |
| Suffix | An ending portion of a string |
| Substring | A contiguous sequence of characters |
| Overlapping matches | Matches that share one or more positions |

### 🖆 Example of Pattern Matching

```text
Text:       A B A B A C A B
Pattern:    A B A

Matches:    0, 2
```

The pattern occurs at indexes `0` and `2`.

The matches overlap because they share characters.

# 🗁 Built-in String Search Methods

JavaScript provides several methods for searching strings.

### 🖆 indexOf()

Returns the index of the first occurrence of a search value.

Returns `-1` if the value is not found.

```typescript
const text = "JavaScript Programming";

console.log(text.indexOf("Script"));
// 4

console.log(text.indexOf("Python"));
// -1
```

An optional second argument specifies the starting search position.

```typescript
const text = "banana";

console.log(text.indexOf("a", 2));
// 3
```

### 🖆 lastIndexOf()

Returns the index of the last occurrence.

```typescript
const text = "banana";

console.log(text.lastIndexOf("a"));
// 5

console.log(text.lastIndexOf("na"));
// 4
```

### 🖆 includes()

Checks whether a string contains a specified substring.

Returns a boolean.

```typescript
const text = "Learn TypeScript";

console.log(text.includes("TypeScript"));
// true

console.log(text.includes("Java"));
// false
```

An optional second argument specifies the starting position.

```typescript
const text = "banana";

console.log(text.includes("na", 3));
// true
```

### 🖆 startsWith()

Checks whether a string begins with a specified substring.

```typescript
const text = "Programming";

console.log(text.startsWith("Pro"));
// true

console.log(text.startsWith("gram"));
// false
```

### 🖆 endsWith()

Checks whether a string ends with a specified substring.

```typescript
const text = "Programming";

console.log(text.endsWith("ing"));
// true

console.log(text.endsWith("Pro"));
// false
```

### 🖆 search()

Searches a string using a regular expression and returns the index of the first match.

```typescript
const text = "User123";

console.log(text.search(/\d/));
// 4
```

Returns `-1` when no match is found.

Unlike `indexOf()`, `search()` accepts a regular expression rather than a plain substring search value.

# 🗁 Naive String Matching

The naive string-matching algorithm checks the pattern at every possible starting position in the text.

For each position, it compares the pattern characters against the corresponding text characters.

### 🖆 Algorithm Concept

Consider:

```text
Text:       A B A B A C
Pattern:    A B A
```

The algorithm checks each possible alignment:

```text
Alignment 1:
Text:       A B A B A C
Pattern:    A B A
            ✓ ✓ ✓

Alignment 2:
Text:       A B A B A C
Pattern:      A B A
              ✓ ✓ ✗

Alignment 3:
Text:       A B A B A C
Pattern:        A B A
                ✓ ✓ ✓
```

The algorithm continues until all possible starting positions have been checked.

### 🖆 Implementation

```typescript
function naiveSearch(
  text: string,
  pattern: string
): number[] {
  const matches: number[] = [];

  const textLength = text.length;
  const patternLength = pattern.length;

  if (patternLength === 0) {
    return matches;
  }

  for (
    let start = 0;
    start <= textLength - patternLength;
    start++
  ) {
    let matched = true;

    for (
      let offset = 0;
      offset < patternLength;
      offset++
    ) {
      if (text[start + offset] !== pattern[offset]) {
        matched = false;
        break;
      }
    }

    if (matched) {
      matches.push(start);
    }
  }

  return matches;
}

console.log(naiveSearch("ABABAC", "ABA"));
// [0, 2]
```

This implementation returns every match, including overlapping matches.

It compares UTF-16 code units. The returned indexes are UTF-16 offsets.

### 🖆 Complexity Analysis

Let:

* `n` = text length.
* `m` = pattern length.

| Case | Time Complexity |
|---|---:|
| Best case | `O(n - m + 1)` |
| Worst case | `O((n - m + 1) × m)` |
| Auxiliary space | `O(1)` excluding result storage |

The worst-case time complexity is commonly expressed as:

\[
O(nm)
\]

The algorithm is simple and useful for short patterns or small inputs, but it can perform many unnecessary comparisons.

# 🗁 Knuth-Morris-Pratt Algorithm

The Knuth-Morris-Pratt (KMP) algorithm improves string searching by avoiding comparisons that have already been proven unnecessary.

Instead of restarting the pattern from its beginning after a mismatch, KMP uses information about the pattern's prefixes and suffixes.

### 🖆 Prefix and Suffix Concept

A prefix is a starting portion of a string.

A suffix is an ending portion of a string.

For example, consider:

```text
Pattern: ABABC
```

Some proper prefixes are:

```text
A
AB
ABA
ABAB
```

Some proper suffixes are:

```text
C
BC
ABC
BABC
```

A proper prefix or suffix cannot be the entire string.

### 🖆 Longest Proper Prefix That Is Also a Suffix

KMP uses the Longest Proper Prefix which is also a Suffix (LPS) array.

For:

```text
Pattern: A B A B C
LPS:     0 0 1 2 0
```

The values indicate the length of the longest proper prefix that is also a suffix for each pattern prefix.

For example, the prefix `ABAB` has:

```text
Prefix: A B
Suffix: A B
```

Its LPS value is `2`.

### 🖆 Building the LPS Array

```typescript
function buildLPS(pattern: string): number[] {
  const lps = new Array<number>(pattern.length).fill(0);

  let length = 0;
  let index = 1;

  while (index < pattern.length) {
    if (pattern[index] === pattern[length]) {
      length++;

      lps[index] = length;
      index++;
    } else if (length > 0) {
      length = lps[length - 1];
    } else {
      lps[index] = 0;
      index++;
    }
  }

  return lps;
}

console.log(buildLPS("ABABC"));
// [0, 0, 1, 2, 0]
```

### 🖆 KMP Search Implementation

```typescript
function kmpSearch(
  text: string,
  pattern: string
): number[] {
  const matches: number[] = [];

  if (pattern.length === 0) {
    return matches;
  }

  const lps = buildLPS(pattern);

  let textIndex = 0;
  let patternIndex = 0;

  while (textIndex < text.length) {
    if (text[textIndex] === pattern[patternIndex]) {
      textIndex++;
      patternIndex++;
    }

    if (patternIndex === pattern.length) {
      matches.push(textIndex - patternIndex);

      patternIndex = lps[patternIndex - 1];
    } else if (
      textIndex < text.length &&
      text[textIndex] !== pattern[patternIndex]
    ) {
      if (patternIndex > 0) {
        patternIndex = lps[patternIndex - 1];
      } else {
        textIndex++;
      }
    }
  }

  return matches;
}

console.log(kmpSearch("ABABABABC", "ABABC"));
// [4]
```

The search continues from the longest reusable prefix after a complete match, so overlapping matches are also supported.

### 🖆 KMP Complexity Analysis

| Operation | Time Complexity |
|---|---:|
| Building LPS | `O(m)` |
| Searching | `O(n)` |
| Total | `O(n + m)` |
| Auxiliary space | `O(m)` |

KMP is especially useful when:

* The text is large.
* The pattern contains repeated prefixes and suffixes.
* Worst-case linear search time is important.
* Repeated comparisons should be avoided.

# 🗁 Rabin-Karp Algorithm

The Rabin-Karp algorithm uses hashing to search for patterns.

Instead of comparing every character immediately, it calculates a hash value for the pattern and for each text window of the same length.

When hash values match, the algorithm verifies the actual characters to avoid treating hash collisions as valid matches.

### 🖆 Hashing Concept

Suppose:

```text
Text:       A B C D A B
Pattern:    C D
```

The algorithm calculates the pattern hash and compares it with the hash of each two-character text window.

```text
Text windows:
A B
B C
C D  ← Matching hash
D A
A B
```

When the hash matches, the characters are compared directly.

### 🖆 Rolling Hash

A rolling hash allows the next window's hash to be calculated from the previous window's hash.

This avoids recomputing the entire hash for every window.

For a polynomial rolling hash:

\[
H(s) =
(s_0 \times b^{m-1}

* s_1 \times b^{m-2}
* \cdots
* s_{m-1}) \bmod q
\]

Where:

* \(s_i\) represents a character's numeric value.
* \(b\) is the base.
* \(m\) is the window length.
* \(q\) is the modulus.

### 🖆 Rolling Hash Implementation

The following implementation uses a polynomial rolling hash over UTF-16 code units.

```typescript
function rabinKarpSearch(
  text: string,
  pattern: string
): number[] {
  const matches: number[] = [];

  const n = text.length;
  const m = pattern.length;

  if (m === 0 || m > n) {
    return matches;
  }

  const base = 256;
  const mod = 1_000_000_007;

  let highestPower = 1;
  let patternHash = 0;
  let windowHash = 0;

  for (let i = 0; i < m - 1; i++) {
    highestPower = (highestPower * base) % mod;
  }

  for (let i = 0; i < m; i++) {
    patternHash =
      (patternHash * base + pattern.charCodeAt(i)) % mod;

    windowHash =
      (windowHash * base + text.charCodeAt(i)) % mod;
  }

  for (let start = 0; start <= n - m; start++) {
    if (patternHash === windowHash) {
      if (text.slice(start, start + m) === pattern) {
        matches.push(start);
      }
    }

    if (start < n - m) {
      const outgoing =
        text.charCodeAt(start) * highestPower;

      windowHash = (
        (windowHash - outgoing) * base +
        text.charCodeAt(start + m) +
        mod
      ) % mod;
    }
  }

  return matches;
}

console.log(rabinKarpSearch("ABABABABC", "ABABC"));
// [4]
```

This implementation uses JavaScript numbers for modular arithmetic. The selected base and modulus keep the intermediate products within the safe integer range for the shown operations.

### 🖆 Complexity Analysis

Let `n` be the text length and `m` the pattern length.

| Case | Time Complexity |
|---|---:|
| Hash construction | `O(m)` |
| Expected search time | `O(n + m)` |
| Worst-case search time | `O(nm)` |
| Auxiliary space | `O(1)` excluding result storage |

Hash collisions can cause additional character comparisons.

Rabin-Karp is useful for:

* Searching multiple patterns.
* Plagiarism detection.
* Duplicate substring detection.
* Large-scale text comparison.

# 🗁 Boyer-Moore Algorithm

The Boyer-Moore algorithm searches by comparing pattern characters from right to left.

When a mismatch occurs, it uses precomputed information to skip positions that cannot produce a match.

Its main heuristics are:

* Bad-character rule.
* Good-suffix rule.

### 🖆 Bad-Character Rule

When a mismatch occurs, the algorithm examines the mismatching text character.

It shifts the pattern so that the rightmost occurrence of that character in the pattern aligns with the mismatch position.

If the character does not exist in the pattern, the pattern can move past the mismatching text character.

### 🖆 Good-Suffix Rule

When a suffix of the pattern has already matched, the algorithm attempts to align another occurrence of that suffix or a matching prefix.

This can allow larger shifts than checking the next position.

### 🖆 Search Direction

```text
Text:       A B C A B C D
Pattern:      A B C D
                  ↑
        Compare from right to left
```

The pattern is aligned against the text, and comparisons begin at the rightmost pattern position.

### 🖆 Complexity

Boyer-Moore has sublinear average behavior on many practical text-search workloads because it can skip multiple positions.

Its exact complexity depends on the variant and preprocessing rules.

A complete implementation requires careful handling of both shift heuristics. Production implementations commonly use optimized variants rather than a simplified custom implementation.

# 🗁 String Search Algorithm Comparison

Different algorithms provide different trade-offs.

### 🖆 Comparison Table

| Algorithm | Typical Time | Worst-Case Time | Extra Space |
|---|---:|---:|---:|
| Naive | `O(nm)` | `O(nm)` | `O(1)` |
| KMP | `O(n + m)` | `O(n + m)` | `O(m)` |
| Rabin-Karp | Expected `O(n + m)` | `O(nm)` | `O(1)` |
| Boyer-Moore variants | Often sublinear in practice | Variant-dependent | Depends on variant |

Here:

* `n` is the text length.
* `m` is the pattern length.

### 🖆 Choosing an Algorithm

| Requirement | Suitable Approach |
|---|---|
| Simple substring lookup | `indexOf()` |
| Boolean substring check | `includes()` |
| Small input and simple implementation | Naive matching |
| Guaranteed linear-time single-pattern search | KMP |
| Hash-based substring comparison | Rabin-Karp |
| Efficient practical searching with pattern shifts | Boyer-Moore variant |

Built-in methods are usually the best starting point unless the problem requires a specialized algorithm or custom matching behavior.

# 🗁 String Search With Regular Expressions

Regular expressions provide a powerful way to search for patterns rather than exact substrings.

### 🖆 Finding Digits

```typescript
const text = "Order ID: 12345";

const match = text.match(/\d+/);

console.log(match?.[0]);
// 12345
```

### 🖆 Finding All Matches

```typescript
const text = "cat bat rat";

const matches = text.match(/[a-z]at/g);

console.log(matches);
// ["cat", "bat", "rat"]
```

### 🖆 Testing a Pattern

```typescript
const email = "user@example.com";

const valid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

console.log(valid);
// true
```

This is a basic format check, not complete email-address validation.

Regular expressions are useful for structured pattern matching, but complex expressions should be designed carefully to avoid excessive backtracking.

# 🗁 Case-Insensitive String Search

Most built-in string-search methods perform case-sensitive comparisons.

A common approach is to normalize both inputs to lowercase.

### 🖆 Lowercase-Based Search

```typescript
function containsIgnoreCase(
  text: string,
  pattern: string
): boolean {
  return text.toLowerCase().includes(pattern.toLowerCase());
}

console.log(containsIgnoreCase(
  "JavaScript Programming",
  "javascript"
));
// true
```

For locale-sensitive text, use locale-aware case conversion where appropriate.

However, case conversion alone is not a complete solution for every language's case-insensitive matching rules.

# 🗁 Unicode Considerations in String Search

JavaScript string indexes represent UTF-16 code-unit offsets.

This affects the behavior of many built-in search methods and custom algorithms.

### 🖆 Searching Supplementary Characters

```typescript
const text = "A😀B";

console.log(text.indexOf("😀"));
// 1

console.log(text.length);
// 4
```

The emoji occupies two UTF-16 code units, so the following character begins at index `3`.

### 🖆 Code-Point-Based Search

If an algorithm operates on Unicode code points, convert the text and pattern consistently.

```typescript
function searchCodePoints(
  text: string,
  pattern: string
): number[] {
  const textPoints = [...text];
  const patternPoints = [...pattern];

  if (patternPoints.length === 0) {
    return [];
  }

  const matches: number[] = [];

  for (
    let start = 0;
    start <= textPoints.length - patternPoints.length;
    start++
  ) {
    let matched = true;

    for (let offset = 0; offset < patternPoints.length; offset++) {
      if (
        textPoints[start + offset] !== patternPoints[offset]
      ) {
        matched = false;
        break;
      }
    }

    if (matched) {
      matches.push(start);
    }
  }

  return matches;
}

console.log(searchCodePoints("A😀B😀", "😀"));
// [1, 3]
```

The returned indexes are code-point positions, not UTF-16 offsets.

### 🖆 Searching Grapheme Clusters

For user-perceived character matching, segment both the text and pattern using `Intl.Segmenter`.

The algorithm must use the same segmentation and normalization rules for both inputs.

# 🗁 Practical Exercises

### 🖆 Exercise: Find All Occurrences

Write a function that returns every starting index of a pattern in a string, including overlapping matches.

Expected example:

```typescript
findAllOccurrences("AAAA", "AA");
// [0, 1, 2]
```

### 🖆 Exercise: First Character Occurrence

Write a function that returns the first index of a target character or `-1` if it does not exist.

Expected example:

```typescript
findFirst("TypeScript", "S");
// 4
```

### 🖆 Exercise: Case-Insensitive Search

Write a function that checks whether a text contains a pattern without distinguishing uppercase and lowercase.

Expected example:

```typescript
containsIgnoreCase("Hello World", "WORLD");
// true
```

### 🖆 Exercise: Implement Naive Search

Implement naive pattern matching without using `indexOf()` or `includes()`.

Expected example:

```typescript
naiveSearch("ABABABA", "ABA");
// [0, 2, 4]
```

### 🖆 Exercise: Implement KMP

Implement the LPS construction and KMP search algorithm.

Expected example:

```typescript
kmpSearch("ABABABABC", "ABABC");
// [4]
```

# 🗁 Key Takeaways

* String search locates characters, substrings, or patterns within text.
* Built-in methods such as `indexOf()`, `includes()`, and `search()` cover many everyday requirements.
* Naive matching checks every possible pattern alignment.
* KMP uses prefix-suffix information to avoid redundant comparisons.
* Rabin-Karp uses rolling hashes and verifies potential matches.
* Boyer-Moore uses pattern-shifting heuristics to skip unnecessary comparisons.
* Algorithm selection depends on input size, pattern structure, and performance requirements.
* JavaScript search indexes are UTF-16 code-unit offsets.
* Unicode-aware searching must consistently handle code points or grapheme clusters.
