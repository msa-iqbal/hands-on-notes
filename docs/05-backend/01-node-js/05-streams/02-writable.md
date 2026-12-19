# Node.js Writable Streams

Writable streams are one of the fundamental stream types in Node.js.

They provide an interface for writing data incrementally to a destination.

Instead of collecting an entire dataset before writing it, an application can send data in smaller chunks.

This is particularly useful when working with:

* Large files.
* HTTP responses.
* Network sockets.
* Standard output.
* Data exports.
* Logging systems.
* Compression pipelines.
* Continuous data processing.

Writable streams also provide backpressure mechanisms to prevent applications from writing data faster than the destination can handle.

# 🗁 What Are Writable Streams?

A writable stream is a destination to which data can be written.

Examples include:

* Writing data to files.
* Sending HTTP responses.
* Writing to standard output.
* Sending data through network sockets.
* Writing compressed data.
* Saving generated data to storage.

Node.js provides the `Writable` class through the `node:stream` module.

Example:

```javascript
import {
  Writable,
} from "node:stream";

const stream = new Writable({
  write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  },
});

stream.write("Hello ");
stream.write("Node.js");

stream.end();
```

Output:

```text
Hello
Node.js
```

The stream receives data through `write()` and processes it through its internal `_write()` implementation.

# 🗁 Understanding the Writable Stream Lifecycle

A typical writable stream follows this lifecycle:

```text
Writable Stream Created
          |
          v
      write()
          |
          v
   Data Buffered
          |
          v
  _write() Processes
       the Chunk
          |
          v
    More Writes?
          |
       +--+--+
       |     |
      Yes    No
       |     |
       v     v
   Continue  end()
             |
             v
        finish Event
```

The stream accepts data until `end()` is called.

After ending, additional writes are not allowed.

The `finish` event indicates that all data has been processed by the writable stream.

# 🗁 Creating a Writable Stream

You can create a custom writable stream by extending the `Writable` class.

The most important method to implement is `_write()`.

Example:

```javascript
import {
  Writable,
} from "node:stream";

class ConsoleWritable extends Writable {
  _write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  }
}

const stream = new ConsoleWritable();

stream.write("Hello");
stream.write("World");

stream.end();
```

The `_write()` method receives three arguments:

| Argument | Description |
| --- | --- |
| `chunk` | Data being written |
| `encoding` | Encoding information for string chunks |
| `callback` | Function called when processing finishes |

The callback signals that the current chunk has been handled.

A writable stream should not call this callback more than once for the same write operation.

# 🗁 Understanding the write() Method

The `write()` method sends data to a writable stream.

Example:

```javascript
import {
  Writable,
} from "node:stream";

const stream = new Writable({
  write(chunk, encoding, callback) {
    console.log(
      "Received:",
      chunk.toString()
    );

    callback();
  },
});

stream.write("First chunk");
stream.write("Second chunk");
stream.end();
```

The `write()` method accepts:

* A string.
* A Buffer.
* A typed array.

In object mode, it can also accept JavaScript objects.

The method returns a Boolean indicating whether the writable stream's internal buffer remains below its high-water mark.

This return value is important for handling backpressure.

# 🗁 Understanding the end() Method

The `end()` method signals that no more data will be written.

Example:

```javascript
import {
  Writable,
} from "node:stream";

const stream = new Writable({
  write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  },

  final(callback) {
    console.log("Finalizing stream");

    callback();
  },
});

stream.write("Hello");
stream.write("World");

stream.end();
```

The optional `_final()` method allows a custom writable stream to perform final operations after all written chunks have been processed.

It is useful for:

* Flushing buffered data.
* Completing an output format.
* Finalizing an underlying resource.
* Writing final metadata.

After `end()` is called, no additional writes should be made.

# 🗁 Writable Stream Events

Writable streams expose several important events.

| Event | Description |
| --- | --- |
| `drain` | Emitted when the internal buffer becomes available for more writes |
| `finish` | Emitted after `end()` and successful processing of all written data |
| `error` | Emitted when an error occurs |
| `close` | Emitted when the stream and its underlying resource are closed |
| `pipe` | Emitted when a readable stream is piped into this writable stream |
| `unpipe` | Emitted when a readable stream is disconnected from this writable stream |

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("output.txt");

stream.write("Hello ");
stream.write("Node.js");

stream.end();

stream.on("finish", () => {
  console.log("Writing completed");
});

stream.on("error", (error) => {
  console.error(error.message);
});

stream.on("close", () => {
  console.log("File stream closed");
});
```

The `finish` event indicates that all data has been processed by the writable stream.

The `close` event indicates that the underlying resource has been closed.

They represent different lifecycle conditions.

# 🗁 Writing Data to Files

Node.js provides `createWriteStream()` through `node:fs`.

It creates a writable stream for writing data to a file.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("output.txt");

stream.write("Hello ");
stream.write("from ");
stream.write("Node.js");

stream.end();
```

The destination file is created if it does not exist.

By default, an existing file is truncated when the stream is opened for writing.

You can also specify options.

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("output.txt", {
  encoding: "utf8",
  flags: "w",
});

stream.write("First line\n");
stream.write("Second line\n");

stream.end();
```

Common file flags include:

| Flag | Description |
| --- | --- |
| `w` | Write and truncate an existing file |
| `a` | Append data to a file |
| `wx` | Create a new file and fail if it already exists |
| `ax` | Append to a file and fail if it does not exist |

For append operations:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("application.log", {
  flags: "a",
});

stream.write("Application started\n");

stream.end();
```

This preserves existing file contents and appends new data.

# 🗁 Writing Large Files

Writable streams are useful when generating large files.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("large-output.txt");

for (let index = 1; index <= 100000; index++) {
  stream.write(`Record ${index}\n`);
}

stream.end();
```

This example demonstrates incremental writing, but it does not respect backpressure.

For large or potentially unbounded workloads, use a backpressure-aware approach.

# 🗁 Understanding Backpressure

Backpressure occurs when data is written faster than the destination can process it.

Consider a writable stream that receives data rapidly.

The stream may need to buffer incoming chunks until it can process them.

If the application continues writing without considering the buffer, memory usage can grow significantly.

Writable streams provide a mechanism to control this behavior.

The `write()` method returns:

* `true`: The stream can continue accepting data without exceeding its high-water mark.
* `false`: The application should wait for the `drain` event before writing more.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("large-output.txt");

let index = 0;

function writeData() {
  while (index < 100000) {
    const canContinue = stream.write(
      `Record ${index++}\n`
    );

    if (!canContinue) {
      stream.once("drain", writeData);
      return;
    }
  }

  stream.end();
}

writeData();

stream.on("finish", () => {
  console.log("All records written");
});

stream.on("error", (error) => {
  console.error(error.message);
});
```

When `write()` returns `false`, the application stops producing data.

The `drain` event indicates that the internal buffer has drained sufficiently for writing to resume.

This prevents the application from continuously adding data to an already overloaded stream.

# 🗁 Understanding highWaterMark

The `highWaterMark` option controls the buffering threshold of a writable stream.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("output.txt", {
  highWaterMark: 16 * 1024,
});
```

This configures a 16 KB high-water mark.

The unit depends on the stream mode:

| Stream Mode | highWaterMark Unit |
| --- | --- |
| Byte mode | Bytes |
| Object mode | Number of objects |

Important points:

* It is a buffering threshold, not a strict memory limit.
* A write can cause the buffer to exceed the threshold.
* The `write()` return value communicates when the producer should slow down.
* The appropriate value depends on the workload and destination.

# 🗁 Object Mode

Writable streams normally accept strings, Buffers, and typed arrays.

Object mode allows them to accept arbitrary JavaScript values.

Example:

```javascript
import {
  Writable,
} from "node:stream";

const stream = new Writable({
  objectMode: true,

  write(user, encoding, callback) {
    console.log("User:", user.name);

    callback();
  },
});

stream.write({
  id: 1,
  name: "John",
});

stream.write({
  id: 2,
  name: "Sarah",
});

stream.end();
```

Object mode is useful when writing structured data to a custom destination.

The `highWaterMark` is measured in objects rather than bytes.

# 🗁 Implementing a Custom File Writer

A custom writable stream can process data before storing it.

Example:

```javascript
import {
  Writable,
} from "node:stream";

import {
  createWriteStream,
} from "node:fs";

const file = createWriteStream("users.txt");

class UserWriter extends Writable {
  constructor() {
    super({
      objectMode: true,
    });
  }

  _write(user, encoding, callback) {
    const line = `${user.id},${user.name}\n`;

    if (!file.write(line)) {
      file.once("drain", callback);
      return;
    }

    callback();
  }

  _final(callback) {
    file.end(callback);
  }
}

const writer = new UserWriter();

writer.write({
  id: 1,
  name: "John",
});

writer.write({
  id: 2,
  name: "Sarah",
});

writer.end();
```

This example demonstrates a writable stream that accepts objects and writes formatted records to a file.

It also coordinates backpressure from the underlying file stream.

For production systems, using `pipeline()` or a dedicated stream composition is often preferable because it simplifies error propagation and cleanup.

# 🗁 Understanding _writev()

Node.js supports `_writev()` for custom writable streams.

It allows multiple buffered chunks to be processed together.

Example:

```javascript
import {
  Writable,
} from "node:stream";

class BatchWriter extends Writable {
  _write(chunk, encoding, callback) {
    console.log("Single write:", chunk.toString());

    callback();
  }

  _writev(chunks, callback) {
    const combined = chunks
      .map(({ chunk }) => chunk.toString())
      .join("");

    console.log("Batch write:", combined);

    callback();
  }
}

const stream = new BatchWriter();

stream.cork();

stream.write("Hello ");
stream.write("Node.js");
stream.write(" Streams");

stream.uncork();

stream.end();
```

The `_writev()` method can be used to optimize batch processing.

It receives an array of buffered write entries.

# 🗁 Understanding cork() and uncork()

The `cork()` method temporarily buffers write operations.

The `uncork()` method releases the buffered writes for processing.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("output.txt");

stream.cork();

stream.write("First ");
stream.write("Second ");
stream.write("Third");

process.nextTick(() => {
  stream.uncork();
});

stream.end();
```

This can help batch multiple small writes.

When a custom writable implements `_writev()`, corking can allow those writes to be processed together.

Avoid leaving a stream corked indefinitely because buffered data will not be processed until it is uncorked.

# 🗁 Writing to Standard Output

Node.js exposes standard output through `process.stdout`.

It is a writable stream.

Example:

```javascript
process.stdout.write("Hello ");
process.stdout.write("Node.js\n");
```

Unlike `console.log()`, `process.stdout.write()` does not automatically append a newline.

You can use it to build command-line output.

# 🗁 Writing to HTTP Responses

In Node.js HTTP servers, the outgoing response is a writable stream.

Example:

```javascript
import {
  createServer,
} from "node:http";

const server = createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/plain",
  });

  res.write("Hello ");
  res.write("from ");
  res.write("Node.js");

  res.end();
});

server.listen(3000);
```

The `write()` method sends response data incrementally.

The `end()` method completes the HTTP response.

For large responses, streaming avoids building the complete response body in memory.

# 🗁 Handling Writable Stream Errors

Writable streams can fail for several reasons:

* The destination file cannot be created.
* The storage device becomes unavailable.
* The network connection is interrupted.
* The destination closes unexpectedly.
* A custom write operation fails.

Example:

```javascript
import {
  createWriteStream,
} from "node:fs";

const stream = createWriteStream("/invalid/path/output.txt");

stream.on("error", (error) => {
  console.error(
    "Writing failed:",
    error.code,
    error.message
  );
});
```

For custom writable streams, pass an error to the `_write()` callback when processing fails.

Example:

```javascript
import {
  Writable,
} from "node:stream";

const stream = new Writable({
  write(chunk, encoding, callback) {
    const error = new Error("Unable to process data");

    callback(error);
  },
});

stream.on("error", (error) => {
  console.error(error.message);
});

stream.write("Hello");
```

An error passed to the callback causes the writable stream to enter an errored state.

# 🗁 Implementing _destroy()

The `_destroy()` method allows a custom writable stream to clean up resources when it is destroyed.

Example:

```javascript
import {
  Writable,
} from "node:stream";

class CustomWriter extends Writable {
  _write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  }

  _destroy(error, callback) {
    console.log("Cleaning up resources");

    callback(error);
  }
}

const stream = new CustomWriter();

stream.write("Hello");

stream.destroy();
```

The optional error argument allows the destruction process to receive an existing error.

The callback completes the destruction process.

# 🗁 Writable Stream vs Readable Stream

| Readable Stream | Writable Stream |
| --- | --- |
| Produces data | Receives data |
| Acts as a source | Acts as a destination |
| Uses `read()` | Uses `write()` |
| Uses `push()` internally | Uses `_write()` internally |
| Signals completion with `end` | Signals completion with `finish` |
| Uses `pause()` and `resume()` | Uses `drain` for backpressure |
| Example: `createReadStream()` | Example: `createWriteStream()` |

# 🗁 Writable Streams vs writeFile()

Node.js provides both `writeFile()` and writable streams.

| Writable Streams | writeFile() |
| --- | --- |
| Writes data incrementally | Writes provided data as a complete operation |
| Suitable for large or continuous output | Convenient for straightforward file writes |
| Supports backpressure | Does not expose stream-level backpressure |
| Provides control over data flow | Simpler API |
| Useful for streaming pipelines | Useful for small and moderate data |

Example using `writeFile()`:

```javascript
import {
  writeFile,
} from "node:fs/promises";

await writeFile(
  "output.txt",
  "Hello from Node.js"
);
```

Use the API that best matches the amount of data and the processing requirements.

# 🗁 Best Practices

* Use `createWriteStream()` for large or continuous file output.
* Always call `end()` when no more data will be written.
* Handle stream errors.
* Listen for `finish` when you need to know that writing has completed.
* Respect the Boolean return value of `write()`.
* Wait for `drain` when backpressure occurs.
* Configure `highWaterMark` according to the workload.
* Use object mode for structured data.
* Use `_final()` for finalization tasks.
* Use `_destroy()` to clean up custom resources.
* Avoid writing after `end()`.
* Avoid unbounded buffering.
* Prefer `pipeline()` when connecting multiple streams.
* Do not assume that `finish` and `close` mean the same thing.

# 🗁 Practical Exercises

* Create a writable stream that prints chunks to the console.
* Extend the `Writable` class.
* Implement a custom `_write()` method.
* Write text to a file using `createWriteStream()`.
* Append data to an existing file.
* Generate a large text file incrementally.
* Implement backpressure using `write()` and `drain`.
* Configure different `highWaterMark` values.
* Create a writable stream in object mode.
* Implement a custom user-record writer.
* Experiment with `_writev()`.
* Use `cork()` and `uncork()`.
* Write data to `process.stdout`.
* Build an HTTP server that sends a response incrementally.
* Handle writable stream errors.
* Implement `_final()` and `_destroy()`.
* Compare `writeFile()` with `createWriteStream()`.

# 🗁 Key Takeaways

* Writable streams are destinations for data.
* Node.js provides the `Writable` class through `node:stream`.
* `write()` sends data to a writable stream.
* `end()` signals that no more data will be written.
* `_write()` implements custom chunk processing.
* `_final()` handles finalization.
* `_writev()` supports batch processing.
* `finish` indicates that all written data has been processed.
* `drain` indicates that the writable buffer can accept more data.
* `highWaterMark` controls the buffering threshold.
* Object mode allows writable streams to accept arbitrary JavaScript values.
* Backpressure prevents uncontrolled buffering.
* `createWriteStream()` is useful for incremental file writing.
* `process.stdout` and HTTP responses are writable streams.
* Proper error handling and resource cleanup are essential for reliable stream processing.
