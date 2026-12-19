# Docker Bind Mounts

Bind mounts allow a file or directory on the Docker host to be mounted directly into a container.

Unlike Docker volumes, which are managed by Docker, bind mounts use an existing host filesystem path.

They are useful when containers need direct access to files stored on the host machine.

Common use cases include:

* Local application development.
* Sharing source code between host and container.
* Accessing configuration files.
* Serving static files from the host.
* Sharing logs and application output.
* Supporting development workflows with live code changes.

# 🗁 How Bind Mounts Work

A bind mount connects a host directory or file to a destination path inside a container.

```mermaid
flowchart TD
    A[Docker Host] --> B[Host Directory]
    B --> C[Bind Mount]
    C --> D[Container Directory]
    D --> E[Application]
    E --> F[Read and Write Host Files]
```

For example:

```bash
docker run -d \
  --name web-app \
  --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html \
  -p 8080:80 \
  nginx:latest
```

In this example:

* `$(pwd)/html` is the directory on the host.
* `/usr/share/nginx/html` is the directory inside the container.
* Nginx serves files directly from the host directory.
* Changes made to mounted files are visible inside the container.

# 🗁 Bind Mount vs Docker Volume

Both bind mounts and Docker volumes provide persistent storage outside a container's writable layer, but they differ in how storage is managed.

| Feature | Bind Mount | Docker Volume |
|---|---|---|
| Storage location | Existing host path | Docker-managed location |
| Creation | Uses an existing host path | Created and managed by Docker |
| Host access | Direct filesystem access | Usually accessed through Docker |
| Portability | Depends on host directory structure | Easier to manage across Docker environments |
| Development | Excellent for source-code sharing | Useful for persistent application data |
| Backup | Host filesystem tools | Docker-aware backup procedures |
| Management | Managed by host | Managed by Docker |

Use bind mounts when the container needs access to specific host files or directories.

Use Docker volumes when Docker-managed persistent storage is more appropriate.

# 🗁 Creating a Bind Mount with --mount

The recommended explicit syntax is:

```bash
docker run -d \
  --name bind-demo \
  --mount type=bind,source=/host/path,target=/container/path \
  nginx:latest
```

The syntax is:

```text
--mount type=bind,source=HOST_PATH,target=CONTAINER_PATH
```

Important properties:

* `type=bind`: Specifies a bind mount.
* `source`: Specifies the host file or directory.
* `target`: Specifies the destination inside the container.

The host source path must exist when using the normal `--mount` bind-mount syntax. Otherwise, Docker reports an error.

# 🗁 Creating a Bind Mount with -v

Docker also supports the shorter `-v` syntax:

```bash
docker run -d \
  --name bind-demo \
  -v /host/path:/container/path \
  nginx:latest
```

The syntax is:

```text
-v HOST_PATH:CONTAINER_PATH
```

The `-v` option can create a missing host directory automatically. This behavior can be convenient, but it may also create an unintended empty directory when the source path is incorrect.

For this reason, `--mount` is generally easier to understand and less error-prone.

# 🗁 Using the Current Working Directory

During development, the current project directory is often mounted into a container.

Example project structure:

```text
my-project/
├── src/
│   └── index.html
├── package.json
└── README.md
```

Run a container with the project directory mounted:

```bash
docker run -d \
  --name development-server \
  --mount type=bind,source="$(pwd)",target=/app \
  node:22-alpine \
  sleep infinity
```

Inspect the mounted files:

```bash
docker exec development-server ls -la /app
```

The container can access the same project files that exist on the host.

# 🗁 Read-Only Bind Mounts

By default, bind mounts are writable.

A container can modify, create, and delete files inside a writable bind mount, and those changes affect the host filesystem.

To prevent modifications, use a read-only mount:

```bash
docker run -d \
  --name readonly-nginx \
  --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html,readonly \
  nginx:latest
```

The container can read files but cannot modify them through that mount.

The equivalent `-v` syntax is:

```bash
docker run -d \
  --name readonly-nginx \
  -v "$(pwd)/html:/usr/share/nginx/html:ro" \
  nginx:latest
```

Read-only mounts are useful for:

* Configuration files.
* Static website assets.
* Certificates and public keys.
* Application files that should not be modified by containers.

# 🗁 Bind Mounting Individual Files

A bind mount can target an individual file instead of an entire directory.

For example, create a configuration file:

```bash
mkdir -p config
echo "server_name localhost;" > config/server.conf
```

Mount the file into a container:

```bash
docker run -d \
  --name config-demo \
  --mount type=bind,source="$(pwd)/config/server.conf",target=/etc/nginx/conf.d/server.conf,readonly \
  nginx:latest
```

This allows the container to access a specific host configuration file.

The source file must exist before the container is created.

# 🗁 Bind Mount Propagation

Bind mount propagation controls whether mount events occurring within one mount namespace are propagated to other mount namespaces.

This behavior matters when containers use nested mounts or interact with host-mounted filesystems.

Common propagation modes include:

| Mode | Behavior |
|---|---|
| `private` | Mount events are not propagated in either direction |
| `rprivate` | Recursive private propagation |
| `shared` | Mount events propagate in both directions |
| `rshared` | Recursive shared propagation |
| `slave` | Receives mount events from the master but does not send them back |
| `rslave` | Recursive slave propagation |

For example:

```bash
docker run -d \
  --name mount-demo \
  --mount type=bind,source=/mnt/data,target=/data,bind-propagation=rshared \
  alpine:latest \
  sleep infinity
```

Propagation settings are advanced features and depend on the host's mount configuration.

# 🗁 Recursive Bind Mounts

A host directory can contain nested mount points.

Docker supports recursive bind mounts, which determine how these nested mounts are handled.

The `bind-recursive` option supports:

* `enabled`: Includes nested submounts where supported.
* `disabled`: Excludes nested submounts.
* `writable`: Includes nested submounts and allows writes where supported.
* `readonly`: Includes nested submounts as read-only where supported.

Example:

```bash
docker run -d \
  --name recursive-demo \
  --mount type=bind,source=/mnt/data,target=/data,bind-recursive=readonly \
  alpine:latest \
  sleep infinity
```

Recursive read-only behavior depends on Linux kernel support. Docker requires Linux kernel 5.12 or later for recursive read-only enforcement of submounts.

# 🗁 Bind Mounting in Development

Bind mounts are especially useful for application development because they allow source-code changes on the host to appear inside a running container.

Example Node.js project:

```text
node-app/
├── src/
│   └── index.js
├── package.json
└── package-lock.json
```

Run a Node.js container:

```bash
docker run -d \
  --name node-development \
  -p 3000:3000 \
  --mount type=bind,source="$(pwd)",target=/app \
  -w /app \
  node:22-alpine \
  sh -c "npm install && npm run dev"
```

The options mean:

* `-p 3000:3000`: Publishes the application port.
* `source="$(pwd)"`: Uses the current host directory.
* `target=/app`: Mounts the project into the container.
* `-w /app`: Sets the container working directory.
* `npm install`: Installs project dependencies.
* `npm run dev`: Starts the development server.

When source files change on the host, the container sees those changes immediately.

Whether the application reloads automatically depends on its development server or file-watching configuration.

# 🗁 Handling File Permissions

Bind mounts expose host filesystem ownership and permission behavior to the container.

A container process may not have permission to read or modify mounted files.

Inspect host file permissions:

```bash
ls -la
```

Inspect the container's user:

```bash
docker exec node-development id
```

Run a container with a specific user ID and group ID:

```bash
docker run --rm \
  --user "$(id -u):$(id -g)" \
  --mount type=bind,source="$(pwd)",target=/app \
  -w /app \
  node:22-alpine \
  sh -c "id && ls -la"
```

On Linux, matching the container process UID and GID with the host user can help prevent permission problems.

Do not solve permission problems by blindly applying broad permissions such as `chmod -R 777`.

# 🗁 Inspecting Bind Mounts

Inspect a container:

```bash
docker inspect bind-demo
```

Display only mount information:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  bind-demo
```

A mount entry may contain:

```json
{
  "Type": "bind",
  "Source": "/home/user/project",
  "Destination": "/app",
  "Mode": "",
  "RW": true,
  "Propagation": "rprivate"
}
```

Important fields:

* `Type`: Mount type.
* `Source`: Host filesystem path.
* `Destination`: Container mount path.
* `RW`: Whether the mount is writable.
* `Propagation`: Mount propagation setting.

# 🗁 Mounting Over Existing Container Data

When a bind mount is attached to a directory that already contains files in the container, the mounted host directory hides the existing container directory contents.

For example:

```bash
docker run -d \
  --name nginx-bind \
  --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html \
  nginx:latest
```

Nginx's original web files at `/usr/share/nginx/html` become hidden while the bind mount is active.

They are not deleted from the image; they are simply obscured by the mounted directory.

When the container is recreated without that mount, the original image contents become visible again.

This behavior is important when mounting directories containing application dependencies, configuration files, or web assets.

# 🗁 Removing Bind Mounts

Bind mounts do not have a separate Docker volume object to remove.

They are detached when the container using them is removed.

Remove the container:

```bash
docker rm -f bind-demo
```

The host directory and its contents remain unchanged.

This differs from removing a Docker volume, which deletes the volume's stored data.

# 🗁 Bind Mount Best Practices

* Use absolute host paths when defining bind mounts.
* Prefer `--mount` for explicit and readable mount configuration.
* Verify that the host source path exists before starting a container.
* Use read-only mounts for configuration and static assets whenever possible.
* Avoid mounting sensitive host directories unnecessarily.
* Do not expose the Docker socket through a bind mount unless the application genuinely requires Docker API access.
* Pay attention to UID, GID, and filesystem permissions.
* Avoid mounting over container directories without understanding which files will become hidden.
* Keep development and production mount configurations separate.
* Use Docker volumes for data that should be managed independently of the host project directory.

# 🗁 Practical Example: Nginx with Host Website Files

Create a website directory:

```bash
mkdir -p website
```

Create an HTML file:

```bash
cat > website/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Docker Bind Mount</title>
</head>
<body>
    <h1>Hello from a Docker Bind Mount</h1>
    <p>This page is served from the host filesystem.</p>
</body>
</html>
EOF
```

Start Nginx:

```bash
docker run -d \
  --name bind-nginx \
  -p 8080:80 \
  --mount type=bind,source="$(pwd)/website",target=/usr/share/nginx/html,readonly \
  nginx:latest
```

Open the website:

```text
http://localhost:8080
```

Verify the response:

```bash
curl http://localhost:8080
```

Edit the host file:

```bash
cat > website/index.html <<'EOF'
<!DOCTYPE html>
<html>
<body>
    <h1>Updated Website</h1>
    <p>The host file changed without rebuilding the image.</p>
</body>
</html>
EOF
```

Request the page again:

```bash
curl http://localhost:8080
```

Nginx serves the updated content because it reads directly from the mounted host directory.

Clean up:

```bash
docker rm -f bind-nginx
```

The `website` directory and its files remain on the host.

# 🗁 Summary

Bind mounts connect existing host files or directories directly to container paths.

Key concepts:

* Bind mounts use host filesystem paths.
* They are useful for development and configuration sharing.
* Changes to writable mounted files affect the host filesystem.
* Read-only mounts prevent container writes through the mount.
* Nested mount behavior can be controlled through propagation settings.
* Existing container files can be hidden by mounted directories.
* Removing a container does not delete the original host files.

Bind mounts are an important tool for connecting containerized applications with the host filesystem.
