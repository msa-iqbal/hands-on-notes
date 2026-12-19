# Redis Client Tools

Redis provides several tools and client libraries for connecting to, managing, monitoring, and interacting with Redis servers.

The most commonly used command-line tool is `redis-cli`. It allows developers and administrators to execute Redis commands, inspect server information, troubleshoot connections, and manage data.

Redis can also be accessed through graphical interfaces, programming-language clients, and monitoring tools.

This document covers Redis CLI, interactive and non-interactive execution, useful administrative commands, graphical clients, application libraries, and practical workflows.

# 🗁 Redis Client Overview

A Redis client is a tool or application that communicates with a Redis server using the Redis protocol.

The client sends commands and receives responses.

```text
+---------------------------+
|       Application         |
|                           |
|  Node.js / Python / Java  |
+-------------+-------------+
              |
              v
+---------------------------+
|       Redis Client        |
|                           |
| redis-cli / Client Library|
+-------------+-------------+
              |
              | RESP
              |
              v
+---------------------------+
|       Redis Server        |
|                           |
| Commands / Data / Memory  |
+---------------------------+
```

Common Redis clients include:

| Client | Purpose |
| --- | --- |
| `redis-cli` | Command-line interaction |
| RedisInsight | Graphical Redis management |
| `ioredis` | Node.js Redis client |
| `node-redis` | Official Node.js Redis client |
| `redis-py` | Python Redis client |
| Jedis | Java Redis client |
| Lettuce | Java Redis client |
| StackExchange.Redis | .NET Redis client |
| go-redis | Go Redis client |

# 🗁 Redis CLI

`redis-cli` is the official Redis command-line interface.

It allows you to:

* Connect to Redis servers.
* Execute Redis commands.
* Inspect keys and values.
* Monitor server activity.
* Check memory usage.
* Inspect server statistics.
* Perform administrative operations.

Check whether Redis CLI is installed:

```bash
redis-cli --version
```

Example output:

```text
redis-cli 8.x.x
```

The actual version depends on the installed Redis release.

# 🗁 Connect to Redis

**Connect to a local Redis server**

```bash
redis-cli
```

By default, the CLI attempts to connect to `127.0.0.1` on port `6379`.

**Connect using a specific host and port**

```bash
redis-cli -h 127.0.0.1 -p 6379
```

**Connect using a Redis URI**

```bash
redis-cli -u redis://localhost:6379
```

**Connect to a password-protected server**

```bash
redis-cli -h localhost -p 6379 --askpass
```

**Connect using an ACL username**

```bash
redis-cli -h localhost -p 6379 --user app-user --askpass
```

**Connect to a TLS-enabled Redis server**

```bash
redis-cli \
  -h redis.example.com \
  -p 6380 \
  --tls \
  --cacert /path/to/ca.crt
```

The certificate and connection settings must match the server's TLS configuration.

# 🗁 Interactive Mode

When you run `redis-cli` without supplying a command, it enters interactive mode.

```bash
redis-cli
```

Example:

```text
127.0.0.1:6379>
```

You can now execute Redis commands directly.

```redis
PING
```

Response:

```text
PONG
```

Store a value:

```redis
SET user:1001:name "Alice"
```

Response:

```text
OK
```

Retrieve the value:

```redis
GET user:1001:name
```

Response:

```text
"Alice"
```

Check whether a key exists:

```redis
EXISTS user:1001:name
```

Response:

```text
(integer) 1
```

Delete the key:

```redis
DEL user:1001:name
```

Response:

```text
(integer) 1
```

Exit interactive mode:

```redis
EXIT
```

You can also use `QUIT`.

# 🗁 Non-Interactive Mode

Redis CLI can execute a command directly from the terminal without entering interactive mode.

Example:

```bash
redis-cli PING
```

Response:

```text
PONG
```

Store a value:

```bash
redis-cli SET app:name "Shop API"
```

Retrieve a value:

```bash
redis-cli GET app:name
```

Delete a value:

```bash
redis-cli DEL app:name
```

This approach is useful for:

* Shell scripts.
* Automation.
* Deployment scripts.
* Scheduled maintenance tasks.
* Quick troubleshooting.

**Execute a command on a remote server**

```bash
redis-cli -h 192.168.1.100 -p 6379 INFO server
```

**Execute multiple commands**

```bash
redis-cli SET user:1 "Alice" GET user:1
```

Redis CLI supports multiple commands in a single invocation, but command-line parsing and output formatting should be considered when scripting.

# 🗁 Redis CLI Output Modes

Redis CLI supports different output formats.

**Default output**

```bash
redis-cli GET app:name
```

**Raw output**

```bash
redis-cli --raw GET app:name
```

Raw mode is useful when a script needs the returned value without the CLI's human-readable formatting.

**CSV output**

```bash
redis-cli --csv MGET user:1 user:2 user:3
```

CSV mode is useful for inspecting multiple returned values in a tabular representation.

**RESP output**

```bash
redis-cli --quoted-input --no-raw PING
```

For protocol-level debugging, Redis CLI also provides options such as `--raw`, `--no-raw`, and `--quoted-input`. Choose the output mode according to the command and the expected response.

# 🗁 Redis CLI Useful Commands

The following commands are useful when working with Redis.

**PING**

Checks whether the server responds.

```redis
PING
```

**INFO**

Returns server information and statistics.

```redis
INFO
```

Inspect a specific section:

```redis
INFO server
INFO memory
INFO clients
INFO stats
INFO replication
INFO persistence
INFO keyspace
```

**DBSIZE**

Returns the number of keys in the selected logical database.

```redis
DBSIZE
```

**SELECT**

Switches to another logical database.

```redis
SELECT 1
```

**CLIENT LIST**

Displays connected clients.

```redis
CLIENT LIST
```

**CLIENT INFO**

Returns information about the current client connection.

```redis
CLIENT INFO
```

**CONFIG GET**

Reads configuration parameters.

```redis
CONFIG GET maxmemory
```

**CONFIG SET**

Changes supported runtime configuration parameters.

```redis
CONFIG SET maxmemory 512mb
```

**SLOWLOG GET**

Retrieves slow command log entries.

```redis
SLOWLOG GET 10
```

**LATENCY LATEST**

Displays the latest recorded latency events.

```redis
LATENCY LATEST
```

Some administrative commands may be restricted by Redis ACL permissions or server configuration.

# 🗁 Redis CLI Monitoring

Redis CLI provides tools for observing server behavior.

**MONITOR**

Displays commands processed by the Redis server in real time.

```redis
MONITOR
```

Example output:

```text
1760000000.123456 [0 127.0.0.1:50000] "SET" "user:1" "Alice"
1760000001.123456 [0 127.0.0.1:50000] "GET" "user:1"
```

`MONITOR` is useful for debugging and understanding application behavior.

However, it can generate significant overhead and expose sensitive command arguments. Avoid leaving it enabled in production monitoring workflows.

**SLOWLOG**

Redis records commands whose execution time exceeds the configured slow-log threshold.

Retrieve recent entries:

```redis
SLOWLOG GET 10
```

Check the number of recorded entries:

```redis
SLOWLOG LEN
```

Reset the slow log:

```redis
SLOWLOG RESET
```

**LATENCY DOCTOR**

Analyzes latency events and provides diagnostic information.

```redis
LATENCY DOCTOR
```

Latency monitoring is useful when investigating slow requests, unexpected response times, and server performance problems.

# 🗁 Redis CLI Key Inspection

Redis CLI provides several commands for inspecting keys.

**KEYS**

Returns keys matching a pattern.

```redis
KEYS *
```

Find keys beginning with `user:`:

```redis
KEYS user:*
```

`KEYS` can block the server while scanning a large keyspace. Use it only for small datasets or controlled development environments.

**SCAN**

Iterates through the keyspace incrementally.

```redis
SCAN 0
```

Scan keys matching a pattern:

```redis
SCAN 0 MATCH user:* COUNT 100
```

Unlike `KEYS`, `SCAN` allows incremental iteration and is generally more appropriate for production keyspace inspection.

A complete scan must continue using the returned cursor until Redis returns cursor `0`.

**TYPE**

Checks a key's data type.

```redis
TYPE user:1001
```

**TTL**

Returns the remaining expiration time in seconds.

```redis
TTL session:1001
```

**MEMORY USAGE**

Estimates the memory consumed by a key.

```redis
MEMORY USAGE user:1001
```

# 🗁 Redis CLI Import and Export

Redis CLI provides features for working with command files and bulk data.

**Execute commands from a file**

Create `commands.txt`:

```text
SET app:name "Shop API"
SET app:environment "development"
SET app:version "1.0.0"
```

Execute the file:

```bash
cat commands.txt | redis-cli
```

This is useful for simple command batches.

For large imports, Redis CLI also provides `--pipe`, which is designed for efficient bulk loading.

**Bulk import using pipe mode**

```bash
cat commands.txt | redis-cli --pipe
```

The input must follow the expected Redis protocol format for reliable bulk loading. Ordinary command text is not necessarily valid input for `--pipe`.

**Export data**

Redis does not provide a general-purpose SQL-style export command through `redis-cli`.

For backups, use Redis persistence mechanisms or appropriate backup tooling.

For individual keys, commands such as `DUMP` can produce serialized representations:

```redis
DUMP user:1001
```

The result is a serialized value that can be restored with `RESTORE`, subject to its expiration and compatibility requirements.

# 🗁 RedisInsight

RedisInsight is a graphical interface for working with Redis.

It helps developers and administrators inspect data, execute commands, analyze performance, and manage Redis deployments.

<text-placeholder />

**Main capabilities**

* Browse Redis keys and values.
* Inspect Redis data structures.
* Execute Redis commands.
* Use a graphical workbench.
* Inspect server metrics.
* Analyze memory usage.
* Manage connections.
* Explore Redis modules and supported features.

<text-placeholder />

**Download**

[RedisInsight Official Website](https://redis.io/insight/)

[RedisInsight Documentation](https://redis.io/docs/latest/develop/tools/insight/)

**Typical workflow**

* Install RedisInsight.
* Open the application.
* Create a Redis connection.
* Enter the host and port.
* Configure authentication if required.
* Configure TLS if required.
* Test the connection.
* Browse keys and execute commands.

RedisInsight is particularly useful when working with complex data structures because it provides a visual representation of stored values.

# 🗁 Redis Client Libraries

Applications generally communicate with Redis through language-specific client libraries.

These libraries handle:

* Connection management.
* RESP communication.
* Command serialization.
* Response parsing.
* Authentication.
* Connection pooling or connection reuse.
* Error handling.

The following examples demonstrate commonly used clients.

# 🗁 Node.js: node-redis

`node-redis` is the official Redis client for Node.js.

Install it:

```bash
npm install redis
```

Create a connection:

```javascript
import { createClient } from "redis";

const client = createClient({
  url: "redis://localhost:6379",
});

client.on("error", (error) => {
  console.error("Redis error:", error);
});

await client.connect();

await client.set("user:1001:name", "Alice");

const name = await client.get("user:1001:name");

console.log(name);

await client.close();
```

Expected output:

```text
Alice
```

For long-running applications, create and reuse an appropriately managed Redis client rather than connecting and disconnecting for every request.

# 🗁 Node.js: ioredis

`ioredis` is another widely used Redis client for Node.js.

Install it:

```bash
npm install ioredis
```

Example:

```javascript
import Redis from "ioredis";

const redis = new Redis({
  host: "127.0.0.1",
  port: 6379,
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.set("app:name", "Shop API");

const value = await redis.get("app:name");

console.log(value);

await redis.quit();
```

Both `node-redis` and `ioredis` are commonly used in Node.js applications. Select a client based on its API, feature support, maintenance, and project requirements.

# 🗁 Python: redis-py

`redis-py` is a popular Redis client for Python.

Install it:

```bash
pip install redis
```

Example:

```python
import redis

client = redis.Redis(
    host="localhost",
    port=6379,
    decode_responses=True
)

client.set("user:1001:name", "Alice")

name = client.get("user:1001:name")

print(name)

client.close()
```

Expected output:

```text
Alice
```

The `decode_responses=True` option makes returned string values easier to work with in Python.

# 🗁 Java: Jedis

Jedis is a Redis client for Java.

Add the dependency through Maven:

```xml
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>YOUR_COMPATIBLE_VERSION</version>
</dependency>
```

Example:

```java
import redis.clients.jedis.Jedis;

public class RedisExample {
    public static void main(String[] args) {
        try (Jedis jedis = new Jedis("localhost", 6379)) {
            jedis.set("user:1001:name", "Alice");

            String name = jedis.get("user:1001:name");

            System.out.println(name);
        }
    }
}
```

Replace the version placeholder with a compatible version from the official project documentation.

# 🗁 Choosing a Redis Client

The best client depends on your programming language, framework, and application requirements.

| Client | Language | Typical Use |
| --- | --- | --- |
| node-redis | JavaScript / TypeScript | Node.js applications |
| ioredis | JavaScript / TypeScript | Node.js applications |
| redis-py | Python | Python applications |
| Jedis | Java | Java applications |
| Lettuce | Java | Java applications |
| StackExchange.Redis | C# / .NET | .NET applications |
| go-redis | Go | Go applications |

Consider the following factors:

* Compatibility with your Redis server version.
* Support for Redis commands and data structures.
* Connection lifecycle management.
* TLS and authentication support.
* Cluster and Sentinel support.
* Retry and reconnection behavior.
* Performance under your workload.
* Maintenance and community support.

# 🗁 Redis Client Connection Best Practices

A Redis client connection is a network resource that should be managed properly.

**Reuse connections**

Avoid creating a new connection for every Redis operation.

**Handle errors**

Listen for connection errors and implement appropriate recovery behavior.

**Configure timeouts**

Set connection and command timeouts based on application requirements.

**Use authentication**

Configure ACL credentials when authentication is enabled.

**Use TLS where required**

Encrypt traffic between application clients and Redis servers.

**Avoid excessive connections**

Too many simultaneous connections can consume server and application resources.

**Use separate connections when necessary**

Some Redis operations have connection-specific behavior. For example, Pub/Sub subscriptions and blocking commands may require dedicated connections depending on the client library.

**Manage application shutdown**

Close or gracefully disconnect Redis clients when the application shuts down.

# 🗁 Practical Exercise

Complete the following tasks using Redis CLI and at least one programming-language client.

**Redis CLI**

* Connect to Redis.
* Execute `PING`.
* Create five keys.
* Retrieve the keys.
* Inspect key types.
* Check expiration values.
* Inspect server information.
* Use `SCAN` to find keys matching a pattern.
* Inspect memory usage.
* Retrieve slow-log entries.

**RedisInsight**

* Install RedisInsight.
* Connect to your Redis server.
* Browse existing keys.
* Create a string key.
* Inspect a hash.
* Execute a command through the workbench.
* Review server metrics.

**Node.js client**

* Install `redis`.
* Create a Redis client.
* Connect to Redis.
* Store a user profile value.
* Retrieve the stored value.
* Handle connection errors.
* Close the connection gracefully.

**Challenge: Build a Redis CLI monitoring script**

Create a shell script named `redis-health.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

HOST="127.0.0.1"
PORT="6379"

echo "Checking Redis server..."

if redis-cli -h "$HOST" -p "$PORT" PING | grep -q PONG; then
    echo "Redis is available."

    echo
    echo "Server information:"
    redis-cli -h "$HOST" -p "$PORT" INFO server

    echo
    echo "Memory information:"
    redis-cli -h "$HOST" -p "$PORT" INFO memory
else
    echo "Redis is unavailable."
    exit 1
fi
```

Make it executable:

```bash
chmod +x redis-health.sh
```

Run it:

```bash
./redis-health.sh
```

Extend the script to accept host and port through command-line arguments.

# 🗁 Knowledge Check

* What is a Redis client?
* What is the purpose of `redis-cli`?
* What is the difference between interactive and non-interactive mode?
* How do you connect to a Redis server on a custom port?
* What is the purpose of the `INFO` command?
* What does `DBSIZE` return?
* What is the difference between `KEYS` and `SCAN`?
* What does `MONITOR` do?
* Why should `MONITOR` be used carefully?
* What is RedisInsight?
* What are Redis client libraries?
* What is the difference between `node-redis` and `ioredis`?
* Why should application connections be reused?
* Why might a Pub/Sub subscriber need a dedicated connection?
* How can you execute Redis commands from a shell script?

# 🗁 Key Takeaways

* `redis-cli` is the primary command-line tool for interacting with Redis.
* Interactive mode allows direct command execution.
* Non-interactive mode is useful for automation and scripting.
* `INFO`, `CLIENT LIST`, `SLOWLOG`, and `LATENCY` help inspect server behavior.
* `SCAN` is generally preferable to `KEYS` for incremental production keyspace inspection.
* RedisInsight provides a graphical management interface.
* Application clients are available for JavaScript, Python, Java, Go, .NET, and other languages.
* Reusing connections improves application resource management.
* Authentication, TLS, and connection lifecycle management are important client concerns.

# 🗁 Further Reading

* [Redis CLI Documentation](https://redis.io/docs/latest/develop/tools/cli/)
* [RedisInsight](https://redis.io/insight/)
* [RedisInsight Documentation](https://redis.io/docs/latest/develop/tools/insight/)
* [Redis Node.js Guide](https://redis.io/docs/latest/develop/clients/nodejs/)
* [node-redis GitHub Repository](https://github.com/redis/node-redis)
* [ioredis GitHub Repository](https://github.com/redis/ioredis)
* [redis-py Documentation](https://redis.readthedocs.io/)
* [Jedis GitHub Repository](https://github.com/redis/jedis)
* [Redis Commands Reference](https://redis.io/docs/latest/commands/)
