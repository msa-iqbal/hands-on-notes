# Docker Volumes

Docker volumes provide persistent storage for data generated and used by containers. They allow data to exist independently of a container's lifecycle.

By default, data written inside a container's writable layer is tied to that container. When the container is removed, its writable-layer data is removed as well. Volumes solve this problem by storing data outside the container's writable layer.

Volumes are particularly useful for:

* Database files.
* Application uploads.
* Persistent application data.
* Shared data between containers.
* Backup and recovery.
* Stateful applications.

# 🗁 Why Docker Volumes Are Important

Containers are designed to be disposable. They can be stopped, removed, and recreated whenever necessary.

However, application data often needs to survive these operations.

Consider a database running inside a container:

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=secret \
  postgres:17
```

If the container is removed, its writable-layer data is lost:

```bash
docker rm -f postgres-db
```

Using a volume allows the database files to persist independently of the container:

```bash
docker volume create postgres-data

docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=secret \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

Even if the container is removed, the volume remains available for another container.

# 🗁 How Docker Volumes Work

Docker volumes are managed by the Docker daemon and stored in Docker-managed storage on the host.

A volume is mounted into a container at a specific destination path.

```mermaid
flowchart TD
    A[Docker Host] --> B[Docker Engine]
    B --> C[Docker Volume]
    C --> D[Container Mount Point]
    D --> E[Application]
    E --> F[Read and Write Data]
```

For example:

```bash
docker run -d \
  --name app \
  --mount source=app-data,target=/app/data \
  nginx:latest
```

In this example:

* `app-data` is the Docker volume.
* `/app/data` is the mount point inside the container.
* The application reads and writes data through that directory.
* Docker stores the volume data independently of the container.

# 🗁 Volume Storage Location

On a typical Linux Docker Engine installation, named volumes are stored under:

```text
/var/lib/docker/volumes/
```

A volume may have a directory structure similar to:

```text
/var/lib/docker/volumes/
└── app-data/
    └── _data/
        ├── file1.txt
        └── file2.txt
```

The `_data` directory contains the volume's actual data.

Inspect a volume's storage location:

```bash
docker volume inspect app-data
```

Example output:

```json
[
  {
    "Name": "app-data",
    "Driver": "local",
    "Mountpoint": "/var/lib/docker/volumes/app-data/_data"
  }
]
```

The actual storage location depends on the Docker storage driver, operating system, and Docker configuration. Docker Desktop manages container storage inside its Linux environment.

# 🗁 Creating a Volume

Create a named volume using:

```bash
docker volume create app-data
```

Docker returns the volume name:

```text
app-data
```

List available volumes:

```bash
docker volume ls
```

Example output:

```text
DRIVER    VOLUME NAME
local     app-data
```

# 🗁 Mounting a Volume into a Container

Use the `-v` option to mount a named volume:

```bash
docker run -d \
  --name web-app \
  -v app-data:/usr/share/nginx/html \
  nginx:latest
```

The syntax is:

```text
-v VOLUME_NAME:CONTAINER_PATH
```

Alternatively, use the more explicit `--mount` option:

```bash
docker run -d \
  --name web-app \
  --mount type=volume,source=app-data,target=/usr/share/nginx/html \
  nginx:latest
```

The `--mount` syntax makes the mount type and individual properties explicit.

# 🗁 Writing Data into a Volume

Start a container with a mounted volume:

```bash
docker run -d \
  --name volume-demo \
  -v app-data:/data \
  alpine:latest \
  sleep infinity
```

Create a file inside the mounted directory:

```bash
docker exec volume-demo sh -c \
  "echo 'Persistent Docker data' > /data/message.txt"
```

Read the file:

```bash
docker exec volume-demo cat /data/message.txt
```

Expected output:

```text
Persistent Docker data
```

# 🗁 Verifying Data Persistence

Remove the container:

```bash
docker rm -f volume-demo
```

Create another container using the same volume:

```bash
docker run --rm \
  -v app-data:/data \
  alpine:latest \
  cat /data/message.txt
```

Expected output:

```text
Persistent Docker data
```

The data remains available because it belongs to the volume, not the original container.

# 🗁 Sharing a Volume Between Containers

Multiple containers can mount the same volume.

Create a volume:

```bash
docker volume create shared-data
```

Start the first container:

```bash
docker run -d \
  --name writer \
  -v shared-data:/data \
  alpine:latest \
  sleep infinity
```

Start the second container:

```bash
docker run -d \
  --name reader \
  -v shared-data:/data \
  alpine:latest \
  sleep infinity
```

Write data from the first container:

```bash
docker exec writer sh -c \
  "echo 'Shared container data' > /data/shared.txt"
```

Read data from the second container:

```bash
docker exec reader cat /data/shared.txt
```

Expected output:

```text
Shared container data
```

Both containers access the same underlying volume.

Concurrent writes require appropriate application-level coordination to avoid data corruption or inconsistent results.

# 🗁 Read-Only Volume Mounts

A container can mount a volume in read-only mode.

```bash
docker run -d \
  --name readonly-app \
  -v shared-data:/data:ro \
  alpine:latest \
  sleep infinity
```

The `ro` option prevents the container from modifying data through that mount.

Using `--mount`:

```bash
docker run -d \
  --name readonly-app \
  --mount type=volume,source=shared-data,target=/data,readonly \
  alpine:latest \
  sleep infinity
```

Read-only mounts are useful when multiple containers need to access shared data but only specific containers should modify it.

# 🗁 Volume Lifecycle

A Docker volume has a lifecycle independent of the containers that use it.

```mermaid
flowchart TD
    A[Create Volume] --> B[Mount into Container]
    B --> C[Read and Write Data]
    C --> D[Stop Container]
    D --> E[Remove Container]
    E --> F[Volume Still Exists]
    F --> G[Mount into Another Container]
    G --> H[Access Existing Data]
    H --> I[Remove Volume When No Longer Needed]
```

Important lifecycle behavior:

* Stopping a container does not remove its volumes.
* Removing a container does not normally remove named volumes.
* Recreating a container can reuse an existing volume.
* Removing a volume deletes its stored data.
* A volume cannot normally be removed while it is in use by a container.

# 🗁 Inspecting Volume Usage

List all Docker volumes:

```bash
docker volume ls
```

Inspect a specific volume:

```bash
docker volume inspect app-data
```

Inspect container mounts:

```bash
docker inspect web-app
```

Display only mount information:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  web-app
```

Check disk usage:

```bash
docker system df -v
```

These commands help identify which volumes exist, where they are mounted, and how much storage Docker uses.

# 🗁 Removing Volumes

Remove an unused volume:

```bash
docker volume rm app-data
```

Remove unused volumes:

```bash
docker volume prune
```

Remove unused volumes without confirmation:

```bash
docker volume prune -f
```

Docker does not remove volumes that are still referenced by containers.

Removing a volume permanently deletes its stored data unless a separate backup exists.

# 🗁 Anonymous Volumes

Docker can create an anonymous volume when a container declares a volume destination without providing an explicit volume name.

For example:

```bash
docker run -d \
  --name anonymous-demo \
  -v /app/data \
  alpine:latest \
  sleep infinity
```

Docker creates a volume with an automatically generated identifier.

Inspect the container to discover its mount:

```bash
docker inspect anonymous-demo
```

Anonymous volumes are useful for temporary or automatically managed storage, but named volumes are generally easier to identify and reuse.

# 🗁 Named Volumes vs Anonymous Volumes

| Feature | Named Volume | Anonymous Volume |
|---|---|---|
| Name | User-defined | Automatically generated |
| Identification | Easy | Less convenient |
| Reuse | Explicitly reusable | Requires identifying its generated name |
| Management | Straightforward | More difficult |
| Typical usage | Persistent application data | Automatically allocated storage |

# 🗁 Best Practices

* Use named volumes for important persistent application data.
* Keep application data separate from container images.
* Use descriptive volume names.
* Back up important volumes regularly.
* Avoid deleting volumes without checking their contents.
* Use read-only mounts when containers only need to read shared data.
* Monitor disk usage and remove genuinely unused volumes.
* Avoid accessing Docker-managed volume directories directly while applications are actively writing data.
* Coordinate access when multiple containers write to the same volume.
* Use appropriate backup and recovery procedures for databases.

# 🗁 Practical Example: PostgreSQL with a Named Volume

Create a volume:

```bash
docker volume create postgres-data
```

Run PostgreSQL:

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=appdb \
  -v postgres-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:17
```

Connect to PostgreSQL:

```bash
docker exec -it postgres-db \
  psql -U admin -d appdb
```

Create a table:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

INSERT INTO users (name)
VALUES ('Alice'), ('Bob');
```

Exit the PostgreSQL shell:

```sql
\q
```

Remove the container:

```bash
docker rm -f postgres-db
```

Create another container using the same volume:

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=appdb \
  -v postgres-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:17
```

Verify that the records remain:

```bash
docker exec -it postgres-db \
  psql -U admin -d appdb \
  -c "SELECT * FROM users;"
```

The original database records remain available because PostgreSQL stores its data in the persistent Docker volume.

# 🗁 Summary

Docker volumes provide persistent storage that exists independently of container lifecycles.

Key concepts:

* Volumes store data outside a container's writable layer.
* Named volumes provide predictable storage identifiers.
* Anonymous volumes receive automatically generated names.
* Multiple containers can share a volume.
* Read-only mounts restrict modifications.
* Removing a container does not normally remove its named volumes.
* Removing a volume deletes its stored data.

Volumes are a fundamental part of running stateful applications with Docker.
