# String Patterns

String patterns are recurring structures and techniques used to solve problems involving text, character sequences, and substring relationships.

Recognizing these patterns helps transform seemingly complex string problems into manageable algorithmic solutions.

Common string patterns include:

* Prefixes and suffixes.
* Sliding windows.
* Two pointers.
* Frequency counting.
* Palindrome expansion.
* Pattern matching.
* Substring comparison.
* String hashing.
* Trie-based prefix searching.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common string patterns.
* Recognize prefixes, suffixes, and substrings.
* Apply two-pointer techniques to strings.
* Use sliding windows for substring problems.
* Identify frequency-based patterns.
* Understand pattern matching algorithms.
* Apply KMP and Rabin-Karp.
* Recognize when a trie is appropriate.
* Analyze the time and space complexity of string algorithms.

# 🗁 Prefix and Suffix Patterns

Prefixes and suffixes are fundamental structures in string processing.

### 🖆 Prefix

A prefix is a sequence of characters that starts at the beginning of a string.

For example:

```text
String: programming

Prefixes:
p
pr
pro
prog
progr
progra
program
programm
programmi
programmin
programming
```

An empty string is also mathematically considered a prefix.

### 🖆 Suffix

A suffix is a sequence of characters that ends at the end of a string.

For example:

```text
String: programming

Suffixes:
g
ng
ing
ming
amming
ramming
gramming
ogramming
programming
```

An empty string is also mathematically considered a suffix.

### 🖆 Prefix and Suffix Comparison

Consider:

```text
String: developer

Prefix: dev
Suffix: per
```

Both are contiguous character sequences, but their positions differ.

### 🖆 Common Prefix

The longest common prefix is the longest sequence shared by multiple strings starting at index zero.

Example:

```text
Input:
["flower", "flow", "flight"]

Output:
"fl"
```

TypeScript implementation:

```typescript
function longestCommonPrefix(words: string[]): string {
  if (words.length === 0) {
    return "";
  }

  let prefix = words[0];

  for (let index = 1; index < words.length; index++) {
    while (!words[index].startsWith(prefix)) {
      prefix = prefix.slice(0, -1);

      if (prefix.length === 0) {
        return "";
      }
    }
  }

  return prefix;
}

console.log(
  longestCommonPrefix(["flower", "flow", "flight"])
);
// "fl"
```

Complexity:

* Time: `O(n × m)` in the worst case.
* Auxiliary space: `O(m)` for the prefix string operations.

Here, `n` is the number of strings and `m` is the maximum string length.

# 🗁 Substring Patterns

A substring is a contiguous sequence of characters within a string.

For example:

```text
String: developer

Valid substrings:
dev
velo
lop
per
developer
```

The characters must appear consecutively.

### 🖆 Substring Versus Subsequence

A substring must be contiguous.

A subsequence preserves relative character order but does not require contiguous positions.

Example:

```text
String: algorithm

Substring:
algo

Subsequence:
atm
```

`atm` is a subsequence because its characters appear in the original order, but they are not contiguous.

### 🖆 Generating All Substrings

For a string of length `n`, the total number of non-empty substrings is:

$$
\frac{n(n+1)}{2}
$$

TypeScript implementation:

```typescript
function generateSubstrings(text: string): string[] {
  const substrings: string[] = [];

  for (let start = 0; start < text.length; start++) {
    for (
      let end = start + 1;
      end <= text.length;
      end++
    ) {
      substrings.push(text.slice(start, end));
    }
  }

  return substrings;
}

console.log(generateSubstrings("abc"));
// ["a", "ab", "abc", "b", "bc", "c"]
```

Complexity:

* Number of generated substrings: `O(n²)`.
* Time including copied substring contents: `O(n³)` in the worst case.
* Space including stored substring contents: `O(n³)` in the worst case.

The number of substrings is quadratic, but storing every substring requires additional space proportional to their combined lengths.

# 🗁 Two-Pointer String Pattern

Two pointers are positions that move through a string to solve a problem efficiently.

They are commonly used for:

* Palindrome validation.
* Reversing character sequences.
* Comparing strings.
* Removing unwanted characters.
* Finding pairs of characters.
* Processing strings from opposite directions.

### 🖆 Opposite-Direction Pointers

One pointer starts at the beginning, while the other starts at the end.

```text
String: racecar

Left  → r a c e c a r ← Right

Compare:
r == r
a == a
c == c
e == e
```

TypeScript implementation:

```typescript
function isPalindrome(text: string): boolean {
  let left = 0;
  let right = text.length - 1;

  while (left < right) {
    if (text[left] !== text[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isPalindrome("racecar"));
// true

console.log(isPalindrome("hello"));
// false
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

This implementation compares UTF-16 code units. For Unicode code-point or grapheme-aware comparison, convert the input into the appropriate character representation first.

### 🖆 Same-Direction Pointers

Both pointers move from left to right.

This pattern is useful when:

* One pointer tracks the current position.
* Another tracks the position where a valid character should be written or retained.
* Characters must be filtered or rearranged.

Example: remove consecutive duplicate characters from an already sorted string.

```typescript
function removeConsecutiveDuplicates(text: string): string {
  if (text.length === 0) {
    return "";
  }

  const characters: string[] = [text[0]];

  let write = 1;

  for (let read = 1; read < text.length; read++) {
    if (text[read] !== characters[write - 1]) {
      characters[write] = text[read];
      write++;
    }
  }

  return characters.slice(0, write).join("");
}

console.log(removeConsecutiveDuplicates("aaabbbcc"));
// "abc"
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the output array.

# 🗁 Sliding Window String Pattern

A sliding window represents a contiguous portion of a string.

Instead of repeatedly processing every substring from scratch, maintain information about the current window while moving its boundaries.

This technique is useful for:

* Longest substring without repeating characters.
* Longest substring containing at most `k` distinct characters.
* Minimum window substring.
* Finding anagrams.
* Counting substrings that satisfy specific conditions.

### 🖆 Fixed-Size Window

A fixed-size window always contains a predefined number of characters.

Example:

```text
String: abcdef
Window size: 3

Window 1: abc
Window 2:  bcd
Window 3:   cde
Window 4:    def
```

TypeScript implementation:

```typescript
function findWindowSums(
  numbers: number[],
  windowSize: number
): number[] {
  if (
    windowSize <= 0 ||
    windowSize > numbers.length
  ) {
    return [];
  }

  const result: number[] = [];

  let windowSum = 0;

  for (let index = 0; index < windowSize; index++) {
    windowSum += numbers[index];
  }

  result.push(windowSum);

  for (
    let index = windowSize;
    index < numbers.length;
    index++
  ) {
    windowSum += numbers[index];
    windowSum -= numbers[index - windowSize];

    result.push(windowSum);
  }

  return result;
}

console.log(findWindowSums([1, 2, 3, 4, 5], 3));
// [6, 9, 12]
```

Although this example uses numbers, the same fixed-window structure applies to strings using character frequencies or other window-specific state.

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)` excluding the output array.

### 🖆 Variable-Size Window

A variable-size window expands or contracts according to a condition.

Example: longest substring without repeating characters.

```typescript
function longestUniqueSubstring(text: string): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;

  for (let right = 0; right < text.length; right++) {
    const character = text[right];

    const previousIndex = lastSeen.get(character);

    if (
      previousIndex !== undefined &&
      previousIndex >= left
    ) {
      left = previousIndex + 1;
    }

    lastSeen.set(character, right);

    maximumLength = Math.max(
      maximumLength,
      right - left + 1
    );
  }

  return maximumLength;
}

console.log(longestUniqueSubstring("abcabcbb"));
// 3
```

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`, where `k` is the number of distinct characters.

This implementation operates on UTF-16 code units because it uses string indexing. A code-point-aware version can iterate over `Array.from(text)`.

# 🗁 Frequency Counting Pattern

Frequency counting tracks how often each character occurs.

It is useful for:

* Anagram checking.
* Duplicate detection.
* First unique character.
* Character distribution analysis.
* Permutation matching.
* Comparing strings.

### 🖆 Character Frequency Map

```typescript
function countCharacters(text: string): Map<string, number> {
  const frequencies = new Map<string, number>();

  for (const character of text) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  return frequencies;
}

console.log(countCharacters("banana"));
// Map { "b" => 1, "a" => 3, "n" => 2 }
```

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

The `for...of` loop iterates Unicode code points rather than UTF-16 code units.

### 🖆 First Non-Repeating Character

A first non-repeating character is a character whose frequency is exactly one and whose position is earliest among all such characters.

```typescript
function firstUniqueCharacter(text: string): number {
  const frequencies = new Map<string, number>();

  for (const character of text) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  let codePointIndex = 0;

  for (const character of text) {
    if (frequencies.get(character) === 1) {
      return codePointIndex;
    }

    codePointIndex++;
  }

  return -1;
}

console.log(firstUniqueCharacter("leetcode"));
// 0

console.log(firstUniqueCharacter("loveleetcode"));
// 2
```

The returned index here is a Unicode code-point index, not necessarily a JavaScript UTF-16 string index.

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

# 🗁 Palindrome Expansion Pattern

A palindrome reads identically forward and backward.

Instead of comparing every possible substring, expand around possible centers.

There are two types of palindrome centers:

* A single character for odd-length palindromes.
* A gap between two characters for even-length palindromes.

### 🖆 Center Expansion

```text
Odd-length:

a b c b a
    ↑
  Center

Even-length:

a b b a
  ↑ ↑
 Center
```

TypeScript implementation:

```typescript
function longestPalindromicSubstring(text: string): string {
  if (text.length === 0) {
    return "";
  }

  let bestStart = 0;
  let bestLength = 1;

  function expand(left: number, right: number): void {
    while (
      left >= 0 &&
      right < text.length &&
      text[left] === text[right]
    ) {
      const currentLength = right - left + 1;

      if (currentLength > bestLength) {
        bestStart = left;
        bestLength = currentLength;
      }

      left--;
      right++;
    }
  }

  for (let index = 0; index < text.length; index++) {
    expand(index, index);
    expand(index, index + 1);
  }

  return text.slice(
    bestStart,
    bestStart + bestLength
  );
}

console.log(longestPalindromicSubstring("babad"));
// "bab"
```

Another valid longest result for this input is `"aba"`.

Complexity:

* Time: `O(n²)`.
* Auxiliary space: `O(1)`.

# 🗁 Pattern Matching Algorithms

Pattern matching searches for occurrences of a smaller string inside a larger string.

Given:

```text
Text:    ababcabcabababd
Pattern: ababd
```

The goal is to find the starting index where the pattern occurs.

### 🖆 Naive Pattern Matching

The naive algorithm checks the pattern at every possible starting position.

```typescript
function naiveSearch(
  text: string,
  pattern: string
): number {
  if (pattern.length === 0) {
    return 0;
  }

  for (
    let start = 0;
    start <= text.length - pattern.length;
    start++
  ) {
    let matched = true;

    for (
      let offset = 0;
      offset < pattern.length;
      offset++
    ) {
      if (
        text[start + offset] !== pattern[offset]
      ) {
        matched = false;
        break;
      }
    }

    if (matched) {
      return start;
    }
  }

  return -1;
}

console.log(
  naiveSearch("ababcabcabababd", "ababd")
);
// 10
```

Complexity:

* Worst-case time: `O(n × m)`.
* Auxiliary space: `O(1)`.

Here, `n` is the text length and `m` is the pattern length.

### 🖆 Knuth-Morris-Pratt (KMP)

KMP improves pattern searching by avoiding unnecessary comparisons.

It preprocesses the pattern to construct an LPS array.

LPS means Longest Proper Prefix which is also a Suffix.

A proper prefix is a prefix that is shorter than the entire string.

For example:

```text
Pattern: ababc

Prefixes:
a
ab
aba
abab

Suffixes:
c
bc
abc
babc

Longest common proper prefix and suffix:
None
```

For:

```text
Pattern: ababa

Longest proper prefix:
aba

Longest suffix:
aba

LPS value:
3
```

The LPS array records this value for every pattern position.

#### LPS Construction

```typescript
function buildLPS(pattern: string): number[] {
  const lps = new Array<number>(
    pattern.length
  ).fill(0);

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
```

#### KMP Search Implementation

```typescript
function kmpSearch(
  text: string,
  pattern: string
): number {
  if (pattern.length === 0) {
    return 0;
  }

  const lps = buildLPS(pattern);

  let textIndex = 0;
  let patternIndex = 0;

  while (textIndex < text.length) {
    if (
      text[textIndex] === pattern[patternIndex]
    ) {
      textIndex++;
      patternIndex++;

      if (patternIndex === pattern.length) {
        return textIndex - pattern.length;
      }
    } else if (patternIndex > 0) {
      patternIndex = lps[patternIndex - 1];
    } else {
      textIndex++;
    }
  }

  return -1;
}

console.log(
  kmpSearch("ababcabcabababd", "ababd")
);
// 10
```

Complexity:

* LPS construction: `O(m)`.
* Pattern searching: `O(n)`.
* Total time: `O(n + m)`.
* Auxiliary space: `O(m)`.

KMP is useful when a pattern contains repeated prefix-suffix structures that would cause repeated comparisons in naive searching.

### 🖆 Rabin-Karp

Rabin-Karp uses hashing to compare a pattern with text windows.

Instead of comparing every character immediately, it calculates a hash value for the pattern and each candidate window.

If hashes differ, the window cannot match.

If hashes match, verify the actual characters because different strings can produce the same hash.

Conceptual workflow:

```text
Pattern
   |
Calculate pattern hash
   |
Calculate first window hash
   |
Compare hashes
   |
   +-- Different --> Slide window
   |
   +-- Equal -----> Verify characters
                         |
                         +-- Match
                         |
                         +-- Collision
   |
Update rolling hash
   |
Repeat
```

#### Basic Hash-Based Search

The following implementation uses a polynomial rolling hash with a prime modulus.

```typescript
function rabinKarpSearch(
  text: string,
  pattern: string
): number {
  if (pattern.length === 0) {
    return 0;
  }

  const n = text.length;
  const m = pattern.length;

  if (m > n) {
    return -1;
  }

  const base = 256;
  const mod = 1_000_000_007;

  let patternHash = 0;
  let windowHash = 0;
  let highestPower = 1;

  for (let index = 0; index < m - 1; index++) {
    highestPower =
      (highestPower * base) % mod;
  }

  for (let index = 0; index < m; index++) {
    patternHash =
      (patternHash * base + pattern.charCodeAt(index)) % mod;

    windowHash =
      (windowHash * base + text.charCodeAt(index)) % mod;
  }

  for (let start = 0; start <= n - m; start++) {
    if (patternHash === windowHash) {
      const candidate = text.slice(start, start + m);

      if (candidate === pattern) {
        return start;
      }
    }

    if (start < n - m) {
      const outgoing =
        text.charCodeAt(start) * highestPower;

      windowHash =
        (windowHash - outgoing) % mod;

      if (windowHash < 0) {
        windowHash += mod;
      }

      windowHash =
        (windowHash * base +
          text.charCodeAt(start + m)) % mod;
    }
  }

  return -1;
}

console.log(
  rabinKarpSearch("ababcabcabababd", "ababd")
);
// 10
```

Complexity:

* Expected time: `O(n + m)` under suitable hash-distribution assumptions.
* Worst-case time: `O(n × m)` because of repeated hash collisions and verification.
* Auxiliary space: `O(1)` for the rolling-hash state, excluding temporary candidate strings.

JavaScript `Number` uses floating-point arithmetic. For very large values, integer precision can become a concern. Production implementations requiring stronger arithmetic guarantees should use carefully bounded arithmetic or `BigInt`.

# 🗁 Trie-Based String Pattern

A trie is a tree-like data structure used to store strings by their shared prefixes.

It is useful for:

* Prefix searches.
* Autocomplete.
* Dictionary lookup.
* Word validation.
* Search suggestions.
* Predictive text.

### 🖆 Trie Structure

Consider these words:

```text
car
cat
care
dog
```

A simplified trie:

```mermaid
flowchart TD
    Root["Root"]
    C["c"]
    D["d"]
    A["a"]
    O["o"]
    R["r"]
    T["t"]
    G["g"]
    E["e"]

    Root --> C
    Root --> D
    C --> A
    D --> O
    A --> R
    A --> T
    R --> E

    R --> EndCar["End: car"]
    T --> EndCat["End: cat"]
    E --> EndCare["End: care"]
    G --> EndDog["End: dog"]
```

The diagram represents shared prefixes. A node can represent the end of a word while still having children.

### 🖆 Trie Implementation

```typescript
class TrieNode {
  children: Map<string, TrieNode> = new Map();
  isEndOfWord = false;
}

class Trie {
  private root = new TrieNode();

  insert(word: string): void {
    let current = this.root;

    for (const character of word) {
      if (!current.children.has(character)) {
        current.children.set(
          character,
          new TrieNode()
        );
      }

      current = current.children.get(character)!;
    }

    current.isEndOfWord = true;
  }

  search(word: string): boolean {
    let current = this.root;

    for (const character of word) {
      const next = current.children.get(character);

      if (!next) {
        return false;
      }

      current = next;
    }

    return current.isEndOfWord;
  }

  startsWith(prefix: string): boolean {
    let current = this.root;

    for (const character of prefix) {
      const next = current.children.get(character);

      if (!next) {
        return false;
      }

      current = next;
    }

    return true;
  }
}

const trie = new Trie();

trie.insert("car");
trie.insert("cat");
trie.insert("care");

console.log(trie.search("car"));
// true

console.log(trie.search("ca"));
// false

console.log(trie.startsWith("ca"));
// true
```

Complexity for a word or prefix of length `m`:

| Operation | Time Complexity |
|---|---:|
| Insert | `O(m)` average |
| Search | `O(m)` average |
| Prefix search | `O(m)` average |

Space complexity depends on the number of nodes and stored character edges. In the worst case, inserting `n` strings of length `m` can require `O(nm)` nodes.

# 🗁 Common String Pattern Selection

Different problems favor different techniques.

| Problem | Recommended Pattern |
|---|---|
| Check whether a string is a palindrome | Two pointers |
| Reverse a string | Two pointers |
| Longest substring without repetition | Sliding window |
| Find anagrams | Frequency counting |
| Group anagrams | Frequency signatures |
| Find a common prefix | Prefix comparison |
| Find all substrings | Nested loops |
| Search a pattern in text | KMP or Rabin-Karp |
| Search words by prefix | Trie |
| Find longest palindromic substring | Center expansion |
| Find first unique character | Frequency counting |

### 🖆 Pattern Recognition Strategy

When approaching a string problem, ask:

* Does the problem involve contiguous characters?
* Does character order matter?
* Does character frequency matter?
* Is there a prefix or suffix relationship?
* Do two positions need to move independently?
* Can a window be expanded or contracted?
* Does the problem repeatedly search for the same pattern?
* Would shared prefixes make a trie useful?

These questions help narrow down the appropriate algorithm before implementation.

# 🗁 Common Mistakes

### 🖆 Confusing Substrings and Subsequences

Substrings must be contiguous. Subsequences do not need to be contiguous.

### 🖆 Recalculating Every Window

Repeatedly rebuilding frequency counts or sums can increase complexity unnecessarily.

Maintain window state and update it incrementally.

### 🖆 Incorrect Pointer Movement

Two-pointer algorithms depend on carefully defined movement conditions.

Incorrect boundary updates can cause skipped characters, infinite loops, or invalid indexing.

### 🖆 Ignoring Empty Strings

Define expected behavior for empty text and empty patterns.

For example, many substring-search implementations return index `0` when the pattern is empty.

### 🖆 Incorrect KMP Fallback

When a mismatch occurs after partial matching, KMP must use the previous LPS value instead of restarting from the beginning.

### 🖆 Ignoring Hash Collisions

Equal hash values do not guarantee equal strings.

Verify candidate matches when using hashing.

### 🖆 Assuming JavaScript Indexes Are Unicode Characters

JavaScript string indexing works with UTF-16 code units.

Use code-point iteration or grapheme segmentation when the problem requires those character definitions.

# 🗁 Practical Exercises

### 🖆 Exercise: Longest Common Prefix

Given an array of strings, find the longest common prefix.

```typescript
longestCommonPrefix([
  "interview",
  "internet",
  "internal"
]);

// "inter"
```

### 🖆 Exercise: Longest Unique Substring

Find the length of the longest substring without repeating characters.

```typescript
longestUniqueSubstring("abcabcbb");
// 3
```

### 🖆 Exercise: Minimum Window Substring

Given strings `text` and `pattern`, find the shortest substring of `text` containing all characters of `pattern`, including their required frequencies.

Example:

```text
Text:    ADOBECODEBANC
Pattern: ABC

Output: BANC
```

Target complexity: `O(n + m)` average using frequency counting and a variable-size sliding window.

### 🖆 Exercise: Implement KMP

Implement:

* LPS construction.
* First pattern occurrence.
* All pattern occurrence indexes.

Example:

```text
Text:    ababa
Pattern: aba

Output: [0, 2]
```

### 🖆 Exercise: Implement a Trie

Extend the trie implementation with:

* Word deletion.
* Word suggestions.
* Prefix-based word listing.
* Word count.

### 🖆 Exercise: Longest Palindromic Substring

Find the longest palindromic substring.

```typescript
longestPalindromicSubstring("cbbd");
// "bb"
```

# 🗁 Key Takeaways

* Prefixes and suffixes describe positions relative to string boundaries.
* Substrings are contiguous; subsequences preserve order without requiring continuity.
* Two pointers efficiently process strings from one or both directions.
* Sliding windows avoid repeatedly processing overlapping substrings.
* Frequency counting is useful for anagrams, duplicates, and character analysis.
* Center expansion provides an `O(n²)` longest-palindrome solution.
* KMP avoids unnecessary pattern comparisons using the LPS table.
* Rabin-Karp uses rolling hashes to compare candidate windows.
* Tries efficiently support prefix-based string operations.
* Correct string algorithms must define whether they operate on UTF-16 code units, Unicode code points, or grapheme clusters.
