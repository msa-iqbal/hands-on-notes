# Node.js Exit Codes

Exit codes are numeric values returned by a process when it terminates.

They communicate whether a program completed successfully or encountered a failure.

Operating systems, shell scripts, process managers, CI/CD pipelines, and other applications use exit codes to determine the outcome of an executed program.

Node.js provides several ways to control and inspect exit codes.

Understanding exit codes is important when building:

* Command-line applications.
* Backend services.
* Automation scripts.
* Build tools.
* Deployment pipelines.
* Background workers.
* Process-management systems.

# 🗁 What Is an Exit Code?

An exit code is a numeric status returned by a process when it finishes execution.

By convention:

* `0` means successful execution.
* A non-zero value indicates an error or unsuccessful execution.

For example:

```javascript
console.log("Application completed");

process.exitCode = 0;
```

The application completes successfully and returns exit code `0`.

A failure can return a non-zero code:

```javascript
console.error("Application failed");

process.exitCode = 1;
```

The process exits with code `1` after its remaining work has completed.

# 🗁 Why Exit Codes Matter

Exit codes allow external systems to determine whether an application succeeded.

Consider a shell script that executes a Node.js program:

```bash
node build.js

if [ $? -eq 0 ]; then
  echo "Build successful"
else
  echo "Build failed"
fi
```

The shell checks the exit status of the previous command.

This makes it possible to automate decisions based on application results.

Exit codes are especially useful in CI/CD pipelines.

For example:

```text
Run tests
   |
   v
Check exit code
   |
   +---- 0 ------> Continue deployment
   |
   +---- Non-zero -> Stop pipeline
```

# 🗁 Understanding process.exitCode

The `process.exitCode` property specifies the exit code Node.js will use when the process exits naturally.

Example:

```javascript
console.log("Starting application");

process.exitCode = 1;

console.log("Finishing application");
```

Output:

```text
Starting application
Finishing application
```

The process eventually exits with code `1`.

Setting `process.exitCode` does not immediately terminate the process.

Node.js continues processing pending work and exits when the event loop has no more work to perform.

This makes `process.exitCode` the preferred option when an application needs to report failure without abruptly terminating.

# 🗁 Understanding process.exit()

The `process.exit()` method terminates the process immediately.

Example:

```javascript
console.log("Starting application");

process.exit(1);

console.log("This line will not execute");
```

The second message is not printed because the process terminates immediately.

General syntax:

```javascript
process.exit(code);
```

Examples:

```javascript
process.exit(0);
```

```javascript
process.exit(1);
```

Use `process.exit()` only when immediate termination is intentional.

It can interrupt:

* Pending asynchronous operations.
* Buffered standard output.
* Buffered standard error.
* Resource cleanup.
* Active application tasks.

For ordinary success or failure reporting, prefer `process.exitCode`.

# 🗁 process.exitCode vs process.exit()

Both APIs control the process exit status, but their behavior differs.

| Feature | `process.exitCode` | `process.exit()` |
| --- | --- | --- |
| Purpose | Sets the eventual exit code | Terminates the process |
| Immediate termination | No | Yes |
| Allows pending work to finish | Yes | No |
| Allows normal event-loop completion | Yes | No |
| Suitable for ordinary error reporting | Yes | Usually not |
| Suitable for intentional immediate termination | No | Yes |

Example using `process.exitCode`:

```javascript
async function main() {
  try {
    await performTask();

    console.log("Task completed");
  } catch (error) {
    console.error("Task failed:", error);

    process.exitCode = 1;
  }
}

await main();
```

This allows the asynchronous task and error handling to complete before the process exits.

# 🗁 Common Exit Code Conventions

The following values are commonly used by applications.

| Exit Code | Meaning |
| --- | --- |
| `0` | Successful execution |
| `1` | General error |
| `2` | Incorrect command usage |
| `126` | Command found but cannot be executed in common Unix shells |
| `127` | Command not found in common Unix shells |
| `128` | Common shell convention indicating termination by a signal, plus signal number |
| `130` | Common shell convention for termination by `SIGINT` |
| `143` | Common shell convention for termination by `SIGTERM` |

These values are conventions rather than a universal Node.js error-code standard.

Applications can define their own exit-code meanings.

Avoid assuming that every operating system or process manager interprets all non-zero values identically.

# 🗁 Understanding the Default Exit Code

When a Node.js application completes normally without explicitly setting an exit code, its exit status is generally `0`.

Example:

```javascript
console.log("Hello from Node.js");
```

Run:

```bash
node app.js
```

Check the result in Linux or macOS:

```bash
echo $?
```

Check the result in Windows PowerShell:

```powershell
$LASTEXITCODE
```

Check the result in Windows Command Prompt:

```cmd
echo %ERRORLEVEL%
```

If the application finishes successfully, the result is normally:

```text
0
```

# 🗁 Setting a Custom Exit Code

An application can use different exit codes for different failure categories.

Example:

```javascript
const user = null;

if (!user) {
  console.error("User not found");

  process.exitCode = 2;
}
```

Another example:

```javascript
const databaseConnected = false;

if (!databaseConnected) {
  console.error("Database connection failed");

  process.exitCode = 3;
}
```

A project can define its own exit-code constants.

```javascript
export const EXIT_CODES = {
  SUCCESS: 0,
  GENERAL_ERROR: 1,
  INVALID_ARGUMENTS: 2,
  DATABASE_ERROR: 3,
  CONFIGURATION_ERROR: 4,
};
```

Usage:

```javascript
import { EXIT_CODES } from "./exit-codes.js";

process.exitCode = EXIT_CODES.DATABASE_ERROR;
```

Named constants make exit-code behavior easier to understand and maintain.

# 🗁 Handling Command-Line Application Errors

A command-line application should return meaningful exit codes.

Example:

```javascript
async function main() {
  const command = process.argv[2];

  if (!command) {
    console.error("Error: Command is required");

    process.exitCode = 2;

    return;
  }

  if (command === "build") {
    console.log("Building application...");

    return;
  }

  if (command === "test") {
    console.log("Running tests...");

    return;
  }

  console.error(`Unknown command: ${command}`);

  process.exitCode = 2;
}

await main();
```

Run:

```bash
node app.js build
```

Successful output:

```text
Building application...
```

Run:

```bash
node app.js unknown
```

Output:

```text
Unknown command: unknown
```

The application exits with code `2`.

# 🗁 Handling Asynchronous Errors

Asynchronous applications should handle errors and set an appropriate exit code.

Example:

```javascript
async function main() {
  try {
    const response = await fetch(
      "https://example.com/api"
    );

    if (!response.ok) {
      throw new Error(
        `Request failed: ${response.status}`
      );
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.error("Application error:", error);

    process.exitCode = 1;
  }
}

await main();
```

This approach:

* Handles the rejected operation.
* Reports the error.
* Sets a failure exit code.
* Allows the application to finish naturally.

Do not leave rejected Promises unhandled merely to produce a non-zero exit status.

# 🗁 Exit Codes in Child Processes

Node.js applications frequently execute other programs using child processes.

The parent process can inspect the child's exit code.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", ["worker.js"], {
  stdio: "inherit",
});

child.on("exit", (code, signal) => {
  console.log("Exit code:", code);

  console.log("Signal:", signal);
});
```

The `exit` event provides:

* `code`: The child's exit code, or `null` if it was terminated by a signal.
* `signal`: The signal that terminated the child, or `null` if it exited normally.

This information helps a parent process determine whether a worker completed successfully.

# 🗁 Understanding Child Process Close Events

Child processes also expose a `close` event.

Example:

```javascript
child.on("close", (code, signal) => {
  console.log("Child process closed");

  console.log({
    code,
    signal,
  });
});
```

The `close` event is emitted after the child process has ended and its associated standard I/O streams have closed.

The distinction is important:

| Event | Meaning |
| --- | --- |
| `exit` | The child process has terminated |
| `close` | The child process has terminated and its associated stdio streams have closed |

For applications that depend on fully collected child-process output, the `close` event can be particularly useful.

# 🗁 Exit Codes in Shell Scripts

Shell scripts use exit codes to control execution flow.

Example:

```bash
#!/bin/bash

node build.js

if [ $? -ne 0 ]; then
  echo "Build failed"

  exit 1
fi

echo "Build successful"
```

The special variable `$?` contains the exit status of the most recently executed command.

You can also use `&&` and `||`:

```bash
node build.js && echo "Build successful"
```

This executes the success message only when the build command exits with code `0`.

Example:

```bash
node build.js || echo "Build failed"
```

This executes the failure message when the build command returns a non-zero exit code.

# 🗁 Exit Codes in CI/CD Pipelines

CI/CD platforms use exit codes to determine whether automated jobs succeed or fail.

For example, a test script might execute:

```json
{
  "scripts": {
    "test": "node --test",
    "build": "node build.js"
  }
}
```

A CI pipeline can execute:

```bash
npm test

npm run build
```

If the test command exits with a non-zero code, the pipeline can stop and report a failure.

Typical workflow:

```text
Install dependencies
        |
        v
Run automated tests
        |
        v
Check exit code
        |
        +---- Failure ----> Stop pipeline
        |
        +---- Success ----> Build application
                                |
                                v
                          Deploy application
```

Meaningful exit codes make automated workflows more reliable.

# 🗁 Exit Codes and Process Signals

A process can terminate because it receives a signal.

On many Unix-like systems, shells conventionally represent signal-based termination using an exit status of `128 + signal number`.

Examples:

| Signal | Common Signal Number | Common Shell Exit Status |
| --- | ---: | ---: |
| `SIGHUP` | 1 | 129 |
| `SIGINT` | 2 | 130 |
| `SIGKILL` | 9 | 137 |
| `SIGTERM` | 15 | 143 |

These are common Unix shell conventions.

The exact representation can vary by operating system and process-management environment.

In Node.js child-process APIs, inspect both `code` and `signal` instead of assuming every termination is represented by a numeric exit code.

# 🗁 Exit Codes and Error Handling Strategy

Exit codes should represent the outcome of an application, not replace detailed error handling.

A useful approach is:

* Catch recoverable errors where they occur.
* Provide meaningful error messages.
* Record diagnostic information.
* Set a non-zero exit code when the overall task fails.
* Allow pending cleanup operations to complete.
* Terminate naturally when possible.

Example:

```javascript
async function main() {
  try {
    await connectDatabase();

    await startApplication();

    console.log("Application started");
  } catch (error) {
    console.error("Startup failed:", error);

    process.exitCode = 1;
  }
}

await main();
```

For long-running server applications, startup failure and runtime shutdown should be handled according to the application's lifecycle design.

# 🗁 Testing Exit Codes

You can verify exit codes from the terminal.

Example:

```javascript
// success.js

console.log("Operation successful");

process.exitCode = 0;
```

Run:

```bash
node success.js

echo $?
```

For a failure:

```javascript
// failure.js

console.error("Operation failed");

process.exitCode = 1;
```

Run:

```bash
node failure.js

echo $?
```

On Windows PowerShell:

```powershell
node failure.js

$LASTEXITCODE
```

You can also test exit codes programmatically using Node.js's test runner and child-process APIs.

Example:

```javascript
import test from "node:test";
import assert from "node:assert/strict";
import { spawnSync } from "node:child_process";

test("application exits successfully", () => {
  const result = spawnSync(
    process.execPath,
    ["success.js"],
    {
      encoding: "utf8",
    }
  );

  assert.equal(result.status, 0);
});
```

This verifies that the application exits with the expected status.

# 🗁 Best Practices

* Use exit code `0` for successful completion.
* Use non-zero exit codes for failures.
* Define consistent exit-code conventions for CLI applications.
* Prefer `process.exitCode` over immediate process termination.
* Use `process.exit()` only when immediate termination is intentional.
* Handle asynchronous errors before setting the final exit status.
* Do not expose sensitive information in error messages.
* Log enough diagnostic information to investigate failures.
* Inspect both `code` and `signal` when monitoring child processes.
* Use exit codes to communicate results to shell scripts and CI/CD systems.
* Avoid assigning arbitrary exit codes without documenting their meaning.
* Test success and failure exit paths.
* Do not confuse an exit code with a JavaScript exception or an HTTP status code.

# 🗁 Practical Exercises

* Create a Node.js application that exits successfully.
* Create an application that exits with code `1`.
* Set a custom exit code using `process.exitCode`.
* Compare `process.exit()` and `process.exitCode`.
* Build a CLI application with separate exit codes for invalid commands and execution failures.
* Create named constants for application exit codes.
* Handle an asynchronous error and return a non-zero exit code.
* Execute a Node.js script from a shell script and inspect its exit status.
* Use `&&` and `||` to control shell execution.
* Spawn a child process and inspect its exit code.
* Compare child-process `exit` and `close` events.
* Simulate a child process terminated by a signal.
* Create a test that verifies an application's exit code.
* Build a small CLI utility that returns meaningful exit codes for different outcomes.

# 🗁 Key Takeaways

* Exit codes communicate the result of process execution.
* Exit code `0` conventionally indicates success.
* Non-zero exit codes conventionally indicate failure.
* `process.exitCode` sets the eventual exit status.
* `process.exit()` terminates the process immediately.
* `process.exitCode` is generally preferable for ordinary error reporting.
* Shell scripts and CI/CD pipelines use exit codes to control execution.
* Child-process events provide exit codes and termination signals.
* Signal-based termination is distinct from normal process completion.
* Consistent exit-code conventions improve automation, debugging, and application reliability.
