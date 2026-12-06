# Palindrome

A palindrome is a sequence that reads the same forward and backward.

Palindromes can be found in strings, numbers, arrays, and other ordered data structures.

In programming, palindrome problems are commonly solved using string traversal, two pointers, recursion, and character comparison.

They are useful for understanding symmetry, sequence comparison, and efficient algorithm design.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand palindrome fundamentals.
* Identify different types of palindromes.
* Check whether a string is a palindrome.
* Implement palindrome algorithms using two pointers.
* Solve palindrome problems using recursion.
* Handle spaces, punctuation, and letter casing.
* Understand Unicode considerations.
* Analyze palindrome algorithm complexity.
* Solve common palindrome-related problems.

# 🗁 Understanding Palindromes

A palindrome remains identical when its elements are read in reverse order.

### 🖆 String Examples

| String | Palindrome |
|---|---|
| `level` | Yes |
| `madam` | Yes |
| `racecar` | Yes |
| `hello` | No |
| `programming` | No |
| `abba` | Yes |

### 🖆 Visual Representation

Consider the string `LEVEL`:

```text
Forward:  L E V E L
Backward: L E V E L

Result: Palindrome
```

For `HELLO`:

```text
Forward:  H E L L O
Backward: O L L E H

Result: Not a palindrome
```

### 🖆 Palindrome Characteristics

A palindrome has the following properties:

* Its sequence is symmetric.
* Corresponding elements from opposite ends are equal.
* Every element has a matching position when the sequence is reversed.
* A single-element sequence is always a palindrome.
* An empty sequence is generally considered a palindrome in algorithmic implementations.

# 🗁 Types of Palindromes

Palindromes can be classified according to the type of sequence and comparison rules.

### 🖆 String Palindrome

A string palindrome reads identically in both directions.

Examples:

```text
madam
level
radar
```

### 🖆 Numeric Palindrome

A numeric palindrome has the same digits when read forward and backward.

Examples:

```text
121
1331
12321
```

Non-examples:

```text
123
4567
120
```

### 🖆 Sentence Palindrome

A sentence palindrome can be defined by ignoring spaces, punctuation, and letter casing.

Example:

```text
A man, a plan, a canal: Panama
```

After normalization:

```text
amanaplanacanalpanama
```

The normalized sequence is a palindrome.

The normalization rules must be defined explicitly because different applications may treat punctuation, symbols, and Unicode characters differently.

### 🖆 Single-Character Palindrome

Every single-character string is a palindrome.

```text
A
7
😀
```

### 🖆 Empty String Palindrome

An empty string contains no mismatching characters.

Therefore, most algorithmic definitions consider it a palindrome.

# 🗁 Palindrome Checking With Two Pointers

The two-pointer technique is one of the most efficient approaches to palindrome checking.

It compares characters from opposite ends and moves both pointers toward the center.

### 🖆 Algorithm Concept

For the string `RACECAR`:

```text
R A C E C A R
↑             ↑
left          right
```

Comparison sequence:

```text
R == R
A == A
C == C
```

All corresponding characters match, so the string is a palindrome.

### 🖆 Algorithm Steps

1. Initialize the left pointer at index `0`.
2. Initialize the right pointer at the final index.
3. Compare the characters at both positions.
4. Return `false` if they are different.
5. Move the left pointer forward.
6. Move the right pointer backward.
7. Continue until the pointers meet or cross.
8. Return `true` if no mismatch is found.

### 🖆 TypeScript Implementation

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

console.log(isPalindrome("level"));
// true
```

This implementation compares UTF-16 code units and is suitable for basic ASCII text.

### 🖆 Complexity Analysis

Let `n` represent the string length.

| Measurement | Complexity |
|---|---:|
| Best-case time | `O(1)` |
| Worst-case time | `O(n)` |
| Auxiliary space | `O(1)` |

The algorithm compares at most approximately half the string because each iteration checks two positions.

# 🗁 Palindrome Checking With String Reversal

Another approach reverses the string and compares it with the original.

### 🖆 Algorithm Concept

For:

```text
Original:  LEVEL
Reversed:  LEVEL
```

If both strings are equal, the original string is a palindrome.

### 🖆 TypeScript Implementation

```typescript
function isPalindromeByReversal(text: string): boolean {
  const reversed = [...text].reverse().join("");

  return text === reversed;
}

console.log(isPalindromeByReversal("level"));
// true

console.log(isPalindromeByReversal("hello"));
// false
```

This implementation reverses Unicode code points rather than UTF-16 code units.

It does not necessarily preserve grapheme clusters.

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n)` |
| Auxiliary space | `O(n)` |

The algorithm creates an intermediate array and a reversed string.

Compared with the two-pointer approach, it requires additional memory.

# 🗁 Palindrome Checking With Recursion

Recursion can solve palindrome problems by comparing the outermost characters and then processing the smaller inner substring.

### 🖆 Recursive Concept

For:

```text
R A C E C A R
↑             ↑
```

First compare:

```text
R == R
```

Then consider the remaining sequence:

```text
A C E C A
↑       ↑
```

Continue until the base case is reached.

### 🖆 TypeScript Implementation

```typescript
function isPalindromeRecursive(
  text: string,
  left: number = 0,
  right: number = text.length - 1
): boolean {
  if (left >= right) {
    return true;
  }

  if (text[left] !== text[right]) {
    return false;
  }

  return isPalindromeRecursive(
    text,
    left + 1,
    right - 1
  );
}

console.log(isPalindromeRecursive("racecar"));
// true

console.log(isPalindromeRecursive("hello"));
// false
```

This implementation compares UTF-16 code units.

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n)` |
| Auxiliary space | `O(n)` call stack |

Recursive calls continue until the middle of the string is reached.

For large inputs, the recursive implementation may exceed the JavaScript runtime's call-stack limit.

# 🗁 Case-Insensitive Palindrome

A case-insensitive palindrome ignores differences between uppercase and lowercase letters.

For example:

```text
Madam
```

After converting to lowercase:

```text
madam
```

The resulting string is a palindrome.

### 🖆 TypeScript Implementation

```typescript
function isCaseInsensitivePalindrome(
  text: string
): boolean {
  const normalized = text.toLowerCase();

  let left = 0;
  let right = normalized.length - 1;

  while (left < right) {
    if (normalized[left] !== normalized[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isCaseInsensitivePalindrome("Madam"));
// true

console.log(isCaseInsensitivePalindrome("RaceCar"));
// true
```

This is a basic case-insensitive implementation. Some languages have locale-specific casing behavior, so international text may require additional handling.

# 🗁 Palindrome With Spaces and Punctuation

Some palindrome problems ignore spaces, punctuation, and letter casing.

Consider:

```text
A man, a plan, a canal: Panama
```

The comparison should use only the selected characters.

### 🖆 Normalization Approach

```typescript
function normalizePalindromeText(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^a-z0-9]/g, "");
}

function isSentencePalindrome(text: string): boolean {
  const normalized = normalizePalindromeText(text);

  let left = 0;
  let right = normalized.length - 1;

  while (left < right) {
    if (normalized[left] !== normalized[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(
  isSentencePalindrome("A man, a plan, a canal: Panama")
);
// true
```

The regular expression keeps only ASCII lowercase letters and digits after lowercasing.

### 🖆 Complexity Analysis

Let `n` be the original input length.

| Measurement | Complexity |
|---|---:|
| Normalization time | `O(n)` |
| Palindrome comparison | `O(n)` |
| Total time | `O(n)` |
| Auxiliary space | `O(n)` |

The normalized string requires additional memory.

# 🗁 Palindrome Checking With Two Pointers Without Normalization

Normalization can be avoided by skipping unwanted characters while moving the pointers.

This approach is useful when the comparison rules are simple and should not require constructing another string.

### 🖆 TypeScript Implementation

```typescript
function isAlphaNumericPalindrome(text: string): boolean {
  let left = 0;
  let right = text.length - 1;

  while (left < right) {
    while (
      left < right &&
      !/[a-z0-9]/i.test(text[left])
    ) {
      left++;
    }

    while (
      left < right &&
      !/[a-z0-9]/i.test(text[right])
    ) {
      right--;
    }

    if (
      text[left].toLowerCase() !==
      text[right].toLowerCase()
    ) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(
  isAlphaNumericPalindrome("A man, a plan, a canal: Panama")
);
// true
```

This implementation assumes ASCII alphanumeric characters.

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n)` |
| Auxiliary space | `O(1)` |

Each pointer moves through the string at most once.

# 🗁 Numeric Palindrome

A numeric palindrome has the same digit sequence when read forward and backward.

For example:

```text
121 → 121
1331 → 1331
12321 → 12321
```

There are two common approaches: converting the number to a string or reversing its digits mathematically.

### 🖆 Numeric Palindrome Using String Conversion

```typescript
function isNumericPalindrome(value: number): boolean {
  if (!Number.isSafeInteger(value) || value < 0) {
    return false;
  }

  const text = String(value);

  return text === [...text].reverse().join("");
}

console.log(isNumericPalindrome(121));
// true

console.log(isNumericPalindrome(123));
// false

console.log(isNumericPalindrome(-121));
// false
```

This implementation rejects negative values and numbers outside JavaScript's safe integer range.

### 🖆 Numeric Palindrome Using Arithmetic

The number can be reversed by extracting its digits.

```typescript
function isNumericPalindromeArithmetic(
  value: number
): boolean {
  if (!Number.isSafeInteger(value) || value < 0) {
    return false;
  }

  let original = value;
  let reversed = 0;

  while (original > 0) {
    const digit = original % 10;

    reversed = reversed * 10 + digit;

    original = Math.floor(original / 10);
  }

  return value === reversed;
}

console.log(isNumericPalindromeArithmetic(121));
// true

console.log(isNumericPalindromeArithmetic(123));
// false
```

The value `0` is also correctly treated as a palindrome.

### 🖆 Complexity Analysis

Let `d` represent the number of decimal digits.

| Approach | Time | Auxiliary Space |
|---|---:|---:|
| String conversion | `O(d)` | `O(d)` |
| Arithmetic reversal | `O(d)` | `O(1)` |

The arithmetic approach avoids creating a string or array.

# 🗁 Longest Palindromic Substring

A palindromic substring is a contiguous portion of a string that is itself a palindrome.

The longest palindromic substring problem asks for the longest contiguous palindrome within a given string.

Example:

```text
Input:  "babad"
Output: "bab"
```

`"aba"` is also a valid longest answer.

### 🖆 Expand Around Center

Every palindrome has one of two possible centers:

* A single character for odd-length palindromes.
* A gap between two characters for even-length palindromes.

For example:

```text
Odd length:
A B C B A
    ↑
  Center

Even length:
A B B A
  ↑ ↑
 Center
```

The algorithm expands outward while the characters on both sides match.

### 🖆 TypeScript Implementation

```typescript
function longestPalindrome(text: string): string {
  let bestStart = 0;
  let bestLength = 0;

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

  return text.slice(bestStart, bestStart + bestLength);
}

console.log(longestPalindrome("babad"));
// bab

console.log(longestPalindrome("cbbd"));
// bb
```

This implementation uses UTF-16 code-unit indexing.

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n²)` |
| Auxiliary space | `O(1)` excluding returned string |

There are approximately `2n - 1` possible centers. Each expansion can examine up to `O(n)` characters.

# 🗁 Palindrome Substrings

Another palindrome problem asks for the total number of palindromic substrings in a string.

Different occurrences are counted separately, even if they contain the same text.

For example:

```text
Input: "aaa"

Palindromic substrings:
"a" at index 0
"a" at index 1
"a" at index 2
"aa" at index 0
"aa" at index 1
"aaa" at index 0

Total: 6
```

### 🖆 Expand Around Every Center

```typescript
function countPalindromicSubstrings(text: string): number {
  let count = 0;

  function expand(left: number, right: number): void {
    while (
      left >= 0 &&
      right < text.length &&
      text[left] === text[right]
    ) {
      count++;

      left--;
      right++;
    }
  }

  for (let index = 0; index < text.length; index++) {
    expand(index, index);
    expand(index, index + 1);
  }

  return count;
}

console.log(countPalindromicSubstrings("aaa"));
// 6

console.log(countPalindromicSubstrings("abc"));
// 3
```

### 🖆 Complexity Analysis

| Measurement | Complexity |
|---|---:|
| Time | `O(n²)` |
| Auxiliary space | `O(1)` |

The algorithm expands from every possible center and counts each matching substring.

# 🗁 Palindrome Partitioning

Palindrome partitioning divides a string into substrings such that every resulting substring is a palindrome.

For example:

```text
Input: "aab"

Possible partitions:
["a", "a", "b"]
["aa", "b"]
```

This problem is commonly solved using backtracking.

### 🖆 Backtracking Concept

At each position:

1. Try every possible ending position.
2. Check whether the selected substring is a palindrome.
3. If it is, add it to the current partition.
4. Recursively process the remaining string.
5. Remove the selection when returning from recursion.

### 🖆 TypeScript Implementation

```typescript
function partitionPalindromes(
  text: string
): string[][] {
  const result: string[][] = [];
  const current: string[] = [];

  function isRangePalindrome(
    left: number,
    right: number
  ): boolean {
    while (left < right) {
      if (text[left] !== text[right]) {
        return false;
      }

      left++;
      right--;
    }

    return true;
  }

  function backtrack(start: number): void {
    if (start === text.length) {
      result.push([...current]);
      return;
    }

    for (
      let end = start;
      end < text.length;
      end++
    ) {
      if (isRangePalindrome(start, end)) {
        current.push(text.slice(start, end + 1));

        backtrack(end + 1);

        current.pop();
      }
    }
  }

  backtrack(0);

  return result;
}

console.log(partitionPalindromes("aab"));
// [["a", "a", "b"], ["aa", "b"]]
```

### 🖆 Complexity Analysis

The number of possible partitions can grow exponentially.

| Measurement | Complexity |
|---|---:|
| Worst-case time | Exponential |
| Auxiliary recursion space | `O(n)` |
| Result space | Depends on the number and size of partitions |

The implementation checks palindromic ranges directly. A dynamic programming table can be introduced to avoid repeating palindrome checks.

# 🗁 Unicode Considerations

Palindrome algorithms must define what constitutes a character.

JavaScript strings use UTF-16, so indexing can split supplementary Unicode characters into surrogate code units.

### 🖆 Code-Point-Aware Palindrome

```typescript
function isUnicodePalindrome(text: string): boolean {
  const characters = [...text];

  let left = 0;
  let right = characters.length - 1;

  while (left < right) {
    if (characters[left] !== characters[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isUnicodePalindrome("A😀A"));
// true
```

This compares Unicode code points.

### 🖆 Grapheme-Aware Palindrome

For user-perceived characters, use `Intl.Segmenter`.

```typescript
function isGraphemePalindrome(text: string): boolean {
  const segmenter = new Intl.Segmenter(
    undefined,
    { granularity: "grapheme" }
  );

  const characters = Array.from(
    segmenter.segment(text),
    item => item.segment
  );

  let left = 0;
  let right = characters.length - 1;

  while (left < right) {
    if (characters[left] !== characters[right]) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}
```

If canonically equivalent Unicode representations should count as equal, normalize the input consistently before segmentation and comparison.

# 🗁 Palindrome Algorithm Complexity Comparison

Let `n` represent the input length in the selected string representation.

| Approach | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Two pointers | `O(n)` | `O(1)` |
| String reversal | `O(n)` | `O(n)` |
| Recursion | `O(n)` | `O(n)` |
| Normalization plus two pointers | `O(n)` | `O(n)` |
| Skip-character two pointers | `O(n)` | `O(1)` |
| Longest palindrome, center expansion | `O(n²)` | `O(1)` |
| Count palindromic substrings | `O(n²)` | `O(1)` |
| Palindrome partitioning | Exponential | `O(n)` recursion, excluding results |

### 🖆 Choosing an Approach

| Requirement | Recommended Technique |
|---|---|
| Basic palindrome validation | Two pointers |
| Simple implementation | String reversal |
| Avoid additional string allocation | Two pointers |
| Recursive learning exercise | Recursion |
| Ignore punctuation and spaces | Normalization or skipping |
| Find longest palindrome | Expand around center |
| Count palindrome substrings | Expand around center |
| Generate all palindrome partitions | Backtracking |

# 🗁 Common Mistakes

### 🖆 Comparing Only Half the String Incorrectly

A palindrome algorithm only needs to compare mirrored positions.

The loop should stop when the pointers meet or cross.

```typescript
while (left < right) {
  // Compare and move pointers.
}
```

### 🖆 Forgetting Case Sensitivity

`"Madam"` and `"madam"` are not identical strings.

Normalize case when the problem requires case-insensitive comparison.

### 🖆 Ignoring Spaces and Punctuation

Sentence-palindrome problems often require filtering unwanted characters.

Always establish which characters should participate in comparison.

### 🖆 Breaking Unicode Characters

Direct string indexing can split supplementary characters.

Use code-point iteration or grapheme segmentation according to the required character model.

### 🖆 Creating Unnecessary Reversed Strings

String reversal is easy to understand, but it requires additional memory.

Two pointers usually provide a better solution when only palindrome validation is required.

### 🖆 Confusing Substrings With Subsequences

A substring must be contiguous.

A subsequence preserves relative order but can skip elements.

For example, in `"abcde"`:

* `"bcd"` is a substring.
* `"ace"` is a subsequence, but not a substring.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Palindrome

Implement a function that checks whether a string is a palindrome using two pointers.

Expected examples:

```typescript
isPalindrome("racecar");
// true

isPalindrome("developer");
// false
```

### 🖆 Exercise: Valid Sentence Palindrome

Ignore uppercase/lowercase differences, spaces, and punctuation.

Expected example:

```typescript
isSentencePalindrome(
  "A man, a plan, a canal: Panama"
);
// true
```

### 🖆 Exercise: Numeric Palindrome

Determine whether an integer is a palindrome without converting it to a string.

Expected examples:

```typescript
isNumericPalindromeArithmetic(121);
// true

isNumericPalindromeArithmetic(123);
// false
```

### 🖆 Exercise: Longest Palindromic Substring

Find the longest palindromic substring.

Expected example:

```typescript
longestPalindrome("cbbd");
// bb
```

### 🖆 Exercise: Count Palindromic Substrings

Count every palindromic substring, including repeated occurrences at different positions.

Expected example:

```typescript
countPalindromicSubstrings("aaa");
// 6
```

### 🖆 Exercise: Palindrome Partitioning

Return every possible partition in which each substring is a palindrome.

Expected example:

```typescript
partitionPalindromes("aab");
// [["a", "a", "b"], ["aa", "b"]]
```

# 🗁 Key Takeaways

* A palindrome reads identically in both directions.
* Two pointers provide an efficient `O(n)` palindrome check with `O(1)` auxiliary space.
* String reversal is simple but requires additional memory.
* Recursion provides an alternative approach but consumes call-stack space.
* Sentence-palindrome problems require clearly defined normalization rules.
* Numeric palindromes can be checked using strings or arithmetic.
* Expand-around-center efficiently solves longest-palindrome and palindrome-counting problems in `O(n²)` time.
* Backtracking can generate all palindrome partitions.
* Unicode-aware palindrome checking must distinguish UTF-16 code units, code points, and grapheme clusters.
