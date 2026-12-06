# Docker Volume Not Mounted

Docker volume mounting allows containers to access persistent storage, host directories, and shared filesystems.

A volume mounting problem occurs when Docker fails to attach the expected storage to a container or when the container cannot access the mounted content.

Common symptoms include:

* Container directories appear empty.
* Host files are missing inside the container.
* Container changes do not appear on the host.
* Data disappears after container recreation.
* Docker creates an unexpected empty directory.
* A named volume is not attached.
* Bind mount paths are incorrect.
* Docker Compose mounts the wrong directory.
* Mount configuration changes are not reflected in an existing container.
* Applications cannot find configuration or data files.

Common causes include:

* Incorrect source or destination paths.
* Missing host directories.
* Incorrect volume names.
* Invalid mount syntax.
* Read-only mount configuration.
* Docker Compose configuration errors.
* Container recreation problems.
* Mounting over existing image directories.
* Filesystem or platform-specific restrictions.

This document covers how to identify, diagnose, and resolve Docker volume mounting problems.

# 🗁 Understand Docker Storage Types

Docker supports several storage mechanisms.

| Storage type | Description | Typical use |
|---|---|---|
| Bind mount | Maps a specific host path into a container | Development files and host-managed configuration |
| Named volume | Docker-managed persistent storage | Databases and application data |
| Anonymous volume | Docker-created volume without an explicit name | Temporary or image-defined persistent paths |
| tmpfs mount | Stores data in host memory | Temporary sensitive or non-persistent data |

The correct storage type depends on the application's persistence and operational requirements.

# 🗁 Understand Docker Mount Architecture

A Docker mount connects a source location to a destination inside a container.

```mermaid
flowchart TD
    A["Host Filesystem or Docker Volume"] --> B["Docker Mount Configuration"]
    B --> C["Container Mount Namespace"]
    C --> D["Container Destination Path"]
    D --> E["Application Process"]
    E --> F["Read or Write Data"]
```

For a bind mount:

```text
Host:
./data/

Container:
/app/data/
```

For a named volume:

```text
Docker Volume:
app-data

Container:
/app/data/
```

The container accesses the destination path regardless of the storage mechanism used underneath.

# 🗁 Inspect Container Mount Configuration

The first step is to verify whether Docker actually attached the expected mount.

List running containers:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect my-container
```

Display mount information only:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  my-container
```

For readable output with `jq`:

```bash
docker inspect my-container | jq '.[0].Mounts'
```

Important mount fields include:

| Field | Description |
|---|---|
| `Type` | Mount type, such as `bind` or `volume` |
| `Source` | Host path or Docker volume location |
| `Destination` | Container path |
| `Mode` | Mount mode information |
| `RW` | Whether the mount is writable |
| `Propagation` | Mount propagation configuration |

Example:

```json
[
  {
    "Type": "bind",
    "Source": "/home/user/project/data",
    "Destination": "/app/data",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```

This confirms that the host directory is mounted at `/app/data`.

If the expected mount does not appear, investigate the original container creation command or Compose configuration.

# 🗁 Verify the Host Source Path

An incorrect host path is one of the most common causes of missing mounted files.

Check the current directory:

```bash
pwd
```

List files:

```bash
ls -la
```

Verify the source directory:

```bash
ls -ld ./data
```

Use an absolute path when diagnosing bind mount problems:

```bash
docker run -d \
  --name app \
  -v /home/user/project/data:/app/data \
  my-app:latest
```

Absolute paths make it easier to verify exactly which host directory Docker is mounting.

If the source directory does not exist, create it:

```bash
mkdir -p /home/user/project/data
```

Verify its contents:

```bash
ls -la /home/user/project/data
```

Be careful with short `-v` bind mount syntax. Docker may create a missing host directory as a directory, resulting in an apparently successful mount with unexpected or empty contents.

# 🗁 Fix Incorrect Bind Mount Paths

A bind mount uses a host path as its source and a container path as its destination.

Example:

```bash
docker run -d \
  --name app \
  -v "$PWD/data:/app/data" \
  my-app:latest
```

The mapping is:

```text
Host directory:      ./data
Container directory: /app/data
```

A common mistake is reversing the source and destination.

Incorrect:

```bash
docker run -d \
  --name app \
  -v /app/data:/home/user/project/data \
  my-app:latest
```

Correct:

```bash
docker run -d \
  --name app \
  -v /home/user/project/data:/app/data \
  my-app:latest
```

The source is the host location, and the destination is the path inside the container.

Verify the mount:

```bash
docker inspect \
  --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' \
  app
```

# 🗁 Fix Missing Host Directory Problems

Docker's short `-v` syntax can automatically create a missing bind mount source directory.

For example:

```bash
docker run -d \
  --name app \
  -v /home/user/project/missing:/app/data \
  my-app:latest
```

If the host source path is missing, Docker may create it as an empty directory.

The application then sees an empty `/app/data` directory instead of the expected files.

Check:

```bash
ls -ld /home/user/project/missing
```

Create the intended directory and populate it:

```bash
mkdir -p /home/user/project/data
```

Use the correct path:

```bash
docker run -d \
  --name app \
  --mount type=bind,source=/home/user/project/data,target=/app/data \
  my-app:latest
```

The `--mount` syntax is useful because it normally fails when the specified bind source does not exist, rather than silently creating an empty directory.

This makes path errors easier to identify.

# 🗁 Fix Named Volume Not Mounted

A named volume must exist or be created when the container is started.

List available volumes:

```bash
docker volume ls
```

Inspect a specific volume:

```bash
docker volume inspect app-data
```

Create the volume if it does not exist:

```bash
docker volume create app-data
```

Attach it to a container:

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app-data,target=/app/data \
  my-app:latest
```

Verify the mount:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  app
```

Verify volume contents:

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/data \
  alpine \
  ls -la /data
```

Remember that named volumes are managed by Docker and are not automatically stored in the application's current working directory.

# 🗁 Fix Incorrect Volume Name

A container may be attached to a different volume than expected.

List volumes:

```bash
docker volume ls
```

Inspect the intended volume:

```bash
docker volume inspect app-data
```

Inspect the container:

```bash
docker inspect \
  --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{println}}{{end}}' \
  app
```

If the container uses an incorrect volume, update its configuration and recreate it with the correct volume.

Example:

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app-data,target=/app/data \
  my-app:latest
```

A running container's mount configuration cannot generally be changed in place. Recreate the container with the corrected configuration.

Do not remove the old volume until its data and dependencies have been checked.

# 🗁 Fix Docker Compose Volume Mount Problems

Docker Compose uses a `volumes` section to configure storage.

Example bind mount:

```yaml
services:
  app:
    image: my-app:latest
    volumes:
      - ./data:/app/data
```

Example named volume:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

Validate the Compose configuration:

```bash
docker compose config
```

List services:

```bash
docker compose ps
```

Inspect the actual container:

```bash
docker inspect app
```

Display the resolved Compose configuration:

```bash
docker compose config
```

Check:

* Host source path.
* Container destination path.
* Named volume declaration.
* Volume name.
* Read/write mode.
* Service-specific mount configuration.

If the configuration is correct but the existing container still uses an old mount definition, recreate it:

```bash
docker compose up -d --force-recreate app
```

For all services:

```bash
docker compose up -d --force-recreate
```

Recreation does not require deleting named volumes.

# 🗁 Understand Relative Paths in Docker Compose

Relative bind mount paths in Compose are resolved according to the Compose project configuration and file location rules.

For example:

```text
project/
├── compose.yaml
├── data/
│   └── database.db
└── app/
    └── Dockerfile
```

Compose configuration:

```yaml
services:
  app:
    build:
      context: ./app
    volumes:
      - ./data:/app/data
```

The relative source `./data` refers to the project directory containing the Compose file in this example.

Inspect the resolved configuration:

```bash
docker compose config
```

For complex projects using multiple Compose files, verify the merged configuration and resolved paths rather than assuming every relative path is based on the shell's current directory.

# 🗁 Fix Volume Mounting Over Existing Container Files

Mounting a volume over a directory hides the files that were previously visible at that location inside the container.

Example:

```bash
docker run -d \
  --name app \
  -v app-data:/app/config \
  my-app:latest
```

If the image contains:

```text
/app/config/
├── app.conf
└── settings.json
```

The mounted volume becomes visible at `/app/config`.

The image's original directory contents are hidden while the mount is active.

Docker may initialize a newly created empty volume with existing image contents at the mount destination, unless copy-up behavior is disabled or another condition prevents it.

However, a bind mount over the same destination does not automatically merge host and image directory contents.

To investigate:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  app
```

Inspect the mounted directory:

```bash
docker exec app ls -la /app/config
```

Inspect the image without the mount:

```bash
docker run --rm \
  --entrypoint sh \
  my-app:latest \
  -c 'ls -la /app/config'
```

Compare the image directory with the mounted directory.

If required files are missing, populate the host directory or volume with the necessary configuration before mounting it.

# 🗁 Fix Read-Only Volume Mounts

A volume can be mounted in read-only mode.

Example:

```bash
docker run -d \
  --name app \
  -v "$PWD/data:/app/data:ro" \
  my-app:latest
```

The container can read the mounted files but cannot modify them through that mount.

Inspect mount status:

```bash
docker inspect \
  --format '{{range .Mounts}}{{.Destination}} RW={{.RW}}{{println}}{{end}}' \
  app
```

If the application requires write access, recreate the container with a writable mount:

```bash
docker run -d \
  --name app \
  -v "$PWD/data:/app/data:rw" \
  my-app:latest
```

Compose example:

```yaml
services:
  app:
    image: my-app:latest
    volumes:
      - ./data:/app/data:rw
```

A writable mount does not automatically grant filesystem write permissions to the container process. Ownership and permission bits must also permit access.

# 🗁 Fix Container Recreation and Volume Persistence

A container's writable layer is separate from persistent storage.

Files written inside the container without a mounted persistent directory may disappear when the container is removed.

Example:

```bash
docker run -d \
  --name app \
  my-app:latest
```

If the application writes data to `/app/data` without a persistent mount, that data belongs to the container's writable layer.

A better configuration uses a named volume:

```bash
docker volume create app-data
```

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app-data,target=/app/data \
  my-app:latest
```

Remove and recreate the container while retaining the volume:

```bash
docker rm -f app
```

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app-data,target=/app/data \
  my-app:latest
```

The named volume remains available independently of the container lifecycle.

Avoid using `docker compose down -v` when the intention is to preserve named volume data. The `-v` option removes Compose-managed named volumes and attached anonymous volumes.

# 🗁 Fix Anonymous Volume Confusion

An anonymous volume is created without an explicit user-defined volume name.

Example:

```bash
docker run -d \
  --name app \
  -v /app/data \
  my-app:latest
```

Docker creates an anonymous volume for `/app/data`.

List volumes:

```bash
docker volume ls
```

Inspect container mounts:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  app
```

Anonymous volumes can be difficult to identify and manage because their names are generated automatically.

For important application data, prefer named volumes:

```bash
docker run -d \
  --name app \
  --mount type=volume,source=app-data,target=/app/data \
  my-app:latest
```

Explicit names improve backup, inspection, and lifecycle management.

# 🗁 Fix Volume Mount Problems on Windows and macOS

Docker Desktop runs Linux containers inside a virtualized environment.

Bind mounts therefore involve file-sharing mechanisms between the host operating system and the Linux environment.

Common problems include:

* Incorrect host paths.
* File-sharing restrictions.
* Case-sensitivity differences.
* Filesystem performance issues.
* Permission translation.
* Antivirus or security software interference.
* Unavailable host directories.

On Windows, use a valid host path:

```powershell
docker run -d `
  --name app `
  --mount type=bind,source="C:\Users\User\project\data",target=/app/data `
  my-app:latest
```

On macOS:

```bash
docker run -d \
  --name app \
  --mount type=bind,source="$HOME/project/data",target=/app/data \
  my-app:latest
```

Verify:

* The host directory exists.
* Docker Desktop can access the directory.
* The correct path is supplied.
* The container destination is correct.
* Docker Desktop file-sharing configuration permits access.

For Windows containers, filesystem and path behavior differs from Linux containers. Use the appropriate path format for the selected container platform.

# 🗁 Fix Docker Mount Propagation Problems

Mount propagation controls how mount events are shared between host and container mount namespaces.

This matters for specialized workloads involving nested mounts, system management, or containerized storage services.

Common propagation modes include:

| Mode | Description |
|---|---|
| `private` | Mount events are not propagated |
| `rprivate` | Recursive private propagation |
| `shared` | Mount events can propagate in both directions |
| `rshared` | Recursive shared propagation |
| `slave` | Receives propagation from another shared mount |
| `rslave` | Recursive slave propagation |

Example:

```bash
docker run -d \
  --name storage-app \
  --mount type=bind,source=/mnt/storage,target=/mnt/storage,bind-propagation=rshared \
  my-app:latest
```

Inspect mount information on Linux:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Use propagation settings only when the application requires nested mount events to cross namespace boundaries.

Incorrect propagation settings can cause unexpected storage visibility.

# 🗁 Fix tmpfs Mount Problems

A tmpfs mount stores temporary data in memory instead of persistent disk storage.

Example:

```bash
docker run -d \
  --name app \
  --tmpfs /app/cache:rw,size=64m \
  my-app:latest
```

Compose example:

```yaml
services:
  app:
    image: my-app:latest
    tmpfs:
      - /app/cache:size=64m
```

Inspect the container mounts:

```bash
docker inspect \
  --format '{{json .Mounts}}' \
  app
```

Common problems include:

* Incorrect destination path.
* Insufficient configured size.
* Application expects persistent storage.
* Memory pressure.
* Unsupported mount options.

Remember that tmpfs contents are temporary and are not intended to survive container removal or host restart.

# 🗁 Diagnose Mount Failures Using Docker Logs

Inspect container logs:

```bash
docker logs my-container
```

Follow logs:

```bash
docker logs -f my-container
```

Inspect recent Docker daemon messages on Linux:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Inspect container state:

```bash
docker inspect \
  --format '{{.State.Status}} {{.State.Error}}' \
  my-container
```

Look for errors involving:

* Missing source directories.
* Invalid mount configuration.
* Permission denied.
* Filesystem access.
* Volume creation.
* Mount namespace operations.
* Unsupported mount options.

The daemon logs can provide additional information when a container fails before the application starts.

# 🗁 Useful Docker Volume Inspection Commands

| Task | Command |
|---|---|
| List volumes | `docker volume ls` |
| Inspect a volume | `docker volume inspect app-data` |
| Create a volume | `docker volume create app-data` |
| Remove a volume | `docker volume rm app-data` |
| Inspect container mounts | `docker inspect my-container` |
| Show mount source and destination | `docker inspect --format '{{json .Mounts}}' my-container` |
| Inspect host filesystem | `findmnt` |
| Check directory contents | `ls -la ./data` |
| Check numeric ownership | `ls -ln ./data` |
| Inspect Compose configuration | `docker compose config` |
| List Compose services | `docker compose ps` |

# 🗁 Troubleshoot Docker Volume Mounting

```mermaid
flowchart TD
    A["Expected Files Missing in Container"] --> B["Inspect Container Mounts"]
    B --> C{"Expected Mount Exists?"}
    C -->|No| D["Check Docker Run or Compose Configuration"]
    C -->|Yes| E["Inspect Mount Type and Source"]
    E --> F{"Source Path Correct?"}
    F -->|No| G["Correct Host Path or Volume Name"]
    F -->|Yes| H["Inspect Host Source Contents"]
    H --> I{"Expected Files Exist?"}
    I -->|No| J["Create or Populate Source Directory"]
    I -->|Yes| K["Inspect Destination and Mount Mode"]
    K --> L{"Read-Only or Incorrect Destination?"}
    L -->|Yes| M["Correct Mount Configuration"]
    L -->|No| N["Check Permissions and Filesystem"]
    D --> O["Recreate Container"]
    G --> O
    J --> O
    M --> O
    N --> P["Verify Mount Access"]
    O --> P
    P --> Q["Confirm Application Can Access Data"]
```

# 🗁 Common Docker Volume Mount Errors

| Error or symptom | Possible cause |
|---|---|
| Empty directory inside container | Incorrect source path or empty volume |
| Host files missing in container | Wrong bind mount source |
| `invalid mount config` | Incorrect mount syntax or configuration |
| `bind source path does not exist` | Missing host directory |
| Volume not found | Incorrect volume name |
| Application cannot access files | Permission or ownership problem |
| Changes disappear after recreation | Data stored in container writable layer |
| Image configuration files disappear | Mount hides image directory contents |
| Cannot write to mounted directory | Read-only mount or filesystem permissions |
| Docker Compose uses unexpected directory | Relative path or merged configuration issue |
| Mount changes not applied | Existing container was not recreated |
| Mount operation fails | Host filesystem or Docker platform restriction |

# 🗁 Best Practices

* Use named volumes for important persistent application data.
* Use bind mounts when direct host filesystem access is required.
* Prefer `--mount` syntax for explicit mount configuration.
* Use absolute host paths when diagnosing bind mount problems.
* Validate Compose configuration before deployment.
* Inspect actual container mounts instead of relying only on configuration files.
* Recreate containers after changing mount definitions.
* Avoid removing volumes when deleting containers.
* Keep application data separate from container writable layers.
* Document volume names and mount destinations.
* Verify host directory contents before mounting.
* Use read-only mounts for configuration that does not need modification.
* Back up important volumes before maintenance.
* Avoid mounting sensitive host directories unnecessarily.

# 🗁 Verification Checklist

After resolving a Docker volume mounting problem, verify:

* [ ] The expected Docker volume or host directory exists.
* [ ] The correct source path is configured.
* [ ] The correct destination path is configured.
* [ ] The mount appears in `docker inspect`.
* [ ] The expected files are visible inside the container.
* [ ] The mount uses the intended storage type.
* [ ] The mount is writable when required.
* [ ] File ownership and permissions are correct.
* [ ] Docker Compose configuration is valid.
* [ ] The container has been recreated after mount changes.
* [ ] Persistent data survives container recreation.
* [ ] Database storage remains accessible.
* [ ] Application logs contain no mount-related errors.
* [ ] Backup and recovery procedures are documented.

# 🗁 Summary

Docker volume mounting problems usually result from incorrect source paths, destination paths, volume names, Compose configuration, mount modes, or storage lifecycle assumptions.

A reliable troubleshooting process is:

1. Inspect the container's actual mounts.
2. Verify the host source path.
3. Confirm the named volume exists.
4. Check the destination path.
5. Validate the mount configuration.
6. Inspect filesystem contents and permissions.
7. Recreate the container when mount definitions change.
8. Verify persistent data access.

The most important principle is to verify the actual mount configuration and source data rather than assuming that a successful container start means storage is mounted correctly.
