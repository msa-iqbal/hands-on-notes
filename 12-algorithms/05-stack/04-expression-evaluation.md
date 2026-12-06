# Expression Evaluation

Expression evaluation is the process of calculating the result of mathematical or logical expressions.

Stacks are widely used in expression evaluation because they provide an efficient way to manage operators, operands, and intermediate results.

Programming language interpreters, compilers, calculators, and expression parsers use stack-based techniques to process expressions.

This document covers three major expression notations:

* Infix notation.
* Prefix notation.
* Postfix notation.

It also explains operator precedence, associativity, expression conversion, and stack-based evaluation algorithms.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Different mathematical expression notations.
* Operator precedence and associativity.
* How to evaluate postfix expressions.
* How to evaluate prefix expressions.
* How to convert infix expressions into postfix and prefix.
* How to implement expression evaluation using TypeScript.
* How to handle invalid expressions and division by zero.

# 🗁 Expression Notations

Mathematical expressions can be represented in different formats depending on the position of operators relative to operands.

### 🖆 Infix Notation

Infix notation places operators between operands.

Example:

```text
A + B
```

Other examples:

```text
10 + 5
A * B + C
(10 + 5) * 2
```

Infix notation is commonly used in mathematics and programming languages.

However, evaluating infix expressions requires understanding operator precedence and parentheses.

### 🖆 Prefix Notation

Prefix notation places operators before their operands.

It is also called Polish notation.

Example:

```text
+ A B
```

Other examples:

```text
+ 10 5
* + 10 5 2
```

Prefix notation does not require parentheses to represent operator precedence when the expression is well-formed.

### 🖆 Postfix Notation

Postfix notation places operators after their operands.

It is also called Reverse Polish notation.

Example:

```text
A B +
```

Other examples:

```text
10 5 +
10 5 + 2 *
```

Postfix notation is particularly suitable for stack-based evaluation because operators can be applied directly to the most recently encountered operands.

### 🖆 Notation Comparison

Consider the expression:

\[
(10 + 5) \times 2
\]

| Notation | Expression |
|---|---|
| Infix | `(10 + 5) * 2` |
| Prefix | `* + 10 5 2` |
| Postfix | `10 5 + 2 *` |

All three representations produce:

\[
30
\]

# 🗁 Operator Precedence

Operator precedence determines which operator is evaluated first when an expression contains multiple operators.

For example:

```text
10 + 5 * 2
```

Multiplication has higher precedence than addition.

Therefore:

\[
10 + (5 \times 2) = 20
\]

Not:

\[
(10 + 5) \times 2 = 30
\]

### 🖆 Common Operator Precedence

| Operator | Description | Precedence |
|---|---|---:|
| `()` | Parentheses | Highest |
| `**` | Exponentiation | 4 |
| `*`, `/`, `%` | Multiplication, division, remainder | 3 |
| `+`, `-` | Addition, subtraction | 2 |
| `=` | Assignment | Not included in ordinary arithmetic evaluation |

Higher precedence operators are evaluated before lower precedence operators.

### 🖆 Operator Associativity

Associativity determines the evaluation direction when operators have the same precedence.

**Left associativity**

Most arithmetic operators are left-associative.

```text
20 - 5 - 3
```

Evaluation:

\[
(20 - 5) - 3 = 12
\]

**Right associativity**

Exponentiation is commonly right-associative in mathematical expression conventions and JavaScript.

```text
2 ** 3 ** 2
```

Evaluation:

\[
2^{(3^2)} = 512
\]

JavaScript example:

```typescript
console.log(2 ** 3 ** 2); // 512
```

Associativity must be considered when converting infix expressions into prefix or postfix notation.

# 🗁 Postfix Expression Evaluation

Postfix evaluation uses a stack to store operands.

The algorithm processes tokens from left to right.

### 🖆 Evaluation Algorithm

For each token:

* If the token is an operand, push it onto the stack.
* If the token is an operator, pop the required operands.
* Apply the operator.
* Push the result back onto the stack.
* After processing all tokens, exactly one value should remain.

### 🖆 Example

Expression:

```text
10 5 + 2 *
```

Evaluation:

| Token | Operation | Stack |
|---|---|---|
| 10 | Push 10 | [10] |
| 5 | Push 5 | [10, 5] |
| + | 10 + 5 = 15 | [15] |
| 2 | Push 2 | [15, 2] |
| * | 15 * 2 = 30 | [30] |

Final result:

\[
30
\]

### 🖆 Visual Representation

```mermaid
flowchart TD
    A["Start"] --> B["Read next token"]
    B --> C{"Is it an operand?"}
    C -->|Yes| D["Push operand"]
    C -->|No| E["Pop required operands"]
    E --> F["Apply operator"]
    F --> G["Push result"]
    D --> H{"More tokens?"}
    G --> H
    H -->|Yes| B
    H -->|No| I["Check stack contains one value"]
    I --> J["Return result"]
```

### 🖆 TypeScript Implementation

The following implementation supports basic arithmetic operators and whitespace-separated numeric tokens.

```typescript
type ArithmeticOperator = "+" | "-" | "*" | "/" | "%" | "**";

function applyOperator(
  operator: ArithmeticOperator,
  left: number,
  right: number
): number {
  switch (operator) {
    case "+":
      return left + right;

    case "-":
      return left - right;

    case "*":
      return left * right;

    case "/":
      if (right === 0) {
        throw new Error("Division by zero.");
      }

      return left / right;

    case "%":
      if (right === 0) {
        throw new Error("Division by zero.");
      }

      return left % right;

    case "**":
      return left ** right;
  }
}

function evaluatePostfix(expression: string): number {
  const tokens = expression.trim().split(/\s+/);
  const stack: number[] = [];

  for (const token of tokens) {
    if (token === "") {
      throw new Error("Expression cannot be empty.");
    }

    if (token in { "+": 1, "-": 1, "*": 1, "/": 1, "%": 1, "**": 1 }) {
      if (stack.length < 2) {
        throw new Error("Invalid postfix expression.");
      }

      const right = stack.pop()!;
      const left = stack.pop()!;

      const result = applyOperator(
        token as ArithmeticOperator,
        left,
        right
      );

      stack.push(result);
    } else {
      const value = Number(token);

      if (!Number.isFinite(value)) {
        throw new Error(`Invalid operand: ${token}`);
      }

      stack.push(value);
    }
  }

  if (stack.length !== 1) {
    throw new Error("Invalid postfix expression.");
  }

  return stack[0];
}
```

Usage:

```typescript
console.log(evaluatePostfix("10 5 + 2 *")); // 30

console.log(evaluatePostfix("20 5 /")); // 4

console.log(evaluatePostfix("2 3 **")); // 8
```

### 🖆 Important Operand Ordering

For subtraction and division, operand order matters.

Given:

```text
10 4 -
```

The correct operation is:

\[
10 - 4 = 6
\]

The first popped value is the right operand, and the second popped value is the left operand.

Incorrect:

```typescript
const left = stack.pop()!;
const right = stack.pop()!;

stack.push(left - right);
```

Correct:

```typescript
const right = stack.pop()!;
const left = stack.pop()!;

stack.push(left - right);
```

# 🗁 Prefix Expression Evaluation

Prefix evaluation also uses a stack, but tokens are processed from right to left.

### 🖆 Evaluation Algorithm

For each token:

* Read tokens from right to left.
* If the token is an operand, push it.
* If the token is an operator, pop the required operands.
* Apply the operator.
* Push the result.
* After processing all tokens, exactly one value should remain.

### 🖆 Example

Expression:

```text
* + 10 5 2
```

Read from right to left:

```text
2 5 10 + *
```

Evaluation:

| Token | Operation | Stack |
|---|---|---|
| 2 | Push 2 | [2] |
| 5 | Push 5 | [2, 5] |
| 10 | Push 10 | [2, 5, 10] |
| + | 10 + 5 = 15 | [2, 15] |
| * | 15 * 2 = 30 | [30] |

Final result:

\[
30
\]

### 🖆 TypeScript Implementation

```typescript
function evaluatePrefix(expression: string): number {
  const tokens = expression.trim().split(/\s+/);
  const stack: number[] = [];

  const operators = new Set<ArithmeticOperator>([
    "+", "-", "*", "/", "%", "**"
  ]);

  for (let i = tokens.length - 1; i >= 0; i--) {
    const token = tokens[i];

    if (operators.has(token as ArithmeticOperator)) {
      if (stack.length < 2) {
        throw new Error("Invalid prefix expression.");
      }

      const left = stack.pop()!;
      const right = stack.pop()!;

      const result = applyOperator(
        token as ArithmeticOperator,
        left,
        right
      );

      stack.push(result);
    } else {
      const value = Number(token);

      if (!Number.isFinite(value)) {
        throw new Error(`Invalid operand: ${token}`);
      }

      stack.push(value);
    }
  }

  if (stack.length !== 1) {
    throw new Error("Invalid prefix expression.");
  }

  return stack[0];
}
```

Usage:

```typescript
console.log(evaluatePrefix("* + 10 5 2")); // 30

console.log(evaluatePrefix("- 20 5")); // 15

console.log(evaluatePrefix("** 2 3")); // 8
```

### 🖆 Prefix and Postfix Comparison

| Characteristic | Prefix | Postfix |
|---|---|---|
| Operator position | Before operands | After operands |
| Traversal | Right to left | Left to right |
| Operand processing | Push | Push |
| Operator processing | Pop operands | Pop operands |
| Stack required | Yes | Yes |
| Parentheses required | No | No |

# 🗁 Infix to Postfix Conversion

Infix expressions are familiar to humans but require precedence and associativity rules for correct evaluation.

The **Shunting Yard algorithm**, introduced by Edsger Dijkstra, converts infix expressions into postfix notation using an operator stack.

### 🖆 Algorithm Rules

Process the expression from left to right.

For each token:

**Operand**

Add it directly to the output.

**Opening parenthesis `(`**

Push it onto the operator stack.

**Closing parenthesis `)`**

Pop operators into the output until an opening parenthesis is encountered.

Remove the opening parenthesis without adding it to the output.

**Operator**

Pop operators with higher precedence.

For left-associative operators, also pop operators with equal precedence.

For right-associative operators, do not pop an operator of equal precedence.

Then push the current operator.

**End of expression**

Pop all remaining operators into the output.

### 🖆 Operator Precedence and Associativity

```typescript
type OperatorInfo = {
  precedence: number;
  associativity: "left" | "right";
};

const operatorInfo: Record<string, OperatorInfo> = {
  "+": { precedence: 1, associativity: "left" },
  "-": { precedence: 1, associativity: "left" },
  "*": { precedence: 2, associativity: "left" },
  "/": { precedence: 2, associativity: "left" },
  "%": { precedence: 2, associativity: "left" },
  "**": { precedence: 3, associativity: "right" }
};
```

### 🖆 TypeScript Implementation

This implementation accepts whitespace-separated tokens, numeric operands, parentheses, and the supported binary operators.

```typescript
function infixToPostfix(expression: string): string {
  const tokens = expression.trim().split(/\s+/);
  const output: string[] = [];
  const stack: string[] = [];

  if (tokens.length === 1 && tokens[0] === "") {
    throw new Error("Expression cannot be empty.");
  }

  for (const token of tokens) {
    if (/^-?(?:\d+\.?\d*|\.\d+)$/.test(token)) {
      output.push(token);
      continue;
    }

    if (token === "(") {
      stack.push(token);
      continue;
    }

    if (token === ")") {
      while (
        stack.length > 0 &&
        stack[stack.length - 1] !== "("
      ) {
        output.push(stack.pop()!);
      }

      if (stack.length === 0) {
        throw new Error("Mismatched parentheses.");
      }

      stack.pop();
      continue;
    }

    const current = operatorInfo[token];

    if (!current) {
      throw new Error(`Unsupported token: ${token}`);
    }

    while (stack.length > 0) {
      const top = stack[stack.length - 1];
      const topInfo = operatorInfo[top];

      if (!topInfo) {
        break;
      }

      const shouldPop =
        topInfo.precedence > current.precedence ||
        (
          topInfo.precedence === current.precedence &&
          current.associativity === "left"
        );

      if (!shouldPop) {
        break;
      }

      output.push(stack.pop()!);
    }

    stack.push(token);
  }

  while (stack.length > 0) {
    const operator = stack.pop()!;

    if (operator === "(") {
      throw new Error("Mismatched parentheses.");
    }

    output.push(operator);
  }

  return output.join(" ");
}
```

Usage:

```typescript
console.log(
  infixToPostfix("10 + 5 * 2")
);

// 10 5 2 * +

console.log(
  infixToPostfix("( 10 + 5 ) * 2")
);

// 10 5 + 2 *

console.log(
  infixToPostfix("2 ** 3 ** 2")
);

// 2 3 2 ** **
```

### 🖆 Conversion Example

Expression:

```text
A + B * C
```

The multiplication operator has higher precedence than addition.

Therefore:

```text
Postfix: A B C * +
```

Another example:

```text
(A + B) * C
```

The parentheses force addition to happen first.

```text
Postfix: A B + C *
```

### 🖆 Conversion Flow

```mermaid
flowchart TD
    A["Read infix token"] --> B{"Token type?"}
    B -->|Operand| C["Append to output"]
    B -->|Opening parenthesis| D["Push to operator stack"]
    B -->|Closing parenthesis| E["Pop until opening parenthesis"]
    B -->|Operator| F["Compare precedence and associativity"]
    F --> G["Pop higher-priority operators"]
    G --> H["Push current operator"]
    C --> I{"More tokens?"}
    D --> I
    E --> I
    H --> I
    I -->|Yes| A
    I -->|No| J["Pop remaining operators"]
    J --> K["Postfix expression"]
```

# 🗁 Infix to Prefix Conversion

Infix-to-prefix conversion places each operator before its operands.

Example:

```text
Infix:
(A + B) * C

Prefix:
* + A B C
```

A practical conversion technique is:

* Reverse the infix token sequence.
* Exchange opening and closing parentheses.
* Convert the modified expression to postfix using appropriately adjusted associativity handling.
* Reverse the resulting postfix sequence.

Care is required when processing operators of equal precedence because reversing the expression changes the direction in which associativity must be handled.

### 🖆 Example

Original expression:

```text
A + B * C
```

Reverse the tokens:

```text
C * B + A
```

Convert the reversed expression using adjusted associativity:

```text
C B A + *
```

Reverse the result:

```text
* + A B C
```

Final prefix expression:

```text
* + A B C
```

For production implementations, use an explicit parser or a carefully tested conversion routine rather than relying on token reversal without handling associativity.

# 🗁 Complete Expression Processing Pipeline

A calculator can combine infix conversion and postfix evaluation.

The processing sequence is:

1. Receive an infix expression.
2. Tokenize the expression.
3. Convert infix to postfix.
4. Evaluate the postfix expression.
5. Return the final result.

### 🖆 TypeScript Calculator

```typescript
function calculate(expression: string): number {
  const postfix = infixToPostfix(expression);

  return evaluatePostfix(postfix);
}
```

Usage:

```typescript
console.log(calculate("10 + 5 * 2"));
// 20

console.log(calculate("( 10 + 5 ) * 2"));
// 30

console.log(calculate("2 ** 3 ** 2"));
// 512
```

This calculator supports whitespace-separated binary arithmetic expressions using the operators defined in the previous sections.

# 🗁 Handling Invalid Expressions

Expression evaluators must reject malformed expressions instead of returning misleading results.

Common invalid cases include:

### 🖆 Insufficient Operands

Postfix expression:

```text
10 +
```

The addition operator requires two operands, but only one is available.

### 🖆 Extra Operands

Postfix expression:

```text
10 20 30 +
```

After evaluation, more than one value remains on the stack.

### 🖆 Mismatched Parentheses

Infix expression:

```text
( 10 + 5
```

The opening parenthesis has no matching closing parenthesis.

### 🖆 Invalid Tokens

Expression:

```text
10 + abc
```

The token `abc` is not a supported numeric operand or operator in the calculator implementation.

### 🖆 Division by Zero

Expression:

```text
10 0 /
```

Division by zero must be handled explicitly.

### 🖆 Validation Checklist

A robust evaluator should validate:

* Token validity.
* Operand count.
* Operator count.
* Parentheses balance.
* Final stack size.
* Division and remainder by zero.
* Numeric result validity.
* Supported operator precedence and associativity.

# 🗁 Complexity Analysis

Let \(n\) represent the number of tokens in an expression.

| Operation | Time Complexity | Auxiliary Space |
|---|---|---|
| Postfix evaluation | O(n) | O(n) |
| Prefix evaluation | O(n) | O(n) |
| Infix to postfix | O(n) | O(n) |
| Infix to prefix | O(n) | O(n) |
| Complete calculator pipeline | O(n) | O(n) |

Each token is processed a constant number of times.

In the Shunting Yard algorithm, each operator is pushed and popped at most once.

Therefore, infix-to-postfix conversion runs in linear time.

# 🗁 Practical Applications

Expression evaluation and conversion are important in several areas of computer science.

### 🖆 Compilers

Compilers parse source-code expressions and transform them into intermediate representations suitable for optimization and machine-code generation.

### 🖆 Interpreters

Interpreters evaluate expressions during program execution.

### 🖆 Calculators

Scientific and basic calculators use precedence rules and expression-processing algorithms to calculate results.

### 🖆 Virtual Machines

Stack-based virtual machines use operand stacks to execute arithmetic and logical instructions.

### 🖆 Database Query Processing

Expression trees and operator evaluation are used in query engines to evaluate predicates and computed expressions.

### 🖆 Formula Engines

Spreadsheet applications evaluate formulas involving arithmetic operators, references, and functions.

# 🗁 Common Mistakes

* Confusing prefix and postfix traversal directions.
* Reversing left and right operands during subtraction or division.
* Ignoring operator precedence.
* Ignoring operator associativity.
* Handling equal-precedence operators incorrectly.
* Forgetting to validate the final stack size.
* Failing to detect mismatched parentheses.
* Treating multi-character operators as individual characters.
* Assuming a whitespace-based tokenizer supports ordinary expressions without spaces.
* Ignoring division by zero.
* Confusing unary operators with binary operators.

The examples in this document intentionally use whitespace-separated tokens and binary arithmetic operators. A full programming-language expression parser must additionally handle unary operators, identifiers, function calls, implicit multiplication, and more advanced syntax.

# 🗁 Practice Problems

### 🖆 Beginner

* Evaluate a postfix expression.
* Evaluate a prefix expression.
* Convert infix expressions to postfix.
* Convert postfix expressions to infix.
* Check whether parentheses are balanced.

### 🖆 Intermediate

* Convert infix expressions to prefix.
* Build an arithmetic expression evaluator.
* Support multi-digit decimal operands.
* Add remainder and exponentiation operators.
* Validate malformed postfix expressions.

### 🖆 Advanced

* Build an expression parser using an abstract syntax tree.
* Support unary operators.
* Support mathematical functions such as `sin`, `cos`, and `sqrt`.
* Implement a recursive descent parser.
* Build a small expression interpreter.

# 🗁 Summary

Expression evaluation uses stacks to process operands and operators efficiently.

Key takeaways:

* Infix notation places operators between operands.
* Prefix notation places operators before operands.
* Postfix notation places operators after operands.
* Postfix expressions are evaluated from left to right.
* Prefix expressions are evaluated from right to left.
* The Shunting Yard algorithm converts infix expressions into postfix notation.
* Operator precedence and associativity determine correct evaluation order.
* Stack-based expression evaluation generally takes O(n) time and O(n) auxiliary space.
* Robust evaluators must validate malformed expressions and arithmetic errors.

Understanding expression evaluation provides a foundation for compiler construction, parsing, interpreters, and stack-based virtual machines.
