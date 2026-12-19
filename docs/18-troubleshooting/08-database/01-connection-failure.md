# Database Connection Failure

A database connection failure occurs when an application, database client, or another service cannot establish or maintain a connection to a database server.

Applications depend on database connections to read, insert, update, and delete data. When connections fail, application functionality may become unavailable or unreliable.

Common symptoms include:

* Application reports that the database is unavailable.
* Database client cannot connect to the server.
* Connection attempts are refused.
* Connection attempts time out.
* DNS cannot resolve the database hostname.
* Applications intermittently lose database connectivity.
* Database connections drop during queries.
* API requests fail with database connection errors.
* Containers cannot communicate with database containers.
* Remote database connections fail while local connections work.

Common causes include:

* Database service is stopped.
* Incorrect hostname or IP address.
* Incorrect database port.
* Database is not listening on the expected interface.
* Firewall blocks database traffic.
* DNS resolution problems.
* Network routing problems.
* Database connection limits are reached.
* Incorrect container networking.
* TLS or SSL configuration problems.
* Database server is overloaded.
* Connection pool configuration is incorrect.

This document explains how to identify, diagnose, and resolve database connection failures.

# 🗁 Understand the Database Connection Process

A typical application-to-database connection involves several components:

1. Application reads database connection settings.
2. Application resolves the database hostname.
3. Network traffic reaches the database server.
4. Database server accepts the TCP connection.
5. Database authentication is performed.
6. Database establishes a session.
7. Application executes SQL queries.

A failure at any stage can prevent the application from accessing the database.

```mermaid
flowchart TD
    A["Application"] --> B["Read Connection Configuration"]
    B --> C["Resolve Database Hostname"]
    C --> D{"DNS Resolution Successful?"}
    D -->|No| E["Fix DNS or Hostname"]
    D -->|Yes| F["Connect to Database Port"]
    F --> G{"TCP Connection Successful?"}
    G -->|No| H["Check Service, Firewall and Network"]
    G -->|Yes| I["Database Authentication"]
    I --> J{"Authentication Successful?"}
    J -->|No| K["Check Credentials and Access Rules"]
    J -->|Yes| L["Establish Database Session"]
    L --> M["Execute SQL Queries"]
```

# 🗁 Identify the Database Connection Error

First, collect the exact error message from the application or database client.

Common PostgreSQL errors:

```text
connection refused
```

```text
connection timed out
```

```text
could not translate host name
```

```text
no route to host
```

```text
server closed the connection unexpectedly
```

Common MySQL and MariaDB errors:

```text
ERROR 2002 (HY000): Can't connect to local server
```

```text
ERROR 2003 (HY000): Can't connect to MySQL server
```

```text
ERROR 2013 (HY000): Lost connection to MySQL server
```

Interpret the error carefully:

| Error | Possible meaning |
|---|---|
| Connection refused | Host is reachable, but the port is not accepting connections |
| Connection timed out | Network filtering, routing problem, or unresponsive server |
| Unknown host | DNS or hostname configuration problem |
| No route to host | Routing or network connectivity problem |
| Access denied | Connection reached the database, but authentication failed |
| Too many connections | Database connection capacity reached |
| Server closed connection | Server restart, crash, timeout, or network interruption |
| SSL connection error | TLS configuration or certificate problem |

A connection failure and an authentication failure are different problems. If the database returns an authentication error, the network connection has already reached the database service.

# 🗁 Verify Database Service Status

A stopped database service is one of the most common reasons for connection failures.

Check PostgreSQL:

```bash
sudo systemctl status postgresql
```

Check MySQL:

```bash
sudo systemctl status mysql
```

Check MariaDB:

```bash
sudo systemctl status mariadb
```

Start PostgreSQL:

```bash
sudo systemctl start postgresql
```

Start MySQL:

```bash
sudo systemctl start mysql
```

Start MariaDB:

```bash
sudo systemctl start mariadb
```

Enable PostgreSQL at system startup:

```bash
sudo systemctl enable postgresql
```

Check whether the service is active:

```bash
systemctl is-active postgresql
```

Check recent service logs:

```bash
sudo journalctl -u postgresql -n 100 --no-pager
```

For MySQL:

```bash
sudo journalctl -u mysql -n 100 --no-pager
```

For MariaDB:

```bash
sudo journalctl -u mariadb -n 100 --no-pager
```

If the service repeatedly stops, investigate the startup failure instead of repeatedly restarting it.

# 🗁 Verify the Database Hostname

Applications commonly connect to databases using a hostname.

Example connection configuration:

```env
DB_HOST=db.example.com
DB_PORT=5432
DB_NAME=appdb
DB_USER=appuser
```

Check hostname resolution:

```bash
getent hosts db.example.com
```

Alternatively:

```bash
nslookup db.example.com
```

Check DNS using `dig`:

```bash
dig db.example.com
```

If the hostname does not resolve:

* Verify the hostname spelling.
* Check the configured DNS server.
* Verify DNS records.
* Check the system resolver configuration.
* Confirm that the hostname is valid in the current network.
* Check VPN or private network connectivity when applicable.

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Check network configuration:

```bash
ip address
```

If the database server has a known IP address, test connectivity using that address:

```bash
ping -c 4 192.168.1.100
```

A successful IP-based test combined with failed hostname resolution suggests a DNS problem.

However, ICMP traffic may be blocked independently of database TCP traffic. A failed ping does not prove that the database port is unreachable.

# 🗁 Verify the Database IP Address

Confirm that the application is connecting to the correct database server.

Check the database server's IP addresses:

```bash
ip address
```

Check the routing table:

```bash
ip route
```

Inspect the default route:

```bash
ip route show default
```

Test the database server:

```bash
ping -c 4 192.168.1.100
```

If the server IP address has changed, update the application connection configuration.

For infrastructure using dynamic IP addresses, consider using stable DNS names or reserved addresses instead of hardcoded IP addresses.

# 🗁 Verify the Database Port

Default database ports:

| Database | Default TCP port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| Microsoft SQL Server | 1433 |
| MongoDB | 27017 |
| Redis | 6379 |

Check whether PostgreSQL is listening:

```bash
sudo ss -tulnp | grep ':5432'
```

Check MySQL:

```bash
sudo ss -tulnp | grep ':3306'
```

Check all listening TCP ports:

```bash
sudo ss -tlnp
```

Test a remote PostgreSQL port:

```bash
nc -zv db.example.com 5432
```

Test a remote MySQL port:

```bash
nc -zv db.example.com 3306
```

Example successful output:

```text
Connection to db.example.com 5432 port [tcp/postgresql] succeeded!
```

Example failed output:

```text
Connection refused
```

If the port is unavailable, investigate:

* Database service status.
* Database listening configuration.
* Firewall rules.
* Network routing.
* Security group rules.
* Container port mappings.

# 🗁 Check PostgreSQL Listening Configuration

PostgreSQL controls network listening through the `listen_addresses` configuration parameter.

Connect locally:

```bash
sudo -u postgres psql
```

Inspect the current setting:

```sql
SHOW listen_addresses;
```

Inspect the port:

```sql
SHOW port;
```

A common default is:

```text
listen_addresses = localhost
port = 5432
```

This configuration allows local TCP connections but does not make PostgreSQL listen on external network interfaces.

For a server that must accept connections from approved remote hosts, configure the appropriate interface or address.

Edit `postgresql.conf`:

```bash
sudo nano /etc/postgresql/<version>/main/postgresql.conf
```

Example:

```conf
listen_addresses = 'localhost,192.168.1.100'
port = 5432
```

The correct configuration path depends on the PostgreSQL installation and operating system.

Restart PostgreSQL after changing settings:

```bash
sudo systemctl restart postgresql
```

Verify:

```bash
sudo ss -tulnp | grep ':5432'
```

Avoid binding PostgreSQL to every network interface unless the network exposure is intentional and protected by appropriate access controls.

# 🗁 Check PostgreSQL Client Authentication Rules

PostgreSQL uses `pg_hba.conf` to control which clients can authenticate and how authentication is performed.

Find the active configuration file:

```sql
SHOW hba_file;
```

Open the reported file:

```bash
sudo nano /path/to/pg_hba.conf
```

Example rule for a trusted application subnet:

```conf
host    appdb    appuser    192.168.1.0/24    scram-sha-256
```

This permits the specified user to authenticate to the specified database from the defined network using SCRAM-SHA-256 password authentication.

Validate the configuration:

```sql
SELECT *
FROM pg_hba_file_rules
WHERE error IS NOT NULL;
```

Reload PostgreSQL after editing:

```sql
SELECT pg_reload_conf();
```

Alternatively:

```bash
sudo systemctl reload postgresql
```

Important considerations:

* Use the narrowest practical client network.
* Restrict database access to required users.
* Prefer `scram-sha-256` password authentication where supported.
* Avoid broad access rules.
* Do not use `trust` authentication for untrusted networks.
* Keep authentication rules ordered correctly.

# 🗁 Check MySQL Network Binding

MySQL and MariaDB use the `bind-address` setting to control the network interfaces on which the server listens.

Locate the configuration:

```bash
sudo grep -R "bind-address" /etc/mysql/
```

Common configuration file:

```text
/etc/mysql/mysql.conf.d/mysqld.cnf
```

Open it:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Example:

```ini
[mysqld]
bind-address = 192.168.1.100
port = 3306
```

Restart MySQL:

```bash
sudo systemctl restart mysql
```

Verify:

```bash
sudo ss -tulnp | grep ':3306'
```

If the database should only accept local connections, keep its listener restricted to loopback.

Do not expose MySQL or MariaDB directly to untrusted networks.

# 🗁 Check Firewall Rules

A firewall may block incoming database connections even when the database service is running.

Check UFW status:

```bash
sudo ufw status verbose
```

List numbered rules:

```bash
sudo ufw status numbered
```

For PostgreSQL, allow a specific trusted application host:

```bash
sudo ufw allow from 192.168.1.50 to any port 5432 proto tcp
```

For MySQL:

```bash
sudo ufw allow from 192.168.1.50 to any port 3306 proto tcp
```

Check firewalld:

```bash
sudo firewall-cmd --state
```

List active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Inspect rules:

```bash
sudo firewall-cmd --list-all
```

A firewall rule should permit only the necessary source addresses and destination ports.

Also inspect network-level firewalls, cloud security groups, router ACLs, and container-host firewall policies.

# 🗁 Check Remote Database Connectivity

When an application connects to a database on another server, both systems must have a valid network path.

Example:

```text
Application Server: 192.168.1.50
Database Server:    192.168.1.100
Database Port:      5432
```

From the application server:

```bash
ping -c 4 192.168.1.100
```

Test the PostgreSQL port:

```bash
nc -zv 192.168.1.100 5432
```

Test MySQL:

```bash
nc -zv 192.168.1.100 3306
```

Trace the network route:

```bash
traceroute 192.168.1.100
```

If `traceroute` is unavailable:

```bash
tracepath 192.168.1.100
```

Check:

* Application server IP address.
* Database server IP address.
* Subnet configuration.
* Default gateway.
* Routing rules.
* Firewall policies.
* Database listening interface.
* Database port.
* VPN connectivity.
* Network segmentation.

A remote database connection requires both network reachability and database-side permission.

# 🗁 Fix Connection Refused Errors

Example:

```text
connection refused
```

This usually means the destination host actively rejected the TCP connection.

Common causes:

* Database service is stopped.
* Database is listening on another port.
* Database listens only on localhost.
* Incorrect destination IP address.
* Firewall actively rejects the connection.
* Container port is not published.

Troubleshooting:

Check service status:

```bash
sudo systemctl status postgresql
```

Check listening ports:

```bash
sudo ss -tulnp | grep ':5432'
```

Check PostgreSQL listener configuration:

```sql
SHOW listen_addresses;
SHOW port;
```

Test locally:

```bash
nc -zv localhost 5432
```

Test remotely:

```bash
nc -zv 192.168.1.100 5432
```

If local connectivity succeeds but remote connectivity fails, investigate the listener interface, firewall, and network path.

# 🗁 Fix Connection Timeout Errors

Example:

```text
connection timed out
```

A timeout indicates that the client did not receive a response within the configured period.

Possible causes:

* Firewall silently drops packets.
* Network routing failure.
* Database server is unreachable.
* Network congestion.
* Database host is overloaded.
* VPN connection is unavailable.
* Cloud security group blocks the port.

Test DNS:

```bash
getent hosts db.example.com
```

Test the database port:

```bash
nc -vz -w 5 db.example.com 5432
```

Inspect the route:

```bash
ip route get 192.168.1.100
```

Check the database server:

```bash
sudo systemctl status postgresql
```

Inspect resource usage:

```bash
top
```

```bash
free -h
```

```bash
df -h
```

Do not treat increasing the connection timeout as a complete fix when the underlying problem is a blocked network path or unavailable database service.

# 🗁 Fix Too Many Connections Errors

A database may reject new connections when its connection capacity is reached.

PostgreSQL example:

```text
FATAL: sorry, too many clients already
```

MySQL example:

```text
ERROR 1040 (HY000): Too many connections
```

For PostgreSQL, inspect current connections:

```sql
SELECT
    count(*) AS total_connections
FROM pg_stat_activity;
```

Inspect connection distribution:

```sql
SELECT
    usename,
    datname,
    state,
    count(*)
FROM pg_stat_activity
GROUP BY usename, datname, state
ORDER BY count(*) DESC;
```

Inspect the configured maximum:

```sql
SHOW max_connections;
```

For MySQL:

```sql
SHOW STATUS LIKE 'Threads_connected';
```

```sql
SHOW VARIABLES LIKE 'max_connections';
```

Possible resolutions:

* Fix application connection leaks.
* Configure appropriate connection pooling.
* Close unused database sessions.
* Reduce unnecessary concurrent connections.
* Investigate long-running transactions.
* Increase connection limits only after evaluating memory and workload capacity.

PostgreSQL applications can use PgBouncer to manage connection pooling.

Increasing the maximum connection count without considering available memory and workload can make database performance worse.

# 🗁 Fix Intermittent Database Connection Failures

Intermittent connection failures occur when connections work temporarily but fail under certain conditions.

Common causes:

* Unstable network connectivity.
* Database restarts.
* Connection pool exhaustion.
* Server resource pressure.
* Idle connection timeouts.
* DNS changes.
* Firewall session expiration.
* Cloud infrastructure interruptions.
* Database failover events.

Inspect database uptime.

PostgreSQL:

```sql
SELECT
    pg_postmaster_start_time();
```

MySQL:

```sql
SHOW GLOBAL STATUS LIKE 'Uptime';
```

Inspect application logs for repeated connection failures.

Look for patterns involving:

* Specific times.
* Increased traffic.
* Long-running requests.
* Deployment events.
* Database restarts.
* Network changes.
* Scheduled maintenance.

Applications should implement:

* Connection timeouts.
* Bounded retry attempts.
* Exponential backoff.
* Connection validation.
* Proper connection cleanup.
* Transaction rollback after failures.

Avoid infinite retry loops. They can increase database load during an outage.

# 🗁 Fix Database Connection Loss During Queries

A connection may be established successfully but lost while a query is executing.

Common causes:

* Database service restart.
* Network interruption.
* Server crash.
* Idle timeout.
* Proxy timeout.
* Client-side timeout.
* Query cancellation.
* Resource exhaustion.

Inspect PostgreSQL logs:

```bash
sudo journalctl -u postgresql -n 200 --no-pager
```

Inspect MySQL logs:

```bash
sudo journalctl -u mysql -n 200 --no-pager
```

Check database service uptime:

```sql
SELECT pg_postmaster_start_time();
```

For MySQL:

```sql
SHOW GLOBAL STATUS LIKE 'Uptime';
```

Review application timeout settings and database-side timeout parameters.

For PostgreSQL:

```sql
SHOW statement_timeout;
SHOW idle_in_transaction_session_timeout;
```

For MySQL:

```sql
SHOW VARIABLES LIKE 'wait_timeout';
SHOW VARIABLES LIKE 'net_read_timeout';
SHOW VARIABLES LIKE 'net_write_timeout';
```

Adjust timeout values only after identifying which timeout is responsible and understanding the impact on application behavior.

# 🗁 Fix Database Connection Problems in Docker

Applications running inside Docker containers may fail to connect to database containers because of incorrect hostnames, networks, or port assumptions.

Example Compose configuration:

```yaml
services:
  app:
    image: my-app:latest
    environment:
      DB_HOST: database
      DB_PORT: 5432
    depends_on:
      - database

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - database_data:/var/lib/postgresql/data

volumes:
  database_data:
```

Inside the application container, use:

```text
database:5432
```

Do not use `localhost:5432` to reach the database container from the application container.

Inspect running containers:

```bash
docker compose ps
```

Inspect networks:

```bash
docker network ls
```

Inspect the Compose network:

```bash
docker network inspect <project>_default
```

Check application logs:

```bash
docker compose logs app
```

Check database logs:

```bash
docker compose logs database
```

Test name resolution from the application container:

```bash
docker compose exec app getent hosts database
```

Test port connectivity:

```bash
docker compose exec app nc -zv database 5432
```

The diagnostic utilities must be available inside the application container.

Remember:

* Containers on the same Compose network can normally communicate through service names.
* The database container port is used for container-to-container communication.
* Host port publishing is required when clients outside the Docker network need access.
* `depends_on` controls startup ordering but does not guarantee database readiness unless an appropriate health-check dependency is configured.

# 🗁 Fix Database Connection Problems in Kubernetes

Applications running in Kubernetes commonly connect to databases through Kubernetes Services.

Inspect services:

```bash
kubectl get services
```

Inspect endpoints:

```bash
kubectl get endpoints
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices
```

Inspect application pods:

```bash
kubectl get pods
```

Inspect application logs:

```bash
kubectl logs <pod-name>
```

Test DNS from a pod:

```bash
kubectl exec -it <pod-name> -- nslookup database-service
```

Test the database port:

```bash
kubectl exec -it <pod-name> -- nc -zv database-service 5432
```

Check:

* Service name.
* Namespace.
* Service port.
* Target port.
* Endpoint availability.
* Pod readiness.
* Network policies.
* Database credentials.
* DNS resolution.

A service name in another namespace may require a fully qualified service DNS name.

Example:

```text
database-service.database-namespace.svc.cluster.local
```

# 🗁 Fix TLS and SSL Connection Problems

Some database deployments require encrypted connections.

A client may fail when:

* SSL is required but disabled.
* The certificate is expired.
* The certificate hostname does not match.
* The certificate authority is not trusted.
* Client and server TLS settings are incompatible.

For PostgreSQL, inspect SSL settings:

```sql
SHOW ssl;
```

Check the PostgreSQL server certificate configuration:

```sql
SHOW ssl_cert_file;
SHOW ssl_key_file;
```

Test a PostgreSQL connection with certificate verification:

```bash
psql "host=db.example.com port=5432 dbname=appdb user=appuser sslmode=verify-full"
```

For MySQL, inspect TLS status:

```sql
SHOW STATUS LIKE 'Ssl_cipher';
```

Inspect server TLS settings:

```sql
SHOW VARIABLES LIKE 'require_secure_transport';
```

Use the correct CA certificate and hostname verification settings.

Do not disable certificate verification to bypass a production TLS problem.

# 🗁 Check Database Connection Configuration

Applications commonly store database connection settings in environment variables or configuration files.

Example:

```env
DB_HOST=db.example.com
DB_PORT=5432
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=secret
DB_SSLMODE=require
```

Verify:

* Hostname.
* Port.
* Database name.
* Username.
* Password.
* SSL mode.
* Connection timeout.
* Connection pool settings.

For PostgreSQL, test the connection directly:

```bash
psql \
  -h db.example.com \
  -p 5432 \
  -U appuser \
  -d appdb
```

For MySQL:

```bash
mysql \
  -h db.example.com \
  -P 3306 \
  -u appuser \
  -p \
  appdb
```

If the database client connects successfully but the application does not, investigate the application's driver, environment variables, connection string, and runtime configuration.

Never print database passwords or full secret-bearing connection strings in shared logs.

# 🗁 Check Application Connection Pooling

Applications commonly maintain a pool of reusable database connections.

Connection pool problems can cause:

* Connection acquisition timeouts.
* Too many database connections.
* Application requests waiting for available connections.
* Idle connections remaining open.
* Connection leaks.

Inspect application configuration for:

* Maximum pool size.
* Minimum idle connections.
* Connection acquisition timeout.
* Idle connection timeout.
* Maximum connection lifetime.
* Connection validation.

Example generic configuration:

```env
DB_POOL_MIN=2
DB_POOL_MAX=10
DB_CONNECTION_TIMEOUT=5000
DB_IDLE_TIMEOUT=30000
```

The exact variable names and units depend on the application framework and database driver.

Verify that every acquired connection is released after use.

For transaction-based operations, ensure that connections are returned to the pool even when exceptions occur.

# 🗁 Database Connection Troubleshooting Commands

| Command | Purpose |
|---|---|
| `systemctl status postgresql` | Check PostgreSQL service status |
| `systemctl status mysql` | Check MySQL service status |
| `systemctl status mariadb` | Check MariaDB service status |
| `ss -tulnp` | Inspect listening ports |
| `nc -zv HOST PORT` | Test TCP connectivity |
| `getent hosts HOST` | Resolve a hostname |
| `dig HOST` | Inspect DNS resolution |
| `ip address` | Inspect network interfaces |
| `ip route` | Inspect routing table |
| `ip route get IP` | Check route to destination |
| `journalctl -u SERVICE` | Inspect service logs |
| `psql -h HOST -p PORT -U USER -d DB` | Test PostgreSQL connection |
| `mysql -h HOST -P PORT -u USER -p DB` | Test MySQL connection |
| `docker compose ps` | Inspect Compose services |
| `kubectl get services` | Inspect Kubernetes services |

# 🗁 Database Connection Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Application Cannot Connect to Database"] --> B["Check Database Service"]
    B --> C{"Service Running?"}
    C -->|No| D["Inspect Logs and Start Database"]
    C -->|Yes| E["Resolve Database Hostname"]
    E --> F{"Hostname Resolves?"}
    F -->|No| G["Fix DNS or Host Configuration"]
    F -->|Yes| H["Test Database TCP Port"]
    H --> I{"Port Reachable?"}
    I -->|No| J["Check Listener, Firewall and Routing"]
    I -->|Yes| K["Test Database Client Connection"]
    K --> L{"Connection Accepted?"}
    L -->|No| M["Inspect Authentication and TLS"]
    L -->|Yes| N["Inspect Application Configuration"]
    N --> O["Check Driver and Connection Pool"]
    O --> P["Verify Application Queries"]
    D --> B
    G --> E
    J --> H
    M --> K
    P --> Q["Connection Restored"]
```

# 🗁 Best Practices

* Use stable database hostnames.
* Avoid hardcoding temporary IP addresses.
* Keep database services monitored.
* Restrict database access to trusted networks.
* Use appropriate firewall rules.
* Bind database services only to required interfaces.
* Use secure authentication methods.
* Require TLS for connections across untrusted networks.
* Configure connection pools according to workload.
* Implement bounded retries with exponential backoff.
* Set appropriate connection and query timeouts.
* Monitor active connections and connection limits.
* Monitor database CPU, memory, and storage.
* Keep database drivers and client libraries updated.
* Separate application and database credentials.
* Avoid exposing database ports directly to the public internet.
* Test remote connectivity from the actual application environment.
* Document network dependencies and connection settings.
* Maintain tested database recovery procedures.

# 🗁 Verification Checklist

After resolving a database connection failure, verify:

* [ ] Database service is running.
* [ ] Database service starts automatically when required.
* [ ] Database hostname resolves correctly.
* [ ] Database IP address is correct.
* [ ] Database port is correct.
* [ ] Database listens on the required interface.
* [ ] Firewall permits the required traffic.
* [ ] Routing between application and database is functional.
* [ ] Database authentication succeeds.
* [ ] Database authorization rules allow the connection.
* [ ] TLS configuration is valid when required.
* [ ] Database connection limits are not exhausted.
* [ ] Application connection settings are correct.
* [ ] Connection pool configuration is appropriate.
* [ ] Container or Kubernetes networking is configured correctly.
* [ ] Application can execute a test query.
* [ ] No repeated connection failures appear in logs.
* [ ] Database and application monitoring are operational.

# 🗁 Summary

Database connection failures can originate from service availability, DNS resolution, incorrect connection settings, network restrictions, listener configuration, authentication, TLS, resource limits, or application connection pooling.

A reliable troubleshooting sequence is:

1. Collect the exact connection error.
2. Verify database service status.
3. Check hostname and IP resolution.
4. Confirm the database listening port.
5. Test TCP connectivity.
6. Inspect firewall and routing rules.
7. Verify database listener and client access configuration.
8. Test authentication and TLS.
9. Inspect connection limits and application pooling.
10. Verify application connectivity with a test query.

The objective is to restore reliable database communication while maintaining appropriate network security, authentication controls, and application stability.
