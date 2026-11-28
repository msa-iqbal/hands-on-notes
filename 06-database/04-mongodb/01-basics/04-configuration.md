# MongoDB Configuration

MongoDB configuration defines how the database server operates, including its storage location, network connectivity, logging behavior, security settings, and operational limits.

Proper configuration helps developers and database administrators control MongoDB behavior, improve reliability, and prepare deployments for different environments.

MongoDB supports configuration through:

* Configuration files.
* Command-line options.
* Environment-specific deployment settings.
* Runtime administrative commands for supported settings.

The primary configuration file is commonly named `mongod.conf`.

# 🗁 MongoDB Configuration File

MongoDB uses a YAML-based configuration file to define server settings.

A typical configuration file looks like this:

```yaml
storage:
  dbPath: /var/lib/mongodb

systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true

net:
  port: 27017
  bindIp: 127.0.0.1

processManagement:
  timeZoneInfo: /usr/share/zoneinfo
```

The configuration file is passed to the MongoDB server when starting `mongod`.

```bash
mongod --config /etc/mongod.conf
```

The short form is also supported:

```bash
mongod -f /etc/mongod.conf
```

The exact configuration file location depends on the operating system and installation method.

Common locations include:

| Environment | Common Configuration Path |
| --- | --- |
| Ubuntu / Debian packages | `/etc/mongod.conf` |
| Windows MSI installation | Installation-specific configuration path |
| macOS Homebrew | Installation-specific configuration path |
| Docker | Often supplied through container arguments or a mounted configuration file |

Do not assume that every installation uses the same configuration path. Check the service definition, installation documentation, or process arguments.

# 🗁 Configuration File Structure

MongoDB configuration files use YAML.

The configuration is organized into sections representing different server components.

Common sections include:

| Section | Purpose |
| --- | --- |
| `storage` | Database storage configuration |
| `systemLog` | Logging configuration |
| `net` | Network configuration |
| `processManagement` | Process management |
| `security` | Authentication and authorization |
| `operationProfiling` | Query profiling |
| `replication` | Replica set configuration |
| `sharding` | Sharding configuration |
| `setParameter` | Server runtime parameters |

A section can contain multiple related settings.

# 🗁 Storage Configuration

The `storage` section controls where MongoDB stores database files and how its storage engine operates.

**Example**

```yaml
storage:
  dbPath: /var/lib/mongodb
```

**Important settings**

| Setting | Description |
| --- | --- |
| `dbPath` | Directory containing database files |
| `directoryPerDB` | Stores each database in a separate directory |
| `engine` | Selects the storage engine |
| `journal` | Configures journaling behavior where supported |

**Change the database storage directory**

```yaml
storage:
  dbPath: /data/mongodb
```

MongoDB must have permission to read and write to this directory.

The directory must also be prepared correctly before starting the server.

**Check the active storage configuration**

```javascript
db.adminCommand({
  getCmdLineOpts: 1
})
```

This command returns information about the server's startup options, including parsed configuration options.

# 🗁 Storage Engine

A storage engine controls how MongoDB stores, retrieves, and manages data on disk and in memory.

MongoDB uses WiredTiger as its default storage engine.

**WiredTiger characteristics**

* Document-level concurrency control.
* Compression for stored data.
* Checkpoint-based storage management.
* Journaling for durability.
* Cache management.

**Example configuration**

```yaml
storage:
  engine: wiredTiger
  dbPath: /var/lib/mongodb
```

The storage engine is selected when MongoDB starts. Changing storage-engine configuration can require migration or recreation of the database files, depending on the operation.

Do not change the engine setting against an existing data directory without following MongoDB's migration procedures.

# 🗁 System Log Configuration

The `systemLog` section controls how MongoDB records server activity and diagnostic information.

**Example**

```yaml
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
```

**Important settings**

| Setting | Description |
| --- | --- |
| `destination` | Sends logs to a file or standard output |
| `path` | Specifies the log file path |
| `logAppend` | Appends new logs instead of replacing the existing file |
| `verbosity` | Controls logging detail |
| `component` | Configures logging verbosity for specific components |

**Set logging verbosity**

```yaml
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
  verbosity: 1
```

Higher verbosity values produce more detailed diagnostic output.

Excessive logging can increase disk usage and affect operational performance.

**View logs on Linux**

```bash
sudo journalctl -u mongod
```

If MongoDB writes logs directly to a file:

```bash
sudo tail -f /var/log/mongodb/mongod.log
```

# 🗁 Network Configuration

The `net` section controls MongoDB network connectivity.

It determines which port the server listens on and which network interfaces accept connections.

**Example**

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

**Important settings**

| Setting | Description |
| --- | --- |
| `port` | TCP port used by MongoDB |
| `bindIp` | IP addresses on which MongoDB listens |
| `bindIpAll` | Allows listening on all available IPv4 interfaces and, where applicable, IPv6 interfaces |
| `maxIncomingConnections` | Controls the maximum number of incoming connections |

**Change the port**

```yaml
net:
  port: 27018
  bindIp: 127.0.0.1
```

Connect using the configured port:

```bash
mongosh "mongodb://localhost:27018"
```

**Bind to a specific network interface**

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1,192.168.1.10
```

MongoDB listens on the specified addresses.

The address must exist on the machine where MongoDB runs.

**Listen on all interfaces**

```yaml
net:
  port: 27017
  bindIpAll: true
```

This changes the server's network exposure. Network access should be controlled through authentication, firewall rules, and appropriate network restrictions.

Do not assume that changing `bindIp` alone provides database security.

# 🗁 IPv6 Configuration

MongoDB can support IPv6 network connectivity.

The `ipv6` setting controls IPv6 support.

**Example**

```yaml
net:
  port: 27017
  ipv6: true
  bindIp: "127.0.0.1,::1"
```

Here:

* `127.0.0.1` represents the IPv4 loopback address.
* `::1` represents the IPv6 loopback address.
* `ipv6: true` enables IPv6 support.

IPv6 availability also depends on the operating system and network configuration.

# 🗁 Process Management

The `processManagement` section controls how the MongoDB process is managed.

**Example**

```yaml
processManagement:
  fork: true
  pidFilePath: /var/run/mongodb/mongod.pid
```

**Important settings**

| Setting | Description |
| --- | --- |
| `fork` | Runs the server as a background process on supported platforms |
| `pidFilePath` | Specifies the process ID file location |
| `timeZoneInfo` | Specifies the timezone information directory |

When MongoDB runs as a systemd-managed service, process management is generally handled by systemd.

Avoid enabling `fork` in a service-managed configuration unless the service setup specifically requires it.

# 🗁 Security Configuration

MongoDB security settings control authentication, authorization, and network protection.

A production database should use appropriate access controls.

**Enable authentication**

```yaml
security:
  authorization: enabled
```

With authorization enabled, clients must authenticate before performing operations that require privileges.

MongoDB supports two primary authorization states:

| Mode | Description |
| --- | --- |
| `disabled` | Authorization is not enforced |
| `enabled` | Role-based authorization is enforced |

When authorization is enabled, database users and roles determine which operations a client can perform.

**Create an administrative user**

For an initial standalone deployment using MongoDB's localhost exception, connect locally before creating the first user:

```bash
mongosh
```

Switch to the `admin` database:

```javascript
use admin
```

Create an administrator:

```javascript
db.createUser({
  user: "admin",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "userAdminAnyDatabase",
      db: "admin"
    },
    {
      role: "readWriteAnyDatabase",
      db: "admin"
    },
    {
      role: "dbAdminAnyDatabase",
      db: "admin"
    },
    {
      role: "clusterAdmin",
      db: "admin"
    }
  ]
});
```

`passwordPrompt()` prompts for the password instead of placing it directly in the command.

This example creates a powerful administrative account. In real deployments, prefer separate accounts with narrowly scoped roles instead of granting every application or operator broad privileges.

After creating the initial user, enable authorization in the configuration file and restart MongoDB.

**Authenticate with the administrative user**

```bash
mongosh \
  --username admin \
  --authenticationDatabase admin \
  --password
```

The shell prompts for the password.

# 🗁 TLS / SSL Configuration

TLS protects MongoDB network communication by encrypting data transmitted between clients and the database server.

MongoDB supports TLS configuration through the `net.tls` section.

**Example configuration**

```yaml
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/mongodb/server.pem
    CAFile: /etc/mongodb/ca.pem
```

Important settings:

| Setting | Purpose |
| --- | --- |
| `mode` | Controls TLS connection requirements |
| `certificateKeyFile` | Specifies the server certificate and private key file |
| `CAFile` | Specifies the certificate authority file |

Common TLS modes include:

* `disabled`: TLS is not enabled.
* `allowTLS`: Non-TLS connections are accepted; TLS is optional.
* `preferTLS`: TLS is preferred, but non-TLS connections are accepted.
* `requireTLS`: Only TLS connections are accepted.

The certificate must be valid for the server hostname, and clients must trust the appropriate certificate authority.

**Connect with TLS**

```bash
mongosh \
  "mongodb://localhost:27017/?tls=true"
```

TLS configuration should be tested with the intended client certificates and certificate authority before enforcing it in a production environment.

# 🗁 Operation Profiling Configuration

MongoDB operation profiling collects information about database operations.

It can help identify slow queries and investigate performance problems.

**Example**

```yaml
operationProfiling:
  mode: slowOp
  slowOpThresholdMs: 100
```

**Profiling modes**

| Mode | Description |
| --- | --- |
| `off` | Disables profiling |
| `slowOp` | Profiles operations exceeding the configured threshold |
| `all` | Profiles all operations |

The `slowOpThresholdMs` setting controls the slow-operation threshold in milliseconds.

**Inspect the profiling status**

```javascript
db.getProfilingStatus()
```

**Enable profiling for the current database**

```javascript
db.setProfilingLevel(1, {
  slowms: 100
});
```

**Disable profiling**

```javascript
db.setProfilingLevel(0)
```

Profiling generates diagnostic data and can add overhead. Use it deliberately, especially in production.

# 🗁 Replication Configuration

Replication allows MongoDB to maintain multiple copies of data across members of a replica set.

The `replication` section configures replica set behavior.

**Example**

```yaml
replication:
  replSetName: rs0
```

This configures the server as a member of a replica set named `rs0`.

For a single-node development replica set, start MongoDB with this configuration and initialize the replica set:

```javascript
rs.initiate()
```

Check the replica set status:

```javascript
rs.status()
```

A replica set requires appropriate member configuration and network connectivity when multiple servers are involved.

# 🗁 Sharding Configuration

Sharding distributes data across multiple MongoDB shards.

The `sharding` section defines a server's role in a sharded cluster.

**Example shard server configuration**

```yaml
sharding:
  clusterRole: shardsvr
```

**Example config server configuration**

```yaml
sharding:
  clusterRole: configsvr
```

These settings are used in their respective server processes.

A sharded cluster also requires configuration servers, shard members, and `mongos` routers.

Sharding is generally unnecessary for ordinary local development applications.

# 🗁 Command-Line Configuration

MongoDB settings can also be passed directly to the `mongod` executable.

**Set the database path**

```bash
mongod --dbpath /data/mongodb
```

**Set the listening port**

```bash
mongod --port 27018
```

**Set the bind address**

```bash
mongod --bind_ip 127.0.0.1
```

**Use a configuration file**

```bash
mongod --config /etc/mongod.conf
```

Command-line options are useful for temporary environments, testing, and containerized deployments.

However, a configuration file is generally easier to maintain when many settings are involved.

# 🗁 Configuration Precedence

MongoDB can receive configuration from multiple sources.

The main sources are:

* Configuration files.
* Command-line arguments.
* Defaults built into MongoDB.

When an option is provided both in the configuration file and on the command line, the command-line value takes precedence for supported options.

This allows administrators to maintain a standard configuration file while overriding selected settings during startup.

**Example**

Configuration file:

```yaml
net:
  port: 27017
```

Command:

```bash
mongod --config /etc/mongod.conf --port 27018
```

The command-line port overrides the configuration file's port.

# 🗁 Inspecting Active Configuration

MongoDB provides commands for inspecting startup options and server configuration.

**View startup options**

```javascript
db.adminCommand({
  getCmdLineOpts: 1
})
```

This displays parsed configuration options and startup arguments.

**View server status**

```javascript
db.serverStatus()
```

This returns extensive runtime information, including connections, memory, storage engine statistics, and operational metrics.

**Check server version**

```javascript
db.version()
```

These commands help verify how the server is configured and operating.

# 🗁 Applying Configuration Changes

Many MongoDB configuration settings are read when the server starts.

For changes to startup-only settings, restart MongoDB after editing the configuration file.

**Linux systemd example**

```bash
sudo systemctl restart mongod
```

Check the service:

```bash
sudo systemctl status mongod
```

Inspect the logs:

```bash
sudo journalctl -u mongod -n 100
```

Some runtime settings can be changed using administrative commands without restarting the server.

The availability of runtime changes depends on the specific parameter and MongoDB version.

Always consult the documentation for the setting being modified.

# 🗁 Environment-Specific Configuration

Different environments require different MongoDB configurations.

**Development environment**

Typical characteristics:

* Local database access.
* Small datasets.
* Simple logging.
* Minimal resource requirements.
* Convenient debugging.

Example:

```yaml
storage:
  dbPath: /data/mongodb

systemLog:
  destination: file
  path: /data/logs/mongodb.log
  logAppend: true

net:
  port: 27017
  bindIp: 127.0.0.1
```

**Production environment**

Production configurations should consider:

* Authentication and role-based authorization.
* TLS encryption.
* Network restrictions.
* Storage capacity and filesystem performance.
* Log rotation and retention.
* Backup and recovery.
* Monitoring and alerting.
* Replica set configuration where high availability is required.
* Operational capacity and connection limits.

Production settings depend on the application's workload and deployment architecture. There is no single configuration suitable for every production environment.

# 🗁 Common Configuration Mistakes

**Incorrect YAML indentation**

YAML uses indentation to represent structure.

Incorrect:

```yaml
storage:
dbPath: /data/mongodb
```

Correct:

```yaml
storage:
  dbPath: /data/mongodb
```

**Incorrect storage directory permissions**

MongoDB must be able to read and write its database directory.

Incorrect ownership or permissions can prevent startup.

**Invalid bind address**

MongoDB cannot bind to an IP address that is not assigned to an available network interface.

**Port conflicts**

Another process may already be listening on the configured port.

**Incorrect TLS certificates**

Invalid, expired, or untrusted certificates can prevent TLS connections.

**Enabling authorization without creating users**

A standalone deployment using the localhost exception requires initial user creation through the appropriate local setup process before ordinary authenticated administration can proceed.

**Changing storage paths without moving data**

Changing `dbPath` does not automatically move existing database files. The existing data must be handled correctly before starting MongoDB with a new storage directory.

# 🗁 Configuration Best Practices

* Use YAML configuration files for maintainable server settings.
* Keep configuration files under appropriate administrative permissions.
* Use a dedicated database storage directory.
* Restrict network binding to required interfaces.
* Enable authentication and role-based authorization.
* Use TLS when database traffic crosses untrusted networks.
* Configure logging and log rotation.
* Monitor database storage and resource consumption.
* Keep configuration changes version-controlled where appropriate, excluding secrets.
* Back up data before making significant storage or deployment changes.
* Test configuration changes in development or staging before production.
* Document environment-specific configuration differences.

# 🗁 Practical Exercises

**Exercise: Inspect MongoDB Configuration**

* Locate the active `mongod.conf` file.
* Inspect the storage configuration.
* Identify the configured database directory.
* Find the network port and bind address.
* Locate the logging configuration.

**Exercise: Change the Listening Port**

* Change MongoDB's port from `27017` to `27018`.
* Restart the server.
* Connect using the new port.
* Verify that the connection works.

**Exercise: Configure Logging**

* Configure MongoDB to write logs to a file.
* Restart MongoDB.
* Inspect the log file.
* Execute database operations.
* Observe the resulting log entries.

**Exercise: Enable Authentication**

* Create an administrative user using the localhost exception.
* Enable authorization.
* Restart MongoDB.
* Connect using authenticated credentials.
* Verify that an unauthenticated client cannot perform privileged operations.

**Exercise: Configure a Development Replica Set**

* Configure `replSetName` in the MongoDB configuration.
* Restart MongoDB.
* Initialize the replica set.
* Inspect the replica set status.

# 🗁 Knowledge Check

* What is the default MongoDB configuration file format?
* What does `storage.dbPath` control?
* What is the purpose of `systemLog`?
* What is the default MongoDB listening port?
* What is the difference between `bindIp` and `bindIpAll`?
* Why should authorization be enabled in production?
* What does `requireTLS` mean?
* What is the purpose of operation profiling?
* How do you configure a replica set name?
* When should MongoDB be restarted after configuration changes?
* How can you inspect the server's startup options?

# 🗁 Key Takeaways

* MongoDB configuration controls server behavior and deployment characteristics.
* The primary configuration file uses YAML.
* Storage, logging, networking, security, replication, and sharding have dedicated configuration sections.
* Command-line options can override supported configuration-file settings.
* Many configuration changes require a server restart.
* Authentication, authorization, and TLS are important security controls.
* Configuration should be adapted to development, staging, and production environments.

# 🗁 Further Reading

* MongoDB Configuration File: <https://www.mongodb.com/docs/manual/reference/configuration-options/>
* MongoDB Server Parameters: <https://www.mongodb.com/docs/manual/reference/parameters/>
* MongoDB Security: <https://www.mongodb.com/docs/manual/security/>
* MongoDB TLS Configuration: <https://www.mongodb.com/docs/manual/tutorial/configure-ssl/>
* MongoDB Replication: <https://www.mongodb.com/docs/manual/replication/>
* MongoDB Sharding: <https://www.mongodb.com/docs/manual/sharding/>
