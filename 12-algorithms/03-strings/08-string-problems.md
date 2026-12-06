# String Problems

String problems are algorithmic challenges that involve processing, searching, comparing, transforming, and analyzing character sequences.

They combine the string manipulation techniques and algorithmic patterns covered in previous sections.

Common string problem-solving techniques include:

* Character frequency counting.
* Two-pointer traversal.
* Sliding windows.
* Prefix and suffix processing.
* Hash maps and sets.
* Sorting.
* Pattern matching.
* Dynamic programming.
* Trie-based searching.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Solve common string interview problems.
* Select appropriate algorithms for different string operations.
* Implement efficient string-processing solutions in TypeScript.
* Analyze time and space complexity.
* Handle edge cases and Unicode considerations.
* Recognize opportunities to combine multiple algorithmic techniques.

# 🗁 Basic String Problems

### 🖆 Reverse a String

Reverse the order of characters in a string.

Example:

```text
Input:  "hello"
Output: "olleh"
```

Implementation:

```typescript
function reverseString(text: string): string {
  return Array.from(text).reverse().join("");
}

console.log(reverseString("hello"));
// "olleh"
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)`.

`Array.from()` converts the string into Unicode code points before reversing.

### 🖆 Check Whether a String Is a Palindrome

A palindrome reads identically from both directions.

Example:

```text
Input:  "racecar"
Output: true
```

Implementation:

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
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

This implementation compares UTF-16 code units. For Unicode code-point-aware comparison, convert the string to an array first.

### 🖆 Count Vowels and Consonants

Count vowels and consonants in an English alphabetic string.

```typescript
interface LetterCount {
  vowels: number;
  consonants: number;
}

function countVowelsAndConsonants(
  text: string
): LetterCount {
  let vowels = 0;
  let consonants = 0;

  for (const character of text.toLowerCase()) {
    if (character >= "a" && character <= "z") {
      if ("aeiou".includes(character)) {
        vowels++;
      } else {
        consonants++;
      }
    }
  }

  return { vowels, consonants };
}

console.log(countVowelsAndConsonants("Hello World"));
// { vowels: 3, consonants: 7 }
```

Complexity:

* Time: `O(n)` for a fixed-size vowel set.
* Auxiliary space: `O(1)`.

Non-English letters, digits, spaces, and punctuation are ignored.

### 🖆 Count Words in a String

Count whitespace-separated words.

```typescript
function countWords(text: string): number {
  const normalized = text.trim();

  if (normalized.length === 0) {
    return 0;
  }

  return normalized.split(/\s+/).length;
}

console.log(countWords("Learn algorithms with TypeScript"));
// 4
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the split result.

### 🖆 Capitalize the First Letter of Each Word

```typescript
function capitalizeWords(text: string): string {
  return text.replace(/\b[a-z]/gi, character =>
    character.toUpperCase()
  );
}

console.log(capitalizeWords("hello world"));
// "Hello World"
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the resulting string.

This implementation uses JavaScript regular-expression word boundaries and is primarily suitable for basic Latin text.

# 🗁 Character Frequency Problems

### 🖆 Find the Most Frequent Character

Find the character that occurs most frequently.

Example:

```text
Input:  "programming"
Output: "g"
```

Implementation:

```typescript
function mostFrequentCharacter(text: string): string | null {
  if (text.length === 0) {
    return null;
  }

  const frequencies = new Map<string, number>();

  let maximumCharacter = "";
  let maximumFrequency = 0;

  for (const character of text) {
    const frequency =
      (frequencies.get(character) ?? 0) + 1;

    frequencies.set(character, frequency);

    if (frequency > maximumFrequency) {
      maximumFrequency = frequency;
      maximumCharacter = character;
    }
  }

  return maximumCharacter;
}

console.log(mostFrequentCharacter("programming"));
// "g"
```

When multiple characters share the highest frequency, this implementation returns the one whose frequency first reaches the maximum during traversal.

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

### 🖆 Find Duplicate Characters

Identify characters that appear more than once.

```typescript
function findDuplicateCharacters(text: string): string[] {
  const frequencies = new Map<string, number>();

  for (const character of text) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  return [...frequencies.entries()]
    .filter(([, frequency]) => frequency > 1)
    .map(([character]) => character);
}

console.log(findDuplicateCharacters("programming"));
// ["r", "g", "m"]
```

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)` excluding the output.

### 🖆 Find the First Non-Repeating Character

Find the first character whose frequency is exactly one.

```typescript
function firstNonRepeatingCharacter(
  text: string
): string | null {
  const frequencies = new Map<string, number>();

  for (const character of text) {
    frequencies.set(
      character,
      (frequencies.get(character) ?? 0) + 1
    );
  }

  for (const character of text) {
    if (frequencies.get(character) === 1) {
      return character;
    }
  }

  return null;
}

console.log(firstNonRepeatingCharacter("swiss"));
// "w"
```

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

# 🗁 Anagram and Permutation Problems

### 🖆 Valid Anagram

Determine whether two strings contain identical character frequencies.

```typescript
function isAnagram(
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

console.log(isAnagram("anagram", "nagaram"));
// true
```

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

### 🖆 Group Anagrams

Group words that are anagrams of each other.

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

Complexity:

* Time: `O(w × m log m)`.
* Auxiliary space: `O(wm)` for keys and grouped references.

Here, `w` is the number of words and `m` is the maximum word length.

### 🖆 Check String Permutation

Determine whether one string is a permutation of another.

A permutation rearranges the elements without changing their frequencies.

```typescript
function isPermutation(
  first: string,
  second: string
): boolean {
  return isAnagram(first, second);
}

console.log(isPermutation("abc", "bca"));
// true
```

The complexity is the same as the frequency-map anagram solution.

# 🗁 Substring Problems

### 🖆 Longest Substring Without Repeating Characters

Find the length of the longest substring containing no repeated characters.

Example:

```text
Input:  "abcabcbb"
Output: 3

Longest substring: "abc"
```

Implementation:

```typescript
function longestUniqueSubstring(text: string): number {
  const lastSeen = new Map<string, number>();

  let left = 0;
  let maximumLength = 0;
  let index = 0;

  for (const character of text) {
    const previousIndex = lastSeen.get(character);

    if (
      previousIndex !== undefined &&
      previousIndex >= left
    ) {
      left = previousIndex + 1;
    }

    lastSeen.set(character, index);

    maximumLength = Math.max(
      maximumLength,
      index - left + 1
    );

    index++;
  }

  return maximumLength;
}

console.log(longestUniqueSubstring("abcabcbb"));
// 3
```

This version uses Unicode code points for traversal and returns a code-point-based length.

Complexity:

* Time: `O(n)` average.
* Auxiliary space: `O(k)`.

### 🖆 Longest Palindromic Substring

Find the longest contiguous substring that reads identically in both directions.

```typescript
function longestPalindrome(text: string): string {
  if (text.length === 0) {
    return "";
  }

  let start = 0;
  let maximumLength = 1;

  function expand(left: number, right: number): void {
    while (
      left >= 0 &&
      right < text.length &&
      text[left] === text[right]
    ) {
      const length = right - left + 1;

      if (length > maximumLength) {
        start = left;
        maximumLength = length;
      }

      left--;
      right++;
    }
  }

  for (let index = 0; index < text.length; index++) {
    expand(index, index);
    expand(index, index + 1);
  }

  return text.slice(start, start + maximumLength);
}

console.log(longestPalindrome("babad"));
// "bab"
```

Complexity:

* Time: `O(n²)`.
* Auxiliary space: `O(1)`.

### 🖆 Minimum Window Substring

Find the smallest substring containing all required characters, including their frequencies.

Example:

```text
Text:    ADOBECODEBANC
Pattern: ABC

Output: BANC
```

Implementation:

```typescript
function minimumWindow(
  text: string,
  pattern: string
): string {
  if (pattern.length === 0 || text.length < pattern.length) {
    return "";
  }

  const required = new Map<string, number>();

  for (const character of pattern) {
    required.set(
      character,
      (required.get(character) ?? 0) + 1
    );
  }

  let left = 0;
  let matched = 0;

  let bestStart = 0;
  let bestLength = Infinity;

  for (let right = 0; right < text.length; right++) {
    const incoming = text[right];

    if (required.has(incoming)) {
      const remaining = required.get(incoming)!;

      if (remaining > 0) {
        matched++;
      }

      required.set(incoming, remaining - 1);
    }

    while (matched === pattern.length) {
      const currentLength = right - left + 1;

      if (currentLength < bestLength) {
        bestLength = currentLength;
        bestStart = left;
      }

      const outgoing = text[left];

      if (required.has(outgoing)) {
        const remaining = required.get(outgoing)! + 1;

        required.set(outgoing, remaining);

        if (remaining > 0) {
          matched--;
        }
      }

      left++;
    }
  }

  return bestLength === Infinity
    ? ""
    : text.slice(bestStart, bestStart + bestLength);
}

console.log(
  minimumWindow("ADOBECODEBANC", "ABC")
);
// "BANC"
```

Complexity:

* Time: `O(n + m)` average.
* Auxiliary space: `O(k)`.

Here, `n` is the text length, `m` is the pattern length, and `k` is the number of distinct required characters.

This implementation assumes ordinary UTF-16 character indexing, suitable for the ASCII example. A Unicode code-point-aware implementation should use a consistent character representation throughout.

# 🗁 String Search Problems

### 🖆 Find the First Occurrence of a Pattern

Find the first index where a pattern occurs inside a text.

```typescript
function findPattern(
  text: string,
  pattern: string
): number {
  return text.indexOf(pattern);
}

console.log(findPattern("hello world", "world"));
// 6
```

JavaScript's `indexOf()` returns a UTF-16 code-unit index.

Typical complexity depends on the JavaScript engine's implementation and should not be assumed to be universally linear.

### 🖆 Find All Pattern Occurrences

Find every starting index where a pattern occurs, including overlapping matches.

```typescript
function findAllOccurrences(
  text: string,
  pattern: string
): number[] {
  const result: number[] = [];

  if (pattern.length === 0) {
    return result;
  }

  let start = 0;

  while (start <= text.length - pattern.length) {
    const index = text.indexOf(pattern, start);

    if (index === -1) {
      break;
    }

    result.push(index);
    start = index + 1;
  }

  return result;
}

console.log(findAllOccurrences("aaaaa", "aa"));
// [0, 1, 2, 3]
```

The search resumes one position after each match, preserving overlapping occurrences.

The complexity depends on the underlying string-search implementation and the number of matches.

### 🖆 Longest Common Prefix

Find the longest prefix shared by every string in an array.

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

* Time: `O(w × m)` worst case.
* Auxiliary space: `O(m)`.

Here, `w` is the number of words and `m` is the maximum word length.

# 🗁 Advanced String Problems

### 🖆 Longest Common Subsequence

The longest common subsequence (LCS) is the longest sequence that appears in two strings in the same relative order, but not necessarily contiguously.

Example:

```text
First:  ABCDGH
Second: AEDFHR

LCS: ADH
Length: 3
```

Dynamic programming is commonly used to solve this problem.

Implementation:

```typescript
function longestCommonSubsequence(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(
          dp[i - 1][j],
          dp[i][j - 1]
        );
      }
    }
  }

  return dp[m][n];
}

console.log(
  longestCommonSubsequence("ABCDGH", "AEDFHR")
);
// 3
```

Complexity:

* Time: `O(m × n)`.
* Auxiliary space: `O(m × n)`.

### 🖆 Edit Distance

Edit distance measures the minimum number of operations needed to transform one string into another.

The standard Levenshtein distance allows:

* Insertion.
* Deletion.
* Replacement.

Example:

```text
First:  kitten
Second: sitting

Distance: 3
```

Implementation:

```typescript
function editDistance(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 0; i <= m; i++) {
    dp[i][0] = i;
  }

  for (let j = 0; j <= n; j++) {
    dp[0][j] = j;
  }

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1];
      } else {
        dp[i][j] = 1 + Math.min(
          dp[i - 1][j],
          dp[i][j - 1],
          dp[i - 1][j - 1]
        );
      }
    }
  }

  return dp[m][n];
}

console.log(editDistance("kitten", "sitting"));
// 3
```

Complexity:

* Time: `O(m × n)`.
* Auxiliary space: `O(m × n)`.

### 🖆 Implement String-to-Integer Conversion

Convert a numeric string into an integer while handling leading whitespace, signs, and invalid characters.

```typescript
function parseInteger(text: string): number {
  const input = text.trim();

  if (input.length === 0) {
    return 0;
  }

  let index = 0;
  let sign = 1;

  if (input[index] === "-") {
    sign = -1;
    index++;
  } else if (input[index] === "+") {
    index++;
  }

  let result = 0;
  let hasDigit = false;

  while (index < input.length) {
    const code = input.charCodeAt(index);
    const digit = code - 48;

    if (digit < 0 || digit > 9) {
      break;
    }

    hasDigit = true;
    result = result * 10 + digit;

    index++;
  }

  if (!hasDigit) {
    return 0;
  }

  return sign * result;
}

console.log(parseInteger("  -123abc"));
// -123
```

Complexity:

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

This simplified implementation does not enforce 32-bit integer overflow limits.

# 🗁 String Problem Complexity Summary

| Problem | Technique | Time Complexity |
|---|---|---:|
| Reverse string | Array conversion | `O(n)` |
| Palindrome check | Two pointers | `O(n)` |
| Count vowels | Single traversal | `O(n)` |
| Count words | String splitting | `O(n)` |
| Character frequency | Hash map | `O(n)` average |
| Duplicate characters | Frequency map | `O(n)` average |
| Valid anagram | Frequency map | `O(n)` average |
| Group anagrams | Sorting and hashing | `O(w × m log m)` |
| Longest unique substring | Sliding window | `O(n)` average |
| Longest palindrome | Center expansion | `O(n²)` |
| Minimum window substring | Sliding window | `O(n + m)` average |
| Naive pattern search | Nested loops | `O(n × m)` |
| KMP search | Prefix-function preprocessing | `O(n + m)` |
| Longest common subsequence | Dynamic programming | `O(m × n)` |
| Edit distance | Dynamic programming | `O(m × n)` |

# 🗁 Common Mistakes

### 🖆 Ignoring Empty Inputs

Always consider:

* Empty strings.
* Empty arrays of strings.
* Empty search patterns.
* Patterns longer than the text.

### 🖆 Incorrect Boundary Conditions

Substring algorithms frequently fail because of incorrect loop conditions or window boundaries.

Test the first and last valid positions carefully.

### 🖆 Confusing Substring and Subsequence

A substring is contiguous. A subsequence preserves relative order but can skip characters.

These definitions lead to different algorithms.

### 🖆 Repeated String Concatenation

Repeatedly building strings can introduce unnecessary allocations.

Consider arrays followed by `join()` when constructing output incrementally, especially for larger inputs.

Actual performance depends on the JavaScript engine.

### 🖆 Ignoring Unicode

JavaScript string indexes represent UTF-16 code units.

Choose whether the problem requires code units, code points, or grapheme clusters and use that representation consistently.

### 🖆 Overlooking Complexity

A solution that checks every substring may appear correct but can have cubic time complexity when substring contents are repeatedly copied or processed.

Look for opportunities to reuse previously computed information.

# 🗁 Problem-Solving Strategy

Use a structured process when approaching unfamiliar string problems.

### 🖆 Understand the Input and Output

Identify:

* What the input represents.
* What result is required.
* Whether case matters.
* Whether whitespace and punctuation matter.
* How Unicode characters should be interpreted.
* Whether overlapping matches are allowed.

### 🖆 Identify the Pattern

Determine whether the problem suggests:

* Two pointers.
* Sliding window.
* Frequency counting.
* Sorting.
* Prefix or suffix comparison.
* Pattern matching.
* Dynamic programming.
* Trie operations.

### 🖆 Start With a Correct Baseline

Develop a simple solution first.

For example, sorting can solve an anagram problem before optimizing it with frequency counting.

### 🖆 Optimize the Algorithm

Look for repeated work.

Consider:

* Hash maps to avoid repeated searching.
* Sliding windows to reuse window information.
* Prefix tables to avoid repeated comparisons.
* Dynamic programming to reuse subproblem results.

### 🖆 Test Edge Cases

A useful test set includes:

```text
""
"a"
"aa"
"ab"
"abba"
"abcabc"
"aaaaa"
"Hello World"
"😀a😀"
```

Adapt these inputs to the specific problem requirements.

### 🖆 Analyze Complexity

Document:

* Input size.
* Number of traversals.
* Nested loops.
* Data structure operations.
* Additional memory allocations.
* Output storage requirements.

# 🗁 Practice Problems

### 🖆 Beginner

* Reverse a string.
* Check whether a string is a palindrome.
* Count vowels and consonants.
* Count words.
* Find the first non-repeating character.
* Find duplicate characters.
* Check whether two strings are anagrams.
* Find the longest common prefix.

### 🖆 Intermediate

* Longest substring without repeating characters.
* Group anagrams.
* Find all anagram occurrences.
* Longest palindromic substring.
* Minimum window substring.
* String compression.
* Find all pattern occurrences.
* Compare strings containing backspaces.

### 🖆 Advanced

* Implement KMP.
* Implement Rabin-Karp.
* Longest common subsequence.
* Edit distance.
* Distinct subsequences.
* Word break.
* Regular expression matching.
* Wildcard pattern matching.
* Palindrome partitioning.
* Shortest common supersequence.

# 🗁 Key Takeaways

* String problems are solved using a combination of fundamental algorithms and reusable patterns.
* Two pointers are useful for directional comparisons and in-place-style processing.
* Sliding windows efficiently handle contiguous substring constraints.
* Frequency maps solve character-counting and anagram problems.
* KMP and Rabin-Karp provide advanced pattern-searching techniques.
* Dynamic programming handles problems such as LCS and edit distance.
* Tries are useful for prefix-based searching and autocomplete.
* Always define string comparison rules and Unicode behavior.
* Analyze both time and space complexity before choosing a solution.
