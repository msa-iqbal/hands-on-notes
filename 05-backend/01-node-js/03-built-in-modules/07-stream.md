# Node.js Stream Module

The Node.js Stream module provides an efficient way to process data incrementally instead of loading an entire dataset into memory.

Streams are particularly useful when working with large files, HTTP requests, network connections, media processing, and continuous data sources.

Instead of waiting for all data to become available, streams allow applications to process data as it arrives.

Node.js uses streams extensively throughout its runtime.

Examples include:

* Reading large files.
* Writing files.
* Processing HTTP request bodies.
* Sending HTTP responses.
* Transferring data over network sockets.
* Compressing and decompressing files.
* Processing real-time data.
* Connecting multiple data-processing operations.

# 🗁 What Are Streams?

A stream is an abstraction for handling data incrementally.

Data is processed in smaller pieces called chunks.

Consider reading a large file.

**Without Streams**

```text
Large File
    |
    v
Load Entire File into Memory
    |
    v
Process Complete Data
    |
    v
Application
```

**With Streams**

```text
Large File
    |
    v
Read Chunk 1 ──► Process
    |
    v
Read Chunk 2 ──► Process
    |
    v
Read Chunk 3 ──► Process
    |
    v
Continue Until Complete
```

Streams reduce memory consumption and allow data processing to begin before the entire dataset is available.

# 🗁 Why Streams Are Important

Consider downloading a file that is several gigabytes in size.

Reading the entire file into memory before processing it can consume substantial memory.

Streams allow the application to process the file incrementally.

Important benefits include:

* Lower memory consumption.
* Incremental data processing.
* Efficient file handling.
* Better support for large datasets.
* Data transformation during transfer.
* Improved integration between APIs.
* Backpressure management.
* Efficient network communication.

Streams are fundamental to building scalable Node.js applications.

# 🗁 Importing the Stream Module

The Stream module is built into Node.js.

No external installation is required.

**ES Modules**

```javascript
import {
  Readable,
  Writable,
  Duplex,
  Transform,
  pipeline,
} from "node:stream";
```

**CommonJS**

```javascript
const {
  Readable,
  Writable,
  Duplex,
  Transform,
  pipeline,
} = require("node:stream");
```

Node.js also provides several stream-related utilities through `node:stream/promises`.

Example:

```javascript
import {
  pipeline,
} from "node:stream/promises";
```

# 🗁 Types of Streams

Node.js provides four fundamental stream types.

| Stream Type | Purpose |
| --- | --- |
| Readable | Provides data for reading |
| Writable | Accepts data for writing |
| Duplex | Supports both reading and writing |
| Transform | Reads data, transforms it, and produces output |

Each type has a different responsibility.

```mermaid
flowchart TD
    A["Node.js Streams"]

    A --> B["Readable Stream"]
    A --> C["Writable Stream"]
    A --> D["Duplex Stream"]
    A --> E["Transform Stream"]

    B --> B1["Produces data"]
    C --> C1["Consumes data"]
    D --> D1["Reads and writes data"]
    E --> E1["Reads, transforms,<br/>and writes data"]

    B1 --> F["Data Chunks"]
    C1 --> F
    D1 --> F
    E1 --> F

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style C fill:#fef3c7,stroke:#d97706,color:#78350f
    style D fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style E fill:#ffedd5,stroke:#ea580c,color:#7c2d12
```

# 🗁 Readable Streams

A Readable stream represents a source from which data can be consumed.

Examples include:

* Reading files.
* Receiving HTTP requests.
* Reading data from sockets.
* Receiving data from other processes.

Node.js provides the `Readable` class.

Example:

```javascript
import { Readable } from "node:stream";

const readable = Readable.from([
  "Hello",
  " ",
  "Node.js",
]);

readable.on("data", (chunk) => {
  console.log(chunk);
});

readable.on("end", () => {
  console.log("Reading completed");
});
```

Output:

```text
Hello
Node.js
Reading completed
```

The stream emits chunks as they become available to the consumer.

# 🗁 Creating a Custom Readable Stream

You can create a custom Readable stream by extending the `Readable` class.

The `_read()` method is responsible for producing data when the stream requests it.

Example:

```javascript
import { Readable } from "node:stream";

class NumberStream extends Readable {
  constructor(max) {
    super();

    this.current = 1;
    this.max = max;
  }

  _read() {
    if (this.current > this.max) {
      this.push(null);
      return;
    }

    this.push(String(this.current));

    this.current++;
  }
}

const stream = new NumberStream(5);

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.on("end", () => {
  console.log("Stream completed");
});
```

Output:

```text
1
2
3
4
5
Stream completed
```

Calling `push(null)` indicates that no more data will be produced.

The stream implementation should respect the backpressure signal returned by `push()` when producing large amounts of data.

# 🗁 Readable Stream Modes

Readable streams support two primary consumption modes.

**Flowing Mode**

In flowing mode, data is delivered automatically through a `data` event listener or another flowing-mode mechanism.

Example:

```javascript
import { Readable } from "node:stream";

const stream = Readable.from([
  "Node",
  " ",
  "Streams",
]);

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

**Paused Mode**

In paused mode, the consumer explicitly requests data.

Example:

```javascript
import { Readable } from "node:stream";

const stream = Readable.from([
  "Node",
  " ",
  "Streams",
]);

stream.on("readable", () => {
  let chunk;

  while ((chunk = stream.read()) !== null) {
    console.log(chunk.toString());
  }
});
```

Paused mode is useful when the consumer needs explicit control over reading.

Avoid mixing consumption styles unnecessarily because switching between flowing and paused modes can make stream behavior harder to reason about.

# 🗁 Reading Files with Streams

The filesystem module provides `createReadStream()` for reading files incrementally.

Example:

```javascript
import { createReadStream } from "node:fs";

const stream = createReadStream("large-file.txt", {
  encoding: "utf8",
});

stream.on("data", (chunk) => {
  console.log(chunk);
});

stream.on("end", () => {
  console.log("File reading completed");
});

stream.on("error", (error) => {
  console.error("Reading error:", error.message);
});
```

This approach avoids loading the entire file into memory.

The `highWaterMark` option controls the internal buffering threshold, not a guarantee that every emitted chunk will have exactly that size.

Example:

```javascript
const stream = createReadStream("large-file.txt", {
  highWaterMark: 64 * 1024,
});
```

This configures a 64 KB buffering threshold for the file stream.

# 🗁 Writable Streams

A Writable stream represents a destination to which data can be written.

Examples include:

* Writing files.
* Sending HTTP responses.
* Writing to network sockets.
* Sending data to another process.
* Writing to standard output.

Node.js provides the `Writable` class.

Example:

```javascript
import { Writable } from "node:stream";

const writable = new Writable({
  write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  },
});

writable.write("Hello ");
writable.write("Node.js");

writable.end();
```

Output:

```text
Hello
Node.js
```

The `write()` method sends data to the writable stream.

The `end()` method signals that no more data will be written.

# 🗁 Creating a Custom Writable Stream

You can create a custom Writable stream by extending the `Writable` class.

Example:

```javascript
import { Writable } from "node:stream";

class LoggerStream extends Writable {
  _write(chunk, encoding, callback) {
    console.log("Log:", chunk.toString());

    callback();
  }
}

const logger = new LoggerStream();

logger.write("Application started\n");

logger.write("Request received\n");

logger.end("Application finished\n");
```

Output:

```text
Log: Application started

Log: Request received

Log: Application finished
```

The `_write()` method processes each incoming chunk.

Its callback must be invoked when processing is complete, or supplied with an error when processing fails.

# 🗁 Writable Stream Methods

Common Writable stream methods include:

| Method | Description |
| --- | --- |
| `write()` | Writes data to the stream |
| `end()` | Signals that writing is complete |
| `cork()` | Buffers written data |
| `uncork()` | Flushes buffered writes |
| `destroy()` | Destroys the stream |
| `setDefaultEncoding()` | Sets the default string encoding |

Example:

```javascript
import { Writable } from "node:stream";

const writable = new Writable({
  write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  },
});

writable.write("First chunk");

writable.write("Second chunk");

writable.end("Final chunk");
```

# 🗁 Understanding the write() Return Value

The `write()` method returns a boolean.

* `true` means the writable buffer is below its high-water threshold.
* `false` means the producer should wait for the `drain` event before continuing.

Example:

```javascript
const canContinue = writable.write("Some data");

if (!canContinue) {
  writable.once("drain", () => {
    console.log("Writable stream is ready");
  });
}
```

This behavior is essential for implementing backpressure correctly.

# 🗁 Duplex Streams

A Duplex stream supports both readable and writable operations.

It can receive data and produce data independently.

Examples include:

* TCP sockets.
* Network connections.
* Communication channels.
* Custom bidirectional protocols.

Node.js provides the `Duplex` class.

Example:

```javascript
import { Duplex } from "node:stream";

const duplex = new Duplex({
  read() {
    this.push("Data from readable side");

    this.push(null);
  },

  write(chunk, encoding, callback) {
    console.log(
      "Received:",
      chunk.toString()
    );

    callback();
  },
});

duplex.on("data", (chunk) => {
  console.log("Output:", chunk.toString());
});

duplex.write("Input data");

duplex.end();
```

Output:

```text
Received: Input data
Output: Data from readable side
```

The readable and writable sides have independent responsibilities.

# 🗁 Creating a Custom Duplex Stream

You can extend the Duplex class to implement custom bidirectional behavior.

Example:

```javascript
import { Duplex } from "node:stream";

class EchoStream extends Duplex {
  _read() {}

  _write(chunk, encoding, callback) {
    this.push(chunk);

    callback();
  }

  _final(callback) {
    this.push(null);

    callback();
  }
}

const echo = new EchoStream();

echo.on("data", (chunk) => {
  console.log("Echo:", chunk.toString());
});

echo.write("Hello");

echo.end("World");
```

Output:

```text
Echo: Hello
Echo: World
```

This stream writes received data back through its readable side.

# 🗁 Transform Streams

A Transform stream is a special type of Duplex stream.

It receives input through its writable side and produces transformed output through its readable side.

Examples include:

* Compressing data.
* Decompressing data.
* Encrypting data.
* Converting text formats.
* Processing CSV files.
* Modifying data during transfer.

Node.js provides the `Transform` class.

Example:

```javascript
import { Transform } from "node:stream";

const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    const result = chunk.toString().toUpperCase();

    callback(null, result);
  },
});

uppercase.on("data", (chunk) => {
  console.log(chunk.toString());
});

uppercase.write("hello ");

uppercase.end("node.js");
```

Output:

```text
HELLO
NODE.JS
```

The `transform()` method processes incoming chunks and provides transformed output through its callback.

# 🗁 Creating a Custom Transform Stream

You can extend the Transform class to build reusable data-processing components.

Example:

```javascript
import { Transform } from "node:stream";

class UppercaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    const output = chunk
      .toString()
      .toUpperCase();

    callback(null, output);
  }
}

const transform = new UppercaseTransform();

transform.on("data", (chunk) => {
  console.log(chunk.toString());
});

transform.write("node ");

transform.end("streams");
```

Output:

```text
NODE
STREAMS
```

The callback accepts an optional error and transformed data.

# 🗁 Understanding Stream Events

Streams inherit from EventEmitter and expose events describing their lifecycle.

Common events include:

| Event | Description |
| --- | --- |
| `data` | A readable stream provides a chunk |
| `end` | No more readable data is available |
| `finish` | A writable stream has completed writing |
| `error` | An error occurs |
| `close` | The stream or its underlying resource closes |
| `drain` | A writable stream can accept more data after backpressure |
| `readable` | Data is available to read |
| `pipe` | A readable stream is connected to a destination |
| `unpipe` | A readable stream is disconnected from a destination |

Example:

```javascript
import { Readable } from "node:stream";

const stream = Readable.from([
  "Hello",
  "World",
]);

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.on("end", () => {
  console.log("End event");
});

stream.on("close", () => {
  console.log("Close event");
});
```

The `end` and `close` events are different:

* `end` indicates that readable data has been fully consumed.
* `close` indicates that the stream or its underlying resource has closed.

A stream may emit `close` without emitting `end`, such as when it is destroyed before completion.

# 🗁 Piping Streams

The `pipe()` method connects a readable stream to a writable stream.

It automatically transfers data between them.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

const readable = createReadStream("input.txt");

const writable = createWriteStream("output.txt");

readable.pipe(writable);
```

Data flows directly from the input file to the output file.

You do not need to manually handle every chunk.

`pipe()` also coordinates backpressure between the readable and writable streams.

However, it does not automatically provide comprehensive error cleanup across an entire multi-stream pipeline. For that, prefer `pipeline()`.

# 🗁 Understanding Backpressure

Backpressure occurs when a data consumer cannot process incoming data as quickly as the producer generates it.

For example:

* A file reader produces data quickly.
* A network connection sends data slowly.
* The destination cannot accept data at the producer's speed.

Without backpressure management, buffers can grow and consume excessive memory.

Basic architecture:

```text
Fast Producer
      |
      v
 Data Buffer
      |
      v
Slow Consumer
```

Backpressure allows the producer to slow down when the consumer cannot keep up.

In Node.js:

* Readable streams stop producing data when their internal buffering reaches the relevant threshold.
* Writable streams signal pressure by returning `false` from `write()`.
* Writable streams emit `drain` when the buffer has capacity again.

Backpressure is one of the most important concepts in Node.js stream programming.

# 🗁 Handling Backpressure Manually

When writing to a Writable stream, check the return value of `write()`.

Example:

```javascript
import { createWriteStream } from "node:fs";

const writable = createWriteStream("output.txt");

let index = 0;

function writeData() {
  while (index < 100000) {
    const canContinue = writable.write(
      `Line ${index}\n`
    );

    index++;

    if (!canContinue) {
      writable.once("drain", writeData);

      return;
    }
  }

  writable.end();
}

writeData();
```

This example stops writing when the buffer becomes full and resumes after the `drain` event.

The example focuses on backpressure. Production implementations should also handle stream errors and premature closure.

# 🗁 pipeline()

The `pipeline()` method connects multiple streams and provides centralized error handling and cleanup.

It is generally preferred over manually combining several `pipe()` calls.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import { pipeline } from "node:stream/promises";

try {
  await pipeline(
    createReadStream("input.txt"),
    createWriteStream("output.txt")
  );

  console.log("File copied successfully");
} catch (error) {
  console.error("Pipeline failed:", error.message);
}
```

The Promise-based version resolves when the pipeline completes successfully and rejects when an error occurs.

# 🗁 Connecting Multiple Streams

You can connect multiple streams to create a data-processing pipeline.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import { Transform } from "node:stream";

import { pipeline } from "node:stream/promises";

const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      chunk.toString().toUpperCase()
    );
  },
});

await pipeline(
  createReadStream("input.txt"),
  uppercase,
  createWriteStream("output.txt")
);

console.log("Transformation completed");
```

Data flows through the following stages:

```text
input.txt
    |
    v
Readable Stream
    |
    v
Transform Stream
    |
    v
Writable Stream
    |
    v
output.txt
```

This pattern is useful for file processing, compression, encryption, and data conversion.

# 🗁 Stream Object Modes

By default, Node.js streams process data using buffers or strings.

Object mode allows streams to process JavaScript objects.

Example:

```javascript
import { Readable } from "node:stream";

const stream = Readable.from(
  [
    { id: 1, name: "John" },
    { id: 2, name: "David" },
  ],
  {
    objectMode: true,
  }
);

stream.on("data", (user) => {
  console.log(user.name);
});
```

Output:

```text
John
David
```

Object mode is useful for processing structured application data.

The `highWaterMark` in object mode represents the number of objects buffered rather than a byte count.

# 🗁 HighWaterMark

`highWaterMark` controls the buffering threshold used by a stream.

It determines how much data a stream attempts to buffer before applying backpressure.

Example:

```javascript
import { Readable } from "node:stream";

const stream = new Readable({
  highWaterMark: 1024,

  read() {
    this.push("Hello");

    this.push(null);
  },
});

console.log(stream.readableHighWaterMark);
```

The exact interpretation depends on the stream mode:

* Byte mode: Buffer size in bytes.
* Object mode: Number of objects.

A high-water mark is a buffering threshold, not a strict maximum memory limit.

# 🗁 Async Iteration with Streams

Readable streams support asynchronous iteration.

This allows you to consume chunks using `for await...of`.

Example:

```javascript
import { createReadStream } from "node:fs";

const stream = createReadStream("large-file.txt", {
  encoding: "utf8",
});

for await (const chunk of stream) {
  console.log(chunk);
}
```

This approach is often easier to read than manually registering `data`, `end`, and `error` event handlers.

You can also process each chunk asynchronously:

```javascript
for await (const chunk of stream) {
  await processChunk(chunk);
}
```

The loop naturally waits for each iteration to complete before requesting the next chunk.

# 🗁 Converting Between Node.js and Web Streams

Node.js supports both traditional Node.js streams and Web Streams.

Web Streams are standardized APIs used by browsers and supported by modern Node.js versions.

The Stream module provides conversion utilities.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const nodeStream = Readable.from([
  "Hello",
  "World",
]);

const webStream = Readable.toWeb(nodeStream);
```

Convert a Web ReadableStream into a Node.js Readable stream:

```javascript
const nodeReadable = Readable.fromWeb(webStream);
```

Other conversion methods are available for compatible readable, writable, and duplex streams.

These APIs are useful when integrating Node.js libraries with Fetch, Web APIs, and other stream-based interfaces.

# 🗁 Stream Destruction

The `destroy()` method destroys a stream.

This is useful when an operation must be cancelled or a stream can no longer continue.

Example:

```javascript
import { Readable } from "node:stream";

const stream = Readable.from([
  "First",
  "Second",
  "Third",
]);

stream.on("data", (chunk) => {
  console.log(chunk.toString());

  stream.destroy();
});

stream.on("close", () => {
  console.log("Stream destroyed");
});
```

Destroying a stream stops further normal processing.

You can also provide an error:

```javascript
stream.destroy(
  new Error("Processing cancelled")
);
```

Attach appropriate error handling when destroying a stream with an error.

# 🗁 Stream Error Handling

Streams can encounter errors during reading, writing, or transformation.

Common causes include:

* Missing files.
* Permission errors.
* Network failures.
* Invalid input.
* Destination write failures.
* Transformation errors.
* Premature connection closure.

When using `pipeline()`, errors are propagated through the pipeline's callback or Promise.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import { pipeline } from "node:stream/promises";

try {
  await pipeline(
    createReadStream("missing.txt"),
    createWriteStream("output.txt")
  );
} catch (error) {
  console.error("Stream error:", error.message);
}
```

This is generally safer than manually wiring every stream event.

# 🗁 Streams in HTTP Servers

HTTP request and response objects are streams.

The incoming request is a Readable stream.

The outgoing response is a Writable stream.

This makes streams useful for transferring large HTTP bodies.

Example:

```javascript
import http from "node:http";

const server = http.createServer(async (request, response) => {
  response.writeHead(200, {
    "Content-Type": "text/plain",
  });

  for await (const chunk of request) {
    response.write(chunk);
  }

  response.end();
});

server.listen(3000);
```

This example echoes the request body back to the client.

A production implementation should enforce body-size limits and handle malformed requests and stream errors.

# 🗁 Streaming Large Files over HTTP

Streams allow files to be sent to clients without loading the complete file into memory.

Example:

```javascript
import http from "node:http";

import { createReadStream } from "node:fs";

import { pipeline } from "node:stream/promises";

const server = http.createServer(async (request, response) => {
  try {
    response.writeHead(200, {
      "Content-Type": "application/octet-stream",
    });

    await pipeline(
      createReadStream("large-file.zip"),
      response
    );
  } catch (error) {
    console.error("File streaming failed:", error.message);

    if (!response.headersSent) {
      response.writeHead(500);

      response.end("Unable to stream file");
    } else {
      response.destroy(error);
    }
  }
});

server.listen(3000);
```

This is useful for building file download endpoints.

In a production file server, also consider file access permissions, path validation, content disposition, caching, and client disconnections.

# 🗁 Compression Streams

Streams can be combined with the built-in compression utilities from `node:zlib`.

For example, gzip compression can be implemented using `createGzip()`.

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import { createGzip } from "node:zlib";

import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("input.txt"),
  createGzip(),
  createWriteStream("input.txt.gz")
);

console.log("Compression completed");
```

The pipeline reads the source file, compresses its contents, and writes the compressed output.

This is useful for:

* File compression.
* HTTP response compression.
* Data archiving.
* Backup systems.

# 🗁 Common Mistakes

**Loading Large Files into Memory**

Use streams when processing large files or datasets.

**Ignoring Backpressure**

Ignoring the `write()` return value can cause excessive buffering.

**Using pipe() Without Error Management**

Use `pipeline()` when connecting multiple streams and requiring reliable error propagation and cleanup.

**Forgetting push(null)**

Custom readable streams must signal the end of their data using `push(null)`.

**Forgetting the Writable Callback**

Custom writable streams must complete each write operation by calling the callback.

**Confusing end and finish**

`end` is a readable-stream completion event, while `finish` indicates writable-stream completion.

**Assuming Every Chunk Has a Fixed Size**

Chunk sizes can vary depending on the source, buffering, and implementation.

**Mixing Stream Consumption Modes**

Avoid unnecessary switching between flowing and paused modes.

**Ignoring Stream Errors**

Always consider how reading, writing, and transformation failures are handled.

# 🗁 Best Practices

* Use streams for large files and continuous data.
* Prefer `pipeline()` for connecting streams.
* Handle stream errors and premature closure.
* Respect backpressure.
* Choose an appropriate `highWaterMark`.
* Use object mode for structured JavaScript objects.
* Prefer async iteration for straightforward sequential consumption.
* Use Transform streams for reusable data-processing operations.
* Avoid loading large datasets entirely into memory.
* Destroy streams when operations are cancelled or no longer needed.
* Validate incoming data before processing it.
* Enforce appropriate resource and request-size limits.
* Use stream pipelines for compression, encryption, and file transformation.

# 🗁 Practical Exercises

* Create a Readable stream.
* Create a Writable stream.
* Extend the Readable class.
* Extend the Writable class.
* Build a Duplex stream.
* Build an uppercase Transform stream.
* Read a large file using `createReadStream()`.
* Write data using `createWriteStream()`.
* Copy a file using `pipe()`.
* Copy a file using `pipeline()`.
* Implement manual backpressure handling.
* Process data using object mode.
* Consume a stream with `for await...of`.
* Compress a file using gzip.
* Build an HTTP file download endpoint.
* Create a stream that filters incoming data.
* Build a CSV processing pipeline.
* Implement stream cancellation.
* Handle errors in a multi-stage pipeline.
* Measure memory usage when processing a large file with and without streams.

# 🗁 Key Takeaways

* Streams process data incrementally through chunks.
* Node.js provides four fundamental stream types: Readable, Writable, Duplex, and Transform.
* Readable streams provide data.
* Writable streams accept data.
* Duplex streams support both reading and writing.
* Transform streams process input and produce transformed output.
* `pipe()` connects streams.
* `pipeline()` provides coordinated error handling and cleanup.
* Backpressure prevents producers from overwhelming consumers.
* `highWaterMark` controls stream buffering thresholds.
* Streams support asynchronous iteration.
* HTTP requests and responses are stream-based.
* Streams are essential for efficient file processing, network communication, and scalable backend applications.
