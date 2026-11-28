# Node.js Process

The `process` object is a global object provided by Node.js. It exposes information about the currently running Node.js process and provides methods for interacting with the runtime environment.

It allows developers to access environment variables, command-line arguments, process identifiers, execution information, standard input/output streams, exit codes, and process events.

Understanding the `process` object is essential for building configurable, maintainable, and production-ready Node.js applications.

# 🗁 What Is the Process Object?

The `process` object represents the current Node.js process.

A process is an instance of a running program managed by the operating system.

Node.js exposes the current process through the global `process` object, so importing it is not necessary.

Example:

```javascript
console.log("Process ID:", process.pid);
console.log("Node.js Version:", process.version);
console.log("Platform:", process.platform);
console.log("Architecture:", process.arch);
```

Possible output on a Linux system:

```text
Process ID: 12345
Node.js Version: v24.x.x
Platform: linux
Architecture: x64
```

The actual values depend on the Node.js version and operating system.

# 🗁 Process vs Thread

A process and a thread are different operating system concepts.

**Process**

A process is an independently managed running program with its own address space and operating system resources.

**Thread**

A thread is an execution unit within a process. Multiple threads can exist inside one process and share its memory space.

Node.js uses an Event Loop to coordinate JavaScript execution. It also uses additional threads through components such as libuv's thread pool and Worker Threads.

| Feature | Process | Thread |
| --- | --- | --- |
| Definition | Running program instance | Execution unit within a process |
| Memory | Separate address space | Shares process memory |
| Resources | Own process resources | Shares many process resources |
| Communication | IPC or other mechanisms | Shared memory or message passing |
| Isolation | Generally stronger | Generally weaker |

Node.js applications can create child processes or Worker Threads when additional execution isolation or parallelism is required.

# 🗁 Process Properties

The `process` object exposes several useful properties.

**process.pid**

Returns the process identifier assigned by the operating system.

```javascript
console.log(process.pid);
```

**process.ppid**

Returns the parent process identifier.

```javascript
console.log(process.ppid);
```

**process.version**

Returns the current Node.js version.

```javascript
console.log(process.version);
```

**process.versions**

Provides version information for Node.js and its dependencies.

```javascript
console.log(process.versions.node);
console.log(process.versions.v8);
console.log(process.versions.uv);
```

**process.platform**

Returns the operating system platform.

```javascript
console.log(process.platform);
```

Common values:

* `win32` — Windows.
* `linux` — Linux.
* `darwin` — macOS.

**process.arch**

Returns the CPU architecture for which the Node.js binary was compiled.

```javascript
console.log(process.arch);
```

Common values include:

* `x64`
* `arm64`
* `ia32`

**process.cwd()**

Returns the current working directory of the process.

```javascript
console.log(process.cwd());
```

The working directory is determined by how the process was started. It is not necessarily the directory containing the current JavaScript file.

**process.title**

Gets or sets the process title.

```javascript
console.log(process.title);

process.title = "my-node-application";
```

The operating system and execution environment determine how process titles are displayed.

# 🗁 Process Working Directory

The current working directory is the directory from which the Node.js process is running.

Use `process.cwd()` to retrieve it.

Project structure:

```text
my-project/
├── package.json
├── src/
│   └── index.js
└── data/
    └── users.json
```

Example:

```javascript
console.log("Working directory:", process.cwd());
```

If the application starts from `my-project`, the output is:

```text
Working directory: /path/to/my-project
```

The result is platform-dependent.

**Changing the Working Directory**

Use `process.chdir()` to change the current working directory.

```javascript
process.chdir("./data");

console.log(process.cwd());
```

This changes the working directory for the entire process.

Be careful when changing directories in larger applications because relative file paths may behave differently afterward.

# 🗁 Command-Line Arguments

Node.js provides command-line arguments through `process.argv`.

The property contains an array of strings.

Example:

```javascript
console.log(process.argv);
```

Run:

```bash
node index.js hello world
```

Possible output:

```text
[
  '/path/to/node',
  '/path/to/index.js',
  'hello',
  'world'
]
```

The first two elements are generally:

* `process.argv[0]` — Node.js executable path.
* `process.argv[1]` — Executed JavaScript file path.

Arguments provided by the user begin at index `2`.

Example:

```javascript
const args = process.argv.slice(2);

console.log(args);
```

Run:

```bash
node index.js create-user admin
```

Output:

```text
["create-user", "admin"]
```

**Using Command-Line Arguments**

```javascript
const [command, username] = process.argv.slice(2);

if (command === "create-user") {
  console.log(`Creating user: ${username}`);
} else {
  console.log("Unknown command");
}
```

Run:

```bash
node index.js create-user admin
```

Output:

```text
Creating user: admin
```

# 🗁 Parsing Command-Line Arguments

For simple scripts, `process.argv` is sufficient.

However, applications with many options benefit from a dedicated argument parser.

Example using Node.js built-in `util.parseArgs()`:

```javascript
import { parseArgs } from "node:util";

const { values, positionals } = parseArgs({
  options: {
    port: {
      type: "string",
      short: "p",
      default: "3000",
    },
    production: {
      type: "boolean",
      short: "P",
      default: false,
    },
  },
  allowPositionals: true,
});

console.log("Port:", values.port);
console.log("Production:", values.production);
console.log("Positionals:", positionals);
```

Run:

```bash
node index.js --port 5000 --production deploy
```

Output:

```text
Port: 5000
Production: true
Positionals: ["deploy"]
```

This approach is useful for building CLI tools and automation scripts.

# 🗁 Environment Variables

Environment variables are configuration values supplied to a process through its operating environment.

Node.js exposes them through `process.env`.

Example:

```javascript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

Environment variables are commonly used for:

* Application environment.
* Server ports.
* Database connection strings.
* API configuration.
* Feature flags.
* Deployment settings.

**Setting Environment Variables**

Linux and macOS:

```bash
PORT=5000 NODE_ENV=development node index.js
```

Windows PowerShell:

```powershell
$env:PORT = "5000"
$env:NODE_ENV = "development"

node index.js
```

Access them in Node.js:

```javascript
const port = process.env.PORT || 3000;

console.log(`Server port: ${port}`);
```

**Environment Variables Are Strings**

Values exposed through `process.env` are strings.

Example:

```javascript
process.env.PORT = "5000";

console.log(typeof process.env.PORT);
```

Output:

```text
string
```

Convert values when a numeric or Boolean value is required.

```javascript
const port = Number(process.env.PORT ?? 3000);

const isProduction = process.env.NODE_ENV === "production";
```

Validate configuration before starting the application.

# 🗁 Standard Input, Output, and Error

Node.js exposes three standard streams through the `process` object.

* `process.stdin` — Standard input.
* `process.stdout` — Standard output.
* `process.stderr` — Standard error.

These streams are useful for CLI applications, logging, and process communication.

**Standard Output**

Use `process.stdout.write()` to write directly to standard output.

```javascript
process.stdout.write("Hello ");

process.stdout.write("Node.js\n");
```

Output:

```text
Hello Node.js
```

Unlike `console.log()`, `process.stdout.write()` does not automatically append a newline.

**Standard Error**

Use `process.stderr.write()` to write error messages.

```javascript
process.stderr.write("Something went wrong\n");
```

Standard error is commonly used for error reporting and diagnostic output.

**Standard Input**

Use `process.stdin` to receive input from the terminal or another input source.

```javascript
process.stdin.setEncoding("utf8");

process.stdin.on("data", (data) => {
  console.log("Received:", data.trim());
});
```

Run:

```bash
node index.js
```

Type a message and press Enter.

The program receives the input through the standard input stream.

# 🗁 Process Exit

A Node.js process normally exits when there is no additional work keeping the Event Loop active.

You can also explicitly control the process exit status.

**process.exitCode**

Sets the exit code that Node.js will use when the process exits naturally.

```javascript
process.exitCode = 1;

console.log("Application finished");
```

The process can finish normally while returning a non-zero exit status.

Common exit code conventions:

* `0` — Successful execution.
* `1` — General application error.
* Other non-zero values — Different failure conditions defined by the application or runtime.

**process.exit()**

Immediately terminates the process.

```javascript
process.exit(1);
```

It accepts an optional exit code.

Calling `process.exit()` can terminate the process before pending asynchronous operations complete, including buffered output.

Prefer setting `process.exitCode` when immediate termination is unnecessary.

Example:

```javascript
async function main() {
  try {
    console.log("Application started");

    // Application logic

  } catch (error) {
    console.error(error);

    process.exitCode = 1;
  }
}

main();
```

# 🗁 Process Events

The `process` object is also an EventEmitter.

It provides events that allow applications to react to important process lifecycle situations.

Common events include:

* `beforeExit`
* `exit`
* `uncaughtException`
* `unhandledRejection`
* `warning`
* `SIGINT`
* `SIGTERM`

**beforeExit**

The `beforeExit` event is emitted when Node.js has no more work scheduled in the Event Loop and is about to exit naturally.

```javascript
process.on("beforeExit", (code) => {
  console.log("Process is about to exit:", code);
});
```

Asynchronous work scheduled from this event can keep the process alive.

It is not emitted when the process exits through explicit termination mechanisms such as `process.exit()`.

**exit**

The `exit` event is emitted when the process is about to terminate.

```javascript
process.on("exit", (code) => {
  console.log("Process exited with code:", code);
});
```

Only synchronous operations should be performed inside an `exit` event listener.

Asynchronous operations scheduled from this event will not be completed.

**uncaughtException**

The `uncaughtException` event is emitted when an exception reaches the process without being caught by application code.

```javascript
process.on("uncaughtException", (error) => {
  console.error("Uncaught exception:", error);
});
```

This event should not be treated as a normal application error-handling mechanism.

After an uncaught exception, the application may be in an inconsistent state. The recommended approach is to perform minimal synchronous cleanup and terminate the process so an external supervisor can restart it.

**unhandledRejection**

The `unhandledRejection` event is emitted when a Promise rejection remains unhandled according to Node.js rejection tracking.

```javascript
process.on("unhandledRejection", (reason, promise) => {
  console.error("Unhandled rejection:", reason);
});
```

Handle Promise rejections at their source whenever possible.

Node.js also provides configurable unhandled-rejection behavior, so applications should not depend on this event as their primary error-handling strategy.

**warning**

The `warning` event is emitted when Node.js generates a process warning.

```javascript
process.on("warning", (warning) => {
  console.warn(warning.name);
  console.warn(warning.message);
});
```

Warnings can provide information about deprecated APIs, performance issues, and other runtime concerns.

# 🗁 Process Signals

Signals are notifications sent to a process by the operating system or another process.

Node.js applications can listen for signals through the `process` object.

Common signals include:

| Signal | Purpose |
| --- | --- |
| `SIGINT` | Interrupt signal, commonly generated by Ctrl+C |
| `SIGTERM` | Requests process termination |
| `SIGKILL` | Forces process termination |
| `SIGHUP` | Terminal hangup or related process notification |
| `SIGUSR1` | User-defined signal, with Node.js-specific behavior |

Example:

```javascript
process.on("SIGINT", () => {
  console.log("Received SIGINT");
});
```

When a signal handler is registered, the application can respond to that signal.

`SIGKILL` cannot be caught or handled by the application.

Signals and their behavior vary across operating systems.

# 🗁 Process Memory Usage

Node.js provides `process.memoryUsage()` to inspect memory consumption.

Example:

```javascript
const memory = process.memoryUsage();

console.log(memory);
```

The returned object includes:

| Property | Description |
| --- | --- |
| `rss` | Total resident memory used by the process |
| `heapTotal` | Total V8 heap memory allocated |
| `heapUsed` | V8 heap memory currently used |
| `external` | Memory associated with native objects managed by JavaScript objects |
| `arrayBuffers` | Memory used by ArrayBuffers and related buffers |

Convert bytes into megabytes:

```javascript
const memory = process.memoryUsage();

const toMB = (bytes) => {
  return (bytes / 1024 / 1024).toFixed(2);
};

console.log("RSS:", toMB(memory.rss), "MB");
console.log("Heap Used:", toMB(memory.heapUsed), "MB");
console.log("Heap Total:", toMB(memory.heapTotal), "MB");
```

Memory information is useful for:

* Diagnosing memory leaks.
* Monitoring application resource consumption.
* Investigating unexpected memory growth.
* Understanding application performance.

# 🗁 Process Resource Usage

Use `process.resourceUsage()` to retrieve resource usage information provided by the runtime and operating system.

```javascript
const usage = process.resourceUsage();

console.log(usage);
```

Depending on the platform, the returned information can include:

* User CPU time.
* System CPU time.
* Maximum resident set size.
* Filesystem input/output operations.
* Context switches.

This is useful for performance analysis and resource monitoring.

# 🗁 Process Uptime

The `process.uptime()` method returns the number of seconds the Node.js process has been running.

```javascript
console.log("Uptime:", process.uptime(), "seconds");
```

This can be used for application diagnostics and health reporting.

# 🗁 Process Execution Information

Node.js provides several properties that describe how the current application was started.

**process.execPath**

Returns the absolute path of the Node.js executable.

```javascript
console.log(process.execPath);
```

**process.execArgv**

Returns the Node.js-specific command-line arguments used to start the process.

```javascript
console.log(process.execArgv);
```

**process.argv**

Returns the executable path, script path, and application arguments.

```javascript
console.log(process.argv);
```

**process.release**

Provides release information about the Node.js distribution.

```javascript
console.log(process.release);
```

These properties are useful for debugging, CLI tools, and runtime diagnostics.

# 🗁 Process and Child Processes

A Node.js application can create additional operating system processes using the `node:child_process` module.

A child process runs independently from its parent process.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", ["--version"]);

child.stdout.on("data", (data) => {
  console.log(`Child output: ${data}`);
});

child.on("close", (code) => {
  console.log(`Child exited with code ${code}`);
});
```

The parent process can communicate with the child through standard streams and other IPC mechanisms.

Child processes are useful for:

* Running external commands.
* Executing separate application programs.
* Isolating workloads.
* Running tools and scripts.
* Managing independent processes.

The `node:child_process` module is covered in the Built-in Modules section.

# 🗁 Process and Worker Threads

Worker Threads allow Node.js applications to execute JavaScript in additional threads within the same process.

They are different from child processes.

| Feature | Child Process | Worker Thread |
| --- | --- | --- |
| Execution | Separate process | Separate thread |
| Memory | Separate process memory | Can share memory |
| Isolation | Process-level isolation | Thread-level isolation |
| Communication | IPC and streams | Message passing and shared memory |
| Common use | External programs and process isolation | CPU-intensive JavaScript tasks |

Use Worker Threads for CPU-intensive JavaScript operations when parallel execution is beneficial.

Use child processes when stronger process isolation or execution of external programs is needed.

# 🗁 Practical Process Information Example

The following example collects useful information about a running Node.js application.

```javascript
const toMB = (bytes) => {
  return `${(bytes / 1024 / 1024).toFixed(2)} MB`;
};

const memory = process.memoryUsage();

const information = {
  pid: process.pid,
  ppid: process.ppid,
  nodeVersion: process.version,
  platform: process.platform,
  architecture: process.arch,
  workingDirectory: process.cwd(),
  uptime: `${process.uptime().toFixed(2)} seconds`,
  memory: {
    rss: toMB(memory.rss),
    heapUsed: toMB(memory.heapUsed),
    heapTotal: toMB(memory.heapTotal),
  },
};

console.log(information);
```

This type of information is useful when implementing diagnostic endpoints, application monitoring, and operational tooling.

# 🗁 Best Practices

* Use `process.env` for environment-specific configuration.
* Validate environment variables before starting the application.
* Avoid hardcoding secrets in source code.
* Use `process.argv` or a dedicated argument parser for CLI configuration.
* Prefer `process.exitCode` over unnecessary immediate termination.
* Handle termination signals when an application needs graceful shutdown.
* Avoid performing asynchronous work inside the `exit` event.
* Do not use `uncaughtException` as a substitute for normal error handling.
* Monitor memory consumption when investigating performance issues.
* Understand the difference between processes and threads.
* Avoid changing the working directory unexpectedly in application code.
* Keep process-level diagnostic information separate from sensitive configuration values.

# 🗁 Practical Exercises

* Print the current process ID and parent process ID.
* Display the Node.js version and V8 version.
* Display the current operating system platform and architecture.
* Retrieve the current working directory.
* Change the working directory using `process.chdir()`.
* Create a script that reads command-line arguments.
* Build a simple CLI command using `process.argv`.
* Parse named CLI options using `util.parseArgs()`.
* Read a custom environment variable using `process.env`.
* Validate a numeric environment variable.
* Write messages using `process.stdout` and `process.stderr`.
* Read user input through `process.stdin`.
* Set a custom process exit code.
* Listen for the `beforeExit` and `exit` events.
* Listen for `SIGINT` and respond to Ctrl+C.
* Display memory usage in megabytes.
* Display process uptime and resource usage.
* Create a small diagnostic script that combines process information.

# 🗁 Key Takeaways

* The `process` object represents the currently running Node.js process.
* It is globally available and does not need to be imported.
* `process.pid` returns the process identifier.
* `process.cwd()` returns the current working directory.
* `process.argv` provides command-line arguments.
* `process.env` exposes environment variables.
* `process.stdin`, `process.stdout`, and `process.stderr` provide standard streams.
* `process.exitCode` controls the exit status when the process terminates naturally.
* `process.exit()` terminates the process immediately.
* Process events and signals allow applications to respond to lifecycle events.
* `process.memoryUsage()` provides memory consumption information.
* Child processes and Worker Threads provide different ways to execute additional workloads.
