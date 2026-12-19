# String Manipulation

String manipulation is the process of modifying, transforming, combining, extracting, or rearranging textual data.

It is a fundamental part of programming and is widely used in:

* Input validation.
* Data cleaning and normalization.
* Text formatting.
* Search and filtering.
* URL and query-string processing.
* File and path handling.
* Parsing structured text.
* Preparing data for algorithms.

In TypeScript, strings are immutable. String manipulation methods return new strings rather than modifying the original string.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand string immutability.
* Change string casing.
* Remove unwanted whitespace.
* Extract portions of strings.
* Replace and split string content.
* Concatenate strings.
* Normalize and transform Unicode text.
* Build strings efficiently.
* Analyze manipulation complexity.

# 🗁 String Immutability

JavaScript strings are immutable primitive values.

Once a string has been created, its contents cannot be changed in place.

### 🖆 Understanding Immutability

```typescript
let message: string = "Hello";

message.toUpperCase();

console.log(message);
// Hello
```

The `toUpperCase()` method returns a new string. It does not modify the original value.

To retain the transformed result, assign it:

```typescript
let message: string = "Hello";

message = message.toUpperCase();

console.log(message);
// HELLO
```

### 🖆 String Reassignment

Reassignment changes which string value a variable references. It does not mutate the existing string.

```typescript
let text: string = "Hello";

text = text + " World";

console.log(text);
// Hello World
```

### 🖆 Why Immutability Matters

String immutability provides several benefits:

* Prevents accidental modification of existing string values.
* Makes string values predictable.
* Simplifies reasoning about shared values.
* Encourages explicit transformations.

However, repeated string construction can create allocation overhead. For large transformations, collecting pieces in an array and joining them can be more appropriate.

# 🗁 Changing String Case

Case conversion changes letters between uppercase and lowercase representations.

### 🖆 toUpperCase()

Converts applicable characters to uppercase.

```typescript
function toUpper(text: string): string {
  return text.toUpperCase();
}

console.log(toUpper("hello world"));
// HELLO WORLD
```

### 🖆 toLowerCase()

Converts applicable characters to lowercase.

```typescript
function toLower(text: string): string {
  return text.toLowerCase();
}

console.log(toLower("HELLO WORLD"));
// hello world
```

### 🖆 Locale-Aware Case Conversion

Some languages have case-conversion rules that depend on locale.

Use `toLocaleUpperCase()` and `toLocaleLowerCase()` when locale-sensitive behavior is required.

```typescript
const text = "istanbul";

console.log(text.toLocaleUpperCase("tr"));
// İSTANBUL
```

The Turkish uppercase form of `i` is `İ`, not `I`.

Locale-sensitive conversion is important when processing international text.

# 🗁 Removing Whitespace

Whitespace includes spaces, tabs, line breaks, and other characters classified as whitespace.

### 🖆 trim()

Removes whitespace from both ends of a string.

```typescript
const text = "   Hello World   ";

console.log(text.trim());
// "Hello World"
```

The original string remains unchanged.

### 🖆 trimStart()

Removes whitespace from the beginning.

```typescript
const text = "   Hello World";

console.log(text.trimStart());
// "Hello World"
```

### 🖆 trimEnd()

Removes whitespace from the end.

```typescript
const text = "Hello World   ";

console.log(text.trimEnd());
// "Hello World"
```

### 🖆 Removing All Whitespace

A regular expression can remove whitespace throughout a string.

```typescript
function removeAllWhitespace(text: string): string {
  return text.replace(/\s+/g, "");
}

console.log(removeAllWhitespace("Hello World"));
// HelloWorld
```

The `\s` pattern matches whitespace characters, and `g` applies the replacement globally.

# 🗁 Extracting Substrings

String extraction creates a new string containing a selected portion of the original string.

JavaScript provides `slice()`, `substring()`, and the legacy `substr()` method. Prefer `slice()` for most modern code.

### 🖆 slice()

The `slice()` method extracts a section using a start index and an optional exclusive end index.

```typescript
const text = "Programming";

console.log(text.slice(0, 7));
// Program

console.log(text.slice(3));
// gramming

console.log(text.slice(-3));
// ing
```

Negative indexes count backward from the end.

### 🖆 substring()

The `substring()` method extracts characters between two indexes.

```typescript
const text = "Programming";

console.log(text.substring(0, 7));
// Program

console.log(text.substring(3, 7));
// gram
```

Unlike `slice()`, negative arguments are treated as zero. If the start index is greater than the end index, the arguments are swapped.

### 🖆 slice() vs substring()

| Behavior | `slice()` | `substring()` |
|---|---|---|
| Negative indexes | Counts from the end | Treated as zero |
| Start greater than end | Returns an empty string | Swaps arguments |
| End index | Exclusive | Exclusive |
| Recommended use | General extraction | When its argument behavior is desired |

### 🖆 Extracting the First and Last Characters

```typescript
function getFirstCharacter(text: string): string {
  return text.slice(0, 1);
}

function getLastCharacter(text: string): string {
  return text.slice(-1);
}

console.log(getFirstCharacter("Hello"));
// H

console.log(getLastCharacter("Hello"));
// o
```

These examples use UTF-16 indexes and should not be assumed to extract complete grapheme clusters.

# 🗁 Replacing String Content

Replacement methods create a new string with matching content substituted.

### 🖆 replace()

Replaces the first matching occurrence when using a string search value.

```typescript
const text = "JavaScript is powerful";

const result = text.replace("powerful", "flexible");

console.log(result);
// JavaScript is flexible
```

### 🖆 replace() With a Regular Expression

A global regular expression can replace every matching occurrence.

```typescript
const text = "apple banana apple";

const result = text.replace(/apple/g, "orange");

console.log(result);
// orange banana orange
```

### 🖆 replaceAll()

Replaces all occurrences of a string or regular-expression pattern.

```typescript
const text = "red blue red";

const result = text.replaceAll("red", "green");

console.log(result);
// green blue green
```

For a regular expression passed to `replaceAll()`, the expression must include the global flag.

### 🖆 Replacing Multiple Spaces

```typescript
function normalizeSpaces(text: string): string {
  return text.replace(/\s+/g, " ").trim();
}

console.log(normalizeSpaces("  Hello    World  "));
// Hello World
```

This is useful when cleaning user input or imported text.

# 🗁 Splitting Strings

The `split()` method divides a string into an array of substrings using a separator.

### 🖆 Splitting by Spaces

```typescript
const text = "Learn TypeScript Programming";

const words = text.split(" ");

console.log(words);
// ["Learn", "TypeScript", "Programming"]
```

### 🖆 Splitting by Commas

```typescript
const csvLine = "John,25,Developer";

const values = csvLine.split(",");

console.log(values);
// ["John", "25", "Developer"]
```

### 🖆 Splitting Into UTF-16 Code Units

```typescript
const text = "HELLO";

console.log(text.split(""));
// ["H", "E", "L", "L", "O"]
```

An empty-string separator splits the string into UTF-16 code-unit elements. It can break supplementary Unicode characters into surrogate halves.

For Unicode code points, use:

```typescript
const text = "A😀B";

const characters = [...text];

console.log(characters);
// ["A", "😀", "B"]
```

For grapheme clusters, use `Intl.Segmenter`.

### 🖆 Limiting the Number of Results

The optional second argument limits the number of returned elements.

```typescript
const text = "HTML CSS JavaScript TypeScript";

const languages = text.split(" ", 2);

console.log(languages);
// ["HTML", "CSS"]
```

# 🗁 Joining Strings

The `join()` method combines array elements into a single string.

### 🖆 Basic Joining

```typescript
const words: string[] = [
  "Learn",
  "TypeScript",
  "Programming"
];

const result = words.join(" ");

console.log(result);
// Learn TypeScript Programming
```

### 🖆 Joining With Different Separators

```typescript
const values: string[] = ["HTML", "CSS", "JavaScript"];

console.log(values.join(", "));
// HTML, CSS, JavaScript

console.log(values.join("-"));
// HTML-CSS-JavaScript

console.log(values.join(""));
// HTMLCSSJavaScript
```

### 🖆 Joining With Newlines

```typescript
const lines: string[] = [
  "First line",
  "Second line",
  "Third line"
];

const result = lines.join("\n");

console.log(result);
```

This is useful for generating multiline text.

# 🗁 Concatenating Strings

Concatenation combines multiple strings into one string.

### 🖆 Using the + Operator

```typescript
const firstName = "John";
const lastName = "Doe";

const fullName = firstName + " " + lastName;

console.log(fullName);
// John Doe
```

### 🖆 Using the += Operator

```typescript
let message = "Hello";

message += " ";
message += "World";

console.log(message);
// Hello World
```

### 🖆 Using Template Literals

Template literals use backticks and support embedded expressions.

```typescript
const name = "John";
const age = 25;

const message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

Template literals are particularly useful for readable string construction.

### 🖆 Multiline Template Literals

```typescript
const report = `
Name: John Doe
Role: Developer
Status: Active
`;

console.log(report);
```

Template literals preserve line breaks and whitespace in the source template.

# 🗁 Reversing Strings

Reversing changes the order of string elements.

A common approach is to convert the string into an array, reverse the array, and join the elements.

### 🖆 Reversing ASCII Text

```typescript
function reverseString(text: string): string {
  return text.split("").reverse().join("");
}

console.log(reverseString("HELLO"));
// OLLEH
```

This approach works for basic ASCII text but can break supplementary Unicode characters.

### 🖆 Reversing Unicode Code Points

```typescript
function reverseUnicode(text: string): string {
  return [...text].reverse().join("");
}

console.log(reverseUnicode("A😀B"));
// B😀A
```

This preserves individual code points but does not necessarily preserve grapheme clusters.

### 🖆 Reversing Grapheme Clusters

```typescript
function reverseGraphemes(text: string): string {
  const segmenter = new Intl.Segmenter(
    undefined,
    { granularity: "grapheme" }
  );

  const graphemes = Array.from(
    segmenter.segment(text),
    item => item.segment
  );

  return graphemes.reverse().join("");
}

console.log(reverseGraphemes("A😀B"));
// B😀A
```

This reverses user-perceived grapheme clusters.

**Complexity:**

* Time: `O(n)` for a linear conversion, reversal, and join model.
* Auxiliary space: `O(n)` for the intermediate array and result.

# 🗁 Repeating Strings

The `repeat()` method creates a new string containing multiple repetitions of the original string.

### 🖆 Basic Repetition

```typescript
const text = "Hello ";

console.log(text.repeat(3));
// Hello Hello Hello
```

### 🖆 Generating Separators

```typescript
function createSeparator(length: number): string {
  return "-".repeat(length);
}

console.log(createSeparator(10));
// ----------
```

The repetition count must be a non-negative integer within the supported string-length limits.

# 🗁 Padding Strings

Padding adds characters to the beginning or end of a string until it reaches a specified length.

### 🖆 padStart()

Adds padding to the beginning.

```typescript
const value = "42";

console.log(value.padStart(5, "0"));
// 00042
```

### 🖆 padEnd()

Adds padding to the end.

```typescript
const value = "42";

console.log(value.padEnd(5, "0"));
// 42000
```

### 🖆 Formatting Numeric Values

```typescript
function formatInvoiceNumber(number: number): string {
  return String(number).padStart(6, "0");
}

console.log(formatInvoiceNumber(125));
// 000125
```

Padding operates on UTF-16 code-unit length, not grapheme-cluster count.

# 🗁 Unicode Normalization

Visually identical text can have different underlying Unicode representations.

For example, an accented character may be represented as:

* A single precomposed code point.
* A base character followed by a combining mark.

These representations can produce different results in direct string comparison.

### 🖆 Understanding Normalization

```typescript
const first = "\u00E9";
const second = "e\u0301";

console.log(first === second);
// false
```

The strings may look identical but have different code-point sequences.

### 🖆 normalize()

JavaScript provides `normalize()` for Unicode normalization.

```typescript
const first = "\u00E9";
const second = "e\u0301";

console.log(first.normalize("NFC") === second.normalize("NFC"));
// true
```

Common normalization forms:

| Form | Description |
|---|---|
| NFC | Canonical decomposition followed by composition |
| NFD | Canonical decomposition |
| NFKC | Compatibility decomposition followed by composition |
| NFKD | Compatibility decomposition |

### 🖆 Normalizing Before Comparison

```typescript
function areCanonicallyEquivalent(
  first: string,
  second: string
): boolean {
  return first.normalize("NFC") === second.normalize("NFC");
}

console.log(areCanonicallyEquivalent("é", "e\u0301"));
// true
```

Normalization is useful for text comparison and data consistency.

Compatibility normalization can change distinctions that matter in some applications, so choose the normalization form according to the requirements.

# 🗁 Converting Between Strings and Numbers

String manipulation often involves converting textual input into numeric values and formatting numbers back into strings.

### 🖆 Number to String

```typescript
const value = 125;

const text = String(value);

console.log(text);
// "125"
```

Other common approaches include:

```typescript
const value = 125;

console.log(value.toString());
// "125"

console.log(`${value}`);
// "125"
```

### 🖆 String to Number

```typescript
const text = "125";

const value = Number(text);

console.log(value);
// 125
```

`Number()` converts the complete input according to JavaScript numeric conversion rules.

### 🖆 Parsing Integers

```typescript
const text = "125px";

const value = Number.parseInt(text, 10);

console.log(value);
// 125
```

`parseInt()` reads an integer prefix and stops when it encounters an invalid digit.

For strict input validation, check the entire input rather than relying on prefix parsing.

# 🗁 Building Strings Efficiently

Repeatedly constructing strings can create intermediate values. JavaScript engines may optimize concatenation internally, so performance depends on the engine and workload.

For large transformations, an array of string fragments followed by `join()` is a clear and predictable construction pattern.

### 🖆 Repeated Concatenation

```typescript
function buildText(parts: string[]): string {
  let result = "";

  for (const part of parts) {
    result += part;
  }

  return result;
}
```

### 🖆 Array and join()

```typescript
function buildTextWithArray(parts: string[]): string {
  const result: string[] = [];

  for (const part of parts) {
    result.push(part);
  }

  return result.join("");
}
```

### 🖆 Choosing a Construction Strategy

| Approach | Suitable Use |
|---|---|
| `+` | Combining a small number of strings |
| Template literals | Readable interpolation and formatting |
| `+=` | Simple incremental construction |
| Array and `join()` | Collecting many string fragments |
| `replace()` | Pattern-based transformation |

Do not assume array-based construction is always faster. Benchmark representative workloads when performance is important.

# 🗁 Practical String Manipulation Examples

### 🖆 Capitalizing the First Character

```typescript
function capitalize(text: string): string {
  if (text.length === 0) {
    return text;
  }

  return text[0].toUpperCase() + text.slice(1);
}

console.log(capitalize("hello"));
// Hello
```

This is a basic UTF-16-based implementation. It is not a complete locale-aware capitalization algorithm.

### 🖆 Converting a Sentence to Title Case

```typescript
function toTitleCase(text: string): string {
  return text
    .toLowerCase()
    .split(" ")
    .map(word => {
      if (word.length === 0) {
        return word;
      }

      return word[0].toUpperCase() + word.slice(1);
    })
    .join(" ");
}

console.log(toTitleCase("hello world"));
// Hello World
```

This simple implementation uses spaces as separators and does not implement language-specific title-case rules.

### 🖆 Cleaning User Input

```typescript
function cleanInput(input: string): string {
  return input
    .trim()
    .replace(/\s+/g, " ");
}

console.log(cleanInput("  Hello    World  "));
// Hello World
```

### 🖆 Formatting a Slug

```typescript
function createSlug(text: string): string {
  return text
    .trim()
    .toLowerCase()
    .replace(/\s+/g, "-");
}

console.log(createSlug("String Manipulation Guide"));
// string-manipulation-guide
```

This is a basic ASCII-oriented slug transformation. Production slug generation may also require Unicode normalization, transliteration, punctuation handling, and collision management.

# 🗁 String Manipulation Complexity

Let `n` represent the input length in the relevant string representation.

| Operation | Typical Time Complexity | Additional Space |
|---|---:|---:|
| `toUpperCase()` | `O(n)` | `O(n)` |
| `toLowerCase()` | `O(n)` | `O(n)` |
| `trim()` | `O(n)` | Depends on implementation |
| `slice()` | Depends on length and engine | Depends on implementation |
| `replace()` | Depends on search and replacement | Depends on implementation |
| `split()` | `O(n)` plus output allocation | `O(n)` |
| `join()` | `O(n)` in total output length | `O(n)` for output |
| `repeat()` | Proportional to output length | Proportional to output |
| `normalize()` | Depends on input and normalization work | Depends on implementation |
| Array-based reverse | `O(n)` | `O(n)` |

These are typical algorithmic estimates, not guarantees about a particular JavaScript engine's internal string representation or allocation strategy.

# 🗁 Common Mistakes

### 🖆 Assuming Strings Are Mutable

Incorrect:

```typescript
const text = "hello";

text[0] = "H";
```

Strings cannot be modified by assigning to an indexed position.

Correct:

```typescript
const text = "hello";

const updated = "H" + text.slice(1);

console.log(updated);
// Hello
```

### 🖆 Ignoring Unicode During Reversal

Incorrect for arbitrary Unicode text:

```typescript
const reversed = text.split("").reverse().join("");
```

Use code-point or grapheme-aware reversal according to the application's requirements.

### 🖆 Using replace() When All Matches Are Needed

```typescript
const text = "one one one";

console.log(text.replace("one", "two"));
// two one one
```

Use `replaceAll()` or a global regular expression when every occurrence should be replaced.

### 🖆 Forgetting That split() Creates an Array

```typescript
const words = "hello world".split(" ");

console.log(Array.isArray(words));
// true
```

The returned value is an array, not a string.

### 🖆 Confusing Normalization With Lowercasing

Unicode normalization and case conversion solve different problems.

* Normalization addresses equivalent Unicode representations.
* Case conversion changes character casing.
* Neither operation alone guarantees locale-aware linguistic comparison.

# 🗁 Practical Exercises

### 🖆 Exercise: Reverse a String

Write a function that reverses a string by Unicode code points.

Expected example:

```typescript
reverseString("TypeScript");
// tpircSepyT
```

### 🖆 Exercise: Remove Duplicate Whitespace

Write a function that replaces consecutive whitespace with one ordinary space and removes leading and trailing whitespace.

Expected example:

```typescript
normalizeWhitespace("  Learn   TypeScript  ");
// Learn TypeScript
```

### 🖆 Exercise: Convert to Camel Case

Write a function that converts a space-separated phrase into camelCase.

Expected example:

```typescript
toCamelCase("hello world");
// helloWorld
```

### 🖆 Exercise: Mask a Phone Number

Write a function that hides all but the last four characters of a phone-number string.

Expected example:

```typescript
maskPhoneNumber("01712345678");
// *******5678
```

### 🖆 Exercise: Normalize Text

Write a function that normalizes two strings using NFC before comparing them.

Expected example:

```typescript
areEquivalent("é", "e\u0301");
// true
```

# 🗁 Key Takeaways

* JavaScript strings are immutable.
* String methods return new values rather than modifying existing strings.
* Case conversion, trimming, extraction, replacement, splitting, and joining are core manipulation operations.
* `slice()` is generally the preferred method for substring extraction.
* `replace()` replaces the first matching string occurrence; `replaceAll()` replaces all occurrences.
* `split("")` operates on UTF-16 code units and can break supplementary Unicode characters.
* Unicode code-point and grapheme-aware transformations require appropriate iteration techniques.
* Unicode normalization helps compare canonically equivalent text.
* Array-based construction is useful when assembling many string fragments.
* Complexity should account for output size, intermediate allocations, and Unicode processing requirements.
