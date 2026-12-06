# Clean a Docker Environment

Docker environments accumulate unused containers, images, networks, build cache, and volumes over time. These resources consume disk space and can make development environments difficult to manage.

Cleaning Docker removes unnecessary resources and helps maintain a predictable development workflow.

However, not all unused resources are disposable. Named volumes may contain databases, uploaded files, or other persistent application data. A reliable cleanup process must distinguish between temporary resources and data that must be preserved.

This guide explains how to inspect Docker resource usage, remove unused resources safely, clean development environments, manage build cache, and automate routine cleanup.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Inspect Docker resource usage.
* Identify unused containers, images, networks, and volumes.
* Remove stopped containers.
* Remove unused images.
* Clean unused networks.
* Manage Docker build cache.
* Remove unused volumes safely.
* Clean a Docker Compose project.
* Perform a comprehensive Docker cleanup.
* Troubleshoot common cleanup problems.
* Establish a safe Docker maintenance routine.

# 🗁 Prerequisites

You should have:

* Docker Engine installed and running.
* Docker CLI available.
* Docker Compose v2 installed.
* Basic knowledge of Docker containers, images, networks, and volumes.

Verify Docker:

```bash
docker --version
docker compose version
```

Check whether the Docker daemon is accessible:

```bash
docker info
```

# 🗁 Understand Docker Resources

Docker manages several resource types:

| Resource | Description |
|---|---|
| Containers | Running or stopped instances of images |
| Images | Read-only templates used to create containers |
| Networks | Virtual networks connecting containers |
| Volumes | Persistent storage managed by Docker |
| Build cache | Intermediate data created during image builds |
| Build contexts | Files supplied to image builds |

A typical development workflow creates and removes these resources repeatedly.

```mermaid
flowchart TD
    A["Docker Environment"] --> B["Containers"]
    A --> C["Images"]
    A --> D["Networks"]
    A --> E["Volumes"]
    A --> F["Build Cache"]

    B --> G["Running Containers"]
    B --> H["Stopped Containers"]

    C --> I["Used Images"]
    C --> J["Unused Images"]

    D --> K["Attached Networks"]
    D --> L["Unused Networks"]

    E --> M["Application Data"]
    E --> N["Unused Volumes"]

    F --> O["Reusable Build Layers"]
    F --> P["Unused Build Cache"]
```

Docker cleanup commands target different resource types. Understanding their scope prevents accidental deletion.

# 🗁 Inspect Docker Disk Usage

Before removing resources, inspect how much disk space Docker uses.

Display a summary:

```bash
docker system df
```

Example output:

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          12        4         3.2GB     1.8GB
Containers      8         2         450MB     300MB
Local Volumes   6         3         1.5GB     700MB
Build Cache     15        0         2.1GB     1.9GB
```

The values are illustrative.

Display detailed disk usage:

```bash
docker system df -v
```

This provides information about individual images, containers, and volumes, including their sizes and reclaimable space.

Inspect running containers:

```bash
docker ps
```

Inspect all containers, including stopped ones:

```bash
docker ps -a
```

List images:

```bash
docker images
```

List networks:

```bash
docker network ls
```

List volumes:

```bash
docker volume ls
```

Inspect build cache:

```bash
docker builder du
```

These commands help identify resources before cleanup.

# 🗁 Remove Stopped Containers

Stopped containers remain on the system after they exit.

List all containers:

```bash
docker ps -a
```

Remove a specific stopped container:

```bash
docker rm container_name
```

Remove multiple stopped containers:

```bash
docker rm container_one container_two
```

Remove all stopped containers:

```bash
docker container prune
```

Docker asks for confirmation before removing the containers.

Skip confirmation:

```bash
docker container prune -f
```

The `-f` option suppresses the confirmation prompt.

Remove all containers, including running containers:

```bash
docker rm -f $(docker ps -aq)
```

This is a disruptive operation. It forcibly removes running containers as well as stopped ones. Use it only when intentionally resetting the entire container environment.

Container removal does not automatically remove named volumes unless volume removal is explicitly requested.

# 🗁 Remove Unused Docker Images

Images can consume substantial disk space, especially when several versions of an application are built.

List images:

```bash
docker images
```

Remove a specific image:

```bash
docker rmi image_name:tag
```

Remove an image using its ID:

```bash
docker rmi image_id
```

Remove dangling images:

```bash
docker image prune
```

Dangling images are generally untagged images that are not referenced by containers.

Remove all images not referenced by existing containers:

```bash
docker image prune -a
```

Skip confirmation:

```bash
docker image prune -a -f
```

The `-a` option has a broader scope than the default prune operation. It can remove images that are not currently associated with containers even when those images are useful for future development.

To remove a particular image forcibly:

```bash
docker rmi -f image_name:tag
```

Avoid using force removal without understanding which containers or workflows depend on the image.

# 🗁 Remove Unused Docker Networks

Docker networks allow containers to communicate.

List networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect network_name
```

Remove a specific network:

```bash
docker network rm network_name
```

Remove all unused networks:

```bash
docker network prune
```

Skip confirmation:

```bash
docker network prune -f
```

Docker does not remove networks that are still used by containers.

Removing an unused network does not delete application data, but it may affect workflows that expect a manually created network to remain available.

# 🗁 Manage Docker Volumes

Volumes store persistent data independently of container lifecycles.

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect volume_name
```

Display volume details:

```bash
docker inspect volume_name
```

Remove a specific volume:

```bash
docker volume rm volume_name
```

Remove unused volumes:

```bash
docker volume prune
```

By default, Docker removes unused anonymous local volumes. To include unused named volumes, use:

```bash
docker volume prune -a
```

Skip confirmation:

```bash
docker volume prune -a -f
```

A volume is considered unused when no container references it. An unused volume may still contain important data.

For example, a stopped database container may have been removed while its named volume remains. That volume can still contain the database files required for recovery.

Before deleting volumes:

1. Identify the application that created each volume.
2. Inspect the volume and its associated project.
3. Determine whether the data is required.
4. Create a backup if the data must be preserved.
5. Remove only confirmed disposable volumes.

Never assume that an unused volume contains no valuable information.

# 🗁 Clean Docker Build Cache

Docker stores intermediate build data to speed up future image builds.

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
docker builder prune -a
```

Remove cache without confirmation:

```bash
docker builder prune -a -f
```

Build cache can also be managed using filters.

For example, remove cache entries older than 168 hours:

```bash
docker builder prune --filter "until=168h"
```

Build cache removal does not delete existing images or containers.

However, future builds may take longer because Docker must recreate removed intermediate layers.

# 🗁 Clean Docker Compose Projects

Docker Compose manages related containers, networks, and volumes as a project.

Move into the project directory:

```bash
cd /path/to/project
```

Inspect the project:

```bash
docker compose ps -a
```

Stop project services:

```bash
docker compose stop
```

Remove project containers and networks:

```bash
docker compose down
```

This removes containers and Compose-managed networks but preserves named volumes by default.

Remove containers, networks, and anonymous volumes:

```bash
docker compose down -v
```

The `-v` option also removes named volumes declared in the Compose project configuration.

Remove project containers and locally built images:

```bash
docker compose down --rmi local
```

Remove project containers, networks, volumes, and locally built images:

```bash
docker compose down --volumes --rmi local
```

The final command is destructive to project-managed persistent data.

Use it only when intentionally resetting the project and its stored data.

# 🗁 Clean Resources Across the Docker Host

Docker provides a system-wide cleanup command:

```bash
docker system prune
```

It removes:

* Stopped containers.
* Unused networks.
* Dangling images.
* Unused build cache.

It does not normally remove named volumes.

Remove all unused images as well:

```bash
docker system prune -a
```

Remove unused anonymous volumes too:

```bash
docker system prune --volumes
```

Combine the options:

```bash
docker system prune -a --volumes
```

Skip confirmation:

```bash
docker system prune -a --volumes -f
```

The combined command can remove substantial resources, including data stored in unused anonymous volumes.

It does not mean every Docker resource is deleted. Resources still referenced by containers or otherwise in use are retained.

# 🗁 Understand Cleanup Command Scope

The following table summarizes common cleanup operations.

| Command | Removes | Important Consideration |
|---|---|---|
| `docker container prune` | Stopped containers | Running containers remain |
| `docker image prune` | Dangling images | Tagged images generally remain |
| `docker image prune -a` | Images not used by containers | May remove useful cached images |
| `docker network prune` | Unused networks | Networks in use remain |
| `docker volume prune` | Unused anonymous volumes | Data may be lost |
| `docker volume prune -a` | Unused volumes, including named volumes | High data-loss potential |
| `docker builder prune` | Unused build cache | Future builds may be slower |
| `docker system prune` | Several unused resource types | Named volumes are not normally removed |
| `docker system prune -a` | Broader unused resource set | Removes more cached images |
| `docker system prune -a --volumes` | Broad unused resource set, including unused volumes | Review persistent data first |

# 🗁 Clean a Development Environment Safely

A practical development cleanup should begin with inspection rather than immediate deletion.

Use the following workflow:

```mermaid
flowchart TD
    A["Start Cleanup"] --> B["Inspect Docker Disk Usage"]
    B --> C["List Containers, Images, Networks, Volumes"]
    C --> D["Identify Unused Resources"]
    D --> E{"Does the Resource Contain Required Data?"}
    E -->|"Yes"| F["Back Up or Preserve Resource"]
    E -->|"No"| G["Select Appropriate Cleanup Command"]
    F --> H["Continue Reviewing Resources"]
    G --> I["Remove Confirmed Disposable Resources"]
    I --> J["Inspect Docker Disk Usage Again"]
    H --> J
    J --> K["Verify Development Environment"]
```

A cautious cleanup sequence:

```bash
docker system df -v
docker ps -a
docker images
docker network ls
docker volume ls
docker builder du
```

Remove stopped containers:

```bash
docker container prune
```

Remove dangling images:

```bash
docker image prune
```

Remove unused networks:

```bash
docker network prune
```

Clean old build cache:

```bash
docker builder prune --filter "until=168h"
```

Inspect disk usage again:

```bash
docker system df
```

This sequence avoids automatically deleting all unused named volumes.

# 🗁 Create a Docker Cleanup Script

A cleanup script can standardize routine maintenance.

Create `docker-cleanup.sh`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "===================================="
echo "Docker Environment Cleanup"
echo "===================================="

echo
echo "Current Docker disk usage:"
docker system df

echo
echo "Removing stopped containers..."
docker container prune -f

echo
echo "Removing dangling images..."
docker image prune -f

echo
echo "Removing unused networks..."
docker network prune -f

echo
echo "Removing build cache older than 7 days..."
docker builder prune \
  --filter "until=168h" \
  -f

echo
echo "Cleanup completed."

echo
echo "Docker disk usage after cleanup:"
docker system df

echo
echo "Remaining containers:"
docker ps -a

echo
echo "Remaining volumes:"
docker volume ls
```

Make the script executable:

```bash
chmod +x docker-cleanup.sh
```

Run it:

```bash
./docker-cleanup.sh
```

This script deliberately does not remove named volumes or all unused images.

That makes it more appropriate for routine development maintenance where persistent application data and reusable images should be retained.

# 🗁 Create an Interactive Cleanup Script

For more control, create a script that asks before performing different cleanup operations.

Create `docker-cleanup-interactive.sh`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

confirm() {
    local message="$1"
    local answer

    read -r -p "$message [y/N]: " answer

    [[ "$answer" =~ ^[Yy]$ ]]
}

echo "Docker Cleanup Utility"
echo "======================"

echo
docker system df

if confirm "Remove stopped containers?"; then
    docker container prune
fi

if confirm "Remove dangling images?"; then
    docker image prune
fi

if confirm "Remove unused networks?"; then
    docker network prune
fi

if confirm "Remove unused build cache?"; then
    docker builder prune
fi

if confirm "Remove unused images, including tagged images?"; then
    docker image prune -a
fi

if confirm "Remove unused volumes? This can delete persistent data."; then
    docker volume prune -a
fi

echo
echo "Cleanup finished."
docker system df
```

Make it executable:

```bash
chmod +x docker-cleanup-interactive.sh
```

Run:

```bash
./docker-cleanup-interactive.sh
```

The interactive script gives the operator an opportunity to review each destructive operation.

The volume cleanup option includes unused named volumes and should be selected only after reviewing their contents and backup requirements.

# 🗁 Clean Docker Desktop Environments

Docker Desktop provides a graphical interface for managing containers, images, volumes, and other resources.

Typical cleanup workflow:

1. Open Docker Desktop.
2. Navigate to the Containers section.
3. Review stopped and unnecessary containers.
4. Navigate to Images.
5. Remove unused images.
6. Navigate to Volumes.
7. Inspect volumes before removing them.
8. Review available disk usage and build cache management options.

The exact interface and cleanup controls vary between Docker Desktop versions.

The Docker CLI remains useful for repeatable cleanup procedures and automation.

# 🗁 Troubleshoot Common Cleanup Problems

**1. Cannot remove a running container**

Example error:

```text
Error response from daemon:
cannot remove container: container is running
```

Stop the container first:

```bash
docker stop container_name
```

Then remove it:

```bash
docker rm container_name
```

Alternatively, use:

```bash
docker rm -f container_name
```

The force option stops and removes the container.

**2. Cannot remove an image because a container uses it**

Example error:

```text
conflict: unable to delete image
image is being used by a container
```

Identify containers using the image:

```bash
docker ps -a
```

Stop and remove the relevant containers if they are no longer required.

Then remove the image:

```bash
docker rmi image_name:tag
```

**3. Cannot remove a network**

A network cannot normally be removed while containers remain connected to it.

Inspect the network:

```bash
docker network inspect network_name
```

Disconnect an unnecessary container:

```bash
docker network disconnect network_name container_name
```

Remove the network:

```bash
docker network rm network_name
```

**4. Cannot remove a volume**

A volume may still be referenced by a container, including a stopped container.

Inspect containers:

```bash
docker ps -a
```

Inspect the volume:

```bash
docker volume inspect volume_name
```

Remove the containers that reference it only if they are no longer needed.

Then remove the volume:

```bash
docker volume rm volume_name
```

**5. Docker disk usage remains high after cleanup**

Inspect detailed disk usage:

```bash
docker system df -v
```

Inspect build cache:

```bash
docker builder du
```

Check the Docker data directory and storage configuration for the installed platform.

On Linux, Docker Engine commonly stores its managed data under:

```text
/var/lib/docker
```

The actual location can differ depending on Docker configuration and storage drivers.

**6. Cleanup removes useful images**

Rebuild or pull the required image:

```bash
docker compose pull
docker compose build
```

For a single image:

```bash
docker pull nginx:alpine
```

Use explicit image tags in project configuration to make the intended version clear.

**7. Development environment no longer contains database data**

Check whether a cleanup command removed a named or anonymous volume.

List remaining volumes:

```bash
docker volume ls
```

If the volume was deleted, restore data from an available backup.

Docker volume removal is not reversible through Docker itself.

**8. Docker daemon permission errors**

Example:

```text
permission denied while trying to connect to the Docker daemon socket
```

Check daemon status on Linux:

```bash
sudo systemctl status docker
```

Use the appropriate Docker access permissions for the system.

Do not change socket permissions broadly as a shortcut.

# 🗁 Automate Periodic Cleanup

Routine cleanup can be scheduled with cron on Linux.

Open the current user's crontab:

```bash
crontab -e
```

Run the conservative cleanup script every Sunday at 02:00:

```cron
0 2 * * 0 /path/to/docker-cleanup.sh >> /path/to/docker-cleanup.log 2>&1
```

Use an absolute script path and ensure the scheduled user has permission to access Docker.

For production or shared development hosts, coordinate cleanup schedules with active users and workloads.

Avoid scheduling broad commands such as:

```bash
docker system prune -a --volumes -f
```

without a reviewed retention policy. Such a command can remove resources that other users or projects expect to retain.

# 🗁 Docker Cleanup Best Practices

* Inspect resource usage before cleanup.
* Remove stopped containers regularly.
* Remove dangling images when they are no longer useful.
* Review tagged images before removing them.
* Remove unused networks when appropriate.
* Preserve volumes containing application data.
* Back up databases before destructive cleanup.
* Use build-cache retention policies.
* Prefer project-specific cleanup when working with Compose.
* Avoid force-removing resources without understanding dependencies.
* Do not run broad cleanup commands automatically on shared hosts.
* Use explicit image tags rather than relying on ambiguous tags.
* Keep cleanup scripts under version control.
* Log automated cleanup operations.
* Verify the development environment after cleanup.
* Apply different cleanup policies to development and production hosts.

# 🗁 Docker Cleanup Command Reference

| Task | Command |
|---|---|
| Inspect disk usage | `docker system df` |
| Detailed disk usage | `docker system df -v` |
| List all containers | `docker ps -a` |
| Remove stopped containers | `docker container prune` |
| List images | `docker images` |
| Remove dangling images | `docker image prune` |
| Remove all unused images | `docker image prune -a` |
| List networks | `docker network ls` |
| Remove unused networks | `docker network prune` |
| List volumes | `docker volume ls` |
| Remove unused anonymous volumes | `docker volume prune` |
| Remove all unused volumes | `docker volume prune -a` |
| Inspect build cache | `docker builder du` |
| Remove unused build cache | `docker builder prune` |
| Remove all unused build cache | `docker builder prune -a` |
| General cleanup | `docker system prune` |
| Broader system cleanup | `docker system prune -a` |
| Cleanup including unused volumes | `docker system prune -a --volumes` |
| Remove Compose resources | `docker compose down` |
| Remove Compose resources and volumes | `docker compose down -v` |

# 🗁 Complete Docker Cleanup Workflow

```mermaid
flowchart TD
    A["Begin Docker Maintenance"] --> B["Inspect Docker Disk Usage"]
    B --> C["Review Containers"]
    C --> D["Review Images"]
    D --> E["Review Networks"]
    E --> F["Review Volumes"]
    F --> G["Review Build Cache"]

    G --> H["Remove Unnecessary Containers"]
    H --> I["Remove Unused Images"]
    I --> J["Remove Unused Networks"]
    J --> K["Clean Old Build Cache"]

    K --> L{"Are Volumes Safe to Delete?"}
    L -->|"No"| M["Preserve Volumes"]
    L -->|"Yes"| N["Back Up Required Data and Remove Selected Volumes"]

    M --> O["Inspect Remaining Resources"]
    N --> O
    O --> P["Verify Disk Usage"]
    P --> Q["Verify Application Environment"]
    Q --> R["Complete"]
```

# 🗁 Summary

Docker cleanup helps control disk usage and keeps development environments manageable.

The Docker CLI provides dedicated commands for removing stopped containers, unused images, unused networks, volumes, and build cache. The `docker system prune` command combines several cleanup operations, while Docker Compose provides project-specific cleanup.

The most important distinction is between disposable resources and persistent data. Containers and images can often be recreated, but database files and application uploads may be irreplaceable.

A safe cleanup workflow begins with inspection, removes only confirmed unnecessary resources, preserves required volumes, and verifies the environment afterward.
