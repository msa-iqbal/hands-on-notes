# Streaming

Streaming is a technique for processing and transferring data incrementally rather than loading an entire dataset or file into memory before processing it.

Instead of waiting for all data to become available, a stream allows an application to consume or produce data in smaller pieces called chunks.

Streaming is particularly useful in backend development when working with:

* Large file uploads and downloads.
* Video and audio delivery.
* Real-time data processing.
* Database query results.
* HTTP request and response bodies.
* Log processing.
* Data imports and exports.
* Network communication.

Node.js has built-in stream support, making it possible to process large amounts of data efficiently.

# 🗁 What Is Streaming?

Consider downloading a file that is 2 GB in size.

Without streaming, an application might load the entire file into memory before sending it to the client.

With streaming, the application reads a small portion, sends it, and continues with the next portion.

**Without streaming:**

```text
File (2 GB)
    |
    v
Load entire file into memory
    |
    v
Send complete file
    |
    v
Client
```

**With streaming:**

```text
File (2 GB)
    |
    v
Read Chunk 1
    |
    v
Send Chunk 1
    |
    v
Read Chunk 2
    |
    v
Send Chunk 2
    |
    v
Read Chunk 3
    |
    v
Send Chunk 3
    |
    v
   ...
    |
    v
Client
```

The application does not need to hold the entire file in memory.

# 🗁 Why Streaming Matters

Streaming provides several advantages.

**Lower memory consumption**

Only a limited amount of data needs to be buffered at a time.

**Improved responsiveness**

Processing can begin before the entire dataset has arrived.

**Better scalability**

Applications can handle larger files and more concurrent operations without allocating memory proportional to every complete file.

**Efficient data transfer**

Data can flow directly between sources and destinations.

**Pipeline processing**

Multiple operations can be connected so that output from one operation becomes input for another.

Streaming is especially important for applications that handle large datasets or continuous data sources.

# 🗁 Streams in Node.js

Node.js provides a built-in `stream` module.

```javascript
import {
  Readable,
  Writable,
  Duplex,
  Transform,
} from "node:stream";
```

Node.js defines four fundamental stream types:

* Readable.
* Writable.
* Duplex.
* Transform.

Each type represents a different data-flow capability.

# 🗁 Readable Streams

A readable stream produces data that an application can consume.

Examples include:

* Reading files.
* Receiving HTTP request bodies.
* Reading database results through supported streaming APIs.
* Receiving data from network connections.

Create a readable stream using the filesystem module:

```javascript
import fs from "node:fs";

const readable = fs.createReadStream(
  "large-file.txt"
);

readable.on("data", (chunk) => {
  console.log("Received chunk:", chunk.length);
});

readable.on("end", () => {
  console.log("Reading completed");
});

readable.on("error", (error) => {
  console.error("Read error:", error);
});
```

The `data` event is emitted when a chunk becomes available in flowing mode.

The `end` event indicates that no more data is available.

The `error` event reports a stream failure.

# 🗁 Writable Streams

A writable stream accepts data from an application.

Examples include:

* Writing files.
* Sending HTTP responses.
* Writing logs.
* Writing data to network connections.

Example:

```javascript
import fs from "node:fs";

const writable = fs.createWriteStream(
  "output.txt"
);

writable.write("Hello ");

writable.write("Node.js Streams!");

writable.end();
```

The `write()` method sends data into the writable stream.

The `end()` method indicates that no more data will be written.

The `finish` event is emitted after all data has been flushed to the underlying system.

```javascript
writable.on("finish", () => {
  console.log("Writing completed");
});

writable.on("error", (error) => {
  console.error("Write error:", error);
});
```

# 🗁 Duplex Streams

A duplex stream supports both reading and writing.

The readable and writable sides operate independently.

Examples include:

* TCP sockets.
* Some network communication channels.
* Bidirectional data connections.

Conceptually:

```text
          Duplex Stream
        +---------------+
Input ->| Readable Side |
        |               |
Output<-| Writable Side |
        +---------------+
```

Example using a TCP socket:

```javascript
import net from "node:net";

const socket = net.connect({
  port: 3000,
  host: "localhost",
});

socket.on("data", (chunk) => {
  console.log("Received:", chunk.toString());
});

socket.write("Hello server!");
```

The socket can send and receive data through the same connection.

# 🗁 Transform Streams

A transform stream is a duplex stream that modifies or processes data as it passes through.

Examples include:

* Compressing data.
* Decompressing data.
* Encrypting data.
* Converting text formats.
* Transforming records.
* Modifying file contents.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    const result = chunk
      .toString()
      .toUpperCase();

    callback(null, result);
  },
});

uppercase.on("data", (chunk) => {
  console.log(chunk.toString());
});

uppercase.write("hello ");
uppercase.write("world");

uppercase.end();
```

Output:

```text
HELLO
WORLD
```

A transform stream receives input, processes it, and makes the resulting data available through its readable side.

# 🗁 Stream Types Comparison

| Stream type | Reads | Writes | Main purpose |
| --- | --- | --- | --- |
| Readable | Yes | No | Produce data |
| Writable | No | Yes | Consume data |
| Duplex | Yes | Yes | Bidirectional communication |
| Transform | Yes | Yes | Process data between input and output |

# 🗁 Stream Modes

Node.js readable streams support two common consumption modes.

**Flowing mode**

Data is delivered automatically through the `data` event.

```javascript
readable.on("data", (chunk) => {
  console.log(chunk);
});
```

**Paused mode**

Data is consumed explicitly using methods such as `read()`.

```javascript
readable.on("readable", () => {
  let chunk;

  while ((chunk = readable.read()) !== null) {
    console.log(chunk);
  }
});
```

A readable stream can switch between these modes depending on how it is consumed.

Modern applications often use `pipe()` or `pipeline()` to connect streams rather than manually managing stream modes.

# 🗁 Stream Chunks

A chunk is a portion of data transferred through a stream.

Depending on the stream, a chunk may be:

* A Buffer.
* A string.
* Another supported JavaScript value in object mode.

Example:

```javascript
const chunk = Buffer.from("Hello");

console.log(chunk);
console.log(chunk.toString());
console.log(chunk.length);
```

Output:

```text
<Buffer 48 65 6c 6c 6f>
Hello
5
```

Chunk boundaries are implementation details.

An application must not assume that each chunk corresponds to a complete logical record, line, JSON object, or network message.

For example, a JSON document may arrive in several chunks. The consumer must accumulate or incrementally parse the data correctly.

# 🗁 Connecting Streams with Pipe

The `pipe()` method connects a readable stream to a writable stream.

Data flows automatically from the source to the destination.

Example:

```javascript
import fs from "node:fs";

const source = fs.createReadStream(
  "input.txt"
);

const destination = fs.createWriteStream(
  "output.txt"
);

source.pipe(destination);
```

The data-flow architecture:

```text
Readable Stream
      |
      | pipe()
      v
Writable Stream
```

This avoids manually handling each chunk.

However, `pipe()` alone does not provide complete error propagation and cleanup across an entire multi-stream pipeline.

For more robust stream handling, use `pipeline()`.

# 🗁 Pipeline API

Node.js provides `pipeline()` through the `node:stream` module.

It connects multiple streams and handles important lifecycle concerns, including error propagation and stream destruction.

Example:

```javascript
import fs from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  fs.createReadStream("input.txt"),
  fs.createWriteStream("output.txt")
);

console.log("File copied successfully");
```

The promise-based API allows normal asynchronous error handling with `try...catch`.

```javascript
try {
  await pipeline(
    fs.createReadStream("input.txt"),
    fs.createWriteStream("output.txt")
  );
} catch (error) {
  console.error("Pipeline failed:", error);
}
```

For production applications, `pipeline()` is generally preferable to manually wiring multiple streams together.

# 🗁 Backpressure

Backpressure is a flow-control mechanism that prevents a fast producer from overwhelming a slower consumer.

Consider a situation where:

* A readable stream produces 100 MB of data per second.
* A writable stream can consume only 10 MB per second.

Without flow control, buffered data can continue accumulating, increasing memory usage.

Backpressure allows the producer to slow down when the destination cannot keep up.

```text
Fast Producer
     |
     | Produces data quickly
     v
+------------------+
| Writable Buffer  |
|                  |
| Buffer filling   |
+------------------+
     |
     | Consumer is slower
     v
Slow Consumer
     |
     v
Backpressure
     |
     v
Producer slows down
```

Backpressure is essential for stable stream processing.

# 🗁 Understanding write() and drain

The writable stream's `write()` method returns a Boolean.

* `true`: The data was accepted without exceeding the stream's configured buffering threshold.
* `false`: The producer should wait for the `drain` event before continuing to write.

Example:

```javascript
import fs from "node:fs";

const writable = fs.createWriteStream(
  "output.txt"
);

function writeData() {
  let canContinue = true;

  while (canContinue) {
    canContinue = writable.write(
      "Some data\n"
    );
  }

  if (!canContinue) {
    writable.once("drain", writeData);
  } else {
    writable.end();
  }
}

writeData();
```

This example demonstrates the writable stream's backpressure mechanism.

When `write()` returns `false`, the application pauses writing until the `drain` event indicates that the buffer has become available for more data.

In more complex pipelines, prefer `pipeline()` instead of implementing backpressure manually.

# 🗁 HighWaterMark

`highWaterMark` defines a buffering threshold for streams.

Example:

```javascript
import fs from "node:fs";

const readable = fs.createReadStream(
  "large-file.txt",
  {
    highWaterMark: 64 * 1024,
  }
);
```

This configures a 64 KB buffering threshold for the readable stream.

Important considerations:

* It is a threshold, not a strict maximum memory limit.
* It influences when readable streams stop requesting more data.
* It influences when writable streams signal backpressure.
* Its units depend on the stream mode.
* Object-mode streams count objects rather than bytes.

The default value depends on the stream implementation and Node.js version.

Increasing `highWaterMark` may improve throughput in some situations, but it can also increase memory consumption.

# 🗁 Streaming Files in Node.js

File streaming is one of the most common backend use cases.

### 🖆 Copying a file

```javascript
import fs from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  fs.createReadStream("source.zip"),
  fs.createWriteStream("backup.zip")
);
```

The application copies data incrementally.

### 🖆 Transforming a file

```javascript
import fs from "node:fs";

import {
  Transform,
} from "node:stream";

import {
  pipeline,
} from "node:stream/promises";

const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      chunk.toString().toUpperCase()
    );
  },
});

await pipeline(
  fs.createReadStream("input.txt"),
  uppercase,
  fs.createWriteStream("output.txt")
);
```

This creates a pipeline:

```text
Input File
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
Output File
```

For binary data, avoid converting chunks to strings unless the transformation explicitly requires text processing.

# 🗁 Compression Streams

Compression reduces the amount of data transferred or stored.

Node.js provides the `node:zlib` module.

Common compression formats include:

* Gzip.
* Deflate.
* Brotli.

Example using Gzip:

```javascript
import fs from "node:fs";

import {
  createGzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  fs.createReadStream("large-file.txt"),
  createGzip(),
  fs.createWriteStream("large-file.txt.gz")
);
```

Decompressing a Gzip file:

```javascript
import fs from "node:fs";

import {
  createGunzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  fs.createReadStream("large-file.txt.gz"),
  createGunzip(),
  fs.createWriteStream("restored-file.txt")
);
```

Compression can reduce storage and network costs, but it also consumes CPU resources.

Already-compressed formats such as JPEG, MP4, ZIP, and many modern image formats may gain little from additional compression.

# 🗁 HTTP Request and Response Streams

HTTP requests and responses in Node.js are stream-based.

An incoming request can be consumed as a readable stream.

An outgoing response behaves as a writable stream.

Conceptually:

```text
Client
  |
  | Request Body
  v
IncomingMessage
  |
  | Readable
  v
Backend Processing
  |
  | Writable
  v
ServerResponse
  |
  | Response Body
  v
Client
```

This makes streaming useful for:

* Large uploads.
* File downloads.
* Data transformation.
* Proxying HTTP responses.
* Exporting generated files.

Example: stream an uploaded request body directly into a file using Node.js HTTP.

```javascript
import http from "node:http";
import fs from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

const server = http.createServer(
  async (req, res) => {
    if (
      req.method !== "POST" ||
      req.url !== "/upload"
    ) {
      res.writeHead(404);
      res.end("Not found");
      return;
    }

    try {
      await pipeline(
        req,
        fs.createWriteStream("uploaded-file.bin")
      );

      res.writeHead(201, {
        "Content-Type": "application/json",
      });

      res.end(
        JSON.stringify({
          message: "Upload completed",
        })
      );
    } catch (error) {
      if (!res.headersSent) {
        res.writeHead(500);
        res.end("Upload failed");
      } else {
        res.destroy(error);
      }
    }
  }
);

server.listen(3000);
```

This example demonstrates streaming a request body, not a complete production multipart upload handler. A real upload endpoint must also parse multipart boundaries and enforce authentication, file-size limits, validation, and storage policies.

# 🗁 Streaming HTTP Responses

A backend can stream a file directly to an HTTP response.

Example with Express:

```javascript
import fs from "node:fs";
import {
  pipeline,
} from "node:stream/promises";

app.get("/api/files/download", async (req, res, next) => {
  try {
    res.setHeader(
      "Content-Type",
      "application/octet-stream"
    );

    await pipeline(
      fs.createReadStream("large-file.zip"),
      res
    );
  } catch (error) {
    if (res.headersSent) {
      res.destroy(error);
      return;
    }

    next(error);
  }
});
```

The file is sent incrementally.

For production applications, the file should be selected through authorized metadata rather than a hardcoded or user-controlled path.

# 🗁 Streaming and Database Results

Some database drivers and query interfaces support streaming or cursor-based result retrieval.

This is useful when processing large datasets.

Without incremental retrieval:

```javascript
const users = await database.users.findMany();
```

The application may load all matching records into memory.

With cursor-based processing:

```javascript
const cursor = database.users.findManyCursor();

for await (const user of cursor) {
  await processUser(user);
}
```

This is illustrative pseudocode. The actual cursor API depends on the database and its Node.js driver.

For example, MongoDB provides cursor-based iteration.

```javascript
const cursor = collection.find({});

for await (const document of cursor) {
  console.log(document);
}
```

Cursor-based processing reduces the need to retrieve every matching document at once.

However, database cursors still have operational considerations, such as cursor timeouts, batch sizes, connection usage, and proper cleanup.

# 🗁 Object Mode Streams

By default, Node.js streams usually operate on strings or Buffer objects.

Object mode allows streams to process JavaScript objects instead.

Example:

```javascript
import {
  Readable,
  Transform,
} from "node:stream";

const source = Readable.from(
  [
    { name: "Alice", age: 25 },
    { name: "Bob", age: 30 },
    { name: "Charlie", age: 35 },
  ],
  {
    objectMode: true,
  }
);

const transform = new Transform({
  objectMode: true,

  transform(user, encoding, callback) {
    callback(null, {
      ...user,
      active: true,
    });
  },
});

source
  .pipe(transform)
  .on("data", (user) => {
    console.log(user);
  });
```

Object mode is useful for record-based processing.

Its `highWaterMark` is measured in objects rather than bytes.

# 🗁 Streaming and Async Iteration

Readable streams support asynchronous iteration.

This allows developers to process chunks using `for await...of`.

```javascript
import fs from "node:fs";

const readable = fs.createReadStream(
  "large-file.txt",
  {
    encoding: "utf8",
  }
);

for await (const chunk of readable) {
  console.log(chunk);
}
```

This approach is useful when processing data sequentially with normal asynchronous control flow.

For example:

```javascript
for await (const chunk of readable) {
  await processChunk(chunk);
}
```

The consumer naturally controls how quickly it requests more chunks, allowing backpressure to be respected.

# 🗁 Streaming and Cancellation

A stream may need to stop when:

* The client disconnects.
* The user cancels an upload.
* A processing deadline expires.
* The application shuts down.
* An upstream service fails.

Node.js supports `AbortController` for cancellation-aware operations.

Example:

```javascript
import fs from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

const controller = new AbortController();

const timeout = setTimeout(() => {
  controller.abort();
}, 5000);

try {
  await pipeline(
    fs.createReadStream("input.txt"),
    fs.createWriteStream("output.txt"),
    {
      signal: controller.signal,
    }
  );
} catch (error) {
  if (error.name === "AbortError") {
    console.log("Pipeline cancelled");
  } else {
    throw error;
  }
} finally {
  clearTimeout(timeout);
}
```

In a real application, the cancellation signal should be connected to the relevant request or application lifecycle event.

# 🗁 Server-Sent Events and Streaming Responses

Streaming is also useful for sending continuous updates from a server to a client.

Server-Sent Events (SSE) use a persistent HTTP connection through which the server sends event data.

Example Express endpoint:

```javascript
app.get("/api/events", (req, res) => {
  res.setHeader(
    "Content-Type",
    "text/event-stream"
  );

  res.setHeader(
    "Cache-Control",
    "no-cache"
  );

  res.setHeader(
    "Connection",
    "keep-alive"
  );

  res.write("event: connected\n");
  res.write('data: {"status":"ready"}\n\n');

  const interval = setInterval(() => {
    res.write(
      `data: ${JSON.stringify({
        time: new Date().toISOString(),
      })}\n\n`
    );
  }, 5000);

  req.on("close", () => {
    clearInterval(interval);
  });
});
```

The client can receive events using the browser's `EventSource` API.

```javascript
const events = new EventSource("/api/events");

events.onmessage = (event) => {
  console.log(JSON.parse(event.data));
};
```

SSE is useful for:

* Notifications.
* Live progress updates.
* Monitoring dashboards.
* Background job status.
* Live activity feeds.

Unlike WebSockets, SSE primarily supports server-to-client event delivery over HTTP.

# 🗁 Streaming vs Buffering

| Characteristic | Streaming | Buffering |
| --- | --- | --- |
| Data handling | Incremental | Accumulated |
| Memory usage | Usually lower | Can be higher |
| Initial processing | Can start early | Often waits for accumulated data |
| Large files | Well suited | Can be expensive |
| Complexity | Can require lifecycle management | Often simpler |
| Use cases | File transfer, large datasets, live events | Small payloads and simple operations |

Neither approach is universally better.

Buffering is often appropriate for small payloads that need to be inspected or transformed as a whole.

Streaming is preferable when datasets are large, continuous, or can be processed incrementally.

# 🗁 Common Streaming Problems

| Problem | Possible cause | Solution |
| --- | --- | --- |
| Memory usage increases continuously | Backpressure is ignored | Respect writable stream signals |
| Output file is incomplete | Stream errors are not handled | Use `pipeline()` |
| Data is corrupted | Incorrect chunk or encoding handling | Preserve binary data and decode carefully |
| Stream never finishes | Source remains open | Close or end the source correctly |
| Client receives incomplete response | Connection interrupted | Handle cancellation and connection errors |
| Application crashes during transfer | Unhandled stream error | Add proper error handling |
| Processing is too slow | Expensive synchronous operations | Use efficient asynchronous processing |
| Large buffers accumulate | Incorrect buffering configuration | Review `highWaterMark` and consumer speed |
| Memory grows under load | Excessive concurrent streams | Apply concurrency limits |
| Text records split across chunks | Chunk boundaries treated as record boundaries | Implement incremental parsing |

# 🗁 Best Practices

* Use streams for large files and continuous data.
* Prefer `pipeline()` for connecting multiple streams.
* Handle errors across the entire stream pipeline.
* Respect backpressure.
* Avoid buffering large files unnecessarily.
* Configure `highWaterMark` according to workload requirements.
* Preserve binary data when processing files.
* Do not assume chunk boundaries represent complete logical records.
* Support cancellation and client disconnection.
* Limit concurrent resource-intensive streams.
* Clean up temporary resources after failures.
* Monitor memory usage, throughput, and stream failures.
* Use object mode only when processing JavaScript objects.
* Test streaming behavior with large datasets and slow consumers.

# 🗁 Practical Exercises

* Read a large text file using a readable stream.
* Write data to a file using a writable stream.
* Build a transform stream that converts text to uppercase.
* Copy a large file using `pipeline()`.
* Compress a file using Gzip.
* Decompress the generated archive.
* Implement an Express endpoint that streams a file download.
* Stream an HTTP request body into a file.
* Process a large database cursor incrementally.
* Build an object-mode stream that transforms user records.
* Implement a pipeline with cancellation using `AbortController`.
* Build a Server-Sent Events endpoint that reports background job progress.
* Measure memory usage when comparing buffering and streaming.
* Simulate a slow writable destination and observe backpressure.

# 🗁 Key Takeaways

* Streaming processes data incrementally instead of loading everything into memory.
* Node.js provides Readable, Writable, Duplex, and Transform streams.
* `pipe()` connects streams, while `pipeline()` provides stronger error propagation and cleanup.
* Backpressure prevents fast producers from overwhelming slow consumers.
* `highWaterMark` controls stream buffering thresholds.
* Streams are useful for file transfers, compression, HTTP communication, and database processing.
* Async iteration provides a convenient way to consume readable streams.
* Cancellation and error handling are essential for reliable streaming systems.
* SSE uses HTTP streaming for server-to-client updates.

# 🗁 Further Reading

* Node.js — Streams: <https://nodejs.org/api/stream.html>
* Node.js — File System: <https://nodejs.org/api/fs.html>
* Node.js — HTTP: <https://nodejs.org/api/http.html>
* Node.js — Zlib: <https://nodejs.org/api/zlib.html>
* MDN — Streams API: <https://developer.mozilla.org/en-US/docs/Web/API/Streams_API>
* MDN — Server-Sent Events: <https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events>
