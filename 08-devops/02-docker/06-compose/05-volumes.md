# Docker Compose Volumes

Docker Compose volumes define how persistent storage is mounted into application containers.

Containers are designed to be disposable. When a container is removed and recreated, data stored only in its writable container layer is not guaranteed to remain available.

Volumes provide storage outside the container's writable layer, allowing application data to survive container replacement.

Docker Compose makes volume management easier by allowing storage resources to be declared directly in `compose.yaml`.

Example:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

In this configuration:

* `database-data` is a named Docker volume.
* `/var/lib/postgresql/data` is the storage location inside the container.
* PostgreSQL data persists independently of the database container.

# 🗁 Volume Types

Docker Compose supports different storage mounting approaches.

| Type | Description | Common Use |
|---|---|---|
| Named volume | Docker-managed persistent storage | Databases and application data |
| Bind mount | Mounts a host filesystem path | Development and configuration files |
| Anonymous volume | Docker-managed volume without an explicit name | Temporary or image-defined storage |
| `tmpfs` mount | Stores data in host memory | Temporary sensitive or transient data |

Each type serves a different purpose.

# 🗁 Named Volumes

Named volumes are managed by Docker and identified by explicit names.

Example:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

Compose creates the volume when it is needed.

Inspect volumes:

```bash
docker volume ls
```

Inspect a specific volume:

```bash
docker volume inspect project_database-data
```

Remove the application containers without deleting the volume:

```bash
docker compose down
```

Remove containers and named volumes declared by the Compose project:

```bash
docker compose down -v
```

Named volumes are generally the preferred option for persistent application data.

# 🗁 Volume Naming

Compose normally scopes named volumes using the project name.

For example:

```yaml
name: ecommerce

services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

The resulting Docker volume name is normally:

```text
ecommerce_database-data
```

This helps prevent resource-name conflicts between different Compose projects.

You can specify an explicit volume name:

```yaml
volumes:
  database-data:
    name: ecommerce-postgres-data
```

The specified name is used directly instead of the default project-prefixed name.

# 🗁 Bind Mounts

Bind mounts connect a file or directory from the host filesystem to a path inside a container.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - ./backend:/app
```

The host directory `./backend` is mounted at `/app` inside the container.

Bind mounts are useful for:

* Application source code.
* Configuration files.
* Development workflows.
* Direct access to host-generated files.
* Sharing files between the host and containers.

Long syntax provides more explicit configuration:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - type: bind
        source: ./backend
        target: /app
```

# 🗁 Read-Only Mounts

A volume or bind mount can be mounted as read-only.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    volumes:
      - ./html:/usr/share/nginx/html:ro
```

Long syntax:

```yaml
services:
  frontend:
    image: nginx:alpine
    volumes:
      - type: bind
        source: ./html
        target: /usr/share/nginx/html
        read_only: true
```

The container can read the mounted files but cannot modify them through that mount.

Read-only mounts are useful for configuration files, static assets, and other data that containers should not modify.

# 🗁 Anonymous Volumes

Anonymous volumes do not have an explicitly declared name.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - /app/node_modules
```

Docker creates an anonymous volume for the target path.

Anonymous volumes are useful when a container needs independent storage for a particular directory.

However, they are less convenient to manage because their names are generated automatically.

Use named volumes when persistent storage needs to be explicitly identified and managed.

# 🗁 Temporary Filesystem Mounts

A `tmpfs` mount stores temporary data in memory rather than in a persistent Docker volume.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    tmpfs:
      - /tmp
```

Long syntax:

```yaml
services:
  backend:
    image: node:22-alpine
    tmpfs:
      - type: tmpfs
        target: /tmp
        tmpfs:
          size: 67108864
          mode: 1777
```

This example configures a temporary filesystem with a maximum size of approximately 64 MiB.

Typical use cases include:

* Temporary application files.
* Runtime caches.
* Transient processing data.
* Files that should not be persisted to a Docker volume.

`tmpfs` support and behavior depend on the Docker platform.

# 🗁 Volume Top-Level Configuration

The top-level `volumes` section declares named volumes used by services.

Example:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
    driver: local
```

Important volume configuration properties include:

| Property | Purpose |
|---|---|
| `driver` | Selects the volume driver |
| `driver_opts` | Supplies driver-specific options |
| `external` | References a volume managed outside the project |
| `name` | Defines the actual Docker volume name |
| `labels` | Attaches metadata to the volume |

# 🗁 External Volumes

An external volume is created and managed outside the current Compose project.

Create a volume manually:

```bash
docker volume create shared-data
```

Reference it from Compose:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - shared-data:/var/lib/postgresql/data

volumes:
  shared-data:
    external: true
```

Compose expects the volume to exist already.

If it does not exist, Compose reports an error rather than creating it as a project-owned volume.

External volumes are useful when:

* Multiple Compose projects share persistent data.
* Storage is managed by infrastructure automation.
* A volume must survive the lifecycle of a particular Compose project.

Compose does not remove external volumes when running `docker compose down -v`.

# 🗁 External Volume Names

The `name` property specifies the actual Docker volume name.

Example:

```yaml
volumes:
  database-data:
    name: production-postgres-data
```

The logical name inside the Compose file is `database-data`, while Docker uses `production-postgres-data`.

For an existing external volume:

```yaml
volumes:
  database-data:
    name: production-postgres-data
    external: true
```

# 🗁 Volume Drivers

Docker volume drivers control how volume storage is provided.

The default `local` driver stores data on the Docker host.

Example:

```yaml
volumes:
  database-data:
    driver: local
```

A driver can also receive additional options:

```yaml
volumes:
  shared-storage:
    driver: local
    driver_opts:
      type: nfs
      o: addr=192.168.1.100,rw,nfsvers=4
      device: ":/exports/application-data"
```

This example illustrates an NFS-backed volume using the local driver.

The host must have the required networking and filesystem support, and the remote export must be accessible.

Other volume drivers can integrate Docker with external storage systems.

# 🗁 Volume Labels

Labels attach metadata to volumes.

Example:

```yaml
volumes:
  database-data:
    labels:
      application: ecommerce
      environment: production
      managed-by: compose
```

Inspect volume labels:

```bash
docker volume inspect project_database-data
```

Labels are useful for resource identification, automation, and infrastructure management.

# 🗁 Volume Subpaths

The `volume.subpath` property allows a service to mount a specific subdirectory of a volume.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    volumes:
      - type: volume
        source: application-data
        target: /app/data
        volume:
          subpath: backend

volumes:
  application-data:
```

The service mounts the `backend` subdirectory of the named volume.

The subdirectory must exist before it can be mounted.

This feature is useful when multiple services need separate directories within a shared volume.

# 🗁 Mount Propagation

Bind mounts can use propagation settings on supported Linux environments.

Example:

```yaml
services:
  monitoring:
    image: alpine:latest
    volumes:
      - type: bind
        source: /mnt/storage
        target: /mnt/storage
        bind:
          propagation: rshared
```

Mount propagation controls how mount events are shared between the host and container mount namespaces.

Common propagation modes include:

| Mode | Behavior |
|---|---|
| `private` | Mount events are not propagated |
| `rprivate` | Recursive private propagation |
| `shared` | Mount events propagate in both directions |
| `rshared` | Recursive shared propagation |
| `slave` | Receives mount events from a shared peer |
| `rslave` | Recursive slave propagation |

Mount propagation is an advanced Linux filesystem feature and is not required for ordinary application storage.

# 🗁 Volume Consistency and Permissions

Storage permissions can prevent containers from reading or writing mounted data.

For example, a process running as user ID `1000` may not have permission to write to a host directory owned by another user.

Inspect host directory permissions:

```bash
ls -ld ./data
```

Inspect the container user:

```bash
docker compose exec backend id
```

Change ownership where appropriate:

```bash
sudo chown -R 1000:1000 ./data
```

For production systems, define appropriate ownership and permissions instead of relying on unrestricted access.

Important considerations:

* Container users and host users have separate identity contexts.
* Bind mounts preserve host filesystem permission behavior.
* Named volume ownership may depend on image initialization and application behavior.
* Rootless Docker introduces additional ownership and mapping considerations.
* Read-only mounts prevent modifications through that mount but do not make the entire container filesystem read-only.

# 🗁 Sharing Volumes Between Services

Multiple services can mount the same named volume.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - shared-data:/app/data

  worker:
    image: node:22-alpine
    volumes:
      - shared-data:/app/data

volumes:
  shared-data:
```

Both services access the same persistent storage.

This is useful for file-processing systems and shared application data.

However, concurrent writes can introduce data consistency problems.

Applications must coordinate access appropriately using locking, atomic file operations, or other synchronization mechanisms.

# 🗁 Read-Only Shared Volumes

One service can write to a volume while another service reads from it.

Example:

```yaml
services:
  uploader:
    image: alpine:latest
    command: ["sh", "-c", "sleep infinity"]
    volumes:
      - shared-data:/data

  web:
    image: nginx:alpine
    volumes:
      - shared-data:/usr/share/nginx/html:ro

volumes:
  shared-data:
```

The uploader has read-write access.

The web service has read-only access.

This pattern is useful for separating file creation from file serving.

# 🗁 Volume Backup Considerations

Persistent storage should be backed up independently of container lifecycle operations.

A basic backup approach uses a temporary container to archive a named volume.

Example:

```bash
docker run --rm \
  -v project_database-data:/source:ro \
  -v "$PWD/backups:/backup" \
  alpine \
  tar -czf /backup/database-data.tar.gz -C /source .
```

Restore into an existing volume:

```bash
docker run --rm \
  -v project_database-data:/target \
  -v "$PWD/backups:/backup:ro" \
  alpine \
  tar -xzf /backup/database-data.tar.gz -C /target
```

For database volumes, filesystem-level copies may not provide application-consistent backups while the database is actively writing.

Use database-native backup tools such as `pg_dump` or `pg_basebackup` for PostgreSQL, according to the recovery requirements.

A backup strategy should include:

* Backup frequency.
* Retention periods.
* Off-host storage.
* Encryption.
* Integrity verification.
* Restore testing.
* Recovery point objective (RPO).
* Recovery time objective (RTO).

# 🗁 Volume Management Commands

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect database-data
```

Create a volume:

```bash
docker volume create database-data
```

Remove a volume:

```bash
docker volume rm database-data
```

Remove unused volumes:

```bash
docker volume prune
```

Display Compose application containers:

```bash
docker compose ps
```

Stop and remove containers while retaining volumes:

```bash
docker compose down
```

Remove containers and project-owned named volumes:

```bash
docker compose down -v
```

Remove unused Compose resources, including eligible networks and images:

```bash
docker compose down --rmi local
```

Volume deletion is destructive. Verify that the volume is not required before removing it.

# 🗁 Practical Lab: Persistent Database Storage

Create a PostgreSQL service using a named volume.

**Step 1: Create a project directory**

```bash
mkdir compose-volume-lab
cd compose-volume-lab
```

**Step 2: Create `compose.yaml`**

```yaml
name: compose-volume-lab

services:
  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: local-password
      POSTGRES_DB: appdb
    volumes:
      - database-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

volumes:
  database-data:
```

**Step 3: Start the database**

```bash
docker compose up -d
```

**Step 4: Create a table and insert data**

```bash
docker compose exec database \
  psql -U appuser -d appdb
```

Run:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

INSERT INTO users (name)
VALUES ('Alice'), ('Bob');

SELECT * FROM users;
```

Exit PostgreSQL:

```sql
\q
```

**Step 5: Inspect the volume**

```bash
docker volume ls
```

Inspect the project volume:

```bash
docker volume inspect compose-volume-lab_database-data
```

**Step 6: Remove the container**

```bash
docker compose down
```

**Step 7: Recreate the database container**

```bash
docker compose up -d
```

**Step 8: Verify persistence**

```bash
docker compose exec database \
  psql -U appuser -d appdb \
  -c "SELECT * FROM users;"
```

The inserted records should still exist because the named volume survived container removal.

**Step 9: Remove the application and volume**

```bash
docker compose down -v
```

This removes the project-owned named volume and its stored database data.

# 🗁 Best Practices

* Use named volumes for persistent application data.
* Use bind mounts primarily when direct host filesystem access is required.
* Use read-only mounts for configuration and static content where possible.
* Keep persistent data outside container writable layers.
* Avoid anonymous volumes for important application data.
* Use external volumes when storage lifecycle must be independent of a Compose project.
* Apply appropriate filesystem permissions.
* Avoid sharing writable volumes between services without concurrency control.
* Back up databases using application-aware backup tools.
* Test restore procedures regularly.
* Monitor disk usage and volume growth.
* Avoid deleting volumes without verifying their ownership and purpose.
* Use storage drivers appropriate to the infrastructure.
* Document volume names, mount paths, and backup responsibilities.

# 🗁 Summary

Docker Compose volumes provide persistent and shared storage for containerized applications.

Important concepts include:

* Named volumes.
* Bind mounts.
* Anonymous volumes.
* Temporary filesystem mounts.
* Volume declaration and configuration.
* External volumes.
* Volume drivers and labels.
* Subpaths and mount propagation.
* Permissions and ownership.
* Shared storage.
* Backup and restoration.
* Volume lifecycle management.

Choosing the correct storage type helps make containerized applications reliable, maintainable, and capable of preserving important data across container replacement.
