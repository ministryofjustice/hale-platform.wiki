# Restore an RDS Database from a Snapshot

## Purpose

This runbook describes how to restore the Website Builder RDS database from an automated or manual snapshot using Terraform and the Cloud Platform.

There are two supported restore scenarios:

* **Scenario A – Restore to the same database:** Replace the existing database with a restored copy.
* **Scenario B – Restore to a new database:** Create a separate database from a snapshot for validation, investigation or migration.

> **Important**
>
> * Restoring a snapshot creates a **new RDS instance**.
> * Any data created after the selected snapshot will not be present in the restored database.
> * Do not remove the existing database until the restored service has been validated.
> * AWS CLI commands may need to be run from the service pod.
> * Follow the cleanup instructions for the selected scenario carefully. The handling of `snapshot_identifier` is different for each scenario.

---

# Choose the Restore Scenario

## Scenario A – Restore to the Same Database

Use this when restoring a snapshot back to the original database and replacing the existing instance.

This is the normal disaster recovery process.

## Scenario B – Restore to a New Database

Use this when creating a separate database from a snapshot.

This can be used to:

* inspect data before carrying out a full restore;
* validate that a snapshot can be restored;
* investigate a data issue;
* migrate data to another database.

> These instructions assume that the new database is created in the same namespace.

---

# Shared Preparation

Before starting:

* Confirm that restoring the database is the correct recovery action.
* Confirm which environment and namespace are affected.
* Decide whether to use Scenario A or Scenario B.
* Notify the Cloud Platform team that a database restore is being planned.
* For an out-of-hours critical incident, follow the [Cloud Platform out-of-hours process](https://user-guide.cloud-platform.service.justice.gov.uk/documentation/reference/operational-processes.html#critical-incidents-only-contact-the-out-of-hours-on-call-person).
* Create a manual snapshot of the current database if it is still accessible and the existing data needs to be protected.
* Create a copy of the snapshot being restored.
* Record the recovery start time.

---

# Identify the Database

Retrieve the RDS details from the namespace:

```bash
cloud-platform decode-secret \
  -n <namespace> \
  -s <rds-secret-name>
```

Record the following values:

* `rds_instance_endpoint`
* `database_name`
* `database_username`
* `database_password`

The database identifier is normally the first section of the endpoint.

For example:

```text
cloud-platform-abc123.xxxxxx.eu-west-2.rds.amazonaws.com
```

The database identifier would be:

```text
cloud-platform-abc123
```

Confirm the database exists:

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-identifier> \
  --region eu-west-2
```

---

# Select the Snapshot

List the available snapshots:

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier <db-identifier> \
  --query 'DBSnapshots[*].[DBSnapshotIdentifier,SnapshotCreateTime,Status]' \
  --output table \
  --region eu-west-2
```

Select a snapshot with a status of `available`.

Record:

* snapshot identifier;
* snapshot creation time;
* reason for selecting it;
* expected data loss between the snapshot time and the incident time.

Example:

```text
rds:cloud-platform-example-2026-07-20-06-18
```

---

# Create a Manual Snapshot

Create a manual snapshot if the current database is still accessible and its data needs to be retained.

> **Important**
>
> Replacing the existing database may also remove its associated automated backups. A manual snapshot provides a recovery point for the database immediately before the restore.

A suggested snapshot naming format is:

```text
<rds-name>-<namespace>-<purpose>-<date>
```

Create the snapshot:

```bash
aws rds create-db-snapshot \
  --db-instance-identifier <db-identifier> \
  --db-snapshot-identifier <snapshot-name> \
  --region eu-west-2
```

Check the snapshot status:

```bash
aws rds describe-db-snapshots \
  --db-snapshot-identifier <snapshot-name> \
  --query 'DBSnapshots[0].[DBSnapshotIdentifier,SnapshotCreateTime,Status]' \
  --output table \
  --region eu-west-2
```

Do not continue until the snapshot status is `available`.

---

# Scenario A – Restore to the Same Database

## 1. Disable Deletion Protection

If deletion protection is enabled, raise and merge a PR that temporarily sets:

```hcl
deletion_protection = false
```

Attempting to replace the database while deletion protection is enabled will fail because AWS will not allow Terraform to delete the existing RDS instance.

---


## 2. Update Terraform

Open the affected environment's `rds.tf` file.

Add the selected snapshot:

```hcl
module "rds" {
  source = "github.com/ministryofjustice/cloud-platform-terraform-rds-instance?ref=<module-version>"

  # Existing configuration

  snapshot_identifier = "<snapshot-identifier>"
}
```

For example:

```hcl
snapshot_identifier = "rds:cloud-platform-example-2026-07-20-06-18"
```

---


## 3. Coordinate with Cloud Platform

Raise a request in **#ask-cloud-platform** including:

* environment;
* namespace;
* database identifier;
* snapshot identifier;
* manual backup snapshot identifier;
* Pull Request link.

Cloud Platform will normally:

* rename the existing database;
* confirm when the restore PR can be merged;
* monitor the creation of the restored database.

Once instructed, merge the PR.

---

## 4. Validate the Restored Database

Once Terraform has completed, confirm:

### Infrastructure

* RDS status is `Available`.
* The database endpoint exists.
* Kubernetes secrets have been updated.
* The application can connect to the database.

### Application

* The website loads.
* WordPress Admin loads.
* Authentication works.
* Expected content is present.
* Media loads.
* No unexpected database or application errors appear in the logs.

### Optional Database Validation

Create a temporary port-forward pod:

```bash
kubectl -n <namespace> run port-forward-pod \
  --image=ministryofjustice/port-forward \
  --port=5432 \
  --env="REMOTE_HOST=<db-endpoint>" \
  --env="LOCAL_PORT=5432" \
  --env="REMOTE_PORT=5432"
```

Start the port-forward:

```bash
kubectl -n <namespace> port-forward port-forward-pod 5432:5432
```

Connect to the database:

```bash
PGPASSWORD=<password> psql \
  -h 127.0.0.1 \
  -p 5432 \
  -U <username> \
  -d <database-name>
```

Run an appropriate read-only validation query:

```sql
SELECT * FROM <table> LIMIT 5;
```

> Do not ask Cloud Platform to remove the original database until application and data validation have completed successfully.

---

## 5. Complete the Restore

Once validation has completed:

1. Inform Cloud Platform that the restored database has passed validation.
2. Ask Cloud Platform to remove the renamed original database.
3. Delete the temporary port-forward pod, if one was created:

```bash
kubectl -n <namespace> delete pod port-forward-pod
```

4. Remove `snapshot_identifier` from the existing RDS module configuration.
5. Remove `APPLY_PIPELINE_SKIP_THIS_NAMESPACE`.
6. Raise a cleanup PR.
7. Review the Terraform plan carefully before merging.
8. Re-enable deletion protection:

```hcl
deletion_protection = true
```

9. Confirm that the final Terraform apply completes successfully.
10. Confirm that Terraform reports no unexpected changes.

> **Important**
>
> For a same-database restore, `snapshot_identifier` is a temporary recovery setting and should be removed after the restored database has been accepted.
>
> Always review the Terraform plan before removing it.

---

# Scenario B – Restore to a New Database

## 1. Check the Source Database Storage

The new database must have allocated storage equal to or greater than the source database.

Check the source database storage:

```bash
aws rds describe-db-instances \
  --db-instance-identifier <source-db-identifier> \
  --query 'DBInstances[0].AllocatedStorage' \
  --region eu-west-2
```

Record this value and use it when configuring the new database.

If the new database is configured with less storage than the snapshot requires, the Terraform apply will fail.

---

## 2. Record the Source Database Details

Retrieve the source database secret:

```bash
cloud-platform decode-secret \
  -n <namespace> \
  -s <source-rds-secret-name>
```

Record:

* `database_name`;
* `database_username`.

These values may be required when connecting to the restored database.

---

## 3. Add a New RDS Module

Create a new Terraform file or add a second RDS module.

The module name and `rds_name` must be different from the existing database.

For example:

```hcl
module "rds_new" {
  source = "github.com/ministryofjustice/cloud-platform-terraform-rds-instance?ref=<module-version>"

  rds_name            = "<new-db-name>"
  snapshot_identifier = "<snapshot-identifier>"

  db_allocated_storage = <source-allocated-storage>
  db_engine_version    = "<source-engine-version>"
  rds_family           = "<source-rds-family>"

  deletion_protection = false

  # Other required configuration
}
```

The following values should normally match the source database:

* database engine;
* database engine version;
* RDS family;
* allocated storage;
* storage type;
* encryption configuration;
* parameter group configuration.

The new module may also require:

* a new RDS output secret;
* a new ConfigMap;
* new Kubernetes secret references;
* new application environment variables.

Raise and merge the PR.

---

## 4. Validate the New Database

Retrieve the new database endpoint and credentials from the secrets created for the new module.

Ensure that no existing `port-forward-pod` is running:

```bash
kubectl -n <namespace> get pod port-forward-pod
```

Create the temporary port-forward pod:

```bash
kubectl -n <namespace> run port-forward-pod \
  --image=ministryofjustice/port-forward \
  --port=5432 \
  --env="REMOTE_HOST=<new-db-endpoint>" \
  --env="LOCAL_PORT=5432" \
  --env="REMOTE_PORT=5432"
```

Start the port-forward:

```bash
kubectl -n <namespace> port-forward port-forward-pod 5432:5432
```

Connect to the restored database:

```bash
PGPASSWORD=<password> psql \
  -h 127.0.0.1 \
  -p 5432 \
  -U <username> \
  -d <database-name>
```

Run an appropriate read-only validation query:

```sql
SELECT * FROM <table> LIMIT 5;
```

Check that:

* the expected schema exists;
* the expected data is present;
* the selected snapshot contains the required recovery point;
* no unexpected migration or compatibility issues exist.

Delete the port-forward pod after testing:

```bash
kubectl -n <namespace> delete pod port-forward-pod
```

---

## 5. Enable Deletion Protection

After the restored database has been validated, update the new RDS module:

```hcl
module "rds_new" {
  source = "github.com/ministryofjustice/cloud-platform-terraform-rds-instance?ref=<module-version>"

  rds_name            = "<new-db-name>"
  snapshot_identifier = "<snapshot-identifier>"

  deletion_protection = true

  # Other configuration
}
```

Raise and merge the PR.

---

## 6. Do Not Remove `snapshot_identifier`

> **Critical**
>
> For a cross-database restore, do not remove `snapshot_identifier` from the new database module.

Removing it may cause Terraform to replace the restored database with a new empty database.

This could result in:

1. the restored database being destroyed;
2. a new empty database being created;
3. the restored data being lost.

Leave `snapshot_identifier` in the module permanently.

Add a comment to the Terraform configuration:

```hcl
# Do not remove snapshot_identifier.
# Removing it may cause Terraform to replace this restored database
# with a new empty database.
snapshot_identifier = "<snapshot-identifier>"
```

Deletion protection should remain enabled so that AWS blocks any accidental attempt to destroy the restored database.

---

# Shared Validation Checklist

## Infrastructure

Confirm:

* [ ] RDS status is `Available`.
* [ ] The expected database endpoint exists.
* [ ] The database engine version is correct.
* [ ] Allocated storage is correct.
* [ ] Kubernetes secrets have been created or updated.
* [ ] The application or port-forward pod can connect.

## Data

Confirm:

* [ ] The expected database exists.
* [ ] The expected tables exist.
* [ ] The expected WordPress multisite data is present.
* [ ] Content matches the selected recovery point.
* [ ] A read-only test query succeeds.

## Application

For a service recovery, confirm:

* [ ] Website loads successfully.
* [ ] WordPress Admin loads.
* [ ] Authentication works.
* [ ] Expected content is present.
* [ ] Media loads correctly.
* [ ] No unexpected errors appear in the logs.

---

# Recovery Checklist

| Task                                        | Complete |
| ------------------------------------------- | :------: |
| Restore scenario selected                   |     ☐    |
| Cloud Platform notified                     |     ☐    |
| Current database details recorded           |     ☐    |
| Manual snapshot created                     |     ☐    |
| Recovery snapshot selected                  |     ☐    |
| Allocated storage checked                   |     ☐    |
| Terraform updated                           |     ☐    |
| Pull Request raised                         |     ☐    |
| Restore completed                           |     ☐    |
| Database data validated                     |     ☐    |
| Application validated                       |     ☐    |
| Temporary port-forward pod removed          |     ☐    |
| Deletion protection enabled                 |     ☐    |
| Terraform cleanup completed                 |     ☐    |
| Original database removed, where applicable |     ☐    |

---

# Recovery Metrics

Record the following for each DR exercise or incident:

| Metric                           | Value |
| -------------------------------- | ----- |
| Recovery started                 |       |
| Restore scenario                 |       |
| Selected snapshot                |       |
| Snapshot recovery point          |       |
| Terraform apply started          |       |
| Database available               |       |
| Database validation completed    |       |
| Application validation completed |       |
| Service restored                 |       |
| Total recovery time              |       |
| Expected data loss               |       |
| Actual data loss                 |       |

> **Previous DR Test**
>
> * April 2024
> * Database recreation completed in approximately **34 minutes**.
