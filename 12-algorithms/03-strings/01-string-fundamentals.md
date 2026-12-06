# String Fundamentals

Strings are sequences of textual data used to represent names, messages, identifiers, source code, URLs, and many other forms of information.

In algorithm design, strings are treated as ordered sequences whose elements can be inspected, compared, searched, and transformed.

Although string operations often look simple, their implementation can involve important details such as immutability, character encoding, Unicode representation, indexing, and memory allocation.

This document covers the fundamental concepts required to understand and implement string algorithms in TypeScript.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Define strings and understand their characteristics.
* Understand string immutability in TypeScript.
* Distinguish characters, UTF-16 code units, Unicode code points, and grapheme clusters.
* Access and inspect string contents.
* Understand string equality and comparison.
* Work with string literals and template literals.
* Analyze common string operations.
* Recognize common string-related edge cases.

# 🗁 What Is a String?

A string is an ordered sequence of textual units.

Example:

```typescript
const language: string = "TypeScript";
```

Conceptually:

```text
String:  T  y  p  e  S  c  r  i  p  t
Index:   0  1  2  3  4  5  6  7  8  9
```

Each position identifies a unit in the string's underlying representation.

Strings are commonly used for:

* User input.
* Names and descriptions.
* Application messages.
* File paths.
* URLs.
* Database queries.
* Programming language source code.
* JSON and other structured data.

### 🖆 String Characteristics

Important string characteristics include:

| Characteristic | Description |
|---|---|
| Ordered | Elements have a defined sequence |
| Indexed | Positions can be accessed using indexes |
| Immutable | Existing string values cannot be modified in place |
| Iterable | Strings support iteration |
| Comparable | Strings can be compared |
| Length-aware | Strings expose a `length` property |
| Unicode-capable | Strings can represent Unicode text |

# 🗁 String Immutability

String immutability means that an existing string value cannot be modified after creation.

In TypeScript, strings inherit JavaScript's immutable string behavior.

### 🖆 Understanding Immutability

Consider:

```typescript
let message = "Hello";

message[0] = "Y";

console.log(message);
// Hello
```

The assignment does not change the original string.

To produce a modified value, create a new string:

```typescript
let message = "Hello";

message = "Y" + message.slice(1);

console.log(message);
// Yello
```

The original string value remains unchanged. The variable is reassigned to another string.

### 🖆 Immutability With Concatenation

```typescript
const first = "Hello";
const second = "World";

const combined = first + " " + second;

console.log(combined);
// Hello World
```

The operation produces a new string value rather than modifying either input.

### 🖆 Immutability With Replacement

```typescript
const message = "Hello World";

const updated = message.replace(
  "World",
  "TypeScript"
);

console.log(updated);
// Hello TypeScript

console.log(message);
// Hello World
```

The original string remains unchanged.

### 🖆 Why Immutability Matters

String immutability affects:

* Memory allocation.
* String concatenation.
* Repeated transformations.
* Algorithm implementation.
* Performance optimization.

For example, repeatedly creating larger strings can be inefficient:

```typescript
function buildStringSlow(
  characters: string[]
): string {
  let result = "";

  for (const character of characters) {
    result += character;
  }

  return result;
}
```

An alternative is to collect pieces and join them:

```typescript
function buildString(
  characters: string[]
): string {
  return characters.join("");
}
```

The second approach is often easier to reason about when constructing strings from many pieces. Actual performance depends on the JavaScript runtime and workload.

# 🗁 String Representation

JavaScript strings use UTF-16 code units.

Understanding this representation is essential because the number of UTF-16 code units is not always equal to the number of visible characters.

### 🖆 UTF-16 Code Units

UTF-16 represents Unicode text using 16-bit code units.

A Unicode character may use:

* One UTF-16 code unit.
* Two UTF-16 code units, using a surrogate pair.

Example:

```typescript
const text = "Hello";

console.log(text.length);
// 5
```

Each character in this example uses one UTF-16 code unit.

However:

```typescript
const emoji = "😀";

console.log(emoji.length);
// 2
```

The emoji uses two UTF-16 code units.

Therefore, `.length` counts UTF-16 code units rather than user-perceived characters.

### 🖆 Unicode Code Points

A Unicode code point represents a character value in the Unicode standard.

JavaScript provides string iteration that handles surrogate pairs as individual code points.

```typescript
const text = "A😀B";

console.log([...text]);
// ["A", "😀", "B"]

console.log([...text].length);
// 3
```

Compare the results:

```typescript
const text = "A😀B";

console.log(text.length);
// 4 UTF-16 code units

console.log([...text].length);
// 3 Unicode code points
```

### 🖆 Grapheme Clusters

A grapheme cluster represents a user-perceived character.

Some visible characters consist of multiple Unicode code points.

Examples include:

* Letters followed by combining accents.
* Emoji sequences containing skin-tone modifiers.
* Family emoji joined using zero-width joiners.
* Flags represented by regional indicator code points.

For example:

```typescript
const family = "👨‍👩‍👧‍👦";

console.log(family.length);
// Multiple UTF-16 code units

console.log([...family].length);
// Multiple Unicode code points
```

Although the string appears as one visible family emoji, it contains multiple code points.

Use `Intl.Segmenter` when an algorithm needs to process user-perceived characters.

```typescript
const text = "Hello 👨‍👩‍👧‍👦";

const segmenter = new Intl.Segmenter(
  "en",
  { granularity: "grapheme" }
);

const characters = [
  ...segmenter.segment(text)
].map(item => item.segment);

console.log(characters);
```

### 🖆 Character Representation Comparison

| Representation | Description |
|---|---|
| UTF-16 code unit | A 16-bit unit in JavaScript string representation |
| Unicode code point | A Unicode character value |
| Grapheme cluster | A user-perceived character |

These representations are not interchangeable.

# 🗁 String Indexing

String indexing allows access to individual UTF-16 code units.

The first index is `0`.

### 🖆 Accessing Characters With Bracket Notation

```typescript
const language = "TypeScript";

console.log(language[0]);
// T

console.log(language[4]);
// S

console.log(language[9]);
// t
```

An invalid index returns `undefined`.

```typescript
const text = "Hello";

console.log(text[10]);
// undefined
```

### 🖆 Using charAt()

The `charAt()` method returns the UTF-16 code unit at the specified index as a string.

```typescript
const language = "TypeScript";

console.log(language.charAt(0));
// T

console.log(language.charAt(4));
// S

console.log(language.charAt(20));
// ""
```

Unlike bracket notation, `charAt()` returns an empty string for an invalid index.

### 🖆 Using charCodeAt()

The `charCodeAt()` method returns the numeric value of the UTF-16 code unit at an index.

```typescript
const character = "A";

console.log(character.charCodeAt(0));
// 65
```

For a supplementary Unicode character, it returns one surrogate code unit rather than the complete code point.

### 🖆 Using codePointAt()

The `codePointAt()` method returns the Unicode code point beginning at the specified UTF-16 index.

```typescript
const emoji = "😀";

console.log(emoji.codePointAt(0));
// 128512
```

It is important to distinguish this from `charCodeAt()` when working with supplementary characters.

# 🗁 String Length

The `length` property returns the number of UTF-16 code units.

### 🖆 Basic Length Calculation

```typescript
const language = "TypeScript";

console.log(language.length);
// 10
```

### 🖆 Empty String Length

```typescript
const empty = "";

console.log(empty.length);
// 0
```

### 🖆 Length and Unicode

```typescript
const text = "A😀B";

console.log(text.length);
// 4

console.log([...text].length);
// 3
```

If a problem specifies ASCII characters or lowercase English letters, `.length` and the number of characters will generally match.

If arbitrary Unicode text is allowed, identify which representation the problem expects.

# 🗁 String Literals

String literals are values written directly in source code.

JavaScript and TypeScript support three primary string literal forms.

### 🖆 Single-Quoted Strings

```typescript
const first = 'Hello World';
```

### 🖆 Double-Quoted Strings

```typescript
const second = "Hello World";
```

Single and double quotes have the same basic behavior.

Choose a style and maintain consistency.

### 🖆 Template Literals

Template literals use backticks.

They support interpolation and multiline strings.

```typescript
const language = "TypeScript";
const version = 5;

const message = `${language} version ${version}`;

console.log(message);
// TypeScript version 5
```

Multiline example:

```typescript
const documentation = `
String Fundamentals
String Traversal
String Manipulation
`;

console.log(documentation);
```

### 🖆 Escape Sequences

Escape sequences represent special characters inside strings.

| Escape Sequence | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Horizontal tab |
| `\r` | Carriage return |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |
| `\`` | Backtick |
| `\uXXXX` | Unicode code unit escape |
| `\u{...}` | Unicode code point escape |

Example:

```typescript
const message = "Hello\nWorld";

console.log(message);
```

Output:

```text
Hello
World
```

# 🗁 String Comparison

String comparison is used to determine whether two strings contain equivalent sequences or which string comes first according to a comparison rule.

### 🖆 Equality Comparison

The strict equality operator checks whether two string values contain the same sequence of UTF-16 code units.

```typescript
const first = "hello";
const second = "hello";
const third = "Hello";

console.log(first === second);
// true

console.log(first === third);
// false
```

String comparison is case-sensitive.

### 🖆 Lexicographical Comparison

Strings can be compared using relational operators.

```typescript
console.log("apple" < "banana");
// true

console.log("cat" > "apple");
// true
```

JavaScript relational string comparison uses lexicographical comparison of UTF-16 code units.

This is not necessarily the same as dictionary ordering in every language or locale.

### 🖆 Locale-Aware Comparison

For human-language sorting and comparison, use `localeCompare()`.

```typescript
const words = [
  "banana",
  "Apple",
  "cherry"
];

words.sort((a, b) => a.localeCompare(b));

console.log(words);
```

Locale-aware comparison can account for language-specific sorting rules.

### 🖆 Case-Insensitive Comparison

One simple approach is to normalize case before comparing.

```typescript
function equalsIgnoreCase(
  first: string,
  second: string
): boolean {
  return (
    first.toLocaleLowerCase() ===
    second.toLocaleLowerCase()
  );
}

console.log(
  equalsIgnoreCase("TypeScript", "TYPESCRIPT")
);
// true
```

For international text, case conversion and normalization may require locale-specific handling.

# 🗁 String Normalization

Unicode text can represent visually equivalent characters using different sequences of code points.

For example, an accented letter may be represented as either:

* A precomposed character.
* A base character followed by a combining mark.

These strings may look identical but compare differently.

### 🖆 Unicode Normalization

JavaScript provides `normalize()`.

Common normalization forms include:

| Form | Description |
|---|---|
| NFC | Canonical decomposition followed by composition |
| NFD | Canonical decomposition |
| NFKC | Compatibility decomposition followed by composition |
| NFKD | Compatibility decomposition |

Example:

```typescript
const first = "\u00E9";
const second = "e\u0301";

console.log(first === second);
// false

console.log(
  first.normalize("NFC") ===
  second.normalize("NFC")
);
// true
```

Normalization is useful for text comparison, search, and data consistency.

However, normalization should be selected according to the application's requirements because compatibility normalization can change distinctions that may matter in some contexts.

# 🗁 String Conversion

Strings can be created from values using different conversion mechanisms.

### 🖆 String()

The `String()` function converts a value into its string representation.

```typescript
console.log(String(100));
// "100"

console.log(String(true));
// "true"

console.log(String(null));
// "null"
```

### 🖆 toString()

Many values expose a `toString()` method.

```typescript
const number = 250;

console.log(number.toString());
// "250"
```

Unlike `String()`, calling `.toString()` directly on `null` or `undefined` causes an error.

### 🖆 Number to String

```typescript
const price = 99.5;

const text = String(price);

console.log(text);
// "99.5"
```

### 🖆 String to Number

```typescript
const input = "123";

const number = Number(input);

console.log(number);
// 123
```

For input validation, remember that conversion can produce `NaN`:

```typescript
const value = Number("hello");

console.log(Number.isNaN(value));
// true
```

# 🗁 String and Array Relationship

Strings and arrays are both ordered sequences, but they have different behavior.

### 🖆 Converting a String Into an Array

The spread operator creates an array of Unicode code points.

```typescript
const text = "Hello";

const characters = [...text];

console.log(characters);
// ["H", "e", "l", "l", "o"]
```

For arbitrary grapheme-aware processing, use `Intl.Segmenter` instead.

### 🖆 Converting an Array Into a String

The `join()` method combines array elements into a string.

```typescript
const characters = ["H", "e", "l", "l", "o"];

const text = characters.join("");

console.log(text);
// Hello
```

### 🖆 Important Differences

| Feature | String | Array |
|---|---|---|
| Ordered | Yes | Yes |
| Indexed | Yes | Yes |
| Mutable | No | Yes |
| Length | `.length` | `.length` |
| Iteration | Yes | Yes |
| Element assignment | Not supported | Supported |
| Common transformation | `slice()`, `replace()` | `map()`, `filter()`, `splice()` |

# 🗁 Common String Edge Cases

String algorithms should account for input characteristics that can affect correctness.

### 🖆 Empty Strings

```typescript
const text = "";

console.log(text.length);
// 0
```

An empty string may be a valid input and should be handled explicitly when necessary.

### 🖆 Single-Character Strings

```typescript
const text = "A";

console.log(text.length);
// 1
```

Single-character strings often create boundary conditions in palindrome, reversal, and substring algorithms.

### 🖆 Repeated Characters

```typescript
const text = "aaaaaa";
```

Repeated values can affect frequency counting, uniqueness checks, and substring algorithms.

### 🖆 Case Sensitivity

```typescript
console.log("Hello" === "hello");
// false
```

Determine whether a problem expects case-sensitive or case-insensitive processing.

### 🖆 Whitespace

Whitespace includes spaces, tabs, line breaks, and other Unicode whitespace characters.

```typescript
const text = "  Hello World  ";

console.log(text.trim());
// Hello World
```

The `trim()` method removes whitespace from both ends, not from the middle.

### 🖆 Unicode Characters

```typescript
const text = "A😀B";

console.log(text[1]);
// A UTF-16 surrogate code unit

console.log([...text]);
// ["A", "😀", "B"]
```

Do not assume that every visible character occupies exactly one string index.

# 🗁 String Complexity Analysis

Understanding string complexity is essential when designing efficient algorithms.

Let `n` represent the number of UTF-16 code units unless another representation is explicitly specified.

### 🖆 Common String Operation Complexity

| Operation | Typical Complexity |
|---|---:|
| Read `.length` | `O(1)` |
| Access by index | `O(1)` |
| Compare two strings | `O(n)` worst case |
| Iterate through string | `O(n)` |
| Create a substring | `O(k)` typical cost model |
| Convert to uppercase | `O(n)` or more depending on Unicode processing |
| Split a string | `O(n)` plus output allocation |
| Join an array of strings | Depends on total output length |
| Normalize Unicode text | Depends on input length and normalization work |

Here, `k` represents the extracted substring length.

Actual memory allocation and runtime costs can vary between JavaScript engines.

### 🖆 Auxiliary Space Considerations

Consider:

```typescript
function reverse(input: string): string {
  return [...input].reverse().join("");
}
```

This creates an intermediate array and a resulting string.

Its complexity is:

* Time: `O(n)`.
* Auxiliary space: `O(n)` excluding the returned result, with additional storage for the character array.

By contrast, a two-pointer algorithm can compare characters without creating a reversed copy.

# 🗁 Best Practices

### 🖆 Choose the Correct Character Representation

Before writing a string algorithm, determine whether it operates on:

* UTF-16 code units.
* Unicode code points.
* Grapheme clusters.
* A restricted alphabet such as ASCII.

This decision affects indexing, iteration, and complexity.

### 🖆 Avoid Unnecessary String Creation

Repeated transformations may create many intermediate values.

Use arrays and `join()` when constructing output from numerous pieces, and measure performance when optimization matters.

### 🖆 Handle Empty Inputs

Define the expected behavior for empty strings and invalid indexes.

### 🖆 Use Appropriate Comparison Rules

Use direct equality for exact sequence comparison, and normalization or locale-aware operations when the application requires them.

### 🖆 Keep String Algorithms Explicit

Prefer clear variable names such as:

```typescript
const leftIndex = 0;
const rightIndex = text.length - 1;
```

Explicit boundaries make string algorithms easier to understand and debug.

# 🗁 Key Takeaways

* A string is an immutable ordered sequence of UTF-16 code units in JavaScript and TypeScript.
* The `.length` property counts UTF-16 code units, not necessarily visible characters.
* Unicode code points and grapheme clusters require different processing strategies.
* String indexing, iteration, comparison, and normalization have distinct semantics.
* String operations may allocate new values because strings are immutable.
* Algorithm complexity should account for the size of the string and any intermediate data structures.
* Understanding string representation is the foundation for implementing reliable string algorithms.
