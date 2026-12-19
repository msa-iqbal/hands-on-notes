# Redis Configuration

Redis configuration controls how the Redis server operates, including network access, memory management, persistence, security, logging, and performance.

Redis supports configuration through a configuration file, command-line arguments, and runtime configuration commands.

Understanding these options is important when moving from a local development environment to a production deployment.

This document covers Redis configuration files, important configuration directives, network settings, authentication, memory limits, persistence, logging, runtime changes, and configuration management.

# 🗁 Redis Configuration Overview

Redis supports several ways to configure its behavior.

| Method | Description | Typical Use |
| --- | --- | --- |
| Configuration file | Defines server settings in a file | Persistent server configuration |
| Command-line arguments | Passes settings when starting Redis | Custom startup configuration |
| `CONFIG SET` | Changes supported settings at runtime | Temporary adjustments |
| `CONFIG GET` | Reads runtime configuration | Inspecting server settings |
| `CONFIG REWRITE` | Writes supported runtime changes to the configuration file | Saving runtime changes |

The primary configuration file is commonly named:

```text
redis.conf
```

Its location depends on the installation method and operating system.

Common locations include:

```text
/etc/redis/redis.conf
/etc/redis.conf
/usr/local/etc/redis.conf
```

Docker deployments often provide configuration through a mounted file or startup arguments.

# 🗁 Redis Configuration File

Redis uses a text-based configuration file containing directives.

Example:

```conf
# Network
bind 127.0.0.1
port 6379

# General
daemonize no
loglevel notice

# Memory
maxmemory 512mb
maxmemory-policy noeviction

# Persistence
appendonly yes

# Security
protected-mode yes
```

Each directive controls a particular aspect of Redis behavior.

Comments begin with `#`.

You can use comments to document why a configuration value was selected.

# 🗁 Locate the Redis Configuration File

The configuration file location depends on how Redis was installed.

**Ubuntu and Debian**

```bash
sudo systemctl status redis-server
```

Inspect the service definition:

```bash
systemctl cat redis-server
```

Look for the Redis startup command and its configuration file argument.

You can also inspect the running process:

```bash
ps aux | grep redis-server
```

**macOS with Homebrew**

Find the configuration file:

```bash
brew --prefix
```

Inspect the Redis installation:

```bash
brew info redis
```

The exact configuration path can vary depending on the Homebrew installation and architecture.

**Docker**

Inspect the container:

```bash
docker inspect redis-server
```

Inspect its startup command:

```bash
docker inspect --format='{{.Config.Cmd}}' redis-server
```

For containers using a mounted configuration file, inspect the mount definitions as well.

# 🗁 Start Redis with a Configuration File

You can explicitly specify a configuration file when starting Redis.

```bash
redis-server /etc/redis/redis.conf
```

For a custom configuration:

```bash
redis-server ./redis.conf
```

Redis reads the configuration file during startup and applies its supported directives.

If Redis is managed through `systemd`, modify the configuration file used by the service and restart the service instead of launching an additional server process.

# 🗁 General Server Configuration

General directives control Redis process behavior.

**daemonize**

Controls whether Redis runs as a background process.

```conf
daemonize no
```

Common values:

* `no`: Run in the foreground.
* `yes`: Run as a daemon.

Foreground mode is common for Docker containers because the container runtime expects the main process to remain in the foreground.

**pidfile**

Defines the file used to store the Redis process ID when applicable.

```conf
pidfile /run/redis/redis-server.pid
```

The directory must be writable by the Redis process.

**loglevel**

Controls the verbosity of Redis logs.

```conf
loglevel notice
```

Common levels:

| Level | Description |
| --- | --- |
| `debug` | Very detailed debugging information |
| `verbose` | Detailed operational information |
| `notice` | Important operational events |
| `warning` | Warnings and potentially problematic events |

**logfile**

Defines the log output destination.

```conf
logfile ""
```

An empty filename sends logs to standard output.

This is commonly used in containers.

A file-based configuration might look like:

```conf
logfile /var/log/redis/redis-server.log
```

Ensure the Redis process has permission to write to the selected directory.

**databases**

Controls the number of logical databases available in a standalone Redis instance.

```conf
databases 16
```

The default configuration commonly provides 16 logical databases, indexed from `0` to `15`.

Redis Cluster supports only database `0`.

# 🗁 Network Configuration

Network configuration controls how clients connect to Redis.

**port**

Specifies the TCP port.

```conf
port 6379
```

Redis uses port `6379` by default.

Change it:

```conf
port 6380
```

Clients must connect using the configured port.

**bind**

Specifies the network interfaces on which Redis listens.

Local-only example:

```conf
bind 127.0.0.1 ::1
```

This allows local IPv4 and IPv6 connections where supported.

A server intended to accept connections from a private application network may bind to a specific private interface:

```conf
bind 127.0.0.1 192.168.1.10
```

The addresses must exist on the server.

Avoid exposing Redis on every network interface without an intentional access-control design.

**protected-mode**

Enables Redis protected mode.

```conf
protected-mode yes
```

Protected mode helps reduce accidental exposure when Redis is not properly configured for remote access.

It is not a replacement for authentication, network isolation, or firewall rules.

**timeout**

Controls the idle client timeout.

```conf
timeout 300
```

This example disconnects clients after 300 seconds of inactivity.

A value of `0` disables this idle timeout.

The setting does not represent a general command execution timeout.

**tcp-keepalive**

Controls TCP keepalive behavior.

```conf
tcp-keepalive 300
```

TCP keepalive helps detect certain broken or inactive network connections.

# 🗁 Authentication and Security Configuration

Redis supports authentication and access control through ACLs.

For production deployments, prefer named ACL users with explicitly assigned permissions.

**Require a password through the default user**

A basic configuration can use:

```conf
requirepass "replace-with-a-strong-secret"
```

This configures authentication for the default user.

Connect with:

```bash
redis-cli --askpass
```

**ACL users**

ACL configuration allows more granular access control.

Example:

```redis
ACL SETUSER app-user on >strong-secret ~app:* +get +set +del
```

This creates an enabled user with:

* Password authentication.
* Access to keys matching `app:*`.
* Permission to execute `GET`, `SET`, and `DEL`.

The user does not automatically receive permission to execute every Redis command.

Inspect configured users:

```redis
ACL LIST
```

Inspect a specific user:

```redis
ACL GETUSER app-user
```

For persistent ACL management, use an ACL file or the appropriate ACL configuration directives.

**ACL file**

Example:

```conf
aclfile /etc/redis/users.acl
```

Protect this file with appropriate filesystem permissions.

**TLS configuration**

Redis supports TLS for encrypted client connections when built and configured with TLS support.

Example:

```conf
port 0
tls-port 6379

tls-cert-file /etc/redis/server.crt
tls-key-file /etc/redis/server.key
tls-ca-cert-file /etc/redis/ca.crt
```

This disables the ordinary TCP listener and enables the TLS listener.

Client connections must use TLS.

Example:

```bash
redis-cli \
  --tls \
  -h redis.example.com \
  -p 6379 \
  --cacert /etc/redis/ca.crt
```

Certificate paths and authentication settings must match the deployment.

# 🗁 Memory Configuration

Redis stores its active dataset in memory.

Memory configuration helps control resource consumption and determines what happens when the configured memory limit is reached.

**maxmemory**

Sets the maximum memory limit used by Redis for its dataset and associated accounting.

```conf
maxmemory 512mb
```

Other supported size suffixes include:

```conf
maxmemory 256mb
maxmemory 1gb
maxmemory 2gb
```

A maximum memory setting does not mean the operating system will use exactly that amount of RAM.

Redis also needs memory for buffers, replication, client connections, persistence operations, and other overhead.

Leave sufficient memory for the operating system and these additional allocations.

**maxmemory-policy**

Defines the eviction behavior when Redis reaches its configured memory limit.

```conf
maxmemory-policy allkeys-lru
```

Common policies:

| Policy | Behavior |
| --- | --- |
| `noeviction` | Rejects commands that require additional memory |
| `allkeys-lru` | Evicts keys using approximate least-recently-used behavior |
| `allkeys-lfu` | Evicts keys using approximate least-frequently-used behavior |
| `allkeys-random` | Evicts random keys |
| `volatile-lru` | Evicts eligible keys with expiration using approximate LRU |
| `volatile-lfu` | Evicts eligible keys with expiration using approximate LFU |
| `volatile-random` | Evicts random eligible keys with expiration |
| `volatile-ttl` | Evicts eligible keys with expiration, favoring shorter remaining TTL |

The `volatile-*` policies only consider keys with an expiration set.

If no eligible key exists, Redis cannot satisfy an eviction request through those policies.

**Example: Cache-oriented configuration**

```conf
maxmemory 1gb
maxmemory-policy allkeys-lru
```

This configuration allows Redis to evict keys to make room for new data.

**Example: Avoid eviction**

```conf
maxmemory 1gb
maxmemory-policy noeviction
```

This is useful when silently evicting existing data would be undesirable.

When the memory limit is reached, operations that require additional memory can fail.

# 🗁 Persistence Configuration

Redis supports RDB snapshots and AOF logging.

Both mechanisms can be configured through `redis.conf`.

**RDB snapshotting**

RDB creates point-in-time snapshots of the dataset.

Example:

```conf
save 3600 1
save 300 100
save 60 10000
```

Each rule specifies:

```text
save <seconds> <number-of-changes>
```

For example:

```conf
save 300 100
```

Redis can create a snapshot when at least 100 changes have occurred within the configured 300-second interval.

Multiple rules can be configured.

Disable automatic RDB snapshots:

```conf
save ""
```

**RDB file name**

```conf
dbfilename dump.rdb
```

**RDB directory**

```conf
dir /var/lib/redis
```

The Redis process must have appropriate permissions for this directory.

**AOF persistence**

Enable AOF:

```conf
appendonly yes
```

AOF records write operations so Redis can reconstruct the dataset during recovery.

**AOF synchronization policy**

```conf
appendfsync everysec
```

Common policies:

| Policy | Description |
| --- | --- |
| `always` | Requests synchronization after every write operation |
| `everysec` | Requests synchronization approximately once per second |
| `no` | Leaves synchronization timing to the operating system |

The synchronization policy affects durability and performance trade-offs.

**AOF file name**

Modern Redis versions use a multipart AOF layout.

The relevant configuration includes:

```conf
appendfilename "appendonly.aof"
```

The exact files and manifest are managed by Redis.

**RDB and AOF together**

Both persistence mechanisms can be enabled:

```conf
save 3600 1
save 300 100
appendonly yes
appendfsync everysec
```

This provides two persistence mechanisms with different characteristics.

Persistence configuration and recovery behavior are covered in detail in the dedicated persistence section.

# 🗁 Replication Configuration

Redis replication allows one server to receive data from another server.

A replica connects to its primary using the `replicaof` directive.

Example:

```conf
replicaof 192.168.1.10 6379
```

The replica receives updates from the specified primary.

For a primary requiring authentication, configure the replication credentials appropriately:

```conf
masteruser replication-user
masterauth replication-secret
```

The primary must also be configured with an appropriate ACL user and permissions for replication.

Replication is commonly used for:

* Read scaling.
* Data redundancy.
* Failover architectures.
* Separating read workloads from write workloads.

Replication is covered in the dedicated Redis replication section.

# 🗁 Logging Configuration

Redis logging helps administrators understand server behavior and investigate problems.

**Log level**

```conf
loglevel notice
```

**Log file**

```conf
logfile /var/log/redis/redis-server.log
```

**Standard output**

```conf
logfile ""
```

**Syslog**

Redis can also send logs to syslog.

Example:

```conf
syslog-enabled yes
syslog-ident redis
syslog-facility local0
```

Use an appropriate syslog facility according to the server's logging setup.

For production deployments, configure log rotation and retention so logs do not consume unlimited disk space.

# 🗁 Performance-Related Configuration

Redis performance depends on workload, memory, network latency, persistence, and server resources.

Several configuration directives influence its behavior.

**tcp-backlog**

Controls the TCP connection backlog requested by Redis.

```conf
tcp-backlog 511
```

The effective backlog is also influenced by operating-system limits.

**hz**

Controls the frequency of Redis server periodic tasks.

```conf
hz 10
```

Redis uses this setting for background maintenance activities.

Higher values can increase the frequency of some periodic work, but also increase CPU overhead.

**dynamic-hz**

Controls whether Redis adjusts the effective frequency of periodic tasks based on activity.

```conf
dynamic-hz yes
```

**io-threads**

Configures I/O threading for supported network I/O work.

```conf
io-threads 4
```

I/O threading is not a general way to make all Redis command execution parallel.

The default behavior is appropriate for many workloads. Benchmark before changing thread settings.

**lazyfree-lazy-eviction**

Controls whether eligible memory reclamation during eviction is performed asynchronously.

```conf
lazyfree-lazy-eviction yes
```

Related lazy-free settings can influence how deletion and expiration work are performed.

Changing performance settings without workload measurements can make performance worse rather than better.

# 🗁 Client Connection Limits

Redis can limit the number of simultaneous clients.

**maxclients**

```conf
maxclients 10000
```

This configures the maximum number of connected clients Redis will accept, subject to operating-system file descriptor limits and other constraints.

Inspect connected clients:

```redis
CLIENT LIST
```

Check client statistics:

```redis
INFO clients
```

Connection management is especially important when many application instances connect to the same Redis deployment.

# 🗁 Runtime Configuration Commands

Redis supports runtime configuration inspection and modification through commands.

These commands operate on supported configuration parameters and require appropriate permissions.

**CONFIG GET**

Retrieve a configuration value:

```redis
CONFIG GET maxmemory
```

Retrieve multiple settings:

```redis
CONFIG GET maxmemory maxmemory-policy port
```

Retrieve all supported configuration parameters:

```redis
CONFIG GET *
```

**CONFIG SET**

Change a supported setting at runtime:

```redis
CONFIG SET maxmemory 1gb
```

Change the eviction policy:

```redis
CONFIG SET maxmemory-policy allkeys-lru
```

Disable protected mode:

```redis
CONFIG SET protected-mode no
```

This last command is shown only to demonstrate the runtime configuration interface; changing network protection settings should be part of a deliberate security configuration, not a casual troubleshooting step.

**CONFIG REWRITE**

Writes supported runtime configuration changes back to the Redis configuration file.

```redis
CONFIG REWRITE
```

This command may fail if Redis does not have a writable configuration file or the necessary filesystem permissions.

Not every configuration setting can be changed at runtime. Some directives require a server restart.

# 🗁 Configuration Changes and Restart Behavior

Redis configuration changes have different persistence characteristics.

| Change Method | Takes Effect | Survives Restart |
| --- | --- | --- |
| Edit `redis.conf` | After restart or reload where supported | Yes |
| Startup argument | At startup | Only if startup configuration is retained |
| `CONFIG SET` | Immediately for supported settings | Not automatically |
| `CONFIG REWRITE` | Writes supported changes to file | Usually, if rewrite succeeds |

For package-managed Redis installations, restart the service after modifying startup-only configuration.

```bash
sudo systemctl restart redis-server
```

Check the service status:

```bash
sudo systemctl status redis-server
```

Verify the changed setting:

```bash
redis-cli CONFIG GET maxmemory
```

# 🗁 Example Development Configuration

The following is a simple example for a local development environment.

```conf
# Network
bind 127.0.0.1 ::1
port 6379
protected-mode yes

# General
daemonize no
loglevel notice
logfile ""

# Logical databases
databases 16

# Memory
maxmemory 256mb
maxmemory-policy noeviction

# Persistence
save 900 1
save 300 10
appendonly yes
appendfsync everysec
```

Save this configuration as:

```text
redis.conf
```

Start Redis:

```bash
redis-server ./redis.conf
```

Verify:

```bash
redis-cli PING
```

Expected response:

```text
PONG
```

This is an illustrative development configuration, not a universal production configuration. Adjust memory limits, persistence, logging, and security according to the environment.

# 🗁 Example Docker Configuration

You can provide a custom configuration file to Redis through a Docker volume.

Project structure:

```text
redis-project/
├── compose.yaml
└── redis.conf
```

Example `redis.conf`:

```conf
bind 0.0.0.0
port 6379
protected-mode yes

daemonize no

maxmemory 512mb
maxmemory-policy allkeys-lru

appendonly yes
appendfsync everysec

loglevel notice
logfile ""
```

Example `compose.yaml`:

```yaml
services:
  redis:
    image: redis:latest
    container_name: redis-server
    restart: unless-stopped

    command:
      - redis-server
      - /usr/local/etc/redis/redis.conf

    ports:
      - "127.0.0.1:6379:6379"

    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf:ro
      - redis-data:/data

volumes:
  redis-data:
```

Start Redis:

```bash
docker compose up -d
```

Inspect the service:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs redis
```

Connect:

```bash
docker compose exec redis redis-cli
```

The host port is bound to loopback in this example, so it is accessible from the Docker host but is not published on every host network interface.

For production deployments, use a pinned image version, configure authentication and network controls, and manage secrets outside source-controlled configuration files.

# 🗁 Production Configuration Considerations

Production Redis deployments require more than simply changing the port or increasing memory.

Consider the following areas:

**Network security**

* Restrict access to trusted networks.
* Use firewall rules.
* Configure authentication and ACLs.
* Enable TLS where required.
* Avoid exposing Redis directly to the public internet.

**Memory management**

* Estimate dataset size.
* Set an appropriate memory limit.
* Select an eviction policy.
* Monitor memory fragmentation.
* Leave capacity for background operations and operating-system overhead.

**Persistence**

* Select RDB, AOF, or both based on recovery requirements.
* Define backup procedures.
* Test restoration.
* Monitor persistence activity.

**Monitoring**

* Monitor memory and CPU.
* Inspect client connections.
* Track command latency.
* Review slow-log entries.
* Monitor replication health where applicable.

**Availability**

* Evaluate Redis Sentinel or Redis Cluster according to deployment requirements.
* Plan for failover.
* Understand replication lag.
* Test recovery procedures.

**Configuration management**

* Keep configuration files under controlled version management.
* Separate development, staging, and production settings.
* Avoid committing passwords and private keys.
* Document important configuration decisions.

# 🗁 Practical Exercise

Create a custom Redis configuration file and test it.

**Create a project directory**

```bash
mkdir redis-config-lab
cd redis-config-lab
```

**Create `redis.conf`**

```conf
bind 127.0.0.1
port 6380

daemonize no

loglevel notice
logfile ""

databases 4

maxmemory 128mb
maxmemory-policy allkeys-lru

appendonly yes
appendfsync everysec
```

**Start Redis**

```bash
redis-server ./redis.conf
```

**Connect using the custom port**

```bash
redis-cli -p 6380
```

**Verify the port**

```redis
CONFIG GET port
```

**Verify the memory limit**

```redis
CONFIG GET maxmemory
```

**Verify the eviction policy**

```redis
CONFIG GET maxmemory-policy
```

**Verify persistence settings**

```redis
CONFIG GET appendonly
CONFIG GET appendfsync
```

**Inspect server information**

```redis
INFO server
INFO memory
INFO persistence
```

**Experiment with runtime changes**

```redis
CONFIG SET maxmemory 256mb
CONFIG SET maxmemory-policy allkeys-lru
```

Inspect the updated values:

```redis
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
```

If Redis was started using a writable configuration file, test:

```redis
CONFIG REWRITE
```

Inspect the configuration file to see which supported changes were written.

Stop the server:

```redis
SHUTDOWN
```

Restart Redis with the same configuration and verify the settings again.

# 🗁 Knowledge Check

* What is the purpose of `redis.conf`?
* What is the difference between configuration files and command-line arguments?
* What does `bind` control?
* What is the default Redis port?
* What is protected mode?
* How does Redis ACL authentication work?
* What does `maxmemory` control?
* What is the difference between `allkeys-lru` and `volatile-lru`?
* What happens when Redis reaches its memory limit with `noeviction`?
* How do RDB and AOF configuration directives differ?
* What does `appendfsync everysec` mean?
* What does the `loglevel` directive control?
* What is the purpose of `maxclients`?
* What is the difference between `CONFIG GET` and `CONFIG SET`?
* What does `CONFIG REWRITE` do?
* Why do some configuration changes require a restart?
* Why should production configuration avoid hardcoded secrets?

# 🗁 Key Takeaways

* Redis configuration is primarily managed through `redis.conf`.
* Startup arguments can override or supplement configuration settings.
* Network directives control interfaces, ports, and connection behavior.
* ACLs provide user-based authentication and command/key permissions.
* Memory directives control memory limits and eviction policies.
* RDB and AOF settings determine persistence behavior.
* Logging and monitoring settings help diagnose operational problems.
* `CONFIG GET` reads supported runtime configuration.
* `CONFIG SET` changes supported settings without restarting Redis.
* `CONFIG REWRITE` can persist supported runtime changes to a writable configuration file.
* Production configuration should be secured, documented, monitored, and tested.

# 🗁 Further Reading

* [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
* [Redis Configuration File](https://redis.io/docs/latest/operate/oss_and_stack/management/config-file/)
* [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
* [Redis ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
* [Redis Memory Optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Commands Reference](https://redis.io/docs/latest/commands/)
