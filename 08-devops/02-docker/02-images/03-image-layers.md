# Docker Image Layers

Docker images are built using a layered filesystem architecture. Each filesystem layer represents a set of changes made during image construction.

Image layers make Docker efficient by allowing multiple images to share common filesystem data.

Understanding image layers is essential for optimizing Docker builds, reducing storage consumption, improving build-cache performance, and troubleshooting image-size problems.

This chapter covers image-layer fundamentals, read-only layers, writable container layers, copy-on-write behavior, layer sharing, storage drivers, image history, and practical optimization techniques.

# 🗁 What Are Docker Image Layers?

A Docker image consists of multiple filesystem layers stacked on top of one another.

Each layer contains filesystem changes introduced during image construction.

For example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y curl

COPY app.sh /usr/local/bin/app.sh

CMD ["bash", "/usr/local/bin/app.sh"]
```

Conceptually, the resulting image contains:

* Ubuntu base filesystem.
* Package metadata changes.
* Installed curl files.
* Application script.
* Image configuration metadata.

```mermaid
flowchart BT
    A["Ubuntu Base Layer"] --> B["Package Metadata Layer"]
    B --> C["Curl Installation Layer"]
    C --> D["Application Files Layer"]
    D --> E["Final Image"]
```

The filesystem layers are read-only once created. Image configuration, such as the default command and environment variables, is stored as image metadata rather than necessarily being a separate filesystem layer.

# 🗁 How Docker Layers Work

Docker uses a layered filesystem to combine multiple filesystem changes into one usable filesystem view.

When Docker creates an image:

1. It obtains the base image layers.
2. It processes Dockerfile instructions.
3. Filesystem-changing instructions produce new layers.
4. Image configuration is recorded.
5. The resulting image references the required layers.

The final image presents the combined filesystem as a single directory structure.

### 🖆 Layer Composition

Consider this simplified image:

```text
my-app:1.0
│
├── Layer 4: Application source files
├── Layer 3: Installed dependencies
├── Layer 2: Runtime configuration files
└── Layer 1: Base operating-system filesystem
```

Docker combines these layers into the final image filesystem.

Applications do not need to know which file belongs to which underlying layer.

### 🖆 Image Manifest and Layer References

A container image contains more than filesystem data.

Its distribution metadata includes:

* Image manifest.
* Image configuration.
* Filesystem layer descriptors.
* Content digests.
* Platform information.

The image manifest references the configuration and filesystem layers required to reconstruct the image.

For multi-platform images, an image index can reference separate platform-specific manifests.

# 🗁 Read-Only Image Layers

Docker image layers are immutable.

Once a layer has been created, Docker does not modify its contents when another container uses the image.

For example:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
```

The resulting image contains the base NGINX layers and an additional layer containing `index.html`.

When Docker creates a container, these image layers remain read-only.

### 🖆 Benefits of Read-Only Layers

* Multiple containers can reuse the same image layers.
* Containers cannot directly modify the original image.
* Image content remains consistent across container instances.
* Storage duplication is reduced.
* Image distribution becomes more efficient.

# 🗁 Container Writable Layer

When Docker creates a container, it adds a writable layer above the read-only image layers.

The writable layer stores changes made by that particular container.

```mermaid
flowchart BT
    A["Base Image Layer"] --> B["Dependency Layer"]
    B --> C["Application Layer"]
    C --> D["Container Writable Layer"]
    D --> E["Container Filesystem View"]
```

Each container receives its own writable layer.

### 🖆 Example

Start an NGINX container:

```bash
docker run -d --name web-server nginx:alpine
```

Create a file inside the container:

```bash
docker exec web-server sh -c "echo 'Docker Layer Demo' > /tmp/demo.txt"
```

Read the file:

```bash
docker exec web-server cat /tmp/demo.txt
```

The file exists in the container's writable layer.

Remove the container:

```bash
docker rm -f web-server
```

The writable layer is removed with the container.

The original NGINX image remains unchanged.

### 🖆 Important Characteristics

| Property | Image Layers | Container Writable Layer |
|---|---|---|
| Access | Read-only | Read-write |
| Shared between containers | Yes, when layers are identical | No, each container has its own |
| Lifetime | Until image data is removed or reclaimed | Container lifecycle |
| Stores | Image filesystem content | Container-specific filesystem changes |
| Persistence | Retained with the image | Removed when the container is removed |

For persistent application data, use Docker volumes or bind mounts instead of relying on the writable layer.

# 🗁 Copy-on-Write Mechanism

Docker commonly uses copy-on-write behavior in layered storage implementations.

Copy-on-write allows containers to share image data without immediately duplicating all files.

When a container modifies an existing file from a read-only image layer, the storage driver can copy the file into the writable layer before modifying it.

The original image file remains unchanged.

### 🖆 Copy-on-Write Workflow

```mermaid
flowchart TD
    A["Read-Only Image File"] --> B{"Container modifies file?"}
    B -->|No| C["Read from Image Layer"]
    B -->|Yes| D["Copy file to Writable Layer"]
    D --> E["Modify Writable Copy"]
    E --> F["Container Reads Modified File"]
    C --> G["Original Image Remains Unchanged"]
    F --> G
```

### 🖆 Example

Suppose an image contains:

```text
/app/config.json
```

A container modifies the file:

```bash
docker exec my-container sh -c \
  "echo '{\"mode\":\"development\"}' > /app/config.json"
```

Depending on the storage implementation, Docker copies the original file into the writable layer before applying the modification.

Other containers created from the same image continue to see the original file.

### 🖆 Copy-on-Write Advantages

* Reduces initial storage duplication.
* Allows multiple containers to share image data.
* Preserves image immutability.
* Makes container creation more efficient.

### 🖆 Copy-on-Write Limitations

* Modifying large files can require additional storage.
* Heavy filesystem writes can affect performance.
* Container writable layers are not suitable for important persistent data.
* Storage behavior depends on the underlying storage driver.

# 🗁 Shared Image Layers

Docker can reuse identical layers across multiple images.

For example, two applications may use the same Node.js base image.

```mermaid
flowchart TD
    A["Node.js Base Image"] --> B["Application A Layer"]
    A --> C["Application B Layer"]
    B --> D["Image A"]
    C --> E["Image B"]
```

Both images reference the same base layers.

Docker does not need to store identical layer content independently for each image.

### 🖆 Shared Layer Benefits

* Reduces disk usage.
* Reduces repeated image downloads.
* Improves build efficiency.
* Simplifies distribution of related images.
* Makes image storage more efficient.

### 🖆 Example

Build two images:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY app-a.js .

CMD ["node", "app-a.js"]
```

Save this as `Dockerfile.a`.

Create another Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY app-b.js .

CMD ["node", "app-b.js"]
```

Save this as `Dockerfile.b`.

Build both:

```bash
docker build -f Dockerfile.a -t app-a:1.0 .
docker build -f Dockerfile.b -t app-b:1.0 .
```

Both images can reuse the common Node.js base-image layers.

# 🗁 Docker Layer Caching

Docker can cache the results of build instructions to avoid repeating work.

When a build instruction and its relevant inputs have not changed, Docker may reuse the cached result.

This is particularly useful for dependency installation and other expensive build operations.

### 🖆 Example Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

### 🖆 Build Cache Workflow

```mermaid
flowchart TD
    A["Docker Build Instruction"] --> B{"Cache Match Found?"}
    B -->|Yes| C["Reuse Cached Result"]
    B -->|No| D["Execute Instruction"]
    D --> E["Create New Result"]
    C --> F["Continue Build"]
    E --> F
```

### 🖆 Why Instruction Ordering Matters

Consider two Dockerfile approaches.

Less efficient ordering:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

RUN npm ci

CMD ["node", "server.js"]
```

If an application source file changes, the broad `COPY` instruction changes and can invalidate the dependency-installation cache.

More efficient ordering:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Now, changing an application source file does not normally invalidate the dependency-installation step.

The dependency layer can be reused as long as its relevant inputs remain unchanged.

### 🖆 Cache Invalidation

A change to an instruction or its relevant inputs can invalidate that instruction's cached result.

For example:

| Change | Expected Cache Effect |
|---|---|
| Change `server.js` | Application source-copy step and subsequent steps may rebuild |
| Change `package-lock.json` | Dependency installation and subsequent steps may rebuild |
| Change base image | Dependent stages may require rebuilding |
| Change a build argument used by an instruction | Affected instruction may require rebuilding |
| Change an unrelated file excluded by `.dockerignore` | Normally does not affect the build context |

BuildKit can optimize dependency handling and execution, but cache correctness still depends on the inputs used by each instruction.

# 🗁 Docker Storage Drivers

Docker uses storage drivers to manage layered filesystems and container writable layers.

A storage driver provides the mechanisms for storing and combining filesystem changes.

### 🖆 Common Storage Drivers

| Storage Driver | Description |
|---|---|
| `overlay2` | Traditional OverlayFS-based storage driver |
| `btrfs` | Uses Btrfs filesystem capabilities |
| `zfs` | Uses ZFS filesystem capabilities |
| `devicemapper` | Uses Linux device-mapper technology |
| `vfs` | Uses directory copies without copy-on-write optimization |

The available drivers depend on the operating system, kernel, filesystem, and Docker configuration.

### 🖆 OverlayFS

OverlayFS is a Linux filesystem technology that combines multiple directories into one unified view.

It is commonly used by Docker's traditional `overlay2` storage driver.

Important concepts include:

* Lower directories: read-only filesystem layers.
* Upper directory: writable changes.
* Work directory: internal filesystem operations.
* Merged directory: unified filesystem view.

```mermaid
flowchart TD
    A["Lower Layer 1"] --> E["Merged Filesystem"]
    B["Lower Layer 2"] --> E
    C["Upper Writable Layer"] --> E
    D["Work Directory"] --> C
```

The merged directory presents a combined view of the lower and upper directories.

### 🖆 Inspect Storage Driver

```bash
docker info
```

Look for:

```text
Storage Driver: overlay2
```

The actual output depends on the Docker installation.

### 🖆 Inspect Docker Root Directory

```bash
docker info --format '{{.DockerRootDir}}'
```

A conventional Linux installation may return:

```text
/var/lib/docker
```

Modern Docker installations using the containerd image store can use a different image and snapshot storage arrangement. Do not assume that every installation uses the traditional `overlay2` layout.

# 🗁 Docker Image History and Layers

Docker records image build history that can help developers understand how an image was constructed.

Use:

```bash
docker image history nginx:alpine
```

Display complete command information:

```bash
docker image history --no-trunc nginx:alpine
```

The output may include:

* Image layer identifiers.
* Creation timestamps.
* Build commands.
* Layer sizes.
* Image history descriptions.

### 🖆 Inspect Image Metadata

```bash
docker image inspect nginx:alpine
```

Display the image's layer-related metadata:

```bash
docker image inspect \
  --format '{{json .RootFS.Layers}}' \
  nginx:alpine
```

This displays the image's root filesystem layer identifiers.

Image history and filesystem layer metadata are related but are not interchangeable. Some history entries do not represent independent filesystem layers.

# 🗁 Docker Image Size and Layer Size

Image size is influenced by the filesystem content and image representation.

The size displayed by Docker can differ from the amount of additional disk space required because layers may be shared between images.

### 🖆 Inspect Image Size

```bash
docker image ls
```

Example:

```text
REPOSITORY   TAG       IMAGE ID       SIZE
node         22        abc123         180MB
nginx        alpine    def456         45MB
redis        7         ghi789         117MB
```

The values above are illustrative.

### 🖆 Inspect Overall Docker Disk Usage

```bash
docker system df
```

Show detailed information:

```bash
docker system df -v
```

The detailed output helps identify:

* Image storage.
* Shared image layers.
* Unique image data.
* Container writable-layer usage.
* Local volume usage.
* Build-cache usage.

### 🖆 Why Image Size Can Be Misleading

Suppose two images share the same base layers.

The size shown for each image can include shared content, while the actual additional disk usage is lower.

For this reason, adding the displayed sizes of every image does not necessarily equal the total disk space consumed by the Docker image store.

# 🗁 Image Layers vs Volumes

Image layers and Docker volumes have different responsibilities.

| Feature | Image Layers | Docker Volumes |
|---|---|---|
| Purpose | Package application filesystem | Store persistent application data |
| Mutability | Read-only in images | Read-write when mounted appropriately |
| Sharing | Shared between images and containers | Can be mounted by multiple containers |
| Lifecycle | Managed with image references and storage | Managed independently of container lifecycle |
| Common use | Application code and dependencies | Databases, uploads, persistent files |

### 🖆 Why Volumes Are Important

Consider a PostgreSQL container.

```bash
docker run -d \
  --name database \
  -e POSTGRES_PASSWORD=example \
  -v database-data:/var/lib/postgresql/data \
  postgres:17
```

The database files are stored in the named volume rather than depending on the container's writable layer.

Removing and recreating the container does not automatically remove the named volume.

This separates application runtime lifecycle from persistent data lifecycle.

# 🗁 Optimizing Docker Image Layers

Good Dockerfile design can reduce unnecessary image data and improve build efficiency.

### 🖆 Combine Related RUN Instructions

Less efficient:

```dockerfile
RUN apt-get update

RUN apt-get install -y curl

RUN rm -rf /var/lib/apt/lists/*
```

Improved:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Combining these operations ensures that package metadata cleanup occurs in the same resulting filesystem layer.

### 🖆 Use Multi-Stage Builds

Keep build-time dependencies out of the final runtime image.

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html
```

The final image includes the generated application output rather than the entire Node.js build environment.

### 🖆 Use .dockerignore

Example:

```text
node_modules
.git
.env
coverage
*.log
```

This prevents unnecessary files from entering the build context.

### 🖆 Avoid Unnecessary Files

Do not copy development tools, temporary files, test reports, or local dependencies into production images unless they are required.

### 🖆 Use Suitable Base Images

Choose a maintained base image that provides the required runtime libraries and security updates.

A smaller image is not automatically a better image if it lacks necessary compatibility or operational support.

### 🖆 Avoid Unnecessary Filesystem Changes

Avoid creating temporary files that remain in the final image.

For package managers, perform installation and cleanup in the same build step whenever appropriate.

# 🗁 Practical Example: Inspecting Image Layers

This exercise demonstrates image-layer behavior using a custom image.

### 🖆 Step 1: Create a Project Directory

```bash
mkdir docker-layer-demo

cd docker-layer-demo
```

### 🖆 Step 2: Create an Application File

Create `app.txt`:

```text
Docker image layer demonstration.
```

### 🖆 Step 3: Create a Dockerfile

```dockerfile
FROM alpine:3.21

WORKDIR /app

RUN apk add --no-cache curl

COPY app.txt .

CMD ["cat", "app.txt"]
```

### 🖆 Step 4: Build the Image

```bash
docker build -t layer-demo:1.0 .
```

### 🖆 Step 5: Inspect Image History

```bash
docker image history layer-demo:1.0
```

### 🖆 Step 6: Inspect Image Layers

```bash
docker image inspect \
  --format '{{json .RootFS.Layers}}' \
  layer-demo:1.0
```

### 🖆 Step 7: Run a Container

```bash
docker run -d \
  --name layer-container \
  layer-demo:1.0 \
  sh -c "sleep 3600"
```

The command overrides the image's default command so the container remains running for inspection.

### 🖆 Step 8: Create a File in the Writable Layer

```bash
docker exec layer-container \
  sh -c "echo 'Container-specific data' > /tmp/container-data.txt"
```

Read the file:

```bash
docker exec layer-container cat /tmp/container-data.txt
```

### 🖆 Step 9: Inspect Container Storage

```bash
docker inspect layer-container \
  --format '{{json .GraphDriver.Data}}'
```

The available output depends on the storage implementation. Some image-store configurations do not expose traditional graph-driver data in this format.

### 🖆 Step 10: Remove the Container

```bash
docker rm -f layer-container
```

The container-specific writable layer is removed.

### 🖆 Step 11: Verify the Image Still Exists

```bash
docker image ls layer-demo
```

The original image and its read-only layers remain available.

### 🖆 Step 12: Remove the Image

```bash
docker image rm layer-demo:1.0
```

# 🗁 Common Image Layer Problems

| Problem | Cause | Solution |
|---|---|---|
| Image is too large | Unnecessary files and dependencies | Optimize the Dockerfile and use multi-stage builds |
| Builds are slow | Poor cache reuse | Order instructions according to change frequency |
| Disk usage is high | Old images and build cache | Inspect Docker disk usage and prune unused resources |
| Container loses changes | Data stored in writable layer | Use named volumes or bind mounts |
| Cache is unexpectedly invalidated | Changed instruction inputs | Review Dockerfile ordering and build context |
| Duplicate storage appears | Different image layers or versions | Inspect shared and unique image data |
| Image history is confusing | Build instructions and layers differ | Inspect both image history and root filesystem metadata |

# 🗁 Best Practices

* Keep Docker images focused and minimal.
* Reuse trusted base-image layers.
* Organize Dockerfile instructions for cache efficiency.
* Copy dependency manifests before application source files.
* Combine package installation and cleanup operations.
* Use `.dockerignore` to exclude unnecessary files.
* Use multi-stage builds to separate build and runtime environments.
* Store persistent application data in volumes.
* Avoid unnecessary writes to container writable layers.
* Inspect image history when troubleshooting image construction.
* Monitor disk consumption using `docker system df`.
* Understand the difference between image history, filesystem layers, and image configuration.
* Use supported storage drivers appropriate for the host environment.

# 🗁 Key Takeaways

* Docker images use a layered filesystem architecture.
* Filesystem layers contain changes introduced during image construction.
* Image layers are read-only and can be shared.
* Containers receive individual writable layers.
* Copy-on-write allows containers to modify files without changing their original images.
* Docker can reuse common layers between images.
* Build caching avoids repeating eligible build operations.
* Storage drivers manage layered filesystem behavior.
* OverlayFS is commonly used by traditional Linux Docker installations.
* Image history and filesystem layer metadata provide different information.
* Docker image sizes can include shared layer data.
* Volumes are the preferred mechanism for persistent application data.
* Proper Dockerfile design improves build performance and storage efficiency.

# 🗁 Practice Exercises

1. Explain how Docker image layers are constructed.
2. Draw a diagram showing three read-only image layers and one writable container layer.
3. Explain why multiple containers can share the same image layers.
4. Describe copy-on-write behavior when a container modifies an existing file.
5. Create two images that share the same base image.
6. Inspect image history using `docker image history`.
7. Display filesystem layer identifiers using `docker image inspect`.
8. Explain the difference between image history and filesystem layers.
9. Inspect the storage driver using `docker info`.
10. Explain the role of OverlayFS lower and upper directories.
11. Compare image layers, writable container layers, and volumes.
12. Optimize a Dockerfile to improve cache reuse.
13. Build a multi-stage image and compare its size with a single-stage image.
14. Investigate shared and unique image storage using `docker system df -v`.
15. Explain why adding individual image sizes may overestimate actual disk usage.
16. Demonstrate what happens to container-specific filesystem changes after container removal.
