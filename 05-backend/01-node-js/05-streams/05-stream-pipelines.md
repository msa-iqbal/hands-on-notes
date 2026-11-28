# Node.js Stream Pipelines

Stream pipelines are a way to connect multiple streams so that data can flow through several processing stages.

Instead of manually reading data from one stream and writing it to another, Node.js provides APIs for connecting streams efficiently.

A typical pipeline might:

* Read data from a file.
* Transform or filter the data.
* Compress the data.
* Write the result to another file.

Stream pipelines are especially useful when processing large datasets because they allow data to move incrementally without requiring the entire dataset to be loaded into memory.

# 🗁 What Are Stream Pipelines?

A stream pipeline connects multiple streams into a processing chain.

Each stream performs a specific operation and passes its output to the next stream.

Example:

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
   Another Transform
           |
           v
    Writable Stream
           |
           v
      Output File
```

Consider a file-processing application:

* A readable stream reads a file.
* A transform stream modifies its contents.
* Another transform compresses the data.
* A writable stream saves the result.

Each stage processes data incrementally.

# 🗁 Understanding pipe()

The `pipe()` method connects a readable stream to a writable stream.

It automatically manages data flow between the two streams.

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

The readable stream sends its data to the writable stream.

When the readable stream ends, the destination writable stream is automatically ended by default.

The `pipe()` method returns the destination stream, allowing multiple streams to be connected.

# 🗁 Connecting Multiple Streams with pipe()

You can chain multiple `pipe()` calls to create a processing pipeline.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createGzip,
} from "node:zlib";

const source = createReadStream("input.txt");
const gzip = createGzip();
const destination = createWriteStream("input.txt.gz");

source
  .pipe(gzip)
  .pipe(destination);
```

The processing sequence is:

```text
input.txt
    |
    v
createReadStream()
    |
    v
createGzip()
    |
    v
createWriteStream()
    |
    v
input.txt.gz
```

The file is read, compressed, and written incrementally.

# 🗁 Understanding pipe() Limitations

Although `pipe()` is convenient, it does not provide complete pipeline error management.

For example, a readable stream can encounter an error while the destination is still open.

A basic `pipe()` chain does not automatically destroy all connected streams when an error occurs.

This means the application may need additional error handling and cleanup logic.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

const source = createReadStream("input.txt");
const destination = createWriteStream("output.txt");

source.on("error", (error) => {
  console.error("Source error:", error.message);
});

destination.on("error", (error) => {
  console.error("Destination error:", error.message);
});

source.pipe(destination);
```

This handles errors from both streams, but managing the lifecycle of a larger pipeline manually can become complicated.

For connected stream workflows, Node.js provides `pipeline()`.

# 🗁 Understanding pipeline()

The `pipeline()` function connects streams and provides coordinated error handling and cleanup.

It is available through `node:stream`.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  pipeline,
} from "node:stream";

pipeline(
  createReadStream("input.txt"),
  createWriteStream("output.txt"),
  (error) => {
    if (error) {
      console.error("Pipeline failed:", error.message);
      return;
    }

    console.log("Pipeline completed");
  }
);
```

The callback receives an error when the pipeline fails.

If the pipeline completes successfully, the callback receives `null`.

`pipeline()` also handles important stream lifecycle operations, including destroying connected streams when an error occurs.

This makes it safer than manually connecting streams with multiple `pipe()` calls.

# 🗁 Using pipeline() with Transform Streams

A common use case is connecting a readable stream, one or more transform streams, and a writable stream.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createGzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream";

pipeline(
  createReadStream("input.txt"),
  createGzip(),
  createWriteStream("output.txt.gz"),
  (error) => {
    if (error) {
      console.error(error.message);
      return;
    }

    console.log("Compression completed");
  }
);
```

The pipeline automatically connects the streams in the order they are provided.

Each stage receives the previous stage's output.

# 🗁 Using the Promise-Based pipeline()

Node.js also provides a Promise-based version of `pipeline()` through `node:stream/promises`.

This version is particularly convenient with `async` and `await`.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createGzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream/promises";

async function compressFile() {
  try {
    await pipeline(
      createReadStream("input.txt"),
      createGzip(),
      createWriteStream("output.txt.gz")
    );

    console.log("Compression completed");
  } catch (error) {
    console.error("Compression failed:", error.message);
  }
}

await compressFile();
```

The Promise resolves when the pipeline completes successfully.

It rejects when a stream encounters an error.

This approach makes asynchronous stream processing easier to integrate with application logic.

# 🗁 Using pipeline() with Multiple Transform Streams

A pipeline can contain several transformation stages.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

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

const addPrefix = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      `PROCESSED: ${chunk}`
    );
  },
});

await pipeline(
  createReadStream("input.txt"),
  uppercase,
  addPrefix,
  createWriteStream("output.txt")
);

console.log("Processing completed");
```

The processing sequence is:

```text
Input File
    |
    v
Readable Stream
    |
    v
Uppercase Transform
    |
    v
Prefix Transform
    |
    v
Writable Stream
    |
    v
Output File
```

Each transform performs one responsibility.

This makes stream processing easier to organize and maintain.

# 🗁 Using pipeline() with Async Generators

The Promise-based `pipeline()` API supports asynchronous generators as pipeline stages.

This allows you to perform custom asynchronous processing without creating a separate `Transform` class for every operation.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

async function* uppercase(source) {
  for await (const chunk of source) {
    yield chunk.toString().toUpperCase();
  }
}

await pipeline(
  createReadStream("input.txt"),
  uppercase,
  createWriteStream("output.txt")
);

console.log("Processing completed");
```

The async generator receives chunks from the previous stage and yields transformed output.

This is useful when transformation logic is easier to express using asynchronous iteration.

# 🗁 Using Async Generators for Data Filtering

Async generators can also filter data inside a pipeline.

Example:

```javascript
import {
  Readable,
  Writable,
} from "node:stream";

import {
  pipeline,
} from "node:stream/promises";

async function* filterEvenNumbers(source) {
  for await (const number of source) {
    if (number % 2 === 0) {
      yield number;
    }
  }
}

const source = Readable.from(
  [1, 2, 3, 4, 5, 6],
  {
    objectMode: true,
  }
);

const destination = new Writable({
  objectMode: true,

  write(number, encoding, callback) {
    console.log(number);

    callback();
  },
});

await pipeline(
  source,
  filterEvenNumbers,
  destination
);
```

Output:

```text
2
4
6
```

The generator only produces values that satisfy the filtering condition.

# 🗁 Using AbortSignal with pipeline()

Long-running stream operations may need to be cancelled.

The Promise-based `pipeline()` API supports an `AbortSignal`.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

const controller = new AbortController();

const timeout = setTimeout(() => {
  controller.abort();
}, 5000);

try {
  await pipeline(
    createReadStream("large-file.txt"),
    createWriteStream("output.txt"),
    {
      signal: controller.signal,
    }
  );

  console.log("Pipeline completed");
} catch (error) {
  if (error.name === "AbortError") {
    console.log("Pipeline cancelled");
  } else {
    console.error("Pipeline failed:", error.message);
  }
} finally {
  clearTimeout(timeout);
}
```

The `AbortController` provides a way to request cancellation.

When the signal is aborted, the pipeline is destroyed and the Promise rejects.

The example uses a timeout to demonstrate cancellation. In a real application, cancellation may be triggered by a user action, an HTTP request being disconnected, or an application shutdown.

# 🗁 Understanding finished()

Node.js provides the `finished()` utility for monitoring the completion or failure of a stream.

It is available through `node:stream`.

Example using the callback API:

```javascript
import {
  createReadStream,
} from "node:fs";

import {
  finished,
} from "node:stream";

const stream = createReadStream("input.txt");

finished(stream, (error) => {
  if (error) {
    console.error("Stream failed:", error.message);
    return;
  }

  console.log("Stream finished");
});

stream.resume();
```

The `finished()` function reports when a stream has completed or failed.

It is useful when you need to observe the lifecycle of an individual stream.

# 🗁 Promise-Based finished()

Node.js also provides a Promise-based version through `node:stream/promises`.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

import {
  finished,
} from "node:stream/promises";

const stream = createReadStream("input.txt");

try {
  stream.resume();

  await finished(stream);

  console.log("Reading completed");
} catch (error) {
  console.error(error.message);
}
```

The Promise resolves when the stream finishes or closes according to the utility's completion rules.

By default, `finished()` checks the relevant readable and writable completion states. Its `readable` and `writable` options can be used to select which sides to monitor.

It does not connect streams or transfer data. That is the responsibility of `pipe()` and `pipeline()`.

# 🗁 Understanding pipeline() vs pipe()

Both methods connect streams, but they serve different levels of responsibility.

| Feature | `pipe()` | `pipeline()` |
| --- | --- | --- |
| Connects streams | Yes | Yes |
| Supports multiple stages | Yes, through chaining | Yes |
| Error coordination | Limited | Coordinated |
| Stream cleanup on failure | Requires additional care | Automatically managed |
| Promise support | No built-in Promise API | Yes, through `node:stream/promises` |
| Cancellation with AbortSignal | Not directly provided by `pipe()` | Supported by Promise-based pipeline |
| Best use | Simple stream connections | Reliable stream workflows |

For most multi-stage processing tasks, prefer `pipeline()`.

# 🗁 Understanding pipeline() vs finished()

These APIs solve different problems.

| `pipeline()` | `finished()` |
| --- | --- |
| Connects streams | Monitors a stream |
| Transfers data between stages | Observes completion or failure |
| Coordinates errors across connected streams | Reports lifecycle completion |
| Handles connected stream cleanup | Does not connect or destroy a pipeline |
| Useful for data processing | Useful for lifecycle monitoring |

Use `pipeline()` to build a stream workflow.

Use `finished()` when you need to know whether a particular stream has completed.

# 🗁 Understanding pipeline() with HTTP Responses

Stream pipelines can be used to send files as HTTP responses.

Example:

```javascript
import {
  createServer,
} from "node:http";

import {
  createReadStream,
} from "node:fs";

import {
  pipeline,
} from "node:stream";

const server = createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/octet-stream",
  });

  pipeline(
    createReadStream("large-file.bin"),
    res,
    (error) => {
      if (error) {
        console.error("Download failed:", error.message);
      }
    }
  );
});

server.listen(3000);
```

The file is read incrementally and streamed to the HTTP response.

A production server should also account for failures that happen after response headers have been sent. `pipeline()` may destroy the response when an error occurs, so attempting to send another HTTP error response afterward is generally not possible.

# 🗁 Building a File Compression Utility

A practical example is a utility that compresses a file using a stream pipeline.

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createGzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream/promises";

async function compressFile(input, output) {
  try {
    await pipeline(
      createReadStream(input),
      createGzip(),
      createWriteStream(output)
    );

    console.log(`Compressed: ${input}`);
    console.log(`Output: ${output}`);
  } catch (error) {
    console.error(
      "Compression failed:",
      error.message
    );

    throw error;
  }
}

await compressFile(
  "database-backup.sql",
  "database-backup.sql.gz"
);
```

This utility can process large backup files without loading their complete contents into memory.

# 🗁 Building a Data Processing Pipeline

A pipeline can combine several stages to process structured data.

Example:

```javascript
import {
  Readable,
  Transform,
  Writable,
} from "node:stream";

import {
  pipeline,
} from "node:stream/promises";

const users = [
  { id: 1, name: "John", active: true },
  { id: 2, name: "Sarah", active: false },
  { id: 3, name: "David", active: true },
];

const source = Readable.from(users, {
  objectMode: true,
});

const filterActiveUsers = new Transform({
  objectMode: true,

  transform(user, encoding, callback) {
    if (user.active) {
      callback(null, user);
      return;
    }

    callback();
  },
});

const formatUser = new Transform({
  objectMode: true,

  transform(user, encoding, callback) {
    callback(
      null,
      `${user.id}: ${user.name}`
    );
  },
});

const destination = new Writable({
  objectMode: true,

  write(value, encoding, callback) {
    console.log(value);

    callback();
  },
});

await pipeline(
  source,
  filterActiveUsers,
  formatUser,
  destination
);
```

Output:

```text
1: John
3: David
```

The pipeline separates data sourcing, filtering, formatting, and output responsibilities.

# 🗁 Understanding Stream Composition

Node.js provides `compose()` through `node:stream`.

It allows multiple streams to be combined into a single duplex stream.

This is useful when building reusable stream-processing components.

Example:

```javascript
import {
  compose,
  Transform,
} from "node:stream";

const uppercase = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      chunk.toString().toUpperCase()
    );
  },
});

const addPrefix = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      `OUTPUT: ${chunk}`
    );
  },
});

const processor = compose(
  uppercase,
  addPrefix
);

processor.on("data", (chunk) => {
  console.log(chunk.toString());
});

processor.write("hello node.js");
processor.end();
```

Output:

```text
OUTPUT: HELLO NODE.JS
```

The composed stream exposes a combined interface.

Unlike `pipeline()`, which connects streams for a particular processing operation, `compose()` creates a reusable composed stream.

# 🗁 Understanding Stream Pipeline Errors

Errors can occur at any stage of a pipeline.

For example:

```text
Readable
    |
    v
Transform A
    |
    v
Transform B
    |
    v
Writable
```

Possible failures include:

* The source file cannot be opened.
* A transformation fails.
* Compression fails.
* The destination cannot be written.
* A network connection closes unexpectedly.

With `pipeline()`, an error is propagated through the connected workflow.

Example:

```javascript
import {
  Readable,
  Transform,
  Writable,
} from "node:stream";

import {
  pipeline,
} from "node:stream/promises";

const source = Readable.from([
  "10",
  "20",
  "invalid",
  "40",
]);

const parser = new Transform({
  transform(chunk, encoding, callback) {
    const number = Number(chunk);

    if (!Number.isFinite(number)) {
      callback(
        new Error(`Invalid number: ${chunk}`)
      );

      return;
    }

    callback(null, number);
  },
});

const destination = new Writable({
  objectMode: true,

  write(number, encoding, callback) {
    console.log(number);

    callback();
  },
});

try {
  await pipeline(
    source,
    parser,
    destination
  );
} catch (error) {
  console.error("Pipeline failed:", error.message);
}
```

The invalid input causes the transform to fail.

The pipeline rejects, and the application handles the error in one place.

# 🗁 Best Practices

* Prefer `pipeline()` for multi-stage stream processing.
* Use `node:stream/promises` when working with `async` and `await`.
* Handle pipeline failures with `try...catch` or an appropriate callback.
* Use `AbortSignal` when operations need cancellation.
* Use async generators for transformations that are naturally expressed with asynchronous iteration.
* Keep individual transformation stages focused on one responsibility.
* Avoid accumulating entire datasets in memory.
* Respect backpressure throughout the pipeline.
* Use `finished()` when monitoring individual stream lifecycles.
* Use `compose()` when you need to create a reusable combined stream.
* Account for HTTP response behavior when a pipeline fails after headers have been sent.
* Clean up external resources when implementing custom streams.
* Avoid manually managing every stream event when `pipeline()` already provides the required coordination.

# 🗁 Practical Exercises

* Connect a readable stream to a writable stream using `pipe()`.
* Build a file-copying utility using `pipe()`.
* Connect a gzip transform using `pipe()`.
* Rewrite the same utility using `pipeline()`.
* Use the Promise-based `pipeline()` API.
* Build a pipeline with multiple transform stages.
* Convert text to uppercase inside a pipeline.
* Filter records using a transform stream.
* Process data using an async generator.
* Build a file compression utility.
* Build a file decompression utility.
* Cancel a running pipeline using `AbortController`.
* Monitor stream completion using `finished()`.
* Create a reusable stream using `compose()`.
* Build an HTTP file-download endpoint using `pipeline()`.
* Introduce an error in a transformation stage and observe how the pipeline handles it.
* Compare error handling between `pipe()` and `pipeline()`.

# 🗁 Key Takeaways

* A stream pipeline connects multiple streams into a processing chain.
* `pipe()` connects readable and writable streams.
* `pipeline()` provides coordinated error handling and cleanup.
* `node:stream/promises` provides a Promise-based `pipeline()` API.
* Async generators can be used as pipeline stages.
* `AbortSignal` supports cancellation of Promise-based pipelines.
* `finished()` monitors the lifecycle of an individual stream.
* `compose()` combines multiple streams into a reusable duplex stream.
* Stream pipelines are useful for compression, file processing, HTTP responses, and large data transformations.
* Pipeline-based processing helps applications avoid loading entire datasets into memory.
