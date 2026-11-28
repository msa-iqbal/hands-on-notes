# Node.js Process

The `process` object is a fundamental part of the Node.js runtime.

It provides information about the currently running Node.js process and allows applications to interact with their execution environment.

Using `process`, developers can:

* Access command-line arguments.
* Read environment variables.
* Inspect the current working directory.
* Access standard input, output, and error streams.
* Monitor process events.
* Control application termination.
* Retrieve runtime information.
* Communicate with the operating system.
* Manage application lifecycle behavior.

Understanding `process` is essential when building command-line tools, backend applications, scripts, and production services.

# 🗁 What Is the Node.js Process?

A process is an instance of a running program.

When you execute a Node.js application, the operating system creates a process to run it.

For example:

```bash
node app.js
```

The operating system starts a Node.js process and executes `app.js` inside it.

Node.js exposes a global object named `process` that provides information and control over that running process.

Example:

```javascript
console.log(process);
```

The object contains properties and methods related to the runtime environment.

You do not need to import `process` because it is available globally in Node.js.

# 🗁 Understanding the Process Object

The `process` object provides access to several important runtime capabilities.

| Property or Method | Description |
| --- | --- |
| `process.argv` | Command-line arguments |
| `process.env` | Environment variables |
| `process.cwd()` | Current working directory |
| `process.chdir()` | Changes the working directory |
| `process.exit()` | Terminates the process |
| `process.exitCode` | Sets the eventual process exit code |
| `process.pid` | Process identifier |
| `process.ppid` | Parent process identifier |
| `process.platform` | Operating system platform |
| `process.arch` | CPU architecture |
| `process.version` | Node.js version |
| `process.versions` | Runtime component versions |
| `process.memoryUsage()` | Memory usage information |
| `process.uptime()` | Process uptime |
| `process.hrtime()` | High-resolution time measurement |
| `process.nextTick()` | Schedules a callback in the next-tick queue |
| `process.stdout` | Standard output stream |
| `process.stderr` | Standard error stream |
| `process.stdin` | Standard input stream |

These APIs help applications interact with their execution environment.

# 🗁 Accessing Command-Line Arguments

Node.js provides command-line arguments through `process.argv`.

The property contains an array of strings.

Example:

```javascript
console.log(process.argv);
```

Run:

```bash
node app.js hello world
```

Output will resemble:

```javascript
[
  "/usr/bin/node",
  "/project/app.js",
  "hello",
  "world"
]
```

The first two entries are:

* `process.argv[0]`: Path to the Node.js executable.
* `process.argv[1]`: Path to the executed JavaScript file.

Additional arguments begin at index `2`.

Example:

```javascript
const name = process.argv[2];

console.log(`Hello, ${name}!`);
```

Run:

```bash
node app.js Muhammad
```

Output:

```text
Hello, Muhammad!
```

# 🗁 Using process.argv with Array Destructuring

You can extract command-line arguments using array destructuring.

Example:

```javascript
const [
  executable,
  script,
  ...args
] = process.argv;

console.log("Executable:", executable);
console.log("Script:", script);
console.log("Arguments:", args);
```

Run:

```bash
node app.js create user
```

Output:

```text
Arguments: [ 'create', 'user' ]
```

This approach is useful when building command-line applications.

# 🗁 Parsing Command-Line Arguments

A simple application can process command-line arguments manually.

Example:

```javascript
const args = process.argv.slice(2);

const command = args[0];

if (command === "start") {
  console.log("Starting application...");
} else if (command === "stop") {
  console.log("Stopping application...");
} else {
  console.log("Unknown command");
}
```

Run:

```bash
node app.js start
```

Output:

```text
Starting application...
```

For more complex command-line applications, dedicated argument-parsing libraries provide better support for options, validation, help messages, and subcommands.

# 🗁 Accessing Environment Variables

Node.js exposes environment variables through `process.env`.

Environment variables are configuration values provided to a running process by its execution environment.

Example:

```javascript
console.log(process.env);
```

Access an individual variable:

```javascript
console.log(process.env.NODE_ENV);
```

Set an environment variable in Linux or macOS:

```bash
NODE_ENV=production node app.js
```

Set an environment variable in Windows PowerShell:

```powershell
$env:NODE_ENV="production"
node app.js
```

Application:

```javascript
const environment = process.env.NODE_ENV;

console.log("Environment:", environment);
```

Environment variables are commonly used for:

* Application environment.
* Database connection strings.
* API keys.
* Service endpoints.
* Feature configuration.
* Logging configuration.

# 🗁 Understanding process.env Values

Values accessed through `process.env` are generally represented as strings.

Example:

```javascript
const port = process.env.PORT;

console.log(typeof port);
```

If `PORT=3000`, the result is:

```text
string
```

Convert values when necessary:

```javascript
const port = Number(process.env.PORT) || 3000;

console.log(port);
```

For production applications, validate environment variables explicitly instead of relying only on fallback values.

Example:

```javascript
const port = Number(process.env.PORT ?? 3000);

if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error("Invalid PORT configuration");
}

console.log("Server port:", port);
```

# 🗁 Understanding process.cwd()

The `process.cwd()` method returns the current working directory of the running process.

Example:

```javascript
console.log(process.cwd());
```

If the application is started from:

```text
/home/user/project
```

The output is:

```text
/home/user/project
```

The current working directory depends on where the process was launched, not necessarily where the JavaScript file is located.

This distinction is important when resolving relative file paths.

# 🗁 Understanding process.chdir()

The `process.chdir()` method changes the current working directory.

Example:

```javascript
import {
  chdir,
  cwd,
} from "node:process";

console.log("Before:", cwd());

chdir("src");

console.log("After:", cwd());
```

The directory changes relative to the current working directory.

You can also use an absolute path.

Changing the working directory affects relative paths throughout the process.

It should be used carefully in applications that contain multiple modules or concurrent operations because all modules share the process working directory.

# 🗁 Understanding process.pid

The `process.pid` property returns the process identifier assigned by the operating system.

Example:

```javascript
console.log("Process ID:", process.pid);
```

Example output:

```text
Process ID: 12345
```

The actual value depends on the operating system.

Process IDs are useful for:

* Identifying running processes.
* Process monitoring.
* Logging.
* Operating-system diagnostics.
* Process management.

# 🗁 Understanding process.ppid

The `process.ppid` property returns the process identifier of the parent process.

Example:

```javascript
console.log("Parent PID:", process.ppid);
```

A parent process is the process that started or created the current process.

For example, a terminal or process manager may start a Node.js application.

# 🗁 Understanding process.platform

The `process.platform` property identifies the operating system platform.

Example:

```javascript
console.log(process.platform);
```

Common values include:

| Value | Operating System |
| --- | --- |
| `win32` | Windows |
| `linux` | Linux |
| `darwin` | macOS |
| `freebsd` | FreeBSD |
| `openbsd` | OpenBSD |

You can use this information to implement platform-specific behavior.

Example:

```javascript
if (process.platform === "win32") {
  console.log("Running on Windows");
} else if (process.platform === "linux") {
  console.log("Running on Linux");
} else {
  console.log("Running on another platform");
}
```

# 🗁 Understanding process.arch

The `process.arch` property identifies the CPU architecture for which the Node.js executable was compiled.

Example:

```javascript
console.log("Architecture:", process.arch);
```

Common values include:

| Value | Architecture |
| --- | --- |
| `x64` | 64-bit x86 |
| `arm64` | 64-bit ARM |
| `ia32` | 32-bit x86 |
| `arm` | 32-bit ARM |

This information can be useful when working with native modules and platform-specific binaries.

# 🗁 Understanding process.version

The `process.version` property returns the current Node.js version.

Example:

```javascript
console.log(process.version);
```

Example output:

```text
v22.0.0
```

The version shown depends on the installed Node.js runtime.

You can also inspect detailed runtime component versions.

```javascript
console.log(process.versions);
```

This includes information about components such as:

* Node.js.
* V8.
* libuv.
* OpenSSL.
* zlib.

# 🗁 Understanding process.memoryUsage()

The `process.memoryUsage()` method returns memory usage information for the current process.

Example:

```javascript
console.log(process.memoryUsage());
```

Example output:

```javascript
{
  rss: 50000000,
  heapTotal: 10000000,
  heapUsed: 7000000,
  external: 2000000,
  arrayBuffers: 1000000
}
```

Important properties:

| Property | Description |
| --- | --- |
| `rss` | Resident Set Size: physical memory occupied by the process |
| `heapTotal` | Total memory allocated for the V8 heap |
| `heapUsed` | Memory currently used by the V8 heap |
| `external` | Memory used by C++ objects associated with JavaScript objects |
| `arrayBuffers` | Memory allocated for ArrayBuffer and SharedArrayBuffer, including Buffer backing stores |

Values are reported in bytes.

Convert bytes into megabytes:

```javascript
const memory = process.memoryUsage();

const usedMB = (
  memory.heapUsed / 1024 / 1024
).toFixed(2);

console.log(`Heap used: ${usedMB} MB`);
```

This is useful for monitoring memory consumption and investigating memory-related performance problems.

# 🗁 Understanding process.uptime()

The `process.uptime()` method returns the number of seconds the process has been running.

Example:

```javascript
console.log(
  "Uptime:",
  process.uptime(),
  "seconds"
);
```

It is useful for:

* Runtime monitoring.
* Health reporting.
* Diagnostics.
* Application metrics.

# 🗁 Understanding process.hrtime()

The `process.hrtime()` API provides high-resolution time measurements.

It is useful for measuring how long an operation takes.

Example:

```javascript
const start = process.hrtime();

for (let index = 0; index < 1000000; index++) {
  Math.sqrt(index);
}

const elapsed = process.hrtime(start);

console.log("Elapsed:", elapsed);
```

The result is an array containing:

* Seconds.
* Additional nanoseconds.

For new code, `process.hrtime.bigint()` provides a convenient high-resolution timestamp as a BigInt.

Example:

```javascript
const start = process.hrtime.bigint();

for (let index = 0; index < 1000000; index++) {
  Math.sqrt(index);
}

const end = process.hrtime.bigint();

const elapsedMs = Number(end - start) / 1e6;

console.log(`Elapsed: ${elapsedMs} ms`);
```

High-resolution timing is useful for performance measurements, although accurate benchmarking requires controlling external variables and repeating measurements.

# 🗁 Understanding Standard Input

Node.js exposes standard input through `process.stdin`.

It is a readable stream.

It allows an application to receive input from a terminal or another process.

Example:

```javascript
process.stdin.setEncoding("utf8");

process.stdin.on("data", (input) => {
  console.log("Received:", input);
});
```

Run:

```bash
node app.js
```

Type some text into the terminal.

The application receives that input through the stream.

# 🗁 Understanding Standard Output

Node.js exposes standard output through `process.stdout`.

It is a writable stream.

Example:

```javascript
process.stdout.write("Hello ");
process.stdout.write("Node.js\n");
```

Unlike `console.log()`, `process.stdout.write()` does not automatically append a newline.

It is useful for:

* Command-line output.
* Progress indicators.
* Logging utilities.
* Interactive terminal applications.

# 🗁 Understanding Standard Error

Node.js exposes standard error through `process.stderr`.

It is a writable stream used for error messages and diagnostics.

Example:

```javascript
process.stdout.write("Application started\n");

process.stderr.write("Something went wrong\n");
```

Separating standard output and standard error makes it easier to redirect normal output and error messages independently.

Example:

```bash
node app.js > output.log 2> errors.log
```

This redirects:

* Standard output to `output.log`.
* Standard error to `errors.log`.

# 🗁 Understanding process.exit()

The `process.exit()` method terminates the Node.js process immediately.

Example:

```javascript
process.exit(0);
```

The argument represents the exit code.

Common conventions:

| Exit Code | Meaning |
| --- | --- |
| `0` | Successful execution |
| Non-zero | Failure or abnormal termination |

Example:

```javascript
const user = null;

if (!user) {
  console.error("User not found");

  process.exit(1);
}
```

Calling `process.exit()` directly can terminate the application before pending asynchronous operations or buffered output have completed.

Use it only when immediate termination is intentional.

# 🗁 Understanding process.exitCode

The `process.exitCode` property sets the exit code that Node.js will use when the process exits naturally.

Example:

```javascript
const user = null;

if (!user) {
  console.error("User not found");

  process.exitCode = 1;
}
```

Unlike `process.exit()`, setting `process.exitCode` does not immediately terminate the process.

Node.js can continue completing pending operations before exiting.

This is generally preferable for graceful application termination.

# 🗁 Understanding Process Events

The `process` object is an EventEmitter.

It exposes events that allow applications to react to lifecycle changes.

Important events include:

| Event | Description |
| --- | --- |
| `beforeExit` | Emitted when the event loop becomes empty and Node.js has no more work to schedule |
| `exit` | Emitted when the process is about to exit |
| `uncaughtException` | Emitted when an exception reaches the event loop without being handled |
| `unhandledRejection` | Emitted when a Promise rejection remains unhandled according to Node.js's rejection-handling rules |
| `warning` | Emitted when Node.js produces a process warning |
| `message` | Used for process message communication in supported process configurations |
| `disconnect` | Emitted when an IPC channel disconnects |

Example:

```javascript
process.on("warning", (warning) => {
  console.warn(
    warning.name,
    warning.message
  );
});
```

This allows applications to monitor runtime warnings.

# 🗁 Understanding the beforeExit Event

The `beforeExit` event is emitted when Node.js has completed its scheduled work and the event loop has no more work to perform.

Example:

```javascript
process.on("beforeExit", (code) => {
  console.log("About to exit:", code);
});

console.log("Application running");
```

It is possible to schedule additional asynchronous work inside this event handler.

Doing so can keep the process alive and cause `beforeExit` to occur again later.

It is not a reliable mechanism for handling operating-system termination signals or performing all application cleanup.

# 🗁 Understanding the exit Event

The `exit` event is emitted when the process is about to terminate.

Example:

```javascript
process.on("exit", (code) => {
  console.log("Process exiting:", code);
});
```

Important characteristics:

* The handler must perform synchronous operations.
* Asynchronous operations scheduled inside the handler will not complete.
* The event cannot prevent process termination.
* It is useful for final synchronous cleanup or diagnostics.

Example:

```javascript
process.on("exit", (code) => {
  process.stdout.write(
    `Process exited with code ${code}\n`
  );
});
```

Do not rely on this event for asynchronous resource cleanup.

# 🗁 Understanding process.nextTick()

The `process.nextTick()` method schedules a callback to execute after the current JavaScript operation completes, before the event loop continues to its next phase.

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick");
});

console.log("End");
```

Output:

```text
Start
End
Next tick
```

The callback does not execute immediately.

It is placed in Node.js's next-tick queue.

The next-tick queue is distinct from the Promise microtask queue, although Node.js processes both before continuing with the next event-loop phase.

# 🗁 process.nextTick() vs setImmediate()

Both APIs schedule callbacks, but they have different execution semantics.

| `process.nextTick()` | `setImmediate()` |
| --- | --- |
| Uses the next-tick queue | Schedules work in the check phase |
| Runs before the event loop continues to its next phase | Runs during the check phase |
| Can delay event-loop progress if recursively scheduled | Allows the event loop to continue between callbacks |
| Useful for deferring work until the current operation completes | Useful for scheduling work after I/O callbacks |

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick");
});

setImmediate(() => {
  console.log("Immediate");
});

console.log("End");
```

Typical output:

```text
Start
End
Next tick
Immediate
```

Avoid recursively scheduling large numbers of `process.nextTick()` callbacks because they can starve the event loop.

# 🗁 Understanding uncaughtException

The `uncaughtException` event is emitted when an exception reaches the process without being handled by application code.

Example:

```javascript
process.on("uncaughtException", (error) => {
  console.error("Uncaught exception:", error);

  process.exitCode = 1;
});
```

This event should not be treated as a normal error-recovery mechanism.

After an uncaught exception, the application may be in an inconsistent state.

A common production strategy is to:

* Record the failure.
* Perform only necessary synchronous cleanup.
* Stop accepting new work.
* Terminate the process.
* Let a process manager restart it.

Use local `try...catch` blocks and appropriate Promise error handling for recoverable errors.

# 🗁 Understanding unhandledRejection

The `unhandledRejection` event is associated with Promise rejections that remain unhandled.

Example:

```javascript
process.on("unhandledRejection", (reason, promise) => {
  console.error("Unhandled rejection:", reason);
});
```

Node.js's default handling behavior depends on runtime configuration and version.

In modern Node.js, an unhandled rejection normally becomes an uncaught exception unless configured otherwise.

Use proper Promise handling rather than relying on this event as the primary error-handling strategy.

Example:

```javascript
async function loadUser() {
  try {
    const user = await fetchUser();

    console.log(user);
  } catch (error) {
    console.error("Unable to load user:", error);
  }
}

await loadUser();
```

# 🗁 Understanding Process Warnings

Node.js can generate runtime warnings when it detects potentially problematic behavior.

Example:

```javascript
process.on("warning", (warning) => {
  console.warn("Warning name:", warning.name);
  console.warn("Warning message:", warning.message);
  console.warn("Warning stack:", warning.stack);
});
```

Warnings can provide useful information about:

* Deprecated APIs.
* Runtime configuration.
* Potentially unsafe behavior.
* Resource usage problems.

You can also emit a custom warning:

```javascript
process.emitWarning(
  "This feature will be removed in a future release",
  {
    type: "DeprecationWarning",
  }
);
```

# 🗁 Understanding Process Resource Usage

Node.js provides `process.resourceUsage()` for inspecting operating-system resource usage information.

Example:

```javascript
console.log(process.resourceUsage());
```

It can provide information such as:

* User CPU time.
* System CPU time.
* Maximum resident memory.
* Page faults.
* Filesystem input and output operations.

This is useful for performance diagnostics and operational monitoring.

# 🗁 Understanding Process Permissions

Modern Node.js versions provide a permission model that can restrict access to selected resources when the runtime is started with the appropriate permissions configuration.

For example, a process can be launched with file-system permissions restricted to selected paths.

```bash
node --permission --allow-fs-read=./data app.js
```

The exact permission flags and supported resource categories depend on the Node.js version.

The permission model is useful as an additional layer of runtime restriction, but it does not replace operating-system permissions or application-level security controls.

# 🗁 Understanding Process Environment Configuration

The process object is commonly used to configure applications for different environments.

Example:

```javascript
const config = {
  environment: process.env.NODE_ENV ?? "development",

  port: Number(process.env.PORT ?? 3000),

  databaseUrl: process.env.DATABASE_URL,
};

console.log(config);
```

A backend application can use these values to configure:

* HTTP servers.
* Database connections.
* Logging.
* Authentication services.
* External API clients.
* Feature flags.

Keep environment configuration separate from application business logic.

# 🗁 Building a Basic Process Information Utility

You can create a small utility that reports information about the running Node.js process.

Example:

```javascript
function getProcessInfo() {
  const memory = process.memoryUsage();

  return {
    pid: process.pid,

    ppid: process.ppid,

    platform: process.platform,

    architecture: process.arch,

    nodeVersion: process.version,

    workingDirectory: process.cwd(),

    uptime: process.uptime(),

    memory: {
      rss: memory.rss,

      heapUsed: memory.heapUsed,

      heapTotal: memory.heapTotal,
    },
  };
}

console.log(getProcessInfo());
```

This kind of information is useful for debugging and operational diagnostics.

# 🗁 Best Practices

* Use `process.env` for runtime configuration.
* Validate environment variables before starting the application.
* Use `process.argv` for command-line arguments.
* Understand the difference between the current working directory and the script directory.
* Use `process.exitCode` instead of immediate termination when possible.
* Avoid calling `process.exit()` before pending operations complete.
* Use `process.stdout` and `process.stderr` appropriately.
* Monitor memory usage when investigating performance problems.
* Avoid excessive recursive `process.nextTick()` scheduling.
* Handle application errors locally whenever possible.
* Do not treat `uncaughtException` as a normal recovery mechanism.
* Use lifecycle events for appropriate monitoring and cleanup.
* Avoid changing the process working directory unnecessarily.
* Keep secrets out of source code and version control.
* Use runtime permission restrictions where appropriate.

# 🗁 Practical Exercises

* Display the Node.js process information.
* Print command-line arguments using `process.argv`.
* Build a simple command-line application.
* Read environment variables using `process.env`.
* Validate a configurable application port.
* Display the current working directory.
* Change the working directory using `process.chdir()`.
* Display the process ID and parent process ID.
* Detect the operating system using `process.platform`.
* Display the CPU architecture.
* Inspect the Node.js runtime version.
* Monitor memory usage using `process.memoryUsage()`.
* Measure application uptime.
* Benchmark a function using `process.hrtime.bigint()`.
* Read user input through `process.stdin`.
* Write output through `process.stdout`.
* Redirect errors through `process.stderr`.
* Compare `process.exit()` and `process.exitCode`.
* Experiment with `beforeExit` and `exit`.
* Compare `process.nextTick()` and `setImmediate()`.
* Implement process warning monitoring.
* Build a process information utility.

# 🗁 Key Takeaways

* A process represents a running instance of a program.
* Node.js exposes the global `process` object.
* `process.argv` provides command-line arguments.
* `process.env` provides environment variables.
* `process.cwd()` returns the current working directory.
* `process.pid` and `process.ppid` identify the current and parent processes.
* `process.platform` and `process.arch` describe the runtime platform.
* `process.memoryUsage()` provides memory statistics.
* `process.uptime()` reports process uptime.
* `process.stdin`, `process.stdout`, and `process.stderr` provide standard I/O streams.
* `process.exit()` terminates immediately, while `process.exitCode` sets the eventual exit status.
* Process events provide lifecycle and error information.
* `process.nextTick()` schedules callbacks in Node.js's next-tick queue.
* The process object is essential for backend configuration, command-line tools, monitoring, and application lifecycle management.
