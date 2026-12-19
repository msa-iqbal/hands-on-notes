# Development Ports

Development ports are network ports used by programming languages, development frameworks, local development servers, build tools, debugging services, databases, message brokers, and application testing environments.

Developers frequently run multiple services on the same machine. Understanding their default ports helps prevent port conflicts, configure development environments, connect applications to databases, and troubleshoot local networking issues.

This reference covers commonly used ports for frontend development, backend frameworks, JavaScript tooling, Python, PHP, Java, .NET, databases, message brokers, and development utilities.

# 🗁 Development Ports Overview

| Service / Tool | Port | Transport | Purpose |
|---|---:|---|---|
| HTTP Development Server | 80 | TCP | Default HTTP service |
| HTTPS Development Server | 443 | TCP | Default HTTPS service |
| React Development Server | 3000 | TCP | Common development server port |
| Node.js / Express | 3000 | TCP | Common backend application port |
| Next.js | 3000 | TCP | Default development server |
| Vite | 5173 | TCP | Default development server |
| Vue CLI | 8080 | TCP | Default development server |
| Angular CLI | 4200 | TCP | Default development server |
| Create React App | 3000 | TCP | Default development server |
| Svelte / SvelteKit | 5173 | TCP | Common development server port |
| Astro | 4321 | TCP | Default development server |
| Nuxt | 3000 | TCP | Common development server port |
| Remix | 3000 | TCP | Common development server port |
| Gatsby | 8000 | TCP | Development server and GraphQL interface |
| Storybook | 6006 | TCP | Component development environment |
| Webpack Dev Server | 8080 | TCP | Common development server port |
| Parcel | 1234 | TCP | Default development server |
| Python HTTP Server | 8000 | TCP | Simple local HTTP server |
| Django | 8000 | TCP | Default development server |
| Flask | 5000 | TCP | Default development server |
| FastAPI / Uvicorn | 8000 | TCP | Common ASGI development server |
| Jupyter Notebook | 8888 | TCP | Notebook web interface |
| JupyterLab | 8888 | TCP | Interactive development environment |
| PHP Built-in Server | 8000 | TCP | Local PHP development server |
| Laravel Artisan | 8000 | TCP | Development server |
| Symfony CLI | 8000 | TCP | Common local development server port |
| Apache Tomcat | 8080 | TCP | Java application server |
| Spring Boot | 8080 | TCP | Default embedded server port |
| Quarkus | 8080 | TCP | Default HTTP application port |
| Micronaut | 8080 | TCP | Common HTTP application port |
| ASP.NET Core | 5000 | TCP | Common HTTP development endpoint |
| ASP.NET Core HTTPS | 5001 | TCP | Common HTTPS development endpoint |
| Ruby on Rails | 3000 | TCP | Default development server |
| Sinatra | 4567 | TCP | Default development server |
| Go HTTP Server | 8080 | TCP | Common application port |
| Rust Axum / Actix | 3000 / 8080 | TCP | Common application ports |
| gRPC | 50051 | TCP | Common gRPC service port |
| WebSocket | Configurable | TCP | Bidirectional application communication |
| MongoDB | 27017 | TCP | Database connection |
| MySQL | 3306 | TCP | Database connection |
| PostgreSQL | 5432 | TCP | Database connection |
| Redis | 6379 | TCP | In-memory data store |
| Memcached | 11211 | TCP/UDP | Distributed caching |
| Elasticsearch | 9200 | TCP | HTTP API |
| RabbitMQ | 5672 | TCP | AMQP messaging |
| RabbitMQ Management | 15672 | TCP | Management interface |
| Kafka | 9092 | TCP | Broker communication |
| Mailpit | 8025 | TCP | Email testing web interface |
| Mailpit SMTP | 1025 | TCP | Local SMTP testing |
| MailHog Web UI | 8025 | TCP | Email testing web interface |
| MailHog SMTP | 1025 | TCP | Local SMTP testing |
| MinIO API | 9000 | TCP | S3-compatible object storage API |
| MinIO Console | 9001 | TCP | Management interface |
| Docker Registry | 5000 | TCP | Private container registry |
| LocalStack | 4566 | TCP | Local AWS service emulation |
| WireMock | 8080 | TCP | HTTP API mocking |
| MockServer | 1080 | TCP | HTTP and HTTPS API mocking |
| Selenium Grid | 4444 | TCP | Browser automation |
| Playwright | Dynamic | TCP | Browser automation and debugging |
| Chrome DevTools Protocol | 9222 | TCP | Browser debugging interface |
| VS Code Live Server | 5500 | TCP | Local frontend preview |
| BrowserSync | 3000 | TCP | Browser synchronization |
| ngrok Agent | Outbound | TCP/TLS | Secure development tunnels |
| phpMyAdmin | 80 / 443 | TCP | Database management interface |
| Adminer | 8080 | TCP | Database management interface |
| Mailpit | 8025 | TCP | Local email inspection |

These are common defaults, not universal requirements. Frameworks and tools frequently allow developers to select different ports.

# 🗁 Frontend Development Ports

Frontend development servers provide local environments for building and testing browser-based applications.

| Framework / Tool | Default Port | Purpose |
|---|---:|---|
| React with Create React App | 3000 | Development server |
| Next.js | 3000 | Development server |
| Vue CLI | 8080 | Development server |
| Vite | 5173 | Development server |
| Angular CLI | 4200 | Development server |
| Svelte / SvelteKit | 5173 | Common development server port |
| Astro | 4321 | Development server |
| Nuxt | 3000 | Common development server port |
| Gatsby | 8000 | Development server |
| Storybook | 6006 | Component preview |
| Parcel | 1234 | Development server |
| Webpack Dev Server | 8080 | Development server |
| BrowserSync | 3000 | Live browser synchronization |
| VS Code Live Server | 5500 | Static website preview |

# 🗁 React Development Server

Create React App commonly uses port 3000 for local development.

```bash
# Start the development server
npm start

# Start with a custom port on Linux/macOS
PORT=3001 npm start
```

For a Vite-based React project:

```bash
# Start Vite development server
npm run dev

# Start on a custom port
npm run dev -- --port 3001
```

# 🗁 Next.js Development Server

Next.js normally uses port 3000.

```bash
# Start development server
npm run dev

# Start on a custom port
npm run dev -- --port 3001

# Start production server
npm run start
```

The application may automatically select another available port when the default port is already occupied.

# 🗁 Vite Development Server

Vite commonly uses port 5173.

```bash
# Start development server
npm run dev

# Select a custom port
npm run dev -- --port 5174

# Require the selected port instead of automatically switching
npm run dev -- --port 5173 --strictPort
```

Example `vite.config.js`:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
  server: {
    host: "0.0.0.0",
    port: 5173,
    strictPort: true
  }
});
```

Binding to `0.0.0.0` makes the development server listen on all IPv4 interfaces. Use it only when access from other devices or containers is required.

# 🗁 Angular Development Server

Angular CLI commonly uses port 4200.

```bash
# Start Angular development server
ng serve

# Select a custom port
ng serve --port 4300

# Bind to all network interfaces
ng serve --host 0.0.0.0 --port 4200
```

# 🗁 Vue Development Server

Vue CLI commonly uses port 8080.

```bash
# Start Vue CLI development server
npm run serve

# Select a custom port
npm run serve -- --port 8081
```

Vue projects created with Vite normally use port 5173 instead.

# 🗁 Svelte and SvelteKit

Svelte projects commonly use Vite, whose default development port is 5173.

```bash
# Start development server
npm run dev

# Select another port
npm run dev -- --port 5175
```

# 🗁 Astro Development Server

Astro uses port 4321 by default.

```bash
# Start Astro
npm run dev

# Select a custom port
npm run dev -- --port 4322
```

# 🗁 Gatsby Development Server

Gatsby commonly uses port 8000 for its development server.

```bash
# Start Gatsby development server
npm run develop

# Start on a custom port
gatsby develop -p 8001
```

The Gatsby GraphQL development interface is commonly available through the development server.

# 🗁 Storybook

Storybook provides an isolated environment for developing and testing UI components.

| Port | Transport | Purpose |
|---:|---|---|
| 6006 | TCP | Common Storybook development server |

```bash
# Start Storybook
npm run storybook

# Start on a custom port
npx storybook dev -p 6007
```

# 🗁 Backend Development Ports

Backend development servers expose APIs and application endpoints to frontend applications, clients, and other services.

| Framework / Runtime | Common Port | Purpose |
|---|---:|---|
| Node.js / Express | 3000 | Application server |
| NestJS | 3000 | Application server |
| Fastify | 3000 | Application server |
| Koa | 3000 | Application server |
| Django | 8000 | Development server |
| Flask | 5000 | Development server |
| FastAPI | 8000 | ASGI application |
| Laravel | 8000 | Development server |
| Symfony | 8000 | Common local server port |
| Spring Boot | 8080 | Embedded application server |
| Quarkus | 8080 | HTTP application |
| ASP.NET Core | 5000 / 5001 | HTTP / HTTPS development endpoints |
| Ruby on Rails | 3000 | Development server |
| Sinatra | 4567 | Development server |
| Go | 8080 | Common application server |
| gRPC | 50051 | Common gRPC endpoint |

# 🗁 Node.js and Express

Node.js applications can listen on any available port.

Port 3000 is a common convention for Express applications.

```javascript
import express from "express";

const app = express();

const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.send("Development server is running");
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Run the application:

```bash
node server.js
```

Run with a custom port:

```bash
PORT=4000 node server.js
```

# 🗁 Python Development Ports

| Tool / Framework | Port | Purpose |
|---|---:|---|
| Python HTTP Server | 8000 | Simple HTTP server |
| Django | 8000 | Development server |
| Flask | 5000 | Development server |
| FastAPI | 8000 | Common Uvicorn endpoint |
| Jupyter Notebook | 8888 | Notebook interface |
| JupyterLab | 8888 | Interactive notebook environment |

# 🗁 Python HTTP Server

Python includes a built-in HTTP server module.

```bash
# Serve the current directory
python -m http.server 8000

# Serve on a custom port
python -m http.server 8081

# Bind to a specific address
python -m http.server 8000 --bind 127.0.0.1
```

The server provides basic file access and is useful for local testing. It is not intended as a production web server.

# 🗁 Django

Django uses port 8000 by default when running its development server.

```bash
# Start Django development server
python manage.py runserver

# Use a custom port
python manage.py runserver 8001

# Bind to all IPv4 interfaces
python manage.py runserver 0.0.0.0:8000
```

# 🗁 Flask

Flask commonly uses port 5000.

```bash
# Start Flask development server
flask run

# Use a custom port
flask run --port 5001

# Bind to all interfaces
flask run --host 0.0.0.0 --port 5000
```

# 🗁 FastAPI and Uvicorn

FastAPI commonly runs through Uvicorn on port 8000.

```bash
# Start FastAPI application
uvicorn main:app --reload

# Select another port
uvicorn main:app --reload --port 8001

# Bind to all interfaces
uvicorn main:app --host 0.0.0.0 --port 8000
```

FastAPI's interactive API documentation is commonly available at:

```text
http://127.0.0.1:8000/docs
```

# 🗁 Jupyter Notebook and JupyterLab

Jupyter provides interactive notebook environments for Python development, data analysis, and experimentation.

| Port | Transport | Purpose |
|---:|---|---|
| 8888 | TCP | Common web interface |

```bash
# Start Jupyter Notebook
jupyter notebook

# Start JupyterLab
jupyter lab

# Use a custom port
jupyter lab --port 8889
```

Jupyter may automatically select another port if the default is occupied.

# 🗁 PHP Development Ports

| Framework / Tool | Port | Purpose |
|---|---:|---|
| PHP Built-in Server | 8000 | Local HTTP server |
| Laravel Artisan | 8000 | Laravel development server |
| Symfony CLI | 8000 | Common local development port |

**PHP built-in server:**

```bash
# Start local PHP server
php -S localhost:8000

# Serve a specific directory
php -S localhost:8000 -t public
```

**Laravel:**

```bash
# Start Laravel development server
php artisan serve

# Use a custom port
php artisan serve --port=8001
```

**Symfony:**

```bash
# Start Symfony local server
symfony server:start

# Start on a custom port
symfony server:start --port=8001
```

# 🗁 Java Development Ports

| Framework / Tool | Port | Purpose |
|---|---:|---|
| Apache Tomcat | 8080 | HTTP connector |
| Spring Boot | 8080 | Embedded web server |
| Quarkus | 8080 | HTTP application |
| Micronaut | 8080 | HTTP application |
| gRPC Java | 50051 | Common gRPC endpoint |

**Spring Boot configuration:**

`application.properties`:

```properties
server.port=8080
```

`application.yml`:

```yaml
server:
  port: 8080
```

Run the application:

```bash
./mvnw spring-boot:run
```

Override the port:

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments=--server.port=8081
```

**Apache Tomcat:**

The default HTTP connector commonly uses port 8080.

Example `server.xml` configuration:

```xml
<Connector
    port="8080"
    protocol="HTTP/1.1"
    connectionTimeout="20000"
    redirectPort="8443" />
```

The actual connector configuration may differ by Tomcat installation.

# 🗁 .NET Development Ports

ASP.NET Core commonly uses ports 5000 and 5001 for local HTTP and HTTPS development endpoints, although generated launch profiles and tooling may select different ports.

| Port | Transport | Purpose |
|---:|---|---|
| 5000 | TCP | Common HTTP development endpoint |
| 5001 | TCP | Common HTTPS development endpoint |

**Start an ASP.NET Core application:**

```bash
dotnet run
```

**Select a custom URL:**

```bash
dotnet run --urls http://localhost:5050
```

**Configure application URLs:**

```bash
ASPNETCORE_URLS=http://localhost:5050 dotnet run
```

The configured URL, launch profile, and environment variables determine the actual listening endpoints.

# 🗁 Go Development Ports

Go applications commonly use port 8080 for HTTP servers.

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Go development server")
    })

    http.ListenAndServe(":8080", nil)
}
```

Run the application:

```bash
go run main.go
```

# 🗁 Ruby Development Ports

| Framework | Port | Purpose |
|---|---:|---|
| Ruby on Rails | 3000 | Development server |
| Sinatra | 4567 | Development server |

**Ruby on Rails:**

```bash
# Start Rails server
bin/rails server

# Select a custom port
bin/rails server -p 3001
```

**Sinatra:**

```ruby
require "sinatra"

set :port, 4567

get "/" do
  "Sinatra development server"
end
```

# 🗁 Rust Development Ports

Rust web frameworks do not enforce a universal default port.

Common conventions include:

| Framework | Common Port |
|---|---:|
| Axum | 3000 |
| Actix Web | 8080 |
| Rocket | 8000 |
| Warp | 3030 |

These values are application conventions, not framework-wide requirements.

# 🗁 Database Development Ports

Local application development often requires connections to one or more database services.

| Database | Port | Transport | Purpose |
|---|---:|---|---|
| MySQL | 3306 | TCP | Database connection |
| MariaDB | 3306 | TCP | Database connection |
| PostgreSQL | 5432 | TCP | Database connection |
| MongoDB | 27017 | TCP | Database connection |
| Redis | 6379 | TCP | Cache and data store |
| Memcached | 11211 | TCP/UDP | Distributed cache |
| Microsoft SQL Server | 1433 | TCP | Database connection |
| Oracle Database | 1521 | TCP | Listener connection |
| SQLite | None | Local file | Embedded database |
| Elasticsearch | 9200 | TCP | Search and analytics API |
| Cassandra | 9042 | TCP | CQL client connections |
| CouchDB | 5984 | TCP | HTTP database API |
| Neo4j | 7687 | TCP | Bolt protocol |
| Neo4j Browser | 7474 | TCP | HTTP interface |
| ClickHouse HTTP | 8123 | TCP | HTTP interface |
| ClickHouse Native | 9000 | TCP | Native client protocol |
| InfluxDB | 8086 | TCP | HTTP API |

# 🗁 MySQL and MariaDB

MySQL and MariaDB commonly listen on TCP port 3306.

```bash
# Test connectivity
nc -vz 127.0.0.1 3306

# Connect using MySQL client
mysql -h 127.0.0.1 -P 3306 -u root -p
```

# 🗁 PostgreSQL

PostgreSQL commonly listens on TCP port 5432.

```bash
# Test connectivity
nc -vz 127.0.0.1 5432

# Connect using psql
psql -h localhost -p 5432 -U postgres
```

# 🗁 MongoDB

MongoDB commonly listens on TCP port 27017.

```bash
# Test connectivity
nc -vz 127.0.0.1 27017

# Connect using MongoDB Shell
mongosh "mongodb://127.0.0.1:27017"
```

# 🗁 Redis

Redis commonly listens on TCP port 6379.

```bash
# Test connectivity
nc -vz 127.0.0.1 6379

# Connect using Redis CLI
redis-cli -h 127.0.0.1 -p 6379

# Test server response
redis-cli ping
```

# 🗁 Message Broker Development Ports

Message brokers enable communication between distributed application components.

| Service | Port | Transport | Purpose |
|---|---:|---|---|
| RabbitMQ AMQP | 5672 | TCP | AMQP messaging |
| RabbitMQ AMQPS | 5671 | TCP | AMQP over TLS |
| RabbitMQ Management | 15672 | TCP | Management interface |
| Kafka | 9092 | TCP | Common broker listener |
| Kafka Controller | 9093 | TCP | Common KRaft controller listener |
| ActiveMQ OpenWire | 61616 | TCP | Messaging protocol |
| ActiveMQ Web Console | 8161 | TCP | Web management interface |
| Mosquitto MQTT | 1883 | TCP | MQTT |
| Mosquitto MQTT TLS | 8883 | TCP | MQTT over TLS |
| NATS | 4222 | TCP | Client connections |
| NATS Monitoring | 8222 | TCP | Monitoring endpoint |
| ZeroMQ | Configurable | TCP | Messaging transport |

Kafka listener ports depend on the broker configuration and may differ between client, controller, and inter-broker communication.

# 🗁 RabbitMQ

RabbitMQ commonly uses port 5672 for AMQP messaging.

| Port | Transport | Purpose |
|---:|---|---|
| 5672 | TCP | AMQP |
| 5671 | TCP | AMQP over TLS |
| 15672 | TCP | Management interface |
| 15671 | TCP | Management interface over TLS |
| 25672 | TCP | Inter-node and CLI communication |

**Enable management plugin:**

```bash
rabbitmq-plugins enable rabbitmq_management
```

**Check RabbitMQ ports:**

```bash
sudo ss -tlnp | grep -E ':5671|:5672|:15671|:15672|:25672'
```

# 🗁 Apache Kafka

Kafka uses configurable listeners for client and internal communication.

| Port | Common Use |
|---:|---|
| 9092 | Client listener |
| 9093 | Common controller listener in KRaft deployments |

Example `server.properties` entries:

```properties
listeners=PLAINTEXT://:9092
advertised.listeners=PLAINTEXT://localhost:9092
```

The actual configuration depends on whether the deployment uses KRaft or another supported architecture and whether TLS or SASL is enabled.

# 🗁 MQTT

MQTT is a lightweight messaging protocol commonly used in IoT applications.

| Port | Transport | Purpose |
|---:|---|---|
| 1883 | TCP | MQTT without TLS |
| 8883 | TCP | MQTT over TLS |

**Mosquitto example:**

```bash
# Subscribe to a topic
mosquitto_sub -h localhost -p 1883 -t test/topic

# Publish a message
mosquitto_pub -h localhost -p 1883 -t test/topic -m "Hello MQTT"
```

# 🗁 Email Testing Ports

Local email testing tools capture outgoing messages so developers can inspect email content without delivering messages to real recipients.

| Service | Port | Transport | Purpose |
|---|---:|---|---|
| Mailpit SMTP | 1025 | TCP | SMTP testing |
| Mailpit Web UI | 8025 | TCP | Email inspection |
| MailHog SMTP | 1025 | TCP | SMTP testing |
| MailHog Web UI | 8025 | TCP | Email inspection |

**Example Mailpit configuration:**

```env
MAIL_MAILER=smtp
MAIL_HOST=127.0.0.1
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

The SMTP port and web interface port are configurable.

# 🗁 Object Storage and Cloud Emulation Ports

| Service | Port | Transport | Purpose |
|---|---:|---|---|
| MinIO API | 9000 | TCP | S3-compatible object storage |
| MinIO Console | 9001 | TCP | Management interface |
| LocalStack | 4566 | TCP | Local AWS service emulation |
| Azurite Blob | 10000 | TCP | Azure Blob Storage emulator |
| Azurite Queue | 10001 | TCP | Azure Queue Storage emulator |
| Azurite Table | 10002 | TCP | Azure Table Storage emulator |

**MinIO example:**

```bash
# Check MinIO API
curl http://localhost:9000/minio/health/live

# Check MinIO console
curl -I http://localhost:9001/
```

**LocalStack example:**

```bash
# Check LocalStack health
curl http://localhost:4566/_localstack/health
```

# 🗁 API Mocking and Testing Ports

API mocking tools simulate external services and HTTP endpoints during application development and testing.

| Tool | Port | Transport | Purpose |
|---|---:|---|---|
| WireMock | 8080 | TCP | HTTP API mocking |
| MockServer | 1080 | TCP | HTTP and HTTPS API mocking |
| Selenium Grid | 4444 | TCP | Browser automation |
| Chrome DevTools Protocol | 9222 | TCP | Browser debugging |
| Playwright | Dynamic | TCP | Browser automation and debugging |
| Mailpit | 8025 | TCP | Email testing interface |

**WireMock:**

```bash
# Check WireMock
curl http://localhost:8080/__admin

# Check registered mappings
curl http://localhost:8080/__admin/mappings
```

**MockServer:**

```bash
# Check MockServer status
curl http://localhost:1080/mockserver/status
```

**Selenium Grid:**

```bash
# Check Selenium Grid status
curl http://localhost:4444/status
```

# 🗁 Browser Debugging Ports

Browser debugging tools expose remote interfaces that allow developer tools and automation frameworks to inspect browser processes.

| Tool | Port | Transport | Purpose |
|---|---:|---|---|
| Chrome DevTools Protocol | 9222 | TCP | Remote browser debugging |
| Selenium Grid | 4444 | TCP | Remote browser automation |
| Playwright | Dynamic | TCP | Browser control and debugging |

**Chrome remote debugging example:**

```bash
google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-debug
```

Inspect available debugging targets:

```bash
curl http://127.0.0.1:9222/json
```

Remote debugging interfaces can provide extensive control over browser sessions. Bind them to loopback unless remote access is explicitly required and secured.

# 🗁 Development Tunneling Ports

Development tunneling tools expose local applications through externally reachable endpoints.

| Tool | Local Port | Purpose |
|---|---:|---|
| ngrok | Configurable | Secure public tunnel |
| Cloudflare Tunnel | Configurable | Secure application tunnel |
| localtunnel | Configurable | Local application exposure |
| SSH Port Forwarding | Configurable | Encrypted port forwarding |

The tunnel provider usually creates an outbound connection from the development machine. There is no universal inbound port for all tunneling tools.

**Example ngrok command:**

```bash
ngrok http 3000
```

**Example SSH local port forwarding:**

```bash
ssh -L 8080:127.0.0.1:3000 username@example.com
```

This forwards local port 8080 to port 3000 on the remote SSH server.

# 🗁 Docker Development Ports

Docker allows developers to publish container ports on the host machine.

**Example Docker command:**

```bash
docker run -d \
  --name web-app \
  -p 8080:80 \
  nginx
```

This maps host TCP port 8080 to container TCP port 80.

**Docker Compose example:**

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"

  api:
    build: ./api
    ports:
      - "3000:3000"

  database:
    image: postgres:latest
    environment:
      POSTGRES_PASSWORD: development-password
    ports:
      - "5432:5432"
```

For local development, prefer named volumes and non-production credentials. Avoid publishing database ports to all host interfaces unless necessary.

# 🗁 Development Port Conflicts

A port conflict occurs when another process is already listening on the requested IP address and port.

For example, starting a second application on TCP port 3000 may fail if another process already occupies it.

**Common error messages:**

```text
EADDRINUSE: address already in use
```

```text
Port 3000 is already in use.
```

```text
OSError: [Errno 98] Address already in use
```

# 🗁 Find a Process Using a Port

**Linux:**

```bash
# Find process using TCP port 3000
sudo lsof -i :3000

# Find listening process
sudo ss -ltnp 'sport = :3000'

# Find process using a port
sudo fuser -v 3000/tcp
```

**Windows PowerShell:**

```powershell
# Find process listening on port 3000
Get-NetTCPConnection -LocalPort 3000 -State Listen

# Display associated process ID
Get-NetTCPConnection -LocalPort 3000 -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess

# Find process details
Get-Process -Id <PID>
```

**Windows Command Prompt:**

```cmd
netstat -ano | findstr :3000
```

# 🗁 Stop a Process Using a Port

**Linux:**

```bash
# Find process using port 3000
sudo lsof -i :3000

# Stop a process by PID
kill <PID>

# Force termination only when necessary
kill -9 <PID>
```

**Windows PowerShell:**

```powershell
# Stop a process by PID
Stop-Process -Id <PID>

# Force termination when necessary
Stop-Process -Id <PID> -Force
```

Identify the process before terminating it. The port may belong to an important database, development tool, or system service.

# 🗁 Test Port Connectivity

**Using netcat:**

```bash
# Test local application port
nc -vz 127.0.0.1 3000

# Test a remote development server
nc -vz 192.0.2.10 8080
```

**Using curl:**

```bash
# Test HTTP service
curl -I http://localhost:3000

# Test HTTPS service
curl -I https://localhost:5001

# Display detailed connection information
curl -v http://localhost:8000
```

**Using PowerShell:**

```powershell
# Test TCP connection
Test-NetConnection -ComputerName localhost -Port 3000
```

# 🗁 Display Listening Development Ports

**Linux:**

```bash
# Display all listening TCP and UDP sockets
sudo ss -tulnp

# Display listening TCP ports
sudo ss -tlnp

# Display listening UDP ports
sudo ss -ulnp

# Find common development ports
sudo ss -tulnp | grep -E ':(3000|4200|5000|5001|5173|5500|6006|8000|8080|8888|9000|9222)\b'
```

**Windows:**

```powershell
# Display listening TCP connections
Get-NetTCPConnection -State Listen

# Filter common development ports
Get-NetTCPConnection -State Listen |
    Where-Object {
        $_.LocalPort -in @(3000,4200,5000,5001,5173,5500,6006,8000,8080,8888,9000,9222)
    }
```

# 🗁 Development Port Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Development server will not start | Port already occupied | Inspect listening sockets and process IDs |
| Browser shows connection refused | Server is stopped or listening on another address | Check application process and bind address |
| Application works locally but not remotely | Server bound to loopback | Check host binding and firewall |
| Frontend cannot call backend API | Wrong API URL or CORS configuration | Inspect browser network requests and server logs |
| Docker application is unreachable | Missing or incorrect port mapping | Inspect `docker ps` and container configuration |
| Database connection fails | Database service unavailable or credentials incorrect | Check database port and authentication |
| HTTPS development server fails | Certificate or TLS configuration issue | Inspect certificate and server configuration |
| Vite changes to another port | Default port is occupied | Use `--strictPort` if port switching is undesirable |
| WebSocket connection fails | Incorrect endpoint or reverse-proxy configuration | Inspect WebSocket URL and proxy upgrade settings |
| Remote debugging is unavailable | Debugging endpoint disabled or bound to loopback | Check browser startup arguments and endpoint |
| Jupyter interface cannot open | Wrong port or token authentication issue | Check Jupyter server output and configuration |
| API mock server returns errors | Incorrect mappings or endpoint configuration | Inspect mock server administration endpoints |

# 🗁 Development Port Selection Best Practices

* Prefer a consistent port convention across development projects.
* Use environment variables for configurable application ports.
* Avoid hardcoding ports in multiple application files.
* Document required ports in project README files.
* Keep database ports separate from frontend and backend application ports.
* Use `localhost` or `127.0.0.1` when remote access is unnecessary.
* Bind to `0.0.0.0` only when access from containers or other devices is required.
* Use HTTPS when testing features that require secure browser contexts.
* Avoid exposing development servers to untrusted networks.
* Protect remote debugging endpoints.
* Avoid running multiple applications on the same listening address and port.
* Use Docker Compose service names for container-to-container communication.
* Use reverse proxies when multiple applications need to share public HTTP/HTTPS entry points.

# 🗁 Development Ports and Localhost

`localhost` normally resolves to the local loopback address.

Common loopback addresses include:

| Address | Purpose |
|---|---|
| 127.0.0.1 | IPv4 loopback |
| ::1 | IPv6 loopback |
| localhost | Hostname commonly resolving to loopback |

**Important distinction:**

* `127.0.0.1:3000` is accessible through the local IPv4 loopback interface.
* `0.0.0.0:3000` means the application listens on all IPv4 interfaces.
* `[::1]:3000` is the IPv6 loopback endpoint.
* `[::]:3000` represents listening on all IPv6 interfaces, subject to operating-system behavior and dual-stack configuration.

A service bound only to `127.0.0.1` is generally not directly accessible from another machine or through a container's network namespace.

# 🗁 Development Port Communication Flow

A typical frontend and backend development environment may use separate application and database ports.

```mermaid
flowchart TD
    B[Browser] -->|TCP 5173| F[Vite Frontend]
    F -->|HTTP API Request| A[Backend API]
    A -->|TCP 3000| API[Express Application]
    API -->|TCP 5432| DB[PostgreSQL]
    API -->|TCP 6379| R[Redis]
```

A containerized development environment may expose application services through Docker port mappings.

```mermaid
flowchart TD
    D[Developer Browser] -->|Host TCP 8080| H[Docker Host]
    H -->|Container TCP 80| W[Web Container]
    W -->|Container Network| A[API Container]
    A -->|Container TCP 5432| P[PostgreSQL Container]
```

The examples illustrate logical communication paths. Actual port mappings and network access depend on the application and container configuration.

# 🗁 Quick Reference Commands

```bash
# Display listening TCP and UDP ports
sudo ss -tulnp

# Find a process using port 3000
sudo lsof -i :3000

# Test a development server
curl -I http://localhost:3000

# Test backend API connectivity
nc -vz localhost 8000

# Test PostgreSQL
nc -vz localhost 5432

# Test MySQL
nc -vz localhost 3306

# Test MongoDB
nc -vz localhost 27017

# Test Redis
redis-cli -h localhost -p 6379 ping

# Start a Python HTTP server
python -m http.server 8000

# Start a Vite development server
npm run dev -- --port 5173

# Start a Django development server
python manage.py runserver 8000

# Start a FastAPI development server
uvicorn main:app --reload --port 8000

# Start a Laravel development server
php artisan serve --port=8000

# Start an ASP.NET Core application
dotnet run --urls http://localhost:5000

# Test a remote TCP port
nc -vz 192.0.2.10 8080
```

# 🗁 Key Takeaways

* Port 3000 is commonly used by React, Next.js, Express, and several other frameworks.
* Vite commonly uses port 5173.
* Angular CLI commonly uses port 4200.
* Vue CLI commonly uses port 8080.
* Python, Django, FastAPI, and Laravel commonly use port 8000.
* Flask commonly uses port 5000.
* Jupyter Notebook and JupyterLab commonly use port 8888.
* Storybook commonly uses port 6006.
* ASP.NET Core commonly uses ports 5000 and 5001 for HTTP and HTTPS development endpoints.
* MySQL uses port 3306, PostgreSQL uses 5432, MongoDB uses 27017, and Redis uses 6379 by default.
* RabbitMQ commonly uses 5672, Kafka commonly uses 9092, and MQTT commonly uses 1883.
* Mail testing tools commonly use SMTP port 1025 and web interface port 8025.
* Docker port mapping connects host ports to container ports.
* Always verify the actual listening port rather than assuming a framework's default.
* Use loopback binding for local-only services and protect development interfaces from unauthorized access.
