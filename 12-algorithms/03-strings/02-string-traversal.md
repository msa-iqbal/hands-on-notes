# String Traversal

String traversal is the process of visiting string elements in a defined order to inspect, process, or analyze their contents.

It is one of the most fundamental techniques in string algorithms. Operations such as counting characters, searching for a value, checking palindromes, and validating text patterns all rely on string traversal.

In TypeScript, strings can be traversed using several techniques. The correct technique depends on whether the algorithm operates on UTF-16 code units, Unicode code points, or grapheme clusters.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Traverse strings using loops and iterators.
* Understand forward and backward traversal.
* Distinguish code-unit traversal from code-point traversal.
* Traverse Unicode grapheme clusters.
* Use indexes to control traversal.
* Apply common traversal patterns.
* Analyze traversal time and space complexity.
* Avoid common indexing and boundary errors.

# 🗁 Understanding String Traversal

A string contains an ordered sequence of textual data.

Consider:

```typescript
const text = "HELLO";
```

Its UTF-16 code units can be represented as:

```text
Character: H  E  L  L  O
Index:     0  1  2  3  4
```

Forward traversal visits elements from the beginning to the end.

```text
H → E → L → L → O
```

Backward traversal visits elements from the end to the beginning.

```text
O → L → L → E → H
```

Traversal can be used to:

* Count occurrences.
* Find a particular character.
* Calculate character frequencies.
* Validate a sequence.
* Compare characters.
* Build a transformed result.
* Detect patterns.

# 🗁 Forward Traversal

Forward traversal processes a string from its first element to its last element.

### 🖆 Using a Traditional for Loop

A traditional `for` loop provides direct control over the index.

```typescript
function traverseForward(text: string): void {
  for (let index = 0; index < text.length; index++) {
    console.log(text[index]);
  }
}

traverseForward("HELLO");
```

Output:

```text
H
E
L
L
O
```

The loop starts at index `0` and continues while the index is smaller than the string length.

### 🖆 Using for...of

The `for...of` loop iterates over Unicode code points rather than individual UTF-16 code units.

```typescript
function traverseCharacters(text: string): void {
  for (const character of text) {
    console.log(character);
  }
}

traverseCharacters("A😀B");
```

Output:

```text
A
😀
B
```

This is generally preferable when processing Unicode code points.

However, it does not combine multiple code points into user-perceived grapheme clusters.

### 🖆 Using forEach() After Conversion

Strings do not directly provide an array-style `forEach()` method.

Convert the string into an array first:

```typescript
function traverseWithForEach(text: string): void {
  [...text].forEach((character, index) => {
    console.log(index, character);
  });
}

traverseWithForEach("HELLO");
```

This creates an intermediate array containing Unicode code points.

**Complexity:**

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the intermediate array.

Here, `n` represents the number of Unicode code points.

# 🗁 Backward Traversal

Backward traversal processes a string from its final element toward its first element.

It is useful for:

* Reversing strings.
* Checking palindromes.
* Processing suffixes.
* Comparing characters from opposite ends.

### 🖆 Using a Reverse for Loop

```typescript
function traverseBackward(text: string): void {
  for (let index = text.length - 1; index >= 0; index--) {
    console.log(text[index]);
  }
}

traverseBackward("HELLO");
```

Output:

```text
O
L
L
E
H
```

This example traverses UTF-16 code units.

### 🖆 Backward Traversal With Unicode Code Points

For Unicode-aware backward traversal, convert the string into an array of code points.

```typescript
function traverseBackwardUnicode(text: string): void {
  const characters = [...text];

  for (let index = characters.length - 1; index >= 0; index--) {
    console.log(characters[index]);
  }
}

traverseBackwardUnicode("A😀B");
```

Output:

```text
B
😀
A
```

**Complexity:**

* Time: `O(n)`.
* Auxiliary space: `O(n)` for the code-point array.

For grapheme-aware backward traversal, use `Intl.Segmenter` to segment the input before reversing the segments.

# 🗁 Traversal With Indexes

Indexes provide access to specific string positions and allow algorithms to control which elements are processed.

### 🖆 Accessing Elements by Index

```typescript
function printCharacters(text: string): void {
  for (let index = 0; index < text.length; index++) {
    const character = text[index];

    console.log(`Index ${index}: ${character}`);
  }
}

printCharacters("CODE");
```

Output:

```text
Index 0: C
Index 1: O
Index 2: D
Index 3: E
```

The index is a UTF-16 code-unit offset.

### 🖆 Traversing a Specific Range

Sometimes an algorithm needs to process only part of a string.

```typescript
function traverseRange(
  text: string,
  start: number,
  end: number
): void {
  for (let index = start; index < end; index++) {
    console.log(text[index]);
  }
}

traverseRange("ALGORITHM", 2, 6);
```

Output:

```text
G
O
R
I
```

The range uses an inclusive starting index and an exclusive ending index.

The valid range must satisfy:

```text
0 <= start <= end <= text.length
```

This example assumes the input uses single-code-unit characters.

# 🗁 Traversal With while Loops

A `while` loop can also perform string traversal.

It is useful when the traversal condition is more complex than a simple index range.

### 🖆 Basic while Traversal

```typescript
function traverseWithWhile(text: string): void {
  let index = 0;

  while (index < text.length) {
    console.log(text[index]);

    index++;
  }
}

traverseWithWhile("HELLO");
```

### 🖆 Conditional Traversal

```typescript
function findFirstDigit(text: string): number {
  let index = 0;

  while (index < text.length) {
    const character = text[index];

    if (character >= "0" && character <= "9") {
      return index;
    }

    index++;
  }

  return -1;
}

console.log(findFirstDigit("user123"));
// 4
```

The algorithm stops immediately when it finds a digit.

**Complexity:**

* Best case: `O(1)`.
* Worst case: `O(n)`.
* Auxiliary space: `O(1)`.

The digit check assumes ASCII decimal digits.

# 🗁 Traversal With Two Pointers

Two-pointer traversal uses two indexes to process a string from different positions.

The pointers commonly move toward each other or move independently.

### 🖆 Left and Right Pointers

Consider a string:

```text
A L G O R I T H M
↑               ↑
left            right
```

The left pointer begins at the first index, while the right pointer begins at the last index.

```typescript
function compareEnds(text: string): void {
  let left = 0;
  let right = text.length - 1;

  while (left < right) {
    console.log(text[left], text[right]);

    left++;
    right--;
  }
}

compareEnds("ALGORITHM");
```

Output:

```text
A M
L H
G T
O I
```

This example assumes ASCII or another representation where each processed character occupies one UTF-16 code unit.

### 🖆 Comparing Opposite Characters

Two pointers can check whether a string is a palindrome.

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

console.log(isPalindrome("level"));
// true

console.log(isPalindrome("hello"));
// false
```

**Complexity:**

* Time: `O(n)` worst case.
* Auxiliary space: `O(1)`.

This implementation assumes a string consisting of single-code-unit characters, such as ASCII. A Unicode code-point-aware version would first convert the string to an array of code points.

# 🗁 Traversing Unicode Code Points

JavaScript strings use UTF-16, so direct indexing does not always return a complete Unicode character.

### 🖆 The UTF-16 Indexing Problem

```typescript
const text = "A😀B";

console.log(text.length);
// 4

for (let index = 0; index < text.length; index++) {
  console.log(text[index]);
}
```

The emoji is represented by two surrogate code units. The loop therefore processes those units separately.

### 🖆 Using for...of

```typescript
function printCodePoints(text: string): void {
  for (const codePoint of text) {
    console.log(codePoint);
  }
}

printCodePoints("A😀B");
```

Each iteration produces one Unicode code point.

### 🖆 Using Array.from()

```typescript
const text = "A😀B";

const codePoints = Array.from(text);

console.log(codePoints);
// ["A", "😀", "B"]
```

`Array.from()` uses the string iterator and produces an array of code points.

### 🖆 Using Code Point Values

```typescript
function printCodePointValues(text: string): void {
  for (const character of text) {
    const value = character.codePointAt(0);

    console.log(character, value);
  }
}

printCodePointValues("A😀B");
```

This is useful when an algorithm needs to inspect numeric Unicode code-point values.

# 🗁 Traversing Grapheme Clusters

Unicode code points are not always equivalent to visible characters.

A grapheme cluster represents a user-perceived character and may contain multiple code points.

### 🖆 Using Intl.Segmenter

```typescript
function traverseGraphemes(text: string): void {
  const segmenter = new Intl.Segmenter(
    undefined,
    { granularity: "grapheme" }
  );

  for (const item of segmenter.segment(text)) {
    console.log(item.segment);
  }
}

traverseGraphemes("Hello 👨‍👩‍👧‍👦");
```

This traverses the text by grapheme clusters rather than UTF-16 code units or individual code points.

### 🖆 Why Grapheme Traversal Matters

Consider:

```typescript
const text = "e\u0301";
```

The text contains:

* The letter `e`.
* A combining acute accent.

It can appear visually as one accented character.

Its representations differ:

```typescript
console.log(text.length);
// 2 UTF-16 code units

console.log([...text].length);
// 2 Unicode code points
```

Grapheme segmentation treats the sequence as one user-perceived character.

Use grapheme traversal for tasks such as:

* Character limits in user interfaces.
* Cursor movement.
* User-perceived character counting.
* Text editing.
* Display-oriented text processing.

# 🗁 Common String Traversal Patterns

### 🖆 Counting Characters

A basic traversal can count the number of elements.

```typescript
function countCharacters(text: string): number {
  let count = 0;

  for (const character of text) {
    count++;
  }

  return count;
}

console.log(countCharacters("HELLO"));
// 5
```

This counts Unicode code points, not grapheme clusters.

**Complexity:**

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Counting a Specific Character

```typescript
function countCharacter(
  text: string,
  target: string
): number {
  let count = 0;

  for (const character of text) {
    if (character === target) {
      count++;
    }
  }

  return count;
}

console.log(countCharacter("banana", "a"));
// 3
```

This implementation compares code-point strings. The target should represent one code point if the intended operation is single-character counting.

**Complexity:**

* Time: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Finding the First Occurrence

```typescript
function findCharacter(
  text: string,
  target: string
): number {
  let index = 0;

  for (const character of text) {
    if (character === target) {
      return index;
    }

    index += character.length;
  }

  return -1;
}

console.log(findCharacter("banana", "n"));
// 2
```

The returned value is a UTF-16 index, not a code-point position.

This distinction matters when the string contains supplementary Unicode characters.

**Complexity:**

* Best case: `O(1)`.
* Worst case: `O(n)`.
* Auxiliary space: `O(1)`.

### 🖆 Building a New String During Traversal

```typescript
function removeSpaces(text: string): string {
  let result = "";

  for (const character of text) {
    if (character !== " ") {
      result += character;
    }
  }

  return result;
}

console.log(removeSpaces("HELLO WORLD"));
// HELLOWORLD
```

This example removes ordinary space characters, not every kind of whitespace.

An alternative uses an array:

```typescript
function removeSpacesEfficiently(text: string): string {
  const result: string[] = [];

  for (const character of text) {
    if (character !== " ") {
      result.push(character);
    }
  }

  return result.join("");
}
```

The array-based approach makes output construction explicit.

**Complexity:**

* Time: `O(n)` under a standard linear traversal and output model.
* Auxiliary space: `O(n)` for the result collection and output.

# 🗁 Nested String Traversal

Nested loops can traverse multiple strings or compare elements across different positions.

### 🖆 Comparing Two Strings

```typescript
function areEqual(
  first: string,
  second: string
): boolean {
  if (first.length !== second.length) {
    return false;
  }

  for (let index = 0; index < first.length; index++) {
    if (first[index] !== second[index]) {
      return false;
    }
  }

  return true;
}

console.log(areEqual("hello", "hello"));
// true
```

This implementation compares UTF-16 code units and is suitable for exact sequence equality.

For JavaScript strings, direct strict equality (`first === second`) already performs this comparison, so the loop is mainly useful for learning traversal patterns.

### 🖆 Comparing Every Pair of Characters

```typescript
function printCharacterPairs(text: string): void {
  for (let first = 0; first < text.length; first++) {
    for (let second = first + 1; second < text.length; second++) {
      console.log(text[first], text[second]);
    }
  }
}

printCharacterPairs("ABC");
```

Output:

```text
A B
A C
B C
```

The number of pairs is:

\[
\frac{n(n-1)}{2}
\]

**Complexity:**

* Time: `O(n²)`.
* Auxiliary space: `O(1)` excluding output.

Nested traversal can become expensive as input size increases.

# 🗁 String Traversal With Recursion

String traversal can also be implemented recursively.

Each recursive call processes one position and advances toward the base case.

### 🖆 Forward Recursive Traversal

```typescript
function traverseRecursively(
  text: string,
  index: number = 0
): void {
  if (index >= text.length) {
    return;
  }

  console.log(text[index]);

  traverseRecursively(text, index + 1);
}

traverseRecursively("HELLO");
```

### 🖆 Backward Recursive Traversal

```typescript
function traverseBackwardRecursively(
  text: string,
  index: number = text.length - 1
): void {
  if (index < 0) {
    return;
  }

  console.log(text[index]);

  traverseBackwardRecursively(text, index - 1);
}

traverseBackwardRecursively("HELLO");
```

These examples process UTF-16 code units.

**Complexity:**

| Measurement | Complexity |
|---|---:|
| Time | `O(n)` |
| Call-stack space | `O(n)` |

Recursive traversal can be elegant, but large strings may exceed the runtime's call-stack limit. Iterative traversal is generally safer for large inputs.

# 🗁 Traversal Complexity Analysis

Let `n` represent the number of elements in the chosen traversal representation.

### 🖆 Complexity Comparison

| Traversal Technique | Time | Auxiliary Space |
|---|---:|---:|
| Traditional `for` | `O(n)` | `O(1)` |
| `while` | `O(n)` | `O(1)` |
| `for...of` | `O(n)` | `O(1)` |
| `Array.from()` then traversal | `O(n)` | `O(n)` |
| Spread then traversal | `O(n)` | `O(n)` |
| Two pointers | `O(n)` | `O(1)` |
| Recursive traversal | `O(n)` | `O(n)` call stack |
| Grapheme segmentation | Depends on segmentation work; generally linear in input size | Depends on retained segments |

The complexity of a traversal should specify its representation:

* UTF-16 code units.
* Unicode code points.
* Grapheme clusters.

For Unicode processing, the cost of converting or segmenting the input must also be considered.

# 🗁 Common Mistakes

### 🖆 Incorrect Loop Boundary

Incorrect:

```typescript
for (let index = 0; index <= text.length; index++) {
  console.log(text[index]);
}
```

The final iteration accesses an invalid index.

Correct:

```typescript
for (let index = 0; index < text.length; index++) {
  console.log(text[index]);
}
```

### 🖆 Incorrect Reverse Initialization

Incorrect:

```typescript
let index = text.length;
```

The final valid UTF-16 index is `text.length - 1`.

Correct:

```typescript
let index = text.length - 1;
```

### 🖆 Mixing Code-Unit and Code-Point Indexes

A `for...of` loop iterates over code points, but a manually maintained index may represent UTF-16 offsets.

Be explicit about which index representation an algorithm uses.

### 🖆 Assuming One Code Point Equals One Visible Character

A code point can be part of a multi-code-point grapheme cluster.

Use `Intl.Segmenter` when user-perceived characters matter.

### 🖆 Forgetting to Advance the Pointer

A `while` loop must update its index or another condition variable.

Otherwise, it may run indefinitely.

# 🗁 Practical Exercises

### 🖆 Exercise: Count Vowels

Write a function that counts English vowels in a string.

Assume ASCII letters and case-insensitive matching.

Expected example:

```typescript
countVowels("Programming");
// 3
```

### 🖆 Exercise: Count Digits

Write a function that counts ASCII digits between `0` and `9`.

Expected example:

```typescript
countDigits("user123");
// 3
```

### 🖆 Exercise: Find the Last Occurrence

Write a function that returns the last index of a target character.

Expected example:

```typescript
findLastOccurrence("banana", "a");
// 5
```

### 🖆 Exercise: Check for a Repeated Character

Write a function that determines whether a string contains at least one repeated code point.

Expected examples:

```typescript
hasRepeatedCharacter("hello");
// true

hasRepeatedCharacter("world");
// false
```

### 🖆 Exercise: Reverse Traversal Output

Write a function that returns the characters of a string in reverse code-point order.

Expected example:

```typescript
reverseTraversal("A😀B");
// "B😀A"
```

# 🗁 Key Takeaways

* String traversal means visiting string elements in a defined order.
* Forward and backward traversal are fundamental patterns.
* Traditional indexed loops operate on UTF-16 code units.
* `for...of` iterates over Unicode code points.
* `Intl.Segmenter` supports grapheme-aware traversal.
* Two pointers allow efficient processing from opposite ends.
* Recursive traversal uses additional call-stack space.
* Traversal complexity depends on the chosen representation and any intermediate allocations.
* Correct boundary handling is essential for reliable string algorithms.
