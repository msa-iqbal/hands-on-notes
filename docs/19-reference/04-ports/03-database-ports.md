# Database Ports

Database ports are network endpoints used by database management systems (DBMSs) to accept client connections, replication traffic, administrative requests, and other database-related communication.

Knowing common database ports is essential for:

* Configuring database clients and connection strings.
* Managing firewalls and network access.
* Troubleshooting database connectivity.
* Deploying databases in Docker and Kubernetes.
* Securing database servers.
* Monitoring database services.

# 🗁 Common Database Ports

The following table lists commonly encountered database ports. These are default or conventional ports; administrators can configure many database services to use different ports.

| Database / Service | Default Port | Protocol | Description |
|---|---:|---|---|
| PostgreSQL | 5432 | TCP | Relational database server |
| MySQL | 3306 | TCP | Relational database server |
| MariaDB | 3306 | TCP | MySQL-compatible relational database |
| Microsoft SQL Server | 1433 | TCP | SQL Server Database Engine |
| Microsoft SQL Server Browser | 1434 | UDP | SQL Server instance discovery |
| Oracle Database | 1521 | TCP | Oracle database listener |
| MongoDB | 27017 | TCP | Document database |
| MongoDB Shard Server | 27018 | TCP | Conventional shard-server port |
| MongoDB Config Server | 27019 | TCP | Conventional config-server port |
| Redis | 6379 | TCP | In-memory data store |
| Valkey | 6379 | TCP | Redis-compatible data store |
| Elasticsearch | 9200 | TCP | HTTP API |
| Elasticsearch Transport | 9300 | TCP | Node-to-node communication |
| OpenSearch | 9200 | TCP | HTTP API |
| OpenSearch Transport | 9300 | TCP | Node-to-node communication |
| Apache Cassandra | 9042 | TCP | Native client protocol |
| Cassandra Internode | 7000 | TCP | Node-to-node communication |
| Cassandra Internode TLS | 7001 | TCP | Encrypted node-to-node communication |
| Apache CouchDB | 5984 | TCP | HTTP API |
| CouchDB HTTPS | 6984 | TCP | HTTPS API, when configured |
| Neo4j Bolt | 7687 | TCP | Bolt protocol |
| Neo4j HTTP | 7474 | TCP | HTTP interface |
| Neo4j HTTPS | 7473 | TCP | HTTPS interface |
| InfluxDB | 8086 | TCP | HTTP API |
| Memcached | 11211 | TCP / UDP | Distributed memory caching |
| ClickHouse HTTP | 8123 | TCP | HTTP interface |
| ClickHouse Native | 9000 | TCP | Native client protocol |
| Firebird | 3050 | TCP | Database server |
| IBM Db2 | 50000 | TCP | Common database service port |
| CockroachDB SQL | 26257 | TCP | SQL client and inter-node communication |
| CockroachDB HTTP | 8080 | TCP | Administrative web interface |

# 🗁 PostgreSQL — Port 5432

PostgreSQL uses TCP port `5432` by default for client connections.

**Connection string:**

```text
postgresql://username:password@hostname:5432/database_name
```

**Check connectivity:**

```bash
nc -zv localhost 5432
```

**Connect using psql:**

```bash
psql -h localhost -p 5432 -U username -d database_name
```

**Check the listening port:**

```bash
sudo ss -lntp | grep 5432
```

**PostgreSQL configuration:**

```ini
# postgresql.conf
port = 5432
listen_addresses = 'localhost'
```

The `listen_addresses` setting controls which network interfaces accept connections. Remote access also requires appropriate client authentication rules in `pg_hba.conf`.

# 🗁 MySQL and MariaDB — Port 3306

MySQL and MariaDB commonly use TCP port `3306`.

**Connection string:**

```text
mysql://username:password@hostname:3306/database_name
```

**Connect using MySQL client:**

```bash
mysql -h localhost -P 3306 -u username -p
```

**Check connectivity:**

```bash
nc -zv localhost 3306
```

**Check the listening port:**

```bash
sudo ss -lntp | grep 3306
```

**MySQL configuration example:**

```ini
[mysqld]
port = 3306
bind-address = 127.0.0.1
```

MariaDB uses similar configuration options, although configuration file locations and included configuration directories vary by distribution.

# 🗁 Microsoft SQL Server — Port 1433

Microsoft SQL Server commonly uses TCP port `1433` for the Database Engine when configured with a static default port.

**Connection string:**

```text
Server=hostname,1433;Database=database_name;User Id=username;Password=password;
```

**Check connectivity:**

```bash
nc -zv hostname 1433
```

**PowerShell connectivity test:**

```powershell
Test-NetConnection -ComputerName hostname -Port 1433
```

**SQL Server Browser — UDP 1434**

SQL Server Browser helps clients discover named SQL Server instances and their configured ports.

Important distinctions:

* TCP `1433` is the conventional default instance port.
* Named instances can use dynamic or explicitly configured ports.
* UDP `1434` is used by SQL Server Browser discovery.
* A named instance configured with a static port may not need SQL Server Browser.

# 🗁 Oracle Database — Port 1521

Oracle Database commonly uses TCP port `1521` for its listener.

**Connection string using a service name:**

```text
username/password@//hostname:1521/service_name
```

**Check connectivity:**

```bash
nc -zv hostname 1521
```

**Check listener status:**

```bash
lsnrctl status
```

**Listener configuration example:**

```text
(ADDRESS =
  (PROTOCOL = TCP)
  (HOST = hostname)
  (PORT = 1521)
)
```

Oracle installations can use other listener ports. Always verify the configured listener endpoint.

# 🗁 MongoDB — Port 27017

MongoDB uses TCP port `27017` by default for client connections.

**Connection string:**

```text
mongodb://username:password@hostname:27017/database_name
```

**Connect using mongosh:**

```bash
mongosh "mongodb://hostname:27017"
```

**Check connectivity:**

```bash
nc -zv hostname 27017
```

**MongoDB configuration example:**

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

Additional conventional MongoDB ports include:

| Port | Common Purpose |
|---:|---|
| 27017 | Default MongoDB server |
| 27018 | Shard server |
| 27019 | Config server |

These additional ports depend on the deployment configuration and are not mandatory for every MongoDB installation.

# 🗁 Redis and Valkey — Port 6379

Redis and Valkey commonly use TCP port `6379`.

**Connect using redis-cli:**

```bash
redis-cli -h localhost -p 6379
```

**Check connectivity:**

```bash
nc -zv localhost 6379
```

**Check service response:**

```bash
redis-cli -h localhost -p 6379 PING
```

Expected response:

```text
PONG
```

**Configuration example:**

```ini
port 6379
bind 127.0.0.1
```

Redis-compatible services may also use TLS-enabled ports or other configured endpoints.

# 🗁 Elasticsearch and OpenSearch — Ports 9200 and 9300

Elasticsearch and OpenSearch commonly expose two distinct communication endpoints.

| Port | Protocol | Purpose |
|---:|---|---|
| 9200 | TCP | HTTP API for clients and administration |
| 9300 | TCP | Internal transport between cluster nodes |

**Check HTTP API:**

```bash
curl http://localhost:9200
```

**Check connectivity:**

```bash
nc -zv localhost 9200
nc -zv localhost 9300
```

The transport port is generally intended for cluster communication, not ordinary application clients.

# 🗁 Apache Cassandra — Ports 9042, 7000 and 7001

Cassandra uses different ports for client access and internal cluster communication.

| Port | Protocol | Purpose |
|---:|---|---|
| 9042 | TCP | Native client protocol |
| 7000 | TCP | Internode communication |
| 7001 | TCP | TLS-enabled internode communication |
| 7199 | TCP | JMX monitoring and management |

**Connect using cqlsh:**

```bash
cqlsh hostname 9042
```

**Check client connectivity:**

```bash
nc -zv hostname 9042
```

**Check node status:**

```bash
nodetool status
```

Cassandra deployments may use different settings for internode encryption and client authentication.

# 🗁 Apache CouchDB — Ports 5984 and 6984

CouchDB exposes an HTTP API.

| Port | Protocol | Purpose |
|---:|---|---|
| 5984 | TCP | HTTP API |
| 6984 | TCP | Conventional HTTPS API port |

**Check CouchDB:**

```bash
curl http://localhost:5984/
```

**Check connectivity:**

```bash
nc -zv localhost 5984
```

The HTTPS endpoint requires appropriate TLS configuration.

# 🗁 Neo4j — Ports 7474, 7473 and 7687

Neo4j provides HTTP, HTTPS, and Bolt endpoints.

| Port | Protocol | Purpose |
|---:|---|---|
| 7474 | TCP | HTTP interface |
| 7473 | TCP | HTTPS interface |
| 7687 | TCP | Bolt protocol |

**Check HTTP endpoint:**

```bash
curl http://localhost:7474
```

**Check Bolt connectivity:**

```bash
nc -zv localhost 7687
```

Applications commonly use the Bolt protocol for database communication.

# 🗁 InfluxDB — Port 8086

InfluxDB commonly uses TCP port `8086` for its HTTP API.

**Check API:**

```bash
curl http://localhost:8086/health
```

**Check connectivity:**

```bash
nc -zv localhost 8086
```

InfluxDB versions and deployments can differ in authentication, API endpoints, and configuration.

# 🗁 Memcached — Port 11211

Memcached commonly listens on TCP port `11211`. UDP support may also be enabled depending on the version and configuration.

**Check connectivity:**

```bash
nc -zv localhost 11211
```

**Check service response:**

```bash
printf "version\r\n" | nc localhost 11211
```

**Example configuration:**

```bash
memcached -p 11211 -l 127.0.0.1
```

For network-facing deployments, restrict access to trusted application hosts and disable unnecessary protocol support.

# 🗁 ClickHouse — Ports 8123 and 9000

ClickHouse commonly provides separate HTTP and native protocol interfaces.

| Port | Protocol | Purpose |
|---:|---|---|
| 8123 | TCP | HTTP interface |
| 9000 | TCP | Native client protocol |
| 9009 | TCP | Interserver communication |

**Check HTTP endpoint:**

```bash
curl http://localhost:8123/ping
```

**Check native port:**

```bash
nc -zv localhost 9000
```

The native protocol is commonly used by ClickHouse clients, while the HTTP interface supports HTTP-based integrations.

# 🗁 Firebird — Port 3050

Firebird commonly uses TCP port `3050`.

**Check connectivity:**

```bash
nc -zv hostname 3050
```

**Example connection string:**

```text
hostname/3050:/path/to/database.fdb
```

Firebird connection syntax and authentication depend on the client library and server configuration.

# 🗁 IBM Db2 — Port 50000

IBM Db2 commonly uses TCP port `50000` for database connections, although the configured service port may differ.

**Check connectivity:**

```bash
nc -zv hostname 50000
```

**Example connection string:**

```text
DATABASE=database_name;HOSTNAME=hostname;PORT=50000;PROTOCOL=TCP;UID=username;PWD=password;
```

Verify the configured database service port before creating firewall rules or client connections.

# 🗁 CockroachDB — Ports 26257 and 8080

CockroachDB commonly uses TCP port `26257` for SQL connections and port `8080` for its administrative HTTP interface.

| Port | Protocol | Purpose |
|---:|---|---|
| 26257 | TCP | SQL client connections and inter-node communication |
| 8080 | TCP | Administrative web interface |

**Connect using PostgreSQL-compatible client tools:**

```bash
psql -h localhost -p 26257 -U username -d database_name
```

**Check administrative interface:**

```bash
curl http://localhost:8080
```

CockroachDB commonly uses TLS for production SQL connections. Configure certificates and client authentication according to the deployment requirements.

# 🗁 Database Port Categories

Database communication ports can be grouped by their operational purpose.

| Category | Examples | Purpose |
|---|---|---|
| Client connections | 3306, 5432, 1433, 1521 | Application-to-database communication |
| Database HTTP APIs | 5984, 8086, 8123, 9200 | HTTP-based database access |
| Cluster communication | 7000, 7001, 9009, 9300 | Internal node communication |
| Database discovery | UDP 1434 | SQL Server instance discovery |
| Monitoring and management | 7199, 8080 | Administrative and monitoring interfaces |
| Caching | 6379, 11211 | In-memory data access |

# 🗁 Checking Database Ports on Linux

Linux provides several utilities for identifying listening database ports and testing connectivity.

**List all listening TCP ports:**

```bash
sudo ss -lntp
```

**List all listening UDP ports:**

```bash
sudo ss -lnup
```

**Search for common database ports:**

```bash
sudo ss -lntup | grep -E ':(1433|1521|27017|3306|5432|6379|9200|11211)\b'
```

**Identify the process using a port:**

```bash
sudo lsof -i :5432
```

**Alternative using fuser:**

```bash
sudo fuser -v 5432/tcp
```

**Check a remote TCP port:**

```bash
nc -zv database.example.com 5432
```

**Test with Bash TCP support:**

```bash
timeout 3 bash -c '</dev/tcp/localhost/5432' \
  && echo "Port is reachable" \
  || echo "Port is unavailable"
```

A successful TCP connection confirms that the endpoint accepted the connection. It does not prove that database authentication, permissions, or SQL queries will work.

# 🗁 Checking Database Ports on Windows

Use PowerShell to inspect listening endpoints and test remote connectivity.

**List listening TCP ports:**

```powershell
Get-NetTCPConnection -State Listen
```

**Filter common database ports:**

```powershell
$ports = 1433, 1521, 27017, 3306, 5432, 6379, 9200, 11211

Get-NetTCPConnection -State Listen |
    Where-Object { $_.LocalPort -in $ports }
```

**Test a remote database port:**

```powershell
Test-NetConnection -ComputerName database.example.com -Port 5432
```

**Find a process using a port:**

```powershell
Get-NetTCPConnection -LocalPort 5432 |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

**Find the process name:**

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the process ID returned by the previous command.

# 🗁 Testing Database Ports with Netcat

Netcat (`nc`) is useful for testing whether a remote TCP endpoint is reachable.

**Basic syntax:**

```bash
nc -zv <hostname> <port>
```

**Examples:**

```bash
nc -zv db.example.com 5432
nc -zv db.example.com 3306
nc -zv db.example.com 1433
nc -zv db.example.com 27017
```

**Test multiple ports:**

```bash
for port in 3306 5432 1433 1521 27017 6379; do
    nc -zvw3 db.example.com "$port"
done
```

Options:

| Option | Description |
|---|---|
| `-z` | Scan for listening services without sending application data |
| `-v` | Verbose output |
| `-w3` | Set a timeout of three seconds |

Netcat options can vary between OpenBSD, GNU, and Ncat implementations.

# 🗁 Database Firewall Configuration

Database ports should be accessible only to authorized application servers, administrators, and monitoring systems.

**UFW — Allow PostgreSQL:**

```bash
sudo ufw allow from 192.168.1.100 to any port 5432 proto tcp
```

**UFW — Allow MySQL:**

```bash
sudo ufw allow from 192.168.1.100 to any port 3306 proto tcp
```

**UFW — Allow MongoDB:**

```bash
sudo ufw allow from 192.168.1.100 to any port 27017 proto tcp
```

**UFW — Allow SQL Server:**

```bash
sudo ufw allow from 192.168.1.100 to any port 1433 proto tcp
```

**List firewall rules:**

```bash
sudo ufw status numbered
```

**Remove a rule:**

```bash
sudo ufw delete <rule-number>
```

Replace the example IP address with the actual trusted application-server address.

For production systems, avoid exposing database ports directly to the public internet. Prefer private networks, VPNs, controlled network segments, and source-restricted firewall policies.

# 🗁 Docker Database Port Mapping

Docker allows database containers to expose ports to the host using port publishing.

**PostgreSQL:**

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=change_me \
  -p 5432:5432 \
  postgres:latest
```

**MySQL:**

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=change_me \
  -p 3306:3306 \
  mysql:latest
```

**MongoDB:**

```bash
docker run -d \
  --name mongodb-db \
  -p 27017:27017 \
  mongo:latest
```

**Port mapping syntax:**

```text
HOST_PORT:CONTAINER_PORT
```

For example:

```bash
-p 15432:5432
```

This maps host port `15432` to container port `5432`.

**Inspect published ports:**

```bash
docker ps
```

**Inspect a specific container:**

```bash
docker port postgres-db
```

**Bind a published port to localhost only:**

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=change_me \
  -p 127.0.0.1:5432:5432 \
  postgres:latest
```

Binding to `127.0.0.1` restricts host-published access to the local machine. It does not replace appropriate container network and host security controls.

# 🗁 Database Ports in Docker Compose

A Compose service can publish database ports using the `ports` property.

**Example: PostgreSQL**

```yaml
services:
  database:
    image: postgres:latest
    container_name: postgres-db
    environment:
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: change_me
      POSTGRES_DB: app_db
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Example: MySQL**

```yaml
services:
  database:
    image: mysql:latest
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: change_me
      MYSQL_DATABASE: app_db
      MYSQL_USER: app_user
      MYSQL_PASSWORD: change_me
    ports:
      - "127.0.0.1:3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

When an application and database share a Docker network, the application can usually connect using the database service name and container port. Publishing the database port to the host is not necessary for container-to-container communication.

# 🗁 Database Ports in Kubernetes

Kubernetes Services expose database workloads inside or outside a cluster.

**Example: PostgreSQL ClusterIP Service**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - name: postgres
      protocol: TCP
      port: 5432
      targetPort: 5432
```

Applications in the same cluster can connect through the service DNS name:

```text
postgres.default.svc.cluster.local:5432
```

**Inspect services:**

```bash
kubectl get services
```

**Inspect endpoints:**

```bash
kubectl get endpoints postgres
```

**Forward a database port locally:**

```bash
kubectl port-forward service/postgres 5432:5432
```

**Test the forwarded port:**

```bash
nc -zv localhost 5432
```

A `ClusterIP` Service is normally suitable for internal database access. Avoid exposing database services through public LoadBalancer or NodePort endpoints unless there is a well-defined security requirement and appropriate access control.

# 🗁 Database Port Troubleshooting

Database connectivity failures can originate from the database process, network configuration, firewall rules, routing, authentication, or TLS configuration.

**Common symptoms and possible causes:**

| Symptom | Possible Cause | Investigation |
|---|---|---|
| Connection refused | No service listening on the destination port | Check database service status and listening sockets |
| Connection timed out | Firewall, routing, or network filtering | Check network path and firewall rules |
| Host not found | DNS resolution failure | Check DNS records and hostname |
| Authentication failed | Invalid credentials or authentication policy | Verify credentials and database authentication configuration |
| TLS handshake failure | Certificate or TLS configuration problem | Verify certificates, protocol settings, and client configuration |
| Connection works locally but not remotely | Bind address or firewall restriction | Inspect listening interfaces and access rules |
| Too many connections | Database connection limit reached | Inspect active sessions and connection-pool settings |
| Intermittent connection failures | Network instability or resource exhaustion | Inspect logs, network metrics, and server resources |

**Troubleshooting workflow:**

```mermaid
flowchart TD
    A["Application cannot connect to database"] --> B["Check hostname and DNS"]
    B --> C["Test TCP port connectivity"]
    C --> D{"Port reachable?"}
    D -->|No| E["Inspect routing, firewall and listening address"]
    E --> F["Verify database service status"]
    F --> C
    D -->|Yes| G["Test database client connection"]
    G --> H{"Authentication successful?"}
    H -->|No| I["Check credentials and authentication rules"]
    H -->|Yes| J["Check database permissions and query access"]
    I --> G
    J --> K["Verify application connection configuration"]
```

**Check database service status on Linux:**

```bash
sudo systemctl status postgresql
sudo systemctl status mysql
sudo systemctl status mariadb
sudo systemctl status mongod
```

Service names vary by operating system, package, and installation method.

**Inspect database logs:**

```bash
sudo journalctl -u postgresql -n 100 --no-pager
```

For other database systems, replace `postgresql` with the appropriate service name.

# 🗁 Database Port Security Best Practices

Database ports provide direct access to valuable application and business data. Their exposure should be carefully controlled.

1. **Restrict source addresses:** Allow connections only from trusted application servers, administration hosts, and monitoring systems.
2. **Avoid public exposure:** Keep database services on private networks whenever possible.
3. **Use encryption:** Enable TLS for client connections and secure cluster communication where supported.
4. **Use strong authentication:** Avoid default credentials and shared administrative accounts.
5. **Apply least privilege:** Give application accounts only the database permissions they require.
6. **Protect administrative endpoints:** Restrict monitoring dashboards, database management interfaces, and cluster transport ports.
7. **Monitor connection activity:** Review authentication failures, unusual connection patterns, and unexpected listening services.
8. **Keep software updated:** Apply security patches to database engines, client libraries, and operating systems.
9. **Avoid unnecessary port publishing:** Do not expose container ports to the host unless external access is required.
10. **Document custom ports:** Maintain an inventory of non-default ports, firewall rules, and service ownership.
11. **Use connection pooling:** Manage application connection counts to avoid exhausting database resources.
12. **Rotate credentials:** Establish controlled credential rotation and secret-management practices.

# 🗁 Quick Reference

| Database | Default Port | Protocol |
|---|---:|---|
| PostgreSQL | 5432 | TCP |
| MySQL | 3306 | TCP |
| MariaDB | 3306 | TCP |
| Microsoft SQL Server | 1433 | TCP |
| SQL Server Browser | 1434 | UDP |
| Oracle Database | 1521 | TCP |
| MongoDB | 27017 | TCP |
| Redis | 6379 | TCP |
| Valkey | 6379 | TCP |
| Elasticsearch | 9200 | TCP |
| Elasticsearch Transport | 9300 | TCP |
| OpenSearch | 9200 | TCP |
| Cassandra | 9042 | TCP |
| Cassandra Internode | 7000 | TCP |
| CouchDB | 5984 | TCP |
| Neo4j Bolt | 7687 | TCP |
| InfluxDB | 8086 | TCP |
| Memcached | 11211 | TCP / UDP |
| ClickHouse HTTP | 8123 | TCP |
| ClickHouse Native | 9000 | TCP |
| Firebird | 3050 | TCP |
| IBM Db2 | 50000 | TCP |
| CockroachDB | 26257 | TCP |

# 🗁 Important Notes

* A default port is a convention, not a guarantee that a database service is listening there.
* Database administrators can change ports through server configuration.
* A database may use multiple ports for client access, cluster communication, monitoring, and administration.
* TCP and UDP are different transport protocols; a firewall rule for one does not automatically permit the other.
* A successful port test confirms network-level reachability, not successful database authentication or application functionality.
* Always verify the actual listening address and port before changing firewall policies.
* Check the official documentation for the specific database version and deployment architecture before opening additional ports.
