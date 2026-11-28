# Node.js Transform Streams

Transform streams are a specialized type of duplex stream in Node.js.

They allow data to be modified, processed, or converted while it moves through a stream.

A transform stream receives input through its writable side and produces corresponding output through its readable side.

This makes transform streams particularly useful for:

* Data compression.
* Data decompression.
* Encryption and decryption.
* Text processing.
* Data serialization.
* Data format conversion.
* Filtering and modifying data.
* Processing large files incrementally.

# 🗁 What Are Transform Streams?

A transform stream is a duplex stream that transforms incoming data into outgoing data.

Unlike a regular duplex stream, where reading and writing are independent, a transform stream connects the two operations through a transformation process.

```text
       Incoming Data
             |
             v
     +----------------+
     | Writable Side  |
     +----------------+
             |
             v
     +----------------+
     | Transformation |
     |     Logic      |
     +----------------+
             |
             v
     +----------------+
     | Readable Side  |
     +----------------+
             |
             v
       Transformed Data
```

Example:

```javascript
import {
  Transform,
} from "node:stream";

const stream = new Transform({
  transform(chunk, encoding, callback) {
    const result = chunk
      .toString()
      .toUpperCase();

    callback(null, result);
  },
});

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.write("hello ");
stream.write("node.js");

stream.end();
```

Output:

```text
HELLO
NODE.JS
```

The stream receives lowercase text and produces uppercase text.

# 🗁 Understanding the Transform Class

Node.js provides the `Transform` class through the `node:stream` module.

It extends the duplex stream abstraction.

A transform stream has:

* A writable side for receiving input.
* A transformation mechanism for processing input.
* A readable side for producing output.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const transformer = new Transform({
  transform(chunk, encoding, callback) {
    callback(
      null,
      chunk.toString().toUpperCase()
    );
  },
});
```

The `transform()` method is responsible for processing incoming chunks.

Its callback determines when processing is complete and provides the transformed output.

# 🗁 Understanding the _transform() Method

The `_transform()` method is the primary method used to implement custom transformation logic.

It receives three arguments:

| Argument | Description |
| --- | --- |
| `chunk` | Incoming data |
| `encoding` | Encoding information for string chunks |
| `callback` | Signals completion and optionally supplies output or an error |

Example:

```javascript
import {
  Transform,
} from "node:stream";

class UppercaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    const result = chunk
      .toString()
      .toUpperCase();

    callback(null, result);
  }
}

const stream = new UppercaseTransform();

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.write("hello");
stream.write("world");

stream.end();
```

Output:

```text
HELLO
WORLD
```

The callback follows this general pattern:

```javascript
callback(error, output);
```

* `callback(null, output)` provides transformed data.
* `callback(error)` reports a transformation failure.
* `callback()` completes processing without producing output.

The callback must be called exactly once for each transformation operation.

# 🗁 Extending the Transform Class

You can create reusable transform streams by extending the `Transform` class.

Example:

```javascript
import {
  Transform,
} from "node:stream";

class NumberTransform extends Transform {
  constructor() {
    super({
      objectMode: true,
    });
  }

  _transform(number, encoding, callback) {
    const result = number * 2;

    callback(null, result);
  }
}

const stream = new NumberTransform();

stream.on("data", (value) => {
  console.log(value);
});

stream.write(10);
stream.write(20);
stream.write(30);

stream.end();
```

Output:

```text
20
40
60
```

This example receives numbers and produces their doubled values.

# 🗁 Understanding _flush()

The `_flush()` method allows a transform stream to perform final processing after all incoming data has been processed.

It is useful when a transformation requires additional work at the end of the input.

Examples include:

* Completing a partially processed record.
* Emitting remaining buffered data.
* Finalizing an output format.
* Completing a parser.
* Producing final summary information.

Example:

```javascript
import {
  Transform,
} from "node:stream";

class SummaryTransform extends Transform {
  constructor() {
    super({
      objectMode: true,
    });

    this.total = 0;
  }

  _transform(number, encoding, callback) {
    this.total += number;

    callback(null, number);
  }

  _flush(callback) {
    this.push({
      total: this.total,
    });

    callback();
  }
}

const stream = new SummaryTransform();

stream.on("data", (value) => {
  console.log(value);
});

stream.write(10);
stream.write(20);
stream.write(30);

stream.end();
```

Output:

```text
10
20
30
{ total: 60 }
```

The `_flush()` method runs after all input has been processed and before the readable side finishes.

# 🗁 Understanding Object Mode

Transform streams support object mode.

Object mode allows them to receive and produce arbitrary JavaScript values instead of only byte-oriented chunks.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const stream = new Transform({
  objectMode: true,

  transform(user, encoding, callback) {
    const result = {
      ...user,
      fullName: `${user.firstName} ${user.lastName}`,
    };

    callback(null, result);
  },
});

stream.on("data", (user) => {
  console.log(user);
});

stream.write({
  firstName: "John",
  lastName: "Doe",
});

stream.end();
```

Output:

```text
{
  firstName: 'John',
  lastName: 'Doe',
  fullName: 'John Doe'
}
```

Object mode is useful for transforming structured application data.

# 🗁 Separate Readable and Writable Object Modes

A transform stream can use different modes for its input and output.

The available options include:

* `writableObjectMode`
* `readableObjectMode`
* `writableHighWaterMark`
* `readableHighWaterMark`

Example:

```javascript
import {
  Transform,
} from "node:stream";

const stream = new Transform({
  writableObjectMode: true,
  readableObjectMode: false,

  transform(value, encoding, callback) {
    const output = Buffer.from(
      JSON.stringify(value)
    );

    callback(null, output);
  },
});

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.write({
  id: 1,
  name: "John",
});

stream.end();
```

This stream accepts JavaScript objects and produces Buffer output.

Separate modes are useful when converting between structured application data and byte-oriented formats.

# 🗁 Transforming Text Data

Transform streams are useful for processing text incrementally.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const trimTransform = new Transform({
  transform(chunk, encoding, callback) {
    const result = chunk
      .toString()
      .trim();

    callback(null, result);
  },
});

trimTransform.on("data", (chunk) => {
  console.log(chunk.toString());
});

trimTransform.write("  Hello  ");
trimTransform.write("  Node.js  ");

trimTransform.end();
```

Output:

```text
Hello
Node.js
```

This example trims each chunk independently.

For transformations that depend on complete lines, words, or records, remember that a chunk boundary can occur anywhere. You may need to buffer incomplete records between `_transform()` calls and finish processing them in `_flush()`.

# 🗁 Transforming JSON Data

A transform stream can convert structured input into serialized JSON output.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const jsonTransform = new Transform({
  writableObjectMode: true,

  transform(value, encoding, callback) {
    const json = JSON.stringify(value);

    callback(null, `${json}\n`);
  },
});

jsonTransform.on("data", (chunk) => {
  console.log(chunk.toString());
});

jsonTransform.write({
  id: 1,
  name: "John",
});

jsonTransform.write({
  id: 2,
  name: "Sarah",
});

jsonTransform.end();
```

Output:

```json
{"id":1,"name":"John"}
{"id":2,"name":"Sarah"}
```

This pattern is useful for generating newline-delimited JSON files.

# 🗁 Filtering Data with Transform Streams

Transform streams can also filter incoming data.

A transform does not have to produce output for every input chunk.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const evenNumberFilter = new Transform({
  objectMode: true,

  transform(number, encoding, callback) {
    if (number % 2 === 0) {
      callback(null, number);
      return;
    }

    callback();
  },
});

evenNumberFilter.on("data", (number) => {
  console.log(number);
});

evenNumberFilter.write(1);
evenNumberFilter.write(2);
evenNumberFilter.write(3);
evenNumberFilter.write(4);

evenNumberFilter.end();
```

Output:

```text
2
4
```

Calling the callback without output means that the current input produces no output chunk.

# 🗁 Compressing Data with Transform Streams

Node.js provides built-in compression streams through `node:zlib`.

Common compression formats include:

* Gzip.
* Deflate.
* Brotli.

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

await pipeline(
  createReadStream("input.txt"),
  createGzip(),
  createWriteStream("input.txt.gz")
);

console.log("Compression completed");
```

The data flows through three stages:

```text
input.txt
    |
    v
Readable Stream
    |
    v
Gzip Transform
    |
    v
Writable Stream
    |
    v
input.txt.gz
```

The gzip stream compresses incoming data and produces compressed output.

Using `pipeline()` also provides coordinated error handling and stream cleanup.

# 🗁 Decompressing Data with Transform Streams

Node.js provides `createGunzip()` for decompressing gzip data.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createGunzip,
} from "node:zlib";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  createReadStream("input.txt.gz"),
  createGunzip(),
  createWriteStream("restored.txt")
);

console.log("Decompression completed");
```

The gzip file is read incrementally, decompressed, and written to the destination file.

This avoids loading the complete compressed or decompressed file into memory.

# 🗁 Encrypting Data with Transform Streams

Encryption can be implemented as a streaming transformation.

Node.js provides cryptographic stream implementations through `node:crypto`.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  createCipheriv,
  randomBytes,
} from "node:crypto";

import {
  pipeline,
} from "node:stream/promises";

const key = randomBytes(32);
const iv = randomBytes(16);

const cipher = createCipheriv(
  "aes-256-cbc",
  key,
  iv
);

await pipeline(
  createReadStream("secret.txt"),
  cipher,
  createWriteStream("secret.enc")
);

console.log("Encryption completed");
```

This example demonstrates streaming encryption using AES-256-CBC.

The encryption key and initialization vector must be securely retained if the file needs to be decrypted later.

For production encryption of stored data, authenticated encryption such as AES-256-GCM is generally preferable because it also detects tampering. Authenticated modes require storing the authentication tag and verifying it during decryption.

Never hardcode encryption keys in application source code or commit them to a repository.

# 🗁 Understanding Transform Stream Backpressure

Transform streams have both readable and writable sides.

Each side has its own buffering threshold.

Backpressure can occur when:

* Input arrives faster than transformation logic can process it.
* Transformed output is produced faster than the consumer can read it.
* The output destination becomes slower.

Node.js coordinates stream flow through the writable and readable sides.

For custom transform implementations, avoid producing unlimited output or retaining large amounts of input in application-level buffers.

The `callback()` in `_transform()` should be called when the current input has been processed. Node.js can then coordinate further input according to stream buffering and backpressure.

# 🗁 Understanding _destroy()

The `_destroy()` method allows a custom transform stream to clean up resources when the stream is destroyed.

Example:

```javascript
import {
  Transform,
} from "node:stream";

class CustomTransform extends Transform {
  _transform(chunk, encoding, callback) {
    callback(null, chunk);
  }

  _destroy(error, callback) {
    console.log("Cleaning up transform resources");

    callback(error);
  }
}

const stream = new CustomTransform();

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.write("Hello");

stream.destroy();
```

This method is useful when a custom transformation uses external resources that need cleanup.

# 🗁 Handling Transform Stream Errors

Transformation logic can fail because of:

* Invalid input.
* Parsing errors.
* Serialization errors.
* Compression failures.
* Encryption failures.
* External resource failures.

Example:

```javascript
import {
  Transform,
} from "node:stream";

const jsonParser = new Transform({
  writableObjectMode: false,
  readableObjectMode: true,

  transform(chunk, encoding, callback) {
    try {
      const result = JSON.parse(
        chunk.toString()
      );

      callback(null, result);
    } catch (error) {
      callback(error);
    }
  },
});

jsonParser.on("data", (value) => {
  console.log(value);
});

jsonParser.on("error", (error) => {
  console.error(
    "Transformation failed:",
    error.message
  );
});

jsonParser.write('{"id":1,"name":"John"}');
jsonParser.end();
```

This example assumes each incoming chunk contains one complete JSON document.

In real streaming applications, chunk boundaries are not guaranteed to align with JSON document boundaries. A proper parser must buffer and identify complete records before parsing them.

For connected stream workflows, `pipeline()` is generally the preferred way to propagate errors.

# 🗁 Transform Streams vs Other Stream Types

| Stream Type | Main Responsibility | Example |
| --- | --- | --- |
| Readable | Produces data | `createReadStream()` |
| Writable | Accepts data | `createWriteStream()` |
| Duplex | Reads and writes independently | TCP socket |
| Transform | Modifies data between input and output | `createGzip()` |

A transform stream is a specialized duplex stream.

It connects incoming data processing with outgoing data production.

# 🗁 Practical Use Cases

Transform streams are commonly used for:

* Compressing files.
* Decompressing files.
* Encrypting data.
* Decrypting data.
* Parsing text.
* Formatting JSON.
* Filtering records.
* Converting data formats.
* Processing CSV records.
* Sanitizing data.
* Generating reports.
* Processing large datasets.
* Building data transformation pipelines.

# 🗁 Best Practices

* Use `Transform` when incoming data must be converted into outgoing data.
* Implement `_transform()` carefully.
* Use `_flush()` for final buffered data.
* Call the transformation callback exactly once.
* Handle transformation errors.
* Respect stream backpressure.
* Avoid retaining unnecessary chunks in memory.
* Use object mode for structured data.
* Consider separate readable and writable modes.
* Handle chunk boundaries correctly when processing records.
* Use `pipeline()` to connect transformation stages.
* Prefer Node.js built-in compression and cryptographic stream implementations when appropriate.
* Use authenticated encryption for sensitive stored data.
* Keep encryption keys and initialization vectors under appropriate security controls.

# 🗁 Practical Exercises

* Create a transform stream that converts text to uppercase.
* Create a transform stream that converts text to lowercase.
* Build a number-doubling transform.
* Create a stream that filters even numbers.
* Implement a custom `_transform()` method.
* Implement `_flush()` to emit a final summary.
* Transform JavaScript objects into JSON.
* Convert objects into newline-delimited JSON.
* Create a text-trimming transform.
* Build a line-based transformation that handles chunks split across line boundaries.
* Compress a large file using gzip.
* Decompress a gzip file.
* Encrypt a file using a streaming cipher.
* Implement a custom data-format conversion.
* Experiment with readable and writable object modes.
* Handle invalid input and transformation errors.
* Connect multiple transforms using `pipeline()`.

# 🗁 Key Takeaways

* Transform streams modify data as it passes through a stream.
* A transform stream is a specialized duplex stream.
* Node.js provides the `Transform` class through `node:stream`.
* `_transform()` implements the transformation logic.
* `_flush()` handles final processing.
* Transform streams support byte mode and object mode.
* Readable and writable sides can use separate buffering configurations.
* A transform can produce zero, one, or multiple output chunks for an input operation.
* Backpressure coordinates input and output flow.
* Node.js provides compression transforms through `node:zlib`.
* Cryptographic stream implementations are available through `node:crypto`.
* Transform streams are useful for compression, encryption, parsing, filtering, and data conversion.
