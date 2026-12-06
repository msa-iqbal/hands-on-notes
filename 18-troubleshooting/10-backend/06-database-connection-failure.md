# Backend Database Connection Failure

A backend database connection failure occurs when an application cannot establish or maintain communication with its configured database server.

Backend applications commonly depend on databases to store and retrieve application data, manage user accounts, process transactions, and maintain application state.

A database connection failure can prevent the entire application from functioning correctly or affect only specific operations.

Common symptoms include:

* Application startup fails because the database is unreachable.
* API requests return HTTP `500 Internal Server Error`.
* Database queries fail with connection-related exceptions.
* Application logs report connection timeouts or refused connections.
* Background jobs cannot read or write database records.
* Database connection pools become exhausted.
* Applications work locally but fail in production.
* Database connections are repeatedly established and disconnected.

Common causes include:

* Database service is stopped.
* Incorrect database hostname or IP address.
* Incorrect database port.
* Invalid username or password.
* Database server is unreachable.
* Firewall blocks database traffic.
* Database does not accept remote connections.
* Incorrect connection string.
* DNS resolution failure.
* TLS or certificate configuration problems.
* Connection pool exhaustion.
* Database server resource exhaustion.
* Docker or Kubernetes networking problems.

The objective is to identify the failing connection layer, restore database connectivity, and verify that the backend can reliably execute database operations.

# 🗁 Understand the Database Connection Lifecycle

A backend application generally follows this process when connecting to a database:

```mermaid id="d6n1qv"
flowchart TD
    A["Backend Application Starts"] --> B["Load Database Configuration"]
    B --> C["Resolve Database Hostname"]
    C --> D["Establish Network Connection"]
    D --> E{"Database Reachable?"}
    E -->|No| F["Connection Error"]
    E -->|Yes| G["Authenticate Database User"]
    G --> H{"Authentication Successful?"}
    H -->|No| I["Authentication Error"]
    H -->|Yes| J["Initialize Database Session"]
    J --> K["Execute Database Query"]
    K --> L{"Query Successful?"}
    L -->|No| M["Database Operation Error"]
    L -->|Yes| N["Return Query Result"]
    N --> O["Connection Reused or Released"]
```

A database connection involves several independent components:

* Application configuration.
* DNS resolution.
* Network connectivity.
* Database listener.
* Authentication.
* Database permissions.
* Connection pool.
* Query execution.

A failure in any of these components can prevent successful database communication.

# 🗁 Step 1: Identify the Database Connection Error

Start by inspecting the backend application's error message and logs.

Common database connection errors include:

**PostgreSQL**

```text
ECONNREFUSED
Connection refused
```

```text
could not connect to server:
Connection timed out
```

```text
password authentication failed for user
```

**MySQL**

```text
ERROR 2002 (HY000):
Can't connect to local MySQL server
```

```text
ERROR 1045 (28000):
Access denied for user
```

**MongoDB**

```text
MongoServerSelectionError:
Server selection timed out
```

```text
MongoServerError:
Authentication failed
```

Identify:

* Database engine.
* Database hostname.
* Database port.
* Database name.
* Application environment.
* Connection error type.
* Error timestamp.
* Whether the problem is intermittent or permanent.

Do not assume every connection failure is caused by incorrect credentials. First determine whether the database server is reachable.

# 🗁 Step 2: Check Database Service Status

Verify that the database server is running.

For PostgreSQL:

```bash
sudo systemctl status postgresql
```

For MySQL:

```bash
sudo systemctl status mysql
```

For MariaDB:

```bash
sudo systemctl status mariadb
```

For MongoDB:

```bash
sudo systemctl status mongod
```

If the service is stopped, inspect its logs before restarting it.

Example:

```bash
sudo journalctl -u postgresql -n 100
```

For MySQL:

```bash
sudo journalctl -u mysql -n 100
```

Start the service if it is stopped and the underlying issue has been addressed:

```bash
sudo systemctl start postgresql
```

Enable automatic startup when appropriate:

```bash
sudo systemctl enable postgresql
```

Verify again:

```bash
sudo systemctl is-active postgresql
```

A running database service does not necessarily mean that it is accepting connections. Continue with listener and connectivity checks.

# 🗁 Step 3: Verify Database Hostname and Port

Check the database connection configuration used by the backend.

Common default ports:

| Database | Default port |
|---|---:|
| PostgreSQL | `5432` |
| MySQL | `3306` |
| MariaDB | `3306` |
| MongoDB | `27017` |
| Microsoft SQL Server | `1433` |
| Redis | `6379` |

Example PostgreSQL connection string:

```text
postgresql://app_user:password@localhost:5432/app_database
```

Example MySQL connection string:

```text
mysql://app_user:password@localhost:3306/app_database
```

Example MongoDB connection string:

```text
mongodb://app_user:password@localhost:27017/app_database
```

Verify:

* Hostname is correct.
* Port matches the database listener.
* Database name exists.
* Username is correct.
* Connection string uses the correct scheme.
* No accidental whitespace or malformed characters exist.

Remember that `localhost` refers to the network namespace of the application process.

For example, if the backend runs inside Docker, `localhost` normally refers to the backend container itself, not the database container or host machine.

# 🗁 Step 4: Check Whether the Database Is Listening

A database service may be running without listening on the expected network interface or port.

Check PostgreSQL:

```bash
sudo ss -lntp | grep 5432
```

Check MySQL:

```bash
sudo ss -lntp | grep 3306
```

Check MongoDB:

```bash
sudo ss -lntp | grep 27017
```

Example output:

```text
LISTEN 0 244 127.0.0.1:5432 0.0.0.0:*
```

This indicates that the database is listening on the loopback interface.

If the backend runs on another machine or container, a loopback-only listener will not accept connections from that remote network location.

Check the database configuration and listening interface.

For PostgreSQL:

```bash
sudo -u postgres psql -c "SHOW listen_addresses;"
```

For MySQL:

```bash
sudo mysql -e "SHOW VARIABLES LIKE 'bind_address';"
```

Configure remote listening only when required and restrict access to trusted network interfaces.

# 🗁 Step 5: Test Network Connectivity

Check whether the backend host can reach the database server.

Test DNS resolution:

```bash
getent hosts db.example.internal
```

Test the database port:

```bash
nc -vz db.example.internal 5432
```

For MySQL:

```bash
nc -vz db.example.internal 3306
```

For MongoDB:

```bash
nc -vz db.example.internal 27017
```

Possible results:

| Result | Meaning |
|---|---|
| Connection succeeded | TCP connection was established |
| Connection refused | Host is reachable, but the port is not accepting connections |
| Connection timed out | Network filtering, routing, or an unreachable host may be involved |
| Name resolution failed | DNS or hostname configuration problem |

A successful TCP connection confirms basic network reachability, not database authentication or query permissions.

# 🗁 Step 6: Check Firewall Rules

Firewall rules may block traffic between the backend and database server.

On Ubuntu, inspect UFW:

```bash
sudo ufw status verbose
```

For PostgreSQL, allow the backend host to connect to port `5432`:

```bash
sudo ufw allow from 192.168.1.50 to any port 5432 proto tcp
```

For MySQL:

```bash
sudo ufw allow from 192.168.1.50 to any port 3306 proto tcp
```

Replace `192.168.1.50` with the actual backend host address.

For systems using firewalld:

```bash
sudo firewall-cmd --list-all
```

Inspect cloud security groups, network ACLs, and infrastructure firewall policies when the database is hosted remotely.

Prefer restricting database access to the backend application's trusted network or security group rather than exposing database ports publicly.

# 🗁 Step 7: Verify Database Credentials

Incorrect credentials can prevent an otherwise healthy application from connecting.

Test PostgreSQL authentication:

```bash
psql -h db.example.internal \
     -p 5432 \
     -U app_user \
     -d app_database
```

Test MySQL authentication:

```bash
mysql -h db.example.internal \
      -P 3306 \
      -u app_user \
      -p app_database
```

Test MongoDB authentication:

```bash
mongosh "mongodb://db.example.internal:27017/app_database" \
  --username app_user \
  --password
```

Enter passwords interactively rather than placing them directly in shell commands.

Verify:

* Username.
* Password.
* Authentication database.
* Password rotation status.
* Credential source.
* Secret-manager configuration.
* Environment-specific credentials.

For MongoDB, the authentication database may differ from the application database.

For PostgreSQL and MySQL, also verify that the account is permitted to connect from the backend host.

# 🗁 Step 8: Check Database Access Permissions

A successful login does not guarantee that the application has sufficient privileges.

For PostgreSQL, inspect role information:

```sql
\du
```

Inspect database privileges:

```sql
\l
```

Grant required database access:

```sql
GRANT CONNECT ON DATABASE app_database TO app_user;
```

After connecting to the application database, grant required schema and table privileges according to the application's needs.

For MySQL, inspect grants:

```sql
SHOW GRANTS FOR 'app_user'@'192.168.1.50';
```

Grant required privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON app_database.*
TO 'app_user'@'192.168.1.50';
```

Apply privilege changes only after confirming the application's required operations.

Avoid granting unrestricted administrative privileges to an application account.

# 🗁 Step 9: Check PostgreSQL Remote Connection Configuration

PostgreSQL uses `listen_addresses` and `pg_hba.conf` to control connection access.

Inspect the active configuration paths:

```bash
sudo -u postgres psql -c "SHOW config_file;"
```

```bash
sudo -u postgres psql -c "SHOW hba_file;"
```

Inspect listening configuration:

```bash
sudo -u postgres psql -c "SHOW listen_addresses;"
```

Example configuration:

```conf
listen_addresses = 'localhost,192.168.1.10'
```

An example `pg_hba.conf` entry allowing a specific backend host:

```conf
host    app_database    app_user    192.168.1.50/32    scram-sha-256
```

The address should match the actual source address observed by PostgreSQL.

Validate configuration:

```bash
sudo -u postgres psql -c "SELECT pg_reload_conf();"
```

If a setting requires a service restart rather than a reload, perform the restart according to the maintenance procedure.

Inspect PostgreSQL logs if authentication or connection attempts still fail.

# 🗁 Step 10: Check MySQL Remote Connection Configuration

MySQL may listen only on the loopback interface.

Inspect the current bind address:

```sql
SHOW VARIABLES LIKE 'bind_address';
```

Inspect the active port:

```sql
SHOW VARIABLES LIKE 'port';
```

A remote-access configuration may use a specific private interface:

```ini
[mysqld]
bind-address = 192.168.1.10
port = 3306
```

The exact configuration file depends on the operating system and MySQL installation.

Restart MySQL after changing a setting that requires a restart:

```bash
sudo systemctl restart mysql
```

Verify the listener:

```bash
sudo ss -lntp | grep 3306
```

Check whether the database account is permitted to connect from the backend host:

```sql
SELECT user, host
FROM mysql.user
WHERE user = 'app_user';
```

Avoid using unrestricted host patterns when a specific backend network address can be configured.

# 🗁 Step 11: Check DNS Resolution

A backend may fail to connect when the database hostname cannot be resolved.

Test the hostname:

```bash
getent hosts db.example.internal
```

Use DNS diagnostic tools when available:

```bash
nslookup db.example.internal
```

Or:

```bash
dig db.example.internal
```

Check:

* DNS record exists.
* DNS server is reachable.
* Record points to the correct address.
* Search domains are configured correctly.
* Container DNS configuration is correct.
* The application uses the intended hostname.

If the database hostname resolves to an outdated IP address, correct the DNS record or application configuration.

Avoid hardcoding database IP addresses as a permanent replacement for a properly managed DNS configuration.

# 🗁 Step 12: Check TLS and SSL Configuration

Remote database connections may require encrypted communication.

TLS-related problems include:

* Invalid server certificate.
* Expired certificate.
* Untrusted certificate authority.
* Incorrect hostname verification.
* Client certificate missing.
* TLS version mismatch.
* Incorrect SSL mode.

For PostgreSQL, inspect the connection configuration.

An example connection string:

```text
postgresql://app_user@db.example.internal:5432/app_database?sslmode=verify-full
```

For MySQL, inspect the client SSL settings:

```bash
mysql --ssl-mode=VERIFY_IDENTITY \
      -h db.example.internal \
      -P 3306 \
      -u app_user \
      -p app_database
```

Verify:

* Certificate validity.
* Certificate hostname.
* Trusted certificate authority.
* Database TLS configuration.
* Client TLS configuration.
* Certificate file permissions.

Do not disable certificate verification as a permanent workaround for TLS problems.

# 🗁 Step 13: Check Connection Pool Exhaustion

Backend applications often maintain a pool of reusable database connections.

Connection pool exhaustion occurs when all available connections are occupied and new operations cannot acquire a connection.

Common causes:

* Connections are not released.
* Long-running transactions.
* Slow database queries.
* Excessive concurrent requests.
* Pool size is too small.
* Too many application instances.
* Background workers consume all available connections.

For PostgreSQL, inspect active sessions:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

Inspect session details:

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    wait_event_type,
    wait_event,
    query_start
FROM pg_stat_activity
ORDER BY query_start;
```

For MySQL:

```sql
SHOW PROCESSLIST;
```

Inspect connection limits:

```sql
SHOW VARIABLES LIKE 'max_connections';
```

Review application connection pool settings.

Example Node.js configuration using a PostgreSQL pool:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT || 5432),
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});
```

Release checked-out connections in a `finally` block:

```javascript
const client = await pool.connect();

try {
    const result = await client.query(
        "SELECT NOW()"
    );

    console.log(result.rows);
} finally {
    client.release();
}
```

When using multiple application instances, consider the combined maximum pool size across all instances. It should remain within the database's connection capacity.

# 🗁 Step 14: Check Docker Database Networking

When the backend and database run in separate Docker containers, they should communicate through an appropriate Docker network.

Inspect running containers:

```bash
docker ps
```

List Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect app-network
```

Example Docker Compose configuration:

```yaml
services:
  backend:
    build: .
    environment:
      DB_HOST: database
      DB_PORT: 5432
      DB_NAME: app_database
      DB_USER: app_user
      DB_PASSWORD: ${DB_PASSWORD}
    depends_on:
      database:
        condition: service_healthy

  database:
    image: postgres:17
    environment:
      POSTGRES_DB: app_database
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app_user -d app_database"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

In this example, the backend connects using the service name `database`, not `localhost`.

Inspect container logs:

```bash
docker logs backend-container
```

```bash
docker logs database-container
```

Check whether the database health check succeeds:

```bash
docker inspect database-container \
  --format='{{json .State.Health}}'
```

`depends_on` alone does not guarantee database readiness unless an appropriate health condition is configured and supported by the Compose implementation.

The application should still implement connection retries or startup readiness handling.

# 🗁 Step 15: Check Kubernetes Database Connectivity

In Kubernetes, database connectivity may fail because of incorrect service names, namespaces, DNS, network policies, or service endpoints.

Inspect application Pods:

```bash
kubectl get pods
```

Inspect Services:

```bash
kubectl get services
```

Inspect endpoints:

```bash
kubectl get endpoints
```

For newer Kubernetes environments, EndpointSlices can also be inspected:

```bash
kubectl get endpointslices
```

Inspect the backend Pod:

```bash
kubectl describe pod backend-pod
```

Test DNS from the backend container:

```bash
kubectl exec -it backend-pod -- \
  getent hosts database-service
```

Test the database port:

```bash
kubectl exec -it backend-pod -- \
  nc -vz database-service 5432
```

Check:

* Database Service name.
* Namespace.
* Service port.
* Target port.
* Endpoint readiness.
* Network policies.
* DNS resolution.
* Secret and ConfigMap values.
* Database Pod health.

If the database is outside the Kubernetes cluster, verify the external address, routing, firewall, and TLS configuration.

# 🗁 Step 16: Inspect Database Resource Availability

A database may reject new connections or respond slowly when system resources are exhausted.

Check memory:

```bash
free -h
```

Check CPU:

```bash
top
```

Check disk capacity:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Inspect database process usage:

```bash
ps aux --sort=-%mem | head
```

Check database logs:

```bash
sudo journalctl -u postgresql -n 200
```

Investigate:

* Memory exhaustion.
* High CPU usage.
* Disk space exhaustion.
* Inode exhaustion.
* Excessive database connections.
* Long-running transactions.
* Storage latency.
* Database recovery or crash events.

A full disk can prevent database writes, WAL generation, temporary-file creation, or normal database operation.

Resolve the underlying resource problem before attempting repeated restarts.

# 🗁 Step 17: Review Backend Connection Configuration

Inspect the configuration loaded by the backend application.

Example environment variables:

```env
DB_HOST=db.example.internal
DB_PORT=5432
DB_NAME=app_database
DB_USER=app_user
DB_PASSWORD=your-secret-value
```

Example Node.js connection configuration:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT || 5432),
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    connectionTimeoutMillis: 5000
});
```

Verify:

* Environment file is loaded.
* Variable names match the application code.
* Values are correct for the current environment.
* Secret values are available to the process.
* No stale configuration is being used.
* Database connection settings are not overridden elsewhere.

For systemd applications:

```bash
sudo systemctl cat my-backend.service
```

For Docker:

```bash
docker inspect backend-container
```

For Kubernetes:

```bash
kubectl describe deployment backend
```

Avoid printing complete environment configurations into shared logs because they may contain credentials.

# 🗁 Step 18: Verify Database Connectivity After Fixing

After correcting the connection problem, test the database independently.

For PostgreSQL:

```bash
psql -h db.example.internal \
     -p 5432 \
     -U app_user \
     -d app_database \
     -c "SELECT NOW();"
```

For MySQL:

```bash
mysql -h db.example.internal \
      -P 3306 \
      -u app_user \
      -p app_database \
      -e "SELECT NOW();"
```

For MongoDB:

```bash
mongosh "mongodb://db.example.internal:27017/app_database" \
  --username app_user \
  --password \
  --eval "db.runCommand({ ping: 1 })"
```

Then verify the backend application.

Check its health endpoint:

```bash
curl -i http://localhost:3000/health
```

Test an endpoint that performs a database operation:

```bash
curl -i http://localhost:3000/api/users
```

Inspect application logs:

```bash
sudo journalctl -u my-backend.service -n 100
```

Confirm that:

* Database authentication succeeds.
* Queries execute successfully.
* API endpoints return expected responses.
* Connection pools remain healthy.
* Background jobs can access the database.
* No recurring connection errors appear.
* Application performance is stable.

# 🗁 Common Database Connection Errors and Solutions

| Error | Likely cause | Corrective action |
|---|---|---|
| `ECONNREFUSED` | Database port is not accepting connections | Check service status and listener |
| `ETIMEDOUT` | Network path or firewall problem | Check routing and firewall rules |
| `ENOTFOUND` | Hostname cannot be resolved | Verify DNS and hostname |
| PostgreSQL `password authentication failed` | Incorrect credentials | Verify username and password |
| PostgreSQL `no pg_hba.conf entry` | Client is not permitted by host authentication rules | Correct the appropriate `pg_hba.conf` rule |
| PostgreSQL `too many connections` | Connection limit reached | Investigate sessions and pool configuration |
| MySQL `ERROR 1045` | Authentication or host access failure | Verify credentials and account host |
| MySQL `ERROR 2002` | Server unavailable or socket problem | Verify service, socket, or TCP configuration |
| MongoDB `ServerSelectionTimeoutError` | No suitable server is reachable | Check topology, DNS, ports, and server status |
| MongoDB `Authentication failed` | Incorrect credentials or authentication database | Verify credentials and authentication database |
| TLS certificate error | Certificate validation failure | Verify certificates and TLS settings |
| Connection pool timeout | No connection available in time | Inspect connection leaks and pool capacity |
| Connection reset | Network interruption or server-side disconnect | Inspect network and database logs |

# 🗁 Troubleshooting Checklist

Use this checklist when a backend application cannot connect to its database.

* [ ] Identify the database engine and connection error.
* [ ] Inspect backend application logs.
* [ ] Verify database service status.
* [ ] Confirm database hostname and port.
* [ ] Check the database listening interface.
* [ ] Test DNS resolution.
* [ ] Test TCP connectivity.
* [ ] Inspect firewall and security group rules.
* [ ] Verify database credentials.
* [ ] Check database user permissions.
* [ ] Review PostgreSQL or MySQL remote connection settings.
* [ ] Validate TLS and certificate configuration.
* [ ] Investigate connection pool exhaustion.
* [ ] Check Docker or Kubernetes networking where applicable.
* [ ] Inspect database CPU, memory, disk, and connection usage.
* [ ] Verify backend environment variables.
* [ ] Test database authentication independently.
* [ ] Execute a test database query.
* [ ] Test application endpoints that use the database.
* [ ] Monitor connection stability after the correction.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Backend database connection failures can originate from database service availability, incorrect configuration, network connectivity, authentication, permissions, TLS, connection pool exhaustion, or resource limitations.

Start by identifying the exact connection error. Verify the database service, hostname, port, listening interface, and network path before investigating credentials and database permissions.

For containerized applications, pay particular attention to service names, network configuration, and startup readiness. For production environments, also inspect connection pool usage, database capacity, and TLS settings.

After correcting the issue, test database connectivity independently and verify that the backend can execute real database operations reliably.
