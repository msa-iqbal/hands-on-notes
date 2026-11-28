# Node.js Duplex Streams

Duplex streams are one of the fundamental stream types in Node.js.

They combine the capabilities of readable and writable streams into a single stream.

A duplex stream can receive data and produce data independently.

This makes duplex streams useful for bidirectional communication between two endpoints.

Common examples include:

* TCP network sockets.
* WebSocket connections.
* Communication channels.
* Interactive command-line processes.
* Bidirectional data transfer.
* Custom communication protocols.

# 🗁 What Are Duplex Streams?

A duplex stream is a stream that is both readable and writable.

It supports two independent operations:

* Writing data into the stream.
* Reading data from the stream.

Unlike a traditional readable or writable stream, a duplex stream supports both directions.

Example:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  write(chunk, encoding, callback) {
    console.log(
      "Received:",
      chunk.toString()
    );

    callback();
  },

  read(size) {
    this.push("Hello from Duplex");
    this.push(null);
  },
});

stream.write("Hello Node.js");

stream.on("data", (chunk) => {
  console.log(
    "Output:",
    chunk.toString()
  );
});

stream.end();
```

The writable side receives data through `write()`.

The readable side produces data through `push()`.

Both sides operate independently.

# 🗁 Understanding Duplex Stream Architecture

A duplex stream combines two separate stream interfaces.

```text
           Duplex Stream
        +-------------------+
        |                   |
Input ->|  Writable Side    |
        |                   |
        |-------------------|
        |                   |
Output<-|  Readable Side    |
        |                   |
        +-------------------+
```

The writable side accepts incoming data.

The readable side produces outgoing data.

For example, a TCP socket can receive bytes from a remote client and send bytes back to that client.

# 🗁 Creating a Duplex Stream

Node.js provides the `Duplex` class through the `node:stream` module.

You can create a custom duplex stream by extending this class or using its constructor options.

Example using constructor options:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  write(chunk, encoding, callback) {
    console.log(
      "Incoming:",
      chunk.toString()
    );

    callback();
  },

  read() {
    this.push("Outgoing data");
    this.push(null);
  },
});

stream.write("Client message");

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});

stream.end();
```

The `write()` and `read()` implementations control different sides of the stream.

# 🗁 Extending the Duplex Class

You can create reusable duplex stream implementations by extending the `Duplex` class.

Example:

```javascript
import {
  Duplex,
} from "node:stream";

class EchoStream extends Duplex {
  constructor() {
    super();

    this.messages = [];
  }

  _write(chunk, encoding, callback) {
    this.messages.push(chunk);

    callback();
  }

  _read() {
    while (this.messages.length > 0) {
      const message = this.messages.shift();

      if (!this.push(message)) {
        return;
      }
    }

    this.push(null);
  }
}

const stream = new EchoStream();

stream.on("data", (chunk) => {
  console.log("Received:", chunk.toString());
});

stream.write("Hello");
stream.write("Node.js");

stream.end();
```

This example demonstrates the two sides of a duplex stream.

However, a production duplex implementation needs more careful coordination between incoming writes and outgoing reads. The example is intentionally simple and ends its readable side when `_read()` runs, so it is not suitable for an ongoing interactive echo channel.

# 🗁 Understanding _write()

The `_write()` method belongs to the writable side.

It processes data supplied through `write()`.

Example:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  write(chunk, encoding, callback) {
    console.log(
      "Writable side:",
      chunk.toString()
    );

    callback();
  },

  read() {},
});

stream.write("Incoming message");
stream.end();
```

The callback indicates that the current write operation has completed.

If processing fails, pass an error to the callback.

# 🗁 Understanding _read()

The `_read()` method belongs to the readable side.

It supplies data when the consumer requests more.

Example:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  write(chunk, encoding, callback) {
    callback();
  },

  read() {
    this.push("First message");
    this.push("Second message");
    this.push(null);
  },
});

stream.on("data", (chunk) => {
  console.log(chunk.toString());
});
```

Calling `push(null)` signals the end of the readable side.

The writable side can still have its own independent lifecycle.

# 🗁 Independent Readable and Writable Lifecycles

One important characteristic of duplex streams is that their readable and writable sides have independent lifecycles.

For example:

* The writable side may finish while the readable side remains active.
* The readable side may end while the writable side still accepts data.
* Either side may encounter an error.
* The complete stream can be destroyed, affecting both sides.

Consider a network connection.

The remote endpoint might stop sending data while your application can still send a final response.

This is why duplex streams are useful for communication systems.

# 🗁 Understanding Duplex Stream Options

Duplex streams support several options.

| Option | Description |
| --- | --- |
| `allowHalfOpen` | Controls whether one side can remain open after the other side ends |
| `readableObjectMode` | Enables object mode for the readable side |
| `writableObjectMode` | Enables object mode for the writable side |
| `readableHighWaterMark` | Sets the readable buffering threshold |
| `writableHighWaterMark` | Sets the writable buffering threshold |
| `decodeStrings` | Controls conversion of string writes into Buffers |
| `encoding` | Specifies the default encoding for string writes |

Example:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  readableObjectMode: true,
  writableObjectMode: true,

  readableHighWaterMark: 10,
  writableHighWaterMark: 10,

  write(value, encoding, callback) {
    console.log("Input:", value);

    callback();
  },

  read() {
    this.push({
      message: "Output data",
    });

    this.push(null);
  },
});

stream.on("data", (value) => {
  console.log("Output:", value);
});

stream.write({
  message: "Input data",
});

stream.end();
```

The readable and writable sides can use different buffering configurations and modes.

# 🗁 Understanding Half-Open Connections

A half-open connection occurs when one direction of communication is closed while the other direction remains open.

Duplex streams support this behavior.

The `allowHalfOpen` option controls what happens when the readable side ends.

By default, it is `true` for a custom `Duplex` stream.

When set to `false`, Node.js automatically ends the writable side after the readable side ends.

Example:

```javascript
import {
  Duplex,
} from "node:stream";

const stream = new Duplex({
  allowHalfOpen: false,

  read() {
    this.push("Response");
    this.push(null);
  },

  write(chunk, encoding, callback) {
    console.log(chunk.toString());

    callback();
  },
});

stream.on("end", () => {
  console.log("Readable side ended");
});

stream.on("finish", () => {
  console.log("Writable side finished");
});

stream.resume();
```

This behavior is useful when both directions should close together.

When half-open behavior is enabled, the application can keep writing after the readable side has ended.

# 🗁 TCP Sockets as Duplex Streams

TCP sockets are one of the most common examples of duplex streams in Node.js.

A TCP socket can send and receive data over the same connection.

Node.js provides TCP socket functionality through `node:net`.

Example:

```javascript
import {
  createServer,
} from "node:net";

const server = createServer((socket) => {
  console.log("Client connected");

  socket.on("data", (chunk) => {
    console.log(
      "Client:",
      chunk.toString()
    );

    socket.write(
      "Server received your message"
    );
  });

  socket.on("end", () => {
    console.log("Client ended its writable side");
  });

  socket.on("error", (error) => {
    console.error(error.message);
  });

  socket.on("close", () => {
    console.log("Connection closed");
  });
});

server.listen(4000, () => {
  console.log("TCP server listening on port 4000");
});
```

The socket acts as both:

* A readable stream for receiving client data.
* A writable stream for sending server data.

A TCP socket is also a special `Duplex` stream with additional networking functionality.

# 🗁 Creating a TCP Client

You can create a TCP client using `createConnection()` from `node:net`.

Example:

```javascript
import {
  createConnection,
} from "node:net";

const client = createConnection({
  host: "127.0.0.1",
  port: 4000,
});

client.on("connect", () => {
  console.log("Connected to server");

  client.write("Hello from client");
});

client.on("data", (chunk) => {
  console.log(
    "Server:",
    chunk.toString()
  );

  client.end();
});

client.on("end", () => {
  console.log("Server ended its writable side");
});

client.on("error", (error) => {
  console.error(error.message);
});

client.on("close", () => {
  console.log("Client connection closed");
});
```

Run the TCP server first, then execute the client.

The client sends data through the writable side and receives the response through the readable side.

# 🗁 Understanding Duplex Stream Backpressure

Duplex streams have separate buffering and backpressure behavior for their readable and writable sides.

The writable side uses the return value of `write()`.

The readable side uses the return value of `push()`.

For the writable side:

```javascript
const canContinue = stream.write(
  "Some data"
);

if (!canContinue) {
  stream.once("drain", () => {
    console.log("Writable side can accept more data");
  });
}
```

For the readable side:

```javascript
const canContinue = this.push(
  "Some output"
);

if (!canContinue) {
  return;
}
```

When `push()` returns `false`, the producer should stop pushing additional data until `_read()` is called again.

The readable and writable sides must be managed independently.

# 🗁 Duplex Stream vs Readable Stream

| Readable Stream | Duplex Stream |
| --- | --- |
| Only provides data | Provides and accepts data |
| Has a readable side | Has readable and writable sides |
| Uses `push()` | Uses `push()` and `write()` |
| Commonly represents a data source | Commonly represents a communication channel |
| Example: File read stream | Example: TCP socket |

# 🗁 Duplex Stream vs Writable Stream

| Writable Stream | Duplex Stream |
| --- | --- |
| Only accepts data | Accepts and provides data |
| Uses `write()` | Uses `write()` and `push()` |
| Has a writable lifecycle | Has independent readable and writable lifecycles |
| Example: File write stream | Example: TCP socket |

# 🗁 Duplex Stream vs Transform Stream

A duplex stream can read and write data independently.

A transform stream is a specialized duplex stream that transforms data as it passes through.

| Duplex Stream | Transform Stream |
| --- | --- |
| Accepts and produces data independently | Produces output based on incoming input |
| Does not require input-output transformation | Designed for transformation |
| Uses `_read()` and `_write()` | Uses `_transform()` |
| Example: TCP socket | Example: Compression stream |

Transform streams are covered in the next topic.

# 🗁 Practical Use Cases

Duplex streams are useful for:

* TCP communication.
* Interactive network protocols.
* Bidirectional data transfer.
* WebSocket communication.
* Custom communication channels.
* Database communication layers.
* Process communication.
* Encryption and decryption systems.
* Client-server messaging.

# 🗁 Best Practices

* Understand that readable and writable sides have independent lifecycles.
* Handle errors from both directions.
* Respect readable and writable backpressure separately.
* Use `allowHalfOpen` intentionally.
* Clean up resources when connections close.
* Avoid pushing data after the readable side has ended.
* Avoid writing after the writable side has ended.
* Use object mode only when structured objects are required.
* Use separate high-water marks when the two directions have different requirements.
* Prefer existing Node.js networking APIs when they already provide the required duplex behavior.

# 🗁 Practical Exercises

* Create a custom duplex stream.
* Implement `_read()` and `_write()`.
* Create a duplex stream that receives messages and produces responses.
* Experiment with readable and writable object modes.
* Configure separate readable and writable high-water marks.
* Observe independent readable and writable lifecycles.
* Experiment with `allowHalfOpen`.
* Build a TCP server using `node:net`.
* Build a TCP client that communicates with the server.
* Send multiple messages over a single TCP connection.
* Implement a simple request-response protocol.
* Handle socket errors and connection closure.
* Experiment with backpressure on both sides.
* Compare readable, writable, and duplex streams.

# 🗁 Key Takeaways

* Duplex streams are both readable and writable.
* They support bidirectional data transfer.
* Node.js provides the `Duplex` class through `node:stream`.
* `_read()` controls the readable side.
* `_write()` controls the writable side.
* Readable and writable lifecycles are independent.
* `allowHalfOpen` controls half-open behavior.
* Readable and writable sides have separate buffering thresholds.
* Backpressure must be handled independently for both directions.
* TCP sockets are practical examples of duplex streams.
* Transform streams are specialized duplex streams that transform incoming data.
