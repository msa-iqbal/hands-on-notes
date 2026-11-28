# Node.js Child Process Module

The Node.js Child Process module allows a Node.js application to create and manage external processes.

A child process is an independent operating-system process started by another process.

Node.js applications use child processes to execute system commands, run external programs, perform CPU-intensive operations, and communicate with other applications.

Common use cases include:

* Executing operating-system commands.
* Running shell scripts.
* Starting external applications.
* Running background tasks.
* Executing build tools.
* Processing files using external utilities.
* Running separate Node.js applications.
* Delegating CPU-intensive work to another process.
* Communicating between Node.js processes.

The `node:child_process` module provides several APIs for managing child processes.

# 🗁 What Is a Child Process?

A process is an instance of a running program managed by the operating system.

When a Node.js application starts another program, the operating system creates a separate process.

For example, a Node.js application can execute a command such as `git status`.

```text
Node.js Application
        |
        | Create Child Process
        v
   Child Process
        |
        v
    Git Command
        |
        v
  Command Output
        |
        v
Node.js Application
```

The parent process can communicate with the child process through standard input, standard output, standard error, signals, and inter-process communication channels.

# 🗁 Why Child Processes Are Important

Node.js is designed around an event-driven, non-blocking architecture.

However, some tasks require external programs or additional operating-system processes.

Child processes make it possible to delegate these tasks without implementing everything inside the main application.

Important benefits include:

* Executing external programs.
* Separating workloads into independent processes.
* Running commands asynchronously.
* Integrating with existing system utilities.
* Isolating certain failures from the parent process.
* Communicating with other applications.
* Running separate Node.js scripts.
* Using multiple CPU cores through independent processes.

Child processes are particularly useful for backend automation, build systems, media processing, and application orchestration.

# 🗁 Importing the Child Process Module

The Child Process module is built into Node.js.

No external installation is required.

**ES Modules**

```javascript
import {
  spawn,
  exec,
  execFile,
  fork,
} from "node:child_process";
```

**CommonJS**

```javascript
const {
  spawn,
  exec,
  execFile,
  fork,
} = require("node:child_process");
```

Node.js provides several child-process APIs, each designed for a different execution pattern.

# 🗁 Child Process Methods

The most important methods are:

| Method | Purpose |
| --- | --- |
| `spawn()` | Starts a process and communicates through streams |
| `exec()` | Executes a command inside a shell |
| `execFile()` | Executes a program directly without a shell by default |
| `fork()` | Starts another Node.js process with an IPC channel |
| `spawnSync()` | Synchronously starts a process |
| `execSync()` | Synchronously executes a shell command |
| `execFileSync()` | Synchronously executes a program |

The asynchronous methods are generally preferable for server applications because synchronous child-process operations block the Node.js event loop.

# 🗁 spawn()

The `spawn()` method starts a new process and provides streams for communicating with it.

It is particularly useful when:

* The command produces large output.
* Output should be processed incrementally.
* The process runs for a long time.
* The application needs access to standard input.
* The application needs control over process execution.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", ["--version"]);

child.stdout.on("data", (data) => {
  console.log("Output:", data.toString());
});

child.stderr.on("data", (data) => {
  console.error("Error output:", data.toString());
});

child.on("close", (code) => {
  console.log("Process closed:", code);
});
```

Output:

```text
Output: v...
Process closed: 0
```

The actual version depends on the installed Node.js release.

The first argument specifies the executable, while the second argument contains its command-line arguments.

# 🗁 Understanding spawn() Arguments

The `spawn()` method accepts an executable, an argument array, and optional configuration.

```javascript
spawn(command, args, options);
```

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  [
    "-e",
    "console.log('Hello from child process')",
  ],
  {
    cwd: process.cwd(),
    env: process.env,
  }
);

child.stdout.on("data", (data) => {
  console.log(data.toString());
});
```

Important options include:

| Option | Description |
| --- | --- |
| `cwd` | Working directory of the child process |
| `env` | Environment variables |
| `stdio` | Configures standard input and output streams |
| `shell` | Runs the command through a shell when enabled |
| `detached` | Configures detached process behavior |
| `windowsHide` | Hides the child process console window on Windows |
| `timeout` | Configures a process timeout |
| `signal` | Provides an AbortSignal for cancellation |

The `shell` option is disabled by default for `spawn()`.

# 🗁 Process Arguments

Arguments should generally be supplied as an array instead of constructing a shell command string.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "--version",
]);

child.stdout.on("data", (data) => {
  console.log(data.toString());
});
```

This separates the executable from its arguments.

It also avoids unnecessary shell interpretation.

# 🗁 exec()

The `exec()` method executes a command inside a shell.

It is useful for short commands when the application needs the complete output after execution.

Example:

```javascript
import { exec } from "node:child_process";

exec("node --version", (error, stdout, stderr) => {
  if (error) {
    console.error("Execution failed:", error.message);
    return;
  }

  if (stderr) {
    console.error("Standard error:", stderr);
  }

  console.log("Output:", stdout);
});
```

The callback receives three arguments:

| Argument | Description |
| --- | --- |
| `error` | Execution error, if one occurred |
| `stdout` | Captured standard output |
| `stderr` | Captured standard error |

Unlike `spawn()`, `exec()` buffers command output before passing it to the callback.

The default maximum buffer size is limited. If the output exceeds `maxBuffer`, the child process is terminated and an error is reported.

For large or continuous output, prefer `spawn()`.

# 🗁 exec() with Options

The `exec()` method accepts configuration options.

Example:

```javascript
import { exec } from "node:child_process";

exec(
  "node --version",
  {
    cwd: process.cwd(),
    encoding: "utf8",
    timeout: 5000,
    maxBuffer: 1024 * 1024,
    windowsHide: true,
  },
  (error, stdout, stderr) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log(stdout);
  }
);
```

Important options include:

* `cwd`: Working directory.
* `env`: Environment variables.
* `encoding`: Output encoding.
* `timeout`: Maximum execution time.
* `maxBuffer`: Maximum captured output size.
* `shell`: Shell executable.
* `windowsHide`: Hides the console window on Windows.
* `signal`: AbortSignal for cancellation.

# 🗁 execFile()

The `execFile()` method executes an executable directly without creating a shell by default.

It is useful when you know the executable and want to pass arguments separately.

Example:

```javascript
import { execFile } from "node:child_process";

execFile(
  "node",
  ["--version"],
  (error, stdout, stderr) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log("Node.js version:", stdout);
  }
);
```

Unlike `exec()`, `execFile()` does not interpret the command through a shell by default.

This makes it a better choice when shell functionality is unnecessary.

# 🗁 execFile() with Arguments

You can pass multiple arguments to an executable.

Example:

```javascript
import { execFile } from "node:child_process";

execFile(
  "node",
  [
    "-e",
    "console.log(process.platform)",
  ],
  (error, stdout) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log(stdout);
  }
);
```

The argument array keeps each argument separate.

This avoids many command-injection risks associated with building shell command strings.

# 🗁 fork()

The `fork()` method starts a new Node.js process.

It is designed specifically for executing another Node.js script and provides an IPC communication channel by default.

IPC stands for Inter-Process Communication.

It allows the parent and child processes to exchange messages.

Example:

Parent file: `parent.js`

```javascript
import { fork } from "node:child_process";

const child = fork("./child.js");

child.on("message", (message) => {
  console.log("Message from child:", message);
});

child.send({
  type: "START",
  payload: "Hello Child",
});

child.on("close", (code) => {
  console.log("Child process closed:", code);
});
```

Child file: `child.js`

```javascript
process.on("message", (message) => {
  console.log("Message from parent:", message);

  process.send({
    type: "RESPONSE",
    payload: "Hello Parent",
  });
});
```

Run the parent:

```bash
node parent.js
```

The parent starts the child process and sends it a message.

The child receives the message and responds through the IPC channel.

# 🗁 Understanding IPC

IPC allows separate processes to communicate.

Node.js provides IPC through methods such as:

* `child.send()`
* `process.send()`
* `process.on("message")`

Example:

```javascript
child.send({
  event: "USER_CREATED",
  data: {
    id: 1,
    name: "John",
  },
});
```

The child receives the message:

```javascript
process.on("message", (message) => {
  if (message.event === "USER_CREATED") {
    console.log(message.data);
  }
});
```

Messages are serialized for communication.

Do not assume that ordinary JavaScript object identity, prototypes, functions, or shared object references are preserved across the IPC boundary.

# 🗁 Understanding Child Process Events

Child processes expose several events that describe their lifecycle.

| Event | Description |
| --- | --- |
| `spawn` | The process has been successfully spawned |
| `error` | The process could not be spawned, killed, or otherwise managed |
| `exit` | The process has exited |
| `close` | The process has ended and its standard I/O streams have closed |
| `disconnect` | The IPC channel has been disconnected |

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", ["--version"]);

child.on("spawn", () => {
  console.log("Process started");
});

child.on("error", (error) => {
  console.error("Process error:", error.message);
});

child.on("exit", (code, signal) => {
  console.log("Exit:", code, signal);
});

child.on("close", (code, signal) => {
  console.log("Close:", code, signal);
});
```

The `exit` event indicates that the process has terminated.

The `close` event occurs after the process has terminated and its associated standard I/O streams have closed.

A process can emit `exit` before `close`.

For most complete output-processing workflows, `close` is a useful lifecycle event.

# 🗁 Understanding Exit Codes

An exit code communicates whether a process completed successfully.

Common conventions include:

| Exit Code | Meaning |
| --- | --- |
| `0` | Successful completion |
| Non-zero | Failure or unsuccessful execution |
| `null` | Process terminated by a signal rather than a normal exit code |

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "-e",
  "process.exit(1)",
]);

child.on("close", (code, signal) => {
  console.log("Exit code:", code);
  console.log("Signal:", signal);
});
```

Output:

```text
Exit code: 1
Signal: null
```

The exact exit-code conventions depend on the executable.

# 🗁 Standard Input, Output, and Error

Every process has three standard communication streams.

| Stream | Description |
| --- | --- |
| `stdin` | Standard input |
| `stdout` | Standard output |
| `stderr` | Standard error |

In Node.js child processes, these are accessible through:

```javascript
child.stdin;

child.stdout;

child.stderr;
```

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "-e",
  "process.stdin.pipe(process.stdout)",
]);

child.stdout.on("data", (data) => {
  console.log("Child output:", data.toString());
});

child.stdin.write("Hello Child Process");

child.stdin.end();
```

The child reads input from standard input and writes it to standard output.

# 🗁 stdio Configuration

The `stdio` option controls how the child process handles its standard communication streams.

Common configurations include:

| Value | Description |
| --- | --- |
| `pipe` | Creates communication pipes |
| `inherit` | Uses the parent's corresponding standard streams |
| `ignore` | Discards the corresponding stream |
| `ipc` | Creates an IPC channel for supported child-process configurations |

Example using inherited output:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "--version",
], {
  stdio: "inherit",
});
```

The child process writes directly to the parent's terminal.

Example using ignored output:

```javascript
const child = spawn("node", [
  "--version",
], {
  stdio: "ignore",
});
```

The child process output is not captured through the parent's standard streams.

# 🗁 Running Commands with Environment Variables

A child process can receive environment variables through the `env` option.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  [
    "-e",
    "console.log(process.env.APP_ENV)",
  ],
  {
    env: {
      ...process.env,
      APP_ENV: "development",
    },
  }
);

child.stdout.on("data", (data) => {
  console.log(data.toString());
});
```

Output:

```text
development
```

Passing `process.env` preserves the parent's existing environment variables.

If you provide a completely new `env` object without spreading `process.env`, variables such as `PATH` may be missing. This can prevent the operating system from locating executables.

Environment variables should also be handled carefully because child processes may inherit sensitive values from their parent.

# 🗁 Setting the Working Directory

The `cwd` option determines the working directory of the child process.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "-e",
  "console.log(process.cwd())",
], {
  cwd: process.cwd(),
});

child.stdout.on("data", (data) => {
  console.log(data.toString());
});
```

The child process executes with the configured working directory.

This is useful when running commands inside specific project folders.

# 🗁 Killing a Child Process

The `kill()` method sends a signal to a child process.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", [
  "-e",
  "setInterval(() => console.log('Running'), 1000)",
]);

child.stdout.on("data", (data) => {
  console.log(data.toString());
});

setTimeout(() => {
  child.kill("SIGTERM");
}, 3000);
```

`SIGTERM` requests that the process terminate.

A process may handle the signal and perform cleanup before exiting.

Other commonly used signals include:

* `SIGINT`: Interrupt signal.
* `SIGTERM`: Termination request.
* `SIGKILL`: Forceful termination on platforms that support it.

Signal availability and behavior vary by operating system.

On Windows, signal handling differs from POSIX systems, and signals such as `SIGKILL` do not have the same native semantics.

Also, terminating a child process does not necessarily terminate every process it started. Managing process trees may require platform-specific process-group or job-object handling.

# 🗁 Process Timeouts

A child process may need to stop when it exceeds a maximum execution time.

Node.js supports timeout configuration for several child-process APIs.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  [
    "-e",
    "setInterval(() => {}, 1000)",
  ],
  {
    timeout: 3000,
  }
);

child.on("close", (code, signal) => {
  console.log("Process finished:", code, signal);
});
```

A timeout causes Node.js to attempt to terminate the child process.

The process may not stop immediately if it handles the termination signal or if operating-system behavior prevents immediate termination.

For more advanced cancellation workflows, an `AbortSignal` can also be supplied.

# 🗁 AbortSignal and Process Cancellation

Modern Node.js child-process APIs support cancellation through `AbortController`.

Example:

```javascript
import {
  spawn,
} from "node:child_process";

const controller = new AbortController();

const child = spawn(
  "node",
  [
    "-e",
    "setInterval(() => {}, 1000)",
  ],
  {
    signal: controller.signal,
  }
);

child.on("error", (error) => {
  console.error(error.message);
});

child.on("close", (code, signal) => {
  console.log("Process closed:", code, signal);
});

setTimeout(() => {
  controller.abort();
}, 3000);
```

Calling `abort()` requests cancellation of the child process.

When using this approach, handle the resulting process error and lifecycle events appropriately.

# 🗁 Synchronous Child Processes

Node.js also provides synchronous child-process methods.

Examples include:

* `spawnSync()`
* `execSync()`
* `execFileSync()`

These methods block the Node.js event loop until the child process finishes.

Example:

```javascript
import { execSync } from "node:child_process";

const output = execSync("node --version");

console.log(output.toString());
```

The application waits for the command to finish before continuing.

This can be useful in:

* Build scripts.
* Small command-line utilities.
* Startup scripts.
* Development automation.

Avoid synchronous child-process methods in request-handling paths of backend servers because they block other JavaScript execution on that event loop.

# 🗁 spawnSync()

The `spawnSync()` method starts a process and waits for it to complete.

Example:

```javascript
import { spawnSync } from "node:child_process";

const result = spawnSync(
  "node",
  ["--version"],
  {
    encoding: "utf8",
  }
);

if (result.error) {
  console.error(result.error.message);
} else {
  console.log(result.stdout);
}
```

The result contains properties such as:

* `status`: Exit code.
* `signal`: Terminating signal, if applicable.
* `stdout`: Captured standard output.
* `stderr`: Captured standard error.
* `error`: Spawn or execution error, if applicable.

# 🗁 execSync()

The `execSync()` method executes a command through a shell and returns the captured output.

Example:

```javascript
import { execSync } from "node:child_process";

try {
  const output = execSync("node --version", {
    encoding: "utf8",
  });

  console.log(output);
} catch (error) {
  console.error("Command failed:", error.message);
}
```

Because it executes shell commands, it requires particular care when handling dynamically supplied input.

# 🗁 execFileSync()

The `execFileSync()` method synchronously executes a program directly without using a shell by default.

Example:

```javascript
import { execFileSync } from "node:child_process";

try {
  const output = execFileSync(
    "node",
    ["--version"],
    {
      encoding: "utf8",
    }
  );

  console.log(output);
} catch (error) {
  console.error(error.message);
}
```

This is useful when a synchronous operation is required and shell interpretation is unnecessary.

# 🗁 Shell Command Execution

A shell is a program that interprets commands and provides features such as:

* Command chaining.
* Pipes.
* Redirection.
* Environment-variable expansion.
* Wildcard expansion.
* Shell scripting.

For example:

```bash
node --version && npm --version
```

This command uses shell syntax to execute two commands in sequence.

You can execute shell commands using `exec()`.

Example:

```javascript
import { exec } from "node:child_process";

exec(
  "node --version && npm --version",
  (error, stdout) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log(stdout);
  }
);
```

Shell syntax is useful, but it introduces additional complexity and security considerations.

# 🗁 Command Injection

Command injection occurs when untrusted input is interpreted as part of a shell command.

Consider this unsafe example:

```javascript
import { exec } from "node:child_process";

const filename = "report.txt";

exec(`cat ${filename}`);
```

If an attacker can control `filename`, they may inject additional shell commands.

For example, a malicious value could contain shell metacharacters that change the command's behavior.

A safer approach is to use `execFile()` or `spawn()` with a fixed executable and separate arguments.

Example:

```javascript
import { execFile } from "node:child_process";

const filename = "report.txt";

execFile(
  "cat",
  [filename],
  (error, stdout) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log(stdout);
  }
);
```

The shell is not involved by default.

However, arguments must still be validated according to the executable's expected behavior. A program may interpret certain arguments as options or special commands even without shell injection.

Important practices:

* Avoid building shell commands from user input.
* Prefer `spawn()` or `execFile()` with argument arrays.
* Keep executable paths controlled.
* Validate arguments against expected formats.
* Avoid enabling the `shell` option unnecessarily.
* Restrict filesystem and process permissions.
* Never assume shell escaping alone makes arbitrary input safe.

# 🗁 Running External Programs

A common use case is executing an external utility.

For example, a Node.js application may execute Git.

```javascript
import { spawn } from "node:child_process";

const git = spawn("git", [
  "status",
  "--short",
]);

git.stdout.on("data", (data) => {
  console.log(data.toString());
});

git.stderr.on("data", (data) => {
  console.error(data.toString());
});

git.on("close", (code) => {
  console.log("Git finished:", code);
});
```

This approach can integrate Node.js applications with existing command-line tools.

The executable must be installed and available through the configured executable path.

# 🗁 Running Another Node.js Script

You can use `fork()` to execute another JavaScript file as an independent Node.js process.

Parent file: `parent.js`

```javascript
import { fork } from "node:child_process";

const worker = fork("./worker.js");

worker.send({
  task: "calculate",
  numbers: [10, 20, 30],
});

worker.on("message", (result) => {
  console.log("Result:", result);
});

worker.on("error", (error) => {
  console.error(error.message);
});

worker.on("close", (code) => {
  console.log("Worker closed:", code);
});
```

Child file: `worker.js`

```javascript
process.on("message", (message) => {
  if (message.task === "calculate") {
    const result = message.numbers.reduce(
      (total, number) => total + number,
      0
    );

    process.send(result);
  }
});
```

Output:

```text
Result: 60
Worker closed: 0
```

This separates the worker's execution from the parent application.

# 🗁 Child Processes vs Worker Threads

Node.js provides two important mechanisms for parallel work:

* Child processes.
* Worker threads.

Both can help execute work outside the main JavaScript execution flow, but their architectures differ.

| Feature | Child Process | Worker Thread |
| --- | --- | --- |
| Execution | Separate OS process | Separate JavaScript thread |
| Memory | Separate process memory | Can share selected memory |
| Isolation | Stronger process isolation | Shared process environment |
| Communication | IPC and standard streams | Message passing |
| Startup overhead | Generally higher | Generally lower |
| Best use | Independent programs and process isolation | CPU-intensive JavaScript tasks |
| Shared memory | Not ordinary shared heap | Supports SharedArrayBuffer |

Worker threads are generally appropriate for CPU-intensive JavaScript tasks that benefit from parallel execution.

Child processes are appropriate when running separate programs, requiring process-level isolation, or integrating with operating-system utilities.

Neither mechanism automatically makes a workload faster. The work must benefit from parallel execution enough to justify the overhead.

# 🗁 Child Processes vs Cluster

The Node.js Cluster module allows multiple Node.js processes to share server ports.

It is commonly used to run multiple server processes across CPU cores.

Child processes are more general-purpose and can execute arbitrary external programs.

Cluster is designed specifically around managing multiple Node.js server workers.

Both approaches involve separate operating-system processes.

# 🗁 Handling Child Process Errors

Child-process operations can fail for several reasons:

* The executable does not exist.
* The application lacks permission.
* The process cannot be started.
* The process exits with a non-zero status.
* The process is terminated by a signal.
* A communication stream encounters an error.
* The IPC channel becomes unavailable.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("unknown-command");

child.on("error", (error) => {
  console.error("Failed to start:", error.message);
});

child.on("close", (code, signal) => {
  console.log("Closed:", code, signal);
});
```

An `error` event may occur when the process cannot be started or managed.

Do not assume that an `error` event always means the child process has already terminated. Handle the lifecycle events appropriately.

# 🗁 Practical Example: Executing a Git Command

The following example runs Git and captures its output.

```javascript
import { spawn } from "node:child_process";

function runGitStatus() {
  return new Promise((resolve, reject) => {
    const child = spawn("git", [
      "status",
      "--short",
    ]);

    let output = "";
    let errorOutput = "";

    child.stdout.on("data", (chunk) => {
      output += chunk.toString();
    });

    child.stderr.on("data", (chunk) => {
      errorOutput += chunk.toString();
    });

    child.on("error", reject);

    child.on("close", (code, signal) => {
      if (code !== 0) {
        reject(
          new Error(
            errorOutput ||
            `Git exited with code ${code} and signal ${signal}`
          )
        );

        return;
      }

      resolve(output);
    });
  });
}

try {
  const result = await runGitStatus();

  console.log(result);
} catch (error) {
  console.error(error.message);
}
```

This example demonstrates:

* Executing an external program.
* Passing arguments separately.
* Capturing standard output.
* Capturing standard error.
* Handling process startup errors.
* Checking the exit code.
* Returning the result through a Promise.

For more complex applications, a reusable process-execution utility can centralize these responsibilities.

# 🗁 Practical Example: Running a Child Process with a Promise

The `spawn()` API is event-based.

You can wrap it in a Promise when you need to use `async` and `await`.

Example:

```javascript
import { spawn } from "node:child_process";

function execute(command, args = []) {
  return new Promise((resolve, reject) => {
    const child = spawn(command, args, {
      stdio: ["ignore", "pipe", "pipe"],
    });

    let stdout = "";
    let stderr = "";

    child.stdout.setEncoding("utf8");
    child.stderr.setEncoding("utf8");

    child.stdout.on("data", (data) => {
      stdout += data;
    });

    child.stderr.on("data", (data) => {
      stderr += data;
    });

    child.on("error", reject);

    child.on("close", (code, signal) => {
      if (code !== 0) {
        reject(
          new Error(
            stderr || `Process failed with code ${code}`
          )
        );

        return;
      }

      resolve({
        stdout,
        stderr,
        code,
        signal,
      });
    });
  });
}

const result = await execute("node", ["--version"]);

console.log(result.stdout);
```

This provides a reusable asynchronous interface.

For production utilities, consider adding cancellation, timeout handling, output-size limits, and explicit handling of signal termination.

# 🗁 Child Process Lifecycle

A typical child-process lifecycle looks like this:

```text
Parent Application
        |
        v
 Create Child Process
        |
        v
    spawn Event
        |
        v
 Execute Program
        |
        v
 Read / Write Streams
        |
        v
 Process Terminates
        |
        v
     exit Event
        |
        v
 Streams Close
        |
        v
    close Event
```

The exact lifecycle depends on how the process is started and whether it uses IPC or standard streams.

# 🗁 Common Mistakes

**Using exec() for Large Output**

`exec()` buffers output and has a maximum buffer limit.

Use `spawn()` for large or continuous output.

**Using Synchronous Methods in HTTP Handlers**

Synchronous child-process operations block the event loop.

Prefer asynchronous APIs in backend request handlers.

**Passing User Input into Shell Commands**

This can introduce command-injection vulnerabilities.

Prefer separate executable arguments and validate input.

**Ignoring stderr**

Some programs write useful diagnostic information to standard error even when they complete successfully.

**Ignoring Exit Codes**

A process can start successfully but still fail during execution.

Check its exit code or termination signal.

**Ignoring the error Event**

The child process may fail to start.

Attach an appropriate error handler.

**Assuming exit Means All Output Is Finished**

The process can emit `exit` before its standard streams close.

Use `close` when you need to know that the process and its standard I/O streams have finished.

**Assuming Killing a Parent Kills All Descendants**

A child process may start additional processes that continue running after the parent is terminated.

Use appropriate process-group or operating-system-specific management when necessary.

**Using fork() for Ordinary External Programs**

`fork()` is designed for starting Node.js scripts.

Use `spawn()` or `execFile()` for other executables.

# 🗁 Best Practices

* Prefer asynchronous child-process APIs.
* Use `spawn()` for large or continuous output.
* Use `exec()` for short shell commands with bounded output.
* Prefer `execFile()` when shell functionality is unnecessary.
* Use `fork()` for separate Node.js applications requiring IPC.
* Pass arguments as arrays.
* Avoid constructing shell commands from untrusted input.
* Validate executable paths and arguments.
* Handle `error`, `exit`, and `close` appropriately.
* Check exit codes and termination signals.
* Configure timeouts for processes that must not run indefinitely.
* Use `AbortController` when cancellation is required.
* Set appropriate working directories.
* Pass only necessary environment variables.
* Apply output limits and resource controls.
* Manage child processes during application shutdown.
* Consider worker threads for CPU-intensive JavaScript workloads.
* Avoid running untrusted executables with excessive privileges.

# 🗁 Practical Exercises

* Execute `node --version` using `spawn()`.
* Execute a short command using `exec()`.
* Run an executable using `execFile()`.
* Start another Node.js script using `fork()`.
* Capture standard output and standard error.
* Pass arguments to a child process.
* Configure the child's working directory.
* Pass custom environment variables.
* Use inherited standard streams.
* Send input through the child's standard input.
* Listen for process lifecycle events.
* Handle missing executable errors.
* Check process exit codes.
* Terminate a running child process.
* Implement a process timeout.
* Cancel a child process using `AbortController`.
* Exchange messages between parent and child using IPC.
* Build a reusable Promise-based command executor.
* Execute Git commands from a Node.js application.
* Build a background task runner using child processes.

# 🗁 Key Takeaways

* The Child Process module allows Node.js to start and manage external processes.
* A child process runs independently of its parent process.
* `spawn()` is useful for streaming process input and output.
* `exec()` executes shell commands and buffers their output.
* `execFile()` executes a program directly without a shell by default.
* `fork()` starts another Node.js process with an IPC channel.
* Synchronous child-process methods block the event loop.
* Standard input, output, and error provide process communication.
* Child processes expose lifecycle events such as `spawn`, `error`, `exit`, and `close`.
* Exit codes communicate process completion status.
* `kill()` sends a signal to a child process.
* `AbortController` supports process cancellation.
* Child processes and worker threads serve different execution requirements.
* Avoid passing untrusted input into shell commands.
* Proper process management is essential for reliable backend applications.
