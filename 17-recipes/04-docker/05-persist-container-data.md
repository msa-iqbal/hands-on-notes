# Persist Container Data

Docker containers are designed to be replaceable and disposable. When a container is removed, data stored only in its writable container layer is normally lost.

For applications that manage important information—such as databases, uploaded files, application logs, and user-generated content—data must be stored outside the container's writable layer.

Docker provides several storage mechanisms to persist data beyond the lifecycle of individual containers:

* **Volumes:** Docker-managed storage, recommended for most persistent container data.
* **Bind mounts:** Connect a specific host filesystem path to a container path.
* **tmpfs mounts:** Store temporary data in host memory without persisting it to disk.
* **Named volumes:** Volumes identified by an explicit name.
* **Anonymous volumes:** Volumes created without an explicit name.

This guide explains how to configure, inspect, back up, restore, and manage persistent container storage.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Understand Docker container storage layers.
* Explain the differences between volumes, bind mounts, and tmpfs mounts.
* Create and manage named volumes.
* Persist database and application data.
* Configure bind mounts and read-only mounts.
* Use volumes with Docker Compose.
* Back up and restore persistent data.
* Troubleshoot common storage problems.
* Apply storage security and maintenance best practices.

# 🗁 Prerequisites

You should have:

* Docker Engine installed and running.
* Basic knowledge of Docker images and containers.
* Familiarity with Docker CLI commands.
* Basic Linux filesystem knowledge.
* A containerized application that requires persistent storage.

# 🗁 Understand Container Writable Layers

When Docker creates a container from an image, it adds a writable layer on top of the image's read-only layers.

The container can create, modify, and delete files in its writable layer without changing the original image.

However, this layer belongs to the container itself.

When the container is removed, its writable layer is removed as well.

```mermaid
flowchart TB
    subgraph IMAGE["Docker Image"]
        A["Base Image Layer"]
        B["Application Dependencies Layer"]
        C["Application Files Layer"]
    end

    subgraph CONTAINER["Container"]
        D["Writable Container Layer"]
    end

    subgraph STORAGE["Persistent Storage"]
        E["Docker Named Volume"]
        F["Host Bind Mount"]
    end

    A --> B
    B --> C
    C --> D
    D -. "Application writes data" .-> E
    D -. "Application writes data" .-> F
```

Files stored in a volume or bind mount exist independently of the container's writable layer.

This means you can remove and recreate a container while retaining the data stored in those external storage locations.

# 🗁 Docker Storage Types

Docker supports several storage mechanisms.

| Storage Type | Managed By | Persistence | Typical Use |
|---|---|---|---|
| Named volume | Docker | Survives container removal | Databases and application data |
| Anonymous volume | Docker | Survives container removal until removed | Temporary or automatically assigned persistent storage |
| Bind mount | Host filesystem | Depends on host path lifecycle | Source code and host-managed files |
| tmpfs mount | Host memory | Temporary; lost when stopped or host restarts | Temporary sensitive data |

# 🗁 Docker Volumes

A Docker volume is a storage location managed by Docker.

Volumes are stored outside the container's writable layer and can be attached to multiple containers.

They are particularly useful for:

* Database files.
* Uploaded documents and images.
* Application-generated files.
* Persistent service data.
* Shared application storage.

Docker manages the volume lifecycle separately from the containers that use it.

# 🗁 Create a Named Volume

Create a volume:

```bash
docker volume create app_data
```

List available volumes:

```bash
docker volume ls
```

Inspect the volume:

```bash
docker volume inspect app_data
```

Docker returns information about the volume, including its name, driver, and mountpoint.

The mountpoint is managed by Docker. Avoid modifying Docker-managed volume directories directly unless you have a specific administrative reason and understand the implications.

# 🗁 Attach a Volume to a Container

Run an Nginx container with a named volume:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  --mount source=app_data,target=/usr/share/nginx/html \
  nginx:alpine
```

The volume `app_data` is mounted inside the container at:

```text
/usr/share/nginx/html
```

Files written to that container path are stored in the volume.

Create a test file inside the container:

```bash
docker exec web-server sh -c \
  'echo "Persistent Docker Data" > /usr/share/nginx/html/index.html'
```

Check the file:

```bash
docker exec web-server cat /usr/share/nginx/html/index.html
```

Open the application:

```text
http://localhost:8080
```

You should see:

```text
Persistent Docker Data
```

# 🗁 Verify Data Persistence

Remove the container:

```bash
docker rm -f web-server
```

Create a new container using the same volume:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  --mount source=app_data,target=/usr/share/nginx/html \
  nginx:alpine
```

Read the previously created file:

```bash
docker exec web-server cat /usr/share/nginx/html/index.html
```

Expected output:

```text
Persistent Docker Data
```

The file remains available because it was stored in the named volume rather than the original container's writable layer.

# 🗁 Understand the --mount Option

The `--mount` option provides an explicit way to configure storage.

General syntax:

```bash
docker run --mount type=volume,source=VOLUME_NAME,target=CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app_data,target=/app/data \
  nginx:alpine
```

Common mount properties:

| Property | Description |
|---|---|
| `type` | Storage type, such as `volume`, `bind`, or `tmpfs` |
| `source` | Volume name or host source path |
| `target` | Destination path inside the container |
| `readonly` | Mounts storage as read-only |
| `volume-subpath` | Mounts a subdirectory of an existing volume |

For a named volume:

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app_data,target=/app/data,readonly \
  nginx:alpine
```

The container can read the mounted data but cannot write to it through that mount.

# 🗁 Use the -v Option

Docker also supports the shorter `-v` or `--volume` syntax.

General syntax:

```bash
docker run -v VOLUME_NAME:CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -d \
  --name app \
  -v app_data:/app/data \
  nginx:alpine
```

The `-v` option is concise, but `--mount` is often easier to read because its configuration is explicit.

# 🗁 Named Volumes vs Anonymous Volumes

A named volume has an explicit identifier:

```bash
docker run -d \
  --name app \
  -v app_data:/app/data \
  nginx:alpine
```

An anonymous volume is created without an explicit volume name:

```bash
docker run -d \
  --name app \
  -v /app/data \
  nginx:alpine
```

Docker assigns an identifier to the anonymous volume.

List volumes:

```bash
docker volume ls
```

Inspect the container's mounts:

```bash
docker inspect app
```

Named volumes are generally easier to manage because their names can be reused when containers are recreated.

Anonymous volumes can be useful when explicit volume naming is unnecessary, but they can become difficult to track and clean up.

# 🗁 Configure Bind Mounts

A bind mount connects a directory or file from the host filesystem to a path inside a container.

Unlike a named volume, a bind mount uses a specific host path.

For example, suppose your project directory is:

```text
my-project/
├── index.html
├── css/
└── images/
```

Run Nginx with the project directory mounted:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  --mount type=bind,source="$(pwd)",target=/usr/share/nginx/html \
  nginx:alpine
```

The host directory is mounted at:

```text
/usr/share/nginx/html
```

Changes made to files in the host directory become visible inside the container.

This is useful for development because you can edit source files without rebuilding the Docker image.

# 🗁 Bind Mount with Read-Only Access

A bind mount can be configured as read-only.

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  --mount type=bind,source="$(pwd)",target=/usr/share/nginx/html,readonly \
  nginx:alpine
```

The container can read the mounted files but cannot modify them through this mount.

Read-only mounts are useful for:

* Static website content.
* Configuration files.
* Certificates and public assets.
* Application files that should not be modified by containers.

# 🗁 Named Volumes vs Bind Mounts

| Feature | Named Volume | Bind Mount |
|---|---|---|
| Storage location | Docker-managed | Specific host path |
| Creation | Docker volume commands or Compose | Host path must be available |
| Portability | Easier to manage across container environments | Depends on host filesystem layout |
| Host access | Through Docker-managed storage | Direct host filesystem access |
| Development source code | Less convenient | Very convenient |
| Database persistence | Recommended | Possible, but requires careful host management |
| Backup | Docker volume backup workflows | Host filesystem backup tools |
| Permissions | Docker-managed storage behavior | Host ownership and permissions matter |

Use named volumes for most persistent application data.

Use bind mounts when the application needs direct access to specific host files or directories.

# 🗁 Configure tmpfs Mounts

A tmpfs mount stores temporary data in host memory.

It does not create persistent disk storage.

Example:

```bash
docker run -d \
  --name temporary-app \
  --mount type=tmpfs,target=/app/tmp \
  nginx:alpine
```

The directory `/app/tmp` is backed by temporary memory storage.

You can configure a size limit:

```bash
docker run -d \
  --name temporary-app \
  --mount type=tmpfs,target=/app/tmp,tmpfs-size=67108864 \
  nginx:alpine
```

The example sets a maximum size of 64 MiB.

tmpfs mounts are useful for:

* Temporary application files.
* Scratch data.
* Sensitive temporary information.
* Workloads that do not need persistent disk storage.

Do not use tmpfs for information that must survive container removal or host restarts.

# 🗁 Persist PostgreSQL Database Data

Databases require persistent storage because their files must survive container recreation.

Create a volume:

```bash
docker volume create postgres_data
```

Start PostgreSQL:

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-me \
  -e POSTGRES_DB=appdb \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:17-alpine
```

The PostgreSQL data directory is stored in the named volume.

Connect to PostgreSQL:

```bash
docker exec -it postgres-db \
  psql -U appuser -d appdb
```

Create a test table:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

INSERT INTO users (name)
VALUES ('Alice'), ('Bob');

SELECT * FROM users;
```

Exit the PostgreSQL shell:

```sql
\q
```

Remove the database container:

```bash
docker rm -f postgres-db
```

Create a new container using the same volume:

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-me \
  -e POSTGRES_DB=appdb \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:17-alpine
```

Query the table again:

```bash
docker exec -it postgres-db \
  psql -U appuser -d appdb \
  -c "SELECT * FROM users;"
```

The records remain available because the database files were stored in `postgres_data`.

For production, use strong credentials, controlled access, and regular database backups. A persistent volume alone is not a backup strategy.

# 🗁 Persist Data with Docker Compose

Docker Compose makes persistent storage easier to configure.

Create a project directory:

```bash
mkdir persistent-app
cd persistent-app
```

Create `compose.yaml`:

```yaml
services:
  db:
    image: postgres:17-alpine
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Start the service:

```bash
docker compose up -d
```

Check the container:

```bash
docker compose ps
```

Inspect the volume:

```bash
docker volume ls
```

Compose creates a project-scoped volume based on the project name and the declared volume name.

For example, a project named `persistent-app` commonly creates a volume named:

```text
persistent-app_postgres_data
```

The exact generated name depends on the Compose project name and configuration.

# 🗁 Configure a Bind Mount in Docker Compose

Use bind mounts when application files must remain accessible directly from the host.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - type: bind
        source: ./website
        target: /usr/share/nginx/html
        read_only: true
```

Project structure:

```text
website-project/
├── compose.yaml
└── website/
    ├── index.html
    ├── style.css
    └── images/
```

Start the service:

```bash
docker compose up -d
```

The container reads website files from the host directory.

The `read_only: true` setting prevents the container from writing through that mount.

# 🗁 Share a Volume Between Containers

A named volume can be attached to multiple containers.

For example:

```yaml
services:
  writer:
    image: alpine:latest
    command: sh -c "while true; do date >> /data/timestamps.log; sleep 5; done"
    volumes:
      - shared_data:/data

  reader:
    image: alpine:latest
    command: sh -c "while true; do cat /data/timestamps.log 2>/dev/null || true; sleep 10; done"
    volumes:
      - shared_data:/data:ro

volumes:
  shared_data:
```

Start the services:

```bash
docker compose up -d
```

View the reader logs:

```bash
docker compose logs -f reader
```

The writer adds timestamps to the shared volume, and the reader accesses the same data using a read-only mount.

This example demonstrates shared filesystem access. For production applications, consider file locking, concurrent writes, consistency, and application-level coordination.

# 🗁 Inspect Container Mounts

Inspect a container:

```bash
docker inspect postgres-db
```

Display only its mount configuration:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  postgres-db
```

A mount entry typically contains information such as:

* Type.
* Name.
* Source.
* Destination.
* Read/write mode.
* Propagation settings where applicable.

You can also inspect a volume directly:

```bash
docker volume inspect postgres_data
```

# 🗁 Backup a Docker Volume

Persistent data should be backed up independently of the container lifecycle.

Docker supports using a temporary helper container to archive volume contents.

Create a backup directory on the host:

```bash
mkdir -p backups
```

Run a temporary Alpine container to create a compressed archive:

```bash
docker run --rm \
  --mount source=postgres_data,target=/source,readonly \
  --mount type=bind,source="$(pwd)/backups",target=/backup \
  alpine:latest \
  tar -czf /backup/postgres_data.tar.gz -C /source .
```

This command:

1. Mounts `postgres_data` as read-only.
2. Mounts the host backup directory.
3. Creates a compressed archive of the volume contents.
4. Removes the temporary helper container after completion.

Verify the backup:

```bash
ls -lh backups/
```

List the archive contents:

```bash
tar -tzf backups/postgres_data.tar.gz
```

**Important:** A filesystem-level archive of a running database volume is not automatically a transaction-consistent database backup. For reliable database backups, use the database's native backup tools or stop the database cleanly before archiving its files.

For PostgreSQL, a logical backup can be created with `pg_dump`:

```bash
docker exec postgres-db \
  pg_dump -U appuser -d appdb \
  > backups/appdb.sql
```

A logical backup is often more portable across PostgreSQL installations than copying raw database files.

# 🗁 Restore a Docker Volume

Create a new volume for restoration:

```bash
docker volume create postgres_data_restored
```

Restore an archive into the volume:

```bash
docker run --rm \
  --mount source=postgres_data_restored,target=/restore \
  --mount type=bind,source="$(pwd)/backups",target=/backup,readonly \
  alpine:latest \
  sh -c "tar -xzf /backup/postgres_data.tar.gz -C /restore"
```

Verify the restored volume:

```bash
docker volume inspect postgres_data_restored
```

For a PostgreSQL logical backup, create a target database and restore with `psql`:

```bash
docker exec -i postgres-db \
  psql -U appuser -d appdb \
  < backups/appdb.sql
```

Make sure the target database is prepared appropriately and that the backup matches the target database version and schema expectations.

# 🗁 Remove Docker Volumes

List available volumes:

```bash
docker volume ls
```

Remove a specific volume:

```bash
docker volume rm app_data
```

Docker does not normally allow removal of a volume that is currently in use by a container.

Find containers using a volume:

```bash
docker ps -a --filter volume=app_data
```

Remove the associated container if it is no longer required:

```bash
docker rm -f web-server
```

Then remove the volume:

```bash
docker volume rm app_data
```

Remove unused volumes:

```bash
docker volume prune
```

Review the command's prompt before confirming the cleanup.

To remove unused anonymous and named volumes:

```bash
docker volume prune --all
```

This can remove volumes that are not referenced by any container, including stopped containers. Do not run it without reviewing which data may become inaccessible.

# 🗁 Storage Lifecycle

The following diagram illustrates how persistent volumes remain independent of container recreation.

```mermaid
flowchart TD
    A["Create Named Volume"] --> B["Create Container"]
    B --> C["Mount Volume"]
    C --> D["Application Writes Data"]
    D --> E["Data Stored in Volume"]
    E --> F["Stop Container"]
    F --> G["Remove Container"]
    G --> H["Create New Container"]
    H --> I["Attach Existing Volume"]
    I --> J["Application Reads Existing Data"]
```

# 🗁 Common Storage Problems

**1. Data disappears after container removal**

Possible cause:

Data was stored in the container's writable layer instead of an external volume or bind mount.

Inspect the container:

```bash
docker inspect container-name
```

Check the `Mounts` section and verify that the expected data directory is mounted.

**2. Permission denied when accessing a bind mount**

Possible cause:

The container process does not have the required permissions on the host directory.

Inspect host ownership:

```bash
ls -ld ./data
```

Inspect the user inside the container:

```bash
docker exec container-name id
```

Adjust host directory ownership or permissions according to the application's required user and security policy.

Avoid using unrestricted permissions such as `chmod -R 777` as a general solution.

**3. Volume is already in use**

Possible cause:

One or more containers still reference the volume.

Find containers using it:

```bash
docker ps -a --filter volume=app_data
```

Stop and remove the relevant containers before removing the volume.

**4. Bind mount source path does not exist**

Possible cause:

The source path is incorrect or the host directory has not been created.

Check the path:

```bash
pwd
ls -la
```

Create the required directory:

```bash
mkdir -p ./data
```

Use the correct absolute or project-relative path in the mount configuration.

**5. Container cannot write to a mounted directory**

Possible cause:

The mount is read-only or the host directory permissions prevent writing.

Inspect the mount:

```bash
docker inspect container-name
```

Check whether the mount has read-only access and verify the ownership and permissions of the host directory.

**6. Database fails after restoring volume data**

Possible causes include:

* Incomplete or inconsistent backup.
* Incorrect file ownership.
* Incompatible database versions.
* Incorrect storage path.
* Database configuration differences.

Inspect the database logs:

```bash
docker logs postgres-db
```

For database recovery, prefer a verified database-native backup when available.

# 🗁 Storage Best Practices

* Use named volumes for persistent application data.
* Use bind mounts for source code and explicitly host-managed files.
* Use read-only mounts whenever write access is unnecessary.
* Use tmpfs for temporary data that should not persist on disk.
* Keep important data outside container writable layers.
* Back up persistent volumes regularly.
* Test restoration procedures instead of only creating backups.
* Use database-native backup tools for production databases.
* Avoid manually modifying Docker-managed volume directories.
* Apply appropriate filesystem ownership and permissions.
* Avoid mounting sensitive host directories unnecessarily.
* Do not remove volumes without checking their contents and usage.
* Use clear, descriptive volume names.
* Monitor disk usage and storage capacity.
* Document the storage location and backup policy for every stateful service.
* Separate application data from temporary cache and runtime files.

# 🗁 Security Considerations

Persistent storage can contain sensitive application information.

Protect it by following these practices:

* Restrict access to host directories and Docker volumes.
* Avoid exposing database files through unnecessary bind mounts.
* Use read-only mounts for services that only need read access.
* Store credentials separately from application data.
* Encrypt backups when they contain sensitive information.
* Limit access to backup directories.
* Avoid placing secrets in container images.
* Review container user permissions.
* Keep backup retention policies aligned with business requirements.
* Test backup restoration and access controls.

# 🗁 Quick Reference

**Create a named volume:**

```bash
docker volume create app_data
```

**List volumes:**

```bash
docker volume ls
```

**Inspect a volume:**

```bash
docker volume inspect app_data
```

**Attach a volume to a container:**

```bash
docker run -d \
  --name app \
  --mount source=app_data,target=/app/data \
  nginx:alpine
```

**Attach a read-only volume:**

```bash
docker run -d \
  --name app \
  --mount source=app_data,target=/app/data,readonly \
  nginx:alpine
```

**Use a bind mount:**

```bash
docker run -d \
  --name app \
  --mount type=bind,source="$(pwd)/data",target=/app/data \
  nginx:alpine
```

**Remove a container:**

```bash
docker rm -f app
```

**Remove a volume:**

```bash
docker volume rm app_data
```

**Remove unused volumes:**

```bash
docker volume prune
```

**Inspect container mounts:**

```bash
docker inspect app
```

**Start a Compose application:**

```bash
docker compose up -d
```

**Stop a Compose application:**

```bash
docker compose down
```

# 🗁 Summary

Docker storage mechanisms allow application data to survive container recreation and removal.

Named volumes provide Docker-managed persistent storage and are the preferred option for most containerized databases and application data. Bind mounts connect host directories to containers and are particularly useful for development and host-managed files. tmpfs mounts provide temporary memory-backed storage for data that does not need to persist.

A reliable containerized application should have an explicit storage design, appropriate permissions, regular backups, and a tested restoration process.

Persistent storage is a fundamental requirement for operating stateful applications safely with Docker.
