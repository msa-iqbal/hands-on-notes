# Strings

Strings are fundamental data structures used to represent and manipulate textual information. They are essential in application development, data processing, search engines, compilers, authentication systems, networking, and many other areas of software engineering.

String algorithms focus on processing sequences of characters efficiently. Common operations include searching, comparison, transformation, pattern matching, frequency analysis, and substring extraction.

In TypeScript, strings are immutable sequences of UTF-16 code units. Understanding this representation is important when working with indexes, Unicode characters, and string manipulation algorithms.

### 🖆 Learning Objectives

By the end of this section, you should be able to:

* Understand string fundamentals and internal representation.
* Traverse and manipulate strings using TypeScript.
* Compare strings and analyze their contents.
* Implement common string-searching algorithms.
* Solve palindrome and anagram problems.
* Recognize common string algorithm patterns.
* Understand the differences between characters, code points, and UTF-16 code units.
* Analyze the time and space complexity of string operations.

# 🗁 String Fundamentals

A string is an ordered sequence of textual units.

Example:

```typescript
const language = "TypeScript";
```

Conceptually, the string contains these characters:

```text
T  y  p  e  S  c  r  i  p  t
0  1  2  3  4  5  6  7  8  9
```

Each position can be accessed using an index.

### 🖆 String Characteristics

Important properties of strings include:

* **Ordered:** Characters or code units have a defined sequence.
* **Indexed:** Elements can be accessed using positions.
* **Immutable:** JavaScript and TypeScript strings cannot be modified in place.
* **Length-aware:** Strings expose a `length` property.
* **Comparable:** Strings can be compared using equality and ordering operations.
* **Iterable:** Strings support iteration over Unicode code points.

### 🖆 String Immutability

In TypeScript, strings are immutable.

This means that an operation cannot directly modify an existing string.

```typescript
let message = "Hello";

message[0] = "Y";

console.log(message);
// Hello
```

The indexed assignment does not change the original string.

To produce a modified string, create a new one:

```typescript
let message = "Hello";

message = "Y" + message.slice(1);

console.log(message);
// Yello
```

String immutability has implications for performance because repeated concatenation or slicing may create additional string values.

# 🗁 String Representation

Understanding how strings are represented internally helps prevent indexing and Unicode-related errors.

### 🖆 UTF-16 Code Units

JavaScript strings are represented as sequences of UTF-16 code units.

A code unit is a 16-bit value.

The `length` property counts UTF-16 code units, not necessarily the number of user-perceived characters.

```typescript
const text = "Hello";

console.log(text.length);
// 5
```

For ordinary English text, the length often matches the number of characters.

However, some Unicode symbols require two UTF-16 code units.

```typescript
const symbol = "😀";

console.log(symbol.length);
// 2
```

### 🖆 Unicode Code Points

A Unicode code point represents a character value in the Unicode standard.

JavaScript provides several ways to iterate over code points.

```typescript
const text = "A😀B";

console.log([...text]);
// ["A", "😀", "B"]

console.log([...text].length);
// 3
```

The spread operator iterates over Unicode code points rather than individual UTF-16 code units.

### 🖆 Grapheme Clusters

A user-perceived character can consist of multiple Unicode code points.

For example, an accented character may be represented as:

* A single precomposed code point.
* A base character followed by a combining mark.

Emoji sequences can also contain multiple code points joined together.

Therefore:

| Representation | Meaning |
|---|---|
| UTF-16 code unit | A 16-bit unit used by JavaScript strings |
| Unicode code point | A Unicode scalar value |
| Grapheme cluster | A user-perceived character |

For grapheme-aware segmentation, JavaScript provides `Intl.Segmenter`.

```typescript
const text = "Hello 👨‍👩‍👧‍👦";

const segmenter = new Intl.Segmenter(
  "en",
  { granularity: "grapheme" }
);

const graphemes = [
  ...segmenter.segment(text)
].map(segment => segment.segment);

console.log(graphemes);
```

This distinction matters when implementing string algorithms involving arbitrary international text.

# 🗁 String Operations

TypeScript inherits JavaScript's built-in string operations.

### 🖆 Accessing Characters

```typescript
const language = "TypeScript";

console.log(language[0]);
// T

console.log(language[4]);
// S

console.log(language.charAt(1));
// y
```

Index-based access works with UTF-16 code units.

### 🖆 Finding String Length

```typescript
const text = "Programming";

console.log(text.length);
// 11
```

Remember that `.length` measures UTF-16 code units.

### 🖆 Concatenation

Concatenation combines multiple strings.

```typescript
const firstName = "John";
const lastName = "Doe";

const fullName = firstName + " " + lastName;

console.log(fullName);
// John Doe
```

Template literals provide another approach:

```typescript
const language = "TypeScript";
const version = 5;

const message = `${language} version ${version}`;

console.log(message);
// TypeScript version 5
```

### 🖆 Substring Extraction

The `slice()` method extracts a portion of a string.

```typescript
const text = "Programming";

console.log(text.slice(0, 7));
// Program

console.log(text.slice(3, 7));
// gram

console.log(text.slice(-3));
// ing
```

The ending index is exclusive.

### 🖆 Searching Within a String

```typescript
const text = "Learn TypeScript programming";

console.log(text.indexOf("TypeScript"));
// 6

console.log(text.includes("programming"));
// true

console.log(text.startsWith("Learn"));
// true

console.log(text.endsWith("programming"));
// true
```

### 🖆 Changing Letter Case

```typescript
const text = "TypeScript";

console.log(text.toUpperCase());
// TYPESCRIPT

console.log(text.toLowerCase());
// typescript
```

For language-sensitive comparisons, consider locale-aware methods such as `toLocaleLowerCase()`.

### 🖆 Splitting and Joining

```typescript
const sentence = "Learn algorithms with TypeScript";

const words = sentence.split(" ");

console.log(words);
// ["Learn", "algorithms", "with", "TypeScript"]

const result = words.join("-");

console.log(result);
// Learn-algorithms-with-TypeScript
```

# 🗁 String Algorithm Patterns

Many string problems can be solved using patterns already introduced in array algorithms.

### 🖆 Common Patterns

| Pattern | Application |
|---|---|
| Traversal | Inspecting characters |
| Two pointers | Palindrome checking and reversal |
| Sliding window | Substring problems |
| Frequency map | Anagram and character-count problems |
| Hashing | Efficient comparisons and lookup |
| Pattern matching | Searching for substrings |
| Dynamic programming | Longest common subsequence and edit distance |
| Trie | Prefix searching and dictionary operations |

### 🖆 String Algorithm Workflow

```mermaid
flowchart TD
    A["Understand String Problem"] --> B["Identify Character Model"]
    B --> C["Determine Required Operations"]
    C --> D["Select Algorithm Pattern"]
    D --> E["Implement in TypeScript"]
    E --> F["Test ASCII and Unicode Cases"]
    F --> G["Analyze Time and Space Complexity"]
```

# 🗁 String Complexity Considerations

String algorithms require careful complexity analysis because many operations create new strings or process multiple code units.

### 🖆 Common Operation Costs

| Operation | Typical Complexity |
|---|---:|
| Read `.length` | `O(1)` |
| Access by index | `O(1)` |
| Compare strings | `O(n)` worst case |
| Search for substring | Depends on algorithm and runtime |
| Slice a substring | `O(k)` in typical cost models |
| Concatenate strings | Depends on implementation and string size |
| Iterate through string | `O(n)` |
| Convert case | `O(n)` or more depending on Unicode processing |
| Split into parts | `O(n)` plus output allocation |

Here, `n` represents the number of relevant string units being processed, and `k` represents the extracted substring length.

Actual runtime behavior can depend on the JavaScript engine and string representation.

### 🖆 String Immutability and Memory

Consider repeated concatenation:

```typescript
function reverseStringSlow(
  input: string
): string {
  let result = "";

  for (let i = input.length - 1; i >= 0; i--) {
    result += input[i];
  }

  return result;
}
```

Repeatedly creating intermediate strings can make this approach inefficient.

An alternative uses an array of characters:

```typescript
function reverseString(
  input: string
): string {
  const characters = [...input];

  characters.reverse();

  return characters.join("");
}

console.log(reverseString("hello"));
// olleh
```

This version reverses Unicode code points rather than UTF-16 code units, but it does not preserve multi-code-point grapheme clusters as indivisible units.

# 🗁 Practical Applications of String Algorithms

String algorithms are widely used in software systems.

### 🖆 Search and Text Processing

* Searching documents.
* Finding keywords.
* Implementing autocomplete.
* Filtering application content.
* Processing logs.

### 🖆 Data Validation

* Checking input formats.
* Validating identifiers.
* Parsing structured text.
* Detecting malformed input.

### 🖆 Security

* Comparing authentication tokens.
* Processing encoded data.
* Detecting suspicious patterns.
* Normalizing user input.

### 🖆 Developer Tools

* Compiler tokenization.
* Syntax highlighting.
* Code formatting.
* Static analysis.
* Search and replace operations.

# 🗁 Recommended Learning Order

Follow this sequence to build string algorithm skills progressively.

```mermaid
flowchart TD
    A["String Fundamentals"] --> B["String Traversal"]
    B --> C["String Manipulation"]
    C --> D["String Search"]
    D --> E["Palindrome"]
    E --> F["Anagrams"]
    F --> G["String Patterns"]
    G --> H["String Problems"]
```

### 🖆 Section Contents

| File | Topic |
|---|---|
| `01-string-fundamentals.md` | String representation and basic concepts |
| `02-string-traversal.md` | Iterating through strings |
| `03-string-manipulation.md` | Transforming and modifying string values |
| `04-string-search.md` | Searching for characters and substrings |
| `05-palindrome.md` | Palindrome detection and related algorithms |
| `06-anagrams.md` | Character frequency and anagram problems |
| `07-string-patterns.md` | Common string problem-solving patterns |
| `08-string-problems.md` | Practical string algorithm problems |

# 🗁 Key Takeaways

* Strings are immutable sequences of UTF-16 code units in JavaScript and TypeScript.
* The `length` property counts code units, not necessarily user-perceived characters.
* Unicode code points and grapheme clusters require different handling.
* String algorithms frequently use traversal, two pointers, sliding windows, hashing, and frequency maps.
* Immutability means transformations produce new string values rather than changing existing ones.
* Complexity analysis should account for string length and additional allocations.
* Understanding string representation is essential for implementing reliable text-processing algorithms.
