# MongoDB Installation

MongoDB can run locally on a development machine, inside a Docker container, or as a managed cloud database through MongoDB Atlas.

This guide covers the main installation approaches, explains the components you need, and walks through verifying a working MongoDB environment.

# 🗁 Installation Options

MongoDB offers several deployment options:

| Option | Description | Best For |
| --- | --- | --- |
| MongoDB Community Server | Self-managed MongoDB database server | Local development and self-hosting |
| MongoDB Atlas | Fully managed cloud database service | Cloud applications and production workloads |
| Docker | MongoDB running inside a container | Isolated development environments |
| MongoDB Enterprise | Commercial self-managed edition | Enterprise environments |

For learning and local development, MongoDB Community Server or Docker is usually sufficient.

# 🗁 Understanding MongoDB Components

A typical local MongoDB installation involves two primary components:

**MongoDB Server (`mongod`)**

The database server process responsible for:

* Accepting database connections.
* Managing databases, collections, and documents.
* Executing queries and updates.
* Managing storage and indexes.
* Handling authentication and authorization.
* Processing replication and other database operations.

**MongoDB Shell (`mongosh`)**

The command-line client used to connect to MongoDB servers and execute database commands.

The shell and server are separate components. Installing `mongosh` alone does not install or start a MongoDB database server.

# 🗁 System Requirements

Before installing MongoDB, consider the following:

* Use a supported 64-bit operating system.
* Check the operating system and architecture compatibility for your selected MongoDB version.
* Ensure sufficient RAM and disk space.
* Use a supported filesystem.
* Have administrative privileges when installing system packages or configuring services.
* Install a compatible MongoDB Shell version.

MongoDB's supported platforms and requirements can change between releases.

Official documentation:

* <https://www.mongodb.com/docs/manual/administration/production-notes/>
* <https://www.mongodb.com/docs/manual/installation/>

# 🗁 Installing MongoDB on Linux

MongoDB provides official installation packages for supported Linux distributions.

The exact commands depend on your distribution, release, and MongoDB version.

Common installation approaches include:

* APT packages for supported Debian and Ubuntu releases.
* RPM packages for supported RHEL-based distributions.
* Official packages for other supported Linux platforms.

**Ubuntu and Debian-based distributions**

The general installation process is:

* Import MongoDB's official package signing key.
* Add the official MongoDB repository for your distribution and selected version.
* Update the package index.
* Install MongoDB Community Server.
* Start and verify the MongoDB service.

Use the official installation guide to select the correct repository configuration:

<https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/>

A typical package installation command, after configuring the repository, looks like this:

```bash
sudo apt-get update

sudo apt-get install -y mongodb-org
```

The `mongodb-org` package installs the MongoDB Community Server components and associated utilities.

**Start MongoDB**

On systemd-based Linux distributions:

```bash
sudo systemctl start mongod
```

**Enable MongoDB at system startup**

```bash
sudo systemctl enable mongod
```

**Check service status**

```bash
sudo systemctl status mongod
```

**Restart MongoDB**

```bash
sudo systemctl restart mongod
```

**Stop MongoDB**

```bash
sudo systemctl stop mongod
```

**View MongoDB service logs**

```bash
sudo journalctl -u mongod
```

Follow the official instructions for your distribution. Package names, service names, repository configuration, and supported versions may differ.

# 🗁 Installing MongoDB on Windows

MongoDB Community Server provides a Windows MSI installer.

**Installation process**

* Visit the official MongoDB Community Server download page.
* Select Windows as the operating system.
* Select the MSI package.
* Choose the appropriate version and architecture.
* Download and execute the installer.
* Follow the installation wizard.

Official download:

<https://www.mongodb.com/try/download/community>

**Installation options**

The installer may offer options such as:

* Complete installation.
* Custom installation directory.
* Install MongoDB as a Windows service.
* Configure the service account.
* Install MongoDB Compass.

For most local development environments, installing MongoDB as a Windows service is convenient.

**Verify the Windows service**

Open PowerShell:

```powershell
Get-Service MongoDB
```

**Start the service**

```powershell
Start-Service MongoDB
```

**Stop the service**

```powershell
Stop-Service MongoDB
```

**Restart the service**

```powershell
Restart-Service MongoDB
```

The service name can differ if a custom service name was selected during installation.

# 🗁 Installing MongoDB on macOS

MongoDB can be installed on macOS using the official packages or Homebrew.

**Using Homebrew**

First, ensure Homebrew is installed:

```bash
brew --version
```

Add MongoDB's official Homebrew tap:

```bash
brew tap mongodb/brew
```

Install MongoDB Community Server:

```bash
brew install mongodb-community
```

The formula installs a MongoDB Community Server version supported by the current tap.

**Start MongoDB as a background service**

```bash
brew services start mongodb-community
```

**Stop MongoDB**

```bash
brew services stop mongodb-community
```

**Restart MongoDB**

```bash
brew services restart mongodb-community
```

**Check installed packages**

```bash
brew list | grep mongodb
```

Official documentation:

<https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/>

# 🗁 Installing MongoDB Shell

MongoDB Shell (`mongosh`) is a standalone command-line client.

Depending on the installation method, it may already be available or may need to be installed separately.

Official download:

<https://www.mongodb.com/try/download/shell>

**Verify the installation**

```bash
mongosh --version
```

**Connect to a local MongoDB server**

```bash
mongosh
```

By default, `mongosh` attempts to connect to a MongoDB server running on:

```text
mongodb://127.0.0.1:27017
```

You can also specify the connection string explicitly:

```bash
mongosh "mongodb://localhost:27017"
```

# 🗁 Installing MongoDB with Docker

Docker provides an isolated way to run MongoDB without installing the database server directly on your operating system.

It is particularly useful when developing applications that require a specific MongoDB version.

**Verify Docker installation**

```bash
docker --version
```

**Pull the MongoDB image**

```bash
docker pull mongo:8.0
```

The tag identifies the MongoDB image version. Select a version compatible with your application and environment.

**Create a persistent volume**

```bash
docker volume create mongodb-data
```

**Run MongoDB**

```bash
docker run -d \
  --name mongodb \
  -p 127.0.0.1:27017:27017 \
  -v mongodb-data:/data/db \
  mongo:8.0
```

This command:

* Runs MongoDB in detached mode.
* Names the container `mongodb`.
* Maps the host's local port 27017 to the container's port 27017.
* Mounts a persistent Docker volume at `/data/db`.
* Starts MongoDB using the selected image.

Binding the host port to `127.0.0.1` keeps this development instance accessible through the local machine rather than exposing it on every network interface.

**Check the running container**

```bash
docker ps
```

**View container logs**

```bash
docker logs mongodb
```

**Connect using MongoDB Shell**

If `mongosh` is installed locally:

```bash
mongosh "mongodb://localhost:27017"
```

Alternatively, execute the shell inside the container:

```bash
docker exec -it mongodb mongosh
```

**Stop the container**

```bash
docker stop mongodb
```

**Start the container again**

```bash
docker start mongodb
```

**Remove the container**

```bash
docker rm -f mongodb
```

Removing the container does not remove the named Docker volume.

To remove the stored database data as well:

```bash
docker volume rm mongodb-data
```

Only remove the volume when its data is no longer needed.

# 🗁 Docker Compose Configuration

Docker Compose makes it easier to manage MongoDB configuration and persistent storage.

Create a `compose.yaml` file:

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: mongodb
    restart: unless-stopped

    ports:
      - "127.0.0.1:27017:27017"

    volumes:
      - mongodb-data:/data/db

volumes:
  mongodb-data:
```

**Start the service**

```bash
docker compose up -d
```

**Check the service**

```bash
docker compose ps
```

**View logs**

```bash
docker compose logs -f mongodb
```

**Stop the service**

```bash
docker compose down
```

The named volume remains available after `docker compose down`.

To remove the containers and their associated named volumes:

```bash
docker compose down -v
```

# 🗁 Installing MongoDB Compass

MongoDB Compass is MongoDB's graphical database management application.

It allows developers to:

* Browse databases and collections.
* View and edit documents.
* Execute queries.
* Build aggregation pipelines.
* Inspect indexes.
* Analyze query performance.
* Manage database connections.

Download:

<https://www.mongodb.com/try/download/compass>

After installation:

* Open MongoDB Compass.
* Enter the connection string.
* Connect to your MongoDB server.
* Explore the available databases and collections.

Example connection string:

```text
mongodb://localhost:27017
```

Compass is a client application. It does not replace the MongoDB server.

# 🗁 Installing MongoDB Atlas

MongoDB Atlas is a managed cloud database platform.

Unlike a local installation, Atlas manages infrastructure and database operations through its cloud service.

**Basic setup**

* Visit <https://www.mongodb.com/cloud/atlas>.
* Create an account.
* Create a project.
* Deploy a database cluster using an available deployment option.
* Configure database access.
* Configure network access.
* Obtain the connection string.
* Connect through `mongosh`, MongoDB Compass, or an application.

**Example Atlas connection string**

```text
mongodb+srv://username:password@cluster.example.mongodb.net/
```

The actual connection string is provided by Atlas.

Replace the placeholders with the appropriate credentials and cluster hostname.

For application connections, store credentials in environment variables or a secrets manager rather than hardcoding them in source code.

Official documentation:

<https://www.mongodb.com/docs/atlas/>

# 🗁 Verifying MongoDB Installation

After installing MongoDB Server and MongoDB Shell, verify that everything works.

**Check the server version**

```bash
mongod --version
```

**Check the shell version**

```bash
mongosh --version
```

**Connect to MongoDB**

```bash
mongosh
```

**Check the current database**

```javascript
db
```

The default database in a new shell session is generally `test`.

**Check the server connection**

```javascript
db.runCommand({ ping: 1 })
```

Expected response:

```javascript
{
  ok: 1
}
```

**Display database information**

```javascript
show dbs
```

**Create a test database**

```javascript
use learning
```

**Insert a test document**

```javascript
db.students.insertOne({
  name: "John",
  course: "MongoDB"
})
```

**Retrieve the document**

```javascript
db.students.find()
```

**Verify the collection**

```javascript
show collections
```

If the document is returned successfully, your MongoDB installation is operational.

# 🗁 Default MongoDB Configuration

MongoDB uses a configuration file to control server behavior.

The configuration file is commonly named:

```text
mongod.conf
```

The exact file location depends on the operating system and installation method.

A simplified YAML configuration example:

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
```

Important settings:

| Setting | Purpose |
| --- | --- |
| `storage.dbPath` | Database storage directory |
| `systemLog.destination` | Log destination |
| `systemLog.path` | Log file location |
| `net.port` | Listening TCP port |
| `net.bindIp` | Network interfaces MongoDB listens on |

This is an illustrative configuration. Paths and permissions must match the actual environment.

# 🗁 Default Port

MongoDB's default server port is:

```text
27017
```

A MongoDB connection string typically includes this port:

```text
mongodb://localhost:27017
```

If the server listens on a different port, specify that port in the connection string.

# 🗁 Troubleshooting Installation Problems

**MongoDB command not found**

Example:

```text
mongod: command not found
```

Possible causes:

* MongoDB Server is not installed.
* The executable directory is not in the system `PATH`.
* Only MongoDB Shell was installed.

Verify the installation and executable location.

**MongoDB service is not running**

On Linux:

```bash
sudo systemctl status mongod
```

Inspect the logs:

```bash
sudo journalctl -u mongod -n 100
```

Check the MongoDB log file if the installation writes logs to a file.

**Connection refused**

Example:

```text
MongoNetworkError: connect ECONNREFUSED 127.0.0.1:27017
```

Possible causes:

* The MongoDB server is stopped.
* The server is listening on another port.
* The server is listening on another network interface.
* A firewall or network rule blocks the connection.

Check the service status and listening port.

On Linux:

```bash
ss -lntp | grep 27017
```

**Port already in use**

Example:

```text
Address already in use
```

Another process may already be using port 27017.

Inspect the listening process:

```bash
sudo ss -lntp | grep 27017
```

Stop the conflicting process or configure MongoDB to use another available port.

**Permission denied**

MongoDB must have permission to access its configured data and log directories.

Check directory ownership and permissions, and ensure that the service runs under the expected operating-system account.

**Database files cannot be opened**

Possible causes:

* Incorrect `storage.dbPath`.
* Missing directory.
* Incorrect filesystem permissions.
* Insufficient disk space.
* Filesystem or storage problems.

Inspect the MongoDB logs for the underlying error.

# 🗁 Uninstalling MongoDB

Uninstallation depends on the installation method.

For a package-managed Linux installation, remove the installed MongoDB packages using the package manager and the official uninstall instructions.

For Homebrew:

```bash
brew services stop mongodb-community
brew uninstall mongodb-community
```

For Docker:

```bash
docker stop mongodb
docker rm mongodb
```

Removing a MongoDB installation does not necessarily remove database files, configuration files, logs, or Docker volumes.

Treat database storage as a separate resource and preserve it when required.

Official uninstall documentation:

<https://www.mongodb.com/docs/manual/tutorial/uninstall-mongodb-on-ubuntu/>

# 🗁 Installation Best Practices

* Prefer official MongoDB packages and repositories.
* Select a MongoDB version compatible with your application.
* Install MongoDB Shell separately when necessary.
* Use persistent storage for Docker-based installations.
* Keep MongoDB bound to localhost during ordinary local development.
* Use authentication when deploying databases beyond isolated local development.
* Avoid exposing MongoDB directly to the public internet.
* Keep database credentials outside application source code.
* Monitor service logs when troubleshooting.
* Back up important database data before upgrades or removal.
* Use MongoDB Atlas when a managed cloud deployment is more appropriate.

# 🗁 Practical Exercises

**Exercise: Install MongoDB locally**

* Install MongoDB Community Server using your operating system's official instructions.
* Install MongoDB Shell.
* Start the MongoDB service.
* Verify the server and shell versions.

**Exercise: Verify the database**

* Connect using `mongosh`.
* Execute a ping command.
* Display available databases.
* Create a database named `practice`.
* Insert a document into a collection named `users`.
* Retrieve the inserted document.

**Exercise: Explore Docker installation**

* Install Docker.
* Pull a MongoDB image.
* Create a persistent volume.
* Run a MongoDB container.
* Connect using `mongosh`.
* Stop and restart the container.
* Verify that the inserted document still exists.

**Exercise: Explore MongoDB Compass**

* Install MongoDB Compass.
* Connect to your local MongoDB instance.
* Browse the `practice` database.
* Inspect the `users` collection.
* View the inserted document.

# 🗁 Knowledge Check

* What is the difference between `mongod` and `mongosh`?
* What is the default MongoDB port?
* Why is persistent storage important when using Docker?
* Does MongoDB Compass install the database server?
* What is MongoDB Atlas?
* How can you verify that a MongoDB server is responding?
* Where can you inspect MongoDB service logs on a systemd-based Linux installation?
* Why should database credentials not be hardcoded into application source code?

# 🗁 Key Takeaways

* MongoDB Community Server provides a self-managed database server.
* `mongod` runs the database server, while `mongosh` provides command-line access.
* MongoDB can run on Linux, Windows, macOS, and Docker.
* MongoDB Compass provides a graphical interface for database management.
* MongoDB Atlas provides managed cloud database infrastructure.
* The default MongoDB port is `27017`.
* Installation verification should include connecting to the server and executing a ping command.
* Docker volumes preserve database files independently of container lifecycle.

# 🗁 Further Reading

* MongoDB Installation: <https://www.mongodb.com/docs/manual/installation/>
* MongoDB Community Server: <https://www.mongodb.com/try/download/community>
* MongoDB Shell: <https://www.mongodb.com/docs/mongodb-shell/>
* MongoDB Compass: <https://www.mongodb.com/docs/compass/>
* MongoDB Docker Image: <https://hub.docker.com/_/mongo>
* MongoDB Atlas: <https://www.mongodb.com/docs/atlas/>
