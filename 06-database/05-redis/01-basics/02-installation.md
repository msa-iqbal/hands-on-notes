# Redis Installation

Redis can be installed on Linux, macOS, Windows development environments, Docker containers, and cloud infrastructure.

The installation method depends on the operating system and the intended environment.

This document covers Redis installation, starting and stopping the server, connecting through the Redis CLI, verifying the installation, and running Redis using Docker.

# 🗁 Installation Methods

Redis can be installed using several approaches.

| Method | Environment | Typical Use |
| --- | --- | --- |
| APT | Debian and Ubuntu | Linux development and servers |
| Homebrew | macOS | Local development |
| Docker | Linux, macOS, Windows | Isolated development and deployment |
| WSL | Windows | Linux-based development |
| Redis Stack | Supported environments | Redis with additional capabilities |
| Managed Redis | Cloud platforms | Production infrastructure |

For production environments, use a supported Redis release and follow the deployment and security requirements of the hosting platform.

# 🗁 System Requirements

Before installing Redis, consider the following requirements:

* A supported operating system.
* Sufficient RAM for the expected dataset.
* Available disk space if persistence is enabled.
* Network access between Redis and application clients.
* Appropriate permissions for installation and service management.

Redis is lightweight for many development workloads, but production sizing depends on dataset size, concurrency, persistence, replication, and workload characteristics.

# 🗁 Install Redis on Ubuntu and Debian

Redis can be installed using the APT package manager.

Update the package index:

```bash
sudo apt update
```

Install Redis:

```bash
sudo apt install redis-server
```

Check the installed version:

```bash
redis-server --version
```

Check the Redis CLI version:

```bash
redis-cli --version
```

The package manager installs the Redis server and command-line client.

**Check the service status**

```bash
sudo systemctl status redis-server
```

**Start Redis**

```bash
sudo systemctl start redis-server
```

**Stop Redis**

```bash
sudo systemctl stop redis-server
```

**Restart Redis**

```bash
sudo systemctl restart redis-server
```

**Enable Redis at system startup**

```bash
sudo systemctl enable redis-server
```

**Disable automatic startup**

```bash
sudo systemctl disable redis-server
```

The service name may differ between distributions and package sources. On some systems, it is exposed as `redis` rather than `redis-server`.

# 🗁 Verify Redis on Linux

After installation, verify that the server responds.

```bash
redis-cli ping
```

Expected response:

```text
PONG
```

Check the server information:

```bash
redis-cli INFO server
```

Check the Redis process:

```bash
ps aux | grep redis
```

Check the listening port:

```bash
sudo ss -lntp | grep 6379
```

Redis uses port `6379` by default.

A successful `PING` confirms that a Redis server is reachable through the CLI connection settings.

# 🗁 Install Redis on macOS

Homebrew is a convenient way to install Redis on macOS.

Update Homebrew:

```bash
brew update
```

Install Redis:

```bash
brew install redis
```

Check the installed version:

```bash
redis-server --version
```

**Start Redis as a background service**

```bash
brew services start redis
```

**Stop Redis**

```bash
brew services stop redis
```

**Restart Redis**

```bash
brew services restart redis
```

**Check service information**

```bash
brew services list
```

Verify the connection:

```bash
redis-cli ping
```

Expected response:

```text
PONG
```

Alternatively, run the Redis server directly:

```bash
redis-server
```

This runs Redis in the foreground. Keep the terminal open while using the server.

# 🗁 Redis on Windows

Redis Open Source does not provide the same native Windows server installation experience as Linux and macOS.

For Windows development, practical approaches include:

* WSL with a Linux distribution.
* Docker Desktop.
* A compatible Redis deployment available through a managed service.

**Option: Install Redis using WSL**

Install WSL from PowerShell:

```powershell
wsl --install
```

Restart Windows if required and open the installed Linux distribution.

Update the Linux package index:

```bash
sudo apt update
```

Install Redis:

```bash
sudo apt install redis-server
```

Start the server:

```bash
sudo service redis-server start
```

Verify:

```bash
redis-cli ping
```

Expected response:

```text
PONG
```

You can now develop Windows applications that connect to Redis running inside WSL, provided the networking and Redis bind configuration permit the connection.

**Option: Use Docker Desktop**

Docker provides a convenient way to run Redis without manually installing the server into Windows.

The Docker method is covered in the next section.

# 🗁 Install Redis Using Docker

Docker is useful when you want an isolated Redis environment that can be created and removed without changing the host operating system.

Check whether Docker is installed:

```bash
docker --version
```

Pull the Redis image:

```bash
docker pull redis
```

Start a Redis container:

```bash
docker run -d \
  --name redis-server \
  -p 6379:6379 \
  redis
```

Command explanation:

| Option | Purpose |
| --- | --- |
| `-d` | Runs the container in the background |
| `--name` | Assigns a container name |
| `-p` | Maps a host port to a container port |
| `redis` | Specifies the image |

Check running containers:

```bash
docker ps
```

Check container logs:

```bash
docker logs redis-server
```

Connect to Redis inside the container:

```bash
docker exec -it redis-server redis-cli
```

Test the connection:

```redis
PING
```

Expected response:

```text
PONG
```

Exit the Redis CLI:

```redis
EXIT
```

Stop the container:

```bash
docker stop redis-server
```

Start it again:

```bash
docker start redis-server
```

Remove the container:

```bash
docker rm -f redis-server
```

Removing a container also removes its container filesystem. If persistence matters, use a volume or another durable storage arrangement.

# 🗁 Docker with Persistent Storage

A basic Redis container stores its data inside the container's writable filesystem.

If the container is removed, that data is not preserved unless storage has been configured separately.

Use a Docker volume to persist Redis data.

Create a volume:

```bash
docker volume create redis-data
```

Start Redis with the volume mounted:

```bash
docker run -d \
  --name redis-server \
  -p 6379:6379 \
  -v redis-data:/data \
  redis \
  redis-server --appendonly yes
```

Explanation:

* `redis-data` is the Docker volume.
* `/data` is the directory used for Redis persistence files in the official image.
* `--appendonly yes` enables AOF persistence.
* The volume keeps the data outside the container's writable layer.

Inspect the volume:

```bash
docker volume inspect redis-data
```

Restart the container:

```bash
docker restart redis-server
```

Verify that previously stored data remains available:

```bash
docker exec -it redis-server redis-cli
```

Then:

```redis
SET installation:test "Redis is running"
GET installation:test
```

After restarting the container, retrieve the key again:

```redis
GET installation:test
```

For this test, allow persistence to complete before restarting or stopping the container.

# 🗁 Docker Compose Installation

Docker Compose makes it easier to manage Redis through a configuration file.

Create a project directory:

```bash
mkdir redis-project
cd redis-project
```

Create a `compose.yaml` file:

```yaml
services:
  redis:
    image: redis:latest
    container_name: redis-server
    restart: unless-stopped

    ports:
      - "6379:6379"

    volumes:
      - redis-data:/data

    command: redis-server --appendonly yes

volumes:
  redis-data:
```

Start Redis:

```bash
docker compose up -d
```

Check the service:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs redis
```

Connect to Redis:

```bash
docker compose exec redis redis-cli
```

Stop the service:

```bash
docker compose down
```

The named volume remains available after `docker compose down`.

To remove the volume as well:

```bash
docker compose down -v
```

This removes the persisted Redis data stored in that Compose volume.

For reproducible deployments, pin an explicit Redis image version instead of relying on the moving `latest` tag.

# 🗁 Running Redis Manually

Redis can also be started directly through the server executable.

Run:

```bash
redis-server
```

Redis starts using its default configuration.

You can specify a configuration file:

```bash
redis-server /path/to/redis.conf
```

For a custom port:

```bash
redis-server --port 6380
```

For a custom configuration and port:

```bash
redis-server /path/to/redis.conf --port 6380
```

This is useful for local experiments and testing multiple Redis instances.

# 🗁 Connect to a Redis Server

The Redis CLI is the standard command-line tool for interacting with Redis.

Connect to a local server:

```bash
redis-cli
```

Connect to a specific host and port:

```bash
redis-cli -h 127.0.0.1 -p 6379
```

Connect using a Redis URI:

```bash
redis-cli -u redis://localhost:6379
```

Connect to a server that requires authentication:

```bash
redis-cli -h localhost -p 6379 --user default --askpass
```

The `--askpass` option prompts for a password instead of placing it directly in the command.

For a TLS-enabled connection, use the appropriate TLS options and certificates configured by the server.

# 🗁 Redis Installation Verification Checklist

After installation, verify the following:

| Check | Command | Expected Result |
| --- | --- | --- |
| Redis executable | `redis-server --version` | Version information |
| CLI executable | `redis-cli --version` | Version information |
| Service status | `systemctl status redis-server` | Active service |
| Server response | `redis-cli ping` | `PONG` |
| Server information | `redis-cli INFO server` | Server details |
| Port | `ss -lntp` | Listening port, if applicable |
| Basic write | `SET test:key hello` | `OK` |
| Basic read | `GET test:key` | `hello` |

Run a complete basic test:

```redis
PING

SET test:key "Redis installation successful"

GET test:key

EXISTS test:key

DEL test:key

EXISTS test:key
```

Expected behavior:

* `PING` returns `PONG`.
* `SET` returns `OK`.
* `GET` returns the stored value.
* The first `EXISTS` returns `1`.
* `DEL` returns `1`.
* The final `EXISTS` returns `0`.

# 🗁 Common Installation Problems

**Redis service is not running**

Check the service:

```bash
sudo systemctl status redis-server
```

Start it:

```bash
sudo systemctl start redis-server
```

Inspect logs:

```bash
sudo journalctl -u redis-server -n 100 --no-pager
```

**Connection refused**

Possible causes:

* Redis is not running.
* Redis is listening on a different port.
* The client is connecting to the wrong host.
* A firewall or network rule is blocking the connection.

Check the listening port:

```bash
sudo ss -lntp | grep redis
```

**Port already in use**

Inspect processes listening on port `6379`:

```bash
sudo ss -lntp | grep 6379
```

Run Redis on another port:

```bash
redis-server --port 6380
```

Connect using:

```bash
redis-cli -p 6380
```

**Permission denied**

Check the service logs and Redis directory permissions.

For package-managed installations, use the service manager rather than manually running Redis as the root user.

**Docker container exits unexpectedly**

Inspect logs:

```bash
docker logs redis-server
```

Check its status:

```bash
docker ps -a
```

The logs usually provide useful information about configuration errors, invalid permissions, or startup failures.

# 🗁 Practical Exercise

Complete the following tasks:

* Install Redis on your operating system or through Docker.
* Verify the Redis server version.
* Start the Redis server.
* Connect using `redis-cli`.
* Execute `PING`.
* Store and retrieve a string.
* Inspect server information.
* Check the default port.
* Configure a key expiration.
* Stop and restart Redis.
* Verify whether your stored data survives the restart when persistence is configured.
* If using Docker, create a named volume and verify that the data survives container recreation.

**Challenge: Run two Redis instances**

Start one Redis instance on port `6379` and another on port `6380`.

Example:

```bash
redis-server --port 6379 --daemonize yes

redis-server --port 6380 --daemonize yes
```

Connect to each instance:

```bash
redis-cli -p 6379

redis-cli -p 6380
```

Store different values:

```redis
SET instance:name "Redis One"
```

On the second instance:

```redis
SET instance:name "Redis Two"
```

Verify that each instance maintains its own dataset.

Stop the manually started instances using an appropriate shutdown command:

```bash
redis-cli -p 6379 SHUTDOWN
redis-cli -p 6380 SHUTDOWN
```

# 🗁 Knowledge Check

* What are the available methods for installing Redis?
* How do you install Redis on Ubuntu?
* How do you install Redis on macOS?
* What is a practical approach to running Redis on Windows?
* How do you start and stop the Redis service?
* How do you verify that Redis is running?
* What is the default Redis port?
* How do you connect to Redis using `redis-cli`?
* How do you run Redis using Docker?
* Why should you use a Docker volume for persistent data?
* What is the difference between running Redis as a service and running it manually?
* How can you troubleshoot a connection-refused error?
* How can you run multiple Redis instances on one machine?

# 🗁 Key Takeaways

* Redis supports installation through operating-system package managers, Docker, and other deployment methods.
* Ubuntu and Debian users can install Redis using APT.
* macOS users can install Redis using Homebrew.
* Windows developers can use WSL or Docker.
* Docker volumes provide persistent storage outside a container's writable layer.
* Redis normally listens on port `6379`.
* `redis-cli` provides direct access to Redis commands.
* `PING` is a simple way to verify server connectivity.
* Service managers and Docker Compose simplify Redis lifecycle management.
* Installation verification should include connectivity, read/write operations, and persistence testing.

# 🗁 Further Reading

* [Redis Installation Documentation](https://redis.io/docs/latest/operate/oss_and_stack/install/)
* [Redis Quick Start](https://redis.io/docs/latest/get-started/)
* [Redis CLI Documentation](https://redis.io/docs/latest/develop/tools/cli/)
* [Redis Docker Official Image](https://hub.docker.com/_/redis)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Windows Subsystem for Linux Documentation](https://learn.microsoft.com/en-us/windows/wsl/)
* [Homebrew Documentation](https://brew.sh/)
