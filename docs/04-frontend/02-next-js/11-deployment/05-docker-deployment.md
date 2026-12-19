# Next.js Docker Deployment

Docker is a containerization platform that packages an application and its dependencies into a standardized, portable unit called a container.

Docker deployment allows a Next.js application to run consistently across different environments, including:

* Local development machines.
* Linux servers.
* Virtual private servers.
* Cloud infrastructure.
* Container orchestration platforms.
* CI/CD pipelines.

Instead of manually configuring Node.js and application dependencies on every server, Docker packages the application into an image that can be executed as a container.

Docker is particularly useful for applications that require consistent environments, isolated dependencies, predictable deployments, and scalable infrastructure.

# 🗁 Understanding Docker Architecture

A typical Docker deployment contains several components:

* **Dockerfile:** Defines how the application image is built.
* **Docker image:** Contains the application and its runtime dependencies.
* **Docker container:** A running instance of an image.
* **Docker Compose:** Defines and manages multi-container applications.
* **Container registry:** Stores and distributes Docker images.
* **Docker Engine:** Builds and runs containers.

A simplified architecture:

```text
              Developer
                  |
                  v
             Dockerfile
                  |
                  v
            Docker Build
                  |
                  v
             Docker Image
                  |
                  v
           Container Registry
                  |
                  v
             Docker Server
                  |
                  v
           Running Container
                  |
                  v
             Next.js App
```

# 🗁 Installing Docker

Docker can be installed on Linux, Windows, and macOS.

For Windows and macOS, Docker Desktop provides a graphical interface and Docker Engine integration.

For Linux servers, Docker Engine can be installed directly.

Verify the installation:

```bash
docker --version
```

Check Docker Compose:

```bash
docker compose version
```

Verify that Docker can run containers:

```bash
docker run hello-world
```

This downloads a test image and starts a container.

# 🗁 Preparing a Next.js Application

Before containerizing a Next.js application, ensure that it builds successfully.

Install dependencies:

```bash
npm ci
```

Run the development server:

```bash
npm run dev
```

Build the application:

```bash
npm run build
```

A typical project structure:

```text
my-next-app/
├── app/
├── public/
├── components/
├── lib/
├── package.json
├── package-lock.json
├── next.config.ts
├── tsconfig.json
└── ...
```

The Docker image should contain only the files and dependencies required to run the production application.

# 🗁 Configuring Next.js for Docker

Next.js supports standalone output, which is particularly useful for Docker deployments.

Update `next.config.ts`:

```tsx
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

When you build the application, Next.js creates a standalone deployment directory:

```text
.next/
└── standalone/
    ├── server.js
    ├── package.json
    ├── node_modules/
    └── ...
```

This output contains the server code and traced dependencies required to run the application.

The standalone directory does not automatically include the `public` directory or `.next/static` assets.

These assets must be copied into the deployment artifact when needed.

# 🗁 Creating a Dockerfile

A Dockerfile defines the instructions Docker uses to build an image.

Create a file named `Dockerfile` in the project root:

```dockerfile
FROM node:22-alpine AS base

WORKDIR /app

# Install dependencies
FROM base AS deps

COPY package.json package-lock.json ./

RUN npm ci

# Build the application
FROM base AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# Production runtime
FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

This Dockerfile uses a multi-stage build.

It separates dependency installation, application compilation, and production execution.

The example assumes that the project has a `public` directory. If it does not, remove the corresponding `COPY` instruction.

The Node.js image tag should be selected according to the Node.js versions supported by the installed Next.js release and your deployment environment.

# 🗁 Understanding Multi-Stage Builds

A multi-stage Docker build uses multiple `FROM` instructions to create separate build stages.

The previous Dockerfile contains four stages:

**Base stage**

```dockerfile
FROM node:22-alpine AS base

WORKDIR /app
```

Defines the common Node.js environment.

**Dependencies stage**

```dockerfile
FROM base AS deps

COPY package.json package-lock.json ./

RUN npm ci
```

Installs dependencies using the lockfile.

**Builder stage**

```dockerfile
FROM base AS builder

COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN npm run build
```

Copies the source code and dependencies, then creates the production build.

**Runner stage**

```dockerfile
FROM base AS runner

WORKDIR /app

ENV NODE_ENV=production
```

Creates the final runtime image.

Only the standalone output and required static assets are copied from the builder stage.

This reduces the final image size and avoids including the full development environment.

# 🗁 Creating a Docker Ignore File

A `.dockerignore` file prevents unnecessary files from being included in the Docker build context.

Create `.dockerignore`:

```text
node_modules
.next
.git
.github
.env
.env.*
!.env.example
npm-debug.log*
Dockerfile*
docker-compose*
README.md
```

This prevents local dependencies, previous build output, Git metadata, and environment files from being copied into the build context.

The `.env.example` file is retained as a template.

Do not include production secrets in the Docker build context.

If a particular environment file is intentionally required during a build, handle it through a secure build process rather than casually removing the ignore rule.

# 🗁 Building a Docker Image

Once the Dockerfile is ready, build the image:

```bash
docker build -t next-app .
```

Explanation:

* `docker build` creates a Docker image.
* `-t next-app` assigns an image name.
* `.` specifies the current directory as the build context.

Build with a specific tag:

```bash
docker build -t next-app:1.0.0 .
```

List available images:

```bash
docker images
```

Inspect image details:

```bash
docker inspect next-app:1.0.0
```

# 🗁 Running a Docker Container

Start a container from the image:

```bash
docker run -d \
  --name next-app \
  -p 3000:3000 \
  next-app:1.0.0
```

Explanation:

* `-d` runs the container in the background.
* `--name` assigns a container name.
* `-p 3000:3000` maps host port `3000` to container port `3000`.
* `next-app:1.0.0` identifies the image.

Open the application:

```text
http://localhost:3000
```

The application is now running inside a Docker container.

# 🗁 Managing Docker Containers

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

View container logs:

```bash
docker logs next-app
```

Follow logs continuously:

```bash
docker logs -f next-app
```

Stop a container:

```bash
docker stop next-app
```

Start a stopped container:

```bash
docker start next-app
```

Restart a container:

```bash
docker restart next-app
```

Remove a container:

```bash
docker rm next-app
```

Remove an image:

```bash
docker rmi next-app:1.0.0
```

A running container must be stopped before it can be removed.

# 🗁 Passing Environment Variables

Production applications frequently require environment variables for database connections, API credentials, and external services.

There are several ways to provide environment variables to a container.

**Using the `-e` option**

```bash
docker run -d \
  --name next-app \
  -p 3000:3000 \
  -e DATABASE_URL="your-database-url" \
  -e API_SECRET="your-private-secret" \
  next-app:1.0.0
```

**Using an environment file**

Create `.env.production`:

```env
DATABASE_URL=your-database-url
API_SECRET=your-private-secret
```

Run the container:

```bash
docker run -d \
  --name next-app \
  -p 3000:3000 \
  --env-file .env.production \
  next-app:1.0.0
```

Keep environment files containing real credentials outside source control and protect their filesystem permissions.

Do not pass private secrets through Docker build arguments or bake them into image layers.

# 🗁 Build-Time and Runtime Environment Variables

Understanding the difference between build-time and runtime variables is important in Docker deployments.

**Build-time variables**

These are available while Docker builds the application.

They may be required when:

* Static pages are generated.
* Application code reads environment variables during the build.
* Public configuration is embedded into browser bundles.

**Runtime variables**

These are provided when the container starts.

They may be used for:

* Database connections.
* Private API credentials.
* Server-side authentication secrets.
* External service configuration.

An important distinction is that `NEXT_PUBLIC_` variables are generally embedded into client-side JavaScript during the build.

Changing them after building the image does not update values already embedded in the browser bundle.

Server-only variables can generally be supplied at runtime when accessed by server-side code during request processing.

# 🗁 Using Docker Compose

Docker Compose simplifies the management of containers using a YAML configuration file.

Create `compose.yaml`:

```yaml
services:
  next-app:
    build:
      context: .
      dockerfile: Dockerfile

    container_name: next-app

    ports:
      - "3000:3000"

    env_file:
      - .env.production

    restart: unless-stopped
```

Start the application:

```bash
docker compose up -d
```

Build and start:

```bash
docker compose up -d --build
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop services:

```bash
docker compose down
```

Docker Compose is useful when an application consists of multiple services, such as:

* Next.js frontend.
* Backend API.
* PostgreSQL database.
* Redis cache.
* Background worker.

# 🗁 Connecting Next.js to a Database Container

Consider a deployment with Next.js and PostgreSQL.

A simplified Compose configuration:

```yaml
services:
  next-app:
    build:
      context: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://app:password@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

The important detail is the database hostname.

Inside the Next.js container, the database is reachable through the Compose service name:

```text
db:5432
```

It should not use `localhost:5432`, because `localhost` inside a container refers to that container itself.

`depends_on` with a health condition helps delay application startup until the database reports healthy.

However, the application should still handle database connection failures and temporary outages.

For production, use secure credentials, persistent storage, backups, and appropriate database networking.

# 🗁 Persistent Storage

Containers are designed to be replaceable.

Data written only inside a container's writable filesystem can disappear when the container is removed.

Docker volumes provide persistent storage outside the container's lifecycle.

Example:

```yaml
services:
  db:
    image: postgres:17-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

The named volume `postgres_data` preserves database files across container recreation.

For uploaded files, consider object storage or a dedicated persistent storage solution.

Do not rely on a container's local filesystem for important user-generated content.

# 🗁 Using Docker with Nginx

A production deployment may use Nginx as a reverse proxy in front of the Next.js container.

The architecture:

```text
              Users
                |
                v
            HTTPS / TLS
                |
                v
              Nginx
                |
                v
          Docker Network
                |
                v
         Next.js Container
                |
                v
             Database
```

An Nginx configuration might look like this:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://next-app:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

The hostname `next-app` must resolve to the Next.js container through a shared Docker network.

The Nginx container and Next.js container must therefore be connected to the same network.

In this architecture, expose the public HTTP and HTTPS ports through Nginx rather than publishing the Next.js container port directly to the internet.

# 🗁 Deploying Docker Images to a Registry

A container registry stores Docker images so they can be deployed on other machines.

Popular registries include:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Google Artifact Registry.
* Azure Container Registry.

Example using Docker Hub:

Log in:

```bash
docker login
```

Tag the image:

```bash
docker tag next-app:1.0.0 username/next-app:1.0.0
```

Push the image:

```bash
docker push username/next-app:1.0.0
```

On the production server, pull the image:

```bash
docker pull username/next-app:1.0.0
```

Run the image:

```bash
docker run -d \
  --name next-app \
  -p 3000:3000 \
  --env-file .env.production \
  username/next-app:1.0.0
```

Using a registry separates the image build process from the production deployment process.

# 🗁 Updating a Docker Deployment

When application code changes, create a new image.

Build a new version:

```bash
docker build -t next-app:1.1.0 .
```

Stop the previous container:

```bash
docker stop next-app
```

Remove the previous container:

```bash
docker rm next-app
```

Start the new version:

```bash
docker run -d \
  --name next-app \
  -p 3000:3000 \
  --env-file .env.production \
  next-app:1.1.0
```

For a production environment, consider Docker Compose, automated deployment pipelines, or orchestration platforms to manage updates more safely.

Use immutable image tags or image digests rather than relying exclusively on the mutable `latest` tag.

# 🗁 Docker Health Checks

Docker health checks help determine whether a container's application is responding.

A Dockerfile can define a health check:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/api/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

This example assumes that the application has an `/api/health` endpoint.

A health check can report whether the application is healthy, but it does not automatically restart an unhealthy container.

A restart policy handles container process exits, not every unhealthy state.

Monitoring and recovery strategies should account for both conditions.

# 🗁 Docker Security Best Practices

* Use trusted and maintained base images.
* Pin image versions deliberately.
* Use multi-stage builds.
* Run the application as a non-root user.
* Keep the final image as small as practical.
* Exclude secrets from build contexts.
* Avoid embedding private credentials in images.
* Scan images for known vulnerabilities.
* Keep dependencies updated.
* Expose only necessary ports.
* Use private networks for internal services.
* Use persistent volumes for important data.
* Apply resource limits where appropriate.
* Use immutable image tags or digests.
* Protect access to container registries.

# 🗁 Common Docker Deployment Problems

**Docker build fails**

Possible causes:

* Missing package lockfile.
* Invalid Dockerfile instructions.
* Dependency installation errors.
* Incompatible Node.js version.
* Build-time environment variables are missing.

**Container exits immediately**

Possible causes:

* Application startup failure.
* Missing environment variables.
* Incorrect startup command.
* Missing standalone output.
* Runtime dependency problems.

**Application cannot be accessed**

Possible causes:

* Incorrect port mapping.
* Application bound to `localhost` inside the container.
* Container is not running.
* Firewall restrictions.

**Application cannot connect to the database**

Possible causes:

* Incorrect database hostname.
* Database container is unavailable.
* Incorrect credentials.
* Network configuration problems.

**Static assets are missing**

Possible causes:

* `.next/static` was not copied into the standalone output.
* The `public` directory was omitted.
* Incorrect asset paths.

**Environment variables are unavailable**

Possible causes:

* Incorrect environment file.
* Variables were supplied at build time instead of runtime.
* Incorrect variable names.
* Missing deployment configuration.

# 🗁 Best Practices

* Use standalone output for streamlined Next.js Docker deployments.
* Use multi-stage Docker builds.
* Install dependencies with `npm ci`.
* Use `.dockerignore`.
* Run containers as non-root users.
* Separate build-time and runtime configuration.
* Keep private secrets outside Docker images.
* Use Docker Compose for multi-container applications.
* Use volumes for persistent data.
* Use container registries for image distribution.
* Monitor container health and logs.
* Use immutable image versions.
* Maintain a rollback strategy.
* Test the production image before deployment.

# 🗁 Practical Exercises

**Exercise: Create a Next.js Docker Image**

* Configure standalone output.
* Create a Dockerfile.
* Create `.dockerignore`.
* Build the image.
* Inspect the generated image.

**Exercise: Run a Docker Container**

* Start the application container.
* Map port `3000`.
* Access the application.
* Inspect container logs.
* Stop and restart the container.

**Exercise: Configure Environment Variables**

* Create a protected environment file.
* Pass runtime variables to the container.
* Verify server-side access.
* Confirm that private secrets are not exposed to browser code.

**Exercise: Use Docker Compose**

* Create `compose.yaml`.
* Define the Next.js service.
* Build and start the service.
* Inspect logs.
* Stop and recreate the container.

**Exercise: Connect PostgreSQL**

* Add a PostgreSQL service.
* Configure a named volume.
* Connect Next.js through the Compose network.
* Verify database connectivity.
* Recreate the database container and verify data persistence.

**Exercise: Publish an Image**

* Build a tagged Docker image.
* Authenticate with a container registry.
* Push the image.
* Pull it from another machine.
* Start the production container.

**Exercise: Configure Reverse Proxy**

* Create an Nginx container.
* Connect it to the Next.js container through a shared network.
* Forward requests to port `3000`.
* Test domain-based access.
* Configure HTTPS.

# 🗁 Key Takeaways

* Docker packages Next.js applications into portable container images.
* A Dockerfile defines how the image is built.
* Docker containers execute application images.
* Multi-stage builds separate dependencies, compilation, and runtime.
* Next.js standalone output is useful for streamlined production images.
* `.dockerignore` prevents unnecessary files from entering the build context.
* Docker Compose manages multi-container applications.
* Runtime environment variables configure server-side application behavior.
* Docker volumes preserve important data outside container lifecycles.
* Container registries distribute images between environments.
* Health checks and monitoring improve operational visibility.
* Non-root execution, secret management, and image scanning improve container security.
