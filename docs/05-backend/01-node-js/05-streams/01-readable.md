# Node.js Readable Streams

Readable streams are an important part of Node.js stream processing.

They provide a way to consume data incrementally instead of loading an entire dataset into memory.

This is particularly useful when working with:

* Large files.
* HTTP request bodies.
* HTTP response bodies.
* Network connections.
* Database result streams.
* Compressed data.
* Continuous data sources.

Readable streams allow applications to process data efficiently, especially when datasets are too large to fit comfortably in memory.

# 🗁 What Are Streams?

A stream is an abstraction for handling data incrementally.

Instead of receiving an entire dataset at once, an application receives or processes smaller pieces of data over time.

These pieces are commonly called chunks.

Consider reading a large file.

Without streams:

```javascript
import {
  readFile,
} from "node:fs/promises";

const data = await readFile("large-file.txt");

console.log(data);
```

The entire file is loaded into memory before the application processes it.

With a readable stream:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt");

stream.on("data", (chunk) => {
  console.log(chunk);
});
```

The application receives chunks as they become available.

This reduces the need to hold the entire file in memory.

# 🗁 What Is a Readable Stream?

A readable stream is a stream from which data can be consumed.

It acts as a source of data.

Examples include:

* Reading files.
* Receiving HTTP request data.
* Reading HTTP response bodies.
* Receiving data from network sockets.
* Reading standard input.
* Consuming data from another readable stream.

Node.js provides the `Readable` class through the `node:stream` module.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = Readable.from([
  "Hello",
  " ",
  "Node.js",
]);

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

Output:

```text
Hello
Node.js
```

# 🗁 Understanding Chunks

A chunk is a piece of data transferred through a stream.

A readable stream may produce many chunks before reaching its end.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt", {
  highWaterMark: 1024,
});

stream.on("data", (chunk) => {
  console.log("Chunk size:", chunk.length);
});
```

The `highWaterMark` option controls the buffering threshold used by the stream.

For byte-oriented filesystem streams, it is measured in bytes.

A value of `1024` configures a 1 KB buffering threshold.

Important: `highWaterMark` is not a strict maximum chunk size or a total memory limit. The actual behavior depends on the stream implementation and how data is produced.

# 🗁 Understanding Readable Stream Modes

Readable streams support two main data modes:

* Byte mode.
* Object mode.

**Byte Mode**

In byte mode, chunks are typically represented as `Buffer` objects.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = Readable.from([
  Buffer.from("Hello "),
  Buffer.from("World"),
]);

stream.on("data", (chunk) => {
  console.log(chunk);
});
```

**Object Mode**

In object mode, chunks can be JavaScript values such as objects.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = Readable.from(
  [
    { id: 1, name: "John" },
    { id: 2, name: "Sarah" },
    { id: 3, name: "David" },
  ],
  {
    objectMode: true,
  }
);

stream.on("data", (user) => {
  console.log(user);
});
```

Object mode is useful for processing structured data.

# 🗁 Creating a Readable Stream

You can create a custom readable stream by extending the `Readable` class.

The most important method to implement is `_read()`.

The `_read()` method is called when the stream needs more data.

Example:

```javascript
import {
  Readable,
} from "node:stream";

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

    this.push(
      String(this.current++)
    );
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

The `_read()` method supplies data to the readable stream.

Calling `this.push(null)` signals that no more data will be produced.

# 🗁 Understanding the push() Method

The `push()` method adds data to the readable stream's internal buffer.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = new Readable({
  read() {
    this.push("Hello ");
    this.push("World");
    this.push(null);
  },
});

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

The stream produces two data chunks and then signals its end.

The `push()` method returns a Boolean indicating whether the internal buffer remains below the configured high-water mark.

When it returns `false`, the producer should stop pushing more data until the stream requests additional data.

This behavior helps implement backpressure.

# 🗁 Understanding the read() Method

The `read()` method retrieves data from the internal readable buffer.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = Readable.from([
  "Hello",
  " ",
  "World",
]);

stream.on("readable", () => {
  let chunk;

  while ((chunk = stream.read()) !== null) {
    console.log(chunk.toString());
  }
});

stream.on("end", () => {
  console.log("Reading completed");
});
```

The `readable` event indicates that data can be read from the stream.

Calling `read()` returns available data or `null` when no data is currently available.

The stream may emit another `readable` event when more data becomes available.

# 🗁 Flowing Mode

A readable stream can operate in flowing mode.

In flowing mode, data is delivered automatically through the `data` event.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("message.txt");

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

Registering a `data` listener normally switches the readable stream into flowing mode.

Data is consumed as it becomes available.

This is convenient when the application wants to process incoming chunks immediately.

# 🗁 Paused Mode

In paused mode, the readable stream does not automatically deliver data through `data` events.

The application controls when data is consumed.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("message.txt");

stream.on("data", (chunk) => {
  stream.pause();

  console.log(chunk.toString());

  setTimeout(() => {
    stream.resume();
  }, 1000);
});
```

The stream pauses after each chunk and resumes after one second.

This example demonstrates manual flow control.

For more advanced processing, use the readable stream's `pause()` and `resume()` methods carefully or use an abstraction that naturally handles backpressure.

# 🗁 Switching Between Readable Modes

Readable streams can switch between flowing and paused modes.

Common operations include:

| Operation | Behavior |
| --- | --- |
| Add a `data` listener | Normally enables flowing mode |
| Call `resume()` | Enables flowing mode |
| Call `pause()` | Stops automatic flowing |
| Add a `readable` listener | Uses pull-based consumption |
| Call `read()` | Retrieves buffered data |

Avoid mixing consumption styles unnecessarily.

Using multiple consumption mechanisms on the same stream can make data flow harder to reason about.

# 🗁 Readable Stream Events

Readable streams expose several important events.

| Event | Description |
| --- | --- |
| `data` | Emitted when a chunk is consumed in flowing mode |
| `readable` | Indicates that data can be read |
| `end` | Emitted when no more data is available for reading |
| `close` | Emitted when the stream and its underlying resource are closed |
| `error` | Emitted when an error occurs |

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("message.txt");

stream.on("data", (chunk) => {
  console.log("Received:", chunk.toString());
});

stream.on("end", () => {
  console.log("No more data");
});

stream.on("error", (error) => {
  console.error(error.message);
});

stream.on("close", () => {
  console.log("Stream closed");
});
```

The `end` event means the readable stream has no more data to provide.

The `close` event indicates that the underlying resource has been closed.

A stream may emit `close` after `end`, but the events represent different lifecycle conditions.

# 🗁 Understanding Stream Lifecycle

A typical readable stream follows this general lifecycle:

```text
Stream Created
      |
      v
Data Available
      |
      v
Data Consumed
      |
      v
More Data Available?
      |
   +--+--+
   |     |
  Yes    No
   |     |
   v     v
Read    End
More     |
Data     v
       Close
```

The exact lifecycle depends on the stream implementation.

An error or explicit destruction can terminate the stream before normal completion.

# 🗁 Reading Files with createReadStream()

Node.js provides `createReadStream()` through `node:fs`.

It creates a readable stream for reading files incrementally.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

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
  console.error(error.message);
});
```

The `encoding` option determines how chunks are represented.

Without an encoding, chunks are delivered as `Buffer` objects.

With `utf8`, chunks are delivered as strings.

# 🗁 Reading Files with Custom Buffer Sizes

The `highWaterMark` option can be used to configure a readable stream's buffering threshold.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt", {
  highWaterMark: 64 * 1024,
});

stream.on("data", (chunk) => {
  console.log(
    "Received bytes:",
    chunk.length
  );
});
```

This configures a 64 KB high-water mark.

It can influence buffering and throughput, but it should not be treated as a guaranteed chunk-size limit.

The best value depends on the workload, storage system, and downstream processing speed.

# 🗁 Reading a Specific File Range

Readable file streams support `start` and `end` options.

These options specify byte positions.

The `end` position is inclusive.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt", {
  start: 0,
  end: 99,
});

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

This reads bytes from position 0 through position 99.

That is a maximum range of 100 bytes.

This capability is useful for partial file reads and range-based data processing.

# 🗁 Handling Large Files

Streams are particularly useful when processing large files.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt", {
  encoding: "utf8",
});

let lineCount = 0;

stream.on("data", (chunk) => {
  lineCount += (
    chunk.match(/\n/g) || []
  ).length;
});

stream.on("end", () => {
  console.log("Total lines:", lineCount);
});

stream.on("error", (error) => {
  console.error(error.message);
});
```

This example counts newline characters without loading the entire file into memory.

It counts newline delimiters, so a final line without a trailing newline needs additional handling if the goal is to count logical lines exactly.

# 🗁 Processing Data with Async Iteration

Readable streams support asynchronous iteration.

This allows you to consume chunks using `for await...of`.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

async function readFile() {
  const stream = createReadStream(
    "large-file.txt",
    {
      encoding: "utf8",
    }
  );

  try {
    for await (const chunk of stream) {
      console.log(chunk);
    }
  } catch (error) {
    console.error(
      "Reading failed:",
      error.message
    );
  }
}

await readFile();
```

This approach is often easier to read than manually registering several stream event listeners.

The loop waits for each available chunk before processing the next one.

# 🗁 Reading Standard Input

Node.js exposes standard input through `process.stdin`.

It is a readable stream.

Example:

```javascript
process.stdin.setEncoding("utf8");

process.stdin.on("data", (chunk) => {
  console.log("Received:", chunk);
});
```

Run the program and type input into the terminal.

The application receives the entered data through the readable stream.

# 🗁 HTTP Request as a Readable Stream

Incoming HTTP request bodies are readable streams in Node.js's HTTP API.

Example:

```javascript
import {
  createServer,
} from "node:http";

const server = createServer((req, res) => {
  let body = "";

  req.setEncoding("utf8");

  req.on("data", (chunk) => {
    body += chunk;
  });

  req.on("end", () => {
    console.log("Request body:", body);

    res.writeHead(200, {
      "Content-Type": "text/plain",
    });

    res.end("Request received");
  });

  req.on("error", (error) => {
    console.error(error.message);
  });
});

server.listen(3000);
```

The incoming request is consumed incrementally.

For production applications, request-body size limits and appropriate parsing strategies are important.

Avoid accumulating arbitrarily large request bodies in memory.

# 🗁 HTTP Response as a Readable Stream

The response from Node.js `fetch()` exposes its body as a Web ReadableStream.

Example:

```javascript
const response = await fetch(
  "https://example.com"
);

if (!response.ok) {
  throw new Error(
    `HTTP error: ${response.status}`
  );
}

const reader = response.body.getReader();

try {
  while (true) {
    const {
      done,
      value,
    } = await reader.read();

    if (done) {
      break;
    }

    console.log(value);
  }
} finally {
  reader.releaseLock();
}
```

This example uses the Web Streams API rather than the classic Node.js `Readable` API.

Node.js supports both stream systems.

They can be converted when necessary using the appropriate interoperability methods.

# 🗁 Converting Web Streams to Node.js Readable Streams

Node.js provides interoperability between Web Streams and classic Node.js streams.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const response = await fetch(
  "https://example.com"
);

if (!response.ok || !response.body) {
  throw new Error("Unable to retrieve response body");
}

const nodeStream = Readable.fromWeb(
  response.body
);

nodeStream.on("data", (chunk) => {
  console.log(chunk);
});
```

`Readable.fromWeb()` converts a Web ReadableStream into a Node.js readable stream.

This is useful when integrating modern Fetch APIs with existing Node.js stream-based libraries.

# 🗁 Understanding Backpressure

Backpressure is a mechanism that prevents a data producer from overwhelming a consumer.

Imagine a readable stream producing data faster than the application can process it.

Without proper flow control, buffered data can grow and consume excessive memory.

Readable streams use internal buffering and high-water marks to coordinate data production and consumption.

Important concepts:

* Producer: Supplies data.
* Consumer: Processes data.
* Buffer: Temporarily stores data.
* High-water mark: Defines a buffering threshold.
* Backpressure: Signals that production should slow down.

Example:

```javascript
import {
  Readable,
} from "node:stream";

const stream = Readable.from(
  Array.from(
    { length: 1000 },
    (_, index) => `Item ${index}`
  )
);

for await (const item of stream) {
  await processItem(item);
}
```

The async iteration model allows consumption to control the pace at which the readable stream is consumed.

# 🗁 Destroying a Readable Stream

The `destroy()` method destroys a stream.

It can be used to stop reading when the operation is no longer needed.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt");

stream.on("data", (chunk) => {
  console.log(chunk.toString());

  stream.destroy();
});

stream.on("close", () => {
  console.log("Stream destroyed");
});

stream.on("error", (error) => {
  console.error(error.message);
});
```

Destroying a stream stops further normal consumption and releases associated resources.

A stream can also be destroyed with an error:

```javascript
stream.destroy(
  new Error("Processing cancelled")
);
```

The error should be handled through the stream's error mechanism.

# 🗁 Handling Readable Stream Errors

Readable streams can fail for different reasons.

Examples include:

* A file does not exist.
* Access permission is denied.
* A network connection is interrupted.
* The underlying resource becomes unavailable.
* A custom readable implementation throws an error.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("missing-file.txt");

stream.on("error", (error) => {
  console.error(
    "Stream error:",
    error.code,
    error.message
  );
});
```

For more complex stream workflows, the Promise-based `pipeline()` API is usually preferable because it coordinates error propagation and stream cleanup.

# 🗁 Readable Streams and Memory Efficiency

Consider reading a 2 GB file.

Loading the entire file:

```javascript
import {
  readFile,
} from "node:fs/promises";

const data = await readFile("large-file.bin");

console.log(data.length);
```

This requires memory for the complete file contents, in addition to any other application memory requirements.

Reading incrementally:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.bin");

let totalBytes = 0;

for await (const chunk of stream) {
  totalBytes += chunk.length;
}

console.log("Total bytes:", totalBytes);
```

This processes the file incrementally.

Memory usage is generally much lower because the application does not need to retain the entire file at once.

The actual memory footprint also depends on buffering, chunk sizes, and application-level processing.

# 🗁 Readable Streams vs readFile()

| Readable Streams | readFile() |
| --- | --- |
| Processes data incrementally | Reads the complete file |
| Better suited to large files | Convenient for small and moderate files |
| Supports backpressure | Returns only after the complete file is read |
| More control over data flow | Simpler API |
| Useful for continuous data sources | Useful for straightforward file operations |

Choose based on file size, processing requirements, and memory constraints.

# 🗁 Practical Use Cases

Readable streams are commonly used for:

* Large file processing.
* HTTP request-body handling.
* HTTP response-body consumption.
* File downloads.
* Log processing.
* Data imports and exports.
* CSV processing.
* Network communication.
* Video and audio streaming.
* Reading compressed data.
* Processing continuous event sources.

# 🗁 Best Practices

* Prefer streams when processing large datasets.
* Use `createReadStream()` for incremental file reading.
* Choose an appropriate `highWaterMark`.
* Understand byte mode and object mode.
* Handle stream errors.
* Use `pipeline()` for connected stream workflows.
* Prefer async iteration when it simplifies consumption.
* Avoid mixing flowing and paused consumption styles unnecessarily.
* Respect backpressure.
* Destroy streams when operations are cancelled or no longer needed.
* Apply size limits when consuming untrusted HTTP request bodies.
* Avoid accumulating large amounts of stream data in memory.
* Distinguish Node.js streams from Web Streams when integrating APIs.

# 🗁 Practical Exercises

* Create a readable stream from a string.
* Create a readable stream from an array.
* Extend the `Readable` class.
* Implement a custom `_read()` method.
* Use `push()` to produce chunks.
* Read a file using `createReadStream()`.
* Experiment with different `highWaterMark` values.
* Read a specific range of a file.
* Count lines in a large file.
* Consume a stream using `for await...of`.
* Read data from `process.stdin`.
* Build a basic HTTP server that consumes request data.
* Consume an HTTP response body.
* Convert a Web ReadableStream into a Node.js Readable.
* Pause and resume a readable stream.
* Destroy a stream after a specific condition.
* Handle errors from a readable stream.
* Compare memory usage between `readFile()` and `createReadStream()`.
* Build a large-file processing utility.

# 🗁 Key Takeaways

* Streams process data incrementally.
* A readable stream is a source of data.
* Data is delivered in chunks.
* Node.js provides the `Readable` class through `node:stream`.
* `createReadStream()` reads files incrementally.
* `_read()` supplies data to a custom readable stream.
* `push()` adds data to the readable buffer.
* `push(null)` signals the end of readable data.
* `read()` retrieves buffered data.
* Readable streams support flowing and paused modes.
* Streams expose lifecycle events such as `data`, `readable`, `end`, `close`, and `error`.
* Byte mode typically uses Buffer chunks.
* Object mode supports JavaScript objects as chunks.
* Async iteration provides a convenient way to consume readable streams.
* Backpressure helps prevent producers from overwhelming consumers.
* Readable streams are particularly useful for large files, HTTP bodies, and continuous data sources.
