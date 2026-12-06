# Set Up a Python Project with Docker

This guide explains how to create a Python application and run it inside a Docker container. Docker provides an isolated and reproducible environment containing the Python runtime, application source code, and required dependencies.

Running Python applications in containers helps eliminate differences between development, testing, and production environments.

By the end of this guide, you will have:

* A structured Python project.
* A virtual environment for local development.
* A dependency file containing application requirements.
* A Dockerfile for building the application image.
* A `.dockerignore` file for excluding unnecessary files.
* A running Python application accessible from the host machine.

# 🗁 Prerequisites

Install Docker Engine or Docker Desktop and verify the installation:

```bash
docker --version
docker info
```

For local development, install Python:

```bash
python3 --version
```

The examples use Python 3.13. Select a supported Python version compatible with your application.

# 🗁 Create the Project Directory

Create the project directory:

```bash
mkdir python-docker-app
cd python-docker-app
```

Create the application package directory:

```bash
mkdir app
```

The initial project structure will be:

```text
python-docker-app/
├── app/
│   └── main.py
├── .dockerignore
├── Dockerfile
└── requirements.txt
```

# 🗁 Create a Python Virtual Environment

A virtual environment isolates project dependencies from system-wide Python packages.

Create the environment:

```bash
python3 -m venv .venv
```

Activate it on Linux or macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

When finished working, deactivate the environment:

```bash
deactivate
```

The local virtual environment is for development. It will not be copied into the Docker image.

# 🗁 Create the Application

Create `app/main.py`:

```python
import json
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

HOST = "0.0.0.0"
PORT = int(os.getenv("PORT", "8000"))


class RequestHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            response = {
                "status": "healthy"
            }
        else:
            response = {
                "message": "Hello from Python running in Docker!",
                "status": "success"
            }

        body = json.dumps(response).encode("utf-8")

        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, format_string, *args):
        print(
            f"{self.client_address[0]} - "
            f"{format_string % args}"
        )


if __name__ == "__main__":
    server = HTTPServer((HOST, PORT), RequestHandler)

    print(f"Server listening on http://{HOST}:{PORT}")

    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("Shutting down server...")
    finally:
        server.server_close()
```

This example uses Python's built-in HTTP server, so no third-party packages are required.

The application provides two endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Returns a welcome message. |
| `/health` | Returns the application health status. |

The server binds to `0.0.0.0` so it can receive connections forwarded through Docker's published ports.

# 🗁 Create the Requirements File

Create `requirements.txt`:

```text
# Add application dependencies here.
```

This example does not require external packages. For a real application, list the required packages and their appropriate version constraints.

For example:

```text
requests==2.32.5
```

Install dependencies locally when required:

```bash
pip install -r requirements.txt
```

Update the requirements file when adding dependencies:

```bash
pip freeze > requirements.txt
```

For production projects, prefer a deliberately maintained dependency specification or lockfile instead of blindly capturing every package in the development environment.

# 🗁 Test the Application Locally

Run the application:

```bash
python app/main.py
```

Expected output:

```text
Server listening on http://0.0.0.0:8000
```

Open another terminal and test the application:

```bash
curl http://localhost:8000
```

Expected response:

```json
{
  "message": "Hello from Python running in Docker!",
  "status": "success"
}
```

Test the health endpoint:

```bash
curl http://localhost:8000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

Stop the local server with `Ctrl+C`.

# 🗁 Create the Dockerfile

Create a file named `Dockerfile` in the project root:

```dockerfile
FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PORT=8000

WORKDIR /app

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app

EXPOSE 8000

CMD ["python", "app/main.py"]
```

### 🖆 Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects the Python base image. |
| `ENV` | Defines environment variables. |
| `WORKDIR` | Sets the working directory inside the container. |
| `COPY` | Copies files into the image. |
| `RUN` | Executes commands during image construction. |
| `EXPOSE` | Documents the application's listening port. |
| `CMD` | Defines the default container startup command. |

### 🖆 Python Environment Variables

The Dockerfile defines two important Python environment variables.

**PYTHONDONTWRITEBYTECODE**

```dockerfile
ENV PYTHONDONTWRITEBYTECODE=1
```

Prevents Python from writing `.pyc` bytecode files when importing modules.

**PYTHONUNBUFFERED**

```dockerfile
ENV PYTHONUNBUFFERED=1
```

Disables standard output and error stream buffering, making application logs available more promptly through Docker logging commands.

### 🖆 Why Use python:3.13-slim?

The `python:3.13-slim` image provides the Python runtime on a smaller Debian-based image compared with the full Python image.

Benefits include:

* Smaller image size than many full runtime images.
* Lower transfer and storage requirements.
* A Debian-based environment with familiar package-management conventions.
* A suitable foundation for many production Python applications.

Some Python packages require native compilation or additional system libraries. Install those dependencies explicitly when needed.

# 🗁 Create the .dockerignore File

Create `.dockerignore`:

```dockerignore
.venv
venv
__pycache__
*.py[cod]
*.pyo
.pytest_cache
.mypy_cache
.ruff_cache
.coverage
htmlcov
.env
.env.*
.git
.gitignore
.idea
.vscode
dist
build
```

The `.dockerignore` file prevents unnecessary local files from entering the Docker build context.

Important exclusions include:

* Virtual environments.
* Python bytecode and cache directories.
* Test and linting caches.
* Environment files containing secrets.
* Git metadata.
* Local IDE configuration.
* Build artifacts.

Never copy local virtual environments into containers. They may contain operating-system-specific binaries and paths that are incompatible with the container environment.

# 🗁 Build the Docker Image

Build the image from the project root:

```bash
docker build -t python-docker-app:1.0 .
```

Explanation:

* `docker build` builds a Docker image.
* `-t` assigns a name and tag.
* `python-docker-app:1.0` identifies the image.
* `.` specifies the current directory as the build context.

List local images:

```bash
docker images
```

Inspect the image:

```bash
docker image inspect python-docker-app:1.0
```

Review image layers:

```bash
docker history python-docker-app:1.0
```

# 🗁 Run the Python Container

Start the container:

```bash
docker run -d \
  --name python-docker-app \
  -p 8000:8000 \
  python-docker-app:1.0
```

The options mean:

| Option | Purpose |
|---|---|
| `-d` | Runs the container in the background. |
| `--name` | Assigns a container name. |
| `-p 8000:8000` | Maps host port 8000 to container port 8000. |

Access the application:

```text
http://localhost:8000
```

Test it with curl:

```bash
curl http://localhost:8000
```

Test the health endpoint:

```bash
curl http://localhost:8000/health
```

# 🗁 Understand the Docker Workflow

The complete workflow consists of preparing the Python application, defining its runtime environment, building the image, and starting a container.

```mermaid
flowchart TD
    A["Python Project"] --> B["Application Source"]
    A --> C["requirements.txt"]
    A --> D["Dockerfile"]
    A --> E[".dockerignore"]
    B --> F["Docker Build Context"]
    C --> F
    D --> F
    E --> F
    F --> G["docker build"]
    G --> H["Python Docker Image"]
    H --> I["docker run"]
    I --> J["Running Container"]
    J --> K["Published Host Port"]
    K --> L["Browser or HTTP Client"]
```

The main components have different responsibilities:

* **Python source:** Contains application logic.
* **Requirements file:** Defines external Python dependencies.
* **Dockerfile:** Defines how the runtime image is constructed.
* **Docker image:** Packages the application environment.
* **Container:** Runs the application process.
* **Port mapping:** Makes the container application accessible from the host.

# 🗁 Inspect the Running Container

Check running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

View application logs:

```bash
docker logs python-docker-app
```

Follow logs continuously:

```bash
docker logs -f python-docker-app
```

Inspect container configuration:

```bash
docker inspect python-docker-app
```

Open a shell inside the container:

```bash
docker exec -it python-docker-app sh
```

Inspect the Python runtime:

```bash
python --version
pip --version
```

Inspect the application directory:

```bash
pwd
ls -la
```

Exit the container shell:

```bash
exit
```

# 🗁 Pass Environment Variables

Applications often need environment-specific configuration.

Pass environment variables when starting the container:

```bash
docker run -d \
  --name python-docker-app \
  -p 8000:8000 \
  -e PORT=8000 \
  -e APP_ENV=production \
  python-docker-app:1.0
```

For multiple configuration values, use an environment file:

```text
APP_ENV=production
PORT=8000
```

Save this example as `app.env`, then run:

```bash
docker run -d \
  --name python-docker-app \
  -p 8000:8000 \
  --env-file app.env \
  python-docker-app:1.0
```

Add environment files containing sensitive information to `.dockerignore` and keep them out of version control.

Environment variables are appropriate for ordinary configuration. For passwords, API keys, and other secrets, use a dedicated secrets-management mechanism.

# 🗁 Rebuild After Application Changes

When application source code or dependencies change, rebuild the image:

```bash
docker build -t python-docker-app:1.0 .
```

Stop the existing container:

```bash
docker stop python-docker-app
```

Remove the old container:

```bash
docker rm python-docker-app
```

Start a new container:

```bash
docker run -d \
  --name python-docker-app \
  -p 8000:8000 \
  python-docker-app:1.0
```

Verify the updated application:

```bash
curl http://localhost:8000
```

Rebuilding an image does not automatically update containers that were created from an earlier image.

# 🗁 Configure a Non-Root User

By default, a container process may run as root. For production applications, use a dedicated unprivileged user.

An updated Dockerfile:

```dockerfile
FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PORT=8000

WORKDIR /app

RUN useradd --create-home --uid 10001 appuser

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=appuser:appuser app ./app

USER appuser

EXPOSE 8000

CMD ["python", "app/main.py"]
```

The `useradd` instruction creates an application user, while `COPY --chown` assigns ownership of the application files.

The `USER` instruction ensures that the application process runs with the privileges of `appuser`.

For more complex applications, explicitly manage writable directories, temporary files, and mounted-volume permissions.

# 🗁 Configure a Docker Health Check

The example application already provides a `/health` endpoint.

A Docker health check can verify that the endpoint responds successfully:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"
```

The health check parameters are:

| Parameter | Purpose |
|---|---|
| `--interval` | Time between checks. |
| `--timeout` | Maximum duration of an individual check. |
| `--start-period` | Initial period allowed for startup. |
| `--retries` | Consecutive failures required to mark the container unhealthy. |

After rebuilding the image and starting a container, inspect its health status:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  python-docker-app
```

A health check reports container health status. It does not automatically restart an unhealthy container or replace application-level monitoring.

# 🗁 Set Container Resource Limits

Docker allows CPU and memory limits to be configured:

```bash
docker run -d \
  --name python-docker-app \
  --memory=512m \
  --cpus=1.0 \
  -p 8000:8000 \
  python-docker-app:1.0
```

Inspect resource usage:

```bash
docker stats python-docker-app
```

Resource limits should be selected according to actual application requirements and observed usage.

# 🗁 Use Docker Volumes for Development

During development, it can be useful to mount source code from the host into the container.

For example:

```bash
docker run --rm \
  -p 8000:8000 \
  -v "$(pwd)/app:/app/app" \
  python:3.13-slim \
  python /app/app/main.py
```

This example mounts the host's `app` directory into the container.

Changes to mounted source files become visible inside the container without rebuilding the image. However, this example does not install the project's external dependencies and is intended for the dependency-free application shown in this guide.

For production, prefer immutable application images rather than mounting development source directories into running containers.

# 🗁 Stop and Remove the Container

Stop the container:

```bash
docker stop python-docker-app
```

Remove the container:

```bash
docker rm python-docker-app
```

Remove the image:

```bash
docker rmi python-docker-app:1.0
```

These commands remove the container and image separately. Removing a container does not automatically remove its image.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Cannot access the application | Server listens on `127.0.0.1` | Bind to `0.0.0.0`. |
| Port already allocated | Another process uses the host port | Choose another host port, such as `-p 8001:8000`. |
| Container exits immediately | Python application crashed | Inspect logs using `docker logs`. |
| Module not found | Dependency is missing | Add the package to `requirements.txt` and rebuild. |
| Permission denied | Incorrect file ownership or permissions | Configure ownership and run as an appropriate user. |
| Changes are not visible | Container uses an old image | Rebuild the image and recreate the container. |
| Image build is slow | Large build context or dependency installation | Optimize `.dockerignore` and Docker layer caching. |
| Python bytecode appears in the container | Bytecode generation is enabled | Set `PYTHONDONTWRITEBYTECODE=1`. |
| Logs appear delayed | Output buffering | Set `PYTHONUNBUFFERED=1`. |

# 🗁 Useful Docker Commands

| Command | Description |
|---|---|
| `docker build -t python-docker-app:1.0 .` | Build the image. |
| `docker images` | List local images. |
| `docker run -d -p 8000:8000 python-docker-app:1.0` | Start a container. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker logs python-docker-app` | Display application logs. |
| `docker exec -it python-docker-app sh` | Open a container shell. |
| `docker inspect python-docker-app` | Inspect container configuration. |
| `docker stats python-docker-app` | Display resource usage. |
| `docker stop python-docker-app` | Stop the container. |
| `docker rm python-docker-app` | Remove the container. |
| `docker rmi python-docker-app:1.0` | Remove the image. |

# 🗁 Best Practices

* Use a Python version supported by the application and its dependencies.
* Keep application source code separate from environment-specific configuration.
* Use virtual environments for local development.
* Maintain a dependency specification and use a lockfile when appropriate.
* Exclude virtual environments, caches, and secrets from the build context.
* Prefer slim or otherwise appropriately sized base images.
* Run application processes as non-root users.
* Avoid embedding credentials in Docker images.
* Use environment variables for non-sensitive configuration.
* Configure health checks for applications that expose meaningful health endpoints.
* Apply appropriate CPU and memory limits.
* Rebuild and recreate containers after changing application code or dependencies.
* Use immutable images and external monitoring in production environments.

# 🗁 Summary

A Python application can be packaged and executed in Docker using a small set of project files.

The essential workflow is:

1. Create the Python project directory.
2. Set up a local virtual environment.
3. Implement the application.
4. Define dependencies in `requirements.txt`.
5. Create a Dockerfile.
6. Exclude unnecessary files using `.dockerignore`.
7. Build the Docker image.
8. Start a container and publish its application port.
9. Inspect logs, health status, and resource usage.
10. Rebuild and recreate the container when application code or dependencies change.

This foundation prepares the Python application for more advanced Docker workflows, including image optimization, persistent storage, container networking, Docker Compose, and production deployment.
