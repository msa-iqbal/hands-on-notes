# JavaScript Strings

Strings are primitive values used to represent and manipulate text in JavaScript. They are commonly used for names, messages, URLs, file paths, API responses, user input, and application data.

JavaScript strings are sequences of UTF-16 code units. They are immutable, meaning their contents cannot be changed after creation. String operations return new strings rather than modifying the original value.

# 🗁 Creating Strings

JavaScript supports three ways to create string literals.

**Single quotes**

```javascript
const firstName = 'Muhammad';

console.log(firstName);
```

**Double quotes**

```javascript
const message = "Hello, JavaScript!";

console.log(message);
```

**Template literals**

Template literals use backticks and support interpolation and multiline strings.

```javascript
const name = "Muhammad";
const message = `Hello, ${name}!`;

console.log(message);
```

All three forms create string primitive values.

# 🗁 String Quotes and Escaping

A string can contain quotes by using a different quote style or escaping the quote character.

```javascript
const singleQuoted = "It's a beautiful day.";
const doubleQuoted = 'He said, "Hello!"';

console.log(singleQuoted);
console.log(doubleQuoted);
```

Use the backslash (`\`) to escape special characters.

```javascript
const message = 'It\'s JavaScript.';
const quote = "He said, \"Hello!\"";

console.log(message);
console.log(quote);
```

**Common escape sequences**

| Escape sequence | Description |
|---|---|
| `\'` | Single quote |
| `\"` | Double quote |
| `\\` | Backslash |
| `\n` | New line |
| `\t` | Horizontal tab |
| `\r` | Carriage return |
| `\b` | Backspace |
| `\f` | Form feed |
| `\v` | Vertical tab |
| `\0` | Null character |
| `\uXXXX` | Unicode code unit |
| `\u{...}` | Unicode code point |

Example:

```javascript
const text = "First line\nSecond line";

console.log(text);
```

# 🗁 Template Literals

Template literals provide a convenient way to create strings containing expressions, variables, and multiline content.

They use backticks instead of single or double quotes.

**String interpolation**

```javascript
const name = "Muhammad";
const age = 30;

const message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

**Expression interpolation**

Expressions inside `${}` are evaluated before being inserted into the string.

```javascript
const price = 1500;
const quantity = 3;

const message = `Total: ${price * quantity}`;

console.log(message);
```

**Function calls inside template literals**

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

const message = `Welcome message: ${greet("Muhammad")}`;

console.log(message);
```

**Multiline strings**

```javascript
const message = `
Welcome to JavaScript.
Learn variables, functions, and objects.
Build practical applications.
`;

console.log(message);
```

Template literals preserve line breaks and whitespace contained in the template.

# 🗁 String Length

The `length` property returns the number of UTF-16 code units in a string.

```javascript
const message = "JavaScript";

console.log(message.length); // 10
```

It is a property, not a method. Do not use parentheses.

```javascript
const text = "Hello";

console.log(text.length);
```

**Important Unicode behavior**

For many common characters, `length` corresponds to the number of visible characters. However, some Unicode characters require multiple UTF-16 code units.

```javascript
const text = "😀";

console.log(text.length); // 2
```

For a count of Unicode code points, use the string iterator.

```javascript
const text = "Hello 😀";

console.log([...text].length);
```

Even code-point counting does not always equal the number of user-perceived characters because some visible characters consist of multiple code points.

# 🗁 Accessing String Characters

JavaScript provides several ways to access individual characters.

**Bracket notation**

```javascript
const language = "JavaScript";

console.log(language[0]); // J
console.log(language[4]); // S
console.log(language[9]); // t
```

**charAt()**

```javascript
const language = "JavaScript";

console.log(language.charAt(0));
console.log(language.charAt(4));
```

Unlike bracket notation, `charAt()` returns an empty string when the index is out of range.

```javascript
const text = "Hello";

console.log(text[10]);       // undefined
console.log(text.charAt(10)); // ""
```

**at()**

The `at()` method supports both positive and negative indexes.

```javascript
const language = "JavaScript";

console.log(language.at(0));  // J
console.log(language.at(-1)); // t
console.log(language.at(-2)); // p
```

Negative indexes count backward from the end of the string.

# 🗁 Extracting Parts of a String

JavaScript provides methods for extracting portions of a string.

**slice()**

`slice()` extracts a section of a string and returns a new string.

```javascript
const language = "JavaScript";

console.log(language.slice(0, 4));  // Java
console.log(language.slice(4, 10)); // Script
```

The ending index is excluded.

Negative indexes count backward from the end.

```javascript
const text = "JavaScript";

console.log(text.slice(-6));    // Script
console.log(text.slice(0, -6)); // Java
console.log(text.slice(-6, -3)); // Scr
```

**substring()**

`substring()` extracts characters between two indexes.

```javascript
const text = "JavaScript";

console.log(text.substring(0, 4)); // Java
console.log(text.substring(4, 10)); // Script
```

Important differences from `slice()`:

* Negative arguments are treated as `0`.
* If the first argument is greater than the second, the arguments are swapped.
* The ending index is excluded.

```javascript
const text = "JavaScript";

console.log(text.substring(4, 0)); // Java
console.log(text.substring(-4, 4)); // Java
```

**substr()**

`substr()` extracts a specified number of characters starting from an index.

```javascript
const text = "JavaScript";

console.log(text.substr(0, 4)); // Java
console.log(text.substr(4, 6)); // Script
```

`substr()` is deprecated. Prefer `slice()` for new code.

# 🗁 Searching Within Strings

JavaScript provides several methods for searching string content.

**indexOf()**

Returns the first index of a specified substring, or `-1` if it is not found.

```javascript
const text = "JavaScript is powerful";

console.log(text.indexOf("JavaScript")); // 0
console.log(text.indexOf("powerful"));   // 15
console.log(text.indexOf("Python"));     // -1
```

**lastIndexOf()**

Returns the last occurrence of a substring.

```javascript
const text = "JavaScript is JavaScript";

console.log(text.lastIndexOf("JavaScript"));
```

**includes()**

Checks whether a string contains another string.

```javascript
const message = "Welcome to JavaScript";

console.log(message.includes("JavaScript")); // true
console.log(message.includes("Python"));     // false
```

The `includes()` method is case-sensitive.

```javascript
const text = "JavaScript";

console.log(text.includes("java")); // false
console.log(text.includes("Java")); // true
```

**startsWith()**

Checks whether a string begins with a specified substring.

```javascript
const url = "https://example.com";

console.log(url.startsWith("https")); // true
console.log(url.startsWith("http"));  // true
```

**endsWith()**

Checks whether a string ends with a specified substring.

```javascript
const filename = "document.pdf";

console.log(filename.endsWith(".pdf")); // true
console.log(filename.endsWith(".txt")); // false
```

**Using a search position**

Some search methods accept an optional position argument.

```javascript
const text = "JavaScript JavaScript";

console.log(text.indexOf("JavaScript", 1));
console.log(text.includes("JavaScript", 11));
console.log(text.startsWith("Script", 4));
console.log(text.endsWith("Java", 10));
```

# 🗁 Changing Letter Case

Use `toUpperCase()` and `toLowerCase()` to change letter casing.

**toUpperCase()**

```javascript
const text = "JavaScript";

console.log(text.toUpperCase()); // JAVASCRIPT
```

**toLowerCase()**

```javascript
const text = "JAVASCRIPT";

console.log(text.toLowerCase()); // javascript
```

These methods return new strings and do not modify the original value.

```javascript
const text = "JavaScript";

const upper = text.toUpperCase();

console.log(text);  // JavaScript
console.log(upper); // JAVASCRIPT
```

# 🗁 Removing Whitespace

Use `trim()`, `trimStart()`, and `trimEnd()` to remove whitespace.

**trim()**

Removes whitespace from both ends of a string.

```javascript
const username = "   Muhammad   ";

console.log(username.trim()); // Muhammad
```

**trimStart()**

Removes whitespace from the beginning.

```javascript
const text = "   JavaScript   ";

console.log(text.trimStart());
```

**trimEnd()**

Removes whitespace from the end.

```javascript
const text = "   JavaScript   ";

console.log(text.trimEnd());
```

These methods do not remove whitespace between words.

```javascript
const text = "  Hello World  ";

console.log(text.trim()); // Hello World
```

# 🗁 Replacing String Content

Use `replace()` and `replaceAll()` to replace text.

**replace()**

Replaces the first matching occurrence when the search value is a string.

```javascript
const text = "I like JavaScript. JavaScript is powerful.";

const result = text.replace("JavaScript", "TypeScript");

console.log(result);
```

**replaceAll()**

Replaces all matching occurrences.

```javascript
const text = "JavaScript is great. JavaScript is popular.";

const result = text.replaceAll("JavaScript", "TypeScript");

console.log(result);
```

**Using a regular expression**

A regular expression with the global flag can replace all matches.

```javascript
const text = "apple, banana, apple";

const result = text.replace(/apple/g, "orange");

console.log(result);
```

**Using a replacement function**

The replacement argument can be a function that calculates the replacement value.

```javascript
const text = "price: 100, price: 200";

const result = text.replace(/\d+/g, (value) => {
  return Number(value) * 2;
});

console.log(result);
```

# 🗁 Splitting Strings

The `split()` method divides a string into an array of substrings.

**Split by spaces**

```javascript
const text = "JavaScript is powerful";

const words = text.split(" ");

console.log(words);
```

**Split by commas**

```javascript
const text = "apple,banana,orange";

const fruits = text.split(",");

console.log(fruits);
```

**Split into individual UTF-16 code units**

```javascript
const text = "Hello";

console.log(text.split(""));
```

For Unicode code-point iteration, use the spread syntax instead.

```javascript
const text = "Hello 😀";

const characters = [...text];

console.log(characters);
```

**Using a limit**

The optional limit controls the maximum number of array elements returned.

```javascript
const text = "HTML CSS JavaScript TypeScript";

const languages = text.split(" ", 2);

console.log(languages);
```

# 🗁 Joining and Concatenating Strings

**concat()**

The `concat()` method combines strings.

```javascript
const firstName = "Muhammad";
const lastName = "Iqbal";

const fullName = firstName.concat(" ", lastName);

console.log(fullName);
```

**Using the plus operator**

```javascript
const firstName = "Muhammad";
const lastName = "Iqbal";

const fullName = firstName + " " + lastName;

console.log(fullName);
```

**Using template literals**

Template literals are often more readable when combining variables and text.

```javascript
const firstName = "Muhammad";
const lastName = "Iqbal";

const fullName = `${firstName} ${lastName}`;

console.log(fullName);
```

**Joining array values**

Use `join()` to combine array elements into a string.

```javascript
const skills = ["JavaScript", "TypeScript", "Node.js"];

const result = skills.join(", ");

console.log(result);
```

# 🗁 Repeating Strings

The `repeat()` method returns a new string containing the original string repeated a specified number of times.

```javascript
const text = "Hello ";

console.log(text.repeat(3));
```

It accepts a non-negative count. Invalid negative counts and infinite values throw a `RangeError`.

```javascript
const separator = "-".repeat(20);

console.log(separator);
```

# 🗁 Padding Strings

Padding methods add characters to the beginning or end of a string until it reaches a specified length.

**padStart()**

```javascript
const number = "7";

console.log(number.padStart(3, "0")); // 007
```

**padEnd()**

```javascript
const code = "JS";

console.log(code.padEnd(5, "*")); // JS***
```

Padding is useful for formatting identifiers, codes, and display values.

```javascript
const invoiceNumber = "125";

const formattedInvoice = invoiceNumber.padStart(8, "0");

console.log(formattedInvoice); // 00000125
```

If the original string is already at least as long as the requested target length, no padding is added.

# 🗁 Comparing Strings

JavaScript supports comparison operators for strings.

```javascript
console.log("apple" === "apple"); // true
console.log("apple" === "Apple"); // false

console.log("apple" < "banana");  // true
console.log("banana" > "apple");  // true
```

String comparisons using relational operators follow lexicographical ordering based on UTF-16 code units.

They are case-sensitive and do not necessarily follow human language sorting rules.

**localeCompare()**

Use `localeCompare()` for language-sensitive string comparison.

```javascript
const result = "apple".localeCompare("banana");

console.log(result);
```

The result is:

* A negative number when the reference string sorts before the compared string.
* Zero when the strings are equivalent under the comparison settings.
* A positive number when the reference string sorts after the compared string.

**Case-insensitive comparison**

```javascript
const first = "JavaScript";
const second = "javascript";

const result = first.localeCompare(second, undefined, {
  sensitivity: "base"
});

console.log(result); // 0
```

**Sorting strings**

```javascript
const names = ["Rahim", "Karim", "Abdul", "Muhammad"];

names.sort((a, b) => a.localeCompare(b));

console.log(names);
```

For consistent language-specific ordering, provide an explicit locale when the application requires one.

# 🗁 Locale-Aware String Operations

JavaScript provides locale-sensitive methods for working with text.

**toLocaleUpperCase()**

```javascript
const text = "hello world";

console.log(text.toLocaleUpperCase("en-US"));
```

**toLocaleLowerCase()**

```javascript
const text = "HELLO WORLD";

console.log(text.toLocaleLowerCase("en-US"));
```

**localeCompare() with locale**

```javascript
const names = ["Zara", "Álvaro", "Abdul", "Muhammad"];

names.sort((a, b) => a.localeCompare(b, "en"));

console.log(names);
```

Locale-aware operations are useful when working with international names, languages, and user-facing text.

# 🗁 Unicode and Character Encoding

JavaScript strings use UTF-16 code units internally.

A basic character such as `A` uses one code unit, while some Unicode characters require two code units.

```javascript
const basic = "A";
const emoji = "😀";

console.log(basic.length); // 1
console.log(emoji.length); // 2
```

**charCodeAt()**

Returns the UTF-16 code unit at a specified index.

```javascript
const text = "ABC";

console.log(text.charCodeAt(0));
console.log(text.charCodeAt(1));
```

For a character represented by a surrogate pair, `charCodeAt()` returns only one code unit at a time.

**codePointAt()**

Returns the Unicode code point beginning at the specified index.

```javascript
const text = "😀";

console.log(text.codePointAt(0));
```

**String.fromCharCode()**

Creates a string from UTF-16 code units.

```javascript
const text = String.fromCharCode(65, 66, 67);

console.log(text); // ABC
```

**String.fromCodePoint()**

Creates a string from Unicode code points.

```javascript
const text = String.fromCodePoint(65, 66, 67, 0x1F600);

console.log(text);
```

Use `String.fromCodePoint()` when working with Unicode code points beyond the basic multilingual plane.

# 🗁 Unicode Normalization

Some visually identical characters can have different Unicode representations.

For example, an accented character may be represented as one combined code point or as a base character followed by a combining mark.

Use `normalize()` to convert strings into a consistent Unicode normalization form.

```javascript
const first = "\u00E9";
const second = "e\u0301";

console.log(first === second); // false

console.log(first.normalize("NFC") === second.normalize("NFC"));
// true
```

JavaScript supports these normalization forms:

| Form | Description |
|---|---|
| `NFC` | Canonical decomposition followed by composition |
| `NFD` | Canonical decomposition |
| `NFKC` | Compatibility decomposition followed by composition |
| `NFKD` | Compatibility decomposition |

Example:

```javascript
const text = "café";

const normalized = text.normalize("NFC");

console.log(normalized);
```

Normalization is useful for consistent text comparison and processing. Choose compatibility normalization carefully because it can change distinctions between characters.

# 🗁 Iterating Over Strings

Strings are iterable, allowing them to be used with `for...of`, spread syntax, and other iterable operations.

**Using a for loop**

```javascript
const text = "Hello";

for (let i = 0; i < text.length; i++) {
  console.log(text[i]);
}
```

This loop iterates over UTF-16 code units.

**Using for...of**

```javascript
const text = "Hello 😀";

for (const character of text) {
  console.log(character);
}
```

`for...of` iterates over Unicode code points, so a surrogate pair is yielded as one iteration value.

**Using spread syntax**

```javascript
const text = "JavaScript";

const characters = [...text];

console.log(characters);
```

**Using Array.from()**

```javascript
const text = "Hello 😀";

const characters = Array.from(text);

console.log(characters);
```

# 🗁 Checking String Data Types

Use `typeof` to check whether a value is a string primitive.

```javascript
const name = "Muhammad";

console.log(typeof name); // string
```

JavaScript also provides a `String` object wrapper. Avoid creating strings with `new String()` in ordinary application code.

```javascript
const primitive = "JavaScript";
const objectString = new String("JavaScript");

console.log(typeof primitive);     // string
console.log(typeof objectString);  // object
```

A string object is different from a string primitive.

```javascript
const first = "JavaScript";
const second = new String("JavaScript");

console.log(first === second); // false
```

Use string primitives for normal text values.

# 🗁 Converting Values to Strings

JavaScript provides several ways to convert values into strings.

**String()**

The `String()` function converts a value into a string.

```javascript
console.log(String(100));       // "100"
console.log(String(true));      // "true"
console.log(String(null));      // "null"
console.log(String(undefined)); // "undefined"
```

**toString()**

Many JavaScript values provide a `toString()` method.

```javascript
const number = 100;
const boolean = true;

console.log(number.toString());
console.log(boolean.toString());
```

However, `null` and `undefined` do not have callable `toString()` methods.

```javascript
console.log(String(null)); // "null"

// null.toString(); // TypeError
```

**Template literal conversion**

Template literals convert interpolated expressions to strings.

```javascript
const age = 30;

const message = `Age: ${age}`;

console.log(message);
```

**Concatenation conversion**

The plus operator can convert values to strings when one operand is a string.

```javascript
const age = 30;

console.log("Age: " + age);
```

For explicit and predictable conversion, prefer `String()` when converting arbitrary values.

# 🗁 String to Number Conversion

Use `Number()`, `parseInt()`, and `parseFloat()` to convert strings into numeric values.

**Number()**

Converts the entire string into a number when the input is a valid numeric representation.

```javascript
const value = "150";

console.log(Number(value)); // 150
```

Invalid numeric input produces `NaN`.

```javascript
console.log(Number("hello")); // NaN
```

**parseInt()**

Parses an integer from the beginning of a string.

```javascript
console.log(parseInt("150px", 10)); // 150
console.log(parseInt("42.9", 10));  // 42
```

Specify the radix, usually `10` for decimal values.

**parseFloat()**

Parses a floating-point number from the beginning of a string.

```javascript
console.log(parseFloat("19.99"));    // 19.99
console.log(parseFloat("19.99 USD")); // 19.99
```

**Checking numeric conversion**

```javascript
const value = Number("150");

if (Number.isNaN(value)) {
  console.log("Invalid number");
} else {
  console.log(value);
}
```

# 🗁 Tagged Template Literals

A tagged template literal passes template parts and interpolated values to a function.

```javascript
function describe(strings, ...values) {
  console.log(strings);
  console.log(values);
}

const name = "Muhammad";
const role = "Developer";

describe`Name: ${name}, Role: ${role}`;
```

The first argument contains the static string segments. The remaining arguments contain interpolated values.

**Practical example**

```javascript
function highlight(strings, ...values) {
  return strings.reduce((result, part, index) => {
    const value = values[index] ?? "";

    return result + part + `<strong>${value}</strong>`;
  }, "");
}

const name = "Muhammad";
const role = "Developer";

const result = highlight`Name: ${name}, Role: ${role}`;

console.log(result);
```

Tagged templates are useful for building specialized formatting functions and domain-specific string processing.

For HTML output, interpolated values must be escaped appropriately to prevent injection vulnerabilities. A tagged template does not automatically make HTML safe.

# 🗁 Raw String Access

`String.raw()` returns a string using the raw contents of a template literal, preserving escape sequences instead of interpreting them as normal string escapes.

```javascript
const text = String.raw`First line\nSecond line`;

console.log(text);
```

The output contains the literal characters `\n` rather than a line break.

It is useful when constructing strings that contain many backslashes, such as regular expression patterns and Windows paths.

```javascript
const path = String.raw`C:\Users\Muhammad\Documents`;

console.log(path);
```

# 🗁 Practical String Examples

**Capitalize the first letter**

```javascript
function capitalize(text) {
  if (text.length === 0) {
    return text;
  }

  return text.charAt(0).toUpperCase() + text.slice(1);
}

console.log(capitalize("javascript"));
```

This example operates on the first UTF-16 code unit. More advanced Unicode-aware capitalization may require additional handling.

**Capitalize every word**

```javascript
function capitalizeWords(text) {
  return text
    .split(" ")
    .map((word) => {
      if (word.length === 0) {
        return word;
      }

      return word.charAt(0).toUpperCase() + word.slice(1).toLowerCase();
    })
    .join(" ");
}

console.log(capitalizeWords("javascript programming language"));
```

**Reverse a string by Unicode code points**

```javascript
function reverseString(text) {
  return [...text].reverse().join("");
}

console.log(reverseString("JavaScript"));
console.log(reverseString("Hello 😀"));
```

This handles surrogate pairs but does not preserve every multi-code-point grapheme cluster as one visible character.

**Count words**

```javascript
function countWords(text) {
  const trimmed = text.trim();

  if (trimmed.length === 0) {
    return 0;
  }

  return trimmed.split(/\s+/).length;
}

console.log(countWords("JavaScript is a programming language"));
```

**Check whether a string is empty**

```javascript
function isEmpty(text) {
  return text.trim().length === 0;
}

console.log(isEmpty(""));
console.log(isEmpty("   "));
console.log(isEmpty("JavaScript"));
```

**Remove extra whitespace**

```javascript
function normalizeSpaces(text) {
  return text.trim().replace(/\s+/g, " ");
}

const message = "   JavaScript    is     powerful   ";

console.log(normalizeSpaces(message));
```

**Convert a sentence into a URL-friendly slug**

```javascript
function createSlug(text) {
  return text
    .trim()
    .toLowerCase()
    .replace(/[^\p{L}\p{N}\s-]/gu, "")
    .replace(/\s+/g, "-")
    .replace(/-+/g, "-");
}

console.log(createSlug("JavaScript String Methods Guide"));
```

This example uses Unicode property escapes to preserve letters and numbers from different writing systems. A production slug generator may need additional rules for transliteration and language-specific formatting.

**Mask an email address**

```javascript
function maskEmail(email) {
  const [username, domain] = email.split("@");

  if (!username || !domain) {
    return email;
  }

  const visible = username.slice(0, 2);

  return `${visible}***@${domain}`;
}

console.log(maskEmail("muhammad@example.com"));
```

This is a simple display transformation, not an email validation method.

**Format a phone number**

```javascript
function formatPhoneNumber(phone) {
  const digits = phone.replace(/\D/g, "");

  if (digits.length !== 11) {
    return "Invalid phone number";
  }

  return `${digits.slice(0, 5)}-${digits.slice(5)}`;
}

console.log(formatPhoneNumber("01712345678"));
```

**Count character occurrences**

```javascript
function countCharacter(text, character) {
  return [...text].filter((item) => item === character).length;
}

console.log(countCharacter("JavaScript", "a"));
```

**Check whether a string is a palindrome**

```javascript
function isPalindrome(text) {
  const normalized = text
    .toLowerCase()
    .replace(/[^a-z0-9]/g, "");

  return normalized === [...normalized].reverse().join("");
}

console.log(isPalindrome("madam"));
console.log(isPalindrome("A man, a plan, a canal: Panama"));
```

This example handles basic English letters and digits. Full Unicode-aware palindrome checking requires more advanced normalization and grapheme handling.

**Generate an abbreviation**

```javascript
function createInitials(name) {
  return name
    .trim()
    .split(/\s+/)
    .map((word) => word[0].toUpperCase())
    .join("");
}

console.log(createInitials("Muhammad Saiful Iqbal"));
```

**Format a currency value**

```javascript
const amount = 125000;

const formatted = new Intl.NumberFormat("en-BD", {
  style: "currency",
  currency: "BDT"
}).format(amount);

console.log(formatted);
```

`Intl.NumberFormat` provides locale-sensitive number and currency formatting. The exact displayed currency symbol and formatting depend on the runtime's internationalization data.

# 🗁 String Methods Quick Reference

| Method or property | Purpose | Example |
|---|---|---|
| `length` | Returns UTF-16 code unit count | `text.length` |
| `charAt()` | Returns a character at an index | `text.charAt(0)` |
| `at()` | Accesses a character using positive or negative indexes | `text.at(-1)` |
| `charCodeAt()` | Returns a UTF-16 code unit | `text.charCodeAt(0)` |
| `codePointAt()` | Returns a Unicode code point | `text.codePointAt(0)` |
| `slice()` | Extracts a string section | `text.slice(0, 5)` |
| `substring()` | Extracts characters between indexes | `text.substring(0, 5)` |
| `indexOf()` | Finds the first occurrence | `text.indexOf("Java")` |
| `lastIndexOf()` | Finds the last occurrence | `text.lastIndexOf("Java")` |
| `includes()` | Checks whether text exists | `text.includes("Java")` |
| `startsWith()` | Checks the beginning | `text.startsWith("Java")` |
| `endsWith()` | Checks the ending | `text.endsWith(".js")` |
| `toUpperCase()` | Converts to uppercase | `text.toUpperCase()` |
| `toLowerCase()` | Converts to lowercase | `text.toLowerCase()` |
| `toLocaleUpperCase()` | Locale-aware uppercase conversion | `text.toLocaleUpperCase("en")` |
| `toLocaleLowerCase()` | Locale-aware lowercase conversion | `text.toLocaleLowerCase("en")` |
| `trim()` | Removes whitespace from both ends | `text.trim()` |
| `trimStart()` | Removes leading whitespace | `text.trimStart()` |
| `trimEnd()` | Removes trailing whitespace | `text.trimEnd()` |
| `replace()` | Replaces the first matching string occurrence | `text.replace("old", "new")` |
| `replaceAll()` | Replaces all matching occurrences | `text.replaceAll("old", "new")` |
| `split()` | Splits a string into an array | `text.split(" ")` |
| `concat()` | Combines strings | `text.concat(" World")` |
| `repeat()` | Repeats a string | `text.repeat(3)` |
| `padStart()` | Adds padding at the beginning | `text.padStart(5, "0")` |
| `padEnd()` | Adds padding at the end | `text.padEnd(5, "0")` |
| `localeCompare()` | Compares strings using locale rules | `a.localeCompare(b)` |
| `normalize()` | Normalizes Unicode representation | `text.normalize("NFC")` |
| `match()` | Matches a regular expression | `text.match(/Java/g)` |
| `matchAll()` | Returns an iterator of regular expression matches | `text.matchAll(/Java/g)` |
| `search()` | Searches using a regular expression | `text.search(/Java/)` |

# 🗁 Common String Mistakes

* Trying to modify a string character directly. Strings are immutable.
* Using `length()` instead of the `length` property.
* Assuming `length` always equals the number of visible characters.
* Forgetting that string comparisons are case-sensitive.
* Using `replace()` when all occurrences need to be replaced.
* Forgetting that `slice()` excludes its ending index.
* Confusing `substring()` and `slice()` behavior with negative indexes.
* Using `split("")` when Unicode code-point iteration is required.
* Assuming `trim()` removes whitespace between words.
* Using `parseInt()` without specifying a radix.
* Assuming `Number()` and `parseInt()` handle invalid input in the same way.
* Comparing strings with relational operators when locale-aware sorting is required.
* Using `new String()` instead of a string primitive.
* Assuming string operations modify the original value.
* Treating UTF-16 code units, Unicode code points, and visible grapheme clusters as interchangeable.

# 🗁 Best Practices

* Prefer template literals when combining variables and text.
* Use `const` for string values that are not reassigned.
* Prefer `slice()` for extracting string sections.
* Use `includes()`, `startsWith()`, and `endsWith()` for readable string checks.
* Use `replaceAll()` when every matching string occurrence must be replaced.
* Use `trim()` to normalize user input where appropriate.
* Use `String()` for explicit conversion of arbitrary values.
* Specify a radix when using `parseInt()`.
* Use `Number.isNaN()` to check whether a numeric conversion produced `NaN`.
* Use `for...of` or spread syntax when iterating over Unicode code points.
* Use `normalize()` when consistent Unicode comparison is necessary.
* Use `localeCompare()` and `Intl` APIs for language-sensitive operations.
* Remember that strings are immutable and every transformation produces a new value.
* Validate and sanitize untrusted text according to its output context.
* Avoid constructing HTML by directly inserting untrusted strings.

# 🗁 Further Reading

* [MDN: Strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
* [MDN: String Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#string_literals)
* [MDN: Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
* [MDN: String.prototype.slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice)
* [MDN: String.prototype.replace()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)
* [MDN: String.prototype.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
* [MDN: String.prototype.normalize()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize)
* [MDN: String.prototype.localeCompare()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
* [MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
