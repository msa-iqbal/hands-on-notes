# Static Analysis

Static analysis is the process of examining source code, bytecode, or compiled program artifacts without executing the application.

It helps identify programming defects, security vulnerabilities, code-quality problems, and violations of development standards before software reaches production.

Static analysis is particularly valuable in secure software development because many vulnerabilities originate from unsafe coding patterns, incorrect data handling, insecure configurations, and improper use of APIs.

Common issues identified through static analysis include:

* SQL injection.
* Cross-site scripting (XSS).
* Hardcoded credentials.
* Insecure cryptographic operations.
* Unsafe deserialization.
* Path traversal.
* Buffer overflows.
* Weak input validation.
* Improper error handling.
* Insecure API usage.

Static analysis is commonly integrated into IDEs, code review processes, and CI/CD pipelines.

# 🗁 Static Analysis vs Dynamic Analysis

Static analysis examines program artifacts without executing the application, while dynamic analysis evaluates application behavior during execution.

| Characteristic | Static Analysis | Dynamic Analysis |
|---|---|---|
| Execution | Does not execute the application | Requires execution |
| Input | Source code or program artifacts | Running application and test inputs |
| Detection | Suspicious code patterns and data flows | Runtime vulnerabilities and behavior |
| Early Feedback | Available during development | Usually requires a runnable environment |
| Runtime Coverage | Cannot directly observe all runtime behavior | Limited to executed paths |
| Example | SAST | DAST |

Both approaches complement each other.

```mermaid
flowchart TD
    A[Application Source Code] --> B[Static Analysis]
    B --> C[Identify Code-Level Risks]
    D[Running Application] --> E[Dynamic Analysis]
    E --> F[Identify Runtime Risks]
    C --> G[Security Assessment]
    F --> G
    G --> H[Remediation and Retesting]
```

# 🗁 How Static Analysis Works

Static analysis tools inspect code using different techniques.

A typical analysis pipeline includes:

```mermaid
flowchart TD
    A[Source Code] --> B[Lexical Analysis]
    B --> C[Parsing]
    C --> D[Abstract Syntax Tree]
    D --> E[Semantic Analysis]
    E --> F[Control Flow Analysis]
    E --> G[Data Flow Analysis]
    F --> H[Security Rules]
    G --> H
    H --> I[Findings and Reports]
```

### 🖆 Lexical Analysis

Lexical analysis converts source code into tokens.

For example:

```typescript
const total = price * quantity;
```

A lexer identifies tokens such as:

* `const`
* `total`
* `=`
* `price`
* `*`
* `quantity`
* `;`

### 🖆 Parsing

Parsing evaluates the syntactic structure of the tokens and determines whether the code follows the programming language grammar.

### 🖆 Abstract Syntax Tree

An Abstract Syntax Tree (AST) represents the logical structure of source code.

For example:

```typescript
const result = calculate(10, 20);
```

The AST represents a variable declaration whose initializer is a function call.

ASTs allow tools to inspect program structures without relying only on text matching.

### 🖆 Semantic Analysis

Semantic analysis examines the meaning of program constructs.

It can identify:

* Undefined variables.
* Type inconsistencies.
* Invalid operations.
* Unreachable code.
* Incorrect API usage.

### 🖆 Control Flow Analysis

Control flow analysis examines the possible execution paths through a program.

It can identify:

* Unreachable statements.
* Missing return paths.
* Incorrect conditional logic.
* Potentially unsafe execution paths.

### 🖆 Data Flow Analysis

Data flow analysis tracks how values move through an application.

For security testing, it is particularly useful for identifying whether untrusted input reaches sensitive operations without proper validation or sanitization.

# 🗁 Security-Focused Static Analysis

Security-focused static analysis is commonly called Static Application Security Testing (SAST).

It evaluates source code and related artifacts for patterns associated with security vulnerabilities.

### 🖆 Source and Sink Analysis

Many security vulnerabilities involve data moving from an untrusted source to a sensitive operation called a sink.

**Source:** An entry point where potentially untrusted data enters the application.

Examples:

* HTTP request parameters.
* Request bodies.
* Uploaded files.
* External API responses.
* Environment-controlled input.

**Sink:** An operation that may become dangerous when it receives unsafe data.

Examples:

* SQL query execution.
* Shell command execution.
* HTML rendering.
* File system access.
* Dynamic code execution.

Example:

```typescript
app.get("/users", async (req, res) => {
    const email = req.query.email;

    const query = `SELECT * FROM users WHERE email = '${email}'`;

    const result = await db.query(query);

    res.json(result.rows);
});
```

A static analyzer may identify the request parameter as a source and SQL execution as a sink.

The vulnerability can be prevented using parameterized queries:

```typescript
app.get("/users", async (req, res) => {
    const email = String(req.query.email ?? "");

    const result = await db.query(
        "SELECT * FROM users WHERE email = $1",
        [email]
    );

    res.json(result.rows);
});
```

### 🖆 Taint Analysis

Taint analysis tracks untrusted data as it moves through application code.

A static analysis tool may classify data as tainted when it originates from an external input source.

It then checks whether the data reaches a sensitive sink without an appropriate security control.

```mermaid
flowchart TD
    A[Untrusted Input] --> B[Tainted Data]
    B --> C[Application Processing]
    C --> D{Security Validation?}
    D -->|No| E[Potentially Unsafe Sink]
    D -->|Yes| F[Approved Data Handling]
    F --> G[Safe Operation]
```

The exact validation or sanitization requirement depends on the destination context.

For example, SQL parameterization, HTML output encoding, and shell argument handling are different security controls.

# 🗁 Common Static Analysis Findings

### 🖆 SQL Injection

Unsafe query construction can allow untrusted input to alter SQL statements.

Example:

```typescript
const query = `SELECT * FROM users WHERE id = ${userId}`;
```

A static analyzer may flag this because user-controlled data is inserted directly into a SQL statement.

Mitigation:

```typescript
const result = await db.query(
    "SELECT * FROM users WHERE id = $1",
    [userId]
);
```

### 🖆 Cross-Site Scripting

Unsafe HTML rendering may allow untrusted content to execute in a browser.

Example:

```javascript
element.innerHTML = userInput;
```

Safer approach when displaying plain text:

```javascript
element.textContent = userInput;
```

For intentionally supported rich HTML, use an appropriate HTML sanitizer and apply context-specific protections.

### 🖆 Hardcoded Secrets

Static analysis tools can detect credential-like strings in source code.

Example:

```typescript
const API_KEY = "example-hardcoded-secret";
```

Mitigation:

```typescript
const apiKey = process.env.API_KEY;

if (!apiKey) {
    throw new Error("API_KEY is required");
}
```

Environment variables provide a delivery mechanism, not a complete secret-management solution. Production secrets should be managed through appropriate secret-management infrastructure.

### 🖆 Insecure Cryptography

Static analysis may identify weak algorithms or unsafe cryptographic configurations.

Examples include:

* MD5 for password hashing.
* SHA-1 for security-sensitive signatures.
* Hardcoded encryption keys.
* Insecure random-number generation.
* Deprecated cryptographic APIs.

Use established cryptographic libraries and algorithms appropriate to the security requirement.

For passwords, use dedicated password-hashing algorithms such as Argon2id, scrypt, bcrypt, or PBKDF2.

### 🖆 Path Traversal

Static analysis may identify file operations that use untrusted paths.

Example:

```typescript
import fs from "node:fs/promises";

async function readDocument(filePath: string) {
    return fs.readFile(filePath);
}
```

If `filePath` is influenced by an external request, an attacker may attempt to access files outside the intended storage area.

Safer architecture:

* Accept an opaque file identifier.
* Resolve it through an authorized database record.
* Store uploaded files outside public directories.
* Enforce ownership and access permissions.
* Restrict file system access at the operating-system level.

Path normalization alone does not prevent every traversal or symlink-related attack.

### 🖆 Unsafe Command Execution

Static analysis can identify shell execution using externally controlled values.

Example:

```typescript
import { exec } from "node:child_process";

exec(`convert ${userFile}`);
```

Safer approach:

```typescript
import { execFile } from "node:child_process";

execFile(
    "convert",
    [validatedFilePath],
    (error, stdout, stderr) => {
        if (error) {
            return;
        }

        console.log("Processing completed");
    }
);
```

Use fixed executable paths, validated arguments, appropriate process permissions, and avoid shell interpretation where possible.

# 🗁 Types of Static Analysis Tools

### 🖆 Rule-Based Analysis

Rule-based tools search for known unsafe programming patterns.

Examples:

* Hardcoded credentials.
* Dangerous function calls.
* Weak cryptographic algorithms.
* Insecure configuration values.

These tools are often fast and useful for straightforward security checks.

### 🖆 AST-Based Analysis

AST-based tools inspect the structural representation of source code.

They can identify patterns involving function calls, expressions, variable assignments, and object properties.

Examples include ESLint rules and custom compiler-based analyzers.

### 🖆 Data Flow Analysis

Data flow analysis tracks values across variables, functions, and application components.

It is useful for identifying vulnerabilities where untrusted data reaches sensitive operations.

### 🖆 Control Flow Analysis

Control flow analysis examines execution paths and can identify conditions that may lead to unsafe behavior.

### 🖆 Type-Based Analysis

Type-based analysis uses type information to detect incompatible operations and certain classes of programming defects.

TypeScript's compiler performs static type checking, although TypeScript types alone do not establish runtime trust or security validation.

# 🗁 Popular Static Analysis Tools

### 🖆 Semgrep

[Semgrep](https://semgrep.dev/) is a code analysis tool that supports pattern-based and security-focused scanning.

```mermaid
flowchart TD
    A["Source Code"] --> B["Semgrep Scanner"]

    B --> C["Pattern-Based Analysis"]
    B --> D["Security Rule Scanning"]

    C --> E["Code Quality Issues"]
    D --> F["Security Vulnerabilities"]

    E --> G["Scan Results"]
    F --> G

    G --> H["File and Line References"]
    G --> I["Severity Classification"]
    G --> J["Suggested Fixes"]

    H --> K["Developer Review"]
    I --> K
    J --> K

    K --> L["Fix Issues and Improve Code"]
```

Example:

```bash
semgrep scan --config auto
```

It can detect:

* Insecure coding patterns.
* Injection vulnerabilities.
* Dangerous function usage.
* Hardcoded secrets through supported rules.
* Framework-specific security issues.

Website: <https://semgrep.dev/>

### 🖆 CodeQL

[CodeQL](https://codeql.github.com/) analyzes code by constructing a queryable representation of the program.

```mermaid
flowchart TD
    A["Source Code Repository"] --> B["GitHub CodeQL"]

    B --> C["Build Code Database"]
    C --> D["Analyze Code Structure"]

    D --> E["CodeQL Queries"]
    E --> F["Security Vulnerability Detection"]

    F --> G["Code Scanning Results"]

    G --> H["Security Alerts"]
    G --> I["Vulnerability Details"]
    G --> J["Affected Code Locations"]

    H --> K["Developer Review"]
    I --> K
    J --> K

    K --> L["Fix Vulnerabilities"]
    L --> M["Commit and Push Changes"]
    M --> B
```

It supports security queries for finding data-flow and code-structure vulnerabilities.

CodeQL is commonly integrated into GitHub code scanning.

Website: <https://codeql.github.com/>

### 🖆 SonarQube

```mermaid
flowchart TD
    A["Source Code Repository"] --> B["SonarQube Scanner"]
    B --> C["Code Analysis Engine"]
    C --> D["Code Quality Analysis"]
    C --> E["Security Analysis"]
    C --> F["Code Coverage Analysis"]
    C --> G["Code Duplication Detection"]
    D --> H["Analysis Results"]
    E --> H
    F --> H
    G --> H
    H --> I["SonarQube Dashboard"]
    I --> J["Bugs and Code Smells"]
    I --> K["Security Vulnerabilities"]
    I --> L["Quality Gates"]
    I --> M["Technical Debt and Metrics"]
    J --> N["Developer Review and Fixes"]
    K --> N
    L --> N
    M --> N
    N --> O["Improved Code Quality and Security"]
```

[SonarQube](https://www.sonarsource.com/products/sonarqube/) analyzes source code for code-quality issues and security-related findings.

It provides:

* Static code analysis.
* Security rules.
* Maintainability analysis.
* Code-quality metrics.
* Quality gates.

Website: <https://www.sonarsource.com/products/sonarqube/>

### 🖆 ESLint

```mermaid
flowchart TD
    A["JavaScript / TypeScript Source Code"] --> B["ESLint"]
    B --> C["Load ESLint Configuration"]
    C --> D["Parse Source Code"]
    D --> E["Apply Linting Rules"]
    E --> F["Analyze Code"]
    F --> G["Detect Issues"]
    G --> H["Syntax and Code Errors"]
    G --> I["Style Violations"]
    G --> J["Potential Bugs"]
    G --> K["Best Practice Violations"]
    H --> L["Linting Results"]
    I --> L
    J --> L
    K --> L
    L --> M["Editor Diagnostics"]
    L --> N["Terminal Reports"]
    L --> O["Automatic Fixes"]
    O --> P["Improved Code Quality"]
```

[ESLint](https://eslint.org/) identifies JavaScript and TypeScript coding problems through configurable rules.

Install:

```bash
npm install --save-dev eslint
```

Run:

```bash
npx eslint .
```

ESLint is primarily a linter, not a complete security scanner. Security-focused plugins can extend its capabilities.

Website: <https://eslint.org/>

### 🖆 Bandit

[Bandit](https://bandit.readthedocs.io/) analyzes Python source code for common security issues.

Example:

```bash
pip install bandit
bandit -r .
```

Website: <https://bandit.readthedocs.io/>

# 🗁 Static Analysis in JavaScript and TypeScript

JavaScript and TypeScript projects can use multiple analysis layers.

### 🖆 ESLint Configuration

Example:

```javascript
import js from "@eslint/js";
import tsParser from "@typescript-eslint/parser";
import tsPlugin from "@typescript-eslint/eslint-plugin";

export default [
    js.configs.recommended,
    {
        files: ["**/*.ts"],
        languageOptions: {
            parser: tsParser
        },
        plugins: {
            "@typescript-eslint": tsPlugin
        },
        rules: {
            "no-eval": "error",
            "no-implied-eval": "error",
            "no-new-func": "error",
            "no-debugger": "error"
        }
    }
];
```

This configuration includes basic JavaScript safety rules and TypeScript parsing.

For production projects, use compatible versions of ESLint and its plugins, and configure additional TypeScript-specific and security-focused rules.

### 🖆 TypeScript Type Checking

Run:

```bash
npx tsc --noEmit
```

This performs TypeScript type checking without generating JavaScript output.

A stricter TypeScript configuration can enable:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true
  }
}
```

These options help detect certain classes of programming mistakes.

However, TypeScript types are removed during compilation. External data still requires runtime validation.

### 🖆 Security-Focused Semgrep Scan

```bash
semgrep scan \
  --config p/security-audit \
  .
```

Use maintained rule sets appropriate to the project's languages and frameworks.

# 🗁 Static Analysis in CI/CD

Static analysis should run automatically when code is committed or submitted for review.

Example GitHub Actions workflow:

```yaml
name: Static Analysis

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  analysis:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: TypeScript checks
        run: npx tsc --noEmit

      - name: ESLint
        run: npx eslint .

      - name: Semgrep
        uses: semgrep/semgrep-action@v1
        with:
          config: p/security-audit
```

For production pipelines, pin third-party actions to reviewed immutable commit SHAs and review the security implications of the selected scanner configuration.

### 🖆 CI/CD Analysis Workflow

```mermaid
flowchart TD
    A[Developer Push] --> B[Checkout Source]
    B --> C[Install Dependencies]
    C --> D[Type Checking]
    D --> E[Linting]
    E --> F[SAST Scan]
    F --> G[Review Findings]
    G --> H{Security Gate Passed?}
    H -->|Yes| I[Continue Build]
    H -->|No| J[Block or Review]
    J --> K[Fix Vulnerabilities]
    K --> D
```

### 🖆 Quality Gates

A quality gate defines conditions that must be satisfied before code can proceed through the development pipeline.

Example conditions:

* No new critical security findings.
* No unresolved high-severity vulnerabilities without approved exceptions.
* Type checking passes.
* Required linting rules pass.
* Security-sensitive code receives review.

Quality gates should use documented severity thresholds and exception policies.

# 🗁 False Positives and False Negatives

Static analysis is valuable, but its results require interpretation.

### 🖆 False Positive

A false positive occurs when a tool reports a potential vulnerability that does not represent an actual security issue.

Example:

A scanner flags a database query because it sees a variable in the query construction, but the variable is actually handled through a safe parameterized-query abstraction.

### 🖆 False Negative

A false negative occurs when an actual vulnerability is not detected by the analysis tool.

Possible reasons include:

* Unsupported language features.
* Incomplete data-flow modeling.
* Missing security rules.
* Complex application behavior.
* External dependencies.
* Dynamic execution paths.

### 🖆 Managing Findings

* Validate findings before remediation.
* Understand the data flow.
* Inspect the relevant code.
* Check whether an effective security control exists.
* Document accepted exceptions.
* Review suppressed findings periodically.
* Use multiple testing techniques.

Never assume that a clean static analysis report proves an application is secure.

# 🗁 Static Analysis Limitations

Static analysis cannot fully determine every runtime condition or application behavior.

Important limitations include:

### 🖆 Runtime Configuration

Static analysis may not understand the complete production environment, deployment configuration, or runtime permissions.

### 🖆 External Dependencies

Some vulnerabilities originate inside third-party libraries or external services.

Use Software Composition Analysis alongside source-code analysis.

### 🖆 Business Logic

Complex authorization and business workflow weaknesses may require manual testing and application-specific reasoning.

### 🖆 Dynamic Execution

Applications using dynamic code generation, reflection, or runtime-loaded modules can be difficult to analyze completely.

### 🖆 Incomplete Coverage

A tool may not support every language feature, framework, or dependency.

Use static analysis as one layer of a broader security testing strategy.

# 🗁 Static Analysis Best Practices

* Integrate static analysis into the development lifecycle.
* Run scans automatically during pull requests.
* Use maintained and relevant security rules.
* Enable strict language and compiler checks.
* Review findings instead of blindly suppressing them.
* Prioritize security vulnerabilities according to risk.
* Combine SAST with dependency scanning and DAST.
* Protect scanner credentials and CI/CD permissions.
* Maintain documented exception policies.
* Retest code after remediation.
* Keep analysis tools and rule sets updated.
* Train developers to understand common findings.
* Apply security review to sensitive code changes.
* Monitor trends in security findings across releases.

# 🗁 Static Analysis Review Checklist

* [ ] Static analysis tools are configured for the project.
* [ ] Source code is scanned regularly.
* [ ] Security-focused rules are enabled.
* [ ] Type checking and linting are integrated.
* [ ] Pull requests trigger automated analysis.
* [ ] Hardcoded secrets are detected.
* [ ] Injection risks are evaluated.
* [ ] Insecure cryptographic patterns are identified.
* [ ] Unsafe file and command operations are reviewed.
* [ ] Findings are validated and prioritized.
* [ ] False positives are documented.
* [ ] Suppressed findings are periodically reviewed.
* [ ] Security quality gates are configured.
* [ ] Remediated vulnerabilities are retested.
* [ ] Analysis coverage and limitations are understood.

# 🗁 Conclusion

Static analysis is an important security engineering practice that identifies potentially unsafe code before application execution.

By examining source code, syntax structures, control flow, and data flow, static analysis tools can detect many programming defects and security vulnerabilities early in the development lifecycle.

Tools such as Semgrep, CodeQL, SonarQube, ESLint, and Bandit provide different forms of code analysis.

A strong development process combines static analysis with secure code review, dependency scanning, dynamic testing, and continuous security monitoring.
