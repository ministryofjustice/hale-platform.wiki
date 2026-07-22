# Restore RDS Database from a Snapshot

## Purpose

This runbook describes how to restore the Website Builder RDS database from an automated or manual snapshot using Terraform and the Cloud Platform.

> **Important**
>
> - Restoring a snapshot creates a **new RDS instance**.
> - Any data created after the selected snapshot will be lost.
> - The existing database should not be removed until the restored service has been validated.
> - AWS cli commands may need to be run on the servicepod


# Stage 1 – Prepare for Recovery

Before starting:

- Confirm that restoring the database is the correct recovery action.
- Identify the snapshot you intend to restore.
- Notify the Cloud Platform team that a database restore is being planned.
- Create a manual snapshot of the current database if it is still accessible.


# Stage 2 – Identify the Database

Retrieve the RDS details from the namespace.

```bash
cloud-platform decode-secret \
  -n <namespace> \
  -s rds-instance-output
```

Locate the RDS hostname, for example:

```text
cloud-platform-abc123.xxxxxx.eu-west-2.rds.amazonaws.com
```

The database identifier is typically:

```text
cloud-platform-abc123
```

Confirm the database exists:

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-identifier>
```

# Stage 3 – Select the Snapshot

List available snapshots:

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier <db-identifier>
```

Choose the snapshot you wish to restore.

Record:

- Snapshot identifier
- Snapshot creation time
- Reason for selecting it

Example:

```text
rds:cloud-platform-example-2026-07-20-06-18
```

# Stage 4 – Update Terraform

Update the RDS configuration for the affected environment. ```rds.tf```

Add:

```hcl
snapshot_identifier = "rds:cloud-platform-example-2026-07-20-06-18"
```

## Pause the Namespace Pipeline

Create the following file in the root of the namespace before raising the PR:

```text
APPLY_PIPELINE_SKIP_THIS_NAMESPACE
```

Raise a Pull Request containing:

- `snapshot_identifier`
- `APPLY_PIPELINE_SKIP_THIS_NAMESPACE`


# Stage 5 – Coordinate with Cloud Platform

Raise a request in **#ask-cloud-platform** including:

- Environment
- Namespace
- Database identifier
- Snapshot identifier
- Pull Request link

Cloud Platform will:

- Rename the existing database
- Notify you when the PR can be merged
- Monitor the restore

Once instructed, merge the PR.


# Stage 6 – Validate the Restore

Once Terraform has completed:

## Infrastructure

Confirm:

- RDS status is **Available**
- Database endpoint exists
- Kubernetes secrets have been updated
- Application can connect to the database

## Application

Confirm:

- Website loads successfully
- WordPress Admin loads
- Authentication works
- Expected content is present
- Media loads correctly
- No unexpected errors appear in logs

> **Do not ask Cloud Platform to remove the original database until these checks have been completed successfully.**


# Stage 7 – Complete Recovery

Once the application has been validated:

- Inform Cloud Platform that the restore has been successful.
- Remove the temporary Terraform changes (`snapshot_identifier`, if no longer required).
- Remove `APPLY_PIPELINE_SKIP_THIS_NAMESPACE`.
- Confirm Terraform returns to a clean state.
- Ask Cloud Platform to remove the original database.


# Recovery Checklist

| Task | Complete |
|------|:--------:|
| Manual snapshot created | ☐ |
| Recovery snapshot selected | ☐ |
| Terraform updated | ☐ |
| Pull Request raised | ☐ |
| Cloud Platform notified | ☐ |
| Restore completed | ☐ |
| Application validated | ☐ |
| Original database removed | ☐ |

# Recovery Metrics

Record the following for each DR exercise or incident:

| Metric | Value |
|---------|-------|
| Recovery started | |
| Snapshot restored | |
| Terraform completed | |
| Database available | |
| Application validated | |
| Service restored | |
| Total recovery time | |
| Recovery point (snapshot time) | |

> **Previous DR Test**
>
> - April 2024
> - Database recreation completed in approximately **34 minutes**.