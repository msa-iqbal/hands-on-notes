# Parentheses Matching

Parentheses matching is the process of determining whether opening and closing delimiters are correctly paired and properly nested in an expression or sequence of characters.

A stack is the natural data structure for this problem because the most recently opened delimiter must be the first one closed.

Parentheses matching is widely used in:

* Programming language syntax validation.
* Compiler construction.
* Expression parsing.
* Code editors and IDEs.
* Mathematical expression evaluation.
* Markup and structured document validation.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Opening and closing delimiters.
* Balanced and unbalanced expressions.
* How stacks validate nested delimiters.
* How to implement parentheses matching in TypeScript.
* How to detect mismatched and incorrectly ordered delimiters.
* How to identify the position of invalid delimiters.
* How to extend delimiter matching for source-code validation.

# 🗁 Understanding Parentheses

Parentheses and other delimiters define boundaries around expressions or blocks of content.

Common delimiter pairs include:

| Opening | Closing | Name |
|---|---|---|
| `(` | `)` | Parentheses |
| `[` | `]` | Square brackets |
| `{` | `}` | Curly braces |
| `<` | `>` | Angle brackets |

Examples:

```text
(a + b)
[1, 2, 3]
{ name: "John" }
```

A valid expression must satisfy two conditions:

* Every opening delimiter has a corresponding closing delimiter of the same type.
* Delimiters must close in the correct nested order.

### 🖆 Balanced Expressions

An expression is balanced when all delimiters are correctly matched and nested.

Valid examples:

```text
()
((()))
([]{})
{[()]}
a + (b * c)
```

Invalid examples:

```text
(
)
(]
([)]
{[}
```

### 🖆 Nested Delimiters

Nested delimiters follow the Last In, First Out principle.

Consider:

```text
{ [ ( ) ] }
```

The opening delimiters are encountered in this order:

```text
{
[
(
```

They must close in reverse order:

```text
)
]
}
```

This is exactly how a stack operates.

# 🗁 Why Use a Stack?

A stack stores opening delimiters until their corresponding closing delimiters are encountered.

When a closing delimiter appears, the algorithm checks the most recently opened delimiter.

If the types match, the opening delimiter is removed from the stack.

If they do not match, the expression is invalid.

### 🖆 Stack-Based Matching Example

Expression:

```text
{ [ ( ) ] }
```

Processing:

| Character | Operation | Stack |
|---|---|---|
| `{` | Push | [`{`] |
| `[` | Push | [`{`, `[`] |
| `(` | Push | [`{`, `[`, `(`] |
| `)` | Match and pop `(` | [`{`, `[`] |
| `]` | Match and pop `[` | [`{`] |
| `}` | Match and pop `{` | [] |

The final stack is empty, so the expression is balanced.

### 🖆 Visual Representation

```mermaid
flowchart TD
    A["Start"] --> B["Read next character"]
    B --> C{"Opening delimiter?"}
    C -->|Yes| D["Push onto stack"]
    C -->|No| E{"Closing delimiter?"}
    E -->|No| F["Continue"]
    E -->|Yes| G{"Stack empty?"}
    G -->|Yes| H["Invalid expression"]
    G -->|No| I["Pop opening delimiter"]
    I --> J{"Types match?"}
    J -->|No| H
    J -->|Yes| F
    D --> K{"More characters?"}
    F --> K
    K -->|Yes| B
    K -->|No| L{"Stack empty?"}
    L -->|Yes| M["Balanced"]
    L -->|No| H
```

# 🗁 Basic Parentheses Matching

The simplest version checks only round parentheses:

* `(` represents an opening delimiter.
* `)` represents a closing delimiter.

### 🖆 Algorithm

Process every character:

* If the character is `(`, push it onto the stack.
* If the character is `)`, check whether the stack is empty.
* If the stack is empty, the expression is invalid.
* Otherwise, pop the opening parenthesis.
* After processing all characters, the stack must be empty.

### 🖆 TypeScript Implementation

```typescript
function isParenthesesBalanced(expression: string): boolean {
  const stack: string[] = [];

  for (const character of expression) {
    if (character === "(") {
      stack.push(character);
    } else if (character === ")") {
      if (stack.length === 0) {
        return false;
      }

      stack.pop();
    }
  }

  return stack.length === 0;
}
```

Usage:

```typescript
console.log(isParenthesesBalanced("(a + b)")); // true

console.log(isParenthesesBalanced("((a + b))")); // true

console.log(isParenthesesBalanced("(a + b")); // false

console.log(isParenthesesBalanced("a + b)")); // false

console.log(isParenthesesBalanced(")(")); // false
```

### 🖆 Complexity Analysis

Let \(n\) represent the number of characters in the expression.

* Time complexity: O(n)
* Auxiliary space complexity: O(n) in the worst case.

The worst case occurs when every character is an opening parenthesis.

# 🗁 Matching Multiple Delimiter Types

Real programming expressions use multiple delimiter types.

For example:

```typescript
const user = {
  name: "Alex",
  roles: ["admin", "editor"],
  settings: {
    enabled: true
  }
};
```

A correct implementation must distinguish between parentheses, square brackets, and curly braces.

### 🖆 Delimiter Mapping

A mapping associates each closing delimiter with its expected opening delimiter.

```typescript
const matchingPairs: Record<string, string> = {
  ")": "(",
  "]": "[",
  "}": "{"
};
```

### 🖆 TypeScript Implementation

```typescript
function areDelimitersBalanced(expression: string): boolean {
  const stack: string[] = [];

  const matchingPairs: Record<string, string> = {
    ")": "(",
    "]": "[",
    "}": "{"
  };

  const openingDelimiters = new Set(["(", "[", "{"]);

  for (const character of expression) {
    if (openingDelimiters.has(character)) {
      stack.push(character);
      continue;
    }

    if (character in matchingPairs) {
      if (stack.length === 0) {
        return false;
      }

      const opening = stack.pop();

      if (opening !== matchingPairs[character]) {
        return false;
      }
    }
  }

  return stack.length === 0;
}
```

Usage:

```typescript
console.log(areDelimitersBalanced("{[()]}")); // true

console.log(areDelimitersBalanced("([]{})")); // true

console.log(areDelimitersBalanced("([)]")); // false

console.log(areDelimitersBalanced("{[}")); // false

console.log(areDelimitersBalanced("(((")); // false
```

### 🖆 Why Matching Order Matters

Consider:

```text
([)]
```

The delimiters are individually present, but their nesting order is incorrect.

Processing:

| Character | Operation | Stack |
|---|---|---|
| `(` | Push | [`(`] |
| `[` | Push | [`(`, `[`] |
| `)` | Expected `(` but found `[` | Invalid |

The most recently opened delimiter must be closed first.

# 🗁 Detailed Validation with Error Positions

Returning only `true` or `false` is sufficient for basic validation.

However, development tools often need to identify the exact location and reason for an error.

Examples:

* Unexpected closing delimiter.
* Mismatched closing delimiter.
* Unclosed opening delimiter.

For this purpose, store both the delimiter and its position.

### 🖆 Validation Result Type

```typescript
type DelimiterError =
  | {
      type: "unexpected-closing";
      position: number;
      found: string;
    }
  | {
      type: "mismatched-closing";
      position: number;
      expected: string;
      found: string;
    }
  | {
      type: "unclosed-opening";
      position: number;
      found: string;
    };

type DelimiterValidationResult =
  | {
      valid: true;
    }
  | {
      valid: false;
      error: DelimiterError;
    };
```

### 🖆 Implementation

```typescript
function validateDelimiters(
  expression: string
): DelimiterValidationResult {
  const stack: {
    delimiter: string;
    position: number;
  }[] = [];

  const matchingPairs: Record<string, string> = {
    ")": "(",
    "]": "[",
    "}": "{"
  };

  const openingDelimiters = new Set(["(", "[", "{"]);

  for (let i = 0; i < expression.length; i++) {
    const character = expression[i];

    if (openingDelimiters.has(character)) {
      stack.push({
        delimiter: character,
        position: i
      });

      continue;
    }

    if (character in matchingPairs) {
      if (stack.length === 0) {
        return {
          valid: false,
          error: {
            type: "unexpected-closing",
            position: i,
            found: character
          }
        };
      }

      const opening = stack.pop()!;

      if (opening.delimiter !== matchingPairs[character]) {
        return {
          valid: false,
          error: {
            type: "mismatched-closing",
            position: i,
            expected:
              opening.delimiter === "("
                ? ")"
                : opening.delimiter === "["
                  ? "]"
                  : "}",
            found: character
          }
        };
      }
    }
  }

  if (stack.length > 0) {
    const opening = stack[stack.length - 1];

    return {
      valid: false,
      error: {
        type: "unclosed-opening",
        position: opening.position,
        found: opening.delimiter
      }
    };
  }

  return { valid: true };
}
```

Usage:

```typescript
console.log(validateDelimiters("{[()]}"));
// { valid: true }

console.log(validateDelimiters("([)]"));
// {
//   valid: false,
//   error: {
//     type: "mismatched-closing",
//     position: 2,
//     expected: "]",
//     found: ")"
//   }
// }

console.log(validateDelimiters("((("));
// {
//   valid: false,
//   error: {
//     type: "unclosed-opening",
//     position: 2,
//     found: "("
//   }
// }
```

The implementation uses UTF-16 string positions, which correspond to JavaScript string indices. For source-code diagnostics, this is generally suitable when the editor also uses UTF-16 offsets.

# 🗁 Parentheses Matching in Expressions

Parentheses matching is also important when evaluating mathematical expressions.

Consider:

```text
(10 + 5) * (8 - 3)
```

The matching pairs are:

```text
(10 + 5) * (8 - 3)
^       ^   ^     ^
|       |   |     |
+-------+   +-----+
```

Correct matching ensures that expressions inside parentheses are grouped properly.

### 🖆 Nested Expression Example

```text
((10 + 5) * (8 - 3))
```

The stack tracks each opening parenthesis until the corresponding closing parenthesis appears.

This prevents incorrect grouping during expression conversion and evaluation.

# 🗁 Parentheses Matching in Programming Languages

Programming languages use delimiters in several syntactic structures.

### 🖆 Function Calls

```typescript
calculateTotal(10, 20, 30);
```

Parentheses define the function argument list.

### 🖆 Arrays

```typescript
const numbers = [10, 20, 30];
```

Square brackets define array literals and indexed access.

### 🖆 Objects

```typescript
const product = {
  id: 1,
  name: "Keyboard"
};
```

Curly braces define object literals.

### 🖆 Code Blocks

```typescript
if (true) {
  console.log("Hello");
}
```

Curly braces define a block of statements.

### 🖆 Generic Types and Angle Brackets

```typescript
const names: Array<string> = ["Alex", "Sam"];
```

Angle brackets are used for generic type arguments in TypeScript.

However, angle brackets are context-sensitive in programming languages. In JavaScript and TypeScript, `<` and `>` can also represent comparison operators, and TypeScript has additional parsing ambiguities involving JSX and generic syntax.

Therefore, a simple delimiter matcher should not treat angle brackets as universally interchangeable with parentheses, brackets, and braces.

# 🗁 Limitations of Simple Delimiter Matching

A basic character-by-character matcher does not understand programming language syntax.

Consider:

```typescript
const message = "This is not an opening delimiter: (";
```

The parenthesis inside the string should not be treated as an actual syntactic delimiter.

Similarly:

```typescript
// This comment contains an unmatched delimiter: {
```

The curly brace inside the comment should be ignored.

A syntax-aware validator must recognize:

* String literals.
* Template literals.
* Escape sequences.
* Line comments.
* Block comments.
* Language-specific syntax.
* Nested template expressions.
* Context-sensitive delimiters.

For real programming-language validation, a lexer or parser is more appropriate than a simple delimiter matcher.

### 🖆 Handling Strings and Comments

A more advanced validator can use lexical states:

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> SingleQuoted: '
    Normal --> DoubleQuoted: "
    Normal --> Template: `
    Normal --> LineComment: //
    Normal --> BlockComment: /*
    SingleQuoted --> Normal: Closing quote
    DoubleQuoted --> Normal: Closing quote
    Template --> Normal: Closing backtick
    LineComment --> Normal: Newline
    BlockComment --> Normal: */
```

While inside strings or comments, ordinary delimiter characters must not be processed as structural delimiters.

A production implementation should use a language-aware lexer or parser to handle all relevant lexical and syntactic rules.

# 🗁 Complexity Analysis

Let \(n\) represent the number of characters in the input.

| Operation | Complexity |
|---|---|
| Character traversal | O(n) |
| Push opening delimiter | O(1) |
| Pop closing delimiter | O(1) |
| Match delimiter types | O(1) |
| Complete validation | O(n) |
| Auxiliary space | O(n) |

Each character is processed once.

Each opening delimiter is pushed once and popped at most once.

Therefore:

\[
T(n) = O(n)
\]

The worst-case auxiliary space is:

\[
S(n) = O(n)
\]

This occurs when the input contains many opening delimiters without corresponding closing delimiters.

# 🗁 Common Mistakes

### 🖆 Checking Only the Number of Delimiters

An expression can contain equal numbers of opening and closing delimiters and still be invalid.

Example:

```text
([)]
```

Matching counts alone cannot detect incorrect nesting.

### 🖆 Not Checking for an Empty Stack

A closing delimiter encountered while the stack is empty indicates an unexpected closing delimiter.

### 🖆 Ignoring Delimiter Types

An opening `[` cannot be closed by `)`.

### 🖆 Forgetting Remaining Opening Delimiters

After processing the input, a non-empty stack means some opening delimiters were never closed.

### 🖆 Treating Every Character as Syntax

Characters inside strings and comments should not be interpreted as structural delimiters when validating source code.

### 🖆 Using the Wrong Stack Operation

The most recently opened delimiter must be checked first. Using FIFO behavior instead of LIFO behavior breaks nested matching.

# 🗁 Practice Problems

### 🖆 Beginner

* Valid Parentheses.
* Balanced Parentheses.
* Check Matching Brackets.
* Minimum Additions to Make Parentheses Valid.
* Remove Outermost Parentheses.

### 🖆 Intermediate

* Minimum Remove to Make Valid Parentheses.
* Generate Parentheses.
* Score of Parentheses.
* Longest Valid Parentheses.
* Valid Parenthesis String.

### 🖆 Advanced

* Parse Nested Expressions.
* Implement a Syntax-Aware Delimiter Validator.
* Find the Longest Valid Parentheses Substring.
* Recover from Mismatched Delimiters.
* Build an Editor Parentheses-Matching Feature.

# 🗁 Summary

Parentheses matching uses a stack to verify that delimiters are correctly paired and nested.

Key takeaways:

* Opening delimiters are pushed onto the stack.
* Closing delimiters are matched against the most recently opened delimiter.
* A mismatched delimiter makes the expression invalid.
* A closing delimiter encountered with an empty stack is invalid.
* A non-empty stack after processing indicates unclosed delimiters.
* The standard algorithm takes O(n) time and O(n) auxiliary space.
* Detailed validation can report error types and source positions.
* Real programming-language validation requires awareness of strings, comments, and language syntax.

Parentheses matching is a fundamental application of stacks and an important building block for expression parsers, compilers, and code editors.
