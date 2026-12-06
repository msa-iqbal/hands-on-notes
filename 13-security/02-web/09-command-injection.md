# Command Injection

Command Injection is a security vulnerability that occurs when an application executes operating system commands using untrusted input without proper separation, validation, or restrictions.

An attacker may manipulate application input so that the operating system executes unintended commands.

Command injection is particularly dangerous because application processes often run with filesystem permissions, environment variables, network access, and operating-system privileges.

A successful attack may result in:

* Unauthorized command execution.
* Sensitive file disclosure.
* Modification or deletion of files.
* Access to environment variables.
* Unauthorized access to internal resources.
* Application or system compromise.

The most effective prevention is to avoid invoking operating-system commands when an application-level API can perform the required operation.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand command injection.
* Identify vulnerable command execution patterns.
* Distinguish command injection from code injection.
* Understand shell interpretation and command chaining.
* Use safe process execution APIs.
* Validate command arguments.
* Apply least-privilege execution.
* Implement secure command execution in Node.js.
* Test command injection defenses.

# 🗁 Understanding Command Injection

Applications sometimes need to execute operating-system commands.

Examples include:

* Processing images.
* Compressing files.
* Generating reports.
* Running maintenance scripts.
* Executing backup utilities.
* Managing system processes.
* Converting document formats.

A vulnerability occurs when untrusted input is incorporated into a command in a way that allows the input to alter the intended command structure.

### 🖆 Normal Command Execution

An application executes a predefined operation using trusted arguments.

```mermaid id="w1n8ua"
flowchart TD
    A["User Input"] --> B["Application Validation"]
    B --> C["Trusted Operation"]
    C --> D["Operating System Process"]
    D --> E["Expected Result"]
```

### 🖆 Vulnerable Command Execution

An application constructs a shell command using untrusted input.

```mermaid id="n6ty8m"
flowchart TD
    A["User Input"] --> B["Unsafe Command Construction"]
    B --> C["Shell Interpretation"]
    C --> D["Unintended Command Execution"]
    D --> E["Potential System Compromise"]
```

The key security issue is allowing untrusted data to influence command interpretation rather than treating it strictly as data.

# 🗁 How Command Injection Works

Operating systems provide mechanisms for executing programs.

When an application invokes a shell, the shell interprets special characters and syntax.

Depending on the shell, these features may include:

* Command separators.
* Pipelines.
* Variable expansion.
* Command substitution.
* Redirection.
* Quoting and escaping.
* Environment variable expansion.

If untrusted input is inserted into a shell command, characters that were intended as ordinary input may become executable syntax.

### 🖆 Shell Interpretation

Consider this vulnerable Node.js example:

```javascript
import { exec } from "node:child_process";

function checkFile(filename) {
  exec(`file ${filename}`, (error, stdout) => {
    if (error) {
      console.error(error);
      return;
    }

    console.log(stdout);
  });
}
```

The application builds a shell command by concatenating a filename into a command string.

The application assumes that `filename` is only a filename.

However, the shell interprets the complete command string according to its syntax.

This creates a command injection risk.

### 🖆 Important Distinction

The vulnerability is not caused simply by using Node.js or by executing a process.

It arises when untrusted input can change the meaning or structure of the command being executed.

# 🗁 Command Injection vs Code Injection

These vulnerabilities are related but involve different execution environments.

| Characteristic | Command Injection | Code Injection |
|---|---|---|
| Target | Operating-system command interpreter | Application language runtime |
| Execution | OS commands or processes | Injected application code |
| Common Cause | Unsafe shell command construction | Unsafe evaluation of input as code |
| Example API | Shell execution functions | `eval()` or dynamic code evaluation |
| Main Defense | Avoid shell interpretation and validate arguments | Avoid evaluating untrusted code |

Both vulnerabilities occur when untrusted input is treated as executable instructions.

# 🗁 Common Command Injection Entry Points

### 🖆 File Processing

Applications may invoke external tools to:

* Convert images.
* Compress files.
* Extract archives.
* Generate thumbnails.
* Inspect documents.

### 🖆 Network Diagnostics

Administrative interfaces sometimes execute diagnostic commands to check network connectivity.

User-controlled hostnames or addresses must be validated before being passed to any process.

### 🖆 Backup and Maintenance

Applications may invoke backup utilities, cleanup scripts, or maintenance processes.

Untrusted values must not be incorporated into shell command strings.

### 🖆 Report Generation

Applications may invoke document conversion or reporting utilities.

Use predefined operations and strictly controlled arguments.

### 🖆 System Administration Interfaces

An administrative feature that allows users to select operating-system operations requires particularly strict authorization and input handling.

Never expose unrestricted shell execution through a web interface.

# 🗁 Command Injection Types

### 🖆 Direct Command Injection

Direct command injection occurs when the application returns output from an unintended command to the user.

The response may expose:

* Command output.
* Error messages.
* Filesystem information.
* System configuration.
* Environment details.

### 🖆 Blind Command Injection

Blind command injection occurs when the application executes an unintended command but does not return its output directly.

The impact may still be observable through:

* Unexpected application delays.
* Changes to application behavior.
* Unexpected files or system changes.
* Logs and monitoring events.
* Other controlled indicators.

The absence of command output does not mean command injection is impossible.

### 🖆 Argument Injection

Argument injection occurs when untrusted input changes how a legitimate program interprets its arguments, even without shell metacharacters.

For example, an attacker-controlled value may be interpreted as an option rather than as a filename.

This can cause unintended program behavior.

Preventing shell interpretation does not automatically prevent argument injection.

# 🗁 Dangerous Node.js Process APIs

Node.js provides several APIs for creating child processes.

Understanding their differences is essential.

### 🖆 exec()

`exec()` executes a command through a shell.

Example:

```javascript
import { exec } from "node:child_process";

exec("some-command", callback);
```

Because a shell interprets the command string, incorporating untrusted input into it is dangerous.

Avoid constructing `exec()` command strings using user-controlled values.

### 🖆 execSync()

`execSync()` also executes commands through a shell, but it blocks the Node.js event loop until execution completes.

Example:

```javascript
import { execSync } from "node:child_process";

const output = execSync("some-command");
```

It has the same shell injection concerns as `exec()` and introduces additional availability risks through synchronous execution.

### 🖆 spawn()

`spawn()` starts a process and accepts arguments separately.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "some-program",
  ["--version"],
  {
    shell: false
  }
);
```

With `shell: false`, the arguments are passed to the program without shell parsing.

This is generally safer than constructing shell command strings.

However, the target program still interprets its own arguments.

### 🖆 execFile()

`execFile()` executes a specified executable directly without using a shell by default.

Example:

```javascript
import { execFile } from "node:child_process";

execFile(
  "/usr/bin/file",
  ["example.png"],
  {
    timeout: 5000,
    maxBuffer: 1024 * 1024
  },
  (error, stdout) => {
    if (error) {
      console.error("Processing failed");
      return;
    }

    console.log(stdout);
  }
);
```

The executable and arguments are separate.

This reduces shell injection risk but does not eliminate other process execution risks.

# 🗁 Safer Process Execution

The strongest approach is to avoid executing shell commands when a native library or application API can accomplish the task.

If external programs are necessary, follow these principles:

* Use a fixed executable path.
* Use an argument array.
* Disable shell execution.
* Validate each argument.
* Restrict accepted values.
* Avoid user-controlled executable paths.
* Avoid user-controlled working directories.
* Set execution timeouts.
* Limit output buffers.
* Handle errors safely.
* Run with minimum operating-system privileges.

### 🖆 Example: Safe File Inspection

```javascript
import { execFile } from "node:child_process";
import { isAbsolute } from "node:path";

const allowedDirectory = "/srv/app/uploads";

function inspectFile(filePath) {
  if (!isAbsolute(filePath)) {
    throw new Error("Invalid file path");
  }

  if (!filePath.startsWith(`${allowedDirectory}/`)) {
    throw new Error("File is outside the allowed directory");
  }

  return new Promise((resolve, reject) => {
    execFile(
      "/usr/bin/file",
      ["--", filePath],
      {
        shell: false,
        timeout: 5000,
        maxBuffer: 1024 * 1024
      },
      (error, stdout) => {
        if (error) {
          return reject(new Error("File inspection failed"));
        }

        resolve(stdout.trim());
      }
    );
  });
}
```

This example demonstrates safer process invocation, but the path validation is illustrative and should be replaced with canonical path containment checks.

The `--` argument is useful for programs that support it because it indicates the end of command-line options.

Not every executable supports `--`.

# 🗁 Preventing Argument Injection

Using an argument array prevents shell parsing, but the called program may still interpret an argument as an option.

For example, a filename beginning with a hyphen might be interpreted as a command-line flag by some utilities.

### 🖆 Prevention Techniques

* Use `--` when the target program supports it.
* Restrict accepted input formats.
* Resolve filenames to trusted absolute paths.
* Use fixed executable paths.
* Avoid passing arbitrary options from users.
* Use application-level APIs instead of external utilities.
* Consult the target program's argument parsing documentation.

### 🖆 Avoid User-Controlled Executables

Never allow a request parameter to determine which executable the application runs.

Unsafe design:

```javascript
const executable = req.body.command;
```

Safer design:

```javascript
const operations = {
  inspect: "/usr/bin/file",
  compress: "/usr/bin/gzip"
};

const executable = operations[req.body.operation];
```

Even with a fixed executable allowlist, each operation needs its own argument validation and authorization.

# 🗁 Input Validation

Input validation should define exactly which values an application accepts.

For example, if an application accepts a hostname for a connectivity check, validate it using an appropriate hostname or IP address parser.

Do not rely exclusively on character removal or escaping.

### 🖆 Allowlist Validation

```javascript
function validateOperation(operation) {
  const allowedOperations = new Set([
    "inspect",
    "compress"
  ]);

  if (!allowedOperations.has(operation)) {
    throw new Error("Unsupported operation");
  }

  return operation;
}
```

### 🖆 Numeric Input Validation

```javascript
function validateProcessId(value) {
  const processId = Number(value);

  if (!Number.isSafeInteger(processId) || processId <= 0) {
    throw new Error("Invalid process ID");
  }

  return processId;
}
```

Validation should match the expected data type and business requirement.

# 🗁 Avoid Shell Command Construction

A common mistake is attempting to make an unsafe command safe through manual escaping.

For example:

```javascript
const command = `some-command "${userInput}"`;
```

Adding quotation marks does not reliably prevent command injection.

Shell syntax, quoting rules, platform differences, and encoding can make manual escaping error-prone.

Prefer APIs that accept an executable and a separate argument array.

### 🖆 Unsafe vs Safer Design

```javascript
// Unsafe: user input becomes part of a shell command.
exec(`some-command ${userInput}`);
```

```javascript
// Safer: executable and arguments are separate.
spawn(
  "/usr/bin/some-command",
  [validatedArgument],
  { shell: false }
);
```

The safer approach still requires validation of the target program's arguments.

# 🗁 Cross-Platform Considerations

Command execution differs between operating systems.

Important differences include:

* Windows command interpreters.
* Unix shells.
* Filesystem path conventions.
* Executable locations.
* Argument parsing.
* Environment variables.
* Process permissions.

Code that is safe on one platform may behave differently on another if it depends on shell interpretation.

### 🖆 Best Practices

* Avoid shell execution.
* Use platform-independent application APIs where possible.
* Use explicit executable paths.
* Validate arguments according to the target program.
* Test on every supported operating system.
* Avoid assuming that Unix command syntax works on Windows.

# 🗁 Process Permissions and Isolation

Even a correctly constructed command may cause harm if it runs with excessive privileges.

A web application should not execute external processes with unnecessary administrative permissions.

### 🖆 Least Privilege

Run application processes with only the permissions required.

For example:

* Use a dedicated operating-system user.
* Restrict filesystem access.
* Restrict write permissions.
* Limit network access.
* Avoid privileged accounts.
* Separate file-processing workloads from the main application.

### 🖆 Process Isolation

Consider executing complex or untrusted file-processing tasks inside isolated workers or containers.

Apply:

* CPU limits.
* Memory limits.
* Execution time limits.
* Filesystem restrictions.
* Network restrictions.
* Process-count limits.

Containerization is an additional isolation mechanism, not a substitute for secure process invocation.

# 🗁 Environment Variable Security

Child processes may inherit environment variables from their parent process.

These variables may contain:

* Database credentials.
* API keys.
* Access tokens.
* Internal configuration.
* Deployment secrets.

Passing the entire application environment to an external process may unnecessarily expose sensitive information.

### 🖆 Restrict the Environment

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "/usr/bin/some-tool",
  ["--version"],
  {
    shell: false,
    env: {
      PATH: "/usr/bin:/bin",
      LANG: "C"
    },
    stdio: ["ignore", "pipe", "pipe"]
  }
);
```

Provide only the environment variables required by the child process.

Do not expose application secrets unnecessarily.

# 🗁 Timeouts and Resource Limits

An external process may run indefinitely or generate excessive output.

This can exhaust server resources.

### 🖆 Execution Timeouts

Use a maximum execution duration.

### 🖆 Output Limits

For APIs such as `execFile()`, configure an appropriate `maxBuffer`.

For streaming APIs such as `spawn()`, consume output streams safely and enforce explicit output limits.

### 🖆 Process Management

* Handle process errors.
* Handle non-zero exit codes.
* Handle termination signals.
* Clean up child processes when necessary.
* Avoid leaving orphaned processes.
* Limit concurrent process execution.

# 🗁 Secure Command Execution Architecture

A secure process execution design should separate user input, operation selection, validation, and process execution.

```mermaid id="m2u9ep"
flowchart TD
    A["Authenticated Request"] --> B["Authorization"]
    B --> C["Validate Operation"]
    C --> D["Validate Arguments"]
    D --> E["Select Fixed Executable"]
    E --> F["Execute Without Shell"]
    F --> G["Apply Timeout and Resource Limits"]
    G --> H["Process Result"]
    H --> I["Return Safe Response"]
```

The application should never treat arbitrary user input as a command.

# 🗁 Command Injection in Web Applications

Command injection often appears in backend routes that execute operating-system utilities.

### 🖆 Vulnerable Express Route

```javascript
import express from "express";
import { exec } from "node:child_process";

const app = express();

app.get("/inspect", (req, res) => {
  const filename = req.query.filename;

  exec(`file ${filename}`, (error, stdout) => {
    if (error) {
      return res.status(500).json({
        message: "Inspection failed"
      });
    }

    res.json({
      result: stdout
    });
  });
});
```

The route incorporates a request parameter directly into a shell command.

### 🖆 Safer Route Design

```javascript
import express from "express";
import { execFile } from "node:child_process";

const app = express();

app.get("/inspect", requireAuthentication, (req, res) => {
  const filename = req.query.filename;

  if (
    typeof filename !== "string" ||
    !/^[a-zA-Z0-9_-]+\.(jpg|png|pdf)$/.test(filename)
  ) {
    return res.status(400).json({
      message: "Invalid filename"
    });
  }

  const fullPath = `/srv/app/uploads/${filename}`;

  execFile(
    "/usr/bin/file",
    ["--", fullPath],
    {
      shell: false,
      timeout: 5000,
      maxBuffer: 1024 * 1024
    },
    (error, stdout) => {
      if (error) {
        return res.status(500).json({
          message: "Inspection failed"
        });
      }

      return res.json({
        result: stdout.trim()
      });
    }
  );
});
```

This example demonstrates:

* Authentication.
* Input type validation.
* A restricted filename format.
* A fixed executable.
* Separate command arguments.
* Disabled shell execution.
* Time and output limits.

For production, also verify that the resolved filesystem path remains inside the intended upload directory, and ensure the selected file is authorized for the requesting user.

# 🗁 Command Injection Detection

Command injection vulnerabilities can be detected through source-code review, static analysis, and authorized dynamic testing.

### 🖆 Source Code Review

Search for process execution APIs and inspect how arguments are constructed.

Node.js APIs to review include:

* `exec()`
* `execSync()`
* `spawn()`
* `spawnSync()`
* `execFile()`
* `execFileSync()`

Pay special attention to:

* Template literals.
* String concatenation.
* Request parameters.
* Uploaded filenames.
* Environment variables.
* User-controlled executable paths.
* User-controlled working directories.

### 🖆 Static Analysis

Useful tools include:

| Tool | Purpose |
|---|---|
| Semgrep | Detect insecure command construction |
| CodeQL | Identify data flows into process execution |
| ESLint | Enforce selected coding rules |
| SonarQube | Identify security and code-quality issues |
| npm audit | Identify known dependency vulnerabilities |

### 🖆 Dynamic Testing

In an authorized test environment:

1. Identify endpoints that trigger external processes.
2. Trace request parameters to process execution.
3. Verify that invalid arguments are rejected.
4. Confirm that shell interpretation is disabled.
5. Check timeout and output limits.
6. Review application and process logs.
7. Confirm that execution occurs with restricted permissions.

Use harmless controlled test cases rather than executing destructive system commands.

# 🗁 Common Command Injection Prevention Mistakes

### 🖆 Using Shell Escaping as the Primary Defense

Manual escaping is difficult to implement correctly across different shells.

Avoid shell execution instead.

### 🖆 Assuming spawn() Automatically Solves Everything

`spawn()` can still be unsafe if shell execution is enabled or if the target program interprets untrusted arguments as options.

Use `shell: false` and validate arguments.

### 🖆 Trusting Input Validation Alone

A valid string can still have an unintended meaning to the target executable.

Use fixed operations and carefully controlled argument arrays.

### 🖆 Allowing Arbitrary Executable Paths

An attacker may influence which program the application launches.

Use fixed executable paths and predefined operations.

### 🖆 Running Processes as Root

Excessive privileges increase the impact of a vulnerability.

Use dedicated low-privilege service accounts.

### 🖆 Ignoring Child Process Resource Consumption

A process may hang, consume excessive memory, or generate unlimited output.

Use timeouts, output limits, concurrency limits, and process isolation.

### 🖆 Exposing Environment Variables

Child processes may inherit sensitive application configuration.

Provide a minimal environment.

# 🗁 Command Injection Security Checklist

* [ ] Avoid shell commands when native APIs are available.
* [ ] Never concatenate untrusted input into shell command strings.
* [ ] Prefer `execFile()` or `spawn()` with separate arguments.
* [ ] Set `shell: false` where applicable.
* [ ] Use fixed executable paths.
* [ ] Validate each argument according to its purpose.
* [ ] Prevent argument injection.
* [ ] Restrict user-controlled file paths.
* [ ] Apply filesystem containment checks.
* [ ] Set process execution timeouts.
* [ ] Limit process output.
* [ ] Restrict concurrent processes.
* [ ] Use least-privilege operating-system accounts.
* [ ] Restrict child-process environment variables.
* [ ] Isolate complex file-processing tasks.
* [ ] Monitor process execution.
* [ ] Keep external utilities and dependencies updated.

# 🗁 Practical Exercises

### 🖆 Exercise: Review Vulnerable Node.js Code

Create a test Express endpoint that invokes an external utility.

Requirements:

* Identify unsafe command construction.
* Explain why shell interpretation is dangerous.
* Replace string-based execution with separate arguments.
* Add input validation.
* Add execution timeouts.
* Verify that shell execution is disabled.

### 🖆 Exercise: Build a Secure File Inspection Service

Create an API that inspects uploaded files using an external utility.

Requirements:

* Authenticate users.
* Restrict file access to an approved directory.
* Use a fixed executable path.
* Generate server-controlled file paths.
* Use separate process arguments.
* Set output and time limits.
* Run under a restricted operating-system account.

### 🖆 Exercise: Implement an Operation Allowlist

Create a backend service that supports predefined operations.

Requirements:

* Accept operation identifiers rather than command strings.
* Map identifiers to fixed executables.
* Define separate argument validation for each operation.
* Reject unknown operations.
* Enforce authorization.
* Log execution results safely.

### 🖆 Exercise: Add Static Security Checks

Configure a security analysis tool to detect unsafe process execution.

Requirements:

* Identify shell-based execution.
* Detect request data flowing into command strings.
* Review false positives.
* Add secure coding rules.
* Integrate checks into CI.

# 🗁 Key Takeaways

* Command injection occurs when untrusted input changes operating-system command execution.
* Shell interpretation creates significant injection risks.
* `exec()` and `execSync()` execute commands through a shell.
* `spawn()` and `execFile()` can avoid shell parsing when configured appropriately.
* Separate executable paths from argument arrays.
* Prevent argument injection even when shell execution is disabled.
* Validate input using strict allowlists.
* Avoid user-controlled executable paths.
* Apply least-privilege permissions and process isolation.
* Restrict environment variables, execution time, and output size.
* Prefer application-level APIs over operating-system commands.

# 🗁 Further Reading

* [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
* [OWASP Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
* [Node.js Child Process Documentation](https://nodejs.org/api/child_process.html)
* [Node.js Process Documentation](https://nodejs.org/api/process.html)
* [CWE-78: Improper Neutralization of Special Elements used in an OS Command](https://cwe.mitre.org/data/definitions/78.html)
* [CWE-88: Argument Injection or Modification](https://cwe.mitre.org/data/definitions/88.html)
* [Semgrep Documentation](https://semgrep.dev/docs/)
* [CodeQL Documentation](https://codeql.github.com/docs/)
