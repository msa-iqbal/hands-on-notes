# JavaScript Regular Expressions

Regular expressions (RegExp) are patterns used to search, match, validate, extract, split, and replace text.

JavaScript provides the built-in `RegExp` object and regular expression methods through strings.

Regular expressions are commonly used for:

* Validating user input
* Searching for specific text patterns
* Extracting information from strings
* Replacing text
* Checking email and phone number formats
* Parsing structured text
* Cleaning and transforming strings
* Finding repeated or matching patterns

# 🗁 Creating Regular Expressions

JavaScript supports two ways to create regular expressions.

**Regular expression literal**

```javascript
const regex = /javascript/i;

console.log(regex.test("JavaScript"));
```

The pattern is enclosed between forward slashes.

**RegExp constructor**

```javascript
const regex = new RegExp("javascript", "i");

console.log(regex.test("JavaScript"));
```

The constructor accepts a pattern string and optional flags.

**Dynamic regular expressions**

Use the constructor when the pattern needs to be created dynamically.

```javascript
const searchTerm = "javascript";

const regex = new RegExp(searchTerm, "i");

console.log(regex.test("Learn JavaScript"));
```

When constructing patterns from user-provided text, escape regular expression metacharacters if the intention is to search for literal text.

# 🗁 Regular Expression Syntax

A regular expression consists of a pattern and optional flags.

```javascript
const regex = /pattern/flags;
```

Example:

```javascript
const regex = /hello/i;

console.log(regex.test("Hello World"));
```

The pattern defines what to match, while flags control how matching works.

# 🗁 Literal Characters

Most characters match themselves.

```javascript
const regex = /cat/;

console.log(regex.test("The cat is sleeping"));
console.log(regex.test("The dog is sleeping"));
```

The pattern `/cat/` matches the exact sequence of characters `cat`.

**Matching multiple words**

```javascript
const regex = /JavaScript/;

console.log(regex.test("I use JavaScript"));
console.log(regex.test("I use TypeScript"));
```

By default, matching is case-sensitive.

```javascript
const regex = /javascript/;

console.log(regex.test("JavaScript")); // false
console.log(regex.test("javascript")); // true
```

# 🗁 Regular Expression Metacharacters

Metacharacters have special meanings in regular expressions.

| Character | Meaning |
|---|---|
| `.` | Matches any character except line terminators by default |
| `^` | Matches the beginning of input or line |
| `$` | Matches the end of input or line |
| `*` | Matches zero or more repetitions |
| `+` | Matches one or more repetitions |
| `?` | Matches zero or one repetition |
| `{}` | Specifies repetition counts |
| `[]` | Defines a character class |
| `()` | Creates a capturing group |
| `\` | Escapes a character or introduces a special sequence |
| `\|` | Alternation between patterns |

**Dot character**

The dot matches almost any single character except line terminators unless the `s` flag is enabled.

```javascript
const regex = /c.t/;

console.log(regex.test("cat"));
console.log(regex.test("cut"));
console.log(regex.test("c9t"));
```

**Escaping special characters**

Use a backslash to match a metacharacter literally.

```javascript
const regex = /\./;

console.log(regex.test("file.txt"));
console.log(regex.test("file-txt"));
```

The pattern `/\./` matches a literal period.

# 🗁 Character Classes

Character classes match one character from a specified set.

**Matching specific characters**

```javascript
const regex = /[aeiou]/;

console.log(regex.test("JavaScript"));
console.log(regex.test("Python"));
```

The pattern matches any one vowel.

**Matching character ranges**

```javascript
const lowercase = /[a-z]/;
const uppercase = /[A-Z]/;
const digits = /[0-9]/;

console.log(lowercase.test("hello"));
console.log(uppercase.test("HELLO"));
console.log(digits.test("12345"));
```

**Combining ranges**

```javascript
const regex = /[a-zA-Z0-9]/;

console.log(regex.test("Developer123"));
```

**Negated character classes**

A caret at the beginning of a character class negates the set.

```javascript
const regex = /[^0-9]/;

console.log(regex.test("abc"));
console.log(regex.test("123"));
```

The pattern matches any character that is not a digit.

# 🗁 Character Class Shorthand

Regular expressions provide shorthand character classes for common patterns.

| Pattern | Meaning |
|---|---|
| `\d` | Any digit (`[0-9]`) |
| `\D` | Any non-digit |
| `\w` | ASCII word character: letters, digits, underscore |
| `\W` | Any non-word character |
| `\s` | Whitespace character |
| `\S` | Non-whitespace character |

**Digits**

```javascript
const regex = /\d+/;

console.log(regex.test("User123"));
console.log(regex.test("Developer"));
```

**Non-digits**

```javascript
const regex = /\D+/;

console.log(regex.test("123"));
console.log(regex.test("Hello123"));
```

**Word characters**

```javascript
const regex = /\w+/;

console.log(regex.test("Hello_123"));
```

**Whitespace**

```javascript
const regex = /\s+/;

console.log(regex.test("Hello World"));
console.log(regex.test("HelloWorld"));
```

**Combining shorthand classes**

```javascript
const regex = /\w+\s+\d+/;

console.log(regex.test("User 123"));
```

# 🗁 Quantifiers

Quantifiers specify how many times a character, group, or character class should appear.

| Quantifier | Meaning |
|---|---|
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `{n}` | Exactly n repetitions |
| `{n,}` | At least n repetitions |
| `{n,m}` | Between n and m repetitions |

**Zero or more**

```javascript
const regex = /ab*/;

console.log(regex.test("a"));
console.log(regex.test("ab"));
console.log(regex.test("abbb"));
```

**One or more**

```javascript
const regex = /ab+/;

console.log(regex.test("a"));
console.log(regex.test("ab"));
console.log(regex.test("abbb"));
```

**Zero or one**

```javascript
const regex = /colou?r/;

console.log(regex.test("color"));
console.log(regex.test("colour"));
```

**Exact repetitions**

```javascript
const regex = /\d{4}/;

console.log(regex.test("2025"));
console.log(regex.test("123"));
```

**Minimum repetitions**

```javascript
const regex = /\d{3,}/;

console.log(regex.test("123"));
console.log(regex.test("12345"));
```

**Repetition range**

```javascript
const regex = /\d{3,5}/;

console.log(regex.test("123"));
console.log(regex.test("12345"));
```

Quantifiers normally match as much text as possible while still allowing the overall pattern to succeed. This is called greedy matching.

# 🗁 Greedy and Lazy Quantifiers

A greedy quantifier matches as much text as possible.

A lazy quantifier matches as little text as possible while still allowing the pattern to succeed.

**Greedy matching**

```javascript
const text = "<h1>Hello</h1><h1>World</h1>";

const result = text.match(/<h1>.*<\/h1>/);

console.log(result);
```

The greedy pattern can match from the first opening tag through the final closing tag.

**Lazy matching**

```javascript
const text = "<h1>Hello</h1><h1>World</h1>";

const result = text.match(/<h1>.*?<\/h1>/g);

console.log(result);
```

The lazy quantifier `*?` matches the shortest possible content that satisfies the pattern.

Other lazy quantifiers include:

| Greedy | Lazy |
|---|---|
| `*` | `*?` |
| `+` | `+?` |
| `?` | `??` |
| `{n,}` | `{n,}?` |
| `{n,m}` | `{n,m}?` |

# 🗁 Anchors

Anchors match positions rather than actual characters.

| Anchor | Meaning |
|---|---|
| `^` | Beginning of input |
| `$` | End of input |
| `\b` | Word boundary |
| `\B` | Non-word boundary |

**Beginning of a string**

```javascript
const regex = /^Hello/;

console.log(regex.test("Hello World"));
console.log(regex.test("Say Hello"));
```

**End of a string**

```javascript
const regex = /World$/;

console.log(regex.test("Hello World"));
console.log(regex.test("World Hello"));
```

**Matching an entire string**

Combine `^` and `$` to require a full-string match.

```javascript
const regex = /^\d+$/;

console.log(regex.test("12345"));
console.log(regex.test("123abc"));
```

**Word boundaries**

```javascript
const regex = /\bcat\b/;

console.log(regex.test("A cat is here"));
console.log(regex.test("category"));
```

The pattern matches `cat` as a separate word rather than as part of another word.

**Non-word boundaries**

```javascript
const regex = /\Bcat/;

console.log(regex.test("category"));
console.log(regex.test("cat"));
```

# 🗁 Alternation

The pipe character `|` represents OR.

```javascript
const regex = /cat|dog/;

console.log(regex.test("I have a cat"));
console.log(regex.test("I have a dog"));
console.log(regex.test("I have a bird"));
```

**Multiple alternatives**

```javascript
const regex = /JavaScript|TypeScript|Python/;

console.log(regex.test("I use TypeScript"));
```

**Alternation with groups**

```javascript
const regex = /^(cat|dog)s?$/;

console.log(regex.test("cat"));
console.log(regex.test("cats"));
console.log(regex.test("dog"));
console.log(regex.test("dogs"));
```

Parentheses group the alternatives and allow quantifiers to apply to the complete group.

# 🗁 Capturing Groups

Parentheses create capturing groups.

Captured text can be accessed from matching results.

```javascript
const regex = /(\d{4})-(\d{2})-(\d{2})/;

const result = "2025-06-20".match(regex);

console.log(result[0]);
console.log(result[1]);
console.log(result[2]);
console.log(result[3]);
```

The result contains:

* `result[0]`: Complete matched text
* `result[1]`: First captured group
* `result[2]`: Second captured group
* `result[3]`: Third captured group

**Extracting names**

```javascript
const regex = /(\w+)\s+(\w+)/;

const result = "Muhammad Iqbal".match(regex);

console.log(result[1]);
console.log(result[2]);
```

**Named capturing groups**

Named groups make patterns easier to understand.

```javascript
const regex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;

const result = "2025-06-20".match(regex);

console.log(result.groups.year);
console.log(result.groups.month);
console.log(result.groups.day);
```

Named groups are also available in the result of `exec()`.

# 🗁 Non-Capturing Groups

Use `(?:...)` to group parts of a pattern without capturing the matched text.

```javascript
const regex = /(?:cat|dog)s/;

const result = "cats".match(regex);

console.log(result);
```

Non-capturing groups are useful when grouping is required for alternation or quantifiers but the captured value is not needed.

**Capturing vs non-capturing**

```javascript
const capturing = /(JavaScript|TypeScript)/;
const nonCapturing = /(?:JavaScript|TypeScript)/;

console.log("JavaScript".match(capturing));
console.log("JavaScript".match(nonCapturing));
```

# 🗁 Backreferences

Backreferences match text previously captured by a group.

**Numbered backreferences**

```javascript
const regex = /(\w+)\s+\1/;

console.log(regex.test("hello hello"));
console.log(regex.test("hello world"));
```

`\1` refers to the first capturing group.

**Named backreferences**

```javascript
const regex = /(?<word>\w+)\s+\k<word>/;

console.log(regex.test("hello hello"));
console.log(regex.test("hello world"));
```

Backreferences are useful for detecting repeated words, matching paired text, and identifying duplicated values.

# 🗁 Lookahead Assertions

Lookahead assertions check what comes after a position without including that text in the match.

**Positive lookahead**

Use `(?=...)` when the following text must match a pattern.

```javascript
const regex = /\d+(?=px)/;

const result = "Width: 250px".match(regex);

console.log(result);
```

The matched value is `250`, not `250px`.

**Negative lookahead**

Use `(?!...)` when the following text must not match a pattern.

```javascript
const regex = /\d+(?!px)/;

console.log("250px".match(regex));
```

The expression checks that a position is not followed by `px`. Because matching can backtrack, this pattern may still match a shorter numeric prefix. Design assertions carefully when validating complete values.

# 🗁 Lookbehind Assertions

Lookbehind assertions check what comes before a position without including that text in the match.

**Positive lookbehind**

Use `(?<=...)` when preceding text must match a pattern.

```javascript
const regex = /(?<=\$)\d+/;

const result = "$250".match(regex);

console.log(result);
```

**Negative lookbehind**

Use `(?<!...)` when preceding text must not match a pattern.

```javascript
const regex = /(?<!\$)\d+/;

console.log("250".match(regex));
console.log("$250".match(regex));
```

Lookbehind assertions are supported in modern JavaScript runtimes.

# 🗁 Regular Expression Flags

Flags change how a regular expression behaves.

| Flag | Name | Description |
|---|---|---|
| `g` | Global | Finds all matches instead of stopping after the first |
| `i` | Ignore case | Matches without case sensitivity |
| `m` | Multiline | Makes `^` and `$` work with individual lines |
| `s` | DotAll | Allows `.` to match line terminators |
| `u` | Unicode | Enables Unicode-aware matching |
| `v` | Unicode sets | Enables extended Unicode set operations |
| `y` | Sticky | Matches only at the current `lastIndex` position |
| `d` | Has indices | Includes start and end positions for captured matches |

**Global flag**

```javascript
const regex = /cat/g;

const result = "cat dog cat bird cat".match(regex);

console.log(result);
```

**Ignore-case flag**

```javascript
const regex = /javascript/i;

console.log(regex.test("JavaScript"));
console.log(regex.test("JAVASCRIPT"));
```

**Multiline flag**

```javascript
const text = `JavaScript
TypeScript
Python`;

const regex = /^TypeScript$/m;

console.log(regex.test(text));
```

**DotAll flag**

```javascript
const text = `Hello
World`;

const regex = /Hello.World/s;

console.log(regex.test(text));
```

**Unicode flag**

```javascript
const regex = /\u{1F600}/u;

console.log(regex.test("😀"));
```

**Unicode sets flag**

The `v` flag enables additional Unicode character set operations.

```javascript
const regex = /[\p{Letter}&&\p{Script=Latin}]/v;

console.log(regex.test("A"));
console.log(regex.test("অ"));
```

**Sticky flag**

```javascript
const regex = /cat/y;

regex.lastIndex = 4;

console.log(regex.exec("dog cat"));
```

The sticky flag requires a match exactly at the current `lastIndex`.

**Has-indices flag**

```javascript
const regex = /(JavaScript)/d;

const result = regex.exec("Learn JavaScript");

console.log(result.indices);
console.log(result.indices[1]);
```

**Combining flags**

```javascript
const regex = /javascript/gi;

console.log("JavaScript JAVASCRIPT javascript".match(regex));
```

# 🗁 String Methods with Regular Expressions

JavaScript strings provide several methods that accept regular expressions.

| Method | Description |
|---|---|
| `match()` | Returns matching results |
| `matchAll()` | Returns an iterator of all matches and capturing groups |
| `search()` | Returns the index of the first match |
| `replace()` | Replaces matching text |
| `replaceAll()` | Replaces all matching text |
| `split()` | Splits a string using a pattern |

# 🗁 String.match()

`match()` searches a string using a regular expression.

**Without the global flag**

```javascript
const text = "JavaScript is powerful";

const result = text.match(/JavaScript/);

console.log(result);
```

The result includes the matched text, index, input, and capturing groups when present.

**With the global flag**

```javascript
const text = "cat dog cat bird cat";

const result = text.match(/cat/g);

console.log(result);
```

With the `g` flag, `match()` returns an array of matched strings without capturing-group details.

**Matching multiple patterns**

```javascript
const text = "Order 101, Order 202, Order 303";

const result = text.match(/\d+/g);

console.log(result);
```

# 🗁 String.matchAll()

`matchAll()` returns an iterator containing all matches and their capturing groups.

A global regular expression is required.

```javascript
const text = "User 101, User 202, User 303";

const regex = /User (\d+)/g;

const matches = text.matchAll(regex);

for (const match of matches) {
  console.log(match[0]);
  console.log(match[1]);
}
```

**Convert matchAll() results into an array**

```javascript
const text = "JavaScript TypeScript Python";

const matches = [...text.matchAll(/\w+/g)];

console.log(matches.map(match => match[0]));
```

**Using named groups**

```javascript
const text = "2025-06-20 and 2025-12-05";

const regex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/g;

for (const match of text.matchAll(regex)) {
  console.log(match.groups);
}
```

# 🗁 String.search()

`search()` returns the index of the first match.

```javascript
const text = "Learn JavaScript today";

console.log(text.search(/JavaScript/));
console.log(text.search(/Python/));
```

If no match is found, it returns `-1`.

The `search()` method does not provide all matching positions. Use `matchAll()` or `exec()` when multiple matches are required.

# 🗁 String.replace()

`replace()` returns a new string with matching text replaced.

**Replace a word**

```javascript
const text = "I like JavaScript";

const result = text.replace("JavaScript", "TypeScript");

console.log(result);
```

**Replace using a regular expression**

```javascript
const text = "cat dog cat bird";

const result = text.replace(/cat/, "lion");

console.log(result);
```

Without the global flag, only the first matching occurrence is replaced.

**Replace all occurrences**

```javascript
const text = "cat dog cat bird";

const result = text.replace(/cat/g, "lion");

console.log(result);
```

**Replace using a callback**

```javascript
const text = "Price: 100, Price: 200";

const result = text.replace(/\d+/g, match => {
  return Number(match) * 2;
});

console.log(result);
```

**Using captured groups**

```javascript
const text = "Muhammad Iqbal";

const result = text.replace(
  /(\w+)\s+(\w+)/,
  "$2, $1"
);

console.log(result);
```

Output:

```text
Iqbal, Muhammad
```

**Using named groups in replacement**

```javascript
const text = "2025-06-20";

const result = text.replace(
  /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/,
  "$<day>/$<month>/$<year>"
);

console.log(result);
```

# 🗁 String.replaceAll()

`replaceAll()` replaces every matching occurrence.

```javascript
const text = "JavaScript is popular. JavaScript is flexible.";

const result = text.replaceAll("JavaScript", "TypeScript");

console.log(result);
```

A regular expression passed to `replaceAll()` must have the global flag.

```javascript
const text = "cat cat cat";

const result = text.replaceAll(/cat/g, "dog");

console.log(result);
```

# 🗁 String.split()

`split()` divides a string using a regular expression.

**Split by whitespace**

```javascript
const text = "JavaScript TypeScript Python";

const result = text.split(/\s+/);

console.log(result);
```

**Split by commas or spaces**

```javascript
const text = "JavaScript, TypeScript Python";

const result = text.split(/[,\s]+/);

console.log(result);
```

**Split while retaining captured delimiters**

```javascript
const text = "one,two;three";

const result = text.split(/([,;])/);

console.log(result);
```

Capturing groups in the separator are included in the resulting array.

# 🗁 RegExp.test()

`test()` checks whether a pattern matches a string.

It returns a Boolean value.

```javascript
const regex = /javascript/i;

console.log(regex.test("Learn JavaScript"));
console.log(regex.test("Learn Python"));
```

Use `test()` for simple pattern checks.

**Important behavior with global and sticky flags**

Regular expressions with `g` or `y` flags maintain a mutable `lastIndex`.

```javascript
const regex = /cat/g;

console.log(regex.test("cat"));
console.log(regex.test("cat"));
```

Repeated calls may produce different results because the matching position changes.

For predictable Boolean checks, avoid using `g` or `y` unless their stateful behavior is intentional.

# 🗁 RegExp.exec()

`exec()` returns detailed information about a match.

```javascript
const regex = /JavaScript/;

const result = regex.exec("Learn JavaScript");

console.log(result);
```

The result contains:

* Complete matched text
* Captured groups
* Match index
* Original input
* Named groups when defined

**Extracting multiple matches**

```javascript
const text = "User 101, User 202, User 303";

const regex = /User (\d+)/g;

let match;

while ((match = regex.exec(text)) !== null) {
  console.log(match[0]);
  console.log(match[1]);
  console.log(match.index);
}
```

The global flag allows `exec()` to continue searching from the previous matching position.

# 🗁 RegExp Properties

Regular expression objects expose useful properties.

```javascript
const regex = /javascript/gi;

console.log(regex.source);
console.log(regex.flags);
console.log(regex.global);
console.log(regex.ignoreCase);
console.log(regex.multiline);
console.log(regex.dotAll);
console.log(regex.unicode);
console.log(regex.sticky);
console.log(regex.lastIndex);
```

| Property | Description |
|---|---|
| `source` | Pattern source without delimiters |
| `flags` | Combined flags |
| `global` | Whether `g` is enabled |
| `ignoreCase` | Whether `i` is enabled |
| `multiline` | Whether `m` is enabled |
| `dotAll` | Whether `s` is enabled |
| `unicode` | Whether `u` is enabled |
| `unicodeSets` | Whether `v` is enabled |
| `sticky` | Whether `y` is enabled |
| `hasIndices` | Whether `d` is enabled |
| `lastIndex` | Position used by global and sticky matching |

# 🗁 Unicode Property Escapes

Unicode property escapes allow matching characters based on Unicode properties.

Use `\p{...}` to match characters with a specified property and `\P{...}` to match characters without that property.

The `u` or `v` flag is required.

**Matching letters**

```javascript
const regex = /\p{Letter}+/u;

console.log(regex.test("JavaScript"));
console.log(regex.test("বাংলা"));
```

**Matching numbers**

```javascript
const regex = /\p{Number}+/u;

console.log(regex.test("12345"));
console.log(regex.test("১২৩৪৫"));
```

**Matching a specific script**

```javascript
const regex = /\p{Script=Bengali}+/u;

console.log(regex.test("বাংলা"));
console.log(regex.test("English"));
```

**Matching emoji**

```javascript
const regex = /\p{Extended_Pictographic}/u;

console.log(regex.test("Hello 😀"));
console.log(regex.test("Hello"));
```

Unicode property escapes are useful when working with international text, multilingual input, and Unicode-aware validation.

# 🗁 Escaping User Input

When user input is inserted into a regular expression, special characters can change the pattern's meaning.

For example, a search term containing `.` normally matches any character rather than a literal period.

Use `RegExp.escape()` to escape text that should be treated literally.

```javascript
const searchTerm = "file.txt";

const escaped = RegExp.escape(searchTerm);

const regex = new RegExp(escaped, "i");

console.log(regex.test("Open file.txt"));
console.log(regex.test("Open fileXtxt"));
```

`RegExp.escape()` is available in modern JavaScript environments. For older environments, use a compatible polyfill or a carefully tested escaping utility.

**Reusable escaping function for older environments**

```javascript
function escapeRegExp(value) {
  return value.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}

const searchTerm = "file.txt";

const regex = new RegExp(escapeRegExp(searchTerm), "i");

console.log(regex.test("Open file.txt"));
console.log(regex.test("Open fileXtxt"));
```

# 🗁 Common Regular Expression Patterns

**Digits only**

```javascript
const regex = /^\d+$/;

console.log(regex.test("12345"));
console.log(regex.test("123abc"));
```

**Letters only**

```javascript
const regex = /^[a-zA-Z]+$/;

console.log(regex.test("Muhammad"));
console.log(regex.test("Muhammad123"));
```

**Alphanumeric characters**

```javascript
const regex = /^[a-zA-Z0-9]+$/;

console.log(regex.test("User123"));
console.log(regex.test("User@123"));
```

**Username validation**

```javascript
const regex = /^[a-zA-Z0-9_]{3,20}$/;

console.log(regex.test("muhammad_01"));
console.log(regex.test("ab"));
console.log(regex.test("user@123"));
```

**Basic email format**

```javascript
const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

console.log(regex.test("user@example.com"));
console.log(regex.test("invalid-email"));
```

This is a basic format check, not complete email-address validation. Real email validation should account for the relevant email standards and, ultimately, verify ownership through an email confirmation process.

**Phone number format**

```javascript
const regex = /^\+?[0-9]{10,15}$/;

console.log(regex.test("+8801712345678"));
console.log(regex.test("1234567890"));
console.log(regex.test("abc123"));
```

This checks a simple international-style digit format. It does not verify whether a number is assigned or reachable.

**Bangladesh mobile number format**

```javascript
const regex = /^01[3-9]\d{8}$/;

console.log(regex.test("01712345678"));
console.log(regex.test("01912345678"));
console.log(regex.test("01212345678"));
```

This checks the common eleven-digit Bangladesh mobile number structure.

**Date format**

```javascript
const regex = /^\d{4}-\d{2}-\d{2}$/;

console.log(regex.test("2025-06-20"));
console.log(regex.test("20-06-2025"));
```

This checks the string format only. It does not verify whether the date exists on the calendar.

**URL-like format**

```javascript
const regex = /^https?:\/\/[^\s]+$/i;

console.log(regex.test("https://example.com"));
console.log(regex.test("ftp://example.com"));
```

This checks a basic URL-like structure, not full URL validity. Use the built-in `URL` constructor for URL parsing and validation.

**Hexadecimal color**

```javascript
const regex = /^#(?:[0-9a-fA-F]{3}|[0-9a-fA-F]{6})$/;

console.log(regex.test("#fff"));
console.log(regex.test("#ffffff"));
console.log(regex.test("#xyz"));
```

**Strong password format**

```javascript
const regex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9]).{8,}$/;

console.log(regex.test("Strong@123"));
console.log(regex.test("weakpassword"));
```

This pattern checks for a minimum length of eight characters, lowercase and uppercase letters, a digit, and a non-alphanumeric character. Password policy should also consider usability, breached-password checks, and secure password storage.

# 🗁 Extracting Data from Text

Regular expressions are useful for extracting structured values from unstructured text.

**Extract email-like strings**

```javascript
const text = `
Contact support@example.com
Sales: sales@example.org
`;

const regex = /[^\s@]+@[^\s@]+\.[^\s@]+/g;

const emails = text.match(regex);

console.log(emails);
```

**Extract numbers**

```javascript
const text = "Products cost 100, 250, and 500 taka.";

const numbers = text.match(/\d+/g);

console.log(numbers);
```

**Extract URLs**

```javascript
const text = `
Visit https://example.com
Documentation: https://developer.mozilla.org
`;

const regex = /https?:\/\/[^\s]+/g;

console.log(text.match(regex));
```

For complex URL parsing, use the `URL` API rather than relying entirely on a regular expression.

**Extract dates**

```javascript
const text = "Events: 2025-06-20 and 2025-12-05";

const regex = /\b\d{4}-\d{2}-\d{2}\b/g;

console.log(text.match(regex));
```

# 🗁 Cleaning and Transforming Text

**Remove extra whitespace**

```javascript
const text = "  Hello    JavaScript   World  ";

const result = text.trim().replace(/\s+/g, " ");

console.log(result);
```

**Remove special characters**

```javascript
const text = "Hello@World! 123";

const result = text.replace(/[^a-zA-Z0-9\s]/g, "");

console.log(result);
```

**Remove HTML-like tags**

```javascript
const html = "<h1>Hello</h1><p>JavaScript</p>";

const result = html.replace(/<[^>]*>/g, "");

console.log(result);
```

Regular expressions are not a reliable general-purpose HTML parser. Use an HTML parser when processing arbitrary or complex HTML.

**Convert multiple spaces to a single space**

```javascript
const text = "JavaScript     is       powerful";

const result = text.replace(/ {2,}/g, " ");

console.log(result);
```

**Convert line endings**

```javascript
const text = "First line\r\nSecond line\rThird line";

const result = text.replace(/\r\n?|\n/g, "\n");

console.log(result);
```

**Remove duplicate spaces and line breaks**

```javascript
const text = `
JavaScript


is       powerful
`;

const result = text.replace(/[ \t]+/g, " ").trim();

console.log(result);
```

# 🗁 Common Regular Expression Mistakes

* Forgetting that matching is case-sensitive by default.
* Confusing `*` with `+`.
* Using `.` when a literal period is required.
* Forgetting to escape special characters.
* Using a global regex repeatedly with `test()` without considering `lastIndex`.
* Expecting `match()` with the global flag to return capturing groups.
* Forgetting that `matchAll()` requires a global regular expression.
* Assuming `^` and `$` always refer to individual lines without the multiline flag.
* Using greedy quantifiers when lazy matching is required.
* Using capturing groups when non-capturing groups would be more appropriate.
* Assuming a format-matching expression guarantees valid data.
* Using a simple email regex as complete email validation.
* Assuming a date regex verifies actual calendar dates.
* Building patterns from user input without escaping special characters.
* Using complex regular expressions when a built-in API would be more suitable.
* Writing patterns that can cause excessive backtracking.

# 🗁 Regular Expression Performance

Poorly designed regular expressions can cause excessive backtracking and slow execution.

This can become a serious problem when patterns process large or untrusted input.

**Avoid ambiguous nested quantifiers**

Patterns with nested repetition can create many possible matching paths.

For example:

```javascript
const dangerous = /^(a+)+$/;
```

On certain long inputs, this pattern can take an excessive amount of time to fail.

Prefer simpler patterns with clearly defined matching requirements.

**Use specific character classes**

Instead of:

```javascript
const regex = /.*\d/;
```

Use a more specific pattern when the requirement is to find a digit:

```javascript
const regex = /\d/;
```

**Limit input length**

When processing user-provided text, enforce reasonable input-size limits before running complex patterns.

**Avoid unnecessary global matching**

Use `test()` without `g` when only a Boolean result is needed.

# 🗁 Common Regular Expression Alternatives

Regular expressions are powerful, but built-in string methods and browser APIs can be simpler for specific tasks.

| Requirement | Alternative |
|---|---|
| Check whether text contains a substring | `includes()` |
| Find a substring position | `indexOf()` |
| Check a string prefix | `startsWith()` |
| Check a string suffix | `endsWith()` |
| Remove surrounding whitespace | `trim()` |
| Replace literal text | `replaceAll()` |
| Split by a literal separator | `split()` |
| Validate URL structure | `new URL()` |
| Convert JSON text | `JSON.parse()` |
| Parse date-time values | `new Date()` |
| Measure execution time | `performance.now()` |

**Using includes() instead of a simple regex**

```javascript
const text = "Learn JavaScript";

console.log(text.includes("JavaScript"));
```

**Using URL instead of a URL regex**

```javascript
function isValidURL(value) {
  try {
    const url = new URL(value);

    return url.protocol === "http:" ||
      url.protocol === "https:";
  } catch {
    return false;
  }
}

console.log(isValidURL("https://example.com"));
console.log(isValidURL("invalid-url"));
```

# 🗁 Quick Reference

| Pattern | Description |
|---|---|
| `/abc/` | Literal text |
| `/abc/i` | Case-insensitive matching |
| `/abc/g` | Global matching |
| `/./` | Any character except line terminators |
| `/\./` | Literal period |
| `/\d/` | Digit |
| `/\D/` | Non-digit |
| `/\w/` | ASCII word character |
| `/\W/` | Non-word character |
| `/\s/` | Whitespace |
| `/\S/` | Non-whitespace |
| `/[abc]/` | Any character from the set |
| `/[^abc]/` | Any character outside the set |
| `/[a-z]/` | Lowercase ASCII letter |
| `/[A-Z]/` | Uppercase ASCII letter |
| `/[0-9]/` | Digit |
| `/a*/` | Zero or more |
| `/a+/` | One or more |
| `/a?/` | Zero or one |
| `/a{3}/` | Exactly three repetitions |
| `/a{2,5}/` | Between two and five repetitions |
| `/a+?/` | Lazy one-or-more |
| `/^abc/` | Beginning of input |
| `/abc$/` | End of input |
| `/\bword\b/` | Word boundary |
| `/cat|dog/` | Alternation |
| `/(abc)/` | Capturing group |
| `/(?:abc)/` | Non-capturing group |
| `/(?<name>abc)/` | Named capturing group |
| `/\1/` | Numbered backreference |
| `/(?=abc)/` | Positive lookahead |
| `/(?!abc)/` | Negative lookahead |
| `/(?<=abc)/` | Positive lookbehind |
| `/(?<!abc)/` | Negative lookbehind |
| `/pattern/m` | Multiline |
| `/pattern/s` | DotAll |
| `/pattern/u` | Unicode |
| `/pattern/v` | Unicode sets |
| `/pattern/y` | Sticky |
| `/pattern/d` | Match indices |

# 🗁 Regular Expression Methods Reference

| Method | Usage |
|---|---|
| `regex.test(string)` | Check whether a match exists |
| `regex.exec(string)` | Retrieve detailed match information |
| `string.match(regex)` | Retrieve matching results |
| `string.matchAll(regex)` | Iterate over all matches |
| `string.search(regex)` | Find the first matching position |
| `string.replace(regex, replacement)` | Replace matching text |
| `string.replaceAll(regex, replacement)` | Replace all matching text |
| `string.split(regex)` | Split text using a pattern |
| `RegExp.escape(string)` | Escape text for literal pattern matching |

# 🗁 Best Practices

* Use regular expression literals for static patterns.
* Use `RegExp` constructors when patterns must be created dynamically.
* Escape user-provided text before inserting it into a regular expression.
* Use named capturing groups when they improve readability.
* Use non-capturing groups when captured values are unnecessary.
* Prefer specific character classes over overly broad patterns.
* Use anchors when the entire input must match.
* Avoid unnecessary global and sticky flags.
* Use `matchAll()` when all matches and their groups are required.
* Validate the actual data after checking its format.
* Avoid complex expressions with excessive backtracking.
* Test patterns against valid, invalid, empty, and boundary-case inputs.
* Use built-in APIs when they provide a clearer and more reliable solution.
* Document complicated expressions with examples and explanations.
* Keep patterns readable rather than compressing everything into one expression.

# 🗁 Further Reading

* [MDN: Regular Expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
* [MDN: RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
* [MDN: RegExp Constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/RegExp)
* [MDN: RegExp.prototype.test()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)
* [MDN: RegExp.prototype.exec()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec)
* [MDN: String.prototype.match()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match)
* [MDN: String.prototype.matchAll()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll)
* [MDN: String.prototype.replace()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)
* [MDN: String.prototype.replaceAll()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replaceAll)
* [MDN: String.prototype.search()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)
* [MDN: String.prototype.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
* [MDN: RegExp.escape()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape)
* [MDN: Unicode Character Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)
* [Regular Expressions 101](https://regex101.com/)
