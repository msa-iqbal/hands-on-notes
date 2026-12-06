# Docker Storage Management

Docker storage management involves monitoring, organizing, optimizing, and maintaining the storage resources used by Docker containers, images, volumes, and the Docker engine.

Every Docker environment consumes disk space through:

* Container writable layers.
* Docker images and image layers.
* Named and anonymous volumes.
* Build cache.
* Container logs.
* Temporary files.
* Downloaded image layers.
* Container metadata.

Without proper storage management, Docker can gradually consume available disk space, causing application failures, deployment problems, and host system instability.

# 🗁 Understanding Docker Storage Components

Docker uses several storage components to manage application data.

```mermaid
flowchart TD
    A[Docker Storage] --> B[Images]
    A --> C[Containers]
    A --> D[Volumes]
    A --> E[Build Cache]
    A --> F[Container Logs]
    B --> G[Read-Only Image Layers]
    C --> H[Writable Container Layer]
    D --> I[Persistent Application Data]
```

| Component | Purpose |
|---|---|
| Images | Store application files and dependencies |
| Containers | Store runtime changes in writable layers |
| Volumes | Store persistent application data |
| Build cache | Reuse intermediate image build results |
| Container logs | Store application and runtime output |

Understanding these components helps identify which resources consume disk space and how they should be managed.

# 🗁 Docker Storage Driver

Docker uses a storage driver to manage image layers and container writable layers.

On Linux, common storage drivers include:

* `overlay2` — historically the common Linux storage driver.
* `btrfs` — uses Btrfs filesystem capabilities.
* `zfs` — uses ZFS storage features.
* `devicemapper` — an older storage driver.
* `vfs` — copies complete directory trees and is mainly useful for testing.

The `overlay2` driver has historically been widely used, while newer Docker Engine configurations may use the containerd image store instead.

Inspect Docker information:

```bash
docker info
```

Display storage-related information:

```bash
docker info | grep -i -E 'storage|driver|filesystem'
```

The output depends on the Docker Engine version and storage configuration.

# 🗁 Docker Root Directory

Docker stores its managed data under a root directory.

On many traditional Linux installations, the default location is:

```text
/var/lib/docker/
```

The directory may contain:

```text
/var/lib/docker/
├── buildkit/
├── containers/
├── image/
├── network/
├── overlay2/
├── plugins/
└── volumes/
```

The exact structure depends on the Docker Engine storage backend and version.

Inspect the configured Docker root directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

Example output:

```text
/var/lib/docker
```

Do not manually modify Docker's internal storage directories while Docker is running. Use Docker commands and supported storage-management procedures.

# 🗁 Monitoring Docker Disk Usage

Docker provides a built-in command for inspecting disk usage:

```bash
docker system df
```

Example output:

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          12        5         4.2GB     1.8GB
Containers      8         3         850MB     420MB
Local Volumes   6         4         2.1GB     600MB
Build Cache     15        0         1.3GB     1.3GB
```

The values are illustrative.

Important columns:

| Column | Description |
|---|---|
| `TYPE` | Resource category |
| `TOTAL` | Number of resources |
| `ACTIVE` | Number currently in use |
| `SIZE` | Storage consumed |
| `RECLAIMABLE` | Estimated storage that may be reclaimed |

For more detailed information:

```bash
docker system df -v
```

This displays additional details about images, containers, and local volumes.

# 🗁 Monitoring Host Disk Usage

Docker storage ultimately consumes host storage capacity.

Check filesystem usage:

```bash
df -h
```

Check directory sizes:

```bash
sudo du -sh /var/lib/docker
```

Display individual Docker storage directories:

```bash
sudo du -h --max-depth=1 /var/lib/docker
```

Check inode usage:

```bash
df -i
```

Disk space and inode availability are different resources. A filesystem can run out of inodes even when it still has free disk capacity.

# 🗁 Inspecting Container Storage

Containers have a writable layer where runtime changes are stored.

List containers:

```bash
docker ps -a
```

Inspect a container's storage information:

```bash
docker inspect container-name
```

Display the writable-layer size:

```bash
docker ps -s
```

Example output:

```text
CONTAINER ID   IMAGE       SIZE
a1b2c3d4e5f6   nginx       12.4kB (virtual 192MB)
```

The writable size represents changes stored in the container layer.

The virtual size includes the container's writable layer and the underlying image layers.

# 🗁 Understanding Container Writable Layers

A container created from an image receives a writable layer above the image's read-only layers.

```mermaid
flowchart TD
    A[Container] --> B[Writable Layer]
    B --> C[Read-Only Image Layer]
    C --> D[Base Image Layer]
    D --> E[Host Storage]
```

Changes made inside the container are stored in its writable layer unless they are written to a mounted volume or bind mount.

Example:

```bash
docker run -d \
  --name storage-demo \
  nginx:latest
```

Create a file:

```bash
docker exec storage-demo \
  sh -c "echo 'Container data' > /tmp/example.txt"
```

Inspect its size:

```bash
docker ps -s
```

Remove the container:

```bash
docker rm -f storage-demo
```

The writable-layer changes are removed with the container.

Important application data should therefore be stored in volumes or bind mounts.

# 🗁 Monitoring Image Storage

Docker images consist of reusable layers.

List images:

```bash
docker images
```

Display detailed image information:

```bash
docker image ls
```

Inspect a specific image:

```bash
docker image inspect nginx:latest
```

Show image history:

```bash
docker history nginx:latest
```

Remove an unused image:

```bash
docker image rm nginx:latest
```

An image cannot normally be removed while it is referenced by an existing container.

# 🗁 Managing Container Logs

Container logs can consume significant disk space, especially when applications continuously produce output.

Inspect a container's logging configuration:

```bash
docker inspect \
  --format '{{json .HostConfig.LogConfig}}' \
  container-name
```

Read container logs:

```bash
docker logs container-name
```

Follow logs continuously:

```bash
docker logs -f container-name
```

Show the latest 100 lines:

```bash
docker logs --tail 100 container-name
```

Display timestamps:

```bash
docker logs --timestamps container-name
```

# 🗁 Configuring Log Rotation

Docker's default `json-file` logging driver does not rotate logs by default unless rotation options are configured.

Configure rotation for a container:

```bash
docker run -d \
  --name web-app \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx:latest
```

Configuration:

| Option | Description |
|---|---|
| `max-size` | Maximum size of an individual log file |
| `max-file` | Maximum number of rotated log files |

Configure default logging options in the Docker daemon configuration file.

Example `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Restart Docker to apply daemon-level configuration:

```bash
sudo systemctl restart docker
```

New containers use the configured defaults. Existing containers must be recreated to use changed logging defaults.

# 🗁 Managing Docker Volumes

Volumes store persistent application data and require separate management from container writable layers.

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect app-data
```

Check volume-related disk usage:

```bash
docker system df -v
```

Remove an unused volume:

```bash
docker volume rm app-data
```

Remove unused volumes:

```bash
docker volume prune
```

Remove unused named and anonymous volumes:

```bash
docker volume prune --all
```

Volume removal is destructive. Verify that the data is no longer needed and that backups are available before deleting important volumes.

# 🗁 Managing Build Cache

Docker builds create intermediate layers and cache entries that accelerate future builds.

Inspect build cache usage:

```bash
docker builder du
```

Remove unused build cache:

```bash
docker builder prune
```

Remove all unused build cache:

```bash
docker builder prune --all
```

Remove cache without confirmation:

```bash
docker builder prune -f
```

Build cache is generally safe to remove because Docker can rebuild the necessary layers. However, subsequent builds may take longer.

# 🗁 Cleaning Up Unused Docker Resources

Docker provides several cleanup commands.

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove all images not used by existing containers:

```bash
docker image prune -a
```

Remove unused networks:

```bash
docker network prune
```

Remove unused volumes:

```bash
docker volume prune
```

Remove multiple categories of unused resources:

```bash
docker system prune
```

Remove unused resources, including unused images:

```bash
docker system prune -a
```

Include unused volumes:

```bash
docker system prune -a --volumes
```

The last command can delete persistent data stored in unused volumes.

Always inspect resources before executing broad cleanup commands.

# 🗁 Understanding Docker Prune Commands

| Command | What It Removes |
|---|---|
| `docker container prune` | Stopped containers |
| `docker image prune` | Dangling images by default |
| `docker image prune -a` | Images not used by containers |
| `docker volume prune` | Unused anonymous volumes by default |
| `docker volume prune -a` | Unused named and anonymous volumes |
| `docker network prune` | Unused networks |
| `docker builder prune` | Unused build cache |
| `docker system prune` | Multiple categories of unused resources |

A resource being unused does not necessarily mean its data is unimportant.

# 🗁 Using Filters During Cleanup

Docker supports filters for selective cleanup.

Remove stopped containers older than 24 hours:

```bash
docker container prune \
  --filter "until=24h"
```

Remove unused images older than 7 days:

```bash
docker image prune -a \
  --filter "until=168h"
```

Remove unused networks with a specific label:

```bash
docker network prune \
  --filter "label=environment=development"
```

Filter syntax and supported fields depend on the resource type and Docker version.

# 🗁 Moving Docker Storage to Another Disk

Docker's data directory can be moved to a different filesystem when the default disk does not provide sufficient capacity.

First, inspect the current Docker root directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

A common migration approach on Linux is:

1. Stop Docker.
2. Copy Docker's data directory while preserving ownership and metadata.
3. Configure the new Docker data root.
4. Start Docker.
5. Verify images, containers, and volumes.
6. Remove the old data only after successful verification.

Stop Docker:

```bash
sudo systemctl stop docker
```

Copy the existing data:

```bash
sudo rsync -aHAX --numeric-ids \
  /var/lib/docker/ \
  /mnt/docker-data/
```

Create or edit:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "data-root": "/mnt/docker-data"
}
```

Start Docker:

```bash
sudo systemctl start docker
```

Verify the new location:

```bash
docker info --format '{{.DockerRootDir}}'
```

Expected output:

```text
/mnt/docker-data
```

Important considerations:

* Ensure the destination filesystem is mounted before Docker starts.
* Preserve ownership, permissions, extended attributes, and hard links.
* Do not allow two Docker daemons to use the same data directory.
* Account for custom storage drivers and the containerd image store.
* Do not delete the original directory until the migration has been verified.
* Follow the migration procedure appropriate for the installed Docker Engine version.

# 🗁 Docker Storage Capacity Planning

Production environments should monitor storage capacity before it becomes critical.

Important factors include:

* Image growth.
* Container log volume.
* Database growth.
* User-uploaded files.
* Build cache accumulation.
* Backup retention.
* Application-generated temporary files.

A basic storage capacity calculation is:

```text
Required Storage =
    Image Storage
  + Container Storage
  + Volume Storage
  + Log Storage
  + Build Cache
  + Backup Storage
  + Growth Allowance
```

For example:

| Storage Category | Estimated Usage |
|---|---:|
| Images | 20 GB |
| Container writable layers | 5 GB |
| Volumes | 100 GB |
| Logs | 10 GB |
| Build cache | 15 GB |
| Backups | 50 GB |
| Growth allowance | 30 GB |
| **Total** | **230 GB** |

Capacity planning should include sufficient free space for temporary operations, application growth, and recovery procedures.

# 🗁 Docker Storage Troubleshooting

**Problem: No space left on device**

Check disk usage:

```bash
df -h
```

Inspect Docker usage:

```bash
docker system df -v
```

Inspect large directories:

```bash
sudo du -h --max-depth=1 /var/lib/docker
```

Clean up verified unused resources:

```bash
docker system prune
```

**Problem: Container writable layer is growing**

Inspect container sizes:

```bash
docker ps -s
```

Identify applications writing excessive data inside containers.

Move persistent application data to appropriate volumes.

**Problem: Docker logs consume too much disk space**

Inspect logging configuration:

```bash
docker inspect \
  --format '{{json .HostConfig.LogConfig}}' \
  container-name
```

Configure log rotation and recreate containers when necessary.

**Problem: Volume storage is growing unexpectedly**

List volumes:

```bash
docker volume ls
```

Inspect individual volumes:

```bash
docker volume inspect volume-name
```

Use disk-usage tools to investigate the underlying storage.

**Problem: Docker cannot start after moving its data directory**

Check daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Verify:

* Destination filesystem availability.
* Directory permissions.
* `data-root` configuration syntax.
* Storage driver compatibility.
* Ownership and metadata preservation.

# 🗁 Storage Management Best Practices

* Monitor Docker disk usage regularly.
* Keep persistent application data in volumes or bind mounts.
* Configure container log rotation.
* Remove unused images and containers periodically.
* Manage build cache according to build frequency.
* Implement volume backup and recovery procedures.
* Monitor filesystem and inode utilization.
* Plan storage capacity for production workloads.
* Avoid manually modifying Docker's internal storage directories.
* Use appropriate storage drivers for the host environment.
* Keep Docker data directories on reliable storage.
* Verify backups before performing destructive cleanup.
* Separate application data, backups, and Docker runtime storage when appropriate.
* Monitor disk growth with alerts before reaching critical capacity.

# 🗁 Practical Example: Docker Storage Audit

The following sequence provides a basic storage audit.

Check Docker storage usage:

```bash
docker system df
```

Inspect detailed resource usage:

```bash
docker system df -v
```

List all containers and their writable-layer sizes:

```bash
docker ps -as
```

List images:

```bash
docker image ls
```

List volumes:

```bash
docker volume ls
```

Inspect build cache:

```bash
docker builder du
```

Check host filesystem capacity:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Inspect Docker's root directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

After identifying unused resources, perform selective cleanup.

Finally, run the disk-usage commands again to compare the results.

# 🗁 Summary

Docker storage management ensures that containers, images, volumes, logs, and build cache use host storage efficiently.

Key concepts:

* Docker uses storage drivers or its configured image-storage backend to manage container and image data.
* Container writable layers store runtime changes.
* Volumes and bind mounts provide storage outside container writable layers.
* `docker system df` reports Docker resource usage.
* Log rotation prevents uncontrolled log growth.
* Prune commands remove selected unused resources.
* Docker's data root can be moved through supported configuration procedures.
* Capacity planning helps prevent disk exhaustion.
* Regular monitoring and backups improve storage reliability.

Effective storage management is essential for maintaining reliable Docker environments, especially in production systems.
