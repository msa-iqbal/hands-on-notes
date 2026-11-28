# Disaster Recovery

Disaster Recovery (DR) is the process of restoring database services, data, and application availability after a major failure or disruptive event.

For MongoDB systems, disaster recovery involves preparing for situations where normal database operations become impossible or unreliable.

Examples include:

* Hardware failure.
* Storage corruption.
* Accidental data deletion.
* Ransomware or security incidents.
* Data center outages.
* Network failures.
* Failed database upgrades.
* Replica set failures.
* Sharded cluster failures.
* Human errors and application bugs.

A disaster recovery strategy defines how to recover data, restore database services, and minimize business disruption.

This document covers MongoDB recovery planning, backup strategies, replica set recovery, infrastructure failures, recovery procedures, and practical disaster recovery planning.

# 🗁 What Is Disaster Recovery?

Disaster Recovery is a broader process than restoring a database backup.

It includes the people, infrastructure, procedures, and technology required to restore business operations after a disaster.

A typical recovery workflow:

```text
       Disaster Occurs
              |
              v
       Incident Detection
              |
              v
       Assess the Damage
              |
              v
       Select Recovery Plan
              |
              v
       Restore Infrastructure
              |
              v
       Recover MongoDB Data
              |
              v
       Validate Database
              |
              v
       Restore Application
              |
              v
       Resume Normal Operations
```

A complete disaster recovery plan should answer:

* What failed?
* Which systems are affected?
* How much data can be lost?
* How quickly must services return?
* Which backup should be restored?
* Where should recovery take place?
* How will recovered data be validated?
* How will applications reconnect?

# 🗁 Disaster Recovery vs Backup vs Replication

These concepts are related but solve different problems.

| Concept | Primary Purpose |
| --- | --- |
| Backup | Preserve recoverable copies of data |
| Replication | Maintain additional database copies for availability |
| Point-in-Time Recovery | Recover data to a selected historical point |
| Disaster Recovery | Restore database and application operations after a major incident |

For example, suppose a production server experiences a storage failure.

* Replication may allow another replica-set member to continue serving requests.
* Backups provide an independent recovery source.
* PITR may recover data to a point before an accidental modification.
* Disaster recovery coordinates the complete restoration of the affected service.

A production system needs a combination of these capabilities.

# 🗁 Common MongoDB Disaster Scenarios

**Hardware failure**

A database server becomes unavailable because of a failed disk, memory problem, or motherboard failure.

Possible recovery approaches:

* Use an available replica-set member.
* Replace failed hardware.
* Restore from backup if necessary.
* Rebuild the failed member through initial synchronization or another supported recovery process.

**Storage corruption**

Database files become damaged because of disk failure, filesystem problems, or other storage issues.

Possible recovery approaches:

* Stop using the affected storage.
* Preserve available evidence and backups.
* Recover from a healthy replica-set member or verified backup.
* Validate the recovered database before returning it to service.

**Accidental deletion**

An administrator accidentally deletes an important collection.

Possible recovery approaches:

* Restore from a backup.
* Use PITR when available.
* Recover the affected data into a separate deployment.
* Selectively migrate the required records.

**Ransomware or security compromise**

An attacker gains access to infrastructure and compromises database availability or integrity.

Possible recovery approaches:

* Isolate affected systems.
* Revoke compromised credentials.
* Investigate the incident.
* Recover from protected backups.
* Rotate credentials and restore secure access controls.
* Validate the environment before reconnecting applications.

**Data center outage**

An entire infrastructure location becomes unavailable.

Possible recovery approaches:

* Fail over to a separately located deployment.
* Restore from geographically separated backups.
* Redirect application traffic.
* Re-establish monitoring and operational access.

# 🗁 Recovery Objectives

A disaster recovery strategy should define measurable recovery objectives.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 15 minutes
```

The organization aims to recover data no more than approximately 15 minutes behind the incident, subject to the recovery system's actual capabilities.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore a service.

Example:

```text
RTO = 1 hour
```

The organization aims to restore the service within one hour.

**Recovery Time Actual (RTA)**

RTA is the actual time taken to recover a service during an incident or test.

Comparing actual recovery performance with the RTO helps identify weaknesses.

Example:

| Metric | Target | Actual |
| --- | ---: | ---: |
| RPO | 15 minutes | 8 minutes |
| RTO | 60 minutes | 75 minutes |

In this example, the data-loss objective was achieved, but the service restoration objective was missed.

# 🗁 Designing a MongoDB Backup Strategy

A reliable disaster recovery strategy requires backups that are independent of the primary production environment.

A practical backup design may include:

* Periodic full backups.
* Continuous or frequent oplog archiving where PITR is required.
* Separate backup storage.
* Encryption at rest and in transit.
* Retention policies.
* Backup integrity verification.
* Regular restoration tests.
* Documented recovery procedures.

A common storage strategy is the 3-2-1 rule:

```text
3 Copies of Important Data
          |
          v
2 Different Storage Types
          |
          v
1 Copy Offsite
```

For stronger resilience, organizations may also maintain immutable or access-controlled backup copies.

A backup stored only on the same server as the production database is not sufficient protection against server or infrastructure destruction.

# 🗁 Backup Retention Planning

Backup retention defines how long recovery points remain available.

Example policy:

| Backup Type | Example Retention |
| --- | --- |
| Hourly recovery points | 48 hours |
| Daily backups | 14 days |
| Weekly backups | 8 weeks |
| Monthly backups | 12 months |
| Annual archives | According to compliance requirements |

These values are examples, not universal recommendations.

Retention should be based on:

* Business recovery requirements.
* Regulatory obligations.
* Storage costs.
* Data growth.
* Incident discovery delays.
* Required historical recovery periods.

A ransomware incident or unnoticed data corruption may remain undetected for days or weeks. Retaining older protected backups can therefore be important.

# 🗁 Replica Set Disaster Recovery

MongoDB replica sets provide redundancy through multiple members.

A typical production topology:

```text
              Application
                   |
                   v
              MongoDB URI
                   |
                   v
             Replica Set
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Node 1   Node 2   Node 3
        PRIMARY  SECONDARY SECONDARY
```

If the primary fails and a voting majority remains available, an election can select another eligible member as primary.

This is a high-availability mechanism, not a complete backup strategy.

**Inspect replica-set status**

```javascript
rs.status();
```

**Inspect replica-set configuration**

```javascript
rs.conf();
```

**Check replication information**

```javascript
rs.printReplicationInfo();

rs.printSecondaryReplicationInfo();
```

**Inspect current primary**

```javascript
db.hello();
```

The `isWritablePrimary` field indicates whether the connected member is currently able to accept primary writes.

# 🗁 Recovering a Failed Replica Set Member

Suppose a secondary member becomes unavailable.

```text
       Replica Set
            |
     +------+------+ 
     |      |      |
     v      v      v
   Node 1 Node 2 Node 3
  PRIMARY SECONDARY DOWN
```

A typical recovery procedure:

* Identify the failed member.
* Check server, storage, network, and MongoDB logs.
* Determine whether its data files are healthy.
* Restore the underlying infrastructure.
* Rejoin the member using an appropriate recovery procedure.
* Allow initial synchronization if required.
* Verify that the member reaches the expected state.

For a recoverable member, restoring service may be enough.

For a member with damaged or outdated data, a fresh initial sync may be more appropriate than attempting to reuse its data files.

Do not manually copy arbitrary database files from another replica-set member into a running deployment.

# 🗁 Recovering When the Primary Fails

If the primary becomes unavailable, eligible voting members attempt to elect a new primary.

A simplified topology:

```text
Before Failure:

 Node 1       Node 2       Node 3
 PRIMARY      SECONDARY    SECONDARY
    |
    X  Failure
    |
    v

After Election:

 Node 1       Node 2       Node 3
 DOWN         PRIMARY      SECONDARY
```

Check the new topology:

```javascript
rs.status();
```

Check the writable primary:

```javascript
db.hello();
```

Applications should use a replica-set connection string so MongoDB drivers can discover topology changes and reconnect appropriately.

If the replica set cannot obtain a voting majority, it cannot elect a new primary.

The deployment may remain unavailable for writes until quorum is restored.

# 🗁 Recovering from Replica Set Data Loss

A replica set does not guarantee that every member always contains all the latest acknowledged writes.

The recovery procedure depends on:

* Which members remain available.
* Whether a voting majority exists.
* The write concern used by applications.
* The oplog history available on surviving members.
* Whether the remaining data is consistent.
* Whether an appropriate backup exists.

If all replica-set members lose their data, a verified backup may be required to rebuild the deployment.

A complete replica-set disaster recovery plan should document:

* Member addresses.
* Replica-set configuration.
* Storage locations.
* Authentication and TLS configuration.
* Backup locations.
* Recovery ordering.
* Initial synchronization procedures.
* Application reconnection procedures.

# 🗁 Recovering a MongoDB Database from Backup

Suppose a production deployment is lost, but a verified backup remains available.

A simplified recovery procedure:

**Prepare the recovery server**

Install a compatible MongoDB version and configure storage, authentication, networking, and TLS.

**Start the deployment**

Verify that MongoDB is running and accessible.

**Restore the backup**

For an archive backup:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive=./backup/shop.archive.gz \
  --gzip
```

For a directory backup:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  ./backup
```

**Verify restored data**

```javascript
show dbs;

use shop;

show collections;

db.orders.countDocuments();
```

**Validate application behavior**

Test representative application operations before redirecting production traffic.

For a production recovery, the restore procedure must also account for replica-set configuration, indexes, users, roles, collection options, and any other required deployment metadata.

# 🗁 Recovering a Sharded Cluster

A MongoDB sharded cluster consists of:

* Shards.
* A config server replica set.
* `mongos` routers.

A simplified architecture:

```text
             Application
                  |
                  v
               mongos
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Shard 1 Shard 2 Shard 3

             Config Server
                  |
                  v
             Cluster Metadata
```

A sharded-cluster disaster may affect:

* One shard.
* Multiple shards.
* The config server replica set.
* The entire cluster.
* Network connectivity between cluster components.

Recovery must preserve cluster metadata and shard consistency.

Important considerations:

* Maintain backups of all required shards.
* Protect config server replica-set data.
* Coordinate backup timing across the deployment.
* Follow supported MongoDB sharded-cluster recovery procedures.
* Restore components in the documented order.
* Verify shard membership and cluster metadata.
* Validate application queries through `mongos`.

A backup of only one shard is not necessarily sufficient to restore the complete application dataset.

For production deployments, use a documented cluster-wide backup strategy or a managed backup service designed for sharded clusters.

# 🗁 Geographic Disaster Recovery

Geographic disaster recovery protects against failures affecting an entire data center or region.

A simplified architecture:

```text
       Primary Region
             |
             v
        MongoDB Cluster
             |
             | Replication
             |
             v
       Secondary Region
             |
             v
       Recovery Cluster
```

Possible approaches include:

* Replica-set members distributed across failure domains.
* A separate replica set in another region.
* Managed cross-region backup storage.
* Periodic backup replication to an independent location.
* A warm standby deployment.
* A fully provisioned disaster recovery environment.

The correct architecture depends on latency, cost, consistency requirements, and acceptable recovery objectives.

A geographically distributed replica set requires careful voting and majority design. Network partitions and regional failures can affect election availability.

A separate recovery cluster may offer greater operational isolation but requires a controlled failover process.

# 🗁 Failover vs Disaster Recovery

Failover and disaster recovery are not interchangeable.

| Feature | Failover | Disaster Recovery |
| --- | --- | --- |
| Purpose | Continue service after a component failure | Restore service after a major incident |
| Typical trigger | Primary node failure | Data center, storage, or data loss |
| Recovery source | Healthy replica-set member | Backup, replica set, or recovery deployment |
| Historical recovery | Usually not provided | May include PITR |
| Infrastructure changes | Often automatic | Often coordinated |
| Operational complexity | Depends on topology | Usually broader |

Automatic replica-set election is an example of database failover.

Restoring a database after losing an entire production environment is a disaster recovery operation.

# 🗁 Disaster Recovery Security

A recovery environment must be protected as carefully as production.

Important security controls include:

* Encryption of backup files.
* TLS for database connections.
* Strong authentication.
* Least-privilege database accounts.
* Restricted backup access.
* Immutable or protected backup copies.
* Credential rotation after security incidents.
* Audit logging.
* Isolated recovery environments.
* Secure handling of encryption keys.

A compromised production administrator account should not automatically provide unrestricted access to all backup copies.

Separating production and backup permissions reduces the impact of a single compromised account.

# 🗁 Disaster Recovery Runbook

A runbook is a documented sequence of operational steps used during an incident.

A MongoDB disaster recovery runbook should include:

**Incident information**

* Incident identification.
* Affected deployment.
* Incident start time.
* Impacted databases and applications.
* Incident owner.

**Infrastructure information**

* MongoDB version.
* Replica-set name.
* Member addresses.
* Shard configuration where applicable.
* Network and DNS configuration.
* Storage details.

**Backup information**

* Backup location.
* Backup timestamps.
* Backup type.
* Encryption details.
* Retention policy.
* Available oplog history.

**Recovery information**

* Target recovery timestamp.
* Recovery environment.
* Restore commands.
* Authentication configuration.
* Validation procedure.
* Application reconnection procedure.

**Communication information**

* Responsible engineering team.
* Incident escalation contacts.
* Business stakeholders.
* Recovery status reporting.

A useful runbook should be detailed enough that another qualified engineer can execute the recovery without depending on undocumented knowledge.

# 🗁 Disaster Recovery Testing

A backup that has never been restored is an unverified recovery assumption.

Regular disaster recovery testing helps confirm that backups and procedures work as expected.

Common testing approaches:

| Test Type | Description |
| --- | --- |
| Backup verification | Confirm backup files are present and readable |
| Restore test | Restore backup into a separate environment |
| Recovery drill | Execute the documented recovery procedure |
| Failover test | Verify service transition to another healthy member |
| Regional recovery test | Recover in a separate infrastructure region |
| Application validation | Confirm application operations after recovery |

Measure actual recovery performance:

```text
Recovery Start:  10:00 AM
Recovery End:    10:42 AM

Actual RTO:      42 minutes
```

Compare the result with the documented RTO.

Also verify the recovered data against the expected recovery point to evaluate RPO.

Testing should be performed under controlled conditions with appropriate coordination.

# 🗁 Common Disaster Recovery Mistakes

| Mistake | Consequence |
| --- | --- |
| Relying only on replication | Accidental changes may propagate to all members |
| Keeping backups on the same server | Hardware or infrastructure failure may destroy backups |
| Never testing restores | Recovery failures may remain undiscovered |
| Ignoring oplog retention | Required recovery history may expire |
| No documented recovery procedure | Recovery takes longer and becomes error-prone |
| Unprotected backup credentials | Attackers may compromise backup copies |
| No RPO or RTO targets | Recovery priorities remain unclear |
| Restoring directly over production | Existing data may be overwritten before validation |
| Ignoring application dependencies | Database may recover while the application remains unavailable |
| No regional recovery plan | A data center outage may cause prolonged downtime |

# 🗁 Practical Exercise

Design and test a basic MongoDB disaster recovery environment.

**Create a sample database**

```javascript
use shop;

db.customers.insertMany([
  {
    name: "Alice",
    email: "alice@example.com"
  },
  {
    name: "Bob",
    email: "bob@example.com"
  }
]);

db.orders.insertMany([
  {
    orderId: 1001,
    total: 250
  },
  {
    orderId: 1002,
    total: 400
  }
]);
```

**Create a backup**

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive=./shop-backup.archive.gz \
  --gzip
```

**Simulate a disaster**

In a disposable lab environment, remove the sample database:

```javascript
use shop;

db.dropDatabase();
```

**Restore the backup**

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive=./shop-backup.archive.gz \
  --gzip
```

**Verify recovery**

```javascript
use shop;

show collections;

db.customers.countDocuments();

db.orders.countDocuments();
```

**Document the recovery**

Record:

* Backup creation time.
* Recovery start time.
* Recovery completion time.
* Number of restored collections.
* Number of restored documents.
* Any errors encountered.
* Actual recovery time.
* Estimated data-loss window.

**Additional challenges:**

* Create a three-member replica set in a local lab.
* Simulate a secondary failure.
* Observe primary election after a controlled primary shutdown.
* Restore a backup into a separate deployment.
* Practice recovery using a different database name.
* Research geographic recovery architecture.
* Design a backup retention policy.
* Write a disaster recovery runbook.
* Define RPO and RTO targets for a sample web application.

# 🗁 Knowledge Check

* What is disaster recovery?
* How does disaster recovery differ from backup?
* How does replication support high availability?
* Why is replication not a replacement for backups?
* What is RPO?
* What is RTO?
* What is the purpose of a disaster recovery runbook?
* How does a replica set recover from a primary failure?
* What happens when a replica set loses its voting majority?
* Why should backups be stored independently of production?
* What additional components must be considered when recovering a sharded cluster?
* Why is geographic disaster recovery important?
* What is the difference between failover and disaster recovery?
* Why should restored databases be validated before application traffic is redirected?
* Why must disaster recovery procedures be tested regularly?

# 🗁 Key Takeaways

* Disaster recovery restores database and application operations after major failures.
* Backups provide recoverable data copies.
* Replication improves availability but does not replace historical backups.
* PITR enables recovery to a selected point within retained recovery history.
* RPO defines acceptable data loss, while RTO defines acceptable recovery duration.
* Replica sets can automatically elect a new primary when voting requirements are met.
* Sharded-cluster recovery requires coordinated restoration of cluster components.
* Geographic recovery protects against regional infrastructure failures.
* Backup isolation, encryption, and access controls are essential.
* Regular recovery testing verifies that the documented strategy works in practice.

# 🗁 Further Reading

* [MongoDB Backup Methods](https://www.mongodb.com/docs/manual/core/backups/)
* [MongoDB Replica Set Architecture](https://www.mongodb.com/docs/manual/replication/)
* [MongoDB Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
* [MongoDB Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Sharded Cluster Backup and Restore](https://www.mongodb.com/docs/manual/tutorial/backup-sharded-cluster-with-database-dumps/)
* [MongoDB Atlas Backup and Restore](https://www.mongodb.com/docs/atlas/backup-restore-cluster/)
* [MongoDB Atlas Continuous Cloud Backup](https://www.mongodb.com/docs/atlas/backup/cloud-backup/)
