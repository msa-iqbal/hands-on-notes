# Set Up Google Cloud Database

Google Cloud provides managed database services for relational, document, key-value, and analytical workloads. Managed databases reduce the operational effort required to provision infrastructure, configure replication, manage backups, apply patches, and monitor database health.

This guide focuses on setting up **Cloud SQL for PostgreSQL** as the primary relational database for a Node.js application. It also introduces other Google Cloud database services and explains when to use them.

You will learn how to:

* Understand Google Cloud database options.
* Create a Cloud SQL PostgreSQL instance.
* Configure database users and databases.
* Connect securely from local development and Cloud Run.
* Integrate PostgreSQL with Node.js.
* Configure connection pooling.
* Enable backups and point-in-time recovery.
* Monitor database performance.
* Apply production security and operational practices.

# 🗁 Google Cloud Database Options

Choose a database based on the application's data model, consistency requirements, query patterns, scalability, and operational needs.

| Service | Database type | Typical use cases |
|---|---|---|
| Cloud SQL | Managed relational | PostgreSQL, MySQL, SQL Server applications |
| AlloyDB for PostgreSQL | PostgreSQL-compatible relational | High-performance PostgreSQL workloads |
| Firestore | NoSQL document database | Mobile, web, and serverless applications |
| Bigtable | Wide-column NoSQL | High-throughput, large-scale workloads |
| Spanner | Distributed relational | Globally distributed transactional applications |
| BigQuery | Analytical data warehouse | Reporting, analytics, and data processing |
| Memorystore | Managed in-memory store | Caching and low-latency data access |

For a conventional Node.js backend with relational data, Cloud SQL for PostgreSQL is a practical starting point.

# 🗁 Database Architecture

The following architecture uses Cloud Run for application hosting and Cloud SQL for relational persistence.

```mermaid
flowchart TD
    A[Client] --> B[Node.js API on Cloud Run]
    B --> C[Database Connection Pool]
    C --> D[Cloud SQL Connector]
    D --> E[Cloud SQL PostgreSQL]
    E --> F[Automated Backups]
    E --> G[Point-in-Time Recovery]
    H[Cloud IAM] --> B
    H --> D
    I[Cloud Monitoring] --> E
    J[Secret Manager] --> B
```

The application connects to Cloud SQL using a supported connection method. IAM controls access to cloud resources, while database authentication controls access inside PostgreSQL.

# 🗁 Prerequisites

Prepare the following:

* A Google Cloud account.
* A Google Cloud project with billing enabled.
* Google Cloud CLI installed.
* Permissions to create Cloud SQL instances and configure IAM.
* Node.js and npm installed.
* Basic PostgreSQL knowledge.

Verify the CLI:

```bash
gcloud version
```

Authenticate:

```bash
gcloud auth login
```

Select your project:

```bash
gcloud config set project my-node-app-project
```

Verify the selected project:

```bash
gcloud config get-value project
```

Replace `my-node-app-project` with your actual project ID.

# 🗁 Enable Required APIs

Enable Cloud SQL Admin API:

```bash
gcloud services enable sqladmin.googleapis.com
```

Enable the Cloud SQL connector-related services as needed by your deployment architecture:

```bash
gcloud services enable \
  sqladmin.googleapis.com \
  iam.googleapis.com \
  secretmanager.googleapis.com
```

If you use Cloud Run, enable its API:

```bash
gcloud services enable run.googleapis.com
```

Verify enabled services:

```bash
gcloud services list --enabled
```

# 🗁 Create a Cloud SQL PostgreSQL Instance

Define the instance configuration:

```bash
INSTANCE_NAME=my-postgres-instance
REGION=asia-south1
DATABASE_VERSION=POSTGRES_16
```

Choose a PostgreSQL version supported by Cloud SQL and compatible with your application.

Create a development instance:

```bash
gcloud sql instances create $INSTANCE_NAME \
  --database-version=$DATABASE_VERSION \
  --region=$REGION \
  --tier=db-custom-1-3840 \
  --storage-type=SSD \
  --storage-size=20GB \
  --storage-auto-increase
```

The configuration specifies:

* Instance name.
* PostgreSQL database version.
* Deployment region.
* Machine tier.
* SSD storage.
* Initial storage capacity.
* Automatic storage increase.

Machine tiers, regional availability, and minimum configuration requirements can change. Select a tier appropriate for your workload and current Cloud SQL configuration options.

Inspect the instance:

```bash
gcloud sql instances describe $INSTANCE_NAME
```

List Cloud SQL instances:

```bash
gcloud sql instances list
```

# 🗁 Configure Instance Availability

Cloud SQL supports different availability configurations.

**Single-zone availability**

* Runs the database in one zone.
* Suitable for development and non-critical workloads.
* Does not provide automatic zonal failover.

**High availability**

* Uses primary and standby resources across zones.
* Supports automatic failover for supported failures.
* Provides stronger availability for production workloads.
* Increases infrastructure cost.

Enable high availability when creating an instance:

```bash
gcloud sql instances create production-postgres \
  --database-version=POSTGRES_16 \
  --region=asia-south1 \
  --tier=db-custom-2-7680 \
  --availability-type=REGIONAL \
  --storage-type=SSD \
  --storage-size=100GB \
  --storage-auto-increase
```

High availability is not a substitute for backups. Maintain a separate recovery strategy.

# 🗁 Configure Database Storage

Cloud SQL manages the underlying database storage, but storage configuration still requires planning.

Consider:

* Initial storage capacity.
* Storage auto-increase.
* Expected database growth.
* IOPS and workload characteristics.
* Backup storage requirements.
* Regional availability.
* Cost implications.

The following command enables automatic storage growth:

```bash
gcloud sql instances patch $INSTANCE_NAME \
  --storage-auto-increase
```

Inspect the storage configuration:

```bash
gcloud sql instances describe $INSTANCE_NAME \
  --format="yaml(settings.dataDiskType,settings.dataDiskSizeGb,settings.storageAutoResize)"
```

Automatic storage increase helps prevent storage exhaustion, but it does not automatically reduce allocated storage when database usage decreases.

# 🗁 Create a Database

Create an application database:

```bash
gcloud sql databases create app_database \
  --instance=$INSTANCE_NAME
```

List databases:

```bash
gcloud sql databases list \
  --instance=$INSTANCE_NAME
```

Inspect a database:

```bash
gcloud sql databases describe app_database \
  --instance=$INSTANCE_NAME
```

Use separate databases or schemas when appropriate for different application environments and logical boundaries.

# 🗁 Create a Database User

Create a dedicated application user:

```bash
gcloud sql users create app_user \
  --instance=$INSTANCE_NAME \
  --password='REPLACE_WITH_A_STRONG_PASSWORD'
```

Avoid placing real passwords in shell history, source control, or shared scripts. For production, use a controlled secret-management process.

List database users:

```bash
gcloud sql users list \
  --instance=$INSTANCE_NAME
```

The Cloud SQL database user is distinct from the Google Cloud IAM identity used to manage the instance.

# 🗁 Connect Using Cloud SQL Auth Proxy

Cloud SQL Auth Proxy provides secure connections to Cloud SQL without requiring the database instance to expose a public IP address.

It uses IAM authorization and manages the secure connection to the instance.

Install the Cloud SQL Auth Proxy using the official installation instructions for your operating system.

Obtain the instance connection name:

```bash
gcloud sql instances describe $INSTANCE_NAME \
  --format="value(connectionName)"
```

Example:

```text
my-node-app-project:asia-south1:my-postgres-instance
```

Start the proxy:

```bash
cloud-sql-proxy \
  my-node-app-project:asia-south1:my-postgres-instance
```

By default, the proxy listens on a local TCP port for the selected database engine.

For PostgreSQL, the default local port is `5432`.

Connect using `psql`:

```bash
psql \
  "host=127.0.0.1 port=5432 dbname=app_database user=app_user"
```

The proxy does not replace PostgreSQL authentication. The database user must still authenticate, and the IAM identity running the proxy must have the required Cloud SQL connection permission.

# 🗁 Configure IAM Permissions for the Proxy

The identity running the Cloud SQL Auth Proxy needs permission to connect to the instance.

The predefined role is:

```text
roles/cloudsql.client
```

Grant it to a service account:

```bash
gcloud projects add-iam-policy-binding my-node-app-project \
  --member="serviceAccount:APP_SERVICE_ACCOUNT" \
  --role="roles/cloudsql.client"
```

Replace `APP_SERVICE_ACCOUNT` with the actual service account email.

For local development, your authenticated Google identity also needs the required IAM permissions.

Inspect project IAM policies:

```bash
gcloud projects get-iam-policy my-node-app-project
```

Use narrowly scoped identities and avoid granting broad project administrator permissions.

# 🗁 Configure Private IP Connectivity

Cloud SQL supports private IP connectivity through a Virtual Private Cloud (VPC) network.

Private IP is useful when applications and databases communicate over private network paths.

The VPC network must have the required private services access configuration.

Example private services access setup:

```bash
gcloud services enable servicenetworking.googleapis.com
```

Reserve an internal address range:

```bash
gcloud compute addresses create google-managed-services-range \
  --global \
  --purpose=VPC_PEERING \
  --prefix-length=16 \
  --network=default
```

Create the service networking connection:

```bash
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-range \
  --network=default
```

Create or configure the Cloud SQL instance with private IP connectivity using the appropriate network configuration.

The exact network setup depends on the VPC design, existing peering configuration, and organization policies.

Do not assume that enabling private IP automatically connects Cloud Run or another application environment to the VPC. Configure the application's network connectivity separately.

# 🗁 Connect Cloud Run to Cloud SQL

Cloud Run can connect to Cloud SQL using an instance connection configuration.

Create a service account:

```bash
gcloud iam service-accounts create node-api-runtime \
  --display-name="Node API Cloud SQL Runtime"
```

Grant Cloud SQL connection permission:

```bash
gcloud projects add-iam-policy-binding my-node-app-project \
  --member="serviceAccount:node-api-runtime@my-node-app-project.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
```

Grant the service account any additional Secret Manager permissions required by the application.

Attach the Cloud SQL instance to the Cloud Run service:

```bash
gcloud run services update node-api \
  --region=asia-south1 \
  --service-account=node-api-runtime@my-node-app-project.iam.gserviceaccount.com \
  --add-cloudsql-instances=my-node-app-project:asia-south1:my-postgres-instance
```

For a Unix socket connection, the application can use:

```text
/cloudsql/PROJECT_ID:REGION:INSTANCE_NAME
```

The application still needs valid PostgreSQL credentials unless it is configured to use IAM database authentication.

Cloud Run instances can scale horizontally. Configure database connection pools and Cloud Run concurrency and scaling limits so the total number of database connections remains within the database's capacity.

# 🗁 Configure Node.js PostgreSQL Integration

Install the PostgreSQL client:

```bash
npm install pg
```

Create the database configuration:

```text
src/
└── config/
    └── database.js
```

Implement a connection pool:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  host: process.env.DB_HOST || "/cloudsql/PROJECT_ID:REGION:INSTANCE_NAME",
  port: Number(process.env.DB_PORT || 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: Number(process.env.DB_POOL_MAX || 5),
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});

pool.on("error", (error) => {
  console.error("Unexpected PostgreSQL pool error:", error);
});

module.exports = pool;
```

Replace the socket path with your actual Cloud SQL instance connection name.

For local development with Cloud SQL Auth Proxy, configure:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=app_database
DB_USER=app_user
DB_PASSWORD=local-development-password
DB_POOL_MAX=5
```

For production, store credentials in Secret Manager or use IAM database authentication where appropriate. Do not commit `.env` files containing secrets.

# 🗁 Test the Database Connection

Create a test script:

```javascript
const pool = require("./config/database");

async function testConnection() {
  try {
    const result = await pool.query(
      "SELECT NOW() AS current_time, current_database() AS database"
    );

    console.log("Database connection successful:");
    console.log(result.rows[0]);
  } catch (error) {
    console.error("Database connection failed:", error);
    process.exitCode = 1;
  } finally {
    await pool.end();
  }
}

testConnection();
```

Run the script:

```bash
node src/test-database.js
```

A successful connection should return the database name and current database timestamp.

# 🗁 Use Parameterized Queries

Always use parameterized queries for values supplied by users or external systems.

Example:

```javascript
const pool = require("./config/database");

async function findUserByEmail(email) {
  const query = `
    SELECT id, name, email
    FROM users
    WHERE email = $1
  `;

  const result = await pool.query(query, [email]);

  return result.rows[0] || null;
}

module.exports = {
  findUserByEmail,
};
```

Avoid constructing SQL statements by concatenating user input.

Parameterized queries help prevent SQL injection and improve query safety.

# 🗁 Configure Database Migrations

Database migrations provide a controlled way to create and update database schemas.

For a Node.js project, migration tools such as Knex, Prisma, TypeORM, and Sequelize can manage schema changes.

Example using Knex:

Install dependencies:

```bash
npm install knex pg
npm install --save-dev knex
```

Initialize the migration configuration:

```bash
npx knex init
```

Example `knexfile.js`:

```javascript
module.exports = {
  development: {
    client: "pg",
    connection: {
      host: process.env.DB_HOST || "127.0.0.1",
      port: Number(process.env.DB_PORT || 5432),
      database: process.env.DB_NAME,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
    },
    migrations: {
      directory: "./database/migrations",
    },
  },

  production: {
    client: "pg",
    connection: {
      host: process.env.DB_HOST,
      port: Number(process.env.DB_PORT || 5432),
      database: process.env.DB_NAME,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      ssl: process.env.DB_SSL === "true",
    },
    pool: {
      min: 0,
      max: 5,
    },
    migrations: {
      directory: "./database/migrations",
    },
  },
};
```

Create a migration:

```bash
npx knex migrate:make create_users_table
```

Example migration:

```javascript
exports.up = async function (knex) {
  await knex.schema.createTable("users", (table) => {
    table.bigIncrements("id").primary();
    table.string("name", 150).notNullable();
    table.string("email", 255).notNullable().unique();
    table.timestamps(true, true);
  });
};

exports.down = async function (knex) {
  await knex.schema.dropTableIfExists("users");
};
```

Run migrations:

```bash
npx knex migrate:latest
```

Check migration status:

```bash
npx knex migrate:status
```

Run migrations as a controlled deployment operation. Avoid running schema migrations independently from every application instance during startup.

# 🗁 Configure Automated Backups

Cloud SQL supports automated backups for supported database configurations.

Configure a backup window:

```bash
gcloud sql instances patch $INSTANCE_NAME \
  --backup-start-time=02:00
```

Enable automated backups:

```bash
gcloud sql instances patch $INSTANCE_NAME \
  --backup
```

Configure point-in-time recovery where supported:

```bash
gcloud sql instances patch $INSTANCE_NAME \
  --enable-point-in-time-recovery
```

Point-in-time recovery depends on the database engine, instance configuration, and transaction log retention settings.

Inspect backup information:

```bash
gcloud sql backups list \
  --instance=$INSTANCE_NAME
```

Create an on-demand backup:

```bash
gcloud sql backups create \
  --instance=$INSTANCE_NAME
```

Backups should be tested through actual restoration exercises. A successful backup operation does not prove that an application can recover correctly.

# 🗁 Restore a Database from Backup

List available backups:

```bash
gcloud sql backups list \
  --instance=$INSTANCE_NAME
```

Restore a backup to the original instance:

```bash
gcloud sql backups restore BACKUP_ID \
  --restore-instance=$INSTANCE_NAME
```

Replace `BACKUP_ID` with the actual backup identifier.

Restoration can overwrite or replace database state depending on the selected operation. Review the target instance and recovery procedure before executing it.

For safer recovery testing, restore into a separate instance when supported and appropriate.

# 🗁 Export Database Data

Cloud SQL supports exporting database data to Cloud Storage.

Create a destination bucket or use an existing protected bucket:

```bash
BACKUP_BUCKET=my-database-backups
```

Export a PostgreSQL database:

```bash
gcloud sql export sql $INSTANCE_NAME \
  gs://$BACKUP_BUCKET/postgresql/app-database.sql \
  --database=app_database
```

The Cloud SQL instance service account needs permission to write to the destination bucket.

An export is useful for logical backups, migration, and data transfer. It is not identical to a physical backup or point-in-time recovery.

# 🗁 Import Database Data

Import a SQL file from Cloud Storage:

```bash
gcloud sql import sql $INSTANCE_NAME \
  gs://$BACKUP_BUCKET/postgresql/app-database.sql \
  --database=app_database
```

Ensure the SQL file is compatible with the target PostgreSQL version and that the target database exists.

For large imports, monitor the operation and plan for the database load and application downtime that may be involved.

# 🗁 Configure Database Monitoring

Use Cloud Monitoring and Cloud SQL metrics to observe database health.

Important monitoring areas include:

* CPU utilization.
* Memory utilization.
* Disk utilization.
* Database connections.
* Network traffic.
* Query latency.
* Transaction activity.
* Replication health where applicable.
* Backup status.

Inspect instance details:

```bash
gcloud sql instances describe $INSTANCE_NAME
```

Review Cloud SQL metrics in the Google Cloud Console.

Create alerting policies for conditions such as:

* High CPU utilization sustained over time.
* Low available disk capacity.
* Connection saturation.
* Unexpected instance restarts.
* Backup failures.
* Replication lag where applicable.

Monitoring thresholds should reflect actual workload behavior and database capacity.

# 🗁 Optimize Database Performance

Use PostgreSQL query analysis to identify expensive operations.

Inspect active queries:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state <> 'idle';
```

Inspect table statistics:

```sql
SELECT
    schemaname,
    relname,
    seq_scan,
    idx_scan,
    n_live_tup
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;
```

Analyze a query:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'user@example.com';
```

Potential optimization strategies include:

* Creating appropriate indexes.
* Avoiding unnecessary full-table scans.
* Using pagination.
* Selecting only required columns.
* Reviewing query plans.
* Eliminating N+1 query patterns.
* Using connection pooling.
* Monitoring long-running transactions.
* Adjusting database resources based on observed demand.

Do not add indexes indiscriminately. Indexes consume storage and increase the cost of inserts, updates, and deletes.

# 🗁 Configure Connection Pooling

PostgreSQL has a finite connection capacity. Each application instance can create multiple database connections, so horizontally scaled applications can exhaust the database's connection limit.

For example, the theoretical maximum application connections can be approximated as:

$$
C_{\text{total}} = N_{\text{instances}} \times C_{\text{pool}}
$$

Where:

* \(N_{\text{instances}}\) is the number of application instances.
* \(C_{\text{pool}}\) is the maximum pool size per instance.

If 10 application instances each allow 5 connections, they can collectively create up to 50 connections.

Configure:

* A reasonable pool maximum.
* Connection timeouts.
* Idle connection timeouts.
* Cloud Run maximum instance count.
* Application concurrency.
* Database connection capacity.

For workloads requiring many application connections, evaluate a connection pooler such as PgBouncer where compatible with the deployment architecture.

# 🗁 Configure Secrets with Secret Manager

Store database credentials in Secret Manager instead of committing them to source code or container images.

Enable Secret Manager:

```bash
gcloud services enable secretmanager.googleapis.com
```

Create a secret:

```bash
gcloud secrets create db-password \
  --replication-policy=automatic
```

Add a secret version:

```bash
printf '%s' 'REPLACE_WITH_STRONG_PASSWORD' \
  | gcloud secrets versions add db-password \
      --data-file=-
```

Grant the Cloud Run runtime service account permission to access the secret:

```bash
gcloud secrets add-iam-policy-binding db-password \
  --member="serviceAccount:node-api-runtime@my-node-app-project.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

Access secrets through the Secret Manager API or configure supported Cloud Run secret environment variables and volume mounts.

Example Cloud Run environment variable configuration:

```bash
gcloud run services update node-api \
  --region=asia-south1 \
  --update-secrets=DB_PASSWORD=db-password:latest
```

Use controlled secret rotation and avoid logging secret values.

# 🗁 Configure IAM Database Authentication

Cloud SQL for PostgreSQL supports IAM database authentication.

This allows authorized IAM identities to authenticate to PostgreSQL without managing a conventional database password for the IAM database user.

The process involves:

* Enabling IAM database authentication on the instance.
* Creating an IAM database user.
* Granting the relevant Cloud SQL IAM permissions.
* Connecting through a supported connector or authentication method.
* Granting PostgreSQL privileges to the database user.

Create an IAM database user:

```bash
gcloud sql users create \
  node-api-runtime@my-node-app-project.iam.gserviceaccount.com \
  --instance=$INSTANCE_NAME \
  --type=cloud_iam_service_account
```

The service account also needs the appropriate Cloud SQL connection permissions.

IAM database authentication does not automatically grant access to application tables. PostgreSQL roles and privileges must still be configured.

Use the official Cloud SQL IAM authentication documentation for the exact requirements of your connection method and database engine.

# 🗁 Secure the Database

Apply security controls at both the Google Cloud and PostgreSQL layers.

**Google Cloud security**

* Use dedicated service accounts.
* Apply least-privilege IAM permissions.
* Prefer private connectivity where appropriate.
* Use Cloud SQL Auth Proxy or supported connectors.
* Store credentials in Secret Manager.
* Restrict administrative access.
* Enable audit logging where required.

**PostgreSQL security**

* Use dedicated database users.
* Grant only required schema and table privileges.
* Avoid using the PostgreSQL superuser for application connections.
* Use parameterized queries.
* Apply database migrations through controlled deployment processes.
* Review extensions and database roles.
* Monitor authentication failures.

**Network security**

* Avoid unrestricted authorized networks.
* Prefer private IP connectivity for private workloads.
* Restrict firewall and VPC access.
* Use TLS according to the selected connection architecture.
* Review Cloud Run egress and VPC connectivity settings.

# 🗁 Common Problems and Troubleshooting

**Cloud SQL instance creation fails**

Check:

* Billing configuration.
* Cloud SQL Admin API status.
* IAM permissions.
* Instance tier availability.
* Database version support.
* Regional capacity.
* Organization policies.

**Connection refused**

Verify:

* The instance is running.
* The proxy is running.
* The correct local port is being used.
* The instance connection name is correct.
* Network connectivity is configured.

**Permission denied**

Check both IAM permissions and PostgreSQL privileges.

The IAM role `roles/cloudsql.client` authorizes connection to Cloud SQL, but it does not automatically grant access to database tables.

**Too many connections**

Review:

* Application instance count.
* Connection pool maximum.
* Idle connections.
* Long-running transactions.
* Database connection limits.

Reduce unnecessary connections and evaluate connection pooling.

**Cloud Run cannot connect to Cloud SQL**

Verify:

* The Cloud SQL instance is attached to the Cloud Run service.
* The runtime service account has `roles/cloudsql.client`.
* The instance connection name is correct.
* The application uses the correct Unix socket or connector configuration.
* Required database credentials are available.
* Private networking is correctly configured if private IP is used.

**Database backup fails**

Check:

* Instance state.
* Available storage.
* Backup configuration.
* Cloud SQL service status.
* Permissions for export destinations.
* Cloud Storage bucket access.

**Slow database queries**

Use `EXPLAIN ANALYZE`, PostgreSQL statistics, and Cloud Monitoring to identify the bottleneck before changing indexes or instance resources.

# 🗁 Production Best Practices

* Use managed Cloud SQL for conventional relational workloads.
* Select the database engine and version based on application requirements.
* Use regional high availability for critical production databases.
* Enable automated backups and point-in-time recovery where appropriate.
* Test restoration procedures regularly.
* Use Cloud SQL Auth Proxy or supported connectors.
* Prefer private connectivity for workloads requiring private network access.
* Use dedicated application service accounts.
* Apply least-privilege IAM and PostgreSQL permissions.
* Store credentials in Secret Manager or use IAM database authentication.
* Configure connection pools carefully.
* Limit application scaling to protect database capacity.
* Use database migrations for schema changes.
* Use parameterized queries.
* Monitor CPU, memory, storage, connections, and query performance.
* Review database growth and storage costs.
* Separate development, staging, and production databases.
* Avoid exposing database ports to unrestricted public networks.
* Document recovery objectives and test disaster recovery.

# 🗁 Clean Up Resources

Delete test databases:

```bash
gcloud sql databases delete app_database \
  --instance=$INSTANCE_NAME
```

Delete a test instance:

```bash
gcloud sql instances delete $INSTANCE_NAME
```

Delete a service account only after confirming that no other application or resource depends on it.

Cloud SQL instance deletion is destructive. Verify backups, exports, dependencies, and recovery requirements before removing production resources.

# 🗁 Setup Checklist

* [ ] Google Cloud project selected.
* [ ] Billing configured.
* [ ] Required APIs enabled.
* [ ] Cloud SQL instance created.
* [ ] Database version and region selected.
* [ ] Availability configuration reviewed.
* [ ] Storage and auto-increase configured.
* [ ] Application database created.
* [ ] Dedicated database user created.
* [ ] Cloud SQL Auth Proxy or connector tested.
* [ ] IAM connection permissions configured.
* [ ] Cloud Run connectivity configured where applicable.
* [ ] Node.js PostgreSQL client installed.
* [ ] Connection pool configured.
* [ ] Database migrations configured.
* [ ] Automated backups enabled.
* [ ] Point-in-time recovery reviewed.
* [ ] Export and restoration tested.
* [ ] Secrets stored securely.
* [ ] Monitoring and alerts configured.
* [ ] Security permissions reviewed.
* [ ] Production recovery procedure documented.

# 🗁 Official Documentation

* Cloud SQL documentation: <https://cloud.google.com/sql/docs>
* Cloud SQL for PostgreSQL: <https://cloud.google.com/sql/docs/postgres>
* Create instances: <https://cloud.google.com/sql/docs/postgres/create-instance>
* Connect using Cloud SQL Auth Proxy: <https://cloud.google.com/sql/docs/postgres/sql-proxy>
* Cloud SQL connectors: <https://cloud.google.com/sql/docs/postgres/connect-connectors>
* Cloud Run and Cloud SQL: <https://cloud.google.com/sql/docs/postgres/connect-run>
* Private IP: <https://cloud.google.com/sql/docs/postgres/private-ip>
* IAM database authentication: <https://cloud.google.com/sql/docs/postgres/iam-authentication>
* Automated backups: <https://cloud.google.com/sql/docs/postgres/backup-recovery/backups>
* Point-in-time recovery: <https://cloud.google.com/sql/docs/postgres/backup-recovery/pitr>
* Import and export: <https://cloud.google.com/sql/docs/postgres/import-export>
* Cloud Monitoring: <https://cloud.google.com/sql/docs/postgres/monitor-instance>
* Secret Manager: <https://cloud.google.com/secret-manager/docs>
* Node.js PostgreSQL client: <https://node-postgres.com/>
